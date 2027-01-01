# Android Security

### Rooting
**Meaning:** Gaining administrative root access on an Android device, bypassing normal restrictions. Rooting typically involves exploiting or patching boot images and installing a privilege manager.
**Usage:** "Rooted test devices catch crashes normal emulators never trigger."
**Related:** Magisk, Bootloader Unlock, su, Verified Boot
**Plain:** Getting full administrator control over an Android phone, going past its normal limits. It usually involves modifying the phone's startup software and adding an app that hands out that control.
**Simple:** A phone owner unlocks the 'master key' for their own phone, letting apps change things the maker normally keeps locked.

### Magisk
**Meaning:** A popular rooting suite patching the boot image and providing a systemless root environment. Magisk modules overlay modifications without altering the system partition directly.
**Usage:** "Hide root from the banking app with a Magisk deny list on the test device."
**Related:** Rooting, Zygisk, Shamiko, Boot Image
**Plain:** A popular rooting toolkit that modifies the phone's startup software and gives administrator control without changing the main system files. Add-on modules layer changes on top instead.
**Simple:** Like placing clear stickers over a car's dashboard: it looks changed, but peel them off and the original is untouched.

### Zygisk
**Meaning:** Magisk's feature injecting code into the app process at Zygisk fork time. Zygisk enables modules to hook apps earlier and hide traces.
**Usage:** "The module loads via Zygisk so it hooks before detection checks run."
**Related:** Magisk, Zygote, Hooking, Detection Evasion
**Plain:** A Magisk feature that adds extra code into each app as Android creates it from Zygote (the process that starts every app). Add-ons can then change apps very early and hide signs of rooting.
**Simple:** A stagehand adds props to every actor just as they leave the dressing room, before the audience sees them.

### Zygote
**Meaning:** The Android process that forks every app process, preloading framework classes. Hooking Zygote affects all subsequently launched apps.
**Usage:** "Zygisk hooks at fork, so the instrumentation is ready before main runs."
**Related:** Zygisk, ART, Process Fork, App Process
**Plain:** The Android process that loads common app code once and then copies itself to start every new app. Tampering with it affects all apps launched afterwards.
**Simple:** A cookie cutter already shaped with the basic dough; each new app is pressed from it, so a change shows up in every cookie.

### su (Superuser Binary)
**Meaning:** The Unix binary allowing a process to execute as root after authorization. The presence of su binaries is a classic root-detection signal.
**Usage:** "The detector found su in PATH and flagged the device as rooted."
**Related:** Rooting, Magisk, Privilege Escalation, SuperSU
**Plain:** A small Unix program that lets another program run with full administrator powers after approval. Finding it on a phone is a classic sign the phone is rooted.
**Simple:** A banking app checks the phone, finds the master-key tool lying around, and warns that the phone has been unlocked.

### Superuser Manager (SuperSU / Magisk App)
**Meaning:** The companion app granting or denying root requests per app. It mediates requests to the su daemon.
**Usage:** "Deny the shell's root request in the superuser manager prompt."
**Related:** su, Magisk, Root Grant, Policy
**Plain:** A helper app on a rooted phone (one where apps can ask for full control) decides, app by app, whether a request for full control is allowed or refused.
**Simple:** An app asks to control your whole phone. A pop-up asks you, and you tap Deny, so it stays a normal app.

### Bootloader Unlocking
**Meaning:** Using the manufacturer's official mechanism to allow flashing custom images, usually by wiping data. Unlocking disables parts of Verified Boot trust.
**Usage:** "Unlocking the bootloader wiped the phone, then we flashed the test build."
**Related:** Fastboot, Verified Boot, OEM Unlock, Flashing
**Plain:** Using the phone maker's official switch to let a phone accept self-made system software. It usually erases the phone's data and turns off part of the startup safety check.
**Simple:** You flip the official switch so your phone accepts homemade software. Everything on it gets wiped, like a fresh phone from the box.

### Fastboot
**Meaning:** A bootloader protocol for writing partitions and issuing commands from a host computer. Fastboot mode is used for unlocking and flashing factory images.
**Usage:** "Flash the patched boot image over fastboot to root the device."
**Related:** Bootloader, ADB, Recovery, Factory Image
**Plain:** A special startup mode where a computer connected by cable can send commands to the phone and write whole sections of its storage, such as reinstalling the factory software.
**Simple:** You plug your phone into a laptop while it sits on a plain startup screen, and the laptop copies fresh factory software onto it.

### Verified Boot (AVB)
**Meaning:** Android Verified Boot cryptographically verifying each boot stage and partition before execution. AVB chains signatures from the bootloader to the system.
**Usage:** "Verified Boot refuses to boot the tampered system partition."
**Related:** Bootloader, dm-verity, Rollback Protection, vbmeta
**Plain:** Android checks a digital signature on each piece of startup software before running it, with each step vouching for the next, from the first loader up to the main system.
**Simple:** Someone swaps a file in the phone's system. At power-on, the phone spots the change and refuses to start that part.

### dm-verity
**Meaning:** A kernel feature verifying blocks of the system partition against a hash tree on read. dm-verity detects on-device tampering with system files.
**Usage:** "Modifying system files trips dm-verity and puts the device in orange state."
**Related:** Verified Boot, AVB, Hash Tree, Tamper Detection
**Plain:** A part of the phone's core software that checks each chunk of system files against stored fingerprints whenever they are read, so changes made on the phone get noticed.
**Simple:** You secretly edit a system file. The next time the phone reads it, the stored fingerprint doesn't match and a warning appears.

### vbmeta Partition
**Meaning:** The partition holding verification metadata and public keys for verified boot chains. vbmeta links the bootloader's trust to each partition.
**Usage:** "A custom vbmeta with relaxed flags lets the patched image boot."
**Related:** AVB, dm-verity, Bootloader State, Signature Chain
**Plain:** A small storage section holding the checking details and public keys used during secure startup. It connects the startup loader's trust to each other section of the phone's storage.
**Simple:** Like a guest list at the door: the phone checks each startup piece against this list before letting it run.

### Bootloader State (device state)
**Meaning:** The verification state reported as green, yellow, orange, or red, reflecting lock and verification status. Apps read it via Play Integrity and Keystore attestations.
**Usage:** "Orange state means unlocked bootloader: the integrity verdict will fail."
**Related:** Verified Boot, Key Attestation, Play Integrity, Lock State
**Plain:** A color the phone reports (green, yellow, orange or red) showing whether its startup software is locked and passed its checks. Apps can read this through Google's checking services.
**Simple:** A phone with an unlocked startup shows an orange warning at power-on, and a banking app later refuses to work on it.

### Keystore (Android Keystore)
**Meaning:** The system service storing cryptographic keys in secure storage, often hardware-backed. Keys can be non-exportable and gated by biometric unlock.
**Usage:** "Generate the signing key in the Keystore so it never leaves the device."
**Related:** Key Attestation, StrongBox, Cipher, BiometricPrompt
**Plain:** An Android service that stores secret keys (codes used to lock and sign data) in protected storage, often special hardware. Keys can be made impossible to copy out and usable only after a fingerprint.
**Simple:** Your phone keeps a secret stamp in a locked drawer. Apps can ask it to stamp things, but nobody can take the stamp out.

