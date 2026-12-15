# iOS Security

### Jailbreak
**Meaning:** Exploiting iOS to remove Apple's code-signing and sandbox restrictions, granting root shell access. Jailbreaking breaks the code-signing chain that normally confines apps.
**Usage:** "The analysis device is jailbroken, so instrumentation tools can attach freely."
**Related:** Rootful, Rootless, Bootrom Exploit, Sandbox Escape

### Rootful Jailbreak
**Meaning:** A jailbreak remounting the system volume read-write and installing tweaks into system paths. Rootful jailbreaks modify the sealed system image.
**Usage:** "Old rootful jailbreaks break whenever Apple updates the seal."
**Related:** Rootless, System Volume, Remount, Tweak Injection

### Rootless Jailbreak
**Meaning:** A jailbreak keeping the system volume sealed and installing tweaks under /var/jb. Rootless jailbreaks avoid modifying the signed system snapshot.
**Usage:** "Rootless jailbreaks put everything under /var/jb and survive updates better."
**Related:** Rootful, /var/jb, Tweak Injection, palera1n

### Tweak
**Meaning:** A jailbreak modification hooking iOS framework behavior to alter apps or UI. Tweaks are Objective-C/Swift libraries injected into processes.
**Usage:** "Install the tweak to bypass the splash-screen check on the test device."
**Related:** Substrate, Substitute, Injection, Hooking

### Cydia Substrate
**Meaning:** The classic runtime for tweak injection hooking Objective-C methods via MSHook. Substrate provides CydiaSubstrate.framework for tweak development.
**Usage:** "The tweak uses Substrate's MSHookMessageEx to intercept the login method."
**Related:** Substitute, ElleKit, Hooking, Method Swizzling

### Substitute / ElleKit
**Meaning:** Modern tweak-injection runtimes replacing Substrate on rootless jailbreaks. Substitute and ElleKit hook methods and inject libraries equivalently.
**Usage:** "ElleKit replaced Substrate on this rootless jailbreak."
**Related:** Cydia Substrate, Injection, Rootless, Hooking

### Bootrom Exploit (checkm8)
**Meaning:** A hardware-level iOS bootrom flaw (checkm8) exploited for tethered jailbreaks on A5-A11 devices. Bootrom exploits cannot be patched in software.
**Usage:** "checkm8 devices stay jailbreakable forever because the bug is in hardware."
**Related:** Jailbreak, Tethered Jailbreak, palera1n, DFU Mode

### Tethered / Semi-Tethered Jailbreak
**Meaning:** Jailbreak kinds requiring a computer reboot (tethered) or on-device reactivation (semi-tethered) after each reboot. Untethered jailbreaks persist automatically.
**Usage:** "It's semi-tethered: reboot, open the app, re-jailbreak, then the tweaks load."
**Related:** Bootrom Exploit, Untethered, Reboot, Persistence

### Sideloading (iOS)
**Meaning:** Installing apps outside the App Store via developer certificates, enterprise signing, or alternative stores. Sideloaded apps need short-lived provisioning profiles.
**Usage:** "Sideload the internal build with a development profile on QA devices."
**Related:** Developer Certificate, Provisioning Profile, AltStore, EU Alternative Marketplace

### AltStore / SideStore
**Meaning:** Apps that sideload other apps using a personal developer certificate and periodic re-signing. AltStore refreshes apps before their 7-day profiles expire.
**Usage:** "AltStore re-signs the app every few days so it doesn't expire."
**Related:** Sideloading, Apple ID Signing, JIT, Refresh

### Developer Certificate (Apple Development / Distribution)
**Meaning:** Certificates issued by Apple authorizing development builds or App Store distribution. Certificates are tied to a private key and expire annually.
**Usage:** "Export the distribution certificate carefully: losing the key blocks signing."
**Related:** Code Signing, Provisioning Profile, Keychain, CSR

### CSR (Certificate Signing Request)
**Meaning:** The file containing a public key and identity used to request a certificate from Apple. The private key never leaves the Mac.
**Usage:** "Generate the CSR in Keychain Access and upload it to the portal."
**Related:** Developer Certificate, Private Key, Portal, Keychain Access

