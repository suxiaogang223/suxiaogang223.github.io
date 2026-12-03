---
title: Iceberg（二）表的查询流程
date: "2026-12-03T20:45:29+08:00"
slug: iceberg-table-query
summary: 跟着一条订单查询，从选快照、规划扫描和拆分任务，走到读取 Parquet、应用删除文件和返回结果。
tags:
  - lakehouse
  - Iceberg
draft: false
---

上一篇讲了快照如何组织一张表的文件。这一篇用 Spark 查订单 `123` 在 10 月 8 日 09:05 到 09:15 之间的事件，跟着这条 SQL 看清 Iceberg 怎样规划扫描，Spark 的任务又怎样把文件读成结果。这里讨论的是 Parquet 上的 Iceberg 格式 v2 批量查询。 [上一篇：表的基础与文件结构](/2026/12/03/iceberg-table-design/)

```sql
SELECT order_id, status, event_time
FROM local.blog.order_events_scan
WHERE event_time >= TIMESTAMP '2026-10-08 09:05:00'
  AND event_time <  TIMESTAMP '2026-10-08 09:15:00'
  AND order_id = 123;
```

## 一、从 SQL 到查询结果

### 1. Spark 解析表名，Iceberg 选定快照

Spark 通过 Catalog 加载 `local.blog.order_events_scan`，解析 SQL 里用到的列和谓词，并通过 DataSource V2 把能下推的条件和所需列交给 Iceberg。这条 SQL 省略了版本，扫描使用当前快照。如果加上 `VERSION AS OF`，则从指定快照的 Manifest List 开始规划。 [Spark 查询与历史版本](https://iceberg.apache.org/docs/latest/spark-queries/)

选定快照意味着本次扫描有了确定的起点。假设查询规划时选中了 S2，执行任务时又有人提交了 S3，本次扫描仍沿着为 S2 生成的计划读取。下一次查询重新加载表时才有机会看到新的提交。 [快照隔离](https://iceberg.apache.org/spec/#optimistic-concurrency)

### 2. 规划扫描，找出可能命中的文件

表按 `days(event_time)` 分区，SQL 里的时间范围可以投影成「日期是 10 月 8 日」。Iceberg 把这种规则叫作**包容投影（inclusive projection）**。原条件匹配的行一定在投影留下的分区里，投影也会留下同一天里其他时段的行。如果表后来改成按小时分区，规划器会按每份 Manifest 对应的分区定义分别投影。 [分区投影](https://iceberg.apache.org/spec/#scan-planning) · [分区演进](https://iceberg.apache.org/docs/latest/evolution/#partition-evolution)

分区投影可以用在两级清单上。先看 Manifest List 的分区摘要，跳过整份日期范围不相交的 Manifest。再打开余下的 Manifest，检查各文件的分区值和列统计。比如同一天的文件里，若 `order_id` 的最小值和最大值都是 `220`，就能排除它。若上下界是 `[123, 200]`，文件仍可能命中。文件级统计能用来证明文件可以跳过，余下的文件还需要继续检查。 [Manifest List](https://iceberg.apache.org/spec/#manifest-lists) · [列统计](https://iceberg.apache.org/spec/#field-level-metrics-and-statistics)

<figure>
  <a href="/assets/images/iceberg-table-query/scan-planning.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-query/scan-planning.webp" width="1440" height="614" alt="查询先用分区摘要排除无关 Manifest，再用文件统计筛选候选 Parquet，最后在候选文件里找到符合条件的行。" loading="lazy" decoding="async" /></a>
  <figcaption>Manifest 摘要和文件统计用于缩小扫描范围，行过滤决定最终返回哪些记录。</figcaption>
</figure>

### 3. 拆分大文件，把小片段组合成 Spark 任务

规划器为候选文件生成文件扫描任务（`FileScanTask`）。一项任务描述数据文件、读取的字节范围、适用的删除文件，以及仍要检查的**剩余谓词（residual predicate）**。例如日期投影只能确定某个文件属于 10 月 8 日，09:05 到 09:15 这段更细的时间条件还需要继续处理。 [扫描规划](https://iceberg.apache.org/spec/#scan-planning) · [Spark 文件读取实现](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/RowDataReader.java#L94-L126)

Spark 接入层会把这些文件任务拆分和分组。一份有多个行组的大 Parquet 可以利用记录的分割偏移拆成几个可并行读取的范围。几个小文件也可以装进同一组，对应一个 Spark 输入分区，由同一个任务读取。分组考虑目标拆分大小和打开文件的成本。于是，同一个 Iceberg 日期分区可以交给多个 Spark 任务，而文件数也无法直接当作任务数。 [读取配置](https://iceberg.apache.org/docs/latest/configuration/#read-properties) · [Spark 任务分组](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkPartitioningAwareScan.java#L203-L227) · [Spark 输入分区](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkBatch.java#L86-L112)

### 4. 打开 Parquet，读取所需的列和行组

Executor 拿到读取范围后，根据 Parquet 文件尾部的元数据找到行组（row group）和各列的数据块。读取器可以只取需要的列。即使把这条 SQL 的输出缩成 `SELECT status`，`order_id` 和 `event_time` 仍是判断谓词所需的列，其余无关列才可以省略。 [Parquet 文件布局](https://parquet.apache.org/docs/concepts/) · [Parquet 元数据](https://parquet.apache.org/docs/file-format/metadata/)

如果能利用剩余谓词和行组统计排除一个行组，读取器还可以少读一部分数据。这与上一节的整文件裁剪发生在不同阶段：Iceberg 用 Manifest 里的统计决定哪些文件值得打开，Parquet Reader 用文件自身的元数据决定打开后哪些行组值得读。即使一个行组被保留，里面仍可能混有不满足条件的行。 [Parquet 统计与谓词下推](https://parquet.apache.org/docs/file-format/bloomfilter/#problem-statement)

### 5. 应用删除文件，再返回符合条件的行

如果选定的 v2 快照里有行级删除，Iceberg 还会在规划时把适用的删除文件配到候选数据文件上。位置删除通过**数据文件路径与从 0 开始的文件内行号**指定要跳过哪一行。等值删除通过**字段 ID 及其对应的值**指定哪些行需要排除，例如 `order_id = 123`。这些字段即使没有出现在 `SELECT` 里，读取器也可能需要额外读取它们。 [位置删除](https://iceberg.apache.org/spec/#position-delete-files) · [等值删除](https://iceberg.apache.org/spec/#equality-delete-files) · [Spark 删除过滤实现](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/RowDataReader.java#L94-L108)

匹配删除文件时还要看作用范围和数据序列号。等值删除只能作用于数据序列号早于它、并在适用范围内的数据文件。所以后来写入的同一订单号可以重新出现，一条旧删除不会自动盖掉新写入。位置删除允许作用于同一序列号的文件，匹配的行号也始终是相对于原文件的位置。 [删除文件的适用规则](https://iceberg.apache.org/spec/#scan-planning)

回到这条 SQL，最终输出的是所选快照中仍然有效、而且符合时间和订单号条件的行，Spark 再按 `SELECT` 返回三列。下面的实验只做追加，没有删除文件，所以我们可以只观察裁剪。假如后来提交了一份指向 B 中付款记录的位置删除，读取新快照时，即使扫描仍选中 B，查询也会排除那条记录。

## 二、用四份 Parquet 看每一步跳过了什么

### 1. 给订单表准备四个可区分的文件

这里沿用上一篇的表结构，用单独的 `order_events_scan` 表隔离实验。四次追加各写出一份 Parquet，实验关闭了提交时的 Manifest 合并，因此四个文件分别由四份 Manifest 跟踪。以下是从 Spark 的 `files` 元数据表读到的统计，时间按 UTC 展示。 [Spark 元数据表](https://iceberg.apache.org/docs/latest/spark-queries/#inspecting-tables)

| 文件 | 日期分区 | 行数 | 订单号范围 | 事件时间范围 |
| --- | --- | ---: | --- | --- |
| A | 2026-10-08 | 1 | 123 | 09:00 |
| B | 2026-10-08 | 2 | 123–200 | 09:10–09:12 |
| C | 2026-10-07 | 1 | 123 | 09:10 |
| D | 2026-10-08 | 1 | 220 | 09:11 |

文件 A 保存订单 `123` 的创建事件。文件 B 除了订单 `123` 的付款事件，还顺带保存了订单 `200` 的创建事件。下面把开头那条 SQL 应用到这四份文件。

### 2. 从扫描指标对照每层的工作

| 文件 | 规划结果 | 判断依据 |
| --- | --- | --- |
| C | 跳过它所在的 Manifest | 分区摘要只覆盖 10 月 7 日。 |
| A | 从文件候选中排除 | 分区符合，文件中最晚的事件仍早于 09:05。 |
| D | 从文件候选中排除 | 时间范围符合，订单号上下界都是 220。 |
| B | 进入读取 | 日期、时间范围和订单号范围都可能匹配。 |

<figure>
  <a href="/assets/images/iceberg-table-query/pruning-example.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-query/pruning-example.webp" width="1440" height="628" alt="快照包含 A、B、C、D 四个文件。分区裁剪排除 C，文件统计排除 A 和 D。读取 B 后保留订单 123，过滤掉订单 200。" loading="lazy" decoding="async" /></a>
  <figcaption>C 随整份 Manifest 跳过，A 和 D 被文件统计排除。B 进入读取，最后只返回订单 123 的付款记录。</figcaption>
</figure>

在 Spark 3.5.5 和 Iceberg 1.12.0 的实验中，我用相同谓词单独运行 Iceberg 的扫描规划，`ScanReport` 记录了 **4 份 Manifest，跳过 1 份 Manifest，在已打开的 Manifest 中跳过 2 份数据文件，最终规划 1 份数据文件**。Spark SQL 实际返回一行 `(123, paid, 2026-10-08 09:10:00)`。 [Iceberg 扫描指标](https://iceberg.apache.org/docs/latest/metrics-reporting/)

### 3. 从计划看下推，从指标看结果

这次 Spark 的 `EXPLAIN` 在 `BatchScan` 上列出了时间范围和订单号过滤，扫描上方也保留了 `Filter`。前者说明条件交给了 Iceberg 扫描，后者确保候选文件中只输出满足原始条件的行。例如 B 中订单 `200` 的时间在区间内，仍会被订单号条件排除。

要确认裁剪具体避开了多少读取工作，还需要看扫描指标。这里的 1 份候选文件来自 Iceberg 规划统计，1 行是 SQL 的实际输出。两者对应不同的阶段，区分开来才能看清扫描时间花在哪里。
