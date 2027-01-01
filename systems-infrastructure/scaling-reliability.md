# Scaling and reliability

Keeping systems fast and available as they grow.

### scalability
**Meaning:** A system's ability to handle more load by adding resources, ideally with capacity growing roughly in step. Limits usually come from a shared part, such as one database or lock, that doesn't grow when more application servers are added.
**Usage:** "Adding pods doesn't help anymore, the database limits our scalability."
**Related:** horizontal scaling (scale out), vertical scaling (scale up), bottleneck, elasticity
**Plain:** Whether a system can keep up with many more users if you give it more computing power.
**Simple:** A bakery can hire more bakers, but with only one oven the extra hands soon stand and wait.

### vertical scaling (scale up)
**Meaning:** Giving one machine or instance more CPU, memory or faster disks. It needs no change to the application design, but it often requires a restart, has a hard upper limit and leaves a single point of failure.
**Usage:** "Just scale up the database server for now, sharding can wait."
**Related:** horizontal scaling (scale out), single point of failure, capacity planning
**Plain:** Making one computer stronger so it can handle more work.
**Simple:** Trading your delivery van for a bigger truck instead of buying a second van.

### horizontal scaling (scale out)
**Meaning:** Adding more machines or instances that share the load, usually behind a load balancer. It can grow further and survive the loss of one node, but works best when the service keeps no local state.
**Usage:** "Scale out to six replicas before the campaign starts."
**Related:** vertical scaling (scale up), load balancer, stateless service, autoscaling
**Plain:** Handling more work by using more computers side by side.
**Simple:** A supermarket opens more checkout lanes instead of asking one cashier to work faster.

### autoscaling
**Meaning:** Automatically adding or removing instances or nodes based on signals such as CPU, request rate or queue length, within set minimum and maximum limits. New capacity takes time to start, so sharp spikes can arrive before it is ready.
**Usage:** "Autoscaling kicked in, but the new instances needed four minutes to boot."
**Related:** elasticity, horizontal scaling (scale out), warm-up (application warm-up), headroom
**Plain:** The system adds more servers by itself when it gets busy and removes them when things calm down.
**Simple:** A shop that calls in extra staff when the line grows and sends them home when it's gone.

### elasticity
**Meaning:** The property that capacity can follow demand quickly in both directions, so you pay for what the current load needs. Cloud resources make it possible, but only if the application tolerates instances appearing and disappearing.
**Usage:** "We don't need elasticity for a tool with the same twenty users every day."
**Related:** autoscaling, scalability, stateless service
**Plain:** A system that can grow when busy and shrink again when quiet.
**Simple:** A stretchy waistband fits before and after a big meal, unlike a belt fixed at one hole.

### stateless service
**Meaning:** A service that keeps no needed data in its own memory or disk between requests; state lives in databases, caches or object storage. Any instance can answer any request, so instances can be added, replaced or restarted freely.
**Usage:** "Keep the API stateless and put uploads in object storage."
**Related:** stateful service, horizontal scaling (scale out), session in a multi-server setup (shared session store), load balancer
**Plain:** A program that remembers nothing locally, so any copy of it can handle your next request.
**Simple:** At a ticket machine it doesn't matter which one you use, since your booking is stored centrally.

### stateful service
**Meaning:** A service that holds data or connections that later requests depend on, such as a database or a game server with live matches. Scaling, upgrading or moving it takes care: data must be replicated or handed over and instances aren't interchangeable.
**Usage:** "Don't just kill that pod, it's stateful and has to hand over first."
**Related:** stateless service, replication, persistent volume, graceful shutdown
**Plain:** A program that remembers things itself, so you can't simply swap it for a fresh copy.
**Simple:** Changing your family doctor is harder than changing bus drivers, because the doctor holds your history.

### session in a multi-server setup (shared session store)
**Meaning:** With several application servers, login and session data can't sit only in one server's memory, or the next request may land elsewhere and find nothing. Common solutions are a shared store such as Redis or a database, signed tokens, or sticky sessions.
**Usage:** "Users keep getting logged out because sessions live in memory on each node."
**Related:** sticky sessions, Redis (Valkey), stateless service, load balancer
**Plain:** When a website runs on several computers, all of them need to know that you are logged in.
**Simple:** A gym chain keeps memberships in one shared system, so your card works at every branch.

