# Process & Collaboration

Terms for how engineers plan, review and work together across teams.

### RFC (request for comments)
**Meaning:** A document that proposes a change, design or new feature and invites feedback from stakeholders before implementation. RFCs are the standard way to reach consensus on architecture and process changes.
**Usage:** "Open an RFC for the new caching layer; we need input from storage and ops before December."
**Related:** ADR, design review, consensus, proposal
**Plain:** A written proposal for a change, design or feature, shared so people can give feedback before anyone builds it. It is a common way to agree on major changes.
**Simple:** Before repainting the shared hallway, a neighbor posts a note with color options and asks everyone for opinions.

### ADR (architecture decision record)
**Meaning:** A markdown file that records a technical decision, its context, options considered, and the resulting consequence. ADRs are archived for future reference and audit.
**Usage:** "The ADR for the database choice lives in docs/adr/001-database-choice.md."
**Related:** RFC, decision, documentation, design
**Plain:** A short document that records one technical decision: why it was needed, which options were considered and what follows from the choice. These are kept for later reference.
**Simple:** A family writes down why they chose the blue car over the red one, so nobody wonders years later.

### design review (design critique, architecture review)
**Meaning:** A scheduled meeting where a team reviews a proposed design, RFC or ADR to surface risks, trade-offs and missing requirements. Design reviews catch problems early.
**Usage:** "The design review for the API versioning change surfaced the breaking-change risk; we added a deprecation plan."
**Related:** RFC, ADR, consensus, feedback
**Plain:** A planned meeting where a team looks over a proposed design to find risks, trade-offs and missing needs before building starts.
**Simple:** Before building a treehouse, friends study the drawing and notice the ladder doesn't reach the door.

### code review norms (review culture, PR etiquette)
**Meaning:** The shared expectations and conventions for writing and conducting code reviews, including checklist items, response time and merge criteria. Norms improve review speed and quality.
**Usage:** "Our code review norm is to post inline comments within two hours and merge after all resolved."
**Related:** code review, PR, feedback, merge
**Plain:** A team's shared expectations for checking each other's code changes, such as what to look for, how fast to respond and when a change may be merged in.
**Simple:** A book club agrees: give feedback within two days, be kind, and only finalize the chapter once all notes are addressed.

### threat model (security threat model, attack surface)
**Meaning:** A structured analysis of potential security threats to a system, including attack vectors, assets and mitigations. Threat modeling is best done early in design.
**Usage:** "The threat model identified that the admin API needs rate limiting and audit logging."
**Related:** security, risk, attack surface, mitigation
**Plain:** A structured look at how a system could be attacked: what is worth protecting, which ways in exist and what defenses apply. It works best early in design.
**Simple:** Before moving in, you walk around the house listing every door and window and decide which need locks.

### RFC process (RFC workflow, proposal process)
**Meaning:** The defined steps for submitting, reviewing and approving an RFC, typically including drafting, comment period, decision and ADR publication. A formal process ensures decisions are documented and visible.
**Usage:** "The RFC process requires a two-week comment period and a champion to sponsor the change."
**Related:** RFC, review, ADR, governance
**Plain:** The agreed steps for writing, discussing, deciding on and recording a proposal for change. A set process makes sure decisions are written down and visible.
**Simple:** Club rules: post your idea, wait two weeks for comments, then members vote and the result goes in the notebook.

### code review (pull-request review, PR review)
**Meaning:** A structured examination of a change by one or more peers before merge. Code reviews catch bugs, enforce style and spread knowledge across the team.
**Usage:** "The code review caught the off-by-one error; the author fixed it and we merged."
**Related:** PR, merge, feedback, quality
**Plain:** One or more teammates examine a proposed change before it is added to the shared code. It catches bugs, keeps the style consistent and spreads knowledge.
**Simple:** Before an essay goes out, a classmate reads it and spots a missing word, which you fix.

### review checklist (review criteria, rubric)
**Meaning:** A defined set of items to check during a code review, such as tests, documentation, complexity and style. A checklist makes reviews consistent and faster.
**Usage:** "The review checklist requires: unit tests, no new CC > 30, and alignment with the design doc."
**Related:** code review, criteria, quality, consistency
**Plain:** A fixed list of things to check when reviewing a change, such as tests, notes and readability. It makes reviews consistent and quicker.
**Simple:** Before takeoff, the pilot ticks through the same printed list every time: fuel, flaps, doors.

### pull request (PR, merge request)
**Meaning:** A feature of hosting platforms such as GitHub to propose changes, discuss them and request review before they are merged into another branch. The PR is the unit of change and review.
**Usage:** "Open a PR against main; the pipeline will run and the team will review."
**Related:** merge, branch, review, CI
**Plain:** A feature of code hosting sites where you propose changes, discuss them and ask for review before they are merged into another version of the code.
**Simple:** You suggest an edit to a shared recipe; others comment, and the owner decides whether to add it to the cookbook.

### merge conflict (conflict, three-way merge)
**Meaning:** A situation where two changes modify the same lines and the tool cannot automatically reconcile them. Must be resolved manually before merge.
**Usage:** "There's a merge conflict in the config file; both sides added different defaults."
**Related:** version control, git, resolve, rebase
**Plain:** Two separate changes alter the same lines, and the tool can't decide how to combine them. A person must choose the right result before the changes can be merged.
**Simple:** Two people edit the same sentence in a shared document differently. Someone has to decide which wording stays.

### branch protection rule (protected branch, branch rule)
**Meaning:** A repository setting that requires status checks, reviews or other conditions before pushes to a branch are allowed. Common on main and release branches.
**Usage:** "The main branch rule requires a passing CI check and at least two approvals before merge."
**Related:** CI, review, protected branch, push
**Plain:** A team can set rules for accepting changes into a shared line of code called a branch. The rules can require another person’s approval or successful tests.
**Simple:** You save your changes on your own branch. The project blocks them from joining the main branch until a teammate approves.

### RFC champion (sponsor, owner)
**Meaning:** The person who initiates an RFC, drives the discussion to consensus and ensures the decision is documented in an ADR. The champion is not necessarily the implementer.
**Usage:** "Alice is the RFC champion for the new feature flag framework; she'll write the ADR."
**Related:** RFC, ADR, decision, sponsor
**Plain:** The person who starts a proposal, steers discussion until people agree and makes sure the decision is written down. They don't have to be the one who builds it.
**Simple:** One neighbor gathers opinions about the new playground, settles the debate and records the choice, though builders do the work.

