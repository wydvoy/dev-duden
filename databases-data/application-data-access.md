# Data access from applications

How application code talks to a database.

### data access layer (DAL)
**Meaning:** The part of an application that holds all code talking to the database, such as queries, mappings and transaction handling. The rest of the program calls its functions, so a changed table or query is fixed in one place.
**Usage:** "Don't write that query in the controller, put it in the data access layer where we can test it."
**Related:** repository pattern, DAO (data access object), ORM, connection pool
**Plain:** The one part of a program that is allowed to talk to the database. Everything else asks it for the data.
**Simple:** In a pharmacy only the pharmacist opens the medicine cabinet. Customers and other staff ask at the counter.

### repository pattern
**Meaning:** A way of hiding database queries behind an object that looks like a collection of business objects, with methods such as find, add and remove. Calling code asks for orders or users without knowing which SQL, ORM or storage system produces them.
**Usage:** "Add a findOverdue method to the invoice repository instead of copying that filter into three services."
**Related:** data access layer (DAL), unit of work, DAO (data access object), aggregate root
**Plain:** A go-between that lets a program ask for things like "all unpaid invoices" without knowing how the database is searched.
**Simple:** You ask a wardrobe assistant for your blue jacket. Which rack or box it is stored in stays their business.

### unit of work
**Meaning:** An object that keeps track of which records were added, changed or removed during one business operation and then writes them all in a single transaction. Many ORMs do this inside their session or context object.
**Usage:** "The unit of work saves the order and the stock change together, so we never get one without the other."
**Related:** transaction, dirty checking (change tracking), identity map (persistence context), repository pattern
**Plain:** The program collects all changes that belong to one task and saves them in one go. If saving fails, none of them stick.
**Simple:** You fill a whole online cart and pay once at the end, instead of paying separately for every item you touch.

### DAO (data access object)
**Meaning:** An object that bundles the database operations for one table or entity, such as inserting, loading, updating and deleting customers. It stays close to the stored data, while a repository is usually shaped around business concepts.
**Usage:** "The CustomerDao already has a lookup by email, call that one."
**Related:** repository pattern, data access layer (DAL), CRUD (create, read, update, delete), ORM model (entity class)
**Plain:** A piece of code whose only job is reading and writing one kind of record in the database.
**Simple:** One clerk handles only the customer folders: filing new ones, fetching, correcting and throwing out old ones.

### object-relational impedance mismatch
**Meaning:** The friction between object-oriented code and relational tables, which organize data differently. Objects have inheritance, nested references and identity in memory, while tables have rows, keys and joins, so translating between them takes extra work and can hide slow queries.
**Usage:** "Mapping that class hierarchy to tables is painful, classic impedance mismatch."
**Related:** ORM, ORM model (entity class), hydration (object mapping), N+1 query problem
**Plain:** Programs and databases arrange the same information in different shapes. Converting back and forth causes extra work and mistakes.
**Simple:** A family tree drawn as branches has to be typed into a spreadsheet. It fits, but only with extra columns pointing at other rows.

### raw SQL
**Meaning:** A query written by hand as SQL text and sent to the database, in place of the methods an ORM or query builder would use to generate it. Developers choose it for complex reports or database-specific features, and still pass values as parameters.
**Usage:** "The ORM produced a monster query here, so I dropped down to raw SQL with a window function."
**Related:** ORM, query builder, SQL injection, bind parameter
**Plain:** Writing the database command yourself instead of letting a helper tool write it. SQL is the language databases understand.
**Simple:** Like typing an exact address into a taxi app yourself instead of choosing from the suggested places.

### ORM model (entity class)
**Meaning:** A class in program code that an object-relational mapper links to a database table, with properties matching columns and each instance representing a row. The class also declares keys, relations and sometimes validation rules.
**Usage:** "I added a phone field to the User model, now generate the migration for it."
**Related:** ORM, model association (has many, belongs to), migration, hydration (object mapping)
**Plain:** A description in code of what one kind of record looks like. ORM means object-relational mapper, a tool that connects code objects to database tables.
**Simple:** A blank membership card lists name, birthday and number. Every filled card is one member, just as every object is one row.

