# Query Performance

How storage layout, indexes, plans, statistics and connection behaviour decide how fast a database answers a query.

---

### index
**Meaning:** An auxiliary data structure that maps column values to the location of matching rows, trading write cost and space for faster lookups.
**Usage:** "The filter on customer_id needs an index or it scans the whole table."
**Related:** B-tree index, index scan, index selectivity
**Plain:** A database uses an index to find data quickly by checking a list of values and their locations instead of searching the whole table.
**Simple:** Looking for a name in a phone book, you check the alphabet list first instead of flipping through every page.

### B-tree index
**Meaning:** A balanced search tree index that orders keys so equality, range and sorted-order queries all stay logarithmic in depth.
**Usage:** "A B-tree index on created_at serves the range filter and the sort."
**Related:** hash index, composite index, index scan
**Plain:** A B-tree index keeps keys in sorted order in a balanced tree, so finding an exact value, a range or sorted results takes only a few steps even in huge tables.
**Simple:** A dictionary's thumb tabs: jump to "M", then the right page, then the word, in a few steps however thick the book.

### hash index
**Meaning:** An index hashing keys to buckets, offering very fast equality lookups but no range or sort support.
**Usage:** "Hash index is fine for the session token lookup, we never range over it."
**Related:** B-tree index, index, index scan
**Plain:** A hash index turns each key into a bucket number, making exact-match lookups very fast. It can't find ranges or return results in order.
**Simple:** A coat check by ticket number finds coat 42 instantly, but can't hand you "all coats from 40 to 50" in order.

### composite index (multi-column index)
**Meaning:** An index ordered by several columns at once; usable only when the query constrains a leading prefix of those columns.
**Usage:** "Our composite index is (tenant_id, created_at) because tenant_id comes first."
**Related:** index, covering index, index selectivity
**Plain:** An index sorted by several columns at once, such as last name then first name. It only helps when the search includes the first column or columns in that order.
**Simple:** A phone book sorted by surname then first name finds "Lee, Anna" fast, but can't help find everyone named Anna.

### covering index
**Meaning:** An index that contains every column a query needs, so the engine answers it from the index without visiting the table.
**Usage:** "Add the status column to make it a covering index for this list query."
**Related:** index-only scan, composite index, index
**Plain:** An index that already holds every column a query needs, so the database answers from the index without opening the table itself.
**Simple:** A class list with names and phone numbers: you can ring a parent without fetching each student's full file.

### index-only scan
**Meaning:** A plan that answers a query entirely from index entries, never reading the heap or table rows.
**Usage:** "The planner picked an index-only scan, so no heap fetches at all."
**Related:** covering index, index scan, visibility map
**Plain:** A way of running a query where every answer comes straight from the index entries, so the table's own rows are never read.
**Simple:** Answering "which pages mention apples?" using only the back-of-book index, without turning to a single page.

### unique index
**Meaning:** An index that additionally rejects duplicate key values, backing primary-key and unique constraints.
**Usage:** "A unique index on email caught the duplicate signup."
**Related:** unique constraint, index, index selectivity
**Plain:** A lookup list for a table that also refuses any value already present. The database uses it to stop two rows from sharing the same key, such as the same email.
**Simple:** Two people try signing up with the same email. The second signup is turned away because that email is already on the list.

### partial index (filtered index)
**Meaning:** An index built only over the rows matching a predicate, such as active rows or non-null values.
**Usage:** "A partial index on status = 'open' is tiny and covers every open-ticket query."
**Related:** expression index, index, index selectivity
**Plain:** A lookup list built only for the rows that meet a chosen rule, such as tickets still open. It stays small and speeds up searches that ask for exactly those rows.
**Simple:** A library keeps a card box only for books currently checked out, so finding a borrowed book is quick.

### expression index (functional index)
**Meaning:** An index on the result of an expression, such as lower(email), so queries using that expression can use it.
**Usage:** "Case-insensitive logins use an expression index on lower(email)."
**Related:** partial index, stored function, index
**Plain:** A lookup list built on a computed version of a value, such as an email turned all lowercase. Searches that use the same computation can then find rows quickly.
**Simple:** Someone logs in as "Ana@Mail.com". The app lowercases it and finds ana@mail.com in a list where every email was saved lowercase.

### clustered index
**Meaning:** An index whose leaf level is the table itself, defining physical row order; a table has at most one.
**Usage:** "In this engine the primary key is the clustered index, so random keys scatter inserts."
**Related:** secondary index, heap file, index
**Plain:** A lookup order that is the table itself: rows are physically stored sorted by its key. Because rows can only sit in one order, a table gets at most one.
**Simple:** A dictionary's words are printed alphabetically, so the alphabet is both the search guide and the page order.

### secondary index (non-clustered index)
**Meaning:** An index storing key values plus pointers to the rows, separate from the table's physical order.
**Usage:** "The secondary index on order_date points back into the heap."
**Related:** clustered index, index-only scan, covering index
**Plain:** A separate lookup list holding key values plus pointers to where each row lives. The table keeps its own storage order, and a table can have several of these.
**Simple:** A cookbook's back index lists "chocolate" with page numbers, while the recipes themselves stay in chapter order.

### index selectivity
**Meaning:** How many rows a given key value distinguishes: high selectivity means few rows per value, which makes an index attractive.
**Usage:** "A boolean column has terrible selectivity, the planner ignores its index."
**Related:** index cardinality, cardinality estimation, index
**Plain:** How few rows each value in a lookup list points to. When each value matches only a few rows, the list is worth using; when values repeat across many rows, it helps little.
**Simple:** Searching a class by student name finds one person. Searching by "wears glasses: yes" still leaves half the class.

### index cardinality
**Meaning:** The number of distinct key values in an index, used by the planner to estimate how many rows a lookup returns.
**Usage:** "Cardinality dropped after the bulk import, so the statistics need refreshing."
**Related:** index selectivity, statistics, cardinality estimation
**Plain:** The number of different values stored in a lookup list. The database uses this count to guess how many rows a search will return before running it.
**Simple:** A shoe shop has sizes 36 to 46. Knowing there are eleven sizes, the clerk guesses roughly how many boxes each size request brings.

### index scan
**Meaning:** A plan node that walks an index, either for a key lookup or an ordered range, then fetches matching rows.
**Usage:** "The join produces an index scan on the outer table."
**Related:** index seek, sequential scan, index-only scan
**Plain:** A step in running a query where the database walks through a lookup list, either to one key or across a sorted range, then fetches each matching row.
**Simple:** A librarian runs a finger along the card catalog from "Ma" to "Me", pulling each listed book from the shelves.

### index seek
**Meaning:** A direct descent to one or a small range of index entries rather than scanning the whole index.
**Usage:** "With the equality predicate the engine does a seek instead of a scan."
**Related:** index scan, B-tree index, index
**Plain:** Jumping straight to one entry, or a short stretch of entries, in a lookup list instead of reading the whole list from the start.
**Simple:** You open a phone contact list and tap the letter S on the side, landing right on Sam.

### sequential scan (full table scan, seq scan)
**Meaning:** Reading every row of a relation in storage order, cheapest when the query needs most of the table.
**Usage:** "For a 10 percent filter a sequential scan beats random index reads."
**Related:** index scan, bitmap index scan, index selectivity
**Plain:** Reading every row of a table in the order it is stored. It is the cheapest way when a query needs most of the table anyway.
**Simple:** To count every red sock in the drawer, you simply pull out all the socks one by one.

### bitmap index scan
**Meaning:** A plan that builds a bitmap of matching row positions from one or more indexes, then reads the pages in order.
**Usage:** "Two predicates were combined with a bitmap index scan before the heap fetch."
**Related:** index scan, sequential scan, query plan
**Plain:** The database first marks which row positions match, using one or more lookup lists, then reads those storage pages in order instead of jumping around randomly.
**Simple:** You tick every recipe page that is vegetarian and quick, then flip through the book front to back, stopping only at ticked pages.

### index bloat
**Meaning:** The growth of index size from dead tuples, stale entries or over-wide keys, which wastes cache and slows scans.
**Usage:** "Rebuild the index to remove the bloat after the bulk delete."
**Related:** vacuum, index, page cache
**Plain:** A lookup list growing larger than needed because it still holds entries for deleted or outdated rows. The extra size wastes memory and slows searches through it.
**Simple:** A phone contact list still holds hundreds of old numbers nobody uses, so scrolling to a real friend takes longer.

### query planner (optimizer)
**Meaning:** The component that enumerates access paths and join orders and picks the cheapest plan using statistics and cost constants.
**Usage:** "The planner chose a hash join because the estimate said 200 rows."
**Related:** query plan, cost estimate, statistics
**Plain:** The part of a database that considers different ways to run a query, such as which lists to use and which tables to combine first, and picks the cheapest using stored facts about the data.
**Simple:** A map app compares the highway, back roads and a ferry, then suggests the route it expects to be quickest.

