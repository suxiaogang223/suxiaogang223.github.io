---
title: Spark（一）SQL 的查询流程
date: "2026-12-07T14:47:30+08:00"
slug: spark-sql-query
summary: 先了解 Spark 在数据系统里负责什么，再跟着一条订单汇总 SQL，从逻辑计划走到实际执行。
tags:
  - lakehouse
  - Spark
draft: false
---

**Spark 是一种分布式计算引擎。** 它可以从 Parquet 文件、Iceberg 表或关系数据库读数据，把扫描、过滤、聚合等工作分给多个任务，最后返回结果或写回数据源。Spark SQL 是其中处理结构化数据的一部分，负责把 SQL 转成这些任务所执行的计划。 [Spark 的运行架构](https://spark.apache.org/docs/3.5.8/cluster-overview.html) · [Spark SQL 数据源](https://spark.apache.org/docs/3.5.8/sql-data-sources.html)

以 PostgreSQL 这类传统关系数据库为例，表、索引、查询执行和事务都由数据库管理。查订单 `123` 当前是什么状态，可以用订单号索引定位记录。到了 Spark，查询和数据的组织通常由不同层负责。比如读取 Iceberg 表时，表格式记录每个快照有哪些文件，Iceberg 的扫描规划选出候选文件，Spark 再安排任务读取和计算。要写回 Iceberg，Spark 可以发起更新，文件变化是否成为可见的表版本，由 Iceberg 的快照提交机制决定。 [PostgreSQL 索引](https://www.postgresql.org/docs/current/indexes.html) · [PostgreSQL 事务](https://www.postgresql.org/docs/current/tutorial-transactions.html) · [Iceberg 查询流程](/2026/12/03/iceberg-table-query/) · [Iceberg 写入与提交](/2026/12/03/iceberg-table-write/)

两边执行 SQL 时都会生成并优化计划。这里选一个适合看清 Spark 分工的例子：从订单明细中筛出当天已付款的记录，按店铺汇总金额。实验中的 `order_events` 是 Spark 在两份普通 Parquet 文件上注册的临时视图。

```sql
SELECT shop_id, SUM(amount) AS paid_amount
FROM order_events
WHERE event_day = DATE '2026-12-07'
  AND status = 'paid'
GROUP BY shop_id;
```

下面沿着这条 SQL，看 Spark 怎样选出要读的列，再把各个任务的局部结果合起来。最后用 Spark UI 核对实际执行。

## 一、一条 SQL 怎样变成可执行的计划

### 1. 解析时识别操作，分析时绑定表和列

解析器把 SQL 文本转成一棵逻辑计划树。对这条查询来说，树里已经能看出「从订单表读数据、按条件过滤、再分组求和」的结构。此时 `order_events` 还只是个名字，`amount` 对应哪一列、是什么类型，都要留到分析阶段确定。

分析器找到 `order_events` 的定义，把 `shop_id`、`amount` 等名称绑定到具体字段，并确定每个表达式的类型。比如输入的 `amount` 是 `BIGINT`，分析后的输出也能看到 `paid_amount: bigint`。如果把列名拼错，语法仍可能解析成功，但分析器会在解析列引用时发现错误。 [Spark SQL 的 EXPLAIN](https://spark.apache.org/docs/3.5.8/sql-ref-syntax-qry-explain.html)

### 2. 逻辑优化调整哪些数据需要往下传

分析后的计划已经表达了查询语义。Spark SQL 的优化器接下来会改写计划，尽量减少后续工作。例如过滤之后，汇总只需要 `shop_id` 和 `amount`，所以可以在过滤和聚合之间加一层投影，让日期、状态两列在用过后退出数据流。订单编号从头到尾用不上，扫描时就可以省掉。

读计划时，值得分清两个问题：「扫描时需要读哪些列」和「过滤后还要把哪些列交给聚合」。`event_day`、`status` 没出现在最终结果里，但在读取阶段仍有用，因为 Spark 需要它们判断 `WHERE`。 [Spark SQL 数据源](https://spark.apache.org/docs/3.5.8/sql-data-sources.html) · [Spark 计划生成流程](https://github.com/apache/spark/blob/v3.5.5/sql/core/src/main/scala/org/apache/spark/sql/execution/QueryExecution.scala)

### 3. 物理计划决定用什么算子执行

逻辑计划里只有一个「按店铺求和」的聚合节点。这次实际选出来的是两级 `HashAggregate`。第一级在各个输入分区内计算局部和。假如店铺 `101` 在两个输入分区里分别有 20 元和 10 元，两边就各产生一条店铺 `101` 的中间结果。

第二级聚合要把这两条中间结果加到一起，所以 Spark 在两个聚合之间安排了一个 `Exchange`，按 `shop_id` 的哈希重新分配数据。这样，同一家店的中间结果就会交给同一个下游分区。一个逻辑聚合之所以会变成两个物理算子，原因就在这里。 [Spark EXPLAIN 中的聚合示例](https://spark.apache.org/docs/3.5.8/sql-ref-syntax-qry-explain.html#examples)

<figure>
  <a href="/assets/images/spark-sql-query/sql-planning.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/spark-sql-query/sql-planning.webp" width="1440" height="615" alt="Spark SQL 先解析文本，再分析并绑定表和列，随后优化逻辑计划并生成物理计划。" loading="lazy" decoding="async" /></a>
  <figcaption>从左到右，Spark 解析 SQL、绑定表和列、改写逻辑计划，最后选择物理算子。图中节点是通用示意。</figcaption>
</figure>

### 4. 执行时还可以用运行统计调整计划

Driver 组织任务，Executor 扫描数据并运行这些算子。每个任务处理其中一部分输入，遇到需要重新分配数据的地方，再将中间结果交给后续阶段。下一篇会专门讲 Job、Stage、Task 和 Shuffle 的关系。 [Spark 应用运行架构](https://spark.apache.org/docs/3.5.8/cluster-overview.html)

启用自适应查询执行（AQE）时，Spark 可以在运行中使用已产生的统计调整后续计划。例如当 Shuffle 产出的数据很少，Spark 可以让一个读取任务处理多个相邻的 Shuffle 分区。执行前的 `EXPLAIN` 适合看最初选了什么，运行后的 Spark UI 则能看实际采用的计划和算子指标。 [Spark 自适应查询执行](https://spark.apache.org/docs/3.5.8/sql-performance-tuning.html#adaptive-query-execution)

## 二、跟着一笔付款汇总看实际执行

### 1. 两个 Parquet 文件，六条订单

实验用 Spark 3.5.5，将下面两批订单分别写入两个 Parquet 文件，并注册为临时视图 `order_events`。金额用整数表示，两笔符合条件的店铺 `101` 订单特意放在不同文件里。

| 文件 | order_id | shop_id | status | amount | event_day |
| --- | ---: | ---: | --- | ---: | --- |
| A | 123 | 101 | paid | 20 | 2026-12-07 |
| A | 125 | 102 | paid | 7 | 2026-12-07 |
| A | 126 | 101 | open | 99 | 2026-12-07 |
| B | 127 | 101 | paid | 10 | 2026-12-07 |
| B | 128 | 102 | paid | 8 | 2026-12-06 |
| B | 129 | 103 | open | 5 | 2026-12-07 |

执行开篇的查询，实际结果是店铺 `101` 合计 30 元，店铺 `102` 合计 7 元。店铺 `103` 没有符合条件的订单，因此结果中没有这个分组。

### 2. 把 SQL 对到四层计划

在同一条 SQL 前加上 `EXPLAIN EXTENDED`，可以看到四个阶段。下面是实测计划里最容易对应回 SQL 的几项。 [EXPLAIN EXTENDED](https://spark.apache.org/docs/3.5.8/sql-ref-syntax-qry-explain.html#parameters)

| 阶段 | 这条 SQL 的观察结果 |
| --- | --- |
| Parsed Logical Plan | 树里已有 `Aggregate`、`Filter`，表仍显示成 `UnresolvedRelation [order_events]`。 |
| Analyzed Logical Plan | `order_events` 已解析为 Parquet 上的临时视图，输出类型为 `shop_id: int, paid_amount: bigint`。 |
| Optimized Logical Plan | `Filter` 之上出现 `Project [shop_id, amount]`，只有分组列和金额继续传给聚合。 |
| Physical Plan | 出现 `FileScan parquet`、`Filter`、两级 `HashAggregate` 和中间的 `Exchange`。 |

看物理计划时，可以先从底部的扫描节点往上读。下面保留了主要算子，省略了内部 ID 和细节。

```text
HashAggregate (sum)
└── Exchange (hashpartitioning(shop_id, 4))
    └── HashAggregate (partial_sum)
        └── Project (shop_id, amount)
            └── Filter (日期和付款状态)
                └── FileScan parquet
```

`FileScan` 的 `ReadSchema` 包含店铺、状态、金额和日期四列，没有读取订单编号。日期和状态的等值条件也出现在 `PushedFilters` 中，说明 Spark 将它们交给了 Parquet 读取层。打开了几个文件、扫描返回几行，接下来用实际运行指标核对。

<figure>
  <a href="/assets/images/spark-sql-query/sql-aggregation.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/spark-sql-query/sql-aggregation.webp" width="1440" height="613" alt="订单先经过扫描和过滤，再局部求和，通过 Exchange 按店铺重分布，最后合并为各店铺的金额。" loading="lazy" decoding="async" /></a>
  <figcaption>图按数据流向排列。店铺 101 的两笔金额先分别求和，经 Exchange 汇到一起，最终合计为 30 元。</figcaption>
</figure>

### 3. 用 Spark UI 核对每层输出

执行查询后，在 Spark UI 的 SQL 详情页对照算子。下表是这次运行记录的实际指标。

| 算子 | Spark UI 指标 |
| --- | --- |
| Scan parquet | 读取 2 个文件，输出 6 行。 |
| Filter | 保留 3 条当天已付款的订单。 |
| 局部 HashAggregate | 输出 3 条中间结果。其中店铺 101 有两条，店铺 102 有一条。 |
| Exchange | 写出并读回 3 条 Shuffle 记录。 |
| 最终 HashAggregate | 输出 2 行，每家符合条件的店铺一行。 |

初始计划里的 `Exchange` 目标是 4 个 Shuffle 分区。实际执行后，最终计划出现了 `AQEShuffleRead coalesced`，SQL UI 也记录了 1 个合并后的读取分区。这次只有 3 条中间结果，AQE 调整了下游怎么读取它们。用这一页就能把三件事对起来：Spark 计划执行哪些算子，运行中做了什么调整，各算子实际处理了多少行。 [Spark UI 的 SQL 指标](https://spark.apache.org/docs/3.5.8/web-ui.html#sql-metrics)
