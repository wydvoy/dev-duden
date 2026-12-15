# Process & Collaboration

Terms for how engineers plan, review and work together across teams.

### RFC (request for comments)
**Meaning:** A document that proposes a change, design or new feature and invites feedback from stakeholders before implementation. RFCs are the standard way to reach consensus on architecture and process changes.
**Usage:** "Open an RFC for the new caching layer; we need input from storage and ops before December."
**Related:** ADR, design review, consensus, proposal

### ADR (architecture decision record)
**Meaning:** A markdown file that records a technical decision, its context, options considered, and the resulting consequence. ADRs are archived for future reference and audit.
**Usage:** "The ADR for the database choice lives in docs/adr/001-database-choice.md."
**Related:** RFC, decision, documentation, design

### design review (design critique, architecture review)
**Meaning:** A scheduled meeting where a team reviews a proposed design, RFC or ADR to surface risks, trade-offs and missing requirements. Design reviews catch problems early.
**Usage:** "The design review for the API versioning change surfaced the breaking-change risk; we added a deprecation plan."
**Related:** RFC, ADR, consensus, feedback

### code review norms (review culture, PR etiquette)
**Meaning:** The shared expectations and conventions for writing and conducting code reviews, including checklist items, response time and merge criteria. Norms improve review speed and quality.
**Usage:** "Our code review norm is to post inline comments within two hours and merge after all resolved."
**Related:** code review, PR, feedback, merge

### threat model (security threat model, attack surface)
**Meaning:** A structured analysis of potential security threats to a system, including attack vectors, assets and mitigations. Threat modeling is best done early in design.
**Usage:** "The threat model identified that the admin API needs rate limiting and audit logging."
**Related:** security, risk, attack surface, mitigation

### RFC process (RFC workflow, proposal process)
**Meaning:** The defined steps for submitting, reviewing and approving an RFC, typically including drafting, comment period, decision and ADR publication. A formal process ensures decisions are documented and visible.
**Usage:** "The RFC process requires a two-week comment period and a champion to sponsor the change."
**Related:** RFC, review, ADR, decision, governance

### code review (pull-request review, PR review)
**Meaning:** A structured examination of a change by one or more peers before merge. Code reviews catch bugs, enforce style and spread knowledge across the team.
**Usage:** "The code review caught the off-by-one error; the author fixed it and we merged."
**Related:** PR, merge, feedback, quality

### review checklist (review criteria, rubric)
**Meaning:** A defined set of items to check during a code review, such as tests, documentation, complexity and style. A checklist makes reviews consistent and faster.
**Usage:** "The review checklist requires: unit tests, no new CC > 30, and alignment with the design doc."
**Related:** code review, criteria, quality, consistency

### pull request (PR, merge request)
**Meaning:** A mechanism in version control to propose changes, initiate discussion and request review before merging into the default branch. The PR is the unit of change and review.
**Usage:** "Open a PR against main; the pipeline will run and the team will review."
**Related:** merge, branch, review, CI

### merge conflict (conflict, three-way merge)
**Meaning:** A situation where two changes modify the same lines and the tool cannot automatically reconcile them. Must be resolved manually before merge.
**Usage:** "There's a merge conflict in the config file; both sides added different defaults."
**Related:** version control, git, resolve, rebase

### merge queue (merge train, commit queue)
**Meaning:** A queue that merges PRs one at a time into the main branch, running the full pipeline on each to protect the trunk from bad changes. Merge queues serialize contributions while keeping throughput high.
**Usage:** "The merge queue serializes PRs so the main branch always has a green build."
**Related:** pipeline, CI, PR, trunk-based development

### branch protection rule (protected branch, branch rule)
**Meaning:** A repository setting that requires status checks, reviews or other conditions before pushes to a branch are allowed. Common on main and release branches.
**Usage:** "The main branch rule requires a passing CI check and at least two approvals before merge."
**Related:** CI, review, protected branch, push

### RFC champion (sponsor, owner)
**Meaning:** The person who initiates an RFC, drives the discussion to consensus and ensures the decision is documented in an ADR. The champion is not necessarily the implementer.
**Usage:** "Alice is the RFC champion for the new feature flag framework; she'll write the ADR."
**Related:** RFC, ADR, decision, sponsor

### decision log (decision registry, decisions file)
**Meaning:** A file or database that records all significant design and process decisions, typically with context, rationale and date. A decision log prevents re-debating the same questions.
**Usage:** "The decision log is in docs/decision-log.md; every ADR gets an entry there."
**Related:** ADR, RFC, decision, registry