### TCC (Transparency, Consent, and Control)
**Meaning:** iOS's privacy permission database gating camera, microphone, photos, location, contacts, and more. TCC prompts are the system permission dialogs users see.
**Usage:** "TCC denied the microphone, so the call screen shows a settings deep link."
**Related:** Permissions, Usage Description, Authorization Status, Privacy

### TCC Database (~/Library/Application Support/com.apple.TCC)
**Meaning:** The SQLite database storing per-app permission grants on macOS and jailbroken iOS. TCC entries record the authorizing audit messages.
**Usage:** "Inspect the TCC database to see which app was granted Accessibility."
**Related:** TCC, Permissions, SQLite, macOS Security

### Permission Prompt (System Authorization Dialog)
**Meaning:** The iOS dialog requesting user consent for a protected resource. Denial records a persistent status the app must detect.
**Usage:** "Handle the denied branch by sending the user to Settings."
**Related:** TCC, Authorization Status, Usage Description, Unsupported APIs

### Usage Description (Privacy - Camera Usage Description)
**Meaning:** The Info.plist string explaining why the app needs a protected resource, shown in the prompt. Missing or generic strings cause review rejection.
**Usage:** "Write a specific camera usage description or review rejects the build."
**Related:** TCC, Info.plist, App Review, Permission Prompt

### Keychain (iOS)
**Meaning:** Apple's encrypted per-device credential store protected by the Secure Enclave and device passcode classes. Keychain items survive app updates but not uninstall (by default).
**Usage:** "Store the refresh token in the Keychain, never UserDefaults."
**Related:** Keychain Access Control, kSecAttrAccessible, SecItem, Secure Enclave

### Keychain Access Control (Accessibility Classes)
**Meaning:** Attributes (kSecAttrAccessible*) controlling when Keychain items are available: always, after first unlock, when device unlocked, ThisDeviceOnly variants. Classes balance availability vs security.
**Usage:** "Use AfterFirstUnlockThisDeviceOnly so tokens stay available in background fetch."
**Related:** Keychain, ThisDeviceOnly, First Unlock, Background Access

### Keychain Access Group (Entitlement)
**Meaning:** The entitlement letting apps from the same team share Keychain items. Access groups scope sharing to apps signed by the same team.
**Usage:** "Add the shared access group so the extension reads the main app's token."
**Related:** Entitlements, App Groups, Team ID, Sharing

### Secure Enclave
**Meaning:** The isolated coprocessor storing cryptographic keys and performing Face ID matching. Keys generated in the Enclave cannot be extracted by iOS.
**Usage:** "The signing key lives in the Secure Enclave; the app only asks it to sign."
**Related:** Keychain, Biometrics, SEP, Hardware Keys

### FairPlay
**Meaning:** Apple's DRM system encrypting App Store binaries and media with per-device keys. FairPlay decryption requires loaded keys on a legitimate device, blocking simple IPA extraction.
**Usage:** "Store IPAs come FairPlay-encrypted; dumping needs a jailbroken device."
**Related:** IPA, DRM, Decryption, App Store Binary

### App Thinning (Slicing)
**Meaning:** Apple's delivery of only the slices an app needs per device: architecture, scale, features. Thinning shrinks downloads and complicates binary analysis.
**Usage:** "The downloaded slice lacks other ABIs, which changes what reverse engineers see."
**Related:** Slicing, On-Demand Resources, Bitcode, Download Size

### Bitcode (deprecated)
**Meaning:** Apple's former intermediate representation recompiled per device by the store. Bitcode was deprecated and removed from modern submissions.
**Usage:** "Bitcode is dead: submit a normal arm64 slice."
**Related:** App Thinning, Compilation, Deprecated, LLVM

### On-Demand Resources (ODR)
**Meaning:** Asset packs downloaded by the OS only when needed, purged under storage pressure. ODR tags prefetch content and release it later.
**Usage:** "Put the tutorial videos in an on-demand tag so the install stays small."
**Related:** App Thinning, Asset Pack, Prefetch, NSBundleResourceRequest

