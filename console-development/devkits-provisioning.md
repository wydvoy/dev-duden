# Devkits and Provisioning

### development kit (devkit, dev kit)
**Meaning:** Hardware and software supplied by a platform holder so a licensed team can build and debug software for a console before release. A devkit resembles the target console but exposes extra debug, profiling and deployment facilities retail hardware lacks.
**Usage:** "The crash only reproduced on the devkit, never on the testkit, so we suspect the debug loader."
**Related:** testkit, retail kit, target manager, provisioning
**Plain:** A devkit is a special version of a console that a platform holder gives licensed teams. It works like the real console but adds extra tools for debugging, measuring performance and installing games in development.
**Simple:** A game crashes on your devkit. Its extra debugging tools show where it failed, so you can fix it before release.

### testkit (test kit, certification kit)
**Meaning:** A near-retail console used internally or by a platform holder to verify that a title behaves like the shipped product. It runs retail-signed packages but may expose test hooks for certification and QA.
**Usage:** "Run the full certification pass on the testkit before we submit the gold master."
**Related:** devkit, retail kit, certification, gold master
**Plain:** A testkit is a near-retail console that runs the same signed game packages as shop consoles. Teams use it to confirm a game behaves like the shipped version, and it may include extra test tools.
**Simple:** A team installs the exact package they plan to sell on a testkit and plays it. A crash appears, so they fix it before submitting.

### retail kit (retail console, retail unit)
**Meaning:** The consumer console as sold, running only signed retail software under normal consumer restrictions. Bugs found only there often involve entitlements, signing, saves or resource limits.
**Usage:** "It works on devkit but fails on a retail kit because the package is not signed for retail."
**Related:** devkit, testkit, signing, entitlement
**Plain:** A retail console is the version sold to the public. It only runs software that is officially approved and signed, which can cause issues with things like game saves or system limits.
**Simple:** You try to play a game on your home console, but it doesn't work because the game wasn't properly approved by the company.

### development station (dev station)
**Meaning:** A workstation configured with the platform SDK, target tools and libraries needed to build, deploy and debug console software. Teams usually keep one per developer or share a pool of build machines.
**Usage:** "My dev station lost its licence server connection, so the SDK refuses to link."
**Related:** platform SDK, toolchain, target manager, licence server
**Plain:** A dev station is a computer set up with the console maker's SDK (software kit), tools and libraries to build, deploy and debug console games. Teams give one to each developer or share build machines.
**Simple:** A programmer builds the game on their dev station using the console tools installed there, then sends that build to a test console.

### target (console target)
**Meaning:** The specific console model, firmware range and execution environment a build is produced for. A project may have PC, devkit and retail targets from the same source with different flags and libraries.
**Usage:** "Set the active target to the console before running the deploy script."
**Related:** build configuration, platform SDK, devkit, retail kit
**Plain:** A target is the exact console model and software version a game or app is built for. Different targets use the same code but adjust settings for different hardware.
**Simple:** You build a game for the Switch. Then you build the same code for the PS5, changing only the parts that need to work with each system.

### target manager
**Meaning:** A desktop tool that discovers, registers, configures and deploys to connected devkits or testkits on a local network. It often manages reboot state, user accounts, package installation and remote debugging.
**Usage:** "The target manager shows the kit in recovery mode, so reboot it before deploying."
**Related:** devkit, deployment, provisioning, remote debugging
**Plain:** A desktop tool that finds test consoles (devkits or testkits) on your network and registers them. It lets you restart them, manage accounts, install builds and debug remotely.
**Simple:** A test console shows as stuck in recovery mode in the tool. You restart it from your desk, then install your game.

### provisioning
**Meaning:** The platform-controlled process of registering a console, developer account and organisation so that console can receive builds. Provisioning binds hardware identity to permitted development rights.
**Usage:** "Provisioning failed because the new kit is not yet linked to our developer organisation."
**Related:** activation, developer account, registration, entitlement
**Plain:** A console must be registered with a developer account and organisation to get game builds. This links the console's unique identity to the right to develop games.
**Simple:** You try to download a game build on your new console, but it won't let you because your team's account isn't connected to it yet.

### activation
**Meaning:** Making a provisioned devkit or account operational, often by signing in, accepting terms or completing a platform-side approval. An unactivated kit may boot but refuse development deployment.
**Usage:** "Activate the kit after the factory reset, otherwise deployment stays blocked."
**Related:** provisioning, registration, developer account, licence
**Plain:** To use a development kit or account, you must activate it by signing in, accepting terms, or getting approval. Without activation, you can't deploy your projects.
**Simple:** You reset your game console, but can't test your game until you log in and agree to the rules.

