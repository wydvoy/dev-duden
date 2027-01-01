# Store Packaging

### package (install package, title package)
**Meaning:** The platform-defined container holding executable code, cooked assets and metadata for installation on a console. Packages are signed, encrypted and validated before store or devkit installation.
**Usage:** "The package must pass validation before it enters the certification queue."
**Related:** package format, signing, store packaging, certification
**Plain:** The bundle that holds a game's code, files and details, ready to install on a console. It is locked with a digital seal, scrambled, and checked before it can be installed.
**Simple:** Like a sealed shipping box with a label listing the contents, checked at the door before the game goes in.

### package format (container format)
**Meaning:** The platform's specific file layout and compression scheme for installable content, such as a proprietary container or archive format. It is not a generic zip or installer.
**Usage:** "Use the platform package format, not our PC installer container."
**Related:** package, packaging tool, package format validation, signing
**Plain:** A console requires games to be in a special file format. This format controls how data is stored and compressed for the console to read and install properly.
**Simple:** You make a game for a console. Instead of using a regular zip file, you use the console's special file type so it can install the game correctly.

### title ID (content ID, application ID)
**Meaning:** A platform-issued unique identifier for a game title, used for store listings, entitlements, saves and updates. It is assigned through the developer account and cannot be forged.
**Usage:** "The title ID must match across store listing, package manifest and entitlement checks."
**Related:** content ID, package manifest, store listing, entitlement
**Plain:** A unique number the console maker gives each game. The store, purchases, saves and updates all use it to know which game they belong to.
**Simple:** Like a library book's barcode: every copy, return and late fee links back to that one book.

### content ID (asset ID, content identifier)
**Meaning:** An identifier for a specific package, patch or DLC piece within a title, distinct from the title ID itself. Content IDs bind packages to entitlements and update chains.
**Usage:** "The content ID in the manifest must match what the store submitted."
**Related:** title ID, package manifest, patching, entitlement
**Plain:** A label for one specific piece of a game, like an update or an add-on, separate from the game's own number. It links each piece to what you bought and to its updates.
**Simple:** Your game shows two add-ons; each has its own label so the console knows which ones you actually own.

### package manifest
**Meaning:** Metadata describing a package: title ID, content ID, version, dependencies, supported languages and capabilities. The manifest is validated at submission and checked at install.
**Usage:** "The package manifest rejected the build because the title ID did not match."
**Related:** title ID, content ID, store packaging, validation
**Plain:** A list of facts about a game's bundle: which game it belongs to, its version, what it needs, its languages and features. The console checks it when the game is sent in and installed.
**Simple:** Like a packing slip inside a box; if it names the wrong game, the store refuses the box.

### versioning (package version)
**Meaning:** The structured version number applied to a package, patch or DLC, enforced by the platform. Versions determine update precedence and compatibility.
**Usage:** "The patch version must be strictly greater than the base package version."
**Related:** package version, patching, store packaging, update chain
**Plain:** Each game bundle, update or add-on gets a structured version number, and the console enforces it. The numbers decide which update is newer and what fits together.
**Simple:** Version 1.2 arrives, the console sees it is newer than your 1.1, and installs it.

### package version (build version)
**Meaning:** The platform-enforced version tag on a package that governs installation, updates and certification. Version mismatch blocks installation or update.
**Usage:** "Check the package version in the manifest before uploading the patch."
**Related:** versioning, patch, base package, entitlement
**Plain:** The version label on a game bundle that the console uses to decide installs and updates. If versions don't line up, the install or update is blocked.
**Simple:** Your console tries to install an update built for a different version, and it refuses with an error.

### base package (base game package)
**Meaning:** The primary package containing the core game code and assets, from which patches and DLC are layered. Base packages cannot be modified after store publication without a patch.
**Usage:** "Never change the base package after certification; ship fixes as a patch."
**Related:** package, patch, DLC, store submission
**Plain:** The main bundle with the game's core code and files; updates and add-ons are stacked on top of it. Once it is on the store, it can only be changed by releasing an update.
**Simple:** Like a printed book: to fix a typo after printing, you hand out a correction sheet instead of reprinting it.

### patch (update patch, title update)
**Meaning:** A platform-supplied update package that modifies or replaces parts of a base title. Patches are versioned, signed and installed through the store or system update flow.
**Usage:** "The patch installs silently but requires a reboot before the fix applies."
**Related:** base package, package version, day-one patch, delta patch
**Plain:** An update that changes or replaces parts of a game that's already installed. Updates have version numbers, are digitally sealed, and install through the store or the console's update system.
**Simple:** A bug makes your character fall through the floor; you download a small update, and the floor holds.

### day-one patch (launch-day update)
**Meaning:** A patch released simultaneously with a game's store launch to fix launch-blocking defects or enable features. Day-one patches are common and sometimes mandated.
**Usage:** "The day-one patch must be certified before launch, not after."
**Related:** patch, submission, certification, store submission
**Plain:** An update released on the same day a game goes on sale, fixing serious problems or turning on features. They are common, and sometimes the console maker requires one.
**Simple:** You buy a game on launch day, and before it starts it downloads an update fixing a crash.

### delta patch (binary patch, incremental update)
**Meaning:** An update containing only changed files or binary differences rather than the full package. Delta patches reduce download size but require exact base-version matching.
**Usage:** "Delta patches only work if the user already has the exact base version."
**Related:** patch, patch version, base package, download size
**Plain:** An update that contains only the parts that changed, not the whole game. Downloads are smaller, but it only works if you have exactly the expected earlier version.
**Simple:** Instead of mailing a whole new book, the publisher sends just the two corrected pages.

### full patch (complete update)
**Meaning:** An update containing the full replaced content rather than a diff. Full patches are larger but more robust across version chains.
**Usage:** "Ship the full patch instead of a delta when the base version drifts too far."
**Related:** delta patch, patch, base package, update chain
**Plain:** An update that carries complete replacement files instead of only the changes. It is bigger to download, but works more reliably even if your version is out of date.
**Simple:** Instead of sending corrected pages, the publisher sends a whole new chapter, so any old copy can be fixed.

### patch chain (update chain)
**Meaning:** The ordered sequence of updates applied to a base package to reach a current version. Platforms require correct chain ordering and compatibility.
**Usage:** "Test the patch chain from launch version to current before submission."
**Related:** patch, package version, base package, versioning
**Plain:** The ordered list of updates applied, one after another, to take the original game up to the latest version. The console requires them in the right order and fitting together.
**Simple:** Your console installs update 1, then 2, then 3, each building on the last, to reach today's version.

### DLC (downloadable content, add-on)
**Meaning:** Separate content packages sold or granted alongside a base game, bound to the title ID and entitlement system. DLC has its own package, version and certification.
**Usage:** "DLC packages must certify separately and match the base title ID exactly."
**Related:** package format, entitlement, store submission, base package
**Plain:** Extra content sold or given for a game, like new levels or outfits. It is tied to that game and to what you own, and has its own bundle, version and release checks.
**Simple:** You buy a new island for your farming game, and it downloads and appears on your map.

### expansion pack (major DLC)
**Meaning:** Large DLC packages, sometimes substantial enough to require separate certification or age-rating updates. Expansions often need their own store listing.
**Usage:** "The expansion pack needs its own age rating, not just the base game's."
**Related:** DLC, age rating, store submission, certification
**Plain:** A large add-on for a game, sometimes big enough to need its own approval or a new age rating. It often gets its own page in the store.
**Simple:** Your adventure game gets a whole new country to explore, with a new story and its own price.

