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
