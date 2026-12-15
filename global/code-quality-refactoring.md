# Code Quality & Refactoring

Terms for technical debt, quality metrics and safe improvement.

### tech debt (technical debt, debt)
**Meaning:** The implied cost of additional rework created by choosing an easy now solution over a better approach that would take longer. Debt accrues interest in the form of slower development and higher bug rates.
**Usage:** "The fast path we cut last quarter is accumulating tech debt; we need to refactor it before adding the new feature."
**Related:** refactoring, smell, complexity, paydown

### technical debt registry (debt ledger, interest log)
**Meaning:** A catalog of known tech debt items, their estimated paydown cost, owner and priority. Used to make debt visible and track paydown progress.
**Usage:** "We added the monolithic logger to the debt registry; it's high interest and blocks onboarding."
**Related:** tech debt, paydown, ownership, catalog

### debt paydown (refactor, cleanup)
**Meaning:** Intentional work to reduce tech debt, such as simplifying code, removing dead branches or restructuring modules. Paydown should be scheduled like feature work.
**Usage:** "Allocate 20 percent of the sprint to debt paydown; the team agreed on the top three items."
**Related:** tech debt, refactoring, sprint, improvement

### code smell (smell, code rot)
**Meaning:** A surface indication that usually corresponds to a deeper design problem. Smells are not bugs but suggest a refactor may be needed.
**Usage:** "The long method flag is raised; let's split it into smaller functions."
**Related:** refactoring, complexity, maintainability, bug predictor

### cyclomatic complexity (CC, complexity)
**Meaning:** A quantitative measure of the number of linearly independent paths through a function's control flow. Higher CC means more testing effort and higher risk.
**Usage:** "The function's CC is 42; we should break it down to lower the risk."
**Related:** maintainability, test effort, refactoring, complexity metric

### maintainability (maintain, clean code)
**Meaning:** The ease with which a codebase can be modified to fix bugs, add features or improve design. Maintainability depends on style, structure and documentation.
**Usage:** "The module's maintainability score is 72 percent; the team has been improving it."
**Related:** cyclomatic complexity, technical debt, refactoring, quality

### refactoring (cleanup, improvement)
**Meaning:** Restructuring existing code without changing its external behaviour. Refactoring improves design, readability and maintainability.
**Usage:** "We're refactoring the payment handler to reduce cyclomatic complexity and add tests."
**Related:** tech debt, smell, CC reduction, improvement

### deprecation (deprecate, retire)
**Meaning:** The deliberate act of marking a feature, API or library as obsolete and planning its removal. Deprecation gives consumers time to migrate.
**Usage:** "The API endpoint is deprecated; clients have six months before it is removed."
**Related:** migration, retire, sunset, version

### migration (upgrade, move)
**Meaning:** The process of moving from one version, platform or implementation to another. Migration should preserve behaviour and ideally be backward-compatible.
**Usage:** "The migration from v1 to v2 required updating the data schema and client code."
**Related:** deprecation, version, backward-compatible, upgrade

### smell detector (lint, static analyzer)
**Meaning:** A tool that flags potential code smells, style violations or bugs without running the program. Lints are the most common form.
**Usage:** "Run the linter before commit; it catches the unused-import smell."
**Related:** tool, static analysis, style, CI

### lint (linting, static analysis)
**Meaning:** A program that analyses code for programmatic and stylistic errors. Lint rules can be configured, enabled or disabled per project.
**Usage:** "The CI step runs the linter; any new violation blocks the merge."
**Related:** smell detector, CI, style, violation

### quality gate (gate, quality threshold)
**Meaning:** A CI check that must pass for a change to be merged, often based on coverage, complexity or lint rules. Quality gates prevent known bad patterns from entering the codebase.
**Usage:** "The quality gate fails because the new function has CC of 50."
**Related:** CI, gate, threshold, coverage

### test coverage (coverage percentage)
**Meaning:** The proportion of code executed by the test suite, usually expressed as a percent. Coverage alone does not guarantee quality but is a leading indicator.
**Usage:** "Coverage dropped two percent after the refactor; we need to add tests for the new paths."
**Related:** coverage threshold, quality gate, assertion, test suite health

### legacy code (legacy, brownfield)
**Meaning:** Code that is still in production but no longer actively developed, often without tests or with poor documentation. Legacy code is a common source of tech debt.
**Usage:** "The legacy order parser has no tests; any change is risky."
**Related:** tech debt, test, refactoring, brownfield

### brownfield (brownfield site, existing codebase)
**Meaning:** An existing codebase or system that is being extended or modified. Brownfield work contrasts with greenfield (new) projects.
**Usage:** "We're adding the new feature to the brownfield service; the existing architecture constrains the design."
**Related:** legacy, greenfield, greenfield project, system

### greenfield (greenfield project, new codebase)
**Meaning:** A new project with no existing code or constraints. Greenfield work can choose the best stack and architecture from scratch.
**Usage:** "The new analytics service is a greenfield project; we can use the latest stack."
**Related:** brownfield, greenfield project, architecture, choice

