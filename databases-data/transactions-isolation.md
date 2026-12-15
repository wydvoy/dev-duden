# Transactions & Isolation

How work is grouped, made atomic, isolated from concurrent work, and coordinated across systems when it cannot be one local transaction.

---

### transaction
**Meaning:** A bounded unit of work whose writes are atomic and isolated, ending in commit (all applied) or rollback (none applied).
**Usage:** "Open a transaction before the balance check and commit right after the ledger write."
**Related:** atomicity, commit, rollback

### commit
**Meaning:** The act of making a transaction's changes durable and visible to other transactions, at the chosen isolation level.
**Usage:** "The commit failed because the check constraint fired at flush time."
**Related:** transaction, rollback, durability

### rollback
**Meaning:** Abandoning a transaction and discarding all its writes, restoring the state from before it began.
**Usage:** "Any exception rolls back the whole batch, not just the bad row."
**Related:** transaction, commit, savepoint

### savepoint
**Meaning:** A named partial point inside a transaction to which work can be rolled back without abandoning earlier changes.
**Usage:** "Wrap each import file in its own savepoint so one bad file does not lose the rest."
**Related:** rollback, transaction, atomicity

### isolation level
**Meaning:** A named strength of isolation (read uncommitted, read committed, repeatable read, serializable) trading anomalies prevented against contention cost.
**Usage:** "We run read committed everywhere and serializable only for the ledger job."
**Related:** isolation, repeatable read, serializable

### read uncommitted
**Meaning:** The weakest isolation level: a transaction can see other transactions' uncommitted changes, risking dirty reads.
**Usage:** "Never use read uncommitted for money, it reads writes that may roll back."
**Related:** isolation level, dirty read, read committed

### dirty read
**Meaning:** Reading data written by a transaction that later commits or rolls back, so the read value may never have officially existed.
**Usage:** "A dirty read showed a balance that disappeared on rollback."
**Related:** read uncommitted, isolation, phantom read

### read committed
**Meaning:** An isolation level guaranteeing each statement sees only committed data as of the statement start, preventing dirty reads but allowing non-repeatable reads.
**Usage:** "Read committed is the default and fits most of our OLTP work."
**Related:** isolation level, non-repeatable read, dirty read

### non-repeatable read
**Meaning:** The anomaly where re-reading the same row in one transaction returns a different value because another transaction committed an update between reads.
**Usage:** "Non-repeatable read broke the two-step price check outside a snapshot."
**Related:** read committed, repeatable read, snapshot isolation

### repeatable read
**Meaning:** An isolation level guaranteeing a transaction sees a stable snapshot of rows it has read, preventing non-repeatable reads but not necessarily phantoms.
**Usage:** "Repeatable read keeps the account balance stable for the whole transfer."
**Related:** isolation level, snapshot isolation, phantom read

### phantom read
**Meaning:** The anomaly where a transaction re-running a range query sees rows inserted or deleted by a concurrent transaction.
**Usage:** "A phantom read let a second transaction insert a duplicate code in the same range."
**Related:** repeatable read, serializable, snapshot isolation

### serializable
**Meaning:** The strongest isolation level, making concurrent execution equivalent to some sequential order, with the highest contention and retry cost.
**Usage:** "Serialize the allocation job, contention there is cheaper than a wrong allocation."
**Related:** isolation level, phantom read, predicate lock

### snapshot isolation
**Meaning:** Isolation based on a transaction reading a consistent snapshot taken at its start, writing only if its conflicting writes have not changed since.
**Usage:** "Snapshot isolation gives readers an old consistent view while writers proceed."
**Related:** MVCC, repeatable read, write skew

### MVCC (multi-version concurrency control)
**Meaning:** Storing multiple versions of each row so readers never block writers and writers never block readers, governed by transaction timestamps.
**Usage:** "MVCC lets the report read last week's rows while the import writes new ones."
**Related:** snapshot isolation, visibility map, vacuum

### write skew
**Meaning:** An anomaly under snapshot isolation where two transactions read the same state and each updates disjoint rows, jointly violating a constraint neither breaks alone.
**Usage:** "Write skew let both doctors go off shift because each read 'two on call'."
**Related:** snapshot isolation, serializable, isolation level

### lost update
**Meaning:** The anomaly where two transactions read the same row, and the second commit silently overwrites the first transaction's update.
**Usage:** "A lost update overwrote the counter because both writers read the same value."
**Related:** optimistic locking, pessimistic locking, version column

### deadlock
**Meaning:** A cycle of transactions each waiting for a lock held by the next, resolved by aborting one victim.
**Usage:** "The two jobs updated orders then items in opposite order and deadlocked."
**Related:** lock contention, deadlock victim, deadlock detection

### deadlock victim
**Meaning:** The transaction chosen by the engine to abort and roll back to break a deadlock, usually the cheapest to restart.
**Usage:** "Our job happened to be the deadlock victim, so the retry loop reran it."
**Related:** deadlock, retry, rollback

