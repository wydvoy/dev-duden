# Desktop Security

### code signing certificate
**Meaning:** An X.509 or Apple-issued certificate binding a publisher identity to signing keys for executables and installers.
**Usage:** "Renew the code signing certificate sixty days before it expires."
**Related:** Authenticode, Developer ID, timestamping
**Plain:** A digital ID document that ties a publisher's identity to the keys used to sign programs and installers. Computers use it to check who made the software and that it wasn't altered.
**Simple:** A sealed wax stamp on a letter shows which family sent it, and a broken seal shows someone opened it.

### Authenticode signing
**Meaning:** Microsoft's signing scheme embedding PKCS#7 signatures and countersignatures into PE files and installers.
**Usage:** "Authenticode signing runs in CI with the HSM-backed key."
**Related:** code signing certificate, signtool, timestamping
**Plain:** Microsoft's way of signing Windows programs and installers. A signature, plus an extra countersignature, is stored inside the file itself so Windows can check who published it.
**Simple:** A Windows installer carries a tamper-proof name tag inside it, so Windows can say "made by Acme Games" before running it.

### signtool
**Meaning:** Microsoft's command-line tool applying/verifying Authenticode signatures and timestamps.
**Usage:** "signtool verify proves the timestamp is inside the certificate window."
**Related:** Authenticode signing, EV certificate, verification
**Plain:** Microsoft's command-line program for adding signatures and timestamps to Windows programs, and for checking existing ones.
**Simple:** A stamping machine at the factory presses an official seal and date onto every box before it ships, and can check old seals too.

### EV code signing certificate
**Meaning:** Extended Validation certificate with hardware-token key storage and strong identity vetting.
**Usage:** "The EV code signing certificate lives on a USB token in the safe."
**Related:** OV certificate, SmartScreen, HSM
**Plain:** A code signing ID with Extended Validation: the issuer checks the company's identity thoroughly, and the secret signing key must live on special hardware, like a USB security key.
**Simple:** To get this badge, the company shows lots of official papers, and the stamp itself stays locked inside a small physical key.

### OV code signing certificate
**Meaning:** Organization Validation certificate issued with lighter vetting than EV certs.
**Usage:** "The OV code signing certificate builds reputation gradually."
**Related:** EV code signing certificate, reputation, SmartScreen
**Plain:** A code signing ID with Organization Validation: the issuer checks that the company exists, but with lighter checks than an Extended Validation certificate.
**Simple:** A badge given after checking the company is real, but with fewer papers than the top-level badge needs.

### Hardware Security Module (HSM)
**Meaning:** Tamper-resistant hardware holding signing keys so private keys never touch CI machines.
**Usage:** "The HSM signs releases; no engineer ever sees the key."
**Related:** key protection, cloud signing, EV certificate
**Plain:** A tamper-resistant device that stores secret signing keys and does the signing itself. The private keys stay inside, so build computers never hold them.
**Simple:** A locked stamping box: you slide a document in and it comes out stamped, but nobody can ever take the stamp out.

### cloud signing (keyless signing)
**Meaning:** Delegating code signing to a cloud HSM/KMS without downloadable private keys.
**Usage:** "Cloud signing satisfies auditors and kills token logistics."
**Related:** HSM, certificate, CI signing
**Plain:** Signing programs through a cloud service that keeps the private keys inside its secure hardware. The developer asks for signatures but can never download the key.
**Simple:** You send your paper to a notary office online and get it back stamped, without ever holding the stamp yourself.

### timestamp authority (RFC 3161)
**Meaning:** A trusted time-stamping service countersigning signatures so they outlive certificate expiry.
**Usage:** "The timestamp authority proves we signed before the cert expired."
**Related:** timestamping, countersignature, Authenticode
**Plain:** A trusted service that adds its own dated signature to a code signature, proving when signing happened. The signature then stays valid even after the signing certificate expires.
**Simple:** A post office stamps the date on your letter, so later everyone knows you signed it while your ID card was still valid.

### SmartScreen
**Meaning:** Windows' reputation check that warns about downloads and installers it does not know. Reputation builds up per file and per signing certificate through clean downloads, and an EV certificate no longer gives a head start.
**Usage:** "Sign every build with the same certificate, so SmartScreen reputation carries over to the next release."
**Related:** reputation, code signing, EV certificate, Mark of the Web
**Plain:** A Windows feature that shows a warning before running downloads or installers from publishers it doesn't recognize yet, based on how trusted they are.
**Simple:** You download a brand-new game from a tiny studio, and Windows pops up "Are you sure?" before letting it run.

### reputation (download reputation)
**Meaning:** Accumulated trust signals (signer age, download volume, binary hash prevalence) influencing OS warnings.
**Usage:** "Reputation is per-hash; every rebuild starts partially over."
**Related:** SmartScreen, hash reputation, cloud verdict
**Plain:** The trust a downloaded file builds up from signals like how long its signer has existed, how many people downloaded it, and how common that exact file is. Operating systems use it to decide on warnings.
**Simple:** A new food stall gets wary looks; after many happy customers, people walk straight up without hesitating.

### Mark of the Web (MOTW)
**Meaning:** The Zone.Identifier alternate data stream Windows applies to internet-downloaded files.
**Usage:** "The Mark of the Web triggers SmartScreen on our downloaded DMG-equivalent EXE."
**Related:** SmartScreen, Zone.Identifier, quarantine
**Plain:** A hidden tag Windows attaches to files downloaded from the internet. Windows and other programs check it and act more carefully with those files.
**Simple:** A file you download gets an invisible "came from the internet" sticker, so Windows asks before opening it.

### Zone.Identifier
**Meaning:** The NTFS alternate data stream storing the security zone (internet/intranet) of a file.
**Usage:** "Zone.Identifier propagates through some copy tools and not others."
**Related:** Mark of the Web, ADS, provenance
**Plain:** A hidden extra piece of data stored alongside a file on Windows drives, recording where the file came from, such as the internet or a local network.
**Simple:** A secret note stuck to the back of a photo says "downloaded from the internet", even though the photo itself looks unchanged.

### Gatekeeper
**Meaning:** macOS's launch policy enforcing Developer ID signatures and notarization for downloaded code.
**Usage:** "Gatekeeper blocked the download because the app was never notarized."
**Related:** notarization, quarantine, codesign
**Plain:** A macOS feature that checks downloaded apps before they first open. It requires them to be signed with an Apple developer ID and checked by Apple, and blocks those that aren't.
**Simple:** You download a Mac app that Apple never checked, and when you open it, your Mac refuses and shows a warning.

### notarization ticket
**Meaning:** Apple's signed approval record for a specific app build hash.
**Usage:** "Staple the notarization ticket before zipping the release."
**Related:** Gatekeeper, stapler, Developer ID
**Plain:** Apple's signed record saying it scanned and approved one specific build of an app. Each build has its own ticket, which macOS can check.
**Simple:** Each batch of cookies gets its own inspector's sticker; a new batch needs a new sticker, even with the same recipe.

### entitlements audit
**Meaning:** Reviewing declared permissions against actual usage before review or notarization.
**Usage:** "An entitlements audit removed three entitlements nobody used."
**Related:** entitlements, least privilege, review
**Plain:** Checking the list of special permissions an app asks for against what it actually uses, before submitting it for Apple's review or checks. Unused permissions get removed.
**Simple:** Before a trip, you empty your keyring and find three keys to doors you never open, so you leave them home.

### least privilege (desktop)
**Meaning:** Granting an app or helper only the permissions and lifetime it demonstrably needs.
**Usage:** "Least privilege means the helper elevates for seconds, not forever."
**Related:** entitlements audit, elevation, sandbox
**Plain:** Giving an app or its helper only the permissions it clearly needs, and only for as long as it needs them.
**Simple:** The plumber gets a key to the bathroom for one afternoon, not a key to the whole house forever.

### sandbox escape
**Meaning:** A vulnerability letting sandboxed code reach host resources beyond its entitlements.
**Usage:** "The sandbox escape came from an unrestricted Mach service name."
**Related:** sandbox, IPC security, privilege escalation
**Plain:** A flaw that lets code locked inside a restricted area reach parts of the computer it was never allowed to touch.
**Simple:** A toy in a playpen finds a loose bar and rolls out into the kitchen, where it was never supposed to go.

