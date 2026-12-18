### Driver Signing
**Meaning:** The process of cryptographically signing a driver binary to verify its authenticity and integrity.
**Usage:** The vendor submits a new kernel driver to the Hardware Dev Center, and Microsoft signs it so that it loads without test signing.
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
**Meaning:** A UEFI firmware feature that starts only boot software signed with a trusted key.
**Usage:** The bootloader must be signed with a key from the firmware's Secure Boot database, or the firmware refuses to start it.
**Related:** Firmware, Boot Chain, PKI

### Code Integrity (CI)
**Meaning:** The Windows security subsystem that enforces driver and binary signature requirements.
**Usage:** CI policy can be configured to block vulnerable drivers and enforce signature requirements.
**Related:** HVCI, Driver Signature, Kernel Security

### Kernel Patch Protection (KPP, PatchGuard)
**Meaning:** A Windows feature that checks the kernel's code and core data structures and stops the system when they were changed.
**Usage:** KPP detects unauthorized kernel changes such as SSDT hooks and crashes the system with CRITICAL_STRUCTURE_CORRUPTION (0x109).
**Related:** PatchGuard, Kernel Stability, SSDT Hook

### Vulnerable Driver Blocklist
**Meaning:** A Windows-maintained list of known vulnerable drivers that are blocked from loading.
**Usage:** BYOVD attacks exploit drivers on this blocklist; Microsoft regularly updates the list.
**Related:** BYOVD, Blocklist, Microsoft Updates

### BYOVD (Bring Your Own Vulnerable Driver)
**Meaning:** An attack technique where an adversary loads a vulnerable, signed driver to execute code in kernel mode.
**Usage:** BYOVD leverages drivers with known vulnerabilities that are signed by trusted certificate authorities.
**Related:** Vulnerable Driver, Kernel Execution, Attack Technique

### Attestation Signing
**Meaning:** Signing of a driver by Microsoft without HLK tests. Microsoft offers it for test purposes, and the driver does not count as Windows certified.
**Usage:** For attestation signing, the company uploads the driver as a CAB file to Partner Center, where its account needs an EV certificate.
**Related:** Driver Signature, Secure Boot, Trust Chain

### Self-Signed Certificate
**Meaning:** A certificate signed by the same entity that created it; used for internal driver testing.
**Usage:** Self-signed drivers must be installed with elevated privileges and test signing enabled.
**Related:** Code Signing, Test Signing, Internal Testing

### Code Signing Certificate
**Meaning:** A certificate issued by a certificate authority (CA) that is used to sign programs and installers, and driver packages before they are submitted to Microsoft.
**Usage:** A code signing certificate alone is not enough for a new kernel driver, because Microsoft must sign it as well.
**Related:** Certificate, Signing, Microsoft Chain

### Microsoft Signing Chain
**Meaning:** The chain of trust from Microsoft's own signature on a driver to a Microsoft root certificate. The old way of cross-signing, with a chain from the developer's certificate, is no longer accepted.
**Usage:** A new kernel driver that Microsoft signed through the Hardware Dev Center has a signature that chains to a Microsoft root.
**Related:** Trust Chain, Root Certificate, Intermediate Certificate

### Driver Package
**Meaning:** All files that are needed to install a driver. It contains the INF file, the signed catalog file (.cat) and the driver files.
**Usage:** The command pnputil /add-driver mydriver.inf /install adds the driver package to the driver store and installs it on matching devices.
**Related:** INF, Driver Installation, Catalog File

### Signature Verification
**Meaning:** The process by which Windows verifies the cryptographic signature of a driver during loading.
**Usage:** If Windows cannot verify the signature of a driver, the device does not start and Device Manager shows Code 52.
**Related:** Driver Loading, Signature Check, Trust

### ELAM Driver Signing
**Meaning:** The signing rules for Early Launch Antimalware (ELAM) drivers, which antivirus products use to check other drivers during boot. The vendor must be a member of the Microsoft Virus Initiative (MVI).
**Usage:** An ELAM driver must be submitted with HLK test results and signed by Microsoft, because attestation signing is not enough for it.
**Related:** Anti-Virus, WHQL, Attestation Signing

