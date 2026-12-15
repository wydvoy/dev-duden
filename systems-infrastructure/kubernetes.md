# Kubernetes

### Pod
**Meaning:** The smallest deployable unit: a group of containers sharing a network namespace and volumes, with one IP address. Pods are replaced, not patched in place.
**Usage:** "Containers in the same pod reach each other on localhost; between pods you need a Service."
**Related:** pod sandbox, sidecar, emptyDir, workload controller

### Pod sandbox
**Meaning:** The pause container holding the pod's namespaces and network before app containers join it. Its lifetime defines the pod's network identity.
**Usage:** "The sandbox was recreated, so the pod got a new IP despite the app containers not changing."
**Related:** pause container, CRI, network namespace, pod IP

### Pause container
**Meaning:** The minimal container that owns pod namespaces and reaps zombies, so the network survives even when all app containers restart.
**Usage:** "The pause container crashed and the whole pod network had to be rebuilt."
**Related:** pod sandbox, CRI, PID reaping, pod IP

### Deployment
**Meaning:** A controller managing stateless replicas behind a ReplicaSet, providing declarative desired state and rolling updates.
**Usage:** "We changed the image on the Deployment and let the rollout surge two pods at a time."
**Related:** ReplicaSet, rolling update, revision, kubectl rollout

### ReplicaSet
**Meaning:** Keeps a desired count of identical pods matching a label selector alive, creating and deleting as needed.
**Usage:** "The old ReplicaSet is scaled to zero by the Deployment but stays for rollback history."
**Related:** Deployment, desired state, selector, revision history

### StatefulSet
**Meaning:** A workload controller giving pods stable ordinal names, stable network identity and stable volumes, with ordered creation and deletion.
**Usage:** "The database runs as a StatefulSet so pod-0 keeps its volume and DNS name across restarts."
**Related:** headless Service, PVC template, ordinal, stable network identity

### DaemonSet
**Meaning:** Ensures one pod replica runs on every node matching the selector, typically for agents such as log shippers and CNI plugins.
**Usage:** "The node exporter is a DaemonSet, so every new node reports automatically."
**Related:** node selector, toleration, agent daemon, per-node pod

### Job
**Meaning:** Runs pods to completion and tracks a required number of successes, retrying failed pods until then.
**Usage:** "Migrations run as a Job before the Deployment starts serving."
**Related:** CronJob, backoffLimit, completions, parallelism

### CronJob
**Meaning:** Creates Jobs on a cron schedule with configurable concurrency, history and missed-run handling.
**Usage:** "The nightly CronJob has concurrencyPolicy Forbid so runs cannot overlap."
**Related:** Job, schedule, startingDeadlineSeconds, history limits

### Service
**Meaning:** A stable virtual IP and DNS name fronting a dynamic set of pods selected by labels, with kube-proxy or an eBPF data path forwarding to endpoints.
**Usage:** "Clients call the Service, never pod IPs, because pods come and go constantly."
**Related:** EndpointSlice, ClusterIP, selector, kube-proxy

### ClusterIP
**Meaning:** The default Service type giving a virtual IP reachable only inside the cluster, load balanced across ready endpoints.
**Usage:** "Internal services stay ClusterIP; only the edge Service is NodePort."
**Related:** Service, virtual IP, NodePort, headless Service

### Headless Service
**Meaning:** A Service with no cluster IP; DNS returns individual pod IPs so clients or peers discover each other directly. Used with StatefulSets.
**Usage:** "The headless Service returns each replica's IP so the clients can do consistent hashing."
**Related:** StatefulSet, DNS, pod identity, service discovery

### NodePort
**Meaning:** A Service type exposing the same port on every node's IP, usually as a base for external load balancers. Opening it exposes all nodes to that traffic.
**Usage:** "NodePort was the quick hack until the cloud load balancer integration was installed."
**Related:** LoadBalancer, kube-proxy, externalTrafficPolicy, edge