### sandbox profile (Seatbelt / AppContainer profile)
**Meaning:** The declarative policy (Seatbelt on macOS, AppContainer capabilities on Windows) constraining a process.
**Usage:** "Tighten the sandbox profile until the smoke tests pass."
**Related:** AppContainer, entitlements, confinement
**Plain:** A written set of rules that limits what a program may do, such as which files or network connections it may use. macOS calls this system Seatbelt; Windows uses AppContainer.
**Simple:** A babysitter's note: "Living room and kitchen only. No garage, no phone calls." The kid can play, but only within those rules.

### Flatpak sandbox
**Meaning:** Linux namespace/seccomp isolation with portals mediating host access for Flatpak apps.
**Usage:** "The Flatpak sandbox gets files only through the portal."
**Related:** portal, namespace, permission
**Plain:** Flatpak apps on Linux run walled off from the rest of the computer. To reach things like your files, they must ask through special gatekeeper services called portals.
**Simple:** The app can't rummage in your folders; it asks, and a file picker opens so you choose which photo it gets.

### Snap confinement
**Meaning:** Ubuntu Snap's AppArmor-based restriction controlled by interfaces and plugs.
**Usage:** "Strict Snap confinement broke raw device access; use classic knowingly."
**Related:** interface, plug, AppArmor
**Plain:** Ubuntu's way of limiting what a Snap app can do. Each app gets only the specific connections to the system, like the camera or network, that it has been granted.
**Simple:** A Snap app gets the network, but your webcam stays off-limits until you plug in that specific permission.

### seccomp
**Meaning:** Linux kernel filtering of system calls available to sandboxed processes.
**Usage:** "The seccomp filter blocks ptrace and friends in the renderer."
**Related:** sandbox, system-call filtering, Flatpak
**Plain:** A Linux kernel feature that limits which low-level requests to the operating system (system calls) a program is allowed to make. Blocked requests are refused.
**Simple:** A vending machine with some buttons taped over: the program can press the allowed ones, but the taped buttons do nothing.

### namespace isolation
**Meaning:** Linux PID/mount/network namespaces separating a process's view from the host's.
**Usage:** "Namespace isolation hides the host filesystem from the sandbox."
**Related:** Flatpak sandbox, mount, chroot
**Plain:** Linux can give a process its own separate view of running programs, files and network. It sees only its own bubble, not what's really on the computer.
**Simple:** A kid in a playhouse sees only the playhouse's toys and windows, unaware of the big house around it.

### IPC security
**Meaning:** Authenticating endpoints, validating payloads, and minimizing privilege across process boundaries.
**Usage:** "IPC security is where desktop apps actually get owned."
**Related:** named pipe ACL, XPC validation, D-Bus policy
**Plain:** Protecting messages sent between programs (inter-process communication): checking who sent each message, checking what it contains, and giving each side as little power as possible.
**Simple:** A guard at the door checks the delivery person's badge, opens the package to check it, and never hands over the master key.

### named pipe ACL (Windows IPC)
**Meaning:** Access-control lists on named pipes deciding which users/processes may connect.
**Usage:** "A permissive named pipe ACL let any same-user process impersonate us."
**Related:** IPC security, DACL, impersonation
**Plain:** A named pipe is a Windows channel that programs use to talk to each other. Its access list decides which users or programs are allowed to connect.
**Simple:** A walkie-talkie channel with a guest list: only people on the list can tune in and talk.

### impersonation (IPC)
**Meaning:** A server temporarily acting with the client's token: powerful and dangerous if unchecked.
**Usage:** "Impersonation without identity checks is a privilege-escalation bug farm."
**Related:** named pipe ACL, token, IPC security
**Plain:** A service temporarily acts with the permissions of the program that sent it a request. This is powerful, and dangerous if the service doesn't check who is asking.
**Simple:** A receptionist borrows your key card to fetch your file. Fine for you, but bad if they never checked it was really you.

### D-Bus policy (Linux IPC)
**Meaning:** Bus configuration rules deciding which senders may own/call names and methods.
**Usage:** "D-Bus policy must deny own-name to everyone but the helper user."
**Related:** IPC security, service activation, sender verification
**Plain:** Configuration rules for D-Bus, a Linux message system between programs. They decide which programs may claim a service name and which may call its functions.
**Simple:** A school intercom rule: only the principal can use the "Principal" button, and only teachers can call the office.

### XPC validation
**Meaning:** Checking Mach connection peer identity, entitlements, and message shape in XPC services.
**Usage:** "XPC validation rejected the connection from an unsigned helper."
**Related:** IPC security, privileged helper, auditToken
**Plain:** On macOS, a background service checks every incoming connection: who the connecting program really is, what permissions it holds, and whether each message has the expected shape.
**Simple:** A club bouncer checks your ID, your membership card, and that your order is a real menu item before letting it through.

### audit token (macOS IPC identity)
**Meaning:** Kernel-provided peer credentials for an XPC/Mach connection.
**Usage:** "Compare the audit token's code-signing identity, not whatever the client claims."
**Related:** XPC validation, code signing identity, IPC
**Plain:** Identity details about the other side of a macOS connection, supplied by the operating system's core itself rather than by the connecting program. The other side cannot fake them.
**Simple:** A courier's ID is checked by the building's own scanner, not by asking the courier their name.

### message validation (IPC boundary)
**Meaning:** Schema/range-checking every field crossing a process boundary as if hostile.
**Usage:** "Message validation at the IPC boundary saved us from a fuzzer's gift."
**Related:** IPC security, fuzzing, defense in depth
**Plain:** Checking every field of every message that arrives from another program, its type and allowed range, treating it as if it came from an enemy.
**Simple:** A bank checks every withdrawal slip: is the amount a number, is it positive, is it within limits, even from familiar customers.

### sender verification
**Meaning:** Cryptographic or OS-provided proof of which binary/user sent a message.
**Usage:** "Sender verification uses the kernel token, never a string in the payload."
**Related:** audit token, named pipe ACL, D-Bus policy
**Plain:** Proving which program or user actually sent a message, using cryptography or identity facts from the operating system rather than anything written in the message itself.
**Simple:** A letter says "From the King", but the guard checks the royal wax seal, not the signature line.

### privilege boundary (desktop)
**Meaning:** The visible line between unprivileged UI and privileged helpers/services/installers.
**Usage:** "Keep the privilege boundary tiny and put everything slick on the low side."
**Related:** privileged helper, elevation, IPC security
**Plain:** The clear line between an app's ordinary screens, which have limited power, and the special helpers, services or installers that have full system power.
**Simple:** At a theater, the audience area is open to all, but the backstage door with the lighting controls is guarded.

### privileged helper (security)
**Meaning:** A root/SYSTEM component callable by the app through a narrow, validated IPC surface.
**Usage:** "The privileged helper validates every path before touching the filesystem."
**Related:** XPC service, launch daemon, validation
**Plain:** A small part of an app that runs with full system power. The main app can only ask it to do things through a narrow, carefully checked channel.
**Simple:** A pharmacist behind the counter fetches medicine only after checking each request; customers never walk into the back.

### TOCTOU (time-of-check to time-of-use)
**Meaning:** A race where a checked resource changes between verification and use, defeating the check.
**Usage:** "The TOCTOU race let a symlink swap the file after validation."
**Related:** symlink attacks, race conditions, secure temp
**Plain:** A timing problem: a program checks something, like a file, then uses it a moment later. If it changes in between, the check no longer protects anything.
**Simple:** A guard checks a box and finds toys, turns away, and someone swaps it for another box before it's loaded.

### symlink attack
**Meaning:** Redirecting a privileged operation through a planted symbolic link to an unintended target.
**Usage:** "The symlink attack targeted our predictable temp filename."
**Related:** TOCTOU, secure temp, path validation
**Plain:** Someone plants a shortcut (a symbolic link) where a powerful program will write or read a file, so the program acts on a different file than intended.
**Simple:** The mail carrier delivers to "Box 5", but someone relabeled a different box "Box 5", so the mail lands in the wrong one.

### path canonicalization (security)
**Meaning:** Resolving .., symlinks, and case/Unicode tricks to a true absolute path before authorization.
**Usage:** "Path canonicalization must happen before the allow-list check."
**Related:** TOCTOU, symlink attack, allow-list
**Plain:** Turning a file path into its one true, full form, resolving shortcuts, ".." steps, and letter-case or character tricks, before checking whether access is allowed.
**Simple:** "Upstairs, then back down, then into the kitchen" is simplified to just "kitchen" before deciding whether you may go there.