### Key Attestation (KeyMint Attestation)
**Meaning:** A certificate chain proving a key's origin, properties, hardware backing, and device state. Servers verify attestation to trust device-held keys.
**Usage:** "Verify the key attestation chain before issuing the account token."
**Related:** Keystore, Verified Boot, Certificate Chain, Root of Trust
**Plain:** A chain of certificates (signed digital statements) proving where a key was made, its properties, whether hardware protects it, and the phone's state. Servers check this before trusting the key.
**Simple:** A shop accepts your phone's signature only after seeing a signed note from the phone maker saying the key lives in protected hardware.

### StrongBox
**Meaning:** A dedicated secure element isolated from the main processor for key storage. StrongBox keys resist even a compromised main OS.
**Usage:** "StrongBox-backed keys survive a rooted OS; the TEE alone does not."
**Related:** TEE, Titan M, Secure Element, Keystore
**Plain:** A separate security chip, kept apart from the main processor, that stores secret keys. Keys inside stay protected even if the phone's main software is taken over.
**Simple:** Thieves break into the house, but the valuables sit in a separate bolted safe they can't open.

### TEE (Trusted Execution Environment)
**Meaning:** An isolated execution environment inside the processor for secrets and biometric matching. Android's TEE backs hardware keystore operations.
**Usage:** "The fingerprint match happens in the TEE, never in Android itself."
**Related:** StrongBox, TrustZone, Biometric, Keystore
**Plain:** A walled-off area inside the phone's processor that handles secrets and fingerprint matching apart from normal apps. Android's hardware key storage relies on it.
**Simple:** You touch the fingerprint sensor. The match happens in a sealed back room, and the main phone only hears "yes" or "no".

### SafetyNet (deprecated)
**Meaning:** Google's former device-integrity API returning attestations about device and app integrity. SafetyNet was replaced by the Play Integrity API.
**Usage:** "Migrate off SafetyNet: Play Integrity is the supported verdict now."
**Related:** Play Integrity, Attestation, Integrity Verdict
**Plain:** Google's older service that told apps whether the phone and app looked genuine and untampered. It has been replaced by the Play Integrity API.
**Simple:** An app used to ask an old helper, "Is this phone safe?" That helper retired, and a newer one now answers instead.

### Play Integrity API
**Meaning:** Google Play's service returning integrity verdicts about the device, app, and request. Developers verify verdicts server-side to fight abuse and tampering.
**Usage:** "Reject logins when Play Integrity says the app signature doesn't match."
**Related:** SafetyNet, App Integrity, Device Integrity, Server Verification
**Plain:** A Google Play service that gives an app's server a verdict on whether the phone, the app and the request look genuine. Developers check that verdict on their own server to block cheating and tampering.
**Simple:** A game's server asks Google whether a player's app is the real store copy. Told no, it refuses the login.

### App Integrity Verdict
**Meaning:** The Play Integrity judgment that the app binary and signing certificate match the Play listing. It detects repackaged or sideloaded clones.
**Usage:** "The clone passes the app-integrity verdict only if we signed it too."
**Related:** Play Integrity, Signature Scheme, Repackaging, License Check
**Plain:** The part of Play Integrity's answer that says whether the installed app and its signing certificate match the version listed in Google Play. It catches altered copies installed from elsewhere.
**Simple:** Someone shares a modified copy of a game. When it connects, the check says "not the store version," and the server turns it away.

### Device Integrity Verdict
**Meaning:** The Play Integrity judgment that the device is a genuine, recent Android environment. Rooted or emulated devices commonly fail it.
**Usage:** "The emulator fails device integrity, so QA uses real hardware for that flow."
**Related:** Play Integrity, Emulator, Root Detection, MEETS_DEVICE_INTEGRITY
**Plain:** Judgment from Play Integrity on whether the phone is a genuine, recent Android device. Rooted phones (opened up for full control) and simulated phones on a computer often fail.
**Simple:** A payment app works on your normal phone but refuses to run on a pretend phone inside a laptop window.

### Signature Schemes v1 (JAR Signing)
**Meaning:** The original APK scheme signing entries with JAR signatures in META-INF. v1 alone is vulnerable to Janus-style attacks and is insufficient for modern targets.
**Usage:** "v1-only signing leaves the APK open to Janus; enable v2 and later."
**Related:** v2 Scheme, APK Signature Scheme, apksigner, Janus
**Plain:** The original way of signing Android app files: each file inside the app package is signed separately. Alone, it leaves gaps attackers can use, so newer apps need newer schemes too.
**Simple:** Each page in a folder gets its own stamp, but nobody stamps the folder, so someone slips in an extra page unnoticed.

### Signature Scheme v2
**Meaning:** Whole-file signing covering the entire APK except the signing block. v2 prevents tampering with any byte and enables faster install verification.
**Usage:** "v2 signs everything, so flipping one byte invalidates the install."
**Related:** v3 Scheme, Signing Block, apksigner, Installer Verification
**Plain:** A signing method that covers the whole app file at once, except the signature block itself. Changing any single byte breaks the signature, and the phone can check it faster during install.
**Simple:** One seal goes across an entire sealed envelope. Change a single letter inside and the seal visibly breaks.

### Signature Scheme v3
**Meaning:** Signing with key rotation support, allowing signing-key changes while preserving lineage. v3 supports proofs of rotation verified at install.
**Usage:** "Rotate the upload key with v3 lineage proofs so installs keep trusting us."
**Related:** v2 Scheme, Key Rotation, Signing Block, Proof of Rotation
**Plain:** A signing method that lets a developer switch to a new signing key while proving the new key follows the old one. Phones check that proof during install.
**Simple:** A shop changes its stamp but shows a letter, signed with the old stamp, introducing the new one, so customers keep trusting it.

### Signature Scheme v4
**Meaning:** Incremental-install signing storing hashes for streamed installs over-the-air. v4 lets Android install updates without downloading the full APK first.
**Usage:** "v4 signatures let Play stream-install the update incrementally."
**Related:** v3 Scheme, Incremental Install, apksigner, APK
**Plain:** A signing method that stores fingerprints of each piece of an app so Android can start installing an update while it is still downloading, without waiting for the whole file.
**Simple:** A game update starts installing as soon as the first pieces arrive, each piece checked against its fingerprint as it lands.

### apksigner
**Meaning:** The SDK command-line tool signing and verifying APKs and inspecting certificate lineage. apksigner enforces scheme and key policies at build time.
**Usage:** "Run apksigner verify --verbose to confirm v2 and v3 are present."
**Related:** Signature Schemes, Keystore, Gradle Signing, jarsigner
**Plain:** A command-line tool from Android's developer kit that signs app files, checks their signatures, and shows the history of signing keys used.
**Simple:** Before shipping, you run a checker on your app file and it confirms every required seal is present and valid.

