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
**Meaning:** Updating Terraform's state file to match the real resources, including changes made outside Terraform. Plan and apply do this automatically. The separate refresh command is deprecated in favor of -refresh-only, which shows the changes before saving them.
**Usage:** "Someone edited the security group by hand, run a refresh-only plan to see the drift."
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
**Meaning:** The former name of HashiCorp's hosted Terraform service, called HCP Terraform since 2024. It provides remote runs, state storage, run triggers and policy checks.
**Usage:** "Our CI pipeline starts a remote run in HCP Terraform."
**Related:** HCP Terraform run trigger, remote backend, Sentinel, private registry
**Plain:** The old name of a hosted service that runs Terraform for you, now called HCP Terraform. It stores the record of resources, starts runs automatically and checks rules before changes are made.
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
**Meaning:** Marking a resource so the next apply destroys and recreates it. The terraform taint command is deprecated; the recommended way is the -replace option of plan and apply, which shows the replacement in the plan first.
**Usage:** "Don't taint it, run apply with -replace so we can review the plan."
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

### ARM templates and Bicep
**Meaning:** Azure's native infrastructure-as-code formats: ARM templates are JSON documents describing resources to deploy, and Bicep is a more concise language that compiles to ARM templates.
**Usage:** "Rewrite the ARM JSON in Bicep; it's half the lines and has real modules."
**Related:** Infrastructure as Code (IaC), AWS CloudFormation, Terraform Module
**Plain:** Azure's own ways of writing down, in files, which cloud resources to create. Bicep is a shorter, easier-to-read form of the older template format.
**Simple:** Two ways to write the same recipe: a long formal version and a short card that says the same thing.

### AWS CDK (Cloud Development Kit)
**Meaning:** A framework for defining AWS infrastructure in general-purpose languages such as TypeScript or Python, using reusable constructs that synthesize into CloudFormation templates for deployment.
**Usage:** "With CDK we loop over services in TypeScript instead of copying CloudFormation YAML."
**Related:** AWS CloudFormation, Infrastructure as Code (IaC), Pulumi
**Plain:** A tool that lets developers describe cloud setups in an ordinary programming language, which it then turns into the provider's deployment files.
**Simple:** Describing a house in plain sentences and having software draw the detailed blueprints.

### Chef, Puppet and Salt (configuration management tools)
**Meaning:** Established configuration-management tools that keep servers in a declared state, typically via agents that pull configuration from a central server: Chef uses Ruby recipes, Puppet a declarative manifest language, Salt YAML states over a message bus.
**Usage:** "The legacy fleet is still managed by Puppet; new hosts are baked images."
**Related:** configuration management, Configuration drift, Ansible (playbook)
**Plain:** Older tools that keep many servers set up the same way, automatically fixing any machine that has drifted from the agreed setup.
**Simple:** A building manager who walks every floor daily, resetting each thermostat to the agreed temperature.

### cloud-init (user data)
**Meaning:** The standard first-boot initialization system for cloud VMs that reads user data and metadata to set hostnames, create users, install packages, write files and run scripts.
**Usage:** "Pass the bootstrap script as user data and cloud-init runs it on first boot."
**Related:** machine image (AMI, VM image), Cloud metadata service (IMDS), Launch template / launch configuration
**Plain:** A setup helper that runs the first time a cloud computer starts, following instructions you supplied to install and configure things.
**Simple:** A welcome note in a new flat telling the first tenant what to switch on and where things go.

### Crossplane
**Meaning:** An open-source Kubernetes add-on that provisions and manages cloud resources as Kubernetes custom resources, letting platform teams offer composed, self-service infrastructure APIs reconciled by controllers.
**Usage:** "Teams request a database by applying a Crossplane claim; the composition creates the rest."
**Related:** CRD (CustomResourceDefinition), Controller / reconciliation loop, Infrastructure as Code (IaC)
**Plain:** A tool that lets teams order cloud services, like databases, the same way they request apps in Kubernetes, and keeps them matching the request.
**Simple:** A vending machine for infrastructure: pick a database, and the machine fetches and maintains it.

### declarative vs imperative infrastructure
**Meaning:** Declarative tools take a description of the desired end state and compute the changes needed; imperative approaches script the exact steps. Declarative definitions are easier to diff and re-run; imperative scripts give finer control.
**Usage:** "Terraform is declarative; the old bash scripts were imperative and broke on re-runs."
**Related:** desired state (declarative configuration), Infrastructure as Code (IaC), idempotent provisioning
**Plain:** Two styles of setting up systems: describe what the finished result should look like and let the tool work it out, or list every step yourself.
**Simple:** Telling a taxi driver the address, versus giving them every turn.

### configuration templating (Jinja, Go templates, Helmfile)
**Meaning:** Generating configuration files from templates filled with variables and logic, such as Jinja in Ansible or Go templates in Helm and Helmfile, so one template serves many environments.
**Usage:** "The prod and staging configs come from one Jinja template with different vars."
**Related:** Helm values, Helm chart, Kustomize
**Plain:** Making many settings files from one pattern with blanks, filled in differently for each setup, so they stay consistent.
**Simple:** A form letter where only the name and address change for each recipient.

### idempotent provisioning
**Meaning:** Infrastructure automation designed so that running it repeatedly converges on the same state, changing only what differs and making no changes when the system already matches.
**Usage:** "The playbook is idempotent, so we run it every hour to correct drift."
**Related:** Idempotency, Configuration drift, declarative vs imperative infrastructure
**Plain:** Setup automation that is safe to run again and again: it only fixes what is wrong and leaves correct things alone.
**Simple:** Making the bed: if it's already made, doing it again changes nothing.

### inventory (Ansible inventory)
**Meaning:** The list of hosts Ansible manages, organized into groups with per-host and per-group variables; it can be a static file or a dynamic script or plugin that queries a cloud API.
**Usage:** "Use the dynamic inventory so new web servers are picked up by their tags."
**Related:** Ansible (playbook), configuration management, idempotent provisioning
**Plain:** The list of machines an automation tool looks after, sorted into groups with their own settings.
**Simple:** A teacher's class register, grouped by table, listing who sits where.

### OpenTofu
**Meaning:** An open-source, community-governed fork of Terraform created after Terraform's license change, compatible with Terraform configurations, providers and state while adding its own features.
**Usage:** "We swapped the binary to OpenTofu; the modules and state worked unchanged."
**Related:** Terraform Module, Terraform State, Infrastructure as Code (IaC)
**Plain:** A free, community-run version of the popular Terraform tool for setting up cloud resources from files. Existing setups mostly work with it as they are.
**Simple:** A community-run copy of a favorite recipe book after the publisher changed its rules.

### policy as code (OPA, Sentinel)
**Meaning:** Writing security, compliance and operational rules as version-controlled code, evaluated automatically against infrastructure plans, Kubernetes objects or API requests by engines such as Open Policy Agent or Sentinel.
**Usage:** "Policy as code blocks any plan that opens port 22 to the internet."
**Related:** Terraform Sentinel, Admission controller, Infrastructure as Code (IaC)
**Plain:** Writing company rules, such as security requirements, as code that a computer checks automatically before changes are allowed.
**Simple:** An automatic turnstile that only lets through tickets meeting the rules, instead of a guard checking by eye.

