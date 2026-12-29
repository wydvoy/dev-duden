# SOC and SIEM

### Security Operations Center (SOC)
**Meaning:** The team and facility responsible for continuously monitoring, triaging, and responding to security alerts across an organisation.
**Usage:** "The SOC picked up the beaconing alert at 03:14 and escalated it within ten minutes."
**Related:** SIEM, alert triage, escalation
**Plain:** A team, and often its workplace, that watches an organisation's security warnings around the clock, sorts them, and responds to real problems.
**Simple:** Guards at a security desk watch camera screens all night and send someone when a back door opens unexpectedly.

### Security Information and Event Management (SIEM)
**Meaning:** A platform that collects, normalises, stores, and searches security logs and events, and generates alerts from correlation rules.
**Usage:** "We search three days of logs in the SIEM before we call it a false positive."
**Related:** log source, correlation, ingestion
**Plain:** A platform that gathers security records from many systems, puts them in one format, stores them and lets people search them. It raises warnings when its rules spot matching patterns.
**Simple:** A school office collects every classroom's sign-in sheet into one binder and flags any student marked present in two rooms at once.

### Security event
**Meaning:** A single recorded occurrence in a system or log, such as a logon, a process start, or a firewall deny.
**Usage:** "One failed logon is just an event; fifty in a minute is a pattern."
**Related:** security incident, alert, log source
**Plain:** One recorded thing that happened on a system, such as someone signing in, a program starting, or the firewall blocking a connection.
**Simple:** The door log shows one line: 'Card 42 opened the side door at 9:02.'

### Security incident
**Meaning:** A confirmed or suspected breach or disruption of policy that requires investigation and response, beyond a single alert.
**Usage:** "It stopped being an alert and became an incident once the host showed credential dumping."
**Related:** alert, escalation, incident response
**Plain:** A confirmed or suspected break-in or rule violation that needs investigating and a response. It is bigger than a single warning.
**Simple:** One beep from the car alarm is a warning; finding the window smashed and the radio gone is an incident.

### Alert
**Meaning:** A notification generated when telemetry matches a detection rule, threshold, or analytic condition.
**Usage:** "That alert fired on three hosts at once, so nobody treated it as noise."
**Related:** correlation rule, severity, false positive
**Plain:** A notice created when recorded activity matches a detection rule, crosses a set limit, or meets some other watch condition.
**Simple:** Your bank app pings you because a card purchase in another country matched one of its rules.

### Alert triage
**Meaning:** The first-pass review of an alert to decide whether it is real, benign, or needs deeper investigation.
**Usage:** "Triage took four minutes: the process was the approved patch agent, so we closed it."
**Related:** Tier 1 analyst, false positive, enrichment
**Plain:** A quick first look at a warning to decide whether it is a real threat, harmless, or needs a deeper investigation.
**Simple:** A school nurse quickly checks each student who walks in: back to class, rest and watch, or call a doctor.

### Tier 1 analyst
**Meaning:** The entry-level SOC role that performs initial alert triage, gathers context, and escalates genuine findings.
**Usage:** "Tier 1 confirmed the user was travelling, so the impossible-travel alert was expected."
**Related:** alert triage, Tier 2 analyst, escalation
**Plain:** The entry-level analyst in a security team who first reviews warnings, gathers background facts, and passes real problems up to more experienced colleagues.
**Simple:** A help-desk worker answers your call, checks your account, then hands the tricky problem to a senior colleague.

### Tier 2 analyst
**Meaning:** An experienced analyst who investigates escalated alerts, pivots across data sources, and determines scope.
**Usage:** "Tier 2 found the same hash on two more hosts and opened an incident."
**Related:** Tier 1 analyst, Tier 3 analyst, threat hunting
**Plain:** An experienced analyst who digs into warnings passed up from the first level, follows leads across different records, and works out how far a problem has spread.
**Simple:** A detective takes a case from the front desk, checks footage from three shops, and finds two more break-ins.

### Tier 3 analyst
**Meaning:** A senior specialist brought in for complex incidents, deep forensic analysis, and detection improvement.
**Usage:** "Tier 3 took over because the malware was fileless and lived only in memory."
**Related:** Tier 2 analyst, forensics, detection engineering
**Plain:** A senior specialist called in for the hardest incidents, deep evidence analysis of affected computers, and improving how attacks get detected.
**Simple:** When regular mechanics are stumped by a strange engine noise, the garage calls its top expert, who then teaches everyone to spot it.

### SOC manager
**Meaning:** The person accountable for staffing, metrics, tooling, and service levels of the operations center.
**Usage:** "The SOC manager paused new rule deployments until the backlog was under an hour."
**Related:** SLA, MTTD, shift handover
**Plain:** The person responsible for a security team's staffing, performance numbers, tools and promised response times.
**Simple:** The head chef schedules the cooks, buys the knives, and tracks how fast each dish leaves the kitchen.

### Escalation
**Meaning:** Raising an alert or incident to a higher tier, team, or authority for deeper handling.
**Usage:** "Escalation happened when triage found password-family actions on a domain controller."
**Related:** escalation path, Tier 2 analyst, incident commander
**Plain:** Passing a warning or incident up to a more experienced level, another team, or someone with more authority so it gets deeper handling.
**Simple:** A shop clerk can't approve your refund, so they call the store manager over.

### Escalation path
**Meaning:** The predefined chain of roles and teams an alert moves through as severity or complexity grows.
**Usage:** "The escalation path for ransomware skips Tier 2 and pages the incident commander directly."
**Related:** escalation, severity, on-call
**Plain:** A planned chain of roles and teams that a warning moves through as it grows more serious or complicated.
**Simple:** The school rule: tell your teacher first, then the principal; if it's serious, your parents get a call.

### On-call rotation
**Meaning:** A scheduled roster of analysts who handle alerts and incidents outside normal hours.
**Usage:** "I am on call this weekend, so severity-one alerts come straight to my phone."
**Related:** shift work, escalation, SLA
**Plain:** A schedule where analysts take turns handling warnings and incidents outside normal working hours.
**Simple:** Roommates take turns, week by week, being the one who gets up when the dog barks at night.

### Follow-the-sun coverage
**Meaning:** A staffing model handing monitoring between regional SOC teams around the clock.
**Usage:** "With follow-the-sun coverage, the night shift in one region hands untriaged alerts to the next."
**Related:** shift handover, on-call rotation, SOC
**Plain:** Security teams in different parts of the world hand the monitoring work to each other in turn, so someone is always awake and watching.
**Simple:** As Sydney's team heads home, they pass their open cases to London's team, who later pass them to New York.

