# Data and database basics

Databases and data, for everyone.

### data
**Meaning:** Facts, numbers, text, images or signals stored in a form a computer can keep, send and process. Programs take data in, change or combine it, and put results out, and most software exists mainly to manage some of it.
**Usage:** "Don't touch that table by hand, it's real customer data."
**Related:** database, metadata, data model, data integrity
**Plain:** Data is any information a computer holds, such as names, prices, photos or clicks. On its own it is just recorded facts until a program does something with it.
**Simple:** Your phone's contact list is data: each name and number is a stored fact that apps can look up, sort or send.

### metadata
**Meaning:** Data that describes other data, such as a file's size, author, creation date or format. Systems use it to find, sort, filter and interpret content without reading the content itself.
**Usage:** "Strip the location metadata from uploaded photos before we show them publicly."
**Related:** data, database index, database schema, full-text search
**Plain:** Metadata is information about information. A photo's picture is the content, while the date and place it was taken are metadata.
**Simple:** The label on a moving box says what is inside and which room it goes to, so nobody has to open it.

### database (DB)
**Meaning:** An organized collection of data managed by software that lets programs store, search, change and delete it reliably, also when many users work at once. Most applications keep their lasting state in one.
**Usage:** "The app is slow because every page load hits the database twenty times."
**Related:** relational database, NoSQL database, database query, backup and restore
**Plain:** A database is where an app keeps its information so it is still there tomorrow and can be found quickly.
**Simple:** An online shop remembers your orders after you close the browser because they were written into its database.

### relational database (RDBMS, PostgreSQL, MySQL)
**Meaning:** A database that stores data in tables with fixed columns and links rows between tables through keys. It is queried with SQL and enforces rules such as unique values and valid references. RDBMS means relational database management system.
**Usage:** "Orders, customers and invoices are all connected, so just use a relational database."
**Related:** SQL (Structured Query Language), primary key, foreign key, database schema
**Plain:** It keeps information in linked tables, a bit like several spreadsheets that point to each other. The software makes sure the links stay valid.
**Simple:** One table lists pupils and another lists classes. Each pupil row just notes a class number instead of repeating the whole class description.

### NoSQL database (document store, MongoDB)
**Meaning:** A database that does not rely on the classic table model, for example a document, key-value, wide-column or graph store. Many allow records of different shapes and spread data across machines, often trading some relational features for flexibility or scale.
**Usage:** "Each product type has different attributes, so we put the catalog in a document store."
**Related:** relational database, key-value store, database replication, nested data
**Plain:** A database that does not force everything into tables with the same columns. One record can have fields that another one doesn't.
**Simple:** A folder of recipe cards where one card lists oven temperature and another has no oven step at all. Each card is complete by itself.

### SQL (Structured Query Language)
**Meaning:** The standard language for working with relational databases: reading, inserting, updating and deleting rows and defining tables. You describe what result you want, and the database decides how to get it.
**Usage:** "Can you write the SQL for all users who signed up last week but never ordered?"
**Related:** relational database, database query, join (SQL join), SQL injection
**Plain:** SQL, short for Structured Query Language, is how you ask a database questions or tell it to change something.
**Simple:** You say "show me all customers from Berlin, sorted by name" in a strict form, and the database goes and collects them.

### database table (rows and columns)
**Meaning:** A named set of records with the same fields. Each column has a name and a data type, and each row holds the values for one item, such as one user or one order.
**Usage:** "Add a column to the users table for the preferred language."
**Related:** database schema, primary key, relational database, matrix
**Plain:** A table is a grid inside a database. Every line is one thing and every column is one fact about it.
**Simple:** A class register: one line per pupil, with columns for name, birthday and whether they were present.

### database query
**Meaning:** A request sent to a database to read or change data, usually with conditions, sorting and limits. How a query is written and which indexes exist largely decide how fast it runs.
**Usage:** "That query scans the whole orders table, no wonder the dashboard takes ten seconds."
**Related:** SQL (Structured Query Language), database index, join (SQL join), N+1 query problem
**Plain:** A query is a question or instruction for a database, such as "find all unpaid bills".
**Simple:** Using the filter in an online shop to see only blue shoes in your size sends a query behind the scenes.