### query plan
**Meaning:** The tree of operations the planner selected to execute a query, with access methods, joins and estimated costs.
**Usage:** "Read the query plan bottom-up to find where the row estimate is off."
**Related:** EXPLAIN, query planner, cost estimate
**Plain:** The step-by-step recipe the database picked for running a query: how each table is read, how tables are combined, and how much work each step is expected to cost.
**Simple:** Before a trip, the map app shows: drive to the station, take the train, then walk two blocks.

### EXPLAIN
**Meaning:** The statement that prints the planner's chosen plan for a query without running it.
**Usage:** "Run EXPLAIN and check whether the index is actually used."
**Related:** EXPLAIN ANALYZE, query plan, cost estimate
**Plain:** A command that shows the plan the database would use for a query, without actually running the query.
**Simple:** You ask the map app for directions and read the route, but you never leave the house.

### EXPLAIN ANALYZE
**Meaning:** The variant that executes the query and reports actual row counts and timings next to the estimates.
**Usage:** "EXPLAIN ANALYZE showed the estimate of 1 row against 40 thousand actual."
**Related:** EXPLAIN, cardinality estimation, query plan
**Plain:** A version of EXPLAIN that actually runs the query and shows the real number of rows and time for each step beside the database's earlier guesses.
**Simple:** You follow the map app's route and note each leg's real travel time next to the app's prediction.

### cost estimate
**Meaning:** The planner's numeric guess at the work a plan node will do, expressed in internal units such as page reads and CPU operations.
**Usage:** "The cost estimate of the index path is lower only inside a transaction."
**Related:** query planner, cardinality estimation, query plan
**Plain:** The database's number-based guess of how much work a step in a plan will take, measured in its own units such as storage pages read and calculations done.
**Simple:** Before cooking, you guess one recipe needs three pots and ten minutes of chopping, another just one pot.

### cardinality estimation
**Meaning:** The planner's prediction of how many rows each step produces, the single strongest influence on plan choice.
**Usage:** "Bad cardinality estimation made the planner pick a nested loop for a huge join."
**Related:** statistics, histogram, cost estimate
**Plain:** The database's prediction of how many rows each step of a query will produce. This guess shapes which plan it chooses more than anything else.
**Simple:** A party host guesses ten guests and buys one pizza. Fifty show up, and the whole plan falls apart.

### statistics (table statistics)
**Meaning:** Samples and summaries of column value distributions, null fractions and distinct counts that the planner reads.
**Usage:** "The stale statistics claimed the table was empty."
**Related:** ANALYZE, histogram, cardinality estimation
**Plain:** Summaries the database keeps about each column, such as how values are spread out, how many are empty and how many are different. The planner reads them to make its guesses.
**Simple:** A shop owner keeps a note: "mostly small shirts sell, few large ones," and orders stock based on it.

### histogram
**Meaning:** A distribution summary of values in a column, often bucketed, that lets the planner estimate selectivity for ranges.
**Usage:** "The planner read the histogram and saw the upper half of the dates was empty."
**Related:** statistics, cardinality estimation, index selectivity
**Plain:** A summary that sorts a column's values into ranges and counts how many fall in each. The planner uses it to guess how many rows a range search will match.
**Simple:** A teacher groups test scores into 0–50, 51–80 and 81–100, then sees at a glance how many students scored high.

### ANALYZE
**Meaning:** The operation that recomputes statistics and histograms for a table or the whole database.
**Usage:** "Run ANALYZE after the bulk load or the plans stay wrong for hours."
**Related:** statistics, histogram, vacuum
**Plain:** A command that makes the database recount and refresh its summaries about a table's data, or the whole database's, so later plans use up-to-date guesses.
**Simple:** After a big delivery, the shop owner recounts every shelf and updates the stock notebook.

### join order
**Meaning:** The sequence in which relations are joined, deciding which table is the driving input and which are probed.
**Usage:** "The join order matters: the planner aimed to drive from the narrowest table."
**Related:** join, nested loop join, query planner
**Plain:** The order in which the database combines tables in a query. It decides which table is read first and which ones are then searched for matches.
**Simple:** Pairing socks, you could start with the small pile of blue ones and hunt matches in the big pile, or the reverse.

### nested loop join
**Meaning:** A join algorithm that loops over the outer relation and looks up matches in the inner one; excellent for small outer sets with an index.
**Usage:** "A nested loop join is fast here because the outer side is one row."
**Related:** hash join, join order, index seek
**Plain:** A way to combine two tables: for each row of the first, the database looks up matching rows in the second. It works best when the first side is small and the second has a lookup list.
**Simple:** For each of three names on your guest list, you flip to that name in the phone book.

### hash join
**Meaning:** A join algorithm that hashes the smaller input into memory and probes it with the larger one; fast for large unsorted equality joins.
**Usage:** "The hash join spilled the build side to disk."
**Related:** nested loop join, sort-merge join, spill to disk
**Plain:** A way to combine two tables: the database loads the smaller one into memory, sorted into quick-lookup buckets, then checks each row of the larger one against those buckets.
**Simple:** You sort party name tags into boxes by first letter, then each arriving guest grabs theirs from the right box.

### sort-merge join (merge join)
**Meaning:** A join that sorts both inputs on the join key and merges them; suited to pre-sorted data and range conditions.
**Usage:** "Both inputs were already ordered, so the sort-merge join needed no sort."
**Related:** hash join, nested loop join, join order
**Plain:** A way to combine two tables: both are sorted by the matching value, then walked side by side to pair matches. It suits data that is already sorted and range comparisons.
**Simple:** Two alphabetized class lists are read together, top to bottom, ticking off each name that appears on both.

### predicate pushdown
**Meaning:** Pushing filter conditions as close to the data source as possible, into the scan or across a network boundary, so fewer rows flow upward.
**Usage:** "Filter by date inside the view so predicate pushdown applies before the join."
**Related:** query plan, index condition pushdown, query planner
**Plain:** Applying a filter as early as possible, right where the data is read or before it is sent over a network, so fewer rows travel through the later steps.
**Simple:** Instead of shipping every apple and then throwing out bruised ones, the farm sorts them first and ships only good apples.

### index condition pushdown
**Meaning:** Evaluating index-level filters during the index scan instead of after fetching the row, cutting random reads.
**Usage:** "With index condition pushdown the second predicate was checked before the heap fetch."
**Related:** predicate pushdown, index scan, query plan
**Plain:** Checking extra filter conditions while reading the lookup list itself, before fetching the full row, so fewer rows have to be fetched from storage.
**Simple:** A librarian reads the catalog card and skips books published before 2000 without walking to their shelves.

### N+1 query problem
**Meaning:** An access pattern that issues one query for a list and then one more per item, turning one round trip into hundreds.
**Usage:** "The order list triggered an N+1 query problem on the customer relation."
**Related:** eager loading, lazy loading, connection pool
**Plain:** A program asks the database for a list, then sends one more request for each item in it. One trip becomes many, and the page slows down.
**Simple:** A waiter brings a menu, then walks to the kitchen separately for each of twenty dishes' prices.

### eager loading
**Meaning:** Fetching related rows together with the parent, through a join or a batched IN query, avoiding extra per-row queries.
**Usage:** "Eager loading the line items cut the request from 200 queries to 2."
**Related:** N+1 query problem, lazy loading, join
**Plain:** Fetching related data together with the main data in one combined request or a single batch, instead of asking again for each row later.
**Simple:** A waiter brings the whole table's drinks on one tray instead of making a trip for each glass.

### lazy loading
**Meaning:** Fetching related data only when it is accessed, convenient for single objects but a common source of N+1 queries in loops.
**Usage:** "Lazy loading is fine on the detail page and bad on the list page."
**Related:** eager loading, N+1 query problem
**Plain:** Fetching related data only at the moment the program first uses it. Handy for a single item, but in a loop it often causes one extra request per item.
**Simple:** A shopping app shows a product's reviews only when you tap "Reviews", not when the page first opens.

### prepared statement
**Meaning:** A query parsed and planned once on the server and executed many times with different parameters.
**Usage:** "We use a prepared statement per batch instead of rebuilding the SQL string."
**Related:** bind parameter, plan cache, statement timeout
**Plain:** A query the database reads and plans once, then runs many times with different values filled in, skipping the preparation work on each later run.
**Simple:** A coffee shop keeps a printed order form; each customer just fills in size and flavor instead of writing a new note.

### bind parameter
**Meaning:** A placeholder value supplied at execution time, separating query text from data and letting plans be reused.
**Usage:** "Pass the ids as bind parameters, do not concatenate them."
**Related:** prepared statement, plan cache
**Plain:** A placeholder in a query that receives its value when the query runs. It keeps the query text separate from the data and lets the database reuse the same plan.
**Simple:** A form letter says "Dear ___"; each copy gets a different name written into the blank, while the letter itself stays the same.