### state locking (Terraform state lock)
**Meaning:** Taking an exclusive lock on remote infrastructure-as-code state during plan or apply so concurrent runs cannot write conflicting updates and corrupt it.
**Usage:** "Apply failed on a state lock; the other pipeline is still running."
**Related:** Terraform State, Terraform Backend, Terraform remote state storage
**Plain:** A safety catch that lets only one person or job change the shared record of cloud resources at a time.
**Simple:** A shared document that locks while one person edits, so two people can't overwrite each other.

### Terraform count and dynamic blocks
**Meaning:** Terraform features for repetition: the count meta-argument creates a number of instances of a resource, and dynamic blocks generate repeated nested configuration blocks from a collection.
**Usage:** "Use a dynamic block for the ingress rules instead of copying ten identical blocks."
**Related:** Terraform for_each, Terraform Module, Terraform Configuration Language HCL
**Plain:** Shortcuts in Terraform to create many similar things, or many similar settings inside one thing, without writing each one out.
**Simple:** Telling a printer to print ten copies instead of sending the page ten times.

### Terraform variables, outputs and locals
**Meaning:** A Terraform module's interface and helpers: input variables receive values from callers, outputs expose values to callers or other configurations, and locals name computed expressions used inside the module.
**Usage:** "Expose the bucket name as an output and pass the region in as a variable."
**Related:** Terraform Module, Terraform State, Terraform Configuration Language HCL
**Plain:** Settings you hand into a Terraform setup, results it hands back, and shortcuts it uses internally to avoid repeating itself.
**Simple:** A coffee machine: you choose size and strength, it gives back a cup, and it keeps its own internal settings.

### Terragrunt
**Meaning:** A thin wrapper around Terraform and OpenTofu that keeps configurations DRY across many environments and modules, generating backend and provider settings and managing dependencies between stacks.
**Usage:** "Each environment folder is just a terragrunt.hcl pointing at the shared module."
**Related:** Terraform Module, OpenTofu, Terraform Backend
**Plain:** A helper tool around Terraform that saves teams from copying the same settings into every environment folder.
**Simple:** A master template for a wedding invitation where each guest's card just fills in the name.

### Terraform moved and removed blocks
**Meaning:** Configuration blocks for refactoring state safely: moved tells Terraform a resource changed address so it is renamed rather than destroyed and recreated, and removed drops a resource from state without destroying it.
**Usage:** "Add a moved block when wrapping it in a module, or Terraform will recreate the database."
**Related:** Terraform State, Terraform import, Terraform Plan
**Plain:** Notes in Terraform files that say a resource was renamed or should be forgotten, so the tool doesn't delete and rebuild real things by mistake.
**Simple:** Filing a change-of-address form so your post follows you instead of being returned to sender.

### Terraform dependency lock file (.terraform.lock.hcl)
**Meaning:** A file that records the exact provider versions and checksums chosen at init, so every machine uses the same ones. It belongs in version control. It locks providers only, not remote modules, and may need hashes for several platforms.
**Usage:** "CI fails on the checksum because the lock file has only macOS hashes, add the Linux ones."
**Related:** Terraform provider version constraints, Terraform Provider, lockfile, Terraform Module
**Plain:** A list of the exact versions of the extensions used, so everyone gets the same ones.
**Simple:** Noting the exact paint code so the next tin matches the wall.

### Terraform lifecycle block (prevent_destroy, ignore_changes)
**Meaning:** Settings that alter how Terraform treats a resource: create a replacement before destroying the old one, refuse plans that would destroy it, or ignore changes to certain attributes. Deleting the resource block also removes its destroy protection, and ignoring too much hides real drift.
**Usage:** "Put prevent_destroy on the database, so a change that forces a replacement fails the plan."
**Related:** Terraform Plan, Configuration Drift, Terraform destroy, Terraform moved and removed blocks
**Plain:** Rules for single parts, such as never delete this one or build the new one before removing the old.
**Simple:** A "do not demolish" plaque on one building in the renovation plan.

### resource targeting (terraform apply -target)
**Meaning:** Limiting a plan or apply to selected resources and what they depend on. It is an emergency tool for recovery, because routine use leaves the rest of the state out of step with the code.
**Usage:** "Use -target to repair the network first, then run a full plan right after."
**Related:** Terraform Apply, Terraform State, Configuration Drift, Terraform Graph
**Plain:** Only one part of the planned changes is carried out, and the rest is left for later.
**Simple:** Fixing just the leaking tap while the rest of the renovation waits.

### Terraform provisioner (local-exec, remote-exec)
**Meaning:** A block that runs a script locally or on a new machine when a resource is created. HashiCorp calls it a last resort, since its effects are not in the state and a failure leaves the resource tainted. Cloud-init, prebuilt images or Ansible are better places.
**Usage:** "Replace the remote-exec provisioner with cloud-init, it breaks whenever SSH comes up late."
**Related:** cloud-init, machine image, Ansible, Terraform taint
**Plain:** A script that runs once when something is created. The tool does not know what the script changed.
**Simple:** Asking the delivery driver to also hang the pictures, with nobody checking the result.

### terraform test (.tftest.hcl)
**Meaning:** Terraform's built-in test command, which runs plans or real applies from test files and checks assertions. Providers can be mocked. Tests that apply create real, billable resources and must clean them up.
**Usage:** "Cover the naming rules with terraform test in plan mode, that needs no cloud account."
**Related:** IaC Testing, Terraform Module, mock, Terraform validate
**Plain:** An automatic check that a building plan for servers produces what it is supposed to.
**Simple:** Baking one test cake before sending the recipe to every branch.

### ephemeral values (Terraform ephemeral resources, write-only arguments)
**Meaning:** Values that Terraform uses during a run but never writes to the plan or state file, intended for passwords and tokens. Ordinary sensitive values are only hidden in the output and still sit in the state in plain text.
**Usage:** "Marking it sensitive isn't enough, use an ephemeral value so the password never reaches the state."
**Related:** Terraform State, Secret manager, Dynamic secrets, Terraform remote state storage
**Plain:** Secrets are used briefly and then forgotten instead of being stored in the records.
**Simple:** Whispering the safe code to the locksmith instead of writing it on the invoice.

### Atlantis (Terraform pull request automation)
**Meaning:** A self-hosted service that runs Terraform plans on pull requests, posts the result as a comment and applies on command after approval. Its credentials can change all infrastructure, so anyone able to edit code in a pull request must be trusted.
**Usage:** "Comment atlantis apply once the plan is approved, nobody runs it from a laptop any more."
**Related:** Terraform Plan, state locking, HCP Terraform VCS workflow, IaC GitOps
**Plain:** Planned changes to servers are shown and approved in the same place where the code is reviewed.
**Simple:** The architect's drawing pinned to the building application, signed before any digging starts.

