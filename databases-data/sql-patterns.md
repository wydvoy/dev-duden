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

### DROP TABLE
**Meaning:** The SQL statement that removes a table's definition together with all its rows and indexes. It is not a way to empty a table, and undoing it after commit generally requires a backup or a recycle bin feature.
**Usage:** "Who ran DROP TABLE on staging? Restore it from last night's backup."
**Related:** TRUNCATE, DELETE, CASCADE, point-in-time recovery
**Plain:** A command that throws away a whole table, both its contents and its structure.
**Simple:** Not just emptying a filing cabinet but hauling the cabinet itself to the dump.

### CREATE TABLE
**Meaning:** The SQL statement that defines a new table: its name, columns, data types, defaults and constraints such as primary and foreign keys. The table starts out empty.
**Usage:** "Put the NOT NULL constraints into CREATE TABLE now, adding them later is more work."
**Related:** DDL, constraint, data type, ALTER TABLE
**Plain:** The command that sets up a new empty table and says which kinds of information it will hold.
**Simple:** Drawing the column headings and rules on a blank sheet before writing any entries.

### CREATE TABLE AS (CTAS, SELECT INTO)
**Meaning:** A statement that creates a new table and fills it with the result of a query in one step. Column names and types come from the query, and indexes and most constraints are not copied.
**Usage:** "Make a quick copy with CREATE TABLE AS before you touch the data."
**Related:** INSERT INTO ... SELECT, temporary table, materialized view, CREATE TABLE
**Plain:** Building a new table out of the answer to a question you ask the database.
**Simple:** You highlight the names you need and copy them onto a fresh sheet, without the original's folders and tabs.

### INSERT INTO ... SELECT
**Meaning:** A statement that adds the rows returned by a query to an existing table, without sending them through the application. Columns are matched by position, so listing the target columns avoids surprises.
**Usage:** "Archive the old orders with INSERT INTO ... SELECT and delete them in the same transaction."
**Related:** CREATE TABLE AS, bulk insert, upsert, transaction
**Plain:** Copying selected records from one place in the database straight into another.
**Simple:** Moving last year's receipts from the active folder into the archive folder, without retyping any.

### UPDATE with join (UPDATE FROM)
**Meaning:** An update that takes new values or conditions from another table, written as UPDATE ... FROM or UPDATE ... JOIN depending on the database. If several source rows match one target row, the result may be unpredictable.
**Usage:** "Backfill the region with an UPDATE FROM the customers table."
**Related:** MERGE, correlated subquery, join, backfill
**Plain:** Changing entries in one table by looking up the right values in another.
**Simple:** Updating phone numbers in your contact list from a newer club roster, matching people by name.

### DELETE without WHERE (missing WHERE clause)
**Meaning:** A DELETE or UPDATE with no WHERE condition affects every row in the table. Running a SELECT first, working inside a transaction and enabling a client safe mode help catch it before commit.
**Usage:** "I forgot the WHERE clause, but I was in a transaction, so I just rolled back."
**Related:** transaction, rollback, safe updates mode, point-in-time recovery
**Plain:** A command meant for a few records that hits all of them because the "which ones" part was left out.
**Simple:** Asking someone to "shred the letters" without saying which, and they shred the whole cabinet.

### ALTER TABLE
**Meaning:** The SQL statement that changes an existing table, such as adding a column or constraint or changing a type. Some changes are instant, while others lock the table or rewrite every row, depending on the database and version.
**Usage:** "That ALTER TABLE rewrites the whole table, don't run it at noon."
**Related:** schema migration, DDL, online schema change, lock
**Plain:** A command that changes the layout of a table that already holds data. It can block others for a while.
**Simple:** Adding a room to a house people live in: sometimes it's quick, sometimes everyone must wait outside.

### ON clause vs WHERE clause in joins
**Meaning:** ON decides which rows match during the join, while WHERE filters the joined result. In an outer join, a WHERE condition on the optional table removes the NULL-filled rows and effectively turns it into an inner join.
**Usage:** "Move the status filter into ON, otherwise your LEFT JOIN drops customers without orders."
**Related:** LEFT JOIN, inner join, outer join, NULL
**Plain:** One condition says what belongs together, the other throws lines out afterward. Mixing them up can lose entries.
**Simple:** Listing all pupils with their library loans differs from first making that list and then keeping only lines with a loan.

### JOIN ... USING
**Meaning:** A shorthand that joins two tables on columns with the same name in both, written once in parentheses. The joined column appears only once in SELECT * output.
**Usage:** "Both tables call it customer_id, so just write USING (customer_id)."
**Related:** ON clause, NATURAL JOIN, equi-join, foreign key
**Plain:** A shorter way to combine two tables when the linking field has the same name in both.
**Simple:** Two lists both have a "membership number" column, so you just say to match on that.

### accidental cross join (row explosion, join fan-out)
**Meaning:** A missing or too loose join condition that pairs each row with many others and multiplies the result. Besides being slow, it silently inflates sums and counts.
**Usage:** "Revenue is triple what it should be, the join to payments fans out."
**Related:** cross join, cardinality, DISTINCT, join condition
**Plain:** Two lists get combined wrongly, so lines repeat many times and totals come out too high.
**Simple:** You meant to seat each guest next to their partner but listed every guest next to every other guest.

