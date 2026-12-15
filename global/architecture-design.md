# Architecture & Design

Terms for fundamental system design patterns, constraints and trade-offs.

### coupling (tight coupling, loose coupling)
**Meaning:** The degree to which one module or service depends on the internal details of another. Tight coupling means changes in one ripple to the other; loose coupling isolates them via interfaces or contracts.
**Usage:** "We reduced coupling by moving the shared logic into a library; the services now depend on the interface, not the implementation."
**Related:** cohesion, dependency, interface, encapsulation

### cohesion (high cohesion, low cohesion)
**Meaning:** The degree to which the elements inside a module or service belong together conceptually. High cohesion means a module has a single well-defined purpose; low cohesion means it does many unrelated things.
**Usage:** "The authentication service has high cohesion: it only handles auth, nothing else."
**Related:** coupling, module, responsibility, single-responsibility

### CAP theorem (consistency, availability, partition tolerance)
**Meaning:** A distributed system cannot simultaneously provide more than two of three guarantees: strong consistency, full availability and tolerance to network partitions. Any two can be chosen.
**Usage:** "We chose AP: availability and partition tolerance, accepting eventual consistency."
**Related:** consistency, availability, partition, trade-off

### consistency (strong consistency, eventual consistency)
**Meaning:** The guarantee that all readers see the same data at the same time (strong) or that updates will propagate eventually (eventual). Consistency is a trade-off against availability and partition tolerance.
**Usage:** "Reads are strongly consistent within the cluster; cross-region reads are eventually consistent."
**Related:** CAP theorem, availability, partition, eventual

### availability (fault tolerance, always-on)
**Meaning:** The fraction of time a service is operational and able to serve requests, even in the face of failures. One of the three CAP choices.
**Usage:** "The system is designed for high availability; a single node failure does not stop traffic."
**Related:** CAP theorem, consistency, partition, fault tolerance

### partition (network partition, split-brain)
**Meaning:** A network failure that divides a distributed system into groups that can no longer communicate. Partitions force a CAP trade-off.
**Usage:** "During the partition, the system chose availability and accepted split-brain behavior."
**Related:** CAP theorem, availability, consistency, split-brain

### idempotency (幂等性, safe retry)
**Meaning:** An operation is idempotent if repeating it has the same effect as doing it once. Essential for distributed retries and exactly-once semantics.
**Usage:** "The idempotent write endpoint can be safely retried after a network timeout."
**Related:** retry, exactly-once, exactly-once delivery,幂等性

### consensus (distributed consensus, agreement protocol)
**Meaning:** A protocol that lets distributed nodes agree on a single value or state, even with failures. Paxos and Raft are common algorithms.
**Usage:** "Raft provides consensus for the leader election; the cluster converges in under a second."
**Related:** Raft, Paxos, leader election, state machine

### sharding (partitioning, horizontal scaling)
**Meaning:** Splitting data across multiple nodes by a key, so no single node holds the entire dataset. Sharding enables horizontal scaling beyond a single machine.
**Usage:** "We shard orders by customer ID across twelve database instances."
**Related:** partitioning, horizontal scaling, key, hot key

### CQRS (command-query responsibility segregation)
**Meaning:** A pattern where read and write models are separate, each with its own schema and storage. Optimizes each side independently.
**Usage:** "The write model uses CQRS with an event store; the read model projects from it for low-latency queries."
**Related:** event sourcing, read model, write model, projection

### event sourcing (event-driven state)
**Meaning:** System state is derived from a sequence of immutable events, rather than storing mutable current state. Every change is an event appended to a log.
**Usage:** "Event sourcing gives us a complete audit trail and makes time-travel queries cheap."
**Related:** CQRS, event log, projection, immutable

### read model (projected view, query model)
**Meaning:** A read-optimized representation of data, often materialized from events or CQRS projections. Serves low-latency queries.
**Usage:** "The read model is a denormalized SQL view built from the event stream."
**Related:** CQRS, event sourcing, projection, denormalization

### write model (command model, command side)
**Meaning:** The CQRS side that handles commands and mutations, typically writing events to an event log.
**Usage:** "The write model validates the command and appends an event to the log."
**Related:** CQRS, event sourcing, command, event log

### bounded context (domain boundary, context map)
**Meaning:** A delimited space within which a particular domain model applies. Different bounded contexts may use different ubiquity languages for the same term.
**Usage:** "The order and billing bounded contexts both have a 'price' concept, but they mean different things."
**Related:** domain-driven design, context map, schema, ubiquitous language

### domain-driven design (DDD, domain model)
**Meaning:** An approach to software organization around bounded contexts, ubiquitous language and domain models. Aligns the code with the business domain.
**Usage:** "We're adopting DDD; each bounded context has its own repository and service."
**Related:** bounded context, ubiquitous language, domain model

### ubiquitous language (shared language, domain language)
**Meaning:** A single, precise vocabulary used by both developers and business stakeholders within a bounded context. Eliminates translation errors.
**Usage:** "The ubiquitous language ensures that 'shipped' means the same thing in code and in sales."
**Related:** DDD, bounded context, domain model, sales

### contract (API contract, consumer contract)
**Meaning:** A formal specification of the shape and semantics of an interface, such as an OpenAPI schema or gRPC proto. Contracts enable independent evolution.
**Usage:** "The API contract is versioned; breaking changes require a new major version."
**Related:** interface, OpenAPI, gRPC, consumer-driven contract

