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

### anti-pattern (antipattern)
**Meaning:** A common response to a recurring problem that seems reasonable but tends to cause more harm than good, with a known better alternative. Examples include god objects, copy-paste code and premature optimisation.
**Usage:** "Catching every exception and ignoring it is an anti-pattern; the bug just hides somewhere else."
**Related:** design pattern, code smell, technical debt
**Plain:** A popular way of solving a problem that looks sensible but usually makes things worse over time.
**Simple:** Fixing a leaking roof by putting more buckets under it every week instead of repairing the roof.

### API (application programming interface)
**Meaning:** A defined set of operations, data formats and rules through which one piece of software uses another, such as a library's functions, an operating system's calls or a web service's endpoints. It hides implementation behind a stable contract.
**Usage:** "Don't reach into the module's internals; use the public API so we can change the internals later."
**Related:** API surface, API Versioning, REST, interface
**Plain:** API stands for application programming interface: an agreed way for one program to ask another for information or actions, without knowing how it works inside.
**Simple:** A restaurant menu: you order from it without needing to know how the kitchen cooks.

### client-server model (client-server architecture)
**Meaning:** An architecture where clients send requests to a server that provides a shared service or data and returns responses. Centralising state on the server simplifies consistency and security; web apps and most online games use it.
**Usage:** "It's plain client-server: the app calls the API and the server owns all the data."
**Related:** client-server authority, API (application programming interface), peer-to-peer (P2P)
**Plain:** A setup where many devices, the clients, ask a central computer, the server, for information or services.
**Simple:** Customers at tables order from one kitchen that cooks and sends back every dish.

### CRUD (create, read, update, delete)
**Meaning:** The four basic operations on persistent data: create, read, update and delete. Many applications and REST APIs are organised around them, often mapping to SQL INSERT, SELECT, UPDATE and DELETE or HTTP POST, GET, PUT/PATCH and DELETE.
**Usage:** "The admin tool is just CRUD over the item table; scaffold it and move on."
**Related:** REST, database, API (application programming interface)
**Plain:** The four basic things you can do with stored information: add it, look at it, change it, and remove it. CRUD stands for create, read, update, delete.
**Simple:** An address book: add a contact, look one up, change a number, delete an old one.

### design pattern
**Meaning:** A named, reusable solution to a recurring software design problem, describing the structure and trade-offs rather than finished code. Classic examples include observer, factory, singleton, strategy and command.
**Usage:** "Use the command design pattern for edits and you get undo almost for free."
**Related:** anti-pattern (antipattern), MVC (model-view-controller), observer pattern
**Plain:** A tried-and-tested way of organizing code to solve a common problem, with a name so developers can talk about it quickly.
**Simple:** Standard building plans like 'open-plan kitchen': builders know the idea instantly and adapt it to each house.

### message broker
**Meaning:** Middleware that receives messages from producers, stores and routes them, and delivers them to consumers through queues or topics. It decouples services in time and load, adding buffering, retries and fan-out; RabbitMQ and Kafka are common examples.
**Usage:** "Put a message broker between checkout and email so a slow mail server doesn't block orders."
**Related:** message queue, publish-subscribe (pub/sub), microservices, Dead letter queue (DLQ)
**Plain:** A go-between program that collects messages from some systems and hands them to others, so senders don't have to wait for receivers.
**Simple:** A post office: you drop off a letter and leave; it's sorted and delivered when the recipient is ready.

### microservices (microservice architecture)
**Meaning:** An architecture that splits an application into small services, each owning one capability and its data, deployed independently and communicating over the network. It enables independent scaling and releases but adds distributed-system complexity.
**Usage:** "Splitting into microservices helped the teams ship independently, but debugging now means tracing across six services."
**Related:** monolith (monolithic architecture), API gateway, service mesh, message broker
**Plain:** Building an application as many small, separate programs, each doing one job and talking to the others over a network.
**Simple:** A food court with separate stalls for pizza, sushi and drinks, instead of one restaurant doing everything.

### monolith (monolithic architecture)
**Meaning:** An application built, deployed and scaled as a single unit, with all modules in one codebase and process. It is simple to develop and debug early on, but large monoliths can slow builds, releases and independent team work.
**Usage:** "Start with a well-structured monolith; we can extract services once we know where the boundaries are."
**Related:** microservices (microservice architecture), modular monolith, coupling (tight coupling, loose coupling)
**Plain:** An application built as one big program where all the parts are released together.
**Simple:** A department store under one roof: one building, one opening time, every section shares the same doors.

