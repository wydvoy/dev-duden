### A Record
**Meaning:** Address record mapping a domain name to an IPv4 address, the most common DNS record type.
**Usage:** "The A record points www.example.com to 192.0.2.1."
**Related:** AAAA, CNAME, MX, NS
**Plain:** An entry in the internet's name directory (DNS) linking a website name to its numeric address in the older format (IPv4). It's the most common entry type.
**Simple:** A phone contact saves "Pizza Place" with its number. You tap the name and the phone dials the digits.

### AAAA Record
**Meaning:** IPv6 address record mapping a domain name to a 128-bit IPv6 address.
**Usage:** "The AAAA record returns the IPv6 address for the service."
**Related:** A, IPv6, DNS64, glue record
**Plain:** An entry in the internet's name directory (DNS) linking a website name to its address in the newer, much longer format (IPv6).
**Simple:** Your contact card for a friend lists a long new number alongside the old one. Tapping the name can reach either.

### CNAME Record
**Meaning:** Canonical name record aliasing one domain name to another, creating an alternate name.
**Usage:** "blog.example.com is a CNAME to the CDN's domain."
**Related:** A record, alias, canonical name, DNAME
**Plain:** An entry in the internet's name directory (DNS) saying one name is just another name for a different one. Looking up the alias leads to the real name's address.
**Simple:** Your contacts list "Mom" as "see Jane Smith". Tapping "Mom" opens Jane Smith's number.

### MX Record
**Meaning:** Mail Exchanger record directing email to a mail server with priority weighting.
**Usage:** "The MX record has priority 10 for mail.example.com."
**Related:** SMTP, mail routing, preference, DNS
**Plain:** An entry in the internet's name directory (DNS) naming which server receives email for a domain. Each entry has a priority number, so senders try the preferred server first.
**Simple:** A company says "mail to the front desk; if closed, use the back office". Letters go to the front desk first.

### TXT Record
**Meaning:** Text record originally for human-readable notes, now used for SPF, DKIM, and verification.
**Usage:** "The TXT record contains the v=spf1 include for our domain."
**Related:** SPF, DKIM, verification, DMARC
**Plain:** An entry in the internet's name directory (DNS) that holds free text. Once used for notes, it now mostly proves who owns a domain and which servers may send its email.
**Simple:** A shop tapes a note to its door: "Our only delivery van is blue." Anyone can check before trusting a delivery.

### NS Record
**Meaning:** Name Server record delegating a zone to authoritative name servers.
**Usage:** "The NS record delegates example.com to ns1.provider.net."
**Related:** Delegation, authoritative, zone cut
**Plain:** An entry in the internet's name directory (DNS) saying which servers hold the official records for a domain. Lookups are handed to those servers.
**Simple:** A mall map says "for Store 12's hours, ask their own front desk". You go there for the real answer.

### SRV Record
**Meaning:** Service locator record specifying the hostname and port for specific services.
**Usage:** "_sip._tcp.example.com SRV 10 60 5060 pbx.example.com."
**Related:** Weight, priority, port, service discovery
**Plain:** An entry in the internet's name directory (DNS) saying which machine and which numbered door (port) offer a particular service, like calling or chat, for a domain.
**Simple:** A building directory says "Dentist: third floor, room 305". You know the floor and the exact door.

### DNS Resolver
**Meaning:** Server that resolves domain names by querying other nameservers on behalf of clients.
**Usage:** "Google's DNS resolver at 8.8.8.8 answers queries quickly."
**Related:** Recursive, authoritative, forwarder, uncached
**Plain:** A DNS resolver is a server that finds website addresses by asking other servers for help. It does this for devices that need to connect to the internet.
**Simple:** When you type a website's name, the resolver asks other servers until it finds the correct address for your device to use.

### Authoritative Server
**Meaning:** Nameserver holding the original zone data for a domain, answering with certainty.
**Usage:** "Our production NS1 is the authoritative server for example.com."
**Related:** Primary, secondary, zone transfer, priming query
**Plain:** A name server that holds the original records for a domain. Its answers come straight from the source, unlike servers that pass along saved copies.
**Simple:** Ask the school office for your class schedule, not a classmate's old photo of it. The office has the official version.

### TTL (Time to Live)
**Meaning:** Header field in DNS responses specifying how long a resolver should cache the record.
**Usage:** "The TTL of 300 seconds means frequent lookups for this record."
**Related:** Caching, expire, resolver cache, negative TTL
**Plain:** A number in a name-lookup (DNS) answer saying how long other servers may keep a saved copy before asking again. Short values mean changes spread faster but lookups happen more often.
**Simple:** A milk carton says "use within five days". After that, you buy a fresh one instead of trusting the old carton.

### DNSSEC
**Meaning:** DNS Security Extensions providing origin authentication and data integrity via digital signatures.
**Usage:** "Enable DNSSEC to prevent cache poisoning and spoofing."
**Related:** RRSIG, NSEC, validation, chain of trust
**Plain:** Extensions to the internet's name directory (DNS) that add digital signatures to answers. A resolver can check that an answer came from the real owner and wasn't changed.
**Simple:** A letter arrives with a wax seal only the sender owns. If the seal is broken or wrong, you know not to trust it.

