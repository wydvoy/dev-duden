# CI Infrastructure

### Runners / Agents
**Meaning:** Executed entities that run CI pipeline jobs. Runners can be shared, self-hosted or cloud-hosted, and they carry the build environment.
**Usage:** "The pipeline uses self-hosted runners so the build has access to the private npm registry."
**Related:** agent, self-hosted, cloud runner, label
**Plain:** Machines or programs that pick up and carry out the jobs in an automated build-and-test pipeline. They can be shared, run on your own machines, or rented, and they provide the setup jobs run in.
**Simple:** A bakery's order board lists tasks, and each free baker grabs the next order and bakes it in their own kitchen.

### Agent
**Meaning:** Synonym for runner, often used in GitLab and other CI systems to describe the entity that executes jobs.
**Usage:** "The agent picked up the job from the queue and started the build."
**Related:** runner, shared, self-hosted, label
**Plain:** Another name for a runner: the machine or program that takes jobs from an automated pipeline's queue and carries them out.
**Simple:** A taxi driver waits at the stand, takes the next passenger in line, and drives the trip.

### Artifact Registry
**Meaning:** A centralized store for build outputs (JARs, wheels, containers, logs) that other pipelines or deployments can consume.
**Usage:** "The pipeline publishes the Docker image to the artifact registry after a successful build."
**Related:** build output, container, package, store
**Plain:** A central storage place for finished build results, like packaged apps, images and logs, so other pipelines or release steps can fetch them later.
**Simple:** A warehouse shelf where the factory places finished boxes, and every delivery truck picks its boxes from there.

### Environment Promotion
**Meaning:** The process of moving a build or release from one environment to another (e.g. dev staging prod) with verified provenance.
**Usage:** "Environment promotion is gated by automated acceptance tests and manual sign-off."
**Related:** dev staging prod, gate, provenance, release
**Plain:** Moving the same finished build step by step from a testing setting to a rehearsal setting to the live one, with a record proving it is the same verified build.
**Simple:** A play rehearses in a small room, then on the real stage with no audience, then opens to the public, using the same script.

### Deployment Strategy
**Meaning:** A defined approach for releasing new code, such as blue-green, canary, rolling or re-creation. Each has different risk and rollback characteristics.
**Usage:** "We use canary deployments so the new version receives 5 percent of traffic before full rollout."
**Related:** release, blue-green, rolling, rollback
**Plain:** A chosen plan for putting new code live, such as switching all at once, swapping gradually, or trying it on a few users first. Each carries different risks and different ways to undo.
**Simple:** A restaurant can replace the whole menu overnight, or add one new dish at a time and watch how diners react.

### Pipeline Security
**Meaning:** Hardening the CI/CD pipeline against injection, supply-chain attacks and unauthorized changes. Includes signed commits, secret scanning and runner isolation.
**Usage:** "Pipeline security scans the git diff for secrets and rejects pushes that contain them."
**Related:** secret scanning, supply-chain, signed commits, hardening
**Plain:** Protecting the automated build-and-release process from tampering, sneaked-in harmful code, and unapproved changes, using steps like signed changes, scanning for exposed passwords, and keeping build machines separate.
**Simple:** A bakery locks its recipe book, checks every delivery, and keeps each oven separate, so nobody can slip something into the bread.

### Pipeline as Code
**Meaning:** Defining the CI/CD pipeline itself in a configuration file or code repository so it can be version-controlled reviewed and reused.
**Usage:** "The pipeline is stored in YAML so every change goes through pull-request review."
**Related:** YAML, version control, pipeline definition
**Plain:** Writing the steps of the automated build-and-release process into a file stored with the project, so changes to it are tracked, reviewed and reused like any other change.
**Simple:** A family writes its holiday checklist in a shared notebook, so anyone changing a step does it in writing everyone can see.

### Job
**Meaning:** A single unit of work within a pipeline, typically with a script to run, resources to allocate and status to report.
**Usage:** "The lint job runs on every commit, and the test job runs on pull requests."
**Related:** stage step, task, build unit
**Plain:** A single unit of work in a pipeline, usually running one set of commands with set resources and reporting whether it passed or failed.
**Simple:** On a cleaning chore chart, 'wash dishes' is one job: one person does it and ticks done or not done.

### Stage
**Meaning:** A group of jobs in a pipeline. Jobs in the same stage can run in parallel, and a later stage can depend on their success.
**Usage:** "The deploy stage waits for every job in the test stage to pass."
**Related:** job, pipeline, dependency, approval gate
**Plain:** A group of jobs in a pipeline. Jobs in the same stage can run at the same time, and a later stage can wait for all of them to succeed.
**Simple:** In a relay race, all runners in round one race together, and round two starts only after everyone finishes round one.

### Workflow
**Meaning:** A configurable automated process that will run one or more jobs. In some systems (GitHub Actions) a workflow is YAML-defined and triggered by events.
**Usage:** "The workflow runs on every push to main and on pull requests to feature branches."
**Related:** trigger event job, CI configuration
**Plain:** An automated process that runs one or more jobs when set up to. In some tools it is written in a settings file and started by events like new changes.
**Simple:** Every time a parcel arrives, the house routine kicks in: someone opens it, checks the contents, and files the receipt.

### Trigger
**Meaning:** An event that starts a pipeline run, such as a push, pull request, schedule or manual approval.
**Usage:** "The nightly trigger runs the full test suite at 02:00 regardless of commits."
**Related:** event schedule manual, start
**Plain:** An event that starts a pipeline run, such as new code being sent in, a review request, a set time, or someone pressing a button.
**Simple:** A doorbell ring starts the dog barking; an alarm clock at seven starts the coffee maker.

### Matrix Strategy
**Meaning:** A build strategy that runs the same job multiple times with different parameters (e.g. OS, compiler version). It parallelizes coverage across configurations.
**Usage:** "We use a matrix strategy to test the library on Node 18 and Node 20 in parallel."
**Related:** build matrix parallel, configuration, coverage
**Plain:** Running the same job several times at once with different settings, such as different operating systems or tool versions, so every combination gets tested.
**Simple:** A chef cooks the same cookie recipe in a gas oven, an electric oven and a toaster oven at once to see which batches work.

### Caching Strategy
**Meaning:** Rules that determine what and how artifacts are cached across jobs and pipelines. Poor caching leads to long build times.
**Usage:** "The cache key includes the lock file hash so a single changed dependency invalidates the cache."
**Related:** key, hit miss, dependency, performance
**Plain:** The rules for which build results get saved and reused between jobs, and when saved copies get thrown out. Poor rules mean builds redo work and take longer.
**Simple:** Keeping chopped onions in the fridge saves time tomorrow, but you toss them once the recipe changes.

### Artifact
**Meaning:** A file produced by a build job that is saved and made available to downstream stages or external systems (e.g. Docker image JAR, log).
**Usage:** "The archive artifact is uploaded to the artifact registry and deployed to the staging environment."
**Related:** build output, result, publish, consume
**Plain:** A file a build job produces and saves, such as a packaged app or a log, so later steps or other systems can use it.
**Simple:** A pottery class fires a bowl in the kiln, then puts it on the shelf for the painting class to decorate next.

### Pipeline Artifact Retention
**Meaning:** A policy that defines how long build artifacts are kept before they are pruned. Retention prevents disk fill while preserving needed releases.
**Usage:** "Artifacts older than 90 days are automatically pruned to save space."
**Related:** retention policy, cleanup, disk space, artifact
**Plain:** A rule for how long saved build results are kept before being deleted. It stops storage from filling up while keeping the releases still needed.
**Simple:** A café keeps receipts for one year, then shreds older ones, except for the few kept for tax reasons.

### Parallel Jobs
**Meaning:** Multiple jobs that run simultaneously to reduce total pipeline duration. Often used for test suites or build matrices.
**Usage:** "We split the unit tests across four parallel jobs so the suite finishes in a quarter of the time."
**Related:** concurrent, test splitting, duration, shard
**Plain:** Several jobs running at the same time instead of one after another, which shortens the total time a pipeline takes. Often used to split up long test runs.
**Simple:** Four friends each wash one stack of dishes at once, and the kitchen is clean in a quarter of the time.

### Job Concurrency
**Meaning:** The maximum number of simultaneously running jobs for a pipeline or workflow. Limits prevent resource exhaustion.
**Usage:** "The concurrency limit is set to 20 so the CI pool does not become saturated."
**Related:** runner, resource, limit, saturation
**Plain:** The most jobs allowed to run at the same time for a pipeline or workflow. Setting a limit keeps machines from running out of resources.
**Simple:** A laundromat has six washers, so only six loads can spin at once; the seventh waits.

### Secret Scanning
**Meaning:** Scanning pipeline inputs, git diffs and artifacts for hard-coded credentials, API keys and tokens. Prevention blocks the push.
**Usage:** "The pipeline blocked the push because secret scanning found a hard-coded AWS key in the code."
**Related:** security, credentials, push protection, prevention
**Plain:** Checking code changes, pipeline inputs and build results for passwords, keys and other secrets left in by mistake. When set to block, the change is refused.
**Simple:** Before mailing a package, a clerk checks for a house key accidentally taped inside and refuses to ship it if found.

### Service Account / Workload Identity
**Meaning:** A non-human identity that the CI system uses to authenticate to cloud resources (e.g. Kubernetes, cloud APIs). Preferred over static keys.
**Usage:** "The GitHub Actions workflow uses OIDC federation to assume the deploy role instead of storing keys."
**Related:** identity authentication cloud, temporary credentials
**Plain:** A non-human identity that an automated build system uses to sign in to cloud services. Preferred over long-lived stored keys that could leak.
**Simple:** A delivery robot gets its own temporary badge to enter the building instead of borrowing a manager's permanent key.

### Pipeline Artifact
**Meaning:** Output artifacts generated by a CI job that are persisted and can be consumed by other jobs, downstream pipelines or deployment tools.
**Usage:** "The compiled JAR is published as a pipeline artifact and consumed by the deployment pipeline."
**Related:** build output, publish, consume, archive
**Plain:** Files a pipeline job produces and saves so other jobs, later pipelines or release tools can use them.
**Simple:** The bread a baker finishes in the morning is set aside for the sandwich maker who comes in later.

### Cache Failed
**Meaning:** When the cache key changes or the cache is corrupted the build falls back to a fresh execution without cached artifacts. This slows the pipeline.
**Usage:** "A changed checksum caused a cache miss and the dependency download took 5 minutes again."
**Related:** key, hit miss, dependency, performance
**Plain:** When the saved key changes or the saved copy is damaged, the build can't reuse earlier work and starts from scratch, which makes the pipeline slower.
**Simple:** Your prepped ingredients spoiled overnight, so you have to chop everything again before cooking, and dinner is late.

### Runner Registration
**Meaning:** The process of onboarding a self-hosted runner to a CI system, including auth tokens and labels.
**Usage:** "We registered the new self-hosted runner with the labels docker and arm64 so it only picks up relevant jobs."
**Related:** auth token labels, onboarding, pool
**Plain:** Connecting a machine you run yourself to an automated build service so it can take jobs, using a sign-up code and labels that describe it.
**Simple:** A new driver joins a delivery app, enters an invite code, and lists 'has a van' so bigger orders get sent their way.