### model association (has many, belongs to)
**Meaning:** A relation declared between mapped classes, such as a user has many posts and a post belongs to a user. The ORM uses the foreign key behind it to load, attach and sometimes delete the related objects.
**Usage:** "Once the has many association is set up you can just call user.orders."
**Related:** ORM model (entity class), foreign key, eager loading, cascade in ORM (orphanRemoval)
**Plain:** Telling the program which records belong together, for example which orders belong to which customer.
**Simple:** Each key on a hotel board has a room number tag. From the room you find its keys, and from a key its room.

### hydration (object mapping)
**Meaning:** Filling program objects with the values from database result rows, including converting column types and linking related objects. It costs time and memory, so reading thousands of rows into full entities can be much slower than fetching plain values.
**Usage:** "The query takes 20 ms, the rest is hydration of fifty thousand entities."
**Related:** ORM model (entity class), projection, identity map (persistence context), object-relational impedance mismatch
**Plain:** Turning the rows a database sends back into objects the program can work with.
**Simple:** Flat furniture parts arrive in a box and get assembled into chairs. Assembling a thousand chairs takes far longer than receiving the boxes.

### identity map (persistence context)
**Meaning:** A lookup table inside an ORM session that remembers which object already stands for which database row. Loading the same row twice returns the same object, which keeps changes consistent and can leave old values in memory in long sessions.
**Usage:** "We still see the old status because the identity map hands back the cached object, refresh it."
**Related:** session, unit of work, dirty checking (change tracking), detached entity
**Plain:** The program keeps a list of records it has already fetched, so one record never exists as two separate copies.
**Simple:** A coat check gives you the same coat for the same ticket, not a second coat that looks like it.

### session
**Meaning:** In a database, one client connection from login to disconnect, with its own settings, temporary tables and transaction state. In ORMs such as Hibernate or SQLAlchemy, a session is the short-lived object that loads entities, tracks their changes and saves them.
**Usage:** "Open a new session per request, sharing one across threads causes weird errors."
**Related:** connection pool, transaction, identity map (persistence context), unit of work
**Plain:** One working period with the database. It starts when the program begins talking to it and remembers some things until it ends.
**Simple:** A visit to a bank counter: the clerk keeps your papers at hand while you are there and clears the desk when you leave.

### dirty checking (change tracking)
**Meaning:** The way an ORM notices which loaded objects were modified, usually by comparing them with a snapshot taken at load time or by intercepting property writes. At save time it generates updates only for what changed, without an explicit save call per object.
**Usage:** "You don't need to call update, dirty checking picks up the new price when the transaction commits."
**Related:** unit of work, flush vs commit, identity map (persistence context), detached entity
**Plain:** The tool remembers how a record looked when it was fetched and saves whatever you changed since then.
**Simple:** A spot-the-difference puzzle between the original picture and your edited one. Only the differences get written back.

### flush vs commit
**Meaning:** A flush sends the pending inserts, updates and deletes from an ORM to the database inside the current transaction. A commit ends that transaction and makes the changes permanent and visible to others. Flushed changes can still be rolled back.
**Usage:** "Flush first so we get the generated ID, we only commit after the payment call succeeds."
**Related:** transaction, rollback, unit of work, dirty checking (change tracking)
**Plain:** Flushing hands your changes to the database but keeps them undoable. Committing makes them final.
**Simple:** Flushing is putting items on the checkout belt. Committing is paying. Until you pay, you can still take things back.

### detached entity
**Meaning:** An object that was loaded or saved through an ORM session but is no longer tracked by it, for example after the session closed. Changes to it aren't written automatically, and it must be merged or attached to a new session first.
**Usage:** "That object is detached, so your edit goes nowhere unless you merge it."
**Related:** session, identity map (persistence context), dirty checking (change tracking), LazyInitializationException
**Plain:** A record the program still holds but the database tool has stopped watching. Changes to it are not saved by themselves.
**Simple:** A photocopy you took home from the office. Writing on it changes nothing in the office file until you hand it in.

