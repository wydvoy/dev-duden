# Auto-Update

### auto-updater
**Meaning:** Client logic that periodically checks for, downloads, verifies, and applies application updates.
**Usage:** "The auto-updater runs at launch and every six hours thereafter."
**Related:** update check, delta update, staged rollout
**Plain:** Code inside an app that, from time to time, looks for a newer version, downloads it, checks it is genuine, and installs it.
**Simple:** Your phone game notices a new version, fetches it, makes sure it really came from the makers, and installs it.

### update check
**Meaning:** A periodic request asking a server whether a newer signed release exists for this client.
**Usage:** "The update check respects metered connections and user deferrals."
**Related:** auto-updater, appcast, release manifest
**Plain:** An app regularly asks a server whether a newer, signed version exists for it. The answer decides whether anything gets downloaded.
**Simple:** Every morning your music app quietly asks its makers, "Anything new for me?" Most days the answer is no.

### appcast (Sparkle / WinSparkle)
**Meaning:** An RSS-style XML feed describing available updates, versions, URLs, and signatures.
**Usage:** "Publish the new build to the appcast with its Ed25519 signature."
**Related:** Sparkle, release manifest, feed
**Plain:** A feed file, similar to a news feed, that lists the available versions of an app, where to download each one, and the signatures proving they are genuine.
**Simple:** Like a shop's printed menu of new arrivals: each item shows its version, where to pick it up, and a seal from the maker.

### release manifest
**Meaning:** A signed structured document listing versions, artifacts, hashes, channels, and rollout rules.
**Usage:** "The release manifest is the single source the updater trusts."
**Related:** appcast, signed update, channels
**Plain:** A signed document listing release versions, their files, each file's fingerprint (a short code that changes if the file changes), which release streams get them, and rollout rules.
**Simple:** A sealed delivery list says which boxes are coming, who gets them, and a code on each box to prove nothing was swapped.

### Squirrel
**Meaning:** An auto-update and installation framework for Windows/macOS apps historically used with Electron.
**Usage:** "Squirrel handles install and delta updates from the RELEASES file."
**Related:** Squirrel.Windows, Velopack, delta update
**Plain:** A ready-made toolkit for installing apps and updating them on Windows and Mac, long used with Electron (a way to build desktop apps from web pages).
**Simple:** Instead of writing your own installer, you drop in a helper that sets up the app and keeps it updated for you.

### Squirrel.Windows
**Meaning:** The Windows implementation of Squirrel using NuGet-style packages and shortcuts management.
**Usage:** "Squirrel.Windows installs per-user and creates Start menu shortcuts itself."
**Related:** Squirrel, per-user install, RELEASES file
**Plain:** The Windows version of Squirrel. It installs apps from packages in a common package format and creates and manages their shortcuts.
**Simple:** You install a game and the helper puts it in your folder and adds its icon to the Start menu automatically.

### Velopack
**Meaning:** The maintained successor to Squirrel.Windows applying delta-aware, per-user installations.
**Usage:** "Velopack replaced Squirrel and still speaks the same RELEASES format."
**Related:** Squirrel, delta update, per-user install
**Plain:** The actively maintained replacement for Squirrel.Windows. It installs apps for one user at a time and can download just the changed parts of an update.
**Simple:** An old installer stops being cared for, so a newer one takes over the job and fetches only what changed.

### Sparkle
**Meaning:** macOS's long-lived update framework driven by appcasts with signature verification.
**Usage:** "Sparkle verifies the EdDSA signature before mounting the new DMG."
**Related:** appcast, EdDSA, notarization
**Plain:** A long-standing Mac toolkit for updating apps. It reads a feed of available versions and checks each download's signature before installing it.
**Simple:** A Mac drawing app reads a list of new versions, checks the maker's seal on the download, then installs it.

### WinSparkle
**Meaning:** A Windows port of Sparkle's appcast-based update-checking concept.
**Usage:** "WinSparkle polls the appcast and prompts in native UI."
**Related:** Sparkle, appcast, Windows
**Plain:** A Windows version of the idea behind Sparkle: an app reads a feed of available versions to check whether an update is waiting.
**Simple:** A Windows notes app peeks at a list of releases online and shows a small box: "A new version is ready."

