# iOS Security

### Jailbreak
**Meaning:** Exploiting iOS to remove Apple's code-signing and sandbox restrictions, granting root shell access. Jailbreaking breaks the code-signing chain that normally confines apps.
**Usage:** "The analysis device is jailbroken, so instrumentation tools can attach freely."
**Related:** Rootful, Rootless, Bootrom Exploit, Sandbox Escape
**Plain:** Using a flaw in iOS to remove Apple's checks that only approved code runs and that apps stay boxed in. The person gains full control over the phone.
**Simple:** A phone that normally only opens approved apps now lets its owner change anything, even the home screen's inner workings.

### Rootful Jailbreak
**Meaning:** A jailbreak remounting the system volume read-write and installing tweaks into system paths. Rootful jailbreaks modify the sealed system image.
**Usage:** "Old rootful jailbreaks break whenever Apple updates the seal."
**Related:** Rootless, System Volume, Remount, Tweak Injection
**Plain:** A jailbreak that makes the protected system storage writable and installs changes directly into system folders. Doing this alters the system copy Apple sealed against changes.
**Simple:** Instead of adding stickers to a rented car, someone opens the engine and swaps parts the maker sealed shut.

### Rootless Jailbreak
**Meaning:** A jailbreak keeping the system volume sealed and installing tweaks under /var/jb. Rootless jailbreaks avoid modifying the signed system snapshot.
**Usage:** "Rootless jailbreaks put everything under /var/jb and survive updates better."
**Related:** Rootful, /var/jb, Tweak Injection, palera1n
**Plain:** A jailbreak that leaves the sealed system storage untouched and puts all its changes in one separate folder. The signed system copy stays unmodified.
**Simple:** Rather than repainting a sealed room, you put all your new furniture in the garage and leave the room locked.

### Tweak
**Meaning:** A jailbreak modification hooking iOS framework behavior to alter apps or UI. Tweaks are Objective-C/Swift libraries injected into processes.
**Usage:** "Install the tweak to bypass the splash-screen check on the test device."
**Related:** Substrate, Substitute, Injection, Hooking
**Plain:** An add-on for a jailbroken iPhone that changes how built-in parts of iOS behave, altering apps or the interface. It is a small code library loaded into running apps.
**Simple:** On a jailbroken phone, an add-on makes every app's icons bounce when tapped, though no app was built that way.

### Cydia Substrate
**Meaning:** The classic runtime for tweak injection hooking Objective-C methods via MSHook. Substrate provides CydiaSubstrate.framework for tweak development.
**Usage:** "The tweak uses Substrate's MSHookMessageEx to intercept the login method."
**Related:** Substitute, ElleKit, Hooking, Method Swizzling
**Plain:** The classic jailbreak tool that loads tweaks into apps and lets them swap out an app's built-in actions while it runs. It supplies a library developers use to make tweaks.
**Simple:** A tool slips a new recipe card into a cookbook so pressing "Bake" follows your card instead of the original.

### Substitute / ElleKit
**Meaning:** Modern tweak-injection runtimes replacing Substrate on rootless jailbreaks. Substitute and ElleKit hook methods and inject libraries equivalently.
**Usage:** "ElleKit replaced Substrate on this rootless jailbreak."
**Related:** Cydia Substrate, Injection, Rootless, Hooking
**Plain:** Newer tools that load tweaks into apps on rootless jailbreaks, taking over from Cydia Substrate. Both intercept an app's actions and load extra code in the same way.
**Simple:** The old adapter stopped fitting the new phone, so a fresh adapter now plugs in the same add-ons.

### Bootrom Exploit (checkm8)
**Meaning:** A hardware-level iOS bootrom flaw (checkm8) exploited for tethered jailbreaks on A5-A11 devices. Bootrom exploits cannot be patched in software.
**Usage:** "checkm8 devices stay jailbreakable forever because the bug is in hardware."
**Related:** Jailbreak, Tethered Jailbreak, palera1n, DFU Mode
**Plain:** A flaw in the unchangeable startup code built into certain older iPhone chips, used for jailbreaks that need a computer at each start. Because the code is in hardware, updates cannot fix it.
**Simple:** A lock with a manufacturing defect: no new key or update fixes it, because the flaw is cast into the metal.

### Tethered / Semi-Tethered Jailbreak
**Meaning:** Jailbreak kinds requiring a computer reboot (tethered) or on-device reactivation (semi-tethered) after each reboot. Untethered jailbreaks persist automatically.
**Usage:** "It's semi-tethered: reboot, open the app, re-jailbreak, then the tweaks load."
**Related:** Bootrom Exploit, Untethered, Reboot, Persistence
**Plain:** Jailbreak types that switch off after each restart: tethered ones need a computer to restart into the jailbroken state, semi-tethered ones need an app reopened on the phone. Untethered ones stay active.
**Simple:** After every restart, the phone returns to normal until you open a special app and turn the changes back on.

### Sideloading (iOS)
**Meaning:** Installing apps outside the App Store via developer certificates, enterprise signing, or alternative stores. Sideloaded apps need short-lived provisioning profiles.
**Usage:** "Sideload the internal build with a development profile on QA devices."
**Related:** Developer Certificate, Provisioning Profile, AltStore, EU Alternative Marketplace
**Plain:** Installing iPhone apps without the App Store, using developer certificates, company signing, or alternative stores. These apps rely on permission files that expire after a short time.
**Simple:** A tester gets the unreleased game straight onto their phone, skipping the store, but it stops opening when its pass expires.

### AltStore / SideStore
**Meaning:** Apps that sideload other apps using a personal developer certificate and periodic re-signing. AltStore refreshes apps before their 7-day profiles expire.
**Usage:** "AltStore re-signs the app every few days so it doesn't expire."
**Related:** Sideloading, Apple ID Signing, JIT, Refresh
**Plain:** Apps that install other apps using a personal developer account and keep re-signing them on a schedule. They renew each app before its seven-day permission file runs out.
**Simple:** A helper app quietly renews your homemade game's weekly pass, so the game keeps opening instead of going grey.

### Developer Certificate (Apple Development / Distribution)
**Meaning:** Certificates issued by Apple authorizing development builds or App Store distribution. Certificates are tied to a private key and expire annually.
**Usage:** "Export the distribution certificate carefully: losing the key blocks signing."
**Related:** Code Signing, Provisioning Profile, Keychain, CSR
**Plain:** A digital ID card from Apple that lets a developer sign test builds or App Store releases. It is linked to a secret key on the developer's computer and expires yearly.
**Simple:** Like a yearly membership badge: with it and your matching key, the store accepts your app; lose the key and you're stuck.

### CSR (Certificate Signing Request)
**Meaning:** The file containing a public key and identity used to request a certificate from Apple. The private key never leaves the Mac.
**Usage:** "Generate the CSR in Keychain Access and upload it to the portal."
**Related:** Developer Certificate, Private Key, Portal, Keychain Access
**Plain:** A file holding a public key and your identity, sent to Apple to request a certificate. The matching private key stays on your Mac and is never sent.
**Simple:** You mail Apple a form with your name and a copy of your padlock, but keep the only key at home.