### LazyInitializationException
**Meaning:** A Hibernate error thrown when code touches a relation that wasn't loaded yet after the session that could load it has closed. The usual fixes are fetching the relation in the original query or mapping the data to a separate object while the session is open.
**Usage:** "The view reads order.items outside the transaction, hence the LazyInitializationException."
**Related:** lazy loading, fetch join (JOIN FETCH), session, detached entity
**Plain:** A Java program tries to fetch extra data late, but its line to the database is already closed, so it fails. Hibernate is a database mapping tool for Java.
**Simple:** You return to the shop for the second half of your order after it has locked up for the night.

### cascade in ORM (orphanRemoval)
**Meaning:** Mapping settings that pass an operation on a parent object on to its children, so saving or deleting an order also saves or deletes its lines. In JPA, orphanRemoval additionally deletes a child that is removed from the parent's collection.
**Usage:** "With orphanRemoval on, taking a line out of the list really deletes the row."
**Related:** model association (has many, belongs to), ON DELETE CASCADE, ORM model (entity class), unit of work
**Plain:** Saving or deleting one record automatically does the same to the records that belong to it.
**Simple:** Throwing away a photo album also throws away the photos in it. Taking one photo out can send it to the bin too.

### fetch join (JOIN FETCH)
**Meaning:** An instruction in JPA and Hibernate queries to load related objects together with the main ones in a single SQL join. It avoids extra queries per row, but joining several collections at once can multiply the result rows.
**Usage:** "Add a JOIN FETCH for the customer, right now we run one query per invoice."
**Related:** N+1 query problem, eager loading, LazyInitializationException, join
**Plain:** Asking for a record and the things connected to it in one request instead of many.
**Simple:** Buying everything on your list in one trip rather than driving to the shop again for each ingredient.

### default scope (global query filter)
**Meaning:** A condition the ORM adds to every query on a model unless told otherwise, such as hiding soft-deleted rows or limiting results to the current tenant. It prevents forgotten filters but can surprise developers who don't see it in their code.
**Usage:** "The admin page can't find deleted users because of the global query filter, disable it for that query."
**Related:** soft delete, multitenancy, ORM query logging, ORM model (entity class)
**Plain:** A rule that silently narrows every search, for example to leave out deleted entries.
**Simple:** A photo app that always hides pictures in the trash, even though you never asked it to while searching.

### ORM query logging
**Meaning:** Switching on output of the SQL statements an ORM generates, often with parameters and execution time. It shows what really runs against the database, which helps find repeated queries, missing filters and unexpected joins.
**Usage:** "Turn on query logging and reload the page, I bet you'll see two hundred selects."
**Related:** ORM, N+1 query problem, slow query log, raw SQL
**Plain:** Having the database helper tool print every command it sends, so you can see what it actually does.
**Simple:** An itemized phone bill shows every call that was made on your behalf, including the ones you didn't expect.

### Entity Framework Core (EF Core)
**Meaning:** Microsoft's open-source object-relational mapper for .NET. Developers describe entities as classes, query them with LINQ, and use migrations to keep the database schema in step, with providers for SQL Server, PostgreSQL, SQLite and other databases.
**Usage:** "EF Core translates that LINQ filter into a WHERE clause, as long as you don't call ToList first."
**Related:** ORM, migration, dirty checking (change tracking), Dapper
**Plain:** A tool for .NET programs, Microsoft's development platform, that lets developers work with database records as ordinary objects.
**Simple:** You tell a translator what you want in your own language, and they phrase it in the database's language.

