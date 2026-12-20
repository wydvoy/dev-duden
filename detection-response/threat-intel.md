# Threat Intelligence

### Threat intelligence (TI, CTI)
**Meaning:** Evidence-based knowledge about adversary capabilities, intentions, and behaviour that decisions about defence can act on.
**Usage:** "Threat intelligence told us to prioritise phishing-resistant MFA over another firewall rule."
**Related:** IOC, TTP, finished intelligence
**Plain:** Knowledge backed by evidence about what attackers can do, what they want and how they behave, which defenders can use to decide where to protect.
**Simple:** A sports team studies videos of its next opponent, learns they always attack down the left side, and guards there.

### Strategic intelligence
**Meaning:** Long-term assessment of geopolitical, criminal, and technological trends used by leadership for risk decisions.
**Usage:** "The strategic briefing shaped next year's budget, not tonight's alert queue."
**Related:** operational intelligence, tactical intelligence, PIR
**Plain:** Long-range assessment of political, criminal and technology trends that leaders use to decide which risks matter most.
**Simple:** A city studies years of weather trends and decides to build higher flood walls over the next decade.

### Operational intelligence
**Meaning:** Mid-term analysis of specific actors and campaigns (their targets, tools, and timelines) guiding proactive defence.
**Usage:** "Operational intelligence linked the three intrusions to one campaign we had missed."
**Related:** strategic intelligence, campaign, threat profile
**Plain:** Analysis of specific attacker groups and their campaigns (who they target, what tools they use, when they act) to help defenders prepare ahead.
**Simple:** Police learn one burglary gang hits jewelry stores on Fridays using vans, so they watch those stores that day.

### Tactical intelligence
**Meaning:** Immediate, technical detail such as IOCs and TTPs that defenders can apply in rules and hunts today.
**Usage:** "Tactical intelligence gave us the hash and the C2 domain to hunt for this morning."
**Related:** IOC, TTP, feed ingestion
**Plain:** Immediate technical details, like specific file fingerprints, addresses or attacker methods, that defenders can put into alerts and searches right away.
**Simple:** A neighbor texts: the thief drives a red van with this plate. You can watch for it today.

### Indicator of compromise (IOC)
**Meaning:** An observed artefact (hash, domain, IP, URL, mutex) believed associated with malicious activity.
**Usage:** "That domain is an IOC from last month's report, so retro-hunt the DNS logs."
**Related:** atomic indicator, TTP, indicator decay
**Plain:** A specific trace, such as a file fingerprint, web address or network address, believed to be linked to attacker activity.
**Simple:** A muddy boot print matching the burglar's shoe is found by your back door.

### Atomic indicator
**Meaning:** A single, directly observable value such as a file hash, IP address, or domain, as distinct from behavioural patterns.
**Usage:** "Atomic indicators expire fast; the new infrastructure will not match tomorrow's list."
**Related:** IOC, computed indicator, watchlist
**Plain:** A single value you can check directly, such as a file fingerprint, network address or web address, as opposed to a pattern of behavior.
**Simple:** A car's license plate. Spot that exact plate and you have a match; swap the plate and the match disappears.

### Computed indicator
**Meaning:** An indicator derived from analysis, such as a probable DGA seed, a JA3 fingerprint, or a fuzzy hash.
**Usage:** "A computed indicator on the TLS fingerprint grouped hosts the domain list missed."
**Related:** atomic indicator, IOC, C2 infrastructure
**Plain:** A clue produced by analysis rather than seen directly, such as a fingerprint of how a program connects, or a fuzzy match that catches similar files.
**Simple:** Instead of a thief's name, detectives describe their unusual handwriting, which still matches notes signed with fake names.

### Behavioural indicator
**Meaning:** A pattern of actions (techniques and sequences) used as evidence of an actor rather than a single artefact.
**Usage:** "Blocking the hash is pointless; the behavioural indicator is the process injection sequence."
**Related:** TTP, technique, hunting
**Plain:** A pattern of actions done in a certain order, used as evidence of an attacker, rather than a single file or address.
**Simple:** The burglar always cuts the phone line, then enters through the kitchen window. That habit gives them away whatever shoes they wear.

