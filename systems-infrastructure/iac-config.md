# IaC Configuration

### Terraform State
**Meaning:** The single source of truth that tracks infrastructure as resources are created and modified. State is stored remotely and must be locked during operations.
**Usage:** "We keep the Terraform state in an S3 bucket with DynamoDB locking so concurrent runs cannot corrupt it."
**Related:** remote backend, workspace, plan/apply, refresh
**Plain:** A record that Terraform keeps of every piece of infrastructure it has created or changed. It is usually stored remotely and locked while a change runs so two runs can't clash.
**Simple:** A shared shopping list on the fridge: while one person updates it, the pen is taken so nobody else scribbles over it.

### Terraform Plan
**Meaning:** A preview of changes Terraform will make to reach the desired state. It shows what will be added, changed or destroyed without applying.
**Usage:** "Run plan before every pull request so the team reviews the diff before merge."
**Related:** apply, destroy, graph, resource change
**Plain:** A preview of what Terraform would add, change or delete to match your configuration. Nothing is actually changed when you run it.
**Simple:** Before checking out, the store shows your cart: two items added, one removed. Nothing is charged until you confirm.

### Terraform Apply
**Meaning:** The command that executes the actions required to reach the state described in the configuration. It builds, modifies or destroys real resources.
**Usage:** "Apply took 12 minutes because the VPC added five new subnets and route tables."
**Related:** plan, destroy, refresh, remote backend
**Plain:** The command that actually carries out the changes needed to match the configuration. It creates, changes or deletes real servers, networks and other resources.
**Simple:** You finally press Pay on the checkout screen, and the order really ships to your house.

### Terraform Refresh
**Meaning:** Reconciles the state file with the actual resources, updating any drift that occurred outside Terraform.
**Usage:** "We ran refresh after the cloud operator manually changed a security group to keep state in sync."
**Related:** drift, state, reconcile, manual change
**Plain:** Updates Terraform's record of resources to match what really exists, picking up any changes someone made by hand outside Terraform.
**Simple:** You recount the snacks in the pantry and fix the shopping list, because someone ate chips without writing it down.

### Terraform Workspace
**Meaning:** A named isolation of state, allowing the same configuration to manage different environments (dev staging production) from a single codebase.
**Usage:** "The dev workspace points at the dev VPC; the prod workspace points at the production account."
**Related:** state, backend, environment, naming
**Plain:** A named, separate copy of Terraform's record of resources. The same configuration can then manage different setups, like testing and live, without them mixing.
**Simple:** One cake recipe, but separate labeled tins: one batch for practice, one for the party. Same recipe, different cakes.

### Terraform Module
**Meaning:** A container of resources that can be reused across configurations. A module encapsulates a set of resources with input and output variables.
**Usage:** "We use a VPC module in every environment so the CIDR blocks stay consistent."
**Related:** module source, input variable, output value, reuse
**Plain:** A reusable bundle of resource definitions that other configurations can include. You pass values in and get values back out, without repeating the inside details.
**Simple:** A flat-pack shelf kit: you choose the color and height, and get the same sturdy shelf in every room.

### Terraform Provider
**Meaning:** A plugin that translates Terraform's generic resource types into API calls for a specific cloud platform.
**Usage:** "The AWS provider version 4.50 added support for S3 Object Lock."
**Related:** version, configuration, API, cloud platform
**Plain:** A plugin that turns Terraform's general resource descriptions into requests to one specific cloud service.
**Simple:** A travel adapter lets the same phone charger plug into wall sockets in different countries.

### Terraform Provider Version
**Meaning:** Pinning a specific provider version in requirements or using the latest while testing compatibility before upgrading.
**Usage:** "We pin the AWS provider to 4.40 in production until the security team approves 4.50."
**Related:** compatibility, upgrade, requirements, changelog
**Plain:** Choosing which release of a provider plugin a configuration uses: either fixing a specific version, or using the newest after testing it works before upgrading.
**Simple:** You keep your phone on last year's update until you've checked your favorite apps still work on the new one.

