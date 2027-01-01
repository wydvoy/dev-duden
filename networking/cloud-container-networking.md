# Cloud and container networking

Networks inside clouds, containers and Kubernetes.

### VPC (virtual private cloud)
**Meaning:** Your own isolated network inside a cloud provider, with an address range you choose. You split it into subnets and control routing and filtering, and nothing gets in or out unless you add a path for it.
**Usage:** "Put staging in its own VPC so a bad firewall rule there can't touch production."
**Related:** cloud subnet (public and private subnet), cloud route table, security group, VPC peering
**Plain:** A VPC (virtual private cloud) is a private, fenced-off network you get inside a rented cloud. You decide what may enter and leave.
**Simple:** Like renting a floor in an office tower: the building is shared, but your floor has its own doors and room numbers.

### cloud subnet (public and private subnet)
**Meaning:** A slice of a cloud network's address range. It counts as public when its route table sends internet traffic to an internet gateway, and private when it has no such direct route.
**Usage:** "The load balancer sits in the public subnet, but the database stays in a private one."
**Related:** VPC (virtual private cloud), cloud route table, internet gateway (cloud), NAT gateway
**Plain:** A subnet is one section of your cloud network. Public sections can be reached from the internet, private ones have no direct door to it.
**Simple:** A shop has a sales floor anyone can walk into and a stockroom that only staff reach from inside.

### cloud route table
**Meaning:** The list of rules that tells a cloud subnet where to send outgoing traffic, based on destination address range. The most specific matching route wins, and targets can be the local network, a gateway or a peering connection.
**Usage:** "The instance has a public IP, but the route table has no default route, so nothing reaches the internet."
**Related:** cloud subnet (public and private subnet), internet gateway (cloud), NAT gateway, VPC peering
**Plain:** A route table is the set of directions for traffic leaving a part of your cloud network. It says which exit to take for which destination.
**Simple:** A signpost at a junction: parcels for the next street go left, everything else goes out to the highway.

### internet gateway (cloud)
**Meaning:** The component attached to a cloud network that lets resources with public addresses exchange traffic with the internet. A subnet only uses it if its route table points there.
**Usage:** "We attached an internet gateway but forgot the route, so the server is still unreachable."
**Related:** cloud route table, cloud subnet (public and private subnet), NAT gateway, elastic IP (reserved public IP)
**Plain:** The internet gateway is the front door of your cloud network. Without it, and directions leading to it, nothing travels to or from the internet.
**Simple:** A gated estate has one road to the public street. A house is only reachable if its own lane connects to that gate.

### NAT gateway
**Meaning:** A managed cloud service that lets servers in private subnets open connections to the internet while outsiders cannot start connections to them. It rewrites their source address to its own and is usually billed per hour and per amount of data.
**Usage:** "Most of last month's bill is NAT gateway traffic from pulling container images."
**Related:** cloud subnet (public and private subnet), cloud route table, internet gateway (cloud), egress fee (data transfer cost)
**Plain:** NAT (network address translation) gateway lets hidden servers fetch things from the internet. Nobody on the internet can call them first.
**Simple:** A company switchboard: staff can dial out and show the main number, but strangers can't dial a desk directly.

### elastic IP (reserved public IP)
**Meaning:** A fixed public address reserved to your cloud account that you can attach to one resource and later move to another. It stays the same when servers are replaced, and providers often charge for it.
**Usage:** "Move the elastic IP to the new box and the partner's allowlist keeps working."
**Related:** internet gateway (cloud), VRRP virtual IP (floating IP), pointing a domain to a server
**Plain:** An IP address is a computer's number on a network. This one belongs to you and can be moved from one rented server to another.
**Simple:** Keeping your phone number when you switch to a new phone: callers notice nothing.

### security group
**Meaning:** A set of allow rules attached to cloud servers or their network interfaces, controlling which traffic may come in and go out. It is stateful, so replies to permitted connections pass automatically, and anything not allowed is blocked.
**Usage:** "Don't open 5432 to the world, allow it only from the app's security group."
**Related:** network ACL (NACL), VPC (virtual private cloud), cloud firewall, least privilege network access
**Plain:** A security group is a guest list for a rented server. Only the kinds of traffic written on it get through.
**Simple:** A doorman with a list lets invited guests in, and remembers them so they can walk out and back during that visit.

### network ACL (NACL)
**Meaning:** A filter applied at the boundary of a cloud subnet, with numbered allow and deny rules checked in order. It is stateless, so return traffic needs its own rule.
**Usage:** "Requests go in fine but replies die, the NACL is missing the outbound rule for ephemeral ports."
**Related:** security group, cloud subnet (public and private subnet), rule order (first match wins), cloud firewall
**Plain:** A NACL (network access control list) checks all traffic crossing the edge of one network section. It forgets what it saw, so both directions need permission.
**Simple:** A checkpoint guard with no memory checks your pass on the way in and again on the way out.