### Tactics, Techniques, and Procedures (TTPs)
**Meaning:** The combined why, how, and specific execution methods an adversary uses, described at increasing detail.
**Usage:** "Their TTPs are stable even when the malware family changes every campaign."
**Related:** tactic, technique, procedure
**Plain:** Describes an attacker at three levels of detail: why they act (the goal), how they act (the method), and exactly how they carry it out.
**Simple:** A pickpocket's goal is your wallet, the method is distraction, and the exact move is bumping you while asking for directions.

### Tactic (ATT&CK)
**Meaning:** The short-term goal an adversary seeks at one phase, such as persistence or lateral movement.
**Usage:** "Map the observation to a tactic first, then drill into the technique."
**Related:** technique, ATT&CK, kill chain
**Plain:** The short-term goal an attacker is trying to reach at one stage, such as keeping access after a restart or moving on to other machines.
**Simple:** Right now the burglar's only goal is staying hidden inside the house overnight, whatever trick they use to do it.

### Technique (ATT&CK)
**Meaning:** The specific method used to achieve a tactic, catalogued in MITRE ATT&CK with sub-techniques.
**Usage:** "The technique was T1055 process injection, sub-technique .001 for DLL injection."
**Related:** tactic, procedure, ATT&CK mapping
**Plain:** The specific method an attacker uses to reach a tactic (a short-term goal), listed in a public catalog called MITRE ATT&CK, which also splits methods into finer variations.
**Simple:** Goal: get into the house. Method: climb through a window, with finer versions like the ground-floor window or the bathroom window.

### Procedure
**Meaning:** The concrete implementation of a technique in a specific intrusion: exact commands, tools, and settings.
**Usage:** "Two actors share the technique; the procedure, down to the flags, is what fingerprinted this one."
**Related:** technique, TTP, attribution
**Plain:** Exactly how a method was carried out in one specific attack: the precise steps, tools and settings used.
**Simple:** Two cooks both fry eggs, but only one adds a pinch of paprika and flips twice. That exact routine reveals who cooked.

### MITRE ATT&CK framework
**Meaning:** A public knowledge base describing adversary behaviour as tactics and techniques, used for mapping coverage and sharing findings.
**Usage:** "Tag every finding with the ATT&CK framework IDs so other teams can reproduce it."
**Related:** tactic, technique, Diamond Model
**Plain:** A public catalog describing attacker behavior as goals and methods, which teams use to check which behaviors they can detect and to share findings in common terms.
**Simple:** A shared field guide numbers every bird species, so birdwatchers anywhere can report exactly which bird they saw.

### ATT&CK Enterprise matrix
**Meaning:** The ATT&CK matrix covering Windows, macOS, Linux, cloud, and network behaviours in enterprise intrusions.
**Usage:** "The Enterprise matrix is the right view for this SaaS-and-endpoint estate."
**Related:** MITRE ATT&CK framework, coverage map, technique
**Plain:** The part of the ATT&CK catalog covering attacker behavior on Windows, macOS and Linux computers, cloud services and networks inside organizations.
**Simple:** A field guide chapter just for city birds, separate from the chapters on ocean or mountain birds.

### Threat actor
**Meaning:** The individual, group, or state organisation behind a set of intrusions, characterised by capability and intent.
**Usage:** "We track the actor by tooling and targeting, not by the name in the press release."
**Related:** APT, activity cluster, attribution
**Plain:** The person, group or government organization behind a set of attacks, described by what it can do and what it wants.
**Simple:** Police link a string of bank robberies to one crew, noting their skills and what they are after, such as cash.

### Advanced Persistent Threat (APT)
**Meaning:** A well-resourced, patient actor (often state-sponsored) conducting long-term targeted intrusions for strategic objectives.
**Usage:** "Calling every noisy scanner an APT inflates the threat and wastes the on-call night."
**Related:** threat actor, campaign, strategic intelligence
**Plain:** A well-funded, patient attacker, often backed by a government, that breaks into chosen targets and stays for a long time to reach big strategic goals.
**Simple:** A spy spends years quietly working inside a rival company, copying plans bit by bit, instead of grabbing cash and running.

