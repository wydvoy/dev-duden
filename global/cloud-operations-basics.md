# Cloud and operations basics

Containers, hosting and running software, for everyone.

### DevOps
**Meaning:** A way of working where building and running software is a shared responsibility instead of being thrown from developers to an operations team. It relies on automated testing and deployment, monitoring and quick feedback. It is a practice and culture more than a job title or tool.
**Usage:** "With DevOps here, the team that ships the feature also gets the alert when it breaks."
**Related:** automation, CI/CD, monitoring, platform engineering (internal developer platform)
**Plain:** The people who write the software and the people who keep it running work as one team with shared tools.
**Simple:** A food truck crew that cooks, serves and fixes the generator hears at once when something they did causes trouble.

### platform engineering (internal developer platform)
**Meaning:** Building and maintaining an internal platform that lets developers create services, deploy them and get databases or monitoring through self-service, with sensible defaults. The platform is treated as a product whose users are the company's own developers.
**Usage:** "Ask the platform team for a template, so a new service gets CI and logging from day one."
**Related:** DevOps, infrastructure as code (IaC, Terraform), provisioning, automation
**Plain:** A team that builds tools so other programmers can set things up themselves without waiting for anyone.
**Simple:** A self-checkout for servers: developers pick what they need from a menu instead of filing a ticket and waiting.

### container
**Meaning:** An isolated process, or group of processes, that runs with its own files, libraries and network view while sharing the host's operating system kernel. It starts quickly and behaves the same across machines that can run it.
**Usage:** "Run the database in a container, so nobody has to install it on their laptop."
**Related:** Docker, Docker image (container image), Kubernetes (K8s), container vs virtual machine
**Plain:** A sealed box holding a program and everything it needs, so it runs the same on different computers.
**Simple:** A lunch box packed with the meal and the cutlery: wherever you open it, you can eat the same way.

### Docker
**Meaning:** A widely used set of tools for building container images from a Dockerfile, running containers from them and sharing images through registries. Docker Compose starts several related containers together, which is common for local development.
**Usage:** "Clone the repo, run Docker Compose and you have the whole stack locally."
**Related:** container, Docker image (container image), container registry, Dockerfile
**Plain:** A popular tool for packing programs into boxes and running those boxes.
**Simple:** One command starts your app with its database, without installing either one by hand.

### Docker image (container image)
**Meaning:** A read-only package of layers containing an application, its dependencies, files and startup settings. Containers are running instances created from it. Images are identified by tags, which can move, or by digests, which always point to exactly the same content.
**Usage:** "Deploy the image by digest, because someone can push a new build under the same tag."
**Related:** container, container registry, Dockerfile, Docker
**Plain:** A frozen template of a program and its setup, from which running copies are started.
**Simple:** A cookie cutter: the image is the cutter, and each container is a cookie made from it.

### container registry
**Meaning:** A server that stores and distributes container images. Build pipelines push images to it and servers pull them to run. Private registries control access, and many can scan images for known vulnerabilities.
**Usage:** "The deploy failed because the cluster has no permission to pull from our registry."
**Related:** Docker image (container image), Docker, Kubernetes (K8s)
**Plain:** An online warehouse for ready-made program packages that servers can download.
**Simple:** An app store for your own servers: you upload a version once and every machine fetches it from there.

### Kubernetes (K8s)
**Meaning:** An open-source system that runs containers across a cluster of machines. You declare the desired state, and it schedules containers, restarts failed ones, rolls out updates, and handles service discovery and scaling. It is powerful and brings considerable complexity.
**Usage:** "Kubernetes restarted the pod three times, so look at the logs from before the crash."
**Related:** container, pod, cluster (node), orchestration
**Plain:** A manager for many program boxes on many computers, which restarts the ones that crash and adds more when needed.
**Simple:** A shift supervisor who has been told "always three people at the counter" and calls in a replacement when one goes home.