### allow-list (IPC/filesystem)
**Meaning:** An explicit whitelist of permitted commands, paths, or senders at a trust boundary.
**Usage:** "An allow-list of exact paths beat any clever pattern matching."
**Related:** message validation, canonicalization, IPC
**Plain:** An explicit list of exactly which commands, file paths or senders are permitted where trust changes. Anything not on the list is refused.
**Simple:** A party with a guest list: if your name isn't written there, you don't get in, no matter what you say.

### DPAPI (Data Protection API)
**Meaning:** Windows' per-user (or machine) cryptographic protection for secrets tied to user credentials.
**Usage:** "DPAPI-encrypt tokens so only this user's profile can decrypt them."
**Related:** CryptProtectData, credential storage, per-user
**Plain:** A Windows feature that encrypts secrets so they are tied to a user's login, or to the whole machine. Only that user, or that machine, can unlock them again.
**Simple:** You lock a diary with a lock that opens only when you are signed into your own account on your own computer.

### CryptProtectData
**Meaning:** The DPAPI function encrypting blobs for the current user, optionally with entropy and machine scope.
**Usage:** "CryptProtectData with extra entropy binds the blob to our app too."
**Related:** DPAPI, blob encryption, machine scope
**Plain:** The Windows function that encrypts data for the current user. It can optionally add an extra secret value, or tie the data to the whole machine instead.
**Simple:** You lock a box with your own key, plus an extra code only your app knows, so both are needed to open it.

### machine-scope DPAPI
**Meaning:** DPAPI protection decryptable by any Windows process on the same machine, wider than per-user.
**Usage:** "Machine-scope DPAPI is a convenience, not confidentiality."
**Related:** DPAPI, CryptProtectData, threat model
**Plain:** Windows protection that ties encrypted data to the computer rather than to one user. Any program on that computer can unlock it, so it protects less.
**Simple:** A box locked to the house: anyone living there can open it, not just you.

### Keychain (macOS)
**Meaning:** Apple's per-user credential store with ACLs by signing identity, used via Security.framework.
**Usage:** "Store refresh tokens in Keychain with access restricted to our signing identity."
**Related:** credential storage, SecItem, keychain ACL
**Plain:** Apple's per-user password and key store. Each stored secret has rules saying which apps, identified by their signatures, may read it.
**Simple:** Your Mac keeps your app's password in a locked drawer that only that exact app, with its signature, can open.

### SecItem (Keychain item API)
**Meaning:** Security.framework's generic password/certificate item CRUD for Keychain storage.
**Usage:** "SecItemAdd with kSecAttrAccessibleWhenUnlocked is our default."
**Related:** Keychain, credential storage, accessible attribute
**Plain:** Apple's functions for adding, finding, updating and deleting passwords, certificates and keys stored in the Keychain.
**Simple:** An app tells the Mac's password drawer: "store this," "find that," "change this one," or "throw that away."

### keychain ACL
**Meaning:** Per-item list of trusted applications/code identities allowed to access a Keychain secret.
**Usage:** "A stale keychain ACL prompted users on every dev build."
**Related:** Keychain, signing identity, prompts
**Plain:** A list attached to each stored Keychain secret, naming the apps or code identities trusted to read it. Others must ask permission.
**Simple:** A locker with a list on the door: only the named apps may open it; anyone else makes the computer ask you first.

### Secret Service (Linux)
**Meaning:** The freedesktop D-Bus API (GNOME Keyring/KWallet) for secret storage on Linux desktops.
**Usage:** "Secret Service is the Linux answer to Keychain and DPAPI."
**Related:** credential storage, libsecret, KWallet
**Plain:** A shared Linux standard that apps use to store passwords and secrets in the desktop's password manager, such as GNOME Keyring or KWallet.
**Simple:** On Linux, your email app hands its password to the desktop's built-in password safe instead of writing it in a text file.

### libsecret
**Meaning:** GNOME's client library for the Secret Service D-Bus API.
**Usage:** "libsecret stores tokens in the login keyring."
**Related:** Secret Service, credential storage, schema
**Plain:** GNOME's code library that apps use to store and fetch secrets through the Linux Secret Service.
**Simple:** An app uses a ready-made helper to drop its login token into your Linux password safe and pick it up later.

### Windows Credential Manager
**Meaning:** Windows' vault UI/API for generic credentials and certificates per user.
**Usage:** "Windows Credential Manager keeps the API key out of our config files."
**Related:** DPAPI, CredWrite, credential storage
**Plain:** Windows' built-in vault, with both a settings screen and functions for apps, that stores each user's saved logins and certificates.
**Simple:** Your Windows computer keeps a locked list of saved logins, so your app remembers its password without writing it in a file.

### CredWrite / vault API
**Meaning:** Win32 Credential Manager functions persisting and retrieving named secrets.
**Usage:** "CredWrite with a target name per account avoids collisions."
**Related:** Windows Credential Manager, DPAPI, secrets
**Plain:** Windows functions that save named secrets into Credential Manager and read them back later.
**Simple:** An app saves a password under the label "Work account" and later asks for "Work account" to get it back.

### secure enclave (macOS)
**Meaning:** Apple's isolated coprocessor protecting keys so even the kernel cannot extract them.
**Usage:** "Secure Enclave-backed keys never leave the chip."
**Related:** Keychain, Touch ID, key protection
**Plain:** A separate, walled-off chip in Apple devices that protects secret keys. Not even the core of the operating system can pull those keys out.
**Simple:** A safe built into a wall: it can stamp things for you, but the stamp itself can never be removed.

### Windows Hello integration
**Meaning:** Platform authenticator (biometric/PIN) bound keys for unlocking app secrets and sign-in.
**Usage:** "Windows Hello integration gates secret decryption behind presence."
**Related:** passkeys, WebAuthn, credential storage
**Plain:** An app uses Windows Hello, the face, fingerprint or PIN sign-in, to unlock its stored secrets or sign the user in, using keys tied to that device.
**Simple:** Your password app opens only after your laptop recognizes your face.

### Touch ID / biometric unlock (keychain)
**Meaning:** Biometric-gated Keychain access for secrets on macOS/iOS.
**Usage:** "Touch ID unlock is a user-presence check, not encryption by itself."
**Related:** Keychain, Secure Enclave, LAContext
**Plain:** On Mac or iPhone, a stored secret in the Keychain can be set so a fingerprint or face check is needed before an app can read it.
**Simple:** Your saved bank password appears only after you press your finger on the laptop's sensor.

### LAContext (LocalAuthentication)
**Meaning:** Apple's API evaluating biometric/password policies for protected operations.
**Usage:** "LAContext with deviceOwnerAuthentication is our fallback policy."
**Related:** Touch ID, biometric unlock, Keychain
**Plain:** Apple's feature that asks the user to prove who they are, with a fingerprint, face or password, before an app performs a protected action.
**Simple:** Before showing your hidden photos, the app asks for your fingerprint, and if that fails, your password.

### credential vaulting principles
**Meaning:** Storing secrets only in OS vaults, minimizing copies in memory/logs, and rotating on compromise.
**Usage:** "Credential vaulting principles ban secrets in config files, full stop."
**Related:** DPAPI, Keychain, Secret Service
**Plain:** Rules for handling secrets: keep them only in the operating system's vault, keep as few copies as possible in memory or logs, and replace them if they leak.
**Simple:** Keep the house key in the safe, never tape copies around, and change the locks if one goes missing.

### secret redaction (logs)
**Meaning:** Automatically scrubbing tokens/passwords/PII from logs, dumps, and telemetry before they leave.
**Usage:** "Secret redaction caught a session cookie in the debug log."
**Related:** logging hygiene, telemetry privacy, dumps
**Plain:** Automatically removing passwords, tokens and personal details from logs, crash reports and usage data before they leave the computer.
**Simple:** Before a crash report is sent, every password in it is swapped for "*****", like blacking out lines in a letter.

### secure delete / shredding expectations
**Meaning:** The limits of overwriting files on SSDs/COW filesystems versus crypto-erasure of keys.
**Usage:** "Secure delete on flash is theater; wipe the key instead."
**Related:** encryption at rest, key destruction, SSD trim
**Plain:** Overwriting a file may not truly erase it on modern drives that keep old copies. Destroying the encryption key that locked the data is often the more reliable way to make it unreadable.
**Simple:** Scribbling over a page doesn't help if the notebook keeps photocopies; burning the only key to the locked notebook does.