### Terraform Cloud
**Meaning:** A hosted service by HashiCorp that provides remote runs, state storage, run triggers and Sentinel policy as a service.
**Usage:** "Our CI pipeline starts a remote run in HCP Terraform."
**Related:** remote backend, Sentinel, private registry, VCS
**Plain:** A hosted service from HashiCorp that runs Terraform for you. It stores the record of resources, starts runs automatically and checks rules before changes are made.
**Simple:** Instead of baking at home, you send recipes to a shared kitchen that bakes, keeps the order log and checks food rules.

### HCP Terraform run trigger
**Meaning:** A link between workspaces that queues a run in a downstream workspace after a successful apply in the source workspace.
**Usage:** "A network change triggers a new plan in the application workspace."
**Related:** Terraform workspace, Terraform plan, Terraform apply
**Plain:** A link between two workspaces: after one finishes applying changes successfully, a new run is queued in the other.
**Simple:** When the bakery finishes a batch of bread, the sandwich shop next door automatically gets told to start making sandwiches.

### Terraform Sentinel
**Meaning:** Policy-as-a-code framework embedded in Terraform Cloud/Enterprise that enforces governance, required tags and approvals before apply.
**Usage:** "Sentinel rejects the plan because the resource lacks the required cost-center tag."
**Related:** policy, governance, compliance, deny
**Plain:** A rule-checking system built into Terraform's paid hosted products. It blocks changes that break company rules, like missing required labels or approvals, before they are applied.
**Simple:** A bouncer checks every guest for a wristband before letting them in; no wristband, no entry.

### Pulumi
**Meaning:** An infrastructure-as-code tool that uses general-purpose programming languages (TypeScript Go Python) instead of declarative configuration files.
**Usage:** "We chose Pulumi so the same team can write both the app code and the infra code in TypeScript."
**Related:** IaC SDK, programming language, state, stack
**Plain:** A tool for describing and building infrastructure using ordinary programming languages like TypeScript, Go or Python, instead of special configuration files.
**Simple:** Instead of filling out a fixed order form, you write the builder a note in your own words, with loops like "repeat for each room".

### Pulumi Stack
**Meaning:** A named isolation of state within a Pulumi project, similar to Terraform workspaces but backed by the chosen cloud backend.
**Usage:** "The dev stack uses the local backend; the prod stack uses the remote S3 backend."
**Related:** state isolation, backend, environment
**Plain:** A named, separate copy of a Pulumi project's record of resources, like a Terraform workspace. Each one is stored wherever the project's chosen storage is.
**Simple:** One board game, but separate save slots: one for family night, one for practice. Same rules, different games in progress.

### Pulumi Component
**Meaning:** A reusable package of Pulumi resources that can be shared across projects much like a Terraform module.
**Usage:** "We extracted the RDS component into a Pulumi library so multiple services share the same schema."
**Related:** component resource, package, abstraction
**Plain:** A reusable bundle of Pulumi resources that can be shared across projects, much like a Terraform module.
**Simple:** A LEGO kit for a car that you can build again in any city you make.

### Pulumi Output
**Meaning:** Exported values from a Pulumi stack that other stacks or CI steps can consume, such as endpoints or IDs.
**Usage:** "The stack output gives the API gateway URL to the downstream deployment pipeline."
**Related:** export value, cross-stack reference, CI
**Plain:** Values a Pulumi stack shares when it finishes, such as web addresses or IDs. Other stacks or automated steps can then read and use them.
**Simple:** After building a house, the builder hands over the address and the door code so the movers know where to go.

### Terraform Graph
**Meaning:** A directed graph of resource dependencies generated by terraform graph visualizing how resources depend on one another.
**Usage:** "We pipe the graph through dot to spot circular dependencies before they cause apply failures."
**Related:** dependency, resource, DOT, visualization
**Plain:** A map, produced by the terraform graph command, showing which resources depend on which others, with arrows pointing one way.
**Simple:** A recipe chart with arrows: boil water, then add pasta, then drain. You see what must happen before what.

### Drift Detection
**Meaning:** The process of identifying differences between the configuration and the actual live resources. Tools include Terraform plan and third-party drift detection.
**Usage:** "The CI job runs drift detection on every pull request to catch configuration changes made outside Terraform."
**Related:** state, reconcile, manual change, third-party
**Plain:** Finding differences between what the configuration says should exist and what is actually running. Terraform plan or separate tools can do this check.
**Simple:** Comparing your room against the photo of how it should look, and spotting the chair someone moved.