### connection pool
**Meaning:** A managed set of reusable open connections shared by the application, bounded to protect the database.
**Usage:** "Each worker keeps a pool of ten connections."
**Related:** connection pool exhaustion, prepared statement, statement timeout
**Plain:** A shared set of open connections to the database that the app reuses instead of opening new ones each time. Its size is capped so the database is not overwhelmed.
**Simple:** A bike-share station holds ten bikes; riders take one, return it, and the next rider reuses it.

### connection pool exhaustion
**Meaning:** A condition where every pooled connection is busy and new requests wait or fail, usually from leaks or long transactions.
**Usage:** "The slow report caused connection pool exhaustion across the API."
**Related:** connection pool, long-running transaction, statement timeout
**Plain:** Every connection in the app's shared set is in use, so new requests must wait or fail. It usually comes from connections never handed back or tasks holding them too long.
**Simple:** All ten station bikes are out, one rider never returns theirs, and the next people in line wait or walk away.

### lock contention
**Meaning:** Concurrent transactions competing for the same lock, so one waits while others hold it.
**Usage:** "The bulk update created lock contention on the hot account row."
**Related:** lock wait, row lock, concurrent write
**Plain:** Several tasks running at once need the same lock on a piece of data, so one must wait while another holds it.
**Simple:** Five roommates need the single bathroom at 8 a.m.; whoever is inside makes everyone else wait at the door.

### lock wait
**Meaning:** The time a statement spends blocked waiting for a lock it needs before it can proceed.
**Usage:** "Lock waits spiked when the migration held an exclusive lock on the table."
**Related:** lock contention, deadlock, statement timeout
**Plain:** The time a database command spends stuck, waiting for a lock that another task holds, before it can continue.
**Simple:** You stand outside the locked fitting room, holding your clothes, until the person inside comes out.

### slow query log
**Meaning:** A database-maintained list of statements that exceed a configured duration, used to find regressions.
**Usage:** "The slow query log pointed straight at the missing index."
**Related:** query plan, EXPLAIN ANALYZE, index
**Plain:** A list the database keeps of commands that took longer than a set time limit. Developers check it to spot what became slow.
**Simple:** A delivery app records every order that arrived later than promised, so the manager can see which routes keep lagging.

### keyset pagination (seek pagination)
**Meaning:** Fetching the next page by filtering after the last seen sort key rather than using an offset, so page cost stays constant.
**Usage:** "Switch to keyset pagination: OFFSET 500000 scans half the table."
**Related:** index, index seek, query plan
**Plain:** Getting the next page of results by asking for items after the last one already shown, instead of skipping a count of items. Each page costs about the same, however deep you go.
**Simple:** Reading a long book, you open right at your bookmark instead of counting pages from the start each time.

### correlated subquery
**Meaning:** A subquery that references a column of the outer query, typically evaluated once per outer row.
**Usage:** "The correlated subquery ran once per customer and dominated the runtime."
**Related:** semi-join, EXISTS subquery, query plan
**Plain:** A small query inside a bigger one that uses a value from the outer query's current row, so it usually runs again for every outer row.
**Simple:** For each customer on a list, a clerk walks back to the files to count that one customer's orders.

### EXISTS subquery (EXISTS predicate)
**Meaning:** A subquery predicate that tests only whether at least one matching row exists, usually rewriting to a semi-join.
**Usage:** "Replace IN with EXISTS on the large child table."
**Related:** semi-join, anti-join, correlated subquery
**Plain:** A check inside a query that only asks whether at least one matching row exists, without collecting them. The database can stop at the first match.
**Simple:** Asking "Is anyone home?" you stop at the first person who answers, not counting the whole family.

### spill to disk (disk spill, temp sort)
**Meaning:** The engine writing intermediate sort or hash data to temporary files when it exceeds its memory grant.
**Usage:** "The sort spilled to disk and doubled the query time."
**Related:** hash join, query plan, memory grant
**Plain:** When sorting or grouping data needs more memory than the database allowed it, the extra data is written to temporary files on disk, which is slower.
**Simple:** Your desk is too small for all the papers you are sorting, so some piles go on the floor and you keep bending down.

### plan cache
**Meaning:** Storage of prepared statement plans keyed by query text and parameters, reused across executions until invalidated.
**Usage:** "Parameterized queries share a plan cache entry, ad hoc SQL does not."
**Related:** prepared statement, bind parameter, query planner
**Plain:** A store of query plans the database already worked out, matched by query text, and reused on later runs until something makes them out of date.
**Simple:** A delivery driver keeps yesterday's route for the same addresses and reuses it until a road closes.

### memory grant (work memory)
**Meaning:** The per-operation memory the planner allocates for sorts, hashes and bitmaps before it must spill.
**Usage:** "Raise the memory grant for the reporting role only."
**Related:** spill to disk, hash join, query planner
**Plain:** The amount of memory the database sets aside for one step such as sorting or grouping. If the step needs more, it must move data to slower disk storage.
**Simple:** A kid gets one tray for sorting beads; when beads overflow the tray, the extras go into a box under the table.

### visibility map
**Meaning:** Per-page flags marking pages whose tuples are all visible to every transaction, enabling index-only scans and cheaper vacuum.
**Usage:** "After the vacuum the visibility map let the query skip heap fetches."
**Related:** index-only scan, vacuum, MVCC
**Plain:** Flags kept for each storage page saying whether every row on it is visible to everyone. Queries and cleanup can then skip checking those pages row by row.
**Simple:** A hotel board marks floors where every room is already cleaned, so housekeeping skips them entirely.

### autovacuum (PostgreSQL)
**Meaning:** PostgreSQL's background daemon that automatically runs VACUUM and ANALYZE on tables once enough rows have changed, reclaiming dead row space, preventing transaction ID wraparound and keeping planner statistics fresh.
**Usage:** "Autovacuum can't keep up with that hot table, so tune its scale factor down."
**Related:** vacuum (cleanup), ANALYZE, fragmentation (table bloat), PostgreSQL (Postgres)
**Plain:** A built-in helper in the PostgreSQL database that tidies up tables in the background, clearing out deleted data and refreshing the notes used to plan queries.
**Simple:** Like a cleaner who comes round automatically once the office bins are full enough.

### bulk insert (batch insert, COPY)
**Meaning:** Loading many rows in one operation, such as a multi-row INSERT or a dedicated loader like PostgreSQL COPY, instead of one statement per row. It cuts round trips, per-statement overhead and commit costs dramatically.
**Usage:** "Switch the import to COPY, the row-by-row inserts take an hour and the bulk load takes a minute."
**Related:** ETL (extract, transform, load), transaction, WAL (write-ahead log, transaction log)
**Plain:** Putting lots of records into a database in one big go instead of one at a time, which is much faster.
**Simple:** Like carrying all the shopping in one trolley trip instead of walking to the car for each item.

### BRIN index (block range index)
**Meaning:** A PostgreSQL index that stores only summary values, such as min and max, per range of table blocks. It is tiny and effective for very large tables whose column values follow physical order, like append-only timestamps.
**Usage:** "A BRIN index on created_at is a few megabytes and still skips most of the event table."
**Related:** index, B-tree index, partial index (filtered index), PostgreSQL (Postgres)
**Plain:** A very small index that only remembers the lowest and highest value for each chunk of a table, so the database can skip chunks that can't match.
**Simple:** Like boxes of old letters labeled "Jan to Mar 2020": you only open the box whose dates fit.

### GIN index (generalized inverted index)
**Meaning:** A PostgreSQL index type that maps each element inside a composite value, such as array items, JSONB keys or text lexemes, to the rows containing it. It speeds up containment and full-text queries at the cost of slower writes.
**Usage:** "Add a GIN index on the tags array so the @> filter stops scanning the table."
**Related:** inverted index, full-text search index, JSON / JSONB column, GiST index (generalized search tree)
**Plain:** An index that lists every word or item found inside a field and which records contain it, so searches inside lists, documents or text become fast.
**Simple:** Like the index at the back of a cookbook: look up "garlic" and see every recipe page that uses it.

### GiST index (generalized search tree)
**Meaning:** A PostgreSQL index framework for balanced trees over data that isn't simply ordered, such as geometric shapes, ranges and full-text. It supports overlap, containment and nearest-neighbour queries and underpins PostGIS and exclusion constraints.
**Usage:** "Put a GiST index on the booking range so the overlap check and exclusion constraint stay fast."
**Related:** GIN index (generalized inverted index), spatial index, index
**Plain:** An index for data that can't simply be sorted, like map areas or time ranges, that quickly finds things that overlap or are nearby.
**Simple:** Like grouping houses on a map into neighbourhoods, then streets, so finding houses near you skips the rest of the city.

