---
title: 'MySQL DROP TABLE: Performance Problems and Optimizations'
description: How dropping an InnoDB table can block writes across a MySQL instance, and how AliSQL and MySQL 8.0 reduce the impact.
date: 2026-12-11 14:56:21 +0800
categories: [Database, MySQL]
tags: [MySQL, InnoDB, DROP TABLE, Performance Optimization]
toc: true
lang: en
hidden: true
published: false
---

> This article is also available in Chinese: [中文版](/posts/mysql-drop-table-optimization/). Browse [all English articles](/english/).
{: .prompt-tip }

AliSQL's Performance Agent collected these buffer pool metrics while I was testing a SQL statement. Can you tell from the metrics which statement was running?

![Buffer pool metrics collected by Performance Agent](/assets/img/mysql-drop-table-1.png)

In the figure, `bp` stands for buffer pool and `pg` stands for page.

- `bp_pg_total` is the total number of pages in the buffer pool. It normally changes only when the buffer pool is resized.
- `bp_pg_data` is the number of pages from data files in the buffer pool, including undo pages.
- `bp_pg_dirty` is the number of data pages that have been modified and are still waiting to be written to their data files.
- `bp_pg_free` is the number of unused pages in the buffer pool.
- `bp_wait_free` counts waits for a free page per second. To read a page from storage when no free page or evictable clean page is available, the thread must wait for a dirty page to be flushed and freed.
- `bp_reads` is the number of pages read from storage per second.
- `bp_read_req` is the total number of page reads requested per second, including reads served by the buffer pool and reads from storage.

Performance Agent samples the InnoDB buffer pool status variables once per second and writes the results to a file.

![InnoDB buffer pool status output](/assets/img/mysql-drop-table-2.png)

## Analyzing the Buffer Pool Metrics

### `bp_reads` and `bp_read_req`

The low value of `bp_reads` shows that almost all the pages being accessed were already in the buffer pool. These two metrics help determine whether a performance problem is caused by I/O.

### `bp_pg_free`

At the start, `bp_pg_free` is 1,024, the default value of `innodb_lru_scan_depth`. When the free-page count stays near this value, the available buffer pool space is already in use. To keep foreground threads from waiting for a free page, the background page cleaner scans the last 1,024 pages in the LRU list and frees eligible pages.

When a statement needs to read a page from disk, its thread first tries to obtain a page from the free list. If the list is empty, it scans the LRU list for a clean page it can evict. If it finds none, it tries to flush and free a dirty page. Flushing takes longer, which slows statements and increases the number of active connections. In severe cases, it can affect instance stability.

The call stack below shows that the instance spent more than 59% of its CPU time obtaining free pages in `buf_LRU_get_free_block()`. Flushing dirty pages to obtain free pages accounted for 45% of total CPU time in `buf_flush_single_page_from_LRU()`.

![CPU profile of foreground threads obtaining free buffer pool pages](/assets/img/mysql-drop-table-3.png)

On larger instances, increasing `innodb_lru_scan_depth` can improve stability. The setting applies to each buffer pool instance. With eight buffer pool instances, the combined free-page target is `8 * innodb_lru_scan_depth`.

### Free Pages Plus Data Pages Account for Fewer Than the Total

- At `00:18:46`, the sum of free pages and data pages was about 90,000 below the total number of buffer pool pages.
- From `00:18:46` to `00:21:15`, the number of free pages continued to rise while the data-page count stayed unchanged.
- By `00:21:15`, the sum of free pages and data pages was close to the total.

Where were those 90,000 pages? Row locks and the adaptive hash index (AHI) also consume buffer pool memory. The AHI usually accounts for a small share because entries can only be built for records on pages already in the buffer pool. When InnoDB evicts a page, it removes that page's AHI entries. Row locks are released when the transaction commits, independently of page eviction. An update that touches every row in a table, for example, can create a large number of row locks.

InnoDB limits this additional memory usage to 75% of the buffer pool, as checked by `buf_LRU_buf_pool_running_out()`. If the limit is exceeded, an attempt to acquire a row lock can fail with `ER_LOCK_TABLE_FULL`.

```text
The total number of locks exceeds the lock table size
```