### App Signing by Google Play
**Meaning:** Google holds the final app signing key while the developer holds an upload key. Play re-signs apps, enabling key recovery and rotation.
**Usage:** "We lost the upload key, but Play App Signing means users aren't stranded."
**Related:** Upload Key, Signing Key, Play Console, Key Rotation
**Plain:** Google keeps the app's final signing key while the developer keeps a separate upload key. Google Play signs the app again before shipping, so a lost upload key can be replaced.
**Simple:** You lose your key to the mailbox, but the post office holds the master key, so your letters keep getting delivered.

### Upload Key
**Meaning:** The developer-held key used to sign bundles uploaded to Play Console. Play verifies it, then re-signs with the app signing key.
**Usage:** "Enroll for key reset before rotating the upload key in CI."
**Related:** App Signing, Play Console, Keystore, Signing Report
**Plain:** The key a developer uses to sign app bundles sent to the Play Console. Google checks it, then signs the app again with the official app signing key.
**Simple:** You sign the package you drop off. The shop checks your signature, then puts its own official seal on before selling it.

### Repackaging
**Meaning:** Taking an APK, modifying it, and re-signing it with a different key to distribute a clone. Repackaging is a common piracy and malware vector.
**Usage:** "The clone is our APK repackaged with an ad library injected."
**Related:** Signature Schemes, App Integrity, Reverse Engineering, Piracy
**Plain:** Taking someone's app file, changing it, and signing it again with a different key to hand out a copy. This is a common way to spread pirated apps and malware.
**Simple:** Someone takes a popular game, slips in extra ads, and posts the altered copy online under the same name.

### Janus Vulnerability (CVE-2017-13156)
**Meaning:** A flaw letting a DEX file be prepended to a v1-signed APK while keeping its valid signature. Janus showed why v2 whole-file signing matters.
**Usage:** "Targeting v1 only would leave us exposed to a Janus-style injection."
**Related:** v1 Scheme, v2 Scheme, Signature Bypass, Dex Injection
**Plain:** A flaw where extra code could be stuck onto the front of an app signed only the old way, and the signature still looked valid. It showed why whole-file signing matters.
**Simple:** A sealed letter's stamp only covered certain pages, so someone glued an extra sheet in front and the stamp still looked fine.

### SSL Pinning (Certificate Pinning)
**Meaning:** Hard-coding expected server certificates or public keys so the app rejects other credentials. Pinning defeats proxies with custom CAs but can break on rotation.
**Usage:** "Pin the backup key too, or a certificate rotation bricks the app."
**Related:** Certificate Transparency, Network Security Config, TrustManager, MITM
**Plain:** An app stores the exact server certificate or key it expects and rejects any other, even ones the phone trusts. This blocks snooping middlemen but can break when the server's certificate changes.
**Simple:** Your app only opens doors for one specific face. A look-alike with a valid badge still gets turned away.

### Certificate Transparency (CT)
**Meaning:** Public append-only logs of certificates issued for domains, letting owners detect mis-issuance. Mobile apps can enforce CT for their API hosts.
**Usage:** "Enforce certificate transparency so a rogue cert for our API gets caught."
**Related:** SSL Pinning, TLS, Public Log, Mis-issuance
**Plain:** Public logs that can only be added to, recording every certificate issued for each website name. Site owners watch them to spot certificates issued wrongly, and apps can require their server's certificates appear there.
**Simple:** Every key cut for your house gets written in a public notebook, so you'd notice a key someone made without asking.

### Network Security Config
**Meaning:** The Android XML config controlling cleartext traffic, custom trust anchors, and pinning per domain. It replaced programmatic TrustManager hacks for most cases.
**Usage:** "Disable cleartext globally in network_security_config, allow only localhost."
**Related:** SSL Pinning, Cleartext, Trust Anchor, Manifest
**Plain:** An Android settings file that controls, per web address, whether unencrypted traffic is allowed, which certificate issuers to trust, and which certificates to pin. It replaced fragile custom code.
**Simple:** One settings page says: talk to the shop's server only over a locked line, but chatting openly with your own laptop is fine.

### Cleartext Traffic
**Meaning:** Unencrypted HTTP traffic Android blocks by default for apps targeting API 28+. Cleartext exceptions are needed for local development only.
**Usage:** "Cleartext is blocked in production; point dev builds at the HTTPS tunnel."
**Related:** Network Security Config, TLS, Mixed Content, Localhost Exception
**Plain:** Network traffic sent without encryption, readable by anyone along the way. Android blocks it by default for newer apps; exceptions are meant only for local development.
**Simple:** Sending a postcard instead of a sealed letter: every mail carrier who handles it can read your message.

### MITM (Man-in-the-Middle) Attack
**Meaning:** An attacker intercepting communication between app and server, often with a rogue certificate authority. Pinning and CT are defenses.
**Usage:** "The coffee-shop MITM only works because the user installed a custom CA."
**Related:** SSL Pinning, Proxy, Certificate Transparency, TLS Interception
**Plain:** An attacker secretly sits between an app and its server, reading or changing messages, often by getting the phone to trust a fake certificate issuer. Pinning and public certificate logs help defend.
**Simple:** You pass notes to a friend, but a classmate in between reads each one, sometimes rewriting it, before passing it on.

### Keychain (Android Credential Storage)
**Meaning:** Android's system credential store accessed via KeyChain API for user-installed certificates. Distinct from the Keystore used for app keys.
**Usage:** "Install the corporate CA through the Keychain picker for managed devices."
**Related:** Keystore, Certificate, MDM, Trust Anchor
**Plain:** Android's system store for certificates the user installs, reached through the KeyChain API. It is separate from the Keystore, which holds an app's own secret keys.
**Simple:** Your work gives you a badge to install. It goes into the phone's shared badge drawer, not an app's private locker.

### EncryptedFile / EncryptedSharedPreferences
**Meaning:** Jetpack Security classes encrypting files and preferences with Keystore-backed master keys. They are conveniences, not a replacement for server-side secrets hygiene.
**Usage:** "Move the cached PII into EncryptedFile with a Keystore master key."
**Related:** Jetpack Security, Keystore, Master Key, SharedPreferences
**Plain:** Ready-made Android classes that encrypt files and saved settings using a master key kept in the Keystore. They help, but don't replace keeping real secrets off the phone.
**Simple:** Your app saves a note, and it's automatically scrambled before landing in storage, readable only with a key the phone keeps locked away.

### Jetpack Security
**Meaning:** An AndroidX library with EncryptedFile, EncryptedSharedPreferences and master key handling on top of the Android Keystore. Google has deprecated it, so new apps use the Keystore directly or a library such as Tink, often together with DataStore.
**Usage:** "Jetpack Security is deprecated, so roll encryption on the Keystore directly."
**Related:** EncryptedFile, Keystore, Master Key, Deprecated API
**Plain:** An Android library that offered encrypted files and settings with safe defaults. It is no longer developed, so new apps need another way.
**Simple:** A ready-made lockbox whose maker stopped producing it: yours still locks, but buy another brand next time.