### query profiling (hot query analysis)
**Meaning:** Measuring which queries consume the most total time, CPU or I/O across a workload, usually by aggregating statistics or slow logs, so tuning effort goes to the few hot-path queries that matter most.
**Usage:** "Query profiling showed one lookup runs a million times an hour, that's where the CPU goes."
**Related:** slow query log, pg_stat_statements (PostgreSQL query statistics), EXPLAIN ANALYZE
**Plain:** Measuring which database requests take up the most time overall, so you fix the ones that really slow things down.
**Simple:** Like checking which rooms burn the most electricity before deciding where to change the light bulbs.

### index rebuild (REINDEX)
**Meaning:** Recreating an index from scratch to remove bloat, fragmentation or corruption, using commands such as REINDEX or ALTER INDEX REBUILD, often concurrently or online to avoid blocking writes.
**Usage:** "The index is three times its natural size, schedule a REINDEX CONCURRENTLY tonight."
**Related:** index bloat, fragmentation (table bloat), index, autovacuum (PostgreSQL)
**Plain:** Building an index again from the start so it becomes compact and tidy, after many changes left gaps and waste in it.
**Simple:** Like rewriting a messy address book full of crossings-out into a fresh, neat one.

### leading wildcard search (LIKE '%term')
**Meaning:** A LIKE pattern that starts with a wildcard, such as '%smith', which a normal B-tree index cannot use because the matching rows are not grouped by prefix. Prefix patterns like 'smith%' can use the index; leading wildcards need trigram or full-text indexes.
**Usage:** "The search box does LIKE '%term%', so every keystroke scans the whole customers table."
**Related:** trigram index (pg_trgm), sargable predicate, B-tree index, full-text search index
**Plain:** Searching for text that ends with or contains something, rather than starting with it, can't use the normal sorted list and forces a full search.
**Simple:** A phone book finds names starting with "Sm" fast, but names ending in "son" means reading every page.

### materialized view refresh (REFRESH MATERIALIZED VIEW)
**Meaning:** Recomputing the stored result of a materialized view so it reflects current base data, either fully, concurrently without blocking readers, or incrementally where the database supports it. Refresh timing decides how stale the view can get.
**Usage:** "Refresh the materialized view concurrently every ten minutes so the dashboard never blocks."
**Related:** materialized view, staleness, cron job
**Plain:** Recalculating a saved summary of data so it matches the latest numbers. Until it is refreshed, the summary shows older figures.
**Simple:** Like reprinting the menu board each evening so it matches today's prices.

### max_connections (connection limit)
**Meaning:** The database server setting capping how many client connections can be open at once. Each connection costs memory and scheduling overhead, so high-traffic apps share a smaller number through a connection pooler instead of raising the limit.
**Usage:** "We hit max_connections during the deploy because every new pod opened fifty connections."
**Related:** connection pool, PgBouncer (connection pooler), connection pool exhaustion
**Plain:** The most programs that can be connected to the database at the same time. Past that number, new ones are turned away.
**Simple:** Like a restaurant with forty seats: the forty-first guest waits outside however hungry.

### parallel query (parallel execution)
**Meaning:** Executing parts of a single query, such as scans, joins and aggregates, in several worker processes or threads at once and combining the results. It speeds up large analytic queries on multi-core servers.
**Usage:** "The report got four times faster once the planner used parallel query on the big scan."
**Related:** query plan, OLAP vs OLTP, vectorized execution
**Plain:** The database splits one big question into pieces and works on them at the same time with several helpers, then joins the answers.
**Simple:** Like four friends each counting one quarter of a jar of coins, then adding their totals.

### parameter sniffing
**Meaning:** When a database compiles and caches a plan using the parameter values of the first execution, then reuses it for later values with very different data distributions, causing sudden slow queries. Common in SQL Server and other plan-caching engines.
**Usage:** "Same procedure, same code, but it's slow today: classic parameter sniffing from a rare customer ID."
**Related:** plan cache, query plan, prepared statement, statistics (table statistics)
**Plain:** The database plans a query based on the first values it sees and keeps that plan, even when later values would need a very different approach.
**Simple:** Like planning every trip by bike because the first one was next door, then cycling to another city.

### pg_stat_statements (PostgreSQL query statistics)
**Meaning:** A PostgreSQL extension that tracks normalized query text with aggregated execution counts, total and mean time, rows and buffer usage. It is the standard starting point for finding the most expensive queries.
**Usage:** "Sort pg_stat_statements by total_exec_time and the top three queries explain most of the load."
**Related:** query profiling (hot query analysis), slow query log, PostgreSQL (Postgres)
**Plain:** An add-on for the PostgreSQL database that keeps running totals of how often each kind of query runs and how long it takes.
**Simple:** Like a till report showing how many of each item sold and how long each took to make.

### PgBouncer (connection pooler)
**Meaning:** A lightweight proxy that sits in front of PostgreSQL and multiplexes many client connections onto a small pool of server connections, in session, transaction or statement pooling modes. It protects the database from connection storms.
**Usage:** "Put PgBouncer in transaction mode in front of the database, the serverless functions open thousands of connections."
**Related:** connection pool, max_connections (connection limit), database proxy (ProxySQL)
**Plain:** A go-between program that lets many apps share a few connections to a PostgreSQL database, so the database isn't overwhelmed.
**Simple:** Like a receptionist who takes everyone's questions and passes them to a few busy experts in turn.

### query cache (result cache)
**Meaning:** A cache that stores the full result of a query keyed by its text and parameters, returning it directly when the same query repeats. Invalidation on writes is hard, which is why MySQL removed its built-in query cache in 8.0.
**Usage:** "Don't rely on the database query cache, any write to the table throws the whole entry away."
**Related:** cache invalidation, cache, materialized view
**Plain:** The database saves the answer to a question it just answered and hands it out again if the exact same question comes in.
**Simple:** Like a teacher keeping the answer sheet for a quiz handy, but having to redo it if a question changes.

### query hint (optimizer hint)
**Meaning:** A directive embedded in SQL that tells the optimizer to use a specific index, join method, join order or degree of parallelism instead of its own choice. Hints fix plans quickly but can age badly as data changes.
**Usage:** "We forced the index with a query hint until we can fix the stale statistics properly."
**Related:** query planner (optimizer), query plan, statistics (table statistics)
**Plain:** An instruction added to a database request that tells the database exactly how to do the work, instead of letting it decide.
**Simple:** Like telling a taxi driver which route to take instead of trusting their navigation app.

### sargable predicate (index-friendly condition)
**Meaning:** A WHERE condition the engine can answer with an index seek, typically a bare indexed column compared to a value. Wrapping the column in a function or calculation, like YEAR(created_at) = 2024, usually makes it non-sargable.
**Usage:** "Rewrite it as created_at >= '2024-01-01' so the predicate is sargable and uses the index."
**Related:** index, expression index (functional index), index scan, leading wildcard search (LIKE '%term')
**Plain:** A filter written so the database can jump straight to matching rows using its index. Changing the column inside the filter forces it to check every row.
**Simple:** Asking for "surnames starting with B" uses the phone book order; asking for "surnames with five letters" does not.

### statement timeout (query timeout)
**Meaning:** A limit on how long a single SQL statement may run before the database cancels it, set per server, role, session or query. It stops runaway queries from holding locks and connections indefinitely.
**Usage:** "Set a five-second statement timeout for the API role so one bad query can't pile up connections."
**Related:** timeout, lock timeout, connection pool exhaustion
**Plain:** A rule that stops any single database request that runs longer than a set time, so one slow request can't block everything.
**Simple:** Like a kitchen timer that ends any phone call after five minutes so the line stays free.

### trigram index (pg_trgm)
**Meaning:** An index built on overlapping three-character sequences of text, provided in PostgreSQL by the pg_trgm extension with GIN or GiST. It accelerates LIKE/ILIKE with wildcards anywhere and fuzzy similarity searches.
**Usage:** "A trigram index made the '%term%' search box go from seconds to milliseconds."
**Related:** GIN index (generalized inverted index), leading wildcard search (LIKE '%term'), full-text search index
**Plain:** An index that breaks text into small three-letter pieces so the database can quickly find words containing a fragment or words that are spelled similarly.
**Simple:** "Smith" becomes "smi", "mit", "ith", so a search for "mit" quickly finds both Smith and Goldsmith.

### unused index (duplicate index)
**Meaning:** An index the workload never reads, or one that duplicates another index's leading columns. It still costs storage, memory and extra work on every insert and update, so it should be found via usage stats and dropped.
**Usage:** "Index usage stats show six unused indexes on the orders table, each slowing every write."
**Related:** index, write amplification, index bloat
**Plain:** An index that nothing uses or that copies another one. It still takes space and slows down every change, so it is worth removing.
**Simple:** Like keeping two identical maps in the car and updating both every time a road changes.

### vectorized execution (batch execution)
**Meaning:** A query execution model where operators process batches of column values per call instead of one row at a time, reducing interpretation overhead and enabling SIMD instructions. Most modern analytic engines use it.
**Usage:** "The columnar engine uses vectorized execution, so the aggregate runs over 1,000 values per call."
**Related:** Columnar storage, SIMD (single instruction multiple data), OLAP vs OLTP
**Plain:** The database handles values in large groups at once instead of one record at a time, which makes big calculations much faster.
**Simple:** Like a cashier scanning a whole tray of identical cans at once instead of beeping each one.