### container vs virtual machine
**Meaning:** A virtual machine includes a full guest operating system on virtualized hardware, while a container shares the host's kernel and isolates only processes and files. Containers are smaller and start faster, virtual machines give stronger isolation and can run a different system.
**Usage:** "Untrusted customer code goes in a VM, our own services are fine in containers."
**Related:** container, virtual machine (VM), hypervisor, kernel (operating system kernel)
**Plain:** Both keep programs apart. A virtual machine is a whole pretend computer, a container is a walled-off corner of a real one.
**Simple:** A detached house has its own foundation and pipes. Flats in one building share them but have separate front doors.

### serverless (functions as a service)
**Meaning:** A model where you deploy code and the provider runs it on demand, handling servers and scaling, and bills mainly for use. Functions as a service is its best-known form. Startup delay after idle periods and execution limits are typical trade-offs.
**Usage:** "Resizing uploads is a good serverless job, it runs only when someone uploads something."
**Related:** cold start, IaaS, PaaS and SaaS, stateless vs stateful service, cloud bill shock (egress fees)
**Plain:** You hand over your code and the cloud company runs it when needed. There are still servers, you just don't look after them.
**Simple:** Taking a taxi when you need one instead of owning a car that sits in the garage.

### IaaS, PaaS and SaaS
**Meaning:** Three levels of cloud service. Infrastructure as a service rents virtual machines, storage and networks, platform as a service runs your code for you, and software as a service is a finished application you simply use. Each level up means less to manage and less control.
**Usage:** "We moved from IaaS to a PaaS so we can stop patching operating systems."
**Related:** serverless (functions as a service), public, private and hybrid cloud, provisioning
**Plain:** Renting computers, renting a ready place to run your program, or renting the finished program. The letters mean infrastructure, platform and software as a service.
**Simple:** Renting an empty kitchen, renting a staffed kitchen where you bring recipes, or ordering the finished meal.

### AWS, Azure and Google Cloud (hyperscalers)
**Meaning:** Amazon Web Services, Microsoft Azure and Google Cloud are the largest public cloud providers, offering computing, storage, databases and many managed services in regions around the world. Their services are similar in kind but differ in names, APIs and pricing.
**Usage:** "We're on one hyperscaler today, but keeping to containers makes moving less painful."
**Related:** public, private and hybrid cloud, IaaS, PaaS and SaaS, vendor lock-in
**Plain:** Three giant companies that rent out computers and online services. Hyperscaler means a provider that operates at enormous scale.
**Simple:** Like big electricity suppliers: you plug in and pay for what you use instead of running your own generator.

### public, private and hybrid cloud
**Meaning:** A public cloud is a provider's shared infrastructure rented by many customers. A private cloud offers cloud-style self-service on infrastructure dedicated to one organization. A hybrid cloud connects both, often keeping sensitive data private while using public capacity elsewhere.
**Usage:** "Patient records stay in the private cloud and the website runs in the public one, so we're hybrid."
**Related:** on-premises (on-prem, self-hosted), AWS, Azure and Google Cloud (hyperscalers), data center
**Plain:** Computers you share with others through a provider, computers reserved only for you, or a mix of both.
**Simple:** A public pool, your own backyard pool, or using your own on weekdays and the public one when friends visit.

### on-premises (on-prem, self-hosted)
**Meaning:** Running software on hardware the organization controls, in its own building or rented rack space, instead of using a provider's managed service. It gives control over data and setup, but updates, backups, security and capacity become your job.
**Usage:** "The customer insists on on-prem, so we need an installer and an upgrade guide."
**Related:** public, private and hybrid cloud, data center, bare metal
**Plain:** Keeping the programs and data on your own machines instead of someone else's.
**Simple:** Growing vegetables in your garden rather than buying them: you decide everything, and the watering is on you.

