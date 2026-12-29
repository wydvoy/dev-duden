# Reliability & Incidents

Terms for SLO/SLI management, incident response and reliability engineering.

### SLO (service level objective)
**Meaning:** A quantifiable commitment to the level of service a service provides, expressed as a percentage or latency bound over a rolling window. One SLO per level of the stack.
**Usage:** "Our SLO is 99.9 percent of requests completing under 500 ms per rolling month."
**Related:** SLA, SLI, error budget, burn rate
**Plain:** A team sets a measurable target for how well a service should work, like a percentage of fast or successful requests over a moving time window, such as the past month.
**Simple:** A pizza shop aims to deliver nearly every pizza within thirty minutes, checked over each past month.

### SLI (service level indicator)
**Meaning:** A measurable value that indicates the level of service a system provides, such as availability, latency or error rate. The signal that an SLO is at risk.
**Usage:** "The p99 latency SLI is climbing: we need to investigate the dependency."
**Related:** SLO, error budget, burn rate, availability
**Plain:** A measured number shows how well a service is doing right now, such as how often it's up, how fast it responds or how many errors happen. It warns when a target is at risk.
**Simple:** A car's fuel gauge shows how much is left. When the needle drops low, you know you might not make the trip.

### error budget (budget, SLO budget)
**Meaning:** The portion of unreliability allocated to a service, computed as 100 percent minus the SLO. It funds risk, experiments and releases.
**Usage:** "We've burned 40 percent of the error budget this sprint, so we need to stabilize before new deploys."
**Related:** SLO, SLI, burn rate, release gate
**Plain:** An error budget is the amount of failure a service is allowed, found by subtracting its reliability target from 100 percent. Teams spend it on risky changes, experiments and releases.
**Simple:** Your parents allow three late nights a month. Use two on parties, and you only have one left for anything else.

### burn rate (error budget burn)
**Meaning:** The rate at which the error budget is consumed, usually expressed as a fraction of the budget per unit time. A high burn rate suggests urgent remediation.
**Usage:** "The burn rate doubled after the config change: the release paused it."
**Related:** error budget, SLO, SLA, release gate
**Plain:** Burn rate measures how quickly a service is using up its allowed amount of failure over time. A high rate means the allowance will run out soon, so fixes are urgent.
**Simple:** Your phone battery drops from full to half in an hour instead of a day. At that pace it'll die by lunch.

### SLA (service level agreement)
**Meaning:** A formal commitment to customers that defines penalties or remedies if service levels are not met. SLOs drive SLA targets; SLIs measure them.
**Usage:** "The SLA guarantees 99.5 percent monthly uptime; the SLO is stricter at 99.9 percent."
**Related:** SLO, SLI, penalty, remediation
**Plain:** A formal promise to customers states what level of service they'll get and what they receive, like refunds or credits, if it's not met. Internal targets and measurements back up this promise.
**Simple:** A delivery company promises your package in two days or your shipping fee back. It arrives late, and you get refunded.

### postmortem (post-incident review, retro)
**Meaning:** A structured analysis of an incident after resolution, focused on root causes, action items and preventing recurrence. Blameless by convention.
**Usage:** "The postmortem assigned three action items and set a follow-up in two weeks."
**Related:** incident, action items, runbook, blameless
**Plain:** After a problem is fixed, the team reviews what happened step by step. They find the root causes and agree on tasks to stop it happening again, without blaming individuals.
**Simple:** After a kitchen fire, the family sits down: the towel was too close to the stove. They move the towel hook, nobody gets scolded.

### runbook (run procedure, ops playbook)
**Meaning:** A documented, step-by-step guide for handling a known incident class. Runbooks reduce toil and ensure consistent response.
**Usage:** "Follow the runbook for database failover: promote the replica, verify lag, update DNS."
**Related:** incident, procedure, playbook, checklist
**Plain:** A runbook is a written, step-by-step guide for handling a known type of problem. It means everyone responds the same way and less repetitive thinking is needed under pressure.
**Simple:** A card taped to the fuse box says: if lights go out, flip switch three, then check the kitchen.

