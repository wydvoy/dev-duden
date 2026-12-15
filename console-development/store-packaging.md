# Store Packaging

### package (install package, title package)
**Meaning:** The platform-defined container holding executable code, cooked assets and metadata for installation on a console. Packages are signed, encrypted and validated before store or devkit installation.
**Usage:** "The package must pass validation before it enters the certification queue."
**Related:** package format, signing, store packaging, certification

### package format (container format)
**Meaning:** The platform's specific file layout and compression scheme for installable content, such as a proprietary container or archive format. It is not a generic zip or installer.
**Usage:** "Use the platform package format, not our PC installer container."
**Related:** package, packaging tool, package format validation, signing

### title ID (content ID, application ID)
**Meaning:** A platform-issued unique identifier for a game title, used for store listings, entitlements, saves and updates. It is assigned through the developer account and cannot be forged.
**Usage:** "The title ID must match across store listing, package manifest and entitlement checks."
**Related:** content ID, package manifest, store listing, entitlement

### content ID (asset ID, content identifier)
**Meaning:** An identifier for a specific package, patch or DLC piece within a title, distinct from the title ID itself. Content IDs bind packages to entitlements and update chains.
**Usage:** "The content ID in the manifest must match what the store submitted."
**Related:** title ID, package manifest, patching, entitlement

### package manifest
**Meaning:** Metadata describing a package: title ID, content ID, version, dependencies, supported languages and capabilities. The manifest is validated at submission and checked at install.
**Usage:** "The package manifest rejected the build because the title ID did not match."
**Related:** title ID, content ID, store packaging, validation

### versioning (package version)
**Meaning:** The structured version number applied to a package, patch or DLC, enforced by the platform. Versions determine update precedence and compatibility.
**Usage:** "The patch version must be strictly greater than the base package version."
**Related:** package version, patching, store packaging, update chain

### package version (build version)
**Meaning:** The platform-enforced version tag on a package that governs installation, updates and certification. Version mismatch blocks installation or update.
**Usage:** "Check the package version in the manifest before uploading the patch."
**Related:** versioning, patch, base package, entitlement

### base package (base game package)
**Meaning:** The primary package containing the core game code and assets, from which patches and DLC are layered. Base packages cannot be modified after store publication without a patch.
**Usage:** "Never change the base package after certification; ship fixes as a patch."
**Related:** package, patch, DLC, store submission

### patch (update patch, title update)
**Meaning:** A platform-supplied update package that modifies or replaces parts of a base title. Patches are versioned, signed and installed through the store or system update flow.
**Usage:** "The patch installs silently but requires a reboot before the fix applies."
**Related:** base package, package version, day-one patch, delta patch

### day-one patch (launch-day update)
**Meaning:** A patch released simultaneously with a game's store launch to fix launch-blocking defects or enable features. Day-one patches are common and sometimes mandated.
**Usage:** "The day-one patch must be certified before launch, not after."
**Related:** patch, submission, certification, store submission

### delta patch (binary patch, incremental update)
**Meaning:** An update containing only changed files or binary differences rather than the full package. Delta patches reduce download size but require exact base-version matching.
**Usage:** "Delta patches only work if the user already has the exact base version."
**Related:** patch, patch version, base package, download size

### full patch (complete update)
**Meaning:** An update containing the full replaced content rather than a diff. Full patches are larger but more robust across version chains.
**Usage:** "Ship the full patch instead of a delta when the base version drifts too far."
**Related:** delta patch, patch, base package, update chain

### patch chain (update chain)
**Meaning:** The ordered sequence of updates applied to a base package to reach a current version. Platforms require correct chain ordering and compatibility.
**Usage:** "Test the patch chain from launch version to current before submission."
**Related:** patch, package version, base package, versioning

### DLC (downloadable content, add-on)
**Meaning:** Separate content packages sold or granted alongside a base game, bound to the title ID and entitlement system. DLC has its own package, version and certification.
**Usage:** "DLC packages must certify separately and match the base title ID exactly."
**Related:** package format, entitlement, store submission, base package

### expansion pack (major DLC)
**Meaning:** Large DLC packages, sometimes substantial enough to require separate certification or age-rating updates. Expansions often need their own store listing.
**Usage:** "The expansion pack needs its own age rating, not just the base game's."
**Related:** DLC, age rating, store submission, certification

### season pass
**Meaning:** A store product granting access to a bundle of future DLC packages. Season passes are entitlement bundles, not packages themselves.
**Usage:** "The season pass entitlement unlocks all three DLC packages automatically."
**Related:** DLC, entitlement, store listing, entitlement check