### Shift handover
**Meaning:** The transfer of open alerts, incidents, and watch items from one shift to the next, usually with notes.
**Usage:** "The handover flagged a slow brute force we are watching but not yet escalating."
**Related:** follow-the-sun coverage, case management, on-call rotation
**Plain:** One shift passes its open warnings, incidents and things to keep watching to the next shift, usually with written notes.
**Simple:** A night nurse tells the morning nurse: 'Room 4 needs medicine at eight, and keep an eye on Room 7's fever.'

### Log source
**Meaning:** Any system or application that produces logs or telemetry for collection, such as a firewall, server, or cloud service.
**Usage:** "The domain controllers are our highest-value log source for authentication events."
**Related:** log forwarder, ingestion, parsing
**Plain:** Any system or app that produces records of activity to be collected, such as a firewall, a server, or a cloud service.
**Simple:** The front door camera, the alarm panel and the garage sensor each keep their own diary of what happened.

### Log forwarder (agent, shipper)
**Meaning:** Software installed on a host or network device that collects logs and forwards them to a collector or SIEM.
**Usage:** "The forwarder stopped after the reboot, which is why we have a gap."
**Related:** log source, ingestion, syslog
**Plain:** A small program on a computer or network device that gathers its activity records and sends them on to a collector or the central log system.
**Simple:** A mail carrier picks up letters from every house and drops them all at the central post office.

### Syslog
**Meaning:** A standard protocol and format for sending log messages from devices to a collector, commonly over UDP or TCP port 514.
**Usage:** "The firewall sends denies via syslog, but timestamps arrive in UTC without a zone."
**Related:** log forwarder, parsing, ingestion
**Plain:** A standard way for devices to send log messages to a collector in a shared format, commonly through network port 514 (a numbered entry point on a machine).
**Simple:** Every device writes its notes on the same style of postcard and mails them all to one shared mailbox.

### Ingestion
**Meaning:** The process of receiving, transporting, and storing log data into the SIEM pipeline.
**Usage:** "Ingestion lag spiked to twenty minutes, so fresh alerts were delayed."
**Related:** log forwarder, parsing, retention
**Plain:** Receiving activity records, moving them through the pipeline, and storing them in the central log system so they can be used.
**Simple:** Delivery trucks unload boxes at the warehouse dock, and workers shelve them so anyone can find them.

### Parsing
**Meaning:** Converting raw log text into structured fields according to a known format or pattern.
**Usage:** "Parsing broke after the vendor changed the log format in the last upgrade."
**Related:** normalization, field extraction, log source
**Plain:** Turning raw log text into labeled pieces (fields) by following a known format or pattern.
**Simple:** A receipt line 'MILK 2.49 10:05' gets split into item: milk, price: 2.49, time: 10:05.

### Normalization
**Meaning:** Mapping differently named fields from many sources into a common schema so one query works everywhere.
**Usage:** "Normalization maps source_ip, src_ip, and client_ip to the same field."
**Related:** parsing, Common Information Model, field extraction
**Plain:** Different sources name the same information differently. Normalization renames those fields to one shared set, so a single search works across every source.
**Simple:** One form says 'Surname', another 'Family name'; both get filed under 'Last name' so one search finds everyone.

### Common Information Model (CIM)
**Meaning:** A shared field and naming standard mandated by a SIEM vendor so normalised data behaves consistently.
**Usage:** "We built the search to the CIM web schema, so it works across every normalised source."
**Related:** normalization, field extraction, search
**Plain:** A shared standard for field names, set by a log-system vendor, so cleaned-up data from different sources behaves the same way in searches.
**Simple:** Every recipe in the cookbook lists 'Prep time' and 'Serves' in the same spot, so readers find them instantly.

### Field extraction
**Meaning:** Pulling named values out of raw log text with patterns, so they become searchable fields.
**Usage:** "Field extraction finally gave us a clean process name instead of a full command line blob."
**Related:** parsing, normalization, indexed fields
**Plain:** Using patterns to pull named values out of raw log text, so each one becomes something you can search on its own.
**Simple:** From a long delivery text, your phone picks out the date and turns it into a tappable calendar entry.

### Correlation
**Meaning:** Combining events from multiple sources over time or sequence to detect behaviour no single event reveals.
**Usage:** "Correlation linked the password spray, the logon success, and the new mailbox rule."
**Related:** correlation rule, aggregation, alert
**Plain:** Combining events from several sources by timing or order to spot behaviour that no single event would reveal.
**Simple:** A shop's back door opens, then the alarm goes quiet, then the safe opens: each normal alone, together a break-in.

### Correlation rule
**Meaning:** A detection defined in the SIEM that fires when a sequence, threshold, or join of events matches.
**Usage:** "The correlation rule needs five failed logons then a success from the same source."
**Related:** correlation, threshold, alert
**Plain:** A detection set up in the central log system that fires when events happen in a certain order, reach a count, or link up in a defined way.
**Simple:** A bank flags your card when three failed payments are followed by one success at the same shop.

### Correlation search
**Meaning:** A scheduled or real-time query that evaluates events against correlation logic and produces alerts or notable events.
**Usage:** "The correlation search runs every five minutes and only pages on high severity."
**Related:** correlation rule, saved search, threshold
**Plain:** A query that runs on a schedule or continuously, checks events against correlation logic (rules linking events), and raises warnings when they match.
**Simple:** Every few minutes, a store's camera system scans recent clips for anyone who entered but never left, and pings security if it finds one.

### Event enrichment
**Meaning:** Adding context to an event (user, asset, reputation, or geography) at ingestion or triage time.
**Usage:** "Enrichment told us the host was a test server, so we lowered the priority."
**Related:** lookup table, asset inventory, triage
**Plain:** Adding background details to an event, such as who the user is, what the computer is, an address's reputation, or the location, either when it arrives or during review.
**Simple:** A missed call shows not just a number but 'Mom, Home, Chicago', so you instantly know who called.

### Lookup table (watchlist)
**Meaning:** A curated reference list in the SIEM, such as known bad hashes or approved admin hosts, joined against events.
**Usage:** "The hash landed on the watchlist yesterday, so this morning it fired immediately."
**Related:** enrichment, IOC, suppression
**Plain:** A maintained list stored in the log system, such as fingerprints of known bad files or approved admin computers, that incoming events are checked against.
**Simple:** A bouncer checks each name at the door against the printed list of banned guests.

### Alert severity (priority)
**Meaning:** A rating of urgency and impact assigned to an alert, controlling response time and escalation.
**Usage:** "We raised severity because the account was a domain admin, not a normal user."
**Related:** SLA, escalation, MTTD
**Plain:** A rating of how urgent and damaging a warning might be. That rating decides how fast it must be handled and who gets involved.
**Simple:** In the emergency room, a sprained ankle waits, but a stopped heart goes straight to the doctor.

