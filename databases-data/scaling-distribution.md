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

### high availability (HA)
**Meaning:** Designing a database setup so it keeps serving when a server fails, typically with standby copies, failure detection and automatic failover. It is measured by how much downtime and data loss are acceptable.
**Usage:** "One primary and no standby isn't high availability, a dead disk takes us down."
**Related:** failover, replication, recovery time objective, quorum
**Plain:** The system stays usable even when one machine breaks, because another is ready to take over.
**Simple:** A hospital has a backup generator that starts when the power cuts out, so the machines keep running.

### cluster node (database node)
**Meaning:** One database server instance that belongs to a cluster. Depending on the design it may hold a full copy, one shard of the data, or only process queries, and it has a role such as primary or replica.
**Usage:** "Node three is lagging, take it out of the read pool until it catches up."
**Related:** cluster, primary, replica, coordinator node
**Plain:** One of the computers that together make up a larger database.
**Simple:** One rower in a boat crew. The boat moves as a team, but each seat can be pointed at and replaced.

### cluster
**Meaning:** A group of database servers managed together so they act as one service, for availability, more read capacity or spreading data across machines. In PostgreSQL the word also means the set of databases run by one server instance.
**Usage:** "The cluster has one primary and two replicas, and clients connect through a single address."
**Related:** cluster node, replication, sharding, failover
**Plain:** Several database computers working together so that, from outside, they look like one.
**Simple:** A taxi company has many cars but one phone number, and you don't care which car picks you up.

### availability zone (multi-AZ)
**Meaning:** An isolated data center location within a cloud region, with its own power and networking. A multi-AZ database keeps a standby or replicas in another zone, so one zone's outage doesn't take the data down.
**Usage:** "Turn on multi-AZ, otherwise the standby sits in the same building as the primary."
**Related:** region, standby, synchronous replication, failover
**Plain:** A separate building or group of buildings of a cloud provider. Keeping a copy in a second one protects against a local outage.
**Simple:** You keep a spare house key with a friend across town, not under your own doormat.

### single point of failure (SPOF)
**Meaning:** Any one component whose loss stops the database service, such as the only primary without a standby, a lone connection proxy or one storage volume. It is removed by adding redundancy and testing that takeover works.
**Usage:** "We replicated the database, but the single pooler in front of it is still a SPOF."
**Related:** high availability, redundancy, failover, connection pooler
**Plain:** One part that everything depends on. If it breaks, the whole thing stops.
**Simple:** A house with one bridge to the mainland: if the bridge closes, nobody gets in or out.

### consensus
**Meaning:** How database replicas agree on a single order of changes, and on who leads, even when some nodes fail or messages are delayed. A change counts as committed once enough members have durably accepted it.
**Usage:** "Writes go through consensus, so losing one of three nodes doesn't lose committed data."
**Related:** Raft, Paxos, quorum, leader election
**Plain:** The copies of the data agree among themselves what happened and in which order, so they don't end up telling different stories.
**Simple:** Club members keep their own minutes, and a decision only counts once most of them have written down the same thing.

### Raft
**Meaning:** A consensus algorithm in which the members elect a leader that appends changes to a replicated log. An entry is committed once a majority has stored it. Several distributed databases and coordination stores use it.
**Usage:** "Each range is its own Raft group, so a node failure only triggers elections for the ranges it led."
**Related:** consensus, leader election, replication log, quorum
**Plain:** A set of rules by which several computers pick one boss and keep identical records, even if some of them fail.
**Simple:** A group chooses one note taker. Everyone copies their notes, and if the note taker leaves, they vote for a new one.

### majority vote (odd number of nodes)
**Meaning:** The rule that more than half of the voting members must agree before a leader is chosen or a write is committed. Clusters usually have an odd number of voters, since an extra even member adds no fault tolerance.
**Usage:** "Four nodes still only survive one failure, so run three or five for the majority vote."
**Related:** quorum, split brain, consensus, witness
**Plain:** More than half must say yes. This stops two separate halves from both thinking they are in charge.
**Simple:** Three friends pick a film. Any two can decide, and there can never be two winning choices at once.

