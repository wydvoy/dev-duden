# Relational Core

Terminology of the relational model: structure, keys, constraints, normalization, joins, derived objects and the ACID guarantees SQL databases are built on.

---

### relation (table)
**Meaning:** A set of tuples sharing the same named attributes; the mathematical structure SQL exposes as a table.
**Usage:** "Every order is one tuple in the orders relation."
**Related:** tuple, attribute, schema
**Plain:** A collection of rows that all share the same named columns. It is the formal math idea behind what SQL (the language for databases) shows as a table.
**Simple:** A class roster where every line has the same three boxes: name, age and favorite color.

### tuple (row, record)
**Meaning:** One member of a relation: a single ordered set of attribute values, seen in SQL as a row.
**Usage:** "The trigger fires once per inserted tuple."
**Related:** relation, attribute, primary key
**Plain:** One entry in a table: a single set of values, one for each column. SQL calls it a row.
**Simple:** In a contacts app, one person's card with name, phone and birthday filled in.

### attribute (column, field)
**Meaning:** A named, typed component of a relation whose value is drawn from a defined domain.
**Usage:** "Add a nullable updated_at attribute to the table."
**Related:** relation, domain, schema
**Plain:** A named piece of information every row in a table has, with a set type, such as a date or a number, that limits which values it can hold.
**Simple:** On every library card there is a "due date" box, and only dates go there.

### schema
**Meaning:** The declared structure of a database: its relations, attributes, types, keys, constraints and ownership boundaries. Also used for a named namespace that groups objects.
**Usage:** "The new schema drops the legacy columns and adds a NOT NULL constraint."
**Related:** DDL, relation, namespace
**Plain:** The planned shape of a database: its tables, columns, value types, keys and rules. The word also names a group that keeps related tables together.
**Simple:** A blank sign-up form decides which boxes exist and what may go in each, before anyone fills it in.

### primary key (PK)
**Meaning:** The attribute or attribute set that uniquely identifies each tuple in a relation and cannot be null.
**Usage:** "The primary key is a UUID so we can generate it before the insert."
**Related:** unique constraint, surrogate key, foreign key
**Plain:** The column, or set of columns, whose value is unique for every row in a table and can never be empty. It is how each row is told apart.
**Simple:** Every student gets a unique ID number on their card, so two students named Alex never get mixed up.

### surrogate key
**Meaning:** A system-generated identifier with no business meaning, typically an auto-increment integer or UUID, used as the primary key.
**Usage:** "Join on the surrogate key, never on the email column."
**Related:** natural key, primary key
**Plain:** An identifier the database creates, such as a counting number, that means nothing in the real world. It is used only to tell rows apart.
**Simple:** A deli hands you ticket number 47; the number says nothing about you, it just marks your turn.

### natural key
**Meaning:** A key composed of attributes that already exist in the domain data, such as an ISBN or tax identifier.
**Usage:** "The natural key is the country plus the document number."
**Related:** surrogate key, composite key, unique constraint
**Plain:** A key made from information that already exists in the real world, such as a book's ISBN or a tax number, instead of a made-up identifier.
**Simple:** A bookshop finds a book by the number printed on its back cover, not by a sticker it added.

### composite key
**Meaning:** A key made of two or more attributes that together identify a tuple or enforce uniqueness.
**Usage:** "The primary key is composite on (tenant_id, user_id)."
**Related:** primary key, natural key, composite index
**Plain:** A key made of two or more columns that together identify a row or must be unique as a pair, even if each alone repeats.
**Simple:** Seat 12 exists in every row of a theater, but "Row C, Seat 12" points to exactly one chair.

### foreign key (FK)
**Meaning:** A constraint stating that an attribute's values must exist in a referenced key of another relation, or be null.
**Usage:** "Add a foreign key from order_items.order_id to orders.id."
**Related:** referential integrity, cascading delete, referential action
**Plain:** A rule that a value in one table must match an existing key in another table, or be empty. It keeps links between tables pointing at real rows.
**Simple:** A library won't record a loan for member number 999 if no member 999 exists.

### referential integrity
**Meaning:** The guarantee that every foreign key value matches an existing key in the referenced relation, enforced across inserts, updates and deletes.
**Usage:** "Referential integrity broke when the cleanup job deleted parent rows first."
**Related:** foreign key, referential action, constraint
**Plain:** A database ensures that links between records stay correct. If a record is deleted, any connected records are also removed or updated to avoid broken links.
**Simple:** You delete a customer from a list, and all their orders disappear too.

### unique constraint
**Meaning:** A constraint forbidding duplicate values (or duplicate combinations) in one or more attributes, enforced with a unique index.
**Usage:** "A unique constraint on (tenant_id, slug) stops duplicate pages."
**Related:** primary key, unique index, constraint
**Plain:** A rule that no two rows may have the same value, or the same combination of values, in chosen columns. The database enforces it with a lookup list.
**Simple:** A game won't let you pick the username "StarFox" because another player already has it.

### check constraint
**Meaning:** A boolean expression that every tuple must satisfy on write, such as a range or a format rule.
**Usage:** "The check constraint rejects any price below zero."
**Related:** not-null constraint, constraint, trigger
**Plain:** A yes-or-no rule every row must pass whenever data is written, such as a price never being below zero.
**Simple:** A shop's price tag machine refuses to print a tag reading minus five dollars.

### not-null constraint (NOT NULL)
**Meaning:** A constraint requiring that an attribute never holds a null value on any stored tuple.
**Usage:** "Retrofitting NOT NULL needs a backfill first."
**Related:** check constraint, default value, constraint
**Plain:** A rule that a column must always contain a value; no stored row may leave it empty.
**Simple:** An online form won't submit until you type something in the required "Name" box.

### default value
**Meaning:** The value an attribute receives when an insert omits it; evaluated per insert, never applied to existing rows.
**Usage:** "The default value of created_at is now() at insert time."
**Related:** not-null constraint, trigger, constraint
**Plain:** The value a column gets when a new row is added without one. It applies at the moment each row is added, never to rows already stored.
**Simple:** A coffee order with no size chosen is made medium automatically; earlier orders stay as they were.

### constraint
**Meaning:** A declarative rule the database enforces on all writes, covering nulls, uniqueness, referential integrity and checks. Named so violations can be identified.
**Usage:** "The insert failed on a constraint called orders_total_non_negative."
**Related:** check constraint, unique constraint, foreign key
**Plain:** A rule the database checks on every write, covering empty values, duplicates, links between tables and custom checks. Each rule has a name so a failure shows which rule was broken.
**Simple:** A form rejects your entry and says exactly why: "Age must be a number".

### normalization
**Meaning:** The systematic removal of redundancy by splitting data into relations according to normal forms, so each fact is stored once.
**Usage:** "Normalization got us to 3NF, but the report still reads three tables."
**Related:** first normal form, denormalization, functional dependency
**Plain:** Organizing data into separate tables, following standard steps, so each fact is stored only once and duplicates do not drift out of sync.
**Simple:** Instead of writing grandma's address on every birthday card list, you keep it once in your address book and point to it.

### first normal form (1NF)
**Meaning:** The condition that every attribute holds only atomic values, with no repeating groups or nested collections inside a column.
**Usage:** "Storing a comma-separated tag list in a column violates 1NF."
**Related:** normalization, second normal form
**Plain:** The rule that each column holds just one simple value per row, never a list or group of values packed into one field.
**Simple:** A sign-up sheet gives each person one line per hobby, instead of cramming "chess, soccer, piano" into one box.

### second normal form (2NF)
**Meaning:** The condition that a relation is in 1NF and every non-key attribute depends on the whole primary key, not part of a composite key.
**Usage:** "The product name only depended on product_id, so that table was not in 2NF."
**Related:** first normal form, third normal form, functional dependency
**Plain:** A table already following the one-value-per-field rule, where every other column depends on the whole multi-part key, not just one part of it.
**Simple:** A class-and-student list repeats each class's teacher on every student line; the teacher belongs only to the class, so it moves to a separate list.

### third normal form (3NF)
**Meaning:** The condition that a relation is in 2NF and no non-key attribute depends on another non-key attribute.
**Usage:** "The design is in 3NF: the address is stored once and referenced."
**Related:** second normal form, Boyce-Codd normal form, denormalization
**Plain:** A table already in second normal form where no ordinary column depends on another ordinary column; every column describes only the key.
**Simple:** A student list stores each student's town and the town's mayor; the mayor belongs to the town, so it moves to a town list.

### Boyce-Codd normal form (BCNF)
**Meaning:** The stricter normal form in which every determinant of a functional dependency is a candidate key.
**Usage:** "That table is in 3NF but not BCNF because the room-to-building dependency has a non-candidate determinant."
**Related:** third normal form, functional dependency, candidate key
**Plain:** A stricter version of third normal form: any column that decides another column's value must be able to identify each row uniquely on its own.
**Simple:** A booking list notes each room and its building; the room alone settles the building but not the booking, so room-building pairs get their own list.

### functional dependency
**Meaning:** A rule that the value of one attribute set always determines the value of another, e.g. an employee number determining an employee name.
**Usage:** "The functional dependency zip_code to city makes this table non-normalized."
**Related:** normalization, Boyce-Codd normal form, denormalization
**Plain:** A rule that knowing one value always tells you another value. For example, an employee number always points to exactly one employee name.
**Simple:** Tell me your locker number and I know whose locker it is, every single time.

### denormalization
**Meaning:** The deliberate introduction of redundancy, such as duplicated columns or precomputed aggregates, to avoid expensive joins on read paths.
**Usage:** "Denormalization added a status column to the orders table for fast filtering."
**Related:** normalization, materialized view, aggregate
**Plain:** Deliberately storing some data twice, or saving pre-added totals, so reads avoid combining many tables. Reads get faster, but the copies must be kept in step.
**Simple:** A shop writes each order's total on the receipt itself, instead of adding up the items again every time someone asks.

### join
**Meaning:** An operation combining tuples from two relations on a matching condition, producing one result set.
**Usage:** "The join is on account_id and needs an index on both sides."
**Related:** inner join, left outer join, join order
**Plain:** An operation that combines rows from two tables wherever a chosen condition matches, producing one combined result.
**Simple:** A class list and a lunch-order list are matched by student name, giving each student's lunch beside their name.

### inner join (INNER JOIN)
**Meaning:** A join returning only the tuples that match on both sides of the condition.
**Usage:** "Use an inner join, the orphan months we wanted dropped anyway."
**Related:** left outer join, semi-join, join
**Plain:** A join that returns only rows that have a match on both sides. Rows without a partner are left out.
**Simple:** Matching a guest list to RSVP cards keeps only guests who sent a card back; everyone else drops off.

