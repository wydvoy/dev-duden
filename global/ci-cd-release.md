# CI/CD & Release

Terms for build pipelines, delivery patterns and release management.

### build pipeline (CI pipeline, continuous integration)
**Meaning:** An automated sequence that compiles, tests and packages code on every change. A pipeline typically has stages: fetch, build, test, package and upload artifacts.
**Usage:** "The pipeline failed at the unit-test stage; the commit was blocked."
**Related:** CI, CD, stage, artifact
**Plain:** An automatic series of steps that runs on every code change: fetch the code, turn it into a working program, test it, and package the result for storing.
**Simple:** A bakery line: dough goes in, gets shaped, baked, taste-checked, then boxed. A burnt loaf is pulled before boxing.

### continuous delivery (CD, continuous delivery)
**Meaning:** The practice of keeping code in a deployable state at all times, with automated release to a staging or production-like environment on demand.
**Usage:** "We've enabled continuous delivery so a new build is a single click."
**Related:** CD, deployment, release, feature flag
**Plain:** Code is kept ready to release at all times. Releasing it to a test or live-like setting happens automatically whenever someone asks.
**Simple:** A food truck keeps meals prepped and wrapped. When a customer orders, handing one over takes a moment.

### continuous deployment (CD, continuous deployment)
**Meaning:** Every change that passes the pipeline is automatically deployed to production with no manual gate. Continuous delivery is the prerequisite.
**Usage:** "We've been running continuous deployment for a year; every merge goes live."
**Related:** continuous delivery, release, feature flag, canary
**Plain:** Every change that passes all automatic checks goes live to real users right away, with no person approving it. It builds on keeping code always ready to release.
**Simple:** A writer saves a blog post, spell-check passes, and it appears on the site instantly, without an editor's approval.

### artifact (build output, package)
**Meaning:** The binary, container image or archive produced by a build pipeline, typically versioned and stored in an artifact repository for later deployment.
**Usage:** "The pipeline publishes the Docker image as an artifact to the registry."
**Related:** build, package, registry, version
**Plain:** The finished package a build process produces, such as a program file or a bundled app. It is labeled with a version and stored so it can be put into use later.
**Simple:** A printer finishes a batch of books, stamps each with an edition number, and shelves them in the warehouse until stores order.

### feature flag (feature toggle, flipper, flip)
**Meaning:** A runtime switch that enables or disables a code path without a new deploy. Supports gradual rollout and quick rollback.
**Usage:** "Flip the feature flag to enable the new checkout flow for 10 percent of users."
**Related:** canary, blue-green, release, toggle
**Plain:** A switch inside running software that turns a piece of code on or off without releasing a new version. Teams use it to show a feature to some users first, or turn it off quickly.
**Simple:** A game turns on a holiday event for some players by flipping a switch on its servers, with no app update.

### rollback (deploy rollback, revert)
**Meaning:** The process of returning to a previous version of the service after a bad deploy. Rollback may be manual or automated via the pipeline.
**Usage:** "The rollback completed in two minutes; traffic switched back to the prior release."
**Related:** deployment, canary, blue-green, undo
**Plain:** Going back to an earlier version of a service after a new version causes problems. This can be done by hand or automatically.
**Simple:** A phone update makes the camera crash, so you reinstall last week's version and the camera works again.

### release gate (approval gate, quality gate)
**Meaning:** A checkpoint in the pipeline that must pass before a deploy proceeds. Often checks SLO compliance, security scans or approvals.
**Usage:** "The release gate checks the error budget; if burned more than 10 percent, the deploy is blocked."
**Related:** pipeline, SLO, burn rate, artifact
**Plain:** A checkpoint in the release process that must pass before new code goes live. It often checks reliability targets, security scans or a person's approval.
**Simple:** A ride operator won't start the roller coaster until every lap bar clicks locked and the supervisor gives a thumbs up.

