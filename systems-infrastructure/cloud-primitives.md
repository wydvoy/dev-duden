# Cloud Primitives

### Region
**Meaning:** A geographic grouping of cloud data centres with separate API endpoints, quotas and failure domains. Resources and data usually do not cross regions automatically.
**Usage:** "The same service was missing in the other region because AMIs and quotas are regional."
**Related:** availability zone, regional endpoint, data residency, replication
**Plain:** A region is a group of cloud data centres in one area of the world. Each has its own access points, limits and failures, and things usually don't copy between regions by themselves.
**Simple:** Your saved game lives on the European server. Log in on the American server and that character isn't there.

### Availability zone (AZ)
**Meaning:** An isolated failure domain within a region with independent power, cooling and networking, designed so one zone failure does not take the region down.
**Usage:** "All three instances landed in one AZ, so a zone outage was a full outage."
**Related:** region, failure domain, zonal resource, AZ rebalancing
**Plain:** An availability zone is a separate part of a cloud region with its own power, cooling and network, so one zone breaking shouldn't stop the whole region.
**Simple:** A hospital has three wings with separate generators. A blackout in one wing leaves the other two lights on.

### Zone failure vs region failure
**Meaning:** Zone failures are normal and should be drilled for; region failures affect control planes and cross-zone services. Designs that survive a zone may still share a region-level control plane.
**Usage:** "Multi-AZ protected us from the zone outage but the regional control plane was still a single point of failure."
**Related:** AZ, blast radius, disaster recovery, multi-region
**Plain:** Zone failures are common and worth practising for; region failures also hit the shared controls of the whole region. A setup spread across zones can still depend on one region-wide control.
**Simple:** Your apartment has backup lights on every floor, but they all hang off one building switch. A floor outage is fine; a broken switch isn't.

### VPC (Virtual Private Cloud)
**Meaning:** A logically isolated virtual network with an address space, routing, subnets and gateways, enclosing cloud resources.
**Usage:** "The new account had no VPC peering, so private endpoints in the other account were unreachable."
**Related:** CIDR block, subnet, route table, VPC peering
**Plain:** A virtual private cloud is a walled-off network inside a cloud provider. It has its own address range, roads between parts, and doors to the outside around your resources.
**Simple:** A gated neighbourhood inside a big city: its own street names, its own gates, and outsiders can't just drive in.

### CIDR block
**Meaning:** The IP address range allocated to a VPC or subnet. Overlapping ranges break peering and hybrid routing, so allocation is planned centrally.
**Usage:** "Peering failed because both VPCs reused the same 10.0.0.0/16 range."
**Related:** VPC, subnet, IP address management, non-overlapping range
**Plain:** A CIDR block is the range of network addresses given to a private network or part of it. If two networks use overlapping ranges, connecting them breaks, so ranges are planned in one place.
**Simple:** Two towns both number their houses 1 to 100. Merge them and a letter to house 42 doesn't know where to go.

### Subnet
**Meaning:** A subdivision of a VPC's address space, usually bound to one AZ and classified public or private by its routing. Where workloads get their addresses.
**Usage:** "The private subnet had no NAT route, so instances could not pull images."
**Related:** AZ, route table, public vs private subnet, IP capacity
**Plain:** A subnet is a slice of a private cloud network's address range, usually inside one availability zone. Its routes decide whether it counts as public or private, and machines get their addresses from it.
**Simple:** A big office floor is split into rooms. Each desk gets a number from its room, and only some rooms have doors to the street.

### Public vs private subnet
**Meaning:** A public subnet has a route to the internet gateway; a private subnet reaches the internet through NAT or not at all. Public subnets can still expose instances despite security groups.
**Usage:** "The subnet was private, but the managed NAT broke outbound package installation."
**Related:** internet gateway, NAT gateway, egress, route table
**Plain:** A public subnet has a direct road to the internet; a private one reaches out only through an address-swapping relay, or not at all. A public one can still expose machines even with firewall rules.
**Simple:** One office room has a street door. The other room's mail goes through the front desk, which sends letters out but never lets visitors in.

### Route table
**Meaning:** The per-subnet routing rules deciding where traffic goes: local, internet gateway, NAT, peering or transit gateway. The longest prefix match wins.
**Usage:** "The default route pointed at a deleted NAT gateway, so all egress black-holed."
**Related:** subnet association, default route, next hop, transitive routing
**Plain:** A route table is a subnet's list of rules for where network traffic goes next. When several rules match an address, the most specific one wins.
**Simple:** A sorting office sends mail for 'Main Street 12' to one van, and anything else for 'Main Street' to another. The exact address wins.

### Internet gateway (IGW)
**Meaning:** A regional, horizontally scaled component giving a VPC bidirectional internet connectivity. A public subnet is just a route to it.
**Usage:** "Instances had public IPs but no IGW route, so nothing was actually reachable."
**Related:** public subnet, NAT gateway, egress, route table
**Plain:** An internet gateway is the cloud part that lets a private network talk to the internet in both directions. A public subnet is simply one with a route pointing to it.
**Simple:** A gated estate's main gate: cars come in and go out through it. Houses with a road to the gate can get visitors.

### NAT gateway
**Meaning:** A managed, zonal outbound network address translation service for private subnets. Per-AZ placement matters: routing through another zone's gateway creates a dependency on that zone.
**Usage:** "One shared NAT gateway across all zones made a zone failure take outbound traffic down everywhere."
**Related:** private subnet, zonal dependency, egress cost, connectivity
**Plain:** A NAT gateway lets machines in a private subnet reach out to the internet without being reachable from it. It lives in one zone, so routing other zones through it makes them depend on that zone.
**Simple:** Three floors share one mail room on floor one. When floor one floods, nobody in the building can send letters.

### Security group (SG)
**Meaning:** A stateful, allow-only virtual firewall attached to an instance or network interface, evaluating inbound and outbound rules. There is no deny rule; absence of allow means deny.
**Usage:** "The security group allowed inbound but not outbound ephemeral return traffic from the peer."
**Related:** stateful firewall, NACL, source security group, port rule
**Plain:** A security group is a virtual firewall on a machine that only lists what's allowed; anything not listed is blocked. It remembers connections, so replies to allowed traffic come back automatically.
**Simple:** A party guest list: names on it get in, everyone else doesn't. Once you're in, the bouncer lets you back out freely.

### NACL (network ACL)
**Meaning:** A stateless subnet-level firewall with ordered allow and deny rules, evaluated for both request and return traffic. Differs from stateful security groups.
**Usage:** "The NACL blocked ephemeral return ports, so connections started but never completed."
**Related:** security group, stateless, ephemeral ports, rule order
**Plain:** A network ACL is a firewall for a whole subnet with numbered allow and deny rules. Unlike a security group, it doesn't remember connections, so replies must be allowed separately.
**Simple:** A gate guard checks every person both coming in and going out. Forget to allow the way out, and visitors get stuck inside.

### VPC peering
**Meaning:** A non-transitive, one-to-one network connection between two VPCs requiring non-overlapping CIDRs and routes in both directions.
**Usage:** "Peering A-B and B-C did not give A-C connectivity because peering is not transitive."
**Related:** transit gateway, route table, non-overlapping CIDR, connectivity
**Plain:** VPC peering is a direct link between exactly two private cloud networks. Their address ranges must not overlap, both sides need routes, and links don't chain: A–B plus B–C doesn't connect A to C.
**Simple:** You're friends with Bea, and Bea is friends with Cal. That doesn't make Cal your friend; you need to meet him yourself.

### Transit gateway
**Meaning:** A regional hub routing between many VPCs and on-premise connections with its own route tables and attachments. Solves the peering mesh problem.
**Usage:** "Everything routes through the transit gateway, so its route table is the source of truth for hybrid connectivity."
**Related:** VPC peering, hub and spoke, route propagation, attachment
**Plain:** A transit gateway is a central hub inside one region that connects many private networks and office networks. Instead of linking every pair, each connects once to the hub, which has its own routing rules.
**Simple:** Instead of a road between every pair of towns, all buses go through one central station that tells each where to go.

### Private endpoint / private link
**Meaning:** An interface in a customer's subnet reaching a provider service without traversing the public internet or requiring an internet gateway.
**Usage:** "Private endpoints removed the need for a NAT gateway just to reach object storage."
**Related:** private connectivity, endpoint policy, DNS, egress
**Plain:** A private endpoint is a connection point inside your own subnet that reaches a provider's service directly, without traffic going over the public internet or needing an internet gateway.
**Simple:** A private hallway from your office straight into the bank next door, so you never step out onto the street.

### Bastion host
**Meaning:** A hardened, minimal instance in a public subnet used as the only inbound SSH or RDP entry point to private instances.
**Usage:** "Nothing in the private subnet accepts inbound connections except through the bastion."
**Related:** jump host, SSH, session manager, public subnet
**Plain:** A bastion host is a small, locked-down machine in a public subnet. It is the only way people can log in remotely to the private machines behind it.
**Simple:** A castle has one guarded drawbridge. Visitors to any inner room must cross it first and get checked by the guard.

### IAM role
**Meaning:** A cloud identity assumable by a service, workload or human that carries permissions via attached policies. Preferred over long-lived access keys.
**Usage:** "The instance profile gives the workload a role, so there are no static credentials to rotate."
**Related:** assume role, IAM policy, instance profile, temporary credentials
**Plain:** An IAM role is a cloud identity a service, program or person can temporarily take on. Its permissions come from attached rules, and it's preferred over keeping long-lasting secret keys.
**Simple:** A 'lifeguard' vest hangs by the pool. Whoever puts it on may close the pool; take it off and that power goes.

### IAM policy
**Meaning:** A JSON document allowing or denying actions on resources under conditions. Effective permissions are the combination of identity and resource policies, with explicit deny winning.
**Usage:** "An explicit deny in the service control policy overrode the allow in the role."
**Related:** role, permission boundary, SCP, least privilege
**Plain:** An IAM policy is a written document that allows or forbids certain actions on certain resources, sometimes only under conditions. When rules combine, an explicit 'forbid' always beats an 'allow'.
**Simple:** Your mom says you can have cookies; your dad says no cookies before dinner. Before dinner, the no wins.

### Least privilege
**Meaning:** Granting only the actions on only the resources a workload actually needs, reducing both blast radius and the value of stolen credentials.
**Usage:** "The role allowed star on all buckets, which turned one compromised pod into a full data account breach."
**Related:** IAM policy, permission boundary, access analyzer, blast radius
**Plain:** Least privilege means giving a program permission to do only the actions it truly needs, on only the things it needs. If it's misused or its keys are stolen, less can go wrong.
**Simple:** The dog walker gets a key to the side gate only, not the front door, so a lost key can't open the house.

### Permission boundary
**Meaning:** A ceiling policy limiting the maximum permissions an entity can receive no matter what its identity policy says, enabling safe delegation.
**Usage:** "Developers can create roles freely because the permission boundary blocks privilege escalation."
**Related:** IAM policy, delegated administration, SCP, least privilege
**Plain:** A permission boundary is a ceiling on the most permissions a cloud identity can ever have, whatever its own rules grant. It lets teams hand out role creation safely.
**Simple:** Parents let a kid pick any movie, but the TV's lock blocks anything rated above PG. The kid's choice can't go past it.

### Service control policy (SCP)
**Meaning:** An organisation-level guardrail restricting what accounts and their roles may do, even for account administrators. It grants nothing by itself.
**Usage:** "The account admin still could not leave the region because the SCP denied it."
**Related:** IAM policy, permission boundary, organisation, guardrail
**Plain:** A service control policy is an organisation-wide rule limiting what whole accounts can do, even their administrators. It only restricts; it never grants anything by itself.
**Simple:** A school bans phones in class. Even a class president can't allow them, and the ban alone doesn't give anyone new privileges.

### Assume role / STS
**Meaning:** Exchanging one identity for temporary credentials on another role via the security token service. The basis of cross-account access and workload identity.
**Usage:** "The pipeline assumes a deploy role in the target account rather than storing long-lived keys."
**Related:** IAM role, STS token, role chaining, session duration
**Plain:** Assuming a role means trading your current identity for short-lived credentials belonging to another role, issued by the cloud's token service. This is how access across accounts and from running programs usually works.
**Simple:** At a hotel desk you show your ID and get a key card for room 12 that stops working at checkout.

### Temporary credentials
**Meaning:** Short-lived access key, secret and session token issued when a role is assumed, reducing exposure from leaked credentials.
**Usage:** "The leaked credentials expired in an hour, unlike the old static IAM user keys."
**Related:** STS, access key, rotation, OIDC federation
**Plain:** Temporary credentials are a short-lived set of access key, secret and session token handed out when a role is taken on. A leaked set stops working soon, limiting the damage.
**Simple:** A day pass to the gym. If someone finds it in the trash tomorrow, it no longer opens the door.

### OIDC federation (workload identity)
**Meaning:** Trusting an external OIDC token, such as a CI job or Kubernetes service account token, to assume a cloud role without stored keys.
**Usage:** "The CI job authenticates via OIDC, so there are no cloud secrets in the CI configuration."
**Related:** service account token, assume role, token exchange, audience claim
**Plain:** OIDC federation lets the cloud trust a signed identity token from an outside system, such as a build job, and give it a role. No stored keys are needed.
**Simple:** A theme park accepts your school ID at the gate and gives you a wristband, so you never needed a separate park password.

### Instance profile
**Meaning:** The attachment mechanism delivering a role's credentials to an instance through its metadata service. It is how a host gets cloud permissions without keys on disk.
**Usage:** "The pod used the node's instance profile because pod identity was not configured."
**Related:** IAM role, metadata service, IMDSv2, workload identity
**Plain:** An instance profile attaches a role to a virtual machine so the machine can fetch that role's credentials from a local information service. The host gets cloud permissions without keys saved on its disk.
**Simple:** A company car comes with a fuel card in the glovebox. Whoever drives it can fill up without carrying their own card.

