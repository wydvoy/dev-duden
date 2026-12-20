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
