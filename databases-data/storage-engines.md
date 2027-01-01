# Storage Engines

How bytes are laid out, found, merged and made durable underneath the database: trees, logs, caches and filters.

---

### storage engine (access method)
**Meaning:** The subsystem that owns how rows are physically stored, indexed, locked and recovered, behind a common SQL interface.
**Usage:** "The storage engine decides whether writes replay through a log or update pages in place."
**Related:** LSM tree, B-tree, heap file
**Plain:** The part of a database that handles how rows are actually stored, found, locked and recovered after a crash. Different ones can sit behind the same query language.
**Simple:** Two cars share the same steering wheel and pedals, but one has a gas engine and one has a battery.

### B-tree (B+ tree)
**Meaning:** A balanced, fan-out tree whose leaf pages hold sorted keys and values; the workhorse for in-place transactional stores.
**Usage:** "Updates rewrite the same B-tree leaf, keeping reads simple and current."
**Related:** page, LSM tree, B-tree leaf fill
**Plain:** A balanced tree of sorted pages, where the bottom pages hold keys in order with their values. Many databases use it to find and update rows in place.
**Simple:** A dictionary has letter tabs, then page headers, so you narrow to the right page in a few quick steps.

### page
**Meaning:** The fixed-size unit of storage I/O and of the buffer pool, typically 4-16 KiB, holding rows and index entries.
**Usage:** "One random row per page is why sequential scans win for cold data."
**Related:** buffer pool, heap file, page split
**Plain:** The fixed-size block that a database reads from and writes to storage in one go. Each page holds several rows or index entries.
**Simple:** A notebook where you always tear out and copy a whole page, even if you only need one line on it.

### page split
**Meaning:** Division of a full B-tree page into two pages when an insert overflows it, rewriting neighbouring entries.
**Usage:** "Random keys caused constant page splits inside the primary key."
**Related:** B-tree, page, fillfactor
**Plain:** When a full page in a sorted tree gets one more entry, the database splits it into two pages and moves some entries over.
**Simple:** A full binder section gets one more sheet, so you split it into two sections and move half the sheets.

### fillfactor
**Meaning:** The target percentage of page space to leave free at build time, reserving room for future inserts near hot keys.
**Usage:** "Set fillfactor 70 on the append-mostly index to avoid page splits."
**Related:** page split, B-tree, index bloat
**Plain:** A setting for how full each page should be when an index is first built. The leftover space leaves room for new entries without needing to split pages.
**Simple:** You pack each shelf only two-thirds full, so new books can slide in without moving everything.

### heap file (heap table)
**Meaning:** An unordered collection of pages holding rows in insertion order, with indexes pointing into it.
**Usage:** "The table is a heap, so the planner needs an index for point lookups."
**Related:** clustered index, page, tuple
**Plain:** A table stored as unordered pages, with rows placed wherever they were added. Indexes point to where each row sits.
**Simple:** Mail is dropped in a box as it arrives, and a list on the lid notes where each letter is.

### LSM tree (log-structured merge tree)
**Meaning:** A write-optimised structure buffering writes in memory, flushing sorted runs to disk and merging them in compaction.
**Usage:** "An LSM tree absorbs bursty writes that would thrash a B-tree."
**Related:** compaction, memtable, SSTable
**Plain:** A storage design that collects new writes in memory, then saves them to disk as sorted files. Background merging later combines those files.
**Simple:** You jot notes on sticky notes all day, then each evening sort them into a binder and merge old binders on weekends.

### memtable
**Meaning:** The in-memory sorted buffer of an LSM tree accumulating writes before a flush.
**Usage:** "The memtable filled during the spike and forced an early flush."
**Related:** LSM tree, WAL, SSTable
**Plain:** The sorted list in memory where a write-optimised storage design collects new writes before saving them to disk as a file.
**Simple:** A cashier keeps today's orders on a clipboard and files them into the cabinet when the clipboard is full.

### SSTable (sorted string table)
**Meaning:** An immutable sorted file produced by flushing a memtable or by compaction, searched with an in-file index and bloom filter.
**Usage:** "Each SSTable covers one memtable generation."
**Related:** LSM tree, compaction, bloom filter
**Plain:** A sorted file that never changes once written, created when in-memory writes are saved to disk or files are merged. A small index and quick membership check help find keys inside it.
**Simple:** A printed, alphabetized phone list: you never edit it, you just print a new one and use its tabs to search.

### compaction
**Meaning:** Merging multiple SSTables (or rewriting B-tree segments), dropping overwritten and deleted versions and restoring sequential layout.
**Usage:** "Compaction fell behind during the import and read amplification grew."
**Related:** LSM tree, tombstone, write amplification
**Plain:** Merging several stored data files into fewer ones, throwing away overwritten and deleted entries so data sits in order again.
**Simple:** You combine five messy grocery lists into one clean list, crossing out items you already bought or cancelled.

### tiered compaction
**Meaning:** A compaction strategy grouping similarly sized runs into tiers and merging within a tier, favouring write efficiency.
**Usage:** "Tiered compaction keeps write cost down at higher read cost."
**Related:** leveled compaction, compaction, LSM tree
**Plain:** A merging approach that groups stored files of similar size and merges files within each group. It keeps writing cheap but makes reading more costly.
**Simple:** You stack paper piles of similar height together, merging only same-size piles, so filing is quick but finding things takes longer.

### leveled compaction
**Meaning:** A compaction strategy maintaining key ranges in size-tiered levels with little overlap, favouring read efficiency.
**Usage:** "Switch to leveled compaction for the read-heavy lookup store."
**Related:** tiered compaction, LSM tree, compaction
**Plain:** A merging approach that keeps data in levels where files cover separate key ranges with little overlap. It makes reading cheaper but means more rewriting.
**Simple:** Each drawer holds one alphabet range with no overlap, so finding a file is fast, but you refile often.

### WAL (write-ahead log, transaction log)
**Meaning:** An append-only log where every change is recorded before the data page is touched, enabling recovery by replay.
**Usage:** "The WAL record hit disk before we acknowledged the commit."
**Related:** durability, redo log, fsync
**Plain:** A log where every change is written down first, before the actual data is updated. After a crash, the database replays the log to recover.
**Simple:** A cook writes each order on a ticket before cooking it, so if the power cuts, the tickets show what's left.

