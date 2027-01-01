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

### WHOIS (domain registration lookup)
**Meaning:** A query protocol and record set returning registration details for domains and IP blocks, such as registrar, creation date and name servers. Analysts pivot on these fields to link attacker infrastructure, though privacy redaction and RDAP increasingly limit what is visible.
**Usage:** "The phishing domain was registered two days ago through the same registrar and name servers as last month's campaign, per WHOIS."
**Related:** C2 infrastructure tracking, Threat intelligence (TI, CTI), IOC Extraction, Attribution
**Plain:** A public lookup that shows who registered a website name, when, and through which company. Investigators use it to connect suspicious websites to each other.
**Simple:** Like looking up a car's licence plate to see when it was registered and at which dealership.

### estimative language (words of estimative probability, WEP)
**Meaning:** Standardized wording such as 'unlikely', 'likely' and 'almost certainly' mapped to defined probability ranges, often paired with a confidence level. It keeps intelligence judgments consistent and prevents readers from interpreting vague words differently.
**Usage:** "Write 'likely' only if you mean 55 to 80 percent, and state confidence separately."
**Related:** Threat intelligence (TI, CTI), Attribution, Attribution caveat
**Plain:** Agreed words for how sure an analyst is, where each word stands for a set range of chances. Everyone then reads 'likely' the same way.
**Simple:** Like a weather forecast always meaning 70 percent when it says 'rain likely', not whatever the presenter feels.

### false flag (attribution deception)
**Meaning:** Deliberately planted evidence, such as foreign-language strings, borrowed tools or reused infrastructure, intended to make an attack look like the work of a different actor. It is why attribution weighs many independent signals rather than single artifacts.
**Usage:** "The foreign-language comments in the code could be a false flag; the infrastructure overlaps tell a different story."
**Related:** Attribution, Attribution caveat, Diamond Model of Intrusion Analysis
**Plain:** Fake clues left on purpose so an attack gets blamed on someone else. Investigators therefore check many separate clues before naming who did it.
**Simple:** Like a burglar leaving someone else's dropped glove at the scene so police chase the wrong person.

### malware configuration extraction (config extraction)
**Meaning:** Recovering a sample's embedded settings, such as C2 addresses, encryption keys, campaign IDs and mutex names, usually by decrypting a config blob with family-specific parsers. Extracted configs feed blocklists and track campaigns across thousands of samples.
**Usage:** "Run the config extractor on the new batch and push any fresh C2 domains to the blocklist."
**Related:** IOC Extraction, C2 infrastructure tracking, YARA rule, malware family
**Plain:** Pulling the hidden settings out of a harmful program, such as which servers it calls home to. Defenders then block those servers.
**Simple:** Like finding the address book inside a captured spy's coat to learn who they report to.

### OpenCTI
**Meaning:** An open-source threat intelligence platform that stores, links and visualizes intelligence as a knowledge graph based on the STIX 2.1 model. Connectors import feeds, enrich observables and export to SIEMs and other tools.
**Usage:** "Import the vendor report into OpenCTI so the new actor is linked to its known malware and infrastructure."
**Related:** Threat Intelligence Platform (TIP), STIX (Structured Threat Information eXpression), TAXII, MISP
**Plain:** A free program where security teams collect what they know about attackers and see how attackers, tools and targets connect.
**Simple:** Like a detective's wall of photos and strings, but kept on a computer and updated automatically from many sources.

### fuzzy hashing (ssdeep, TLSH)
**Meaning:** Hashing that produces similar outputs for similar inputs, so files that differ slightly, like recompiled or repacked malware variants, can be matched by a similarity score. ssdeep uses context-triggered piecewise hashing; TLSH uses locality-sensitive hashing.
**Usage:** "The SHA-256 is new, but ssdeep scores 92 against last month's loader; same family."
**Related:** similarity hashing, imphash (import hash), Hash (digest), Clustering (in hunts)
**Plain:** A way of fingerprinting files so that near-identical files get similar fingerprints, helping analysts spot slightly changed versions of known malware.
**Simple:** Recognising a song even when it's covered in a different key, because the tune is nearly the same.

