# Transactions & Isolation

How work is grouped, made atomic, isolated from concurrent work, and coordinated across systems when it cannot be one local transaction.

---

### transaction
**Meaning:** A bounded unit of work whose writes are atomic and isolated, ending in commit (all applied) or rollback (none applied).
**Usage:** "Open a transaction before the balance check and commit right after the ledger write."
**Related:** atomicity, commit, rollback
**Plain:** A group of database changes treated as one unit. Either all of them take effect when it finishes, or none do if it is cancelled, and others don't see half-done work.
**Simple:** Moving money between your accounts: the money leaves one and arrives in the other, or neither happens.

### commit
**Meaning:** The act of making a transaction's changes durable and visible to other transactions, at the chosen isolation level.
**Usage:** "The commit failed because the check constraint fired at flush time."
**Related:** transaction, rollback, durability
**Plain:** Finishing a transaction so its changes are saved for good and other users can now see them.
**Simple:** You press Send on an email: until then it's a draft only you see, afterwards it's delivered.

### rollback
**Meaning:** Abandoning a transaction and discarding all its writes, restoring the state from before it began.
**Usage:** "Any exception rolls back the whole batch, not just the bad row."
**Related:** transaction, commit, savepoint
**Plain:** Cancelling a transaction and throwing away all its changes, so the data looks exactly as it did before the transaction started.
**Simple:** Halfway through rearranging furniture, you give up and put every piece back where it was.

### savepoint
**Meaning:** A named partial point inside a transaction to which work can be rolled back without abandoning earlier changes.
**Usage:** "Wrap each import file in its own savepoint so one bad file does not lose the rest."
**Related:** rollback, transaction, atomicity
**Plain:** A named marker inside a transaction. You can undo work back to that marker while keeping the changes made before it.
**Simple:** In a video game you hit a checkpoint mid-level; dying sends you back there, not to the start.

### isolation level
**Meaning:** A named strength of isolation (read uncommitted, read committed, repeatable read, serializable) trading anomalies prevented against contention cost.
**Usage:** "We run read committed everywhere and serializable only for the ledger job."
**Related:** isolation, repeatable read, serializable
**Plain:** A named setting for how strictly transactions running at the same time are kept from seeing each other's work. Stricter settings prevent more mix-ups but cause more waiting.
**Simple:** A shared whiteboard where you choose: peek at others' half-written notes, or only see notes once they're finished.

### read uncommitted
**Meaning:** The weakest isolation level: a transaction can see other transactions' uncommitted changes, risking dirty reads.
**Usage:** "Never use read uncommitted for money, it reads writes that may roll back."
**Related:** isolation level, dirty read, read committed
**Plain:** The loosest setting for keeping transactions apart. One transaction can see changes another hasn't finished yet, which might later be cancelled.
**Simple:** You read a friend's message while they're still typing it, and then they delete it without sending.

### dirty read
**Meaning:** Reading data written by a transaction that later commits or rolls back, so the read value may never have officially existed.
**Usage:** "A dirty read showed a balance that disappeared on rollback."
**Related:** read uncommitted, isolation, phantom read
**Plain:** Reading a value written by a transaction that hasn't finished yet. If that transaction is cancelled, the value you read never officially existed.
**Simple:** You see a sale price on a shelf tag the clerk is still writing, then the manager cancels the sale.

### read committed
**Meaning:** An isolation level guaranteeing each statement sees only committed data as of the statement start, preventing dirty reads but allowing non-repeatable reads.
**Usage:** "Read committed is the default and fits most of our OLTP work."
**Related:** isolation level, non-repeatable read, dirty read
**Plain:** A setting where every statement sees only changes that were already finished when it began. You never see half-done work, but data can change between two reads.
**Simple:** Each time you check the scoreboard, you only see goals the referee has confirmed, but new goals may appear between two checks.

### non-repeatable read
**Meaning:** The anomaly where re-reading the same row in one transaction returns a different value because another transaction committed an update between reads.
**Usage:** "Non-repeatable read broke the two-step price check outside a snapshot."
**Related:** read committed, repeatable read, snapshot isolation
**Plain:** A problem where reading the same row twice in one transaction gives two different values, because another transaction saved a change in between.
**Simple:** You check a concert ticket price, look away, and when you check again before paying, the price has gone up.

### repeatable read
**Meaning:** An isolation level guaranteeing a transaction sees a stable snapshot of rows it has read, preventing non-repeatable reads but not necessarily phantoms.
**Usage:** "Repeatable read keeps the account balance stable for the whole transfer."
**Related:** isolation level, snapshot isolation, phantom read
**Plain:** A setting where rows a transaction has already read stay the same for the rest of that transaction. New matching rows from others may still appear.
**Simple:** Your shopping cart locks each item's price when you add it, so the prices stay put until checkout.

### phantom read
**Meaning:** The anomaly where a transaction re-running a range query sees rows inserted or deleted by a concurrent transaction.
**Usage:** "A phantom read let a second transaction insert a duplicate code in the same range."
**Related:** repeatable read, serializable, snapshot isolation
**Plain:** A problem where running the same range search twice in one transaction finds rows that appeared or vanished, because another transaction added or removed them.
**Simple:** You count six people in a meeting room, glance down, count again, and now there are seven.

### serializable
**Meaning:** The strongest isolation level, making concurrent execution equivalent to some sequential order, with the highest contention and retry cost.
**Usage:** "Serialize the allocation job, contention there is cheaper than a wrong allocation."
**Related:** isolation level, phantom read, predicate lock
**Plain:** The strictest setting: transactions running at the same time end up with the same result as if they ran one after another. It needs the most waiting and retrying.
**Simple:** One shared bathroom key: everyone gets the same result as a single-file queue, even if some must try again.

### snapshot isolation
**Meaning:** Isolation based on a transaction reading a consistent snapshot taken at its start, writing only if its conflicting writes have not changed since.
**Usage:** "Snapshot isolation gives readers an old consistent view while writers proceed."
**Related:** MVCC, repeatable read, write skew
**Plain:** Each transaction reads from a frozen picture of the data taken when it began. It may only save a change if nobody else has changed the same data since.
**Simple:** You plan from a photo of the fridge; if someone ate the same eggs meanwhile, your omelet plan gets rejected.

### MVCC (multi-version concurrency control)
**Meaning:** Storing multiple versions of each row so readers never block writers and writers never block readers, governed by transaction timestamps.
**Usage:** "MVCC lets the report read last week's rows while the import writes new ones."
**Related:** snapshot isolation, visibility map, vacuum
**Plain:** A database keeps several versions of each row, tagged by when they were written. Readers see an older version while writers make new ones, so neither waits for the other.
**Simple:** A wiki shows you the page as it was when you opened it, while someone else edits a newer version.

