# Secure Boot & Crypto

### Secure boot
**Meaning:** A boot process that executes only images authenticated by a trusted validation path, anchored in protected state. Encryption alone does not establish that the code is authorized.
**Usage:** "Secure boot accepted the image because it was signed correctly, not because the payload was secret."
**Related:** chain of trust, image signing, root of trust

### Root of trust
**Meaning:** The minimal protected code and key material from which subsequent verification derives its authority. Its immutability, lifecycle and recovery behavior determine the strength of the chain.
**Usage:** "If the root key can be rewritten by application code, the secure boot anchor is no longer independent."
**Related:** boot ROM, chain of trust, key storage

### Chain of trust
**Meaning:** Each boot stage verifying the next before transferring control, preserving an unbroken validation path. Any unchecked metadata or config stage can break the chain.
**Usage:** "The kernel is signed, but the chain stops when the loader trusts an unsigned configuration script."
**Related:** secure boot, measured boot, image verification

### Measured boot
**Meaning:** Recording cryptographic measurements of boot components into protected logs or registers for later appraisal. It records what ran rather than deciding what may run.
**Usage:** "Measured boot proves to the verifier which loader ran; secure boot is what blocked the bad one."
**Related:** secure boot, PCR, attestation

### Image signing
**Meaning:** Creating a digital signature over precisely defined image content and metadata with a protected private key. The signed region must include all security-relevant claims.
**Usage:** "The payload hash is signed but the version field is not, so anti-rollback can be bypassed."
**Related:** signature verification, manifest, hash

### Signature verification
**Meaning:** Checking that image bytes and metadata match a signature under an authorized public key before use. Parsing must reject malformed and trailing content safely.
**Usage:** "Verification passes over the declared length while the boot loader executes bytes beyond it."
**Related:** image signing, public key, TOCTOU

### Hash (digest)
**Meaning:** A fixed-size fingerprint used for integrity comparisons and signatures, not a secret by itself. Collision resistance and canonical input encoding both matter.
**Usage:** "The hash detects accidental corruption but cannot stop an attacker who can replace the stored digest too."
**Related:** HMAC, signature, integrity

### HMAC (hash-based message authentication code)
**Meaning:** A keyed integrity construction proving both content and possession of a shared secret. Anyone able to verify with that secret can generally also forge messages.
**Usage:** "Use HMAC for the shared-key sensor command, not a plain hash of an attacker-controlled message."
**Related:** symmetric key, signature, MAC

### Digital signature
**Meaning:** Public-key evidence that a private-key holder authorized exact content, allowing verification with a public value. It supports controlled signing authority across many devices.
**Usage:** "Devices store only the public key, so a compromised unit cannot sign firmware for the fleet."
**Related:** ECDSA, RSA, image signing

### ECDSA
**Meaning:** An elliptic-curve signature scheme offering compact keys and signatures, with implementation and nonce requirements. Verification success does not prove key storage is protected.
**Usage:** "The ECDSA check is correct, but poor nonce generation exposed the signing key elsewhere."
**Related:** digital signature, ECC, private key

### RSA
**Meaning:** A widely used public-key scheme for signatures and related operations, with padding and encoding rules central to security. Raw textbook operations are not a complete secure protocol.
**Usage:** "The bootloader verifies RSA signatures with the required padding, not by comparing raw modular exponentiation."
**Related:** digital signature, public key, crypto accelerator

### ECC (elliptic-curve cryptography)
**Meaning:** Public-key cryptography using elliptic curves for compact keys and efficient embedded operations. Curve, point validation and encoding choices affect interoperability and security.
**Usage:** "The device accepts invalid curve points because validation was skipped to save time."
**Related:** ECDSA, ECDH, crypto accelerator

### ECDH (elliptic-curve Diffie-Hellman)
**Meaning:** Elliptic-curve key agreement deriving shared secret material from public and private values. It needs key confirmation and authentication to resist active attackers.
**Usage:** "ECDH gives a shared secret, but without authenticated identities it can still be intercepted."
**Related:** key agreement, KDF, ECC

### AES (Advanced Encryption Standard)
**Meaning:** A symmetric block cipher whose security depends heavily on mode, nonce handling and key protection. Encrypting data does not automatically authenticate it.
**Usage:** "AES encryption hides the configuration but still lets an attacker flip meaningful bits undetected."
**Related:** AES-GCM, symmetric key, crypto accelerator