### DoH (DNS over HTTPS)
**Meaning:** Transport of DNS queries over HTTPS to prevent eavesdropping and censorship.
**Usage:** "Configure the client to use Cloudflare's DoH at https://1.1.1.1/dns-query."
**Related:** DoT, encrypted DNS, privacy, resolvers
**Plain:** Sending name lookups (DNS) inside the same encrypted connection websites use (HTTPS). Others on the network can't easily read or tamper with which sites you look up.
**Simple:** You ask a librarian for a book's shelf number by sealed note, not out loud. People nearby can't hear what you wanted.

### DoT (DNS over TLS)
**Meaning:** Transport of DNS queries over TLS to encrypt the protocol transaction.
**Usage:** "The Unbound setup uses DoT on port 853 for privacy."
**Related:** DoH, TLS, port 853, encrypted DNS
**Plain:** Sending name lookups (DNS) through a dedicated encrypted connection (TLS), so others on the network can't read or change them.
**Simple:** You call the directory hotline on a private scrambled line. Anyone tapping in hears only noise.

### Zone Transfer
**Meaning:** Replication of the full zone file from primary to secondary nameservers.
**Usage:** "The AXFR zone transfer moved the updated records to ns2."
**Related:** AXFR, AXFR-Push, secondary, primary
**Plain:** Copying a domain's complete set of name records from the main name server to backup servers, so they all give the same answers.
**Simple:** The head office sends the full updated staff phone list to each branch, so every branch answers calls the same way.

### DNS Amplification
**Meaning:** DDoS attack sending small queries with spoofed source IPs to generate large responses.
**Usage:** "The attacker used DNS amplification with a 50x amplification factor."
**Related:** NXDOMAIN, UDP, botnet, reflection
**Plain:** An attack sending small name-lookup questions with the victim faked as sender. The servers' much larger answers all go to the victim, flooding its connection.
**Simple:** A prankster sends postcards asking for encyclopedias, signed with your address. Heavy books pile up at your door.

### DNS Tunneling
**Meaning:** Exfiltrating data by encoding it within DNS queries or responses.
**Usage:** "The malware used DNS tunneling to bypass the firewall."
**Related:** TXT encoding, base64, out-of-band channel, port 53
**Plain:** Hiding data inside name-lookup (DNS) questions or answers so it can slip out of a network that blocks other traffic but still allows lookups.
**Simple:** A prisoner hides a message in the letters of an ordinary grocery list. The guards check the list and wave it through.

### DNS over QUIC (DoQ)
**Meaning:** Transport of DNS queries over QUIC protocol, providing encrypted and transport-efficient resolution.
**Usage:** "The latest DNS client config enables DoQ: reduced latency and UDP transport."
**Related:** QUIC, transport, DoH, DoT
**Plain:** Sending name lookups (DNS) over QUIC, a newer fast connection method with encryption built in, so lookups stay private and can get answers quickly.
**Simple:** You pass sealed notes through a speedy pneumatic tube. Nobody can peek, and answers come back quickly.

### DNS over DTLS
**Meaning:** A way to send DNS queries and responses inside DTLS, a form of TLS encryption for datagram transports such as UDP, to protect them from eavesdropping. It is defined as an experimental protocol in RFC 8094 and uses port 853.
**Usage:** "DNS over DTLS is only experimental, so we ship DNS over TLS for the resolver."
**Related:** DoT (DNS over TLS), DNS over QUIC (DoQ), DTLS
**Plain:** A device locks (encrypts) its website name lookups while sending them as separate small messages, so others on the network cannot read them.
**Simple:** You ask for an address on postcards, each sealed in its own locked sleeve that only the helper at the desk can open.

### Negative Caching
**Meaning:** Caching of negative responses (e.g., NXDOMAIN) based on a minimum TTL, preventing repeated queries for non-existent names.
**Usage:** "The resolver caches the NXDOMAIN response for the minimum TTL: avoids re-querying."
**Related:** Caching, NXDOMAIN, authoritative, resolution
**Plain:** A lookup server remembers for a while that a name doesn't exist. During that time it answers "no such name" itself instead of asking again.
**Simple:** You check a shop for a sold-out toy. For the next day you just remember "they don't have it" instead of driving back.

### ANY Query
**Meaning:** Query requesting all available record types for a domain, often used for debugging or reconnaissance.
**Usage:** "The security team sent an ANY query: enumerate all records for the domain."
**Related:** ALL, query type, enumeration, DNS info
**Plain:** A name lookup (DNS) asking a server for every type of record it has for a domain at once. People use it for troubleshooting or to survey a domain.
**Simple:** Instead of asking a shop for just its phone number, you ask for every detail they have: hours, address, email, everything.

### AXFR (Full Zone Transfer)
**Meaning:** Type of zone transfer that replicates the entire zone file from primary to secondary server.
**Usage:** "The secondary uses AXFR to sync its copy of the zone: incremental is IXFR."
**Related:** IXFR, primary, secondary, replication
**Plain:** A way of copying name records where the backup server receives the whole list of a domain's records, not just the parts that changed.
**Simple:** The branch office gets the complete staff phone book reprinted, even if only one number changed.

### IXFR (Incremental Zone Transfer)
**Meaning:** Zone transfer that only sends changed resource records since the last transfer, reducing bandwidth.
**Usage:** "The delta transfer uses IXFR: only modified records since the serial number changed."
**Related:** AXFR, serial, bandwidth, efficiency
**Plain:** A way of copying name records where the backup server receives only the records that changed since its last copy, saving data compared with sending everything.
**Simple:** Instead of reprinting the phone book, head office sends a slip: "Anna's number changed." The branch updates one line.

