# SOC and SIEM

### Security Operations Center (SOC)
**Meaning:** The team and facility responsible for continuously monitoring, triaging, and responding to security alerts across an organisation.
**Usage:** "The SOC picked up the beaconing alert at 03:14 and escalated it within ten minutes."
**Related:** SIEM, alert triage, escalation

### Security Information and Event Management (SIEM)
**Meaning:** A platform that collects, normalises, stores, and searches security logs and events, and generates alerts from correlation rules.
**Usage:** "We search three days of logs in the SIEM before we call it a false positive."
**Related:** log source, correlation, ingestion

### Security event
**Meaning:** A single recorded occurrence in a system or log, such as a logon, a process start, or a firewall deny.
**Usage:** "One failed logon is just an event; fifty in a minute is a pattern."
**Related:** security incident, alert, log source

### Security incident
**Meaning:** A confirmed or suspected breach or disruption of policy that requires investigation and response, beyond a single alert.
**Usage:** "It stopped being an alert and became an incident once the host showed credential dumping."
**Related:** alert, escalation, incident response

### Alert
**Meaning:** A notification generated when telemetry matches a detection rule, threshold, or analytic condition.
**Usage:** "That alert fired on three hosts at once, so nobody treated it as noise."
**Related:** correlation rule, severity, false positive

### Alert triage
**Meaning:** The first-pass review of an alert to decide whether it is real, benign, or needs deeper investigation.
**Usage:** "Triage took four minutes: the process was the approved patch agent, so we closed it."
**Related:** Tier 1 analyst, false positive, enrichment

### Tier 1 analyst
**Meaning:** The entry-level SOC role that performs initial alert triage, gathers context, and escalates genuine findings.
**Usage:** "Tier 1 confirmed the user was travelling, so the impossible-travel alert was expected."
**Related:** alert triage, Tier 2 analyst, escalation

### Tier 2 analyst
**Meaning:** An experienced analyst who investigates escalated alerts, pivots across data sources, and determines scope.
**Usage:** "Tier 2 found the same hash on two more hosts and opened an incident."
**Related:** Tier 1 analyst, Tier 3 analyst, threat hunting

### Tier 3 analyst
**Meaning:** A senior specialist brought in for complex incidents, deep forensic analysis, and detection improvement.
**Usage:** "Tier 3 took over because the malware was fileless and lived only in memory."
**Related:** Tier 2 analyst, forensics, detection engineering

### SOC manager
**Meaning:** The person accountable for staffing, metrics, tooling, and service levels of the operations center.
**Usage:** "The SOC manager paused new rule deployments until the backlog was under an hour."
**Related:** SLA, MTTD, shift handover

### Escalation
**Meaning:** Raising an alert or incident to a higher tier, team, or authority for deeper handling.
**Usage:** "Escalation happened when triage found password-family actions on a domain controller."
**Related:** escalation path, Tier 2 analyst, incident commander

### Escalation path
**Meaning:** The predefined chain of roles and teams an alert moves through as severity or complexity grows.
**Usage:** "The escalation path for ransomware skips Tier 2 and pages the incident commander directly."
**Related:** escalation, severity, on-call

### On-call rotation
**Meaning:** A scheduled roster of analysts who handle alerts and incidents outside normal hours.
**Usage:** "I am on call this weekend, so severity-one alerts come straight to my phone."
**Related:** shift work, escalation, SLA

### Follow-the-sun coverage
**Meaning:** A staffing model handing monitoring between regional SOC teams around the clock.
**Usage:** "With follow-the-sun coverage, the night shift in one region hands untriaged alerts to the next."
**Related:** shift handover, on-call rotation, SOC

### Shift handover
**Meaning:** The transfer of open alerts, incidents, and watch items from one shift to the next, usually with notes.
**Usage:** "The handover flagged a slow brute force we are watching but not yet escalating."
**Related:** follow-the-sun coverage, case management, on-call rotation

### Log source
**Meaning:** Any system or application that produces logs or telemetry for collection, such as a firewall, server, or cloud service.
**Usage:** "The domain controllers are our highest-value log source for authentication events."
**Related:** log forwarder, ingestion, parsing

### Log forwarder (agent, shipper)
**Meaning:** Software installed on a host or network device that collects logs and forwards them to a collector or SIEM.
**Usage:** "The forwarder stopped after the reboot, which is why we have a gap."
**Related:** log source, ingestion, syslog

### Syslog
**Meaning:** A standard protocol and format for sending log messages from devices to a collector, commonly over UDP or TCP port 514.
**Usage:** "The firewall sends denies via syslog, but timestamps arrive in UTC without a zone."
**Related:** log forwarder, parsing, ingestion

### Ingestion
**Meaning:** The process of receiving, transporting, and storing log data into the SIEM pipeline.
**Usage:** "Ingestion lag spiked to twenty minutes, so fresh alerts were delayed."
**Related:** log forwarder, parsing, retention