### redo log
**Meaning:** WAL entries describing changes to re-apply during recovery until pages reach a consistent state.
**Usage:** "Recovery replayed eight gigabytes of redo log."
**Related:** WAL, checkpoint, undo log
**Plain:** A database records changes in a redo log before it finishes updating the main files. After a crash, it can replay missing changes to bring those files up to date.
**Simple:** A booking is confirmed just before a crash. On restart, the database replays the logged booking and marks the seat taken.

### undo log
**Meaning:** Records of previous row versions allowing rollback and serving old snapshots to concurrent readers.
**Usage:** "The undo log pinned the old balance for the long report."
**Related:** MVCC, rollback, WAL
**Plain:** A record of how rows looked before they changed. It lets a database cancel unfinished changes and lets other readers still see older versions.
**Simple:** Your document app keeps the old paragraph, so you can undo, and a friend reading earlier still sees the original.

### fsync
**Meaning:** Forcing buffered writes to durable storage before returning, the operation behind commit durability.
**Usage:** "fsync on this volume takes nine milliseconds, not the one we budgeted."
**Related:** WAL, durability, commit
**Plain:** An instruction that forces data waiting in memory to be saved to permanent storage before continuing. Databases rely on it to make sure saved changes survive a crash.
**Simple:** You click Save, and the app waits until the file is really on the disk before saying done.

### buffer pool (page cache)
**Meaning:** The in-memory cache of database pages shared by queries, where dirty pages wait for writeback.
**Usage:** "The buffer pool holds the hot working set so most reads never touch disk."
**Related:** page, cache eviction, checkpoint
**Plain:** An area of memory where a database keeps recently used pages of data, shared by all requests. Changed pages wait there until they are written back to disk.
**Simple:** A chef keeps the most-used spices on the counter instead of fetching them from the basement pantry each time.

### dirty page
**Meaning:** A page modified in the buffer pool whose changes are not yet written to disk.
**Usage:** "Checkpointing flushed a backlog of dirty pages."
**Related:** buffer pool, checkpoint, WAL
**Plain:** A page of data that was changed in memory but whose change has not yet been saved to disk.
**Simple:** You edit a document and the tab shows a dot, meaning your changes aren't saved yet.

### checkpoint
**Meaning:** Periodically writing dirty pages to disk and marking a recovery point, bounding how much WAL must be replayed after a crash.
**Usage:** "A checkpoint every five minutes caps recovery replay."
**Related:** WAL, redo log, dirty page
**Plain:** Every so often the database saves all changed pages from memory to disk and marks a safe point. After a crash, it only replays the change log from that point.
**Simple:** A video game autosaves at the end of each level, so after a crash you only replay the current level.

### bloom filter
**Meaning:** A compact probabilistic structure answering 'definitely absent or maybe present', used to skip SSTables and index levels.
**Usage:** "The bloom filter proved most keys absent without touching disk."
**Related:** SSTable, LSM tree, read amplification
**Plain:** A small structure that answers whether an item is definitely missing or might be present. Databases use it to skip files that can't contain the item they're looking for.
**Simple:** A bouncer's list of first letters: no names start with Q tonight, so anyone named Quinn is turned away without checking the full list.

### prefix bloom filter / block bloom filter
**Meaning:** Bloom filters built per block or per SSTable prefix, trading memory against false-positive rate.
**Usage:** "Per-block bloom filters cut the false positives that wasted reads."
**Related:** bloom filter, SSTable
**Plain:** Quick membership checks built for each block or each file's key prefix. Using more memory for them means fewer false alarms that send the database on a wasted read.
**Simple:** Instead of one guest list for the whole building, each floor keeps its own, so fewer wasted trips upstairs.

### columnar storage (column-oriented)
**Meaning:** Storing each column contiguously in separate pages, enabling fast scans and compression of one field across many rows.
**Usage:** "Columnar storage compresses the status column almost to nothing."
**Related:** row store, compression, OLAP
**Plain:** Storing each column of a table together, instead of each row. Reading one field across many rows is fast, and repeated values in a column squeeze down well.
**Simple:** A teacher keeps one sheet of every student's math grades, so averaging the class's math is one quick glance.

### row store
**Meaning:** Storing whole rows together page by page, optimised for point lookups and single-row writes in OLTP.
**Usage:** "A row store wins for checkout traffic, a columnar one for reporting."
**Related:** columnar storage, OLTP, heap file
**Plain:** Storing each whole row together on a page. This is good for looking up or changing one record at a time, like a single order.
**Simple:** A recipe card holds the name, ingredients and steps together, so pulling one recipe gives you everything at once.

### compression (page/tuple compression)
**Meaning:** Encoding repetitive values compactly on disk or in memory, trading CPU for I/O and cache capacity.
**Usage:** "Compression halved the table and doubled the cache hit rate."
**Related:** columnar storage, dictionary encoding
**Plain:** Storing repeated values in a shorter form, on disk or in memory. The computer works harder to pack and unpack data, but less needs to be moved or stored.
**Simple:** Vacuum-packing winter clothes: they take less closet space, but you spend a minute unpacking a sweater.

### dictionary encoding
**Meaning:** Replacing repeated values with small integer codes, a compression technique common in columnar formats.
**Usage:** "Dictionary encoding shrinks the region column to a byte per row."
**Related:** compression, columnar storage
**Plain:** Replacing values that repeat often with small number codes, plus a lookup list that says what each code means.
**Simple:** A map legend says 1 means forest and 2 means lake, so each square just shows a number.

### run-length encoding (RLE)
**Meaning:** Encoding consecutive repeated values as (value, count) pairs, effective on sorted or low-cardinality columns.
**Usage:** "RLE crushes sorted timestamps and the boolean flags."
**Related:** compression, dictionary encoding
**Plain:** Storing a run of identical values in a row as the value plus how many times it repeats. Works best when data is sorted or has few different values.
**Simple:** Instead of writing "blue, blue, blue, blue, red, red", you write "blue ×4, red ×2".

### fragmentation (table bloat)
**Meaning:** Scattered free space and dead versions inside pages from updates and deletes, wasting cache and I/O.
**Usage:** "Fragmentation after the reprice made scans read twice the pages."
**Related:** vacuum, index bloat, page
**Plain:** Scattered empty gaps and leftover old row versions inside a database's pages, left by updates and deletes. The database ends up reading and caching more pages than it needs.
**Simple:** A bookshelf where removed books leave gaps everywhere, so you need twice the shelves for the same books.