### DNS Cookie (COOKIE option)
**Meaning:** Extension providing cryptographic authentication of DNS responses to prevent response spoofing.
**Usage:** "The COOKIE option in the ClientHello lets the server verify the client's authenticity."
**Related:** EDNS0, authentication, response integrity, attack mitigation
**Plain:** An add-on to name lookups (DNS) where client and server exchange small secret tokens. Each side can check a message really came from the other, making faked replies harder.
**Simple:** You and a shop clerk agree on a code word. When a call claims to be from the shop, you ask for the word first.

### EDNS0 (Extension Mechanisms for DNS)
**Meaning:** Extension to DNS that allows larger payloads and additional options beyond the original 512-byte limit.
**Usage:** "EDNS0 enables DNS responses larger than 512 bytes: avoids truncation."
**Related:** OPT pseudo-record, buffer size, fragmentation
**Plain:** An extension to name lookups (DNS) letting answers exceed the original 512-byte size limit and carry extra options, so large answers aren't cut short.
**Simple:** A post office that only took postcards starts accepting larger envelopes, so long letters arrive whole instead of trimmed.

### DNS Name Minimization
**Meaning:** Technique sending only the minimum necessary name label resolution to reduce the attack surface and bandwidth.
**Usage:** "Name minimization reduces the query size: only the needed prefix is sent."
**Related:** Label, query reduction, privacy, authoritative
**Plain:** When looking up a name, each server along the way is asked only about the part of the name it handles, not the full name. Servers learn less about what you're looking up.
**Simple:** Asking for directions, you tell the first person only "which city?", and save the street name for someone local.

### DNS Wildcard
**Meaning:** A DNS record at a wildcard name can supply an answer for a missing name when the wildcard is immediately below the closest existing ancestor. This does not itself redirect a browser.
**Usage:** "We added a wildcard A record so new demo names under example.org can resolve to the test server."
**Related:** DNS zone, A record, name resolution, closest encloser
**Plain:** DNS helps computers find addresses for names. A wildcard lets a domain owner supply a default answer for certain names that have no entry of their own.
**Simple:** You set *.example.org to your server’s address. A lookup for a new name, art.example.org, can now return that address without changing the browser’s URL.

### DNS Security
**Meaning:** Overall practice of protecting DNS infrastructure from attacks like cache poisoning, DDoS, and hijacking.
**Usage:** "Deploy DNSSEC and rate limiting to harden the DNS layer."
**Related:** DNSSEC, DoH, DoT, amplification
**Plain:** The overall practice of protecting the internet's naming system from attacks such as fake answers, traffic floods and hijacked records.
**Simple:** A town guards its street signs: checking none were swapped, nobody blocks the sign office, and no one steals the master map.

### DNS-based Service Discovery
**Meaning:** Using DNS records (particularly SRV) to locate services and endpoints dynamically.
**Usage:** "The client queries SRV records to find the nearest XMPP server."
**Related:** SRV, service locator, endpoint, dynamic
**Plain:** Programs find where a service runs by looking up name-directory (DNS) entries, often service entries listing the machine and port, instead of having addresses written in.
**Simple:** Your game console asks "where is the nearest game server?" and a directory answers with an address, so nothing is hard-coded.

### DNS Zone
**Meaning:** Contiguous portion of the domain namespace delegated to a specific administrative entity, containing resource records.
**Usage:** "The example.com zone is managed by the internal team: the NS records delegate it."
**Related:** Namespace, delegation, records, administration
**Plain:** A DNS zone is a section of the internet's address book managed by one group. It holds records that connect domain names to their digital locations.
**Simple:** The team in charge of example.com keeps a list that tells the internet where to find their website.

### DNS Referral
**Meaning:** Response from a nameserver directing the resolver to another nameserver closer to the queried name.
**Usage:** "The .com TLD server sends a referral to the example.com authoritative NS."
**Related:** Referral, resolution, TLD, NS
**Plain:** A name server's reply saying "I don't have that answer, ask this other server", pointing the lookup closer to the server that owns the name.
**Simple:** At a mall info desk you ask for a shoe's price. They say, "Ask the shoe store on floor two."

### DNS Conditional Forwarding
**Meaning:** Forwarding of DNS queries to a specific nameserver based on the domain name suffix.
**Usage:** "Conditional forwarding sends .internal queries to the Active Directory DNS server."
**Related:** Forwarder, suffix, specific NS, resolution
**Plain:** A lookup server sends questions about names ending in a certain suffix to one chosen name server, while handling other lookups normally.
**Simple:** A receptionist sends every question about "payroll" to the payroll office and answers everything else directly.

### DNS Cache Poisoning
**Meaning:** Attack injecting false DNS data into a resolver's cache, redirecting future queries to malicious hosts.
**Usage:** "The attacker attempted cache poisoning: the resolver now returns bogus NS records."
**Related:** Cache, spoofing, resolver, validation
**Plain:** An attack slipping false entries into a lookup server's saved answers. Later lookups get the fake address and are sent to the wrong, possibly harmful, server.
**Simple:** Someone swaps a number in the office's shared phone list. Everyone calling "the bank" now reaches a stranger.

### DNS Response Rate Limiting
**Meaning:** Limiting the rate of DNS responses to mitigate amplification and flood attacks.
**Usage:** "RRL on the authoritative server reduces the impact of DDoS: controlled rate."
**Related:** Rate limit, response, amplification, mitigation
**Plain:** A name server caps how many answers it sends to the same destination in a given time, limiting how much it can be misused in amplification or flood attacks.
**Simple:** A help line answers the same caller only a few times a minute, so pranksters can't use it to flood someone.