### interface (public interface, contract)
**Meaning:** The set of publicly exposed operations or methods that a module or service offers. Implementations can change without affecting callers if the interface stays stable.
**Usage:** "The service exposes a gRPC interface; the client calls the same methods regardless of the backend."
**Related:** contract, API, protocol, implementation

### abstraction (logical separation, hide detail)
**Meaning:** A simplified view that hides implementation complexity behind a cleaner shape. Used to manage complexity and enable substitution.
**Usage:** "The abstraction layer hides the database choice; the repository works with domain objects, not SQL."
**Related:** encapsulation, interface, leaky abstraction

### leaky abstraction (broken abstraction)
**Meaning:** An abstraction that occasionally reveals its underlying implementation, forcing the caller to know details thought hidden. A common source of bugs and frustration.
**Usage:** "The ORM's lazy loading is a leaky abstraction; it triggers queries when you iterate the collection."
**Related:** abstraction, encapsulation, complexity, ORM

### scalability (horizontal, vertical)
**Meaning:** The ability of a system to handle increased load by adding resources. Horizontal scaling adds more machines; vertical scaling adds power to an existing machine.
**Usage:** "The service scales horizontally by adding pods; the state store is the bottleneck for vertical scaling."
**Related:** sharding, load balancing, capacity, elasticity

### elasticity (autoscaling, dynamic scaling)
**Meaning:** The automatic adjustment of resources in response to load, adding or removing capacity as needed. Elasticity is cloud-native scalability.
**Usage:** "The Kubernetes autoscaler adds pods when CPU exceeds 70 percent; that's elasticity."
**Related:** scalability, autoscaling, capacity, cloud-native

### fault tolerance (resilience, graceful degradation)
**Meaning:** The property of a system that continues to operate correctly even when components fail. Redundancy and idempotency are key techniques.
**Usage:** "The service is fault-tolerant: the load balancer detects the failure and routes around the dead node."
**Related:** redundancy, idempotency, graceful degradation, failover

### single point of failure (SPOF)
**Meaning:** A component whose failure would disable the whole system or a critical path. Elimination of SPOFs is a design goal.
**Usage:** "The single point of failure is the central database; we're adding read replicas to mitigate."
**Related:** redundancy, fault tolerance, high availability

### gateway (API gateway, service mesh gateway)
**Meaning:** A reverse proxy or entry point that routes requests to services, often handling cross-cutting concerns like auth, rate limiting and observability.
**Usage:** "The API gateway enforces the rate limit and forwards to the auth service."
**Related:** reverse proxy, routing, observability, auth

### service mesh (service mesh layer, sidecar mesh)
**Meaning:** An infrastructure layer that handles service-to-service communication, with features like traffic management, security and observability, typically using sidecar proxies.
**Usage:** "The service mesh provides mTLS between services and traffic splitting for canary releases."
**Related:** sidecar, mTLS, observability, traffic management

### sidecar (sidecar pattern, companion process)
**Meaning:** A separate process that runs alongside a main application, providing auxiliary functions like logging, monitoring or proxies. The sidecar pattern is the foundation of service meshes.
**Usage:** "The sidecar proxies all outbound traffic; the application doesn't know about the network."
**Related:** service mesh, proxy, observability, pattern

### circuit breaker (resilience pattern)
**Meaning:** A pattern that short-circuits calls to a failing dependency after a threshold of errors, preventing cascade failure. See also the reliability section.
**Usage:** "The circuit breaker trips when the downstream error rate exceeds 5 percent for thirty seconds."
**Related:** resilience, degradation, retry, fault tolerance

### retry storm
**Meaning:** Concurrent retries across many clients that amplify load and worsen the failure they are trying to recover from. See also the reliability section.
**Usage:** "The retry storm collapsed the database; we added jitter to the backoff."
**Related:** backoff, circuit breaker, idempotency, overload

### graceful degradation (partial failure)
**Meaning:** Losing non-essential functionality under stress while preserving the critical path. An explicit design choice, not something to hope happens. See also the reliability section.
**Usage:** "Under load the UI degrades gracefully: recommendations are disabled but checkout stays up."
**Related:** load shedding, circuit breaker, fallback, degradation

### failover (failover, switchover)
**Meaning:** The automated or manual process of switching to a redundant component when the primary fails. A core reliability pattern. See also the reliability section.
**Usage:** "The failover to the secondary data center completed in under thirty seconds."
**Related:** redundancy, failover, blast radius, DR

### redundancy (high availability, HA)
**Meaning:** Designing multiple independent paths so that failure of one does not lose service. Redundancy eliminates single points of failure. See also the reliability section.
**Usage:** "We added a second availability zone for redundancy; the failover test passed."
**Related:** failover, HA, blast radius, DR

### blast radius (blast area, failure domain)
**Meaning:** The scope of impact when a component fails, expressed in affected users, services or data. Used to size SLOs and plan failover. See also the reliability section.
**Usage:** "The blast radius is limited to the us-east-1 region because the database is multi-region."
**Related:** incident, SLO, failover, redundancy

### availability zone (AZ, region)
**Meaning:** An isolated partition of a cloud region, with independent power, cooling and networking. Multiple AZs in a region provide redundancy.
**Usage:** "The deployment spans three AZs so that an outage in one does not affect the others."
**Related:** region, redundancy, failover, blast radius

### region (cloud region, geographic region)
**Meaning:** A geographic area containing multiple availability zones. Regions are isolated from each other, and latency varies across them.
**Usage:** "We replicate data across two regions for disaster recovery."
**Related:** availability zone, latency, disaster recovery