### supply chain security (software supply chain, SBOM)
**Meaning:** The practice of tracking and verifying every component in a build, from source to runtime, to prevent compromised dependencies. SBOMs are the standard artifact.
**Usage:** "The pipeline generates an SBOM for every build and compares it against the allowlist."
**Related:** CI, dependency, vulnerability, provenance
**Plain:** Tracking and checking every outside piece that goes into building software, from source to running program, so a tampered piece cannot slip in. A list of all ingredients (an SBOM) is the usual record.
**Simple:** A restaurant checks every delivered ingredient against its approved supplier list and keeps a record, so bad meat never reaches a plate.

### pipeline stage (step, job)
**Meaning:** A single unit of work in a build pipeline, typically with a clear input and output. Stages run in order and can be conditional.
**Usage:** "The lint stage runs on every PR; the integration-test stage runs on merge to main."
**Related:** pipeline, job, stage, artifact
**Plain:** One step in an automatic build process, with a clear input and output. Steps run in order, and some run only under certain conditions.
**Simple:** At a car wash, the soap step finishes before rinsing starts, and waxing happens only if you paid for it.

### CI (continuous integration)
**Meaning:** The practice of merging changes frequently, each verified by an automated build and test pipeline. Catches integration errors early.
**Usage:** "We run CI on every push; it takes twelve minutes and blocks merges that fail."
**Related:** pipeline, build, test, merge
**Plain:** Developers combine their changes into the shared code often, and each change is checked by automatic building and testing. Problems from changes clashing show up early.
**Simple:** Roommates add groceries to a shared list several times a day, and an app flags duplicates right away instead of at the store.

### CD (continuous delivery / continuous deployment)
**Meaning:** shorthand for either continuous delivery (keep code deployable) or continuous deployment (auto-deploy on pass). Context determines which.
**Usage:** "Our CD takes fifteen minutes from merge to prod."
**Related:** delivery, deployment, pipeline, automate
**Plain:** Short for either continuous delivery (code is always ready to release) or continuous deployment (passing changes go live automatically). The situation tells you which one is meant.
**Simple:** Someone says "ship it." Depending on the team, that means "it's ready to go" or "it's already out the door."

### merge queue (merge train, commit queue)
**Meaning:** A queue that merges PRs one at a time into the main branch, running the full pipeline on each to protect the trunk from bad changes.
**Usage:** "The merge queue serializes PRs so the main branch always has a green build."
**Related:** pipeline, CI, PR, trunk-based development
**Plain:** Proposed changes join a line and are added to the main code one at a time. Each one runs the full set of checks first, so a bad change cannot break the main code.
**Simple:** Planes land on one runway one at a time; each gets cleared before touching down, so the runway never jams.

### PR check (pull-request check, status check)
**Meaning:** An automated check reported on a pull request, typically from the CI pipeline. Failing checks block merge.
**Usage:** "The CI check failed; fix the test and re-run the pipeline."
**Related:** CI, pipeline, status, merge
**Plain:** An automatic check whose result appears on a proposed code change. If a check fails, the change cannot be added to the main code.
**Simple:** A form website won't let you press Submit until every field turns green.

### deployment pipeline (release pipeline, delivery pipeline)
**Meaning:** The end-to-end automated flow from code commit to production deployment, including build, test and release. May span multiple environments.
**Usage:** "The deployment pipeline has seven stages; the last promotes to production."
**Related:** pipeline, stage, artifact, environment
**Plain:** The full automatic path from saving a code change to running it live: build, test and release. It may pass through several test setups before reaching real users.
**Simple:** A new toy design goes through prototype, safety lab, a test shop, and finally every store shelf.

### release (version, ship, tag)
**Meaning:** A packaged and versioned iteration of the software made available to users. A release may be a point update, a hotfix or a major milestone.
**Usage:** "The 4.2 release is scheduled for Friday; the changelog is being finalized."
**Related:** version, tag, artifact, milestone
**Plain:** A packaged, numbered version of software made available to users. It can be a small fix, an urgent repair or a big update.
**Simple:** Your favorite app shows "Version 4.2 now available" with a list of what's new, and you tap Update.

