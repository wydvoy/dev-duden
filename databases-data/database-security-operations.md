# Database security and operations

Running, securing and looking after database servers.

### database server (database instance)
**Meaning:** The running database software that manages one or more databases, holds its memory and background processes and accepts client connections. The word server can also mean the machine it runs on.
**Usage:** "Restarting the instance drops every connection, warn the team first."
**Related:** localhost and port (5432, 3306), connection pool, configuration file, production database
**Plain:** The program that is always running, looks after the data and answers other programs' requests.
**Simple:** A librarian on duty: the books are the data, and every request goes through this one person at the desk.

### localhost and port (5432, 3306)
**Meaning:** The address a client uses to reach a database. localhost means the same machine, and the port picks the service, with 5432 the PostgreSQL default and 3306 the MySQL default. Inside a container, localhost means the container itself.
**Usage:** "Something else already uses 5432 on my laptop, so I mapped the container to 5433."
**Related:** connection string, connection refused, database server (database instance), database in Docker (volume for data)
**Plain:** "This computer" plus a door number: it tells a program where to find the database.
**Simple:** A building address and a flat number. Localhost is your own building, the port is which door to knock on.

### database in Docker (volume for data)
**Meaning:** Running a database in a container, with its data directory on a volume or mounted host folder. Without that, the data lives with the container and is lost or left behind when the container is removed.
**Usage:** "I ran compose down with -v and wiped the volume, there goes my local data."
**Related:** Docker volume, database server (database instance), container, backup schedule
**Plain:** The database runs in an isolated box that can be thrown away, so its data must be kept outside the box.
**Simple:** A rented workshop can be swapped any time, as long as your finished work is stored in your own cupboard.

### production database
**Meaning:** The database that serves the live application and holds real users' data. Changes to it are reviewed, backed up and monitored, and direct manual access is limited.
**Usage:** "Double check the prompt, you're connected to the production database."
**Related:** staging environment, least privilege, backup schedule, migration
**Plain:** The real database that actual customers depend on, not a practice copy.
**Simple:** Rehearsal can be messy, but this is the live show with the audience watching.

### managed database (DBaaS)
**Meaning:** A database run as a service, where the provider handles hardware, installation, patching and backups and offers failover. Schema design, queries, access rights and cost remain your job, and low-level server access is restricted.
**Usage:** "We pay more for the managed database so nobody gets paged for disk replacements."
**Related:** self-hosted database, Amazon RDS, automated snapshots in managed databases, parameter group (server configuration)
**Plain:** You rent a database and the company running it does the upkeep. DBaaS means database as a service.
**Simple:** Leasing a car with maintenance included: you still decide where to drive and how.

### self-hosted database
**Meaning:** A database you install and operate yourself on your own hardware or virtual machines. You get full control over versions, settings and extensions, and you are responsible for backups, updates, security and recovery.
**Usage:** "Self-hosted is cheaper on paper, until you count who restores it at night."
**Related:** managed database (DBaaS), backup schedule, database maintenance, database monitoring
**Plain:** You run the database on machines you control and take care of everything yourself.
**Simple:** Growing your own vegetables: you choose everything, and you also do all the watering.

### Amazon RDS
**Meaning:** Relational Database Service, AWS's managed service for engines such as PostgreSQL, MySQL, MariaDB, Oracle and SQL Server. It handles provisioning, backups, patching and optional standby instances, without shell access to the server in the standard offering.
**Usage:** "Enable Multi-AZ on the RDS instance before launch."
**Related:** managed database (DBaaS), Amazon Aurora, parameter group (server configuration), read replica
**Plain:** Amazon's rental service for common databases, where Amazon takes care of the machines.
**Simple:** A hotel for your database: room service and repairs included, but no rewiring the walls.

