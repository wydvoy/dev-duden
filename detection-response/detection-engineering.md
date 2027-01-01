# Detection Engineering

### Detection engineering
**Meaning:** The discipline of designing, testing, deploying, and maintaining detections as engineered products with coverage goals and quality metrics.
**Usage:** "Detection engineering treats every rule like code: versioned, reviewed, and tested."
**Related:** Sigma, YARA, detection coverage
**Plain:** The practice of building security alerts like products: designing, testing, launching and maintaining them, with goals for what they should cover and measures of how good they are.
**Simple:** A security team writes each alarm rule, tests it on sample data, reviews it together, and tracks how often it's right.

### Detection rule (analytic)
**Meaning:** Logic that examines telemetry and emits an alert when a defined malicious pattern or behaviour occurs.
**Usage:** "That detection rule fired on the parent-child anomaly, not on the hash."
**Related:** signature detection, behavioural detection, Sigma
**Plain:** Logic that looks through activity records from computers and networks and raises an alert when a defined suspicious pattern or behavior appears.
**Simple:** A rule watches sign-ins and rings an alarm when one account fails to sign in from many places.

### Sigma
**Meaning:** A generic, vendor-neutral format for writing detection rules that can be converted to most SIEM query languages.
**Usage:** "Write it once in Sigma, then convert it for both our SIEMs."
**Related:** YARA, detection rule, rule conversion
**Plain:** A shared, product-neutral format for writing detection rules, which tools can convert into the search languages of most security log systems.
**Simple:** A team writes one alarm rule once, and it's translated so two different security tools can both run it.

### YARA rule
**Meaning:** A pattern-matching rule that identifies malware files or memory regions by strings, byte patterns, and structural features.
**Usage:** "The YARA rule matched the unpacked payload in memory, not the packed file on disk."
**Related:** Sigma, signature detection, malware analysis
**Plain:** A pattern-matching rule that spots known harmful software in files or memory by looking for specific text, byte sequences and file structure.
**Simple:** Like a wanted poster listing a tattoo, a scar and a phrase: any file matching all three gets flagged.

### Signature-based detection
**Meaning:** Detection matching known indicators such as hashes, domains, or file patterns of previously seen attacks.
**Usage:** "Signature-based detection caught the known ransomware, but missed the new variant."
**Related:** behavioural detection, IOC, YARA
**Plain:** Detection that matches known fingerprints of earlier attacks, such as file fingerprints, web addresses, or file patterns.
**Simple:** Virus software recognizes a known bad file instantly, but a slightly changed copy slips past unnoticed.

### Behavioural detection
**Meaning:** Detection based on sequences and patterns of actions (process, file, and network behaviour) rather than known artefacts.
**Usage:** "Behavioural detection flagged PowerShell spawning Word, even though the payload was new."
**Related:** anomaly detection, signature detection, EDR
**Plain:** Detection that watches what programs do, the order of their actions on files, processes and the network, rather than looking for known bad files.
**Simple:** A brand-new harmful file is unknown, but it gets caught when a document suddenly starts launching other programs.

### Anomaly detection
**Meaning:** Flagging activity that deviates statistically or contextually from an established baseline of normal behaviour.
**Usage:** "Anomaly detection noticed the service account authenticating at 3 a.m. from a new country."
**Related:** baselining, behavioural detection, outlier
**Plain:** Flagging activity that strays from an established picture of normal behavior, judged by numbers or by context.
**Simple:** An account that always signs in from home during the day suddenly signs in at night from another country, and gets flagged.

### Anomaly vs signature trade-off
**Meaning:** Anomalies catch novel attacks but generate more false positives; signatures are precise but miss variants.
**Usage:** "We accept the anomaly trade-off here because this host talks to the internet."
**Related:** precision, recall, false positive
**Plain:** Anomaly detection can catch new kinds of attacks but raises more false alarms. Signature matching is precise but misses changed versions of known attacks.
**Simple:** One guard knows every known thief's face; another notices anyone acting oddly, catching strangers but also stopping lost visitors.

### Detection coverage
**Meaning:** The proportion of relevant attack techniques and scenarios for which working detections exist.
**Usage:** "Coverage is strong for credential access and weak for exfiltration over DNS."
**Related:** MITRE ATT&CK mapping, coverage map, purple team
**Plain:** How many of the relevant attack methods and situations have working detections in place.
**Simple:** A security checklist shows alarms for stolen passwords, but nothing yet for data quietly sent out.

### Coverage map
**Meaning:** A visual matrix, often by ATT&CK technique, showing where detection coverage is strong, partial, or absent.
**Usage:** "The coverage map shows we log the technique but have no rule for it yet."
**Related:** detection coverage, ATT&CK mapping, telemetry gap
**Plain:** A visual grid, often organized by attack technique, showing where detection coverage is strong, partial or missing.
**Simple:** A colored chart shows green squares for well-watched attack types, yellow for some, and red where nothing watches.

### MITRE ATT&CK mapping
**Meaning:** Labelling detections with ATT&CK tactic and technique IDs so coverage and gaps are comparable.
**Usage:** "Every new rule gets an ATT&CK mapping before it merges, starting with T1059.001."
**Related:** ATT&CK, detection coverage, threat intelligence
**Plain:** Tagging each detection with the matching IDs from MITRE ATT&CK, a public catalog of attacker behavior, so coverage and gaps can be compared.
**Simple:** Each new alarm rule gets a catalog label, so the team can see which attack types already have alarms.

### ATT&CK technique
**Meaning:** A specific adversary behaviour in the MITRE ATT&CK knowledge base, identified by an ID such as T1078.
**Usage:** "Valid accounts is technique T1078, which is where our coverage is thinnest."
**Related:** tactic, ATT&CK mapping, TTP
**Plain:** One specific attacker behavior listed in MITRE ATT&CK, a public catalog of attacker methods, each with an ID number.
**Simple:** In the catalog, "signing in with a stolen real account" has its own entry and code, like an item number in a store.

### ATT&CK tactic
**Meaning:** The adversary's goal at a stage of an intrusion, such as persistence, privilege escalation, or exfiltration.
**Usage:** "We grouped the gaps by tactic to see which phase of the kill chain is blind."
**Related:** technique, kill chain, detection coverage
**Plain:** In MITRE ATT&CK, a public catalog of attacker behavior, a tactic is the attacker's goal at one stage of an attack, such as staying hidden long-term or stealing data out.
**Simple:** A burglar's goals in order: get inside, stay hidden, reach the safe, carry valuables out; each goal is one stage.

### Rule tuning (detection tuning)
**Meaning:** Iteratively refining logic, thresholds, and exceptions using real alert outcomes to improve fidelity.
**Usage:** "Tuning added parent-process context, cutting false positives by eighty percent."
**Related:** false positive, suppression, alert fidelity
**Plain:** Repeatedly adjusting a detection's logic, limits and exceptions, based on how its real alerts turned out, so it becomes more accurate.
**Simple:** An alarm keeps firing for the nightly backup; the team adds an exception, and it rings only for real trouble.

### Unit testing detections
**Meaning:** Testing a rule against known malicious and benign sample events, like software unit tests, before deployment.
**Usage:** "Unit testing detections caught a field-name typo that would have silenced the rule."
**Related:** detection as code, replay, validation
**Plain:** Testing a detection rule against known harmful and harmless sample events before launch, like testing a small piece of software.
**Simple:** Before switching on a new alarm rule, the team feeds it ten fake attacks and ten normal events to check it reacts correctly.

### Detection as code
**Meaning:** Managing detections in version control with review, CI checks, and automated deployment like application code.
**Usage:** "With detection as code, every rule change needs a pull request and a test run."
**Related:** unit testing detections, Sigma, version control
**Plain:** Keeping detection rules in version control (a tracked history of changes), with review, automatic checks and automatic launch, just like app code.
**Simple:** To change an alarm rule, someone proposes the edit, a teammate approves it, tests run automatically, then it goes live.

### Atomic test (replay test)
**Meaning:** Playing a single attack technique, or replaying recorded events, against a rule to verify it fires.
**Usage:** "An atomic test for credential dumping confirmed the rule fires in the lab SIEM."
**Related:** purple teaming, validation, unit testing detections
**Plain:** Running one attack technique in a safe test, or replaying recorded events, against a detection rule to confirm it fires.
**Simple:** In a practice lab, the team acts out one known trick and checks that the alarm actually rings.

### Rule validation (shakeout)
**Meaning:** Running a new detection in audit or silent mode to measure volume and fidelity before alerting humans.
**Usage:** "Validation ran for two weeks; it would have fired forty times a day on benign admin work."
**Related:** deployment, false positive rate, tuning
**Plain:** Running a new detection without alerting anyone at first, to measure how often it would fire and how accurate it is.
**Simple:** A new alarm runs quietly for a while, and its log shows it would have woken the team constantly for harmless work.

### Silent mode (audit mode)
**Meaning:** Operating a rule so it logs would-be alerts without paging analysts, used for tuning and measurement.
**Usage:** "Keep it in silent mode until precision is proven, then enable paging."
**Related:** validation, alert fidelity, deployment
**Plain:** A rule runs and records the alerts it would raise, but doesn't notify anyone, so the team can measure and adjust it.
**Simple:** A new smoke detector only writes "would have beeped" in a notebook until everyone trusts it not to scream at toast.