### Activity cluster (threat group cluster)
**Meaning:** A grouping of intrusions believed to share an operator based on overlapping infrastructure, tooling, and behaviour.
**Usage:** "Treat them as one activity cluster until infrastructure proves two operators."
**Related:** threat actor, attribution, campaign
**Plain:** Attacks grouped together because they seem to share the same operator, based on overlapping servers, tools and behavior.
**Simple:** Several break-ins used the same getaway car and the same lock trick, so police file them together as one gang.

### Actor alias (synonym tracking)
**Meaning:** Different names (vendor, government, or community) assigned to the same group, tracked to avoid double-counting.
**Usage:** "Check the alias table first; two feeds may be reporting the same actor under different names."
**Related:** activity cluster, attribution, OSINT
**Plain:** Different names that companies, governments or communities give the same attacker group, kept in a list so one group isn't counted twice.
**Simple:** One band is called by different names in two magazines. Your notes link both names so you don't count it twice.

### Attribution
**Meaning:** Judging who conducted an intrusion, weighing tooling, infrastructure, targeting, timing, and corroborating sources.
**Usage:** "Attribution to that group is plausible, not proven, on current evidence."
**Related:** activity cluster, confidence level, Diamond Model
**Plain:** Judging who carried out an attack by weighing the tools, servers, chosen targets, timing and other sources that back each other up.
**Simple:** Detectives weigh the getaway car, the stolen items and the timing to decide which gang most likely robbed the store.

### Attribution caveat
**Meaning:** An explicit uncertainty (false flags, shared tools, borrowed infrastructure) limiting how strongly an attribution should be stated.
**Usage:** "Add the attribution caveat: shared commodity malware weakens the conclusion."
**Related:** confidence level, source reliability, finished intelligence
**Plain:** A stated uncertainty, like faked clues, tools shared by many groups, or borrowed servers, that limits how strongly a claim about who did an attack should be made.
**Simple:** The note is in Tom's handwriting, but anyone could copy it, so the teacher says probably Tom, not definitely Tom.

### Confidence level (intel confidence)
**Meaning:** A calibrated statement of how likely a judgement is correct, separate from how reliable the source is.
**Usage:** "High confidence on the technique, low confidence on the actor behind it."
**Related:** attribution caveat, source reliability grading, attribution
**Plain:** A careful statement of how likely a judgment is to be right, kept separate from how trustworthy the source of the information is.
**Simple:** A trusted sensor reports a vague shape in the clouds. You fully trust the sensor, yet say you are only half sure it will rain.

### Source reliability grading
**Meaning:** Rated schemes, such as the Admiralty System, scoring source track record and information credibility independently.
**Usage:** "Source reliability was B and credibility 2: usually reliable, probably true."
**Related:** confidence level, OSINT, raw reporting
**Plain:** Rating schemes, such as the Admiralty System, that score two things separately: the source's track record, and how believable this particular piece of information is.
**Simple:** A friend who's usually right tells you a rumor that sounds unlikely. You rate the friend high and the rumor low.

### Intelligence feed
**Meaning:** A subscription or open stream delivering indicators, reports, or actor tracking in machine- or human-readable form.
**Usage:** "That feed is great for ransomware infrastructure and useless for everything else."
**Related:** commercial provider, TIP, feed ingestion
**Plain:** A paid or free stream that keeps delivering threat clues, reports or attacker tracking, in a form people or programs can read.
**Simple:** A news app sends weather alerts all day, some for you to read and some your smart thermostat reads itself.

### Commercial threat intelligence provider
**Meaning:** A vendor selling curated feeds, reports, and actor tracking beyond what open sources provide.
**Usage:** "The commercial provider earns its keep on private victim telemetry we cannot see."
**Related:** intelligence feed, OSINT, TIP
**Plain:** A company that sells selected threat clue streams, reports and attacker tracking that go beyond what free public sources offer.
**Simple:** Paying for a premium weather service that has its own private sensors the free apps don't have.

### Open-source intelligence (OSINT)
**Meaning:** Intelligence collected from publicly available sources such as websites, social media, forums, and breach dumps.
**Usage:** "OSINT found the leaked credentials before any commercial feed did."
**Related:** dark-web monitoring, source reliability, collection
**Plain:** Intelligence gathered from publicly available places, such as websites, social media, forums and dumps of leaked data.
**Simple:** A reporter learns a company's plans just by reading its job ads and its staff's public posts.