### registration (console registration)
**Meaning:** Recording a console's hardware identity with the platform holder for development, testing or support purposes. Registration enables tooling access, warranty service, firmware updates and audit trails.
**Usage:** "Register the replacement devkit before returning the faulty one."
**Related:** provisioning, serial number, devkit support, entitlement
**Plain:** A console maker (platform holder) records a console's unique hardware identity for development, testing or support. This enables tool access, warranty service, firmware updates and an audit trail.
**Simple:** Your devkit breaks. You register the replacement's serial number with the console maker first, so it gets tool access and support, then return the faulty one.

### developer account
**Meaning:** An account, usually under an organisation, authorised to access SDKs, documentation, forums and submission tools. Individual seats and roles control who can download tools or upload packages.
**Usage:** "Her developer account needs the publisher role before she can submit a patch."
**Related:** provisioning, organisation, role-based access, submission portal
**Plain:** A developer account is a login, usually under a company, that gives access to SDKs, documentation and submission tools. Roles decide who can download tools or upload packages.
**Simple:** A new teammate signs in to the studio's developer account and downloads tools. Uploading a patch is blocked until she is given the publisher role.

### organisation account (publisher account, studio account)
**Meaning:** The legal publishing or development entity that owns platform licence agreements, content records and store listings. Individual developer accounts operate under it with assigned permissions.
**Usage:** "The organisation account must accept the updated licence before downloads resume."
**Related:** developer account, publisher, licence agreement, submission portal
**Plain:** A company or studio account that owns the platform contracts, game records and store pages. Each developer's own account works under it with permissions it hands out.
**Simple:** A studio's main account owns its game's store page. Each team member logs in with their own account, which can only do what the studio allows.

### licence agreement (platform licence)
**Meaning:** The contract permitting a studio to develop and publish for a platform, covering SDK use, confidentiality, royalties, certification and termination. Breaching it can suspend provisioning or store rights.
**Usage:** "Legal reviewed the licence agreement before anyone downloaded the SDK."
**Related:** developer account, confidentiality, certification, publisher
**Plain:** The contract that lets a studio make and sell games for a console. It sets rules on tool use, secrecy, payments and approval, and breaking it can cut off access.
**Simple:** A studio signs a contract with a console maker. Only then can it download the official tools and sell its game in that console's store.

### confidentiality (confidential information)
**Meaning:** The obligation not to disclose platform SDKs, unreleased hardware details, documentation or roadmap information outside authorised channels. Console terms are often stricter than PC development norms.
**Usage:** "That SDK sample is under confidentiality, so keep the repository private."
**Related:** NDA, licence agreement, platform SDK, embargo
**Plain:** A duty not to share a console maker's private tools, documents, hardware details or future plans outside approved channels. Console rules are often stricter than for PC games.
**Simple:** A developer gets early documents about an unreleased console. Posting a screenshot of them online would break the promise to keep them private.

### non-disclosure agreement (NDA)
**Meaning:** A binding agreement restricting disclosure of confidential platform information and materials. Console NDA terms usually cover hardware specs, tool behaviour and pre-release plans.
**Usage:** "Sign the NDA before the platform holder issues the devkit."
**Related:** confidentiality, licence agreement, provisioning, embargo
**Plain:** A signed, binding promise not to share private information from a console maker. It usually covers hardware details, how the tools behave and plans not yet announced.
**Simple:** Before receiving a test console, a studio signs a paper promising not to tell anyone what is inside it or how it performs.

### serial number
**Meaning:** The unique hardware identifier for a console or devkit used for registration, support, provisioning and diagnostics. It distinguishes otherwise identical units in bugs and asset records.
**Usage:** "Quote the devkit serial number in the support ticket so they can check its provisioning state."
**Related:** registration, hardware identity, asset tracking, support
**Plain:** A unique code on each console or test unit. It tells otherwise identical machines apart when registering them, getting help, setting them up or tracking bugs.
**Simple:** Ten identical consoles sit on a shelf. The help desk asks for the code on the sticker underneath so they know exactly which one is broken.

