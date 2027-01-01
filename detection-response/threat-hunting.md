# Threat Hunting

### Threat hunting
**Meaning:** Proactive, hypothesis-driven searching through telemetry for threats that automated alerts have not surfaced.
**Usage:** "Threat hunting this week looked for token theft the alert rules never covered."
**Related:** hypothesis, baselining, detection engineering
**Plain:** People actively search activity records, guided by a guess they want to test, for threats that automatic warnings haven't caught.
**Simple:** Instead of waiting for the smoke alarm, you check the attic for a hidden, smoldering wire.

### Threat hunter
**Meaning:** An analyst who designs and runs hunts, combining data analysis, adversary knowledge, and creative pivoting.
**Usage:** "The hunter found nothing malicious, but proved the dataset could answer the question."
**Related:** Tier 3 analyst, hypothesis, hunt report
**Plain:** An analyst who plans and runs hunts, mixing data analysis, knowledge of how attackers work, and creative leaps from one clue to the next.
**Simple:** A park ranger reads the tracks, knows how poachers behave, and follows a broken twig to a hidden camp.

### Hypothesis (hunt hypothesis)
**Meaning:** A testable statement (an actor is using technique X in our environment) that a hunt tries to prove or refute.
**Usage:** "Our hypothesis: stolen tokens are replayed from unusual networks within an hour."
**Related:** threat hunting, MITRE ATT&CK, validation
**Plain:** A testable statement, such as 'an attacker is using this method on our network', that a hunt tries to prove or disprove.
**Simple:** 'I think the cat eats the plant at night.' You set up a camera to find out.

### Hypothesis-driven hunting
**Meaning:** Hunts structured around explicit hypotheses derived from intelligence, incidents, or observed anomalies.
**Usage:** "Hypothesis-driven hunting beat random dashboard browsing by finding the dormant account."
**Related:** hypothesis, intelligence-led hunting, ATT&CK
**Plain:** Hunts built around a clear, stated guess that comes from threat reports, past incidents or strange activity someone noticed.
**Simple:** Instead of searching the whole house for lost keys, you think 'I had them in the car' and check there.

### Intelligence-led hunt
**Meaning:** A hunt triggered by threat intelligence about an actor, campaign, or technique relevant to the environment.
**Usage:** "This intelligence-led hunt started from the new advisory on that ransomware group."
**Related:** threat intelligence, retroactive search, hypothesis
**Plain:** A hunt started because of news about an attacker group, campaign or method that matters to your own systems.
**Simple:** After neighbors report a thief trying car doors, you check your own car camera's footage from last week.

### Incident-led hunt
**Meaning:** A hunt spun off an incident to find related compromise beyond the confirmed hosts.
**Usage:** "The incident-led hunt found a second foothold the first containment missed."
**Related:** incident response, scoping, pivoting
**Plain:** A hunt that grows out of an incident, looking for related break-ins beyond the computers already known to be affected.
**Simple:** After finding one mouse in the kitchen, you check the garage and the attic for more.

### Baselining
**Meaning:** Establishing normal patterns of behaviour per user, host, or application so deviations can be judged.
**Usage:** "Baselining showed that server normally uploads two gigabytes on Sundays."
**Related:** baseline, anomaly detection, outlier analysis
**Plain:** Measuring what normal activity looks like for each user, computer or app, so unusual changes can be judged against it.
**Simple:** You note how far your dog walks each day for a month, so a lazy day later stands out.

### Baseline
**Meaning:** The measured normal range (counts, timing, destinations) against which current activity is compared.
**Usage:** "Set the baseline per department; one global number flags back-office staff as anomalies."
**Related:** baselining, peer group, statistical detection
**Plain:** The measured normal range, such as counts, timing and destinations, that current activity is compared against.
**Simple:** Your resting heart rate is usually around sixty, so ninety while lying on the couch catches your attention.

### Outlier analysis
**Meaning:** Searching for entities or events lying far outside their baseline or peer group.
**Usage:** "Outlier analysis surfaced the one laptop resolving the rare domain a thousand times."
**Related:** baselining, peer-group analysis, anomaly
**Plain:** Searching for users, computers or events that sit far outside their own normal pattern or that of similar ones.
**Simple:** In a class photo, everyone wears uniform except one kid in a dinosaur costume, and your eye finds them instantly.

### Outlier
**Meaning:** A data point unusually distant from the norm that may, after review, indicate compromise or a new business process.
**Usage:** "Most outliers were the new backup agent; one was the real intrusion."
**Related:** outlier analysis, triage, benign anomaly
**Plain:** A data point unusually far from normal. After review, it might signal a break-in, or just a new, legitimate way of working.
**Simple:** One water bill is triple the usual: maybe a leak, maybe the new pool.