### infrastructure
**Meaning:** The underlying resources applications run on and depend on: servers, networks, storage, databases, load balancers and similar services. In team talk it usually means everything needed to run the product that isn't the product's own code.
**Usage:** "The code is fine, it's an infrastructure problem: the disk on the database server is full."
**Related:** infrastructure as code (IaC, Terraform), provisioning, data center, DevOps
**Plain:** The machines and services underneath an app that it needs in order to run.
**Simple:** A city's water pipes and power lines: nobody visits for them, but nothing works without them.

### infrastructure as code (IaC, Terraform)
**Meaning:** Describing servers, networks and cloud services in versioned files that a tool applies, instead of clicking through a console. Changes can be reviewed, repeated and rolled out consistently. Terraform is a common tool that shows a plan before changing anything.
**Usage:** "Read the Terraform plan carefully, it wants to replace the database, not update it."
**Related:** configuration drift, GitOps, provisioning, immutable infrastructure
**Plain:** Writing down your server setup in files, so a program can build it the same way every time.
**Simple:** A written recipe instead of cooking from memory: anyone can make the same dish and see what was changed.

### configuration drift
**Meaning:** The gradual difference between how systems are described and how they actually are, caused by manual fixes, partial updates or forgotten changes. It leads to surprises when rebuilding, and is caught by regularly comparing real state with the declared configuration.
**Usage:** "Someone opened a port by hand last month, and that drift disappeared with the next apply."
**Related:** infrastructure as code (IaC, Terraform), immutable infrastructure, GitOps
**Plain:** Servers slowly becoming different from what the documents say they should be.
**Simple:** A seating plan on the wall, while people have quietly swapped desks for months.

### load balancer
**Meaning:** A component that distributes incoming requests or connections across several server instances and stops sending to ones that fail health checks. It enables horizontal scaling and updates without downtime, and may also handle TLS encryption.
**Usage:** "Take that instance out of the load balancer before you debug on it."
**Related:** health check (heartbeat), scalability (horizontal, vertical), replica, reverse proxy
**Plain:** A traffic director that shares visitors among several servers so none gets swamped.
**Simple:** The person at the front of a bank queue sending each customer to whichever counter is free and open.

### cluster (node)
**Meaning:** A group of connected machines managed to work as one system, for capacity or to survive failures. Each member is a node. The cluster software has to track which nodes are healthy and place or replicate work accordingly.
**Usage:** "One node in the cluster died overnight and its jobs moved to the others."
**Related:** replica, leader election, Kubernetes (K8s), distributed system
**Plain:** A team of computers acting like one. Each computer in the team is called a node.
**Simple:** A moving crew shares one job. Each mover is a node, and if one goes home sick, the others carry that share too.

### replica
**Meaning:** An additional running copy of a service or a copy of data, used to share load or to take over when another fails. Service replicas are often interchangeable, while data replicas have to be kept in sync and can lag behind.
**Usage:** "Bump the replicas to three before the sale starts."
**Related:** high availability (HA), load balancer, eventual consistency window (replication lag), failover
**Plain:** A spare or extra copy that can do the same job as the original.
**Simple:** A second key to the house: someone else can get in too, and losing one doesn't lock you out.

### high availability (HA)
**Meaning:** Designing a service so it keeps working when individual parts fail, through redundancy, health checks and automatic failover, and by removing single points of failure. It is often expressed as a target percentage of uptime.
**Usage:** "Two app servers don't make us highly available if they share one database with no standby."
**Related:** replica, failover, single point of failure, disaster recovery (RTO, RPO)
**Plain:** Building a system so that one broken part doesn't take the whole service down.
**Simple:** A hospital has a backup generator, so the lights stay on when the power line fails.

### disaster recovery (RTO, RPO)
**Meaning:** The plan and tools for restoring service after a major loss such as a destroyed region or deleted data. The recovery time objective is how long you may be down, the recovery point objective is how much recent data you may lose.
**Usage:** "Nightly backups mean an RPO of up to a day, is the business fine with that?"
**Related:** backup, high availability (HA), failover
**Plain:** A prepared way to get everything back after something really bad happens. RTO is how fast, RPO is how much recent work can be lost.
**Simple:** Knowing where the copies of your family photos are, and having tried getting them back, before the laptop gets stolen.

