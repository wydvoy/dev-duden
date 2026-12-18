# Cloud Primitives

### Region
**Meaning:** A geographic grouping of cloud data centres with separate API endpoints, quotas and failure domains. Resources and data usually do not cross regions automatically.
**Usage:** "The same service was missing in the other region because AMIs and quotas are regional."
**Related:** availability zone, regional endpoint, data residency, replication

### Availability zone (AZ)
**Meaning:** An isolated failure domain within a region with independent power, cooling and networking, designed so one zone failure does not take the region down.
**Usage:** "All three instances landed in one AZ, so a zone outage was a full outage."
**Related:** region, failure domain, zonal resource, AZ rebalancing

### Zone failure vs region failure
**Meaning:** Zone failures are normal and should be drilled for; region failures affect control planes and cross-zone services. Designs that survive a zone may still share a region-level control plane.
**Usage:** "Multi-AZ protected us from the zone outage but the regional control plane was still a single point of failure."
**Related:** AZ, blast radius, disaster recovery, multi-region

### VPC (Virtual Private Cloud)
**Meaning:** A logically isolated virtual network with an address space, routing, subnets and gateways, enclosing cloud resources.
**Usage:** "The new account had no VPC peering, so private endpoints in the other account were unreachable."
**Related:** CIDR block, subnet, route table, VPC peering

### CIDR block
**Meaning:** The IP address range allocated to a VPC or subnet. Overlapping ranges break peering and hybrid routing, so allocation is planned centrally.
**Usage:** "Peering failed because both VPCs reused the same 10.0.0.0/16 range."
**Related:** VPC, subnet, IP address management, non-overlapping range

### Subnet
**Meaning:** A subdivision of a VPC's address space, usually bound to one AZ and classified public or private by its routing. Where workloads get their addresses.
**Usage:** "The private subnet had no NAT route, so instances could not pull images."
**Related:** AZ, route table, public vs private subnet, IP capacity

### Public vs private subnet
**Meaning:** A public subnet has a route to the internet gateway; a private subnet reaches the internet through NAT or not at all. Public subnets can still expose instances despite security groups.
**Usage:** "The subnet was private, but the managed NAT broke outbound package installation."
**Related:** internet gateway, NAT gateway, egress, route table

### Route table
**Meaning:** The per-subnet routing rules deciding where traffic goes: local, internet gateway, NAT, peering or transit gateway. The longest prefix match wins.
**Usage:** "The default route pointed at a deleted NAT gateway, so all egress black-holed."
**Related:** subnet association, default route, next hop, transitive routing

### Internet gateway (IGW)
**Meaning:** A regional, horizontally scaled component giving a VPC bidirectional internet connectivity. A public subnet is just a route to it.
**Usage:** "Instances had public IPs but no IGW route, so nothing was actually reachable."
**Related:** public subnet, NAT gateway, egress, route table

### NAT gateway
**Meaning:** A managed, zonal outbound network address translation service for private subnets. Per-AZ placement matters: routing through another zone's gateway creates a dependency on that zone.
**Usage:** "One shared NAT gateway across all zones made a zone failure take outbound traffic down everywhere."
**Related:** private subnet, zonal dependency, egress cost, connectivity

### Security group (SG)
**Meaning:** A stateful, allow-only virtual firewall attached to an instance or network interface, evaluating inbound and outbound rules. There is no deny rule; absence of allow means deny.
**Usage:** "The security group allowed inbound but not outbound ephemeral return traffic from the peer."
**Related:** stateful firewall, NACL, source security group, port rule

### NACL (network ACL)
**Meaning:** A stateless subnet-level firewall with ordered allow and deny rules, evaluated for both request and return traffic. Differs from stateful security groups.
**Usage:** "The NACL blocked ephemeral return ports, so connections started but never completed."
**Related:** security group, stateless, ephemeral ports, rule order

### VPC peering
**Meaning:** A non-transitive, one-to-one network connection between two VPCs requiring non-overlapping CIDRs and routes in both directions.
**Usage:** "Peering A-B and B-C did not give A-C connectivity because peering is not transitive."
**Related:** transit gateway, route table, non-overlapping CIDR, connectivity