### parameter group (server configuration)
**Meaning:** In managed services such as Amazon RDS, a named set of engine settings applied to database instances in place of editing configuration files. Some changes take effect right away, while others wait for a reboot.
**Usage:** "The new max_connections value shows as pending reboot in the parameter group."
**Related:** Amazon RDS, postgresql.conf, reload vs restart, managed database (DBaaS)
**Plain:** A saved list of settings that a hosted database uses.
**Simple:** A settings profile on a shared printer: pick it for a machine and it behaves that way.

### postgresql.conf
**Meaning:** PostgreSQL's main configuration file, setting memory, connections, logging, replication and more. Some parameters apply on reload and others need a restart, and values set with ALTER SYSTEM are written to postgresql.auto.conf, which overrides it.
**Usage:** "I changed shared_buffers in postgresql.conf but forgot it needs a restart."
**Related:** pg_hba.conf, reload vs restart, parameter group (server configuration), my.cnf
**Plain:** The main settings file of a PostgreSQL database.
**Simple:** The control panel of a heating system, written down as a text file.

### pg_hba.conf
**Meaning:** PostgreSQL's host-based authentication file. Each line states which users may connect to which databases from which addresses and how they authenticate. The first matching line wins, and changes apply after a reload.
**Usage:** "A broad reject line sits above your rule in pg_hba.conf, so yours never matches."
**Related:** password authentication failed (access denied for user), SSL connection required (no pg_hba.conf entry), postgresql.conf, TLS
**Plain:** The guest list of a PostgreSQL server: who may come in, from where and with what proof.
**Simple:** A doorman reads the list from the top and acts on the first line that fits you.

### my.cnf
**Meaning:** The option file for MySQL and MariaDB, with sections for the server and client programs. It sets things such as buffer pool size, connection limits and logging, and several files may be read in a fixed order.
**Usage:** "There's a second my.cnf in the home directory overriding your setting."
**Related:** postgresql.conf, InnoDB buffer pool, reload vs restart, MySQL
**Plain:** The settings file of a MySQL database.
**Simple:** A preferences file: the database reads it when it starts to know how to behave.

### reload vs restart
**Meaning:** A reload makes a running database reread its configuration without dropping connections. A restart stops and starts the server, cutting connections and emptying memory caches, and is required for settings fixed at startup.
**Usage:** "That change only needs a reload, no downtime."
**Related:** postgresql.conf, pg_hba.conf, downtime, parameter group (server configuration)
**Plain:** Either the database picks up new settings while running, or it has to be turned off and on again.
**Simple:** Adjusting the car radio while driving versus switching off the engine to change the battery.

### instance size (instance class)
**Meaning:** The amount of processor, memory and network capacity chosen for a database server. It affects how much data fits in memory, how many queries run at once and sometimes default connection limits, and changing it usually involves a restart.
**Usage:** "The working set no longer fits in memory, move up one instance class."
**Related:** vertical scaling, burstable instance (CPU credits), buffer pool, database monitoring
**Plain:** How big a computer the database runs on.
**Simple:** Choosing a van: a bigger one carries more at once and costs more to rent.

### burstable instance (CPU credits)
**Meaning:** A low-cost server type with a modest baseline CPU share that can run faster for a while by spending credits earned during quiet periods. A database under sustained load can run out and slow sharply, or incur extra charges in unlimited modes.
**Usage:** "The database crawls every afternoon because the CPU credits run out."
**Related:** instance size (instance class), database CPU at 100 percent, database monitoring, throttling
**Plain:** A cheap server that can sprint for a short time but must then go slow. CPU is the processor.
**Simple:** A phone's data allowance at full speed: use it up and everything crawls until it refills.

### storage autoscaling
**Meaning:** A managed database feature that enlarges the disk automatically when free space runs low, up to a configured maximum. It prevents many disk full outages, though disks often can't shrink again and sudden growth can still outrun it.
**Usage:** "Autoscaling grew the volume overnight, something is writing a lot more than usual."
**Related:** disk full, managed database (DBaaS), could not extend file, database monitoring
**Plain:** The database's storage gets bigger by itself before it runs out of room.
**Simple:** A shelf that adds a new board when it's nearly full, until it reaches the ceiling.