### onboarding (new hire, initiation)
**Meaning:** The process of integrating a new engineer into a team, including environment setup, codebase orientation and first productive contribution. Good onboarding reduces time-to-productivity.
**Usage:** "The onboarding guide walks through the repo structure, the CI pipeline and the first good first issue."
**Related:** new hire, orientation, productivity, mentorship

### mentorship (guidance, buddy system)
**Meaning:** Ongoing guidance from an experienced engineer to a less experienced one, typically involving code reviews, career advice and knowledge transfer. Mentorship accelerates growth and retention.
**Usage:** "My mentor reviewed my first three PRs and gave feedback on both code and communication."
**Related:** onboarding, growth, knowledge sharing, retention

### knowledge sharing (knowledge transfer, guild)
**Meaning:** Practices that spread know-how across a team or organization, such as tech talks, shared docs and guild meetings. Prevents information silos.
**Usage:** "The weekly guild meeting is the primary venue for knowledge sharing on distributed tracing."
**Related:** guild, tech talk, documentation, silo

### guild (chapter, community of practice)
**Meaning:** A cross-team group that meets regularly to share knowledge, standardize practices and discuss trends. Guilds are voluntary and focus on a topic or domain.
**Usage:** "The data guild meets biweekly to discuss new storage technologies and share lessons learned."
**Related:** knowledge sharing, community, topic, meetup

### retro (post-mortem, post-incident review)
**Meaning:** A structured reflection after a sprint or incident, focusing on what went well, what didn't and action items for improvement. Retros are a core agile practice.
**Usage:** "The sprint retro produced three action items: improve the test setup, fix the flaky integration and update the docs."
**Related:** incident, action item, agile, improvement

### sprint (iteration, timebox)
**Meaning:** A fixed-length iteration, typically two weeks, during which a team commits to delivering a set of features or fixes. Sprints provide a regular cadence for planning and review.
**Usage:** "We're in sprint 43; the goal is to ship the new dashboard by the end of the iteration."
**Related:** agile, iteration, planning, review

### agile (iterative, scrum)
**Meaning:** A software development methodology based on iterative progress, collaboration and flexibility. Agile emphasizes working software over comprehensive documentation and responds to change over following a plan.
**Usage:** "We're using agile with two-week sprints and weekly stakeholder demos."
**Related:** sprint, scrum, iteration, flexibility

### scrum (framework, sprint framework)
**Meaning:** An agile framework that structures work into sprints, with defined roles (product owner, scrum master) and ceremonies (planning, daily stand-up, review, retro). Scrum provides a process for managing complex product development.
**Usage:** "We use scrum with a two-week sprint cycle and a dedicated scrum master."
**Related:** agile, sprint, roles, ceremonies

### daily stand-up (daily scrum, morning sync)
**Meaning:** A short, time-boxed team meeting (usually fifteen minutes) where each member reports what they did yesterday, what they'll do today and any blockers. Stand-ups surface impediments early.
**Usage:** "The daily stand-up revealed the CI pipeline is broken; the team fixes it before lunch."
**Related:** agile, scrum, blockers, impediment

### blockers (impediment, obstacle)
**Meaning:** Anything that prevents a team member from making progress on their committed work. Blockers are raised in the daily stand-up and resolved by the team.
**Usage:** "The missing database credential is a blocker for the feature branch; ops is fixing it."
**Related:** stand-up, impediment, standup, resolve

### CI/CD pipeline (pipeline, delivery pipeline)
**Meaning:** The automated sequence that builds, tests and deploys code on every change. CI/CD pipelines are the backbone of modern software delivery, enabling fast and reliable releases.
**Usage:** "The CI/CD pipeline runs unit tests, integration tests and then deploys to staging."
**Related:** pipeline, CI, CD, deployment

### feature flag (toggle, flipper)
**Meaning:** A runtime switch that enables or disables a code path without a new deploy. Feature flags support gradual rollout and quick rollback, and are often managed via a feature flag framework.
**Usage:** "The feature flag lets us enable the new checkout flow for 10 percent of users."
**Related:** deployment, canary, blue-green, toggle

### canary release (canary, incremental rollout)
**Meaning:** Deploying a new version to a small subset of users or instances first, then expanding if no errors appear. Canary releases limit risk and provide real-world validation.
**Usage:** "The canary is at 5 percent; monitor the error rate before expanding."
**Related:** deployment, feature flag, blue-green, gradual rollout

