# Desktop Security

### code signing certificate
**Meaning:** An X.509 or Apple-issued certificate binding a publisher identity to signing keys for executables and installers.
**Usage:** "Renew the code signing certificate sixty days before it expires."
**Related:** Authenticode, Developer ID, timestamping

### Authenticode signing
**Meaning:** Microsoft's signing scheme embedding PKCS#7 signatures and countersignatures into PE files and installers.
**Usage:** "Authenticode signing runs in CI with the HSM-backed key."
**Related:** code signing certificate, signtool, timestamping

### signtool
**Meaning:** Microsoft's command-line tool applying/verifying Authenticode signatures and timestamps.
**Usage:** "signtool verify proves the timestamp is inside the certificate window."
**Related:** Authenticode signing, EV certificate, verification

### EV code signing certificate
**Meaning:** Extended Validation certificate with hardware-token key storage and strong identity vetting.
**Usage:** "The EV code signing certificate lives on a USB token in the safe."
**Related:** OV certificate, SmartScreen, HSM

### OV code signing certificate
**Meaning:** Organization Validation certificate issued with lighter vetting than EV certs.
**Usage:** "The OV code signing certificate builds reputation gradually."
**Related:** EV code signing certificate, reputation, SmartScreen

### Hardware Security Module (HSM)
**Meaning:** Tamper-resistant hardware holding signing keys so private keys never touch CI machines.
**Usage:** "The HSM signs releases; no engineer ever sees the key."
**Related:** key protection, cloud signing, EV certificate

### cloud signing (keyless signing)
**Meaning:** Delegating code signing to a cloud HSM/KMS without downloadable private keys.
**Usage:** "Cloud signing satisfies auditors and kills token logistics."
**Related:** HSM, certificate, CI signing

### timestamp authority (RFC 3161)
**Meaning:** A trusted time-stamping service countersigning signatures so they outlive certificate expiry.
**Usage:** "The timestamp authority proves we signed before the cert expired."
**Related:** timestamping, countersignature, Authenticode

### SmartScreen
**Meaning:** Windows' reputation-based warning for downloads and installers from unrecognized publishers.
**Usage:** "SmartScreen warned until downloads crossed the internal threshold."
**Related:** reputation, EV certificate, MOTW

### reputation (download reputation)
**Meaning:** Accumulated trust signals (signer age, download volume, binary hash prevalence) influencing OS warnings.
**Usage:** "Reputation is per-hash; every rebuild starts partially over."
**Related:** SmartScreen, hash reputation, cloud verdict

### Mark of the Web (MOTW)
**Meaning:** The Zone.Identifier alternate data stream Windows applies to internet-downloaded files.
**Usage:** "The Mark of the Web triggers SmartScreen on our downloaded DMG-equivalent EXE."
**Related:** SmartScreen, Zone.Identifier, quarantine

### Zone.Identifier
**Meaning:** The NTFS alternate data stream storing the security zone (internet/intranet) of a file.
**Usage:** "Zone.Identifier propagates through some copy tools and not others."
**Related:** Mark of the Web, ADS, provenance

### Gatekeeper (security, see also macOS)
**Meaning:** macOS's launch policy enforcing Developer ID signatures and notarization for downloaded code.
**Usage:** "Gatekeeper is a reputation system with a signature requirement."
**Related:** notarization, quarantine, codesign

### notarization ticket
**Meaning:** Apple's signed approval record for a specific app build hash.
**Usage:** "Staple the notarization ticket before zipping the release."
**Related:** Gatekeeper, stapler, Developer ID

### entitlements audit
**Meaning:** Reviewing declared permissions against actual usage before review or notarization.
**Usage:** "An entitlements audit removed three entitlements nobody used."
**Related:** entitlements, least privilege, review

### least privilege (desktop)
**Meaning:** Granting an app or helper only the permissions and lifetime it demonstrably needs.
**Usage:** "Least privilege means the helper elevates for seconds, not forever."
**Related:** entitlements audit, elevation, sandbox

### sandbox escape
**Meaning:** A vulnerability letting sandboxed code reach host resources beyond its entitlements.
**Usage:** "The sandbox escape came from an unrestricted Mach service name."
**Related:** sandbox, IPC security, privilege escalation