### Configuration Drift
**Meaning:** The gap between what the IaC configuration says should exist and what actually exists in the cloud. Drift accumulates when resources are changed manually.
**Usage:** "Drift was detected on the security group rules that were updated by the firewall team."
**Related:** drift detection, reconciliation, Terraform state
**Plain:** The gap between what the infrastructure code says should exist and what really exists in the cloud. It grows when people change things by hand.
**Simple:** The seating chart says Sam sits by the window, but kids swapped seats, so the real room no longer matches the chart.

### Terraform import
**Meaning:** Bringing an existing external resource into Terraform state so it can be managed going forward.
**Usage:** "We imported the legacy ALB so future changes are tracked by Terraform instead of ad-hoc."
**Related:** existing resource, Terraform state, resource address
**Plain:** Adding a resource that already exists, but was made outside Terraform, to Terraform's record so Terraform can manage it from now on.
**Simple:** You add the bike you already owned to the household inventory list so it gets tracked like everything else.

### Terraform Console
**Meaning:** An interactive REPL for evaluating Terraform expressions without applying any changes. Useful for testing functions and lookups.
**Usage:** "The console helped us verify the lookup expression for the dynamic bucket name."
**Related:** expression evaluation, debug, interpolation
**Plain:** An interactive prompt where you type Terraform expressions and see their results immediately, without changing any infrastructure. It's handy for testing functions and lookups.
**Simple:** A calculator app where you try out a formula before typing it into your budget spreadsheet.

### Terraform validate
**Meaning:** A static check that the configuration files are syntactically correct and internally consistent before any planning or apply.
**Usage:** "We run validate in the CI pipeline before plan so obviously broken configs never reach review."
**Related:** syntax check, CI, pre-commit hook
**Plain:** A quick check that configuration files are written correctly and make sense together, done before any preview or changes.
**Simple:** A spell checker underlines mistakes in your letter before you print or send anything.

### Terraform fmt
**Meaning:** Reformatting Terraform configuration files to the canonical style. Often auto-fixed in CI.
**Usage:** "The pre-commit hook runs fmt so the codebase never has inconsistent indentation."
**Related:** style auto-fix, pre-commit, readability
**Plain:** A command that rewrites Terraform configuration files into the standard layout and spacing. Teams often run it automatically.
**Simple:** A button in a writing app that tidies every paragraph to the same font and indentation at once.

### Terraform taint
**Meaning:** Marking a specific resource as tainted so the next apply destroys and recreates it. Used for forced recreation.
**Usage:** "We tainted the launch template so the next apply replaces the EC2 instance with the new image."
**Related:** resource replacement, resource lifecycle, terraform apply
**Plain:** Marking one resource so the next apply deletes and rebuilds it from scratch, even if nothing in its configuration changed.
**Simple:** You put a sticky note on a wobbly chair saying "replace", so next shopping trip it gets swapped for a new one.

### Terraform destroy
**Meaning:** The command that removes all resources tracked in the state file. Useful for cleanup in temporary environments.
**Usage:** "Destroy the dev environment after the hackathon so we do not leave paying resources running."
**Related:** apply, plan, cleanup, cost saving
**Plain:** The command that deletes every resource Terraform is tracking for that configuration. It's useful for cleaning up temporary setups.
**Simple:** After the party, you take down every decoration you put up, leaving the room empty again.

### Terraform Providers Registry
**Meaning:** The public index of published Terraform providers where anyone can find and use integrations for almost any service.
**Usage:** "We found a community provider for the DNS service and added it to the requirements."
**Related:** source, version, community, provider
**Plain:** A public online catalog of published Terraform provider plugins, where anyone can find integrations for many different services.
**Simple:** An app store where you search for the plugin that connects to the service you use.

### Terraform Backend
**Meaning:** Configuration that tells Terraform where to store state and how to lock it. Supported backends include S3 GCS Azure and Terraform Cloud.
**Usage:** "The backend configuration specifies the S3 bucket and key for our state file."
**Related:** remote state, locking, consistency, configuration
**Plain:** Settings telling Terraform where to store its record of resources and how to lock it during changes. Options include several cloud storage services and Terraform Cloud.
**Simple:** Deciding whether the family calendar lives on the fridge or in a shared phone app, and who may hold the pen.