### hardware identity
**Meaning:** Cryptographically protected identifiers and keys burned into a console that authenticate it to platform services and signing systems. Software cannot normally forge or clone these identities.
**Usage:** "The kit cannot activate because its hardware identity does not match the registration record."
**Related:** provisioning, signing keys, device certificate, activation
**Plain:** Protected codes and secret keys built into a console's chips that prove which machine it is to online services. Software normally cannot fake or copy them.
**Simple:** A console logs in to its maker's servers. The servers check a secret code baked into its chips, so a copied machine gets turned away.

### device certificate
**Meaning:** A digital certificate representing a console or devkit to platform servers and tools. It proves hardware identity during activation, updates and managed deployment.
**Usage:** "Renew the device certificate before the lab kits expire next quarter."
**Related:** hardware identity, provisioning, activation, authentication
**Plain:** A digital ID card that a console or test unit shows to the maker's servers and tools. It proves the machine's identity when activating, updating or receiving builds.
**Simple:** A test console asks for an update. It first shows its signed digital ID card, and only after the server accepts it does the download start.

### factory reset (system reset)
**Meaning:** Restoring a console to its initial software state, clearing accounts, packages and settings. Devkits often need re-provisioning or reactivation after a reset.
**Usage:** "Factory reset the testkit and reprovision it before the certification run."
**Related:** recovery mode, provisioning, activation, system update
**Plain:** Wiping a console back to how it was when new, removing accounts, installed games and settings. Test consoles often need to be set up and activated again afterwards.
**Simple:** You wipe a test console: your profile, games and settings vanish. It boots like a new machine and must be activated again before testing.

### recovery mode (safe mode, recovery menu)
**Meaning:** A minimal boot environment for repairing software state, reinstalling system software or clearing caches when the normal dashboard will not start. Access and options vary by platform.
**Usage:** "Boot into recovery mode and reinstall the system software from local media."
**Related:** factory reset, system update, boot failure, diagnostics
**Plain:** A stripped-down startup screen for fixing a console when its normal home screen won't load. It can reinstall the system software or clear stored temporary files; options differ by console.
**Simple:** Boot problem: the normal home screen never loads. A special repair menu offers to reinstall the system, so the console starts again.

### debug settings (debug menu, development settings)
**Meaning:** Devkit-only options controlling logging, network services, package installation, crash dumps and peripheral behaviour. They have no retail counterpart and must not be assumed by game code.
**Usage:** "Turn on verbose logging in debug settings or the network trace will be empty."
**Related:** devkit, testkit, retail kit, diagnostics
**Plain:** Options found only on test consoles that control logging, network services, game installs, crash records and controllers. Store-bought consoles don't have them, so game code must not depend on them.
**Simple:** A test console has a hidden menu switch that records every network message. The same game on a store-bought console has no such switch.

### development settings profile
**Meaning:** A saved collection of debug settings applied consistently across a team's kits. Profiles reduce variations that make bugs impossible to reproduce between machines.
**Usage:** "Apply the standard development settings profile to every new devkit in the lab."
**Related:** debug settings, provisioning, reproducibility, lab setup
**Plain:** A saved set of test-console options applied the same way to every console on a team. Matching setups stop bugs that appear on one machine but not another.
**Simple:** A team loads one saved list of switches onto all twenty test consoles, so a bug on one appears the same on every other.

### deploy (deployment)
**Meaning:** Copying a built package and its data to a target console and starting it for testing. Deployment can be over the local network, USB or a managed lab service.
**Usage:** "Deployment took nine minutes because the package includes the full streaming cache."
**Related:** target manager, package, build, remote debugging
**Plain:** Copying a finished game build and its files onto a console, then starting it for testing. The copy can travel over the local network, a cable or a shared lab system.
**Simple:** A developer finishes a new version on their computer. It copies over to the test console, which then launches the game so they can play it.

### deployment target
**Meaning:** The selected console instance that receives a build during development. In a shared lab it may be a physical kit, emulator or remote managed device.
**Usage:** "Pick a free deployment target with the matching firmware before starting the build."
**Related:** target, target manager, devkit, firmware
**Plain:** The specific console chosen to receive a game build during development. In a shared lab it might be a real console, a pretend one on a computer, or a remote machine.
**Simple:** A developer picks the third console in the list from a dropdown. The new build installs on that one machine, not on any of the others.

### remote debugging
**Meaning:** Debugging code running on a console from a workstation debugger over a network connection. Breakpoints, threads, memory and call stacks are inspected remotely.
**Usage:** "Remote debugging drops whenever the kit sleeps, so disable automatic sleep on devkits."
**Related:** target manager, debugger, devkit, crash dump
**Plain:** Finding and fixing problems in a game running on a console, using tools on a separate computer connected over a network. You can pause the game and inspect it from there.
**Simple:** The game runs on the console while a laptop across the room pauses it mid-jump and shows exactly what the game was doing at that moment.

