# Testing & Quality

Terms for test design, verification strategy and measuring how much a suite is worth.

### unit test
**Meaning:** A test that exercises one function or class in isolation, with collaborators replaced by doubles. Fast, deterministic and free to run on every save.
**Usage:** "The parser has unit tests for every escape sequence; the file reading is mocked."
**Related:** integration test, test double, isolation, test pyramid
**Plain:** A unit test checks one small piece of code on its own, with the parts it talks to swapped for simple stand-ins. Such tests are fast, give the same result every time and can run constantly.
**Simple:** Before building the bike, you test just the bell by itself: ring it, and check it dings.

### integration test
**Meaning:** A test that exercises several real components together, such as a service and its database, to check that they fit. It is broader than a unit test but, unlike an end-to-end test, does not run the whole system the way a user would.
**Usage:** "The integration test starts the database in a container and hits the real endpoint."
**Related:** end-to-end test, test fixture, test pyramid, smoke test
**Plain:** A test that checks whether several real parts work together, such as a program and its database. It covers more than a test of one part, but less than a test of the whole product.
**Simple:** You check that the coffee machine's pump and heater work together, before trying the whole machine.

### system test (black-box test)
**Meaning:** A test of a complete deployed artifact against its specification, with no access to internals. It validates the product, not the code structure.
**Usage:** "The system test drives the released installer on a clean machine."
**Related:** end-to-end test, acceptance test, contract
**Plain:** A system test checks a complete, installed product against its written requirements, without looking inside it. It confirms the product works, not how the code is organized.
**Simple:** A buyer tests a new washing machine at home: load clothes, press start, check they come out clean, never opening the panel.

### contract test
**Meaning:** A test that verifies a consumer's assumptions about a provider's interface, usually against a recorded or shared schema. Catches breaking changes without running the whole system.
**Usage:** "The consumer contract test fails because the response field was renamed."
**Related:** consumer-driven contract, schema, integration test, mock
**Plain:** A contract test checks that a program's expectations about another service's interface still match, usually by comparing against a recorded or shared description. It catches breaking changes without running everything together.
**Simple:** Your phone charger expects a certain plug shape. A quick check shows the new phone's port changed, before you rely on it.

### test double (mock, stub, fake, spy)
**Meaning:** A stand-in for a real dependency in a test. A stub returns canned values, a mock verifies calls, a fake is a working simplified implementation, a spy records calls to pass through.
**Usage:** "Use a fake clock so the retry schedule can be tested in milliseconds."
**Related:** unit test, mock, isolation, dependency injection
**Plain:** A test double stands in for a real part during a test. A stub gives preset answers, a mock checks it was called correctly, a fake is a simplified working version and a spy records calls.
**Simple:** A movie uses a stunt dummy instead of the real actor for the cliff fall.

### test fixture
**Meaning:** The known state and data a test starts from, such as a seeded database or a sample file. Shared, mutated fixtures are a leading cause of order-dependent tests.
**Usage:** "Each test builds its own fixture so they can run in any order."
**Related:** test isolation, seed data, factory
**Plain:** A test fixture is the known starting setup and data a test begins with, like a prepared database or sample file. When tests share and change the same setup, their results can depend on run order.
**Simple:** Before each chess puzzle, the board is set up exactly the same way so everyone starts fairly.

### test isolation
**Meaning:** Ensuring a test's result does not depend on other tests, execution order or shared external state. Usually achieved by fresh state per test or by transactional rollback.
**Usage:** "The suite only fails in parallel: some test is leaking a modified global."
**Related:** flaky test, test fixture, cleanup, idempotent test
**Plain:** Each test's result must not depend on other tests, the order they run in or shared outside state. This is usually done by giving every test a fresh start or undoing its changes afterwards.
**Simple:** Each cook gets a clean kitchen; nobody inherits the last person's spilled flour.

### test pyramid
**Meaning:** A heuristic suggesting many fast unit tests, fewer integration tests and very few end-to-end tests. It is about cost and speed of feedback, not a law.
**Usage:** "We're inverted: 200 end-to-end tests and almost no unit tests, so the suite takes an hour."
**Related:** test trophy, unit test, integration test, feedback loop
**Plain:** The test pyramid is a rule of thumb: write many fast tests of small pieces, fewer tests of combined parts and very few full end-to-end tests. It's about cost and speed, not a strict law.
**Simple:** A restaurant tastes every sauce, checks a few full plates, and does only one complete dinner rehearsal before opening.

### test trophy
**Meaning:** An alternative model that emphasizes integration tests and a smaller share of unit and end-to-end tests. Better suited to frontends and CRUD services.
**Usage:** "For the UI layer we follow the test trophy: most tests render the component with its real store."
**Related:** test pyramid, integration test, component test
**Plain:** The test trophy is another approach that puts most effort into tests of parts working together, with fewer tests of tiny pieces or whole-product runs. It suits screen-based apps and simple data services.
**Simple:** Instead of testing each Lego brick alone, you mostly test small built sections, like a working door on a house.

### assertion
**Meaning:** The check inside a test that compares actual to expected and fails the test with a diff. One clear assertion per behaviour keeps failure messages meaningful.
**Usage:** "The assertion compares the whole document; a field-level assertion hides what changed."
**Related:** matcher, test case, snapshot
**Plain:** An assertion is the check inside a test that compares the actual result with the expected one and fails, showing the difference, if they don't match. One clear check per behaviour keeps failures easy to read.
**Simple:** A recipe test says the cake should weigh one kilo; the scale shows 800 grams, so the test fails.