### hacktivist
**Meaning:** An attacker, or group, motivated by political, social or ideological causes, who uses techniques like DDoS, defacement, data leaks and doxxing to draw attention or punish targets. Some hacktivist personas are fronts for state-linked operations.
**Usage:** "The DDoS lines up with the summit and a hacktivist channel claimed it within minutes."
**Related:** Threat actor, nation-state actor (state-sponsored threat actor), DDoS (distributed denial of service), Attribution
**Plain:** Someone who breaks into or disrupts computer systems to promote a political or social cause, rather than for money.
**Simple:** A protester who spray-paints a slogan on a company's sign instead of robbing the till.

### imphash (import hash)
**Meaning:** An MD5 hash of a Windows PE file's import table, the list of imported DLLs and functions in order. Malware built from the same source or toolkit often shares an imphash even when the file hash changes, so it helps cluster related samples.
**Usage:** "Different SHA-256s, same imphash across all twelve droppers; one builder made them."
**Related:** import table, PE format (Portable Executable), fuzzy hashing (ssdeep, TLSH), Clustering (in hunts)
**Plain:** A fingerprint made from the list of system functions a Windows program says it needs. Related malicious programs often share it even when other details change.
**Simple:** Recognising cakes from the same bakery because they always list the same unusual ingredients in the same order.

### infrastructure pivoting
**Meaning:** Expanding from one known malicious indicator, such as a domain or IP, to related attacker infrastructure using shared attributes like TLS certificates, passive DNS history, WHOIS details, hosting patterns or server fingerprints. It uncovers infrastructure before it is used.
**Usage:** "Pivoting on the cert serial found nine more domains on the same host, all registered last week."
**Related:** passive DNS (pDNS), Certificate Transparency, C2 infrastructure tracking, Pivot chain
**Plain:** Starting from one known bad web address and following shared clues to find the attacker's other addresses and servers.
**Simple:** Finding one fake shop, then spotting the same phone number on five other fake shops.

### initial access broker (IAB)
**Meaning:** A cybercriminal who breaks into organisations, for example via stolen VPN credentials or exploited edge devices, and sells that access to other criminals, often ransomware affiliates. They are a key specialised role in the cybercrime economy.
**Usage:** "The VPN login came from an account sold by an initial access broker two weeks before the ransomware."
**Related:** Initial access (initial access vector), ransomware-as-a-service (RaaS), ransomware, Threat actor
**Plain:** A criminal who breaks into companies' systems and then sells that way in to other criminals, instead of carrying out the attack themselves.
**Simple:** A thief who copies office keys and sells them to burglars rather than robbing the place.

### intrusion set
**Meaning:** In threat intelligence and STIX, a grouping of adversary behaviours, tools and infrastructure believed to be run by one organisation, even when the real-world actor behind it is unknown. Vendors often give the same intrusion set different names.
**Usage:** "We're tracking it as one intrusion set; attributing it to a country is a separate question."
**Related:** Threat actor, STIX (Structured Threat Information eXpression), Attribution, Diamond Model of Intrusion Analysis
**Plain:** A label for a group of related attacks that seem to come from the same attackers, even if nobody knows exactly who they are.
**Simple:** Police linking several burglaries by the same habits and tools before knowing the burglar's name.

### MISP (MISP threat sharing platform)
**Meaning:** An open-source threat intelligence platform for storing, correlating and sharing indicators and context as events with attributes, tags and galaxies, such as threat actor and ATT&CK clusters. It is widely used by CERTs, ISACs and sharing communities.
**Usage:** "Push the IOCs into MISP with the right TLP tag so the ISAC partners get them."
**Related:** Threat Intelligence Platform (TIP), Information Sharing and Analysis Center (ISAC), Indicator of compromise (IOC), STIX (Structured Threat Information eXpression)
**Plain:** A free tool that organisations use to store and share warning signs of attacks, like bad web addresses, with trusted partners.
**Simple:** A neighbourhood watch noticeboard where members pin descriptions of suspicious cars for everyone to see.