### encryption at rest (app data)
**Meaning:** Encrypting stored app data with keys in an OS vault so files alone are useless.
**Usage:** "Encryption at rest uses a per-install key wrapped by DPAPI/Keychain."
**Related:** DPAPI, Keychain, key wrapping
**Plain:** An app scrambles the data it saves on disk, keeping the unlocking key in the operating system's vault. Copying the files alone gives a thief nothing readable.
**Simple:** A thief copies your app's saved notes, but they're just gibberish without the key locked in your computer's safe.

### key wrapping (data key)
**Meaning:** Encrypting a data-encryption key with a vault/HSM-held key-encryption key.
**Usage:** "Key wrapping lets us rotate the master without re-encrypting gigabytes."
**Related:** encryption at rest, DEK/KEK, rotation
**Plain:** The key that encrypts the data is itself encrypted with a second key kept in a vault or secure hardware. Changing that second key doesn't require re-encrypting all the data.
**Simple:** You keep the house key in a lockbox. Changing the lockbox's code is easy; you don't have to change every door lock.

### plugin sandboxing
**Meaning:** Running third-party plugins in restricted processes with capability APIs instead of in-process trust.
**Usage:** "Plugin sandboxing ended the era of plugins crashing the host."
**Related:** sandboxed plugins, capability API, IPC
**Plain:** Running add-ons from other developers in separate, restricted processes. They get only specific permitted abilities instead of being trusted inside the main app.
**Simple:** Guest chefs cook in a separate food truck with only the ingredients you hand them, not in your main kitchen.

### sandboxed plugins
**Meaning:** Out-of-process plugins reached through validated IPC with allow-listed operations.
**Usage:** "Sandboxed plugins get filesystem access only through the picker broker."
**Related:** plugin sandboxing, IPC security, capability
**Plain:** Add-ons that run in their own separate process. The main app talks to them only through checked messages, and only allows operations from an approved list.
**Simple:** An add-on wants a file, so it asks, and you pick the file in a window; it never rummages through your folders itself.

### capability-based plugin API
**Meaning:** Granting plugins unforgeable capability objects for specific resources rather than ambient authority.
**Usage:** "A capability-based plugin API replaced global file access."
**Related:** sandboxed plugins, entitlements, portals
**Plain:** Instead of giving add-ons general access to everything, the app hands each one specific, unfakeable permission tokens, each for a single resource.
**Simple:** Instead of a master key, the add-on gets one key that opens only the "Exports" folder.

### in-process plugin risk
**Meaning:** The crash/security coupling of loading third-party code into the host address space.
**Usage:** "In-process plugin risk is why one bad codec took down the editor."
**Related:** plugin sandboxing, DLL loading, stability
**Plain:** Loading another developer's add-on into the main app's own memory ties them together: if the add-on crashes or is malicious, the whole app is affected.
**Simple:** One faulty video add-on crashes, and the whole video editor closes, taking your unsaved project with it.

### DLL search order hijacking
**Meaning:** Planting a malicious DLL where the loader finds it before the legitimate one.
**Usage:** "DLL search order hijacking came from loading from the app directory."
**Related:** DLL planting, SetDllDirectory, known folders
**Plain:** Windows looks for a program's code libraries (DLL files) in several folders in order. An attacker places a harmful file with the same name in a folder searched earlier.
**Simple:** You ask for "the red folder" and grab the first one you see, but someone left a fake red folder on the closer shelf.

### DLL planting
**Meaning:** Exploiting writable directories or relative load paths to plant a trojan library.
**Usage:** "DLL planting fixed by absolute paths and safe directories."
**Related:** DLL search order hijacking, code loading
**Plain:** Placing a harmful code library where a program will load it, by using folders anyone can write to or library paths given only partly.
**Simple:** Someone slips a fake recipe card into the kitchen's unlocked drawer, and the cook uses it because it has the right name.

### dynamic library loading safety
**Meaning:** Loading libraries by absolute, signed paths with LOAD_LIBRARY_SEARCH flags and verification.
**Usage:** "Dynamic library loading safety is a release checklist item."
**Related:** library validation, DLL planting, rpath
**Plain:** Loading code libraries only from full, exact locations, using Windows' safer search settings, and checking their signatures before use.
**Simple:** The cook only uses recipe cards from the locked binder, on the exact page, with the head chef's signature.

### embedded browser security (webview)
**Meaning:** Hardening webviews (disabling nodeIntegration, remote module, unsafe navigation) against hostile content.
**Usage:** "Embedded browser security treats every loaded page as hostile."
**Related:** contextIsolation, sandbox renderer, navigation policy
**Plain:** Locking down the browser window inside a desktop app, such as turning off system access and unsafe navigation, so harmful web content can't do damage.
**Simple:** The app's built-in web window is treated like a stranger's letter: read it, but never let it touch the house keys.

### navigation policy (webview)
**Meaning:** Rules deciding which URLs a webview may load/open externally versus block.
**Usage:** "Navigation policy sends http links to the system browser."
**Related:** webview security, will-navigate, external open
**Plain:** Rules deciding which web addresses a browser window inside an app may load itself, which should open in the regular browser, and which are blocked.
**Simple:** Click a help link inside the app and it opens in your usual browser; a strange link just doesn't open.

### will-navigate interception
**Meaning:** The webview callback to allow, redirect, or externalize navigations before they occur.
**Usage:** "will-navigate interception stops drive-by downloads in support docs."
**Related:** navigation policy, webContents, security
**Plain:** A check that runs just before an app's built-in browser window moves to a new web page. The app can allow the move, redirect it, or open the page in the regular browser instead.
**Simple:** The app's window is about to open a new address. A guard checks it first, then lets it load or sends it to your browser.

### openExternal allow-list
**Meaning:** Restricting shell.openExternal to approved schemes/hosts from renderer content.
**Usage:** "The openExternal allow-list blocks file:// and javascript: URLs."
**Related:** shell module, navigation policy, IPC
**Plain:** Limiting which kinds of links a web page inside an Electron app may open through the operating system, allowing only approved address types or websites.
**Simple:** The app opens normal website links in your browser, but refuses links that would launch files or run code on your computer.

### remote content trust
**Meaning:** Deciding how much privilege downloaded HTML/JS/media inside the app may wield.
**Usage:** "Remote content trust is zero; everything privileged stays in preload."
**Related:** embedded browser security, sandbox renderer, CSP
**Plain:** Deciding how much power downloaded web pages, scripts or media shown inside an app should have. Often the answer is none.
**Simple:** A guest reading your fridge note can read it, but can't use it to unlock your front door.

### Content Security Policy (desktop webview)
**Meaning:** CSP headers/meta restricting scripts, frames, and connections inside bundled web UI.
**Usage:** "A strict Content Security Policy in the webview killed the XSS chain."
**Related:** embedded browser security, XSS, remote content
**Plain:** Rules attached to an app's built-in web screens that limit which code may run, which embedded frames may load and which servers the screen may contact.
**Simple:** A theater has a printed list of approved performers. Anyone not on the list is stopped at the stage door and never performs.

### XSS in desktop webview
**Meaning:** Cross-site scripting in an embedded renderer escalating to native code execution.
**Usage:** "XSS in a desktop webview is an RCE with extra steps."
**Related:** Content Security Policy, contextIsolation, sandbox
**Plain:** Harmful script sneaks into a web page shown inside a desktop app. Because the app can reach the computer, the attack may go beyond the page and run programs.
**Simple:** A sneaky message in a chat app runs hidden instructions that reach past the chat and start programs on your computer.

### markdown rendering XSS
**Meaning:** Script injection via chat/markdown/doc rendering inside a privileged webview.
**Usage:** "Markdown rendering XSS came from raw HTML passthrough."
**Related:** XSS in desktop webview, sanitization, renderer
**Plain:** Harmful script sneaks in through formatted text, like chat messages, notes or documents, when it is turned into a display inside a powerful app window.
**Simple:** Someone sends a cute note with a hidden trick inside, and showing it makes the app run their instructions.

### HTML sanitization
**Meaning:** Parsing and allow-listing rendered HTML to strip scripts, handlers, and dangerous URLs.
**Usage:** "HTML sanitization with a strict allow-list is mandatory for notes."
**Related:** markdown rendering XSS, DOMPurify, CSP
**Plain:** Reading web content and keeping only approved parts, removing scripts, hidden event triggers and dangerous links before it is shown.
**Simple:** Before posting a visitor's note on the board, you cut out anything that isn't plain words and safe pictures.

