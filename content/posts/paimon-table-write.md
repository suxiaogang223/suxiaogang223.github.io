---
title: Paimon（三）表的写入流程
date: "2026-11-09T09:03:00+08:00"
slug: paimon-table-write
summary: 回到订单 123 付款前，跟踪一次更新怎样写成 L0 文件、提交快照，再被 Compaction 整理或被删除记录覆盖。
tags:
  - lakehouse
  - Paimon
draft: false
---

> Paimon 系列 · [上一篇：表的查询流程](/2026/11/09/paimon-table-query/) · [下一篇：行标识与 Data Evolution](/2026/11/18/paimon-data-evolution/)

上一篇查到订单 `123` 的状态是 `paid`，因为新文件 B 里的版本盖过了旧文件 A 里的 `open`。现在回到只有 A 的时候，看看付款这条变化怎样变成 B。 [示例表与第一次写入](/2026/11/09/paimon-table-design/)

## 付款怎样写成 B

第一篇的第二条 `INSERT INTO` 已经带了订单的完整新值，可以直接交给主键表。假如应用只知道要把状态改成 `paid`，也可以用下面的 Spark SQL 替代那条写入。Spark 先找出匹配的订单，再产生更新后的记录，金额还是 `10`。 [Spark UPDATE](https://paimon.apache.org/docs/2.1/spark/sql-write/#update-table)

```sql
UPDATE orders
SET status = 'paid'
WHERE dt = '2026-10-08' AND id = 123;
```

付款沿用原来的 `dt` 和 `id`，因此进入 A 所在桶的写缓冲。缓冲里通常还有其他订单。刷出时，Paimon 按主键和版本顺序处理，同一批里有多条 `123` 就先按表的合并规则整理，再和其他键一起写到新的 L0 文件 B。A 继续保留原有记录。 [写缓冲刷出实现](https://github.com/apache/paimon/blob/release-2.1/paimon-core/src/main/java/org/apache/paimon/mergetree/MergeTreeWriter.java)

## B 写完以后，查询什么时候能看到它

文件 B 可能已经落盘，但如果付款的快照还没有成功发布，查询仍会选到只有 A 的状态。Spark 批写会汇总各写入任务的结果再提交。Flink 流写也可能提前刷出文件，由成功完成的 checkpoint 协调发布。当付款对应的新快照正式可读，下一次查询才会看到 A 和 B，并归并出 `paid`。MOR 下，这个提交可以先于后台 Compaction。 [Snapshot](https://paimon.apache.org/docs/2.1/concepts/spec/snapshot/) · [流式写入与 checkpoint](https://paimon.apache.org/docs/2.1/learn-paimon/small-files/)

<figure>
  <a href="/assets/images/paimon-table-write/write-lifecycle.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-write/write-lifecycle.webp" width="1254" height="1254" alt="记录按桶路由，排序后刷出 L0 文件并发布快照，后台 Compaction 的结果可由后续快照发布" loading="lazy" decoding="async" /></a>
  <figcaption>MOR 下，刷出文件、发布快照和发布 Compaction 结果可以发生在不同时刻。示意图由 AI 生成。</figcaption>
</figure>

如果 B 准备好时，另一个任务刚提交了别的订单，Paimon 会用更新后的表状态重新校验这批变化。只要变更仍然兼容，写入就可以接着提交。对 Compaction 也是如此，但如果两个任务都准备替换 A 和 B，其中一个先提交以后，另一个准备替换的输入就已经不再有效。单独重试快照发布解决不了这个文件冲突。 [并发控制](https://paimon.apache.org/docs/2.1/concepts/concurrency-control/)

## 什么时候把 A 和 B 换成 C

先提交 B 让付款尽早可见，也把跨文件归并的工作留给了查询。如果后续订单更新一直这样写，同一桶会不断积累需要一起读的 run。Paimon 的 Universal Compaction 根据 run 数量、大小比例和空间放大挑选合并范围。它可以先整理几个小 run，让较大的文件晚一点重写。需要整理整个桶时，Full Compaction 会把该桶的 run 合到最高层。 [Compaction](https://paimon.apache.org/docs/2.1/primary-key-table/compaction/) · [UniversalCompaction 源码](https://github.com/apache/paimon/blob/release-2.1/paimon-core/src/main/java/org/apache/paimon/mergetree/compact/UniversalCompaction.java)

假设一次 Compaction 选中了 A 和 B。它也按主键归并，遇到 `123` 的两个版本时应用同一套规则，再把 `paid` 写进 C。完成提交后，当前查询可以直接使用 C 中的版本。对那些范围没有重叠、也满足其他条件的文件，Paimon 还可以只改层级元数据，省掉重写。 [文件归并与升层源码](https://github.com/apache/paimon/blob/release-2.1/paimon-core/src/main/java/org/apache/paimon/mergetree/compact/MergeTreeCompactTask.java)

流写时，checkpoint 密、每个桶收到的数据少，刷出的 B 这类文件就可能很小。即使每次写出的文件并不小，如果新 run 产生得比 Compaction 整理得更快，同一个键也可能要从很多文件里找。前一种情况要看每批数据怎样分散，后一种要看归并有没有跟上。 [流式写入与小文件](https://paimon.apache.org/docs/2.1/learn-paimon/small-files/)

## 删除订单后，C 会消失吗

假设 `123` 的付款版本已经整理到 C。现在删除这笔订单。 [Spark DELETE](https://paimon.apache.org/docs/2.1/spark/sql-write/#delete-from-table)

```sql
DELETE FROM orders
WHERE dt = '2026-10-08' AND id = 123;
```

在这张 MOR 表里，删除可以再写成一条 L0 记录。`_VALUE_KIND` 表示这是删除。下一次点查即使读到 C 里的 `paid`，也会因为更新的删除记录而不返回 `123`。只要 C 里的旧版本还需要被遮住，删除标记就不能丢。等一次 Compaction 同时处理了这个键的相关旧版本，才能把旧行和删除标记一起从新结果里省掉。 [删除记录的文件形态](https://paimon.apache.org/docs/2.1/learn-paimon/understand-files/)

同一笔删除在其他布局下可以更早落实到文件。Copy-on-Write（COW）可以通过完整合并重写受影响的桶。启用 Deletion Vector 的 Merge-on-Write（MOW）可以继续使用 C，但在写入侧找到旧行的位置，比如第 `42` 行，并在 DV 中把这个位置标为失效。查询读取 C 时跳过这行。无论哪种布局，只要保留的历史快照还引用 C，文件本身就不能回收。 [表模式](https://paimon.apache.org/docs/2.1/primary-key-table/table-mode/) · [Lookup Compaction](https://paimon.apache.org/docs/2.1/primary-key-table/compaction/#lookup-compaction)

<figure>
  <a href="/assets/images/paimon-table-write/dv.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-write/dv.webp" width="1536" height="1024" alt="删除旧记录时，重写文件可以直接省略该行，保留文件则可把旧行位置写入 DV" loading="lazy" decoding="async" /></a>
  <figcaption>图中的 42 是特定文件内从 0 开始的行位置。示意图由 AI 生成。</figcaption>
</figure>

## 如果付款消息里只有状态

上面的付款记录带了整行，所以 `deduplicate` 可以用新版覆盖旧版。假如支付服务只发来 `('paid', NULL)`，财务服务在此之前发过 `(NULL, 7)`，情况就不同了。以初始值 `('open', 10)` 开始，仍用 `deduplicate` 会得到 `('paid', NULL)`。如果 `7` 是财务服务确认后的新金额，用 `partial-update` 可以各自更新非空字段，得到 `('paid', 7)`。 [Merge Engines](https://paimon.apache.org/docs/2.1/primary-key-table/merge-engine/) · [Partial Update](https://paimon.apache.org/docs/2.1/primary-key-table/merge-engine/partial-update/)

如果 `7` 表示要累计的一笔金额，就可以用 `aggregation` 给金额配 `sum`、给状态配 `last_non_null_value`，得到 `('paid', 17)`。此时重复投递金额会再加一次。如果这张表的用途是保留订单第一次出现时的样子，`first-row` 则会一直保留 `('open', 10)`。 [Aggregation](https://paimon.apache.org/docs/2.1/primary-key-table/merge-engine/aggregation/) · [First Row](https://paimon.apache.org/docs/2.1/primary-key-table/merge-engine/first-row/)

付款也可能比建单消息先到。用 `deduplicate` 时，如果输入带源端版本，可以配置 `sequence.field`。这样即使版本为 `1` 的 `open` 晚于版本为 `2` 的 `paid` 到达，归并仍能按业务顺序保留 `paid`。 [Sequence 与 Row Kind](https://paimon.apache.org/docs/2.1/primary-key-table/sequence-rowkind/)

## 下游怎样收到从 open 到 paid 的变化

上一篇的增量查询能读到付款这次提交。假如还有个下游任务维护各状态的订单数，它收到 `paid` 时，还得从 `open` 的计数里减掉一单。默认的 `changelog-producer = none` 不生成完整的更新前后记录，需要旧值时可以由下游按键维护。 [Changelog Producer](https://paimon.apache.org/docs/2.1/primary-key-table/changelog-producer/)

如果源端 CDC 已经给出 `open` 和 `paid` 的完整变化，`input` 可以把这两条记录转交下游。如果源只发了新的 `paid`，`lookup` 可以在 Compaction 时查到旧值，补出前后两行。如果下游可以等一次完整合并，`full-compaction` 会比较两次完整合并的状态，拿到期间的净变化，中间发生的几个状态就可能被合并掉。 [Changelog 的生成方式](https://paimon.apache.org/docs/2.1/primary-key-table/changelog-producer/#choose-a-producer)

## 总结

订单付款先写出 B，提交快照后读者才看到 `paid`。Compaction 再用 C 整理 A 和 B 的版本，省掉查询时的一部分归并。之后即使删除了订单，C 也可能继续留给历史快照。跟着这笔订单走完一圈，可以区分三个时间点：文件什么时候写出、变化什么时候可见、旧文件什么时候可以回收。 [下一篇：行标识与 Data Evolution](/2026/11/18/paimon-data-evolution/)