### free space map
**Meaning:** A structure tracking pages with room for new rows, letting inserts find space without scanning the file.
**Usage:** "The free space map pointed the insert at a nearly empty page."
**Related:** heap file, page, vacuum
**Plain:** A record of which pages still have room for new rows. New rows go straight to a page with space instead of checking every page.
**Simple:** A parking garage sign shows which levels have open spots, so you drive straight to level four.

### TOAST (overflow storage)
**Meaning:** Moving oversized column values to auxiliary pages so main rows stay small and cache-friendly.
**Usage:** "The JSON blob went to TOAST while the hot columns stayed on the main page."
**Related:** page, heap file, columnar storage
**Plain:** Moving very large values in a row out to separate storage pages, so the main row stays small and quick to read.
**Simple:** A filing card says "see attached folder" for a long report, so the card itself still fits in the drawer.

### doublewrite buffer
**Meaning:** A staging area where a page copy is written before the real page, ensuring a torn write can be repaired from the copy.
**Usage:** "The doublewrite buffer protected pages from a crash mid-write."
**Related:** page, WAL, torn page
**Plain:** A side area where the database first writes a copy of a page before writing the real page. If a crash spoils the real write, the copy fixes it.
**Simple:** You copy an essay onto scrap paper before rewriting it neatly, so if your pen dies halfway, nothing is lost.

### torn page (partial page write)
**Meaning:** A page only partly overwritten during a crash, mixing old and new bytes; prevented by doublewrite or checksums-plus-redo.
**Usage:** "A torn page would have corrupted the index without the doublewrite buffer."
**Related:** doublewrite buffer, checksum, WAL
**Plain:** A page that was only partly rewritten when a crash hit, leaving a mix of old and new data. Keeping a spare copy or checking with a fingerprint prevents damage.
**Simple:** The power cuts while a printer prints a page, so the top half shows the new text and the bottom half old text.

### checksum (page checksum)
**Meaning:** A stored hash over a page's contents that detects torn or corrupted writes on read.
**Usage:** "The page checksum caught silent corruption before it spread."
**Related:** torn page, corruption detection, backup verification
**Plain:** A short fingerprint of a page's contents stored with the page. When the page is read back, a mismatched fingerprint reveals it was damaged or partly written.
**Simple:** A package's weight is written on the label; if it weighs less on arrival, you know something fell out.

### InnoDB
**Meaning:** The default storage engine of MySQL and MariaDB, providing ACID transactions, row-level locking, MVCC, crash recovery and foreign keys. Tables are stored as clustered indexes organized by primary key.
**Usage:** "It's still on MyISAM; convert it to InnoDB or we have no transactions."
**Related:** MySQL (MariaDB), clustered index, MVCC, storage engine
**Plain:** The part of the MySQL database that actually stores data on disk, keeping it safe and consistent even when many users write at once or the server crashes.
**Simple:** Like the engine under a car's hood: you drive MySQL, InnoDB does the real work.

### ARIES (recovery algorithm)
**Meaning:** A classic write-ahead-logging recovery algorithm that restarts a database in three passes: analysis finds dirty pages and active transactions, redo repeats history from the log, and undo rolls back unfinished transactions while writing compensation log records. Many engines follow its design.
**Usage:** "Our recovery is ARIES-style: replay everything from the last checkpoint, then undo the losers."
**Related:** WAL (write-ahead log, transaction log), crash recovery, checkpoint, steal/no-force
**Plain:** A well-known method databases use to come back after a crash. It reads the change log, replays all recorded work, then cancels any work that was never finished.
**Simple:** After a power cut you reread your to-do diary, redo everything written down, then cross out tasks you'd only half started.

### copy-on-write B-tree (CoW B-tree, shadow-paging B-tree)
**Meaning:** A B-tree that never overwrites a page: updates write new copies of the changed leaf and every ancestor up to a new root, then atomically switches the root pointer. Readers get lock-free snapshots and no recovery log is needed, at the cost of extra writes.
**Usage:** "LMDB uses a copy-on-write B-tree, so a crash just leaves the old root in place."
**Related:** B-tree (B+ tree), MVCC (multi-version concurrency control), write amplification, snapshot isolation
**Plain:** A way of storing sorted data where changes are written to fresh pages instead of editing old ones. The switch to the new version happens in one step, so readers never see half a change.
**Simple:** Editing a document by saving a new copy each time and only then updating the shortcut to point at it.

### crash recovery (restart recovery)
**Meaning:** The process a database runs on startup after an unclean shutdown to return to a consistent state, typically replaying the write-ahead log from the last checkpoint and discarding effects of uncommitted transactions. Its length depends on checkpoint frequency and log volume.
**Usage:** "Crash recovery took four minutes because checkpoints were spaced too far apart."
**Related:** WAL (write-ahead log, transaction log), checkpoint, ARIES (recovery algorithm), durability
**Plain:** What a database does when it starts again after a crash or power loss. It uses its change log to finish saved work and throw away unfinished work.
**Simple:** After a sudden blackout, a shop checks its receipt roll to rebuild the till total before opening again.

### direct I/O (O_DIRECT)
**Meaning:** File access that bypasses the operating system page cache, moving data straight between storage and the application's own aligned buffers. Databases use it to avoid double caching and to control flushing themselves, but it requires alignment and loses kernel readahead.
**Usage:** "We open data files with O_DIRECT since the buffer pool already caches pages."
**Related:** Page cache, buffer pool (page cache), fsync, io_uring
**Plain:** A way for a program to read and write disk data without the operating system keeping its own extra copy in memory. Databases do this because they already manage their own memory copy.
**Simple:** Shipping goods straight from the factory to your own shop instead of through a middleman warehouse that stores spares.