### Dapper
**Meaning:** A small .NET library that adds methods to a database connection for running your own SQL and mapping the result rows to objects. It doesn't track changes or manage schemas, which keeps it fast and predictable.
**Usage:** "We use EF for writes and Dapper for the heavy reporting queries."
**Related:** raw SQL, Entity Framework Core (EF Core), hydration (object mapping), database driver
**Plain:** A lightweight helper for .NET programs. You write the database command, it turns the answer into objects.
**Simple:** A helper who unpacks the delivery and puts things on the right shelves, while you still write the shopping list yourself.

### ActiveRecord (Rails ORM)
**Meaning:** The model layer of Ruby on Rails, where each class maps to a table and each object can save, validate and delete its own row. Table and column names follow conventions, and queries are built by chaining methods.
**Usage:** "ActiveRecord picks up the new column on its own, you only need the validation."
**Related:** ORM, model association (has many, belongs to), migration, default scope (global query filter)
**Plain:** The part of Rails, a web toolkit for the Ruby language, that reads and saves database records for you.
**Simple:** Each index card knows how to file itself: you edit it, say "save", and it lands in the right drawer.

### Django ORM
**Meaning:** The database layer built into the Django web framework for Python. Models are Python classes, queries are built lazily through QuerySet objects, and migrations are generated from changes to the models.
**Usage:** "That QuerySet doesn't hit the database until you iterate it."
**Related:** ORM model (entity class), migration, lazy loading, N+1 query problem
**Plain:** The part of Django, a Python toolkit for websites, that lets you store and search data by writing Python instead of database commands.
**Simple:** You build up an order slip line by line. The kitchen only starts once someone actually wants the food.

### Eloquent
**Meaning:** The object-relational mapper of the Laravel PHP framework. It follows the active record style, so a model class stands for a table, instances save themselves, and relations are declared as methods on the model.
**Usage:** "Add with('comments') to the Eloquent query or you'll get one query per post."
**Related:** ORM, ActiveRecord (Rails ORM), model association (has many, belongs to), eager loading
**Plain:** The built-in tool in Laravel, a PHP web toolkit, for working with database records as objects.
**Simple:** A contact card in your phone that you edit and save directly, without caring where the phone keeps it.

### Doctrine
**Meaning:** A set of PHP database libraries, best known for its ORM used with Symfony. It follows the data mapper style: entities are plain classes, and a separate entity manager loads them, tracks changes and writes them on flush.
**Usage:** "You called persist but not flush, so Doctrine never sent the insert."
**Related:** ORM, unit of work, flush vs commit, identity map (persistence context)
**Plain:** A PHP tool that moves data between program objects and the database. PHP is a language common on websites.
**Simple:** A secretary takes your notes, waits until you say you're done, then files everything in one round.

### Sequelize and TypeORM
**Meaning:** Two established ORMs for Node.js applications. Sequelize defines models in JavaScript and also supports TypeScript. TypeORM is built around TypeScript classes with decorators and offers both active record and data mapper styles.
**Usage:** "The old service is on Sequelize, the new one uses TypeORM entities."
**Related:** ORM, ORM model (entity class), Knex and Kysely, migration
**Plain:** Two popular helpers that let JavaScript programs work with database records as objects.
**Simple:** Two different interpreters for the same trip: both turn your JavaScript requests into the database's language, each with their own habits.

### Knex and Kysely
**Meaning:** Query builders for JavaScript and TypeScript that assemble SQL through chained method calls without mapping tables to entity classes. Kysely puts strong emphasis on TypeScript type checking of table and column names, and both can run migrations.
**Usage:** "With Kysely a typo in the column name fails at compile time, not in production."
**Related:** query builder, raw SQL, type generation from schema (type safety), Sequelize and TypeORM
**Plain:** Tools that let programmers put database commands together piece by piece in code instead of writing them as one text.
**Simple:** Like snapping together labeled building blocks to form a sentence: each block fits only where it makes sense.

