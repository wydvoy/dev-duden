# Relational Core

Terminology of the relational model: structure, keys, constraints, normalization, joins, derived objects and the ACID guarantees SQL databases are built on.

---

### relation (table)
**Meaning:** A set of tuples sharing the same named attributes; the mathematical structure SQL exposes as a table.
**Usage:** "Every order is one tuple in the orders relation."
**Related:** tuple, attribute, schema

### tuple (row, record)
**Meaning:** One member of a relation: a single ordered set of attribute values, seen in SQL as a row.
**Usage:** "The trigger fires once per inserted tuple."
**Related:** relation, attribute, primary key

### attribute (column, field)
**Meaning:** A named, typed component of a relation whose value is drawn from a defined domain.
**Usage:** "Add a nullable updated_at attribute to the table."
**Related:** relation, domain, schema

### schema
**Meaning:** The declared structure of a database: its relations, attributes, types, keys, constraints and ownership boundaries. Also used for a named namespace that groups objects.
**Usage:** "The new schema drops the legacy columns and adds a NOT NULL constraint."
**Related:** DDL, relation, namespace

### primary key (PK)
**Meaning:** The attribute or attribute set that uniquely identifies each tuple in a relation and cannot be null.
**Usage:** "The primary key is a UUID so we can generate it before the insert."
**Related:** unique constraint, surrogate key, foreign key

### surrogate key
**Meaning:** A system-generated identifier with no business meaning, typically an auto-increment integer or UUID, used as the primary key.
**Usage:** "Join on the surrogate key, never on the email column."
**Related:** natural key, primary key

### natural key
**Meaning:** A key composed of attributes that already exist in the domain data, such as an ISBN or tax identifier.
**Usage:** "The natural key is the country plus the document number."
**Related:** surrogate key, composite key, unique constraint

### composite key
**Meaning:** A key made of two or more attributes that together identify a tuple or enforce uniqueness.
**Usage:** "The primary key is composite on (tenant_id, user_id)."
**Related:** primary key, natural key, composite index

### foreign key (FK)
**Meaning:** A constraint stating that an attribute's values must exist in a referenced key of another relation, or be null.
**Usage:** "Add a foreign key from order_items.order_id to orders.id."
**Related:** referential integrity, cascading delete, referential action

### referential integrity
**Meaning:** The guarantee that every foreign key value matches an existing key in the referenced relation, enforced across inserts, updates and deletes.
**Usage:** "Referential integrity broke when the cleanup job deleted parent rows first."
**Related:** foreign key, referential action, constraint

### unique constraint
**Meaning:** A constraint forbidding duplicate values (or duplicate combinations) in one or more attributes, enforced with a unique index.
**Usage:** "A unique constraint on (tenant_id, slug) stops duplicate pages."
**Related:** primary key, unique index, constraint

### check constraint
**Meaning:** A boolean expression that every tuple must satisfy on write, such as a range or a format rule.
**Usage:** "The check constraint rejects any price below zero."
**Related:** not-null constraint, constraint, trigger

### not-null constraint (NOT NULL)
**Meaning:** A constraint requiring that an attribute never holds a null value on any stored tuple.
**Usage:** "Retrofitting NOT NULL needs a backfill first."
**Related:** check constraint, default value, constraint

### default value
**Meaning:** The value an attribute receives when an insert omits it; evaluated per insert, never applied to existing rows.
**Usage:** "The default value of created_at is now() at insert time."
**Related:** not-null constraint, trigger, constraint

### constraint
**Meaning:** A declarative rule the database enforces on all writes, covering nulls, uniqueness, referential integrity and checks. Named so violations can be identified.
**Usage:** "The insert failed on a constraint called orders_total_non_negative."
**Related:** check constraint, unique constraint, foreign key

### normalization
**Meaning:** The systematic removal of redundancy by splitting data into relations according to normal forms, so each fact is stored once.
**Usage:** "Normalization got us to 3NF, but the report still reads three tables."
**Related:** first normal form, denormalization, functional dependency

### first normal form (1NF)
**Meaning:** The condition that every attribute holds only atomic values, with no repeating groups or nested collections inside a column.
**Usage:** "Storing a comma-separated tag list in a column violates 1NF."
**Related:** normalization, second normal form

