# SQL Patterns

Everyday SQL clauses, query recipes and table design habits beyond the basics.

### SELECT DISTINCT (DISTINCT)
**Meaning:** A clause that removes duplicate rows from a result, comparing all selected columns together. It usually needs sorting or hashing, and using it to hide duplicates from a wrong join covers up the real bug.
**Usage:** "Don't add DISTINCT, the duplicates come from joining the tags table."
**Related:** GROUP BY, join, EXISTS subquery, aggregate function
**Plain:** It shows each different result only once.
**Simple:** Reading out a guest list and skipping names you have already called.

### SELECT * (select star)
**Meaning:** Selecting all columns of a table. Handy when exploring, but in application code it transfers unneeded data, prevents index-only scans and can break or leak fields when the table changes.
**Usage:** "Replace the SELECT * in the API, it now returns the new internal notes column."
**Related:** SELECT statement, covering index, projection, schema migration
**Plain:** Asking for every piece of information, though you only need two.
**Simple:** Ordering the whole menu because you want to try the soup.

### LIKE and ILIKE (pattern matching)
**Meaning:** Operators that compare text with a pattern, where % stands for any characters and _ for exactly one. ILIKE is PostgreSQL's case-insensitive version. A pattern starting with % cannot use a normal B-tree index.
**Usage:** "Use LIKE 'INV-%' so the index can help, not '%INV%'."
**Related:** leading wildcard search, trigram index, full-text search index, collation
**Plain:** Searching for text that begins with, ends with or contains something.
**Simple:** A crossword clue: starts with B, five letters.

### RETURNING clause (OUTPUT clause)
**Meaning:** An addition to INSERT, UPDATE or DELETE that returns the affected rows, for example the generated ID, without a second query. PostgreSQL, SQLite and MariaDB support RETURNING to varying degrees; SQL Server uses OUTPUT.
**Usage:** "Insert with RETURNING id, then you save the extra SELECT."
**Related:** auto-increment column, upsert, ON CONFLICT
**Plain:** After saving something, the database immediately tells you what it stored.
**Simple:** The cloakroom hands you the numbered ticket as it takes your coat.

### ON CONFLICT (ON DUPLICATE KEY UPDATE)
**Meaning:** The clause that turns an INSERT into an upsert: when a unique key already exists, the row is skipped or updated instead of raising an error. ON CONFLICT is used by PostgreSQL and SQLite, ON DUPLICATE KEY UPDATE by MySQL.
**Usage:** "Add ON CONFLICT DO NOTHING, the webhook sometimes arrives twice."
**Related:** upsert, unique constraint, MERGE statement, idempotency key
**Plain:** Instructions for what to do if the entry already exists.
**Simple:** If the name is already on the list, just correct the phone number.

### TRUNCATE (TRUNCATE TABLE)
**Meaning:** A command that empties a whole table at once by discarding its storage instead of deleting row by row. It is much faster than DELETE, takes a strong lock and has no WHERE clause; whether it can be rolled back depends on the database.
**Usage:** "TRUNCATE the staging table before each load instead of deleting ten million rows."
**Related:** DDL, staging area, cascading delete, table lock
**Plain:** It empties a table in one go.
**Simple:** Tipping out the drawer, compared with taking out each sock.

### top-N per group (greatest-n-per-group)
**Meaning:** The common task of fetching the newest or highest few rows for each group, such as the last three orders per customer. Usual solutions are ROW_NUMBER with PARTITION BY, a lateral join, or DISTINCT ON in PostgreSQL.
**Usage:** "Latest status per device is a top-N per group problem, use ROW_NUMBER and keep 1."
**Related:** ranking functions, window function, LATERAL join, GROUP BY
**Plain:** Finding the top few entries within each group, not overall.
**Simple:** The podium for every age class of a race, not just the three fastest overall.

### ranking functions (ROW_NUMBER, RANK, DENSE_RANK)
**Meaning:** Window functions that number rows in a given order. ROW_NUMBER always counts on; RANK gives ties the same number and then leaves a gap; DENSE_RANK gives ties the same number without a gap.
**Usage:** "Use DENSE_RANK, two people in second place shouldn't make the next one fourth."
**Related:** window function, top-N per group, ORDER BY, running total
**Plain:** Ways to number a list, which differ in how they treat equal results.
**Simple:** Two silver medals: is the next runner third or fourth?

### LAG and LEAD
**Meaning:** Window functions that read a value from an earlier or later row in the ordered result without a self join. Typical uses are change from the previous day and time between events.
**Usage:** "Get the time since the last login with LAG instead of joining the table to itself."
**Related:** window function, self join, gaps and islands, time series forecasting
**Plain:** Looking at the previous or next line while working on the current one.
**Simple:** Comparing this month's electricity bill with the one just before it.