### MVC (model-view-controller)
**Meaning:** A design pattern that separates an application into the model (data and rules), the view (presentation) and the controller (handling input and updating the model). It keeps UI code independent of business logic.
**Usage:** "Keep the validation in the model; in MVC the controller shouldn't know the pricing rules."
**Related:** MVVM (Model-View-ViewModel), design pattern, separation of concerns
**Plain:** A way of organizing an app into three parts: the data, what you see on screen, and the part that reacts to your clicks. MVC stands for model-view-controller.
**Simple:** A restaurant: the kitchen is the model, the plated dish is the view, the waiter taking orders is the controller.

### separation of concerns (SoC)
**Meaning:** A design principle that splits a program into distinct parts, each handling one concern such as data access, business rules or presentation. Each part can then change, be tested and be understood without touching the others.
**Usage:** "Keep the SQL out of the controller; separation of concerns says the handler shouldn't know how orders are stored."
**Related:** cohesion, coupling, layered architecture, abstraction
**Plain:** Splitting a program into parts where each part looks after one job. That way you can change one part without breaking the others.
**Simple:** In a restaurant the chef cooks, the waiter serves and the cashier takes payment; nobody does all three.

### SOLID principles (SRP, OCP, LSP, ISP, DIP)
**Meaning:** Five object-oriented design guidelines: single responsibility, open/closed, Liskov substitution, interface segregation and dependency inversion. Together they aim for classes that are small, extensible without modification and loosely coupled through abstractions.
**Usage:** "This class sends email, formats invoices and writes to the database; it breaks every SOLID principle at once."
**Related:** separation of concerns, coupling, cohesion, dependency injection
**Plain:** Five rules of thumb for organising code into building blocks that each do one thing, can be extended safely, and depend on agreed connections rather than each other's insides.
**Simple:** Good kitchen tools: a peeler only peels, a mixer takes new attachments, and any standard plug fits the socket.

### stateless vs stateful service
**Meaning:** A stateless service keeps no client data between requests, so any instance can handle any request and scaling out is simple. A stateful service keeps session or data state locally, which needs sticky routing, replication or careful failover.
**Usage:** "Move the session into Redis so the API is stateless and we can autoscale it freely."
**Related:** horizontal scaling, load balancer, session, CAP theorem
**Plain:** A stateless service forgets you after each request, so any copy of it can answer you. A stateful one remembers you, so you must reach the right copy.
**Simple:** A vending machine serves anyone the same way; your regular barber remembers how you like your hair.

### clean architecture (onion architecture)
**Meaning:** An architecture style that arranges code in concentric layers, with business rules at the centre and frameworks, databases and UI at the edge. Source dependencies point only inward, so the core can be tested and changed without touching infrastructure.
**Usage:** "In clean architecture the use case shouldn't import the ORM; put a repository interface in the domain layer."
**Related:** hexagonal architecture (ports and adapters), dependency inversion principle (DIP), layered architecture, domain-driven design (DDD, domain model)
**Plain:** A way to organise software in rings, with the core business rules in the middle and outside tools around them. Inner parts never depend on the outer ones.
**Simple:** A house where the furniture can be swapped freely, but the foundations never depend on which sofa you buy.

### dependency inversion principle (DIP)
**Meaning:** The SOLID principle that high-level policy should not depend on low-level details; both should depend on abstractions, and the abstractions should be owned by the high-level side. It lets you swap databases, clients or devices without changing core logic.
**Usage:** "Following dependency inversion, the order service depends on a PaymentGateway interface, not the vendor SDK."
**Related:** SOLID principles (SRP, OCP, LSP, ISP, DIP), inversion of control (IoC), interface, coupling (tight coupling, loose coupling)
**Plain:** Important business code should rely on a general agreement about what is needed, not on one specific tool. That way the tool can be replaced easily.
**Simple:** A lamp needs any standard socket, not one particular power station, so you can change electricity suppliers without rewiring.

### hexagonal architecture (ports and adapters)
**Meaning:** An architecture where the application core exposes ports, technology-neutral interfaces for what it offers and needs, and adapters connect those ports to real UIs, databases, queues or tests. The core never knows which adapter is plugged in.
**Usage:** "With ports and adapters we swapped Postgres for an in-memory adapter in tests without touching the core."
**Related:** clean architecture (onion architecture), dependency inversion principle (DIP), adapter pattern, anti-corruption layer
**Plain:** A design where the heart of a program talks to the outside world only through standard connection points. Different plugs can connect databases, screens or tests.
**Simple:** A laptop with USB ports: you can plug in a mouse, a keyboard or a drive without opening the laptop.