### matcher
**Meaning:** A predicate used in an assertion for partial or structural comparison, such as "contains" or "matches shape". Prefer over exact equality where irrelevant values change.
**Usage:** "Use a matcher on the ID, don't hard-code the generated timestamp."
**Related:** assertion, snapshot, golden file
**Plain:** A matcher is a flexible rule used in a test check, like 'contains' or 'has this shape', instead of demanding an exact match. It's useful when some values change every run and don't matter.
**Simple:** Checking a party list, you only confirm Sam's name is on it, not the exact order of everyone else.

### snapshot test (golden file, approval test)
**Meaning:** A test that compares output against a stored reference produced by a previous run. Powerful for structured output, dangerous when the reference is blindly updated.
**Usage:** "The snapshot changed in the diff; check it's the change we intended before updating."
**Related:** golden file, assertion, brittleness, diff review
**Plain:** A snapshot test compares new output with a saved copy from an earlier run. It's powerful for structured output, but risky if people replace the saved copy without checking what changed.
**Simple:** You compare today's printed poster with yesterday's approved one; a logo moved, so you check whether that was intended.

### property-based testing
**Meaning:** Generating many random inputs and asserting an invariant that must hold for all of them. Failures are shrunk to a minimal counterexample.
**Usage:** "The property test asserts decode(encode(x)) equals x for any input, including invalid bytes."
**Related:** fuzzing, shrinking, invariant, generative testing
**Plain:** The computer creates many random inputs and checks that a rule which must always be true holds for each. When one fails, it's simplified to the smallest example that still breaks.
**Simple:** Shuffle a deck a thousand ways and check the deck always still has fifty-two cards.

### shrinking
**Meaning:** Automatically reducing a failing generated input to the smallest case that still fails. It turns a random failure into a usable reproducer.
**Usage:** "The framework shrunk the failing case to a one-byte input."
**Related:** property-based testing, minimal reproducer, fuzzing
**Plain:** When a randomly generated input makes a test fail, the tool keeps cutting it down to the smallest version that still fails. This turns a random failure into a simple example someone can reproduce.
**Simple:** A long recipe ruins the cake. You remove steps one at a time until only 'add salt instead of sugar' still ruins it.

### fuzzing (fuzz testing)
**Meaning:** Feeding random or mutated input to a program to find crashes, hangs and invariant violations. Coverage-guided fuzzers evolve inputs toward unexplored code.
**Usage:** "A week of fuzzing on the parser found three out-of-bounds reads."
**Related:** coverage-guided, corpus, sanitizer, crash signature
**Plain:** Fuzzing feeds random or slightly altered input into a program to find crashes, freezes and broken rules. Smarter fuzzers adjust their inputs to reach parts of the code not yet tried.
**Simple:** A toddler mashes random buttons on a TV remote, and eventually the TV freezes on a weird menu.

### corpus
**Meaning:** The seed inputs a fuzzer mutates and keeps, growing as new inputs discover new coverage. Persisting the corpus makes fuzzing cumulative rather than restarting daily.
**Usage:** "Add the crashing file to the corpus so the fuzzer keeps exercising that path."
**Related:** fuzzing, coverage, regression
**Plain:** A corpus is the collection of starting inputs a fuzzer changes and keeps, growing whenever a new input reaches new code. Saving it means each fuzzing run builds on the last instead of starting over.
**Simple:** A puzzle fan keeps a box of the trickiest puzzles so far and starts each session from them instead of from scratch.

### mutation testing
**Meaning:** Deliberately introducing small faults into source and checking the suite catches each one. Measures the strength of assertions rather than lines executed.
**Usage:** "Mutation testing says the suite kills 60 percent of mutants: our assertions are too weak."
**Related:** mutant, coverage, assertion, survived mutant
**Plain:** Mutation testing deliberately puts small mistakes into the code and checks whether the tests catch each one. It measures how strong the tests' checks are, not just how much code they run.
**Simple:** A teacher sneaks a few wrong answers into the answer key to see if the grader spots them.

### mutant (killed, survived)
**Meaning:** One generated fault in mutation testing. A mutant is killed when a test fails on it, survived when the suite still passes.
**Usage:** "The survived mutant flips this comparison and no test notices."
**Related:** mutation testing, assertion, coverage
**Plain:** A mutant is one small deliberate mistake added during mutation testing. It's 'killed' when a test fails because of it, and 'survived' when all tests still pass.
**Simple:** A chef swaps salt for sugar in one dish. A taster notices, so it's caught; if nobody notices, the swap slipped through.

### coverage (line, branch, path)
**Meaning:** The proportion of code executed by the suite, measured at line or branch granularity. High coverage with weak assertions proves only that code ran.
**Usage:** "Branch coverage dropped three percent because the new error path has no test."
**Related:** mutation testing, assertion, uncovered path, threshold
**Plain:** Coverage measures how much of the code the tests actually run, counted by lines or by decision branches. High coverage with weak checks only proves the code ran, not that it was correct.
**Simple:** A tour visits every room in the house, but nobody checks if the lights work in each one.

### coverage threshold (quality gate)
**Meaning:** A minimum coverage or quality value a change must meet to merge. Useful as a ratchet against regressions, harmful when it rewards meaningless tests.
**Usage:** "The gate fails under 80 percent on changed lines, not on the whole repository."
**Related:** coverage, quality gate, ratchet
**Plain:** A rule requires a change to meet a minimum coverage or quality level before merging. It can stop things getting worse, but can backfire if it encourages pointless tests just to hit the number.
**Simple:** A school needs every essay to be at least 500 words, so a student pads theirs with filler to pass.