### GORM
**Meaning:** A widely used ORM library for Go that maps structs to tables and provides methods for queries, associations, hooks and automatic schema migration. Struct field names and tags decide how columns are named and constrained.
**Usage:** "GORM skips zero values in that update, so setting the flag to false does nothing."
**Related:** ORM, model association (has many, belongs to), migration, sqlx
**Plain:** A tool for programs written in Go that saves and loads data without writing most database commands by hand.
**Simple:** You hand over a filled-in form and the clerk works out which drawer and which columns it belongs in.

### sqlx
**Meaning:** The name of two popular libraries for working with hand-written SQL. In Go, sqlx extends the standard database/sql package with easy scanning into structs. In Rust, SQLx is an async library that can check queries against the database at compile time.
**Usage:** "sqlx failed the build because that column was renamed, which is exactly why we use it."
**Related:** raw SQL, database driver, Diesel and SeaORM, type generation from schema (type safety)
**Plain:** A helper for Go or Rust programs where you write the database commands yourself and it handles the results.
**Simple:** A proofreader who leaves the writing to you but catches a wrong name and neatly sorts the replies.

### Diesel and SeaORM
**Meaning:** The two best-known libraries for object-style database access in Rust. Diesel is an ORM and query builder that catches many query mistakes at compile time. SeaORM is an async ORM built on top of SQLx.
**Usage:** "We went with SeaORM because the whole service is async."
**Related:** ORM, sqlx, async database driver, type generation from schema (type safety)
**Plain:** Two tools that help programs written in Rust store and read data with fewer mistakes.
**Simple:** Like a plug that only fits the correct socket, they reject many wrong database requests before the program ever runs.

### psycopg
**Meaning:** The most widely used PostgreSQL driver for Python. It opens connections, sends parameterized queries and converts result values to Python types. The older psycopg2 and the newer Psycopg 3, which has built-in async support, are both common.
**Usage:** "Pass the values as the second argument to execute, psycopg handles the quoting."
**Related:** database driver, bind parameter, async database driver, connection pool
**Plain:** The connecting piece that lets Python programs talk to a PostgreSQL database.
**Simple:** A phone line with an interpreter: Python speaks on one end, the database hears its own language on the other.

### Node.js database drivers (node-postgres, mysql2)
**Meaning:** Libraries that let JavaScript on Node.js speak a database's network protocol, such as node-postgres (the pg package) for PostgreSQL and mysql2 for MySQL. They provide pools and parameterized queries, and ORMs and query builders often sit on top of them.
**Usage:** "Use the pool from pg, don't create a new client for every request."
**Related:** database driver, connection pool, Knex and Kysely, async database driver
**Plain:** The basic connectors a JavaScript server program uses to send requests to a database and get answers.
**Simple:** Like the right cable for a device: one fits PostgreSQL, another fits MySQL, and other tools plug in on top.

### HikariCP
**Meaning:** A lightweight, fast JDBC connection pool for Java and the default pool in Spring Boot. It hands out ready database connections and has settings for pool size, waiting time, connection lifetime and leak detection.
**Usage:** "HikariCP timed out waiting for a connection, someone is holding them too long."
**Related:** connection pool, Spring Data JPA, connection leak, timeout
**Plain:** A Java component that keeps a few database connections open and lends them out, so the program needn't dial in each time.
**Simple:** A bike rental stand with ten bikes: you take one, ride, bring it back. If nobody returns them, the next person waits.

### Spring Data JPA
**Meaning:** A Spring module that generates repository implementations at runtime from Java interfaces you declare. It derives queries from method names such as findByEmail or takes them from annotations, and runs them through a JPA provider such as Hibernate.
**Usage:** "Just add findByStatusAndCreatedAtBefore to the interface, Spring Data writes the query."
**Related:** repository pattern, ORM model (entity class), fetch join (JOIN FETCH), LazyInitializationException
**Plain:** A Java helper where you only name the search you want and it writes the database code. JPA is Java's standard for storing objects.
**Simple:** You write "find books by author" on a request slip, and the assistant knows how to carry it out from the wording.