### Terraform remote state storage
**Meaning:** Storage of Terraform state in a shared backend outside the local working directory. Locking support depends on the backend.
**Usage:** "Our team stores state in S3 and enables lock files to prevent concurrent writes."
**Related:** Terraform backend, Terraform state, state locking
**Plain:** Keeping Terraform's record of resources in a shared place instead of on one person's computer. Whether it can be locked during changes depends on where it's stored.
**Simple:** The team's score sheet sits on a shared online drive instead of one player's notebook, so everyone sees the same score.

### Terraform Cloud Private Registry
**Meaning:** A curated catalog of Terraform modules and providers that an organization hosts internally for reuse across teams.
**Usage:** "The internal module registry serves our custom VPC module to every team without publishing to the public registry."
**Related:** module registry, internal, reusable, organization
**Plain:** An organization's own internal catalog of Terraform modules and providers, shared between its teams without publishing them publicly.
**Simple:** A company cookbook passed around only to staff kitchens, not sold in bookstores.

### Pulumi CLI
**Meaning:** The command-line interface for creating projects, selecting stacks and managing infrastructure with Pulumi.
**Usage:** "I used the Pulumi CLI to preview changes to our staging stack."
**Related:** Pulumi stack, Pulumi preview, pulumi up
**Plain:** The command-line tool for Pulumi. You type commands to create projects, choose stacks and preview or make infrastructure changes.
**Simple:** Typing short commands into a remote control's keypad to switch channels and set recordings.

### pulumi up
**Meaning:** A CLI command that creates or updates resources in the selected stack to match the Pulumi program.
**Usage:** "We ran pulumi up to deploy the new queue to the staging stack."
**Related:** Pulumi preview, Pulumi stack, pulumi destroy
**Plain:** A Pulumi command that creates or updates resources in the selected stack so they match what the Pulumi program describes.
**Simple:** You press "Build" in a game, and the town on screen changes to match the plan you drew.

### Terraform Versions
**Meaning:** Compatibility between the Terraform CLI version the provider version and the backend features. Upgrading one may require upgrading the others.
**Usage:** "We upgraded Terraform 1.2.0 and the AWS provider from 3.70 to 4.00 together."
**Related:** CLI version, provider version, backward compatibility
**Plain:** Making the Terraform tool, its provider plugins and its storage features work together. Upgrading one of them may force upgrading the others too.
**Simple:** Updating your phone means some old apps stop working until they get updated too.

### Terraform Cloud Sentinel Policy
**Meaning:** Policy-as-a-code framework that enforces guardrails such as required tags cost-center budgets and approved regions before a run can apply.
**Usage:** "The Sentinel policy blocks the apply because the resource would exceed the monthly budget tag."
**Related:** governance, policy as code, compliance
**Plain:** A rule in Terraform's hosted service that must pass before changes are applied, such as requiring labels, staying within budget or using approved locations.
**Simple:** A parent's rule on a shopping app: any order over the allowance or missing a note gets blocked before checkout.

### IaC GitOps
**Meaning:** Storing IaC configuration in a Git repository and applying changes via a CI/CD system or an operator that watches the repo and applies plan/apply automatically.
**Usage:** "We moved to IaC GitOps so every PR triggers a Terraform plan in the preview environment."
**Related:** GitOps, continuous deployment, reconciliation
**Plain:** Keeping infrastructure code in a Git repository (a shared, tracked code folder) and letting an automated system preview and apply changes whenever that code changes.
**Simple:** Changing the recipe in the shared cookbook is enough; the kitchen robot reads the new page and cooks the updated dish.

### Terraform Override
**Meaning:** Passing variable values from the command line or environment to override defaults in the configuration.
**Usage:** "We override the instance count via -var instance_count=3 so the same config runs in different sizes."
**Related:** input variable, command line, environment variable
**Plain:** Supplying variable values from the command line or environment to replace the defaults written in the configuration.
**Simple:** A recipe says two eggs, but today you tell the cook "use three" without rewriting the recipe card.