### LoadBalancer Service
**Meaning:** A Service type that provisions a cloud load balancer and wires it to backend endpoints, abstracting per-cloud differences.
**Usage:** "The LoadBalancer annotation picked the internal address type instead of a public one."
**Related:** cloud controller manager, ingress, NodePort, external IP

### EndpointSlice
**Meaning:** The per-Service object holding actual ready pod addresses, split into slices to scale endpoint updates. Control-plane agreement with the Service decides whether traffic flows.
**Usage:** "The Service selector matched no pods, so the EndpointSlice was empty and DNS still resolved."
**Related:** Service, readiness gate, kube-proxy, selector

### Ingress
**Meaning:** A declarative L7 HTTP routing object mapping hosts and paths to Services. An ingress controller implements it; the object alone does nothing.
**Usage:** "Ingress routes the host and path; TLS termination happens on the controller."
**Related:** ingress controller, TLS termination, Gateway API, host rule

### Ingress controller
**Meaning:** The proxy component watching Ingress objects and configuring its data plane accordingly, such as nginx, Traefik or a cloud ALB controller.
**Usage:** "The annotation only worked after we realised it was the other ingress class controller."
**Related:** Ingress, ingress class, load balancer, TLS passthrough

### Gateway API
**Meaning:** The newer role-oriented successor to Ingress, with GatewayClass, Gateway and HTTPRoute objects separating infrastructure, gateway and route ownership.
**Usage:** "We migrated the shared load balancer to a Gateway and delegated HTTPRoutes to each team."
**Related:** Ingress, HTTPRoute, GatewayClass, controller

### Controller / reconciliation loop
**Meaning:** A control loop reading actual state and driving it toward the desired spec until they match. A Deployment, a CNI plugin and an operator all work this way.
**Usage:** "Deleting a pod does nothing permanently because the controller recreates it from the spec."
**Related:** desired state, watch, operator, informer

### API server (kube-apiserver)
**Meaning:** The front door and only component writing to etcd. It authenticates, authorizes, validates and admits every request.
**Usage:** "Every kubectl call is a request to the API server, which is why its latency is the control plane's latency."
**Related:** etcd, admission controller, RBAC, watch cache

### etcd
**Meaning:** The strongly consistent distributed key-value store holding all cluster state. Its latency and disk health set control plane write latency.
**Usage:** "Disk fsync latency on etcd showed up as slow pod scheduling across the whole cluster."
**Related:** raft, quorum, compaction, defrag, etcd backup

### Raft / quorum
**Meaning:** The consensus algorithm by which etcd replicas agree on writes, requiring a strict majority (quorum) to commit. Lose quorum and the control plane is read-only.
**Usage:** "Two of three etcd members went down, so we lost quorum and no writes committed."
**Related:** etcd, leader election, majority, split brain

### kube-scheduler
**Meaning:** Assigns pending pods to feasible nodes by filtering on resources, taints and affinity, then scoring candidates. It never kills running pods.
**Usage:** "The pod stayed Pending because the scheduler's memory filter excluded every node."
**Related:** placement, taints, affinity, resource requests

### kubelet
**Meaning:** The per-node agent applying pod specs via the CRI and reporting status. It also enforces eviction under node resource pressure.
**Usage:** "The kubelet evicted the pod for ephemeral-storage pressure, not memory."
**Related:** CRI, eviction, node pressure, health probe

### Controller manager
**Meaning:** The daemon running the built-in controllers such as Deployment, Node, Job and service account token controllers. Leader-elected for high availability.
**Usage:** "The node status was stuck because the controller manager could not finish leader election."
**Related:** reconciliation loop, leader election, cloud controller manager

### Cloud controller manager
**Meaning:** The out-of-tree controller integrating Kubernetes with a cloud's load balancers, node lifecycle and routes.
**Usage:** "LoadBalancer Services stayed pending until the cloud controller manager got the right IAM permissions."
**Related:** Service LoadBalancer, node lifecycle, cloud provider integration