### Code Signing (iOS)
**Meaning:** Cryptographic signing chaining the binary to Apple certificates and entitlements. The kernel verifies signatures on load and refuses tampered code.
**Usage:** "Re-sign the patched binary or the kernel kills it at launch."
**Related:** Provisioning Profile, Entitlements, AMFI, Signature Verification

### AMFI (Apple MobileFileIntegrity)
**Meaning:** The kernel subsystem enforcing code-signing policy, entitlements, and library validation. AMFI rejects unsigned or improperly entitled code.
**Usage:** "AMFI denied the dylib because the library validation entitlement was missing."
**Related:** Code Signing, Library Validation, Hardened Runtime, Policy

### Library Validation
**Meaning:** The requirement that all loaded libraries be signed by Apple or the app's team. Library validation blocks injecting unsigned tweaks into stock apps.
**Usage:** "Disable library validation in dev builds to load the test framework."
**Related:** AMFI, Code Signing, Injection, Entitlement

### Hardened Runtime
**Meaning:** macOS/iOS runtime protections (library validation, restricted APIs, code-signing enforcement) for notarized apps. Hardened runtime is required for notarization.
**Usage:** "The hardened runtime flags the JIT; add the entitlement for debugging."
**Related:** Notarization, Library Validation, Entitlements, JIT

### Notarization (macOS)
**Meaning:** Apple's automated malware scan and stapling of Developer ID-signed macOS apps. Gatekeeper requires notarized binaries to run by default.
**Usage:** "Notarize the DMG so Gatekeeper lets users open it without warnings."
**Related:** Gatekeeper, Developer ID, Stapling, Hardened Runtime

### Gatekeeper
**Meaning:** macOS's mechanism enforcing signed-and-notarized app execution for downloaded software. Gatekeeper blocks unsigned binaries from the internet.
**Usage:** "Gatekeeper quarantined the unsigned build until we notarized it."
**Related:** Notarization, Quarantine, XProtect, Translocation

### Quarantine Attribute (com.apple.quarantine)
**Meaning:** The extended attribute marking files downloaded from the internet. Gatekeeper checks quarantine before first launch.
**Usage:** "Clear the quarantine flag on CI artifacts with xattr -dr."
**Related:** Gatekeeper, xattr, Downloaded File, First Launch

### Sandbox Escape
**Meaning:** A bug or exploit breaking iOS sandbox confinement to access other containers or the system. Sandbox escapes combine with kernel exploits for full jailbreaks.
**Usage:** "The WebKit bug alone gives a sandbox escape; chaining needs a kernel primitive."
**Related:** Sandbox, Exploit Chain, Seatbelt, Kernel Exploit

### Seatbelt (Sandbox Profile)
**Meaning:** The kernel sandbox engine (sandboxd) applying per-process profiles derived from entitlements. Seatbelt profiles are compiled SBPL rules enforced in the kernel.
**Usage:** "Seatbelt denies the file read even though the path exists."
**Related:** Sandbox, SBPL, Entitlements, Profile

### Kernel Exploit
**Meaning:** A vulnerability in the XNU kernel granting arbitrary code execution in kernel space. Kernel exploits complete jailbreak chains.
**Usage:** "Chain the sandbox escape with a kernel exploit for root."
**Related:** Exploit Chain, XNU, KASLR, Proc Root

### KASLR (Kernel Address Space Layout Randomization)
**Meaning:** Randomizing kernel addresses at boot to impede exploit reliability. Bypassing KASLR needs an address leak primitive.
**Usage:** "Without a KASLR leak the exploit only works one boot in fifty."
**Related:** Kernel Exploit, ASLR, Info Leak, Mitigation

### ASLR (Address Space Layout Randomization)
**Meaning:** Randomizing load addresses of binaries, libraries, and heap to hinder exploitation. iOS applies ASLR plus code-signing to user processes.
**Usage:** "ASLR means the crash offset changes every launch: use slide values."
**Related:** KASLR, PIE, Slide, Exploit

