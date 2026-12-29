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