### primary key
**Meaning:** The column or set of columns whose value uniquely identifies each row in a table. It can't be empty or repeated, and other tables use it to refer to that row.
**Usage:** "Don't use the email as primary key, people change their address."
**Related:** foreign key, database index, UUID (GUID), database table
**Plain:** A primary key is the one value that tells every record apart, usually an ID number.
**Simple:** Two students may share a name, but each has their own student number, so the school never mixes them up.

### foreign key
**Meaning:** A column that holds the key of a row in another table, such as the customer ID on an order. With a foreign key constraint the database rejects references to rows that don't exist and controls what happens on deletion.
**Usage:** "The delete fails because invoices still point to that customer through a foreign key."
**Related:** primary key, join (SQL join), data integrity, database schema
**Plain:** A foreign key is a value in one table that points to a record in another, so the two stay connected.
**Simple:** A library loan slip notes your membership number. The slip points to you without copying your whole address onto it.

### database index
**Meaning:** An extra structure, often a B-tree, that lets the database find rows by a column's value without reading the whole table. It speeds up searches and sorting but takes space and makes writes slower.
**Usage:** "Add an index on created_at, the report filters on it every time."
**Related:** database query, B-tree (B+ tree), primary key, full-text search
**Plain:** An index is a lookup list the database keeps so it can jump to the right records instead of checking every one.
**Simple:** The index at the back of a cookbook sends you straight to page 84 for "pancakes" so you don't flip through every page.

### join (SQL join)
**Meaning:** A query operation that combines rows from two or more tables where a condition matches, usually a foreign key equal to a primary key. An inner join keeps only matches, while a left join keeps every row of the first table.
**Usage:** "Use a left join, otherwise customers without orders vanish from the list."
**Related:** foreign key, database query, normalization and denormalization, N+1 query problem
**Plain:** A join puts related information from different tables side by side in one result.
**Simple:** You have one list of friends with their town, and another of towns with their zip code. Matching the town gives each friend's zip code.

### database schema
**Meaning:** The definition of how a database is organized: its tables, columns, data types, keys, constraints and indexes. Some database systems also use the word for a named group of tables inside one database.
**Usage:** "Check the schema first, I think that field is a string and not a date."
**Related:** schema migration, data model, database table, foreign key
**Plain:** A schema is the blueprint of a database. It says what can be stored, in which places and in what form.
**Simple:** A blank paper form with labeled boxes for name, date and amount, decided before anyone fills one in.

### schema migration (database migration)
**Meaning:** A versioned script or step that changes the structure of a database, such as adding a column or splitting a table. Migrations run in order, so every environment can be brought to the same state as the code expects.
**Usage:** "The deploy broke because the migration that adds the status column never ran."
**Related:** database schema, data migration, seed data, source data vs derived data
**Plain:** A migration is a recorded change to how a database is laid out, applied the same way everywhere.
**Simple:** Written instructions for adding a new shelf to every branch of a shop, done in the same order so all branches end up identical.

### transaction (database transaction)
**Meaning:** A group of database operations treated as one unit: either all of them take effect (commit) or none do (rollback). It keeps data consistent when something fails halfway or others write at the same time.
**Usage:** "Put the stock update and the order insert in one transaction."
**Related:** ACID, data integrity, database query, database replication
**Plain:** A transaction bundles several changes so they happen together or not at all.
**Simple:** Moving money between accounts must both take it from one and add it to the other. If the second step fails, the first is undone.

### ACID
**Meaning:** Atomicity, consistency, isolation and durability, the properties of reliable transactions. Changes are all or nothing, rules stay satisfied, concurrent transactions are shielded from each other to a chosen degree, and committed data survives crashes.
**Usage:** "For payments we need real ACID guarantees, not eventual consistency."
**Related:** transaction, data integrity, relational database, database replication
**Plain:** ACID names four promises a database makes so that changes aren't half done, broken, mixed up or lost.
**Simple:** When a ticket booking is confirmed, the seat is yours even if the server restarts a second later, and nobody else got the same one.

### normalization and denormalization
**Meaning:** Normalization organizes tables so each fact is stored once, which prevents contradicting copies. Denormalization deliberately stores some facts again, or precomputed, so that reads need fewer joins at the price of extra work on every change.
**Usage:** "We denormalized the comment count onto the post so the list page stays fast."
**Related:** join (SQL join), database schema, source data vs derived data, data integrity
**Plain:** Either you write each fact down in one place only, or you copy some on purpose so looking them up is quicker.
**Simple:** Keep a friend's address in one address book and you fix it once. Write it on every party list and lists are handy but go out of date.