### AES-GCM (authenticated encryption)
**Meaning:** An authenticated encryption mode providing confidentiality and integrity, critically dependent on unique nonces per key. Repeating a nonce can undermine more than one message.
**Usage:** "After reset the nonce counter restarts, so AES-GCM reuses a nonce under the same key."
**Related:** AEAD, nonce, AES

### AEAD (authenticated encryption with associated data)
**Meaning:** Encryption that authenticates ciphertext plus unencrypted context such as headers or version identifiers. Context left outside authentication can be manipulated.
**Usage:** "Bind the firmware header as associated data so a valid ciphertext cannot be relabeled silently."
**Related:** AES-GCM, manifest, integrity

### Nonce / IV reuse
**Meaning:** Per-key uniqueness requirements for mode inputs, often harder on power-cycled embedded devices than on a continuously running server. Random versus counter strategies need different persistence guarantees.
**Usage:** "The monotonic nonce is committed to flash only after transmission, so a reset can reuse it."
**Related:** AES-GCM, anti-rollback counter, power loss

### RNG (random number generator)
**Meaning:** A source of unpredictable values for keys and nonces, distinct from deterministic convenience pseudo-randomness. Startup state and health checks determine whether output is usable.
**Usage:** "The first boot provisions identical keys because the RNG was used before enough entropy accumulated."
**Related:** TRNG, DRBG, entropy

### TRNG (true random number generator)
**Meaning:** Hardware deriving randomness from physical noise, usually requiring conditioning and health monitoring. A peripheral register full of bits is not automatically cryptographic entropy.
**Usage:** "The TRNG entropy source fails its health test at low temperature, so key generation must wait."
**Related:** RNG, entropy source, conditioning

### DRBG (deterministic random bit generator)
**Meaning:** A cryptographic generator extending seed state into pseudorandom output, needing sound initialization and reseeding policy. Determinism is secure only while state remains protected and unpredictable.
**Usage:** "Reseed the DRBG after recovering from a duplicated flash state or devices may repeat key material."
**Related:** TRNG, RNG, seed

### Key storage
**Meaning:** Protecting keys in use, at rest and through provisioning and update, rather than merely hiding a file. Extraction paths, debug states and backups are part of the design.
**Usage:** "The private key is in encrypted flash, but the unprotected bootloader decrypts it into readable RAM."
**Related:** secure enclave, key wrapping, OTP

### Key wrapping / key encryption key
**Meaning:** Encrypting key material under another key so storage or transport need not expose plaintext. The protection ultimately inherits the unwrap key's security and lifecycle.
**Usage:** "The fleet key is wrapped per device, so one extraction should not expose every other device."
**Related:** key storage, KEK, provisioning

### Key hierarchy / diversification
**Meaning:** Deriving separate identities or operational keys from controlled roots so compromise and revocation have bounded scope. Shared fleet-wide secrets defeat much of this benefit.
**Usage:** "Diversify the per-device keys; one dumped flash image should not unlock the whole fleet."
**Related:** key derivation, provisioning, identity

### KDF (key derivation function)
**Meaning:** Turning input keying material and context into separate purpose-bound keys. Context separation prevents accidental reuse across protocols or roles.
**Usage:** "Derive different keys for update encryption and device identity even if they start from one secret."
**Related:** ECDH, key hierarchy, salt

### Key rotation
**Meaning:** Replacing operational keys while preserving a controlled transition and recovery path. Devices need clear behavior for old, pending and revoked key generations.
**Usage:** "Rotation failed because devices accepted the new signing key but had no way to revoke the old one."
**Related:** key revocation, key ID, update

### Key revocation
**Meaning:** Removing trust from a compromised or obsolete key so later validations reject it. Revocation metadata itself must be authenticated and rollback-resistant.
**Usage:** "The root is secure, but an old rollback image restores the revoked signing-key slot."
**Related:** anti-rollback, key rotation, trust anchor

### Key ID / key manifest
**Meaning:** Metadata selecting the intended verification key and permitted role for an image. Unsigned or loosely matched identifiers can create downgrade and substitution paths.
**Usage:** "The image names a key ID that is valid for recovery signing, not for normal application releases."
**Related:** manifest, key revocation, signature verification

### Anti-rollback
**Meaning:** Preventing installation or execution of older authorized versions whose known weaknesses should no longer be accepted. Authenticity and freshness are separate properties.
**Usage:** "The old image has a valid signature, so only the anti-rollback check stops reintroducing its vulnerability."
**Related:** security version counter, monotonic counter, rollback