### full page writes (full page images)
**Meaning:** A safeguard where the first change to a page after each checkpoint logs the entire page image in the write-ahead log, so recovery can restore a page that was only partly written during a crash. It protects against torn pages but inflates WAL volume.
**Usage:** "WAL volume spiked right after the checkpoint because of full page writes."
**Related:** torn page (partial page write), WAL (write-ahead log, transaction log), checkpoint, doublewrite buffer
**Plain:** A safety habit where the database saves a complete copy of a storage block the first time it changes after a save point. If a crash damages the block halfway, the copy fixes it.
**Simple:** Photocopying a whole form before you start editing it, in case your pen leaks halfway through.

### group commit
**Meaning:** Batching the log flushes of many concurrently committing transactions into a single fsync, so each durable commit costs a fraction of a disk sync. It raises commit throughput greatly under load at the cost of slightly higher latency for individual commits.
**Usage:** "Commit throughput tripled once group commit was batching fsyncs from all the workers."
**Related:** fsync, WAL (write-ahead log, transaction log), durability, commit latency
**Plain:** Saving many finished transactions to disk together in one go instead of one at a time. It lets the database handle far more saves per second.
**Simple:** A lift waits a moment to take several people up together instead of making a trip for each person.

### heap-only tuple (HOT)
**Meaning:** A PostgreSQL optimization where an updated row version is stored in the same heap page and chained from the old one, so indexes need no new entries when no indexed column changed. Free space on the page, often reserved via fillfactor, makes it possible.
**Usage:** "Lowering fillfactor got most of these updates onto the HOT path, so index bloat stopped growing."
**Related:** MVCC (multi-version concurrency control), vacuum (cleanup), fillfactor, index bloat
**Plain:** A PostgreSQL shortcut for updating a row without touching its indexes. It works when the new version fits on the same storage page and no indexed column changed.
**Simple:** Updating a note on the same page of a binder, so the table of contents at the front still points to the right page.

### RocksDB
**Meaning:** An embedded, open-source key-value storage engine based on an LSM tree, tuned for fast storage and heavy write workloads. Many databases and stream processors use it underneath, with tunable compaction, bloom filters and column families.
**Usage:** "The state store is RocksDB, so check compaction stats before blaming the network."
**Related:** LSM tree (log-structured merge tree), compaction, bloom filter, write stall
**Plain:** A storage library that programs build into themselves to save and look up data by key quickly. Many larger databases use it as their engine underneath.
**Simple:** A ready-made filing cabinet that furniture makers build into their own desks.

### space amplification
**Meaning:** The ratio of physical storage a database consumes to the logical size of its live data, caused by obsolete versions, fragmentation, indexes and uncompacted files. It trades off against write and read amplification in storage engine design.
**Usage:** "With universal compaction we cut write amplification but space amplification nearly doubled."
**Related:** write amplification, compaction, LSM tree (log-structured merge tree), vacuum (cleanup)
**Plain:** How much more disk space a database uses than the actual data it holds. Old copies and leftover gaps make up the difference.
**Simple:** A closet that holds ten shirts but is stuffed with old boxes, so it takes up the space of thirty.

### row format (tuple header)
**Meaning:** The on-disk layout of a single row in a storage engine, including a header with metadata such as transaction IDs, null bitmap and length, followed by column values. It determines per-row overhead, alignment padding and how fast columns can be accessed.
**Usage:** "Every Postgres row carries a 23-byte tuple header, so narrow tables are mostly overhead."
**Related:** page, heap file, MVCC (multi-version concurrency control), null bitmap
**Plain:** How a single row of data is laid out byte by byte when saved. A small label at the start records details like who wrote it and which fields are empty.
**Simple:** A parcel with a shipping label on top saying sender and contents, followed by the items packed inside.

### DuckDB (embedded analytical database)
**Meaning:** An in-process SQL database built for analytics, using columnar storage and vectorized execution that processes batches of values per operator. It runs inside the application like SQLite and queries local files such as Parquet and CSV directly.
**Usage:** "Skip the warehouse for this; DuckDB can query the Parquet files right on my laptop."
**Related:** Columnar storage, vectorized execution, Parquet, OLAP vs OLTP
**Plain:** A small database that runs inside your own program and is built for crunching large tables of numbers fast. It can read data files directly without a server.
**Simple:** A pocket calculator for big spreadsheets that you carry along instead of visiting a computing centre.

### write stall (write throttling)
**Meaning:** A state in which an LSM-based engine slows or blocks incoming writes because flushing or compaction cannot keep up, for example too many level-0 files or pending compaction bytes. It shows up as sudden write latency spikes.
**Usage:** "Those p99 spikes are write stalls; L0 keeps hitting the slowdown trigger."
**Related:** compaction, LSM tree (log-structured merge tree), RocksDB, backpressure
**Plain:** When a database slows down or pauses new saves because its background tidying work has fallen behind.
**Simple:** A kitchen stops taking orders for a moment because the dishwasher can't keep up with dirty plates.

### zone maps (min/max index, block range index)
**Meaning:** Lightweight metadata storing the minimum and maximum value of each column per storage block or file. Queries skip any block whose range cannot match the filter, which is very effective when data is sorted or clustered on that column.
**Usage:** "Sort by event time on write so the zone maps can skip most blocks."
**Related:** predicate pushdown, Columnar storage, Parquet, data skipping
**Plain:** Small summaries recording the lowest and highest value in each chunk of data. The database skips chunks that can't contain what you're looking for.
**Simple:** Boxes labelled "invoices Jan–Mar" let you ignore every box that can't hold a June invoice.

### ORC (Optimized Row Columnar)
**Meaning:** An open columnar file format from the Hadoop and Hive ecosystem that stores data in stripes with per-column encoding, compression, lightweight indexes and statistics. It supports predicate pushdown and is used mainly with Hive, Spark and Trino.
**Usage:** "The old Hive tables are ORC; new ones we write as Parquet."
**Related:** Parquet, Columnar storage, predicate pushdown, zone maps (min/max index, block range index)
**Plain:** A file format for big data tables that stores each column together and compressed. That makes reading only some columns fast.
**Simple:** Storing a class register by subject column, so checking everyone's maths mark means reading one strip, not every row.

### WiredTiger and MyISAM (engine examples)
**Meaning:** Two storage engines behind known databases. WiredTiger is MongoDB's default, with document-level concurrency and compression. MyISAM is MySQL's old engine without transactions or crash safety, replaced as the default by InnoDB.
**Usage:** "That legacy table is still MyISAM, convert it to InnoDB before the next crash."
**Related:** InnoDB, storage engine, crash recovery, MVCC
**Plain:** The machinery inside databases that actually stores the data, one modern and one outdated.
**Simple:** Two cars that look alike, but only one has brakes and airbags.

