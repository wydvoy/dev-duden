### Driver Signing
**Meaning:** The process of cryptographically signing a driver binary to verify its authenticity and integrity.
**Usage:** The vendor submits a new kernel driver to the Hardware Dev Center, and Microsoft signs it so that it loads without test signing.
**Related:** Code Signing, Certificate, WHQL
**Plain:** Driver signing attaches a cryptographic signature (a tamper-evident digital seal) to a driver file, proving who made it and that it hasn't been changed.
**Simple:** A medicine bottle has an unbroken factory seal; if the seal is broken or fake, you don't trust what's inside.

### WHQL Signature
**Meaning:** The Microsoft signature a driver receives after passing certification. The program is now called the Windows Hardware Compatibility Program, but the signature is still commonly called WHQL.
**Usage:** "Windows Update only offers the driver once it carries the WHQL signature."
**Related:** WHCP, HLK, Driver Signing, Attestation Signing
**Plain:** The signature Microsoft adds to a driver that has passed its official tests. The program has a new name today, but people keep using the old one.
**Simple:** A toy gets an official safety-tested sticker only after passing a lab's checks, and shops check that sticker.

### HLK (Hardware Lab Kit)
**Meaning:** A set of tools and tests used to validate hardware driver compatibility before submitting to WHQL.
**Usage:** The HLK runs automated tests across power management, PnP, and functionality.
**Related:** WHQL, Driver Compatibility, Test Lab
**Plain:** The Hardware Lab Kit (HLK) is a set of tools and tests that check a driver works correctly with Windows before it is submitted for certification.
**Simple:** Before a car goes to the official inspection, the maker runs its own checks on brakes, lights and engine.

### Secure Boot
**Meaning:** A UEFI firmware feature that starts only boot software signed with a trusted key.
**Usage:** The bootloader must be signed with a key from the firmware's Secure Boot database, or the firmware refuses to start it.
**Related:** Firmware, Boot Chain, PKI
**Plain:** When a computer starts, its built-in startup software checks a digital signature on the next program to run. Only programs signed with a trusted key are allowed to start.
**Simple:** A bouncer at a club checks each wristband stamp. A band with the club's real stamp gets in; a homemade stamp gets turned away.

### Code Integrity (CI)
**Meaning:** The Windows security subsystem that enforces driver and binary signature requirements.
**Usage:** CI policy can be configured to block vulnerable drivers and enforce signature requirements.
**Related:** HVCI, Driver Signature, Kernel Security
**Plain:** Code Integrity is the part of Windows that checks digital signatures on drivers (programs that control hardware) and other programs. It blocks any that do not meet the signature rules.
**Simple:** A pharmacy only hands out medicine with a sealed, labeled package. A box with a missing or fake label stays on the counter.

### Kernel Patch Protection (KPP, PatchGuard)
**Meaning:** A Windows feature that checks the kernel's code and core data structures and stops the system when they were changed.
**Usage:** KPP detects unauthorized kernel changes such as SSDT hooks and crashes the system with CRITICAL_STRUCTURE_CORRUPTION (0x109).
**Related:** PatchGuard, Kernel Stability, SSDT Hook
**Plain:** Windows regularly checks that the core of the system and its key records have not been altered. If it finds a change, it stops the whole computer instead of continuing.
**Simple:** A museum guard counts the paintings every hour. If one has been swapped or moved, the guard closes the whole museum at once.

### Vulnerable Driver Blocklist
**Meaning:** A Windows-maintained list of known vulnerable drivers that are blocked from loading.
**Usage:** BYOVD attacks exploit drivers on this blocklist; Microsoft regularly updates the list.
**Related:** BYOVD, Blocklist, Microsoft Updates
**Plain:** Windows keeps a list of hardware-control programs (drivers) known to have security flaws. Drivers on that list are refused when they try to load, even if they look otherwise valid.
**Simple:** A toy store keeps a recall list. When a recalled toy is scanned at checkout, the register refuses to sell it.

