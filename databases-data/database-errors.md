# Database errors

Common database error messages and what they mean.

### connection refused
**Meaning:** A client error meaning nothing accepted the connection at the given host and port. For a database this usually means the server is stopped, listens on another address or port, or the application in a container is pointing at its own localhost.
**Usage:** "Connection refused on 5432, is Postgres even running, or are you hitting localhost from inside the container?"
**Related:** localhost and port (5432, 3306), database server (database instance), pg_hba.conf, firewall
**Plain:** The program knocked at the database's address and nobody was there to answer.
**Simple:** You ring a doorbell at the wrong house number, or the shop at that address hasn't opened yet.

### too many connections (too many clients already)
**Meaning:** The database has reached its configured connection limit and rejects new ones. Typical causes are connection leaks, oversized pools across many application instances or a traffic spike, and a connection pooler often helps more than raising the limit.
**Usage:** "We deployed ten more pods with fifty connections each, hence too many clients already."
**Related:** connection pool, connection leak, serverless connection problem, remaining connection slots are reserved
**Plain:** The database can only talk to a certain number of programs at once, and all places are taken.
**Simple:** A restaurant with forty chairs turns away guest forty-one, even if some diners are only sitting and chatting.

### password authentication failed (access denied for user)
**Meaning:** The server rejected the login. The password or user name may be wrong, the application may read old environment variables, or in MySQL the account may not be allowed from that client host. PostgreSQL and MySQL word the message differently.
**Usage:** "Access denied for user, but the password works locally. Check which host the account is limited to."
**Related:** pg_hba.conf, role does not exist, environment variable, secrets management
**Plain:** The database didn't accept your name and password, or doesn't allow you to sign in from where you are.
**Simple:** Your badge is wrong, expired, or only valid at a different entrance of the building.

### role does not exist
**Meaning:** A PostgreSQL error saying no role, its term for a user or group account, has the given name. Common reasons are a driver defaulting to the operating system user name, a fresh server without the account or a restore that didn't include roles.
**Usage:** "Role root does not exist, you forgot to pass the user with -U."
**Related:** globals and roles missing from dump, password authentication failed (access denied for user), superuser (root account), permissions
**Plain:** PostgreSQL has no account with the name that was used.
**Simple:** You ask at reception for your pigeonhole, but your name was never added to the staff list.

### database does not exist
**Meaning:** The connection names a database the server doesn't have. It may never have been created, the name may be misspelled or differ in case, or the client defaulted to a database named after the user.
**Usage:** "The server is up, but database shop_dev does not exist, run the create step first."
**Related:** database server (database instance), seed data, migration, role does not exist
**Plain:** You reached the database server, but the particular collection of data you asked for isn't there.
**Simple:** You found the right building, but there is no office with that name on the door.

### relation does not exist (no such table)
**Meaning:** A query refers to a table or view the database can't find. Typical causes are a migration that wasn't run, a typo, the wrong database, a schema not on the search path, or PostgreSQL folding an unquoted mixed-case name to lowercase.
**Usage:** "Relation orders does not exist on staging, did the migration run there?"
**Related:** migration, search path, column does not exist (unknown column), schema
**Plain:** The command mentions a table that the database doesn't know under that name.
**Simple:** You ask for the folder "Orders", but it was never made, is labeled differently or sits in another cabinet.

### ambiguous column name
**Meaning:** A query uses a column name that exists in more than one of the joined tables, so the database can't tell which is meant. Qualifying it with the table name or alias fixes it.
**Usage:** "Write o.id, both tables have an id and the query is ambiguous."
**Related:** join, table alias, column does not exist (unknown column), primary key
**Plain:** Two tables have a field with the same name, and you didn't say which one you want.
**Simple:** Calling "Alex!" in a room with two people named Alex. Add the surname and one turns around.

### syntax error at or near
**Meaning:** The parser hit text that isn't valid SQL and reports where it gave up. The real mistake is often just before that spot, such as a missing comma, a reserved word used as a name or syntax from another database.
**Usage:** "Syntax error at or near FROM, there's a trailing comma on the line above."
**Related:** SQL, reserved word, SQLSTATE (SQL error code), raw SQL
**Plain:** The database couldn't read the command because something in it is written wrongly.
**Simple:** A reader stumbles at a word, but the cause is the missing comma just before it.