### sandbox profile (Seatbelt / AppContainer profile)
**Meaning:** The declarative policy (Seatbelt on macOS, AppContainer capabilities on Windows) constraining a process.
**Usage:** "Tighten the sandbox profile until the smoke tests pass."
**Related:** AppContainer, entitlements, confinement

### Flatpak sandbox
**Meaning:** Linux namespace/seccomp isolation with portals mediating host access for Flatpak apps.
**Usage:** "The Flatpak sandbox gets files only through the portal."
**Related:** portal, namespace, permission

### Snap confinement
**Meaning:** Ubuntu Snap's AppArmor-based restriction controlled by interfaces and plugs.
**Usage:** "Strict Snap confinement broke raw device access; use classic knowingly."
**Related:** interface, plug, AppArmor

### seccomp
**Meaning:** Linux kernel filtering of system calls available to sandboxed processes.
**Usage:** "The seccomp filter blocks ptrace and friends in the renderer."
**Related:** sandbox, system-call filtering, Flatpak

### namespace isolation
**Meaning:** Linux PID/mount/network namespaces separating a process's view from the host's.
**Usage:** "Namespace isolation hides the host filesystem from the sandbox."
**Related:** Flatpak sandbox, mount, chroot

### IPC security
**Meaning:** Authenticating endpoints, validating payloads, and minimizing privilege across process boundaries.
**Usage:** "IPC security is where desktop apps actually get owned."
**Related:** named pipe ACL, XPC validation, D-Bus policy

### named pipe ACL (Windows IPC)
**Meaning:** Access-control lists on named pipes deciding which users/processes may connect.
**Usage:** "A permissive named pipe ACL let any same-user process impersonate us."
**Related:** IPC security, DACL, impersonation

### impersonation (IPC)
**Meaning:** A server temporarily acting with the client's token: powerful and dangerous if unchecked.
**Usage:** "Impersonation without identity checks is a privilege-escalation bug farm."
**Related:** named pipe ACL, token, IPC security

### D-Bus policy (Linux IPC)
**Meaning:** Bus configuration rules deciding which senders may own/call names and methods.
**Usage:** "D-Bus policy must deny own-name to everyone but the helper user."
**Related:** IPC security, service activation, sender verification

### XPC validation
**Meaning:** Checking Mach connection peer identity, entitlements, and message shape in XPC services.
**Usage:** "XPC validation rejected the connection from an unsigned helper."
**Related:** IPC security, privileged helper, auditToken

### audit token (macOS IPC identity)
**Meaning:** Kernel-provided peer credentials for an XPC/Mach connection.
**Usage:** "Compare the audit token's code-signing identity, not whatever the client claims."
**Related:** XPC validation, code signing identity, IPC

### message validation (IPC boundary)
**Meaning:** Schema/range-checking every field crossing a process boundary as if hostile.
**Usage:** "Message validation at the IPC boundary saved us from a fuzzer's gift."
**Related:** IPC security, fuzzing, defense in depth

### sender verification
**Meaning:** Cryptographic or OS-provided proof of which binary/user sent a message.
**Usage:** "Sender verification uses the kernel token, never a string in the payload."
**Related:** audit token, named pipe ACL, D-Bus policy

### privilege boundary (desktop)
**Meaning:** The visible line between unprivileged UI and privileged helpers/services/installers.
**Usage:** "Keep the privilege boundary tiny and put everything slick on the low side."
**Related:** privileged helper, elevation, IPC security

### privileged helper (security)
**Meaning:** A root/SYSTEM component callable by the app through a narrow, validated IPC surface.
**Usage:** "The privileged helper validates every path before touching the filesystem."
**Related:** XPC service, launch daemon, validation

### TOCTOU (time-of-check to time-of-use)
**Meaning:** A race where a checked resource changes between verification and use, defeating the check.
**Usage:** "The TOCTOU race let a symlink swap the file after validation."
**Related:** symlink attacks, race conditions, secure temp

### symlink attack
**Meaning:** Redirecting a privileged operation through a planted symbolic link to an unintended target.
**Usage:** "The symlink attack targeted our predictable temp filename."
**Related:** TOCTOU, secure temp, path validation