### VPC peering
**Meaning:** A direct private connection between two cloud networks so their resources can talk using internal addresses. The address ranges must not overlap, both sides need routes, and traffic usually cannot pass through one peer to reach a third.
**Usage:** "Peering isn't transitive, so analytics still can't reach the billing network through shared services."
**Related:** transit gateway (cloud hub), overlapping CIDR, cloud route table, private link (private endpoint)
**Plain:** Peering joins two private cloud networks directly, so they can talk without going over the public internet.
**Simple:** A connecting door between two neighboring flats. It doesn't give you access to the neighbor's other neighbor.

### transit gateway (cloud hub)
**Meaning:** A central cloud router that many private networks, VPNs and dedicated lines attach to, so each needs one connection instead of links to all the others. Its route tables decide who may reach whom.
**Usage:** "With twelve VPCs, peering each pair is a mess, let's hang them off a transit gateway."
**Related:** VPC peering, hybrid cloud networking, cloud route table, Direct Connect and ExpressRoute
**Plain:** It is a hub in the middle that connects many private networks. Each network plugs into the hub once.
**Simple:** Airlines fly through a hub airport instead of running a direct flight between every pair of cities.

### private link (private endpoint)
**Meaning:** A way to reach a particular cloud or partner service through a private address inside your own network, so the traffic never crosses the public internet. It exposes that one service only, not the whole network behind it.
**Usage:** "Add a private endpoint for object storage and we can drop the internet route from those subnets."
**Related:** VPC (virtual private cloud), VPC peering, internal DNS (private zone), NAT gateway
**Plain:** It gives an outside service a private entrance inside your own cloud network, so you don't have to go over the internet to use it.
**Simple:** A service hatch in your wall into the bakery next door: you get the bread, not a key to the bakery.

### Direct Connect and ExpressRoute
**Meaning:** The AWS and Microsoft Azure names for a dedicated network link from a company's site or colocation facility into their cloud, bypassing the public internet. It gives steadier delay and bandwidth, but it is not necessarily encrypted by itself.
**Usage:** "The nightly sync is too big for the VPN, finance approved Direct Connect."
**Related:** hybrid cloud networking, transit gateway (cloud hub), multi-cloud networking, egress fee (data transfer cost)
**Plain:** These are private lines from your own building or data center into a cloud provider, instead of using the ordinary internet.
**Simple:** A private rail siding straight into a factory: freight skips the public roads, though you still lock the containers if they matter.

### availability zone traffic cost
**Meaning:** The charge some cloud providers apply to data moving between availability zones in one region. Chatty services or database replicas spread across zones can add up to a noticeable bill.
**Usage:** "Half the inter-zone cost is the app reading from a cache in the other zone."
**Related:** region and zone (network placement), egress fee (data transfer cost), cloud load balancer (ALB, NLB)
**Plain:** Clouds have separate data center areas called zones. Some providers charge you when your own servers send data from one zone to another.
**Simple:** Two offices of the same firm send each other couriers all day, and every trip across town is billed.

### region and zone (network placement)
**Meaning:** A region is a geographic area of a cloud provider, and a zone is a physically separate part of it with its own power and network. Placement sets the delay to users and between services, and which outages you survive.
**Usage:** "Keep the app and database in the same region, every query currently crosses an ocean."
**Related:** availability zone traffic cost, edge computing (network edge compute), global server load balancing (GSLB)
**Plain:** A region is the part of the world where your servers are. Zones are separate buildings or sites there, so one failure doesn't take everything down.
**Simple:** A shop chain picks a city close to its customers, then opens two branches so one power cut doesn't close both.

### egress fee (data transfer cost)
**Meaning:** What a cloud provider charges for data sent out of its network, or out of a region. Incoming data is often free, so serving large files or moving to another provider can be the expensive direction.
**Usage:** "Put the video files behind a CDN before the egress fees eat the budget."
**Related:** content delivery network (CDN), availability zone traffic cost, multi-cloud networking, NAT gateway
**Plain:** Egress means data going out. Cloud providers often charge for it, so popular downloads can cost real money.
**Simple:** A storage unit that takes your boxes for free but charges for each one you carry out again.

### cloud load balancer (ALB, NLB)
**Meaning:** A managed service that accepts connections on one address and spreads them over several healthy backends. An application load balancer understands HTTP and can route by host or path, while a network load balancer forwards TCP or UDP connections.
**Usage:** "Use the ALB for the web app and an NLB for the game server's UDP traffic."
**Related:** target group, health check (load balancer probe), connection draining, global server load balancing (GSLB)
**Plain:** A load balancer shares visitors among several servers so none is overwhelmed. ALB (application) reads web requests, NLB (network) just passes connections along.
**Simple:** A host at a busy restaurant seats each new group at a table with a free waiter.

