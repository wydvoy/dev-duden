# Auto-Update

### auto-updater
**Meaning:** Client logic that periodically checks for, downloads, verifies, and applies application updates.
**Usage:** "The auto-updater runs at launch and every six hours thereafter."
**Related:** update check, delta update, staged rollout

### update check
**Meaning:** A periodic request asking a server whether a newer signed release exists for this client.
**Usage:** "The update check respects metered connections and user deferrals."
**Related:** auto-updater, appcast, release manifest

### appcast (Sparkle / WinSparkle)
**Meaning:** An RSS-style XML feed describing available updates, versions, URLs, and signatures.
**Usage:** "Publish the new build to the appcast with its Ed25519 signature."
**Related:** Sparkle, release manifest, feed

### release manifest
**Meaning:** A signed structured document listing versions, artifacts, hashes, channels, and rollout rules.
**Usage:** "The release manifest is the single source the updater trusts."
**Related:** appcast, signed update, channels

### Squirrel
**Meaning:** An auto-update and installation framework for Windows/macOS apps historically used with Electron.
**Usage:** "Squirrel handles install and delta updates from the RELEASES file."
**Related:** Squirrel.Windows, Velopack, delta update

### Squirrel.Windows
**Meaning:** The Windows implementation of Squirrel using NuGet-style packages and shortcuts management.
**Usage:** "Squirrel.Windows installs per-user and creates Start menu shortcuts itself."
**Related:** Squirrel, per-user install, RELEASES file

### Velopack
**Meaning:** The maintained successor to Squirrel.Windows applying delta-aware, per-user installations.
**Usage:** "Velopack replaced Squirrel and still speaks the same RELEASES format."
**Related:** Squirrel, delta update, per-user install

### Sparkle
**Meaning:** macOS's long-lived update framework driven by appcasts with signature verification.
**Usage:** "Sparkle verifies the EdDSA signature before mounting the new DMG."
**Related:** appcast, EdDSA, notarization

### WinSparkle
**Meaning:** A Windows port of Sparkle's appcast-based update-checking concept.
**Usage:** "WinSparkle polls the appcast and prompts in native UI."
**Related:** Sparkle, appcast, Windows

### electron-updater
**Meaning:** The updater library for Electron apps using generic, GitHub, or S3 providers with YAML manifests.
**Usage:** "electron-updater reads latest.yml from the release bucket."
**Related:** Electron, provider, YAML manifest

### latest.yml / channel manifest
**Meaning:** electron-updater's per-channel YAML describing version, files, hashes, and release date.
**Usage:** "latest.yml must list the blockmap or deltas silently fall back to full."
**Related:** electron-updater, blockmap, differential download

### blockmap
**Meaning:** A map of content-defined blocks and hashes enabling differential download of only changed parts.
**Usage:** "Send the blockmap with each release so clients fetch only changed blocks."
**Related:** differential download, delta update, latest.yml

### differential download
**Meaning:** Fetching only changed byte ranges/blocks between installed and target versions.
**Usage:** "Differential download cut our update traffic by seventy percent."
**Related:** blockmap, delta update, range request

### delta update
**Meaning:** An update payload containing only the difference from the previous version, applied client-side.
**Usage:** "Delta updates are useless if the client skipped a version."
**Related:** patch chain, differential download, full update

### binary patch (bsdiff)
**Meaning:** A compact diff between two binaries applied by a patching tool to reconstruct the new file.
**Usage:** "bsdiff patching works on uncompressed binaries, not packaged installers."
**Related:** delta update, patch chain, compression

### patch chain
**Meaning:** A sequence of successive deltas letting a client upgrade across several skipped versions.
**Usage:** "Keep the patch chain short or fall back to a full package."
**Related:** delta update, binary patch, full update

### full update (full package)
**Meaning:** A complete installer or package downloaded regardless of the installed version.
**Usage:** "Fall back to a full update whenever delta application fails verification."
**Related:** delta update, differential download, rollback