### monolith
**Meaning:** One application built and deployed as a single unit. Operationally it is simple, with one pipeline and one thing to monitor, but every change ships the whole program and the parts can only be scaled together.
**Usage:** "The monolith deploys in one step, which is honestly a relief at 3 a.m."
**Related:** microservices, deployment pipeline, horizontal scaling (scale out)
**Plain:** One big program that contains everything and is installed and updated as a whole.
**Simple:** An all-in-one printer: easy to set up, but if you replace it, you replace the scanner too.

### microservices
**Meaning:** An architecture of many small services that are deployed and scaled independently and talk over the network. Teams gain independence, while operations takes on more pipelines, network failures, tracing and versioning between services.
**Usage:** "With forty microservices, we couldn't debug anything without tracing."
**Related:** monolith, service map (service dependency graph), distributed tracing, service ownership (you build it, you run it)
**Plain:** An application split into many small programs that each do one job and talk to each other.
**Simple:** A food court with separate stalls: one can close or expand alone, but a full meal means visiting several.

### N-tier architecture (web, app, database tier)
**Meaning:** A design that splits a system into layers, typically web, application and database, running on separate servers. Each tier can be scaled and secured on its own, and firewall rules usually let a tier talk only to its neighbors.
**Usage:** "Only the web tier is reachable from outside, the database tier sits in a private subnet."
**Related:** load balancer, private subnet, DMZ, horizontal scaling (scale out)
**Plain:** The system is divided into floors: one takes requests, one does the thinking, one stores the data.
**Simple:** In a bank, customers reach the counter, staff handle the request, and only staff can enter the vault.

### cache (infrastructure cache)
**Meaning:** A faster layer that keeps copies of results or files so slower systems such as databases or origin servers do less work, for example a CDN, reverse proxy cache or Redis. Operators watch the hit rate and plan what happens when it's empty or stale.
**Usage:** "The cache hit rate fell after the restart and the database is getting hammered."
**Related:** CDN, cache warming (cold cache), TTL, Redis (Valkey)
**Plain:** A place that keeps ready-made answers close by, so the slow part of the system isn't asked the same thing again and again.
**Simple:** Keeping milk in the fridge instead of walking to the shop for every cup of coffee.

### cache warming (cold cache)
**Meaning:** Filling a cache with the most needed entries before real traffic arrives, for instance after a restart or before a launch. A cold cache sends nearly every request to the backend, which can overload it.
**Usage:** "Warm the cache before we switch traffic to the new region."
**Related:** cache (infrastructure cache), thundering herd, warm-up (application warm-up)
**Plain:** Preparing the fast storage in advance, so the first visitors don't all have to wait for the slow one.
**Simple:** A café brews coffee before opening instead of starting when the first line has formed.

### Redis (Valkey)
**Meaning:** An in-memory data store used for caching, sessions, queues, counters and locks. Valkey is an open-source fork of Redis. Operators watch memory limits and eviction settings, and choose whether and how data is persisted and replicated.
**Usage:** "Redis hit its memory limit and started evicting sessions."
**Related:** cache (infrastructure cache), Memcached, eviction policy, distributed lock
**Plain:** A very fast storage program that keeps data in working memory, often used for things that are needed constantly. Valkey is a free offshoot of it.
**Simple:** Sticky notes on your desk: instant to read, limited in space, and not where the only copy should live.

### Memcached
**Meaning:** A simple distributed memory cache that stores key-value pairs with expiry times. It has no persistence and no replication built into the basic server; clients decide which node holds a key, and a restarted node comes back empty.
**Usage:** "One Memcached node restarted and the database felt it immediately."
**Related:** Redis (Valkey), cache (infrastructure cache), consistent hashing, cache warming (cold cache)
**Plain:** A small program that remembers answers in working memory so they can be handed out quickly. When it restarts, it forgets everything.
**Simple:** A whiteboard of quick notes: handy all day, wiped clean when the power goes.

### message queue
**Meaning:** A buffer between services where work waits until a consumer takes it. It smooths spikes and lets producers continue while workers are slow or down, but operators must watch backlog, message age and failed messages.
**Usage:** "Put the emails on a queue so the signup request doesn't wait for the mail server."
**Related:** message broker (RabbitMQ, Kafka, NATS), worker (background worker process), dead-letter queue (DLQ), queue depth alert (consumer lag)
**Plain:** A waiting line for tasks. One program drops them in and another works through them when it can.
**Simple:** The tray of order slips in a dry cleaner's: customers leave, and the work gets done in turn.