### target group
**Meaning:** The named set of backends, such as server instances, IP addresses or containers, that a load balancer rule forwards to, together with the port and health check used for them. The term comes mainly from AWS.
**Usage:** "All targets in the group are unhealthy because the health check path returns a redirect."
**Related:** cloud load balancer (ALB, NLB), health check (load balancer probe), blue-green traffic switch
**Plain:** A target group is the list of servers a load balancer may send visitors to, plus how to check that they work.
**Simple:** The duty roster at a taxi desk: only drivers on the list who answer the radio get the next fare.

### metadata address (169.254.169.254)
**Meaning:** A link-local address that cloud servers query to learn about themselves, including settings and temporary credentials for their assigned role. Applications that fetch user-supplied URLs must block it, and providers offer protected request modes to prevent credential theft.
**Usage:** "Require the token-based metadata mode, so a URL fetch bug can't just read the role keys."
**Related:** security group, cloud firewall, least privilege network access
**Plain:** It is a special internal address where a rented server can ask about itself and get temporary passwords. It must be guarded so intruders can't ask too.
**Simple:** A key cabinet inside the staff room: handy for employees, dangerous if a visitor can talk someone into opening it for them.

### overlapping CIDR
**Meaning:** Two networks using address ranges that share addresses, written in CIDR notation such as 10.0.0.0/16. Routers then cannot tell which side is meant, which blocks peering and clean VPN connections unless addresses are changed or translated.
**Usage:** "Both companies picked 10.0.0.0/16, so the merger network needs NAT or renumbering."
**Related:** VPC peering, hybrid cloud networking, cloud route table, pod network (pod CIDR)
**Plain:** CIDR (classless inter-domain routing) is a short way to write a block of network addresses. If two networks use the same block, they can't simply be joined.
**Simple:** Two streets with the same name and house numbers in one town: the mail carrier can't know which one you mean.

### hybrid cloud networking
**Meaning:** Connecting a company's own offices or data centers with its cloud networks so they work as one routed network, usually over VPN tunnels or dedicated lines. Address planning, routing and DNS must fit on both sides.
**Usage:** "The tunnel is up, but on-prem still can't resolve the cloud database name."
**Related:** Direct Connect and ExpressRoute, transit gateway (cloud hub), overlapping CIDR, internal DNS (private zone)
**Plain:** It joins the computers in your own buildings with the ones you rent in the cloud, so they can reach each other privately.
**Simple:** A bridge between an old house and a new annex: people walk across without going out into the street.

### multi-cloud networking
**Meaning:** Linking networks that live at different cloud providers, through VPNs, dedicated interconnects or a third-party network layer. Each provider names and limits things differently, and traffic between them is usually billed as egress.
**Usage:** "The app is on one cloud and the warehouse on another, so multi-cloud networking is on us now."
**Related:** hybrid cloud networking, egress fee (data transfer cost), overlapping CIDR, Direct Connect and ExpressRoute
**Plain:** It means connecting rented networks from two or more cloud companies so systems in them can talk.
**Simple:** Linking rail networks of two countries: each has its own rules, and you pay at the border.

### container networking
**Meaning:** How containers get network interfaces and addresses and reach each other, their host and the outside world. It typically combines isolated network namespaces, virtual cables, software bridges or overlays, address translation and name lookup.
**Usage:** "The app works on my machine but not in compose, it's a container networking thing."
**Related:** Docker bridge network, network namespace, container DNS, CNI (Container Network Interface)
**Plain:** Containers are boxed-off programs. Container networking gives each box an address and a way to talk to others.
**Simple:** Flats in one building each get their own doorbell and intercom, plus one shared entrance to the street.

### Docker bridge network
**Meaning:** A virtual switch on one host that connects containers, which is Docker's default network type. Containers reach the outside through address translation, and only user-defined bridge networks let them find each other by name.
**Usage:** "Create your own bridge network instead of the default, then the API can call db by name."
**Related:** Linux bridge, Docker port mapping (publish port), container DNS, Docker host network
**Plain:** It is a small software network inside your computer that the containers are plugged into.
**Simple:** A power strip for network cables inside the machine: boxes plugged into the same strip can talk, and one line leads outside.

### Docker host network
**Meaning:** A mode where a container shares the host's network stack instead of getting its own, so a program listening on a port is reachable on the host directly and port publishing is ignored. Behavior on Docker Desktop differs from Linux.
**Usage:** "Use host networking for the discovery tool, its broadcasts don't get through the bridge."
**Related:** Docker bridge network, Docker port mapping (publish port), network namespace
**Plain:** The container uses the computer's own network connection instead of a separate one of its own.
**Simple:** A lodger who uses the family's front door and address rather than having a separate entrance.