### update channel
**Meaning:** A named release stream (stable, beta, nightly) with its own version lineage and audience.
**Usage:** "Nightly channel users get builds minutes after CI goes green."
**Related:** stable channel, beta channel, staged rollout

### stable channel
**Meaning:** The default channel carrying vetted releases to all users.
**Usage:** "Promote the beta build to the stable channel after soak time."
**Related:** update channel, beta channel, promotion

### beta channel
**Meaning:** A pre-release channel for testing upcoming versions with willing users.
**Usage:** "Beta channel crashes page the on-call before stable users ever notice."
**Related:** update channel, staged rollout, opt-in

### nightly channel
**Meaning:** A channel receiving automated builds from the main branch on a schedule.
**Usage:** "Nightly channel is where packaging bugs surface first."
**Related:** update channel, CI build, canary

### canary release
**Meaning:** A release to a tiny, closely monitored slice of users before wider rollout.
**Usage:** "The canary flagged a startup crash within the hour."
**Related:** staged rollout, update channel, percentage rollout

### staged rollout (phased rollout)
**Meaning:** Gradually increasing the proportion of users offered an update over hours or days.
**Usage:** "Stage the rollout 1, 10, 50, then 100 percent over three days."
**Related:** canary release, percentage rollout, halt criteria

### percentage rollout
**Meaning:** Exposing an update to a computed percentage of eligible clients by deterministic bucketing.
**Usage:** "Percentage rollout uses a stable hash so a client stays in or out."
**Related:** staged rollout, bucketing, cohort

### cohort (update cohort)
**Meaning:** The user group sharing a rollout decision, stable across checks for fairness and measurement.
**Usage:** "Keep the cohort assignment sticky or metrics become noise."
**Related:** percentage rollout, bucketing, A/B

### forced update (mandatory update)
**Meaning:** An update with no deferral option, eventually blocking use of the old version.
**Usage:** "A forced update after the deadline is kinder than a silent breakage."
**Related:** optional update, minimum version, kill switch

### optional update
**Meaning:** An update the user may defer indefinitely without losing functionality.
**Usage:** "Optional updates still need a visible prompt; silent ones get missed."
**Related:** forced update, nagging, deferral

### minimum supported version
**Meaning:** The oldest client version still allowed to run or connect, enforced server-side.
**Usage:** "Bump the minimum supported version to retire the broken protocol."
**Related:** forced update, deprecation, API versioning

### silent update
**Meaning:** An update downloaded and applied without interrupting the user, often on next launch.
**Usage:** "Silent updates respect the user's restart schedule."
**Related:** background download, deferred restart, prompts

### background download
**Meaning:** Fetching updates in the background while the app or user continues other work.
**Usage:** "Background download completes long before the user clicks restart."
**Related:** silent update, throttling, resume

### deferred restart
**Meaning:** Postponing the apply/restart step until the user or system chooses a safe moment.
**Usage:** "Deferred restart avoids killing unsaved document edits."
**Related:** silent update, restart prompt, snooze

### update prompt
**Meaning:** User-facing UI announcing an available update with restart-now or later choices.
**Usage:** "The update prompt must survive the window being closed."
**Related:** nagging, deferral, toast notification

### snooze / deferral
**Meaning:** User postponement of an update prompt for a bounded period.
**Usage:** "Snooze for a week max, then remind again with more urgency."
**Related:** update prompt, optional update, forced update

### signing update packages
**Meaning:** Cryptographically signing update artifacts and manifests so clients reject tampered downloads.
**Usage:** "Signing update packages is non-negotiable; TLS alone is not enough."
**Related:** code signing, Ed25519, signature verification

### Ed25519 signature (update signing)
**Meaning:** Compact EdDSA signatures used by Sparkle/velopack-style updaters to authenticate releases.
**Usage:** "Sparkle checks the Ed25519 signature embedded in the appcast."
**Related:** signing update packages, appcast, key management

### signature verification (updater)
**Meaning:** Client-side validation that an update's signature matches a trusted embedded public key.
**Usage:** "Signature verification failed, so the updater discarded the download."
**Related:** Ed25519 signature, trusted key, hash check