### False positive (FP)
**Meaning:** An alert that correctly matched a rule but reflects benign activity rather than an attack.
**Usage:** "The vulnerability scanner caused the false positive; we suppressed its service account."
**Related:** true positive, tuning, suppression
**Plain:** A warning where the rule matched correctly, but the activity behind it turned out harmless rather than an attack.
**Simple:** The smoke alarm goes off because of burnt toast. It sensed smoke correctly, but there's no fire.

### True positive (TP)
**Meaning:** An alert that correctly identifies genuinely malicious or policy-violating activity.
**Usage:** "That was a true positive: the callback domain was confirmed malicious."
**Related:** false positive, fidelity, detection coverage
**Plain:** A warning that correctly points to activity that really is harmful or breaks the rules.
**Simple:** The smoke alarm beeps, you rush to the kitchen, and the pan really is on fire.

### False negative (FN)
**Meaning:** Malicious activity that produced no alert because no rule matched or telemetry was missing.
**Usage:** "The postmortem found a false negative: the attack used a tool we never log."
**Related:** detection coverage, sensor gap, recall
**Plain:** Harmful activity that produced no warning, because no rule matched it or the needed records were never collected.
**Simple:** A burglar climbs in through the one window with no sensor, and the alarm stays silent.

### False positive rate (FPR)
**Meaning:** The share of alerts that turn out benign, used to judge rule quality and analyst load.
**Usage:** "At a 90 percent false positive rate, nobody trusts that rule any more."
**Related:** precision, alert fidelity, tuning
**Plain:** The share of warnings that turn out harmless. Teams use it to judge how good a rule is and how much needless work it creates.
**Simple:** The smoke alarm beeped ten times this month, and nine of those were burnt toast.

### Precision
**Meaning:** Of all alerts fired, the fraction that were true positives; high precision means little wasted triage.
**Usage:** "Precision improved once we required two independent signals before firing."
**Related:** false positive rate, recall, fidelity
**Plain:** Of all the warnings that fired, the share that were real threats. High precision means little time wasted checking harmless ones.
**Simple:** A metal detector beeps ten times at the beach: eight finds are real coins, two are bottle caps.

### Recall (sensitivity)
**Meaning:** Of all real attacks present, the fraction the detection actually caught.
**Usage:** "Recall matters more than precision for ransomware, even if it costs some noise."
**Related:** false negative, precision, coverage
**Plain:** Of all the real attacks that happened, the share the detection actually caught.
**Simple:** Five foxes visited the garden overnight, and the night camera filmed four of them.

### Alert fidelity
**Meaning:** How reliably an alert represents real risk, combining precision and context quality.
**Usage:** "Low-fidelity alerts get auto-closed; high-fidelity ones page a human."
**Related:** precision, enrichment, threshold
**Plain:** How reliably a warning reflects real risk, combining how often it is right with how useful its background details are.
**Simple:** A friend who calls only when something's truly wrong, and always says what happened, gets answered right away.

### Alert fatigue
**Meaning:** Analyst desensitisation caused by handling excessive low-value alerts, leading to missed real attacks.
**Usage:** "Alert fatigue is why we deleted forty noisy rules last quarter."
**Related:** false positive rate, tuning, queue backlog
**Plain:** Analysts grow numb after handling too many low-value warnings, which leads them to miss real attacks.
**Simple:** A car alarm on your street wails every night for nothing, so when a thief really breaks in, nobody looks.

### Noisy alert
**Meaning:** An alert that fires frequently on benign activity and dominates triage effort.
**Usage:** "That port-scan rule is so noisy Tier 1 asked for it to be tuned or retired."
**Related:** false positive, tuning, suppression
**Plain:** A warning that fires often on harmless activity and eats up most of the team's review time.
**Simple:** A doorbell camera pings every time a branch sways, burying the one ping for the actual delivery.

### Alert tuning
**Meaning:** Adjusting a rule's logic, thresholds, or exceptions to cut false positives without losing true detection.
**Usage:** "Tuning added a known-scanner exception and the alert volume dropped by half."
**Related:** suppression, false positive, detection engineering
**Plain:** Adjusting a rule's logic, limits or exceptions so it raises fewer false alarms while still catching real threats.
**Simple:** You move the motion sensor away from the swaying curtain, so it still catches people but ignores the breeze.

### Suppression (exclusion)
**Meaning:** A deliberate exception preventing a rule from firing for known benign activity in a defined scope.
**Usage:** "We added a suppression for the backup window, scoped to that service account only."
**Related:** tuning, allowlist, false positive
**Plain:** A deliberate exception that stops a rule firing for known harmless activity, limited to a clearly defined situation.
**Simple:** The office alarm ignores the cleaner's keycard, but only between ten and eleven at night.

### Deduplication (grouping)
**Meaning:** Collapsing repeated alerts for the same host, user, or behaviour into one case.
**Usage:** "Deduplication grouped 300 scan alerts into a single incident ticket."
**Related:** aggregation, case management, alert
**Plain:** Repeated warnings about the same computer, user or behaviour are merged into one case instead of many.
**Simple:** Twenty texts saying 'Package delayed' collapse into one notification: '20 updates'.

### Aggregation
**Meaning:** Summarising many events into counts or rates over a window before deciding to alert.
**Usage:** "Aggregation turned ten thousand denies into one threshold breach."
**Related:** aggregation window, threshold, correlation
**Plain:** Many events are summed into counts or rates over a stretch of time, and the decision to warn is based on that summary.
**Simple:** Instead of buzzing at every step, a fitness watch counts the whole day and celebrates once you pass ten thousand.

### Aggregation window
**Meaning:** The time slice (such as five minutes) over which events are counted before a rule evaluates.
**Usage:** "The window is five minutes; stretching it to an hour would dilute a fast spray."
**Related:** aggregation, threshold, correlation
**Plain:** The stretch of time, such as five minutes, over which events are counted before a rule checks whether to fire.
**Simple:** A coach counts how many laps you run in each ten-minute block, then starts a fresh count.

### Threshold
**Meaning:** The count or value an aggregated metric must reach before an alert fires.
**Usage:** "The threshold is twenty failures in five minutes from one source address."
**Related:** aggregation window, correlation rule, tuning
**Plain:** The count or value that a summed-up measure must reach before a warning fires.
**Simple:** The kettle clicks off only once the water reaches boiling, not a moment before.

### Retention policy
**Meaning:** How long raw and normalised logs are kept, and in which storage tier, before deletion.
**Usage:** "Retention is ninety days hot, then cold archive, to meet audit requirements."
**Related:** hot storage, cold storage, ingestion
**Plain:** Rules for how long raw and processed logs are kept, and on which kind of storage, before they are deleted.
**Simple:** Receipts stay in the kitchen drawer for three months, then go to a box in the attic, then get shredded.

