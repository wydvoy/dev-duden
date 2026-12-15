# CI Infrastructure

### Runners / Agents
**Meaning:** Executed entities that run CI pipeline jobs. Runners can be shared, self-hosted or cloud-hosted, and they carry the build environment.
**Usage:** "The pipeline uses self-hosted runners so the build has access to the private npm registry."
**Related:** agent, self-hosted, cloud runner, label

### Agent
**Meaning:** Synonym for runner, often used in GitLab and other CI systems to describe the entity that executes jobs.
**Usage:** "The agent picked up the job from the queue and started the build."
**Related:** runner, shared, self-hosted, label

### Build Cache
**Meaning:** Persisted artifacts from previous builds that are reused when the inputs have not changed, speeding up subsequent pipeline runs.
**Usage:** "We cache the Maven local repository so dependency downloads are skipped on every run."
**Related:** dependency, artifacts, speed, key

### Artifact Registry
**Meaning:** A centralized store for build outputs (JARs, wheels, containers, logs) that other pipelines or deployments can consume.
**Usage:** "The pipeline publishes the Docker image to the artifact registry after a successful build."
**Related:** build output, container, package, store

### Environment Promotion
**Meaning:** The process of moving a build or release from one environment to another (e.g. dev staging prod) with verified provenance.
**Usage:** "Environment promotion is gated by automated acceptance tests and manual sign-off."
**Related:** dev staging prod, gate, provenance, release

### Deployment Strategy
**Meaning:** A defined approach for releasing new code, such as blue-green, canary, rolling or re-creation. Each has different risk and rollback characteristics.
**Usage:** "We use canary deployments so the new version receives 5 percent of traffic before full rollout."
**Related:** release, blue-green, rolling, rollback

### Pipeline Security
**Meaning:** Hardening the CI/CD pipeline against injection, supply-chain attacks and unauthorized changes. Includes signed commits, secret scanning and runner isolation.
**Usage:** "Pipeline security scans the git diff for secrets and rejects pushes that contain them."
**Related:** secret scanning, supply-chain, signed commits, hardening

### Pipeline as Code
**Meaning:** Defining the CI/CD pipeline itself in a configuration file or code repository so it can be version-controlled reviewed and reused.
**Usage:** "The pipeline is stored in YAML so every change goes through pull-request review."
**Related:** YAML version control pipeline definition

### Job
**Meaning:** A single unit of work within a pipeline, typically with a script to run, resources to allocate and status to report.
**Usage:** "The lint job runs on every commit the test job runs on pull requests."
**Related:** stage step, task, build unit

### Stage
**Meaning:** A logical grouping of jobs that run in sequence or parallel. Stages enforce order (e.g. build test deploy) the deploy stage only runs if the test stage passes.**
**Related:** job, sequence, parallel, gate

### Workflow
**Meaning:** A configurable automated process that will run one or more jobs. In some systems (GitHub Actions) a workflow is YAML-defined and triggered by events.
**Usage:** "The workflow runs on every push to main and on pull requests to feature branches."
**Related:** trigger event job, CI configuration

### Trigger
**Meaning:** An event that starts a pipeline run, such as a push, pull request, schedule or manual approval.
**Usage:** "The nightly trigger runs the full test suite at 02:00 regardless of commits."
**Related:** event schedule manual, start

### Matrix Strategy
**Meaning:** A build strategy that runs the same job multiple times with different parameters (e.g. OS, compiler version). It parallelizes coverage across configurations.
**Usage:** "We use a matrix strategy to test the library on Node 18 and Node 20 in parallel."
**Related:** build matrix parallel, configuration, coverage

### Caching Strategy
**Meaning:** Rules that determine what and how artifacts are cached across jobs and pipelines. Poor caching leads to long build times.
**Usage:** "The cache key includes the lock file hash so a single changed dependency invalidates the cache."
**Related:** key, hit miss, dependency, performance

### Artifact
**Meaning:** A file produced by a build job that is saved and made available to downstream stages or external systems (e.g. Docker image JAR, log).
**Usage:** "The archive artifact is uploaded to the artifact registry and deployed to the staging environment."
**Related:** build output, result, publish, consume

### Pipeline Artifact Retention
**Meaning:** A policy that defines how long build artifacts are kept before they are pruned. Retention prevents disk fill while preserving needed releases.
**Usage:** "Artifacts older than 90 days are automatically pruned to save space."
**Related:** retention policy, cleanup, disk space, artifact

### Parallel Jobs
**Meaning:** Multiple jobs that run simultaneously to reduce total pipeline duration. Often used for test suites or build matrices.
**Usage:** "We split the unit tests across four parallel jobs so the suite finishes in a quarter of the time."
**Related:** concurrent, test splitting, duration, shard

### Job Concurrency
**Meaning:** The maximum number of simultaneously running jobs for a pipeline or workflow. Limits prevent resource exhaustion.
**Usage:** "The concurrency limit is set to 20 so the CI pool does not become saturated."
**Related:** runner, resource, limit, saturation