### Metadata service (IMDS)
**Meaning:** The instance-local endpoint serving identity, network and temporary credentials. A common SSRF target and the reason IMDSv2 exists.
**Usage:** "SSRF reached the metadata service and returned the instance role's credentials."
**Related:** IMDSv2, SSRF, instance profile, hop limit
**Plain:** The metadata service is a local address on each cloud machine that hands out its identity, network details and temporary credentials. Attackers often try to trick servers into fetching it, which is why a safer version exists.
**Simple:** A hotel room phone that tells callers the room's spare key code. Trick the room into dialing it and the code leaks out.

### Service-linked role
**Meaning:** A role owned and managed by the cloud service itself so it can manage resources inside the customer's account. Often auto-created.
**Usage:** "The autoscaler had no service-linked role in the new account, so scale operations failed."
**Related:** IAM role, managed service, trust policy, permissions
**Plain:** A service-linked role is a role created and controlled by a cloud service itself, letting that service manage resources inside your account. It's often created automatically.
**Simple:** The building's cleaning company keeps its own master key so it can tidy every office without asking each tenant.

### Service quota
**Meaning:** A per-account, usually per-region ceiling on resource counts such as vCPUs, IP addresses or load balancers. Hitting one looks exactly like a capacity failure.
**Usage:** "Scale-out failed at the vCPU quota even though the region had capacity."
**Related:** quota increase, capacity planning, rate limit, request limit
**Plain:** A service quota is a limit on how many of a resource one account can use, usually per region, like processors or addresses. Hitting it looks just like the cloud being out of capacity.
**Simple:** The library has plenty of books, but your card allows only five. The sixth checkout fails as if the shelf were empty.

### API throttling / rate limiting
**Meaning:** Provider-side rejection of excess API calls per account and region. Retries without backoff make the throttle wall worse. Control-plane calls are affected too.
**Usage:** "A retry storm in our deploy tool triggered throttling and slowed every other automation in the account."
**Related:** exponential backoff, jitter, quota, retry budget
**Plain:** API throttling is when a cloud provider rejects calls beyond a set rate for an account and region. Retrying immediately makes it worse, and it can slow management actions too.
**Simple:** A coffee shop takes ten orders a minute. Customers who keep shouting orders at once only make the line slower for everyone.

### Object storage
**Meaning:** Flat, durable, eventually or strongly consistent storage of immutable objects behind an HTTP API. Cheap and massively scalable, not a POSIX filesystem.
**Usage:** "Object storage has no rename, so atomic publishes need a manifest pointer."
**Related:** bucket, object key, consistency, lifecycle policy
**Plain:** Object storage keeps whole files as unchangeable items in one flat collection, reached over the web. It's cheap and grows enormously, but it isn't a normal folder-based drive.
**Simple:** A coat check gives you a ticket for your coat. Hand in a new coat or take yours back, never alter one on its hook.

### Bucket
**Meaning:** A namespace and policy container for objects, usually with a globally or regionally unique name and its own access policy.
**Usage:** "The bucket policy conflicted with public access block, so the release artifacts were private."
**Related:** object storage, bucket policy, ACL, versioning
**Plain:** A bucket is a named container for stored files in object storage, with its own access rules. Its name usually must be unique across the provider or region.
**Simple:** A labelled storage box in a shared warehouse: one owner, one lock, and no other box anywhere may have the same name.

### Object key
**Meaning:** The full identifier of an object, with prefixes used to mimic directories. Listing, partitioning and hot keys are prefix-driven.
**Usage:** "Hot keys under one prefix limited throughput until we spread writes across prefixes."
**Related:** prefix, partitioning, object storage, key layout
**Plain:** An object key is the full name of a stored file, often with slash-separated prefixes that look like folders. Listing, splitting and traffic hot spots all depend on those prefixes.
**Simple:** Photo names like 'trip/beach/1.jpg' look like folders, but they're just long labels sorted alphabetically in one big drawer.

### Object versioning
**Meaning:** Keeping prior versions of overwritten or deleted objects, enabling rollback and protecting against deletion and ransomware.
**Usage:** "We recovered the deleted objects from versioning; without it they would have been gone."
**Related:** delete marker, lifecycle, immutability, bucket policy
**Plain:** Object versioning keeps older copies whenever a stored file is replaced or deleted. You can roll back mistakes or recover files after accidental or malicious deletion.
**Simple:** You save over your essay by accident, then open the file's history and bring back yesterday's version.

### Lifecycle policy
**Meaning:** Rules automatically transitioning objects between storage classes and expiring old versions, incomplete uploads and delete markers.
**Usage:** "Incomplete multipart uploads were worth thousands before we added an expiry rule."
**Related:** storage class, retention, expiration, cost control
**Plain:** A lifecycle policy is a set of rules that automatically moves stored files to cheaper tiers as they age and deletes old versions, unfinished uploads and leftover delete markers.
**Simple:** A fridge that moves leftovers to the freezer after two days and throws away anything forgotten for a month.

### Storage class
**Meaning:** A durability, latency and price tier for object data, trading cheaper storage for retrieval cost and delay. Infrequent access on hot data costs more than standard.
**Usage:** "Archive tier was cheap per byte but expensive on the retrieval storm during the incident."
**Related:** lifecycle policy, retrieval fee, access pattern, cold data
**Plain:** A storage class is a price tier for stored files that trades cheaper storage for higher cost and delay to read them back. Using a cheap rare-access tier for often-read files costs more.
**Simple:** A storage unit across town is cheap per month, but every trip to fetch your bike costs gas and an afternoon.

### Presigned URL
**Meaning:** A time-limited signed URL granting access to one object operation without sharing credentials. Its expiry is part of the security model.
**Usage:** "The upload used a presigned URL so the app server never proxies large payloads."
**Related:** object storage, IAM signature, URL expiry, direct upload
**Plain:** A presigned URL is a web link signed so anyone holding it can do one action on one stored file, without your passwords. It stops working after a set time.
**Simple:** A friend texts you a door code for their building that works only until midnight, then stops opening the door.

### Block storage (network disk)
**Meaning:** Network-attached virtual disks presented as block devices to instances, with provisioned size, IOPS and throughput. Usually zonal.
**Usage:** "The volume was in a different AZ, so the instance could not attach it."
**Related:** volume, IOPS, throughput, attach detach
**Plain:** Block storage is a virtual hard drive reached over the network and attached to a cloud machine. You choose its size and speed, and it usually lives in one zone.
**Simple:** An external hard drive you plug into your laptop, except it sits in another room and works only with computers in that room.

### IOPS / provisioned IOPS
**Meaning:** Input/output operations per second, either burst-credit based or explicitly provisioned. Provisioned IOPS without matching throughput still bottlenecks on sequential workloads.
**Usage:** "Latency spiked when we ran out of burst credits, not because IOPS were provisioned too low."
**Related:** throughput, burst credits, block storage, baseline performance
**Plain:** IOPS counts how many read or write operations a disk handles per second. It's either paid for in advance or borrowed in bursts, and long sequential work can still slow down on data rate.
**Simple:** A cashier can serve many quick customers per minute, but one cart with huge bags still takes ages to unload.

### Throughput / burst credits
**Meaning:** Sequential data rate of a volume or instance, and the credit bucket permitting temporary performance above baseline. Credits empty silently under sustained load.
**Usage:** "The disk was fast for an hour and then collapsed when the burst credits ran out."
**Related:** IOPS, baseline, block storage, throughput bottleneck
**Plain:** Throughput is how much data per second a disk or machine moves. Burst credits let it run faster than normal for a while, and they quietly run out under long heavy use.
**Simple:** A phone plan with fast data until your monthly allowance runs out, then everything suddenly crawls.

### Volume snapshot
**Meaning:** A point-in-time, usually incremental copy of a block volume, stored in object storage and restorable into new volumes. Snapshots are crash-consistent unless quiesced.
**Usage:** "We snapshot before upgrades, but application consistency requires more than a disk snapshot."
**Related:** backup, crash consistency, incremental backup, restore
**Plain:** A volume snapshot is a saved copy of a virtual disk at one moment, usually storing only changes since the last one. Unless the apps pause first, it's like copying after a sudden power cut.
**Simple:** Photographing a whiteboard mid-meeting: you capture everything visible, but half-written sentences stay half-written.

### Shared file storage (EFS, NFS service)
**Meaning:** Managed network filesystems mountable from many instances or pods, offering POSIX semantics with latency and throughput different from local block storage.
**Usage:** "We moved shared state to managed NFS so multiple replicas could mount the same path."
**Related:** NAS, mount target, ReadWriteMany, POSIX semantics
**Plain:** Shared file storage is a managed network drive that many machines can mount at once, behaving like normal folders but with different speed from a local disk.
**Simple:** A shared family photo folder everyone opens from their own computer, though big files load slower than ones on your own drive.

### Managed database
**Meaning:** A provider-operated database service handling patching, failover and backups within configurable bounds, trading control for operational effort.
**Usage:** "Managed does not mean zero ops; failover, parameter groups and maintenance windows still need attention."
**Related:** multi-AZ, read replica, automated backups, maintenance window
**Plain:** A managed database is one the cloud provider runs for you, handling updates, switching to a backup copy, and backups within settings you choose. You give up some control for less work.
**Simple:** Renting a furnished apartment: the landlord fixes the boiler and checks the smoke alarms, but you can't knock down walls.

### Multi-AZ database (standby)
**Meaning:** Synchronised primary and standby in separate zones so a zone failure triggers failover. Not a read-scaling feature unless replicas are also used.
**Usage:** "The standby in another AZ handled the failover with a short DNS reconnect."
**Related:** failover, synchronous replication, endpoint DNS, read replica
**Plain:** A multi-AZ database keeps a live, matching standby copy in a separate zone (data center) that takes over if the main zone fails. The standby doesn't serve reads unless extra read copies are added.
**Simple:** A backup goalie sits on the bench fully ready. If the starter gets hurt, the backup steps in, but never plays alongside.

### Read replica
**Meaning:** An asynchronously replicated read-only copy used for read scaling or offload, with replication lag that applications must tolerate.
**Usage:** "Reads hit the replica and returned stale data right after writes."
**Related:** replication lag, eventual consistency, failover, async replication
**Plain:** A read replica is a read-only copy of a database that catches up with the main one after a short delay. Programs send reads there, so they must handle slightly outdated data.
**Simple:** You post a photo, then check from your friend's phone and it's not there yet; a few seconds later it shows up.

### Database endpoint / DNS failover
**Meaning:** Managed databases often expose one DNS name that is repointed during failover, so clients must re-resolve and not cache IPs indefinitely.
**Usage:** "The failover worked but the app cached the old IP and stayed down for another ten minutes."
**Related:** DNS TTL, connection pool, failover, endpoint
**Plain:** Managed databases often give one web name that gets pointed to a new server during a switchover. Programs must look the name up again rather than remember the old address forever.
**Simple:** Your pizza place moves across town. If you keep driving to the old address instead of checking the map, you get no pizza.

### Automated backups / point-in-time recovery
**Meaning:** Provider-managed snapshots plus continuous log archiving that allow restoring to any point within the retention window.
**Usage:** "We restored to five minutes before the bad migration rather than to last night's snapshot."
**Related:** RPO, retention window, WAL archive, restore drill
**Plain:** Automated backups combine regular snapshots with a running record of every change, so a database can be restored to any moment within a kept time span.
**Simple:** Rewinding a video to the exact second before you spilled the paint, not just to the start of the day.

### Autoscaling group (ASG)
**Meaning:** A controller maintaining a desired number of instances from a launch template, adding or removing instances on policy or replacing failed health checks.
**Usage:** "The ASG replaced instances that failed the load balancer health check, not the instance check."
**Related:** launch template, desired capacity, health check, scaling policy
**Plain:** An autoscaling group keeps a chosen number of machines running from one template. It adds or removes machines based on rules and replaces ones that fail health checks.
**Simple:** A restaurant always keeps four cooks on shift. If one goes home sick, the manager calls in a replacement.

### Launch template / launch configuration
**Meaning:** The immutable specification of instance type, image, network and user data an autoscaling group instantiates. Launch configurations are the older, less capable form.
**Usage:** "We versioned the launch template instead of editing the ASG in place."
**Related:** ASG, immutable infrastructure, user data, instance type
**Plain:** A launch template is the fixed description of a machine—its size, system image, network and start-up settings—that an autoscaling group copies when it creates machines. Launch configurations are the older, more limited version.
**Simple:** A cookie cutter: every cookie comes out the same shape. Want a new shape? Make a new cutter.

### Target tracking scaling
**Meaning:** An autoscaling policy adjusting capacity to hold a metric such as average CPU or request count per target near a chosen value.
**Usage:** "Target tracking on CPU could not keep up because the workload was queue-bound, not CPU-bound."
**Related:** ASG, scaling policy, metric math, HPA
**Plain:** Target tracking scaling adds or removes machines to keep one measurement, like average processor use or requests per machine, close to a chosen value.
**Simple:** A thermostat set to 21 degrees turns the heater up or down to keep the room near that number.

### Step scaling / scheduled scaling
**Meaning:** Step scaling reacts in steps to metric breaches; scheduled scaling changes capacity at known times. Scheduled scaling handles predictable load that reactive policies miss.
**Usage:** "We added scheduled scaling because the morning spike hit before reactive scaling could respond."
**Related:** target tracking, warm-up time, capacity headroom, ASG
**Plain:** Step scaling adds or removes capacity in set amounts when a measurement crosses a limit; scheduled scaling changes capacity at known times. Schedules handle predictable rushes that reacting can't catch in time.
**Simple:** A café adds two staff when the line passes ten people, and always calls in extras before the lunch rush.

