---
title: Paimon（二）表的查询流程
date: "2026-11-09T09:02:00+08:00"
slug: paimon-table-query
summary: 追踪订单 123 的一次查询，看 Spark 如何选出候选 Parquet、归并 open 和 paid 两个版本，再读到付款前的状态。
tags:
  - lakehouse
  - Paimon
draft: false
---

> Paimon 系列 · [上一篇：表的基础与文件结构](/2026/11/09/paimon-table-design/) · [下一篇：表的写入流程](/2026/11/09/paimon-table-write/)

第一篇写了两次订单 `123`。假设付款刚提交，旧文件 A 仍有 `open`，新文件 B 已经有 `paid`。这时查 `orders` 会返回一行 `(123, 'paid', 10)`。把同一条查询换到 `order_events`，则会读到两条事件。下面只跟踪主键表的 Merge-on-Read（MOR）查询，看它从两个物理版本里怎样选出一行。 [建表与示例数据](/2026/11/09/paimon-table-design/) · [Merge On Read](https://paimon.apache.org/docs/2.1/primary-key-table/table-mode/#merge-on-read)

```sql
SELECT id, status, amount
FROM orders
WHERE dt = '2026-10-08' AND id = 123;
```

## 用订单号排除无关文件

普通批量查询默认选最新快照。这里选到了付款后的快照，即使查询期间又有人提交退款，这次仍然沿用已选定的文件集合。`dt` 把查找范围缩到建单当天。`id` 又恰好是这张表的完整固定桶键，Paimon 可以算出目标桶。去掉日期条件，其他分区仍可能有同一个 `id`。 [Spark 批量查询](https://paimon.apache.org/docs/2.1/spark/sql-query/#batch-query) · [主键过滤与数据裁剪](https://paimon.apache.org/docs/2.1/primary-key-table/query-performance/#data-skipping-by-primary-key-filter)

假设目标桶里还有其他订单的文件。下面四个文件的主键范围可以直接从 Manifest 读到。A 和 B 是第一篇的两个 L0 文件，D 和 E 来自此前的整理。

| 文件 | 层级 | `id` 范围 | 查询 `id = 123` 时的判断 |
| --- | --- | --- | --- |
| A | L0 | `[100, 159]` | 候选，包含旧版 `open`。 |
| B | L0 | `[119, 149]` | 候选，包含新版 `paid`。 |
| D | L1 | `[160, 220]` | 范围不相交，规划时跳过。 |
| E | L1 | `[110, 131]` | 范围覆盖 `123`，但实际上没有这一行。 |

Paimon 不用打开 D 就能排除它。E 则说明范围命中只代表文件**可能**包含这个键。打开候选文件后，如果主键条件可以下推，Parquet Reader 还能按 row group 统计跳过部分数据。在这个例子里，A、B 和 E 的范围重叠，规划器要把需要一起归并的输入放进同一个扫描任务（split）。桶里其他互不重叠的范围可以分开读，所以一个桶也能有多个扫描任务。 [文件统计裁剪源码](https://github.com/apache/paimon/blob/release-2.1/paimon-core/src/main/java/org/apache/paimon/operation/KeyValueFileStoreScan.java#L117-L165) · [Parquet 谓词下推](https://parquet.apache.org/docs/file-format/bloomfilter/) · [Paimon 查询性能](https://paimon.apache.org/docs/2.1/primary-key-table/query-performance/)

## 读到 A 和 B 后，为什么只返回 paid

Reader 沿着各个有序输入向前读。Paimon Java 的一种实现用最小堆比较各路当前的主键。遇到 `123` 时，E 没有对应记录，A 和 B 则各贡献一个版本。Reader 根据内部序列确定 B 更新，`deduplicate` 就留下 B 的整行。即使查询只投影 `status`，这里也还得读出归并所需的键、序列和记录类型，最后才只返回用户选的列。 [归并 Reader 源码](https://github.com/apache/paimon/blob/release-2.1/paimon-core/src/main/java/org/apache/paimon/mergetree/compact/SortMergeReaderWithMinHeap.java) · [Sequence 与 Row Kind](https://paimon.apache.org/docs/2.1/primary-key-table/sequence-rowkind/)

现在给原查询再加一个 `AND status = 'open'`，结果应该为空。若扫描时因为 B 只有 `paid` 就先把它扔掉，归并阶段只剩 A，反而会错把旧的 `open` 返回。对这次 MOR 查询，`id` 可以用来找候选版本，`status` 要等两个版本归并完再判断。等 A、B 的版本已经提前合在一个文件里，这一步的跨文件归并就可以省掉。 [Merge On Read](https://paimon.apache.org/docs/2.1/primary-key-table/table-mode/#merge-on-read)

<figure>
  <a href="/assets/images/paimon-table-query/query-flow.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-query/query-flow.webp" width="1254" height="1254" alt="MOR 查询按快照和主键裁剪文件，将 A 和 B 的同键版本归并，再过滤状态" loading="lazy" decoding="async" /></a>
  <figcaption>A 和 B 都参与同键归并，筛选状态时只看合并后的那一行。示意图由 AI 生成。</figcaption>
</figure>

## 把点查改成范围统计

如果要核对当天一段订单号的金额，可以把 `id = 123` 换成范围。查询仍能跳过其他日期，但连续的订单号通常分散在多个哈希桶，各桶需要分别做文件裁剪和归并。 [Spark 查询优化](https://paimon.apache.org/docs/2.1/spark/sql-query/#query-optimization)

```sql
SELECT COUNT(*) AS order_count, SUM(amount) AS total_amount
FROM orders
WHERE dt = '2026-10-08' AND id BETWEEN 100 AND 199;
```

只使用第一篇的两次写入时，结果是 `(1, 10)`。把表换成 `order_events` 则得到 `(2, 20)`。这个差异来自计数的对象：查询 `orders` 时，A 和 B 要先归成一笔订单，随后才参与 `COUNT` 和 `SUM`。 [Paimon 查询性能](https://paimon.apache.org/docs/2.1/primary-key-table/query-performance/)

## 回看付款前，或者只看这次变化

当前状态是 `paid`。如果想确认付款前是不是 `open`，可以先查 `orders$snapshots`，再指定创建订单后的快照。下面用 `1` 代表那个快照 ID。Spark 3.3+ 支持这类历史查询，前提是相应快照和文件仍被保留。 [Spark Time Travel](https://paimon.apache.org/docs/2.1/spark/sql-query/#batch-time-travel) · [Snapshots 系统表](https://paimon.apache.org/docs/2.1/concepts/system-tables/#snapshots-table)

```sql
SELECT snapshot_id, commit_kind, commit_time
FROM `orders$snapshots`
ORDER BY snapshot_id;

SELECT id, status, amount
FROM orders VERSION AS OF 1
WHERE dt = '2026-10-08' AND id = 123;
```

上面会读到当时的订单状态 `open`。如果下游已经消费到这个快照，只想接收之后发生的付款，就可以做增量查询。假设付款对应快照 `2`，下面的 Spark SQL 扩展函数读的是 `(1, 2]` 之间的变化。能否直接拿到更新前的 `open`，取决于写入侧的 changelog 配置。 [Spark 批量增量读](https://paimon.apache.org/docs/2.1/spark/sql-query/#batch-incremental) · [Changelog Producer](https://paimon.apache.org/docs/2.1/primary-key-table/changelog-producer/)

```sql
SELECT id, status, amount
FROM paimon_incremental_query('orders', 1, 2);
```

## 总结

查订单 `123` 时，快照决定可以看到哪次提交，主键条件帮忙排除无关文件。只要 A 和 B 仍包含同一订单的不同版本，查询就要先归并出 `paid`，再判断状态条件或计算金额。选付款前的快照时，B 还没有参与读取，结果自然是 `open`。 [下一篇：表的写入流程](/2026/11/09/paimon-table-write/)