### decision log (decision registry, decisions file)
**Meaning:** A file or database that records all significant design and process decisions, typically with context, rationale and date. A decision log prevents re-debating the same questions.
**Usage:** "The decision log is in docs/decision-log.md; every ADR gets an entry there."
**Related:** ADR, RFC, decision, registry
**Plain:** A file or database listing all significant decisions with their reasons, context and date. It stops people from arguing over the same questions again.
**Simple:** A household notebook records "no pets until 2027, because of allergies," ending the same dinner debate each month.

### onboarding (new hire, initiation)
**Meaning:** The process of integrating a new engineer into a team, including environment setup, codebase orientation and first productive contribution. Good onboarding reduces time-to-productivity.
**Usage:** "The onboarding guide walks through the repo structure, the CI pipeline and the first good first issue."
**Related:** new hire, orientation, productivity, mentorship
**Plain:** Bringing a new engineer into a team: setting up their tools, showing them around the code and helping them make a first useful contribution.
**Simple:** On a new job's first day, a colleague shows you the desk, the coffee machine and gives you a simple first task.

### mentorship (guidance, buddy system)
**Meaning:** Ongoing guidance from an experienced engineer to a less experienced one, typically involving code reviews, career advice and knowledge transfer. Mentorship accelerates growth and retention.
**Usage:** "My mentor reviewed my first three PRs and gave feedback on both code and communication."
**Related:** onboarding, growth, knowledge sharing, retention
**Plain:** Ongoing guidance from an experienced engineer to a newer one, through feedback on their work, career advice and sharing know-how.
**Simple:** An older chess player watches your games each week and explains which moves were smart and which weren't.

### knowledge sharing (knowledge transfer, guild)
**Meaning:** Practices that spread know-how across a team or organization, such as tech talks, shared docs and guild meetings. Prevents information silos.
**Usage:** "The weekly guild meeting is the primary venue for knowledge sharing on distributed tracing."
**Related:** guild, tech talk, documentation, silo
**Plain:** Habits that spread know-how across a team or company, such as talks, shared documents and regular group meetings. They prevent knowledge from being trapped with a few people.
**Simple:** The family's best cook writes recipes on cards and shows everyone, so dinner doesn't depend on one person.

### guild (chapter, community of practice)
**Meaning:** A cross-team group that meets regularly to share knowledge, standardize practices and discuss trends. Guilds are voluntary and focus on a topic or domain.
**Usage:** "The data guild meets biweekly to discuss new storage technologies and share lessons learned."
**Related:** knowledge sharing, community, topic, meetup
**Plain:** A voluntary group of people from different teams who meet regularly around one topic to share what they've learned and agree on common practices.
**Simple:** Gardeners from different streets meet monthly to swap tips about tomatoes and agree on the best compost.

### retro (retrospective, sprint retrospective)
**Meaning:** A regular meeting, usually at the end of a sprint, where the team looks at how it worked, what went well and what to change, and agrees on a few action items. The review of a single incident is a postmortem.
**Usage:** "The sprint retro produced three action items: improve the test setup, fix the flaky integration and update the docs."
**Related:** sprint, postmortem, action item, agile
**Plain:** A regular look back at how the team worked: what went well, what didn't and what to change next time.
**Simple:** After a messy camping trip, the family lists what worked, what failed, and decides to pack the tent first next time.

### sprint (iteration, timebox)
**Meaning:** A fixed-length iteration, typically two weeks, during which a team commits to delivering a set of features or fixes. Sprints provide a regular cadence for planning and review.
**Usage:** "We're in sprint 43; the goal is to ship the new dashboard by the end of the iteration."
**Related:** agile, iteration, planning, review
**Plain:** A fixed stretch of time, often two weeks, in which a team commits to finishing a chosen set of tasks. It gives a regular rhythm for planning and reviewing.
**Simple:** A family picks three chores for each two-week stretch, then checks off what got done before choosing the next three.

### agile (iterative, scrum)
**Meaning:** A software development methodology based on iterative progress, collaboration and flexibility. Agile emphasizes working software over comprehensive documentation and responds to change over following a plan.
**Usage:** "We're using agile with two-week sprints and weekly stakeholder demos."
**Related:** sprint, scrum, iteration, flexibility
**Plain:** A way of building software in small repeated steps, working closely together and adjusting as needs change. It values working results over heavy paperwork and change over rigid plans.
**Simple:** Instead of planning a whole garden upfront, you plant one bed, see what grows, and adjust the next bed.

### scrum (framework, sprint framework)
**Meaning:** An agile framework that structures work into sprints, with defined roles (product owner, scrum master) and ceremonies (planning, daily stand-up, review, retro). Scrum provides a process for managing complex product development.
**Usage:** "We use scrum with a two-week sprint cycle and a dedicated scrum master."
**Related:** agile, sprint, roles, ceremonies
**Plain:** A specific way of working in short fixed periods, with set roles like the person deciding priorities and the person running the process, and regular meetings to plan, check in daily, show results and reflect.
**Simple:** A school project team meets briefly each morning, has one captain choosing priorities, and shows progress every two weeks.

### daily stand-up (daily scrum, morning sync)
**Meaning:** A short, time-boxed team meeting (usually fifteen minutes) where each member reports what they did yesterday, what they'll do today and any blockers. Stand-ups surface impediments early.
**Usage:** "The daily stand-up revealed the CI pipeline is broken; the team fixes it before lunch."
**Related:** agile, scrum, blockers, impediment
**Plain:** A team meets briefly each day, usually for about fifteen minutes. Each person says what they did, what they plan next and what is stopping them, so problems come up early.
**Simple:** Every morning a band huddles briefly: the drummer says a stick broke, so a bandmate brings a spare before practice starts.

### blockers (impediment, obstacle)
**Meaning:** Anything that prevents a team member from making progress on their committed work. Blockers are raised in the daily stand-up and resolved by the team.
**Usage:** "The missing database credential is a blocker for the feature branch; ops is fixing it."
**Related:** stand-up, impediment, standup, resolve
**Plain:** A blocker is anything that stops someone from moving forward on work they agreed to do. People mention it at the daily team meeting, and the team works to clear it.
**Simple:** You want to bake a cake but the oven won't turn on. Until someone fixes it, the cake can't happen.