### Checkov and tfsec (IaC security scanners)
**Meaning:** Tools that scan Terraform, CloudFormation or Kubernetes files for risky settings such as public buckets or open ports, before anything is deployed. The tfsec checks have moved into Trivy. They see the code, not what someone changed by hand later.
**Usage:** "Checkov blocked the merge because the new security group allows SSH from anywhere."
**Related:** IaC Linting, policy as code, Trivy and Grype, Security group
**Plain:** They check the plans for your servers for security mistakes before anything is built.
**Simple:** A fire inspector who reads the blueprint and spots the missing exit.

### LocalStack (local AWS emulator)
**Meaning:** A tool that imitates many AWS services in a container on your own machine, so code and infrastructure definitions can be tried without an AWS account. Since March 2026 current releases need a LocalStack account and token, and the open-source repository is archived. Behaviour, permissions and limits differ from AWS in places.
**Usage:** "It passed against LocalStack but failed in AWS, because the real role lacked the permission."
**Related:** S3, AWS Lambda, integration test, Terraform Provider
**Plain:** An imitation of the cloud on your own computer for practising and testing.
**Simple:** A flight simulator: great for practice, but you never feel real wind.

### SOPS (encrypted secrets in Git, age)
**Meaning:** A tool that encrypts only the values in YAML, JSON or env files and leaves the keys readable, using a cloud KMS, age or PGP. Secrets can be versioned beside the code, and diffs still show which entry changed.
**Usage:** "Edit the file through SOPS and commit it, Flux decrypts it in the cluster."
**Related:** Sealed Secrets, KMS, Flux, Secret manager
**Plain:** Passwords can be stored next to the code because only the secret parts are scrambled.
**Simple:** A form with blacked-out answers: you see which questions exist, not what was written.

### Packer (machine image builder)
**Meaning:** A HashiCorp tool that builds machine images for clouds and hypervisors from one template: it starts a temporary machine, runs the setup and saves the result. Servers then boot ready to use instead of installing software at start.
**Usage:** "Bake the agent into the image with Packer, scaling out takes four minutes too long."
**Related:** machine image, immutable infrastructure, VM Template / Gold Image, Ansible
**Plain:** It creates a finished template from which identical servers can be started right away.
**Simple:** Cooking and freezing meals on Sunday instead of starting from raw ingredients every evening.

### Ansible role and collection (Ansible Galaxy)
**Meaning:** A role bundles tasks, handlers, templates and default variables for one purpose in a fixed folder layout. A collection packages roles, modules and plugins for distribution, often through Ansible Galaxy. Pin versions, as with any dependency.
**Usage:** "Move the nginx tasks into an Ansible role, three playbooks have copied them already."
**Related:** Ansible, inventory, configuration templating, Version pinning
**Plain:** Reusable building blocks for setting up servers, which can be shared with others.
**Simple:** A ready-made toolbox labelled "bathroom" that any plumber in the firm can grab.

### Ansible Vault
**Meaning:** Ansible's built-in encryption for variable files or single values, unlocked with a password at run time. It is not related to HashiCorp Vault, a secrets server. Whoever has the password can read every version in the Git history.
**Usage:** "Encrypt the group variables with Ansible Vault and give CI the password as a masked variable."
**Related:** Ansible, SOPS, Secret manager, HashiCorp Vault
**Plain:** Secret settings for server setup are stored in scrambled form and opened with a password.
**Simple:** A locked drawer in the shared filing cabinet, with one key for the whole team.

### HashiCorp Vault (OpenBao)
**Meaning:** A secrets server that stores credentials, issues short-lived ones on demand and encrypts data as a service, with policies and an audit log. OpenBao is its open-source fork. After a restart Vault is sealed and must be unsealed before it answers.
**Usage:** "The app gets a database login from Vault that expires after an hour."
**Related:** Dynamic secrets, Secret manager, Secret rotation, KMS
**Plain:** A central, guarded safe for passwords that hands out temporary ones and notes who asked.
**Simple:** A cloakroom attendant who gives out numbered keys and collects them again after closing.

### pets vs cattle (snowflake server)
**Meaning:** A comparison for how servers are treated. Pets are named, hand-tuned and nursed back to health, while cattle are numbered, identical and replaced. A snowflake server is a pet whose manual changes nobody can reproduce.
**Usage:** "That build host is a pet: nobody dares to reboot it and nobody knows how it was set up."
**Related:** immutable infrastructure, Configuration Drift, idempotent provisioning, Autoscaling group
**Plain:** Some servers are cared for one by one, others are simply replaced when they break.
**Simple:** A family heirloom watch you repair versus a biro you throw away.

### NixOS and Nix flakes (declarative Linux)
**Meaning:** NixOS is a Linux distribution whose whole system is built from one declarative configuration, with atomic upgrades and rollback from the boot menu. Flakes pin the inputs of Nix projects in a lock file. The language and error messages take time to learn.
**Usage:** "The update broke the display, so I booted the previous NixOS generation and was back in a minute."
**Related:** Immutable OS, desired state, reproducible build, Package manager
**Plain:** A computer system described completely in one file. After a failed change you simply return to the earlier version.
**Simple:** Rebuilding the same sandcastle from a mould instead of patching it by hand.

### Terraform
**Meaning:** A tool that creates and changes infrastructure from declarative configuration files. It records what it manages in a state file, shows a plan of the differences and applies them through provider plugins.
**Usage:** "Don't click it together in the console, add it to Terraform so we can review it."
**Related:** OpenTofu, Terraform resource block (resource), plan file (terraform plan -out), state file
**Plain:** You write down which servers, networks and databases you want, and the tool creates them to match.
**Simple:** An architect's drawing plus a builder who compares it with the house and changes only what differs.

### terraform init
**Meaning:** The first command in a working directory. It downloads the required providers and modules, configures the state backend and records provider versions in a lock file. It is safe to run again.
**Usage:** "You changed the backend, so run terraform init again before planning."
**Related:** provider, module source and version, dependency lock file, backend
**Plain:** The setup step that fetches everything Terraform needs before it can do any work.
**Simple:** Laying out all the ingredients and tools before you start cooking.

### terraform state mv and state rm
**Meaning:** Commands that edit Terraform's records only: state mv changes the address of a tracked object, and state rm makes Terraform forget one while the real resource keeps running. Back up state before using them.
**Usage:** "We renamed the module, so state mv it or the plan will destroy and recreate everything."
**Related:** resource address, moved block, terraform import, state file corruption (state recovery)
**Plain:** They fix Terraform's notes about what it owns, without touching the actual servers.
**Simple:** Renaming or crossing off a line in an inventory list. The chair itself stays in the room.

### terraform output
**Meaning:** A command that prints the output values a configuration exports, such as addresses or IDs, read from state. With -json or -raw the values can feed scripts.
**Usage:** "Grab the load balancer address with terraform output -raw and pass it to the smoke test."
**Related:** root module and child module, terraform show, sensitive value (sensitive = true)
**Plain:** It shows the handful of results you asked Terraform to report, such as the address of a new server.
**Simple:** The receipt after an order that lists just the numbers you need, like the pickup code.