### equi-join vs non-equi join (range join)
**Meaning:** An equi-join matches rows where values are equal. A non-equi join uses comparisons such as less than or BETWEEN, for example matching a sale to the price valid at that time. Hash joins need an equality, so range joins can be slow.
**Usage:** "It's a range join on valid_from and valid_to, no hash join will help without an equality column."
**Related:** hash join, nested loop join, BETWEEN, temporal table
**Plain:** Records can be linked because they share the exact same value, or because one falls within a range of the other.
**Simple:** Matching a coat to its ticket number is equality. Finding which age group a runner's age falls into is a range.

### IN operator
**Meaning:** A condition that is true when a value equals any item in a list or subquery result. With NOT IN, a single NULL in that list means no row can pass the test.
**Usage:** "NOT IN returned nothing because the subquery has a NULL, use NOT EXISTS."
**Related:** EXISTS, subquery, NULL, ANY and ALL operators
**Plain:** A short way to ask whether a value is one of several given ones.
**Simple:** The doorman checks whether your name is anywhere on the guest list.

### BETWEEN
**Meaning:** A range condition that includes both ends. With timestamps, BETWEEN two dates stops at midnight at the start of the end date and misses the rest of that day.
**Usage:** "BETWEEN the 1st and the 31st loses almost all of the 31st."
**Related:** half-open date range, timestamp, comparison operator, index range scan
**Plain:** A way to ask for everything from one value up to another, counting both limits.
**Simple:** "Tickets 10 to 20" includes 10 and 20 themselves.

### IS NULL and IS NOT NULL
**Meaning:** The conditions for testing whether a value is missing. Writing column = NULL never returns true, because a comparison with NULL yields unknown.
**Usage:** "Use IS NULL here, equals NULL matches nothing."
**Related:** NULL, three-valued logic, COALESCE, IS DISTINCT FROM
**Plain:** The correct way to ask the database whether a field is empty.
**Simple:** You can't ask if two blank answers are the same, but you can check whether a box was left blank.

### IS DISTINCT FROM (null-safe comparison)
**Meaning:** A comparison that treats NULL like an ordinary value: two NULLs are not distinct, and NULL is distinct from any value. It is useful for detecting changes. MySQL uses the <=> operator for null-safe equality.
**Usage:** "Use IS DISTINCT FROM in the sync, or changes to and from NULL go unnoticed."
**Related:** NULL, IS NULL, three-valued logic, change detection
**Plain:** Compares two values and also gives a clear yes or no when one or both are empty.
**Simple:** Two empty seats count as looking the same, and an empty seat differs from a taken one.

### COUNT(*) vs COUNT(column)
**Meaning:** COUNT(*) counts rows, while COUNT(column) counts only rows where that column is not NULL. After a LEFT JOIN, counting a column from the optional table gives zero for rows without matches.
**Usage:** "Use COUNT(o.id), COUNT(*) gives customers with no orders a one."
**Related:** NULL, aggregate function, LEFT JOIN, COUNT(DISTINCT)
**Plain:** One way counts every line, the other counts only lines where a certain field is filled in.
**Simple:** Counting all returned survey sheets versus counting only those that answered question three.

### COUNT(DISTINCT)
**Meaning:** An aggregate that counts how many different non-NULL values a column or expression has. The database must sort or hash the values, which gets expensive for large tables with many unique values.
**Usage:** "COUNT(DISTINCT user_id) over a year of events is what makes this dashboard slow."
**Related:** DISTINCT, approximate count, hash aggregate, cardinality
**Plain:** Counts how many different things there are, ignoring repeats.
**Simple:** Counting how many different people visited, not how many times the door opened.

### approximate count (APPROX_COUNT_DISTINCT)
**Meaning:** An estimate of the number of distinct values, computed with a small probabilistic structure such as HyperLogLog. It uses far less memory than an exact count, at the cost of a small error.
**Usage:** "For the traffic chart APPROX_COUNT_DISTINCT is fine, nobody cares about one percent."
**Related:** HyperLogLog, COUNT(DISTINCT), cardinality estimation, sketch
**Plain:** A quick, close guess of how many different values there are, instead of the exact number.
**Simple:** Saying a stadium holds about forty thousand fans without counting each one.

### exact row count is slow (SELECT COUNT star)
**Meaning:** In many databases, such as PostgreSQL and InnoDB, SELECT COUNT(*) on a large table has to scan rows or an index, because each transaction may see a different set. Statistics can give a fast estimate.
**Usage:** "Don't count the whole table for pagination, show an estimate from the statistics."
**Related:** MVCC, table statistics, index-only scan, keyset pagination
**Plain:** The database often keeps no running total, so it has to go through the entries to count them.
**Simple:** Nobody tallies the books in a busy bookshop live, so an exact figure means walking every shelf.

