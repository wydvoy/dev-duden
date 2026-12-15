# Threat Hunting

### Threat hunting
**Meaning:** Proactive, hypothesis-driven searching through telemetry for threats that automated alerts have not surfaced.
**Usage:** "Threat hunting this week looked for token theft the alert rules never covered."
**Related:** hypothesis, baselining, detection engineering

### Threat hunter
**Meaning:** An analyst who designs and runs hunts, combining data analysis, adversary knowledge, and creative pivoting.
**Usage:** "The hunter found nothing malicious, but proved the dataset could answer the question."
**Related:** Tier 3 analyst, hypothesis, hunt report

### Hypothesis (hunt hypothesis)
**Meaning:** A testable statement (an actor is using technique X in our environment) that a hunt tries to prove or refute.
**Usage:** "Our hypothesis: stolen tokens are replayed from unusual networks within an hour."
**Related:** threat hunting, MITRE ATT&CK, validation

### Hypothesis-driven hunting
**Meaning:** Hunts structured around explicit hypotheses derived from intelligence, incidents, or observed anomalies.
**Usage:** "Hypothesis-driven hunting beat random dashboard browsing by finding the dormant account."
**Related:** hypothesis, intelligence-led hunting, ATT&CK

### Intelligence-led hunt
**Meaning:** A hunt triggered by threat intelligence about an actor, campaign, or technique relevant to the environment.
**Usage:** "This intelligence-led hunt started from the new advisory on that ransomware group."
**Related:** threat intelligence, retroactive search, hypothesis

### Incident-led hunt
**Meaning:** A hunt spun off an incident to find related compromise beyond the confirmed hosts.
**Usage:** "The incident-led hunt found a second foothold the first containment missed."
**Related:** incident response, scoping, pivoting

### Baselining
**Meaning:** Establishing normal patterns of behaviour per user, host, or application so deviations can be judged.
**Usage:** "Baselining showed that server normally uploads two gigabytes on Sundays."
**Related:** baseline, anomaly detection, outlier analysis

### Baseline
**Meaning:** The measured normal range (counts, timing, destinations) against which current activity is compared.
**Usage:** "Set the baseline per department; one global number flags back-office staff as anomalies."
**Related:** baselining, peer group, statistical detection

### Outlier analysis
**Meaning:** Searching for entities or events lying far outside their baseline or peer group.
**Usage:** "Outlier analysis surfaced the one laptop resolving the rare domain a thousand times."
**Related:** baselining, peer-group analysis, anomaly

### Outlier
**Meaning:** A data point unusually distant from the norm that may, after review, indicate compromise or a new business process.
**Usage:** "Most outliers were the new backup agent; one was the real intrusion."
**Related:** outlier analysis, triage, benign anomaly

### Benign anomaly
**Meaning:** Statistically unusual but legitimate behaviour, such as a migration project moving unusual volumes.
**Usage:** "Document the benign anomaly so the next hunter does not re-investigate it."
**Related:** outlier, false positive, baselining

### Pivoting (pivot)
**Meaning:** Following an indicator across datasets (hash to hosts, IP to DNS queries, user to logons) to expand scope.
**Usage:** "Pivot from the hash to every host that touched it in ninety days."
**Related:** indicator, scoping, entity

### Pivot chain
**Meaning:** A sequence of linked pivots expanding from an initial seed to the full set of related activity.
**Usage:** "The pivot chain ended at the mailbox rule, which was the actual persistence."
**Related:** pivoting, timeline, scoping

### Hunt scope
**Meaning:** The defined boundaries of a hunt: data sources, time window, asset classes, and the hypothesis under test.
**Usage:** "Hunt scope is endpoints plus identity logs for the last quarter, excluding test labs."
**Related:** hypothesis, data availability, reporting

### Hunt question (analytic question)
**Meaning:** The concrete query or analysis the hunt must answer to resolve its hypothesis.
**Usage:** "The hunt question is whether any host ever queried that domain outside the sandbox."
**Related:** hypothesis, query, evidence

### Structured analytic technique
**Meaning:** A disciplined method (hypothesis testing, analysis of competing hypotheses) reducing bias in hunt conclusions.
**Usage:** "Analysis of competing hypotheses kept us from locking onto the loudest explanation."
**Related:** bias, blind spot, reporting

### Analysis of competing hypotheses (ACH)
**Meaning:** Listing explanations and scoring evidence against each, instead of confirming a favoured theory.
**Usage:** "ACH showed a service account bug explained the logons better than an attacker."
**Related:** structured analytic technique, hypothesis, evidence

