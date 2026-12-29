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