### N+1 query problem
**Meaning:** A performance mistake where code runs one query to get a list and then one more query for every item in it. It is typically caused by lazy loading in an ORM and fixed by fetching the related data in one join or batch.
**Usage:** "The page fires 201 queries for 200 orders, classic N+1."
**Related:** ORM (object-relational mapping), join (SQL join), database query, batch processing
**Plain:** The program asks the database for a list, then asks again separately for each entry, which is much slower than asking once.
**Simple:** Driving to the shop once for every item on your shopping list instead of buying them all in one trip.

### ORM (object-relational mapping)
**Meaning:** A library that maps database tables to classes and rows to objects, so code can load and save data without writing most SQL by hand. It saves work but can hide expensive queries.
**Usage:** "The ORM generates a weird query here, let's write that one in raw SQL."
**Related:** relational database, N+1 query problem, SQL (Structured Query Language), repository pattern
**Plain:** ORM, short for object-relational mapping, is a translator between the way programs handle things and the way databases store them in tables.
**Simple:** You say "save this customer" and the translator writes the proper database instruction for you.

### SQL injection
**Meaning:** A security flaw where user input is pasted into an SQL statement and gets run as part of the command, letting an attacker read or change data. It is prevented with parameterized queries and found through code review and security scanners.
**Usage:** "Never build that query by string concatenation, that's an open SQL injection."
**Related:** data validation, database query, ORM (object-relational mapping), SQL (Structured Query Language)
**Plain:** It is a hole where text typed into a form is treated as an instruction to the database. Keeping input and commands separate closes it.
**Simple:** A clerk who does whatever is written in the "name" box of a form, even if someone writes an order there instead of a name.

### database replication (read replica)
**Meaning:** Keeping copies of a database on other servers by continuously sending them the changes from a primary. Read replicas take over read traffic and can help with failover, but they may lag slightly behind.
**Usage:** "Send the reporting queries to the read replica so they don't slow down checkout."
**Related:** backup and restore, stale data, transaction, data integrity
**Plain:** The same database is copied to other machines and kept up to date, to share the work and to have a spare.
**Simple:** Several screens in an airport show the same departure board. If one fails you read another, though updates may arrive a moment later.

### backup and restore
**Meaning:** Saving separate copies of data at set times and being able to bring them back after deletion, corruption or disaster. A backup only counts once a restore has actually been tested, and replication is no substitute because mistakes are copied too.
**Usage:** "We have nightly dumps, but when did anyone last try a restore?"
**Related:** data loss, retention policy, database replication, data integrity
**Plain:** A backup is a spare copy kept somewhere safe. Restoring means getting your information back from it.
**Simple:** A spare house key is only useful if it really opens the door, so you try it before you need it.

### data loss
**Meaning:** Stored information becomes permanently unavailable or is silently damaged, for example through a wrong delete, a failed disk, a bad migration or overwritten files. Backups, confirmations and careful migrations limit the risk.
**Usage:** "That update script has no backup step, if it fails halfway we're looking at data loss."
**Related:** backup and restore, data integrity, soft delete, data migration
**Plain:** Data loss means information is gone and can't be brought back.
**Simple:** Your only copy of holiday photos is on a phone that falls into a lake.

### data migration
**Meaning:** Moving or converting existing data to a new system, format or structure, such as from an old database to a new one. It needs mapping rules, checks that nothing was lost or altered, and often a plan to go back.
**Usage:** "The new app is ready, the data migration from the old system is the hard part."
**Related:** schema migration, ETL (extract, transform, load), data integrity, backup and restore
**Plain:** It means carrying information from an old home to a new one and making sure it all arrives correctly.
**Simple:** Switching to a new phone: contacts and photos must be moved over, and you check they are all there before wiping the old one.

### data integrity
**Meaning:** The assurance that data stays accurate, complete and consistent while it is stored, changed and transferred. It is protected by constraints, transactions, validation and checksums.
**Usage:** "Without that unique constraint we can't guarantee data integrity for usernames."
**Related:** data validation, checksum, transaction, foreign key
**Plain:** Data integrity means the information can be trusted: nothing is missing, garbled or contradicting itself.
**Simple:** A bank statement where every payment is listed once and the total matches the entries.

