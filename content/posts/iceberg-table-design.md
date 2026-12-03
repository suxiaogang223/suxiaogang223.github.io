---
title: Iceberg（一）表的基础与文件结构
date: "2026-12-03T17:58:50+08:00"
slug: iceberg-table-design
summary: 从 Catalog、表元数据和快照讲到 Manifest 与数据文件，再用两次订单事件写入验证 Iceberg 怎样读出不同版本的表。
tags:
  - lakehouse
  - Iceberg
draft: false
---

一张 Iceberg 表要回答三个问题：有哪些列，数据存在哪些文件里，某次查询应该看到哪些文件。数据文件保存行，表元数据和文件清单回答其余问题。本文先介绍格式 v2 的表结构，再用两次写入看看每层文件怎样变化。

## 一、Iceberg 表的构成

### 1. Catalog 从表名找到表元数据

引擎从 Catalog 加载表。对读取来说，Catalog 提供的关键信息是**当前该打开哪份表元数据**。这个入口随 Catalog 的实现而异。例如 Hadoop Catalog 有自己的文件命名和查找规则，元数据服务也可以直接保存表的元数据位置。

表元数据是一份 JSON，包含表的 schema、分区定义、表属性、保留的快照和当前快照 ID。查询当前表时，引擎从这里选出当前快照。要查询历史版本，引擎可以改用这份元数据里仍保留的旧快照。 [表元数据](https://iceberg.apache.org/spec/#table-metadata) · [文件系统表与 Metastore 表](https://iceberg.apache.org/spec/#file-system-tables)

### 2. Schema 和分区定义怎样解释文件

Schema 除了列名和类型，还给每列分配一个 **字段 ID**。例如把 `status` 改名为 `event_status` 后，字段 ID 可以保持原样，引擎就能用它在旧文件中找到对应列。这样，改名可以通过更新表元数据完成，已有数据文件仍能继续读取。

分区定义负责把原始列的值转换成分区值。例如按 `days(event_time)` 分区时，写入方从时间戳算出所属日期，读者可以用原始时间列上的过滤条件推导要查哪些分区。每套分区定义有自己的 **spec ID**，所以表调整分区方式之后，旧文件依然可以按写入时的定义读取。字段 ID 和 spec ID 怎样支持表的演进，后面会单独展开。 [列投影](https://iceberg.apache.org/spec/#column-projection) · [分区定义与演进](https://iceberg.apache.org/spec/#partitioning)

### 3. 数据什么时候进入一个快照

快照描述某次数据提交后**完整的表状态**，包含快照 ID、提交时间以及指向文件清单的引用。一次追加只写新增的数据文件，新快照可以继续引用旧快照中仍然有效的文件。创建一个新快照时，已经写好的数据文件和 Manifest 都可以被复用。

写出文件与发布表状态是两个时点。写入方先准备数据文件、清单和新表元数据，再把新的表元数据原子地提交为当前版本。提交成功后，新加载的查询才会选到新快照。表元数据的版本变化也可能只涉及表定义或属性，例如建空表时已经写出了元数据，此时还没有数据快照。 [快照](https://iceberg.apache.org/spec/#snapshots) · [提交与冲突处理](https://iceberg.apache.org/spec/#commit-conflict-resolution-and-retry)

<figure>
  <a href="/assets/images/iceberg-table-design/metadata-versions.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-design/metadata-versions.webp" width="1440" height="600" alt="创建空表时没有数据快照，两次追加分别提交新快照和新表元数据。" loading="lazy" decoding="async" /></a>
  <figcaption>以 Hadoop Catalog 为例，<code>v1.metadata.json</code> 对应空表，<code>v2.metadata.json</code> 和 <code>v3.metadata.json</code> 分别选中 S1、S2。三份 JSON 的表格式版本都是 v2。</figcaption>
</figure>

### 4. 两级文件清单分别记录什么

读者选定快照以后，沿着 **Snapshot → Manifest List → Manifest → 数据文件或删除文件** 找到要读的内容。快照记录在 JSON 里，Manifest List 和 Manifest 在格式 v2 下分别存成 Avro 文件。

- **Manifest List** 每项对应一份 Manifest，记录它的路径、分区摘要和文件计数。查询限定在某一天时，规划器可以通过摘要先跳过日期范围不相交的 Manifest。
- **Manifest** 每项对应一个文件，记录文件路径、分区值、记录数，以及可用的列统计。规划器读完候选 Manifest 后，还能通过单个文件的统计判断它是否可能匹配。文件条目的状态也会告诉读者，该文件是否仍属于这一版本。
- **数据文件** 保存实际的行。格式 v2 的行级删除还可以由独立的**删除文件**表达，由单独的 Manifest 跟踪。读者读取数据时会应用与该文件适配的删除信息。下面的追加例子只会产生数据文件。 [Manifest List](https://iceberg.apache.org/spec/#manifest-lists) · [Manifest](https://iceberg.apache.org/spec/#manifests) · [删除文件](https://iceberg.apache.org/spec/#delete-formats)

## 二、跟着一笔订单看两次提交

### 1. 创建事件表并写入两条记录

订单 `123` 上午九点创建，十分钟后付款。我们用 Spark SQL 建一张事件表，把两个动作分别追加进去。表使用 Iceberg 格式 v2，以 Parquet 保存数据，并从 `event_time` 计算每天的分区值。两次写入发生在同一天，所以它们进入同一个分区。 [隐藏分区](https://iceberg.apache.org/docs/latest/partitioning/) · [Spark 写入](https://iceberg.apache.org/docs/latest/spark-writes/)

```sql
CREATE TABLE local.blog.order_events (
    order_id BIGINT,
    status STRING,
    event_time TIMESTAMP
) USING iceberg
PARTITIONED BY (days(event_time))
TBLPROPERTIES ('format-version' = '2', 'write.format.default' = 'parquet');

INSERT INTO local.blog.order_events VALUES
    (123, 'open', TIMESTAMP '2026-10-08 09:00:00');

INSERT INTO local.blog.order_events VALUES
    (123, 'paid', TIMESTAMP '2026-10-08 09:10:00');
```

`order_id` 是普通业务列，两次 `INSERT INTO` 各自保留了一条事件。第二次写入完成后，查询订单 `123` 会看到 `open` 和 `paid` 两行。要弄清楚两行分别来自哪里，可以先看两次提交留下的元数据。

### 2. 从目录和快照表对上两次提交

在这次 Hadoop Catalog 实验中，`local.blog.order_events` 解析到仓库目录下的 `blog/order_events/`。下面是写入后的实际布局，Avro 和 Parquet 文件名做了简写。

```text
order_events/
├── metadata/
│   ├── v1.metadata.json     建空表
│   ├── v2.metadata.json     当前快照为 S1
│   ├── v3.metadata.json     当前快照为 S2
│   ├── snap-….avro          两份 Manifest List，L1 和 L2
│   └── …-m0.avro            两份 Manifest，M1 和 M2
└── data/
    └── event_time_day=2026-10-08/
        ├── A.parquet        open
        └── B.parquet        paid
```

前半部分的元数据示意图，在这个表里就对应 `metadata/` 下的三份 JSON。再查 `snapshots` 元数据表，可以确认两次追加各产生了一份快照。第二次提交的 `parent_id` 指向 S1，两条记录里的 `manifest_list` 分别指向 L1 和 L2。 [Spark 元数据表](https://iceberg.apache.org/docs/latest/spark-queries/#inspecting-tables)

| 快照 | snapshot_id | parent_id | operation |
| --- | --- | --- | --- |
| S1 | 720932480032308340 | NULL | append |
| S2 | 6000402614037871152 | 720932480032308340 | append |

这里的快照 ID 取自实测。判断谁先谁后，看的是父子关系。判断表当前选中哪一份，看的是最新表元数据里的 `current-snapshot-id`。

### 3. 为什么第二次提交仍然读得到第一份文件

S1 的 Manifest List L1 引用 M1，再由 M1 指向保存 `open` 的文件 A。第二次追加写出文件 B 和它的 Manifest M2。L2 同时引用 M1 和 M2，所以 S2 仍能读到 A，同时也能读到新增的 B。共用的是同一个 M1 路径和同一份文件 A。

<figure>
  <a href="/assets/images/iceberg-table-design/snapshot-references.webp" target="_blank" rel="noopener noreferrer"><img src="/assets/images/iceberg-table-design/snapshot-references.webp" width="1440" height="627" alt="上排的快照 S1 经 L1 和 M1 读取文件 A。下排的快照 S2 经 L2 读取 M1 和 M2，因此可以读到文件 A 和 B。" loading="lazy" decoding="async" /></a>
  <figcaption>蓝色是 S1 的引用链，绿色是 S2 的引用链。向上的箭头标出两者共用的 M1。</figcaption>
</figure>

这条向上的箭头可以直接核对。在 `all_manifests` 元数据表里，M1 的 `path` 相同，但 `reference_snapshot_id` 有两条，分别是 S1 和 S2。M2 只出现在 S2 下。再查当前表的 `files`，可以看到 A 和 B 都属于同一天的分区，各包含一行。 [Spark 元数据表](https://iceberg.apache.org/docs/latest/spark-queries/#inspecting-tables)

### 4. 文件都在同一目录，为什么旧快照少一行

现在用相同的订单条件查询两次。第一条读取当前快照 S2，第二条通过 `VERSION AS OF` 选择第一次提交的快照 S1。 [Spark 历史查询](https://iceberg.apache.org/docs/latest/spark-queries/#time-travel-queries-with-sql)

```sql
SELECT order_id, status, event_time
FROM local.blog.order_events
WHERE order_id = 123
ORDER BY event_time;

SELECT order_id, status, event_time
FROM local.blog.order_events VERSION AS OF 720932480032308340
WHERE order_id = 123
ORDER BY event_time;
```

| 查询版本 | 引用的文件 | 返回的状态 |
| --- | --- | --- |
| 当前快照 S2 | A、B | `open`、`paid` |
| 历史快照 S1 | A | `open` |

查 S1 时，文件 B 仍和 A 放在一起。读取范围由 S1 的清单决定，只有 A 会参与查询。这也解释了历史查询的保留条件：快照和它引用的文件都还可用时，才能读到当时的表状态。下一篇会沿用这张表，加上时间范围和列过滤，看看引擎如何在已经选定的文件集合里继续缩小扫描范围。