### Pipeline Policy
**Meaning:** A set of enforced rules for all pipelines in an organization, such as required stages minimum approvals and forbidden steps.
**Usage:** "The pipeline policy requires that every deploy stage includes a manual approval before production."
**Related:** governance, compliance, policy enforcement
**Plain:** A set of rules enforced on every pipeline in an organization, such as required steps, a minimum number of approvals, and forbidden actions.
**Simple:** A school says every field trip must have a permission slip and two teachers, no matter which class runs it.

### Deprecated Builder
**Meaning:** An old or unsupported runner image or executor that is being phased out. Users are encouraged to migrate to the current version.
**Usage:** "The Java 8 runner image is deprecated; we schedule migration to Java 11 before end of support."
**Related:** end of life, migration, build image
**Plain:** An old or unsupported build environment being phased out. Users are asked to move to the current version before it goes away.
**Simple:** The office printer from years ago still works, but a sign says it's leaving next month, so use the new one.

### Build Artifact Promotion
**Meaning:** The process of moving a build artifact from a lower environment (e.g. CI artifact registry) to a higher one (e.g. production artifact registry) with provenance.
**Usage:** "We promote the verified artifact from the CI registry to the production registry using the promotion token."
**Related:** provenance, registry, elevation, release
**Plain:** Moving a finished build from a lower storage area, like the testing shelf, to a higher one used for releases, with a record of where it came from.
**Simple:** A tested cake moves from the kitchen counter to the display case, with a tag saying who baked it and when.

### Pipeline Versioning
**Meaning:** Versioning the pipeline definition itself (e.g. YAML version schema) so changes are tracked and compatible across the team.
**Usage:** "We bump the pipeline version when we add a new required stage so all teams update their definitions."
**Related:** schema version, breaking change, backward compatibility
**Plain:** Giving the pipeline's own setup file version numbers or a tracked history, so changes to it are recorded and everyone on the team stays compatible.
**Simple:** A board game's rulebook says 'Edition 3', so all players know which rules they're following.

### CI Dashboard
**Meaning:** A visual overview of pipeline health, run status and failure trends for the team or organization.
**Usage:** "The CI dashboard shows the pass rate has dropped to 92 percent this sprint."
**Related:** build health, monitoring, run status
**Plain:** A visual overview showing how a team's automated pipelines are doing: which runs passed or failed, and how failures trend over time.
**Simple:** A train station board shows which trains are on time, delayed or cancelled, and you notice one line is late every day.

### Artifact Signing
**Meaning:** Cryptographically signing build artifacts so consumers can verify authenticity and integrity. Prevents supply-chain tampering.
**Usage:** "The pipeline signs the Docker image with Cosign and the signature is verified during deployment."
**Related:** Cosign, integrity, provenance, supply-chain
**Plain:** Adding a digital signature to build results so anyone using them can check who made them and that nothing changed since. This blocks tampering along the delivery chain.
**Simple:** A jar of jam has a sealed lid with the maker's stamp; a broken seal shows someone opened it.

### Canary Deployment (CI)
**Meaning:** A CI pipeline stage that deploys a new version to a small subset of users or instances before full rollout. Verifies the release before full deployment.
**Usage:** "The canary stage promotes the build if error rates stay below 1 percent over five minutes."
**Related:** deployment strategy, blue-green, rollout
**Plain:** A pipeline step that releases a new version to a small group of users or machines first, to check it works before releasing it to everyone.
**Simple:** A café offers a new drink to five regulars before adding it to the menu, watching if they like it.

### Rolling Deployment
**Meaning:** A deployment strategy that replaces old instances with new ones incrementally, ensuring some capacity is always available. Often used by Kubernetes Deployments.
**Usage:** "The rolling update adds one pod at a time and removes one old pod so zero downtime is maintained."
**Related:** Deployment strategy, replica set, update strategy
**Plain:** Replacing old running copies of an app with new ones a few at a time, so some copies always keep serving users during the update.
**Simple:** A store replaces its checkout tills one by one, so some tills stay open the whole time.

### Blue-Green Deployment
**Meaning:** A deployment strategy that maintains two identical environments (blue and green) and shifts traffic en masse from one to the other.
**Usage:** "We spin up the green environment deploy the new version and switch the load balancer to green."
**Related:** deployment strategy, canary, traffic shift
**Plain:** Keeping two identical setups, one live and one idle. The new version goes on the idle one, then all traffic switches over at once.
**Simple:** A band sets up a second stage behind the curtain, then on cue the curtain swings and everyone watches the new stage.

### Re-creation Deployment
**Meaning:** A deployment strategy that destroys all old pods/instances and creates new ones in their place. Zero shared state is assumed.
**Usage:** "The re-creation deployment is used for the stateless web tier because it can scale down then up quickly."
**Related:** deployment strategy, destroy create, stateless
**Plain:** Stopping all old running copies of an app and then starting new ones in their place. Nothing carries over from old to new, and there is a gap while it restarts.
**Simple:** A shop closes completely, swaps out all the shelves, then reopens; customers wait outside meanwhile.

### Health Check
**Meaning:** A test (HTTP endpoint, port probe, readiness/liveness probe) that determines whether a newly deployed instance is ready to receive traffic.
**Usage:** "The pipeline waits for the health check to pass before promoting the canary to full traffic."
**Related:** readiness probe, liveness probe, deploy gate
**Plain:** A test, such as asking a web address or a network port to respond, that decides whether a newly started copy of an app is ready to receive users.
**Simple:** Before opening, a lifeguard taps the microphone and checks the whistle; only then does the pool let swimmers in.

### Rollback
**Meaning:** The process of reverting a deployment to the previous version when the new release fails or causes incidents.
**Usage:** "The automated rollback triggers when the canary error rate exceeds 5 percent within 10 minutes."
**Related:** deployment, previous release, incident recovery
**Plain:** Putting the previous version back when a new release fails or causes problems.
**Simple:** A new phone update makes the camera crash, so you reinstall last week's version and the camera works again.

### Artifact Provenance
**Meaning:** A record of where an artifact came from, how it was built and what inputs were used. Provenance supports audit and security verification.
**Usage:** "The build statement includes SBOM and attestation so the deployment pipeline can verify provenance."
**Related:** SBOM, attestation, supply chain integrity
**Plain:** A record of where a build result came from, how it was made, and what went into it. This supports audits and security checks.
**Simple:** A bottle of olive oil lists the farm, harvest date and pressing method, so buyers can trace exactly where it came from.

### Pipeline metrics (duration success rate)
**Meaning:** Quantified measurements of pipeline performance such as average duration pass rate and failure count. Used for continuous improvement.
**Usage:** "The average pipeline duration increased by 2 minutes we investigate the cause."
**Related:** build duration, success rate, performance monitoring
**Plain:** Measurements of how the pipelines perform, like average run time, how often runs pass, and how many fail. Teams use them to improve over time.
**Simple:** A runner logs every lap time and how often they finish, then sees which days they slow down.

### Failed Pipeline Notification
**Meaning:** Automatic notification (Slack email HipChat) when a pipeline run fails, often including links to logs and a summary.
**Usage:** "The pipeline sends a Slack message to the #builds channel when any job in the matrix fails."
**Related:** alert, Slack, email
**Plain:** An automatic message, like a chat or email alert, sent when a pipeline run fails, often with a link to the details and a short summary.
**Simple:** Your oven beeps and your phone pings 'cake burned', with a photo, the moment something goes wrong.

### Manual Intervention Gate
**Meaning:** A stage in the pipeline that requires explicit human approval before proceeding. Used for compliance or high-risk changes.
**Usage:** "The gate pauses the pipeline and waits for the security team to approve the deployment."
**Related:** approval, compliance, manual review
**Plain:** A pipeline step that pauses until a person explicitly approves it. Used for company rules and for risky changes.
**Simple:** Fireworks are loaded and ready, but nothing launches until the safety officer gives a thumbs up.

### Pipeline as Code Version Control
**Meaning:** Storing pipeline definitions in a version control system so changes are reviewed tested and reversible.
**Usage:** "All pipeline YAML lives in the Git repository so pull requests review every change."
**Related:** Git, commit history, code review, rollback
**Plain:** Keeping the pipeline's setup files in a tracked change history, so every change is reviewed, tested and can be undone.
**Simple:** The team's checklist lives in a shared document with history, so a bad edit can be rolled back to yesterday's version.

### Job Retry Policy
**Meaning:** Automatic re-execution of a failed job according to a configured retry count and backoff strategy. Useful for transient failures.
**Usage:** "The retry policy attempts the job three times with exponential backoff before marking it failed."
**Related:** transient failure, backoff, retry limit
**Plain:** Automatically re-running a failed job a set number of times, often waiting longer between tries. Helpful when failures are temporary glitches.
**Simple:** A phone call drops, so the phone redials, waits a bit longer, and tries again up to three times.

### Artifact Cleanup
**Meaning:** The removal of old build artifacts and logs to free disk space on runners and artifact stores. Automated cleanup prevents accumulation.
**Usage:** "The runner disk was full so we enabled automated artifact cleanup older than 30 days."
**Related:** disk space, artifact retention policy
**Plain:** Deleting old build results and logs to free storage on build machines and storage services. Automating this stops clutter piling up.
**Simple:** Every Sunday the fridge gets cleared of old leftovers so there's room for the week's groceries.

### Pipeline Concurrency Limit
**Meaning:** A global or per-project cap on how many pipeline runs can be in progress simultaneously. Prevents runner pool exhaustion.
**Usage:** "The concurrency limit is 50 so the shared runner pool does not overflow."
**Related:** runner pool, job queue, parallelism
**Plain:** A limit on how many pipeline runs can be going at once, for everyone or for one project. It keeps the shared build machines from being overwhelmed.
**Simple:** A theme park ride lets only 20 cars run at once; extra riders queue until a car comes back.

### Scheduled Pipeline
**Meaning:** A pipeline that runs on a calendar schedule (cron) rather than in response to code changes. Used for nightly builds regression runs and reporting.
**Usage:** "The nightly scheduled pipeline runs the integration test suite at 01:00 every day."
**Related:** cron, trigger, schedule
**Plain:** A pipeline that runs at set times on a calendar instead of when code changes. Used for nightly builds, repeat checks for old bugs, and reports.
**Simple:** A dishwasher set to run at midnight every night, whether or not anyone added dishes that day.

### Pipeline Security Scan
**Meaning:** A dedicated step in the CI pipeline that runs static analysis dynamic analysis and dependency vulnerability scanning before the build artifact is promoted.
**Usage:** "The pipeline security scan failed because a transitive dependency has a CVE."
**Related:** dependency scanning, vulnerability management
**Plain:** A dedicated pipeline step that checks the code, the running app and the outside libraries it uses for known security problems, before the build moves forward to release.
**Simple:** Before a toy ships, an inspector checks its parts, tries it out, and confirms no supplier part is on a recall list.

### Artifact Retention Policy
**Meaning:** A defined rule that specifies how long build artifacts are retained before automatic deletion. Balances disk usage against the need to recover failed builds.
**Usage:** "The artifact retention policy keeps successful builds for 14 days and failed builds for 7 days."
**Related:** disk space, artifact cleanup, recovery
**Plain:** A rule stating how long build results are kept before automatic deletion. It balances storage space against needing old builds to recover from failures.
**Simple:** A camera keeps security footage for 30 days, then deletes it, long enough to check any incident that comes up.