### Dark-web monitoring
**Meaning:** Watching invite-only and anonymised marketplaces and forums for leaked data, credentials, and trade chatter.
**Usage:** "Dark-web monitoring caught our stolen session tokens listed for sale."
**Related:** OSINT, leak detection, credential exposure
**Plain:** Watching hidden, invite-only and anonymous online markets and forums for leaked data, stolen passwords and talk about trading them.
**Simple:** A shop owner browses secondhand markets and spots their own stolen bikes listed for sale.

### STIX (Structured Threat Information eXpression)
**Meaning:** A standard language and serialisation for describing threat actors, malware, indicators, and relationships machine-readably.
**Usage:** "Publish the report as STIX so partner platforms can ingest it without manual retyping."
**Related:** TAXII, STIX domain object, TIP
**Plain:** A standard format for describing attackers, harmful software, clues and how they relate, written so computers can read and exchange it.
**Simple:** Every recipe uses the same card layout, so any kitchen app can import it without someone retyping it.

### TAXII (Trusted Automated eXchange of Indicator Information)
**Meaning:** An application protocol for exchanging STIX objects between systems over HTTPS.
**Usage:** "The TAXII server pushes new objects hourly instead of emailing spreadsheets."
**Related:** STIX, information sharing, feed ingestion
**Plain:** A set of rules for sending STIX-format threat information between computer systems over secure web connections.
**Simple:** A delivery service carries those standard recipe cards between kitchens automatically, instead of people emailing them around.

### STIX Domain Object (SDO)
**Meaning:** A typed STIX entity such as Threat Actor, Malware, Indicator, or Attack Pattern, linked by relationship objects.
**Usage:** "Model the campaign as an SDO and link every indicator to it."
**Related:** STIX, TAXII, campaign
**Plain:** One labeled entry in STIX, such as an attacker, a harmful program, a clue or an attack method, connected to other entries by separate link records.
**Simple:** A family tree where each card is a person, and separate strings show who is whose parent or sibling.

### Traffic Light Protocol (TLP)
**Meaning:** A marking scheme (CLEAR, GREEN, AMBER, RED) controlling how widely intelligence may be shared.
**Usage:** "That report is TLP:AMBER, so it stays inside the partner community."
**Related:** dissemination, STIX, information sharing
**Plain:** A color label (CLEAR, GREEN, AMBER or RED) on shared threat information that says how widely it may be passed on.
**Simple:** A note marked red stays with the people in the room; one marked clear can be pinned on any noticeboard.

### Diamond Model of Intrusion Analysis
**Meaning:** An analytic model relating adversary, infrastructure, capability, and victim in each intrusion event.
**Usage:** "Diamond Model pivoting showed the same infrastructure served two victim sets."
**Related:** attribution, activity cluster, campaign
**Plain:** A way of analyzing each attack event by linking four parts: the attacker, the servers they used, their tools or skills, and the victim.
**Simple:** For each robbery, police connect four things: the robber, the getaway car, the tools used, and the store that was hit.

### Cyber Kill Chain
**Meaning:** A staged model (recon through actions on objectives) describing the phases of an intrusion and where to break it.
**Usage:** "We broke the kill chain at delivery because the gateway rewrote the attachment."
**Related:** tactic, Diamond Model, intrusion phases
**Plain:** A model that splits an attack into stages, from scouting the target through reaching the final goal, showing points where defenders can stop it.
**Simple:** A burglar scouts the house, picks a door, gets in, then grabs valuables. Lock that door and the rest never happens.

### Threat Intelligence Platform (TIP)
**Meaning:** A system to ingest, deduplicate, expire, and distribute indicators and reports into security tools.
**Usage:** "The TIP expired dead indicators so the SIEM stopped alerting on last year's IPs."
**Related:** feed ingestion, STIX, watchlist
**Plain:** A system that collects threat clues and reports, removes duplicates, retires old ones and sends them out to other security tools.
**Simple:** A mailroom sorts incoming warning notices, throws out duplicates and expired ones, and delivers the rest to each guard post.