The gradual rise in free pages suggests that pages used by AHI entries or row locks were being released.

### A Sudden Drop in the Data-Page Count

At `00:21:16`, about 620,000 data pages became free in a single second. Freeing that many pages in a short time usually indicates that a tablespace is being dropped or rebuilt. These operations can remove all pages belonging to the tablespace from the buffer pool. Possible operations include:

- Dropping a table or partition.
- Truncating a table or partition.
- Rebuilding a table, as `OPTIMIZE TABLE` and many in-place or copy DDL operations do.
- Shrinking or dropping an undo tablespace.

Shrinking or dropping an undo tablespace does not release AHI entries or row locks, and a table rebuild usually generates substantial I/O beforehand. Dropping or truncating a table or partition is therefore the most likely explanation. In either case, the behavior points to MySQL 5.7 or a MySQL 8.0 release earlier than 8.0.23.

MySQL 8.0.23 introduced faster tablespace truncation and deletion. InnoDB tracks the tablespace version associated with each cached page. Dropping or truncating a tablespace increments its version and leaves the old pages in the buffer pool. When InnoDB looks up a page in the buffer pool, it checks whether the page is stale. If it is, InnoDB places it on the free list. [WL#14100: InnoDB: Faster truncate/drop table space](https://dev.mysql.com/worklog/task/?id=14100)

## How `DROP TABLE` Blocked Writes

The metrics came from a `DROP TABLE` statement on an RDS MySQL 5.7 instance. The statement ran for about 150 seconds. The primary could not accept writes for long enough to trigger a failover. Why did dropping one table block writes to every table, and why did it take so long?

- The table had many AHI entries. Removing them took 149 seconds.
- `DROP TABLE` held the global InnoDB dictionary mutex, `dict_sys::mutex`, during AHI cleanup. Any operation that needed the dictionary had to wait.
- The `before_dml` hook reads foreign key metadata from the dictionary for the table being modified. `DROP TABLE` blocked that lookup. The high-availability write probe failed and triggered the failover.

![Call stack of a DML statement waiting for the dictionary mutex](/assets/img/mysql-drop-table-4.png)

## Optimizing the `before_dml` Hook

Binlog replication uses five transaction hooks to intervene at different stages of a transaction.

- `before_dml`
- `before_commit`
- `before_rollback`
- `after_commit`
- `after_rollback`

A plugin implements and registers a transaction observer, `Trans_observer`, to act at the relevant stages. Both semisync and Group Replication register an observer. Installing either plugin causes the hook to run. Each plugin decides what to do based on whether its feature is enabled.

The hook collects its arguments, including foreign key metadata, before calling the plugin callback. The same wait can therefore occur even if semisync or Group Replication is disabled. In the semisync case, avoiding the wait requires removing the plugin with `UNINSTALL PLUGIN`.

Only Group Replication needs the foreign key check in `before_dml`. Group Replication uses the hook to check for unsupported foreign key cascade operations. The check is expensive and unnecessary when Group Replication is disabled. AliSQL 5.7 removed the hook. In MySQL 8.0, the new Data Dictionary lets the hook run without acquiring `dict_sys::mutex`, so this mutex no longer blocks it.

## The InnoDB Dictionary Mutex

`dict_sys::mutex` protects the internal InnoDB dictionary. The dictionary consists of internal tables and in-memory caches that hold table definitions, index metadata, and foreign key constraints. Reads and changes to those tables and caches require the mutex, so dictionary access is serialized.

Some other operations that access the dictionary are:

- Creating a `TABLE` object when the table is absent from the table cache.
- Checking foreign keys during DML.
- Changing table metadata during DDL.
- Reading table metadata through `INFORMATION_SCHEMA`.
- Allocating a value from the global `row_id` counter for the InnoDB-generated row ID of a table without a suitable key.

Many operations need this mutex, so reducing the time `DROP TABLE` holds it reduces the impact across the instance. In MySQL 5.7, `DROP TABLE` acquires `dict_sys::mutex`, removes the table's dictionary metadata, drops every index including the clustered index, deletes the `.ibd` file, and then releases the mutex.

## Optimizing Adaptive Hash Index Cleanup

Disabling InnoDB's adaptive hash index would have resolved the 10 GB case above. The AHI implementation has also had numerous stability bugs, so I strongly recommend disabling it.

With a 1 TB table, however, `DROP TABLE` can still block all DML for a long time even with AHI disabled. The CPU profile below shows substantial time spent in the AHI cleanup path, in `btr_search_drop_page_hash_when_freed()`.

![CPU profile of dropping a 1 TB table with the adaptive hash index disabled](/assets/img/mysql-drop-table-5.png)

InnoDB cleans up AHI entries as part of dropping each index. It reads the extent metadata from the index B+ tree's file segments and frees one extent at a time. For each page in an extent, InnoDB performs these checks.

1. Check whether the page is in the buffer pool.
2. If it is, check the page block's index pointer. A `NULL` pointer means the page has no AHI entries.
3. If the page has AHI entries, read each record, compute its hash, and remove any matching AHI entry.

The third step accounted for most of the cleanup time for the 10 GB table. Disabling AHI eliminates that step. The first two checks still run, and the huge number of pages in a very large table makes the first check expensive. In the profile above, `buf_page_get_gen()` and its callees account for 46.24% of CPU time. The function itself accounts for 41.24%.

AliSQL moves AHI cleanup ahead of the table drop, where cleanup can run without holding `dict_sys::mutex`. When dropping an index, it then checks whether that index has any AHI entries. Since the earlier cleanup has already removed them, or AHI is disabled, it can skip the checks on individual pages.

## Optimizing Tablespace File Deletion

`DROP TABLE` holds `dict_sys::mutex` while deleting the `.ibd` file. Deletion takes longer for larger files. In my test environment, deleting a 100 GB file took about 20 seconds.

AliSQL deletes large files asynchronously. If an `.ibd` file exceeds the size threshold, AliSQL first renames it to a temporary filename. A background thread then truncates it in 512 MB increments and deletes it once its size reaches zero. Truncating the file in increments avoids a sudden spike in kernel inode operations and makes file deletion smoother.

## Optimizing Buffer Pool Page Cleanup

Before deleting a tablespace file, MySQL 5.7 removes all pages belonging to that tablespace from the buffer pool. The buffer pool has no per-table page list, so InnoDB scans the LRU list and frees every page it finds for that tablespace. It holds `buf_pool::mutex` during the scan, blocking other buffer pool reads and writes.

Dropping a table of any size requires an LRU scan. A 128 GB buffer pool contains about 8 million pages. Even with eight buffer pool instances, a scan of one instance can examine about 1 million pages. Operators tend to handle large tables carefully, but an LRU scan can be easy to overlook when dropping or truncating a small table. On a busy instance, even that operation can affect stability.

![Profile illustrating the cost of scanning the buffer pool LRU list](/assets/img/mysql-drop-table-6.png)

DDL also often scans the flush list to write dirty pages generated by the DDL to disk. The scan holds `buf_pool::mutex` and blocks other buffer pool reads and writes. On an instance with heavy write traffic, the flush list grows longer and the scan holds the mutex for longer.

In MySQL 5.7, when the scan finds a page it needs to flush, it stops, flushes that page, and restarts from the beginning. The scan finishes only after a full pass finds no pages that need flushing. MySQL 8.0 pins the next page before flushing the current one. Once the flush completes, the scan resumes from the pinned page and can finish in one pass. If I/O is in progress on the next page and pinning fails, the scan still restarts. [BUG#102289](https://bugs.mysql.com/bug.php?id=102289)

AliSQL partitions its page and flush lists by `space_id` into 2,048 partitions. To remove pages or flush dirty pages for a tablespace, it scans only the corresponding partition, avoiding a full LRU or flush-list scan.

These optimizations also apply to table rebuilds. `OPTIMIZE TABLE` and many Online DDL and copy DDL operations create a replacement table and drop the original.

## How `TRUNCATE TABLE` Blocks Writes

In MySQL 5.7, `TRUNCATE TABLE` performs the following steps.

1. Acquire `dict_sys::mutex`.
2. Drop all indexes, including the clustered index.
3. Rebuild all indexes.
4. Release `dict_sys::mutex`.
5. Acquire `fil_sys::mutex`.
6. Truncate the `.ibd` file.
7. Release `fil_sys::mutex`.

Because `TRUNCATE TABLE` drops all indexes, it also benefits from the AHI cleanup optimization. It retains the `.ibd` file and truncates the unused portion, so asynchronous file deletion does not apply.

During `DROP TABLE`, InnoDB holds `fil_sys::mutex` only while releasing the in-memory tablespace structure. It deletes the file after releasing the mutex, so the hold time is short. During `TRUNCATE TABLE`, InnoDB holds `fil_sys::mutex` while truncating the file. Truncating a large file can take a long time and block all DML. The stack below shows `set_named_space()` waiting for the mutex while looking up the tablespace being modified.

![Call stack of a DML statement waiting for the tablespace mutex](/assets/img/mysql-drop-table-7.png)

In MySQL 5.7, data-page modifications call `set_named_space()` as part of InnoDB's redo recovery mechanism. Redo records for data-page operations identify the affected tablespace by its space ID. Recovery needs a mapping from each space ID to its filename before it can apply those records to the correct file.

MySQL 5.7 writes this mapping to the redo log, so modifying a page requires looking up its tablespace. MySQL 8.0 obtains the mapping from the Data Dictionary, and ordinary data-page operations no longer need that tablespace lookup. MySQL 8.0 also replaces the global `fil_sys::mutex` by partitioning `fil_sys` into 64 `fil_shard` instances. Operations generally acquire only the mutex for the relevant shard.

## Operational Alternatives to `TRUNCATE TABLE`

Given these issues, we recommend using `RENAME TABLE` followed by `DROP TABLE` in place of `TRUNCATE TABLE`.

```sql
# Create a replacement table with the same definition.
CREATE TABLE t1_new LIKE t1;
# Verify the replacement table's definition.
SHOW CREATE TABLE t1_new;
# Swap in the replacement table.
RENAME TABLE t1 TO t1_bak, t1_new TO t1;
# Drop the original table.
DROP TABLE t1_bak;
```

If you are using a MySQL 5.7 build that lacks these optimizations, we recommend using `DISCARD TABLESPACE` before dropping the original table. First create a hard link to its tablespace file.

```shell
ln t1_bak.ibd hard_link_t1_bak.ibd
```

Then discard the tablespace and drop the table.

```sql
ALTER TABLE t1_bak DISCARD TABLESPACE;
DROP TABLE t1_bak;
```

Truncate the file through `hard_link_t1_bak.ibd` in increments, then remove the link.

Discarding the tablespace avoids dropping individual indexes, which avoids the AHI cleanup cost described above. This approach cannot avoid the LRU scan, which can affect instance stability on servers with large buffer pools.

## Improvements in MySQL 8.0

MySQL 8.0 makes several changes that reduce the impact of dropping a table.

- InnoDB can drop a table without removing the individual B+ trees from its tablespace.
- InnoDB uses an LRU scan to clean up AHI entries and skips the scan for indexes with no AHI entries. With AHI disabled, this cleanup incurs no scan cost.
- Tablespace versioning lets InnoDB leave stale data pages in the buffer pool when it drops a table, avoiding a separate LRU scan to remove those pages.
- Atomic DDL moves physical tablespace deletion to the `post_ddl` phase, avoiding a prolonged hold on `dict_sys::mutex`. See [How Atomic DDL Works in MySQL 8.0](/posts/mysql-atomic-ddl-en/).
- `TRUNCATE TABLE` uses a drop-and-create sequence internally, avoiding a prolonged hold on the tablespace mutex.

Large file deletions and the remaining LRU or flush-list scans can still cause temporary performance degradation. AliSQL 8.0 incorporates the AliSQL 5.7 optimizations for both cases through asynchronous file deletion and lists partitioned by `space_id`.

These changes make table drops, truncation, and Online or copy DDL that rebuilds a table less likely to cause problems in MySQL 8.0 than in MySQL 5.7. In its earlier years, MySQL 8.0 earned a reputation for instability because its rolling release model introduced features in each maintenance release. Starting with MySQL 8.0.34, the series shifted to bug fixes and has become more stable.