### version (semver, release version)
**Meaning:** A string that identifies a specific build, typically following semantic versioning (major.minor.patch). Used for dependency resolution and changelogs.
**Usage:** "Bump the version to 2.3.1 after the hotfix; the patch fixes the data-loss bug."
**Related:** semver, changelog, artifact, dependency
**Plain:** A label that names one specific build of software, often written as three numbers for big, medium and small changes. Other software and change lists use it to refer to exact builds.
**Simple:** A recipe card says "v2.3.1": the 1 went up after fixing a typo, the 3 after adding a topping.

### semantic versioning (semver)
**Meaning:** A versioning scheme where MAJOR.increments breaking changes, MINOR adds backward-compatible features, and PATCH fixes bugs without changing the API. Widely adopted for public libraries.
**Usage:** "We follow semver; the 3.0 release has breaking API changes."
**Related:** version, major, minor, patch
**Plain:** A numbering scheme with three parts: the first number rises for changes that break existing use, the second for new features that keep old use working, and the third for bug fixes.
**Simple:** A board game goes from 2.0 to 3.0, and the old pieces no longer fit the new board.

### hotfix (bugfix release, emergency patch)
**Meaning:** A targeted release that fixes a critical bug in production, built and deployed outside the normal release cycle. Must be low risk and well tested.
**Usage:** "The hotfix is being built now; it targets the null-pointer crash in the payment handler."
**Related:** release, emergency, patch, rollback
**Plain:** An urgent, narrow update that fixes a serious bug in live software, built and released outside the usual schedule. It must be low risk and well tested.
**Simple:** A shop's checkout button stops working on Saturday, and the team ships a one-line repair that afternoon instead of waiting for Monday's update.

### canary build (canary candidate)
**Meaning:** A build candidate deployed to a canary group for validation before a full release. Validates the candidate against real traffic.
**Usage:** "The canary build is running on 2 percent of servers; no crashes reported after an hour."
**Related:** canary, deployment, build, validation
**Plain:** A candidate version given first to a small group of servers or users so it can be checked against real use before everyone gets it.
**Simple:** A cafe serves a new recipe to a few regulars first; if nobody frowns, it goes on the menu.

### rolling update (rolling deploy, gradual update)
**Meaning:** Replacing pods or instances one at a time in a cluster, so the service remains available throughout. Common in Kubernetes.
**Usage:** "The rolling update replaces pods at a rate of 25 percent per minute; latency is flat."
**Related:** deployment, Kubernetes, canary, blue-green
**Plain:** Copies of a service are replaced with the new version one at a time, so the service stays available the whole time.
**Simple:** A restaurant swaps old chairs for new ones table by table, so diners can always sit somewhere.

### trunk-based development
**Meaning:** A branching model where developers commit short-lived branches or directly to main, with feature flags used to merge incomplete work. Enables fast CI/CD.
**Usage:** "We use feature flags so the incomplete feature can be merged to main without affecting users."
**Related:** feature flag, CI, merge, branch
**Plain:** Developers add small changes to the main code very often, either directly or through short-lived side copies. Unfinished work hides behind on/off switches so users don't see it.
**Simple:** Writers on a shared document type straight into it all day, hiding half-written sections behind a "draft, don't show" sticky note.

### nightly build (daily build, scheduled build)
**Meaning:** A build that runs once per day, often on a schedule, to catch integration issues that PR-level CI misses. Historically the precursor to CI.
**Usage:** "The nightly build uncovered the flaky test that PR CI didn't catch."
**Related:** CI, pipeline, schedule, integration
**Plain:** A full build that runs once a day on a schedule. It catches problems the quicker per-change checks missed, and came before checking every change became common.
**Simple:** Every night a library robot reshelves all books and notices one shelf that wobbles only when fully loaded.

### build trigger (trigger, webhook)
**Meaning:** An event that starts a pipeline run, such as a git push, a pull-request open, a schedule or an manual dispatch.
**Usage:** "The pipeline is triggered on every push to the main branch."
**Related:** pipeline, CI, webhook, schedule
**Plain:** An event that starts an automatic build run, such as new code being sent in, a change being proposed, a set time arriving, or someone pressing start by hand.
**Simple:** A motion sensor turns on the porch light when someone walks up, at a set hour, or when you flip the switch.