### entitlement bundle (content bundle)
**Meaning:** A store product or promotion that grants multiple packages or content IDs to a user. Bundles are resolved through the platform entitlement system.
**Usage:** "Resolve the entitlement bundle before granting DLC access, not per package."
**Related:** entitlement, DLC, store submission, package

### store listing (store page)
**Meaning:** The platform store entry for a title, including name, description, imagery, ratings and pricing. Store metadata is reviewed and must match the submitted package.
**Usage:** "The store listing metadata must match the package manifest and age rating."
**Related:** store submission, age rating, title ID, metadata

### store metadata
**Meaning:** Text, images, tags and legal declarations attached to a store listing. Metadata changes may require review separate from the game package.
**Usage:** "Update store metadata separately; do not bundle it with a code patch."
**Related:** store listing, age rating, content descriptors, review

### age rating (rating submission)
**Meaning:** The formal rating application to a regional rating body, producing a classification and certificate required for store sale. Ratings are region-specific.
**Usage:** "Submit the age rating before store review, not after."
**Related:** age rating certificate, region codes, content descriptors, certification

### rating certificate (classification certificate)
**Meaning:** The official document from a rating body classifying a game for a region. It must match the submitted build's content exactly.
**Usage:** "The rating certificate and store metadata must agree on content descriptors."
**Related:** age rating, content descriptors, store listing, region codes

### content descriptors (rating tags)
**Meaning:** Standard labels describing violence, language, gambling or other content factors behind an age rating. They must accurately describe the submitted game.
**Usage:** "Content descriptors missed the simulated gambling, so resubmit the rating evidence."
**Related:** age rating, rating certificate, store metadata, certification

### region codes (regional identifiers)
**Meaning:** Platform and rating region codes controlling where and how a title can be sold and displayed. Region codes affect language sets, ratings and store availability.
**Usage:** "Check region codes before submission; the EU rating differs from the US one."
**Related:** store submission, age rating, localisation, certification

### regional submission (per-region release)
**Meaning:** Separate submissions or metadata updates for different sales regions, driven by rating and legal differences. One build may satisfy multiple regions with per-region listings.
**Usage:** "Regional submission split the language set by rating territory."
**Related:** region codes, age rating, store listing, certification

### store submission (release submission)
**Meaning:** Delivering a certified package and store metadata to the platform for publication on the store. Store submission is separate from, and follows, certification.
**Usage:** "The store submission requires the certification verdict before it is accepted."
**Related:** certification, store listing, package, gold master

### release date (launch date)
**Meaning:** The scheduled store publication date tied to submission, certification and marketing milestones. Launch dates drive patch and certification schedules.
**Usage:** "The launch date leaves no room for a second certification run."
**Related:** store submission, certification, scheduling, day-one patch

### launch (store launch, release)
**Meaning:** The moment a title becomes available on the store and to users. Launch requires package, patch and entitlement systems to be ready.
**Usage:** "The launch failed because the day-one patch was not certified in time."
**Related:** store submission, day-one patch, certification, entitlement

### pre-order (preorder, pre-launch)
**Meaning:** A store sale granting access before launch, often with early-access or bonus content entitlements. Pre-orders complicate launch-day entitlement checks.
**Usage:** "Pre-orders need the bonus DLC entitlement ready before launch day."
**Related:** entitlement, DLC, store listing, launch

### early access (beta access, pre-launch access)
**Meaning:** Granting a subset of users early play before official launch, often via entitlement or store flags. Early access builds must still certify or be exempted.
**Usage:** "Early access users get the base package but not the certification-passing build."
**Related:** pre-order, entitlement, certification, store listing

### store review (platform review)
**Meaning:** Platform examination of a store listing, metadata and package for branding, rating and policy compliance. Review is separate from technical certification.
**Usage:** "Store review rejected the listing for an unapproved trademark in the title."
**Related:** store submission, age rating, branding, certification

### branding rules (trademark and logo rules)
**Meaning:** Platform constraints on logos, trademarks, splash screens and cross-promotion in packages and store metadata. Unapproved branding fails legal or store review.
**Usage:** "The branding rules removed the rival store badge from the pause menu."
**Related:** store review, legal review, splash screen, certification

### splash screen (title screen, launch logo)
**Meaning:** Mandatory or permitted logo screens shown at launch, subject to duration and skippability rules. Splash screens are platform-controlled, not free branding space.
**Usage:** "Splash screen requirements cap the logo sequence and forbid blocking input."
**Related:** branding rules, boot time, first-frame failure, certification