### CAST and CONVERT (type cast)
**Meaning:** Functions that change a value from one SQL type to another, such as text to date. CAST is standard SQL, while CONVERT has product-specific forms. Casting an indexed column in a filter can stop the index from being used.
**Usage:** "Cast the parameter, not the column, so the index still works."
**Related:** data type, implicit conversion, expression index, sargable
**Plain:** Telling the database to treat a value as a different kind, for example text as a number.
**Simple:** Typing the digits written on a note into a calculator so you can do sums with them.

### implicit conversion (type coercion)
**Meaning:** A type change the database makes on its own when two compared or combined values differ in type. If it converts the column side, an index can go unused, and some conversions give surprising matches or errors.
**Usage:** "The column is varchar but we pass a number, that implicit conversion causes the full scan."
**Related:** CAST and CONVERT, data type, execution plan, sargable
**Plain:** The database quietly turns one kind of value into another to compare them, which can slow things down.
**Simple:** You look for house 12, but every door sign spells its number in words, so each sign must be translated before you can compare.

### alias (AS, table alias)
**Meaning:** A temporary name given to a table, column or expression within a query. Table aliases shorten references and are needed in self-joins, and column aliases name the output.
**Usage:** "Give both copies of employees an alias, e and m, so the self-join reads clearly."
**Related:** self-join, SELECT, derived table, logical query order
**Plain:** A nickname used only inside one query.
**Simple:** In a story about two people called Sam you say "tall Sam" and "short Sam" for the length of the tale.

### logical query order (order of execution)
**Meaning:** The order in which SQL clauses are defined to take effect: FROM and joins, WHERE, GROUP BY, HAVING, window functions, SELECT, DISTINCT, ORDER BY, then LIMIT. It explains why WHERE usually cannot use a SELECT alias.
**Usage:** "You can't filter on that alias in WHERE, SELECT hasn't happened yet in the logical order."
**Related:** SELECT, HAVING, window function, query optimizer
**Plain:** The parts of a query are handled in a different order from how you write them.
**Simple:** A form lists the result box at the top, but you still fill in the numbers before you can total them.

### string concatenation (CONCAT, string operator)
**Meaning:** Joining text values in a query with CONCAT or an operator such as || or +. Dialects differ: a NULL part can make the whole result NULL or be ignored, and in MySQL || means OR by default.
**Usage:** "Full name comes out NULL for people without a middle name, check how concatenation treats NULL."
**Related:** COALESCE, NULL, STRING_AGG, SQL dialect
**Plain:** Gluing pieces of text together, like first and last name. Databases differ on what happens if a piece is missing.
**Simple:** Threading letter beads onto one string to spell a name.

### STRING_AGG (GROUP_CONCAT, LISTAGG)
**Meaning:** An aggregate that combines the text values of a group into one string with a separator, optionally in a chosen order. The name depends on the database, and MySQL's GROUP_CONCAT truncates beyond a configurable length.
**Usage:** "STRING_AGG gives one row per order with all product names separated by commas."
**Related:** ARRAY_AGG, GROUP BY, aggregate function, string concatenation
**Plain:** Squeezes values from many lines into a single comma-separated line.
**Simple:** Turning a column of guest names into one sentence: "Ana, Ben, Carla".

### ARRAY_AGG and JSON_AGG
**Meaning:** Aggregates that collect the values or rows of a group into an array or a JSON array. They let one query return parent rows with their children nested, without repeating the parent per child.
**Usage:** "Use JSON_AGG to return each post with its comments in one row."
**Related:** STRING_AGG, unnest, JSON, GROUP BY
**Plain:** Bundles related entries into a list inside a single result line.
**Simple:** Instead of writing a family's address beside every child, you write it once with all the children listed after it.

### unnest (array to rows, explode)
**Meaning:** An operation that turns each element of an array into its own row, so elements can be filtered, joined or counted. PostgreSQL and BigQuery call it UNNEST, and some engines use explode or FLATTEN.
**Usage:** "Unnest the tags and group by tag to see which ones are popular."
**Related:** ARRAY_AGG, lateral join, array type, unpivot
**Plain:** Unpacks a list stored in one field into separate lines.
**Simple:** Emptying a bag of marbles so each one lies on its own and can be sorted.

### generate_series
**Meaning:** A function in PostgreSQL and some other databases that returns a sequence of numbers or timestamps as rows. It is handy for test data and for filling gaps in reports, such as days without sales.
**Usage:** "Left join the sales onto generate_series so empty days show up as zero."
**Related:** calendar table, recursive CTE, LEFT JOIN, COALESCE
**Plain:** Makes a list of numbers or dates on the spot, to use like a table.
**Simple:** Printing every date of the month first, then writing in the appointments, so free days are visible.

### VALUES clause (row constructor)
**Meaning:** Syntax that lists literal rows directly in a statement. It is used in INSERT and can also act as a small inline table that a query joins against.
**Usage:** "Join against a VALUES list instead of creating a lookup table for four codes."
**Related:** INSERT, derived table, temporary table, CTE
**Plain:** Writing a few rows of data right inside the command.
**Simple:** Jotting a tiny table on the back of your question so the answer can use it.