### Scale-in protection / lifecycle hook
**Meaning:** Mechanisms to stop the autoscaler from terminating an instance before draining connections, finishing jobs or taking a final backup.
**Usage:** "Scale-in killed instances mid-request until we added a lifecycle hook and a drain step."
**Related:** termination lifecycle, connection draining, ASG, graceful shutdown
**Plain:** Scale-in protection and lifecycle hooks stop the autoscaler from shutting a machine down before it finishes its work, hands off its connections, or takes a final backup.
**Simple:** A shop closes for the night, but the manager waits until the last customer pays before locking the door.

### KMS (Key Management Service)
**Meaning:** Managed key storage and cryptographic operations under access policies, with envelope encryption used by most other cloud services. Losing a key means losing the data.
**Usage:** "Deleting the KMS key caused the database and every encrypted snapshot to become unreadable."
**Related:** envelope encryption, key policy, key rotation, data key
**Plain:** A key management service stores encryption keys and does encrypting and decrypting under access rules, and most other cloud services rely on it. Lose a key and the data it protects is lost.
**Simple:** A safe-deposit box holding the only key to your diary's lock. Throw the box away and the diary stays locked forever.

### Envelope encryption
**Meaning:** Encrypting data with a data key, then encrypting that key with a master key. Only the small wrapped key needs the KMS call per object.
**Usage:** "The data key is stored wrapped next to the object, so decrypt is one KMS call."
**Related:** KMS, data key, master key, server-side encryption
**Plain:** Envelope encryption locks data with its own small key, then locks that key with a master key. Only the small locked key needs a trip to the key service.
**Simple:** You lock your bike with a padlock, then keep the padlock key in a safe. Opening the bike needs just one safe visit.

### Secret manager
**Meaning:** Managed storage for secrets with encryption, access policies and rotation support, retrieved at runtime instead of stored in config files.
**Usage:** "The app fetches the database password from the secret manager at startup, not from an environment file."
**Related:** KMS, rotation, external secrets, versioned secret
**Plain:** A secret manager is a managed vault for passwords and keys, with encryption, access rules and support for swapping them. Programs fetch secrets while running instead of keeping them in settings files.
**Simple:** Instead of taping the Wi-Fi password under the router, you ask the office manager each time and they read it to you.

### Secret rotation
**Meaning:** Periodically replacing credentials with new values while old ones stay valid during propagation. Rotation without consumer reload leaves stale secrets in running processes.
**Usage:** "The secret rotated but the app kept the old credentials until we restarted it."
**Related:** secret manager, dynamic secrets, reload, dual credentials
**Plain:** Secret rotation regularly swaps passwords or keys for new ones, keeping old ones working while the change spreads. Running programs that never reload keep using the old secret.
**Simple:** The office door code changes monthly. Someone who never checks the notice keeps typing the old code until it stops working.

### Dynamic secrets
**Meaning:** Credentials generated on demand with a bounded lease and automatically revoked, eliminating standing long-lived credentials.
**Usage:** "Each CI job gets dynamic database credentials that expire when the lease does."
**Related:** secret manager, lease, TTL, revocation
**Plain:** Dynamic secrets are credentials created on request, valid for a limited time, then automatically cancelled. Nobody keeps a long-lasting password lying around.
**Simple:** A parking garage prints a fresh ticket for each car, and it stops working once your time is up.

### Reserved instances / savings plans
**Meaning:** Commitments to a term or hourly spend in exchange for lower rates. A financial commitment, not a capacity reservation.
**Usage:** "We bought compute savings plans for the steady baseline and kept burst on on-demand."
**Related:** commitment, discount, coverage, utilisation
**Plain:** Reserved instances and savings plans are promises to use or spend a certain amount over a set term in exchange for lower prices. They're a billing deal, not a guarantee of available machines.
**Simple:** A yearly gym membership is cheaper than paying per visit, but it doesn't promise a free treadmill when you arrive.

### Capacity reservation
**Meaning:** A guarantee that instances of a type can be launched in a zone, distinct from a pricing discount. Often confused with reserved instances.
**Usage:** "Savings plans did not help during the regional capacity crunch because we had no reservation."
**Related:** reserved instances, on-demand capacity, zonal capacity, quota
**Plain:** A capacity reservation guarantees you can start machines of a certain type in a certain zone. It's different from a pricing discount, though people often mix the two up.
**Simple:** Booking a specific restaurant table for Friday: the seat is held for you, whether or not you got a discount.

### Spot / preemptible instances
**Meaning:** Discounted spare capacity that the provider can reclaim on short notice. Good for interruptible, stateless or checkpointable work.
**Usage:** "Batch runs on spot with checkpointing, so interruptions cost minutes, not the job."
**Related:** interruption notice, spot fleet, checkpointing, price
**Plain:** Spot instances are spare cloud machines sold cheaply that the provider can take back with little warning. They suit work that can be stopped and resumed.
**Simple:** Flying standby: the ticket is cheap, but you can be bumped off, so you only do it when you can wait.

### Spot interruption handling
**Meaning:** Responding to the advance notice by draining work, saving state and requesting replacement capacity before termination.
**Usage:** "We watch the interruption endpoint and checkpoint within the notice window."
**Related:** spot instances, graceful drain, checkpoint, replacement capacity
**Plain:** Spot interruption handling reacts to the warning before a spot machine is taken back: finishing or handing off work, saving progress, and asking for a replacement machine.
**Simple:** The arcade announces closing in two minutes, so you save your game and note where to pick up tomorrow.

### On-demand pricing
**Meaning:** Pay-as-you-go capacity with no commitment, the most flexible and most expensive rate. The baseline other pricing models are compared against.
**Usage:** "We chose on-demand pricing because the test servers only run for a few hours each month."
**Related:** spot, reserved instances, savings plans, unit economics
**Plain:** On-demand pricing means paying for cloud capacity only while you use it, with no commitment. It's the most flexible and most expensive rate, and other prices are compared to it.
**Simple:** Renting a bike by the hour: no contract, return it anytime, but a month of daily rides costs more than buying a pass.

### Cost allocation tags
**Meaning:** Metadata labels on resources enabling cost reporting by team, product or environment. Untagged resources show up as unallocated spend.
**Usage:** "Half the spend was unallocated because tags were optional in the provisioning templates."
**Related:** tagging policy, showback, chargeback, cost explorer
**Plain:** Cost allocation tags are labels on cloud resources, such as team or product, so the bill can be split up by them. Unlabelled resources show up as spending nobody owns.
**Simple:** Roommates write names on fridge food. At month's end, the unlabelled yogurt is the mystery nobody pays for.
### Chargeback / showback
**Meaning:** Allocating cloud cost to consuming teams, either as internal billing (chargeback) or visibility only (showback).
**Usage:** "Showback made each team's spend visible without changing their budget process."
**Related:** cost allocation tags, cost centre, unit cost, FinOps
**Plain:** Chargeback and showback split the cloud bill among the teams that use it. Chargeback actually bills each team; showback only shows them what they spent.
**Simple:** Roommates see a chart of who used the most electricity. With chargeback they each pay their share; with showback they just see it.
### Unit economics / cost per request
**Meaning:** Cost measured against a business unit such as per request, per tenant or per GB processed, which is what efficiency work should optimise. Total bill alone hides growth effects.
**Usage:** "The bill went up but cost per request went down, which is the metric that matters."
**Related:** FinOps, cost allocation, efficiency, cloud spend
**Plain:** Unit economics measures cost per unit of business, like per request or per customer, which is what efficiency work should improve. The total bill alone hides the effect of growth.
**Simple:** A bakery's flour bill doubled, but it baked three times more bread, so each loaf actually got cheaper.
### Egress / data transfer cost
**Meaning:** Charges for data leaving a region, AZ or the provider's network. Cross-AZ traffic is often the silent surprise in a chatty architecture.
**Usage:** "Cross-zone traffic between services cost more per month than the instances themselves."
**Related:** NAT gateway, cross-AZ traffic, data transfer, pricing
**Plain:** Egress cost is what a cloud provider charges when data leaves a region, a zone, or its network. Services chattering across zones can quietly run up big bills.
**Simple:** Calls inside your town are free, but each call to the next town costs a bit. Neighbours phoning across all day add up.
### Tagging policy
**Meaning:** Mandatory resource metadata enforced at provision time so ownership, lifecycle and cost attribution work later.
**Usage:** "Provisioning fails without an owner tag, so the cost report stays complete."
**Related:** cost allocation, policy as code, inventory, IAM conditions
**Plain:** A tagging policy requires certain labels, like an owner, whenever a cloud resource is created. Enforcing it upfront keeps ownership and cost tracking complete later.
**Simple:** A school locker won't open until you write your name on it, so lost items always find their owner.

### AWS Lambda
**Meaning:** Amazon Web Services' function-as-a-service offering: you upload a function, and it runs on demand in response to events such as HTTP requests or queue messages, scaling automatically and billed per invocation and execution time.
**Usage:** "Resize the images in a Lambda triggered by the S3 upload event instead of keeping a server running."
**Related:** serverless (FaaS), cold start, event-driven architecture, S3 (Amazon S3)
**Plain:** A cloud service from Amazon that runs small pieces of code only when something triggers them, so you pay just for the moments they run.
**Simple:** Like a light with a motion sensor: it only switches on, and only costs electricity, when someone walks by.

### cloud-native
**Meaning:** An approach to building and running applications designed for cloud environments: containerized services, dynamic orchestration such as Kubernetes, managed services, declarative automation and elastic scaling, rather than software built for fixed servers.
**Usage:** "Lifting the VM to the cloud isn't cloud-native; we'd need to split it into stateless services that can autoscale."
**Related:** microservices, Kubernetes, containerization, twelve-factor app
**Plain:** Building software from the start to run well in the cloud, so it can grow or shrink automatically and recover by itself.
**Simple:** A food truck designed to move anywhere, versus a restaurant building you then try to put on wheels.

### IaaS / PaaS / SaaS (cloud service models)
**Meaning:** The three classic cloud service models: Infrastructure as a Service provides virtual machines, storage and networks; Platform as a Service provides a managed runtime for your code; Software as a Service delivers a finished application. The provider manages more at each level.
**Usage:** "We don't want to patch servers, so go PaaS for the API and buy the ticketing system as SaaS."
**Related:** cloud computing, VM instance (virtual machine instance), serverless (FaaS), shared responsibility model
**Plain:** Three ways of renting computing: renting raw computers (infrastructure), renting a ready setup to run your own programs (platform), or simply using finished software online.
**Simple:** Renting an empty kitchen, renting a kitchen with a chef's staff, or just ordering the meal delivered.

### S3 (Amazon S3, Simple Storage Service)
**Meaning:** Amazon's object storage service, storing files as objects in buckets addressed by key over an HTTP API. Its API became a de facto standard that many other storage systems implement, and it is a common backbone for data lakes, backups and static assets.
**Usage:** "Write the export to S3 and give the analytics team a presigned URL instead of emailing a file."
**Related:** object storage, bucket, presigned URL, data lake
**Plain:** An Amazon online storage service where you can keep almost unlimited files and fetch them over the internet.
**Simple:** A giant warehouse where each box gets a unique label, and you ask for any box by its label.

### serverless (FaaS, function as a service)
**Meaning:** A cloud model where developers deploy code or functions that run in response to events while the provider handles servers, scaling and capacity, billing only for actual usage. Servers still exist but are invisible to the developer.
**Usage:** "The webhook handler barely gets traffic, so serverless fits; we just pay for the few thousand calls."
**Related:** AWS Lambda, cold start, event-driven architecture, IaaS / PaaS / SaaS (cloud service models)
**Plain:** A way of running programs in the cloud without managing any computers yourself; the provider runs your code when needed and charges only for that.
**Simple:** Taking a taxi instead of owning a car: no maintenance or parking, you just pay per ride.

### VM instance (cloud instance, EC2 instance)
**Meaning:** A virtual machine rented from a cloud provider, such as an Amazon EC2 instance, with a chosen instance type defining CPU, memory and network capacity, booted from a machine image and billed while running.
**Usage:** "Spin up a bigger instance type for the batch job and terminate it when the run finishes."
**Related:** virtual machine (VM), IaaS / PaaS / SaaS (cloud service models), autoscaling group, machine image
**Plain:** A computer you rent over the internet from a cloud company. It is not a physical machine of your own, but a slice of a big one that behaves like a full computer.
**Simple:** Renting a fully furnished flat by the night instead of buying a house.

### ARN (Amazon Resource Name)
**Meaning:** A structured string that uniquely identifies a cloud resource, encoding partition, service, region, account and resource path; used in access policies, cross-service references and API calls. Other clouds use similar resource IDs.
**Usage:** "Paste the bucket's ARN into the policy's Resource field, not just its name."
**Related:** IAM policy, IAM role, VPC (Virtual Private Cloud)
**Plain:** A long unique name that points to exactly one thing in a cloud account, like a full postal address. Permission rules use it to say what is allowed.
**Simple:** A full postal address with country, city, street and flat number, so the letter can only reach one door.

### burstable instance (CPU credits)
**Meaning:** A cloud VM type with a low baseline CPU share that earns credits while idle and spends them to run above baseline; once credits run out it is throttled or billed extra.
**Usage:** "The API slowed every afternoon because the burstable instance ran out of CPU credits."
**Related:** VM instance (cloud instance, EC2 instance), instance type (machine type, VM size), steal time (CPU steal)
**Plain:** A cheap cloud computer that saves up spare power when quiet and spends it during busy spells. When the savings run out, it slows down.
**Simple:** A phone plan where unused minutes roll over for busy days, but once they're gone you're slowed down.

### dedicated interconnect (Direct Connect, ExpressRoute)
**Meaning:** A private physical network link between an on-premises data center and a cloud provider's network, bypassing the public internet for steadier latency, higher bandwidth and often cheaper data transfer.
**Usage:** "Nightly replication moved to the dedicated interconnect because the VPN kept saturating."
**Related:** VPC (Virtual Private Cloud), site-to-site VPN, Egress / data transfer cost
**Plain:** A private cable from a company's own building straight into a cloud provider's network, instead of sending data over the public internet.
**Simple:** A private driveway from your house to the warehouse instead of using busy public roads.