### Benign anomaly
**Meaning:** Statistically unusual but legitimate behaviour, such as a migration project moving unusual volumes.
**Usage:** "Document the benign anomaly so the next hunter does not re-investigate it."
**Related:** outlier, false positive, baselining
**Plain:** Activity that looks statistically unusual but is legitimate, such as a planned project moving far more data than usual.
**Simple:** Your card shows a huge furniture-store charge, which looks odd, but you really did just buy a sofa.

### Pivoting (pivot)
**Meaning:** Following an indicator across datasets (hash to hosts, IP to DNS queries, user to logons) to expand scope.
**Usage:** "Pivot from the hash to every host that touched it in ninety days."
**Related:** indicator, scoping, entity
**Plain:** Following one clue across different records, such as from a file's fingerprint to the computers that had it, to widen what you know.
**Simple:** A lost dog's tag gives a phone number, the number gives an address, and the address leads to its owner.

### Pivot chain
**Meaning:** A sequence of linked pivots expanding from an initial seed to the full set of related activity.
**Usage:** "The pivot chain ended at the mailbox rule, which was the actual persistence."
**Related:** pivoting, timeline, scoping
**Plain:** A string of linked pivots that starts from one first clue and expands until all the related activity is found.
**Simple:** A muddy footprint leads to a boot, the boot to a store receipt, the receipt to the buyer's name.

### Hunt scope
**Meaning:** The defined boundaries of a hunt: data sources, time window, asset classes, and the hypothesis under test.
**Usage:** "Hunt scope is endpoints plus identity logs for the last quarter, excluding test labs."
**Related:** hypothesis, data availability, reporting
**Plain:** The agreed limits of a hunt: which data sources, which time period, which kinds of machines, and the guess being tested.
**Simple:** We search only the backyard and garage, only for the past week, to find where the cat hides.

### Hunt question (analytic question)
**Meaning:** The concrete query or analysis the hunt must answer to resolve its hypothesis.
**Usage:** "The hunt question is whether any host ever queried that domain outside the sandbox."
**Related:** hypothesis, query, evidence
**Plain:** The concrete question or analysis a hunt must answer to prove or disprove its guess.
**Simple:** Not 'Is the house unsafe?' but 'Did anyone open the back door after midnight this week?'

### Structured analytic technique
**Meaning:** A disciplined method (hypothesis testing, analysis of competing hypotheses) reducing bias in hunt conclusions.
**Usage:** "Analysis of competing hypotheses kept us from locking onto the loudest explanation."
**Related:** bias, blind spot, reporting
**Plain:** A disciplined method, such as testing hypotheses or weighing several explanations side by side, that reduces bias in the conclusions a hunt reaches.
**Simple:** Judges score every cake with the same checklist instead of picking whichever smells best first.

### Analysis of competing hypotheses (ACH)
**Meaning:** Listing explanations and scoring evidence against each, instead of confirming a favoured theory.
**Usage:** "ACH showed a service account bug explained the logons better than an attacker."
**Related:** structured analytic technique, hypothesis, evidence
**Plain:** Listing every possible explanation and scoring each piece of evidence against all of them, rather than only seeking support for a favourite theory.
**Simple:** Wilting plant: too little water, too much sun, or bugs? You weigh each clue against all three before deciding.

### Confirmation bias (in hunting)
**Meaning:** Seeking evidence that supports the initial hypothesis while discounting contradictory findings.
**Usage:** "Confirmation bias nearly hid that the beacon was our own monitoring agent."
**Related:** structured analytic technique, ACH, blind spot
**Plain:** In a hunt, looking for evidence that supports your first guess while brushing aside findings that contradict it.
**Simple:** Sure your brother ate the cookies, you notice crumbs on his shirt but ignore the dog licking the plate.

### Blind spot (hunt blind spot)
**Meaning:** An area (data source, host class, technique) the hunt or programme cannot observe at all.
**Usage:** "macOS unsigned processes are a blind spot until the new sensor lands."
**Related:** telemetry gap, sensor coverage, coverage map
**Plain:** A blind spot is a part of the setup that a hunt cannot see at all, such as a kind of computer or a record that is never collected.
**Simple:** A guard watches every camera in a store, but the back storeroom has no camera, so nobody would ever see someone inside.

### Data availability check
**Meaning:** Verifying required fields and history exist and are parseable before committing to a hunt.
**Usage:** "The data availability check killed the hunt: command lines are not logged on servers."
**Related:** telemetry requirement, hunt scope, baselining
**Plain:** Before starting a hunt (a search for hidden attackers), the team confirms the records it needs actually exist, go back far enough, and can be read.
**Simple:** Before baking, you check the cupboard for flour and eggs. No eggs means you pick a different recipe instead of starting.

