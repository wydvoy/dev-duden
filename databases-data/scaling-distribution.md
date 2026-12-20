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