### elastic IP (static public IP, reserved IP)
**Meaning:** A public IP address reserved in a cloud account that stays the same across instance restarts and can be remapped to another instance; providers bill for it, including while it sits unattached.
**Usage:** "Attach the elastic IP to the standby so the partner's firewall allowlist keeps working."
**Related:** IP address, NAT gateway, VM instance (cloud instance, EC2 instance)
**Plain:** A fixed internet address you keep in your cloud account and can move from one server to another, so outsiders always reach you at the same address.
**Simple:** Keeping your phone number when you switch phones: callers still dial the same number.

### FinOps (cloud financial operations)
**Meaning:** The practice of making cloud spending visible, attributed and optimized through shared ownership between engineering, finance and business, using cost allocation, budgets, forecasts and continuous optimization.
**Usage:** "The FinOps report shows idle dev clusters are a fifth of our bill."
**Related:** Cost allocation tags, Cost budget, Reserved instances / savings plans, rightsizing
**Plain:** Teamwork between engineers and finance to understand and control what a company spends on cloud services, so everyone sees and owns their costs.
**Simple:** A household sharing one spending tracker so everyone sees who used the heating and electricity.

### instance store (ephemeral disk, local SSD)
**Meaning:** Disk storage physically attached to a cloud VM's host, very fast but temporary: data is lost when the instance stops, is terminated or its host fails.
**Usage:** "Use the instance store for scratch files only; anything important goes on a network volume."
**Related:** Block storage (network disk), VM instance (cloud instance, EC2 instance), ephemeral storage (Kubernetes)
**Plain:** A very fast disk built into the cloud computer itself, but it is wiped when the computer is stopped. Only temporary files should live there.
**Simple:** A whiteboard in a rented meeting room: quick to use, but wiped clean when you leave.

### instance type (machine type, VM size)
**Meaning:** A cloud provider's predefined VM size that fixes the number of vCPUs, memory, network bandwidth and sometimes GPUs or local disk, grouped into families tuned for general, compute, memory or storage workloads.
**Usage:** "Move the cache to a memory-optimized instance type; it's swapping on general purpose."
**Related:** VM instance (cloud instance, EC2 instance), vCPU (virtual CPU), rightsizing
**Plain:** The size option you pick for a rented cloud computer: how many processors, how much memory and what extras it comes with.
**Simple:** Choosing a T-shirt size, small, medium or large, but for a rented computer.

### landing zone (cloud foundation)
**Meaning:** A pre-built, multi-account or multi-subscription cloud setup with shared networking, identity, logging and security guardrails, giving every new workload a compliant starting point.
**Usage:** "New teams get an account vended from the landing zone with logging and guardrails already on."
**Related:** IAM policy, VPC (Virtual Private Cloud), policy as code (OPA, Sentinel)
**Plain:** A ready-made, well-organized cloud setup with security rules, logging and networking already in place, so new projects start on a safe base.
**Simple:** A housing estate with roads, water and power laid before any house is built.

### lift and shift (rehosting)
**Meaning:** Moving an application to the cloud largely unchanged, typically onto VMs, to exit a data center quickly; it defers redesign, so cloud-native benefits and cost savings are often limited.
**Usage:** "Phase one is lift and shift onto VMs; we'll containerize after the data center closes."
**Related:** cloud-native, VM instance (cloud instance, EC2 instance), immutable infrastructure
**Plain:** Moving existing software to the cloud as it is, without rebuilding it. It is fast, but it misses many of the cloud's advantages.
**Simple:** Moving house by packing everything exactly as it was, instead of redesigning the rooms for the new place.

### machine image (AMI, VM image)
**Meaning:** A template containing an operating system disk and configuration from which cloud VMs are launched; baking software into custom images speeds boot time and supports immutable infrastructure.
**Usage:** "Bake the agent into the machine image so new nodes don't install it at boot."
**Related:** Launch template / launch configuration, immutable infrastructure, packer
**Plain:** A saved snapshot of a whole computer setup that the cloud copies to start new machines, each one identical.
**Simple:** A cookie cutter: every cookie comes out the same shape, quickly.

### managed identity
**Meaning:** A cloud identity, notably in Azure, attached to a resource such as a VM or function whose credentials the platform issues and rotates itself, letting the resource authenticate to other services without any stored secrets.
**Usage:** "Give the function a managed identity and grant it read on the vault; delete the connection string."
**Related:** Service Account / Workload Identity, Instance profile, OIDC federation (workload identity)
**Plain:** A built-in login that the cloud gives to a program or server, with the cloud handling its passwords, so it can use other services without anyone storing secrets.
**Simple:** A staff badge that opens the right doors automatically, so nobody needs to carry a ring of keys.

### multi-cloud and hybrid cloud
**Meaning:** Multi-cloud uses services from more than one public cloud provider; hybrid cloud combines public cloud with on-premises or private infrastructure, connected for shared workloads. Both trade added complexity for flexibility, resilience or regulatory fit.
**Usage:** "We're hybrid: customer data stays on-prem while the web tier runs in the cloud."
**Related:** cloud-native, dedicated interconnect (Direct Connect, ExpressRoute), IaaS / PaaS / SaaS (cloud service models)
**Plain:** Multi-cloud means using several cloud companies at once; hybrid cloud means mixing rented cloud with computers you own. Both add choice but also complexity.
**Simple:** Shopping at two supermarkets, or mixing groceries from the shop with vegetables from your own garden.

### rightsizing
**Meaning:** Adjusting the size or type of cloud resources to match their measured utilization, typically shrinking oversized instances, to cut cost without hurting performance.
**Usage:** "Rightsizing the database replicas from 16 to 8 vCPUs saved a third with no latency change."
**Related:** instance type (machine type, VM size), FinOps (cloud financial operations), Autoscaling
**Plain:** Picking the right size of rented computer for the work it really does, usually smaller, to stop paying for power that sits unused.
**Simple:** Swapping a half-empty delivery truck for a van that the parcels actually fill.

### shared responsibility model
**Meaning:** The division of security and operational duties between a cloud provider and its customer: the provider secures the underlying infrastructure, while the customer secures its data, identities, configuration and, depending on the service model, OS and applications.
**Usage:** "Under the shared responsibility model, patching the VM's OS is on us, not the provider."
**Related:** IaaS / PaaS / SaaS (cloud service models), IAM policy, Security group (SG)
**Plain:** The rule of who protects what in the cloud. The provider looks after the buildings and machines; the customer looks after their own data, settings and logins.
**Simple:** Renting a flat: the landlord fixes the roof, but locking your door is up to you.

### target group (backend pool)
**Meaning:** The set of instances, containers or IP addresses a load balancer forwards traffic to, along with the port, protocol and health check that decide which members receive requests.
**Usage:** "The new pods aren't in the target group yet, so they're getting no traffic."
**Related:** Health Check, Autoscaling group (ASG), Reverse Proxy
**Plain:** The list of servers a traffic splitter sends visitors to. Servers that fail a regular check are skipped until they recover.
**Simple:** The list of open checkout lanes a supermarket greeter sends shoppers to, skipping any lane that's closed.

### vCPU (virtual CPU)
**Meaning:** A virtual processor presented to a VM or container, usually backed by one hardware thread of a physical core, so two vCPUs often equal one physical core with hyperthreading.
**Usage:** "Four vCPUs is really two physical cores here, so don't expect four times the throughput."
**Related:** instance type (machine type, VM size), CPU time (user time, system time), steal time (CPU steal)
**Plain:** A share of a real processor that a cloud computer sees as its own processor. Often two of them share one real processor core.
**Simple:** Two cashiers sharing one till: each looks like a full checkout, but they share the same machine.

### VPN gateway (cloud VPN gateway)
**Meaning:** A managed cloud endpoint that terminates encrypted IPsec tunnels, connecting a virtual network to an on-premises network or another cloud over the internet.
**Usage:** "Bring up a second tunnel on the VPN gateway so one ISP outage doesn't cut the office off."
**Related:** site-to-site VPN, VPC (Virtual Private Cloud), dedicated interconnect (Direct Connect, ExpressRoute)
**Plain:** A service in the cloud that creates a secure, private tunnel over the internet between a company's cloud network and its office network.
**Simple:** A secure doorway between two buildings that sends visitors through a locked, covered walkway across a busy street.

### well-architected framework
**Meaning:** A cloud provider's set of design principles and review questions, grouped into pillars such as reliability, security, cost, performance, operational excellence and sustainability, used to assess and improve workloads.
**Usage:** "The well-architected review flagged single-AZ databases as our biggest reliability risk."
**Related:** availability zone (AZ, region), FinOps (cloud financial operations), shared responsibility model
**Plain:** A checklist of good practices from cloud providers covering safety, reliability, cost and speed. Teams use it to review whether their setup is built well.
**Simple:** A building inspector's checklist for fire safety, plumbing and wiring before you move in.

### static stability
**Meaning:** A design property where a system keeps working in its current state when a dependency, usually a control plane, fails. In practice, enough capacity already runs in every zone, so that losing one needs no emergency launch of new instances.
**Usage:** "If a zone dies we can't count on launching instances, so go for static stability and overprovision."
**Related:** Availability zone, control plane, cell-based architecture, Capacity reservation
**Plain:** The system survives a failure without having to change anything first, because the reserves are already running.
**Simple:** Carrying the spare tyre in the boot instead of counting on a garage being open.

### cell-based architecture (cells)
**Meaning:** Splitting a service into several complete, independent copies, each serving a fixed part of the customers. A bad deployment, overload or poisoned request then hurts one cell only. The thin router in front of the cells must be extremely simple.
**Usage:** "Deploy to one cell first, so a bad release hits five percent of tenants at most."
**Related:** Blast Radius, shuffle sharding, sharding, static stability
**Plain:** The service exists several times over, and each copy looks after its own group of customers.
**Simple:** A ship with watertight compartments: one floods, the others keep it afloat.

### shuffle sharding
**Meaning:** Assigning each customer a small random combination of servers instead of a fixed group. Two customers rarely share the whole combination, so one abusive tenant can take down its own set but hardly anyone else's.
**Usage:** "With eight workers and two per tenant, shuffle sharding leaves few customers overlapping completely."
**Related:** cell-based architecture, sharding, noisy neighbor, Blast Radius
**Plain:** Each customer gets their own mix of machines, so trouble with one customer hardly ever hits another completely.
**Simple:** Dealing every player two cards from the deck: hardly anyone holds exactly the same hand.

### just-in-time access (JIT access)
**Meaning:** Granting elevated permissions only on request, for a limited time and with a record, instead of permanently. A stolen account then holds little of value. The approval path must work at three in the morning, or people will build shortcuts.
**Usage:** "Nobody has standing production admin any more, it's just-in-time access for an hour with a reason."
**Related:** Least privilege, Break-glass access, Temporary credentials, IAM role
**Plain:** Special rights are handed out only when needed and expire by themselves.
**Simple:** A hotel key card that opens the pool only during the hour you booked.

### multipart upload
**Meaning:** Sending a large object to storage in separately uploaded parts that are assembled at the end. Parts run in parallel and can be retried individually. Abandoned uploads keep costing storage until a lifecycle rule deletes them.
**Usage:** "Half the bucket bill was unfinished multipart uploads, so we added a rule to abort them after a week."
**Related:** Object storage, Presigned URL, Lifecycle policy, retry
**Plain:** A big file is sent in pieces. If one piece fails, only that piece is sent again.
**Simple:** Moving a bookshelf in labelled boxes instead of carrying it full.

### bucket event notification (object storage events)
**Meaning:** A message that object storage emits when an object is created or deleted, used to trigger a function or fill a queue. Events can arrive more than once or out of order, and a function writing back to the same bucket can trigger itself endlessly.
**Usage:** "The thumbnail function writes into the same prefix, so every bucket event triggers another one."
**Related:** Object storage, AWS Lambda, managed message queue, at-least-once delivery
**Plain:** The storage reports by itself when a new file arrives, so another program can process it.
**Simple:** A bell on the shop door that rings whenever someone walks in.

### managed message queue (Amazon SQS, SNS, Google Pub/Sub)
**Meaning:** A cloud service that stores messages between a sender and its consumers without a broker to operate. Queues such as SQS hand each message to one worker, while topics such as SNS copy it to all subscribers. Delivery is usually at least once, so consumers need idempotency.
**Usage:** "Put a managed queue between checkout and invoicing so an invoice outage can't block orders."
**Related:** message broker, at-least-once delivery, idempotency, dead-letter queue
**Plain:** A mailbox in the cloud where one program leaves tasks and another picks them up when it has time.
**Simple:** The order rail in a kitchen: waiters clip tickets on, cooks take them when free.

### serverless containers (AWS Fargate, Google Cloud Run)
**Meaning:** Services that run a container image without servers or a cluster to manage and bill for the resources used. Some, such as Cloud Run, can scale to zero. They suit web services and jobs, but give less control over networking, hardware and long-running processes.
**Usage:** "We don't need Kubernetes for four services, serverless containers will do."
**Related:** serverless, Container image, cold start, managed Kubernetes
**Plain:** You hand over a packaged program and the provider runs it, without you seeing a server.
**Simple:** Catering instead of a kitchen: you supply the recipe and pay per plate served.

### placement group (affinity and spread placement)
**Meaning:** A setting that influences where a cloud puts virtual machines: close together for low latency, or on separate hardware so one failure hits fewer of them. Tightly packed groups may fail to launch when nearby capacity runs out.
**Usage:** "Put the three quorum nodes in a spread placement group so one rack can't take out two."
**Related:** Availability zone, InfiniBand, quorum, Pod anti-affinity
**Plain:** You tell the cloud whether your machines should stand next to each other or well apart.
**Simple:** Seating a string quartet side by side, but never putting both pilots on the same bus.

