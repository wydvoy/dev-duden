# Installers and Packaging

### MSI (Microsoft Installer)
**Meaning:** Windows' transactional installer format and service handling per-machine deployment, rollback, and advertised features.
**Usage:** "Ship as MSI so enterprise IT can deploy it silently via Group Policy."
**Related:** MSIX, Windows Installer service, transform
**Plain:** Windows' installer file format and service. It installs software for the whole computer as one all-or-nothing step, can undo a failed install, and can list features before installing them.
**Simple:** IT sends one installer to every office laptop overnight; if anything fails on one, that laptop goes back exactly as before.

### Windows Installer service
**Meaning:** The Windows service executing MSI transactions with rollback and repair support.
**Usage:** "The Windows Installer service rolled back when a custom action failed."
**Related:** MSI, custom action, rollback
**Plain:** The part of Windows that actually carries out MSI installs, undoing them if a step fails and repairing them when files go missing.
**Simple:** A furniture assembler builds your bookshelf; if a piece breaks halfway, they take everything apart, leaving the room as before.

### MSIX
**Meaning:** Microsoft's modern packaged-app deployment format with containerized installs and declarative manifest registration.
**Usage:** "MSIX gives us per-user install and instant clean uninstall."
**Related:** MSI, packaged app, AppxManifest
**Plain:** Microsoft's newer app package format. Apps install into a contained space and register themselves through a description file, so they can be removed cleanly.
**Simple:** An app arrives in a sealed box that sits neatly on your shelf; removing it leaves no crumbs behind.

### AppxManifest / Package.appxmanifest
**Meaning:** The XML manifest declaring an MSIX/UWP package's identity, capabilities, and extensions.
**Usage:** "The AppxManifest registers the protocol handler and file types."
**Related:** MSIX, package identity, capability
**Plain:** A description file inside an MSIX package that states the app's identity, what it is allowed to do, and how it hooks into Windows.
**Simple:** A passport-style card inside an app's box lists its name, maker, and which file types it can open.

### package identity
**Meaning:** The unique name-publisher-version triple identifying an installed MSIX package.
**Usage:** "Package identity lets the OS route protocol activations to us."
**Related:** MSIX, AppxManifest, full trust
**Plain:** The unique combination of name, publisher and version that tells Windows exactly which MSIX package is installed.
**Simple:** A library tracks each book by title, publisher and edition, so the right copy is found every time.

### AppX / APPXBUNDLE
**Meaning:** Legacy and multi-architecture forms of Microsoft's packaged application formats.
**Usage:** "Publish an APPXBUNDLE so x64 and ARM64 ship in one file."
**Related:** MSIX, package identity, architecture
**Plain:** Microsoft's older app package format (AppX) and its bundle form, which holds versions for several kinds of processors in one file.
**Simple:** One gift box holds the same toy with two plug styles, and each house takes the one that fits its outlets.

### NSIS (Nullsoft Scriptable Install System)
**Meaning:** A lightweight Windows installer authoring system driven by declarative scripts.
**Usage:** "The NSIS script bundles the runtime and writes the uninstaller."
**Related:** Inno Setup, installer script, self-extracting exe
**Plain:** A lightweight tool for making Windows installers. A developer writes a script describing what to install, and the tool turns it into a setup program.
**Simple:** You write a short checklist, like 'copy these files, add a desktop icon', and it becomes a clickable setup wizard.

### Inno Setup
**Meaning:** A popular free Windows installer compiler using Pascal Script for setup logic.
**Usage:** "Inno Setup handles the per-user versus per-machine choice screen."
**Related:** NSIS, Pascal Script, code signing
**Plain:** A free, widely used tool that builds Windows installers, with setup decisions written in a small programming language called Pascal Script.
**Simple:** A free kit lets you build the 'Next, Next, Finish' screens people click through when installing a game.

### WiX Toolset
**Meaning:** Microsoft-origin toolkit authoring MSI and MSIX packages from XML source.
**Usage:** "WiX builds the MSI, Burn bundles the bootstrapper chain."
**Related:** MSI, MSIX, Burn
**Plain:** A toolkit, originally from Microsoft, that builds MSI and MSIX installer packages from descriptions written in XML (a structured text format).
**Simple:** You fill in a detailed form describing your app's files and shortcuts, and a machine turns it into a ready installer.

### Burn (WiX bundle)
**Meaning:** WiX bootstrapper engine installing prerequisite chains before the main package.
**Usage:** "Burn installs the runtime first, then the MSI payload."
**Related:** WiX Toolset, bootstrapper, prerequisite
**Plain:** The part of WiX that installs a chain of required pieces first, then installs the main package.
**Simple:** Before setting up the game console, a helper plugs in the power strip and the router, then the console.

### bootstrapper
**Meaning:** A small front-end executable installing prerequisites then handing off to the main installer.
**Usage:** "The bootstrapper checks for the WebView2 runtime before setup runs."
**Related:** Burn, prerequisite, provisioning
**Plain:** A small program you run first. It installs any missing required pieces, then hands over to the main installer.
**Simple:** You click Setup; a tiny launcher installs a missing helper first, then opens the real installer.

### custom action (MSI)
**Meaning:** A script or executable run during an MSI transaction to perform install-time work.
**Usage:** "A failing custom action rolls back the whole MSI transaction."
**Related:** MSI, Windows Installer service, deferred execution
**Plain:** A script or program that runs during an MSI install to do extra setup work the standard installer doesn't handle on its own.
**Simple:** While a game installs, an extra step creates your player folder and sets up a starter save.

### deferred execution
**Meaning:** MSI custom-action scheduling inside the install transaction, running with system privileges at commit time.
**Usage:** "Deferred custom actions run after files land, in the SYSTEM context."
**Related:** custom action, immediate execution, transaction
**Plain:** An MSI extra step is scheduled to run later inside the all-or-nothing install, when changes are being applied, with full system power instead of the user's.
**Simple:** Movers note 'hang the painting' and do it only once all furniture is in, using the building manager's master key.

### transform (.mst)
**Meaning:** An MSI database overlay customizing a base package for a deployment scenario such as language or licensing.
**Usage:** "Ship an .mst transform so each region gets its branding."
**Related:** MSI, customization, enterprise deployment
**Plain:** A layer of changes applied on top of a base MSI installer to customize it for a situation, such as a language or license, without editing the original.
**Simple:** A clear overlay on the same map adds local street names for each city, while the base map stays untouched.

### advertised installation
**Meaning:** An MSI feature registered but not yet installed, materializing on first use.
**Usage:** "Advertised features appear in Programs and Features before downloading payload."
**Related:** MSI, feature states, on-demand install
**Plain:** An MSI feature is registered on the computer and shows up as available, but its files are only installed the first time someone uses it.
**Simple:** A menu lists the dessert, but the kitchen only bakes it when someone actually orders it.

### repair install
**Meaning:** Re-running installer logic to restore missing or corrupted registered files and entries.
**Usage:** "Run a repair install to restore the deleted shortcuts."
**Related:** MSI, maintenance mode, Programs and Features
**Plain:** Running the installer again to put back files and settings that went missing or got damaged.
**Simple:** Your game's desktop icon got deleted; choosing Repair in the installer brings it back.

### Programs and Features (Apps & features)
**Meaning:** Windows Settings/Control Panel surface listing installed apps and their uninstall entries.
**Usage:** "Register a proper uninstall entry so we show up in Apps & features."
**Related:** uninstall key, Add/Remove Programs, MSI
**Plain:** The Windows screen in Settings or Control Panel that lists installed apps and lets you uninstall them.
**Simple:** You open your computer's list of installed apps, find the old game, and click Uninstall.

### uninstall registry key
**Meaning:** The HKLM/HKCU Uninstall key entry describing display name, version, size, and uninstall command.
**Usage:** "The missing uninstall registry key made the app invisible to IT tooling."
**Related:** Programs and Features, registry, DisplayName
**Plain:** An entry in the Windows settings database describing an installed app: its name, version, size and the command that removes it.
**Simple:** Each installed app leaves an index card in a drawer with its name, version, and how to remove it.

