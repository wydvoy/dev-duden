# Architecture & Design

Terms for fundamental system design patterns, constraints and trade-offs.

### coupling (tight coupling, loose coupling)
**Meaning:** The degree to which one module or service depends on the internal details of another. Tight coupling means changes in one ripple to the other; loose coupling isolates them via interfaces or contracts.
**Usage:** "We reduced coupling by moving the shared logic into a library; the services now depend on the interface, not the implementation."
**Related:** cohesion, dependency, interface, encapsulation
**Plain:** How much one part of a program relies on another part's inner details. Tightly linked parts break together when one changes; loosely linked parts talk only through agreed connections.
**Simple:** A lamp wired straight into the wall must be rewired to move; a plug-in lamp just unplugs.

### cohesion (high cohesion, low cohesion)
**Meaning:** The degree to which the elements inside a module or service belong together conceptually. High cohesion means a module has a single well-defined purpose; low cohesion means it does many unrelated things.
**Usage:** "The authentication service has high cohesion: it only handles auth, nothing else."
**Related:** coupling, module, responsibility, single-responsibility
**Plain:** How well the pieces inside one part of a program belong together. A highly cohesive part has one clear job; a low-cohesion part mixes unrelated jobs.
**Simple:** A toolbox holding only screwdrivers is easy to use; a junk drawer with batteries, spoons and tape is not.

### CAP theorem (consistency, availability, partition tolerance)
**Meaning:** A distributed system cannot simultaneously provide more than two of three guarantees: strong consistency, full availability and tolerance to network partitions. Any two can be chosen.
**Usage:** "We chose AP: availability and partition tolerance, accepting eventual consistency."
**Related:** consistency, availability, partition, trade-off
**Plain:** A system spread over several computers cannot guarantee all three at once: everyone sees the latest data, every request gets an answer, and it keeps working when the network splits.
**Simple:** When two store branches lose their phone line, each must either stop selling or sell without knowing the other's latest stock.

### consistency (strong consistency, eventual consistency)
**Meaning:** The guarantee that all readers see the same data at the same time (strong) or that updates will propagate eventually (eventual). Consistency is a trade-off against availability and partition tolerance.
**Usage:** "Reads are strongly consistent within the cluster; cross-region reads are eventually consistent."
**Related:** CAP theorem, availability, partition, eventual
**Plain:** Strong consistency means every reader sees the same data at the same moment. Eventual consistency means updates spread over time, so readers may briefly see older data.
**Simple:** You change your profile photo. A friend in another country still sees the old one for a moment, then the new one appears.

### partition (network partition, split-brain)
**Meaning:** A network failure that divides a distributed system into groups that can no longer communicate. Partitions force a CAP trade-off.
**Usage:** "During the partition, the system chose availability and accepted split-brain behavior."
**Related:** CAP theorem, availability, consistency, split-brain
**Plain:** A network failure splits a group of connected computers into separate groups that can no longer talk to each other, forcing a choice between staying available and staying in agreement.
**Simple:** A walkie-talkie team gets split by a mountain; each half keeps working but can't hear what the other half decided.

### idempotency (safe retry)
**Meaning:** An operation is idempotent if repeating it has the same effect as doing it once. Essential for distributed retries and exactly-once semantics.
**Usage:** "The idempotent write endpoint can be safely retried after a network timeout."
**Related:** retry, exactly-once delivery
**Plain:** An action is idempotent when doing it several times has the same effect as doing it once, so it can be safely repeated after a failure.
**Simple:** Pressing a lift's call button five times still brings just one lift.

### consensus (distributed consensus, agreement protocol)
**Meaning:** A protocol that lets distributed nodes agree on a single value or state, even with failures. Paxos and Raft are common algorithms.
**Usage:** "Raft provides consensus for the leader election; the cluster converges in under a second."
**Related:** Raft, Paxos, leader election, state machine
**Plain:** A set of rules that lets several computers agree on one value or decision, even when some of them fail. Paxos and Raft are well-known examples.
**Simple:** Five friends vote on a restaurant by text; even if one phone dies, the rest still settle on one choice.