### Feed ingestion
**Meaning:** Importing a feed into the TIP or SIEM through mapping, confidence scoring, expiry, and deduplication.
**Usage:** "Feed ingestion without expiry turns your watchlists into a false-positive factory."
**Related:** TIP, indicator decay, STIX
**Plain:** Bringing a threat clue stream into a security system by matching its fields, scoring how trusted each clue is, setting expiry dates and removing duplicates.
**Simple:** Groceries arrive: you note each item's use-by date, toss duplicates, and shelve the rest where they belong.

### Information Sharing and Analysis Center (ISAC)
**Meaning:** A sector community that shares threats and indicators among members under agreed handling rules.
**Usage:** "The ISAC alert was our first warning, two days before vendor reporting."
**Related:** TLP, TAXII, dissemination
**Plain:** A community of organizations in the same industry that share threats and clues with each other under agreed rules for handling them.
**Simple:** Banks in one town share a group chat warning each other about a scam caller, agreeing not to post it publicly.

### Priority Intelligence Requirement (PIR)
**Meaning:** A decision-driving question intelligence must answer, prioritised by leadership for collection and analysis.
**Usage:** "The PIR is whether the actor can reach the payment network, not another hash list."
**Related:** strategic intelligence, tasking, finished intelligence
**Plain:** A key question that intelligence must answer to support a decision, chosen and ranked by leaders to steer what gets gathered and studied.
**Simple:** A coach asks scouts one thing: can the rival's fastest player get past our defense? The scouts focus on that.

### Finished intelligence
**Meaning:** Analysed, contextualised product delivered to a decision-maker, as opposed to raw collected data.
**Usage:** "Finished intelligence says what it means for us, not just what was observed."
**Related:** PIR, dissemination, confidence level
**Plain:** Information that has been analyzed and put in context, then delivered to a decision-maker, as opposed to raw collected data.
**Simple:** Instead of handing you a pile of weather readings, the forecaster says rain will hit your town tomorrow afternoon.

### Raw reporting (unprocessed intelligence)
**Meaning:** Collected material before analysis, corroboration, or grading, carrying the lowest inherent trust.
**Usage:** "That is raw reporting from a single forum post; do not brief it as fact."
**Related:** source reliability, OSINT, finished intelligence
**Plain:** Collected material that hasn't yet been analyzed, cross-checked or rated, so it deserves the least trust.
**Simple:** A single stranger's comment online says the store is closing. Nobody has checked it yet.

### Threat profile
**Meaning:** A structured summary of an actor or campaign: targets, tools, TTPs, infrastructure, and expected behaviour.
**Usage:** "Update the threat profile with the new persistence technique before the hunt."
**Related:** actor profile, campaign, operational intelligence
**Plain:** An organized summary of an attacker or campaign: who they target, their tools and methods, the servers they use, and how they're expected to behave.
**Simple:** A scouting sheet on the rival team: who they usually attack, their favorite plays, and what they'll likely try next.

### Actor profile
**Meaning:** A profile centred on the operator: motivation, capability, resources, sophistication, and constraints.
**Usage:** "The actor profile suggests opportunistic crime, not a patient espionage operation."
**Related:** threat profile, attribution, capability
**Plain:** A profile focused on the attacker themselves: their motives, skills, resources, sophistication and the limits on what they can do.
**Simple:** A detective's notes on a suspect: wants money, knows locks well, works alone, can't drive.

### Campaign
**Meaning:** A coordinated set of intrusions by one actor toward one objective over a bounded period.
**Usage:** "Treat these three breaches as one campaign with shared tooling and timing."
**Related:** activity cluster, Diamond Model, threat profile
**Plain:** A coordinated set of attacks by one attacker aimed at one goal during a limited period of time.
**Simple:** One gang robs three jewelry stores in a single month, all to gather enough gold for one big sale.

### Malware family
**Meaning:** A lineage of related malicious programs sharing code, configuration, or infrastructure, tracked across variants.
**Usage:** "A new variant of the same malware family still matched our behavioural profile."
**Related:** procedure, tooling, IOC
**Plain:** A line of related harmful programs that share code, settings or servers, tracked across their many versions.
**Simple:** Each year's flu strain is a little different, yet doctors still recognize it as the same flu.

