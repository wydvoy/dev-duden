# Threat Intelligence

### Threat intelligence (TI, CTI)
**Meaning:** Evidence-based knowledge about adversary capabilities, intentions, and behaviour that decisions about defence can act on.
**Usage:** "Threat intelligence told us to prioritise phishing-resistant MFA over another firewall rule."
**Related:** IOC, TTP, finished intelligence

### Strategic intelligence
**Meaning:** Long-term assessment of geopolitical, criminal, and technological trends used by leadership for risk decisions.
**Usage:** "The strategic briefing shaped next year's budget, not tonight's alert queue."
**Related:** operational intelligence, tactical intelligence, PIR

### Operational intelligence
**Meaning:** Mid-term analysis of specific actors and campaigns (their targets, tools, and timelines) guiding proactive defence.
**Usage:** "Operational intelligence linked the three intrusions to one campaign we had missed."
**Related:** strategic intelligence, campaign, threat profile

### Tactical intelligence
**Meaning:** Immediate, technical detail such as IOCs and TTPs that defenders can apply in rules and hunts today.
**Usage:** "Tactical intelligence gave us the hash and the C2 domain to hunt for this morning."
**Related:** IOC, TTP, feed ingestion

### Indicator of compromise (IOC)
**Meaning:** An observed artefact (hash, domain, IP, URL, mutex) believed associated with malicious activity.
**Usage:** "That domain is an IOC from last month's report, so retro-hunt the DNS logs."
**Related:** atomic indicator, TTP, indicator decay

### Atomic indicator
**Meaning:** A single, directly observable value such as a file hash, IP address, or domain, as distinct from behavioural patterns.
**Usage:** "Atomic indicators expire fast; the new infrastructure will not match tomorrow's list."
**Related:** IOC, computed indicator, watchlist

### Computed indicator
**Meaning:** An indicator derived from analysis, such as a probable DGA seed, a JA3 fingerprint, or a fuzzy hash.
**Usage:** "A computed indicator on the TLS fingerprint grouped hosts the domain list missed."
**Related:** atomic indicator, IOC, C2 infrastructure

### Behavioural indicator
**Meaning:** A pattern of actions (techniques and sequences) used as evidence of an actor rather than a single artefact.
**Usage:** "Blocking the hash is pointless; the behavioural indicator is the process injection sequence."
**Related:** TTP, technique, hunting

### Tactics, Techniques, and Procedures (TTPs)
**Meaning:** The combined why, how, and specific execution methods an adversary uses, described at increasing detail.
**Usage:** "Their TTPs are stable even when the malware family changes every campaign."
**Related:** tactic, technique, procedure

### Tactic (ATT&CK)
**Meaning:** The short-term goal an adversary seeks at one phase, such as persistence or lateral movement.
**Usage:** "Map the observation to a tactic first, then drill into the technique."
**Related:** technique, ATT&CK, kill chain

### Technique (ATT&CK)
**Meaning:** The specific method used to achieve a tactic, catalogued in MITRE ATT&CK with sub-techniques.
**Usage:** "The technique was T1055 process injection, sub-technique .001 for DLL injection."
**Related:** tactic, procedure, ATT&CK mapping

### Procedure
**Meaning:** The concrete implementation of a technique in a specific intrusion: exact commands, tools, and settings.
**Usage:** "Two actors share the technique; the procedure, down to the flags, is what fingerprinted this one."
**Related:** technique, TTP, attribution

### MITRE ATT&CK framework
**Meaning:** A public knowledge base describing adversary behaviour as tactics and techniques, used for mapping coverage and sharing findings.
**Usage:** "Tag every finding with the ATT&CK framework IDs so other teams can reproduce it."
**Related:** tactic, technique, Diamond Model

### ATT&CK Enterprise matrix
**Meaning:** The ATT&CK matrix covering Windows, macOS, Linux, cloud, and network behaviours in enterprise intrusions.
**Usage:** "The Enterprise matrix is the right view for this SaaS-and-endpoint estate."
**Related:** MITRE ATT&CK framework, coverage map, technique

### Threat actor
**Meaning:** The individual, group, or state organisation behind a set of intrusions, characterised by capability and intent.
**Usage:** "We track the actor by tooling and targeting, not by the name in the press release."
**Related:** APT, activity cluster, attribution

### Advanced Persistent Threat (APT)
**Meaning:** A well-resourced, patient actor (often state-sponsored) conducting long-term targeted intrusions for strategic objectives.
**Usage:** "Calling every noisy scanner an APT inflates the threat and wastes the on-call night."
**Related:** threat actor, campaign, strategic intelligence

### Activity cluster (threat group cluster)
**Meaning:** A grouping of intrusions believed to share an operator based on overlapping infrastructure, tooling, and behaviour.
**Usage:** "Treat them as one activity cluster until infrastructure proves two operators."
**Related:** threat actor, attribution, campaign