### CI/CD Tool
**Meaning:** The software platform that orchestrates builds tests and deployments (e.g. Jenkins GitLab CI GitHub Actions CircleCI Bamboo).
**Usage:** "We migrated from Jenkins to GitHub Actions to reduce runner management overhead."
**Related:** build orchestration, pipeline execution
**Plain:** The software that runs and coordinates a project's automated builds, tests and releases. Several well-known products fill this role.
**Simple:** An orchestra conductor signals each section when to play, so the whole piece runs in order from start to finish.

### Runner Pool
**Meaning:** The set of available execution entities that can pick up jobs. A shared pool is managed by the CI provider; a private pool is self-managed.
**Usage:** "The runner pool has 100 slots; during peak hours jobs queue until a runner becomes available."
**Related:** shared runner, private runner, capacity
**Plain:** A runner pool is the group of machines ready to take build and test jobs. The service may share its own pool, or a team may run a private one.
**Simple:** A taxi rank has ten cars. Each new passenger takes the next free car; when all are out, people wait in line.

### Pipeline Template
**Meaning:** A reusable pipeline definition that can be instantiated for multiple projects or services, often with parameters to customize behavior.
**Usage:** "We use a pipeline template so every service gets the same lint and test steps without duplication."
**Related:** reuse, parameters, pipeline definition
**Plain:** A pipeline template is one shared set of build and test steps that many projects reuse. Each project can fill in a few settings to adjust it.
**Simple:** A school hands every class the same field-trip checklist. Each teacher just writes in their own bus time and lunch spot.

### Artifact Publishing
**Meaning:** The act of making a build artifact available to downstream systems, such as pushing a Docker image to a registry or publishing a npm package.
**Usage:** "The final step in the pipeline publishes the npm package to the public registry."
**Related:** artifact registry, distribution, build artifact
**Plain:** Artifact publishing is the step that makes a finished build available to others, for example uploading a packaged library to a public catalog where other projects can download it.
**Simple:** A baker boxes a finished cake and puts it on the shop shelf, where customers can now pick it up.

### GitOps Pipeline
**Meaning:** A CI/CD approach where the desired state is stored in Git and a controller continuously reconciles the actual state to match. Applications and infrastructure are deployed via pull requests.
**Usage:** "We use Argo CD in a GitOps pipeline so every merge triggers a controlled deployment."
**Related:** GitOps, Argo CD, continuous deployment
**Plain:** In a GitOps pipeline, the wanted setup is written in a shared code history. A helper program keeps changing the live system to match, and changes go in through reviewed requests.
**Simple:** The team's seating chart lives on the wall. Someone changes the chart after approval, and a helper keeps moving chairs until the room matches.

### Pipeline Dry-Run
**Meaning:** A preview mode that validates the pipeline configuration before actual execution, catching syntax errors and missing resources early.
**Usage:** "We run a dry-run of the GitHub Actions workflow locally with act to catch syntax errors before pushing."
**Related:** validation, preview, syntax check
**Plain:** A pipeline dry-run checks the build-and-test setup without really running it. Typos and missing pieces show up before any real work starts.
**Simple:** Before a road trip, you trace the route on the map and notice a closed bridge before leaving the driveway.

### GitHub Actions
**Meaning:** The CI/CD and automation service built into GitHub, where YAML workflow files in .github/workflows define jobs triggered by repository events, running on hosted or self-hosted runners and reusing community actions.
**Usage:** "Add a GitHub Actions workflow that runs the tests on every pull request and blocks merging on failure."
**Related:** continuous integration (CI), workflow, runner, YAML
**Plain:** A feature of the code-hosting site GitHub that automatically runs tasks, like testing and publishing code, whenever something changes in a project.
**Simple:** Like a mailroom rule: every time a new parcel arrives, staff automatically check it, label it and send it on.

### Jenkins (Jenkinsfile)
**Meaning:** A long-established open-source, self-hosted automation server for CI/CD, extended through a large plugin ecosystem. Pipelines are defined as code in a Jenkinsfile using a Groovy-based declarative or scripted syntax.
**Usage:** "The deploy stage lives in the Jenkinsfile, so change it there instead of clicking in the Jenkins UI."
**Related:** continuous integration (CI), pipeline, Agent, build server
**Plain:** A free tool a team runs on its own servers that automatically builds, tests and releases software, following steps written in a file called a Jenkinsfile.
**Simple:** A tireless factory foreman who follows the written checklist every time a new batch of parts arrives.

### dark launch
**Meaning:** Deploying new code to production and running it on real traffic while its results are hidden from users, often via feature flags or shadow requests. It tests performance and correctness at scale before the visible release.
**Usage:** "We dark launched the new ranking service, so it scores real queries but users still see the old results."
**Related:** feature flag (feature toggle, flipper, flip), canary release, shadow traffic
**Plain:** Putting a new feature live but hidden, so it runs on real usage behind the scenes before anyone sees it.
**Simple:** A new chef cooks every order in the back for a week, but customers still get the old chef's plates.

### deploy key
**Meaning:** An SSH key granted access to a single repository, usually read-only, so a server or automation can clone or pull it without using a personal account's credentials.
**Usage:** "Give the build box a read-only deploy key instead of someone's personal SSH key."
**Related:** SSH (Secure Shell), Client secret, Service Account / Workload Identity
**Plain:** A digital key that opens just one code project, often only for reading. Machines use it so they don't borrow a person's login.
**Simple:** A spare key that opens only the garden shed, handed to the gardener instead of your house keys.

### DORA metrics (four key metrics)
**Meaning:** Four delivery measures from the DevOps Research and Assessment program: deployment frequency, lead time for changes, change failure rate and time to restore service. Together they gauge both speed and stability of software delivery.
**Usage:** "Our DORA metrics show we deploy daily, but the change failure rate is creeping up."
**Related:** MTTR (mean time to repair/recovery), CI/CD pipeline (pipeline, delivery pipeline), Error Budget
**Plain:** Four numbers teams track to see how fast and how safely they ship software: how often, how quickly, how often it breaks, and how fast they fix it.
**Simple:** A bakery tracking how often it bakes, how long an order takes, how many loaves burn and how fast it recovers.

### ephemeral runner (just-in-time runner)
**Meaning:** A CI runner created fresh for a single job and destroyed when the job ends, so no files, credentials or caches leak between builds and every job starts from a clean state.
**Usage:** "Switch the release jobs to ephemeral runners so a compromised build can't poison the next one."
**Related:** Runners / Agents, Runner Pool, immutable infrastructure
**Plain:** A temporary build machine made for one task and thrown away afterwards. Each task gets a clean machine with nothing left over from before.
**Simple:** A fresh paper cup for every customer instead of rinsing and reusing the same mug.

### GitLab CI/CD (.gitlab-ci.yml)
**Meaning:** GitLab's built-in continuous integration and delivery system, configured by a .gitlab-ci.yml file in the repository that defines stages and jobs executed by GitLab runners on each push or merge request.
**Usage:** "Add a lint job to the test stage in .gitlab-ci.yml so it runs on every merge request."
**Related:** GitHub Actions, CI/CD pipeline (pipeline, delivery pipeline), Runners / Agents
**Plain:** The automatic build-and-test system that comes with GitLab. A settings file in the project tells it which steps to run every time code changes.
**Simple:** A recipe card taped inside the kitchen that tells the staff exactly what to cook whenever a new order arrives.

### CI/CD variables (pipeline secrets)
**Meaning:** Named values, often secrets such as tokens and passwords, stored in the CI system's settings and injected into jobs as environment variables, with masking to hide them from logs and protection to limit them to trusted branches.
**Usage:** "Store the registry token as a masked, protected CI variable, not in the YAML."
**Related:** Environment variable (secret handling), hardcoded secrets, Dynamic secrets
**Plain:** Passwords and settings kept safely by the build system and handed to each build step when it runs. They are hidden in logs so nobody sees them.
**Simple:** A hotel safe that opens only for staff on duty, instead of a key taped under the doormat.

### preview environment (ephemeral environment, review app)
**Meaning:** A short-lived deployment created automatically for a pull request so reviewers can test the change on a real URL, then torn down when the request is merged or closed.
**Usage:** "Check the preview environment link on the PR before approving the checkout redesign."
**Related:** staging environment (staging, pre-production, preprod), CI/CD pipeline (pipeline, delivery pipeline), feature flags
**Plain:** A temporary copy of the website or app built just for one proposed change, so people can try it before it goes live. It is deleted afterwards.
**Simple:** A show home built to let buyers walk through a design before the real houses are built.

### progressive delivery
**Meaning:** Releasing a change to a growing share of users in controlled steps, using canaries, feature flags or traffic splitting, with automated metric checks that promote or roll back the release.
**Usage:** "With progressive delivery the rollout stops itself at 5% if error rates jump."
**Related:** canary release, feature flags, Canary analysis, Blue-Green Deployment
**Plain:** Rolling out a new version to a few users first, then more and more, while watching for problems. If something goes wrong, it stops and undoes the change.
**Simple:** Opening a new road one lane at a time, watching traffic before opening the next.

### self-hosted runner
**Meaning:** A CI runner that executes jobs on machines you operate, rather than the vendor's hosted fleet, used for special hardware, private network access or cost control, at the price of maintaining and securing it.
**Usage:** "GPU tests run on a self-hosted runner because the hosted ones have no GPUs."
**Related:** Runners / Agents, ephemeral runner (just-in-time runner), Runner Pool
**Plain:** A build machine that your team owns and runs, instead of borrowing one from the build service. You get more control but must look after it.
**Simple:** Cooking in your own kitchen instead of a rented one: your tools, your rules, your cleaning.

### SLSA (Supply-chain Levels for Software Artifacts)
**Meaning:** A security framework defining increasing levels of build integrity, based on verifiable provenance, hardened build platforms and tamper resistance, so consumers can check that an artifact was built from the expected source by the expected process.
**Usage:** "We hit SLSA level 3 once the build ran on an isolated runner and signed its provenance."
**Related:** provenance (build provenance), SBOM (software bill of materials), supply chain security (software supply chain, SBOM)
**Plain:** A graded checklist that proves software was built honestly from the right source code. Higher levels mean it is harder for anyone to tamper with the build.
**Simple:** Food safety grades on a restaurant door: higher grades mean stricter checks on how meals are made.

### pinning actions to a commit SHA
**Meaning:** Referencing third-party CI actions by full commit hash instead of a movable tag such as v4. In several supply chain attacks tags were redirected to malicious code that read secrets from the build. Update bots can keep the hashes current.
**Usage:** "Pin that action to a commit SHA, whoever controls the tag controls our release token."
**Related:** GitHub Actions, Secret Scanning, dependency update bot, SLSA
**Plain:** You refer to one exact, unchangeable version of outside code instead of a label that can be moved.
**Simple:** Ordering by serial number, because a label on the shelf can be swapped overnight.

### reusable workflow and composite action
**Meaning:** Two ways to share CI logic. A reusable workflow is called as a whole and brings its own jobs and runners, while a composite action bundles several steps into one step inside an existing job.
**Usage:** "Three repos share only the setup steps, so make it a composite action, not a reusable workflow."
**Related:** GitHub Actions, Pipeline Template, Job, Pipeline as Code
**Plain:** Repeated build steps are stored once and used by many projects.
**Simple:** A composite action is a sauce you add to your dish, a reusable workflow is a complete delivered meal.