### database on object storage (S3-backed database)
**Meaning:** A design in which the durable data lives in cheap object storage while compute nodes hold only caches. Storage is almost unlimited and nodes are replaceable, but writes have higher latency unless a fast log or batching sits in front.
**Usage:** "It's a database on object storage, so losing a node only costs us a warm cache."
**Related:** object storage, compute separation, LSM tree, cold cache
**Plain:** The data sits in cheap cloud storage, and the computers in front can be swapped at any time.
**Simple:** A shop with a small sales floor and a huge warehouse out of town.

### datafile (data directory)
**Meaning:** The files where a database stores tables, indexes and internal catalogs, kept in a data directory or assigned tablespaces. They are managed by the server and shouldn't be edited, or copied while running, without a supported method.
**Usage:** "Don't just copy the data directory of a running server and call it a backup."
**Related:** tablespace, transaction log, base backup, page
**Plain:** The actual files on disk that hold everything in the database.
**Simple:** The drawers behind an office counter: only the clerk handles them, and you ask through the counter.

### segment and extent
**Meaning:** An extent is a group of adjacent pages or blocks allocated in one go, and a segment is all the extents belonging to one object such as a table or index. Oracle and InnoDB use both terms, while SQL Server mainly speaks of extents.
**Usage:** "The table's segment kept its extents after the delete, so the disk usage didn't drop."
**Related:** page, tablespace, fragmentation, high water mark
**Plain:** The database reserves disk space in bundles, and all bundles of one table together form its area.
**Simple:** A gardener rents whole plots rather than single square feet, and all your plots together are your allotment.

### slotted page
**Meaning:** A page layout with a directory of slots at one end pointing to variable-length records stored from the other. Records can be moved within the page while outside references by slot number stay valid.
**Usage:** "The row pointer names the page and slot, so compaction inside the slotted page doesn't break indexes."
**Related:** page, row ID, item pointer, fragmentation
**Plain:** A way of arranging a storage page so records can shift around without anyone losing track of them.
**Simple:** A coat check numbers the tickets, not the hooks' positions, so staff can rearrange coats behind the counter.

### null bitmap
**Meaning:** A set of bits in a row or column block marking which values are NULL, so the missing values themselves need little or no space.
**Usage:** "All those empty columns are cheap here, they're just bits in the null bitmap."
**Related:** NULL, row header, sparse column, storage format
**Plain:** A tiny checklist stored with a record that notes which fields are empty.
**Simple:** A packing slip with boxes ticked for missing items, instead of sending empty cartons.

### leaf node and internal node
**Meaning:** In a B-tree, internal nodes hold separator keys that guide a search downward, and leaf nodes at the bottom hold the indexed keys with rows or row pointers. Leaves are often linked for range scans.
**Usage:** "The range query finds the first leaf and then just walks the leaf chain."
**Related:** B-tree, index depth, page split, range scan
**Plain:** An index is shaped like an upside-down tree: upper parts point the way, and the bottom holds the actual entries.
**Simple:** Signs in a parking garage lead you to a level and row, and the cars themselves stand at the end.

### tree depth (index height)
**Meaning:** The number of levels from an index's root to its leaves, which is how many pages a single key lookup reads. Because each page has many children, B-trees stay shallow even with millions of rows.
**Usage:** "The index is only four levels deep, so the lookup isn't your problem."
**Related:** B-tree, fan-out, leaf node, buffer cache
**Plain:** How many steps it takes to get from the top of an index to the entry you want.
**Simple:** Finding a street: country, city, district, street. Four choices cover an enormous number of places.

### fan-out
**Meaning:** The number of child pages an internal index page points to. Smaller keys and larger pages raise it, which keeps the tree shallow and lookups cheap.
**Usage:** "Wide string keys lower the fan-out, so the index gets deeper and bigger."
**Related:** B-tree, tree depth, page size, prefix compression
**Plain:** How many directions one index page can point in. More means fewer steps to find something.
**Simple:** A signpost with two hundred arrows gets you there in far fewer stops than one with two.

### right-hand page contention (last page insert)
**Meaning:** Slowdown when ever-increasing keys, such as sequence IDs or timestamps, send every concurrent insert to the last page of a B-tree, so sessions queue for that one page's latch.
**Usage:** "All writers are fighting over the last index page, it's the classic sequential key hotspot."
**Related:** latch contention, page split, sequential key, hash partitioning
**Plain:** Everyone adding new entries crowds onto the same final page and has to take turns.
**Simple:** One guest book open at the last page, with a line of people waiting to sign the next free line.

### prefix compression
**Meaning:** Saving space in sorted data by storing a shared leading part of neighboring keys once and only the differing endings for each. Used in B-tree indexes and in sorted files of LSM engines.
**Usage:** "All keys start with the tenant ID, so prefix compression shrinks the index a lot."
**Related:** compression, B-tree, SSTable, restart point
**Plain:** When many entries start the same way, the common beginning is written only once.
**Simple:** Writing "Baker Street: 1, 3, 5" instead of repeating the street name before each number.

### delta encoding (frame of reference)
**Meaning:** Storing values as differences from the previous value, or from a base value for a block, which is the frame of reference variant. Close values like timestamps then need far fewer bits.
**Usage:** "Delta encoding on the timestamp column shrinks it to almost nothing."
**Related:** column store, bit packing, compression, time series
**Plain:** Instead of full numbers, save a starting point and the small steps from it.
**Simple:** Noting "12:00, then plus 5, plus 5, plus 6 minutes" rather than writing each full time.

### bit packing
**Meaning:** Storing small integers with only as many bits as the largest value in a block needs, packed side by side. It is often combined with dictionary or delta encoding in columnar storage.
**Usage:** "After dictionary encoding there are only eight codes, so bit packing uses three bits each."
**Related:** dictionary encoding, delta encoding, column store, compression
**Plain:** Small numbers get squeezed into just the space they need instead of a standard-sized slot.
**Simple:** Packing rings in tiny boxes side by side rather than giving each one a shoebox.