### DMG (Apple Disk Image)
**Meaning:** macOS's compressed, mountable disk-image container commonly used to distribute apps.
**Usage:** "The DMG mounts read-only and prompts the user to drag the app to Applications."
**Related:** PKG, volume, UDIF
**Plain:** A compressed disk image file used on Macs to distribute apps. Opening it shows its contents like a plugged-in drive.
**Simple:** You download a file, double-click it, and a window appears like a USB stick, showing an app to drag into Applications.

### PKG (Apple package)
**Meaning:** macOS's installer package format running scripts and payload installation, optionally with privilege escalation.
**Usage:** "The PKG installs the privileged helper into /Library."
**Related:** DMG, installer scripts, payload
**Plain:** The Mac installer package format. It places files and runs setup scripts, and can ask for administrator permission to install into protected locations.
**Simple:** You double-click a Mac installer, click Continue, type your password, and it places pieces in protected folders for you.

### MPKG (meta-package)
**Meaning:** A package bundling multiple component packages presented as one install flow.
**Usage:** "The MPKG installs the app, helper, and preferences pane together."
**Related:** PKG, component package, distribution
**Plain:** A package that bundles several smaller installer packages and presents them as a single installation.
**Simple:** One gift bag holds a phone, case and charger, and you unwrap them all in one go.

### payload (installer)
**Meaning:** The files an installer lays down, distinguished from scripts and metadata that drive installation.
**Usage:** "The payload is signed separately from the installer script."
**Related:** PKG, MSI, bill of materials
**Plain:** The actual files an installer puts on your computer, as opposed to the scripts and information that control how installing happens.
**Simple:** In a flat-pack furniture box, the wooden panels are what you keep; the instruction sheet only guides putting them together.

### BOM (bill of materials)
**Meaning:** macOS's manifest of installed files, owners, and permission hashes enabling uninstall and verification.
**Usage:** "The BOM lists every file the PKG touched, including the helper."
**Related:** PKG, payload, receipt
**Plain:** A Mac record of the files an installer placed, with their owners, permissions and checksums (fingerprints), used later to uninstall or verify them.
**Simple:** A moving company keeps a list of every box placed in each room, so they can check or remove them later.

### install receipt
**Meaning:** Records kept by a package manager (pkgutil, dpkg) describing an installed package for removal and upgrades.
**Usage:** "Check the install receipt before claiming the package is present."
**Related:** BOM, PKG, dpkg
**Plain:** A record a package manager keeps about an installed package, describing it so it can later be removed or upgraded.
**Simple:** The store keeps a record of the couch you bought, so later returns or swaps go smoothly.

### AppImage
**Meaning:** A portable, self-contained Linux executable bundling app and libraries in a single mountable file.
**Usage:** "AppImage runs anywhere without installation or root."
**Related:** Flatpak, Snap, squashfs
**Plain:** A single Linux file that contains an app and the extra pieces it needs. You run it directly, without installing anything or needing administrator rights.
**Simple:** You download one file, double-click it, and the app opens; deleting the file removes it.

### Flatpak
**Meaning:** A sandboxed Linux distribution system with runtimes, portals, and per-app isolated filesystems.
**Usage:** "Flatpak's portal asks permission before opening files outside the sandbox."
**Related:** sandbox, portal, runtime
**Plain:** A Linux app distribution system where each app runs walled off with its own files, shares common libraries, and asks for access through gatekeeper services.
**Simple:** Each app lives in its own room; to open your photos, it must ask you at the door first.

### Snap
**Meaning:** Canonical's transactional Linux package system with squashfs confinement and automatic refresh.
**Usage:** "Snap confinement broke the plugin that loaded arbitrary libraries."
**Related:** confinement, squashfs, channels
**Plain:** Canonical's Linux package system. Apps come packed in compressed images, stay confined to limited permissions, install as all-or-nothing steps, and update automatically.
**Simple:** Each app sits in its own fenced yard, and new versions replace old ones by themselves without you doing anything.

### squashfs
**Meaning:** A compressed read-only filesystem backing AppImages and Snaps.
**Usage:** "Mount the squashfs image to inspect the AppImage contents."
**Related:** AppImage, Snap, mount
**Plain:** A compressed, read-only file system that packs many files into one image; AppImages and Snaps are built on it.
**Simple:** A vacuum-sealed bag shrinks a pile of clothes; you can see everything through the plastic but can't add anything.

### deb package (.deb)
**Meaning:** Debian-family Linux package format installed by dpkg/apt with maintainer scripts and control metadata.
**Usage:** "The .deb postinst script registers the systemd service."
**Related:** dpkg, RPM, maintainer scripts
**Plain:** The package format for Debian and related Linux systems. It holds files, descriptive information and scripts that run during install, and is installed by tools like apt.
**Simple:** You download one file, open it, and the software installer sets up the app and its background task.

### RPM package
**Meaning:** The Red Hat-family binary package format managed by rpm/dnf with scriptlets.
**Usage:** "An RPM scriptlet failure blocks the whole transaction."
**Related:** deb, scriptlet, dnf
**Plain:** The package format of Red Hat-family Linux systems, managed by tools like dnf, including small scripts that run during installation.
**Simple:** An app arrives in a labeled box with setup notes taped on, which the installer follows while unpacking.

### maintainer script / scriptlet
**Meaning:** Install-time shell hooks (preinst, postinst, %post) run by Linux package managers around payload placement.
**Usage:** "Our maintainer script restarts the service after upgrade."
**Related:** deb, RPM, payload
**Plain:** Small scripts that Linux package managers run before or after placing an app's files, for example to set things up or restart a background service.
**Simple:** After movers place your washing machine, a technician automatically hooks up the water and runs a test.

### per-user install
**Meaning:** Installation scoped to one user account, typically into the user profile without elevation.
**Usage:** "Offer a per-user install so nobody needs admin rights."
**Related:** per-machine install, AppData, elevation
**Plain:** Installing an app for only one user account, usually into that user's own folders, so no administrator permission is needed.
**Simple:** You install a game just for your account on the family computer, without asking a parent for the password.

### per-machine install
**Meaning:** Installation scoped to all users, typically requiring elevation and writing to system locations.
**Usage:** "Per-machine means HKLM, Program Files, and a UAC prompt."
**Related:** per-user install, HKLM, MSI
**Plain:** Installing an app for every account on the computer, usually into system folders, which requires administrator permission.
**Simple:** A parent enters the main password once, and the app appears for everyone on the family computer.

### silent install (/S, /qn)
**Meaning:** An unattended installation mode suppressing UI for enterprise or scripted deployment.
**Usage:** "Run the silent install with /S and log to a file."
**Related:** quiet install, enterprise deployment, logging
**Plain:** Running an installer with no windows or questions, so a script or company IT tools can do it automatically.
**Simple:** Overnight, every office laptop gets the new app without anyone clicking Next or seeing a window.

### quiet install (/qn, /quiet)
**Meaning:** MSI's fully suppressed-UI mode, optionally with logging via /l*v.
**Usage:** "msiexec /i app.msi /qn /norestart is the enterprise standard."
**Related:** silent install, msiexec, logging
**Plain:** MSI's mode that hides all installer screens entirely, optionally writing a detailed log file of what happened.
**Simple:** The app installs with no pop-ups at all, leaving only a diary of what it did for IT to read later.

### msiexec
**Meaning:** Windows' command-line driver for MSI install, repair, uninstall, and administrative images.
**Usage:** "Capture the msiexec log to see which custom action failed."
**Related:** MSI, Windows Installer service, logging
**Plain:** The Windows command-line program that runs MSI packages to install, repair or uninstall them, or to unpack them for sharing over a network.
**Simple:** Typing one instruction tells the computer to install this app, fix that one, or remove another.

### code signing (installer)
**Meaning:** Cryptographically signing installer binaries/packages so the OS can verify publisher and integrity.
**Usage:** "An unsigned installer triggers SmartScreen and loses user trust."
**Related:** Authenticode, Developer ID, timestamping
**Plain:** Digitally signing installers so the operating system can confirm who published them and that nothing changed since.
**Simple:** A bottle with the brewer's wax seal: if the seal is genuine and unbroken, you know who made it and nobody tampered.