### inversion of control (IoC)
**Meaning:** A design principle where a framework or container controls program flow and object creation, calling your code at the right moments instead of your code calling the library. Dependency injection, event handlers and template methods are common forms.
**Usage:** "It's inversion of control: you don't call the handler, the framework calls it when the request arrives."
**Related:** dependency injection, framework, dependency inversion principle (DIP), callback
**Plain:** Instead of your code running the show and calling tools, a framework runs the show and calls your code when it is needed.
**Simple:** "Don't call us, we'll call you": the agency phones you when a job comes up, instead of you phoning them daily.

### Liskov substitution principle (LSP)
**Meaning:** The SOLID principle that objects of a subtype must be usable anywhere the base type is expected without breaking correctness. Subtypes may not strengthen preconditions, weaken postconditions or violate the base type's invariants.
**Usage:** "A read-only list that throws on add() breaks Liskov; callers of List expect add to work."
**Related:** SOLID principles (SRP, OCP, LSP, ISP, DIP), inheritance, polymorphism, invariant
**Plain:** If something claims to be a kind of another thing, it must work wherever that other thing is expected, without surprises.
**Simple:** Any car rental should drive like a car; if the rented "car" can only reverse, it breaks the promise.

### modular monolith
**Meaning:** A single deployable application divided into well-bounded modules with explicit interfaces and no reaching into each other's internals or data. It gives much of the structure of microservices without their network and operational cost, and modules can be extracted later.
**Usage:** "Let's start as a modular monolith and split out services only where scaling actually demands it."
**Related:** monolith (monolithic architecture), microservices (microservice architecture), modularity, bounded context (domain boundary, context map)
**Plain:** One program shipped as a single piece, but built inside from clearly separated parts that each keep to their own job.
**Simple:** One office building with separate departments behind their own doors, instead of many small buildings across town.

### modularity
**Meaning:** The degree to which a system is split into separate modules that each hide their internals behind a clear interface and can be developed, tested and replaced independently. High modularity means high cohesion inside modules and loose coupling between them.
**Usage:** "Better modularity would let the search team ship without waiting on everyone else's release."
**Related:** cohesion (high cohesion, low cohesion), coupling (tight coupling, loose coupling), encapsulation, modular monolith
**Plain:** Building software from separate parts that each do one job and can be changed or replaced without touching the rest.
**Simple:** Building blocks: you can swap one block for another without knocking down the whole tower.

### sequence diagram
**Meaning:** A UML interaction diagram showing participants as vertical lifelines and the messages between them as arrows in time order from top to bottom. It is widely used to document request flows, protocols and call chains across services.
**Usage:** "Draw a sequence diagram of the login flow so we can see where the token refresh happens."
**Related:** UML (Unified Modeling Language), C4 model, architecture diagram, API call
**Plain:** A drawing that shows who talks to whom, and in what order, as a process happens step by step.
**Simple:** A comic strip of a restaurant order: customer to waiter, waiter to kitchen, kitchen back to waiter, waiter to customer.

### single responsibility principle (SRP)
**Meaning:** The SOLID principle that a module or class should have one reason to change, meaning it serves one actor or concern. Mixing unrelated concerns couples them, so a change for one stakeholder risks breaking another.
**Usage:** "This class formats the PDF and also emails it; split it to respect single responsibility."
**Related:** SOLID principles (SRP, OCP, LSP, ISP, DIP), cohesion (high cohesion, low cohesion), separation of concerns, god object (god class)
**Plain:** Each piece of code should do one kind of job, so it only needs changing when that one job changes.
**Simple:** A chef cooks and a cashier takes payments; if one person did both, a menu change could mess up the till.

### single source of truth (SSOT)
**Meaning:** The practice of keeping each piece of data or configuration authoritative in exactly one place, with every other copy derived from it. It prevents copies drifting apart and makes clear which value wins when they disagree.
**Usage:** "The schema file is the single source of truth; the docs and client types are generated from it."
**Related:** data consistency, configuration management, cache, denormalization
**Plain:** Keeping each important fact in only one official place, so everyone uses the same version and copies never disagree.
**Simple:** One family calendar on the fridge instead of five personal ones that never quite match.

### strangler fig pattern
**Meaning:** A migration approach where new functionality gradually replaces a legacy system by routing selected requests to new code behind a facade, until the old system handles nothing and can be removed. It avoids a risky big-bang rewrite.
**Usage:** "We're using the strangler fig pattern: the proxy already sends checkout to the new service, the rest still hits the old app."
**Related:** legacy system, facade pattern, anti-corruption layer, feature flag
**Plain:** Replacing an old system piece by piece, sending more and more work to the new one until the old one can be switched off.
**Simple:** Renovating a house room by room while living in it, instead of demolishing it and moving out for a year.

