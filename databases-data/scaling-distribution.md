# Scaling & Distribution

Vocabulary for growing a database beyond one node: copying data, splitting it, routing to it and surviving failures.

---

### replication
**Meaning:** Keeping copies of the same data on multiple nodes so reads scale and a node failure does not lose the service.
**Usage:** "Replication saved us when the primary host died at peak."
**Related:** primary-replica replication, read replica, replica lag
**Plain:** Keeping copies of the same data on several machines so more reads can be handled and one machine failing does not take the service down.
**Simple:** A band's songs are stored on three computers; one breaks, and listeners keep streaming from the others.

### primary-replica replication (master-slave replication, leader-follower)
**Meaning:** A topology with one primary accepting writes and one or more replicas replaying its changes to serve reads.
**Usage:** "Route reporting reads to the replica in primary-replica replication."
**Related:** replication, read replica, failover
**Plain:** A setup where one main machine accepts all changes, and one or more copies repeat those changes so they can answer read requests.
**Simple:** One teacher writes the notes on the board; several students copy them, and classmates can read from any student's notebook.

### primary (leader, write primary)
**Meaning:** The node authorised to accept writes and to order them into the replication stream.
**Usage:** "Only the primary accepts writes, replicas reject them."
**Related:** replica, failover, promotion
**Plain:** The one machine allowed to accept changes. It also decides the order of those changes before they are passed on to the copies.
**Simple:** Only the team captain writes on the shared scoreboard; everyone else just reads it.

### replica (follower, secondary)
**Meaning:** A copy of the primary's data kept current by replaying its log or changes, usually read-only.
**Usage:** "The replica lags two seconds behind during the nightly import."
**Related:** primary, read replica, replica lag
**Plain:** A copy of the main machine's data kept up to date by repeating its changes. Usually it can only be read, not changed directly.
**Simple:** A student copies the teacher's board notes into a notebook that classmates may read but not write in.

### synchronous replication (sync replication)
**Meaning:** Replication where the primary waits for at least one replica to acknowledge before confirming a write, trading latency for zero data loss on failover.
**Usage:** "Sync replication to the standby costs five milliseconds per commit."
**Related:** asynchronous replication, quorum, durability
**Plain:** The main machine waits until at least one copy confirms it received a change before telling the app the change is saved. Saving is slower, but a confirmed change is not lost if the main machine fails.
**Simple:** You only say "sent" after your friend texts back "got it", so your message exists in two places before you move on.

### asynchronous replication (async replication)
**Meaning:** Replication where the primary confirms a write without waiting for replicas, trading possible data loss on failover for lower latency.
**Usage:** "Async replication across the ocean keeps writes fast and risks the last seconds."
**Related:** synchronous replication, replica lag, failover
**Plain:** The main machine confirms a change right away without waiting for copies. Saving is faster, but recent changes may be lost if it fails before the copies catch up.
**Simple:** You drop a letter in the mailbox and walk off; if the mail truck crashes, that letter never arrives.

### semi-synchronous replication
**Meaning:** A middle setting where the primary waits for a replica acknowledgement up to a timeout, then degrades to async rather than stalling.
**Usage:** "Semi-synchronous replication protects the last commit without blocking forever."
**Related:** synchronous replication, asynchronous replication
**Plain:** A database's main copy waits a limited time for a backup copy to confirm it got each change. If no confirmation arrives in time, the main copy stops waiting and carries on.
**Simple:** You text a friend and wait a minute for a thumbs-up. No reply comes, so you keep chatting anyway.

### replica lag (replication lag, replication delay)
**Meaning:** The time or transaction distance between a commit on the primary and its visibility on a replica.
**Usage:** "Replica lag hit twelve seconds, so read-your-writes broke on the replica."
**Related:** asynchronous replication, read replica, read-your-writes consistency
**Plain:** The delay between a change being saved on a database's main copy and that change showing up on a backup copy. It can be measured in time or in how many changes are still behind.
**Simple:** You post a photo on your phone, but your laptop still shows the old feed for a few seconds.

### read replica
**Meaning:** A replica dedicated to serving reads, offloading the primary and absorbing reporting or analytics traffic.
**Usage:** "Point the dashboard at a read replica so it cannot slow checkout."
**Related:** replica, primary-replica replication, replica lag
**Plain:** A copy of a database that only answers requests to look things up. It takes reading work, like reports, away from the main copy, which handles changes.
**Simple:** A library keeps a second copy of the catalog for browsing, so the front desk can focus on checking books out.

### read-your-writes consistency
**Meaning:** The expectation that a client sees its own just-committed writes, which requires reading from the primary or waiting for the replica to catch up.
**Usage:** "After signup we pin the session to the primary for read-your-writes consistency."
**Related:** replica lag, eventual consistency, consistency level
**Plain:** The promise that after you save something, you will see your own change when you look again. The app reads from the main copy, or waits for the backup copy to catch up.
**Simple:** You change your profile name, refresh the page, and your new name shows up right away.

