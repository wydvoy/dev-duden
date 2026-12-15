# Devkits and Provisioning

### development kit (devkit, dev kit)
**Meaning:** Hardware and software supplied by a platform holder so a licensed team can build and debug software for a console before release. A devkit resembles the target console but exposes extra debug, profiling and deployment facilities retail hardware lacks.
**Usage:** "The crash only reproduced on the devkit, never on the testkit, so we suspect the debug loader."
**Related:** testkit, retail kit, target manager, provisioning

### testkit (test kit, certification kit)
**Meaning:** A near-retail console used internally or by a platform holder to verify that a title behaves like the shipped product. It runs retail-signed packages but may expose test hooks for certification and QA.
**Usage:** "Run the full certification pass on the testkit before we submit the gold master."
**Related:** devkit, retail kit, certification, gold master

### retail kit (retail console, retail unit)
**Meaning:** The consumer console as sold, running only signed retail software under normal consumer restrictions. Bugs found only there often involve entitlements, signing, saves or resource limits.
**Usage:** "It works on devkit but fails on a retail kit because the package is not signed for retail."
**Related:** devkit, testkit, signing, entitlement

### development station (dev station)
**Meaning:** A workstation configured with the platform SDK, target tools and libraries needed to build, deploy and debug console software. Teams usually keep one per developer or share a pool of build machines.
**Usage:** "My dev station lost its licence server connection, so the SDK refuses to link."
**Related:** platform SDK, toolchain, target manager, licence server

### target (console target)
**Meaning:** The specific console model, firmware range and execution environment a build is produced for. A project may have PC, devkit and retail targets from the same source with different flags and libraries.
**Usage:** "Set the active target to the console before running the deploy script."
**Related:** build configuration, platform SDK, devkit, retail kit

### target manager
**Meaning:** A desktop tool that discovers, registers, configures and deploys to connected devkits or testkits on a local network. It often manages reboot state, user accounts, package installation and remote debugging.
**Usage:** "The target manager shows the kit in recovery mode, so reboot it before deploying."
**Related:** devkit, deployment, provisioning, remote debugging

### provisioning
**Meaning:** The platform-controlled process of registering a console, developer account and organisation so that console can receive builds. Provisioning binds hardware identity to permitted development rights.
**Usage:** "Provisioning failed because the new kit is not yet linked to our developer organisation."
**Related:** activation, developer account, registration, entitlement

### activation
**Meaning:** Making a provisioned devkit or account operational, often by signing in, accepting terms or completing a platform-side approval. An unactivated kit may boot but refuse development deployment.
**Usage:** "Activate the kit after the factory reset, otherwise deployment stays blocked."
**Related:** provisioning, registration, developer account, licence

### registration (console registration)
**Meaning:** Recording a console's hardware identity with the platform holder for development, testing or support purposes. Registration enables tooling access, warranty service, firmware updates and audit trails.
**Usage:** "Register the replacement devkit before returning the faulty one."
**Related:** provisioning, serial number, devkit support, entitlement

### developer account
**Meaning:** An account, usually under an organisation, authorised to access SDKs, documentation, forums and submission tools. Individual seats and roles control who can download tools or upload packages.
**Usage:** "Her developer account needs the publisher role before she can submit a patch."
**Related:** provisioning, organisation, role-based access, submission portal

### organisation account (publisher account, studio account)
**Meaning:** The legal publishing or development entity that owns platform licence agreements, content records and store listings. Individual developer accounts operate under it with assigned permissions.
**Usage:** "The organisation account must accept the updated licence before downloads resume."
**Related:** developer account, publisher, licence agreement, submission portal

### licence agreement (platform licence)
**Meaning:** The contract permitting a studio to develop and publish for a platform, covering SDK use, confidentiality, royalties, certification and termination. Breaching it can suspend provisioning or store rights.
**Usage:** "Legal reviewed the licence agreement before anyone downloaded the SDK."
**Related:** developer account, confidentiality, certification, publisher

### confidentiality (confidential information)
**Meaning:** The obligation not to disclose platform SDKs, unreleased hardware details, documentation or roadmap information outside authorised channels. Console terms are often stricter than PC development norms.
**Usage:** "That SDK sample is under confidentiality, so keep the repository private."
**Related:** NDA, licence agreement, platform SDK, embargo

### non-disclosure agreement (NDA)
**Meaning:** A binding agreement restricting disclosure of confidential platform information and materials. Console NDA terms usually cover hardware specs, tool behaviour and pre-release plans.
**Usage:** "Sign the NDA before the platform holder issues the devkit."
**Related:** confidentiality, licence agreement, provisioning, embargo