### Hunting maturity model
**Meaning:** A five-level scale from HMM0 to HMM4 describing how capable an organization is at threat hunting. At HMM0 it relies on automated alerts, at HMM2 it follows hunting procedures made by others, at HMM3 it creates its own, and at HMM4 it automates the successful ones.
**Usage:** "We sit at HMM2: we follow published hunts, but don't write our own yet."
**Related:** maturity, automation, programme metrics
**Plain:** A ladder with five steps that shows how good a team is at searching for hidden attackers, from only waiting for alarms to inventing and automating its own searches.
**Simple:** Like belt colors in karate: a white belt tries moves at random, a black belt follows practiced routines every single day.

### HM-1 / ad hoc hunting (level 1)
**Meaning:** The earliest maturity stage: infrequent, reactive hunts with no repeatable process or metrics.
**Usage:** "At HM-1 the hunt lives in one analyst's head and dies when they change teams."
**Related:** hunting maturity model, HM-2
**Plain:** The first stage of hunting maturity: hunts happen rarely, usually in reaction to something, with no written steps to repeat and no measurements.
**Simple:** One cook makes a great soup from memory, never writes it down, and only cooks it when guests suddenly show up.

### HM-2 / repeatable hunting (level 2)
**Meaning:** Hunts are documented and repeatable with some automation, though mostly triggered by known events.
**Usage:** "HM-2 means the next analyst can rerun last month's hunt exactly."
**Related:** hunting maturity model, playbook, automation
**Plain:** The second stage: hunts are written down so anyone can repeat them, with some steps automated, but they mostly start because of a known event.
**Simple:** The soup recipe is now written on a card, so any cook can make it, but only when someone asks for it.

### HM-3 / fully integrated hunting (level 3)
**Meaning:** The highest stage: hunting integrated with detection engineering, intel, and automation, with measured outcomes.
**Usage:** "At HM-3, hunt findings become detections automatically through a promotion path."
**Related:** hunting maturity model, promotion criteria, detection engineering
**Plain:** The highest stage: hunting is tied into building alerts, outside threat information and automation, and its results are measured.
**Simple:** The kitchen's best new dish automatically joins the menu, and staff track how often customers order it.

### Hunt metrics
**Meaning:** Measures such as hunts run, hypotheses tested, findings, detections promoted, and time to answer.
**Usage:** "Hunt metrics count hypotheses refuted too; a clean negative is still an answer."
**Related:** maturity model, reporting, MTTD
**Plain:** Numbers that track hunting work, such as how many hunts ran, which ideas were tested, what was found, how many became permanent alerts, and how long answers took.
**Simple:** A detective's notebook counts cases opened, leads checked, culprits found and days each case took, including cases where nobody was guilty.

### Negative finding (clean hunt)
**Meaning:** A hunt that completes without finding malicious activity, evidencing (within its scope) absence of that behaviour.
**Usage:** "Report the negative finding with its scope, so nobody over-claims 'we are clean.'"
**Related:** hunt report, hypothesis, blind spot
**Plain:** A hunt that finishes without finding attacker activity. It shows that behavior was absent only within what the hunt actually searched.
**Simple:** You search the kitchen and living room for lost keys and find nothing. They aren't in those rooms, but they could be elsewhere.

### Positive finding (hunt hit)
**Meaning:** Evidence discovered by a hunt of previously undetected malicious activity, usually spawning an incident.
**Usage:** "The hunt hit turned into a severity-two incident within the hour."
**Related:** incident, escalation, scoping
**Plain:** A hunt uncovers proof of attacker activity that nothing had noticed before, which usually starts a formal response to the incident.
**Simple:** Checking the attic for no particular reason, you find a raccoon nest, and suddenly you're calling animal control.

### Hunt evidence
**Meaning:** The queries, results, timestamps, and artefacts preserving how a finding was reached and can be reproduced.
**Usage:** "Attach hunt evidence to the ticket: query, window, and the raw rows that matter."
**Related:** chain of custody, reproducibility, report
**Plain:** The saved searches, results, times and files that show how a finding was reached, so someone else can check it or repeat it.
**Simple:** A math student writes every step of the solution, not just the answer, so the teacher can follow and check it.

### Reproducibility (in hunting)
**Meaning:** Another analyst with the same query and window reaches the same result from the recorded evidence.
**Usage:** "Reproducibility failed because the dashboard used a rolling window nobody recorded."
**Related:** hunt evidence, saved search, reporting
**Plain:** Another analyst uses the same recorded search and the same time range and gets the same result as the original hunter.
**Simple:** You share a cake recipe with exact amounts and oven time, and your friend bakes the identical cake.