---
(continues on next page)

### dig / nslookup
**Meaning:** Command-line tools for querying DNS servers. dig gives detailed, scriptable output with full record and flag information and is preferred for troubleshooting; nslookup is simpler and available by default on Windows.
**Usage:** "Run dig against the authoritative server to see if the new A record is live yet."
**Related:** Domain Name System, A Record, DNS Resolver, TTL (Time to Live)
**Plain:** Small programs for asking the internet's address book which address a website name points to.
**Simple:** Phoning directory enquiries to ask for a business's number.

### Domain Name System (DNS)
**Meaning:** The internet's distributed, hierarchical naming system that turns domain names into records such as IP addresses, mail servers and text data. Recursive resolvers walk from root to TLD to authoritative servers and cache answers for their TTL.
**Usage:** "It's always DNS: the CNAME still points at the old load balancer."
**Related:** DNS Resolver, Authoritative Server, A Record, TTL (Time to Live)
**Plain:** DNS (Domain Name System) is the internet's address book. It turns website names people can read into the number addresses computers use.
**Simple:** Saving a friend's name in your phone so you never need to remember their number.

### domain name (FQDN, fully qualified domain name)
**Meaning:** A human-readable, hierarchical name made of dot-separated labels, such as api.example.com, resolved through DNS. A fully qualified domain name specifies every label up to the root, often written with a trailing dot.
**Usage:** "Use the FQDN in the config; the short hostname only resolves inside the office network."
**Related:** Domain Name System, DNS Zone, domain registrar, CNAME Record
**Plain:** A website's readable name, such as example.com. The full version spells out every part so it can't be confused with any other.
**Simple:** A full postal address including street, city and country, not just "the blue house".

### domain registrar
**Meaning:** An accredited company that registers domain names with the registries that run top-level domains like .com, and manages renewals, ownership details and the nameservers each domain delegates to.
**Usage:** "The domain expired at the registrar, so the nameservers stopped answering for the whole site."
**Related:** domain name, Domain Name System, NS Record, DNSSEC
**Plain:** A company you pay to reserve a website name, such as example.com, for yourself and keep it renewed.
**Simple:** Like an agent who files your claim on a plot of land with the official registry and handles the yearly renewals.

### hosts file (/etc/hosts)
**Meaning:** A plain-text file mapping hostnames to IP addresses that the operating system checks before or alongside DNS. It is used for local overrides, testing, and blocking, and lives at /etc/hosts on Unix-like systems and in the system32 drivers folder on Windows.
**Usage:** "Add the staging IP to your hosts file so the new domain resolves before DNS is switched."
**Related:** DNS, loopback, name resolution, A record
**Plain:** A small file on your computer that says "this name means this address". The computer checks it before asking the internet's name directory (DNS).
**Simple:** You write a nickname next to a friend's number in your own notebook, so you never have to ask directory enquiries.

### PTR record (reverse DNS, rDNS)
**Meaning:** A DNS record that maps an IP address back to a hostname, stored under the in-addr.arpa or ip6.arpa zones. Mail servers and logging tools use it to check or label where traffic comes from.
**Usage:** "Our outbound mail is being rejected because the sending IP has no PTR record."
**Related:** A record, DNS, in-addr.arpa, forward-confirmed reverse DNS
**Plain:** A DNS entry that works backwards: given a numeric internet address, it tells you the name that belongs to it. Email servers often check it.
**Simple:** Caller ID shows a name for an incoming number, instead of you looking up a number from a name.

### recursive vs iterative DNS resolution (recursive resolver)
**Meaning:** In recursive resolution a resolver does the whole lookup for the client, following referrals from root to TLD to authoritative servers and returning the final answer. In iterative resolution a server only returns the best referral it has and the asker follows it.
**Usage:** "The stub resolver sends a recursive query; the resolver then walks the hierarchy with iterative queries."
**Related:** DNS resolver, authoritative name server, root server, TTL
**Plain:** Recursive means one helper finds the full answer for you. Iterative means each server just points you to the next server to ask.
**Simple:** Recursive: a concierge books your table. Iterative: each person you ask says "try asking her instead".

### SOA record (start of authority)
**Meaning:** The DNS record at the top of every zone naming the primary name server and admin contact, plus a serial number and refresh, retry, expire and negative-caching timers. Secondary servers compare the serial to decide when to transfer the zone.
**Usage:** "Bump the SOA serial or the secondaries won't pick up the new records."
**Related:** NS record, zone transfer, TTL, authoritative name server
**Plain:** The header record for a domain's settings in DNS. It says which server is in charge, who to contact, and how often copies should check for updates.
**Simple:** The front page of a shared binder, listing the owner, the edition number, and how often copies should be checked.

### TLD (top-level domain)
**Meaning:** The last label of a domain name, such as .com, .org or .de, managed by a registry under the DNS root. TLDs are generic (gTLD) or country-code (ccTLD), and their name servers delegate second-level domains.
**Usage:** "The new ccTLD has stricter registration rules, so we need a local contact address."
**Related:** DNS, root server, domain registrar, NS record
**Plain:** The ending of a web address, like .com or .de. Each ending is run by an organisation that keeps the list of names under it.
**Simple:** In "shop.example.com", the ".com" is like the country on a postal address, the widest part.