### skip scan (index skip scan)
**Meaning:** An index access method that uses a composite index even though the query does not filter on its first column, by jumping through that column's distinct values. Efficient only when there are few of them. PostgreSQL supports it for B-trees since version 18.
**Usage:** "Status has only four values, so a skip scan still uses the index on status and date."
**Related:** composite index, index scan, index cardinality, query planner
**Plain:** The database uses a sorted list even though you left out the first sorting criterion.
**Simple:** To find all the Annas in a phone book for four villages, check under A in each.

### key lookup (bookmark lookup, heap fetch)
**Meaning:** The extra step from an index entry to the actual row to read columns that the index does not contain. For a few rows it is cheap; for many, the random accesses can cost more than reading the whole table.
**Usage:** "The key lookup runs 80,000 times, include the total column in the index."
**Related:** covering index, index-only scan, secondary index, sequential scan
**Plain:** After finding the entry in the index, the database still has to fetch the actual data.
**Simple:** The index at the back of the book gives page 212, but you still have to turn to it.

### row estimate error (misestimate)
**Meaning:** A large gap between the number of rows the planner expected and the number it actually got. It leads to bad choices, such as a nested loop over a million rows. Usual causes are stale statistics or correlated columns.
**Usage:** "Estimated 1 row, actual 400,000: that misestimate explains the nested loop."
**Related:** cardinality estimation, statistics, EXPLAIN ANALYZE, extended statistics
**Plain:** The database guessed wrongly how much data it would find and chose a slow way.
**Simple:** Taking the bicycle because you expected one shopping bag, then standing there with twelve.

### extended statistics (multi-column statistics)
**Meaning:** Additional planner statistics about how columns relate, such as city and postcode. Without them the planner treats conditions as independent and badly underestimates how many rows match. In PostgreSQL they are created with CREATE STATISTICS.
**Usage:** "Create extended statistics on make and model, the planner thinks they're independent."
**Related:** cardinality estimation, row estimate error, ANALYZE, histogram
**Plain:** Telling the database that two details belong together so it guesses better.
**Simple:** Knowing someone lives in Paris makes France no surprise at all.

### plan regression (plan flip)
**Meaning:** A query that suddenly gets slow because the optimizer picks a different plan, for example after new statistics, data growth or an upgrade, although nobody changed the query. Plan history or fixed plans help to find and stop it.
**Usage:** "Nothing was deployed, it's a plan regression after last night's ANALYZE."
**Related:** query plan, statistics, parameter sniffing, query hint
**Plain:** A query becomes slow overnight because the database chose another way of running it.
**Simple:** The satnav suddenly takes you through the village, though you typed the same address.

### work_mem and shared_buffers (PostgreSQL memory settings)
**Meaning:** Two central PostgreSQL settings. shared_buffers is the shared page cache; work_mem is the limit for each sort or hash step, so one query can use it several times. Set too high with many connections, it can exhaust memory.
**Usage:** "Raise work_mem only for the report session, not globally."
**Related:** buffer pool, spill to disk, memory grant, max_connections
**Plain:** How much memory the database gets for its cache and for each sorting job.
**Simple:** The kitchen's shared fridge and the size of each cook's worktop.

### wait event
**Meaning:** What a database session is currently waiting for, such as a lock, disk read or client. Sampling wait events shows whether slowness comes from CPU, storage, locking or the application, instead of guessing.
**Usage:** "Most sessions show a lock wait event, so more CPU won't help."
**Related:** lock wait, slow query log, pg_stat_statements
**Plain:** A note that shows what the database is waiting for right now.
**Simple:** Asking everyone in the queue what is holding them up, before opening another counter.

### unindexed foreign key
**Meaning:** A foreign key column without its own index. Many databases, including PostgreSQL, do not create one automatically, so joins and deletes in the parent table scan the whole child table and may hold locks for long.
**Usage:** "Deleting one customer takes 40 seconds because orders.customer_id is an unindexed foreign key."
**Related:** foreign key, cascading delete, sequential scan, index
**Plain:** A link between tables that is slow to follow because no index was made for it.
**Simple:** Before a teacher leaves, someone has to go through every pupil's file to see who was theirs.

### invisible index vs hypothetical index
**Meaning:** An invisible index is kept up to date but ignored by the planner, which helps to test whether it can be dropped safely. A hypothetical index is the opposite: it does not exist, but the planner pretends it does to show whether it would help.
**Usage:** "Make it invisible for a week before we drop it for good."
**Related:** unused index, query planner, index, EXPLAIN
**Plain:** Hiding an index to see whether anybody misses it.
**Simple:** Putting the gadget in the cellar for a month before giving it away.

### transaction pooling vs session pooling
**Meaning:** Two modes of a connection pooler. Session pooling keeps a server connection until the client leaves; transaction pooling lends it out per transaction, so far more clients fit, but session state such as SET values or advisory locks no longer works reliably.
**Usage:** "The advisory lock disappears because we're on transaction pooling."
**Related:** PgBouncer, connection pool, prepared statement, advisory lock
**Plain:** Either you keep a database connection all day, or only for each single task.
**Simple:** A desk of your own, or a shared desk that is cleared after every task.

### connection leak
**Meaning:** Application code that takes a connection from the pool and does not return it, often on an error path. The pool slowly empties until all requests hang. Always releasing in a finally block or scoped construct prevents it.
**Usage:** "It hangs after two hours, that smells like a connection leak in the export job."
**Related:** connection pool exhaustion, resource leak, idle in transaction, timeout
**Plain:** The program borrows database connections and forgets to give them back.
**Simple:** Library books that never come back until the shelf is empty.

### latency
**Meaning:** The time one database request takes, from sending a query to receiving its result, including network, waiting and execution. Teams watch percentiles such as p50 and p99 rather than only the average, which hides slow cases.
**Usage:** "Query latency is fine on average, but p99 doubled after the release."
**Related:** throughput, tail latency, round trip, slow query
**Plain:** How long you wait for the database to answer one request.
**Simple:** The time between ordering one coffee and having it in your hand.

### throughput (queries per second, QPS, TPS)
**Meaning:** How much work a database completes in a given time, counted as QPS (queries per second) or TPS (transactions per second). It depends on the query mix, and near saturation adding load raises latency instead of throughput.
**Usage:** "We handle a few thousand TPS, but those are tiny inserts, not the reporting queries."
**Related:** latency, benchmark, load testing, connection pool
**Plain:** How many requests the database gets through each second.
**Simple:** Not how long one car takes on the road, but how many cars pass the bridge every minute.

### tail latency (p99 query time)
**Meaning:** The duration of the slowest requests, often described by p99, the time that 99 percent of queries beat. Causes include lock waits, cold cache, checkpoints and large tenants. A page issuing many queries is likely to hit at least one slow one.
**Usage:** "Our p99 query time spikes during backups, even though the median is flat."
**Related:** latency, percentile, lock wait, checkpoint
**Plain:** The wait experienced in the worst few cases, which averages don't show.
**Simple:** A bus is usually on time, but once in a hundred rides it is very late, and riders remember that one.

### query tuning (query optimization)
**Meaning:** Making a query do less work by reading its plan, then adding or changing indexes, rewriting the SQL, refreshing statistics or adjusting the data model. Changes are confirmed by measuring with realistic data.
**Usage:** "After some query tuning it reads a few hundred pages instead of the whole table."
**Related:** EXPLAIN, index, query plan, statistics
**Plain:** Improving how a request is written or supported so the database answers it with less effort.
**Simple:** Taking a shortcut through town instead of driving every street to find one house.

### slow query
**Meaning:** A statement that takes longer than is acceptable, often because it scans far more rows than it returns, waits on locks or sorts large amounts. Slow query logs and statistics views help find the worst ones.
**Usage:** "The slow query log shows the same search running for eight seconds."
**Related:** slow query log, EXPLAIN, missing index, lock wait
**Plain:** A request to the database that takes too long to answer.
**Simple:** Asking for one receipt and watching the clerk go through every box in the storeroom.

### missing index
**Meaning:** The situation where a frequent filter, join or sort has no suitable index, so the database reads far more rows than needed, often the whole table. The plan and the number of rows discarded point to it.
**Usage:** "There's a missing index on customer_id, every order lookup scans the table."
**Related:** sequential scan, composite index, foreign key, EXPLAIN
**Plain:** The database has no shortcut for this kind of search and has to check everything.
**Simple:** A thick manual without an index at the back: you turn every page to find one word.

