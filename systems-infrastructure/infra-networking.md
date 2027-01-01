# Infrastructure networking

DNS, load balancing and networks as operators use them.

### DNS for operators (DNS zone)
**Meaning:** Managing the zone, the set of records for a domain and its subdomains that you control, so names lead to your servers and mail. It is served by authoritative name servers that the domain is delegated to.
**Usage:** "Add the record in our zone, but first check which name servers the registrar actually points to."
**Related:** DNS record types (A, AAAA, CNAME, TXT, MX), name server, DNS TTL
**Plain:** DNS (Domain Name System) turns names into computer addresses. A zone is the part of that address book you look after.
**Simple:** You keep the phone list for your own company, and the national directory tells callers to ask you.

### DNS record types (A, AAAA, CNAME, TXT, MX)
**Meaning:** The kinds of entries in a zone: A maps a name to an IPv4 address, AAAA to IPv6, CNAME makes a name an alias of another, MX names mail servers and TXT holds text such as verification codes.
**Usage:** "The host wants a CNAME for www and a TXT record to prove we own the domain."
**Related:** DNS for operators (DNS zone), apex domain (root domain, ALIAS record), DNS TTL
**Plain:** Different kinds of entries in the internet's address book, each answering a different question about a name.
**Simple:** A contact card has separate fields for street address, mail address, nickname and notes.

### DNS propagation
**Meaning:** The delay before a DNS change is seen everywhere, mainly because resolvers keep old answers, including "does not exist" replies, until their TTL runs out. Nothing is actively pushed out to them.
**Usage:** "The record is right on the authoritative server, the rest is just propagation and cached answers."
**Related:** DNS TTL, DNS for operators (DNS zone), resolver cache
**Plain:** After you change an address entry, some people still get the old one for a while.
**Simple:** Friends who saved your old number keep dialing it until they check your contact details again.

### DNS TTL
**Meaning:** Time to live: the number of seconds a resolver may cache a record. Operators lower it ahead of a migration so the switch takes effect quickly, then raise it again to reduce lookups.
**Usage:** "Drop the TTL to 300 a day before the cutover, not five minutes before."
**Related:** DNS propagation, DNS record types (A, AAAA, CNAME, TXT, MX), cutover
**Plain:** An expiry timer on an address answer. Until it runs out, computers reuse the answer without asking again.
**Simple:** A best-before date on milk: you only buy fresh once the date on your carton has passed.

### it's always DNS
**Meaning:** A running joke among operators that a baffling outage usually turns out to be name resolution: a wrong record, a stale cache or an unreachable resolver. It is also a reminder to check DNS early.
**Usage:** "Half the services time out and the rest are fine? It's always DNS."
**Related:** DNS propagation, DNS TTL, split-horizon DNS (internal DNS)
**Plain:** A joke meaning the system that looks up computer names is very often behind mysterious breakdowns.
**Simple:** Like blaming the batteries first when a remote stops working, because so often it really is them.

### custom domain setup
**Meaning:** Connecting a domain you own to a hosting platform: adding it in the platform, creating the requested DNS records at your DNS provider and waiting for verification and a TLS certificate.
**Usage:** "The custom domain is stuck on pending because the CNAME still points at the old host."
**Related:** DNS record types (A, AAAA, CNAME, TXT, MX), apex domain (root domain, ALIAS record), TLS certificate (SSL certificate)
**Plain:** Making your own web address lead to the site that another company hosts for you.
**Simple:** Telling the post office to deliver mail for your business name to the unit you rent.

### apex domain (root domain, ALIAS record)
**Meaning:** The bare domain such as example.com, without a subdomain. Standard DNS forbids a CNAME there, so providers offer ALIAS, ANAME or CNAME flattening to point it at a hostname.
**Usage:** "The platform only gives us a hostname, so the apex needs an ALIAS record."
**Related:** DNS record types (A, AAAA, CNAME, TXT, MX), custom domain setup, DNS for operators (DNS zone)
**Plain:** The plain web address with nothing in front, like example.com. It has special rules about where it can point.
**Simple:** A building's main entrance can't simply carry a "see next door" sign the way a side door can.