### Detection deployment
**Meaning:** Promoting a tested rule to production, with staged rollout and a rollback path.
**Usage:** "Deployment is staged by region so a bad rule cannot flood every queue at once."
**Related:** validation, change management, rollback
**Plain:** Moving a tested detection rule into real use, rolled out in stages, with a way to undo it.
**Simple:** A new alarm rule goes live for one office first; if it misfires, the team switches it back off quickly.

### False positive feedback loop
**Meaning:** Feeding analyst dispositions back into rule improvement, exceptions, and training data.
**Usage:** "The feedback loop turned last month's false positives into a tighter rule."
**Related:** tuning, triage, precision
**Plain:** A cycle where analysts' verdicts on alerts are fed back to improve rules, add exceptions and train models.
**Simple:** Analysts mark last month's harmless alerts, and the rule gets rewritten so those same harmless cases stop triggering it.

### Analyst feedback (disposition)
**Meaning:** The recorded verdict on an alert (true or false positive) used to measure and improve detections.
**Usage:** "Disposition every alert; without it we cannot compute precision."
**Related:** false positive feedback loop, precision, case management
**Plain:** The recorded verdict on an alert, real threat or false alarm, used to measure and improve detections.
**Simple:** After checking each alarm, an analyst clicks "real" or "false alarm", and the team later counts how often the rule was right.

### Telemetry requirement (data prerequisite)
**Meaning:** The log fields and sources a detection needs before it can possibly work.
**Usage:** "The rule needs command-line logging; without it the detection is just wishful thinking."
**Related:** log source, sensor coverage, endpoint telemetry
**Plain:** The log information and record sources a detection needs; without them, the rule cannot work no matter how well it's written.
**Simple:** An alarm meant to spot suspicious typed commands is useless if the computer never records what commands were typed.

### Detections per technique gap
**Meaning:** A technique for which telemetry exists but no detection logic has been built or tuned yet.
**Usage:** "That is a logic gap, not a telemetry gap: we already collect the events."
**Related:** coverage map, telemetry gap, backlog
**Plain:** An attack technique where the needed records are already being collected, but no detection logic has been built or tuned for it yet.
**Simple:** The cameras already record the back door, but nobody has set up an alert for when it opens at night.

### Telemetry gap
**Meaning:** Missing or insufficient logging that makes a class of attacks undetectable regardless of rules.
**Usage:** "The telemetry gap on macOS processes is why that technique shows as uncovered."
**Related:** sensor coverage, log source, detection coverage
**Plain:** Missing or too-thin logging, so a whole kind of attack can't be detected, whatever rules exist.
**Simple:** There's no camera on the back door, so no alarm rule could ever notice someone sneaking in there.

### Hunting-informed detection
**Meaning:** A detection created from a threat-hunting finding, promoted when hunts show the pattern recurs.
**Usage:** "The hunt found token theft twice, so we promoted it to a hunting-informed detection."
**Related:** threat hunting, hypothesis, promotion criteria
**Plain:** A detection built from something found during threat hunting (actively searching for hidden attacks), made permanent when later hunts show the pattern keeps coming back.
**Simple:** Two manual searches both find the same sneaky trick, so the team turns it into a permanent automatic alarm.

### Promotion criteria
**Meaning:** Conditions (recurrence, fidelity, coverage value) a hunt finding must meet to become a production alert.
**Usage:** "It met promotion criteria after firing correctly on three separate hunts."
**Related:** hunting-informed detection, validation, silent mode
**Plain:** The conditions a threat-hunting finding must meet to become a real alert, such as happening again, being accurate, and adding useful coverage.
**Simple:** A pattern spotted once stays a note; after it shows up correctly in three separate searches, it becomes an official alarm.

### Behavioural rule (sequence detection)
**Meaning:** A rule correlating ordered steps, such as foothold then discovery then exfiltration, within a window.
**Usage:** "The behavioural rule needs the sequence, so a lone discovery command stays silent."
**Related:** correlation, behavioural detection, ATT&CK
**Plain:** A rule that connects steps happening in a set order within a time window, such as getting in, then looking around, then sending data out.
**Simple:** One person checking door handles doesn't trigger it, but checking handles, entering, then carrying boxes out within an hour does.

### Threshold-based analytic
**Meaning:** A detection counting events (failures, connections, bytes) against a volume threshold.
**Usage:** "A threshold-based analytic catches slow spraying that a single-event rule misses."
**Related:** aggregation window, correlation rule, tuning
**Plain:** A detection that counts events, such as failed sign-ins, connections or data sent, and alerts when the count passes a set limit.
**Simple:** One wrong password is ignored, but fifty failed sign-ins on different accounts in a short time sets off the alarm.

### Statistical baseline detection
**Meaning:** A rule modelling normal counts or ratios per user or host and alerting on significant deviation.
**Usage:** "The statistical baseline flagged exfiltration when uploads hit ten times the norm."
**Related:** baselining, anomaly detection, outlier
**Plain:** A rule that learns normal counts or ratios for each user or computer and alerts when activity strays far from that normal.
**Simple:** Someone who usually uploads a few files a day suddenly uploads hundreds, and the alarm notices the jump.

### Machine-learning detection (ML analytic)
**Meaning:** A model trained on labelled data that scores events or sequences for maliciousness.
**Usage:** "The ML analytic scores process trees; we still require a rule for paging."
**Related:** anomaly detection, behavioural detection, scoring
**Plain:** A model trained on examples labeled harmful or harmless that gives events or chains of events a score for how likely they are harmful.
**Simple:** Like an email spam filter that learned from marked examples, it gives each program's activity a suspicion score.

### Risk-based alerting (RBA)
**Meaning:** Accumulating risk points from weak signals per user or host and alerting when the total crosses a threshold.
**Usage:** "Risk-based alerting paged only when the same user hit four weak signals in an hour."
**Related:** risk score, aggregation, correlation
**Plain:** Adding up risk points from small suspicious signs for each user or computer, and alerting only when the total passes a limit.
**Simple:** One odd sign-in earns a few points, a new device a few more; only when one person's points pile high does the alarm ring.

### Risk score
**Meaning:** A numeric suspicion level accumulated from multiple signals for an entity such as a user or device.
**Usage:** "His risk score crossed the line after the impossible travel plus a new device."
**Related:** risk-based alerting, entity, scoring
**Plain:** A number showing how suspicious something, such as a user or device, looks, built up from several separate signals.
**Simple:** An account's score climbs after a sign-in from a faraway city, then climbs again after an unknown phone appears.

### Entity (host, user, account)
**Meaning:** The principal object (device, user, service account) whose activity is aggregated and judged over time.
**Usage:** "Correlate by entity, not by IP, or DHCP will scatter the story."
**Related:** risk score, pivoting, aggregation
**Plain:** The thing whose actions a security tool collects and judges over time, such as a device, a person's account, or an account used by a program.
**Simple:** A store guard follows one shopper all day, not one entrance door, to see what that person actually did.

### Peer-group analysis
**Meaning:** Comparing an entity's behaviour to similar peers (same role, department, or host type) to spot outliers.
**Usage:** "Peer-group analysis showed she was the only accountant touching that server."
**Related:** baselining, anomaly detection, outlier
**Plain:** A security check compares one user or device with others like it, such as people in the same job or machines of the same type. Whoever acts very differently stands out.
**Simple:** Every cashier opens only the till, but one cashier keeps opening the back safe. Next to coworkers, that habit sticks out.

### Rare-event detection
**Meaning:** Alerting on events that almost never occur legitimately, such as a workstation initiating a domain transfer.
**Usage:** "Rare-event detection fired on lsass access from a non-security tool."
**Related:** anomaly detection, precision, behavioural detection
**Plain:** A rule raises an alert on actions that almost never happen for honest reasons. Because the normal count is near zero, even one occurrence is worth a look.
**Simple:** A bell rings only if someone opens the roof hatch, a door nobody ever needs to use.

### Canary / honey detection
**Meaning:** A decoy credential, file, or host whose any use is inherently suspicious and high-fidelity.
**Usage:** "The canary token fired the moment the attacker opened the decoy document."
**Related:** honeypot, high fidelity, tripwire
**Plain:** A fake password, file or computer is planted as bait. Nobody has a real reason to touch it, so any use at all strongly suggests an intruder.
**Simple:** You leave a fake key labelled 'safe' in a drawer. Nobody needs it, so if it ever moves, someone was snooping.

### Tripwire detection
**Meaning:** A simple, high-confidence trigger on a narrow, almost-never-legitimate action.
**Usage:** "That tripwire (disabling the sensor) pages immediately, no triage needed."
**Related:** canary, rare-event detection, severity
**Plain:** A simple alert set on one narrow action that almost never happens for honest reasons. When it fires, people can trust it without much checking.
**Simple:** A string across an unused back door rings a bell when anyone walks through. Nobody uses that door, so the bell means trouble.

### High-fidelity detection
**Meaning:** A detection whose alerts are almost always true positives, suitable for automated response.
**Usage:** "Only high-fidelity detections are wired to auto-isolate the host."
**Related:** precision, SOAR, automated containment
**Plain:** A security alert rule that is almost always right when it fires. Because it rarely cries wolf, its alerts can safely start automatic responses.
**Simple:** A smoke alarm that only sounds for real fires, never for burnt toast, so the sprinklers can switch on by themselves.