### Arm server instance (AWS Graviton, Google Axion)
**Meaning:** A cloud machine with an Arm processor instead of x86, usually offered at better price for the performance. Images and native dependencies must be built for arm64, and an x86 image fails with an exec format error.
**Usage:** "Switching to Arm instances cut the bill, once CI built the images for both architectures."
**Related:** multi-arch image, instance type, rightsizing, x86-64
**Plain:** Rented computers with a different, often more economical kind of processor. Programs must be prepared for it.
**Simple:** An electric car: cheaper to run, but you need the right plug.

### cloud repatriation (cloud exit)
**Meaning:** Moving workloads from a public cloud back to owned or rented hardware, mostly to cut costs for steady, predictable load. The comparison must include staff, spare capacity and replacement of the services the cloud provided.
**Usage:** "Repatriation makes sense for the video storage, but not for the workloads that spike."
**Related:** colocation, bare metal server, Egress / data transfer cost, lift and shift
**Plain:** A company moves its systems from rented cloud services back onto its own machines.
**Simple:** Buying a car after years of taxis, because you now commute the same route every day.

### sovereign cloud
**Meaning:** A cloud offering designed so that data, operations and legal control stay within a certain country or region, for example through local staff and a separate operating company. Offers differ widely, and a data centre location alone does not decide which laws apply to the operator.
**Usage:** "The ministry requires a sovereign cloud, so check who operates it, not just where the disks are."
**Related:** Data residency, Region, shared responsibility model, customer-managed key
**Plain:** A cloud service that is meant to stay under the control and law of a particular country.
**Simple:** Keeping the archive in your own town hall, with local staff holding the keys.

### cloud budget alert (billing alarm)
**Meaning:** A notification sent when actual or forecast spending passes a threshold. Cost data often arrives hours late and the alert stops nothing by default, so it limits a runaway bill but does not cap it.
**Usage:** "Set a cloud budget alert on day one, that forgotten GPU instance ran for three weeks."
**Related:** FinOps, Cost allocation tags, Service quota, Unit economics / cost per request
**Plain:** A warning when the costs of rented computers rise above a set amount. It does not switch anything off.
**Simple:** The low fuel light: it warns you, but the engine keeps burning petrol.

### S3-compatible storage (Ceph RGW, Garage, SeaweedFS)
**Meaning:** Object storage that offers the same API as Amazon S3, so existing tools and libraries only need a different endpoint. Compatibility is rarely complete. MinIO was long the usual self-hosted choice, but its open-source repository was archived in 2026.
**Usage:** "Any S3-compatible storage works as backup target, just check that it supports object lock."
**Related:** S3, Object storage, Ceph, Egress / data transfer cost
**Plain:** Storage from other makers that understands the same commands as the best-known cloud storage.
**Simple:** Third-party building bricks that click onto the famous ones, mostly without a gap.

### AWS (Amazon Web Services)
**Meaning:** Amazon's public cloud, offering compute, storage, databases, networking and many managed services across worldwide regions. It is widely used, and many cloud tools and terms follow its naming.
**Usage:** "We run on AWS, so that's EC2 for the servers and S3 for the files."
**Related:** Microsoft Azure, Google Cloud (GCP), Amazon EC2, cloud computing
**Plain:** AWS, short for Amazon Web Services, rents out computers, storage and other building blocks over the internet.
**Simple:** A huge equipment rental yard: take what you need, pay for how long you use it, and hand it back.

### Microsoft Azure
**Meaning:** Microsoft's public cloud for compute, storage, data and managed services. Resources sit in resource groups inside subscriptions, and identity is handled by Microsoft Entra ID, which makes it common in companies already using Microsoft products.
**Usage:** "Their staff accounts are already in Microsoft, so Azure was the obvious choice."
**Related:** Azure resource group, Microsoft Entra ID (Azure Active Directory), AWS (Amazon Web Services)
**Plain:** Azure is Microsoft's service for renting computing power and storage over the internet.
**Simple:** Renting office space in a large managed building instead of putting up your own, with your existing staff badges working at the door.

### Google Cloud (GCP)
**Meaning:** Google's public cloud, where resources belong to projects that can be grouped into folders under an organization. It offers compute, storage and managed services, including BigQuery for analytics and a managed Kubernetes service called GKE.
**Usage:** "Make a separate GCP project for the experiment so we can delete it all afterward."
**Related:** BigQuery (cloud data warehouse), Google Cloud Storage (GCS), AWS (Amazon Web Services)
**Plain:** Google Cloud lets you rent Google's computers and services over the internet.
**Simple:** Renting a plot in a managed garden: you plant what you like, while water pipes and fences are already there.

### cloud computing
**Meaning:** Renting compute, storage, networking and higher-level services on demand from a provider, paid by use and created through an API. Infrastructure becomes something you define, scale and delete in minutes instead of buying and installing it.
**Usage:** "Being in the cloud doesn't make it highly available by itself, we still need two zones."
**Related:** public cloud and private cloud, managed service, AWS (Amazon Web Services), resource (cloud resource)
**Plain:** Using computers and storage that belong to another company, over the internet, and paying for what you use.
**Simple:** Electricity from the grid instead of your own generator: flip the switch, use what you need, get a bill.

### public cloud and private cloud
**Meaning:** A public cloud is provider infrastructure shared by many customers, isolated from each other in software. A private cloud offers similar self-service on infrastructure dedicated to one organization. Using both together is called hybrid cloud.
**Usage:** "The patient data stays in our private cloud, the website runs in the public one."
**Related:** cloud computing, data residency (region restriction), hub-and-spoke network
**Plain:** A public cloud is rented space in shared data centers. A private cloud is a similar setup reserved for a single organization.
**Simple:** A public bus versus a company shuttle: both drive you, but only one is reserved for your colleagues.

### cloud account (AWS account, Azure subscription, GCP project)
**Meaning:** The basic container that holds cloud resources, collects their costs and forms a boundary for permissions and quotas. Teams often use separate ones per environment or application so a mistake or breach stays contained.
**Usage:** "Production lives in its own account, so a test script can't delete anything real."
**Related:** AWS Organizations (multi-account setup), cross-account access, cloud root account (root user)
**Plain:** A cloud account is the box that your rented computers and storage live in, with its own bill and its own access rules.
**Simple:** Separate apartments in one building: a leaky tap in one doesn't come with a key to the others.

### AWS Organizations (multi-account setup)
**Meaning:** An AWS service that groups accounts under one management account, with combined billing and organizational units. Service control policies set the maximum permissions available in member accounts, without granting any themselves.
**Usage:** "An SCP in Organizations blocks every region we don't use, even for account admins."
**Related:** cloud account (AWS account, Azure subscription, GCP project), explicit deny, cross-account access
**Plain:** A way to manage many separate cloud accounts together, with one bill and shared ground rules.
**Simple:** A family phone contract: each person has their own line, one person pays, and some limits apply to all.

### Azure resource group
**Meaning:** A logical container in an Azure subscription for related resources that share a lifecycle. Access rules can be applied to the group, and deleting it deletes everything inside.
**Usage:** "Put the whole demo in one resource group so we can remove it in one go."
**Related:** Microsoft Azure, resource (cloud resource), orphaned resource (zombie resource)
**Plain:** A folder in Microsoft's cloud for things that belong together, so they can be managed or thrown away at once.
**Simple:** A moving box labeled "kitchen": hand over the box, and everything inside goes with it.

### cloud console (management console)
**Meaning:** The provider's web interface for creating, viewing and configuring resources by clicking. It is handy for exploring and troubleshooting, while repeatable changes are better made through infrastructure as code.
**Usage:** "Look it up in the console, but make the change in Terraform."
**Related:** ClickOps, AWS CLI (gcloud, az), cloud shell (browser terminal)
**Plain:** The website where you can see and control everything you rent from a cloud provider.
**Simple:** The dashboard of a car: you see what's going on and press buttons, without opening the engine.

### ClickOps
**Meaning:** Slang for managing infrastructure by hand in a web console. Changes made this way are hard to review, repeat or audit, and drift away from what infrastructure code describes.
**Usage:** "That security group was ClickOps, there's no trace of it in the repo."
**Related:** cloud console (management console), cloud audit log (CloudTrail), AWS CLI (gcloud, az)
**Plain:** Setting up servers by clicking around a website instead of writing the setup down as code.
**Simple:** Rearranging a stage from memory every night instead of following a floor plan, so no two shows look alike.

### AWS CLI (gcloud, az)
**Meaning:** The command-line tools of the major clouds: aws for AWS, gcloud for Google Cloud and az for Azure. They call the same APIs as the console, can be scripted and use whichever credentials and profile are currently active.
**Usage:** "Check which profile your AWS CLI is using before you run that delete."
**Related:** cloud SDK (boto3), cloud shell (browser terminal), cloud console (management console), access key (access key ID, secret access key)
**Plain:** Programs that let you control your cloud by typing commands instead of clicking on a website.
**Simple:** Texting an exact order to a supplier instead of walking the aisles and pointing at items.

### cloud SDK (boto3)
**Meaning:** A software development kit: a library for calling a cloud's APIs from your own code. It handles request signing, retries and finding credentials. boto3 is the AWS SDK for Python.
**Usage:** "The script uses boto3 to list every bucket and check its settings."
**Related:** AWS CLI (gcloud, az), IAM condition, eventual consistency (cloud APIs)
**Plain:** A ready-made code library that lets your own program create and use things in the cloud.
**Simple:** A universal remote for programmers: your code presses a named button and the library handles the signal.

### access key (access key ID, secret access key)
**Meaning:** A long-lived credential pair that signs cloud API requests: an ID that names the key and a secret that proves ownership. Leaked keys are abused quickly, so prefer short-lived role credentials, and never commit keys to a repository.
**Usage:** "An access key ended up in a public repo, deactivate it now and check the audit log."
**Related:** cloud root account (root user), trust policy, cloud audit log (CloudTrail)
**Plain:** A username and password pair that programs use to get into a cloud account. Anyone who copies it can act as you.
**Simple:** A spare house key that never expires: convenient, until it falls out of your pocket.

### cloud root account (root user)
**Meaning:** The identity created with the account itself, with unrestricted control including billing and closure. It is protected with multi-factor authentication, given no access keys and used only for the few tasks that require it.
**Usage:** "Nobody logs in as root for daily work, use your role."
**Related:** cloud account (AWS account, Azure subscription, GCP project), access key (access key ID, secret access key), AWS Organizations (multi-account setup)
**Plain:** The owner login of a cloud account that can do absolutely anything, so it is locked away.
**Simple:** The master key of a building stays in a safe, while staff carry keys for their own rooms.

### trust policy
**Meaning:** The policy attached to an IAM role that states which users, services or accounts may assume it. It answers who can take on the role, while the role's permission policies say what they can then do.
**Usage:** "The permissions are fine, but the trust policy doesn't let Lambda assume the role."
**Related:** cross-account access, IAM condition, confused deputy, resource-based policy (bucket policy)
**Plain:** A rule that lists who is allowed to step into a particular set of powers.
**Simple:** The list at the door of the control room saying who may put on the operator's badge.

### resource-based policy (bucket policy)
**Meaning:** An access policy attached to a resource, such as a storage bucket or queue, naming which principals may do what with it. It differs from an identity-based policy, which is attached to the user or role, and can grant access to other accounts.
**Usage:** "The bucket policy lets the logging account write here, our role policies don't mention it."
**Related:** cross-account access, explicit deny, public bucket (bucket exposure), trust policy
**Plain:** The access rules are written on the thing itself, saying who may use it.
**Simple:** A guest list taped to the door of one room, instead of a list of rooms carried by each person.

### explicit deny
**Meaning:** A policy statement that denies an action. In AWS policy evaluation it overrides every allow from any other policy, while an action with no matching allow is only denied by default.
**Usage:** "Adding more permissions won't help, there's an explicit deny in the organization policy."
**Related:** IAM condition, AccessDenied error (not authorized to perform), AWS Organizations (multi-account setup)
**Plain:** A "no" written into the rules that wins over any number of "yes" entries.
**Simple:** A "no entry" sign on a door beats your staff badge, however many other doors it opens.

### IAM condition
**Meaning:** An extra clause in an identity and access management (IAM) policy that makes it apply only when request details match, such as source IP, resource tag, region or whether MFA was used.
**Usage:** "Add a condition so the role can only stop instances tagged as dev."
**Related:** explicit deny, trust policy, resource-based policy (bucket policy)
**Plain:** A permission with an "only if" attached, for example only from the office or only for test machines.
**Simple:** A teenager may borrow the car, but only on weekends and only within town.

### AccessDenied error (not authorized to perform)
**Meaning:** The cloud API's refusal when the calling identity may not perform an action on a resource. The message often names the identity and action, and the cause can be a missing allow, an explicit deny, a boundary or the wrong credentials.
**Usage:** "It says the role is not authorized to perform s3:PutObject, so check which role the job actually assumed."
**Related:** explicit deny, IAM condition, cloud audit log (CloudTrail), IAM Access Analyzer
**Plain:** The cloud says your program isn't allowed to do what it tried to do.
**Simple:** Your key card flashes red at a door: either it was never given that door, or you're holding someone else's card.

### cross-account access
**Meaning:** Letting an identity in one cloud account use resources in another, usually by assuming a role there or through a resource-based policy. Both sides typically have to permit it, which keeps accounts separate without copying credentials.
**Usage:** "The CI account assumes a deploy role in prod, that's the only cross-account access we allow."
**Related:** trust policy, resource-based policy (bucket policy), AWS Organizations (multi-account setup)
**Plain:** Giving someone from one cloud account permission to work with certain things in another.
**Simple:** A neighbor may water your plants: you give them access to that one balcony, and they agree to do it.

### IAM Access Analyzer
**Meaning:** An AWS tool that reports resources shared with outside accounts or the public and can find unused roles, keys and permissions. It also checks policies for errors and can suggest narrower ones based on recorded activity.
**Usage:** "Access Analyzer shows that role can be assumed by an account we don't recognize."
**Related:** trust policy, cross-account access, cloud audit log (CloudTrail), public bucket (bucket exposure)
**Plain:** An automatic reviewer that points out who from outside can get into your cloud and which permissions nobody uses.
**Simple:** A locksmith's audit listing which outsiders hold keys and which keys haven't turned a lock in months.