### duplicate key value violates unique constraint (duplicate entry)
**Meaning:** An insert or update would repeat a value that a unique index or primary key allows only once. It can mean a real duplicate, two concurrent requests or a sequence lagging behind imported IDs. MySQL reports it as Duplicate entry.
**Usage:** "Duplicate key on users_email, someone double-clicked the signup button."
**Related:** unique constraint, upsert in ORM (save or update), sequence out of sync after import, idempotency
**Plain:** The database refuses a second record with a value that must be one of a kind.
**Simple:** Two people can't get the same seat number on one flight.

### foreign key constraint fails
**Meaning:** A write would leave a reference pointing nowhere: a child row names a parent that doesn't exist, or a parent being deleted or changed is still referenced. The fix is usually the order of operations or a deliberate delete rule.
**Usage:** "You can't delete that customer, orders still reference it and the foreign key fails."
**Related:** foreign key, referential integrity, ON DELETE CASCADE, restore order (foreign keys during import)
**Plain:** The database stops you from linking to something that isn't there, or removing something others still point to.
**Simple:** You can't file homework for a pupil who isn't on the class list.

### null value violates not-null constraint
**Meaning:** A row was written without a value in a column that requires one. Often the application omitted the field, sent an explicit null that overrides the default, or a new required column was added without a default.
**Usage:** "The new column is NOT NULL and the old code doesn't set it, so inserts fail."
**Related:** NOT NULL constraint, default value, NULL, migration
**Plain:** A field that must be filled in was left empty.
**Simple:** A web form won't submit because the box marked with a star is blank.

### check constraint violation
**Meaning:** An insert or update produced a value that breaks a rule declared on the table, such as a negative price or an end date before the start date. The constraint name in the message shows which rule was hit.
**Usage:** "The refund made the balance negative and tripped the check constraint."
**Related:** check constraint, data validation, NOT NULL constraint, SQLSTATE (SQL error code)
**Plain:** The database rejected a value because it breaks one of the table's own rules.
**Simple:** A ride rejects anyone under the height marked on the sign, however they got to the front of the line.

### value too long for type (data too long for column)
**Meaning:** Text being stored is longer than the column's declared length allows. PostgreSQL says value too long and MySQL in strict mode says Data too long, while some lenient MySQL settings cut the text off with only a warning.
**Usage:** "The tracking URL is longer than 255 characters, widen the column."
**Related:** VARCHAR, data validation, strict mode, migration
**Plain:** The text is too long for the space reserved for it.
**Simple:** Your full name doesn't fit into the twenty boxes on the paper form.

### numeric value out of range (integer overflow)
**Meaning:** A number is larger or smaller than the column or expression type can hold, for example exceeding about 2.1 billion in a signed 32-bit integer. Switching to BIGINT or a suitable numeric type solves it.
**Usage:** "The byte counter passed the int limit, that column has to be BIGINT."
**Related:** BIGINT, data type, integer key exhaustion, migration
**Plain:** The number is too big for the kind of box it should go into.
**Simple:** A car's mileage counter with five digits can't show the hundred thousandth kilometer.

### invalid input syntax for type
**Meaning:** A PostgreSQL error raised when text can't be read as the required type, such as an empty string for an integer, a malformed UUID or an unreadable date. It usually points to missing input validation or a wrongly ordered parameter.
**Usage:** "Invalid input syntax for type uuid, the frontend sent the word undefined."
**Related:** data type, type casting, data validation, bind parameter
**Plain:** The database expected something like a number or a date and got text it can't turn into one.
**Simple:** Writing "next Tuesday-ish" in a box that asks for day, month and year.

### operator does not exist (type mismatch)
**Meaning:** A PostgreSQL error meaning no operator is defined for the two types being combined, such as comparing a text column with an integer. The fix is to pass the right type, change the column type or cast explicitly.
**Usage:** "Operator does not exist: text = integer, the ID was stored as text."
**Related:** type casting, data type, invalid input syntax for type, index
**Plain:** The database doesn't know how to compare two different kinds of values.
**Simple:** Asking whether a color is bigger than a Tuesday: there's no rule for that comparison.