### terraform show
**Meaning:** A command that renders the current state or a saved plan file in readable form, or as JSON with -json for other tools to check.
**Usage:** "Run terraform show -json on the plan and feed it to the policy check."
**Related:** plan file (terraform plan -out), terraform output, state file
**Plain:** It lets you read what Terraform currently knows, or what a saved plan intends to change.
**Simple:** Opening a sealed work order to read what is in it before anyone starts the job.

### terraform login
**Meaning:** A command that obtains an API token for HCP Terraform or another compatible host and saves it locally in a credentials file, by default in plain text, so the CLI can use remote state and runs.
**Usage:** "Run terraform login once on your laptop, CI gets its token from a variable instead."
**Related:** remote backend, terraform init, TF_VAR environment variables
**Plain:** Signing in once so your computer can talk to the online service that stores Terraform's data.
**Simple:** Saving a membership card in your wallet so you don't have to register again at every visit.

### Terraform resource block (resource)
**Meaning:** A configuration block that declares one kind of infrastructure object, with a type, a local name and arguments. With count or for_each one block can create several instances.
**Usage:** "Add a resource block for the bucket and reference its ARN in the policy."
**Related:** resource address, provider, data source, for_each
**Plain:** A short section in the file that describes one thing you want to exist, such as a database.
**Simple:** One line on a shopping order form: the product, your label for it and the options you want.

### resource address
**Meaning:** The string that identifies an object in a configuration and its state, made of the module path, resource type, name and any index, such as module.net.aws_subnet.a. Commands use it to target a single object.
**Usage:** "Copy the resource address from the plan, you need it for the import."
**Related:** Terraform resource block (resource), terraform state mv and state rm, root module and child module
**Plain:** The full name that points to one particular item Terraform manages.
**Simple:** A postal address narrowing down from street to house to flat, so exactly one door is meant.

### known after apply
**Meaning:** A marker in plan output for a value Terraform cannot determine yet, such as the ID or IP address of a resource that does not exist. It is filled in during apply.
**Usage:** "The subnet ID shows as known after apply because the VPC isn't created yet."
**Related:** terraform output, explicit dependency (Terraform depends_on), forces replacement (-/+ destroy and create)
**Plain:** A blank in the preview that can only be filled once the thing has actually been made.
**Simple:** You can't write down your new parcel's tracking number before the shop has shipped it.

### forces replacement (-/+ destroy and create)
**Meaning:** A note in a Terraform plan that a changed argument cannot be updated in place, so the existing resource is destroyed and a new one created. On databases and disks this can lose data.
**Usage:** "Stop, that rename forces replacement of the production database."
**Related:** create_before_destroy, prevent_destroy, known after apply
**Plain:** A warning that the change cannot be made to the existing item. It will be thrown away and built again.
**Simple:** You can repaint a wall, but moving a house's foundation means tearing down and rebuilding.

### create_before_destroy
**Meaning:** A Terraform lifecycle setting that builds the replacement resource before removing the old one, reducing downtime. It fails if both cannot exist at once, for example when they need the same unique name.
**Usage:** "Set create_before_destroy on the certificate so the load balancer never goes without one."
**Related:** forces replacement (-/+ destroy and create), lifecycle block, blue-green deployment
**Plain:** Make the new one first and only then remove the old one, so there is no gap.
**Simple:** You move your things into the new flat before handing back the keys to the old one.

### explicit dependency (Terraform depends_on)
**Meaning:** A depends_on entry that tells Terraform to create one resource or module after another when no attribute reference links them, such as an app that needs an access policy in place first.
**Usage:** "Add depends_on for the IAM policy, the function gets created before it has permissions."
**Related:** dependency graph, known after apply, Terraform resource block (resource)
**Plain:** A hand-written instruction about what must be built first, for cases the tool can't work out itself.
**Simple:** Nothing on the drawing says paint must dry before the shelves go up, so you write it on the job list.

### default tags (provider default_tags)
**Meaning:** A setting on a provider, notably the AWS provider, that adds the same tags to every taggable resource it creates, so ownership and cost labels need not be repeated in each block.
**Usage:** "Put the team and environment in default_tags and the cost report sorts itself out."
**Related:** provider alias, resource tagging, Infracost (cost estimate in pull requests)
**Plain:** Labels you write once that get stuck onto nearly everything you create.
**Simple:** A stamp with your department's name applied to every item that leaves the supply room.

### provider alias
**Meaning:** A name given to an additional configuration of the same provider, for instance for a second region or account. Resources select it with the provider argument, and modules receive it through providers.
**Usage:** "The certificate has to be in the other region, use the aliased provider for it."
**Related:** default tags (provider default_tags), root module and child module, provider
**Plain:** A second, named connection to the same cloud service with different settings.
**Simple:** Two saved email accounts in one mail app, and you pick which one to send from.

### .tfvars file (terraform.tfvars)
**Meaning:** A file that assigns values to Terraform input variables. terraform.tfvars and files ending in .auto.tfvars load automatically, others are passed with -var-file, often one per environment.
**Usage:** "Plan with -var-file=prod.tfvars or you'll get the tiny dev instance sizes."
**Related:** TF_VAR environment variables, input variable, environment directory layout (live and modules folders)
**Plain:** A file with the fill-in values, so the same setup can be used with different sizes and names.
**Simple:** One printed form, filled out differently for the test office and the real one.

### TF_VAR environment variables
**Meaning:** Environment variables named TF_VAR_ followed by a variable name, which Terraform reads as input values. CI pipelines use them to pass settings and secrets without writing them to files.
**Usage:** "The pipeline sets TF_VAR_db_password from the secret store."
**Related:** .tfvars file (terraform.tfvars), sensitive value (sensitive = true), CI pipeline
**Plain:** A way to hand Terraform a value from the surrounding system instead of typing it into a file.
**Simple:** Telling the barista your name at the counter instead of having it printed on the menu.

### sensitive value (sensitive = true)
**Meaning:** A flag on a Terraform variable or output that hides its value in plan and apply output. It does not encrypt anything, and the value can still be stored in state and plan files.
**Usage:** "Marking it sensitive only hides it in the log, it's still in the state file."
**Related:** secrets in state file, OpenTofu state encryption, ephemeral values
**Plain:** The tool stops showing a secret on screen, but still writes it down in its records.
**Simple:** Covering the PIN pad with your hand hides the number from the queue, not from the bank's system.

### secrets in state file
**Meaning:** Passwords, keys and tokens that end up in Terraform state because resource attributes are recorded there, normally unencrypted unless state encryption is used. Treat the backend as sensitive, with restricted access and encryption.
**Usage:** "Lock down the state bucket, the database password is sitting in there in plain text."
**Related:** sensitive value (sensitive = true), OpenTofu state encryption, remote backend
**Plain:** The tool's memory file can contain real passwords, so it must be protected like a password list.
**Simple:** A contractor's notebook that includes the alarm code of every house they worked on.

