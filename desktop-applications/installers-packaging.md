# Installers and Packaging

### MSI (Microsoft Installer)
**Meaning:** Windows' transactional installer format and service handling per-machine deployment, rollback, and advertised features.
**Usage:** "Ship as MSI so enterprise IT can deploy it silently via Group Policy."
**Related:** MSIX, Windows Installer service, transform

### Windows Installer service
**Meaning:** The Windows service executing MSI transactions with rollback and repair support.
**Usage:** "The Windows Installer service rolled back when a custom action failed."
**Related:** MSI, custom action, rollback

### MSIX
**Meaning:** Microsoft's modern packaged-app deployment format with containerized installs and declarative manifest registration.
**Usage:** "MSIX gives us per-user install and instant clean uninstall."
**Related:** MSI, packaged app, AppxManifest

### AppxManifest / Package.appxmanifest
**Meaning:** The XML manifest declaring an MSIX/UWP package's identity, capabilities, and extensions.
**Usage:** "The AppxManifest registers the protocol handler and file types."
**Related:** MSIX, package identity, capability

### package identity
**Meaning:** The unique name-publisher-version triple identifying an installed MSIX package.
**Usage:** "Package identity lets the OS route protocol activations to us."
**Related:** MSIX, AppxManifest, full trust

### AppX / APPXBUNDLE
**Meaning:** Legacy and multi-architecture forms of Microsoft's packaged application formats.
**Usage:** "Publish an APPXBUNDLE so x64 and ARM64 ship in one file."
**Related:** MSIX, package identity, architecture

### NSIS (Nullsoft Scriptable Install System)
**Meaning:** A lightweight Windows installer authoring system driven by declarative scripts.
**Usage:** "The NSIS script bundles the runtime and writes the uninstaller."
**Related:** Inno Setup, installer script, self-extracting exe

### Inno Setup
**Meaning:** A popular free Windows installer compiler using Pascal Script for setup logic.
**Usage:** "Inno Setup handles the per-user versus per-machine choice screen."
**Related:** NSIS, Pascal Script, code signing

### WiX Toolset
**Meaning:** Microsoft-origin toolkit authoring MSI and MSIX packages from XML source.
**Usage:** "WiX builds the MSI, Burn bundles the bootstrapper chain."
**Related:** MSI, MSIX, Burn

### Burn (WiX bundle)
**Meaning:** WiX bootstrapper engine installing prerequisite chains before the main package.
**Usage:** "Burn installs the runtime first, then the MSI payload."
**Related:** WiX Toolset, bootstrapper, prerequisite

### bootstrapper
**Meaning:** A small front-end executable installing prerequisites then handing off to the main installer.
**Usage:** "The bootstrapper checks for the WebView2 runtime before setup runs."
**Related:** Burn, prerequisite, provisioning

### custom action (MSI)
**Meaning:** A script or executable run during an MSI transaction to perform install-time work.
**Usage:** "A failing custom action rolls back the whole MSI transaction."
**Related:** MSI, Windows Installer service, deferred execution

### deferred execution
**Meaning:** MSI custom-action scheduling inside the install transaction, running with system privileges at commit time.
**Usage:** "Deferred custom actions run after files land, in the SYSTEM context."
**Related:** custom action, immediate execution, transaction

### transform (.mst)
**Meaning:** An MSI database overlay customizing a base package for a deployment scenario such as language or licensing.
**Usage:** "Ship an .mst transform so each region gets its branding."
**Related:** MSI, customization, enterprise deployment

### advertised installation
**Meaning:** An MSI feature registered but not yet installed, materializing on first use.
**Usage:** "Advertised features appear in Programs and Features before downloading payload."
**Related:** MSI, feature states, on-demand install

### repair install
**Meaning:** Re-running installer logic to restore missing or corrupted registered files and entries.
**Usage:** "Run a repair install to restore the deleted shortcuts."
**Related:** MSI, maintenance mode, Programs and Features

### Programs and Features (Apps & features)
**Meaning:** Windows Settings/Control Panel surface listing installed apps and their uninstall entries.
**Usage:** "Register a proper uninstall entry so we show up in Apps & features."
**Related:** uninstall key, Add/Remove Programs, MSI

