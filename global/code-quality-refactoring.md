# Code Quality & Refactoring

Terms for technical debt, quality metrics and safe improvement.

### tech debt (technical debt, debt)
**Meaning:** The implied cost of additional rework created by choosing an easy now solution over a better approach that would take longer. Debt accrues interest in the form of slower development and higher bug rates.
**Usage:** "The fast path we cut last quarter is accumulating tech debt; we need to refactor it before adding the new feature."
**Related:** refactoring, smell, complexity, paydown
**Plain:** The future extra work created by choosing a quick fix now instead of a better approach that takes longer. Like interest, it slows later work and causes more bugs.
**Simple:** You stuff everything into a closet to tidy fast. Next week, finding your shoes takes ten minutes.

### technical debt registry (debt ledger, interest log)
**Meaning:** A catalog of known tech debt items, their estimated paydown cost, owner and priority. Used to make debt visible and track paydown progress.
**Usage:** "We added the monolithic logger to the debt registry; it's high interest and blocks onboarding."
**Related:** tech debt, paydown, ownership, catalog
**Plain:** A list of known shortcuts in the code that need fixing, with each one's estimated cost to fix, owner and priority. It makes the hidden problems visible and tracks progress.
**Simple:** A family fridge note lists home repairs: leaky tap (Dad, urgent), squeaky door (Sam, someday).

### debt paydown (refactor, cleanup)
**Meaning:** Intentional work to reduce tech debt, such as simplifying code, removing dead branches or restructuring modules. Paydown should be scheduled like feature work.
**Usage:** "Allocate 20 percent of the sprint to debt paydown; the team agreed on the top three items."
**Related:** tech debt, refactoring, sprint, improvement
**Plain:** Planned work to clean up past shortcuts, such as simplifying code, removing unused parts or reorganizing. It should be scheduled like any other work.
**Simple:** Every Sunday you spend an hour clearing one messy drawer, so the kitchen gets easier to use.

### code smell (smell, code rot)
**Meaning:** A surface indication that usually corresponds to a deeper design problem. Smells are not bugs but suggest a refactor may be needed.
**Usage:** "The long method flag is raised; let's split it into smaller functions."
**Related:** refactoring, complexity, maintainability, bug predictor
**Plain:** A visible sign in code that usually points to a deeper design problem. It is not a bug itself but suggests the code should be reorganized.
**Simple:** A recipe step runs three pages long. Nothing's wrong yet, but cooks keep losing their place.

### cyclomatic complexity (CC, complexity)
**Meaning:** A quantitative measure of the number of linearly independent paths through a function's control flow. Higher CC means more testing effort and higher risk.
**Usage:** "The function's CC is 42; we should break it down to lower the risk."
**Related:** maintainability, test effort, refactoring, complexity metric
**Plain:** A count of how many separate paths a piece of code can take through its decisions. A higher count means more testing is needed and more can go wrong.
**Simple:** A choose-your-own-adventure page with five choices, each branching again, needs many read-throughs to try every ending.

### maintainability (maintain, clean code)
**Meaning:** The ease with which a codebase can be modified to fix bugs, add features or improve design. Maintainability depends on style, structure and documentation.
**Usage:** "The module's maintainability score is 72 percent; the team has been improving it."
**Related:** cyclomatic complexity, technical debt, refactoring, quality
**Plain:** How easily code can be changed to fix bugs, add features or improve its design. It depends on writing style, organization and explanations.
**Simple:** A toolbox with labeled drawers lets anyone find the right screwdriver; a jumbled bucket slows every repair.

### refactoring (cleanup, improvement)
**Meaning:** Restructuring existing code without changing its external behaviour. Refactoring improves design, readability and maintainability.
**Usage:** "We're refactoring the payment handler to reduce cyclomatic complexity and add tests."
**Related:** tech debt, smell, CC reduction, improvement
**Plain:** Reorganizing existing code without changing what it does from the outside. The goal is a clearer design that is easier to read and change.
**Simple:** You rearrange your kitchen so plates sit near the dishwasher. Every meal tastes the same, but cleanup is faster.

