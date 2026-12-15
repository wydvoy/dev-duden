### Driver Signing
**Meaning:** The process of cryptographically signing a driver binary to verify its authenticity and integrity.
**Usage:** Signed drivers can load on 64-bit Windows without test signing enabled.
**Related:** Code Signing, Certificate, WHQL

### WHQL Signature
**Meaning:** A driver signature obtained through the Windows Hardware Quality Labs certification program.
**Usage:** WHQL-signed drivers are verified by Windows during installation.
**Related:** Driver Signing, Certification, HLK

### HLK (Hardware Lab Kit)
**Meaning:** A set of tools and tests used to validate hardware driver compatibility before submitting to WHQL.
**Usage:** The HLK runs automated tests across power management, PnP, and functionality.
**Related:** WHQL, Driver Compatibility, Test Lab

### Secure Boot
**Meaning:** A UEFI firmware feature that ensures only signed binaries execute during the boot process.
**Usage:** Drivers must be signed with a key trusted by the platform's Secure Boot implementation.
**Related:** Firmware, Boot Chain, PKI

### HVCI (Hypervisor-Protected Code Integrity)
**Meaning:** A Windows security feature that protects kernel-mode code from being modified by unsigned code.
**Usage:** HVCI forces all kernel-mode code to be signed and validated at runtime via CET.
**Related:** Code Integrity, CET, Kernel Security

### Code Integrity (CI)
**Meaning:** The Windows security subsystem that enforces driver and binary signature requirements.
**Usage:** CI policy can be configured to block vulnerable drivers and enforce signature requirements.
**Related:** HVCI, Driver Signature, Kernel Security

### PPL (Protected Process Light)
**Meaning:** A Windows feature that marks a process as protected, preventing debugging and code modification.
**Usage:** DRM and some security drivers use PPL to protect their code integrity from inspection.
**Related:** DRM, Kernel Protection, Anti-Tamper

### Kernel Patch Protection (PatchGuard)
**Meaning:** A Windows feature that monitors and restricts changes to the kernel's core data structures.
**Usage:** KPP detects and stops unauthorized modifications to the kernel, including SSDT hooks.
**Related:** KPP, Kernel Stability, Security Update

### Vulnerable Driver Blocklist
**Meaning:** A Windows-maintained list of known vulnerable drivers that are blocked from loading.
**Usage:** BYOVD attacks exploit drivers on this blocklist; Microsoft regularly updates the list.
**Related:** BYOVD, Blocklist, Microsoft Updates

### BYOVD (Bring Your Own Vulnerable Driver)
**Meaning:** An attack technique where an adversary loads a vulnerable, signed driver to execute code in kernel mode.
**Usage:** BYOVD leverages drivers with known vulnerabilities that are signed by trusted certificate authorities.
**Related:** Vulnerable Driver, Kernel Execution, Attack Technique

### Driver Attestation
**Meaning:** The process of verifying a driver's integrity and authenticity before allowing it to load; often used in hypervisor scenarios.
**Usage:** Attestation ensures the driver has not been tampered with since it was signed.
**Related:** Driver Signature, Secure Boot, Trust Chain

### Test Signing
**Meaning:** A Windows boot configuration that allows unsigned or test-signed drivers to load; enabled via bcdedit.
**Usage:** Test signing is used during driver development and debugging; not for production use.
**Related:** Driver Signature, Development, bcdedit

### Self-Signed Certificate
**Meaning:** A certificate signed by the same entity that created it; used for internal driver testing.
**Usage:** Self-signed drivers must be installed with elevated privileges and test signing enabled.
**Related:** Code Signing, Test Signing, Internal Testing

### Code Signing Certificate
**Meaning:** A certificate issued by a certificate authority (CA) that is used to sign driver binaries.
**Usage:** Code signing certificates have extended properties for Microsoft kernel driver signing.
**Related:** Certificate, Signing, Microsoft Chain

### Microsoft Signing Chain
**Meaning:** The chain of trust from the developer's code signing certificate to the Microsoft root for driver signing.
**Usage:** Drivers must follow the Microsoft signing chain to be accepted by Windows.
**Related:** Trust Chain, Root Certificate, Intermediate Certificate

### Driver Package (.inf)
**Meaning:** A text file that describes the driver package; includes references to the signed binary and metadata.
**Usage:** The INF file is used by the SCM to install the driver during setup.
**Related:** SCM, Driver Installation, Binary Reference

### Driver Package Enforcement
**Meaning:** Windows enforcement that only driver packages with valid signatures can be installed.
**Usage:** Driver package enforcement prevents installation of unsigned or improperly signed drivers.
**Related:** Signature Verification, Installation Block, Policy