### uninstall registry key
**Meaning:** The HKLM/HKCU Uninstall key entry describing display name, version, size, and uninstall command.
**Usage:** "The missing uninstall registry key made the app invisible to IT tooling."
**Related:** Programs and Features, registry, DisplayName

### DMG (Apple Disk Image)
**Meaning:** macOS's compressed, mountable disk-image container commonly used to distribute apps.
**Usage:** "The DMG mounts read-only and prompts the user to drag the app to Applications."
**Related:** PKG, volume, UDIF

### PKG (Apple package)
**Meaning:** macOS's installer package format running scripts and payload installation, optionally with privilege escalation.
**Usage:** "The PKG installs the privileged helper into /Library."
**Related:** DMG, installer scripts, payload

### MPKG (meta-package)
**Meaning:** A package bundling multiple component packages presented as one install flow.
**Usage:** "The MPKG installs the app, helper, and preferences pane together."
**Related:** PKG, component package, distribution

### payload (installer)
**Meaning:** The files an installer lays down, distinguished from scripts and metadata that drive installation.
**Usage:** "The payload is signed separately from the installer script."
**Related:** PKG, MSI, bill of materials

### BOM (bill of materials)
**Meaning:** macOS's manifest of installed files, owners, and permission hashes enabling uninstall and verification.
**Usage:** "The BOM lists every file the PKG touched, including the helper."
**Related:** PKG, payload, receipt

### install receipt
**Meaning:** Records kept by a package manager (pkgutil, dpkg) describing an installed package for removal and upgrades.
**Usage:** "Check the install receipt before claiming the package is present."
**Related:** BOM, PKG, dpkg

### AppImage
**Meaning:** A portable, self-contained Linux executable bundling app and libraries in a single mountable file.
**Usage:** "AppImage runs anywhere without installation or root."
**Related:** Flatpak, Snap, squashfs

### Flatpak
**Meaning:** A sandboxed Linux distribution system with runtimes, portals, and per-app isolated filesystems.
**Usage:** "Flatpak's portal asks permission before opening files outside the sandbox."
**Related:** sandbox, portal, runtime

### Snap
**Meaning:** Canonical's transactional Linux package system with squashfs confinement and automatic refresh.
**Usage:** "Snap confinement broke the plugin that loaded arbitrary libraries."
**Related:** confinement, squashfs, channels

### squashfs
**Meaning:** A compressed read-only filesystem backing AppImages and Snaps.
**Usage:** "Mount the squashfs image to inspect the AppImage contents."
**Related:** AppImage, Snap, mount

### deb package (.deb)
**Meaning:** Debian-family Linux package format installed by dpkg/apt with maintainer scripts and control metadata.
**Usage:** "The .deb postinst script registers the systemd service."
**Related:** dpkg, RPM, maintainer scripts

### RPM package
**Meaning:** The Red Hat-family binary package format managed by rpm/dnf with scriptlets.
**Usage:** "An RPM scriptlet failure blocks the whole transaction."
**Related:** deb, scriptlet, dnf

### maintainer script / scriptlet
**Meaning:** Install-time shell hooks (preinst, postinst, %post) run by Linux package managers around payload placement.
**Usage:** "Our maintainer script restarts the service after upgrade."
**Related:** deb, RPM, payload

### per-user install
**Meaning:** Installation scoped to one user account, typically into the user profile without elevation.
**Usage:** "Offer a per-user install so nobody needs admin rights."
**Related:** per-machine install, AppData, elevation

### per-machine install
**Meaning:** Installation scoped to all users, typically requiring elevation and writing to system locations.
**Usage:** "Per-machine means HKLM, Program Files, and a UAC prompt."
**Related:** per-user install, HKLM, MSI

### silent install (/S, /qn)
**Meaning:** An unattended installation mode suppressing UI for enterprise or scripted deployment.
**Usage:** "Run the silent install with /S and log to a file."
**Related:** quiet install, enterprise deployment, logging