### serial number
**Meaning:** The unique hardware identifier for a console or devkit used for registration, support, provisioning and diagnostics. It distinguishes otherwise identical units in bugs and asset records.
**Usage:** "Quote the devkit serial number in the support ticket so they can check its provisioning state."
**Related:** registration, hardware identity, asset tracking, support

### hardware identity
**Meaning:** Cryptographically protected identifiers and keys burned into a console that authenticate it to platform services and signing systems. Software cannot normally forge or clone these identities.
**Usage:** "The kit cannot activate because its hardware identity does not match the registration record."
**Related:** provisioning, signing keys, device certificate, activation

### device certificate
**Meaning:** A digital certificate representing a console or devkit to platform servers and tools. It proves hardware identity during activation, updates and managed deployment.
**Usage:** "Renew the device certificate before the lab kits expire next quarter."
**Related:** hardware identity, provisioning, activation, authentication

### factory reset (system reset)
**Meaning:** Restoring a console to its initial software state, clearing accounts, packages and settings. Devkits often need re-provisioning or reactivation after a reset.
**Usage:** "Factory reset the testkit and reprovision it before the certification run."
**Related:** recovery mode, provisioning, activation, system update

### recovery mode (safe mode, recovery menu)
**Meaning:** A minimal boot environment for repairing software state, reinstalling system software or clearing caches when the normal dashboard will not start. Access and options vary by platform.
**Usage:** "Boot into recovery mode and reinstall the system software from local media."
**Related:** factory reset, system update, boot failure, diagnostics

### debug settings (debug menu, development settings)
**Meaning:** Devkit-only options controlling logging, network services, package installation, crash dumps and peripheral behaviour. They have no retail counterpart and must not be assumed by game code.
**Usage:** "Turn on verbose logging in debug settings or the network trace will be empty."
**Related:** devkit, testkit, retail kit, diagnostics

### development settings profile
**Meaning:** A saved collection of debug settings applied consistently across a team's kits. Profiles reduce variations that make bugs impossible to reproduce between machines.
**Usage:** "Apply the standard development settings profile to every new devkit in the lab."
**Related:** debug settings, provisioning, reproducibility, lab setup

### deploy (deployment)
**Meaning:** Copying a built package and its data to a target console and starting it for testing. Deployment can be over the local network, USB or a managed lab service.
**Usage:** "Deployment took nine minutes because the package includes the full streaming cache."
**Related:** target manager, package, build, remote debugging

### deployment target
**Meaning:** The selected console instance that receives a build during development. In a shared lab it may be a physical kit, emulator or remote managed device.
**Usage:** "Pick a free deployment target with the matching firmware before starting the build."
**Related:** target, target manager, devkit, firmware

### remote debugging
**Meaning:** Debugging code running on a console from a workstation debugger over a network connection. Breakpoints, threads, memory and call stacks are inspected remotely.
**Usage:** "Remote debugging drops whenever the kit sleeps, so disable automatic sleep on devkits."
**Related:** target manager, debugger, devkit, crash dump

### emulator (development emulator)
**Meaning:** Software simulating console hardware or APIs on a PC for early development without a physical kit. Fidelity is limited, so platform-specific behaviour still needs on-kit verification.
**Usage:** "The emulator is fine for UI work, but timing bugs need the real kit."
**Related:** simulator, devkit, host target, fidelity

### simulator
**Meaning:** A PC-hosted environment that runs console-targeted code with mocked services and hardware behaviour. Simulators prioritise convenience and speed over cycle accuracy.
**Usage:** "Run the save system in the simulator first, then verify it on the testkit."
**Related:** emulator, mock service, host build, devkit

### host build (PC host build)
**Meaning:** A build of the game engine running on a developer PC with platform abstractions over native OS APIs. It supports rapid iteration but cannot prove console-specific behaviour.
**Usage:** "Gameplay is stable on the host build and crashes only in the console target."
**Related:** emulator, target, abstraction layer, platform SDK

### console deployment pipeline
**Meaning:** The automated chain from source commit to built, signed-for-debug package deployed on a kit. It includes builds, asset cooking, package assembly and smoke tests.
**Usage:** "The console deployment pipeline now installs to a lab kit and captures the boot log."
**Related:** continuous integration, build farm, package, smoke test

### build farm (build lab)
**Meaning:** A pool of machines and kits that builds and tests many targets in parallel. Console build farms reserve physical kits because emulation cannot replace hardware behaviour.
**Usage:** "The build farm queues console jobs until a free testkit is available."
**Related:** continuous integration, target pool, lab setup, scheduling

### lab kit (lab console)
**Meaning:** A devkit or testkit kept in a shared test laboratory rather than on a desk. Access is scheduled, logged and often remotely controlled by automation.
**Usage:** "Reserve a lab kit with the older firmware to test the upgrade path."
**Related:** build farm, target manager, firmware, scheduling

