# CI/CD & Release

Terms for build pipelines, delivery patterns and release management.

### build pipeline (CI pipeline, continuous integration)
**Meaning:** An automated sequence that compiles, tests and packages code on every change. A pipeline typically has stages: fetch, build, test, package and upload artifacts.
**Usage:** "The pipeline failed at the unit-test stage; the commit was blocked."
**Related:** CI, CD, stage, artifact, test matrix

### continuous delivery (CD, continuous delivery)
**Meaning:** The practice of keeping code in a deployable state at all times, with automated release to a staging or production-like environment on demand.
**Usage:** "We've enabled continuous delivery so a new build is a single click."
**Related:** CD, deployment, release, feature flag

### continuous deployment (CD, continuous deployment)
**Meaning:** Every change that passes the pipeline is automatically deployed to production with no manual gate. Continuous delivery is the prerequisite.
**Usage:** "We've been running continuous deployment for a year; every merge goes live."
**Related:** continuous delivery, release, feature flag, canary

### artifact (build output, package)
**Meaning:** The binary, container image or archive produced by a build pipeline, typically versioned and stored in an artifact repository for later deployment.
**Usage:** "The pipeline publishes the Docker image as an artifact to the registry."
**Related:** build, package, registry, version

### canary release (canary, incremental rollout)
**Meaning:** Deploying a new version to a small subset of users or instances first, then expanding if no errors appear. Used to limit risk.
**Usage:** "The canary is at 5 percent; monitor the error rate before expanding."
**Related:** deployment, feature flag, blue-green, gradual rollout

### blue-green deployment (blue/green, dual deployment)
**Meaning:** Running two identical production environments and switching traffic from one to the other. Blue is current, green is new.
**Usage:** "Blue-green lets us roll back instantly by reversing the traffic switch."
**Related:** canary, deployment, rollback, traffic shaping

### feature flag (feature toggle, flipper, flip)
**Meaning:** A runtime switch that enables or disables a code path without a new deploy. Supports gradual rollout and quick rollback.
**Usage:** "Flip the feature flag to enable the new checkout flow for 10 percent of users."
**Related:** canary, blue-green, release, toggle

### rollback (deploy rollback, revert)
**Meaning:** The process of returning to a previous version of the service after a bad deploy. Rollback may be manual or automated via the pipeline.
**Usage:** "The rollback completed in two minutes; traffic switched back to the prior release."
**Related:** deployment, canary, blue-green, undo

### release gate (approval gate, quality gate)
**Meaning:** A checkpoint in the pipeline that must pass before a deploy proceeds. Often checks SLO compliance, security scans or approvals.
**Usage:** "The release gate checks the error budget; if burned more than 10 percent, the deploy is blocked."
**Related:** pipeline, SLO, burn rate, artifact

### supply chain security (software supply chain, SBOM)
**Meaning:** The practice of tracking and verifying every component in a build, from source to runtime, to prevent compromised dependencies. SBOMs are the standard artifact.
**Usage:** "The pipeline generates an SBOM for every build and compares it against the allowlist."
**Related:** CI, dependency, vulnerability, provenance

### pipeline stage (step, job)
**Meaning:** A single unit of work in a build pipeline, typically with a clear input and output. Stages run in order and can be conditional.
**Usage:** "The lint stage runs on every PR; the integration-test stage runs on merge to main."
**Related:** pipeline, job, stage, artifact

### CI (continuous integration)
**Meaning:** The practice of merging changes frequently, each verified by an automated build and test pipeline. Catches integration errors early.
**Usage:** "We run CI on every push; it takes twelve minutes and blocks merges that fail."
**Related:** pipeline, build, test, merge

### CD (continuous delivery / continuous deployment)
**Meaning:** shorthand for either continuous delivery (keep code deployable) or continuous deployment (auto-deploy on pass). Context determines which.
**Usage:** "Our CD takes fifteen minutes from merge to prod."
**Related:** delivery, deployment, pipeline, automate

### merge queue (merge train, commit queue)
**Meaning:** A queue that merges PRs one at a time into the main branch, running the full pipeline on each to protect the trunk from bad changes.
**Usage:** "The merge queue serializes PRs so the main branch always has a green build."
**Related:** pipeline, CI, PR, trunk-based development

