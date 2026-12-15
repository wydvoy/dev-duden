# Android Security

### Rooting
**Meaning:** Gaining administrative root access on an Android device, bypassing normal restrictions. Rooting typically involves exploiting or patching boot images and installing a privilege manager.
**Usage:** "Rooted test devices catch crashes normal emulators never trigger."
**Related:** Magisk, Bootloader Unlock, su, Verified Boot

### Magisk
**Meaning:** A popular rooting suite patching the boot image and providing a systemless root environment. Magisk modules overlay modifications without altering the system partition directly.
**Usage:** "Hide root from the banking app with a Magisk deny list on the test device."
**Related:** Rooting, Zygisk, Shamiko, Boot Image

### Zygisk
**Meaning:** Magisk's feature injecting code into the app process at Zygisk fork time. Zygisk enables modules to hook apps earlier and hide traces.
**Usage:** "The module loads via Zygisk so it hooks before detection checks run."
**Related:** Magisk, Zygote, Hooking, Detection Evasion

### Zygote
**Meaning:** The Android process that forks every app process, preloading framework classes. Hooking Zygote affects all subsequently launched apps.
**Usage:** "Zygisk hooks at fork, so the instrumentation is ready before main runs."
**Related:** Zygisk, ART, Process Fork, App Process

### su (Superuser Binary)
**Meaning:** The Unix binary allowing a process to execute as root after authorization. The presence of su binaries is a classic root-detection signal.
**Usage:** "The detector found su in PATH and flagged the device as rooted."
**Related:** Rooting, Magisk, Privilege Escalation, SuperSU

### Superuser Manager (SuperSU / Magisk App)
**Meaning:** The companion app granting or denying root requests per app. It mediates requests to the su daemon.
**Usage:** "Deny the shell's root request in the superuser manager prompt."
**Related:** su, Magisk, Root Grant, Policy

### Bootloader Unlocking
**Meaning:** Using the manufacturer's official mechanism to allow flashing custom images, usually by wiping data. Unlocking disables parts of Verified Boot trust.
**Usage:** "Unlocking the bootloader wiped the phone, then we flashed the test build."
**Related:** Fastboot, Verified Boot, OEM Unlock, Flashing

### Fastboot
**Meaning:** A bootloader protocol for writing partitions and issuing commands from a host computer. Fastboot mode is used for unlocking and flashing factory images.
**Usage:** "Flash the patched boot image over fastboot to root the device."
**Related:** Bootloader, ADB, Recovery, Factory Image

### Verified Boot (AVB)
**Meaning:** Android Verified Boot cryptographically verifying each boot stage and partition before execution. AVB chains signatures from the bootloader to the system.
**Usage:** "Verified Boot refuses to boot the tampered system partition."
**Related:** Bootloader, dm-verity, Rollback Protection, vbmeta

### dm-verity
**Meaning:** A kernel feature verifying blocks of the system partition against a hash tree on read. dm-verity detects on-device tampering with system files.
**Usage:** "Modifying system files trips dm-verity and puts the device in orange state."
**Related:** Verified Boot, AVB, Hash Tree, Tamper Detection

### vbmeta Partition
**Meaning:** The partition holding verification metadata and public keys for verified boot chains. vbmeta links the bootloader's trust to each partition.
**Usage:** "A custom vbmeta with relaxed flags lets the patched image boot."
**Related:** AVB, dm-verity, Bootloader State, Signature Chain

### Bootloader State (device state)
**Meaning:** The verification state reported as green, yellow, orange, or red, reflecting lock and verification status. Apps read it via Play Integrity and Keystore attestations.
**Usage:** "Orange state means unlocked bootloader: the integrity verdict will fail."
**Related:** Verified Boot, Key Attestation, Play Integrity, Lock State

### Keystore (Android Keystore)
**Meaning:** The system service storing cryptographic keys in secure storage, often hardware-backed. Keys can be non-exportable and gated by biometric unlock.
**Usage:** "Generate the signing key in the Keystore so it never leaves the device."
**Related:** Key Attestation, StrongBox, Cipher, BiometricPrompt

### Key Attestation (KeyMint Attestation)
**Meaning:** A certificate chain proving a key's origin, properties, hardware backing, and device state. Servers verify attestation to trust device-held keys.
**Usage:** "Verify the key attestation chain before issuing the account token."
**Related:** Keystore, Verified Boot, Certificate Chain, Root of Trust