### Docker port mapping (publish port)
**Meaning:** A setting that forwards a port on the host to a port inside a container, written host first, as in 8080:80. By default it listens on all host interfaces, which may expose the service to the network.
**Usage:** "Publish it as 127.0.0.1:5432:5432 so the database isn't open to the whole office."
**Related:** Docker bridge network, Docker host network, firewall rule, bind() (bind a port)
**Plain:** A port is a numbered door for network traffic. Publishing connects a door on your computer to a door inside a container.
**Simple:** A hotel forwards calls from outside line 8080 to extension 80 in one particular room.

### host.docker.internal
**Meaning:** A special host name that containers use to reach services running on the host machine. It works out of the box with Docker Desktop, while on Linux you usually add it with the host-gateway option.
**Usage:** "Inside the container localhost is the container itself, use host.docker.internal for the API on your laptop."
**Related:** Docker bridge network, container DNS, Docker port mapping (publish port)
**Plain:** It is a name that lets a program inside a container call back to the computer that runs it.
**Simple:** A guest in your house dials a short code to reach you, without needing to know your real number.

### container DNS
**Meaning:** The name lookup that lets containers find each other by container or service name instead of by address, which changes when containers are recreated. Docker answers this on user-defined networks, and orchestrators run their own DNS.
**Usage:** "Don't hardcode 172.18.0.3, call http://api:3000 and let container DNS sort it out."
**Related:** Docker bridge network, CoreDNS, service discovery
**Plain:** DNS (domain name system) turns names into addresses. Here it lets containers call each other by name, even after their addresses change.
**Simple:** You ask for a colleague by name at the front desk, which knows which desk they sit at today.

### veth pair
**Meaning:** Two linked virtual network interfaces in Linux, where whatever enters one comes out of the other. Container setups often put one end inside the container's network namespace and plug the other into a bridge on the host.
**Usage:** "Find the host side of the veth pair and run tcpdump there, the image has no tools."
**Related:** network namespace, Linux bridge, Docker bridge network
**Plain:** It is a virtual network cable with two ends, used to connect a boxed-off container to the rest of the computer.
**Simple:** A speaking tube between two rooms: what you say into one end comes out of the other.

### network namespace
**Meaning:** A Linux kernel feature that gives a group of processes their own interfaces, addresses, routes, ports and firewall rules. Each container or Kubernetes pod normally gets one, so two of them can both listen on port 80.
**Usage:** "Enter the pod's network namespace and check which routes it actually sees."
**Related:** veth pair, Linux bridge, container networking
**Plain:** It gives a program its own private copy of the network setup, separate from everything else on the same computer.
**Simple:** Each flat in a block has its own room numbering, so every one of them can have a "room 1".

### Linux bridge
**Meaning:** A software Ethernet switch in the Linux kernel that forwards frames between attached interfaces by MAC address. It is the usual base for container and virtual machine networks on one host.
**Usage:** "The VM's tap device never got added to br0, so it sees no traffic."
**Related:** veth pair, Docker bridge network, virtual switch (vSwitch), Open vSwitch (OVS)
**Plain:** It is a network switch made of software inside Linux, connecting virtual and real network ports.
**Simple:** A sorting shelf in a shared house: post goes into the slot of whoever it is addressed to.

### macvlan and ipvlan
**Meaning:** Linux drivers that give containers their own presence on the physical network without a bridge and address translation. Macvlan gives each one its own MAC address, while ipvlan shares the parent's MAC and separates by IP address.
**Usage:** "The switch limits MAC addresses per port, so use ipvlan instead of macvlan."
**Related:** Docker bridge network, Linux bridge, MAC address table (CAM table)
**Plain:** These let a container appear on your local network like a separate device with its own address.
**Simple:** Macvlan gives every flatmate their own mailbox. Ipvlan keeps one mailbox and sorts by the name on the envelope.

### CNI (Container Network Interface)
**Meaning:** A specification and set of plugins for configuring container network interfaces. In Kubernetes the container runtime calls the CNI plugin to connect each new pod and give it an address.
**Usage:** "Nodes stay NotReady until a CNI plugin is installed."
**Related:** Flannel, Calico and Cilium, pod network (pod CIDR), network namespace
**Plain:** CNI is the agreed plug shape between container systems and the add-ons that do their networking, so different add-ons can be swapped in.
**Simple:** A standard wall socket: any maker's appliance can be plugged in without rewiring the house.

### Flannel, Calico and Cilium
**Meaning:** Widely used Kubernetes network plugins. Flannel focuses on simple pod connectivity, Calico adds network policy and flexible routing, and Cilium builds on eBPF for networking, policy and visibility.
**Usage:** "Flannel won't enforce our policies on its own, we need Calico or Cilium."
**Related:** CNI (Container Network Interface), NetworkPolicy, pod network (pod CIDR), eBPF networking (XDP)
**Plain:** These are add-ons that connect the containers in a Kubernetes cluster. Some also control which of them may talk.
**Simple:** Three firms that can wire a building: one just gets phones working, the others also set who may call whom.