### over-indexing
**Meaning:** Having more indexes than the queries need. Every insert, delete and many updates must maintain them, and they take disk and memory. Unused and duplicate indexes are candidates for removal after checking replicas and rare jobs.
**Usage:** "This table has eleven indexes and half are never read, that's why writes crawl."
**Related:** write amplification, unused index, composite index, index maintenance
**Plain:** Too many shortcuts slow down saving, because each one has to be updated.
**Simple:** A book with twenty different indexes means editing twenty lists whenever you add a page.

### index column order (leftmost prefix rule)
**Meaning:** A composite B-tree index is sorted by its first column, then the next. Queries use it efficiently when they constrain the leading columns, so equality filters usually come first and a range or sort column after them.
**Usage:** "The index is on country then city, filtering only by city can't use it well."
**Related:** composite index, B-tree, selectivity, sort avoidance
**Plain:** The order of fields in a combined index decides which searches it can speed up.
**Simple:** A phone book sorted by surname, then first name, is little help if you only know the first name.

### index on low-selectivity column (boolean index)
**Meaning:** An index on a column with very few distinct values, such as a true-false flag, matches a large share of rows, so the optimizer often prefers a scan. A partial index or composite index helps when the searched value is rare.
**Usage:** "Don't index is_active alone, make it a partial index for the few inactive rows."
**Related:** selectivity, partial index, full table scan, query optimizer
**Plain:** A shortcut is not much use if the answer covers half of everything anyway.
**Simple:** A bookmark for every page with text on it saves no time compared with reading straight through.

### INCLUDE columns
**Meaning:** Extra columns stored in an index's leaf entries but not part of its search key, supported by PostgreSQL and SQL Server. They let a query be answered from the index alone, at the cost of a larger index.
**Usage:** "Add total as an INCLUDE column and this lookup becomes index-only."
**Related:** covering index, index-only scan, composite index, B-tree
**Plain:** Additional details copied into an index so the database needn't visit the table for them.
**Simple:** A contact list sorted by name that also shows the phone number, so you never open the full file.

### descending index
**Meaning:** An index whose column is stored from highest to lowest. A single-column ascending B-tree can usually be read backwards, so it matters mostly in composite indexes that mix directions, such as customer ascending and date descending.
**Usage:** "Make created_at a descending index column so it matches the feed's sort order."
**Related:** composite index, ORDER BY, sort avoidance, backward index scan
**Plain:** An index arranged so that the biggest or newest values come first.
**Simple:** A pile of mail per person with the latest letter on top.

### multicolumn sort with index (sort avoidance)
**Meaning:** When an index already stores rows in the order a query asks for, including column directions, the database reads them in sequence and skips a separate sort. With a LIMIT it can stop after the first rows.
**Usage:** "Match the index to the ORDER BY and the sort step disappears from the plan."
**Related:** composite index, ORDER BY, descending index, top-N heapsort
**Plain:** If data is already filed in the order you want, nothing needs sorting first.
**Simple:** Taking the first ten folders from an alphabetized drawer instead of collecting all of them and sorting.

### index merge (bitmap AND)
**Meaning:** Using several indexes for one query and combining their matches, by intersection for AND or union for OR. PostgreSQL does it with bitmap scans, MySQL calls it index merge. One suitable composite index is often faster.
**Usage:** "The plan shows a BitmapAnd of two indexes, a composite one would save that work."
**Related:** bitmap heap scan, composite index, EXPLAIN, OR condition performance
**Plain:** Two separate shortcuts are used together and only the right overlap is kept.
**Simple:** One list of red cars and one of vans: you keep the plates appearing on both.

### index locality (random insert cost)
**Meaning:** How close together new index entries land. Increasing keys fill the same few pages, while random keys such as UUIDv4 scatter writes across the whole index, causing more cache misses, page splits and disk traffic once it outgrows memory.
**Usage:** "Inserts slowed down because random keys ruined index locality."
**Related:** page split, UUIDv4 vs sequential ID, buffer cache, B-tree
**Plain:** Adding entries in order keeps the work in one spot. Random ones make the database jump all over.
**Simple:** Adding today's letters at the end of one drawer, versus opening a different drawer for every letter.

### OR condition performance (UNION rewrite)
**Meaning:** Conditions joined by OR, especially on different columns or tables, can stop the optimizer from using indexes well. Rewriting as separate indexed queries combined with UNION sometimes helps. UNION removes duplicate rows, so check that the result stays the same.
**Usage:** "The OR across email and phone scans everything, try two queries with UNION."
**Related:** index merge, UNION, EXPLAIN, query rewrite
**Plain:** Searching for either this or that can be slow, and asking twice and combining may be quicker.
**Simple:** Looking up a name in one index and a number in another beats reading every card for either one.

### IN list with thousands of values
**Meaning:** A filter listing a huge number of literals makes long SQL text that costs memory and time to parse and plan, may hit parameter limits and can't share a cached plan well. An array parameter or a temporary table joined to the data is often better.
**Usage:** "The ORM sends an IN list with thousands of IDs, load them into a temp table instead."
**Related:** temporary table, prepared statement, query batching, plan cache
**Plain:** Giving the database a gigantic list to match against makes it slow before it even starts searching.
**Simple:** Reading ten thousand names over the phone, instead of handing over a printed sheet.

### offset pagination (deep pagination)
**Meaning:** Paging with OFFSET and LIMIT. The database still produces and discards all skipped rows, so later pages get slower, and inserts between requests can shift items. Keyset pagination continues after the last seen value instead.
**Usage:** "Page 5000 times out because offset pagination reads everything before it."
**Related:** keyset pagination, LIMIT, cursor pagination, count query for pagination
**Plain:** To show a late page, the database first counts past every earlier entry.
**Simple:** Finding page 300 of a notebook without page numbers by leafing through the first 299 every time.

### count query for pagination
**Meaning:** An extra COUNT query that finds the total number of matches to show page numbers. It may have to visit every matching row and can cost far more than fetching the page. Alternatives are estimates, cached counts or just a next button.
**Usage:** "The page loads fast, it's the count query for pagination that takes three seconds."
**Related:** offset pagination, counter cache, keyset pagination, estimated count
**Plain:** Counting every result just to say how many pages there are can be the slowest part.
**Simple:** Counting every grain in the jar before serving one spoonful.

### fetch size (row prefetch)
**Meaning:** The number of rows a database driver retrieves in each network trip while reading a result. Too small causes many round trips, too large uses much memory. Some drivers load the whole result unless configured to stream.
**Usage:** "Raise the fetch size for the export, it's doing a round trip every ten rows."
**Related:** round trip, server-side cursor, database driver, streaming results
**Plain:** How many records are carried over at a time from the database to the program.
**Simple:** Carrying groceries from the car one apple at a time, or a bag per trip.

### round trip (network round trip)
**Meaning:** One message from the application to the database and the reply back. Its delay is paid for every sequential statement, so many quick queries add up, especially when app and database are far apart.
**Usage:** "Each insert is fast, but thousands of round trips make the job crawl."
**Related:** latency, query batching, chatty application, pipelining
**Plain:** The travel time for asking the database something and getting the answer back.
**Simple:** Walking to the shop and back for each ingredient takes longer than the buying itself.

### chatty application
**Meaning:** An application that sends many tiny queries, often one per item or field, where a few would do. Network round trips and per-query overhead dominate, while each statement looks fast on its own. Tracing requests reveals it.
**Usage:** "One page load runs 400 queries, that's a chatty application, not a slow database."
**Related:** N+1 query problem, round trip, query batching, ORM
**Plain:** A program that keeps bothering the database with lots of small questions.
**Simple:** A guest who calls the waiter separately for the fork, the napkin and the salt.

### query batching
**Meaning:** Combining many similar operations into fewer requests, such as one multi-row insert or one lookup for a list of keys. It cuts round trips and overhead. Oversized batches hold locks longer and use more memory.
**Usage:** "Batch the inserts in groups of a thousand instead of sending them one by one."
**Related:** round trip, bulk insert, N+1 query problem, DataLoader
**Plain:** Sending several requests together instead of one at a time.
**Simple:** Taking all the letters to the mailbox in one walk.

### query plan node (operator)
**Meaning:** One step in an execution plan, such as a scan, join, sort or aggregate, that takes rows from its child steps and passes results upward. Each shows estimates, and with actual execution also real row counts and timing.
**Usage:** "The expensive plan node is the sort, everything below it is quick."
**Related:** EXPLAIN, execution plan, nested loop join, Volcano model
**Plain:** A single task within the database's step-by-step plan for answering a query.
**Simple:** One station on an assembly line that receives parts, does its job and passes them on.

### buffers in EXPLAIN (shared hit and read)
**Meaning:** PostgreSQL's BUFFERS option reports the pages each plan step touched. A shared hit was found in the database's own cache, a read had to be requested from the operating system, which may serve it from its cache or from disk.
**Usage:** "Run it with BUFFERS, the shared read count shows how cold the cache was."
**Related:** EXPLAIN ANALYZE, shared buffers, logical reads, buffer cache hit ratio
**Plain:** A report showing how much data a query handled and how much of it was already at hand.
**Simple:** Counting which ingredients were already on the counter and which had to be fetched from the cellar.