### witness (arbiter)
**Meaning:** A cluster member that votes in elections or quorum decisions but holds no full copy of the data and serves no queries. It breaks ties cheaply, though it adds no extra copy to recover from.
**Usage:** "Put a witness in a third zone so the two data nodes can tell who is cut off."
**Related:** quorum, split brain, failover, majority vote
**Plain:** A small extra server that only helps decide who is in charge. It keeps none of the actual data.
**Simple:** A referee plays for neither team but settles who has the ball.

### network partition
**Meaning:** A network fault that splits a database cluster into groups that cannot reach each other although the nodes may still be running. The system must then refuse some requests or risk copies that disagree.
**Usage:** "During the network partition the minority side stopped accepting writes, which is exactly what we want."
**Related:** split brain, CAP theorem, quorum, fencing
**Plain:** The connection between servers breaks, so some can no longer hear the others even though all are still on.
**Simple:** Two shop branches lose their phone line and both keep selling the same last item.

### heartbeat (failure detector)
**Meaning:** A small message sent at regular intervals between database nodes or to a monitor. If none arrives within a timeout, the node is suspected dead, which may start a failover. Silence can also mean it is only slow or unreachable.
**Usage:** "The heartbeat timeout is too short, a long pause on the primary already triggers failover."
**Related:** failover, timeout, false failover, health check
**Plain:** A regular "I'm still here" signal. When it stops, the others assume something is wrong.
**Simple:** A night guard radios in every ten minutes, and a missed call sends someone to check.

### false failover (flapping)
**Meaning:** A failover started although the primary was healthy, for example because of a network blip or a long stall. Flapping is when roles switch back and forth repeatedly, causing dropped connections and a risk of data loss.
**Usage:** "The cluster is flapping between the two nodes, raise the detection timeout."
**Related:** heartbeat, failover, split brain, fencing
**Plain:** The system wrongly decides the main server died and hands its job to another, sometimes again and again.
**Simple:** A smoke alarm that goes off for toast, and everyone keeps running outside and back in.

### switchover (planned failover)
**Meaning:** A deliberate exchange of roles between primary and standby, usually for maintenance. Writes are paused, the standby catches up completely and is promoted, so no committed data should be lost.
**Usage:** "We'll do a switchover to the standby, patch the old primary and switch back next week."
**Related:** failover, failback, rolling upgrade, replication lag
**Plain:** The team moves the main job to the backup server on purpose and in order, for example to update the first one.
**Simple:** A shift change at work: the outgoing person briefs the next one before leaving.

### failback
**Meaning:** Moving the primary role back to the original server or site after a failover. The old primary must first be resynchronized or rebuilt, because it may be missing new changes or hold ones the others never received.
**Usage:** "Don't rush the failback, the old primary has to be rewound and caught up first."
**Related:** failover, switchover, pg_rewind, replica rebuild
**Plain:** Going back to the usual main server once it has been repaired and brought up to date.
**Simple:** After the road works end, traffic returns from the detour, but only once the old road is finished.

### data loss on failover
**Meaning:** Committed changes that had not yet reached the promoted replica and therefore vanish when it takes over. It is a risk with asynchronous replication. Synchronous replication reduces it at the price of slower commits.
**Usage:** "We lost the last two seconds of orders in the failover because replication was asynchronous."
**Related:** asynchronous replication, synchronous replication, recovery point objective, replication lag
**Plain:** The backup takes over but hadn't received the newest changes yet, so those are gone.
**Simple:** You photocopy your notebook every evening. If it gets lost at noon, the morning's notes are missing from the copy.

### replication topology
**Meaning:** The arrangement of which database servers send changes to which, such as one primary with several replicas, a cascading chain or multiple primaries. It affects lag, failover options and whether write conflicts can happen.
**Usage:** "Draw the replication topology before failover day, half of us think replica two feeds replica three."
**Related:** cascading replication, multi-primary, primary, replica
**Plain:** The map of which copy of the database gets its updates from which.
**Simple:** A phone tree shows who calls whom, so news reaches everyone without one person calling them all.