### left outer join (LEFT JOIN, LEFT OUTER JOIN)
**Meaning:** A join keeping every tuple from the left relation and filling the right side with nulls where no match exists.
**Usage:** "Left join the invoices so customers with zero orders still appear."
**Related:** inner join, full outer join, anti-join
**Plain:** A join that keeps every row from the first (left) table. Where the second table has no match, those spots are left empty.
**Simple:** Every student appears on the lunch report; those who ordered nothing just show a blank lunch.

### full outer join (FULL JOIN, FULL OUTER JOIN)
**Meaning:** A join preserving unmatched tuples from both sides, filling the missing side with nulls.
**Usage:** "A full join shows mismatches in both directions between the two staging tables."
**Related:** left outer join, inner join
**Plain:** A join that keeps all rows from both tables. Where a row has no partner on the other side, the missing values are left empty.
**Simple:** Comparing two friends' party guest lists shows everyone from both, with blanks where only one friend invited someone.

### cross join (CARTESIAN PRODUCT)
**Meaning:** A join without a matching condition that returns every pair of tuples from both relations.
**Usage:** "A missing join predicate turned a cross join into a million-row result."
**Related:** join, inner join
**Plain:** A join with no matching condition that pairs every row of one table with every row of the other, so the result can grow very large.
**Simple:** Three shirts and four pants laid out give every outfit: twelve combinations.

### self join
**Meaning:** A join of a relation with itself, usually with aliases, to compare or connect rows within the same table.
**Usage:** "The employee-to-manager table uses a self join on manager_id."
**Related:** join, inner join
**Plain:** Joining a table with itself, usually under two temporary names, to compare or link rows inside the same table.
**Simple:** On one staff list, each worker's "boss" entry is matched to another line of the same list to find the boss's name.

### natural join (NATURAL JOIN)
**Meaning:** A join that automatically matches on all columns sharing a name in both relations; convenient but fragile when schemas change.
**Usage:** "Avoid the natural join, one added column silently changes the match."
**Related:** join, inner join
**Plain:** A join that automatically matches on every column the two tables share by name. It is convenient, but adding a column with a shared name quietly changes the matching.
**Simple:** Two lists both get a "notes" column; suddenly rows only match when their notes are identical, and most pairs vanish.

### anti-join
**Meaning:** A join returning rows from one side that have no matching row on the other, usually written as NOT EXISTS or NOT IN.
**Usage:** "We replaced the NOT IN anti-join with a NOT EXISTS to avoid null surprises."
**Related:** semi-join, left outer join, EXISTS subquery
**Plain:** A join that returns rows from one table that have no match in the other, often written with "NOT EXISTS" or "NOT IN".
**Simple:** From the class list, pick out the students who never turned in homework.

### semi-join
**Meaning:** A join returning each distinct row from one side that has at least one match on the other, without duplicating it.
**Usage:** "The planner turned the IN into a semi-join on the index."
**Related:** anti-join, inner join, EXISTS subquery
**Plain:** A join that returns each row from one table that has at least one match in the other, listing it once even if it matches many times.
**Simple:** List each customer who bought anything this month, once each, even if they bought ten times.

### join table (junction table, bridge table)
**Meaning:** A relation that resolves a many-to-many relationship by holding foreign keys to both sides, often with its own attributes.
**Usage:** "A join table between students and courses holds the enrollment date."
**Related:** foreign key, composite key, relation
**Plain:** A table that links two others when many items on each side connect to many on the other. It holds a reference to both and can store details about each link.
**Simple:** A sign-up sheet pairs students with clubs, one line per pairing, plus the date each student joined.

### view
**Meaning:** A named query stored in the database that behaves like a virtual table, evaluated each time it is referenced.
**Usage:** "Wrap the join in a view so every service reads the same definition."
**Related:** materialized view, updatable view, schema
**Plain:** A saved query with a name that acts like a table. It holds no data itself; the query runs again every time someone reads it.
**Simple:** A playlist of "songs I liked this year" that rebuilds itself from your library each time you open it.

### materialized view
**Meaning:** A view whose result is physically stored and refreshed, trading staleness for read speed.
**Usage:** "The dashboard reads a materialized view refreshed every minute."
**Related:** view, denormalization, refresh
**Plain:** A saved query whose results are actually stored and refreshed from time to time. Reading it is fast, but it may be slightly out of date.
**Simple:** A café's chalkboard lists today's cakes, updated each morning, even if one sold out an hour ago.

### updatable view
**Meaning:** A view simple enough that inserts, updates and deletes through it map back to a single underlying relation.
**Usage:** "A join view is not updatable unless the rules allow it."
**Related:** view, trigger, stored procedure
**Plain:** A view simple enough that adding, changing or removing rows through it can be passed straight back to the single table underneath.
**Simple:** Editing a name on a filtered contact list changes that same contact in your full address book.

### stored procedure (proc, sproc)
**Meaning:** A named program stored in the database and executed server-side, typically grouping several statements under one call.
**Usage:** "The import job calls a stored procedure that upserts and logs in one round trip."
**Related:** stored function, trigger, DDL
**Plain:** A named program saved inside the database and run there, usually grouping several commands so the app triggers them all with one call.
**Simple:** One "bedtime" button on a smart home app dims the lights, locks the door and lowers the heat.

### stored function
**Meaning:** A stored, reusable computation returning a value, callable inside queries and expressions.
**Usage:** "The tax function is used in three reports, so it lives in the database."
**Related:** stored procedure, expression index, trigger
**Plain:** A reusable calculation saved in the database that returns a value and can be used inside queries.
**Simple:** A calculator's saved "add tax" button that any spreadsheet column can use to turn a price into a total.

### trigger (trigger function)
**Meaning:** A routine defined to run automatically before or after inserts, updates or deletes on a relation, often to maintain derived data or audit rows.
**Usage:** "The trigger stamps updated_at on every update."
**Related:** stored procedure, default value, check constraint
**Plain:** A routine the database runs automatically before or after rows are added, changed or deleted in a table, often to update related data or keep a history record.
**Simple:** Every time a shop sells an item, the stock count in the back room drops by one without anyone touching it.

### cascading delete (ON DELETE CASCADE)
**Meaning:** A referential action that automatically deletes dependent rows when the referenced parent row is deleted.
**Usage:** "Enable ON DELETE CASCADE on comments so deleting a post removes its replies."
**Related:** foreign key, referential action, referential integrity
**Plain:** A rule that when a parent row is deleted, the rows that depend on it are deleted automatically too.
**Simple:** Deleting a photo album also deletes every photo inside it.

### referential action
**Meaning:** The statement of what happens on parent update or delete: RESTRICT, NO ACTION, CASCADE, SET NULL or SET DEFAULT.
**Usage:** "The referential action is SET NULL so we keep the audit row."
**Related:** foreign key, cascading delete, referential integrity
**Plain:** The rule that says what happens to linked rows when the row they point to is changed or deleted: block it, delete them too, empty the link, or reset it to a default.
**Simple:** When a club closes, its members could block the closing, leave too, or keep their cards with the club name erased.

### ACID
**Meaning:** The four properties that define a reliable transaction: atomicity, consistency, isolation and durability.
**Usage:** "The transfer needs ACID: the debit and the credit either both land or neither does."
**Related:** atomicity, isolation, durability
**Plain:** Four promises that make a database change reliable: it happens fully or not at all, keeps the rules, is not disturbed by others running at once, and survives crashes once confirmed.
**Simple:** Moving money between your accounts: it completes or nothing changes, totals stay right, others don't see a half-step, and a power cut doesn't undo it.

### atomicity
**Meaning:** The guarantee that a transaction is all-or-nothing, so a failure leaves no partial effect.
**Usage:** "Atomicity caught the crash halfway through the order insert."
**Related:** transaction, rollback, durability
**Plain:** A group of changes either all succeed or none take effect. If anything fails partway, no partial changes remain.
**Simple:** Transferring money: if the deposit fails, the withdrawal is undone too, so no money vanishes.

### consistency
**Meaning:** The guarantee that a transaction takes the database from one valid state to another, never breaking declared constraints.
**Usage:** "Consistency check passed because the check constraint held inside the transaction."
**Related:** constraint, check constraint, atomicity
**Plain:** A group of changes always moves the database from one valid state to another, never breaking any of the rules that were declared for the data.
**Simple:** A bank app never lets a transfer leave an account below zero when that rule is set.

### isolation
**Meaning:** The guarantee that concurrent transactions do not observe each other's uncommitted or partially applied work; its strength is chosen per isolation level.
**Usage:** "Isolation is what stopped the report from seeing the in-flight refund."
**Related:** isolation level, MVCC, serializable
**Plain:** Tasks running at the same time do not see each other's unfinished changes. How strictly this holds depends on the isolation level chosen.
**Simple:** While you fill a shopping cart, another shopper never sees your half-done order, only finished purchases.

### durability
**Meaning:** The guarantee that a committed transaction survives a crash, usually by flushing its log record to stable storage.
**Usage:** "Durability depends on fsync actually completing before we acknowledge the commit."
**Related:** atomicity, write-ahead log, commit
**Plain:** Once a change is confirmed as saved, it survives a crash, usually because a record of it was written to permanent storage first.
**Simple:** You get the "payment complete" message; even if the store's power fails a second later, the payment is still recorded.

### DDL (Data Definition Language)
**Meaning:** The SQL statements that define or alter structure: CREATE, ALTER, DROP, TRUNCATE and index definitions.
**Usage:** "DDL migrations run before the app starts."
**Related:** DML, schema migration, schema
**Plain:** The database commands that create, change or remove the structure itself, such as tables and lookup lists, rather than the data inside them.
**Simple:** Adding a new "phone number" box to a sign-up sheet, before anyone writes in it.

### DML (Data Manipulation Language)
**Meaning:** The SQL statements that read or change data: SELECT, INSERT, UPDATE, DELETE and MERGE.
**Usage:** "The DML touches ten million rows, so it runs in batches."
**Related:** DDL, backfill, transaction
**Plain:** The database commands that read, add, change or delete the data stored in tables, such as SELECT, INSERT, UPDATE and DELETE.
**Simple:** Writing a new name on the sign-up sheet, fixing a typo, or crossing someone off.

### DCL (Data Control Language)
**Meaning:** The SQL statements that grant and revoke access rights, such as GRANT and REVOKE.
**Usage:** "DCL grants the reporting role read-only access to the view."
**Related:** schema, role, DDL
**Plain:** The database commands that give or take away permission to use data, such as GRANT and REVOKE.
**Simple:** Handing a coworker a key to the supply room, then taking it back later.