### Kernel Mode Code Signing (KMCS)
**Meaning:** A Windows policy that requires all kernel-mode code to be signed; enforced via CI and HVCI.
**Usage:** KMCS prevents 64-bit Windows from loading unsigned kernel drivers. This applies to boot-start drivers and to drivers that are loaded later.
**Related:** CI, HVCI, Unsigned Drivers

### SignTool
**Meaning:** The Microsoft command-line tool used to sign binaries and verify signatures.
**Usage:** The command signtool sign /fd SHA256 /f test.pfx /p password driver.sys signs a driver with a test certificate. For release, Microsoft must sign a new kernel driver.
**Related:** Signing Tool, Binary Signing, Distribution

### Certificate Revocation
**Meaning:** The process of invalidating a code signing certificate before its expiration. A time-stamped signature from before the revocation can stay valid, so Microsoft also blocks known bad drivers with its own Driver.STL revocation list.
**Usage:** If a signing certificate is compromised, it should be revoked immediately.
**Related:** Compromised Certificate, Revocation, Expired

### Trusted Root Certificate
**Meaning:** The top-level certificate in the trust chain; used to verify the authenticity of intermediate certificates.
**Usage:** Windows includes a set of trusted root certificates for code signing verification.
**Related:** Root Certificate, Intermediate Certificate, Trust Chain

### Intermediate Certificate
**Meaning:** A certificate in the middle of the trust chain; signs the developer's code signing certificate.
**Usage:** The root CA issues the intermediate certificate, and the intermediate CA issues the developer's certificate that signs the code.
**Related:** Root Certificate, Signing, Trust Chain

### Extended Validation (EV) Certificate
**Meaning:** A code signing certificate that provides the highest level of identity verification; used for public distribution.
**Usage:** A company needs an EV certificate for its Hardware Dev Center account before it can submit drivers to Microsoft.
**Related:** Code Signing, Identity, Public Distribution

### Organization Validation (OV) Certificate
**Meaning:** A code signing certificate that verifies the organization's identity; used for internal and commercial distribution.
**Usage:** OV certificates verify the organization but not to the extent of EV.
**Related:** Code Signing, Identity, Commercial Use

### Domain Validation (DV) Certificate
**Meaning:** A TLS certificate for websites where the CA checks only the control over the domain. It does not exist for code signing, because there the CA must verify the identity of the applicant.
**Usage:** A website can use a DV certificate for HTTPS, but a developer needs an OV or EV certificate to sign code.
**Related:** TLS, Domain Ownership, Organization Validation (OV) Certificate

### Driver Signature Policy
**Meaning:** A Windows policy that determines which drivers can load based on their signature status.
**Usage:** By default the policy loads new kernel drivers only if Microsoft signed them. With test signing enabled, Windows also loads drivers with a test certificate.
**Related:** Policy, Signature Status, Driver Loading

### Driver Blocklist
**Meaning:** A list of drivers that are explicitly blocked from loading regardless of signature status.
**Usage:** The blocklist includes drivers with known vulnerabilities or compatibility issues.
**Related:** Vulnerable Driver, Blocklist, Loading Block

### Smart Card Driver Signing
**Meaning:** The signing rule for smart card drivers, which Windows loads into the LSA process. With LSA protection enabled, they must have a Microsoft signature.
**Usage:** With LSA protection enabled, a smart card driver without a Microsoft signature fails to load.
**Related:** Smart Card, WHQL, LSA Protection

### Virtual Smart Card
**Meaning:** A Windows feature that emulates a physical smart card and keeps its keys in the TPM. Microsoft now recommends Windows Hello for Business or FIDO2 security keys instead.
**Usage:** The command tpmvscmgr create /name MyCard /AdminKey RANDOM /PIN PROMPT /generate creates a virtual smart card.
**Related:** Smart Card, TPM, Windows Hello for Business