### differential testing
**Meaning:** Running two implementations of the same specification on identical inputs and comparing results. A fast route to finding semantic bugs, including in new optimizations.
**Usage:** "Run the new code path against the old one on ten thousand random inputs as a differential test."
**Related:** oracle, property-based testing, shadow mode
**Plain:** Two separate versions built from the same specification get the same inputs, and their results are compared. Any difference points to a bug, including in new speed improvements.
**Simple:** Two calculators get the same sums; whenever their answers differ, one of them has a mistake.

### oracle
**Meaning:** The authority that decides whether a test outcome is correct, such as a reference implementation, a specification or a golden output. Without a trustworthy oracle a test proves nothing.
**Usage:** "The old version is the oracle for this optimization; the outputs must match byte for byte."
**Related:** differential testing, assertion, golden file
**Plain:** An oracle is whatever decides if a test result is correct, such as a trusted older version, a specification or a saved expected output. Without a trustworthy one, a test proves nothing.
**Simple:** Checking your math homework, the answer key at the back of the book decides whether each answer is right.

### smoke test (build verification test)
**Meaning:** A shallow check that the system starts and the main path works. Its job is a quick signal after a build, not depth.
**Usage:** "The post-deploy smoke test only logs in and fetches one page, and it catches most broken builds."
**Related:** sanity check, tracer bullet, canary
**Plain:** A smoke test is a quick, shallow check that the system starts and the main path works. It gives a fast signal after building, not a deep examination.
**Simple:** After fixing the car, the mechanic turns the key, sees it start and drives around the block.

### sanity check
**Meaning:** A quick manual or automated check that a specific thing is not obviously broken before deeper investigation.
**Usage:** "Sanity check first: is the config file even present on the new host?"
**Related:** smoke test, verification, baseline
**Plain:** A sanity check is a quick look, by hand or automatic, that one specific thing isn't obviously broken before digging deeper.
**Simple:** The lamp won't light. Before taking it apart, you check whether it's plugged in.

### regression
**Meaning:** A behaviour that used to work and now does not, caused by a recent change. Every regression should leave a test behind. A performance regression makes speed or resource use worse than the baseline.
**Usage:** "The search endpoint returns fewer results: that's a regression from yesterday's pagination work."
**Related:** regression test, bisection, baseline
**Plain:** A regression is something that used to work but broke after a recent change. Each one should get a test to stop it returning; a performance regression makes things slower or more resource-hungry than before.
**Simple:** After a phone update, the flashlight button that always worked does nothing.

### baseline
**Meaning:** A measured reference state used to detect change, in tests, performance or snapshots. Without a recorded baseline, "it feels slower" is not evidence. Workload and configuration must stay the same for both measurements.
**Usage:** "Commit the baseline timing before touching the loop, then compare after."
**Related:** benchmark, regression, acceptance criteria
**Plain:** A baseline is a measured starting point you compare against to spot changes in tests, speed or output. Both measurements must use the same workload and settings, or the comparison means nothing.
**Simple:** You weigh yourself before starting a diet, on the same scale each morning, so later weigh-ins actually show change.

### acceptance criteria
**Meaning:** The concrete conditions that define a feature as done and correct. They should be checkable statements, not aspirations.
**Usage:** "The acceptance criteria say p99 under 300 ms and no new alerts during a deploy."
**Related:** test case, definition of done, requirement
**Plain:** Acceptance criteria are the specific conditions that mark a feature as finished and working correctly. They should be statements someone can check, not vague hopes.
**Simple:** The deal for painting the fence: both sides painted, no drips, done by Sunday. All three checked, job done.

### test case design (equivalence partitioning, boundary values)
**Meaning:** Choosing a small set of representative inputs, including the edges where off-by-one errors live. Test the boundaries, not every point between them.
**Usage:** "Add boundary values at zero, one and the maximum length."
**Related:** boundary value, edge case, oracle
**Plain:** Testers pick a small set of inputs that represent groups of similar cases, especially the edges where counting-by-one mistakes happen. They test the boundaries rather than every value in between.
**Simple:** A ride says riders must be 120 cm or taller. You test a 119 cm kid and a 120 cm kid, not everyone.

### formal verification (model checking)
**Meaning:** Proving properties of a design exhaustively by exploring all reachable states, usually on a simplified model. Finds concurrency bugs that no test samples.
**Usage:** "Model checking found a state where both nodes believe they are leader."
**Related:** invariant, property-based testing, specification, exhaustive search
**Plain:** Formal verification proves a design always behaves correctly by checking every state it can possibly reach, usually on a simplified model. It finds timing bugs between parallel parts that tests can miss.
**Simple:** Instead of playing tic-tac-toe a few times, you list every possible game and confirm none ends with two winners.

### specification
**Meaning:** The written statement of required behaviour that tests and implementation both refer to. Ambiguous specifications produce conflicting "correct" implementations.
**Usage:** "The spec says the field is optional until the order ships; the code treats it as required."
**Related:** acceptance criteria, contract, oracle
**Plain:** A specification is the written description of required behaviour that both the tests and the code follow. If it's unclear, different people can build different 'correct' versions.
**Simple:** Two bakers read 'a small cake' in the order; one bakes a cupcake, the other a whole round cake.