### DATE_TRUNC (date bucketing)
**Meaning:** A function that rounds a timestamp down to the start of a unit such as hour, day or month, so rows can be grouped by period. With time zone aware values the zone decides where a day begins.
**Usage:** "Group by DATE_TRUNC month to get the revenue chart."
**Related:** EXTRACT, GROUP BY, time zone, time series
**Plain:** Cuts a time down to its day or month, so entries from the same period can be added together.
**Simple:** Every receipt from any moment in March goes into the March envelope.

### EXTRACT (DATE_PART)
**Meaning:** A function that pulls one field, such as year, month, hour or day of week, out of a date or timestamp. Unlike truncation, extracting the month alone merges the same month of different years.
**Usage:** "EXTRACT the hour to see when during the day people order."
**Related:** DATE_TRUNC, timestamp, GROUP BY, expression index
**Plain:** Takes just one piece from a date, like only the year or only the hour.
**Simple:** Sorting birthday cards by month of birth, no matter which year each person was born.

### INTERVAL (date arithmetic)
**Meaning:** A value representing a span of time, such as 7 days or 1 month, which can be added to or subtracted from dates and timestamps. Month arithmetic varies at month ends, and syntax differs between databases.
**Usage:** "Filter with created_at >= now() - INTERVAL '30 days'."
**Related:** timestamp, date functions, half-open date range, time zone
**Plain:** A length of time you can add to or take away from a date.
**Simple:** "Two weeks from Friday" is a starting day plus a stretch of time.

### half-open date range (greater-equal start, less than end)
**Meaning:** A period filter written as time >= start AND time < next start. Adjacent periods then neither overlap nor leave gaps, whatever the timestamp precision, and an index on the column can still be used.
**Usage:** "Use a half-open range, >= the 1st of March and < the 1st of April."
**Related:** BETWEEN, timestamp, index range scan, DATE_TRUNC
**Plain:** Include the starting moment but stop just before the next period begins, so nothing is counted twice.
**Simple:** A hotel stay from Monday to Friday covers Monday night but not Friday night, which belongs to the next guest.

### SUBSTRING and SPLIT_PART (string functions)
**Meaning:** Functions that cut pieces out of text: SUBSTRING takes characters by position or pattern, and SPLIT_PART in some databases returns the nth piece split by a delimiter. Needing them often in filters suggests the value belongs in separate columns.
**Usage:** "SPLIT_PART on the at sign gives you the email domain."
**Related:** string functions, SQL regular expression, expression index, data cleaning
**Plain:** Tools for taking a part out of a piece of text.
**Simple:** Reading only the area code from a phone number.

### TRIM, UPPER and LOWER
**Meaning:** Functions that strip surrounding characters such as spaces and change letter case, used to clean data and compare text consistently. Applying them to a column in WHERE bypasses an ordinary index unless an expression index matches.
**Usage:** "Compare LOWER(email) and add an index on LOWER(email) too."
**Related:** collation, expression index, data cleaning, normalization of input
**Plain:** They tidy text by removing stray spaces and making capitals and small letters match.
**Simple:** "  Anna " and "anna" become the same name once the spaces and capital are dealt with.

### SQL regular expression (REGEXP_LIKE, SIMILAR TO)
**Meaning:** Pattern matching in queries that goes beyond LIKE, through functions and operators that differ per database. Such filters typically check every candidate row, since ordinary indexes don't help with arbitrary patterns.
**Usage:** "The regex filter scans all ten million rows, narrow it down with a date condition first."
**Related:** LIKE, full-text search, trigram index, expression index
**Plain:** A way to search text by shape, such as "three digits, a dash, then letters". It can be slow on big tables.
**Simple:** Looking through every license plate in a lot for ones that end in two sevens.

### ROUND and integer division
**Meaning:** ROUND sets how many decimals a value keeps. In databases such as PostgreSQL and SQL Server, dividing one integer by another drops the fraction first, so 1/2 gives 0 before any rounding.
**Usage:** "Multiply by 1.0 before dividing, integer division makes every rate zero."
**Related:** data type, CAST and CONVERT, numeric type, floating point
**Plain:** Dividing whole numbers may throw away the part after the decimal point unless you say you want it.
**Simple:** Seven cookies shared by two children gives three each if nobody may break the last one.

### FILTER clause (conditional aggregation)
**Meaning:** A clause after an aggregate, such as COUNT(*) FILTER (WHERE status = 'paid'), that feeds only matching rows into it. PostgreSQL, SQLite and DuckDB are among those that support it, and CASE does the job where it is missing.
**Usage:** "Use FILTER to get paid and refunded totals in one query."
**Related:** SUM with CASE, aggregate function, GROUP BY, HAVING
**Plain:** Lets one total count only certain lines while another counts different ones, in the same query.
**Simple:** Two tally counters at a door, one clicking only for adults and one only for children.

### SUM with CASE (conditional count)
**Meaning:** A pattern that puts a CASE expression inside SUM or COUNT to total only rows meeting a condition. Several such columns give category counts side by side in one pass.
**Usage:** "SUM CASE WHEN status is failed THEN 1 gives the error count next to the total."
**Related:** CASE expression, FILTER clause, pivot, GROUP BY
**Plain:** Counts different kinds of entries at once by adding one whenever a line fits.
**Simple:** Going through a fruit crate once and keeping separate tallies for apples and pears.