### disk full
**Meaning:** No free space is left for a database's data, logs or temporary files, so writes fail and the server may stop. Common causes include log files that aren't archived or removed, forgotten replication slots, bloat and large temporary results.
**Usage:** "The disk filled up with WAL because an old replication slot was never dropped."
**Related:** storage autoscaling, write-ahead log (WAL), replication slot, could not extend file
**Plain:** There is no room left to save anything, so the database can no longer accept changes.
**Simple:** A stuffed mailbox: new letters bounce until someone clears space.

### minor version update
**Meaning:** A release within the same major database version that delivers bug and security fixes and normally keeps the data format. It usually needs only new software and a restart, but the release notes should still be read.
**Usage:** "Schedule the minor update for tonight, it's a restart and done."
**Related:** major version upgrade, end of life (EOL), reload vs restart, maintenance window
**Plain:** A small update that fixes problems without changing how your data is stored.
**Simple:** A car recall repair: same car, a faulty part replaced during a short visit.

### end of life (EOL)
**Meaning:** The date after which a database version gets no more regular bug or security fixes from its maintainers. Managed services may force upgrades or charge for extended support, so upgrades should be planned well ahead.
**Usage:** "Our Postgres version reaches end of life this year, put the upgrade on the roadmap."
**Related:** major version upgrade, minor version update, security patch, extended support
**Plain:** The point where a software version is no longer repaired, even if new problems are found.
**Simple:** A car model for which spare parts are no longer made: it still drives, but faults stay unfixed.

### database monitoring
**Meaning:** Continuously collecting and alerting on a database's health, such as connections, query latency, CPU, memory, disk space, replication lag and errors. Trends show problems before users notice them.
**Usage:** "Monitoring flagged the connection count climbing an hour before the outage."
**Related:** database metrics exporter (postgres_exporter), slow query log, alerting, Percona Monitoring and Management (PMM)
**Plain:** Keeping a constant eye on how the database is doing and raising an alarm when something looks wrong.
**Simple:** A car dashboard: fuel and temperature warnings appear before you're stranded.

### pg_stat_activity (SHOW PROCESSLIST)
**Meaning:** A live view of database connections: pg_stat_activity in PostgreSQL and SHOW PROCESSLIST in MySQL. It shows each session's user, state and current or last statement, which helps find long-running, waiting or idle connections.
**Usage:** "Check pg_stat_activity for sessions idle in transaction."
**Related:** pg_locks, session, idle in transaction, database monitoring
**Plain:** A list of who is connected to the database right now and what each one is doing.
**Simple:** A control tower's board showing every plane and whether it is moving, waiting or parked.

### pg_locks
**Meaning:** A PostgreSQL system view listing locks held and awaited by running processes. Combined with pg_stat_activity or the function pg_blocking_pids, it shows which session is blocking which.
**Usage:** "The migration hangs, pg_locks shows an old transaction holding the table."
**Related:** pg_stat_activity (SHOW PROCESSLIST), lock, deadlock, lock wait
**Plain:** A list showing which database tasks have reserved something and which are waiting for it.
**Simple:** A sign-out sheet for meeting rooms, showing who holds each room and who is waiting.

### database metrics exporter (postgres_exporter)
**Meaning:** A small service that reads a database's statistics and publishes them in a format monitoring systems collect, such as postgres_exporter for Prometheus. It should connect with a limited, read-only monitoring account.
**Usage:** "The dashboard is empty because the exporter lost its database password."
**Related:** Prometheus TSDB, database monitoring, least privilege, metrics
**Plain:** A translator that takes the database's internal numbers and hands them to the monitoring system.
**Simple:** A meter reader who notes the numbers and sends them to the office that draws the charts.

### Percona Monitoring and Management (PMM)
**Meaning:** An open-source platform for monitoring MySQL, PostgreSQL and MongoDB, with agents collecting metrics and query statistics into a central server with ready-made dashboards and query analysis.
**Usage:** "PMM's query analytics shows that one update dominates the load."
**Related:** database monitoring, database metrics exporter (postgres_exporter), Percona Toolkit, slow query log
**Plain:** A free monitoring system that shows how several kinds of databases are performing.
**Simple:** One control room with screens for every machine in the plant.

