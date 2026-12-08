---
title: Spark（二）Job、Stage 与 Shuffle
date: "2026-12-07"
slug: spark-sql-shuffle
summary: 从物理计划走到实际调度，用同一条订单汇总 SQL 看清 Job、Stage 和 Task 如何分工，以及 Shuffle 如何写出、读取和合并中间结果。
tags:
  - lakehouse
  - Spark
draft: false
---

上一篇的订单查询要按店铺汇总当天的付款。店铺 `101` 有两笔订单，20 元和 10 元，分别在两个 Parquet 文件里。读取这两个文件的任务可以各算一份局部和。要得出 30 元，还要让同一个任务读到这两份局部和。物理计划里的 `Exchange` 就负责这次重新分配。 [上一篇《Spark（一）SQL 的查询流程》](/2026/12/07/spark-sql-query/)

这一步把物理计划和实际调度连了起来。分组语义决定哪些记录必须汇到一起，Shuffle 决定数据怎么过去，调度器据此划分 Stage，再把每个 Stage 的工作交给一组 Task。

## 一、从物理计划到分布式执行

### 1. 最终聚合需要怎样的输入

分区是 Spark 在某一步计算中分配工作的一份数据。扫描分区回答「这一份输入从哪里读」，聚合关心的是「同一个分组的数据能否在同一份输入里读全」。同一家店的订单可以出现在多个文件里，两种划分自然会有差异。