### failover
**Meaning:** Promoting a replica to primary and redirecting writers after the old primary fails, ideally automatically and without losing acknowledged writes.
**Usage:** "Failover took ninety seconds while DNS and the proxy agreed on the new primary."
**Related:** promotion, split-brain, fencing
**Plain:** When a database's main copy fails, a backup copy is made the new main copy and apps are pointed to it. Ideally this happens automatically without losing changes that were already confirmed.
**Simple:** The lead singer loses their voice, so the backup singer steps up to the main microphone and the show continues.

### promotion (failover promotion)
**Meaning:** The act of making a replica the new primary, including catching it up and re-pointing writers.
**Usage:** "Promotion waited for the replica to replay the last archived segment."
**Related:** failover, replica, fencing
**Plain:** Turning a backup copy of a database into the new main copy. This includes bringing it fully up to date first, then pointing everything that saves changes at it.
**Simple:** A vice-captain finishes reading the coach's latest notes, then puts on the captain's armband, and the team now listens to them.

### split-brain
**Meaning:** A failure where two nodes each believe they are primary and accept divergent writes, requiring fencing to resolve.
**Usage:** "Split-brain created two valid order histories that had to be merged by hand."
**Related:** failover, fencing, quorum
**Plain:** A failure where two database copies both think they are the main copy and each accept different changes. Someone must shut one out to sort out the mess.
**Simple:** Two cashiers each think they run the only till, and by closing time their sales records no longer match.

### fencing (STONITH)
**Meaning:** Forcibly isolating or powering off a suspect old primary so it cannot accept writes after a new one is promoted.
**Usage:** "Fencing confirmed the old primary was down before promotion started."
**Related:** split-brain, failover, quorum
**Plain:** Forcibly cutting off or switching off an old main database copy that might still be running. This stops it from accepting changes once a new main copy has taken over.
**Simple:** A new manager takes over, and the old manager's keycard gets cancelled so they can't sign any more orders.

### sharding
**Meaning:** Splitting one logical dataset across many independent database nodes by a shard key, so no single node holds everything.
**Usage:** "Sharding by tenant_id keeps each customer's data on one shard."
**Related:** partition key, sharding strategies, shard
**Plain:** Splitting one big set of data across many separate database machines. A chosen value in each row decides which machine stores it, so no single machine holds everything.
**Simple:** A school splits student files into cabinets by last name: A to F in one cabinet, G to M in the next.

### shard
**Meaning:** One independent slice of a sharded dataset, typically a whole database instance holding its share of rows.
**Usage:** "Shard seven is hot because it holds the three largest tenants."
**Related:** sharding, shard key, hot shard
**Plain:** One separate slice of a dataset that has been split across machines. Each slice is usually a full database of its own, holding its share of the rows.
**Simple:** A huge phone book is torn into volumes, and the volume for names starting with S is one shard.

### shard key (partition key)
**Meaning:** The attribute whose value decides which shard or partition holds a row; its distribution determines balance.
**Usage:** "Pick the shard key so related rows land together and the distribution stays even."
**Related:** sharding, consistent hashing, hot shard
**Plain:** The value in each row that decides which slice of a split dataset stores it. How evenly those values spread out decides whether the slices stay balanced.
**Simple:** A post office sorts letters by postcode. If most letters share one postcode, one sorting bin overflows.

### hash sharding
**Meaning:** A sharding strategy hashing the shard key to a shard number, spreading keys evenly but scattering related rows.
**Usage:** "Hash sharding balanced the load but broke tenant-local joins."
**Related:** range sharding, shard key, consistent hashing
**Plain:** A way to split data where each row's key is scrambled into a number that picks its slice. This spreads rows evenly but scatters related rows across different slices.
**Simple:** Each card's number goes through a fixed formula that picks its pile: piles stay even, but the hearts end up scattered across all of them.

### range sharding
**Meaning:** A sharding strategy assigning contiguous ranges of the shard key to shards, keeping ordered ranges together at the risk of hot edges.
**Usage:** "Range sharding keeps each year's data separate and makes the newest shard hot."
**Related:** hash sharding, shard key, hot shard
**Plain:** A way to split data where each slice holds one unbroken run of key values, like A to F. Nearby values stay together, but the newest or busiest range can get overloaded.
**Simple:** A diary is split into one notebook per year. Only this year's notebook gets written in every day.

### consistent hashing
**Meaning:** A placement scheme hashing keys and nodes onto one ring so adding or removing a node moves only a proportional share of keys.
**Usage:** "Consistent hashing reshuffled a sixth of the data when we added one node."
**Related:** ring, virtual node, shard key
**Plain:** A way to place data where both items and machines are mapped onto the same circle. Adding or removing a machine moves only its fair share of items, not everything.
**Simple:** Kids sit around a round table, each owning the cookies up to the next kid. A new kid sits and takes cookies from one neighbor only.

### virtual node (vnode, replica token)
**Meaning:** Many tokens per physical node on a hashing ring, smoothing balance and making each node own many small ranges.
**Usage:** "256 virtual nodes per host evened out the gaps on the ring."
**Related:** consistent hashing, ring, shard
**Plain:** Each real machine takes many small spots on the circle used to place data, instead of one big spot. This spreads the data more evenly between machines.
**Simple:** Instead of each friend getting one big slice of pizza, everyone grabs many small squares, so the shares come out fair.