### monitoring
**Meaning:** Continuously collecting measurements and states from running systems, showing them and alerting people when something crosses a defined limit or stops responding. Good alerts point to problems users feel and are worth acting on.
**Usage:** "Our monitoring caught the full disk before any customer noticed."
**Related:** observability (logs, metrics, traces), metric, dashboard, health check (heartbeat)
**Plain:** Keeping a constant eye on running software and getting warned when something goes wrong.
**Simple:** A smoke detector: it watches all night so you don't have to, and makes noise only when it matters.

### observability (logs, metrics, traces)
**Meaning:** How well you can understand what a system is doing inside from the data it emits. Logs record events, metrics are numbers over time and traces follow single requests. Good observability lets you investigate problems you didn't predict.
**Usage:** "We know it's slow but not why, we need traces to see where the time goes."
**Related:** monitoring, distributed tracing, metric, structured logging
**Plain:** Having enough clues from running software to work out what is happening inside it. Logs are diary entries, metrics are gauges, traces are routes.
**Simple:** A car with a trip log, dashboard gauges and a route recording gives the mechanic far more than "it makes a noise".

### metric
**Meaning:** A numeric measurement recorded over time, such as request rate, error rate, latency or memory use, often with labels for service or region. Metrics are cheap to store and good for trends and alerts, but don't explain single events.
**Usage:** "Add a metric for failed payments and alert if it jumps."
**Related:** monitoring, dashboard, observability (logs, metrics, traces), latency
**Plain:** A number you keep measuring so you can see how it changes.
**Simple:** Checking your temperature every hour shows a fever building, though not what caused it.

### dashboard
**Meaning:** A screen that gathers the most important metrics and states of a system or business in charts and numbers, so people can see at a glance whether things are normal. It helps most when it answers a specific question instead of showing everything.
**Usage:** "Open the dashboard during the rollout and watch the error rate."
**Related:** metric, monitoring, status page
**Plain:** One page of charts showing how things are going right now.
**Simple:** The panel behind a car's steering wheel: speed and fuel in view, not every sensor the car has.

### distributed tracing
**Meaning:** Following one request across services by passing a shared trace ID along. Each step records a span with its timing and parent, so the whole path can be drawn and the slow or failing part identified.
**Usage:** "The trace shows the checkout spends most of its time waiting on the tax service."
**Related:** observability (logs, metrics, traces), span, correlation ID, OpenTelemetry
**Plain:** Tracking a single request on its trip through many programs, with the time spent at each stop.
**Simple:** A parcel tracking number that shows every depot it passed and where it sat for two days.

### health check (heartbeat)
**Meaning:** A regular signal that shows whether a service works. A health check is usually a request that the platform sends to an endpoint, a heartbeat is a message the service sends out itself. Missing or failed ones can trigger restarts, failover or alerts.
**Usage:** "The health check only says the process is up, it should also tell us when the app can't reach the database."
**Related:** load balancer, monitoring, failover, high availability (HA)
**Plain:** A frequent "are you still there?" so problems are noticed quickly.
**Simple:** A solo hiker texts home every few hours. If the texts stop, someone goes looking.

### downtime
**Meaning:** Any period when a service or part of it cannot be used as intended, whether planned for maintenance or caused by a failure. It is often measured against an availability target and can cost revenue and trust.
**Usage:** "We can do the schema change without downtime if we add the new column first."
**Related:** high availability (HA), maintenance window, status page, zero-downtime deployment
**Plain:** The time when a website or app isn't working.
**Simple:** A shop with its shutters down: whether for repairs or a broken lock, customers can't get in.

