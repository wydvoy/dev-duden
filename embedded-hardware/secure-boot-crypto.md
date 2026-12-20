# Secure Boot & Crypto

### Secure boot
**Meaning:** A boot process that executes only images authenticated by a trusted validation path, anchored in protected state. Encryption alone does not establish that the code is authorized.
**Usage:** "Secure boot accepted the image because it was signed correctly, not because the payload was secret."
**Related:** chain of trust, image signing, root of trust
**Plain:** A startup process that only runs software checked as approved by a trusted verifier, anchored in protected hardware. Merely encrypting the software doesn't prove it's approved.
**Simple:** A concert guard lets in only people whose wristband carries the venue's real stamp, not anyone holding a sealed envelope.

### Root of trust
**Meaning:** The minimal protected code and key material from which subsequent verification derives its authority. Its immutability, lifecycle and recovery behavior determine the strength of the chain.
**Usage:** "If the root key can be rewritten by application code, the secure boot anchor is no longer independent."
**Related:** boot ROM, chain of trust, key storage
**Plain:** A device starts its checks with a small set of protected instructions and keys it already trusts. It uses them to verify the next piece of software before letting it run.
**Simple:** Your phone starts up. Built-in code checks the next program’s digital signature against a trusted key before handing it control.

### Chain of trust
**Meaning:** Each boot stage verifying the next before transferring control, preserving an unbroken validation path. Any unchecked metadata or config stage can break the chain.
**Usage:** "The kernel is signed, but the chain stops when the loader trusts an unsigned configuration script."
**Related:** secure boot, measured boot, image verification
**Plain:** Each startup stage checks the next one before handing over control, keeping an unbroken line of checks. One unchecked step, like a settings file, breaks the whole chain.
**Simple:** Relay runners each check the next runner's ID before passing the baton; one skipped check lets an impostor finish.

### Measured boot
**Meaning:** Recording cryptographic measurements of boot components into protected logs or registers for later appraisal. It records what ran rather than deciding what may run.
**Usage:** "Measured boot proves to the verifier which loader ran; secure boot is what blocked the bad one."
**Related:** secure boot, PCR, attestation
**Plain:** Startup steps record fingerprints of each piece of software that runs, into protected storage, for checking later. It records what ran; it doesn't decide what's allowed to run.
**Simple:** A building's guest log records everyone who entered, so security can review it later, even though the door doesn't block anyone.

### Image signing
**Meaning:** Creating a digital signature over precisely defined image content and metadata with a protected private key. The signed region must include all security-relevant claims.
**Usage:** "The payload hash is signed but the version field is not, so anti-rollback can be bypassed."
**Related:** signature verification, manifest, hash
**Plain:** Creating a digital signature over a software package and its details using a protected private key. The signature must cover every detail that matters for security, such as the version number.
**Simple:** Sealing a package with a wax stamp, but the stamp must also cover the label, or someone can swap the label.

### Signature verification
**Meaning:** Checking that image bytes and metadata match a signature under an authorized public key before use. Parsing must reject malformed and trailing content safely.
**Usage:** "Verification passes over the declared length while the boot loader executes bytes beyond it."
**Related:** image signing, public key, TOCTOU
**Plain:** Checking that a software package and its details match a signature made with an approved key before using it. The checker must safely reject malformed data or extra bytes added past the end.
**Simple:** A bank teller compares a check's signature to the one on file, and also notices extra numbers scribbled after the amount.

### Hash (digest)
**Meaning:** A fixed-size fingerprint used for integrity comparisons and signatures, not a secret by itself. Collision resistance and canonical input encoding both matter.
**Usage:** "The hash detects accidental corruption but cannot stop an attacker who can replace the stored digest too."
**Related:** HMAC, signature, integrity
**Plain:** A short, fixed-size fingerprint calculated from data to check that it hasn't changed. It isn't secret, and good ones rarely give different data the same fingerprint.
**Simple:** A library stamps each book with a code from its pages; one changed word gives a totally different code.