### StrongBox
**Meaning:** A dedicated secure element isolated from the main processor for key storage. StrongBox keys resist even a compromised main OS.
**Usage:** "StrongBox-backed keys survive a rooted OS; the TEE alone does not."
**Related:** TEE, Titan M, Secure Element, Keystore

### TEE (Trusted Execution Environment)
**Meaning:** An isolated execution environment inside the processor for secrets and biometric matching. Android's TEE backs hardware keystore operations.
**Usage:** "The fingerprint match happens in the TEE, never in Android itself."
**Related:** StrongBox, TrustZone, Biometric, Keystore

### SafetyNet (deprecated)
**Meaning:** Google's former device-integrity API returning attestations about device and app integrity. SafetyNet was replaced by the Play Integrity API.
**Usage:** "Migrate off SafetyNet: Play Integrity is the supported verdict now."
**Related:** Play Integrity, Attestation, Integrity Verdict

### Play Integrity API
**Meaning:** Google Play's service returning integrity verdicts about the device, app, and request. Developers verify verdicts server-side to fight abuse and tampering.
**Usage:** "Reject logins when Play Integrity says the app signature doesn't match."
**Related:** SafetyNet, App Integrity, Device Integrity, Server Verification

### App Integrity Verdict
**Meaning:** The Play Integrity judgment that the app binary and signing certificate match the Play listing. It detects repackaged or sideloaded clones.
**Usage:** "The clone passes the app-integrity verdict only if we signed it too."
**Related:** Play Integrity, Signature Scheme, Repackaging, License Check

### Device Integrity Verdict
**Meaning:** The Play Integrity judgment that the device is a genuine, recent Android environment. Rooted or emulated devices commonly fail it.
**Usage:** "The emulator fails device integrity, so QA uses real hardware for that flow."
**Related:** Play Integrity, Emulator, Root Detection, MEETS_DEVICE_INTEGRITY

### Signature Schemes v1 (JAR Signing)
**Meaning:** The original APK scheme signing entries with JAR signatures in META-INF. v1 alone is vulnerable to Janus-style attacks and is insufficient for modern targets.
**Usage:** "v1-only signing leaves the APK open to Janus; enable v2 and later."
**Related:** v2 Scheme, APK Signature Scheme, apksigner, Janus

### Signature Scheme v2
**Meaning:** Whole-file signing covering the entire APK except the signing block. v2 prevents tampering with any byte and enables faster install verification.
**Usage:** "v2 signs everything, so flipping one byte invalidates the install."
**Related:** v3 Scheme, Signing Block, apksigner, Installer Verification

### Signature Scheme v3
**Meaning:** Signing with key rotation support, allowing signing-key changes while preserving lineage. v3 supports proofs of rotation verified at install.
**Usage:** "Rotate the upload key with v3 lineage proofs so installs keep trusting us."
**Related:** v2 Scheme, Key Rotation, Signing Block, Proof of Rotation

### Signature Scheme v4
**Meaning:** Incremental-install signing storing hashes for streamed installs over-the-air. v4 lets Android install updates without downloading the full APK first.
**Usage:** "v4 signatures let Play stream-install the update incrementally."
**Related:** v3 Scheme, Incremental Install, apksigner, APK

### apksigner
**Meaning:** The SDK command-line tool signing and verifying APKs and inspecting certificate lineage. apksigner enforces scheme and key policies at build time.
**Usage:** "Run apksigner verify --verbose to confirm v2 and v3 are present."
**Related:** Signature Schemes, Keystore, Gradle Signing, jarsigner

### App Signing by Google Play
**Meaning:** Google holds the final app signing key while the developer holds an upload key. Play re-signs apps, enabling key recovery and rotation.
**Usage:** "We lost the upload key, but Play App Signing means users aren't stranded."
**Related:** Upload Key, Signing Key, Play Console, Key Rotation

### Upload Key
**Meaning:** The developer-held key used to sign bundles uploaded to Play Console. Play verifies it, then re-signs with the app signing key.
**Usage:** "Enroll for key reset before rotating the upload key in CI."
**Related:** App Signing, Play Console, Keystore, Signing Report

### Repackaging
**Meaning:** Taking an APK, modifying it, and re-signing it with a different key to distribute a clone. Repackaging is a common piracy and malware vector.
**Usage:** "The clone is our APK repackaged with an ad library injected."
**Related:** Signature Schemes, App Integrity, Reverse Engineering, Piracy

