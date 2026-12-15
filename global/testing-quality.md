# Testing & Quality

Terms for test design, verification strategy and measuring how much a suite is worth.

### unit test
**Meaning:** A test that exercises one function or class in isolation, with collaborators replaced by doubles. Fast, deterministic and free to run on every save.
**Usage:** "The parser has unit tests for every escape sequence; the file reading is mocked."
**Related:** integration test, test double, isolation, test pyramid

### integration test (e2e test)
**Meaning:** A test that exercises several real components together, at minimum from a public interface through real persistence. End-to-end tests add the network, a browser or the deployed binary.
**Usage:** "The integration test starts the database in a container and hits the real endpoint."
**Related:** end-to-end test, test fixture, test pyramid, smoke test

### system test (black-box test)
**Meaning:** A test of a complete deployed artifact against its specification, with no access to internals. It validates the product, not the code structure.
**Usage:** "The system test drives the released installer on a clean machine."
**Related:** end-to-end test, acceptance test, contract

### contract test
**Meaning:** A test that verifies a consumer's assumptions about a provider's interface, usually against a recorded or shared schema. Catches breaking changes without running the whole system.
**Usage:** "The consumer contract test fails because the response field was renamed."
**Related:** consumer-driven contract, schema, integration test, mock

### test double (mock, stub, fake, spy)
**Meaning:** A stand-in for a real dependency in a test. A stub returns canned values, a mock verifies calls, a fake is a working simplified implementation, a spy records calls to pass through.
**Usage:** "Use a fake clock so the retry schedule can be tested in milliseconds."
**Related:** unit test, mock, isolation, dependency injection

### test fixture
**Meaning:** The known state and data a test starts from, such as a seeded database or a sample file. Shared, mutated fixtures are a leading cause of order-dependent tests.
**Usage:** "Each test builds its own fixture so they can run in any order."
**Related:** test isolation, seed data, factory

### test isolation
**Meaning:** Ensuring a test's result does not depend on other tests, execution order or shared external state. Usually achieved by fresh state per test or by transactional rollback.
**Usage:** "The suite only fails in parallel: some test is leaking a modified global."
**Related:** flaky test, test fixture, cleanup, idempotent test

### test pyramid
**Meaning:** A heuristic suggesting many fast unit tests, fewer integration tests and very few end-to-end tests. It is about cost and speed of feedback, not a law.
**Usage:** "We're inverted: 200 end-to-end tests and almost no unit tests, so the suite takes an hour."
**Related:** test trophy, unit test, integration test, feedback loop

### test trophy
**Meaning:** An alternative model that emphasizes integration tests and a smaller share of unit and end-to-end tests. Better suited to frontends and CRUD services.
**Usage:** "For the UI layer we follow the test trophy: most tests render the component with its real store."
**Related:** test pyramid, integration test, component test

### assertion
**Meaning:** The check inside a test that compares actual to expected and fails the test with a diff. One clear assertion per behaviour keeps failure messages meaningful.
**Usage:** "The assertion compares the whole document; a field-level assertion hides what changed."
**Related:** matcher, test case, snapshot

### matcher
**Meaning:** A predicate used in an assertion for partial or structural comparison, such as "contains" or "matches shape". Prefer over exact equality where irrelevant values change.
**Usage:** "Use a matcher on the ID, don't hard-code the generated timestamp."
**Related:** assertion, snapshot, golden file

### snapshot test (golden file, approval test)
**Meaning:** A test that compares output against a stored reference produced by a previous run. Powerful for structured output, dangerous when the reference is blindly updated.
**Usage:** "The snapshot changed in the diff; check it's the change we intended before updating."
**Related:** golden file, assertion, brittleness, diff review

### property-based testing
**Meaning:** Generating many random inputs and asserting an invariant that must hold for all of them. Failures are shrunk to a minimal counterexample.
**Usage:** "The property test asserts decode(encode(x)) equals x for any input, including invalid bytes."
**Related:** fuzzing, shrinking, invariant, generative testing

### shrinking
**Meaning:** Automatically reducing a failing generated input to the smallest case that still fails. It turns a random failure into a usable reproducer.
**Usage:** "The framework shrunk the failing case to a one-byte input."
**Related:** property-based testing, minimal reproducer, fuzzing