### OIDC cloud login in CI (keyless deployment)
**Meaning:** Letting a pipeline exchange a signed identity token for short-lived cloud credentials, so no permanent access key is stored in CI. The trust rule must check repository and branch, or other pipelines on the same platform could use the role.
**Usage:** "Delete the stored access key, the deploy job now signs in to the cloud over OIDC."
**Related:** OIDC federation, Assume role / STS, CI/CD variables, Temporary credentials
**Plain:** The build system proves who it is and gets access for a few minutes instead of owning a permanent key.
**Simple:** Showing your ID for a visitor badge that expires at noon, instead of keeping a copied key.

### service container (CI database container)
**Meaning:** A helper container such as a database that the CI system starts next to a job and removes afterwards. It gives integration tests a real, clean dependency. Without a health check, tests may start before the database is ready.
**Usage:** "Run the tests against Postgres in a service container instead of mocking the queries."
**Related:** GitHub Actions, GitLab CI/CD, integration test, container healthcheck
**Plain:** For the duration of a test, a fresh database is started beside it and thrown away afterwards.
**Simple:** A practice dummy for a first aid course, clean for each class.

### Tekton and Argo Workflows (Kubernetes-native pipelines)
**Meaning:** Pipeline engines that define steps as Kubernetes objects and run each task in a pod. Tekton focuses on CI/CD building blocks, and Argo Workflows is also popular for data and machine learning jobs. Passing files between steps needs a shared volume or artifact store.
**Usage:** "The training pipeline already runs in the cluster, so Argo Workflows is the natural fit."
**Related:** CRD, Pod, CI/CD Tool, Argo CD
**Plain:** Work steps run one after another as small programs directly in the cluster.
**Simple:** A factory line where each station is a pop-up booth that disappears once its step is done.

### Argo Rollouts and Flagger (progressive delivery controllers)
**Meaning:** Kubernetes controllers that shift traffic to a new version step by step, compare metrics such as error rate, and go back automatically when they worsen. The result is only as good as the metric, and low traffic gives no meaningful comparison.
**Usage:** "Argo Rollouts stopped the canary at 20 percent because the error rate doubled."
**Related:** progressive delivery, Canary Deployment, Rollback, Deployment
**Plain:** A new version gets visitors little by little. If errors rise, the old one takes over again by itself.
**Simple:** Testing bath water with a toe, then a foot, and pulling back if it burns.

### pipeline (CI/CD pipeline, delivery pipeline)
**Meaning:** An automated chain of stages and jobs that takes a commit through building, testing and packaging to a running release. It is usually defined in a file in the repository, and a failing step stops whatever depends on it. CI stands for continuous integration, CD for continuous delivery or deployment.
**Usage:** "The pipeline failed at the test stage, so nothing got deployed."
**Related:** continuous integration (CI), pipeline artifact, quality gate, needs (job dependency, pipeline DAG)
**Plain:** A pipeline is a list of steps a computer runs by itself every time the code changes, from checking it to putting it online.
**Simple:** A car wash: the car moves from soap to rinse to drying in a fixed order, and if one station breaks, it goes no further.

### continuous integration (CI)
**Meaning:** The practice of merging everyone's work into the shared branch often, with a server that builds and tests every push or pull request automatically. Problems surface within minutes of the change that caused them, while it is still small and fresh in the author's mind.
**Usage:** "CI caught that my change broke the login tests before anyone else pulled it."
**Related:** pipeline (CI/CD pipeline, delivery pipeline), trunk-based development, broken build, build server
**Plain:** Continuous integration, or CI, means every change is quickly combined with everyone else's and checked by a computer, so mistakes are found early.
**Simple:** Tasting the soup after each ingredient goes in, so you know right away which one made it too salty.

### continuous delivery
**Meaning:** A way of working where every change that passes the pipeline produces a package that is ready to release at any time. The step into production is still started by a person, who decides when it happens.
**Usage:** "We do continuous delivery: the build sits in staging, and product decides when to press the button."
**Related:** continuous deployment, continuous integration (CI), manual intervention gate, staging environment (pre-production)
**Plain:** The software is always kept in a state where it could go live today. Someone still chooses the moment and clicks to release it.
**Simple:** A bakery order boxed and waiting on the counter. It's completely ready, but it leaves only when someone says to send it.

### continuous deployment
**Meaning:** Every change that passes the automated checks goes to production on its own, with no manual approval step. It relies on good tests, monitoring and a quick way to switch off or undo a bad change.
**Usage:** "With continuous deployment, your merge is live about ten minutes later, so don't merge and leave for the day."
**Related:** continuous delivery, feature flag (feature toggle), canary analysis, roll forward
**Plain:** As soon as a change passes all the automatic checks, real users get it. Nobody has to press a release button.
**Simple:** A factory conveyor where every item that passes inspection drops straight into the delivery truck without anyone signing it off.

### build (CI build)
**Meaning:** One pipeline run's work of turning a specific commit into tested, packaged output on a clean machine. Teams also use the word for the result, and say a build passed or failed to describe the whole run.
**Usage:** "Can you restart the build? It died while downloading packages, not because of our code."
**Related:** build log, pipeline artifact, build server, build number
**Plain:** A build is one round where a computer takes the current code, puts it together, checks it and reports whether that worked.
**Simple:** Assembling one piece of furniture from the latest instructions, then testing whether it wobbles before it counts as done.

### build server
**Meaning:** A dedicated machine or service that runs builds and tests for the whole team in a controlled environment. Results then don't depend on what happens to be installed on one developer's laptop.
**Usage:** "It compiles for me but fails on the build server, so I probably have a library installed that it doesn't."
**Related:** hosted runner (cloud runner), Jenkins controller and agent, runner image, reproducible build
**Plain:** A build server is a shared computer whose job is to assemble and test the software the same way for everyone.
**Simple:** An official scale at a market: whatever your kitchen scale says at home, this one's reading is the one that counts.

### build log
**Meaning:** The line-by-line output of a CI job, showing each command that ran and what it printed. It is the first place to look when a pipeline fails, and the real error is often well above the last line.
**Usage:** "Scroll up in the build log, the exit code at the bottom doesn't tell you which test broke."
**Related:** build (CI build), secret masking, pipeline timeout (job timeout)
**Plain:** A build log is the diary the computer writes while assembling and testing the software. When something breaks, it tells you where.
**Simple:** The flight recorder of a build: after a crash you read back what happened just before it.

### build number
**Meaning:** A counter that the CI system increases with each pipeline run, used to tell runs and their artifacts apart. It identifies when something was built, but on its own says nothing about what changed or which version users get.
**Usage:** "Put the build number in the image tag so we can find the run that produced it."
**Related:** image tagging scheme (commit SHA tag), release tag (Git tag), pipeline artifact
**Plain:** A build number is a running number given to each automated assembly of the software, so people can say which one they mean.
**Simple:** The ticket number from a dispenser at a counter: each visitor gets the next one, and it only tells you the order.

### build status badge
**Meaning:** A small image, typically at the top of a README, that shows whether the latest pipeline run on a branch passed or failed. The CI service generates it, so it updates without anyone editing the file.
**Usage:** "The badge has been red for a week and nobody noticed, so let's add a notification too."
**Related:** green build and red build, broken build, pipeline (CI/CD pipeline, delivery pipeline)
**Plain:** A status badge is a little label on a project's front page that shows at a glance whether the software currently passes its checks.
**Simple:** The occupied or free sign on a door: you see the current state without going in.

### green build and red build
**Meaning:** Everyday words for a pipeline run that passed (green) or failed (red), after the colors CI tools show. A green build only means the configured checks passed, not that the software is free of bugs.
**Usage:** "Don't merge on a red build, even if you're sure the failure isn't yours."
**Related:** broken build, build status badge, flaky test (flaky pipeline), branch protection (required status checks)
**Plain:** Green means the automatic checks passed. Red means at least one of them failed and someone should look.
**Simple:** A traffic light for code: green lets the change continue, red stops it until the problem is cleared.

### broken build
**Meaning:** A state where the main branch no longer builds or passes its tests. It blocks others from merging and releasing, so teams usually fix or revert the offending change before doing anything else.
**Usage:** "I broke the build on main, reverting now and I'll fix it on my branch."
**Related:** green build and red build, merge queue (merge train), branch protection (required status checks), roll forward
**Plain:** The shared version of the code no longer works, so everyone who depends on it is stuck until it is repaired.
**Simple:** A stalled car in a single-lane tunnel: until it's moved, nobody behind it gets through.

### flaky test (flaky pipeline)
**Meaning:** A test or job that passes on one run and fails on another with the same code, often because of timing, test order, shared state or an unreliable network. It trains people to rerun failures without reading them, which hides real bugs.
**Usage:** "That one's flaky, but please open a ticket instead of just hitting rerun again."
**Related:** green build and red build, test splitting (test sharding), integration test stage
**Plain:** A flaky test is a check that sometimes passes and sometimes fails although nothing changed, so you can't trust its answer.
**Simple:** A smoke alarm that goes off at random: soon people ignore it, including the day there's a real fire.

### software deployment (deploying, shipping to production)
**Meaning:** Putting a specific version of software onto servers, a cluster or a platform so that it runs there. It covers copying or pulling the artifact, applying configuration, starting it and checking that it is healthy.
**Usage:** "The deployment is done on two of the four servers, the others still run the old version."
**Related:** release, zero-downtime deployment, deployment script, environment (dev, staging, prod)
**Plain:** Deploying means installing a new version of the software on the computers that run it, so it can actually be used.
**Simple:** Moving a new play from the rehearsal room onto the stage where it will be performed.

### release
**Meaning:** A specific version made available to users, often with a version number and notes. It is separate from deployment: code can already run in production while hidden behind a switch, and counts as released only when users can reach it.
**Usage:** "It's deployed already, we release it Thursday by turning the flag on."
**Related:** software deployment (deploying, shipping to production), feature flag (feature toggle), changelog (release notes), release candidate (RC)
**Plain:** A release is the moment a new version or feature becomes available to the people who use the software.
**Simple:** A shop can have the new phone in its storeroom for days. It's released when customers are allowed to buy it.

### environment (dev, staging, prod)
**Meaning:** A separate running copy of a system with its own configuration, data and access rules. Typical ones are development for trying things, staging for checking a release and production for real users.
**Usage:** "Does the bug happen in every environment or only in prod?"
**Related:** staging environment (pre-production), production (prod, live), configuration injection at deploy time
**Plain:** An environment is one complete copy of the system. Teams keep several so they can experiment in one without harming the one customers use.
**Simple:** A training field, a friendly match and the cup final: same game, different consequences when something goes wrong.

### staging environment (pre-production)
**Meaning:** An environment set up to resemble production as closely as practical, where a release is deployed and checked before going live. Differences in data volume, traffic or configuration decide which problems it can't catch.
**Usage:** "It passed on staging, but staging has a hundred rows and prod has ten million."
**Related:** production (prod, live), environment (dev, staging, prod), smoke test (post-deploy check)
**Plain:** Staging is a near-copy of the live system used for a last check before real users see the new version.
**Simple:** A dress rehearsal with full costumes and lights but no audience yet.