### hot shard (hot partition)
**Meaning:** A shard receiving a disproportionate share of traffic or data, becoming the bottleneck despite overall capacity.
**Usage:** "One celebrity tenant made a single hot shard."
**Related:** shard key, sharding, skewness
**Plain:** One slice of split data gets far more traffic or data than the others. That one slice slows everything down, even when the other slices have plenty of room.
**Simple:** Ten checkout lanes are open, but everyone queues at lane three because the celebrity cashier is there.

### partitioning
**Meaning:** Splitting one logical table into physical partitions governed by the same schema, so queries and maintenance can prune or drop whole slices.
**Usage:** "Partitioning by month lets us drop last year's data in seconds."
**Related:** partition pruning, sharding, range partitioning
**Plain:** Splitting one table into separate physical pieces that all follow the same layout. Searches can skip whole pieces, and old pieces can be thrown away in one go.
**Simple:** Your receipts go into one folder per month. Throwing out last year means tossing twelve folders, not sorting every receipt.

### partition pruning (partition elimination)
**Meaning:** Skipping partitions whose ranges cannot match a query predicate, so only relevant partitions are scanned.
**Usage:** "Partition pruning cut the scan from forty partitions to one."
**Related:** partitioning, range partitioning, index
**Plain:** When a search asks for data, the database skips every piece of a split table that cannot hold a match. Only the pieces that might hold matches get read.
**Simple:** Looking for a March receipt, you open only the March folder and leave the other eleven closed.

### range partitioning
**Meaning:** Partitioning by contiguous ranges of a key, most commonly time ranges, enabling cheap retention and archival drops.
**Usage:** "Range partitioning by day is how retention gets enforced."
**Related:** partitioning, partition pruning, hash partitioning
**Plain:** Splitting a table into pieces that each hold one unbroken range of values, usually dates. Dropping old data then means removing whole pieces at once.
**Simple:** Photos go into one album per day. To delete last month, you toss those thirty albums instead of picking photos out one by one.

### list partitioning
**Meaning:** Partitioning by assigning each distinct key value to a named partition, useful for small enumerated sets such as regions.
**Usage:** "List partitioning by country code maps one partition per market."
**Related:** range partitioning, hash partitioning
**Plain:** Splitting a table by putting each listed value into its own named piece. This works well when there are only a few known values, such as regions.
**Simple:** A warehouse has one shelf labeled France, one labeled Spain, one labeled Italy, and each order goes on its country's shelf.

### hash partitioning
**Meaning:** Partitioning by a hash of the key into a fixed number of partitions, balancing size without regard to ordering.
**Usage:** "Hash partitioning into sixteen slices balances the inserts evenly."
**Related:** range partitioning, hash sharding, partitioning
**Plain:** Splitting a table into a fixed number of pieces by scrambling each key into a piece number. The pieces stay about the same size, but order is not kept.
**Simple:** Raffle tickets are dropped into sixteen buckets by a shuffling machine, so each bucket fills up about equally.

### write amplification
**Meaning:** The ratio of physical bytes written to logical bytes changed, inflated by indexes, WAL, replication and compaction.
**Usage:** "Write amplification of eight means every kilobyte costs eight on disk."
**Related:** LSM compaction, WAL, index
**Plain:** How much more data actually gets written to disk than the change you made. Extra copies, logs and later tidying all add to the total.
**Simple:** You fix one typo, but the app saves the page, a backup, and a history entry, so one change becomes three writes.

### read amplification
**Meaning:** The ratio of physical data read to logical data needed, caused by index overhead, fragmentation and stale versions.
**Usage:** "Read amplification spiked when the covering index stopped covering."
**Related:** write amplification, index-only scan, bloom filter
**Plain:** How much more data gets read from storage than you actually needed. Scattered storage, lookup overhead and leftover old versions all add extra reading.
**Simple:** You want one recipe, but have to flip through three old notebooks to find the current version.

### scale-out (horizontal scaling)
**Meaning:** Growing capacity by adding nodes rather than enlarging one machine.
**Usage:** "The workload scales out by shard, not by a bigger instance."
**Related:** scale-up, sharding, replication
**Plain:** Adding more machines to handle more work, instead of making one machine bigger.
**Simple:** A busy café opens three more checkout counters instead of hiring one super-fast cashier.

### scale-up (vertical scaling)
**Meaning:** Growing capacity by moving to a larger machine with more CPU, RAM and faster storage.
**Usage:** "At our size, scale-up is still cheaper than operating forty shards."
**Related:** scale-out, sharding
**Plain:** Handling more work by moving to one bigger machine with more processing power, memory and faster storage.
**Simple:** Your phone runs out of space, so you buy a new phone with much more storage instead of carrying two.

### multi-primary replication (multi-leader replication)
**Meaning:** A topology where several nodes accept writes and reconcile them, trading conflict handling for write availability in every region.
**Usage:** "Multi-primary replication lets each region write locally and merge later."
**Related:** primary-replica replication, conflict resolution, eventual consistency
**Plain:** A setup where several database copies all accept changes and then sync them with each other. Every region can write locally, but clashing changes must be sorted out.
**Simple:** Two siblings edit the shopping list on separate phones while offline, then the lists merge when both reconnect.