### passive DNS (pDNS)
**Meaning:** Historical DNS resolution data collected by sensors observing real DNS answers, recording which domains resolved to which IPs and when. Analysts use it to see past infrastructure, link domains sharing IPs and track changes attackers make.
**Usage:** "Passive DNS shows the domain pointed at the same IP as last year's phishing kit."
**Related:** infrastructure pivoting, DNS logs (DNS query logging), C2 infrastructure tracking, DGA (Domain Generation Algorithm)
**Plain:** A large history of which website names pointed to which internet addresses, and when. It helps link different suspicious websites to the same servers.
**Simple:** An old phone directory archive showing who lived at an address in past years.

### phishing kit
**Meaning:** A packaged set of fake login pages, scripts and configuration that lets criminals quickly deploy a phishing site imitating a real service, often with credential and MFA code relay. Kits are sold or shared, and their leftover files and fingerprints help defenders track campaigns.
**Usage:** "Same phishing kit as the last wave; the exfil script posts to an identical messaging bot."
**Related:** phishing (spear phishing), Threat actor, infrastructure pivoting, MFA (Multi-Factor Authentication)
**Plain:** A ready-made bundle of fake website pages and tools that scammers use to set up copycat login pages quickly.
**Simple:** A costume kit that lets anyone dress up as a delivery driver in minutes.

### ransomware-as-a-service (RaaS)
**Meaning:** A cybercrime business model where ransomware developers rent their malware, leak sites and payment infrastructure to affiliates who carry out intrusions, with ransom proceeds split between them. It lets many lower-skilled actors run sophisticated attacks.
**Usage:** "Different affiliates, same RaaS payload, so the TTPs vary even though the note looks identical."
**Related:** ransomware, initial access broker (IAB), Threat actor, ransomware response
**Plain:** A criminal scheme where makers of file-locking malware rent it out to other criminals and take a share of any ransom paid.
**Simple:** A franchise: head office supplies the brand and tools, local operators run the shops and pay a cut.

### takedown (domain or infrastructure takedown)
**Meaning:** Getting malicious domains, servers, accounts or content removed or disabled by contacting registrars, hosting providers, platforms or authorities with evidence of abuse. Takedowns disrupt phishing and malware campaigns, though attackers often move quickly to new infrastructure.
**Usage:** "File the takedown with the registrar now; the lookalike domain went live an hour ago."
**Related:** Sinkholing, phishing kit, infrastructure pivoting, Indicator blocking (blocklisting)
**Plain:** Asking the companies that host websites or register web addresses to shut down ones used for scams or attacks.
**Simple:** Reporting a fake shop sign to the landlord so they remove it from the building.

### threat landscape
**Meaning:** The overall picture of current threats relevant to a sector, region or organisation, covering active actors, techniques, vulnerabilities and trends. Teams use threat landscape assessments to set detection, control and investment priorities.
**Usage:** "The threat landscape for healthcare is mostly ransomware, so backups and EDR come first."
**Related:** Threat intelligence (TI, CTI), threat model, Risk Assessment, Threat actor
**Plain:** A big-picture view of the dangers a type of organisation currently faces online, used to decide what to protect first.
**Simple:** A weather forecast for crime in your neighbourhood: which risks are rising and what to lock first.

### defanging (IOC defanging)
**Meaning:** Rewriting a malicious address so it cannot be clicked or resolved by accident, for example hxxp and a dot in square brackets. Tools have to refang it, meaning restore it, before searching or blocking.
**Usage:** "Defang the domains before you paste them in chat, the preview bot already visited one."
**Related:** Indicator of compromise (IOC), Threat advisory (intel report), Dissemination
**Plain:** Changing a dangerous web address slightly so nobody can open it by mistake, while people can still read it.
**Simple:** Showing a snake in class only after its venom has been removed.

### abuse.ch (URLhaus, MalwareBazaar, ThreatFox)
**Meaning:** A long-running community project offering free threat data: URLhaus for malware links, MalwareBazaar for samples and ThreatFox for indicators. Its feeds are built into many security products.
**Usage:** "Look up the hash in MalwareBazaar, someone has probably tagged the family already."
**Related:** Intelligence feed, VirusTotal, MISP (MISP threat sharing platform), Indicator of compromise (IOC)
**Plain:** A free public service that collects dangerous links and harmful files, so others can block them.
**Simple:** A neighbourhood noticeboard where everyone pins photos of the current scams.