### Janus Vulnerability (CVE-2017-13156)
**Meaning:** A flaw letting a DEX file be prepended to a v1-signed APK while keeping its valid signature. Janus showed why v2 whole-file signing matters.
**Usage:** "Targeting v1 only would leave us exposed to a Janus-style injection."
**Related:** v1 Scheme, v2 Scheme, Signature Bypass, Dex Injection

### SSL Pinning (Certificate Pinning)
**Meaning:** Hard-coding expected server certificates or public keys so the app rejects other credentials. Pinning defeats proxies with custom CAs but can break on rotation.
**Usage:** "Pin the backup key too, or a certificate rotation bricks the app."
**Related:** Certificate Transparency, Network Security Config, TrustManager, MITM

### Certificate Transparency (CT)
**Meaning:** Public append-only logs of certificates issued for domains, letting owners detect mis-issuance. Mobile apps can enforce CT for their API hosts.
**Usage:** "Enforce certificate transparency so a rogue cert for our API gets caught."
**Related:** SSL Pinning, TLS, Public Log, Mis-issuance

### Network Security Config
**Meaning:** The Android XML config controlling cleartext traffic, custom trust anchors, and pinning per domain. It replaced programmatic TrustManager hacks for most cases.
**Usage:** "Disable cleartext globally in network_security_config, allow only localhost."
**Related:** SSL Pinning, Cleartext, Trust Anchor, Manifest

### Cleartext Traffic
**Meaning:** Unencrypted HTTP traffic Android blocks by default for apps targeting API 28+. Cleartext exceptions are needed for local development only.
**Usage:** "Cleartext is blocked in production; point dev builds at the HTTPS tunnel."
**Related:** Network Security Config, TLS, Mixed Content, Localhost Exception

### MITM (Man-in-the-Middle) Attack
**Meaning:** An attacker intercepting communication between app and server, often with a rogue certificate authority. Pinning and CT are defenses.
**Usage:** "The coffee-shop MITM only works because the user installed a custom CA."
**Related:** SSL Pinning, Proxy, Certificate Transparency, TLS Interception

### Keychain (Android Credential Storage)
**Meaning:** Android's system credential store accessed via KeyChain API for user-installed certificates. Distinct from the Keystore used for app keys.
**Usage:** "Install the corporate CA through the Keychain picker for managed devices."
**Related:** Keystore, Certificate, MDM, Trust Anchor

### EncryptedFile / EncryptedSharedPreferences
**Meaning:** Jetpack Security classes encrypting files and preferences with Keystore-backed master keys. They are conveniences, not a replacement for server-side secrets hygiene.
**Usage:** "Move the cached PII into EncryptedFile with a Keystore master key."
**Related:** Jetpack Security, Keystore, Master Key, SharedPreferences

### Jetpack Security
**Meaning:** AndroidX library providing EncryptedFile, EncryptedSharedPreferences, and master-key management. It wraps Keystore encryption in safer defaults.
**Usage:** "Jetpack Security is deprecated, so roll encryption on the Keystore directly."
**Related:** EncryptedFile, Keystore, Master Key, Deprecated API

### BiometricPrompt
**Meaning:** The system biometric authentication dialog for fingerprint or face unlock. Apps bind key use to successful biometric authentication.
**Usage:** "Gate the Keystore key behind BiometricPrompt so signing needs the user."
**Related:** Biometric, Keystore, setUserAuthenticationRequired, CryptoObject

### CryptoObject
**Meaning:** The cryptographic operation object passed to BiometricPrompt tying authentication to a cipher or signature. The crypto object prevents auth-token reuse attacks.
**Usage:** "Pass the Cipher as a CryptoObject so the prompt authorizes that exact operation."
**Related:** BiometricPrompt, Cipher, Authentication Token, Keystore

### Custom ROM
**Meaning:** A third-party Android build replacing the stock system image, such as LineageOS. Custom ROMs typically break device integrity verdicts.
**Usage:** "The custom ROM fails Play Integrity, so banking features stay disabled."
**Related:** Rooting, Verified Boot, Unlock Bootloader, GApps

### Side-loading (Sideloading)
**Meaning:** Installing an APK directly rather than through an app store. Android requires enabling unknown-sources installation per installer app.
**Usage:** "Sideload the internal build via ADB instead of fighting store review."
**Related:** APK, Unknown Sources, Installer Verification, ADB Install