### hash verification
**Meaning:** Comparing a downloaded artifact's checksum against the manifest's expected value.
**Usage:** "Hash verification catches truncated downloads before anything installs."
**Related:** SHA-256, signature verification, integrity

### SHA-256 checksum
**Meaning:** The standard 256-bit hash recorded in manifests for integrity checking.
**Usage:** "Publish the SHA-256 checksum in the manifest next to the signature."
**Related:** hash verification, integrity, manifest

### rollback strategy (updates)
**Meaning:** The plan for reverting to the previous version when an update breaks users.
**Usage:** "Our rollback strategy is a server-side halt plus a hotfix build."
**Related:** rollback, halt rollout, downgrade

### rollback (update rollback)
**Meaning:** Reverting an installed update to the prior known-good version, usually by reinstalling it.
**Usage:** "Rollback reinstalled the previous package and restored its data format."
**Related:** downgrade, atomic swap, A/B slots

### A/B slots (seamless update)
**Meaning:** Two partition/application slots where an update writes the inactive one, then flips a pointer.
**Usage:** "A/B slots make rollback a pointer flip, not a migration."
**Related:** atomic swap, rollback strategy

### atomic swap (updater)
**Meaning:** Replacing the old application directory with the new one in a single rename operation.
**Usage:** "Atomic swap means users never see a half-written app folder."
**Related:** A/B slots, rename, transactional install

### two-phase update
**Meaning:** Download and verify now; apply at restart, separating network risk from install risk.
**Usage:** "Two-phase update lets QA verify on disk before anyone restarts."
**Related:** deferred restart, background download, verification

### install-on-quit
**Meaning:** Applying a downloaded update as the app exits, so restart shows the new version.
**Usage:** "Install-on-quit is the classic Electron updater pattern."
**Related:** quit-and-install, deferred restart, electron-updater

### quit-and-install
**Meaning:** Relaunching the app into the newly installed version from an explicit user action.
**Usage:** "Quit-and-install lost unsaved state until we added session restore."
**Related:** install-on-quit, restart prompt, session restore

### update server
**Meaning:** The service answering update checks with manifests tailored by platform, channel, and version.
**Usage:** "The update server must stay dumber than a static file bucket if possible."
**Related:** appcast, CDN, release manifest

### update endpoint / feed URL
**Meaning:** The configured URL a client polls for its channel's release manifest.
**Usage:** "Point the feed URL at the signed manifest, not a directory listing."
**Related:** appcast, release manifest, channel

### CDN distribution (updates)
**Meaning:** Serving update artifacts through a content delivery network for speed and resilience.
**Usage:** "CDN distribution absorbed the launch-day download spike."
**Related:** update server, caching, range requests

### range requests (resumable download)
**Meaning:** HTTP byte-range requests resuming partial downloads without restarting from zero.
**Usage:** "Range requests resumed the update after the train tunnel."
**Related:** differential download, resumable, background download

### resumable download
**Meaning:** A download that continues from the last verified byte after interruption.
**Usage:** "Resumable download matters more than raw speed on hotel Wi-Fi."
**Related:** range requests, checkpoint, partial file

### partial download handling
**Meaning:** Detecting, verifying, and either resuming or discarding incomplete update artifacts.
**Usage:** "Partial download handling deleted the corrupt chunk before retrying."
**Related:** resumable download, hash verification, retry logic

### delta chain fallback
**Meaning:** Updater behavior abandoning a broken delta chain in favor of a full package.
**Usage:** "Delta chain fallback saved users who had skipped three releases."
**Related:** patch chain, full update, delta update

### update while running (hot update)
**Meaning:** Applying update components (plugins, content) without restarting the host application.
**Usage:** "Hot update the plugin; the editor itself still needs a restart."
**Related:** plugin reload, dynamic loading, restart

### staged file replacement
**Meaning:** Writing new files beside the old ones and swapping them in at a safe boundary.
**Usage:** "Staged file replacement avoids touching files the OS has locked."
**Related:** atomic swap, locked file, restart-to-apply