### Kubernetes Service (ClusterIP)
**Meaning:** A Kubernetes object that gives a changing set of pods, chosen by labels, one stable name and virtual IP. The default ClusterIP type is reachable only from inside the cluster.
**Usage:** "The Service has no endpoints, its selector doesn't match the pod labels."
**Related:** kube-proxy, CoreDNS, headless service, NodePort and LoadBalancer service
**Plain:** Kubernetes keeps replacing running copies of an app. A Service gives them one fixed internal address that always leads to a working copy.
**Simple:** A clinic's single reception number: whoever is on duty answers, even though the staff change every shift.

### NodePort and LoadBalancer service
**Meaning:** Two Kubernetes Service types that accept outside traffic. NodePort opens the same high port on every node, and LoadBalancer asks the cloud or an add-on for an external load balancer with its own address.
**Usage:** "NodePort is fine for testing, but give the public API a LoadBalancer or put it behind ingress."
**Related:** Kubernetes Service (ClusterIP), Ingress (Kubernetes Ingress), MetalLB, cloud load balancer (ALB, NLB)
**Plain:** These are two ways to let the outside world reach an app in a cluster: a numbered door on every machine, or a proper public entrance.
**Simple:** Either a numbered side door on every building of a campus, or one staffed main gate with a street address.

### Ingress (Kubernetes Ingress)
**Meaning:** A Kubernetes object holding rules that route outside HTTP and HTTPS requests to Services by host name and path, and that can name TLS certificates. It does nothing unless an ingress controller is running.
**Usage:** "Add an Ingress rule so /api goes to the backend and everything else to the frontend."
**Related:** ingress controller, Gateway API (Kubernetes), Kubernetes Service (ClusterIP), NodePort and LoadBalancer service
**Plain:** An Ingress is a list that says which web address should lead to which app inside the cluster.
**Simple:** The directory board in a lobby: visitors for billing go to floor two, everyone else to the ground floor.

### ingress controller
**Meaning:** The running program, usually a reverse proxy, that watches Ingress objects and configures itself to route traffic accordingly. Clusters often need one installed, and features beyond the basic rules differ between controllers.
**Usage:** "The Ingress has no address because there's no ingress controller in this cluster."
**Related:** Ingress (Kubernetes Ingress), Gateway API (Kubernetes), NodePort and LoadBalancer service
**Plain:** It is the worker that actually does what the routing list says, receiving web requests and passing them to the right app.
**Simple:** The directory board only lists the floors. The receptionist who reads it and walks visitors there is the controller.

### Gateway API (Kubernetes)
**Meaning:** A newer set of Kubernetes resources for traffic routing, such as GatewayClass, Gateway and HTTPRoute. It separates the roles of platform and application teams and supports more routing features than Ingress without controller-specific annotations.
**Usage:** "The platform team owns the Gateway, we only ship our own HTTPRoute."
**Related:** Ingress (Kubernetes Ingress), ingress controller, Kubernetes Service (ClusterIP), service mesh (Istio, Linkerd)
**Plain:** It is the more flexible successor to Ingress for saying how outside traffic reaches apps in a cluster.
**Simple:** The building manager installs the entrance doors, and each tenant writes their own sign saying where their visitors go.

### NetworkPolicy
**Meaning:** A Kubernetes object that limits which pods, namespaces or address ranges selected pods may exchange traffic with. It is enforced only if the network plugin supports it, and once a pod is selected, only listed traffic is allowed in that direction.
**Usage:** "Our egress policy blocked DNS, allow port 53 to kube-system as well."
**Related:** Flannel, Calico and Cilium, pod network (pod CIDR), least privilege network access
**Plain:** It is a rulebook saying which parts of an application are allowed to talk to each other inside a cluster.
**Simple:** Office key cards: once a room gets a card reader, only people on its list get in.

### pod network (pod CIDR)
**Meaning:** The flat network in which every Kubernetes pod has its own IP address and can reach other pods without address translation between them. The pod CIDR is the address range those IPs come from, often split per node.
**Usage:** "The pod CIDR collides with the office VPN, so half the team can't reach the cluster."
**Related:** CNI (Container Network Interface), overlapping CIDR, NetworkPolicy, Kubernetes Service (ClusterIP)
**Plain:** Every small running unit in a cluster, called a pod, gets its own address from a reserved block.
**Simple:** A hotel reserves room numbers floor by floor, and any room can phone any other room directly.