### Authenticode
**Meaning:** Microsoft's code-signing technology for executables and installers using X.509 certificates.
**Usage:** "Authenticode-sign the EXE and the MSI with the same EV certificate."
**Related:** code signing, EV certificate, SmartScreen
**Plain:** Microsoft's technology for digitally signing programs and installers, using standard digital certificates to prove who published them.
**Simple:** Before running a download, Windows shows 'Verified publisher: Acme Games' because the file carries Acme's tamper-proof seal.

### timestamping (signing)
**Meaning:** Recording trusted time in a signature so it stays valid after the certificate expires.
**Usage:** "Timestamp every signature or old installers break after cert expiry."
**Related:** Authenticode, certificate expiry, countersignature
**Plain:** A trusted time is recorded in a signature, proving it was made while the certificate was valid, so the signature keeps working after the certificate expires.
**Simple:** A notary stamps the date on your contract, so it stays valid even after the notary's license later expires.

### EV certificate (Extended Validation)
**Meaning:** A code-signing certificate issued after a stricter identity check, with the key kept on secure hardware. It once gave immediate SmartScreen trust, but no longer does. It is still required in some cases, such as registering for driver signing.
**Usage:** "Don't pay extra for an EV certificate just to avoid the SmartScreen warning, that stopped working."
**Related:** code signing, SmartScreen, OV certificate
**Plain:** A code-signing certificate issued only after a thorough identity check. It used to avoid Windows' download warning at once, but that advantage is gone.
**Simple:** A gold membership that used to let you skip the queue. The card is still gold, but now you wait like everyone else.

### OV certificate (Organization Validation)
**Meaning:** A code-signing certificate that confirms the organization behind a program. For SmartScreen it now counts the same as the more expensive EV type: both start without reputation and earn it through downloads.
**Usage:** "An OV certificate is enough for our installer, the warning fades as downloads add up."
**Related:** EV certificate, SmartScreen, reputation
**Plain:** A standard code-signing certificate confirming that the organization exists. Programs signed with it earn Windows' trust gradually.
**Simple:** A new shop with a registered business license still has to earn good reviews before people line up.

### notarized installer
**Meaning:** A macOS installer package scanned, signed, and ticketed by Apple for Gatekeeper approval.
**Usage:** "Notarize the PKG or Gatekeeper blocks it on first launch."
**Related:** notarization, Gatekeeper, stapler
**Plain:** A Mac installer that Apple has scanned, signed and given a ticket for, so the Mac's built-in security check approves it.
**Simple:** You open a new app and your Mac lets it run without warnings, because Apple already checked it and gave it a pass.

### installer privilege escalation
**Meaning:** Temporarily elevating install-time operations to write system locations or install services.
**Usage:** "Privilege escalation should be narrow, brief, and auditable."
**Related:** UAC, sudo, per-machine install
**Plain:** An installer can ask for temporary administrator rights when a step needs to change a protected part of the computer.
**Simple:** A printer installer asks for permission to add a system service. Once installed, you can print from your regular account.

### downgrade protection (installer)
**Meaning:** Blocking installation of an older version over a newer one to prevent regressions and attacks.
**Usage:** "The MSI major-upgrade logic refuses silent downgrades."
**Related:** upgrade, version comparison, rollback
**Plain:** The installer refuses to put an older version over a newer one, preventing returning bugs and attacks that rely on outdated versions.
**Simple:** Your game won't let you install last year's version over this year's, so fixed bugs stay fixed.

### major upgrade
**Meaning:** MSI technique replacing the previous version wholesale with a new product code.
**Usage:** "A major upgrade deletes the old install folder before laying down new files."
**Related:** MSI, product code, upgrade code
**Plain:** An MSI approach where a new version fully replaces the previous one, using a new product code (the ID for one exact release).
**Simple:** Instead of patching your old bike, the shop takes it away and hands you a brand-new model.

### upgrade code
**Meaning:** The stable GUID linking all versions of an MSI product family for upgrade detection.
**Usage:** "Keep the upgrade code constant or the old version stays orphaned."
**Related:** major upgrade, product code, MSI
**Plain:** A permanent ID shared by every version of an MSI product, letting the installer recognize earlier versions of the same product.
**Simple:** Every edition of a cookbook series shares one series number, so the store knows the new one replaces the old.

### product code
**Meaning:** The per-version GUID identifying one exact MSI release.
**Usage:** "Every build gets a new product code; the upgrade code stays fixed."
**Related:** upgrade code, MSI, GUID
**Plain:** An ID unique to one exact MSI release; each new version gets its own.
**Simple:** Each printing of a book gets its own number, so you can tell the first printing from the second.

### rollback (install)
**Meaning:** Undoing a failed installation transaction, restoring files, registry, and services to their prior state.
**Usage:** "MSI rollback removed the half-written service configuration."
**Related:** Windows Installer service, transaction, custom action
**Plain:** When an install fails partway, everything it changed, such as files, settings and background services, is put back the way it was before.
**Simple:** Halfway through assembling a shelf a piece is missing, so you take it all apart and the room looks untouched.

### administrative image (/a)
**Meaning:** An extracted MSI tree administrators can customize and redeploy over the network.
**Usage:** "Create an administrative image to patch the share copy centrally."
**Related:** MSI, enterprise deployment, transform
**Plain:** An unpacked copy of an MSI installer's files that administrators can customize and then install from across the company network.
**Simple:** IT unpacks the app once into a shared folder, tweaks the settings, and every office computer installs from there.

### self-extracting executable
**Meaning:** An executable that contains and unpacks its own payload when run.
**Usage:** "The self-extracting executable made patching trivial but signing hard."
**Related:** NSIS, bootstrapper, stub
**Plain:** A program that carries its own packed files inside it and unpacks them when you run it.
**Simple:** You double-click one file and it opens itself up, spilling out all the files it was carrying.

### stub (installer stub)
**Meaning:** The small front executable of a self-extracting archive that expands the compressed payload.
**Usage:** "A corrupt stub means the whole download fails to start."
**Related:** self-extracting executable, compression, payload
**Plain:** The small program at the front of a self-unpacking file whose job is to expand the packed contents behind it.
**Simple:** A tiny pull tab on a vacuum-packed bag: pull it, and the whole bag opens up.

### compression (installer)
**Meaning:** Shrinking installed payloads inside the package, traded against install time and memory.
**Usage:** "High compression halves the download but doubles install time."
**Related:** payload, LZMA, delta compression
**Plain:** Squeezing the files inside an installer to make it smaller, at the cost of more time and memory when unpacking during install.
**Simple:** A suitcase packed with vacuum bags holds more, but unpacking takes longer when you arrive.

### LZMA compression
**Meaning:** The high-ratio compression algorithm commonly used by NSIS and Inno Setup installers.
**Usage:** "LZMA at solid block squeezed the payload past the size budget."
**Related:** compression, NSIS, Inno Setup
**Plain:** A compression method that shrinks files very well, commonly used by the NSIS and Inno Setup installer tools.
**Simple:** A super-tight packing trick fits a whole wardrobe into a carry-on bag, and many setup programs use it.

### portal (Flatpak portal)
**Meaning:** A host-mediated IPC service brokers granting sandboxed apps controlled access to files, cameras, and notifications.
**Usage:** "The file portal returns a FUSE path the sandbox can open."
**Related:** Flatpak, sandbox, permission
**Plain:** A service run by the host system that walled-off (sandboxed) Flatpak apps ask for access to files, cameras or notifications, granting only controlled access.
**Simple:** An app in its own room wants a photo, so it asks the front desk, which lets you pick one to pass in.

### runtime (Flatpak runtime)
**Meaning:** A shared, versioned set of libraries every Flatpak app on a platform version depends on.
**Usage:** "Missing the platform runtime means Flatpak refuses to launch the app."
**Related:** Flatpak, SDK, dependencies
**Plain:** A shared, versioned set of libraries (ready-made code) that every Flatpak app built for a given platform version relies on.
**Simple:** Many apartments share one building's water and power, so no tenant needs their own generator.