### Terraform Data Source
**Meaning:** A read-only resource that fetches data from an external system (DNS IP zone ID) so the configuration can use it without managing it.
**Usage:** "The data source reads the existing VPC ID so the module can reference it without importing."
**Related:** read-only lookup, provider, resource
**Plain:** A read-only lookup that fetches information from an outside system so the configuration can use it, without Terraform managing that thing.
**Simple:** You check the bus timetable to plan your trip, but you don't run the buses.

### Pulumi Preview
**Meaning:** A read-only preview of the changes Pulumi will make before apply similar to Terraform plan but in a general-purpose language.
**Usage:** "We run preview before every deploy to confirm the diff matches expectations."
**Related:** plan, dry run, resource changes
**Plain:** A read-only preview of the changes Pulumi would make, similar to Terraform plan. Nothing is changed when you run it.
**Simple:** Previewing an edited photo before saving: you see the result, but the original stays untouched.

### terraform workspace select
**Meaning:** A Terraform CLI command that changes which workspace and state subsequent commands use in the current working directory.
**Usage:** "I ran terraform workspace select staging before checking the plan."
**Related:** Terraform workspace, Terraform state, Terraform plan
**Plain:** A Terraform command that switches which workspace, and which record of resources, later commands in the current folder will use.
**Simple:** Switching the game's save slot from "practice" to "real" before you start playing.

### Terraform destroy plan
**Meaning:** A preview of the changes needed to remove managed resources in the current state. Running terraform plan -destroy alone makes no changes.
**Usage:** "The destroy plan listed a shared database, so we stopped to check the selected workspace."
**Related:** Terraform plan, Terraform destroy, Terraform state
**Plain:** A preview of what would be removed if you deleted all managed resources. Running terraform plan -destroy by itself only shows this list and changes nothing.
**Simple:** Before emptying the trash folder, the app lists every file that would be gone forever, so you can stop if one matters.

### IaC Testing
**Meaning:** Validating IaC configurations with unit tests property-based tests or snapshot tests before merging.
**Usage:** "We use Terratest to spin up real resources and assert the expected endpoints are reachable."
**Related:** Terratest, integration testing, CI
**Plain:** Checking infrastructure code with automated tests, such as small unit checks, random-input checks or saved-result comparisons, before the changes are merged.
**Simple:** Building a model bridge and loading it with toy cars before building the real one.

### Terraform Enterprise
**Meaning:** The self-hosted distribution of Terraform for teams that need to manage their own infrastructure for shared runs and state.
**Usage:** "We host Terraform Enterprise inside our network so runs can reach private services."
**Related:** HCP Terraform, remote execution, private registry
**Plain:** The version of Terraform's shared service that a company installs and runs on its own machines, for team runs and shared records of resources.
**Simple:** Instead of using a public laundromat, a company buys its own washing machines for the office basement.

### Pulumi SDK
**Meaning:** The software development kit for writing Pulumi programs in the chosen language. It handles state management resource updates and deployment.
**Usage:** "The TypeScript SDK lets us use native language features like loops and conditionals in infra code."
**Related:** Pulumi program, resource, deployment
**Plain:** The libraries you use to write Pulumi programs in your chosen language. They handle tracking resources, updating them and deploying changes.
**Simple:** A toolbox that comes with a building kit, so you only decide what to build while the tools do the fiddly parts.

### Terraform provider version constraints
**Meaning:** Rules in required_providers that specify which releases of a provider a configuration can use.
**Usage:** "We set a version constraint to exclude the next major release until we finish testing."
**Related:** Terraform provider, dependency lock file, terraform init
**Plain:** Rules that say which releases of a provider plugin a Terraform setup is allowed to use, such as blocking a newer major release.
**Simple:** A note on the shopping list: any brand of milk, but not the new formula yet.

### Terraform Configuration Language HCL
**Meaning:** The declarative syntax used to write Terraform configurations. HCL2 is the current version with support for functions and modules.
**Usage:** "The configuration uses HCL2 interpolation to dynamically set the CIDR block."
**Related:** HCL, expression, module
**Plain:** The language used to write Terraform configurations, where you describe what should exist rather than steps to take. HCL2, the current version, supports functions and modules.
**Simple:** Writing "a blue room with two windows" on a sheet, instead of listing every brushstroke and nail.

