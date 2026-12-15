# Storage Engines

How bytes are laid out, found, merged and made durable underneath the database: trees, logs, caches and filters.

---

### storage engine (access method)
**Meaning:** The subsystem that owns how rows are physically stored, indexed, locked and recovered, behind a common SQL interface.
**Usage:** "The storage engine decides whether writes replay through a log or update pages in place."
**Related:** LSM tree, B-tree, heap file

### B-tree (B+ tree)
**Meaning:** A balanced, fan-out tree whose leaf pages hold sorted keys and values; the workhorse for in-place transactional stores.
**Usage:** "Updates rewrite the same B-tree leaf, keeping reads simple and current."
**Related:** page, LSM tree, B-tree leaf fill

### page
**Meaning:** The fixed-size unit of storage I/O and of the buffer pool, typically 4-16 KiB, holding rows and index entries.
**Usage:** "One random row per page is why sequential scans win for cold data."
**Related:** buffer pool, heap file, page split

### page split
**Meaning:** Division of a full B-tree page into two pages when an insert overflows it, rewriting neighbouring entries.
**Usage:** "Random keys caused constant page splits inside the primary key."
**Related:** B-tree, page, fillfactor

### fillfactor
**Meaning:** The target percentage of page space to leave free at build time, reserving room for future inserts near hot keys.
**Usage:** "Set fillfactor 70 on the append-mostly index to avoid page splits."
**Related:** page split, B-tree, index bloat

### heap file (heap table)
**Meaning:** An unordered collection of pages holding rows in insertion order, with indexes pointing into it.
**Usage:** "The table is a heap, so the planner needs an index for point lookups."
**Related:** clustered index, page, tuple

### LSM tree (log-structured merge tree)
**Meaning:** A write-optimised structure buffering writes in memory, flushing sorted runs to disk and merging them in compaction.
**Usage:** "An LSM tree absorbs bursty writes that would thrash a B-tree."
**Related:** compaction, memtable, SSTable

### memtable
**Meaning:** The in-memory sorted buffer of an LSM tree accumulating writes before a flush.
**Usage:** "The memtable filled during the spike and forced an early flush."
**Related:** LSM tree, WAL, SSTable

### SSTable (sorted string table)
**Meaning:** An immutable sorted file produced by flushing a memtable or by compaction, searched with an in-file index and bloom filter.
**Usage:** "Each SSTable covers one memtable generation."
**Related:** LSM tree, compaction, bloom filter

### compaction
**Meaning:** Merging multiple SSTables (or rewriting B-tree segments), dropping overwritten and deleted versions and restoring sequential layout.
**Usage:** "Compaction fell behind during the import and read amplification grew."
**Related:** LSM tree, tombstone, write amplification

### tiered compaction
**Meaning:** A compaction strategy grouping similarly sized runs into tiers and merging within a tier, favouring write efficiency.
**Usage:** "Tiered compaction keeps write cost down at higher read cost."
**Related:** leveled compaction, compaction, LSM tree

### leveled compaction
**Meaning:** A compaction strategy maintaining key ranges in size-tiered levels with little overlap, favouring read efficiency.
**Usage:** "Switch to leveled compaction for the read-heavy lookup store."
**Related:** tiered compaction, LSM tree, compaction

### WAL (write-ahead log, transaction log)
**Meaning:** An append-only log where every change is recorded before the data page is touched, enabling recovery by replay.
**Usage:** "The WAL record hit disk before we acknowledged the commit."
**Related:** durability, redo log, fsync

### redo log
**Meaning:** WAL entries describing changes to re-apply during recovery until pages reach a consistent state.
**Usage:** "Recovery replayed eight gigabytes of redo log."
**Related:** WAL, checkpoint, undo log

### undo log
**Meaning:** Records of previous row versions allowing rollback and serving old snapshots to concurrent readers.
**Usage:** "The undo log pinned the old balance for the long report."
**Related:** MVCC, rollback, WAL

### fsync
**Meaning:** Forcing buffered writes to durable storage before returning, the operation behind commit durability.
**Usage:** "fsync on this volume takes nine milliseconds, not the one we budgeted."
**Related:** WAL, durability, commit