### cloud audit log (CloudTrail)
**Meaning:** A record of API calls in a cloud account showing who did what, when and from where. AWS calls its service CloudTrail, and high-volume data events usually have to be enabled separately.
**Usage:** "Check CloudTrail to see who opened that security group."
**Related:** Amazon CloudWatch, GuardDuty (cloud threat detection), ClickOps
**Plain:** A diary the cloud keeps of every action taken in your account and who took it.
**Simple:** The visitor log at a front desk: when something goes missing, you see who came in and at what time.

### Amazon CloudWatch
**Meaning:** AWS's monitoring service for metrics, logs, dashboards and alarms. Many services report to it automatically, and alarms can notify people or trigger actions such as scaling.
**Usage:** "The Lambda errors are in CloudWatch Logs, and the alarm on them should have paged us."
**Related:** cloud audit log (CloudTrail), Amazon EventBridge, desired capacity (min, max, desired)
**Plain:** A service that watches your cloud systems, collects their numbers and messages, and raises an alarm when something looks wrong.
**Simple:** The instrument panel of a boiler room, with gauges, a logbook and a bell that rings when pressure climbs.

### VPC flow logs
**Meaning:** Records of network traffic to and from interfaces in a virtual private cloud (VPC), showing addresses, ports, byte counts and whether it was accepted or rejected. They capture connection metadata, not packet contents.
**Usage:** "Flow logs show REJECT on port 5432, so the security group is blocking the app."
**Related:** ENI (elastic network interface), GuardDuty (cloud threat detection), private endpoint (private link)
**Plain:** A log of which machines talked to which in your cloud network, and which attempts were turned away.
**Simple:** An itemized phone bill: it shows who called whom and for how long, but not what was said.

### GuardDuty (cloud threat detection)
**Meaning:** An AWS managed service that analyzes sources such as audit events, flow logs and DNS queries to report suspicious behavior, for example credentials used from an unusual place or an instance mining cryptocurrency. It detects and alerts, and responding is up to you or your automation.
**Usage:** "GuardDuty says an instance is talking to a known mining pool, isolate it."
**Related:** cloud audit log (CloudTrail), VPC flow logs, cloud security posture management (CSPM)
**Plain:** A cloud guard that watches activity for signs of a break-in and sends a warning.
**Simple:** Your bank noticing a card payment from another country minutes after one at your local shop.

### cloud security posture management (CSPM)
**Meaning:** Tools that continuously check cloud accounts against security rules and flag risky settings such as public storage, open ports or missing encryption. They find misconfigurations rather than attacks in progress, and some can fix them automatically.
**Usage:** "The CSPM dashboard has three hundred findings, start with anything exposed to the internet."
**Related:** public bucket (bucket exposure), GuardDuty (cloud threat detection), IAM Access Analyzer
**Plain:** An automatic inspector that keeps looking through your cloud for settings that leave it unsafe.
**Simple:** A caretaker who walks the building every hour looking for unlocked doors and open windows.

### public bucket (bucket exposure)
**Meaning:** An object storage bucket whose settings let anyone on the internet read or list its contents, sometimes write them. It is a common cause of data leaks, prevented with account-wide public access blocks and found by posture scans.
**Usage:** "The backups were in a public bucket, turn on block public access for the whole account."
**Related:** resource-based policy (bucket policy), cloud security posture management (CSPM), server-side encryption (SSE)
**Plain:** An online storage folder left open so that strangers can see the files in it.
**Simple:** A filing cabinet put out on the sidewalk with the drawers unlocked.

### server-side encryption (SSE)
**Meaning:** Encryption that the storage or database service performs when writing data and reverses when an authorized request reads it. Keys can be managed by the provider or by you. It protects stored media, not data exposed through overly broad permissions.
**Usage:** "SSE was on, but the bucket was public, so anyone still got the plain files."
**Related:** customer-managed key (CMK), CloudHSM (hardware security module), public bucket (bucket exposure)
**Plain:** The cloud scrambles your data when saving it and unscrambles it for those who are allowed to read it.
**Simple:** A valet locks your coat in the cloakroom, but still hands it to whoever is allowed to ask for it.

### customer-managed key (CMK)
**Meaning:** An encryption key in a cloud key management service that you create and control, deciding who may use it, when it rotates and whether it is disabled. Deleting it makes data encrypted with it unrecoverable.
**Usage:** "Use a customer-managed key so we can audit every decrypt and cut off access if needed."
**Related:** server-side encryption (SSE), CloudHSM (hardware security module), cloud audit log (CloudTrail)
**Plain:** A digital key for scrambling data that you control yourself, instead of leaving it entirely to the provider.
**Simple:** Your own padlock on a rented storage unit: you choose who gets a copy, and losing it for good locks you out.

### CloudHSM (hardware security module)
**Meaning:** An AWS service that provides dedicated hardware security modules, tamper-resistant devices that generate and use cryptographic keys without exposing them. You manage the keys and users yourself, typically to meet strict compliance requirements.
**Usage:** "The auditor requires keys in hardware that only we control, so it's CloudHSM."
**Related:** customer-managed key (CMK), server-side encryption (SSE), data residency (region restriction)
**Plain:** A rented, specially protected device that keeps secret keys locked inside and does the locking and unlocking itself.
**Simple:** A notary's seal kept in a safe that stamps documents you pass in, but never lets the seal come out.

### Amazon EC2
**Meaning:** Elastic Compute Cloud, the AWS service for renting virtual machines called instances, in many sizes and hardware types. You manage the operating system and what runs on it, and pay for the time and options used.
**Usage:** "It's just one EC2 instance, so if it dies, we're down."
**Related:** Amazon EBS (elastic block store), desired capacity (min, max, desired), spot fleet (mixed instances policy)
**Plain:** A service that rents you computers in Amazon's data centers that you control over the internet.
**Simple:** Renting an empty workshop by the hour: you get the room and power, and bring your own project.

### Amazon RDS (Aurora)
**Meaning:** Relational Database Service, AWS's managed relational databases, where the provider handles provisioning, backups, patching and failover options. Aurora is its cloud-built engine compatible with MySQL and PostgreSQL. Schema and query tuning remain your job.
**Usage:** "RDS takes the nightly snapshot, but nobody has tested restoring one."
**Related:** managed service, Amazon DynamoDB, regional and zonal resource, cross-region replication
**Plain:** A database that Amazon sets up and looks after for you, while you decide what goes into it.
**Simple:** Leasing a car with servicing included: someone else changes the oil, but you still decide where to drive.

### Amazon DynamoDB
**Meaning:** AWS's serverless key-value and document database, which scales without servers for you to manage. Performance depends on choosing partition keys that match your access patterns and spread load evenly.
**Usage:** "All writes hit the same partition key, that's why DynamoDB is throttling us."
**Related:** Amazon RDS (Aurora), managed service, Amazon Kinesis
**Plain:** A database run entirely by Amazon where you look items up by a key, and it grows as you need.
**Simple:** A coat check: hand over the ticket number and get exactly that coat, however many hang there.

### Amazon EBS (elastic block store)
**Meaning:** Network-attached block storage volumes that EC2 instances use like disks. A volume lives in one availability zone, can persist independently of the instance and is backed up through snapshots.
**Usage:** "The instance is gone, but the EBS volume survived, attach it to a new one."
**Related:** Amazon EC2, regional and zonal resource, orphaned resource (zombie resource)
**Plain:** A virtual hard drive for a rented computer, which can be kept even when the computer is thrown away.
**Simple:** A removable drive you can plug into a replacement computer, as long as it's in the same building.

### Amazon CloudFront
**Meaning:** AWS's content delivery network, which caches and serves content from edge locations in front of origins such as S3 buckets or load balancers. Cached objects stay until they expire or are invalidated.
**Usage:** "Users still see the old script, create an invalidation in CloudFront."
**Related:** edge location (local zone), Amazon Route 53, cloud load balancer (ALB, NLB)
**Plain:** A service that keeps copies of your website's files around the world so visitors get them from somewhere close.
**Simple:** A popular magazine stocked at every corner kiosk, so nobody has to travel to the printer.

### Amazon Route 53
**Meaning:** AWS's DNS service for hosting zones and registering domains, with health checks and routing policies such as weighted, latency-based and failover. Changes reach users as cached DNS answers expire.
**Usage:** "Route 53 fails over to the second region when the health check goes red."
**Related:** traffic shifting (weighted routing), multi-region deployment, Amazon CloudFront
**Plain:** A service that turns website names into server addresses and can send visitors elsewhere if a server is down.
**Simple:** A phone directory that gives callers the backup office's number when the main one stops answering.

### ECS (Elastic Container Service)
**Meaning:** AWS's own container orchestrator. Task definitions describe containers, and services keep the desired number running on EC2 instances or on Fargate, where you manage no servers. It has fewer concepts than Kubernetes but is tied to AWS.
**Usage:** "The ECS service keeps restarting the task because the load balancer health check fails."
**Related:** ECR (Elastic Container Registry), Amazon EC2, cloud load balancer (ALB, NLB)
**Plain:** An Amazon service that starts your packaged programs, keeps the right number running and replaces ones that fail.
**Simple:** A shift manager who makes sure three people are always at the counter and calls in a replacement when one leaves.

### ECR (Elastic Container Registry)
**Meaning:** AWS's managed registry for container images, private by default and controlled through IAM. It can scan images for vulnerabilities and expire old ones with lifecycle rules.
**Usage:** "Add a lifecycle rule to ECR, we're paying to store two years of old images."
**Related:** ECS (Elastic Container Service), GitHub Container Registry (GHCR), docker push and docker pull
**Plain:** Amazon's private storage for packaged applications, from which servers download what they should run.
**Simple:** A locked warehouse of ready meals, where only approved kitchens may collect them.

### Amazon EventBridge
**Meaning:** An AWS event bus that matches incoming events against rules and forwards them to targets such as functions or queues. It carries events from AWS services and your applications, and its scheduler can start tasks at set times.
**Usage:** "An EventBridge rule fires the cleanup function whenever an instance is terminated."
**Related:** AWS Step Functions, event source mapping (serverless trigger), Amazon CloudWatch
**Plain:** A switchboard that notices something happened and tells the right part of the system to react.
**Simple:** A mail sorter who reads each envelope and drops it in the trays of whoever asked for that kind.

### AWS Step Functions
**Meaning:** A managed service for workflows defined as state machines that chain functions and other AWS calls, with branching, retries, waiting and error handling. The execution history shows where a run stopped.
**Usage:** "Move the retry logic out of the Lambda and into Step Functions."
**Related:** function timeout, Amazon EventBridge, managed service
**Plain:** A service that runs a series of cloud tasks in order and decides what to do if one of them fails.
**Simple:** A flowchart that actually moves a work order from desk to desk and tries again when a desk is empty.

### Amazon Kinesis
**Meaning:** AWS services for streaming data, mainly Kinesis Data Streams, where producers write records into shards and several consumers read them in order per shard. Records are retained for a period, so they can be replayed.
**Usage:** "One consumer is falling behind the Kinesis stream, check its iterator age."
**Related:** event source mapping (serverless trigger), managed Kafka (Amazon MSK, Confluent Cloud), Amazon DynamoDB
**Plain:** A service that takes in a constant flow of small messages and lets programs read them, even again later.
**Simple:** A conveyor belt that records every parcel, so each team can work through them at its own speed.

### API Gateway (managed API front door)
**Meaning:** A cloud service that receives API requests and takes care of routing, authentication, rate limits and logging before passing them to functions or services. Timeouts and payload limits of the gateway apply even if the backend could handle more.
**Usage:** "The Lambda finished, but API Gateway had already returned a 504."
**Related:** function timeout, cloud load balancer (ALB, NLB), event source mapping (serverless trigger)
**Plain:** A hired receptionist for your programming interface, which checks requests and passes them to the right place.
**Simple:** A clinic's front desk checks your appointment, turns away crowds and sends you to the right room.

### Azure Functions
**Meaning:** Azure's serverless compute, running code in response to triggers such as HTTP requests, timers or queue messages. Bindings connect a function to other services with configuration instead of client code, and hosting plans affect scaling and cold starts.
**Usage:** "The timer trigger in Azure Functions runs the report every morning."
**Related:** cold start, Microsoft Azure, event source mapping (serverless trigger)
**Plain:** A Microsoft service that runs a small piece of your code only when something happens, with no server for you to manage.
**Simple:** A motion-activated light: nothing runs until something sets it off.

### Azure Blob Storage
**Meaning:** Azure's object storage for files of any kind, called blobs, organized into containers within a storage account. Access tiers trade storage price against access cost and retrieval delay.
**Usage:** "The uploads go to a blob container, and the app hands out time-limited SAS links."
**Related:** Google Cloud Storage (GCS), intelligent tiering (automatic storage tiering), public bucket (bucket exposure)
**Plain:** Microsoft's online storage for large numbers of files such as pictures, videos and backups.
**Simple:** A self-storage company: you rent an account, divide it into units and fill them with whatever you like.

### Google Cloud Storage (GCS)
**Meaning:** Google Cloud's object storage, where objects live in buckets with globally unique names and a chosen location. Storage classes range from frequently accessed to archive, and access is controlled with IAM.
**Usage:** "The build uploads its reports to a GCS bucket."
**Related:** Azure Blob Storage, object lock (bucket lock), Google Cloud (GCP)
**Plain:** Google's service for keeping files online and fetching them from programs.
**Simple:** A giant cloakroom where each item gets a unique name tag and can be fetched by that tag.

