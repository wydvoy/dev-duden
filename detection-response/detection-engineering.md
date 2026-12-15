# Detection Engineering

### Detection engineering
**Meaning:** The discipline of designing, testing, deploying, and maintaining detections as engineered products with coverage goals and quality metrics.
**Usage:** "Detection engineering treats every rule like code: versioned, reviewed, and tested."
**Related:** Sigma, YARA, detection coverage

### Detection rule (analytic)
**Meaning:** Logic that examines telemetry and emits an alert when a defined malicious pattern or behaviour occurs.
**Usage:** "That detection rule fired on the parent-child anomaly, not on the hash."
**Related:** signature detection, behavioural detection, Sigma

### Sigma
**Meaning:** A generic, vendor-neutral format for writing detection rules that can be converted to most SIEM query languages.
**Usage:** "Write it once in Sigma, then convert it for both our SIEMs."
**Related:** YARA, detection rule, rule conversion

### YARA rule
**Meaning:** A pattern-matching rule that identifies malware files or memory regions by strings, byte patterns, and structural features.
**Usage:** "The YARA rule matched the unpacked payload in memory, not the packed file on disk."
**Related:** Sigma, signature detection, malware analysis

### Signature-based detection
**Meaning:** Detection matching known indicators such as hashes, domains, or file patterns of previously seen attacks.
**Usage:** "Signature-based detection caught the known ransomware, but missed the new variant."
**Related:** behavioural detection, IOC, YARA

### Behavioural detection
**Meaning:** Detection based on sequences and patterns of actions (process, file, and network behaviour) rather than known artefacts.
**Usage:** "Behavioural detection flagged PowerShell spawning Word, even though the payload was new."
**Related:** anomaly detection, signature detection, EDR

### Anomaly detection
**Meaning:** Flagging activity that deviates statistically or contextually from an established baseline of normal behaviour.
**Usage:** "Anomaly detection noticed the service account authenticating at 3 a.m. from a new country."
**Related:** baselining, behavioural detection, outlier

### Anomaly vs signature trade-off
**Meaning:** Anomalies catch novel attacks but generate more false positives; signatures are precise but miss variants.
**Usage:** "We accept the anomaly trade-off here because this host talks to the internet."
**Related:** precision, recall, false positive

### Detection coverage
**Meaning:** The proportion of relevant attack techniques and scenarios for which working detections exist.
**Usage:** "Coverage is strong for credential access and weak for exfiltration over DNS."
**Related:** MITRE ATT&CK mapping, coverage map, purple team

### Coverage map
**Meaning:** A visual matrix, often by ATT&CK technique, showing where detection coverage is strong, partial, or absent.
**Usage:** "The coverage map shows we log the technique but have no rule for it yet."
**Related:** detection coverage, ATT&CK mapping, telemetry gap

### MITRE ATT&CK mapping
**Meaning:** Labelling detections with ATT&CK tactic and technique IDs so coverage and gaps are comparable.
**Usage:** "Every new rule gets an ATT&CK mapping before it merges, starting with T1059.001."
**Related:** ATT&CK, detection coverage, threat intelligence

### ATT&CK technique
**Meaning:** A specific adversary behaviour in the MITRE ATT&CK knowledge base, identified by an ID such as T1078.
**Usage:** "Valid accounts is technique T1078, which is where our coverage is thinnest."
**Related:** tactic, ATT&CK mapping, TTP

### ATT&CK tactic
**Meaning:** The adversary's goal at a stage of an intrusion, such as persistence, privilege escalation, or exfiltration.
**Usage:** "We grouped the gaps by tactic to see which phase of the kill chain is blind."
**Related:** technique, kill chain, detection coverage

### Rule tuning (detection tuning)
**Meaning:** Iteratively refining logic, thresholds, and exceptions using real alert outcomes to improve fidelity.
**Usage:** "Tuning added parent-process context, cutting false positives by eighty percent."
**Related:** false positive, suppression, alert fidelity

### Unit testing detections
**Meaning:** Testing a rule against known malicious and benign sample events, like software unit tests, before deployment.
**Usage:** "Unit testing detections caught a field-name typo that would have silenced the rule."
**Related:** detection as code, replay, validation

### Detection as code
**Meaning:** Managing detections in version control with review, CI checks, and automated deployment like application code.
**Usage:** "With detection as code, every rule change needs a pull request and a test run."
**Related:** unit testing detections, Sigma, version control

### Atomic test (replay test)
**Meaning:** Playing a single attack technique, or replaying recorded events, against a rule to verify it fires.
**Usage:** "An atomic test for credential dumping confirmed the rule fires in the lab SIEM."
**Related:** purple teaming, validation, unit testing detections

### Rule validation (shakeout)
**Meaning:** Running a new detection in audit or silent mode to measure volume and fidelity before alerting humans.
**Usage:** "Validation ran for two weeks; it would have fired forty times a day on benign admin work."
**Related:** deployment, false positive rate, tuning