### incident (outage, severity)
**Meaning:** An unplanned disruption or degradation of service that requires coordinated response. Severity levels typically escalate from informational to P1.
**Usage:** "P1 incident: checkout is returning 500s for 2 percent of users."
**Related:** severity, postmortem, runbook, paging
**Plain:** An incident is an unplanned outage or slowdown of a service that needs a team to respond together. Incidents are ranked by severity, from minor notices up to the most urgent level.
**Simple:** Mid-dinner rush, the restaurant's card reader stops working, and the manager pulls staff together to take cash while someone calls for help.

### severity (P1, P2, P3)
**Meaning:** A categorical ranking of incident impact, typically P1 (service down) through P3 (minor). Drives escalation and response resources.
**Usage:** "The outage is P1: all hands on deck and the incident lead has been paged."
**Related:** incident, escalation, on-call
**Plain:** Severity is a ranking of how badly a problem affects users, typically from P1 (service down) to P3 (minor). The ranking decides how urgently and with how many people the team responds.
**Simple:** A hospital tags patients by urgency: a broken leg goes ahead of a sore throat.

### paging (alert, notification)
**Meaning:** A notification mechanism that pages an on-call when a condition crosses a threshold, usually tied to an SLI breach. Must be actionable and not noisy.
**Usage:** "The pager fired on the latency SLI breach; we opened the incident and started the runbook."
**Related:** alert, on-call, threshold, SLI
**Plain:** When a measurement crosses a set limit, usually a sign that service is slipping, a notification wakes up the person on duty. Each page should need real action and not fire too often.
**Simple:** A baby monitor beeps loudly only when the baby actually cries, not at every little rustle, so the parent gets up.

### alert (threshold alert)
**Meaning:** An automated notification that a monitored metric has crossed a configured boundary. Alerts should have a clear owner and a runbook.
**Usage:** "The alert fires when error rate exceeds 1 percent for five minutes; it's suppressed during deploys."
**Related:** paging, SLI, threshold, incident
**Plain:** An alert is an automatic notification that a watched measurement has gone past a set limit. Each alert should have a clear person responsible and a guide for what to do.
**Simple:** The fridge beeps when its door has been open too long, so whoever's nearby closes it.

### blast radius (blast area, failure domain)
**Meaning:** The scope of impact when a component fails, expressed in affected users, services or data. Used to judge the risk of a change and to plan isolation and failover.
**Usage:** "The blast radius is limited to the us-east-1 region because the database is multi-region."
**Related:** incident, SLO, failover, redundancy
**Plain:** Blast radius is how far the damage spreads when one part fails, counted in affected users, services or data. Teams use it to judge risky changes and plan how to contain failures.
**Simple:** A single blown fuse cuts power only to the kitchen, while the rest of the house stays lit.

### failover (switchover)
**Meaning:** The automated or manual process of switching to a redundant component when the primary fails. A core reliability pattern.
**Usage:** "The failover to the secondary data center completed in under thirty seconds."
**Related:** blast radius, redundancy, DR, switchover
**Plain:** When the main component fails, a backup takes over its work. A system can switch automatically, or a person can start the switch.
**Simple:** The main checkout server stops responding. An operator redirects orders to a spare server, and customers can check out again.

### redundancy
**Meaning:** Designing multiple independent paths so that failure of one does not lose service. Redundancy eliminates single points of failure.
**Usage:** "We added a second availability zone for redundancy; the failover test passed."
**Related:** failover, HA, blast radius, DR
**Plain:** A system is built with several independent ways to do the same job, so if one fails, another keeps the service going. No single broken part can take everything down.
**Simple:** A plane has two engines; one stops working, and the other keeps it flying to the airport.

### steady state (normal operation baseline)
**Meaning:** The measurable behaviour of a system when it is functioning normally, used as the reference for incident detection and chaos experiments.
**Usage:** "The steady state is defined as error rate under 0.1 percent and p99 latency under 300 ms."
**Related:** baseline, SLO, chaos engineering, hypothesis
**Plain:** Steady state is the measurable normal behaviour of a system when everything works. Teams compare against it to spot problems and to judge experiments that deliberately break things.
**Simple:** You know your resting heartbeat is about seventy. When the watch shows a hundred while sitting still, something's off.