### LZ4, ZSTD and Snappy
**Meaning:** General-purpose lossless compressors used for database pages, logs and network traffic. LZ4 and Snappy favor speed, while Zstandard (ZSTD) usually compresses smaller at somewhat more CPU cost and has adjustable levels.
**Usage:** "Use LZ4 on the hot levels and ZSTD on the cold data."
**Related:** compression, compaction, column store, CPU overhead
**Plain:** Three common methods for making stored data smaller. Some are quicker, others squeeze harder.
**Simple:** Stuffing clothes into a bag by hand is fast, while a vacuum bag takes longer and saves more room.

### page size (4 KB, 8 KB, 16 KB)
**Meaning:** The size of the unit a database moves between disk and memory. SQL Server always uses 8 KB, PostgreSQL defaults to 8 KB and InnoDB to 16 KB. Larger pages suit scans, while smaller ones waste less on single-row access.
**Usage:** "InnoDB's page size is fixed when the server is initialized, so you can't just flip it later."
**Related:** page, extent, buffer pool, write amplification
**Plain:** How much data the database picks up or puts down in one go.
**Simple:** A bigger bucket carries more per trip but is wasteful when you only need a cup.

### clock sweep (page replacement)
**Meaning:** A cache eviction method that moves a pointer around the buffers, lowering each one's usage count and reusing the first unpinned buffer that has reached zero. PostgreSQL uses it to approximate least recently used cheaply.
**Usage:** "Frequently read pages survive the clock sweep because their usage count keeps getting bumped."
**Related:** buffer pool, LRU, buffer pinning, cache hit ratio
**Plain:** A way of choosing which stored page to remove from memory, favoring ones nobody has used lately.
**Simple:** A librarian circles the return cart, giving borrowed-often books another round and reshelving the ignored ones.

### buffer pinning
**Meaning:** Marking a cached page as in use so it cannot be evicted while a process reads or changes it. The pin is released afterward, and a pin alone does not lock the page's contents.
**Usage:** "Vacuum is waiting because some cursor still has that buffer pinned."
**Related:** buffer pool, latch, clock sweep, page replacement
**Plain:** A "don't remove this yet" mark on a page held in memory while someone is working with it.
**Simple:** Keeping your finger on a page so nobody turns it while you're reading.

### double buffering
**Meaning:** The same data pages being cached twice, once by the database and once by the operating system's file cache, which wastes memory. Direct I/O avoids it in some databases, while PostgreSQL relies partly on the OS cache.
**Usage:** "InnoDB uses O_DIRECT here to avoid double buffering."
**Related:** buffer pool, page cache, direct I/O, shared_buffers
**Plain:** Two parts of the computer each keep their own copy of the same data in memory.
**Simple:** You and your assistant both print the same report and keep it on your desks, using twice the space.

### steal and no-force
**Meaning:** Two buffer policies. Steal lets uncommitted changes be written to data files, so recovery needs undo information. No-force means commit doesn't require writing changed pages, so it needs redo. Both improve performance.
**Usage:** "It's steal and no-force, that's why crash recovery has both a redo and an undo phase."
**Related:** write-ahead logging, ARIES, redo log, undo log
**Plain:** The database may save pages early or late as it likes, and keeps notes to repeat or reverse changes after a crash.
**Simple:** A painter may start before the order is final or finish later, as long as the notes say what to redo or undo.

### LSN (log sequence number)
**Meaning:** A steadily increasing position in the transaction log. It orders changes, shows which ones a page already contains and lets replication and recovery track how far they've got.
**Usage:** "Compare the replica's replay LSN with the primary's to see the lag in bytes."
**Related:** write-ahead log, checkpoint, replication lag, crash recovery
**Plain:** A running number that marks each place in the database's record of changes.
**Simple:** A bookmark in a very long diary that shows up to which entry you've copied.

### log buffer (WAL buffer)
**Meaning:** An area of memory where log records collect before being written to the log file. It is flushed at commit and when it fills, so many small records reach disk in fewer writes.
**Usage:** "Big batch loads fill the WAL buffers, so a bit more of them can help."
**Related:** write-ahead log, group commit, fsync, commit latency
**Plain:** A short waiting area in memory for change notes before they are saved to disk.
**Simple:** Collecting outgoing letters in a tray and taking them to the mailbox together.

### log truncation (WAL recycling)
**Meaning:** Freeing or reusing log space whose records are no longer needed for crash recovery, replication or archiving. It doesn't necessarily shrink files, and anything still needing old records holds it back.
**Usage:** "The log can't truncate while that replication slot is still holding old WAL."
**Related:** checkpoint, replication slot, WAL archiving, transaction log
**Plain:** Reusing old parts of the change record once nothing depends on them anymore.
**Simple:** Wiping the top of a whiteboard to write again, but only after everyone has copied those notes.

### synchronous_commit
**Meaning:** A PostgreSQL setting that controls how far a commit's log record must get, locally or on standbys, before success is reported. Turning it off speeds commits but a crash can lose the latest ones, without corrupting the database.
**Usage:** "Set synchronous_commit off for the logging inserts only, losing a second of those is fine."
**Related:** write-ahead log, fsync, synchronous replication, commit latency
**Plain:** A choice between waiting until a save is safely on disk or answering right away and taking a small risk.
**Simple:** Leaving the shop as soon as you drop the letter on the counter, versus waiting for the postal receipt.

### commit latency
**Meaning:** The time from asking to commit until the database confirms it, mostly spent flushing the log to durable storage and, with synchronous replication, waiting for replicas.
**Usage:** "Commit latency jumped because the log volume's fsync got slow."
**Related:** fsync, group commit, synchronous replication, write-ahead log
**Plain:** How long you wait until the database says your change is safely saved.
**Simple:** The pause at a card terminal between tapping and seeing "approved".

### pg_wal filling the disk
**Meaning:** PostgreSQL's log directory growing until the disk is full, often because of an abandoned replication slot, a failing archive command or a very high write rate. Find what retains the files and never delete them by hand.
**Usage:** "pg_wal is at ninety percent, check for an inactive replication slot."
**Related:** replication slot, archive_command, checkpoint, max_slot_wal_keep_size
**Plain:** The database's change records pile up because something still claims to need them, until there's no room.
**Simple:** Newspapers stack up in the hallway because one subscriber never collects their copies.