### wildcard DNS record
**Meaning:** A record for a name like *.example.com that answers for any subdomain without its own entry, handy for per-customer or preview addresses. An explicit record takes precedence.
**Usage:** "Point the wildcard at the ingress and every preview branch gets a working hostname."
**Related:** wildcard certificate, DNS record types (A, AAAA, CNAME, TXT, MX), preview environment
**Plain:** One entry that covers every name in front of your domain that you haven't listed separately.
**Simple:** A sorting rule: any letter to this building without a named mailbox goes to reception.

### split-horizon DNS (internal DNS)
**Meaning:** Returning different answers for the same name depending on who asks, typically a private address inside the company network or VPN and a public one outside.
**Usage:** "It resolves to the public IP on your laptop because you're not using internal DNS."
**Related:** DNS for operators (DNS zone), VPN for server access (WireGuard, Tailscale), internal CA (private PKI)
**Plain:** The same name leads to one place for insiders and another for the public.
**Simple:** Staff asking for "reception" get the internal extension, while outside callers get the main phone number.

### load balancer
**Meaning:** A component that spreads incoming connections or requests across several servers, stops sending to unhealthy ones and gives clients one stable address. It can be hardware, software or a cloud service.
**Usage:** "Take that node out of the load balancer before you patch it."
**Related:** load balancer health check, reverse proxy, round robin and least connections
**Plain:** A traffic director that shares visitors among several servers so no single one is swamped.
**Simple:** One queue at a bank feeding several counters, skipping any counter that is closed.

### layer 4 and layer 7 load balancing
**Meaning:** Layer 4 balancing forwards TCP or UDP connections based on addresses and ports. Layer 7 balancing reads the application protocol, usually HTTP, so it can route by path, host or header.
**Usage:** "We need layer 7 if /api has to go to a different pool than the rest."
**Related:** load balancer, reverse proxy, TLS termination, PROXY protocol
**Plain:** One kind passes connections along without reading them. The other looks at what is asked for and decides where to send it.
**Simple:** One mail sorter reads only the address on the envelope, another opens it and hands it to the right department.

### round robin and least connections
**Meaning:** Two ways a load balancer picks a backend. Round robin takes the servers in turn, while least connections picks the one currently handling the fewest, which suits requests of very uneven length.
**Usage:** "Switch to least connections, the long uploads keep piling up on one server."
**Related:** load balancer, sticky sessions (session persistence), Nginx upstream (proxy_pass)
**Plain:** Either give each server a turn in order, or give the next job to whoever is least busy.
**Simple:** Dealing cards one to each player, versus handing the next task to the colleague with the emptiest desk.

### sticky sessions (session persistence)
**Meaning:** A load balancer setting that keeps sending the same client to the same server, often with a cookie, because session data lives in that server's memory. It can unbalance load and loses sessions if the server dies.
**Usage:** "We only need sticky sessions until the sessions move into Redis."
**Related:** load balancer, round robin and least connections, stateless service
**Plain:** A returning visitor is sent back to the same server that remembers them.
**Simple:** Going back to the same hairdresser because they remember how you like it, even if another chair is free.

### load balancer health check
**Meaning:** A periodic probe, such as a TCP connection or an HTTP request to a status path, that decides whether a backend receives traffic. Failed servers are removed and added back once they pass again.
**Usage:** "All targets are unhealthy because the health check expects 200 and gets a redirect."
**Related:** load balancer, 503 Service Unavailable, liveness probe, graceful shutdown
**Plain:** The traffic director keeps asking each server whether it is all right and skips those that don't answer properly.
**Simple:** A coach checks before each shift change who is fit to play and benches the injured.

### reverse proxy
**Meaning:** A server in front of your applications that accepts client requests and passes them on, often handling TLS, routing by host or path, compression and access rules. Clients only see the proxy.
**Usage:** "The app listens on localhost only, the reverse proxy is what faces the internet."
**Related:** load balancer, TLS termination, X-Forwarded-For (client IP behind a proxy), Nginx upstream (proxy_pass)
**Plain:** A front desk that receives all visitors and passes them to the right program behind it.
**Simple:** A receptionist takes every visitor's request and fetches the right colleague, so visitors never wander the offices.