### write skew
**Meaning:** An anomaly under snapshot isolation where two transactions read the same state and each updates disjoint rows, jointly violating a constraint neither breaks alone.
**Usage:** "Write skew let both doctors go off shift because each read 'two on call'."
**Related:** snapshot isolation, serializable, isolation level
**Plain:** Two transactions read the same data, each changes a different row, and together they break a rule neither broke alone. This can happen when each works from its own frozen view.
**Simple:** Two on-call doctors each see the other on duty, both sign off, and now nobody is on call.

### lost update
**Meaning:** The anomaly where two transactions read the same row, and the second commit silently overwrites the first transaction's update.
**Usage:** "A lost update overwrote the counter because both writers read the same value."
**Related:** optimistic locking, pessimistic locking, version column
**Plain:** Two transactions read the same row and both update it. The second save quietly replaces the first one's change, which disappears.
**Simple:** Two people edit the same shared note; one saves, then the other saves and wipes out the first edit.

### deadlock
**Meaning:** A cycle of transactions each waiting for a lock held by the next, resolved by aborting one victim.
**Usage:** "The two jobs updated orders then items in opposite order and deadlocked."
**Related:** lock contention, deadlock victim, deadlock detection
**Plain:** Two or more transactions each wait for a lock the next one holds, in a loop, so none can continue. The database cancels one to break the loop.
**Simple:** Two cars meet on a one-lane bridge, each waiting for the other to back up first.

### deadlock victim
**Meaning:** The transaction chosen by the engine to abort and roll back to break a deadlock, usually the cheapest to restart.
**Usage:** "Our job happened to be the deadlock victim, so the retry loop reran it."
**Related:** deadlock, retry, rollback
**Plain:** The transaction the database picks to cancel and undo so a deadlock can end, usually the one cheapest to restart.
**Simple:** At a four-way standstill, one driver is waved back so the others can pass, and then they try again.

### deadlock detection
**Meaning:** Engine machinery that periodically builds the wait-for graph and aborts a transaction when it finds a cycle.
**Usage:** "Enable deadlock detection alerts, repeated victims mean a lock-order bug."
**Related:** deadlock, deadlock victim
**Plain:** The database regularly maps which transaction is waiting on which. When it finds a loop of waiting, it cancels one transaction to break it.
**Simple:** A teacher spots three kids each waiting for the next to hand over a marker, and makes one kid go first.

### row lock (exclusive lock, shared lock)
**Meaning:** A per-row lock: exclusive blocks other writers, shared allows concurrent readers but blocks writers.
**Usage:** "Take a row lock with SELECT FOR UPDATE so the balance cannot change underneath us."
**Related:** pessimistic locking, lock contention, table lock
**Plain:** A lock on one row. An exclusive lock blocks everyone else from changing or locking it; a shared lock lets many read but blocks changes.
**Simple:** A library book: many people can read it in the reading room, but only one can take it home to write notes in.

### table lock
**Meaning:** A lock covering a whole table, cheap to acquire but blocking many writers; common during DDL and bulk operations.
**Usage:** "The ALTER took a table lock and queued every writer behind it."
**Related:** row lock, lock contention, exclusive lock
**Plain:** A lock on a whole table at once. It's quick to take but blocks many others from writing, and is common during structure changes or big batch jobs.
**Simple:** Closing the entire supermarket to restock one aisle, so every shopper waits outside.

### optimistic locking
**Meaning:** Concurrency control by version check: an update succeeds only if the row version read earlier is still current, otherwise the caller retries.
**Usage:** "Use optimistic locking on the profile row and surface a conflict to the user."
**Related:** pessimistic locking, version column, lost update
**Plain:** Working without locks, then checking a version number when saving. The save only works if the row hasn't changed since you read it; otherwise you try again.
**Simple:** Two people edit a shared doc; the second to save gets told "this changed since you opened it, please review".

### pessimistic locking
**Meaning:** Concurrency control by acquiring a lock up front and holding it until commit, paying contention to prevent change.
**Usage:** "Pessimistic locking fits the checkout row, it is touched once for seconds."
**Related:** optimistic locking, row lock, deadlock
**Plain:** Locking data right away and keeping the lock until you finish, so nobody else can change it meanwhile. Others have to wait.
**Simple:** Locking the bathroom door the moment you enter, so nobody can barge in, even though others wait outside.

### version column (row version)
**Meaning:** A numeric or timestamp column incremented on each update, serving as the token optimistic locking checks.
**Usage:** "Every failed update bumped past the version column check."
**Related:** optimistic locking, MVCC, transaction
**Plain:** A number or timestamp in each row that goes up with every update. Optimistic locking checks it to see if the row changed since it was read.
**Simple:** A shared shopping list shows "version 5"; if it says 6 when you save, someone changed it first.

### two-phase commit (2PC)
**Meaning:** A protocol where a coordinator asks all participants to prepare, then tells them all to commit, giving atomicity across systems at the cost of availability.
**Usage:** "Two-phase commit kept the two databases consistent but one slow node stalled everything."
**Related:** coordinator, prepare phase, distributed transaction
**Plain:** A method where a coordinator first asks every system if it's ready to save, then tells them all to save. All save or none do, but one slow system holds up everyone.
**Simple:** A wedding officiant asks both partners "do you?", and only after two yeses declares them married.

### coordinator
**Meaning:** The node that drives a distributed protocol such as two-phase commit, deciding prepare/commit and remembering the outcome.
**Usage:** "The coordinator held the outcome in its log so recoveries could ask it."
**Related:** two-phase commit, prepare phase, participant
**Plain:** The machine in charge of a multi-step agreement between systems, such as two-phase commit. It decides the outcome and keeps a record of it.
**Simple:** A group trip organizer collects everyone's yes, then announces the booking is on and keeps the receipt.

### participant (resource manager)
**Meaning:** A node in a distributed transaction that can vote to prepare and durably promise to honour the coordinator's later decision.
**Usage:** "Each participant fsynced its prepare record before voting yes."
**Related:** coordinator, two-phase commit
**Plain:** A system taking part in a shared transaction. It votes whether it is ready, and if it says yes, it promises to follow whatever the coordinator decides.
**Simple:** Each friend in a group booking says "I'm in" and must then pay if the organizer confirms.

### saga
**Meaning:** A sequence of local transactions with compensating actions that undo business effects, coordinating long workflows without a global transaction.
**Usage:** "Use a saga with a refund step instead of holding a transaction across three services."
**Related:** compensating transaction, choreography saga, orchestration saga
**Plain:** A long process split into several smaller steps, each saved on its own. If a later step fails, undo actions reverse the earlier steps in business terms.
**Simple:** Booking a trip: flight, hotel, car. The car isn't available, so the hotel and flight get cancelled and refunded.

