### A Record
**Meaning:** Address record mapping a domain name to an IPv4 address, the most common DNS record type.
**Usage:** "The A record points www.example.com to 192.0.2.1."
**Related:** AAAA, CNAME, MX, NS, TXT

### AAAA Record
**Meaning:** IPv6 address record mapping a domain name to a 128-bit IPv6 address.
**Usage:** "The AAAA record returns the IPv6 address for the service."
**Related:** A, IPv6, DNS64, glue record

### CNAME Record
**Meaning:** Canonical name record aliasing one domain name to another, creating an alternate name.
**Usage:** "blog.example.com is a CNAME to the CDN's domain."
**Related:** A record, alias, canonical name, DNAME

### MX Record
**Meaning:** Mail Exchanger record directing email to a mail server with priority weighting.
**Usage:** "The MX record has priority 10 for mail.example.com."
**Related:** SMTP, mail routing, preference, DNS

### TXT Record
**Meaning:** Text record originally for human-readable notes, now used for SPF, DKIM, and verification.
**Usage:** "The TXT record contains the v=spf1 include for our domain."
**Related:** SPF, DKIM, verification, DMARC

### NS Record
**Meaning:** Name Server record delegating a zone to authoritative name servers.
**Usage:** "The NS record delegates example.com to ns1.provider.net."
**Related:** Delegation, authoritative, zone cut

### SRV Record
**Meaning:** Service locator record specifying the hostname and port for specific services.
**Usage:** "_sip._tcp.example.com SRV 10 60 5060 pbx.example.com."
**Related:** Weight, priority, port, service discovery

### DNS Resolver
**Meaning:** Server that resolves domain names by querying other nameservers on behalf of clients.
**Usage:** "Google's DNS resolver at 8.8.8.8 answers queries quickly."
**Related:** Recursive, authoritative, forwarder, uncached

### Authoritative Server
**Meaning:** Nameserver holding the original zone data for a domain, answering with certainty.
**Usage:** "Our production NS1 is the authoritative server for example.com."
**Related:** Primary, secondary, zone transfer, priming query

### TTL (Time to Live)
**Meaning:** Header field in DNS responses specifying how long a resolver should cache the record.
**Usage:** "The TTL of 300 seconds means frequent lookups for this record."
**Related:** Caching, expire, resolver cache, negative TTL

### DNSSEC
**Meaning:** DNS Security Extensions providing origin authentication and data integrity via digital signatures.
**Usage:** "Enable DNSSEC to prevent cache poisoning and spoofing."
**Related:** RRSIG, NSEC, NSEC3, validation, chain of trust

### DoH (DNS over HTTPS)
**Meaning:** Transport of DNS queries over HTTPS to prevent eavesdropping and censorship.
**Usage:** "Configure the client to use Cloudflare's DoH at https://1.1.1.1/dns-query."
**Related:** DoT, encrypted DNS, privacy, resolvers

### DoT (DNS over TLS)
**Meaning:** Transport of DNS queries over TLS to encrypt the protocol transaction.
**Usage:** "The Unbound setup uses DoT on port 853 for privacy."
**Related:** DoH, TLS, port 853, encrypted DNS

### Zone Transfer
**Meaning:** Replication of the full zone file from primary to secondary nameservers.
**Usage:** "The AXFR zone transfer moved the updated records to ns2."
**Related:** AXFR, AXFR-Push, secondary, primary

### DNS Amplification
**Meaning:** DDoS attack sending small queries with spoofed source IPs to generate large responses.
**Usage:** "The attacker used DNS amplification with a 50x amplification factor."
**Related:** NXDOMAIN, UDP, spoofing, botnet, reflection

### DNS Tunneling
**Meaning:** Exfiltrating data by encoding it within DNS queries or responses.
**Usage:** "The malware used DNS tunneling to bypass the firewall."
**Related:** TXT encoding, base64, out-of-band channel, port 53

### DNS over QUIC (DoQ)
**Meaning:** Transport of DNS queries over QUIC protocol, providing encrypted and transport-efficient resolution.
**Usage:** "The latest DNS client config enables DoQ: reduced latency and UDP transport."
**Related:** QUIC, encrypted DNS, transport, DoH, DoT

### DNS over DNS (DoD)
**Meaning:** Less common abbreviation for DNS over DNS: sometimes used experimentally for DNS encapsulation within DNS queries.
**Usage:** "DoD tunnels DNS over UDP using TSIG-signed EDNS options."
**Related:** TSIG, EDNS, encapsulation, experimental

