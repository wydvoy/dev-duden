# Query Performance

How storage layout, indexes, plans, statistics and connection behaviour decide how fast a database answers a query.

---

### index
**Meaning:** An auxiliary data structure that maps column values to the location of matching rows, trading write cost and space for faster lookups.
**Usage:** "The filter on customer_id needs an index or it scans the whole table."
**Related:** B-tree index, index scan, index selectivity

### B-tree index
**Meaning:** A balanced search tree index that orders keys so equality, range and sorted-order queries all stay logarithmic in depth.
**Usage:** "A B-tree index on created_at serves the range filter and the sort."
**Related:** hash index, composite index, index scan

### hash index
**Meaning:** An index hashing keys to buckets, offering very fast equality lookups but no range or sort support.
**Usage:** "Hash index is fine for the session token lookup, we never range over it."
**Related:** B-tree index, index, index scan

### composite index (multi-column index)
**Meaning:** An index ordered by several columns at once; usable only when the query constrains a leading prefix of those columns.
**Usage:** "Our composite index is (tenant_id, created_at) because tenant_id comes first."
**Related:** index, covering index, index selectivity

### covering index
**Meaning:** An index that contains every column a query needs, so the engine answers it from the index without visiting the table.
**Usage:** "Add the status column to make it a covering index for this list query."
**Related:** index-only scan, composite index, index

### index-only scan
**Meaning:** A plan that answers a query entirely from index entries, never reading the heap or table rows.
**Usage:** "The planner picked an index-only scan, so no heap fetches at all."
**Related:** covering index, index scan, visibility map

### unique index
**Meaning:** An index that additionally rejects duplicate key values, backing primary-key and unique constraints.
**Usage:** "A unique index on email caught the duplicate signup."
**Related:** unique constraint, index, index selectivity

### partial index (filtered index)
**Meaning:** An index built only over the rows matching a predicate, such as active rows or non-null values.
**Usage:** "A partial index on status = 'open' is tiny and covers every open-ticket query."
**Related:** expression index, index, index selectivity

### expression index (functional index)
**Meaning:** An index on the result of an expression, such as lower(email), so queries using that expression can use it.
**Usage:** "Case-insensitive logins use an expression index on lower(email)."
**Related:** partial index, stored function, index

### clustered index
**Meaning:** An index whose leaf level is the table itself, defining physical row order; a table has at most one.
**Usage:** "In this engine the primary key is the clustered index, so random keys scatter inserts."
**Related:** secondary index, heap file, index

### secondary index (non-clustered index)
**Meaning:** An index storing key values plus pointers to the rows, separate from the table's physical order.
**Usage:** "The secondary index on order_date points back into the heap."
**Related:** clustered index, index-only scan, covering index

### index selectivity
**Meaning:** How many rows a given key value distinguishes: high selectivity means few rows per value, which makes an index attractive.
**Usage:** "A boolean column has terrible selectivity, the planner ignores its index."
**Related:** index cardinality, cardinality estimation, index

### index cardinality
**Meaning:** The number of distinct key values in an index, used by the planner to estimate how many rows a lookup returns.
**Usage:** "Cardinality dropped after the bulk import, so the statistics need refreshing."
**Related:** index selectivity, statistics, cardinality estimation

### index scan
**Meaning:** A plan node that walks an index, either for a key lookup or an ordered range, then fetches matching rows.
**Usage:** "The join produces an index scan on the outer table."
**Related:** index seek, sequential scan, index-only scan

### index seek
**Meaning:** A direct descent to one or a small range of index entries rather than scanning the whole index.
**Usage:** "With the equality predicate the engine does a seek instead of a scan."
**Related:** index scan, B-tree index, index

### sequential scan (full table scan, seq scan)
**Meaning:** Reading every row of a relation in storage order, cheapest when the query needs most of the table.
**Usage:** "For a 10 percent filter a sequential scan beats random index reads."
**Related:** index scan, bitmap index scan, index selectivity

### bitmap index scan
**Meaning:** A plan that builds a bitmap of matching row positions from one or more indexes, then reads the pages in order.
**Usage:** "Two predicates were combined with a bitmap index scan before the heap fetch."
**Related:** index scan, sequential scan, query plan

