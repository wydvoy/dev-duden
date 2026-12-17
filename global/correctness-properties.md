### invariant
**Meaning:** A condition that must hold at every observable moment, whatever sequence of operations ran before.
**Usage:** "The invariant is that the sum of all accounts never changes during a transfer."
**Related:** safety property, property-based testing, assert

### safety property
**Meaning:** A statement that something bad never happens. One finite run is enough to show a violation.
**Usage:** ""Two workers never hold the same job" is a safety property, so one bad trace disproves it."
**Related:** liveness property, invariant, model checking

### liveness property
**Meaning:** A statement that something good eventually happens, such as every request getting an answer. Violations are runs that stall or loop forever.
**Usage:** "The queue is safe but has no liveness property, because a crashed worker keeps its job forever."
**Related:** safety property, deadlock freedom, starvation

### deadlock freedom
**Meaning:** The guarantee that the system can never reach a state in which every participant waits for another.
**Usage:** "We get deadlock freedom by taking locks in one global order."
**Related:** liveness property, deadlock, lock ordering, starvation

### vacuously true
**Meaning:** True only because there was nothing to check, as in a statement about every element of an empty set. A test can pass this way without testing anything.
**Usage:** "The check was vacuously true because the filter matched no files."
**Related:** invariant, false negative, regression gate

### regression gate (quality gate)
**Meaning:** An automatic check that blocks a merge or release when a measured value gets worse than a stored baseline by more than a set tolerance.
**Usage:** "The regression gate fails the pull request when p99 rises by more than 5 percent."
**Related:** regression, baseline, vacuously true

### clock synchronization (clock offset estimation)
**Meaning:** Estimating the offset and drift between machines' clocks from message round trips so events can be ordered or replayed on a shared timeline.
**Usage:** "The client's clock synchronization averages eight round trips and drops the slowest half."
**Related:** jitter buffer, tick rate, lag compensation

### A/B capture (paired capture)
**Meaning:** Recording the same scene, input and settings before and after a change, so the only difference is the change.
**Usage:** "Attach an A/B capture from the same camera path, not two random screenshots."
**Related:** visual regression testing, blind review, baseline

### blind review (blinded comparison)
**Meaning:** Judging results without knowing which version produced them, so expectation cannot influence the verdict.
**Usage:** "In blind review nobody could pick the expensive version, so we shipped the cheap one."
**Related:** A/B capture, playtesting, golden set