### electron-updater
**Meaning:** The updater library for Electron apps using generic, GitHub, or S3 providers with YAML manifests.
**Usage:** "electron-updater reads latest.yml from the release bucket."
**Related:** Electron, provider, YAML manifest
**Plain:** A code library that updates Electron desktop apps. It finds new versions on a plain web server, GitHub or Amazon storage, using small description files written in YAML (a simple text format).
**Simple:** A desktop chat app opens a small text note online that says the newest version, then fetches it from that spot.

### latest.yml / channel manifest
**Meaning:** electron-updater's per-channel YAML describing version, files, hashes, and release date.
**Usage:** "latest.yml must list the blockmap or deltas silently fall back to full."
**Related:** electron-updater, blockmap, differential download
**Plain:** A small text file per release stream, used by electron-updater, saying the latest version, its files, their fingerprints and release date.
**Simple:** A note on the fridge reads: newest version 3.2, here are the files, here are their codes, released Tuesday.

### blockmap
**Meaning:** A map of content-defined blocks and hashes enabling differential download of only changed parts.
**Usage:** "Send the blockmap with each release so clients fetch only changed blocks."
**Related:** differential download, delta update, latest.yml
**Plain:** A list that splits a file into chunks and gives each chunk a fingerprint. Comparing lists shows which chunks changed, so only those need downloading.
**Simple:** Two jigsaw puzzles differ in three pieces. A checklist of pieces shows exactly which three to swap in.

### differential download
**Meaning:** Fetching only changed byte ranges/blocks between installed and target versions.
**Usage:** "Differential download cut our update traffic by seventy percent."
**Related:** blockmap, delta update, range request
**Plain:** Downloading only the parts of an app that changed between the installed version and the new one, instead of the whole thing.
**Simple:** Your game updates by grabbing just the new level and fixed sounds, not reinstalling everything you already have.

### delta update
**Meaning:** An update payload containing only the difference from the previous version, applied client-side.
**Usage:** "Delta updates are useless if the client skipped a version."
**Related:** patch chain, differential download, full update
**Plain:** An update package that contains only the differences from the previous version. The app on your computer applies those differences to build the new version.
**Simple:** Instead of mailing a whole new book, the publisher sends only the corrected pages, and you swap them in yourself.

### binary patch (bsdiff)
**Meaning:** A compact diff between two binaries applied by a patching tool to reconstruct the new file.
**Usage:** "bsdiff patching works on uncompressed binaries, not packaged installers."
**Related:** delta update, patch chain, compression
**Plain:** A compact list of differences between two program files. A patching tool applies it to the old file to rebuild the new one exactly.
**Simple:** A note says "change page 4 line 2, delete page 9." Follow it on the old copy and you get the new copy.

### patch chain
**Meaning:** A sequence of successive deltas letting a client upgrade across several skipped versions.
**Usage:** "Keep the patch chain short or fall back to a full package."
**Related:** delta update, binary patch, full update
**Plain:** A series of difference packages, one per version step, so an app several versions behind can catch up by applying them in order.
**Simple:** You missed three magazine corrections. Apply the first, then the second, then the third, and your copy is current.

### full update (full package)
**Meaning:** A complete installer or package downloaded regardless of the installed version.
**Usage:** "Fall back to a full update whenever delta application fails verification."
**Related:** delta update, differential download, rollback
**Plain:** Downloading the complete app package, no matter which version is already installed.
**Simple:** Rather than fixing a few pages, the shop sends you the whole new book.

### update channel
**Meaning:** A named release stream (stable, beta, nightly) with its own version lineage and audience.
**Usage:** "Nightly channel users get builds minutes after CI goes green."
**Related:** stable channel, beta channel, staged rollout
**Plain:** A named stream of releases, such as stable, beta or nightly. Each has its own sequence of versions and its own group of users.
**Simple:** One game has a normal version and a test version. Testers get new levels first; everyone else waits.

### stable channel
**Meaning:** The default channel carrying vetted releases to all users.
**Usage:** "Promote the beta build to the stable channel after soak time."
**Related:** update channel, beta channel, promotion
**Plain:** The default release stream that everyone gets. It carries only versions that have already been tested and checked.
**Simple:** A game's main version is released only after testers say it works. Everyone who doesn't choose otherwise gets that one.