### TCC (Transparency, Consent, and Control)
**Meaning:** iOS's privacy permission database gating camera, microphone, photos, location, contacts, and more. TCC prompts are the system permission dialogs users see.
**Usage:** "TCC denied the microphone, so the call screen shows a settings deep link."
**Related:** Permissions, Usage Description, Authorization Status, Privacy
**Plain:** iOS's record of which apps may use the camera, microphone, photos, location, contacts and more. When an app first asks for one, TCC shows the permission pop-up.
**Simple:** A map app asks to see your location; you tap Allow, and the phone remembers that answer for next time.

### TCC Database (~/Library/Application Support/com.apple.TCC)
**Meaning:** The SQLite database storing per-app permission grants on macOS and jailbroken iOS. TCC entries record the authorizing audit messages.
**Usage:** "Inspect the TCC database to see which app was granted Accessibility."
**Related:** TCC, Permissions, SQLite, macOS Security
**Plain:** A database file storing each app's granted permissions on a Mac, or on a jailbroken iPhone. Each entry records which app got access and the request that granted it.
**Simple:** A guest book listing who was let into which room, like "Zoom: camera, allowed," kept by the building.

### Permission Prompt (System Authorization Dialog)
**Meaning:** The iOS dialog requesting user consent for a protected resource. Denial records a persistent status the app must detect.
**Usage:** "Handle the denied branch by sending the user to Settings."
**Related:** TCC, Authorization Status, Usage Description, Unsupported APIs
**Plain:** The iOS pop-up asking the user to allow access to something protected, like photos or location. If the user says no, the phone remembers, and the app must notice and handle it.
**Simple:** A photo app asks for your pictures; you tap Don't Allow, so it shows a note explaining how to change this in Settings.

### Usage Description (Privacy - Camera Usage Description)
**Meaning:** The Info.plist string explaining why the app needs a protected resource, shown in the prompt. Missing or generic strings cause review rejection.
**Usage:** "Write a specific camera usage description or review rejects the build."
**Related:** TCC, Info.plist, App Review, Permission Prompt
**Plain:** A sentence in the app's settings file explaining why it needs something protected, like the camera; the permission pop-up displays it. Missing or vague sentences get the app rejected by Apple.
**Simple:** The camera pop-up reads "Scan your receipts to track spending" instead of just asking for the camera with no reason.

### Keychain (iOS)
**Meaning:** Apple's encrypted per-device credential store protected by the Secure Enclave and device passcode classes. Keychain items survive app updates and normally stay on the device even after the app is uninstalled.
**Usage:** "Store the refresh token in the Keychain, never UserDefaults."
**Related:** Keychain Access Control, kSecAttrAccessible, SecItem, Secure Enclave
**Plain:** Apple's encrypted storage for passwords and secret keys on each device, protected by a security chip and the phone's passcode. Saved items survive app updates and usually remain even after deleting the app.
**Simple:** A login app saves your password in a locked safe built into the phone, not in a notebook on the desk.

### Keychain Access Control (Accessibility Classes)
**Meaning:** Attributes (kSecAttrAccessible*) controlling when Keychain items are available: always, after first unlock, when device unlocked, ThisDeviceOnly variants. Classes balance availability vs security.
**Usage:** "Use AfterFirstUnlockThisDeviceOnly so tokens stay available in background fetch."
**Related:** Keychain, ThisDeviceOnly, First Unlock, Background Access
**Plain:** Settings on each saved Keychain item deciding when it can be read: always, after the first unlock since restart, only while unlocked, and whether it may leave this device. They trade convenience against safety.
**Simple:** A saved password opens only while your phone is unlocked, so a background task cannot read it when the screen is locked.

### Keychain Access Group (Entitlement)
**Meaning:** The entitlement letting apps from the same team share Keychain items. Access groups scope sharing to apps signed by the same team.
**Usage:** "Add the shared access group so the extension reads the main app's token."
**Related:** Entitlements, App Groups, Team ID, Sharing
**Plain:** A permission that lets apps from the same developer team share saved Keychain items. Only apps signed by that same team can join the shared group.
**Simple:** A shopping app and its home-screen widget both read your login from one shared drawer that only that company's apps can open.

### FairPlay
**Meaning:** Apple's DRM system encrypting App Store binaries and media with per-device keys. FairPlay decryption requires loaded keys on a legitimate device, blocking simple IPA extraction.
**Usage:** "Store IPAs come FairPlay-encrypted; dumping needs a jailbroken device."
**Related:** IPA, DRM, Decryption, App Store Binary
**Plain:** Apple's copy protection that scrambles App Store apps and media with keys tied to each device. Unscrambling needs those keys loaded on a genuine device, so simply copying the app file out doesn't work.
**Simple:** You copy a store game file to a friend's computer, but it's scrambled nonsense there because only your phone holds the unlock key.

### App Thinning (Slicing)
**Meaning:** Apple's delivery of only the slices an app needs per device: architecture, scale, features. Thinning shrinks downloads and complicates binary analysis.
**Usage:** "The downloaded slice lacks other ABIs, which changes what reverse engineers see."
**Related:** Slicing, On-Demand Resources, Bitcode, Download Size
**Plain:** Apple’s App Store can build a smaller download by selecting the code and images suited to your device before you install an app.
**Simple:** You download a game on an iPhone. The App Store leaves out artwork used only on the iPad.

### Bitcode (deprecated)
**Meaning:** Apple's former intermediate representation recompiled per device by the store. Bitcode was deprecated and removed from modern submissions.
**Usage:** "Bitcode is dead: submit a normal arm64 slice."
**Related:** App Thinning, Compilation, Deprecated, LLVM
**Plain:** A halfway form of app code that Apple's store used to rebuild for each device. Apple has stopped using it, and new app submissions no longer include it.
**Simple:** Like sending a recipe instead of a cake so the bakery bakes it fresh. The bakery stopped doing that; now you send the cake.

### On-Demand Resources (ODR)
**Meaning:** Asset packs downloaded by the OS only when needed, purged under storage pressure. ODR tags prefetch content and release it later.
**Usage:** "Put the tutorial videos in an on-demand tag so the install stays small."
**Related:** App Thinning, Asset Pack, Prefetch, NSBundleResourceRequest
**Plain:** Extra app content the phone downloads only when it's needed and may delete when storage gets low. Developers label content so it can be fetched early and freed later.
**Simple:** A game installs small, then downloads level five's pictures just before you reach it, and clears them out when space runs short.

### AMFI (Apple MobileFileIntegrity)
**Meaning:** The kernel subsystem enforcing code-signing policy, entitlements, and library validation. AMFI rejects unsigned or improperly entitled code.
**Usage:** "AMFI denied the dylib because the library validation entitlement was missing."
**Related:** Code Signing, Library Validation, Hardened Runtime, Policy
**Plain:** A core part of iOS and macOS that enforces the rules about signed code and permissions, including which libraries may load. It blocks code that isn't signed or lacks the right permissions.
**Simple:** A bouncer checks every program's signature and pass at the door; no proper stamp, no entry.

### Library Validation
**Meaning:** The requirement that all loaded libraries be signed by Apple or the app's team. Library validation blocks injecting unsigned tweaks into stock apps.
**Usage:** "Disable library validation in dev builds to load the test framework."
**Related:** AMFI, Code Signing, Injection, Entitlement
**Plain:** A rule that every code library an app loads must be signed by Apple or the app's own team. This stops outside, unsigned add-ons from being slipped into regular apps.
**Simple:** A band only lets musicians with the band's own badge on stage; a stranger with a guitar gets turned away.