### railroad diagram
**Meaning:** A visual grammar chart showing the valid forms a sequence can take. Useful to explain a parser's accepted language to non-implementers.
**Usage:** "The spec has a railroad diagram for the query syntax so clients can see what's allowed."
**Related:** grammar, regular expression, specification
**Plain:** A railroad diagram is a picture of the allowed ways to write something, drawn as tracks you can follow. It explains what input a program accepts to people who didn't build it.
**Simple:** For a username, follow the tracks: start, then letters, maybe a number, then finish. Any route along the tracks is an allowed username.

### test-driven development (TDD, red-green-refactor)
**Meaning:** Writing a failing test before the implementation, then making it pass and cleaning up. Its main benefit is a precise design conversation with the code.
**Usage:** "Do it test first: write the failing test, then the smallest code that passes."
**Related:** regression test, refactor, unit test
**Plain:** Developers first write a test that fails, then write just enough code to pass it, then tidy up. The main benefit is thinking precisely about what the code should do before writing it.
**Simple:** Before building a birdhouse, you write 'a bird must fit through the door', check it fails, then cut the hole.

### non-deterministic test (order dependency)
**Meaning:** A test whose result changes with execution order, timing or shared state. Typical causes are reused identifiers, uncleaned files and parallel mutation.
**Usage:** "It passes alone and fails in the suite, so the test has an order dependency."
**Related:** test isolation, flaky test, seed
**Plain:** A non-deterministic test gives different results depending on run order, timing or shared state. Common causes are reused names, leftover files and tests changing the same things at once.
**Simple:** A game level is easy if you play it first, but impossible if the level before left a door locked.

### test data management
**Meaning:** Producing and refreshing realistic data for tests without leaking personal or production data into test environments.
**Usage:** "Use anonymised production-shaped data, not a hand-written row with an obvious name."
**Related:** seed data, anonymisation, fixture
**Plain:** Teams create and refresh realistic data for testing without copying personal or real customer data into test environments.
**Simple:** A pharmacy training class practises with made-up patient cards that look real, never actual customers' records.

### production validation (progressive delivery validation)
**Meaning:** Verifying a change against real traffic, using metrics and traces rather than tests. The only verification that reflects the real system.
**Usage:** "Unit tests pass; the real proof is the error rate staying flat while the flag ramps."
**Related:** canary, feature flag, SLO, observability
**Plain:** A change is checked against real user traffic using live measurements and traces, not tests. It's the only check that reflects how the real system behaves.
**Simple:** A restaurant adds a new dish for some diners and watches whether plates come back empty or full.

### A/B test (split test)
**Meaning:** Comparing two versions against a measurable metric with random assignment to decide which to keep. Requires a pre-declared metric and enough traffic for a decision.
**Usage:** "The A/B test is significant on conversion and flat on latency."
**Related:** experiment, control group, statistical significance, feature flag
**Plain:** An A/B test randomly shows people one of two versions and compares them on a chosen measurement to decide which to keep. The measurement must be decided beforehand, with enough visitors for a clear answer.
**Simple:** Half the shop's visitors see a red Buy button, half see green; whichever gets more purchases stays.

### control group
**Meaning:** The baseline population in an experiment that receives the current behaviour. Without it, seasonality and other changes get attributed to your feature.
**Usage:** "Five percent stayed in the control group; without that we couldn't separate the release from the season."
**Related:** A/B test, treatment, statistical significance
**Plain:** A control group is the people in an experiment who keep the current version. Without them, changes caused by season or other updates could be wrongly credited to the new feature.
**Simple:** In a plant experiment, some pots get the new fertilizer and some get plain water, so you can tell what the fertilizer did.

### statistical significance
**Meaning:** The probability that an observed difference is not due to chance, given an assumed noise model. Significance is not relevance; a tiny effect can be significant at scale.
**Usage:** "It's significant but only 0.3 percent better: not worth the added code path."
**Related:** confidence interval, power, A/B test
**Plain:** Statistical significance tells whether a measured difference is unlikely to be just random noise, based on assumptions about that noise. A significant result can still be too small to matter.
**Simple:** A huge test shows a new button gets slightly more taps, far too steady to be luck, yet the gain is too small to matter.

### confidence interval
**Meaning:** A range of plausible values for a measured effect at a stated confidence. More informative than a single number because it shows precision.
**Usage:** "The interval for the speedup spans 5 to 30 percent: the sample is too small to promise anything."
**Related:** statistical significance, variance, benchmark
**Plain:** A confidence interval is a range of likely values for a measured effect, stated at a chosen confidence level. It's more informative than one number because its width shows how precise the measurement is.
**Simple:** A weather app says tomorrow will be 18 to 24 degrees instead of just 21, so you know how unsure it is.

### smoke vs. happy path
**Meaning:** The happy path is the main success flow; the term names what most tests cover and what most defects hide outside of. Error handling is the usual blind spot.
**Usage:** "Every test covers the happy path; nothing tests what happens when the second call fails."
**Related:** error path, edge case, coverage
**Plain:** The happy path is the main flow where everything succeeds; most tests cover it, while many bugs hide outside it. Error handling is the part most often left untested.
**Simple:** You test the vending machine only with exact change and never try a bent coin, which is when it jams.