### HAProxy
**Meaning:** An open-source load balancer and proxy for TCP and HTTP known for high performance, detailed health checks and statistics. It is configured with frontends that accept traffic and backends that serve it.
**Usage:** "The HAProxy stats page shows two backend servers marked down."
**Related:** load balancer, layer 4 and layer 7 load balancing, keepalived (VRRP, floating IP)
**Plain:** A widely used free program that spreads visitors across several servers.
**Simple:** A stadium steward who directs the crowd to whichever gates are open and not too full.

### Traefik
**Meaning:** A reverse proxy and load balancer that builds its routes automatically from providers such as Docker labels or Kubernetes resources, and can obtain certificates by itself.
**Usage:** "Add the Traefik labels to the service and it shows up at that hostname."
**Related:** reverse proxy, Caddy, Let's Encrypt (Certbot, ACME), Ingress
**Plain:** A front door program that notices new services on its own and starts sending visitors to them.
**Simple:** A building directory that updates itself the moment a new tenant puts up a nameplate.

### Caddy
**Meaning:** An open-source web server and reverse proxy that obtains and renews TLS certificates automatically for the site names in its configuration, usually written in a short file called the Caddyfile.
**Usage:** "Two lines in the Caddyfile and the site had HTTPS."
**Related:** reverse proxy, Let's Encrypt (Certbot, ACME), Traefik
**Plain:** A program that serves websites and sets up their encryption (HTTPS) without extra work from you.
**Simple:** A car that turns its headlights on by itself when it gets dark.

### Nginx upstream (proxy_pass)
**Meaning:** An upstream block names a group of backend servers, and proxy_pass forwards matching requests to it or to a single address. A trailing path in proxy_pass changes how the request URI is rewritten.
**Usage:** "Add the third app server to the upstream block and reload nginx."
**Related:** reverse proxy, nginx reload (nginx -t), 502 Bad Gateway, round robin and least connections
**Plain:** The settings that tell the web server which programs behind it should receive the requests.
**Simple:** A call forwarding list: calls to this extension ring one of these three colleagues.

### nginx reload (nginx -t)
**Meaning:** nginx -t tests the configuration, and nginx -s reload applies it by starting new worker processes while old ones finish their open requests. A broken configuration leaves the old one running.
**Usage:** "Always run nginx -t before the reload, I've seen a missing semicolon block a deploy."
**Related:** configuration file (/etc config), graceful shutdown, Nginx upstream (proxy_pass)
**Plain:** Check the settings for mistakes first, then switch to them without cutting off current visitors.
**Simple:** A shift change where the new crew starts serving while the old crew finishes the customers they already have.

### 502 Bad Gateway
**Meaning:** An HTTP error from a proxy or load balancer that got no valid response from the server behind it, often because the app crashed, listens on another port or closed the connection early.
**Usage:** "Nginx is throwing 502, check whether the app process is even running."
**Related:** reverse proxy, 504 Gateway Timeout, 503 Service Unavailable, connection refused
**Plain:** The front server reached behind to get your page and got nothing usable back.
**Simple:** The waiter goes to the kitchen with your order and finds nobody there to take it.

### 503 Service Unavailable
**Meaning:** An HTTP status meaning the request cannot be handled right now, commonly because a load balancer has no healthy backend, or a service is overloaded or in maintenance. A Retry-After header may say when to return.
**Usage:** "We get 503 because every pod is failing its readiness check."
**Related:** load balancer health check, 502 Bad Gateway, rate limiting
**Plain:** The site is there but can't help you at the moment. Try again later.
**Simple:** A shop sign saying "closed for a short while" because no staff are available at the counter.

### 504 Gateway Timeout
**Meaning:** An HTTP error from a proxy that gave up waiting for the server behind it. The backend may still be working, so look for slow queries, stuck dependencies or a proxy timeout set too low.
**Usage:** "The export hits a 504 after a minute, make it a background job instead of raising the timeout."
**Related:** 502 Bad Gateway, reverse proxy, context deadline exceeded, connection timed out
**Plain:** The front server waited too long for an answer from behind and stopped waiting.
**Simple:** You hang up after being on hold too long, though someone may still be looking into your question.