### checkpoint spike
**Meaning:** A burst of disk writes when a checkpoint flushes many changed pages, raising query latency for a while. Spreading checkpoints over a longer time and tuning their frequency smooths it.
**Usage:** "Those latency peaks every few minutes line up with checkpoints."
**Related:** checkpoint, dirty page, background writer, checkpoint_completion_target
**Plain:** A short slowdown when the database saves a large pile of pending changes at once.
**Simple:** Doing a whole week of dishes on Sunday blocks the kitchen, washing a few daily doesn't.

### background writer
**Meaning:** A database process that gradually writes dirty pages from memory to disk, so that queries more often find clean buffers to reuse and don't have to write pages themselves.
**Usage:** "Backends are writing their own buffers, make the background writer more active."
**Related:** checkpoint, dirty page, buffer pool, page replacement
**Plain:** A helper that saves changed data bit by bit in the background.
**Simple:** A busser clears tables throughout the evening so arriving guests don't have to clear their own.

### write path and read path
**Meaning:** The sequence of components data passes through when saved, such as log, memory structure and files, or when fetched, such as cache, filters, indexes and files. Tuning one often costs the other.
**Usage:** "Walk me through the write path before we blame the disk."
**Related:** write-ahead log, memtable, buffer pool, read amplification
**Plain:** The route information takes on its way into the database and on its way back out.
**Simple:** A returned library book goes through drop box, scanning and shelving, while borrowing starts at the catalog.

### point lookup vs range scan
**Meaning:** A point lookup fetches the entry for one exact key. A range scan reads keys in order between two bounds. B-trees serve both well, hash indexes only exact matches, and LSM trees may check several files.
**Usage:** "Hash partitioning is great for point lookups but kills our date range scans."
**Related:** B-tree, hash index, LSM tree, index seek
**Plain:** Finding one particular entry, compared with reading a whole run of neighboring ones.
**Simple:** Looking up one person in a phone book, versus reading everyone whose name starts with M.

### compaction backlog (compaction debt)
**Meaning:** Work piling up in an LSM engine when files are written faster than compaction can merge them. Reads check more files, space use grows and the engine may throttle writes.
**Usage:** "Compaction debt is climbing since the bulk load, expect write stalls."
**Related:** compaction, write stall, read amplification, LSM tree
**Plain:** The database falls behind on tidying its files, so searching gets slower.
**Simple:** Laundry arrives faster than you fold it, and soon finding one sock means digging through several baskets.

### immutable file (immutability)
**Meaning:** A file that is written once and never modified; changes produce new files and old ones are removed later. It simplifies concurrent reads, caching and backups, at the cost of rewriting data during merges.
**Usage:** "SSTables are immutable, so the backup can just copy the finished files."
**Related:** SSTable, compaction, snapshot, object storage
**Plain:** A file that is never edited after it's written. Updates go into new files.
**Simple:** A printed edition of a newspaper isn't corrected in place; the fix appears in the next one.

### in-place update vs append
**Meaning:** Updating in place overwrites data where it lies, as many B-tree engines do. Appending writes a new version elsewhere and cleans up the old one later, which favors writes but needs garbage collection or compaction.
**Usage:** "It appends instead of updating in place, so heavy updates create a lot to clean up."
**Related:** MVCC, LSM tree, B-tree, vacuum
**Plain:** Either change the old entry itself, or write a new one and throw the old away later.
**Simple:** Erasing a price on a chalkboard versus sticking a new price label over the pile of old ones.

### value log separation (WiscKey, BlobDB)
**Meaning:** An LSM design that keeps keys in the sorted tree and stores large values in separate log files, with pointers to them. Compaction then rewrites far less data, but scans need extra reads and dead values need collection.
**Usage:** "Our values are huge, so turn on BlobDB and stop rewriting them at every level."
**Related:** LSM tree, write amplification, compaction, RocksDB
**Plain:** Big items are stored off to the side, and the sorted list only keeps a note saying where they are.
**Simple:** A card catalog gets re-sorted often, while the heavy books it points to stay where they are.

### LMDB
**Meaning:** Lightning Memory-Mapped Database, a small embedded key-value store using a copy-on-write B+tree accessed through memory mapping. It allows many concurrent readers and one writer at a time.
**Usage:** "LMDB fits here, it's read-heavy and we don't want a server process."
**Related:** embedded database, memory-mapped file, B+tree, copy-on-write
**Plain:** A tiny database that lives inside a program and is very fast at looking things up.
**Simple:** A notebook in your own pocket that many can read over your shoulder while only one person writes.

### LevelDB
**Meaning:** An embedded key-value storage library from Google that keeps keys sorted using a log-structured merge tree. It runs inside one process, has no query language and inspired engines such as RocksDB.
**Usage:** "The app keeps its local state in LevelDB, no SQL involved."
**Related:** RocksDB, LSM tree, SSTable, embedded database
**Plain:** A building block programmers add to their software to save and fetch items by name.
**Simple:** A built-in drawer of labeled envelopes that only this one program opens.

### SQLite WAL mode
**Meaning:** A SQLite journal mode where changes are appended to a write-ahead log file and later checkpointed into the database. Readers can continue while one writer works, though all processes must be on the same machine.
**Usage:** "Switch SQLite to WAL mode and the reads stop hitting database is locked during writes."
**Related:** write-ahead log, checkpoint, journal mode, busy_timeout
**Plain:** A SQLite setting that lets people keep reading while someone else is saving.
**Simple:** New entries go on a side sheet while others read the main book, and the sheet gets copied in later.

### database file header (magic bytes)
**Meaning:** The opening bytes of a database file, identifying its format and recording details such as page size or version. A SQLite file, for example, begins with the text "SQLite format 3".
**Usage:** "Check the file header, that .db file might not be SQLite at all."
**Related:** magic number, file format, page size, corruption
**Plain:** A label at the very start of the file saying what kind of database it is.
**Simple:** The cover of a passport tells the officer which country issued it before any page is turned.

### memory-mapped database file (mmap)
**Meaning:** Mapping database files into a process's address space so the operating system loads pages when they are touched. It saves copying, but gives the database less control over eviction, write ordering and I/O errors.
**Usage:** "With mmap the engine has no say in which pages get evicted."
**Related:** page fault, page cache, LMDB, buffer pool
**Plain:** The program treats a file as if it were already in memory, and the computer fetches the pieces as needed.
**Simple:** A huge map where only the square you look at gets unfolded for you.