### Hot storage
**Meaning:** Fast, expensive SIEM storage for recent logs that supports interactive search and live alerting.
**Usage:** "Hot storage holds the last thirty days; older data moves to warm indexes."
**Related:** warm storage, cold storage, retention policy
**Plain:** Fast, costly storage that holds recent logs, so people can search them instantly and warnings can fire as things happen.
**Simple:** This week's mail sits on the kitchen counter, where you can grab any letter instantly.

### Cold storage (archive)
**Meaning:** Cheap, slow storage for aged logs kept for compliance and later forensic retrieval.
**Usage:** "We restored the logs from cold storage for the audit, which took a day."
**Related:** hot storage, retention policy, search
**Plain:** Cheap, slow storage for older logs, kept to meet legal rules and for digging up later during investigations.
**Simple:** Old tax papers sit in boxes at a storage unit; getting one back takes a drive and an afternoon.

### Indexing
**Meaning:** Building searchable structures over ingested events so queries return quickly.
**Usage:** "Indexing lagged after the burst, so searches missed the newest minutes."
**Related:** ingestion, search, field extraction
**Plain:** Building lookup structures over stored events so searches find matches quickly instead of reading through everything.
**Simple:** A cookbook's index sends you straight to page 112 for pancakes instead of flipping through every page.

### Saved search
**Meaning:** A named, reusable query stored in the SIEM, often on a schedule or dashboard.
**Usage:** "Run the saved search for token replay before you open a new ticket."
**Related:** correlation search, dashboard, query language
**Plain:** A named, reusable query stored in the log system, often run on a schedule or shown on a dashboard.
**Simple:** Your shopping app keeps 'red sneakers, size 9' saved and reruns it every morning.

### SIEM query language (SPL, KQL)
**Meaning:** The platform-specific language used to search and correlate events, such as Splunk SPL or Microsoft KQL.
**Usage:** "I will write the KQL first, then port it to the other SIEM."
**Related:** saved search, correlation, parsing
**Plain:** The search language a particular log platform uses to find and link events, such as Splunk's SPL or Microsoft's KQL.
**Simple:** Each library's catalog computer expects searches typed its own way, so you relearn the style at every library.

### SOC dashboard
**Meaning:** A live view of alert volumes, severity queues, service levels, and data-source health for operators.
**Usage:** "The dashboard shows one source silent and the high-severity queue empty."
**Related:** SLA, ingestion health, case management
**Plain:** A live screen showing the team how many warnings are coming in, how serious they are, response-time targets, and whether each data source is working.
**Simple:** An airport board shows every flight, which ones are delayed, and which gate's screen has gone blank.

### Case management
**Meaning:** Tracking alerts and incidents as cases with owner, status, notes, and evidence through to closure.
**Usage:** "Keep every pivot in the case notes, not in chat, so the next shift can follow."
**Related:** ticketing, shift handover, incident
**Plain:** Tracking each warning or incident as a case with an owner, status, notes and evidence, from opening until it is closed.
**Simple:** A repair shop tags each broken phone with a card: who's fixing it, what's done, photos, and 'Ready for pickup'.

### Ticket (incident ticket)
**Meaning:** The tracked work item created for an alert or incident, holding assignment and lifecycle state.
**Usage:** "Open a ticket before you contain anything, so actions are auditable."
**Related:** case management, SLA, escalation
**Plain:** When something unexpected happens, a record is made. This record, called a ticket, shows who is working on it and what stage it's in.
**Simple:** A phone freezes. Someone creates a note saying 'Phone frozen' and who is fixing it.

### Runbook
**Meaning:** A step-by-step procedure an analyst follows for a named alert type or scenario.
**Usage:** "The runbook says isolate only after confirming the process tree is malicious."
**Related:** playbook, triage, containment
**Plain:** A step-by-step procedure an analyst follows for a named type of warning or situation.
**Simple:** The fire drill sheet by the door: stop work, take the stairs, gather at the flagpole, count heads.

### MTTD (mean time to detect)
**Meaning:** Average elapsed time from an attack beginning to an alert or detection firing.
**Usage:** "MTTD fell from two hours to six minutes after we onboarded DNS logs."
**Related:** MTTR, SLA, detection coverage
**Plain:** The average time that passes between an attack starting and a warning or detection going off.
**Simple:** A pipe starts leaking Monday, and you notice the wet ceiling Thursday. Averaging that wait over many leaks gives the typical time to notice.

### MTTR (mean time to respond / resolve)
**Meaning:** Average time from detection to containment or resolution, depending on the team's definition.
**Usage:** "MTTR improved because containment is now one click from the case."
**Related:** MTTD, SLA, containment
**Plain:** The average time from detecting a problem to containing or fully fixing it. Each team decides which of those end points it measures.
**Simple:** Each time the smoke alarm sounds, a stopwatch runs until the fire is out. The average of those times is the typical response time.

### Triage SLA
**Meaning:** The target time within which an alert of a given severity must receive first review.
**Usage:** "We breached the triage SLA on scans because three rules fired during the outage."
**Related:** severity, MTTD, dashboard
**Plain:** A promised maximum time within which a warning of a given seriousness must get its first review.
**Simple:** A clinic promises every urgent patient a first look from a nurse within a set time, while minor coughs are allowed a longer wait.

### Log onboarding
**Meaning:** The project of connecting a new log source to the SIEM: transport, parsing, normalisation, testing, and alerting.
**Usage:** "Log onboarding for the cloud audit trail took a week, mostly on field mapping."
**Related:** log source, parsing, normalization
**Plain:** The project of connecting a new log source to the central log system: getting data there, reading and standardising it, testing it, and setting up warnings.
**Simple:** A new store joins a delivery chain: plan truck routes, label boxes the standard way, test one shipment, then go live.

### Source health (ingestion health)
**Meaning:** Checks that each log source is sending complete, timely, parseable data, with gap alerting.
**Usage:** "Source health flagged the collector as silent before anyone noticed missing alerts."
**Related:** ingestion, dashboard, sensor gap
**Plain:** Checks that every log source keeps sending complete, on-time, readable data, with a warning raised when data stops or goes missing.
**Simple:** The baby monitor beeps when its camera stops sending video, so you know the quiet screen isn't real calm.

### Null queue (unparsed events)
**Meaning:** Events that arrived but failed parsing, landing in a holding area with reduced searchability.
**Usage:** "Half the firewall logs sat in the null queue until we fixed the timestamp field."
**Related:** parsing, field extraction, source health
**Plain:** Events that arrived but couldn't be split into fields land in a holding area, where they are harder to search.
**Simple:** Letters with smudged addresses pile up in a back bin at the post office, where nobody easily finds them.

### AWS CloudTrail (cloud audit logs)
**Meaning:** The AWS service that records API calls and console actions in an account, with who did what, when and from where. It is the primary log source for cloud detection and investigation; other clouds offer equivalent audit logs.
**Usage:** "CloudTrail shows the stolen key calling ListBuckets from an unfamiliar IP at 3 a.m."
**Related:** audit log (audit trail), Cloud security posture, IAM
**Plain:** A record kept by Amazon's cloud service of every action people and programs take in an account, used to spot and investigate misuse.
**Simple:** Like a visitor book where every person who touched anything in the building had to sign in.

