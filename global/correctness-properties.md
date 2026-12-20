### invariant
**Meaning:** A condition that must hold at every observable moment, whatever sequence of operations ran before.
**Usage:** "The invariant is that the sum of all accounts never changes during a transfer."
**Related:** safety property, property-based testing, assert
**Plain:** A condition that must be true every time you look, no matter what actions came before.
**Simple:** However many deposits and withdrawals happen, your bank balance always equals deposits minus withdrawals.

### safety property
**Meaning:** A statement that something bad never happens. One finite run is enough to show a violation.
**Usage:** ""Two workers never hold the same job" is a safety property, so one bad trace disproves it."
**Related:** liveness property, invariant, model checking
**Plain:** A rule that something bad never happens. A single run where the bad thing happens is enough to prove the rule broken.
**Simple:** "The two traffic lights are never both green." One moment of double green proves the rule failed.

### liveness property
**Meaning:** A statement that something good eventually happens, such as every request getting an answer. Violations are runs that stall or loop forever.
**Usage:** "The queue is safe but has no liveness property, because a crashed worker keeps its job forever."
**Related:** safety property, deadlock freedom, starvation
**Plain:** A liveness property says a system will eventually do something good, like respond to a request. If it fails, the system might get stuck or loop endlessly.
**Simple:** You send a message to a friend, but they never reply. The system should eventually respond, but if it gets stuck, you wait forever.

### deadlock freedom
**Meaning:** The guarantee that the system can never reach a state in which every participant waits for another.
**Usage:** "We get deadlock freedom by taking locks in one global order."
**Related:** liveness property, deadlock, lock ordering, starvation
**Plain:** A guarantee that the system can never get stuck in a state where every participant is waiting for another one to move first.
**Simple:** At a four-way stop, a rule says the car on the right always goes, so four cars never wait forever.

### vacuously true
**Meaning:** True only because there was nothing to check, as in a statement about every element of an empty set. A test can pass this way without testing anything.
**Usage:** "The check was vacuously true because the filter matched no files."
**Related:** invariant, false negative, regression gate
**Plain:** Something counts as true only because there was nothing to check, like a claim about every item in an empty list. A test can pass this way while testing nothing.
**Simple:** "Every cookie in the jar is chocolate chip." The jar is empty, so it's technically true.

### regression gate (quality gate)
**Meaning:** An automatic check that blocks a merge or release when a measured value gets worse than a stored baseline by more than a set tolerance.
**Usage:** "The regression gate fails the pull request when p99 rises by more than 5 percent."
**Related:** regression, baseline, vacuously true
**Plain:** An automatic check that blocks a merge or release when a measured number gets worse than a saved reference value by more than an allowed margin.
**Simple:** A bakery scale rejects any loaf weighing noticeably less than the standard loaf, and it never reaches the shelf.

### clock synchronization (clock offset estimation)
**Meaning:** Estimating the offset and drift between machines' clocks from message round trips so events can be ordered or replayed on a shared timeline.
**Usage:** "The client's clock synchronization averages eight round trips and drops the slowest half."
**Related:** jitter buffer, tick rate, lag compensation
**Plain:** Working out how far apart different machines' clocks are, and how they drift, by timing messages sent back and forth. Events can then be placed in order on one shared timeline.
**Simple:** Two friends call each other, compare watch times, and figure one watch runs three minutes fast.

### A/B capture (paired capture)
**Meaning:** Recording the same scene, input and settings before and after a change, so the only difference is the change.
**Usage:** "Attach an A/B capture from the same camera path, not two random screenshots."
**Related:** visual regression testing, blind review, baseline
**Plain:** Recording the same scene, input and settings once before a change and once after, so the change is the only difference between the two recordings.
**Simple:** You photograph a room from the same spot and light, before and after painting, so only the wall color differs.

### blind review (blinded comparison)
**Meaning:** Judging results without knowing which version produced them, so expectation cannot influence the verdict.
**Usage:** "In blind review nobody could pick the expensive version, so we shipped the cheap one."
**Related:** A/B capture, playtesting, golden set
**Plain:** Judging results without knowing which version made them, so expectations cannot sway the verdict.
**Simple:** A taste test hands you two unlabeled cups of cola, and you pick a favorite without knowing the brands.

### loop invariant
**Meaning:** A condition that is true before a loop starts and remains true after every iteration. Together with the loop's exit condition it proves the loop computes the right result, and it guides writing correct loops.
**Usage:** "The loop invariant is that everything left of i is sorted; check it still holds after the swap."
**Related:** invariant, formal verification, precondition, assertion
**Plain:** A fact about a repeating step that stays true each time around. It helps prove the repetition gives the right answer.
**Simple:** Sorting a hand of cards one at a time: the cards already picked up are always kept in order.

### halting problem
**Meaning:** The proof by Alan Turing that no general algorithm can decide, for every program and input, whether that program eventually stops or runs forever. It sets hard limits on what static analysis and verification tools can guarantee.
**Usage:** "No linter can catch every infinite loop; that's the halting problem."
**Related:** undecidability, Turing machine, static analysis, infinite loop
**Plain:** A famous proof that no program can always correctly predict whether any other program will eventually finish or run forever.
**Simple:** No one can write a rulebook that predicts, for every possible board game, whether a match will ever end.