### partial apply (failed apply)
**Meaning:** A run that stopped on an error after some changes had already been made. Terraform does not roll back, so the finished resources stay and are recorded in state, and a new plan continues from there.
**Usage:** "The apply failed halfway on a quota limit, raise it and plan again."
**Related:** state file corruption (state recovery), force-unlock, drift
**Plain:** The job stopped in the middle. What was built stays built, and you finish the rest after fixing the problem.
**Simple:** You run out of tiles halfway through a floor. The laid ones stay, and you carry on once more arrive.

### state file corruption (state recovery)
**Meaning:** State that is damaged, truncated or lost, so Terraform no longer knows what it manages. Recovery means restoring an earlier version from a versioned backend or, failing that, importing resources again.
**Usage:** "Turn on versioning for the state bucket now, it's our only way back if state gets mangled."
**Related:** remote backend, terraform state mv and state rm, terraform import
**Plain:** The tool's record of what it built is broken, so you bring back an older copy or rebuild the record.
**Simple:** A lost guest list: use yesterday's copy, or walk around and write down who is in the room.

### force-unlock
**Meaning:** The terraform force-unlock command, which removes a state lock left behind by a crashed or interrupted run, using the lock ID. Running it while another apply is active risks corrupting state.
**Usage:** "The CI job was killed and left a lock, confirm nothing's running before you force-unlock."
**Related:** state locking, partial apply (failed apply), remote backend
**Plain:** Manually removing a "someone is working here" sign that was left up by mistake.
**Simple:** Opening a fitting room marked occupied, only after checking that nobody is actually inside.

### root module and child module
**Meaning:** The root module is the directory where you run Terraform. A child module is any module it calls, which receives input variables and returns outputs, and gets provider configurations from the caller.
**Usage:** "Keep the provider config in the root module, the child module should only take inputs."
**Related:** module source and version, environment directory layout (live and modules folders), terraform output
**Plain:** The main set of files you run, and the reusable building blocks it uses.
**Simple:** A main recipe that says "make the basic dough (see that card)" and passes in how much flour.

### module source and version
**Meaning:** The source argument says where Terraform fetches a module from, such as a local path, Git or a registry. For registry modules the version argument constrains the release, while Git sources pin with a ref.
**Usage:** "Pin the module version, an unpinned one changed under us and wrecked the plan."
**Related:** root module and child module, dependency lock file, terraform init
**Plain:** Saying where a reusable piece comes from and exactly which edition of it to use.
**Simple:** "The bread recipe from the third edition", so a later reprint can't surprise you.

### monolithic state (state splitting)
**Meaning:** One large state holding everything, which makes plans slow, widens the damage of a mistake and blocks teams on one lock. Splitting it by component or environment isolates changes but needs a way to share values.
**Usage:** "A DNS change shouldn't take ten minutes of refresh, it's time to split the state."
**Related:** resource address, environment directory layout (live and modules folders), state locking
**Plain:** Keeping all records in one giant file gets slow and risky, so you divide it into smaller ones.
**Simple:** One binder for the whole company means only one person can use it at a time.

### environment directory layout (live and modules folders)
**Meaning:** A repository structure where reusable code sits in a modules folder and each environment has its own directory under live that calls those modules with its own values and state.
**Usage:** "Copy the staging folder under live, change the values and you've got a new environment."
**Related:** root module and child module, .tfvars file (terraform.tfvars), monolithic state (state splitting), Terragrunt
**Plain:** Shared building blocks go in one folder, and each setup such as test or production gets its own folder that uses them.
**Simple:** One set of furniture instructions, and a separate room plan for each flat that uses them.

### speculative plan (plan on pull request)
**Meaning:** A plan run only for review that cannot be applied, usually triggered by a pull request and posted as a comment so reviewers see the real effect before merging.
**Usage:** "The speculative plan on the PR shows it deletes a subnet, that's not what we meant."
**Related:** plan file (terraform plan -out), GitOps repository structure, Infracost (cost estimate in pull requests)
**Plain:** A preview of what a proposed change would do to the real systems, shown before anyone approves it.
**Simple:** A hairdresser shows you a mock-up of the cut before touching the scissors.

### plan file (terraform plan -out)
**Meaning:** A saved plan written with -out that apply executes as reviewed, and which is rejected if state has changed since. It can contain sensitive values, so store it carefully.
**Usage:** "Apply the saved plan file from the review job, don't plan again in the deploy step."
**Related:** speculative plan (plan on pull request), terraform show, secrets in state file
**Plain:** The list of intended changes saved to a file, so exactly what was approved gets carried out.
**Simple:** A signed work order: the crew does what is written on it, not what someone thinks of later.

### OpenTofu state encryption
**Meaning:** An OpenTofu feature that encrypts state and plan files on the client before they are stored, using a passphrase or a key management service. Losing the key means losing access to the state.
**Usage:** "We enabled state encryption with a KMS key, so a leaked bucket alone doesn't expose the passwords."
**Related:** secrets in state file, remote backend, KMS
**Plain:** The tool scrambles its record files before saving them, so only someone with the key can read them.
**Simple:** Writing your diary in a code before leaving it on a shared shelf.

### terraform-docs
**Meaning:** A command-line tool that reads a Terraform module and generates documentation of its inputs, outputs, providers and resources, often injected into the README by a pre-commit hook.
**Usage:** "Don't edit that table by hand, terraform-docs regenerates it on commit."
**Related:** root module and child module, pre-commit hook, TFLint
**Plain:** It writes the instruction table for a reusable piece automatically from the code itself.
**Simple:** A label printer that reads the contents of a box and prints the list for its lid.

### TFLint
**Meaning:** A linter for Terraform that finds problems validation can miss, such as nonexistent instance types, deprecated syntax or unused declarations. Provider-specific rules come from plugins.
**Usage:** "TFLint caught the typo in the instance type before the apply ever could."
**Related:** terraform validate, terraform-docs, static analysis
**Plain:** A proofreader for infrastructure files that points out likely mistakes before you run them.
**Simple:** A spell checker that knows the menu and flags a dish the restaurant doesn't serve.

### Terratest
**Meaning:** A Go library for automated infrastructure tests that applies real configurations in a test account, checks that the result works and then destroys it. Runs cost time and money.
**Usage:** "The Terratest suite spins up the module for real and curls the endpoint before tearing it down."
**Related:** integration test, Molecule (Ansible role testing), ephemeral environment
**Plain:** It builds your setup for real, checks that it works and removes it again.
**Simple:** Putting up a tent in the garden to check nothing is missing before the camping trip.

### Infracost (cost estimate in pull requests)
**Meaning:** A tool that estimates the monthly cloud cost of Terraform code and can comment on a pull request with the difference a change makes. Usage-based charges depend on assumptions you supply.
**Usage:** "Infracost says this change adds a lot per month, is that NAT gateway really needed?"
**Related:** speculative plan (plan on pull request), FinOps, default tags (provider default_tags)
**Plain:** It tells you roughly what a change will cost each month before you agree to it.
**Simple:** A price tag on the shopping list, so you see the total before reaching the checkout.