### ELK stack (Elastic Stack)
**Meaning:** A log and search stack built from Elasticsearch for indexing and search, Logstash (or Beats) for collecting and parsing, and Kibana for dashboards. Widely used as a self-hosted base for security logging and SIEM-style detection.
**Usage:** "Ship the auth logs into the ELK stack so we can build a Kibana dashboard for failed logins."
**Related:** SIEM, log management, log ingestion, Kibana
**Plain:** A popular set of tools that gather logs, store them so they can be searched quickly, and show them on dashboards.
**Simple:** Like a mailroom that collects every letter, files it in a giant searchable cabinet, and pins charts of what arrived on the wall.

### firewall logs (firewall traffic logs)
**Meaning:** Records a firewall writes for allowed and denied connections, typically with timestamp, source and destination IP and port, protocol, rule matched and action. Key evidence for spotting scanning, blocked attacks and unexpected outbound traffic.
**Usage:** "Firewall logs show the server tried to reach that IP on port 4444 every five minutes."
**Related:** SIEM, log management, egress filtering, network telemetry
**Plain:** The records a network firewall keeps of every connection it allowed or blocked, including where it came from and where it was going.
**Simple:** Like a building guard's sign-in book listing every visitor let in or turned away, with times.

### log management (centralized logging)
**Meaning:** Collecting logs from many systems into one place, then parsing, indexing, retaining and searching them under defined retention rules. It is the foundation a SIEM and incident investigations sit on.
**Usage:** "Without proper log management we only had three days of DNS logs when the incident started two weeks ago."
**Related:** SIEM, log retention, log ingestion, ELK stack
**Plain:** Gathering the activity records from all your computers into one place, keeping them for a set time, and making them easy to search.
**Simple:** Like keeping every receipt in one labelled box instead of scattered across pockets, so you can find any purchase later.

### MDR (managed detection and response)
**Meaning:** An outsourced security service where a provider monitors a customer's environment around the clock, investigates alerts and takes or guides response actions. Usually built on the provider's own EDR or XDR tooling plus human analysts.
**Usage:** "We don't have night-shift analysts, so the MDR provider handles triage and isolates hosts after hours."
**Related:** SOC, EDR, XDR, incident response
**Plain:** MDR (managed detection and response) means hiring an outside security team to watch your systems day and night and act when something bad happens.
**Simple:** Like paying a security company to watch your shop's cameras overnight and call the police if someone breaks in.

### SOC analyst (security analyst, tier 1/2/3)
**Meaning:** A security operations centre role that triages alerts, investigates suspicious activity, escalates real incidents and tunes detections. Tiers commonly run from alert triage (tier 1) to deep investigation (tier 2) and hunting or incident leadership (tier 3).
**Usage:** "The tier 1 SOC analyst closed it as a false positive, but tier 2 found the same hash on three more hosts."
**Related:** SOC, alert triage, incident response, threat hunting
**Plain:** A person in a security team who looks at warning alerts, works out which ones are real attacks, and passes serious ones on.
**Simple:** Like a 911 dispatcher who hears every call, filters out pranks, and sends help to the real emergencies.

### Splunk
**Meaning:** A commercial platform for ingesting, indexing and searching machine data, widely used as a SIEM. Data lands in indexes tagged with sourcetypes and is queried with SPL, its pipe-based Search Processing Language.
**Usage:** "Write an SPL search over the proxy index for user agents we've never seen before."
**Related:** SIEM, log management, ELK stack, detection rule
**Plain:** A widely used commercial product that collects computer activity records and lets security teams search them with a special query language.
**Simple:** Like a library search engine for every logbook in a company, where you type a question and it pulls matching pages instantly.

### UEBA (user and entity behavior analytics)
**Meaning:** Analytics that build behavioural baselines for users, hosts and service accounts and flag deviations, such as logins at odd hours, impossible travel or unusual data volumes. Catches insider threats and stolen credentials that signature rules miss.
**Usage:** "UEBA flagged the service account because it suddenly started reading the HR share."
**Related:** SIEM, anomaly detection, baseline, impossible travel
**Plain:** UEBA (user and entity behaviour analytics) learns how each person and computer normally behaves and raises an alert when something looks out of character.
**Simple:** Like a bank noticing your card being used at 3 a.m. in another country when you always shop locally by day.

### XDR (extended detection and response)
**Meaning:** A detection and response approach that correlates telemetry from endpoints, network, identity, email and cloud in one platform, so related alerts become a single incident with response actions across those layers. Extends EDR beyond the endpoint.
**Usage:** "XDR tied the phishing email, the login from a new country and the endpoint alert into one incident."
**Related:** EDR, SIEM, MDR, alert correlation
**Plain:** XDR (extended detection and response) is security software that combines warnings from computers, email, networks and cloud accounts into one connected story of an attack.
**Simple:** Like a detective linking a stolen key, a strange car and a broken window into one burglary instead of three separate reports.

### alert enrichment
**Meaning:** Automatically attaching context to an alert before an analyst sees it, such as user and asset details, threat-intel reputation, geolocation and related recent alerts. Good enrichment cuts triage time and makes prioritisation more accurate.
**Usage:** "With enrichment the alert already shows the host is a domain controller and the IP is on three blocklists."
**Related:** Alert triage, GeoIP enrichment, Threat Intelligence Platform (TIP), Playbook (SOAR playbook)
**Plain:** Adding helpful background to a security warning automatically, like who the user is and whether an address is known to be bad, so analysts decide faster.
**Simple:** A delivery note that already lists the customer's history and address notes, so the driver needn't phone around.

### alert queue
**Meaning:** The list of open, unassigned or in-progress alerts awaiting triage in a SIEM, SOAR or case management tool, usually sorted by severity and age. Its size and age are key indicators of SOC workload and coverage.
**Usage:** "The alert queue hit 600 overnight; let's bulk-close that noisy rule and fix it."
**Related:** Alert triage, Alert Fatigue, SOC analyst (security analyst, tier 1/2/3), MTTA (mean time to acknowledge)
**Plain:** The waiting list of security warnings that analysts still need to look at, usually with the most serious ones at the top.
**Simple:** The ticket line at a deli counter, with urgent orders bumped to the front.

### asset inventory (CMDB context)
**Meaning:** An authoritative list of an organisation's hosts, applications and cloud resources with owners, criticality and environment, often held in a configuration management database (CMDB). SOCs use it to prioritise and route alerts and to spot unknown devices.
**Usage:** "The alert came from an IP that isn't in the asset inventory, which is a problem in itself."
**Related:** alert enrichment, crown jewels (critical assets), attack surface, Endpoint
**Plain:** A complete, up-to-date list of an organisation's computers and systems, who owns each one and how important it is.
**Simple:** A school register listing every pupil, their class and their parent's phone number.