### artifact repository (package repository, registry)
**Meaning:** A storage service that holds build artifacts (containers, jars, wheels) with versioning, retention and access control. Artifactory, Nexus and S3 are common choices.
**Usage:** "The pipeline pushes the Docker image to the artifact repository and tags it with the build ID."
**Related:** build, artifact, registry, version
**Plain:** A storage service that keeps finished build packages with version labels, keeps or deletes them by rule, and controls who can get them.
**Simple:** A pharmacy stockroom holds each medicine batch labeled by lot number, throws out expired ones, and only staff can enter.

### build matrix (test matrix, combinatorial test)
**Meaning:** A pipeline configuration that runs the same stages with different combinations of OS, language version, architecture or configuration. Used to verify cross-platform compatibility.
**Usage:** "The build matrix runs tests on Linux, Windows and macOS with Node 18, 20 and 22."
**Related:** pipeline, CI, test, compatibility
**Plain:** A build setup that runs the same steps across many combinations of operating system, language version, hardware type or settings, to check the software works everywhere.
**Simple:** A game studio plays the same level on phone, tablet and console, each with old and new controllers.

### CI cache (pipeline cache, build cache)
**Meaning:** Persisted artifacts between pipeline runs that avoid re-running work, such as node_modules, compiled artifacts or test results. Caches speed up CI dramatically.
**Usage:** "The CI cache on dependencies cut the build time from twenty to twelve minutes."
**Related:** pipeline, speed, optimization, artifact
**Plain:** Saved results kept between automatic build runs, such as downloaded add-on code or already built files, so later runs skip repeated work and finish faster.
**Simple:** A cook keeps chopped onions in the fridge, so tomorrow's soup starts without chopping again.

### pipeline as code
**Meaning:** Defining the CI/CD pipeline in a file version-controlled alongside the application, so the pipeline itself is tracked, reviewed and changeable like application code.
**Usage:** "We moved the pipeline YAML into the repo; now a PR can change the deployment process."
**Related:** pipeline, version, governance, CD
**Plain:** The automatic build-and-release steps are written in a file stored with the app's code. Changes to those steps get tracked and reviewed like any other code change.
**Simple:** A team keeps its cleaning checklist inside the shared recipe book, so any change to it is visible and signed off.

### rollout strategy (release strategy, rollout plan)
**Meaning:** The chosen approach for getting new code into production, such as canary, blue-green or rolling update. The strategy determines risk and rollback speed.
**Usage:** "The rollout strategy is a 10 percent canary for thirty minutes, then full rollout."
**Related:** deployment, canary, blue-green, rolling update
**Plain:** The chosen plan for getting new code live, such as trying it on a few users first, switching between two setups, or replacing copies one by one. The plan sets the risk and how fast you can undo.
**Simple:** A school tries a new lunch menu in one classroom for a week before serving it in every cafeteria.

### post-deploy verification
**Meaning:** Automated checks run after a deploy reaches production, confirming that the new version is healthy before the release is considered complete. Often includes smoke tests, health endpoints and SLI checks.
**Usage:** "Post-deploy verification confirmed the new version is serving 5xx errors at under 0.1 percent."
**Related:** deployment, release, verification, SLI
**Plain:** Automatic checks that run after a new version is live, confirming it is healthy before the release counts as finished. Quick basic tests and health readings are common.
**Simple:** After moving into a new flat, you flip every light switch and run the taps before unpacking.

### canary set (canary group, test fleet)
**Meaning:** A subset of production instances or users that receive the new version for validation. Size and duration are chosen based on risk and confidence.
**Usage:** "The canary set is 5 percent of pods for fifteen minutes; we'll expand if no alerts fire."
**Related:** canary, deployment, subset, validation
**Plain:** The small group of live servers or users who get a new version first so it can be checked. How big the group is and how long it lasts depend on the risk.
**Simple:** A few volunteers ride the new roller coaster for a day before it opens to the whole park.