### blue-green deployment (blue/green, dual deployment)
**Meaning:** Running two identical production environments and switching traffic from one to the other. Blue is current, green is new; rollback is instant by reversing the switch.
**Usage:** "Blue-green lets us roll back instantly if the new version has issues."
**Related:** deployment, canary, rollback, traffic shaping

### release train (train, coordinated release)
**Meaning:** A scheduled, coordinated release of multiple interrelated services or features, often aligned across teams. Release trains ensure consistency and reduce the risk of incompatibilities.
**Usage:** "The release train is scheduled for Q4; all services must be ready by the freeze date."
**Related:** release, coordination, freeze, compatibility

### release freeze (code freeze, feature freeze)
**Meaning:** A period before a release during which no new code or features are merged into the release branch. Freeze ensures stability and allows the team to focus on testing and bug fixes.
**Usage:** "The release freeze starts on December 1; no new features after that date."
**Related:** release, stability, testing, bug fixes

### hotfix (bugfix release, emergency patch)
**Meaning:** A targeted release that fixes a critical bug in production, built and deployed outside the normal release cycle. Hotfixes must be low risk and well tested, and are typically cherry-picked from main.
**Usage:** "The hotfix for the payment crash is being built and will be deployed immediately."
**Related:** release, emergency, patch, cherry-pick

### cherry-pick (selective commit)
**Meaning:** The act of applying a specific commit from one branch to another, typically used to bring a hotfix or a bug fix from main to a release branch without merging the entire branch.
**Usage:** "We'll cherry-pick the null-pointer fix from main to the 4.2 release branch."
**Related:** commit, branch, hotfix, merge

### versioning strategy (version scheme, release strategy)
**Meaning:** The chosen approach for numbering and communicating releases, such as semantic versioning, calendar versioning or internal build numbers. The strategy guides consumers on when breaking changes are expected.
**Usage:** "We follow semantic versioning; major versions have breaking API changes."
**Related:** version, semver, release, communication

### CI check (pipeline check, status check)
**Meaning:** An automated check reported on a pull request, typically from the CI pipeline. Failing checks block merge until resolved.
**Usage:** "The CI check failed on the lint step; fix the style violation and re-run."
**Related:** pipeline, CI, merge, block

### status check (branch protection, merge gate)
**Meaning:** A required condition, often a CI check or code review approval, that must pass before a branch merge is allowed. Status checks are a key part of branch protection rules.
**Usage:** "The status check for the integration test suite is required before merge."
**Related:** CI, merge, gate, branch protection

### code owners (OWNERS, approvers)
**Meaning:** A file that designates which individuals or teams must approve changes to particular paths in the repository. Code owners are automatically requested for review.
**Usage:** "The CODEOWNERS file says the auth module requires two approvals from the security team."
**Related:** review, merge, approval, path

### approval (review approval, sign-off)
**Meaning:** A formal go-ahead from a code owner or reviewer to merge a pull request. Approvals are tracked by the version control system and often required in minimum numbers.
**Usage:** "The PR has two approvals; it meets the team's requirement of one from the author and one from a peer."
**Related:** review, merge, CODEOWNERS, gate

### change log (changelog, what's new)
**Meaning:** A chronological record of all notable changes between releases, including new features, bug fixes, deprecations and breaking changes. Change logs are typically consumer-facing and auto-generated from commit messages.
**Usage:** "The change log lists the three bug fixes and the new dashboard widget since 3.4.0."
**Related:** release, version, changelog, artifact

### deprecation policy (sunset policy, retirement policy)
**Meaning:** Documented rules for marking a feature, API or library as obsolete and planning its removal. Deprecation policies specify timelines, communication and migration support.
**Usage:** "The deprecation policy gives clients six months' notice and provides a migration guide before removal."
**Related:** deprecation, version, migration, sunset

### sunset (retire, kill)
**Meaning:** The deliberate act of removing a feature, API or service that is no longer needed. Sunset follows a deprecation period and includes communication to affected users.
**Usage:** "We're sunsetting the v1 API on June 1; the deprecation period ended May 1."
**Related:** deprecation, version, migration, removal

### pipeline as code (pipeline-as-code, declarative pipeline)
**Meaning:** Defining the CI/CD pipeline in a file version-controlled alongside the application, so the pipeline itself is tracked, reviewed and changeable like application code. Pipeline as code enables governance and rapid iteration.
**Usage:** "We moved the pipeline YAML into the repo; now a PR can change the deployment process."
**Related:** pipeline, CD, version, governance