### BiometricPrompt
**Meaning:** The system biometric authentication dialog for fingerprint or face unlock. Apps bind key use to successful biometric authentication.
**Usage:** "Gate the Keystore key behind BiometricPrompt so signing needs the user."
**Related:** Biometric, Keystore, setUserAuthenticationRequired, CryptoObject
**Plain:** The standard Android pop-up asking for a fingerprint or face scan. Apps can make a secret key usable only after this scan succeeds.
**Simple:** You tap Pay, a fingerprint pop-up appears, and only after your finger matches does the payment go through.

### CryptoObject
**Meaning:** The cryptographic operation object passed to BiometricPrompt tying authentication to a cipher or signature. The crypto object prevents auth-token reuse attacks.
**Usage:** "Pass the Cipher as a CryptoObject so the prompt authorizes that exact operation."
**Related:** BiometricPrompt, Cipher, Authentication Token, Keystore
**Plain:** An object passed to the fingerprint pop-up that ties a successful scan to one specific encryption or signing action, so the approval can't be reused for something else.
**Simple:** Your fingerprint unlocks one specific payment, not a general pass, so nobody can reuse that approval for another purchase.

### Custom ROM
**Meaning:** A third-party Android build replacing the stock system image, such as LineageOS. Custom ROMs typically break device integrity verdicts.
**Usage:** "The custom ROM fails Play Integrity, so banking features stay disabled."
**Related:** Rooting, Verified Boot, Unlock Bootloader, GApps
**Plain:** A replacement Android system built by a third party, such as LineageOS, installed instead of the phone maker's own. Such phones usually fail Google's device integrity check.
**Simple:** You install a fan-made version of Android on an old phone. It runs fine, but your banking app refuses to open.

### Side-loading (Sideloading)
**Meaning:** Installing an APK directly rather than through an app store. Android requires enabling unknown-sources installation per installer app.
**Usage:** "Sideload the internal build via ADB instead of fighting store review."
**Related:** APK, Unknown Sources, Installer Verification, ADB Install
**Plain:** Installing an app file directly instead of from an app store. Android makes you allow unknown sources separately for each app that does the installing.
**Simple:** A friend sends you a game file. You allow your file browser to install apps, then tap it to install without the store.

### Installer Verification
**Meaning:** Android 14+ checks that the app claiming to install an update is the original installer. It blocks sideloaded clones from updating over store apps.
**Usage:** "Installer verification stopped the sideloaded clone from updating our app."
**Related:** Repackaging, Signature Schemes, Session Installer, PackageManager
**Plain:** Newer Android checks that an app trying to install an update is the same one that originally installed the app. This stops copies from elsewhere replacing store-installed apps.
**Simple:** A stranger brings a "replacement" for your store-bought game. The phone notices a different installer and refuses to swap it.

### PackageManager
**Meaning:** The system service querying and managing installed packages, components, and permissions. Apps use it to check features and resolve intents.
**Usage:** "Query PackageManager for the telephony feature before showing call UI."
**Related:** Intent Resolution, Permissions, Features, getPackageInfo
**Plain:** The Android system service apps use to look up installed apps, their parts and permissions. Apps also use it to check for device features and find apps that can handle a request.
**Simple:** Before showing a Call button, your app asks the phone, "Can you make calls?" A tablet says no, so the button stays hidden.

### Permission Revocation / Auto-Reset
**Meaning:** Android automatically revoking unused apps' runtime permissions after hibernation. Auto-reset reduces stale permission grants.
**Usage:** "Auto-reset took the microphone permission; re-ask with context on next use."
**Related:** Runtime Permission, Hibernation, Permission Denial, App Standby
**Plain:** Android automatically removes permissions from apps you haven't used for a long time. This keeps old, forgotten apps from holding access they no longer need.
**Simple:** An app you haven't opened in months quietly loses microphone access. When you open it again, it has to ask first.

### App Standby Bucket
**Meaning:** Android's per-app usage bucket (active, working set, frequent, rare) governing jobs, alarms, and network access. Rare apps get heavily restricted.
**Usage:** "Our sync fell into the rare bucket, so WorkManager deferred it for days."
**Related:** JobScheduler, Doze, Battery Optimization, WorkManager
**Plain:** Android sorts each app into a group (active, working set, frequent or rare) based on how much you use it. The group limits background tasks, alarms and internet use; rare apps get the tightest limits.
**Simple:** An app you rarely open waits days for its background update, while your daily messaging app refreshes right away.

### Doze
**Meaning:** Android's deep-sleep power mode deferring network, alarms, and jobs when the device is idle. Apps must handle deferred work gracefully.
**Usage:** "Doze delays the alarm; use exact alarms only for user-visible timing."
**Related:** App Standby, Exact Alarm, Battery Saver, JobScheduler
**Plain:** A deep-sleep mode Android enters when the phone sits idle, pushing back internet use, alarms and background tasks. Apps must cope with their work happening later.
**Simple:** Your phone sits on the nightstand all night. A news app's update waits until you pick the phone up in the morning.

### Exact Alarm Permission
**Meaning:** The permission required to schedule alarms that fire at precise times, restricted since Android 12. Exact alarms need declaration and user grant.
**Usage:** "Request the exact-alarm permission with a visible alarm-clock purpose."
**Related:** AlarmManager, Doze, SCHEDULE_EXACT_ALARM, USE_EXACT_ALARM
**Plain:** The permission an app needs to set alarms that go off at an exact time, restricted since Android 12. Apps must declare it and the user must allow it.
**Simple:** An alarm clock app asks your permission to ring at exactly 6:30, instead of whenever the phone finds convenient.

### Overlay Permission (Display Over Other Apps)
**Meaning:** The special permission letting an app draw windows over other apps, requiring explicit Settings grant. Overlays are a tapjacking risk.
**Usage:** "The overlay permission needs its own Settings screen; users distrust it."
**Related:** SYSTEM_ALERT_WINDOW, Tapjacking, Special Permission, WindowManager
**Plain:** A special permission letting an app draw windows on top of other apps, granted only on its own Settings screen. Attackers can misuse these on-top windows to trick taps.
**Simple:** A chat app floats a little bubble over your game. It could only do that after you allowed it in Settings.

### Tapjacking
**Meaning:** Tricking the user into tapping attack-controlled UI hidden under or over legitimate UI. Filters and obscured-touch protections mitigate it.
**Usage:** "Set filterTouchesWhenObscured so the tapjacked tap can't click through."
**Related:** Overlay Permission, UI redress, Touch Filtering, WebView
**Plain:** Tricking someone into tapping something they can't see, by placing a fake layer over or under a real button. Android can ignore taps when another window covers the screen.
**Simple:** You tap "Play video" on a see-through layer, but the tap really lands on a hidden "Allow access" button underneath.

### Accessibility Service Abuse
**Meaning:** Malicious use of accessibility APIs to read screens and perform actions for credential theft. Accessibility services hold near-total UI control.
**Usage:** "Play policy bans accessibility abuse for password capture; use the API legitimately only."
**Related:** AccessibilityNodeInfo, Overlay, Malware, Policy Violation
**Plain:** Malicious apps misusing accessibility features, which exist to help disabled users, to read the screen and tap things in order to steal passwords. These features can control nearly everything on screen.
**Simple:** An app asking to "help you read the screen" instead watches you type your bank password and sends it away.