### BYOVD (Bring Your Own Vulnerable Driver)
**Meaning:** An attack in which someone with administrator rights installs a legitimate, signed driver with a known flaw and exploits it to run code in the kernel, often to shut down security software. Microsoft's vulnerable driver blocklist and memory integrity reduce the risk.
**Usage:** "They used BYOVD with an old hardware monitoring driver to kill the EDR before encrypting."
**Related:** Vulnerable Driver, vulnerable driver blocklist, HVCI, EDR evasion
**Plain:** An attacker brings along a real, properly signed driver (a program that controls hardware) that has a known flaw. Windows loads it because it is signed, and the attacker uses the flaw to gain deep control.
**Simple:** A thief uses a genuine but faulty staff badge. The door accepts it because it's real, and the fault lets the thief reach every room.

### Attestation Signing
**Meaning:** Signing of a driver by Microsoft without HLK tests. Microsoft offers it for test purposes, and the driver does not count as Windows certified.
**Usage:** For attestation signing, the company uploads the driver as a CAB file to Partner Center, where its account needs an EV certificate.
**Related:** Driver Signature, Secure Boot, Trust Chain
**Plain:** Microsoft signs a driver (a program that controls hardware) without running its full test suite first. This is meant for testing, and the driver is not counted as Windows certified.
**Simple:** A teacher stamps your project as handed in without grading it. It's accepted into the folder, but it never gets a gold star.

### Self-Signed Certificate
**Meaning:** A certificate signed by the same entity that created it; used for internal driver testing.
**Usage:** Self-signed drivers must be installed with elevated privileges and test signing enabled.
**Related:** Code Signing, Test Signing, Internal Testing
**Plain:** A certificate is a digital ID card, and a self-signed one is vouched for only by whoever made it. Developers use these to test drivers internally, not for public release.
**Simple:** You write your own hall pass and sign it yourself. Your friends accept it in the clubhouse, but the school office would not.

### Code Signing Certificate
**Meaning:** A certificate issued by a certificate authority (CA) that is used to sign programs and installers, and driver packages before they are submitted to Microsoft.
**Usage:** A code signing certificate alone is not enough for a new kernel driver, because Microsoft must sign it as well.
**Related:** Certificate, Signing, Microsoft Chain
**Plain:** A digital ID issued by a trusted company that checks who you are. Developers use it to sign programs, installers and driver packages before sending drivers to Microsoft.
**Simple:** A notary checks your passport, then stamps your letter. Anyone reading it later knows the letter really came from you.

### Microsoft Signing Chain
**Meaning:** The chain of trust from Microsoft's own signature on a driver to a Microsoft root certificate. The old way of cross-signing, with a chain from the developer's certificate, is no longer accepted.
**Usage:** A new kernel driver that Microsoft signed through the Hardware Dev Center has a signature that chains to a Microsoft root.
**Related:** Trust Chain, Root Certificate, Intermediate Certificate
**Plain:** A driver's signature from Microsoft links up, step by step, to a top-level Microsoft certificate that computers trust. Older chains starting from the developer's own certificate are no longer accepted.
**Simple:** A store gift card is trusted because the store issued it, and the store's main office backs the store. A card made elsewhere is refused.

### Driver Package
**Meaning:** All files that are needed to install a driver. It contains the INF file, the signed catalog file (.cat) and the driver files.
**Usage:** The command pnputil /add-driver mydriver.inf /install adds the driver package to the driver store and installs it on matching devices.
**Related:** INF, Driver Installation, Catalog File
**Plain:** All the files needed to install a driver (a program that controls hardware): a setup instructions file, a signed list of the files, and the driver files themselves.
**Simple:** A flat-pack bookshelf box holds the instruction sheet, a sealed parts checklist, and the actual boards and screws. Missing any piece, assembly fails.

### Signature Verification
**Meaning:** The process by which Windows verifies the cryptographic signature of a driver during loading.
**Usage:** If Windows cannot verify the signature of a driver, the device does not start and Device Manager shows Code 52.
**Related:** Driver Loading, Signature Check, Trust
**Plain:** When Windows loads a driver (a program that controls hardware), it checks the driver's digital signature. If the check fails, the driver does not run and its device stays off.
**Simple:** A bank teller compares your signature with the one on file. If they don't match, no cash comes out.