### pair programming (pair, mob programming)
**Meaning:** Two or more developers working together at one workstation, sharing ideas and reviewing code in real time. Often improves quality and knowledge spread.
**Usage:** "Pair programming on the bug hunt caught the race condition before it reached main."
**Related:** code review, knowledge sharing, quality, mob programming

### code review (review, pull-request review)
**Meaning:** A structured examination of a change by one or more peers before merge. Catches bugs, enforces style and spreads knowledge.
**Usage:** "The code review caught the off-by-one error; the author fixed it and we merged."
**Related:** pair programming, quality, merge, gate

### review checklist (review criteria, rubric)
**Meaning:** A defined set of items to check during a code review, such as tests, documentation, complexity and style. A checklist makes reviews consistent and faster.
**Usage:** "The review checklist requires: unit tests, no new CC > 30, and alignment with the design doc."
**Related:** code review, criteria, quality, consistency

### pull request (PR, merge request)
**Meaning:** A mechanism in version control to propose changes, initiate discussion and request review before merging into the default branch.
**Usage:** "Open a PR against main; the pipeline will run and the team will review."
**Related:** merge, branch, review, CI

### merge conflict (conflict, three-way merge)
**Meaning:** A situation where two changes modify the same lines and the tool cannot automatically reconcile them. Must be resolved manually before merge.
**Usage:** "There's a merge conflict in the config file; both sides added different defaults."
**Related:** version control, git, resolve, rebase

### semantic merge (intelligent merge)
**Meaning:** A merge that understands code structure (AST) rather than just text, reducing false conflicts and preserving intent.
**Usage:** "The semantic merge resolved the function rename without a conflict."
**Related:** merge, conflict, AST, three-way merge

### technical decision (TD, architectural decision)
**Meaning:** A documented choice about the design or implementation of a system, made to explain why a particular approach was taken. Decisions are often recorded in ADRs.
**Usage:** "The technical decision to use event sourcing was recorded in the ADR file."
**Related:** ADR, decision log, rationale, design

### ADR (architecture decision record)
**Meaning:** A markdown file that records a technical decision, its context, options considered, and the resulting consequence. ADRs are archived for future reference.
**Usage:** "The ADR for the database choice lives in docs/adr/001-database-choice.md."
**Related:** technical decision, documentation, rationale, future-ref

### design decision (design choice, trade-off)
**Meaning:** A choice between two or more design approaches, usually involving trade-offs among cost, complexity, performance and maintainability.
**Usage:** "The design decision was to favor latency over strong consistency for this read path."
**Related:** trade-off, rationale, ADR, architectural decision

### trade-off (compromise, design trade-off)
**Meaning:** A deliberate sacrifice of one quality attribute (e.g., performance) to gain another (e.g., simplicity or cost). Trade-offs should be explicit and documented.
**Usage:** "We accepted higher latency to keep the implementation simple; the trade-off is documented in the ADR."
**Related:** design decision, rationale, cost, complexity

### maintainability index (MI)
**Meaning:** A computed score that combines cyclomatic complexity, Halstead volume and lines of code to quantify overall maintainability. Higher is better.
**Usage:** "The maintainability index for the service is 65; we're trending upward with the refactor."
**Related:** cyclomatic complexity, Halstead, lines of code, score

### technical debt ratio (TDR)
**Meaning:** The ratio of the effort required to fix all tech debt to the total effort of the codebase. Used to prioritize paydown across the organization.
**Usage:** "The tech debt ratio is 15 percent; that's the amount of future sprint capacity allocated to paydown."
**Related:** tech debt, paydown, effort, ratio

### refactoring safe (safe refactor)
**Meaning:** A refactor that preserves external behaviour and is backed by a test suite that verifies the change. Safe refactoring minimizes regression risk.
**Usage:** "The refactoring is safe because the existing test suite passes on the new code."
**Related:** refactoring, test suite, regression, behaviour preservation

### test-driven refactoring
**Meaning:** Refactoring motivated and verified by a failing test written before the code, ensuring the behaviour is preserved after the change.
**Usage:** "We wrote the test first; the refactoring makes it pass, so the behaviour is unchanged."
**Related:** TDD, refactoring, test, behaviour preservation

### code rot (bit rot, software entropy)
**Meaning:** The gradual degradation of code quality over time as changes are made without corresponding refactoring. Code rot increases complexity and bug risk.
**Usage:** "The module has suffered from code rot; the last two contributors avoided it."
**Related:** tech debt, rot, entropy, degradation

### maintainability technical debt (MTD)
**Meaning:** Tech debt that specifically affects the ability to modify code safely and quickly, such as poor modularity, high coupling and low cohesion.
**Usage:** "The maintainability technical debt is why adding the new feature takes two weeks instead of two days."
**Related:** tech debt, modularity, coupling, cohesion