### locked file (Windows update problem)
**Meaning:** A running executable or DLL the OS will not let an installer overwrite in place.
**Usage:** "The locked file forced schedule-delete-on-reboot for the old helper."
**Related:** process termination, rename on reboot, staged replacement

### PendingFileRenameOperations
**Meaning:** The Windows registry queue of files to rename or delete at next reboot after an update.
**Usage:** "PendingFileRenameOperations grew because the helper never restarted."
**Related:** locked file, reboot, MoveFileEx

### MoveFileEx (delayed rename)
**Meaning:** The Win32 API scheduling file moves/deletes at reboot for files locked by running code.
**Usage:** "MoveFileEx with MOVEFILE_DELAY_UNTIL_REBOOT queued the stale DLL."
**Related:** PendingFileRenameOperations, locked file

### downgrade (update downgrade)
**Meaning:** Intentionally installing an older version over a newer one, often for rollback.
**Usage:** "Downgrade support needs data-schema backward compatibility."
**Related:** rollback, downgrade protection, migration

### data migration on update
**Meaning:** Transforming user data from the old schema to the new one during upgrade.
**Usage:** "Data migration on update must be idempotent and reversible."
**Related:** schema version, backward compatibility, rollback

### schema version (app data)
**Meaning:** A version number stamped on stored data so upgrades and downgrades know how to migrate it.
**Usage:** "Bump the schema version only when the on-disk format changes."
**Related:** data migration on update, backward compatibility

### backward compatibility (updates)
**Meaning:** New code reading old data and old plugins: or explicitly refusing with a clear error.
**Usage:** "Backward compatibility broke when we renamed the settings keys."
**Related:** schema version, data migration, downgrade

### update telemetry
**Meaning:** Reporting check, download, apply success/failure, and version data back to the vendor.
**Usage:** "Update telemetry showed the macOS ARM64 delta failing worldwide."
**Related:** staged rollout, halt criteria, metrics

### halt rollout (kill switch)
**Meaning:** Immediately stopping further clients from receiving a bad release.
**Usage:** "Flip the kill switch in the manifest and the rollout halts in minutes."
**Related:** staged rollout, rollback strategy, release manifest

### release promotion
**Meaning:** Moving a build between channels (nightly to beta to stable) after validation.
**Usage:** "Release promotion copies the identical signed artifact between channels."
**Related:** update channel, stable channel, beta channel

### soak time
**Meaning:** A waiting period observing a release in the wild before promoting or widening it.
**Usage:** "Twenty-four hours of soak time caught the weekend-only crash."
**Related:** canary release, staged rollout, promotion

### enterprise update control
**Meaning:** Administrator policies deferring, blocking, or sourcing updates from an internal mirror.
**Usage:** "Enterprise update control pointed clients at the company mirror."
**Related:** policy, MSI, internal repository

### internal mirror (update mirror)
**Meaning:** A company-hosted copy of update feeds/artifacts for controlled, cached distribution.
**Usage:** "The internal mirror shields the WAN from launch-day spikes."
**Related:** enterprise update control, CDN distribution

### update signing key management
**Meaning:** Protecting publisher private keys (HSMs, offline ceremonies, rotation plans) for update signing.
**Usage:** "Update signing key management failed an audit; rotation is now rehearsed."
**Related:** Ed25519 signature, code signing, key rotation

### key rotation (updater)
**Meaning:** Replacing a trusted signing key while clients still verify old and new signatures during transition.
**Usage:** "Key rotation ships the new public key inside a signed update first."
**Related:** update signing key management, trusted key rollover

### trusted key rollover
**Meaning:** The bootstrap process teaching installed clients to trust a successor signing key.
**Usage:** "Trusted key rollover must complete before the old key is retired."
**Related:** key rotation, signature verification

### differential privacy of updates
**Meaning:** Ensuring update checks leak minimal identifying information to servers beyond routing needs.
**Usage:** "Differential privacy of updates means no per-user tokens in feed URLs."
**Related:** telemetry, privacy, update check
