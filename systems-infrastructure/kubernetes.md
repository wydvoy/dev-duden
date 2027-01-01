# Kubernetes

### Pod
**Meaning:** The smallest deployable unit: a group of containers sharing a network namespace and volumes, with one IP address. Pods are replaced, not patched in place.
**Usage:** "Containers in the same pod reach each other on localhost; between pods you need a Service."
**Related:** pod sandbox, sidecar, emptyDir, workload controller
**Plain:** The smallest unit Kubernetes runs: one or more containers sharing a network address and storage. To change a pod, Kubernetes replaces it rather than editing it.
**Simple:** Roommates sharing one apartment and address. When the lease changes, everyone moves to a new apartment instead of remodeling.

### Pod sandbox
**Meaning:** The pause container holding the pod's namespaces and network before app containers join it. Its lifetime defines the pod's network identity.
**Usage:** "The sandbox was recreated, so the pod got a new IP despite the app containers not changing."
**Related:** pause container, CRI, network namespace, pod IP
**Plain:** A tiny placeholder container that holds a pod's shared network and settings before the app containers join. The pod keeps the same network identity for as long as this placeholder lives.
**Simple:** A reserved restaurant table with a name card. Diners come and go, but the table stays booked until the card is removed.

### Pause container
**Meaning:** The minimal container that owns pod namespaces and reaps zombies, so the network survives even when all app containers restart.
**Usage:** "The pause container crashed and the whole pod network had to be rebuilt."
**Related:** pod sandbox, CRI, PID reaping, pod IP
**Plain:** A minimal container that owns a pod's shared settings and cleans up finished processes. Because it stays running, the pod keeps its network even when every app container restarts.
**Simple:** The house keeps its address and phone line even when every resident moves out for a day and comes back.

### Deployment
**Meaning:** A controller managing stateless replicas behind a ReplicaSet, providing declarative desired state and rolling updates.
**Usage:** "We changed the image on the Deployment and let the rollout surge two pods at a time."
**Related:** ReplicaSet, rolling update, revision, kubectl rollout
**Plain:** A Kubernetes manager for identical, stateless copies of an app. You describe how many you want and which version, and it gradually swaps old copies for new ones.
**Simple:** A shop manager keeps five cashiers on duty and, when new uniforms arrive, swaps one cashier at a time so the line never stops.

### ReplicaSet
**Meaning:** Keeps a desired count of identical pods matching a label selector alive, creating and deleting as needed.
**Usage:** "The old ReplicaSet is scaled to zero by the Deployment but stays for rollback history."
**Related:** Deployment, desired state, selector, revision history
**Plain:** Keeps a chosen number of identical pods running, picking them by their labels. It starts new ones or removes extras to match the number.
**Simple:** A coach always keeps eleven players on the field; when one leaves, another steps in.

### StatefulSet
**Meaning:** A workload controller giving pods stable ordinal names, stable network identity and stable volumes, with ordered creation and deletion.
**Usage:** "The database runs as a StatefulSet so pod-0 keeps its volume and DNS name across restarts."
**Related:** headless Service, PVC template, ordinal, stable network identity
**Plain:** A Kubernetes manager for pods that need lasting identities: each gets a fixed numbered name, a stable network address and its own storage. Pods are created and removed in order.
**Simple:** Numbered lockers: locker 1 always belongs to the first student, and keeps their stuff even if they leave and return.

### DaemonSet
**Meaning:** Ensures one pod replica runs on every node matching the selector, typically for agents such as log shippers and CNI plugins.
**Usage:** "The node exporter is a DaemonSet, so every new node reports automatically."
**Related:** node selector, toleration, agent daemon, per-node pod
**Plain:** Makes sure one copy of a pod runs on every matching machine in the cluster, usually for helper programs like log collectors or network plugins.
**Simple:** Every floor of an office building gets exactly one fire extinguisher, and a new floor gets one too.

### Job
**Meaning:** Runs pods to completion and tracks a required number of successes, retrying failed pods until then.
**Usage:** "Migrations run as a Job before the Deployment starts serving."
**Related:** CronJob, backoffLimit, completions, parallelism
**Plain:** Runs pods until a set number of them finish successfully, retrying the ones that fail until then.
**Simple:** A teacher needs ten finished quizzes. If a student's quiz is spoiled, a new one is handed out until ten are done.

### CronJob
**Meaning:** Creates Jobs on a cron schedule with configurable concurrency, history and missed-run handling.
**Usage:** "The nightly CronJob has concurrencyPolicy Forbid so runs cannot overlap."
**Related:** Job, schedule, startingDeadlineSeconds, history limits
**Plain:** Starts Jobs on a repeating schedule. Settings control whether runs may overlap, how many past runs are kept, and what happens to runs that were missed.
**Simple:** A dishwasher set to start every night at midnight, with a rule not to start if last night's load is still running.

### Service
**Meaning:** A stable virtual IP and DNS name fronting a dynamic set of pods selected by labels, with kube-proxy or an eBPF data path forwarding to endpoints.
**Usage:** "Clients call the Service, never pod IPs, because pods come and go constantly."
**Related:** EndpointSlice, ClusterIP, selector, kube-proxy
**Plain:** A fixed address and name in front of a changing group of pods, chosen by labels. Traffic sent to that address is forwarded to one of the pods.
**Simple:** A pizza shop has one phone number, but whichever cook is free takes the order, even as staff change.

### ClusterIP
**Meaning:** The default Service type giving a virtual IP reachable only inside the cluster, load balanced across ready endpoints.
**Usage:** "Internal services stay ClusterIP; only the edge Service is NodePort."
**Related:** Service, virtual IP, NodePort, headless Service
**Plain:** The default kind of Service: an address reachable only from inside the cluster, spreading traffic across the ready pods behind it.
**Simple:** An office's internal phone extension works only from desks inside the building, and rings whichever helper is free.

### Headless Service
**Meaning:** A Service with no cluster IP; DNS returns individual pod IPs so clients or peers discover each other directly. Used with StatefulSets.
**Usage:** "The headless Service returns each replica's IP so the clients can do consistent hashing."
**Related:** StatefulSet, DNS, pod identity, service discovery
**Plain:** A Service without its own shared address; looking up its name returns each pod's own address, so pods and clients can find each other directly. It's used with StatefulSets.
**Simple:** Instead of a front desk number, the directory lists every team member's personal phone so you call exactly who you need.

### NodePort
**Meaning:** A Service type exposing the same port on every node's IP, usually as a base for external load balancers. Opening it exposes all nodes to that traffic.
**Usage:** "NodePort was the quick hack until the cloud load balancer integration was installed."
**Related:** LoadBalancer, kube-proxy, externalTrafficPolicy, edge
**Plain:** A kind of Service that opens the same port number on every machine in the cluster, often as a base for an outside load balancer. That opens every machine to that traffic.
**Simple:** Every shop in a mall opens door 7 for deliveries, so a truck can use door 7 at any shop.

### LoadBalancer Service
**Meaning:** A Service type that provisions a cloud load balancer and wires it to backend endpoints, abstracting per-cloud differences.
**Usage:** "The LoadBalancer annotation picked the internal address type instead of a public one."
**Related:** cloud controller manager, ingress, NodePort, external IP
**Plain:** A kind of Service that asks the cloud provider for a traffic-spreading machine (a load balancer) and connects it to the pods, hiding each cloud's differences.
**Simple:** You ask the venue for a ticket desk, and whichever venue it is, a desk appears and sends people to open doors.

### EndpointSlice
**Meaning:** The per-Service object holding actual ready pod addresses, split into slices to scale endpoint updates. Control-plane agreement with the Service decides whether traffic flows.
**Usage:** "The Service selector matched no pods, so the EndpointSlice was empty and DNS still resolved."
**Related:** Service, readiness gate, kube-proxy, selector
**Plain:** An object listing the real addresses of a Service's ready pods, split into smaller pieces so updates stay fast. Traffic only flows to addresses this list and the Service agree on.
**Simple:** A pizza shop's board of cooks on shift, split into small cards so swapping one name doesn't mean rewriting the whole board.

### Ingress
**Meaning:** A declarative L7 HTTP routing object mapping hosts and paths to Services. An ingress controller implements it; the object alone does nothing.
**Usage:** "Ingress routes the host and path; TLS termination happens on the controller."
**Related:** ingress controller, TLS termination, Gateway API, host rule
**Plain:** A Kubernetes rule list that sends web requests to Services based on the website name and page path. A separate ingress controller must carry out the rules; the list alone does nothing.
**Simple:** A mall directory says "shoes, floor 2", but you still need the escalator to actually get there.

### Ingress controller
**Meaning:** The proxy that watches Ingress objects and configures itself to route the traffic, such as Traefik, HAProxy or a cloud load balancer controller. The widely used community ingress-nginx controller was retired in March 2026, and new setups often choose the Gateway API.
**Usage:** "The annotation only worked after we realised it was the other ingress class controller."
**Related:** Ingress, Gateway API, Ingress NGINX retirement, HAProxy
**Plain:** The traffic-forwarding program that watches Ingress rules and sets itself up to follow them. The most common one is no longer maintained, so many teams are switching.
**Simple:** A mall guide reads the posted directory and walks each shopper to the right store.

### Gateway API
**Meaning:** The newer role-oriented successor to Ingress, with GatewayClass, Gateway and HTTPRoute objects separating infrastructure, gateway and route ownership.
**Usage:** "We migrated the shared load balancer to a Gateway and delegated HTTPRoutes to each team."
**Related:** Ingress, HTTPRoute, GatewayClass, controller
**Plain:** The newer replacement for Ingress, split into separate objects so different people own the gateway type, the gateway itself, and the routing rules.
**Simple:** At an airport, the authority builds terminals, airlines run gates, and staff decide which flight boards where.

### Controller / reconciliation loop
**Meaning:** A control loop reading actual state and driving it toward the desired spec until they match. A Deployment, a CNI plugin and an operator all work this way.
**Usage:** "Deleting a pod does nothing permanently because the controller recreates it from the spec."
**Related:** desired state, watch, operator, informer
**Plain:** A loop that keeps checking what is actually running and makes changes until it matches what was requested. Deployments, network plugins and operators all work this way.
**Simple:** A thermostat keeps checking the room temperature and turns heating on or off until it matches the setting.

### API server (kube-apiserver)
**Meaning:** The front door and only component writing to etcd. It authenticates, authorizes, validates and admits every request.
**Usage:** "Every kubectl call is a request to the API server, which is why its latency is the control plane's latency."
**Related:** etcd, admission controller, RBAC, watch cache
**Plain:** The front door of a Kubernetes cluster and the only part that writes to its central database. It checks who is asking, whether they're allowed, and whether every request is valid.
**Simple:** A bank teller checks your ID and permission before any change is written into the bank's ledger; nobody else touches the ledger.

### etcd
**Meaning:** The strongly consistent distributed key-value store holding all cluster state. Its latency and disk health set control plane write latency.
**Usage:** "Disk fsync latency on etcd showed up as slow pod scheduling across the whole cluster."
**Related:** raft, quorum, compaction, defrag
**Plain:** A database spread across several machines that stores every setting and status for the whole cluster (group of machines), and all copies always agree. If its disk is slow, every change to the cluster becomes slow.
**Simple:** A team keeps one shared notebook of who does what. If the notebook's owner writes slowly, every new job waits to be written down.

### Raft / quorum
**Meaning:** The consensus algorithm by which etcd replicas agree on writes, requiring a strict majority (quorum) to commit. Lose quorum and the control plane is read-only.
**Usage:** "Two of three etcd members went down, so we lost quorum and no writes committed."
**Related:** etcd, leader election, majority, split brain
**Plain:** A method the copies of the cluster's database use to agree on each change. More than half of them must agree before a change is saved; without that majority, nothing new can be written.
**Simple:** Three friends vote on pizza toppings. Two of them leave, so the one left can read the menu but cannot place an order alone.

### kube-scheduler
**Meaning:** Assigns pending pods to feasible nodes by filtering on resources, taints and affinity, then scoring candidates. It never kills running pods.
**Usage:** "The pod stayed Pending because the scheduler's memory filter excluded every node."
**Related:** placement, taints, affinity, resource requests
**Plain:** The part that picks a machine for each waiting app copy: it rules out machines lacking room or not allowed, then ranks the rest. It never stops apps already running.
**Simple:** A host seats arriving guests, skipping full tables and reserved ones, then picks the best remaining table. Seated guests stay put.

### kubelet
**Meaning:** The per-node agent applying pod specs via the CRI and reporting status. It also enforces eviction under node resource pressure.
**Usage:** "The kubelet evicted the pod for ephemeral-storage pressure, not memory."
**Related:** CRI, eviction, node pressure, health probe
**Plain:** A helper on each machine that starts the app copies it is told to run and reports how they are doing. When the machine runs short of space or memory, it removes some copies.
**Simple:** A shift manager at one store opens the stations on today's list and calls head office. When the storeroom overflows, they close a station.

### Controller manager
**Meaning:** The daemon running the built-in controllers such as Deployment, Node, Job and service account token controllers. Leader-elected for high availability.
**Usage:** "The node status was stuck because the controller manager could not finish leader election."
**Related:** reconciliation loop, leader election, cloud controller manager
**Plain:** A background program running the built-in helpers that keep the cluster matching what you asked for, like the right number of app copies. Several copies exist, but only one elected leader acts at a time.
**Simple:** Three backup managers stand by, but only the one picked as leader gives orders, checking every shelf stays stocked as planned.

### Cloud controller manager
**Meaning:** The out-of-tree controller integrating Kubernetes with a cloud's load balancers, node lifecycle and routes.
**Usage:** "LoadBalancer Services stayed pending until the cloud controller manager got the right IAM permissions."
**Related:** Service LoadBalancer, node lifecycle, cloud provider integration
**Plain:** A separate program that connects the cluster to a cloud provider, creating traffic-sharing entry points, tracking when cloud machines appear or vanish, and setting network paths.
**Simple:** You ask for a front door to your shop, and a go-between phones the building company to actually install it.

### kube-proxy
**Meaning:** The component on each node that forwards traffic for Service addresses to the right pods by programming iptables or nftables rules. The IPVS mode is deprecated, and some network plugins replace kube-proxy with eBPF.
**Usage:** "Service traffic was dropped because kube-proxy hadn't programmed the new endpoints."
**Related:** ClusterIP, nftables, iptables, netfilter / conntrack
**Plain:** A helper on each machine that writes forwarding rules so traffic sent to a service's single shared address reaches one of the app copies behind it. Large clusters often swap it for a faster method.
**Simple:** A receptionist answers one main phone number and passes each call to whichever team member is currently at a desk.

### CNI (Container Network Interface)
**Meaning:** The plugin spec for pod networking, assigning pod IPs and wiring them to the cluster network. Each CNI has its own policy and encapsulation choices.
**Usage:** "Pod-to-pod traffic failed after upgrade because the CNI dropped support for old IPAM state."
**Related:** pod network, CNI plugin, IPAM, NetworkPolicy
**Plain:** A standard way for networking add-ons to give each app copy an address and connect it to the cluster's network. Each add-on makes its own choices about rules and how traffic is wrapped.
**Simple:** New tenants move into an apartment block, and the building's chosen phone company gives each one a number and plugs in their line.

### NetworkPolicy
**Meaning:** Namespaced firewall rules for pods selecting ingress and egress allowed peers, ports and protocols. Without a supporting CNI they have no effect.
**Usage:** "We default-deny all ingress and list which Services may reach the database."
**Related:** CNI, default deny, ingress egress, pod selector
**Plain:** Rules, set per project area, saying which other app copies may send traffic to or receive traffic from an app copy, on which ports. They only work if the cluster's network add-on supports them.
**Simple:** A guest list at a party door says only the band and caterers may enter the back room. Without a bouncer, the list does nothing.

### ServiceAccount
**Meaning:** The pod's identity for API server authentication, with a projected token as credential and RBAC roles attached.
**Usage:** "The pod could not list pods because its ServiceAccount lacked a RoleBinding to the namespace role."
**Related:** RBAC, projected token, bound service account token, role
**Plain:** An identity given to an app copy so it can prove who it is when talking to the cluster's control center. It carries a pass, and attached roles decide what it may do.
**Simple:** A delivery robot wears a staff badge. The front desk scans it and lets it into the mailroom, but not the office.