### Google Play Protect
**Meaning:** Google's built-in malware scanning service rating and blocking harmful apps. Play Protect checks apps at install and periodically on device.
**Usage:** "Play Protect flagged the sideloaded build before it finished installing."
**Related:** Malware Scan, Verified App, Sideloading, App Defense
**Plain:** Google's built-in malware scanner on Android. It checks apps when they're installed and again from time to time, warning about or blocking harmful ones.
**Simple:** You install a game from a website, and a warning pops up: this app looks harmful, blocked.

### Safety Check / Device Attestation (general)
**Meaning:** Generic server-side corroboration that a request came from a genuine app on a genuine device. It combines integrity verdicts, signatures, and risk signals.
**Usage:** "Our login requires device attestation plus a fresh signature check."
**Related:** Play Integrity, Key Attestation, Signature Schemes, Risk Signal
**Plain:** A server confirming that a request truly came from the genuine app on a genuine device, by combining integrity verdicts, signatures and other warning signs.
**Simple:** Before letting you log in, a bank's server checks a note from the phone, a fresh signature, and whether anything looks off.

### SELinux Enforcing Mode
**Meaning:** The SELinux mode actively denying policy violations, versus permissive mode only logging them. Production devices run enforcing.
**Usage:** "The permissive emulator hid the SELinux denial that production enforces."
**Related:** SELinux, Sandbox, Policy Violation, Enforcing
**Plain:** The setting where Android's security rules actively block forbidden actions, rather than only writing them to a log. Real phones run this way.
**Simple:** A guard who actually stops people at the door, rather than just writing names in a notebook and letting everyone through.

### Freeform / Multi-Window Security
**Meaning:** Restrictions on multi-window access: apps cannot read other windows but overlays matter. Split-screen changes permission and focus behavior.
**Usage:** "In split-screen the permission dialog still appears in our window only."
**Related:** Multi-Window, Overlay Permission, Focus, Activity Embedding
**Plain:** Rules for split-screen and floating windows: apps can't read each other's windows, but windows drawn on top still matter. Split-screen also changes which app has focus and where permission requests show up.
**Simple:** A map and a chat app share the screen. The chat app can't peek at the map, and its permission question appears only in its half.

### Credential Provider (Passkeys)
**Meaning:** Android's credential manager integrating passkey providers for passwordless sign-in. Apps offer passkeys through the Credential Manager API.
**Usage:** "Offer passkey sign-in via Credential Manager alongside the password fallback."
**Related:** Passkey, WebAuthn, BiometricPrompt, FIDO2
**Plain:** Android's Credential Manager connects password-free sign-in keys, called passkeys, from different providers. Apps use it to offer passkey sign-in.
**Simple:** You tap Sign in and your phone offers a saved passkey. You touch the fingerprint sensor and you're in, no password typed.

### allowBackup (Android backup rules)
**Meaning:** An AndroidManifest attribute that controls whether the system backs up app data to the cloud and allows device-to-device transfer. Backup rules files can exclude sensitive data such as tokens or keys tied to the device.
**Usage:** "Exclude the encrypted prefs in the backup rules; the restored ciphertext is useless without the device key."
**Related:** AndroidManifest.xml (Manifest), Keystore (Android Keystore), EncryptedFile / EncryptedSharedPreferences, insecure data storage (mobile)
**Plain:** A setting that decides whether Android copies an app's saved data to the cloud or a new phone, and which files are left out.
**Simple:** Like choosing which drawers the movers pack; you leave the safe-deposit key behind because it won't work in the new house.

### deep link hijacking (URL scheme hijacking)
**Meaning:** An attack in which a malicious app registers the same custom URL scheme or intent filter as a legitimate app so it can intercept links, often stealing OAuth codes or tokens. Verified App Links and Universal Links prevent it.
**Usage:** "Use verified App Links for the OAuth redirect; a custom scheme is open to deep link hijacking."
**Related:** Custom URL Scheme, verified app links, Intent Filter, PKCE (Proof Key for Code Exchange)
**Plain:** A harmful app pretends to be another app so links meant for the real one open in it instead, possibly exposing private data.
**Simple:** Like a fake taxi waiting at the airport with your hotel's name on a sign, picking you up before the real driver arrives.

### FLAG_SECURE (screenshot prevention)
**Meaning:** An Android window flag that blocks screenshots and screen recording of the window and hides its content in the recent apps view. Banking and password apps use it, though it cannot stop an external camera.
**Usage:** "Set FLAG_SECURE on the card details screen so it doesn't show up in the recents thumbnail."
**Related:** Tapjacking, insecure data storage (mobile), OWASP MASVS and MASTG
**Plain:** A setting that stops screenshots and screen recordings of a sensitive app screen, and blurs it in the list of recent apps.
**Simple:** Like a museum room where you can look at the painting as long as you like, but cameras are not allowed.

### insecure data storage (mobile)
**Meaning:** A mobile security weakness where sensitive data such as tokens, passwords or personal data is stored unencrypted in preferences, databases, logs, caches or external storage, where other apps, backups or physical access can expose it.
**Usage:** "The pentest flagged insecure data storage: the refresh token is in plain SharedPreferences."
**Related:** EncryptedFile / EncryptedSharedPreferences, Keystore (Android Keystore), OWASP Mobile Top 10, allowBackup (Android backup rules)
**Plain:** When a phone app saves private information, like passwords, without locking it up, so someone with access to the phone or its backups can read it.
**Simple:** Like writing your bank PIN on a sticky note inside your wallet; whoever finds the wallet gets the PIN too.

### OWASP MASVS and MASTG
**Meaning:** OWASP's Mobile Application Security Verification Standard, which defines security requirements for mobile apps, and the Mobile Application Security Testing Guide, which explains how to test them on Android and iOS. Teams use them for audits and pentests.
**Usage:** "Scope the pentest against MASVS-STORAGE and MASVS-NETWORK and use the MASTG test cases."
**Related:** OWASP Top 10, OWASP Mobile Top 10, penetration testing, SSL Pinning (Certificate Pinning)
**Plain:** A public checklist of security requirements for phone apps, plus a guide that explains how to test each one. OWASP is a non-profit security community.
**Simple:** Like a building safety code plus the inspector's handbook explaining how to check each rule.

### OWASP Mobile Top 10
**Meaning:** OWASP's periodically updated list of the most critical security risks for mobile apps, such as improper credential usage, insecure communication and insecure data storage. It is used for awareness and to prioritize testing.
**Usage:** "Map the findings to the OWASP Mobile Top 10 so management sees which risk categories we hit."
**Related:** OWASP Top 10, OWASP MASVS and MASTG, insecure data storage (mobile)
**Plain:** A well-known list of the ten biggest security dangers for phone apps, published by OWASP, a non-profit security community.
**Simple:** Like a list of the ten most common ways homes get burgled, so you know which locks to fix first.