### fuzzing (fuzz testing)
**Meaning:** Feeding random or mutated input to a program to find crashes, hangs and invariant violations. Coverage-guided fuzzers evolve inputs toward unexplored code.
**Usage:** "A week of fuzzing on the parser found three out-of-bounds reads."
**Related:** coverage-guided, corpus, sanitizer, crash signature

### corpus
**Meaning:** The seed inputs a fuzzer mutates and keeps, growing as new inputs discover new coverage. Persisting the corpus makes fuzzing cumulative rather than restarting daily.
**Usage:** "Add the crashing file to the corpus so the fuzzer keeps exercising that path."
**Related:** fuzzing, coverage, regression

### mutation testing
**Meaning:** Deliberately introducing small faults into source and checking the suite catches each one. Measures the strength of assertions rather than lines executed.
**Usage:** "Mutation testing says the suite kills 60 percent of mutants: our assertions are too weak."
**Related:** mutant, coverage, assertion, survived mutant

### mutant (killed, survived)
**Meaning:** One generated fault in mutation testing. A mutant is killed when a test fails on it, survived when the suite still passes.
**Usage:** "The survived mutant flips this comparison and no test notices."
**Related:** mutation testing, assertion, coverage

### coverage (line, branch, path)
**Meaning:** The proportion of code executed by the suite, measured at line or branch granularity. High coverage with weak assertions proves only that code ran.
**Usage:** "Branch coverage dropped three percent because the new error path has no test."
**Related:** mutation testing, assertion, uncovered path, threshold

### coverage threshold (quality gate)
**Meaning:** A minimum coverage or quality value a change must meet to merge. Useful as a ratchet against regressions, harmful when it rewards meaningless tests.
**Usage:** "The gate fails under 80 percent on changed lines, not on the whole repository."
**Related:** coverage, quality gate, ratchet

### differential testing
**Meaning:** Running two implementations of the same specification on identical inputs and comparing results. A fast route to finding semantic bugs, including in new optimizations.
**Usage:** "Run the new code path against the old one on ten thousand random inputs as a differential test."
**Related:** oracle, property-based testing, shadow mode

### oracle
**Meaning:** The authority that decides whether a test outcome is correct, such as a reference implementation, a specification or a golden output. Without a trustworthy oracle a test proves nothing.
**Usage:** "The old version is the oracle for this optimization; the outputs must match byte for byte."
**Related:** differential testing, assertion, golden file

### smoke test
**Meaning:** A shallow check that the system starts and the main path works. Its job is a quick signal after a build, not depth.
**Usage:** "The post-deploy smoke test only logs in and fetches one page, and it catches most broken builds."
**Related:** sanity check, tracer bullet, canary

### sanity check
**Meaning:** A quick manual or automated check that a specific thing is not obviously broken before deeper investigation.
**Usage:** "Sanity check first: is the config file even present on the new host?"
**Related:** smoke test, verification, baseline

### regression
**Meaning:** A behaviour that used to work and now does not, caused by a recent change. Every regression should leave a test behind.
**Usage:** "The search endpoint returns fewer results: that's a regression from yesterday's pagination work."
**Related:** regression test, bisection, baseline

### baseline
**Meaning:** A measured reference state used to detect change, in tests, performance or snapshots. Without a recorded baseline, "it feels slower" is not evidence.
**Usage:** "Commit the baseline timing before touching the loop, then compare after."
**Related:** benchmark, regression, acceptance criteria

### acceptance criteria
**Meaning:** The concrete conditions that define a feature as done and correct. They should be checkable statements, not aspirations.
**Usage:** "The acceptance criteria say p99 under 300 ms and no new alerts during a deploy."
**Related:** test case, definition of done, requirement

### test case design (equivalence partitioning, boundary values)
**Meaning:** Choosing a small set of representative inputs, including the edges where off-by-one errors live. Test the boundaries, not every point between them.
**Usage:** "Add boundary values at zero, one and the maximum length."
**Related:** boundary value, edge case, oracle

### formal verification (model checking)
**Meaning:** Proving properties of a design exhaustively by exploring all reachable states, usually on a simplified model. Finds concurrency bugs that no test samples.
**Usage:** "Model checking found a state where both nodes believe they are leader."
**Related:** invariant, property-based testing, specification, exhaustive search

### specification
**Meaning:** The written statement of required behaviour that tests and implementation both refer to. Ambiguous specifications produce conflicting "correct" implementations.
**Usage:** "The spec says the field is optional until the order ships; the code treats it as required."
**Related:** acceptance criteria, contract, oracle

