# Reliability & Incidents

Terms for SLO/SLI management, incident response and reliability engineering.

### SLO (service level objective)
**Meaning:** A quantifiable commitment to the level of service a service provides, expressed as a percentage or latency bound over a rolling window. One SLO per level of the stack.
**Usage:** "Our SLO is 99.9 percent of requests completing under 500 ms per rolling month."
**Related:** SLA, SLI, error budget, burn rate

### SLI (service level indicator)
**Meaning:** A measurable value that indicates the level of service a system provides, such as availability, latency or error rate. The signal that an SLO is at risk.
**Usage:** "The p99 latency SLI is climbing: we need to investigate the dependency."
**Related:** SLO, error budget, burn rate, availability

### error budget (budget, SLO budget)
**Meaning:** The portion of unreliability allocated to a service, computed as 100 percent minus the SLO. It funds risk, experiments and releases.
**Usage:** "We've burned 40 percent of the error budget this sprint, so we need to stabilize before new deploys."
**Related:** SLO, SLI, burn rate, release gate

### burn rate (error budget burn)
**Meaning:** The rate at which the error budget is consumed, usually expressed as a fraction of the budget per unit time. A high burn rate suggests urgent remediation.
**Usage:** "The burn rate doubled after the config change: the release paused it."
**Related:** error budget, SLO, SLA, release gate

### SLA (service level agreement)
**Meaning:** A formal commitment to customers that defines penalties or remedies if service levels are not met. SLOs drive SLA targets; SLIs measure them.
**Usage:** "The SLA guarantees 99.5 percent monthly uptime; the SLO is stricter at 99.9 percent."
**Related:** SLO, SLI, penalty, remediation

### postmortem (post-incident review, retro)
**Meaning:** A structured analysis of an incident after resolution, focused on root causes, action items and preventing recurrence. Blameless by convention.
**Usage:** "The postmortem assigned three action items and set a follow-up in two weeks."
**Related:** incident, action items, runbook, blameless

### runbook (run procedure, ops playbook)
**Meaning:** A documented, step-by-step guide for handling a known incident class. Runbooks reduce toil and ensure consistent response.
**Usage:** "Follow the runbook for database failover: promote the replica, verify lag, update DNS."
**Related:** incident, procedure, playbook, checklist

### incident (outage, severity)
**Meaning:** An unplanned disruption or degradation of service that requires coordinated response. Severity levels typically escalate from informational to P1.
**Usage:** "P1 incident: checkout is returning 500s for 2 percent of users."
**Related:** severity, postmortem, runbook, paging

### severity (P1, P2, P3)
**Meaning:** A categorical ranking of incident impact, typically P1 (service down) through P3 (minor). Drives escalation and response resources.
**Usage:** "The outage is P1: all hands on deck and the incident lead has been paged."
**Related:** incident, escalation, on-call

### paging (alert, notification)
**Meaning:** A notification mechanism that pages an on-call when a condition crosses a threshold, usually tied to an SLI breach. Must be actionable and not noisy.
**Usage:** "The pager fired on the latency SLI breach; we opened the incident and started the runbook."
**Related:** alert, on-call, threshold, SLI

### alert (threshold alert)
**Meaning:** An automated notification that a monitored metric has crossed a configured boundary. Alerts should have a clear owner and a runbook.
**Usage:** "The alert fires when error rate exceeds 1 percent for five minutes; it's suppressed during deploys."
**Related:** paging, SLI, threshold, incident

### blast radius (blast area, failure domain)
**Meaning:** The scope of impact when a component fails, expressed in affected users, services or data. Used to size SLOs and plan failover.
**Usage:** "The blast radius is limited to the us-east-1 region because the database is multi-region."
**Related:** incident, SLO, failover, redundancy

### failover (failover, switchover)
**Meaning:** The automated or manual process of switching to a redundant component when the primary fails. A core reliability pattern.
**Usage:** "The failover to the secondary data center completed in under thirty seconds."
**Related:** blast radius, redundancy, DR, switchover

### redundancy (high availability, HA)
**Meaning:** Designing multiple independent paths so that failure of one does not lose service. Redundancy eliminates single points of failure.
**Usage:** "We added a second availability zone for redundancy; the failover test passed."
**Related:** failover, HA, blast radius, DR

### steady state (normal operation baseline)
**Meaning:** The measurable behaviour of a system when it is functioning normally, used as the reference for incident detection and chaos experiments.
**Usage:** "The steady state is defined as error rate under 0.1 percent and p99 latency under 300 ms."
**Related:** baseline, SLO, chaos engineering, hypothesis

### degradation (partial failure)
**Meaning:** A partial loss of functionality or performance that does not constitute a full incident but signals approaching unreliability. Often handled by feature flags or circuit breakers.
**Usage:** "Under load the UI degrades gracefully: recommendations are disabled but checkout stays up."
**Related:** load shedding, graceful degradation, circuit breaker

### circuit breaker (breakers, tripping)
**Meaning:** A pattern that short-circuits calls to a failing dependency after a threshold of errors, preventing cascade failure. Also a library or framework feature.
**Usage:** "The circuit breaker tripped and routed traffic to the fallback endpoint instead of the database."
**Related:** degradation, retry, fallback, resilience