### twelve-factor app (12-factor app)
**Meaning:** A methodology of twelve practices for building portable, scalable cloud services, including config in environment variables, stateless processes, explicit dependencies, logs as event streams, and dev/prod parity. It shaped how most container platforms expect apps to behave.
**Usage:** "It's not twelve-factor yet: the database password is in a file baked into the image."
**Related:** environment variable, stateless service, environment parity (dev/prod parity), container
**Plain:** A set of twelve rules for writing online services so they run the same anywhere and can easily grow by adding copies.
**Simple:** A recipe card that works in any kitchen, because it never assumes a particular oven or pantry.

### UML (Unified Modeling Language)
**Meaning:** A standardized graphical notation for modelling software, defining diagram types such as class, sequence, activity, state and component diagrams. Teams today mostly use a lightweight subset for sketches and documentation rather than full model-driven design.
**Usage:** "Just a rough UML class diagram is fine; we only need to see the inheritance."
**Related:** sequence diagram, class diagram, C4 model, state machine
**Plain:** A standard set of drawing rules for sketching how software is built and how its parts behave, so everyone reads the diagrams the same way.
**Simple:** Like map symbols: everyone knows a blue line is a river, so any map reader understands any map.

### anti-corruption layer (ACL)
**Meaning:** A translation layer between your domain model and an external or legacy system that converts its concepts and data into your own terms. It stops the foreign model's quirks leaking into and distorting your design.
**Usage:** "Put an anti-corruption layer around the old ERP API so its forty status codes don't spread through our domain."
**Related:** domain-driven design (DDD, domain model), bounded context (domain boundary, context map), adapter pattern, strangler fig pattern
**Plain:** A go-between that translates another system's messy way of describing things into your system's own clean terms.
**Simple:** An interpreter at a meeting, so you keep speaking your language instead of adopting every odd phrase of the other side.

### C4 model
**Meaning:** A lightweight approach to software architecture diagrams at four zoom levels: system context, containers (deployable apps and data stores), components inside a container, and code. Each level answers a different audience's questions with simple boxes and arrows.
**Usage:** "Start with a C4 context diagram for the security review; they don't need the component level."
**Related:** UML (Unified Modeling Language), sequence diagram, architecture diagram, software architecture
**Plain:** A way to draw software designs at four zoom levels, from the big picture down to the detailed parts.
**Simple:** Like a map app: zoom from country to city to street to a single building.

### Hyrum's law
**Meaning:** The observation that with enough users of an API, every observable behaviour, documented or not, will be depended on by somebody. So even changes within the contract, like ordering or timing, can break consumers.
**Usage:** "Hyrum's law: we never promised sorted results, but someone's script breaks now that they aren't."
**Related:** API contract, backward compatibility, breaking change, semantic versioning (semver)
**Plain:** When enough people use something, someone will rely on every little detail of how it behaves, even details nobody promised.
**Simple:** A shop moves its bread aisle and regulars complain, though nobody ever promised the bread would stay there.

### open-closed principle (OCP)
**Meaning:** The SOLID principle that modules should be open for extension but closed for modification: new behaviour is added through new code, such as new implementations of an interface or plugins, instead of editing working, tested code.
**Usage:** "To respect open-closed, add a new exporter class instead of another branch in that switch statement."
**Related:** SOLID principles (SRP, OCP, LSP, ISP, DIP), polymorphism, strategy pattern, plugin architecture
**Plain:** Software should let you add new features by adding new pieces, without rewriting the parts that already work.
**Simple:** A power strip lets you plug in new devices without rewiring the house.

### robustness principle (Postel's law)
**Meaning:** The guideline "be conservative in what you send, be liberal in what you accept", from early Internet protocol design. It aids interoperability, but tolerating malformed input can entrench bugs and create security holes, so modern protocols often prefer strictness.
**Usage:** "Postel's law got us here: every client sends broken headers because the server always accepted them."
**Related:** Hyrum's law, input validation, protocol, backward compatibility
**Plain:** A rule of thumb: send things exactly by the book, but be forgiving about what you receive from others.
**Simple:** Write your letters neatly, but still try to read a friend's messy handwriting.

### system design (high-level design)
**Meaning:** Deciding how a system's parts, data, interfaces and infrastructure fit together to meet its functional and quality requirements. In interviews it means designing a large service aloud, where clarifying requirements and trade-offs counts more than one right answer.
**Usage:** "In the system design interview, ask for the read-write ratio before you draw a cache."
**Related:** back-of-the-envelope estimation, trade-off, scalability, software requirements
**Plain:** Planning how all the big pieces of a computer system work together.
**Simple:** A city planner placing roads, pipes and schools before any house is built.