### railroad diagram
**Meaning:** A visual grammar chart showing the valid forms a sequence can take. Useful to explain a parser's accepted language to non-implementers.
**Usage:** "The spec has a railroad diagram for the query syntax so clients can see what's allowed."
**Related:** grammar, regular expression, specification

### test-driven development (TDD, red-green-refactor)
**Meaning:** Writing a failing test before the implementation, then making it pass and cleaning up. Its main benefit is a precise design conversation with the code.
**Usage:** "Do it test first: write the failing test, then the smallest code that passes."
**Related:** regression test, refactor, unit test

### non-deterministic test (order dependency)
**Meaning:** A test whose result changes with execution order, timing or shared state. Typical causes are reused identifiers, uncleaned files and parallel mutation.
**Usage:** "It passes alone and fails in the suite, so the test has an order dependency."
**Related:** test isolation, flaky test, seed

### test data management
**Meaning:** Producing and refreshing realistic data for tests without leaking personal or production data into test environments.
**Usage:** "Use anonymised production-shaped data, not a hand-written row with an obvious name."
**Related:** seed data, anonymisation, fixture

### production validation (progressive delivery validation)
**Meaning:** Verifying a change against real traffic, using metrics and traces rather than tests. The only verification that reflects the real system.
**Usage:** "Unit tests pass; the real proof is the error rate staying flat while the flag ramps."
**Related:** canary, feature flag, SLO, observability

### A/B test (split test)
**Meaning:** Comparing two versions against a measurable metric with random assignment to decide which to keep. Requires a pre-declared metric and enough traffic for a decision.
**Usage:** "The A/B test is significant on conversion and flat on latency."
**Related:** experiment, control group, statistical significance, feature flag

### control group
**Meaning:** The baseline population in an experiment that receives the current behaviour. Without it, seasonality and other changes get attributed to your feature.
**Usage:** "Five percent stayed in the control group; without that we couldn't separate the release from the season."
**Related:** A/B test, treatment, statistical significance

### statistical significance
**Meaning:** The probability that an observed difference is not due to chance, given an assumed noise model. Significance is not relevance; a tiny effect can be significant at scale.
**Usage:** "It's significant but only 0.3 percent better: not worth the added code path."
**Related:** confidence interval, power, A/B test

### confidence interval
**Meaning:** A range of plausible values for a measured effect at a stated confidence. More informative than a single number because it shows precision.
**Usage:** "The interval for the speedup spans 5 to 30 percent: the sample is too small to promise anything."
**Related:** statistical significance, variance, benchmark

### control group
**Meaning:** The baseline population in an experiment that receives the current behaviour. Without it, seasonality and other changes get attributed to your feature.
**Usage:** "Five percent stayed in the control group; without that we couldn't separate the release from the season."
**Related:** A/B test, treatment, statistical significance

### statistical significance
**Meaning:** The probability that an observed difference is not due to chance, given an assumed noise model. Significance is not relevance; a tiny effect can be significant at scale.
**Usage:** "It's significant but only 0.3 percent better: not worth the added code path."
**Related:** confidence interval, power, A/B test

### confidence interval
**Meaning:** A range of plausible values for a measured effect at a stated confidence. More informative than a single number because it shows precision.
**Usage:** "The interval for the speedup spans 5 to 30 percent: the sample is too small to promise anything."
**Related:** statistical significance, variance, benchmark

### smoke vs. happy path
**Meaning:** The happy path is the main success flow; the term names what most tests cover and what most defects hide outside of. Error handling is the usual blind spot.
**Usage:** "Every test covers the happy path; nothing tests what happens when the second call fails."
**Related:** error path, edge case, coverage

### edge case
**Meaning:** An input or condition at the extreme of the valid range, where behaviour commonly diverges from the normal path.
**Usage:** "Empty list, single item and one million items are the edge cases to cover."
**Related:** boundary value, happy path, fuzz input

### error path (unhappy path)
**Meaning:** The code that runs when something fails: retries, rollbacks, fallbacks and error messages. Rarely exercised, frequently fragile.
**Usage:** "Fault injection is the only way we test the error path; nobody writes tests for the rollback."
**Related:** fault injection, coverage, retry

