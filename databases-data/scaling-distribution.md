# Scaling & Distribution

Vocabulary for growing a database beyond one node: copying data, splitting it, routing to it and surviving failures.

---

### replication
**Meaning:** Keeping copies of the same data on multiple nodes so reads scale and a node failure does not lose the service.
**Usage:** "Replication saved us when the primary host died at peak."
**Related:** primary-replica replication, read replica, replica lag

### primary-replica replication (master-slave replication, leader-follower)
**Meaning:** A topology with one primary accepting writes and one or more replicas replaying its changes to serve reads.
**Usage:** "Route reporting reads to the replica in primary-replica replication."
**Related:** replication, read replica, failover

### primary (leader, write primary)
**Meaning:** The node authorised to accept writes and to order them into the replication stream.
**Usage:** "Only the primary accepts writes, replicas reject them."
**Related:** replica, failover, promotion

### replica (follower, secondary)
**Meaning:** A copy of the primary's data kept current by replaying its log or changes, usually read-only.
**Usage:** "The replica lags two seconds behind during the nightly import."
**Related:** primary, read replica, replica lag

### synchronous replication (sync replication)
**Meaning:** Replication where the primary waits for at least one replica to acknowledge before confirming a write, trading latency for zero data loss on failover.
**Usage:** "Sync replication to the standby costs five milliseconds per commit."
**Related:** asynchronous replication, quorum, durability

### asynchronous replication (async replication)
**Meaning:** Replication where the primary confirms a write without waiting for replicas, trading possible data loss on failover for lower latency.
**Usage:** "Async replication across the ocean keeps writes fast and risks the last seconds."
**Related:** synchronous replication, replica lag, failover

### semi-synchronous replication
**Meaning:** A middle setting where the primary waits for a replica acknowledgement up to a timeout, then degrades to async rather than stalling.
**Usage:** "Semi-synchronous replication protects the last commit without blocking forever."
**Related:** synchronous replication, asynchronous replication

### replica lag (replication lag, replication delay)
**Meaning:** The time or transaction distance between a commit on the primary and its visibility on a replica.
**Usage:** "Replica lag hit twelve seconds, so read-your-writes broke on the replica."
**Related:** asynchronous replication, read replica, read-your-writes consistency

### read replica
**Meaning:** A replica dedicated to serving reads, offloading the primary and absorbing reporting or analytics traffic.
**Usage:** "Point the dashboard at a read replica so it cannot slow checkout."
**Related:** replica, primary-replica replication, replica lag

### read-your-writes consistency
**Meaning:** The expectation that a client sees its own just-committed writes, which requires reading from the primary or waiting for the replica to catch up.
**Usage:** "After signup we pin the session to the primary for read-your-writes consistency."
**Related:** replica lag, eventual consistency, consistency level

### failover
**Meaning:** Promoting a replica to primary and redirecting writers after the old primary fails, ideally automatically and without losing acknowledged writes.
**Usage:** "Failover took ninety seconds while DNS and the proxy agreed on the new primary."
**Related:** promotion, split-brain, fencing

### promotion (failover promotion)
**Meaning:** The act of making a replica the new primary, including catching it up and re-pointing writers.
**Usage:** "Promotion waited for the replica to replay the last archived segment."
**Related:** failover, replica, fencing

### split-brain
**Meaning:** A failure where two nodes each believe they are primary and accept divergent writes, requiring fencing to resolve.
**Usage:** "Split-brain created two valid order histories that had to be merged by hand."
**Related:** failover, fencing, quorum

### fencing (STONITH)
**Meaning:** Forcibly isolating or powering off a suspect old primary so it cannot accept writes after a new one is promoted.
**Usage:** "Fencing confirmed the old primary was down before promotion started."
**Related:** split-brain, failover, quorum

### sharding
**Meaning:** Splitting one logical dataset across many independent database nodes by a shard key, so no single node holds everything.
**Usage:** "Sharding by tenant_id keeps each customer's data on one shard."
**Related:** partition key, sharding strategies, shard

### shard
**Meaning:** One independent slice of a sharded dataset, typically a whole database instance holding its share of rows.
**Usage:** "Shard seven is hot because it holds the three largest tenants."
**Related:** sharding, shard key, hot shard

### shard key (partition key)
**Meaning:** The attribute whose value decides which shard or partition holds a row; its distribution determines balance.
**Usage:** "Pick the shard key so related rows land together and the distribution stays even."
**Related:** sharding, consistent hashing, hot shard

### hash sharding
**Meaning:** A sharding strategy hashing the shard key to a shard number, spreading keys evenly but scattering related rows.
**Usage:** "Hash sharding balanced the load but broke tenant-local joins."
**Related:** range sharding, shard key, consistent hashing

### range sharding
**Meaning:** A sharding strategy assigning contiguous ranges of the shard key to shards, keeping ordered ranges together at the risk of hot edges.
**Usage:** "Range sharding keeps each year's data separate and makes the newest shard hot."
**Related:** hash sharding, shard key, hot shard

### consistent hashing
**Meaning:** A placement scheme hashing keys and nodes onto one ring so adding or removing a node moves only a proportional share of keys.
**Usage:** "Consistent hashing reshuffled a sixth of the data when we added one node."
**Related:** ring, virtual node, shard key

### virtual node (vnode, replica token)
**Meaning:** Many tokens per physical node on a hashing ring, smoothing balance and making each node own many small ranges.
**Usage:** "256 virtual nodes per host evened out the gaps on the ring."
**Related:** consistent hashing, ring, shard