### MyBatis
**Meaning:** A Java persistence library where developers write the SQL themselves, in XML files or annotations, and MyBatis fills in parameters and maps the results to objects. It suits complex queries and existing schemas where a full ORM gets in the way.
**Usage:** "The report lives in the MyBatis mapper XML, edit the SQL there."
**Related:** raw SQL, data access layer (DAL), hydration (object mapping), Spring Data JPA
**Plain:** A Java tool that connects commands you wrote yourself to the program's objects.
**Simple:** You write the recipe yourself, and a helper measures the ingredients in and plates the result.

### Room and Core Data (mobile persistence)
**Meaning:** The common frameworks for storing structured data on the device in mobile apps. Room is Android's layer over SQLite with compile-time checked queries. Core Data is Apple's object graph and persistence framework, usually backed by SQLite.
**Usage:** "Bump the Room database version and write the migration, or the update crashes on old installs."
**Related:** SQLite, ORM, migration, offline-first
**Plain:** Toolkits that let phone apps keep their data on the phone itself, so it is still there after closing the app.
**Simple:** A notebook in your own pocket: your app can look things up in it even with no internet.

### async database driver
**Meaning:** A driver that sends queries without blocking the program thread while waiting for the answer, so the same thread can serve other requests. It doesn't make a single query faster, and the number of database connections still limits throughput.
**Usage:** "Swap in an async driver, the sync one is stalling our event loop."
**Related:** event loop, connection pool, database driver, timeout
**Plain:** A database connector that lets the program get on with other work while it waits for an answer.
**Simple:** A waiter hands your order to the kitchen and serves other tables instead of standing at the hatch until the food is ready.

### serverless connection problem
**Meaning:** Serverless functions start many short-lived instances, each opening its own database connections, which can quickly hit the server's connection limit. Common remedies are an external connection pooler, a database proxy, an HTTP-based driver and limits on function concurrency.
**Usage:** "Traffic spiked, Lambda scaled out and Postgres ran out of connections, we need a pooler in front."
**Related:** connection pool, too many connections (too many clients already), HTTP database driver (Data API), cold start
**Plain:** Cloud programs that start in large numbers can all knock on the database's door at once, and it only has so many doors.
**Simple:** Two hundred delivery drivers arrive at a loading dock with twenty bays. Someone has to queue them and share the bays.

### HTTP database driver (Data API)
**Meaning:** A way of querying a database with ordinary web requests, not a long-lived protocol connection. It suits serverless and edge environments that can't keep sockets open, though interactive multi-step transactions may be limited.
**Usage:** "The edge function can't open raw TCP, so we go through the Data API."
**Related:** serverless connection problem, database driver, connection pool, edge computing
**Plain:** Sending database requests the same way a browser asks for web pages, without keeping a line open. HTTP is the web's request protocol.
**Simple:** Sending a letter for each question instead of holding a phone call open all day.

### type generation from schema (type safety)
**Meaning:** Producing program types automatically from the database structure or a schema definition, so code that uses a missing column or the wrong type fails before it runs. The types must be regenerated after every schema change.
**Usage:** "Regenerate the types after the migration, the compiler will list everything that breaks."
**Related:** migration, ORM model (entity class), Knex and Kysely, schema drift
**Plain:** A tool reads how the database is laid out and writes matching definitions for the code, so mismatches are caught early.
**Simple:** A mold made from the actual socket: any plug that doesn't match is rejected at the workbench, not in the customer's home.

### timeout
**Meaning:** A time limit on a database step, such as opening a connection, waiting for one from the pool, waiting for a lock or running a statement. Without limits, one stuck query or dead network can tie up connections and stall the whole application.
**Usage:** "Set a statement timeout, that export query ran for an hour and blocked everyone."
**Related:** connection pool, retry with backoff, canceling statement due to statement timeout, lock wait
**Plain:** A maximum waiting time. If the database hasn't answered by then, the program gives up instead of waiting forever.
**Simple:** You hang up after ten minutes on hold so your phone is free for other calls.