### Secret Scanning
**Meaning:** Scanning pipeline inputs, git diffs and artifacts for hard-coded credentials, API keys and tokens. Prevention blocks the push.
**Usage:** "The pipeline blocked the push because secret scanning found a hard-coded AWS key in the code."
**Related:** security, credentials, push protection, prevention

### Service Account / Workload Identity
**Meaning:** A non-human identity that the CI system uses to authenticate to cloud resources (e.g. Kubernetes, cloud APIs). Preferred over static keys.
**Usage:** "The GitHub Actions workflow uses OIDC federation to assume the deploy role instead of storing keys."
**Related:** identity authentication cloud, temporary credentials

### OIDC Federation (CI)
**Meaning:** Using OpenID Connect to allow a CI system to assume a cloud role without long-lived credentials. The token is short-lived and auditable.
**Usage:** "The workflow requests an OIDC token from the cloud provider so it can push to the registry."
**Related:** authentication, assume role, short-lived, audit

### Pipeline Artifact
**Meaning:** Output artifacts generated by a CI job that are persisted and can be consumed by other jobs, downstream pipelines or deployment tools.
**Usage:** "The compiled JAR is published as a pipeline artifact and consumed by the deployment pipeline."
**Related:** build output, publish, consume, archive

### Cache Failed
**Meaning:** When the cache key changes or the cache is corrupted the build falls back to a fresh execution without cached artifacts. This slows the pipeline.
**Usage:** "A changed checksum caused a cache miss and the dependency download took 5 minutes again."
**Related:** key, hit miss, dependency, performance

### Runner Registration
**Meaning:** The process of onboarding a self-hosted runner to a CI system, including auth tokens and labels.
**Usage:** "We registered the new self-hosted runner with the labels docker and arm64 so it only picks up relevant jobs."
**Related:** auth token labels, onboarding, pool

### Pipeline Policy
**Meaning:** A set of enforced rules for all pipelines in an organization, such as required stages minimum approvals and forbidden steps.
**Usage:** "The pipeline policy requires that every deploy stage includes a manual approval before production."
**Related:** governance compliance enforcement

### Deprecated Builder
**Meaning:** An old or unsupported runner image or executor that is being phased out. Users are encouraged to migrate to the current version.
**Usage:** "The Java 8 runner image is deprecated; we schedule migration to Java 11 before end of support."
**Related:** end-of-life migrate image update

### Build Artifact Promotion
**Meaning:** The process of moving a build artifact from a lower environment (e.g. CI artifact registry) to a higher one (e.g. production artifact registry) with provenance.
**Usage:** "We promote the verified artifact from the CI registry to the production registry using the promotion token."
**Related:** provenance, registry, elevation, release

### Pipeline Versioning
**Meaning:** Versioning the pipeline definition itself (e.g. YAML version schema) so changes are tracked and compatible across the team.
**Usage:** "We bump the pipeline version when we add a new required stage so all teams update their definitions."
**Related:** version schema breaking change backward

### CI Dashboard
**Meaning:** A visual overview of pipeline health, run status and failure trends for the team or organization.
**Usage:** "The CI dashboard shows the pass rate has dropped to 92 percent this sprint."
**Related:** health monitoring run status trend

### Artifact Signing
**Meaning:** Cryptographically signing build artifacts so consumers can verify authenticity and integrity. Prevents supply-chain tampering.
**Usage:** "The pipeline signs the Docker image with Cosign and the signature is verified during deployment."
**Related:** Cosign, integrity, provenance, supply-chain

### Canary Deployment (CI)
**Meaning:** A CI pipeline stage that deploys a new version to a small subset of users or instances before full rollout. Verifies the release before full deployment.
**Usage:** "The canary stage promotes the build if error rates stay below 1 percent over five minutes."
**Related:** deployment strategy, blue-green, rollout

### Rolling Deployment
**Meaning:** A deployment strategy that replaces old instances with new ones incrementally, ensuring some capacity is always available. Often used by Kubernetes Deployments.
**Usage:** "The rolling update adds one pod at a time and removes one old pod so zero downtime is maintained."
**Related:** Deployment strategy, replica set, update strategy

### Blue-Green Deployment
**Meaning:** A deployment strategy that maintains two identical environments (blue and green) and shifts traffic en masse from one to the other.
**Usage:** "We spin up the green environment deploy the new version and switch the load balancer to green."
**Related:** deployment strategy, canary, traffic shift

### Re-creation Deployment
**Meaning:** A deployment strategy that destroys all old pods/instances and creates new ones in their place. Zero shared state is assumed.
**Usage:** "The re-creation deployment is used for the stateless web tier because it can scale down then up quickly."
**Related:** deployment strategy, destroy create, stateless

### Health Check
**Meaning:** A test (HTTP endpoint, port probe, readiness/liveness probe) that determines whether a newly deployed instance is ready to receive traffic.
**Usage:** "The pipeline waits for the health check to pass before promoting the canary to full traffic."
**Related:** readiness probe, liveness probe, deploy gate

### Rollback
**Meaning:** The process of reverting a deployment to the previous version when the new release fails or causes incidents.
**Usage:** "The automated rollback triggers when the canary error rate exceeds 5 percent within 10 minutes."
**Related:** deployment revert previous version incident