### statement-based vs row-based replication
**Meaning:** Statement-based replication sends the SQL that ran, and the replica runs it again. Row-based replication sends the changed rows. Statements can be compact but give different results with nondeterministic functions, while row changes are predictable and often larger.
**Usage:** "Switch the binlog to row format, UUID() in that insert isn't safe with statement-based replication."
**Related:** binary log, logical replication, deterministic function, replication lag
**Plain:** A copy can be kept up to date by repeating the commands or by sending over what actually changed.
**Simple:** You can tell a friend "roll the dice" or "I got a five". Only the second gives them your result.

### replication broken (replication stopped)
**Meaning:** A state in which a replica no longer receives or applies changes, for example after an apply error, a lost connection or missing log files. Its data goes stale while it may still answer reads.
**Usage:** "Replication is broken on the reporting replica, it stopped on a duplicate key last night."
**Related:** replication lag, replica rebuild, replication slot, monitoring
**Plain:** The copy stopped getting updates. It still looks fine but shows more and more outdated information.
**Simple:** A station clock that has frozen still shows a time, just not the right one.

### replica rebuild (reseeding)
**Meaning:** Replacing a replica's data with a fresh copy from the primary or a backup and then resuming replication. It is used when the replica has diverged, is corrupted or needs log files that no longer exist.
**Usage:** "The logs it needs are already deleted, so we have to reseed the replica."
**Related:** base backup, replication, WAL archive, pg_basebackup
**Plain:** Throwing away a broken copy and making a new one from a good source, then letting it follow changes again.
**Simple:** Your copy of the recipe book is full of mistakes, so you photocopy the original again instead of fixing each page.

### replication conflict (canceling statement due to conflict with recovery)
**Meaning:** On a PostgreSQL standby, incoming changes can remove row versions or take locks that a running read query still needs. After a configurable delay the standby cancels the query so replication can continue.
**Usage:** "The long report keeps dying on the replica with a recovery conflict, raise max_standby_streaming_delay or turn on hot_standby_feedback."
**Related:** hot_standby_feedback, vacuum, replication lag, MVCC
**Plain:** A slow search on a copy gets stopped because the copy needs to apply newer changes.
**Simple:** You're still reading the old poster when the staff must put up the new one, and eventually they take it down.

### Group Replication and Galera (InnoDB Cluster)
**Meaning:** Two systems that keep several MySQL-family servers in step, checking transactions for conflicts across members at commit. MySQL's InnoDB Cluster is built on Group Replication, while Galera is used by MariaDB and Percona XtraDB Cluster.
**Usage:** "With Galera a commit can fail on conflict, so the app has to retry it."
**Related:** multi-primary, quorum, certification, MySQL Router
**Plain:** Add-ons that let several MySQL servers work as one team and agree on changes, so one can fail without stopping the service.
**Simple:** A few clerks share one booking list and check each new entry with each other before it counts.

### Always On availability groups
**Meaning:** A SQL Server feature that replicates a chosen set of databases from a primary replica to secondary replicas and fails them over together. Secondaries can be synchronous or asynchronous and may serve reads.
**Usage:** "Add the new database to the availability group, or it stays behind after a failover."
**Related:** listener, synchronous commit, failover cluster, log shipping
**Plain:** SQL Server's way of keeping live copies of several databases on other machines, which can take over as one package.
**Simple:** When a family moves to the spare apartment, everyone moves together, so no child is left behind.

### Oracle RAC and Data Guard
**Meaning:** RAC (Real Application Clusters) runs several Oracle instances on different servers against one shared database, covering server failure. Data Guard keeps separate standby databases up to date, covering loss of storage or a whole site.
**Usage:** "RAC won't save us if the storage dies, that's what the Data Guard standby is for."
**Related:** shared-disk architecture, standby database, redo log, failover
**Plain:** Two Oracle safety tools. One lets several computers serve the same data, the other keeps a second copy elsewhere.
**Simple:** RAC is two cashiers sharing one cash register drawer. Data Guard is a second drawer kept up to date in another shop.

### pgpool-II
**Meaning:** Middleware that sits between applications and PostgreSQL servers. It can pool connections, send read queries to replicas, and detect a failed server and run failover scripts.
**Usage:** "Pgpool-II sent the SELECT to a lagging replica, so the user didn't see their own change."
**Related:** PgBouncer, connection pooling, load balancing, replication
**Plain:** A go-between in front of Postgres that shares connections and spreads the reading work over copies.
**Simple:** A receptionist who sends callers with questions to whichever colleague is free, but change requests always to the manager.