### sharding (partitioning, horizontal scaling)
**Meaning:** Splitting data across multiple nodes by a key, so no single node holds the entire dataset. Sharding enables horizontal scaling beyond a single machine.
**Usage:** "We shard orders by customer ID across twelve database instances."
**Related:** partitioning, horizontal scaling, key, hot key
**Plain:** Data is split across several machines based on a key, so no single machine holds everything. Adding machines lets the system grow past one machine's limits.
**Simple:** A library puts authors A to M in one building and N to Z in another.

### CQRS (command-query responsibility segregation)
**Meaning:** A pattern where read and write models are separate, each with its own schema and storage. Optimizes each side independently.
**Usage:** "The write model uses CQRS with an event store; the read model projects from it for low-latency queries."
**Related:** event sourcing, read model, write model, projection
**Plain:** A design where changing data and reading data use separate models, each with its own layout and storage, so each side can be tuned on its own.
**Simple:** A restaurant takes orders at one counter and shows a ready-made menu board elsewhere; each is set up for its own job.

### event sourcing (event-driven state)
**Meaning:** System state is derived from a sequence of immutable events, rather than storing mutable current state. Every change is an event appended to a log.
**Usage:** "Event sourcing gives us a complete audit trail and makes time-travel queries cheap."
**Related:** CQRS, event log, projection, immutable
**Plain:** Instead of storing only the current state, the system saves every change as a permanent event added to a list. The current state is worked out from that list.
**Simple:** A bank account shows every deposit and withdrawal; the balance is just their sum.

### read model (projected view, query model)
**Meaning:** A read-optimized representation of data, often materialized from events or CQRS projections. Serves low-latency queries.
**Usage:** "The read model is a denormalized SQL view built from the event stream."
**Related:** CQRS, event sourcing, projection, denormalization
**Plain:** A copy of data arranged specifically for fast reading, often built from a list of events or from the write side in a split read/write design.
**Simple:** A scoreboard shows the current score, built from every goal recorded during the match.

### write model (command model, command side)
**Meaning:** The CQRS side that handles commands and mutations, typically writing events to an event log.
**Usage:** "The write model validates the command and appends an event to the log."
**Related:** CQRS, event sourcing, command, event log
**Plain:** In a split read/write design, the side that receives change requests, checks them, and usually records each accepted change as an event in a log.
**Simple:** A clerk checks your order form is valid, then writes "order placed" in the logbook.

### bounded context (domain boundary, context map)
**Meaning:** A delimited space within which a particular domain model applies. Different bounded contexts may use different ubiquity languages for the same term.
**Usage:** "The order and billing bounded contexts both have a 'price' concept, but they mean different things."
**Related:** domain-driven design, context map, schema, ubiquitous language
**Plain:** A clearly marked area of a system within which one particular model of the business applies. The same word may mean different things in different areas.
**Simple:** "Price" in the store's shelf labels means sticker price; in the billing office it means the amount after discounts and tax.

### domain-driven design (DDD, domain model)
**Meaning:** An approach to software organization around bounded contexts, ubiquitous language and domain models. Aligns the code with the business domain.
**Usage:** "We're adopting DDD; each bounded context has its own repository and service."
**Related:** bounded context, ubiquitous language, domain model
**Plain:** A way of organizing software around the business itself, using clearly separated areas, shared vocabulary and models of how the business works, so the code mirrors the business.
**Simple:** A pizza app's code has parts named Orders, Kitchen and Delivery, matching how the real shop actually works.

### ubiquitous language (shared language, domain language)
**Meaning:** A single, precise vocabulary used by both developers and business stakeholders within a bounded context. Eliminates translation errors.
**Usage:** "The ubiquitous language ensures that 'shipped' means the same thing in code and in sales."
**Related:** DDD, bounded context, domain model, sales
**Plain:** One precise set of words used by both developers and business people within a given area of the system, so nothing gets lost in translation.
**Simple:** Sales and programmers both agree "shipped" means the box left the warehouse, not just packed.