### PR check (pull-request check, status check)
**Meaning:** An automated check reported on a pull request, typically from the CI pipeline. Failing checks block merge.
**Usage:** "The CI check failed; fix the test and re-run the pipeline."
**Related:** CI, pipeline, status, merge

### deployment pipeline (release pipeline, delivery pipeline)
**Meaning:** The end-to-end automated flow from code commit to production deployment, including build, test and release. May span multiple environments.
**Usage:** "The deployment pipeline has seven stages; the last promotes to production."
**Related:** pipeline, stage, artifact, environment

### release (version, ship, tag)
**Meaning:** A packaged and versioned iteration of the software made available to users. A release may be a point update, a hotfix or a major milestone.
**Usage:** "The 4.2 release is scheduled for Friday; the changelog is being finalized."
**Related:** version, tag, artifact, milestone

### version (semver, release version)
**Meaning:** A string that identifies a specific build, typically following semantic versioning (major.minor.patch). Used for dependency resolution and changelogs.
**Usage:** "Bump the version to 2.3.1 after the hotfix; the patch fixes the data-loss bug."
**Related:** semver, changelog, artifact, dependency

### semantic versioning (semver)
**Meaning:** A versioning scheme where MAJOR.increments breaking changes, MINOR adds backward-compatible features, and PATCH fixes bugs without changing the API. Widely adopted for public libraries.
**Usage:** "We follow semver; the 3.0 release has breaking API changes."
**Related:** version, major, minor, patch, changelog

### hotfix (bugfix release, emergency patch)
**Meaning:** A targeted release that fixes a critical bug in production, built and deployed outside the normal release cycle. Must be low risk and well tested.
**Usage:** "The hotfix is being built now; it targets the null-pointer crash in the payment handler."
**Related:** release, emergency, patch, rollback

### canary build (canary candidate)
**Meaning:** A build candidate deployed to a canary group for validation before a full release. Validates the candidate against real traffic.
**Usage:** "The canary build is running on 2 percent of servers; no crashes reported after an hour."
**Related:** canary, deployment, build, validation

### rolling update (rolling deploy, gradual update)
**Meaning:** Replacing pods or instances one at a time in a cluster, so the service remains available throughout. Common in Kubernetes.
**Usage:** "The rolling update replaces pods at a rate of 25 percent per minute; latency is flat."
**Related:** deployment, Kubernetes, canary, blue-green

### trunk-based development
**Meaning:** A branching model where developers commit short-lived branches or directly to main, with feature flags used to merge incomplete work. Enables fast CI/CD.
**Usage:** "We use feature flags so the incomplete feature can be merged to main without affecting users."
**Related:** feature flag, CI, merge, branch

### nightly build (daily build, scheduled build)
**Meaning:** A build that runs once per day, often on a schedule, to catch integration issues that PR-level CI misses. Historically the precursor to CI.
**Usage:** "The nightly build uncovered the flaky test that PR CI didn't catch."
**Related:** CI, pipeline, schedule, integration

### build trigger (trigger, webhook)
**Meaning:** An event that starts a pipeline run, such as a git push, a pull-request open, a schedule or an manual dispatch.
**Usage:** "The pipeline is triggered on every push to the main branch."
**Related:** pipeline, CI, webhook, schedule

### artifact repository (package repository, registry)
**Meaning:** A storage service that holds build artifacts (containers, jars, wheels) with versioning, retention and access control. Artifactory, Nexus and S3 are common choices.
**Usage:** "The pipeline pushes the Docker image to the artifact repository and tags it with the build ID."
**Related:** build, artifact, registry, version

### build matrix (test matrix, combinatorial test)
**Meaning:** A pipeline configuration that runs the same stages with different combinations of OS, language version, architecture or configuration. Used to verify cross-platform compatibility.
**Usage:** "The build matrix runs tests on Linux, Windows and macOS with Node 18, 20 and 22."
**Related:** pipeline, CI, test, compatibility