### Terraformer (reverse Terraform)
**Meaning:** A command-line tool that reads existing cloud resources and generates Terraform configuration and state for them. The generated code usually needs cleanup, and the project is archived and no longer maintained.
**Usage:** "We ran Terraformer over the old account and then rewrote half of what it produced."
**Related:** terraform import, drift, monolithic state (state splitting)
**Plain:** It looks at things already built by hand and writes the files that describe them.
**Simple:** Drawing the floor plan of a house that was built without one.

### CDK for Terraform (CDKTF)
**Meaning:** A kit for defining Terraform infrastructure in general programming languages such as TypeScript or Python, which synthesizes Terraform configuration. HashiCorp has discontinued it, so existing projects need a migration path.
**Usage:** "CDKTF is discontinued, we're converting those stacks to plain HCL."
**Related:** HCL, AWS CDK, Pulumi, OpenTofu
**Plain:** It let programmers describe infrastructure in a familiar programming language. Its maker no longer develops it.
**Simple:** A translator who let you order in your own language has retired, so now you learn the menu's language.

### Spacelift and env0 (IaC automation platforms)
**Meaning:** Hosted platforms that run infrastructure as code for teams: plans on pull requests, approvals, policy checks, stored state and drift detection, across tools such as Terraform and OpenTofu.
**Usage:** "Nobody applies from a laptop any more, everything goes through Spacelift with an approval."
**Related:** speculative plan (plan on pull request), drift, policy as code
**Plain:** Online services that run your infrastructure changes in a controlled place, with review and a record of who did what.
**Simple:** A shared workshop where jobs need a signed slip and everything is logged, instead of everyone working in their own garage.

### business source license (BSL, Terraform license change)
**Meaning:** A source-available license that limits production use to what the vendor grants and turns each version into open source after at most four years. HashiCorp moved Terraform to it in 2023, barring competing offerings, which led to the open-source fork OpenTofu.
**Usage:** "Legal asked about the BSL, so check whether what we sell counts as competing."
**Related:** OpenTofu, open-source license, fork
**Plain:** The code can be read and changed, but some business uses are forbidden, so it doesn't count as open source.
**Simple:** A recipe you may cook at home or serve to staff, but not use to open a rival shop.

### CloudFormation stack
**Meaning:** A set of AWS resources created from one CloudFormation template and managed as a unit. Updating or deleting the stack acts on its resources, and failed updates roll back by default.
**Usage:** "Delete the test stack and everything it created goes with it."
**Related:** change set (CloudFormation), StackSets, UPDATE_ROLLBACK_FAILED, drift detection
**Plain:** A bundle of cloud items described in one file, which you create, change and remove together.
**Simple:** A modular stage set that is put up, altered and dismantled as one production.

### change set (CloudFormation)
**Meaning:** A preview of the additions, modifications, removals and replacements a CloudFormation stack update would cause. You review it and then execute or discard it.
**Usage:** "Create a change set first, I want to see if the database gets replaced."
**Related:** CloudFormation stack, forces replacement (-/+ destroy and create), dry run
**Plain:** A list of what would happen if you applied an update, shown before anything changes.
**Simple:** The tracked changes view of a contract, which you read before accepting.

### UPDATE_ROLLBACK_FAILED
**Meaning:** A CloudFormation stack status meaning an update failed and undoing it failed too, often because a resource was changed or deleted outside the stack. You fix the cause and continue the rollback, possibly skipping resources.
**Usage:** "The stack is stuck in UPDATE_ROLLBACK_FAILED because someone deleted the security group by hand."
**Related:** CloudFormation stack, drift, change set (CloudFormation)
**Plain:** The change went wrong, and so did the attempt to undo it, so a person has to step in.
**Simple:** A car stuck while backing out of the spot it failed to drive into.

### StackSets
**Meaning:** A CloudFormation feature that deploys one template as stacks into many AWS accounts and regions from a central place and keeps them updated.
**Usage:** "Roll out the audit role with StackSets so every new account gets it."
**Related:** CloudFormation stack, AWS Organizations, landing zone
**Plain:** One description, copied out to many cloud accounts and locations in a single operation.
**Simple:** Head office sends the same fire safety notice to every branch and replaces them all when it changes.

### AWS SAM (Serverless Application Model)
**Meaning:** An extension of CloudFormation with shorter syntax for functions, APIs and event sources, plus a CLI that builds, deploys and runs functions locally for testing.
**Usage:** "Use sam local invoke to test the handler before deploying."
**Related:** CloudFormation stack, AWS Lambda, Serverless Framework
**Plain:** A shortcut toolkit from Amazon for apps that run without you managing servers.
**Simple:** A meal kit with pre-measured ingredients: a few short steps expand into the full recipe.

### Serverless Framework
**Meaning:** A command-line tool that deploys functions and their triggers to cloud providers from a serverless.yml file, with plugins for extra features. Its licensing terms depend on the version and organization size.
**Usage:** "The function and its queue trigger are both defined in serverless.yml."
**Related:** AWS SAM (Serverless Application Model), function as a service, CloudFormation stack
**Plain:** A tool that puts small pieces of code online and connects them to the events that should start them.
**Simple:** A timer plug setup: you list which lamp switches on for which event, and the tool wires it up.

### Ansible task
**Meaning:** One step in a play that calls a module with arguments, such as installing a package or copying a file. Tasks run in order across the targeted hosts and report ok, changed or failed.
**Usage:** "The third task reports changed on every run, so it isn't idempotent."
**Related:** Ansible module, Ansible handler, playbook, idempotency
**Plain:** One single instruction in an automation list, such as "make sure this program is installed".
**Simple:** One line on a moving day checklist that gets ticked off for each room.

### Ansible module
**Meaning:** A unit of code that performs one kind of job on a managed host, such as handling packages, files or services. Many check the current state first and change only what differs.
**Usage:** "Use the apt module instead of shelling out, then it only changes what it has to."
**Related:** Ansible task, Ansible collection, idempotency
**Plain:** A ready-made tool that knows how to do one particular job on a machine.
**Simple:** One attachment for a drill, made for exactly one kind of screw.

### Ansible handler
**Meaning:** A task that runs only when another task notifies it after making a change, and normally once at the end of the play however often it was notified. The typical use is restarting a service after a config change.
**Usage:** "Put the nginx reload in a handler so it only fires when the config actually changed."
**Related:** Ansible task, playbook, idempotency
**Plain:** A follow-up step that happens only if something was changed, such as restarting a program after editing its settings.
**Simple:** You run the dishwasher once after dinner, only if someone used dishes, not after every plate.

### Ansible facts (gather_facts)
**Meaning:** Details Ansible collects from each host before running tasks, such as operating system, IP addresses and memory. Playbooks use them in conditions and templates, and gathering can be turned off to save time.
**Usage:** "Branch on the OS family fact so Debian and Red Hat get the right package name."
**Related:** Ansible task, Ansible variable precedence (group_vars, host_vars), Jinja template
**Plain:** The tool first asks each machine about itself, then adjusts what it does to the answers.
**Simple:** A tailor takes your measurements before cutting any cloth.