### beta channel
**Meaning:** A pre-release channel for testing upcoming versions with willing users.
**Usage:** "Beta channel crashes page the on-call before stable users ever notice."
**Related:** update channel, staged rollout, opt-in
**Plain:** A release stream with upcoming versions, offered to users who agree to try them early and help find problems.
**Simple:** You tick "try new features early" in an app and get next month's version now, bugs and all.

### nightly channel
**Meaning:** A channel receiving automated builds from the main branch on a schedule.
**Usage:** "Nightly channel is where packaging bugs surface first."
**Related:** update channel, CI build, canary
**Plain:** A release stream that gets a fresh, automatically built version from the latest code on a regular schedule, usually every day.
**Simple:** Each night a bakery's machine makes a loaf from whatever recipe is on the board, and keen tasters get it at breakfast.

### canary release
**Meaning:** A release to a tiny, closely monitored slice of users before wider rollout.
**Usage:** "The canary flagged a startup crash within the hour."
**Related:** staged rollout, update channel, percentage rollout
**Plain:** A new version given first to a very small group of users who are watched closely. Problems show up there before everyone else gets it.
**Simple:** A cook lets three guests taste the new soup first. If anyone frowns, the rest of the room never gets served it.

### staged rollout (phased rollout)
**Meaning:** Gradually increasing the proportion of users offered an update over hours or days.
**Usage:** "Stage the rollout 1, 10, 50, then 100 percent over three days."
**Related:** canary release, percentage rollout, halt criteria
**Plain:** An update is offered to a growing share of users over hours or days, rather than to everyone at once.
**Simple:** A new menu goes to one table, then a few, then half the room, then every table by Friday.

### percentage rollout
**Meaning:** Exposing an update to a computed percentage of eligible clients by deterministic bucketing.
**Usage:** "Percentage rollout uses a stable hash so a client stays in or out."
**Related:** staged rollout, bucketing, cohort
**Plain:** An update is offered to a set share of eligible users. A fixed rule decides each user's group, so the same user always lands on the same side.
**Simple:** A new app version goes to about one in ten people. A fixed rule based on your name puts you in or out, always the same.

### cohort (update cohort)
**Meaning:** The user group sharing a rollout decision, stable across checks for fairness and measurement.
**Usage:** "Keep the cohort assignment sticky or metrics become noise."
**Related:** percentage rollout, bucketing, A/B
**Plain:** A group of users who all share the same rollout decision. Membership stays the same across checks, so results are fair and can be measured.
**Simple:** Class 2B tries the new lunch menu all week. The same kids stay in 2B, so the teachers can compare fairly.

### forced update (mandatory update)
**Meaning:** An update with no deferral option, eventually blocking use of the old version.
**Usage:** "A forced update after the deadline is kinder than a silent breakage."
**Related:** optional update, minimum version, kill switch
**Plain:** An update the user cannot postpone. After a while, the old version stops working until the update is installed.
**Simple:** A game says: "Update required." Tap later all you like; after the deadline, the old version won't start.

### optional update
**Meaning:** An update the user may defer indefinitely without losing functionality.
**Usage:** "Optional updates still need a visible prompt; silent ones get missed."
**Related:** forced update, nagging, deferral
**Plain:** An update the user can put off forever without losing any features of the current version.
**Simple:** Your notes app offers a new version. You tap "Not now" for months, and everything still works fine.

### minimum supported version
**Meaning:** The oldest client version still allowed to run or connect, enforced server-side.
**Usage:** "Bump the minimum supported version to retire the broken protocol."
**Related:** forced update, deprecation, API versioning
**Plain:** The oldest version of an app that is still allowed to run or connect. The server checks and turns away anything older.
**Simple:** An online game refuses anyone still on version 1. Players with version 2 or newer can join.

### silent update
**Meaning:** An update downloaded and applied without interrupting the user, often on next launch.
**Usage:** "Silent updates respect the user's restart schedule."
**Related:** background download, deferred restart, prompts
**Plain:** An update that downloads and installs without interrupting the user, often taking effect the next time the app opens.
**Simple:** You close your music app at night. Next morning it opens with new features, and you never saw a prompt.

### background download
**Meaning:** Fetching updates in the background while the app or user continues other work.
**Usage:** "Background download completes long before the user clicks restart."
**Related:** silent update, throttling, resume
**Plain:** Downloading an update quietly while the user keeps working in the app or doing other things.
**Simple:** While you type an essay, the editor quietly fetches its new version. You only notice when it asks to restart.