### CI/CD pipeline (pipeline, delivery pipeline)
**Meaning:** The automated sequence that builds, tests and deploys code on every change. CI/CD pipelines are the backbone of modern software delivery, enabling fast and reliable releases.
**Usage:** "The CI/CD pipeline runs unit tests, integration tests and then deploys to staging."
**Related:** pipeline, CI, CD, deployment
**Plain:** A chain of automatic steps runs every time code changes: it builds the program, tests it and puts it live. This lets teams release new versions quickly without doing each step by hand.
**Simple:** Like a car wash line: every car rolls in, gets soaped, rinsed and dried automatically, then drives out ready.

### canary release (canary, incremental rollout)
**Meaning:** Deploying a new version to a small subset of users or instances first, then expanding if no errors appear. Canary releases limit risk and provide real-world validation.
**Usage:** "The canary is at 5 percent; monitor the error rate before expanding."
**Related:** deployment, feature flag, blue-green, gradual rollout
**Plain:** A new version goes to a small group of users or machines first. If no errors show up, more people gradually get it, which limits harm from a bad release.
**Simple:** A café tries a new muffin recipe on just one table first. Everyone likes it, so the next day the whole café gets it.

### blue-green deployment (blue/green, dual deployment)
**Meaning:** Running two identical production environments and switching traffic from one to the other. Blue is current, green is new; rollback is instant by reversing the switch.
**Usage:** "Blue-green lets us roll back instantly if the new version has issues."
**Related:** deployment, canary, rollback, traffic shaping
**Plain:** Two identical live setups run side by side: one serves users now, the other holds the new version. Traffic is switched over, and switching back undoes the release instantly.
**Simple:** A theater has two identical stages. The new show is set up on the second; if it flops, the curtain simply reopens on the first.

### release train (train, coordinated release)
**Meaning:** A scheduled, coordinated release of multiple interrelated services or features, often aligned across teams. Release trains ensure consistency and reduce the risk of incompatibilities.
**Usage:** "The release train is scheduled for Q4; all services must be ready by the freeze date."
**Related:** release, coordination, freeze, compatibility
**Plain:** Several connected services or features are released together on a planned schedule, often across many teams. Shipping them together helps make sure they work with each other.
**Simple:** A train leaves at noon sharp. Every team's cargo must be loaded by then, or it waits for the next train.

### release freeze (code freeze, feature freeze)
**Meaning:** A period before a release during which no new code or features are merged into the release branch. Freeze ensures stability and allows the team to focus on testing and bug fixes.
**Usage:** "The release freeze starts on December 1; no new features after that date."
**Related:** release, stability, testing, bug fixes
**Plain:** Before a release, a period begins when no new code or features may be added to the version being shipped. The team uses that time to test and fix bugs.
**Simple:** A week before the school play, no new scenes are added. Everyone just rehearses and fixes mistakes in what's already there.

### cherry-pick (selective commit)
**Meaning:** The act of applying a specific commit from one branch to another, typically used to bring a hotfix or a bug fix from main to a release branch without merging the entire branch.
**Usage:** "We'll cherry-pick the null-pointer fix from main to the 4.2 release branch."
**Related:** commit, branch, hotfix, merge
**Plain:** A developer copies one specific saved change from one line of work into another, without bringing along everything else. It's often used to move a single bug fix into a release version.
**Simple:** Your friend's notebook has twenty recipes; you copy just the one for pancakes into your own notebook.

### versioning strategy (version scheme, release strategy)
**Meaning:** The chosen approach for numbering and communicating releases, such as semantic versioning, calendar versioning or internal build numbers. The strategy guides consumers on when breaking changes are expected.
**Usage:** "We follow semantic versioning; major versions have breaking API changes."
**Related:** version, semver, release, communication
**Plain:** A team chooses how to number its releases, for example by importance of change or by date. The numbers tell users when an update might break things they rely on.
**Simple:** A board game's box says Edition 2 instead of 1.1, warning players the rules changed a lot since the last version.

### status check (branch protection, merge gate)
**Meaning:** A required condition, often a CI check or code review approval, that must pass before a branch merge is allowed. Status checks are a key part of branch protection rules.
**Usage:** "The status check for the integration test suite is required before merge."
**Related:** CI, merge, gate, branch protection
**Plain:** A rule requires certain conditions, such as passing automatic tests or a reviewer's approval, before a change can be merged. These rules protect important lines of work from unchecked changes.
**Simple:** A turnstile only opens after your ticket scans green and the guard nods. Missing either, you can't go through.

### code owners (OWNERS, approvers)
**Meaning:** A file that designates which individuals or teams must approve changes to particular paths in the repository. Code owners are automatically requested for review.
**Usage:** "The CODEOWNERS file says the auth module requires two approvals from the security team."
**Related:** review, merge, approval, path
**Plain:** A file lists which people or teams must approve changes to certain parts of a project. When someone changes those parts, the listed owners are automatically asked to review.
**Simple:** Anyone can suggest changes to the house, but only the plumber can sign off on anything touching the pipes.

### approval (review approval, sign-off)
**Meaning:** A formal go-ahead from a code owner or reviewer to merge a pull request. Approvals are tracked by the version control system and often required in minimum numbers.
**Usage:** "The PR has two approvals; it meets the team's requirement of one from the author and one from a peer."
**Related:** review, merge, CODEOWNERS, gate
**Plain:** A reviewer or owner gives a formal go-ahead to merge a proposed code change. The approvals are recorded, and teams often require a minimum number before merging.
**Simple:** Before a school trip, the permission slip needs two signatures. With both, you get on the bus.

### change log (changelog, what's new)
**Meaning:** A chronological record of all notable changes between releases, including new features, bug fixes, deprecations and breaking changes. Change logs are typically consumer-facing and auto-generated from commit messages.
**Usage:** "The change log lists the three bug fixes and the new dashboard widget since 3.4.0."
**Related:** release, version, changelog, artifact
**Plain:** A change log is a dated list of noticeable changes between releases: new features, fixes, features being phased out and changes that break things. It's written for users, often built from developer notes.
**Simple:** A game's 'What's New' screen after an update says: fixed the jumping glitch, added a new map, removed the old shop.