### zone apex and ALIAS record (apex domain, naked domain, ANAME)
**Meaning:** The zone apex is the root of a DNS zone, like example.com without www, where a CNAME is not allowed alongside SOA and NS records; ALIAS or ANAME records and CNAME flattening let it point at a hostname anyway.
**Usage:** "The CDN wants a CNAME, but this is the apex, so use the provider's ALIAS record."
**Related:** CNAME Record, A Record, SOA record (start of authority), DNS Zone
**Plain:** The bare website name without "www" in front. Some address shortcuts aren't allowed there, so special record types let it point elsewhere anyway.
**Simple:** A main entrance that can't have a "use the side door" sign, so a doorman quietly walks visitors there.

### CAA record (Certification Authority Authorization)
**Meaning:** A DNS record listing which certificate authorities may issue TLS certificates for a domain; CAs must check it before issuing, reducing the risk of unauthorized certificates.
**Usage:** "Add a CAA record so only our ACME provider can issue certificates for the domain."
**Related:** TLS (Transport Layer Security), Certificate Authority (CA), TXT Record, DNSSEC
**Plain:** An entry in the internet's name directory (DNS) saying which companies are allowed to issue security certificates for a website.
**Simple:** A note at the bank saying only these two named people may sign cheques on your behalf.

### DNS delegation (zone delegation)
**Meaning:** Handing authority for a subdomain to other nameservers by publishing NS records, plus glue records if needed, in the parent zone, so the child zone is managed separately.
**Usage:** "Delegate dev.example.com to the cloud DNS zone so the platform team manages it."
**Related:** NS Record, glue record, DNS Zone, DNS Referral
**Plain:** When the owner of a website name hands control of one part of it, like a sub-address, to a different set of directory servers.
**Simple:** A building manager handing the keys of one floor to a tenant, who then runs that floor.

### DNS propagation
**Meaning:** The informal term for the delay before a DNS change is seen everywhere, mostly caused by resolvers caching old records until their TTL expires and by registry updates for nameserver changes.
**Usage:** "Lower the TTL a day before the migration so DNS propagation takes minutes, not hours."
**Related:** TTL (Time to Live), DNS Resolver, Negative Caching, DNS delegation
**Plain:** The waiting time after changing a website's address settings before everyone sees the change, because computers keep remembering the old answer for a while.
**Simple:** Changing your phone number: friends keep calling the old one until they update their contact list.

### DNS resource record (RR, RRset)
**Meaning:** The basic unit of DNS data, consisting of a name, type, class, TTL and data, such as an A or MX record; all records sharing name, class and type form an RRset that is cached and signed together.
**Usage:** "DNSSEC signs the whole RRset, so add both A records before regenerating signatures."
**Related:** A Record, DNS Zone, TTL (Time to Live), DNSSEC
**Plain:** A single entry in the internet's name directory (DNS), saying one fact about a website name, such as its address or mail server.
**Simple:** One line in a phone book: a name, what kind of number it is, and the number itself.

### DNS sinkhole
**Meaning:** A resolver configuration that returns a fake or non-routable answer for chosen domains, blocking ads, malware or botnet command servers, and often logging which clients tried to reach them.
**Usage:** "The sinkhole logs showed three laptops trying to reach the malware domain."
**Related:** DNS Resolver, Botnet C2, DNS filtering, hosts file (/etc/hosts)
**Plain:** A network's address book that deliberately gives wrong directions for known bad websites, so devices can't reach them and the attempts get noticed.
**Simple:** A receptionist who sends calls for known scammers to a dead line and writes down who tried.

### DNS spoofing
**Meaning:** Forging DNS responses so clients receive a wrong address and are redirected to attacker-controlled hosts, by poisoning a resolver cache or by an on-path attacker answering first; DNSSEC and encrypted DNS mitigate it.
**Usage:** "On the café Wi-Fi the attacker spoofed DNS replies and sent the bank domain to a phishing page."
**Related:** DNS Cache Poisoning, DNSSEC, DoH (DNS over HTTPS), man-in-the-middle attack (MITM)
**Plain:** Sending fake answers to a computer asking where a website is, so it goes to the attacker's copy instead of the real site.
**Simple:** Someone swapping a street sign so you drive to their fake shop instead of the real one.

### round-robin DNS (DNS-based load balancing)
**Meaning:** Spreading traffic across servers by publishing multiple address records for one name and rotating their order in answers; it is simple but unaware of server health and affected by client caching.
**Usage:** "Round-robin DNS keeps sending users to the dead node until its record is removed and caches expire."
**Related:** load balancer, A Record, GeoDNS, TTL (Time to Live)
**Plain:** Giving out a different server's address each time someone asks for the same website, so visitors are spread across several servers.
**Simple:** A host seating guests at tables one, two, three, then back to one, without checking if a table is broken.

### DDNS (dynamic DNS)
**Meaning:** A service or protocol that automatically updates a DNS record when a host's IP address changes, commonly used for home connections with changing public IPs and for DHCP clients registering their names.
**Usage:** "The router updates the DDNS name whenever the ISP hands us a new IP."
**Related:** A Record, DHCP (Dynamic Host Configuration Protocol), TTL (Time to Live), domain name (FQDN, fully qualified domain name)
**Plain:** DDNS (dynamic DNS) keeps a website name pointing at a home or office internet connection even when that connection's address keeps changing.
**Simple:** A forwarding address that updates itself every time you move house, so letters always find you.