### retry with backoff
**Meaning:** Repeating a failed database operation after waits that grow each time, often with a random offset. It fits temporary failures such as deadlocks, serialization errors or a failover, and the whole transaction must be safe to run again.
**Usage:** "Catch the deadlock error and retry the whole transaction with backoff, not just the last statement."
**Related:** idempotency, deadlock, timeout, jitter
**Plain:** Trying again after a short pause, then a longer one, when a failure is likely to pass by itself.
**Simple:** The line is busy, so you call again in one minute, then five, rather than redialing nonstop.

### idempotency
**Meaning:** The property that running the same write more than once leaves the database in the same state as running it once. Applications get it with unique keys, upserts or stored request IDs, so retries after a lost response don't create duplicate records.
**Usage:** "Put a unique constraint on the request ID so a retried payment can't insert twice."
**Related:** retry with backoff, unique constraint, upsert in ORM (save or update), transaction
**Plain:** Doing something twice has the same result as doing it once. That makes it safe to try again.
**Simple:** Pressing the elevator call button five times still brings one elevator.

### transaction per request
**Meaning:** A web application setup where each incoming request runs inside one database transaction that commits on success and rolls back on error. It keeps changes consistent, but holds locks and a connection for the whole request, including any slow external calls.
**Usage:** "We send the email inside the request transaction, so a slow mail server keeps rows locked."
**Related:** transaction, unit of work, connection pool, rollback
**Plain:** Everything one user action changes is saved together at the end, or not at all if something goes wrong.
**Simple:** A shop writes one receipt for your whole visit. If your card fails, none of the items count as sold.

### optimistic concurrency exception (stale object error)
**Meaning:** An error raised when an ORM tries to update or delete a row and finds that its version changed or it disappeared since it was read. It protects against silently overwriting someone else's edit, and the application reloads, merges or asks the user.
**Usage:** "Two agents saved the same ticket and the second one got a stale object error."
**Related:** optimistic locking, lost update, version column, retry with backoff
**Plain:** The program refuses to save because someone else changed the record after you opened it.
**Simple:** You and a colleague edit the same shared calendar entry. Your save bounces with "this has changed, look again".

### enum mapping
**Meaning:** Deciding how a fixed set of program choices, such as order states, is stored: as text, as numbers or as a database enum type. Storing positions as numbers is risky, because reordering the choices in code changes the meaning of old rows.
**Usage:** "Map the status as a string, someone inserting a value in the middle would shift all the numbers."
**Related:** check constraint, ORM model (entity class), lookup table, migration
**Plain:** Choosing how to write options like "paid" or "shipped" into the database so they are read back correctly.
**Simple:** If your notes say "option 2" and the menu gets reordered, you receive a different dish. Writing "lasagna" stays clear.

### JSON serialization of BIGINT (precision loss)
**Meaning:** Large 64-bit integers from the database can lose digits when sent as JSON numbers and read by JavaScript, which represents integers exactly only up to 2 to the power of 53 minus 1. The usual fix is sending them as strings or handling them as BigInt.
**Usage:** "The ID ends in different digits in the browser, send the BIGINT as a string."
**Related:** BIGINT, JSON, primary key, database driver
**Plain:** Very long ID numbers can be silently rounded on their way to a web page. Sending them as text keeps every digit.
**Simple:** A calculator with a short screen rounds a very long account number, and the rounded one belongs to nobody or somebody else.

### time zone conversion bug
**Meaning:** A stored or displayed time shifted by hours because the database, driver and application disagree about its time zone. Typical causes are columns without zone information and different server settings. Storing instants in UTC and converting only for display avoids most cases.
**Usage:** "Bookings are off by one hour since the clock change, the driver reads local time as UTC."
**Related:** UTC, timestamp with time zone, database driver, daylight saving time
**Plain:** A time gets saved or read as if it belonged to another part of the world, so it shows up hours early or late.
**Simple:** A friend writes "call me at 8" without saying whose 8 o'clock, and you ring in the middle of their night.