### deprecation policy (sunset policy, retirement policy)
**Meaning:** Documented rules for marking a feature, API or library as obsolete and planning its removal. Deprecation policies specify timelines, communication and migration support.
**Usage:** "The deprecation policy gives clients six months' notice and provides a migration guide before removal."
**Related:** deprecation, version, migration, sunset
**Plain:** A written set of rules explains how a feature, interface or library gets marked as outdated and later removed. It sets timelines, how users are told and how they're helped to switch.
**Simple:** A town library posts a notice: the old card catalog closes in six months, and a guide shows how to use the new search screen.

### sunset (retire, kill)
**Meaning:** The deliberate act of removing a feature, API or service that is no longer needed. Sunset follows a deprecation period and includes communication to affected users.
**Usage:** "We're sunsetting the v1 API on June 1; the deprecation period ended May 1."
**Related:** deprecation, version, migration, removal
**Plain:** A team deliberately removes a feature, interface or service that is no longer needed. This happens after a warning period, and affected users are told about it.
**Simple:** After months of signs saying 'closing soon', the old playground is taken down and kids are pointed to the new one.

### product backlog (backlog)
**Meaning:** An ordered list of work not yet started, such as features, bugs and technical tasks, owned by the product owner or team. Items at the top are refined and ready; lower items are rougher ideas.
**Usage:** "Good idea, but put it in the backlog; it's not going into this sprint."
**Related:** user story, sprint, issue tracker, scrum
**Plain:** A ranked to-do list of everything a team might build or fix, with the most important items at the top.
**Simple:** A family's list of home repairs, with the leaking roof first and repainting the shed last.

### bug report (defect report, issue)
**Meaning:** A written description of a defect that includes steps to reproduce, expected and actual behaviour, environment and evidence such as logs or screenshots. A good report lets someone else reproduce the problem quickly.
**Usage:** "The bug report has no app version or steps, so I can't reproduce it yet."
**Related:** repro steps, issue tracker, software bug, minimal reproducer
**Plain:** A written note describing a problem in a program: what you did, what you expected, and what actually happened.
**Simple:** Telling the mechanic "it squeaks when I brake downhill in the cold" instead of "the car is weird".

### IDE (integrated development environment)
**Meaning:** An application that combines a code editor with build, debugging, refactoring, navigation and version-control tools in one interface. Built-in language analysis, often through language servers, gives code completion and error checking as you type.
**Usage:** "Set a breakpoint in the IDE and step through the request handler."
**Related:** debugger, breakpoint, lint, refactoring
**Plain:** An IDE (integrated development environment) is a program that bundles everything a programmer needs, writing, checking, running and fixing code, in one window.
**Simple:** Like a fully equipped workshop bench where every tool hangs within arm's reach.

### issue tracker (ticket system, bug tracker)
**Meaning:** A system for recording and managing bugs, tasks and feature requests as tickets with status, owner, priority and history. It links work to code changes and drives planning boards.
**Usage:** "Open a ticket in the issue tracker and link it in the PR so QA knows what to verify."
**Related:** bug report, product backlog, pull request, sprint
**Plain:** A shared online list where a team records every problem and task, who is working on it, and whether it is finished.
**Simple:** A repair shop's job board where each car has a card showing the problem, mechanic and status.

### MVP (minimum viable product)
**Meaning:** The smallest version of a product that delivers real value to early users and lets the team test its key assumptions with real feedback. It trades completeness for speed of learning.
**Usage:** "For the MVP, skip social login; email sign-up is enough to see if anyone wants this."
**Related:** proof of concept, user story, product backlog, agile
**Plain:** An MVP (minimum viable product) is the simplest version of a product that people can actually use, built quickly to learn whether the idea is worth pursuing.
**Simple:** Selling lemonade from a card table before investing in a proper café.

### open source software (OSS, open source)
**Meaning:** Software whose source code is published under a licence that lets anyone use, study, modify and redistribute it, subject to the licence terms. Licences range from permissive, like MIT, to copyleft, like GPL.
**Usage:** "It's open source, so we can patch the bug ourselves and send the fix upstream."
**Related:** software license, pull request, fork, supply chain security
**Plain:** Software whose inner workings are shared publicly, so anyone may read, use, change and share it under the rules of its licence.
**Simple:** A recipe printed in a public cookbook that anyone may cook, tweak and pass on.

### proof of concept (PoC)
**Meaning:** A small, throwaway implementation built to show that an idea, technology or approach is technically feasible before committing to it. It answers one risky question and is not meant for production.
**Usage:** "Let's build a quick proof of concept to see if the GPU decoder handles our streams."
**Related:** MVP, spike, technical specification, prototype
**Plain:** A quick rough test build to check whether an idea can work at all, before spending real effort on it.
**Simple:** Taping a phone to a bike handlebar to see if it is usable before buying a proper mount.

### software requirements (functional requirements, non-functional requirements)
**Meaning:** Statements of what a system must do (functional, such as "users can reset passwords") and how well it must do it (non-functional, such as latency, availability, security and accessibility targets). They anchor design, testing and acceptance.
**Usage:** "The non-functional requirements say p99 under 200 ms, so this design won't pass."
**Related:** user story, acceptance criteria, technical specification, specification
**Plain:** A list of what a system has to do and how well it has to do it, such as how fast or how secure.
**Simple:** House plans saying "three bedrooms" and also "must stay warm in winter".

### software license (MIT, GPL, Apache 2.0)
**Meaning:** The legal terms under which software may be used, modified and redistributed. Permissive licences like MIT and Apache 2.0 allow broad reuse; copyleft licences like GPL require derived works to be shared under the same terms.
**Usage:** "We can't ship that GPL library inside the closed-source app without legal review."
**Related:** open source software, supply chain security, dependency, SBOM
**Plain:** The rules that say what you may and may not do with a piece of software, such as copying it, changing it or selling it.
**Simple:** Like the terms on a rented flat: some let you repaint, others say leave everything as it is.