### error log (server log)
**Meaning:** The file or stream where a database server records startup and shutdown, errors, warnings, crashes and, if configured, slow queries and connections. It is usually the first place to look when the database misbehaves.
**Usage:** "The server log says it was killed during a checkpoint, look at memory."
**Related:** slow query log, pgBadger, database monitoring, log rotation
**Plain:** The database's diary of problems and important events.
**Simple:** A ship's logbook: when something goes wrong, you read back what happened just before.

### database maintenance
**Meaning:** Routine work that keeps a database healthy: refreshing planner statistics, cleaning up dead space, rebuilding bloated indexes, checking integrity, testing backups and applying updates. Much of it is automated but still needs watching.
**Usage:** "Queries got slow because autovacuum fell behind, that's maintenance we should monitor."
**Related:** VACUUM, ANALYZE, minor version update, maintenance window
**Plain:** The regular chores that keep a database fast and safe.
**Simple:** Servicing a bike: oil the chain and check the brakes before something squeaks or fails.

### database CPU at 100 percent
**Meaning:** The database server's processors are fully busy, so queries queue and slow down. Typical causes are missing indexes, bad execution plans, sudden traffic or very frequent repeated queries, which statistics views help identify.
**Usage:** "CPU is pegged, pull the top queries by total time before resizing."
**Related:** EXPLAIN, index, pg_stat_activity (SHOW PROCESSLIST), burstable instance (CPU credits)
**Plain:** The database's processor is working flat out and everything has to wait. CPU is the part that does the computing.
**Simple:** One clerk reading every page of every file for each question, while the queue grows. A good index would help.

### out of memory killer (OOM kill)
**Meaning:** A Linux mechanism that terminates a process when the system or container runs short of memory. A killed database drops connections and must recover from its log, so memory settings and connection counts should leave headroom.
**Usage:** "Postgres didn't crash on its own, the kernel OOM-killed a backend."
**Related:** work_mem, crash recovery, container memory limit, database server (database instance)
**Plain:** When the computer runs out of memory, it forcibly stops a program to save itself, and that can be the database.
**Simple:** An overloaded boat is sinking, so the crew throws the heaviest crate overboard. The boat is saved, but that crate may have been the important one.

### health check (readiness query)
**Meaning:** A lightweight test, such as SELECT 1, that confirms a database accepts connections and answers queries. Orchestrators and load balancers use it, and it doesn't prove that the schema, data or write access are in order.
**Usage:** "The container is up but the readiness query fails, so the app waits."
**Related:** database in Docker (volume for data), failover, connection pool, database monitoring
**Plain:** A quick "are you there?" question to see if the database can respond.
**Simple:** Knocking on a door and hearing "yes" shows someone is home, not that the whole house is in order.

### least privilege
**Meaning:** Giving each database account only the rights it needs, for example read access for reporting and no schema changes for the application. It limits the damage from bugs, mistakes, leaked credentials or SQL injection.
**Usage:** "The reporting tool only needs SELECT on three views, don't give it the owner role."
**Related:** GRANT, application user vs migration user, superuser (root account), SQL injection
**Plain:** Everyone gets exactly the access their job requires and nothing more.
**Simple:** A dog walker gets a key to the front door, not to the safe.

### superuser (root account)
**Meaning:** A database account that bypasses nearly all permission checks, such as postgres in PostgreSQL or root in MySQL. It is meant for administration, and applications should never connect with it.
**Usage:** "The app connects as postgres, so one injection would own the whole server."
**Related:** least privilege, application user vs migration user, role, SQL injection
**Plain:** The account that can do anything to the database. Programs used every day shouldn't sign in with it.
**Simple:** A master key opens every door in the building, so you don't hand it to the delivery driver.