### Artifact Provenance
**Meaning:** A record of where an artifact came from, how it was built and what inputs were used. Provenance supports audit and security verification.
**Usage:** "The build statement includes SBOM and attestation so the deployment pipeline can verify provenance."
**Related:** SBOM attestation supply-chain integrity

### SBOM (Software Bill of Materials) in CI
**Meaning:** Generating a bill of materials for the build dependencies and publishing it as an artifact for consumption by downstream security tools.
**Usage:** "The SBOM is generated by Syft and published as a pipeline artifact for the security team."
**Related:** dependency inventory vulnerability scan

### Pipeline metrics (duration success rate)
**Meaning:** Quantified measurements of pipeline performance such as average duration pass rate and failure count. Used for continuous improvement.
**Usage:** "The average pipeline duration increased by 2 minutes we investigate the cause."
**Related:** performance monitoring optimization

### Failed Pipeline Notification
**Meaning:** Automatic notification (Slack email HipChat) when a pipeline run fails, often including links to logs and a summary.
**Usage:** "The pipeline sends a Slack message to the #builds channel when any job in the matrix fails."
**Related:** notification alert Slack email

### Manual Intervention Gate
**Meaning:** A stage in the pipeline that requires explicit human approval before proceeding. Used for compliance or high-risk changes.
**Usage:** "The gate pauses the pipeline and waits for the security team to approve the deployment."
**Related:** approval gate compliance manual step

### Pipeline as Code Version Control
**Meaning:** Storing pipeline definitions in a version control system so changes are reviewed tested and reversible.
**Usage:** "All pipeline YAML lives in the Git repository so pull requests review every change."
**Related:** Git history review change reversible

### Job Retry Policy
**Meaning:** Automatic re-execution of a failed job according to a configured retry count and backoff strategy. Useful for transient failures.
**Usage:** "The retry policy attempts the job three times with exponential backoff before marking it failed."
**Related:** transient failure backoff attempt

### Artifact Cleanup
**Meaning:** The removal of old build artifacts and logs to free disk space on runners and artifact stores. Automated cleanup prevents accumulation.
**Usage:** "The runner disk was full so we enabled automated artifact cleanup older than 30 days."
**Related:** cleanup disk space artifact prune

### Pipeline Concurrency Limit
**Meaning:** A global or per-project cap on how many pipeline runs can be in progress simultaneously. Prevents runner pool exhaustion.
**Usage:** "The concurrency limit is 50 so the shared runner pool does not overflow."
**Related:** limit runner pool overflow

### Scheduled Pipeline
**Meaning:** A pipeline that runs on a calendar schedule (cron) rather than in response to code changes. Used for nightly builds regression runs and reporting.
**Usage:** "The nightly scheduled pipeline runs the integration test suite at 01:00 every day."
**Related:** cron trigger event time-based

### Pipeline Security Scan
**Meaning:** A dedicated step in the CI pipeline that runs static analysis dynamic analysis and dependency vulnerability scanning before the build artifact is promoted.
**Usage:** "The pipeline security scan failed because a transitive dependency has a CVE."
**Related:** security vulnerability dependency scan

### Artifact Retention Policy
**Meaning:** A defined rule that specifies how long build artifacts are retained before automatic deletion. Balances disk usage against the need to recover failed builds.
**Usage:** "The artifact retention policy keeps successful builds for 14 days and failed builds for 7 days."
**Related:** retention disk space recovery

### CI/CD Tool
**Meaning:** The software platform that orchestrates builds tests and deployments (e.g. Jenkins GitLab CI GitHub Actions CircleCI Bamboo).
**Usage:** "We migrated from Jenkins to GitHub Actions to reduce runner management overhead."
**Related:** build orchestration pipeline execution

### Runner Pool
**Meaning:** The set of available execution entities that can pick up jobs. A shared pool is managed by the CI provider; a private pool is self-managed.
**Usage:** "The runner pool has 100 slots; during peak hours jobs queue until a runner becomes available."
**Related:** runner shared private capacity

### Pipeline Template
**Meaning:** A reusable pipeline definition that can be instantiated for multiple projects or services, often with parameters to customize behavior.
**Usage:** "We use a pipeline template so every service gets the same lint and test steps without duplication."
**Related:** reusable parametrized definition

### Artifact Publishing
**Meaning:** The act of making a build artifact available to downstream systems, such as pushing a Docker image to a registry or publishing a npm package.
**Usage:** "The final step in the pipeline publishes the npm package to the public registry."
**Related:** publish consume registry distribution

### GitOps Pipeline
**Meaning:** A CI/CD approach where the desired state is stored in Git and a controller continuously reconciles the actual state to match. Applications and infrastructure are deployed via pull requests.
**Usage:** "We use Argo CD in a GitOps pipeline so every merge triggers a controlled deployment."
**Related:** GitOps Argo CD continuous deployment

### Pipeline Dry-Run
**Meaning:** A preview mode that validates the pipeline configuration before actual execution, catching syntax errors and missing resources early.
**Usage:** "We run a dry-run of the GitHub Actions workflow locally with act to catch syntax errors before pushing."
**Related:** validation preview syntax check