### window frame (ROWS BETWEEN, RANGE BETWEEN)
**Meaning:** The subset of a window partition, relative to the current row, that a window function calculates over. ROWS counts physical rows, while RANGE works by ORDER BY values and includes ties.
**Usage:** "Set the frame to ROWS BETWEEN 6 PRECEDING AND CURRENT ROW for a seven row average."
**Related:** window function, PARTITION BY, moving average, LAST_VALUE
**Plain:** It says which neighboring lines are included in a calculation for each line.
**Simple:** A sliding magnifier that shows today and the six days before it as you move down a calendar.

### FIRST_VALUE and LAST_VALUE
**Meaning:** Window functions that return a value from the first or last row of the frame. With ORDER BY, the default frame ends at the current row's peers, so LAST_VALUE often needs an explicit frame to the end.
**Usage:** "LAST_VALUE just returns the current row because of the default frame."
**Related:** window frame, LAG and LEAD, window function, ROW_NUMBER
**Plain:** They fetch the value at the start or end of a group of ordered lines.
**Simple:** Asking for the last runner to finish while the race is still going only names whoever just crossed.

### NTILE (percentile buckets)
**Meaning:** A window function that splits ordered rows into a given number of groups as equal in size as possible and labels each row with its group number. Tied values can land in different groups.
**Usage:** "NTILE(4) by spend gives us the customer quartiles."
**Related:** window function, PERCENTILE_CONT, RANK, histogram
**Plain:** Lines everything up in order and cuts the line into equal portions.
**Simple:** Pupils standing by height are divided into four teams of nearly the same size.

### PERCENTILE_CONT (median in SQL)
**Meaning:** A function that returns the value at a given fraction of an ordered set, interpolating between neighbors; 0.5 gives the median. PERCENTILE_DISC instead returns an actual value from the data.
**Usage:** "Report the median with PERCENTILE_CONT(0.5), the average is skewed by a few huge orders."
**Related:** median, aggregate function, NTILE, percentile
**Plain:** Finds the middle value, or the value below which a chosen share of entries fall.
**Simple:** Line people up by salary and look at the one standing exactly in the middle.

### moving average in SQL (rolling average)
**Meaning:** An average over the current row and a number of preceding ones, computed with AVG and a window frame. Missing dates must be filled first if the window is meant to cover days rather than rows.
**Usage:** "Add a seven day rolling average so the weekend dips stop dominating the chart."
**Related:** window frame, window function, generate_series, time series
**Plain:** For each day, the average of the last few days, which smooths out jumps.
**Simple:** Judging your running form by your last five runs instead of today's alone.

### percentage of total
**Meaning:** Each row's value divided by the sum over all rows or over its group, usually with SUM(...) OVER () so no self-join is needed. Integer division and a zero total need handling.
**Usage:** "Divide by SUM(amount) OVER () to show each region's share."
**Related:** window function, PARTITION BY, NULLIF, integer division
**Plain:** Shows how big a slice each entry is of the whole.
**Simple:** Your part of a shared bill compared with the full amount on it.

### QUALIFY clause
**Meaning:** A clause that filters on the result of window functions, much as HAVING filters aggregates. Teradata, Snowflake, BigQuery, Databricks and DuckDB are among those that support it. Databases without it, such as PostgreSQL and MySQL, need a subquery or CTE.
**Usage:** "QUALIFY ROW_NUMBER() equals 1 keeps the latest row per user."
**Related:** window function, ROW_NUMBER, HAVING, derived table
**Plain:** A shortcut for keeping only lines based on their rank or position within a group.
**Simple:** After ranking every class's runners, you keep only those who placed first, in one step.

### DISTINCT ON
**Meaning:** A PostgreSQL extension that keeps the first row for each distinct value of the listed expressions. ORDER BY must start with those expressions, and its remaining columns decide which row is first.
**Usage:** "DISTINCT ON (user_id) ordered by created_at DESC gets each user's latest login."
**Related:** DISTINCT, ROW_NUMBER, window function, ORDER BY
**Plain:** Keeps one line per group, the one that comes first in the sorting you choose.
**Simple:** From a pile of photos sorted by person and newest first, you take the top one of each person.

### VIEW vs CTE vs temporary table
**Meaning:** A view is a saved query stored in the database, a CTE is a named query lasting for one statement, and a temporary table holds actual rows for a session and can be indexed.
**Usage:** "Put it in a temp table and index it, we reuse that result five times."
**Related:** view, common table expression, temporary table, materialized view
**Plain:** Three ways to give a query's result a name: saved for everyone, used once, or stored briefly.
**Simple:** A recipe in the shared cookbook, a note for tonight's dinner only, or a tub of sauce made ahead.

### CTE materialization (optimization fence)
**Meaning:** Whether the database computes a WITH query once into a temporary result or merges it into the outer query. Materializing blocks filters from being pushed inside. PostgreSQL lets you choose with MATERIALIZED or NOT MATERIALIZED.
**Usage:** "The CTE is materialized, so the customer filter never reaches the big table."
**Related:** common table expression, predicate pushdown, query optimizer, temporary table
**Plain:** The database either works out the helper query completely first, or blends it into the main one to save work.
**Simple:** Printing the whole phone list and then finding one name, compared with looking up just that name.