### running total (cumulative sum)
**Meaning:** A sum that grows row by row, usually written as SUM() OVER (ORDER BY ...). With the default frame, rows with the same sort value are added together, so state the ROWS frame explicitly when that matters.
**Usage:** "Two bookings on the same day show the same running total, set ROWS UNBOUNDED PRECEDING."
**Related:** window function, aggregate function, LAG and LEAD, ORDER BY
**Plain:** A sum that is updated line by line.
**Simple:** The balance column on a bank statement.

### gaps and islands
**Meaning:** A class of SQL problems about finding consecutive sequences, the islands, and the missing stretches between them, for example login streaks. The usual trick subtracts a row number from the date so that each streak gets a constant value.
**Usage:** "The streak report is a gaps and islands query."
**Related:** window function, LAG and LEAD, ranking functions, calendar table
**Plain:** Finding unbroken series in a list and the holes between them.
**Simple:** Spotting on a calendar which days in a row you went running.

### calendar table (date spine, date dimension)
**Meaning:** A table or generated series with one row per day, joined to the data so that days without events still appear. It can also carry week numbers, holidays and fiscal periods.
**Usage:** "The chart skips Sundays because there are no orders, left join from a calendar table."
**Related:** dimension table, left outer join, gaps and islands, time series store
**Plain:** A list of all dates, so days with nothing still show up as zero.
**Simple:** A pill box with a slot for each day: an empty slot tells you something too.

### GROUPING SETS, ROLLUP and CUBE
**Meaning:** Extensions of GROUP BY that calculate several levels of totals in one query. ROLLUP adds subtotals along a hierarchy, CUBE covers all combinations, and GROUPING SETS lists exactly the ones you want.
**Usage:** "Use ROLLUP on region and city, then the subtotals come with the same query."
**Related:** GROUP BY, OLAP cube, aggregate function, UNION and UNION ALL
**Plain:** One query that gives totals and subtotals together.
**Simple:** A till receipt with a sum per department and a grand total at the bottom.

### NOT IN with NULL (SQL NULL trap)
**Meaning:** Mistakes caused by NULL meaning unknown: NOT IN returns no rows if the list contains a NULL, comparisons with = NULL are never true, and COUNT(column) skips NULLs. Use NOT EXISTS and IS NULL.
**Usage:** "The query returns nothing because the subquery has one NULL, rewrite NOT IN as NOT EXISTS."
**Related:** NULL, anti-join, EXISTS subquery, not-null constraint
**Plain:** An empty value means unknown and can make a query give surprising results.
**Simple:** If one name on the banned list is smudged, the bouncer cannot be sure about anybody.

### integer key exhaustion (int overflow of primary keys)
**Meaning:** Running out of values in a 32-bit auto-increment key, which ends at about 2.1 billion. Inserts then fail suddenly. Rolled-back inserts use up numbers too, and changing a big table to BIGINT takes planning.
**Usage:** "The events table is at 1.7 billion, migrate to BIGINT before we hit integer exhaustion."
**Related:** auto-increment column, primary key, online schema change, integer overflow
**Plain:** The table runs out of numbers for new entries, and nothing more can be added.
**Simple:** A raffle whose tickets only go up to 999, with a queue still at the counter.

### table inheritance mapping (single table, class table inheritance)
**Meaning:** Ways to store related subtypes in tables. Single table inheritance keeps all of them in one table with a type column and many empty fields; class table inheritance uses a base table plus one table per subtype and needs joins.
**Usage:** "Only two fields differ, so single table inheritance is fine here."
**Related:** ORM, polymorphic association, EAV, NULL
**Plain:** Deciding whether cars and motorbikes share one table or get their own.
**Simple:** One form with many boxes left blank, or a short main form with different extra sheets.

### database per service
**Meaning:** A microservice rule under which each service owns its data and others reach it only through its API. Services can change independently, but joins across them disappear and consistency needs events or sagas.
**Usage:** "The report can't read the billing tables directly, we have database per service."
**Related:** microservices, saga, outbox pattern, data mesh
**Plain:** Every part of the system has its own data store, and the others have to ask.
**Simple:** You do not open your neighbour's fridge, you ring the bell and ask for milk.

### polyglot persistence
**Meaning:** Using different database types in one system, each for what it does best, such as a relational store for orders, a cache for sessions and a search engine for text. Every extra system adds operations, backups and synchronisation.
**Usage:** "Before going polyglot, check if Postgres can do the search as well."
**Related:** NoSQL, multi-model database, caching, change data capture
**Plain:** Using several kinds of databases, each for a different job.
**Simple:** Bread knife, peeler and cleaver: all useful, but the drawer fills up.