### GreyNoise
**Meaning:** A service that records which internet addresses scan or attack everyone at random, using a worldwide sensor network. Analysts use it to put aside background noise and focus on activity aimed at them.
**Usage:** "GreyNoise says that address scans the whole internet, so it is not about us, close it."
**Related:** Alert triage, alert enrichment, honeypot, port scanning (port scan)
**Plain:** A service that tells you whether a suspicious visitor bothers everyone on the internet or only you.
**Simple:** Learning that the leaflet in your letterbox went to the whole city, not just to you.

### bulletproof hosting (BPH)
**Meaning:** Hosting providers that knowingly ignore abuse reports and takedown requests, so criminals can run phishing, malware or C2 servers there. Blocking their network ranges can work better than reporting single servers.
**Usage:** "Abuse mails are pointless, that range is bulletproof hosting, block the whole network."
**Related:** takedown (domain or infrastructure takedown), C2 infrastructure tracking, fast flux, domain and IP reputation (reputation score)
**Plain:** Companies that rent servers to anyone and ignore all complaints about crime.
**Simple:** A landlord who never answers the police and advertises exactly that.

### fast flux (fast-flux DNS)
**Meaning:** Hiding a malicious server by changing the IP addresses behind its domain very often, usually across many compromised machines. Blocking single addresses fails, so defenders look for short TTLs and many unrelated addresses.
**Usage:** "Sixty addresses in an hour with tiny TTLs, that domain is fast flux, so block the name."
**Related:** passive DNS (pDNS), Botnet, Domain Generation Algorithm (DGA), DNS hunting
**Plain:** A criminal website constantly changes the computer it runs on, so blocking one computer does not help.
**Simple:** A shell game stall that moves to a new corner every few minutes under the same name.

### ORB network (operational relay box network, covert network)
**Meaning:** A mesh of compromised routers, IoT devices and rented servers that attackers, notably state-linked groups, use to relay traffic. Connections appear to come from ordinary local addresses that change often, which weakens IP-based blocking and attribution.
**Usage:** "The logins come from home routers in our own city, which fits an ORB network, so IP blocks won't last."
**Related:** Botnet, nation-state actor (state-sponsored threat actor), Attribution, Indicator decay (expiry)
**Plain:** Attackers route their traffic through many hijacked home devices, so it seems to come from ordinary people nearby.
**Simple:** Passing a letter through a dozen strangers' hands, so the postmark is always local.

### data leak site (DLS, ransomware leak site)
**Meaning:** A website, usually on Tor, where an extortion group names victims and publishes stolen data to force payment. A listing is a claim by criminals, so it should be verified before it is treated as fact.
**Usage:** "We are on their leak site with a countdown, now verify whether the sample files are really ours."
**Related:** double extortion, ransomware-as-a-service (RaaS), Dark-web monitoring, ransomware negotiation
**Plain:** A criminal web page that lists victims and threatens to publish their stolen files.
**Simple:** A blackmailer's shop window, with one sample photo and a ticking clock.

### observable
**Meaning:** Any item seen in data, such as an IP address, domain, hash, file name or email address, whether or not it is bad. It becomes an indicator only once there is a reason to tie it to malicious activity.
**Usage:** "Add all the addresses as observables, but don't mark them as IOCs until we've checked."
**Related:** IOC, artifact extraction (observable extraction), enrichment, sighting (STIX sighting)
**Plain:** Any detail you noticed, which may or may not turn out to matter.
**Simple:** Every license plate a witness wrote down is an observation. Only the getaway car's plate points to the crime.

### threat hunting vs threat intelligence
**Meaning:** Threat hunting searches your own systems for signs of attackers. Threat intelligence studies adversaries, their goals and methods, mostly from outside sources. Intelligence suggests what to hunt for, and hunt findings feed back into intelligence.
**Usage:** "Intel says the group abuses scheduled tasks, so hunting checks whether that's happening here."
**Related:** threat hunting, threat intelligence, hunting hypothesis, TTPs
**Plain:** Intelligence is learning about the attackers. Hunting is searching your own computers for them.
**Simple:** One person reads about how local pickpockets work. The other checks pockets and watches the crowd at your own event.