### application user vs migration user
**Meaning:** Using two database accounts: one with only data access for the running application, and one allowed to change the schema, used during deployments. A compromised or buggy application then can't drop or alter tables.
**Usage:** "Run migrations with the owner role and let the service connect with the restricted one."
**Related:** least privilege, migration, permission denied for table, GRANT
**Plain:** One login for everyday reading and saving, and a separate, stronger one for changing how the database is built.
**Simple:** Shop staff can restock the shelves, but only the contractor may move walls.

### read-only user
**Meaning:** A database account that may run SELECT queries on chosen tables but has no right to insert, update, delete or change structure. It is typically given to reporting tools, analysts and people looking into problems, so that a wrong statement can't damage data.
**Usage:** "Connect the dashboard with the read-only user, it has no business writing to the orders table."
**Related:** least privilege, GRANT, role, read replica
**Plain:** An account that can look at the stored data but can't change or delete anything.
**Simple:** A visitor at a museum may look at every painting in the open rooms, but may not move or repaint any of them.

### default privileges
**Meaning:** Rules that grant permissions automatically on objects created later, such as new tables in a schema. In PostgreSQL they are set with ALTER DEFAULT PRIVILEGES and apply only to objects created by the role named there, by default the one running the command.
**Usage:** "The new table isn't visible to reporting because the default privileges were set for a different owner than the migration user."
**Related:** GRANT, role, schema, table owner
**Plain:** A setting that says who gets access to things that don't exist yet, so nobody has to grant it by hand each time.
**Simple:** A building rule that every new door automatically opens for the cleaning team, as long as the usual locksmith installed it.

### service account
**Meaning:** A database login used by an application, job or tool rather than a person. Each one should get only the permissions its task needs, so that queries can be traced to their source and one leaked password doesn't open everything.
**Usage:** "Don't let the importer share the web app's login, give it its own service account."
**Related:** least privilege, role, password rotation, query auditing
**Plain:** An account made for a program instead of a human, so the program can sign in to the database.
**Simple:** A delivery robot gets its own key card that opens only the loading dock, not a copy of the manager's card.

### password rotation
**Meaning:** Replacing a database password while applications keep running. A common method uses two valid credentials: create or update the second one, switch the applications over, confirm the old one is unused, then disable it.
**Usage:** "We rotate with two users, so there's never a moment where the app holds a password the database rejects."
**Related:** secrets management, service account, connection pool, IAM database authentication
**Plain:** Changing the password a program uses to reach the database, without the program going offline.
**Simple:** Before a lock is replaced, everyone gets the new key while a second door with the old lock still lets them in.

### secrets management (vault)
**Meaning:** Keeping database passwords, connection strings and keys in a protected store instead of in code or config files. Applications fetch them at runtime, access is logged, and some vaults issue short-lived database credentials on request.
**Usage:** "The connection password was committed to the repo, so move it to the vault and rotate it today."
**Related:** password rotation, environment variable, service account, encryption at rest
**Plain:** Storing passwords in one guarded place and handing them to programs only when needed, instead of writing them into the code.
**Simple:** Instead of taping the safe code inside every cupboard, staff ask a guard, who notes who asked.

### environment variable (DATABASE_URL)
**Meaning:** A setting passed to an application from its surroundings, often named DATABASE_URL and holding the driver, user, password, host, port and database name in one string. The same build can then point to a local, test or production database.
**Usage:** "Check DATABASE_URL before running the migration, I don't want it hitting production."
**Related:** connection string, secrets management, staging environment, TLS connection
**Plain:** A note handed to the program when it starts that tells it where the database is and how to sign in.
**Simple:** The same courier gets a different address slip each morning and drives to whatever is written on it.

### TLS connection (sslmode)
**Meaning:** An encrypted link between database client and server. In PostgreSQL the sslmode setting decides how strict the client is: require only insists on encryption in the usual setup, while verify-full also checks the server certificate and host name.
**Usage:** "Set sslmode to verify-full, otherwise we encrypt but might be talking to the wrong server."
**Related:** certificate, connection string, SCRAM-SHA-256, private network access
**Plain:** TLS (Transport Layer Security) scrambles data on its way to the database. Stricter settings also check that the server is really the right one.
**Simple:** A sealed envelope keeps others from reading the letter, but you still want to check you gave it to the real recipient.