### maintenance window
**Meaning:** A pre-announced time slot, usually at low traffic, for changes that may disrupt service, such as upgrades or migrations. It sets expectations for users and gives the team a deadline after which to finish or roll back.
**Usage:** "The migration goes into Sunday's maintenance window, and if it isn't done by four we roll back."
**Related:** downtime, status page, rollback
**Plain:** An agreed time when work is done on a system and it may be unavailable.
**Simple:** Road crews resurface a busy street at night and post the dates in advance.

### status page
**Meaning:** A page that reports whether a service's components are working, lists ongoing incidents and planned maintenance, and posts updates. It is best hosted separately from the service, so it stays up during an outage.
**Usage:** "Put an update on the status page before support gets flooded."
**Related:** downtime, maintenance window, monitoring, incident
**Plain:** A public web page that tells users whether the service is working right now.
**Simple:** The departure board at a station showing which trains run and which are delayed.

### quota
**Meaning:** A fixed limit on how much of a resource an account or project may use, such as number of servers, storage or API calls per day. Hitting it makes requests fail or queue until usage drops, the period resets or the limit is raised.
**Usage:** "New instances won't start because we hit the CPU quota for that region."
**Related:** rate limiting, provisioning, cloud bill shock (egress fees)
**Plain:** The most you're allowed to use of something.
**Simple:** A prepaid phone plan with a set number of gigabytes: once used up, you wait for next month or buy more.

### retry with exponential backoff
**Meaning:** Repeating a failed call with waits that grow, typically doubling each time, plus some random jitter, up to a limit. It gives a struggling service room to recover. Only retry temporary errors, and make sure repeating the action is safe.
**Usage:** "Retry with exponential backoff and jitter, or all clients will come back at the same instant."
**Related:** jitter, idempotency, timeout, rate limiting
**Plain:** If something fails, try again after a short wait, then a longer one, then longer still.
**Simple:** A friend doesn't answer, so you call again after a minute, then after ten, then after an hour.

### fallback
**Meaning:** An alternative used when the preferred option fails or is unavailable, such as showing cached data when a service times out or using a default font. A fallback nobody tests often fails exactly when it is needed.
**Usage:** "If the recommendation service is down, the fallback is just the bestseller list."
**Related:** graceful degradation, failover, cache, timeout
**Plain:** A backup plan the program switches to when the first choice doesn't work.
**Simple:** The card reader is broken, so the shop takes cash.

### provisioning
**Meaning:** Preparing resources so they can be used: creating servers, databases, networks or user accounts and giving them their configuration and access rights. Automating it makes it repeatable, and removing resources again is the matching step that is easily forgotten.
**Usage:** "Provisioning a new test database used to take a week, now it's one command."
**Related:** infrastructure as code (IaC, Terraform), platform engineering (internal developer platform), automation
**Plain:** Setting up a computer, service or account so it's ready for use.
**Simple:** Preparing a new colleague's desk with a laptop, logins and a door key before their first day.

### orchestration
**Meaning:** Automatically coordinating many components or steps so they run in the right order and place, with failures handled. In operations it often means scheduling containers across machines, in workflows it means a central controller calling each step.
**Usage:** "We need orchestration for the import: five steps, and step three must not start before two succeeds."
**Related:** Kubernetes (K8s), workflow, automation, saga pattern (compensating action)
**Plain:** Having one system direct many others so everything happens in the right order.
**Simple:** A conductor cues each section of the orchestra, so the drums don't come in before the violins.

### cron expression
**Meaning:** A compact schedule made of fields, classically minute, hour, day of month, month and day of week, where symbols such as * and */5 mean every value or every fifth. Some systems add a seconds field, and the time zone used matters.
**Usage:** "The cron expression 0 3 * * 1 runs it every Monday at three in the morning, server time."
**Related:** job scheduler (cron job), crontab, time zone
**Plain:** A short code of numbers and stars that tells a computer when to run a task.
**Simple:** Like writing "every Monday at 3:00" in a very compact form that a machine can read.