### edge case
**Meaning:** An input or condition at the extreme of the valid range, where behaviour commonly diverges from the normal path.
**Usage:** "Empty list, single item and one million items are the edge cases to cover."
**Related:** boundary value, happy path, fuzz input
**Plain:** An edge case is an input or situation at the very limit of what's allowed, where a program often behaves differently from normal.
**Simple:** A party game works for four players, but with zero players or a hundred, the score sheet breaks.

### error path (unhappy path)
**Meaning:** The code that runs when something fails: retries, rollbacks, fallbacks and error messages. Rarely exercised, frequently fragile.
**Usage:** "Fault injection is the only way we test the error path; nobody writes tests for the rollback."
**Related:** fault injection, coverage, retry
**Plain:** The error path is the code that runs when something fails, like retries, undoing changes, backup options and error messages. It rarely runs, so it often breaks.
**Simple:** A car's spare tire sits unused for years; on the day of a flat, it turns out to be flat too.

### test fixture factory
**Meaning:** A helper that builds valid domain objects with sensible defaults so tests state only the fields that matter. Makes the intent of a test obvious.
**Usage:** "Use the user factory with one overridden field instead of constructing the whole object."
**Related:** test fixture, test data, readability
**Plain:** A test fixture factory is a helper that builds valid sample objects with sensible default values. Tests then set only the fields that matter, making their purpose clear.
**Simple:** A pizza shop's default order is cheese pizza, medium; to test extra olives, you just add olives instead of describing the whole pizza.

### test suite health (suite time)
**Meaning:** How fast and reliable the whole suite is as a signal. A slow or flaky suite gets bypassed, and bypassed gates protect nothing.
**Usage:** "Suite time is up to 22 minutes, so people are pushing without running it."
**Related:** flaky test, test quarantine, feedback loop, parallelism
**Plain:** Suite health is how fast and reliable the whole set of tests is as a warning signal. If it's slow or randomly fails, people skip it, and skipped checks protect nothing.
**Simple:** A smoke alarm that beeps falsely every day gets its battery pulled, and then it can't warn anyone.

### test parallelism (sharding)
**Meaning:** Running test files or shards concurrently to reduce wall time. Demands isolation and a way to re-run a single shard on failure.
**Usage:** "Shard the suite across eight runners; one flaky shard costs everybody a re-run."
**Related:** test isolation, suite time, CI cache
**Plain:** Test files or groups are run at the same time instead of one after another, so the whole set finishes sooner. This needs tests that don't interfere with each other and a way to rerun one failed group.
**Simple:** Eight checkout lanes open at once so shoppers finish faster; if one lane's scanner breaks, only that line restarts.

### TAP (Test Anything Protocol)
**Meaning:** A simple line-based text format for reporting test results, historically used by test harnesses. Its simplicity made it easy for any runner to emit results the same way.
**Usage:** "The harness emits TAP, so the CI job can parse failures without a custom parser."
**Related:** JUnit XML, test reporter, harness
**Plain:** TAP is a simple text format for reporting test results line by line, long used by testing tools. Because it's so simple, any test tool can report results the same way.
**Simple:** Every student writes results the same way, 'Question 1: right, Question 2: wrong', so any teacher can read them instantly.

### JUnit XML
**Meaning:** The de facto XML report format consumed by CI systems to display test results. Nearly every framework can emit it.
**Usage:** "Publish the JUnit XML so the pipeline shows which tests failed instead of a log blob."
**Related:** test reporter, TAP, CI
**Plain:** JUnit XML is a widely used file format for test results that automated build tools read to show which tests passed or failed. Nearly every testing tool can produce it.
**Simple:** Every shop uses the same receipt layout, so your budgeting app can read any receipt you scan.

### test harness
**Meaning:** The surrounding infrastructure that starts the environment, feeds cases and collects results for a test run.
**Usage:** "The harness reuses one database per worker and resets tables between cases."
**Related:** test fixture, test runner, CI
**Plain:** A test harness is everything around the tests that sets up the environment, feeds in test cases and gathers the results for a test run.
**Simple:** A wind tunnel holds the model plane, blows the air and records the readings, so engineers can test it.

### test runner
**Meaning:** The program that discovers, schedules and reports tests. Configuration lives here: filters, parallelism, retries and reporters.
**Usage:** "Run a single file through the runner with a name filter."
**Related:** test harness, retry, reporter
**Plain:** A test runner is the program that finds tests, decides when to run them and reports results. Settings like which tests to run, how many at once, retries and report style live here.
**Simple:** A race official lines up the runners, fires the start, times each one and posts the results board.

### rerun-failures (retry on failure)
**Meaning:** Automatically repeating failed tests to hide flakiness. Convenient, but it hides the bug you most need to see; always log the retried failures.
**Usage:** "Retry is fine for the gate, but report the first-attempt results so we can see flakiness."
**Related:** flaky test, test quarantine, gate
**Plain:** Failed tests are automatically run again so that randomly flaky failures don't block work. It's convenient but hides real bugs, so the failures that were retried should always be recorded.
**Simple:** A game lets you retry a level after falling, but a note keeps count of every fall so you know which jump is broken.

### QA (quality assurance)
**Meaning:** The practices, processes and role that make sure software meets its quality bar, including test planning, manual and automated testing, release sign-off and process improvement. In many teams QA also names the people doing this work.
**Usage:** "QA found a regression in checkout, so the release is blocked until it's fixed."
**Related:** testing, regression test, test case design, release gate
**Plain:** QA (quality assurance) is the work of checking that software works properly and meets agreed standards before people use it.
**Simple:** Like a factory inspector checking every batch of toys before they leave for the shops.