### Hardened Runtime
**Meaning:** macOS/iOS runtime protections (library validation, restricted APIs, code-signing enforcement) for notarized apps. Hardened runtime is required for notarization.
**Usage:** "The hardened runtime flags the JIT; add the entitlement for debugging."
**Related:** Notarization, Library Validation, Entitlements, JIT
**Plain:** A set of protections for Mac and iPhone apps, including library checks, restricted features and stricter signing rules. Apple requires it before a Mac app can be notarized.
**Simple:** An app agrees to run with its doors locked: no strangers' code allowed in, and risky tools only with written permission.

### Notarization (macOS)
**Meaning:** Apple's automated malware scan and stapling of Developer ID-signed macOS apps. Gatekeeper requires notarized binaries to run by default.
**Usage:** "Notarize the DMG so Gatekeeper lets users open it without warnings."
**Related:** Gatekeeper, Developer ID, Stapling, Hardened Runtime
**Plain:** Apple's automatic check of a signed Mac app for malicious software, which then attaches an approval ticket. By default, the Mac's Gatekeeper only opens downloaded apps that passed this check.
**Simple:** You send your app to Apple for an inspection stamp; afterwards, people's Macs open it without a scary warning.

### Gatekeeper
**Meaning:** macOS's mechanism enforcing signed-and-notarized app execution for downloaded software. Gatekeeper blocks unsigned binaries from the internet.
**Usage:** "Gatekeeper quarantined the unsigned build until we notarized it."
**Related:** Notarization, Quarantine, XProtect, Translocation
**Plain:** A macOS feature that checks apps downloaded from the internet before they open, requiring them to be signed and notarized. Unsigned apps from the internet are blocked.
**Simple:** You double-click a downloaded app with no maker's signature, and your Mac refuses to open it, showing a warning instead.

### Quarantine Attribute (com.apple.quarantine)
**Meaning:** The extended attribute marking files downloaded from the internet. Gatekeeper checks quarantine before first launch.
**Usage:** "Clear the quarantine flag on CI artifacts with xattr -dr."
**Related:** Gatekeeper, xattr, Downloaded File, First Launch
**Plain:** A hidden tag a Mac adds to files downloaded from the internet. Before such a file opens for the first time, Gatekeeper sees the tag and checks the file.
**Simple:** Your Mac puts an invisible "from the internet" sticker on a download, so it gets inspected the first time you open it.

### Sandbox Escape
**Meaning:** A bug or exploit breaking iOS sandbox confinement to access other containers or the system. Sandbox escapes combine with kernel exploits for full jailbreaks.
**Usage:** "The WebKit bug alone gives a sandbox escape; chaining needs a kernel primitive."
**Related:** Sandbox, Exploit Chain, Seatbelt, Kernel Exploit
**Plain:** A flaw that lets an app break out of the walled-off space iOS gives it and reach other apps' data or the system. For a full jailbreak, it is combined with a deeper core-system flaw.
**Simple:** A game is meant to stay in its own room, but a broken wall lets it peek into the photo app's room.

### Seatbelt (Sandbox Profile)
**Meaning:** The kernel sandbox engine (sandboxd) applying per-process profiles derived from entitlements. Seatbelt profiles are compiled SBPL rules enforced in the kernel.
**Usage:** "Seatbelt denies the file read even though the path exists."
**Related:** Sandbox, SBPL, Entitlements, Profile
**Plain:** The engine at the heart of the operating system that enforces each app's rule list about what it may touch. The rules come from the app's permissions and are checked by the system core itself.
**Simple:** An app tries to open a file that exists, but the house rulebook says that room is off limits, so the door stays shut.

### Kernel Exploit
**Meaning:** A vulnerability in the XNU kernel granting arbitrary code execution in kernel space. Kernel exploits complete jailbreak chains.
**Usage:** "Chain the sandbox escape with a kernel exploit for root."
**Related:** Exploit Chain, XNU, KASLR, Proc Root
**Plain:** A flaw in the iPhone's core system that lets code run with the highest level of control. It is usually the final step that completes a jailbreak.
**Simple:** Someone already out of their room finds the building manager's master key, and now controls every room.

### KASLR (Kernel Address Space Layout Randomization)
**Meaning:** Randomizing kernel addresses at boot to impede exploit reliability. Bypassing KASLR needs an address leak primitive.
**Usage:** "Without a KASLR leak the exploit only works one boot in fifty."
**Related:** Kernel Exploit, ASLR, Info Leak, Mitigation
**Plain:** The core system code is placed at random memory locations each time the device starts, making attacks less reliable. Getting around it requires a flaw that reveals where things are.
**Simple:** Every morning the castle's treasure room moves to a new hallway, so a thief's old map no longer works.

### ASLR (Address Space Layout Randomization)
**Meaning:** Randomizing load addresses of binaries, libraries, and heap to hinder exploitation. iOS applies ASLR plus code-signing to user processes.
**Usage:** "ASLR means the crash offset changes every launch: use slide values."
**Related:** KASLR, PIE, Slide, Exploit
**Plain:** Programs, their libraries and their working memory are placed at random memory locations each launch, making attacks harder. On iOS, this works together with code signing for every app.
**Simple:** Each time you open a game, its pieces land on different shelves, so nobody can guess where the score is stored.

### PIE (Position Independent Executable)
**Meaning:** Binaries built to load at randomized base addresses. PIE is mandatory for iOS executables.
**Usage:** "Check that the binary is PIE before measuring ROP gadgets."
**Related:** ASLR, Slide, Mach-O, otool
**Plain:** A program built so it can run no matter where in memory it is placed, which lets the system load it at a random location. All iOS apps must be built this way.
**Simple:** Directions written as "two doors past the kitchen" instead of "house number 12" still work wherever the house is moved.

### Mach-O
**Meaning:** The binary format for iOS/macOS executables, libraries, and object files. Mach-O headers describe segments, load commands, and symbols.
**Usage:** "Inspect the Mach-O load commands with otool -l to find linked frameworks."
**Related:** ELF, PE, Dyld, otool
**Plain:** The file format Apple uses for programs, libraries and partly built code on iPhone and Mac. Its header lists the file's sections, loading instructions and named functions.
**Simple:** Like a book's table of contents telling the reader which chapters exist and which other books are needed before starting.

### Dyld (Dynamic Linker)
**Meaning:** The runtime loader mapping Mach-O images, resolving symbols, and running initializers. Dyld also enforces signature checks on load.
**Usage:** "A missing @rpath makes dyld fail to find the framework."
**Related:** Mach-O, Library Validation, DYLD_INSERT_LIBRARIES, Image Loader
**Plain:** The part of iOS and macOS that loads a program's files into memory when it starts, connects it to the libraries it uses and runs their setup. It also checks signatures as it loads.
**Simple:** When you open an app, a helper fetches every tool the app needs, plugs them in, and checks their seals first.

### DYLD_INSERT_LIBRARIES
**Meaning:** The environment variable forcing dyld to preload a library into a process. It is the classic injection vector disabled by hardened runtime and SIP.
**Usage:** "Inject the tweak library with DYLD_INSERT_LIBRARIES on the jailbroken device."
**Related:** Dyld, Injection, Frida Gadget, SIP
**Plain:** A setting that tells the program loader to load an extra library into a program before it starts. It is the classic way to inject code, and Apple's protections turn it off for protected apps.
**Simple:** A note left for the stage crew says "bring this extra prop on before the show," and the crew obeys, unless security confiscates the note.

