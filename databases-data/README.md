# Databases & Data Systems

Developer vocabulary for relational databases, query performance, transactions, distributed data, NoSQL stores, storage engines, backup/recovery, caching and migration governance.

353 entries across 9 themed files.

| File | Entries | Covers |
|---|---:|---|
| [relational-core.md](relational-core.md) | 50 | Relations, keys, constraints, normalization (1NF-BCNF), joins, views, stored procedures, triggers, ACID, DDL/DML/DCL |
| [query-performance.md](query-performance.md) | 51 | B-tree/covering/composite indexes, EXPLAIN and plans, cardinality estimation, statistics, scans, N+1, connection pooling, lock contention |
| [transactions-isolation.md](transactions-isolation.md) | 37 | Isolation levels (read committed to serializable), MVCC, deadlocks, two-phase commit, sagas, optimistic/pessimistic locking, outbox pattern |
| [scaling-distribution.md](scaling-distribution.md) | 42 | Primary/replica and sync/async replication, read replicas, failover, sharding and partitioning strategies, consistent hashing, write amplification |
| [nosql-stores.md](nosql-stores.md) | 37 | Document, key-value, wide-column and graph stores, quorum/strong/eventual consistency, TTL, CAP trade-offs, time-series concepts |
| [storage-engines.md](storage-engines.md) | 33 | LSM trees vs B-trees, memtables and SSTables, compaction, WAL and redo/undo logs, buffer pools, bloom filters, checkpointing |
| [backup-recovery.md](backup-recovery.md) | 35 | Physical vs logical backups, WAL archiving, point-in-time recovery, RPO/RTO, restore drills, corruption detection, immutable/air-gapped backups |
| [caching-layers.md](caching-layers.md) | 33 | Cache-aside/read-through/write-through/write-back patterns, Redis/Memcached usage, hot keys, eviction policies, cache stampedes |
| [migration-governance.md](migration-governance.md) | 35 | Schema migrations, expand/contract, backfills and online DDL, data retention and archiving, classification, PII, lineage and compliance |

Total: 353 entries.