### X-Forwarded-For (client IP behind a proxy)
**Meaning:** A request header where proxies record the client address they received the request from, appended as a list. Only entries added by proxies you trust are reliable, since clients can send their own.
**Usage:** "The logs only show the load balancer's IP, read X-Forwarded-For from our trusted proxy."
**Related:** reverse proxy, PROXY protocol, IP allowlist, rate limiting
**Plain:** A note attached to a request saying where it originally came from, since the server only sees the middleman.
**Simple:** A forwarded letter with the original sender written on it. Anyone can scribble a fake line, so check who added it.

### PROXY protocol
**Meaning:** A small header, defined by HAProxy, that a proxy sends at the start of a TCP connection to pass on the original client address and port. Both ends must be configured for it.
**Usage:** "Enable PROXY protocol on both sides, or nginx will choke on that first line."
**Related:** layer 4 and layer 7 load balancing, X-Forwarded-For (client IP behind a proxy), HAProxy
**Plain:** A way for the middleman to tell the server who is really calling, even for traffic it does not read.
**Simple:** A switchboard operator announces "call from Berlin" before connecting you.

### TLS certificate (SSL certificate)
**Meaning:** A file binding a public key to one or more domain names, signed by a certificate authority. Servers present it to enable HTTPS, and operators have to install it with its private key and renew it before expiry.
**Usage:** "The site went down at midnight because the TLS certificate expired."
**Related:** certificate chain (intermediate certificate missing), Let's Encrypt (Certbot, ACME), TLS termination, private key
**Plain:** A digital ID card that proves a website is who it says and lets the connection be encrypted. It expires.
**Simple:** A passport: issued by a trusted office, shows who you are, and is useless after its expiry date.

### TLS termination
**Meaning:** Ending the encrypted TLS connection at a load balancer or reverse proxy, which then passes the request to backends in plain text or over a new encrypted connection. It centralizes certificate handling.
**Usage:** "We terminate TLS at the load balancer, so the app sees plain HTTP and needs the forwarded proto header."
**Related:** reverse proxy, TLS certificate (SSL certificate), layer 4 and layer 7 load balancing
**Plain:** The front server unlocks the encrypted messages, so the programs behind don't each have to.
**Simple:** A mail room opens the sealed envelopes and walks the letters to the right desks.

### Let's Encrypt (Certbot, ACME)
**Meaning:** A free certificate authority that issues short-lived TLS certificates through the ACME protocol after proving control of the domain. Clients such as Certbot request and renew them automatically.
**Usage:** "Certbot renewal failed because port 80 was closed for the HTTP challenge."
**Related:** TLS certificate (SSL certificate), wildcard certificate, ACME challenge, Caddy
**Plain:** A free service that gives websites the certificate needed for HTTPS and lets a program renew it on its own.
**Simple:** A library card that renews automatically, as long as you can still prove you live at that address.

### wildcard certificate
**Meaning:** A certificate for a name like *.example.com that covers every subdomain one level deep, but not the bare domain unless listed. Let's Encrypt requires a DNS challenge to issue one.
**Usage:** "The wildcard cert doesn't cover api.eu.example.com, that's two levels down."
**Related:** TLS certificate (SSL certificate), wildcard DNS record, Let's Encrypt (Certbot, ACME)
**Plain:** One certificate that works for all the names directly in front of your domain.
**Simple:** A family ticket that covers all your children, but not your grandchildren.

### certificate chain (intermediate certificate missing)
**Meaning:** The path from a server certificate through intermediate certificates to a trusted root. Servers must send the intermediates, and if one is missing some clients fail while browsers that cached or fetch it still work.
**Usage:** "It works in my browser but curl fails, the server isn't sending the intermediate."
**Related:** TLS certificate (SSL certificate), internal CA (private PKI), root certificate
**Plain:** A chain of vouching from your website up to an authority computers already trust. A missing link breaks it.
**Simple:** A friend of a friend can introduce you, unless the middle person is absent and nobody can connect the two.