### Hunt report
**Meaning:** A written record of hypothesis, scope, method, findings, limitations, and recommended detections or fixes.
**Usage:** "The hunt report lists the telemetry gap as the main limitation, not a footnote."
**Related:** negative finding, positive finding, backlog
**Plain:** A written record of a hunt: the idea tested, what was covered, how it was done, what was found, what it couldn't check, and suggested fixes or new alerts.
**Simple:** After searching the house for a leak, you write down which rooms you checked, what you found, and that the attic was locked.

### Hunt backlog (hunt ideas queue)
**Meaning:** Prioritised list of future hypotheses from intel, incidents, and coverage gaps awaiting hunter capacity.
**Usage:** "The hunt backlog is ranked by actor relevance, not by who shouted loudest."
**Related:** detection backlog, prioritisation, intelligence-led hunt
**Plain:** A ranked list of future hunt ideas, drawn from threat news, past incidents and unchecked areas, waiting until a hunter is free.
**Simple:** A to-do list of rooms to search for a missing ring, ordered by where it most likely fell.

### Statistical hunting
**Meaning:** Using distributions, clustering, and peer comparisons rather than known-bad lists to find anomalies.
**Usage:** "Statistical hunting caught the slow exfiltration no indicator ever named."
**Related:** outlier analysis, baselining, machine learning
**Plain:** Finding unusual activity by comparing patterns, groupings and similar machines against each other, instead of checking against lists of known bad things.
**Simple:** A teacher notices one student's homework scores look nothing like their classmates', even without any list of cheaters.

### Clustering (in hunts)
**Meaning:** Grouping similar events or entities algorithmically to reveal campaigns hidden in volume.
**Usage:** "Clustering by command-line fragments grouped forty hosts into one story."
**Related:** statistical hunting, aggregation, campaign
**Plain:** A program groups similar events or accounts together automatically, so an organized attack hidden among huge amounts of data shows up as one group.
**Simple:** Sorting a giant pile of laundry by color reveals that ten matching red socks all came from the same set.

### Rare command hunting
**Meaning:** Searching for commands, flags, or parents that almost never occur in the environment.
**Usage:** "Rare command hunting found certutil downloads on exactly two workstations."
**Related:** outlier analysis, command-line detection, baselining
**Plain:** Looking for commands that rarely happen in a system helps find unusual activity. It checks for rare actions that might signal a security issue.
**Simple:** A security tool notices that only two computers used a rarely seen command to download files, which might mean something is wrong.

### Rare process hunting
**Meaning:** Ranking process names, parents, and paths by rarity to surface living-off-the-land abuse.
**Usage:** "Rare process hunting put an unsigned rundll32 child at the top of the list."
**Related:** process tree, peer group, behavioural detection
**Plain:** Ranking running programs by how rarely their names, launchers and file locations appear, to spot attackers misusing normal built-in tools.
**Simple:** Everyone in the office uses the shredder sometimes, but someone using it at midnight from the mailroom tops the list of oddities.

### DNS hunting
**Meaning:** Analysing query names, lengths, volumes, and rarity to find tunnelling, DGA, or newly seen domains.
**Usage:** "DNS hunting grouped the long subdomains by parent domain and found the tunnel."
**Related:** DNS tunnelling detection, rare domain, pivoting
**Plain:** Studying the website names computers look up (how long, how many, how rare) to find hidden data channels, automatically invented names, or never-before-seen sites.
**Simple:** A phone bill shows one office calling a strange new number hundreds of times, each time dialing an oddly long extension.

### Rare domain (newly seen domain)
**Meaning:** A domain seldom or never resolved in the environment, weighted more suspicious when paired with execution.
**Usage:** "A rare domain plus a first-seen process is a hunt, not a blip."
**Related:** DNS hunting, first-seen, indicator
**Plain:** A web address that computers in the organization have rarely or never looked up before. It looks more suspicious when a newly run program appears alongside it.
**Simple:** A stranger's car on your street is odd. A stranger's car plus someone trying your door handle is worth checking.

### First-seen analysis
**Meaning:** Determining when an artefact (hash, process, domain, user behaviour) appeared for the first time.
**Usage:** "First-seen analysis dated the persistence mechanism to the phishing email."
**Related:** timeline, pivoting, rare domain
**Plain:** Working out when something, like a file, program, website or user habit, appeared for the very first time.
**Simple:** Flipping back through a guest book to find the very first day a mystery visitor signed in.