### SIP (System Integrity Protection)
**Meaning:** macOS protections preventing root from modifying system files and binaries. SIP blocks DYLD injection into protected system apps.
**Usage:** "SIP stopped the injection into Finder; target a user app instead."
**Related:** Gatekeeper, Library Validation, Rootless, Protected Processes
**Plain:** Mac protections that stop even the all-powerful administrator account from changing system files and programs. They also block extra libraries from being loaded into protected built-in apps.
**Simple:** Even the building owner can't repaint the fire exits; those walls are locked by the builder, not the owner.

### get-task-allow
**Meaning:** The entitlement allowing debuggers to attach to a process, present in development builds. Shipping it enables attach attacks; App Store builds must omit it.
**Usage:** "Review flagged get-task-allow in the production entitlements."
**Related:** Entitlements, Debugger Attach, Development Build, Code Signing
**Plain:** A permission in development builds that lets debugging tools attach to and inspect a running app. Release builds must not include it, because it would let others attach too.
**Simple:** A test version keeps a side door open for the mechanic. The version sold to customers must have that door welded shut.

### Developer Mode (iOS 16+)
**Meaning:** The iOS setting required to run development builds and enable debugging tools on device. Developer Mode must be enabled in Settings with a reboot.
**Usage:** "Turn on Developer Mode or Xcode can't launch the build on your phone."
**Related:** Provisioning, Device Debugging, Developer Disk Image, Trust
**Plain:** An iPhone setting, added in iOS 16, that must be on before the phone runs development builds or allows debugging tools. Turning it on in Settings requires a restart.
**Simple:** Your phone won't run the game you just built until you flip a Settings switch and restart it.

### Trust (Developer App Trust)
**Meaning:** The user action trusting an enterprise/developer certificate so its apps run. Untrusted developer apps are blocked at launch.
**Usage:** "Tap Trust in Settings > General > VPN & Device Management first."
**Related:** Enterprise Signing, Developer Certificate, MDM, Profile
**Plain:** The user's step of trusting a company's or developer's certificate in Settings so their apps can open. Apps from an untrusted developer are blocked when launched.
**Simple:** A work app won't open until you go into Settings and tap Trust next to your company's name.

### Enterprise Signing (In-House)
**Meaning:** Apple's program letting organizations distribute internal apps without the App Store, using company certificates. Misuse for public distribution gets certificates revoked.
**Usage:** "Enterprise signing is internal-only; leaking builds gets us revoked."
**Related:** Developer Certificate, Revocation, TestFlight, MDM Distribution
**Plain:** Apple's program that lets organizations give apps to their own staff without the App Store, using a company certificate. Using it to share apps with the public gets the certificate cancelled.
**Simple:** A company hands its own phone app to employees directly. If someone posts it publicly, Apple cancels the company's signing pass.

### Certificate Revocation
**Meaning:** Apple invalidating a certificate or profile, immediately breaking every app signed with it. Revocation is the enforcement lever against abused signing programs.
**Usage:** "Apple revoked the certificate and every sideloaded app stopped launching."
**Related:** Enterprise Signing, Provisioning, Kill Switch, CRL
**Plain:** Apple cancels a certificate or permission file, and every app signed with it stops working right away. This is how Apple punishes abuse of its signing programs.
**Simple:** Overnight, the app maker's pass is cancelled, and every copy of their apps on everyone's phones refuses to open.

### OCSP / Certificate Status Checking
**Meaning:** Protocols (OCSP, CRL) checking whether certificates remain valid. Mobile apps validate server chains; signing certs are checked by the OS.
**Usage:** "The revoked cert failed OCSP stapling validation on connect."
**Related:** TLS, Certificate Chain, Revocation, Soft Fail
**Plain:** Ways to check with the issuer whether a certificate is still valid or has been cancelled. Apps check the certificates of servers they connect to; the operating system checks app-signing certificates.
**Simple:** Before trusting an ID card, the guard phones the office that issued it to ask, "Is this card still good?"

### Managed Device / MDM
**Meaning:** Devices supervised and managed by Mobile Device Management enforcing profiles, restrictions, and app deployment. Managed IDs change trust and capabilities.
**Usage:** "MDM pushes the Wi-Fi and certificates; the user can't remove them."
**Related:** Supervised Device, Configuration Profile, Declarative Management, DEP
**Plain:** Devices supervised by an organization's management system, which pushes settings, restrictions and apps to them. Being managed changes what the device trusts and what it can do.
**Simple:** Your school tablet arrives with Wi-Fi, apps and rules already set up, and you can't remove the school's settings.

### Supervised Device
**Meaning:** An iOS device under organizational supervision enabling stronger management, skip-setup, and app controls. Supervision is set during activation or via Apple Configurator.
**Usage:** "Supervised devices can install restrictions the user cannot delete."
**Related:** MDM, Apple Configurator, DEP, Activation Lock
**Plain:** An iPhone or iPad placed under an organization's supervision, allowing stronger control, skipped setup screens and app restrictions. Supervision is turned on during setup or with Apple's configuration tool.
**Simple:** A store's checkout iPads come ready to use, locked to one app, and the staff can't delete the store's rules.

### Activation Lock
**Meaning:** Find My's anti-theft binding making a device unusable without the owner's Apple ID after erase. Activation Lock deters resale of lost devices.
**Usage:** "Activation Lock still demanded the previous owner's ID after the reset."
**Related:** Find My, iCloud, Erase Protection, FMI
**Plain:** Find My's theft protection that links a device to its owner's Apple account, so after erasing, it can't be used without that account's sign-in. This discourages selling lost or stolen devices.
**Simple:** A stolen phone is wiped, but on restart it asks for the real owner's password and won't go further.

### Glass / Secure Boot Chain (iOS)
**Meaning:** The chain from immutable boot ROM through LLB, iBoot, kernel, verifying signatures each stage. This hardware-rooted chain anchors iOS trust.
**Usage:** "The boot ROM verifies iBoot before anything else runs."
**Related:** Secure Boot, Bootrom, iBoot, Verified Boot
**Plain:** At startup, each stage checks the digital signature of the next, starting from built-in code that can't be changed: boot ROM, low-level loader, iBoot, then the system core. This hardware-based chain anchors iOS trust.
**Simple:** Each runner in a relay checks the next runner's badge before handing over the baton, starting with a runner set in stone.

### iBoot / LLB
**Meaning:** Early boot stages validating subsequent images, with LLB (Low-Level Bootloader) handing off to iBoot. Exploits here yield persistent boot control.
**Usage:** "A DFU-mode iBoot exploit persists across OS reinstalls."
**Related:** Bootrom, Secure Boot, DFU, Exploit
**Plain:** Early startup stages on Apple devices: the Low-Level Bootloader starts first and passes control to iBoot, and each checks the next piece before running it. A flaw at this stage gives lasting control over startup.
**Simple:** The first guard at the gate checks the second guard's badge, and the second checks everyone after.

