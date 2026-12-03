---
title: Iceberg（三）表的写入与提交
date: "2026-12-03T20:49:59+08:00"
slug: iceberg-table-write
summary: 从 Spark 写出 Parquet 到 Iceberg 原子提交快照，再用同一条 UPDATE 对比 Copy-on-Write 和 Merge-on-Read 产生的文件。
tags:
  - lakehouse
  - Iceberg
draft: false
---

上一篇跟着一条 SQL 看了快照如何变成扫描任务。这一篇把方向反过来：订单 `123` 从 `open` 改成 `paid`，Spark 会写出哪些文件，Iceberg 又在什么时候让查询看到这次更新？下文以 Spark 批量写入、Parquet 和 Iceberg 格式 v2 为例。 [上一篇：表的查询流程](/2026/12/03/iceberg-table-query/)

## 一、从写出文件到发布快照

### 1. Spark 写数据，Iceberg 记录文件

以 `INSERT INTO` 为例，Spark 先根据表的分区定义安排写入。按 `days(created_at)` 分区时，写入方从每行的创建时间算出日期。使用常见的 `hash` 分布方式，Spark 按分区值组织数据，再由各个任务写出相应的 Parquet 文件。分区值决定一行属于哪个表分区，任务划分和文件大小则决定这个分区最终有多少个文件。 [Spark 写入分布](https://iceberg.apache.org/docs/latest/spark-writes/#writing-distribution-modes)

任务完成后会把写出的文件信息交回提交方，包括路径、分区、记录数和可用的列统计。上一篇用来跳过文件的最小值、最大值等信息，就是随写入产生并记录到 Manifest 中的。提交方可以用这些信息组织新快照，无需重新扫描刚写出的 Parquet 来统计文件内容。 [Manifest 中的文件信息](https://iceberg.apache.org/spec/#manifests) · [Spark 批量追加实现](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkWrite.java#L296-L309)

### 2. 提交成功，写入才对查询可见

假设写入基于快照 S1，准备把文件 B 加进表。Iceberg 先组织描述文件变化的 Manifest，再生成新快照 S2 的 Manifest List，最后写出一份把 S2 记录为当前快照的表元数据。追加时，S2 还可以引用已有的 Manifest。此时文件和元数据已经写出，读者通过 Catalog 加载的仍是已经提交的表状态。 [快照与文件清单](https://iceberg.apache.org/spec/#snapshots) · [乐观并发](https://iceberg.apache.org/spec/#optimistic-concurrency)

最后一步是**原子地提交新的表元数据**。以 Metastore Catalog 为例，可以把这一步理解为：如果表依然指向写入方读到的旧元数据，就把指针换成新元数据。提交成功后，新加载表的查询就能选择 S2，之前已选定 S1 的扫描照样读 S1。 [表元数据与提交](https://iceberg.apache.org/spec/#table-metadata) · [Metastore 表的提交方式](https://iceberg.apache.org/spec/#metastore-tables)

<figure>
  <a href="/assets/images/iceberg-table-write/write-commit.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-write/write-commit.webp" width="1440" height="614" alt="先写出 Parquet，再准备 Manifest 和表元数据，提交成功后当前快照从 S1 切到 S2。" loading="lazy" decoding="async" /></a>
  <figcaption>Parquet 和清单可以提前写出。提交成功以后，表才把 S2 作为当前快照。</figcaption>
</figure>

### 3. 两个写入者同时提交时，哪些工作可以重用

假设两个作业都从 S1 开始，甲先提交了 S2。乙提交时发现表的当前元数据已经变化，就要刷新表并检查自己的操作能否加到 S2 上。举例来说，乙只是在追加另一批订单，验证通过后可以保留已经写好的数据文件，基于最新状态重新尝试提交。 [提交冲突与重试](https://iceberg.apache.org/spec/#commit-conflict-resolution-and-retry)

行级更新有额外的前提。假如乙已经读过文件 A、准备把它替换掉，而甲刚刚提交的快照已经移除了 A，乙就不能把原计划直接套到新状态。文件依赖和隔离级别决定验证能否通过。这个区别也解释了重试的两种成本：表的当前版本变化，有时只需重试元数据提交。更新所依赖的文件已变化时，可能需要重新选择数据并执行更新。 [冲突后的验证](https://iceberg.apache.org/docs/latest/reliability/#retry-validation) · [Spark 更新的隔离级别](https://iceberg.apache.org/docs/latest/configuration/#write-properties)

### 4. 更新一行会写出哪些文件

执行 `UPDATE` 时，Spark 需要先定位目标行。假如目标行和其他订单放在同一个 Parquet，Iceberg 可以用两种方式表达更新后的表状态。 [Spark UPDATE](https://iceberg.apache.org/docs/latest/spark-writes/#update) · [写入模式](https://iceberg.apache.org/docs/latest/configuration/#write-properties)

- **Copy-on-Write（COW）**：把受影响数据文件中的行写到新文件，更新命中的行，带上未命中的行。新快照把旧文件换成新文件，读者从新文件直接读取更新后的数据。
- **Merge-on-Read（MOR）**：这次 Spark v2 更新会把新行写进新的数据文件，同时写一份位置删除文件，指向旧文件里的旧行。新快照同时发布这两项变化。读者继续读取旧文件中的有效行，并用删除文件屏蔽旧版的目标行。 [Spark 位置删除写入](https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/spark/v3.5/spark/src/main/java/org/apache/iceberg/spark/source/SparkPositionDeltaWrite.java)

COW 的写入量和受影响文件的大小有关。MOR 能保留未变化的数据，读取时则多了应用删除信息的工作。这两种成本可以从同一条 SQL 提交后的文件变化里看出来。

## 二、把订单 123 改成 paid

### 1. 两张表写入同样的初始数据

用 Spark 3.5.5 和 Iceberg 1.12.0 准备两张同结构的订单表。它们用 `days(created_at)` 分区，分别把 `write.update.mode` 设为 `copy-on-write` 和 `merge-on-read`。和前两篇的事件表相比，这里的每一行表示一笔订单的当前状态，付款用 `UPDATE` 修改那一行。

每张表都把两条初始记录写进同一个 Parquet 文件。图中把两张表各自的初始文件都记作 A，它们各有自己的实际路径。

| order_id | 初始状态 | 创建时间（UTC） |
| --- | --- | --- |
| 123 | `open` | 2026-10-08 09:00 |
| 200 | `open` | 2026-10-08 09:10 |

分别执行下面两条更新。

```sql
UPDATE local.blog.orders_cow SET status = 'paid' WHERE order_id = 123;
UPDATE local.blog.orders_mor SET status = 'paid' WHERE order_id = 123;
```

### 2. 查看当前快照引用的文件

运行 `files` 元数据表查询，比较每次提交前后的文件路径和记录数。对这组格式 v2 的数据，`content = 0` 表示数据文件，`content = 1` 表示位置删除文件。 [Spark 文件元数据表](https://iceberg.apache.org/docs/latest/spark-queries/#inspecting-tables) · [文件内容类型](https://iceberg.apache.org/spec/#manifest-schema)

```sql
SELECT content, record_count, file_path FROM local.blog.orders_cow.files;
SELECT content, record_count, file_path FROM local.blog.orders_mor.files;
```

| 模式 | 更新后仍引用的旧数据文件 | 新增数据文件 | 新增删除文件 |
| --- | --- | --- | --- |
| COW | 无 | B，两行 | 无 |
| MOR | A，两行 | C，一行 | D，一条位置删除 |

<figure>
  <a href="/assets/images/iceberg-table-write/cow-mor.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-write/cow-mor.webp" width="1440" height="655" alt="上排的 COW 用 B 替换 A。下排的 MOR 保留 A，同时新增数据文件 C 和位置删除文件 D。" loading="lazy" decoding="async" /></a>
  <figcaption>图中右侧是更新后快照的有效文件集合。D 记录 A 中订单 123 的旧行位置。</figcaption>
</figure>

在 COW 表里，B 同时包含新状态的 `123` 和原样写回的 `200`。在 MOR 表里，C 只有更新后的 `123`。查询 `position_deletes` 可以看到 D 指向原文件 A。在这次实验中，目标行在 A 中的位置恰好是 `0`。这次改变的是 A 中那一行的可见性，A 里的订单 `200` 仍然有效。 [位置删除文件](https://iceberg.apache.org/spec/#position-delete-files)

### 3. 看修改怎样进入同一个提交

两张表的 `snapshots` 都出现了新的 `overwrite` 快照，且其 `parent_id` 都指向各自的初始写入快照。COW 的快照摘要记录新增一个、移除一个数据文件。MOR 的快照摘要记录新增一个数据文件和一个位置删除文件。快照操作名相同，文件变化却不同，所以判断写入路径时，直接对照文件和快照摘要更清楚。 [快照与操作类型](https://iceberg.apache.org/spec/#snapshots)

两个变化在同一个快照里一起发布，尤其对 MOR 很重要。如果查询只看到新行，还没有应用位置删除，就可能同时读到同一订单的 `open` 和 `paid`。实际提交后，新快照会同时给出数据文件 C 和删除文件 D。

### 4. 当前查询和历史查询看到什么

在两张表上查当前状态，结果都是 `(123, paid)` 和 `(200, open)`。切回各自更新前的快照，结果都是 `(123, open)` 和 `(200, open)`。COW 把 A 从**当前快照**移除，旧快照仍可以用它。MOR 的旧快照继续引用 A，当时的文件集合里还没有 D。

沿着这两次更新，可以把写入的三个时点分清：数据和删除文件先写出来，快照提交后变化才可见，历史快照保留期间旧文件还能参与读取。