### kube-proxy
**Meaning:** The per-node component programming iptables or IPVS rules to forward Service virtual IPs to endpoints. Replacing it with an eBPF data path is common at scale.
**Usage:** "Service traffic was dropped because kube-proxy hadn't programmed the new endpoints."
**Related:** ClusterIP, IPVS, iptables, conntrack

### CNI (Container Network Interface)
**Meaning:** The plugin spec for pod networking, assigning pod IPs and wiring them to the cluster network. Each CNI has its own policy and encapsulation choices.
**Usage:** "Pod-to-pod traffic failed after upgrade because the CNI dropped support for old IPAM state."
**Related:** pod network, CNI plugin, IPAM, NetworkPolicy

### NetworkPolicy
**Meaning:** Namespaced firewall rules for pods selecting ingress and egress allowed peers, ports and protocols. Without a supporting CNI they have no effect.
**Usage:** "We default-deny all ingress and list which Services may reach the database."
**Related:** CNI, default deny, ingress egress, pod selector

### ServiceAccount
**Meaning:** The pod's identity for API server authentication, with a projected token as credential and RBAC roles attached.
**Usage:** "The pod could not list pods because its ServiceAccount lacked a RoleBinding to the namespace role."
**Related:** RBAC, projected token, bound service account token, role

### RBAC (Role-Based Access Control)
**Meaning:** Authorization model where Roles or ClusterRoles grant verbs on resources and RoleBindings attach them to users, groups or ServiceAccounts.
**Usage:** "The service account had get but not list, which is why the watch failed."
**Related:** Role, ClusterRole, RoleBinding, authorization mode

### Role vs ClusterRole
**Meaning:** A Role grants permissions within one namespace; a ClusterRole applies cluster-wide, including to non-namespaced resources.
**Usage:** "Node status updates required a ClusterRole because nodes are cluster-scoped."
**Related:** RoleBinding, namespace scope, RBAC, ClusterRoleBinding

### Admission controller
**Meaning:** API server plugin intercepting requests after authentication to validate or mutate them. Enforces policy, defaults and resource quotas.
**Usage:** "The admission webhook mutated the pod and injected the sidecar."
**Related:** mutating webhook, validating webhook, Pod Security Standards, policy engine

### Validating admission webhook
**Meaning:** Calls an external service to accept or reject an API request. A dead webhook blocks all writes to the namespaced resources it covers.
**Usage:** "Deployments failed because the policy webhook's Service had no ready endpoints."
**Related:** admission controller, failurePolicy, mutating webhook, timeout

### Mutating admission webhook
**Meaning:** Modifies incoming objects before persistence, injecting fields such as sidecars, labels and resource defaults.
**Usage:** "The mutating webhook rewrites images to point at the internal mirror."
**Related:** admission controller, sidecar injection, reinvocation policy

### Pod Security Standards (baseline, restricted)
**Meaning:** Built-in admission policies enforcing pod security levels from privileged to restricted without a third-party policy engine.
**Usage:** "Enforcement at restricted rejected our pod because it did not set runAsNonRoot."
**Related:** admission control, securityContext, seccompProfile, policy

### CRD (CustomResourceDefinition)
**Meaning:** Extends the API server with a new resource kind, giving it storage, schema validation and optionally versions and conversion. Operators are built on it.
**Usage:** "The CRD schema rejected our spec because a required field changed between versions."
**Related:** custom resource, operator, conversion webhook, structural schema

### Custom resource (CR)
**Meaning:** An instance of a CRD-managed kind stored in etcd and reconciled by an operator like any built-in resource.
**Usage:** "The custom resource flipped to Degraded after the controller reconciled it."
**Related:** CRD, reconciliation loop, status subresource, desired state

### Operator pattern
**Meaning:** Encoding domain operational knowledge in a controller that watches custom resources and performs workflows such as upgrades, backups and failover.
**Usage:** "The database operator manages failover automatically instead of a runbook."
**Related:** CRD, controller, reconcile, Helm chart