### chained CTEs
**Meaning:** Several common table expressions in one WITH clause, where later ones build on earlier ones. They turn nested subqueries into steps that read top to bottom and can be checked one at a time.
**Usage:** "Split that monster query into chained CTEs: filter, then aggregate, then rank."
**Related:** common table expression, subquery, CTE materialization, dbt model
**Plain:** A long query written as a series of small named steps.
**Simple:** Making dough first, then shaping it, then topping it, with each step using the one before.

### scalar subquery
**Meaning:** A subquery that returns one column and at most one row, so it can stand where a single value is expected. No row gives NULL, and more than one row raises an error in most databases.
**Usage:** "The scalar subquery blew up once a customer got a second default address."
**Related:** subquery, correlated subquery, join, aggregate function
**Plain:** A small query inside another that must answer with just one value.
**Simple:** Filling one blank in a sentence by looking something up: there's room for only one answer.

### derived table (inline view, subquery in FROM)
**Meaning:** A subquery written in the FROM clause and used like a table for the rest of the query. It exists only for that statement and often needs an alias.
**Usage:** "Aggregate in a derived table first, then join, so the totals don't multiply."
**Related:** subquery, common table expression, view, alias
**Plain:** The answer to one query used as a table inside a bigger one.
**Simple:** You first make a short list of totals on scrap paper, then use that list to finish the report.

### ANY and ALL operators
**Meaning:** Operators that compare a value with the results of a subquery or list: ANY needs one comparison to be true, ALL needs every one. ALL over an empty set is true, which can surprise.
**Usage:** "price > ALL of the competitor prices means we're the most expensive."
**Related:** IN operator, EXISTS, subquery, aggregate function
**Plain:** They ask whether a value beats at least one, or every one, of a group of values.
**Simple:** Taller than ANY classmate only needs one shorter person in the room. Taller than ALL means everyone else is shorter.

### NULLS FIRST and NULLS LAST
**Meaning:** Modifiers of ORDER BY that state where missing values sort. Databases have different defaults, and some, such as MySQL, don't support the keywords and need an extra sort expression.
**Usage:** "Order by last_login DESC NULLS LAST, or the people who never logged in come out on top."
**Related:** ORDER BY, NULL, collation, sort order
**Plain:** Says whether empty entries go to the top or bottom of a sorted list.
**Simple:** Deciding whether unpriced items are listed at the start or the end of a price list.

### GROUP BY column missing error (ONLY_FULL_GROUP_BY)
**Meaning:** The error raised when a selected column is neither in GROUP BY nor inside an aggregate, so its value per group is undefined. MySQL enforces this through the ONLY_FULL_GROUP_BY mode and allows columns that depend on grouped keys.
**Usage:** "Either group by the name too or wrap it in MAX, ONLY_FULL_GROUP_BY is on."
**Related:** GROUP BY, aggregate function, functional dependency, SQL mode
**Plain:** You asked for one line per group but also for a detail that differs inside the group.
**Simple:** "Give me one line per class with the pupil's name" has no answer, since a class has many pupils.

### duplicate detection (GROUP BY HAVING COUNT)
**Meaning:** Finding repeated values by grouping on the columns that should be unique and keeping groups with HAVING COUNT(*) > 1. It is the usual check before adding a unique constraint.
**Usage:** "Run the duplicate check on email before you create that unique index."
**Related:** GROUP BY, HAVING, unique constraint, deleting duplicate rows
**Plain:** A query that shows which values appear more than once.
**Simple:** Sorting raffle stubs by number and pulling out any number you hold twice.

### deleting duplicate rows
**Meaning:** Removing extra copies while keeping one per business key, typically by numbering rows with ROW_NUMBER partitioned by the key and deleting those above 1. Check references first and add a unique constraint afterward.
**Usage:** "Keep the newest row per email, delete the rest, then add the constraint so it can't happen again."
**Related:** ROW_NUMBER, unique constraint, duplicate detection, transaction
**Plain:** Clearing out repeated entries so each thing is listed once, then stopping new repeats.
**Simple:** Your contacts list has Mom three times: you keep the latest entry and delete the other two.

### random row selection (ORDER BY RANDOM, TABLESAMPLE)
**Meaning:** Ways to pick sample rows. Sorting by a random value is simple and unbiased but processes the whole table. TABLESAMPLE reads only part of it, faster but often clustered by page.
**Usage:** "ORDER BY RANDOM is fine for a thousand rows, not for fifty million."
**Related:** TABLESAMPLE, full table scan, sampling, LIMIT
**Plain:** Picking entries by chance. The fair way is slow on big tables and the quick way is rougher.
**Simple:** Shuffling the whole deck to draw a card, versus grabbing a handful from somewhere in the middle.