### season pass
**Meaning:** A store product granting access to a bundle of future DLC packages. Season passes are entitlement bundles, not packages themselves.
**Usage:** "The season pass entitlement unlocks all three DLC packages automatically."
**Related:** DLC, entitlement, store listing, entitlement check
**Plain:** A store purchase that gives you a set of add-ons that will come out later. It is a right to receive content, not a download itself.
**Simple:** You pay once, and over the year three new maps unlock in your game as each one comes out.

### entitlement bundle (content bundle)
**Meaning:** A store product or promotion that grants multiple packages or content IDs to a user. Bundles are resolved through the platform entitlement system.
**Usage:** "Resolve the entitlement bundle before granting DLC access, not per package."
**Related:** entitlement, DLC, store submission, package
**Plain:** A store product or deal that gives a player several pieces of content at once. The console's system for tracking what you own works out what you receive.
**Simple:** You buy a deluxe edition and get the game, two costumes and a soundtrack all at once.

### store listing (store page)
**Meaning:** The platform store entry for a title, including name, description, imagery, ratings and pricing. Store metadata is reviewed and must match the submitted package.
**Usage:** "The store listing metadata must match the package manifest and age rating."
**Related:** store submission, age rating, title ID, metadata
**Plain:** A game's page in the console store, with its name, description, pictures, age rating and price. The console maker reviews it, and it must match the game actually sent in.
**Simple:** You open the store, see the game's cover art, screenshots, price and age rating, then tap Buy.

### store metadata
**Meaning:** Text, images, tags and legal declarations attached to a store listing. Metadata changes may require review separate from the game package.
**Usage:** "Update store metadata separately; do not bundle it with a code patch."
**Related:** store listing, age rating, content descriptors, review
**Plain:** The text, pictures, tags and legal notes attached to a game's store page. Changing them may need its own review, separate from the game itself.
**Simple:** The team fixes a typo in the game's store description, and the store checks the new wording before showing it.

### rating certificate (classification certificate)
**Meaning:** The official document from a rating body classifying a game for a region. It must match the submitted build's content exactly.
**Usage:** "The rating certificate and store metadata must agree on content descriptors."
**Related:** age rating, content descriptors, store listing, region codes
**Plain:** The official document from an age-rating group saying which ages a game suits in one part of the world. It must match exactly what is in the version submitted.
**Simple:** A rating group reviews a game and gives the studio an official paper saying 12+. The submitted game must contain exactly what that paper covers.

### region codes (regional identifiers)
**Meaning:** Platform and rating region codes controlling where and how a title can be sold and displayed. Region codes affect language sets, ratings and store availability.
**Usage:** "Check region codes before submission; the EU rating differs from the US one."
**Related:** store submission, age rating, localisation, certification
**Plain:** Codes for parts of the world that control where a game can be sold and how it appears. They affect which languages, age ratings and store pages apply.
**Simple:** The same game shows a different age label and different languages in the European store than in the American one.

### regional submission (per-region release)
**Meaning:** Separate submissions or metadata updates for different sales regions, driven by rating and legal differences. One build may satisfy multiple regions with per-region listings. A build approved in one region may need changes for another.
**Usage:** "Regional submission split the language set by rating territory."
**Related:** region codes, age rating, store listing, certification
**Plain:** Sending a game or its store details separately for different parts of the world, because rules and ratings differ. One version may work in several places, or need changes for one.
**Simple:** A game is approved in America, but Germany needs a changed scene before it can be sold there.

### store submission (release submission)
**Meaning:** Delivering a certified package and store metadata to the platform for publication on the store. Store submission is separate from, and follows, certification.
**Usage:** "The store submission requires the certification verdict before it is accepted."
**Related:** certification, store listing, package, gold master
**Plain:** Sending a game that already passed the console maker's checks, plus its store details, for publication on the store. This step comes after those checks are done.
**Simple:** After the game passes testing, the team hands over the game and its store page, and soon it shows up for sale.

### release date (launch date)
**Meaning:** The scheduled store publication date tied to submission, certification and marketing milestones. Launch dates drive patch and certification schedules.
**Usage:** "The launch date leaves no room for a second certification run."
**Related:** store submission, certification, scheduling, day-one patch
**Plain:** The planned day a game goes on sale, linked to deadlines for testing, approval and advertising. That date decides when updates and approvals must be finished.
**Simple:** The game's launch is set for March 3rd, so every fix and approval must be done before then.

### launch (store launch, release)
**Meaning:** The moment a title becomes available on the store and to users. Launch requires package, patch and entitlement systems to be ready.
**Usage:** "The launch failed because the day-one patch was not certified in time."
**Related:** store submission, day-one patch, certification, entitlement
**Plain:** The moment a game becomes available in the store for players. The game, its updates and the system that tracks purchases must all be ready by then.
**Simple:** At midnight the Buy button appears, and thousands of players start downloading the game.

### pre-order (preorder, pre-launch)
**Meaning:** A store sale granting access before launch, often with early-access or bonus content entitlements. Pre-orders complicate launch-day entitlement checks.
**Usage:** "Pre-orders need the bonus DLC entitlement ready before launch day."
**Related:** entitlement, DLC, store listing, launch
**Plain:** Buying a game before it comes out, often with early play or bonus items. This makes checking who owns what on launch day trickier.
**Simple:** You order the game a month early, and on release day it's ready to play with a bonus sword.

### early access (beta access, pre-launch access)
**Meaning:** Granting a subset of users early play before official launch, often via entitlement or store flags. Early access builds must still certify or be exempted.
**Usage:** "Early access users get the base package but not the certification-passing build."
**Related:** pre-order, entitlement, certification, store listing
**Plain:** Letting some players start playing before the official release, often by marking their purchase or store account. Those early versions still need approval, unless they are excused.
**Simple:** Players who bought the special edition start playing three days before everyone else.

### store review (platform review)
**Meaning:** Platform examination of a store listing, metadata and package for branding, rating and policy compliance. Review is separate from technical certification.
**Usage:** "Store review rejected the listing for an unapproved trademark in the title."
**Related:** store submission, age rating, branding, certification
**Plain:** The console maker checks a game's store page, details and files for correct logos, age ratings and rule-following. This is separate from the technical testing of the game.
**Simple:** The store rejects a game's page because its title uses another company's brand name without permission.

### splash screen (title screen, launch logo)
**Meaning:** Mandatory or permitted logo screens shown at launch, subject to duration and skippability rules. Splash screens are platform-controlled, not free branding space.
**Usage:** "Splash screen requirements cap the logo sequence and forbid blocking input."
**Related:** advertising and branding rules, boot time, first-frame failure, certification
**Plain:** The logo screens shown when a game starts, with rules on how long they last and whether players can skip them. The console controls these; they aren't free advertising space.
**Simple:** You start a game, see two quick company logos, press a button, and jump to the menu.

### package contents (installed content)
**Meaning:** The files, assets and data installed to console storage from a package, subject to storage quotas. Extra files beyond the package are rejected.
**Usage:** "The package contents must fit the storage quota or installation fails."
**Related:** package format, storage quota, title storage, installation
**Plain:** Everything copied onto the console's storage from a game bundle, which must fit the space allowed. Files that weren't in the bundle are refused.
**Simple:** Like moving into a storage unit: only items on the list go in, and they must fit the space.

### install size (installed footprint)
**Meaning:** The disk space a package occupies after installation, governed by platform limits and user storage. Install size affects store listing and user experience.
**Usage:** "Install size grew past the platform limit, so split audio into DLC."
**Related:** package contents, storage quota, DLC, hardware budgets
**Plain:** How much storage a game takes up once installed, limited by the console's rules and the player's free space. It is shown in the store and affects players.
**Simple:** Your console says the new game needs 80 gigabytes, so you delete an old game to make room.