### emulator (development emulator)
**Meaning:** Software simulating console hardware or APIs on a PC for early development without a physical kit. Fidelity is limited, so platform-specific behaviour still needs on-kit verification.
**Usage:** "The emulator is fine for UI work, but timing bugs need the real kit."
**Related:** simulator, devkit, host target, fidelity
**Plain:** Software on a computer that imitates a console so work can start without the real machine. It isn't exact, so console-specific behavior still has to be checked on real hardware.
**Simple:** A team tests menus on a laptop that pretends to be a console. The menus work, but a timing glitch only appears on the real machine.

### simulator
**Meaning:** A PC-hosted environment that runs console-targeted code with mocked services and hardware behaviour. Simulators prioritise convenience and speed over cycle accuracy.
**Usage:** "Run the save system in the simulator first, then verify it on the testkit."
**Related:** emulator, mock service, host build, devkit
**Plain:** A setup on a computer that runs console game code with stand-in versions of online services and hardware. It favors speed and convenience over matching the real machine exactly.
**Simple:** A developer tests saving a game on their computer, where a fake memory card stands in. Later they check the same save on a real console.

### host build (PC host build)
**Meaning:** A build of the game engine running on a developer PC with platform abstractions over native OS APIs. It supports rapid iteration but cannot prove console-specific behaviour.
**Usage:** "Gameplay is stable on the host build and crashes only in the console target."
**Related:** emulator, target, abstraction layer, platform SDK
**Plain:** A version of the game built to run on a developer's own computer, with a layer that swaps console features for computer ones. Changes are quick to try, but console-only behavior isn't proven.
**Simple:** A level plays smoothly on the developer's computer all day. Loaded onto the console, the same level crashes, revealing a console-only problem.

### console deployment pipeline
**Meaning:** The automated chain from source commit to built, signed-for-debug package deployed on a kit. It includes builds, asset cooking, package assembly and smoke tests.
**Usage:** "The console deployment pipeline now installs to a lab kit and captures the boot log."
**Related:** continuous integration, build farm, package, smoke test
**Plain:** An automatic chain of steps that takes new code, builds it, packages it for testing, installs it on a console and runs quick checks to see it starts.
**Simple:** A developer saves a code change. Without anyone touching anything, a fresh version gets built, installed on a test console and started to check it boots.

### build farm (build lab)
**Meaning:** A pool of machines and kits that builds and tests many targets in parallel. Console build farms reserve physical kits because emulation cannot replace hardware behaviour.
**Usage:** "The build farm queues console jobs until a free testkit is available."
**Related:** continuous integration, target pool, lab setup, scheduling
**Plain:** A group of computers and consoles that build and test many versions of a game at once. Console labs keep real machines because pretend ones can't fully copy the hardware.
**Simple:** Twenty games are waiting to be tested. Rows of computers build them side by side, and each waits its turn for a free real console.

### lab kit (lab console)
**Meaning:** A devkit or testkit kept in a shared test laboratory rather than on a desk. Access is scheduled, logged and often remotely controlled by automation.
**Usage:** "Reserve a lab kit with the older firmware to test the upgrade path."
**Related:** build farm, target manager, firmware, scheduling
**Plain:** A test console kept in a shared testing room instead of on someone's desk. Who uses it and when is booked and recorded, often controlled remotely by automatic tools.
**Simple:** A developer books console number seven in the testing room for an hour, then controls it from their own desk without walking over.

### kit pool (device pool)
**Meaning:** The managed collection of devkits, testkits and retail units available to a team. Pool policies control firmware versions, provisioning and checkout.
**Usage:** "The kit pool has no unit on the current firmware, so the certification build waits."
**Related:** lab kit, build farm, asset tracking, firmware management
**Plain:** The managed set of test consoles and store-bought units a team can use. Shared rules decide which system versions they run, how they are set up and who borrows them.
**Simple:** A team's shared shelf holds twelve consoles. A sign-out sheet and posted rules say which version each runs and who may take one.