### Pulumi Config
**Meaning:** Key-value settings for a Pulumi stack that can be set via CLI flags environment variables or a config file. They are separate from the program code.
**Usage:** "We used pulumi config set --secret to keep the database password encrypted in the stack configuration."
**Related:** stack, secret, configuration file
**Plain:** Named settings for a Pulumi stack, kept separate from the program code. They can be set with commands, environment variables or a config file.
**Simple:** A game lets you set difficulty and volume in the options menu without changing the game itself.

### Terraform module registry
**Meaning:** A catalog of reusable modules that Terraform can download by source address and version.
**Usage:** "We use the community VPC module so we do not reinvent the wheel for every project."
**Related:** module source, version, public registry
**Plain:** A catalog of reusable modules that Terraform can download using an address and a version number.
**Simple:** A library of sewing patterns where you ask for one by name and edition and get it mailed to you.

### Terraform graph DOT output
**Meaning:** The text representation of dependencies emitted by terraform graph. Graphviz can turn this DOT data into a diagram.
**Usage:** "We saved the graph as graph.dot and ran dot -Tpng graph.dot -o graph.png."
**Related:** Graphviz, dependency graph, Terraform graph
**Plain:** The text version of the dependency map that terraform graph prints. A drawing tool called Graphviz can turn this text into a picture.
**Simple:** A list like "kitchen connects to hall, hall connects to bedroom" that an app turns into a floor plan drawing.

### Pulumi Automation API
**Meaning:** A library that lets an application run Pulumi operations such as previews and stack updates from code.
**Usage:** "Our test service uses the Automation API to create a temporary stack for each test run."
**Related:** Pulumi SDK, Pulumi stack, Pulumi preview
**Plain:** A library that lets your own application start Pulumi actions, such as previews and stack updates, by calling code instead of typing commands.
**Simple:** A smart home app presses the oven's buttons for you, so you never touch the oven's panel.

### Terraform for_each
**Meaning:** A Terraform argument that creates a separate resource or module instance for each key in a map or member of a set of strings.
**Usage:** "We used for_each to create one queue per region, keyed by region name."
**Related:** Terraform module, resource instance, map, set
**Plain:** A Terraform setting that makes one separate copy of a resource or module for each key in a map or each name in a set.
**Simple:** Given a guest list, you print one name card per guest, each with its own name.

### IaC Linting
**Meaning:** Static analysis of IaC configuration to catch bugs style issues and policy violations before they reach the pipeline.
**Usage:** "We run tflint in the CI pipeline to detect unused variables and bad practice."
**Related:** static analysis, CI, pre-commit hook
**Plain:** Automatically reading infrastructure code, without running it, to catch bugs, messy style and rule breaks before the code goes further.
**Simple:** A teacher skims your essay for spelling slips and missing sections before you hand it in.

### Pulumi Program
**Meaning:** A script written in a general-purpose language that defines and deploys infrastructure. The program runs once to create or update the stack.
**Usage:** "The Pulumi program reads the config and calls the SDK to create resources."
**Related:** Pulumi SDK, deployment, stack
**Plain:** A script in an ordinary programming language that describes infrastructure. Running it creates or updates the stack to match.
**Simple:** A shopping script you write: "buy milk; for each guest, buy a cupcake." Running it fills the cart.

### HCP Terraform workspace notifications
**Meaning:** A workspace setting that sends messages to configured destinations when selected run events occur.
**Usage:** "Our team receives a notification when a production run fails."
**Related:** webhook, HCP Terraform, run status
**Plain:** A workspace setting that sends messages to places you choose whenever certain run events happen.
**Simple:** A delivery app texts you when your order is packed, and again when it's delivered.

### IaC Version Control
**Meaning:** Storing IaC configuration in a version control system so changes are tracked reviewed and reversible.
**Usage:** "All Terraform configuration lives in the Git repository so pull requests review every change."
**Related:** Git, commit history, code review, rollback
**Plain:** Keeping infrastructure code in a version control system, so every change is recorded, can be reviewed, and can be undone.
**Simple:** A shared document keeps every edit with a name and date, so you can see who changed what and roll back.