### optional content (optional install)
**Meaning:** Content such as high-resolution textures or language packs that users can choose to install. Optional content must still certify and respect entitlements.
**Usage:** "Optional content is skipped on install but must still pass certification."
**Related:** DLC, package contents, storage quota, certification
**Plain:** Extra content, such as sharper pictures or more languages, that players can choose to install or skip. It still has to pass checks and respect what the player owns.
**Simple:** When installing, you skip the extra-sharp graphics pack to save space, and the game still plays fine.

### language pack (localisation pack)
**Meaning:** Separate package content for additional languages, installed on demand or bundled. Language packs must match the base package version and certify.
**Usage:** "The language pack submission was rejected for mismatching the base package version."
**Related:** localisation, DLC, package version, certification
**Plain:** Separate content that adds more languages to a game, downloaded when needed or included from the start. It must match the game's version and pass approval.
**Simple:** You switch the game to French, and it downloads the French voices and text before continuing.

### disc package (physical package, boxed package)
**Meaning:** A physical release containing the base game on disc, with install and patch behaviour. Disc packages have distinct install and update rules from digital.
**Usage:** "The disc package installs the base game; the patch still downloads."
**Related:** package format, store submission, patch, installation
**Plain:** A version of a game sold on a physical disc in a box. It installs and updates differently from a downloaded copy.
**Simple:** You put the game disc in, it installs from the disc, then still downloads the latest update online.

### digital package (download package, e-shop package)
**Meaning:** A purely downloadable package delivered through the store, without physical media. Digital packages are smaller in distribution but still subject to install size limits.
**Usage:** "The digital package download failed because the content ID did not match."
**Related:** store submission, package format, content ID, download
**Plain:** A game sold only as a download from the store, with no disc. It still has to fit within the console's storage limits.
**Simple:** You buy the game in the online store and it downloads straight onto your console, no box involved.

### download (content download)
**Meaning:** Fetching package or DLC data from the store or content servers to console storage. Downloads are entitlement-checked and resumable.
**Usage:** "The download resumed after the network dropped mid-install."
**Related:** store submission, package, entitlement, storage
**Plain:** Getting game or add-on files from the store's servers onto the console's storage. The console checks that you own them, and an interrupted download can continue later.
**Simple:** Your internet drops halfway through, and when it returns the download continues from where it stopped.

### installation (install)
**Meaning:** The platform process copying package contents to console storage under entitlement and version checks. Installation can fail for quota, version or entitlement reasons.
**Usage:** "Installation failed because the package version is older than the installed patch."
**Related:** package contents, storage quota, patch version, entitlement
**Plain:** The console copies a game's files onto its storage after checking that you own it and the version fits. It can fail if there's no space, the version is wrong, or you don't own it.
**Simple:** You press Install, a progress bar fills, and then the game's icon appears on your home screen.

### uninstall (remove content)
**Meaning:** Removing a package or DLC from console storage, freeing space and clearing entitlement state. Uninstall must not corrupt related saves or patches.
**Usage:** "Uninstalling the DLC left the base game unable to load its saves."
**Related:** package, DLC, storage quota, save data
**Plain:** Removing a game or add-on from the console's storage to free up space. It must not damage your saved progress or other updates.
**Simple:** You delete a racing game to free space; reinstall it later and your saved progress is still there.

### package signing (signing the package)
**Meaning:** Cryptographically signing a package with platform keys so the system OS trusts and runs it. Unsigned packages fail retail installation.
**Usage:** "The package signing failed because the developer certificate expired."
**Related:** signing keys, retail kit, package format, security
**Plain:** Adding a digital seal to a game bundle, using keys from the console maker, so the console trusts and runs it. Without the seal, normal retail installation fails.
**Simple:** Like a wax seal on a letter: the console only opens bundles with the console maker's unbroken seal.

### signing keys (platform keys, release keys)
**Meaning:** Cryptographic keys issued by the platform for signing packages, patches and updates. Keys are tied to the developer account and organisation.
**Usage:** "Rotate the signing keys before the old certificate expires mid-submission."
**Related:** package signing, developer account, security, provisioning
**Plain:** Secret digital keys the console maker gives developers to seal their games, updates and add-ons. Each key belongs to a specific developer account and company.
**Simple:** Like an official stamp only one company owns; anything stamped with it is known to come from them.

### encryption (package encryption)
**Meaning:** Platform-required encryption of package contents to prevent tampering and unauthorised copying. Encrypted packages decrypt only on entitled consoles.
**Usage:** "Enable encryption on the package or the platform rejects it at submission."
**Related:** package signing, security, entitlement, retail kit
**Plain:** The console maker requires a game's files to be scrambled so they can't be changed or copied without permission. Only consoles allowed to play the game can unscramble them.
**Simple:** Your friend copies your game files to their console, but without owning the game they're unreadable gibberish.

### content encryption (asset encryption)
**Meaning:** Encryption applied to specific package content such as assets or media, separate from package signing. Content encryption is enforced at load time.
**Usage:** "The content encryption key was missing from the manifest, so assets failed to load."
**Related:** encryption, package signing, entitlement, security
**Plain:** Scrambling specific parts of a game, like pictures or videos, separate from the bundle's digital seal. The files are unscrambled only when the game loads them.
**Simple:** The game's secret ending video stays scrambled on the disc until the game opens it at the right moment.

### family sharing (shared entitlements)
**Meaning:** Platform features allowing multiple accounts or consoles to share a title's entitlement, subject to platform rules. Shared entitlements complicate DLC and save access.
**Usage:** "Family sharing does not extend to DLC, so test the entitlement separately."
**Related:** entitlement, account system, DLC, platform services
**Plain:** Console features that let several accounts or consoles share one purchased game, within the console's rules. This makes add-ons and saves harder to handle.
**Simple:** Your brother plays the game you bought on his own account, but can't use the add-on you purchased.

### region lock (region restriction)
**Meaning:** Platform or publisher restrictions limiting a package or DLC to specific sales regions. Region locks must be declared in store metadata.
**Usage:** "The region lock prevents EU users from buying the JP-only DLC."
**Related:** region codes, store listing, DLC, age rating
**Plain:** Limits from the console maker or publisher that allow a game or add-on in only certain parts of the world. These limits must be listed in the store details.
**Simple:** A costume pack sold only in Japan doesn't appear in the store for a player in France.

### regional pricing
**Meaning:** Store pricing adjusted per region, sometimes tied to entitlement or currency rules. Regional pricing affects store metadata and submission.
**Usage:** "Regional pricing must be set in the store listing, not in the package."
**Related:** store listing, store metadata, region codes, entitlement
**Plain:** Store prices set differently for each part of the world, sometimes following currency or purchase rules. These prices are part of the store details sent for approval.
**Simple:** The same game costs 60 dollars in America and a different amount in another country's store.

### currency handling (price formatting)
**Meaning:** Platform rules for displaying prices, currencies and regional formatting in store listings and in-game purchases. Formatting errors fail store review.
**Usage:** "Currency handling failed the listing because the yen price had decimals."
**Related:** store listing, regional pricing, region codes, localisation
**Plain:** Console rules for showing prices, money symbols and local number styles in the store and in games. Getting the format wrong can fail the store's review.
**Simple:** A price shows as ¥500.50, but yen has no cents, so the store sends it back to be fixed.

### in-game purchase (microtransaction, IAP)
**Meaning:** Store-mediated purchases of virtual goods or currency within a running title. In-game purchases require platform integration, entitlement checks and certification.
**Usage:** "The in-game purchase flow failed certification because the receipt was not validated."
**Related:** entitlement, store submission, platform services, certification
**Plain:** Buying digital items or game money inside a running game, with the store handling the payment. It needs the console's purchase system, ownership checks and approval.
**Simple:** You tap Buy on a golden helmet in the game shop, confirm the payment, and it appears on your character.