### DFU Mode (Device Firmware Update)
**Meaning:** A low-level recovery mode bypassing carriers/OS for restore via IPSW, used also for bootrom exploits. DFU is entered with button sequences per model.
**Usage:** "Put the phone in DFU and restore the IPSW to clean the jailbreak."
**Related:** Recovery Mode, IPSW, Restore, Bootrom
**Plain:** A deep recovery mode used to reinstall the phone's whole system from a firmware file, skipping the normal system. It is also used for startup-code exploits and entered with a button sequence that varies by model.
**Simple:** Your phone won't start properly, so you hold a button combination, plug it into a computer, and reinstall everything from scratch.

### IPSW
**Meaning:** Apple's signed firmware package for full device restore, containing components per partition. Restoring an unsigned IPSW is impossible on stock devices.
**Usage:** "Restore the factory IPSW to remove every tweak trace."
**Related:** DFU, Restore, Firmware, Signing Window
**Plain:** Apple's signed firmware file containing everything needed to fully reinstall a device's system. A normal device refuses to install one that Apple has not approved for it.
**Simple:** A complete factory-fresh copy of your phone's system, sealed by Apple, used to wipe and reinstall everything.

### Signing Window (APTicket / SHSH)
**Meaning:** The period Apple signs IPSWs for specific devices, after which downgrades are blocked. SHSH blobs historically allowed offline downgrade verification.
**Usage:** "Once the signing window closed, downgrading to the old IPSW became impossible."
**Related:** IPSW, APTicket, Downgrade Prevention, Nonce
**Plain:** The period when Apple still approves installing a given system version on a device; after it closes, going back to that version is blocked. Saved approval records once made later downgrades possible.
**Simple:** Apple stops approving the old version, so your phone can no longer go back to it, even with the file in hand.

### OTA Update / SEP Firmware
**Meaning:** Over-the-air updates include Secure Enclave firmware signed separately. SEP firmware mismatches can brick biometric authentication.
**Usage:** "The mismatched SEP firmware broke Face ID after the update."
**Related:** Secure Enclave, Firmware Update, Restore, Versioning
**Plain:** Wireless system updates also carry firmware for the Secure Enclave, the separate security chip, signed separately. If that firmware doesn't match, fingerprint or face unlock can stop working.
**Simple:** After an update, the main system and the security chip's software don't match, and Face ID stops recognizing you.

### Jailbreak Detection
**Meaning:** App-side checks for jailbreak artifacts: suspicious paths, URL schemes, fork success, DYLD hints. Detection is an arms race with bypass tweaks.
**Usage:** "The banking app's jailbreak detection found /Applications/Cydia.app."
**Related:** Root Detection, Tweak Bypass, Hooking, Integrity Check
**Plain:** Checks inside an app for signs the phone is jailbroken, like unusual files, extra apps or loosened restrictions. It's a constant back-and-forth, since tweaks exist to hide those signs.
**Simple:** A banking app spots a jailbreak store app on the phone and refuses to open, warning the device may be unsafe.

### App Sandbox (Seatbelt Profile) Bypass
**Meaning:** Exploiting a privileged daemon or entitlement to escape an app container. Sandbox bypasses typically abuse overly broad entitlements.
**Usage:** "The over-privileged helper daemon was the sandbox bypass."
**Related:** Seatbelt, Entitlements, Privileged Helper, Container Escape
**Plain:** Breaking out of an app's walled-off space by misusing a more privileged background service or an overly broad permission. Such breakouts usually take advantage of permissions that grant too much.
**Simple:** A kid stuck in their room asks the house helper, who holds every key, to fetch something from the locked study.

### tracking protection (iOS tracking limits)
**Meaning:** iOS measures that limit tracking across apps and websites: the App Tracking Transparency prompt, an advertising ID of zeros without consent, and hidden IP addresses in Safari and Private Relay. They shape how ads are measured.
**Usage:** "Privacy limits are why attribution moved to SKAdNetwork aggregates."
**Related:** App Tracking Transparency, IDFA, Private Relay, SKAdNetwork
**Plain:** iOS limits on following people across different apps: a pop-up asking permission to track, a blank advertising ID if refused, and hidden internet addresses. These change how ads are measured.
**Simple:** You tap "Ask App Not to Track," and a game can no longer tell advertisers you also use a certain shopping app.

### Private Relay (iCloud+)
**Meaning:** Apple relay service hiding the user's IP and DNS from websites via two-hop relays. Private Relay changes geo-IP assumptions for web backends.
**Usage:** "Private Relay masks the user IP, so don't geo-fence by raw address."
**Related:** VPN Proxy, DNS over HTTPS, IP Masking, iCloud Private Relay
**Plain:** An Apple service that sends web traffic through two separate relays, so websites can't see the user's internet address or which sites they look up. Websites can't rely on that address to guess the user's location.
**Simple:** Your letter passes through two post offices; the first knows who sent it, the second knows where it's going, nobody knows both.

### Lockdown Mode
**Meaning:** Apple's extreme security setting disabling risky attack surface: web JIT, complex content parsing, invitation exploits. Lockdown Mode targets high-value users.
**Usage:** "Enable Lockdown Mode for executives; it kills most remote exploit surface."
**Related:** BlastDoor, WebKit JIT, High-Value Target, Attack Surface Reduction
**Plain:** An optional, very strict Apple security setting that switches off features attackers often abuse, such as some web speed features and complex message content. It is meant for people likely to be targeted.
**Simple:** A journalist turns on a setting that blocks strange attachments and some website features, giving up convenience for a smaller target.

### BlastDoor
**Meaning:** The iOS sandbox service parsing messages and attachments in isolation. BlastDoor confines iMessage parser exploits.
**Usage:** "BlastDoor parses the attachment outside Messages, containing parser bugs."
**Related:** iMessage, Sandbox, Parser Isolation, Lockdown Mode
**Plain:** An iOS service that opens incoming messages and attachments in a sealed-off space. Any flaw triggered while reading them stays trapped there instead of reaching the rest of the phone.
**Simple:** A suspicious package is opened in a blast-proof room first, so if it explodes, the house stays safe.

### Memory Safety (PAC / Pointer Authentication)
**Meaning:** ARM pointer authentication signing pointers with cryptographic keys to block ROP/JOP exploitation. PAC is a core iOS exploitation mitigation.
**Usage:** "PAC-signed pointers make classic ROP chains fail on modern iPhones."
**Related:** ASLR, KASLR, Mitigation, ARM64e
**Plain:** A chip feature that attaches a secret signature to memory addresses, so code that tampers with them is detected before they're used. It is a core iOS defense against attacks that redirect a program.
**Simple:** Every arrow on a signpost carries a wax seal; if someone repaints an arrow, the broken seal gives it away.

### ARM64e
**Meaning:** Apple's ARM variant with pointer authentication and enhanced mitigations on newer chips. ARM64e targets require PAC-aware exploits.
**Usage:** "The exploit works on arm64 but needs rework for arm64e's PAC."
**Related:** PAC, Mitigations, Architecture, Exploit Porting
**Plain:** Apple's version of the ARM chip design used in newer devices, adding signed memory addresses and other protections. Attacks built for older chips must be redone to deal with these signatures.
**Simple:** A newer phone's chip checks seals on its internal directions, so tricks that worked on older phones no longer do.