### active-active vs active-passive
**Meaning:** In active-passive, one server or site takes the writes and another waits to take over. In active-active, several serve traffic at once, which uses the hardware better but requires a way to prevent or resolve conflicting writes.
**Usage:** "We stayed active-passive, nobody wanted to write conflict resolution for the order table."
**Related:** multi-primary, failover, conflict resolution, standby
**Plain:** Either one server works while a spare waits, or several work at the same time and must stay in agreement.
**Simple:** One driver with a sleeping co-driver, compared with two delivery vans that must not deliver the same parcel twice.

### region failover
**Meaning:** Switching the database service to a copy in another geographic region after a major outage. Cross-region replication is usually asynchronous, so recent writes may be lost, and applications, secrets and addresses have to move too.
**Usage:** "The region failover promoted the database in minutes, but the app still pointed at the old address."
**Related:** disaster recovery, availability zone, asynchronous replication, recovery point objective
**Plain:** If a whole area of a cloud provider goes down, a copy in a far-away location takes over.
**Simple:** A company whose city office floods moves work to its office in another country, where the files were copied.

### data locality (co-location)
**Meaning:** Placing rows that are used together on the same node, typically by sharding related tables on the same key. Joins and transactions can then run on one node without moving data over the network.
**Usage:** "Shard orders and order items by customer ID so they're co-located."
**Related:** shard key, distributed join, reference table, sharding
**Plain:** Keeping pieces of information that belong together on the same computer, so nothing has to be fetched from elsewhere.
**Simple:** You store the teapot, cups and tea in one cupboard instead of three rooms.

### reference table (broadcast table)
**Meaning:** A small, rarely changing table that a distributed database copies in full to every node, such as countries or product types. Any shard can join against it locally.
**Usage:** "Make currencies a reference table, then the join doesn't need a shuffle."
**Related:** data locality, distributed join, sharding, lookup table
**Plain:** A small list that every server keeps its own copy of, because they all need to look things up in it.
**Simple:** Every classroom hangs up the same times table poster instead of sending pupils to one shared room.

### tenant ID as shard key
**Meaning:** Using the customer organization's ID to decide which shard its rows live on. Queries for one customer stay on one node, but a very large customer can overload its shard and reports across customers must visit all shards.
**Usage:** "Tenant ID as shard key works until one tenant is half of our traffic."
**Related:** multitenancy, shard key, hot shard, data locality
**Plain:** All data of one client company is kept together on one server.
**Simple:** A storage firm gives each family's boxes one room, which is tidy until one family owns half the boxes.

### global unique ID (Snowflake ID, ULID)
**Meaning:** An identifier that many machines can create without asking a central counter and without clashing, such as a UUID, ULID or Snowflake ID. The last two start with a timestamp, so new keys sort roughly by creation time.
**Usage:** "Auto increment won't work across shards, use ULIDs."
**Related:** UUID, auto increment, sequence, sharding
**Plain:** An ID that any server can make up on its own and still be practically sure no other one uses it.
**Simple:** A ticket number made of the date, the counter's number and a running count can't match one from another counter.

### clock skew
**Meaning:** The difference between the clocks of database servers. It can make later writes look older, upset last-write-wins conflict resolution and expire leases at the wrong time, so time synchronization is monitored.
**Usage:** "The newer update got overwritten because of clock skew between the two primaries."
**Related:** NTP, last write wins, hybrid logical clock, logical clock
**Plain:** Computers don't agree exactly on what time it is, which can mix up the order of events.
**Simple:** Two friends date their notes with watches a few minutes apart, so the reply can appear older than the question.

### hybrid logical clock (HLC)
**Meaning:** A timestamp that combines the server's physical time with a logical counter. It stays close to real time while still ordering causally related events correctly despite moderate clock differences. Some distributed databases use it to order transactions.
**Usage:** "HLC timestamps keep cause before effect even when one node's clock runs slow."
**Related:** clock skew, Lamport timestamp, happens-before, MVCC
**Plain:** A time stamp with an extra counter, so events that depend on each other keep the right order.
**Simple:** If a letter you receive is dated later than your own clock, you date your reply just after it, not before.