### Confirmation bias (in hunting)
**Meaning:** Seeking evidence that supports the initial hypothesis while discounting contradictory findings.
**Usage:** "Confirmation bias nearly hid that the beacon was our own monitoring agent."
**Related:** structured analytic technique, ACH, blind spot

### Blind spot (hunt blind spot)
**Meaning:** An area (data source, host class, technique) the hunt or programme cannot observe at all.
**Usage:** "macOS unsigned processes are a blind spot until the new sensor lands."
**Related:** telemetry gap, sensor coverage, coverage map

### Data availability check
**Meaning:** Verifying required fields and history exist and are parseable before committing to a hunt.
**Usage:** "The data availability check killed the hunt: command lines are not logged on servers."
**Related:** telemetry requirement, hunt scope, baselining

### Hunting maturity model
**Meaning:** A staged model (for example HM-0 ad hoc to HM-3 fully integrated) describing how institutionalised hunting is.
**Usage:** "We sit at HM-2: repeatable hunts, but hypotheses still come from incidents."
**Related:** maturity, automation, programme metrics

### HM-1 / ad hoc hunting (level 1)
**Meaning:** The earliest maturity stage: infrequent, reactive hunts with no repeatable process or metrics.
**Usage:** "At HM-1 the hunt lives in one analyst's head and dies when they change teams."
**Related:** hunting maturity model, HM-2

### HM-2 / repeatable hunting (level 2)
**Meaning:** Hunts are documented and repeatable with some automation, though mostly triggered by known events.
**Usage:** "HM-2 means the next analyst can rerun last month's hunt exactly."
**Related:** hunting maturity model, playbook, automation

### HM-3 / fully integrated hunting (level 3)
**Meaning:** The highest stage: hunting integrated with detection engineering, intel, and automation, with measured outcomes.
**Usage:** "At HM-3, hunt findings become detections automatically through a promotion path."
**Related:** hunting maturity model, promotion criteria, detection engineering

### Hunt metrics
**Meaning:** Measures such as hunts run, hypotheses tested, findings, detections promoted, and time to answer.
**Usage:** "Hunt metrics count hypotheses refuted too; a clean negative is still an answer."
**Related:** maturity model, reporting, MTTD

### Negative finding (clean hunt)
**Meaning:** A hunt that completes without finding malicious activity, evidencing (within its scope) absence of that behaviour.
**Usage:** "Report the negative finding with its scope, so nobody over-claims 'we are clean.'"
**Related:** hunt report, hypothesis, blind spot

### Positive finding (hunt hit)
**Meaning:** Evidence discovered by a hunt of previously undetected malicious activity, usually spawning an incident.
**Usage:** "The hunt hit turned into a severity-two incident within the hour."
**Related:** incident, escalation, scoping

### Hunt evidence
**Meaning:** The queries, results, timestamps, and artefacts preserving how a finding was reached and can be reproduced.
**Usage:** "Attach hunt evidence to the ticket: query, window, and the raw rows that matter."
**Related:** chain of custody, reproducibility, report

### Reproducibility (in hunting)
**Meaning:** Another analyst with the same query and window reaches the same result from the recorded evidence.
**Usage:** "Reproducibility failed because the dashboard used a rolling window nobody recorded."
**Related:** hunt evidence, saved search, reporting

### Hunt report
**Meaning:** A written record of hypothesis, scope, method, findings, limitations, and recommended detections or fixes.
**Usage:** "The hunt report lists the telemetry gap as the main limitation, not a footnote."
**Related:** negative finding, positive finding, backlog

### Hunt backlog (hunt ideas queue)
**Meaning:** Prioritised list of future hypotheses from intel, incidents, and coverage gaps awaiting hunter capacity.
**Usage:** "The hunt backlog is ranked by actor relevance, not by who shouted loudest."
**Related:** detection backlog, prioritisation, intelligence-led hunt

### Statistical hunting
**Meaning:** Using distributions, clustering, and peer comparisons rather than known-bad lists to find anomalies.
**Usage:** "Statistical hunting caught the slow exfiltration no indicator ever named."
**Related:** outlier analysis, baselining, machine learning

### Clustering (in hunts)
**Meaning:** Grouping similar events or entities algorithmically to reveal campaigns hidden in volume.
**Usage:** "Clustering by command-line fragments grouped forty hosts into one story."
**Related:** statistical hunting, aggregation, campaign

### Rare command hunting
**Meaning:** Searching for commands, flags, or parents that almost never occur in the environment.
**Usage:** "Rare command hunting found certutil downloads on exactly two workstations."
**Related:** outlier analysis, command-line detection, baselining