### setup and teardown (before/after hooks, beforeEach/afterEach)
**Meaning:** Code a test framework runs before and after each test or suite to create the needed state, such as fixtures, temp files or database rows, and then clean it up. It keeps tests isolated and repeatable.
**Usage:** "Truncate the tables in teardown, otherwise the next test sees leftover rows."
**Related:** test fixture, test isolation, unit test, test runner
**Plain:** Steps run automatically before each test to get things ready, and after each test to tidy up.
**Simple:** Laying out a board game before each round and packing the pieces away afterward.

### arrange-act-assert (AAA)
**Meaning:** A common structure for unit tests in three parts: arrange sets up objects and inputs, act calls the behaviour under test once, and assert checks the outcome. It keeps tests short, readable and focused on one behaviour.
**Usage:** "Split the test into arrange-act-assert blocks; right now the asserts are mixed into the setup."
**Related:** unit test, behavior-driven development (BDD, Given-When-Then), test fixture, assertion
**Plain:** A simple pattern for writing tests: set things up, do the one action being tested, then check the result.
**Simple:** Testing a toaster: put bread in, press the lever, then check if the toast came out brown.

### behavior-driven development (BDD, Given-When-Then)
**Meaning:** A development practice where behaviour is specified as concrete scenarios in a shared, readable format, typically Given (context), When (action), Then (outcome), which business and engineers agree on and which often run as automated acceptance tests.
**Usage:** "Write the BDD scenario first: given an expired card, when the user checks out, then payment is declined."
**Related:** test-driven development (TDD, red-green-refactor), acceptance criteria, arrange-act-assert (AAA), acceptance test
**Plain:** Describing how software should behave through simple example stories that both business people and developers understand, then checking the software against them.
**Simple:** "Given it's raining, when I go out, then I take an umbrella": a rule anyone can read and check.

### user acceptance testing (UAT)
**Meaning:** The final testing phase where end users or business stakeholders verify that the software meets their requirements in realistic scenarios before it is accepted for release. It checks fitness for purpose rather than technical correctness.
**Usage:** "The release is blocked until finance signs off UAT on the new invoicing flow."
**Related:** acceptance criteria, staging environment, end-to-end test (E2E test), manual testing
**Plain:** The last check before launch, where the people who will actually use the software try it and confirm it does what they need.
**Simple:** Test-driving a car before you agree to buy it.

### manual testing
**Meaning:** Testing performed by a person interacting with the software directly rather than by automated scripts, either following written test cases or exploring freely. It finds usability problems and unexpected issues automation misses, but is slow to repeat.
**Usage:** "Automation covers the API; we still do manual testing of the onboarding flow on real phones before each release."
**Related:** exploratory testing (ad hoc testing), test automation, user acceptance testing (UAT), regression testing
**Plain:** Testing done by a person using the software by hand to look for problems, instead of by an automatic program.
**Simple:** Tasting the soup yourself, instead of relying only on the thermometer.

### parameterized test (data-driven test, table-driven test)
**Meaning:** A test written once and run against many input and expected-output cases supplied as a list, table or data source. Each case reports separately, so adding coverage means adding a row, not copying a test.
**Usage:** "Make it a table-driven test with one row per edge case instead of twelve near-identical functions."
**Related:** unit test, test fixture, property-based testing, duplicate code (copy-paste programming)
**Plain:** One test written once, then automatically run many times with different example inputs and expected answers.
**Simple:** One checklist used to inspect every car in a lot, instead of writing a new checklist per car.

### testability
**Meaning:** How easily a piece of software can be tested: whether its behaviour can be triggered, isolated from dependencies and observed. Small units, injected dependencies and few hidden side effects make code more testable.
**Usage:** "Testability is terrible here; the function reads the clock and calls the network directly."
**Related:** dependency injection, seam (test seam), test double (mock, stub, fake, spy), unit test
**Plain:** How easy it is to check that software works, by trying its parts separately and seeing clearly what they do.
**Simple:** A car with an easy-to-reach dipstick is simple to check; one with a sealed engine isn't.

### UI test (GUI test)
**Meaning:** An automated test that drives an application through its user interface, clicking, typing and reading the screen like a user, to verify end-to-end behaviour. UI tests catch integration problems but are slower and more brittle than unit tests.
**Usage:** "The UI test failed because the button moved; use a test ID instead of the CSS path."
**Related:** end-to-end test (E2E test), Playwright, flaky test, test pyramid
**Plain:** An automatic test that uses the app's screens like a person would, pressing buttons and checking what appears.
**Simple:** A robot that sits at the cash machine, presses the buttons and checks the right money comes out.

### characterization test (golden master test)
**Meaning:** A test that records what existing, often legacy, code actually does today, whether correct or not, so you can refactor it and detect any unintended change in behaviour.
**Usage:** "Before touching the pricing module, add characterization tests that pin its current outputs."
**Related:** legacy code, refactoring (cleanup, improvement), snapshot testing, regression testing
**Plain:** A test that writes down how old software currently behaves, so any change during a cleanup gets noticed straight away.
**Simple:** Photographing a room before rearranging, so you can see exactly what moved.

### seam (test seam)
**Meaning:** A place in code where behaviour can be changed without editing that code, such as an injected interface, a constructor parameter or an overridable method. Seams let tests substitute fakes for real dependencies, especially in legacy code.
**Usage:** "There's no seam around the payment client; pass it in through the constructor so tests can fake it."
**Related:** dependency injection, test double (mock, stub, fake, spy), testability, legacy code
**Plain:** A spot in a program where you can swap one part for another, such as a fake for testing, without rewriting the code.
**Simple:** A lamp with a removable bulb: you can try a test bulb without rewiring the lamp.