### second normal form (2NF)
**Meaning:** The condition that a relation is in 1NF and every non-key attribute depends on the whole primary key, not part of a composite key.
**Usage:** "The product name only depended on product_id, so that table was not in 2NF."
**Related:** first normal form, third normal form, functional dependency

### third normal form (3NF)
**Meaning:** The condition that a relation is in 2NF and no non-key attribute depends on another non-key attribute.
**Usage:** "The design is in 3NF: the address is stored once and referenced."
**Related:** second normal form, Boyce-Codd normal form, denormalization

### Boyce-Codd normal form (BCNF)
**Meaning:** The stricter normal form in which every determinant of a functional dependency is a candidate key.
**Usage:** "That table is in 3NF but not BCNF because the room-to-building dependency has a non-candidate determinant."
**Related:** third normal form, functional dependency, candidate key

### functional dependency
**Meaning:** A rule that the value of one attribute set always determines the value of another, e.g. an employee number determining an employee name.
**Usage:** "The functional dependency zip_code to city makes this table non-normalized."
**Related:** normalization, Boyce-Codd normal form, denormalization

### denormalization
**Meaning:** The deliberate introduction of redundancy, such as duplicated columns or precomputed aggregates, to avoid expensive joins on read paths.
**Usage:** "Denormalization added a status column to the orders table for fast filtering."
**Related:** normalization, materialized view, aggregate

### join
**Meaning:** An operation combining tuples from two relations on a matching condition, producing one result set.
**Usage:** "The join is on account_id and needs an index on both sides."
**Related:** inner join, left outer join, join order

### inner join (INNER JOIN)
**Meaning:** A join returning only the tuples that match on both sides of the condition.
**Usage:** "Use an inner join, the orphan months we wanted dropped anyway."
**Related:** left outer join, semi-join, join

### left outer join (LEFT JOIN, LEFT OUTER JOIN)
**Meaning:** A join keeping every tuple from the left relation and filling the right side with nulls where no match exists.
**Usage:** "Left join the invoices so customers with zero orders still appear."
**Related:** inner join, full outer join, anti-join

### full outer join (FULL JOIN, FULL OUTER JOIN)
**Meaning:** A join preserving unmatched tuples from both sides, filling the missing side with nulls.
**Usage:** "A full join shows mismatches in both directions between the two staging tables."
**Related:** left outer join, inner join

### cross join (CARTESIAN PRODUCT)
**Meaning:** A join without a matching condition that returns every pair of tuples from both relations.
**Usage:** "A missing join predicate turned a cross join into a million-row result."
**Related:** join, inner join

### self join
**Meaning:** A join of a relation with itself, usually with aliases, to compare or connect rows within the same table.
**Usage:** "The employee-to-manager table uses a self join on manager_id."
**Related:** join, inner join

### natural join (NATURAL JOIN)
**Meaning:** A join that automatically matches on all columns sharing a name in both relations; convenient but fragile when schemas change.
**Usage:** "Avoid the natural join, one added column silently changes the match."
**Related:** join, inner join

### anti-join
**Meaning:** A join returning rows from one side that have no matching row on the other, usually written as NOT EXISTS or NOT IN.
**Usage:** "We replaced the NOT IN anti-join with a NOT EXISTS to avoid null surprises."
**Related:** semi-join, left outer join, EXISTS subquery

### semi-join
**Meaning:** A join returning each distinct row from one side that has at least one match on the other, without duplicating it.
**Usage:** "The planner turned the IN into a semi-join on the index."
**Related:** anti-join, inner join, EXISTS subquery

### join table (junction table, bridge table)
**Meaning:** A relation that resolves a many-to-many relationship by holding foreign keys to both sides, often with its own attributes.
**Usage:** "A join table between students and courses holds the enrollment date."
**Related:** foreign key, composite key, relation

### view
**Meaning:** A named query stored in the database that behaves like a virtual table, evaluated each time it is referenced.
**Usage:** "Wrap the join in a view so every service reads the same definition."
**Related:** materialized view, updatable view, schema