### degradation (partial failure)
**Meaning:** A partial loss of functionality or performance that does not constitute a full incident but signals approaching unreliability. Often handled by feature flags or circuit breakers.
**Usage:** "Under load the UI degrades gracefully: recommendations are disabled but checkout stays up."
**Related:** load shedding, graceful degradation, circuit breaker
**Plain:** Degradation is when a service loses some features or speed but still works, short of a full outage. It hints that bigger failures may be coming, and teams often switch off extras to cope.
**Simple:** A video call goes blurry and the camera freezes, but you can still hear each other talking.

### circuit breaker (breakers, tripping)
**Meaning:** A pattern that short-circuits calls to a failing dependency after a threshold of errors, preventing cascade failure. Also a library or framework feature.
**Usage:** "The circuit breaker tripped and routed traffic to the fallback endpoint instead of the database."
**Related:** degradation, retry, fallback, resilience
**Plain:** When a service someone depends on keeps failing, calls to it are stopped after a set number of errors. This prevents the failure from spreading to everything else that relies on it.
**Simple:** After the toaster sparks a few times, the switch in the fuse box flips off, so the rest of the kitchen stays safe.

### retry storm
**Meaning:** Concurrent retries across many clients that amplify load and worsen the failure they are trying to recover from. Often self-inflicted by uniform backoff.
**Usage:** "The retry storm collapsed the downstream service; we added jitter to the backoff."
**Related:** backoff, thundering herd, circuit breaker, idempotency
**Plain:** Many clients retry failed requests at the same time, piling extra load on a struggling service and making the failure worse. Waiting the same amount before each retry often causes it.
**Simple:** A shop's door jams, and the whole crowd shoves it at once again and again, so nobody gets in and the door breaks.

### exactly-once
**Meaning:** A delivery guarantee that each event or request is processed once and only once, even if retries occur. Hard to achieve in distributed systems.
**Usage:** "We use exactly-once semantics for the event stream so duplicate orders never reach the warehouse."
**Related:** idempotency, exactly-once, duplicate detection, ordering
**Plain:** This promise means each event or request is handled one time only, never skipped and never repeated, even when messages are resent. It's hard to achieve across many connected computers.
**Simple:** You tap 'Pay' twice because the screen froze, but your bank charges you only once.

### on-call (on-call engineer, SRE)
**Meaning:** The person responsible for responding to alerts and incidents, typically on a rotating schedule. On-call must have authority and context.
**Usage:** "The on-call escalated the incident to the team lead after thirty minutes without progress."
**Related:** incident, severity, paging, handoff
**Plain:** The on-call person responds to alerts and problems during their turn, usually on a rotating schedule. They need the authority and knowledge to actually fix things.
**Simple:** This week Maria keeps the building's emergency phone. When a pipe bursts at midnight, she gets the call and handles it.

### handoff (shift handover)
**Meaning:** The structured transfer of on-call responsibilities and active incident context between shifts. Gaps in handoffs are a common source of delayed response.
**Usage:** "The handoff document includes the current SLI values, open action items and the last ping time."
**Related:** on-call, incident, context, shift change
**Plain:** When one person's duty shift ends, they pass the role and details of any ongoing problems to the next person in an orderly way. Missing details here often slow down responses.
**Simple:** A night nurse tells the morning nurse which patient needs medicine at nine and who had a bad night.

### incident commander (IC)
**Meaning:** The person who leads the incident response, sets the agenda and ensures action items are tracked. Usually the on-call for P1 incidents.
**Usage:** "The incident commander opened the bridge and started the timer; thirty minutes in, we switched the IC."
**Related:** incident, severity, postmortem, action items
**Plain:** The incident commander leads the response to a problem, keeps everyone focused and makes sure tasks are tracked. For the most serious problems it's usually the person on duty.
**Simple:** During a kitchen fire drill, one chef shouts who grabs the extinguisher, who calls for help and who leads guests out.