### coverage gap (untested code)
**Meaning:** Code paths, branches or behaviours that no test exercises, typically revealed by coverage reports. Gaps in error handling and edge cases are where regressions most often slip through.
**Usage:** "Coverage shows a gap in the retry branch; none of our tests ever simulate a timeout."
**Related:** code coverage, test plan, regression testing, edge case
**Plain:** Parts of a program that no test ever checks, so mistakes there can go unnoticed.
**Simple:** A security guard's patrol route that never passes the back door.

### white-box testing (glass-box testing)
**Meaning:** Testing designed with knowledge of the code's internal structure, aiming to exercise specific paths, branches and conditions. It complements black-box testing, which checks behaviour through the external interface only.
**Usage:** "For the parser we did white-box testing to hit every branch of the escape handling."
**Related:** system test (black-box test), code coverage, unit test, branch coverage
**Plain:** Testing software by looking at how it is built inside and making sure each internal path gets tried.
**Simple:** A mechanic testing each engine part with the hood open, instead of just driving the car around the block.

### deterministic simulation testing (DST)
**Meaning:** Running a whole distributed system in one simulated environment with controlled time, network, disk and randomness. A single seed reproduces every failure exactly, which makes rare timing bugs debuggable.
**Usage:** "The seed from the nightly deterministic simulation testing run replays the lost write every time."
**Related:** fault injection, property-based testing, heisenbug, pseudo-random number generator
**Plain:** Testing a complex system inside a make-believe world that can be replayed exactly.
**Simple:** A flight simulator that can repeat the same storm, second by second.

### metamorphic testing
**Meaning:** Testing by checking how outputs should relate when the input changes, used when the correct output is unknown. For example, adding a filter must never return more search results.
**Usage:** "We can't know the right ranking, but metamorphic testing says word case must not change it."
**Related:** oracle, property-based testing, fuzzing, differential testing
**Plain:** Checking that related questions get answers that fit together.
**Simple:** You don't know the cake's weight, but half the cake must weigh less.

### pairwise testing (all-pairs testing)
**Meaning:** Choosing test cases so that every pair of parameter values occurs together at least once. It cuts huge combinations to a small set, based on the experience that many bugs need only one or two factors.
**Usage:** "Four browsers, five locales, three plans: pairwise testing needs about 20 runs instead of 60."
**Related:** test case design, build matrix, cross-browser testing, parameterized test
**Plain:** Testing every combination of two settings instead of every combination of all.
**Simple:** A dance class where everyone partners with everyone once, not every possible group.

### test impact analysis (TIA)
**Meaning:** Running only the tests that a change can affect, based on coverage data or the dependency graph. It speeds up feedback; a full run at intervals catches what the selection misses.
**Usage:** "Test impact analysis picked 40 of 9,000 tests, the full suite still runs at night."
**Related:** CI cache, test suite health, coverage, build matrix
**Plain:** Running only the checks that matter for what was changed.
**Simple:** After changing a light bulb you test that lamp, not every socket in the house.

### Testcontainers
**Meaning:** A set of libraries that start real services such as databases or message brokers in throwaway containers for tests. Tests run against the true software instead of a stand-in, but need a container runtime and take longer to start.
**Usage:** "Use Testcontainers with real PostgreSQL, the in-memory database accepts SQL that production rejects."
**Related:** integration test, test double, test isolation, container image
**Plain:** A tool that starts a real, temporary database or service just for a test.
**Simple:** Rehearsing with a rented piano instead of a drawing of one.

### end-to-end test (E2E test)
**Meaning:** An automated test that drives the whole application the way a user would, through the interface and real components, to check a complete flow such as signing up and paying. It is slower and more fragile than smaller tests.
**Usage:** "The unit tests pass, but the end-to-end test shows the checkout button does nothing."
**Related:** unit test, integration test, test automation, flaky test
**Plain:** A test that goes through the whole app from start to finish, like a real person clicking through it.
**Simple:** Not just checking each part of a bike, but riding it around the block.

### test case
**Meaning:** One defined check: the starting conditions, the input or steps, and the expected result. It passes if the actual result matches.
**Usage:** "Add a test case for an empty cart."
**Related:** test suite, assertion, edge case, test plan
**Plain:** A single thing to try, written down together with what should happen.
**Simple:** "Press the doorbell once. Expected: it rings once."

### load test (stress test)
**Meaning:** Sending a system simulated users or requests to see how it behaves. A load test uses expected traffic, while a stress test pushes beyond it to find the breaking point and see how it recovers.
**Usage:** "Run a load test before the sale so we know the database holds up."
**Related:** performance test, throughput, latency, capacity planning
**Plain:** Pretending lots of people use the system at once to see whether it copes.
**Simple:** Filling a new bridge with heavy trucks before opening it to the public.

### performance test
**Meaning:** A test that measures speed and resource use, such as response time, throughput or memory, under defined conditions and compares them with a target.
**Usage:** "The performance test says the search is twice as slow as last release."
**Related:** load test, benchmark, latency, profiling
**Plain:** A check of how fast something is and how much computer power it needs.
**Simple:** Timing a runner on the same track each month to see whether they've slowed down.