### kube-proxy
**Meaning:** The Kubernetes component on each node that makes Service addresses work by programming forwarding rules, for example with iptables or nftables, toward the current pods. Some network plugins replace it.
**Usage:** "The Service IP fails on just one node, check whether kube-proxy is healthy there."
**Related:** Kubernetes Service (ClusterIP), NodePort and LoadBalancer service, iptables chains (INPUT, OUTPUT, FORWARD), eBPF networking (XDP)
**Plain:** It runs on every machine in the cluster and sends traffic for a fixed internal address to one of the real app copies.
**Simple:** A mail room clerk on each floor who keeps a current list of where letters for "the sales team" should actually go.

### CoreDNS
**Meaning:** A DNS server built from plugins that runs in most Kubernetes clusters, answering names for Services and pods and forwarding other queries upstream.
**Usage:** "Lookups are slow across the whole cluster, check the CoreDNS pods first."
**Related:** container DNS, headless service, service discovery, Kubernetes Service (ClusterIP)
**Plain:** It is the phone book inside a cluster, turning app names into the addresses used to reach them.
**Simple:** The office switchboard operator knows every internal extension and passes outside questions to the public directory.

### headless service
**Meaning:** A Kubernetes Service with clusterIP set to None. Instead of one virtual address, its DNS name returns the addresses of the individual pods, which clients of databases and other stateful systems use to pick a particular member.
**Usage:** "The replicas need to find each other, so the StatefulSet gets a headless service."
**Related:** Kubernetes Service (ClusterIP), CoreDNS, service discovery, kube-proxy
**Plain:** It is a name that lists the addresses of all the copies, instead of one shared front address that picks for you.
**Simple:** Rather than a team's single hotline, you get every member's direct number and choose whom to call.

### service mesh (Istio, Linkerd)
**Meaning:** A network layer that puts proxies on the path between services to encrypt traffic, retry and time out requests, split traffic and collect metrics, without changing application code. A control plane such as Istio or Linkerd configures them.
**Usage:** "Turn on mutual TLS through the mesh instead of adding certificates to every service."
**Related:** sidecar proxy (Envoy), service discovery, circuit breaker, NetworkPolicy
**Plain:** It is a helper system that handles the conversations between the parts of an application, including secrecy and retries.
**Simple:** Every department gets a trained secretary who seals letters, resends lost ones and logs the post, so staff just write.

### sidecar proxy (Envoy)
**Meaning:** A proxy running next to one service instance, typically as a second container in the same pod, that takes its incoming and outgoing traffic. Envoy is a common choice, used for routing, TLS, retries and metrics.
**Usage:** "The app says connection refused because it started before the sidecar was ready."
**Related:** service mesh (Istio, Linkerd), service discovery, circuit breaker
**Plain:** A proxy is a go-between. A sidecar proxy sits right beside one program and handles its network traffic for it.
**Simple:** An interpreter who travels with one diplomat and handles every conversation going in or out.

### service discovery
**Meaning:** Finding the current addresses of a service's healthy instances at run time instead of configuring them by hand. It is done with a registry that instances join, or through DNS that the platform keeps up to date.
**Usage:** "Autoscaling adds nodes all day, so the gateway has to use service discovery."
**Related:** Consul, CoreDNS, health check (load balancer probe), container DNS
**Plain:** It is how programs look up where other programs currently are, because those places keep changing.
**Simple:** Food trucks move daily, so you check the app showing where each one is parked today.

### Consul
**Meaning:** A HashiCorp tool that keeps a catalog of services with health checks, answers lookups over DNS or HTTP, and offers a key-value store and service mesh features.
**Usage:** "Register the worker in Consul and the proxy picks it up once its check passes."
**Related:** service discovery, health check (load balancer probe), service mesh (Istio, Linkerd)
**Plain:** Consul is a program that keeps a live list of which services are running, where they are and whether they work.
**Simple:** A duty board that shows which doctors are in, which room they use, and removes those who stop responding.

### MetalLB
**Meaning:** An add-on that provides LoadBalancer Services in Kubernetes clusters without a cloud provider. It hands out addresses from a pool you define and announces them on the local network with ARP or NDP, or to routers with BGP.
**Usage:** "The service is stuck on pending, we're on bare metal and haven't set up MetalLB."
**Related:** NodePort and LoadBalancer service, anycast load balancing, VRRP virtual IP (floating IP)
**Plain:** Clouds hand out public entrances automatically. MetalLB does that job for clusters running on your own machines.
**Simple:** In a rented mall the landlord gives you a shopfront. In your own building you need someone to hang the door sign.

### eBPF networking (XDP)
**Meaning:** Running small, verified programs inside the Linux kernel to inspect, drop, rewrite or redirect packets. XDP hooks in at the network driver, before most of the kernel's network stack, which suits high-rate filtering and load balancing.
**Usage:** "Drop the flood in XDP, iptables is burning the CPU."
**Related:** Flannel, Calico and Cilium, kube-proxy, DDoS mitigation service
**Plain:** It lets you plug small safety-checked programs into the operating system to handle network data very early and very fast.
**Simple:** A guard at the gate turns unwanted trucks away before they drive in and get unpacked at the warehouse.