### message broker (RabbitMQ, Kafka, NATS)
**Meaning:** Server software that receives messages from producers and delivers them to consumers. RabbitMQ centers on queues and routing, Kafka on durable logs that consumers read at their own position, and NATS on lightweight messaging with optional persistence through JetStream.
**Usage:** "If the broker goes down, every async job stops, so run it as a cluster."
**Related:** message queue, publish/subscribe, consumer group, at-least-once delivery
**Plain:** A go-between that passes messages from one program to others, so they don't have to be connected directly.
**Simple:** A parcel depot: senders drop things off, and recipients get them even if they were out at the time.

### queue depth alert (consumer lag)
**Meaning:** An alert that fires when waiting messages pile up or consumers fall further behind producers, measured as queue length, lag in offsets or age of the oldest message. It signals too few workers, a stuck consumer or a slow dependency.
**Usage:** "Consumer lag is climbing, one worker is stuck on the same message."
**Related:** message queue, worker (background worker process), autoscaling, backpressure
**Plain:** A warning that tasks are arriving faster than they are being done.
**Simple:** The pile of unwashed dishes keeps growing even though someone is washing.

### dead-letter queue (DLQ)
**Meaning:** A separate queue where messages go after repeatedly failing or expiring, so they don't block or loop through the main queue. Someone has to monitor it, find the cause and replay or discard the messages.
**Usage:** "There are 300 messages in the DLQ since the schema change."
**Related:** message queue, poison message, visibility timeout, redrive
**Plain:** A holding area for tasks that kept failing, so a person can look at them later.
**Simple:** The shelf for undeliverable mail at the post office, set aside so it doesn't clog the daily round.

### visibility timeout
**Meaning:** In queues such as Amazon SQS, the period during which a received message is hidden from other consumers. If it isn't deleted before the timeout ends, it reappears and may be processed again, so the value must fit the task duration.
**Usage:** "The job takes ten minutes and the visibility timeout is five, that's why it runs twice."
**Related:** at-least-once delivery, dead-letter queue (DLQ), idempotency, message queue
**Plain:** When a worker takes a task, others can't see it for a while. If the worker doesn't confirm it finished in time, the task comes back.
**Simple:** A library hold: the book is reserved for you, but returns to the shelf if you don't collect it.

### at-least-once delivery
**Meaning:** A delivery guarantee where a message is redelivered until processing is acknowledged, so it isn't silently lost but can arrive more than once. Consumers therefore need idempotent handling or duplicate detection.
**Usage:** "It's at-least-once, so check the order ID before charging anything."
**Related:** idempotency, visibility timeout, exactly-once semantics, message broker (RabbitMQ, Kafka, NATS)
**Plain:** The system makes sure a message arrives, even if that means sometimes sending it twice.
**Simple:** A friend texts you again because you didn't reply, so you might get the same invitation twice.

### worker (background worker process)
**Meaning:** A process that runs tasks outside the web request, such as sending mail or resizing images, usually taking jobs from a queue. It is deployed, scaled and monitored separately, and should finish or return its job cleanly when stopped.
**Usage:** "The site is up but the worker crashed, so no invoices went out."
**Related:** message queue, process manager, graceful shutdown, queue depth alert (consumer lag)
**Plain:** A program that does slow jobs in the background, so the website can answer you right away.
**Simple:** You order a framed photo at the counter and leave; someone in the back makes it later.

### worker count (Gunicorn workers, PM2 cluster)
**Meaning:** The number of application processes a server runs to handle requests in parallel and use its CPU cores, set for example in Gunicorn or PM2 cluster mode. Too few leave requests waiting, too many exhaust memory and database connections.
**Usage:** "Four workers times six pods, that's why Postgres is out of connections."
**Related:** process manager, connection pool (PgBouncer), CPU utilization (CPU usage)
**Plain:** How many copies of a program run side by side on one server to serve several people at once.
**Simple:** How many counters to open: more serve more people, until the room and staff run out.