### Signature Verification
**Meaning:** The process by which Windows verifies the cryptographic signature of a driver during loading.
**Usage:** Failure to verify the signature results in a block or a test signing requirement.
**Related:** Driver Loading, Signature Check, Trust

### Anti-Virus Driver Signing
**Meaning:** The signing requirements for anti-virus and endpoint protection drivers; often require extended validation.
**Usage:** AV drivers must be signed with a certificate that includes the KV3 code signing policy.
**Related:** AV Driver, KV3, Extended Validation

### Kernel Mode Code Signing (KMCS)
**Meaning:** A Windows policy that requires all kernel-mode code to be signed; enforced via CI and HVCI.
**Usage:** KMCS prevents loading of unsigned kernel drivers; applies to both static and dynamic drivers.
**Related:** CI, HVCI, Unsigned Drivers

### Mode Signing
**Meaning:** The distinction between user-mode and kernel-mode signing requirements; kernel signing is stricter.
**Usage:** User-mode drivers may only need a basic code signing certificate; kernel drivers require extended validation.
**Related:** User-Mode, Kernel-Mode, Certificate Requirements

### SignTool
**Meaning:** The Microsoft command-line tool used to sign binaries and verify signatures.
**Usage:** SignTool sign /f <cert.pfx> /p <password> <driver.sys> signs a driver for distribution.
**Related:** Signing Tool, Binary Signing, Distribution

### Sign Verification
**Meaning:** The process of verifying a signed driver's signature after it has been loaded; used for debugging.
**Usage:** Verify signs the driver and checks the signature against the trusted root.
**Related:** Driver Loading, Trusted Root, Debugging

### Certificate Revocation
**Meaning:** The process of invalidating a code signing certificate before its expiration; revoked certificates are rejected.
**Usage:** If a signing certificate is compromised, it should be revoked immediately.
**Related:** Compromised Certificate, Revocation, Expired

### Trusted Root Certificate
**Meaning:** The top-level certificate in the trust chain; used to verify the authenticity of intermediate certificates.
**Usage:** Windows includes a set of trusted root certificates for code signing verification.
**Related:** Root Certificate, Intermediate Certificate, Trust Chain

### Intermediate Certificate
**Meaning:** A certificate in the middle of the trust chain; signs the developer's code signing certificate.
**Usage:** The intermediate certificate is issued by a trusted root and used to sign the driver.
**Related:** Root Certificate, Signing, Trust Chain

### Extended Validation (EV) Certificate
**Meaning:** A code signing certificate that provides the highest level of identity verification; used for public distribution.
**Usage:** EV certificates display the company name in the signer verification UI.
**Related:** Code Signing, Identity, Public Distribution

### Organization Validation (OV) Certificate
**Meaning:** A code signing certificate that verifies the organization's identity; used for internal and commercial distribution.
**Usage:** OV certificates verify the organization but not to the extent of EV.
**Related:** Code Signing, Identity, Commercial Use

### Domain Validation (DV) Certificate
**Meaning:** A code signing certificate that only verifies domain ownership; used for quick signing needs.
**Usage:** DV certificates are the fastest to obtain but provide the least identity assurance.
**Related:** Code Signing, Domain Ownership, Quick Signing

### Driver Signature Policy
**Meaning:** A Windows policy that determines which drivers can load based on their signature status.
**Usage:** The policy can be configured to allow test signing, signed drivers only, or block all drivers.
**Related:** Policy, Signature Status, Driver Loading

### Signature Policy Override
**Meaning:** A registry setting that can override the default driver signature policy; used for testing.
**Usage:** Override settings should only be used in test environments.
**Related:** Registry, Override, Test Environment

### Driver Blocklist
**Meaning:** A list of drivers that are explicitly blocked from loading regardless of signature status.
**Usage:** The blocklist includes drivers with known vulnerabilities or compatibility issues.
**Related:** Vulnerable Driver, Blocklist, Loading Block

### Smart Card Driver Signing
**Meaning:** Special signing requirements for smart card and cryptographic drivers; often require FIPS 140-2 compliance.
**Usage:** Smart card drivers must meet additional security standards beyond basic signing.
**Related:** Smart Card, FIPS 140-2, Cryptographic Standards

### Virtual Smart Card Driver
**Meaning:** A virtual smart card driver that emulates a physical smart card; requires specific signing and attestation.
**Usage:** Virtual smart card drivers must be signed and attested by the platform's secure boot manager.
**Related:** Smart Card, Secure Boot, Attestation