### PIE (Position Independent Executable)
**Meaning:** Binaries built to load at randomized base addresses. PIE is mandatory for iOS executables.
**Usage:** "Check that the binary is PIE before measuring ROP gadgets."
**Related:** ASLR, Slide, Mach-O, otool

### Mach-O
**Meaning:** The binary format for iOS/macOS executables, libraries, and object files. Mach-O headers describe segments, load commands, and symbols.
**Usage:** "Inspect the Mach-O load commands with otool -l to find linked frameworks."
**Related:** ELF, PE, Dyld, nm, otool

### Dyld (Dynamic Linker)
**Meaning:** The runtime loader mapping Mach-O images, resolving symbols, and running initializers. Dyld also enforces signature checks on load.
**Usage:** "A missing @rpath makes dyld fail to find the framework."
**Related:** Mach-O, Library Validation, DYLD_INSERT_LIBRARIES, Image Loader

### DYLD_INSERT_LIBRARIES
**Meaning:** The environment variable forcing dyld to preload a library into a process. It is the classic injection vector disabled by hardened runtime and SIP.
**Usage:** "Inject the tweak library with DYLD_INSERT_LIBRARIES on the jailbroken device."
**Related:** Dyld, Injection, Frida Gadget, SIP

### SIP (System Integrity Protection)
**Meaning:** macOS protections preventing root from modifying system files and binaries. SIP blocks DYLD injection into protected system apps.
**Usage:** "SIP stopped the injection into Finder; target a user app instead."
**Related:** Gatekeeper, Library Validation, Rootless, Protected Processes

### Entitlements (Security)
**Meaning:** Signed claims granting an app capabilities the sandbox otherwise denies, enforced by AMFI. Security-relevant entitlements include get-task-allow and application-groups.
**Usage:** "get-task-allow in a release build would let debuggers attach: strip it."
**Related:** get-task-allow, AMFI, Provisioning, Capabilities

### get-task-allow
**Meaning:** The entitlement allowing debuggers to attach to a process, present in development builds. Shipping it enables attach attacks; App Store builds must omit it.
**Usage:** "Review flagged get-task-allow in the production entitlements."
**Related:** Entitlements, Debugger Attach, Development Build, Code Signing

### Developer Mode (iOS 16+)
**Meaning:** The iOS setting required to run development builds and enable debugging tools on device. Developer Mode must be enabled in Settings with a reboot.
**Usage:** "Turn on Developer Mode or Xcode can't launch the build on your phone."
**Related:** Provisioning, Device Debugging, Developer Disk Image, Trust

### Trust (Developer App Trust)
**Meaning:** The user action trusting an enterprise/developer certificate so its apps run. Untrusted developer apps are blocked at launch.
**Usage:** "Tap Trust in Settings > General > VPN & Device Management first."
**Related:** Enterprise Signing, Developer Certificate, MDM, Profile

### Enterprise Signing (In-House)
**Meaning:** Apple's program letting organizations distribute internal apps without the App Store, using company certificates. Misuse for public distribution gets certificates revoked.
**Usage:** "Enterprise signing is internal-only; leaking builds gets us revoked."
**Related:** Developer Certificate, Revocation, TestFlight, MDM Distribution

### Certificate Revocation
**Meaning:** Apple invalidating a certificate or profile, immediately breaking every app signed with it. Revocation is the enforcement lever against abused signing programs.
**Usage:** "Apple revoked the certificate and every sideloaded app stopped launching."
**Related:** Enterprise Signing, Provisioning, Kill Switch, CRL

### OCSP / Certificate Status Checking
**Meaning:** Protocols (OCSP, CRL) checking whether certificates remain valid. Mobile apps validate server chains; signing certs are checked by the OS.
**Usage:** "The revoked cert failed OCSP stapling validation on connect."
**Related:** TLS, Certificate Chain, Revocation, Soft Fail