### deferred restart
**Meaning:** Postponing the apply/restart step until the user or system chooses a safe moment.
**Usage:** "Deferred restart avoids killing unsaved document edits."
**Related:** silent update, restart prompt, snooze
**Plain:** Waiting to install an update and restart the app until the user or the computer picks a safe moment.
**Simple:** The update is ready, but you're mid-letter. The app waits until you've saved and closed it.

### update prompt
**Meaning:** User-facing UI announcing an available update with restart-now or later choices.
**Usage:** "The update prompt must survive the window being closed."
**Related:** nagging, deferral, toast notification
**Plain:** A message in the app saying an update is available, with a choice to restart now or later.
**Simple:** A small box pops up: "New version ready. Restart now or later?"

### snooze / deferral
**Meaning:** User postponement of an update prompt for a bounded period.
**Usage:** "Snooze for a week max, then remind again with more urgency."
**Related:** update prompt, optional update, forced update
**Plain:** The user postpones an update reminder for a limited time, after which the reminder comes back.
**Simple:** You tap "Remind me tomorrow" on an update message. Tomorrow, it pops up again.

### signing update packages
**Meaning:** Cryptographically signing update artifacts and manifests so clients reject tampered downloads.
**Usage:** "Signing update packages is non-negotiable; TLS alone is not enough."
**Related:** code signing, Ed25519, signature verification
**Plain:** Update files and their lists are sealed with a digital signature, so an app can refuse a download that someone changed along the way.
**Simple:** A parcel arrives with the maker's wax seal. If the seal is broken or fake, you send it back unopened.

### Ed25519 signature (update signing)
**Meaning:** Compact EdDSA signatures used by Sparkle/velopack-style updaters to authenticate releases.
**Usage:** "Sparkle checks the Ed25519 signature embedded in the appcast."
**Related:** signing update packages, appcast, key management
**Plain:** A short kind of digital signature used by some app updaters to prove a release really came from the publisher.
**Simple:** Each new version carries the maker's small stamp. The app checks the stamp before trusting the download.

### signature verification (updater)
**Meaning:** Client-side validation that an update's signature matches a trusted embedded public key.
**Usage:** "Signature verification failed, so the updater discarded the download."
**Related:** Ed25519 signature, trusted key, hash check
**Plain:** The app checks that an update's signature matches the publisher's public key (a code built into the app). If it doesn't match, the update is rejected.
**Simple:** The app holds a picture of the maker's stamp. A download whose stamp doesn't match the picture gets thrown away.

### hash verification
**Meaning:** Comparing a downloaded artifact's checksum against the manifest's expected value.
**Usage:** "Hash verification catches truncated downloads before anything installs."
**Related:** SHA-256, signature verification, integrity
**Plain:** After downloading a file, the app computes its fingerprint and compares it with the expected one in the release list. A mismatch means the file is damaged or wrong.
**Simple:** A parcel's label lists a code. You work out the code from what arrived, it doesn't match, so you know something is wrong.

### SHA-256 checksum
**Meaning:** The standard 256-bit hash recorded in manifests for integrity checking.
**Usage:** "Publish the SHA-256 checksum in the manifest next to the signature."
**Related:** hash verification, integrity, manifest
**Plain:** A standard way to turn a file into a fixed-length fingerprint. Release lists record it so anyone can check a file arrived unchanged.
**Simple:** Like a long code printed on a parcel: change one thing inside and the code you work out no longer matches.

### rollback strategy (updates)
**Meaning:** The plan for reverting to the previous version when an update breaks users.
**Usage:** "Our rollback strategy is a server-side halt plus a hotfix build."
**Related:** rollback, halt rollout, downgrade
**Plain:** The plan for getting users back onto the previous version when an update causes problems.
**Simple:** Before the new menu launches, the café decides how to switch back to the old one if customers hate it.

### rollback (update rollback)
**Meaning:** Reverting an installed update to the prior known-good version, usually by reinstalling it.
**Usage:** "Rollback reinstalled the previous package and restored its data format."
**Related:** downgrade, atomic swap, A/B slots
**Plain:** Undoing an installed update by going back to the last version that worked, usually by reinstalling that version.
**Simple:** The new version keeps crashing, so you reinstall last week's version and everything works again.