### DUAL table
**Meaning:** A built-in one-row dummy table in Oracle, used to select expressions that need no real data. MySQL accepts FROM DUAL for compatibility, and newer Oracle versions also allow SELECT without FROM.
**Usage:** "In Oracle you'd write SELECT SYSDATE FROM DUAL."
**Related:** SELECT, Oracle Database, sequence, SQL dialect
**Plain:** A stand-in table for when you just want the database to calculate something.
**Simple:** A blank placeholder page you point at only because the form insists on a page number.

### identifier quoting (double quotes, backquotes, brackets)
**Meaning:** Wrapping table or column names so that spaces, reserved words or exact capitalization are accepted. Standard SQL uses double quotes, MySQL uses backquotes and SQL Server also accepts square brackets. Quoting can make names case sensitive.
**Usage:** "The table was created with capitals in quotes, so now every query has to quote it."
**Related:** reserved word, SQL dialect, naming convention, case sensitivity
**Plain:** Special marks around a name tell the database to take it exactly as a name.
**Simple:** Writing a band called "The The" in quotation marks so readers know it's not a typo.

### reserved word as column name
**Meaning:** Naming a column or table with a word SQL uses itself, such as user or order, which causes syntax errors unless the name is quoted every time. Choosing a different name is usually simpler.
**Usage:** "Call the table orders, not order, or you'll be quoting it forever."
**Related:** identifier quoting, naming convention, syntax error, SQL dialect
**Plain:** Using one of the language's own command words as a name confuses the database.
**Simple:** Naming your dog "Sit" means every call sounds like a command.

### SQL comment
**Meaning:** Text in a query that isn't executed, written after two hyphens or between /* and */. Besides notes for readers, tools add comments to tag where a query came from, which then shows in database logs.
**Usage:** "Add a SQL comment with the job name so we can spot it in the slow query log."
**Related:** slow query log, optimizer hint, query tagging, observability
**Plain:** A note inside a query for people or tools, which the database doesn't carry out.
**Simple:** A sticky note on a work order that says who sent it, without changing the work.

### SQL formatting (SQL style, SQLFluff)
**Meaning:** Agreed rules for layout, capitalization and naming in queries so they are easy to read and review. Formatters and linters such as SQLFluff apply and check them automatically.
**Usage:** "Run SQLFluff in CI so we stop arguing about leading commas."
**Related:** linter, code review, naming convention, continuous integration
**Plain:** Writing database commands in one tidy, consistent way.
**Simple:** Everyone on a team laying out meeting notes with the same headings, so anyone can skim them.

### stored procedure call (CALL, EXEC)
**Meaning:** Invoking a procedure saved in the database, with CALL in many systems and EXEC in SQL Server. Parameters go in, and depending on the database, result sets or output parameters come back.
**Usage:** "The nightly job just does EXEC on the billing procedure."
**Related:** stored procedure, output parameter, stored function, transaction
**Plain:** A command that runs a set of steps the database has saved under a name.
**Simple:** Pressing the "quick wash" button starts a whole sequence you don't have to spell out.

### dynamic SQL (EXECUTE IMMEDIATE)
**Meaning:** Building a statement as a string at run time and then executing it, for cases such as variable table names. Values should be bound as parameters, and identifiers checked or quoted, to avoid injection.
**Usage:** "The table name changes per month, so it's dynamic SQL with quote_ident and bound values."
**Related:** parameterized query, SQL injection, prepared statement, stored procedure
**Plain:** The program writes the database command while it runs, then executes it. It must be done carefully.
**Simple:** A form letter assembled on the spot from pieces, where you check no stranger can slip in their own sentence.

### SQL injection
**Meaning:** A vulnerability where untrusted input is glued into query text and changes what the query does, exposing or altering data. Parameterized queries prevent it, and least-privilege database accounts limit the damage.
**Usage:** "Never concatenate the search term into the query, that's SQL injection waiting to happen."
**Related:** parameterized query, prepared statement, least privilege, input validation
**Plain:** An attacker types text that the database mistakes for a command. Keeping input separate from commands stops this.
**Simple:** A note to a clerk reads "fetch the file for" plus a blank, and someone writes extra orders into the blank.

### optional filter query (kitchen sink query)
**Meaning:** A single search query that handles many optional criteria, often with conditions like (@name IS NULL OR name = @name). One cached plan may fit the various combinations badly, so building only the needed filters is often faster.
**Usage:** "The search screen runs a kitchen sink query, and the plan is awful for half the filters."
**Related:** dynamic SQL, parameter sniffing, execution plan, parameterized query
**Plain:** One do-everything search command with many optional parts, which the database may handle slowly.
**Simple:** One packing list for every kind of trip means checking snow boots even for the beach.

### bulk update in batches
**Meaning:** Changing a very large number of rows in chunks with a commit after each, instead of one huge transaction. It limits lock time, log growth and replica lag, and the job must be safe to resume.
**Usage:** "Update ten thousand rows at a time and sleep in between so the replicas keep up."
**Related:** backfill, transaction, replication lag, lock escalation
**Plain:** Making a big change a little at a time so others can keep working.
**Simple:** Restocking a shop one shelf at a time instead of closing the whole aisle all day.