### asset tracking (hardware inventory)
**Meaning:** Record-keeping for consoles, peripherals and accessories by serial number, location, owner and state. It supports provisioning, repairs, audits and licence compliance.
**Usage:** "Asset tracking shows that kit is in repair, not missing."
**Related:** serial number, registration, provisioning, support
**Plain:** Keeping records of every console and accessory by its unique code, location, owner and condition. It helps with setup, repairs, checks and staying within the contract.
**Simple:** A console isn't on its shelf. The tracking list shows it was sent for repair on Monday, so nobody panics that it was lost.

### checkout (kit checkout)
**Meaning:** Formally assigning a shared console to a person or task for a period. Checkout records prevent two teams deploying to the same kit simultaneously.
**Usage:** "Check out the testkit for the afternoon so automation does not reboot it mid-run."
**Related:** kit pool, scheduling, target manager, lab kit
**Plain:** Officially reserving a shared console for one person or task for a set time. The record stops two teams from sending builds to the same console at once.
**Simple:** A tester reserves console four for the afternoon. When another team tries to install their game on it, the system says it is taken.

### firmware (system software version)
**Meaning:** The console operating system and low-level software version installed on a kit. SDKs, tools and games usually declare minimum and tested firmware ranges.
**Usage:** "That SDK requires a newer firmware than the lab kit is running."
**Related:** system update, SDK version, compatibility, recovery mode
**Plain:** The console's built-in operating system and low-level software, and which version a machine is running. Tools and games usually list the lowest and the tested versions they work with.
**Simple:** A new tool refuses to start because the console runs an older system version. After updating the console, the tool opens normally.

### system update handling
**Meaning:** The discipline of testing, deferring or adopting console system software updates across a team's kits. Uncontrolled updates can break SDK tooling or change behaviour before release.
**Usage:** "Freeze system updates on certification kits until we finish the submission."
**Related:** firmware, update policy, compatibility testing, platform SDK
**Plain:** Deciding on purpose when a team's consoles install system updates: testing them first, putting them off, or adopting them. Unplanned updates can break tools or change game behavior before launch.
**Simple:** A team is about to send their game for approval. They turn off automatic updates so a surprise system change can't break things that week.

### update deferral (firmware freeze)
**Meaning:** Deliberately keeping lab kits on a known firmware version during development or certification. One designated kit tracks the newest system software so surprises are caught early.
**Usage:** "Keep the firmware freeze until the gold master is approved, except on the canary kit."
**Related:** system update handling, canary kit, firmware, certification
**Plain:** Keeping lab consoles on one known system version during development or approval. One chosen console still gets the newest version so problems show up early.
**Simple:** Every lab console stays on the same system version until launch. Only one console gets each new update, to warn the team about trouble.

### canary kit
**Meaning:** A single designated console updated immediately to preview or latest system software to detect breakage early. Findings are shared before the rest of the lab upgrades.
**Usage:** "The canary kit caught the suspend regression a week before the lab-wide update."
**Related:** update deferral, system update handling, compatibility testing, firmware
**Plain:** A single chosen console that installs the newest or upcoming system update right away to catch problems early. What it reveals is shared before other consoles update.
**Simple:** One console gets the new system update first. The game's pause screen breaks on it, so the team fixes that before updating every other machine.

### preview firmware (prerelease system software)
**Meaning:** Pre-release console system software distributed to developers under confidentiality for compatibility testing. Games must usually continue to work on the current retail firmware.
**Usage:** "Test on preview firmware, but ship against the public release."
**Related:** firmware, system update, compatibility, confidentiality
**Plain:** An early version of console system software given privately to developers to test their games. Games usually still have to work on the version players currently have.
**Simple:** A studio tries its game on next month's console update, shared with them in secret. The game still must run on players' current version.

### networking (devkit networking)
**Meaning:** Wired or wireless connection between workstation, devkit, licence services and platform servers. Devkit networks support deployment, debugging, profiling and controlled online tests.
**Usage:** "Devkit networking needs a separate VLAN so retail traffic never reaches the lab."
**Related:** deployment, remote debugging, target manager, profiling
**Plain:** How a developer's computer, test consoles and the console maker's servers connect, by cable or wireless. It lets teams send builds, find bugs, measure speed and run controlled online tests.
**Simple:** A developer's computer and a test console share a network. Builds flow over it, and the console can reach the maker's servers for online tests.

### wired connection (Ethernet deployment)
**Meaning:** Deploying and debugging over a cabled network link, preferred for speed and reliability. Wireless deployment is convenient but prone to bandwidth and latency variance.
**Usage:** "Use a wired connection for the 40 GB package; Wi-Fi deployment keeps timing out."
**Related:** devkit networking, deployment, bandwidth, latency
**Plain:** Sending builds to a console and checking it for problems over a network cable. Teams prefer it for speed and reliability, since wireless speed and delays vary more.
**Simple:** A huge game build keeps failing to copy over Wi-Fi. Plugging a cable between computer and console makes it copy steadily to the end.