### entity-relationship model (ER model, ERD)
**Meaning:** A design diagram of entities, their attributes and the relationships and cardinalities among them, used to shape a schema before writing DDL.
**Usage:** "Review the ERD before we expand the orders entity."
**Related:** relation, schema, foreign key
**Plain:** A diagram of the things a database will store, their details, and how they connect and in what numbers, drawn before the tables are built.
**Simple:** Before building a library app, you sketch boxes for Books and Members with a line saying one member can borrow many books.

### domain
**Meaning:** The set of permitted values for an attribute, whether expressed as a data type, a check constraint or an enum.
**Usage:** "The status attribute uses a domain of enum values shared by every service."
**Related:** attribute, check constraint, enum
**Plain:** The set of values a column is allowed to hold, set by its type, a custom check or a fixed list of choices.
**Simple:** A "T-shirt size" box only accepts S, M, L or XL; anything else is refused.

### aggregate function (COUNT, SUM, AVG)
**Meaning:** A SQL function that computes one value from a set of rows, such as COUNT, SUM, AVG, MIN or MAX. Used with GROUP BY it produces one result per group; most aggregates ignore NULLs.
**Usage:** "COUNT(email) skips NULLs, so use COUNT(*) if you want all rows."
**Related:** GROUP BY, HAVING, window function
**Plain:** A database calculation that turns many rows into a single answer, such as a total, an average or a count.
**Simple:** Adding up all receipts in a shoebox to get one number: the total spent.

### auto-increment column (identity column, sequence, SERIAL)
**Meaning:** A column whose value the database generates automatically, typically the next number from a counter or sequence, used for surrogate primary keys. Syntax varies: IDENTITY, SERIAL, AUTO_INCREMENT; generated values may have gaps after rollbacks.
**Usage:** "Don't expose the auto-increment ID in URLs; anyone can count our customers."
**Related:** surrogate key, primary key, UUID
**Plain:** A database column that numbers new records automatically, 1, 2, 3 and so on, so each one gets its own ID without anyone choosing it.
**Simple:** Like the ticket machine at a deli counter handing out the next number to each customer.

### relationship cardinality (one-to-one, one-to-many, many-to-many)
**Meaning:** How many rows on each side of a relationship can be associated: one-to-one, one-to-many or many-to-many. It decides the schema: a foreign key on the many side, or a junction table for many-to-many.
**Usage:** "Students to courses is many-to-many, so we need an enrollments junction table."
**Related:** foreign key, join table (junction table, bridge table), entity-relationship diagram
**Plain:** Describes how many records on one side can be linked to records on the other side: one to one, one to many, or many to many.
**Simple:** One person has one passport, one mother can have many children, and many students take many classes.

### CTE (common table expression, WITH clause)
**Meaning:** A named temporary result set defined with WITH at the start of a SQL statement and referenced like a table in the main query. CTEs improve readability, can be referenced multiple times and, with WITH RECURSIVE, traverse hierarchies.
**Usage:** "Pull the monthly totals into a CTE first; the final SELECT gets much easier to read."
**Related:** subquery, recursive CTE, view
**Plain:** A named, temporary mini-table you define at the start of a database question so the rest of the question can use it, making long queries easier to read.
**Simple:** Like writing "let X be last month's sales" at the top of your notes, then just saying X afterward.

### SQL data types (VARCHAR, TEXT, INTEGER, DECIMAL)
**Meaning:** The declared type of each column, which fixes what values it accepts, how they are stored and compared: for example INTEGER, DECIMAL for exact money, VARCHAR(n) or TEXT for strings, and TIMESTAMP for dates.
**Usage:** "Never store money as FLOAT; use DECIMAL(12,2) so cents don't drift."
**Related:** column, schema, check constraint
**Plain:** The kind of value each column in a database table may hold, such as whole numbers, exact money amounts, text or dates.
**Simple:** A form where the birthday box only accepts a date and the age box only accepts a number.

### database (DB)
**Meaning:** An organized, persistent collection of data managed by a database management system, which handles storage, querying, concurrent access, integrity and recovery. Common kinds are relational (SQL), document, key-value, graph and time-series databases.
**Usage:** "Don't keep sessions in memory; put them in the database so a restart doesn't log everyone out."
**Related:** DBMS (database management system), SQL (Structured Query Language), NoSQL
**Plain:** A system for storing information in an organized way so programs can save, find and change it reliably, even with many users at once.
**Simple:** Like a well-run library: everything has a place, you can look things up fast, and nothing gets lost.

### DBMS (database management system)
**Meaning:** The software that creates and runs databases: it stores data on disk, parses and optimizes queries, enforces constraints, manages concurrent transactions and recovers after crashes. PostgreSQL, MySQL, SQL Server and MongoDB are examples.
**Usage:** "Which DBMS are we on here, Postgres or SQL Server? The upsert syntax differs."
**Related:** database (DB), RDBMS (relational database management system), query optimizer
**Plain:** The software that runs a database: it stores the data, answers questions about it, and keeps it safe when many people use it.
**Simple:** The database is the library; the DBMS is the librarian who shelves, finds and guards the books.

### GROUP BY
**Meaning:** A SQL clause that collapses rows sharing the same values in the listed columns into one row per group, so aggregate functions like COUNT or SUM are computed per group. Selected columns that are not aggregated generally must appear in the GROUP BY.
**Usage:** "GROUP BY customer_id and SUM the totals to get revenue per customer."
**Related:** aggregate function (COUNT, SUM, AVG), HAVING, window function
**Plain:** A database instruction that sorts records into groups sharing a value, such as the same customer, so you can count or total each group.
**Simple:** Sorting receipts into piles by shop, then adding up each pile.

### HAVING clause
**Meaning:** A SQL clause that filters groups after GROUP BY and aggregation, using conditions on aggregate results such as COUNT(*) > 5. WHERE filters individual rows before grouping; HAVING filters the grouped results.
**Usage:** "WHERE can't see the count; move that condition to HAVING."
**Related:** GROUP BY, WHERE clause, aggregate function (COUNT, SUM, AVG)
**Plain:** A database filter applied after records have been grouped and totaled, keeping only the groups that meet a condition.
**Simple:** After sorting receipts by shop, you only keep the piles that add up to more than 100.

### INSERT, UPDATE, DELETE (DML statements)
**Meaning:** The SQL data manipulation statements that add new rows (INSERT), change existing rows (UPDATE) and remove rows (DELETE). UPDATE and DELETE without a WHERE clause affect every row in the table.
**Usage:** "Run the UPDATE inside a transaction and check the row count before you commit."
**Related:** SQL (Structured Query Language), WHERE clause, transaction, upsert
**Plain:** The three basic database commands to add new records, change existing ones and remove them.
**Simple:** In an address book: write in a new friend, fix someone's phone number, cross out an old entry.

### LIMIT and OFFSET (FETCH FIRST, TOP)
**Meaning:** SQL clauses that cap how many rows a query returns (LIMIT, FETCH FIRST n ROWS, TOP) and how many to skip first (OFFSET). Without ORDER BY the chosen rows are unpredictable, and large offsets get slow.
**Usage:** "OFFSET 100000 scans and throws away all those rows; switch to keyset pagination."
**Related:** Offset pagination, Keyset pagination, ORDER BY
**Plain:** Database instructions that say how many results to return and how many to skip, used to show results one page at a time.
**Simple:** Showing search results 21 to 30: skip the first 20, then show 10.

### MySQL (MariaDB)
**Meaning:** A widely used open-source relational database known for simple operation and fast reads, with InnoDB as its default transactional storage engine. MariaDB is a community fork that stays largely compatible with it.
**Usage:** "The legacy app runs on MySQL 5.7, so we can't use the newer JSON functions yet."
**Related:** InnoDB, RDBMS (relational database management system), PostgreSQL (Postgres)
**Plain:** A free, very popular database system that stores data in tables and is used behind many websites. MariaDB is a closely related version made by its original developers.
**Simple:** Like a reliable family car of databases: common everywhere and easy to find help for.

### NULL (SQL NULL, three-valued logic)
**Meaning:** The SQL marker for a missing or unknown value. Comparisons with NULL yield UNKNOWN rather than true or false, so col = NULL never matches; use IS NULL, and remember NOT IN with a NULL returns nothing.
**Usage:** "The filter dropped half the rows because discount was NULL, not zero."
**Related:** not-null constraint (NOT NULL), COALESCE, WHERE clause
**Plain:** A special database value meaning "unknown" or "missing". It is not zero or blank, so checks against it behave in surprising ways.
**Simple:** A form's age box left empty is not age zero; you simply don't know the age.

### ORDER BY
**Meaning:** A SQL clause that sorts the result set by one or more columns or expressions, ascending or descending. Without it, the database may return rows in any order, even if they look sorted today.
**Usage:** "Add ORDER BY created_at; the order you see now is just luck of the storage layout."
**Related:** SELECT statement, LIMIT and OFFSET (FETCH FIRST, TOP), index
**Plain:** A database instruction that sorts results, for example by date or name, from smallest to largest or the reverse.
**Simple:** Asking for your bank statement sorted newest first.

### ORM (object-relational mapper)
**Meaning:** A library that maps database tables to classes and rows to objects, generating SQL for common reads and writes. Examples include Hibernate, Entity Framework, SQLAlchemy and ActiveRecord; careless use can cause N+1 queries.
**Usage:** "The ORM is firing one query per order; add eager loading to fix the N+1."
**Related:** N+1 query problem, schema migration tool (Flyway, Liquibase, Alembic), query builder
**Plain:** A programming library that lets developers work with database records as ordinary objects in their code, writing the database commands for them.
**Simple:** Like a translator who turns your plain requests into the database's own language and back.

### PostgreSQL (Postgres)
**Meaning:** A powerful open-source relational database known for standards compliance, strong transactional guarantees (MVCC), rich types such as JSONB and arrays, and extensibility through extensions like PostGIS and pgvector.
**Usage:** "We'll keep it in Postgres and use a JSONB column rather than add a separate document store."
**Related:** RDBMS (relational database management system), MVCC, MySQL (MariaDB)
**Plain:** A free, highly capable database system that stores data in tables, respected for being reliable and able to handle many kinds of data.
**Simple:** Like a Swiss Army knife of databases: solid at the basics, with tools for lots of special jobs.