### compensating transaction (compensation)
**Meaning:** An action that reverses a completed saga step in business terms, such as cancelling a shipment or reversing a charge.
**Usage:** "Write the refund as a compensating transaction, the original charge cannot be erased."
**Related:** saga, rollback, outbox pattern
**Plain:** An action that reverses a finished step of a saga in business terms, like cancelling a shipment or refunding a charge, since the original can't be erased.
**Simple:** A store can't un-swipe your card, so it issues a refund for the same amount instead.

### choreography saga
**Meaning:** A saga style where each service reacts to events and publishes the next step, with no central orchestrator.
**Usage:** "The choreography saga is simple until the compensation path needs tracing."
**Related:** saga, orchestration saga, event
**Plain:** A saga where each service listens for events and triggers the next step itself, with no central controller.
**Simple:** A relay race: each runner starts when they get the baton, with no coach calling out who's next.

### orchestration saga
**Meaning:** A saga style where a central orchestrator commands each step and tracks completion and compensation.
**Usage:** "An orchestration saga gives us one place to see where the order flow stopped."
**Related:** saga, choreography saga, compensating transaction
**Plain:** A saga where one central controller tells each service when to act and tracks which steps are done or need undoing.
**Simple:** A conductor cues each section of the orchestra in turn and knows exactly where the piece stopped.

### distributed transaction
**Meaning:** A unit of work spanning multiple databases or services whose atomicity must be engineered, since one local transaction cannot cover it.
**Usage:** "Avoid a distributed transaction across the billing service by keeping an outbox."
**Related:** two-phase commit, saga, outbox pattern
**Plain:** A unit of work that spans several databases or services. No single database can guarantee all-or-nothing for it, so that has to be built separately.
**Simple:** Paying for concert tickets involves your bank and the ticket site, and both must agree the sale happened.

### outbox pattern
**Meaning:** Writing outgoing events into a table in the same local transaction as the business change, then publishing them reliably from that table.
**Usage:** "The outbox pattern replaced dual writes that kept drifting apart."
**Related:** saga, distributed transaction, at-least-once delivery
**Plain:** The app saves outgoing messages to a table in the same transaction as the main change. A separate process then sends them from that table, so none get lost.
**Simple:** A shop clerk writes the sale and the "ship this" note in the same ledger; the courier picks up from that ledger.

### idempotency key
**Meaning:** A client-supplied unique token attached to a mutating request so retries can be recognised and safely replayed.
**Usage:** "Send an idempotency key with the payment call and retries cannot double-charge."
**Related:** transaction, retry, saga
**Plain:** A unique code the app sends with a request that changes something. If the request is repeated, the server recognises the code and doesn't do the work twice.
**Simple:** You tap Pay twice on a slow connection, but the order number matches, so you're charged once.

### long-running transaction (open transaction)
**Meaning:** A transaction held open for longer than the workload expects, pinning old versions, accumulating locks and blocking vacuum.
**Usage:** "One long-running transaction from the report froze cleanup for the whole table."
**Related:** lock contention, MVCC, connection pool exhaustion
**Plain:** A database transaction (a group of changes treated as one) left open much longer than expected. It holds locks and stops cleanup from removing old row copies, so they pile up.
**Simple:** Someone opens a library book and never closes it. Nobody can tidy that shelf, and returned old copies pile up around it.

### vacuum (cleanup)
**Meaning:** Reclaiming space from dead row versions and updating visibility information so old snapshots stop pinning storage.
**Usage:** "Vacuum freed four gigabytes of dead tuple versions overnight."
**Related:** MVCC, visibility map, bloat
**Plain:** The database clears out old row copies nobody can see anymore and frees their space. It also updates notes on what is visible, so stale copies stop taking up storage.
**Simple:** You clear out old drafts nobody will read again, so the drawer has room for new paper.

### xmin / snapshot visibility (transaction ID)
**Meaning:** The transaction identifier stamped on a row version; visibility rules compare it against the reader's snapshot to decide whether the version is seen.
**Usage:** "The snapshot visibility check skipped the row created after our transaction started."
**Related:** MVCC, snapshot isolation, vacuum
**Plain:** Each saved copy of a row is stamped with the number of the task that made it. A reader compares that number with its own snapshot to decide whether it can see that copy.
**Simple:** Photos carry a date stamp. Looking through an album made on Monday, you skip any photo stamped Tuesday.

### SELECT ... FOR UPDATE (locking read)
**Meaning:** A SQL locking read that selects rows and locks them inside the current transaction, so other transactions cannot modify or lock them until it commits. It prevents lost updates in read-then-write logic; SKIP LOCKED enables queue workers.
**Usage:** "Read the balance with SELECT ... FOR UPDATE so two withdrawals can't both pass the check."
**Related:** pessimistic locking, transaction, row-level lock, lost update
**Plain:** A database read that also reserves the records it reads, so nobody else can change them until you finish your change.
**Simple:** Taking the last concert ticket off the counter while you pay, so nobody else can grab it.

### BASE (basically available, soft state, eventual consistency)
**Meaning:** A consistency model contrasted with ACID: systems stay available during failures, replica state may change without new input, and replicas converge over time. Many NoSQL and distributed stores trade ACID's strict guarantees for BASE availability and scale.
**Usage:** "Inventory needs ACID; the activity feed can live with BASE."
**Related:** ACID, eventual consistency, CAP theorem, availability
**Plain:** A design choice where a system always answers, even if copies briefly disagree, and the copies catch up later. It is the opposite trade-off to strict all-or-nothing database rules.
**Simple:** Branch bulletin boards get the same notice at different times, but eventually all show it.

### advisory lock
**Meaning:** A lock on an application-chosen key, managed by the database but not tied to any row or table, which the database never takes on its own. Code uses it to coordinate work such as single-run jobs across processes.
**Usage:** "Wrap the migration in pg_advisory_lock so only one pod runs it."
**Related:** row lock (exclusive lock, shared lock), distributed lock, mutex, leader election
**Plain:** A lock that programs agree to use by name, with the database just keeping track of who holds it. It only works if everyone checks it.
**Simple:** A "room in use" sign on a door that isn't locked; people respect it by agreement.

### autocommit
**Meaning:** A connection mode in which every statement runs as its own transaction and commits immediately unless an explicit transaction is opened. Many drivers and SQL clients default to it, though Python's DB-API, for example, does not.
**Usage:** "Autocommit was on, so the first three updates stuck when the fourth one failed."
**Related:** transaction, BEGIN / COMMIT / ROLLBACK (transaction control statements), isolation level, ACID
**Plain:** A setting where each database command is saved permanently right away, on its own. Nothing groups commands together unless you ask.
**Simple:** Every keystroke in a document is saved instantly, with no separate Save button.