### A/B slots (seamless update)
**Meaning:** Two partition/application slots where an update writes the inactive one, then flips a pointer.
**Usage:** "A/B slots make rollback a pointer flip, not a migration."
**Related:** atomic swap, rollback strategy
**Plain:** The app keeps two copies of itself in separate slots. An update is written into the unused slot, then a single switch points the app at the new one.
**Simple:** You have two drawers. Pack the new outfit in the empty one, then just open that drawer tomorrow instead.

### atomic swap (updater)
**Meaning:** Replacing the old application directory with the new one in a single rename operation.
**Usage:** "Atomic swap means users never see a half-written app folder."
**Related:** A/B slots, rename, transactional install
**Plain:** The updater replaces the old app folder with the new one in one single rename step, so there is never a half-replaced app.
**Simple:** Swap the old sign for the new one in one move, so nobody ever sees half a sign.

### two-phase update
**Meaning:** Download and verify now; apply at restart, separating network risk from install risk.
**Usage:** "Two-phase update lets QA verify on disk before anyone restarts."
**Related:** deferred restart, background download, verification
**Plain:** An update in two steps: download and check it now, then install it at the next restart. Network problems and install problems are kept apart.
**Simple:** You buy groceries and check them in the shop, then cook them later at home.

### install-on-quit
**Meaning:** Applying a downloaded update as the app exits, so restart shows the new version.
**Usage:** "Install-on-quit is the classic Electron updater pattern."
**Related:** quit-and-install, deferred restart, electron-updater
**Plain:** A downloaded update is installed while the app closes, so the next time it opens, it is the new version.
**Simple:** You close your photo editor for the night. When you open it again, the new version is already there.

### quit-and-install
**Meaning:** Relaunching the app into the newly installed version from an explicit user action.
**Usage:** "Quit-and-install lost unsaved state until we added session restore."
**Related:** install-on-quit, restart prompt, session restore
**Plain:** The user clicks a button and the app closes, installs the downloaded update, and opens again in the new version.
**Simple:** You tap "Restart and update." The app closes, blinks, and reopens with the new look.

### update server
**Meaning:** The service answering update checks with manifests tailored by platform, channel, and version.
**Usage:** "The update server must stay dumber than a static file bucket if possible."
**Related:** appcast, CDN, release manifest
**Plain:** The service that answers apps asking for updates. It replies with a release list matched to each app's system, release stream and current version.
**Simple:** Like a librarian who checks your card and says which new edition is right for you.

### update endpoint / feed URL
**Meaning:** The configured URL a client polls for its channel's release manifest.
**Usage:** "Point the feed URL at the signed manifest, not a directory listing."
**Related:** appcast, release manifest, channel
**Plain:** The web address an app is set up to check regularly for its release stream's list of available versions.
**Simple:** Your app keeps one web address in its settings, and that is the only place it looks for news.

### CDN distribution (updates)
**Meaning:** Serving update artifacts through a content delivery network for speed and resilience.
**Usage:** "CDN distribution absorbed the launch-day download spike."
**Related:** update server, caching, range requests
**Plain:** Update files are served from a network of servers spread around the world, so downloads are faster and keep working if one server struggles.
**Simple:** A new game comes out and everyone downloads it from a nearby copy, not all from one faraway building.

### range requests (resumable download)
**Meaning:** HTTP byte-range requests resuming partial downloads without restarting from zero.
**Usage:** "Range requests resumed the update after the train tunnel."
**Related:** differential download, resumable, background download
**Plain:** A web request for just part of a file, by its position. An interrupted download can carry on instead of starting over.
**Simple:** Your train goes into a tunnel halfway through a download. Afterwards it asks for only the missing second half.

### resumable download
**Meaning:** A download that continues from the last verified byte after interruption.
**Usage:** "Resumable download matters more than raw speed on hotel Wi-Fi."
**Related:** range requests, checkpoint, partial file
**Plain:** A download that, after being interrupted, picks up from the last part already received and checked, instead of starting again.
**Simple:** Hotel Wi-Fi drops halfway through a download. When it returns, the download continues from halfway, not from the start.

### partial download handling
**Meaning:** Detecting, verifying, and either resuming or discarding incomplete update artifacts.
**Usage:** "Partial download handling deleted the corrupt chunk before retrying."
**Related:** resumable download, hash verification, retry logic
**Plain:** The updater notices unfinished downloads, checks them, and then either continues them or throws them away and starts again.
**Simple:** You find a half-filled jug. If the water looks clean, you top it up; if it's dirty, you pour it out.