### production (prod, live)
**Meaning:** The environment that real users and real data depend on. Access is restricted, changes go through the pipeline and review, and failures there have actual consequences.
**Usage:** "Double-check which terminal you're in, that one is connected to prod."
**Related:** staging environment (pre-production), environment (dev, staging, prod), change failure rate, deployment window
**Plain:** Production is the live system that people actually use. Mistakes made there affect them directly.
**Simple:** The difference between a flight simulator and a plane full of passengers: production is the plane.

### quality gate
**Meaning:** An automatic rule in a pipeline that stops a change unless measured values meet a threshold, such as minimum test coverage or no new serious security findings. No person decides in the moment, the numbers do.
**Usage:** "The quality gate blocked the merge because coverage on the new code is too low."
**Related:** manual intervention gate, lint stage, SAST (static application security testing), branch protection (required status checks)
**Plain:** A quality gate is an automatic checkpoint. If the change doesn't meet the agreed standard, it can't move on.
**Simple:** The height bar at a roller coaster: you measure up or you don't ride, and there's no discussion.

### smoke test (post-deploy check)
**Meaning:** A small, fast set of checks run right after a deployment to confirm the service starts, responds and can do its most important actions. A failure usually halts the rollout or triggers a rollback.
**Usage:** "The smoke test only hits the health endpoint, add a login and one read from the database."
**Related:** software deployment (deploying, shipping to production), canary analysis, integration test stage
**Plain:** A smoke test is a quick check after installing a new version to see that nothing is obviously broken.
**Simple:** After replacing a light fixture you flip the switch once to see that it turns on, before putting the ladder away.

### integration test stage
**Meaning:** A pipeline stage that tests the application together with real dependencies such as a database or message queue, often started as temporary containers for the job. It is slower than unit tests and usually runs after them.
**Usage:** "The integration stage spins up Postgres, runs the migrations and then hits the API."
**Related:** lint stage, flaky test (flaky pipeline), smoke test (post-deploy check), test splitting (test sharding)
**Plain:** This step checks that the parts of the system work together, not only each one on its own.
**Simple:** A lamp, a bulb and a socket can each be fine. Only plugging them together shows whether you get light.

### lint stage
**Meaning:** An early, quick pipeline job that checks code style, likely mistakes and configuration files without running the program. Putting it first gives feedback in seconds and avoids spending runner time on expensive tests for broken input.
**Usage:** "Lint failed on an indentation error in the YAML, so the tests never even started."
**Related:** fail fast, quality gate, hadolint (Dockerfile linter), integration test stage
**Plain:** A lint step reads the code for sloppy or suspicious spots before the slower tests begin.
**Simple:** Proofreading a letter for typos before paying to send it by courier.

### fail fast
**Meaning:** A CI setting or habit of stopping as soon as one thing fails, for example canceling the remaining jobs of a matrix. It saves runner time and gives quicker feedback, but hides whether the other combinations would also have failed.
**Usage:** "Turn off fail fast for now, I want to see which operating systems are actually affected."
**Related:** lint stage, pipeline timeout (job timeout), CI minutes (build minutes)
**Plain:** When one of several checks fails, the rest are stopped right away so no more time is wasted.
**Simple:** If the first test cake shows the batter has no eggs, you don't bother baking the other five trays.

### path filter
**Meaning:** A trigger condition that runs a workflow or job only when files matching certain paths changed. It saves time, but a required check that never starts can leave a pull request waiting forever if the CI system doesn't report it as skipped.
**Usage:** "Add a path filter so a docs-only change doesn't rebuild the whole backend."
**Related:** monorepo CI, skip ci ([skip ci]), pipeline expression (if condition)
**Plain:** A path filter tells the automation to run only when files in certain folders were changed.
**Simple:** A motion sensor that lights only the hallway someone walks into, not the whole house.

### monorepo CI
**Meaning:** Pipeline setup for a repository holding many projects, where each change should build and test only what it affects, including projects that depend on changed shared code. It usually relies on a dependency graph and caching.
**Usage:** "Our monorepo CI noticed the shared library changed and tested all six services that import it."
**Related:** path filter, remote build cache, incremental build, test splitting (test sharding)
**Plain:** When many programs live in one code collection, the automation works out which ones a change touches and checks only those.
**Simple:** Fixing one pipe in an apartment block, you test the flats fed by that pipe, not every tap in the building.

### test splitting (test sharding)
**Meaning:** Dividing one test suite across several runners that work in parallel, ideally balanced by past test durations. Total compute stays about the same or grows slightly, while the time you wait drops.
**Usage:** "We split the end-to-end tests into four shards and the pipeline went from forty minutes to twelve."
**Related:** flaky test (flaky pipeline), hosted runner (cloud runner), CI minutes (build minutes), integration test stage
**Plain:** The tests are shared out among several computers that run them at the same time, so you get the result sooner.
**Simple:** Four people each grading a quarter of the exams instead of one person grading the whole stack.

### build queue (queued job)
**Meaning:** The list of CI jobs waiting because no suitable runner is free or a concurrency limit has been reached. A job stuck there can also mean that no runner matches its label at all.
**Usage:** "My job has been queued for twenty minutes, is the GPU runner down?"
**Related:** runner label (runner tag), hosted runner (cloud runner), merge queue (merge train)
**Plain:** A build queue is the waiting line for automated jobs when all the machines that could run them are busy.
**Simple:** Waiting at a laundromat until a washing machine of the right size becomes free.

### pipeline timeout (job timeout)
**Meaning:** A maximum run time after which the CI system cancels a job or pipeline. It stops hung commands from occupying runners and consuming paid minutes, and should be set well above the normal duration.
**Usage:** "Set a fifteen minute job timeout, that test hung all night and ate our minutes."
**Related:** CI minutes (build minutes), fail fast, function timeout
**Plain:** A time limit for automated work. If a job takes far too long, it is stopped.
**Simple:** A washing machine that switches itself off after three hours, in case a cycle gets stuck and would otherwise run all night.

### CI minutes (build minutes)
**Meaning:** The runner time that a hosted CI service counts against your plan. Plans often include an allowance and charge beyond it, and larger machines or some operating systems can count at a higher rate.
**Usage:** "We burned through the CI minutes halfway through the month because every push runs the macOS jobs."
**Related:** hosted runner (cloud runner), path filter, pipeline timeout (job timeout)
**Plain:** Hosted services measure how long their computers work for you. Past the included amount, you pay more.
**Simple:** A phone plan with included call minutes: short calls barely matter, but leaving the line open all day gets expensive.

### hosted runner (cloud runner)
**Meaning:** A machine provided and maintained by the CI vendor that picks up your jobs, usually a fresh virtual machine or container that is discarded afterward. You manage nothing, but have limited control over hardware and network.
**Usage:** "On hosted runners nothing survives between jobs, so cache your dependencies explicitly."
**Related:** runner image, runner label (runner tag), CI minutes (build minutes), build server
**Plain:** A hosted runner is a rented computer the service hands you for one job and wipes afterward.
**Simple:** A hotel room: cleaned before you arrive, and anything you leave behind is gone after checkout.

### runner label (runner tag)
**Meaning:** A name attached to runners that jobs request in order to be scheduled on a machine with the right operating system, architecture or hardware. GitHub Actions calls these labels, while GitLab calls them tags.
**Usage:** "Add the gpu label to that job, otherwise it lands on a normal runner and fails."
**Related:** hosted runner (cloud runner), build queue (queued job), runner image
**Plain:** A runner label is a sticker that says what a machine can do, so each job is sent to one that fits.
**Simple:** A moving company sends the truck marked "piano lift" to the job that involves a piano.

### runner image
**Meaning:** The disk or container image a CI job starts on, including the operating system and preinstalled tools. Vendors update their images regularly, so a pipeline can break although the repository didn't change.
**Usage:** "The new runner image ships a newer compiler, pin the version in the workflow."
**Related:** hosted runner (cloud runner), reproducible build, latest tag
**Plain:** A runner image is the prepared setup of the computer that runs your automated jobs, with the tools already on it.
**Simple:** A rental kitchen that comes stocked: handy, until the owner swaps your favorite pan for a different one.

### Docker-in-Docker (DinD)
**Meaning:** Running a separate Docker daemon inside a container, typically so a CI job that is itself containerized can build and run images. It usually needs privileged mode, which weakens isolation from the host.
**Usage:** "We dropped Docker-in-Docker and build with a rootless builder, so the job no longer needs privileged mode."
**Related:** Docker Engine (dockerd), registry cache (cache-to, cache-from), non-root container
**Plain:** It means running the container tool inside a container. It works for building software packages, but it loosens the safety walls around the job.
**Simple:** Setting up a small workshop inside a rented workshop, which only works if the landlord hands you the master keys.

### workflow_dispatch (manual trigger)
**Meaning:** A GitHub Actions event that lets a workflow be started by hand from the web interface, CLI or API, optionally with input values. The button appears only once the workflow file with this trigger is on the default branch.
**Usage:** "Add workflow_dispatch with an environment input so we can redeploy without pushing a dummy commit."
**Related:** cron syntax in CI (schedule trigger), GitHub environment (deployment environment), pipeline expression (if condition)
**Plain:** It adds a "run now" button to an automated process, with optional fields to fill in before starting.
**Simple:** A sprinkler system that normally runs on its own but also has a manual start switch.

### GITHUB_TOKEN
**Meaning:** A credential that GitHub Actions creates automatically for each job, scoped to the repository running the workflow and expiring when the job ends. Its permissions can be narrowed or widened in the workflow, within the limits the repository or organization allows.
**Usage:** "You don't need a personal token to comment on the pull request, GITHUB_TOKEN can do that."
**Related:** workflow permissions (permissions: block), secret masking, actions/checkout
**Plain:** A temporary pass the automation gets for each run, so it can work with its own project without anyone's password.
**Simple:** A visitor badge printed for one visit that opens certain doors and stops working when you leave.

### workflow permissions (permissions: block)
**Meaning:** The part of a GitHub Actions workflow that sets what the job token may read or write, per area such as contents, packages or pull requests. Once any permission is listed, the unlisted ones become none.
**Usage:** "The push to the registry gets a 403, add packages: write to the permissions block."
**Related:** GITHUB_TOKEN, pull_request_target, GitHub Container Registry (GHCR)
**Plain:** A short list in the automation file that says what the job is allowed to touch. Giving it as little as possible limits damage.
**Simple:** Handing a house sitter only the front door key, not the keys to the car and the safe.

### pull_request_target
**Meaning:** A GitHub Actions event that runs the workflow from the base repository, with access to its secrets and possibly a write token, even for pull requests from forks. Checking out and executing the contributor's code in it lets an outsider take over those privileges.
**Usage:** "This labeler uses pull_request_target, make sure it never builds the fork's code."
**Related:** GITHUB_TOKEN, workflow permissions (permissions: block), supply chain attack (CI/CD compromise)
**Plain:** A special trigger that gives outside contributions a process with real powers. Used carelessly, a stranger's code can get at secrets.
**Simple:** Letting a visitor hand you a note is fine. Letting them write instructions that your key-holding staff carry out is not.