### Installer Verification
**Meaning:** Android 14+ checks that the app claiming to install an update is the original installer. It blocks sideloaded clones from updating over store apps.
**Usage:** "Installer verification stopped the sideloaded clone from updating our app."
**Related:** Repackaging, Signature Schemes, Session Installer, PackageManager

### PackageManager
**Meaning:** The system service querying and managing installed packages, components, and permissions. Apps use it to check features and resolve intents.
**Usage:** "Query PackageManager for the telephony feature before showing call UI."
**Related:** Intent Resolution, Permissions, Features, getPackageInfo

### Permission Revocation / Auto-Reset
**Meaning:** Android automatically revoking unused apps' runtime permissions after hibernation. Auto-reset reduces stale permission grants.
**Usage:** "Auto-reset took the microphone permission; re-ask with context on next use."
**Related:** Runtime Permission, Hibernation, Permission Denial, App Standby

### App Standby Bucket
**Meaning:** Android's per-app usage bucket (active, working set, frequent, rare) governing jobs, alarms, and network access. Rare apps get heavily restricted.
**Usage:** "Our sync fell into the rare bucket, so WorkManager deferred it for days."
**Related:** JobScheduler, Doze, Battery Optimization, WorkManager

### Doze
**Meaning:** Android's deep-sleep power mode deferring network, alarms, and jobs when the device is idle. Apps must handle deferred work gracefully.
**Usage:** "Doze delays the alarm; use exact alarms only for user-visible timing."
**Related:** App Standby, Exact Alarm, Battery Saver, JobScheduler

### Exact Alarm Permission
**Meaning:** The permission required to schedule alarms that fire at precise times, restricted since Android 12. Exact alarms need declaration and user grant.
**Usage:** "Request the exact-alarm permission with a visible alarm-clock purpose."
**Related:** AlarmManager, Doze, SCHEDULE_EXACT_ALARM, USE_EXACT_ALARM

### Overlay Permission (Display Over Other Apps)
**Meaning:** The special permission letting an app draw windows over other apps, requiring explicit Settings grant. Overlays are a tapjacking risk.
**Usage:** "The overlay permission needs its own Settings screen; users distrust it."
**Related:** SYSTEM_ALERT_WINDOW, Tapjacking, Special Permission, WindowManager

### Tapjacking
**Meaning:** Tricking the user into tapping attack-controlled UI hidden under or over legitimate UI. Filters and obscured-touch protections mitigate it.
**Usage:** "Set filterTouchesWhenObscured so the tapjacked tap can't click through."
**Related:** Overlay Permission, UI redress, Touch Filtering, WebView

### Accessibility Service Abuse
**Meaning:** Malicious use of accessibility APIs to read screens and perform actions for credential theft. Accessibility services hold near-total UI control.
**Usage:** "Play policy bans accessibility abuse for password capture; use the API legitimately only."
**Related:** AccessibilityNodeInfo, Overlay, Malware, Policy Violation

### Google Play Protect
**Meaning:** Google's built-in malware scanning service rating and blocking harmful apps. Play Protect checks apps at install and periodically on device.
**Usage:** "Play Protect flagged the sideloaded build before it finished installing."
**Related:** Malware Scan, Verified App, Sideloading, App Defense

### Safety Check / Device Attestation (general)
**Meaning:** Generic server-side corroboration that a request came from a genuine app on a genuine device. It combines integrity verdicts, signatures, and risk signals.
**Usage:** "Our login requires device attestation plus a fresh signature check."
**Related:** Play Integrity, Key Attestation, Signature Schemes, Risk Signal

### SELinux Enforcing Mode
**Meaning:** The SELinux mode actively denying policy violations, versus permissive mode only logging them. Production devices run enforcing.
**Usage:** "The permissive emulator hid the SELinux denial that production enforces."
**Related:** SELinux, Sandbox, Policy Violation, Enforcing

### Freeform / Multi-Window Security
**Meaning:** Restrictions on multi-window access: apps cannot read other windows but overlays matter. Split-screen changes permission and focus behavior.
**Usage:** "In split-screen the permission dialog still appears in our window only."
**Related:** Multi-Window, Overlay Permission, Focus, Activity Embedding

### Credential Provider (Passkeys)
**Meaning:** Android's credential manager integrating passkey providers for passwordless sign-in. Apps offer passkeys through the Credential Manager API.
**Usage:** "Offer passkey sign-in via Credential Manager alongside the password fallback."
**Related:** Passkey, WebAuthn, BiometricPrompt, FIDO2