### smoke test ( sanity test, build verification test)
**Meaning:** A minimal test suite that runs as the first stage of a pipeline to confirm the build is stable before running the full test set.
**Usage:** "The pipeline runs a smoke test first; if it fails, the build is rejected without the full suite."
**Related:** pipeline, test, gate, fast feedback

### test pyramid (CI test strategy)
**Meaning:** A CI test strategy that maximizes fast unit tests, uses fewer integration tests and reserves a small set of end-to-end tests for critical paths. Keeps pipeline time reasonable.
**Usage:** "Our CI follows the test pyramid: 80 percent unit tests, 15 percent integration, 5 percent E2E."
**Related:** pyramid, unit test, integration test, E2E

### flaky test (intermittent test, unreliable test)
**Meaning:** A test that passes and fails without a code change. Flaky tests in CI erode trust and should be quarantined or fixed.
**Usage:** "The suite has two flaky tests; we've quarantined them so the pipeline isn't blocked."
**Related:** pipeline, quarantine, test hygiene, retry

### CI cache (pipeline cache, build cache)
**Meaning:** Persisted artifacts between pipeline runs that avoid re-running work, such as node_modules, compiled artifacts or test results. Caches speed up CI dramatically.
**Usage:** "The CI cache on dependencies cut the build time from twenty to twelve minutes."
**Related:** pipeline, speed, optimization, artifact

### pipeline as code (pipeline-as-code, declarative pipeline)
**Meaning:** Defining the CI/CD pipeline in a file version-controlled alongside the application, so the pipeline itself is tracked, reviewed and changeable like application code.
**Usage:** "We moved the pipeline YAML into the repo; now a PR can change the deployment process."
**Related:** pipeline, version, governance, CD

### rollout strategy (release strategy, rollout plan)
**Meaning:** The chosen approach for getting new code into production, such as canary, blue-green or rolling update. The strategy determines risk and rollback speed.
**Usage:** "The rollout strategy is a 10 percent canary for thirty minutes, then full rollout."
**Related:** deployment, canary, blue-green, rolling update

### post-deploy verification
**Meaning:** Automated checks run after a deploy reaches production, confirming that the new version is healthy before the release is considered complete. Often includes smoke tests, health endpoints and SLI checks.
**Usage:** "Post-deploy verification confirmed the new version is serving 5xx errors at under 0.1 percent."
**Related:** deployment, release, verification, SLI

### canary set (canary group, test fleet)
**Meaning:** A subset of production instances or users that receive the new version for validation. Size and duration are chosen based on risk and confidence.
**Usage:** "The canary set is 5 percent of pods for fifteen minutes; we'll expand if no alerts fire."
**Related:** canary, deployment, subset, validation

### feature flag framework (toggle framework, feature management platform)
**Meaning:** A library or service that manages feature flags at runtime, including targeting, rollout percentages, expiration and kill switches. Popular options: LaunchDarkly, OpenFeature.
**Usage:** "We use the feature flag framework for safe rollouts and quick rollback."
**Related:** feature flag, rollout, targeting, kill switch

### blue-green script
**Meaning:** Automation that switches traffic from the blue (current) to green (new) environment, typically via a load balancer or DNS switch. Must be reversible for instant rollback.
**Usage:** "The blue-green script updates the ingress to point to the green service."
**Related:** blue-green, deployment, traffic switch, rollback

### release notes (changelog, what's new)
**Meaning:** Human-readable documentation summarizing what changed in a release, including new features, bug fixes and known issues. Often auto-generated from commit messages.
**Usage:** "The release notes list the three bug fixes and the new dashboard widget."
**Related:** release, changelog, version, artifact

### zero-downtime deploy
**Meaning:** A deploy that does not cause observable service interruption, achieved through canary, blue-green or rolling updates with health checks.
**Usage:** "The zero-downtime deploy used a rolling update with a pod disruption budget."
**Related:** deployment, rolling update, canary, blue-green

### pipeline retry (retry on failure)
**Meaning:** Automatic re-run of a failed pipeline stage, sometimes with backoff or a maximum number of attempts. Distinguishes between transient and permanent failures.
**Usage:** "The pipeline retries the upload artifact stage three times before failing the build."
**Related:** pipeline, retry, transient, permanent