### deprecation (deprecate, retire)
**Meaning:** The deliberate act of marking a feature, API or library as obsolete and planning its removal. Deprecation gives consumers time to migrate.
**Usage:** "The API endpoint is deprecated; clients have six months before it is removed."
**Related:** migration, retire, sunset, version
**Plain:** Officially marking a feature or tool as outdated and planning to remove it later. This gives the people who rely on it time to switch.
**Simple:** A bus stop gets a sign: "Closing in March, use the stop on Elm Street."

### migration (upgrade, move)
**Meaning:** The process of moving from one version, platform or implementation to another. Migration should preserve behaviour and ideally be backward-compatible.
**Usage:** "The migration from v1 to v2 required updating the data schema and client code."
**Related:** deprecation, version, backward-compatible, upgrade
**Plain:** Moving from one version, platform or way of doing things to another. It should keep behavior the same and ideally keep old things working during the move.
**Simple:** You move photos from an old phone to a new one, and every album opens exactly as before.

### smell detector (lint, static analyzer)
**Meaning:** A tool that flags potential code smells, style violations or bugs without running the program. Lints are the most common form.
**Usage:** "Run the linter before commit; it catches the unused-import smell."
**Related:** tool, static analysis, style, CI
**Plain:** A tool that reads code without running it and points out likely design problems, style breaks or bugs. Linters are the most common kind.
**Simple:** A spell-checker underlines a word you typed twice, before you ever send the email.

### lint (linting, static analysis)
**Meaning:** A program that analyses code for programmatic and stylistic errors. Lint rules can be configured, enabled or disabled per project.
**Usage:** "The CI step runs the linter; any new violation blocks the merge."
**Related:** smell detector, CI, style, violation
**Plain:** A program that reads code and flags mistakes and messy style. Each project can switch its rules on or off.
**Simple:** A grammar app marks your missing commas and run-on sentences; you can tell it to ignore British spellings.

### quality gate (gate, quality threshold)
**Meaning:** A CI check that must pass for a change to be merged, often based on coverage, complexity or lint rules. Quality gates prevent known bad patterns from entering the codebase.
**Usage:** "The quality gate fails because the new function has CC of 50."
**Related:** CI, gate, threshold, coverage
**Plain:** An automatic check that must pass before a change is added to the main code, often based on test amount, complexity or style rules. It keeps known bad patterns out.
**Simple:** A gym door won't open until your card scans green; an expired card simply stays outside.

### test coverage (coverage percentage)
**Meaning:** The proportion of code executed by the test suite, usually expressed as a percent. Coverage alone does not guarantee quality but is a leading indicator.
**Usage:** "Coverage dropped two percent after the refactor; we need to add tests for the new paths."
**Related:** coverage threshold, quality gate, assertion, test suite health
**Plain:** The share of the code that actually runs while the tests run, usually given as a percent. High coverage alone doesn't prove the code is good, but it is an early sign.
**Simple:** A fire drill walks through most hallways of a school, but one staircase was never used during the drill.

### legacy code (legacy, brownfield)
**Meaning:** Code that is still in production but no longer actively developed, often without tests or with poor documentation. Legacy code is a common source of tech debt.
**Usage:** "The legacy order parser has no tests; any change is risky."
**Related:** tech debt, test, refactoring, brownfield
**Plain:** Code still running for real users but no longer being actively worked on, often lacking tests or explanations. It is a common source of costly shortcuts.
**Simple:** An old office printer still runs payroll, but nobody remembers how its settings work, so everyone's afraid to touch it.

### brownfield (brownfield site, existing codebase)
**Meaning:** An existing codebase or system that is being extended or modified. Brownfield work contrasts with greenfield (new) projects.
**Usage:** "We're adding the new feature to the brownfield service; the existing architecture constrains the design."
**Related:** legacy, greenfield, greenfield project, system
**Plain:** Work on an existing codebase or system that is being extended or changed, as opposed to starting fresh. The existing parts limit the choices.
**Simple:** Adding a bathroom to an old house means working around the pipes and walls already there.

### greenfield (greenfield project, new codebase)
**Meaning:** A new project with no existing code or constraints. Greenfield work can choose the best stack and architecture from scratch.
**Usage:** "The new analytics service is a greenfield project; we can use the latest stack."
**Related:** brownfield, greenfield project, architecture, choice
**Plain:** A brand new project with no existing code or limits. The team can pick the tools and overall design from scratch.
**Simple:** Building a house on an empty field: you choose where every wall, window and pipe goes.