### package contents (installed content)
**Meaning:** The files, assets and data installed to console storage from a package, subject to storage quotas. Extra files beyond the package are rejected.
**Usage:** "The package contents must fit the storage quota or installation fails."
**Related:** package format, storage quota, title storage, installation

### install size (installed footprint)
**Meaning:** The disk space a package occupies after installation, governed by platform limits and user storage. Install size affects store listing and user experience.
**Usage:** "Install size grew past the platform limit, so split audio into DLC."
**Related:** package contents, storage quota, DLC, hardware budgets

### optional content (optional install)
**Meaning:** Content such as high-resolution textures or language packs that users can choose to install. Optional content must still certify and respect entitlements.
**Usage:** "Optional content is skipped on install but must still pass certification."
**Related:** DLC, package contents, storage quota, certification

### language pack (localisation pack)
**Meaning:** Separate package content for additional languages, installed on demand or bundled. Language packs must match the base package version and certify.
**Usage:** "The language pack submission was rejected for mismatching the base package version."
**Related:** localisation, DLC, package version, certification

### disc package (physical package, boxed package)
**Meaning:** A physical release containing the base game on disc, with install and patch behaviour. Disc packages have distinct install and update rules from digital.
**Usage:** "The disc package installs the base game; the patch still downloads."
**Related:** package format, store submission, patch, installation

### digital package (download package, e-shop package)
**Meaning:** A purely downloadable package delivered through the store, without physical media. Digital packages are smaller in distribution but still subject to install size limits.
**Usage:** "The digital package download failed because the content ID did not match."
**Related:** store submission, package format, content ID, download

### download (content download)
**Meaning:** Fetching package or DLC data from the store or content servers to console storage. Downloads are entitlement-checked and resumable.
**Usage:** "The download resumed after the network dropped mid-install."
**Related:** store submission, package, entitlement, storage

### installation (install)
**Meaning:** The platform process copying package contents to console storage under entitlement and version checks. Installation can fail for quota, version or entitlement reasons.
**Usage:** "Installation failed because the package version is older than the installed patch."
**Related:** package contents, storage quota, patch version, entitlement

### uninstall (remove content)
**Meaning:** Removing a package or DLC from console storage, freeing space and clearing entitlement state. Uninstall must not corrupt related saves or patches.
**Usage:** "Uninstalling the DLC left the base game unable to load its saves."
**Related:** package, DLC, storage quota, save data

### package signing (signing the package)
**Meaning:** Cryptographically signing a package with platform keys so the system OS trusts and runs it. Unsigned packages fail retail installation.
**Usage:** "The package signing failed because the developer certificate expired."
**Related:** signing keys, retail kit, package format, security

### signing keys (platform keys, release keys)
**Meaning:** Cryptographic keys issued by the platform for signing packages, patches and updates. Keys are tied to the developer account and organisation.
**Usage:** "Rotate the signing keys before the old certificate expires mid-submission."
**Related:** package signing, developer account, security, provisioning

### encryption (package encryption)
**Meaning:** Platform-required encryption of package contents to prevent tampering and unauthorised copying. Encrypted packages decrypt only on entitled consoles.
**Usage:** "Enable encryption on the package or the platform rejects it at submission."
**Related:** package signing, security, entitlement, retail kit

### content encryption (asset encryption)
**Meaning:** Encryption applied to specific package content such as assets or media, separate from package signing. Content encryption is enforced at load time.
**Usage:** "The content encryption key was missing from the manifest, so assets failed to load."
**Related:** encryption, package signing, entitlement, security

### entitlement check (store entitlement)
**Meaning:** Verification that a user or console is entitled to run or download a package, patch or DLC. Checks can be online, cached or hardware-bound.
**Usage:** "The entitlement check failed offline, so show the cached owned state."
**Related:** entitlement, package, store submission, account system

### family sharing (shared entitlements)
**Meaning:** Platform features allowing multiple accounts or consoles to share a title's entitlement, subject to platform rules. Shared entitlements complicate DLC and save access.
**Usage:** "Family sharing does not extend to DLC, so test the entitlement separately."
**Related:** entitlement, account system, DLC, platform services

### region lock (region restriction)
**Meaning:** Platform or publisher restrictions limiting a package or DLC to specific sales regions. Region locks must be declared in store metadata.
**Usage:** "The region lock prevents EU users from buying the JP-only DLC."
**Related:** region codes, store listing, DLC, age rating