### Ansible become (privilege escalation)
**Meaning:** The setting that makes a task or play run as another user, usually root through sudo, after connecting as a normal account. It can be set per play, block or task.
**Usage:** "That task fails with permission denied, add become: true."
**Related:** Ansible task, sudo, least privilege
**Plain:** Telling the tool to take on administrator rights for the steps that need them.
**Simple:** A nurse borrows the key to the medicine cabinet just for the step that needs it.

### Ansible check mode (--check --diff)
**Meaning:** A run that reports what would change without changing it, with --diff showing file differences. Not every module supports it, and tasks that depend on earlier results can behave differently from a real run.
**Usage:** "Run it with --check --diff against prod first and read the template changes."
**Related:** dry run, Ansible module, idempotency
**Plain:** A rehearsal that tells you what the automation would do to your machines without doing it.
**Simple:** Holding a picture against the wall to see how it looks before hammering in the nail.

### Ansible ad hoc command
**Meaning:** A single module call run from the command line with the ansible command against hosts from an inventory, without writing a playbook. It suits quick checks and one-off fixes.
**Usage:** "Just do an ad hoc command to check disk space on all the web hosts."
**Related:** Ansible module, inventory, playbook
**Plain:** A one-time instruction sent to many machines at once, without preparing a script.
**Simple:** A quick group message asking everyone "is your heating on?" instead of writing a formal procedure.

### Ansible variable precedence (group_vars, host_vars)
**Meaning:** The fixed order that decides which value wins when a variable is defined in several places. Host variables override group variables, and extra vars passed with -e override everything.
**Usage:** "The port is wrong because host_vars overrides what you set in group_vars."
**Related:** inventory, Ansible facts (gather_facts), Ansible task
**Plain:** When the same setting is written in several places, there is a rule for which one counts.
**Simple:** A school rule says one thing, the class rule another, and a note for one pupil beats both.

### ansible-lint
**Meaning:** A tool that checks playbooks, roles and collections against rules for errors, risky patterns, deprecated syntax and style, often run in CI before changes are merged.
**Usage:** "ansible-lint complains that the shell task has no changed_when."
**Related:** playbook, Molecule (Ansible role testing), YAML
**Plain:** A checker that reads your automation files and points out mistakes and bad habits before they run.
**Simple:** A driving instructor who notices you didn't signal, even though nothing happened this time.

### Molecule (Ansible role testing)
**Meaning:** A testing framework for Ansible roles and collections that creates test instances such as containers or virtual machines, applies the role, verifies the result, can check idempotency and cleans up.
**Usage:** "Molecule fails the idempotence step, the second run still reports changes."
**Related:** ansible-lint, idempotency, Terratest
**Plain:** It tries your automation on temporary practice machines before it touches real ones.
**Simple:** Rehearsing a play on an empty stage before the audience arrives.

### agentless and agent-based management
**Meaning:** Two models of configuring machines. Agentless tools such as Ansible connect from outside, usually over SSH, and push changes. Agent-based tools such as Puppet run software on each node that pulls and enforces its configuration.
**Usage:** "We like agentless for a few servers, but an agent keeps fixing drift without anyone running anything."
**Related:** Puppet manifest (Puppet agent), Salt minion and master, drift
**Plain:** Either you reach into each machine from outside, or each machine has a helper inside that fetches its own instructions.
**Simple:** A cleaner who visits with their own key, versus a robot vacuum that lives in the flat.

### Puppet manifest (Puppet agent)
**Meaning:** A manifest is a file in Puppet's language declaring the desired state of resources such as packages, files and services. The agent on each node periodically fetches a compiled catalog and corrects differences.
**Usage:** "Don't fix it by hand, the Puppet agent will revert it on the next run, change the manifest."
**Related:** agentless and agent-based management, idempotency, drift
**Plain:** A file describing how a machine should be set up, which a helper program on the machine keeps enforcing.
**Simple:** A thermostat setting: whatever someone does to the room, it keeps steering back to that temperature.

### Salt minion and master
**Meaning:** In Salt, the minion is the agent on a managed machine and the master is the server that sends it commands and states. Minion keys must be accepted by the master before it is trusted.
**Usage:** "The new host doesn't respond because nobody accepted its minion key on the master."
**Related:** agentless and agent-based management, Puppet manifest (Puppet agent), Ansible ad hoc command
**Plain:** One central computer gives orders, and a small program on every other computer carries them out.
**Simple:** A dispatcher and radio drivers: a new driver must be registered before getting jobs.

### bootstrap script (provisioning script)
**Meaning:** A script that runs on a fresh server, often at first boot, to install basics, add users and hand over to configuration management. It should be safe to run twice.
**Usage:** "The bootstrap script installs the agent and then Ansible takes over."
**Related:** cloud-init, bare metal provisioning (MAAS, Ironic), idempotency
**Plain:** A list of commands that turns a blank machine into one that is ready for work.
**Simple:** The first-day routine for a new employee: get a badge, a desk and an account, then start real work.

### YAML
**Meaning:** A human-readable data format that uses indentation for structure, used to write Kubernetes manifests, Compose files, CI pipelines and Ansible playbooks. Small spacing or quoting mistakes change the meaning.
**Usage:** "It's one more YAML file, but check the indentation before you push it."
**Related:** YAML indentation error (mapping values are not allowed here), Norway problem (YAML implicit typing), JSON Schema for config validation
**Plain:** A simple way of writing settings in a text file, where the spaces at the start of lines matter.
**Simple:** An outline with indented bullet points: move a line further in and it belongs to something else.

### YAML indentation error (mapping values are not allowed here)
**Meaning:** A parse error often caused by wrong indentation or an unquoted colon followed by a space, so the parser finds a key where none may appear. The real mistake can be at or before the reported line.
**Usage:** "Mapping values are not allowed here usually means line twelve is indented wrong or needs quotes."
**Related:** YAML, yamllint, JSON Schema for config validation
**Plain:** The settings file can't be read because a space or colon is in the wrong place.
**Simple:** In a numbered outline, one line slipped too far right and nobody can tell which heading it belongs to.

### Norway problem (YAML implicit typing)
**Meaning:** YAML guessing types from unquoted values: under YAML 1.1 rules the country code NO becomes the boolean false, and a version like 1.10 is read as the number 1.1. Quoting the value prevents it.
**Usage:** "Quote the version, or the Norway problem turns 1.10 into 1.1."
**Related:** YAML, JSON Schema for config validation, type coercion
**Plain:** The file reader guesses what you meant and sometimes guesses wrong, unless you put the value in quotes.
**Simple:** A spreadsheet that turns a product code into a date because it looked like one.

### JSON Schema for config validation
**Meaning:** A machine-readable description of which keys and value types a configuration may contain, used by editors and CI to catch typos and wrong types before deployment. It applies to YAML files as well.
**Usage:** "Add a JSON Schema so a misspelled key fails in CI instead of being silently ignored."
**Related:** YAML, CI pipeline, ansible-lint
**Plain:** A rulebook for a settings file, so mistakes are flagged before the settings are used.
**Simple:** An online form that won't accept letters in the phone number field.