### data validation (input validation)
**Meaning:** Checking that incoming data has the expected type, format, range and required fields before the program uses or stores it. Checks in the browser help users, but the server must validate again because clients can be bypassed.
**Usage:** "Add server-side validation, someone just saved a negative quantity."
**Related:** data integrity, SQL injection, database schema, 400 Bad Request
**Plain:** The program checks what you entered before accepting it, for example that an email address looks like one.
**Simple:** A form refuses "banana" as your date of birth and asks you to try again.

### key-value store (Redis)
**Meaning:** A database that saves values under unique keys and looks them up directly by key. It is very fast for caches, sessions and counters but offers little for searching by content. Some, such as Redis, keep data mainly in memory.
**Usage:** "Keep the session tokens in Redis with an expiry time."
**Related:** NoSQL database, LRU cache, database, stale data
**Plain:** It stores each piece of information under a label and hands it back instantly when you give that label.
**Simple:** A coat check: you hand in ticket 17 and get exactly your coat, but you can't ask for "the red one".

### message queue (Kafka, RabbitMQ)
**Meaning:** A service that stores messages from producers until consumers process them, so the two don't have to run at the same speed or time. Kafka is strictly a durable log that consumers read at their own position, while RabbitMQ is a classic message broker.
**Usage:** "Don't send the email inside the request, put a message on the queue."
**Related:** dead letter queue (DLQ), stream processing, FIFO queue (first in, first out), batch processing
**Plain:** One part of a system leaves jobs in a waiting line, and another part works through them when it can.
**Simple:** Order slips pinned up at a print shop. Customers keep arriving while the printer works through the slips one by one.

### dead letter queue (DLQ)
**Meaning:** A separate queue that receives messages which could not be processed, for instance after too many failed attempts or after expiring. It stops them from blocking the main queue and keeps them for inspection and replay.
**Usage:** "There are 300 messages in the DLQ since the deploy, something can't parse the new format."
**Related:** message queue, logging, error message, data loss
**Plain:** Messages that keep failing are set aside in their own place so a person can look at them later.
**Simple:** Letters with unreadable addresses go into a special tray instead of jamming the sorting work.

### batch processing
**Meaning:** Handling a large set of records together in one run, often on a schedule, instead of one by one as they arrive. It is efficient for reports, billing and imports, but results are only as fresh as the last run.
**Usage:** "The invoices are generated by a batch job every night at two."
**Related:** stream processing, ETL (extract, transform, load), message queue, data warehouse
**Plain:** Work is collected and then done all in one go, rather than piece by piece right away.
**Simple:** Doing the week's laundry on Saturday instead of washing each shirt the moment you take it off.

### stream processing
**Meaning:** Processing events continuously as they arrive, such as clicks, payments or sensor readings, usually with results within seconds or less. Programs often group events into time windows to count or detect patterns.
**Usage:** "Fraud checks can't wait for the nightly job, we need stream processing."
**Related:** batch processing, message queue, stale data, big data
**Plain:** The computer deals with each new piece of information as soon as it comes in.
**Simple:** A turnstile counter shows how many visitors are inside right now, not a total added up tomorrow.

### ETL (extract, transform, load)
**Meaning:** A pipeline that pulls data from source systems, cleans and reshapes it, and writes it into a target such as a data warehouse. A common variant, ELT, loads the raw data first and transforms it inside the target.
**Usage:** "The ETL job failed because the CRM export added a new column."
**Related:** data warehouse, batch processing, data migration, data validation
**Plain:** ETL, short for extract, transform, load, means collecting information from several places, tidying it and putting it in one place.
**Simple:** Gathering receipts from different drawers, writing them all in the same currency and filing them in one folder.

### data warehouse (data lake)
**Meaning:** A data warehouse is a central database of cleaned, structured data optimized for analysis and reporting. A data lake keeps raw data of any format in cheap storage, to be structured when it is used.
**Usage:** "Don't run that yearly report on production, query the warehouse."
**Related:** ETL (extract, transform, load), big data, object storage, structured vs unstructured data
**Plain:** These are large central stores of a company's information for studying trends. The warehouse is sorted and tidy, the lake keeps things as they came.
**Simple:** A warehouse is a pantry with labeled jars. A lake is a big storeroom where unopened delivery boxes wait until someone needs them.