### virtual currency (in-game currency)
**Meaning:** Platform or game-specific currency bought through the store and spent in-game, tracked by entitlement. Virtual currency purchases must survive offline and suspend.
**Usage:** "Virtual currency spent offline must reconcile when the user reconnects."
**Related:** in-game purchase, entitlement, platform services, save data
**Plain:** Game money bought through the store and spent inside the game, with the console tracking how much you have. It must stay correct even offline or if the game is paused.
**Simple:** You buy 500 gems, spend some on a plane, and your gem count is still correct when you reconnect.

### receipt validation (purchase receipt)
**Meaning:** Platform verification that a purchase receipt is genuine and entitlement-bearing. Titles must not trust client-side purchase claims.
**Usage:** "Receipt validation failed because the devkit certificate does not match retail."
**Related:** in-game purchase, entitlement, signing, security
**Plain:** The console checks that a purchase record is real and proves the player paid. Games must not believe a player's device just because it says something was bought.
**Simple:** The game asks the store to confirm your coin purchase before adding the coins, so a faked message gets nothing.

### refund handling (store refund)
**Meaning:** Platform rules for handling refunds, including revoking entitlement and cleaning up related content. Refunds can arrive mid-session or offline.
**Usage:** "Refund handling revoked the DLC entitlement, so the game relocked the content."
**Related:** entitlement, store submission, DLC, platform services
**Plain:** Console rules for when a player gets money back: taking away what they bought and cleaning up related content. A refund can arrive while someone is playing or offline.
**Simple:** You get a refund for a bonus map, and next time you open the game that map is locked again.

### store policies (platform store rules)
**Meaning:** Platform rules governing store listings, content, pricing, updates and user communication. Policies are enforced at review and can require changes.
**Usage:** "Store policies rejected the listing for an unapproved cross-promotion banner."
**Related:** store review, advertising and branding rules, store listing, certification
**Plain:** The console maker's rules for store pages, content, prices, updates and how games talk to players. They are checked during review and can force changes.
**Simple:** The store refuses a game's page until the team removes a banner advertising another product.

### cross-promotion (cross-platform promotion)
**Meaning:** Platform restrictions on promoting other stores, platforms or payment options in a title. Cross-promotion rules differ sharply between PC and consoles.
**Usage:** "Cross-promotion rules forbid the PC store link inside the console pause menu."
**Related:** advertising and branding rules, store policies, store listing, certification
**Plain:** Console rules limiting how much a game can advertise other stores, systems or payment options. These rules are much stricter on consoles than on computers.
**Simple:** A console game's menu can't show a link saying 'Buy cheaper on our website'.

### parental controls (family controls)
**Meaning:** Platform features allowing guardians to restrict play time, content ratings and purchases for child accounts. Games must respect parental-control signals.
**Usage:** "Parental controls disabled the unrated content, so the game hid that mode."
**Related:** age rating, platform services, account system, privacy
**Plain:** Console settings that let parents limit a child's play time, game age ratings and spending. Games must follow these settings.
**Simple:** A parent sets a two-hour daily limit, and the console warns their child when time is almost up.

### store API (store integration)
**Meaning:** Platform APIs allowing a title to query store data, entitlements, purchases and store listings at runtime. Store APIs are entitlement-gated and sandboxed.
**Usage:** "Query the store API for the DLC entitlement before unlocking the content."
**Related:** entitlement, in-game purchase, platform services, sandboxing
**Plain:** Tools the console gives games to look up store information while running, like purchases, owned items and product pages. Each game only sees what it's allowed to.
**Simple:** The game checks with the store whether you own the extra chapter, and only then unlocks it.

### deep link (store deep link)
**Meaning:** Platform mechanisms launching a title from a store link, QR code or external prompt, often carrying context. Deep links affect launch arguments and entitlement state.
**Usage:** "The deep link launched the game with a DLC context we had to parse."
**Related:** launch, store listing, package, entitlement
**Plain:** A way to start a game from a store link, a scannable code or another prompt, often carrying extra details. These details change how the game starts and what it unlocks.
**Simple:** You scan a code on a poster with your phone, and your console opens the game straight to the new add-on.

### marketing assets (store imagery)
**Meaning:** Platform-required screenshots, trailers, logos and artwork for store listings, subject to resolution and branding rules. Marketing assets are reviewed separately from the package.
**Usage:** "The marketing assets failed store review because the screenshot had debug UI."
**Related:** store listing, advertising and branding rules, store review, certification
**Plain:** The screenshots, trailers, logos and artwork a console store requires for a game's page, with rules on size and branding. They are reviewed separately from the game.
**Simple:** The store rejects a screenshot because a testing menu is visible in the corner, so the team takes a new one.

### trailer requirements
**Meaning:** Platform rules for video trailers on store listings, including codec, length and content restrictions. Trailer failures delay store review.
**Usage:** "Trailer requirements rejected the listing because the codec was not platform-supported."
**Related:** store listing, marketing assets, store review, codecs
**Plain:** Console rules for game trailers on store pages, such as video format, length and what can be shown. A trailer that breaks them delays the store's review.
**Simple:** A team uploads its trailer, but the store can't play that video file type, so they re-export it.

### legal metadata (legal disclosures)
**Meaning:** Platform-required legal text, privacy notices, terms links and rating disclosures in store listings. Legal metadata is reviewed with the listing.
**Usage:** "Legal metadata missing the privacy notice delayed store review by a week."
**Related:** store listing, privacy requirements, age rating, store review
**Plain:** Legal text a console store requires on a game's page, like privacy notices, terms links and age-rating notes. It is reviewed along with the page.
**Simple:** A game's store page is held back because it has no link to its privacy notice, so the team adds the link.

### privacy policy (store privacy disclosure)
**Meaning:** Platform-required privacy disclosures for titles collecting personal data, shown in store listings and in-title. Privacy policies must match actual data use.
**Usage:** "The privacy policy in the store listing must match what the game actually collects."
**Related:** privacy requirements, store listing, platform services, legal metadata
**Plain:** A notice a console store requires when a game collects personal information, shown on the store page and in the game. It must match what the game actually collects.
**Simple:** The store page says the game collects only your nickname, so it must not secretly save your location.

### store update (listing update)
**Meaning:** Changes to store metadata, pricing or imagery without a package update. Listing updates undergo separate review.
**Usage:** "The store update changed the description but did not require re-certification."
**Related:** store listing, store metadata, store review, patch
**Plain:** Changing a game's store page, like its description, price or pictures, without changing the game itself. These changes go through their own review.
**Simple:** The team edits the game's description and adds a screenshot; the store reviews the change first, and nobody downloads a new game.

### maintenance mode (store maintenance)
**Meaning:** Periods when store or platform services are unavailable for maintenance, affecting downloads, purchases and entitlement checks. Games must degrade gracefully.
**Usage:** "The game launched during store maintenance and still reached the title screen."
**Related:** network error handling, entitlement, offline mode, platform services
**Plain:** Times when the store or console services are switched off for upkeep, stopping downloads, purchases and ownership checks. Games must keep working as well as they can.
**Simple:** The store is down for repairs, but you can still start the game you already own and play offline.

### server maintenance (platform service downtime)
**Meaning:** Platform service outages for accounts, store or online features that titles must tolerate. Titles cannot assume servers are always reachable.
**Usage:** "Server maintenance took down accounts, so the game ran offline as designed."
**Related:** network error handling, platform services, offline mode, entitlement
**Plain:** Times when the console's online services, like accounts, the store or multiplayer, are down. Games can't assume the servers are always reachable and must cope.
**Simple:** Online play is down tonight, so the game shows a message and lets you play the story offline.