### happens-before
**Meaning:** The ordering that says one operation could have influenced another, for example a write that a client saw before writing again. Operations with no such link are concurrent, and replicas may need a rule to merge them.
**Usage:** "Neither update happens-before the other, so the database reports both versions as a conflict."
**Related:** causal consistency, vector clock, Lamport timestamp, conflict resolution
**Plain:** A way to say which change came first because the later one knew about it.
**Simple:** An answer must come after its question, but two people talking in separate rooms have no clear order.

### CRDT (conflict-free replicated data type)
**Meaning:** A data structure whose concurrent updates can be merged so that all replicas that have seen the same updates end in the same state, without coordination. Some multi-region and key-value databases offer them for counters, sets and maps.
**Usage:** "Use a CRDT counter for likes, then both regions can increment and still agree."
**Related:** eventual consistency, multi-primary, conflict resolution, vector clock
**Plain:** Data designed so copies changed in different places can always be combined into one agreed result.
**Simple:** Two helpers each keep their own tally of visitors, and the total is both tallies added, whoever reports first.

### quorum write failure (not enough replicas)
**Meaning:** A write rejected or reported as uncertain because fewer copies than required confirmed it. Some copies may still have stored it, so the client should treat the outcome as unknown and retry safely.
**Usage:** "Two replicas were down and writes failed with not enough replicas, so check the consistency level."
**Related:** quorum, replication factor, idempotency, consistency level
**Plain:** The save is refused because too few of the copies answered. It might still have reached some of them.
**Simple:** A contract needs two of three signatures. With only one available, it doesn't count, though that one signature is on the paper.

### session consistency
**Meaning:** A guarantee scoped to one client's session: it reads its own writes and doesn't see data go backward between reads. Other clients may still see older values for a while.
**Usage:** "Session consistency is enough here, users only need to see their own changes right away."
**Related:** read-your-writes, monotonic reads, eventual consistency, session token
**Plain:** You always see your own latest changes, even if others see them a bit later.
**Simple:** After you rearrange your desk you see it instantly, while a colleague's photo of it is still from this morning.

### consistency boundary
**Meaning:** The set of data that must change together and obey its rules at every commit, usually what one transaction covers. Data outside the boundary can be updated later and is allowed to lag.
**Usage:** "Order and order lines are inside one consistency boundary, the search index isn't."
**Related:** transaction, aggregate, eventual consistency, transactional outbox
**Plain:** The line around the pieces of data that must always match each other at once.
**Simple:** Your bank moves money out and in as one step, but the printed statement can arrive next week.

### split shard vs merge shard (range split)
**Meaning:** Splitting divides a shard or key range into smaller ones when it grows too large or busy. Merging combines small or quiet neighbors to cut overhead. Both move ownership of data while the system keeps serving.
**Usage:** "The range split itself automatically once that customer's data grew past the size limit."
**Related:** sharding, rebalancing, hot shard, range partitioning
**Plain:** Cutting an overfull part of the data in two, or joining two half-empty parts.
**Simple:** A phone book volume that gets too thick becomes two, A to K and L to Z.

### distributed join (data shuffle)
**Meaning:** A join whose matching rows sit on different nodes, so rows are repartitioned by the join key or one side is sent to all nodes. The network transfer often dominates the query's cost.
**Usage:** "The plan shows a shuffle of both big tables, co-locate them on customer ID."
**Related:** data locality, reference table, broadcast join, shard key
**Plain:** Combining two lists that are spread over several computers, which means sending data back and forth.
**Simple:** To match socks split between two houses, someone has to carry socks across town first.

### coordinator node
**Meaning:** The node that receives a distributed query, decides which nodes hold the needed data, sends them parts of the work and combines the results. Depending on the system it is a dedicated server or whichever node the client contacted.
**Usage:** "The coordinator ran out of memory sorting the rows every shard sent back."
**Related:** scatter-gather, sharding, cluster node, query planner
**Plain:** The server that takes your question, asks the others for their parts and puts the answer together.
**Simple:** A quiz team captain hands out questions to teammates and writes down the final sheet.