### Open vSwitch (OVS)
**Meaning:** An open-source software switch for virtualized environments, with VLANs, tunnels such as VXLAN and control through OpenFlow. It is used under several virtualization and cloud platforms.
**Usage:** "Check the flows on the OVS bridge, the tunnel is up but packets are being dropped."
**Related:** virtual switch (vSwitch), Linux bridge, OpenFlow, NFV (network functions virtualization)
**Plain:** It is a very configurable network switch made of software, mostly used to connect virtual machines.
**Simple:** A sorting machine inside one server whose rules can be rewritten remotely to send each packet exactly where wanted.

### virtual switch (vSwitch)
**Meaning:** A switch implemented in software inside a hypervisor or host that connects virtual machines to each other and to the physical network cards, often with VLAN tagging.
**Usage:** "The new VM is on the wrong port group, fix it on the vSwitch."
**Related:** Linux bridge, Open vSwitch (OVS), bridged, NAT and host-only mode, SR-IOV
**Plain:** It is a software version of the box that cables plug into, living inside a computer that runs virtual machines.
**Simple:** A dollhouse version of the office network: the virtual computers plug into it, and one real cable leads outside.

### bridged, NAT and host-only mode
**Meaning:** Common virtual machine network choices. Bridged puts the VM on the physical network as its own device, NAT lets it go out through the host's address, and host-only allows traffic just between host and VMs.
**Usage:** "Switch the VM to bridged so the others on the LAN can open your test server."
**Related:** virtual switch (vSwitch), Linux bridge, Docker bridge network
**Plain:** These settings decide who can see a virtual computer: the whole local network, only outgoing through your computer, or only your computer.
**Simple:** A flatmate with their own front door key and bell, one who shares yours, or one who never leaves the house.

### OpenFlow
**Meaning:** A protocol that lets a central controller install forwarding rules into switches, separating the decision about where traffic goes from the hardware that moves it. It was a founding technology of software-defined networking.
**Usage:** "The switch lost its controller, so no new OpenFlow rules are arriving."
**Related:** Open vSwitch (OVS), virtual switch (vSwitch), NFV (network functions virtualization)
**Plain:** It is a language a central program uses to tell network switches how to handle traffic.
**Simple:** Traffic lights that receive their timing from one control room instead of each deciding on its own.

### NFV (network functions virtualization)
**Meaning:** Running network jobs such as routing, firewalling and load balancing as software on standard servers instead of dedicated boxes. Telecom operators use it to add and scale functions without new hardware.
**Usage:** "The branch gets a virtual firewall through NFV, nobody has to ship an appliance."
**Related:** virtual switch (vSwitch), Open vSwitch (OVS), SmartNIC and DPU, cloud firewall
**Plain:** Devices such as routers and firewalls are replaced by programs running on ordinary computers.
**Simple:** A phone app replaced the separate alarm clock, camera and map. Here apps replace separate network boxes.

### cloud firewall
**Meaning:** A filtering service run by the cloud provider that controls traffic entering, leaving or crossing your cloud networks, managed centrally rather than on each server. Some also inspect domains and application traffic.
**Usage:** "The cloud firewall blocks outbound traffic by default, request the domain before you deploy."
**Related:** security group, network ACL (NACL), firewall rule, URL filtering
**Plain:** It is a guard for your rented network, run by the provider, that decides what traffic may pass.
**Simple:** Gate security for an entire business park, on top of the locks on each building.

### edge computing (network edge compute)
**Meaning:** Running code at locations close to users, such as a CDN's sites, instead of only in a central region. It shortens round trips for request handling, but the data the code needs may still be far away.
**Usage:** "Do the redirect at the edge, there's no reason to send it to the origin."
**Related:** content delivery network (CDN), point of presence (PoP), anycast load balancing, region and zone (network placement)
**Plain:** Small programs run near the people using them, so answers come back faster.
**Simple:** A coffee kiosk at the station serves commuters sooner than the roastery across town, if it has the beans in stock.

### content delivery network (CDN)
**Meaning:** A network of servers in many places that caches copies of content and serves each visitor from a nearby one. It lowers delay and load on the origin server and can absorb traffic peaks.
**Usage:** "Set long cache headers on the hashed assets and let the CDN serve them."
**Related:** point of presence (PoP), anycast load balancing, edge computing (network edge compute), origin IP exposure
**Plain:** A CDN keeps copies of a website's files around the world so each visitor gets them from somewhere close.
**Simple:** A bestseller is stocked in shops in every town, so nobody has to order it from the printer.