### deep link validation
**Meaning:** Authenticating and range-checking URL parameters before acting on them.
**Usage:** "Deep link validation rejects tokens in URLs and oversized payloads."
**Related:** protocol handler, injection, IPC security
**Plain:** Checking that values in a link that opens an app are genuine and within expected limits before the app acts on them.
**Simple:** A link opens your game to "level 5". The game checks level 5 exists before loading, and ignores "level 9999999".

### argument injection (desktop launch)
**Meaning:** Attacker-controlled launch args smuggling flags that alter privileged behavior.
**Usage:** "Argument injection via crafted file paths is a classic launcher bug."
**Related:** argv handling, activation, validation
**Plain:** An attacker sneaks extra options into the information an app receives when it starts, changing what the app does with its special powers.
**Simple:** A file named like an instruction gets opened, and the app reads part of the name as "turn off safety checks".

### file path injection (IPC)
**Meaning:** Passing unvalidated paths across IPC to reach arbitrary files.
**Usage:** "File path injection through the helper IPC was our worst audit finding."
**Related:** path canonicalization, allow-list, IPC security
**Plain:** One part of an app passes another part a file location without checking it. A crafted location can then reach files the app was never meant to touch.
**Simple:** A note to the stockroom says 'fetch box four', but someone changed it to 'the manager's safe', and the worker never checks.

### updater signature bypass
**Meaning:** Any flaw (unsigned fallback, TLS-only trust, missing hash) letting fake updates install.
**Usage:** "An updater signature bypass is a remote-code-execution feature."
**Related:** signing update packages, signature verification, supply chain
**Plain:** A flaw in an app's updater, such as accepting unsigned files or skipping a fingerprint check, lets a fake update install as if it were real.
**Simple:** A delivery robot accepts any box with a company sticker, even a homemade one, and carries a fake package straight inside.

### insecure update fallback
**Meaning:** Silently downgrading verification (full unsigned package, http) when checks fail.
**Usage:** "Insecure update fallback turned one CDN hiccup into a warning case."
**Related:** updater signature bypass, fail closed, rollback
**Plain:** When an updater's safety checks fail, it quietly switches to a weaker method, like an unchecked download, instead of stopping. A small failure becomes an opening for fake updates.
**Simple:** The badge scanner at the door breaks, so the guard just waves everyone in without checking anything.

### fail closed (security)
**Meaning:** Denying access/install/startup when verification cannot be positively completed.
**Usage:** "Fail closed: no signature, no install, no exceptions."
**Related:** insecure update fallback, verification, default deny
**Plain:** When a safety check cannot be completed successfully, the software refuses to continue, blocking the install, access or startup instead of assuming everything is fine.
**Simple:** A vault's lock loses power and stays shut, so nobody gets in until it works again.

### supply chain signing (desktop releases)
**Meaning:** Signing source-to-artifact provenance (reproducible builds, SBOMs, attestations) for releases.
**Usage:** "Supply chain signing proves CI built exactly this binary."
**Related:** code signing, SBOM, provenance
**Plain:** A release is signed together with a record of how it was made, from source code to finished file, so anyone can check where it came from.
**Simple:** A honey jar carries a sealed label naming the farm, hive and bottling day, stamped by the farm itself.

### SBOM (software bill of materials)
**Meaning:** An inventory of components/licenses in a release for audit and vulnerability response.
**Usage:** "The SBOM told us which builds embedded the vulnerable library."
**Related:** supply chain signing, dependencies, provenance
**Plain:** A list of every outside part and its license inside a software release. When a part turns out to be unsafe, teams can quickly see which releases contain it.
**Simple:** A cereal box lists every ingredient, so when one supplier's oats are recalled, the store knows exactly which boxes to pull.

### dependency confusion (desktop builds)
**Meaning:** Attack where public registries serve a same-named package shadowing private ones.
**Usage:** "Dependency confusion is why lockfiles and scoped registries exist."
**Related:** supply chain, package registries, lockfile
**Plain:** An attacker publishes a public package with the same name as a company's private one, and the build tools grab the public impostor instead of the real one.
**Simple:** Your office orders 'Blue Pens' from its own closet, but a stranger's identically labeled box at the front desk gets used instead.

### lockfile (reproducible deps)
**Meaning:** A pinned dependency graph ensuring identical builds across machines and time.
**Usage:** "The lockfile is signed; drift fails the release build."
**Related:** supply chain signing, reproducibility, dependencies
**Plain:** A file recording the exact version of every outside part a project uses, so builds on any machine, now or later, use exactly the same versions.
**Simple:** A recipe card names the exact flour brand and bag, not just 'flour', so every baker's cake comes out the same.

### reproducible build
**Meaning:** A build producing bit-identical artifacts from identical inputs, enabling third-party verification.
**Usage:** "Reproducible build checks are part of our release gate."
**Related:** supply chain signing, SBOM, determinism
**Plain:** Building the same source code with the same inputs produces exactly the same file every time, bit for bit. Outsiders can rebuild it themselves to confirm a release matches.
**Simple:** Two friends follow the same Lego instructions with the same bricks and get identical models, so each can check the other's.

### binary transparency (release log)
**Meaning:** Public append-only logs of signed releases enabling detection of unauthorized builds.
**Usage:** "Binary transparency turns a stolen key into a visible incident."
**Related:** supply chain signing, Rekor, provenance
**Plain:** Every signed release is recorded in a public log that can only be added to, never edited. A release missing from the log stands out as possibly unauthorized.
**Simple:** Every trophy the club awards is written in a public ledger; a trophy with no ledger entry is obviously fake.

### code signing key compromise
**Meaning:** Theft/misuse of a signing key requiring revocation, re-signing, and trust-store updates.
**Usage:** "Code signing key compromise means every artifact's trust is questioned."
**Related:** key rotation, revocation, incident response
**Plain:** The secret key a company uses to sign its software is stolen or misused. The company must cancel it, re-sign releases with a new key, and update which keys computers trust.
**Simple:** Someone steals the company's official stamp, so every stamped letter is doubted until a new stamp replaces it.

### certificate revocation (signing)
**Meaning:** Blacklisting a compromised signing certificate via CRL/OCSP so signatures stop validating.
**Usage:** "Certificate revocation finally killed the attackers' signed malware."
**Related:** OCSP, CRL, key compromise
**Plain:** A compromised signing certificate is put on a public blocklist, so computers that check the list stop accepting signatures made with it.
**Simple:** A stolen library card is reported, and from then on the scanner rejects it at every branch.

### OCSP stapling (signing verification)
**Meaning:** Embedding a fresh revocation status proof in signatures for offline/fast validation.
**Usage:** "OCSP stapling keeps verification working on planes."
**Related:** certificate revocation, timestamping, validation
**Plain:** A recent proof that a certificate has not been cancelled is attached to the signature itself, so computers can check it quickly, even offline, without asking anyone.
**Simple:** Your ticket carries a freshly dated 'still valid' stamp, so the guard can accept it without phoning the office.

### trust store (OS root/signing trust)
**Meaning:** The OS/vendor-managed set of trusted roots and publishers governing signature acceptance.
**Usage:** "Never ship our own trust store hacks; use the platform one."
**Related:** certificate chain, SmartScreen, Gatekeeper
**Plain:** A list, kept by the operating system or a vendor, of the top-level authorities and publishers it trusts. Signatures are accepted only if they trace back to something on it.
**Simple:** A school's front desk keeps an approved list of adults; only people on it can pick up children.

### certificate chain validation
**Meaning:** Verifying a signature climbs to a trusted root through intermediates without gaps.
**Usage:** "Certificate chain validation failed on the cross-signed intermediate."
**Related:** trust store, Authenticode, intermediates
**Plain:** Checking that a signature links step by step, through in-between certificates, up to a trusted top-level certificate, with no missing links.
**Simple:** A note from Sam is vouched for by Sam's boss, who is vouched for by the principal you trust. One missing note breaks it.

### intermediate certificate
**Meaning:** A CA certificate bridging end-entity signing certs to a trusted root.
**Usage:** "Bundle the intermediate certificate or mobile verifiers reject us."
**Related:** certificate chain validation, root CA
**Plain:** A certificate from a certificate authority that sits between the certificate used for signing and the trusted top-level one, linking the two.
**Simple:** You don't know the new hire, but your trusted manager introduces them, so you accept the new hire's word.