### Helm
**Meaning:** The package manager for Kubernetes, templating manifests into releases and tracking them with helm history for upgrade and rollback.
**Usage:** "Never edit rendered objects directly; change the values and upgrade the release."
**Related:** Helm chart, values, release, rollback

### Helm chart
**Meaning:** A template package of manifests with values files and defaults, versioned independently of application images.
**Usage:** "We bumped the chart version because only the template changed, not the app."
**Related:** values, release, umbrella chart, dependency

### Helm values
**Meaning:** Parameters injected into chart templates, merged from chart defaults and override files. They control replicas, resources, images and features.
**Usage:** "The values file sets replicas to 3 but the PDB still allowed only one unavailable pod."
**Related:** Helm chart, override, template, release

### Kustomize
**Meaning:** A template-free configuration tool applying bases, overlays, patches and generators to raw manifests.
**Usage:** "The production overlay patches replica counts and image tags without touching the base."
**Related:** overlay, patch, Helm, GitOps

### Taint
**Meaning:** A node attribute repelling pods unless they tolerate it, in effects NoSchedule, PreferNoSchedule or NoExecute. NoExecute also evicts running pods.
**Usage:** "We tainted the node for maintenance and it evicted pods that had no toleration."
**Related:** toleration, cordon, drain, node affinity

### Toleration
**Meaning:** A pod permission to schedule onto tainted nodes. It does not attract pods; affinity does that.
**Usage:** "The agent needs a toleration for the control-plane taint or it never lands on masters."
**Related:** taint, DaemonSet, scheduling, nodeSelector

### Node affinity
**Meaning:** Rules attracting pods to nodes by labels, either required or preferred. Required rules are scheduling constraints; preferred rules are soft preferences.
**Usage:** "Required node affinity meant no fallback, so capacity in another zone was never used."
**Related:** nodeSelector, taints and tolerations, pod affinity, topology spread

### Pod anti-affinity
**Meaning:** Scheduling rule spreading replicas apart across nodes or topology domains so one failure does not take the whole Service.
**Usage:** "Anti-affinity across zones kept replicas out of the same failure domain."
**Related:** topology spread constraints, required anti-affinity, failure domain

### Topology spread constraints
**Meaning:** Declarative balancing of matching pods across domains such as zones, with a max skew and behaviour when nodes cannot be scheduled.
**Usage:** "maxSkew 1 stopped all three replicas from landing in the same zone."
**Related:** anti-affinity, maxSkew, whenUnsatisfiable, zone

### HPA (Horizontal Pod Autoscaler)
**Meaning:** Scales pod replica counts from observed metrics such as CPU utilisation against requests or custom metrics. Reacts to a metric, not to scheduling capacity.
**Usage:** "The HPA was at max replicas while the queue kept growing because CPU was not the bottleneck."
**Related:** metrics server, custom metrics, scale target, replica count

### VPA (Vertical Pod Autoscaler)
**Meaning:** Recommends or applies resource requests per container, often restarting pods to resize them. Complements HPA but reacts slowly to spikes.
**Usage:** "VPA recommendations showed our memory requests were three times real usage."
**Related:** resource requests, in-place pod resize, OOMKilled, rightsizing

### Cluster Autoscaler
**Meaning:** Adds or removes nodes based on unschedulable pods and node utilisation, scaling the capacity the HPA depends on.
**Usage:** "HPA wanted more pods but the cluster autoscaler could not add nodes because the instance quota was hit."
**Related:** node group, scale-down, HPA, service quota

### Metrics server
**Meaning:** The cluster component aggregating per-pod and per-node CPU and memory metrics for the resource metrics API.
**Usage:** "kubectl top failed because the metrics server could not reach kubelet on the node."
**Related:** HPA, resource metrics API, kubelet stats, custom metrics