### BEGIN / COMMIT / ROLLBACK (transaction control statements)
**Meaning:** SQL statements that delimit a transaction: BEGIN starts it, COMMIT makes all its changes durable and visible together, and ROLLBACK discards them. SAVEPOINT allows partial rollbacks inside a transaction.
**Usage:** "Put both inserts between BEGIN and COMMIT so we never get an order without its line items."
**Related:** transaction, autocommit, savepoint, ACID
**Plain:** Commands that mark where a group of database changes starts and ends. You either keep all the changes together or cancel them all.
**Simple:** Filling a shopping cart, then either paying for everything at once or emptying the cart.

### gap lock (next-key lock)
**Meaning:** InnoDB locks that cover the gap between index records, or a record plus the gap before it, so other transactions cannot insert into a scanned range. They prevent phantom rows under repeatable read but are a common source of unexpected lock waits and deadlocks.
**Usage:** "The deadlock came from gap locks; both transactions scanned the same empty range then tried to insert."
**Related:** phantom read, row lock (exclusive lock, shared lock), deadlock, isolation level
**Plain:** A database lock on the empty space between rows, so nobody can slip a new row into a range you are reading.
**Simple:** Reserving the empty seats between two friends at the cinema so no stranger sits in the middle.

### idle in transaction
**Meaning:** A session state where a client has opened a transaction but is not running any statement, often because application code forgot to commit or is waiting on something slow. Such sessions keep locks and snapshots alive, blocking others and preventing cleanup.
**Usage:** "A worker sat idle in transaction for an hour and vacuum couldn't clean anything."
**Related:** vacuum (cleanup), lock timeout, connection pool, long-running transaction
**Plain:** A database connection that started a group of changes and then just sits there without finishing. Meanwhile it keeps blocking others and stops cleanup.
**Simple:** Someone holds the bathroom key, wanders off to chat, and the queue keeps growing.

### inbox pattern (idempotent consumer)
**Meaning:** A technique where a message consumer records each processed message ID in a database table in the same transaction as its side effects, and ignores messages already recorded. It turns at-least-once delivery into effectively-once processing.
**Usage:** "Redeliveries are fine; the inbox table rejects any message ID we already handled."
**Related:** outbox pattern, idempotency (idempotent operation), at-least-once delivery, exactly-once
**Plain:** A receiver keeps a list of messages it has already handled and quietly ignores repeats. That way a message sent twice only has an effect once.
**Simple:** Ticking off parcel numbers as you sign for them, so a second delivery of the same parcel gets refused.

### intent lock (intention lock)
**Meaning:** A lock taken on a higher level of the lock hierarchy, such as a table, to announce that a transaction holds or will take finer locks below it, such as rows. It lets the engine check conflicts with table locks without scanning every row lock.
**Usage:** "The ALTER is blocked because every writer holds an intention-exclusive lock on the table."
**Related:** row lock (exclusive lock, shared lock), lock escalation, deadlock, table lock
**Plain:** A marker on a whole table saying "someone is locking rows inside here". It lets the database see at once whether locking the whole table would clash.
**Simple:** A "guests inside" sign at a hotel floor's entrance, so cleaners know not to close the whole floor.

### lock escalation
**Meaning:** The automatic conversion of many fine-grained locks held by one transaction, such as row or page locks, into a single coarser table lock to save lock memory. It reduces overhead but can suddenly block other sessions.
**Usage:** "The bulk delete hit the escalation threshold and locked the whole table."
**Related:** row lock (exclusive lock, shared lock), intent lock (intention lock), lock contention, batch processing
**Plain:** When a database swaps thousands of small locks on rows for one big lock on the whole table to save memory. It can suddenly shut others out.
**Simple:** Instead of reserving 500 seats one by one, you rent the entire theatre, and nobody else gets in.

### lock timeout
**Meaning:** The maximum time a statement waits to acquire a lock before failing with an error, rather than waiting indefinitely. Short lock timeouts keep migrations and requests from piling up behind a blocking transaction.
**Usage:** "Set lock_timeout to two seconds for the migration so it fails fast instead of queueing every query."
**Related:** statement timeout, deadlock, idle in transaction, row lock (exclusive lock, shared lock)
**Plain:** A limit on how long a database command will wait for something another user has locked before giving up with an error.
**Simple:** Waiting at most five minutes for a fitting room, then leaving instead of standing there all afternoon.

### read skew (inconsistent read)
**Meaning:** An isolation anomaly where a transaction reads two related items at different moments and sees one before and one after another transaction's committed change, producing a state that never existed. Snapshot isolation prevents it.
**Usage:** "The transfer report showed money missing; classic read skew from reading the two accounts at different times."
**Related:** snapshot isolation, write skew, isolation level, non-repeatable read
**Plain:** A mistake where a program reads two linked values at slightly different times and gets a mix of old and new data that never actually existed together.
**Simple:** Checking one bank account before a transfer and the other after, so the money seems to have vanished.

### read-only transaction
**Meaning:** A transaction declared up front as performing no writes, which lets the database skip write bookkeeping, route it to replicas, or run it without conflicts, such as deferrable snapshots in serializable mode. Writes inside it are rejected.
**Usage:** "Mark the reporting queries as read-only transactions so the router sends them to replicas."
**Related:** read replica, snapshot isolation, transaction, isolation level
**Plain:** A group of database commands marked as "only reading, not changing anything". The database can then handle it more cheaply or send it to a copy.
**Simple:** A library visitor's pass that only lets you read in the reading room, not borrow or return books.

### serializable snapshot isolation (SSI)
**Meaning:** An implementation of serializable isolation that runs transactions on snapshots and tracks read-write dependencies between them, aborting one when a dangerous cycle appears. It avoids blocking readers while preventing anomalies like write skew.
**Usage:** "Under SSI the two on-call updates conflict, and one gets a serialization failure to retry."
**Related:** snapshot isolation, write skew, serialization failure, isolation level
**Plain:** A way for a database to run transactions side by side on snapshots while still guaranteeing the result is as if they ran one by one. If a clash is detected, one is cancelled.
**Simple:** Two people plan from photos of the same calendar; a checker cancels one plan if together they'd double-book.

### serialization failure (retryable transaction abort)
**Meaning:** An error raised when the database aborts a transaction to preserve isolation guarantees, such as under serializable or repeatable read, for example SQLSTATE 40001. The client is expected to retry the whole transaction.
**Usage:** "Wrap the booking in a retry loop; under serializable we will see 40001 errors."
**Related:** serializable snapshot isolation (SSI), deadlock, retry, isolation level
**Plain:** An error where the database cancels your group of changes because it clashed with someone else's. The fix is simply to try the whole thing again.
**Simple:** Two people grab the last concert ticket at once; one is told "please try again".