### SCRAM-SHA-256
**Meaning:** PostgreSQL's recommended password authentication method. Client and server prove knowledge of the password through a challenge exchange without sending the password itself, and the server stores a salted verifier instead of the password.
**Usage:** "That old driver can't do SCRAM-SHA-256, upgrade it before we switch pg_hba.conf away from md5."
**Related:** pg_hba.conf, TLS connection, password hashing, md5 authentication
**Plain:** A safer way of logging in where the program proves it knows the password without ever sending it over.
**Simple:** You prove you know a locker combination by solving a fresh puzzle only its owner could solve, without saying the numbers aloud.

### IAM database authentication
**Meaning:** Signing in to a cloud database with a cloud identity instead of a stored password. IAM (identity and access management) permissions decide who may connect, and the client uses a short-lived token in place of a password.
**Usage:** "With IAM database authentication there's no password in the config to leak, the instance role is enough."
**Related:** service account, secrets management, access control (RBAC), TLS connection
**Plain:** The cloud provider vouches for who you are and hands out a pass that soon expires, so no fixed database password is needed.
**Simple:** Instead of a permanent house key, the front desk prints a visitor badge that stops working after a few minutes.

### encryption at rest
**Meaning:** Encrypting data files, logs and backups on disk so that a stolen drive or copied snapshot is unreadable without the keys. It does not protect against someone who can log in to the running database, because queries return decrypted data.
**Usage:** "Encryption at rest is enabled, but it won't help if the app's password leaks."
**Related:** transparent data encryption (TDE), envelope encryption, TLS connection, key management service
**Plain:** The stored files are scrambled, so someone who steals the disk can't read them.
**Simple:** A diary written in code is useless to a burglar, yet anyone who asks its owner politely and is trusted still hears the contents.

### transparent data encryption (TDE)
**Meaning:** A database feature that encrypts data and log files as they are written and decrypts them as they are read, without changes to applications or queries. SQL Server and Oracle include it. It protects files and backups, not what a logged-in user can query.
**Usage:** "Back up the TDE certificate too, or nobody can restore that database on another server."
**Related:** encryption at rest, envelope encryption, master key, backup
**Plain:** The database scrambles its own files automatically, and the programs using it don't notice any difference.
**Simple:** A filing cabinet that locks every paper as you drop it in and unlocks it when you, signed in, ask for it.

### envelope encryption
**Meaning:** Encrypting data with a data key and then encrypting that key with a master key held in a key management service. The database stores only the wrapped data key, so rotating the master key means rewrapping keys rather than reencrypting all the data.
**Usage:** "Each tenant gets its own data key, wrapped with the master key in the KMS."
**Related:** key management service, encryption at rest, transparent data encryption (TDE), crypto-shredding
**Plain:** Data is locked with one key, and that key is itself locked away with a second, better guarded key.
**Simple:** Each locker key sits in one small safe. To tighten security you change the safe's code, not every locker.

### blind index (searchable encryption)
**Meaning:** An extra column holding a keyed hash of an encrypted value, so the database can find exact matches without seeing the plain text. It does not support ranges or partial search, and it reveals which rows share the same value.
**Usage:** "Add a blind index on the email so login can look it up without decrypting every row."
**Related:** column-level encryption, HMAC, encryption at rest, data masking
**Plain:** A secret fingerprint stored next to scrambled data, so you can find an exact entry without unscrambling everything.
**Simple:** Coats are sealed in bags, each tagged with a secret code made from the owner's name. The same name always gives the same tag.