### Resource requests
**Meaning:** Declared CPU and memory a container needs, used by the scheduler for placement and by the kubelet for eviction ordering.
**Usage:** "Requests set to nothing let the pod schedule anywhere and then starve a node."
**Related:** limits, QoS class, overcommit, scheduler

### Resource limits
**Meaning:** Hard ceilings enforced locally by the runtime: CPU throttling and memory OOM kills. Limits do not affect scheduling placement.
**Usage:** "Low CPU limits made the app throttle even though the node was idle."
**Related:** CFS throttling, OOMKilled, requests, Burstable QoS

### QoS class (Guaranteed, Burstable, BestEffort)
**Meaning:** A classification from requests and limits that decides eviction priority under node memory pressure. BestEffort is evicted first.
**Usage:** "Burstable pods with no memory request were evicted before the Guaranteed ones."
**Related:** requests, limits, eviction, node pressure

### Liveness probe
**Meaning:** Health check that restarts the container when it fails repeatedly. Used for deadlocks, not for dependency failures.
**Usage:** "The liveness probe hit a downstream call, so one slow dependency restarted every pod."
**Related:** readiness probe, startup probe, restart, failureThreshold

### Readiness probe
**Meaning:** Health check controlling endpoint membership: failing pods stop receiving Service traffic without being restarted.
**Usage:** "Traffic hit pods before readiness passed and users saw failures at every rollout."
**Related:** EndpointSlice, liveness probe, termination grace period

### Startup probe
**Meaning:** A health check giving slow-starting containers time before liveness and readiness apply, preventing restart loops during boot.
**Usage:** "Without a startup probe the liveness checks killed the app before cache warm-up finished."
**Related:** liveness probe, initialDelaySeconds, failureThreshold

### Graceful termination
**Meaning:** On deletion a pod gets SIGTERM and a grace period, then SIGKILL. Endpoints removal is asynchronous, so traffic can continue briefly.
**Usage:** "The app needs a preStop sleep because endpoints removal lags behind pod shutdown."
**Related:** preStop hook, terminationGracePeriodSeconds, SIGTERM, readiness

### PDB (PodDisruptionBudget)
**Meaning:** Declares how many voluntary disruptions a workload tolerates, blocking drains or upgrades that would breach the budget.
**Usage:** "Node drains were blocked because the PDB allowed zero unavailable while a pod was unhealthy."
**Related:** voluntary disruption, drain, availability, eviction API

### Node cordon
**Meaning:** Marks a node unschedulable while leaving running pods in place. The safe first step before maintenance.
**Usage:** "Cordon first, then drain; skipping cordon lets new pods land mid-drain."
**Related:** drain, scheduling, taint, unschedulable

### Node drain
**Meaning:** Evicts pods from a node via the eviction API respecting PDBs and deletes them, used before maintenance or replacement.
**Usage:** "The drain hung on a pod whose local storage could not be recreated elsewhere."
**Related:** cordon, eviction, PDB, emptyDir

### Namespace
**Meaning:** A virtual cluster partition grouping resources, scoping names and providing the unit for RBAC, quotas and network policy.
**Usage:** "Quotas and RBAC are per namespace, not per team; the namespace layout is the tenancy model."
**Related:** ResourceQuota, RBAC, NetworkPolicy, multi-tenancy

### ResourceQuota
**Meaning:** Limits aggregate requests, limits, counts and storage a namespace may consume, protecting the cluster from a single tenant.
**Usage:** "Deployments failed because the namespace's CPU request quota was exhausted by forgotten pods."
**Related:** LimitRange, namespace, requests, multi-tenancy

### LimitRange
**Meaning:** Applies default and maximum requests and limits to pods or containers in a namespace that omit them.
**Usage:** "The LimitRange defaulted memory limits so low that the app OOMKilled immediately after deploy."
**Related:** ResourceQuota, defaults, limits, namespace