### technical specification (tech spec, design doc)
**Meaning:** A document describing how a feature or system will be built: goals, non-goals, architecture, data model, APIs, trade-offs, rollout and risks. It is reviewed before implementation to catch problems early.
**Usage:** "Write a short design doc before you start; the migration plan needs review."
**Related:** RFC, ADR, design review, software requirements
**Plain:** A written plan explaining how a piece of software will be built, so others can check it before the work starts.
**Simple:** An architect's drawings and notes, reviewed before anyone pours concrete.

### user story
**Meaning:** A short requirement written from a user's point of view, often as "As a <user>, I want <goal> so that <benefit>", paired with acceptance criteria. It keeps work focused on user value and fits into one sprint.
**Usage:** "Split that user story; 'manage account' is far too big for one sprint."
**Related:** product backlog, acceptance criteria, sprint, software requirements
**Plain:** A one-sentence description of something a user wants to do and why, used to plan what to build next.
**Simple:** "As a shopper, I want to save my cart so I can finish buying later."

### bikeshedding (law of triviality)
**Meaning:** Spending a disproportionate amount of time and debate on trivial, easy-to-grasp details while complex, important issues get little attention, because everyone feels qualified to weigh in on the trivial ones.
**Usage:** "We spent forty minutes on the button colour and five on the data migration; classic bikeshedding."
**Related:** code review, design review, meeting, decision making
**Plain:** When a group spends ages arguing about small, easy topics while big, hard ones get skipped.
**Simple:** A council approving a power plant in minutes, then arguing for hours over the colour of its bike shed.

### bus factor (truck factor)
**Meaning:** The minimum number of team members who would have to suddenly leave before a project stalls because nobody else knows critical parts. A bus factor of one is a serious risk addressed by documentation, pairing and knowledge sharing.
**Usage:** "Only Sam understands the billing job; that's a bus factor of one, so let's pair on it."
**Related:** knowledge sharing, documentation, pair programming, single point of failure (SPOF)
**Plain:** How many people could leave a team before the work gets stuck because nobody else knows how things work.
**Simple:** If only grandma knows the family recipe and never wrote it down, the recipe is one person away from vanishing.

### copyleft
**Meaning:** A licensing approach that lets anyone use, modify and share software, but requires distributed derivative works to be released under the same license terms. The GPL is the best-known copyleft license; permissive licenses like MIT do not have this requirement.
**Usage:** "Check with legal first; linking that GPL library into our shipped binary triggers its copyleft terms."
**Related:** software license (MIT, GPL, Apache 2.0), open source software (OSS, open source), permissive license, license compliance
**Plain:** A type of free software license that lets people reuse and change the work, as long as they share their changed versions under the same free terms.
**Simple:** A shared recipe that says: cook and change it freely, but if you hand out your version, include the same rule.

### definition of done (DoD)
**Meaning:** A shared, explicit checklist a team agrees a work item must meet before it counts as complete, such as code reviewed, tests passing, docs updated and deployed to staging. It prevents "done but not really" work.
**Usage:** "It's not done yet; our definition of done includes updated runbooks and a passing load test."
**Related:** acceptance criteria, scrum (framework, sprint framework), user story, code review
**Plain:** A team's agreed checklist of everything that must be finished before a task can be called complete.
**Simple:** A room is "clean" only when bed made, floor vacuumed and bin emptied, not just when toys are shoved under the bed.

### dev environment (local development environment)
**Meaning:** The machine, tools, runtimes, dependencies, services and configuration a developer uses to write, build, run and debug code locally. Scripts, containers and dev containers make it reproducible so new team members are productive quickly.
**Usage:** "Run the setup script first; it installs everything the dev environment needs, including a local database."
**Related:** IDE (integrated development environment), dev container, environment parity (dev/prod parity), onboarding
**Plain:** All the tools and settings on a programmer's own computer that let them write and test software before it goes live.
**Simple:** A carpenter's workshop with tools laid out, where furniture is built and tried before delivery.

### dogfooding (eating your own dog food)
**Meaning:** Using your own product or tool internally for real work, usually before external release, so the team experiences its bugs and rough edges first-hand.
**Usage:** "We're dogfooding the new dashboard internally for two weeks before customers get it."
**Related:** beta release, internal testing, user feedback, alpha release (beta release, pre-release)
**Plain:** When a company uses its own product every day itself, to find problems before customers do.
**Simple:** A restaurant whose staff eat its new dishes for lunch before they go on the menu.

### kanban
**Meaning:** A flow-based work management method that visualizes work items as cards moving across columns on a board, limits work in progress per column, and focuses on reducing cycle time rather than fixed sprints.
**Usage:** "The review column hit its WIP limit on the kanban board, so nobody starts new work until something moves."
**Related:** WIP limit (work in progress limit), scrum (framework, sprint framework), cycle time, agile (iterative, scrum)
**Plain:** A way of organizing work by moving task cards across a board from to-do to done, with limits on how many tasks are in progress at once.
**Simple:** A café order rail: tickets move from new to cooking to served, and cooks don't take more than the grill holds.

### maintainer (project maintainer)
**Meaning:** A person with responsibility and repository permissions for a software project, who reviews and merges contributions, triages issues, cuts releases and sets direction. In open source, maintainers are often volunteers stretched thin.
**Usage:** "Ping a maintainer for review; the PR has been approved by contributors but can't merge without one."
**Related:** open source software (OSS, open source), pull request (PR, merge request), contributor guide (CONTRIBUTING), code review
**Plain:** A person who looks after a software project: checks and accepts changes from others, handles problem reports and publishes new versions.
**Simple:** The caretaker of a community garden who decides what gets planted and keeps it tidy.

### product manager (PM)
**Meaning:** The role responsible for deciding what a product should do and why, by understanding users and the market, setting priorities, and defining requirements and success metrics, working with engineering and design who decide how.
**Usage:** "Ask the PM whether bulk export is in scope; I'd rather not build it if nobody asked for it."
**Related:** product owner, roadmap, user story, requirements
**Plain:** The person who decides what a product should do and which features come first, based on what users need.
**Simple:** A film's producer decides which story to tell and the budget; the crew decides how to shoot it.

### spike (technical spike)
**Meaning:** A short, time-boxed investigation to answer a technical or design question or reduce risk, such as testing a library or approach, producing knowledge or a prototype rather than shippable code.
**Usage:** "Let's do a two-day spike on the new search engine before we estimate the migration."
**Related:** proof of concept (PoC), prototype, sprint (iteration, timebox), story points (estimation)
**Plain:** A short, fixed-length experiment to learn whether an idea or tool will work, before committing to building with it.
**Simple:** Testing a paint sample on one wall patch before buying paint for the whole house.