### ELAM Driver Signing
**Meaning:** The signing rules for Early Launch Antimalware (ELAM) drivers, which antivirus products use to check other drivers during boot. The vendor must be a member of the Microsoft Virus Initiative (MVI).
**Usage:** An ELAM driver must be submitted with HLK test results and signed by Microsoft, because attestation signing is not enough for it.
**Related:** Anti-Virus, WHQL, Attestation Signing
**Plain:** Special signing rules for the early-starting part of antivirus software, which checks other drivers while the computer boots. Only vendors in Microsoft's antivirus partner program can get them signed.
**Simple:** Only certified lifeguards get the key to the pool before opening time. A regular swimmer cannot get that key, however nicely they ask.

### Kernel Mode Code Signing (KMCS)
**Meaning:** A Windows policy that requires all kernel-mode code to be signed; enforced via CI and HVCI.
**Usage:** KMCS prevents 64-bit Windows from loading unsigned kernel drivers. This applies to boot-start drivers and to drivers that are loaded later.
**Related:** CI, HVCI, Unsigned Drivers
**Plain:** A Windows rule that every program running at the deepest level of the system must be digitally signed. Unsigned ones are refused, whether they start at boot or later.
**Simple:** A hospital operating room admits only staff with a valid ID badge. Someone without a badge is stopped at the door, morning or night.

### SignTool
**Meaning:** The Microsoft command-line tool used to sign binaries and verify signatures.
**Usage:** The command signtool sign /fd SHA256 /f test.pfx /p password driver.sys signs a driver with a test certificate. For release, Microsoft must sign a new kernel driver.
**Related:** Signing Tool, Binary Signing, Distribution
**Plain:** Microsoft’s SignTool lets developers add digital signatures to files and check them. A valid signature helps identify the signer and detect changes to signed content.
**Simple:** You sign an installer, then someone changes the program inside. SignTool reports that the signature no longer matches.

### Certificate Revocation
**Meaning:** The process of invalidating a code signing certificate before its expiration. A time-stamped signature from before the revocation can stay valid, so Microsoft also blocks known bad drivers with its own Driver.STL revocation list.
**Usage:** If a signing certificate is compromised, it should be revoked immediately.
**Related:** Compromised Certificate, Revocation, Expired
**Plain:** A signing certificate (a digital ID) can be cancelled before it expires, for example if it was stolen. Old signatures with a time stamp may still count, so Microsoft also keeps its own list of blocked drivers.
**Simple:** A stolen gym key card is cancelled, but past entries stay in the log, so the gym also posts a separate banned-member list.

### Trusted Root Certificate
**Meaning:** The top-level certificate in the trust chain; used to verify the authenticity of intermediate certificates.
**Usage:** Windows includes a set of trusted root certificates for code signing verification.
**Related:** Root Certificate, Intermediate Certificate, Trust Chain
**Plain:** The top certificate in a chain of digital IDs. Computers trust it from the start and use it to check the certificates below it.
**Simple:** Your school principal's signature is trusted by everyone. Teachers' permission slips count because the principal approved each teacher.

### Intermediate Certificate
**Meaning:** A certificate in the middle of the trust chain; signs the developer's code signing certificate.
**Usage:** The root CA issues the intermediate certificate, and the intermediate CA issues the developer's certificate that signs the code.
**Related:** Root Certificate, Signing, Trust Chain
**Plain:** A digital ID in the middle of a chain of trust. The top-level certificate vouches for it, and it in turn signs the developer's own signing certificate.
**Simple:** The head office approves a store manager, and that manager signs your employee badge. The manager is the link in between.

### Extended Validation (EV) Certificate
**Meaning:** A code signing certificate that provides the highest level of identity verification; used for public distribution.
**Usage:** A company needs an EV certificate for its Hardware Dev Center account before it can submit drivers to Microsoft.
**Related:** Code Signing, Identity, Public Distribution
**Plain:** A signing certificate (a digital ID) given only after the strictest checks of a company's identity. It is used for software meant for the public, including drivers sent to Microsoft.
**Simple:** Getting a passport needs your birth certificate, photo and an in-person interview. A library card just needs an address.