### plan visualizer (explain.dalibo.com, pgMustard)
**Meaning:** A tool that turns EXPLAIN output into a tree or chart and highlights costly steps and bad estimates, such as explain.dalibo.com or pgMustard. Plans can contain table names and data values, so check before sharing them online.
**Usage:** "Paste the JSON plan into a visualizer and see where the time goes."
**Related:** EXPLAIN ANALYZE, query plan node, row estimate error, query tuning
**Plain:** A program that draws the database's plan as a picture so the slow part stands out.
**Simple:** A subway map is easier to follow than a written list of every stop and transfer.

### generic plan vs custom plan
**Meaning:** For a prepared statement, a custom plan is built for the given parameter values, while a generic plan is built once and reused. Reuse saves planning time but can be poor when values differ widely in how many rows they match.
**Usage:** "It's only slow as a prepared statement, Postgres switched to a generic plan."
**Related:** prepared statement, plan cache, parameter sniffing, data skew
**Plain:** The database either makes a fresh plan for each value or reuses a one-size-fits-all plan.
**Simple:** Planning each delivery route by address, or always driving the same loop whether the stop is next door or far away.

### auto_explain
**Meaning:** A PostgreSQL module that writes the execution plans of statements exceeding a set duration into the server log. It catches the plan used at the moment of slowness. Timing actual execution adds overhead, so thresholds and sampling matter.
**Usage:** "Load auto_explain with a one second threshold and we'll see the bad plan when it happens."
**Related:** EXPLAIN, slow query log, pg_stat_statements, shared_preload_libraries
**Plain:** An add-on that automatically notes how slow requests were carried out.
**Simple:** A dashboard camera that saves the footage only when the drive goes badly.

### Query Store
**Meaning:** A SQL Server and Azure SQL feature that records query texts, execution plans and runtime statistics over time. It shows which queries got slower after a plan change and can force an earlier plan.
**Usage:** "Query Store shows the plan flipped last night, force the old one for now."
**Related:** execution plan, plan regression, parameter sniffing, wait statistics
**Plain:** A built-in history of how requests performed and which method the database used each time.
**Simple:** A training log that shows which route you ran each day and how long it took.

### Performance Schema and sys schema
**Meaning:** MySQL's Performance Schema collects detailed runtime measurements about statements, waits, locks and I/O. The sys schema provides readable views over it, such as the statements with the highest total time or tables scanned in full.
**Usage:** "Check the sys schema view of statement digests to see what's eating the time."
**Related:** slow query log, EXPLAIN, wait event, statement digest
**Plain:** MySQL's internal measurements, plus easier summaries of them.
**Simple:** A car's raw sensor readings and the dashboard that turns them into something you can read at a glance.

### fast locally, slow in production
**Meaning:** A query that performs well on a developer's machine but badly live, because small test data hides full scans and the planner picks different plans. Concurrency, lock waits, cold cache and network distance add to it.
**Usage:** "It's fast locally, slow in production, because my database has fifty rows."
**Related:** EXPLAIN ANALYZE, staging environment, load testing, statistics
**Plain:** Something that works quickly with a little test data struggles with the real amount and real traffic.
**Simple:** Finding a friend in your living room is instant. The same method in a full stadium takes all day.

### ORM-generated query
**Meaning:** SQL written by an object-relational mapper from code. It can select unneeded columns, join many tables or repeat lookups per item, so log the actual statements and read their plans when something is slow.
**Usage:** "Turn on SQL logging, the ORM-generated query joins six tables for one name."
**Related:** ORM, N+1 query problem, lazy loading, slow query log
**Plain:** An ORM (object-relational mapper) writes database requests for the programmer, and they aren't always efficient.
**Simple:** An assistant who does your shopping may bring back far more than you needed unless you check the list.

### logical reads (buffer gets)
**Meaning:** The number of data pages a query touches, whether they come from memory or disk. Because it barely depends on what happens to be cached, it is a steadier measure of work than elapsed time when comparing query versions.
**Usage:** "The new index cut logical reads from 80,000 to 12."
**Related:** buffer cache, page, physical reads, buffers in EXPLAIN
**Plain:** A count of how many blocks of data the database had to look at.
**Simple:** Counting the pages you flipped through, no matter whether the book was already on your desk.

### IOPS (input/output operations per second)
**Meaning:** The number of disk reads and writes storage can perform each second. Cloud volumes often cap it, and a database hitting the cap shows rising latency even with spare CPU. Better indexes, more memory or faster storage reduce the pressure.
**Usage:** "CPU is idle but we're pinned at the IOPS limit of the volume."
**Related:** I/O wait, throughput, buffer cache, provisioned storage
**Plain:** How many times per second the disk can be asked to read or write something.
**Simple:** A single librarian can fetch only so many books a minute, however fast the readers read.

### I/O wait
**Meaning:** Time in which a database process is stalled until storage finishes a read or write, and in operating system metrics, CPU idle time while such requests are outstanding. High values point to heavy disk reading, slow storage or too little cache.
**Usage:** "Most sessions are in I/O wait, so adding cores won't help."
**Related:** IOPS, wait event, buffer cache, checkpoint
**Plain:** The database is sitting still because it is waiting for the disk to deliver or save data.
**Simple:** A cook stands with empty hands while someone is still bringing the vegetables up from the cellar.

### CPU-bound query
**Meaning:** A query whose time goes mainly into processor work, such as sorting, hashing, aggregating, evaluating functions or decompressing, rather than waiting for storage or locks. Faster disks don't help, while less data, better indexes or parallel execution may.
**Usage:** "Everything is cached and it still takes five seconds, it's a CPU-bound query."
**Related:** I/O wait, hash join, parallel query, just-in-time compilation in databases (JIT)
**Plain:** The slowness comes from calculating, not from fetching the data.
**Simple:** All the ingredients are on the table, and the time goes into chopping them.

### buffer cache hit ratio
**Meaning:** The share of page requests served from the database's memory cache. A drop can signal a growing working set or large scans, but a high ratio doesn't prove queries are efficient, since they may read far too many cached pages.
**Usage:** "The buffer cache hit ratio looks great, yet that query still touches a million pages."
**Related:** buffer cache, working set, logical reads, shared buffers
**Plain:** How often the needed data is already in fast memory instead of having to be loaded.
**Simple:** How often the tool you want is already on your belt rather than back in the van.

### working set (active dataset)
**Meaning:** The portion of data and index pages a database uses regularly. When it fits in memory, most reads avoid the disk. When it grows beyond that, latency can climb sharply even though the traffic looks unchanged.
**Usage:** "Performance fell off a cliff when the working set stopped fitting in RAM."
**Related:** buffer cache, buffer cache hit ratio, IOPS, partitioning
**Plain:** The part of all stored data that is actually needed day to day.
**Simple:** The books you keep on your desk. Once you need more than fit there, you keep walking to the shelf.

### connection overhead
**Meaning:** The cost of opening and keeping database connections: network and TLS handshakes, authentication and server memory or a process per connection, as in PostgreSQL. Reusing connections through a pool avoids paying setup for each request.
**Usage:** "Opening a new connection per request adds more time than the query itself."
**Related:** connection pool, TLS connection, connection storm, PgBouncer
**Plain:** Just connecting to the database takes effort and memory before any real work is done.
**Simple:** Dialing, waiting and greeting for every single sentence, instead of staying on the line.

### connection storm
**Meaning:** A sudden flood of new connections, for example after a restart, failover or scale-out, that exhausts the server's CPU, memory or connection limit. Pooling, a proxy and retries with backoff and random delay soften it.
**Usage:** "After the failover every pod reconnected at once and the connection storm took it down again."
**Related:** connection pool, exponential backoff, thundering herd, max_connections
**Plain:** So many programs try to connect at the same moment that the database chokes.
**Simple:** Everyone redials the hotline the second it comes back, and the switchboard jams again.

### pool size
**Meaning:** The maximum number of database connections a connection pool keeps. Beyond what the server's cores and disks can run at once, more connections add contention instead of speed, and every application instance's pool counts toward the server limit.
**Usage:** "Ten instances with a pool size of 50 is 500 connections, that's why we hit the limit."
**Related:** connection pool, max_connections, query queueing, PgBouncer
**Plain:** How many open lines to the database a program keeps ready to share.
**Simple:** A kitchen with four burners doesn't cook faster with twenty cooks crowding around it.

### query queueing (admission control)
**Meaning:** Limiting how many statements run at the same time and making the rest wait, through a pool, a proxy or database workload settings. A short wait keeps memory and CPU from being overwhelmed and protects important work.
**Usage:** "Put reports in their own queue so they can't starve checkout queries."
**Related:** pool size, workload management, statement timeout, backpressure
**Plain:** Extra requests wait their turn so the database doesn't try to do everything at once.
**Simple:** A popular museum lets visitors in as others leave, so the rooms stay walkable.