### story points
**Meaning:** A relative unit teams use to estimate the effort, complexity and uncertainty of work items compared with each other, rather than in hours. Velocity, the points completed per sprint, is then used for planning.
**Usage:** "It's a three-pointer at most; it's like the profile page change but without the migration."
**Related:** velocity, planning poker, sprint (iteration, timebox), user story
**Plain:** A team's way of scoring how big a task is compared with other tasks, instead of guessing exact hours.
**Simple:** Calling chores small, medium or large instead of timing them: washing up is small, painting a fence is large.

### Brooks's law
**Meaning:** The observation from The Mythical Man-Month that adding people to a late software project makes it later, because newcomers need ramp-up time and communication overhead grows with team size.
**Usage:** "Throwing four more engineers at it two weeks before launch is Brooks's law waiting to happen."
**Related:** bus factor (truck factor), communication overhead, onboarding, project management
**Plain:** Adding more people to a project that is already late usually delays it more, because they need training and more people means more coordination.
**Simple:** Nine people can't make a baby in one month; some jobs can't be split up.

### contributor guide (CONTRIBUTING file)
**Meaning:** A document, usually CONTRIBUTING.md in a repository, explaining how to contribute: setup, coding conventions, tests, commit and pull request rules, and the review process. Hosting platforms link it when people open issues or pull requests.
**Usage:** "Read the contributor guide first; they require a changelog entry and signed commits on every PR."
**Related:** maintainer (project maintainer), pull request (PR, merge request), code style guide (coding conventions), open source software (OSS, open source)
**Plain:** A document that tells newcomers how to help with a project: how to set it up, what rules to follow and how changes get accepted.
**Simple:** A volunteer handbook for a charity shop: where to sort donations, how to price items, who to ask.

### yak shaving
**Meaning:** A chain of seemingly unrelated, nested tasks you must complete before you can do the task you actually set out to do, like fixing a build tool to upgrade a library to fix the bug.
**Usage:** "I meant to fix one typo, but I've been yak shaving all day: the docs build needed a new Node version."
**Related:** rabbit hole, scope creep, dependency hell, toolchain
**Plain:** When doing one small job first requires another job, which requires another, until you're far from what you meant to do.
**Simple:** To hang a picture you need a nail, so you go to the shop, but the car needs fuel, and so on.

### README (project readme)
**Meaning:** The file, usually README.md, that introduces a project: what it does, how to install and run it, and where to find more. It is the first thing people and coding agents read, so wrong setup steps cost a lot.
**Usage:** "I followed the README on a clean machine and step two fails."
**Related:** contributor guide, docs as code, Markdown, onboarding
**Plain:** The page that explains what a software project is and how to start using it.
**Simple:** The sheet on top in a flat-pack box, before you touch any screws.

### Markdown (.md)
**Meaning:** A lightweight text format in which simple marks such as # for headings and * for lists become formatted output. It is used for READMEs, docs, chats and AI instructions, with small differences between dialects.
**Usage:** "Write it in Markdown, it's readable raw and the site renders it."
**Related:** README, docs as code, YAML, static site generation
**Plain:** A way to format text with a few simple signs instead of menus.
**Simple:** Underlining a word on paper so the printer knows it should be bold.

### docs as code
**Meaning:** Treating documentation like source code: plain text in the repository, changed through pull requests, checked and published by the pipeline. Docs can then change together with the feature.
**Usage:** "With docs as code, the reviewer can ask for the docs change in the same pull request."
**Related:** README, Markdown, diagrams as code, CI
**Plain:** Keeping manuals next to the program and updating them the same way.
**Simple:** Correcting the recipe card in the same minute you change the recipe.

### Diátaxis (tutorials, how-to guides, reference, explanation)
**Meaning:** A framework that sorts documentation into four kinds by the reader's need: learning, doing a task, looking up facts and understanding. Mixing them on one page is why many docs satisfy nobody.
**Usage:** "By Diátaxis this is a how-to, so move the history lesson to an explanation page."
**Related:** docs as code, API documentation, README, onboarding
**Plain:** Sorting instructions by what the reader needs at that moment.
**Simple:** A cooking class, a recipe, a conversion table and a book on why bread rises.

### LGTM and nit (review shorthand)
**Meaning:** Common abbreviations in code review: LGTM means "looks good to me", an approval, and nit marks a minor remark that need not block the merge. An LGTM seconds after a large change is a warning sign.
**Usage:** "LGTM, one nit: the constant could have a clearer name."
**Related:** code review, approval, pull request, bikeshedding
**Plain:** Short signals reviewers use for "fine by me" and "tiny detail".
**Simple:** A thumbs up, plus "your collar is crooked".

### draft pull request (WIP PR)
**Meaning:** A pull request marked as not ready to merge, opened early to run checks, show direction or ask for feedback. Say which feedback you want, or people review unfinished details.
**Usage:** "Open a draft pull request today, I only want eyes on the table design."
**Related:** pull request, PR check, code review, preview deployment
**Plain:** Showing unfinished work early to get advice.
**Simple:** Inviting a friend to taste the sauce while it's still cooking.

### stacked pull requests (stacked diffs)
**Meaning:** A series of small pull requests, each building on the previous one, so a large change can be reviewed in steps while work continues. Changes at the bottom mean rebasing everything above, which tools can automate.
**Usage:** "Split it into stacked pull requests: schema first, then API, then UI."
**Related:** pull request, rebase, feature branch, merge queue
**Plain:** Splitting a big change into small ones that rest on each other.
**Simple:** Pancakes: easy to eat one by one, but pull out the lowest and all of them move.

### good first issue
**Meaning:** A label for tasks in a project that newcomers can solve without deep knowledge. A good one names the files, the expected result and someone to ask.
**Usage:** "Label the typo in the error message as a good first issue."
**Related:** contributor guide, maintainer, issue tracker, open source software
**Plain:** A small, well-explained task meant for someone new.
**Simple:** The easy jigsaw corner you leave for the guest who just sat down.