### feature flag framework (toggle framework, feature management platform)
**Meaning:** A library or service that manages feature flags at runtime, including targeting, rollout percentages, expiration and kill switches. Popular options: LaunchDarkly, OpenFeature.
**Usage:** "We use the feature flag framework for safe rollouts and quick rollback."
**Related:** feature flag, rollout, targeting, kill switch
**Plain:** A tool or service that manages on/off feature switches while software runs. It handles who sees a feature, what share of users get it, when switches expire, and emergency off switches.
**Simple:** A theater's light board lets staff dim any light for some seats, fade it in slowly, or cut everything at once.

### blue-green script
**Meaning:** Automation that switches traffic from the blue (current) to green (new) environment, typically via a load balancer or DNS switch. Must be reversible for instant rollback.
**Usage:** "The blue-green script updates the ingress to point to the green service."
**Related:** blue-green, deployment, traffic switch, rollback
**Plain:** An automatic script that moves user traffic from the current setup (blue) to the new setup (green), often by changing where requests are pointed. It must be easy to switch back instantly.
**Simple:** A train switch flips trains onto the new track; if anything looks wrong, a lever flips them right back.

### release notes (changelog, what's new)
**Meaning:** Human-readable documentation summarizing what changed in a release, including new features, bug fixes and known issues. Often auto-generated from commit messages.
**Usage:** "The release notes list the three bug fixes and the new dashboard widget."
**Related:** release, changelog, version, artifact
**Plain:** A readable summary of what changed in a release, including new features, fixed bugs and known problems. It is often generated from the notes developers left with each change.
**Simple:** An app's "What's New" screen says: fixed the login freeze, added dark mode, photos may load slowly.

### zero-downtime deploy
**Meaning:** A deploy that does not cause observable service interruption, achieved through canary, blue-green or rolling updates with health checks.
**Usage:** "The zero-downtime deploy used a rolling update with a pod disruption budget."
**Related:** deployment, rolling update, canary, blue-green
**Plain:** Releasing a new version without users noticing any interruption. It relies on gradual or side-by-side switching plus health checks.
**Simple:** A shop repaints one wall at a time behind a screen, and customers keep shopping all day.

### pipeline retry (retry on failure)
**Meaning:** Automatic re-run of a failed pipeline stage, sometimes with backoff or a maximum number of attempts. Distinguishes between transient and permanent failures.
**Usage:** "The pipeline retries the upload artifact stage three times before failing the build."
**Related:** pipeline, retry, transient, permanent
**Plain:** A failed step in an automatic build is run again on its own, sometimes waiting longer each time and stopping after a set number of tries. This handles brief glitches differently from real failures.
**Simple:** A video won't load, so the app tries again a moment later, then later still, before showing an error.

### software build (build, compile and package)
**Meaning:** The process, usually automated, that turns source code and assets into runnable artifacts by compiling, linking, bundling and packaging them. A reproducible build gives the same output from the same inputs.
**Usage:** "The build is red because the generated protobuf files are missing; regenerate them and rebuild."
**Related:** build pipeline, artifact, compiler, CI
**Plain:** Turning the human-written instructions of a program into a finished package a computer can actually run.
**Simple:** Like turning a recipe and raw ingredients into a boxed cake ready for the shop shelf.

### deployment (deploy, software deployment)
**Meaning:** Installing and activating a specific build of software in a target environment such as staging or production, including config, migrations and traffic switching. Deployment can be separated from release when feature flags hide new code.
**Usage:** "The deployment went out at ten but the feature stays dark until we flip the flag."
**Related:** deployment pipeline, release, rollback, feature flag
**Plain:** Putting a new version of a program onto the computers where it runs, so it is ready for people to use.
**Simple:** Like a shop installing new shelves and stock overnight so customers find them in the morning.

### production environment (prod, live)
**Meaning:** The environment that serves real users and real data. Changes to production carry the highest risk, so they normally go through review, testing, staged rollout and monitoring.
**Usage:** "It works on staging, but prod has ten times the data, so the query plan is different."
**Related:** staging environment, deployment, rollback, observability
**Plain:** The real, live version of a system that customers actually use, as opposed to copies kept for testing.
**Simple:** The restaurant's real dining room on a busy night, not the practice kitchen.