### io_uring
**Meaning:** A Linux interface that submits and completes I/O requests through shared ring queues, cutting system call overhead. Some databases use it to issue many disk reads or writes at once.
**Usage:** "The newer version can use io_uring for reads, benchmark it on our scans."
**Related:** asynchronous I/O, direct I/O, system call, NVMe
**Plain:** A faster way on Linux for a database to ask for lots of disk work and collect results later.
**Simple:** Handing the waiter your whole table's order on one slip instead of calling them back for each dish.

### NVMe and SSD for databases
**Meaning:** Solid-state drives, with NVMe as a fast way to attach them, give far higher random I/O than spinning disks. That changes tuning, such as planner cost settings for random reads, and makes write amplification matter for drive wear.
**Usage:** "On NVMe, lower random_page_cost or the planner keeps choosing sequential scans."
**Related:** IOPS, random_page_cost, write amplification, fsync
**Plain:** Modern drives without moving parts that let a database jump to any piece of data quickly.
**Simple:** Skipping to any track on a phone instead of winding a cassette to get there.

### network-attached storage (EBS volume)
**Meaning:** A disk provided over the network, such as a cloud block volume. It can be moved to a replacement server, but each I/O has network latency and throughput and IOPS are capped by the volume and instance.
**Usage:** "The database isn't CPU bound, we're hitting the IOPS limit on the volume."
**Related:** IOPS, throughput, fsync, local SSD
**Plain:** A drive that sits elsewhere and is reached over a network, with limits on how fast it can be used.
**Simple:** A storage unit across the street: safe if your house floods, but every trip takes a moment.

### Parquet
**Meaning:** An open columnar file format with compression and per-chunk statistics. Several databases and warehouses can import it, export it or query the files where they lie, reading only the needed columns.
**Usage:** "Export the old partitions to Parquet and query them from object storage when needed."
**Related:** column store, external table, data lake, predicate pushdown
**Plain:** A compact file type that stores data column by column, handy for analysis.
**Simple:** A spreadsheet saved so you can pull out just the price column without reading every name.

### data skipping
**Meaning:** Avoiding reads of blocks or files that cannot contain matching rows, based on stored summaries such as minimum and maximum values. It works best when data is physically sorted or clustered on the filtered column.
**Usage:** "The table isn't sorted by date, so data skipping can't skip anything."
**Related:** zone map, BRIN index, partition pruning, clustering key
**Plain:** The database checks a short summary of each chunk and leaves out those that can't hold the answer.
**Simple:** Boxes labeled "2019 to 2020" stay closed when you're looking for a bill from last month.

### hybrid storage (HTAP, row and column store)
**Meaning:** Keeping data in both row and columnar form, or moving it between them, so one system handles transactions and analytics. HTAP means hybrid transactional and analytical processing. It costs extra storage and synchronization.
**Usage:** "The column store copy lets the dashboard run without slowing checkout."
**Related:** column store, row store, OLTP, OLAP
**Plain:** One database arranges data two ways, one good for everyday changes and one good for big reports.
**Simple:** A shop keeps each receipt whole for returns and also a running sheet per product for stock totals.

### ART index (adaptive radix tree)
**Meaning:** An in-memory index that branches on successive bytes of the key and sizes each node to the number of children it has, saving space. It supports ordered scans. DuckDB is one database that uses it.
**Usage:** "The primary key is backed by an ART index, so lookups are fast but it needs memory."
**Related:** radix tree, trie, B-tree, in-memory database
**Plain:** A space-saving way to find entries in memory by following the key piece by piece.
**Simple:** Typing a contact's name letter by letter narrows the list with each keystroke.

### skip list
**Meaning:** A sorted linked list with extra randomly assigned upper levels that let searches jump ahead. It is used for the memtables of some LSM engines and inside Redis sorted sets.
**Usage:** "The memtable is a skip list, so inserts stay sorted without rebalancing a tree."
**Related:** memtable, linked list, sorted set, LSM tree
**Plain:** A sorted chain with express lanes, so you don't have to pass every item to find one.
**Simple:** An express train takes you near your stop, then you switch to the local one for the last bit.

### R-tree
**Meaning:** A tree index that groups nearby shapes inside bounding rectangles, nested level by level. It lets spatial queries such as "what lies within this area" skip most of the data.
**Usage:** "Add a spatial index, it's an R-tree, or every map request scans all the shops."
**Related:** spatial index, GiST, bounding box, geospatial query
**Plain:** An index for places and areas that quickly narrows down what is near a spot.
**Simple:** To find a café you check the right country, then city, then block, ignoring everything elsewhere.

### Merkle tree
**Meaning:** A tree of hashes where each parent summarizes its children. Two replicas compare root hashes and descend only into branches that differ, finding inconsistent data ranges with little data transfer.
**Usage:** "Repair builds Merkle trees and only streams the ranges that don't match."
**Related:** anti-entropy repair, hash function, replica, checksum
**Plain:** A layered set of fingerprints that shows quickly where two copies of data differ.
**Simple:** Compare chapter summaries of two books first, and only reread the chapter whose summary differs.

### orphaned files (leftover data files)
**Meaning:** Files in database or table storage that no table or catalog refers to anymore, left by crashes, failed loads or aborted jobs. They waste space and should be removed only with the system's own cleanup tools.
**Usage:** "The failed rewrite left orphaned files, the disk is bigger than the sum of all tables."
**Related:** crash recovery, garbage collection, vacuum, table format
**Plain:** Leftover files that nothing uses anymore but still take up space.
**Simple:** Moving boxes left in the hallway after a move that was called off, listed on nobody's inventory.

### row ID (ctid, ROWID)
**Meaning:** An internal locator for a row, such as ctid in PostgreSQL or ROWID in Oracle and SQLite. Physical ones can change after updates or maintenance, so they aren't a substitute for a primary key.
**Usage:** "Don't store ctid anywhere, it changes on the next update."
**Related:** primary key, heap table, slotted page, index pointer
**Plain:** The database's own note of where a record sits. It can change, so don't rely on it as an ID.
**Simple:** A seat number tells where someone sits today, not who they are.