### CLA (contributor license agreement, DCO)
**Meaning:** An agreement in which contributors grant a project the rights it needs to use their code. The lighter Developer Certificate of Origin only has them confirm with a sign-off that they may submit it.
**Usage:** "The bot blocks the merge until you've signed the CLA."
**Related:** dual licensing, open source software, software license, contributor guide
**Plain:** A form in which helpers allow a project to use what they contribute.
**Simple:** Signing a release before your photo appears in the community calendar.

### timeboxing (timebox)
**Meaning:** Giving an activity a fixed maximum time and then stopping to decide, whatever the state. It suits research and debugging, where work could go on without end.
**Usage:** "Timebox it to two hours, then we choose the fallback."
**Related:** technical spike, Parkinson's law, sprint, sunk cost fallacy
**Plain:** Setting a time limit before you start and sticking to it.
**Simple:** An egg timer on a board game move.

### hackathon
**Meaning:** An event in which people build prototypes in a short time, often a day or a weekend, alone or in teams. The results are good for ideas and contacts, rarely for production.
**Usage:** "The hackathon demo has no login and no tests, don't promise it to the customer."
**Related:** proof of concept, MVP, vibe coding, timeboxing
**Plain:** An event where people build something new in a very short time.
**Simple:** A 24-hour bake-off: tasty results, terrible kitchen.

### coding interview (technical interview)
**Meaning:** A job interview in which candidates solve programming tasks, talk through a design or extend existing code. Puzzle questions of the LeetCode kind are easy to compare but measure preparation more than daily work.
**Usage:** "For the coding interview we use a small pull request to review, not a puzzle."
**Related:** system design, Big O notation, code review, code kata
**Plain:** A job interview in which you have to show how you program.
**Simple:** Asking a cook to make an omelette instead of only talking about food.

### code kata (programming exercise)
**Meaning:** A small programming exercise repeated deliberately to practice technique, such as test-driven development or a new language. The path matters more than the finished code.
**Usage:** "Do the bowling code kata again, this time without touching the mouse."
**Related:** test-driven development, pair programming, coding interview, refactoring
**Plain:** A short exercise programmers repeat to get better.
**Simple:** A pianist playing scales.

### tech lead (technical lead)
**Meaning:** The person who guides a team's technical direction, reviews key decisions and keeps the work coherent while usually still writing code. People management normally sits with an engineering manager, though small teams merge the two.
**Usage:** "Ask the tech lead whether a second queue fits the direction."
**Related:** staff engineer, design review, ADR, code owners
**Plain:** The person who guides a team's technical choices.
**Simple:** The first violinist: plays along and sets the bowing for everyone.

### staff engineer (individual contributor track, IC)
**Meaning:** A senior engineering role above senior engineer that leads through technical influence across teams instead of managing people. Titles and expectations differ widely between companies.
**Usage:** "The staff engineer owns the migration plan across four teams, not the tickets."
**Related:** tech lead, ADR, design review, mentorship
**Plain:** A very experienced engineer who shapes work across several teams without being a boss.
**Simple:** The master craftsman whom every workshop asks before cutting the expensive wood.

### software development life cycle (SDLC)
**Meaning:** The stages software passes through: planning, design, building, testing, release, operation and eventual retirement. Teams may run them in sequence or repeat them in short cycles.
**Usage:** "Security checks need to happen throughout the SDLC, not the night before release."
**Related:** agile, waterfall, release, maintenance
**Plain:** The whole life of a program, from first idea to the day it is switched off.
**Simple:** A house is planned, built, inspected, lived in, repaired and one day torn down.

### code walkthrough
**Meaning:** A session where the author talks others through a piece of code to explain how it works, share knowledge and collect feedback. It is usually less formal than an inspection and often more interactive than a written review.
**Usage:** "Can you do a code walkthrough of the payment module before you go on leave?"
**Related:** code review, pair programming, onboarding, documentation
**Plain:** The writer of some code guides colleagues through it, step by step.
**Simple:** Someone shows new flatmates around, pointing out where the fuse box is and which tap sticks.

### definition of ready (DoR)
**Meaning:** A team's agreed checklist a task must meet before work starts, such as a clear goal, acceptance criteria and known dependencies. It prevents half-understood tickets from entering a sprint.
**Usage:** "This ticket isn't ready, there are no acceptance criteria."
**Related:** definition of done, acceptance criteria, backlog refinement, sprint planning
**Plain:** A short list that says when a task is clear enough to begin.
**Simple:** Before painting a room you want the color chosen, the furniture moved and the paint bought.

### milestone
**Meaning:** A significant point in a project plan that marks something achieved, such as a working prototype or a launch. It has a clear condition for being reached and often a target date, and it takes no work time itself.
**Usage:** "The next milestone is a beta that real users can log into."
**Related:** roadmap, deadline, deliverable, release plan
**Plain:** A checkpoint that shows how far a project has come.
**Simple:** On a long hike, reaching the mountain hut is a clear sign that the first part is done.

### backlog refinement (grooming)
**Meaning:** A recurring activity where the team clarifies, splits, estimates and reorders upcoming work items and removes outdated ones, so that planning starts from tasks that are understood.
**Usage:** "Let's move that epic to refinement, it's too vague to plan."
**Related:** product backlog, sprint planning, story points, definition of ready
**Plain:** Tidying the to-do list together so the next tasks are clear and in a sensible order.
**Simple:** Going through the chores list, dropping old ones and breaking "fix the garage" into steps you can do.

### technical writing
**Meaning:** Writing that explains technology so a specific reader can understand and use it, as in guides, references, tutorials and error messages. It favors accuracy, plain language, structure and tested examples.
**Usage:** "The setup guide needs some technical writing love, new people get stuck at step two."
**Related:** documentation, README, tutorial, style guide
**Plain:** Explaining how technical things work in a clear way that readers can follow.
**Simple:** A good furniture manual: short steps, the right order and pictures where words would confuse.

### release manager
**Meaning:** The person who coordinates a release: what goes in, when it ships, which checks must pass and who is informed, including the decision to delay or roll back. In some teams the role rotates.
**Usage:** "Ask the release manager whether your fix can still make today's build."
**Related:** release, code freeze, rollback, changelog
**Plain:** Someone who organizes the publishing of a new version so nothing important is forgotten.
**Simple:** A stage manager who checks that everyone is ready before the curtain goes up.