### regional pricing
**Meaning:** Store pricing adjusted per region, sometimes tied to entitlement or currency rules. Regional pricing affects store metadata and submission.
**Usage:** "Regional pricing must be set in the store listing, not in the package."
**Related:** store listing, store metadata, region codes, entitlement

### currency handling (price formatting)
**Meaning:** Platform rules for displaying prices, currencies and regional formatting in store listings and in-game purchases. Formatting errors fail store review.
**Usage:** "Currency handling failed the listing because the yen price had decimals."
**Related:** store listing, regional pricing, region codes, localisation

### in-game purchase (microtransaction, IAP)
**Meaning:** Store-mediated purchases of virtual goods or currency within a running title. In-game purchases require platform integration, entitlement checks and certification.
**Usage:** "The in-game purchase flow failed certification because the receipt was not validated."
**Related:** entitlement, store submission, platform services, certification

### virtual currency (in-game currency)
**Meaning:** Platform or game-specific currency bought through the store and spent in-game, tracked by entitlement. Virtual currency purchases must survive offline and suspend.
**Usage:** "Virtual currency spent offline must reconcile when the user reconnects."
**Related:** in-game purchase, entitlement, platform services, save data

### receipt validation (purchase receipt)
**Meaning:** Platform verification that a purchase receipt is genuine and entitlement-bearing. Titles must not trust client-side purchase claims.
**Usage:** "Receipt validation failed because the devkit certificate does not match retail."
**Related:** in-game purchase, entitlement, signing, security

### refund handling (store refund)
**Meaning:** Platform rules for handling refunds, including revoking entitlement and cleaning up related content. Refunds can arrive mid-session or offline.
**Usage:** "Refund handling revoked the DLC entitlement, so the game relocked the content."
**Related:** entitlement, store submission, DLC, platform services

### store policies (platform store rules)
**Meaning:** Platform rules governing store listings, content, pricing, updates and user communication. Policies are enforced at review and can require changes.
**Usage:** "Store policies rejected the listing for an unapproved cross-promotion banner."
**Related:** store review, branding rules, store listing, certification

### cross-promotion (cross-platform promotion)
**Meaning:** Platform restrictions on promoting other stores, platforms or payment options in a title. Cross-promotion rules differ sharply between PC and consoles.
**Usage:** "Cross-promotion rules forbid the PC store link inside the console pause menu."
**Related:** branding rules, store policies, store listing, certification

### age gate (age verification)
**Meaning:** Platform or regional mechanisms verifying a user's age before granting access to mature content. Age gates affect store listings and sometimes in-title flows.
**Usage:** "The age gate blocked the mature content until the user confirmed age."
**Related:** age rating, region codes, platform services, parental controls

### parental controls (family controls)
**Meaning:** Platform features allowing guardians to restrict play time, content ratings and purchases for child accounts. Games must respect parental-control signals.
**Usage:** "Parental controls disabled the unrated content, so the game hid that mode."
**Related:** age rating, platform services, account system, privacy

### store API (store integration)
**Meaning:** Platform APIs allowing a title to query store data, entitlements, purchases and store listings at runtime. Store APIs are entitlement-gated and sandboxed.
**Usage:** "Query the store API for the DLC entitlement before unlocking the content."
**Related:** entitlement, in-game purchase, platform services, sandboxing

### deep link (store deep link)
**Meaning:** Platform mechanisms launching a title from a store link, QR code or external prompt, often carrying context. Deep links affect launch arguments and entitlement state.
**Usage:** "The deep link launched the game with a DLC context we had to parse."
**Related:** launch, store listing, package, entitlement

### marketing assets (store imagery)
**Meaning:** Platform-required screenshots, trailers, logos and artwork for store listings, subject to resolution and branding rules. Marketing assets are reviewed separately from the package.
**Usage:** "The marketing assets failed store review because the screenshot had debug UI."
**Related:** store listing, branding rules, store review, certification

### trailer requirements
**Meaning:** Platform rules for video trailers on store listings, including codec, length and content restrictions. Trailer failures delay store review.
**Usage:** "Trailer requirements rejected the listing because the codec was not platform-supported."
**Related:** store listing, marketing assets, store review, codecs

### legal metadata (legal disclosures)
**Meaning:** Platform-required legal text, privacy notices, terms links and rating disclosures in store listings. Legal metadata is reviewed with the listing.
**Usage:** "Legal metadata missing the privacy notice delayed store review by a week."
**Related:** store listing, privacy requirements, age rating, store review