### multi-tenancy (tenant)
**Meaning:** One running system serving many customer organizations, called tenants, while keeping their data and settings separate. Sharing lowers cost, but every query and cache key must respect the tenant boundary, and one tenant's load shouldn't starve others.
**Usage:** "That report query forgot the tenant ID, which is how one customer could see another's data."
**Related:** SaaS, access control, data isolation, noisy neighbor
**Plain:** Many customers use the same software at once without seeing each other's things. Each customer is a tenant.
**Simple:** An apartment building shares one roof and boiler, but every tenant has their own locked door.

### edge computing
**Meaning:** Running code and processing data near where it is produced or used, such as in network locations close to users or on a local device, instead of one central data center. It cuts delay and traffic but complicates deployment and shared data.
**Usage:** "Do the redirect at the edge, so users far away don't wait for a round trip to our region."
**Related:** CDN, latency, serverless (functions as a service), Internet of Things (IoT)
**Plain:** Doing the computing close to the person or machine that needs it, so answers come faster.
**Simple:** Keeping a first aid kit on each floor instead of one in a clinic across town.

### cloud bill shock (egress fees)
**Meaning:** An unexpectedly high cloud invoice, typically from data transferred out of the provider, called egress, forgotten resources, runaway scaling or logging too much. Budgets, cost alerts, tags and regular cleanup catch it early.
**Usage:** "Serving the videos straight from storage gave us bill shock from egress fees."
**Related:** quota, CDN, monitoring, serverless (functions as a service)
**Plain:** A surprisingly large bill for online computing. Egress fees are charges for data leaving the provider.
**Simple:** A garden hose left running all weekend: you only find out when the water bill arrives.

### distributed system
**Meaning:** A system whose parts run on separate computers and cooperate by sending messages over a network. Messages can be delayed or lost and machines fail independently, so timeouts, retries and consistency have to be designed for.
**Usage:** "The moment we split out the payment service we had a distributed system, with all the partial failures that brings."
**Related:** eventual consistency, leader election, message passing, cluster (node)
**Plain:** Several computers working together so that to the user they seem like one service.
**Simple:** Colleagues in different cities running one project by mail: letters can arrive late, and you can't tell whether someone is busy or gone.

### bare metal
**Meaning:** In hosting, a physical server used directly, without a hypervisor or virtual machines shared with others. It gives predictable performance and full hardware access, but provisioning and replacing machines is slower than with virtual servers.
**Usage:** "The database runs on bare metal because we need the disks to ourselves."
**Related:** virtual machine (VM), hypervisor, on-premises (on-prem, self-hosted)
**Plain:** A real, whole computer used just for your software, with no pretend computers in between.
**Simple:** Renting an entire house instead of a room in a shared one.

### immutable infrastructure
**Meaning:** An approach where running servers or containers are never patched in place. A change means building a new image and replacing the old instances, which prevents drift and makes rolling back as simple as deploying the previous image.
**Usage:** "Don't SSH in and fix it, our infrastructure is immutable, so change the image and redeploy."
**Related:** configuration drift, Docker image (container image), infrastructure as code (IaC, Terraform)
**Plain:** Instead of repairing a running server, you throw it away and start a fresh, corrected one.
**Simple:** Like swapping a burnt-out light bulb for a new one rather than trying to fix the old filament.

### GitOps
**Meaning:** Running operations with a Git repository as the source of truth: it declares the wanted state of infrastructure and applications, and an automated agent keeps the live system matching it. Changes go through commits and reviews, and reverting a commit rolls back.
**Usage:** "With GitOps, if you change the cluster by hand the controller just changes it back."
**Related:** infrastructure as code (IaC, Terraform), configuration drift, CI/CD, Kubernetes (K8s)
**Plain:** You write how things should be set up in a shared, versioned folder, and a program keeps the real servers matching it.
**Simple:** A thermostat holds whatever temperature is written on it. To change the room, you change the setting, not the radiator.