### store analytics (sales and download metrics)
**Meaning:** Platform-provided data on downloads, sales, refunds and user engagement, available through the developer account. Analytics inform patches and marketing.
**Usage:** "Store analytics showed the patch download was failing for a specific region."
**Related:** developer account, submission portal, store submission, marketing
**Plain:** Information from the console maker about a game's downloads, sales, refunds and how much people play, available to the developer. It helps plan updates and advertising.
**Simple:** The team sees downloads of their update failing only in one country, and fixes the problem there.

### user reviews (store feedback)
**Meaning:** Platform-collected user ratings and reviews that publishers must monitor and sometimes respond to. Reviews are not certification but affect launch health.
**Usage:** "User reviews flagged the day-one patch bug before our own telemetry did."
**Related:** store listing, patch, day-one patch, platform services
**Plain:** Star ratings and comments players leave on a store page, which publishers need to watch and sometimes answer. They aren't part of the approval process but show how a launch is going.
**Simple:** Several reviews mention crashes on level three, so the team rushes a fix.

### launch window (release window)
**Meaning:** The coordinated schedule of certification, store submission, patch and marketing for a launch date. Launch windows are tight and shared across teams.
**Usage:** "The launch window leaves no slack for a second certification pass."
**Related:** certification, store submission, day-one patch, scheduling
**Plain:** The tightly planned period of testing, store submission, updates and advertising around a game's release date. Many teams share it, so there is little spare time.
**Simple:** If approval fails once, there's no time to try again before the release day ads go live.

### release schedule (milestone schedule)
**Meaning:** The internal plan aligning feature freezes, certification, store submission and launch. Schedule changes ripple across certification and marketing.
**Usage:** "The release schedule slipped, so certification moved to the next slot."
**Related:** certification, launch window, scheduling, gold master
**Plain:** A team's plan lining up when features stop, when testing happens, when the game is sent to the store, and the launch date. A delay in one step pushes the others back.
**Simple:** Testing starts a week late, so the store submission and the launch party both move a week.

### feature freeze (code freeze for cert)
**Meaning:** The point after which no new features enter a submission build, only fixes. Feature freezes protect certification scope and schedule.
**Usage:** "Feature freeze means the certification build only takes critical fixes."
**Related:** gold master, release candidate, certification, submission
**Plain:** The point after which no new features are added to the version being sent for approval, only fixes. This keeps the approval work small and on time.
**Simple:** A designer wants to add a new mini-game, but the cutoff passed, so only bug fixes are allowed now.

### code freeze (development freeze)
**Meaning:** A milestone halting non-essential code changes before certification or launch. Code freezes reduce regression risk in submission builds.
**Usage:** "Code freeze was missed, so certification slipped a week."
**Related:** feature freeze, gold master, certification, scheduling
**Plain:** A deadline that stops all but essential changes to the game's code before approval or launch. This lowers the chance that a late change breaks something that worked.
**Simple:** A week before launch, the team stops tweaking anything except a crash, so nothing new breaks.

### regression testing (cert regression)
**Meaning:** Re-testing previously passing requirements after a fix or patch to ensure nothing new broke. Regression scope is driven by the certification report.
**Usage:** "The regression testing after the save fix passed all related cases."
**Related:** certification, resubmission, QA, testkit
**Plain:** After a fix or update, testers check again things that passed before, to make sure nothing new broke. The approval report decides what gets rechecked.
**Simple:** After fixing the save button, testers also re-check loading, settings and quitting, to be sure those still work.

### QA sign-off (quality approval)
**Meaning:** Internal approval that a build is ready for certification or store submission, separate from platform verdicts. QA sign-off prevents submitting known-defective builds.
**Usage:** "Do not submit without QA sign-off on the testkit build."
**Related:** certification, QA, submission, gold master
**Plain:** The team's own testers approve that a version is ready to send to the console maker or store. It's separate from the console maker's decision and stops known broken versions going out.
**Simple:** The testers write 'ready' on the build; only then does the team send it to the console maker.

### launch checklist (release checklist)
**Meaning:** The internal list of certification, store, patch, rating and marketing items that must all pass before launch. Checklists prevent missing launch-blocking items.
**Usage:** "Run the launch checklist before submitting the package and listing."
**Related:** certification, store submission, age rating, scheduling
**Plain:** The team's list of approvals, store items, updates, ratings and advertising that must all be done before launch. It keeps anything that could block launch from being forgotten.
**Simple:** Like a pre-flight checklist: tick store page done, rating done, update approved, then launch.

### post-launch support (live service support)
**Meaning:** Ongoing patches, content and store updates after launch, governed by platform update and certification rules. Post-launch work requires new submissions and certifications.
**Usage:** "Post-launch support means another certification run for the next patch."
**Related:** patch, DLC, store submission, certification
**Plain:** Updates, new content and store changes after a game launches, following the console's update and approval rules. Each new piece needs another submission and approval.
**Simple:** Two months after launch, the team releases a fix and a new costume, each approved before players get it.

### live service (ongoing content service)
**Meaning:** A title supported with ongoing content, events and updates after launch, requiring repeated store and certification submissions. Live services strain update chains and certification scheduling.
**Usage:** "The live service needs a new certification every season."
**Related:** patch, DLC, store submission, post-launch support
**Plain:** A game kept going after launch with new content, events and updates, each needing store and approval submissions again. This puts steady pressure on updates and approval schedules.
**Simple:** Every few months your online shooter adds a new season with fresh maps, outfits and challenges.

### content update (content patch)
**Meaning:** An update adding or changing content after launch, distinct from code patches. Content updates follow platform update and certification rules.
**Usage:** "The content update added new levels but reused the base package certification."
**Related:** patch, DLC, store submission, certification
**Plain:** An update that adds or changes game content, like levels or items, after launch, separate from code fixes. It follows the same console update and approval rules.
**Simple:** A puzzle game update adds 20 new puzzles, but the game itself works exactly the same way.

### update policy (patch policy)
**Meaning:** Platform rules governing how and when updates can be applied, including mandatory updates and user consent. Update policies affect launch and certification.
**Usage:** "The update policy requires user consent before applying a mandatory patch."
**Related:** patch, day-one patch, system update, certification
**Plain:** Console rules for how and when updates are applied, including required updates and asking players first. These rules affect launch and approval.
**Simple:** Your console asks 'Install the update now?' before changing your game, as its rules require.

### mandatory patch (forced update)
**Meaning:** An update the platform or publisher requires before play, often for launch-blocking fixes. Mandatory patches must be certified and communicated clearly.
**Usage:** "The mandatory patch blocked play until installed, as required."
**Related:** patch, day-one patch, update policy, certification
**Plain:** An update that must be installed before you can play, often fixing serious problems. It must be approved and clearly explained to players.
**Simple:** You start the game, and it says you must install an update before playing, so you wait.

### update notification (update prompt)
**Meaning:** Platform mechanisms informing users that an update is available or required. Notifications must be clear and not misleading.
**Usage:** "The update notification appeared at launch and blocked the title screen until accepted."
**Related:** patch, mandatory patch, store submission, user interface
**Plain:** The console's way of telling players an update is available or needed. The message must be clear and not misleading.
**Simple:** You open the game and a message says a new update is ready, with an Install button.

### download queue (download scheduling)
**Meaning:** Platform management of queued downloads, patches and DLC installs, subject to storage and entitlement. Games must tolerate delayed or queued downloads.
**Usage:** "The download queue stalled the DLC install until storage was freed."
**Related:** download, installation, storage quota, entitlement
**Plain:** The console lines up waiting downloads, updates and add-ons and handles them in turn, depending on storage space and ownership. Games must cope if their downloads are delayed or waiting.
**Simple:** Your new add-on sits waiting in the download list until you delete an old game to make room.