### Exploit Chain
**Meaning:** A sequence of bugs (remote code execution, sandbox escape, kernel privilege escalation) combining into full compromise. Selling chains is a zero-day market.
**Usage:** "The chain starts in WebKit, escapes the sandbox, then lands in the kernel."
**Related:** Sandbox Escape, Kernel Exploit, Zero-Day, RCE
**Plain:** Several flaws used one after another, such as running code from afar, escaping the app's walls, then gaining full system control, to completely take over a device. Such chains are traded in a market for unknown flaws.
**Simple:** Like a burglar who opens the gate, then the front door, then the safe, using a different trick at each.

### Zero-Day (iOS)
**Meaning:** An undiscovered or unpatched iOS vulnerability, valuable for chains. Apple patches zero-days via rapid security updates.
**Usage:** "That zero-day chain sells for millions because it needs no user interaction."
**Related:** Exploit Chain, Patch, CVE, Rapid Security Response
**Plain:** An iOS flaw that is unknown to Apple or not yet fixed, which makes it valuable for building attack chains. Apple fixes these with fast security updates.
**Simple:** A crack in the castle wall no guard knows about yet, until the builders find it and patch it quickly.

### Rapid Security Response (RSR)
**Meaning:** Apple's fast-patch mechanism delivering targeted security fixes without a full OS update. RSRs patch critical flaws between releases.
**Usage:** "Ship the fix as a Rapid Security Response before the full point release."
**Related:** OTA Update, Patch, Security Update, Versioning
**Plain:** Apple's way of sending urgent security fixes quickly without a full system update. It patches serious flaws between regular releases.
**Simple:** Instead of waiting for next month's big update, your phone gets a tiny fix overnight for one dangerous hole.

### Managed Apple ID / Declarative Device Management
**Meaning:** Organization-managed Apple IDs and declarative policies replacing traditional MDM profiles. Declarative management declares desired state the device enforces.
**Usage:** "Declarative management pushes the software update declaration automatically."
**Related:** MDM, Managed Device, Apple Business Manager, Supervised
**Plain:** Apple accounts owned and controlled by an organization, plus a newer management approach replacing older setting files. The organization describes how each device should be, and the device keeps itself that way.
**Simple:** The school says "every tablet runs the latest system," and each tablet updates itself to match without further instructions.

### App Attest and DeviceCheck
**Meaning:** Apple APIs that let a server verify requests come from a genuine, unmodified instance of the app on a real Apple device, using Secure Enclave keys attested by Apple, and store small per-device flags.
**Usage:** "Gate the bonus endpoint behind App Attest so scripted clients can't farm rewards."
**Related:** Secure Enclave, Play Integrity API, Jailbreak Detection, remote attestation
**Plain:** Apple tools that let a company's server check that a request really comes from its genuine app on a real iPhone, not a fake copy or a script.
**Simple:** A bouncer checking a hologram wristband that only the real festival could have issued.

### ATS (App Transport Security)
**Meaning:** An iOS and macOS policy that requires apps to use HTTPS with modern TLS and strong ciphers for network connections, with exceptions declared per domain in Info.plist.
**Usage:** "The image server is plain HTTP, so ATS blocks it; fix the server rather than adding an exception."
**Related:** HTTPS, TLS (Transport Layer Security), Info.plist, certificate pinning
**Plain:** ATS (App Transport Security) is an Apple rule that makes apps use secure, encrypted internet connections by default, blocking unencrypted ones unless the app explains an exception.
**Simple:** A building that only accepts sealed envelopes, turning away postcards anyone could read.

### Data Protection classes (iOS file protection)
**Meaning:** iOS file encryption levels that tie each file's key to the device lock state, such as complete protection, unavailable while locked, or until first user authentication, chosen per file.
**Usage:** "The background task can't read the database because it uses complete protection and the phone is locked."
**Related:** Keychain Access Control (Accessibility Classes), Secure Enclave, encryption at rest, Sandbox (iOS App Sandbox)
**Plain:** iPhone settings deciding when each saved file can be unlocked: only while the phone is unlocked, or any time after the first unlock.
**Simple:** A safe that only opens while you're in the room, versus one that stays unlocked after you open it once each morning.

### Sign in with Apple
**Meaning:** Apple's federated login using the user's Apple Account, offering private email relay addresses and minimal data sharing; App Store rules generally require offering it or an equivalent privacy-focused option when apps use third-party social logins.
**Usage:** "We offer Google login, so add Sign in with Apple or another privacy-focused option before review."
**Related:** OAuth 2.0, OpenID Connect (OIDC), social login, App Review (Apple)
**Plain:** A login button that lets people sign in with their Apple account, and even hide their real email address from the app.
**Simple:** Using a hotel's front desk as your mailing address so the shop never learns where you live.

### pasteboard leakage (iOS clipboard exposure)
**Meaning:** A privacy risk where sensitive data copied to the shared system pasteboard, such as passwords or codes, can be read by other apps or synced to other devices; mitigations include expiring, local-only items.
**Usage:** "Mark the copied recovery code local-only with an expiry so it doesn't sync via Universal Clipboard."
**Related:** Keychain (iOS), data leakage, Universal Clipboard, Data Protection classes
**Plain:** When private things like passwords are copied, other apps or your other devices might read them from the shared copy-paste memory.
**Simple:** Writing a secret on the office whiteboard to move it between rooms; anyone walking past can read it.

### screen capture detection (iOS screenshot and recording detection)
**Meaning:** Detecting when a screenshot is taken or the screen is being recorded or mirrored on iOS, via system notifications and the isCaptured flag, so apps can hide sensitive content; screenshots can be noticed but not prevented.
**Usage:** "Blur the card number when the screen is captured; we can't block screenshots, only react."
**Related:** Data Protection classes, pasteboard leakage, FLAG_SECURE, screen capture protection (secure surface)
**Plain:** An iPhone app noticing when someone takes a screenshot or records the screen, so it can hide private details like card numbers.
**Simple:** A cashier covering the card machine when they notice someone filming over your shoulder.

### iOS security model
**Meaning:** The layers that protect an iPhone and its apps: a verified boot chain, mandatory code signing, a sandbox around every app, hardware-backed data encryption and App Store review. Developers work inside these limits and declare extra abilities through entitlements and permission prompts.
**Usage:** "You can't just read another app's files, the iOS security model keeps every app in its own sandbox."
**Related:** code signature validation, app sandbox, entitlement, Secure Enclave
**Plain:** The set of protections that keep an iPhone safe. The phone only runs approved software, keeps apps apart and scrambles stored data.
**Simple:** Like a building with a guard at the door, a locked room for each tenant and a safe for valuables. Getting past one doesn't open the others.

### passcode (device passcode)
**Meaning:** The code a user sets to unlock an iPhone, which also feeds into the keys that encrypt protected data. Apps can ask iOS to store secrets that exist only while a passcode is set, and can offer it as a fallback when Face ID or Touch ID fails.
**Usage:** "That keychain item needs a passcode, so saving fails on a test phone that has none."
**Related:** data protection, Keychain, biometric authentication, first unlock (BFU and AFU)
**Plain:** The number or password that unlocks the phone. It also helps scramble your data so others can't read it.
**Simple:** A diary written in code, where your number is part of the key. Someone who takes the book without the number sees only scrambled letters.