### JSON path query (JSON_VALUE, arrow operators)
**Meaning:** Reading or filtering fields inside a JSON column with functions such as JSON_VALUE or operators such as -> and ->>. Filtering on them efficiently usually needs an expression, generated column or JSON index.
**Usage:** "Pull the country with ->> and put an index on that expression."
**Related:** JSON column, JSONB, GIN index, generated column
**Plain:** A way to reach one specific item inside a bundle of nested data stored in a field.
**Simple:** Saying "in the blue folder, the second page, the date line" to find one detail.

### full-text search in SQL (tsvector, MATCH AGAINST)
**Meaning:** Word-based search built into the database, using a text index that handles word forms and ranks results. PostgreSQL uses tsvector and tsquery, and MySQL uses FULLTEXT indexes with MATCH ... AGAINST.
**Usage:** "We don't need a separate search engine yet, Postgres full-text search covers this."
**Related:** inverted index, GIN index, search engine, LIKE
**Plain:** Searching through written text by words, much like a search box, directly in the database.
**Simple:** The index at the back of a cookbook lists every page that mentions "garlic".

### last_insert_id (SCOPE_IDENTITY)
**Meaning:** A way to get the key the database just generated for your insert, such as LAST_INSERT_ID() in MySQL, SCOPE_IDENTITY() in SQL Server or a RETURNING clause elsewhere. It avoids the race of querying MAX(id).
**Usage:** "Don't select MAX(id), another request may insert in between, use the returned ID."
**Related:** auto increment, identity column, RETURNING clause, sequence
**Plain:** Asks the database which ID number your new entry just got.
**Simple:** The ticket machine hands you your own number, so you don't have to guess from the display.

### set-based thinking (RBAR)
**Meaning:** Writing one statement that handles a whole set of rows instead of looping over them one by one. RBAR, "row by agonizing row", is the slow habit of per-row cursors and repeated queries.
**Usage:** "Replace that cursor with one UPDATE, it's RBAR and takes an hour."
**Related:** cursor, N+1 query problem, join, bulk operation
**Plain:** Tell the database to do the job for all matching entries at once, not one at a time.
**Simple:** Carrying all the plates on a tray instead of walking to the sink once per plate.

### sessionization in SQL
**Meaning:** Grouping a user's events into visits, starting a new session when the gap to the previous event exceeds a chosen limit. It is usually done with LAG to find gaps and a running sum to number sessions.
**Usage:** "Sessionize the clickstream with a thirty minute gap."
**Related:** LAG and LEAD, window function, running total, clickstream
**Plain:** Sorting a person's clicks into separate visits based on how long they paused.
**Simple:** If a friend messages all morning, goes quiet for hours and writes again at night, you call that two chats.

### unpivot (columns to rows)
**Meaning:** Turning several similar columns into rows of name and value, such as twelve month columns into month and amount. Some databases have an UNPIVOT operator, and others use UNION ALL or a VALUES join.
**Usage:** "Unpivot the quarterly columns so we can group by quarter."
**Related:** pivot, UNION ALL, lateral join, normalization
**Plain:** Reshapes a wide table into a long list, which is often easier to total and chart.
**Simple:** A timetable grid rewritten as a list: Monday math, Tuesday art, Wednesday sport.

### SQL variables (DECLARE, SET)
**Meaning:** Named values used within scripts, procedures or sessions to hold something for later statements. Syntax and scope differ widely, and plain PostgreSQL SQL has no DECLARE variables outside PL/pgSQL blocks.
**Usage:** "Declare the cutoff date once at the top instead of pasting it into five places."
**Related:** stored procedure, session variable, T-SQL, PL/pgSQL
**Plain:** A named holder for a value that you set once and reuse.
**Simple:** Writing today's exchange rate at the top of the page and referring to it in every calculation below.

### WHERE 1=1
**Meaning:** An always-true condition placed first so that further filters can all be appended with AND, by hand or by code that builds queries. Optimizers normally remove it, so it costs nothing.
**Usage:** "The WHERE 1=1 is just there so you can comment out any filter line."
**Related:** dynamic SQL, query builder, WHERE clause, optional filter query
**Plain:** A condition that changes nothing and only makes adding or removing other conditions easier.
**Simple:** A shopping list opens with a throwaway first line, so every real item below can start with "and" and be crossed out freely.

### relational division (has all items)
**Meaning:** Finding the entities related to every item in a required set, such as users who have all three permissions. It is usually written with GROUP BY and HAVING COUNT(DISTINCT ...), or with a double NOT EXISTS.
**Usage:** "Which applicants have every required skill? That's relational division."
**Related:** HAVING, NOT EXISTS, many-to-many relationship, relational algebra
**Plain:** Finding who ticks every box on a list, not just some of them.
**Simple:** Out of all your friends, which ones own every ingredient the recipe needs?

### ISO SQL standard (ANSI SQL)
**Meaning:** The published specification of the SQL language, maintained by ISO and revised periodically. Vendors implement much of the core but differ and add extensions, so queries don't always move unchanged between databases.
**Usage:** "Stick to ANSI SQL where you can, we may have to switch databases."
**Related:** SQL dialect, portability, vendor lock-in, SQL
**Plain:** The official rulebook for the database language, which each product follows only partly.
**Simple:** English has common grammar, yet people from different places still use words of their own.