### RBAC (Role-Based Access Control)
**Meaning:** Authorization model where Roles or ClusterRoles grant verbs on resources and RoleBindings attach them to users, groups or ServiceAccounts.
**Usage:** "The service account had get but not list, which is why the watch failed."
**Related:** Role, ClusterRole, RoleBinding, authorization mode
**Plain:** A permission system where roles list allowed actions, like read or delete, on certain things, and bindings hand those roles to people, groups or app identities.
**Simple:** A library card labeled "reader" lets you borrow books; a "librarian" card also lets you remove them. The desk hands out cards.

### Role vs ClusterRole
**Meaning:** A Role grants permissions within one namespace; a ClusterRole applies cluster-wide, including to non-namespaced resources.
**Usage:** "Node status updates required a ClusterRole because nodes are cluster-scoped."
**Related:** RoleBinding, namespace scope, RBAC, ClusterRoleBinding
**Plain:** A Role gives permissions inside one project area of the cluster. A ClusterRole gives permissions across the whole cluster, including things that belong to no single area.
**Simple:** One key opens only your own apartment. A building manager's key opens every apartment plus the shared boiler room.

### Admission controller
**Meaning:** API server plugin intercepting requests after authentication to validate or mutate them. Enforces policy, defaults and resource quotas.
**Usage:** "The admission webhook mutated the pod and injected the sidecar."
**Related:** mutating webhook, validating webhook, Pod Security Standards, policy engine
**Plain:** A checkpoint in the cluster's control center that inspects each request after the requester is identified. It can reject the request or change it, applying rules, defaults and usage caps.
**Simple:** At a coat check, an attendant refuses umbrellas and pins a numbered tag on every coat before it goes on the rack.

### Validating admission webhook
**Meaning:** Calls an external service to accept or reject an API request. A dead webhook blocks all writes to the namespaced resources it covers.
**Usage:** "Deployments failed because the policy webhook's Service had no ready endpoints."
**Related:** admission controller, failurePolicy, mutating webhook, timeout
**Plain:** The cluster asks an outside service whether to accept or reject each change request. If that service is down, every change of the kinds it checks gets blocked.
**Simple:** A shop must phone the bank to approve each card payment. When the bank line is dead, no sale goes through.

### Mutating admission webhook
**Meaning:** Modifies incoming objects before persistence, injecting fields such as sidecars, labels and resource defaults.
**Usage:** "The mutating webhook rewrites images to point at the internal mirror."
**Related:** admission controller, sidecar injection, reinvocation policy
**Plain:** An outside service that edits each new object before it is saved, adding things like a helper container, labels or default sizes.
**Simple:** Every letter passes through a mailroom that stamps the return address and adds a flyer before it is sealed.

### Pod Security Standards (baseline, restricted)
**Meaning:** Built-in admission policies enforcing pod security levels from privileged to restricted without a third-party policy engine.
**Usage:** "Enforcement at restricted rejected our pod because it did not set runAsNonRoot."
**Related:** admission control, securityContext, seccompProfile, policy
**Plain:** Built-in safety levels, from fully open to strict, that the cluster checks app copies against before allowing them, with no extra add-on needed.
**Simple:** A pool has shallow, middle and deep zones. In the strictest zone, anyone without a life jacket is turned away at the gate.

### CRD (CustomResourceDefinition)
**Meaning:** Extends the API server with a new resource kind, giving it storage, schema validation and optionally versions and conversion. Operators are built on it.
**Usage:** "The CRD schema rejected our spec because a required field changed between versions."
**Related:** custom resource, operator, conversion webhook, structural schema
**Plain:** A way to teach the cluster's control center a new kind of object, which it then stores, checks for the right shape and can keep in several versions. Automated managers are built on this.
**Simple:** A game lets you add a new card type with its own rules, and the game then saves and checks those cards like built-in ones.

### Custom resource (CR)
**Meaning:** An instance of a CRD-managed kind stored in etcd and reconciled by an operator like any built-in resource.
**Usage:** "The custom resource flipped to Degraded after the controller reconciled it."
**Related:** CRD, reconciliation loop, status subresource, desired state
**Plain:** One object of a newly added kind. The cluster stores it like built-in objects, and a matching program keeps adjusting the real world to match it.
**Simple:** You fill in a custom "Pet Care" order form; the shop files it and a caretaker keeps the pet fed as written.

### Operator pattern
**Meaning:** Encoding domain operational knowledge in a controller that watches custom resources and performs workflows such as upgrades, backups and failover.
**Usage:** "The database operator manages failover automatically instead of a runbook."
**Related:** CRD, controller, reconcile, Helm chart
**Plain:** Packing an expert's know-how for running some software into a program that watches custom objects and carries out tasks like upgrades, backups and switching to a spare.
**Simple:** A smart greenhouse watches the plant settings you chose and waters, shades and swaps pots itself, the way a gardener would.

### Helm
**Meaning:** The package manager for Kubernetes, templating manifests into releases and tracking them with helm history for upgrade and rollback.
**Usage:** "Never edit rendered objects directly; change the values and upgrade the release."
**Related:** Helm chart, values, release, rollback
**Plain:** A tool that installs apps onto a cluster from fill-in-the-blanks templates. It records each installed version so you can upgrade or step back to an earlier one.
**Simple:** An app store installs a game, keeps a list of each update, and lets you go back to last week's version.

### Helm chart
**Meaning:** A template package of manifests with values files and defaults, versioned independently of application images.
**Usage:** "We bumped the chart version because only the template changed, not the app."
**Related:** values, release, umbrella chart, dependency
**Plain:** A package of fill-in-the-blanks templates describing how to run an app, plus default settings. It has its own version number, separate from the app's.
**Simple:** A cake recipe card with blanks for flavor and size. The card gets reprinted with fixes even when the cake stays the same.

### Helm values
**Meaning:** Parameters injected into chart templates, merged from chart defaults and override files. They control replicas, resources, images and features.
**Usage:** "The values file sets replicas to 3 but the PDB still allowed only one unavailable pod."
**Related:** Helm chart, override, template, release
**Plain:** Settings poured into a package's templates, combining its built-in defaults with any files you supply. They decide things like how many copies run and which features are on.
**Simple:** A pizza order form starts with medium and cheese checked; you change it to large with extra mushrooms.

### Kustomize
**Meaning:** A template-free configuration tool applying bases, overlays, patches and generators to raw manifests.
**Usage:** "The production overlay patches replica counts and image tags without touching the base."
**Related:** overlay, patch, Helm, GitOps
**Plain:** A tool that changes plain setup files by layering patches on a shared base, with no fill-in-the-blanks templates.
**Simple:** You keep one plain lemonade recipe and a sticky note saying "add extra sugar for the party," applied without rewriting the recipe.

### Taint
**Meaning:** A node attribute repelling pods unless they tolerate it, in effects NoSchedule, PreferNoSchedule or NoExecute. NoExecute also evicts running pods.
**Usage:** "We tainted the node for maintenance and it evicted pods that had no toleration."
**Related:** toleration, cordon, drain, node affinity
**Plain:** A mark on a machine that keeps app copies away unless they are allowed to tolerate it. It can forbid, discourage, or also remove copies already running there.
**Simple:** A "Wet Paint" sign on a bench keeps people off. A stronger sign also asks anyone already sitting to leave.

### Toleration
**Meaning:** A pod permission to schedule onto tainted nodes. It does not attract pods; affinity does that.
**Usage:** "The agent needs a toleration for the control-plane taint or it never lands on masters."
**Related:** taint, DaemonSet, scheduling, nodeSelector
**Plain:** A permission on an app copy letting it be placed on machines with a matching keep-away mark. It only allows placement; it does not pull the copy there.
**Simple:** A hard hat lets you enter a construction zone, but nobody sends you there just because you wear one.

### Node affinity
**Meaning:** Rules attracting pods to nodes by labels, either required or preferred. Required rules are scheduling constraints; preferred rules are soft preferences.
**Usage:** "Required node affinity meant no fallback, so capacity in another zone was never used."
**Related:** nodeSelector, taints and tolerations, pod affinity, topology spread
**Plain:** Rules that draw app copies toward machines with certain labels. Required rules must be met for placement; preferred rules are only wishes.
**Simple:** You must sit in a non-smoking section, and you'd like a window seat if one is free.

### Pod anti-affinity
**Meaning:** Scheduling rule spreading replicas apart across nodes or topology domains so one failure does not take the whole Service.
**Usage:** "Anti-affinity across zones kept replicas out of the same failure domain."
**Related:** topology spread constraints, required anti-affinity, failure domain
**Plain:** A placement rule that keeps copies of the same app apart, on different machines or zones, so one failure cannot take them all down.
**Simple:** A family flies on two different planes so one delayed flight doesn't strand everyone.

### Topology spread constraints
**Meaning:** Declarative balancing of matching pods across domains such as zones, with a max skew and behaviour when nodes cannot be scheduled.
**Usage:** "maxSkew 1 stopped all three replicas from landing in the same zone."
**Related:** anti-affinity, maxSkew, whenUnsatisfiable, zone
**Plain:** Rules that balance copies of an app across areas like data center zones, setting how uneven the count may get and what to do when a copy can't be placed evenly.
**Simple:** Nine kids split into three teams, and no team may have more than one extra player.

### HPA (Horizontal Pod Autoscaler)
**Meaning:** Scales pod replica counts from observed metrics such as CPU utilisation against requests or custom metrics. Reacts to a metric, not to scheduling capacity.
**Usage:** "The HPA was at max replicas while the queue kept growing because CPU was not the bottleneck."
**Related:** metrics server, custom metrics, scale target, replica count
**Plain:** Automatically raises or lowers the number of app copies based on a measured number, like how busy the processors are. It follows that measurement, not whether there is room for more copies.
**Simple:** A café opens more checkout lanes when lines get long, whether or not there are cashiers free to staff them.

### VPA (Vertical Pod Autoscaler)
**Meaning:** Recommends or applies CPU and memory requests per container based on real usage. Depending on the mode, it resizes pods in place where the cluster supports it, or restarts them. It reacts too slowly for sudden spikes.
**Usage:** "VPA recommendations showed our memory requests were three times real usage."
**Related:** resource requests, in-place pod resize, OOMKilled, rightsizing
**Plain:** Suggests or sets how much processor and memory each container should reserve. It can often do so while the app runs, but sometimes has to restart it, and it is slow to react to sudden spikes.
**Simple:** A tailor adjusts your jacket to fit, often while you wear it, but sometimes you have to take it off.

### Cluster Autoscaler
**Meaning:** Adds or removes nodes based on unschedulable pods and node utilisation, scaling the capacity the HPA depends on.
**Usage:** "HPA wanted more pods but the cluster autoscaler could not add nodes because the instance quota was hit."
**Related:** node group, scale-down, HPA, service quota
**Plain:** Adds machines when some app copies can't find room, and removes machines that sit mostly idle, changing the space that copy-adding relies on.
**Simple:** A restaurant sets up extra tables when guests are left standing, and folds away tables nobody uses.

### Metrics server
**Meaning:** The cluster component aggregating per-pod and per-node CPU and memory metrics for the resource metrics API.
**Usage:** "kubectl top failed because the metrics server could not reach kubelet on the node."
**Related:** HPA, resource metrics API, kubelet stats, custom metrics
**Plain:** A cluster part that gathers how much processor and memory each app copy and machine is using, and offers those numbers to other tools.
**Simple:** A building meter reader walks every floor and posts each apartment's power use on one board in the lobby.

### Resource requests
**Meaning:** Declared CPU and memory a container needs, used by the scheduler for placement and by the kubelet for eviction ordering.
**Usage:** "Requests set to nothing let the pod schedule anywhere and then starve a node."
**Related:** limits, QoS class, overcommit, scheduler
**Plain:** The processor and memory a container says it needs. The placement part uses this to find a machine with room, and the machine's helper uses it to decide removal order.
**Simple:** You book a table for four; the host seats you where four fit, and parties who booked less leave first when crowded.

### Resource limits
**Meaning:** Hard ceilings enforced locally by the runtime: CPU throttling and memory OOM kills. Limits do not affect scheduling placement.
**Usage:** "Low CPU limits made the app throttle even though the node was idle."
**Related:** CFS throttling, OOMKilled, requests, Burstable QoS
**Plain:** Hard caps on processor and memory for a container, enforced on its machine: it is slowed when over the processor cap and killed when over the memory cap. Caps don't affect where it's placed.
**Simple:** A phone plan's data cap slows your video when you hit it, but never changes which store you bought the phone from.

### QoS class (Guaranteed, Burstable, BestEffort)
**Meaning:** A classification from requests and limits that decides eviction priority under node memory pressure. BestEffort is evicted first.
**Usage:** "Burstable pods with no memory request were evicted before the Guaranteed ones."
**Related:** requests, limits, eviction, node pressure
**Plain:** A ranking worked out from a container's reserved and capped amounts. When a machine runs low on memory, it decides who is removed first; those who reserved nothing go first.
**Simple:** On an overbooked flight, standby passengers are bumped first, then flexible tickets, and passengers with confirmed seats last.

### Liveness probe
**Meaning:** Health check that restarts the container when it fails repeatedly. Used for deadlocks, not for dependency failures.
**Usage:** "The liveness probe hit a downstream call, so one slow dependency restarted every pod."
**Related:** readiness probe, startup probe, restart, failureThreshold
**Plain:** A repeated health check that restarts a container after it keeps failing. It is for a frozen app, not for problems with other services it depends on.
**Simple:** A babysitter pokes a stuck toy robot; after several tries with no response, they switch it off and on.

### Readiness probe
**Meaning:** Health check controlling endpoint membership: failing pods stop receiving Service traffic without being restarted.
**Usage:** "Traffic hit pods before readiness passed and users saw failures at every rollout."
**Related:** EndpointSlice, liveness probe, termination grace period
**Plain:** A health check that decides whether an app copy receives traffic. Copies that fail it stop getting visitors but are not restarted.
**Simple:** A cashier flips their sign to "Closed" while restocking; shoppers go to other lanes, and the cashier stays at work.

### Startup probe
**Meaning:** A health check giving slow-starting containers time before liveness and readiness apply, preventing restart loops during boot.
**Usage:** "Without a startup probe the liveness checks killed the app before cache warm-up finished."
**Related:** liveness probe, initialDelaySeconds, failureThreshold
**Plain:** A health check that gives slow-starting containers time to finish booting before the other health checks begin, so they aren't restarted in an endless loop.
**Simple:** A coach lets a new player warm up fully before timing their laps, instead of benching them for being slow on minute one.

### Graceful termination
**Meaning:** On deletion a pod gets SIGTERM and a grace period, then SIGKILL. Endpoints removal is asynchronous, so traffic can continue briefly.
**Usage:** "The app needs a preStop sleep because endpoints removal lags behind pod shutdown."
**Related:** preStop hook, terminationGracePeriodSeconds, SIGTERM, readiness
**Plain:** When an app copy is deleted, it gets a polite stop signal and some time to finish, then a forced stop. Traffic may still arrive briefly, since its removal from routing happens separately.
**Simple:** A shop announces closing time, lets shoppers finish paying, then locks up. A few late customers still wander in before the sign changes.

### PDB (PodDisruptionBudget)
**Meaning:** Declares how many voluntary disruptions a workload tolerates, blocking drains or upgrades that would breach the budget.
**Usage:** "Node drains were blocked because the PDB allowed zero unavailable while a pod was unhealthy."
**Related:** voluntary disruption, drain, availability, eviction API
**Plain:** A rule saying how many copies of an app may be taken down at once for planned work. Maintenance that would take down more than that is blocked.
**Simple:** A hospital says at least two nurses must stay on the floor, so a third can't leave for training if only two are working.

### Node cordon
**Meaning:** Marks a node unschedulable while leaving running pods in place. The safe first step before maintenance.
**Usage:** "Cordon first, then drain; skipping cordon lets new pods land mid-drain."
**Related:** drain, scheduling, taint, unschedulable
**Plain:** Marks a machine so no new app copies are placed on it, while copies already there keep running. The safe first step before maintenance.
**Simple:** A restaurant stops seating new guests at one table but lets the diners already there finish their meal.