### object storage (S3, blob storage)
**Meaning:** Storage that keeps each file as an object with a key and metadata in a flat namespace, accessed over an HTTP API. It scales to huge amounts and suits uploads, backups and media, but objects are replaced rather than edited in place.
**Usage:** "Put user uploads in object storage and keep only the key in the database."
**Related:** metadata, backup and restore, data warehouse, key-value store
**Plain:** An online store for files where each one is saved and fetched by its name. S3 is a well-known service of this kind.
**Simple:** A huge luggage depot: every suitcase gets a tag, you fetch or swap the whole case, but you can't repack one sock from outside.

### full-text search
**Meaning:** Searching the words inside many texts using a prebuilt index, usually an inverted index mapping each word to the documents containing it. It can rank results by relevance and handle word forms and typos, depending on setup.
**Usage:** "A LIKE query won't cut it, set up full-text search for the articles."
**Related:** database index, database query, structured vs unstructured data, metadata
**Plain:** It finds documents that contain your words quickly, even among millions, and puts the best matches first.
**Simple:** A book's word index that covers every word in a whole shelf of books at once.

### UUID (GUID)
**Meaning:** A 128-bit identifier, written as 32 hexadecimal digits with hyphens, that can be generated anywhere without coordination and is practically unique. Some versions are random, others include a timestamp so they sort by creation time. GUID is Microsoft's name for it.
**Usage:** "Let the client create a UUID, then retries won't produce duplicate records."
**Related:** primary key, database, data migration, checksum
**Plain:** A very long ID that any computer can make up on its own with almost no chance of two being the same.
**Simple:** Like picking one particular grain of sand from all beaches: two people choosing at random will practically never pick the same one.

### checksum
**Meaning:** A short value calculated from data and compared later to detect changes or damage in storage or transfer. Simple checksums catch accidents only, while cryptographic hashes are needed to detect deliberate tampering, and the expected value must come from a trusted source.
**Usage:** "The download is corrupt, the checksum doesn't match."
**Related:** data integrity, Merkle tree (hash tree), compression, backup and restore
**Plain:** A checksum is a fingerprint of a file. If the file changes, the fingerprint no longer matches.
**Simple:** You count 52 cards before packing the deck. If you later count 51, something is wrong.

### compression (lossless, lossy)
**Meaning:** Encoding data so it takes less space. Lossless compression restores the original exactly and is used for text, code and archives. Lossy compression discards detail people barely notice, as in most photo, audio and video formats.
**Usage:** "Never save the master images as lossy, you lose quality on every export."
**Related:** checksum, object storage, data, backup and restore
**Plain:** Compression makes files smaller. Either everything can be recovered perfectly, or some fine detail is thrown away for good.
**Simple:** Writing "ten times ha" instead of "hahahahahahahahahaha" loses nothing. A blurry thumbnail of a photo does lose something.

### structured vs unstructured data
**Meaning:** Structured data follows a fixed model, such as rows with typed columns, and is easy to filter and sum. Unstructured data, such as emails, images or recordings, has no such fields and needs search, parsing or AI models to use.
**Usage:** "The invoices are PDFs, so that's unstructured data until we extract the fields."
**Related:** database table, full-text search, data warehouse, metadata
**Plain:** Some information fits neatly into boxes and columns. Other information, like a photo or a letter, doesn't.
**Simple:** A filled-in order form is structured. A voicemail saying what someone would like to order is not.

### big data
**Meaning:** Data sets too large, fast-arriving or varied for a single machine and ordinary tools to handle well. Working with them usually means spreading storage and computation across many machines.
**Usage:** "Ten million rows is not big data, one decent database handles that."
**Related:** data warehouse, stream processing, batch processing, structured vs unstructured data
**Plain:** Information in such huge amounts that one computer can't manage it, so many computers share the job.
**Simple:** One person can count the coins in a jar. Counting all coins in a country takes many counters who add up their totals.