### benign true positive (BTP)
**Meaning:** An alert where the detection logic fired correctly on the activity it was designed to catch, but the activity turns out to be authorised, such as an admin running a sanctioned scanner. It is distinct from a false positive, where the logic itself misfired.
**Usage:** "Mark it a benign true positive: it really was Mimikatz, but it was the red team's approved test."
**Related:** True positive (TP), False positive (FP), Alert tuning, Allowlist (whitelist)
**Plain:** A security alarm that worked exactly as designed, but the activity it spotted turned out to be allowed, like an approved test.
**Simple:** A smoke alarm going off because someone is lighting birthday candles: it worked, but there's no fire.

### crown jewels (critical assets)
**Meaning:** An organisation's most critical systems and data, such as identity infrastructure, customer databases or payment systems, whose compromise would cause the greatest harm. Monitoring, hardening and response priorities are set around them.
**Usage:** "Domain controllers and the payments database are crown jewels, so they get the tightest alert thresholds."
**Related:** asset inventory (CMDB context), Risk Assessment, threat model, Detection coverage
**Plain:** The most important systems and information an organisation has, the ones that would cause the most damage if attacked.
**Simple:** The family heirlooms you'd put in the safe, not in the kitchen drawer.

### DNS logs (DNS query logging)
**Meaning:** Records of DNS queries and responses from resolvers or network sensors, including client, queried name, record type and answer. They are used to detect command-and-control beacons, algorithm-generated domains and DNS tunnelling.
**Usage:** "DNS logs show the host asking for thousands of random subdomains of one zone; that's tunnelling."
**Related:** DNS Tunneling, DGA (Domain Generation Algorithm), C2 over DNS, passive DNS (pDNS)
**Plain:** A record of which website names each computer looked up. Unusual lookups can reveal infected machines talking to attackers.
**Simple:** A phone bill listing every number dialled, where repeated calls to a strange number stand out.

### EPS (events per second)
**Meaning:** The rate at which log events are ingested and processed by a SIEM or pipeline, used for sizing hardware, estimating storage and, with some vendors, licensing. Peak EPS matters as much as average because bursts can cause dropped or delayed events.
**Usage:** "Turning on firewall allow logs will triple our EPS and blow the licence."
**Related:** Ingestion, Security Information and Event Management (SIEM), security data pipeline (log pipeline), Log source
**Plain:** How many log records a security system takes in each second. It decides how big the system must be and sometimes what it costs.
**Simple:** Counting how many cars pass a toll booth each second to decide how many booths you need.

### full packet capture (FPC)
**Meaning:** Continuously recording complete network packets, headers and payloads, at key points so investigators can later replay sessions, extract files and confirm exactly what was sent. Storage costs limit retention to days or weeks, and encryption limits payload visibility.
**Usage:** "We have full packet capture on the DMZ for seven days, so we can see exactly what was exfiltrated."
**Related:** packet capture (pcap), PCAP analysis (network traffic forensics), Zeek (formerly Bro), NDR (network detection and response)
**Plain:** Recording all the data travelling across a network, not just summaries, so investigators can replay exactly what was sent.
**Simple:** A CCTV recording of the whole shop floor, not just a count of people entering.

### GeoIP enrichment
**Meaning:** Adding location and network-owner details, such as country, city and autonomous system number, to IP addresses in security events using a GeoIP database. It powers rules like impossible travel and unexpected-country logins, though VPNs and proxies make it approximate.
**Usage:** "GeoIP enrichment tags the login as a hosting provider ASN in another country, so bump the severity."
**Related:** alert enrichment, Impossible travel, ASN (Autonomous System Number), sign-in logs (identity provider logs)
**Plain:** Adding a rough location and the owner of the network to each internet address in a security record, to spot logins from unexpected places.
**Simple:** Seeing the postmark on a letter tells you roughly which city it was sent from.

### Microsoft Sentinel
**Meaning:** Microsoft's cloud-native SIEM and SOAR service built on Azure Log Analytics workspaces, where detections are written as scheduled analytics rules in KQL and automated responses run as playbooks on Logic Apps.
**Usage:** "Write the detection as a Sentinel analytics rule in KQL and attach the isolate-host playbook."
**Related:** Security Information and Event Management (SIEM), SIEM query language (SPL, KQL), Playbook (SOAR playbook), Correlation rule
**Plain:** A security monitoring service from Microsoft that runs in the cloud, collects activity records and raises alerts about possible attacks.
**Simple:** A central security desk in the cloud watching cameras from every building you own.

### MTTA (mean time to acknowledge)
**Meaning:** The average time between an alert being raised and an analyst or responder acknowledging and starting to work on it. In a SOC it reflects staffing, queue health and alert quality, and it feeds into overall response time.
**Usage:** "MTTA on high-severity alerts crept to 40 minutes at night; we need better on-call coverage."
**Related:** MTTD (mean time to detect), MTTR (mean time to respond / resolve), alert queue, Triage SLA
**Plain:** The average time it takes for someone to start looking at a security alert after it appears.
**Simple:** How long, on average, a ringing phone at a help desk rings before someone picks up.

### NDR (network detection and response)
**Meaning:** Security tooling that analyses network traffic, using packet inspection, flow records and machine-learning baselines, to detect threats like lateral movement, beaconing and exfiltration, and can trigger response actions. It complements EDR for unmanaged devices.
**Usage:** "The printer can't run EDR, but NDR saw it scanning port 445 across the subnet."
**Related:** Endpoint Detection and Response (EDR), XDR (extended detection and response), Flow Records (NetFlow/IPFIX), Beaconing hunt
**Plain:** Security tools that watch traffic moving across a network to spot attacks, including on devices that can't run security software themselves.
**Simple:** A guard watching the corridors, not individual rooms, spotting anyone wandering where they shouldn't.

### proxy logs (web proxy logs)
**Meaning:** Records from a forward web proxy or secure web gateway of outbound HTTP and HTTPS requests, including user, URL or domain, method, status, bytes and user agent. They are key for spotting command-and-control traffic, malicious downloads and data exfiltration.
**Usage:** "Proxy logs show 2 GB uploaded to a file-sharing site from the finance laptop last night."
**Related:** DNS logs (DNS query logging), Log source, Beaconing hunt, exfiltration
**Plain:** Records of every website request that goes through a company's internet gateway, showing who visited what and how much data moved.
**Simple:** A company post room log showing every parcel sent out, by whom, to where and how heavy.