### point of presence (PoP)
**Meaning:** A physical location where a network or service provider has equipment that users or other networks connect to. A CDN's PoPs hold caches, and an internet provider's PoPs are where customer lines join its backbone.
**Usage:** "Users there are routed to a PoP two countries away, no wonder the site feels slow."
**Related:** content delivery network (CDN), anycast load balancing, edge computing (network edge compute)
**Plain:** A PoP is one of a provider's local sites, where you get onto its network.
**Simple:** A parcel company's local depot: your package joins the big delivery network there.

### Cloudflare proxy (orange cloud)
**Meaning:** A per-record DNS setting in Cloudflare that sends web traffic through Cloudflare's network, shown as an orange cloud. Lookups then return Cloudflare addresses, and caching, TLS and attack filtering happen before requests reach your server.
**Usage:** "Turn the orange cloud off for a minute and see whether the error comes from our server."
**Related:** content delivery network (CDN), origin IP exposure, DDoS mitigation service, DNS zone editor (DNS settings at the registrar)
**Plain:** With this switch on, visitors go through Cloudflare first, which protects your server and hides its address.
**Simple:** Mail goes to a reception service that screens it and forwards it, so senders never learn your home address.

### anycast load balancing
**Meaning:** Announcing the same IP address from many sites so internet routing carries each user to one that is near in network terms. If a site withdraws its announcement, traffic shifts to others.
**Usage:** "The resolver has one address worldwide, anycast takes care of which site answers."
**Related:** global server load balancing (GSLB), content delivery network (CDN), point of presence (PoP), DDoS mitigation service
**Plain:** Many places share one internet address, and the network sends each visitor to a close one.
**Simple:** One emergency number works everywhere, and your call lands at the nearest control room, as the phone network judges nearness.

### global server load balancing (GSLB)
**Meaning:** Distributing users across data centers or regions, usually by answering DNS queries with different addresses based on location, health and load. Cached DNS answers mean a failover is not instant.
**Usage:** "GSLB already points Europe to Frankfurt, but some clients still hold the old record."
**Related:** anycast load balancing, health check (load balancer probe), DNS cache, region and zone (network placement)
**Plain:** It sends each visitor to the most suitable data center in the world, and away from broken ones.
**Simple:** An airline's rebooking desk sends you to whichever airport is nearby and open today.

### health check (load balancer probe)
**Meaning:** A request or connection test that a load balancer sends to each backend at intervals. A server that fails several in a row stops receiving new traffic until it passes again.
**Usage:** "Don't let the probe hit the database, or one slow query takes every server out of rotation."
**Related:** target group, cloud load balancer (ALB, NLB), connection draining
**Plain:** The system that shares out visitors keeps asking each server whether it is still fine, and skips those that don't answer.
**Simple:** A supervisor knocks on each ticket window now and then, and closes the queue to any window where nobody answers.

### connection draining
**Meaning:** Taking a backend out of service gently: the load balancer sends it no new requests but lets running ones finish, up to a time limit, before it is removed or shut down.
**Usage:** "Raise the drain timeout, deploys are cutting off long uploads."
**Related:** cloud load balancer (ALB, NLB), health check (load balancer probe), graceful shutdown of connections, blue-green traffic switch
**Plain:** Before a server is switched off, it stops taking new visitors and finishes serving the ones it already has.
**Simple:** A shop locks the front door at closing time but still serves the customers already inside.

### blue-green traffic switch
**Meaning:** Moving users from the current environment (blue) to an identical new one (green) by changing where the load balancer, router or DNS points. Switching back is the quick way out if the new one misbehaves.
**Usage:** "Flip the listener to green, and keep blue running for an hour in case we need it."
**Related:** target group, cloud load balancer (ALB, NLB), connection draining, TTL lowering before migration
**Plain:** Two copies of a system run side by side, and visitors are redirected from the old one to the new one.
**Simple:** A theater builds the next set on a second stage and then simply turns the audience to face it.

### VRRP virtual IP (floating IP)
**Meaning:** An IP address shared by two or more routers or servers, held by whichever is currently master. With VRRP, the Virtual Router Redundancy Protocol, a backup takes it over when the master stops sending advertisements.
**Usage:** "Clients point at the virtual IP, so they didn't notice the primary rebooting."
**Related:** keepalived, elastic IP (reserved public IP), firewall high availability, ARP spoofing
**Plain:** One shared address belongs to whichever machine is on duty. If it fails, a standby machine takes the address over.
**Simple:** The on-call phone gets handed to the next technician, and everyone keeps dialing the same number.

### keepalived
**Meaning:** A Linux daemon that uses VRRP to move a virtual IP address between servers, often to make a pair of load balancers redundant. It can run check scripts and give up the address when a local service fails.
**Usage:** "keepalived moved the address, but only because the check script noticed the proxy had died."
**Related:** VRRP virtual IP (floating IP), health check (load balancer probe), firewall high availability
**Plain:** It is a background program that keeps a shared network address on a working server.
**Simple:** A stage manager who watches the lead actor and sends the understudy on the moment the lead can't continue.