### Rare process hunting
**Meaning:** Ranking process names, parents, and paths by rarity to surface living-off-the-land abuse.
**Usage:** "Rare process hunting put an unsigned rundll32 child at the top of the list."
**Related:** process tree, peer group, behavioural detection

### DNS hunting
**Meaning:** Analysing query names, lengths, volumes, and rarity to find tunnelling, DGA, or newly seen domains.
**Usage:** "DNS hunting grouped the long subdomains by parent domain and found the tunnel."
**Related:** DNS tunnelling detection, rare domain, pivoting

### Rare domain (newly seen domain)
**Meaning:** A domain seldom or never resolved in the environment, weighted more suspicious when paired with execution.
**Usage:** "A rare domain plus a first-seen process is a hunt, not a blip."
**Related:** DNS hunting, first-seen, indicator

### First-seen analysis
**Meaning:** Determining when an artefact (hash, process, domain, user behaviour) appeared for the first time.
**Usage:** "First-seen analysis dated the persistence mechanism to the phishing email."
**Related:** timeline, pivoting, rare domain

### Identity hunting (hunt for account misuse)
**Meaning:** Hunting across identity logs for token theft, impossible travel, privilege abuse, and dormant-account use.
**Usage:** "Identity hunting found the service account logging in interactively at night."
**Related:** impossible travel, token theft, dormant account

### Dormant account use
**Meaning:** Logon or activity by an account inactive for an extended period, a classic persistence and access signal.
**Usage:** "Dormant account use on a finance system paged us before any malware alert."
**Related:** identity hunting, baseline, account lifecycle

### Impossible travel
**Meaning:** Logons for one identity from distant locations faster than physical travel permits.
**Usage:** "Impossible travel fired, but the second leg was our own VPN egress point."
**Related:** identity hunting, anonymisation (VPN), risk score

### Beaconing hunt
**Meaning:** Looking for regular-interval outbound connections with small, consistent payloads typical of C2 implants.
**Usage:** "The beaconing hunt used jitter analysis, so fixed sixty-second timing was not required."
**Related:** C2, statistical hunting, network telemetry

### Jitter (timing variation in beacons)
**Meaning:** Randomised delay added between beacons to defeat naive fixed-interval detection.
**Usage:** "Jitter up to thirty percent still leaves a statistical heartbeat we can hunt."
**Related:** beaconing hunt, anomaly detection, C2

### Long-dwell hunting
**Meaning:** Hunting for low-and-slow intrusions present for weeks or months below alert thresholds.
**Usage:** "Long-dwell hunting lowered thresholds and widened the window to six months."
**Related:** dwell time, baseline, retroactive search

### Dwell time
**Meaning:** The period an attacker remains undetected inside an environment before discovery or eviction.
**Usage:** "Dwell time was ninety days because the technique had no telemetry at all."
**Related:** long-dwell hunting, MTTD, discovery

### Hunt-to-detection handoff
**Meaning:** The formal transfer of a hunt finding into detection engineering with owner, test cases, and acceptance criteria.
**Usage:** "The hunt-to-detection handoff includes the benign examples that nearly deduped it."
**Related:** promotion criteria, detection backlog, validation

### Automated hunting (continuous hunt)
**Meaning:** Scheduled analytic searches that run hunting-style queries continuously rather than as one-off projects.
**Usage:** "Automated hunting runs the rare-command query hourly and only pages on a hit."
**Related:** hunting maturity, saved search, SOAR

### Embedded hunting (in SOC operations)
**Meaning:** Hunters working shift operations so hunts start from daily anomalies, not a separate queue.
**Usage:** "Embedded hunting turned yesterday's odd aggregate into this morning's scoped hunt."
**Related:** SOC, outlier analysis, HM-3

### Hunt automation (query library)
**Meaning:** A maintained library of versioned hunt queries with documented purpose, scope, and expected results.
**Usage:** "Our hunt automation library has owners and review dates, like detection rules."
**Related:** automated hunting, detection as code, reproducibility

### Exploratory analysis (discovery phase)
**Meaning:** Unstructured first look at new data to learn its shape, quality, and interesting dimensions before hypothesing.
**Usage:** "Two hours of exploratory analysis showed parent IDs were useless in that dataset."
**Related:** data availability check, baselining, hunt scope

### Data profiling (dataset profiling)
**Meaning:** Summarising a source's fields, cardinality, completeness, and time coverage before hunting in it.
**Usage:** "Data profiling revealed the user field was empty on forty percent of events."
**Related:** exploratory analysis, parsing, source health

### Hunt tooling (hunt platform)
**Meaning:** The query, visualisation, and case tools hunters use to search across sources and record findings.
**Usage:** "Hunt tooling matters less than having command-line history in the first place."
**Related:** SIEM, query language, case management