### action item
**Meaning:** A concrete, assigned task arising from a postmortem or incident review, intended to prevent recurrence. Action items must be measurable and owned.
**Usage:** "Three action items came from the postmortem: add circuit breaker, improve alert, update runbook."
**Related:** postmortem, retro, RCA, owner
**Plain:** An action item is a specific, assigned task that comes out of reviewing a problem, meant to stop it happening again. It needs an owner and a way to tell when it's done.
**Simple:** After the flooded basement, Dad writes 'Sam: clear the gutter by Saturday' on the fridge list.

### RCA (root cause analysis)
**Meaning:** The analysis that identifies the fundamental cause of an incident, distinct from contributing factors or symptoms. A good RCA is blameless and actionable.
**Usage:** "The RCA found that the timeout was too short for the new cache layer, not a network issue."
**Related:** postmortem, action item, incident, blameless
**Plain:** Root cause analysis finds the underlying reason a problem happened, separate from things that only contributed or symptoms that showed up. A good one avoids blame and leads to concrete fixes.
**Simple:** The plant keeps dying. It's not the sunlight or the soil; the pot has no drain hole, so the roots rot.

### SLO burn chart
**Meaning:** A graph showing error budget consumption over time, used to track whether a service is healthy, at risk or in crisis.
**Usage:** "The SLO burn chart shows we're at 80 percent consumption for the quarter."
**Related:** error budget, burn rate, SLO, SLA
**Plain:** A chart shows how much of a service's allowed failure has been used up over time. It shows at a glance whether the service is healthy, at risk or in trouble.
**Simple:** A chart on the fridge tracks the month's phone data: the line climbs fast, so you can see it'll run out early.

### error budget policy
**Meaning:** Documented rules governing how the error budget can be spent, including release gating, experiment allowances and emergency spending.
**Usage:** "The policy says any release that burns more than 10 percent of the budget requires a review."
**Related:** error budget, burn rate, release gate, SLO
**Plain:** A written set of rules explains how a team may use its allowed amount of failure, for example when releases must pause, how much room experiments get and when emergencies may use more.
**Simple:** House rule: if you've used most of your screen time by Wednesday, no new games until Monday.

### reliability engineering (SRE)
**Meaning:** The discipline of applying software engineering principles to reliability problems, including automation, toil reduction and SLO-driven risk-taking.
**Usage:** "We've been investing in reliability engineering headcount and the error budget is more meaningful."
**Related:** toil, automation, SLO, incident
**Plain:** Reliability engineering treats keeping services dependable as a software problem. Teams automate repetitive work, cut manual chores and use reliability targets to decide how much risk to take.
**Simple:** Instead of a janitor checking every light each night, someone installs sensors that report broken bulbs automatically.

### SLO compliance
**Meaning:** A service is SLO-compliant when its measured SLI stays within the SLO target over the evaluation window. Non-compliance triggers alerts or process review.
**Usage:** "The service missed its SLO this month; the compliance review starts Monday."
**Related:** SLO, SLI, burn rate, compliance review
**Plain:** A service meets its reliability target when its measured performance stays within that target over the agreed time period. If it misses, alerts or a review follow.
**Simple:** A bus company promised on-time buses all month. They were mostly on time, so they passed; a bad month means a meeting.

### toil (drudgery, manual work)
**Meaning:** Necessary but manual, repetitive operational work that adds no long-term value. SRE aims to reduce toil through automation.
**Usage:** "We automated the deployment pipeline and cut toil by 30 percent."
**Related:** SRE, automation, reliability engineering, efficiency
**Plain:** Toil is necessary hands-on work that's repetitive and adds nothing lasting. Reliability teams try to replace it with automation.
**Simple:** Every morning you manually copy yesterday's photos to a backup drive. Setting up automatic backup ends the chore.

### availability (uptime)
**Meaning:** The fraction of time a service is operational and able to serve requests, usually expressed as a percentage. The most common SLI. In the CAP theorem it means something narrower: every request to a working node gets a response.
**Usage:** "Availability is 99.8 percent this month, against the 99.9 percent SLO."
**Related:** SLO, SLI, uptime, reliability
**Plain:** Availability is how much of the time a service works and can answer requests, usually given as a percentage. In one theory about connected computers it means something narrower: every working computer answers each request.
**Simple:** A vending machine works all month except one day it's jammed, so it was available almost all the time.