### pair programming (pair, mob programming)
**Meaning:** Two or more developers working together at one workstation, sharing ideas and reviewing code in real time. Often improves quality and knowledge spread.
**Usage:** "Pair programming on the bug hunt caught the race condition before it reached main."
**Related:** code review, knowledge sharing, quality, mob programming
**Plain:** Two or more developers work together at one computer, sharing ideas and checking the code as it is written. It often improves quality and spreads know-how.
**Simple:** One person drives while the other reads the map and spots the missed turn before it happens.

### semantic merge (intelligent merge)
**Meaning:** A merge that understands code structure (AST) rather than just text, reducing false conflicts and preserving intent.
**Usage:** "The semantic merge resolved the function rename without a conflict."
**Related:** merge, conflict, AST, three-way merge
**Plain:** Combining two sets of code changes by understanding the code's structure, not just its lines of text. This avoids fake clashes and keeps what each change meant.
**Simple:** Two people edit a recipe: one renames "sugar" to "honey", the other moves the step. The combined card has both, correctly.

### technical decision (TD, architectural decision)
**Meaning:** A documented choice about the design or implementation of a system, made to explain why a particular approach was taken. Decisions are often recorded in ADRs.
**Usage:** "The technical decision to use event sourcing was recorded in the ADR file."
**Related:** ADR, decision log, rationale, design
**Plain:** A written-down choice about how a system is designed or built, recorded to explain why that approach was taken. Such decisions are often kept in decision records.
**Simple:** A family notes in a binder: "Chose the gas oven because the electric one kept tripping the fuse."

### design decision (design choice, trade-off)
**Meaning:** A choice between two or more design approaches, usually involving trade-offs among cost, complexity, performance and maintainability.
**Usage:** "The design decision was to favor latency over strong consistency for this read path."
**Related:** trade-off, rationale, ADR, architectural decision
**Plain:** A choice between two or more ways of designing something, usually balancing cost, complexity, speed and how easy it is to change later.
**Simple:** Picking a bike: the light racer is faster, but the sturdy one is easier to fix. You pick sturdy.

### trade-off (compromise, design trade-off)
**Meaning:** A deliberate sacrifice of one quality attribute (e.g., performance) to gain another (e.g., simplicity or cost). Trade-offs should be explicit and documented.
**Usage:** "We accepted higher latency to keep the implementation simple; the trade-off is documented in the ADR."
**Related:** design decision, rationale, cost, complexity
**Plain:** Deliberately giving up some of one quality, such as speed, to gain another, such as simplicity or lower cost. Good teams state and write down these choices.
**Simple:** You take the slower bus instead of a taxi to save money, and note why in your trip plan.

### maintainability index (MI)
**Meaning:** A computed score that combines cyclomatic complexity, Halstead volume and lines of code to quantify overall maintainability. Higher is better.
**Usage:** "The maintainability index for the service is 65; we're trending upward with the refactor."
**Related:** cyclomatic complexity, Halstead, lines of code, score
**Plain:** A calculated score from how many paths code can take, how much it contains and how many lines it has. A higher score means the code is easier to change.
**Simple:** A report card blends several grades into one mark. A higher mark means the student is doing better overall.

### technical debt ratio (TDR)
**Meaning:** The ratio of the effort required to fix all tech debt to the total effort of the codebase. Used to prioritize paydown across the organization.
**Usage:** "The tech debt ratio is 15 percent; that's the amount of future sprint capacity allocated to paydown."
**Related:** tech debt, paydown, effort, ratio
**Plain:** The effort needed to fix all known shortcuts in the code, compared with the total effort that went into building it. It helps decide where cleanup matters most.
**Simple:** Your car needs 2 hours of repairs for every 10 hours you spent building it. That share says how worn it is.

### refactoring safe (safe refactor)
**Meaning:** A refactor that preserves external behaviour and is backed by a test suite that verifies the change. Safe refactoring minimizes regression risk.
**Usage:** "The refactoring is safe because the existing test suite passes on the new code."
**Related:** refactoring, test suite, regression, behaviour preservation
**Plain:** A code reorganization that keeps outside behavior the same and is backed by tests that confirm nothing changed. This lowers the chance of bringing back old bugs.
**Simple:** You rewire a lamp, then check every switch position still works exactly as before you started.

