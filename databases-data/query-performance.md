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
**Related:** bind parameter, plan cache, query timeout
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
**Related:** connection pool exhaustion, prepared statement, query timeout
**Plain:** A shared set of open connections to the database that the app reuses instead of opening new ones each time. Its size is capped so the database is not overwhelmed.
**Simple:** A bike-share station holds ten bikes; riders take one, return it, and the next rider reuses it.

### connection pool exhaustion
**Meaning:** A condition where every pooled connection is busy and new requests wait or fail, usually from leaks or long transactions.
**Usage:** "The slow report caused connection pool exhaustion across the API."
**Related:** connection pool, long-running transaction, query timeout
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
**Related:** lock contention, deadlock, query timeout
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

### query timeout
**Meaning:** A limit that cancels a statement after a set duration, freeing the connection but leaving the cause unexamined.
**Usage:** "The dashboard query hit its query timeout at thirty seconds."
**Related:** connection pool, lock wait, query plan
**Plain:** A time limit that cancels a database command if it runs too long. The connection is freed, but the reason for the slowness is not fixed.
**Simple:** An oven timer shuts the oven off after an hour, even though the cake still is not baked through.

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
