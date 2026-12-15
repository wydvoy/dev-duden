# Networking Developer Vocabulary Dictionary

This repository contains a shareable collection of network engineering terminology, organized into themed reference files. All terms are generic and public professional vocabulary: no machine-specific, user-specific, or project-specific information.

## Subtopic Files

| File | Entries |
|------|---------|
| transport-protocols.md | 36 |
| dns.md | 34 |
| tls-crypto-transport.md | 39 |
| web-protocols.md | 49 |
| routing-switching.md | 39 |
| nat-firewalls.md | 50 |
| vpn-tunneling.md | 59 |
| wireless.md | 46 |
| ddos-mitm.md | 58 |
| packet-analysis.md | 43 |

**Total entries: 453**

## Format

Each entry follows this format:

```
### term (alias, abbreviation)
**Meaning:** 1-2 precise sentences.
**Usage:** one short realistic sentence in quotes showing how an engineer says it.
**Related:** 2-4 related terms.
```

## Index

This file serves as the central index for all networking terminology entries. Each themed .md file contains related terms organized by subtopic, as listed above.

## Subtopics Covered

- **transport-protocols.md**: TCP handshake/flags/windowing/retransmits, UDP, QUIC, SCTP, ports/sockets, connection states, MTU/MSS/fragmentation, latency/jitter/loss
- **dns.md**: record types (A/AAAA/CNAME/MX/TXT/SRV/NS), resolvers, authoritative servers, TTL, DNSSEC, DoH/DoT, zone transfers, DNS amplification, tunneling
- **tls-crypto-transport.md**: TLS handshakes/cipher suites, ALPN, SNI, certificates/PKI, mTLS, session resumption, HSTS, pinning, TLS fingerprinting (JA3/JA4)
- **web-protocols.md**: HTTP/1.1 vs 2 vs 3, methods/status codes, headers, cookies, WebSockets, gRPC, HTTP/2 stream concepts, proxies (forward/reverse), CONNECT tunneling
- **routing-switching.md**: BGP/ASN/IXP/peering, OSPF/IS-IS, VLANs, STP, route tables, VRFs, anycast, MPLS, SDN
- **nat-firewalls.md**: NAT/PAT, port forwarding, stateful inspection, ACLs, WAFs, IDS/IPS, segmentation, zero trust, egress filtering
- **vpn-tunneling.md**: IPsec, OpenVPN, WireGuard, GRE, SSH tunneling, SOCKS, Tor/onion routing, encapsulation
- **wireless.md**: Wi-Fi security (WPA2/WPA3), 802.11 concepts, cellular (4G/5G core concepts), Bluetooth/BLE, RF terms
- **ddos-mitm.md**: volumetric/protocol/application DDoS, amplification, botnets, MITM, ARP spoofing, BGP hijacking, rate limiting, scrubbing
- **packet-analysis.md**: pcap, tcpdump/Wireshark usage terms, flow records (NetFlow/IPFIX), packet crafting (Scapy), deep packet inspection, traffic replay