### Parsing
**Meaning:** Converting raw log text into structured fields according to a known format or pattern.
**Usage:** "Parsing broke after the vendor changed the log format in the last upgrade."
**Related:** normalization, field extraction, log source

### Normalization
**Meaning:** Mapping differently named fields from many sources into a common schema so one query works everywhere.
**Usage:** "Normalization maps source_ip, src_ip, and client_ip to the same field."
**Related:** parsing, Common Information Model, field extraction

### Common Information Model (CIM)
**Meaning:** A shared field and naming standard mandated by a SIEM vendor so normalised data behaves consistently.
**Usage:** "We built the search to the CIM web schema, so it works across every normalised source."
**Related:** normalization, field extraction, search

### Field extraction
**Meaning:** Pulling named values out of raw log text with patterns, so they become searchable fields.
**Usage:** "Field extraction finally gave us a clean process name instead of a full command line blob."
**Related:** parsing, normalization, indexed fields

### Correlation
**Meaning:** Combining events from multiple sources over time or sequence to detect behaviour no single event reveals.
**Usage:** "Correlation linked the password spray, the logon success, and the new mailbox rule."
**Related:** correlation rule, aggregation, alert

### Correlation rule
**Meaning:** A detection defined in the SIEM that fires when a sequence, threshold, or join of events matches.
**Usage:** "The correlation rule needs five failed logons then a success from the same source."
**Related:** correlation, threshold, alert

### Correlation search
**Meaning:** A scheduled or real-time query that evaluates events against correlation logic and produces alerts or notable events.
**Usage:** "The correlation search runs every five minutes and only pages on high severity."
**Related:** correlation rule, saved search, threshold

### Event enrichment
**Meaning:** Adding context to an event (user, asset, reputation, or geography) at ingestion or triage time.
**Usage:** "Enrichment told us the host was a test server, so we lowered the priority."
**Related:** lookup table, asset inventory, triage

### Lookup table (watchlist)
**Meaning:** A curated reference list in the SIEM, such as known bad hashes or approved admin hosts, joined against events.
**Usage:** "The hash landed on the watchlist yesterday, so this morning it fired immediately."
**Related:** enrichment, IOC, suppression

### Alert severity (priority)
**Meaning:** A rating of urgency and impact assigned to an alert, controlling response time and escalation.
**Usage:** "We raised severity because the account was a domain admin, not a normal user."
**Related:** SLA, escalation, MTTD

### False positive (FP)
**Meaning:** An alert that correctly matched a rule but reflects benign activity rather than an attack.
**Usage:** "The vulnerability scanner caused the false positive; we suppressed its service account."
**Related:** true positive, tuning, suppression

### True positive (TP)
**Meaning:** An alert that correctly identifies genuinely malicious or policy-violating activity.
**Usage:** "That was a true positive: the callback domain was confirmed malicious."
**Related:** false positive, fidelity, detection coverage

### False negative (FN)
**Meaning:** Malicious activity that produced no alert because no rule matched or telemetry was missing.
**Usage:** "The postmortem found a false negative: the attack used a tool we never log."
**Related:** detection coverage, sensor gap, recall

### False positive rate (FPR)
**Meaning:** The share of alerts that turn out benign, used to judge rule quality and analyst load.
**Usage:** "At a 90 percent false positive rate, nobody trusts that rule any more."
**Related:** precision, alert fidelity, tuning

### Precision
**Meaning:** Of all alerts fired, the fraction that were true positives; high precision means little wasted triage.
**Usage:** "Precision improved once we required two independent signals before firing."
**Related:** false positive rate, recall, fidelity

### Recall (sensitivity)
**Meaning:** Of all real attacks present, the fraction the detection actually caught.
**Usage:** "Recall matters more than precision for ransomware, even if it costs some noise."
**Related:** false negative, precision, coverage

### Alert fidelity
**Meaning:** How reliably an alert represents real risk, combining precision and context quality.
**Usage:** "Low-fidelity alerts get auto-closed; high-fidelity ones page a human."
**Related:** precision, enrichment, threshold

### Alert fatigue
**Meaning:** Analyst desensitisation caused by handling excessive low-value alerts, leading to missed real attacks.
**Usage:** "Alert fatigue is why we deleted forty noisy rules last quarter."
**Related:** false positive rate, tuning, queue backlog

### Noisy alert
**Meaning:** An alert that fires frequently on benign activity and dominates triage effort.
**Usage:** "That port-scan rule is so noisy Tier 1 asked for it to be tuned or retired."
**Related:** false positive, tuning, suppression

### Alert tuning
**Meaning:** Adjusting a rule's logic, thresholds, or exceptions to cut false positives without losing true detection.
**Usage:** "Tuning added a known-scanner exception and the alert volume dropped by half."
**Related:** suppression, false positive, detection engineering