### privacy policy (store privacy disclosure)
**Meaning:** Platform-required privacy disclosures for titles collecting personal data, shown in store listings and in-title. Privacy policies must match actual data use.
**Usage:** "The privacy policy in the store listing must match what the game actually collects."
**Related:** privacy requirements, store listing, platform services, legal metadata

### store update (listing update)
**Meaning:** Changes to store metadata, pricing or imagery without a package update. Listing updates undergo separate review.
**Usage:** "The store update changed the description but did not require re-certification."
**Related:** store listing, store metadata, store review, patch

### maintenance mode (store maintenance)
**Meaning:** Periods when store or platform services are unavailable for maintenance, affecting downloads, purchases and entitlement checks. Games must degrade gracefully.
**Usage:** "The game launched during store maintenance and still reached the title screen."
**Related:** network error handling, entitlement, offline mode, platform services

### server maintenance (platform service downtime)
**Meaning:** Platform service outages for accounts, store or online features that titles must tolerate. Titles cannot assume servers are always reachable.
**Usage:** "Server maintenance took down accounts, so the game ran offline as designed."
**Related:** network error handling, platform services, offline mode, entitlement

### store analytics (sales and download metrics)
**Meaning:** Platform-provided data on downloads, sales, refunds and user engagement, available through the developer account. Analytics inform patches and marketing.
**Usage:** "Store analytics showed the patch download was failing for a specific region."
**Related:** developer account, submission portal, store submission, marketing

### user reviews (store feedback)
**Meaning:** Platform-collected user ratings and reviews that publishers must monitor and sometimes respond to. Reviews are not certification but affect launch health.
**Usage:** "User reviews flagged the day-one patch bug before our own telemetry did."
**Related:** store listing, patch, day-one patch, platform services

### launch window (release window)
**Meaning:** The coordinated schedule of certification, store submission, patch and marketing for a launch date. Launch windows are tight and shared across teams.
**Usage:** "The launch window leaves no slack for a second certification pass."
**Related:** certification, store submission, day-one patch, scheduling

### release schedule (milestone schedule)
**Meaning:** The internal plan aligning feature freezes, certification, store submission and launch. Schedule changes ripple across certification and marketing.
**Usage:** "The release schedule slipped, so certification moved to the next slot."
**Related:** certification, launch window, scheduling, gold master

### feature freeze (code freeze for cert)
**Meaning:** The point after which no new features enter a submission build, only fixes. Feature freezes protect certification scope and schedule.
**Usage:** "Feature freeze means the certification build only takes critical fixes."
**Related:** gold master, release candidate, certification, submission

### code freeze (development freeze)
**Meaning:** A milestone halting non-essential code changes before certification or launch. Code freezes reduce regression risk in submission builds.
**Usage:** "Code freeze was missed, so certification slipped a week."
**Related:** feature freeze, gold master, certification, scheduling

### regression testing (cert regression)
**Meaning:** Re-testing previously passing requirements after a fix or patch to ensure nothing new broke. Regression scope is driven by the certification report.
**Usage:** "The regression testing after the save fix passed all related cases."
**Related:** certification, resubmission, QA, testkit

### QA sign-off (quality approval)
**Meaning:** Internal approval that a build is ready for certification or store submission, separate from platform verdicts. QA sign-off prevents submitting known-defective builds.
**Usage:** "Do not submit without QA sign-off on the testkit build."
**Related:** certification, QA, submission, gold master

### launch checklist (release checklist)
**Meaning:** The internal list of certification, store, patch, rating and marketing items that must all pass before launch. Checklists prevent missing launch-blocking items.
**Usage:** "Run the launch checklist before submitting the package and listing."
**Related:** certification, store submission, age rating, scheduling

### post-launch support (live service support)
**Meaning:** Ongoing patches, content and store updates after launch, governed by platform update and certification rules. Post-launch work requires new submissions and certifications.
**Usage:** "Post-launch support means another certification run for the next patch."
**Related:** patch, DLC, store submission, certification

### live service (ongoing content service)
**Meaning:** A title supported with ongoing content, events and updates after launch, requiring repeated store and certification submissions. Live services strain update chains and certification scheduling.
**Usage:** "The live service needs a new certification every season."
**Related:** patch, DLC, store submission, post-launch support

### content update (content patch)
**Meaning:** An update adding or changing content after launch, distinct from code patches. Content updates follow platform update and certification rules.
**Usage:** "The content update added new levels but reused the base package certification."
**Related:** patch, DLC, store submission, certification