### test fixture factory
**Meaning:** A helper that builds valid domain objects with sensible defaults so tests state only the fields that matter. Makes the intent of a test obvious.
**Usage:** "Use the user factory with one overridden field instead of constructing the whole object."
**Related:** test fixture, test data, readability

### test suite health (suite time)
**Meaning:** How fast and reliable the whole suite is as a signal. A slow or flaky suite gets bypassed, and bypassed gates protect nothing.
**Usage:** "Suite time is up to 22 minutes, so people are pushing without running it."
**Related:** flaky test, test quarantine, feedback loop, parallelism

### test parallelism (sharding)
**Meaning:** Running test files or shards concurrently to reduce wall time. Demands isolation and a way to re-run a single shard on failure.
**Usage:** "Shard the suite across eight runners; one flaky shard costs everybody a re-run."
**Related:** test isolation, suite time, CI cache

### TAP (Test Anything Protocol)
**Meaning:** A simple line-based text format for reporting test results, historically used by test harnesses. Its simplicity made it easy for any runner to emit results the same way.
**Usage:** "The harness emits TAP, so the CI job can parse failures without a custom parser."
**Related:** JUnit XML, test reporter, harness

### JUnit XML
**Meaning:** The de facto XML report format consumed by CI systems to display test results. Nearly every framework can emit it.
**Usage:** "Publish the JUnit XML so the pipeline shows which tests failed instead of a log blob."
**Related:** test reporter, TAP, CI

### test harness
**Meaning:** The surrounding infrastructure that starts the environment, feeds cases and collects results for a test run.
**Usage:** "The harness reuses one database per worker and resets tables between cases."
**Related:** test fixture, test runner, CI

### test runner
**Meaning:** The program that discovers, schedules and reports tests. Configuration lives here: filters, parallelism, retries and reporters.
**Usage:** "Run a single file through the runner with a name filter."
**Related:** test harness, retry, reporter

### rerun-failures (retry on failure)
**Meaning:** Automatically repeating failed tests to hide flakiness. Convenient, but it hides the bug you most need to see; always log the retried failures.
**Usage:** "Retry is fine for the gate, but report the first-attempt results so we can see flakiness."
**Related:** flaky test, test quarantine, gate

### formal verification (model checking)
**Meaning:** Proving properties of a design exhaustively by exploring all reachable states, usually on a simplified model. Finds concurrency bugs that no test samples.
**Usage:** "Model checking found a state where both nodes believe they are leader."
**Related:** invariant, property-based testing, specification, exhaustive search

### railroad diagram
**Meaning:** A visual grammar chart showing the valid forms a sequence can take. Useful to explain a parser's accepted language to non-implementers.
**Usage:** "The spec has a railroad diagram for the query syntax so clients can see what's allowed."
**Related:** grammar, regular expression, specification

### test-driven development (TDD, red-green-refactor)
**Meaning:** Writing a failing test before the implementation, then making it pass and cleaning up. Its main benefit is a precise design conversation with the code.
**Usage:** "Do it test first: write the failing test, then the smallest code that passes."
**Related:** regression test, refactor, unit test

### non-deterministic test (order dependency)
**Meaning:** A test whose result changes with execution order, timing or shared state. Typical causes are reused identifiers, uncleaned files and parallel mutation.
**Usage:** "It passes alone and fails in the suite, so the test has an order dependency."
**Related:** test isolation, flaky test, seed

### test data management
**Meaning:** Producing and refreshing realistic data for tests without leaking personal or production data into test environments.
**Usage:** "Use anonymised production-shaped data, not a hand-written row with an obvious name."
**Related:** seed data, anonymisation, fixture

### production validation (progressive delivery validation)
**Meaning:** Verifying a change against real traffic, using metrics and traces rather than tests. The only verification that reflects the real system.
**Usage:** "Unit tests pass; the real proof is the error rate staying flat while the flag ramps."
**Related:** canary, feature flag, SLO, observability

### formal verification (model checking)
**Meaning:** Proving properties of a design exhaustively by exploring all reachable states, usually on a simplified model. Finds concurrency bugs that no test samples.
**Usage:** "Model checking found a state where both nodes believe they are leader."
**Related:** invariant, property-based testing, specification, exhaustive search

### railroad diagram
**Meaning:** A visual grammar chart showing the valid forms a sequence can take. Useful to explain a parser's accepted language to non-implementers.
**Usage:** "The spec has a railroad diagram for the query syntax so clients can see what's allowed."
**Related:** grammar, regular expression, specification