### threat bulletin (flash alert, CISA advisory)
**Meaning:** A short, time-sensitive notice about attacks happening now, with affected products, indicators and mitigations. The usual response is to check exposure, search logs for past signs, apply mitigations and record what was done.
**Usage:** "A flash alert just came in about our VPN model, check the version and search back thirty days."
**Related:** security advisory, KEV catalog (Known Exploited Vulnerabilities, CISA KEV), IOC, CERT
**Plain:** An urgent warning that attacks are under way, saying what to check and do.
**Simple:** A text alert about a storm heading your way: look at your windows now, not next week.

### exploited in the wild
**Meaning:** Said of a vulnerability that attackers are already using against real targets, not just in research. It raises patching priority sharply and means teams should also check whether they were hit before the patch.
**Usage:** "It's exploited in the wild, so patching isn't enough, look for signs of compromise too."
**Related:** KEV catalog (Known Exploited Vulnerabilities, CISA KEV), zero-day, proof-of-concept exploit (PoC), virtual patching
**Plain:** Real attackers are using this weak spot right now.
**Simple:** Not "this lock could be picked" but "burglars are picking this lock on your street this week".

### proof-of-concept exploit (PoC)
**Meaning:** Code or a description showing that a vulnerability can really be exploited. Once it is public, attempts usually become more likely, so defenders speed up patching and study it to learn what traces an attack would leave.
**Usage:** "A public PoC dropped this morning, expect scanning and move the patch window up."
**Related:** exploit, exploited in the wild, vulnerability, EPSS (Exploit Prediction Scoring System)
**Plain:** A demonstration that a weak spot can actually be used, which others may copy.
**Simple:** A video showing how to open a certain bike lock: you replace yours sooner, and you know what a thief would be doing.

### cybercriminal (financially motivated actor)
**Meaning:** An attacker or group after money, through ransomware, data extortion, fraud or selling access and stolen data. They tend to go for whatever pays with the least effort, which tells defenders which paths to harden and monitor first.
**Usage:** "This looks financially motivated, so expect them to go after backups and payment systems."
**Related:** ransomware affiliate, threat actor, business email compromise, MaaS (malware-as-a-service)
**Plain:** Someone who breaks into computers to make money.
**Simple:** A thief who takes the cash and the jewelry, not your diary, and picks the house with the easiest door.

### script kiddie
**Meaning:** A dismissive term for an unskilled attacker who runs ready-made tools without understanding them. Their activity is often noisy and easy to spot, but it can still cause real damage on unpatched or poorly configured systems.
**Usage:** "The scan is loud script kiddie stuff, but check that none of it actually landed."
**Related:** threat actor, exploit kit, vulnerability scanner (Nessus, Qualys, OpenVAS), reconnaissance
**Plain:** A slang name for a beginner who attacks using tools made by others.
**Simple:** Someone throwing rocks at windows isn't a master burglar, but a broken window is still broken.

### ransomware affiliate
**Meaning:** A criminal who uses a ransomware group's tools and infrastructure to break into victims and shares the ransom with the operators. Affiliates differ in how they get in and move around, so the same ransomware can follow different attack paths.
**Usage:** "Same encryptor as last time, but a different affiliate, the intrusion steps don't match."
**Related:** MaaS (malware-as-a-service), ransomware, initial access broker, double extortion
**Plain:** A partner in a ransomware business: one side supplies the locking software, the other breaks in and uses it.
**Simple:** Like a franchise: headquarters supplies the product and brand, and each local operator runs things their own way.

### underground forum (Telegram channel)
**Meaning:** Online places, including closed forums and messaging channels, where criminals trade network access, stolen credentials, tools and leaked data. Intelligence teams monitor them, usually through a vendor, for mentions of their organization and treat claims with caution.
**Usage:** "Our monitoring vendor saw someone selling VPN access that sounds like us, verify before we panic."
**Related:** initial access broker, credential leak monitoring (Have I Been Pwned), infostealer, combo list
**Plain:** Hidden or invite-only online places where criminals buy and sell stolen things.
**Simple:** A back-alley market: sellers boast and sometimes lie, but if your house key is on the table, you change the lock.