### BigQuery (cloud data warehouse)
**Meaning:** Google Cloud's serverless data warehouse for running SQL over very large datasets, with storage separate from compute. On-demand queries are billed by bytes processed, while capacity pricing reserves compute instead.
**Usage:** "That SELECT star scanned the whole table, filter on the partition column."
**Related:** Google Cloud (GCP), Google Cloud Storage (GCS), cost anomaly detection
**Plain:** A Google service for asking questions of enormous tables of data without setting up any servers.
**Simple:** A research service that charges by how many shelves it must search, so asking precisely costs less.

### Microsoft Entra ID (Azure Active Directory)
**Meaning:** Microsoft's cloud identity service for users, groups and applications, providing sign-in, multi-factor authentication and access policies. Managed identities let Azure resources authenticate without stored passwords. It is not the same as on-premises Active Directory.
**Usage:** "Give the app a managed identity in Entra ID so we can delete that connection password."
**Related:** Microsoft Azure, cross-account access, cloud root account (root user)
**Plain:** Microsoft's online register of who everyone is and what they may sign in to.
**Simple:** The central office that issues staff badges which open the doors of many different buildings.

### Cloudflare Workers
**Meaning:** A serverless platform that runs JavaScript, TypeScript or WebAssembly in lightweight isolates at Cloudflare's locations near users. Startup is very fast, but CPU time, memory and available APIs are more limited than on a full server.
**Usage:** "We rewrite the redirect in a Worker so it never reaches our origin."
**Related:** edge location (local zone), cold start, Amazon CloudFront
**Plain:** Small programs that run in many places around the world, close to whoever is visiting the website.
**Simple:** Instead of phoning head office, you ask a helper at the local branch who can settle simple requests on the spot.

### DigitalOcean and Hetzner (smaller cloud providers)
**Meaning:** Cloud and hosting providers with a narrower service catalog and simpler, often lower pricing than the largest clouds. Teams use them for virtual servers and basic managed services, doing more of the setup themselves.
**Usage:** "A couple of Hetzner servers are enough, we don't need the whole AWS catalog."
**Related:** AWS (Amazon Web Services), vendor lock-in, Railway, Render and Fly.io (app hosting platforms)
**Plain:** Smaller companies that rent out servers, with fewer extras and easier price lists.
**Simple:** A neighborhood hardware shop: less choice than the giant warehouse store, but you find the basics fast.

### Railway, Render and Fly.io (app hosting platforms)
**Meaning:** Platforms that take your repository or container image, build it if needed and run it with networking, TLS and logs handled for you. They trade some control over infrastructure for a much shorter path to a running app.
**Usage:** "For the prototype just connect the repo to Render and skip the cluster."
**Related:** Heroku, managed service, containerization
**Plain:** Services that put your app online with very little setup, so you don't have to configure servers.
**Simple:** A furnished apartment: move in your things and live there, without installing the plumbing.

### Heroku
**Meaning:** An early and well-known platform as a service: you push code with Git, it builds it with buildpacks and runs it in containers called dynos, with databases and other extras available as add-ons.
**Usage:** "git push heroku main, and the app is live."
**Related:** Railway, Render and Fly.io (app hosting platforms), managed service, containerization
**Plain:** A service where sending it your code is enough for it to run your app online.
**Simple:** Dropping film off at a photo lab: you hand over the roll and get finished pictures, without a darkroom.

### cold start
**Meaning:** The extra delay when a serverless platform has to create a new execution environment, load code and initialize it before handling a request. Package size, runtime and startup work affect how long it takes.
**Usage:** "The first request after lunch takes three seconds, that's a cold start."
**Related:** provisioned concurrency, scale to zero, function timeout
**Plain:** When a service has been idle, the first visitor waits a bit longer while it is started up.
**Simple:** A car on a winter morning takes a moment to get going, while one already running pulls away at once.

### provisioned concurrency
**Meaning:** An AWS Lambda setting that keeps a chosen number of execution environments initialized and ready, so those requests avoid cold starts. It costs money while configured, even without traffic.
**Usage:** "Put provisioned concurrency on the login function before the campaign starts."
**Related:** cold start, scale to zero, warm pool (instance warm-up)
**Plain:** Paying to keep a few copies of your function awake and ready, so nobody waits for it to start.
**Simple:** Keeping two taxis waiting with engines on outside a venue: riders leave at once, but you pay for the waiting.

### function timeout
**Meaning:** The maximum time a serverless invocation may run before the platform terminates it. It is configurable up to a platform limit, and work cut off this way may be left half done or retried.
**Usage:** "The export hits the function timeout, split it into batches."
**Related:** AWS Step Functions, cold start, API Gateway (managed API front door)
**Plain:** A time limit for a small cloud program. If it isn't finished in time, it is stopped.
**Simple:** A pay phone that cuts the call when time runs out, even in the middle of a sentence.

### event source mapping (serverless trigger)
**Meaning:** A Lambda resource that polls a queue or stream, such as SQS or Kinesis, and invokes a function with batches of records. Batch size and error handling settings matter, and processing should tolerate receiving a record again.
**Usage:** "One bad message makes the whole batch retry, enable partial batch responses on the event source mapping."
**Related:** Amazon Kinesis, Amazon EventBridge, function timeout
**Plain:** A connector that watches for new messages and hands them to your code in small bundles.
**Simple:** A runner who checks the order tray, grabs a handful of slips and takes them to the person who fills them.

### Lambda layer
**Meaning:** A zip archive of libraries, a custom runtime or other files that AWS Lambda makes available to a function alongside its own code. Several functions can share one, and each function references a specific layer version.
**Usage:** "Put the shared database driver in a layer so the deployment packages stay small."
**Related:** cold start, function timeout, cloud SDK (boto3)
**Plain:** A shared bundle of extra code that several small cloud programs can use without each carrying its own copy.
**Simple:** A shared toolbox that several workers take along, so each one only packs their own special items.

### managed service
**Meaning:** A service where the provider operates the software and infrastructure, including patching, and often backups and failover, while you configure and use it. You give up some control and still own your data, access settings and usage costs.
**Usage:** "Use the managed database, I don't want to be paged for failed disk upgrades."
**Related:** Amazon RDS (Aurora), vendor lock-in, cloud computing
**Plain:** The provider does the upkeep of a system for you, and you just use it.
**Simple:** Renting an apartment with a caretaker who fixes the boiler, while you still have to lock your own door.

### resource (cloud resource)
**Meaning:** Any individual object you create and manage in a cloud, such as a server, bucket, database, network rule or role. Each has an identifier, can usually be tagged and may cost money until it is deleted.
**Usage:** "Tag every resource with the team name, otherwise we can't tell who's paying for what."
**Related:** regional and zonal resource, orphaned resource (zombie resource), Azure resource group
**Plain:** Each single thing you set up in the cloud, from a computer to a storage folder.
**Simple:** Every item on a rental invoice, whether it's a truck, a ladder or a padlock, listed with its own number.

### control plane and data plane (cloud services)
**Meaning:** The control plane is the set of APIs that create and change resources. The data plane is the part that does their work, such as serving requests or reading data. One can fail while the other keeps running.
**Usage:** "During the outage our instances kept serving, but we couldn't launch new ones because the control plane was down."
**Related:** region outage, resource (cloud resource), multi-region deployment
**Plain:** One side of a cloud service handles setting things up, the other does the everyday work.
**Simple:** The office that installs new vending machines can be closed while the machines still sell drinks.

### regional and zonal resource
**Meaning:** A zonal resource lives in a single availability zone and becomes unavailable if that zone fails. A regional resource is spread or managed across zones by the provider. Which one you have decides what you must duplicate yourself.
**Usage:** "That disk is zonal, so a zone outage takes it with it."
**Related:** multi-region deployment, Amazon EBS (elastic block store), region outage
**Plain:** Some cloud things exist in only one data center area, others are covered by several nearby ones.
**Simple:** A single bakery closes if its street floods, while a chain in three neighborhoods can still sell bread.

### multi-region deployment
**Meaning:** Running a system in two or more cloud regions to survive a regional failure or to be closer to users. It can be active-active or active-passive, and data replication, consistency and failover testing are the hard parts.
**Usage:** "Multi-region for the static site is easy, for the database it's a whole project."
**Related:** cross-region replication, regional and zonal resource, Amazon Route 53, region outage
**Plain:** The same system runs in several parts of the world, so one area failing doesn't take it down.
**Simple:** Keeping an emergency office in another city, fully equipped, so work continues if the main one is flooded.

### cross-region replication
**Meaning:** Automatic, usually asynchronous copying of stored objects or database changes to another region. The copy can lag behind, and deletions or corrupted data may be replicated too, so it doesn't replace backups.
**Usage:** "Replication was running fine, it faithfully copied the bad delete to the second region."
**Related:** multi-region deployment, eventual consistency (cloud APIs), object lock (bucket lock)
**Plain:** The cloud keeps a second copy of your data in a faraway location and updates it for you.
**Simple:** A carbon copy sent to another city, arriving a little later, mistakes included.

### eventual consistency (cloud APIs)
**Meaning:** The delay after a change before every part of a cloud service sees it. A new role or permission may not work for several seconds, so automation should wait for a ready state or retry with backoff.
**Usage:** "The role exists but the function can't assume it yet, it's eventual consistency, just retry."
**Related:** control plane and data plane (cloud services), cloud SDK (boto3), AccessDenied error (not authorized to perform)
**Plain:** A change in the cloud can take a moment to be known everywhere, so right after making it things may seem missing.
**Simple:** A new employee is hired, but the door system at the far entrance learns their badge a few minutes later.

### global accelerator (anycast front end)
**Meaning:** A service that gives an application fixed IP addresses announced from many provider locations. Users' traffic enters the provider's network nearby and travels over it to a healthy regional endpoint. AWS calls its version Global Accelerator.
**Usage:** "The client needs two fixed IPs to allowlist, so put a global accelerator in front of both regions."
**Related:** edge location (local zone), multi-region deployment, Amazon CloudFront, cloud load balancer (ALB, NLB)
**Plain:** An entrance with one permanent address that lets users join the provider's fast network close to home.
**Simple:** A nearby on-ramp to a private highway, instead of driving local roads the whole way.

### cloud load balancer (ALB, NLB)
**Meaning:** A provider-run load balancer that spreads traffic across healthy targets. In AWS, the Application Load Balancer understands HTTP and can route by path or host, while the Network Load Balancer works at the TCP and UDP level.
**Usage:** "Use an ALB for the path routing, an NLB only sees connections."
**Related:** load balancer listener and rule, connection draining (deregistration delay), ECS (Elastic Container Service)
**Plain:** A managed traffic director that shares incoming requests among several servers and skips broken ones.
**Simple:** A greeter who sends each arriving guest to a free waiter and stops using one who has gone home sick.

### load balancer listener and rule
**Meaning:** A listener waits for connections on a protocol and port. Its rules, evaluated in priority order on a layer 7 load balancer, match things such as host or path and forward to a target group, redirect or return a fixed response.
**Usage:** "Add a rule on the 443 listener sending /api to the other target group."
**Related:** cloud load balancer (ALB, NLB), maintenance page, traffic shifting (weighted routing)
**Plain:** The listener is the door the balancer watches, and the rules decide where each visitor goes next.
**Simple:** A receptionist at one entrance with a list: deliveries go around back, job applicants go upstairs, everyone else waits here.

### connection draining (deregistration delay)
**Meaning:** Letting a server being removed finish its in-flight requests while the load balancer sends it no new ones, up to a set time. AWS calls the setting deregistration delay.
**Usage:** "Users got errors on every deploy until we set a proper deregistration delay."
**Related:** zero-downtime deployment, cloud load balancer (ALB, NLB), desired capacity (min, max, desired)
**Plain:** Before a server is shut down, it gets time to finish what it's doing and receives nothing new.
**Simple:** A shop at closing time locks the front door but still serves the customers already inside.

### warm pool (instance warm-up)
**Meaning:** A warm pool keeps pre-initialized instances, often stopped, ready to join an auto scaling group quickly. Instance warm-up is a related setting: the time a new instance is given before its metrics count in scaling decisions.
**Usage:** "Boot takes six minutes, so we keep a warm pool for traffic spikes."
**Related:** predictive scaling, desired capacity (min, max, desired), provisioned concurrency
**Plain:** Spare machines are prepared in advance so extra capacity is available sooner when demand rises.
**Simple:** Substitutes already changed and stretched on the bench, ready to run on without going to the locker room first.

### desired capacity (min, max, desired)
**Meaning:** The number of instances or tasks a scaling group currently tries to keep running. Scaling policies move it up and down between the configured minimum and maximum, and failed members are replaced to restore it.
**Usage:** "I terminated it by hand and a new one appeared, because desired is still three."
**Related:** predictive scaling, Amazon EC2, scale to zero
**Plain:** The number of machines you want running right now, kept within a lower and upper limit.
**Simple:** A thermostat setting for staff: at least two on shift, never more than ten, and today aim for four.

### predictive scaling
**Meaning:** Auto scaling that forecasts demand from past patterns and adds capacity ahead of time. It suits regular daily or weekly cycles and is usually combined with reactive scaling for surprises.
**Usage:** "Traffic jumps every morning at eight, predictive scaling starts the instances before that."
**Related:** desired capacity (min, max, desired), warm pool (instance warm-up), Amazon CloudWatch
**Plain:** The system learns when it is usually busy and gets more machines ready before the rush.
**Simple:** A café that brings in extra staff before lunch because it's busy every day at noon.

### scale to zero
**Meaning:** Removing all running instances of a service when there is no demand and starting them again on the next request or event. Compute cost drops to nothing while idle, though storage may still bill, and the first request waits for startup.
**Usage:** "The preview environments scale to zero overnight, so they cost almost nothing."
**Related:** cold start, provisioned concurrency, desired capacity (min, max, desired)
**Plain:** When nobody is using a service it shuts off completely, and wakes up when someone returns.
**Simple:** An escalator that stops when empty and starts moving again when someone steps on.