### update policy (patch policy)
**Meaning:** Platform rules governing how and when updates can be applied, including mandatory updates and user consent. Update policies affect launch and certification.
**Usage:** "The update policy requires user consent before applying a mandatory patch."
**Related:** patch, day-one patch, system update, certification

### mandatory patch (forced update)
**Meaning:** An update the platform or publisher requires before play, often for launch-blocking fixes. Mandatory patches must be certified and communicated clearly.
**Usage:** "The mandatory patch blocked play until installed, as required."
**Related:** patch, day-one patch, update policy, certification

### update notification (update prompt)
**Meaning:** Platform mechanisms informing users that an update is available or required. Notifications must be clear and not misleading.
**Usage:** "The update notification appeared at launch and blocked the title screen until accepted."
**Related:** patch, mandatory patch, store submission, user interface

### download queue (download scheduling)
**Meaning:** Platform management of queued downloads, patches and DLC installs, subject to storage and entitlement. Games must tolerate delayed or queued downloads.
**Usage:** "The download queue stalled the DLC install until storage was freed."
**Related:** download, installation, storage quota, entitlement

### background download (background install)
**Meaning:** Installing or updating content while the title is not in the foreground, subject to platform rules. Background downloads are limited on consoles.
**Usage:** "Background downloads pause when the game is in the foreground."
**Related:** download, installation, lifecycle, platform services

### resume download (resumable download)
**Meaning:** The ability to resume interrupted downloads from where they stopped. Resumable downloads must survive suspend, power loss and network changes.
**Usage:** "The download resumed after the console woke from standby."
**Related:** download, suspend/resume, network error handling, installation

### package integrity (integrity verification)
**Meaning:** Platform checks that installed package content matches the signed and encrypted original, detecting corruption or tampering. Integrity failures prevent launch.
**Usage:** "Package integrity failed because a file was modified after installation."
**Related:** package signing, encryption, installation, security

### tamper detection (integrity checking)
**Meaning:** Platform or publisher mechanisms detecting modified or pirated package content. Tamper detection is enforced by signing and encryption.
**Usage:** "Tamper detection rejected the build because the package was unpacked and repacked."
**Related:** package signing, encryption, security, retail kit

### security (package security)
**Meaning:** Platform rules for signing, encryption, entitlement and sandboxing that protect packages and content from unauthorised access. Security failures fail certification.
**Usage:** "The security review flagged an unsigned debug build submitted as retail."
**Related:** package signing, encryption, entitlement, sandboxing

### code obfuscation (code protection)
**Meaning:** Platform or publisher techniques obscuring executable code to deter reverse engineering, within platform limits. Obfuscation must not break certification or performance.
**Usage:** "Enable code obfuscation on the retail package, not the debug build."
**Related:** security, encryption, retail kit, performance

### debug symbols in package (symbol stripping)
**Meaning:** Whether debug symbols are included in a retail package, subject to size and platform rules. Symbols help crash analysis but bloat the package.
**Usage:** "Strip debug symbols from the retail package; keep them in the crash dump symbols."
**Related:** package contents, crash dump, symbol file, package size

### package size limit (size cap)
**Meaning:** Platform limits on installed package size, including mandatory install and download data. Exceeding the size cap fails submission or store review.
**Usage:** "The package size limit forced us to split audio into a separate download."
**Related:** package contents, install size, DLC, storage quota

### storage management (disk management)
**Meaning:** Platform rules and user tools for managing installed content, patches and DLC on console storage. Storage management affects install, update and uninstall flows.
**Usage:** "Storage management deleted the DLC to free space, breaking the save."
**Related:** install size, storage quota, uninstall, package contents

### disk space (available storage)
**Meaning:** The console's fixed or expandable storage available for installed packages, patches and saves. Low disk space is a common install and update failure.
**Usage:** "The update failed because available storage was below the patch size."
**Related:** storage quota, install size, hardware budgets, installation

### external storage (USB storage, extended storage)
**Meaning:** Platform-supported external drives for storing packages, patches or saves, subject to platform rules. External storage has performance and entitlement constraints.
**Usage:** "External storage works for the base game but not for save data."
**Related:** storage quota, install size, hardware budgets, installation

### install location (package location)
**Meaning:** The storage medium and path where a package is installed, internal or external, with platform rules. Install location affects performance and entitlement.
**Usage:** "Install location on external storage slows load times on the base model."
**Related:** external storage, install size, hardware budgets, storage quota