### path canonicalization (security)
**Meaning:** Resolving .., symlinks, and case/Unicode tricks to a true absolute path before authorization.
**Usage:** "Path canonicalization must happen before the allow-list check."
**Related:** TOCTOU, symlink attack, allow-list

### allow-list (IPC/filesystem)
**Meaning:** An explicit whitelist of permitted commands, paths, or senders at a trust boundary.
**Usage:** "An allow-list of exact paths beat any clever pattern matching."
**Related:** message validation, canonicalization, IPC

### DPAPI (Data Protection API)
**Meaning:** Windows' per-user (or machine) cryptographic protection for secrets tied to user credentials.
**Usage:** "DPAPI-encrypt tokens so only this user's profile can decrypt them."
**Related:** CryptProtectData, credential storage, per-user

### CryptProtectData
**Meaning:** The DPAPI function encrypting blobs for the current user, optionally with entropy and machine scope.
**Usage:** "CryptProtectData with extra entropy binds the blob to our app too."
**Related:** DPAPI, blob encryption, machine scope

### machine-scope DPAPI
**Meaning:** DPAPI protection decryptable by any Windows process on the same machine, wider than per-user.
**Usage:** "Machine-scope DPAPI is a convenience, not confidentiality."
**Related:** DPAPI, CryptProtectData, threat model

### Keychain (macOS)
**Meaning:** Apple's per-user credential store with ACLs by signing identity, used via Security.framework.
**Usage:** "Store refresh tokens in Keychain with access restricted to our signing identity."
**Related:** credential storage, SecItem, keychain ACL

### SecItem (Keychain item API)
**Meaning:** Security.framework's generic password/certificate item CRUD for Keychain storage.
**Usage:** "SecItemAdd with kSecAttrAccessibleWhenUnlocked is our default."
**Related:** Keychain, credential storage, accessible attribute

### keychain ACL
**Meaning:** Per-item list of trusted applications/code identities allowed to access a Keychain secret.
**Usage:** "A stale keychain ACL prompted users on every dev build."
**Related:** Keychain, signing identity, prompts

### Secret Service (Linux)
**Meaning:** The freedesktop D-Bus API (GNOME Keyring/KWallet) for secret storage on Linux desktops.
**Usage:** "Secret Service is the Linux answer to Keychain and DPAPI."
**Related:** credential storage, libsecret, KWallet

### libsecret
**Meaning:** GNOME's client library for the Secret Service D-Bus API.
**Usage:** "libsecret stores tokens in the login keyring."
**Related:** Secret Service, credential storage, schema

### Windows Credential Manager
**Meaning:** Windows' vault UI/API for generic credentials and certificates per user.
**Usage:** "Windows Credential Manager keeps the API key out of our config files."
**Related:** DPAPI, CredWrite, credential storage

### CredWrite / vault API
**Meaning:** Win32 Credential Manager functions persisting and retrieving named secrets.
**Usage:** "CredWrite with a target name per account avoids collisions."
**Related:** Windows Credential Manager, DPAPI, secrets

### secure enclave (macOS)
**Meaning:** Apple's isolated coprocessor protecting keys so even the kernel cannot extract them.
**Usage:** "Secure Enclave-backed keys never leave the chip."
**Related:** Keychain, Touch ID, key protection

### Windows Hello integration
**Meaning:** Platform authenticator (biometric/PIN) bound keys for unlocking app secrets and sign-in.
**Usage:** "Windows Hello integration gates secret decryption behind presence."
**Related:** passkeys, WebAuthn, credential storage

### Touch ID / biometric unlock (keychain)
**Meaning:** Biometric-gated Keychain access for secrets on macOS/iOS.
**Usage:** "Touch ID unlock is a user-presence check, not encryption by itself."
**Related:** Keychain, Secure Enclave, LAContext

### LAContext (LocalAuthentication)
**Meaning:** Apple's API evaluating biometric/password policies for protected operations.
**Usage:** "LAContext with deviceOwnerAuthentication is our fallback policy."
**Related:** Touch ID, biometric unlock, Keychain

### credential vaulting principles
**Meaning:** Storing secrets only in OS vaults, minimizing copies in memory/logs, and rotating on compromise.
**Usage:** "Credential vaulting principles ban secrets in config files, full stop."
**Related:** DPAPI, Keychain, Secret Service