### SKIP LOCKED (queue pattern)
**Meaning:** A locking-read option, as in SELECT ... FOR UPDATE SKIP LOCKED, that skips rows other transactions have locked instead of waiting. It lets many workers pull distinct jobs from a table without contention, making a database table work as a queue.
**Usage:** "Workers claim jobs with FOR UPDATE SKIP LOCKED, so no two grab the same row."
**Related:** SELECT ... FOR UPDATE (locking read), job queue, row lock (exclusive lock, shared lock), worker
**Plain:** A database option that lets each worker take the next free task and pass over tasks someone else is already holding, instead of waiting in line.
**Simple:** At a deli counter, each server takes the next ticket nobody is serving instead of waiting behind a colleague.

### transaction ID wraparound (XID wraparound)
**Meaning:** A PostgreSQL hazard where the 32-bit transaction counter approaches its limit, making old rows appear to be in the future unless vacuum freezes them. If freezing falls behind, the database forces aggressive vacuums and finally refuses new writes.
**Usage:** "That table hasn't been frozen in months; we're heading for XID wraparound."
**Related:** vacuum (cleanup), MVCC (multi-version concurrency control), freezing, autovacuum
**Plain:** PostgreSQL numbers every transaction with a counter that eventually runs out and restarts. Old rows must be re-marked in time, or the database stops accepting changes to stay safe.
**Simple:** A raffle with a few billion ticket numbers: old stubs must be stamped "done" before numbers restart, or winners get confused.

### two-phase locking (2PL)
**Meaning:** A concurrency control protocol in which a transaction acquires locks during a growing phase and releases them only in a shrinking phase, never acquiring after releasing. It guarantees serializability; strict 2PL holds write locks until commit. Deadlocks remain possible.
**Usage:** "MySQL serializable is basically strict two-phase locking, so readers block writers."
**Related:** two-phase commit (2PC), row lock (exclusive lock, shared lock), deadlock, isolation level
**Plain:** A rule where a transaction collects all the locks it needs first, and only lets them go at the end. This keeps simultaneous work from tangling.
**Simple:** Picking up every tool you need before starting a repair and returning them all only when finished.

### XA transactions (X/Open XA)
**Meaning:** A standard interface that lets a transaction manager coordinate one atomic transaction across several resources, such as two databases or a database and a message broker, using two-phase commit. It is reliable but slow and blocks if the coordinator fails.
**Usage:** "We dropped XA between the broker and the database and moved to the outbox pattern."
**Related:** two-phase commit (2PC), outbox pattern, distributed transaction, saga pattern
**Plain:** A standard way to make changes in two separate systems succeed or fail together. A coordinator asks both to get ready, then tells both to save.
**Simple:** A wedding officiant asks both people "do you?" and only declares them married if both say yes.

### check-then-act race (read-modify-write race)
**Meaning:** A bug where code reads a value, decides and then writes, while another request changes the value in between. Two buyers can both get the last ticket. Atomic updates, constraints or locks close the gap.
**Usage:** "Two requests both saw one seat left, a classic check-then-act race."
**Related:** lost update, atomic conditional update, SELECT ... FOR UPDATE, unique constraint
**Plain:** Between looking and acting, somebody else was faster.
**Simple:** You see one slice of cake left, fetch a plate, and it is gone.

### atomic conditional update (guarded UPDATE)
**Meaning:** Putting the check into the write itself, for example UPDATE stock SET qty = qty - 1 WHERE id = 7 AND qty > 0, and testing how many rows changed. The database applies it as one step, so no separate read is needed.
**Usage:** "Drop the SELECT, do a guarded UPDATE and treat zero rows as sold out."
**Related:** check-then-act race, optimistic locking, compare-and-swap, row lock
**Plain:** Checking and changing happen in one single step, so nobody can get in between.
**Simple:** A vending machine that takes the money and drops the can in one go, or does neither.

### strict serializability
**Meaning:** The strongest common guarantee: transactions behave as if run one after another, and in an order that matches real time. Plain serializable may order them differently from when they happened. It costs coordination between nodes.
**Usage:** "We need strict serializability, a finished payment must be visible to the next read."
**Related:** serializable, linearizable read, Spanner and TrueTime, isolation level
**Plain:** Everything appears to happen one by one, in the order it really happened.
**Simple:** A single till with one queue and a clock on every receipt.

### metadata lock (DDL lock queue)
**Meaning:** A lock on a table's definition that schema changes need exclusively. If an ALTER TABLE waits behind one long query, all later queries queue up behind it, so a tiny change can stall the application. A short lock timeout avoids this.
**Usage:** "Set lock_timeout before the ALTER, last time the lock queue took down checkout."
**Related:** online schema change, lock timeout, long-running transaction, table lock
**Plain:** A small change to a table can make everyone wait if somebody is still using it.
**Simple:** A van waiting to turn into a full car park blocks the whole street behind it.

### VACUUM FULL and pg_repack (table rewrite)
**Meaning:** Ways to give space from a bloated PostgreSQL table back to the system by rewriting it. VACUUM FULL blocks all access meanwhile; the pg_repack extension mostly does not. PostgreSQL 19 adds a built-in REPACK command with a CONCURRENTLY option.
**Usage:** "Never run VACUUM FULL on orders at noon, use pg_repack or REPACK CONCURRENTLY."
**Related:** vacuum, index bloat, fragmentation, table lock
**Plain:** Repacking a table tightly to free disk space, with or without closing it meanwhile.
**Simple:** Emptying and refilling the whole wardrobe, instead of only taking out old clothes.

### lock
**Meaning:** A claim a transaction holds on a row, table or other resource so conflicting work must wait. Shared locks allow other shared holders, exclusive locks don't, and most are kept until commit or rollback.
**Usage:** "The migration is waiting for a lock that an idle transaction still holds."
**Related:** deadlock, isolation level, lock queue, MVCC
**Plain:** A temporary "I'm using this" claim on data, so two changes don't collide.
**Simple:** Once you've put a fitting room curtain across, others wait until you come out.

### latch
**Meaning:** A very short-lived lock that protects a database's in-memory structures, such as a page in the buffer cache, while a thread reads or changes it. Unlike row locks, it isn't held to the end of the transaction.
**Usage:** "The waits are on page latches, not row locks, so look for a hot page."
**Related:** lock, mutex, buffer pool, latch contention
**Plain:** A split-second guard inside the database that stops two workers scrambling the same piece of memory.
**Simple:** Holding a door for the moment someone passes through, unlike renting the room for the afternoon.