### division by zero
**Meaning:** A query divided by a value that was zero, which stops the statement in PostgreSQL and many other databases, while MySQL may return NULL depending on settings. Wrapping the divisor in NULLIF(x, 0) yields NULL instead of an error.
**Usage:** "The conversion rate query dies on new campaigns with no visits, use NULLIF on the divisor."
**Related:** NULLIF, NULL, COALESCE, aggregate function
**Plain:** The database was asked to divide something by zero, which has no answer.
**Simple:** Sharing a pizza among zero people: there is no sensible slice size.

### incorrect string value (emoji insert error)
**Meaning:** A MySQL error raised when a column's character set can't store the characters being written. The classic case is emoji going into the three-byte utf8mb3, often called utf8, where utf8mb4 is needed for the table and the connection.
**Usage:** "Saving the comment with a thumbs up fails, that table is still utf8mb3."
**Related:** utf8mb4, character set, collation, Unicode
**Plain:** The database is set up with too small an alphabet to store some symbols, such as emoji.
**Simple:** An old typewriter has no key for a smiley face, so it can't put one on paper.

### illegal mix of collations
**Meaning:** A MySQL error raised when a comparison or concatenation combines strings whose collations, the rules for comparing and sorting text, are incompatible. Aligning the columns' and connection's character set and collation fixes it.
**Usage:** "The join fails with illegal mix of collations since one table was created with the old default."
**Related:** collation, character set, utf8mb4, join
**Plain:** Two pieces of text follow different rules for comparing letters, and the database won't guess which to use.
**Simple:** Two people alphabetize names by different rules and then try to merge their lists.

### subquery returns more than one row
**Meaning:** A nested query used where a single value is expected, for example after an equals sign, returned several rows. Use IN or EXISTS, aggregate the result or add the condition that makes it unique.
**Usage:** "It worked until a user got a second address, now the subquery returns more than one row."
**Related:** subquery, IN operator, EXISTS, aggregate function
**Plain:** The database expected one answer from the inner question and got a whole list.
**Simple:** "Call the number of my friend" fails when the friend has three numbers.

### permission denied for table
**Meaning:** The connected account lacks the privilege needed for the operation on that table. It often appears after a migration creates tables under another owner, and is fixed with the right GRANT and default privileges for future objects.
**Usage:** "The app user gets permission denied on the new table, the grant is missing."
**Related:** GRANT, least privilege, application user vs migration user, role
**Plain:** Your account isn't allowed to do this with that table.
**Simple:** Your key card opens the office but not the new archive room until someone adds it.

### server closed the connection unexpectedly (server has gone away)
**Meaning:** The database connection ended while the client still expected to use it. Causes include a server restart or crash, an idle timeout, a network device dropping quiet connections or, in MySQL, an oversized packet. PostgreSQL and MySQL use the two different wordings.
**Usage:** "First request in the morning gets server has gone away, the pool hands out dead connections."
**Related:** connection pool, connection reset by peer, timeout, packet too large (max_allowed_packet)
**Plain:** The line to the database was cut off in the middle of things.
**Simple:** You keep talking on the phone and then realize the call dropped a while ago.

### connection reset by peer
**Meaning:** A network error meaning the other end abruptly closed an open connection by sending a TCP reset. For databases the usual suspects are a crashed or restarted server, a proxy or firewall timeout or a pooler dropping the client.
**Usage:** "Connection reset by peer after exactly five idle minutes, something in between is timing us out."
**Related:** server closed the connection unexpectedly (server has gone away), TCP keepalive, connection pool, proxy
**Plain:** The other side of the connection suddenly slammed it shut. TCP is the basic protocol that carries the data.
**Simple:** Someone hangs up on you without saying goodbye.

### remaining connection slots are reserved
**Meaning:** A PostgreSQL error saying the only free connection slots are held back for superusers or specially privileged roles. Ordinary clients have used up the rest, so look for leaks or add pooling while an administrator can still log in.
**Usage:** "We're into the reserved slots, connect as admin and see who is sitting idle."
**Related:** too many connections (too many clients already), superuser (root account), pg_stat_activity (SHOW PROCESSLIST), connection pool
**Plain:** All normal places at the database are taken. The few left are kept for administrators.
**Simple:** A full car park still keeps two spaces for emergency vehicles.