### Security version counter (SVN)
**Meaning:** A security-significant version allowed to advance independently of marketing or feature version numbers. It must be authenticated and compared using the intended update policy.
**Usage:** "The release number increased but the SVN stayed unchanged, so the security fix cannot be enforced against rollback."
**Related:** anti-rollback, monotonic counter, manifest

### Monotonic counter
**Meaning:** State that only advances under controlled operation, used to detect reversal of versions or replay of state. Storage wear and interrupted commits complicate implementation.
**Usage:** "The anti-rollback counter advanced before the image commit completed and bricked the next boot."
**Related:** eFuse, anti-rollback, power-loss safety

### Rollback protection vs rollback recovery
**Meaning:** Rollback protection blocks less-secure old states, while rollback recovery restores a known-good image after a failed update. The policies must be distinguished to avoid blocking recovery.
**Usage:** "Anti-rollback rejects the vulnerable release, but the recovery slot must still accept the last healthy one."
**Related:** anti-rollback, A/B update, failsafe

### Measured state sealing
**Meaning:** Making protected data accessible only for accepted measurements or lifecycle states. Changed boot state can then deliberately prevent decryption.
**Usage:** "The key is sealed to measurements, so an unsigned-debug boot can run code but cannot unwrap production secrets."
**Related:** TPM, measured boot, key wrapping

### Attestation key
**Meaning:** Protected signing identity used to attest device or software state to a verifier. It should not double casually as an unrestricted general-purpose signing key.
**Usage:** "The attestation key signs the measured state, while the update key authorizes images under a separate policy."
**Related:** device attestation, key hierarchy, quote

### Crypto accelerator
**Meaning:** Hardware offloading cryptographic primitive computation, improving throughput or reducing CPU exposure without automatically securing keys and protocols. Buffer handling and DMA still matter.
**Usage:** "The accelerator speeds AES, but plaintext keys still pass through debug-readable system memory."
**Related:** AES, side channel, DMA

### Side-channel attack
**Meaning:** Learning secrets from implementation behavior such as timing, power or emissions rather than breaking the algorithm abstractly. Acceleration and constant-time code address different exposures.
**Usage:** "The key comparison exits on the first mismatch, leaking progress through timing even with strong cryptography."
**Related:** power analysis, fault injection, constant time

### Constant-time comparison
**Meaning:** Checking secret-derived values without data-dependent early exits or branches that reveal match progress. Compiler behavior and memory access patterns can still leak.
**Usage:** "The authentication tag check must be constant-time, not a byte loop that returns on the first bad byte."
**Related:** side channel, HMAC, timing attack

### Power analysis (SPA/DPA)
**Meaning:** Inferring secret-dependent operations or values from measured consumption traces, sometimes statistically across many runs. Physical access turns implementation leakage into a key-recovery risk.
**Usage:** "The unmasked key schedule leaks under differential power analysis even though the algorithm is standard."
**Related:** side channel, masking, crypto accelerator

### Fault injection (security)
**Meaning:** Deliberately disturbing voltage, clock or other physical conditions to bypass checks or expose intermediate secrets. Security code must fail safe under abnormal execution, not only normal inputs.
**Usage:** "A voltage glitch skips the signature branch, so single-instruction checks are not enough."
**Related:** glitching, side channel, failsafe

### Debug authentication / lifecycle state
**Meaning:** Controlled transitions among development, deployment, return and decommissioned security states, including how debug access is reopened. Permanent lockout and recovery need an explicit policy.
**Usage:** "Production lifecycle blocks debug until an authenticated challenge authorizes the limited reopen."
**Related:** eFuse, debug probe, secure provision

### Secure provisioning
**Meaning:** Injecting identity and secrets through a controlled process with traceability and protection against duplication or substitution. Factory convenience must not become a permanent bypass.
**Usage:** "Provision each unit with a unique key before leaving the test jig's shared-secret stage."
**Related:** key storage, device identity, zero-touch provisioning

### TOCTOU (time-of-check to time-of-use)
**Meaning:** Validating mutable content and later using it after it has changed, potentially by an attacker or another hardware master. Verification must cover the exact executed object.
**Usage:** "The signature is checked in RAM and then DMA-visible metadata changes before execution."
**Related:** image verification, race condition, DMA

### Immutable vs updatable root
**Meaning:** Fixed roots offer strong resistance to modification, while updatable roots allow recovery from algorithm or key lifecycle changes. Both require a controlled trust-transition story.
**Usage:** "The immutable ROM still validates an updatable policy stage, so revocation does not require replacing silicon."
**Related:** root of trust, boot ROM, key rotation