### HCP Terraform VCS workflow
**Meaning:** A workflow that connects a workspace to a version control repository so relevant code changes can start runs.
**Usage:** "Opening a pull request prompted a speculative plan for the connected workspace."
**Related:** version control, speculative plan, Terraform workspace
**Plain:** Connecting a workspace to a code repository, so that relevant code changes there can start Terraform runs.
**Simple:** Changing the recipe page in the shared cookbook automatically tells the kitchen to start a fresh batch.

### Pulumi StackReference
**Meaning:** A way for a Pulumi program to read outputs exported by another stack without managing its resources.
**Usage:** "Our application reads the network stack’s subnet IDs through a StackReference."
**Related:** Pulumi stack, stack output, dependency
**Plain:** A way for one Pulumi program to read values another stack has shared, without taking control of that stack's resources.
**Simple:** You read the neighbor's Wi-Fi name off their fridge note to set up a guest device, without owning their router.

### Ansible (playbook)
**Meaning:** An open-source, agentless automation and configuration management tool that connects to machines over SSH or WinRM and applies tasks defined in YAML playbooks using idempotent modules, organised into reusable roles and inventories.
**Usage:** "Don't SSH in and edit nginx.conf by hand; add it to the Ansible role and rerun the playbook."
**Related:** configuration management, Infrastructure as Code (IaC), idempotency, YAML
**Plain:** A free tool that sets up and updates many computers automatically, following step-by-step instructions written in simple text files, without installing extra software on them.
**Simple:** Like a checklist read aloud to a whole room of workers, who all set up their desks exactly the same way.

### AWS CloudFormation
**Meaning:** Amazon Web Services' native infrastructure-as-code service: resources are declared in JSON or YAML templates and deployed as stacks, with AWS computing changes, ordering creation and rolling back on failure.
**Usage:** "Put the new queue in the CloudFormation template; don't create it in the console or it will drift."
**Related:** Infrastructure as Code (IaC), Terraform, stack, drift detection
**Plain:** An Amazon service where you describe all the cloud pieces you need in a text file, and it builds and updates them for you.
**Simple:** Handing a builder a detailed blueprint, and they build the house and fix anything that doesn't match it.

### configuration management
**Meaning:** Keeping the configuration of servers and systems, such as installed packages, files, users and services, in a known, documented desired state, enforced automatically by tools like Ansible, Puppet, Chef or Salt to prevent drift.
**Usage:** "Every box is under configuration management now, so a rebuilt server comes up identical to the old one."
**Related:** Ansible (playbook), Infrastructure as Code (IaC), configuration drift, desired state (declarative configuration)
**Plain:** Automatically making sure every computer is set up exactly as intended, and fixing any that have drifted from that setup.
**Simple:** A franchise manual making every branch of a café use the same recipes, layout and prices, checked regularly.

### immutable infrastructure
**Meaning:** An operating model where servers and containers are never modified after deployment; any change is made by building a new image and replacing the old instances. This removes configuration drift and makes rollbacks and reproducibility simpler.
**Usage:** "We don't patch running nodes; with immutable infrastructure we bake a new image and roll the fleet."
**Related:** Infrastructure as Code (IaC), golden image, blue-green deployment, configuration drift
**Plain:** Instead of fixing or updating a running server, you build a fresh one with the changes and throw the old one away.
**Simple:** Instead of repainting a printed poster, you print a new corrected poster and replace the old one.

### Infrastructure as Code (IaC)
**Meaning:** Managing servers, networks, databases and other infrastructure through machine-readable definition files kept in version control, applied by tools like Terraform or CloudFormation, instead of manual setup. Enables review, repeatability and automated provisioning.
**Usage:** "If the load balancer isn't in IaC it doesn't exist; open a PR against the Terraform repo."
**Related:** Terraform, AWS CloudFormation, GitOps, immutable infrastructure
**Plain:** Describing computers, networks and other technical setup in text files that tools use to build it automatically, instead of setting everything up by hand.
**Simple:** Like a recipe that lets anyone recreate the same cake exactly, instead of a cook who works from memory.