### Identity hunting (hunt for account misuse)
**Meaning:** Hunting across identity logs for token theft, impossible travel, privilege abuse, and dormant-account use.
**Usage:** "Identity hunting found the service account logging in interactively at night."
**Related:** impossible travel, token theft, dormant account
**Plain:** Searching login records for signs that accounts are misused, such as stolen sign-in passes, logins from impossibly distant places, extra powers abused, or long-unused accounts suddenly active.
**Simple:** A hotel checks its key-card log and spots a cleaner's card opening the manager's office at three in the morning.

### Dormant account use
**Meaning:** Logon or activity by an account inactive for an extended period, a classic persistence and access signal.
**Usage:** "Dormant account use on a finance system paged us before any malware alert."
**Related:** identity hunting, baseline, account lifecycle
**Plain:** An account that sat unused for a long time suddenly logs in or acts. Attackers often use such accounts to keep or gain access.
**Simple:** A key card belonging to someone who left the company last year suddenly opens the office door tonight.

### Impossible travel
**Meaning:** Logons for one identity from distant locations faster than physical travel permits.
**Usage:** "Impossible travel fired, but the second leg was our own VPN egress point."
**Related:** identity hunting, anonymisation (VPN), risk score
**Plain:** One account logs in from two distant places closer together in time than anyone could physically travel between them.
**Simple:** Your streaming account shows a login in London and another in Tokyo ten minutes later. One of them isn't you.

### Beaconing hunt
**Meaning:** Looking for regular-interval outbound connections with small, consistent payloads typical of C2 implants.
**Usage:** "The beaconing hunt used jitter analysis, so fixed sixty-second timing was not required."
**Related:** C2, statistical hunting, network telemetry
**Plain:** Looking for a computer that contacts an outside server at regular intervals with small, similar messages, a pattern typical of hidden remote-control programs left by attackers.
**Simple:** A walkie-talkie hidden in the office clicks every minute: still here. Spotting that steady rhythm reveals it.

### Jitter (timing variation in beacons)
**Meaning:** Randomised delay added between beacons to defeat naive fixed-interval detection.
**Usage:** "Jitter up to thirty percent still leaves a statistical heartbeat we can hunt."
**Related:** beaconing hunt, anomaly detection, C2
**Plain:** Attacker programs add random delays between their check-ins so the timing isn't perfectly regular, defeating simple detectors that only look for fixed intervals.
**Simple:** A spy's hidden radio beeps roughly every minute but never exactly, so a listener waiting for perfect timing misses it.

### Long-dwell hunting
**Meaning:** Hunting for low-and-slow intrusions present for weeks or months below alert thresholds.
**Usage:** "Long-dwell hunting lowered thresholds and widened the window to six months."
**Related:** dwell time, baseline, retroactive search
**Plain:** Searching for quiet intrusions that have lasted weeks or months while staying under the levels that would trigger alerts.
**Simple:** A mouse takes only one crumb a night for months, never enough for anyone to notice the missing food.

### Dwell time
**Meaning:** The period an attacker remains undetected inside an environment before discovery or eviction.
**Usage:** "Dwell time was ninety days because the technique had no telemetry at all."
**Related:** long-dwell hunting, MTTD, discovery
**Plain:** How long an attacker stays inside an organization unnoticed, from getting in until being found or removed.
**Simple:** A mouse lives in the kitchen for three months before anyone spots it and calls the exterminator.

### Hunt-to-detection handoff
**Meaning:** The formal transfer of a hunt finding into detection engineering with owner, test cases, and acceptance criteria.
**Usage:** "The hunt-to-detection handoff includes the benign examples that nearly deduped it."
**Related:** promotion criteria, detection backlog, validation
**Plain:** A hunt's finding is formally passed to the team that builds automatic alerts, with a named owner, test examples and clear conditions for being accepted.
**Simple:** A chef hands a new dish to the kitchen with a recipe card, a taste test, and rules for when it's ready to serve.

### Automated hunting (continuous hunt)
**Meaning:** Scheduled analytic searches that run hunting-style queries continuously rather than as one-off projects.
**Usage:** "Automated hunting runs the rare-command query hourly and only pages on a hit."
**Related:** hunting maturity, saved search, SOAR
**Plain:** Hunt-style searches are scheduled to run again and again automatically, instead of being done once as a separate project.
**Simple:** Instead of searching for your keys once, a tracker checks every hour and only beeps if the keys leave the house.

### Embedded hunting (in SOC operations)
**Meaning:** Hunters working shift operations so hunts start from daily anomalies, not a separate queue.
**Usage:** "Embedded hunting turned yesterday's odd aggregate into this morning's scoped hunt."
**Related:** SOC, outlier analysis, HM-3
**Plain:** Hunters work regular monitoring shifts, so hunts begin from odd things noticed that day rather than from a separate list of ideas.
**Simple:** A lifeguard on duty notices a swimmer acting oddly and checks right then, instead of noting it for next week.