### data model (entity-relationship diagram)
**Meaning:** A description of the things a system stores, their attributes and how they relate, such as one customer having many orders. An entity-relationship diagram draws this as boxes and connecting lines.
**Usage:** "Let's agree on the data model before anyone writes code."
**Related:** database schema, normalization and denormalization, foreign key, value object
**Plain:** A data model is a plan of what information exists and how the pieces belong together. It is often drawn as a diagram.
**Simple:** A family tree shows people and who is linked to whom. A data model does that for things like customers and orders.

### soft delete
**Meaning:** Marking a record as deleted, for example with a deleted_at timestamp, instead of removing the row. It allows undo and history, but every query must filter such rows out, and erasure duties for personal data may still require real removal.
**Usage:** "We soft delete projects, so support can bring one back within a month."
**Related:** retention policy, data loss, personally identifiable information (PII), database query
**Plain:** The item is hidden as if it were gone, but it is still stored and can be brought back.
**Simple:** Moving a file to the trash can instead of shredding it.

### CRUD app
**Meaning:** An application whose main job is to create, read, update and delete records through forms and lists, with little complex logic beyond validation and permissions. Much business software is essentially this.
**Usage:** "It's a basic CRUD app for managing appointments, nothing fancy."
**Related:** database, ORM (object-relational mapping), data validation, scaffolding
**Plain:** CRUD stands for create, read, update, delete. Such an app lets you add, view, change and remove entries.
**Simple:** A digital address book where you add people, look them up, edit numbers and delete old contacts.

### stale data
**Meaning:** A copy of data that no longer matches the source, typically in a cache, a replica or an already loaded screen. Expiry times, invalidation and refreshing limit how old it can get.
**Usage:** "The user still sees the old price, we're serving stale data from the cache."
**Related:** database replication, LRU cache, key-value store, source data vs derived data
**Plain:** Information that was right once but has since changed, while you are still looking at the old version.
**Simple:** A printed bus timetable at the stop after the schedule has been changed.

### source data vs derived data
**Meaning:** Source data is the original record of what happened or was entered, the authoritative copy. Derived data, such as totals, search indexes or thumbnails, is computed from it and can be thrown away and rebuilt.
**Usage:** "The search index is derived data, if it's broken we just rebuild it from the database."
**Related:** normalization and denormalization, database index, stale data, backup and restore
**Plain:** Some information is the original and must be kept safe. Other information is worked out from it and can be made again.
**Simple:** Your receipts are the originals. The monthly spending total can be added up again anytime, but a lost receipt can't.

### seed data
**Meaning:** A defined set of records loaded into a new database so the application can run or be tested, such as roles, categories and sample accounts. Seed scripts make every developer start from the same state.
**Usage:** "Run the seed script and you'll have an admin user and a few test products."
**Related:** dummy data, schema migration, database, dev container
**Plain:** Starting information put into an empty database so there is something to work with.
**Simple:** A board game where the same starting pieces are placed on the board before every match, so play can begin at once.

### dummy data (mock data, lorem ipsum)
**Meaning:** Invented content used during development, testing and design in place of real data. Lorem ipsum is the traditional filler text based on scrambled Latin. Fake data avoids exposing real people's information.
**Usage:** "The layout looked fine with dummy data, then someone had a 60-character name."
**Related:** seed data, mock server, personally identifiable information (PII), data validation
**Plain:** Made-up names, texts and numbers that stand in for the real thing while something is being built.
**Simple:** The sample family photo inside a new picture frame in the shop.

### personally identifiable information (PII)
**Meaning:** Data that identifies a person directly or in combination with other data, such as name, email, ID number or location. Privacy laws restrict how it may be collected, stored, shared and deleted.
**Usage:** "Mask all PII before that data goes into the logs."
**Related:** retention policy, data validation, soft delete, logging
**Plain:** PII, short for personally identifiable information, is anything that can point to who you are.
**Simple:** "Someone who likes coffee" identifies nobody, but your phone number or full address leads straight to you.

### retention policy
**Meaning:** A rule that states how long each kind of data is kept and when it is deleted or archived. It balances legal requirements, storage cost and privacy, and is usually enforced by automatic cleanup jobs.
**Usage:** "Logs older than 30 days get purged by the retention policy."
**Related:** backup and restore, personally identifiable information (PII), soft delete, logging
**Plain:** A rule saying how long information is kept before it is thrown away.
**Simple:** Keeping tax papers for the years the law demands, then shredding the oldest box.