### HMAC (hash-based message authentication code)
**Meaning:** A keyed integrity construction proving both content and possession of a shared secret. Anyone able to verify with that secret can generally also forge messages.
**Usage:** "Use HMAC for the shared-key sensor command, not a plain hash of an attacker-controlled message."
**Related:** symmetric key, signature, MAC
**Plain:** A check that uses a shared secret key plus the message to prove the message wasn't changed and came from someone holding the key. Anyone who can verify it can also create valid ones.
**Simple:** Two friends share a secret handshake; either can prove they're in the club, and either could teach it to a stranger.

### Digital signature
**Meaning:** Public-key evidence that a private-key holder authorized exact content, allowing verification with a public value. It supports controlled signing authority across many devices.
**Usage:** "Devices store only the public key, so a compromised unit cannot sign firmware for the fleet."
**Related:** ECDSA, RSA, image signing
**Plain:** Proof, made with a private key, that its holder approved exact content. Anyone with the matching public key can check it, so one signer can authorize content for many devices.
**Simple:** Only the principal holds the school stamp, but every teacher can recognize a real stamped note.

### ECDSA
**Meaning:** An elliptic-curve signature scheme offering compact keys and signatures, with implementation and nonce requirements. Verification success does not prove key storage is protected.
**Usage:** "The ECDSA check is correct, but poor nonce generation exposed the signing key elsewhere."
**Related:** digital signature, ECC, private key
**Plain:** A digital signature method based on elliptic-curve math, giving small keys and signatures. It needs careful implementation, including a fresh random value for each signature, and a passing check doesn't prove the key is stored safely.
**Simple:** A short official seal that's easy to check, but if the stamper reuses the same ink pattern, the seal itself can be copied.

### RSA
**Meaning:** A widely used public-key scheme for signatures and related operations, with padding and encoding rules central to security. Raw textbook operations are not a complete secure protocol.
**Usage:** "The bootloader verifies RSA signatures with the required padding, not by comparing raw modular exponentiation."
**Related:** digital signature, public key, crypto accelerator
**Plain:** A widely used public-key method for signatures and related tasks. Specific formatting (padding) rules are central to its security; the bare math alone isn't a safe complete method.
**Simple:** Mailing a letter needs the right envelope and address format, not just the letter itself, or it gets lost or opened.

### ECC (elliptic-curve cryptography)
**Meaning:** Public-key cryptography using elliptic curves for compact keys and efficient embedded operations. Curve, point validation and encoding choices affect interoperability and security.
**Usage:** "The device accepts invalid curve points because validation was skipped to save time."
**Related:** ECDSA, ECDH, crypto accelerator
**Plain:** Public-key cryptography built on elliptic-curve math, giving small keys and efficient work on small devices. The chosen curve, checks that inputs are valid points, and data formats affect safety and compatibility.
**Simple:** Like a combination lock with a small dial that's still hard to crack, as long as you reject fake dial settings.

### ECDH (elliptic-curve Diffie-Hellman)
**Meaning:** Elliptic-curve key agreement deriving shared secret material from public and private values. It needs key confirmation and authentication to resist active attackers.
**Usage:** "ECDH gives a shared secret, but without authenticated identities it can still be intercepted."
**Related:** key agreement, KDF, ECC
**Plain:** A way for two parties to create a shared secret from their own private values and each other's public values, using elliptic-curve math. Without checking identities, an attacker in the middle can still interfere.
**Simple:** Two people mix their own secret paint color with a shared base and end up with the same final color without ever sending it.

### AES (Advanced Encryption Standard)
**Meaning:** A symmetric block cipher whose security depends heavily on mode, nonce handling and key protection. Encrypting data does not automatically authenticate it.
**Usage:** "AES encryption hides the configuration but still lets an attacker flip meaningful bits undetected."
**Related:** AES-GCM, symmetric key, crypto accelerator
**Plain:** A widely used encryption method where the same key locks and unlocks data; its safety depends on how it is used and how keys are protected. Encrypting alone doesn't reveal tampering.
**Simple:** A locked diary hides your words, but someone could still tear out a page without you noticing.