### Silent mode (audit mode)
**Meaning:** Operating a rule so it logs would-be alerts without paging analysts, used for tuning and measurement.
**Usage:** "Keep it in silent mode until precision is proven, then enable paging."
**Related:** validation, alert fidelity, deployment

### Detection deployment
**Meaning:** Promoting a tested rule to production, with staged rollout and a rollback path.
**Usage:** "Deployment is staged by region so a bad rule cannot flood every queue at once."
**Related:** validation, change management, rollback

### False positive feedback loop
**Meaning:** Feeding analyst dispositions back into rule improvement, exceptions, and training data.
**Usage:** "The feedback loop turned last month's false positives into a tighter rule."
**Related:** tuning, triage, precision

### Analyst feedback (disposition)
**Meaning:** The recorded verdict on an alert (true or false positive) used to measure and improve detections.
**Usage:** "Disposition every alert; without it we cannot compute precision."
**Related:** false positive feedback loop, precision, case management

### Telemetry requirement (data prerequisite)
**Meaning:** The log fields and sources a detection needs before it can possibly work.
**Usage:** "The rule needs command-line logging; without it the detection is just wishful thinking."
**Related:** log source, sensor coverage, endpoint telemetry

### Detections per technique gap
**Meaning:** A technique for which telemetry exists but no detection logic has been built or tuned yet.
**Usage:** "That is a logic gap, not a telemetry gap: we already collect the events."
**Related:** coverage map, telemetry gap, backlog

### Telemetry gap
**Meaning:** Missing or insufficient logging that makes a class of attacks undetectable regardless of rules.
**Usage:** "The telemetry gap on macOS processes is why that technique shows as uncovered."
**Related:** sensor coverage, log source, detection coverage

### Hunting-informed detection
**Meaning:** A detection created from a threat-hunting finding, promoted when hunts show the pattern recurs.
**Usage:** "The hunt found token theft twice, so we promoted it to a hunting-informed detection."
**Related:** threat hunting, hypothesis, promotion criteria

### Promotion criteria
**Meaning:** Conditions (recurrence, fidelity, coverage value) a hunt finding must meet to become a production alert.
**Usage:** "It met promotion criteria after firing correctly on three separate hunts."
**Related:** hunting-informed detection, validation, silent mode

### Behavioural rule (sequence detection)
**Meaning:** A rule correlating ordered steps, such as foothold then discovery then exfiltration, within a window.
**Usage:** "The behavioural rule needs the sequence, so a lone discovery command stays silent."
**Related:** correlation, behavioural detection, ATT&CK

### Threshold-based analytic
**Meaning:** A detection counting events (failures, connections, bytes) against a volume threshold.
**Usage:** "A threshold-based analytic catches slow spraying that a single-event rule misses."
**Related:** aggregation window, correlation rule, tuning

### Statistical baseline detection
**Meaning:** A rule modelling normal counts or ratios per user or host and alerting on significant deviation.
**Usage:** "The statistical baseline flagged exfiltration when uploads hit ten times the norm."
**Related:** baselining, anomaly detection, outlier

### Machine-learning detection (ML analytic)
**Meaning:** A model trained on labelled data that scores events or sequences for maliciousness.
**Usage:** "The ML analytic scores process trees; we still require a rule for paging."
**Related:** anomaly detection, behavioural detection, scoring

### Risk-based alerting (RBA)
**Meaning:** Accumulating risk points from weak signals per user or host and alerting when the total crosses a threshold.
**Usage:** "Risk-based alerting paged only when the same user hit four weak signals in an hour."
**Related:** risk score, aggregation, correlation

### Risk score
**Meaning:** A numeric suspicion level accumulated from multiple signals for an entity such as a user or device.
**Usage:** "His risk score crossed the line after the impossible travel plus a new device."
**Related:** risk-based alerting, entity, scoring

### Entity (host, user, account)
**Meaning:** The principal object (device, user, service account) whose activity is aggregated and judged over time.
**Usage:** "Correlate by entity, not by IP, or DHCP will scatter the story."
**Related:** risk score, pivoting, aggregation

### Peer-group analysis
**Meaning:** Comparing an entity's behaviour to similar peers (same role, department, or host type) to spot outliers.
**Usage:** "Peer-group analysis showed she was the only accountant touching that server."
**Related:** baselining, anomaly detection, outlier

### Rare-event detection
**Meaning:** Alerting on events that almost never occur legitimately, such as a workstation initiating a domain transfer.
**Usage:** "Rare-event detection fired on lsass access from a non-security tool."
**Related:** anomaly detection, precision, behavioural detection

### Canary / honey detection
**Meaning:** A decoy credential, file, or host whose any use is inherently suspicious and high-fidelity.
**Usage:** "The canary token fired the moment the attacker opened the decoy document."
**Related:** honeypot, high fidelity, tripwire

### Tripwire detection
**Meaning:** A simple, high-confidence trigger on a narrow, almost-never-legitimate action.
**Usage:** "That tripwire (disabling the sensor) pages immediately, no triage needed."
**Related:** canary, rare-event detection, severity

