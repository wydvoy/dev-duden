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