### Low-fidelity detection
**Meaning:** A detection with many false positives, used mainly for hunting or risk scoring rather than paging.
**Usage:** "Keep that one low-fidelity: it feeds risk scores but never pages alone."
**Related:** risk-based alerting, silent mode, tuning
**Plain:** A security alert rule that often fires on harmless activity. Its signals are used for searching or for adding to a risk score, not for calling someone urgently.
**Simple:** A doorbell camera pings for every passing cat. You glance at the pings later, but nobody rushes outside for each one.

### Detection backlog (engineering backlog)
**Meaning:** Prioritised queue of wanted detections, ranked by threat relevance, coverage gaps, and telemetry readiness.
**Usage:** "Ransomware behaviours top the backlog this quarter, ahead of generic scan rules."
**Related:** coverage map, threat intelligence, prioritisation
**Plain:** A ranked to-do list of security alert rules a team wants to build. The order depends on how relevant each threat is, what is not yet covered, and whether the needed data is already collected.
**Simple:** A list of locks to fit: first the door burglars try most that has no lock yet, and only if the hardware is ready.

### Detection prioritisation
**Meaning:** Choosing which detections to build first based on threat actor behaviour, asset criticality, and feasibility.
**Usage:** "Prioritisation follows observed actor TTPs, not whichever blog post is loudest."
**Related:** backlog, ATT&CK mapping, threat intel
**Plain:** Deciding which security alert rules to build first, based on how real attackers behave, how important the protected machines are, and how doable each rule is.
**Simple:** Guards watch the jewelry case before the pen display, because thieves aim for jewelry and it's worth far more.

### Purple teaming
**Meaning:** Joint red-and-blue exercises where attacks are replayed and detections are tested and improved together.
**Usage:** "Purple teaming found the rule fired but nobody owned the alert."
**Related:** atomic test, validation, coverage
**Plain:** Practice attackers (the red team) and defenders (the blue team) work side by side. Attacks are replayed while both test and improve the alerts together.
**Simple:** One friend tries to sneak in while the homeowner watches the cameras beside them, then together they move a camera to cover the gap.

### Red-team-informed detection
**Meaning:** Detections built or tuned from red-team exercise findings to close demonstrated blind spots.
**Usage:** "The red-team-informed detection now covers the living-off-the-land path they used."
**Related:** purple teaming, exercise findings, coverage gap
**Plain:** Alert rules built or adjusted using what a practice attack team actually got away with. Each rule closes a gap the exercise proved was there.
**Simple:** A hired tester sneaks into the store through the loading dock. Next week, a new camera points at the loading dock.

### Living-off-the-land detection (LotL)
**Meaning:** Rules targeting abuse of legitimate system tools such as PowerShell, rundll32, or certutil.
**Usage:** "Living-off-the-land detection keys on the odd parent and encoded command, not the binary name."
**Related:** behavioural detection, LOLBins, Sigma
**Plain:** Rules that watch for ordinary built-in system tools being misused in an attack. The tools themselves are legitimate, so rules look for odd ways or odd situations in which they are used.
**Simple:** A burglar uses the house's own garden ladder. The guard can't ban ladders, so watches for a ladder at a bedroom window at night.

### Command-line detection
**Meaning:** Rules analysing full process command lines for suspicious flags, encoding, and download cradles.
**Usage:** "Command-line detection caught the encoded PowerShell even though the hash was clean."
**Related:** process creation, Sysmon, behavioural detection
**Plain:** Rules read the full text of the instructions each program was started with, looking for suspicious options, deliberately scrambled text, or commands that fetch files from the internet.
**Simple:** A guard reads every delivery note, not just the van's logo, and spots one asking to collect all the keys and post them away.

### Process-tree analytic
**Meaning:** A detection reasoning over parent-child process relationships rather than isolated processes.
**Usage:** "The process-tree analytic flagged Office spawning a shell spawning rundll32."
**Related:** behavioural detection, endpoint telemetry, correlation
**Plain:** An alert rule that looks at which program started which other program, rather than at each program alone. A strange chain can be suspicious even when each step looks normal.
**Simple:** A kid letting in a friend is fine. That friend letting in a stranger who opens the safe? The chain is the warning.

### Network-behaviour detection (beaconing analytic)
**Meaning:** Detecting regular-interval callbacks and unusual destination patterns in network telemetry.
**Usage:** "Beaconing analytic found a sixty-second heartbeat to a rare domain."
**Related:** DNS analysis, anomaly detection, C2
**Plain:** Watching network traffic for a device contacting an outside address at very regular intervals, or going to unusual places. Steady check-ins can mean hidden software is calling home for orders.
**Simple:** A phone in an empty office calls the same unknown number exactly once a minute, all night long.