### Hunt automation (query library)
**Meaning:** A maintained library of versioned hunt queries with documented purpose, scope, and expected results.
**Usage:** "Our hunt automation library has owners and review dates, like detection rules."
**Related:** automated hunting, detection as code, reproducibility
**Plain:** A kept-up collection of saved hunt searches, each with versions, a written purpose, what it covers and what results to expect.
**Simple:** A shared recipe binder where each card says what the dish is for, who updated it last, and how it should taste.

### Exploratory analysis (discovery phase)
**Meaning:** Unstructured first look at new data to learn its shape, quality, and interesting dimensions before hypothesing.
**Usage:** "Two hours of exploratory analysis showed parent IDs were useless in that dataset."
**Related:** data availability check, baselining, hunt scope
**Plain:** A loose first look at new data to learn its layout, quality and interesting parts before forming a specific idea to test.
**Simple:** Before cooking in a friend's kitchen, you open every drawer to see what tools and ingredients are actually there.

### Data profiling (dataset profiling)
**Meaning:** Summarising a source's fields, cardinality, completeness, and time coverage before hunting in it.
**Usage:** "Data profiling revealed the user field was empty on forty percent of events."
**Related:** exploratory analysis, parsing, source health
**Plain:** Summarizing a data source before hunting in it: which fields it has, how many different values each holds, how often they're empty, and what time span it covers.
**Simple:** Before using a phone book, you notice half the entries have no address and it only covers last year.

### Hunt tooling (hunt platform)
**Meaning:** The query, visualisation, and case tools hunters use to search across sources and record findings.
**Usage:** "Hunt tooling matters less than having command-line history in the first place."
**Related:** SIEM, query language, case management
**Plain:** The search, chart and case-tracking tools hunters use to look across data sources and write down what they find.
**Simple:** A detective's magnifying glass, map board and case notebook, used to search clues and record what turned up.

### stacking (frequency analysis, long-tail analysis)
**Meaning:** A threat hunting technique that counts how often a value, such as a process path, service name or autorun entry, appears across many hosts and investigates the rare outliers. Malicious artifacts often hide in the low-frequency long tail.
**Usage:** "Stack the scheduled task names across the fleet; the one present on only two hosts is worth a look."
**Related:** threat hunting, baseline, anomaly detection, long tail
**Plain:** Counting how often something appears across all company computers and looking closely at the rare ones, because odd one-offs are often signs of an attack.
**Simple:** Like sorting a bag of sweets by colour and noticing a single odd one that clearly came from another bag.

### persistence hunting
**Meaning:** Threat hunting focused on the places attackers use to survive reboots and keep access, such as run keys, services, scheduled tasks, WMI subscriptions, startup folders and cron jobs, usually by stacking entries across hosts and reviewing rare or unsigned ones.
**Usage:** "Persistence hunting turned up a WMI event subscription on six hosts that EDR never alerted on."
**Related:** autostart locations (ASEPs), stacking (frequency analysis, long-tail analysis), Autoruns, scheduled task
**Plain:** Searching computers for the hidden settings attackers use to make their programs start again automatically after a restart.
**Simple:** Checking every hiding spot in a house for a spare key a burglar might have left to come back.

### TTP-based hunting (behaviour-based hunting)
**Meaning:** Threat hunting that looks for attacker behaviours, the tactics, techniques and procedures, rather than specific indicators like hashes or IPs. Because attackers change tools more easily than methods, it finds novel activity that indicator matching misses.
**Usage:** "Don't hunt for the hash; hunt for Office spawning PowerShell, which is TTP-based and survives a recompile."
**Related:** Threat hunting, Pyramid of Pain, Hypothesis-driven hunting, MITRE ATT&CK framework
**Plain:** Looking for the typical ways attackers behave, rather than specific known clues, so new attacks using old tricks are still caught.
**Simple:** Catching a pickpocket by watching for the bump-and-grab move, not by checking faces against photos.

### PEAK framework (Prepare, Execute, Act with Knowledge)
**Meaning:** A threat hunting process published by Splunk researchers in 2023. It describes three hunt types, hypothesis-driven, baseline and model-assisted, and stresses turning results into detections and documentation.
**Usage:** "Run this as a baseline hunt in PEAK terms, we have no hypothesis yet, just a new log source."
**Related:** Hypothesis-driven hunting, Baselining, Threat hunting, Hunt-to-detection handoff
**Plain:** A step-by-step guide for searching a network for hidden attackers: prepare, search, then use what you learned.
**Simple:** A treasure hunt with a plan, a dig and a logbook, instead of random holes.