### delta chain fallback
**Meaning:** Updater behavior abandoning a broken delta chain in favor of a full package.
**Usage:** "Delta chain fallback saved users who had skipped three releases."
**Related:** patch chain, full update, delta update
**Plain:** When a chain of difference packages breaks, the updater gives up on it and downloads the complete package instead.
**Simple:** One page of corrections is missing, so instead of patching your old book, the shop sends the whole new edition.

### update while running (hot update)
**Meaning:** Applying update components (plugins, content) without restarting the host application.
**Usage:** "Hot update the plugin; the editor itself still needs a restart."
**Related:** plugin reload, dynamic loading, restart
**Plain:** Installing some parts of an update, such as add-ons or content, without restarting the main app.
**Simple:** Your game downloads a new costume pack and it appears in the shop straight away, no restart needed.

### staged file replacement
**Meaning:** Writing new files beside the old ones and swapping them in at a safe boundary.
**Usage:** "Staged file replacement avoids touching files the OS has locked."
**Related:** atomic swap, locked file, restart-to-apply
**Plain:** New files are written next to the old ones, then swapped in at a safe moment, such as when the app is closed.
**Simple:** You lay the new curtains on the bed, then hang them once the guests have left the room.

### locked file (Windows update problem)
**Meaning:** A running executable or DLL the OS will not let an installer overwrite in place.
**Usage:** "The locked file forced schedule-delete-on-reboot for the old helper."
**Related:** process termination, rename on reboot, staged replacement
**Plain:** On Windows, a program or one of its parts that is currently running cannot be overwritten, so an installer cannot replace it in place.
**Simple:** You can't swap the tyre on a moving car. The new one has to wait until the car stops.

### PendingFileRenameOperations
**Meaning:** The Windows registry queue of files to rename or delete at next reboot after an update.
**Usage:** "PendingFileRenameOperations grew because the helper never restarted."
**Related:** locked file, reboot, MoveFileEx
**Plain:** A list Windows keeps of files to rename or delete the next time the computer starts, used when files were in use during an update.
**Simple:** A sticky note on the door: "When everyone's out, move this box and throw that one away."

### MoveFileEx (delayed rename)
**Meaning:** The Win32 API scheduling file moves/deletes at reboot for files locked by running code.
**Usage:** "MoveFileEx with MOVEFILE_DELAY_UNTIL_REBOOT queued the stale DLL."
**Related:** PendingFileRenameOperations, locked file
**Plain:** A Windows function a program can call to schedule moving or deleting a file at the next restart, when the file is in use now.
**Simple:** The old lamp is switched on, so you leave a note: "Replace this lamp next time the lights go out."

### downgrade (update downgrade)
**Meaning:** Intentionally installing an older version over a newer one, often for rollback.
**Usage:** "Downgrade support needs data-schema backward compatibility."
**Related:** rollback, downgrade protection, migration
**Plain:** Deliberately installing an older version of an app over a newer one, often to undo a bad update.
**Simple:** The new version deleted your favourite button, so you go back and install last month's version.

### data migration on update
**Meaning:** Transforming user data from the old schema to the new one during upgrade.
**Usage:** "Data migration on update must be idempotent and reversible."
**Related:** schema version, backward compatibility, rollback
**Plain:** During an upgrade, the app converts the user's saved data from the old layout to the new one.
**Simple:** A new address book has separate first and last names, so it splits each old full name in two.

### schema version (app data)
**Meaning:** A version number stamped on stored data so upgrades and downgrades know how to migrate it.
**Usage:** "Bump the schema version only when the on-disk format changes."
**Related:** data migration on update, backward compatibility
**Plain:** A version number saved with the app's data, telling newer or older versions how the data is laid out and how to convert it.
**Simple:** A recipe card says "format 2." A newer cookbook knows how to read format 2 and rewrite it as format 3.

### backward compatibility (updates)
**Meaning:** New code reading old data and old plugins: or explicitly refusing with a clear error.
**Usage:** "Backward compatibility broke when we renamed the settings keys."
**Related:** schema version, data migration, downgrade
**Plain:** Newer versions can still read old data and old add-ons, or else clearly refuse with an understandable error.
**Simple:** A new console still plays your old game cartridges, or tells you plainly, "This old cartridge won't work."