### index bloat
**Meaning:** The growth of index size from dead tuples, stale entries or over-wide keys, which wastes cache and slows scans.
**Usage:** "Rebuild the index to remove the bloat after the bulk delete."
**Related:** vacuum, index, page cache

### query planner (optimizer)
**Meaning:** The component that enumerates access paths and join orders and picks the cheapest plan using statistics and cost constants.
**Usage:** "The planner chose a hash join because the estimate said 200 rows."
**Related:** query plan, cost estimate, statistics

### query plan
**Meaning:** The tree of operations the planner selected to execute a query, with access methods, joins and estimated costs.
**Usage:** "Read the query plan bottom-up to find where the row estimate is off."
**Related:** EXPLAIN, query planner, cost estimate

### EXPLAIN
**Meaning:** The statement that prints the planner's chosen plan for a query without running it.
**Usage:** "Run EXPLAIN and check whether the index is actually used."
**Related:** EXPLAIN ANALYZE, query plan, cost estimate

### EXPLAIN ANALYZE
**Meaning:** The variant that executes the query and reports actual row counts and timings next to the estimates.
**Usage:** "EXPLAIN ANALYZE showed the estimate of 1 row against 40 thousand actual."
**Related:** EXPLAIN, cardinality estimation, query plan

### cost estimate
**Meaning:** The planner's numeric guess at the work a plan node will do, expressed in internal units such as page reads and CPU operations.
**Usage:** "The cost estimate of the index path is lower only inside a transaction."
**Related:** query planner, cardinality estimation, query plan

### cardinality estimation
**Meaning:** The planner's prediction of how many rows each step produces, the single strongest influence on plan choice.
**Usage:** "Bad cardinality estimation made the planner pick a nested loop for a huge join."
**Related:** statistics, histogram, cost estimate

### statistics (table statistics)
**Meaning:** Samples and summaries of column value distributions, null fractions and distinct counts that the planner reads.
**Usage:** "The stale statistics claimed the table was empty."
**Related:** ANALYZE, histogram, cardinality estimation

### histogram
**Meaning:** A distribution summary of values in a column, often bucketed, that lets the planner estimate selectivity for ranges.
**Usage:** "The planner read the histogram and saw the upper half of the dates was empty."
**Related:** statistics, cardinality estimation, index selectivity

### ANALYZE
**Meaning:** The operation that recomputes statistics and histograms for a table or the whole database.
**Usage:** "Run ANALYZE after the bulk load or the plans stay wrong for hours."
**Related:** statistics, histogram, vacuum

### join order
**Meaning:** The sequence in which relations are joined, deciding which table is the driving input and which are probed.
**Usage:** "The join order matters: the planner aimed to drive from the narrowest table."
**Related:** join, nested loop join, query planner

### nested loop join
**Meaning:** A join algorithm that loops over the outer relation and looks up matches in the inner one; excellent for small outer sets with an index.
**Usage:** "A nested loop join is fast here because the outer side is one row."
**Related:** hash join, join order, index seek

### hash join
**Meaning:** A join algorithm that hashes the smaller input into memory and probes it with the larger one; fast for large unsorted equality joins.
**Usage:** "The hash join spilled the build side to disk."
**Related:** nested loop join, sort-merge join, spill to disk

### sort-merge join (merge join)
**Meaning:** A join that sorts both inputs on the join key and merges them; suited to pre-sorted data and range conditions.
**Usage:** "Both inputs were already ordered, so the sort-merge join needed no sort."
**Related:** hash join, nested loop join, join order

### predicate pushdown
**Meaning:** Pushing filter conditions as close to the data source as possible, into the scan or across a network boundary, so fewer rows flow upward.
**Usage:** "Filter by date inside the view so predicate pushdown applies before the join."
**Related:** query plan, index condition pushdown, query planner

### index condition pushdown
**Meaning:** Evaluating index-level filters during the index scan instead of after fetching the row, cutting random reads.
**Usage:** "With index condition pushdown the second predicate was checked before the heap fetch."
**Related:** predicate pushdown, index scan, query plan

### N+1 query problem
**Meaning:** An access pattern that issues one query for a list and then one more per item, turning one round trip into hundreds.
**Usage:** "The order list triggered an N+1 query problem on the customer relation."
**Related:** eager loading, lazy loading, connection pool