### contract (API contract, consumer contract)
**Meaning:** A formal specification of the shape and semantics of an interface, such as an OpenAPI schema or gRPC proto. Contracts enable independent evolution.
**Usage:** "The API contract is versioned; breaking changes require a new major version."
**Related:** interface, OpenAPI, gRPC, consumer-driven contract
**Plain:** A formal description of the shape and meaning of a connection point between programs, such as which requests and answers are allowed. Each side can change independently while honoring it.
**Simple:** A vending machine promises: insert two coins, press B4, get crisps. The inside can be rebuilt as long as that holds.

### interface (public interface, contract)
**Meaning:** The set of publicly exposed operations or methods that a module or service offers. Implementations can change without affecting callers if the interface stays stable.
**Usage:** "The service exposes a gRPC interface; the client calls the same methods regardless of the backend."
**Related:** contract, API, protocol, implementation
**Plain:** The set of operations a part of a program openly offers to others. Its inner workings can change without affecting callers as long as these operations stay the same.
**Simple:** A TV remote's buttons stay the same even when the TV inside gets new parts.

### abstraction (logical separation, hide detail)
**Meaning:** A simplified view that hides implementation complexity behind a cleaner shape. Used to manage complexity and enable substitution.
**Usage:** "The abstraction layer hides the database choice; the repository works with domain objects, not SQL."
**Related:** encapsulation, interface, leaky abstraction
**Plain:** A simpler view of something that hides complicated inner details behind a cleaner shape, making it easier to manage and to swap the details for others.
**Simple:** You press "brake" in a car without knowing whether it uses drums or discs.

### leaky abstraction (broken abstraction)
**Meaning:** An abstraction that occasionally reveals its underlying implementation, forcing the caller to know details thought hidden. A common source of bugs and frustration.
**Usage:** "The ORM's lazy loading is a leaky abstraction; it triggers queries when you iterate the collection."
**Related:** abstraction, encapsulation, complexity, ORM
**Plain:** A simplified view that sometimes exposes the details it was meant to hide, forcing users to understand those details anyway. This often causes bugs and frustration.
**Simple:** A "just works" water tap that sputters in winter, so you must learn about the frozen pipes behind the wall.

### scalability (horizontal, vertical)
**Meaning:** The ability of a system to handle increased load by adding resources. Horizontal scaling adds more machines; vertical scaling adds power to an existing machine.
**Usage:** "The service scales horizontally by adding pods; the state store is the bottleneck for vertical scaling."
**Related:** sharding, load balancing, capacity, elasticity
**Plain:** A system's ability to handle more work by adding resources. Horizontal scaling adds more machines; vertical scaling makes an existing machine more powerful.
**Simple:** A busy bakery either opens more ovens side by side, or swaps its one oven for a bigger one.

### elasticity (autoscaling, dynamic scaling)
**Meaning:** The automatic adjustment of resources in response to load, adding or removing capacity as needed. Elasticity is cloud-native scalability.
**Usage:** "The Kubernetes autoscaler adds pods when CPU exceeds 70 percent; that's elasticity."
**Related:** scalability, autoscaling, capacity, cloud-native
**Plain:** Automatically adding or removing computing capacity as demand rises and falls, without someone doing it by hand.
**Simple:** A shop opens extra checkout lanes when lines grow, and closes them again when it quiets down.

### fault tolerance (resilience, graceful degradation)
**Meaning:** The property of a system that continues to operate correctly even when components fail. Redundancy and idempotency are key techniques.
**Usage:** "The service is fault-tolerant: the load balancer detects the failure and routes around the dead node."
**Related:** redundancy, idempotency, graceful degradation, failover
**Plain:** A system keeps working correctly even when some of its parts break. Spare copies of parts, and steps that are safe to repeat, let the rest carry on.
**Simple:** One store checkout lane breaks down, and the cashier waves shoppers to the next open lane. Everyone still pays and leaves.