### secret redaction (logs)
**Meaning:** Automatically scrubbing tokens/passwords/PII from logs, dumps, and telemetry before they leave.
**Usage:** "Secret redaction caught a session cookie in the debug log."
**Related:** logging hygiene, telemetry privacy, dumps

### secure delete / shredding expectations
**Meaning:** The limits of overwriting files on SSDs/COW filesystems versus crypto-erasure of keys.
**Usage:** "Secure delete on flash is theater; wipe the key instead."
**Related:** encryption at rest, key destruction, SSD trim

### encryption at rest (app data)
**Meaning:** Encrypting stored app data with keys in an OS vault so files alone are useless.
**Usage:** "Encryption at rest uses a per-install key wrapped by DPAPI/Keychain."
**Related:** DPAPI, Keychain, key wrapping

### key wrapping (data key)
**Meaning:** Encrypting a data-encryption key with a vault/HSM-held key-encryption key.
**Usage:** "Key wrapping lets us rotate the master without re-encrypting gigabytes."
**Related:** encryption at rest, DEK/KEK, rotation

### plugin sandboxing
**Meaning:** Running third-party plugins in restricted processes with capability APIs instead of in-process trust.
**Usage:** "Plugin sandboxing ended the era of plugins crashing the host."
**Related:** sandboxed plugins, capability API, IPC

### sandboxed plugins
**Meaning:** Out-of-process plugins reached through validated IPC with allow-listed operations.
**Usage:** "Sandboxed plugins get filesystem access only through the picker broker."
**Related:** plugin sandboxing, IPC security, capability

### capability-based plugin API
**Meaning:** Granting plugins unforgeable capability objects for specific resources rather than ambient authority.
**Usage:** "A capability-based plugin API replaced global file access."
**Related:** sandboxed plugins, entitlements, portals

### in-process plugin risk
**Meaning:** The crash/security coupling of loading third-party code into the host address space.
**Usage:** "In-process plugin risk is why one bad codec took down the editor."
**Related:** plugin sandboxing, DLL loading, stability

### DLL search order hijacking
**Meaning:** Planting a malicious DLL where the loader finds it before the legitimate one.
**Usage:** "DLL search order hijacking came from loading from the app directory."
**Related:** DLL planting, SetDllDirectory, known folders

### DLL planting
**Meaning:** Exploiting writable directories or relative load paths to plant a trojan library.
**Usage:** "DLL planting fixed by absolute paths and safe directories."
**Related:** DLL search order hijacking, code loading

### dynamic library loading safety
**Meaning:** Loading libraries by absolute, signed paths with LOAD_LIBRARY_SEARCH flags and verification.
**Usage:** "Dynamic library loading safety is a release checklist item."
**Related:** library validation, DLL planting, rpath

### embedded browser security (webview)
**Meaning:** Hardening webviews (disabling nodeIntegration, remote module, unsafe navigation) against hostile content.
**Usage:** "Embedded browser security treats every loaded page as hostile."
**Related:** contextIsolation, sandbox renderer, navigation policy

### navigation policy (webview)
**Meaning:** Rules deciding which URLs a webview may load/open externally versus block.
**Usage:** "Navigation policy sends http links to the system browser."
**Related:** webview security, will-navigate, external open

### will-navigate interception
**Meaning:** The webview callback to allow, redirect, or externalize navigations before they occur.
**Usage:** "will-navigate interception stops drive-by downloads in support docs."
**Related:** navigation policy, webContents, security

### openExternal allow-list
**Meaning:** Restricting shell.openExternal to approved schemes/hosts from renderer content.
**Usage:** "The openExternal allow-list blocks file:// and javascript: URLs."
**Related:** shell module, navigation policy, IPC

### remote content trust
**Meaning:** Deciding how much privilege downloaded HTML/JS/media inside the app may wield.
**Usage:** "Remote content trust is zero; everything privileged stays in preload."
**Related:** embedded browser security, sandbox renderer, CSP

### Content Security Policy (desktop webview)
**Meaning:** CSP headers/meta restricting scripts, frames, and connections inside bundled web UI.
**Usage:** "A strict Content Security Policy in the webview killed the XSS chain."
**Related:** embedded browser security, XSS, remote content

