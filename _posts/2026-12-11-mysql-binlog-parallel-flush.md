---
title: MySQL Binlog Parallel Flush
description: 从组提交的 LOCK_log 瓶颈出发，分析多个提交组如何并行填充 Binlog 环形 Buffer，以及文件写入、持久化和引擎提交如何维持各自的顺序。
date: 2026-12-11 00:00:00 +0800
categories: [数据库, MySQL]
tags: [MySQL, Binlog, 组提交, 性能优化]
toc: true
published: false
---

## 背景

MySQL 8.0 对 InnoDB 的写入路径做了多项并行化优化。Redo Log 改用支持并发填充的 Buffer，写入和刷盘交给专用后台线程。InnoDB 也将锁系统的全局互斥锁拆分为分片锁，降低访问锁队列时的竞争。随着这些热点得到缓解，开启 Binlog 的高并发写入负载中，Binlog Group Commit（BGC）成了主要瓶颈。[Redo Log 并行化（WL#10310）](https://dev.mysql.com/worklog/task/?id=10310) · [InnoDB 锁系统分片](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-21.html) · [社区提案 #832](https://github.com/mysql/mysql-server/issues/832)

BGC 有两个主要瓶颈。

1. **Flush 阶段串行，限制高并发吞吐。** 一个提交组的 leader 持有 `LOCK_log`，逐个处理组内事务的 Binlog Cache，其他组必须等待。即使减少 Binlog 刷盘次数，这段工作也仍然串行。
2. **两次同步 I/O 串联，增加提交延迟。** 在 `innodb_flush_log_at_trx_commit=1`、`sync_binlog=1` 时，同一个提交组要先同步 Redo，再同步 Binlog 文件。组提交可以让多个事务分摊 I/O，但单组仍需等待这两次同步。

AliSQL 的 Binlog in Redo 提交路径结合了两项优化。多个组通过共享 Buffer 并行准备 Binlog，缓解 Flush 阶段的串行瓶颈。Binlog Events与事务的 prepare 记录一起持久化到 InnoDB Redo，Binlog 文件的同步交给后台线程。Binlog in Redo 在 RDS 8.0 和 RDS 8.4 上均默认开启。详情请参考官网文档：[Binlog In Redo](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/binlog-in-redo)。

Binlog In Redo 已经在 AliSQL 中开源，我们也已将这项功能贡献给 MySQL 社区。AliSQL 研发团队正与 MySQL 官方研发团队合作，推进这项功能合入 MySQL 社区版本。[AliSQL 开源实现](https://github.com/alibaba/AliSQL/blob/master/wiki/binlog-in-redo/binlog-in-redo-en.md) · [社区提案 #114](https://github.com/mysql/mysql-community/issues/114)

我们会将两项优化拆成两个功能，分别提交。

- [Binlog Parallel Flush（#832）](https://github.com/mysql/mysql-server/issues/832)
- [Binlog In Redo（#833）](https://github.com/mysql/mysql-server/issues/833)

目前 Binlog Parallel Flush 已进入设计评审。本文介绍它如何缓解组提交的串行瓶颈，并给出压测结果。后续会有一篇文章单独介绍 Binlog In Redo。[设计评审 PR #888](https://github.com/mysql/mysql-server/pull/888)

## BGC 的两个瓶颈在提交路径的什么位置

传统 BGC 将提交分为 Flush、Sync 和 Commit 三个阶段。不同组可以在不同阶段重叠执行。例如 A 组进入 Sync 后，B 组可以进入 Flush。但同一时刻只有一个组能在 `LOCK_log` 下执行 Flush。双 1 配置下，对同一个组来说，Redo 和 Binlog 同步仍然要先后完成。

![传统 BGC 的两个瓶颈。Flush 阶段持有 LOCK_log 串行处理提交组，同一组在双 1 配置下依次等待 Redo 和 Binlog 同步。](/assets/img/binlog-parallel-flush-bgc.svg)

图按同一个提交组的执行顺序绘制。Flush 阶段先等待引擎的 prepare 日志持久化，再处理组内的 Binlog Cache。Sync 阶段将 Binlog 文件同步到盘，然后才进入引擎 Commit。两次同步 I/O 属于不同阶段，但都处在这个提交组的关键路径上。[原始提交路径示意图](https://github.com/mysql/mysql-server/issues/833)

## Binlog Parallel Flush 的设计

把 Flush 拆成两段。**Flush Prepare** 在 `LOCK_log` 下确定顺序和文件位置。之后，各组 leader 可以并行填充共享 Buffer，由后台写线程按确定的顺序写入文件。后台同步线程负责 `fsync`。

### 给每个提交组预留一个文件区间

设计继续使用现有的 Flush 队列组队。Leader 取得 `LOCK_log` 后，为组内事务分配自动 GTID，计算逻辑时间戳和依赖信息，再根据事件的实际编码长度给整组预留一段连续的文件区间。这个区间也决定事件头里的 `end_log_pos`。

精确计算长度是并行的前提。例如 GTID 事件中采用变长编码的字段在跨过编码边界时会变长。如果预留时少算了一个字节，后续组的起点就会落在前一组的数据里。

预留的是文件位置。Buffer 本身是一块共享的环形内存，文件位置通过取模映射到 Buffer 偏移。假设 Buffer 容量为 `C`，后台已经写到了 `flushed_pos`，那么整个组的结束位置满足 `end <= flushed_pos + C` 时，leader 才能开始填充。这个条件保证环形 Buffer 回绕时，后面的组不会覆盖尚未写入文件的字节。等待空间的普通提交组已经释放了 `LOCK_log`。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

### 内存里可以乱序完成，文件里必须连续

假设 A、B、C 三个组按顺序拿到了文件区间，B 和 C 先填完，A 还没准备好。

```text
文件位置顺序    A              B              C
组是否就绪      等待           就绪           就绪
后台写线程      停在 A 的起点

A 就绪后        [ A           | B           | C ] → 顺序写入文件
```

组内的事件已经全部写入 Buffer，并且引擎日志达到该配置要求的准备条件后，leader 才把组标记为就绪。后台写线程从上次写入的位置开始，找到最长的一段连续就绪区间，将其写入 Binlog 文件。一旦遇到缺口就停止。这样，写线程可以合并多组数据，复制线程也只会看到完整的 Binlog 前缀。

这个例子也说明了并行刷写的一个限制。队首的组迟迟不能就绪时，后续组即使已经填完也得等着。写入位置不前进，环形 Buffer 就无法回收空间，更多 leader 会在 Buffer 前等待。

对于放不进 Buffer 的提交组，leader 等前面的组写完后，在 `LOCK_log` 下把这一组直接写入文件。该组之后仍按相同的写入或同步进度等待，再进入引擎提交。Buffer 大小因此决定哪些组能并行填充，并不限制事务大小。设计中的 `binlog_direct_write_groups` 和 `binlog_total_write_groups` 可以用来观察有多少组走了直接写入路径。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

### 写入、持久化和引擎提交是三个不同的进度

**写入文件。** 写线程推进已写入的位置，并释放相应的 Buffer 空间。此时文件内容可能仍在操作系统缓存里。

**同步到磁盘。** 独立的同步线程执行 `fsync`。当 `sync_binlog=1` 时，提交组等待同步完成，供 dump 线程读取的 Binlog 结束位置也在同步完成后推进。设计允许一次 `fsync` 覆盖多个已写入的组。组在 Flush Prepare 时记录是否需要等待同步，运行时修改 `sync_binlog` 不会改变这个组已经选定的等待条件。

**提交引擎事务。** 等待条件满足之后，leader 才推进组内事务的引擎提交。启用 `binlog_order_commits` 时，仍复用有序 Commit 阶段。关闭它时，不同组可以并行提交，引擎完成事务的顺序可以不同于 Binlog 文件顺序。文件中的事件、GTID 和依赖关系早在 Flush Prepare 时就已经确定下来。

对于 `sync_binlog=N`（`N > 1`），设计让提交组等待写入，由后台线程按组数或 `sync_binlog_interval` 触发同步。`sync_binlog=0` 也引入按时间触发的后台同步。间隔从上次同步完成后计算，实际时间还受 I/O 耗时和线程调度影响。按时间触发同步并不等同于每次提交都已持久化。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

## 性能效果

使用 sysbench `oltp_update_non_index` 比较两个 MySQL Community 26.10.0.1 构建。该负载更新非索引列。两组使用相同的实例规格、CPU 绑定和 Data 盘限额。

### 环境信息

| 项目 | 基准 | 对比 1 |
| --- | --- | --- |
| 检测版本 | `26.10.0-alios7-source-rpm` | `26.10.0-alios7-source-rpm` |
| 实例规格 | 64 核 / 256 GB | 64 核 / 256 GB |
| CPU cpuset | `48-95,144-159` | `48-95,144-159` |
| 内存限制 | 280 GiB | 280 GiB |
| Data 盘读、写 IOPS 上限 | 各 150,000 | 各 150,000 |
| Data 盘读、写带宽上限 | 各 3,500 MiB/s | 各 3,500 MiB/s |
| sysbench 版本 | `1.1.0-bb48afc` | `1.1.0-bb48afc` |

### 参数信息

| 参数 | 设置 |
| --- | --- |
| `sync_binlog` | `1` |
| `innodb_flush_log_at_trx_commit` | `1` |
| `binlog_order_commits` | `OFF` |
| `hwm` | `0` |

### 吞吐量对比

![oltp_update_non_index 分组柱状图，对比基准和对比 1 在 1 至 1024 线程下的吞吐量。](/assets/img/binlog-parallel-flush-throughput.svg)

| 并发线程数 | 基准 | 对比 1 | 对比 1 提升 |
| ---: | ---: | ---: | ---: |
| 1 | 5,956.82 | 5,197.06 | -12.75% |
| 8 | 31,530.15 | 35,490.42 | +12.56% |
| 16 | 53,459.23 | 61,885.78 | +15.76% |
| 32 | 87,784.87 | 106,495.92 | +21.31% |
| 64 | 119,751.43 | 171,758.77 | +43.43% |
| 128 | 141,167.57 | 225,104.06 | +59.46% |
| 256 | 166,542.63 | 283,590.05 | +70.28% |
| 512 | 183,989.45 | 334,901.64 | +82.02% |
| 1024 | 148,137.00 | 331,450.30 | +123.75% |

单线程下，对比 1 的吞吐量下降 12.75%，从 8 线程开始超过基准。128 线程时提升 59.46%，512 线程时提升 82.02%。从 512 增加到 1024 线程时，基准吞吐量由约 18.4 万降到约 14.8 万，对比 1 仍保持在约 33 万，因此相对增幅达到 123.75%。对比 1 的最高吞吐量出现在 512 线程。

测试记录未注明吞吐量单位。图表沿用原始吞吐量数值，结论限于这两个构建在该负载下的对比。