### self-signed certificate (desktop signing)
**Meaning:** A certificate signed by its own key, trusted only where explicitly pinned: never for public trust.
**Usage:** "Self-signed certificates are fine for dev, fatal for release trust."
**Related:** trust store, pinning, code signing certificate
**Plain:** A certificate vouched for only by its own key. Computers trust it only where someone deliberately added it, so it never earns trust from the general public.
**Simple:** You write yourself a reference letter. Your mom might accept it, but no employer will.

### certificate pinning (update servers)
**Meaning:** Binding an updater to expected server certificates/keys beyond CA validation.
**Usage:** "Certificate pinning stopped the corporate-proxy MITM on updates."
**Related:** trust store, TLS, updater security
**Plain:** An updater is built to expect specific server certificates or keys, rejecting any other server, even one that ordinary certificate checks would accept.
**Simple:** Your door only opens for the one mail carrier whose face it memorized, not anyone wearing a postal uniform.

### TLS verification (updater)
**Meaning:** Proper chain/hostname/expiry validation for update and telemetry endpoints.
**Usage:** "TLS verification failures must fail closed, never prompt-to-continue."
**Related:** certificate pinning, fail closed, update server
**Plain:** The updater properly checks a server's secure connection, confirming the certificate chain, the server's name and the expiry date before trusting update or diagnostic servers.
**Simple:** Before handing over a parcel, you check the courier's badge, that it names the right company, and that it hasn't expired.

### mixed content (desktop webview)
**Meaning:** Loading http/insecure resources inside an https/secure webview context.
**Usage:** "Mixed content rules blocked the tracking pixel in the help pages."
**Related:** CSP, embedded browser security, navigation policy
**Plain:** A secure page shown inside a desktop app loads some pieces, like images or scripts, over an unencrypted connection, weakening the page's protection.
**Simple:** A sealed envelope arrives, but one page inside was sent as an open postcard anyone could read or swap.

### local file access from web content
**Meaning:** Preventing remote web content from reading local files via file://, path traversal, or IPC.
**Usage:** "Local file access from web content is the bug class we fuzz hardest."
**Related:** path canonicalization, IPC security, webview
**Plain:** Stopping web pages from the internet, shown inside a desktop app, from reading files on your computer, whether through file links, tricky folder paths or messages to other app parts.
**Simple:** A video call guest can see your living room but can't reach through the screen and open your desk drawers.

### drag-drop file injection
**Meaning:** Attack via crafted drops (shortcut/.lnk, oversized paths) tricking the app into opening targets.
**Usage:** "Drag-drop file injection hid an .lnk inside a folder drop."
**Related:** drag and drop, shortcut parsing, validation
**Plain:** An attack using specially made dropped items, like shortcut files or extremely long file paths, that trick an app into opening something other than what the user expected.
**Simple:** You drag a folder of photos into an app, but one 'photo' is secretly a shortcut that launches a hidden program.

### shortcut (.lnk) parsing risk
**Meaning:** Shell-link parsing revealing executables/arguments disguised as documents.
**Usage:** "Shortcut parsing risk is why we sniff targets before opening."
**Related:** shell link, drag-drop file injection, file association
**Plain:** A Windows shortcut file can look like a document while actually pointing to a program and its settings. Reading the shortcut reveals what it would really run.
**Simple:** A box labeled 'Birthday Card' actually holds a remote control that switches on your oven.

### archive extraction safety (Zip Slip)
**Meaning:** Preventing malicious archives from writing outside the extraction directory (Zip Slip/traversal).
**Usage:** "Archive extraction safety canonicalizes every entry path."
**Related:** path canonicalization, Zip Slip, updates
**Plain:** Making sure that unpacking a compressed archive can only write files inside the chosen folder, blocking crafted entries that try to land somewhere else.
**Simple:** Unpacking a moving box, you check that every item belongs in the kitchen before placing it, whatever its label says.

### Zip Slip
**Meaning:** Archive entries with ../ traversal escaping the destination during extraction.
**Usage:** "Zip Slip in plugin packages was fixed by rejecting absolute entries."
**Related:** archive extraction safety, path traversal
**Plain:** Entries inside an archive have names containing '../' (go up a folder), so during unpacking their files escape the target folder and land elsewhere.
**Simple:** A parcel label says 'closet, then out the back door, into the neighbor's garage', and the mover obeys.

### path traversal (desktop)
**Meaning:** ../ or encoded variants escaping intended directories in file/open/save flows.
**Usage:** "Path traversal via deep-link filenames reached the home directory."
**Related:** canonicalization, deep link validation, allow-list
**Plain:** A file name containing '../' (go up a folder), or a disguised version of it, lets an open or save action escape the folder it was supposed to stay in.
**Simple:** An app should save only into your Photos folder, but a crafted name slips the picture into a system folder instead.

### privilege escalation via helper (desktop)
**Meaning:** Using a privileged helper's IPC bug to gain root/SYSTEM from the user context.
**Usage:** "Privilege escalation via helper is the audit's scariest category."
**Related:** privileged helper, IPC security, TOCTOU
**Plain:** A helper program running with full system power has a bug in how it handles messages, letting an ordinary user gain that same full power.
**Simple:** A janitor with master keys opens any door when handed a note, so a visitor writes one for the server room.

### confused deputy (helper IPC)
**Meaning:** A privileged component tricked into misusing its authority on an attacker's behalf.
**Usage:** "The helper was a confused deputy for anyone who could call its port."
**Related:** privilege boundary, sender verification, IPC
**Plain:** A trusted component with special powers is tricked into using them for someone who shouldn't have them, because it doesn't check who is really asking.
**Simple:** A receptionist with the key opens the boss's office because a stranger said 'the boss wants you to'.

### ambient authority (desktop IPC)
**Meaning:** Power a component wields merely by being reachable, without explicit capability checks.
**Usage:** "Ambient authority in the local API let any app drive the recorder."
**Related:** confused deputy, capability-based plugin API
**Plain:** A component's power comes simply from being reachable: anything that can contact it can use it, without being checked for explicit permission.
**Simple:** Any guest who finds the house intercom can tell the smart lock to open; nobody asks who's talking.

### local API exposure (desktop to web)
**Meaning:** Loopback/IPC services callable by browsers or other local apps that must authenticate strictly.
**Usage:** "Local API exposure turned a web page into a remote control."
**Related:** localhost service security, DNS rebinding, tokens
**Plain:** A desktop app runs a service on the computer that websites or other apps can call. It must check callers strictly, or outsiders can control the app.
**Simple:** A music app accepts commands on your laptop, and a random website you visit starts skipping your songs.

### DNS rebinding (localhost service attack)
**Meaning:** A website resolving its domain to 127.0.0.1 to call local services from the browser.
**Usage:** "DNS rebinding protection checks Host headers and requires a token."
**Related:** local API exposure, localhost service security
**Plain:** A website's name is secretly re-pointed to your own computer, so your browser lets that site's code send requests to services running on your machine.
**Simple:** A club badge is secretly re-labeled with your home address, so the club's messenger walks into your house believing it is still at the club.

### localhost service security
**Meaning:** Authenticating, origin-checking, and token-protecting loopback servers shipped in desktop apps.
**Usage:** "Localhost service security means a random per-boot token, always."
**Related:** DNS rebinding, local API exposure, CSRF
**Plain:** Protecting small servers that desktop apps run on your own computer by checking who is calling, which website a request came from, and requiring a secret token.
**Simple:** Your home intercom only obeys someone who knows today's secret word and is calling from inside the house.

### CSRF against local desktop services
**Meaning:** Cross-site requests tricking a browser into calling a local app's loopback API.
**Usage:** "CSRF against local services was stopped by requiring a custom header."
**Related:** localhost service security, DNS rebinding, tokens
**Plain:** A website secretly makes your browser send a request to an app's service running on your own computer, and the app acts as though you asked.
**Simple:** A web page you're reading quietly tells your photo app to delete an album, and the app obeys.

### per-boot token (local service)
**Meaning:** A random secret generated each launch authenticating local/loopback API callers.
**Usage:** "The per-boot token lives in a user-only file with 0600 permissions."
**Related:** localhost service security, IPC security
**Plain:** Each time an app starts, it creates a fresh random secret. Callers of its local service must present that secret to be accepted.
**Simple:** Every morning the clubhouse picks a new password and writes it where only members can see it.