### materialized view
**Meaning:** A view whose result is physically stored and refreshed, trading staleness for read speed.
**Usage:** "The dashboard reads a materialized view refreshed every minute."
**Related:** view, denormalization, refresh

### updatable view
**Meaning:** A view simple enough that inserts, updates and deletes through it map back to a single underlying relation.
**Usage:** "A join view is not updatable unless the rules allow it."
**Related:** view, trigger, stored procedure

### stored procedure (proc, sproc)
**Meaning:** A named program stored in the database and executed server-side, typically grouping several statements under one call.
**Usage:** "The import job calls a stored procedure that upserts and logs in one round trip."
**Related:** stored function, trigger, DDL

### stored function
**Meaning:** A stored, reusable computation returning a value, callable inside queries and expressions.
**Usage:** "The tax function is used in three reports, so it lives in the database."
**Related:** stored procedure, expression index, trigger

### trigger (trigger function)
**Meaning:** A routine defined to run automatically before or after inserts, updates or deletes on a relation, often to maintain derived data or audit rows.
**Usage:** "The trigger stamps updated_at on every update."
**Related:** stored procedure, default value, check constraint

### cascading delete (ON DELETE CASCADE)
**Meaning:** A referential action that automatically deletes dependent rows when the referenced parent row is deleted.
**Usage:** "Enable ON DELETE CASCADE on comments so deleting a post removes its replies."
**Related:** foreign key, referential action, referential integrity

### referential action
**Meaning:** The statement of what happens on parent update or delete: RESTRICT, NO ACTION, CASCADE, SET NULL or SET DEFAULT.
**Usage:** "The referential action is SET NULL so we keep the audit row."
**Related:** foreign key, cascading delete, referential integrity

### ACID
**Meaning:** The four properties that define a reliable transaction: atomicity, consistency, isolation and durability.
**Usage:** "The transfer needs ACID: the debit and the credit either both land or neither does."
**Related:** atomicity, isolation, durability

### atomicity
**Meaning:** The guarantee that a transaction is all-or-nothing, so a failure leaves no partial effect.
**Usage:** "Atomicity caught the crash halfway through the order insert."
**Related:** transaction, rollback, durability

### consistency
**Meaning:** The guarantee that a transaction takes the database from one valid state to another, never breaking declared constraints.
**Usage:** "Consistency check passed because the check constraint held inside the transaction."
**Related:** constraint, check constraint, atomicity

### isolation
**Meaning:** The guarantee that concurrent transactions do not observe each other's uncommitted or partially applied work; its strength is chosen per isolation level.
**Usage:** "Isolation is what stopped the report from seeing the in-flight refund."
**Related:** isolation level, MVCC, serializable

### durability
**Meaning:** The guarantee that a committed transaction survives a crash, usually by flushing its log record to stable storage.
**Usage:** "Durability depends on fsync actually completing before we acknowledge the commit."
**Related:** atomicity, write-ahead log, commit

### DDL (Data Definition Language)
**Meaning:** The SQL statements that define or alter structure: CREATE, ALTER, DROP, TRUNCATE and index definitions.
**Usage:** "DDL migrations run before the app starts."
**Related:** DML, schema migration, schema

### DML (Data Manipulation Language)
**Meaning:** The SQL statements that read or change data: SELECT, INSERT, UPDATE, DELETE and MERGE.
**Usage:** "The DML touches ten million rows, so it runs in batches."
**Related:** DDL, backfill, transaction

### DCL (Data Control Language)
**Meaning:** The SQL statements that grant and revoke access rights, such as GRANT and REVOKE.
**Usage:** "DCL grants the reporting role read-only access to the view."
**Related:** schema, role, DDL

### entity-relationship model (ER model, ERD)
**Meaning:** A design diagram of entities, their attributes and the relationships and cardinalities among them, used to shape a schema before writing DDL.
**Usage:** "Review the ERD before we expand the orders entity."
**Related:** relation, schema, foreign key

### domain
**Meaning:** The set of permitted values for an attribute, whether expressed as a data type, a check constraint or an enum.
**Usage:** "The status attribute uses a domain of enum values shared by every service."
**Related:** attribute, check constraint, enum