### back-of-the-envelope estimation (rough capacity estimate)
**Meaning:** A quick calculation with rounded numbers to see whether a design is plausible, such as requests per second or storage per year. It should catch being wrong by a factor of ten, not by ten percent.
**Usage:** "Back-of-the-envelope: a million users, ten photos, two megabytes, so 20 terabytes."
**Related:** capacity planning, system design, throughput, headroom
**Plain:** A rough sum to check whether an idea can work at all.
**Simple:** Counting guests times two slices before you order pizza.

### service-oriented architecture (SOA)
**Meaning:** An architecture in which business functions are offered as reusable services over a network, classically integrated through a central enterprise service bus. Microservices took over the idea with smaller, independently deployed services and simpler messaging.
**Usage:** "The old SOA routes everything through one bus, so one bad rule stops all teams."
**Related:** microservices, message broker, gateway, monolith
**Plain:** Building company software from shared services that programs call over a network.
**Simple:** A town with one post office, one bakery and one bank that everybody uses.

### distributed monolith
**Meaning:** A system split into services that still must be changed, tested or deployed together. It has the network failures and operations of microservices without their independence.
**Usage:** "Six repos released in one fixed order is a distributed monolith."
**Related:** microservices, modular monolith, coupling, bounded context
**Plain:** Software cut into pieces that still cannot be changed on their own.
**Simple:** Houses built apart but sharing one light switch.

### big ball of mud
**Meaning:** A system without a recognizable structure, in which everything depends on everything else. It typically grows from years of quick fixes, and each change has surprising side effects.
**Usage:** "Draw a boundary around invoicing first, we can't untangle the big ball of mud at once."
**Related:** spaghetti code, coupling, modularity, strangler fig pattern
**Plain:** Software that has grown with no plan, where everything is tangled up.
**Simple:** A drawer of cables: pull one and five others come out.

### convention over configuration
**Meaning:** A design approach in which a framework assumes sensible defaults from names and locations, so only exceptions need settings. It saves code but can confuse people who do not know the conventions.
**Usage:** "Name the file users.controller and it just works, convention over configuration."
**Related:** Ruby on Rails, boilerplate code, principle of least astonishment, web framework
**Plain:** Following standard habits so you need to set up only what is different.
**Simple:** Forks left, knives right: nobody needs a note at the table.

### fallacies of distributed computing
**Meaning:** A list of false assumptions about networks collected at Sun Microsystems, among them that the network is reliable, latency is zero, bandwidth is infinite and the network is secure.
**Usage:** "This design believes in the first fallacy of distributed computing, there's no timeout anywhere."
**Related:** partition, timeout, fault tolerance, network round trip
**Plain:** A list of wrong beliefs people have about computer networks.
**Simple:** Planning a trip as if there were no traffic, no tolls and no closed roads.

### accidental vs essential complexity
**Meaning:** A distinction between two sources of difficulty: essential complexity belongs to the problem itself, accidental complexity comes from our tools and choices. Only the second kind can be removed without changing what the software does.
**Usage:** "Tax rules are essential complexity, our four config formats are accidental."
**Related:** KISS, overengineering, tech debt, Brooks's law
**Plain:** Some things are hard by nature, others only because we made them hard.
**Simple:** Climbing a mountain is hard, doing it in flip-flops is your own fault.

### vertical slice architecture (feature folders)
**Meaning:** Organizing code by feature, with the request handling, logic and data access for one use case together, instead of by technical layer. A change then touches one place, though some duplication between slices is accepted.
**Usage:** "With vertical slice architecture, deleting the export feature means deleting one folder."
**Related:** clean architecture, cohesion, vertical slice, modular monolith
**Plain:** Keeping everything for one feature together instead of sorting code by type.
**Simple:** Meal kits with all ingredients in one box, not one shelf for all salt and one for all rice.

### architecture fitness function (architecture test)
**Meaning:** An automated check that a system still has a wanted architectural property, such as no forbidden dependencies or a maximum response time. It runs in the pipeline, so the design does not erode unnoticed.
**Usage:** "Add a fitness function that fails the build when the domain imports the web layer."
**Related:** PR check, layered architecture, tech debt, ADR
**Plain:** An automatic test that the software still follows its planned structure.
**Simple:** A spirit level fixed to the wall that beeps when it starts to lean.