### Negative Caching
**Meaning:** Caching of negative responses (e.g., NXDOMAIN) based on a minimum TTL, preventing repeated queries for non-existent names.
**Usage:** "The resolver caches the NXDOMAIN response for the minimum TTL: avoids re-querying."
**Related:** Caching, NXDOMAIN, authoritative, resolution

### ANY Query
**Meaning:** Query requesting all available record types for a domain, often used for debugging or reconnaissance.
**Usage:** "The security team sent an ANY query: enumerate all records for the domain."
**Related:** ALL, query type, enumeration, DNS info

### AXFR (Full Zone Transfer)
**Meaning:** Type of zone transfer that replicates the entire zone file from primary to secondary server.
**Usage:** "The secondary uses AXFR to sync its copy of the zone: incremental is IXFR."
**Related:** IXFR, primary, secondary, replication

### IXFR (Incremental Zone Transfer)
**Meaning:** Zone transfer that only sends changed resource records since the last transfer, reducing bandwidth.
**Usage:** "The delta transfer uses IXFR: only modified records since the serial number changed."
**Related:** AXFR, serial, bandwidth, efficiency

### DNS Cookie (COOKIE option)
**Meaning:** Extension providing cryptographic authentication of DNS responses to prevent response spoofing.
**Usage:** "The COOKIE option in the ClientHello lets the server verify the client's authenticity."
**Related:** EDNS0, authentication, response integrity, attack mitigation

### EDNS0 (Extension Mechanisms for DNS)
**Meaning:** Extension to DNS that allows larger payloads and additional options beyond the original 512-byte limit.
**Usage:** "EDNS0 enables DNS responses larger than 512 bytes: avoids truncation."
**Related:** OPT pseudo-record, buffer size, fragmentation

### DNS Name Minimization
**Meaning:** Technique sending only the minimum necessary name label resolution to reduce the attack surface and bandwidth.
**Usage:** "Name minimization reduces the query size: only the needed prefix is sent."
**Related:** Label, query reduction, privacy, authoritative

### DNS Wildcard
**Meaning:** Record that matches unmatched queries, redirecting them to a specific domain name.
**Usage:** "The wildcard *.example.com catches all subdomains: the user hits the app."
**Related:** Catch-all, subdomain, redirect, record type

### DNS Security
**Meaning:** Overall practice of protecting DNS infrastructure from attacks like cache poisoning, DDoS, and hijacking.
**Usage:** "Deploy DNSSEC and rate limiting to harden the DNS layer."
**Related:** DNSSEC, DoH, DoT, amplification, mitigation

### DNS over QUIC (DoQ)
**Meaning:** Transport of DNS queries over QUIC protocol, providing encrypted and transport-efficient resolution.
**Usage:** "The latest DNS client config enables DoQ: reduced latency and UDP transport."
**Related:** QUIC, encrypted DNS, transport, DoH, DoT

### DNS-based Service Discovery
**Meaning:** Using DNS records (particularly SRV) to locate services and endpoints dynamically.
**Usage:** "The client queries SRV records to find the nearest XMPP server."
**Related:** SRV, service locator, endpoint, dynamic

### DNS Zone
**Meaning:** Contiguous portion of the domain namespace delegated to a specific administrative entity, containing resource records.
**Usage:** "The example.com zone is managed by the internal team: the NS records delegate it."
**Related:** Namespace, delegation, records, administration

### DNS Referral
**Meaning:** Response from a nameserver directing the resolver to another nameserver closer to the queried name.
**Usage:** "The .com TLD server sends a referral to the example.com authoritative NS."
**Related:** Referral, resolution, TLD, NS, iterative

### DNS Conditional Forwarding
**Meaning:** Forwarding of DNS queries to a specific nameserver based on the domain name suffix.
**Usage:** "Conditional forwarding sends .internal queries to the Active Directory DNS server."
**Related:** Forwarder, suffix, specific NS, resolution

### DNS Cache Poisoning
**Meaning:** Attack injecting false DNS data into a resolver's cache, redirecting future queries to malicious hosts.
**Usage:** "The attacker attempted cache poisoning: the resolver now returns bogus NS records."
**Related:** Cache, spoofing, resolver, integrity, validation

### DNS Response Rate Limiting
**Meaning:** Limiting the rate of DNS responses to mitigate amplification and flood attacks.
**Usage:** "RRL on the authoritative server reduces the impact of DDoS: controlled rate."
**Related:** Rate limit, response, amplification, mitigation

---
(continues on next page)