### content provider leakage
**Meaning:** An Android vulnerability where an exported or weakly protected ContentProvider exposes app data to other apps, often through missing permissions, SQL injection in queries or path traversal in file-serving providers.
**Usage:** "Set exported to false on the provider; any installed app could query the users table, a classic content provider leakage."
**Related:** ContentProvider, Exported Component, SQL Injection, path traversal (directory traversal)
**Plain:** When an Android app's data-sharing door is left open, so any other app on the phone can read private information.
**Simple:** Like a shop's storeroom door propped open; anyone walking by can take what's inside without asking.

### intent redirection
**Meaning:** An Android vulnerability where an exported component takes an attacker-supplied Intent from its extras and launches it with the app's own privileges, letting the attacker reach private components or files.
**Usage:** "The deep link activity forwards the nested intent blindly; that's intent redirection to our non-exported provider."
**Related:** Intent, Exported Component, PendingIntent, confused deputy
**Plain:** A weakness where an Android app blindly passes on a request it received from another app, giving that app access it should not have.
**Simple:** Like a receptionist who forwards any envelope to the vault room just because it came through the front desk.

### task hijacking (StrandHogg)
**Meaning:** An Android attack abusing taskAffinity and task-reparenting settings so a malicious activity is placed in a legitimate app's task and shown on top of it, for example as a fake login screen. StrandHogg is a well-known variant.
**Usage:** "Set taskAffinity to empty and singleTask carefully; the audit flagged the login activity for task hijacking."
**Related:** Activity, ActivityManager / Task Stack, Tapjacking, Overlay Permission (Display Over Other Apps)
**Plain:** An attack where a harmful app slips its own fake screen into a real app, so the user thinks they are still in the real one.
**Simple:** Like a fake ATM front fitted over the real cash machine; it looks right, but captures your card.

### APK signature
**Meaning:** A cryptographic signature over an Android package, made with the developer's private key. Android installs an update only if its signing certificate matches the installed app, or a valid key rotation proves the link, and rejects altered files.
**Usage:** "The update fails to install because this build has a different APK signature."
**Related:** app signing, keystore, signing key loss, Play App Signing
**Plain:** A digital seal on an app that shows it hasn't been changed and comes from the same maker as before.
**Simple:** A wax seal only you can stamp. A letter with a different or broken seal is refused.

### signing key loss
**Meaning:** Losing the private key or password used to sign an app. Without it, updates signed the usual way can't be delivered and a new app may be needed. With Play App Signing, a lost upload key can be reset through the store.
**Usage:** "Back up the keystore in the company vault, signing key loss would mean starting over with a new listing."
**Related:** APK signature, keystore, Play App Signing, upload key
**Plain:** If the secret that proves an app is yours disappears, you may not be able to update it anymore.
**Simple:** Losing the only stamp your bank accepts. Unless someone else safely holds the master, your new letters are turned away.

### debug keystore
**Meaning:** A key file the Android tools create automatically to sign development builds, with well-known default passwords. Each machine has its own, and stores reject releases signed with it.
**Usage:** "Google sign-in works for me but not for you because our debug keystore fingerprints differ."
**Related:** APK signature, keystore, signing configuration, SHA-1 fingerprint
**Plain:** A practice key used while building an app on your own computer. It is not the real key for publishing.
**Simple:** A visitor badge that gets you around during a trial day but won't be accepted as real staff ID.

### least privilege (app permissions)
**Meaning:** The rule that a mobile app should request only the permissions and data access its features need, and only when needed. On phones this means fewer prompts, less damage if the app is compromised and easier store review.
**Usage:** "We only need the photo the user picks, so drop the full library permission in the name of least privilege."
**Related:** runtime permission, Android photo picker, one-time permission, data safety form
**Plain:** An app should ask only for what it really uses. A flashlight app has no reason to read your contacts.
**Simple:** You give a plumber access to the bathroom, not the keys to every room and your safe.

### dangerous permission vs normal permission
**Meaning:** Android protection levels. Normal permissions, such as internet access, are granted automatically at install. Dangerous permissions, such as camera or contacts, expose private data or device features and must be approved by the user at runtime.
**Usage:** "INTERNET is a normal permission, but the microphone is dangerous and needs the runtime dialog."
**Related:** runtime permission, signature permission, AndroidManifest.xml, least privilege (app permissions)
**Plain:** Some things an app may do without asking. Others touch private matters, so the phone asks you first.
**Simple:** A guest may use the doorbell freely, but has to ask before opening your photo albums.

### signature permission
**Meaning:** An Android permission that the system grants only to apps signed with the same certificate as the app that declared it. Developers use it to protect communication between their own apps without asking the user.
**Usage:** "Protect the exported provider with a signature permission so only our two apps can read it."
**Related:** APK signature, content provider, exported component, dangerous permission vs normal permission
**Plain:** A door between apps that opens only for apps from the same maker.
**Simple:** A family key. Anyone holding it can enter the shared shed, and copies are never handed to neighbors.

### approximate location permission
**Meaning:** The mobile choice to give an app only a coarse position instead of a precise one. On Android it is ACCESS_COARSE_LOCATION, and on iOS the user can turn off precise location, so apps must work with the rough value.
**Usage:** "The store finder has to cope with approximate location, lots of people pick that option."
**Related:** runtime permission, geofencing, one-time permission, privacy dashboard
**Plain:** You can tell an app roughly which area you're in without revealing your exact spot.
**Simple:** Saying you live in the north of town rather than giving your street and house number.

### one-time permission
**Meaning:** A grant that lasts only while the app is being used now and then expires, so the app must ask again next time. Android offers it for location, camera and microphone, and iOS offers a similar allow-once choice for location.
**Usage:** "Don't cache the fact that location was granted, it may have been a one-time permission."
**Related:** runtime permission, approximate location permission, privacy dashboard
**Plain:** You let an app use something just this once. Later it has to ask again.
**Simple:** Lending a pen for one signature and taking it back, instead of letting someone keep it.

### privacy dashboard
**Meaning:** An Android settings screen that shows a timeline of which apps recently used sensitive permissions such as location, camera and microphone. Users can check access there and revoke it. Developers can attribute and explain their own app's access.
**Usage:** "A user saw background location in the privacy dashboard and wants to know which feature did it."
**Related:** runtime permission, one-time permission, data access auditing, App Privacy Report
**Plain:** A page on the phone listing which apps used your location, camera or microphone and when.
**Simple:** The visitor log at a front desk, showing who entered which room and at what time.

### Private Space and work profile
**Meaning:** Two Android ways to separate apps and data using their own profile. Private Space is a user-locked hidden area for sensitive apps. A work profile is managed by an employer and keeps company apps apart from personal ones.
**Usage:** "Test the login inside a work profile too, file sharing across the profile boundary behaves differently."
**Related:** mobile device management, Android profile, app sandbox
**Plain:** Separate compartments on one phone: one hidden for private things, one for your job.
**Simple:** A bag with a zipped inner pocket for personal items and a separate sleeve for office papers.

### Private DNS (Android)
**Meaning:** An Android system setting that encrypts DNS lookups, mainly with DNS over TLS, automatically or with a provider the user names. It affects how apps resolve host names and can interfere with captive portals or local test setups.
**Usage:** "The tester can't reach our internal host because Private DNS points to a public provider."
**Related:** DNS over TLS, DNS, captive portal, VPN
**Plain:** It hides which website names your phone looks up from others on the same network. DNS means the internet's address book.
**Simple:** Asking an operator for a number over a private line, so people nearby can't hear whom you're looking for.