### presigned URL
**Meaning:** A temporary signed link that lets a client upload or download one object in storage directly, without receiving the storage credentials. The application database usually keeps only the object's key and details, not the file itself or the expiring link.
**Usage:** "Save the object key in the row and create a presigned URL whenever someone opens the file."
**Related:** object storage, BLOB, expiration, metadata
**Plain:** A link that works for a short time and lets someone put or fetch one file. The database just remembers where the file is. URL means web address.
**Simple:** A cloakroom ticket valid for an hour: it gets you one particular coat and nothing else in the room.

### audit trail in application (entity versioning)
**Meaning:** Recording who changed a record, when, and what its earlier values were, usually through an ORM library or hooks that write history rows. Changes made by raw SQL or bulk operations can bypass it.
**Usage:** "Check the version history of that contract to see who changed the amount."
**Related:** audit log, bulk operation bypassing hooks, temporal table, trigger
**Plain:** The application keeps a history of changes, so you can see what a record looked like before and who altered it.
**Simple:** A shared document's version history shows that the price was 100 yesterday and who changed it to 10.

### domain entity vs database row
**Meaning:** A domain entity is a business object with identity and rules, while a row is one stored line in a table. One entity may span several tables or hide columns, and keeping the two separate lets code and schema change more independently.
**Usage:** "An Order entity isn't just the orders row, it includes the lines and the rules for cancelling."
**Related:** ORM model (entity class), aggregate root, repository pattern, object-relational impedance mismatch
**Plain:** The thing the business talks about is not always stored as one line in the database. It can be spread over several.
**Simple:** "My car" is one thing to you, but the registry keeps its owner, insurance and inspection in separate records.

### aggregate root
**Meaning:** The one object through which a group of related objects is loaded, changed and saved, such as an order that owns its lines. Outside code modifies the parts only through the root, so rules are checked and one transaction usually covers the whole group.
**Usage:** "Don't save order lines directly, go through the order, it's the aggregate root."
**Related:** repository pattern, domain-driven design, transaction, cascade in ORM (orphanRemoval)
**Plain:** One main record acts as the gatekeeper for the records that belong to it, so they always stay consistent.
**Simple:** You change a booked trip through the travel agent, who checks that flights and hotel still fit together, instead of calling the airline and hotel yourself.

### CRUD (create, read, update, delete)
**Meaning:** The four basic operations on stored records, matching INSERT, SELECT, UPDATE and DELETE in SQL. Developers also use the word for simple screens or code that only move records in and out without much business logic.
**Usage:** "It's mostly CRUD, the framework can generate half of it."
**Related:** DAO (data access object), SQL, repository pattern, upsert in ORM (save or update)
**Plain:** Adding, looking up, changing and removing entries, the four things almost every app does with its data.
**Simple:** An address book: you write in a new friend, look up a number, correct it, cross someone out.

### upsert in ORM (save or update)
**Meaning:** A library method that inserts a record or updates it if it already exists. Some versions use the database's atomic upsert, while others first select and then write, which can race under concurrency and fail with a duplicate key.
**Usage:** "Check the SQL behind that upsert, if it selects first, two workers can still collide."
**Related:** UPSERT, race condition, unique constraint, idempotency
**Plain:** One command that means "add this, or change it if it's already there".
**Simple:** Saving a contact in your phone: a new name gets added, a known one gets its number replaced.

### bulk operation bypassing hooks
**Meaning:** Many ORMs run mass inserts, updates and deletes as single SQL statements without loading each object. That is fast, but model callbacks, validation, automatic timestamps or history records may be skipped, and objects already in memory can become stale.
**Usage:** "The bulk update skipped the callback, so none of those changes reached the search index."
**Related:** batch insert, audit trail in application (entity versioning), identity map (persistence context), ORM
**Plain:** Changing thousands of records in one sweep is quick, but the usual automatic checks for each record may not run.
**Simple:** A mass price sticker change in a warehouse skips the inspector who normally signs off each single item.