### PM2
**Meaning:** A process manager for Node.js applications that keeps them running in the background, restarts them after crashes, collects their logs and can run several instances in cluster mode. With a saved process list and startup script it brings apps back after a reboot.
**Usage:** "Run pm2 save, or the app won't come back after the reboot."
**Related:** process manager, worker count (Gunicorn workers, PM2 cluster), systemd, Node.js
**Plain:** A helper program that keeps your web app running on a server and starts it again if it crashes.
**Simple:** A stage manager who sends the understudy on the moment a performer collapses, so the show continues.

### Supervisor (supervisord)
**Meaning:** A process control system for Unix-like systems. The supervisord daemon starts the programs listed in its configuration, restarts them according to their settings and collects output, and supervisorctl is used to check and control them.
**Usage:** "Add the queue worker to Supervisor so it restarts if it dies."
**Related:** process manager, supervisorctl, systemd, worker (background worker process)
**Plain:** A program that starts other programs on a server, keeps an eye on them and restarts the ones that stop.
**Simple:** A babysitter with a list of children to watch, who gets any wanderer back to the table.

### process manager
**Meaning:** A tool that starts long-running programs, restarts them after failures, handles their logs and stops them cleanly, such as systemd, Supervisor or PM2. It saves you from apps that die when a terminal closes or after a reboot.
**Usage:** "Don't run it with nohup, put it under a process manager."
**Related:** systemd, PM2, Supervisor (supervisord), restart policy
**Plain:** Software that makes sure your programs keep running on a server without anyone watching them.
**Simple:** An automatic pet feeder: it keeps doing its job while you're asleep or away.

### connection pool (PgBouncer)
**Meaning:** A set of open database connections that many clients borrow and return, instead of each opening its own. PgBouncer is a pooler in front of PostgreSQL. Its transaction mode shares connections well but limits features that rely on session state.
**Usage:** "Point the app at PgBouncer, Postgres can't take another 500 direct connections."
**Related:** too many connections (remaining connection slots are reserved), transaction pooling, PostgreSQL, worker count (Gunicorn workers, PM2 cluster)
**Plain:** A small set of lines to the database that programs take turns using.
**Simple:** A few shared bikes serve a whole office, because hardly anyone rides all day.

### too many connections (remaining connection slots are reserved)
**Meaning:** Errors meaning a database has reached its connection limit and refuses new clients. PostgreSQL keeps some slots for privileged roles, hence its wording. Common causes are many app instances, oversized pools or leaked connections; pooling usually helps more than raising the limit.
**Usage:** "We scaled to twenty pods and immediately got too many connections."
**Related:** connection pool (PgBouncer), max_connections, connection leak, autoscaling
**Plain:** The database is full and turns newcomers away until someone disconnects.
**Simple:** A restaurant with every table taken, holding back one for the owner, sends new guests away.

### timeout
**Meaning:** A limit on how long a component waits for a connection or reply before giving up. In infrastructure every hop has its own, such as load balancer, proxy, application and database, and inner ones should normally be shorter than the outer ones.
**Usage:** "The proxy gives up at 60 seconds, so users get a 504 while the query keeps running."
**Related:** retry with exponential backoff, circuit breaker, 504 Gateway Timeout, latency
**Plain:** How long a system is willing to wait for an answer before it stops and reports a failure.
**Simple:** You hang up after the phone has rung for a minute, instead of holding it all day.

### retry with exponential backoff
**Meaning:** Repeating a failed operation after waits that grow, such as one, two, four seconds, usually with a cap, a maximum number of attempts and random jitter. It gives an overloaded dependency room to recover. Only safe-to-repeat operations should be retried.
**Usage:** "Retry with backoff and give up after five attempts, don't hammer the API."
**Related:** jitter, retry storm, idempotency, circuit breaker
**Plain:** If something fails, try again, but wait longer each time.
**Simple:** Nobody answers the door, so you come back in a minute, then five, then an hour.

### jitter
**Meaning:** Random variation added on purpose to delays, schedules or expiry times so that many clients or servers don't act at the same instant. It spreads out retries, cron jobs and cache expiry and prevents synchronized load spikes.
**Usage:** "Add jitter to the cron, all thousand hosts fetch updates at midnight sharp."
**Related:** retry with exponential backoff, thundering herd, retry storm
**Plain:** A small random delay, so that lots of computers don't all do the same thing at exactly the same time.
**Simple:** Letting people leave a concert a few at a time avoids a crush at the door.