### Transit gateway
**Meaning:** A regional hub routing between many VPCs and on-premise connections with its own route tables and attachments. Solves the peering mesh problem.
**Usage:** "Everything routes through the transit gateway, so its route table is the source of truth for hybrid connectivity."
**Related:** VPC peering, hub and spoke, route propagation, attachment

### Private endpoint / private link
**Meaning:** An interface in a customer's subnet reaching a provider service without traversing the public internet or requiring an internet gateway.
**Usage:** "Private endpoints removed the need for a NAT gateway just to reach object storage."
**Related:** private connectivity, endpoint policy, DNS, egress

### Bastion host
**Meaning:** A hardened, minimal instance in a public subnet used as the only inbound SSH or RDP entry point to private instances.
**Usage:** "Nothing in the private subnet accepts inbound connections except through the bastion."
**Related:** jump host, SSH, session manager, public subnet

### IAM role
**Meaning:** A cloud identity assumable by a service, workload or human that carries permissions via attached policies. Preferred over long-lived access keys.
**Usage:** "The instance profile gives the workload a role, so there are no static credentials to rotate."
**Related:** assume role, IAM policy, instance profile, temporary credentials

### IAM policy
**Meaning:** A JSON document allowing or denying actions on resources under conditions. Effective permissions are the combination of identity and resource policies, with explicit deny winning.
**Usage:** "An explicit deny in the service control policy overrode the allow in the role."
**Related:** role, permission boundary, SCP, least privilege

### Least privilege
**Meaning:** Granting only the actions on only the resources a workload actually needs, reducing both blast radius and the value of stolen credentials.
**Usage:** "The role allowed star on all buckets, which turned one compromised pod into a full data account breach."
**Related:** IAM policy, permission boundary, access analyzer, blast radius

### Permission boundary
**Meaning:** A ceiling policy limiting the maximum permissions an entity can receive no matter what its identity policy says, enabling safe delegation.
**Usage:** "Developers can create roles freely because the permission boundary blocks privilege escalation."
**Related:** IAM policy, delegated administration, SCP, least privilege

### Service control policy (SCP)
**Meaning:** An organisation-level guardrail restricting what accounts and their roles may do, even for account administrators. It grants nothing by itself.
**Usage:** "The account admin still could not leave the region because the SCP denied it."
**Related:** IAM policy, permission boundary, organisation, guardrail

### Assume role / STS
**Meaning:** Exchanging one identity for temporary credentials on another role via the security token service. The basis of cross-account access and workload identity.
**Usage:** "The pipeline assumes a deploy role in the target account rather than storing long-lived keys."
**Related:** IAM role, STS token, role chaining, session duration

### Temporary credentials
**Meaning:** Short-lived access key, secret and session token issued when a role is assumed, reducing exposure from leaked credentials.
**Usage:** "The leaked credentials expired in an hour, unlike the old static IAM user keys."
**Related:** STS, access key, rotation, OIDC federation

### OIDC federation (workload identity)
**Meaning:** Trusting an external OIDC token, such as a CI job or Kubernetes service account token, to assume a cloud role without stored keys.
**Usage:** "The CI job authenticates via OIDC, so there are no cloud secrets in the CI configuration."
**Related:** service account token, assume role, token exchange, audience claim

### Instance profile
**Meaning:** The attachment mechanism delivering a role's credentials to an instance through its metadata service. It is how a host gets cloud permissions without keys on disk.
**Usage:** "The pod used the node's instance profile because pod identity was not configured."
**Related:** IAM role, metadata service, IMDSv2, workload identity

### Metadata service (IMDS)
**Meaning:** The instance-local endpoint serving identity, network and temporary credentials. A common SSRF target and the reason IMDSv2 exists.
**Usage:** "SSRF reached the metadata service and returned the instance role's credentials."
**Related:** IMDSv2, SSRF, instance profile, hop limit