### mutex
**Meaning:** A low-level primitive inside a database engine that lets only one thread at a time touch a particular internal structure. Heavy contention shows up in wait statistics and points to a hotspot in the server.
**Usage:** "Performance schema shows most time waiting on one InnoDB mutex."
**Related:** latch, wait event, spinlock, contention
**Plain:** A one-at-a-time guard the database uses on its own inner workings. Long queues there slow everything.
**Simple:** One stapler for the whole office: everyone's work is quick until they all need it at once.

### multithreading
**Meaning:** Running many threads inside the database server to handle connections, parallel query parts and background tasks at once. Shared memory must be protected by latches. Some databases, such as PostgreSQL, mainly use separate processes instead.
**Usage:** "MySQL gives each connection a thread, so thousands of idle clients still cost memory."
**Related:** latch, thread pool, parallel query, connection pooling
**Plain:** The database has many workers serving requests at the same time, and they must not trip over shared things.
**Simple:** Several bank tellers serve customers at once, but only one at a time may open the shared vault.

### concurrency control
**Meaning:** The methods a database uses so that simultaneous transactions don't corrupt data or see invalid states, mainly locking, multiversioning and optimistic checks at commit.
**Usage:** "Its concurrency control is optimistic, so be ready to retry on conflict."
**Related:** MVCC, two-phase locking, optimistic locking, isolation level
**Plain:** The rules that keep things correct when many people change data at the same time.
**Simple:** Traffic lights let many cars use one crossing without running into each other.

### double booking problem
**Meaning:** Two concurrent requests both find a seat, room or slot free and both reserve it. A unique or exclusion constraint, a row lock or serializable isolation prevents it, while checking first in application code does not.
**Usage:** "We had a double booking because both requests passed the availability check before either inserted."
**Related:** race condition, unique constraint, SELECT FOR UPDATE, serializable isolation
**Plain:** Two people end up with the same reservation because both saw it as free at the same moment.
**Simple:** Two clerks both see seat 12A empty and each sell it before the other writes it down.

### atomic increment (counter update)
**Meaning:** Changing a counter in one statement, such as SET views = views + 1, so the database applies concurrent updates one after another. Reading the value into the application and writing it back can lose updates.
**Usage:** "Make it an atomic increment in SQL, we're losing likes under load."
**Related:** lost update, race condition, row lock, transaction
**Plain:** Telling the database "add one" instead of reading a number and writing back a new one, so no additions vanish.
**Simple:** Everyone drops one bead into a jar rather than each writing down a new total they worked out.

### compare-and-swap (CAS update)
**Meaning:** An update that succeeds only if the row still holds the value or version you read, written as a condition in the WHERE clause. Zero affected rows tells you someone else changed it first.
**Usage:** "Update where version equals 7, and if no row changes, reload and try again."
**Related:** optimistic locking, version column, lost update, conditional write
**Plain:** Save the change only if nobody else has changed the entry since you looked.
**Simple:** You'll take the last cake slice only if it's still on the plate when you reach for it.

### FOR SHARE (shared row lock)
**Meaning:** A clause on SELECT that locks the returned rows in shared mode until the transaction ends. Others can read and share-lock them but cannot update or delete them.
**Usage:** "Lock the parent row FOR SHARE so nobody deletes it while we insert the child."
**Related:** SELECT FOR UPDATE, shared lock, foreign key, row lock
**Plain:** "I'm relying on these entries, so don't change them until I'm done. Reading is fine."
**Simple:** Several people study a museum exhibit together, and nobody may rearrange it while they look.

### FOR NO KEY UPDATE
**Meaning:** A PostgreSQL row lock that blocks other updates, deletes and FOR SHARE locks but still allows FOR KEY SHARE locks, which foreign key checks take. Ordinary updates that don't touch key columns use this strength.
**Usage:** "Use FOR NO KEY UPDATE so inserts of child rows aren't blocked."
**Related:** SELECT FOR UPDATE, FOR SHARE, foreign key, row lock
**Plain:** Locks a record for editing while promising its ID stays, so other records can still point to it.
**Simple:** While you repaint a house, others can still send letters to its address.

### lock queue (lock pileup)
**Meaning:** Sessions waiting in line for a lock. A waiting exclusive request, such as an ALTER TABLE, can make later compatible requests queue behind it, so one long query stalls a whole table.
**Usage:** "The ALTER is stuck behind a report, and now every SELECT is queued behind the ALTER."
**Related:** lock timeout, blocking session, ALTER TABLE, connection pool exhaustion
**Plain:** Requests stack up behind one that is stuck waiting, even ones that could otherwise go ahead.
**Simple:** A truck waiting to turn blocks the lane, and cars that only want to go straight are stuck behind it.

### lock timeout retry (retry loop)
**Meaning:** Giving up on a lock after a time limit and running the whole transaction again, with a pause that grows and a maximum number of attempts. Anything done outside the database must be safe to repeat.
**Usage:** "Set a short lock_timeout on the migration and retry with backoff."
**Related:** lock timeout, exponential backoff, idempotency, deadlock
**Plain:** If the data is busy for too long, stop, wait a moment and try the whole job again.
**Simple:** The line is busy, so you hang up and call again a little later, not forever.

### NOWAIT
**Meaning:** An option on locking statements, such as SELECT ... FOR UPDATE NOWAIT, that returns an error at once if a needed lock is held by someone else, instead of waiting.
**Usage:** "Use NOWAIT and tell the user the record is being edited."
**Related:** SKIP LOCKED, SELECT FOR UPDATE, lock timeout, row lock
**Plain:** "If someone else is using it, tell me right away rather than making me wait."
**Simple:** You try a door handle, find it locked and walk on instead of standing there.

### blocking session (blocker)
**Meaning:** A database session holding a lock that other sessions are waiting for. It may be running a long statement or sitting idle in an open transaction, and system views show who blocks whom.
**Usage:** "Find the head blocker first, the other fifty sessions are just waiting on it."
**Related:** lock, idle in transaction, kill query, wait event
**Plain:** The one connection that is holding things up for everyone else.
**Simple:** One shopper searching for coins while the whole checkout line waits.

### kill query (pg_cancel_backend, KILL)
**Meaning:** Stopping a running statement or a whole connection by its ID. PostgreSQL offers pg_cancel_backend and pg_terminate_backend, and MySQL has KILL QUERY and KILL. Rolling back a large change can still take a long time.
**Usage:** "Cancel the query first, and only terminate the backend if that does nothing."
**Related:** blocking session, rollback, statement timeout, process list
**Plain:** A command that forces a runaway or stuck task in the database to stop.
**Simple:** Pressing cancel on a printer job that is spewing pages, though clearing the jam may take a while.