### query (database query)
**Meaning:** A request to a database to read or change data, usually written in SQL. The database parses it, plans an efficient execution strategy and returns the matching rows or the number of rows affected.
**Usage:** "This query takes four seconds; run EXPLAIN and see if it's missing an index."
**Related:** SQL (Structured Query Language), query plan, SELECT statement
**Plain:** A question or instruction sent to a database, such as "show me all orders from last week".
**Simple:** Asking a librarian for all books by one author published after 2010.

### RDBMS (relational database management system)
**Meaning:** A database management system based on the relational model: data lives in tables of rows and columns, linked by keys, queried with SQL and protected by constraints and ACID transactions. PostgreSQL, MySQL, Oracle and SQL Server are RDBMSs.
**Usage:** "For money and inventory we want an RDBMS with real transactions, not eventual consistency."
**Related:** relation (table), SQL (Structured Query Language), ACID, NoSQL
**Plain:** Database software that stores information in linked tables of rows and columns and uses the SQL language to work with it.
**Simple:** Like a set of linked spreadsheets, customers in one, orders in another, joined by customer number.

### SELECT statement
**Meaning:** The SQL statement that reads data: it names the columns or expressions to return, the tables in FROM, and optionally filters (WHERE), joins, groups, sorting and limits. A plain SELECT does not change stored data.
**Usage:** "Never SELECT * in production code; list the columns you actually need."
**Related:** WHERE clause, join, ORDER BY, query (database query)
**Plain:** The database command for reading information: you say which details you want, from which table, and which records.
**Simple:** "Give me the names and phone numbers of everyone in Berlin" written in database language.

### SQL (Structured Query Language)
**Meaning:** The standard declarative language for relational databases: you describe the result you want and the database decides how to compute it. It covers querying (SELECT), data changes (INSERT, UPDATE, DELETE), schema definition and permissions.
**Usage:** "This report is one SQL query with two joins; no need to pull it into Python."
**Related:** SELECT statement, RDBMS (relational database management system), SQL injection
**Plain:** The common language used to ask questions of a database and change its contents. You describe what you want, not how to find it.
**Simple:** Telling a shop assistant "all blue shirts in size M" instead of searching every shelf yourself.

### subquery (nested query)
**Meaning:** A SELECT nested inside another SQL statement, in WHERE, FROM or SELECT, whose result feeds the outer query. It can return a single value, a list for IN or EXISTS, or a derived table.
**Usage:** "Pull the latest order date in a subquery, then filter customers against it."
**Related:** correlated subquery, EXISTS subquery (EXISTS predicate), CTE (common table expression, WITH clause)
**Plain:** A database question placed inside another question, whose answer the outer question uses.
**Simple:** "Show me everyone older than the average age": first find the average, then use it.

### UNION and UNION ALL
**Meaning:** SQL set operators that stack the results of two queries with matching columns into one result. UNION removes duplicate rows, which costs a sort or hash; UNION ALL keeps every row and is faster.
**Usage:** "Use UNION ALL here; the two sources can't overlap, so deduplication is wasted work."
**Related:** SELECT statement, INTERSECT and EXCEPT, subquery
**Plain:** Database commands that combine two lists of results into one longer list, either removing repeats or keeping them.
**Simple:** Merging two guest lists: once removing people invited twice, once just stapling them together.

### WHERE clause
**Meaning:** The SQL clause that filters rows by a condition before any grouping, in SELECT, UPDATE and DELETE statements. Conditions that match an index let the database avoid scanning the whole table.
**Usage:** "Wrapping the column in a function inside the WHERE clause stops it using the index."
**Related:** SELECT statement, HAVING clause, index
**Plain:** The part of a database command that picks which records it applies to, using a condition like "city is Berlin".
**Simple:** Telling the post office: only deliver this flyer to houses on Main Street.

### window function (OVER, PARTITION BY)
**Meaning:** A SQL function computed over a set of rows related to the current row, defined with OVER (PARTITION BY ... ORDER BY ...), without collapsing them like GROUP BY. Used for running totals, rankings (ROW_NUMBER, RANK) and comparisons with previous rows (LAG).
**Usage:** "Use ROW_NUMBER() over each customer's orders to pick their latest one."
**Related:** aggregate function (COUNT, SUM, AVG), GROUP BY, CTE (common table expression, WITH clause)
**Plain:** A database calculation that looks at neighboring or related records for each record, like a running total, while still keeping every record in the result.
**Simple:** A bank statement showing each payment plus your balance after it, line by line.

### Active Record pattern
**Meaning:** An object-relational mapping pattern where each object wraps one database row and carries its own persistence methods such as save, update and delete. It is simple and fast to build with but couples domain logic to the table structure.
**Usage:** "Active Record is fine for this CRUD admin, but the billing domain needs a cleaner separation."
**Related:** ORM (object-relational mapper), Data Mapper pattern, repository pattern
**Plain:** A way of writing code where each record in a database table becomes an object that knows how to save and load itself.
**Simple:** Like a library card that can file itself back in the drawer when you tell it to.

### audit columns (created_at, updated_at)
**Meaning:** Standard bookkeeping columns on a table recording when a row was created and last modified, and sometimes by whom. They are usually filled by defaults, triggers or the ORM and help debugging, syncing and incremental exports.
**Usage:** "Every new table gets audit columns, the incremental export filters on updated_at."
**Related:** audit log, Trigger, soft delete
**Plain:** Extra fields on each record that note when it was made and last changed, and sometimes who did it.
**Simple:** Like the "date received" and "last edited" stamps on a paper file in an office.

### CASE expression (SQL)
**Meaning:** SQL's conditional expression that returns a value based on the first matching WHEN condition, falling back to ELSE. It is used for bucketing, conditional aggregation and computed labels inside queries.
**Usage:** "Use a CASE expression inside SUM to count paid and unpaid orders in one pass."
**Related:** SQL (Structured Query Language), COALESCE and NULLIF, PIVOT (crosstab)
**Plain:** A way to say "if this, then show that" inside a database question, so results can be labeled or sorted into groups.
**Simple:** Like grading tests: if score is over 90 write A, if over 80 write B, otherwise write C.

### character set (encoding, utf8mb4)
**Meaning:** The byte encoding a database uses to store text, such as UTF-8. In MySQL, the legacy utf8 charset covers only three bytes per character, so full Unicode including emoji needs utf8mb4.
**Usage:** "The emoji got saved as question marks because that column is still utf8, not utf8mb4."
**Related:** UTF-8, collation, Unicode
**Plain:** The rule a database uses to turn letters and symbols into stored bytes. The wrong one can garble accents or emoji.
**Simple:** Like a typewriter missing some keys: anything not on it comes out as a blank or a wrong symbol.

### COALESCE and NULLIF
**Meaning:** SQL functions for handling NULL: COALESCE returns its first non-NULL argument, often to supply defaults, while NULLIF returns NULL when two values are equal, commonly used to avoid division by zero.
**Usage:** "Wrap the discount in COALESCE(discount, 0) so the total isn't NULL for customers without one."
**Related:** NULL (SQL NULL, three-valued logic), CASE expression (SQL), SQL (Structured Query Language)
**Plain:** Two small database tools for missing values: one picks the first value that isn't empty, the other turns a chosen value into "empty".
**Simple:** Like saying "use my mobile number, or if none, my home number, or else the office."

### collation
**Meaning:** The rules a database uses to compare and sort text, covering alphabet order, case sensitivity and accent sensitivity. Mismatched collations can break joins, change uniqueness and stop indexes from being used.
**Usage:** "The unique check passed both 'Anna' and 'anna' because the column uses a case-sensitive collation."
**Related:** character set (encoding, utf8mb4), case sensitivity, index
**Plain:** The rules that decide how text is sorted and whether things like capital letters or accents count as different.
**Simple:** Like deciding if "Émile" goes under E with "Emma" or at the very end of the class list.

### connection string (DSN)
**Meaning:** A single string or URL holding everything needed to reach a database, such as driver, host, port, database name, user, password and options. DSN stands for data source name; it usually comes from configuration or secrets.
**Usage:** "Read the connection string from the secret store, don't hardcode the password in the DSN."
**Related:** database driver (JDBC, ODBC), environment variable, secrets management
**Plain:** A line of text that tells a program where the database is and how to log in, like an address with a key attached.
**Simple:** Like a full postal address plus door code written on one note so a courier can get in.

### database cursor
**Meaning:** A handle that iterates over a query's result set row by row or in batches, so a client or stored procedure can process large results without loading them all into memory. Server-side cursors keep state open on the database.
**Usage:** "Use a server-side cursor to stream the export, loading ten million rows into memory will crash the job."
**Related:** result set, Cursor pagination, stored procedure (proc, sproc)
**Plain:** A pointer that walks through the answers to a database question a few at a time, instead of grabbing them all at once.
**Simple:** Like reading a long list with your finger, one line at a time, instead of memorising the whole page.

### Data Mapper pattern
**Meaning:** An object-relational mapping pattern where a separate mapper layer moves data between domain objects and the database, so the objects know nothing about persistence. It suits rich domain models at the cost of more structure.
**Usage:** "With a Data Mapper the Order class stays plain, the mapper handles the SQL."
**Related:** Active Record pattern, ORM (object-relational mapper), repository pattern, unit of work
**Plain:** A design where a separate helper is in charge of saving and loading data, so the objects in the program stay focused on their own rules.
**Simple:** Like a librarian who files your books for you, so you never need to know the shelving system.

### database driver (JDBC, ODBC)
**Meaning:** A client library that implements a database's wire protocol behind a standard programming interface, such as JDBC for Java, ODBC for many languages, or language-native drivers. Applications and ORMs talk to the database through it.
**Usage:** "Upgrade the Postgres driver, the old one doesn't support SCRAM authentication."
**Related:** connection string (DSN), ORM (object-relational mapper), connection pool
**Plain:** A small piece of software that lets a program talk to a specific database, translating its requests into the database's own language.
**Simple:** Like a plug adapter that lets your laptop charger fit a foreign wall socket.

### database role
**Meaning:** A named set of privileges inside a database that can be granted to users or other roles, so permissions are managed per job function. In PostgreSQL, users themselves are roles that can log in.
**Usage:** "Create a read-only database role for the analysts instead of granting each person table access."
**Related:** GRANT and REVOKE (SQL privileges), RBAC (Role-Based Access Control), Least privilege
**Plain:** A named bundle of permissions in a database, such as "read only", that can be given to people instead of setting rights one by one.
**Simple:** Like a staff badge type: every "visitor" badge opens the same doors, whoever wears it.