### restricted settings (sideloaded app limits)
**Meaning:** An Android protection that initially blocks apps installed from outside trusted stores from turning on sensitive access, such as accessibility or notification listening. It targets a common malware trick, and the user has to allow it deliberately.
**Usage:** "The tester can't enable our accessibility service because restricted settings grays it out for sideloaded builds."
**Related:** unknown sources (install unknown apps), accessibility service, sideloading, Android malware (banking trojan)
**Plain:** Apps that didn't come from a normal store are kept away from powerful switches until you insist.
**Simple:** A new contractor can work in the lobby but needs your explicit say-so before getting the master key.

### unknown sources (install unknown apps)
**Meaning:** The Android permission that lets a particular app, such as a browser or file manager, install packages from outside a store. It is granted per source app and is best left off when not needed.
**Usage:** "To install the test APK, allow your browser under install unknown apps, then switch it off again."
**Related:** sideloading, APK, restricted settings (sideloaded app limits), Play Protect
**Plain:** A switch that lets your phone install apps that didn't come from the app store.
**Simple:** Telling the doorman to accept parcels from a courier the building doesn't normally use.

### Android malware (banking trojan)
**Meaning:** A harmful app posing as something useful that steals logins or money, often by drawing fake screens over banking apps, reading text messages or abusing accessibility access. Warning signs include sideloading prompts and unexplained permission requests.
**Usage:** "The banking app should block overlays, that's how this Android malware grabs passwords."
**Related:** overlay attack, accessibility service, Play Protect, stalkerware
**Plain:** A bad app disguised as a normal one that tries to get your bank details or money.
**Simple:** A fake ATM front stuck over the real one. It looks right while it collects your card and code.

### stalkerware
**Meaning:** Software installed on a person's phone to secretly track location, messages or calls. Signs include unknown apps with device admin or accessibility access. Anyone at risk should get support before removing it, since removal can alert the person watching.
**Usage:** "Our security app flags stalkerware, but shows safety advice before offering to uninstall it."
**Related:** accessibility service, device administrator, Play Protect, privacy dashboard
**Plain:** Hidden spying software that lets someone else follow what you do on your phone.
**Simple:** A tracker sewn into a coat lining. The wearer goes about their day unaware that someone is following along.

### adware (mobile adware)
**Meaning:** A mobile app or bundled library that shows intrusive ads, for example full screen outside the app or on the lock screen, often draining battery and data. Stores ban such behavior, and developers need to vet the ad SDKs they include.
**Usage:** "A third-party SDK turned our release into adware by popping ads over the home screen."
**Related:** ad SDK, Google Play policy, overlay permission, Play Protect
**Plain:** An app that keeps pushing ads at you, even when you aren't using it.
**Simple:** A free pen that shouts an ad every few minutes, even while it lies in your drawer.

### fake app (app clone)
**Meaning:** An app that copies the name, icon or screens of a real one to get installs, steal credentials or show ads. Teams watch stores for copies, report them and have the backend check that requests come from a genuine app.
**Usage:** "There's a fake app with our logo in a third-party store, file a takedown."
**Related:** app repackaging check, Play Integrity API, App Attest, SMS phishing (smishing)
**Plain:** A copycat app made to look like one you trust so that you install it by mistake.
**Simple:** A stall selling bags with a famous logo. From a distance it looks real, but your money goes elsewhere.

### SMS phishing (smishing)
**Meaning:** Fraudulent text messages that push people to tap a link, call a number or install an app, often posing as a bank or delivery service. Defenses include not trusting links in texts, reporting them and apps never asking for codes by message.
**Usage:** "Support is getting smishing reports, add a notice that we never send login links by text."
**Related:** phishing, one-time password, Android malware (banking trojan), deep link
**Plain:** Scam text messages. SMS is the phone's text message service, and the goal is to trick you into giving something away.
**Simple:** A note under your door saying a parcel waits if you pay a small fee at an odd address.

### SIM swapping
**Meaning:** Fraud where an attacker persuades or bribes a carrier to move a victim's phone number to their own SIM, then receives texted login codes. Apps reduce the risk with passkeys or authenticator apps and extra checks after a SIM change.
**Usage:** "Don't rely on SMS codes for account recovery, SIM swapping gets straight past them."
**Related:** two-factor authentication, passkey, one-time password, eSIM
**Plain:** A criminal gets your phone number moved to their phone, so your security texts go to them. A SIM is the chip that holds your number.
**Simple:** Someone files a change of address in your name, and your letters with door codes start arriving at their apartment.

### Android security patch level
**Meaning:** A date reported by an Android device that shows which monthly security fixes its system includes. Apps can read it through Build.VERSION.SECURITY_PATCH, and company device policies often require a minimum level.
**Usage:** "The device management policy blocks phones whose security patch level is too old."
**Related:** monthly security bulletin, Project Mainline (Google Play system updates), mobile device management, OTA update
**Plain:** A date in the phone's settings telling you how recently its safety holes were fixed.
**Simple:** The sticker on a fire extinguisher showing when it was last inspected.

### Project Mainline (Google Play system updates)
**Meaning:** An Android design that splits parts of the system into modules Google can update through Google Play, without waiting for a full firmware update from the phone maker. It speeds up fixes for areas such as media and networking.
**Usage:** "That media bug was fixed through Project Mainline, so even older phones got it without an OS update."
**Related:** APEX, Android security patch level, OTA update, Google Play services (GMS)
**Plain:** Some inner parts of Android can be repaired through Google's store, like updating an app.
**Simple:** Replacing a leaky faucet part without waiting for the whole kitchen to be renovated.

### seccomp filter (Android)
**Meaning:** A Linux kernel mechanism Android applies to app processes to block system calls apps should not make. This shrinks what malicious or compromised native code can reach in the kernel. A blocked call typically kills the process.
**Usage:** "The native library crashes with SIGSYS, it's making a syscall the seccomp filter forbids."
**Related:** app sandbox, SELinux, system call, NDK
**Plain:** A guard that only lets an app ask the core of the system for approved kinds of things.
**Simple:** A vending machine that accepts only certain coins. Anything else is refused, however you push it in.

### scudo and MTE (memory safety on Android)
**Meaning:** Scudo is Android's hardened memory allocator, which detects some heap misuse. MTE, Arm's Memory Tagging Extension, is hardware on supported chips that tags memory and catches out-of-bounds and use-after-free accesses. Both help find and block native memory bugs.
**Usage:** "Turn on MTE for our test build, it will point at the use-after-free in the C++ code."
**Related:** use-after-free, buffer overflow, AddressSanitizer, NDK
**Plain:** Built-in safety nets that catch an app mishandling its memory before it turns into a security hole.
**Simple:** Hotel key cards and rooms with matching colors. An old or wrong card shows the wrong color, and the door stays shut.