### conflict resolution
**Meaning:** The rules deciding which of two concurrent writes to the same data survives, such as last-write-wins or application merge.
**Usage:** "Conflict resolution by version vector kept both edits instead of dropping one."
**Related:** multi-primary replication, last-write-wins, vector clock
**Plain:** The rules that decide what happens when two changes hit the same data at once. One may win, such as the latest, or the app may combine them.
**Simple:** Two people rename the same shared playlist at the same time, and the app keeps whichever name was saved last.

### cross-region replication
**Meaning:** Copying data between geographically distant regions, accepting propagation delay and regional failover complexity.
**Usage:** "Cross-region replication adds forty milliseconds of lag to the standby."
**Related:** replication, failover, replica lag
**Plain:** Data is copied between distant locations. This causes delays and makes handling failures more complex.
**Simple:** Copying files from a New York server to a Tokyo server makes the copy slower and harder to fix if something breaks.

### geo-partitioning (data residency partitioning)
**Meaning:** Placing data in the region its users or regulations require, often combined with per-region primaries.
**Usage:** "Geo-partitioning keeps EU tenants inside EU data centres."
**Related:** sharding, partitioning, multi-primary replication
**Plain:** Storing each piece of data in the region where its users are or where laws require it to stay. Each region often has its own main database copy.
**Simple:** A school keeps each student's records in the office of the campus they attend, not one central office.

### logical replication
**Meaning:** Replication at the level of row changes rather than physical pages, allowing selective tables and different physical layouts.
**Usage:** "Logical replication feeds the warehouse without copying the whole cluster."
**Related:** physical replication, replication, change data capture
**Plain:** Copying a database by sending the individual row changes, not raw storage blocks. This lets you copy only some tables, and the receiver can store them differently.
**Simple:** Instead of photocopying a whole notebook, you text your friend just the lines you changed today.

### physical replication
**Meaning:** Replication copying the primary's physical storage state, typically by shipping WAL segments, requiring matching major versions.
**Usage:** "Physical replication streams WAL to the standby byte for byte."
**Related:** logical replication, WAL, streaming replication
**Plain:** Copying a database by copying its raw stored bytes, usually by sending its change log. Both sides must run closely matching versions of the database software.
**Simple:** You clone a game console's hard drive exactly, which only works if the second console is the same model.

### streaming replication
**Meaning:** Continuous shipping of WAL from primary to replica as it is written, keeping lag near zero.
**Usage:** "Streaming replication replaced nightly base backups for the standby."
**Related:** physical replication, WAL, replica lag
**Plain:** The main database copy keeps sending its change log to a backup copy as each change is written, so the backup stays very close to up to date.
**Simple:** A live sports ticker updates your phone with each goal as it happens, instead of one summary at night.

### rebalancing (shard rebalancing)
**Meaning:** Moving shards or partitions between nodes after growth, failure or skew, ideally incrementally and without downtime.
**Usage:** "Rebalancing moved two shards off the full node overnight."
**Related:** consistent hashing, shard, sharding
**Plain:** Moving slices of data between machines after growth, failure or uneven load. Ideally this happens bit by bit without taking the service offline.
**Simple:** One shelf at the library is overflowing, so staff move a few boxes to an emptier shelf while the library stays open.

### skew (data skew, key skew)
**Meaning:** An uneven distribution of keys or bytes across shards, caused by a few very popular keys or tenants.
**Usage:** "Key skew from one viral account overloaded its shard."
**Related:** hot shard, shard key, hash sharding
**Plain:** Data spread unevenly across slices, usually because a few keys or customers are far more popular than the rest.
**Simple:** A class splits homework help by last name, but half the class is named Smith, so one helper gets swamped.

### scatter-gather query
**Meaning:** A query fanned out to many shards with results merged at the coordinator, expensive when the shard key is not in the predicate.
**Usage:** "Every scatter-gather hits forty shards to answer one tenant question."
**Related:** sharding, shard key, coordinator
**Plain:** A search sent to many slices of a split dataset at once, with the answers combined afterward. This gets costly when the search doesn't include the value that picks the slice.
**Simple:** You lost your keys, so you ask every friend to check their bags, then collect all the answers.

### full resharding
**Meaning:** Changing the shard mapping itself, requiring a copy-and-swap migration of most data rather than incremental movement.
**Usage:** "Doubling the shard count means full resharding, plan a cutover window."
**Related:** rebalancing, consistent hashing, sharding
**Plain:** Changing the rule for which slice holds which data. Most data must be copied into the new layout and then switched over, not just moved a bit at a time.
**Simple:** Moving from four filing cabinets to eight means refiling nearly every folder, then swapping cabinets in one go.