### Managed Device / MDM
**Meaning:** Devices supervised and managed by Mobile Device Management enforcing profiles, restrictions, and app deployment. Managed IDs change trust and capabilities.
**Usage:** "MDM pushes the Wi-Fi and certificates; the user can't remove them."
**Related:** Supervised Device, Configuration Profile, Declarative Management, DEP

### Supervised Device
**Meaning:** An iOS device under organizational supervision enabling stronger management, skip-setup, and app controls. Supervision is set during activation or via Apple Configurator.
**Usage:** "Supervised devices can install restrictions the user cannot delete."
**Related:** MDM, Apple Configurator, DEP, Activation Lock

### Activation Lock
**Meaning:** Find My's anti-theft binding making a device unusable without the owner's Apple ID after erase. Activation Lock deters resale of lost devices.
**Usage:** "Activation Lock still demanded the previous owner's ID after the reset."
**Related:** Find My, iCloud, Erase Protection, FMI

### Glass / Secure Boot Chain (iOS)
**Meaning:** The chain from immutable boot ROM through LLB, iBoot, kernel, verifying signatures each stage. This hardware-rooted chain anchors iOS trust.
**Usage:** "The boot ROM verifies iBoot before anything else runs."
**Related:** Secure Boot, Bootrom, iBoot, Verified Boot

### iBoot / LLB
**Meaning:** Early boot stages validating subsequent images, with LLB (Low-Level Bootloader) handing off to iBoot. Exploits here yield persistent boot control.
**Usage:** "A DFU-mode iBoot exploit persists across OS reinstalls."
**Related:** Bootrom, Secure Boot, DFU, Exploit

### DFU Mode (Device Firmware Update)
**Meaning:** A low-level recovery mode bypassing carriers/OS for restore via IPSW, used also for bootrom exploits. DFU is entered with button sequences per model.
**Usage:** "Put the phone in DFU and restore the IPSW to clean the jailbreak."
**Related:** Recovery Mode, IPSW, Restore, Bootrom

### IPSW
**Meaning:** Apple's signed firmware package for full device restore, containing components per partition. Restoring an unsigned IPSW is impossible on stock devices.
**Usage:** "Restore the factory IPSW to remove every tweak trace."
**Related:** DFU, Restore, Firmware, Signing Window

### Signing Window (APTicket / SHSH)
**Meaning:** The period Apple signs IPSWs for specific devices, after which downgrades are blocked. SHSH blobs historically allowed offline downgrade verification.
**Usage:** "Once the signing window closed, downgrading to the old IPSW became impossible."
**Related:** IPSW, APTicket, Downgrade Prevention, Nonce

### OTA Update / SEP Firmware
**Meaning:** Over-the-air updates include Secure Enclave firmware signed separately. SEP firmware mismatches can brick biometric authentication.
**Usage:** "The mismatched SEP firmware broke Face ID after the update."
**Related:** Secure Enclave, Firmware Update, Restore, Versioning

### Jailbreak Detection
**Meaning:** App-side checks for jailbreak artifacts: suspicious paths, URL schemes, fork success, DYLD hints. Detection is an arms race with bypass tweaks.
**Usage:** "The banking app's jailbreak detection found /Applications/Cydia.app."
**Related:** Root Detection, Tweak Bypass, Hooking, Integrity Check

### Root Detection (Tweak Bypass)
**Meaning:** Bypasses like Liberty Lite or Shadow hiding jailbreak traces from specific apps. Bypass tweaks hook detection APIs per app.
**Usage:** "Enable the bypass tweak for the banking app only, not globally."
**Related:** Jailbreak Detection, Shadow, Hooking, Arms Race

### Frida Gadget (iOS)
**Meaning:** A Frida server library embedded in an app for instrumentation on non-jailbroken devices. Repacked apps with the gadget accept script injection.
**Usage:** "Re-sign the app with the Frida gadget to trace it without jailbreaking."
**Related:** Frida, Repackaging, Code Signing, Instrumentation