### XSS in desktop webview
**Meaning:** Cross-site scripting in an embedded renderer escalating to native code execution.
**Usage:** "XSS in a desktop webview is an RCE with extra steps."
**Related:** Content Security Policy, contextIsolation, sandbox

### markdown rendering XSS
**Meaning:** Script injection via chat/markdown/doc rendering inside a privileged webview.
**Usage:** "Markdown rendering XSS came from raw HTML passthrough."
**Related:** XSS in desktop webview, sanitization, renderer

### HTML sanitization
**Meaning:** Parsing and allow-listing rendered HTML to strip scripts, handlers, and dangerous URLs.
**Usage:** "HTML sanitization with a strict allow-list is mandatory for notes."
**Related:** markdown rendering XSS, DOMPurify, CSP

### deep link validation
**Meaning:** Authenticating and range-checking URL parameters before acting on them.
**Usage:** "Deep link validation rejects tokens in URLs and oversized payloads."
**Related:** protocol handler, injection, IPC security

### argument injection (desktop launch)
**Meaning:** Attacker-controlled launch args smuggling flags that alter privileged behavior.
**Usage:** "Argument injection via crafted file paths is a classic launcher bug."
**Related:** argv handling, activation, validation

### file path injection (IPC)
**Meaning:** Passing unvalidated paths across IPC to reach arbitrary files.
**Usage:** "File path injection through the helper IPC was our worst audit finding."
**Related:** path canonicalization, allow-list, IPC security

### updater signature bypass
**Meaning:** Any flaw (unsigned fallback, TLS-only trust, missing hash) letting fake updates install.
**Usage:** "An updater signature bypass is a remote-code-execution feature."
**Related:** signing update packages, signature verification, supply chain

### insecure update fallback
**Meaning:** Silently downgrading verification (full unsigned package, http) when checks fail.
**Usage:** "Insecure update fallback turned one CDN hiccup into a warning case."
**Related:** updater signature bypass, fail closed, rollback

### fail closed (security)
**Meaning:** Denying access/install/startup when verification cannot be positively completed.
**Usage:** "Fail closed: no signature, no install, no exceptions."
**Related:** insecure update fallback, verification, default deny

### supply chain signing (desktop releases)
**Meaning:** Signing source-to-artifact provenance (reproducible builds, SBOMs, attestations) for releases.
**Usage:** "Supply chain signing proves CI built exactly this binary."
**Related:** code signing, SBOM, provenance

### SBOM (software bill of materials)
**Meaning:** An inventory of components/licenses in a release for audit and vulnerability response.
**Usage:** "The SBOM told us which builds embedded the vulnerable library."
**Related:** supply chain signing, dependencies, provenance

### dependency confusion (desktop builds)
**Meaning:** Attack where public registries serve a same-named package shadowing private ones.
**Usage:** "Dependency confusion is why lockfiles and scoped registries exist."
**Related:** supply chain, package registries, lockfile

### lockfile (reproducible deps)
**Meaning:** A pinned dependency graph ensuring identical builds across machines and time.
**Usage:** "The lockfile is signed; drift fails the release build."
**Related:** supply chain signing, reproducibility, dependencies

### reproducible build
**Meaning:** A build producing bit-identical artifacts from identical inputs, enabling third-party verification.
**Usage:** "Reproducible build checks are part of our release gate."
**Related:** supply chain signing, SBOM, determinism

### binary transparency (release log)
**Meaning:** Public append-only logs of signed releases enabling detection of unauthorized builds.
**Usage:** "Binary transparency turns a stolen key into a visible incident."
**Related:** supply chain signing, Rekor, provenance

### code signing key compromise
**Meaning:** Theft/misuse of a signing key requiring revocation, re-signing, and trust-store updates.
**Usage:** "Code signing key compromise means every artifact's trust is questioned."
**Related:** key rotation, revocation, incident response

### certificate revocation (signing)
**Meaning:** Blacklisting a compromised signing certificate via CRL/OCSP so signatures stop validating.
**Usage:** "Certificate revocation finally killed the attackers' signed malware."
**Related:** OCSP, CRL, key compromise