### diagrams as code (Mermaid, PlantUML)
**Meaning:** Writing diagrams as text that a tool renders, so they live next to the code and changes can be reviewed as diffs. Layout control is weaker than in a drawing tool.
**Usage:** "Draw the login flow in Mermaid in the README so it gets updated in the same pull request."
**Related:** sequence diagram, UML, C4 model, docs as code
**Plain:** Describing a drawing in text and letting the computer draw it.
**Simple:** Dictating directions to someone who sketches the map for you.

### flowchart
**Meaning:** A diagram of a process with shapes for steps, diamonds for decisions and arrows for the order. It works well for short procedures and becomes unreadable for large programs.
**Usage:** "Make a flowchart of the refund rules, the text has three contradictions."
**Related:** sequence diagram, finite state machine, diagrams as code, pseudocode
**Plain:** A drawing of steps and yes-or-no questions connected by arrows.
**Simple:** A quiz in a magazine: answer, follow the arrow, end at your result.

### system
**Meaning:** A set of parts that work together toward a purpose, with a boundary separating it from its surroundings. In software that can mean programs, data, hardware and the people operating them, so saying where the boundary lies matters in design talks.
**Usage:** "Is the payment provider part of our system or something we just talk to?"
**Related:** software architecture, integration (third-party integration), architecture diagram, distributed system
**Plain:** A group of things that work as a whole, such as the screen, server and database behind an online shop.
**Simple:** A bicycle: wheels, chain and brakes do little apart, but connected they get you somewhere. The road is outside it.

### software architecture
**Meaning:** The high-level structure of a software system and the decisions that are expensive to change later: how it is split into parts, how they communicate, where data lives and which qualities such as speed or security come first.
**Usage:** "Switching the database is an architecture decision, so write it down with the reasons."
**Related:** layered architecture (n-tier), architecture diagram, extensibility, system
**Plain:** The overall plan of how a program is put together, especially the choices that are hard to undo.
**Simple:** Where a house has its walls, stairs and water pipes. Repainting is easy, moving the staircase isn't.

### layered architecture (n-tier)
**Meaning:** A structure that splits an application into layers such as user interface, business logic and data access, where each layer uses only the one below. N-tier often refers to running such layers as separately deployed parts.
**Usage:** "The button handler shouldn't run SQL, that breaks our layers."
**Related:** business logic (domain logic), separation of concerns, software architecture, middleware
**Plain:** Organizing a program in levels, one for the screen, one for the rules and one for storage, each with its own job.
**Simple:** At a bank counter the teller talks to you, the back office checks the rules and only the vault holds the money.

### peer-to-peer (P2P)
**Meaning:** A design where participants connect to each other directly and each both provides and consumes resources, without a central server carrying the work. Discovering peers, getting through home routers and trusting strangers are the usual difficulties.
**Usage:** "Calls between two users go peer-to-peer, and we only run a server to introduce them."
**Related:** client-server, NAT traversal, distributed system
**Plain:** Computers sharing directly with one another instead of everything passing through one central machine.
**Simple:** Neighbors lending tools to each other directly rather than all borrowing from one rental shop.

### event-driven architecture (EDA)
**Meaning:** A design where services announce that something happened, such as an order being placed, and other services react on their own, usually through a message broker. Producers and consumers stay loosely coupled, but following the overall flow and handling duplicates takes care.
**Usage:** "In our event-driven setup, adding the loyalty points service meant subscribing to OrderPaid and changing nothing else."
**Related:** publish-subscribe (pub/sub), message queue, eventual consistency window (replication lag), outbox pattern
**Plain:** Parts of a system shout out what just happened, and whoever cares reacts, without anyone giving direct orders.
**Simple:** A doorbell rings once. The dog barks, you get up and the camera records, and the button knows none of them.

### publish-subscribe (pub/sub)
**Meaning:** A messaging pattern where publishers send messages to a named topic and every subscriber of that topic receives them. Publishers don't know who listens, so new receivers can be added without touching the sender.
**Usage:** "Publish price changes to a topic and let search and the mailer each subscribe."
**Related:** event-driven architecture (EDA), message broker, message queue, observer pattern
**Plain:** One side posts news under a subject, and everyone who signed up for that subject gets it.
**Simple:** Following a weather alert for your town: the service sends one warning and all followers receive it.

### request-response pattern
**Meaning:** The basic interaction where one side sends a request and waits for a matching reply from the other, as in HTTP. It is simple to reason about, but the caller depends on the other side being up and answering in reasonable time.
**Usage:** "Don't do the video export as request-response, the connection will time out long before it finishes."
**Related:** HTTP, timeout, synchronous vs asynchronous, publish-subscribe (pub/sub)
**Plain:** One program asks a question and the other sends back an answer.
**Simple:** Asking at a ticket window: you say what you want and stand there until the clerk replies.