### High-fidelity detection
**Meaning:** A detection whose alerts are almost always true positives, suitable for automated response.
**Usage:** "Only high-fidelity detections are wired to auto-isolate the host."
**Related:** precision, SOAR, automated containment

### Low-fidelity detection
**Meaning:** A detection with many false positives, used mainly for hunting or risk scoring rather than paging.
**Usage:** "Keep that one low-fidelity: it feeds risk scores but never pages alone."
**Related:** risk-based alerting, silent mode, tuning

### Detection backlog (engineering backlog)
**Meaning:** Prioritised queue of wanted detections, ranked by threat relevance, coverage gaps, and telemetry readiness.
**Usage:** "Ransomware behaviours top the backlog this quarter, ahead of generic scan rules."
**Related:** coverage map, threat intelligence, prioritisation

### Detection prioritisation
**Meaning:** Choosing which detections to build first based on threat actor behaviour, asset criticality, and feasibility.
**Usage:** "Prioritisation follows observed actor TTPs, not whichever blog post is loudest."
**Related:** backlog, ATT&CK mapping, threat intel

### Purple teaming
**Meaning:** Joint red-and-blue exercises where attacks are replayed and detections are tested and improved together.
**Usage:** "Purple teaming found the rule fired but nobody owned the alert."
**Related:** atomic test, validation, coverage

### Red-team-informed detection
**Meaning:** Detections built or tuned from red-team exercise findings to close demonstrated blind spots.
**Usage:** "The red-team-informed detection now covers the living-off-the-land path they used."
**Related:** purple teaming, exercise findings, coverage gap

### Living-off-the-land detection (LotL)
**Meaning:** Rules targeting abuse of legitimate system tools such as PowerShell, rundll32, or certutil.
**Usage:** "Living-off-the-land detection keys on the odd parent and encoded command, not the binary name."
**Related:** behavioural detection, LOLBins, Sigma

### Command-line detection
**Meaning:** Rules analysing full process command lines for suspicious flags, encoding, and download cradles.
**Usage:** "Command-line detection caught the encoded PowerShell even though the hash was clean."
**Related:** process creation, Sysmon, behavioural detection

### Process-tree analytic
**Meaning:** A detection reasoning over parent-child process relationships rather than isolated processes.
**Usage:** "The process-tree analytic flagged Office spawning a shell spawning rundll32."
**Related:** behavioural detection, endpoint telemetry, correlation

### Network-behaviour detection (beaconing analytic)
**Meaning:** Detecting regular-interval callbacks and unusual destination patterns in network telemetry.
**Usage:** "Beaconing analytic found a sixty-second heartbeat to a rare domain."
**Related:** DNS analysis, anomaly detection, C2

### DNS-tunnelling detection
**Meaning:** Rules spotting data exfiltrated or tunnelled through unusually long or high-volume DNS queries.
**Usage:** "DNS-tunnelling detection fired on subdomain lengths no browser produces."
**Related:** network-behaviour detection, exfiltration, log source

### Exfiltration analytic
**Meaning:** A detection measuring outbound volume, destination rarity, and encoding to spot data leaving the network.
**Usage:** "The exfiltration analytic compares tonight's upload to the host's ninety-day baseline."
**Related:** DNS tunnelling, baselining, DLP

### Rule conversion (Sigma backend)
**Meaning:** Translating a vendor-neutral rule into a specific SIEM's query syntax and field names.
**Usage:** "Rule conversion broke on a field our SIEM names differently: check the backend mapping."
**Related:** Sigma, normalization, field extraction

### Logic error (blind rule)
**Meaning:** A deployed rule that can never fire correctly due to a typo, wrong field, or unreachable condition, creating false confidence.
**Usage:** "That was a blind rule for six months; the field name changed in an upgrade."
**Related:** unit testing detections, validation, false negative

### Detection decay
**Meaning:** Gradual loss of detection effectiveness as environments, tools, and attacker techniques change around static rules.
**Usage:** "Detection decay is why we replay the test set every quarter."
**Related:** tuning, validation, coverage map

### Rule retirement
**Meaning:** Deliberately removing a rule that is obsolete, duplicated, or costs more triage than threat value it returns.
**Usage:** "Rule retirement freed forty analyst-hours a week from one legacy scan rule."
**Related:** tuning, false positive rate, backlog

### Detection metrics (effectiveness)
**Meaning:** Measures such as precision, recall, MTTD, volume, and coverage used to judge a detection programme.
**Usage:** "Detection metrics show precision up, but coverage for persistence still lagging."
**Related:** precision, recall, MTTD

### MITRE ATT&CK Navigator (coverage layer)
**Meaning:** A visualisation layer marking techniques as covered or uncovered to communicate detection posture.
**Usage:** "Export the Navigator layer with the report so leadership sees the blind spots."
**Related:** coverage map, ATT&CK mapping, technique