### nested transaction
**Meaning:** A transaction started inside another. Most relational databases don't offer truly independent inner transactions; libraries simulate them with savepoints, and an inner "commit" becomes permanent only when the outer one commits.
**Usage:** "The ORM's nested transaction is just a savepoint, the outer rollback still undoes it."
**Related:** savepoint, transaction, rollback, unit of work
**Plain:** A smaller group of changes inside a bigger one. It only truly counts if the bigger one succeeds.
**Simple:** You tick off a packed suitcase, but if the whole trip is canceled you unpack it anyway.

### transaction scope (unit of work boundary)
**Meaning:** The choice of which operations begin and commit together. It should cover everything that must succeed or fail as one, while staying short to limit locks and conflicts.
**Usage:** "Widen the transaction scope so the order and the stock change commit together."
**Related:** transaction, unit of work, consistency boundary, autocommit
**Plain:** Deciding which steps belong together so that either all happen or none do.
**Simple:** Buying a car means handing over money and keys in one deal, not on separate days.

### implicit transaction
**Meaning:** A transaction the database or driver starts without an explicit BEGIN. With autocommit, each statement is its own transaction; in other modes, such as SQL Server's implicit transactions, it stays open until you commit.
**Usage:** "The driver had autocommit off, so that SELECT opened an implicit transaction and left it hanging."
**Related:** autocommit, BEGIN, commit, idle in transaction
**Plain:** The database starts a "work in progress" on its own, which may need you to confirm it.
**Simple:** A bar opens a tab the moment you order, and it stays open until someone settles it.

### external call inside a transaction
**Meaning:** Calling a web service or other slow system while a database transaction is open. Locks and the connection stay held during the wait, and a rollback can't undo what the other system already did.
**Usage:** "We call the payment API inside the transaction, so a slow provider exhausts our pool."
**Related:** transactional outbox, connection pool, idempotency, long-running transaction
**Plain:** Waiting on an outside service while still holding onto data, which keeps others waiting too.
**Simple:** Making a long phone call while standing in the only doorway.

### current transaction is aborted
**Meaning:** The PostgreSQL error "current transaction is aborted, commands ignored until end of transaction block". An earlier statement failed, so you must roll back, or return to a savepoint, before running anything else.
**Usage:** "That message is a follow-up, scroll up to find the first error."
**Related:** rollback, savepoint, transaction, error handling
**Plain:** Something earlier went wrong, and the database refuses further steps until you cancel and start over.
**Simple:** A vending machine that jammed takes no more coins until you press the return button.

### deadlock found when trying to get lock
**Meaning:** MySQL InnoDB's error when transactions wait on each other's locks in a circle. The database rolls back one of them as the victim, and the application should run that transaction again.
**Usage:** "We get deadlock found a few times an hour, add a retry and update rows in a fixed order."
**Related:** deadlock, InnoDB, retry loop, lock ordering
**Plain:** Two tasks each waited for the other, so the database stopped one. Running it again usually works.
**Simple:** Two people in a narrow hallway wait for each other, until one is sent back to start over.

### lock wait timeout exceeded
**Meaning:** MySQL InnoDB's error after waiting longer than innodb_lock_wait_timeout for a row lock. By default only that statement is rolled back, so the application should roll back the transaction and retry it.
**Usage:** "Lock wait timeout exceeded again, something is holding that row way too long."
**Related:** innodb_lock_wait_timeout, blocking session, row lock, long-running transaction
**Plain:** The database gave up because another task held the data for too long.
**Simple:** You wait at a locked meeting room, and after your time limit you give up and leave.

### could not serialize access
**Meaning:** A PostgreSQL error at repeatable read or serializable isolation when concurrent transactions conflict so the result could be inconsistent. It has SQLSTATE 40001, and the whole transaction should be retried.
**Usage:** "Catch 40001 and rerun the transaction, could not serialize access is expected at that level."
**Related:** serializable isolation, repeatable read, write skew, retry loop
**Plain:** The database refused your changes because someone else's clashed with them. Try again.
**Simple:** Your edit is rejected because the page changed while you were typing, so you redo it on the new version.

### consistent snapshot
**Meaning:** A view of the data as it was at one moment, containing only committed changes. Long reads and backups use it so related tables match even while writes continue.
**Usage:** "Dump with a consistent snapshot or the orders and order lines won't add up."
**Related:** MVCC, snapshot isolation, logical backup, read view
**Plain:** A frozen picture of the data, so everything you read belongs to the same moment.
**Simple:** A photo of a busy square shows everyone where they were at that instant, even though they moved on.

### read view (InnoDB read view)
**Meaning:** InnoDB's record of which transactions were still active when a consistent read began. It determines which row versions are visible, rebuilding older ones from the undo log. Its lifetime depends on the isolation level.
**Usage:** "A read view held open for hours keeps undo from being purged."
**Related:** MVCC, undo log, consistent snapshot, history list length
**Plain:** A note of what was already saved when you started looking, so later changes stay hidden from you.
**Simple:** You only count the entries written above a line you drew when you started reading.

### RCSI (read committed snapshot)
**Meaning:** A SQL Server database option where read committed queries read row versions as of the start of each statement instead of taking shared locks. Readers and writers stop blocking each other, at the cost of version storage.
**Usage:** "Turn on RCSI and the reports stop blocking checkout."
**Related:** row versioning, isolation level, tempdb, snapshot isolation
**Plain:** Readers see the last saved version instead of waiting for someone who is still editing.
**Simple:** You read yesterday's posted menu while the chef is still writing the new one.

### NOLOCK (dirty read hint)
**Meaning:** A SQL Server table hint equal to read uncommitted. Queries avoid shared row locks but may return uncommitted data, miss rows or read some twice, so it isn't a safe speed fix.
**Usage:** "Stop sprinkling NOLOCK everywhere, that's how the report counted an order twice."
**Related:** dirty read, read uncommitted, RCSI, locking hint
**Plain:** A shortcut that reads data without waiting, including changes that may be undone, so results can be wrong.
**Simple:** Copying a friend's draft while they're still crossing things out.

### predicate lock
**Meaning:** A lock on a search condition, such as all bookings for a room on a date, so that rows which would match can't slip in. PostgreSQL uses predicate locks at serializable level to detect conflicts without blocking.
**Usage:** "Serializable takes predicate locks, so a sequential scan can cause more conflicts than an index scan."
**Related:** phantom read, serializable isolation, gap lock, range lock
**Plain:** Watches a whole kind of entry, including ones not yet created, not just the entries that exist.
**Simple:** Reserving "any window table tonight" covers tables nobody has set up yet.