### ECH (Encrypted Client Hello)
**Meaning:** A TLS extension that encrypts the ClientHello, including the SNI with the requested hostname, using a public key the server publishes in DNS HTTPS records, so on-path observers cannot see which site is requested.
**Usage:** "With ECH, the firewall only sees the CDN's public name, not the actual site."
**Related:** SNI (Server Name Indication), HTTPS and SVCB records (service binding), TLS 1.3, DoH (DNS over HTTPS)
**Plain:** ECH (Encrypted Client Hello) hides which website you're visiting from people watching the network, by encrypting the website name sent when a secure connection starts.
**Simple:** Putting the recipient's name inside the envelope and only the building's address on the outside.

### GeoDNS (geographic and latency-based DNS routing)
**Meaning:** Answering DNS queries differently depending on the client's location or measured latency, so users are directed to the nearest or fastest server or region.
**Usage:** "GeoDNS sends European users to the Frankfurt cluster and the rest to Virginia."
**Related:** round-robin DNS, Anycast, latency-based routing (measured), Content Delivery Network (CDN)
**Plain:** A website address directory that gives different answers depending on where you are, so you're sent to the nearest or fastest server.
**Simple:** Calling a national pizza number and being put through to the branch nearest your house.

### glue record
**Meaning:** An A or AAAA record for a nameserver, stored in the parent zone, needed when the nameserver's name lies inside the zone it serves, which would otherwise create a circular lookup.
**Usage:** "ns1.example.com serves example.com, so the registrar needs glue records with its IPs."
**Related:** NS Record, DNS delegation, A Record, domain registrar
**Plain:** An extra address note stored higher up in the internet's directory, so computers can find a directory server whose own name depends on itself.
**Simple:** Writing a friend's address on the invitation because the directions say "ask at the friend's house".

### HTTPS and SVCB records (service binding)
**Meaning:** DNS record types that advertise how to connect to a service: alternative endpoints, ports, supported protocols via ALPN such as HTTP/3, address hints and ECH keys, letting clients connect correctly on the first try.
**Usage:** "Publish an HTTPS record with h3 in ALPN so browsers try HTTP/3 immediately."
**Related:** ECH (Encrypted Client Hello), HTTP/3, SRV Record, zone apex and ALIAS record (apex domain, naked domain, ANAME)
**Plain:** Entries in the internet's name directory (DNS) telling browsers in advance how best to connect to a website, such as faster connection types and security keys.
**Simple:** A shop's sign listing opening hours, side entrances and accepted cards, so you arrive ready.

### mDNS (multicast DNS, Bonjour)
**Meaning:** A protocol that resolves .local hostnames on a single network link by multicasting queries to UDP port 5353, with no DNS server needed. Paired with DNS-SD it lets devices advertise services, as in Apple's Bonjour and Linux Avahi.
**Usage:** "The printer shows up via mDNS, but the guest VLAN blocks multicast, so nobody there can find it."
**Related:** DNS-SD, zero-configuration networking, unicast / broadcast / multicast, DNS Resolver
**Plain:** A way for devices on a home or office network to find each other by name without a central directory. Each device simply shouts its question to the whole local network.
**Simple:** In a small office you call out "Who has the stapler?" and whoever has it answers, no front desk needed.

### resolv.conf (search domains)
**Meaning:** The Unix resolver configuration file listing DNS servers (nameserver), search domains appended to short names, and options like ndots. On many modern Linux systems it is generated by systemd-resolved or a network manager rather than edited by hand.
**Usage:** "The pod tried five search domains before the real lookup because ndots is 5 in resolv.conf."
**Related:** stub resolver, DNS Resolver, FQDN, ndots
**Plain:** A small settings file on Linux and Mac computers that says which servers to ask for website addresses, and which endings to try when you type a short name.
**Simple:** You say "call Sam" and your phone first tries "Sam at work", then "Sam at home", until one number exists.

### root servers (DNS root zone)
**Meaning:** The authoritative name servers for the DNS root zone, named a to m.root-servers.net and run by twelve operators across well over a thousand anycast sites. They answer by referring resolvers to the right top-level domain servers, such as those for .com.
**Usage:** "A cold resolver starts at the root servers, but after that the TLD referrals sit in cache for days."
**Related:** TLD, NS Record, anycast, recursive vs iterative DNS resolution (recursive resolver)
**Plain:** The top of the internet's naming system. When a lookup starts from scratch, these servers say where to ask next, for example which servers handle names ending in .com.
**Simple:** A library's main information desk does not know every book, but it tells you which floor holds history.

### SPF / DKIM / DMARC (email authentication)
**Meaning:** Three DNS-published email authentication mechanisms: SPF lists servers allowed to send for a domain, DKIM signs messages with a key whose public half sits in DNS, and DMARC tells receivers what to do when checks fail and where to send reports.
**Usage:** "Mail to big providers started bouncing until we published DMARC and aligned DKIM with our From domain."
**Related:** TXT Record, MX Record, phishing, SMTP
**Plain:** Three published settings that let email providers check a message really came from the company it claims. They help stop fake emails pretending to be from your bank or employer.
**Simple:** A letter has a known return address, a wax seal only the sender owns, and a note saying "shred anything without my seal".