### AES-GCM (authenticated encryption)
**Meaning:** An authenticated encryption mode providing confidentiality and integrity, critically dependent on unique nonces per key. Repeating a nonce can undermine more than one message.
**Usage:** "After reset the nonce counter restarts, so AES-GCM reuses a nonce under the same key."
**Related:** AEAD, nonce, AES
**Plain:** A form of AES encryption that both hides data and detects tampering. It requires a never-repeated extra value (a nonce) for each message under the same key; reusing one can expose more than one message.
**Simple:** A sealed tamper-proof envelope with a ticket number; if two envelopes ever share a number, someone can start reading both.

### AEAD (authenticated encryption with associated data)
**Meaning:** Encryption that authenticates ciphertext plus unencrypted context such as headers or version identifiers. Context left outside authentication can be manipulated.
**Usage:** "Bind the firmware header as associated data so a valid ciphertext cannot be relabeled silently."
**Related:** AES-GCM, manifest, integrity
**Plain:** Encryption that hides the main data and also protects some readable details, like headers or version labels, from being changed. Any details left outside this protection can be altered unnoticed.
**Simple:** A sealed letter whose outside address label is also covered by the seal, so nobody can readdress it without breaking it.

### Nonce / IV reuse
**Meaning:** Per-key uniqueness requirements for mode inputs, often harder on power-cycled embedded devices than on a continuously running server. Random versus counter strategies need different persistence guarantees.
**Usage:** "The monotonic nonce is committed to flash only after transmission, so a reset can reuse it."
**Related:** AES-GCM, anti-rollback counter, power loss
**Plain:** Some encryption methods need an extra value that must never repeat with the same key. Devices that restart often struggle to guarantee this, and random or counting approaches each need different ways to remember past values.
**Simple:** A raffle machine prints ticket numbers, but after a power cut it starts again at 1 and hands out duplicates.

### RNG (random number generator)
**Meaning:** A source of unpredictable values for keys and nonces, distinct from deterministic convenience pseudo-randomness. Startup state and health checks determine whether output is usable.
**Usage:** "The first boot provisions identical keys because the RNG was used before enough entropy accumulated."
**Related:** TRNG, DRBG, entropy
**Plain:** A source of unpredictable numbers used to make secret keys and one-time values, unlike ordinary predictable random functions. Whether its output is safe depends on its startup state and health checks.
**Simple:** Two new phones made the same secret code because their dice were shaken before they were properly mixed.

### TRNG (true random number generator)
**Meaning:** Hardware deriving randomness from physical noise, usually requiring conditioning and health monitoring. A peripheral register full of bits is not automatically cryptographic entropy.
**Usage:** "The TRNG entropy source fails its health test at low temperature, so key generation must wait."
**Related:** RNG, entropy source, conditioning
**Plain:** Hardware that creates randomness from physical noise. Its raw output usually needs cleanup and ongoing health checks, so bits read from it are not automatically safe to use.
**Simple:** Recording the static of a radio to pick lottery numbers, but first checking the static isn't stuck on one hum.

### DRBG (deterministic random bit generator)
**Meaning:** A cryptographic generator extending seed state into pseudorandom output, needing sound initialization and reseeding policy. Determinism is secure only while state remains protected and unpredictable.
**Usage:** "Reseed the DRBG after recovering from a duplicated flash state or devices may repeat key material."
**Related:** TRNG, RNG, seed
**Plain:** A generator that stretches a starting secret seed into a long stream of random-looking values. It's safe only if seeded well, refreshed with new randomness as planned, and its internal state stays secret and unpredictable.
**Simple:** A card dealer follows a fixed shuffling routine; if two dealers start with identically arranged decks, they deal the same hands.

### Key storage
**Meaning:** Protecting keys in use, at rest and through provisioning and update, rather than merely hiding a file. Extraction paths, debug states and backups are part of the design.
**Usage:** "The private key is in encrypted flash, but the unprotected bootloader decrypts it into readable RAM."
**Related:** secure enclave, key wrapping, OTP
**Plain:** Protecting secret keys while they're used, stored, installed and updated, not just hiding them in a file. Ways to extract them, debugging access and backups all need to be considered.
**Simple:** Hiding a house key in a locked box is pointless if you leave the box's own key taped beside it.