### Suppression (exclusion)
**Meaning:** A deliberate exception preventing a rule from firing for known benign activity in a defined scope.
**Usage:** "We added a suppression for the backup window, scoped to that service account only."
**Related:** tuning, allowlist, false positive

### Deduplication (grouping)
**Meaning:** Collapsing repeated alerts for the same host, user, or behaviour into one case.
**Usage:** "Deduplication grouped 300 scan alerts into a single incident ticket."
**Related:** aggregation, case management, alert

### Aggregation
**Meaning:** Summarising many events into counts or rates over a window before deciding to alert.
**Usage:** "Aggregation turned ten thousand denies into one threshold breach."
**Related:** aggregation window, threshold, correlation

### Aggregation window
**Meaning:** The time slice (such as five minutes) over which events are counted before a rule evaluates.
**Usage:** "The window is five minutes; stretching it to an hour would dilute a fast spray."
**Related:** aggregation, threshold, correlation

### Threshold
**Meaning:** The count or value an aggregated metric must reach before an alert fires.
**Usage:** "The threshold is twenty failures in five minutes from one source address."
**Related:** aggregation window, correlation rule, tuning

### Retention policy
**Meaning:** How long raw and normalised logs are kept, and in which storage tier, before deletion.
**Usage:** "Retention is ninety days hot, then cold archive, to meet audit requirements."
**Related:** hot storage, cold storage, ingestion

### Hot storage
**Meaning:** Fast, expensive SIEM storage for recent logs that supports interactive search and live alerting.
**Usage:** "Hot storage holds the last thirty days; older data moves to warm indexes."
**Related:** warm storage, cold storage, retention policy

### Cold storage (archive)
**Meaning:** Cheap, slow storage for aged logs kept for compliance and later forensic retrieval.
**Usage:** "We restored the logs from cold storage for the audit, which took a day."
**Related:** hot storage, retention policy, search

### Indexing
**Meaning:** Building searchable structures over ingested events so queries return quickly.
**Usage:** "Indexing lagged after the burst, so searches missed the newest minutes."
**Related:** ingestion, search, field extraction

### Saved search
**Meaning:** A named, reusable query stored in the SIEM, often on a schedule or dashboard.
**Usage:** "Run the saved search for token replay before you open a new ticket."
**Related:** correlation search, dashboard, query language

### SIEM query language (SPL, KQL)
**Meaning:** The platform-specific language used to search and correlate events, such as Splunk SPL or Microsoft KQL.
**Usage:** "I will write the KQL first, then port it to the other SIEM."
**Related:** saved search, correlation, parsing

### SOC dashboard
**Meaning:** A live view of alert volumes, severity queues, service levels, and data-source health for operators.
**Usage:** "The dashboard shows one source silent and the high-severity queue empty."
**Related:** SLA, ingestion health, case management

### Case management
**Meaning:** Tracking alerts and incidents as cases with owner, status, notes, and evidence through to closure.
**Usage:** "Keep every pivot in the case notes, not in chat, so the next shift can follow."
**Related:** ticketing, shift handover, incident

### Ticket (incident ticket)
**Meaning:** The tracked work item created for an alert or incident, holding assignment and lifecycle state.
**Usage:** "Open a ticket before you contain anything, so actions are auditable."
**Related:** case management, SLA, escalation

### Runbook
**Meaning:** A step-by-step procedure an analyst follows for a named alert type or scenario.
**Usage:** "The runbook says isolate only after confirming the process tree is malicious."
**Related:** playbook, triage, containment

### MTTD (mean time to detect)
**Meaning:** Average elapsed time from an attack beginning to an alert or detection firing.
**Usage:** "MTTD fell from two hours to six minutes after we onboarded DNS logs."
**Related:** MTTR, SLA, detection coverage

### MTTR (mean time to respond / resolve)
**Meaning:** Average time from detection to containment or resolution, depending on the team's definition.
**Usage:** "MTTR improved because containment is now one click from the case."
**Related:** MTTD, SLA, containment

### Triage SLA
**Meaning:** The target time within which an alert of a given severity must receive first review.
**Usage:** "We breached the triage SLA on scans because three rules fired during the outage."
**Related:** severity, MTTD, dashboard

### Log onboarding
**Meaning:** The project of connecting a new log source to the SIEM: transport, parsing, normalisation, testing, and alerting.
**Usage:** "Log onboarding for the cloud audit trail took a week, mostly on field mapping."
**Related:** log source, parsing, normalization

### Source health (ingestion health)
**Meaning:** Checks that each log source is sending complete, timely, parseable data, with gap alerting.
**Usage:** "Source health flagged the collector as silent before anyone noticed missing alerts."
**Related:** ingestion, dashboard, sensor gap

### Null queue (unparsed events)
**Meaning:** Events that arrived but failed parsing, landing in a holding area with reduced searchability.
**Usage:** "Half the firewall logs sat in the null queue until we fixed the timestamp field."
**Related:** parsing, field extraction, source health