### hot shard (hot partition)
**Meaning:** A shard receiving a disproportionate share of traffic or data, becoming the bottleneck despite overall capacity.
**Usage:** "One celebrity tenant made a single hot shard."
**Related:** shard key, sharding, skewness

### partitioning
**Meaning:** Splitting one logical table into physical partitions governed by the same schema, so queries and maintenance can prune or drop whole slices.
**Usage:** "Partitioning by month lets us drop last year's data in seconds."
**Related:** partition pruning, sharding, range partitioning

### partition pruning (partition elimination)
**Meaning:** Skipping partitions whose ranges cannot match a query predicate, so only relevant partitions are scanned.
**Usage:** "Partition pruning cut the scan from forty partitions to one."
**Related:** partitioning, range partitioning, index

### range partitioning
**Meaning:** Partitioning by contiguous ranges of a key, most commonly time ranges, enabling cheap retention and archival drops.
**Usage:** "Range partitioning by day is how retention gets enforced."
**Related:** partitioning, partition pruning, hash partitioning

### list partitioning
**Meaning:** Partitioning by assigning each distinct key value to a named partition, useful for small enumerated sets such as regions.
**Usage:** "List partitioning by country code maps one partition per market."
**Related:** range partitioning, hash partitioning

### hash partitioning
**Meaning:** Partitioning by a hash of the key into a fixed number of partitions, balancing size without regard to ordering.
**Usage:** "Hash partitioning into sixteen slices balances the inserts evenly."
**Related:** range partitioning, hash sharding, partitioning

### write amplification
**Meaning:** The ratio of physical bytes written to logical bytes changed, inflated by indexes, WAL, replication and compaction.
**Usage:** "Write amplification of eight means every kilobyte costs eight on disk."
**Related:** LSM compaction, WAL, index

### read amplification
**Meaning:** The ratio of physical data read to logical data needed, caused by index overhead, fragmentation and stale versions.
**Usage:** "Read amplification spiked when the covering index stopped covering."
**Related:** write amplification, index-only scan, bloom filter

### scale-out (horizontal scaling)
**Meaning:** Growing capacity by adding nodes rather than enlarging one machine.
**Usage:** "The workload scales out by shard, not by a bigger instance."
**Related:** scale-up, sharding, replication

### scale-up (vertical scaling)
**Meaning:** Growing capacity by moving to a larger machine with more CPU, RAM and faster storage.
**Usage:** "At our size, scale-up is still cheaper than operating forty shards."
**Related:** scale-out, sharding

### multi-primary replication (multi-leader replication)
**Meaning:** A topology where several nodes accept writes and reconcile them, trading conflict handling for write availability in every region.
**Usage:** "Multi-primary replication lets each region write locally and merge later."
**Related:** primary-replica replication, conflict resolution, eventual consistency

### conflict resolution
**Meaning:** The rules deciding which of two concurrent writes to the same data survives, such as last-write-wins or application merge.
**Usage:** "Conflict resolution by version vector kept both edits instead of dropping one."
**Related:** multi-primary replication, last-write-wins, vector clock

### cross-region replication
**Meaning:** Copying data between geographically distant regions, accepting propagation delay and regional failover complexity.
**Usage:** "Cross-region replication adds forty milliseconds of lag to the standby."
**Related:** replication, failover, replica lag

### geo-partitioning (data residency partitioning)
**Meaning:** Placing data in the region its users or regulations require, often combined with per-region primaries.
**Usage:** "Geo-partitioning keeps EU tenants inside EU data centres."
**Related:** sharding, partitioning, multi-primary replication

### logical replication
**Meaning:** Replication at the level of row changes rather than physical pages, allowing selective tables and different physical layouts.
**Usage:** "Logical replication feeds the warehouse without copying the whole cluster."
**Related:** physical replication, replication, change data capture

### physical replication
**Meaning:** Replication copying the primary's physical storage state, typically by shipping WAL segments, requiring matching major versions.
**Usage:** "Physical replication streams WAL to the standby byte for byte."
**Related:** logical replication, WAL, streaming replication

### streaming replication
**Meaning:** Continuous shipping of WAL from primary to replica as it is written, keeping lag near zero.
**Usage:** "Streaming replication replaced nightly base backups for the standby."
**Related:** physical replication, WAL, replica lag

### rebalancing (shard rebalancing)
**Meaning:** Moving shards or partitions between nodes after growth, failure or skew, ideally incrementally and without downtime.
**Usage:** "Rebalancing moved two shards off the full node overnight."
**Related:** consistent hashing, shard, sharding

### skew (data skew, key skew)
**Meaning:** An uneven distribution of keys or bytes across shards, caused by a few very popular keys or tenants.
**Usage:** "Key skew from one viral account overloaded its shard."
**Related:** hot shard, shard key, hash sharding

### scatter-gather query
**Meaning:** A query fanned out to many shards with results merged at the coordinator, expensive when the shard key is not in the predicate.
**Usage:** "Every scatter-gather hits forty shards to answer one tenant question."
**Related:** sharding, shard key, coordinator

### full resharding
**Meaning:** Changing the shard mapping itself, requiring a copy-and-swap migration of most data rather than incremental movement.
**Usage:** "Doubling the shard count means full resharding, plan a cutover window."
**Related:** rebalancing, consistent hashing, sharding
