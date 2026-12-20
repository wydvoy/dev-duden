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