### retry storm
**Meaning:** A flood of repeated requests that piles onto an already struggling system and keeps it down. Retries multiply across layers, since each level may retry the calls below. Backoff, jitter, retry budgets and circuit breakers limit it.
**Usage:** "The database recovered, but the retry storm knocked it over again."
**Related:** retry with exponential backoff, thundering herd, circuit breaker, load shedding
**Plain:** Many programs keep trying again at once, and all those attempts make the problem worse.
**Simple:** Everyone redialing a busy hotline again and again keeps the line busy for all of them.

### circuit breaker
**Meaning:** A guard around calls to a dependency that stops sending requests after too many failures and answers at once with an error or fallback. After a pause it lets a few test requests through and closes again if they succeed.
**Usage:** "The breaker opened on the payment service, so we show a retry-later message."
**Related:** timeout, retry with exponential backoff, graceful degradation, load shedding
**Plain:** When another service keeps failing, the program stops asking it for a while instead of waiting each time.
**Simple:** After several dead calls you stop ringing the broken hotline and try once more in an hour.

### backpressure
**Meaning:** A way for an overloaded part of a system to slow down whoever feeds it, for example through bounded queues, blocking writes or rejections such as HTTP 429. Without it, unprocessed work piles up until memory or disk runs out.
**Usage:** "The log pipeline applies backpressure when the index can't keep up."
**Related:** message queue, load shedding, rate limiting, queue depth alert (consumer lag)
**Plain:** A busy receiver tells the sender to slow down.
**Simple:** A cook calls "hold the orders" to the waiters when the counter is already covered in slips.

### load shedding
**Meaning:** Deliberately rejecting or dropping some requests when a system is over capacity, so the rest still get a timely answer. Good shedding drops low-priority work first and fails quickly, before expensive processing starts.
**Usage:** "Under load we shed the recommendation calls and keep checkout alive."
**Related:** graceful degradation, rate limiting, backpressure, circuit breaker
**Plain:** When there is too much to do, the system turns some requests away on purpose so the others still work.
**Simple:** A packed club stops letting people in, so those inside can still move and get a drink.

### thundering herd
**Meaning:** Many clients or processes reacting to the same event at once, such as a popular cache entry expiring or a service coming back, and overwhelming one resource. Jitter, request coalescing and gradual ramp-up reduce it.
**Usage:** "All caches expired at once and the thundering herd flattened the database."
**Related:** jitter, cache warming (cold cache), retry storm, request coalescing
**Plain:** Lots of requests rush to the same place at the same moment and overwhelm it.
**Simple:** A store opens its doors on sale day and the whole crowd runs for the same shelf.

### idempotency
**Meaning:** The property that doing an operation once or several times leaves the same end state. In operations it makes retries, redelivered messages and repeated runs of configuration or deployment scripts safe.
**Usage:** "The playbook is idempotent, running it twice changes nothing the second time."
**Related:** at-least-once delivery, retry with exponential backoff, configuration management, idempotency key
**Plain:** Something you can safely do again, because repeating it has no extra effect.
**Simple:** Pressing the elevator call button five times still brings one elevator.

### load test (k6, JMeter, Locust)
**Meaning:** A test that sends simulated traffic at realistic or expected peak levels to measure latency, errors and resource use and to find limits before users do. Tools include k6, JMeter and Locust. Results only mean something if data and environment resemble production.
**Usage:** "Run a k6 load test at double our peak before the launch."
**Related:** stress and soak testing, throughput (requests per second, RPS), bottleneck, capacity planning
**Plain:** Pretending that many users visit at once to see whether the system holds up.
**Simple:** Driving loaded trucks onto a new bridge before opening it to the public.

### stress and soak testing
**Meaning:** Two kinds of performance test. A stress test raises load beyond the expected maximum to see where and how the system fails and recovers. A soak test holds realistic load for hours or days to reveal leaks, filling disks and slow degradation.
**Usage:** "The soak test showed memory creeping up all night."
**Related:** load test (k6, JMeter, Locust), memory leak, bottleneck, headroom
**Plain:** One test pushes a system until it breaks. The other keeps it working for a long time to find problems that appear slowly.
**Simple:** For a new backpack: overfill it until a seam rips, or carry a normal load for weeks and watch what wears out.