### anti-entropy repair (Merkle tree repair)
**Meaning:** A background process where replicas compare compact summaries of their data, typically Merkle trees, to find and copy over differing ranges. It brings replicas back in sync after missed writes in eventually consistent databases like Cassandra.
**Usage:** "Run anti-entropy repair weekly, or deleted data can come back from a replica that missed the tombstone."
**Related:** Merkle Tree, read repair, hinted handoff, eventual consistency
**Plain:** Copies of a database regularly compare fingerprints of their contents and fix any parts that don't match.
**Simple:** Like two people comparing short fingerprints of each chapter of their notes, then recopying only the chapters that differ.

### binlog (MySQL binary log)
**Meaning:** MySQL's log of committed data changes, in statement, row or mixed format, used for replication to replicas, point-in-time recovery and change data capture tools such as Debezium.
**Usage:** "Debezium reads the binlog in row format and streams every change to Kafka."
**Related:** MySQL (MariaDB), Change data capture (CDC), GTID (global transaction identifier), WAL (write-ahead log, transaction log)
**Plain:** A running record the MySQL database keeps of every saved change, used to copy data to other servers or rewind after a mistake.
**Simple:** Like a shop's till roll recording every sale, so the books can be rebuilt or copied to another branch.

### cascading replication (chained replication)
**Meaning:** A topology where some replicas receive changes from another replica instead of directly from the primary, reducing load and network traffic on the primary at the cost of extra lag down the chain.
**Usage:** "Use cascading replication for the far region, so its replicas stream from one local replica."
**Related:** streaming replication, Read replica, replica lag (replication lag, replication delay)
**Plain:** Instead of every copy getting updates straight from the main database, some copies pass the updates on to others.
**Simple:** Like a phone tree where the coach calls three parents and each of them calls three more.

### CockroachDB and YugabyteDB
**Meaning:** Distributed SQL databases that shard data automatically across nodes, replicate it with Raft consensus and provide serializable or strong transactional guarantees with PostgreSQL-compatible interfaces, surviving node and zone failures.
**Usage:** "We moved to CockroachDB so the ledger survives a zone outage without manual failover."
**Related:** NewSQL (distributed SQL), Spanner and TrueTime, Raft / quorum
**Plain:** Databases that spread data over many servers and keep working if some fail, while still behaving like a normal SQL database.
**Simple:** Like one shared notebook copied across several offices that stays correct even if one office floods.

### cross-shard query (cross-shard transaction)
**Meaning:** A query or transaction touching data on more than one shard, requiring scatter-gather reads or distributed commit protocols. It is slower and more failure-prone than single-shard operations, so shard keys aim to avoid it.
**Usage:** "Reporting by region is a cross-shard query, since we shard by customer ID."
**Related:** sharding, shard key (partition key), two-phase commit (2PC), distributed transaction
**Plain:** A request that needs data from several separate parts of a split-up database, which makes it slower and harder to do safely.
**Simple:** Like needing signatures from three branch offices instead of just walking to one desk.

### database proxy (ProxySQL)
**Meaning:** Middleware between applications and database servers that pools connections, routes reads and writes, handles failover and can cache or rewrite queries. ProxySQL, PgBouncer and cloud RDS Proxy are examples.
**Usage:** "Point the app at the database proxy, it sends writes to the primary and spreads reads over replicas."
**Related:** PgBouncer (connection pooler), read/write splitting, connection pool
**Plain:** A middleman between the app and the database that manages connections and decides which database server gets each request.
**Simple:** Like a switchboard operator who connects each caller to whichever clerk is free.

### delayed replica (time-delayed replica)
**Meaning:** A replica configured to apply changes only after a fixed delay, such as one hour. It provides a quick way to recover data after a destructive mistake like a dropped table before it replicates.
**Usage:** "Someone ran DELETE without WHERE, restore the rows from the one-hour delayed replica."
**Related:** Read replica, point-in-time recovery (PITR), backup
**Plain:** A copy of a database that purposely stays a bit behind, so if someone deletes data by mistake, the old data is still there.
**Simple:** Like a newspaper archive that's always a day behind, handy when today's page got ruined.

### directory-based sharding (lookup sharding)
**Meaning:** A sharding scheme where a lookup service or table maps each key or tenant to its shard. It allows flexible placement and moving tenants, at the cost of an extra lookup and a component that must stay available.
**Usage:** "With directory-based sharding we just move the big tenant to its own shard and update the lookup table."
**Related:** hash sharding, range sharding, shard key (partition key)
**Plain:** A split-up database uses a lookup list to know which part holds each customer's data.
**Simple:** Like a hotel front desk list telling you which floor each guest is staying on.

### gossip protocol (epidemic protocol)
**Meaning:** A peer-to-peer communication method where nodes periodically exchange state with a few random peers, so information such as membership and failure detection spreads through the cluster in logarithmic rounds.
**Usage:** "Cluster membership spreads via the gossip protocol, so a new node is known everywhere within seconds."
**Related:** failure detector, consensus (distributed consensus, agreement protocol), cluster membership
**Plain:** Computers in a group pass news to a few random neighbours, who pass it on, until everyone knows.
**Simple:** Like office gossip: tell two people, they each tell two more, and soon the whole floor knows.