### preview environment (preview deployment)
**Meaning:** A temporary, separate deployment of the application built for one branch or pull request, with its own address, so people can try the change before merging. It is removed afterwards, and it should not use real customer data or secrets.
**Usage:** "The designer checked the new header on the preview deployment, no local setup needed."
**Related:** test environment (sandbox environment), CI/CD, pull request
**Plain:** A throwaway copy of the app that shows one proposed change, so others can click through it first.
**Simple:** A dress rehearsal for one new scene, on its own little stage that is taken down afterwards.

### test environment (sandbox environment)
**Meaning:** A setup separate from production where software can be tried with fake data and test accounts. Some providers offer sandboxes of their services, for example payment systems that move no real money. Differences from production can still hide bugs.
**Usage:** "Use the sandbox keys in the test environment, never the live ones."
**Related:** staging, production, preview environment (preview deployment), test data
**Plain:** A safe practice area where mistakes don't affect real users.
**Simple:** Learning to drive on an empty lot before going onto a busy road.

### works on my machine
**Meaning:** The phrase for code that runs on the author's computer but fails elsewhere, usually because of differences in versions, configuration, data, files or operating system. Pinned dependencies, containers and automated builds on a clean machine reduce it.
**Usage:** "It works on my machine, but CI doesn't have that environment variable set."
**Related:** reproducible build, container, environment variable, dependency pinning
**Plain:** "It runs fine here" said about a program that breaks for everyone else.
**Simple:** A recipe that only works in your oven, because you forgot to mention that yours runs hot.

### reproducible build
**Meaning:** A build that produces bit-for-bit identical output from the same source, dependencies and build instructions, no matter who runs it or when. It lets others verify that a released binary matches its source, and requires removing timestamps, random ordering and unpinned inputs.
**Usage:** "The build isn't reproducible yet, because it writes the current time into the binary."
**Related:** build tool (build system), dependency pinning, checksum, works on my machine
**Plain:** Anyone who builds the program from the same ingredients gets exactly the same file, byte for byte.
**Simple:** Two people photocopy one original and compare. If the copies differ at all, something extra got in.

### build tool (build system)
**Meaning:** Software that turns source code into runnable or shippable output by compiling, linking, bundling, testing and packaging in the right order. It usually tracks dependencies so only changed parts are rebuilt. Make, Gradle and CMake are examples.
**Usage:** "The build tool thinks nothing changed, so delete the cache and build clean."
**Related:** compiler, CI/CD, reproducible build, dependency
**Plain:** A program that does all the steps to turn the written code into something you can actually run.
**Simple:** A coffee machine that grinds, heats and pours in the right order when you press one button.

### monorepo vs polyrepo
**Meaning:** A monorepo keeps many projects or services in one repository, which eases shared changes and consistent tooling but needs smart builds as it grows. A polyrepo gives each its own repository, with clearer ownership but harder coordination across them.
**Usage:** "In the monorepo I can change the API and both clients in one pull request."
**Related:** repository, build tool (build system), CI/CD, microservices
**Plain:** Keeping all your projects' code in one big folder with shared history, or giving each project its own.
**Simple:** One shared family calendar versus a separate calendar for everyone, which you have to compare before planning dinner.

### release candidate (RC)
**Meaning:** A build believed ready to become the final release, handed out for last testing. If no serious problem appears, it ships as it is. If one does, it gets fixed and a new candidate follows.
**Usage:** "RC2 fixes the crash on startup, and only blockers go in from here."
**Related:** general availability (GA), regression testing, patch (bug fix release)
**Plain:** An almost final version that will be released unless testing turns up something bad.
**Simple:** The last proofread printout of a book: if nobody finds a serious mistake, exactly that goes to print.

### general availability (GA)
**Meaning:** The stage where a product or feature is released for everyone to use in production, normally with the provider's regular support and terms. It follows earlier stages such as alpha, beta or preview, which can still change.
**Usage:** "The feature is still in preview, don't build billing on it before GA."
**Related:** release candidate (RC), beta, feature flag
**Plain:** The moment something is officially finished and open to all. GA stands for general availability.
**Simple:** A restaurant after its trial evenings, now open to anyone who walks in.