### shared-nothing architecture
**Meaning:** A design where every node has its own processors, memory and disks and owns part of the data, communicating only over the network. It scales out by adding nodes, but cross-node queries and rebalancing cost extra.
**Usage:** "It's shared-nothing, so adding nodes means moving data around."
**Related:** sharding, shared-disk architecture, MPP, rebalancing
**Plain:** Each computer in the group keeps and handles its own share of the data and borrows nothing from the others.
**Simple:** Market stalls each with their own stock and cash box: more stalls serve more people, but no stall has everything.

### shared-disk architecture
**Meaning:** A design where several database servers with separate memory access the same storage. Any node can read any data, but the nodes must coordinate locks and cached pages.
**Usage:** "With shared-disk you can add a compute node without moving data, but watch the cache coordination."
**Related:** Oracle RAC, shared-nothing architecture, cache coherence, distributed lock
**Plain:** Several computers work on one common set of stored data and have to avoid stepping on each other.
**Simple:** Roommates with separate rooms but one fridge: anyone can reach everything, so they leave notes on what's being used.

### separation of storage and compute
**Meaning:** An architecture where query processing runs on machines that are separate from a shared storage service. Each side can be resized on its own, and compute can be stopped while the data stays.
**Usage:** "Storage and compute are separate here, so pause the cluster at night and pay only for the data."
**Related:** serverless database, object storage, autoscaling, cloud data warehouse
**Plain:** The part that stores information and the part that works on it are rented and sized separately.
**Simple:** Your photos stay in online storage while you use a small or powerful computer depending on the editing job.

### MPP (massively parallel processing)
**Meaning:** A way of running analytical queries in which many nodes each work on their own slice of the data at the same time and the partial results are combined. Many data warehouses work this way.
**Usage:** "The warehouse is MPP, so a skewed distribution key leaves one node doing all the work."
**Related:** data warehouse, distributed join, data skew, column store
**Plain:** A huge question is split among many computers that work side by side and then pool their answers.
**Simple:** A hundred people each count the ballots from one box, then add up their numbers.

### change data capture (CDC)
**Meaning:** Reading the inserts, updates and deletes made in a database, often from its transaction log, and passing them to other systems. It keeps warehouses, caches and search indexes current without repeated full exports.
**Usage:** "We use CDC to feed the warehouse, so there's no nightly dump anymore."
**Related:** Debezium, logical decoding, event stream, transaction log
**Plain:** Noticing every change in a database and forwarding it to other places that need to know.
**Simple:** Instead of recopying the whole address book, you send around only the entries that changed today.

### Debezium
**Meaning:** An open source change data capture platform that reads database transaction logs and emits row changes as events. It is commonly run with Apache Kafka and has connectors for several databases.
**Usage:** "Debezium picks up the outbox rows and publishes them to Kafka."
**Related:** change data capture, Apache Kafka, Kafka Connect, transactional outbox
**Plain:** A free tool that watches a database and announces each change to other programs.
**Simple:** A news ticker for your data: whenever a record is added or altered, a short message goes out.

### message queue
**Meaning:** A service between producers and consumers that holds messages until they are processed. Next to a database it takes slow or bursty work off the request path so writes happen at a steady rate.
**Usage:** "Put the exports on a message queue so they don't hammer the database all at once."
**Related:** queue table, transactional outbox, backpressure, consumer
**Plain:** A waiting line for tasks or notes, worked through one by one when there is time.
**Simple:** Orders clipped to a rail in a café wait there until the barista gets to them.

### backpressure
**Meaning:** Signaling writers to slow down when the database cannot keep up, for example by bounding queues, limiting connections or stalling writes while compaction catches up. Without it, backlogs and timeouts pile up.
**Usage:** "The import has no backpressure, it just keeps opening connections until the database falls over."
**Related:** write stall, connection pooling, rate limiting, message queue
**Plain:** When the receiver is too busy, the sender is made to wait instead of piling on more.
**Simple:** A highway on-ramp light lets cars in one at a time so the road doesn't jam.

### autoscaling
**Meaning:** Automatically adding or removing database compute capacity or read replicas based on load. It handles changing demand, but new nodes take time to start and warm up, and write capacity is usually harder to scale.
**Usage:** "Autoscaling added two readers, but the writer is still the bottleneck."
**Related:** read replica, serverless database, horizontal scaling, connection routing
**Plain:** The system gives itself more computing power when busy and less when quiet.
**Simple:** A supermarket opens extra checkouts when lines grow and closes them later.