### Service-linked role
**Meaning:** A role owned and managed by the cloud service itself so it can manage resources inside the customer's account. Often auto-created.
**Usage:** "The autoscaler had no service-linked role in the new account, so scale operations failed."
**Related:** IAM role, managed service, trust policy, permissions

### Service quota
**Meaning:** A per-account, usually per-region ceiling on resource counts such as vCPUs, IP addresses or load balancers. Hitting one looks exactly like a capacity failure.
**Usage:** "Scale-out failed at the vCPU quota even though the region had capacity."
**Related:** quota increase, capacity planning, rate limit, request limit

### API throttling / rate limiting
**Meaning:** Provider-side rejection of excess API calls per account and region. Retries without backoff make the throttle wall worse. Control-plane calls are affected too.
**Usage:** "A retry storm in our deploy tool triggered throttling and slowed every other automation in the account."
**Related:** exponential backoff, jitter, quota, retry budget

### Object storage
**Meaning:** Flat, durable, eventually or strongly consistent storage of immutable objects behind an HTTP API. Cheap and massively scalable, not a POSIX filesystem.
**Usage:** "Object storage has no rename, so atomic publishes need a manifest pointer."
**Related:** bucket, object key, consistency, lifecycle policy

### Bucket
**Meaning:** A namespace and policy container for objects, usually with a globally or regionally unique name and its own access policy.
**Usage:** "The bucket policy conflicted with public access block, so the release artifacts were private."
**Related:** object storage, bucket policy, ACL, versioning

### Object key
**Meaning:** The full identifier of an object, with prefixes used to mimic directories. Listing, partitioning and hot keys are prefix-driven.
**Usage:** "Hot keys under one prefix limited throughput until we spread writes across prefixes."
**Related:** prefix, partitioning, object storage, key layout

### Object versioning
**Meaning:** Keeping prior versions of overwritten or deleted objects, enabling rollback and protecting against deletion and ransomware.
**Usage:** "We recovered the deleted objects from versioning; without it they would have been gone."
**Related:** delete marker, lifecycle, immutability, bucket policy

### Lifecycle policy
**Meaning:** Rules automatically transitioning objects between storage classes and expiring old versions, incomplete uploads and delete markers.
**Usage:** "Incomplete multipart uploads were worth thousands before we added an expiry rule."
**Related:** storage class, retention, expiration, cost control

### Storage class
**Meaning:** A durability, latency and price tier for object data, trading cheaper storage for retrieval cost and delay. Infrequent access on hot data costs more than standard.
**Usage:** "Archive tier was cheap per byte but expensive on the retrieval storm during the incident."
**Related:** lifecycle policy, retrieval fee, access pattern, cold data

### Presigned URL
**Meaning:** A time-limited signed URL granting access to one object operation without sharing credentials. Its expiry is part of the security model.
**Usage:** "The upload used a presigned URL so the app server never proxies large payloads."
**Related:** object storage, IAM signature, URL expiry, direct upload

### Block storage (network disk)
**Meaning:** Network-attached virtual disks presented as block devices to instances, with provisioned size, IOPS and throughput. Usually zonal.
**Usage:** "The volume was in a different AZ, so the instance could not attach it."
**Related:** volume, IOPS, throughput, attach detach

### IOPS / provisioned IOPS
**Meaning:** Input/output operations per second, either burst-credit based or explicitly provisioned. Provisioned IOPS without matching throughput still bottlenecks on sequential workloads.
**Usage:** "Latency spiked when we ran out of burst credits, not because IOPS were provisioned too low."
**Related:** throughput, burst credits, block storage, baseline performance

### Throughput / burst credits
**Meaning:** Sequential data rate of a volume or instance, and the credit bucket permitting temporary performance above baseline. Credits empty silently under sustained load.
**Usage:** "The disk was fast for an hour and then collapsed when the burst credits ran out."
**Related:** IOPS, baseline, block storage, throughput bottleneck