### quiet install (/qn, /quiet)
**Meaning:** MSI's fully suppressed-UI mode, optionally with logging via /l*v.
**Usage:** "msiexec /i app.msi /qn /norestart is the enterprise standard."
**Related:** silent install, msiexec, logging

### msiexec
**Meaning:** Windows' command-line driver for MSI install, repair, uninstall, and administrative images.
**Usage:** "Capture the msiexec log to see which custom action failed."
**Related:** MSI, Windows Installer service, logging

### code signing (installer)
**Meaning:** Cryptographically signing installer binaries/packages so the OS can verify publisher and integrity.
**Usage:** "An unsigned installer triggers SmartScreen and loses user trust."
**Related:** Authenticode, Developer ID, timestamping

### Authenticode
**Meaning:** Microsoft's code-signing technology for executables and installers using X.509 certificates.
**Usage:** "Authenticode-sign the EXE and the MSI with the same EV certificate."
**Related:** code signing, EV certificate, SmartScreen

### timestamping (signing)
**Meaning:** Recording trusted time in a signature so it stays valid after the certificate expires.
**Usage:** "Timestamp every signature or old installers break after cert expiry."
**Related:** Authenticode, certificate expiry, countersignature

### EV certificate (Extended Validation)
**Meaning:** A rigorously verified code-signing certificate historically granting immediate SmartScreen reputation.
**Usage:** "The EV certificate buys instant reputation on day one."
**Related:** code signing, SmartScreen, OV certificate

### OV certificate (Organization Validation)
**Meaning:** A standard organization-verified code-signing certificate that builds reputation over time.
**Usage:** "OV-signed downloads grow SmartScreen reputation with install counts."
**Related:** EV certificate, SmartScreen, reputation

### notarized installer
**Meaning:** A macOS installer package scanned, signed, and ticketed by Apple for Gatekeeper approval.
**Usage:** "Notarize the PKG or Gatekeeper blocks it on first launch."
**Related:** notarization, Gatekeeper, stapler

### installer privilege escalation
**Meaning:** Temporarily elevating install-time operations to write system locations or install services.
**Usage:** "Privilege escalation should be narrow, brief, and auditable."
**Related:** UAC, sudo, per-machine install

### downgrade protection (installer)
**Meaning:** Blocking installation of an older version over a newer one to prevent regressions and attacks.
**Usage:** "The MSI major-upgrade logic refuses silent downgrades."
**Related:** upgrade, version comparison, rollback

### major upgrade
**Meaning:** MSI technique replacing the previous version wholesale with a new product code.
**Usage:** "A major upgrade deletes the old install folder before laying down new files."
**Related:** MSI, product code, upgrade code

### upgrade code
**Meaning:** The stable GUID linking all versions of an MSI product family for upgrade detection.
**Usage:** "Keep the upgrade code constant or the old version stays orphaned."
**Related:** major upgrade, product code, MSI

### product code
**Meaning:** The per-version GUID identifying one exact MSI release.
**Usage:** "Every build gets a new product code; the upgrade code stays fixed."
**Related:** upgrade code, MSI, GUID

### rollback (install)
**Meaning:** Undoing a failed installation transaction, restoring files, registry, and services to their prior state.
**Usage:** "MSI rollback removed the half-written service configuration."
**Related:** Windows Installer service, transaction, custom action

### administrative image (/a)
**Meaning:** An extracted MSI tree administrators can customize and redeploy over the network.
**Usage:** "Create an administrative image to patch the share copy centrally."
**Related:** MSI, enterprise deployment, transform

### self-extracting executable
**Meaning:** An executable that contains and unpacks its own payload when run.
**Usage:** "The self-extracting executable made patching trivial but signing hard."
**Related:** NSIS, bootstrapper, stub

### stub (installer stub)
**Meaning:** The small front executable of a self-extracting archive that expands the compressed payload.
**Usage:** "A corrupt stub means the whole download fails to start."
**Related:** self-extracting executable, compression, payload