### Toolset (arsenal)
**Meaning:** The collection of malware, utilities, and legitimate tools an actor is observed using.
**Usage:** "The shared toolset is stronger evidence than the shared hosting provider."
**Related:** malware family, attribution, procedure
**Plain:** The collection of harmful programs, utilities and ordinary legitimate tools an attacker has been seen using.
**Simple:** A burglar's bag holds a crowbar, a flashlight and an ordinary screwdriver anyone could buy.

### Domain Generation Algorithm (DGA)
**Meaning:** Malware logic generating many candidate command-and-control domains from a seed, resisting blocklists.
**Usage:** "Sinkholing the DGA seed revealed victims we had no other telemetry for."
**Related:** C2 infrastructure, computed indicator, DNS
**Plain:** Logic inside harmful software that creates many possible server addresses from a starting value, so blocking a fixed list of them is hard.
**Simple:** Two spies use the same codebook to pick a new meeting café each day, so watching yesterday's café catches nobody.

### C2 infrastructure tracking
**Meaning:** Monitoring an actor's servers, domains, and certificates over time to anticipate and disrupt future operations.
**Usage:** "C2 infrastructure tracking showed a fresh panel two days before the next wave."
**Related:** DGA, campaign, Diamond Model
**Plain:** Watching an attacker's control servers, web addresses and security certificates over time to predict and disrupt their next operations.
**Simple:** Police watch a gang's known hideouts and rented garages, spotting a new one before the next heist.

### Indicator decay (expiry)
**Meaning:** Indicators losing relevance as infrastructure is burned, reused by others, or reassigned to benign owners.
**Usage:** "Indicator decay is why that IP still on the blocklist now fronts a hospital."
**Related:** feed ingestion, TIP, IOC
**Plain:** Threat clues become less useful over time as attackers abandon servers, others reuse them, or the addresses pass to harmless new owners.
**Simple:** A burglar's old phone number gets reassigned to a grandma. Flagging calls from it now just bothers her.

### Collection (intel collection)
**Meaning:** The tasking and gathering of raw material from sources such as OSINT, sensors, partners, and exchanges.
**Usage:** "Collection gaps on mobile telemetry limit what this report can claim."
**Related:** OSINT, PIR, raw reporting
**Plain:** Assigning and gathering raw material from sources like public websites, sensors, partners and sharing groups.
**Simple:** A reporter sends helpers to gather clippings, photos and tips from libraries, neighbors and other newspapers.

### Capability assessment
**Meaning:** Judgement of what an actor is technically able to do, based on tooling, training, and operational history.
**Usage:** "Capability assessment puts them in the top tier for custom exploits."
**Related:** intent assessment, actor profile, attribution
**Plain:** A judgment of what an attacker is technically able to do, based on their tools, training and past operations.
**Simple:** Scouts judge a rival team can score from long range because they've done it in past games.

### Intent assessment
**Meaning:** Judgement of what an actor aims to achieve (espionage, crime, disruption, or coercion) from targeting and behaviour.
**Usage:** "Intent assessment matters more than their exploit list for our prioritisation."
**Related:** capability assessment, strategic intelligence, PIR
**Plain:** A judgment of what an attacker wants (spying, money, disruption or pressure), drawn from whom they target and how they behave.
**Simple:** A stranger keeps photographing the bank's vault door, not its decorations, so you guess they want the money.

### Contextualisation (relevant intel)
**Meaning:** Filtering global intelligence down to what touches your assets, sectors, identities, and region.
**Usage:** "Contextualisation cut a 10,000-indicator feed to the forty that could reach us."
**Related:** finished intelligence, PIR, watchlist
**Plain:** Filtering worldwide threat information down to what affects your own systems, industry, accounts and region.
**Simple:** Out of all the world's weather news, you keep only the storm warning for your own town.

### Retroactive search (intel sweep)
**Meaning:** Searching historical telemetry for newly received indicators or TTPs to find missed compromise.
**Usage:** "Run a retroactive search on the new hashes before assuming we are clean."
**Related:** threat hunting, IOC, TIP
**Plain:** Searching old records for newly learned clues or attacker methods, to find attacks that were missed when they happened.
**Simple:** After learning a burglar's van plate, you rewind last month's doorbell camera footage to see if it drove by.