### noisy neighbor
**Meaning:** Another tenant, application or job sharing the same database server or hardware and consuming CPU, disk or memory, so your queries slow down without any change on your side. Resource limits or separate instances contain it.
**Usage:** "Latency jumps every night because a noisy neighbor on the shared instance runs exports."
**Related:** multitenancy, resource limits, query queueing, IOPS
**Plain:** Someone else using the same machine hogs it, and your requests suffer.
**Simple:** One flatmate takes a long hot shower and yours turns cold.

### runaway query
**Meaning:** A statement that keeps consuming CPU, memory, disk or temporary space far beyond expectations, often from a missing join condition. A statement timeout stops it automatically, or an operator cancels or terminates the session.
**Usage:** "Kill the runaway query, it's filling the disk with temporary files."
**Related:** statement timeout, cartesian product, pg_cancel_backend, temporary files
**Plain:** A request that has gone out of control and won't finish in any reasonable time.
**Simple:** A tap left running: someone has to turn it off before the floor floods.

### top-N heapsort
**Meaning:** A sorting method PostgreSQL uses for ORDER BY with a LIMIT: it keeps only the best N rows seen so far in a small heap instead of sorting everything. The input is still read fully unless an index provides the order.
**Usage:** "The plan says top-N heapsort, so memory isn't the problem, the scan is."
**Related:** ORDER BY, LIMIT, sort avoidance, work_mem
**Plain:** To find the ten highest, the database keeps a running top ten rather than ordering the whole list.
**Simple:** Judging a pile of entries while holding only the three best so far, dropping one whenever a better one appears.

### hash aggregate vs sort aggregate
**Meaning:** Two ways to execute grouping. A hash aggregate keeps a running result per group in an in-memory table. A sort aggregate reads rows ordered by the grouping key and finishes one group at a time, which pays off when order already exists.
**Usage:** "It switched to a sort aggregate because the planner thought the groups wouldn't fit in memory."
**Related:** GROUP BY, work_mem, query plan node, spill to disk
**Plain:** The database either keeps a separate tally for each group, or lines the items up first and counts them group by group.
**Simple:** Counting mixed coins with one pile per value on the table, or first lining them up by value and counting each run.

### partition-wise join
**Meaning:** Joining two tables partitioned the same way on the join key by joining each matching pair of partitions separately. The smaller pieces need less memory and can run in parallel, though planning gets more expensive.
**Usage:** "Both tables are partitioned by tenant, so enable partition-wise join and compare the plan."
**Related:** partitioning, hash join, parallel query, partition key
**Plain:** Matching sections of two big tables are combined pair by pair instead of all at once.
**Simple:** Matching socks room by room, knowing each pair's other half is in the same room's laundry basket.

### join elimination
**Meaning:** An optimizer dropping a joined table from the plan when no column of it is needed and keys or constraints guarantee the join can't add or remove rows. It often applies to views that join more than a given query uses.
**Usage:** "The view joins customers, but thanks to join elimination we don't pay for it here."
**Related:** query optimizer, foreign key, unique constraint, view
**Plain:** The database skips combining a table when doing so couldn't change the answer.
**Simple:** You don't phone someone for information you're not going to use.

### subquery flattening (decorrelation)
**Meaning:** An optimizer rewriting a nested query into a join or semi-join, so it isn't run again for every outer row. Decorrelation does this for subqueries that refer to the outer row. Not every form can be rewritten.
**Usage:** "This correlated subquery isn't being flattened, write it as a join yourself."
**Related:** correlated subquery, semi-join, query rewrite, query optimizer
**Plain:** The database turns a question inside a question into one combined step, which is usually much faster.
**Simple:** Instead of walking to the archive once per name, you take the whole list and look everyone up in one visit.

### constant folding and query rewrite
**Meaning:** Transformations before plan selection: fixed expressions are computed once, redundant conditions removed and views or subqueries rearranged into equivalent forms. The result must return the same rows while giving the optimizer better options.
**Usage:** "Constant folding turns the date arithmetic into one value, so the index still applies."
**Related:** query optimizer, sargable predicate, subquery flattening, view
**Plain:** The database tidies up your request into a simpler one with the same answer before deciding how to run it.
**Simple:** A recipe saying two times three eggs is read as six eggs before anyone starts.

### Volcano model (iterator model)
**Meaning:** A way of executing query plans where each operator asks its child for the next row, processes it and hands it up. It is simple and avoids materializing everything, but per-row calls add overhead, which vectorized engines reduce by passing batches.
**Usage:** "The LIMIT stops early because in the Volcano model nothing is produced until asked for."
**Related:** query plan node, vectorized execution, pipeline breaker, just-in-time compilation in databases (JIT)
**Plain:** Each step of a plan requests one record at a time from the step before it.
**Simple:** A bucket line where each person asks for the next bucket only when their hands are free.

### just-in-time compilation in databases (JIT)
**Meaning:** Compiling parts of a query, such as filters and expressions, into machine code while it runs. It can speed long CPU-heavy queries, but compilation time can outweigh the gain for short ones, so it is controlled by cost thresholds or settings.
**Usage:** "JIT added half a second to a quick query, raise the threshold or turn it off."
**Related:** CPU-bound query, cost estimate, Volcano model, vectorized execution
**Plain:** The database turns part of your request into faster processor instructions on the spot, which takes a little preparation.
**Simple:** Making a custom tool pays off for a thousand screws, not for one.

### SIMD
**Meaning:** Single instruction, multiple data: processor instructions that apply one operation to several values at once. Analytical and vectorized database engines use it to filter, compare and sum batches of column values much faster.
**Usage:** "The columnar engine uses SIMD for that filter, that's why it chews through billions of rows."
**Related:** vectorized execution, columnar storage, CPU-bound query, batch processing
**Plain:** The processor handles several numbers in one go instead of one at a time.
**Simple:** Stamping eight envelopes with one press of a wide stamp.

### runtime filter (dynamic filtering)
**Meaning:** A filter built during execution from one side of a join, such as a set or Bloom filter of keys, and pushed to the other side's scan. It skips rows, files or partitions that can't match before they reach the join.
**Usage:** "Dynamic filtering prunes most of the fact table once the small dimension is read."
**Related:** Bloom filter, partition pruning, hash join, predicate pushdown
**Plain:** What the database learns from one table while running is used to skip useless data in another.
**Simple:** Once you know the guests all come from two streets, you only check mailboxes there.

### load testing
**Meaning:** Running a database with realistic queries, data volume and concurrency, at and above expected traffic, to find limits before users do. Watch latency percentiles, locks, connections and disk, not only average throughput.
**Usage:** "Load test with production-like data, ten users on an empty table tells us nothing."
**Related:** benchmark, tail latency, staging environment, connection pool
**Plain:** Trying out how the database copes with heavy use before the real rush.
**Simple:** Driving loaded trucks over a new bridge before opening it to traffic.

### benchmark
**Meaning:** A repeatable workload used to compare database settings, schemas or products, such as pgbench or a replay of your own queries. Results depend on data size, cache state, concurrency and hardware, so change one thing at a time.
**Usage:** "Run the benchmark twice, the first pass was warming up the cache."
**Related:** pgbench, load testing, throughput, latency
**Plain:** A standard test run the same way each time, so that results can be compared fairly.
**Simple:** Timing two runners on the same track, on the same day, over the same distance.

### denormalized counter (counter cache)
**Meaning:** A stored total, such as the number of comments on a post, kept on the parent row so pages needn't count child rows each time. It must be updated with the changes and can drift, and a very busy counter causes row contention.
**Usage:** "Keep a comments_count column and recalculate it now and then in case it drifts."
**Related:** denormalization, trigger, row lock contention, count query for pagination
**Plain:** The database keeps a running total instead of counting again every time someone looks.
**Simple:** A tally sheet by the jar, updated with each cookie taken, saves counting the cookies.

### summary table (rollup table)
**Meaning:** A table holding precomputed totals, such as sales per product per day, filled by jobs or triggers. Reports read far fewer rows, but the figures are only as fresh and correct as the last update, including late changes.
**Usage:** "The dashboard reads the daily rollup table, not the raw events."
**Related:** materialized view, downsampling, aggregation, ETL
**Plain:** Totals are worked out ahead of time and stored, so reports appear quickly.
**Simple:** A shop writes down each day's takings, so the monthly figure doesn't require adding every receipt.

### multithreading in query execution (thread pool)
**Meaning:** Using several threads inside the database server. A thread pool lets many connections share a limited set of workers, and some engines also split one large query across threads. PostgreSQL instead uses separate processes, including for parallel query workers.
**Usage:** "With the thread pool, thousands of idle connections don't each need their own thread."
**Related:** parallel query, connection pool, worker process, context switch
**Plain:** The database does several pieces of work at once, either for many users or within one big request.
**Simple:** A few waiters serve many tables in turns, and for a banquet several carry plates for the same table.