### wireless deployment
**Meaning:** Deploying builds to a kit over Wi-Fi instead of Ethernet. It is flexible for desk kits but slower and less predictable in crowded labs.
**Usage:** "Wireless deployment works for patches, but profile with the cable attached."
**Related:** wired connection, deployment, devkit networking, bandwidth
**Plain:** Sending game builds to a console over Wi-Fi instead of a cable. Handy for consoles on desks, but slower and less predictable in labs full of other wireless devices.
**Simple:** A developer sends a small fix to the console on their desk over Wi-Fi. In a busy lab, the same copy crawls and sometimes stalls.

### discovery (target discovery)
**Meaning:** Automatic finding of devkits or testkits on the local network by tools. Discovery depends on broadcast services, network segments and kit network settings.
**Usage:** "Target discovery misses kits on the other subnet, so register them manually."
**Related:** target manager, devkit networking, static registration, network segment
**Plain:** Tools automatically spotting test consoles on the local network. Whether it works depends on the network layout, how it's divided into sections, and each console's network settings.
**Simple:** A developer opens the tool and three consoles appear in a list by themselves. A fourth console on another floor's network never shows up.

### static registration
**Meaning:** Manually recording a console's network address in tooling when automatic discovery cannot reach it. Used across subnets, VPNs or segmented lab networks.
**Usage:** "Add a static registration for the remote lab kit behind the firewall."
**Related:** discovery, target manager, devkit networking, provisioning
**Plain:** Typing a console's network address into the tools by hand when automatic finding can't reach it. Used when consoles sit on separate or protected network sections.
**Simple:** A console in another building doesn't appear in the list. The developer types in its address by hand, and the tools can now reach it.

### IP address assignment (kit addressing)
**Meaning:** How a devkit obtains its network address, by DHCP reservation or fixed assignment. Stable addressing matters for automation, debugging and licence checks.
**Usage:** "Reserve the kit's IP address by hardware identity so scripts stop breaking after reboots."
**Related:** devkit networking, DHCP, static registration, automation
**Plain:** How a test console gets its network address: either reserved for it automatically or set by hand. A steady address matters for automatic tools, bug hunting and license checks.
**Simple:** A console gets a new network address after each restart, breaking scripts. Reserving one address for it keeps the scripts finding it every time.

### licence server (licence service)
**Meaning:** A platform or local service that validates SDK and tool licences at build or run time. Outages can block compilation even when hardware is healthy.
**Usage:** "The licence server is down, so every console build fails before linking."
**Related:** provisioning, activation, platform SDK, toolchain
**Plain:** A service that checks whether the console tools and build software are licensed before they run. If it goes down, building can stop even when every machine works.
**Simple:** The license-checking service goes offline. Every developer's build stops with an error, even though their computers and consoles are fine.

### offline development kit (offline kit)
**Meaning:** A devkit permitted or configured to work without continuous platform server contact, within licence limits. Offline policies differ sharply from retail consumer assumptions.
**Usage:** "The offline kit still needs periodic licence renewal before the tools unlock."
**Related:** provisioning, licence server, activation, devkit
**Plain:** A test console allowed or set up to work without constantly contacting the maker's servers, within the contract's limits. Its rules differ greatly from those for home consoles.
**Simple:** A test console in a room without internet keeps working for development, but it still must check in now and then to renew its license.

### crash dump (dump file)
**Meaning:** A captured snapshot of process memory, threads and registers at crash time, retrieved from a devkit for offline analysis. Dumps are the primary evidence for on-console crashes.
**Usage:** "Pull the crash dump from the kit and open it in the debugger on the workstation."
**Related:** remote debugging, exception handling, diagnostics, symbol file
**Plain:** A saved snapshot of a program's memory and state at the moment it crashed, copied off a test console to study later. It is the main evidence for console crashes.
**Simple:** The game crashes on a test console. A file capturing everything at that instant is copied to a computer, where a developer studies what went wrong.

### symbol file (debug symbols)
**Meaning:** Data mapping addresses to functions, source lines and variables for crash analysis. Console symbol files are generated with the build and kept with the dump.
**Usage:** "Without the matching symbol file the crash dump is just a list of addresses."
**Related:** crash dump, build, debugging, stack trace
**Plain:** A file that connects raw memory locations to function names, code lines and variable names when studying crashes. It is made with each build and kept alongside crash records.
**Simple:** A crash report shows only long number codes. Loading the matching file turns them into names like "jump code, line 40" so developers know where.