### self-signed certificate
**Meaning:** A certificate signed with its own key instead of by a trusted authority. It encrypts traffic but clients cannot verify the identity unless they are given it in advance, so they warn or refuse.
**Usage:** "Don't turn off verification for the self-signed cert, add it to the trust store."
**Related:** internal CA (private PKI), certificate chain (intermediate certificate missing), TLS certificate (SSL certificate)
**Plain:** A certificate a server made for itself. Nobody else vouches for it.
**Simple:** A homemade ID badge: your colleagues may know you, but a stranger has no reason to believe it.

### internal CA (private PKI)
**Meaning:** A certificate authority an organization runs to issue certificates for internal services and devices. Every client must trust its root, and the root key has to be tightly protected and its expiry tracked.
**Usage:** "The new container image needs our internal CA root, or every internal call fails verification."
**Related:** self-signed certificate, certificate chain (intermediate certificate missing), mutual TLS
**Plain:** A company's own office for issuing digital ID cards to its machines. PKI means public key infrastructure.
**Simple:** Company staff badges: accepted at every door inside the firm, meaningless at the airport.

### port (network port)
**Meaning:** A number from 0 to 65535 that, with an IP address and protocol, identifies which service a connection is for. Operators open, publish and firewall ports, and only one process normally listens on a given one.
**Usage:** "The app won't start because something else is already listening on port 8080."
**Related:** localhost and 0.0.0.0 (bind address), inbound and outbound rules, connection refused
**Plain:** A numbered door on a computer. Each service waits behind its own number.
**Simple:** An apartment block has one street address, and the flat number says which resident you mean.

### localhost and 0.0.0.0 (bind address)
**Meaning:** The address a server listens on. Bound to localhost (127.0.0.1) it accepts connections only from the same machine or container, while 0.0.0.0 means all IPv4 interfaces.
**Usage:** "It works with curl on the box but not from outside, you bound it to 127.0.0.1."
**Related:** port (network port), connection refused, inbound and outbound rules, localhost in a container
**Plain:** A program can be set to answer only callers on its own computer, or anyone who can reach that computer.
**Simple:** An intercom that only works inside your flat, versus a doorbell anyone on the street can ring.

### connection refused
**Meaning:** An error meaning the connection attempt was actively rejected, usually because nothing is listening on that address and port, or a firewall is set to reject. The host or something on the path answered.
**Usage:** "Connection refused means the box is up, the service just isn't listening."
**Related:** connection timed out, localhost and 0.0.0.0 (bind address), port (network port)
**Plain:** You reached the computer, but the door you knocked on was shut with a clear "no".
**Simple:** You call a company's extension and immediately hear that nobody uses that number.

### connection timed out
**Meaning:** An error where a connection attempt gets no answer within the time limit. Common causes are a firewall silently dropping packets, a wrong address, a routing problem or a host that is down.
**Usage:** "It's timing out, not refusing, so look at the security group first."
**Related:** connection refused, inbound and outbound rules, context deadline exceeded, MTU problem (fragmentation)
**Plain:** You called and nothing came back at all, so your computer gave up waiting.
**Simple:** You ring a doorbell and hear nothing. Maybe nobody is home, maybe the wire is cut.

### connection reset by peer
**Meaning:** An error meaning the other end, or a device in between, abruptly closed an established connection with a TCP reset, for example after a crash, an idle timeout or a protocol mismatch.
**Usage:** "The reset only happens on idle connections, probably the firewall dropping them after a while."
**Related:** connection refused, connection timed out, TIME_WAIT, keepalive
**Plain:** The conversation was cut off suddenly by the other side instead of ending politely.
**Simple:** The person on the phone hangs up mid-sentence without saying goodbye.

### inbound and outbound rules
**Meaning:** Firewall or security group rules for traffic entering a server and leaving it. Stateful firewalls let replies to an allowed connection through, and stateless ones need rules for both directions.
**Usage:** "Inbound is fine, but the outbound rules block the server from reaching the package mirror."
**Related:** IP allowlist, port (network port), connection timed out, security group
**Plain:** Two lists: who may come in to your server, and where your server may go.
**Simple:** A building has one list for which visitors are admitted and another for what staff may take out.