### InsufficientInstanceCapacity
**Meaning:** An EC2 error meaning AWS currently lacks free hardware for the requested instance type in that availability zone. It isn't your quota. Retrying later, using another zone or allowing several instance types usually helps.
**Usage:** "We got InsufficientInstanceCapacity for the GPU type, let the group use a second zone."
**Related:** spot fleet (mixed instances policy), Amazon EC2, regional and zonal resource
**Plain:** The cloud has run out of that particular kind of computer in that location for the moment.
**Simple:** The rental counter has no vans left today at this branch, even though you're allowed to rent one.

### spot fleet (mixed instances policy)
**Meaning:** Requesting capacity across several instance types and zones, including discounted spot instances that can be reclaimed at short notice. In AWS, Auto Scaling groups do this with a mixed instances policy, alongside the older Spot Fleet API.
**Usage:** "Give the mixed instances policy eight types, so one shortage doesn't empty the group."
**Related:** InsufficientInstanceCapacity, desired capacity (min, max, desired), Amazon EC2
**Plain:** Renting cheap spare computers of many kinds at once, so losing one kind doesn't stop the work.
**Simple:** Booking standby seats on several different flights, so a full plane doesn't strand the whole group.

### cloud pricing calculator
**Meaning:** A provider's web tool for estimating monthly costs from the services, sizes and usage you enter. The estimate is only as good as those assumptions, and data transfer and request charges are easy to miss.
**Usage:** "Run it through the pricing calculator before we promise the customer a number."
**Related:** free tier (always free, trial credits), cross-AZ traffic cost, cost anomaly detection
**Plain:** A website where you enter what you plan to use in the cloud and get an expected bill.
**Simple:** Pricing a kitchen with the store's online planner before buying, knowing forgotten parts will raise the total.

### free tier (always free, trial credits)
**Meaning:** The cloud usage a provider offers without charge: some services have permanent monthly allowances, others a time-limited trial or credits. Usage beyond the limits is usually billed automatically once payment details are on file.
**Usage:** "The instance was free tier, the extra disk and the public IP weren't."
**Related:** spend limit (billing hard cap), cost anomaly detection, orphaned resource (zombie resource)
**Plain:** A small amount of cloud use that costs nothing. Going past it can bring a real bill.
**Simple:** Free samples at a counter, where taking a second plateful quietly goes on your tab.

### orphaned resource (zombie resource)
**Meaning:** A resource left behind after its purpose ended, such as an unattached disk, reserved IP address or idle load balancer, that still costs money or poses a risk. Tags, infrastructure as code and regular cleanup help find them.
**Usage:** "We're paying for forty unattached volumes from servers deleted last year."
**Related:** resource (cloud resource), cost anomaly detection, Amazon EBS (elastic block store)
**Plain:** Something forgotten in the cloud that nobody uses but that keeps appearing on the bill.
**Simple:** A gym membership still charging your card years after you stopped going.

### cost anomaly detection
**Meaning:** A billing feature that learns normal spending patterns and alerts when costs deviate, for example after a runaway job or abused credentials. Billing data arrives with a delay, so the alert is not instant and doesn't stop anything by itself.
**Usage:** "The anomaly alert caught a logging loop that tripled our ingestion costs."
**Related:** spend limit (billing hard cap), orphaned resource (zombie resource), cloud pricing calculator
**Plain:** An automatic warning when your cloud bill starts growing in an unusual way.
**Simple:** A water company texting you because usage jumped overnight, which suggests a burst pipe.

### cross-AZ traffic cost
**Meaning:** Charges that some providers apply to data moving between availability zones in a region. Chatty services, replication and load balancing across zones can make it a noticeable line on the bill.
**Usage:** "Keep the cache reads in the same zone, cross-AZ traffic is eating the savings."
**Related:** regional and zonal resource, cloud load balancer (ALB, NLB), cloud pricing calculator
**Plain:** A fee for sending data between the separate data center areas within one region.
**Simple:** A small toll every time you cross the river between your two offices, painful if you cross all day.

### vendor lock-in
**Meaning:** Dependence on one provider's services, APIs, data formats or pricing that makes moving away costly. Using managed features deliberately can be a fair trade, as long as the exit cost, including data transfer, is understood.
**Usage:** "Step Functions is great, but it's lock-in, the workflow only runs on AWS."
**Related:** managed service, cloud migration (6 Rs), DigitalOcean and Hetzner (smaller cloud providers)
**Plain:** You rely so much on one company's tools that switching to another would be hard and expensive.
**Simple:** A coffee machine that only takes its maker's capsules: switching brands means buying a new machine.

### data residency (region restriction)
**Meaning:** A requirement that certain data be stored, and sometimes processed, only within a particular country or area. In the cloud it is enforced by choosing regions, blocking others by policy and checking where backups, logs and global services put data.
**Usage:** "Data must stay in the EU, so the backup replication to a US region has to go."
**Related:** cross-region replication, AWS Organizations (multi-account setup), public cloud and private cloud
**Plain:** A rule that some information must stay inside a certain country or region.
**Simple:** Medical files that may be filed in any cabinet you like, as long as the cabinet stays in this country.

### cloud migration (6 Rs)
**Meaning:** Moving systems to the cloud, planned per application with strategies often called the 6 Rs: rehost (move as is), replatform (small changes), repurchase (switch to SaaS), refactor, retire and retain.
**Usage:** "We rehost the legacy app first and refactor it later, otherwise we miss the data center deadline."
**Related:** vendor lock-in, managed service, containerization
**Plain:** Moving a company's software from its own machines to the cloud, deciding for each program how much to change it.
**Simple:** Moving house: some furniture goes as it is, some gets altered, some is replaced, thrown out or left behind.

### hub-and-spoke network
**Meaning:** A network design where a central hub connects many isolated networks, the spokes, and hosts shared services such as firewalls or VPN access. Spokes talk to each other only through the hub, if at all.
**Usage:** "New projects get their own spoke VPC and reach the office through the hub."
**Related:** default VPC, private endpoint (private link), cloud account (AWS account, Azure subscription, GCP project)
**Plain:** Many separate networks all connect to one central one, which holds the things they share.
**Simple:** An airline routing flights through one big airport instead of flying directly between every pair of towns.

### default VPC
**Meaning:** The ready-made virtual network that an AWS account gets in each region, with public subnets that give new instances public IP addresses. It is convenient for experiments, while production usually uses a network designed on purpose.
**Usage:** "The database is in the default VPC with a public address, we need to move it."
**Related:** ENI (elastic network interface), hub-and-spoke network, cloud security posture management (CSPM)
**Plain:** A preset network that lets you start quickly, but connects things to the internet more readily than you may want.
**Simple:** A router straight out of the box: it works at once, but you should change settings before trusting it.

### ENI (elastic network interface)
**Meaning:** A virtual network card in an AWS VPC, with private IP addresses, security groups and a MAC address. Secondary interfaces can be detached and attached to another instance in the same availability zone, and many managed services create them in your subnets.
**Usage:** "We can't delete the subnet because a Lambda ENI is still in it."
**Related:** private endpoint (private link), VPC flow logs, Amazon EC2
**Plain:** A virtual version of the network plug of a computer, carrying its address and access rules.
**Simple:** A desk phone line with its number: unplug it from one desk, plug it in at another, and calls follow.

### session manager (agent-based shell access)
**Meaning:** Shell access to a server through the cloud API using an agent on the machine that connects outward, so no inbound SSH port or key is needed. AWS offers it as Systems Manager Session Manager, with IAM control and session logging.
**Usage:** "Close port 22 and use Session Manager, we get an audit trail for free."
**Related:** cloud shell (browser terminal), cloud audit log (CloudTrail), default VPC
**Plain:** A way to type commands on a cloud server without leaving any door open to the internet.
**Simple:** Instead of leaving a window unlatched, someone inside calls you and you give instructions over that call.

### cloud shell (browser terminal)
**Meaning:** A terminal opened inside the cloud console, running on a temporary provider-hosted machine with command-line tools installed and your login already applied. Only a limited home directory, if any, persists between sessions.
**Usage:** "Open the cloud shell and run it there, you don't need to set up keys on your laptop."
**Related:** AWS CLI (gcloud, az), cloud console (management console), access key (access key ID, secret access key)
**Plain:** A command window in your web browser that is already set up to control your cloud account.
**Simple:** A loaner computer at the service desk with all the tools installed and you already signed in.

### edge location (local zone)
**Meaning:** A provider site closer to users than a full region. Edge locations mainly serve CDN caching, DNS and small functions, while AWS Local Zones extend a region with compute and storage in a particular city for low latency.
**Usage:** "The images are served from the edge, but the API call still goes all the way to the region."
**Related:** Amazon CloudFront, Cloudflare Workers, global accelerator (anycast front end)
**Plain:** A small outpost of a cloud provider near users, so some things respond faster.
**Simple:** A parcel pickup point in your neighborhood, while the big warehouse stays far away.

### region outage
**Meaning:** A failure that degrades many services across a whole cloud region at once, often through a shared internal dependency. Redundancy across zones doesn't help here, and recovery plans must not rely on tools hosted only in that region.
**Usage:** "During the region outage we couldn't even open our runbook, it was hosted there."
**Related:** multi-region deployment, regional and zonal resource, control plane and data plane (cloud services)
**Plain:** A whole area of a cloud provider has serious trouble, and many websites fail at the same time.
**Simple:** A citywide power cut: having a second socket in the same house doesn't help.

### spend limit (billing hard cap)
**Meaning:** A setting that suspends or blocks services once spending reaches a chosen amount, unlike a budget alert, which only notifies. Many large clouds offer no complete hard cap, and stopping services to save money can take your application offline.
**Usage:** "That's a budget alert, not a spend limit, it'll email us and keep charging."
**Related:** cost anomaly detection, free tier (always free, trial credits), cloud pricing calculator
**Plain:** A maximum amount you're willing to pay, after which things are switched off instead of billing more.
**Simple:** A prepaid phone card stops calls when the money is gone, while a contract just sends a bigger bill.

### confused deputy
**Meaning:** A security problem where a trusted service with its own permissions is tricked by one customer into acting on another's resources. In AWS it is prevented with conditions such as an external ID or the source account in the trust policy.
**Usage:** "The vendor role needs an external ID, otherwise we have a confused deputy risk."
**Related:** trust policy, IAM condition, cross-account access
**Plain:** A helper with many keys is talked into opening your door for someone else.
**Simple:** A valet who fetches any car named by anyone, without checking the ticket that proves it's theirs.

### cloud storage gateway
**Meaning:** A virtual or physical appliance that presents cloud storage to local systems as file shares, block volumes or virtual tapes, keeping frequently used data cached on site. AWS calls its service Storage Gateway.
**Usage:** "The old backup software writes to the gateway as if it were a tape library."
**Related:** storage retrieval fee (archive tier), intelligent tiering (automatic storage tiering), vendor lock-in
**Plain:** A go-between that makes online storage look like an ordinary drive to the computers in your building.
**Simple:** A mailbox slot in your office wall that actually leads to a huge warehouse, with recent items kept in a tray nearby.

### managed Kafka (Amazon MSK, Confluent Cloud)
**Meaning:** Apache Kafka or a Kafka-compatible event streaming service operated by a provider, which handles brokers, upgrades and replacement of failed nodes. Topics, partitions, consumer lag and client settings are still your responsibility.
**Usage:** "MSK keeps the brokers healthy, but the consumer lag is our problem."
**Related:** managed service, Amazon Kinesis, vendor lock-in
**Plain:** A company runs the message streaming system for you, while your programs send and read the messages.
**Simple:** A post office runs the sorting machines, but you still have to collect your own mail before it piles up.

### object lock (bucket lock)
**Meaning:** A storage setting that prevents object versions from being deleted or overwritten for a retention period or while a legal hold is in place. Used for compliance and ransomware protection, its strictest mode can't be lifted early, even by administrators.
**Usage:** "Backups go into a bucket with object lock, so stolen admin credentials can't wipe them."
**Related:** public bucket (bucket exposure), cross-region replication, Google Cloud Storage (GCS)
**Plain:** A time lock on stored files so nobody can delete or change them until the period ends.
**Simple:** A time capsule sealed until a set date, which even its owner can't open early.

### requester pays
**Meaning:** A bucket setting where whoever downloads the data is billed for requests and transfer, while the owner still pays for storage. Requesters must authenticate and explicitly accept the charge, so anonymous access doesn't work.
**Usage:** "The dataset is requester pays, add the flag or you'll get access denied."
**Related:** public bucket (bucket exposure), cross-AZ traffic cost, Google Cloud Storage (GCS)
**Plain:** The person fetching the files pays the download cost instead of the person who shares them.
**Simple:** Goods offered for collection: the seller stores them, and you pay for your own shipping.

### intelligent tiering (automatic storage tiering)
**Meaning:** Automatic movement of stored objects between price tiers according to how recently they were accessed. It suits unpredictable access patterns. Amazon S3 Intelligent-Tiering charges a small monitoring fee per object, while objects under 128 KB are neither monitored nor moved.
**Usage:** "We don't know which reports get reopened, so let intelligent tiering sort it out."
**Related:** storage retrieval fee (archive tier), Azure Blob Storage, cost anomaly detection
**Plain:** The storage service moves files you rarely open to cheaper shelves by itself.
**Simple:** A closet helper who moves clothes you haven't worn in months to the attic and brings them back when you reach for them.

### storage retrieval fee (archive tier)
**Meaning:** A charge for reading data from cheaper, infrequently accessed storage classes. Deep archive tiers may also need a restore that takes hours and can bill early deletion, so they only pay off for data rarely read.
**Usage:** "Restoring the whole archive cost more than a year of storing it."
**Related:** intelligent tiering (automatic storage tiering), cloud storage gateway, cloud pricing calculator
**Plain:** Very cheap storage for old files charges extra, and sometimes makes you wait, when you want them back.
**Simple:** Keeping boxes in a distant depot is cheap, but asking for one back costs a fee and takes a while.