### deadlock detection
**Meaning:** Engine machinery that periodically builds the wait-for graph and aborts a transaction when it finds a cycle.
**Usage:** "Enable deadlock detection alerts, repeated victims mean a lock-order bug."
**Related:** deadlock, deadlock victim

### row lock (exclusive lock, shared lock)
**Meaning:** A per-row lock: exclusive blocks other writers, shared allows concurrent readers but blocks writers.
**Usage:** "Take a row lock with SELECT FOR UPDATE so the balance cannot change underneath us."
**Related:** pessimistic locking, lock contention, table lock

### table lock
**Meaning:** A lock covering a whole table, cheap to acquire but blocking many writers; common during DDL and bulk operations.
**Usage:** "The ALTER took a table lock and queued every writer behind it."
**Related:** row lock, lock contention, exclusive lock

### optimistic locking
**Meaning:** Concurrency control by version check: an update succeeds only if the row version read earlier is still current, otherwise the caller retries.
**Usage:** "Use optimistic locking on the profile row and surface a conflict to the user."
**Related:** pessimistic locking, version column, lost update

### pessimistic locking
**Meaning:** Concurrency control by acquiring a lock up front and holding it until commit, paying contention to prevent change.
**Usage:** "Pessimistic locking fits the checkout row, it is touched once for seconds."
**Related:** optimistic locking, row lock, deadlock

### version column (row version)
**Meaning:** A numeric or timestamp column incremented on each update, serving as the token optimistic locking checks.
**Usage:** "Every failed update bumped past the version column check."
**Related:** optimistic locking, MVCC, transaction

### two-phase commit (2PC)
**Meaning:** A protocol where a coordinator asks all participants to prepare, then tells them all to commit, giving atomicity across systems at the cost of availability.
**Usage:** "Two-phase commit kept the two databases consistent but one slow node stalled everything."
**Related:** coordinator, prepare phase, distributed transaction

### coordinator
**Meaning:** The node that drives a distributed protocol such as two-phase commit, deciding prepare/commit and remembering the outcome.
**Usage:** "The coordinator held the outcome in its log so recoveries could ask it."
**Related:** two-phase commit, prepare phase, participant

### participant (resource manager)
**Meaning:** A node in a distributed transaction that can vote to prepare and durably promise to honour the coordinator's later decision.
**Usage:** "Each participant fsynced its prepare record before voting yes."
**Related:** coordinator, two-phase commit

### saga
**Meaning:** A sequence of local transactions with compensating actions that undo business effects, coordinating long workflows without a global transaction.
**Usage:** "Use a saga with a refund step instead of holding a transaction across three services."
**Related:** compensating transaction, choreography saga, orchestration saga

### compensating transaction (compensation)
**Meaning:** An action that reverses a completed saga step in business terms, such as cancelling a shipment or reversing a charge.
**Usage:** "Write the refund as a compensating transaction, the original charge cannot be erased."
**Related:** saga, rollback, outbox pattern

### choreography saga
**Meaning:** A saga style where each service reacts to events and publishes the next step, with no central orchestrator.
**Usage:** "The choreography saga is simple until the compensation path needs tracing."
**Related:** saga, orchestration saga, event

### orchestration saga
**Meaning:** A saga style where a central orchestrator commands each step and tracks completion and compensation.
**Usage:** "An orchestration saga gives us one place to see where the order flow stopped."
**Related:** saga, choreography saga, compensating transaction

### distributed transaction
**Meaning:** A unit of work spanning multiple databases or services whose atomicity must be engineered, since one local transaction cannot cover it.
**Usage:** "Avoid a distributed transaction across the billing service by keeping an outbox."
**Related:** two-phase commit, saga, outbox pattern

### outbox pattern
**Meaning:** Writing outgoing events into a table in the same local transaction as the business change, then publishing them reliably from that table.
**Usage:** "The outbox pattern replaced dual writes that kept drifting apart."
**Related:** saga, distributed transaction, at-least-once delivery

### idempotency key
**Meaning:** A client-supplied unique token attached to a mutating request so retries can be recognised and safely replayed.
**Usage:** "Send an idempotency key with the payment call and retries cannot double-charge."
**Related:** transaction, retry, saga

### long-running transaction (open transaction)
**Meaning:** A transaction held open for longer than the workload expects, pinning old versions, accumulating locks and blocking vacuum.
**Usage:** "One long-running transaction from the report froze cleanup for the whole table."
**Related:** lock contention, MVCC, connection pool exhaustion

### vacuum (cleanup)
**Meaning:** Reclaiming space from dead row versions and updating visibility information so old snapshots stop pinning storage.
**Usage:** "Vacuum freed four gigabytes of dead tuple versions overnight."
**Related:** MVCC, visibility map, bloat

### xmin / snapshot visibility (transaction ID)
**Meaning:** The transaction identifier stamped on a row version; visibility rules compare it against the reader's snapshot to decide whether the version is seen.
**Usage:** "The snapshot visibility check skipped the row created after our transaction started."
**Related:** MVCC, snapshot isolation, vacuum