### buffer pool (page cache)
**Meaning:** The in-memory cache of database pages shared by queries, where dirty pages wait for writeback.
**Usage:** "The buffer pool holds the hot working set so most reads never touch disk."
**Related:** page, cache eviction, checkpoint

### dirty page
**Meaning:** A page modified in the buffer pool whose changes are not yet written to disk.
**Usage:** "Checkpointing flushed a backlog of dirty pages."
**Related:** buffer pool, checkpoint, WAL

### checkpoint
**Meaning:** Periodically writing dirty pages to disk and marking a recovery point, bounding how much WAL must be replayed after a crash.
**Usage:** "A checkpoint every five minutes caps recovery replay."
**Related:** WAL, redo log, dirty page

### bloom filter
**Meaning:** A compact probabilistic structure answering 'definitely absent or maybe present', used to skip SSTables and index levels.
**Usage:** "The bloom filter proved most keys absent without touching disk."
**Related:** SSTable, LSM tree, read amplification

### prefix bloom filter / block bloom filter
**Meaning:** Bloom filters built per block or per SSTable prefix, trading memory against false-positive rate.
**Usage:** "Per-block bloom filters cut the false positives that wasted reads."
**Related:** bloom filter, SSTable

### columnar storage (column-oriented)
**Meaning:** Storing each column contiguously in separate pages, enabling fast scans and compression of one field across many rows.
**Usage:** "Columnar storage compresses the status column almost to nothing."
**Related:** row store, compression, OLAP

### row store
**Meaning:** Storing whole rows together page by page, optimised for point lookups and single-row writes in OLTP.
**Usage:** "A row store wins for checkout traffic, a columnar one for reporting."
**Related:** columnar storage, OLTP, heap file

### compression (page/tuple compression)
**Meaning:** Encoding repetitive values compactly on disk or in memory, trading CPU for I/O and cache capacity.
**Usage:** "Compression halved the table and doubled the cache hit rate."
**Related:** columnar storage, dictionary encoding

### dictionary encoding
**Meaning:** Replacing repeated values with small integer codes, a compression technique common in columnar formats.
**Usage:** "Dictionary encoding shrinks the region column to a byte per row."
**Related:** compression, columnar storage

### run-length encoding (RLE)
**Meaning:** Encoding consecutive repeated values as (value, count) pairs, effective on sorted or low-cardinality columns.
**Usage:** "RLE crushes sorted timestamps and the boolean flags."
**Related:** compression, dictionary encoding

### fragmentation (table bloat)
**Meaning:** Scattered free space and dead versions inside pages from updates and deletes, wasting cache and I/O.
**Usage:** "Fragmentation after the reprice made scans read twice the pages."
**Related:** vacuum, index bloat, page

### free space map
**Meaning:** A structure tracking pages with room for new rows, letting inserts find space without scanning the file.
**Usage:** "The free space map pointed the insert at a nearly empty page."
**Related:** heap file, page, vacuum

### visibility map (all-visible bitmap)
**Meaning:** Per-page flags for pages whose rows are visible to all transactions, enabling index-only scans and faster vacuum.
**Usage:** "Vacuum set the visibility map, and the count query dropped heap fetches."
**Related:** MVCC, index-only scan, vacuum

### TOAST (overflow storage)
**Meaning:** Moving oversized column values to auxiliary pages so main rows stay small and cache-friendly.
**Usage:** "The JSON blob went to TOAST while the hot columns stayed on the main page."
**Related:** page, heap file, columnar storage

### doublewrite buffer
**Meaning:** A staging area where a page copy is written before the real page, ensuring a torn write can be repaired from the copy.
**Usage:** "The doublewrite buffer protected pages from a crash mid-write."
**Related:** page, WAL, torn page

### torn page (partial page write)
**Meaning:** A page only partly overwritten during a crash, mixing old and new bytes; prevented by doublewrite or checksums-plus-redo.
**Usage:** "A torn page would have corrupted the index without the doublewrite buffer."
**Related:** doublewrite buffer, checksum, WAL

### checksum (page checksum)
**Meaning:** A stored hash over a page's contents that detects torn or corrupted writes on read.
**Usage:** "The page checksum caught silent corruption before it spread."
**Related:** torn page, corruption detection, backup verification