### factory reset protection (FRP)
**Meaning:** An Android anti-theft feature that, after an unauthorized reset of a device with a Google account and screen lock, asks for the previous account or lock before setup can finish. It makes stolen phones less useful.
**Usage:** "Remove the Google account before wiping the test phone, or factory reset protection will lock us out."
**Related:** Find Hub (Find My Device), recovery mode (Android recovery), screen lock, Activation Lock
**Plain:** A wiped phone still asks who owned it, so a thief can't simply start over.
**Simple:** Changing a stolen bike's paint doesn't remove the serial number stamped in the frame that the shop checks.

### Find Hub (Find My Device)
**Meaning:** Google's service for finding, ringing, locking or erasing a lost Android device, formerly called Find My Device. It can also locate compatible tags and shared locations, using nearby Android devices for offline finding.
**Usage:** "The demo phone went missing, lock it from Find Hub before anything else."
**Related:** factory reset protection (FRP), remote wipe, Bluetooth Low Energy, Find My
**Plain:** A tool that shows where your lost phone is and lets you ring it, lock it or clear it from elsewhere.
**Simple:** Calling your own keys and hearing them jingle under the sofa cushion.

### recovery mode (Android recovery)
**Meaning:** A minimal environment separate from the normal Android system, entered with a key combination or a command, used to apply update packages or wipe user data. Developers can reach it with adb reboot recovery.
**Usage:** "The update failed halfway, boot into recovery mode and sideload the package with adb."
**Related:** bootloader, fastboot, adb, TWRP
**Plain:** A small emergency screen the phone can start into for repairs, updates or a full clean-out.
**Simple:** The spare key box and fuse panel by the back door, used when the front of the house won't work.

### Odin and Heimdall
**Meaning:** Tools that write firmware to Samsung phones in their download mode. Odin is an internal Samsung program, mostly used on Windows, whose public copies are believed to be leaks, and Heimdall is an open-source alternative for several desktop systems. Wrong files can leave a phone unable to boot.
**Usage:** "Flash the stock firmware with Odin, and double-check the model number first."
**Related:** download mode, firmware, brick, fastboot
**Plain:** Computer programs that put system software onto Samsung phones, mostly for repair or modification.
**Simple:** A workshop device that reprograms a car's control unit. The right file fixes it, the wrong one stops it starting.

### TWRP
**Meaning:** Team Win Recovery Project, a custom Android recovery with a touch interface that replaces the stock one. People use it to back up partitions and install modified systems. It needs an unlocked bootloader and a build that supports the device.
**Usage:** "Make a full backup in TWRP before flashing anything on that old test phone."
**Related:** recovery mode (Android recovery), bootloader unlock, GrapheneOS and LineageOS, fastboot
**Plain:** A replacement repair screen with more tools than the one the phone came with.
**Simple:** Swapping the small toolkit in your car's trunk for a full one with a jack and spare parts.

### GrapheneOS and LineageOS
**Meaning:** Two alternative operating systems based on the Android Open Source Project. GrapheneOS focuses on security and privacy hardening and supports a narrow set of devices. LineageOS targets broad device support, including older phones. Some apps behave differently on them.
**Usage:** "A user on GrapheneOS says the integrity check rejects them, decide if we want to block that."
**Related:** AOSP, bootloader unlock, Play Integrity API, custom ROM
**Plain:** Other versions of Android that people install themselves, for more privacy or to keep an old phone going.
**Simple:** Same house frame, different interior design: one fitted with extra locks, the other adapted to fit many old houses.

### A/B partitions (seamless updates)
**Meaning:** A layout with two slots for system partitions. An update is written to the unused slot while the phone runs, then a reboot switches to it, and the old slot can be used again if booting fails.
**Usage:** "With A/B partitions the update installs in the background and only needs a quick restart."
**Related:** OTA update, bootloader, rollback, fastboot
**Plain:** The phone keeps two copies of its system. It updates the spare one while you keep working, then swaps.
**Simple:** Painting the spare room first and moving in when it's dry, with the old room still there if something goes wrong.

### init_boot and boot image
**Meaning:** Partitions the bootloader reads to start Android. The boot image holds the kernel, and on newer device designs the generic ramdisk sits in a separate init_boot partition. Root tools such as Magisk patch whichever holds the ramdisk.
**Usage:** "On this phone you patch init_boot, not the boot image, or Magisk won't start."
**Related:** bootloader, ramdisk, Magisk, KernelSU and APatch
**Plain:** The first files a phone reads when switching on. They contain the system's core and what it needs to get going.
**Simple:** The starter motor and ignition instructions of a car, read before anything else can happen.

### KernelSU and APatch
**Meaning:** Two Android root solutions that work at kernel level. KernelSU usually runs as a module loaded into the kernel, while APatch patches the kernel image. Both require an unlocked bootloader, and app developers may meet them in integrity or root checks.
**Usage:** "Our root detection looks for Magisk only and misses KernelSU and APatch."
**Related:** Magisk, root detection, bootloader unlock, init_boot and boot image
**Plain:** Tools that give a phone's owner full control by changing the core of the system.
**Simple:** Adding a master override inside the building's control room, not a spare key at one door.

### bootloop
**Meaning:** A fault where a phone keeps restarting and never reaches a usable state, often after a bad update, a faulty root module or modified system files. Recovery mode, disabling the module or reflashing the stock image usually helps.
**Usage:** "That module sent the test phone into a bootloop, disable it from safe mode."
**Related:** recovery mode (Android recovery), brick, safe mode, A/B partitions (seamless updates)
**Plain:** The phone starts, fails, starts again and keeps going round.
**Simple:** A record stuck in a scratch, replaying the same opening seconds and never reaching the song.

### brick
**Meaning:** A phone that no longer starts or responds after a failed flash or update, as useless as a brick. A soft brick can be repaired with recovery or reflashing, while a hard brick may need special tools or new hardware.
**Usage:** "Don't unplug during the flash unless you want to brick the device."
**Related:** bootloop, firmware, fastboot, Odin and Heimdall
**Plain:** A phone so broken by bad software that it just sits there doing nothing.
**Simple:** Erasing the only instructions on how to open a safe, which were locked inside it.

### Shizuku
**Meaning:** An Android app and API that lets approved apps call system functions with adb shell level rights, without root. The user starts its service through wireless debugging, a computer or root, and grants each app access.
**Usage:** "The app manager can freeze preinstalled apps through Shizuku, no root needed."
**Related:** adb, wireless debugging, root access, runtime permission
**Plain:** A helper app that lends other apps some extra powers that normally need a computer connection.
**Simple:** A supervisor who signs in once, then lets chosen staff use a few restricted machines under that sign-in.

### WebView security settings
**Meaning:** Options that limit what pages in an embedded Android WebView can do, such as JavaScript, file access, mixed content and bridges to native code. Safe defaults mean loading only trusted content and enabling features only when needed.
**Usage:** "Disable file access and don't expose a JavaScript interface to pages we don't control."
**Related:** WebView, JavaScript interface, mixed content, Network Security Configuration
**Plain:** Switches that restrict what a web page shown inside an app is allowed to touch.
**Simple:** A visitor in your workshop may look around, but the power tools stay unplugged unless you trust them.