### configuration file (/etc config)
**Meaning:** A text file a service reads at startup or reload, on Linux usually kept under /etc. Operators change it under version control or automation and validate it before restarting.
**Usage:** "Did you reload the service after editing the config in /etc?"
**Related:** etckeeper, nginx reload (nginx -t), twelve-factor config, drift
**Plain:** A file of settings that tells a program how to behave. Changes often apply only after it rereads the file.
**Simple:** A note on the fridge for the house sitter: they follow it from the next time they read it.

### twelve-factor config
**Meaning:** The principle from the twelve-factor app method that settings differing between deployments, such as database addresses and credentials, come from the environment and not from the code. The same build then runs everywhere.
**Usage:** "One image for staging and prod, the only difference is the environment, twelve-factor style."
**Related:** environment variable (env var in deployments), env file (.env, env_file), hardcoded secret
**Plain:** Keep settings outside the program, so the identical program works in testing and in real use.
**Simple:** A travel kettle with a plug adapter: the kettle never changes, only what you connect it to.

### environment variable (env var in deployments)
**Meaning:** A name and value handed to a process at start, which deployment tools set to configure containers and services. Changes usually need a restart, and secrets placed there can show up in inspection output or logs.
**Usage:** "The new pods crash because the DATABASE_URL env var is missing in prod."
**Related:** env file (.env, env_file), twelve-factor config, Secret, ConfigMap
**Plain:** A setting given to a program as it starts, such as where its database is.
**Simple:** The instructions handed to a courier before leaving. Changing them means calling the courier back and briefing them again.

### hardcoded secret
**Meaning:** A password, key or token written directly into code, templates or images, where anyone with access can read it and version history keeps it. Secret scanners find them, and an exposed one must be rotated, not just deleted.
**Usage:** "There's a hardcoded access key in the template, rotate it and move it to the secret manager."
**Related:** secret scanning, secret manager, secrets in state file, secret rotation
**Plain:** A password typed straight into the program's files, where it travels with every copy.
**Simple:** Writing your front door code on every parcel you send: anyone who handles one can read it.

### GitOps repository structure
**Meaning:** The way repositories and folders are arranged for GitOps: application source is often separated from deployment manifests, with shared bases and per-environment overlays or directories that the deployment agent watches.
**Usage:** "Promotion to prod is just a pull request that bumps the tag in the prod overlay."
**Related:** infrastructure repository (infra repo), Argo CD, Kustomize overlay
**Plain:** How the files that describe what should be running are sorted, so changes to test and production stay apart.
**Simple:** A filing cabinet with one drawer per environment and a shared folder of standard forms.

### infrastructure repository (infra repo)
**Meaning:** The version-controlled repository holding infrastructure code and configuration, where changes are proposed, reviewed, checked and then applied, giving a history of who changed what and why.
**Usage:** "Open a pull request against the infra repo, we don't change the firewall by hand."
**Related:** GitOps repository structure, speculative plan (plan on pull request), drift
**Plain:** The central place where the plans for all servers and services are kept, with a record of every change.
**Simple:** A building's master blueprints: alterations are drawn there and approved before any wall moves.

### provisioning
**Meaning:** Creating and preparing infrastructure until it can be used: allocating machines, networks, storage and accounts, then installing and configuring what they need. Doing it from code makes it repeatable.
**Usage:** "Provisioning a new environment used to take a week, now it's one pipeline run."
**Related:** bootstrap script (provisioning script), Terraform, bare metal provisioning (MAAS, Ironic)
**Plain:** Getting computers and services set up and ready before anyone can use them.
**Simple:** Furnishing an empty office with desks, phones and logins before the team moves in.

### dry run
**Meaning:** Running an operation so it reports what it would change without changing anything, for example terraform plan, Ansible check mode or a --dry-run flag. It can miss errors that appear only during the real change.
**Usage:** "Do a dry run of the delete first, that label selector might match more than you think."
**Related:** Ansible check mode (--check --diff), kubectl diff, change set (CloudFormation)
**Plain:** A practice round that shows what would happen, without making it happen.
**Simple:** Counting what a clear-out would throw away before you actually take the bags outside.

### Consul (Consul KV)
**Meaning:** A HashiCorp tool that provides a service registry with health checks, DNS and HTTP lookup, a key-value store for configuration and optional service mesh features. It runs as a cluster of servers and agents.
**Usage:** "The app reads its feature settings from Consul KV and finds the database through Consul DNS."
**Related:** service discovery, etcd, load balancer health check
**Plain:** A shared directory where services announce themselves, look each other up and read common settings.
**Simple:** A staff board showing who is in today, at which desk, plus the notices everyone needs.

### etckeeper
**Meaning:** A tool that keeps the /etc directory in a version control system, usually Git, committing automatically around package installs and tracking file permissions. It shows what changed on a server and when.
**Usage:** "Check the etckeeper log, something modified the SSH config last night."
**Related:** configuration file (/etc config), drift, Git
**Plain:** It saves a history of a computer's settings files, so you can see and undo changes.
**Simple:** A guest book for the settings folder: each visit leaves a dated note of what changed.

### Vault lease (dynamic credential lease)
**Meaning:** The lifetime Vault attaches to dynamically issued secrets and tokens. Clients renew the lease before it expires, and when it ends or is revoked, Vault invalidates the credential.
**Usage:** "The app lost its database login because nothing renewed the Vault lease."
**Related:** dynamic secrets, AppRole (Vault machine login), secret rotation
**Plain:** A borrowed password with an expiry time. It stops working unless it is renewed in time, up to a limit.
**Simple:** A library loan: renew before the due date or you have to give the book back.

### Vault unseal
**Meaning:** The step that lets a started Vault server decrypt its stored data. By default several key shares must be provided to reconstruct the protecting key, or auto-unseal delegates this to a key management service.
**Usage:** "Vault restarted and is still sealed, we need three key holders to unseal it."
**Related:** auto-unseal, Shamir's secret sharing, KMS
**Plain:** After a restart the secret safe stays locked until it is opened again with key pieces or a trusted key service.
**Simple:** A bank vault that needs several managers, each with their own key, before it opens.

### AppRole (Vault machine login)
**Meaning:** A Vault authentication method for applications and automation. A client presents a role ID and a secret ID and receives a token limited by the role's policies. Delivering the secret ID safely is the hard part.
**Usage:** "The pipeline logs in to Vault with AppRole, and the secret ID is short-lived."
**Related:** Vault lease (dynamic credential lease), workload identity, least privilege
**Plain:** A login made for programs instead of people, using two codes to get temporary access.
**Simple:** A delivery robot has a depot number and a fresh daily code, and needs both to get through the gate.

### stack (infrastructure stack)
**Meaning:** A group of resources defined, deployed and removed as one unit, as in CloudFormation, Pulumi or a separate Terraform configuration. Its boundary limits what a single change can affect.
**Usage:** "Keep the database in its own stack so tearing down the app can't take it with it."
**Related:** CloudFormation stack, monolithic state (state splitting), environment directory layout (live and modules folders)
**Plain:** A bundle of cloud parts that are set up and taken down together.
**Simple:** Camping gear packed in one bag: pick up the bag and everything in it comes along.