### password hashing in databases (bcrypt, Argon2)
**Meaning:** Storing a deliberately slow, salted hash of each user's password instead of the password. At login the entered password is hashed the same way and compared, so a leaked table doesn't directly reveal passwords and guessing them is expensive.
**Usage:** "The users table has a password_hash column with Argon2, there's no way for support to read anyone's password."
**Related:** salt, Argon2, bcrypt, credential stuffing
**Plain:** The database keeps only a scrambled fingerprint of your password that can't be turned back, and computing it is slow on purpose.
**Simple:** A baker can compare two cakes made from the same recipe, but can't turn a cake back into eggs and flour.

### dynamic data masking
**Meaning:** Hiding or partly replacing column values in query results according to who is asking, while the stored data stays unchanged. Some databases offer it natively. It limits casual exposure but can often be worked around by someone free to write arbitrary queries.
**Usage:** "Support sees only the last four digits thanks to dynamic data masking on the phone column."
**Related:** column-level permissions, view, access control (RBAC), data anonymization
**Plain:** Different people see different amounts of the same stored value. The real data isn't altered.
**Simple:** A receipt shows only the last digits of your card, although the bank still has the full number.

### access control (RBAC)
**Meaning:** Deciding what each database login may do by granting privileges to roles and assigning roles to users or applications. RBAC (role-based access control) covers actions such as reading a table, writing rows, running functions or changing structure.
**Usage:** "Grant SELECT to the reporting role, then add the analysts to it instead of granting each one."
**Related:** role, GRANT, least privilege, row-level security
**Plain:** Permissions are attached to job roles, and people or programs get the roles they need.
**Simple:** A new nurse gets the nurse badge, which already opens the right rooms. Nobody programs each door for them.

### public database exposure (open port)
**Meaning:** A database server reachable from the whole internet, usually through an open default port, often by mistake in a firewall or container setting. Scanners find such servers quickly, and weak or missing authentication then leads to theft or ransom of the data.
**Usage:** "The container publishes 5432 on all interfaces, that's a public database until we bind it to localhost."
**Related:** firewall rule, private network access, bastion host, authentication
**Plain:** The database can be reached by anyone on the internet, although only your own programs should get to it.
**Simple:** The stockroom door opens straight onto the street, so every passer-by can try the handle.

### private network access (VPC, IP allowlist)
**Meaning:** Limiting who can even open a connection to the database, by placing it in a private network such as a VPC (virtual private cloud) or by accepting only listed IP addresses. It works alongside authentication and does not replace it.
**Usage:** "The database has no public address, only services inside the VPC can reach it."
**Related:** firewall rule, bastion host, public database exposure, TLS connection
**Plain:** Only chosen computers can reach the database at all, before any password is asked.
**Simple:** An office intercom that only rings from phones inside the building. Callers from outside never get through.

### bastion host (SSH tunnel to database)
**Meaning:** A hardened, monitored server that is the only way from outside into the network holding a private database. People open an SSH (Secure Shell) tunnel through it, so their local client connects as if the database were on their own machine.
**Usage:** "Open the tunnel through the bastion, then point your SQL client at localhost port 5433."
**Related:** SSH tunnel, private network access, port forwarding, audit log
**Plain:** One guarded stepping-stone computer that lets approved people reach a database hidden from the internet.
**Simple:** To reach the vault you pass through one watched lobby. There is no other door from the street.

### database firewall
**Meaning:** A proxy or add-on that inspects database traffic and blocks connections or statements that break its rules, such as an unexpected query shape from the web application. It is an extra layer and does not replace permissions or parameterized queries.
**Usage:** "The database firewall flagged a query the app has never sent before, check if it's an injection attempt."
**Related:** SQL injection, query allowlist, database proxy, audit log
**Plain:** A filter in front of the database that turns away suspicious requests.
**Simple:** A doorman who lets the regular delivery orders through and stops one that looks nothing like any before it.

### query auditing (pgAudit)
**Meaning:** Recording which account ran which statements, and when, for investigations and compliance. pgAudit is a PostgreSQL extension that adds detailed audit entries by statement class or object to the server log. Logs can contain sensitive values and need protection.
**Usage:** "Enable pgAudit for DDL and role changes, logging every SELECT would fill the disk."
**Related:** audit log, statement logging, access control (RBAC), break-glass account
**Plain:** The database keeps a record of who did what, so important actions can be checked later.
**Simple:** A sign-out sheet for the equipment room: name, time and what was taken.

