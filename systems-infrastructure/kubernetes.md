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
