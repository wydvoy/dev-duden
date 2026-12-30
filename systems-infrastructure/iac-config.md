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