### GTID (global transaction identifier)
**Meaning:** A unique ID assigned to every committed transaction in MySQL or MariaDB replication, so replicas track exactly which transactions they have applied. It makes failover and repointing replicas much simpler than file-and-position tracking.
**Usage:** "With GTID enabled, repointing the replicas to the new primary is one command."
**Related:** binlog (MySQL binary log), failover, MySQL (MariaDB)
**Plain:** A unique number stamped on every saved change in a MySQL database, so each copy knows exactly which changes it already has.
**Simple:** Like numbered pages in a manuscript, so any copy can say "I'm up to page 512".

### hinted handoff
**Meaning:** A technique in Dynamo-style databases where a node temporarily stores writes meant for an unavailable replica, with a hint, and delivers them once that replica comes back. It improves write availability during short outages.
**Usage:** "Hinted handoff covered the ten-minute node restart, but longer outages still need repair."
**Related:** sloppy quorum, anti-entropy repair (Merkle tree repair), read repair
**Plain:** If one database server is down, another server holds its updates and hands them over when it's back.
**Simple:** Like a neighbour taking in your parcel while you're away and giving it to you when you return.

### hot standby
**Meaning:** A replica that continuously applies changes from the primary and also serves read-only queries, ready to be promoted quickly on failover. In PostgreSQL the term names exactly this read-while-replaying mode.
**Usage:** "Send the reporting queries to the hot standby so they don't load the primary."
**Related:** Read replica, streaming replication, failover, Multi-AZ database (standby)
**Plain:** A backup copy of the database that stays up to date and can answer read requests, ready to take over if the main one fails.
**Simple:** Like a stand-in actor who watches every show from the wings and can step on stage instantly.

### Lamport timestamp (Lamport clock)
**Meaning:** A logical clock where each process keeps a counter, increments it on every event and takes the maximum seen on message receipt. It yields an ordering consistent with causality, though it cannot detect concurrent events.
**Usage:** "Order the log entries by Lamport timestamp, wall clocks on these nodes disagree by seconds."
**Related:** vector clock, clock skew, happens-before
**Plain:** A simple counter that computers pass around to agree on the order things happened, without trusting their real clocks.
**Simple:** Like numbering letters in a chain: reply with a higher number than the one you received.

### last-write-wins (LWW)
**Meaning:** A conflict resolution rule where, among concurrent updates to the same value, the one with the latest timestamp is kept and others are discarded. It is simple but can silently lose writes when clocks skew.
**Usage:** "The cart uses last-write-wins, so two devices editing at once can drop an item."
**Related:** CRDT (Conflict-Free Replicated Data Type), clock skew, eventual consistency
**Plain:** When two changes clash, the database keeps whichever one has the latest time and throws the other away.
**Simple:** Like a shared whiteboard where the last person to write over a line wins.

### leader election
**Meaning:** The process by which nodes in a distributed system choose a single coordinator, typically via consensus protocols like Raft or a lock in a coordination service, and pick a new one when it fails.
**Usage:** "The scheduler uses leader election, so only one instance runs the cron jobs at a time."
**Related:** consensus (distributed consensus, agreement protocol), Raft / quorum, fencing (STONITH), primary (leader, write primary)
**Plain:** A group of computers agrees on one of them to be in charge, and picks a new one if the leader stops responding.
**Simple:** Like a team choosing a captain and voting again if the captain gets injured.

### multi-tenancy (tenant isolation)
**Meaning:** Serving many customers from shared infrastructure while keeping their data apart, using a database per tenant, a schema per tenant, or shared tables with a tenant ID column. Each choice trades isolation against cost and operational effort.
**Usage:** "We're row-per-tenant with row-level security, but enterprise customers get their own database."
**Related:** Row-level security (RLS), sharding, SaaS
**Plain:** One system serves many customer companies at once while keeping each company's data separate.
**Simple:** Like an apartment block: shared building and plumbing, but each family has its own locked flat.

### NewSQL (distributed SQL)
**Meaning:** A class of databases that scale out horizontally like NoSQL systems while keeping SQL and ACID transactions, using automatic sharding and consensus replication. Spanner, CockroachDB, YugabyteDB and TiDB are examples.
**Usage:** "We outgrew a single Postgres node, so the shortlist is NewSQL options with Postgres compatibility."
**Related:** CockroachDB and YugabyteDB, Spanner and TrueTime, NoSQL, sharding
**Plain:** Databases that spread across many servers for growth but still use the familiar SQL language and keep strict correctness rules.
**Simple:** Like a chain of shops using one shared, always-correct stock list.

### oplog (MongoDB operations log)
**Meaning:** A capped collection on MongoDB replica set members recording every data-changing operation in idempotent form. Secondaries replay it to stay in sync, and its size sets how long a member can be offline and still catch up.
**Usage:** "The oplog window is only six hours, so a secondary down overnight needs a full resync."
**Related:** MongoDB, replica set, change stream (DynamoDB Streams, MongoDB change streams)
**Plain:** A rolling diary MongoDB keeps of every data change, which backup copies read to stay up to date.
**Simple:** Like a ship's log that the second crew reads to repeat every course change exactly.