### reported phishing triage (phishing mailbox triage)
**Meaning:** The SOC process for analysing suspicious emails that users report, usually to a dedicated mailbox or report button: extracting headers, links and attachments, checking reputation and sandbox results, then removing related messages and blocking indicators.
**Usage:** "Reported phishing triage found 40 copies; purge them all and block the sender domain."
**Related:** phishing (spear phishing), Phishing response automation, Alert triage, secure email gateway (SEG)
**Plain:** How a security team checks emails that staff flag as suspicious, decides if they're dangerous, and removes any copies from other inboxes.
**Simple:** Neighbours handing a strange leaflet to the police, who check it and warn the whole street.

### secure email gateway (SEG)
**Meaning:** An email filtering service that sits in front of or alongside mailboxes and inspects inbound and outbound messages for spam, phishing, malicious links and attachments, often with URL rewriting and attachment sandboxing.
**Usage:** "The SEG rewrote the link, so we can see exactly who clicked it."
**Related:** phishing (spear phishing), DMARC (Domain-based Message Authentication, Reporting and Conformance), reported phishing triage (phishing mailbox triage), Sandbox
**Plain:** A security filter that checks every email coming in or going out and blocks junk, scams and dangerous attachments.
**Simple:** A mailroom that opens and scans every parcel before it reaches anyone's desk.

### security data lake
**Meaning:** Large, low-cost storage, often cloud object storage with open table formats, that keeps high-volume security telemetry for long periods and is queried separately from the SIEM. It lowers ingestion costs while keeping data available for hunting and investigations.
**Usage:** "Send raw flow logs to the security data lake and only alertable events to the SIEM."
**Related:** Data lake, Security Information and Event Management (SIEM), security data pipeline (log pipeline), OCSF (Open Cybersecurity Schema Framework)
**Plain:** A big, cheap storage area for large amounts of security records, kept for a long time so they can be searched when needed.
**Simple:** A warehouse for old files: slower to search than the desk drawer, but you never run out of room.

### security data pipeline (log pipeline)
**Meaning:** A processing layer that collects security logs, filters noise, reshapes and enriches events, and routes them to destinations such as a SIEM, data lake or archive. Tools like Cribl, Vector or Fluent Bit cut cost and decouple sources from tools.
**Usage:** "Drop the debug fields in the pipeline before they hit the SIEM; that saves a third of our ingest."
**Related:** Ingestion, security data lake, EPS (events per second), Normalization
**Plain:** A system that collects security records, cleans them up, trims the unneeded parts and sends each to the right storage or tool.
**Simple:** A sorting office that removes junk mail and sends each letter to the right department.

### SIEM use case (detection use case)
**Meaning:** A documented detection scenario that defines the threat or risk it covers, the required data sources, detection logic, severity, response steps and owner. A use case library makes SIEM coverage measurable and maintainable.
**Usage:** "Write it up as a SIEM use case: data source, logic, false-positive notes and the runbook link."
**Related:** Detection rule (analytic), Detection coverage, Security Information and Event Management (SIEM), Runbook
**Plain:** A written plan for one kind of attack the security system should spot: what to watch, how to recognise it, and what to do.
**Simple:** A recipe card listing the ingredients, the steps and what to do if it burns.

### sign-in logs (identity provider logs)
**Meaning:** Authentication records from an identity provider such as Microsoft Entra ID or Okta, listing user, application, result, MFA details, IP, location, device and risk signals for each sign-in. They are central to detecting account takeover, password spraying and token theft.
**Usage:** "Sign-in logs show MFA satisfied by a token claim from a new device; that smells like token theft."
**Related:** Identity provider (IdP), Impossible travel, MFA (Multi-Factor Authentication), GeoIP enrichment
**Plain:** Records kept by a company's login service of every attempt to sign in, including who, from where, on what device and whether it worked.
**Simple:** A hotel front desk log of every key card issued, to whom, at what time and for which room.

### Snort
**Meaning:** A long-standing open-source network intrusion detection and prevention system that inspects traffic against signature rules. Its rule syntax became a de facto standard and is largely reused by other engines such as Suricata.
**Usage:** "The vendor ships the detection as a Snort rule, so it drops straight into our Suricata sensors."
**Related:** IDS (Intrusion Detection System), IPS (Intrusion Prevention System), Suricata, Signature-based detection
**Plain:** A free program that watches network traffic and raises an alarm when it matches known attack patterns.
**Simple:** A spam filter for network traffic, matching each message against a list of known scams.

### Suricata
**Meaning:** An open-source, multi-threaded network IDS, IPS and network security monitoring engine that matches Snort-compatible signature rules and also logs protocol metadata, such as HTTP, DNS and TLS, and extracts files, usually as EVE JSON.
**Usage:** "Suricata's EVE logs give us TLS SNI and JA3 for every flow, not just rule hits."
**Related:** Snort, Zeek (formerly Bro), IDS (Intrusion Detection System), NDR (network detection and response)
**Plain:** A free tool that watches network traffic, alerts on known attack patterns and keeps detailed records of what each connection did.
**Simple:** A border checkpoint that checks passports against a wanted list and also logs every traveller's details.

### log time synchronization (NTP for logs)
**Meaning:** Keeping the clocks of all log sources aligned, typically via NTP against a trusted time source, and logging in UTC with time zones recorded. Without it, timelines, correlation rules and cross-system investigations produce wrong ordering and missed matches.
**Usage:** "The firewall was eight minutes off, so our timeline had the exfiltration before the login."
**Related:** clock skew, Timeline analysis (super timeline), Correlation rule, forensic readiness
**Plain:** Making sure every computer's clock shows exactly the same time, so records from different systems can be lined up correctly.
**Simple:** If every witness's watch shows a different time, nobody can agree on what happened first.

### true negative (TN)
**Meaning:** A detection outcome where benign activity was correctly not alerted on. Together with true and false positives and false negatives, it forms the confusion matrix used to measure detection precision and false positive rate.
**Usage:** "Most traffic is true negatives; the hard part is not turning a few into false positives when we tune."
**Related:** True positive (TP), False positive (FP), False negative (FN), False positive rate (FPR)
**Plain:** When nothing bad happened and the security system correctly stayed quiet.
**Simple:** A smoke alarm that stays silent while you make toast without burning it.

### VPC flow logs
**Meaning:** Cloud network flow records, offered by AWS, Google Cloud and Azure, that capture source and destination IPs, ports, protocol, bytes, packets and accept or reject decisions for traffic in a virtual network. They support threat detection and forensics but contain no payloads.
**Usage:** "VPC flow logs show the instance pushing 30 GB to an unknown IP on port 443 overnight."
**Related:** VPC (Virtual Private Cloud), Flow Records (NetFlow/IPFIX), NDR (network detection and response), exfiltration
**Plain:** Records of network connections inside a cloud network: who talked to whom, on which channel and how much data moved, but not what was said.
**Simple:** An itemised phone bill: it shows who called whom and for how long, not the conversation.

