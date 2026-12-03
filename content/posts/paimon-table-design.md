---
title: Paimon（一）表的基础与文件结构
date: "2026-11-09T09:01:00+08:00"
slug: paimon-table-design
summary: 跟着订单 123 的创建和付款，从建表走到磁盘上的两个 Parquet 文件，看快照、Manifest 和 LSM Tree 如何组织它们。
tags:
  - lakehouse
  - Paimon
draft: false
---

> Paimon 系列 · [表的查询流程](/2026/11/09/paimon-table-query/) · [表的写入流程](/2026/11/09/paimon-table-write/)

一笔订单从 `open` 变成 `paid`，用 SQL 查只会看到付款后的状态。但在 Paimon 主键表里，两次写入可以落成两个 Parquet 文件，旧的 `open` 仍然在。先建一张表，再沿着这两次提交看看文件放在哪儿、谁决定读取哪些文件。

## 创建订单表

下面使用 Paimon 2.1 和 Spark SQL，假设已配置名为 `paimon` 的 Catalog 及 SQL 扩展。 [Spark 快速开始](https://paimon.apache.org/docs/2.1/spark/quick-start/)

```sql
USE paimon.default;

CREATE TABLE orders (
    dt STRING,
    id BIGINT,
    status STRING,
    amount INT
) PARTITIONED BY (dt)
TBLPROPERTIES (
    'primary-key' = 'dt,id',
    'bucket' = '2',
    'bucket-key' = 'id',
    'merge-engine' = 'deduplicate'
);

INSERT INTO orders (dt, id, status, amount)
VALUES ('2026-10-08', 123, 'open', 10);

INSERT INTO orders (dt, id, status, amount)
VALUES ('2026-10-08', 123, 'paid', 10);
```

两条记录都用 `('2026-10-08', 123)` 标识这笔订单。`deduplicate` 会保留最新整行，所以 `orders` 适合回答订单现在是什么状态。如果想知道这笔订单经历了哪些变化，可以用同样的列建一张 Append 表。下面两条输入表示两次独立的事件，查询 `order_events` 时都会读到。 [主键表](https://paimon.apache.org/docs/2.1/primary-key-table/) · [Append 表](https://paimon.apache.org/docs/2.1/append-table/)

```sql
CREATE TABLE order_events (
    dt STRING,
    id BIGINT,
    status STRING,
    amount INT
) PARTITIONED BY (dt);

INSERT INTO order_events (dt, id, status, amount)
VALUES ('2026-10-08', 123, 'open', 10),
       ('2026-10-08', 123, 'paid', 10);
```

## 从表名找到订单文件

执行 `USE paimon.default` 后，两条 `INSERT INTO orders` 都会通过 `paimon` 这个 Catalog 找到 `default` 数据库里的订单表。以默认的文件系统布局为例，两次提交后，`orders` 的目录可能如下。这里简化了文件名和 ID，假设保存 `open` 的 A 和保存 `paid` 的 B 都还在。 [Catalog 与 Schema](https://paimon.apache.org/docs/2.1/concepts/basic-concepts/#catalog-and-schema) · [数据文件布局](https://paimon.apache.org/docs/2.1/concepts/spec/datafile/)

```text
orders/
├── schema/
│   └── schema-0
├── snapshot/
│   ├── snapshot-1
│   └── snapshot-2
├── manifest/
│   ├── manifest-list-…
│   └── manifest-…
└── dt=2026-10-08/
    └── bucket-0/
        ├── data-a-0.parquet
        └── data-b-0.parquet
```

建表语句里的列、主键和分区定义保存在 `schema/schema-0` 这份 JSON 中。付款更新改变了数据，所以产生新快照，两次提交仍可以沿用同一个 Schema。以后即使把 `status` 改名，数据文件也保留写出时的 Schema ID，读取端可以通过未改变的字段 ID 对应旧文件里的列。 [Schema 规范](https://paimon.apache.org/docs/2.1/concepts/spec/schema/)

为什么 A 和 B 都在同一个桶目录下？`PARTITIONED BY (dt)` 先把两条记录放进建单日期对应的分区，`bucket-key = id` 再用相同的哈希把它们路由到同一个固定桶。即使在第二天付款，也要沿用订单的建单日期。如果把付款日写进 `dt`，完整主键就变了，表里可以同时存在两条 `123`。 [主键表数据分布](https://paimon.apache.org/docs/2.1/primary-key-table/data-distribution/)

<figure>
  <a href="/assets/images/paimon-table-design/partition-buckets.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-design/partition-buckets.webp" width="1536" height="1024" alt="orders 表有两个日期分区，每个分区下有两个桶" loading="lazy" decoding="async" /></a>
  <figcaption>同一个日期内，创建和付款记录按相同的订单 ID 进入同一个桶。示意图由 AI 生成。</figcaption>
</figure>

去看 `order_events` 的目录，也可能看到 `bucket-0`。它的建表语句没有指定固定桶，普通的 bucket-unaware Append 布局同样可以使用这个目录，写入并行度无需受固定桶数约束。反过来，如果把 `orders` 建成动态桶主键表，Paimon 会用索引记录订单分到哪个桶。目录的名字相似，选择它的方式取决于建表时的布局。 [分桶方式](https://paimon.apache.org/docs/2.1/concepts/spec/datafile/#bucket)

## 付款以后，快照怎样选中文件

设 `snapshot-1` 对应创建订单后的表状态，当时只有 A。第二次写入生成 B，`snapshot-2` 就可以同时包含 A 和 B。两个快照共用同一份 A。以后 Compaction 用 C 替换 A 和 B，新的快照会引用 C，历史快照还可以继续使用原来的文件。仅读目录，三份文件可能同时存在。要知道某次查询能看到哪些文件，得从它选中的快照出发。 [Snapshot](https://paimon.apache.org/docs/2.1/concepts/spec/snapshot/)

打开 `snapshot-2` 这份 JSON，会看到它引用的 Schema ID，以及基准和增量的 **Manifest List**。Manifest List 列出要用的 **Manifest**，而 Manifest 才逐项记录数据文件的 `ADD` 和 `DELETE`。在这个例子里，读者从清单恢复出已有的 A 和本次新增的 B。以后整理文件时，清单也可以记录移除 A、B 并加入 C。这里的 `DELETE` 表示文件从该快照的有效文件集合里移除，文件本身还能留给历史快照。 [Manifest](https://paimon.apache.org/docs/2.1/concepts/spec/manifest/) · [快照与文件生命周期](https://paimon.apache.org/docs/2.1/concepts/basic-concepts/#follow-a-record-through-snapshots)

<figure>
  <a href="/assets/images/paimon-table-design/table-composition.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-design/table-composition.webp" width="1254" height="1254" alt="快照引用 Schema 和 Manifest List，Manifest List 通过 Manifest 找到按分区和桶组织的数据文件" loading="lazy" decoding="async" /></a>
  <figcaption>从付款后的快照出发，读者沿清单找到 A 和 B，再用相应的 Schema 解释文件里的记录。示意图由 AI 生成。</figcaption>
</figure>

默认的 Manifest List 和 Manifest 使用 Avro。Paimon 在 Manifest 中还保存文件所在的分区、桶、层级和统计信息。例如查 `id = 123` 时，主键范围完全不包含 `123` 的文件可以提前跳过。启用相关功能后，快照也可以引用供增量读取的变更日志，或通过索引清单找到标记文件内失效行位置的 Deletion Vector（DV）。 [Manifest](https://paimon.apache.org/docs/2.1/concepts/spec/manifest/) · [变更日志文件](https://paimon.apache.org/docs/2.1/concepts/spec/datafile/#changelog-file) · [Deletion Vectors](https://paimon.apache.org/docs/2.1/concepts/spec/tableindex/#deletion-vectors)

## A 和 B 怎样组成一个桶的 LSM Tree

A、B 是互相独立的 Parquet 文件。Paimon 要能看出里面的 `open` 和 `paid` 属于同一个键，还要知道哪个版本应该保留。因此，虽然两张表可以使用相同的 Parquet 编码，主键表会比普通 Append 表多写一些列。这里省略分区列 `dt`，只看与桶内归并有关的部分。 [数据文件规范](https://paimon.apache.org/docs/2.1/concepts/spec/datafile/#data-file)

| 表 | Parquet 物理列示意 |
| --- | --- |
| `order_events` | `id`、`status`、`amount` |
| `orders` | `_KEY_id`、`_SEQUENCE_NUMBER`、`_VALUE_KIND`、`id`、`status`、`amount` |

读到 A 和 B 时，可以用 `_KEY_id` 对上同一个 `123`，用 `_SEQUENCE_NUMBER` 区分内部版本顺序，按 `_VALUE_KIND` 识别记录表达的是新增、删除还是其他变化。实际物理列也受配置影响。例如主键文件满足 thin mode 条件时，可以从值列取回键，省去重复的 `_KEY_id`。 [数据文件规范](https://paimon.apache.org/docs/2.1/concepts/spec/datafile/#data-file) · [Sequence 与 Row Kind](https://paimon.apache.org/docs/2.1/primary-key-table/sequence-rowkind/)

一个桶如果有很多订单，每次更新都去改原文件，写入成本会很高。Paimon 先把新记录按主键排序，刷成 **L0** 文件。假设 A 和 B 都是刚刷出的文件，它们各自有序，每个都算一个 *sorted run*，也就是一组按主键有序的数据。两个 L0 run 的主键范围可以重叠，所以 `123` 可以同时在 A 和 B 中。 [Sorted Runs](https://paimon.apache.org/docs/2.1/primary-key-table/#sorted-runs)

后续 Compaction 可以把重叠的版本合到高层。同一高层中的数据合起来是一个 run，文件的主键范围互不重叠。比如 L1 的两个文件分别覆盖 `[100, 159]` 和 `[160, 220]`，找 `123` 时只需考虑前一个。同时，后续付款更新仍可以写出一个包含 `123` 的 L0 文件。每个桶中，**从 L0 接收新版本、再将有序文件归并到高层**的这套组织方式，就是 Paimon 主键表的 **LSM Tree（Log-Structured Merge Tree）**。 [Sorted Runs](https://paimon.apache.org/docs/2.1/primary-key-table/#sorted-runs) · [Compaction](https://paimon.apache.org/docs/2.1/primary-key-table/compaction/)

<figure>
  <a href="/assets/images/paimon-table-design/lsm-levels.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/paimon-table-design/lsm-levels.webp" width="1536" height="1024" alt="两个 L0 文件都含有主键 123，归并后形成主键范围互不重叠的高层文件" loading="lazy" decoding="async" /></a>
  <figcaption>新旧两个版本可以先留在 L0 的不同 run 中，Compaction 再把它们整理到高层。示意图由 AI 生成。</figcaption>
</figure>

A 和 B 所在的层记录在元数据里，它们本身用什么格式则由 `file.format` 决定，默认是 Parquet。也可以用 `file.format.per.level = 0:avro` 指定新刷出的 L0 文件使用 Avro，其他未单独配置的层写新文件时沿用表的格式。 [文件格式选项](https://github.com/apache/paimon/blob/release-2.1/paimon-api/src/main/java/org/apache/paimon/CoreOptions.java#L338-L362)

## 查看实际文件

执行下面的 SQL，可以检查当前快照引用的数据文件。同一个桶里，`file_format` 表示文件用哪种格式保存，`level` 和主键范围则能帮我们判断它位于哪个 run、是否与其他文件重叠。具体能看到几个文件，取决于写入后 Compaction 是否已经提交。也可以在 `orders$snapshots` 里对照最近几次提交。 [Files 系统表](https://paimon.apache.org/docs/2.1/concepts/system-tables/#files-table) · [Snapshots 系统表](https://paimon.apache.org/docs/2.1/concepts/system-tables/#snapshots-table)

```sql
SELECT `partition`, bucket, level, file_format, min_key, max_key, file_path
FROM `orders$files`
ORDER BY `partition`, bucket, level, file_path;
```

## 总结

订单付款后，目录里的 A 和 B 可以同时存在。通过 Catalog 找到表，再沿着付款快照的 Manifest，读者才能确定哪些文件属于这次读取。对这张主键表，同一个桶里的文件按主键组织成 LSM Tree，所以旧值和新值即使分布在不同层，也能在下一次查询时合成一笔订单。 [下一篇：表的查询流程](/2026/11/09/paimon-table-query/)