### Node drain
**Meaning:** Evicts pods from a node via the eviction API respecting PDBs and deletes them, used before maintenance or replacement.
**Usage:** "The drain hung on a pod whose local storage could not be recreated elsewhere."
**Related:** cordon, eviction, PDB, emptyDir
**Plain:** Removes app copies from a machine through the normal removal process, respecting how many may be down at once, so the machine can be serviced or replaced.
**Simple:** Before mopping a room, a teacher moves students to other rooms a few at a time, keeping every class running.

### Namespace
**Meaning:** A virtual cluster partition grouping resources, scoping names and providing the unit for RBAC, quotas and network policy.
**Usage:** "Quotas and RBAC are per namespace, not per team; the namespace layout is the tenancy model."
**Related:** ResourceQuota, RBAC, NetworkPolicy, multi-tenancy
**Plain:** A named section inside a cluster that groups resources, keeps names separate, and is the unit for permissions, usage caps and traffic rules.
**Simple:** Two classrooms each have a student named Sam, and each room has its own rules and supply budget.

### ResourceQuota
**Meaning:** Limits aggregate requests, limits, counts and storage a namespace may consume, protecting the cluster from a single tenant.
**Usage:** "Deployments failed because the namespace's CPU request quota was exhausted by forgotten pods."
**Related:** LimitRange, namespace, requests, multi-tenancy
**Plain:** Caps the total processor, memory, object count and storage one project area may use, so a single team can't take over the cluster.
**Simple:** Each family in a shared garden gets one plot; once theirs is full, they can't plant more seeds.

### LimitRange
**Meaning:** Applies default and maximum requests and limits to pods or containers in a namespace that omit them.
**Usage:** "The LimitRange defaulted memory limits so low that the app OOMKilled immediately after deploy."
**Related:** ResourceQuota, defaults, limits, namespace
**Plain:** Sets default and maximum resource amounts for containers in a project area when they don't state their own.
**Simple:** A cafeteria gives every tray a standard scoop unless you ask, and never more than two scoops.

### ConfigMap
**Meaning:** A namespaced key-value object for non-secret configuration, consumed via environment variables or mounted files. Mounted updates propagate eventually, not instantly.
**Usage:** "ConfigMap updates reached the mounted file but the app never reloaded, so it kept the old config."
**Related:** Secret, projected volume, envFrom, immutable ConfigMap
**Plain:** An object holding ordinary (non-secret) settings as named values, given to apps as environment settings or files. Changes to the files arrive eventually, not instantly.
**Simple:** A whiteboard of today's specials is copied to each kitchen station, but a cook only notices changes if they glance up.

### Secret
**Meaning:** A namespaced object for sensitive values such as tokens and TLS keys, by default only base64-encoded, not encrypted. Real protection requires encryption at rest and RBAC.
**Usage:** "Base64 is not encryption, so we enabled KMS encryption at rest for Secrets."
**Related:** ConfigMap, KMS encryption, service account token, external secret
**Plain:** An object for sensitive values like passwords and security keys. By default it is only lightly scrambled, not truly locked; real protection needs storage encryption and access rules.
**Simple:** Writing your password backwards on a sticky note hides it from a glance, not from anyone who reads it.

### External secret / secret store CSI
**Meaning:** Patterns and drivers syncing secrets from a cloud secret manager into Kubernetes Secrets or mounting them directly into pods.
**Usage:** "We stopped committing Secrets to Git and sync them from the external secret store."
**Related:** Secret, secret manager, rotation, CSI driver
**Plain:** Methods and add-ons that copy secrets from a cloud provider's secret vault into the cluster, or hand them straight to app copies as files.
**Simple:** A hotel safe holds your passport, and staff bring it to your room when needed, instead of you carrying it around.

### PersistentVolume (PV)
**Meaning:** A cluster-scoped object representing actual storage provisioned statically or by a storage class. It has a lifecycle independent of the pod.
**Usage:** "The PV stayed Released after the PVC was deleted, so the new claim could not bind."
**Related:** PVC, storage class, reclaim policy, volume binding
**Plain:** A cluster object representing a real piece of storage, set up by hand or automatically. It exists independently, so it outlives the app copies using it.
**Simple:** A rented storage locker keeps your boxes even after you move apartments.

### PersistentVolumeClaim (PVC)
**Meaning:** A namespaced request for storage by size, access modes and storage class, binding to a matching volume. Drives dynamic provisioning.
**Usage:** "The StatefulSet's volumeClaimTemplates create one PVC per replica, so the data survives pod replacement."
**Related:** PV, storage class, dynamic provisioning, volume expansion
**Plain:** A request for storage within a project area, stating size, how it may be accessed and storage type. It gets matched to a suitable volume, and can trigger creating one.
**Simple:** You fill out a form for a medium locker you alone can open, and the clerk assigns one or builds a new one.

### StorageClass
**Meaning:** A template defining which CSI provisioner to use and with which parameters, reclaim policy and binding mode for dynamic provisioning.
**Usage:** "The storage class was WaitForFirstConsumer, so volumes only appeared once a pod was scheduled."
**Related:** dynamic provisioning, CSI, volumeBindingMode, reclaim policy
**Plain:** A template saying which storage provider to use and with what settings, including what happens to data later and when to create volumes.
**Simple:** A bakery's order menu lists cake sizes, which oven bakes them, and whether leftovers are kept or thrown out.

### Reclaim policy (Delete vs Retain)
**Meaning:** What happens to backing storage when a claim is deleted. Delete destroys data; Retain keeps it for manual recovery.
**Usage:** "We set Retain on the production storage class so a deleted PVC does not destroy data."
**Related:** PV, storage class, backup, volume lifecycle
**Plain:** Decides what happens to stored data when its storage request is deleted. Delete destroys the data; Retain keeps it so someone can recover it by hand.
**Simple:** You cancel your storage locker. With one plan they toss everything; with the other they keep your boxes until you return.

### Volume expansion
**Meaning:** Increasing a PVC's size, subject to allowVolumeExpansion on its storage class and filesystem support inside the pod.
**Usage:** "The volume expanded on the array but the filesystem grew only after a pod restart."
**Related:** storage class, PVC, filesystem resize, CSI
**Plain:** Making a storage request bigger. This only works if its storage type allows growing and the file system inside can stretch too.
**Simple:** You move to a bigger locker, but your shelves must also be widened before the extra space holds anything.

### kubeconfig / context
**Meaning:** The client configuration containing clusters, users and namespaces, with a current context selecting which cluster commands target.
**Usage:** "Check your current context before deleting anything; the same command targets a different cluster."
**Related:** context switching, API server, client certificate, credentials
**Plain:** A settings file listing clusters, user accounts and project areas, plus a current choice that decides which cluster your commands reach.
**Simple:** Your TV remote controls whichever TV it's switched to; check before pressing Off, or the wrong room goes dark.

### Rollout / rolling update
**Meaning:** Replacing replicas gradually with surge and maxUnavailable settings, keeping service available while updating.
**Usage:** "The rollout stalled because maxUnavailable was zero and no surge room was left."
**Related:** Deployment, maxSurge, progressDeadlineSeconds, rollback
**Plain:** Replacing app copies with a new version a few at a time, using settings for how many extra or missing copies are allowed, so the app stays available.
**Simple:** A store replaces checkout machines one lane at a time, so shoppers can always pay somewhere.

### Rollback / revision history
**Meaning:** Returning a Deployment to an earlier ReplicaSet revision kept in its history. It re-rolls pods; it does not undo migrations or external state.
**Usage:** "Rolling back the Deployment did not fix the outage because the schema migration was one-way."
**Related:** revisionHistoryLimit, ReplicaSet, rollout undo, data migration
**Plain:** Returning an app to an earlier saved version from its history. This swaps the running copies back but does not undo changes to databases or other outside systems.
**Simple:** You reinstall last week's app update, but the photos it already reorganized stay in their new folders.

### Finalizer
**Meaning:** A marker on an object preventing deletion until a controller completes cleanup, such as releasing external cloud resources.
**Usage:** "The namespace was stuck Terminating because a finalizer on a custom resource was never removed."
**Related:** deletion, controller, garbage collection, operator
**Plain:** A marker on an object that blocks its deletion until a cleanup program finishes, such as releasing rented cloud resources.
**Simple:** A library won't close your account until you return every borrowed book.

### OwnerReferences / garbage collection
**Meaning:** Parent-child links between objects so dependent resources are deleted when the owner goes, explaining unexpected cascading deletions.
**Usage:** "Deleting the CR removed all its child resources through owner references."
**Related:** finalizer, cascading deletion, ReplicaSet, foreground deletion
**Plain:** Parent-child links between objects so that deleting a parent also deletes its children. This explains surprising chains of deletions.
**Simple:** Delete a music playlist folder and every playlist inside it disappears too.

### Kubernetes cluster
**Meaning:** A set of nodes that run containerized workloads, managed together by a Kubernetes control plane that schedules pods onto worker nodes and keeps the cluster's actual state matching the desired state.
**Usage:** "Staging and production run in separate Kubernetes clusters, so a bad deploy in one can't affect the other."
**Related:** control plane, Kubernetes node (worker node), pod, managed Kubernetes (EKS, GKE, AKS)
**Plain:** A group of computers managed as one unit by Kubernetes, a system that decides where each piece of software runs and keeps it running.
**Simple:** A fleet of delivery vans with one dispatcher who decides which van takes which parcel and replaces any broken van.

### control plane (Kubernetes control plane)
**Meaning:** The components that manage a Kubernetes cluster: the API server, the etcd state store, the scheduler and controller managers. They store desired state, make scheduling decisions and run reconciliation loops, while worker nodes run the actual workloads.
**Usage:** "The pods kept running, but kubectl hung because the control plane's API server was down."
**Related:** Kubernetes cluster, etcd, kube-apiserver, Kubernetes node (worker node)
**Plain:** The management part of a Kubernetes system that decides what should run where and keeps track of everything, while other machines do the actual work.
**Simple:** The air traffic control tower: it doesn't fly any planes, but tells every plane where to go.

### CrashLoopBackOff
**Meaning:** A Kubernetes pod status meaning a container keeps starting and crashing, so the kubelet restarts it with exponentially increasing delays. Usually caused by application errors, bad configuration or failing probes; container logs reveal the cause.
**Usage:** "It's in CrashLoopBackOff; check kubectl logs --previous, it's probably the missing env var."
**Related:** pod, liveness probe, kubectl, exponential backoff
**Plain:** A status meaning a program in Kubernetes keeps crashing right after starting, so the system waits longer and longer before trying again.
**Simple:** A car that stalls every time you start it, so you wait a bit longer before each new try.

### desired state (declarative configuration)
**Meaning:** A model where you declare the target state of a system, such as three replicas of version 2, and controllers continuously compare it with the actual state and act to converge them, instead of issuing step-by-step commands.
**Usage:** "Don't kubectl edit the deployment live; change the desired state in Git and let the controller reconcile."
**Related:** Controller / reconciliation loop, Kubernetes manifest (YAML manifest), GitOps, Infrastructure as Code (IaC)
**Plain:** You describe how things should end up, and the system keeps working automatically to make reality match that description.
**Simple:** Setting a thermostat to 21 degrees instead of switching the heater on and off yourself.

### ImagePullBackOff (ErrImagePull)
**Meaning:** Kubernetes pod statuses meaning the node failed to pull a container image: ErrImagePull on the failed attempt, ImagePullBackOff while retrying with backoff. Typical causes are a wrong image name or tag, missing registry credentials or network problems.
**Usage:** "ImagePullBackOff again; the tag in the manifest doesn't exist, CI never pushed it."
**Related:** Container image, container registry, image pull secret, CrashLoopBackOff
**Plain:** A status meaning Kubernetes cannot download the software package a program needs, often because the name is wrong or it lacks permission, so it keeps retrying.
**Simple:** Ordering a part with the wrong catalogue number; the warehouse keeps saying "not found" and you keep reordering.

### kubectl
**Meaning:** The official Kubernetes command-line client, which talks to a cluster's API server to create, inspect, update and delete resources, view logs, open shells in containers and apply manifests.
**Usage:** "Run kubectl get pods -n payments to see which replicas are failing."
**Related:** Kubernetes cluster, control plane, Kubernetes manifest (YAML manifest), kubeconfig
**Plain:** The text command tool people type into to control and check on a Kubernetes system.
**Simple:** Like a remote control for the whole system of programs: one button to list them, another to restart one.

### labels and selectors (Kubernetes labels)
**Meaning:** Labels are key/value pairs attached to Kubernetes objects; selectors are queries that pick objects by their labels. They are how Services find pods, Deployments manage their replicas and operators filter resources.
**Usage:** "The Service selects app=checkout, but the new pods are labelled app=checkout-v2, so nothing gets traffic."
**Related:** pod, Service (Kubernetes Service), Deployment, annotation
**Plain:** Labels are short tags stuck on parts of a system, and selectors are filters that pick out everything with a certain tag.
**Simple:** Putting coloured stickers on boxes, then asking someone to bring "all the boxes with a red sticker".

### managed Kubernetes (EKS, GKE, AKS)
**Meaning:** Kubernetes offered as a cloud service, such as Amazon EKS, Google GKE or Azure AKS, where the provider runs, upgrades and secures the control plane while you run workloads and often manage the worker nodes.
**Usage:** "We moved to managed Kubernetes so we stop babysitting etcd and control-plane upgrades ourselves."
**Related:** Kubernetes cluster, control plane, Kubernetes node (worker node), cluster autoscaler
**Plain:** Renting Kubernetes from a cloud company, which handles the difficult management parts so your team only has to run its own programs.
**Simple:** Leasing a car with servicing included: you drive it, the dealer handles the maintenance.

### Kubernetes manifest (YAML manifest)
**Meaning:** A YAML or JSON file declaring one or more Kubernetes objects, with apiVersion, kind, metadata and spec, which is applied to the cluster with kubectl apply or a GitOps tool to set the desired state.
**Usage:** "Bump the image tag in the deployment manifest and kubectl apply it."
**Related:** desired state (declarative configuration), kubectl, YAML, Helm chart
**Plain:** A text file that describes what should run in a Kubernetes system and how, which the system then reads and puts into place.
**Simple:** An order form listing exactly what you want: three pizzas, large, extra cheese, delivered to this address.

### Kubernetes node (worker node)
**Meaning:** A physical or virtual machine in a Kubernetes cluster that runs pods. Each node runs a kubelet that talks to the control plane, a container runtime and usually kube-proxy for networking.
**Usage:** "One node ran out of memory and got marked NotReady, so its pods were rescheduled elsewhere."
**Related:** Kubernetes cluster, kubelet, pod, control plane
**Plain:** One of the computers in a Kubernetes group that actually runs the programs, following instructions from the management part.
**Simple:** One delivery van in a fleet: it carries whatever parcels the dispatcher assigns it.

### Argo CD
**Meaning:** A GitOps continuous-delivery controller for Kubernetes that continuously compares cluster state with manifests in Git, shows drift in a UI and syncs changes, manually or automatically.
**Usage:** "Merge the manifest change and Argo CD will sync it to the cluster within a minute."
**Related:** IaC GitOps, Flux (Flux CD), Kubernetes manifest (YAML manifest)
**Plain:** A tool that keeps a Kubernetes setup matching the files stored in a code repository, updating the cluster whenever those files change.
**Simple:** A thermostat that keeps the room matching the number on the dial, adjusting whenever the setting changes.