### eager loading
**Meaning:** Fetching related rows together with the parent, through a join or a batched IN query, avoiding extra per-row queries.
**Usage:** "Eager loading the line items cut the request from 200 queries to 2."
**Related:** N+1 query problem, lazy loading, join

### lazy loading
**Meaning:** Fetching related data only when it is accessed, convenient for single objects but a common source of N+1 queries in loops.
**Usage:** "Lazy loading is fine on the detail page and bad on the list page."
**Related:** eager loading, N+1 query problem

### prepared statement
**Meaning:** A query parsed and planned once on the server and executed many times with different parameters.
**Usage:** "We use a prepared statement per batch instead of rebuilding the SQL string."
**Related:** bind parameter, plan cache, query timeout

### bind parameter
**Meaning:** A placeholder value supplied at execution time, separating query text from data and letting plans be reused.
**Usage:** "Pass the ids as bind parameters, do not concatenate them."
**Related:** prepared statement, plan cache

### connection pool
**Meaning:** A managed set of reusable open connections shared by the application, bounded to protect the database.
**Usage:** "Each worker keeps a pool of ten connections."
**Related:** connection pool exhaustion, prepared statement, query timeout

### connection pool exhaustion
**Meaning:** A condition where every pooled connection is busy and new requests wait or fail, usually from leaks or long transactions.
**Usage:** "The slow report caused connection pool exhaustion across the API."
**Related:** connection pool, long-running transaction, query timeout

### lock contention
**Meaning:** Concurrent transactions competing for the same lock, so one waits while others hold it.
**Usage:** "The bulk update created lock contention on the hot account row."
**Related:** lock wait, row lock, concurrent write

### lock wait
**Meaning:** The time a statement spends blocked waiting for a lock it needs before it can proceed.
**Usage:** "Lock waits spiked when the migration held an exclusive lock on the table."
**Related:** lock contention, deadlock, query timeout

### slow query log
**Meaning:** A database-maintained list of statements that exceed a configured duration, used to find regressions.
**Usage:** "The slow query log pointed straight at the missing index."
**Related:** query plan, EXPLAIN ANALYZE, index

### keyset pagination (seek pagination)
**Meaning:** Fetching the next page by filtering after the last seen sort key rather than using an offset, so page cost stays constant.
**Usage:** "Switch to keyset pagination: OFFSET 500000 scans half the table."
**Related:** index, index seek, query plan

### correlated subquery
**Meaning:** A subquery that references a column of the outer query, typically evaluated once per outer row.
**Usage:** "The correlated subquery ran once per customer and dominated the runtime."
**Related:** semi-join, EXISTS subquery, query plan

### EXISTS subquery (EXISTS predicate)
**Meaning:** A subquery predicate that tests only whether at least one matching row exists, usually rewriting to a semi-join.
**Usage:** "Replace IN with EXISTS on the large child table."
**Related:** semi-join, anti-join, correlated subquery

### spill to disk (disk spill, temp sort)
**Meaning:** The engine writing intermediate sort or hash data to temporary files when it exceeds its memory grant.
**Usage:** "The sort spilled to disk and doubled the query time."
**Related:** hash join, query plan, memory grant

### plan cache
**Meaning:** Storage of prepared statement plans keyed by query text and parameters, reused across executions until invalidated.
**Usage:** "Parameterized queries share a plan cache entry, ad hoc SQL does not."
**Related:** prepared statement, bind parameter, query planner

### query timeout
**Meaning:** A limit that cancels a statement after a set duration, freeing the connection but leaving the cause unexamined.
**Usage:** "The dashboard query hit its query timeout at thirty seconds."
**Related:** connection pool, lock wait, query plan

### memory grant (work memory)
**Meaning:** The per-operation memory the planner allocates for sorts, hashes and bitmaps before it must spill.
**Usage:** "Raise the memory grant for the reporting role only."
**Related:** spill to disk, hash join, query planner

### visibility map
**Meaning:** Per-page flags marking pages whose tuples are all visible to every transaction, enabling index-only scans and cheaper vacuum.
**Usage:** "After the vacuum the visibility map let the query skip heap fetches."
**Related:** index-only scan, vacuum, MVCC