### background download (background install)
**Meaning:** Installing or updating content while the title is not in the foreground, subject to platform rules. Background downloads are limited on consoles.
**Usage:** "Background downloads pause when the game is in the foreground."
**Related:** download, installation, lifecycle, platform services
**Plain:** Installing or updating a game while you're not using it, following the console's rules. Consoles limit how much downloading happens this way.
**Simple:** You put your console to sleep at night, and by morning your game's update is installed.

### resume download (resumable download)
**Meaning:** The ability to resume interrupted downloads from where they stopped. Resumable downloads must survive suspend, power loss and network changes.
**Usage:** "The download resumed after the console woke from standby."
**Related:** download, suspend/resume, network error handling, installation
**Plain:** A download that was interrupted can continue from where it stopped instead of starting over. It must survive the console sleeping, losing power, or the network changing.
**Simple:** The power goes out at 70 percent; when it returns, the download continues from 70, not zero.

### package integrity (integrity verification)
**Meaning:** Platform checks that installed package content matches the signed and encrypted original, detecting corruption or tampering. Integrity failures prevent launch.
**Usage:** "Package integrity failed because a file was modified after installation."
**Related:** package signing, encryption, installation, security
**Plain:** The console checks that a game's installed files exactly match the sealed original, catching damage or tampering. If the check fails, the game won't start.
**Simple:** Someone edits a game file to get unlimited lives, and the console refuses to start the game.

### tamper detection (integrity checking)
**Meaning:** Platform or publisher mechanisms detecting modified or pirated package content. Tamper detection is enforced by signing and encryption.
**Usage:** "Tamper detection rejected the build because the package was unpacked and repacked."
**Related:** package signing, encryption, security, retail kit
**Plain:** The console or publisher checks whether a game's package has been changed or pirated. Digital signatures and encryption (scrambling) make any change show up, so altered content is refused.
**Simple:** Someone opens a sealed cereal box and tapes it shut again. The store spots the broken seal and won't put it on the shelf.

### security (package security)
**Meaning:** Platform rules for signing, encryption, entitlement and sandboxing that protect packages and content from unauthorised access. Security failures fail certification.
**Usage:** "The security review flagged an unsigned debug build submitted as retail."
**Related:** package signing, encryption, entitlement, sandboxing
**Plain:** The console maker's rules for signing, scrambling and walling off a game's files so only allowed people and devices can use them. A game that breaks these rules fails the official approval check.
**Simple:** A game arrives at the shop without its maker's stamp. The shop inspector sends it back before it reaches any shelf.

### code obfuscation (code protection)
**Meaning:** Platform or publisher techniques obscuring executable code to deter reverse engineering, within platform limits. Obfuscation must not break certification or performance.
**Usage:** "Enable code obfuscation on the retail package, not the debug build."
**Related:** security, encryption, retail kit, performance
**Plain:** Game code is scrambled into a confusing form so others find it harder to take apart and copy. The scrambling must stay within console rules and must not slow the game or fail approval.
**Simple:** A chef writes the secret recipe in jumbled shorthand. The kitchen still cooks it fine, but a snooping rival can't follow it.

### debug symbols in package (symbol stripping)
**Meaning:** Whether debug symbols are included in a retail package, subject to size and platform rules. Symbols help crash analysis but bloat the package.
**Usage:** "Strip debug symbols from the retail package; keep them in the crash dump symbols."
**Related:** package contents, crash dump, symbol file, package size
**Plain:** A choice about whether the store version of a game keeps the extra labels that explain crashes. The labels help developers read crash reports but make the download bigger, and console rules limit them.
**Simple:** A toy ships without its bulky repair booklet. The factory keeps a copy, so they can still work out what broke when one comes back.

### package size limit (size cap)
**Meaning:** Platform limits on installed package size, including mandatory install and download data. Exceeding the size cap fails submission or store review.
**Usage:** "The package size limit forced us to split audio into a separate download."
**Related:** package contents, install size, DLC, storage quota
**Plain:** The console sets a maximum size for an installed game, counting both what must install and what must download. A game over that limit is rejected when submitted or reviewed for the store.
**Simple:** An airline lets you check one bag up to a set size. Yours is too big, so you pack the shoes in a separate bag.

### storage management (disk management)
**Meaning:** Platform rules and user tools for managing installed content, patches and DLC on console storage. Storage management affects install, update and uninstall flows.
**Usage:** "Storage management deleted the DLC to free space, breaking the save."
**Related:** install size, storage quota, uninstall, package contents
**Plain:** The console's rules and menus for handling installed games, updates and add-ons on its storage. They affect how things get installed, updated and removed.
**Simple:** Your console is full, so you open the storage menu and delete an old racing game to make room for a new update.

### disk space (available storage)
**Meaning:** The console's fixed or expandable storage available for installed packages, patches and saves. Low disk space is a common install and update failure.
**Usage:** "The update failed because available storage was below the patch size."
**Related:** storage quota, install size, hardware budgets, installation
**Plain:** The amount of storage the console has for installed games, updates and saved progress. It may be fixed or expandable, and running low often makes installs and updates fail.
**Simple:** An update needs more room than your console has left. The download stops until you delete something.

### external storage (USB storage, extended storage)
**Meaning:** Platform-supported external drives for storing packages, patches or saves, subject to platform rules. External storage has performance and entitlement constraints.
**Usage:** "External storage works for the base game but not for save data."
**Related:** storage quota, install size, hardware budgets, installation
**Plain:** A plug-in drive the console lets you use to store games, updates or saves, within the platform's rules. It can be slower, and not everything is allowed on it.
**Simple:** You move a big game onto a plug-in drive. It works, but it loads slower than from the console's own storage.

### install location (package location)
**Meaning:** The storage medium and path where a package is installed, internal or external, with platform rules. Install location affects performance and entitlement.
**Usage:** "Install location on external storage slows load times on the base model."
**Related:** external storage, install size, hardware budgets, storage quota
**Plain:** Where a game is installed, either inside the console or on a plug-in drive, following console rules. The choice can change how fast the game loads and whether it's allowed to run.
**Simple:** The same game loads quickly from the console's built-in storage but slowly from an old plug-in drive.

### progressive install (play while installing)
**Meaning:** Packaging a game in prioritized chunks so the player can start once an initial set is downloaded or copied, while the rest installs in the background. Console stores provide this through chunked package formats and install-order manifests.
**Usage:** "Put the tutorial in the first chunk so progressive install lets people play in minutes."
**Related:** asset manifest (asset index file), patching, content delivery
**Plain:** Progressive install lets you start playing a game before it has fully downloaded, because the first parts you need arrive first.
**Simple:** Like starting a box set's first episode while the rest of the series is still downloading.

### Steam depots and branches (SteamPipe)
**Meaning:** SteamPipe is Steam's content delivery system: depots are sets of files (per platform, language or DLC) bundled into a build, and branches are named, optionally password-protected channels such as beta, so a build can be tested before going live on the default branch.
**Usage:** "Push the build to the qa branch first, then set it live on default once it's signed off."
**Related:** beta channel, build pipeline (CI pipeline), patch, early access (beta access, pre-launch access)
**Plain:** Steam's way of storing a game's files in groups and offering different versions, like a test version for some players before everyone gets it.
**Simple:** Like a shop that keeps a test batch on a back shelf for a few customers before stocking the main shelf.