### traffic spike (hug of death)
**Meaning:** A sudden rush of requests far above normal, for example after a link goes viral or a sale starts. When a site collapses under the friendly attention, people call it a hug of death. Caching, CDNs, rate limits and spare capacity soften it.
**Usage:** "We made the front page of a big forum and got the hug of death."
**Related:** autoscaling, CDN, headroom, load shedding
**Plain:** Far more visitors than usual arrive at once, and the website may slow down or fall over.
**Simple:** A tiny ice cream stand is mentioned on TV and the whole town shows up that afternoon.

### bottleneck
**Meaning:** The part that currently limits the performance of the whole system, such as a database, disk or single-threaded process. Speeding up anything else changes little, and fixing one bottleneck usually reveals the next.
**Usage:** "More app servers won't help, the bottleneck is disk I/O on the database."
**Related:** saturated resource (saturation), scalability, flame graph, capacity planning
**Plain:** The slowest part that holds everything else back.
**Simple:** A four-lane road narrowing to one lane: the traffic jam forms there, however wide the rest is.

### headroom
**Meaning:** Spare capacity deliberately kept above normal use, so a system can absorb peaks, the loss of a node or growth before more is added. It costs money, so teams decide how much their risk justifies.
**Usage:** "We need enough headroom to lose one zone and still serve peak traffic."
**Related:** capacity planning, autoscaling, N+1 redundancy, saturated resource (saturation)
**Plain:** Extra room kept free for busy moments and for when something breaks.
**Simple:** Leaving early for the airport, so one traffic jam doesn't cost you the flight.

### overhead
**Meaning:** Resources spent on the layers around the actual work, such as a hypervisor, sidecar proxy, monitoring agent, encryption or orchestration system. Capacity plans subtract it, because a node never offers all of its CPU and memory to applications.
**Usage:** "The sidecars add real overhead when every pod is this small."
**Related:** virtualization, sidecar, capacity planning, resource limits
**Plain:** The share of computing power used up just by keeping things organized and safe, not by the task itself.
**Simple:** In a moving van, the boxes and padding take space too, so less is left for your belongings.

### leader election
**Meaning:** A process by which members of a cluster agree on one of them to make decisions or run a task, and choose a new one if it fails. It usually relies on consensus with a majority, through systems such as etcd or ZooKeeper.
**Usage:** "The scheduler runs three replicas, but leader election means only one is active."
**Related:** quorum, split brain, etcd, distributed lock
**Plain:** A group of servers picks one to be in charge, and picks another if that one disappears.
**Simple:** A choir agrees who gives the starting note, and if that singer is ill, another takes over.

### distributed lock
**Meaning:** A lock held in a shared service so that only one machine at a time performs a job or changes a resource. It needs an expiry in case the holder dies, and critical work also needs protection against a stale holder, such as fencing tokens.
**Usage:** "Take a distributed lock so the nightly billing doesn't run on three nodes."
**Related:** leader election, lease, fencing token, Redis (Valkey)
**Plain:** A shared "in use" sign that several computers respect, so only one of them does a job at a time.
**Simple:** A single key for the shared garden shed: whoever holds it works inside, everyone else waits.

### split brain
**Meaning:** A failure where parts of a cluster lose contact and each believes it should be in charge, so both accept writes or run the same guest. Quorum, a witness node and fencing are used to prevent it.
**Usage:** "With two nodes and no witness, a broken link can give you split brain."
**Related:** quorum, fencing (STONITH), leader election, CAP theorem
**Plain:** Two halves of a system can't hear each other and both act as the boss, which leads to conflicting data.
**Simple:** Two managers, cut off by a dead phone line, each rent the same hall to a different customer.

### CAP theorem
**Meaning:** A result about distributed data stores: when a network partition separates nodes, a system cannot both stay consistent and answer every request. Operators meet it when choosing whether a cut-off replica should refuse requests or serve possibly stale data.
**Usage:** "The minority side stops taking writes, we chose consistency in CAP terms."
**Related:** split brain, quorum, eventual consistency, replication
**Plain:** If parts of a system lose contact, you must choose between always giving an answer and always giving the correct, latest one.
**Simple:** A shop branch with a dead phone line either stops selling reserved items or risks selling one twice.