### prepare phase (prepared transaction)
**Meaning:** The first step of two-phase commit, where each participant saves its changes durably and promises it can commit. A prepared transaction keeps its locks until the coordinator sends commit or rollback.
**Usage:** "One shard failed the prepare phase, so the coordinator aborted on all of them."
**Related:** two-phase commit, coordinator, in-doubt transaction, distributed transaction
**Plain:** Everyone involved first confirms they are ready, before anyone makes the change final.
**Simple:** A wedding officiant waits for both "I do" answers before declaring the couple married.

### in-doubt transaction
**Meaning:** A prepared distributed transaction whose participant hasn't learned whether to commit or roll back, often because the coordinator or network failed. It keeps holding locks until resolved automatically or by an administrator.
**Usage:** "An orphaned prepared transaction is still in doubt and blocking vacuum."
**Related:** two-phase commit, prepare phase, coordinator, XA transaction
**Plain:** A change stuck halfway because the final "yes" or "no" never arrived.
**Simple:** You've agreed to buy and are waiting for the call, so you can't spend the money on anything else.

### three-phase commit (3PC)
**Meaning:** A distributed commit protocol that adds a pre-commit step to two-phase commit to reduce blocking when the coordinator fails. It relies on timing assumptions that network partitions can break, so it is rarely used.
**Usage:** "Nobody runs 3PC here, we use two-phase commit with a replicated coordinator."
**Related:** two-phase commit, coordinator, network partition, consensus
**Plain:** A version of "check everyone is ready, then commit" with one extra confirmation round.
**Simple:** Before a group trip you ask who can go, then announce it's on, and only then buy the tickets.

### exactly-once effect
**Meaning:** The result where a message delivered more than once changes the database only once, achieved by recording processed message IDs in the same transaction or by making the operation idempotent.
**Usage:** "The queue redelivers, so store the event ID with a unique constraint for an exactly-once effect."
**Related:** idempotency, transactional outbox, unique constraint, at-least-once delivery
**Plain:** Even if the same request arrives twice, its change happens just once.
**Simple:** Pressing the elevator button five times still calls only one elevator.

### transactional DDL
**Meaning:** The ability to run schema changes inside a transaction and roll them back together, as PostgreSQL does for most DDL. Other systems, such as MySQL, commit implicitly around many schema statements.
**Usage:** "Postgres has transactional DDL, so a failed migration leaves nothing half done."
**Related:** DDL, schema migration, rollback, implicit commit
**Plain:** Changes to the table layout can be canceled as a whole if something goes wrong, in databases that support it.
**Simple:** Trying a new furniture layout with the promise that everything goes back if one piece doesn't fit.

### SET TRANSACTION ISOLATION LEVEL
**Meaning:** The SQL command that chooses how much a transaction is shielded from concurrent ones, such as READ COMMITTED or SERIALIZABLE. Where and when it may be issued differs between databases.
**Usage:** "Set the isolation level to serializable for the transfer, and handle retries."
**Related:** isolation level, serializable isolation, read committed, transaction
**Plain:** A command that sets how strictly your work is kept apart from what others are doing at the same time.
**Simple:** Choosing whether to work in an open office or a closed room, where more privacy means others may wait.

### transaction log reuse blocked (log full)
**Meaning:** The log keeps growing or fills because its space can't be reused, for example due to a long open transaction, missing log backups or a lagging replica. SQL Server reports the reason in log_reuse_wait_desc.
**Usage:** "The log is full because nobody set up log backups in full recovery model."
**Related:** log truncation, log backup, recovery model, long-running transaction
**Plain:** The database's change record has no room left because something still needs the old entries.
**Simple:** A notebook you may not tear pages from until they've been photocopied soon runs out of blank ones.

### tuple freezing (freeze)
**Meaning:** PostgreSQL marking old row versions as visible to all future transactions. This lets the limited transaction ID numbers be reused safely and is done by vacuum, including forced runs to prevent wraparound.
**Usage:** "Autovacuum is doing an aggressive freeze on the big table, let it finish."
**Related:** transaction ID wraparound, vacuum, autovacuum, MVCC
**Plain:** Old entries get a permanent "everyone can see this" stamp, so the database's counter can safely start over.
**Simple:** Marking old files "permanent" so their date numbers can be handed out again without confusion.

### dead tuple
**Meaning:** A row version that no current or future transaction can see, left behind by an update or delete in PostgreSQL. It takes up space until pruning or vacuum makes the room reusable.
**Usage:** "That table has more dead tuples than live ones, autovacuum isn't keeping up."
**Related:** vacuum, MVCC, table bloat, autovacuum
**Plain:** An outdated copy of a record that is still lying around until it's cleared away.
**Simple:** Crossed-out lines in a notebook still fill the page until you're allowed to reuse the space.

### long transaction blocks vacuum (xmin horizon)
**Meaning:** In PostgreSQL, vacuum can't remove row versions that an old snapshot might still need. A long or forgotten transaction holds back that cutoff, the xmin horizon, and bloat grows across the database.
**Usage:** "An idle transaction from yesterday is holding the xmin horizon, kill it."
**Related:** vacuum, dead tuple, table bloat, idle in transaction
**Plain:** One very old open task stops the database from throwing away outdated data.
**Simple:** The cleaners can't clear the meeting room because someone who left hours ago never said they were finished.

### session variable (SET LOCAL)
**Meaning:** A setting or value that applies to one database connection, changed with SET, or only to the current transaction with SET LOCAL in PostgreSQL. With connection pooling, session settings can leak to the next user.
**Usage:** "Use SET LOCAL for the tenant ID so it doesn't stick to the pooled connection."
**Related:** connection pooling, row-level security, statement_timeout, transaction
**Plain:** A preference that lasts only for your own connection or your current task.
**Simple:** Adjusting the seat in a shared car for your drive, and it should go back before the next driver.

### event
**Meaning:** In database work, a record of something that happened, often written to an outbox table in the same transaction as the data change so it can be published afterward without being lost.
**Usage:** "Insert the OrderPlaced event in the same transaction as the order."
**Related:** transactional outbox, change data capture, event table, message queue
**Plain:** A saved note saying "this just happened", which other systems can pick up.
**Simple:** When you sell an item you also drop a slip in the tray for the shipping team, as part of the same sale.

### queue table (job queue in the database)
**Meaning:** A table holding pending background jobs that workers claim and mark as done, often with FOR UPDATE SKIP LOCKED so they don't take the same one. Frequent updates and deletes need vacuuming and good indexes.
**Usage:** "A queue table is enough for our email jobs, no need for another service."
**Related:** SKIP LOCKED, message queue, transactional outbox, dead tuple
**Plain:** A to-do list kept in the database from which helper programs take one task at a time.
**Simple:** Task cards pinned on a board: each person takes one down so nobody else does the same job.