### hunt query
**Meaning:** A search written to test an idea about hidden malicious activity when no alert has fired, such as listing rare parent and child process pairs. Its results need human review, and a reliable one may become a detection rule.
**Usage:** "Save that hunt query with notes on what normal looks like, we'll run it again next month."
**Related:** threat hunting, hunting hypothesis, detection rule, anomaly
**Plain:** A question you ask the records to look for trouble that nothing has warned you about.
**Simple:** Checking the bank statement for strange charges even though the bank sent no warning.

### false lead (rabbit hole)
**Meaning:** A trace that looks promising during a hunt or investigation but turns out to be harmless or leads nowhere. Time limits, a written hypothesis and asking a colleague help analysts step back before it eats the shift.
**Usage:** "I spent two hours on that odd DLL, total rabbit hole, it ships with the printer driver."
**Related:** hunting hypothesis, false positive, timebox, investigation (security investigation)
**Plain:** A clue that seems important but isn't, and wastes your time.
**Simple:** Following muddy footprints across the house for an hour, only to find they're from your own boots.

### prevalence (file or domain prevalence)
**Meaning:** How many machines or users in an environment, or across a vendor's data, have seen a file, process or domain. Rare items deserve a closer look, though rare doesn't mean bad and widespread doesn't mean safe.
**Usage:** "Sort by prevalence, anything running on only one host goes to the top."
**Related:** stacking, anomaly, hash (MD5, SHA-256 file hash), domain reputation
**Plain:** How common something is. Things seen almost nowhere are worth checking.
**Simple:** In a room full of school uniforms, the one person in a ski mask is the one you look at.

### LOLBin hunt
**Meaning:** Hunting for misuse of legitimate system programs, known as living-off-the-land binaries, such as certutil downloading a file or mshta running remote content. The hunt compares command lines, parents and users with normal administrative use.
**Usage:** "For the LOLBin hunt, list every certutil command line with a URL in it."
**Related:** LOLBin, process tree, command line logging, baseline
**Plain:** Looking for attackers who misuse tools already built into the computer. LOLBin means living-off-the-land binary.
**Simple:** A burglar may use your own ladder. So you don't look for strange tools, you look for your ladder leaning against the upstairs window.

### hunting for web shells
**Meaning:** Searching web servers for scripts an attacker planted to run commands remotely. Typical clues are new or changed files in web folders, the web server process starting shells, and one rarely visited page receiving repeated POST requests.
**Usage:** "We hunted for web shells by listing every command shell started by the web server process."
**Related:** web shell, application logs (web server access logs), file integrity monitoring, process tree
**Plain:** Looking for hidden back doors that intruders leave on a website's server.
**Simple:** Checking your house for an extra cat flap you never installed, and for footprints leading only to it.

### service account hunting
**Meaning:** Proactively checking how service accounts are used: interactive logons, new source hosts, activity outside their job, odd hours or recent permission changes. A baseline per account makes the exceptions easy to list.
**Usage:** "The service account hunt turned up one logging on to a laptop, which it has no reason to do."
**Related:** service account, baseline, authentication logs (login logs), lateral movement
**Plain:** Looking through login records for program accounts that are behaving like people or turning up in new places.
**Simple:** The automatic cleaning robot should stay in the hallway. Finding it in the manager's office means someone is steering it.

### RMM hunt (unapproved remote tools)
**Meaning:** Searching for remote monitoring and management software that isn't approved. Attackers install legitimate remote support tools to keep access because antivirus often allows them, so analysts compare installed and running tools against the approved list.
**Usage:** "The RMM hunt found a remote desktop tool on two finance PCs that IT never deployed."
**Related:** RMM, application allowlisting, persistence, prevalence (file or domain prevalence)
**Plain:** RMM means remote monitoring and management, software for controlling computers from afar. The hunt looks for copies nobody approved.
**Simple:** The tool is like a spare key. Your landlord's is expected, but an unknown second spare is a problem.

### long connection analysis
**Meaning:** Reviewing network data for sessions that stay open unusually long, or add up to many hours, to destinations with no clear purpose. Such links can be tunnels or command channels, though backups, VPNs and streaming also run long.
**Usage:** "Sort connections by duration, one workstation held a session to a bare IP for 19 hours."
**Related:** NetFlow (IPFIX, flow records), beaconing, RITA (beacon analysis tool), tunneling
**Plain:** Looking for computers that stay connected to an unknown place for a very long time.
**Simple:** A phone call that has been open since yesterday to a number nobody recognizes deserves a question.