### Threat advisory (intel report)
**Meaning:** A published report describing an actor, campaign, or vulnerability with recommended mitigations.
**Usage:** "The advisory's detection section mapped cleanly to our existing Sigma rules."
**Related:** finished intelligence, TLP, dissemination
**Plain:** A published report describing an attacker, campaign or weakness, along with recommended steps to reduce the risk.
**Simple:** A city notice warns renters about a deposit scam and suggests meeting landlords in person before paying.

### CTI cycle
**Meaning:** The intelligence loop of direction, collection, processing, analysis, and dissemination.
**Usage:** "We stall at dissemination: great analysis that never reaches the SOC."
**Related:** PIR, collection, feedback
**Plain:** The repeating loop of intelligence work: deciding what to find out, gathering material, preparing it, analyzing it, and delivering the results.
**Simple:** A school paper picks a question, collects interviews, sorts notes, writes the article, prints it, then readers' questions pick the next story.

### Tasking (intel tasking)
**Meaning:** Assigning a specific question, target, or collection effort to an analyst or source in response to a requirement.
**Usage:** "Tasking is out for this actor's infrastructure; report back by Friday."
**Related:** PIR, CTI cycle, collection
**Plain:** Assigning a specific question, target or gathering job to an analyst or source because a need for that information was raised.
**Simple:** An editor tells one reporter: find out who owns the empty factory by Friday.

### Dissemination
**Meaning:** Delivering intelligence to the right audience, at the right classification, in a usable form and time.
**Usage:** "Dissemination failed when the TLP:AMBER report went to a public ticket."
**Related:** TLP, finished intelligence, ISAC
**Plain:** Delivering intelligence to the right people, with the right sharing limits, in a usable form and in time to act on it.
**Simple:** A storm warning reaches the harbor captain before boats leave, as one simple message, not a spreadsheet of readings.

### domain and IP reputation (reputation score)
**Meaning:** A score or verdict on how trustworthy a domain or IP address is, built from observed behaviour such as spam, malware hosting, age and blocklist appearances. Used to enrich alerts and to block or flag connections.
**Usage:** "The domain is two days old with bad reputation on every feed, so block it at the proxy."
**Related:** threat intelligence feed, IOC, blocklist, enrichment
**Plain:** A rating of how safe or risky a website address or internet address seems, based on past bad behaviour linked to it.
**Simple:** Like a restaurant's hygiene rating that warns you before you walk in.

### nation-state actor (state-sponsored threat actor)
**Meaning:** A threat actor that works for, or is backed by, a government, typically pursuing espionage, sabotage or strategic goals with significant resources, patience and custom tooling. Often tracked as APT groups.
**Usage:** "The TTPs and the targeting of the energy sector point to a nation-state actor, not a ransomware crew."
**Related:** APT, threat actor, attribution, TTPs
**Plain:** Hackers who work for or are supported by a government, usually spying or causing disruption with lots of money and time behind them.
**Simple:** Like professional spies sent by a country, rather than a lone burglar looking for quick cash.

### Pyramid of Pain
**Meaning:** A model ranking indicator types by how much it costs an attacker when defenders detect them: hash values at the easy base, then IPs, domains, network and host artifacts, tools, and TTPs at the painful top. Guides teams toward behaviour-based detection.
**Usage:** "Blocking hashes is the bottom of the Pyramid of Pain; detect the credential dumping technique instead."
**Related:** IOC, TTPs, detection engineering, MITRE ATT&CK
**Plain:** A model showing that blocking an attacker's easily changed clues barely bothers them, while detecting their habits and methods forces them to change a lot.
**Simple:** Changing a burglar's mask is easy; changing how they always pick locks is hard, so watching for their lock-picking hurts them most.

### VirusTotal
**Meaning:** A public online service that scans files, URLs, domains and IP addresses with dozens of antivirus engines and reputation sources, and links related samples and infrastructure. Analysts use it to check and pivot on indicators; uploads are visible to other users.
**Usage:** "Don't upload the customer's document to VirusTotal; just look up the hash."
**Related:** IOC, malware analysis, domain and IP reputation, file hash
**Plain:** A public website that checks a file or web address against many antivirus programs at once and shows what each one thinks.
**Simple:** Like getting a second, third and fiftieth opinion from different doctors on the same X-ray in one go.