### screen sharing / capture protection security
**Meaning:** Preventing sensitive windows from appearing in screenshots, recordings, and share pickers.
**Usage:** "Capture protection security uses display affinity for the vault window."
**Related:** display affinity, screen capture exclusion, privacy
**Plain:** Keeping sensitive windows out of screenshots, screen recordings, and the window picker used when sharing your screen.
**Simple:** During a video call you share your screen, but your banking window shows up as a black box.

### clipboard privacy (sensitive content)
**Meaning:** Excluding passwords/snippets from clipboard history and other apps' access.
**Usage:** "Clipboard privacy marks secrets exclude-from-history and auto-clears."
**Related:** clipboard history, secret redaction, privacy
**Plain:** Keeping copied passwords and private snippets out of the clipboard history and away from other apps that can read what you copied.
**Simple:** You copy a password to paste it, and it never shows up in your copy history for other apps to peek at.

### telemetry privacy (desktop)
**Meaning:** Minimizing/collecting only consented, redacted diagnostic data from user machines.
**Usage:** "Telemetry privacy review bans filenames and free-text by default."
**Related:** secret redaction, opt-out, diagnostics
**Plain:** Collecting only the diagnostic data that is needed from users' computers, only with their consent, and with personal details removed before sending.
**Simple:** An app reports 'the save button crashed' but never sends your file names or what you typed.

### crash report privacy
**Meaning:** Scrubbing memory/paths/usernames from crash dumps before upload.
**Usage:** "Crash report privacy strips the dump before it leaves the laptop."
**Related:** secret redaction, minidumps, telemetry privacy
**Plain:** Removing memory contents, file locations and usernames from a crash report before it is uploaded to the developers.
**Simple:** Your game crashes and sends a report, but first it blacks out your name and personal notes.

### secure window (sensitive input)
**Meaning:** A hardened prompt window (no extensions, no capture, password-manager aware) for credentials.
**Usage:** "The secure window for the master password disables autofill escapes."
**Related:** credential storage, screen capture exclusion, input fields
**Plain:** A specially protected window for entering passwords and similar secrets, blocking add-ons and screen capture while still working with password managers.
**Simple:** Unlocking your password vault, a special box appears that screenshots can't capture and add-ons can't peek into.

### password field protections (desktop)
**Meaning:** Masking, no-copy, no-autocapture handling for password inputs in native/web UIs.
**Usage:** "Password field protections block screenshots of the vault unlock."
**Related:** secure window, clipboard privacy, masking
**Plain:** Special handling for password boxes in apps: hiding the characters, blocking copying, and stopping the typed text from being captured automatically.
**Simple:** You type your password and see only dots, and pressing copy does nothing.

### auto-lock (vault/session timeout)
**Meaning:** Requiring re-authentication after idle time or lock/sleep for secret-holding apps.
**Usage:** "Auto-lock after five idle minutes is our vault default."
**Related:** session lock handling, credential storage, timeouts
**Plain:** An app holding secrets asks you to sign in again after a period of inactivity, or when the computer locks or sleeps.
**Simple:** You leave your password app open and go for coffee; when you return, it asks for your master password again.

### lock on sleep/lock-screen
**Meaning:** Relocking secrets when the OS sleeps or the screen locks.
**Usage:** "Lock on sleep wiped keys before the lid finished closing."
**Related:** auto-lock, session lock, power events
**Plain:** An app holding secrets locks them away again as soon as the computer goes to sleep or the screen locks.
**Simple:** You close your laptop lid, and your password vault locks itself before the bag is even zipped.

### memory hygiene for secrets
**Meaning:** Minimizing secret lifetime in RAM and zeroing buffers after use where practical.
**Usage:** "Memory hygiene for secrets is best-effort on managed runtimes."
**Related:** secure buffers, key lifetime, redaction
**Plain:** Keeping secrets in a computer's working memory for as short a time as possible, and wiping them after use where the programming language allows.
**Simple:** After reading a secret code off a whiteboard, you erase it right away instead of leaving it up all day.

### secure buffer (zero-on-free)
**Meaning:** Memory explicitly zeroed on release (SecureZeroMemory, locked pages) for key material.
**Usage:** "A secure buffer wrapper zeroes keys on drop."
**Related:** memory hygiene, DPAPI, key handling
**Plain:** A piece of memory that is deliberately overwritten with zeros when released, used for holding keys so they don't linger afterward.
**Simple:** After the meeting, someone shreds the paper with the safe combination instead of tossing it in the recycling bin.

### timing side channels (unlock checks)
**Meaning:** Leaking secrets through measurable response-time differences in comparisons.
**Usage:** "Timing side channels forced constant-time token comparison."
**Related:** cryptographic comparisons, authentication, constant-time
**Plain:** Secrets leak because a check takes measurably longer or shorter depending on the input, so watching response times reveals hidden information.
**Simple:** A safe clicks slightly longer for each correct digit, so a patient listener learns the combination digit by digit.

### constant-time comparison
**Meaning:** Byte comparison whose duration does not depend on where inputs differ.
**Usage:** "Constant-time comparison for HMACs is a two-line rule with big teeth."
**Related:** timing side channels, HMAC, verification
**Plain:** Comparing two values in a way that always takes the same time, no matter where they first differ, so timing reveals nothing.
**Simple:** A doorman checks every letter of your password, even after spotting a mistake, so you can't tell how close you were.

### Accessibility permission (macOS)
**Meaning:** A macOS privacy permission, granted in System Settings, that lets an app use the accessibility APIs to read and control other apps' interfaces and post input events. Automation, window managers and remote-control tools need it.
**Usage:** "The hotkey works only after the user grants Accessibility permission; detect that and guide them."
**Related:** TCC (Transparency, Consent, and Control), Screen Recording permission (macOS), accessibility API, Full Disk Access
**Plain:** A Mac setting where you allow an app to see and click on other apps' windows for you. Tools that automate tasks need it.
**Simple:** Giving a helper a spare key so they can tidy every room, not just their own.

### antivirus false positive (AV false detection)
**Meaning:** A legitimate application wrongly flagged as malware by antivirus heuristics, common for new, unsigned, packed or self-updating binaries with little reputation. Mitigations include code signing, avoiding packers and submitting samples to vendors.
**Usage:** "Three engines flag the installer; it's a false positive from the packer, submit it for review."
**Related:** SmartScreen, Code Signing, packer, reputation
**Plain:** When security software mistakenly calls a safe program a virus, often because it's new or unsigned.
**Simple:** A shop alarm going off because someone's new jacket has an old security tag left on.

### Full Disk Access (macOS)
**Meaning:** A macOS privacy permission letting an app read protected locations such as Mail, Messages, Safari data, Time Machine and other apps' containers. Backup, security and search tools ask users to grant it manually in System Settings.
**Usage:** "The backup skips the Mail folder until the user grants Full Disk Access."
**Related:** TCC (Transparency, Consent, and Control), Accessibility permission (macOS), sandbox (macOS App Sandbox), Screen Recording permission (macOS)
**Plain:** A Mac permission that lets an app look into private folders, like your mail or messages, which are normally off-limits.
**Simple:** Giving a cleaner a master key to every room, including locked cupboards.

### polkit (PolicyKit, pkexec)
**Meaning:** A Linux authorization framework that lets unprivileged programs ask a privileged service to perform specific actions, applying policy rules and showing an authentication prompt when needed. pkexec runs a command as another user under polkit control.
**Usage:** "Instead of running the whole app as root, define a polkit action for the one privileged call."
**Related:** sudo / SUID abuse, D-Bus policy (Linux IPC), least privilege, UAC (User Account Control)
**Plain:** A Linux system that decides when a normal program may do an admin task, and asks for your password if needed.
**Simple:** A bank teller who handles a vault request only after checking your ID against the rules.

### run as administrator (runas, elevated process)
**Meaning:** Launching a Windows process with an elevated administrator token after a UAC consent or credentials prompt, granting full administrative rights. Apps should elevate only the specific helper that needs it, not the whole UI.
**Usage:** "Only the driver installer needs run as administrator; the main app should stay unelevated."
**Related:** UAC (User Account Control), elevation manifest, least privilege, UAC bypass
**Plain:** Starting a Windows program with full admin rights after approving a security prompt, so it can change protected settings.
**Simple:** Showing a manager's badge to unlock the staff-only room for one task.