### service discovery
**Meaning:** How services find the current addresses of the others they call, when instances come and go. It uses a registry, DNS names or the orchestrator's own service objects, usually combined with health checks.
**Usage:** "Don't hardcode pod IPs, that's what service discovery is for."
**Related:** Consul (Consul KV), container DNS (embedded DNS server), load balancer health check
**Plain:** An automatic way for programs to look up where other programs are right now.
**Simple:** A live staff directory that shows which desk each colleague is using today.

### east-west and north-south traffic
**Meaning:** North-south traffic crosses the boundary of a data center or cluster, such as users calling an API. East-west traffic flows between services inside it and often needs its own security and capacity planning.
**Usage:** "The gateway handles north-south, the mesh takes care of east-west."
**Related:** service mesh, network policy, load balancer
**Plain:** Some traffic comes in from and goes out to the outside world, and some only moves between your own servers.
**Simple:** Customers entering and leaving a shop, versus staff carrying goods between the back rooms.

### VPN for server access (WireGuard, Tailscale)
**Meaning:** A private encrypted network used to reach servers without exposing SSH or admin panels to the internet. WireGuard is the protocol and software, and Tailscale is a service that builds a mesh VPN on it.
**Usage:** "SSH is only open on the Tailscale interface, connect to the VPN first."
**Related:** zero trust network access, bastion host, split-horizon DNS (internal DNS)
**Plain:** A private tunnel through the internet to your servers, so their management doors stay hidden from everyone else.
**Simple:** A staff-only underground passage into a building whose back door can't be seen from the street.

### zero trust network access
**Meaning:** Granting access to each application based on the user's identity, device state and policy at request time, instead of trusting anyone already inside the network or on the VPN.
**Usage:** "Being on the office Wi-Fi gets you nothing now, the access proxy checks your identity and device."
**Related:** identity-aware proxy, single sign-on, least privilege, VPN for server access (WireGuard, Tailscale)
**Plain:** Nobody is trusted just because of where they are. Every visit is checked.
**Simple:** A building where every room asks for your badge, not only the front door.

### Cloudflare Tunnel (ngrok)
**Meaning:** A way to publish a local service without opening inbound ports: an agent makes an outgoing connection to the provider, which relays public requests back through it. ngrok offers a similar service.
**Usage:** "Spin up a tunnel so the webhook can reach your laptop."
**Related:** reverse proxy, webhook, inbound and outbound rules
**Plain:** Your computer calls out to a middleman, who then passes visitors to you through that open line.
**Simple:** You ring a friend first and keep the line open, so they can relay messages without knowing your number.

### WAF (web application firewall)
**Meaning:** A filter in front of a web application that inspects HTTP requests and blocks or logs those matching attack patterns or custom rules. It reduces risk but does not fix vulnerable code, and false positives need tuning.
**Usage:** "The WAF is blocking the editor's save request, check which rule fired."
**Related:** reverse proxy, DDoS protection, rate limiting, OWASP Top 10
**Plain:** A guard that reads web requests and turns away the ones that look harmful.
**Simple:** Airport baggage screening: it catches many dangerous items, and now and then flags a harmless one.

### DDoS protection
**Meaning:** Measures that absorb or filter floods of traffic from many sources before they exhaust your links or servers, such as large provider networks, scrubbing, caching and rate limits. DDoS means distributed denial of service.
**Usage:** "Keep the origin IP private, or the DDoS protection can be bypassed."
**Related:** WAF (web application firewall), rate limiting, CDN, anycast
**Plain:** Defenses against huge waves of fake visitors meant to knock a site offline.
**Simple:** Flood barriers spread along a wide riverbank hold back what would swamp a single doorstep.

### bandwidth
**Meaning:** The maximum rate at which a link can carry data, usually in bits per second. Operators also watch how much is used and what providers bill for outgoing traffic.
**Usage:** "The backup job is eating all the bandwidth, throttle it or move it to the night."
**Related:** latency, throughput, egress cost, NIC bonding (link aggregation, LACP)
**Plain:** How much data a connection can move each second.
**Simple:** The width of a water pipe: a wider one delivers more at once, but doesn't shorten the pipe.