### feature request
**Meaning:** A suggestion to add or change behavior, as opposed to a report that something is broken. A good one describes the problem and who has it, not only the proposed solution.
**Usage:** "That's not a bug, it never did that, so file it as a feature request."
**Related:** bug report, backlog, issue tracker, roadmap
**Plain:** A wish for something new in a program, written down for the people who build it.
**Simple:** Asking a café to add oat milk is a request. Telling them your coffee is cold is a complaint.

### triage (bug triage)
**Meaning:** Going through incoming reports to decide which are real, how urgent they are, who should handle them and which can be closed or need more information.
**Usage:** "We triage new issues every Monday so nothing urgent sits unseen."
**Related:** priority vs severity, bug report, issue tracker, backlog
**Plain:** Sorting problems so the most important ones are handled first.
**Simple:** In an emergency room a nurse sees the broken leg before the sore throat, whoever arrived first.

### priority vs severity
**Meaning:** Severity says how bad a problem's effect is, and priority says how soon the team will fix it. They often differ: a crash in a rarely used tool can be severe but low priority, a typo on the home page the reverse.
**Usage:** "It's high severity but low priority, only one internal user ever hits it."
**Related:** triage, bug report, incident, backlog
**Plain:** How much damage something does is one question. How quickly to deal with it is another.
**Simple:** A collapsed shed nobody uses can wait. A dripping tap over the expensive carpet gets fixed today.

### issue template
**Meaning:** A prefilled form or text that appears when someone opens an issue, asking for details such as steps to reproduce, expected behavior and version. It cuts down the back and forth.
**Usage:** "Add a field for the app version to the bug issue template."
**Related:** bug report, issue tracker, steps to reproduce, pull request template
**Plain:** A ready-made form that makes sure people include the information needed to help them.
**Simple:** A lost luggage form that asks for the color, size and flight so staff don't have to call you back.

### code of conduct
**Meaning:** A written statement of the behavior a project or community expects, what it won't accept and how to report problems and enforce the rules. Many open source projects include one in the repository.
**Usage:** "Read the code of conduct and the contributing guide before you post your first issue."
**Related:** contributing guide, open source, maintainer, moderation
**Plain:** The house rules for treating each other decently in a group or project.
**Simple:** The sign at a climbing gym that says how to behave and whom to tell if someone doesn't.

### open source contribution
**Meaning:** Giving work back to a publicly licensed project, such as code, tests, documentation, translations or well-written bug reports. Maintainers decide what gets merged, so it helps to discuss larger changes first.
**Usage:** "My first open source contribution was fixing a broken example in the docs."
**Related:** maintainer, pull request, contributing guide, open source license
**Plain:** Helping improve a program whose code anyone can see, even by fixing a typo.
**Simple:** Adding a missing path to a community trail map that everyone can use.

### fork and pull request workflow
**Meaning:** A way to contribute without write access: you copy the repository to your account, commit to a branch there and open a pull request asking the maintainers to merge it into the original.
**Usage:** "Fork the repo, push your branch to your fork and open a pull request from there."
**Related:** fork, pull request, upstream, branch
**Plain:** You work on your own copy of a project and then ask the owners to take in your changes.
**Simple:** You photocopy a shared cookbook, improve one recipe and hand the page to the keeper to add.

### sprint review (sprint demo)
**Meaning:** The meeting at the end of a sprint where the team shows finished work to stakeholders, collects feedback and discusses what to do next. It looks at the product, while the retrospective looks at how the team works.
**Usage:** "Write down the feedback from the sprint review so it ends up in the backlog."
**Related:** sprint, stakeholder, product backlog, retrospective
**Plain:** Every few weeks the team shows what it built, and the people who care about it say what they think.
**Simple:** Inviting the family to see the renovated room and noting their comments and what to change next.

### DRI (directly responsible individual, single-threaded owner)
**Meaning:** One named person who is clearly responsible for a result and keeps it moving, though others do parts of the work. The stricter term single-threaded owner implies that this is their only focus.
**Usage:** "Who's the DRI for the migration? Right now everyone thinks someone else is."
**Related:** ownership, stakeholder, RACI matrix, team lead
**Plain:** One person whose job it is to make sure something gets done.
**Simple:** At a group dinner, one named person books the table. Otherwise everyone assumes somebody else did.

### business requirement
**Meaning:** A statement of what the organization needs to achieve and why, such as reducing the time to process an order. It describes the goal, not the technical solution, which later requirements work out.
**Usage:** "What's the business requirement here, or are we building this because it's fun?"
**Related:** functional requirement, stakeholder, acceptance criteria, project scope
**Plain:** What the company wants to get out of a piece of work and the reason for it.
**Simple:** "Guests should not wait at the door" is the need. Online booking is one possible way to meet it.

### project scope
**Meaning:** The agreed boundary of a project: which features and results are included and which are not. Work that slips in without adjusting time or budget is called scope creep.
**Usage:** "A mobile app is out of scope for this release, write that down."
**Related:** scope creep, requirements, milestone, deliverable
**Plain:** A clear line around what the project will do and what it won't.
**Simple:** You agreed to paint the kitchen. Painting the hallway too is a new job, not a small extra.

### permissive license
**Meaning:** An open source license, such as MIT, BSD or Apache 2.0, that allows use, change and redistribution, including in closed products, with few duties, mainly keeping the copyright and license notices.
**Usage:** "It's under a permissive license, so we can ship it, just include the notice."
**Related:** open source license, copyleft, MIT License, attribution
**Plain:** Rules that let almost anyone use the code for almost anything, as long as they keep the credit.
**Simple:** A friend shares a recipe: sell cakes made with it if you like, just keep their name on the recipe card.

### public domain and Creative Commons
**Meaning:** Public domain works have no copyright restrictions. Creative Commons offers ready-made licenses for content such as images and text, where labels like BY, SA, NC and ND set conditions, and CC0 waives rights as far as the law allows.
**Usage:** "Check the icon's license, that Creative Commons one is non-commercial only."
**Related:** copyright, attribution, license, open source license
**Plain:** Public domain means free for anyone. Creative Commons lets creators say how others may reuse their work.
**Simple:** One photo says "take it", another says "use it if you name me, but don't sell it".