### Organization Validation (OV) Certificate
**Meaning:** A code signing certificate that verifies the organization's identity; used for internal and commercial distribution.
**Usage:** OV certificates verify the organization but not to the extent of EV.
**Related:** Code Signing, Identity, Commercial Use
**Plain:** A signing certificate (a digital ID) issued after the provider confirms the organization really exists. Its checks are less thorough than those for the extended validation kind.
**Simple:** A shop checks that a business is registered before giving it an account, but doesn't send anyone to visit its office.

### Domain Validation (DV) Certificate
**Meaning:** A TLS certificate for websites where the CA checks only the control over the domain. It does not exist for code signing, because there the CA must verify the identity of the applicant.
**Usage:** A website can use a DV certificate for HTTPS, but a developer needs an OV or EV certificate to sign code.
**Related:** TLS, Domain Ownership, Organization Validation (OV) Certificate
**Plain:** A website security certificate where the provider only checks that the applicant controls the web address. It cannot be used to sign code, because signing code requires checking who the applicant is.
**Simple:** Proving you hold a house key gets you mail delivered there, but it doesn't prove who you are for opening a bank account.

### Driver Signature Policy
**Meaning:** A Windows policy that determines which drivers can load based on their signature status.
**Usage:** By default the policy loads new kernel drivers only if Microsoft signed them. With test signing enabled, Windows also loads drivers with a test certificate.
**Related:** Policy, Signature Status, Driver Loading
**Plain:** A Windows rule that decides which drivers (programs that control hardware) may load, based on whether and how they are signed.
**Simple:** A concert venue lets in fans with official tickets. On rehearsal days, crew passes also work, but blank paper never does.

### Driver Blocklist
**Meaning:** A list of drivers that are explicitly blocked from loading regardless of signature status.
**Usage:** The blocklist includes drivers with known vulnerabilities or compatibility issues.
**Related:** Vulnerable Driver, Blocklist, Loading Block
**Plain:** A list of drivers (programs that control hardware) that Windows refuses to load, even when their signatures are valid.
**Simple:** A restaurant has a banned list. Even with a valid reservation, a name on that list doesn't get seated.

### Smart Card Driver Signing
**Meaning:** The signing rule for smart card drivers, which Windows loads into the LSA process. With LSA protection enabled, they must have a Microsoft signature.
**Usage:** With LSA protection enabled, a smart card driver without a Microsoft signature fails to load.
**Related:** Smart Card, WHQL, LSA Protection
**Plain:** Smart card drivers run inside the Windows part that handles logins. When that part is under extra protection, these drivers must carry Microsoft's signature to load.
**Simple:** The vault room accepts only tools stamped by the bank. On high-alert days, a tool without that stamp stays outside.

### Virtual Smart Card
**Meaning:** A Windows feature that emulates a physical smart card and keeps its keys in the TPM. Microsoft now recommends Windows Hello for Business or FIDO2 security keys instead.
**Usage:** The command tpmvscmgr create /name MyCard /AdminKey RANDOM /PIN PROMPT /generate creates a virtual smart card.
**Related:** Smart Card, TPM, Windows Hello for Business
**Plain:** Windows pretends to have a physical smart card, keeping its secret keys in a security chip built into the computer. Microsoft now recommends newer login methods instead.
**Simple:** Instead of carrying a key card to the office door, your phone holds a copy locked inside it and opens the door the same way.

### kernel-mode shadow stacks (kernel CET, Kernel-mode Hardware-enforced Stack Protection)
**Meaning:** Use of the CPU's Control-flow Enforcement Technology (CET) shadow stack in kernel mode: the processor keeps a protected copy of return addresses and faults if a return address on the normal stack was changed. It blocks return-oriented programming attacks against the kernel.
**Usage:** "Our old driver patches its own return address, so it crashes once kernel shadow stacks are turned on."
**Related:** KASLR (Kernel Address Space Layout Randomization), VBS (virtualization-based security), Secure Kernel (VTL1)
**Plain:** A processor feature that keeps a protected second copy of where each function should return to. If an attacker tampers with the normal copy, the system stops.
**Simple:** Like keeping a sealed duplicate of your house key list; if someone swaps a key on the hook, the mismatch is noticed immediately.