### confinement (Snap confinement)
**Meaning:** Snap's sandbox profile restricting a packaged app's filesystem and device access by interfaces.
**Usage:** "Classic confinement drops the interface restrictions entirely."
**Related:** Snap, interface, sandbox
**Plain:** Snap, a Linux app packaging format, wraps each app in a protective box. The app can only reach the files and devices it has been allowed through named permissions.
**Simple:** A game is placed in a fenced yard. It can use the swing it was given, but cannot wander into the house.

### interface (Snap interface)
**Meaning:** A named Snap plug/slot granting a specific capability such as home, network, or camera.
**Usage:** "Connect the home interface or the Snap can't see user files."
**Related:** confinement, plug, slot
**Plain:** A named permission in a Snap package, such as home, network or camera. Connecting one gives the app that specific ability and nothing more.
**Simple:** A photo app gets the "camera" key. It can now take pictures, but it still cannot open your music folder.

### plug and slot
**Meaning:** Snap's paired capability declarations: a snap's plugs consumed, another's slots provided.
**Usage:** "The plug side requests; the slot side grants the interface."
**Related:** Snap interface, confinement
**Plain:** In Snap, one app's plug asks for an ability, and another app's or the system's slot offers it. Connecting the two grants that ability.
**Simple:** A lamp's plug goes into a wall socket. Only once they're joined does the lamp get power to light up.

### channels (Snap/Flatpak)
**Meaning:** Named streams of builds (stable, beta, edge) a package refreshes from.
**Usage:** "Users on the beta channel get fixes a week early."
**Related:** update channels, Snap, Flatpak remote
**Plain:** Named update streams, such as stable, beta or edge, that an installed package follows. The app gets new builds from whichever stream it is set to.
**Simple:** Two friends have the same game. One follows the test version and gets new levels sooner; the other waits for the polished release.

### remote (Flatpak remote)
**Meaning:** A configured repository source a Flatpak installation pulls runtimes and apps from.
**Usage:** "Add the vendor remote so updates come from our own repo."
**Related:** Flatpak, repository, OSTree
**Plain:** A source of apps that a Flatpak installation (a Linux app packaging format) is set up to use. Apps and their shared support files are downloaded and updated from it.
**Simple:** Your phone's app list includes a second shop run by your school. School apps now install and update from there.

### OSTree
**Meaning:** Git-like content-addressed filesystem versioning underpinning Flatpak atomic updates.
**Usage:** "OSTree makes rollback a matter of checking out the old commit."
**Related:** Flatpak, atomic update, rollback
**Plain:** A storage system that keeps versions of a whole set of files, much like saved snapshots. Flatpak uses it so an update switches cleanly to the new version, and the old one can be restored.
**Simple:** A game saves a full snapshot before each update. If the new version breaks, you load the earlier snapshot and play on.

### atomic update
**Meaning:** An update applied all-or-nothing so the system never sees a half-updated application.
**Usage:** "Atomic updates mean a power cut mid-install leaves the old version intact."
**Related:** OSTree, transaction, rollback
**Plain:** An update that happens completely or not at all. The app is never left half old and half new, even if something interrupts it.
**Simple:** The power cuts out while your game updates. When you turn it back on, the old version still works perfectly.

### transactional packaging
**Meaning:** Package installation as a staged transaction committed or abandoned as a unit.
**Usage:** "Transactional packaging lets us test the new version before switching."
**Related:** atomic update, MSI transaction, rollback
**Plain:** Installing software as one prepared batch of changes. The whole batch is either applied together or thrown away together, never left partly done.
**Simple:** You pack a whole moving van first. Either the full van drives to the new house, or everything stays home.

### differential patching (install)
**Meaning:** Delivering only changed bytes between versions instead of the full payload.
**Usage:** "Differential patching cut update size by 90 percent."
**Related:** delta update, binary patching, compression
**Plain:** An update method that sends only the parts of the program that changed between versions, instead of downloading the whole program again.
**Simple:** Instead of reprinting a whole book for one corrected page, the publisher mails you just that new page.

### uninstaller (generated)
**Meaning:** An installer-created executable reversing installation by removing registered files, keys, and services.
**Usage:** "The generated uninstaller left the Run key behind: classic bug."
**Related:** uninstall registry key, Programs and Features, cleanup
**Plain:** A removal program created by the installer. It undoes the installation by deleting the files, settings and background helpers the installer recorded adding.
**Simple:** An app's installer leaves a cleanup tool behind. Running it later removes the app's files and settings from your computer.

### leftover files
**Meaning:** Files, keys, or services an uninstaller fails to remove, a common quality complaint.
**Usage:** "Leftover files in AppData made the reinstall behave like an upgrade."
**Related:** uninstaller, cleanup, per-user install
**Plain:** Files, settings or background helpers that stay on a computer after an app is uninstalled, because the removal program missed them.
**Simple:** You delete a game, but your old save folder still sits there. Reinstalling it, your old character greets you.

### prerequisite check
**Meaning:** Installer logic verifying OS version, runtime, disk space, and architecture before committing.
**Usage:** "A prerequisite check caught the missing .NET runtime early."
**Related:** bootstrapper, Burn, system requirements
**Plain:** An installer step that confirms the computer meets the requirements, such as system version, needed support software, free space and processor type, before installing anything.
**Simple:** Before setting up a big game, the installer checks your computer and warns that a required helper program is missing.

### disk space check
**Meaning:** Installation-time verification of free space at target and temporary locations.
**Usage:** "The disk space check should account for temp extraction plus payload."
**Related:** prerequisite check, temp folder, payload
**Plain:** A check during installation that enough free storage exists, both where the app will live and where temporary files are unpacked during setup.
**Simple:** Before downloading a movie, your tablet checks it has room for both the download and the unpacked copy.

### install logging
**Meaning:** Verbose installer transcripts (msiexec /l*v, PKG receipts) diagnosing failures on user machines.
**Usage:** "Ask for install logging before guessing at the failure."
**Related:** msiexec, /l*v, diagnostics
**Plain:** An installer writing a detailed record of every step it takes, so a failed installation on someone's computer can be traced afterwards.
**Simple:** An install fails on a friend's laptop. They send the step-by-step record, and you spot exactly which step broke.

### Homebrew (brew, Homebrew Cask)
**Meaning:** A popular open-source package manager for macOS, also available on Linux, that installs command-line tools via formulae and GUI apps via casks, from the brew command line.
**Usage:** "Ship a Homebrew cask so Mac users can just run brew install --cask."
**Related:** package manager, installer, Winget
**Plain:** A free tool for Mac computers that installs and updates programs by typing a short command.
**Simple:** Typing "brew install" plus a program's name, and it downloads and sets it up for you.

### ASAR archive
**Meaning:** Electron's simple read-only archive format that concatenates an app's source files into one app.asar file, which Electron reads as if it were a directory. It speeds file access on Windows and enables integrity checking; native modules must be unpacked alongside it.
**Usage:** "The native addon fails to load from inside the ASAR; add it to asarUnpack."
**Related:** Electron, Electron Fuses, electron-builder / Electron Forge (Electron packaging tools), native module
**Plain:** A single bundle file holding all the pieces of an Electron app, which the app reads like a folder.
**Simple:** Packing all your loose papers into one binder so nothing gets lost in transit.

### ClickOnce
**Meaning:** A Microsoft deployment technology for .NET desktop apps that installs per user from a web page or file share without admin rights and checks for updates automatically on launch.
**Usage:** "The internal tool still ships via ClickOnce; it updates itself when users start it."
**Related:** MSIX, auto-updater, MSI (Microsoft Installer), Squirrel.Windows
**Plain:** A Microsoft way to install a Windows business app from a link without needing admin rights, and keep it updated automatically.
**Simple:** A magazine subscription where each new issue just appears in your mailbox.