### prepared statement does not exist (pooler conflict)
**Meaning:** A query tries to run a prepared statement that the current server connection never created. It is typical with a pooler in transaction mode that moves a client between connections, and is solved by pooler support for prepared statements, session mode or disabling them.
**Usage:** "Since we added PgBouncer in transaction mode the driver throws prepared statement does not exist."
**Related:** prepared statement, connection pooler, PgBouncer, session
**Plain:** The program refers to something it set up earlier, but its request landed on a different line where that was never done.
**Simple:** You tell a new barista "the usual", but the one who knows your order works another counter.

### canceling statement due to statement timeout
**Meaning:** PostgreSQL stopped a query because it ran longer than the statement_timeout setting. The cause may be a slow plan, a missing index or time spent waiting for a lock, which is worth checking before raising the limit.
**Usage:** "The report hits the statement timeout, run EXPLAIN before you just raise it."
**Related:** timeout, EXPLAIN, lock wait, index
**Plain:** The database gave up on a request because it took longer than allowed.
**Simple:** A quiz buzzer cuts you off when your time is up, even if you were nearly done.

### database is locked (SQLITE_BUSY)
**Meaning:** A SQLite error returned when a connection can't get the lock it needs because another one is using the database, usually writing. SQLite allows one writer at a time, so short transactions, a busy timeout and WAL mode reduce it.
**Usage:** "Set a busy timeout, otherwise the second writer fails immediately with database is locked."
**Related:** SQLite, write-ahead log (WAL), lock, timeout
**Plain:** Someone else is writing to the database file right now, so you have to wait your turn.
**Simple:** A guest book with one pen: while someone is writing, you can't.

### database disk image is malformed
**Meaning:** A SQLite error meaning the database file's internal structure is damaged. Possible causes include failing storage, copying the file during writes or broken file locking on network drives. PRAGMA integrity_check shows the extent, and restoring a backup is safest.
**Usage:** "The app crashes with database disk image is malformed, restore from last night's copy."
**Related:** SQLite, data corruption, SQLite backup (Online Backup API, VACUUM INTO), integrity check
**Plain:** The file holding the database is damaged and can no longer be read properly.
**Simple:** A book with torn and shuffled pages: the reader can't follow it anymore.

### could not resize shared memory segment (no space left on device)
**Meaning:** A PostgreSQL error when it can't get the shared memory it needs, often for parallel queries. In Docker the default /dev/shm of 64 MB is a common cause, fixed by a larger shm-size or by lowering parallelism.
**Usage:** "Only the big queries fail in the container, raise shm_size in the compose file."
**Related:** database in Docker (volume for data), parallel query, work_mem, disk full
**Plain:** The database ran out of a special memory area its helpers share, even if the disk has plenty of room.
**Simple:** A team shares a tiny whiteboard. The building is large, but that board is full.

### could not extend file
**Meaning:** A PostgreSQL error meaning a table or index file couldn't grow. The usual reason is a full disk or quota, and freeing or adding space is needed, never deleting database files such as WAL by hand.
**Usage:** "Could not extend file, the volume is completely full, grow it now."
**Related:** disk full, storage autoscaling, write-ahead log (WAL), table bloat
**Plain:** The database tried to write more data but there is no room left to put it.
**Simple:** A notebook has no blank pages left, so the next entry can't be written.

### cannot execute in a read-only transaction
**Meaning:** A write was attempted where only reads are allowed, such as on a standby replica, after a failover changed which server is primary, or in a session set to read-only.
**Usage:** "Inserts fail with read-only transaction, the connection string still points at the old primary."
**Related:** read replica, failover, primary database, transaction
**Plain:** You tried to change data on a connection that is only allowed to look.
**Simple:** A museum exhibit behind glass: you can view it but not rearrange it.

### cannot drop because other objects depend on it
**Meaning:** The database refuses to drop a table, column, type or schema that views, constraints or other objects still use. Adding CASCADE removes the dependents too, so read the listed objects before using it.
**Usage:** "Postgres won't drop the column because two views depend on it."
**Related:** view, constraint, DROP CASCADE, migration
**Plain:** You can't remove something that other parts of the database still rely on.
**Simple:** You can't remove a pillar while a balcony still rests on it.