### kernel exploit mitigations (SMEP, SMAP, kCFG)
**Meaning:** Hardware and OS features that make kernel bugs harder to exploit, such as SMEP and SMAP (blocking the kernel from executing or touching user memory), kernel address randomization and kernel control-flow guard. Drivers must avoid patterns these features forbid.
**Usage:** "The exploit chain needed an info leak plus a SMEP bypass, so the mitigations bought us time to patch."
**Related:** KASLR (Kernel Address Space Layout Randomization), kernel-mode shadow stacks (kernel CET, Kernel-mode Hardware-enforced Stack Protection), SMEP bypass
**Plain:** Safety features in the processor and operating system core that make it much harder for attackers to turn a bug into a full takeover.
**Simple:** Like a bank with alarms, randomly moved safes and locked inner doors: a broken window alone is not enough to rob it.

### shim and MOK (Machine Owner Key)
**Meaning:** Linux Secure Boot pieces: shim is a small Microsoft-signed bootloader that verifies the next boot stage, and MOK is a user-enrolled key list it trusts, letting owners sign their own kernels and modules such as out-of-tree drivers.
**Usage:** "Sign the DKMS module and enroll the key with mokutil, or Secure Boot will refuse to load it."
**Related:** Secure Boot, kernel module, Test Signing
**Plain:** Parts of safe start-up on Linux. A small trusted loader checks what starts next, and owners can add their own approved keys so their drivers are allowed to load.
**Simple:** Like a guest list at a door where the owner may add their own friends' names, not only those approved by the venue.

### driver submission (Hardware Dev Center, Partner Center for hardware)
**Meaning:** The Microsoft web portal and API where vendors upload signed driver packages for attestation signing or certified (WHQL) signing and publish them through Windows Update. It requires an EV code-signing certificate on the account.
**Usage:** "Upload the CAB to Partner Center for attestation signing tonight so QA gets a Microsoft-signed build."
**Related:** Attestation Signing, WHQL (Windows Hardware Quality Labs), catalog file (.cat)
**Plain:** The website where hardware makers send their Windows drivers to be signed by Microsoft and possibly offered through Windows Update.
**Simple:** Like sending a document to a notary office so it gets an official stamp before others will accept it.

### Secure Kernel (VTL1, Virtual Trust Level 1)
**Meaning:** A small, isolated Windows kernel that runs in a higher virtual trust level created by the hypervisor, separate from the normal kernel in VTL0. It enforces code integrity and protects secrets even if the normal kernel is compromised.
**Usage:** "HVCI decisions happen in the Secure Kernel in VTL1, so a VTL0 driver can't just flip page protections."
**Related:** VBS (virtualization-based security), HVCI (hypervisor-protected code integrity), hypervisor
**Plain:** A tiny protected core of Windows that runs walled off from the regular core. It checks and guards important things even if the regular core is hacked.
**Simple:** Like a vault inside a bank, with its own guards who don't take orders from the main lobby staff.

### WHCP (Windows Hardware Compatibility Program)
**Meaning:** Microsoft's current certification program for Windows devices and drivers, the successor of what people still call WHQL. Drivers pass the Hardware Lab Kit tests, are submitted to the partner portal and come back signed by Microsoft. From the second half of 2027 new retail drivers must take this route instead of attestation signing.
**Usage:** "Move the release to WHCP now, attestation signing won't be accepted for new retail drivers from late 2027."
**Related:** WHQL, HLK, Attestation Signing, driver submission
**Plain:** Microsoft's official test programme for devices and drivers. Those that pass get Microsoft's signature.
**Simple:** The roadworthiness test a car needs before it gets its sticker.

### cross-signed driver (Windows Driver Policy)
**Meaning:** A kernel driver signed with the vendor's own certificate under Microsoft's retired cross-signing program. Since the April 2026 update, Windows 11 24H2 and later and Server 2025 no longer trust these by default. After an evaluation phase on each device they are blocked, unless they are on Microsoft's allow list.
**Usage:** "The old dongle driver is only cross-signed, so it will be blocked once the policy leaves evaluation mode."
**Related:** WHCP, Microsoft Signing Chain, Code Integrity, Driver Signature Policy
**Plain:** An older driver that its maker signed without Microsoft's own check. Current Windows versions block most of them after a trial period.
**Simple:** An old paper driving licence that the police stop accepting after a grace period.