### Key wrapping / key encryption key
**Meaning:** Encrypting key material under another key so storage or transport need not expose plaintext. The protection ultimately inherits the unwrap key's security and lifecycle.
**Usage:** "The fleet key is wrapped per device, so one extraction should not expose every other device."
**Related:** key storage, KEK, provisioning
**Plain:** Encrypting a key using another key, so the first key never has to be stored or sent in readable form. Its safety depends on how well the second key is protected and managed.
**Simple:** Putting a house key inside a small lockbox; the house key is only as safe as the lockbox combination.

### Key hierarchy / diversification
**Meaning:** Deriving separate identities or operational keys from controlled roots so compromise and revocation have bounded scope. Shared fleet-wide secrets defeat much of this benefit.
**Usage:** "Diversify the per-device keys; one dumped flash image should not unlock the whole fleet."
**Related:** key derivation, provisioning, identity
**Plain:** Deriving separate keys for each device or job from a carefully guarded main secret, so a leak or cancellation affects only a small part. Sharing one secret across every device loses this benefit.
**Simple:** Each hotel room gets its own key cut from the master plan, so a lost key opens one room, not the whole building.

### KDF (key derivation function)
**Meaning:** Turning input keying material and context into separate purpose-bound keys. Context separation prevents accidental reuse across protocols or roles.
**Usage:** "Derive different keys for update encryption and device identity even if they start from one secret."
**Related:** ECDH, key hierarchy, salt
**Plain:** A function that turns starting secret material plus a label for its purpose into separate keys. Different labels keep a key for one job from being accidentally reused for another.
**Simple:** One master recipe yields different sauces by adding a labelled ingredient: "pasta" makes one, "pizza" makes another.

### Key rotation
**Meaning:** Replacing operational keys while preserving a controlled transition and recovery path. Devices need clear behavior for old, pending and revoked key generations.
**Usage:** "Rotation failed because devices accepted the new signing key but had no way to revoke the old one."
**Related:** key revocation, key ID, update
**Plain:** Replacing working keys with new ones while keeping an orderly handover and a way to recover. Devices need clear rules for old, upcoming and cancelled keys.
**Simple:** An office changes door codes each year, telling staff the new code early and switching off the old one on a set date.

### Key revocation
**Meaning:** Removing trust from a compromised or obsolete key so later validations reject it. Revocation metadata itself must be authenticated and rollback-resistant.
**Usage:** "The root is secure, but an old rollback image restores the revoked signing-key slot."
**Related:** anti-rollback, key rotation, trust anchor
**Plain:** Withdrawing trust from a stolen or outdated key so later checks reject it. The cancellation records themselves must be protected and must not be undone by restoring older data.
**Simple:** A shop cancels a lost store card; the card reader must refuse it, even if someone reloads an old customer list.

### Key ID / key manifest
**Meaning:** Metadata selecting the intended verification key and permitted role for an image. Unsigned or loosely matched identifiers can create downgrade and substitution paths.
**Usage:** "The image names a key ID that is valid for recovery signing, not for normal application releases."
**Related:** manifest, key revocation, signature verification
**Plain:** Information in a software package naming which key should check it and what that key is allowed to approve. Unchecked or loosely matched names can let someone swap in the wrong key or older software.
**Simple:** A visitor badge says "cleaning staff" but someone tries to use it to enter the vault.

### Anti-rollback
**Meaning:** Preventing installation or execution of older authorized versions whose known weaknesses should no longer be accepted. Authenticity and freshness are separate properties.
**Usage:** "The old image has a valid signature, so only the anti-rollback check stops reintroducing its vulnerability."
**Related:** security version counter, monotonic counter, rollback
**Plain:** Blocking installation or running of older approved software versions that have known weaknesses. A valid signature proves something is genuine, not that it's current enough.
**Simple:** An app store refuses to reinstall last year's version of an app because it had a known security hole.

### Security version counter (SVN)
**Meaning:** A security-significant version allowed to advance independently of marketing or feature version numbers. It must be authenticated and compared using the intended update policy.
**Usage:** "The release number increased but the SVN stayed unchanged, so the security fix cannot be enforced against rollback."
**Related:** anti-rollback, monotonic counter, manifest
**Plain:** A separate version number that goes up only for security reasons, independent of the version shown to users. It must be protected and compared using the intended update rules to block older, weaker software.
**Simple:** A game's version jumps from 2.1 to 3.0, but a hidden "security level" number must also rise to block the old buggy version.