### RITA (beacon analysis tool)
**Meaning:** Real Intelligence Threat Analytics, an open-source tool that reads Zeek logs and scores connections for beaconing regularity, long sessions and DNS tunneling signs, giving hunters a ranked list to examine.
**Usage:** "Feed last week's Zeek logs into RITA and check the top beacon scores."
**Related:** beaconing, Zeek, long connection analysis, jitter
**Plain:** A free tool that looks through network records for computers calling somewhere with suspicious regularity.
**Simple:** Noticing that someone rings the same number every ten minutes, all night, almost to the second.

### Jupyter notebook (hunting notebook)
**Meaning:** A document mixing runnable code, query results, charts and written notes, used to carry out and record a hunt. Others can rerun it and follow the reasoning, but saved outputs may contain sensitive data.
**Usage:** "Put the queries and your conclusions in a notebook so the next hunt starts from there."
**Related:** Python (security scripting), MSTICPy, hunt query, ThreatHunter-Playbook (HEARTH)
**Plain:** A digital notebook where your searches, their results and your comments sit together.
**Simple:** A lab notebook that can repeat its own experiments when you press a button.

### MSTICPy
**Meaning:** An open-source Python library from Microsoft Threat Intelligence Center staff for use in notebooks. It queries sources such as Sentinel, enriches indicators with threat intelligence, decodes data and visualizes timelines and process trees.
**Usage:** "Use MSTICPy to look up all these addresses and plot the logons on one timeline."
**Related:** Jupyter notebook (hunting notebook), Python (security scripting), enrichment, hunt query
**Plain:** A free toolbox of ready-made code that helps security people investigate without building everything themselves.
**Simple:** A detective kit with magnifier, fingerprint powder and timeline board already packed, instead of making each one.

### ThreatHunter-Playbook (HEARTH)
**Meaning:** Community collections that share hunting knowledge. ThreatHunter-Playbook documents hunts with queries and notebooks, and HEARTH, the Hunting Exchange and Research Threat Hub, gathers hunt hypotheses contributed by practitioners.
**Usage:** "Browse HEARTH for a hypothesis about scheduled tasks before we design our own."
**Related:** hunting hypothesis, hunt query, MITRE ATT&CK, Jupyter notebook (hunting notebook)
**Plain:** Public idea collections showing defenders what to search for and how.
**Simple:** A shared recipe box for hunters: someone else already tried this one and wrote down the steps.

### LOLDrivers
**Meaning:** A community list of drivers that are vulnerable or outright malicious, with hashes and related details. Attackers load such signed drivers to reach the kernel and disable defenses, so teams use the list for blocking and hunting.
**Usage:** "Compare the driver hashes from our fleet against LOLDrivers."
**Related:** BYOVD, kernel driver, driver blocklist, hash (MD5, SHA-256 file hash)
**Plain:** A public list of low-level system add-ons that attackers abuse. Defenders check whether any are on their computers.
**Simple:** A list of door locks known to open with a hairpin, so you can check whether any are fitted in your building.

### TaHiTI methodology
**Meaning:** Targeted Hunting integrating Threat Intelligence, a hunting method developed in the Dutch financial sector. It has phases to initiate, hunt and finalize, starts from a trigger often drawn from intelligence, and records results for follow-up.
**Usage:** "Using TaHiTI, the new report is our trigger, so write the abstract and hypothesis first."
**Related:** threat hunting, hunting hypothesis, threat intelligence, PEAK
**Plain:** A step-by-step way to search for hidden attackers, guided by what is known about how they work.
**Simple:** Police hear how a burglary gang operates, then plan which streets to check and what signs to look for.

### unknown unknowns
**Meaning:** Threats or behaviors nobody has thought about, so no rule or indicator exists for them. Teams look for them by baselining normal activity, reviewing rare events and hunting without waiting for alerts.
**Usage:** "Rules cover what we expect, the hunting time is for unknown unknowns."
**Related:** threat hunting, anomaly, baseline, detection coverage
**Plain:** Dangers you don't even know to look for.
**Simple:** You lock doors against burglars, but only a walk around the house finds the raccoon nesting in the attic that you never imagined.

### domain name entropy
**Meaning:** A measure of how random the characters in a domain name look, used to surface names created by domain generation algorithms or DNS tunneling. Content delivery and cloud services also produce random names, so it needs other signals.
**Usage:** "High entropy alone flags half the CDN traffic, combine it with domain age."
**Related:** DGA, DNS tunneling, prevalence (file or domain prevalence), entropy analysis
**Plain:** A score for how much a web address looks like random typing.
**Simple:** "flowershop.com" reads like words. "xq7vz9kd2.com" looks like a cat walked over the keyboard.