### kit pool (device pool)
**Meaning:** The managed collection of devkits, testkits and retail units available to a team. Pool policies control firmware versions, provisioning and checkout.
**Usage:** "The kit pool has no unit on the current firmware, so the certification build waits."
**Related:** lab kit, build farm, asset tracking, firmware management

### asset tracking (hardware inventory)
**Meaning:** Record-keeping for consoles, peripherals and accessories by serial number, location, owner and state. It supports provisioning, repairs, audits and licence compliance.
**Usage:** "Asset tracking shows that kit is in repair, not missing."
**Related:** serial number, registration, provisioning, support

### checkout (kit checkout)
**Meaning:** Formally assigning a shared console to a person or task for a period. Checkout records prevent two teams deploying to the same kit simultaneously.
**Usage:** "Check out the testkit for the afternoon so automation does not reboot it mid-run."
**Related:** kit pool, scheduling, target manager, lab kit

### firmware (system software version)
**Meaning:** The console operating system and low-level software version installed on a kit. SDKs, tools and games usually declare minimum and tested firmware ranges.
**Usage:** "That SDK requires a newer firmware than the lab kit is running."
**Related:** system update, SDK version, compatibility, recovery mode

### system update handling
**Meaning:** The discipline of testing, deferring or adopting console system software updates across a team's kits. Uncontrolled updates can break SDK tooling or change behaviour before release.
**Usage:** "Freeze system updates on certification kits until we finish the submission."
**Related:** firmware, update policy, compatibility testing, platform SDK

### update deferral (firmware freeze)
**Meaning:** Deliberately keeping lab kits on a known firmware version during development or certification. One designated kit tracks the newest system software so surprises are caught early.
**Usage:** "Keep the firmware freeze until the gold master is approved, except on the canary kit."
**Related:** system update handling, canary kit, firmware, certification

### canary kit
**Meaning:** A single designated console updated immediately to preview or latest system software to detect breakage early. Findings are shared before the rest of the lab upgrades.
**Usage:** "The canary kit caught the suspend regression a week before the lab-wide update."
**Related:** update deferral, system update handling, compatibility testing, firmware

### preview firmware (prerelease system software)
**Meaning:** Pre-release console system software distributed to developers under confidentiality for compatibility testing. Games must usually continue to work on the current retail firmware.
**Usage:** "Test on preview firmware, but ship against the public release."
**Related:** firmware, system update, compatibility, confidentiality

### networking (devkit networking)
**Meaning:** Wired or wireless connection between workstation, devkit, licence services and platform servers. Devkit networks support deployment, debugging, profiling and controlled online tests.
**Usage:** "Devkit networking needs a separate VLAN so retail traffic never reaches the lab."
**Related:** deployment, remote debugging, target manager, profiling

### wired connection (Ethernet deployment)
**Meaning:** Deploying and debugging over a cabled network link, preferred for speed and reliability. Wireless deployment is convenient but prone to bandwidth and latency variance.
**Usage:** "Use a wired connection for the 40 GB package; Wi-Fi deployment keeps timing out."
**Related:** devkit networking, deployment, bandwidth, latency

### wireless deployment
**Meaning:** Deploying builds to a kit over Wi-Fi instead of Ethernet. It is flexible for desk kits but slower and less predictable in crowded labs.
**Usage:** "Wireless deployment works for patches, but profile with the cable attached."
**Related:** wired connection, deployment, devkit networking, bandwidth

### discovery (target discovery)
**Meaning:** Automatic finding of devkits or testkits on the local network by tools. Discovery depends on broadcast services, network segments and kit network settings.
**Usage:** "Target discovery misses kits on the other subnet, so register them manually."
**Related:** target manager, devkit networking, static registration, network segment

### static registration
**Meaning:** Manually recording a console's network address in tooling when automatic discovery cannot reach it. Used across subnets, VPNs or segmented lab networks.
**Usage:** "Add a static registration for the remote lab kit behind the firewall."
**Related:** discovery, target manager, devkit networking, provisioning

### IP address assignment (kit addressing)
**Meaning:** How a devkit obtains its network address, by DHCP reservation or fixed assignment. Stable addressing matters for automation, debugging and licence checks.
**Usage:** "Reserve the kit's IP address by hardware identity so scripts stop breaking after reboots."
**Related:** devkit networking, DHCP, static registration, automation

### licence server (licence service)
**Meaning:** A platform or local service that validates SDK and tool licences at build or run time. Outages can block compilation even when hardware is healthy.
**Usage:** "The licence server is down, so every console build fails before linking."
**Related:** provisioning, activation, platform SDK, toolchain