### breaking change
**Meaning:** A change that can make existing users' code, data or setup stop working, such as removing a field, renaming a function or changing a default. It calls for a clear notice, a migration path and, under semantic versioning, a new major version.
**Usage:** "Renaming that response field is a breaking change, add the new one and deprecate the old."
**Related:** backward compatibility (forward compatibility), semantic versioning, deprecation
**Plain:** An update that forces others to change their own things, or they stop working.
**Simple:** Changing the lock on the office door: everyone's old key suddenly fails.

### backward compatibility (forward compatibility)
**Meaning:** Backward compatibility means a newer version still works with data, files or callers made for an older one. Forward compatibility means an older version copes with input from a newer one, typically by ignoring what it doesn't know.
**Usage:** "Keep the API backward compatible, because old app versions will be around for months."
**Related:** breaking change, API versioning, deprecation
**Plain:** New versions still understand old stuff, and sometimes old versions can cope with new stuff.
**Simple:** A new games console that plays your old discs is backward compatible.

### patch (bug fix release)
**Meaning:** A small update that fixes bugs or security holes without adding features. In semantic versioning it raises the third number. The word also means a file of line changes that can be applied to source code.
**Usage:** "We'll ship the fix as a patch today and keep the new export for the next minor release."
**Related:** semantic versioning, hotfix, release candidate (RC), diff
**Plain:** A small update that repairs something that was broken.
**Simple:** Sewing up a hole in a jacket: the same jacket, just without the hole.

### kill switch
**Meaning:** A control that turns off a feature, integration or whole process immediately, usually through configuration without a new deployment. It limits damage when something misbehaves, and it should be simple, access controlled and tested.
**Usage:** "Hit the kill switch on the new payment flow and we'll debug afterwards."
**Related:** feature flag, rollback, fallback, circuit breaker
**Plain:** An off button for a part of the software that can be pressed quickly when something goes wrong.
**Simple:** The red emergency stop on an escalator: one press and it halts, before anyone figures out why.

### secrets in CI (pipeline variables)
**Meaning:** Passwords, tokens and keys that a build or deploy pipeline needs, stored in the CI system's encrypted secret settings and injected at run time instead of committed to the repository. Limit their scope, keep them from untrusted pull requests and remember log masking can be bypassed.
**Usage:** "Don't echo the token to debug it, put it in the pipeline variables and rotate it if it ever shows up in a log."
**Related:** CI/CD, deploy key and service account, secrets manager, key rotation
**Plain:** The private passwords an automatic build process needs, kept in a protected place instead of in the code. CI means continuous integration.
**Simple:** A cleaner gets the alarm code from a locked key box, not from a note taped to the front door.

### deploy key and service account
**Meaning:** Identities for software instead of people. A deploy key is an SSH key that grants access to a single repository. A service account is a non-human account with its own permissions, used by programs and pipelines. Both need minimal rights and rotation.
**Usage:** "Give the pipeline its own service account, so nothing breaks when someone leaves the team."
**Related:** secrets in CI (pipeline variables), least privilege, SSH key, key rotation
**Plain:** A login made for a machine or program, so it doesn't borrow a person's.
**Simple:** A delivery locker code made for the courier, which opens one locker and not your front door.

### automation
**Meaning:** Having software carry out repeatable work, such as testing, deploying, provisioning or sending reminders, without manual steps. It saves time and reduces slips, but a wrong rule gets applied just as faithfully, so failures should be visible.
**Usage:** "We've done this release checklist by hand ten times, time for some automation."
**Related:** CI/CD, script, DevOps, human in the loop (HITL)
**Plain:** Letting a computer do a routine job so people don't have to repeat it.
**Simple:** A timer that waters the plants every morning, whether you remember or not, and also in the rain unless you told it otherwise.