### ConfigMap
**Meaning:** A namespaced key-value object for non-secret configuration, consumed via environment variables or mounted files. Mounted updates propagate eventually, not instantly.
**Usage:** "ConfigMap updates reached the mounted file but the app never reloaded, so it kept the old config."
**Related:** Secret, projected volume, envFrom, immutable ConfigMap

### Secret
**Meaning:** A namespaced object for sensitive values such as tokens and TLS keys, by default only base64-encoded, not encrypted. Real protection requires encryption at rest and RBAC.
**Usage:** "Base64 is not encryption, so we enabled KMS encryption at rest for Secrets."
**Related:** ConfigMap, KMS encryption, service account token, external secret

### External secret / secret store CSI
**Meaning:** Patterns and drivers syncing secrets from a cloud secret manager into Kubernetes Secrets or mounting them directly into pods.
**Usage:** "We stopped committing Secrets to Git and sync them from the external secret store."
**Related:** Secret, secret manager, rotation, CSI driver

### PersistentVolume (PV)
**Meaning:** A cluster-scoped object representing actual storage provisioned statically or by a storage class. It has a lifecycle independent of the pod.
**Usage:** "The PV stayed Released after the PVC was deleted, so the new claim could not bind."
**Related:** PVC, storage class, reclaim policy, volume binding

### PersistentVolumeClaim (PVC)
**Meaning:** A namespaced request for storage by size, access modes and storage class, binding to a matching volume. Drives dynamic provisioning.
**Usage:** "The StatefulSet's volumeClaimTemplates create one PVC per replica, so the data survives pod replacement."
**Related:** PV, storage class, dynamic provisioning, volume expansion

### StorageClass
**Meaning:** A template defining which CSI provisioner to use and with which parameters, reclaim policy and binding mode for dynamic provisioning.
**Usage:** "The storage class was WaitForFirstConsumer, so volumes only appeared once a pod was scheduled."
**Related:** dynamic provisioning, CSI, volumeBindingMode, reclaim policy

### Reclaim policy (Delete vs Retain)
**Meaning:** What happens to backing storage when a claim is deleted. Delete destroys data; Retain keeps it for manual recovery.
**Usage:** "We set Retain on the production storage class so a deleted PVC does not destroy data."
**Related:** PV, storage class, backup, volume lifecycle

### Volume expansion
**Meaning:** Increasing a PVC's size, subject to allowVolumeExpansion on its storage class and filesystem support inside the pod.
**Usage:** "The volume expanded on the array but the filesystem grew only after a pod restart."
**Related:** storage class, PVC, filesystem resize, CSI

### kubeconfig / context
**Meaning:** The client configuration containing clusters, users and namespaces, with a current context selecting which cluster commands target.
**Usage:** "Check your current context before deleting anything; the same command targets a different cluster."
**Related:** context switching, API server, client certificate, credentials

### Rollout / rolling update
**Meaning:** Replacing replicas gradually with surge and maxUnavailable settings, keeping service available while updating.
**Usage:** "The rollout stalled because maxUnavailable was zero and no surge room was left."
**Related:** Deployment, maxSurge, progressDeadlineSeconds, rollback

### Rollback / revision history
**Meaning:** Returning a Deployment to an earlier ReplicaSet revision kept in its history. It re-rolls pods; it does not undo migrations or external state.
**Usage:** "Rolling back the Deployment did not fix the outage because the schema migration was one-way."
**Related:** revisionHistoryLimit, ReplicaSet, rollout undo, data migration

### Finalizer
**Meaning:** A marker on an object preventing deletion until a controller completes cleanup, such as releasing external cloud resources.
**Usage:** "The namespace was stuck Terminating because a finalizer on a custom resource was never removed."
**Related:** deletion, controller, garbage collection, operator

### OwnerReferences / garbage collection
**Meaning:** Parent-child links between objects so dependent resources are deleted when the owner goes, explaining unexpected cascading deletions.
**Usage:** "Deleting the CR removed all its child resources through owner references."
**Related:** finalizer, cascading deletion, ReplicaSet, foreground deletion