### update telemetry
**Meaning:** Reporting check, download, apply success/failure, and version data back to the vendor.
**Usage:** "Update telemetry showed the macOS ARM64 delta failing worldwide."
**Related:** staged rollout, halt criteria, metrics
**Plain:** Reports sent from the app back to its maker about update checks, downloads, whether installs worked or failed, and which version is running.
**Simple:** Every phone reports back "update installed" or "update failed." The makers notice many failures on one kind of phone.

### halt rollout (kill switch)
**Meaning:** Immediately stopping further clients from receiving a bad release.
**Usage:** "Flip the kill switch in the manifest and the rollout halts in minutes."
**Related:** staged rollout, rollback strategy, release manifest
**Plain:** Instantly stopping a bad release from reaching any more users.
**Simple:** A cook finds a bad batch of soup and shouts "Stop serving it!" Bowls already out stay out; no new ones go.

### release promotion
**Meaning:** Moving a build between channels (nightly to beta to stable) after validation.
**Usage:** "Release promotion copies the identical signed artifact between channels."
**Related:** update channel, stable channel, beta channel
**Plain:** Moving a build from one release stream to the next, such as nightly to beta to stable, after it has been checked.
**Simple:** A new cake recipe passes the staff tasting, then the regulars' tasting, then goes on the main menu.

### soak time
**Meaning:** A waiting period observing a release in the wild before promoting or widening it.
**Usage:** "Twenty-four hours of soak time caught the weekend-only crash."
**Related:** canary release, staged rollout, promotion
**Plain:** A waiting period after a release where it is watched in real use before it goes to more users.
**Simple:** A new bridge opens to bikes for a week. Only once nothing creaks do cars get to use it.

### enterprise update control
**Meaning:** Administrator policies deferring, blocking, or sourcing updates from an internal mirror.
**Usage:** "Enterprise update control pointed clients at the company mirror."
**Related:** policy, MSI, internal repository
**Plain:** Company administrators set rules to delay or block app updates, or to make computers fetch updates from the company's own copy.
**Simple:** The school's tech staff decide when classroom laptops get new versions and have them download from the school server.

### internal mirror (update mirror)
**Meaning:** A company-hosted copy of update feeds/artifacts for controlled, cached distribution.
**Usage:** "The internal mirror shields the WAN from launch-day spikes."
**Related:** enterprise update control, CDN distribution
**Plain:** A company keeps its own copy of update lists and files, so its computers download from inside the company in a controlled way.
**Simple:** An office keeps its own shelf of app installers, so staff grab them there instead of all downloading from outside.

### update signing key management
**Meaning:** Protecting publisher private keys (HSMs, offline ceremonies, rotation plans) for update signing.
**Usage:** "Update signing key management failed an audit; rotation is now rehearsed."
**Related:** Ed25519 signature, code signing, key rotation
**Plain:** Protecting the secret keys a publisher uses to sign updates, using locked hardware, offline signing sessions, and plans for replacing them.
**Simple:** The company seal lives in a locked safe, is only used with witnesses present, and there's a plan if it's ever lost.

### key rotation (updater)
**Meaning:** Replacing a trusted signing key while clients still verify old and new signatures during transition.
**Usage:** "Key rotation ships the new public key inside a signed update first."
**Related:** update signing key management, trusted key rollover
**Plain:** Switching to a new signing key while apps, for a transition period, still accept signatures made with the old key and the new one.
**Simple:** A club gets a new stamp. For a while, the door staff accept both the old stamp and the new one.

### trusted key rollover
**Meaning:** The bootstrap process teaching installed clients to trust a successor signing key.
**Usage:** "Trusted key rollover must complete before the old key is retired."
**Related:** key rotation, signature verification
**Plain:** The process of teaching already-installed apps to trust a new signing key, usually by delivering it inside an update signed with the old key.
**Simple:** The old manager signs a letter saying "trust my replacement from now on," and staff accept the new manager's signature.

### differential privacy of updates
**Meaning:** Ensuring update checks leak minimal identifying information to servers beyond routing needs.
**Usage:** "Differential privacy of updates means no per-user tokens in feed URLs."
**Related:** telemetry, privacy, update check
**Plain:** Making sure an app's update checks reveal as little as possible about the user to the server, sharing only what is needed to answer.
**Simple:** Your app asks "any update for version 5 on Mac?" without mentioning your name or anything else about you.