### remote console (managed kit)
**Meaning:** A devkit hosted in a lab or cloud facility and accessed remotely for builds and tests. Remote kits solve hardware scarcity but add network and scheduling constraints.
**Usage:** "The remote console is booked until noon, so run host tests first."
**Related:** lab kit, kit pool, deployment, scheduling
**Plain:** A test console kept in a lab or data center and used from afar for builds and tests. It helps when consoles are scarce but brings network and booking limits.
**Simple:** A developer at home books a console sitting in a faraway lab. They install their game and play it through a window on their laptop.

### desk kit (personal devkit)
**Meaning:** A devkit assigned to an individual developer's desk for daily iteration. Fast access aids development but firmware and settings drift must be managed centrally.
**Usage:** "My desk kit is on preview firmware, which explains the new suspend behaviour."
**Related:** lab kit, devkit, firmware, provisioning
**Plain:** A test console given to one developer to keep at their desk for daily work. Quick access helps, but its system version and settings must be kept in line centrally.
**Simple:** A developer tests every small change on the console beside their keyboard. Because they updated it early, it behaves differently from the team's other machines.

### replacement kit (loaner kit)
**Meaning:** A temporary console issued while a registered kit is repaired or replaced. It must be provisioned and asset-tracked like any other development unit.
**Usage:** "Provision the loaner kit today; the faulty unit ships back tomorrow."
**Related:** registration, provisioning, asset tracking, support
**Plain:** A temporary console handed out while a registered one is being repaired or replaced. It must be set up and recorded in the inventory like any other test console.
**Simple:** A studio's console breaks and goes off for repair. A borrowed one arrives, gets set up and added to the inventory list before anyone uses it.

### kit support (developer support)
**Meaning:** Platform-holder assistance for hardware faults, provisioning problems and SDK tool failures. Support usually requires serial numbers, logs and organisation account details.
**Usage:** "Developer support confirmed the kit's power supply is failing, not the firmware."
**Related:** serial number, diagnostics, registration, platform holder
**Plain:** Help from the console maker for broken hardware, setup problems and tool failures. They usually ask for unique console codes, logs and the studio's main account details.
**Simple:** A test console won't power on. The studio contacts the console maker with its sticker code and logs, and they confirm the power supply is broken.

### platform holder (first party)
**Meaning:** The company that designs, manufactures and controls the console platform and its store, SDK and certification rules. It is the authority for provisioning, updates and submission.
**Usage:** "The platform holder blocked activation until the new licence was signed."
**Related:** licence agreement, certification, provisioning, first-party services
**Plain:** The company that designs, builds and controls a console, including its store, tools and approval rules. It has the final say on console setup, updates and game submissions.
**Simple:** A studio finishes its game, but the company that makes the console decides whether it goes on the store and when test consoles get activated.

### silicon revision (hardware revision)
**Meaning:** A revised version of console hardware with fixes or cost changes that may affect performance, thermals or peripheral behaviour. Devkits may not match every retail revision.
**Usage:** "Re-test frame pacing on the later silicon revision before locking performance targets."
**Related:** devkit fidelity, retail kit, hardware budgets, thermal limits
**Plain:** A newer version of a console's hardware with fixes or cheaper parts that may change speed, heat or how accessories behave. Test consoles may not match every store version.
**Simple:** A console maker quietly updates the chips in newer machines. A game that ran smoothly before now stutters slightly on the newer version.

### devkit fidelity
**Meaning:** How closely a devkit's CPU, GPU, memory and storage behaviour match retail consoles. High fidelity still excludes retail signing, store and some thermal conditions.
**Usage:** "Do not trust devkit fidelity for thermal throttling; confirm on a retail kit."
**Related:** silicon revision, testkit, retail kit, performance profiling
**Plain:** How closely a test console's processor, graphics, memory and storage behave like a store-bought console. Even a close match leaves out store checks, signing and some heat effects.
**Simple:** A game runs smoothly on the test console. On a store-bought one in a hot room, it slows down from heat the test console never showed.