### electron-builder / Electron Forge (Electron packaging tools)
**Meaning:** Tooling that turns an Electron project into distributable installers and packages, such as NSIS, DMG, MSIX, AppImage, deb and rpm, handling code signing, notarization and auto-update metadata. Forge is the officially maintained toolchain; electron-builder is a popular community alternative.
**Usage:** "electron-builder signs, notarizes and uploads latest.yml for the auto-updater in one step."
**Related:** Electron, ASAR archive, notarization, auto-updater
**Plain:** Tools that take an Electron app and produce ready-to-install files for Windows, Mac and Linux.
**Simple:** A packing service that boxes your product differently for each country's shipping rules.

### Flathub
**Meaning:** The main public repository for Flatpak applications, from which most Linux desktops install sandboxed apps. Apps are built from submitted manifests on its build infrastructure and can be marked verified by their developers.
**Usage:** "Publish the Linux build on Flathub so it works on every distro."
**Related:** Flatpak, portal (Flatpak portal), Snap, AppImage
**Plain:** The main online store where Linux users get apps packaged in a safe, self-contained format that works across Linux versions.
**Simple:** A central farmers' market where every stall follows the same packaging rules.

### icon file (.ico / .icns)
**Meaning:** Multi-resolution application icon containers: .ico on Windows and .icns on macOS bundle the same artwork at several sizes, so the system picks a sharp version for taskbar, Dock, file lists and HiDPI displays.
**Usage:** "The taskbar icon is blurry; the .ico is missing the 256-pixel size."
**Related:** HiDPI display (Retina display, high pixel density), app bundle, installer, asset pipeline
**Plain:** A file holding an app's icon in several sizes, so it looks sharp whether shown big or tiny.
**Simple:** One logo printed in several sizes for business cards, posters and signs.

### Mac App Store
**Meaning:** Apple's storefront for macOS apps, which requires App Sandbox, App Review approval and distribution signed by Apple, and handles purchases, updates and installs. Many pro tools ship outside it, notarized, to avoid sandbox limits.
**Usage:** "The Mac App Store build can't install the plugin helper because of the sandbox."
**Related:** App Store (Apple App Store), sandbox (macOS App Sandbox), notarization, Review Guidelines (App Store Review Guidelines)
**Plain:** Apple's official shop for Mac apps. Apps there are checked by Apple and run with strict safety limits.
**Simple:** A department store that inspects every product, but won't sell certain power tools.

### Microsoft Store
**Meaning:** The Windows app storefront that distributes MSIX-packaged apps, Win32 installers and PWAs with built-in updates, licensing and payments, after certification checks.
**Usage:** "Listing in the Microsoft Store gets us silent updates and no SmartScreen warnings."
**Related:** MSIX, SmartScreen, App Store (Apple App Store), auto-updater
**Plain:** Microsoft's official app shop built into Windows, where you can install and update apps safely.
**Simple:** A mall's own shop where items are checked and come with free delivery of updates.

### portable app (no-install app)
**Meaning:** An application that runs directly from its folder, archive or removable drive without an installer, keeping its settings beside the executable instead of in system locations like the registry or user profile.
**Usage:** "Ship a portable zip too, so locked-down users can run it without admin rights."
**Related:** installer, MSIX, AppImage, Program Files
**Plain:** A program you can run straight from a folder or USB stick without installing it first. It keeps its settings with itself, not scattered around the computer.
**Simple:** Like a board game in a box: carry it anywhere and play, no need to set anything up in the house.

### PyInstaller
**Meaning:** A tool that bundles a Python application with its interpreter and dependencies into a standalone folder or single executable, so end users do not need Python installed. It analyses imports, which can miss dynamically loaded modules that need hidden-import hints.
**Usage:** "PyInstaller missed the plugin module, so add it as a hidden import in the spec file."
**Related:** Python, single-file executable, code signing, installer
**Plain:** A tool that packs a Python program and everything it needs into one runnable file or folder. People can then run it without installing Python.
**Simple:** Like packing a meal kit with every ingredient and pan included, so the cook needs nothing from their own kitchen.

### self-contained deployment (single-file publish)
**Meaning:** A .NET publishing mode that bundles the app together with its own copy of the .NET runtime, so it runs on machines without .NET installed; single-file publish further packs everything into one executable.
**Usage:** "Publish self-contained for win-x64 so customers don't have to install the runtime first."
**Related:** framework-dependent deployment, Native AOT (.NET), trimming, .NET
**Plain:** A way to ship a .NET program together with the support software it needs to run. The result can be one file that works on a computer that has nothing extra installed.
**Simple:** Like a camping lamp that comes with its own batteries instead of needing you to buy the right ones.

### Visual C++ Redistributable (VC++ runtime, vcredist)
**Meaning:** Microsoft's installable package of the C and C++ runtime libraries, such as vcruntime and msvcp DLLs, that programs built with MSVC need at run time. Missing or mismatched versions cause startup errors about missing DLLs.
**Usage:** "The crash on clean machines is just a missing VC++ Redistributable; chain it in the installer."
**Related:** MSVC, DLL, side-by-side assemblies (WinSxS), installer
**Plain:** A shared set of support files that many Windows programs written in C++ need to start. If it is missing, those programs refuse to open.
**Simple:** Like a game console that needs the right power adapter: the game is fine, but without the adapter nothing turns on.

### winget (Windows Package Manager)
**Meaning:** Microsoft's command-line package manager for Windows that installs, upgrades and removes apps from a community manifest repository and the Microsoft Store. Publishers add an app by submitting a YAML manifest pointing to their installer.
**Usage:** "Submit a winget manifest so people can just run winget install for our app."
**Related:** package manager, MSIX, Chocolatey, installer
**Plain:** A built-in Windows tool that installs and updates programs by typing a short command, instead of downloading installers from websites one by one.
**Simple:** Like ordering from a catalogue by item number instead of visiting every shop yourself.

### AppStream metadata (metainfo.xml)
**Meaning:** A cross-distribution XML format, usually a .metainfo.xml file, that describes a Linux application's name, summary, screenshots, releases and content rating so software centers and Flathub can display and search it.
**Usage:** "Flathub rejected the build because the metainfo.xml has no release notes or screenshots."
**Related:** Flatpak, desktop entry (.desktop file), software center, Flathub
**Plain:** A small description file that tells Linux app stores how to show a program: its name, pictures, summary and version history.
**Simple:** Like the back cover of a book in a shop: title, blurb and pictures that help you decide to pick it up.

### AUR (Arch User Repository, PKGBUILD)
**Meaning:** A community repository of build recipes for Arch Linux; each package is a PKGBUILD shell script describing how to fetch, build and package software, which users build locally with makepkg, often through an AUR helper.
**Usage:** "There's no official Arch package yet, but someone maintains a PKGBUILD on the AUR."
**Related:** package manager, makepkg, Arch Linux, build recipe
**Plain:** A shared collection of recipes that Arch Linux users write so others can build and install programs that are not in the official app list.
**Simple:** Like a community cookbook: you get the recipe, then cook the dish yourself in your own kitchen.

### Chocolatey (Scoop)
**Meaning:** Community-driven command-line package managers for Windows. Chocolatey wraps installers in NuGet-based packages, often needing admin rights, while Scoop installs portable apps into the user's folder without elevation.
**Usage:** "Our dev machines get set up with a Chocolatey script, but I use Scoop since it needs no admin."
**Related:** winget (Windows Package Manager), NuGet, package manager, portable app (no-install app)
**Plain:** Tools that let Windows users install and update programs by typing commands, using lists of packages that the community maintains.
**Simple:** Like a neighbourhood tool library: ask by name and it hands you the right tool, already set up.

### flatpak-builder (Flatpak manifest)
**Meaning:** The tool that builds a Flatpak app from a JSON or YAML manifest listing the app ID, runtime, SDK, sandbox permissions and the modules to download and compile, producing a reproducible build inside the sandboxed SDK.
**Usage:** "Add the libsecret module to the Flatpak manifest and rerun flatpak-builder."
**Related:** Flatpak, Flatpak sandbox, portal (Flatpak portal), AppStream metadata (metainfo.xml)
**Plain:** A tool that turns a recipe file into a Flatpak, a Linux app package that runs in its own protected space. The recipe lists what to download, build and allow.
**Simple:** Like a bread machine with a recipe card: load the card and ingredients, and it produces the same loaf every time.

