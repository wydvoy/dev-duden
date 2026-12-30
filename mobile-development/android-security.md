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