### Monotonic counter
**Meaning:** State that only advances under controlled operation, used to detect reversal of versions or replay of state. Storage wear and interrupted commits complicate implementation.
**Usage:** "The anti-rollback counter advanced before the image commit completed and bricked the next boot."
**Related:** eFuse, anti-rollback, power-loss safety
**Plain:** A stored number that can only go up, under controlled conditions, used to notice when versions or saved state go backwards. Memory wear and interrupted saves make it tricky to build.
**Simple:** A car's odometer only counts up, so a buyer can tell if someone tried rolling the mileage back.

### Rollback protection vs rollback recovery
**Meaning:** Rollback protection blocks less-secure old states, while rollback recovery restores a known-good image after a failed update. The policies must be distinguished to avoid blocking recovery.
**Usage:** "Anti-rollback rejects the vulnerable release, but the recovery slot must still accept the last healthy one."
**Related:** anti-rollback, A/B update, failsafe
**Plain:** Rollback protection blocks old, less-secure versions; rollback recovery returns to a known-good version after a failed update. They must be kept separate so blocking old versions doesn't block recovery.
**Simple:** A phone refuses an outdated buggy update but can still return to yesterday's working version if today's update crashes.

### Measured state sealing
**Meaning:** Making protected data accessible only for accepted measurements or lifecycle states. Changed boot state can then deliberately prevent decryption.
**Usage:** "The key is sealed to measurements, so an unsigned-debug boot can run code but cannot unwrap production secrets."
**Related:** TPM, measured boot, key wrapping
**Plain:** Locking protected data so it can only be opened when the device started up in an approved way. If startup changes, decryption is deliberately refused.
**Simple:** A safe opens only if every family member walks in in the usual order; a stranger in the line keeps it shut.

### Attestation key
**Meaning:** Protected signing identity used to attest device or software state to a verifier. It should not double casually as an unrestricted general-purpose signing key.
**Usage:** "The attestation key signs the measured state, while the update key authorizes images under a separate policy."
**Related:** device attestation, key hierarchy, quote
**Plain:** A protected signing key a device uses to prove to a checker what hardware and software it is running. It shouldn't double as a general key for signing anything.
**Simple:** A notary stamp used only to certify a person's identity papers, never to sign their shopping lists.

### Crypto accelerator
**Meaning:** Hardware offloading cryptographic primitive computation, improving throughput or reducing CPU exposure without automatically securing keys and protocols. Buffer handling and DMA still matter.
**Usage:** "The accelerator speeds AES, but plaintext keys still pass through debug-readable system memory."
**Related:** AES, side channel, DMA
**Plain:** Hardware that does encryption math faster, freeing the main processor. It doesn't automatically protect keys or the overall method, and how data moves in and out still matters.
**Simple:** A super-fast shredder speeds up the job, but documents left on the desk beforehand are still exposed.

### Side-channel attack
**Meaning:** Learning secrets from implementation behavior such as timing, power or emissions rather than breaking the algorithm abstractly. Acceleration and constant-time code address different exposures.
**Usage:** "The key comparison exits on the first mismatch, leaking progress through timing even with strong cryptography."
**Related:** power analysis, fault injection, constant time
**Plain:** Learning secrets by watching how a device behaves, such as how long it takes, how much power it uses, or signals it gives off, rather than breaking the math. Speeding up code and timing-safe code address different leaks.
**Simple:** Guessing a safe's code by listening to the clicks of the dial instead of trying every combination.

### Constant-time comparison
**Meaning:** Checking secret-derived values without data-dependent early exits or branches that reveal match progress. Compiler behavior and memory access patterns can still leak.
**Usage:** "The authentication tag check must be constant-time, not a byte loop that returns on the first bad byte."
**Related:** side channel, HMAC, timing attack
**Plain:** Comparing secret values in a way that takes the same time whether they match early, late or not at all. Even then, compiler changes and memory access patterns can still reveal information.
**Simple:** A bouncer checks every letter on a password card before answering, so how long they take gives no hint which letter was wrong.