### OCSP stapling (signing verification)
**Meaning:** Embedding a fresh revocation status proof in signatures for offline/fast validation.
**Usage:** "OCSP stapling keeps verification working on planes."
**Related:** certificate revocation, timestamping, validation

### trust store (OS root/signing trust)
**Meaning:** The OS/vendor-managed set of trusted roots and publishers governing signature acceptance.
**Usage:** "Never ship our own trust store hacks; use the platform one."
**Related:** certificate chain, SmartScreen, Gatekeeper

### certificate chain validation
**Meaning:** Verifying a signature climbs to a trusted root through intermediates without gaps.
**Usage:** "Certificate chain validation failed on the cross-signed intermediate."
**Related:** trust store, Authenticode, intermediates

### intermediate certificate
**Meaning:** A CA certificate bridging end-entity signing certs to a trusted root.
**Usage:** "Bundle the intermediate certificate or mobile verifiers reject us."
**Related:** certificate chain validation, root CA

### self-signed certificate (desktop signing)
**Meaning:** A certificate signed by its own key, trusted only where explicitly pinned: never for public trust.
**Usage:** "Self-signed certificates are fine for dev, fatal for release trust."
**Related:** trust store, pinning, code signing certificate

### certificate pinning (update servers)
**Meaning:** Binding an updater to expected server certificates/keys beyond CA validation.
**Usage:** "Certificate pinning stopped the corporate-proxy MITM on updates."
**Related:** trust store, TLS, updater security

### TLS verification (updater)
**Meaning:** Proper chain/hostname/expiry validation for update and telemetry endpoints.
**Usage:** "TLS verification failures must fail closed, never prompt-to-continue."
**Related:** certificate pinning, fail closed, update server

### mixed content (desktop webview)
**Meaning:** Loading http/insecure resources inside an https/secure webview context.
**Usage:** "Mixed content rules blocked the tracking pixel in the help pages."
**Related:** CSP, embedded browser security, navigation policy

### local file access from web content
**Meaning:** Preventing remote web content from reading local files via file://, path traversal, or IPC.
**Usage:** "Local file access from web content is the bug class we fuzz hardest."
**Related:** path canonicalization, IPC security, webview

### drag-drop file injection
**Meaning:** Attack via crafted drops (shortcut/.lnk, oversized paths) tricking the app into opening targets.
**Usage:** "Drag-drop file injection hid an .lnk inside a folder drop."
**Related:** drag and drop, shortcut parsing, validation

### shortcut (.lnk) parsing risk
**Meaning:** Shell-link parsing revealing executables/arguments disguised as documents.
**Usage:** "Shortcut parsing risk is why we sniff targets before opening."
**Related:** shell link, drag-drop file injection, file association

### archive extraction safety (Zip Slip)
**Meaning:** Preventing malicious archives from writing outside the extraction directory (Zip Slip/traversal).
**Usage:** "Archive extraction safety canonicalizes every entry path."
**Related:** path canonicalization, Zip Slip, updates

### Zip Slip
**Meaning:** Archive entries with ../ traversal escaping the destination during extraction.
**Usage:** "Zip Slip in plugin packages was fixed by rejecting absolute entries."
**Related:** archive extraction safety, path traversal

### path traversal (desktop)
**Meaning:** ../ or encoded variants escaping intended directories in file/open/save flows.
**Usage:** "Path traversal via deep-link filenames reached the home directory."
**Related:** canonicalization, deep link validation, allow-list

### privilege escalation via helper (desktop)
**Meaning:** Using a privileged helper's IPC bug to gain root/SYSTEM from the user context.
**Usage:** "Privilege escalation via helper is the audit's scariest category."
**Related:** privileged helper, IPC security, TOCTOU

### confused deputy (helper IPC)
**Meaning:** A privileged component tricked into misusing its authority on an attacker's behalf.
**Usage:** "The helper was a confused deputy for anyone who could call its port."
**Related:** privilege boundary, sender verification, IPC

### ambient authority (desktop IPC)
**Meaning:** Power a component wields merely by being reachable, without explicit capability checks.
**Usage:** "Ambient authority in the local API let any app drive the recorder."
**Related:** confused deputy, capability-based plugin API