### staging environment (staging, pre-production, preprod)
**Meaning:** A pre-production environment configured as close to production as possible, used for final testing of a release before it goes live. It usually sits after development and test environments in the promotion path.
**Usage:** "Deploy the release candidate to staging and run the smoke tests before we promote it."
**Related:** production environment, smoke test, deployment pipeline, release
**Plain:** A full practice copy of the live system where a new version is tried out before real customers see it.
**Simple:** A dress rehearsal on the real stage before opening night.

### alpha release (beta release, pre-release)
**Meaning:** Early software releases before general availability: an alpha is feature-incomplete and usually internal, a beta is feature-complete but not yet stable and goes to wider testers. Versions are often tagged like 2.0.0-alpha.1 or 2.0.0-beta.3.
**Usage:** "Ship it as 3.0.0-beta.1 so early adopters can try it without the stable channel picking it up."
**Related:** release candidate (RC), general availability (GA), semantic versioning (semver), beta channel
**Plain:** Early test versions of software released before the finished one. An alpha is rough and mostly internal; a beta is nearly done and shared with testers.
**Simple:** A restaurant's soft opening for friends and family before the grand opening to the public.

### dependency hell
**Meaning:** The situation where a project's dependencies require conflicting, incompatible or deeply tangled versions of shared packages, so installing or upgrading one breaks another. Lock files, semantic versioning and isolated environments reduce it.
**Usage:** "Upgrading the HTTP library dropped us into dependency hell: two plugins pin different major versions."
**Related:** dependency, lock file, semantic versioning (semver), transitive dependency
**Plain:** When the add-on pieces a program needs demand different, clashing versions of the same thing, so fixing one breaks another.
**Simple:** Two board games each need the same dice, but one needs six-sided and the other ten-sided, and you own one set.

### end of life (EOL)
**Meaning:** The date after which a software version, platform or product no longer receives updates, security patches or support from its maintainers. Running EOL software leaves known vulnerabilities unpatched, so teams track EOL dates to plan upgrades.
**Usage:** "That runtime version hits end of life in April; after that there are no security patches."
**Related:** long-term support (LTS), deprecation, security patch, upgrade
**Plain:** The date when the makers stop fixing or updating a product, so problems found after that stay unfixed.
**Simple:** A phone model that no longer gets updates: it still turns on, but new security problems never get fixed.

### long-term support (LTS)
**Meaning:** A release line that the maintainers commit to supporting with security and bug fixes for an extended period, often several years, while newer feature releases come and go. Production systems usually standardize on LTS versions for stability.
**Usage:** "Pin the base image to the current LTS; we don't want to chase a new major every six months."
**Related:** end of life (EOL), release cycle, semantic versioning (semver), security patch
**Plain:** A version of software that the makers promise to keep fixing for several years, so businesses can rely on it without upgrading often.
**Simple:** Buying a car model the maker promises spare parts for ten years, instead of one discontinued next year.

### dependency update bot (Dependabot, Renovate)
**Meaning:** An automated service that scans a repository's manifests and lock files, detects outdated or vulnerable dependencies, and opens pull requests that bump them, often grouped and scheduled. CI then tests each update before a human merges.
**Usage:** "Renovate opened twelve PRs overnight; let's group minor updates so it's one weekly PR."
**Related:** dependency, lock file, pull request (PR, merge request), vulnerability scanning
**Plain:** An automatic helper that notices when the outside software a project uses has newer or safer versions, and proposes the update.
**Simple:** A pantry assistant that spots expiring jars and leaves fresh replacements on the counter for you to approve.

### environment parity (dev/prod parity)
**Meaning:** Keeping development, staging and production environments as similar as possible in software versions, backing services, configuration shape and data, so behaviour seen in one holds in the others. Containers and infrastructure as code make parity easier.
**Usage:** "Staging runs SQLite but prod runs Postgres; that parity gap is why the migration only failed in prod."
**Related:** twelve-factor app (12-factor app), staging environment, infrastructure as code (IaC), container
**Plain:** Making the testing setup match the real live setup as closely as possible, so problems show up before customers see them.
**Simple:** Rehearsing a play on the real stage with real props, not in a living room.