### Actor alias (synonym tracking)
**Meaning:** Different names (vendor, government, or community) assigned to the same group, tracked to avoid double-counting.
**Usage:** "Check the alias table first; two feeds may be reporting the same actor under different names."
**Related:** activity cluster, attribution, OSINT

### Attribution
**Meaning:** Judging who conducted an intrusion, weighing tooling, infrastructure, targeting, timing, and corroborating sources.
**Usage:** "Attribution to that group is plausible, not proven, on current evidence."
**Related:** activity cluster, confidence level, Diamond Model

### Attribution caveat
**Meaning:** An explicit uncertainty (false flags, shared tools, borrowed infrastructure) limiting how strongly an attribution should be stated.
**Usage:** "Add the attribution caveat: shared commodity malware weakens the conclusion."
**Related:** confidence level, source reliability, finished intelligence

### Confidence level (intel confidence)
**Meaning:** A calibrated statement of how likely a judgement is correct, separate from how reliable the source is.
**Usage:** "High confidence on the technique, low confidence on the actor behind it."
**Related:** attribution caveat, source reliability grading, attribution

### Source reliability grading
**Meaning:** Rated schemes, such as the Admiralty System, scoring source track record and information credibility independently.
**Usage:** "Source reliability was B and credibility 2: usually reliable, probably true."
**Related:** confidence level, OSINT, raw reporting

### Intelligence feed
**Meaning:** A subscription or open stream delivering indicators, reports, or actor tracking in machine- or human-readable form.
**Usage:** "That feed is great for ransomware infrastructure and useless for everything else."
**Related:** commercial provider, TIP, feed ingestion

### Commercial threat intelligence provider
**Meaning:** A vendor selling curated feeds, reports, and actor tracking beyond what open sources provide.
**Usage:** "The commercial provider earns its keep on private victim telemetry we cannot see."
**Related:** intelligence feed, OSINT, TIP

### Open-source intelligence (OSINT)
**Meaning:** Intelligence collected from publicly available sources such as websites, social media, forums, and breach dumps.
**Usage:** "OSINT found the leaked credentials before any commercial feed did."
**Related:** dark-web monitoring, source reliability, collection

### Dark-web monitoring
**Meaning:** Watching invite-only and anonymised marketplaces and forums for leaked data, credentials, and trade chatter.
**Usage:** "Dark-web monitoring caught our stolen session tokens listed for sale."
**Related:** OSINT, leak detection, credential exposure

### STIX (Structured Threat Information eXpression)
**Meaning:** A standard language and serialisation for describing threat actors, malware, indicators, and relationships machine-readably.
**Usage:** "Publish the report as STIX so partner platforms can ingest it without manual retyping."
**Related:** TAXII, STIX domain object, TIP

### TAXII (Trusted Automated eXchange of Indicator Information)
**Meaning:** An application protocol for exchanging STIX objects between systems over HTTPS.
**Usage:** "The TAXII server pushes new objects hourly instead of emailing spreadsheets."
**Related:** STIX, information sharing, feed ingestion

### STIX Domain Object (SDO)
**Meaning:** A typed STIX entity such as Threat Actor, Malware, Indicator, or Attack Pattern, linked by relationship objects.
**Usage:** "Model the campaign as an SDO and link every indicator to it."
**Related:** STIX, TAXII, campaign

### Traffic Light Protocol (TLP)
**Meaning:** A marking scheme (CLEAR, GREEN, AMBER, RED) controlling how widely intelligence may be shared.
**Usage:** "That report is TLP:AMBER, so it stays inside the partner community."
**Related:** dissemination, STIX, information sharing

### Diamond Model of Intrusion Analysis
**Meaning:** An analytic model relating adversary, infrastructure, capability, and victim in each intrusion event.
**Usage:** "Diamond Model pivoting showed the same infrastructure served two victim sets."
**Related:** attribution, activity cluster, campaign

### Cyber Kill Chain
**Meaning:** A staged model (recon through actions on objectives) describing the phases of an intrusion and where to break it.
**Usage:** "We broke the kill chain at delivery because the gateway rewrote the attachment."
**Related:** tactic, Diamond Model, intrusion phases

### Threat Intelligence Platform (TIP)
**Meaning:** A system to ingest, deduplicate, expire, and distribute indicators and reports into security tools.
**Usage:** "The TIP expired dead indicators so the SIEM stopped alerting on last year's IPs."
**Related:** feed ingestion, STIX, watchlist

### Feed ingestion
**Meaning:** Importing a feed into the TIP or SIEM through mapping, confidence scoring, expiry, and deduplication.
**Usage:** "Feed ingestion without expiry turns your watchlists into a false-positive factory."
**Related:** TIP, indicator decay, STIX

### Information Sharing and Analysis Center (ISAC)
**Meaning:** A sector community that shares threats and indicators among members under agreed handling rules.
**Usage:** "The ISAC alert was our first warning, two days before vendor reporting."
**Related:** TLP, TAXII, dissemination

### Priority Intelligence Requirement (PIR)
**Meaning:** A decision-driving question intelligence must answer, prioritised by leadership for collection and analysis.
**Usage:** "The PIR is whether the actor can reach the payment network, not another hash list."
**Related:** strategic intelligence, tasking, finished intelligence