### jpackage
**Meaning:** A JDK command-line tool that packages a Java application with a trimmed Java runtime into a native installer or app image, such as MSI, DMG, PKG, DEB or RPM, so users do not need Java installed.
**Usage:** "Use jlink plus jpackage so the Mac build ships as a normal DMG with its own runtime."
**Related:** jlink, JVM, installer, DMG
**Plain:** A Java tool that wraps a Java program and the Java engine it needs into a normal installer for Windows, Mac or Linux.
**Simple:** Like a toy sold with batteries already inside, so it works the moment you unwrap it.

### Native AOT (.NET)
**Meaning:** A .NET publishing mode that compiles the app ahead of time into a self-contained native executable with no JIT compiler, giving fast startup and small memory use but limiting runtime reflection and dynamic code loading.
**Usage:** "Native AOT cut startup to 30 ms, but the reflection-based serializer had to switch to source generators."
**Related:** ahead-of-time compiler (AOT), JIT compiler, trimming, self-contained deployment (single-file publish)
**Plain:** A way to turn a .NET program fully into machine code before shipping. It starts faster and uses less memory, but some flexible tricks no longer work.
**Simple:** Like cooking a meal fully before the party instead of at the table: serving is instant, but no last-minute changes.

### Snapcraft (snapcraft.yaml)
**Meaning:** The tool that builds Snap packages from a snapcraft.yaml file declaring the app's parts, build steps, base, confinement level and interfaces, then publishes them to the Snap Store on chosen channels.
**Usage:** "Switch the snapcraft.yaml to strict confinement and declare the home and network plugs."
**Related:** Snap, confinement (Snap confinement), channels (Snap/Flatpak), Flatpak
**Plain:** A tool that turns a recipe file into a Snap, a Linux app package that carries its own parts and runs in a protected space, and uploads it to the Snap store.
**Simple:** Like a shipping form that lists what goes in the box, how to pack it, and which shelf it goes on in the warehouse.

### App Installer file (.appinstaller)
**Meaning:** An XML file that tells Windows where an MSIX package is hosted and how often to check for updates. It allows updates from your own server without the Store or a custom updater.
**Usage:** "Host the appinstaller file on the intranet and Windows handles the updates."
**Related:** MSIX, update server, Microsoft Store, ClickOnce
**Plain:** A small file that shows Windows where to get an app and where to look for new versions.
**Simple:** A magazine subscription card: the shop knows where to fetch each new issue.

### package with external location (sparse package)
**Meaning:** A small signed MSIX, often a sparse package holding little more than a manifest, that gives an app installed the traditional way a package identity. The app's files stay where the existing installer put them, and features that require identity become available.
**Usage:** "Register a sparse package so our MSI app can use background tasks and the modern context menu."
**Related:** package identity, MSIX, unpackaged app, IExplorerCommand
**Plain:** Gives an older-style Windows program an official identity without changing how it is installed.
**Simple:** A member's card for someone who already lives in the building.

### Azure Artifact Signing (formerly Trusted Signing)
**Meaning:** Microsoft's managed code signing service, which keeps keys in the cloud and issues short-lived certificates, so no hardware token is needed. New files still have to earn SmartScreen reputation.
**Usage:** "Sign in CI with Azure Artifact Signing instead of plugging in the USB token."
**Related:** cloud signing, SmartScreen, Authenticode signing, OV code signing certificate
**Plain:** A Microsoft service that puts a trusted digital signature on Windows programs.
**Simple:** A notary who stamps your papers on request, so you never carry the stamp.

### Intune Win32 app (.intunewin)
**Meaning:** A way to deploy traditional Windows installers through Microsoft Intune by wrapping them with install and uninstall commands plus detection rules. A wrong detection rule leads to endless reinstalls or false failures.
**Usage:** "IT needs a silent switch and a detection rule to publish us as an Intune Win32 app."
**Related:** silent install, MDM, MSI, enterprise update control
**Plain:** How company IT departments send a normal Windows program to many computers at once.
**Simple:** A caretaker delivers a chair to every office and checks each room to see that it arrived.

### Nuitka
**Meaning:** A compiler that translates Python programs to C and builds executables or standalone folders. Unlike PyInstaller, which bundles bytecode, it produces compiled code, at the cost of long build times.
**Usage:** "Nuitka fixed our slow startup, but the CI build takes twenty minutes."
**Related:** PyInstaller, self-contained deployment, AOT Compilation, PySide6
**Plain:** Turns a Python program into a normal application that runs without installing Python.
**Simple:** Printing a translated book instead of posting the original with an interpreter.

### setup program (setup.exe, installer)
**Meaning:** A program that puts an application on a computer: copies files, installs prerequisites, creates shortcuts and registry entries, and registers an uninstaller. Deployment tools expect it to support silent installation too.
**Usage:** "The setup program should check for the runtime before copying anything."
**Related:** silent install, uninstaller, install directory (destination folder), code signing certificate
**Plain:** The program you run once to get another program onto your computer properly.
**Simple:** A furniture delivery crew that assembles the piece, places it and leaves a note on how to return it.

### package manager (desktop apps)
**Meaning:** A tool that installs, updates and removes applications by name from a repository, such as winget on Windows, Homebrew on macOS and apt, dnf or Flatpak on Linux. Publishing there means maintaining a manifest or package.
**Usage:** "Submit a winget manifest so users can install and upgrade with one command."
**Related:** winget, Homebrew cask, manifest (package manifest), auto-update
**Plain:** A tool that fetches and updates programs for you when you ask for them by name.
**Simple:** A grocery delivery list: write the item, and someone brings it and replaces it when it's old.

### app store (store distribution)
**Meaning:** A curated marketplace, such as the Microsoft Store, Mac App Store or Flathub, that reviews, hosts, installs and updates desktop apps. In return apps follow its rules on sandboxing, payments or packaging.
**Usage:** "The Mac App Store build needs sandboxing, so the global plugin folder won't work there."
**Related:** store review (certification), sandbox, sideloading (desktop), in-app purchase
**Plain:** A shop built into the computer where you get programs that have been checked.
**Simple:** A market with an inspector at the gate: stallholders follow the rules, and shoppers worry less.

### store review (certification)
**Meaning:** The automated and human checks a store performs before listing an app or update, covering crashes, security, permissions, metadata and policy. Rejections delay releases, so urgent fixes need extra time planned.
**Usage:** "Certification rejected us for asking for a capability we don't use."
**Related:** app store (store distribution), manifest (package manifest), permission (OS permission), staged rollout
**Plain:** The store's inspection before your app is allowed on its shelves.
**Simple:** A safety check on a toy before a shop is allowed to sell it.

### sideloading (desktop)
**Meaning:** Installing a packaged app from somewhere other than the official store, for example an MSIX file from a website or company share. The package must be signed with a certificate the machine trusts, and policy can block it.
**Usage:** "We sideload the internal tool as a signed MSIX, no store needed."
**Related:** app store (store distribution), Add-AppxPackage, code signing certificate, Microsoft Intune (endpoint management)
**Plain:** Installing an app directly from a file instead of through the official shop.
**Simple:** Buying vegetables straight from a farm rather than the supermarket: fine if you trust the farmer.

### manifest (package manifest)
**Meaning:** A file that describes an application package: identity, version, publisher, files or entry point, required capabilities and integrations. MSIX uses AppxManifest.xml, while Flatpak and winget have their own formats. For MSIX the system reads it to install and run the app correctly.
**Usage:** "The file association goes in the manifest, not in registry code."
**Related:** MakeAppx (MSIX Packaging Tool), permission (OS permission), file association, capability
**Plain:** The app's information sheet that tells the computer what it is and what it needs.
**Simple:** The packing slip in a parcel listing who sent it and what's inside.

### install directory (destination folder)
**Meaning:** The folder where a program's files are placed, such as under Program Files or a per-user programs folder. An app should treat it as read-only at runtime and write user data elsewhere.
**Usage:** "We crash for standard users because we write the config into the install directory."
**Related:** per-user install, ProgramData (shared app data), temp folder (TEMP variable, setup extraction), AppData
**Plain:** The place on your disk where the program itself lives.
**Simple:** A printed manual stays on the shelf unchanged, and your notes go in your own notebook.

