---
title: MySQL Binlog Parallel Flush
description: 从组提交的 LOCK_log 瓶颈出发，分析多个提交组如何并行填充 Binlog 环形缓冲区，以及文件写入、持久化和引擎提交如何维持各自的顺序。
date: 2026-12-11 00:00:00 +0800
categories: [数据库, MySQL]
tags: [MySQL, Binlog, 组提交, 性能优化]
toc: true
published: false
---

一台 64 核的服务器，打开 Binlog 后不断增加写入线程，为什么事务吞吐量会提前见顶？即使把 `sync_binlog` 调大、减少 Binlog 的刷盘次数，问题也可能依然存在。要解释这个现象，需要先看组提交的 Flush 阶段里，哪些操作在持有 `LOCK_log` 时执行。

本文分析 Libing Song 和 Genze Wu 提交的 Binlog Parallel Flush 设计。下文的执行流程和系统变量均以设计评审稿为准，PR 目前还在评审中。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888) · [需求 #832](https://github.com/mysql/mysql-server/issues/832)

## 组提交为什么还会卡在 Flush 阶段

传统的 Binlog 组提交把 `ordered_commit()` 分成三个阶段。一个提交组由一个 leader 负责推进，组内其他会话作为 follower 等待。

| 阶段 | 主要操作 |
| --- | --- |
| Flush | 处理引擎日志的刷写，为事务分配 GTID，把组内各事务的 Binlog Cache 格式化后写入 Binlog 文件。 |
| Sync | 按 `sync_binlog` 的配置同步 Binlog 文件。 |
| Commit | 提交存储引擎事务，更新 GTID 状态，并执行提交相关的 hook。 |

三个阶段可以形成流水线。A 组在 Sync 阶段时，B 组已经可以进入 Flush 阶段。不过，同一时间只有一个组的 leader 能在 `LOCK_log` 下处理 Flush。组提交减少了 I/O 次数，组内逐个处理 Binlog Cache 的工作仍然由一个线程串行执行。高并发下，即使存储还有余量，后续提交组也会排在这个线程后面。

哪些操作必须串行？文件偏移、自动 GTID、`sequence_number` 和 `last_committed` 都要按 Binlog 顺序确定。一旦确定了每组的字节范围，不同组就可以同时格式化事件，把数据复制到各自的缓冲区。并行刷写主要缩短的就是这段工作占用 `LOCK_log` 的时间。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

## 给每个提交组预留一个文件区间

设计继续使用现有的 Flush 队列组队。Leader 取得 `LOCK_log` 后，为组内事务分配自动 GTID，计算逻辑时间戳和依赖信息，再根据事件的实际编码长度给整组预留一段连续的文件区间。这个区间也决定事件头里的 `end_log_pos`。

精确计算长度是并行的前提。例如 GTID 事件中采用变长编码的字段在跨过编码边界时会变长。如果预留时少算了一个字节，后续组的起点就会落在前一组的数据里。

预留的是文件位置。缓冲区本身是一块共享的环形内存，文件位置通过取模映射到缓冲区偏移。假设缓冲区容量为 `C`，后台已经写到了 `flushed_pos`，那么整个组的结束位置满足 `end <= flushed_pos + C` 时，leader 才能开始填充。这个条件保证环形缓冲区回绕时，后面的组不会覆盖尚未写入文件的字节。等待空间的普通提交组已经释放了 `LOCK_log`。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

## 内存里可以乱序完成，文件里必须连续

假设 A、B、C 三个组按顺序拿到了文件区间，B 和 C 先填完，A 还没准备好。

```text
文件位置顺序    A              B              C
组是否就绪      等待           就绪           就绪
后台写线程      停在 A 的起点

A 就绪后        [ A           | B           | C ] → 顺序写入文件
```

组内的事件已经全部写入缓冲区，并且引擎日志达到该配置要求的准备条件后，leader 才把组标记为就绪。后台写线程从上次写入的位置开始，找到最长的一段连续就绪区间，将其写入 Binlog 文件。一旦遇到缺口就停止。这样，写线程可以合并多组数据，复制线程也只会看到完整的 Binlog 前缀。

这个例子也说明了并行刷写的一个限制。队首的组迟迟不能就绪时，后续组即使已经填完也得等着。写入位置不前进，环形缓冲区就无法回收空间，更多 leader 会在缓冲区前等待。

对于放不进缓冲区的提交组，leader 等前面的组写完后，在 `LOCK_log` 下把这一组直接写入文件。该组之后仍按相同的写入或同步进度等待，再进入引擎提交。缓冲区大小因此决定哪些组能并行填充，并不限制事务大小。设计中的 `binlog_direct_write_groups` 和 `binlog_total_write_groups` 可以用来观察有多少组走了直接写入路径。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

## 写入、持久化和引擎提交是三个不同的进度

**写入文件。** 写线程推进已写入的位置，并释放相应的缓冲区空间。此时文件内容可能仍在操作系统缓存里。

**同步到磁盘。** 独立的同步线程执行 `fsync`。当 `sync_binlog=1` 时，提交组等待同步完成，供 dump 线程读取的 Binlog 结束位置也在同步完成后推进。设计允许一次 `fsync` 覆盖多个已写入的组。组在 Flush Prepare 时记录是否需要等待同步，运行时修改 `sync_binlog` 不会改变这个组已经选定的等待条件。

**提交引擎事务。** 等待条件满足之后，leader 才推进组内事务的引擎提交。启用 `binlog_order_commits` 时，仍复用有序 Commit 阶段。关闭它时，不同组可以并行提交，引擎完成事务的顺序可以不同于 Binlog 文件顺序。文件中的事件、GTID 和依赖关系早在 Flush Prepare 时就已经确定下来。

对于 `sync_binlog=N`（`N > 1`），设计让提交组等待写入，由后台线程按组数或 `sync_binlog_interval` 触发同步。`sync_binlog=0` 也引入按时间触发的后台同步。间隔从上次同步完成后计算，实际时间还受 I/O 耗时和线程调度影响。按时间触发同步并不等同于每次提交都已持久化。[设计 PR #888](https://github.com/mysql/mysql-server/pull/888)

## 压测结果

Issue #832 给出了 64 核、256 GB 服务器上的 CPU 密集型 sysbench 结果。测试使用 8 张表，每张 100 万行。下表取自原始图表中的 128 和 512 线程两组数据，百分比表示相对基线的吞吐增幅。

| 持久化设置（Binlog / InnoDB） | 负载 | 128 线程 | 512 线程 |
| --- | --- | ---: | ---: |
| `1000 / 2` | `oltp_update_non_index` | +41.86% | +75.58% |
| `1000 / 2` | `oltp_write_only` | +8.91% | +28.87% |
| `1 / 1` | `oltp_update_non_index` | +21.49% | +39.50% |
| `1 / 1` | `oltp_write_only` | +17.31% | +29.29% |

两种持久化设置下都观察到了吞吐量提升，增幅随负载和并发度变化。这些数据来自提案中的测试环境。设计还把低并发回归、256 线程下的 P99 提交延迟、有序提交和大事务列为单独的验收项目，吞吐图本身无法回答这些问题。[Issue #832 压测图](https://github.com/mysql/mysql-server/issues/832) · [PR #888 验收条件](https://github.com/mysql/mysql-server/pull/888/files)

## 后续方案为什么还要把 Binlog 写进 Redo

最初的社区提案把两个瓶颈放在一起讨论。第一个是 Flush 阶段串行造成的吞吐瓶颈。第二个是双 1 配置下，同一次提交需要先持久化引擎的 prepare 状态，再同步 Binlog 文件，两次同步 I/O 都会增加提交延迟。[社区提案 #114](https://github.com/mysql/mysql-community/issues/114) · [社区讨论 #126](https://github.com/mysql/mysql-community/discussions/126)

#832 通过缩短 `LOCK_log` 的持锁时间提高并发度。`sync_binlog=1` 时，事务仍然要等 Binlog 文件同步。依赖它的 #833 提议将 Binlog 事件和事务的 prepare 记录一起持久化到 InnoDB Redo，再由后台线程同步 Binlog 文件。若发生崩溃，恢复流程从 Redo 补齐尚未持久化到 Binlog 文件的事件。前一个方案处理的是多个提交组如何并发推进，后一个方案处理的是一次提交需要等待几次同步 I/O。[Deferred Binlog Sync with Redo Protection #833](https://github.com/mysql/mysql-server/issues/833)