### DBA (database administrator)
**Meaning:** The role responsible for operating databases: installation, backups and recovery, performance tuning, security, capacity and upgrades. Many teams now spread this work across platform engineers and managed services.
**Usage:** "Ask the DBA to review the migration before we add an index to a billion-row table."
**Related:** backup, database role, query plan
**Plain:** The person who looks after a company's databases, keeping them running, fast, backed up and safe.
**Simple:** Like the head librarian who keeps the archive organised, protected and quick to search.

### EAV (entity-attribute-value)
**Meaning:** A schema design that stores data as rows of entity, attribute name and value instead of fixed columns. It allows arbitrary attributes but makes queries, typing, constraints and performance hard; JSON columns are a common alternative.
**Usage:** "The product specs table is EAV, so filtering by two attributes needs a self-join per attribute."
**Related:** JSON / JSONB column, schemaless (schema-on-read), normalization
**Plain:** A way of storing data as long lists of "thing, property, value" lines instead of neat columns. It is flexible but slow and messy to search.
**Simple:** Like writing every fact about each car on separate sticky notes instead of filling in one form per car.

### ENUM type
**Meaning:** A column type restricted to a fixed, ordered list of allowed string values, such as 'pending', 'paid', 'shipped'. It stores compactly and rejects invalid values, but adding or renaming values needs a schema change.
**Usage:** "Make status an ENUM type so a typo like 'shiped' can't get into the table."
**Related:** check constraint, lookup table, SQL data types (VARCHAR, TEXT, INTEGER, DECIMAL)
**Plain:** A field that may only hold one of a few preset words, so no other value can be stored by mistake.
**Simple:** Like a drop-down menu with only Small, Medium and Large: you can't type "Huge".

### foreign data wrapper (FDW, linked server)
**Meaning:** A database feature that exposes external data, such as another database, files or an API, as tables you can query with normal SQL. PostgreSQL uses foreign data wrappers; SQL Server calls the idea linked servers.
**Usage:** "Pull the legacy MySQL data in through a foreign data wrapper and join it directly in Postgres."
**Related:** federated query, PostgreSQL (Postgres), ETL (extract, transform, load)
**Plain:** A way to make data stored elsewhere look like a normal table in your own database, so you can search it without copying it.
**Simple:** Like a library letting you borrow a book from another town as if it were on its own shelf.

### fourth and fifth normal form (4NF, 5NF)
**Meaning:** Higher normalization levels beyond BCNF: 4NF removes independent multivalued dependencies stored in one table, and 5NF removes redundancy that only disappears when a table is split into three or more joinable parts.
**Usage:** "Splitting skills and languages into separate tables puts the employee schema in 4NF."
**Related:** Boyce-Codd normal form (BCNF), third normal form (3NF), normalization
**Plain:** Stricter rules for splitting tables so that unrelated lists about the same thing aren't mixed together and repeated.
**Simple:** Keeping a person's hobbies and spoken languages on two separate lists, not one grid pairing every hobby with every language.

### generated column (computed column)
**Meaning:** A column whose value is computed from an expression over other columns in the same row, either stored on write or calculated on read. It can be indexed, making derived values cheap to filter on.
**Usage:** "Add a generated column for lower(email) and index it instead of computing it in every query."
**Related:** expression index (functional index), check constraint, SQL data types (VARCHAR, TEXT, INTEGER, DECIMAL)
**Plain:** A field the database fills in automatically by calculating it from other fields in the same record.
**Simple:** Like a spreadsheet total cell that updates itself whenever you change the price or quantity.

### GRANT and REVOKE (SQL privileges)
**Meaning:** SQL commands that give or remove privileges, such as SELECT, INSERT or EXECUTE, on database objects for users and roles. Together with roles, they implement least-privilege access inside the database.
**Usage:** "GRANT SELECT on the reporting schema to the analyst role, and REVOKE the old direct grants."
**Related:** database role, Least privilege, Row-level security (RLS)
**Plain:** Commands that give someone permission to do something in a database, or take it away again.
**Simple:** Like handing someone a key to the storeroom and later asking for it back.

### hierarchical data in SQL (adjacency list, nested set, closure table)
**Meaning:** Patterns for storing trees in relational tables: an adjacency list keeps a parent ID per row, a nested set stores left/right bounds, and a closure table stores every ancestor-descendant pair. Each trades read speed against write cost.
**Usage:** "The category tree is an adjacency list, so we read the subtree with a recursive CTE."
**Related:** recursive CTE, materialized path, tree
**Plain:** Ways to store family-tree-like data, such as folders in folders, inside ordinary tables.
**Simple:** Like a staff list where each person names their boss, so you can trace anyone up to the CEO.

### INTERSECT and EXCEPT (SQL set operations)
**Meaning:** SQL set operators that combine two query results: INTERSECT returns rows present in both, and EXCEPT (MINUS in Oracle) returns rows in the first but not the second, removing duplicates unless ALL is used.
**Usage:** "Use EXCEPT to find customers in the import who aren't in the CRM table yet."
**Related:** UNION and UNION ALL, anti-join, SQL (Structured Query Language)
**Plain:** Ways to compare two lists of results: keep only items on both lists, or keep items on the first list that are missing from the second.
**Simple:** Two guest lists: who's invited to both parties, and who's invited to the first but not the second.

### JSON / JSONB column
**Meaning:** A relational column type that stores semi-structured JSON documents, with JSONB in PostgreSQL storing a parsed binary form that supports indexing and fast operators. It mixes flexible attributes with normal relational columns.
**Usage:** "Keep the core fields as columns and the vendor-specific options in a JSONB column."
**Related:** GIN index (generalized inverted index), document store, EAV (entity-attribute-value)
**Plain:** A field in a normal database table that can hold a whole bundle of labeled details in a flexible format, instead of one fixed value.
**Simple:** Like a form with neat boxes plus one "notes" pocket where you can tuck any extra details.

### LATERAL join (CROSS APPLY)
**Meaning:** A join where the right-hand subquery can reference columns of rows from the left side, running once per left row. It enables per-row top-N and computed lookups; SQL Server calls it CROSS APPLY.
**Usage:** "Use a LATERAL join to fetch the three latest orders for each customer in one query."
**Related:** correlated subquery, subquery (nested query), window function (OVER, PARTITION BY)
**Plain:** A way to join data where, for each row on one side, a small custom search runs using that row's values.
**Simple:** Like going through your contacts and, for each person, looking up their three most recent messages.

### MERGE statement (SQL MERGE)
**Meaning:** A SQL statement that compares a source with a target table and, per matched or unmatched row, performs an INSERT, UPDATE or DELETE in one operation. It is standard SQL and widely used for syncing and upserts.
**Usage:** "Load the staging table, then one MERGE statement applies inserts, updates and deletes to the dimension."
**Related:** upsert, ETL (extract, transform, load), slowly changing dimension
**Plain:** One database command that compares new data with existing data and adds, changes or removes records as needed, all at once.
**Simple:** Like updating a class list from a new roster: add new pupils, fix changed names, remove those who left.

### Oracle Database (PL/SQL)
**Meaning:** A long-established commercial relational database known for enterprise features such as RAC clustering, partitioning and Data Guard. PL/SQL is its procedural extension of SQL for stored procedures, functions, packages and triggers.
**Usage:** "The billing rules live in PL/SQL packages inside the Oracle Database, not in the app."
**Related:** stored procedure (proc, sproc), SQL dialect, PostgreSQL (Postgres)
**Plain:** A widely used business database product. Its own programming language, PL/SQL, lets developers write logic that runs inside the database.
**Simple:** Like a big warehouse system that also lets staff program rules directly into its shelves.

### PIVOT (crosstab)
**Meaning:** Turning distinct row values into columns, for example one row per product with a column per month, via a PIVOT operator, crosstab function or conditional aggregation. UNPIVOT does the reverse.
**Usage:** "Pivot the monthly sales so finance gets one column per month instead of twelve rows per product."
**Related:** CASE expression (SQL), GROUP BY, aggregate function
**Plain:** Rearranging results so values that were listed down the page become column headings across the top.
**Simple:** Like turning a list of daily temperatures into a calendar grid with one column per weekday.

### PL/pgSQL
**Meaning:** PostgreSQL's built-in procedural language for writing functions, procedures and triggers with variables, loops, conditionals and exception handling around SQL statements.
**Usage:** "Write the trigger in PL/pgSQL so it updates the counter table on every insert."
**Related:** stored procedure (proc, sproc), Trigger, PostgreSQL (Postgres)
**Plain:** A programming language built into the PostgreSQL database for writing small programs that run inside the database itself.
**Simple:** Like a recipe card kept in the kitchen, so the cook can follow steps without calling the owner.

### polymorphic association
**Meaning:** A design where one table's foreign key can point to rows in several different parent tables, usually using a type column plus an ID column. It is convenient in ORMs but the database cannot enforce the reference.
**Usage:** "Comments use a polymorphic association, so commentable_type says whether the ID is a post or a photo."
**Related:** foreign key, ORM (object-relational mapper), referential integrity
**Plain:** One record can be linked to different kinds of things, with a note saying which kind. The database can't check the link is valid.
**Simple:** Like a sticky note saying "see item 12 (type: photo)": you need the type to know which drawer to open.

### psql (database command-line client)
**Meaning:** PostgreSQL's interactive terminal client for running SQL, inspecting schema with backslash commands like \d, and scripting. Other databases have equivalents such as mysql, sqlcmd and sqlite3.
**Usage:** "Open psql against the replica and run \d orders to see the indexes."
**Related:** PostgreSQL (Postgres), CLI (command-line interface), SQL (Structured Query Language)
**Plain:** A text-based tool where you type questions to the PostgreSQL database and see the answers right away.
**Simple:** Like texting the database directly instead of using an app with buttons.

### query builder
**Meaning:** A library that composes SQL programmatically through chained method calls, handling parameter binding and dialect differences without full ORM object mapping. Knex, jOOQ and Kysely are examples.
**Usage:** "We use a query builder for the dynamic filters, string concatenation was asking for SQL injection."
**Related:** ORM (object-relational mapper), prepared statement, SQL dialect
**Plain:** A coding tool that builds database questions piece by piece from code, so they are correct and safe instead of hand-written text.
**Simple:** Like building a sandwich order by ticking boxes instead of writing a free-form note to the cook.

### recursive CTE (WITH RECURSIVE)
**Meaning:** A common table expression that references itself, combining an anchor query with a recursive step until no new rows appear. It traverses hierarchies and graphs such as org charts, category trees and bill-of-materials.
**Usage:** "A recursive CTE walks the reporting chain from any employee up to the CEO."
**Related:** CTE (common table expression), hierarchical data in SQL (adjacency list, nested set, closure table), recursion (recursive function)
**Plain:** A database question that repeats itself step by step, each time going one level deeper, to explore tree-like data.
**Simple:** Like asking "who is your boss?" again and again until you reach the person with no boss.