### test-driven refactoring
**Meaning:** Refactoring motivated and verified by a failing test written before the code, ensuring the behaviour is preserved after the change.
**Usage:** "We wrote the test first; the refactoring makes it pass, so the behaviour is unchanged."
**Related:** TDD, refactoring, test, behaviour preservation
**Plain:** Code is reorganized after writing a test first that the code should satisfy; the test then confirms the behavior is kept after the change.
**Simple:** Before rearranging the furniture, you write "door must open fully" on a note, then check it after every move.

### code rot (bit rot, software entropy)
**Meaning:** The gradual degradation of code quality over time as changes are made without corresponding refactoring. Code rot increases complexity and bug risk.
**Usage:** "The module has suffered from code rot; the last two contributors avoided it."
**Related:** tech debt, rot, entropy, degradation
**Plain:** Code slowly gets worse over time as changes pile up without anyone tidying it. This makes it more complicated and more likely to have bugs.
**Simple:** A garden left unweeded for months still grows tomatoes, but each week finding them gets harder.

### maintainability technical debt (MTD)
**Meaning:** Tech debt that specifically affects the ability to modify code safely and quickly, such as poor modularity, high coupling and low cohesion.
**Usage:** "The maintainability technical debt is why adding the new feature takes two weeks instead of two days."
**Related:** tech debt, modularity, coupling, cohesion
**Plain:** Shortcuts in code that specifically make it hard to change safely and quickly, such as tangled parts that depend too much on each other or pieces that mix unrelated jobs.
**Simple:** A necklace drawer where every chain is knotted to others: pulling out one drags three more.

### code comment (comment, doc comment, docstring)
**Meaning:** Text in source code that the compiler or interpreter ignores, used to explain intent, caveats or reasoning. Doc comments and docstrings follow a structured format that tools turn into API documentation.
**Usage:** "Don't comment what the loop does; comment why we skip the first row."
**Related:** documentation, naming convention, readability, maintainability
**Plain:** Notes written inside a program for people to read. The computer skips them; they explain why the code is the way it is.
**Simple:** Sticky notes on a recipe saying why you use less sugar than the original.

### DRY (don't repeat yourself)
**Meaning:** The principle that every piece of knowledge should have a single authoritative representation in a system. Duplicated logic drifts apart over time, though premature deduplication can couple unrelated code.
**Usage:** "The tax rule lives in three services now; let's make it DRY before it gets out of sync."
**Related:** refactoring, code smell, abstraction, maintainability
**Plain:** Write each rule or fact in one place only, so a change only needs to happen once.
**Simple:** Keeping one shared family calendar instead of four separate ones that never quite match.

### naming convention (camelCase, snake_case, PascalCase, kebab-case)
**Meaning:** An agreed set of rules for how identifiers are spelled and cased, such as camelCase for variables or PascalCase for types. Consistent naming makes code easier to read, search and review.
**Usage:** "The linter flags it because Python functions should be snake_case, not camelCase."
**Related:** lint, code review norms, readability, style guide
**Plain:** Agreed rules for how to write the names of things in code, such as joining words with capitals or underscores, so everyone writes them the same way.
**Simple:** Like a library agreeing all book labels start with the author's surname.

### boilerplate code (boilerplate)
**Meaning:** Repetitive, mostly fixed code that a language, framework or pattern requires in many places but that carries little unique logic, such as getters, setup and wiring. Generators, macros and language features exist largely to reduce it.
**Usage:** "Records removed all the boilerplate: no more hand-written equals, hashCode and getters."
**Related:** code generation, scaffolding, duplicate code (copy-paste programming), template
**Plain:** Standard chunks of code you must write again and again that do little but satisfy the rules of the tool.
**Simple:** The fixed small print at the bottom of every letter from a company, copied in each time.

### code style guide (coding conventions)
**Meaning:** A documented set of rules for how code in a project or language should look and be structured, covering naming, formatting, comments and preferred idioms. Linters and formatters enforce much of it automatically so reviews focus on substance.
**Usage:** "The style guide says no abbreviations in public names, so rename usrCnt."
**Related:** Linter, Formatter, idiomatic code, code review
**Plain:** An agreed rulebook for how code should be written and laid out, so it looks consistent no matter who wrote it.
**Simple:** A newspaper's style manual, so every article spells dates and names the same way.