### SSL connection required (no pg_hba.conf entry)
**Meaning:** The server has no rule that accepts this combination of client address, user, database and encryption, so it rejects the connection. With hosted databases, turning on SSL in the client often fixes it, otherwise the access rules need changing.
**Usage:** "No pg_hba.conf entry, no encryption: add sslmode=require to the connection string."
**Related:** pg_hba.conf, TLS, connection string, password authentication failed (access denied for user)
**Plain:** The database only accepts certain kinds of connections, often only encrypted ones. SSL is the older name for that encryption.
**Simple:** The guard lets you in only through the secured entrance, not the open side door.

### SQLSTATE (SQL error code)
**Meaning:** A five-character code defined by the SQL standard that classifies the outcome of a statement, such as 23505 for a unique violation in PostgreSQL. Code should check it rather than the message text, which can be translated or reworded.
**Usage:** "Catch SQLSTATE 40001 and retry, don't match on the error string."
**Related:** error handling, retry with backoff, duplicate key value violates unique constraint (duplicate entry), database driver
**Plain:** A short standard code that tells a program what kind of database error happened.
**Simple:** Airport codes stay the same whatever language the signs are in.

### packet too large (max_allowed_packet)
**Meaning:** A MySQL error raised when a single statement, row or result value exceeds max_allowed_packet. Huge multi-row inserts and large BLOBs are typical triggers, and the limit applies on both server and client.
**Usage:** "The import fails with packet too large, make the insert batches smaller."
**Related:** batch insert, BLOB, mysqldump single-transaction, server closed the connection unexpectedly (server has gone away)
**Plain:** One message to or from MySQL was bigger than the allowed size.
**Simple:** A parcel too big for the mail slot: either split it up or get a wider slot.

### sequence out of sync after import
**Meaning:** After rows were inserted with explicit IDs, the sequence that generates new IDs still points to lower numbers, so inserts hit duplicate key errors. Setting the sequence past the highest existing ID with setval fixes it.
**Usage:** "Every new signup fails since the import, the sequence is still at 1."
**Related:** sequence, duplicate key value violates unique constraint (duplicate entry), auto-increment, restore order (foreign keys during import)
**Plain:** The automatic numbering doesn't know that some numbers were already used by imported records.
**Simple:** A ticket machine restarts at number one while people holding tickets one to fifty are still in the room.

### socket file not found (can't connect through socket)
**Meaning:** A client tried to reach a local database through a Unix socket file that doesn't exist. The server may not be running, may create its socket in another directory or may run in a container, where connecting over TCP to 127.0.0.1 works.
**Usage:** "Can't connect through socket, try -h 127.0.0.1 since the database runs in Docker."
**Related:** Unix domain socket, localhost and port (5432, 3306), connection refused, database in Docker (volume for data)
**Plain:** The program looked for a local shortcut to the database and found it missing.
**Simple:** The connecting door between two rooms isn't where you expect, so you go around through the front entrance.

### ORA-00001 and ORA-00942
**Meaning:** Two frequent Oracle errors. ORA-00001 means a unique constraint was violated by a duplicate value. ORA-00942 means a table or view does not exist, which also happens when the user lacks privileges on it or omits the schema name.
**Usage:** "ORA-00942 in the test environment usually means the grant is missing, not the table."
**Related:** duplicate key value violates unique constraint (duplicate entry), relation does not exist (no such table), GRANT, schema
**Plain:** Two common Oracle database error numbers: one for "that value already exists", one for "I can't find that table".
**Simple:** "That locker number is already taken" and "there is no such room, at least not one you're allowed to see".

### column does not exist (unknown column)
**Meaning:** A query names a field the table doesn't have. Common causes are typos, a pending migration, a mixed-case name written without quotes, which PostgreSQL folds to lowercase, or double quotes used around a text value so it is read as an identifier.
**Usage:** "Unknown column? Use single quotes around that value, not double quotes."
**Related:** relation does not exist (no such table), migration, ambiguous column name, schema drift
**Plain:** The command asks for a field that the table doesn't have under that name.
**Simple:** Looking for a "nickname" box on a form that only has first name and last name.