### Objection (iOS)
**Meaning:** A Frida-based REPL toolkit for exploring iOS apps: keychain dumps, heap search, jailbreak detection bypass. Objection rides on Frida sessions.
**Usage:** "Dump the keychain with Objection's ios keychain dump command."
**Related:** Frida, REPL, Keychain Dump, Runtime Exploration

### App Sandbox (Seatbelt Profile) Bypass
**Meaning:** Exploiting a privileged daemon or entitlement to escape an app container. Sandbox bypasses typically abuse overly broad entitlements.
**Usage:** "The over-privileged helper daemon was the sandbox bypass."
**Related:** Seatbelt, Entitlements, Privileged Helper, Container Escape

### Privacy Sandbox / Tracking Protection
**Meaning:** iOS restrictions limiting cross-app tracking: ATT prompts, IDFA zeroing, and Private Relay. These protections shape ad measurement.
**Usage:** "Privacy limits are why attribution moved to SKAdNetwork aggregates."
**Related:** ATT, IDFA, Private Relay, SKAdNetwork

### Private Relay (iCloud+)
**Meaning:** Apple relay service hiding the user's IP and DNS from websites via two-hop relays. Private Relay changes geo-IP assumptions for web backends.
**Usage:** "Private Relay masks the user IP, so don't geo-fence by raw address."
**Related:** VPN Proxy, DNS over HTTPS, IP Masking, iCloud Private Relay

### Lockdown Mode
**Meaning:** Apple's extreme security setting disabling risky attack surface: web JIT, complex content parsing, invitation exploits. Lockdown Mode targets high-value users.
**Usage:** "Enable Lockdown Mode for executives; it kills most remote exploit surface."
**Related:** BlastDoor, WebKit JIT, High-Value Target, Attack Surface Reduction

### BlastDoor
**Meaning:** The iOS sandbox service parsing messages and attachments in isolation. BlastDoor confines iMessage parser exploits.
**Usage:** "BlastDoor parses the attachment outside Messages, containing parser bugs."
**Related:** iMessage, Sandbox, Parser Isolation, Lockdown Mode

### Memory Safety (PAC / Pointer Authentication)
**Meaning:** ARM pointer authentication signing pointers with cryptographic keys to block ROP/JOP exploitation. PAC is a core iOS exploitation mitigation.
**Usage:** "PAC-signed pointers make classic ROP chains fail on modern iPhones."
**Related:** ASLR, KASLR, Mitigation, ARM64e

### ARM64e
**Meaning:** Apple's ARM variant with pointer authentication and enhanced mitigations on newer chips. ARM64e targets require PAC-aware exploits.
**Usage:** "The exploit works on arm64 but needs rework for arm64e's PAC."
**Related:** PAC, Mitigations, Architecture, Exploit Porting

### Exploit Chain
**Meaning:** A sequence of bugs (remote code execution, sandbox escape, kernel privilege escalation) combining into full compromise. Selling chains is a zero-day market.
**Usage:** "The chain starts in WebKit, escapes the sandbox, then lands in the kernel."
**Related:** Sandbox Escape, Kernel Exploit, Zero-Day, RCE

### Zero-Day (iOS)
**Meaning:** An undiscovered or unpatched iOS vulnerability, valuable for chains. Apple patches zero-days via rapid security updates.
**Usage:** "That zero-day chain sells for millions because it needs no user interaction."
**Related:** Exploit Chain, Patch, CVE, Rapid Security Response

### Rapid Security Response (RSR)
**Meaning:** Apple's fast-patch mechanism delivering targeted security fixes without a full OS update. RSRs patch critical flaws between releases.
**Usage:** "Ship the fix as a Rapid Security Response before the full point release."
**Related:** OTA Update, Patch, Security Update, Versioning

### Managed Apple ID / Declarative Device Management
**Meaning:** Organization-managed Apple IDs and declarative policies replacing traditional MDM profiles. Declarative management declares desired state the device enforces.
**Usage:** "Declarative management pushes the software update declaration automatically."
**Related:** MDM, Managed Device, Apple Business Manager, Supervised