### DNS-tunnelling detection
**Meaning:** Rules spotting data exfiltrated or tunnelled through unusually long or high-volume DNS queries.
**Usage:** "DNS-tunnelling detection fired on subdomain lengths no browser produces."
**Related:** network-behaviour detection, exfiltration, log source
**Plain:** Rules that spot data being sneaked out through DNS (the internet's lookup that turns website names into addresses). Warning signs are unusually long lookups or very many of them.
**Simple:** Someone mails hundreds of postcards with ridiculously long, gibberish addresses. The addresses themselves carry the hidden message.

### Exfiltration analytic
**Meaning:** A detection measuring outbound volume, destination rarity, and encoding to spot data leaving the network.
**Usage:** "The exfiltration analytic compares tonight's upload to the host's ninety-day baseline."
**Related:** DNS tunnelling, baselining, DLP
**Plain:** An alert rule that spots data leaving the network by checking how much goes out, how unusual the destination is, and whether the data has been disguised.
**Simple:** A worker who usually emails one small file suddenly sends a huge scrambled bundle to a stranger at midnight.

### Rule conversion (Sigma backend)
**Meaning:** Translating a vendor-neutral rule into a specific SIEM's query syntax and field names.
**Usage:** "Rule conversion broke on a field our SIEM names differently: check the backend mapping."
**Related:** Sigma, normalization, field extraction
**Plain:** Translating a security alert rule written in a shared, product-neutral format into the exact search language and field names of one specific log-search tool.
**Simple:** A recipe says 'one cup'. You rewrite it for a kitchen that only measures in grams, matching each ingredient to its jar label.

### Logic error (blind rule)
**Meaning:** A deployed rule that can never fire correctly due to a typo, wrong field, or unreachable condition, creating false confidence.
**Usage:** "That was a blind rule for six months; the field name changed in an upgrade."
**Related:** unit testing detections, validation, false negative
**Plain:** An alert rule that is switched on but can never fire correctly, because of a typo, a wrong field name or an impossible condition. The team wrongly believes it is protected.
**Simple:** A burglar alarm wired to a door that was bricked up years ago. The light says 'armed', but nothing can ever trip it.

### Detection decay
**Meaning:** Gradual loss of detection effectiveness as environments, tools, and attacker techniques change around static rules.
**Usage:** "Detection decay is why we replay the test set every quarter."
**Related:** tuning, validation, coverage map
**Plain:** Alert rules slowly catch less over time because the systems, tools and attacker tricks around them keep changing while the rules stay the same.
**Simple:** A lock fit the old door perfectly. After a renovation the door moved, and the lock now guards a blank wall.

### Rule retirement
**Meaning:** Deliberately removing a rule that is obsolete, duplicated, or costs more triage than threat value it returns.
**Usage:** "Rule retirement freed forty analyst-hours a week from one legacy scan rule."
**Related:** tuning, false positive rate, backlog
**Plain:** Deliberately removing an alert rule that is outdated, duplicated, or wastes more checking time than the threats it catches are worth.
**Simple:** A motion sensor keeps firing for the office plant and guards an empty shelf, so the team finally takes it down.

### Detection metrics (effectiveness)
**Meaning:** Measures such as precision, recall, MTTD, volume, and coverage used to judge a detection programme.
**Usage:** "Detection metrics show precision up, but coverage for persistence still lagging."
**Related:** precision, recall, MTTD
**Plain:** Measurements used to judge a set of alert rules, such as how often alerts are right, how many real attacks are caught, how fast, how many alerts arrive, and what is covered.
**Simple:** A goalkeeper's scorecard: shots saved, shots missed, how fast each dive was, and which corners still let goals in.

### MITRE ATT&CK Navigator (coverage layer)
**Meaning:** A visualisation layer marking techniques as covered or uncovered to communicate detection posture.
**Usage:** "Export the Navigator layer with the report so leadership sees the blind spots."
**Related:** coverage map, ATT&CK mapping, technique
**Plain:** A visual chart of known attacker techniques where each one is marked as covered or not covered by alert rules. Teams use it to show where protection is missing.
**Simple:** A castle map with every gate colored green if guarded and red if not, shown to the king.

### adversary emulation
**Meaning:** Security testing that reproduces the specific tactics, techniques and procedures (TTPs) of a known threat actor, often mapped to MITRE ATT&CK, to check whether defenses detect and stop realistic attacks.
**Usage:** "Next quarter's adversary emulation follows that ransomware group's playbook step by step."
**Related:** red team, purple teaming, MITRE ATT&CK, TTP (tactics, techniques and procedures)
**Plain:** Practicing defense by having a friendly team copy the exact methods of a real hacker group, to see if the security team notices.
**Simple:** A fire drill that copies exactly how the last real fire started, to see if alarms catch it.

### brute-force detection (failed login threshold)
**Meaning:** A detection rule that alerts when an account or source exceeds a threshold of failed authentications in a time window, optionally followed by a success. Variants catch password spraying: one password tried against many accounts.
**Usage:** "Brute-force detection fired: 400 failures from one IP, then a success on the admin account."
**Related:** Brute force (password guessing), password spraying, Event ID 4624 / 4625 (logon success / failure)
**Plain:** A security alert that goes off when someone keeps typing wrong passwords many times in a short time, a sign of someone trying to guess them.
**Simple:** A shop alarm that rings when someone tries dozens of keys in the same lock.

### honeypot
**Meaning:** A decoy system, service or credential with no legitimate use, deployed to attract attackers. Because nobody should touch it, any interaction is a high-confidence alert and reveals attacker tools and techniques.
**Usage:** "Nobody should ever log in to that honeypot share, so one hit means someone is exploring the network."
**Related:** honeytoken (canary token), deception technology, detection engineering
**Plain:** A fake computer or file set up as bait. Since no real user should touch it, anyone who does is probably an intruder.
**Simple:** A fake wallet left on a desk with a tracker: whoever takes it gives themselves away.

### suspicious parent-child process (unusual process ancestry)
**Meaning:** A detection analytic that flags unusual process ancestry, such as an Office app spawning PowerShell or cmd.exe, or a web server spawning a shell. Such lineage often marks macro malware, exploitation or living-off-the-land activity.
**Usage:** "winword.exe spawning powershell.exe with an encoded command: that's our phishing macro."
**Related:** Process tree (process lineage), Endpoint Detection and Response (EDR), living off the land (LOLBins)
**Plain:** A security warning when one program starts another program it normally never would, like a document editor launching a command tool. It often signals an attack.
**Simple:** A calculator suddenly opening the front door: it has no reason to, so something is wrong.

### Atomic Red Team
**Meaning:** An open-source library of small, scripted tests mapped to MITRE ATT&CK techniques that defenders run on their own systems to check whether specific attacker behaviours are logged and detected.
**Usage:** "Run the Atomic Red Team test for T1003 and confirm the LSASS rule fires."
**Related:** MITRE ATT&CK framework, Purple teaming, detection validation, BAS (breach and attack simulation)
**Plain:** A free collection of small, safe tests that copy known hacker moves, so security teams can check whether their alarms go off.
**Simple:** Like a fire drill with a bit of harmless smoke to see if the detectors really work.

### ATT&CK sub-technique
**Meaning:** A more specific variant within a MITRE ATT&CK technique, written with a suffix such as T1059.001 for PowerShell under Command and Scripting Interpreter, used to tag detections and reports precisely.
**Usage:** "Tag the rule with T1059.001, not just T1059, so coverage shows PowerShell specifically."
**Related:** ATT&CK technique, ATT&CK tactic, MITRE ATT&CK mapping, MITRE ATT&CK framework
**Plain:** A more detailed category in a public catalogue of hacker methods, describing one specific way of carrying out a broader method.
**Simple:** Like 'burglary through a window' as a more specific entry under 'burglary'.

### BAS (breach and attack simulation)
**Meaning:** Platforms that continuously and automatically run safe simulated attack techniques across endpoints, networks, email and cloud to measure whether security controls prevent, detect or log them, reporting coverage gaps over time.
**Usage:** "The BAS run shows our email gateway now blocks the macro payloads, but EDR misses the lateral movement."
**Related:** Atomic Red Team, Purple teaming, detection validation, MITRE ATT&CK mapping
**Plain:** Tools that keep running harmless fake attacks on a company's systems to check, again and again, that the defences still work.
**Simple:** Like a security company sending mystery testers to try your doors every week, then reporting which locks failed.

### LSASS access detection (credential dumping detection)
**Meaning:** Detecting attempts to read credentials from the Windows LSASS process, typically by alerting on processes opening LSASS with memory-read access rights, minidump creation, or known dumping tools, using Sysmon event 10 or EDR telemetry.
**Usage:** "Alert on any non-system process opening lsass.exe with PROCESS_VM_READ."
**Related:** credential dumping, LSASS memory read, Sysmon, EDR
**Plain:** Spotting when a program tries to pull saved passwords out of the part of Windows that handles sign-ins.
**Simple:** Like an alarm on the key cabinet that rings whenever someone who isn't the caretaker opens it.

### CSPM (Cloud Security Posture Management)
**Meaning:** Tools that continuously scan cloud accounts for misconfigurations and compliance violations, such as public storage, open security groups or missing encryption, against benchmarks like CIS, and report or auto-remediate them.
**Usage:** "CSPM flagged a public bucket in the staging account within an hour."
**Related:** CNAPP (CWPP), misconfiguration, cloud security, compliance
**Plain:** Tools that keep checking a company's cloud setup for risky settings, like files left open to the public, and warn or fix them.
**Simple:** Like a building inspector who walks round every day checking for unlocked doors and open windows.

### deception technology
**Meaning:** Security tooling that plants realistic decoys, such as fake hosts, credentials, shares and data, across an environment, so any interaction by an intruder triggers a high-confidence alert with little noise.
**Usage:** "Deception caught them: the fake admin credentials we seeded were used against the decoy server."
**Related:** honeypot, Canary / honey detection, lateral movement detection, detection in depth
**Plain:** Setting traps inside a network, like fake computers and fake passwords, that real users never touch, so anyone who does is almost certainly an intruder.
**Simple:** Like leaving a fake jewellery box with a tracker in it; only a thief would ever pick it up.

### detection lifecycle
**Meaning:** The stages a detection passes through: idea or hypothesis, research, building, testing with data or emulation, deployment, tuning from feedback and eventually retirement, often managed as code with review and metrics.
**Usage:** "That rule never got past tuning in the detection lifecycle; it's still too noisy for production."
**Related:** Detection rule (analytic), detection-as-code, false positive, tuning
**Plain:** The steps a security alarm rule goes through from first idea to testing, use, fine-tuning and finally removal when no longer useful.
**Simple:** Like a recipe that gets drafted, test-cooked, served, adjusted after feedback, and eventually dropped from the menu.

### encoded PowerShell detection
**Meaning:** Detecting PowerShell launched with -EncodedCommand or its abbreviations and other obfuscation, such as Base64 payloads, string concatenation or download cradles, using command-line and script block logging.
**Usage:** "The encoded PowerShell rule caught a Base64 download cradle from the Word macro."
**Related:** PowerShell logging (script block logging, module logging, transcription), obfuscation, living off the land (LOLBins, LOLBAS), command-line logging
**Plain:** Spotting when someone runs Windows scripting commands in a scrambled form, a common trick attackers use to hide what the command does.
**Simple:** Like a guard noticing a letter written in code and opening it, because honest letters rarely need disguise.

### ITDR (Identity Threat Detection and Response)
**Meaning:** A security category focused on detecting and responding to attacks on identity systems such as Active Directory and cloud identity providers, including credential theft, privilege escalation, token abuse and risky configuration.
**Usage:** "ITDR flagged a new admin role assignment followed by an MFA reset from an unfamiliar country."
**Related:** identity provider (IdP), Kerberoasting detection, AitM phishing detection (adversary-in-the-middle), EDR
**Plain:** Security tools that watch the systems that manage logins and permissions, and react when someone misuses or steals an account.
**Simple:** Like a guard who watches the key office rather than every room, since stolen keys open everything.

### Kerberoasting detection
**Meaning:** Spotting Kerberoasting by looking for unusual Kerberos service ticket requests in Windows event 4769, especially RC4 encryption, many service accounts requested by one user in a short time, or requests for honeypot SPNs.
**Usage:** "The Kerberoasting rule fired: one workstation requested RC4 tickets for 40 service accounts in a minute."
**Related:** Kerberoasting, Windows Event Logs, Active Directory, deception technology
**Plain:** Spotting attackers who ask the sign-in system for many service passwords in scrambled form so they can crack them later.
**Simple:** Like a librarian noticing someone borrowing every locked ledger at once to copy them at home.

### lateral movement detection
**Meaning:** Analytics that spot attackers moving between hosts, such as remote service creation, PsExec-like activity, admin share access, remote WMI or WinRM execution and unusual remote logons, often by correlating endpoint and authentication events.
**Usage:** "Lateral movement detection lit up: a workstation created services on six servers over SMB."
**Related:** lateral movement, lateral movement via SMB, EDR, Windows Event Logs
**Plain:** Spotting an intruder hopping from one computer to others inside a network after breaking into the first one.
**Simple:** Like noticing a visitor in one office who keeps trying door after door down the corridor.

### password spraying detection
**Meaning:** Alerting on many failed logins spread across many different accounts from the same source or short time window, often with a few common passwords, which stays under per-account lockout thresholds.
**Usage:** "Spray detection fired: one IP failed logins against 300 accounts with the same password."
**Related:** password spraying, brute force, account lockout, ITDR (Identity Threat Detection and Response)
**Plain:** Spotting an attacker who tries one or two common passwords against lots of accounts, hoping someone used a weak one.
**Simple:** Like noticing a stranger trying the same key in every door on the street.

### ransomware detection
**Meaning:** Detecting ransomware activity early, using signals such as mass file renames or high-entropy writes, shadow copy and backup deletion, disabling of recovery tools, ransom note creation and known precursor tooling.
**Usage:** "Ransomware detection isolated the host after it ran vssadmin delete shadows."
**Related:** ransomware, shadow copy deletion, EDR, canary file
**Plain:** Spotting harmful software that locks files for ransom while it is starting, so it can be stopped before most files are damaged.
**Simple:** Like a smoke alarm that goes off at the first whiff, before the fire spreads.

### scheduled vs real-time detection
**Meaning:** Two ways of running detection logic: scheduled rules query stored data over a time window at intervals, while real-time or streaming rules evaluate each event as it arrives, trading latency against query power and cost.
**Usage:** "Make the impossible-travel rule scheduled; it needs a day of logins, not single events."
**Related:** Detection rule (analytic), SIEM, streaming analytics, correlation rule
**Plain:** Security alarms can check stored records every so often, or check every event the instant it happens. Each approach has its own trade-offs.
**Simple:** Like checking the mailbox once an hour versus having a bell ring the moment a letter drops in.

### ADS framework (Alerting and Detection Strategy)
**Meaning:** A documentation template, published by Palantir, for describing each detection's goal, categorisation, strategy, technical context, blind spots, false positives, validation and response, so detections are reviewable and maintainable.
**Usage:** "No rule goes to production without an ADS write-up covering its blind spots."
**Related:** detection lifecycle, Detection rule (analytic), runbook, detection-as-code
**Plain:** A standard form for writing down what each security alarm is meant to catch, where it can fail, and what to do when it goes off.
**Simple:** Like a recipe card that also lists common mistakes and what to do if the dish goes wrong.

### AitM phishing detection (adversary-in-the-middle)
**Meaning:** Detecting reverse-proxy phishing that relays a real sign-in and steals the session cookie, bypassing MFA, using signals like logins from proxy infrastructure, impossible travel between sign-in and token use, and session reuse from new devices.
**Usage:** "AitM detection flagged the session cookie being replayed from a hosting provider minutes after sign-in."
**Related:** phishing (spear phishing), session hijacking, MFA (multi-factor authentication), ITDR (Identity Threat Detection and Response)
**Plain:** Spotting fake login pages that pass your real login through and steal your signed-in session, even if you use a second login step.
**Simple:** Like a fake bank counter that forwards your request to the real one but keeps a copy of your access pass.

### alert-to-incident ratio
**Meaning:** A detection quality metric comparing how many alerts a rule produces with how many turn into real incidents; a high ratio signals noisy rules that waste analyst time and should be tuned or retired.
**Usage:** "That rule's alert-to-incident ratio is 400 to 1; tune it or kill it."
**Related:** false positive, alert fatigue, detection lifecycle, tuning
**Plain:** A measure of how many security alarms it takes to find one real problem. Too many alarms per real problem means the alarm needs fixing.
**Simple:** Like a car alarm that goes off 100 times for every real break-in, until nobody listens.

### CNAPP (CWPP)
**Meaning:** Cloud security platform categories: CWPP (cloud workload protection platform) protects running workloads like VMs, containers and serverless functions, while CNAPP (cloud-native application protection platform) unifies CWPP, posture management and code-to-cloud scanning.
**Usage:** "The CNAPP ties the vulnerable container image to the public load balancer exposing it."
**Related:** CSPM (Cloud Security Posture Management), container security, runtime protection, cloud security
**Plain:** Security tools for cloud computing: one kind guards the programs running in the cloud, and a broader kind combines that with checking settings and code.
**Simple:** Like a guard for each shop in a mall, versus a security company covering shops, doors and building plans together.

### detection in depth
**Meaning:** Designing overlapping detections at different stages of an attack and from different data sources, so an attacker who evades one rule is still caught by another later in the chain.
**Usage:** "Even if they bypass the macro rule, detection in depth catches the LSASS access and the lateral movement."
**Related:** defense in depth, MITRE ATT&CK mapping, Detection rule (analytic), deception technology
**Plain:** Setting up several layers of security alarms that watch different steps of an attack, so if one misses, another catches it.
**Simple:** Like a house with a gate sensor, a door alarm and a motion detector inside.

### EQL (Event Query Language)
**Meaning:** Elastic's query language for security event data that supports sequences of related events, joins, pipes and process lineage, used to express multi-step behaviour like a process spawning a shell and then connecting out.
**Usage:** "Write it as an EQL sequence: Office spawns PowerShell, then PowerShell makes a network connection."
**Related:** Elasticsearch (OpenSearch), SIEM query language (SPL, KQL), Sigma, correlation rule
**Plain:** A search language for security logs that can find chains of events happening in order, not just single events.
**Simple:** Like searching CCTV for 'someone enters, then opens the safe, then leaves by the back door' instead of just 'someone enters'.

### GuardDuty (Amazon GuardDuty)
**Meaning:** AWS's managed threat detection service that analyses CloudTrail events, VPC flow logs, DNS logs and other sources with threat intelligence and anomaly models, producing findings like credential misuse, crypto mining or compromised instances.
**Usage:** "GuardDuty raised a finding for EC2 instance credentials used from outside AWS."
**Related:** AWS CloudTrail (cloud audit logs), CSPM (Cloud Security Posture Management), cloud security, threat intelligence
**Plain:** An Amazon Web Services tool that watches a company's cloud account activity and warns when something looks like an attack.
**Simple:** Like a security guard who watches the cloud building's visitor logs and doors and calls out anything strange.

### MITRE Caldera (Caldera)
**Meaning:** An open-source adversary emulation platform from MITRE that runs automated, ATT&CK-mapped attack sequences through deployed agents. Teams use it to test whether detections and responses fire against realistic attacker behaviour.
**Usage:** "Run the Caldera discovery profile on the test subnet and see which steps the SIEM actually caught."
**Related:** adversary emulation, MITRE ATT&CK framework, purple teaming, detection coverage
**Plain:** A free tool that pretends to be an attacker inside your own network, step by step. It shows whether your security alarms notice the fake attack.
**Simple:** A fire drill with fake smoke: you learn which alarms ring before a real fire ever happens.

### MITRE CAR (Cyber Analytics Repository)
**Meaning:** A public MITRE library of detection analytics, each mapped to ATT&CK techniques and described with pseudocode and required data sources. Detection engineers use it as a starting point for writing their own rules.
**Usage:** "Before writing a new rule from scratch, check whether CAR already has an analytic for that technique."
**Related:** MITRE ATT&CK framework, Detection rule (analytic), Sigma, detection engineering
**Plain:** A free online collection of ready-made ideas for spotting attacker behaviour. Each idea is linked to a known attack method and explains which logs it needs.
**Simple:** A cookbook of recipes for catching burglars, each recipe naming the trick it catches and the ingredients you need.

### MITRE D3FEND
**Meaning:** A MITRE knowledge graph of defensive countermeasure techniques, such as hardening, detection, isolation and eviction, linked to the ATT&CK offensive techniques they address. It gives teams a shared vocabulary for describing and comparing security controls.
**Usage:** "Map our controls to D3FEND so we can show which ATT&CK techniques we actually counter."
**Related:** MITRE ATT&CK framework, detection coverage, attack surface, threat model
**Plain:** A free reference listing ways to defend computer systems, each linked to the attacks it helps stop. It helps teams describe their defences in common terms.
**Simple:** A list of locks, alarms and guard dogs, each labelled with which burglary tricks it stops.

### honeytoken (canary token, Canarytoken)
**Meaning:** A fake piece of data, such as an API key, document or account, that nobody should ever use and that raises an alert when touched. It costs little and has very few false positives.
**Usage:** "Put a honeytoken AWS key in the old wiki, any use of it means someone is reading our docs."
**Related:** honeypot, Canary / honey detection, deception technology, High-fidelity detection
**Plain:** A fake password or file placed as bait. If anyone uses it, you know there is an intruder.
**Simple:** A marked banknote in the till: whoever spends it gives themselves away.

### Sigma correlation (Sigma correlation rule)
**Meaning:** An extension of the Sigma format that links several events or rules, for example counting events per user, counting distinct values or requiring several rules to match within a time window. Backends differ in which types they support.
**Usage:** "Use a Sigma correlation: more than twenty distinct users failing from one address in ten minutes."
**Related:** Sigma, Correlation rule, Threshold-based analytic, Rule conversion (Sigma backend)
**Plain:** A shared way to describe alarms that need several events together, not just one.
**Simple:** One cough is nothing; ten coughs in the same classroom before lunch calls for a note.

### YARA-X
**Meaning:** The Rust rewrite of YARA by VirusTotal, stable since version 1.0 in June 2025. It is largely rule-compatible with better error messages and safer parsing. Classic YARA still gets fixes, but new development goes into YARA-X.
**Usage:** "Run the old rule set through YARA-X, it flags the few patterns the new parser rejects."
**Related:** YARA rule, VirusTotal, malware analysis, Rule validation (shakeout)
**Plain:** The newer version of a popular tool that recognises harmful files by patterns.
**Simple:** The same recipes cooked on a new stove: nearly all work, a few need adjusting.

### insider threat (insider risk)
**Meaning:** Risk from people with legitimate access, whether malicious, careless or impersonated by someone who stole their account. Detection relies on context such as role, unusual volume and leaving dates, and must respect privacy and labour law.
**Usage:** "He resigned on Monday and copied the whole repository on Tuesday, treat it as an insider threat case."
**Related:** UEBA (user and entity behavior analytics), DLP (data loss prevention), logic bomb, Exfiltration analytic
**Plain:** Danger from someone who already has permitted access, on purpose or by mistake.
**Simple:** The locks are perfect, but the person taking the silverware has a key and a staff badge.

### DLP (data loss prevention)
**Meaning:** Tools and policies that find sensitive data and warn about or block its movement through email, uploads, USB drives or chat and AI tools. Rules that are too strict get bypassed or drown analysts in false positives.
**Usage:** "Start DLP with warnings only, blocking every file with a long number will stop accounting."
**Related:** Exfiltration analytic, insider threat, Data classification, False positive rate (FPR)
**Plain:** Software that notices when confidential information is about to leave the company, and warns or stops it.
**Simple:** A museum gate that beeps when a tagged painting passes, but not when visitors do.

### CDR (cloud detection and response)
**Meaning:** Detection and response for cloud environments, combining control plane logs, identities and workload signals to spot attacks such as stolen access keys creating new resources. CSPM looks for weak settings; CDR looks for someone abusing them.
**Usage:** "CSPM told us the role was too broad, CDR told us someone was using it at 3 a.m."
**Related:** CSPM (Cloud Security Posture Management), CNAPP (CWPP), AWS CloudTrail (cloud audit logs), XDR (extended detection and response)
**Plain:** Watching rented cloud systems for signs of an attack in progress, and reacting to it.
**Simple:** A building inspector lists the weak windows; the night guard sees someone climbing through one.

### detection (security detection)
**Meaning:** Logic that looks for attacker behavior in telemetry, or the finding it produces when it matches. A detection is judged by what it catches, how much noise it makes and whether an analyst knows what to do with it.
**Usage:** "We have a detection for log clearing, but nothing yet for new admin accounts."
**Related:** detection logic (rule condition), rule severity and confidence, brittle detection
**Plain:** An automatic check that raises a flag when something looks like an attack.
**Simple:** A smoke alarm: a rule inside it watches for signs of fire and beeps so a person can go and check.

### detection logic (rule condition)
**Meaning:** The exact fields, values and combinations that must be true for a rule to fire, such as a certain parent process together with a certain command line. Small choices here decide what gets missed and what floods the queue.
**Usage:** "Tighten the detection logic to require an Office parent, or every admin script will trigger it."
**Related:** detection (security detection), wildcard matching (contains, startswith), field mapping (log field names)
**Plain:** The precise "if this and that happen, raise an alarm" part of a security rule.
**Simple:** A nightclub doorman's instruction: no entry if you wear sports shoes and have no invitation. Change one word and different people get in.

### rule severity and confidence
**Meaning:** Two separate ratings on a detection. Severity says how bad it would be if the finding is real, and confidence says how likely it is to be real. Together they decide the order analysts work alerts and whether anyone is woken up.
**Usage:** "Keep the severity high but mark confidence low until we've seen how noisy it is."
**Related:** base rate fallacy (rare attacks), alert throttling (rule suppression window), detection (security detection)
**Plain:** One score for how serious a warning would be, another for how sure we are that it isn't a false alarm.
**Simple:** A faint smell of gas rates high on danger but low on certainty, so you check quickly without calling everyone out.

### allowlist (whitelist)
**Meaning:** A list of known good programs, senders, hashes or addresses that rules or controls let through. In detections, every entry is a blind spot, so keep them narrow, give each an owner and a reason, and review them regularly.
**Usage:** "Don't allowlist the whole folder, allowlist that signed backup tool run by its service account."
**Related:** blocklist (denylist), application control (application allowlisting, WDAC, AppLocker), brittle detection
**Plain:** A list of things that are trusted and don't set off the alarm.
**Simple:** The guest list at a private party. Whoever is on it walks in, so a careless entry lets trouble in too.

### blocklist (denylist)
**Meaning:** A list of known bad hashes, domains, addresses or senders that tools reject or alert on. It is quick to apply during an incident, but attackers change these values cheaply, so it complements behavior detection and old entries need expiry.
**Usage:** "Add both domains to the blocklist now, then write a detection that survives them changing domains."
**Related:** allowlist (whitelist), sinkhole (DNS sinkhole), Summiting the Pyramid (robust detection)
**Plain:** A list of things already known to be harmful, which get stopped on sight.
**Simple:** Photos of banned shoplifters by the till. It works until one of them changes their appearance.

### wildcard matching (contains, startswith)
**Meaning:** Matching part of a value, such as any command line that contains a string, instead of the whole value. It catches more variants but also more harmless events, and leading wildcards can make searches slow in many log platforms.
**Usage:** "Use endswith on the file path, because contains also matches every folder with that word in it."
**Related:** case sensitivity in rules, detection logic (rule condition), evasion testing (rule bypass)
**Plain:** Searching for a piece of text anywhere inside a longer one. Too loose and it grabs the wrong things, too strict and it misses.
**Simple:** Searching your contacts for "ann" finds Ann, but also Joanna and Hannah.

### case sensitivity in rules
**Meaning:** Whether a rule treats uppercase and lowercase as different. Windows commands and paths usually ignore case, so attackers can vary it freely and a case-sensitive match misses them. Query languages differ, so test each operator.
**Usage:** "The rule missed it because they typed PoWeRsHeLl and that operator is case-sensitive."
**Related:** wildcard matching (contains, startswith), evasion testing (rule bypass), Linux forensics
**Plain:** Whether "Virus" and "virus" count as the same word. A rule that says no can be fooled by odd capital letters.
**Simple:** A guard looking for "Smith" on a badge who waves through "SMITH" because it looks different.

### field mapping (log field names)
**Meaning:** Translating the field names a rule expects into the names your log platform uses, such as for the process command line. A wrong mapping usually produces no error, only a rule that never fires, so test each one with real events.
**Usage:** "The converted rule looks for a field we don't have, so fix the field mapping before enabling it."
**Related:** logsource (Sigma logsource), pySigma (sigma-cli), test data (attack dataset, Mordor, Security Datasets)
**Plain:** Different tools give the same piece of information different labels. The rule has to use the labels your system knows.
**Simple:** A recipe asks for "cilantro" but your shelf says "coriander". Unless someone connects the two, you think you have none.

### logsource (Sigma logsource)
**Meaning:** The part of a Sigma rule that says what kind of logs it applies to, using keys such as product, category and service. Conversion tools use it to pick the right index, table or event type in your platform.
**Usage:** "The logsource says process creation on Windows, so it needs Sysmon or 4688 events to work."
**Related:** field mapping (log field names), pySigma (sigma-cli), SigmaHQ repository
**Plain:** A line in a security rule telling which kind of records to look through. Sigma is a shared format for writing such rules.
**Simple:** The note on a search request saying "check the guest register, not the parking records".

### pySigma (sigma-cli)
**Meaning:** pySigma is the Python library that turns Sigma rules into queries for a particular platform, and sigma-cli is its command line tool. Backends produce the query language and processing pipelines adjust field names and log sources.
**Usage:** "Run sigma-cli with our pipeline and check what query comes out before deploying."
**Related:** logsource (Sigma logsource), field mapping (log field names), CI pipeline for detections
**Plain:** Tools that translate a security rule written once in a common format into the language of your own search system.
**Simple:** A travel adapter: the same plug works in many countries once you pick the right piece.

### SigmaHQ repository
**Meaning:** The main public collection of Sigma detection rules, maintained by the community on GitHub. It is a large starting point, but each rule still needs review for your log sources, noise level and field names before it goes live.
**Usage:** "Check SigmaHQ for an existing rule before writing one from scratch."
**Related:** pySigma (sigma-cli), logsource (Sigma logsource), Elastic detection rules (elastic/detection-rules)
**Plain:** A big free library of ready-made rules for spotting attacks, shared by security people.
**Simple:** A shared recipe collection. Great to start from, but you still taste and adjust for your own kitchen.

### Elastic detection rules (elastic/detection-rules)
**Meaning:** Elastic's public repository of detection rules for its security product, with tests and command line tooling for managing them. Teams use it both for ready rules and as a model for running their own detections as code.
**Usage:** "Their repo already has a rule for this, and it shows which integrations we need."
**Related:** SigmaHQ repository, detection repository (rules in Git), Elastic Defend
**Plain:** A published set of attack-spotting rules from the company behind the Elastic search platform, free to read.
**Simple:** A manufacturer publishing the wiring diagrams for its alarm sensors, so customers can see exactly what each one reacts to.

### Splunk Security Content (ESCU)
**Meaning:** Splunk's published library of detections, analytic stories and response guidance, delivered to Splunk as the ES Content Update app. Each detection lists the data it needs, so check your data models and sources before enabling it.
**Usage:** "Enable the ESCU story for ransomware, but only the searches we actually have data for."
**Related:** Elastic detection rules (elastic/detection-rules), SigmaHQ repository, detection rule metadata (author, references, ATT&CK tags)
**Plain:** A ready-made pack of security searches for the Splunk log analysis product, grouped by type of threat.
**Simple:** An expansion pack of checklists for inspectors, sorted by problem: fire, flood, break-in.

### Sentinel analytics rule
**Meaning:** A rule in Microsoft Sentinel that runs a KQL query on a schedule or in near real time and creates alerts and incidents from the results. Entity mapping links users, hosts and addresses so analysts can investigate them.
**Usage:** "Map the account and IP in that analytics rule, or the incident shows nothing to click on."
**Related:** custom detection rule (Defender custom detection), lookback period (rule schedule overlap), alert throttling (rule suppression window)
**Plain:** A saved search in Microsoft's security monitoring service that runs by itself and raises an alarm when it finds something.
**Simple:** A standing order to a night watchman: every hour check the logbook for this, and ring me if you see it.

### custom detection rule (Defender custom detection)
**Meaning:** Your own advanced hunting query in Microsoft Defender, saved to run automatically and raise alerts. It can trigger response actions such as isolating a device, so confirm it is accurate before attaching any action.
**Usage:** "That hunting query found it twice, so let's turn it into a custom detection."
**Related:** Sentinel analytics rule, backtesting (historical rule test), Microsoft Defender for Endpoint (MDE)
**Plain:** A search you write yourself that Microsoft's security product then repeats automatically and warns you about.
**Simple:** Turning a check you once did by hand into a standing reminder that does it for you.

### YARA-L (Google SecOps rule language)
**Meaning:** The rule language of Google Security Operations for matching single events or patterns across several events within a time window. Despite the name, it is for log detection and differs from YARA, which matches file and memory contents.
**Usage:** "Write it in YARA-L as a multi-event rule: failed logins and then a success for the same user."
**Related:** correlation window (time window, sessionization), Sentinel analytics rule, logsource (Sigma logsource)
**Plain:** A way of writing rules for Google's security monitoring service, describing which events in the records should raise an alarm.
**Simple:** A form with blanks: who, did what, how often, within how long. Fill it in and the watcher follows it.

### Suricata rule (Snort rule)
**Meaning:** A one-line text signature with an action, a protocol, addresses, ports and match options that describes network traffic to alert on or block. The two engines share much of the syntax but not all of it. Encrypted traffic limits what content it can see.
**Usage:** "Add a Suricata rule for that server name and see which hosts light up."
**Related:** Emerging Threats ruleset (ET Open), Talos rules (Snort subscriber ruleset), beaconing
**Plain:** A written description of suspicious network traffic that a monitoring program watches for.
**Simple:** A customs officer's note: flag any parcel from this address to that one with this mark on it.

### Emerging Threats ruleset (ET Open)
**Meaning:** A free, frequently updated set of network signatures for Suricata and Snort, maintained by Proofpoint with community input. Enable categories that fit your environment and tune noisy rules, because loading everything floods analysts.
**Usage:** "ET Open fired a policy rule on every gaming client, so disable that category."
**Related:** Suricata rule (Snort rule), Talos rules (Snort subscriber ruleset), blocklist (denylist)
**Plain:** A free, regularly updated collection of patterns that help spot harmful network traffic.
**Simple:** A shared, updated book of wanted posters for the guard at the gate.

### Talos rules (Snort subscriber ruleset)
**Meaning:** Network signatures for Snort written by Cisco's Talos research group. Paying subscribers get new rules first, registered users receive them later, and a smaller community set is free.
**Usage:** "We pay for the subscriber rules, so the signature for this flaw should already be on the sensors."
**Related:** Suricata rule (Snort rule), Emerging Threats ruleset (ET Open), emergency patching (virtual patching)
**Plain:** Attack-spotting patterns from Cisco's security researchers for a network monitoring program called Snort.
**Simple:** A magazine that subscribers receive on release day, while other readers get it later.

### correlation window (time window, sessionization)
**Meaning:** The span within which events must occur to be counted or joined together, or the grouping of one actor's activity into sessions. Too short misses slow attacks, too long connects unrelated events and costs more to compute.
**Usage:** "Widen the correlation window, because they wait twenty minutes between the login and the download."
**Related:** lookback period (rule schedule overlap), late-arriving events (ingestion delay), YARA-L (Google SecOps rule language)
**Plain:** How close in time things must happen for a rule to treat them as connected.
**Simple:** Two charges on your card a minute apart in different cities look linked and odd. A month apart, they are just travel.

### lookback period (rule schedule overlap)
**Meaning:** How far back each scheduled rule run reads. Making it longer than the run interval creates overlap that catches events arriving late or near the boundary, and duplicate alerts then have to be suppressed.
**Usage:** "The rule runs every five minutes with a fifteen minute lookback, so delayed logs still get checked."
**Related:** late-arriving events (ingestion delay), alert throttling (rule suppression window), correlation window (time window, sessionization)
**Plain:** How much past activity a repeating check reads each time. Reading a bit extra avoids gaps.
**Simple:** Mopping in overlapping strokes so no stripe of floor is skipped between one pass and the next.

### late-arriving events (ingestion delay)
**Meaning:** Log records that reach the platform some time after they happened, because of batching, offline devices or slow cloud exports. A rule that filters only on event time can run before they arrive and never see them.
**Usage:** "The audit logs lag by up to half an hour, which is why the rule missed that login."
**Related:** lookback period (rule schedule overlap), correlation window (time window, sessionization), timestamps in UTC vs local time
**Plain:** Records that show up late, after the automatic check has already looked and found nothing.
**Simple:** A postcard dated Monday that lands on Friday. If you only checked the mail on Tuesday, you never saw it.

### alert throttling (rule suppression window)
**Meaning:** Holding back repeat alerts for the same user, host or other key for a set time after the first one. It keeps the queue usable, but a badly chosen key or long window can hide new activity.
**Usage:** "Suppress by host and rule for an hour, not by rule alone, or a second victim stays hidden."
**Related:** lookback period (rule schedule overlap), rule severity and confidence, base rate fallacy (rare attacks)
**Plain:** After one warning about something, identical warnings are paused for a while.
**Simple:** Your phone shows one notice for a chatty group instead of buzzing two hundred times.

### detection rule metadata (author, references, ATT&CK tags)
**Meaning:** Descriptive fields stored with a rule, such as its owner, purpose, links, mapped ATT&CK techniques, known false positives and triage steps. Analysts use it at alert time, and engineers use it for upkeep and coverage reporting.
**Usage:** "The rule fired at night and had no description or owner, so please fill in the metadata."
**Related:** rule versioning (change history), detection repository (rules in Git), threat-informed defense
**Plain:** The notes attached to a security rule: who made it, why, and what to do when it goes off.
**Simple:** The label on a fuse box switch saying which room it controls and whom to call.

### detection repository (rules in Git)
**Meaning:** A version-controlled store holding detection rules as files, where changes go through review and are deployed from there. It gives the team history, rollback and one source of truth instead of edits made directly in the console.
**Usage:** "Don't edit it in the console, open a change in the detection repository."
**Related:** CI pipeline for detections, rule versioning (change history), pySigma (sigma-cli)
**Plain:** A shared folder with history where all security rules live, and changes are checked by a colleague first.
**Simple:** One official recipe binder with every change dated and signed, instead of sticky notes on each cook's station.

### CI pipeline for detections
**Meaning:** Automated steps that run when a rule changes: check syntax and required fields, convert queries, test against sample events and deploy after approval. It stops broken rules from reaching production. CI means continuous integration.
**Usage:** "The detection pipeline failed because the new rule doesn't match its own test event."
**Related:** detection repository (rules in Git), test data (attack dataset, Mordor, Security Datasets), backtesting (historical rule test)
**Plain:** An automatic assembly line that tests each changed security rule before putting it into use.
**Simple:** A spell checker and test drive that every new rule must pass before it is allowed on the road.

### rule versioning (change history)
**Meaning:** Keeping a record of each version of a rule with who changed it, when and why. During an investigation it answers whether the rule that should have fired looked different at the time.
**Usage:** "Check the change history, someone added that exclusion last month."
**Related:** detection repository (rules in Git), detection rule metadata (author, references, ATT&CK tags), allowlist (whitelist)
**Plain:** A diary of every change to a security rule, so mistakes can be traced and undone.
**Simple:** Tracked changes in a contract: you can see who crossed out a line and bring it back.

### backtesting (historical rule test)
**Meaning:** Running a new or changed rule over past logs before enabling it, to see how often it would have fired and on what. It estimates noise and sometimes uncovers an earlier intrusion.
**Usage:** "Backtest it on a month of data first, I don't want hundreds of alerts tonight."
**Related:** test data (attack dataset, Mordor, Security Datasets), base rate fallacy (rare attacks), CI pipeline for detections
**Plain:** Trying a new alarm on old records to see what it would have caught and how often it would have cried wolf.
**Simple:** Before installing a motion light, you check last week's camera footage to see how often cats would set it off.

### test data (attack dataset, Mordor, Security Datasets)
**Meaning:** Recorded logs of simulated attacks used to check that rules fire and that parsing works. Security Datasets, formerly called Mordor, is a public collection of them. Your own field names and formats may differ from the recording.
**Usage:** "Replay the sample events for that technique and confirm the rule catches them."
**Related:** backtesting (historical rule test), evasion testing (rule bypass), CI pipeline for detections
**Plain:** Saved records of practice attacks, used to prove that a security rule really notices them.
**Simple:** A can of test smoke for a smoke alarm: spray it at the sensor and see if it beeps, with no real fire needed.

### evasion testing (rule bypass)
**Meaning:** Deliberately running variations of a behavior, such as renamed files, reordered arguments or another tool, in an authorized setting to see whether a detection still fires. Misses show where the logic depends on details an attacker controls.
**Usage:** "We renamed the binary in the lab and the rule went silent, so it's matching the wrong thing."
**Related:** brittle detection, Summiting the Pyramid (robust detection), case sensitivity in rules
**Plain:** Testing your own alarms by trying slightly different versions of the bad behavior to see what slips through.
**Simple:** Wearing a hat and glasses to check whether the door camera still recognizes you.

### brittle detection
**Meaning:** A rule that stops working when an attacker changes something trivial, such as a file name, hash, path or argument order. It may still be useful for a short-lived threat, but it should not be counted as real coverage.
**Usage:** "Matching on that exact file name is brittle, key on what the process does instead."
**Related:** Summiting the Pyramid (robust detection), evasion testing (rule bypass), blocklist (denylist)
**Plain:** A security rule that is easy to get around because it looks for one small, changeable detail.
**Simple:** A guard told to stop "the man in the red cap". He takes the cap off and strolls in.

### Summiting the Pyramid (robust detection)
**Meaning:** A research project from MITRE's Center for Threat-Informed Defense that scores how hard a detection is to evade, building on the Pyramid of Pain. It favors rules tied to behavior an attacker can't easily avoid over file names or tool-specific strings.
**Usage:** "Score it with Summiting the Pyramid and you'll see it only catches the default tool."
**Related:** brittle detection, threat-informed defense, evasion testing (rule bypass)
**Plain:** A method for rating how easily a security rule can be fooled, and for writing ones that are harder to fool.
**Simple:** Recognizing someone by their walk rather than their jacket, because swapping a jacket is easy.

### threat-informed defense
**Meaning:** Setting priorities for controls, detections and tests from knowledge of how real attackers behave, especially those likely to target you, often mapped with ATT&CK. Results from testing feed back into the next round of priorities.
**Usage:** "Being threat-informed means we cover the techniques ransomware crews use before the exotic ones."
**Related:** DeTT&CT, Summiting the Pyramid (robust detection), detection rule metadata (author, references, ATT&CK tags)
**Plain:** Choosing what to protect against based on what attackers actually do, not on guesses.
**Simple:** Reinforcing windows and side doors because local burglars use those, instead of guarding against tunnels.

### DeTT&CT
**Meaning:** An open source framework for scoring log source quality, visibility and detection coverage against MITRE ATT&CK, and comparing them with attacker behavior. It works from YAML files and can produce ATT&CK Navigator layers showing gaps.
**Usage:** "Our DeTT&CT layer shows we have good Windows visibility and almost none for cloud."
**Related:** threat-informed defense, field mapping (log field names), SigmaHQ repository
**Plain:** A free tool that helps a security team see which kinds of attacks it could notice and where it is blind.
**Simple:** A floor plan where you shade the areas your cameras can see, so the unshaded corners stand out.

### base rate fallacy (rare attacks)
**Meaning:** Forgetting that when real attacks are very rare among many events, even an accurate rule produces mostly false alarms. A tiny false positive rate applied to millions of events still buries the few true hits, so precision matters greatly.
**Usage:** "The vendor says it's very accurate, but with our event volume that's still hundreds of false alerts a day."
**Related:** rule severity and confidence, alert throttling (rule suppression window), backtesting (historical rule test)
**Plain:** If real attacks are rare, most warnings will be wrong even when the checker is quite good.
**Simple:** A test that wrongly flags one honest bag in a hundred, at an airport with one smuggler a month, mostly stops honest travelers.

### identity detection (risky sign-in rule)
**Meaning:** Rules that spot stolen accounts from identity provider logs: unusual locations or devices, impossible travel, many failures followed by success, new MFA methods or odd token use. Combining several weak signals works better than any one alone.
**Usage:** "The identity rule flagged a new device and a new country in the same sign-in."
**Related:** new country login (unfamiliar sign-in), account takeover (ATO), anonymous IP login (Tor exit node, VPN login)
**Plain:** Checks that notice when a login looks unlike the real owner of the account.
**Simple:** Your bank calling because your card was used somewhere and in a way you never use it.

### cloud detection rule (CloudTrail alert)
**Meaning:** A rule over cloud audit logs, such as AWS CloudTrail, that fires on risky API actions like disabling logging, creating access keys or making storage public. Who did it, from where and with which role decides whether it is normal.
**Usage:** "Add a rule for anyone stopping CloudTrail, that should never happen quietly."
**Related:** cloud account compromise, security tool disabled alert, leaked access key (exposed cloud credentials)
**Plain:** An automatic warning when someone makes a dangerous change to the company's rented cloud services. CloudTrail is Amazon's activity record.
**Simple:** The building's logbook triggers a call whenever someone cuts a new master key or switches off the cameras.

### new country login (unfamiliar sign-in)
**Meaning:** An alert for a successful sign-in from a country not seen before for that user or organization. Travel, mobile networks and VPNs cause many false positives, so check the device, MFA result and later activity before acting.
**Usage:** "New country, but it's their enrolled laptop and they filed travel, so close it as expected."
**Related:** identity detection (risky sign-in rule), anonymous IP login (Tor exit node, VPN login), account compromise investigation
**Plain:** A warning that someone logged into an account from a country where that person has never been seen.
**Simple:** A postcard signed by your neighbor arrives from a country they never visit. Maybe they're on holiday, maybe someone else wrote it.

### anonymous IP login (Tor exit node, VPN login)
**Meaning:** A sign-in from an address that hides the user's real origin, such as a Tor exit node or commercial VPN. Attackers use these often, and so do some staff, so combine it with device and behavior signals.
**Usage:** "An admin login from a Tor exit node is an escalation, no matter what MFA said."
**Related:** new country login (unfamiliar sign-in), identity detection (risky sign-in rule), blocklist (denylist)
**Plain:** A login through a service that hides where the person really is. Tor and VPNs are such services.
**Simple:** A caller who withholds their number. Not proof of anything, but you listen more carefully.

### mass file download alert
**Meaning:** A rule that fires when a user or app downloads far more files than usual from file shares or cloud storage. A new sync client can trigger it legitimately, so check the device, the location and whether the person is leaving.
**Usage:** "Four thousand files in an hour from one account, is that a new laptop syncing or someone taking data?"
**Related:** data exfiltration, data staging, insider incident (HR involvement)
**Plain:** A warning when someone suddenly downloads a huge pile of documents.
**Simple:** A library member who usually borrows two books wheels out a whole shelf.

### mass file rename alert (encryption activity)
**Meaning:** A rule that fires when one process or account renames or rewrites many files in a short time, often adding a new extension. It is a late sign of ransomware, so the response is to cut off the host or account at once.
**Usage:** "One user session is renaming thousands of files on the share. Disconnect it now."
**Related:** canary file (ransomware decoy file), shadow copy deletion (vssadmin), backup restore test
**Plain:** A warning that many files are changing at once, which may mean they are being locked for ransom.
**Simple:** Seeing every label in the archive room being swapped at high speed. You don't finish your coffee first.

### security tool disabled alert
**Meaning:** A detection that protection, logging or a sensor was turned off, excluded or stopped reporting. Maintenance causes some of these, so compare with planned changes, and treat an unexplained one as a sign that something is about to happen.
**Usage:** "Antivirus was disabled on the domain controller and there's no change ticket, escalate."
**Related:** defense evasion, EDR evasion (EDR killer), cloud detection rule (CloudTrail alert)
**Plain:** A warning that one of the security guards, a program or a record, has been switched off.
**Simple:** The light on the alarm panel goes out. Either a technician is working on it or someone wants it dark.

### OAuth app detection (suspicious app consent)
**Meaning:** Spotting applications newly granted access to mail or files, especially with broad rights, unknown publishers or consent right after a phishing mail. Such access survives password changes, so the grant itself has to be revoked.
**Usage:** "A user consented to an unknown app that can read all their mail. Revoke it and check who else did."
**Related:** token theft (stolen refresh token), account takeover (ATO), persistence
**Plain:** Noticing when someone gives an unfamiliar app permission to read their email or files. OAuth is how such permission is granted.
**Simple:** Handing a stranger's cleaning service a spare key. Changing your own password doesn't take that key back.

### canary file (ransomware decoy file)
**Meaning:** A bait file placed where no person or program should change it. Any edit, rename or deletion raises a high-confidence alert that something like ransomware is working through the folder. Backup and indexing tools may need exceptions.
**Usage:** "The canary file on the finance share was just rewritten, so isolate whoever touched it."
**Related:** mass file rename alert (encryption activity), allowlist (whitelist), security tool disabled alert
**Plain:** A fake file left as bait. If anything changes it, you know something is wrong.
**Simple:** A thread stretched across a doorway nobody should use. A broken thread means someone came through.