### actions/checkout
**Meaning:** The official GitHub action that fetches the repository into the runner's workspace so later steps can use the files. By default it fetches only the latest commit, so steps that need history or tags must set fetch-depth.
**Usage:** "The version script finds no tags because actions/checkout did a shallow clone."
**Related:** GITHUB_TOKEN, GitHub Actions marketplace, release tag (Git tag)
**Plain:** A ready-made step that copies your project's code onto the machine that is about to work on it.
**Simple:** Before a painter can start, someone has to bring the furniture into the workshop. This step brings the code in.

### needs (job dependency, pipeline DAG)
**Meaning:** The keyword that makes a job wait for other jobs to finish successfully before it starts. The declared dependencies form a directed acyclic graph (DAG), and jobs with no path between them can run in parallel.
**Usage:** "Deploy needs build and test, but build and lint can run side by side."
**Related:** pipeline (CI/CD pipeline, delivery pipeline), pipeline expression (if condition), fail fast
**Plain:** You state which steps must be done first. The system then works out the order and runs independent steps at once.
**Simple:** When getting dressed, socks must go on before shoes, but your hat can go on at any time.

### pipeline expression (if condition)
**Meaning:** A condition written in the pipeline file that is evaluated to decide whether a job or step runs, using values such as the branch, event or earlier results. In GitHub Actions a skipped step shows as skipped rather than failed.
**Usage:** "Add an if condition so the publish step only runs on tags."
**Related:** needs (job dependency, pipeline DAG), path filter, workflow_dispatch (manual trigger)
**Plain:** A small rule such as "only do this on the main version" that tells the automation whether to carry out a step.
**Simple:** A thermostat that turns on the heater only if the room is colder than the set value.

### GitHub Actions marketplace
**Meaning:** The catalog on GitHub of reusable actions that workflows can call by repository name and version. Third-party actions run with your job's access, so teams review them and pin them to a full commit SHA.
**Usage:** "There's an action for that in the marketplace, but check who maintains it before we add it."
**Related:** actions/checkout, supply chain attack (CI/CD compromise), workflow permissions (permissions: block)
**Plain:** A shop shelf of ready-made automation steps that others published. You can plug them into your own process instead of writing them.
**Simple:** Borrowing a power tool from a stranger saves effort, but you check it before letting it loose in your house.

### merge queue (merge train)
**Meaning:** A system that lines up approved pull or merge requests and tests each one combined with the changes ahead of it before it lands on main. This prevents two changes that pass separately from breaking the branch together. GitLab calls it a merge train.
**Usage:** "Just add it to the merge queue, it'll retest against whatever goes in before yours."
**Related:** branch protection (required status checks), broken build, trunk-based development
**Plain:** Finished changes wait in line and are each checked together with those in front before joining the main code.
**Simple:** Cars boarding a ferry one at a time, with the weight rechecked including everything already aboard.

### branch protection (required status checks)
**Meaning:** Repository rules that restrict how an important branch can change, for example requiring reviews and passing CI checks and blocking force pushes or direct pushes. It turns team agreements into something the server enforces.
**Usage:** "You can't push straight to main, branch protection wants a review and a green pipeline."
**Related:** merge queue (merge train), green build and red build, manual intervention gate
**Plain:** A lock on the main copy of the code: changes get in only after they are checked and approved.
**Simple:** A shared recipe binder where a new page goes in only after someone else has cooked it and signed off.

### trunk-based development
**Meaning:** A branching style where everyone integrates into one main branch, the trunk, at least daily through very short-lived branches or direct commits. Unfinished work is hidden behind feature flags, and releases are tagged or branched from trunk.
**Usage:** "We moved to trunk-based development, so no more branches that live for three weeks."
**Related:** continuous integration (CI), feature flag (feature toggle), release branch, merge queue (merge train)
**Plain:** Everyone adds their work to the same main line in small pieces every day, instead of working apart for weeks.
**Simple:** A group painting one mural with small strokes in turn, rather than each painting a separate canvas and gluing them later.

### release branch
**Meaning:** A branch cut from the main line to stabilize one version, receiving only fixes while new features continue elsewhere. Fixes have to reach both the release branch and main, or a later version brings the bug back.
**Usage:** "Fix it on main first, then cherry-pick it into the release branch."
**Related:** trunk-based development, release candidate (RC), hotfix deployment, release tag (Git tag)
**Plain:** A separate copy of the code set aside for one version, where only repairs are allowed.
**Simple:** A magazine issue sent to final proofing: typos get fixed there, while new articles go into next month's folder.

### hotfix deployment
**Meaning:** An urgent fix for a serious production problem, shipped outside the normal release schedule. It takes a shortened path, but should still be reviewed, pass essential tests and be merged back into the main branch.
**Usage:** "Checkout is failing for everyone, we're doing a hotfix now and skipping the soak time."
**Related:** roll forward, release branch, bake time (soak time), deployment window
**Plain:** An emergency repair that is sent to the live system right away because waiting would hurt users.
**Simple:** Calling a plumber at night for a burst pipe instead of waiting for the scheduled bathroom renovation.

### release candidate (RC)
**Meaning:** A build that is intended to become the release unless final testing finds a blocking problem. Any fix produces a new candidate, and ideally the approved one ships unchanged rather than being rebuilt.
**Usage:** "RC2 is on staging, if nobody finds a blocker by Friday it goes out as is."
**Related:** release branch, artifact immutability (build once, deploy many), staging environment (pre-production)
**Plain:** A release candidate is a version that is believed to be finished and gets one last round of checks.
**Simple:** A wedding dress at the final fitting: expected to be worn as it is, unless someone spots a loose seam.

### semantic-release
**Meaning:** An open source tool that automates releases: it reads commit messages since the last release, decides the next semantic version number, writes release notes, tags the commit and publishes. It depends on commits following a convention.
**Usage:** "semantic-release bumped the major version because someone wrote BREAKING CHANGE in the commit."
**Related:** release tag (Git tag), changelog (release notes), continuous delivery
**Plain:** A tool that picks the new version number and writes the list of changes by itself, based on how programmers described their work.
**Simple:** A cashier system that totals the receipt from the scanned items, so nobody adds it up by hand.

### release tag (Git tag)
**Meaning:** A named pointer to a specific commit, such as v2.4.0, that marks what a version was built from. Pipelines often start a release build when such a tag is pushed, and published tags shouldn't be moved.
**Usage:** "Push the tag and the release workflow takes it from there."
**Related:** semantic-release, build number, changelog (release notes)
**Plain:** A tag is a name stuck on one exact moment in the code's history, so you can always find what a version contained.
**Simple:** A bookmark with "first edition" written on it, placed at the exact page where that edition ends.

### changelog (release notes)
**Meaning:** A record of what changed in each version, including new features, fixes and breaking changes. Pipelines often draft it from commit or pull request titles, and people edit it when the audience isn't the team itself.
**Usage:** "The generated changelog says 'fix stuff' three times, we need better commit titles."
**Related:** semantic-release, release tag (Git tag), release
**Plain:** A changelog is the list of what is new, fixed or different in each version of the software.
**Simple:** The note on a restaurant menu saying what was added or removed since last season.

### Dependabot and Renovate (dependency update bots)
**Meaning:** Bots that watch a repository's dependencies, such as packages, base images and CI actions, and open pull requests when newer versions or security fixes appear. The pipeline then shows whether the update breaks anything.
**Usage:** "Renovate opened twelve pull requests overnight, let's group the minor updates."
**Related:** dependency scanning (SCA), image digest pinning (pin by digest), continuous integration (CI)
**Plain:** Helper programs that notice when building blocks your software uses have newer versions and propose the upgrade for you.
**Simple:** A car that reminds you a part has a newer replacement and books the swap, leaving you to approve it.

### dependency scanning (SCA)
**Meaning:** Software composition analysis: a pipeline check that lists the third-party packages a project uses, including indirect ones, and compares them with vulnerability databases. Findings are usually fixed by upgrading, or recorded as not affecting the application.
**Usage:** "The scan flags a critical issue in a library we only pull in through the test framework."
**Related:** SAST (static application security testing), Dependabot and Renovate (dependency update bots), supply chain attack (CI/CD compromise)
**Plain:** An automatic check of the ready-made parts in your software for known security holes.
**Simple:** Comparing the ingredients in your pantry against the list of recalled food products.

### SAST (static application security testing)
**Meaning:** A pipeline scan that analyzes source code or compiled code without running it, looking for insecure patterns such as unsanitized input reaching a database query. It runs early and points to a line, but produces false positives that need triage.
**Usage:** "SAST flagged a possible SQL injection on line 88, but that value comes from a fixed list."
**Related:** DAST (dynamic application security testing), dependency scanning (SCA), DevSecOps (shift left), quality gate
**Plain:** Static application security testing reads the program's code for security mistakes without ever starting it.
**Simple:** An architect reviewing the blueprints for a missing fire exit before anything is built.

### DAST (dynamic application security testing)
**Meaning:** A pipeline scan that probes a running test deployment from the outside with suspicious requests and watches how it responds. It finds problems that only show at runtime, such as misconfigured headers, and should target only systems you are allowed to test.
**Usage:** "Run DAST against staging after the deploy, not against prod."
**Related:** SAST (static application security testing), staging environment (pre-production), DevSecOps (shift left)
**Plain:** Dynamic application security testing pokes at the running program, as an outsider might, to find weak spots before real attackers do.
**Simple:** Walking around a finished building at night and trying the doors and windows to see which ones open.

### DevSecOps (shift left)
**Meaning:** A way of working where security checks and responsibility are part of development and delivery from the start, not a review at the end. Shifting left means moving checks such as secret, dependency and code scans earlier in the process.
**Usage:** "Shift left: let the pre-merge pipeline catch leaked keys instead of the yearly audit."
**Related:** SAST (static application security testing), dependency scanning (SCA), quality gate
**Plain:** Development, security and operations work together, and safety is checked while the software is being made rather than only afterward.
**Simple:** Checking the wiring while the walls are still open is far cheaper than after they're painted.

### feature flag (feature toggle)
**Meaning:** A condition in code, controlled by configuration or a flag service, that turns behavior on or off without a new deployment. Teams use it to release gradually or switch off a faulty feature, and should remove flags once they've served their purpose.
**Usage:** "The new checkout is throwing errors, flip the flag off and we'll debug tomorrow."
**Related:** release, trunk-based development, deployment ring (rollout ring), continuous deployment
**Plain:** A feature flag is an on/off switch for part of the software that can be flipped while it keeps running.
**Simple:** A new ride built in an amusement park but roped off. Staff open or close it by moving the rope.

### traffic shifting (weighted routing)
**Meaning:** Moving requests from the old version to the new one in percentage steps by changing weights at a load balancer, service mesh or DNS. Each step can be checked, and setting the weight back undoes it quickly.
**Usage:** "Shift ten percent to the new version and watch the error graph for half an hour."
**Related:** canary analysis, zero-downtime deployment, bake time (soak time), Amazon Route 53
**Plain:** Instead of moving all users to a new version at once, you send a small share first and then more.
**Simple:** Opening a new checkout lane and sending every tenth shopper there before closing the old one.

### canary analysis
**Meaning:** Comparing metrics such as error rate and latency between a small canary running the new version and the stable version under similar traffic. The result decides whether the rollout continues or is reversed, often automatically.
**Usage:** "Canary analysis failed on p99 latency, so the rollout reverted itself."
**Related:** traffic shifting (weighted routing), bake time (soak time), deployment marker (deploy annotation)
**Plain:** A small group gets the new version first, and its health is compared with everyone else's before more people get it.
**Simple:** Baking one test tray with the new flour and tasting it next to the usual one before switching the whole batch.