### Secure Boot certificate expiry (2011 to 2023 CA rollover)
**Meaning:** The replacement of Microsoft's 2011 Secure Boot certificates, which expired between June and October 2026, with 2023 versions in the firmware. Devices that miss it still start, but no longer receive updates for the boot manager and revocation lists.
**Usage:** "Check that the 2023 certificates are in DB and KEK before you roll out the new boot manager."
**Related:** Secure Boot, shim and MOK, option ROM, Certificate Revocation
**Plain:** The keys computers use to check their startup software reached their end date and are replaced by new ones.
**Simple:** Changing the locks on a building and making sure everyone gets the new key.

### timestamping a signature (countersignature)
**Meaning:** Having a trusted timestamp authority countersign a code signature to prove when it was made. Verification can then accept the signature after the signing certificate expires, because it was valid at signing time. It doesn't protect against every revocation.
**Usage:** "The build skipped the timestamp, so the package stops validating when the certificate expires."
**Related:** Authenticode, signtool, code signing certificate, certificate revocation
**Plain:** A trusted third party notes when something was signed, so the signature stays believable later.
**Simple:** A postmark proves a letter was sent before the deadline, even if someone checks it years later.

### embedded signing and catalog signing
**Meaning:** Two places a driver signature can live. An embedded signature sits inside the binary over a hash of its contents. A catalog file lists hashes of all package files and is signed once, which is how Windows verifies a driver package at install.
**Usage:** "Embed-sign the boot-start driver too, the catalog alone isn't what we want at load time."
**Related:** catalog file (CAT), Authenticode, signtool, Inf2Cat
**Plain:** A digital seal can be put on the file itself, or on a list that records the fingerprint of every file.
**Simple:** Either each box is sealed individually, or one signed packing list records exactly what every box contains.

### certificate thumbprint
**Meaning:** A hash computed over a certificate, shown as a hex string and used to pick one certificate unambiguously, for example with signtool's /sha1 option or in policy settings. It changes whenever the certificate is renewed.
**Usage:** "The signing script fails since renewal because it still has the old thumbprint hardcoded."
**Related:** signtool, certificate store, code signing certificate
**Plain:** A short fingerprint that identifies exactly one digital certificate.
**Simple:** Like a serial number on a banknote: two look alike, but the number tells you which one you hold.

### unsigned driver error (Code 52)
**Meaning:** The Device Manager problem reported when Windows can't verify the digital signature of a driver, so it isn't loaded. Causes include a missing or untrusted signature, a file changed after signing or test-signed code on a system without test mode.
**Usage:** "Code 52 on the customer machine: we shipped the test-signed build by mistake."
**Related:** device problem code (CM_PROB codes), test signing, attestation signing, HVCI
**Plain:** Windows can't confirm who made a driver or that it is unchanged, so it refuses to use it.
**Simple:** A parcel with a broken or missing seal is refused at the door, whatever is inside.

### WDAC driver rules (App Control for Business)
**Meaning:** Windows code integrity policies, now called App Control for Business, that allow or block kernel drivers by signer, file hash or file attributes. Organizations and Microsoft's vulnerable driver blocklist use such rules to keep risky drivers from loading.
**Usage:** "Our driver is blocked by the customer's App Control policy, ask them to allow our signer."
**Related:** vulnerable driver blocklist, HVCI, code integrity, event log
**Plain:** A company list of which drivers a computer is allowed to run.
**Simple:** A guest list at the door: names on it get in, known troublemakers are turned away even with a ticket.

### driver vulnerability disclosure (PSIRT)
**Meaning:** The process for reporting a security flaw in a driver to its vendor, usually through a product security incident response team, so it can be fixed, assigned a CVE and announced in coordination. Signed vulnerable drivers may also be reported for blocklisting.
**Usage:** "A researcher emailed PSIRT about an unchecked IOCTL, we need a fix and an advisory."
**Related:** coordinated disclosure, CVE, security advisory, vulnerable driver blocklist
**Plain:** A proper channel for telling a maker about a security hole privately, so it can be fixed before details spread.
**Simple:** Quietly telling the building manager about a broken lock instead of announcing it in the street.