### kit configuration (console configuration)
**Meaning:** The hardware variant, storage size, firmware and attached peripherals of a specific console. Bugs may depend on configuration rather than on the game build alone.
**Usage:** "Record the kit configuration in every performance report, including storage type."
**Related:** firmware, silicon revision, peripheral, reproducibility
**Plain:** The exact makeup of one console: its hardware version, storage size, system version and plugged-in accessories. Some bugs depend on this setup, not just on the game itself.
**Simple:** A game loads slowly on one console but fast on another. The slow one has a different kind of storage drive, which is the real cause.

### peripheral provisioning
**Meaning:** Registering and configuring controllers, cameras, headsets or development accessories with a kit. Unprovisioned peripherals can appear missing to builds.
**Usage:** "Provision the camera peripheral before running the motion-control test."
**Related:** provisioning, peripheral support, kit configuration, input device
**Plain:** A development kit needs to know about each extra device it uses. If a device isn't registered, the project might not see it.
**Simple:** You plug in a camera, but the game doesn't notice. Tap 'Add Device' in the menu to let the kit recognize it.

### expired kit (deprovisioned kit)
**Meaning:** A console whose development rights, certificate or registration have lapsed or been revoked. It may boot retail software but will refuse development deployment.
**Usage:** "That expired kit is now retail-only until support re-provisions it."
**Related:** deprovisioning, provisioning, device certificate, activation
**Plain:** A console whose development permissions, digital ID or registration ran out or were taken away. It may still play store-bought games but refuses to install test builds.
**Simple:** A test console's developer pass runs out. It still plays shop-bought games, but when the developer tries to install a new test build, it refuses.

### deprovisioning
**Meaning:** Removing a console's development rights, registrations or organisational link, typically on return, sale or licence end. The kit reverts to consumer restrictions.
**Usage:** "Run deprovisioning before the kit leaves the building for repair."
**Related:** provisioning, expired kit, asset tracking, confidentiality
**Plain:** Removing a console's development permissions, registrations and link to the studio, usually when it's returned, sold or the contract ends. It then works like a normal home console.
**Simple:** Before a test console ships out for repair, the studio removes its special developer access. It now behaves like any console from a shop.

### multi-kit development (kit fleet management)
**Meaning:** Managing many devkits with consistent firmware, settings, accounts and tool versions across a studio. Fleet discipline prevents "works on my kit" failures.
**Usage:** "Multi-kit development needs an owner, or every desk drifts to a different firmware."
**Related:** kit pool, provisioning, system update handling, configuration management
**Plain:** Looking after many test consoles across a studio so their system versions, settings, accounts and tools all match. This prevents bugs that only happen on one person's console.
**Simple:** A studio keeps forty consoles on the same update and settings. When a bug appears, it shows up on everyone's console, not just one.

### devkit extra memory (debug memory mode)
**Meaning:** Additional RAM on development kits beyond what retail consoles have, usable for debug builds, tools and instrumentation. Teams must still verify the game fits the retail memory budget with the extra memory disabled.
**Usage:** "It only runs because the devkit's extra memory is on; turn on retail memory mode before you call it fixed."
**Related:** memory budget (RAM budget), devkit, memory certification (memory ceiling tests), debug build
**Plain:** Test consoles for developers often have more memory than the ones sold in shops, which helps with debugging but can hide real memory problems.
**Simple:** Practising a packing list with a bigger suitcase than you'll actually travel with; you must test with the real one too.

### first-party, second-party, third-party developer
**Meaning:** Labels for a studio's relationship to a platform holder: first-party studios are owned by it, second-party are independent but funded or published by it, often as exclusives, and third-party are independent developers releasing on the platform.
**Usage:** "As a third-party studio we ship on every console, unlike the first-party teams."
**Related:** platform holder, exclusive, publisher, porting studio (porting partner, co-development partner)
**Plain:** Terms for how close a game studio is to a console maker: owned by them, working for them, or fully independent.
**Simple:** Like a supermarket's own brand, a brand it pays to stock exclusively, and any other brand on the shelf.

### platform developer portal and forums (licensed developer forums)
**Meaning:** Private, access-controlled websites run by platform holders where licensed developers get SDKs, documentation, tools and support, and can discuss confidential technical details covered by non-disclosure agreements.
**Usage:** "Don't post that on a public forum; ask on the platform developer forums, they're under NDA."
**Related:** NDA (non-disclosure agreement), devkit, SDK (software development kit), platform holder
**Plain:** Private websites where approved game makers get a console maker's tools and talk about secret technical details they're not allowed to share publicly.
**Simple:** A members-only clubhouse where everyone has signed a promise not to repeat what is said inside.