### split-horizon DNS (split DNS)
**Meaning:** Serving different DNS answers for the same name depending on who asks, typically private addresses to internal clients and public ones to the internet. Common with VPNs and hybrid cloud, but mismatched views cause confusing it-works-for-me bugs.
**Usage:** "Inside the VPN api.example.com resolves to 10.0.4.12 because of split-horizon DNS."
**Related:** DNS Resolver, VPN, private IP address, A Record
**Plain:** The same website name leads to different places depending on whether you are inside the company network or outside it, like an internal shortcut versus the public front door.
**Simple:** Staff use the back entrance to the shop, customers use the front door, but both ask for "the shop".

### stub resolver
**Meaning:** The minimal DNS client built into an operating system or C library that forwards every query to a configured recursive resolver and trusts its answer, instead of walking the DNS hierarchy itself.
**Usage:** "The stub resolver only reads resolv.conf, so it never saw the new nameserver until we restarted the service."
**Related:** recursive vs iterative DNS resolution (recursive resolver), resolv.conf (search domains), DNS Resolver, DNS over HTTPS
**Plain:** The small piece of every computer that looks up website addresses by simply asking a bigger lookup service and accepting the answer, rather than searching itself.
**Simple:** Instead of researching a trip yourself, you ring a travel agent and take whatever plan they give you.

### DANE (TLSA record)
**Meaning:** DNS-based Authentication of Named Entities: publishing a TLSA record in a DNSSEC-signed zone that pins which certificate or public key a TLS service must present. Widely used for SMTP between mail servers, rarely by browsers.
**Usage:** "Our MX has a TLSA record, so DANE-aware senders refuse to deliver if someone swaps the certificate."
**Related:** DNSSEC, certificate pinning, TLS, SPF / DKIM / DMARC (email authentication)
**Plain:** A way for a domain to publish, in its signed address records, exactly which security certificate its server will show, so impostors with other certificates are rejected.
**Simple:** A company's verified directory listing shows a photo of its real courier, so you refuse anyone else at the door.

### NXDOMAIN (non-existent domain)
**Meaning:** The DNS response code saying that the queried name does not exist at all. Resolvers cache the answer, so a name looked up before its record was created can keep failing for a while afterwards.
**Usage:** "The new subdomain returns NXDOMAIN because the resolver cached the miss before we added the record."
**Related:** Negative Caching, SERVFAIL, SOA record, DNS propagation
**Plain:** The address book of the internet answers that this name is not listed anywhere. The answer is remembered for a short time.
**Simple:** Directory enquiries tells you nobody by that name lives in the city.

### SERVFAIL (server failure)
**Meaning:** The DNS response code saying that a resolver could not complete the lookup. Typical causes are broken DNSSEC signatures and authoritative servers that do not answer. It says nothing about whether the name exists.
**Usage:** "It resolves with validation disabled but gives SERVFAIL otherwise, so the DNSSEC chain is broken."
**Related:** NXDOMAIN, DNSSEC, DS record, lame delegation
**Plain:** The lookup itself went wrong, so nobody knows yet whether the name exists.
**Simple:** The clerk cannot say whether your file exists because the archive door is jammed.

### DS record and DNSKEY (delegation signer, KSK, ZSK)
**Meaning:** The records that link DNSSEC zones into a chain of trust. DNSKEY publishes a zone's public signing keys, and the DS record in the parent zone holds a hash of the child's key. A stale DS record after a provider change makes the domain fail for validating resolvers.
**Usage:** "Remove the DS record at the registrar before you switch DNS providers, or validating resolvers will reject us."
**Related:** DNSSEC, SERVFAIL, DNS delegation, domain registrar
**Plain:** The parent keeps a fingerprint of the child's key so others can check that answers are genuine. If the fingerprint is out of date, the domain stops working for many people.
**Simple:** The bank keeps a sample of your signature. Change your signature without telling them and your cheques bounce.

### NSEC and NSEC3 (authenticated denial of existence)
**Meaning:** DNSSEC records that prove a name or record type does not exist. NSEC names the next existing entry, which lets anyone list the whole zone by walking it. NSEC3 uses hashed names to make that harder, though not impossible.
**Usage:** "Our zone uses plain NSEC, so anyone can enumerate every internal-looking hostname in it."
**Related:** DNSSEC, NXDOMAIN, DNS Zone, Zone Transfer
**Plain:** They provide proof that an address really does not exist, instead of just claiming it. The simple version also reveals which addresses do exist.
**Simple:** Proving house 5 is missing by showing that house 3 stands right next to house 7.

### zone file (DNS master file)
**Meaning:** A plain text file listing the DNS records of a zone in a standard format, including the SOA record, name servers and TTLs. Most providers can import and export it, which makes it the usual way to move or back up a domain's records.
**Usage:** "Export the zone file from the old provider first, then diff it against the new one before changing name servers."
**Related:** DNS Zone, SOA record, DNS resource record, BIND
**Plain:** A text list with all the address entries of one domain. You can copy it to move the domain to another provider.
**Simple:** Like the exported contacts file you carry from your old phone to the new one.

### BIND, Unbound and Knot (DNS server software)
**Meaning:** Widely used open-source DNS servers. BIND can act as authoritative server and resolver, Unbound is a validating caching resolver, and the Knot project ships a separate authoritative server and a separate resolver.
**Usage:** "We run Unbound on the office gateway for caching and leave the public zones to the provider."
**Related:** DNS Resolver, Authoritative Server, zone file, Pi-hole and AdGuard Home
**Plain:** Programs that answer the question which address belongs to a name. Some hold the official answers, others look them up for you.
**Simple:** The software behind the information desk: one clerk keeps the official register, another phones around for you.