### relational algebra
**Meaning:** The formal set of operators on relations, such as selection, projection, join, union, difference and rename, that underpins SQL semantics and query optimization. Optimizers rewrite queries using its equivalence rules.
**Usage:** "In relational algebra terms, push the selection below the join so fewer rows get joined."
**Related:** SQL (Structured Query Language), query planner (optimizer), join
**Plain:** The math behind database tables: a small set of operations like filtering, picking columns and combining tables that all queries are built from.
**Simple:** Like the four basic arithmetic operations from which every sum on a receipt is built.

### result set
**Meaning:** The rows and columns a query returns, often consumed by the client through a cursor or iterator. Its size and shape determine memory use and network transfer on the client side.
**Usage:** "The result set is two million rows, so stream it instead of loading it into a list."
**Related:** database cursor, Cursor pagination, SQL (Structured Query Language)
**Plain:** The table of answers the database sends back after you ask it a question.
**Simple:** Like the list of matching flights a booking site shows after you search.

### SQL dialect
**Meaning:** A vendor-specific variant of SQL, such as T-SQL, PL/SQL, PostgreSQL or MySQL syntax, that extends or deviates from the standard in functions, types, paging and procedural features. Dialects make queries less portable between databases.
**Usage:** "LIMIT works in our dialect but SQL Server wants TOP or OFFSET FETCH."
**Related:** SQL (Structured Query Language), query builder, ORM (object-relational mapper)
**Plain:** Each database product speaks its own slightly different version of the common database language, so the same command may need tweaks.
**Simple:** Like British and American English: mostly the same, but "lift" and "elevator" trip people up.

### SQL Server (T-SQL)
**Meaning:** Microsoft's relational database system, available on Windows, Linux and as managed cloud services. T-SQL (Transact-SQL) is its SQL dialect with procedural extensions for variables, control flow, error handling and stored procedures.
**Usage:** "The report query uses T-SQL's CROSS APPLY, so it won't run unchanged on Postgres."
**Related:** SQL dialect, stored procedure (proc, sproc), parameter sniffing
**Plain:** A popular business database from Microsoft. T-SQL is its version of the database language, with extra commands for writing logic.
**Simple:** Like a brand of filing system that comes with its own instruction language for clerks.

### temporal table (system-versioned table)
**Meaning:** A table where the database automatically keeps every previous version of each row with validity timestamps in a history table. Queries can then read data as of any past time with clauses like FOR SYSTEM_TIME AS OF.
**Usage:** "Make prices a temporal table so we can show exactly what the price was on the invoice date."
**Related:** audit log, slowly changing dimension, audit columns (created_at, updated_at)
**Plain:** A table that remembers every earlier version of each record, so you can look up what the data said at any moment in the past.
**Simple:** Like a document with full version history, letting you open it exactly as it was last Tuesday.

### temporary table
**Meaning:** A table that exists only for the current session or transaction and is dropped automatically afterwards, often stored apart from regular tables. It holds intermediate results during complex processing.
**Usage:** "Load the IDs into a temporary table and join on it instead of a 50,000-item IN list."
**Related:** CTE (common table expression), session, transaction
**Plain:** A short-lived table the database creates for one task or visit and throws away when you're done.
**Simple:** Like scrap paper for working out a sum, tossed in the bin once you have the answer.

### timestamp with time zone (timestamptz)
**Meaning:** A SQL type for points in time that are time-zone aware. In PostgreSQL, timestamptz stores the instant normalized to UTC and converts to the session's time zone on output, avoiding ambiguity of plain timestamps.
**Usage:** "Use timestamptz for created_at, plain timestamp lost an hour for every daylight saving change."
**Related:** UTC (Coordinated Universal Time), Time Zone Handling (Mobile), SQL data types (VARCHAR, TEXT, INTEGER, DECIMAL)
**Plain:** A way to store dates and times as an exact moment that takes the time zone into account, so 9 a.m. in Tokyo isn't confused with 9 a.m. in Paris.
**Simple:** Like a flight ticket showing departure in local time but tracking the exact moment worldwide.

### UUID primary key (UUIDv7)
**Meaning:** Using a 128-bit universally unique identifier as a table's primary key so IDs can be generated anywhere without coordination. Random UUIDv4 scatters index inserts; time-ordered UUIDv7 keeps them mostly sequential and index-friendly.
**Usage:** "Switch new tables to UUIDv7 keys, the random v4 inserts were fragmenting the primary key index."
**Related:** surrogate key, auto-increment column (identity column, sequence, SERIAL), B-tree index
**Plain:** Giving each record a very long, practically unique code as its ID, which any computer can create without checking with others.
**Simple:** Like stamping parcels with a code made from the time and random letters, so no two depots ever clash.

### database schema (namespace, search_path)
**Meaning:** In PostgreSQL and SQL Server, a named group of tables inside a database, such as public or billing. PostgreSQL's search_path decides which one is used when no name is given. In MySQL, schema is simply another word for database.
**Usage:** "It created the table in public because the search_path wasn't set."
**Related:** schema, multi-tenancy, database role, namespace
**Plain:** A named folder for tables within a database.
**Simple:** Two people called Anna in different departments: you need the department to know which one.

### system catalog (information_schema)
**Meaning:** The built-in tables and views in which a database describes itself: its tables, columns, indexes and rights. information_schema is the standardised view of this; pg_catalog is PostgreSQL's own, more detailed version.
**Usage:** "Query information_schema to find every column named email."
**Related:** schema, database client, schema diff, column
**Plain:** The database's own list of everything it contains.
**Simple:** The table of contents that the book updates itself.

### database extension (CREATE EXTENSION)
**Meaning:** An add-on package that gives a database new types, functions or index methods, such as PostGIS or pgvector for PostgreSQL. Hosted services allow only certain extensions, and they need their own updates.
**Usage:** "Check that the managed service supports the extension before we rely on it."
**Related:** PostgreSQL, pgvector, PostGIS and spatial index
**Plain:** An add-on that teaches a database new abilities.
**Simple:** A new blade for the food processor.

### PostGIS and spatial index
**Meaning:** PostGIS extends PostgreSQL with geographic types and functions such as distance and contains. A spatial index, usually a GiST index over bounding boxes, finds nearby objects without checking each one.
**Usage:** "Use ST_DWithin so the spatial index is used, not a distance calculation for every shop."
**Related:** GiST index, database extension
**Plain:** It lets a database answer questions such as what is near this place.
**Simple:** Looking at one square of the city map instead of measuring to every address.

### exclusion constraint (range types)
**Meaning:** A PostgreSQL constraint that forbids two rows from conflicting by a given comparison, typically overlapping time ranges for the same room. It prevents double bookings in the database itself, even with simultaneous requests.
**Usage:** "Put an exclusion constraint on room and time range, the check in the app has a race."
**Related:** unique constraint, GiST index, check constraint, lost update
**Plain:** A rule in the database that makes overlapping bookings impossible.
**Simple:** A single key per hotel room: whoever has it blocks everyone else for those nights.

### deferrable constraint
**Meaning:** A constraint that can be checked at commit instead of after each statement. It allows temporary violations within a transaction, for example two rows that reference each other or swapping two unique positions.
**Usage:** "Make the position constraint deferrable so we can swap two items in one transaction."
**Related:** constraint, foreign key, transaction, commit
**Plain:** The rule is checked only at the end, not after every little step.
**Simple:** While you swap two chairs, one spot is briefly empty. It only counts once you are done.

### tablespace
**Meaning:** A named storage location where a database keeps the files of certain tables or indexes. It was often used to spread load over disks; with cloud storage it is needed less, and losing one can make the whole database unusable.
**Usage:** "The archive partitions are in a tablespace on the slower disk."
**Related:** partitioning, tiered storage, page, restore
**Plain:** A chosen place on disk for part of the database.
**Simple:** Winter clothes in the cellar, everyday ones in the wardrobe.

### unlogged table
**Meaning:** A PostgreSQL table whose changes are not written to the write-ahead log, which makes writes faster. After a crash it is emptied, and it is not replicated, so it only suits data that can be rebuilt.
**Usage:** "Make the import staging table unlogged, if it crashes we just load it again."
**Related:** WAL, temporary table, staging area, crash recovery
**Plain:** A faster table that is lost if the database crashes.
**Simple:** Writing in sand: quick, but gone after the first wave.

### files in the database (BLOB storage)
**Meaning:** Storing images or documents as binary values in a table. Backups and permissions stay in one place, but the database, its cache and backups grow quickly. Usually files go to object storage and the table keeps only the key.
**Usage:** "Move the PDFs to object storage, 80 percent of our backup is BLOBs."
**Related:** object storage, TOAST, presigned URL, backup
**Plain:** Saving whole files inside the database, which quickly makes it heavy.
**Simple:** Keeping your bicycle in the filing cabinet instead of a note saying where it stands.

### candidate key
**Meaning:** A column or minimal set of columns whose values uniquely identify each row, with nothing removable. A table can have several, such as an ID and an email. One becomes the primary key, and the others are usually enforced as unique.
**Usage:** "Email is a candidate key too, so put a unique constraint on it."
**Related:** primary key, super key, unique constraint, natural key
**Plain:** Any detail or smallest combination of details that could serve as a record's unique identifier.
**Simple:** A car can be told apart by its plate or by its chassis number. Either could be the official one.

### super key
**Meaning:** Any set of columns that uniquely identifies rows, even if some of them are unnecessary. A candidate key is a super key from which no column can be removed without losing uniqueness.
**Usage:** "ID plus name is a super key, but the name adds nothing, ID alone is enough."
**Related:** candidate key, primary key, functional dependency, normalization
**Plain:** A combination of details that singles out one record, possibly with more detail than needed.
**Simple:** A seat number already identifies your seat. Seat number plus your hat color still does, with a useless extra.

### lookup table (code table)
**Meaning:** A small, rarely changing table of allowed values, such as countries or order statuses, referenced by foreign keys. It keeps spellings consistent and lets labels or extra attributes change in one place.
**Usage:** "Make status a lookup table so we can add new ones without altering the column type."
**Related:** foreign key, enum type, reference data, referential integrity
**Plain:** A short official list of permitted choices that other records point to.
**Simple:** A paint shop's color chart: orders name a number from the chart instead of describing the shade.