### local API exposure (desktop to web)
**Meaning:** Loopback/IPC services callable by browsers or other local apps that must authenticate strictly.
**Usage:** "Local API exposure turned a web page into a remote control."
**Related:** localhost service security, DNS rebinding, tokens

### DNS rebinding (localhost service attack)
**Meaning:** A website resolving its domain to 127.0.0.1 to call local services from the browser.
**Usage:** "DNS rebinding protection checks Host headers and requires a token."
**Related:** local API exposure, localhost service security

### localhost service security
**Meaning:** Authenticating, origin-checking, and token-protecting loopback servers shipped in desktop apps.
**Usage:** "Localhost service security means a random per-boot token, always."
**Related:** DNS rebinding, local API exposure, CSRF

### CSRF against local desktop services
**Meaning:** Cross-site requests tricking a browser into calling a local app's loopback API.
**Usage:** "CSRF against local services was stopped by requiring a custom header."
**Related:** localhost service security, DNS rebinding, tokens

### per-boot token (local service)
**Meaning:** A random secret generated each launch authenticating local/loopback API callers.
**Usage:** "The per-boot token lives in a user-only file with 0600 permissions."
**Related:** localhost service security, IPC security

### screen sharing / capture protection security
**Meaning:** Preventing sensitive windows from appearing in screenshots, recordings, and share pickers.
**Usage:** "Capture protection security uses display affinity for the vault window."
**Related:** display affinity, screen capture exclusion, privacy

### clipboard privacy (sensitive content)
**Meaning:** Excluding passwords/snippets from clipboard history and other apps' access.
**Usage:** "Clipboard privacy marks secrets exclude-from-history and auto-clears."
**Related:** clipboard history, secret redaction, privacy

### telemetry privacy (desktop)
**Meaning:** Minimizing/collecting only consented, redacted diagnostic data from user machines.
**Usage:** "Telemetry privacy review bans filenames and free-text by default."
**Related:** secret redaction, opt-out, diagnostics

### crash report privacy
**Meaning:** Scrubbing memory/paths/usernames from crash dumps before upload.
**Usage:** "Crash report privacy strips the dump before it leaves the laptop."
**Related:** secret redaction, minidumps, telemetry privacy

### secure window (sensitive input)
**Meaning:** A hardened prompt window (no extensions, no capture, password-manager aware) for credentials.
**Usage:** "The secure window for the master password disables autofill escapes."
**Related:** credential storage, screen capture exclusion, input fields

### password field protections (desktop)
**Meaning:** Masking, no-copy, no-autocapture handling for password inputs in native/web UIs.
**Usage:** "Password field protections block screenshots of the vault unlock."
**Related:** secure window, clipboard privacy, masking

### auto-lock (vault/session timeout)
**Meaning:** Requiring re-authentication after idle time or lock/sleep for secret-holding apps.
**Usage:** "Auto-lock after five idle minutes is our vault default."
**Related:** session lock handling, credential storage, timeouts

### lock on sleep/lock-screen
**Meaning:** Relocking secrets when the OS sleeps or the screen locks.
**Usage:** "Lock on sleep wiped keys before the lid finished closing."
**Related:** auto-lock, session lock, power events

### memory hygiene for secrets
**Meaning:** Minimizing secret lifetime in RAM and zeroing buffers after use where practical.
**Usage:** "Memory hygiene for secrets is best-effort on managed runtimes."
**Related:** secure buffers, key lifetime, redaction

### secure buffer (zero-on-free)
**Meaning:** Memory explicitly zeroed on release (SecureZeroMemory, locked pages) for key material.
**Usage:** "A secure buffer wrapper zeroes keys on drop."
**Related:** memory hygiene, DPAPI, key handling

### timing side channels (unlock checks)
**Meaning:** Leaking secrets through measurable response-time differences in comparisons.
**Usage:** "Timing side channels forced constant-time token comparison."
**Related:** cryptographic comparisons, authentication, constant-time

### constant-time comparison
**Meaning:** Byte comparison whose duration does not depend on where inputs differ.
**Usage:** "Constant-time comparison for HMACs is a two-line rule with big teeth."
**Related:** timing side channels, HMAC, verification