### SECURITY DEFINER
**Meaning:** A function or procedure option that makes the code run with its owner's permissions instead of the caller's. It lets users perform one narrow action they couldn't do directly, but needs a fixed search_path and careful input handling to avoid abuse.
**Usage:** "Make the reset function SECURITY DEFINER and set its search_path, then revoke execute from PUBLIC."
**Related:** SECURITY INVOKER, search_path, stored procedure, privilege escalation in databases
**Plain:** A saved piece of database code that borrows its creator's rights while it runs, whoever starts it.
**Simple:** A vending machine is stocked with the manager's key, but customers only get the one snack the button allows.

### privilege escalation in databases
**Meaning:** An account gaining rights it was never meant to have, for example through a SECURITY DEFINER function with an unsafe search_path, overly broad role memberships or an application connecting as superuser. Reviewing grants, roles and audit logs helps prevent and notice it.
**Usage:** "The app role can create functions in the same schema a definer function searches, that's a privilege escalation risk."
**Related:** SECURITY DEFINER, least privilege, superuser, query auditing
**Plain:** Someone with limited access finds a gap that gives them much more power over the database.
**Simple:** A guest pass that can print new passes, including ones for the server room.

### break-glass account
**Meaning:** A highly privileged database login kept sealed for emergencies, such as when normal sign-in is broken during an outage. Using it raises an alert, is recorded closely and is followed by a review and a new password.
**Usage:** "Single sign-on is down, so we're using the break-glass account and logging every command."
**Related:** least privilege, query auditing, password rotation, database incident
**Plain:** An emergency master login that is rarely touched and always noticed when someone uses it.
**Simple:** The fire axe behind glass: anyone in an emergency can take it, but the broken pane shows that somebody did.

### read-only mode
**Meaning:** A state in which a database or application accepts reads but rejects changes, used during migrations, failovers or when storage is nearly full. Some databases switch to it by themselves to protect data, and applications should report this clearly to users.
**Usage:** "Put the shop in read-only mode during the cutover so no new orders land in the old database."
**Related:** maintenance window, cutover, read replica, failover
**Plain:** For a while you can still look things up, but nothing can be saved or changed.
**Simple:** A shop doing stocktaking lets you browse the shelves while the till stays closed.

### database incident
**Meaning:** An unplanned database problem, such as an outage, lost or corrupted data, or a severe slowdown, that needs a coordinated response. Teams assign an owner, limit further damage, restore service and write down causes and follow-up work afterwards.
**Usage:** "Declare a database incident, writes are timing out for everyone and we need one person coordinating."
**Related:** runbook, failover, point-in-time recovery, postmortem
**Plain:** Something goes badly wrong with the stored data or its speed, and a team has to act together to fix it.
**Simple:** A burst pipe in a building: one person directs, the water gets shut off, repairs follow, then the cause is examined.

### database cost (idle instance, storage bill)
**Meaning:** What running a database costs: compute, storage, disk operations, data transfer, backups and extra replicas. Common waste includes oversized or idle instances, forgotten test databases, old snapshots and queries that read far more data than needed.
**Usage:** "That test instance has had no connections for a month and it's still on the bill."
**Related:** egress cost, autoscaling, read replica, backup retention
**Plain:** The money paid for the computer, the space and the copies that keep the data available.
**Simple:** A rented storage unit charges every month, even if you never open the door.

### egress cost
**Meaning:** A cloud provider's charge for data leaving a region or its network. For databases it appears with cross-region replicas, off-cloud backups, large exports and applications hosted elsewhere that pull big result sets.
**Usage:** "Keep the app in the same region as the database, or the egress cost will surprise us."
**Related:** database cost, cross-region replication, data export, network latency
**Plain:** A fee for moving your data out of where it is stored.
**Simple:** A warehouse that takes goods in for free but charges for every box you send out.