### first unlock (BFU and AFU)
**Meaning:** The difference between an iPhone that has not been unlocked since restarting (Before First Unlock) and one that has (After First Unlock). Files and Keychain items are readable in one or both states depending on their protection class, which matters for apps that run in the background.
**Usage:** "The push handler crashes right after a reboot because the token isn't readable before first unlock."
**Related:** data protection, Keychain accessibility, passcode, background execution
**Plain:** After a restart, much of the phone's data stays locked until you type your code once. After that, many things stay usable even while the screen is off.
**Simple:** A shop in the morning: nothing can be sold until the owner opens the safe once. Later the register works even when the owner steps away.

### Lost Mode and Find My
**Meaning:** Find My is Apple's service for locating devices, and Lost Mode remotely locks a missing one, shows a contact message and suspends Apple Pay. Developers meet their effects when a test or second-hand device is still tied to someone's account through Activation Lock.
**Usage:** "That old test iPhone is stuck on Activation Lock, whoever had it never turned off Find My."
**Related:** Activation Lock, Apple Account, passcode, device management
**Plain:** Find My shows where your Apple device is. Lost Mode locks it and puts a message on the screen for whoever finds it.
**Simple:** You leave your phone on a train. From a laptop you lock it and have it display "Please call this number".

### Stolen Device Protection
**Meaning:** An iPhone setting that adds checks when the device is away from familiar places. Some sensitive actions then require Face ID or Touch ID with no passcode fallback, and certain account changes also wait through a security delay.
**Usage:** "QA says the password screen now insists on Face ID, check whether Stolen Device Protection is on."
**Related:** biometric authentication, passcode, Keychain, LocalAuthentication
**Plain:** Extra protection in case a thief has watched you type your code. Away from home, the code alone is no longer enough for important changes.
**Simple:** A bank that lets you change your details with a PIN at your usual branch, but elsewhere wants to see your face and makes you wait.

### iCloud Keychain
**Meaning:** Apple's end-to-end encrypted syncing of passwords, passkeys and other Keychain items across a user's devices. An app can mark its own Keychain item as synchronizable so that a sign-in carries over to the user's other devices.
**Usage:** "Turn on synchronizable for that item and iCloud Keychain brings the login to the user's iPad too."
**Related:** Keychain, passkey, password autofill, end-to-end encryption
**Plain:** Apple's service that saves your passwords and keeps them the same on all your Apple devices, locked so only you can read them.
**Simple:** You save a website password on your iPhone, and later your iPad fills it in without you typing it.

### Advanced Data Protection
**Meaning:** An optional iCloud setting that extends end-to-end encryption to most data, including device backups and photos, so Apple cannot decrypt it. Users must set up a recovery method, and availability differs by region. Mail, contacts and calendars are not covered.
**Usage:** "With Advanced Data Protection on, support can't restore that backup for them, they need their recovery key."
**Related:** end-to-end encryption, iCloud backup, recovery key, CloudKit encrypted fields
**Plain:** A stronger privacy switch for Apple's online storage. Only your own devices can read most of your data, so you must have a way back in if you lose them.
**Simple:** A storage locker where the company keeps no spare key. Nobody else can open it, and losing your own keys is a real problem.

### App Privacy Report
**Meaning:** An iOS settings view that lists when apps used permissions such as location, camera or contacts, and which network domains they contacted. Developers use it to check what their own app and its third-party SDKs actually do.
**Usage:** "Check the App Privacy Report, I think the ad SDK is calling domains we never declared."
**Related:** privacy manifest, App Tracking Transparency, third-party SDK, permission prompt
**Plain:** A list on the iPhone showing which apps looked at things like your location and which internet addresses they talked to.
**Simple:** Like an itemized phone bill for your apps: you see who was contacted and what was opened, and when.

### limited photo access
**Meaning:** A permission choice where the user lets an app see only selected photos and videos instead of the whole library. Apps have to handle this state, show only what was shared and offer a way to change the selection. The system photo picker often avoids needing permission at all.
**Usage:** "The gallery looks empty because they chose limited access. Add a button to pick more photos."
**Related:** photo picker (PHPickerViewController), permission prompt, PhotoKit, data minimization
**Plain:** You can let an app see just a few chosen pictures. All your other photos stay hidden from it.
**Simple:** Instead of handing someone your whole photo album, you pull out three pictures and show only those.

### camera and microphone indicator
**Meaning:** The small dot or icon iOS shows at the top of the screen while an app is using the camera (green) or microphone (orange). Apps cannot hide it, so starting a capture session earlier than needed makes users think they are being recorded.
**Usage:** "Don't start the camera session on app launch, the green dot shows up and people get suspicious."
**Related:** AVCaptureSession, permission prompt, Control Center, App Privacy Report
**Plain:** A colored dot at the top of the screen tells you that an app is using your camera or microphone right now.
**Simple:** Like the red light on a TV studio camera. When it's on, you know you may be seen or heard.

### Hide My Email
**Meaning:** An Apple feature that gives an app or website a random address which forwards to the user's real inbox. With Sign in with Apple, your backend may receive such a relay address, so it must accept it and register its sending domains with Apple to get mail delivered.
**Usage:** "Their account shows a privaterelay address because they used Hide My Email at sign-up."
**Related:** Sign in with Apple, private email relay, account linking, transactional email
**Plain:** Instead of your real email address, an app gets a made-up one. Messages still reach you, and you can switch the address off.
**Simple:** Like a forwarding box number: a shop writes to the box, you receive the letter, and you can close the box anytime.

### app lock with Face ID
**Meaning:** Requiring Face ID, Touch ID or the passcode before an app or a sensitive section opens. An app can build this with the LocalAuthentication framework, and newer iOS versions also let users lock apps themselves. A screen check alone does not encrypt the data behind it.
**Usage:** "Add an optional app lock with Face ID, and ask again when the app returns from the background."
**Related:** LocalAuthentication, biometric authentication, Keychain access control, app switcher privacy screen
**Plain:** The app asks to see your face or fingerprint before showing what's inside, even though the phone is already unlocked.
**Simple:** You hand a friend your unlocked phone to look at a photo, but your banking app still refuses to open for them.

### code signature validation
**Meaning:** iOS checks that every executable, and the memory pages of code as they load, carry a valid signature from a trusted source and have not been changed. This is why apps cannot download and run new native code, and why a broken signature makes an app fail to launch.
**Usage:** "The app dies at launch because we changed a binary after signing, so code signature validation fails."
**Related:** code signing, provisioning profile, entitlement, just-in-time compilation (JIT)
**Plain:** The iPhone checks a digital seal on a program before and while running it. If anything was altered, the program is stopped.
**Simple:** Like a medicine bottle with a tamper seal: if the seal is broken, you don't take what's inside.

### developer disk image
**Meaning:** A package of debugging tools and services that Xcode mounts on an iPhone or iPad so it can run, debug and profile apps there. A mismatch between Xcode and the device's iOS version often shows up as an error that the image cannot be mounted.
**Usage:** "Xcode says it can't mount the developer disk image, update Xcode to match the iOS on that phone."
**Related:** Xcode, Developer Mode, debugserver, device support files
**Plain:** Extra tools that the Mac adds to an iPhone for a while so a developer can test and inspect apps on it.
**Simple:** Like a mechanic plugging a diagnostic kit into a car. It adds abilities for the repair job that drivers never use.