### parent and child table
**Meaning:** The two sides of a foreign key relationship. The parent holds the referenced key, such as customers, and the child holds rows pointing to it, such as orders. Deleting or changing a parent is restricted or cascaded according to the constraint.
**Usage:** "Insert into the parent table first, or the child rows fail the foreign key check."
**Related:** foreign key, referential integrity, cascading delete, one-to-many relationship
**Plain:** One table holds the main records, and another holds records that belong to them.
**Simple:** A folder for each patient and visit notes inside it. A note needs a folder to go into.

### orphaned row
**Meaning:** A child row that refers to a parent that no longer exists, usually because there was no foreign key, checks were disabled or data was imported carelessly. Such rows distort counts and vanish from inner joins.
**Usage:** "The totals don't match because there are orphaned rows in order_items."
**Related:** referential integrity, foreign key, left join, data quality check
**Plain:** A record that belongs to something which has been deleted.
**Simple:** A luggage tag pointing to a passenger who is on no list.

### self-referencing foreign key (parent_id)
**Meaning:** A foreign key pointing to the primary key of the same table, often called parent_id, used for hierarchies such as categories, comment threads or managers. Recursive queries walk the tree, and cycles need to be prevented separately.
**Usage:** "Categories have a parent_id, so fetch the whole branch with a recursive CTE."
**Related:** recursive CTE, adjacency list, tree structure, foreign key
**Plain:** A record points to another record in the same list as its parent.
**Simple:** A staff list where each line names the boss, who is also on the list.

### optional vs mandatory relationship (nullable foreign key)
**Meaning:** Whether a row must be linked to another. A NOT NULL foreign key makes the parent mandatory, while a nullable one allows rows without it. Optional links usually need outer joins so unlinked rows aren't lost.
**Usage:** "assigned_to stays nullable, a ticket can exist before anyone picks it up."
**Related:** foreign key, NOT NULL constraint, left join, cardinality
**Plain:** Some records must belong to another record, others may stand on their own.
**Simple:** Every ticket needs a show, but a ticket may exist without a reserved seat.

### entity
**Meaning:** A distinct thing the data model records, such as a customer, order or product, with its own identity and attributes. In a relational design an entity type usually becomes a table and each occurrence a row.
**Usage:** "Is an address its own entity here, or just columns on the customer?"
**Related:** attribute, entity-relationship diagram, primary key, relationship
**Plain:** Something the system needs to keep information about.
**Simple:** In a school's records, each pupil, class and teacher is something that gets its own card.

### weak entity (identifying relationship)
**Meaning:** An entity that can't be identified by its own attributes and depends on an owner, such as line number 2 of a particular order. Its primary key includes the owner's key, and it is normally deleted with the owner.
**Usage:** "Order lines are a weak entity, key them by order_id and line number."
**Related:** composite key, foreign key, cascading delete, entity-relationship diagram
**Plain:** A record that only makes sense as part of another one.
**Simple:** Room 12 means nothing until you know which hotel.

### crow's foot notation
**Meaning:** A style of entity-relationship diagram where symbols at the ends of lines show how many rows can take part: a bar for one, a circle for zero and a three-pronged foot for many.
**Usage:** "The crow's foot is on the orders side, so one customer has many orders."
**Related:** entity-relationship diagram, cardinality, one-to-many relationship, data modeling
**Plain:** A drawing convention that shows at a glance whether something links to one or many others.
**Simple:** The line between parent and children splits into three little toes on the children's end.

### conceptual, logical and physical data model
**Meaning:** Three levels of design. The conceptual model names the main things and their relationships, the logical model adds attributes and keys without tying to a product, and the physical model defines actual tables, types, indexes and storage choices.
**Usage:** "We're still on the conceptual model, don't argue about column types yet."
**Related:** data modeling, entity-relationship diagram, schema, normalization
**Plain:** Planning goes from a rough idea, to a detailed structure, to what is really built in a chosen database.
**Simple:** A house starts as a sketch of rooms, becomes a measured plan, then a construction drawing with materials.

### data redundancy
**Meaning:** Storing the same fact in more than one place, such as a customer's address on every order row. Copies can disagree after partial updates. Some redundancy is deliberate for speed or history and then needs a way to stay correct.
**Usage:** "That redundancy is intentional, the invoice must keep the address as it was."
**Related:** normalization, denormalization, update anomaly, single source of truth
**Plain:** The same piece of information is saved several times and the copies might not match.
**Simple:** A birthday written in three calendars. Correct one and forget two, and now you have two dates.

### update anomaly (insert anomaly, delete anomaly)
**Meaning:** Problems from badly structured redundant tables. Updating a fact in only some rows leaves contradictions, some facts can't be inserted without unrelated ones, and deleting a row can erase the only record of something else. Normalization addresses them.
**Usage:** "Deleting the last order wipes the product's price, classic delete anomaly."
**Related:** normalization, data redundancy, functional dependency, third normal form
**Plain:** Mixing different facts in one table causes mistakes when adding, changing or removing records.
**Simple:** If a club's meeting room is only noted on member cards, removing the last member loses where the club meets.

### data integrity
**Meaning:** The property that stored data is accurate, consistent and complete according to its rules. The database enforces it with types, constraints, keys and transactions, which is safer than relying on every application to check.
**Usage:** "Enforce it with a constraint, application checks alone won't protect data integrity."
**Related:** constraint, referential integrity, transaction, data quality check
**Plain:** The information can be trusted because rules stop wrong or contradictory entries.
**Simple:** A form that refuses a birth date in the future or a booking for a room that doesn't exist.

### OLTP (online transaction processing)
**Meaning:** The workload of running an application: many short reads and writes touching few rows, such as placing an order, with many concurrent users and a need for transactions and low latency. Row stores with indexes suit it.
**Usage:** "This is our OLTP database, send the heavy analytics somewhere else."
**Related:** OLAP, transaction, row store, latency
**Plain:** The everyday quick lookups and changes an app makes while people use it.
**Simple:** A cashier ringing up one customer after another, each sale small and fast.

### OLAP (online analytical processing)
**Meaning:** The workload of analyzing data: queries that scan and summarize very many rows across dimensions such as time, region or product. Columnar storage, precomputed summaries and parallel execution suit it.
**Usage:** "That's an OLAP query, scanning two years of sales has no place on the checkout database."
**Related:** OLTP, data warehouse, columnar storage, aggregation
**Plain:** Crunching large amounts of history to answer questions about trends and totals.
**Simple:** The manager going through all of last year's receipts to see what sold best each month.

### VARCHAR vs TEXT
**Meaning:** VARCHAR(n) stores variable-length strings up to a declared limit, while TEXT holds long strings without one you declare. Behavior differs: in PostgreSQL they perform alike, whereas MySQL and SQL Server treat large text types differently for storage or indexing.
**Usage:** "In Postgres VARCHAR vs TEXT isn't about speed, add a length check only if the rule is real."
**Related:** CHAR, character set, CHECK constraint, data type
**Plain:** Two ways to store words: one with a maximum length, one for open-ended writing.
**Simple:** A form box for twenty letters compared with a blank page for comments.

### CHAR (fixed-length string)
**Meaning:** A string type with a declared length in which shorter values are padded with spaces, with comparison and retrieval rules for those spaces differing between databases. It suits codes that always have the same size, such as two-letter country codes.
**Usage:** "Use CHAR(2) for the country code, but don't use CHAR for names."
**Related:** VARCHAR, collation, lookup table, data type
**Plain:** A text field of a set width, filled up with blanks if the entry is shorter.
**Simple:** A form with a fixed number of little boxes, where unused boxes stay empty but are still there.

### DECIMAL vs FLOAT (storing money)
**Meaning:** DECIMAL (or NUMERIC) stores decimal numbers exactly to a chosen precision. FLOAT stores binary approximations, so values like 0.1 carry tiny errors that add up. Money belongs in DECIMAL or in whole minor units such as cents.
**Usage:** "The totals are off by a cent because prices are stored as FLOAT."
**Related:** NUMERIC, rounding error, floating point, data type
**Plain:** One number type keeps decimal amounts exactly, the other only very nearly, which is bad for money.
**Simple:** Writing down 0.10 exactly, versus measuring it with a ruler that is always off by a hair.

### BIGINT vs INT
**Meaning:** INT is usually a 32-bit whole number, reaching about 2.1 billion when signed. BIGINT is 64-bit and far larger, at twice the space. Fast-growing keys should start as BIGINT, since changing the type later on a big table is disruptive.
**Usage:** "The events ID is an INT and we're at 1.9 billion, plan the BIGINT migration now."
**Related:** integer overflow, primary key, sequence, changing a column type
**Plain:** Two sizes of whole number. The smaller one can run out when there are billions of records.
**Simple:** A car's mileage counter with too few digits rolls over. A longer one lasts practically forever.

### BOOLEAN (BIT, TINYINT)
**Meaning:** A true-or-false column type. PostgreSQL has a real BOOLEAN, SQL Server uses BIT, and MySQL treats BOOLEAN as TINYINT(1), which also accepts other numbers. A nullable one has a third state, unknown.
**Usage:** "Make is_verified NOT NULL with a default, a NULL boolean causes confusing filters."
**Related:** NULL, three-valued logic, CHECK constraint, default value
**Plain:** A field for yes or no, stored a bit differently depending on the database.
**Simple:** A light switch is on or off, unless nobody has recorded which, and that is the third case.

### DATE, TIME and TIMESTAMP
**Meaning:** DATE holds a calendar day, TIME a clock time and TIMESTAMP both together. Time zone behavior differs by database: PostgreSQL's timestamptz stores an exact moment and shows it in the session's zone, while plain timestamp carries no zone.
**Usage:** "Use DATE for birthdays and timestamptz for when the order was placed."
**Related:** timestamptz, UTC storage, interval, data type
**Plain:** Separate field types for a day on the calendar, a time on the clock, or a precise moment.
**Simple:** A birthday is just a day, the lunch bell is just a time, a rocket launch needs both and a place.

### UTC storage (store times in UTC)
**Meaning:** Saving event moments in Coordinated Universal Time and converting to the user's zone only for display, which avoids ambiguity from daylight saving. Future local appointments should also keep the named time zone, since zone rules can change.
**Usage:** "Store it in UTC and convert in the frontend, otherwise sorting breaks around the clock change."
**Related:** timestamptz, time zone, daylight saving time, ISO 8601
**Plain:** UTC is a worldwide reference time. Saving in it and converting later keeps moments from getting mixed up.
**Simple:** An airline schedules by one shared clock and prints local times on your ticket.