### PACELC theorem
**Meaning:** An extension of the CAP theorem: if there is a network Partition, a system trades Availability against Consistency; Else, during normal operation, it trades Latency against Consistency. It explains design choices that CAP alone ignores.
**Usage:** "By PACELC, the store is PA/EL: it stays up in partitions and favours latency the rest of the time."
**Related:** availability (in CAP), consistency (strong consistency, eventual consistency), latency
**Plain:** A rule of thumb saying spread-out databases must choose: during network trouble, stay up or stay correct; otherwise, be fast or be perfectly up to date.
**Simple:** Like a group chat: answer quickly with what you know, or wait until everyone confirms the latest plan.

### Patroni (PostgreSQL high availability)
**Meaning:** An open-source high-availability manager for PostgreSQL that uses a distributed store such as etcd or Consul for leader election, automatically promoting a replica and reconfiguring the cluster when the primary fails.
**Usage:** "Patroni promoted the replica in twenty seconds when the primary's disk failed."
**Related:** leader election, failover, streaming replication, PostgreSQL (Postgres)
**Plain:** A tool that watches a group of PostgreSQL databases and automatically switches to a backup if the main one fails.
**Simple:** Like an automatic generator that kicks in the moment the mains power cuts.

### read repair
**Meaning:** A replica-sync mechanism where a coordinator detects that replicas returned different versions during a read and writes the newest version back to the stale ones. It fixes divergence for data that is actually read.
**Usage:** "Read repair fixed the hot keys, but rarely read rows still need a full anti-entropy repair."
**Related:** anti-entropy repair (Merkle tree repair), hinted handoff, quorum (read/write quorum, R + W > N)
**Plain:** While reading data, the database notices some copies are out of date and updates them on the spot.
**Simple:** Like noticing a friend's calendar has the old meeting time while comparing, and correcting it right then.

### read/write splitting
**Meaning:** Routing writes to the primary database and reads to replicas, done by the application, driver or a proxy. It scales read-heavy workloads but means some reads may see replica lag.
**Usage:** "Read/write splitting moved the dashboards to replicas, just pin reads after checkout to the primary."
**Related:** Read replica, database proxy (ProxySQL), replica lag (replication lag, replication delay)
**Plain:** Sending changes to the main database and lookups to its copies, so the main one has less work.
**Simple:** Like a shop where one clerk takes new orders and others only answer customers' questions.

### replica set
**Meaning:** A group of database nodes holding copies of the same data, with one primary taking writes and secondaries replicating it; members elect a new primary automatically if the current one fails. The term is central in MongoDB.
**Usage:** "Deploy a three-node replica set across zones so a primary failure triggers an automatic election."
**Related:** oplog (MongoDB operations log), leader election, MongoDB, failover
**Plain:** A small team of database servers keeping identical data, where one leads and the others take over if it fails.
**Simple:** Like three copies of the house keys held by family members, with one designated as main.

### replication slot (PostgreSQL)
**Meaning:** A PostgreSQL object that tracks how far a replica or logical decoding consumer has read and makes the server retain WAL until it is consumed. An abandoned slot can fill the disk with retained WAL.
**Usage:** "Disk filled up because a CDC connector's replication slot was idle for three days."
**Related:** logical replication, WAL (write-ahead log, transaction log), Change data capture (CDC)
**Plain:** A bookmark the PostgreSQL database keeps for each reader of its change log, keeping old log files until the reader catches up.
**Simple:** Like a post office holding your mail until you pick it up: forget it and the shelf overflows.

### sloppy quorum
**Meaning:** A relaxed quorum in Dynamo-style systems where reads and writes may count acknowledgements from any reachable nodes, not just the key's designated replicas. It boosts availability during failures but weakens consistency guarantees.
**Usage:** "With a sloppy quorum the write succeeded on fallback nodes, so an immediate read can still miss it."
**Related:** quorum (read/write quorum, R + W > N), hinted handoff, eventual consistency
**Plain:** When the usual servers are unavailable, the database accepts approvals from any available servers to keep working, accepting some risk of outdated reads.
**Simple:** Like counting votes from whoever turns up, not the committee, so decisions continue but may change later.

### Spanner and TrueTime
**Meaning:** Google's globally distributed SQL database, which uses TrueTime, an API exposing clock time with bounded uncertainty from GPS and atomic clocks, to give externally consistent transactions across regions by waiting out the uncertainty.
**Usage:** "Spanner waits out the TrueTime uncertainty on commit, so timestamps match real-world order."
**Related:** NewSQL (distributed SQL), clock skew, strong consistency (linearizability), CockroachDB and YugabyteDB
**Plain:** A worldwide database that uses very precise clocks, with known error margins, to keep transactions in a correct real-world order everywhere.
**Simple:** Like everyone waiting a few seconds before announcing a race result, so no clock difference can mix up winners.

### vector clock
**Meaning:** A logical clock made of one counter per node, incremented on local events and merged by element-wise maximum on message receipt. Comparing two vectors shows whether events are causally ordered or concurrent, which is used to detect conflicting replica writes.
**Usage:** "Both replicas updated the cart and the vector clocks are concurrent, so we have to merge the conflict."
**Related:** logical clock, eventual consistency, conflict resolution, CRDT (conflict-free replicated data type)
**Plain:** A list of counters, one per server, that records which changes each copy has seen. It tells whether one change came after another or both happened independently.
**Simple:** Two people editing copies of a shared list each keep a tally of whose edits they've seen, so clashing edits are easy to spot.