### unc0ver, checkra1n and palera1n
**Meaning:** Well-known jailbreak tools that remove iOS restrictions on particular devices and versions. checkra1n and palera1n build on a boot ROM flaw in older chips, while unc0ver relied on flaws in iOS itself. App developers meet them when testing security checks or analyzing an app.
**Usage:** "Our jailbreak detection passes on stock phones, test it on the old device running palera1n too."
**Related:** jailbreak, checkm8, jailbreak detection, Sileo and Zebra
**Plain:** Programs that remove the limits Apple puts on an iPhone. Each one works only on some models and software versions.
**Simple:** Like different keys cut for different locks: the one that opens an older phone is useless on a newer one.

### Sileo and Zebra
**Meaning:** Package managers for jailbroken iPhones, used to browse repositories and install tweaks and tools with their dependencies. Developers of tweaks publish Debian-style packages that these apps can install.
**Usage:** "Build the tweak as a deb and test that both Sileo and Zebra resolve its dependencies."
**Related:** jailbreak repository (repo), tweak, deb package, APT
**Plain:** These are like unofficial app stores for iPhones whose limits have been removed. They install add-ons that Apple doesn't allow.
**Simple:** Two different shopping apps that can order from the same warehouses. Pick whichever you like, the add-ons come from the same sources.

### TrollStore
**Meaning:** A tool that uses a flaw in how certain iOS versions verify code signatures to install app files permanently, with no seven-day expiry and with extra entitlements. Apple has fixed the flaw in newer versions, so it works only on some devices.
**Usage:** "It runs without re-signing on that phone because they installed it through TrollStore."
**Related:** sideloading, code signature validation, entitlement, jailbreak
**Plain:** An unofficial installer for some older iPhone software. Apps added with it keep working instead of expiring.
**Simple:** Like a forged permanent visitor pass that one particular guard desk accepts. Once the desk improves its checks, new passes stop working.

### App ID limit (free developer account limits)
**Meaning:** Restrictions on signing with a free Apple account: only a small number of new App IDs per week and apps per device, many capabilities unavailable, and profiles that expire after seven days. A paid Apple Developer Program membership lifts most of these.
**Usage:** "I hit the App ID limit, reuse the old bundle identifier or wait until some expire."
**Related:** bundle identifier, provisioning profile, Apple Developer Program, sideloading
**Plain:** With a free account you can only try a few of your own apps on your iPhone, and they stop opening after a week.
**Simple:** Like a free gym trial: a few visits, some rooms closed, and you have to renew the pass very soon.

### jailbreak repository (repo)
**Meaning:** A server that hosts packages and an index of them for jailbroken devices, added by its address in a package manager. Anyone can run one, so packages from unknown repos may be pirated or malicious and run with very high privileges.
**Usage:** "Only add the tweak's official repo, random ones ship cracked copies with who knows what inside."
**Related:** Sileo and Zebra, tweak, deb package, jailbreak
**Plain:** An online collection of add-ons for jailbroken iPhones. You add its address and can then install what it offers.
**Simple:** Like stalls at a flea market: you choose which stall to buy from, and nobody official has checked the goods.

### MobileGestalt
**Meaning:** A private iOS system library that answers questions about the device, such as model identifiers and which hardware features it has. App Store apps should use public APIs instead, and it mostly comes up in system logs, jailbreak tweaks and reverse engineering.
**Usage:** "The console is full of MobileGestalt warnings, but they come from the system and not from our code."
**Related:** private API, UIDevice, device capabilities, system logs
**Plain:** A hidden part of the iPhone's software that keeps facts about the phone, such as which model it is and what it can do.
**Simple:** Like the spec sheet inside a car that the dashboard consults to know whether heated seats are fitted.

### sysdiagnose
**Meaning:** A large archive of logs, crash reports and system state that an Apple device generates on request. Developers attach it to bug reports when a problem involves the system, such as Bluetooth, background tasks or battery behavior. It can contain personal data.
**Usage:** "Reproduce the disconnect, then take a sysdiagnose right away so the Bluetooth logs are still in there."
**Related:** unified logging (os_log), crash report, Feedback Assistant, Console app
**Plain:** A big bundle of records about what the phone has been doing, collected to help find out why something went wrong.
**Simple:** Like a flight recorder you download after a strange incident, so experts can replay what happened just before it.

### spyware (mercenary spyware)
**Meaning:** Software that secretly watches a phone's messages, microphone or location. Mercenary spyware is sold to customers to target chosen people and often relies on unpatched system flaws. Users and developers reduce the risk with quick updates, Lockdown Mode and watching for Apple's threat notifications.
**Usage:** "Their users include journalists, so consider how the app behaves under Lockdown Mode and mercenary spyware threats."
**Related:** zero-click exploit, Lockdown Mode, threat notification, security update
**Plain:** Hidden software that spies on someone's phone. The most advanced kind is expensive and aimed at particular people.
**Simple:** Like a hidden microphone slipped into one person's coat, where ordinary scams are flyers stuffed into every mailbox.

### zero-click exploit
**Meaning:** An attack that takes over a phone without the user tapping anything, typically by sending data that an app or system service processes automatically, such as a message attachment. On mobile it makes automatic parsing of incoming content a risk, answered by updates, isolation and careful input handling.
**Usage:** "Don't render remote attachments automatically with an old parser, that's classic zero-click exploit territory."
**Related:** spyware, Lockdown Mode, memory safety, app sandbox
**Plain:** A break-in that needs no mistake from you. The phone is attacked just by receiving something and reading it on its own.
**Simple:** Like a letter that causes trouble as soon as the mail-opening machine handles it, before anyone has read a word.

### Secure Enclave key (hardware-bound key)
**Meaning:** A private key generated inside Apple's Secure Enclave that cannot be exported. The app asks the enclave to sign or decrypt with it, optionally only after Face ID or Touch ID, so the key cannot be copied to another device.
**Usage:** "Sign the payment challenge with a Secure Enclave key so a copied backup is useless on another phone."
**Related:** Secure Enclave, CryptoKit, Keychain access control, device attestation
**Plain:** A secret digital key that stays locked inside a special chip. The app can ask the chip to use it but can never see or copy it.
**Simple:** Like a notary's seal bolted to the desk: you can bring papers to be stamped, but you can't take the seal home.

### app switcher privacy screen (snapshot blur)
**Meaning:** Covering or blurring sensitive content when an app leaves the active state, because the system takes a screenshot for the app switcher. Banking and health apps swap in a plain cover view on iOS, or restrict the recents thumbnail on Android.
**Usage:** "Account numbers show in the app switcher, add a snapshot blur when the scene resigns active."
**Related:** app lock with Face ID, scene lifecycle, FLAG_SECURE, app switcher (recents screen)
**Plain:** When you flip between apps, each shows a small preview. This hides private details in that preview.
**Simple:** Like turning a bank statement face down on the desk when you step away, so passersby can't read it.

### third-party keyboard risk
**Meaning:** A custom keyboard receives what the user types, and one granted full access can also send it over the network. iOS switches to the system keyboard for secure text fields, and an app can refuse custom keyboards altogether.
**Usage:** "Because of the third-party keyboard risk, make sure the PIN field is set to secure text entry."
**Related:** secure text entry, keyboard extension, full access, data minimization
**Plain:** A keyboard you download could read what you type, including private things. Password boxes normally switch back to the built-in keyboard.
**Simple:** Like dictating your letters to a hired typist: convenient, but that person hears every word.