### cert-manager
**Meaning:** A Kubernetes controller that requests, issues and automatically renews TLS certificates from sources such as ACME (Let's Encrypt) or internal CAs, storing them as Secrets for ingresses and workloads.
**Usage:** "cert-manager renews the ingress certificates thirty days before expiry."
**Related:** Let's Encrypt / ACME (Automatic Certificate Management Environment), Ingress, Certificate Renewal
**Plain:** A tool that automatically gets and renews the security certificates websites need, so they never expire unnoticed.
**Simple:** A service that renews your passport automatically before it runs out.

### Kubernetes multi-tenancy
**Meaning:** Sharing one Kubernetes cluster between teams or customers while isolating them using namespaces, RBAC, resource quotas, network policies and policy enforcement; hard isolation may require separate clusters or virtual clusters.
**Usage:** "For multi-tenancy each team gets a namespace with its own quota and network policy."
**Related:** Namespace, LimitRange, Pod Security Standards (baseline, restricted)
**Plain:** Letting several teams use the same Kubernetes system safely, each with its own space, limits and permissions so they can't disturb one another.
**Simple:** An office building with separate locked floors for each company, sharing lifts and power.

### CoreDNS (cluster DNS)
**Meaning:** The default DNS server in Kubernetes clusters, running as pods that resolve Service and pod names such as my-svc.my-ns.svc.cluster.local and forward other queries upstream.
**Usage:** "Lookups were timing out because CoreDNS was CPU-throttled; scale it up."
**Related:** Domain Name System (DNS), DNS-based Service Discovery, kube-proxy
**Plain:** The phone book inside a Kubernetes system that turns service names into addresses so apps can find each other.
**Simple:** An office receptionist who knows every extension and forwards outside calls elsewhere.

### emptyDir volume
**Meaning:** A Kubernetes volume created empty when a pod is scheduled to a node and deleted when the pod is removed; containers in the pod share it for scratch space or caches, optionally in memory.
**Usage:** "Use an emptyDir for the sidecar handoff; nothing there needs to survive the pod."
**Related:** Pod, ephemeral storage (Kubernetes), Sidecar container
**Plain:** A temporary shared folder for the containers in one Kubernetes unit, erased when that unit goes away.
**Simple:** A shared scratch pad on a meeting table, thrown away when the meeting ends.

### Envoy (Envoy proxy)
**Meaning:** A high-performance open-source layer 7 proxy configured dynamically via the xDS APIs, used as an edge gateway and as the sidecar data plane in service meshes such as Istio.
**Usage:** "Envoy's access logs show the 503s are upstream connection resets."
**Related:** service mesh (service mesh layer, sidecar mesh), Reverse Proxy, Istio
**Plain:** A fast traffic-handling program that sits in front of services, routing, balancing and watching the requests between them.
**Simple:** A smart switchboard operator connecting calls, rerouting when lines are busy and noting every call.

### ephemeral storage (Kubernetes)
**Meaning:** Node-local disk used by pods for container writable layers, logs and emptyDir volumes; it can be requested and limited, and exceeding the limit or node disk pressure gets pods evicted.
**Usage:** "The pod was evicted for ephemeral storage; it wrote 20 GB of logs to the container layer."
**Related:** emptyDir volume, pod eviction, Container filesystem write layer
**Plain:** Temporary disk space on the machine running an app, used for logs and scratch files. It disappears with the app, and overusing it gets the app removed.
**Simple:** A hotel room's wastepaper basket: fine for scraps, emptied when you leave, and overflowing gets you a word from staff.

### ExternalName Service
**Meaning:** A Kubernetes Service type with no selector or proxying that returns a DNS CNAME to an external hostname, letting in-cluster clients use a stable service name for an outside dependency.
**Usage:** "Point the db Service at the managed database with ExternalName so apps keep using db."
**Related:** CoreDNS (cluster DNS), Domain Name System (DNS), DNS-based Service Discovery
**Plain:** A Kubernetes name that simply points to an address outside the cluster, so apps can use a familiar name for an outside service.
**Simple:** A forwarding address: mail sent to the old name gets redirected to the real location.

### Flux (Flux CD)
**Meaning:** A CNCF GitOps toolkit of Kubernetes controllers that pull manifests, Kustomize overlays and Helm releases from Git or OCI sources and continuously reconcile the cluster to match.
**Usage:** "Flux picked up the new Helm chart version from the repo and upgraded the release."
**Related:** Argo CD, IaC GitOps, Kustomize
**Plain:** A tool that keeps Kubernetes systems in step with settings stored in a code repository, applying changes automatically.
**Simple:** A gardener who checks the garden plan daily and replants anything that doesn't match it.

### hostPath volume
**Meaning:** A Kubernetes volume that mounts a file or directory from the node's filesystem into a pod; useful for node agents but a security risk and tied to one node.
**Usage:** "Only the log collector DaemonSet may use hostPath; Pod Security blocks it elsewhere."
**Related:** DaemonSet, Pod Security Standards (baseline, restricted), Container escape
**Plain:** Giving an app direct access to a folder on the physical machine it runs on. Handy for system tools but risky for ordinary apps.
**Simple:** Letting a guest into the house's storage room instead of just their guest room.

### informer (list-watch, shared informer)
**Meaning:** A Kubernetes client component that lists objects, then watches the API for changes, keeping a local cache and invoking event handlers; controllers use shared informers to avoid polling the API server.
**Usage:** "Read from the informer cache instead of calling the API server on every reconcile."
**Related:** Controller / reconciliation loop, API server (kube-apiserver), etcd
**Plain:** A part of Kubernetes tools that keeps a local copy of system information and gets notified of changes, instead of asking repeatedly.
**Simple:** Subscribing to a newsletter instead of phoning the shop every hour to ask what's new.

### Istio
**Meaning:** An open-source service mesh for Kubernetes that adds mutual TLS, traffic routing, retries, policy and telemetry between services, using Envoy proxies as sidecars or a sidecarless ambient mode.
**Usage:** "Istio shifts 10% of traffic to v2 with a VirtualService weight."
**Related:** service mesh (service mesh layer, sidecar mesh), Envoy (Envoy proxy), mTLS (mutual TLS)
**Plain:** A tool that manages how services talk to each other: securing connections, steering traffic and recording what happens, without changing the apps.
**Simple:** A building's internal mail system that encrypts every memo, reroutes them and logs deliveries.

### KEDA (Kubernetes Event-Driven Autoscaling)
**Meaning:** A Kubernetes autoscaler that scales workloads based on external event sources such as queue length, stream lag or metrics, including scaling to and from zero replicas, by feeding the Horizontal Pod Autoscaler.
**Usage:** "KEDA scales the consumers on queue depth and parks them at zero overnight."
**Related:** HPA (Horizontal Pod Autoscaler), Autoscaling, Backpressure
**Plain:** A tool that adds or removes copies of an app based on how much work is waiting, even down to none when idle.
**Simple:** A restaurant calling in cooks when the order queue grows, and sending everyone home when empty.

### kube-state-metrics
**Meaning:** A Kubernetes add-on that watches the API and exposes the state of objects such as deployments, pods and nodes as Prometheus metrics, complementing resource-usage metrics.
**Usage:** "Alert on kube-state-metrics' restart count, not on CPU, for crash loops."
**Related:** Prometheus, kubelet, HPA (Horizontal Pod Autoscaler)
**Plain:** A helper that reports the status of everything in a Kubernetes system, such as how many copies are running, as numbers for dashboards and alerts.
**Simple:** A stock counter reporting how many items are on each shelf, not how heavy they are.

### kubectl port-forward
**Meaning:** A kubectl command that tunnels a local port through the API server to a port on a pod or service, giving temporary access to cluster-internal endpoints without exposing them.
**Usage:** "Port-forward the admin UI to localhost:8080 instead of adding an ingress."
**Related:** kubectl, Port Forwarding, SSH tunneling (SSH local/remote/dynamic forwarding, -L/-R/-D)
**Plain:** A command that temporarily connects a port on your own computer to an app inside the cluster, so you can reach it privately.
**Simple:** A temporary private phone line to one office inside a building, without a public number.

### Lease object (Kubernetes leader election)
**Meaning:** A lightweight Kubernetes Lease resource that replicas update as a heartbeat to claim leadership, so only one controller instance acts at a time while others stand by; also used for node heartbeats.
**Usage:** "Two replicas run, but the Lease ensures only one reconciles."
**Related:** Controller / reconciliation loop, primary (leader, write primary), kubelet
**Plain:** A shared sign-in sheet that copies of a program use so only one of them is in charge at a time; if it stops checking in, another takes over.
**Simple:** A talking stick: only the person holding it speaks, and it passes on if they leave.

### local Kubernetes cluster (kind, minikube, k3s)
**Meaning:** A lightweight Kubernetes installation running on a laptop or CI runner, using containers or a small VM, for development and testing without a cloud cluster.
**Usage:** "Spin up a kind cluster in CI to run the Helm chart tests."
**Related:** Kubernetes cluster, managed Kubernetes (EKS, GKE, AKS), Helm chart
**Plain:** A small practice version of Kubernetes that runs on your own computer, for testing before using a real cluster.
**Simple:** A model train set to test track layouts before building the real railway.

### node pool (node group)
**Meaning:** A group of nodes in a Kubernetes cluster that share machine type, OS image, labels and taints, scaled and upgraded together; workloads target pools via selectors or tolerations.
**Usage:** "Put the GPU jobs on a separate node pool with a taint so web pods stay off it."
**Related:** Kubernetes node (worker node), Cluster Autoscaler, Autoscaling group (ASG)
**Plain:** A set of identical machines inside a Kubernetes system, managed together, so certain apps can be placed on the right kind of machine.
**Simple:** A fleet's vans and trucks grouped separately, so heavy loads always get a truck.

### Pending pod (unschedulable pod)
**Meaning:** A pod stuck in Pending because the scheduler cannot place it, typically due to insufficient CPU or memory, unmatched node selectors or taints, or unbound volumes; its events explain why.
**Usage:** "It's Pending because no node has 8 GiB free; describe shows Insufficient memory."
**Related:** kube-scheduler, Cluster Autoscaler, Taint
**Plain:** An app waiting to start because Kubernetes can't find any machine that fits its needs, such as enough memory.
**Simple:** A party guest waiting at the door because every table is full.

### pod eviction
**Meaning:** Removing pods from a node, either by the kubelet when the node runs low on memory, disk or PIDs, or through the Eviction API during drains, which respects PodDisruptionBudgets.
**Usage:** "The pods were evicted for memory pressure, so set proper requests."
**Related:** ephemeral storage (Kubernetes), QoS class (Guaranteed, Burstable, BestEffort), PDB (PodDisruptionBudget)
**Plain:** When Kubernetes moves apps off a machine, either because the machine is running out of resources or because it is being serviced.
**Simple:** Clearing a crowded train carriage by asking some passengers to switch to another one.

### Pod Security Admission
**Meaning:** The built-in Kubernetes admission controller that enforces, audits or warns on the Pod Security Standards (privileged, baseline, restricted) per namespace, configured through namespace labels.
**Usage:** "Label the namespace enforce=restricted and Pod Security Admission rejects root pods."
**Related:** Pod Security Standards (baseline, restricted), Admission controller, Namespace
**Plain:** A built-in gatekeeper in Kubernetes that checks each app's security settings and blocks or flags unsafe ones, based on the rules set for each area.
**Simple:** A nightclub bouncer applying the dress code for each room before letting people in.

### PriorityClass (pod priority and preemption)
**Meaning:** A Kubernetes object assigning a priority value to pods; when resources are short, the scheduler can preempt (evict) lower-priority pods to place higher-priority ones.
**Usage:** "Give the payments pods a high PriorityClass so batch jobs get preempted first."
**Related:** kube-scheduler, pod eviction, Pending pod (unschedulable pod)
**Plain:** A ranking for apps in Kubernetes. When space runs out, more important apps can push less important ones aside.
**Simple:** Ambulances getting through traffic first while other cars pull over.

### server-side apply
**Meaning:** A Kubernetes apply mode where the API server merges submitted configuration and tracks which manager owns each field, reporting conflicts when two managers try to set the same field.
**Usage:** "Use server-side apply so the HPA and Argo CD don't fight over replicas."
**Related:** kubectl, Kubernetes manifest (YAML manifest), Argo CD
**Plain:** A way Kubernetes merges changes and remembers which tool set each setting, so tools don't silently overwrite each other.
**Simple:** A shared spreadsheet where each cell remembers who filled it in and warns others before overwriting.

### static pod
**Meaning:** A pod managed directly by a node's kubelet from a manifest file on disk, not through the API server; used to run control-plane components, with a read-only mirror pod visible in the API.
**Usage:** "The API server is a static pod, so edit the manifest in /etc/kubernetes/manifests."
**Related:** kubelet, control plane (Kubernetes control plane), API server (kube-apiserver)
**Plain:** An app that a machine starts by itself from a local file, without central management. Kubernetes uses it to start its own core parts.
**Simple:** A generator wired to start automatically in a building, independent of the main control room.

### Cluster API (CAPI)
**Meaning:** A Kubernetes project providing declarative APIs and controllers to create, upgrade and delete Kubernetes clusters themselves on various infrastructure providers, managed from a management cluster.
**Usage:** "We create workload clusters by applying Cluster API manifests to the management cluster."
**Related:** Kubernetes cluster, Controller / reconciliation loop, Crossplane
**Plain:** A way to create and manage whole Kubernetes systems by describing them in files, the same way Kubernetes manages apps.
**Simple:** A factory that builds and maintains factories, following blueprints.

### Downward API
**Meaning:** A Kubernetes mechanism that exposes a pod's own metadata, such as name, namespace, labels and resource limits, to its containers via environment variables or mounted files.
**Usage:** "Inject the pod name through the Downward API so logs say which replica wrote them."
**Related:** Pod, ConfigMap, environment variable (env var)
**Plain:** A way for an app in Kubernetes to learn facts about itself, like its own name or memory limit, without asking anyone.
**Simple:** A name badge pinned on you at check-in, so you always know your own table number.

### GVK (Group, Version, Kind)
**Meaning:** The triple that identifies a Kubernetes resource type, such as apps/v1 Deployment; together with a resource name it maps to an API endpoint, and controllers and clients use it to decode objects.
**Usage:** "The CRD bumped to v1beta2, so update the GVK in the client scheme."
**Related:** CRD (CustomResourceDefinition), API server (kube-apiserver), Kubernetes manifest (YAML manifest)
**Plain:** The three-part label that tells Kubernetes exactly what type of thing a file describes: its family, its version and its kind.
**Simple:** A product's brand, model year and model name, which together tell you exactly what it is.

### Karpenter
**Meaning:** An open-source Kubernetes node autoscaler that watches unschedulable pods and launches right-sized nodes directly from cloud capacity, and consolidates or removes underused nodes.
**Usage:** "Karpenter picked spot instances that fit the pending pods instead of scaling a fixed node group."
**Related:** Cluster Autoscaler, node pool (node group), Spot / preemptible instances
**Plain:** A tool that adds just the right size of machine when apps are waiting for room, and removes machines that sit underused.
**Simple:** A taxi company sending exactly the right size car for each group, and sending empty cars home.

### Linkerd
**Meaning:** A lightweight open-source service mesh for Kubernetes that uses a small Rust-based sidecar proxy to provide automatic mutual TLS, retries, load balancing and golden metrics.
**Usage:** "Linkerd gave us mTLS between services with one annotation."
**Related:** service mesh (service mesh layer, sidecar mesh), Istio, mTLS (mutual TLS)
**Plain:** A simple tool that secures and monitors traffic between services in Kubernetes, without changing the apps themselves.
**Simple:** A courier service that seals every internal letter and tracks how long each delivery takes.

### Sealed Secrets
**Meaning:** A Kubernetes controller and CLI that encrypt Secrets with a cluster-held public key into SealedSecret resources safe to commit to Git; only the in-cluster controller can decrypt them.
**Usage:** "Commit the SealedSecret; the controller turns it into a real Secret in the cluster."
**Related:** External secret / secret store CSI, IaC GitOps, hardcoded secrets
**Plain:** A way to lock passwords so they can be safely stored alongside code, with only the live system able to unlock them.
**Simple:** A letter in a locked box that only the recipient's key opens, so the postman can carry it safely.

### native sidecar (restartable init container)
**Meaning:** An init container with restart policy Always, which starts before the app containers, keeps running beside them and stops after them. It solves old problems of ordinary sidecars, such as jobs that never finish because the proxy is still running.
**Usage:** "Convert the proxy to a native sidecar, then the job completes instead of hanging forever."
**Related:** Sidecar container, Init container, Job, service mesh
**Plain:** A helper program that reliably starts before the main one and ends after it.
**Simple:** A stagehand who arrives before the actors and leaves only after the last bow.

### in-place pod resize (in-place vertical scaling)
**Meaning:** Changing the CPU and memory requests and limits of a running pod without recreating it, stable since Kubernetes 1.35. A resize can still be deferred when the node has no room, and many runtimes do not notice changed memory on their own.
**Usage:** "Give the pod more CPU during warm-up with an in-place resize, then shrink it again."
**Related:** VPA, Resource requests, Resource limits, QoS class
**Plain:** A running program gets more or less computing power without being restarted.
**Simple:** Letting out a jacket while the customer is still wearing it.

### CPU throttling (CFS throttling)
**Meaning:** Pausing a container's threads for the rest of a scheduling period once it has used up its CPU limit. Average usage can look low while latency spikes, because a multi-threaded process burns its quota in a few milliseconds.
**Usage:** "CPU sits at 30 percent, but the p99 is awful because of CPU throttling. Raise the limit."
**Related:** cpu.max, Resource limits, percentile, Resource requests
**Plain:** A program that uses up its share of computing time is stopped briefly until the next round begins.
**Simple:** A pocket money budget per day: spend it by nine and you wait until tomorrow.

### preStop hook (termination delay)
**Meaning:** A command or wait that the kubelet runs in a container before sending the stop signal. A pause of a few seconds is common, because load balancers may still send requests to a pod that is already terminating.
**Usage:** "Add a five second preStop hook, the 502s at every rollout come from traffic to dying pods."
**Related:** Graceful termination, EndpointSlice, Readiness probe, Rollout / rolling update
**Plain:** A short pause before a program is stopped, so the last visitors are not cut off.
**Simple:** Locking the shop door first and serving those inside before switching off the lights.

### Kubernetes version skew (version skew policy)
**Meaning:** The rules on how far component versions may differ in a cluster. The kubelet must not be newer than the API server and may be up to three minor versions older. It dictates the order of upgrades: control plane first, one minor version at a time.
**Usage:** "The nodes are already three minor versions behind, so version skew blocks the control plane upgrade."
**Related:** kubelet, API server, Kubernetes node, Node drain
**Plain:** Parts of the system may only be a few versions apart, so they must be updated in the right order.
**Simple:** Teaching the new rulebook to the referee first, then to the players.

### Kubernetes events (kubectl get events)
**Meaning:** Short-lived records of what happened to objects, such as failed scheduling, image pull errors or probe failures. They are often the fastest explanation for a stuck pod but are deleted after about an hour by default, so export them if you need history.
**Usage:** "Don't guess, describe the pod and read the Kubernetes events at the bottom."
**Related:** Pending pod, ImagePullBackOff, kubectl, Audit log
**Plain:** A short running log in which the system notes what it did or why something failed.
**Simple:** The scribbled notes on a ward whiteboard, wiped clean at every shift change.

### CNI plugin (Cilium, Calico, Flannel)
**Meaning:** The component that gives pods their addresses and connects them across nodes. Flannel is simple, Calico is known for network policies and BGP routing, and Cilium builds on eBPF. A plugin without policy support silently ignores NetworkPolicy objects.
**Usage:** "The NetworkPolicy does nothing because the CNI plugin on that cluster doesn't enforce it."
**Related:** CNI, NetworkPolicy, eBPF Observability, overlay vs underlay network
**Plain:** An add-on that wires up the network between all the small program units in a cluster.
**Simple:** Different phone companies for the same office tower: all connect calls, only some can block numbers.

### HTTPRoute (GRPCRoute)
**Meaning:** The Gateway API object with which an application team maps hostnames, paths and headers to services, including weighted traffic splits. It attaches to a Gateway run by the platform team, and the Gateway decides which namespaces may attach.
**Usage:** "Shift ten percent to the new version by changing the weights in the HTTPRoute."
**Related:** Gateway API, Ingress, Canary Deployment, Service
**Plain:** A rule that says which web address leads to which program and how visitors are divided up.
**Simple:** A sign in the lobby: deliveries to the left, one visitor in ten to the new desk.

### Ingress NGINX retirement (ingress-nginx end of life)
**Meaning:** The end of the community-maintained ingress-nginx controller, which stopped getting releases and security fixes after March 2026. The Ingress API itself and other controllers, including the separate one from F5 NGINX, are not affected.
**Usage:** "We still run ingress-nginx, so plan the move to Gateway API or another controller now."
**Related:** Ingress controller, Gateway API, HTTPRoute, HAProxy, Traefik and Caddy
**Plain:** A very widely used entry gate for cluster traffic is no longer maintained and should be replaced.
**Simple:** The lock maker has closed: your door still shuts, but nobody fixes a flaw found tomorrow.

### MetalLB (bare-metal load balancer)
**Meaning:** A component that provides LoadBalancer Services on clusters without a cloud provider. It hands out addresses from a pool and announces them by ARP, NDP or BGP. In the simple layer 2 mode, all traffic for an address enters through one node.
**Usage:** "On our own hardware the Service stays pending until MetalLB has an address pool."
**Related:** LoadBalancer Service, BGP, gratuitous ARP, bare metal server
**Plain:** It gives programs a reachable address when no cloud is there to do so.
**Simple:** Without a post office in the village, one resident volunteers to receive everyone's parcels.

### Kyverno and Gatekeeper (Kubernetes policy engines)
**Meaning:** Admission controllers that check, change or reject objects by rules, such as forbidding images without a signature. Kyverno policies are Kubernetes resources, while Gatekeeper uses the Rego language of OPA. If the engine is down, its failure policy decides whether deployments stop.
**Usage:** "Run the Kyverno policy in audit mode for a week before it starts rejecting deployments."
**Related:** Admission controller, policy as code, ValidatingAdmissionPolicy, Pod Security Admission
**Plain:** A gatekeeper checks every new program against the house rules before it may start.
**Simple:** Airport security for deployments: liquids over the limit stay behind.

### ValidatingAdmissionPolicy (VAP, CEL admission rules)
**Meaning:** A built-in Kubernetes object that validates requests with short expressions in the CEL language, evaluated inside the API server. It replaces many webhooks, so there is no extra service whose outage could block the cluster.
**Usage:** "That check is one line of CEL, use a ValidatingAdmissionPolicy instead of running a webhook."
**Related:** Validating admission webhook, Kyverno and Gatekeeper, API server, Admission controller
**Plain:** Simple rules for new objects are checked by the cluster itself, without an additional program.
**Simple:** A turnstile that measures height itself instead of phoning someone to ask.

### device plugin and DRA (Dynamic Resource Allocation, GPU scheduling)
**Meaning:** Two ways for Kubernetes to give pods hardware such as GPUs. A device plugin advertises a simple count of devices per node. DRA lets workloads claim devices by their properties and share them, similar to how storage is claimed.
**Usage:** "With DRA the pod can ask for any GPU with 40 GB instead of just one GPU."
**Related:** Resource requests, partitioned GPU / MIG, PersistentVolumeClaim, kube-scheduler
**Plain:** They allow programs in a cluster to request special hardware such as graphics chips.
**Simple:** Asking the rental desk for "a car" versus "an automatic with seven seats".

### VolumeSnapshot (CSI snapshot)
**Meaning:** A Kubernetes object that requests a point-in-time copy of a persistent volume from the storage system. New volumes can be created from it. It usually stays in the same storage system and is therefore not a full backup.
**Usage:** "Take a VolumeSnapshot before the migration so we can bring the volume back in minutes."
**Related:** PersistentVolumeClaim, Volume driver / CSI, Velero, Snapshot
**Plain:** A quick copy of a program's storage as it is at this moment, to go back to if needed.
**Simple:** A photo of the chessboard before a daring move, so you can set it up again.

### Velero (Kubernetes backup)
**Meaning:** An open-source tool that backs up Kubernetes objects and volumes to object storage and restores them, also into another cluster. Application consistency needs hooks or the database's own dump, and a restore should be rehearsed.
**Usage:** "We rebuilt the staging cluster from last night's Velero backup as a test."
**Related:** VolumeSnapshot, etcd, restore drill, Object storage
**Plain:** It saves everything a cluster needs so that it can be rebuilt elsewhere.
**Simple:** Packing the furniture and the floor plan, so the flat can be recreated in another town.

### Rook and Longhorn (Kubernetes-native storage)
**Meaning:** Storage systems that run inside the cluster and pool the nodes' disks into replicated volumes. Rook operates Ceph, while Longhorn is a simpler block storage system. Draining nodes carelessly can then endanger data, not just capacity.
**Usage:** "Wait until Longhorn has rebuilt the replicas before you drain the next node."
**Related:** Ceph, PersistentVolume, StorageClass, Node drain
**Plain:** The computers of a cluster combine their disks and keep several copies of the data.
**Simple:** Neighbours each storing a copy of the street's documents in case one house burns down.

### Knative
**Meaning:** A Kubernetes layer for serverless workloads. Knative Serving scales HTTP services by request, down to zero, and splits traffic between revisions, while Eventing routes events to them. It adds components that must be operated.
**Usage:** "The internal tools get used twice a day, Knative can keep them at zero otherwise."
**Related:** serverless, KEDA, cold start, serverless containers
**Plain:** Programs in your own cluster start only when someone needs them and disappear afterwards.
**Simple:** Corridor lights with a motion sensor instead of lamps burning all night.

### KubeVirt (virtual machines on Kubernetes)
**Meaning:** An extension that runs virtual machines as Kubernetes objects next to containers, using KVM underneath. It helps teams move legacy systems and VMware workloads onto one platform, provided the nodes offer hardware virtualisation.
**Usage:** "The licence server only runs on Windows, so KubeVirt hosts it as a VM in the same cluster."
**Related:** virtual machine, Hardware Virtual Machine, CRD, VMware ESXi and vSphere
**Plain:** Whole virtual computers are managed with the same tool as modern packaged programs.
**Simple:** A container port that also accepts whole cars, handled by the same cranes and paperwork.

### virtual cluster (vCluster)
**Meaning:** A Kubernetes control plane running inside a namespace of a host cluster, while its pods are scheduled on the host's nodes. Each team gets its own API server and custom resources without paying for a full cluster, but shares the kernel and nodes.
**Usage:** "Give every pull request a virtual cluster so CRD changes can't collide."
**Related:** Kubernetes multi-tenancy, Namespace, CRD, control plane
**Plain:** A cluster within a cluster: each team believes it has its own, although the machines are shared.
**Simple:** Shop-in-shop: every brand has its own till and staff, all under one roof.

### descheduler
**Meaning:** A component that evicts running pods whose placement no longer fits, for example after nodes were added or affinity rules changed. The scheduler decides only once per pod, so without it a cluster slowly becomes unbalanced.
**Usage:** "The new nodes stay empty until something restarts, so let the descheduler even things out."
**Related:** kube-scheduler, pod eviction, Topology spread constraints, PDB
**Plain:** It moves programs around later on when they are unevenly distributed.
**Simple:** An usher who re-seats the audience after more rows have been opened.

### Helm hook (pre-install, pre-upgrade hooks)
**Meaning:** A chart resource with an annotation that makes Helm run it at a set point of a release, such as a database migration job before an upgrade. A failed hook fails the release. Hook resources are not tracked as part of the release, so uninstalling the chart may leave them behind.
**Usage:** "The migration runs as a pre-upgrade Helm hook, so a failed migration stops the rollout."
**Related:** Helm, Helm chart, Job, Rollback / revision history
**Plain:** A task that is automatically carried out before or after installing a new version.
**Simple:** Laying dust sheets before the painters start, as a fixed step in the job order.

### App of Apps and ApplicationSet (Argo CD)
**Meaning:** Two ways to manage many Argo CD applications together. In the App of Apps pattern, one parent application contains the definitions of many others, so a whole cluster can be bootstrapped from a single object. ApplicationSet generates such applications from a list, clusters or folders.
**Usage:** "Apply the App of Apps on the empty cluster and it installs everything else itself."
**Related:** Argo CD, GitOps Pipeline, Kustomize, Cluster API
**Plain:** One master entry lists all other programs, and installing it brings everything along.
**Simple:** A shopping list whose first item says "and everything on the other lists".

### k9s (Kubernetes terminal UI)
**Meaning:** A terminal interface for browsing clusters, following logs, opening shells and editing or deleting objects by keyboard. Its speed cuts both ways: check the active context before pressing delete.
**Usage:** "Open k9s, filter for the namespace and you'll see which pod keeps restarting."
**Related:** kubectl, kubeconfig / context, CrashLoopBackOff, top and htop
**Plain:** A clear live overview of a cluster in the text window, operated with single keys.
**Simple:** The control room monitors instead of walking to each camera.

### OpenShift and Rancher (Kubernetes platforms)
**Meaning:** Enterprise platforms built on Kubernetes. Red Hat OpenShift is an opinionated distribution with builds, registry, routes and strict security defaults, and SUSE Rancher manages many clusters from different sources. Images that run as root often fail on OpenShift at first.
**Usage:** "The chart works everywhere except OpenShift, because the container insists on running as root."
**Related:** managed Kubernetes, Kubernetes cluster, platform engineering, Rootless container
**Plain:** Ready-made packages around Kubernetes with management tools and support from a company.
**Simple:** A fully equipped camper van instead of an engine, a chassis and a manual.

### kubeadm (cluster bootstrapping tool)
**Meaning:** The official tool for creating and upgrading a conforming Kubernetes cluster on machines you provide. It sets up the control plane and join tokens but leaves networking, load balancing and the machines themselves to you.
**Usage:** "We built it with kubeadm to learn, but production goes on a managed service."
**Related:** control plane, Cluster API, CNI plugin, local Kubernetes cluster
**Plain:** A tool that turns several ordinary computers into a cluster. Some parts you must still add yourself.
**Simple:** Flat-pack furniture with good instructions, tools not included.

### HashiCorp Nomad
**Meaning:** A workload scheduler that runs containers, plain binaries and batch jobs from a single small binary. It is simpler to operate than Kubernetes but has a much smaller ecosystem, and it is source-available, not open source, since the 2023 licence change.
**Usage:** "Half our jobs are plain Java programs, so Nomad fits better than wrapping it all for Kubernetes."
**Related:** container orchestration, Kubernetes cluster, Docker Swarm, OpenTofu
**Plain:** A program that distributes tasks across many computers, with fewer parts than the best-known alternative.
**Simple:** A small-town dispatcher with one radio, not an international control tower.

### K8s (Kubernetes)
**Meaning:** An open-source system that runs containers across a cluster of machines. You declare the desired state, and its controllers schedule pods, restart failed ones, connect them and roll out changes. K8s abbreviates the eight letters between K and s.
**Usage:** "It's on K8s, so just change the manifest and the cluster does the rest."
**Related:** pod, cluster, kubectl apply, control plane
**Plain:** A system that manages many containers on many computers and keeps them running the way you described.
**Simple:** A stage manager who keeps the agreed number of performers on stage and sends in a replacement when one leaves.

### kubectl apply
**Meaning:** The command that sends manifests to the cluster to create or update objects so they match the files. The change is declarative, and controllers then work toward the new state after the command returns.
**Usage:** "kubectl apply succeeded, but check the rollout, that only means the API accepted it."
**Related:** manifest, kubectl diff, server-side apply, kubectl rollout restart
**Plain:** You hand the cluster your written description, and it starts making reality match it.
**Simple:** Submitting a building plan: the stamp says it was accepted, not that the house is finished.

### kubectl get and describe
**Meaning:** get lists objects with their status, and describe shows one object's details in readable form, including related events. Events expire after a while, so look early.
**Usage:** "Get pods shows Pending, describe it and read the events at the bottom."
**Related:** kubectl logs, Events, kubectl explain
**Plain:** One command gives the overview list, the other the full report on a single item.
**Simple:** The departures board shows every flight, and the help desk tells you why yours is delayed.

### kubectl logs
**Meaning:** The command that prints a container's standard output and error from a pod. Use -c for a specific container, -f to follow and --previous to see the run before the last restart.
**Usage:** "It's restarting, so use kubectl logs --previous or you only see the fresh start."
**Related:** kubectl get and describe, CrashLoopBackOff, log aggregation
**Plain:** It shows what a program running in the cluster has written out, including just before it crashed.
**Simple:** Reading the last diary entries before the writer suddenly stopped.

### kubectl exec
**Meaning:** The command that runs a program inside an already running container, often an interactive shell for inspection. Changes made this way are lost when the pod is replaced.
**Usage:** "Exec into the pod and check whether the config file is actually mounted."
**Related:** kubectl debug, distroless image, kubectl logs
**Plain:** It lets you step inside a running container and look around or run a command.
**Simple:** Walking into the workshop to check something yourself instead of asking through the window.

### kubectl rollout restart
**Meaning:** A command that restarts the pods of a Deployment, StatefulSet or DaemonSet by changing an annotation in the pod template, so they are replaced following the update strategy with the same image reference.
**Usage:** "The Secret changed, do a rollout restart so the pods pick it up."
**Related:** rolling update, ConfigMap, kubectl scale, readiness probe
**Plain:** It replaces the running copies a few at a time, so the service can stay up while everything starts fresh.
**Simple:** Changing shifts one worker at a time so the counter is never empty.

### kubectl scale
**Meaning:** A command that sets the replica count of a Deployment, StatefulSet or similar workload by hand. An autoscaler or a GitOps tool may later overwrite the number.
**Usage:** "Scale it to zero while we run the migration."
**Related:** replica, Horizontal Pod Autoscaler, Deployment
**Plain:** It tells the cluster how many copies of an application should run.
**Simple:** Deciding how many checkout lanes to open today.

### kubectl delete --force (grace-period=0)
**Meaning:** Removes a pod object from the API immediately without waiting for the node to confirm the containers stopped. The process may keep running, which is risky for stateful workloads that expect only one copy.
**Usage:** "Don't force delete that database pod until you're sure the node is really dead."
**Related:** Terminating (stuck namespace or pod), StatefulSet, NodeNotReady, graceful shutdown
**Plain:** It erases the record of a running program right away, even though the program itself might still be going.
**Simple:** Crossing a guest off the hotel register without checking whether they have actually left the room.

### kubectl explain
**Meaning:** A command that shows the documentation of a resource type and its fields from the cluster's API schema, for example kubectl explain pod.spec.containers. It matches the version you are connected to.
**Usage:** "Not sure where that field goes, kubectl explain will tell you."
**Related:** manifest, kubectl get and describe, CustomResourceDefinition
**Plain:** A built-in manual that explains each setting you can write for an item in the cluster.
**Simple:** Tapping a field on a tax form to see what is meant to go in it.

### kubectl diff
**Meaning:** A command that compares local manifests with the live objects and shows what an apply would change, computed through a server-side dry run.
**Usage:** "Run kubectl diff first, someone may have edited that deployment by hand."
**Related:** kubectl apply, dry run, drift
**Plain:** It shows the differences between your files and what is running now, before you change anything.
**Simple:** Comparing your new shopping list with what is already in the cupboard.

### kubectl debug
**Meaning:** A command that adds a temporary ephemeral container to a running pod, makes a modified copy of a pod, or starts a pod on a node for host troubleshooting. It helps when the image has no shell.
**Usage:** "The image is distroless, attach a debug container with kubectl debug."
**Related:** kubectl exec, ephemeral container, distroless image
**Plain:** It brings a temporary toolbox next to a running program that has no tools of its own.
**Simple:** A mechanic rolls their own toolbox up to a car that carries none.

### kubectl top
**Meaning:** A command showing current CPU and memory use of pods or nodes. It needs the metrics API, usually provided by Metrics Server, and shows no history.
**Usage:** "kubectl top says that pod sits near its memory limit."
**Related:** Metrics Server, resource limits, Horizontal Pod Autoscaler
**Plain:** A live reading of how much processing power and memory each part is using right now.
**Simple:** The speedometer in a car: it shows the present speed, not how fast you went yesterday.

### kubectl patch and edit
**Meaning:** Two ways to change a live object directly: patch applies a partial change given on the command line, and edit opens the object in an editor. Such changes drift from the manifests in Git.
**Usage:** "I patched it to stop the bleeding, now put the same change in the repo."
**Related:** kubectl apply, drift, GitOps repository structure
**Plain:** Quick hands-on changes to something that is running, which your saved files don't know about.
**Simple:** Penciling a change on the posted timetable without updating the master copy in the office.

### kubectl auth can-i
**Meaning:** A command that asks the API server whether you, or an impersonated user or service account, may perform an action such as deleting pods in a namespace. It is a quick way to test RBAC rules.
**Usage:** "Check with kubectl auth can-i using --as the service account before you blame the app."
**Related:** RBAC, service account, RoleBinding
**Plain:** It asks the cluster "am I allowed to do this?" and gets a yes or no without doing it.
**Simple:** Holding your badge to a door reader that just blinks green or red without opening.

### kubectl plugin (krew)
**Meaning:** An executable named kubectl- followed by a name, found on your PATH, which kubectl runs as a subcommand. Krew is the plugin manager for discovering, installing and updating them.
**Usage:** "Install it with krew and it shows up as a normal kubectl command."
**Related:** kubectx and kubens, kubectl debug, CustomResourceDefinition
**Plain:** An add-on that gives the cluster's command tool extra commands, installed through its own little app store.
**Simple:** Extra attachments for a vacuum cleaner, picked from a catalog and clicked on.

### kubectx and kubens
**Meaning:** Small tools for switching the active kubeconfig context (kubectx) and the default namespace (kubens) with one short command, reducing long flags and typing.
**Usage:** "Check kubectx before you delete anything, you might still be on prod."
**Related:** kubeconfig, context, namespace, kubectl plugin (krew)
**Plain:** Shortcuts for choosing which cluster, and which section of it, your commands will act on.
**Simple:** Switching between saved radio stations with one button, as long as you check which one is playing.

### context deadline exceeded
**Meaning:** An error from Go-based tools meaning an operation did not finish before its time limit. In clusters it often points to an unreachable API server, webhook, registry or etcd that is too slow.
**Usage:** "The apply fails with context deadline exceeded, the admission webhook isn't answering."
**Related:** connection timed out, admission webhook, etcd, 504 Gateway Timeout
**Plain:** The program gave itself a time limit for an answer, and the limit ran out.
**Simple:** You set a timer for the delivery, it rings, and you stop waiting at the door.

### connection to the server was refused (localhost:8080)
**Meaning:** A kubectl message that often means no usable kubeconfig was found, so it fell back to localhost:8080, where nothing is listening. Check the KUBECONFIG variable, the current context and that the API server is up.
**Usage:** "It's trying localhost:8080, your kubeconfig isn't set in this shell."
**Related:** kubeconfig, connection refused, kubectx and kubens
**Plain:** The command tool doesn't know which cluster to talk to, so it knocks on its own computer and finds nothing.
**Simple:** With no address saved, the navigation sends you to your own driveway.

### CreateContainerConfigError
**Meaning:** A pod status meaning the kubelet could not build the container's configuration, most often because a referenced ConfigMap, Secret or key in them does not exist.
**Usage:** "CreateContainerConfigError, and describe says the secret isn't in this namespace."
**Related:** ConfigMap, Secret, kubectl get and describe, CreateContainerError and RunContainerError
**Plain:** The application can't start because some settings or passwords it expects are missing.
**Simple:** A worker can't begin the shift because the instruction sheet they were promised isn't there.

### CreateContainerError and RunContainerError
**Meaning:** Pod statuses showing the container runtime failed to create or start the container, for instance because of a missing command, a bad mount or a name conflict. The pod's events give the runtime's message.
**Usage:** "RunContainerError says the entrypoint file isn't found in the image."
**Related:** CreateContainerConfigError, CrashLoopBackOff, container runtime, entrypoint
**Plain:** The software that launches containers hit a problem before your program could run.
**Simple:** The car won't even start, which is different from it breaking down on the road.

### ContainerCreating (stuck pod start)
**Meaning:** A status shown while a scheduled pod waits for its image, volumes and network to be set up. Staying there usually means a slow pull, an unattached volume, a missing Secret or a network plugin problem.
**Usage:** "It's been in ContainerCreating for ten minutes, check the events for a volume mount error."
**Related:** kubectl get and describe, CNI, PersistentVolumeClaim, image pull
**Plain:** The application is still being prepared and hasn't started. If that takes long, something it needs is not arriving.
**Simple:** A meal stuck at "being prepared" because one ingredient hasn't been delivered.

### Terminating (stuck namespace or pod)
**Meaning:** The state of an object marked for deletion that has not gone away, commonly because a finalizer is waiting for cleanup, a node is unreachable or a namespace's resources cannot be removed. Fix the cause before removing finalizers.
**Usage:** "The namespace is stuck in Terminating, some custom resource still has a finalizer and its controller is gone."
**Related:** finalizer, kubectl delete --force (grace-period=0), NodeNotReady, CustomResourceDefinition
**Plain:** You asked for something to be deleted, but it is waiting for a final step that isn't happening.
**Simple:** You moved out, but the lease can't be closed because one key was never handed back.

### NodeNotReady
**Meaning:** A condition where a node's kubelet stops reporting healthy, for example from a crash, resource exhaustion or lost network. After a tolerance period its pods are evicted and recreated elsewhere if a controller manages them.
**Usage:** "One worker is NodeNotReady, check whether the kubelet is still running on it."
**Related:** kubelet, pod eviction, taints and tolerations, kubectl get and describe
**Plain:** One of the computers in the cluster has gone quiet or unwell, so its work is eventually moved to others.
**Simple:** A colleague stops answering calls. After waiting a while, the team hands their tasks to others.

### FailedScheduling
**Meaning:** A Kubernetes warning event saying the scheduler found no node where a pending pod can run. The message counts the nodes and groups the reasons, such as too little free CPU or memory, taints the pod doesn't tolerate, or unmatched affinity rules.
**Usage:** "Describe the pod and read the FailedScheduling event, it says exactly why each node got rejected."
**Related:** Pending, taint and toleration, resource requests, nodeSelector
**Plain:** A notice that the system couldn't find any machine to run a program on, together with the reasons why each one was ruled out.
**Simple:** A group asks for a table for twelve, and the host explains: four tables are too small and two are reserved.

### Multi-Attach error
**Meaning:** A pod event saying a volume can't be attached because it is still attached to another node. It is typical for single-node disks when a node fails or a Deployment rollout starts the new pod elsewhere before the old one has released the disk.
**Usage:** "The new pod is stuck on a Multi-Attach error, the old node never detached the disk."
**Related:** access mode (ReadWriteOnce, ReadWriteMany), PersistentVolumeClaim, StatefulSet, Recreate strategy
**Plain:** A storage disk can only be plugged into one machine at a time. The new copy of a program has to wait until the old machine lets go of it.
**Simple:** A USB stick that is still in a colleague's laptop can't be plugged into yours until they pull it out.

### MinimumReplicasUnavailable
**Meaning:** The reason shown on a Deployment's Available condition when fewer pods are ready than the rollout strategy requires. The Deployment itself is only reporting the symptom, so the cause has to be found in the pods, their events and their probes.
**Usage:** "The Deployment says MinimumReplicasUnavailable, check why the new pods never turn ready."
**Related:** Deployment, readiness probe, maxSurge and maxUnavailable, CrashLoopBackOff
**Plain:** A status message saying that too few copies of an application are up and working for it to count as available.
**Simple:** A shop needs at least three cashiers to count as open. Only one has shown up, and the sign doesn't say why the others are missing.

### node pressure (DiskPressure, MemoryPressure)
**Meaning:** Node conditions that the kubelet sets when disk space, inodes, memory or process IDs run low. The node stops accepting some or all new pods, and the kubelet may evict running pods to get resources back.
**Usage:** "Half the pods got evicted because the node went into DiskPressure from old container images."
**Related:** kubelet eviction threshold, Evicted, taint and toleration, node allocatable (kube-reserved)
**Plain:** A machine in the group is running out of memory or storage. It stops taking new work and may throw some programs out to stay alive.
**Simple:** An overloaded elevator refuses to move. It lets nobody else in, and some people have to step out.

### pod phase (Pending, Running, Succeeded, Failed)
**Meaning:** A single high-level value for where a pod is in its life: Pending, Running, Succeeded, Failed or Unknown. Running only means the pod is on a node with at least one container running or starting, not that the application is healthy.
**Usage:** "The phase says Running, but that doesn't mean it serves traffic, look at the ready column."
**Related:** pod conditions (Ready, ContainersReady), Pending, restartPolicy, CrashLoopBackOff
**Plain:** A rough label for how far a running unit of software has got: waiting, working, finished well or finished badly.
**Simple:** A parcel tracker that only says "waiting", "on the way", "delivered" or "failed". It doesn't tell you whether the contents are broken.

### pod conditions (Ready, ContainersReady)
**Meaning:** A list of true or false checks on a pod, such as PodScheduled, Initialized, ContainersReady and Ready, each with a reason and a timestamp. Services send traffic to a pod only when it counts as Ready.
**Usage:** "ContainersReady is true but Ready is false, so some readiness gate is still holding it back."
**Related:** pod phase (Pending, Running, Succeeded, Failed), readiness probe, readiness gate, EndpointSlice
**Plain:** A checklist the system keeps for each running unit, showing which startup steps are done and whether it may receive visitors yet.
**Simple:** A preflight checklist: fueled, boarded, doors closed. The plane leaves only when the last box is ticked, and the list shows which one is open.

### restartPolicy
**Meaning:** A pod setting that decides whether the kubelet restarts containers after they exit: Always, OnFailure or Never. Deployments require Always, while Jobs use OnFailure or Never so that finished work is not run again.
**Usage:** "Set restartPolicy to Never on the migration Job, so the failed pod stays around for debugging."
**Related:** CrashLoopBackOff, Job, backoffLimit, pod phase (Pending, Running, Succeeded, Failed)
**Plain:** The rule for what happens when a program stops: start it again every time, only after a crash, or never.
**Simple:** A kettle that switches off when done should stay off. A fridge that stops should start again right away.

### pod IP
**Meaning:** The cluster-internal address each pod receives from the network plugin, shared by all its containers. A replacement pod usually gets a different one, so clients should address a Service instead of storing pod IPs.
**Usage:** "Don't hardcode the pod IP in the config, it changes with the next rollout."
**Related:** Service, CNI plugin, EndpointSlice, Kubernetes DNS name (svc.cluster.local)
**Plain:** Every running unit gets its own network address. When it is replaced, the new one usually has a different address.
**Simple:** A hotel guest's room number. It works today, but after they check out, calling that room reaches someone else.

### Kubernetes DNS name (svc.cluster.local)
**Meaning:** The stable name the cluster DNS gives a Service, in the form service.namespace.svc.cluster.local with the default cluster domain. Pods in the same namespace can use just the service name, and the name keeps working while the pods behind it change.
**Usage:** "Point the app at postgres.data.svc.cluster.local, it lives in another namespace."
**Related:** Service, CoreDNS, namespace, ndots (resolv.conf search domains)
**Plain:** A fixed name that programs inside the cluster use to find each other, even though the machines behind it keep changing. DNS is the system that turns names into addresses.
**Simple:** Calling "reception" on an office phone. Whoever sits there today picks up, and you never need their personal number.

### ndots (resolv.conf search domains)
**Meaning:** A resolver option that decides when a name is first tried with each search domain appended. Pods usually get ndots:5, so looking up an external hostname can cause several failing queries before the real one, adding latency and load on the cluster DNS.
**Usage:** "CoreDNS is flooded with NXDOMAIN answers, lower ndots for that pod or add a trailing dot."
**Related:** CoreDNS, /etc/resolv.conf, Kubernetes DNS name (svc.cluster.local), FQDN
**Plain:** A setting that makes a computer guess several longer versions of a web address before trying the one you typed, which wastes time.
**Simple:** A courier who first tries every address on your own street, then in your town, and only then reads the full address on the label.

### externalTrafficPolicy
**Meaning:** A Service setting for traffic from outside the cluster. Cluster spreads it over all pods, possibly through a second node, which often hides the client address. Local delivers only to pods on the receiving node and keeps the source IP.
**Usage:** "The access log only shows node addresses, switch externalTrafficPolicy to Local."
**Related:** Service, LoadBalancer Service, NodePort, source NAT
**Plain:** A choice between passing visitors on to any machine, or only to programs on the machine they arrived at. The second way lets you see who they really are.
**Simple:** Forwarded mail gets shared among more clerks but shows the forwarder's address. Mail handled where it arrives keeps the original sender.

### session affinity (ClientIP)
**Meaning:** A Service option that sends connections from the same client IP to the same pod for a configurable time. It helps applications that keep state in memory, but clients behind one shared address all land on one pod, and restarts still lose the state.
**Usage:** "We turned on ClientIP session affinity as a stopgap until sessions are stored in Redis."
**Related:** Service, sticky session, load balancing, stateless service
**Plain:** A setting that keeps sending the same visitor to the same copy of an application, so it remembers them.
**Simple:** A regular customer always gets the same barber, who remembers how they like their hair.

### targetPort and containerPort
**Meaning:** targetPort is the port on the pod that a Service forwards traffic to. containerPort in the pod spec mainly documents what the container listens on and can give the port a name. Traffic works only if targetPort matches where the process really listens.
**Usage:** "Connection refused because targetPort is 80 but the app listens on 8080."
**Related:** Service, named port, Endpoints, port forwarding
**Plain:** One number says where visitors are forwarded, the other is a label on the program saying where it expects them. The forwarding number has to be right.
**Simple:** A nameplate saying "office 12" is only a label. If the receptionist sends visitors to office 10, they find an empty room.

### IngressClass
**Meaning:** A cluster object naming an Ingress controller and optional parameters for it. Each Ingress picks one through ingressClassName, which matters when several controllers run side by side, and one class can be marked as the default.
**Usage:** "Your Ingress gets no address because it has no IngressClass and we don't set a default."
**Related:** Ingress, Ingress controller, GatewayClass and Gateway, annotation (Kubernetes annotation)
**Plain:** A label that says which piece of software should handle a rule for incoming web traffic.
**Simple:** Marking a parcel with the delivery company's name. Without it, and with no usual carrier set, nobody picks it up.

### TLS secret (kubernetes.io/tls)
**Meaning:** A Secret type holding a certificate chain and its private key under the keys tls.crt and tls.key. Ingresses and Gateways reference it to serve HTTPS, and tools such as cert-manager create and renew it automatically.
**Usage:** "The Ingress serves the default certificate, the TLS secret is in the wrong namespace."
**Related:** cert-manager, Ingress, certificate chain, Secret
**Plain:** A protected entry in the cluster that stores what a website needs for encrypted connections (HTTPS): its ID card and the matching secret key.
**Simple:** A shop keeps its business license and the safe key together in one envelope, which the person at the front door uses when opening up.

### GatewayClass and Gateway
**Meaning:** Gateway API objects for the entry point of a cluster. A GatewayClass names the controller that implements gateways, and a Gateway requests one with its listeners, ports and certificates. Route objects such as HTTPRoute then attach to the Gateway.
**Usage:** "The platform team owns the Gateway, we only ship HTTPRoutes that attach to it."
**Related:** Gateway API, HTTPRoute, IngressClass, Ingress
**Plain:** One object says what kind of front door software is used, the other describes an actual front door and which kinds of visitors it accepts.
**Simple:** A catalog entry for a door model, then one installed door of that model. Each team adds its own signpost pointing visitors onward from it.

### service mesh
**Meaning:** An infrastructure layer of proxies that carries traffic between services in a cluster and is configured centrally. It adds mutual TLS, retries, timeouts, traffic splitting and request metrics without changing application code, at the cost of extra latency, resources and complexity.
**Usage:** "We added a service mesh mainly for mTLS and per-service error rates."
**Related:** sidecar injection, ambient mode (sidecarless mesh), mTLS in the cluster (mutual TLS between services), Envoy
**Plain:** A layer of go-betweens that handles how parts of an application talk to each other, including encryption and retrying, so the programs don't have to.
**Simple:** Every department gets an assistant who sends, locks, logs and resends its mail. Staff just write the letters.

### mTLS in the cluster (mutual TLS between services)
**Meaning:** Encryption between workloads where both sides present certificates, so each connection has a verified caller identity. A mesh usually issues and rotates these certificates itself, and access rules can then name service identities instead of IP addresses.
**Usage:** "Switch the namespace to strict mTLS once every client has a sidecar, or the old ones get rejected."
**Related:** service mesh, service account, certificate rotation, SPIFFE
**Plain:** Two programs show each other proof of who they are before talking, and the conversation is encrypted. TLS is the encryption used for secure websites.
**Simple:** Two couriers check each other's badges before handing over a locked case, not just the receiver checking the sender.

### sidecar injection
**Meaning:** Automatically adding a proxy container to pods as they are created, usually through a mutating admission webhook that a service mesh installs. It is switched on by namespace or pod labels, and existing pods get the sidecar only after being recreated.
**Usage:** "You labeled the namespace for sidecar injection but didn't restart the Deployment, so there's no proxy yet."
**Related:** sidecar container, mutating admission webhook, service mesh, Envoy
**Plain:** The system slips a small helper program in next to your application when it starts. You don't have to write it into your setup yourself.
**Simple:** A hotel adds a welcome card to every room while preparing it. Rooms prepared before the rule started don't have one.

### ambient mode (sidecarless mesh)
**Meaning:** A service mesh design, known by this name in Istio, that uses a shared proxy on each node for encryption and identity instead of a sidecar in every pod. Request-level features need an additional waypoint proxy. This saves resources and avoids restarting applications to enroll them.
**Usage:** "With ambient mode the pods join the mesh without a restart, we only deploy waypoints where we need HTTP routing."
**Related:** service mesh, sidecar injection, ztunnel, waypoint proxy
**Plain:** Instead of giving every program its own go-between, each machine has one that all programs on it share.
**Simple:** An apartment building with one shared doorman in place of a private doorman for every flat.

### default deny policy
**Meaning:** A NetworkPolicy that selects all pods in a namespace and allows no traffic in one or both directions, so every needed connection must be permitted by a further policy. It needs a network plugin that enforces policies, and blocking egress also blocks DNS.
**Usage:** "After the default deny policy went in, nothing resolved until we allowed egress to CoreDNS."
**Related:** NetworkPolicy, CNI plugin, egress, least privilege
**Plain:** A starting rule that blocks all network conversations, after which you allow only the ones you really need, one by one.
**Simple:** A building where every door is locked by default and each person gets keys only to the rooms they work in.

### RoleBinding and ClusterRoleBinding
**Meaning:** RBAC objects that grant the permissions of a role to users, groups or service accounts. A RoleBinding applies within one namespace, even when it references a ClusterRole, while a ClusterRoleBinding applies across the whole cluster.
**Usage:** "Use a RoleBinding to the view ClusterRole, they only need to read their own namespace."
**Related:** RBAC, ClusterRole, service account, cluster-admin
**Plain:** The record that hands a set of permissions to a person or program, either for one section of the system or for all of it.
**Simple:** A job description lists the tasks. The binding is the signed form saying who holds that job, in one branch or in the whole company.

### cluster-admin
**Meaning:** The built-in ClusterRole that allows every action on every resource. Bound cluster-wide it gives full control, including reading all Secrets, so it should be limited to few people and break-glass use, and bindings to it should be reviewed.
**Usage:** "That Helm chart wants cluster-admin for its service account, find out why before installing it."
**Related:** RBAC, RoleBinding and ClusterRoleBinding, least privilege, break-glass account
**Plain:** The role that may do absolutely everything in the cluster. Only very few people or programs should have it.
**Simple:** The master key that opens every door in the building, including the safe room. You don't hand one to each new intern.

### projected service account token
**Meaning:** A short-lived, signed token the kubelet mounts into a pod so it can authenticate, bound to that pod and to an intended audience. The kubelet renews it before it expires, so applications must reread the file instead of caching it forever.
**Usage:** "The client read the token once at startup, that's why it gets 401s after a while."
**Related:** service account, projected volume, OIDC, RBAC
**Plain:** A temporary digital pass that a running program uses to prove who it is. It is replaced regularly, so a stolen copy soon stops working.
**Simple:** A visitor badge that is swapped for a fresh one during the day. Yesterday's badge no longer opens the gate.

### IRSA and Pod Identity (pod cloud permissions)
**Meaning:** Two AWS ways for EKS to give the pods of a service account their own IAM role, using temporary credentials instead of stored access keys. IRSA relies on the cluster's OIDC provider, Pod Identity on an agent and an EKS association. Other clouds offer similar workload identity features.
**Usage:** "Drop the access key from the Secret and use Pod Identity, the pod only needs to read that one bucket."
**Related:** service account, IAM role, workload identity, projected service account token
**Plain:** A way to let one application use certain cloud services without saving a password inside it. IAM (identity and access management) is the cloud's permission system.
**Simple:** Instead of giving a cleaner a copy of your key, the front desk issues a pass that opens one room for a few hours.

### securityContext
**Meaning:** Pod and container settings that limit what processes may do, such as the user and group to run as, Linux capabilities, privilege escalation, a read-only root filesystem and the seccomp profile. Container settings override pod settings where both exist.
**Usage:** "Add runAsNonRoot and drop all capabilities in the securityContext, the policy check is failing."
**Related:** Pod Security Standards, Linux capabilities, seccomp, privileged container
**Plain:** A block of safety settings saying which rights a program gets while it runs, for example that it must not act as the all-powerful administrator.
**Simple:** A contractor's work permit: which areas they may enter, which tools they may use, and no master key.

### encryption at rest for Secrets
**Meaning:** Having the API server encrypt Secret data before writing it to etcd, configured with an encryption provider, ideally backed by an external key management service. It protects stolen disks and backups, but not against anyone allowed to read Secrets through the API.
**Usage:** "Turn on encryption at rest for Secrets, then rewrite the existing ones so they get encrypted too."
**Related:** etcd, base64-encoded Secret, KMS, RBAC
**Plain:** Passwords stored by the cluster are scrambled on disk, so someone who copies the disk can't read them.
**Simple:** A locked filing cabinet protects the papers if someone carries it off, but not from a person who has the key.

### base64-encoded Secret
**Meaning:** The way Secret values appear under data in a manifest: base64 is only an encoding that anyone can reverse without a key. Such manifests must not be committed to a repository as if they were protected.
**Usage:** "That's not encrypted, it's a base64-encoded Secret, so rotate the password you pushed."
**Related:** Secret, encryption at rest for Secrets, Sealed Secrets, External Secrets Operator
**Plain:** The password looks like gibberish, but anyone can turn it back into the original. It is a different spelling, not a lock.
**Simple:** Writing your PIN in Morse code. It looks unreadable for a moment, but the code table is public.

### annotation (Kubernetes annotation)
**Meaning:** A key-value pair in an object's metadata that holds information for tools and controllers, such as load balancer options or a checksum. Unlike labels, annotations can't be used to select objects, and their values can be much longer.
**Usage:** "The proxy's upload limit is set with an annotation on the Ingress."
**Related:** label, selector, Ingress controller, custom resource
**Plain:** A note attached to an item in the cluster that other software reads to decide how to treat it. It isn't used for searching or grouping.
**Simple:** A sticky note on a parcel saying "handle with care". Handlers read it, but parcels are sorted by the address label.

### nodeSelector
**Meaning:** The simplest scheduling rule in a pod spec: a set of node labels that must all be present on a node for the pod to be placed there. If no node matches, the pod stays Pending.
**Usage:** "Add a nodeSelector for the arm64 label so that build only lands on the ARM nodes."
**Related:** label, node affinity, taint and toleration, FailedScheduling
**Plain:** A requirement saying a program may only run on machines that carry certain tags.
**Simple:** A job ad asking for a forklift license. Only applicants who have that card are considered.

### bin packing
**Meaning:** Placing pods so that nodes are filled tightly by their resource requests, leaving fewer half-empty machines to pay for. It can be favored in scheduler scoring or by node consolidation, but very tight packing leaves little room for spikes and failures.
**Usage:** "With better bin packing the autoscaler can remove three nodes."
**Related:** resource requests, cluster autoscaler, Karpenter, overprovisioning (pause pods, headroom)
**Plain:** Fitting programs onto as few machines as sensibly possible, so you don't pay for space that sits empty.
**Simple:** Loading a moving van so the boxes fit snugly and you need one trip less.

### overprovisioning (pause pods, headroom)
**Meaning:** Keeping spare capacity ready by running placeholder pods with very low priority that only reserve resources. Real pods preempt them at once, and the evicted placeholders become Pending, which makes the node autoscaler add a node in the background.
**Usage:** "Add some pause pods for headroom, waiting for a new node takes too long during a traffic spike."
**Related:** PriorityClass, preemption, cluster autoscaler, bin packing
**Plain:** Holding some room free in advance with dummy programs that step aside when real work arrives, so nobody waits for a new machine.
**Simple:** A friend holds your place in line and steps out the moment you arrive.

### maxSurge and maxUnavailable
**Meaning:** Rolling update settings of a Deployment. maxSurge limits how many pods may exist above the desired count during a rollout, maxUnavailable how many may be missing from it. Both take a number or a percentage and can't both be zero.
**Usage:** "Set maxUnavailable to zero and maxSurge to one so capacity never drops during the rollout."
**Related:** rolling update, Deployment, readiness probe, PodDisruptionBudget
**Plain:** Two limits for updating an application piece by piece: how many extra copies may run, and how many may be missing at a time.
**Simple:** Shift change at a counter: may one extra person come in early, and may any desk stay empty while people swap?

### minReadySeconds and progressDeadlineSeconds
**Meaning:** minReadySeconds is how long a new pod must stay ready before it counts as available. progressDeadlineSeconds is how long a rollout may go without progress before the Deployment is marked as failed. Kubernetes does not roll back automatically.
**Usage:** "Add some minReadySeconds, the pods crash shortly after passing the readiness check."
**Related:** Deployment, rolling update, readiness probe, MinimumReplicasUnavailable
**Plain:** One timer makes sure a new copy stays healthy for a while before it is trusted. The other decides when an update is stuck and should be reported as failed.
**Simple:** A new hire counts after a trial period, and if hiring shows no progress for weeks, someone raises a flag.

### HPA behavior (stabilization window)
**Meaning:** Settings in the HorizontalPodAutoscaler that control how fast it scales up or down. A stabilization window makes it consider recent recommendations before acting, and policies cap the change per time period, which prevents replica counts from flapping.
**Usage:** "Lengthen the scale-down stabilization window, the replicas go up and down every few minutes."
**Related:** HorizontalPodAutoscaler, flapping, target utilization, scale to zero
**Plain:** Rules that stop automatic scaling from overreacting, by waiting a bit before removing copies and limiting how many change at once. HPA means horizontal pod autoscaler.
**Simple:** A store doesn't send cashiers home the second a queue clears. It waits to see that the quiet lasts.

### custom and external metrics (metrics adapter)
**Meaning:** Values other than CPU and memory that an autoscaler can act on. Custom metrics describe objects in the cluster, such as requests per pod, and external metrics come from outside, such as a cloud queue. A metrics adapter serves them through the Kubernetes API.
**Usage:** "Scale the workers on queue length through an external metric, CPU stays low while the backlog grows."
**Related:** HorizontalPodAutoscaler, KEDA, metrics-server, Prometheus
**Plain:** Letting the system add or remove copies based on what really matters, such as how many tasks are waiting, not only how busy the processor is.
**Simple:** A bakery calls in more staff based on the length of the queue, not on how warm the ovens are.

### concurrencyPolicy
**Meaning:** A CronJob setting for what happens when a new run is due while the previous Job is still active: Allow starts it anyway, Forbid skips the new run, and Replace cancels the old Job and starts a new one.
**Usage:** "Set concurrencyPolicy to Forbid, two backup runs at once would corrupt the dump."
**Related:** CronJob, Job, startingDeadlineSeconds, idempotency
**Plain:** The rule for a scheduled task that is still running when it is time to start again: run both, skip the new one, or drop the old one.
**Simple:** The washing machine is still running when laundry time comes: use a second one, wait for next week, or stop it and start over.

### backoffLimit
**Meaning:** A Job setting for how many failures are retried before the whole Job is marked failed. Retries are spaced with growing delays, and restarts of containers inside a pod count toward the limit too.
**Usage:** "The Job gave up after hitting the backoffLimit, check the logs of the failed pods."
**Related:** Job, restartPolicy, exponential backoff, activeDeadlineSeconds
**Plain:** How many times the system tries a failing task again before it stops and reports that it didn't work.
**Simple:** You redial a busy number, waiting a bit longer each time, and after a set number of tries you give up.

### ttlSecondsAfterFinished
**Meaning:** A Job field that deletes the Job and its pods automatically a set number of seconds after it completes or fails. It keeps finished objects from piling up, so logs that are needed later must be shipped elsewhere first.
**Usage:** "Add ttlSecondsAfterFinished, there are thousands of completed Jobs in that namespace."
**Related:** Job, CronJob, garbage collection, log aggregation
**Plain:** A timer that cleans away finished tasks by itself after a while. TTL means time to live.
**Simple:** A cloakroom that throws out used tickets a day after the coats are collected, so the drawer never fills up.

### indexed Job (completion index)
**Meaning:** A Job with completionMode Indexed, where each of the required completions gets its own number from zero upward. A pod reads it from an environment variable or annotation and uses it to pick its share of the work, without an external queue.
**Usage:** "Run it as an indexed Job and let pod number three process the third slice of the files."
**Related:** Job, parallelism, backoffLimit, sharding
**Plain:** Many copies of the same task run side by side, and each is given a number that tells it which part of the work is its own.
**Simple:** Volunteers stuffing envelopes each get a number, and number four takes the fourth stack.

### volumeClaimTemplates
**Meaning:** A StatefulSet field from which a separate PersistentVolumeClaim is created for every pod. Each pod keeps its own claim across restarts and rescheduling, and by default the claims stay when the StatefulSet is scaled down or deleted.
**Usage:** "The old data came back after reinstalling because the volumeClaimTemplates claims were never deleted."
**Related:** StatefulSet, PersistentVolumeClaim, StorageClass, reclaim policy
**Plain:** A pattern that gives every numbered copy of a database-like program its own storage, which it gets back after a restart.
**Simple:** Each new gym member gets a personal locker made from the same design, and it stays theirs between visits.

### access mode (ReadWriteOnce, ReadWriteMany)
**Meaning:** A volume property saying how it may be mounted: ReadWriteOnce by one node, ReadOnlyMany read-only by many, ReadWriteMany read-write by many, and ReadWriteOncePod by a single pod. The storage backend determines which modes are possible.
**Usage:** "You can't scale that Deployment across nodes, the block volume only supports ReadWriteOnce."
**Related:** PersistentVolume, PersistentVolumeClaim, Multi-Attach error, NFS
**Plain:** The rule for how many machines can use the same storage at once, and whether they may change it or only read it.
**Simple:** A paper notebook can be written in at one desk at a time. A wall whiteboard can be used by the whole room.

### WaitForFirstConsumer (volume binding mode)
**Meaning:** A StorageClass binding mode that delays creating and binding a volume until a pod using the claim is scheduled. The disk is then created in a zone that the pod's node can reach, which avoids unschedulable pods with zonal storage.
**Usage:** "The PVC stays Pending on purpose, with WaitForFirstConsumer nothing happens until a pod uses it."
**Related:** StorageClass, PersistentVolumeClaim, availability zone, FailedScheduling
**Plain:** The system waits to create a disk until it knows where the program will run, so the two don't end up in different locations.
**Simple:** You don't book a parking space until you know which building your meeting is in.

### subPath mount
**Meaning:** Mounting a single file or subfolder of a volume into a container path, often to place one config file without hiding the rest of that directory. Files mounted this way from a ConfigMap or Secret don't receive later updates.
**Usage:** "The config change never arrives because it's a subPath mount, restart the pod."
**Related:** ConfigMap, volume mount, projected volume, config reload (Reloader, checksum annotation)
**Plain:** Plugging just one file from a storage folder into a program, instead of the whole folder. Later changes to that file don't show up.
**Simple:** A photocopy of one page pinned into your own binder. When the original is revised, your copy stays old.

### projected volume
**Meaning:** A volume that combines several sources, such as Secrets, ConfigMaps, downward API fields and service account tokens, into one directory. Keys can be mapped to chosen file names and permissions.
**Usage:** "Use a projected volume so the CA certificate and the token show up in the same folder."
**Related:** ConfigMap, Secret, downward API, projected service account token
**Plain:** One folder inside the program that is filled with items from different places: settings, passwords and access passes.
**Simple:** A welcome folder for a new employee with the badge, the Wi-Fi password and the floor plan, all collected from different departments.

### immutable ConfigMap
**Meaning:** A ConfigMap marked immutable: true, whose data can't be changed afterwards, only by deleting and recreating it or by using a new name. This prevents accidental edits and lets kubelets stop watching it, which lowers API server load. Secrets support the same flag.
**Usage:** "Give each release its own immutable ConfigMap with a hash in the name, then rollback is trivial."
**Related:** ConfigMap, Kustomize overlay and base, rolling update, watch (Kubernetes watch API)
**Plain:** A settings file that is locked once written. To change a setting, you publish a new version next to it.
**Simple:** A printed, numbered edition of a rulebook. Nobody scribbles in it, a new edition comes out instead.

### envFrom
**Meaning:** A container field that turns every key of a ConfigMap or Secret into an environment variable, optionally with a prefix. The values are read when the container starts, so later changes need a restart.
**Usage:** "Instead of listing twenty variables, pull them all in with envFrom."
**Related:** environment variable, ConfigMap, Secret, config reload (Reloader, checksum annotation)
**Plain:** A shortcut that hands a program a whole list of settings at once when it starts.
**Simple:** Handing a new waiter the entire specials sheet before the shift, rather than reading out each dish one by one.

### config reload (Reloader, checksum annotation)
**Meaning:** Making running pods pick up changed configuration, since editing a ConfigMap or Secret does not restart them. Common ways are a checksum of the config in a pod template annotation, which triggers a rollout, or a controller such as Reloader that watches for changes.
**Usage:** "Add a checksum annotation to the pod template so a config change rolls the Deployment."
**Related:** ConfigMap, annotation (Kubernetes annotation), envFrom, rolling update
**Plain:** Restarting an application automatically when its settings change, because otherwise it keeps using the old ones.
**Simple:** A new price list in the drawer changes nothing until the staff are told to take a fresh copy.

### Helm release
**Meaning:** One installation of a Helm chart in a cluster, with its own name, namespace, values and numbered revision history. The same chart can be installed as several releases, and a release can be rolled back to an earlier revision.
**Usage:** "Check the Helm release history, someone upgraded it with different values yesterday."
**Related:** Helm chart, values.yaml, helm rollback, helm upgrade --install
**Plain:** One installed copy of a software package in the cluster, with a record of every change made to it.
**Simple:** The same furniture kit built twice gives two separate shelves, and each has its own repair log.

### helm upgrade --install
**Meaning:** A Helm command that upgrades a release if it exists and installs it if it doesn't. It lets a deployment pipeline use one repeatable step for the first and every later rollout.
**Usage:** "The pipeline just runs helm upgrade --install with the values file for that environment."
**Related:** Helm release, helm template, CI/CD pipeline, idempotency
**Plain:** A single instruction that means "set this up, or update it if it's already there".
**Simple:** "Put milk in the fridge, replacing any old carton": you don't need to check first whether there is one.

### helm template
**Meaning:** A Helm command that renders a chart with the given values into plain Kubernetes manifests locally, without installing anything. It is used to review or validate output, and lookups of live cluster objects return nothing.
**Usage:** "Run helm template and diff the output before you change the chart."
**Related:** Helm chart, values.yaml, Kustomize overlay and base, GitOps
**Plain:** A preview that shows the exact configuration files a package would create, without changing anything.
**Simple:** A mail merge preview: you see every finished letter before any of them is sent.

### umbrella chart (subchart)
**Meaning:** A Helm chart whose main job is to bundle other charts as dependencies, so a whole stack is installed as one release. Values for a subchart go under a key with its name, and shared values can be placed under global.
**Usage:** "Our umbrella chart installs the API, the worker and Redis with one command."
**Related:** Helm chart, Helm release, chart dependency, GitOps
**Plain:** A package that contains other packages, so that everything an application needs can be installed together.
**Simple:** A starter kit box that holds the console, the controller and a game, each also sold on its own.

### Kustomize overlay and base
**Meaning:** Kustomize's way of reusing manifests: a base holds the shared YAML, and each overlay references it and adds patches, names or replica counts for one environment. No templating language is involved, and kubectl can apply it with -k.
**Usage:** "Put the higher replica count in the production overlay and leave the base alone."
**Related:** manifest, patch, Helm chart, GitOps
**Plain:** One shared set of configuration files, plus small change notes for testing, production and so on.
**Simple:** A basic recipe card, with a sticky note for the party version that says "double the amount, add candles".

### three-way merge (last-applied-configuration)
**Meaning:** How client-side kubectl apply updates an object: it compares the new file, the live object and the previously applied version stored in the last-applied-configuration annotation. This removes fields you deleted from the file while keeping fields set by others. Server-side apply tracks field ownership instead.
**Usage:** "The replica count survived the apply because the three-way merge saw we never set it."
**Related:** kubectl apply, server-side apply, configuration drift, annotation (Kubernetes annotation)
**Plain:** To work out what to change, the tool compares what you want now, what you asked for last time and what actually exists.
**Simple:** Updating a shared list: you remove what you yourself took off, but leave items that others added since.

### watch (Kubernetes watch API)
**Meaning:** A long-running API request that streams changes to objects, starting from a known resource version. Controllers and operators list once and then watch, so they react to events without polling, and they must relist when the version is too old.
**Usage:** "The operator opens a watch on the custom resources and reconciles whenever one changes."
**Related:** reconciliation loop, informer, resourceVersion, operator
**Plain:** Instead of asking again and again whether something changed, a program keeps a line open and is told the moment it does.
**Simple:** Subscribing to parcel notifications instead of walking to the mailbox every ten minutes.

### status subresource (spec and status)
**Meaning:** Kubernetes objects separate spec, the desired state written by users, from status, the observed state reported by controllers. With the status subresource, status is updated through its own endpoint, which allows separate permissions and keeps those writes from changing the spec.
**Usage:** "Your operator writes progress into status, never into spec."
**Related:** reconciliation loop, custom resource definition, desired state, observedGeneration
**Plain:** Each item has two parts: what you asked for and what the system says is really happening.
**Simple:** A thermostat shows the temperature you set and, separately, the temperature in the room.

### API group and deprecated API version
**Meaning:** Kubernetes resources are organized into API groups with versions, such as apps/v1. Older alpha and beta versions get deprecated and later removed, so manifests and charts that still use them fail to apply after an upgrade.
**Usage:** "Scan the charts for deprecated API versions before we upgrade, or the deploy will break."
**Related:** cluster upgrade, manifest, custom resource definition, kubectl convert
**Plain:** The cluster's interfaces have version numbers. Old versions are eventually switched off, and files that still use them stop working.
**Simple:** An office stops accepting the old version of a form after a notice period. Filling it in correctly no longer helps.

### cluster upgrade
**Meaning:** Moving a cluster to a newer Kubernetes version: first the control plane, then the nodes, which are drained or replaced in turn. Skipping minor versions is generally not supported for the control plane, and removed APIs and add-on compatibility must be checked beforehand.
**Usage:** "The cluster upgrade is stuck draining a node because of a PodDisruptionBudget."
**Related:** control plane, drain, version skew policy, API group and deprecated API version
**Plain:** Updating the system that runs your applications to a newer version, one part at a time, so they keep running.
**Simple:** Repaving a road one lane at a time so traffic can still get through.

### etcd backup (etcdctl snapshot)
**Meaning:** A snapshot of etcd, which stores all cluster objects, taken with etcdctl snapshot save and restored with etcdutl or a managed tool. It does not contain application data in volumes, and it holds Secrets, so it must be protected and test-restored.
**Usage:** "Take an etcd snapshot before the upgrade and copy it off the control plane node."
**Related:** etcd, control plane, disaster recovery, Velero
**Plain:** A saved copy of the cluster's memory of what should be running, used to rebuild it after a disaster. It doesn't include your application's files.
**Simple:** A copy of a building's floor plan and tenant list. It helps you rebuild the layout, not the furniture inside.

### kubelet eviction threshold
**Meaning:** A limit configured on the kubelet for available memory, disk space, inodes or process IDs. Crossing a hard threshold evicts pods immediately, while a soft one allows a grace period first. Which pods go depends on their usage compared with requests and on priority.
**Usage:** "Raise the memory eviction threshold so the kubelet acts before the kernel's OOM killer does."
**Related:** node pressure (DiskPressure, MemoryPressure), Evicted, QoS class, node allocatable (kube-reserved)
**Plain:** A warning line for free memory or disk space on a machine. Below it, some programs are removed to protect the rest.
**Simple:** A boat's load line: once the water reaches the mark, cargo has to go.

### node allocatable (kube-reserved)
**Meaning:** The part of a node's resources that pods may use: total capacity minus reservations for Kubernetes daemons and the operating system and minus the eviction threshold. The scheduler counts requests against this figure, not against the raw machine size.
**Usage:** "The node has 16 GB, but allocatable is less, so your four pods of 4 GB don't fit."
**Related:** resource requests, kubelet eviction threshold, system-reserved, FailedScheduling
**Plain:** Not all of a machine's power is available to your programs, because some is set aside to run the machine itself.
**Simple:** A salary minus taxes and rent: only what's left can be spent on everything else.

### node problem detector
**Meaning:** A Kubernetes add-on running on each node that reads kernel logs and runs checks, then reports problems such as deadlocks, filesystem corruption or runtime failures as node conditions and events. Other tooling can then cordon or replace the node.
**Usage:** "Node problem detector flagged a read-only filesystem, so the node got replaced automatically."
**Related:** node conditions, DaemonSet, cordon, kernel oops and soft lockup
**Plain:** A watcher on every machine that notices hardware or system trouble and tells the cluster about it.
**Simple:** A smoke detector in each room. It doesn't put out the fire, it makes sure someone hears about it.

### Stern
**Meaning:** A command line tool that streams logs from many pods and containers at once, selected by name pattern or label, with colored prefixes. It picks up new pods automatically, which helps during rollouts.
**Usage:** "Run stern on the api pods so we see errors from all replicas in one window."
**Related:** kubectl logs, log aggregation, label selector, less and tail -f
**Plain:** A tool that shows the running diaries of many program copies together on one screen, color coded.
**Simple:** A security desk monitor showing all hallway cameras at once instead of switching between them.

### Lens (Kubernetes IDE)
**Meaning:** A desktop application for browsing and managing Kubernetes clusters through a graphical view of workloads, logs, events, metrics and terminals. It uses your kubeconfig, so it can do only what your account is allowed to do.
**Usage:** "Open the pod in Lens and check its events, that's quicker than five kubectl commands."
**Related:** kubectl, kubeconfig, K9s, Kubernetes Dashboard
**Plain:** A program with windows and buttons for looking after a cluster, instead of typing commands.
**Simple:** A file explorer shows your folders as icons. This does the same for the things running in a cluster.

### Popeye and kube-score (manifest checkers)
**Meaning:** Tools that report risky or sloppy Kubernetes configuration, such as missing resource limits and probes. kube-score analyzes manifest files before deployment, while Popeye scans a live cluster and also points out unused or broken resources.
**Usage:** "Add kube-score to the pipeline so manifests without probes don't get merged."
**Related:** linting, admission controller, readiness probe, resource limits
**Plain:** Automatic reviewers that read your configuration and point out likely mistakes before they cause trouble.
**Simple:** A spell checker for setup files: it underlines the weak spots, and you decide whether to fix them.

### CIS benchmark (kube-bench)
**Meaning:** Published hardening recommendations from the Center for Internet Security for systems including Kubernetes. kube-bench checks a cluster's nodes and component settings against them and reports passes and failures. On managed services, some control plane checks can't be run by the customer.
**Usage:** "kube-bench flags anonymous kubelet access, fix that before the audit."
**Related:** server hardening, Pod Security Standards, RBAC, compliance audit
**Plain:** An agreed checklist of safe settings, plus a tool that goes through your system and marks each item.
**Simple:** A home safety checklist: locks, smoke alarms, wiring. Someone walks through and ticks what passes.

### CKA and CKAD (Kubernetes certifications)
**Meaning:** Performance-based exams where candidates solve tasks in live clusters. CKA (Certified Kubernetes Administrator) covers installing, operating and troubleshooting clusters. CKAD (Certified Kubernetes Application Developer) covers designing and deploying applications on them.
**Usage:** "I'm practicing kubectl speed for the CKA, the exam is all hands-on."
**Related:** CNCF, kubectl, CKS, cluster upgrade
**Plain:** Two official tests that show someone can work with Kubernetes, one aimed at running clusters and one at building apps for them.
**Simple:** Like a practical driving test: you aren't ticking boxes about cars, you have to drive one.

### self-managed Kubernetes (running your own control plane)
**Meaning:** Operating the whole cluster yourself, including the API server, etcd, certificates, upgrades and high availability, for example set up with kubeadm. It gives full control and works on your own hardware, but the operational work that a managed service covers is yours.
**Usage:** "With self-managed Kubernetes we're the ones paged when etcd fills up."
**Related:** managed Kubernetes, kubeadm, control plane, etcd backup (etcdctl snapshot)
**Plain:** Running and repairing the whole cluster system yourself instead of paying a provider to look after its central part.
**Simple:** Owning a house instead of renting: you may change anything, and you fix the roof yourself.