### Zeek (formerly Bro)
**Meaning:** An open-source network security monitoring framework that turns traffic into rich, structured protocol logs, such as conn.log, dns.log, http.log and ssl.log, and supports custom detection scripts. It is used more for visibility and hunting than for signature alerting.
**Usage:** "Pivot from conn.log to ssl.log in Zeek to see the certificate on those long-lived connections."
**Related:** Suricata, PCAP analysis (network traffic forensics), NDR (network detection and response), Beaconing hunt
**Plain:** A free tool that watches network traffic and writes tidy summaries of every connection and what it was doing, which analysts then search.
**Simple:** A court stenographer recording who spoke, when and about what, rather than taping every word.

### MTTC (mean time to contain)
**Meaning:** The average time from detecting an incident to containing it, for example isolating hosts or disabling accounts, so the attacker can no longer spread or cause further harm. It is a common measure of SOC and incident response effectiveness.
**Usage:** "Automated host isolation took our MTTC from four hours to under twenty minutes."
**Related:** MTTD (mean time to detect), MTTR (mean time to respond / resolve), Containment phase, MTTA (mean time to acknowledge)
**Plain:** The average time it takes, after an attack is spotted, to stop it from spreading further.
**Simple:** How long, on average, firefighters take to stop a fire spreading after arriving.

### notable event (Splunk ES)
**Meaning:** In Splunk Enterprise Security, an event created when a correlation search matches, placed in the Incident Review queue with severity, urgency, owner and status for analyst triage. In risk-based alerting, notables are raised from accumulated risk instead of every rule hit.
**Usage:** "Tune that correlation search; it produced 300 notable events last night and none were real."
**Related:** Correlation search, Risk-based alerting (RBA), Alert triage, alert queue
**Plain:** In one popular security product, an item created when a detection rule matches, placed in a list for analysts to review.
**Simple:** A flagged item in a teacher's marking pile that needs a closer look before grades go out.

### OCSF (Open Cybersecurity Schema Framework)
**Meaning:** An open, vendor-neutral schema for security events that defines standard event classes, categories and attributes so logs from different products share one structure. It simplifies normalisation, cross-tool analytics and data lake storage.
**Usage:** "If the vendor already emits OCSF, we skip writing another field-mapping parser."
**Related:** Normalization, security data lake, security data pipeline (log pipeline), STIX (Structured Threat Information eXpression)
**Plain:** A shared format that security products can use to write their records, so data from many tools looks the same and is easier to combine.
**Simple:** Everyone agreeing to write dates the same way, so calendars from different families line up.

### alert storm (alert flood)
**Meaning:** A sudden burst of alerts from one cause, such as a bad rule, a failing sensor or a real widespread attack. Grouping and rate limits keep the queue usable, because a real threat can hide in the flood.
**Usage:** "The new rule caused an alert storm, group it by host and check nothing else slipped in."
**Related:** Alert fatigue, Deduplication (grouping), Aggregation, Noisy alert
**Plain:** So many warnings arrive at once that nobody can check them properly.
**Simple:** Every car alarm in the street goes off in the thunder, including the one being broken into.

### AI SOC agent (agentic SOC, AI SOC analyst)
**Meaning:** An AI agent that investigates alerts on its own by gathering context, querying data and writing a verdict for people to review. It shortens triage, but attacker-controlled log text can influence it, so permissions and evidence trails matter.
**Usage:** "The AI SOC agent closed it as benign, but show me the queries it ran before we trust that."
**Related:** Auto-triage (automated triage), Human-in-the-loop (HITL), Prompt injection, Alert triage
**Plain:** An AI helper that does the first investigation of security warnings and explains its conclusion.
**Simple:** A fast junior detective who fills in the case file, while the chief still signs it.

### ECS (Elastic Common Schema)
**Meaning:** An open specification of common field names, such as source.ip and process.name, for logs and events in Elasticsearch. Shared names let one query or rule cover many products. Elastic donated it to OpenTelemetry in 2023 to bring it closer to the semantic conventions, but the two remain separate.
**Usage:** "Map the firewall fields to ECS, then the prebuilt rules will match."
**Related:** Normalization, OCSF (Open Cybersecurity Schema Framework), Common Information Model (CIM), ELK stack (Elastic Stack)
**Plain:** A shared list of field names, so logs from different products can be searched the same way.
**Simple:** Agreeing that every form says "surname", so nobody searches for "family name" or "last name" too.

### Google Security Operations (Google SecOps, formerly Chronicle)
**Meaning:** Google Cloud's SIEM and SOAR platform for storing and searching large volumes of security data. It normalizes logs into the Unified Data Model and expresses detections as YARA-L rules.
**Usage:** "The SecOps parser puts the username in the wrong UDM field, so the YARA-L rule never fires."
**Related:** Security Information and Event Management (SIEM), Security Orchestration, Automation and Response (SOAR), Normalization, Correlation rule
**Plain:** Google's service for collecting security logs, searching them and reacting to attacks.
**Simple:** A giant library that rewrites every incoming book in one format before shelving it.

### unified audit log (Microsoft 365 UAL, Purview Audit)
**Meaning:** The Microsoft 365 record of user and admin activity across services such as Exchange, SharePoint and Teams, searched through Purview Audit. It is the key source for mailbox compromise cases, and how long it reaches back depends on the licence.
**Usage:** "Export the unified audit log now, the inbox rule was created months ago and retention is running out."
**Related:** business email compromise (BEC), sign-in logs (identity provider logs), illicit consent grant (OAuth consent phishing), Retention policy
**Plain:** A diary of who did what in a company's Microsoft email, files and chats.
**Simple:** A hotel's record of every key card use, which is thrown away after a few months.

### MSSP (managed security service provider)
**Meaning:** A company that runs security tools for customers, such as firewalls, SIEM and monitoring, and forwards alerts. An MDR provider goes further and also investigates and responds, so contracts should state who acts on an alert.
**Usage:** "Our MSSP emailed the alert at 2 a.m. and nobody was awake, we need someone who can isolate hosts."
**Related:** MDR (managed detection and response), Security Operations Center (SOC), Triage SLA, SOC analyst
**Plain:** An outside company that watches over other companies' security equipment.
**Simple:** An alarm company that phones you about the burglar, but does not drive over.

### Security Onion
**Meaning:** A free Linux platform for threat hunting and network security monitoring that bundles tools such as Suricata, Zeek and Elasticsearch with packet capture and case handling. It is popular for labs, training and small to medium networks.
**Usage:** "Put Security Onion on a mirror port, and by tomorrow we have alerts and packets."
**Related:** Zeek (formerly Bro), Suricata, full packet capture (FPC), NDR (network detection and response)
**Plain:** A free package of network monitoring tools that work together after one installation.
**Simple:** A starter aquarium set with tank, pump and lamp in one box.