### Finished intelligence
**Meaning:** Analysed, contextualised product delivered to a decision-maker, as opposed to raw collected data.
**Usage:** "Finished intelligence says what it means for us, not just what was observed."
**Related:** PIR, dissemination, confidence level

### Raw reporting (unprocessed intelligence)
**Meaning:** Collected material before analysis, corroboration, or grading, carrying the lowest inherent trust.
**Usage:** "That is raw reporting from a single forum post; do not brief it as fact."
**Related:** source reliability, OSINT, finished intelligence

### Threat profile
**Meaning:** A structured summary of an actor or campaign: targets, tools, TTPs, infrastructure, and expected behaviour.
**Usage:** "Update the threat profile with the new persistence technique before the hunt."
**Related:** actor profile, campaign, operational intelligence

### Actor profile
**Meaning:** A profile centred on the operator: motivation, capability, resources, sophistication, and constraints.
**Usage:** "The actor profile suggests opportunistic crime, not a patient espionage operation."
**Related:** threat profile, attribution, capability

### Campaign
**Meaning:** A coordinated set of intrusions by one actor toward one objective over a bounded period.
**Usage:** "Treat these three breaches as one campaign with shared tooling and timing."
**Related:** activity cluster, Diamond Model, threat profile

### Malware family
**Meaning:** A lineage of related malicious programs sharing code, configuration, or infrastructure, tracked across variants.
**Usage:** "A new variant of the same malware family still matched our behavioural profile."
**Related:** procedure, tooling, IOC

### Toolset (arsenal)
**Meaning:** The collection of malware, utilities, and legitimate tools an actor is observed using.
**Usage:** "The shared toolset is stronger evidence than the shared hosting provider."
**Related:** malware family, attribution, procedure

### Domain Generation Algorithm (DGA)
**Meaning:** Malware logic generating many candidate command-and-control domains from a seed, resisting blocklists.
**Usage:** "Sinkholing the DGA seed revealed victims we had no other telemetry for."
**Related:** C2 infrastructure, computed indicator, DNS

### C2 infrastructure tracking
**Meaning:** Monitoring an actor's servers, domains, and certificates over time to anticipate and disrupt future operations.
**Usage:** "C2 infrastructure tracking showed a fresh panel two days before the next wave."
**Related:** DGA, campaign, Diamond Model

### Indicator decay (expiry)
**Meaning:** Indicators losing relevance as infrastructure is burned, reused by others, or reassigned to benign owners.
**Usage:** "Indicator decay is why that IP still on the blocklist now fronts a hospital."
**Related:** feed ingestion, TIP, IOC

### Collection (intel collection)
**Meaning:** The tasking and gathering of raw material from sources such as OSINT, sensors, partners, and exchanges.
**Usage:** "Collection gaps on mobile telemetry limit what this report can claim."
**Related:** OSINT, PIR, raw reporting

### Capability assessment
**Meaning:** Judgement of what an actor is technically able to do, based on tooling, training, and operational history.
**Usage:** "Capability assessment puts them in the top tier for custom exploits."
**Related:** intent assessment, actor profile, attribution

### Intent assessment
**Meaning:** Judgement of what an actor aims to achieve (espionage, crime, disruption, or coercion) from targeting and behaviour.
**Usage:** "Intent assessment matters more than their exploit list for our prioritisation."
**Related:** capability assessment, strategic intelligence, PIR

### Contextualisation (relevant intel)
**Meaning:** Filtering global intelligence down to what touches your assets, sectors, identities, and region.
**Usage:** "Contextualisation cut a 10,000-indicator feed to the forty that could reach us."
**Related:** finished intelligence, PIR, watchlist

### Retroactive search (intel sweep)
**Meaning:** Searching historical telemetry for newly received indicators or TTPs to find missed compromise.
**Usage:** "Run a retroactive search on the new hashes before assuming we are clean."
**Related:** threat hunting, IOC, TIP

### Threat advisory (intel report)
**Meaning:** A published report describing an actor, campaign, or vulnerability with recommended mitigations.
**Usage:** "The advisory's detection section mapped cleanly to our existing Sigma rules."
**Related:** finished intelligence, TLP, dissemination

### CTI cycle
**Meaning:** The intelligence loop of direction, collection, processing, analysis, and dissemination.
**Usage:** "We stall at dissemination: great analysis that never reaches the SOC."
**Related:** PIR, collection, feedback

### Tasking (intel tasking)
**Meaning:** Assigning a specific question, target, or collection effort to an analyst or source in response to a requirement.
**Usage:** "Tasking is out for this actor's infrastructure; report back by Friday."
**Related:** PIR, CTI cycle, collection

### Dissemination
**Meaning:** Delivering intelligence to the right audience, at the right classification, in a usable form and time.
**Usage:** "Dissemination failed when the TLP:AMBER report went to a public ticket."
**Related:** TLP, finished intelligence, ISAC