### compression (installer)
**Meaning:** Shrinking installed payloads inside the package, traded against install time and memory.
**Usage:** "High compression halves the download but doubles install time."
**Related:** payload, LZMA, delta compression

### LZMA compression
**Meaning:** The high-ratio compression algorithm commonly used by NSIS and Inno Setup installers.
**Usage:** "LZMA at solid block squeezed the payload past the size budget."
**Related:** compression, NSIS, Inno Setup

### portal (Flatpak portal)
**Meaning:** A host-mediated IPC service brokers granting sandboxed apps controlled access to files, cameras, and notifications.
**Usage:** "The file portal returns a FUSE path the sandbox can open."
**Related:** Flatpak, sandbox, permission

### runtime (Flatpak runtime)
**Meaning:** A shared, versioned set of libraries every Flatpak app on a platform version depends on.
**Usage:** "Missing the platform runtime means Flatpak refuses to launch the app."
**Related:** Flatpak, SDK, dependencies

### confinement (Snap confinement)
**Meaning:** Snap's sandbox profile restricting a packaged app's filesystem and device access by interfaces.
**Usage:** "Classic confinement drops the interface restrictions entirely."
**Related:** Snap, interface, sandbox

### interface (Snap interface)
**Meaning:** A named Snap plug/slot granting a specific capability such as home, network, or camera.
**Usage:** "Connect the home interface or the Snap can't see user files."
**Related:** confinement, plug, slot

### plug and slot
**Meaning:** Snap's paired capability declarations: a snap's plugs consumed, another's slots provided.
**Usage:** "The plug side requests; the slot side grants the interface."
**Related:** Snap interface, confinement

### channels (Snap/Flatpak)
**Meaning:** Named streams of builds (stable, beta, edge) a package refreshes from.
**Usage:** "Users on the beta channel get fixes a week early."
**Related:** update channels, Snap, Flatpak remote

### remote (Flatpak remote)
**Meaning:** A configured repository source a Flatpak installation pulls runtimes and apps from.
**Usage:** "Add the vendor remote so updates come from our own repo."
**Related:** Flatpak, repository, OSTree

### OSTree
**Meaning:** Git-like content-addressed filesystem versioning underpinning Flatpak atomic updates.
**Usage:** "OSTree makes rollback a matter of checking out the old commit."
**Related:** Flatpak, atomic update, rollback

### atomic update
**Meaning:** An update applied all-or-nothing so the system never sees a half-updated application.
**Usage:** "Atomic updates mean a power cut mid-install leaves the old version intact."
**Related:** OSTree, transaction, rollback

### transactional packaging
**Meaning:** Package installation as a staged transaction committed or abandoned as a unit.
**Usage:** "Transactional packaging lets us test the new version before switching."
**Related:** atomic update, MSI transaction, rollback

### differential patching (install)
**Meaning:** Delivering only changed bytes between versions instead of the full payload.
**Usage:** "Differential patching cut update size by 90 percent."
**Related:** delta update, binary patching, compression

### uninstaller (generated)
**Meaning:** An installer-created executable reversing installation by removing registered files, keys, and services.
**Usage:** "The generated uninstaller left the Run key behind: classic bug."
**Related:** uninstall registry key, Programs and Features, cleanup

### leftover files
**Meaning:** Files, keys, or services an uninstaller fails to remove, a common quality complaint.
**Usage:** "Leftover files in AppData made the reinstall behave like an upgrade."
**Related:** uninstaller, cleanup, per-user install

### prerequisite check
**Meaning:** Installer logic verifying OS version, runtime, disk space, and architecture before committing.
**Usage:** "A prerequisite check caught the missing .NET runtime early."
**Related:** bootstrapper, Burn, system requirements

### disk space check
**Meaning:** Installation-time verification of free space at target and temporary locations.
**Usage:** "The disk space check should account for temp extraction plus payload."
**Related:** prerequisite check, temp folder, payload

### install logging
**Meaning:** Verbose installer transcripts (msiexec /l*v, PKG receipts) diagnosing failures on user machines.
**Usage:** "Ask for install logging before guessing at the failure."
**Related:** msiexec, /l*v, diagnostics