### custom install (feature selection)
**Meaning:** A setup option that lets users choose which components, shortcuts or integrations to install and where. Each combination needs testing, so offer few choices and a sensible default.
**Usage:** "Make the shell extension optional under custom install."
**Related:** setup program (setup.exe, installer), component (MSI component, KeyPath), install directory (destination folder), silent install
**Plain:** You pick which parts of the program to install instead of taking the standard set.
**Simple:** Ordering a pizza and choosing toppings rather than taking the house special.

### temp folder (TEMP variable, setup extraction)
**Meaning:** The directory named by the TEMP variable where installers often unpack their payload before copying it into place. A full or restricted temp folder, or security software blocking execution there, can make setup fail.
**Usage:** "Setup fails on their machine because policy blocks running executables from the temp folder."
**Related:** setup program (setup.exe, installer), environment variable, WDAC and AppLocker (App Control for Business), install directory (destination folder)
**Plain:** A scratch space where a setup program unpacks things for a short while.
**Simple:** The hallway floor where you unpack boxes before putting everything in its cupboard.

### reboot required (exit code 3010)
**Meaning:** Windows Installer's code 3010 means the installation succeeded but a restart is needed to finish, often because a file was in use. Deployment scripts should treat it as success and schedule the reboot.
**Usage:** "The pipeline marks it failed, but 3010 just means reboot required."
**Related:** exit code, silent install, error 1603 (fatal error during installation), Microsoft Configuration Manager (SCCM, MECM)
**Plain:** The program installed fine, but the computer must restart before everything is in place.
**Simple:** New paint is on the wall, but the room is only ready after you close up and let it dry.

### error 1603 (fatal error during installation)
**Meaning:** A generic Windows Installer failure code with many possible causes, such as missing permissions, a failing custom action or files in use. A verbose log usually shows the real one near the first "Return value 3".
**Usage:** "1603 tells us nothing, run msiexec with /l*v and search the log for Return value 3."
**Related:** msiexec, MSI tables (InstallExecuteSequence), logging (app log file), custom action
**Plain:** The installer's way of saying "something went badly wrong", without saying what.
**Simple:** A car's single warning light: it tells you to look under the hood, not which part failed.

### another installation is already in progress (error 1618)
**Meaning:** Windows Installer runs only one installation transaction at a time, so a second MSI started meanwhile fails with code 1618. Waiting for the other setup or update to finish, or retrying later, resolves it.
**Usage:** "The deployment hit 1618 because an update was installing, add a retry."
**Related:** msiexec, silent install, exit code, reboot required (exit code 3010)
**Plain:** Your computer is already installing something, so the new installation has to wait its turn.
**Simple:** A single-lane car wash: the next car can't drive in until the one inside has left.

### ProgramData (shared app data)
**Meaning:** The Windows folder, usually C:\ProgramData, for data shared by all users, such as machine-wide settings or caches. Installers must set permissions deliberately, since loose ones let any user tamper with files a privileged service reads.
**Usage:** "Put the shared license file in ProgramData and lock down who can modify it."
**Related:** per-user install, install directory (destination folder), AppData, access control list
**Plain:** A Windows folder for information that every account on the computer uses.
**Simple:** The notice board in a shared house, as opposed to the drawer in your own room.

### Orca (MSI editor)
**Meaning:** A Microsoft tool from the Windows SDK that opens MSI files as tables so they can be inspected and edited, and can create transforms (MST files) that customize an installation without changing the original.
**Usage:** "Open the MSI in Orca and check the Property table for the switch you need."
**Related:** MSI tables (InstallExecuteSequence), transform file, Windows SDK, component (MSI component, KeyPath)
**Plain:** A tool for looking inside a Windows install package and changing its settings.
**Simple:** Opening the back of a clock to see the wheels and adjust one.

### MSI tables (InstallExecuteSequence)
**Meaning:** The database tables inside an MSI package that describe files, components, properties and actions. InstallExecuteSequence lists which actions run during the actual installation, in what order and under which conditions.
**Usage:** "The custom action is scheduled too early in InstallExecuteSequence, the files aren't there yet."
**Related:** Orca (MSI editor), component (MSI component, KeyPath), custom action, msiexec
**Plain:** An MSI (Microsoft installer package) holds lists that tell Windows what to install and in which order.
**Simple:** A moving company's spreadsheet: one sheet of items, one of rooms, one of the order of jobs.

### component (MSI component, KeyPath)
**Meaning:** The smallest unit Windows Installer installs, repairs and removes: a group of files or registry values with a GUID. Its KeyPath is the one resource checked to decide whether the component is present.
**Usage:** "Don't share a component GUID between two files in different folders, repair and uninstall will misbehave."
**Related:** MSI tables (InstallExecuteSequence), GUID, WiX Toolset, custom install (feature selection)
**Plain:** One tracked bundle inside a Windows installer. One item in it stands for the whole bundle when Windows checks it's there.
**Simple:** A first aid kit counted by its box: if the box is on the shelf, it's assumed the kit is there.

### Advanced Installer (InstallShield)
**Meaning:** Advanced Installer is a commercial tool with a graphical designer for building Windows installers such as MSI, EXE and MSIX, without writing all the authoring by hand. InstallShield is a long-established alternative in the same role.
**Usage:** "The project file is from Advanced Installer, open it there instead of editing the MSI."
**Related:** setup program (setup.exe, installer), WiX Toolset, Inno Setup, MSI tables (InstallExecuteSequence)
**Plain:** Programs, mostly paid, that help developers create the setup file you run to install their app.
**Simple:** A greeting card maker with templates and buttons, instead of drawing each card from scratch.

### MakeAppx (MSIX Packaging Tool)
**Meaning:** MakeAppx is a Windows SDK command-line tool that packs a folder with a manifest into an MSIX or unpacks one. The MSIX Packaging Tool is a separate app that converts existing installers by recording what they change.
**Usage:** "Run MakeAppx on the staged folder, then sign the package with SignTool."
**Related:** manifest (package manifest), Add-AppxPackage, SignTool, sideloading (desktop)
**Plain:** Tools that wrap an app's files into Microsoft's modern package format.
**Simple:** One tool boxes up items you've already laid out; the other watches someone set up a room and boxes that.

### Add-AppxPackage
**Meaning:** A PowerShell cmdlet that installs or updates an MSIX or APPX package for the current user. It fails if the signing certificate isn't trusted or a required dependency is missing.
**Usage:** "Run Add-AppxPackage on the test build and check the error if the certificate isn't trusted."
**Related:** sideloading (desktop), MakeAppx (MSIX Packaging Tool), manifest (package manifest), Get-AppxPackage
**Plain:** A typed Windows command that installs an app package file.
**Simple:** Telling a helper "put this one on my shelf", and they refuse if the seal looks wrong.

### pkgbuild and productbuild
**Meaning:** Apple's command-line tools for macOS installer packages. pkgbuild creates a component package from files and scripts, and productbuild combines packages into a distributable installer with requirements and screens. Both can sign with an installer certificate.
**Usage:** "Build the component with pkgbuild, wrap it with productbuild and notarize the result."
**Related:** PKG installer, notarization, Developer ID Installer certificate, hdiutil
**Plain:** Two Apple tools that make the step-by-step installer files for Macs.
**Simple:** One tool packs each box, the other puts the boxes into one delivery with a cover sheet.

### create-dmg (drag to Applications window)
**Meaning:** Scripts that build a macOS disk image with a styled window, typically showing the app icon beside a shortcut to Applications over a background picture. The finished image is then signed and notarized as needed.
**Usage:** "Use create-dmg so the window shows the arrow to Applications."
**Related:** hdiutil, Applications folder (/Applications), notarization, app bundle
**Plain:** A helper that makes the familiar Mac download window where you drag the app into your apps folder.
**Simple:** A gift box that opens with an arrow saying "put this over there".