### single point of failure (SPOF)
**Meaning:** A component whose failure would disable the whole system or a critical path. Elimination of SPOFs is a design goal.
**Usage:** "The single point of failure is the central database; we're adding read replicas to mitigate."
**Related:** redundancy, fault tolerance, high availability
**Plain:** One part that, if it breaks, stops the whole system or an essential task. Designers try to remove such parts by adding backups.
**Simple:** A house has one front door key. Lose it, and nobody gets in, no matter how many rooms there are.

### gateway (API gateway, service mesh gateway)
**Meaning:** A reverse proxy or entry point that routes requests to services, often handling cross-cutting concerns like auth, rate limiting and observability.
**Usage:** "The API gateway enforces the rate limit and forwards to the auth service."
**Related:** reverse proxy, routing, observability, auth
**Plain:** A single front door that receives every request and passes each one to the right service. It often also checks who you are, limits how often you ask, and keeps records.
**Simple:** A hotel front desk checks your booking, then sends you to the right room, the spa or the restaurant.

### service mesh (service mesh layer, sidecar mesh)
**Meaning:** An infrastructure layer that handles service-to-service communication, with features like traffic management, security and observability, typically using sidecar proxies.
**Usage:** "The service mesh provides mTLS between services and traffic splitting for canary releases."
**Related:** sidecar, mTLS, observability, traffic management
**Plain:** A shared layer that handles how many small services talk to each other. It manages traffic, protects messages and records activity, usually through a helper program placed beside each service.
**Simple:** In an office, every worker has an assistant who delivers, seals and logs all their memos, so workers just write and read.

### sidecar (sidecar pattern, companion process)
**Meaning:** A separate process that runs alongside a main application, providing auxiliary functions like logging, monitoring or proxies. The sidecar pattern is the foundation of service meshes.
**Usage:** "The sidecar proxies all outbound traffic; the application doesn't know about the network."
**Related:** service mesh, proxy, observability, pattern
**Plain:** A separate helper program runs right next to a main program and handles side jobs such as keeping records, watching health or passing on network traffic. The main program stays focused on its own work.
**Simple:** A motorcycle with a sidecar: the rider steers while the passenger reads the map and waves to other drivers.

### graceful degradation
**Meaning:** Losing non-essential functionality under stress while preserving the critical path. An explicit design choice, not something to hope happens.
**Usage:** "Under load the UI degrades gracefully: recommendations are disabled but checkout stays up."
**Related:** load shedding, circuit breaker, fallback, degradation
**Plain:** Under heavy strain, a system deliberately switches off extra features so its most important job keeps working. Designers plan this on purpose ahead of time.
**Simple:** On a busy shopping day, the store website hides product suggestions, but the Buy button keeps working.

### availability zone (AZ, region)
**Meaning:** An isolated partition of a cloud region, with independent power, cooling and networking. Multiple AZs in a region provide redundancy.
**Usage:** "The deployment spans three AZs so that an outage in one does not affect the others."
**Related:** region, redundancy, failover, blast radius
**Plain:** A separate section of a cloud provider's data center area, with its own power, cooling and network. Running in several sections means one failing does not take everything down.
**Simple:** A store keeps stock in three warehouses across town, each with its own power. One loses power, the others keep shipping.

### region (cloud region, geographic region)
**Meaning:** A geographic area containing multiple availability zones. Regions are isolated from each other, and latency varies across them.
**Usage:** "We replicate data across two regions for disaster recovery."
**Related:** availability zone, latency, disaster recovery
**Plain:** A geographic area where a cloud provider runs several separate data center sections. Regions are kept apart from each other, and distance changes how quickly data travels between them.
**Simple:** A game lets you pick Europe or Asia servers. Picking the far one makes your moves arrive a little later.