### Vitess / Citus (sharding middleware)
**Meaning:** Open-source layers that shard a relational database across many nodes: Vitess routes queries for MySQL through a proxy tier, and Citus is a Postgres extension that distributes tables and parallelizes queries across worker nodes. Apps keep using SQL while data scales horizontally.
**Usage:** "Instead of hand-rolling shard routing, let's put Vitess in front of MySQL."
**Related:** hash sharding, range sharding, full resharding, read replica
**Plain:** Tools that spread one big MySQL or Postgres database across many servers. The app still talks to it as if it were a single database.
**Simple:** A mail sorting office that sends each letter to the right branch, so customers still use one address.

### database branching
**Meaning:** Creating an isolated copy of a database, with schema and often data, in seconds by sharing unchanged storage pages with the original. Useful for previews and migration tests; branches from production contain real personal data unless it is masked.
**Usage:** "Every pull request gets its own database branch, so we test the migration on real volumes."
**Related:** Neon, copy-on-write B-tree, migration rehearsal, dynamic data masking
**Plain:** A quick copy of the database for trying things out without touching the original.
**Simple:** Laying tracing paper over a drawing: you only add what changes.

### serverless database (scale to zero)
**Meaning:** A managed database that adjusts compute to demand and may pause completely when idle, billed by use. Good for irregular load. The catch is a delay after a pause, and steady heavy load can cost more than a fixed server.
**Usage:** "The staging database scales to zero at night, production keeps a minimum size."
**Related:** managed database, cold start, compute separation, Neon
**Plain:** A database that grows and shrinks with demand and may switch off when idle.
**Simple:** A taxi instead of your own car: great now and then, expensive as a daily commute.

### Paxos
**Meaning:** A family of consensus algorithms that lets a group of nodes agree on a value although some may fail, as long as a majority responds. It is the classic foundation in this field but hard to understand, which was a motivation for creating Raft.
**Usage:** "The config store uses Paxos, so three of five nodes are enough to go on."
**Related:** consensus, quorum, leader election, partition tolerance
**Plain:** A method for several computers to agree on one answer, even if some fail.
**Simple:** A committee that can decide as long as more than half of the members pick up the phone.

### causal consistency
**Meaning:** A consistency level that guarantees everybody sees related operations in the right order, so nobody sees a reply before the message it answers. Unrelated operations may appear in different orders. Weaker than strong consistency, but it stays available during partitions.
**Usage:** "With causal consistency a comment never shows up before its post."
**Related:** eventual consistency, vector clock, read-your-writes consistency, monotonic reads and bounded staleness
**Plain:** Things that build on each other always appear in the right order.
**Simple:** You never hear the punchline before the joke.

### monotonic reads and bounded staleness
**Meaning:** Two promises for reading from replicas. Monotonic reads means a client never goes back to older data than it has already seen; bounded staleness means data is at most a given time or number of versions behind.
**Usage:** "The order vanished after a refresh because reads jump between replicas, we need monotonic reads."
**Related:** replica lag, read replica, read-your-writes consistency, causal consistency
**Plain:** What you have seen once does not disappear again, or is at most a little out of date.
**Simple:** A news feed that may lag a minute but never jumps back to yesterday.

### logical decoding (publication and subscription)
**Meaning:** PostgreSQL's way of turning the write-ahead log into a stream of row changes. It feeds change data capture tools and logical replication, where a publication names the tables and a subscription receives them. An unused slot makes the log pile up.
**Usage:** "Debezium reads through logical decoding, so watch the slot's lag."
**Related:** logical replication, replication slot, change data capture, WAL
**Plain:** The database reports every change as a readable stream to other systems.
**Simple:** A stock ticker that reports every trade as it happens.

### major version upgrade (pg_upgrade, blue-green upgrade)
**Meaning:** Moving a database to a new main version, whose data format may differ. pg_upgrade converts it in place with short downtime; a blue-green upgrade replicates to a new cluster and switches over. Test extensions and query plans first.
**Usage:** "Do the major version upgrade by logical replication, then we're only down for the switch."
**Related:** logical replication, cutover, plan regression, database extension
**Plain:** Moving the database to a new generation without losing anything or closing for long.
**Simple:** Building the new bridge beside the old one and rerouting traffic one night.

### schema per tenant (pooled vs siloed tenancy)
**Meaning:** Giving each customer their own schema or database instead of a tenant column in shared tables. Isolation and single restores get easier, but thousands of schemas slow down migrations. Shared tables scale better and need strict filters or row-level security.
**Usage:** "With 5,000 customers, schema per tenant makes every migration a night shift."
**Related:** multi-tenancy, row-level security, noisy neighbor, schema migration
**Plain:** Each customer gets their own set of tables instead of sharing.
**Simple:** Detached houses versus flats: more privacy, but far more roofs to repair.