### test plan
**Meaning:** A document or outline stating what will be tested, how, in which environments, by whom and what must be true before release.
**Usage:** "Put the payment cases in the test plan and assign who checks which device."
**Related:** test case, test strategy, release, quality assurance
**Plain:** The written plan for how a product will be checked.
**Simple:** Before a trip, a list saying who checks the tires, who checks the passports, and when.

### exploratory testing
**Meaning:** Testing by freely using the product, learning as you go and following hunches, instead of following fixed scripts. It often finds problems nobody thought to write a test for.
**Usage:** "Spend an hour on exploratory testing and try to confuse the new form."
**Related:** manual testing, edge case, bug report, test case
**Plain:** A person plays around with the software on purpose, looking for things that go wrong.
**Simple:** Poking around a new flat: opening odd cupboards and running taps to see what's off.

### visual regression testing (screenshot diff)
**Meaning:** Automatically taking screenshots of pages or components and comparing them with approved images to catch unintended visual changes. Differences are reviewed and either fixed or accepted as the new baseline.
**Usage:** "The screenshot diff shows the footer moved, was that on purpose?"
**Related:** regression testing, end-to-end test, baseline, design system
**Plain:** The computer compares before and after pictures of the screens to spot anything that looks different.
**Simple:** A spot-the-difference puzzle solved automatically after every change.

### test automation
**Meaning:** Using code and tools to run tests and check results without manual work, usually on every change in a pipeline. It gives fast, repeatable feedback but only covers what was written.
**Usage:** "With test automation we find out in ten minutes, not the day before release."
**Related:** continuous integration, unit test, end-to-end test, regression testing
**Plain:** Programs that check other programs, so people don't have to repeat the same clicks.
**Simple:** A smoke detector checks the air all day, so nobody has to stand there sniffing.

### green and red build (broken build)
**Meaning:** A build is green when compilation and checks succeed and red when any of them fail. A red main branch blocks others, so fixing or reverting the cause comes first.
**Usage:** "The build is red since your merge, can you take a look?"
**Related:** continuous integration, pipeline, revert, test suite
**Plain:** Green means all automatic checks passed. Red means something is broken and needs attention.
**Simple:** A traffic light for the project: green carry on, red stop and fix.

### false positive vs false negative
**Meaning:** A false positive reports a problem that isn't there, such as a test failing on correct code. A false negative misses a real problem. Reducing one often increases the other.
**Usage:** "The scanner has so many false positives that people ignore it."
**Related:** flaky test, alert fatigue, accuracy, assertion
**Plain:** One is a false alarm. The other is silence when something really is wrong.
**Simple:** A smoke alarm that shrieks at toast versus one that sleeps through a real fire.

### skipped test (disabled test)
**Meaning:** A test marked so the test runner doesn't execute it, often because it is flaky or unfinished. The run still looks green, so skips should carry a reason and be followed up.
**Usage:** "That test has been skipped for half a year, fix it or delete it."
**Related:** flaky test, test suite, technical debt, green build
**Plain:** A check that has been switched off. It no longer protects anything and is easily forgotten.
**Simple:** Tape over a warning light on the dashboard: the car looks fine, and nobody knows.

### shift left
**Meaning:** Moving testing, security and quality checks earlier in development, into design, coding and pull requests instead of just before release, where problems are cheaper to fix.
**Usage:** "Shift left: let the scanner run on every pull request, not the week of launch."
**Related:** continuous integration, code review, static analysis, DevSecOps
**Plain:** Check for problems early instead of at the very end. "Left" refers to the start of a timeline.
**Simple:** Tasting the soup while cooking, not after it has been served.

### beta testing (closed beta, open beta)
**Meaning:** Letting real users try a nearly finished version to find bugs and gather feedback before the full release. A closed beta is limited to invited or selected people, while an open beta lets anyone join.
**Usage:** "Keep it a closed beta until the sync problems are sorted out."
**Related:** alpha, release candidate, user feedback, feature flag
**Plain:** People try an early version of a product and report what's wrong before everyone gets it.
**Simple:** A game maker lends an almost finished board game to a few families, who report which rules are confusing.

### security test (security scan)
**Meaning:** Checking software for weaknesses, often with automated scanners that examine source code, dependencies or a running application. Results need review, and a clean scan doesn't prove something is secure.
**Usage:** "The security scan flagged an outdated library in the image."
**Related:** static analysis, dependency scanning, penetration test, false positive
**Plain:** An automatic check for known security problems in a program.
**Simple:** A metal detector at a door: it catches many things quickly, but not everything.

### compatibility testing
**Meaning:** Checking that software works across the devices, operating systems, browsers and versions it is meant to support, including upgrades from older data or clients.
**Usage:** "Compatibility testing caught that the date picker breaks on older phones."
**Related:** cross-browser testing, backward compatibility, supported platforms, regression testing
**Plain:** Making sure the program works on different kinds of computers and phones, old and new.
**Simple:** Trying a phone charger in several cars before you promise it works in any of them.

### localization testing (pseudo-localization)
**Meaning:** Checking that a translated product displays and behaves correctly, including text length, dates, numbers and text direction. Pseudo-localization fills the interface with altered, longer fake text to expose hardcoded or clipped strings before translation.
**Usage:** "Pseudo-localization shows the button labels get cut off."
**Related:** localization, internationalization, UI testing, string resources
**Plain:** Testing that an app still looks and works right in other languages.
**Simple:** Before ordering signs in another language, you try extra-long dummy words to see whether they fit.