### shadow traffic (traffic mirroring)
**Meaning:** Sending copies of live requests to a new version while users still receive only the old version's responses. It tests behavior under real load, but writes and outgoing calls must be isolated so nothing happens twice.
**Usage:** "Mirror the search requests to the new service and compare the results offline."
**Related:** canary analysis, traffic shifting (weighted routing), staging environment (pre-production)
**Plain:** The new version secretly practices on copies of real requests, and its answers are thrown away or only compared.
**Simple:** A trainee takes notes on every real call and drafts replies that only the supervisor sees, never the caller.

### zero-downtime deployment
**Meaning:** Releasing a new version so that users see no interruption, typically by starting new instances, waiting until they're healthy, moving traffic and draining the old ones. Old and new versions must be able to run side by side.
**Usage:** "It's only zero-downtime if the old pods can still read the new database schema."
**Related:** connection draining (deregistration delay), expand and contract (parallel change), traffic shifting (weighted routing)
**Plain:** The software is updated while people keep using it, without any moment where it stops working.
**Simple:** Changing shift at a help desk: the new person sits down and starts before the old one gets up.

### maintenance page
**Meaning:** A simple page served in place of an application while it is deliberately offline for work, usually by a load balancer or CDN so it doesn't depend on the application. It should return a 503 status so that clients know the outage is temporary.
**Usage:** "Put up the maintenance page before we start the migration, and test that we can take it down."
**Related:** zero-downtime deployment, deployment window, load balancer listener and rule
**Plain:** A notice saying the website is briefly closed for work, shown instead of an error.
**Simple:** The "closed for renovation, back soon" sign taped to a shop door.

### database migration step (schema migration in deploys)
**Meaning:** A stage in the release that applies versioned schema changes in order, usually once and before the new code takes traffic. It needs its own thought about locks, run time and recovery, since data changes can't simply be rolled back.
**Usage:** "The migration step timed out because adding that index locked a huge table."
**Related:** expand and contract (parallel change), roll forward, zero-downtime deployment, software deployment (deploying, shipping to production)
**Plain:** Part of releasing new software is updating how its stored data is organized, in a fixed order.
**Simple:** Before new files can go into an office cabinet, someone has to add the new dividers, once and in the right order.

### expand and contract (parallel change)
**Meaning:** A method for making a breaking change safely: first add the new form alongside the old one, then move data and callers over, and finally remove the old form. Each step can be deployed and reversed on its own.
**Usage:** "Don't rename the column in one go, do expand and contract over three releases."
**Related:** database migration step (schema migration in deploys), zero-downtime deployment, feature flag (feature toggle)
**Plain:** Add the new thing, switch everyone to it, then remove the old one, so nothing breaks halfway.
**Simple:** Building the new bridge next to the old one, rerouting traffic, and only then tearing the old one down.

### deployment window
**Meaning:** An agreed time range in which production changes are allowed, often chosen for low traffic or staff availability. Outside it, or during a change freeze, only approved emergency fixes go out.
**Usage:** "We missed the window, so it ships Tuesday morning instead."
**Related:** hotfix deployment, manual intervention gate, deployment frequency
**Plain:** The hours when the team is allowed to change the live system.
**Simple:** Road works permitted only at night, unless the road has actually collapsed.

### deployment marker (deploy annotation)
**Meaning:** An event sent to a monitoring tool when a version goes live, drawn as a line or note on graphs. It makes it easy to see whether a change in errors or latency started right after a deployment.
**Usage:** "The memory climb begins exactly at the deployment marker, so look at that release."
**Related:** canary analysis, change failure rate, software deployment (deploying, shipping to production)
**Plain:** A mark on the system's charts that shows when a new version arrived, so you can tell what changed afterward.
**Simple:** Noting on your sleep diary the day you switched to a new mattress.

### roll forward
**Meaning:** Recovering from a bad release by deploying a newer version that fixes or reverts the change, instead of redeploying the previous one. It is often the practical choice when the database or data has already moved on.
**Usage:** "We can't roll back past the migration, so we roll forward with a patch."
**Related:** hotfix deployment, database migration step (schema migration in deploys), expand and contract (parallel change)
**Plain:** Instead of going back to the old version, you quickly release a corrected new one.
**Simple:** After a typo in a sent newsletter you can't unsend it, so you send a correction.

### deployment script
**Meaning:** A script that performs the steps of putting a release onto servers, such as copying files, restarting services and verifying health. A good one is kept in version control, stops on the first error and is safe to run again.
**Usage:** "The deployment script restarts the service before the copy has finished, that's the bug."
**Related:** software deployment (deploying, shipping to production), push-based and pull-based deployment, Makefile (task runner)
**Plain:** A deployment script is a written list of commands that installs the new version the same way every time.
**Simple:** A pre-flight checklist that the computer reads and carries out itself, so no step gets forgotten.

### push-based and pull-based deployment
**Meaning:** In push-based deployment, the pipeline connects to the target and applies the change. In pull-based deployment, an agent inside the target watches a repository or registry and updates itself, so CI needs no production credentials.
**Usage:** "We went pull-based, the agent in the cluster picks up the new tag on its own."
**Related:** deployment script, software deployment (deploying, shipping to production), artifact immutability (build once, deploy many)
**Plain:** Either the automation sends new versions to the servers, or the servers check for new versions and fetch them themselves.
**Simple:** A newspaper delivered to your door versus you walking to the kiosk to pick up the latest issue.

### reproducible build
**Meaning:** A build that produces bit-for-bit identical output from the same source, dependencies and tool versions, wherever it runs. Others can then rebuild and confirm that a published artifact matches its source. Timestamps, file order and unpinned versions commonly break it.
**Usage:** "The two images differ only because of timestamps, fix those and the build is reproducible."
**Related:** artifact provenance, image digest pinning (pin by digest), artifact immutability (build once, deploy many)
**Plain:** Building the same code twice gives exactly the same file, so anyone can check that nothing was slipped in.
**Simple:** A recipe so exact that two bakers in different cities end up with loaves you couldn't tell apart, crumb for crumb.

### supply chain attack (CI/CD compromise)
**Meaning:** An attack that tampers with something software is built from or by, such as a dependency, CI action, base image or build server, so malicious code reaches everyone downstream. Defenses include pinning versions, minimal pipeline permissions, protected secrets and signed provenance.
**Usage:** "We pin actions to a commit SHA so a hijacked tag can't slip a supply chain attack into our build."
**Related:** artifact provenance, dependency scanning (SCA), image digest pinning (pin by digest), workflow permissions (permissions: block)
**Plain:** Instead of attacking you directly, someone poisons a tool or ingredient your software is made with.
**Simple:** Tampering with the flour at the mill affects every bakery that buys it, without anyone breaking into a single shop.

### secret masking
**Meaning:** A CI feature that replaces known secret values with asterisks in job logs. It matches the text it knows about, so an encoded, split or transformed secret can still appear, and it does nothing to stop a job from sending the value elsewhere.
**Usage:** "Masking hid the token, but someone printed it base64 encoded and that showed up in clear."
**Related:** build log, GITHUB_TOKEN, workflow permissions (permissions: block)
**Plain:** The system blacks out passwords in the records of automated jobs. It helps, but it can be fooled.
**Simple:** A marker that blacks out your card number on a receipt, but misses it if someone wrote it out in words.

### CircleCI
**Meaning:** A CI/CD service configured by a YAML file at .circleci/config.yml in the repository. Pipelines consist of jobs arranged in workflows, and reusable configuration packages are called orbs.
**Usage:** "The CircleCI config uses an orb to handle the registry login."
**Related:** pipeline (CI/CD pipeline, delivery pipeline), hosted runner (cloud runner), Buildkite
**Plain:** CircleCI is an online service that automatically builds, tests and releases code whenever it changes.
**Simple:** A contracted workshop that follows the instruction sheet you keep with your project each time you send it new work.

### TeamCity
**Meaning:** A CI/CD server from JetBrains, frequently self-hosted, where projects contain build configurations that run on build agents. Settings can be managed in the web interface or as code in Kotlin.
**Usage:** "The TeamCity agent is offline, so the nightly build never started."
**Related:** build server, Jenkins controller and agent, continuous integration (CI)
**Plain:** TeamCity is a program that companies run to build and test their software automatically on their own or rented machines.
**Simple:** A dispatch office that holds the job sheets and sends each one to a free worker machine.

### Azure DevOps (Azure Pipelines)
**Meaning:** Microsoft's suite for software teams, covering Git repositories, work boards, package feeds, test plans and Azure Pipelines for CI/CD. Pipelines are defined in YAML or an older visual editor and can deploy to Azure or elsewhere.
**Usage:** "The ticket's on the Azure DevOps board, and the pipeline that ships it is in the same project."
**Related:** Microsoft Azure, pipeline (CI/CD pipeline, delivery pipeline), TeamCity
**Plain:** A Microsoft toolbox where a team can plan work, store code and automate building and releasing it.
**Simple:** One office building with the planning room, the archive and the workshop under the same roof.

### Buildkite
**Meaning:** A CI/CD service where the vendor hosts the web interface and scheduling, while builds run on agents, typically on machines you operate. With self-hosted agents, code is checked out and run inside your own infrastructure.
**Usage:** "We picked Buildkite because the builds have to run inside our own network."
**Related:** CircleCI, build server, runner label (runner tag)
**Plain:** An online coordinator for automated building, where the actual work can happen on your own computers.
**Simple:** A booking service schedules the jobs, but the work is done in your own garage with your own tools.

### Nexus and Artifactory (repository managers)
**Meaning:** Servers that store build artifacts, packages and container images, and act as caching proxies for public registries. Pipelines publish to them and pull dependencies through them, which keeps builds working and under control when an outside source has trouble.
**Usage:** "Point npm at the Artifactory proxy instead of the public registry."
**Related:** pipeline artifact, ECR (Elastic Container Registry), dependency scanning (SCA)
**Plain:** A company's own storeroom for software packages, which also keeps copies of the ones downloaded from outside.
**Simple:** A neighborhood tool library that keeps its own stock, so you're not stuck when the big store is closed.

### Jenkins shared library
**Meaning:** A repository of Groovy code that many Jenkinsfiles can load to reuse pipeline steps. A change to it affects every pipeline that uses that version, so teams version and test it like other code.
**Usage:** "Put the deploy logic in the shared library instead of copying it into forty Jenkinsfiles."
**Related:** Groovy (Jenkins pipeline language), Jenkins controller and agent, YAML anchors (YAML aliases)
**Plain:** A common box of ready-made automation steps that all of a team's projects can borrow from.
**Simple:** One master stamp used by every branch office: change the stamp and all their documents change.

### Jenkins controller and agent
**Meaning:** Jenkins splits work between a controller, which holds configuration, serves the interface and schedules builds, and agents that execute them. Builds should run on agents, so a job can't exhaust or tamper with the controller.
**Usage:** "The controller is fine, but both Linux agents ran out of disk."
**Related:** build server, runner label (runner tag), Jenkins shared library
**Plain:** One computer organizes the work and others carry it out.
**Simple:** A head chef who hands out orders and cooks who prepare them, so the chef never gets stuck at one pan.