### test-driven development (TDD, red-green-refactor)
**Meaning:** Writing a failing test before the implementation, then making it pass and cleaning up. Its main benefit is a precise design conversation with the code.
**Usage:** "Do it test first: write the failing test, then the smallest code that passes."
**Related:** regression test, refactor, unit test

### non-deterministic test (order dependency)
**Meaning:** A test whose result changes with execution order, timing or shared state. Typical causes are reused identifiers, uncleaned files and parallel mutation.
**Usage:** "It passes alone and fails in the suite, so the test has an order dependency."
**Related:** test isolation, flaky test, seed

### test data management
**Meaning:** Producing and refreshing realistic data for tests without leaking personal or production data into test environments.
**Usage:** "Use anonymised production-shaped data, not a hand-written row with an obvious name."
**Related:** seed data, anonymisation, fixture

### production validation (progressive delivery validation)
**Meaning:** Verifying a change against real traffic, using metrics and traces rather than tests. The only verification that reflects the real system.
**Usage:** "Unit tests pass; the real proof is the error rate staying flat while the flag ramps."
**Related:** canary, feature flag, SLO, observability

### A/B test (split test)
**Meaning:** Comparing two versions against a measurable metric with random assignment to decide which to keep. Requires a pre-declared metric and enough traffic for a decision.
**Usage:** "The A/B test is significant on conversion and flat on latency."
**Related:** experiment, control group, statistical significance, feature flag

### control group
**Meaning:** The baseline population in an experiment that receives the current behaviour. Without it, seasonality and other changes get attributed to your feature.
**Usage:** "Five percent stayed in the control group; without that we couldn't separate the release from the season."
**Related:** A/B test, treatment, statistical significance

### statistical significance
**Meaning:** The probability that an observed difference is not due to chance, given an assumed noise model. Significance is not relevance; a tiny effect can be significant at scale.
**Usage:** "It's significant but only 0.3 percent better: not worth the added code path."
**Related:** confidence interval, power, A/B test

### confidence interval
**Meaning:** A range of plausible values for a measured effect at a stated confidence. More informative than a single number because it shows precision.
**Usage:** "The interval for the speedup spans 5 to 30 percent: the sample is too small to promise anything."
**Related:** statistical significance, variance, benchmark

### test-driven development (TDD, red-green-refactor)
**Meaning:** Writing a failing test before the implementation, then making it pass and cleaning up. Its main benefit is a precise design conversation with the code.
**Usage:** "Do it test first: write the failing test, then the smallest code that passes."
**Related:** regression test, refactor, unit test

### non-deterministic test (order dependency)
**Meaning:** A test whose result changes with execution order, timing or shared state. Typical causes are reused identifiers, uncleaned files and parallel mutation.
**Usage:** "It passes alone and fails in the suite, so the test has an order dependency."
**Related:** test isolation, flaky test, seed

### test data management
**Meaning:** Producing and refreshing realistic data for tests without leaking personal or production data into test environments.
**Usage:** "Use anonymised production-shaped data, not a hand-written row with an obvious name."
**Related:** seed data, anonymisation, fixture

### production validation (progressive delivery validation)
**Meaning:** Verifying a change against real traffic, using metrics and traces rather than tests. The only verification that reflects the real system.
**Usage:** "Unit tests pass; the real proof is the error rate staying flat while the flag ramps."
**Related:** canary, feature flag, SLO, observability

### railroad diagram
**Meaning:** A visual grammar chart showing the valid forms a sequence can take. Useful to explain a parser's accepted language to non-implementers.
**Usage:** "The spec has a railroad diagram for the query syntax so clients can see what's allowed."
**Related:** grammar, regular expression, specification

### formal verification (model checking)
**Meaning:** Proving properties of a design exhaustively by exploring all reachable states, usually on a simplified model. Finds concurrency bugs that no test samples.
**Usage:** "Model checking found a state where both nodes believe they are leader."
**Related:** invariant, property-based testing, specification, exhaustive search

### specification
**Meaning:** The written statement of required behaviour that tests and implementation both refer to. Ambiguous specifications produce conflicting "correct" implementations.
**Usage:** "The spec says the field is optional until the order ships; the code treats it as required."
**Related:** acceptance criteria, contract, oracle