### state machine (finite state machine, FSM)
**Meaning:** A model with a fixed set of states and defined transitions between them, triggered by events. It is in exactly one state at a time, which rules out impossible combinations that piles of true and false flags allow.
**Usage:** "Make the order a state machine, so it can't go from canceled back to shipped."
**Related:** transition, event-driven architecture (EDA), statechart
**Plain:** A list of the situations something can be in and which moves from one to the next are allowed.
**Simple:** A traffic light is green, yellow or red, and it changes only in a set order, never all at once.

### plugin architecture (extension system)
**Meaning:** A design where a core program defines extension points and loads separate modules that add features through them. Others can extend it without changing the core, but the plugin interface then has to stay stable, and untrusted plugins are a security risk.
**Usage:** "Make exporters plugins, so a new file format doesn't mean a new release of the editor."
**Related:** extensibility, interface, dependency injection
**Plain:** A program built so that add-ons can be slotted in to give it new abilities.
**Simple:** A power drill takes many attachments. The motor stays the same while you swap what goes on the front.

### backend for frontend (BFF)
**Meaning:** A separate server layer for each kind of client, such as web and mobile, that gathers data from internal services and shapes it for that client's needs. It keeps clients simple but adds more code and services to maintain.
**Usage:** "The mobile BFF combines three calls into one, so the start screen loads with a single request."
**Related:** API gateway, microservices, middleware
**Plain:** A small helper server made for one kind of app, which collects and trims the data that app needs. BFF stands for backend for frontend.
**Simple:** A personal shopper for each customer type, fetching from many aisles and bringing back just what that person needs.

### business logic (domain logic)
**Meaning:** The code that expresses the rules of the subject itself, such as how discounts combine or when a booking may be canceled, as opposed to screens, storage and networking. Keeping it separate makes it easier to test and change.
**Usage:** "The tax rounding rule is business logic, move it out of the controller."
**Related:** layered architecture (n-tier), domain model, domain-driven design
**Plain:** The part of a program that knows the actual rules of the business, such as who gets free shipping.
**Simple:** In a library app, "no new loans with unpaid fines" is a business rule. The color of the button isn't.

### glue code
**Meaning:** Code that connects components which were not designed to fit each other, converting formats, names or calls between them without adding features of its own. It is often small and quick to write, and easily becomes neglected and fragile.
**Usage:** "It's just glue code that turns their CSV into our event format, but it breaks whenever a column moves."
**Related:** adapter pattern, middleware, integration (third-party integration), script
**Plain:** The bits of code that stick two pieces of software together.
**Simple:** A travel plug adapter: it does nothing on its own, but without it the charger doesn't fit the wall.

### middleware
**Meaning:** Software that sits between other software: in web frameworks, functions every request passes through for logging or login checks, and in larger systems, services such as message brokers that connect applications. Order often matters in a request chain.
**Usage:** "The auth middleware runs after the route that leaks data, so move it to the top."
**Related:** request-response pattern, message broker, interceptor
**Plain:** A layer in the middle that handles shared chores before a request reaches the code that answers it.
**Simple:** Airport security: everyone passes through it on the way to any gate, whatever flight they take.

### integration (third-party integration)
**Meaning:** Connecting your product to another system, often from an outside provider, through its API, webhooks or file exchange so data or actions flow between them. Most of the work is in authentication, error handling and coping when the other side changes or fails.
**Usage:** "The calendar integration broke because the provider changed the token lifetime."
**Related:** API, webhook, glue code, fallback
**Plain:** Hooking two products together so they can work with each other, like a shop connected to a payment service.
**Simple:** Your fitness watch sending your runs into a health app, so you don't type them in twice.

### pull vs push model
**Meaning:** In a pull model the consumer asks for data when it wants it. In a push model the producer sends it as soon as it changes. Pull lets the receiver control its pace, push reduces delay and wasted requests.
**Usage:** "Metrics are pulled every few seconds, but outage alerts have to be pushed."
**Related:** polling (long polling), publish-subscribe (pub/sub), webhook, backpressure
**Plain:** Either you go and check for news, or the news gets sent to you when it happens.
**Simple:** Walking to the mailbox to look, versus the courier ringing your bell.