### demo build (trial version, kiosk demo)
**Meaning:** A restricted build of a game made for free trials, store kiosks or events, limited by content, time or features, often with idle timeouts and save restrictions, and submitted through certification as its own product.
**Usage:** "The kiosk demo resets to the title screen after two minutes idle and never writes saves."
**Related:** SKU (stock keeping unit, platform build variant), vertical slice, certification, build configuration
**Plain:** A cut-down version of a game for people to try for free or play at shops and events.
**Simple:** Like a free sample at the supermarket: a small taste of the real product.

### install chunks (chunk layout for progressive install)
**Meaning:** Dividing a console package into ordered chunks, with the launch-critical ones first, so the game can start once early chunks are installed while the rest downloads. The layout determines what players can do before the install finishes.
**Usage:** "Move the tutorial assets into the first install chunk so players can start while the campaign downloads."
**Related:** progressive install (play while installing), package format, background download (background install), patch-friendly packaging
**Plain:** Splitting a game's files into ordered parts so the first part installs quickly and the game can start while the rest arrives.
**Simple:** Moving into a house and unpacking the kitchen and beds first, then the rest of the boxes later.

### patch-friendly packaging (patch size optimization)
**Meaning:** Laying out package data so small content changes produce small download deltas, for example by aligning assets to fixed blocks, avoiding reordering, keeping compression local and not rebuilding unchanged archives.
**Usage:** "One shader change produced a 10 GB patch; we need patch-friendly packaging so the archive doesn't reshuffle."
**Related:** delta patch (binary patch, incremental update), install chunks (chunk layout for progressive install), patch (update patch, title update), compression
**Plain:** Organizing a game's files so that small updates only change small pieces, keeping update downloads short.
**Simple:** Keeping notes on separate cards instead of one long scroll, so fixing a typo means replacing one card, not the whole scroll.

### SKU (stock keeping unit, platform build variant)
**Meaning:** A distinct sellable product version of a game, defined per platform, region, edition or rating, each with its own product ID, package and sometimes content differences that must be built and certified separately.
**Usage:** "That's another SKU: the European deluxe edition needs its own package and product ID."
**Related:** product ID (title ID), age rating, entitlement bundle (content bundle), certification
**Plain:** A separate version of a product for sale, such as one per console, country or edition, each with its own code.
**Simple:** The same cereal sold in a small box and a family box: same food, but separate barcodes.

### cross-buy and generation upgrade entitlement
**Meaning:** Store arrangements where buying a game on one platform or generation grants the other version too, either automatically or through a paid upgrade, implemented with linked entitlements and careful save transfer.
**Usage:** "Check the upgrade entitlement so last-gen owners get the current-gen version and their saves carry over."
**Related:** entitlement (title entitlement), cross-gen development (last-gen and current-gen), cross-save (cross-device saves), SKU (stock keeping unit, platform build variant)
**Plain:** Buying a game once and getting it for more than one console or for the newer console too, sometimes for a small fee.
**Simple:** Buying a film and getting both the DVD and the digital copy in the same box.

### Smart Delivery (Xbox cross-generation delivery)
**Meaning:** An Xbox feature that installs the best available version of a game for the player's console from a single purchase. Developers can ship separate builds or assets per console generation under the same product.
**Usage:** "With Smart Delivery, Series S players no longer download the 4K texture set."
**Related:** cross-buy and generation upgrade entitlement, install chunks, cross-gen development, SKU
**Plain:** You buy a game once, and each Xbox automatically downloads the version made for it.
**Simple:** Ordering a T-shirt once and always receiving the size that fits you.

### Xbox Play Anywhere (one purchase for console and PC)
**Meaning:** An Xbox programme in which one digital purchase covers both the console and the Windows version of a game, with shared saves and achievements. It requires integrating Xbox services in both builds.
**Usage:** "For Xbox Play Anywhere, the PC build must read the same cloud saves."
**Related:** cross-buy and generation upgrade entitlement, cross-save, Smart Delivery, entitlement
**Plain:** Buy a digital game once and play it on both an Xbox and a Windows PC, with the same progress.
**Simple:** One train ticket that is also valid on the bus.

### MSIXVC (XVC, Xbox virtual container)
**Meaning:** The streamable, encrypted container formats for Microsoft game packages: XVC on Xbox consoles and MSIXVC for PC games in the Microsoft Store ecosystem. Data is grouped into chunks so a game can start before the whole package is downloaded.
**Usage:** "Build the MSIXVC with the new chunk layout and check the first launch time."
**Related:** package format, install chunks, progressive install, MicrosoftGame.config
**Plain:** The sealed box in which Microsoft delivers games, packed so that the important parts arrive first.
**Simple:** A removal van packed so that the kettle and the beds come out first.

### game-key card (download key card)
**Meaning:** A Nintendo Switch 2 physical card that does not contain the full game but lets the console download it. The card must be inserted to play, and the first launch needs an internet connection, so download size and storage planning matter as for a digital release.
**Usage:** "On a game-key card we save the cartridge capacity, but the box must state the download size."
**Related:** game cartridge, disc package, digital package, install size
**Plain:** A boxed game card that works as a key: the console downloads the game, and you keep the card inserted to play.
**Simple:** A cloakroom token: it isn't your coat, but without it you don't get one.

### virtual game card (digital game lending)
**Meaning:** Nintendo's way of managing digital Switch purchases like physical cards: they can be loaded on one console, ejected and loaded on another, or lent to a family group member for a limited time.
**Usage:** "Test what happens to the DLC when the virtual game card is ejected mid-session."
**Related:** family sharing, entitlement, game-key card, digital package
**Plain:** A downloaded game that you can take out of one console and put into another, like a real cartridge.
**Simple:** Moving a digital train ticket from your phone to your partner's phone: only one of you can travel with it.

### game cartridge (game card)
**Meaning:** Physical game media based on read-only memory chips. It has no moving parts and loads quickly, but capacity steps are fixed and larger sizes cost more per unit, which pushes teams to compress assets or move parts into a download.
**Usage:** "If we stay under the next cartridge size, we save money on every unit."
**Related:** disc package, game-key card, compression, install size
**Plain:** A small plastic card with the game stored on a chip inside.
**Simple:** Buying storage boxes in fixed sizes: one item too many and you pay for the next larger box.

### disc replication (disc manufacturing, disc pressing)
**Meaning:** Mass production of game discs from an approved master at an authorised plant. It needs lead time for pressing, printing and shipping, so the disc build is frozen weeks before launch and later fixes go into the day-one patch.
**Usage:** "Replication starts Monday, so anything found after that goes into the day-one patch."
**Related:** gold master, day-one patch, disc package, street date
**Plain:** Factories press thousands of copies of the finished game disc. After that, the disc itself cannot be changed.
**Simple:** A book at the printer's: later typos end up on a correction slip.

### street date (on-sale date, street date break)
**Meaning:** The agreed first day on which shops may sell a physical game. Copies sold early, a street date break, can expose spoilers and put players on servers and an unpatched disc build before launch.
**Usage:** "Assume a street date break and have the servers reject the disc version politely."
**Related:** release date, disc replication, day-one patch, mandatory patch
**Plain:** The day from which shops are allowed to sell the boxed game.
**Simple:** Bakers get the festival cakes early but may not put them in the window before Sunday.

### timed exclusivity (timed exclusive, console exclusive)
**Meaning:** A deal under which a game or its content appears on one platform first and on others only after an agreed period. It affects porting schedules, announcements and which platform names may be mentioned.
**Usage:** "The Xbox port is done, but timed exclusivity blocks the release until spring."
**Related:** release schedule, porting, launch window, platform revenue share
**Plain:** A game comes to one console first and may only appear on others after an agreed waiting time.
**Simple:** A film that runs only in one cinema chain for its first three months.