### credential leak monitoring (Have I Been Pwned)
**Meaning:** Checking whether an organization's accounts or passwords appear in breach data or stealer logs, then forcing resets and revoking sessions. Have I Been Pwned offers email and domain search and a way to check passwords without sending them.
**Usage:** "Three staff addresses showed up in a new leak, reset them and check their sign-ins."
**Related:** infostealer, credential stuffing, combo list, MFA (multi-factor authentication)
**Plain:** Watching for your company's logins turning up in stolen data, so you can change them first.
**Simple:** Checking a list of found keys to see whether one fits your door, then changing that lock.

### combo list
**Meaning:** A compiled file of username or email and password pairs from many leaks and stealer logs, used for credential stuffing. Defenders expect bursts of logins across many accounts and answer with MFA, rate limits and resets for exposed users.
**Usage:** "Those failed logins are a combo list run, one attempt per account from rotating addresses."
**Related:** credential stuffing, password spraying, credential leak monitoring (Have I Been Pwned), rate limiting
**Plain:** A big list of stolen usernames with passwords that attackers try on other websites.
**Simple:** A thief with a bucket of old keys trying each on many doors, hoping people never changed their locks.

### threat group naming (Storm, Bear, Panda)
**Meaning:** Vendors name attacker groups with their own schemes, such as animals for country links or weather terms like Storm for groups under study. Names from different vendors may overlap only partly, so analysts don't treat them as exact equivalents.
**Usage:** "That Bear and this Blizzard probably overlap, but don't merge them in the case without evidence."
**Related:** attribution, MITRE ATT&CK group (G-number), threat actor, activity cluster
**Plain:** Security companies give attacker groups nicknames, and each company uses its own system.
**Simple:** One newspaper calls a burglar "the Night Cat", another "the Roof Man". It may or may not be the same person.

### MITRE ATT&CK group (G-number)
**Meaning:** An ATT&CK entry for a tracked adversary, with an ID such as G0016, associated names, and techniques and software reported in public sources. Teams use these pages to prioritize detections, knowing they reflect only what has been published.
**Usage:** "Pull the techniques from that G-number page and compare them with our detection coverage."
**Related:** MITRE ATT&CK, TTPs, threat group naming (Storm, Bear, Panda), detection coverage
**Plain:** A public profile of a known attacker group, listing the methods it has been seen using.
**Simple:** A sports scouting card: the team's usual moves, based on matches people have watched, not everything they can do.

### victimology
**Meaning:** The study of whom an attacker targets, by sector, region, size or role, and why. It helps judge motive, supports attribution and tells a team whether a campaign is likely to come their way.
**Usage:** "The victimology is all logistics firms, so this one is worth a hunt for us."
**Related:** attribution, threat actor, threat model, cybercriminal (financially motivated actor)
**Plain:** Looking at who gets attacked to understand the attacker and guess who might be next.
**Simple:** If only bakeries on one street are being robbed and you own a bakery there, you pay attention.

### Shodan (Censys)
**Meaning:** Search engines that scan the internet and index exposed services, banners and certificates. Defenders use them to see what their own organization exposes and to find related attacker servers that share a certificate or configuration.
**Usage:** "Search Censys for that certificate and see if other servers present it."
**Related:** external attack surface management (EASM), certificate transparency (crt.sh), attack surface, banner grabbing
**Plain:** Search engines for devices and servers on the internet rather than web pages.
**Simple:** A list of which buildings on every street have open doors and what sign hangs on each. You look up your own first.

### certificate transparency (crt.sh)
**Meaning:** Public append-only logs of issued TLS certificates, searchable through sites such as crt.sh. Defenders watch them for lookalike domains prepared for phishing and pivot on names to uncover related attacker infrastructure.
**Usage:** "crt.sh shows a certificate for a domain that looks like our login page, issued an hour ago."
**Related:** TLS, typosquatting, brand protection (impersonation monitoring), Shodan (Censys)
**Plain:** A public record of website security certificates. It can reveal a fake copycat site as it is being set up.
**Simple:** If every new shop sign had to be registered publicly, you'd spot one copying your name before it opens.