### release (new version)
**Meaning:** A specific tested build of a desktop app published to users, with a version number, signed installers for each platform and release notes. Once installed it stays on people's machines, so a mistake is fixed by shipping another version.
**Usage:** "Don't tag the release until the Windows and Mac installers are both signed and tested."
**Related:** semantic versioning (app version number), changelog (release notes), code signing
**Plain:** A finished new version of a program that people can download and install.
**Simple:** A printed edition of a magazine: once copies are in people's homes, corrections go in the next issue.

### hotfix (emergency update)
**Meaning:** A small release shipped quickly to repair one urgent problem, such as a crash on startup or a security hole. It skips unrelated changes. Users only benefit once their copy updates, so the updater itself must still work.
**Usage:** "Ship a hotfix today, and keep the new sidebar out of it."
**Related:** release (new version), background updater service, update failed error
**Plain:** A quick update that fixes one serious problem without waiting for the next big version.
**Simple:** Patching a leaking roof tile tonight instead of waiting for the planned renovation in spring.

### changelog (release notes)
**Meaning:** A readable list of what changed in each version, such as new features, fixes and removals. Desktop updaters often show it before or after installing, and it helps users and support staff find which version introduced or fixed something.
**Usage:** "Write the changelog for users, not commit messages like 'refactor window manager'."
**Related:** release (new version), semantic versioning (app version number), update prompt
**Plain:** A short list telling you what is new or repaired in this version of a program.
**Simple:** The note on a café menu saying which dishes are new and which are gone.

### GitHub Releases (update hosting)
**Meaning:** A GitHub feature for publishing tagged versions with downloadable files. Many desktop projects put installers and update metadata there, and updaters such as electron-updater can read it. Putting an access token in the app to reach private releases would expose it.
**Usage:** "The updater finds nothing because the release is still a draft on GitHub."
**Related:** electron-updater, release (new version), Tauri updater plugin
**Plain:** A place on the GitHub website where developers can offer their program's installer for download.
**Simple:** A public pickup shelf: the newest package is put there, and each installed copy checks whether a newer one has arrived.

### update failed error
**Meaning:** An updater could not download, verify or install a new version. Usual causes are a lost connection, a blocked download, a signature or checksum mismatch, missing write access, low disk space or files still in use. Logs should record which step failed.
**Usage:** "Half the 'update failed' reports are signature mismatches after we changed certificates."
**Related:** background updater service, corporate proxy (firewall blocking updates), file in use error (sharing violation)
**Plain:** The program tried to install its newer version and something stopped it.
**Simple:** A parcel delivery can fail because the road is closed, the seal is broken or nobody can open the door.

### version fragmentation (old versions in use)
**Meaning:** Many different versions of a desktop app staying in use at once because people postpone updates, cannot install them or have updates turned off. Servers, file formats and support staff must cope with old clients, or set and communicate a minimum supported version.
**Usage:** "We can't remove the old API yet, a fifth of installs are two major versions behind."
**Related:** data migration on update, release (new version), background updater service
**Plain:** Not everyone updates, so many old and new copies of the same program are in use at the same time.
**Simple:** Households own the same appliance from different years, and the repair person has to know all the models.

### background updater service
**Meaning:** A privileged helper, such as a Windows service or scheduled task, that installs app updates without asking the user for admin rights each time. Because it runs with high privileges, it must verify signatures strictly and accept instructions only from trusted sources.
**Usage:** "The updater service applies the patch overnight, so standard users never see a password prompt."
**Related:** update failed error, code signing, privilege escalation
**Plain:** A small helper program that keeps the main program up to date quietly, without bothering you.
**Simple:** A building caretaker with their own key changes the light bulbs, but should only accept bulbs from the approved supplier.

### corporate proxy (firewall blocking updates)
**Meaning:** Company networks often route web traffic through a proxy that requires authentication, inspects HTTPS or blocks some downloads. A desktop app should use the system proxy and certificate settings, and report clearly when an update server cannot be reached.
**Usage:** "Updates work at home but fail at the customer's office, their proxy blocks the installer download."
**Related:** update failed error, net module (Electron), TLS certificate
**Plain:** A company's internet gatekeeper can stop a program from downloading its updates.
**Simple:** A mailroom that checks every parcel: some are held back, and the sender needs to follow its rules.