### hdiutil
**Meaning:** The macOS command-line tool for disk images. It creates DMG files from folders, attaches and detaches them, and converts between formats, for example to a compressed read-only image for release.
**Usage:** "Convert the writable image to compressed with hdiutil before signing."
**Related:** create-dmg (drag to Applications window), DMG, codesign, pkgbuild and productbuild
**Plain:** A built-in Mac command for making and opening the virtual disks that apps often come in.
**Simple:** Packing files into a virtual USB stick you can send as a single file.

### Applications folder (/Applications)
**Meaning:** The standard location for installed Mac apps. Running an app from the disk image or Downloads can trigger app translocation, where macOS runs it from a temporary read-only path and self-updating fails, so apps prompt users to move it.
**Usage:** "The updater fails because they never dragged it into Applications."
**Related:** app bundle, Gatekeeper, app translocation, create-dmg (drag to Applications window)
**Plain:** The main folder on a Mac where your programs belong.
**Simple:** Unpack the new kettle onto the counter; used from inside the delivery box, it only gets in the way.

### linuxdeploy (appimagetool)
**Meaning:** linuxdeploy collects an application's binaries, libraries, icon and desktop file into an AppDir, and appimagetool turns an AppDir into a single AppImage. Building on an older distribution helps it run on more systems.
**Usage:** "linuxdeploy missed the Qt plugins, add the Qt plugin to the build."
**Related:** AppImage, AppDir, desktop entry file, glibc
**Plain:** Tools that gather everything a Linux program needs into one file you can just run.
**Simple:** Packing a picnic basket with your own plates and cutlery so it works wherever you sit down.

### fpm (nfpm)
**Meaning:** Tools that produce Linux packages such as deb and rpm from a set of files without writing full distribution packaging. fpm converts from many input types, and nfpm is a small Go tool driven by a YAML file.
**Usage:** "Add an nfpm config and the pipeline emits both deb and rpm."
**Related:** deb package, rpm package, package manager (desktop apps), release pipeline (build, sign, notarize, publish)
**Plain:** Helpers that wrap your program into the package formats different Linux systems use.
**Simple:** One batch of soup poured into jars for one shop and cartons for another.

### unmet dependencies (broken packages)
**Meaning:** A Linux package manager error meaning packages the app requires can't be installed in a compatible version, often because the package was built for another release or a third-party repository conflicts.
**Usage:** "The deb fails with unmet dependencies on the older release, it wants a newer libc."
**Related:** package manager (desktop apps), distro fragmentation (packaging for many distros), shared library, Flatpak
**Plain:** The program needs other pieces that your system doesn't have in the right version.
**Simple:** A lamp that needs a bulb type your local shops don't sell.

### Flatpak permission override (Flatseal)
**Meaning:** Changing what a Flatpak app may access, such as folders, devices or the network, beyond or below what its manifest requests. Users do it with the flatpak override command or the Flatseal app.
**Usage:** "If it can't see your external drive, add a filesystem override in Flatseal."
**Related:** Flatpak, sandbox, XDG Desktop Portal, permission (OS permission)
**Plain:** You can loosen or tighten what a packaged Linux app is allowed to touch on your computer.
**Simple:** Changing which rooms a house guest's key opens.

### snapd (snap refresh)
**Meaning:** The background service that installs snap packages and updates them automatically. snap refresh updates on demand or shows and changes refresh behavior, such as holding updates, so app makers can't assume users stay on one version.
**Usage:** "The app updated itself overnight, snapd refreshed it from the stable channel."
**Related:** Snap package, release channel, auto-update, daemon (background process)
**Plain:** A helper on Linux that installs certain apps and keeps them up to date by itself.
**Simple:** A milk delivery that swaps in fresh bottles without you ordering.

### framework-dependent deployment
**Meaning:** Publishing a .NET app without the runtime, so the target machine must have a compatible .NET runtime installed. Downloads are small and the runtime is serviced centrally, unlike self-contained deployment, which bundles it.
**Usage:** "Ship it framework-dependent and let the installer check for the desktop runtime."
**Related:** self-contained deployment, .NET Desktop Runtime, single-file publish, system requirements
**Plain:** The app stays small because it relies on a shared component already on the computer.
**Simple:** A toy sold without batteries: lighter box, but you need batteries at home.

### trimming (IL trimming, PublishTrimmed)
**Meaning:** A .NET publish step that removes code the app appears not to use, shrinking self-contained builds. Code reached only through reflection can be removed by mistake, and WPF and WinForms don't fully support it.
**Usage:** "The settings fail to load after enabling PublishTrimmed, the serializer uses reflection."
**Related:** framework-dependent deployment, self-contained deployment, reflection, Native AOT
**Plain:** Leaving unused parts out of the program so the download is smaller.
**Simple:** Packing only the tools this job needs, with the risk of leaving behind one you call for unexpectedly.

### code obfuscation (.NET obfuscator)
**Meaning:** Transforming a compiled app, by renaming symbols or encrypting strings, so decompiled code is harder to read. .NET assemblies decompile very readably, but obfuscation only slows people down and cannot protect secrets.
**Usage:** "Obfuscate the licensing code if you like, but keep the keys on the server."
**Related:** embedded secrets (API key in app), decompiler, software cracking (keygen, patched binary), trimming (IL trimming, PublishTrimmed)
**Plain:** Scrambling a program's insides so others have a harder time understanding them.
**Simple:** Writing a recipe with code names for ingredients: still cookable, just tedious to figure out.

### deployment (software deployment)
**Meaning:** In desktop work, getting an application and its updates onto many company computers, usually silently through a management tool. It relies on predictable command-line switches, exit codes and a reliable way to detect the installed version.
**Usage:** "IT needs a silent switch and a detection rule before they can plan the deployment."
**Related:** silent install, Microsoft Intune (endpoint management), Microsoft Configuration Manager (SCCM, MECM), golden image (reference image)
**Plain:** Rolling a program out to all the computers in an organization without visiting each one.
**Simple:** Sending the new staff handbook to every desk overnight instead of asking each person to fetch it.

### Microsoft Configuration Manager (SCCM, MECM)
**Meaning:** Microsoft's on-premises system for managing Windows computers, including pushing applications and updates to device groups. An app is packaged with install and uninstall commands and a detection method.
**Usage:** "The SCCM package shows failed because the detection method looks for the old version."
**Related:** Microsoft Intune (endpoint management), deployment (software deployment), silent install, golden image (reference image)
**Plain:** A tool IT departments use to install and update software on many office PCs at once.
**Simple:** A central heating control that sets every radiator in the building from one room.

### Microsoft Intune (endpoint management)
**Meaning:** Microsoft's cloud service for managing company devices. It enforces settings and deploys apps, including Win32 apps wrapped as .intunewin files with silent commands, return codes and detection rules.
**Usage:** "Wrap the installer for Intune and map exit code 3010 to soft reboot."
**Related:** Microsoft Configuration Manager (SCCM, MECM), deployment (software deployment), silent install, reboot required (exit code 3010)
**Plain:** An online control center where a company sets up its computers and phones and sends them apps.
**Simple:** A school office that can update every loaned tablet without collecting them.

### golden image (reference image)
**Meaning:** A prepared Windows installation with settings and common applications, captured and copied to many machines. Apps that create unique IDs or activate on first run must not bake that state into the image.
**Usage:** "All the cloned PCs report the same machine ID, the app was launched before capturing the golden image."
**Related:** Sysprep, deployment (software deployment), machine fingerprint (hardware ID, HWID), virtual machine snapshots (test VM)
**Plain:** One carefully set up computer that is copied to all the others.
**Simple:** A master key blank cut once, from which every office copy is made.

### download page (OS detection)
**Meaning:** The web page where users get the app, which guesses the visitor's system to highlight the matching installer while still listing all others. Processor type is often not reliably detectable, especially Apple silicon versus Intel.
**Usage:** "Don't hide the other builds, the download page guesses wrong for ARM users."
**Related:** user agent, CPU architecture, checksum, setup program (setup.exe, installer)
**Plain:** The website where you fetch a program, which tries to offer the right version for your computer.
**Simple:** A shoe shop clerk guessing your size on sight, but still letting you pick another.