### Power analysis (SPA/DPA)
**Meaning:** Inferring secret-dependent operations or values from measured consumption traces, sometimes statistically across many runs. Physical access turns implementation leakage into a key-recovery risk.
**Usage:** "The unmasked key schedule leaks under differential power analysis even though the algorithm is standard."
**Related:** side channel, masking, crypto accelerator
**Plain:** Working out secrets by measuring how much power a device uses while it computes, sometimes comparing many runs with statistics. With physical access, these leaks can reveal the key.
**Simple:** Watching a house's electricity meter flicker to figure out when someone is cooking and which appliance they use.

### Fault injection (security)
**Meaning:** Deliberately disturbing voltage, clock or other physical conditions to bypass checks or expose intermediate secrets. Security code must fail safe under abnormal execution, not only normal inputs.
**Usage:** "A voltage glitch skips the signature branch, so single-instruction checks are not enough."
**Related:** glitching, side channel, failsafe
**Plain:** Deliberately disturbing a device's power, clock or other physical conditions to make it skip checks or reveal secrets. Security code must still fail safely when it runs abnormally, not just with normal inputs.
**Simple:** Jolting a vending machine at the exact moment it checks the coin, hoping it skips the check and drops a snack.

### Debug authentication / lifecycle state
**Meaning:** Controlled transitions among development, deployment, return and decommissioned security states, including how debug access is reopened. Permanent lockout and recovery need an explicit policy.
**Usage:** "Production lifecycle blocks debug until an authenticated challenge authorizes the limited reopen."
**Related:** eFuse, debug probe, secure provision
**Plain:** Controlled stages a device moves through, from development to sale, repair return and retirement, including how debugging access can be reopened. Permanent lockout and recovery need clear rules.
**Simple:** A rental car's service port is locked for drivers but can be reopened by the dealer with an authorized code.

### Secure provisioning
**Meaning:** Injecting identity and secrets through a controlled process with traceability and protection against duplication or substitution. Factory convenience must not become a permanent bypass.
**Usage:** "Provision each unit with a unique key before leaving the test jig's shared-secret stage."
**Related:** key storage, device identity, zero-touch provisioning
**Plain:** Loading identities and secrets into devices through a controlled, traceable process that prevents copying or swapping. Shortcuts taken for factory convenience must not remain as permanent backdoors.
**Simple:** Each new employee gets their own badge at a supervised desk, not a shared spare left at the front door.

### TOCTOU (time-of-check to time-of-use)
**Meaning:** Validating mutable content and later using it after it has changed, potentially by an attacker or another hardware master. Verification must cover the exact executed object.
**Usage:** "The signature is checked in RAM and then DMA-visible metadata changes before execution."
**Related:** image verification, race condition, DMA
**Plain:** A flaw where something is checked, then changes before it is used, possibly by an attacker or other hardware. The check must cover the exact thing that actually runs.
**Simple:** A guard checks your ticket, then you swap it with a friend's before walking through the gate.

### Immutable vs updatable root
**Meaning:** Fixed roots offer strong resistance to modification, while updatable roots allow recovery from algorithm or key lifecycle changes. Both require a controlled trust-transition story.
**Usage:** "The immutable ROM still validates an updatable policy stage, so revocation does not require replacing silicon."
**Related:** root of trust, boot ROM, key rotation
**Plain:** A fixed root of trust (the first thing a device trusts) can't be changed, so it resists tampering; an updatable one can be refreshed when keys or methods age. Both need a controlled handover plan.
**Simple:** A building's foundation can't be changed, but the front door lock can be replaced when keys get lost.

### secure element (SE)
**Meaning:** A tamper-resistant chip that stores secret keys and performs cryptographic operations internally, so keys never leave it. Found in payment cards, phones and IoT devices, it resists physical and side-channel attacks better than a general-purpose MCU.
**Usage:** "Store the device identity key in the secure element so even a firmware dump can't reveal it."
**Related:** HSM (hardware security module), TPM (trusted platform module), secure boot
**Plain:** A small, hardened chip that keeps secret keys locked inside and does the security math itself, so the keys are never exposed even if someone takes the device apart.
**Simple:** Like a bank teller behind thick glass who signs documents for you but never hands over the official stamp.