### offline development kit (offline kit)
**Meaning:** A devkit permitted or configured to work without continuous platform server contact, within licence limits. Offline policies differ sharply from retail consumer assumptions.
**Usage:** "The offline kit still needs periodic licence renewal before the tools unlock."
**Related:** provisioning, licence server, activation, devkit

### crash dump (dump file)
**Meaning:** A captured snapshot of process memory, threads and registers at crash time, retrieved from a devkit for offline analysis. Dumps are the primary evidence for on-console crashes.
**Usage:** "Pull the crash dump from the kit and open it in the debugger on the workstation."
**Related:** remote debugging, exception handling, diagnostics, symbol file

### symbol file (debug symbols)
**Meaning:** Data mapping addresses to functions, source lines and variables for crash analysis. Console symbol files are generated with the build and kept with the dump.
**Usage:** "Without the matching symbol file the crash dump is just a list of addresses."
**Related:** crash dump, build, debugging, stack trace

### remote console (managed kit)
**Meaning:** A devkit hosted in a lab or cloud facility and accessed remotely for builds and tests. Remote kits solve hardware scarcity but add network and scheduling constraints.
**Usage:** "The remote console is booked until noon, so run host tests first."
**Related:** lab kit, kit pool, deployment, scheduling

### desk kit (personal devkit)
**Meaning:** A devkit assigned to an individual developer's desk for daily iteration. Fast access aids development but firmware and settings drift must be managed centrally.
**Usage:** "My desk kit is on preview firmware, which explains the new suspend behaviour."
**Related:** lab kit, devkit, firmware, provisioning

### replacement kit (loaner kit)
**Meaning:** A temporary console issued while a registered kit is repaired or replaced. It must be provisioned and asset-tracked like any other development unit.
**Usage:** "Provision the loaner kit today; the faulty unit ships back tomorrow."
**Related:** registration, provisioning, asset tracking, support

### kit support (developer support)
**Meaning:** Platform-holder assistance for hardware faults, provisioning problems and SDK tool failures. Support usually requires serial numbers, logs and organisation account details.
**Usage:** "Developer support confirmed the kit's power supply is failing, not the firmware."
**Related:** serial number, diagnostics, registration, platform holder

### platform holder (first party)
**Meaning:** The company that designs, manufactures and controls the console platform and its store, SDK and certification rules. It is the authority for provisioning, updates and submission.
**Usage:** "The platform holder blocked activation until the new licence was signed."
**Related:** licence agreement, certification, provisioning, first-party services

### silicon revision (hardware revision)
**Meaning:** A revised version of console hardware with fixes or cost changes that may affect performance, thermals or peripheral behaviour. Devkits may not match every retail revision.
**Usage:** "Re-test frame pacing on the later silicon revision before locking performance targets."
**Related:** devkit fidelity, retail kit, hardware budgets, thermal limits

### devkit fidelity
**Meaning:** How closely a devkit's CPU, GPU, memory and storage behaviour match retail consoles. High fidelity still excludes retail signing, store and some thermal conditions.
**Usage:** "Do not trust devkit fidelity for thermal throttling; confirm on a retail kit."
**Related:** silicon revision, testkit, retail kit, performance profiling

### kit configuration (console configuration)
**Meaning:** The hardware variant, storage size, firmware and attached peripherals of a specific console. Bugs may depend on configuration rather than on the game build alone.
**Usage:** "Record the kit configuration in every performance report, including storage type."
**Related:** firmware, silicon revision, peripheral, reproducibility

### peripheral provisioning
**Meaning:** Registering and configuring controllers, cameras, headsets or development accessories with a kit. Unprovisioned peripherals can appear missing to builds.
**Usage:** "Provision the camera peripheral before running the motion-control test."
**Related:** provisioning, peripheral support, kit configuration, input device

### expired kit (deprovisioned kit)
**Meaning:** A console whose development rights, certificate or registration have lapsed or been revoked. It may boot retail software but will refuse development deployment.
**Usage:** "That expired kit is now retail-only until support re-provisions it."
**Related:** deprovisioning, provisioning, device certificate, activation

### deprovisioning
**Meaning:** Removing a console's development rights, registrations or organisational link, typically on return, sale or licence end. The kit reverts to consumer restrictions.
**Usage:** "Run deprovisioning before the kit leaves the building for repair."
**Related:** provisioning, expired kit, asset tracking, confidentiality

### multi-kit development (kit fleet management)
**Meaning:** Managing many devkits with consistent firmware, settings, accounts and tool versions across a studio. Fleet discipline prevents "works on my kit" failures.
**Usage:** "Multi-kit development needs an owner, or every desk drifts to a different firmware."
**Related:** kit pool, provisioning, system update handling, configuration management