### urlscan.io
**Meaning:** A web service that visits a submitted URL in a controlled browser and records screenshots, requests, domains and scripts, with a searchable history. Public scans are visible to others, so links containing tokens or personal data need a private option or none.
**Usage:** "Don't scan that reset link publicly, it has the user's token in it."
**Related:** URL analysis (link inspection), phishing, observable, Hybrid Analysis (public sandbox)
**Plain:** A website that opens a suspicious link for you and shows what happened, without your computer visiting it.
**Simple:** Sending a scout with a camera into a dubious shop and looking at the photos from outside.

### AlienVault OTX
**Meaning:** Open Threat Exchange, a community platform now run by LevelBlue, where users publish and subscribe to collections of indicators called pulses. Entries vary in quality and age, so teams vet them before alerting or blocking on them.
**Usage:** "That domain is in an OTX pulse, but check when it was added and by whom."
**Related:** IOC, threat intelligence feed, AbuseIPDB, MISP
**Plain:** A free sharing site where people post signs of attacks they have seen.
**Simple:** A community board of "watch out for this" notes: useful, but some are old or mistaken.

### AbuseIPDB
**Meaning:** A community database where people report IP addresses seen attacking or spamming, with categories and a confidence score, searchable by web and API. Shared and reassigned addresses mean a report is a clue, not proof.
**Usage:** "AbuseIPDB shows many SSH brute force reports for that source, block it at the edge."
**Related:** IP address (source and destination IP), enrichment, indicator false positive (shared hosting IP), AlienVault OTX
**Plain:** A public list of internet addresses that others have complained about.
**Simple:** Looking up a phone number that keeps calling and finding hundreds of people marked it as a scam.

### Maltego
**Meaning:** A graphical link analysis tool that maps relationships between domains, addresses, accounts, organizations and people, using transforms that query data sources. Investigators use it to expand infrastructure and show connections, within legal and privacy limits.
**Usage:** "Put the phishing domain in Maltego and pivot on the registrar details and shared hosting."
**Related:** pivoting, OSINT, certificate transparency (crt.sh), threat intelligence
**Plain:** A program that draws a web of how online things are connected.
**Simple:** The detective's wall with photos and string, except each click can go and fetch new pieces.

### brand protection (impersonation monitoring)
**Meaning:** Watching for lookalike domains, fake websites, social accounts and apps that misuse an organization's name, then blocking them internally, warning users and requesting takedowns. It catches phishing setups aimed at staff and customers.
**Usage:** "Impersonation monitoring found a fake support account, file the takedown and block the link."
**Related:** typosquatting, takedown, certificate transparency (crt.sh), phishing
**Plain:** Looking out for impostors pretending to be your company online and getting them shut down.
**Simple:** Spotting someone selling fake tickets with your theater's logo outside the door, and having them moved along.

### indicator false positive (shared hosting IP)
**Meaning:** A match on an indicator that also belongs to harmless activity, such as an IP address shared by many websites or a cloud service attackers briefly used. Blocking it breaks legitimate access, so indicators need context and expiry.
**Usage:** "That IP is shared hosting, block the domain instead or we'll take out unrelated sites."
**Related:** IOC, false positive, indicator expiry, allowlist
**Plain:** An alarm or block that hits something innocent because it shares an address with something bad.
**Simple:** One tenant in an apartment block is a scammer. Returning all mail to that street address punishes every neighbor.

### sighting (STIX sighting)
**Meaning:** A record that an indicator or other threat object was actually observed, with when, where and how often. In STIX, the standard format for sharing threat information, it is its own relationship object and helps show whether intelligence is still relevant.
**Usage:** "Add a sighting in the platform, we saw that hash on two hosts this morning."
**Related:** STIX, IOC, observable, threat intelligence platform
**Plain:** A note saying "we really did see this", with the time and place.
**Simple:** A wanted poster is a description. "Seen at the station on Tuesday at 5" is a sighting.