### dead code
**Meaning:** Code that can never execute, or whose results are never used, such as unreachable branches, unused functions and leftover feature paths. It adds maintenance and reading cost, and compilers or linters can often detect and remove it.
**Usage:** "That legacy exporter is dead code; nothing has called it since the API change, so delete it."
**Related:** dead code elimination (DCE), code smell (smell, code rot), refactoring (cleanup, improvement), unused variable
**Plain:** Parts of a program that never run or whose results nobody uses. They only make the program harder to read and maintain.
**Simple:** Light switches in your house that aren't connected to any lamp.

### duplicate code (copy-paste programming)
**Meaning:** The same or nearly the same logic repeated in several places, usually by copying and pasting. Fixes and changes must then be made everywhere, and missed copies cause inconsistent bugs; extracting shared functions removes it.
**Usage:** "The validation is duplicated in three handlers; one got the fix and the other two didn't."
**Related:** DRY (don't repeat yourself), code smell (smell, code rot), refactoring (cleanup, improvement), boilerplate code (boilerplate)
**Plain:** The same piece of code copied into several places. When it needs fixing, every copy must be found and fixed.
**Simple:** Writing your address on ten forms by hand, then moving and having to correct all ten.

### god object (god class)
**Meaning:** An anti-pattern where one class or module knows too much or does too much, accumulating unrelated responsibilities and state that much of the system depends on. It becomes hard to test, change or understand.
**Usage:** "The AppManager is a god object: it handles auth, caching, rendering and billing."
**Related:** single responsibility principle (SRP), code smell (smell, code rot), cohesion (high cohesion, low cohesion), refactoring (cleanup, improvement)
**Plain:** One part of a program that tries to do almost everything, so the whole program leans on it and it becomes impossible to manage.
**Simple:** One employee who handles sales, payroll, IT and cleaning: when they're sick, everything stops.

### hardcoding (hard-coded value)
**Meaning:** Embedding values such as URLs, limits, paths or credentials directly in source code instead of reading them from configuration, parameters or data. Changing them then requires a code change and redeploy, and hardcoded secrets leak with the code.
**Usage:** "The API endpoint is hardcoded to staging; move it into an environment variable."
**Related:** configuration management, environment variable, magic number, hardcoded secrets
**Plain:** Writing a fixed value straight into a program's code, so changing it later means changing and reshipping the program itself.
**Simple:** A microwave that only ever heats for exactly two minutes because the time is built in, with no buttons.

### idiomatic code
**Meaning:** Code written in the way experienced users of a language or framework naturally expect, using its conventions, standard library and preferred constructs. It is easier for that community to read and maintain than technically correct but foreign-looking code.
**Usage:** "It works, but it's not idiomatic Python; use a list comprehension instead of that index loop."
**Related:** code style guide (coding conventions), readability, best practice, Linter
**Plain:** Code written the natural way for its programming language, the way fluent users of that language would write it.
**Simple:** Saying "it's raining cats and dogs" sounds natural in English; a word-for-word translation of another language's phrase sounds odd.

### KISS (keep it simple, stupid)
**Meaning:** A design principle favouring the simplest solution that meets the need over clever or elaborate ones. Simpler designs have fewer failure modes and are easier to understand, test and change.
**Usage:** "KISS: a cron job and a table are enough, we don't need an event-streaming platform for this."
**Related:** YAGNI (you aren't gonna need it), over-engineering, complexity, readability
**Plain:** Choose the simplest solution that does the job, because simple things break less and are easier to fix.
**Simple:** Using a paper clip to hold pages together instead of building a stapling machine.

### principle of least astonishment (POLA, principle of least surprise)
**Meaning:** The design rule that a function, API or interface should behave the way its users most likely expect from its name, context and conventions. Surprising behaviour causes misuse and bugs even when documented.
**Usage:** "A getter that writes to the database violates least astonishment; rename it or remove the side effect."
**Related:** API design, naming convention, side effect, usability
**Plain:** Things should work the way people expect them to, so nobody gets an unpleasant surprise.
**Simple:** A tap marked blue should give cold water; if it scalds you, the design failed.

### spaghetti code
**Meaning:** Code with tangled, unstructured control flow and dependencies, such as deep nesting, jumps, shared global state and functions calling each other unpredictably, so it is very hard to follow or change safely.
**Usage:** "The import script is spaghetti code; every fix there breaks something three functions away."
**Related:** code smell (smell, code rot), technical debt (tech debt), refactoring (cleanup, improvement), god object (god class)
**Plain:** Messy program code whose paths twist and tangle so much that it is very hard to follow or safely change.
**Simple:** A drawer of tangled cables where pulling one moves five others.

### YAGNI (you aren't gonna need it)
**Meaning:** The principle from Extreme Programming of not building functionality, configurability or abstraction until there is a concrete need for it. Speculative features cost effort now and complexity later, and are often never used.
**Usage:** "YAGNI on the plugin system; we have exactly one exporter and no plans for a second."
**Related:** KISS (keep it simple, stupid), over-engineering, premature optimization, extreme programming (XP)
**Plain:** Don't build things just in case you might need them someday. Build them when you actually need them.
**Simple:** Don't buy a ten-seat dinner table because you might host big parties someday.

### Law of Demeter (principle of least knowledge)
**Meaning:** The guideline that a method should only call methods of its own object, its parameters, objects it creates and its direct components, not reach through them to strangers. Long chains like a.getB().getC().do() signal coupling to internal structure.
**Usage:** "order.getCustomer().getAddress().getZip() breaks the Law of Demeter; give Order a shippingZip method."
**Related:** coupling (tight coupling, loose coupling), encapsulation, code smell (smell, code rot)
**Plain:** A piece of code should only deal with its close neighbours, not reach deep into other parts' insides.
**Simple:** You pay the cashier, you don't reach into their wallet to make change yourself.

### overengineering (gold plating)
**Meaning:** Building something more complex or flexible than its real needs justify, such as a plugin system for one plugin. The cost comes back with every later change.
**Usage:** "Three services for a contact form is overengineering."
**Related:** YAGNI, KISS, second-system effect, premature optimization
**Plain:** Making something far more complicated than it has to be.
**Simple:** Building a crane to hang up a picture.

### no-code and low-code (visual development)
**Meaning:** Building software mainly by configuring visual blocks, with low-code allowing custom code where blocks end. It is quick for forms and internal tools, while testing, version control and leaving the platform tend to be harder.
**Usage:** "Do the intake form in a no-code tool, but keep the pricing logic in the backend."
**Related:** vendor lock-in, vibe coding, CMS, proof of concept
**Plain:** Making apps by clicking parts together instead of writing programs.
**Simple:** Building with toy bricks: fast, as long as the shape you want exists as a brick.

### cognitive complexity
**Meaning:** A code metric that estimates how hard code is for a person to follow, adding penalties for nesting and broken flow. Unlike cyclomatic complexity, a flat switch counts little and deeply nested ifs count a lot.
**Usage:** "Cognitive complexity is 38 because of the nesting, return early and it halves."
**Related:** cyclomatic complexity, guard clause, maintainability, lint
**Plain:** A score for how hard a piece of code is to understand.
**Simple:** A sentence with five brackets inside brackets: short, but you read it three times.

### Boy Scout rule (leave it cleaner)
**Meaning:** The habit of leaving code a little better than you found it whenever you touch it. Keep the cleanup small and separate from the behavior change, or the review becomes confusing.
**Usage:** "Boy Scout rule: rename that variable while you're in there, but in its own commit."
**Related:** refactoring, tech debt, code smell, code review
**Plain:** Tidying up a little each time you work on something.
**Simple:** Taking one extra piece of litter with you on every walk.

### shotgun surgery
**Meaning:** A code smell in which one change forces many small edits in many places. It means that knowledge belonging together has been scattered.
**Usage:** "Adding a currency touches 14 files, that's shotgun surgery."
**Related:** code smell, cohesion, single source of truth, god object
**Plain:** When one small change means fixing many different places.
**Simple:** Changing your phone number and having to tell forty people one by one.

### primitive obsession
**Meaning:** A code smell in which plain strings and numbers stand for concepts with their own rules, such as money, email addresses or IDs. Small dedicated types prevent mix-ups and keep the validation in one place.
**Usage:** "Passing user ID and order ID as two strings is primitive obsession, someone swapped them."
**Related:** code smell, DDD, input validation, primitive type
**Plain:** Using plain text and numbers where a proper type would prevent mistakes.
**Simple:** Jars with no labels: salt and sugar look the same until dinner.