### array column
**Meaning:** A column holding an ordered list of values of one type in a single row, supported by PostgreSQL among others. It is handy for small lists such as tags, but elements can't have foreign keys, and querying them needs special operators and indexes.
**Usage:** "An array column is fine for tags, but use a join table if we need to reference them."
**Related:** junction table, normalization, GIN index, JSON column
**Plain:** One field that holds a short list instead of a single value.
**Simple:** One line on a contact card listing several nicknames.

### BYTEA and VARBINARY (binary column)
**Meaning:** Column types for raw bytes, such as hashes, encrypted values or small files: BYTEA in PostgreSQL, VARBINARY in MySQL and SQL Server, plus BLOB types in MySQL. No character encoding applies, and large files often belong in object storage instead.
**Usage:** "Store the SHA-256 as BYTEA, not as a hex string."
**Related:** BLOB, object storage, character encoding, column-level encryption
**Plain:** A field for raw computer data that isn't meant to be read as text.
**Simple:** A sealed parcel is stored exactly as handed in, without anyone trying to read it.

### UUIDv4 vs sequential ID
**Meaning:** A UUIDv4 is random and can be created anywhere, but spreads inserts across the index and takes more space. Sequential IDs are compact and local but reveal volume and are easy to guess. Time-ordered UUIDv7 is a common middle way.
**Usage:** "Random or not, check permissions, an unguessable ID isn't access control."
**Related:** UUID, UUIDv7, index locality, public ID vs internal ID
**Plain:** A choice between random long identifiers and simple counting numbers, each with tradeoffs.
**Simple:** Raffle tickets numbered in order tell you how many were sold. Random codes don't, but are harder to file.

### sequence gaps
**Meaning:** Missing numbers in an auto-generated ID series, caused by rolled back transactions, failed inserts, cached values or restarts. Sequences promise uniqueness, not continuity. Documents that legally need unbroken numbering require a separate, serialized mechanism.
**Usage:** "ID 41 never existed, that's just a sequence gap from a rollback."
**Related:** sequence, auto-increment, rollback, surrogate key
**Plain:** Skipped numbers in automatic IDs are normal and don't mean data was lost.
**Simple:** Someone takes a ticket at the counter and leaves. Their number is never served or reissued.

### public ID vs internal ID (slug, hashid)
**Meaning:** Using a separate identifier in URLs and APIs, such as a random token or readable slug, while joins use the compact internal key. It hides record counts. Reversible encodings such as hashids only obscure, and permissions must still be checked.
**Usage:** "Expose the public ID in the URL and keep the bigint inside the database."
**Related:** surrogate key, slug, UUID, IDOR
**Plain:** Outsiders see one label for a record, while the system uses its own number behind the scenes.
**Simple:** A coat check hands you a token and keeps its own rack number to itself.

### naming convention (snake_case tables, plural tables)
**Meaning:** An agreed pattern for database names, such as snake_case, singular or plural tables and consistent names for keys and indexes. Lowercase names without spaces avoid quoting problems. Consistency matters more than which style is chosen.
**Usage:** "Our naming convention is plural tables and customer_id for the foreign key, stick to it."
**Related:** schema, identifier quoting, linter, database as code
**Plain:** Shared rules for naming tables and fields, so everyone can guess the names correctly.
**Simple:** Labeling every storage box the same way, so nobody has to open three to find the cables.

### nullable column
**Meaning:** A column that is allowed to hold NULL, meaning no value. Queries must handle it separately, because comparisons with NULL are neither true nor false and aggregates such as COUNT(column) skip it.
**Usage:** "Shipped_at is a nullable column, so that filter silently drops every order that hasn't shipped."
**Related:** NULL, NOT NULL constraint, three-valued logic, COALESCE
**Plain:** A field in a table that may be left empty. Whoever searches the data has to think about the empty ones too.
**Simple:** On a sign-up form the middle name box can stay blank, so a search for certain middle names never finds people who left it empty.

### magic value (sentinel value)
**Meaning:** An ordinary-looking value such as -1, 0 or 9999-12-31 stored to mean something special like "unknown" or "never". The database treats it as real data, so it can distort sums, averages and range filters.
**Usage:** "Someone stored -1 for unknown age, and now the average age looks far too low."
**Related:** NULL, check constraint, data cleaning, nullable column
**Plain:** A made-up value that secretly means something else. People and reports that don't know the secret count it as a normal value.
**Simple:** A guest list writes age 999 for "didn't say", and suddenly the average party guest is a hundred years old.

### status column (state column)
**Meaning:** A column that records where a row stands in a process, such as pending, paid or shipped. Code filters on it to find work, and constraints can restrict it to the allowed values.
**Usage:** "Add a check constraint on the status column so nobody can write 'shiped' with a typo."
**Related:** enum type, check constraint, partial index, state machine
**Plain:** A field that says how far along a record is, for example whether an order is still waiting or already sent.
**Simple:** The tracking line on a parcel reads ordered, packed, on the way or delivered, and only one applies at a time.

### wide table vs narrow table
**Meaning:** A wide table has many columns per row, while a narrow one has few columns and often many more rows. Wide tables avoid joins for reporting, and narrow ones are easier to change and cheaper to update in row stores.
**Usage:** "Instead of sixty sensor columns, make it a narrow table with sensor, time and value."
**Related:** normalization, denormalization, column store, entity-attribute-value
**Plain:** Data can be laid out sideways with lots of fields per entry, or downwards as many short entries.
**Simple:** A school can keep one long row per pupil with every subject, or a short line for each single grade.

### god table
**Meaning:** A table that has grown to hold many unrelated concerns, with dozens or hundreds of columns, most of them empty for any given row. Nearly every feature touches it, which causes lock contention, risky migrations and unclear ownership.
**Usage:** "The users table is a god table now, billing settings and login tokens and newsletter flags all in one."
**Related:** normalization, wide table, god object, technical debt
**Plain:** One giant table where everything got dumped. It becomes hard to understand and risky to change.
**Simple:** A single kitchen drawer holds cutlery, batteries, old receipts and keys, so every search means digging through all of it.

### event table (append-only log table)
**Meaning:** A table that gets a new row for each thing that happens and is rarely updated. Current state is derived from the rows, and the table usually grows fast, so it is often partitioned by time.
**Usage:** "Don't overwrite the balance, insert a row into the event table and sum it up."
**Related:** event sourcing, partitioning, ledger, materialized view
**Plain:** A table that keeps a running diary of what happened instead of only the latest result.
**Simple:** A bank statement lists every payment in and out, and the balance follows from adding them up.

### history table (audit table, shadow copy)
**Meaning:** A table that stores earlier versions of rows from another table, usually filled by triggers or by temporal table features. It answers who changed what, and what a record looked like at a past time.
**Usage:** "Check the history table to see who lowered that price on Friday."
**Related:** temporal table, trigger, audit log, slowly changing dimension
**Plain:** A second table that keeps the old versions of records, so past values aren't lost when something changes.
**Simple:** A wiki page lets you open yesterday's version and see which line someone changed.

### user-defined type (composite type)
**Meaning:** A data type you create in the database, such as a composite type that groups several fields like amount and currency. Columns, variables and function parameters can then use it as one unit.
**Usage:** "We made a composite type for addresses, but querying single fields got awkward, so we split it again."
**Related:** domain type, enum type, data type, check constraint
**Plain:** A new kind of field you define yourself, often bundling several small pieces that belong together.
**Simple:** A "price" that always carries both the number and the currency, so nobody can store one without a place for the other.

### event scheduler (database job)
**Meaning:** A facility that runs SQL or procedures at set times from inside the database, such as MySQL's Event Scheduler, SQL Server Agent jobs or the pg_cron extension. Common uses are purging old rows and refreshing summaries.
**Usage:** "A nightly database job deletes expired sessions, so check it if the table keeps growing."
**Related:** cron, stored procedure, materialized view, data retention
**Plain:** A timer inside the database that carries out chores by itself, for example every night.
**Simple:** A sprinkler set for 3 a.m. waters the garden whether or not anyone is awake.

### declarative language
**Meaning:** A language where you state which result you want and leave the steps to the system. In SQL the query optimizer picks indexes, join order and algorithms, so the same query can run differently as data changes.
**Usage:** "SQL is declarative, so you don't tell it to use a loop, you describe the rows you want."
**Related:** SQL, query optimizer, execution plan, relational algebra
**Plain:** You say what you want to get, not how to get it. The database works out the method.
**Simple:** You tell a taxi driver the address, and the driver decides which streets to take.

### set vs bag semantics
**Meaning:** Set semantics allows each row only once, while bag (multiset) semantics keeps duplicates. SQL tables and queries follow bag semantics by default, and DISTINCT or UNION (without ALL) removes the repeats.
**Usage:** "SQL uses bag semantics, so the join gave you that customer twice until you add DISTINCT or fix the join."
**Related:** DISTINCT, UNION ALL, relational algebra, primary key
**Plain:** The question is whether the same line may show up more than once. SQL normally allows it.
**Simple:** A stamp album keeps one of each design, while a coin jar happily holds many identical coins.

### primary key vs unique key
**Meaning:** A primary key is the table's one chosen row identifier and cannot be NULL. A table can have several unique constraints, which also forbid duplicates but usually allow NULLs. Foreign keys may point to either.
**Usage:** "Keep the numeric ID as primary key and put a unique key on email."
**Related:** candidate key, foreign key, unique constraint, surrogate key
**Plain:** One field is the official ID of each record. Other fields can also be marked "no two alike".
**Simple:** A pupil has one official student number, and their school email address must also belong to nobody else.

### SQLite type affinity (flexible typing)
**Meaning:** In ordinary SQLite tables a column's declared type is only a preference, called affinity. SQLite tries to convert values to it but may store text in an integer column. Tables declared STRICT reject mismatched types.
**Usage:** "SQLite let 'abc' into the age column, that's type affinity, so make the table STRICT."
**Related:** STRICT table, data type, check constraint, type coercion
**Plain:** SQLite is relaxed about what goes into a field. A number field may still accept a word unless you ask for strict rules.
**Simple:** A box labeled "spoons" that takes a fork anyway, unless you fit a lid with a spoon-shaped slot.

### row-level security (RLS)
**Meaning:** Policies stored in the database that decide which rows each role or session may read or change. The database applies them to every query, so a forgotten WHERE in application code doesn't expose other users' rows.
**Usage:** "With row-level security on, a tenant can't see another tenant's invoices even if our query forgets the filter."
**Related:** multitenancy, role, policy, least privilege
**Plain:** The database itself checks who is asking and only shows the lines that person is allowed to see.
**Simple:** In an apartment building your key opens your own mailbox only, even though all the boxes hang side by side.