### Pi-hole and AdGuard Home (network-wide ad blockers)
**Meaning:** Self-hosted DNS servers that refuse to resolve domains on blocklists, so ads and trackers are blocked for every device on the network. They cannot block content served from the same domain as the page, and devices using their own encrypted DNS bypass them.
**Usage:** "The checkout widget fails only at home because my Pi-hole blocks its analytics domain."
**Related:** DNS sinkhole, DNS Resolver, DoH, hosts file
**Plain:** A small home server that pretends advertising addresses do not exist. All devices in the house benefit without installing anything.
**Simple:** A receptionist who tells every known telemarketer that nobody by that name lives here.

### EDNS Client Subnet (ECS)
**Meaning:** A DNS extension in which a resolver passes part of the client's IP address to the authoritative server, so that a CDN can answer with a nearby location. It costs some privacy and splits the cache, and some public resolvers do not send it.
**Usage:** "Users on that public resolver land in the wrong region because it doesn't send EDNS Client Subnet."
**Related:** EDNS0, GeoDNS, CDN, public DNS resolver
**Plain:** The lookup service mentions roughly where you are, so you can be sent to a server close by. That reveals a little about you.
**Simple:** Telling the hotline your postcode, not your street, so it can name the closest branch.

### public DNS resolver (1.1.1.1, 8.8.8.8, 9.9.9.9)
**Meaning:** A recursive DNS service open to everyone, such as those run by Cloudflare, Google and Quad9. People use one in place of their provider's resolver for speed, encryption or filtering, but the operator can see the queries.
**Usage:** "Check it against a public DNS resolver to see whether only our internal one has the stale record."
**Related:** DNS Resolver, DoH, recursive vs iterative DNS resolution, EDNS Client Subnet
**Plain:** A free lookup service that anyone can use instead of the one from their internet provider.
**Simple:** Asking a well-known city guide for directions instead of the doorman of your own building.

### secondary DNS (secondary name server, hidden primary)
**Meaning:** An additional authoritative server that copies a zone from the primary by zone transfer, often run by a second provider so the domain survives an outage of the first. In a hidden primary setup the source server is not listed publicly.
**Usage:** "After the provider outage we added secondary DNS at another company so one failure can't take the domain down."
**Related:** Authoritative Server, AXFR, NS Record, Single Point of Failure
**Plain:** A second set of servers keeps a copy of the domain's address list. If the first set fails, the second still answers.
**Simple:** A spare key left with a neighbour in another street, not under your own doormat.

### lame delegation (broken delegation)
**Meaning:** A DNS fault where a parent zone points to a name server that does not answer authoritatively for the zone. Lookups become slow or fail intermittently, and an abandoned name server name may be taken over by someone else.
**Usage:** "Two of the four NS records are a lame delegation left over from the old host, which explains the random timeouts."
**Related:** DNS delegation, NS Record, SERVFAIL, glue record
**Plain:** The signpost points to a server that knows nothing about the domain. Some lookups therefore get stuck.
**Simple:** The switchboard keeps transferring you to an employee who left the company two years ago.

### ndots (resolver search option)
**Meaning:** A resolver option that sets how many dots a name needs before it is tried as written instead of with the search domains appended first. Kubernetes pods use 5 by default, so one lookup of an external name can cause several failed queries.
**Usage:** "Add a trailing dot to the API hostname, because ndots 5 turns every call into a handful of NXDOMAIN lookups."
**Related:** resolv.conf, CoreDNS, NXDOMAIN, domain name
**Plain:** A setting that decides whether a short name is first tried with local endings attached. With the wrong value, many pointless lookups happen.
**Simple:** Calling for Alex in every room of your own house before trying the address on the letter.

### Punycode (IDN, internationalized domain name)
**Meaning:** An encoding that represents Unicode domain names in the ASCII characters DNS accepts, visible as labels starting with xn--. Lookalike letters from other scripts make spoofed names possible, so browsers sometimes show the encoded form.
**Usage:** "Store the Punycode form in the database and show the Unicode form only in the interface."
**Related:** domain name, Unicode, phishing, TLD
**Plain:** Domains with umlauts or other scripts are translated behind the scenes into plain letters. Tricksters can abuse letters that look alike.
**Simple:** A name in another alphabet spelled out in plain letters so every airline system can print the ticket.

### MTA-STS (SMTP MTA Strict Transport Security)
**Meaning:** A standard that lets a mail domain declare that sending servers must use TLS with a valid certificate. It combines a DNS record with a policy file served over HTTPS and prevents an attacker from silently downgrading delivery to plaintext.
**Usage:** "Publish MTA-STS in testing mode first and read the TLS reports before enforcing it."
**Related:** SMTP, SPF / DKIM / DMARC, STARTTLS, DANE
**Plain:** A domain announces that mail to it may only be delivered over a protected connection.
**Simple:** A sign on the depot: we accept deliveries only from locked vans, turn everyone else away.

### BIMI (Brand Indicators for Message Identification)
**Meaning:** A DNS-based standard that lets supporting mail clients show a sender's logo next to authenticated messages. The domain needs an enforced DMARC policy first, and some mailbox providers also ask for a certificate for the logo.
**Usage:** "Marketing wants BIMI, but we have to move DMARC from none to quarantine before any logo shows up."
**Related:** SPF / DKIM / DMARC, TXT Record, MTA-STS
**Plain:** It shows a company's logo beside its emails, provided the emails are proven to be genuine.
**Simple:** The official crest on an envelope, allowed only once the post office has checked the sender.