### platform revenue share (platform fee, store cut)
**Meaning:** The part of each sale that the store operator keeps before paying the developer. A share of around 30 percent has long been the common reference point for digital stores, but the terms vary by store, programme and contract.
**Usage:** "Model the forecast after platform revenue share, tax and refunds, not on the list price."
**Related:** regional pricing, store policies, refund handling, in-game purchase
**Plain:** The part of the price that the console's online shop keeps for itself.
**Simple:** A gallery keeping a share of every painting it sells for the artist.

### subscription catalogue deal (Game Pass deal, day-one subscription release)
**Meaning:** An agreement to offer a game in a platform's subscription library, usually for a fee, a usage-based payment or both. Launching there on day one trades some direct sales for guaranteed income and reach, and can bring many more players to the servers.
**Usage:** "With the subscription catalogue deal, plan for several times the launch concurrency."
**Related:** subscription, entitlement, launch, platform revenue share
**Plain:** The game is included in a monthly subscription, and the platform pays the studio for that.
**Simple:** A restaurant joining an all-inclusive hotel: fewer single bills, but a much fuller dining room.

### review code (press key, promo code)
**Meaning:** A download code or early entitlement given to press and creators before release. Review builds may differ from the launch version, so teams state known issues and make sure services and the day-one patch are ready by then.
**Usage:** "Send review codes only after the patch is live, or everyone will write about the crash."
**Related:** embargo, day-one patch, entitlement, release candidate
**Plain:** A free code that lets journalists play and judge the game before it goes on sale.
**Simple:** Inviting food critics to a trial dinner a week before the restaurant opens.

### file size optimization (duplicate asset removal)
**Meaning:** Shrinking a game's download and install size by removing repeated or unused content, compressing data and splitting optional languages or texture sets into separate packages. Duplicates once placed for faster disc seeks can often go on solid-state storage.
**Usage:** "The same rock texture is packed in twelve level bundles, deduplicate it before the next submission."
**Related:** pak file (archive file, asset bundle), asset manifest, texture compression, patch size
**Plain:** Making the game take less space by not storing the same thing twice and squeezing what remains.
**Simple:** Packing one shared phone charger for the family instead of one in every suitcase.

### pak file (archive file, asset bundle)
**Meaning:** A container holding many game files with an index, which makes reading, compression and patching easier than with loose files. How its contents are ordered affects load times and how large an update becomes.
**Usage:** "Keep new content in a separate pak file so the patch doesn't rewrite the big one."
**Related:** asset manifest, patch size, asset streaming, file size optimization (duplicate asset removal)
**Plain:** Many game files are bundled into one big package with a table of contents.
**Simple:** A binder with an index instead of hundreds of loose sheets.

### asset manifest
**Meaning:** A list of the files or bundles in a build with details such as versions, sizes and hashes. The game uses it to find content, and build tools compare manifests to work out what a patch or download must contain.
**Usage:** "Diff the asset manifest against the last release to see why the patch grew."
**Related:** pak file (archive file, asset bundle), patch size, checksum, downloadable content (DLC)
**Plain:** A packing list of everything the game contains and which version of each item it is.
**Simple:** A moving inventory: compare the old and new list to see what has to be sent.

### beta branch (test branch)
**Meaning:** A separate version of a game on a store's distribution system that only chosen accounts or code holders can install. Testers get upcoming builds there while ordinary players stay on the public release.
**Usage:** "I pushed the fix to the beta branch, so testers can verify it before it goes public."
**Related:** open beta and closed beta, nightly build, test account (sandbox account), release build
**Plain:** A side version of the game where changes are tried out before everyone gets them.
**Simple:** A shop offering a new recipe to a few regulars before it goes on the counter.

### open beta and closed beta
**Meaning:** Pre-release tests with outside players. A closed beta admits only invited accounts or code holders, while an open beta lets anyone with the platform join. Both test servers and stability, and console betas need the platform holder's process.
**Usage:** "The open beta is our load test for matchmaking, so watch the server graphs."
**Related:** beta branch (test branch), load testing, early access, certification
**Plain:** Players try the game before it is finished, either by invitation or open to all.
**Simple:** A restaurant's friends-and-family evening, followed by a preview night for the whole street.

### content delivery network (CDN)
**Meaning:** A spread-out set of servers that hold copies of game builds, patches and downloadable content close to players. Console downloads come through the platform's own delivery system, while games may use a CDN for their own live content.
**Usage:** "Put the event assets on the CDN and have the game check the manifest at startup."
**Related:** asset manifest, patch size, downloadable content (DLC), live operations
**Plain:** Copies of a download are kept on servers in many places, so each player gets it from somewhere nearby.
**Simple:** A popular book stocked in every town's shop instead of mailed from one warehouse.

### microtransaction consumable vs durable
**Meaning:** Two kinds of in-game purchase on console stores. A consumable, such as a currency pack, is used up and can be bought again, while a durable, such as a costume, stays owned and must be restored on reinstall or another console.
**Usage:** "Register the coin pack as consumable, and only mark it fulfilled after the coins are saved."
**Related:** entitlement, downloadable content (DLC), virtual currency, purchase restore
**Plain:** Some things you buy get used up, like potions. Others stay yours, like a new outfit.
**Simple:** A bus ticket is spent on one ride, while a bicycle you buy stays yours.

### deluxe edition (ultimate edition)
**Meaning:** A higher-priced store version of a game that bundles extras such as downloadable content, cosmetic items or early access. On console stores it is set up as a bundle of separate products, so each right must unlock correctly.
**Usage:** "Deluxe owners aren't getting the soundtrack skin, check the entitlement in the bundle."
**Related:** entitlement, downloadable content (DLC), season pass, store bundle
**Plain:** A more expensive version of the same game that comes with bonus content.
**Simple:** The same hotel room with breakfast and late checkout added for a higher price.

### free weekend (free trial period)
**Meaning:** A limited time when a platform lets players use the full game or a large part without buying it. The title has to detect the temporary license, end access properly and keep progress for those who purchase.
**Usage:** "Test what happens when the free weekend expires in the middle of a match."
**Related:** entitlement, game trial, save data, store promotion
**Plain:** For a few days anyone can play for free, in the hope that they buy it afterwards.
**Simple:** Free samples at a market stall, offered only on Saturday and Sunday.

### online-only game (always-online)
**Meaning:** A game that needs a network connection and its servers to be played at all. On console it must handle lost connections, sign-in problems, maintenance and resume from suspend with clear messages, which certification checks.
**Usage:** "Since it's online-only, waking from rest mode has to reconnect or return to the title screen."
**Related:** suspend and resume, server shutdown (sunsetting), certification, error handling
**Plain:** You can only play while connected to the internet. If the company's servers are off, the game stops working.
**Simple:** A phone call: without a line to the other end, there is nothing to do.

### delisted game
**Meaning:** A game removed from sale in a digital store, for reasons such as expired music or brand licenses or a publisher's decision. People who already own it can usually still download it, though online features may end.
**Usage:** "The music license runs out next year, so plan a patch or the game gets delisted."
**Related:** entitlement, music licensing, server shutdown (sunsetting), digital storefront
**Plain:** The game can no longer be bought, but earlier buyers often keep it.
**Simple:** A magazine issue no longer sold at the kiosk, while your copy stays on the shelf.

### wallet funds (platform wallet)
**Meaning:** Money stored in a player's platform account, added by card or gift code and spent in the console's store. Games do not handle it directly but request purchases through the platform's commerce interface.
**Usage:** "If wallet funds are too low, the store overlay handles the top-up and we just wait for the result."
**Related:** in-game purchase, entitlement, virtual currency, store overlay
**Plain:** A prepaid balance on your console account that you use to buy games and extras.
**Simple:** A prepaid cafeteria card: load it once, then pay from it at the counter.