### MTU problem (fragmentation)
**Meaning:** A fault where packets larger than a link's maximum transmission unit are dropped and the sender never learns to shrink them, often across VPNs or overlays. Small requests work while large transfers hang.
**Usage:** "SSH connects but freezes on big output, smells like an MTU problem on the tunnel."
**Related:** overlay network (Swarm network), VPN for server access (WireGuard, Tailscale), connection timed out, path MTU discovery
**Plain:** Some chunks of data are too big for part of the route and silently get lost, while small ones pass.
**Simple:** Letters go through the mail slot fine, but thick parcels don't fit and nobody tells the sender.

### keepalived (VRRP, floating IP)
**Meaning:** Linux software that uses the Virtual Router Redundancy Protocol (VRRP) to hold a floating IP address on one of several machines, moving it to another when the active one or a checked service fails.
**Usage:** "keepalived moved the floating IP to the second HAProxy before anyone noticed."
**Related:** HAProxy, failover, high availability, split brain
**Plain:** One shared address that automatically jumps to a healthy machine when the current one breaks.
**Simple:** The on-call phone number stays the same, and whoever is on duty carries the phone.

### conntrack table full
**Meaning:** The Linux connection tracking table, used by firewalls and NAT, has reached its limit, so new connections are dropped and the kernel logs "table full, dropping packet". Raise the limit or reduce connection churn.
**Usage:** "Random timeouts under load, and dmesg says nf_conntrack table full."
**Related:** iptables, NAT, ephemeral port exhaustion, TIME_WAIT
**Plain:** The system's notebook of open connections is full, so it turns new ones away.
**Simple:** A coat check with no free hangers: people already inside are fine, newcomers are refused.

### ephemeral port exhaustion
**Meaning:** Running out of temporary local ports for outgoing connections to the same destination, often from opening a new connection per request. New connections fail until ports are freed, so reuse connections.
**Usage:** "The proxy can't open new connections to the backend, we're exhausting ephemeral ports, turn on keepalive."
**Related:** TIME_WAIT, connection pooling, port (network port), NAT
**Plain:** Each outgoing call needs a temporary number, and they have all been used up.
**Simple:** A cloakroom that hands out numbered tickets and has none left until some come back.

### SO_REUSEPORT and listen backlog
**Meaning:** Two settings for busy servers. SO_REUSEPORT lets several sockets listen on one port so the kernel spreads new connections among them. The backlog limits how many pending connections can wait to be accepted.
**Usage:** "Connections are dropped during spikes, raise the backlog and somaxconn together."
**Related:** port (network port), somaxconn, SYN queue, load balancer
**Plain:** One setting lets several workers share the same door, the other sets how long the waiting line may get.
**Simple:** A ticket hall with several windows behind one entrance, and a waiting area that only holds so many.

### TIME_WAIT
**Meaning:** The TCP state the side that closes a connection first stays in for a while, so stray packets cannot disturb a new connection. Many of them are normal on busy clients and proxies but can use up ports.
**Usage:** "Thousands of sockets in TIME_WAIT, reuse connections instead of tweaking kernel settings."
**Related:** ephemeral port exhaustion, connection pooling, connection reset by peer
**Plain:** A short cooling-off period after a connection ends, before its number is used again the same way.
**Simple:** A restaurant keeps a just-vacated table empty for a moment in case someone comes back for their keys.

### IPv6 in infrastructure (dual stack)
**Meaning:** Running servers and networks with both IPv4 and IPv6 at once. It means separate addresses, firewall rules, DNS AAAA records and monitoring for each, and forgetting one side leaves gaps.
**Usage:** "The firewall only covers IPv4, but the host is dual stack, so IPv6 is wide open."
**Related:** DNS record types (A, AAAA, CNAME, TXT, MX), inbound and outbound rules, NAT
**Plain:** Machines understand both the old and the new kind of internet address, and both need looking after.
**Simple:** A house with a front and a back door: locking only one leaves the other open.

### IP allowlist
**Meaning:** A rule that accepts connections only from listed addresses or ranges. It narrows exposure but is brittle when addresses change and does not prove who the person is.
**Usage:** "The CI runner got a new IP and now the database allowlist rejects it."
**Related:** inbound and outbound rules, zero trust network access, X-Forwarded-For (client IP behind a proxy)
**Plain:** A guest list of network addresses. Everyone not on it is turned away.
**Simple:** A gate that opens only for known license plates, whoever happens to be driving.