### connection routing (reader endpoint)
**Meaning:** Directing each database connection to a suitable server, for example through a writer address for the primary and a reader endpoint that spreads connections over replicas. Reads sent to replicas may be slightly stale.
**Usage:** "Point the reporting job at the reader endpoint, not at the primary."
**Related:** read/write splitting, proxy, load balancing, replication lag
**Plain:** One address for changing data and another for just reading, so the work is spread over several servers.
**Simple:** A bank has one window for paying in money and several others for checking balances.

### rolling upgrade (node by node update)
**Meaning:** Updating a database cluster one member at a time while the others keep serving. Replicas go first, then the primary after a switchover, and old and new versions must be able to work together during the process.
**Usage:** "Do a rolling upgrade, replicas first, then switch over and patch the old primary."
**Related:** switchover, high availability, logical replication, maintenance window
**Plain:** Updating servers one after another so the service never has to close completely.
**Simple:** Repainting a parking garage one floor at a time while cars keep using the others.

### capacity planning
**Meaning:** Estimating how data volume, memory needs, connections and query load will grow, and providing hardware or cloud capacity before limits are hit. It rests on measured trends and on load tests.
**Usage:** "Capacity planning says the disk is full in five months at this growth rate."
**Related:** monitoring, load testing, scaling, storage growth
**Plain:** Working out ahead of time how big and fast the database needs to be, so it doesn't run out of room.
**Simple:** Parents buy a coat one size up because they can see how fast the child is growing.

### vertical partitioning
**Meaning:** Splitting data by columns or tables instead of rows, for example moving large or rarely read columns into a separate table, or giving a group of tables its own database. It keeps hot rows small or spreads load.
**Usage:** "Move the bio and avatar blob into a side table, that's vertical partitioning and the hot rows get much smaller."
**Related:** horizontal partitioning, sharding, normalization, TOAST
**Plain:** Cutting a table lengthwise, so often used fields are kept apart from bulky or rarely used ones.
**Simple:** You keep your everyday cards in your wallet and the passport in a drawer.

### multi-region latency
**Meaning:** The delay added when database nodes in distant regions must communicate. A write that waits for confirmation from another region takes at least one network round trip, which no tuning can remove.
**Usage:** "Synchronous commit across continents means multi-region latency on every single write."
**Related:** round-trip time, synchronous replication, quorum, data locality
**Plain:** Servers far apart take longer to agree, so saving something can feel slower.
**Simple:** Agreeing on a date by postcard with a friend overseas takes far longer than asking your neighbor.

### CQRS (command query responsibility segregation)
**Meaning:** A design that uses one model for changes and a separate one for reads, often with its own tables or database shaped for the queries. The read side is typically updated afterward and can lag.
**Usage:** "With CQRS the dashboard reads from its own denormalized table and doesn't touch the order schema."
**Related:** event sourcing, materialized view, read model, eventual consistency
**Plain:** Writing data and looking it up are handled by two separate arrangements, each built for its job.
**Simple:** A shop records sales in the register but shows customers a separate price board made from that data.

### event sourcing
**Meaning:** Storing every state change as an immutable event and computing current state by replaying them, often with snapshots to save time. The database keeps full history, but queries usually need separately built read tables.
**Usage:** "We use event sourcing for accounts, so we can rebuild the balance as of any date."
**Related:** event table, CQRS, snapshot, projection
**Plain:** Instead of saving only how things are now, you save every step that led there.
**Simple:** A chess score sheet lists each move, and replaying them gives you the board at any point.

### chaos testing (fault injection)
**Meaning:** Deliberately causing failures, such as killing a database node, delaying the network or filling a disk, to check that failover and recovery behave as expected. It is done with a limited blast radius and a way to stop.
**Usage:** "We killed the primary in staging and found the app never reconnects, that's why we do fault injection."
**Related:** failover, resilience, high availability, staging environment
**Plain:** Breaking things on purpose, in a controlled way, to see whether the system recovers.
**Simple:** A fire drill: you rehearse the emergency on a calm day to find the stuck door.