### Screen Recording permission (macOS)
**Meaning:** A macOS privacy permission required before an app can capture screen contents or other apps' windows, as screen sharing, recorders and some automation tools do. Users grant it in System Settings, often followed by an app restart.
**Usage:** "Shared screen shows only the wallpaper; the app is missing Screen Recording permission."
**Related:** TCC (Transparency, Consent, and Control), Accessibility permission (macOS), Full Disk Access (macOS), screen capture
**Plain:** A Mac permission you must give before an app can see or record what's on your screen, such as for video calls.
**Simple:** Allowing a visitor to take photos inside your home only after you say so.

### Authorization Services (macOS)
**Meaning:** A macOS API for obtaining rights to perform privileged operations, showing the system administrator password prompt and returning an authorization reference. Modern apps pair it with privileged helper tools installed via SMAppService rather than running fully as root.
**Usage:** "Request the right through Authorization Services, then let the helper do the privileged copy."
**Related:** privileged helper tool, TCC (Transparency, Consent, and Control), polkit (PolicyKit, pkexec), run as administrator (runas, elevated process)
**Plain:** The Mac system that pops up the admin password box when an app needs special rights for one task.
**Simple:** Calling a supervisor to sign off before a cashier can process a big refund.

### chrome-sandbox (SUID sandbox helper)
**Meaning:** A small setuid-root helper binary shipped with Chromium and Electron apps on Linux that sets up the renderer sandbox when unprivileged user namespaces are unavailable. Packages must install it owned by root with mode 4755, or the app refuses to start without --no-sandbox.
**Usage:** "The AppImage crashes on launch because chrome-sandbox isn't owned by root with the SUID bit."
**Related:** sandbox, user namespaces, Electron, renderer process (Electron)
**Plain:** A tiny helper program that Chrome-based apps on Linux use to lock web content in a safe box. It needs special system permissions to do its job.
**Simple:** A security guard who needs the master key just to set up the locked visitor room.

### Electron Fuses
**Meaning:** Build-time switches flipped directly in the packaged Electron binary to disable risky features, such as running as plain Node via ELECTRON_RUN_AS_NODE, Node debugging flags, or loading app code without ASAR integrity checks. They cannot be changed at runtime.
**Usage:** "Flip the RunAsNode fuse off so nobody can use our signed binary as a Node interpreter."
**Related:** Electron, ASAR archive, code signing (installer), hardening
**Plain:** Settings baked permanently into an Electron app's program file to turn off dangerous features that attackers could misuse.
**Simple:** Welding shut a back door on a building so it can't be opened later, even from inside.

### Windows Sandbox
**Meaning:** A Windows feature that starts a lightweight, disposable virtual machine with a clean copy of Windows, discarding everything when closed. Developers and testers use it to try untrusted installers or test clean-machine installs.
**Usage:** "Test the installer in Windows Sandbox so we see what a fresh machine is missing."
**Related:** virtual machine (VM), Sandbox (App Sandboxing), clean install testing, Hyper-V
**Plain:** A built-in Windows feature that opens a fresh, throwaway copy of Windows in a window. Anything you do there is erased when you close it.
**Simple:** A sandbox at the beach: build anything, then the tide washes it all away.

### permission (OS permission)
**Meaning:** Approval the operating system requires before a desktop app may use protected things such as the camera, microphone, screen contents, keystrokes or certain folders. macOS prompts per app and lets the user revoke it, and the app must cope with refusal.
**Usage:** "Screen capture returns a blank image until the user grants the screen recording permission."
**Related:** entitlements, sandbox, privacy settings, administrator rights (admin vs standard user)
**Plain:** The system asks you before a program may see your camera, files or screen. You can say no or change your mind later.
**Simple:** A visitor who has to ask before opening each cupboard, instead of getting the run of the house.

### administrator rights (admin vs standard user)
**Meaning:** The account privilege needed to change the whole machine, such as writing to Program Files or installing drivers and services. Apps should run with standard user rights and ask for elevation only for the specific task that needs it.
**Usage:** "Don't require admin just to save settings, write them to the user's profile instead."
**Related:** UAC, elevation, per-user install, least privilege
**Plain:** An administrator may change things for everyone on the computer. A standard user can work normally but not alter the system itself.
**Simple:** A tenant may rearrange their own apartment, but only the building manager can rewire the whole house.

### unknown publisher warning
**Meaning:** The Windows elevation prompt or download warning shown when a program has no signature from a trusted certificate, so Windows can't confirm who made it. Code signing puts a verified publisher name there, though SmartScreen may still warn about new downloads.
**Usage:** "Users are scared off by the unknown publisher warning, we need to sign the installer."
**Related:** code signing certificate, SmartScreen, UAC, Smart App Control
**Plain:** Windows is telling you it can't check who made this program. Be careful unless you know where it came from.
**Simple:** A parcel at your door with no sender written on it: it may be fine, but you look twice.

### Microsoft Defender Antivirus
**Meaning:** The antivirus built into Windows. For desktop developers it matters because it scans new and unsigned executables, which can delay startup or installs, and may wrongly flag a build. False positives can be submitted to Microsoft for review.
**Usage:** "Defender quarantined our new installer, submit it as a false positive."
**Related:** false positive, SmartScreen, code signing certificate, quarantine
**Plain:** The virus scanner that comes with Windows. It sometimes mistakes a harmless new program for a threat.
**Simple:** A door guard who checks every newcomer and now and then stops an honest one because they have never seen the face.

### Smart App Control
**Meaning:** A Windows 11 security feature that checks each app with Microsoft's cloud service and blocks it if it looks malicious. If the service can't tell, the app runs only with a valid trusted signature. Unsigned installers, DLLs and tools from a new project can be stopped by it.
**Usage:** "The tester can't launch it at all, Smart App Control is blocking our unsigned DLL."
**Related:** code signing certificate, SmartScreen, WDAC and AppLocker (App Control for Business), unknown publisher warning
**Plain:** An optional Windows guard that only lets programs run if they are known to be safe or come from a verified maker.
**Simple:** A club with a guest list: you get in if you're known or can show proper ID, otherwise not at all.

### WDAC and AppLocker (App Control for Business)
**Meaning:** Two Windows features companies use to control which programs may run, based on rules such as publisher signature, path or file hash. App Control for Business is the current name of WDAC. Signed binaries make an app far easier for IT to allow.
**Usage:** "The customer's AppLocker policy blocks anything run from AppData, so our per-user install fails there."
**Related:** allowlisting, code signing certificate, per-user install, Microsoft Intune (endpoint management)
**Plain:** A company can set a list of which programs are allowed on its work computers. Everything else is refused.
**Simple:** An office building where only people on the approved list get a working key card.

### OAuth in desktop apps (loopback redirect, PKCE)
**Meaning:** The app opens the system browser for sign-in and receives the authorization code on a temporary localhost port or through a custom URL scheme. PKCE ties the code to the app that started the login, and no client secret is relied on.
**Usage:** "Don't show the login page in an embedded web view, open the browser and use a loopback redirect with PKCE."
**Related:** localhost (loopback, 127.0.0.1), custom URL scheme, access token, embedded secrets (API key in app)
**Plain:** To sign in, the app sends you to your normal browser. The browser then hands a one-time code back, so the app never sees your password.
**Simple:** You leave half a torn ticket at the counter and later match it with your half, so nobody else can collect your coat.

### embedded secrets (API key in app)
**Meaning:** Keys or passwords compiled or bundled into a shipped app. Anyone with the installed files can extract them, even if obfuscated, so shared secrets belong on a server that calls the service for authenticated users.
**Usage:** "That API key is sitting in plain text in our bundle, revoke it and proxy the calls through our backend."
**Related:** code obfuscation (.NET obfuscator), reverse engineering, credential storage, client-server desktop app
**Plain:** A secret password hidden inside a program isn't really secret, because people who have the program can dig it out.
**Simple:** Taping the office key under the doormat of every branch: whoever looks will find it.

### threat model (desktop app)
**Meaning:** A written view of what attackers could do to a desktop app and what defends against it: malicious documents, crafted links, untrusted web content, tampered updates, other local users and plugins. It decides where input is checked and what runs with privileges.
**Usage:** "Add the custom URL handler to the threat model, any website can try to trigger it."
**Related:** attack surface, input validation (form validation), sandbox, code signing certificate
**Plain:** A careful list of who might try to misuse the program, how they could do it and what stops them.
**Simple:** Before locking up a shop you check the door, the windows and the back entrance, not just the one you use.