### Volume snapshot
**Meaning:** A point-in-time, usually incremental copy of a block volume, stored in object storage and restorable into new volumes. Snapshots are crash-consistent unless quiesced.
**Usage:** "We snapshot before upgrades, but application consistency requires more than a disk snapshot."
**Related:** backup, crash consistency, incremental backup, restore

### Shared file storage (EFS, NFS service)
**Meaning:** Managed network filesystems mountable from many instances or pods, offering POSIX semantics with latency and throughput different from local block storage.
**Usage:** "We moved shared state to managed NFS so multiple replicas could mount the same path."
**Related:** NAS, mount target, ReadWriteMany, POSIX semantics

### Managed database
**Meaning:** A provider-operated database service handling patching, failover and backups within configurable bounds, trading control for operational effort.
**Usage:** "Managed does not mean zero ops; failover, parameter groups and maintenance windows still need attention."
**Related:** multi-AZ, read replica, automated backups, maintenance window

### Multi-AZ database (standby)
**Meaning:** Synchronised primary and standby in separate zones so a zone failure triggers failover. Not a read-scaling feature unless replicas are also used.
**Usage:** "The standby in another AZ handled the failover with a short DNS reconnect."
**Related:** failover, synchronous replication, endpoint DNS, read replica

### Read replica
**Meaning:** An asynchronously replicated read-only copy used for read scaling or offload, with replication lag that applications must tolerate.
**Usage:** "Reads hit the replica and returned stale data right after writes."
**Related:** replication lag, eventual consistency, failover, async replication

### Database endpoint / DNS failover
**Meaning:** Managed databases often expose one DNS name that is repointed during failover, so clients must re-resolve and not cache IPs indefinitely.
**Usage:** "The failover worked but the app cached the old IP and stayed down for another ten minutes."
**Related:** DNS TTL, connection pool, failover, endpoint

### Automated backups / point-in-time recovery
**Meaning:** Provider-managed snapshots plus continuous log archiving that allow restoring to any point within the retention window.
**Usage:** "We restored to five minutes before the bad migration rather than to last night's snapshot."
**Related:** RPO, retention window, WAL archive, restore drill

### Autoscaling group (ASG)
**Meaning:** A controller maintaining a desired number of instances from a launch template, adding or removing instances on policy or replacing failed health checks.
**Usage:** "The ASG replaced instances that failed the load balancer health check, not the instance check."
**Related:** launch template, desired capacity, health check, scaling policy

### Launch template / launch configuration
**Meaning:** The immutable specification of instance type, image, network and user data an autoscaling group instantiates. Launch configurations are the older, less capable form.
**Usage:** "We versioned the launch template instead of editing the ASG in place."
**Related:** ASG, immutable infrastructure, user data, instance type

### Target tracking scaling
**Meaning:** An autoscaling policy adjusting capacity to hold a metric such as average CPU or request count per target near a chosen value.
**Usage:** "Target tracking on CPU could not keep up because the workload was queue-bound, not CPU-bound."
**Related:** ASG, scaling policy, metric math, HPA

### Step scaling / scheduled scaling
**Meaning:** Step scaling reacts in steps to metric breaches; scheduled scaling changes capacity at known times. Scheduled scaling handles predictable load that reactive policies miss.
**Usage:** "We added scheduled scaling because the morning spike hit before reactive scaling could respond."
**Related:** target tracking, warm-up time, capacity headroom, ASG

### Scale-in protection / lifecycle hook
**Meaning:** Mechanisms to stop the autoscaler from terminating an instance before draining connections, finishing jobs or taking a final backup.
**Usage:** "Scale-in killed instances mid-request until we added a lifecycle hook and a drain step."
**Related:** termination lifecycle, connection draining, ASG, graceful shutdown

### KMS (Key Management Service)
**Meaning:** Managed key storage and cryptographic operations under access policies, with envelope encryption used by most other cloud services. Losing a key means losing the data.
**Usage:** "Deleting the KMS key caused the database and every encrypted snapshot to become unreadable."
**Related:** envelope encryption, key policy, key rotation, data key