### failure domain (fault domain)
**Meaning:** The set of things that fail together because they share something, such as a host, rack, power feed, zone or region. Replicas are placed in different failure domains, so one fault doesn't take out every copy.
**Usage:** "All three replicas landed in one rack, that's a single failure domain."
**Related:** correlated failure, availability zone, anti-affinity, blast radius
**Plain:** A group of machines that would all go down from the same cause.
**Simple:** Don't keep both house keys on one keyring: lose it and both are gone.

### graceful shutdown
**Meaning:** Stopping a service so that it refuses new work, finishes or hands back what is in progress, closes connections and then exits. It is usually triggered by SIGTERM; if the process takes longer than the allowed grace period, it gets killed.
**Usage:** "Handle SIGTERM properly, or every deploy cuts off requests mid-flight."
**Related:** SIGTERM, connection draining, rolling update, worker (background worker process)
**Plain:** A program finishes what it is doing before it closes, instead of stopping in the middle.
**Simple:** A shop locks the front door at closing time but still serves the customers already inside.

### hot reload of configuration (SIGHUP)
**Meaning:** Applying changed settings while a service keeps running, often by sending it SIGHUP or a reload command, as with Nginx. Not every program or setting supports it, and the configuration should be validated first so a typo doesn't break things.
**Usage:** "Test the config, then reload Nginx, no need to restart."
**Related:** SIGHUP, systemctl reload, graceful shutdown, configuration management
**Plain:** Changing a program's settings without turning it off. SIGHUP is a signal many server programs read as "load your settings again".
**Simple:** A DJ swaps the playlist while the music keeps playing.

### warm-up (application warm-up)
**Meaning:** The period after a process starts when requests are slower because caches are empty, connections aren't open and just-in-time compiled runtimes haven't optimized hot code. Readiness checks or gradual traffic ramp-up keep users away until the instance is ready.
**Usage:** "New pods get full traffic before warm-up is done and time out."
**Related:** cache warming (cold cache), readiness probe, autoscaling, slow start
**Plain:** A freshly started program needs a little while before it works at full speed.
**Simple:** A car engine on a winter morning runs better after a few gentle minutes.

### self-hosted (self-hosting)
**Meaning:** Running software on servers you control instead of using the vendor's hosted service. You get control over data and configuration, and you also take on installation, updates, backups, security and being woken up when it breaks.
**Usage:** "We self-host the Git server, so upgrades are on us."
**Related:** SaaS, on-premises, managed service, maintenance window
**Plain:** You run the software yourself on your own or rented computer, and you look after it.
**Simple:** Growing your own vegetables instead of buying them: you decide what goes in, and you do the weeding.

### single-tenant and multi-tenant
**Meaning:** In a single-tenant setup each customer gets their own application instance or infrastructure; in a multi-tenant one many share it, separated by software. Sharing is cheaper to run, while isolation, noisy neighbors and per-customer restores take more care.
**Usage:** "The bank insists on single-tenant, everyone else goes on the shared cluster."
**Related:** noisy neighbor, isolation, SaaS, resource quota
**Plain:** A tenant is a customer. Either each one gets a system of their own, or many share one and can't see each other.
**Simple:** A detached house versus an apartment block with shared pipes and separate locked doors.

### legacy system
**Meaning:** Software or infrastructure that the organization still depends on but finds hard or risky to change, often because of outdated platforms, missing documentation or departed authors. Operations must keep it patched, backed up and running while planning a replacement.
**Usage:** "Nobody dares reboot the legacy box, the billing still runs on it."
**Related:** technical debt, end of life, tribal knowledge, migration
**Plain:** An old system that still does important work and is difficult to replace.
**Simple:** The ancient boiler in the basement that heats the whole house and that only one person knows how to restart.

### back-of-the-envelope estimate (capacity math)
**Meaning:** A quick, rough calculation of the servers, storage or bandwidth a system needs, using round numbers for users, request rates and data sizes. It is meant to get the order of magnitude right and expose a bad design early, before measuring precisely.
**Usage:** "Quick math: 200 requests a second at 50 kilobytes is about 10 megabytes a second."
**Related:** capacity planning, throughput (requests per second, RPS), load test (k6, JMeter, Locust), headroom
**Plain:** A fast rough calculation to see whether an idea needs one computer or a hundred.
**Simple:** Before a party you guess three drinks per guest and multiply, to know whether to bring a bag or a truck.