### Groovy (Jenkins pipeline language)
**Meaning:** The JVM language that Jenkins pipelines are written in. Declarative pipelines use a fixed, structured subset, while scripted pipelines allow freer Groovy code, which Jenkins may restrict in a sandbox until an administrator approves it.
**Usage:** "Keep the Jenkinsfile declarative and only drop into Groovy script blocks when you must."
**Related:** Jenkins shared library, Jenkins controller and agent, pipeline expression (if condition)
**Plain:** Groovy is the programming language used to tell the Jenkins automation tool what steps to carry out.
**Simple:** A form with fixed boxes covers most requests, and a blank notes section is there for the unusual ones.

### act (run GitHub Actions locally)
**Meaning:** An open source command-line tool that runs GitHub Actions workflows on your own machine in Docker containers. It shortens the edit and test cycle, but its environment differs from the hosted runners, so some workflows behave differently.
**Usage:** "Try it with act first so you don't need fifteen 'fix CI' commits."
**Related:** hosted runner (cloud runner), runner image, Docker Engine (dockerd)
**Plain:** A tool that lets you rehearse the online automation on your own computer before sending your changes.
**Simple:** Practicing a speech in your living room: close enough to catch most stumbles, though the hall will feel different.

### Dagger
**Meaning:** A tool for writing CI/CD pipelines as code in general-purpose languages such as Go, Python or TypeScript, with each step running in containers. The same pipeline can run on a laptop or in any CI service.
**Usage:** "With Dagger the YAML is just a thin wrapper that calls our pipeline code."
**Related:** act (run GitHub Actions locally), Makefile (task runner), remote build cache
**Plain:** A way to write the build and release steps as a normal program that behaves the same wherever it runs.
**Simple:** A travel coffee kit that brews the same cup at home, at work or in a hotel.

### Octopus Deploy
**Meaning:** A deployment and release management tool that takes packages built by a CI system and promotes them through environments. It keeps variables per environment, records what is deployed where and supports approvals and runbooks.
**Usage:** "CI pushes the package, then Octopus promotes the same release from test to production."
**Related:** artifact immutability (build once, deploy many), continuous delivery, environment (dev, staging, prod), Spinnaker
**Plain:** A program that manages installing finished software into test and live systems and keeps track of which version is where.
**Simple:** A shipping desk that takes sealed parcels from the factory and records which warehouse each one reached.

### Spinnaker
**Meaning:** An open source continuous delivery platform that deploys to multiple clouds and Kubernetes through pipelines with stages such as baking images, manual judgment and canary or blue-green rollout. It handles delivery, while a separate CI system builds the code.
**Usage:** "Spinnaker is waiting at the manual judgment stage before it touches the second region."
**Related:** canary analysis, manual intervention gate, Octopus Deploy
**Plain:** A system for rolling out new software versions step by step to servers at different cloud providers.
**Simple:** A tour manager who moves the same show to several venues in order and pauses if one night goes badly.

### GitHub Container Registry (GHCR)
**Meaning:** GitHub's registry for container images, addressed as ghcr.io. Packages can be linked to a repository and inherit its access, and a workflow can push with its built-in token if granted permission to write packages.
**Usage:** "Push the image to ghcr.io and the cluster pulls it with a read-only token."
**Related:** GITHUB_TOKEN, Docker Hub, docker push and docker pull, ECR (Elastic Container Registry)
**Plain:** An online storage place on GitHub for packaged applications, next to the code they were built from.
**Simple:** A shelf beside the workbench where finished products sit, with the same people allowed in as at the bench.

### remote build cache
**Meaning:** A shared store of build outputs, keyed by a hash of their inputs, that runners and developers can reuse instead of rebuilding. A wrong or incomplete cache key produces stale results, and write access should be limited to trusted jobs.
**Usage:** "With the remote cache, CI reused almost everything and finished in two minutes."
**Related:** incremental build, registry cache (cache-to, cache-from), monorepo CI, reproducible build
**Plain:** A shared memory of work already done, so one computer can reuse what another has built.
**Simple:** A shared freezer of prepared sauce: if someone already made exactly that recipe, you take it instead of cooking it again.

### incremental build
**Meaning:** A build that redoes only the parts affected by changes since the last run, reusing earlier outputs. In CI this works only if those outputs are restored on the fresh runner, and teams often run a clean build now and then to catch stale results.
**Usage:** "It works incrementally but fails on a clean build, so something stale is hiding the error."
**Related:** remote build cache, monorepo CI, cache mount (RUN --mount=type=cache)
**Plain:** Only the parts that changed are put together again, which saves a lot of waiting.
**Simple:** After editing one chapter, you reprint that chapter instead of the whole book.

### Makefile (task runner)
**Meaning:** In delivery work, a file of named commands such as test, build and deploy that both developers and the pipeline call. Keeping the logic there rather than in CI settings means it can be run and debugged locally.
**Usage:** "The workflow just runs make test, so you can reproduce it exactly on your machine."
**Related:** deployment script, Dagger, act (run GitHub Actions locally)
**Plain:** A menu of short command names for a project's common chores, used by people and by the automation alike.
**Simple:** Speed dial buttons: press the one marked "test" instead of typing the whole long number each time.

### pipeline lead time (commit to production)
**Meaning:** The time from a change being committed until it runs in production, a delivery metric known as lead time for changes. It includes waiting for reviews, queues and approvals, which often outweigh the actual build time.
**Usage:** "Our lead time is three days, and two and a half of that is waiting for review."
**Related:** deployment frequency, change failure rate, build queue (queued job)
**Plain:** How long it takes for a finished piece of code to actually reach users.
**Simple:** The time from mailing a letter until it lands in the other mailbox, including every day it sat in a sorting bin.

### deployment frequency
**Meaning:** How often a team successfully deploys to production, one of the DORA (DevOps Research and Assessment) delivery metrics. Frequent deployments usually mean smaller changes that are easier to check and undo, but the number alone says nothing about quality.
**Usage:** "We went from monthly to daily deploys, so each one is now small enough to reason about."
**Related:** change failure rate, pipeline lead time (commit to production), continuous deployment
**Plain:** A count of how often new versions of the software go live.
**Simple:** How often the grocery gets a delivery: many small ones are easier to check than one giant truckload a month.

### change failure rate
**Meaning:** The share of production deployments that cause a problem needing a rollback, hotfix or other remediation. It is one of the DORA delivery metrics and is read together with speed measures, so that faster shipping doesn't hide more breakage.
**Usage:** "Deploys doubled and the change failure rate stayed flat, so the smaller batches are working."
**Related:** deployment frequency, pipeline lead time (commit to production), roll forward
**Plain:** Out of all the updates sent to the live system, the portion that broke something and had to be fixed.
**Simple:** If two of every twenty cakes a bakery delivers come back to be redone, its failure rate is one in ten.

### cron syntax in CI (schedule trigger)
**Meaning:** A five-field expression for minute, hour, day of month, month and day of week that starts a pipeline at set times. CI services usually read it as UTC by default, though some let you set a time zone, and scheduled runs may start late under load.
**Usage:** "The nightly job says 0 2, which is UTC, so it runs at a different local time than you expect."
**Related:** workflow_dispatch (manual trigger), build queue (queued job), pipeline (CI/CD pipeline, delivery pipeline)
**Plain:** A short code of numbers that tells the automation when to run by itself, such as every night or every Monday.
**Simple:** Setting a repeating alarm: pick the minute, hour and days, and it goes off without anyone pressing anything.

### skip ci ([skip ci])
**Meaning:** A marker such as [skip ci] in a commit message that many CI systems recognize and respond to by not starting a pipeline. If a required check is skipped this way, the pull request may stay blocked.
**Usage:** "It's only a typo in the README, add skip ci to the commit message."
**Related:** path filter, branch protection (required status checks), CI minutes (build minutes)
**Plain:** A note in the description of a change that tells the automatic checks not to bother this time.
**Simple:** A "no need to ring" sign on the door: the delivery is dropped off and the bell stays silent.

### bake time (soak time)
**Meaning:** A deliberate wait after deploying to part of production, during which metrics and alerts are watched before the rollout continues. It gives slow problems such as memory leaks or rare code paths a chance to appear.
**Usage:** "Give it an hour of bake time in the first region before going on."
**Related:** canary analysis, deployment ring (rollout ring), traffic shifting (weighted routing)
**Plain:** A waiting period to see whether trouble shows up before more people get the new version.
**Simple:** Testing a new paint on a small patch and waiting a few days to see if it peels before doing the whole wall.

### deployment ring (rollout ring)
**Meaning:** One of a series of user or server groups that receive a release in turn, starting small, for example internal users, then early adopters, then everyone. A release moves to the next ring only if the current one stays healthy.
**Usage:** "It's in ring one, which is just us, and ring two gets it tomorrow."
**Related:** bake time (soak time), feature flag (feature toggle), canary analysis
**Plain:** Users are split into groups that get updates one after another, so a bad update reaches only a few at first.
**Simple:** Ripples in a pond: the change starts in the small center circle and only then spreads outward.

### artifact immutability (build once, deploy many)
**Meaning:** The rule that an artifact is built a single time, never modified, and promoted unchanged through every environment. What was tested is then exactly what runs in production, and only the configuration differs.
**Usage:** "Don't rebuild for prod, promote the image that passed staging."
**Related:** configuration injection at deploy time, image digest pinning (pin by digest), pipeline artifact
**Plain:** The software package is made once and then moved along as it is, without anyone changing or remaking it.
**Simple:** A sealed jar passes from tasting to the shop shelf. Nobody cooks a second batch and hopes it's the same.

### configuration injection at deploy time
**Meaning:** Supplying environment-specific settings, such as URLs, limits and credentials, when an application is deployed or started, through environment variables, mounted files or a secret store. One artifact can then serve every environment.
**Usage:** "The database URL is injected at deploy time, don't bake it into the image."
**Related:** artifact immutability (build once, deploy many), environment (dev, staging, prod), GitHub environment (deployment environment)
**Plain:** The program is given its settings when it starts, instead of having them built into it.
**Simple:** The same phone model gets a different SIM card in each country, and the phone itself isn't rebuilt.

### GitHub environment (deployment environment)
**Meaning:** A named deployment target defined in a GitHub repository, such as production, with its own secrets, variables and protection rules like required reviewers. A job that references it must pass those rules, and GitHub records the deployment history.
**Usage:** "The prod key lives in the production environment, so pull request jobs never see it."
**Related:** manual intervention gate, workflow_dispatch (manual trigger), environment (dev, staging, prod)
**Plain:** A labeled destination in GitHub that keeps its own passwords and rules for who may send software there.
**Simple:** Each room has its own key box and entry rule, and a guest book notes every delivery.

### YAML anchors (YAML aliases)
**Meaning:** A YAML feature where a block is marked with an anchor (&name) and reused elsewhere with an alias (*name), reducing repetition in pipeline files. Anchors work only within one file, and support for them and for merging keys differs between CI systems.
**Usage:** "Define the cache settings once with an anchor and alias them in every job."
**Related:** Jenkins shared library, pipeline (CI/CD pipeline, delivery pipeline), pipeline expression (if condition)
**Plain:** In the settings file you can name a section once and point back to it, instead of typing it again.
**Simple:** Writing "same address as above" on a form, where "above" has to be on the same sheet.