### Envelope encryption
**Meaning:** Encrypting data with a data key, then encrypting that key with a master key. Only the small wrapped key needs the KMS call per object.
**Usage:** "The data key is stored wrapped next to the object, so decrypt is one KMS call."
**Related:** KMS, data key, master key, server-side encryption

### Secret manager
**Meaning:** Managed storage for secrets with encryption, access policies and rotation support, retrieved at runtime instead of stored in config files.
**Usage:** "The app fetches the database password from the secret manager at startup, not from an environment file."
**Related:** KMS, rotation, external secrets, versioned secret

### Secret rotation
**Meaning:** Periodically replacing credentials with new values while old ones stay valid during propagation. Rotation without consumer reload leaves stale secrets in running processes.
**Usage:** "The secret rotated but the app kept the old credentials until we restarted it."
**Related:** secret manager, dynamic secrets, reload, dual credentials

### Dynamic secrets
**Meaning:** Credentials generated on demand with a bounded lease and automatically revoked, eliminating standing long-lived credentials.
**Usage:** "Each CI job gets dynamic database credentials that expire when the lease does."
**Related:** secret manager, lease, TTL, revocation

### Reserved instances / savings plans
**Meaning:** Commitments to a term or hourly spend in exchange for lower rates. A financial commitment, not a capacity reservation.
**Usage:** "We bought compute savings plans for the steady baseline and kept burst on on-demand."
**Related:** commitment, discount, coverage, utilisation

### Capacity reservation
**Meaning:** A guarantee that instances of a type can be launched in a zone, distinct from a pricing discount. Often confused with reserved instances.
**Usage:** "Savings plans did not help during the regional capacity crunch because we had no reservation."
**Related:** reserved instances, on-demand capacity, zonal capacity, quota

### Spot / preemptible instances
**Meaning:** Discounted spare capacity that the provider can reclaim on short notice. Good for interruptible, stateless or checkpointable work.
**Usage:** "Batch runs on spot with checkpointing, so interruptions cost minutes, not the job."
**Related:** interruption notice, spot fleet, checkpointing, price

### Spot interruption handling
**Meaning:** Responding to the advance notice by draining work, saving state and requesting replacement capacity before termination.
**Usage:** "We watch the interruption endpoint and checkpoint within the notice window."
**Related:** spot instances, graceful drain, checkpoint, replacement capacity

### On-demand pricing
**Meaning:** Pay-as-you-go capacity with no commitment, the most flexible and most expensive rate. The baseline other pricing models are compared against.
**Usage:** "We chose on-demand pricing because the test servers only run for a few hours each month."
**Related:** spot, reserved instances, savings plans, unit economics

### Cost allocation tags
**Meaning:** Metadata labels on resources enabling cost reporting by team, product or environment. Untagged resources show up as unallocated spend.
**Usage:** "Half the spend was unallocated because tags were optional in the provisioning templates."
**Related:** tagging policy, showback, chargeback, cost explorer
### Chargeback / showback
**Meaning:** Allocating cloud cost to consuming teams, either as internal billing (chargeback) or visibility only (showback).
**Usage:** "Showback made each team's spend visible without changing their budget process."
**Related:** cost allocation tags, cost centre, unit cost, FinOps
### Unit economics / cost per request
**Meaning:** Cost measured against a business unit such as per request, per tenant or per GB processed, which is what efficiency work should optimise. Total bill alone hides growth effects.
**Usage:** "The bill went up but cost per request went down, which is the metric that matters."
**Related:** FinOps, cost allocation, efficiency, cloud spend
### Egress / data transfer cost
**Meaning:** Charges for data leaving a region, AZ or the provider's network. Cross-AZ traffic is often the silent surprise in a chatty architecture.
**Usage:** "Cross-zone traffic between services cost more per month than the instances themselves."
**Related:** NAT gateway, cross-AZ traffic, data transfer, pricing
### Tagging policy
**Meaning:** Mandatory resource metadata enforced at provision time so ownership, lifecycle and cost attribution work later.
**Usage:** "Provisioning fails without an owner tag, so the cost report stays complete."
**Related:** cost allocation, policy as code, inventory, IAM conditions