### polling (long polling)
**Meaning:** Asking a server at intervals whether anything has changed. Long polling keeps each request open until there is news or a timeout, then the client asks again, which cuts delay and empty replies compared with frequent short requests.
**Usage:** "Polling every second from thousands of tabs is hammering the API, switch to long polling or server-sent events."
**Related:** pull vs push model, WebSocket, server-sent events, webhook
**Plain:** A program repeatedly asking "anything new yet?" until there is.
**Simple:** A child in the back seat asking "are we there?" is polling. Long polling is asking once and waiting quietly for the answer.

### leader election
**Meaning:** A process by which machines in a group agree on one of them to coordinate work, such as accepting writes or running a scheduled job, and choose another if it fails. Majority-based algorithms such as Raft help prevent two leaders after a network split.
**Usage:** "Only the elected leader sends the nightly invoices, otherwise every instance would send them."
**Related:** consensus algorithm, Raft, distributed lock, split brain
**Plain:** A group of computers picking one to be in charge, and picking a new one if it stops responding.
**Simple:** A hiking group agrees who reads the map. If that person twists an ankle, the others choose someone else.

### eventual consistency window (replication lag)
**Meaning:** The stretch of time after a write during which some copies of the data still show the old value. It is usually short but grows under load or network trouble, so users may not see their own change right away if reads go to a replica.
**Usage:** "Read the profile from the primary right after saving, or replication lag will show the old name."
**Related:** eventual consistency, replica, strong consistency
**Plain:** The short delay before every copy of the data catches up with a change.
**Simple:** You change the opening hours on the shop door, but the flyers already handed out still show the old ones for a while.

### distributed lock
**Meaning:** A lock held in a shared service so that processes on different machines don't do the same exclusive work at once. Locks usually expire to survive crashes, which means a slow holder can lose it, so critical writes need an extra check such as fencing tokens.
**Usage:** "Take a distributed lock before running the migration, so two deploys can't run it together."
**Related:** mutex, leader election, fencing token, lease
**Plain:** A "busy, please wait" sign that several computers can all see, so only one does a certain job at a time.
**Simple:** One sign-up sheet for the only meeting room, shared by every department, where a booking runs out after an hour.

### saga pattern (compensating action)
**Meaning:** A way to run a business process across several services as a series of local transactions. If a later step fails, compensating actions such as a refund or releasing a reservation undo the earlier ones, since no single database rollback covers them all.
**Usage:** "If the seat booking fails, the saga triggers a refund as the compensating action."
**Related:** distributed transaction, event-driven architecture (EDA), idempotency, outbox pattern
**Plain:** A long task done in steps, where each step has a matching way to take it back if something later goes wrong.
**Simple:** You book a flight, then a hotel. No hotel is free, so you cancel the flight.

### outbox pattern
**Meaning:** Writing a business change and the event describing it into the same database transaction, with the event going to an outbox table. A separate process then publishes it to the message broker, so events aren't lost, though consumers may receive one twice.
**Usage:** "The order saved but the email event vanished, so we need an outbox."
**Related:** transaction, event-driven architecture (EDA), message broker, idempotency
**Plain:** Saving the change and the note about the change together, and sending the note afterwards, so it can't get forgotten.
**Simple:** You file a form and drop the letter in your out tray at the same moment. The mail round picks it up later.

### architecture diagram
**Meaning:** A drawing of a system's main parts and how they connect, such as services, databases, queues and external providers. It is useful when it sticks to one level of detail, labels what the arrows mean and is kept up to date.
**Usage:** "What does that arrow on the architecture diagram mean, a request or data flowing back?"
**Related:** software architecture, data flow diagram, C4 model
**Plain:** A picture showing the pieces of a software system and which ones talk to each other.
**Simple:** A subway map: it leaves out most of the city and shows what connects to what.

### data flow diagram
**Meaning:** A diagram that traces how data enters a system, which processes transform it, where it is stored and where it leaves. It helps spot missing steps, and privacy and threat reviews use it to see where sensitive data crosses trust boundaries.
**Usage:** "Draw the data flow diagram first, so we know every place the email address ends up."
**Related:** architecture diagram, threat modeling, trust boundary
**Plain:** A map of the journey information takes through a system.
**Simple:** Following a parcel from sender to sorting center to van to doorstep, with every stop marked.

### extensibility
**Meaning:** How easily new behavior can be added to software without rewriting or breaking what exists. Clear interfaces and extension points help, while building flexibility nobody needs yet only adds complexity.
**Usage:** "We don't need that much extensibility for two payment methods, add the interface when a third shows up."
**Related:** plugin architecture (extension system), interface, maintainability, YAGNI
**Plain:** How well a program can grow new features later without everything having to be torn apart.
**Simple:** A shelf system with spare holes lets you add a board in a minute. A solid one means building a new shelf.