### retry storm
**Meaning:** Concurrent retries across many clients that amplify load and worsen the failure they are trying to recover from. Often self-inflicted by uniform backoff.
**Usage:** "The retry storm collapsed the downstream service; we added jitter to the backoff."
**Related:** backoff, thundering herd, circuit breaker, idempotency

### idempotency (safe retry)
**Meaning:** A property of an operation where repeating it has the same effect as doing it once. Essential for safe retry and circuit breaker design.
**Usage:** "The payment API is idempotent; we can safely retry the webhook delivery."
**Related:** retry, circuit breaker, exactly-once,幂等性

### exactly-once
**Meaning:** A delivery guarantee that each event or request is processed once and only once, even if retries occur. Hard to achieve in distributed systems.
**Usage:** "We use exactly-once semantics for the event stream so duplicate orders never reach the warehouse."
**Related:** idempotency, exactly-once, duplicate detection, ordering

### on-call (on-call engineer, SRE)
**Meaning:** The person responsible for responding to alerts and incidents, typically on a rotating schedule. On-call must have authority and context.
**Usage:** "The on-call escalated the incident to the team lead after thirty minutes without progress."
**Related:** incident, severity, paging, handoff

### handoff (shift handover)
**Meaning:** The structured transfer of on-call responsibilities and active incident context between shifts. Gaps in handoffs are a common source of delayed response.
**Usage:** "The handoff document includes the current SLI values, open action items and the last ping time."
**Related:** on-call, incident, context, shift change

### incident commander (IC)
**Meaning:** The person who leads the incident response, sets the agenda and ensures action items are tracked. Usually the on-call for P1 incidents.
**Usage:** "The incident commander opened the bridge and started the timer; thirty minutes in, we switched the IC."
**Related:** incident, severity, postmortem, action items

### action item
**Meaning:** A concrete, assigned task arising from a postmortem or incident review, intended to prevent recurrence. Action items must be measurable and owned.
**Usage:** "Three action items came from the postmortem: add circuit breaker, improve alert, update runbook."
**Related:** postmortem, retro, RCA, owner

### RCA (root cause analysis)
**Meaning:** The analysis that identifies the fundamental cause of an incident, distinct from contributing factors or symptoms. A good RCA is blameless and actionable.
**Usage:** "The RCA found that the timeout was too short for the new cache layer, not a network issue."
**Related:** postmortem, action item, incident, blameless

### SLO burn chart
**Meaning:** A graph showing error budget consumption over time, used to track whether a service is healthy, at risk or in crisis.
**Usage:** "The SLO burn chart shows we're at 80 percent consumption for the quarter."
**Related:** error budget, burn rate, SLO, SLA

### error budget policy
**Meaning:** Documented rules governing how the error budget can be spent, including release gating, experiment allowances and emergency spending.
**Usage:** "The policy says any release that burns more than 10 percent of the budget requires a review."
**Related:** error budget, burn rate, release gate, SLO

### reliability engineering (SRE)
**Meaning:** The discipline of applying software engineering principles to reliability problems, including automation, toil reduction and SLO-driven risk-taking.
**Usage:** "We've been investing in reliability engineering headcount and the error budget is more meaningful."
**Related:** SRE, toil, automation, SLO, incident

### SLO compliance
**Meaning:** A service is SLO-compliant when its measured SLI stays within the SLO target over the evaluation window. Non-compliance triggers alerts or process review.
**Usage:** "The service missed its SLO this month; the compliance review starts Monday."
**Related:** SLO, SLI, burn rate, compliance review

### toil (drudgery, manual work)
**Meaning:** Necessary but manual, repetitive operational work that adds no long-term value. SRE aims to reduce toil through automation.
**Usage:** "We automated the deployment pipeline and cut toil by 30 percent."
**Related:** SRE, automation, reliability engineering, efficiency

### availability (uptime)
**Meaning:** The fraction of time a service is operational and able to serve requests, usually expressed as a percentage. The most common SLI.
**Usage:** "Availability is 99.8 percent this month, against the 99.9 percent SLO."
**Related:** SLO, SLI, uptime, reliability

### uptime
**Meaning:** The total time a service is running and accepting traffic, often measured in "nines." 99.9 percent is three nines.
**Usage:** "Our uptime is 99.95 percent, the best in the company's history."
**Related:** availability, SLO, SLI, nines

### throttling (rate limiting)
**Meaning:** Capping the rate of requests a client may send, used to protect a downstream service from overload. Throttling should be observable and fair.
**Usage:** "The API gateway enforces per-key throttling at 1000 requests per minute."
**Related:** backpressure, saturation, DoS, rate limit

### degraded mode
**Meaning:** A operational state where non-essential features are disabled to preserve the critical path. An explicit choice under load or failure.
**Usage:** "The system entered degraded mode: analytics are off but checkout processes normally."
**Related:** graceful degradation, circuit breaker, fallback

### drop single requests
**Meaning:** Deliberately rejecting a small fraction of requests under overload, usually at the edge, to preserve overall service health. A form of load shedding.
**Usage:** "We drop one in a thousand requests when the queue exceeds 80 percent; the error rate stays flat."
**Related:** load shedding, backpressure, degraded mode, circuit breaker

### service level agreement
**Meaning:** A formal contract between a service provider and customer that defines expected service levels and remedies. SLOs are the internal target; SLIs are the measurement.
**Usage:** "The SLA promises 99.5 percent monthly uptime with service credits for missed targets."
**Related:** SLO, SLI, penalty, remediation