### uptime
**Meaning:** The total time a service is running and accepting traffic, often measured in "nines." 99.9 percent is three nines.
**Usage:** "Our uptime is 99.95 percent, the best in the company's history."
**Related:** availability, SLO, SLI, nines
**Plain:** Uptime is how long a service has been running and accepting requests, often described in 'nines'. For example, 99.9 percent is called three nines.
**Simple:** A shop sign proudly says: open every single day this year except one.

### throttling (rate limiting)
**Meaning:** Capping the rate of requests a client may send, used to protect a downstream service from overload. Throttling should be observable and fair.
**Usage:** "The API gateway enforces per-key throttling at 1000 requests per minute."
**Related:** backpressure, saturation, DoS, rate limit
**Plain:** A service caps how many requests one client may send in a set time, protecting what's behind it from being overwhelmed. Limits should be visible and applied fairly.
**Simple:** A buffet lets each guest take one plate per trip, so the food lasts and everyone gets some.

### degraded mode
**Meaning:** A operational state where non-essential features are disabled to preserve the critical path. An explicit choice under load or failure.
**Usage:** "The system entered degraded mode: analytics are off but checkout processes normally."
**Related:** graceful degradation, circuit breaker, fallback
**Plain:** Under heavy load or failure, a service deliberately switches off non-essential features so the most important ones keep working. This is a planned choice, not an accident.
**Simple:** During a power cut, a store turns off its music and signs but keeps the checkout tills running.

### drop single requests
**Meaning:** Deliberately rejecting a small fraction of requests under overload, usually at the edge, to preserve overall service health. A form of load shedding.
**Usage:** "We drop one in a thousand requests when the queue exceeds 80 percent; the error rate stays flat."
**Related:** load shedding, backpressure, degraded mode, circuit breaker
**Plain:** When overloaded, a service deliberately turns away a small share of requests, usually right at the entrance, so it stays healthy for everyone else. It's one way of shedding extra load.
**Simple:** A packed club lets most people in but turns a few away at the door, so the dance floor doesn't get crushed.

### service level agreement
**Meaning:** A formal contract between a service provider and customer that defines expected service levels and remedies. SLOs are the internal target; SLIs are the measurement.
**Usage:** "The SLA promises 99.5 percent monthly uptime with service credits for missed targets."
**Related:** SLO, SLI, penalty, remediation
**Plain:** A formal contract between a provider and a customer sets out the expected level of service and what the customer gets if it isn't met. Internal targets and measurements support it.
**Simple:** Your gym contract promises the pool is open daily; when it's closed for a week, you get a month free.

### five whys (5 whys)
**Meaning:** A root cause technique that asks "why" repeatedly until the answer is something the team can fix. It is quick, but follows a single chain, while incidents usually have several contributing causes.
**Usage:** "The five whys ended at human error, so ask why the tool allowed it."
**Related:** RCA, postmortem, Swiss cheese model, action item
**Plain:** Asking "why" again and again until you reach the real cause.
**Simple:** A child asking "but why?" until you admit you forgot to buy batteries.

### Swiss cheese model
**Meaning:** A picture of accidents in which each safeguard is a slice with holes, and harm occurs when the holes line up. It moves attention from one culprit to several weak layers.
**Usage:** "Review, tests and the canary all missed it, a Swiss cheese model incident."
**Related:** five whys, redundancy, blast radius, postmortem
**Plain:** Accidents happen when several small gaps in protection line up.
**Simple:** Several leaky umbrellas held on top of each other: you only get wet where all the holes meet.

### normalization of deviance
**Meaning:** The gradual process in which a team gets used to broken rules or warnings because nothing bad has happened yet. The term comes from a study of the Challenger space shuttle disaster.
**Usage:** "We've ignored that red check for months, that's normalization of deviance."
**Related:** alert fatigue, Swiss cheese model, flaky test, postmortem
**Plain:** Slowly accepting something unsafe as normal because it went well so far.
**Simple:** Driving with the warning light on until you no longer see it.