局部 `HashAggregate` 只需要看自己的扫描分区。它按 `shop_id` 更新各店的局部和。最终 `HashAggregate` 要把这些局部和合并起来，因此要求同一个 `shop_id` 的局部结果在同一个下游分区。Spark 规划时会检查子算子已有的分区方式。如果它已经满足要求，记录可以直接传给下一个算子；如果不满足，Spark 可以插入 Shuffle Exchange。这条 SQL 就是在两个聚合之间插入了按店铺哈希分区的 `Exchange`。 [聚合计划源码](https://github.com/apache/spark/blob/v3.5.5/sql/core/src/main/scala/org/apache/spark/sql/execution/aggregate/AggUtils.scala) · [分布要求检查](https://github.com/apache/spark/blob/v3.5.5/sql/core/src/main/scala/org/apache/spark/sql/execution/exchange/EnsureRequirements.scala)

### 2. Driver 怎样把查询交给调度器

Spark SQL 在 Driver 上准备好物理计划。应用调用 `collect` 之类的 action 时，执行路径会把需要计算的分区交给 Spark 的调度器。调度器收到的一次计算请求称为 **Job**。同一次 SQL 执行可以包含多个 Job，本文的订单汇总在实验配置下用一个 Job 就完成了。 [Spark 集群运行架构](https://spark.apache.org/docs/3.5.8/cluster-overview.html) · [DAGScheduler 源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala)

Driver 上的 `DAGScheduler` 从结果往上找依赖，划出 **Stage**，确定哪些阶段可以先跑。就绪的 Stage 会生成一组 **Task**，由 `TaskScheduler` 调度到有空闲资源的 Executor。Executor 承担数据层面的工作，例如读文件、计算局部和、读写 Shuffle 块，再把任务状态或结果报给 Driver。 [Spark Job 调度](https://spark.apache.org/docs/3.5.8/job-scheduling.html) · [DAGScheduler 源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala)

### 3. Stage 划在哪，Task 有多少个

同一份输入依次经过扫描、过滤、投影和局部聚合，各步都能沿着当前分区继续做，所以这些算子可以由一个 Task 执行。这类可以按分区串起来执行的依赖称为**窄依赖**。到了 Shuffle，一个下游分区可能要读取多个上游分区的输出，Spark 在这里分出写和读两个阶段。对于本文的执行，**Shuffle Map Stage** 先写出中间数据，所需的上游输出都就绪后，**Result Stage** 才能读它们并产生结果。查询里有多个 Shuffle 时，中间某个 Stage 也可以先读前一个 Shuffle，再为下一个 Shuffle 写出数据。 [Stage 划分源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala)

同一个 Stage 里的 Task 执行相同的一段计算，每个 Task 处理一个分区。扫描有几个 Task，要看文件读取计划怎么切分数据。多个小文件可以给同一个 Task 读，可切分的大文件也能由多个 Task 分别读。本文最终阶段的 Task 数则由需要读取的 Shuffle 分区数决定。Executor 的数量和可用资源影响同一时刻能运行多少个 Task，资源用满时，剩余 Task 等前一批完成再运行。 [文件扫描分区](https://spark.apache.org/docs/3.5.8/sql-performance-tuning.html#other-configuration-options) · [Spark 集群运行架构](https://spark.apache.org/docs/3.5.8/cluster-overview.html)

<figure>
  <a href="/assets/images/spark-sql-shuffle/job-stages.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/spark-sql-shuffle/job-stages.webp" width="1440" height="627" alt="一个 Job 包含两个 Stage，左侧两个 Shuffle Map Task 写出中间结果，右侧四个 Result Task 读取各自的分区。" loading="lazy" decoding="async" /></a>
  <figcaption>本例的一个 Job 包含两个 Stage。前者按扫描分区运行两个 Task，后者按 Shuffle 分区运行四个 Task。</figcaption>
</figure>

### 4. Shuffle 写入时，数据还在上游

每个上游 Task 都用同一套规则计算目标分区。以 `hashpartitioning(shop_id, 4)` 为例，Spark 对店铺编号做哈希，再用正模得到 `0` 到 `3` 的分区号。只要店铺编号一样，无论来自哪个上游 Task，目标编号都一样。不同店铺也可能得到相同的分区号，最终聚合仍按实际的店铺编号维护各自的总额。 [Spark 哈希分区源码](https://github.com/apache/spark/blob/v3.5.5/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/plans/physical/partitioning.scala)

在 Spark 3.5 默认的 Sort Shuffle 路径里，每个上游 Task 把记录序列化后写到本地 Shuffle 数据文件。同一个目标分区的数据放在一段连续的字节范围里，索引文件保存这些范围的边界。一个上游 Task 就能用同一份数据文件为多个下游分区提供数据。上游成功后，Driver 记录这份输出的位置和各块的大小，供之后读取时查询。 [Shuffle 文件索引源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/shuffle/IndexShuffleBlockResolver.scala) · [MapOutputTracker 源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/MapOutputTracker.scala)

### 5. Shuffle 读取时，下游按分区拉取

下游 Task 已经知道自己负责哪个分区。它向 Spark 查询各个上游输出中属于该分区的数据块，再按位置拉取。数据块在本地时可以直接读，位于远端时就需要网络传输。一个下游 Task 可能从多个上游 Task 各读一块，再把读到的记录交给最终聚合。Driver 管理输出位置，数据块由下游 Task 从存放数据的一侧直接获取。 [MapOutputTracker 源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/MapOutputTracker.scala) · [Spark Shuffle](https://spark.apache.org/docs/3.5.8/rdd-programming-guide.html#shuffle-operations)

只要上游输出还在，下游 Task 重试时就能再次读取。如果一个 Executor 丢失后，它写出的块也不可用了，只重试下游 Task 仍拿不到输入。调度器可以先重跑缺失输出对应的上游 Task，再让下游 Stage 重试。 [Spark FetchFailed](https://downloads.apache.org/spark/docs/3.5.5/api/java/org/apache/spark/FetchFailed.html) · [DAGScheduler 源码](https://github.com/apache/spark/blob/v3.5.5/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala)

## 二、沿着订单 SQL 跑完两个 Stage

### 1. 输入和目标

沿用上一篇的两份 Parquet 和六条订单。文件 A 有店铺 `101` 的 20 元和店铺 `102` 的 7 元，文件 B 有店铺 `101` 的 10 元。另有三条订单被过滤，其中两条状态为 `open`，一条付款日期是前一天。现在要把三条符合条件的记录汇成两行店铺总额。

```sql
SELECT shop_id, SUM(amount) AS paid_amount
FROM order_events
WHERE event_day = DATE '2026-12-07'
  AND status = 'paid'
GROUP BY shop_id;
```

实验使用 Spark 3.5.5。两个文件各对应一个扫描分区，Shuffle 配置为四个分区，执行时关闭 AQE，方便把每个 Shuffle 分区和读取它的 Task 一一对应。这次执行实际跑了一个 Job，两个 Stage 分别完成了两个写入 Task 和四个读取 Task。

### 2. 先在物理计划里找到阶段的分界

物理计划从下往上读。下面保留主要算子，把 `Exchange` 两侧的工作标出来。计划里的 `ENSURE_REQUIREMENTS` 表示这个重分布是 Spark 为满足下游算子的分布要求添加的。

```text
HashAggregate [shop_id], sum                 ← Result Stage 合并局部和
└── Exchange hashpartitioning(shop_id, 4), ENSURE_REQUIREMENTS
    └── HashAggregate [shop_id], partial_sum ← Shuffle Map Stage
        └── Project [shop_id, amount]
            └── Filter [日期和付款状态]
                └── FileScan parquet
```

SQL 只写了一次 `SUM(amount)`。计划把它分成两次计算，因为各扫描分区可以先独立求和，再合并局部结果。过滤和投影排在 Shuffle 前面，后续只处理已付款的当天订单，继续往聚合传递的列只有店铺和金额。

### 3. 两个上游 Task 写出三条中间结果

读 A 的 Task 扫到三条订单，留下两条，分别得到店铺 `101` 的 20 元、店铺 `102` 的 7 元。读 B 的 Task 也扫到三条订单，留下店铺 `101` 的 10 元。这份数据里，每个扫描分区内符合条件的订单恰好是每家店一条，所以局部聚合的输入和输出都是三条。

对这两个店铺编号计算 `pmod(hash(shop_id), 4)`，实测得到 `101 → 0`、`102 → 2`。读 A 的 Task 写出给分区 `0` 和 `2` 的两个块，读 B 的 Task 只写出给分区 `0` 的非空块。下面这张表横着看是一次写入，竖着看就是后续一次读取。

| 上游 Task 的输入 | 写给分区 0 | 写给分区 1 | 写给分区 2 | 写给分区 3 |
| --- | --- | --- | --- | --- |
| 文件 A | `(101, 20)` | 空 | `(102, 7)` | 空 |
| 文件 B | `(101, 10)` | 空 | 空 | 空 |

<figure>
  <a href="/assets/images/spark-sql-shuffle/shuffle-routing.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/spark-sql-shuffle/shuffle-routing.webp" width="1440" height="627" alt="文件 A 写出店铺 101 的 20 元和店铺 102 的 7 元，文件 B 写出店铺 101 的 10 元。分区 0 收到 20 和 10，分区 2 收到 7，分区 1 和 3 为空。" loading="lazy" decoding="async" /></a>
  <figcaption>从文件 A 和 B 得到的两条 101 局部和写进同一个目标分区，读取分区 0 的 Task 会同时读到它们。</figcaption>
</figure>

### 4. 四个下游 Task 交回两行结果

负责分区 `0` 的 Task 按上游输出位置找到两个块，分别读到 `(101, 20)` 和 `(101, 10)`，最终聚合得到 `(101, 30)`。负责分区 `2` 的 Task 只读文件 A 对应的上游输出，得到 `(102, 7)`。两个空分区也各自启动了一个 Task，读取和输出均为零。

| Shuffle 分区 | 实测读取记录数 | 最终输出 `(shop_id, paid_amount)` |
| --- | ---: | --- |
| `0` | 2 | `(101, 30)` |
| `1` | 0 | 空 |
| `2` | 1 | `(102, 7)` |
| `3` | 0 | 空 |

这次用 `collect` 取结果，Driver 收回各 Result Task 的输出。店铺总额在 Executor 的最终聚合里就已经算好，Driver 收到的是两条完整的结果行。这里按分区展示结果，SQL 若需要按店铺编号排列，可以显式写 `ORDER BY shop_id`。实测的三条 Shuffle 记录全部从本地读取，远程读取量为零。在集群中，读取的路径取决于块存放的位置。 [Spark 结果收集源码](https://github.com/apache/spark/blob/v3.5.5/sql/core/src/main/scala/org/apache/spark/sql/execution/SparkPlan.scala) · [Spark ORDER BY](https://spark.apache.org/docs/3.5.8/sql-ref-syntax-qry-select-orderby.html)

### 5. 同一条 SQL，为什么会写出不同数量的记录

把店铺 `101` 的 10 元订单从 B 挪到 A，再执行同一条 SQL。总订单数、过滤后行数和两个店铺的总额都一样。现在 A 可以先把 20 元和 10 元加成 30 元，写给分区 `0` 的只剩一条局部和。分区 `2` 仍收到店铺 `102` 的 7 元。

| 店铺 101 的两笔付款 | 过滤后记录数 | 实测 Shuffle 写出记录数 | 实测分区 0 读取记录数 |
| --- | ---: | ---: | ---: |
| 分在两个扫描分区 | 3 | 3 | 2 |
| 放在同一个扫描分区 | 3 | 2 | 1 |

对这里的 `SUM`，每个上游 Task 为自己遇到的每个分组写出一份局部和。同一个店铺在单个扫描分区内重复得越多，局部聚合就越能减少传输的记录。同一个店铺分散在越多扫描分区里，最终聚合就有越多份局部和要读。

### 6. 从例子看 Shuffle 的开销

上游写出的数据越多，序列化、磁盘读写和跨机器传输的开销通常也越大。每个 Task 负责一个读取分区时，最多从每个上游输出取一块。目标分区增多时，更多 Task 有机会分摊数据，所有 Task 合计要取的小块也可能更多，还可能像本例一样分出空分区。每个 Task 实际要读多少数据，最终由写出的记录落在哪些分区决定。 [Spark Shuffle 开销](https://spark.apache.org/docs/3.5.8/rdd-programming-guide.html#performance-impact)

查询还要等读得最慢的 Task 完成，因而总量相同的一批数据，分布方式也会影响完成时间。如果数据集中在少数分区，读这些分区的 Task 可能拖长整个 Stage。这就是数据倾斜在 Shuffle 读取端的表现。哈希分区保证同一店铺能汇在一起，分区之间是否均匀还要看实际的键分布。

沿着 `Exchange` 读一遍计划，就能把三个问题连起来。上游 Task 交出的是订单明细还是局部结果，分区规则把它们分到哪里，下游 Task 还要做什么计算。下一篇把这条线延伸到 Join，看两张表的记录怎样按连接键来到同一个 Task。
