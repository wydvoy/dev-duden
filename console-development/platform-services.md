# Platform Services

### platform services (online services, platform features)
**Meaning:** Console-provided network and account features such as accounts, friends, matchmaking, achievements, cloud saves and messaging. Services are accessed through SDK calls, not raw sockets to a desktop-style backend.
**Usage:** "The platform services handle sign-in; we only cache the entitlement result."
**Related:** account system, matchmaking, achievements, cloud saves

### account system (platform account)
**Meaning:** The platform's identity layer issuing user accounts, tokens and profiles that titles consume for sign-in, entitlements and social features. Console accounts are distinct from in-game accounts.
**Usage:** "Map the platform account ID to our profile on first sign-in, never before."
**Related:** platform services, entitlement, account linking, profile

### sign-in (authentication, platform sign-in)
**Meaning:** Authenticating the active console user to platform services through the SDK, often without the game ever seeing credentials. Sign-in can be implicit through the console profile.
**Usage:** "Do not prompt for credentials; sign-in flows through the console profile."
**Related:** account system, session token, entitlement, offline mode

### session token (service session)
**Meaning:** A time-limited token representing an authenticated session with platform services, renewable without user action. Tokens can expire during suspend or long sessions.
**Usage:** "Refresh the session token after resume; it expired while we were suspended."
**Related:** sign-in, account system, suspend/resume, entitlement

### session expiry (token expiry)
**Meaning:** The event where a platform session token lapses, requiring silent or user-visible renewal. Titles must handle expiry gracefully mid-gameplay.
**Usage:** "Session expiry during a match forced a silent re-authentication, not a disconnect."
**Related:** session token, sign-in, suspend/resume, network errors

### cross-progression (cross-platform saves)
**Meaning:** Syncing game progress across platforms through a publisher account or platform cloud saves. Cross-progression must survive platform switches and offline play. Linking is optional, revocable and must not gate core gameplay.
**Usage:** "Cross-progression needs a merge policy for conflicting saves from two consoles."
**Related:** cloud saves, account linking, save sync, platform services

### account linking (cross-platform linking)
**Meaning:** Binding a console account to a publisher account so progress and entitlements sync across platforms. Linking is optional, revocable and must not gate core gameplay.
**Usage:** "Offer account linking in settings, but never require it for single-player."
**Related:** account system, cross-progression, entitlement, profile

### profile (platform profile)
**Meaning:** The platform-side representation of a user, including display name, avatar, ID and settings consumed by titles. Profiles differ from in-game profiles and can change mid-session.
**Usage:** "Read the platform profile for the display name; do not cache it forever."
**Related:** account system, user profiles, privacy, platform services

### player identity (platform identity)
**Meaning:** The stable platform identifier for a user across sessions and titles, distinct from display names. Identity is used for friends, matchmaking and entitlement.
**Usage:** "Key all persistence on platform identity, not the user-chosen display name."
**Related:** account system, profile, matchmaking, entitlement

### friends list (friend graph)
**Meaning:** The platform-maintained social graph a title can query to show friends, invite them or display presence. Friends data is privacy-controlled and can change at runtime.
**Usage:** "Query the friends list lazily; do not block the title screen on it."
**Related:** platform services, presence, invitations, privacy

### presence (online status)
**Meaning:** The platform-tracked availability state of a user, such as online, busy or offline, surfaced to titles. Presence changes must not stall gameplay threads.
**Usage:** "Update presence asynchronously; the friends overlay must not block frame rendering."
**Related:** friends list, platform services, matchmaking, privacy

### invitations (game invitations)
**Meaning:** Platform-delivered invites to join a game or session, handled through SDK calls and deep links. Invitations can arrive while suspended or in the background.
**Usage:** "Handle invitations at the lifecycle boundary, not mid-match, or suspend loses them."
**Related:** matchmaking, deep link, platform services, suspend/resume

### party (voice party, group chat)
**Meaning:** Platform-managed voice and chat groups a title can join, leaving game code out of voice transport unless it wants it. Party integration is optional but often expected.
**Usage:** "Join the platform party for voice instead of building our own voice stack."
**Related:** voice chat, platform services, matchmaking, social features

### voice chat (platform voice)
**Meaning:** Platform-provided voice communication between users, either in-party or in-game through platform APIs. Voice must respect privacy, mute and suspend rules.
**Usage:** "Voice chat ducks game audio automatically, but we must still duck on suspend."
**Related:** party, audio ducking, platform services, privacy

### matchmaking (online matchmaking)
**Meaning:** Platform or publisher matchmaking services pairing players into sessions, accessed through SDK calls or publisher servers. Console matchmaking differs from PC server browsers.
**Usage:** "Matchmaking runs through the platform service, not our PC server list."
**Related:** platform services, sessions, networking, online services

### session (online session, game session)
**Meaning:** A shared play instance coordinating multiple players, hosted on platform or publisher infrastructure. Sessions must handle joins, leaves and host migration.
**Usage:** "Session membership changes must update the lobby without a full reload."
**Related:** matchmaking, networking, platform services, lobby

### lobby (pre-game session)
**Meaning:** The pre-match gathering place where players join, ready up and configure before a session starts. Lobbies are platform- or publisher-managed and suspend-sensitive.
**Usage:** "The lobby must survive suspend; players expect to resume where they were."
**Related:** session, matchmaking, platform services, suspend/resume

### leaderboards (online rankings)
**Meaning:** Platform or publisher-hosted ranking services storing and displaying player scores. Leaderboards are optional features with their own APIs and quotas.
**Usage:** "Submit the score to the platform leaderboard, not our own PC scoreboard."
**Related:** platform services, achievements, networking, persistence

### achievements (platform achievements)
**Meaning:** Platform-tracked milestones awarded by a title, synced to the user's profile and displayed across the console. Achievements require correct triggering and offline queueing.
**Usage:** "Trigger achievements through the platform API; do not fake them with debug flags."
**Related:** trophies, platform services, offline queue, certification

### trophies (trophy system)
**Meaning:** A platform's achievement-like award system with bronze, silver, gold and platinum tiers, synced to the user profile. Trophies must work offline and sync later.
**Usage:** "Trophies queue offline and sync when the platform services reconnect."
**Related:** achievements, platform services, offline queue, persistence

### trophy sync (award synchronisation)
**Meaning:** The process pushing locally earned awards to the platform and pulling remote state, often after reconnect. Sync conflicts and offline queues are common sources of bugs.
**Usage:** "Trophy sync failed offline, so queue the award locally and retry on reconnect."
**Related:** trophies, achievements, offline queue, platform services

### offline queue (queued service calls)
**Meaning:** A local store of service operations, such as achievements or stats, deferred until connectivity returns. Offline queues must be bounded and survive termination.
**Usage:** "The offline queue capped at a thousand entries or the title storage fills."
**Related:** trophies, achievements, platform services, storage quota

### cloud saves (save sync, online save storage)
**Meaning:** Platform-hosted storage synchronising save data across consoles for a user, with quota and conflict rules. Cloud saves are a certification and user expectation area.
**Usage:** "Cloud saves must merge gracefully when two consoles wrote different progress."
**Related:** save data, save sync, account system, platform services

### save sync (save synchronisation)
**Meaning:** Reconciling local saves with platform cloud storage, handling conflicts, merges and offline writes. Sync failures must not corrupt local saves.
**Usage:** "Save sync retried on reconnect instead of failing the session outright."
**Related:** cloud saves, save data, platform services, offline mode

### save conflict (conflicting saves)
**Meaning:** Divergent save states between local and cloud copies, requiring merge or user-choice policies. Conflicts are common after offline play or account switching.
**Usage:** "The save conflict prompted the user instead of silently overwriting progress."
**Related:** cloud saves, save sync, save data, platform services

### cloud storage quota (save storage limit)
**Meaning:** The platform-defined space limit for a title's cloud save data, often small per user. Quota exhaustion must degrade gracefully, not fail saves.
**Usage:** "The cloud storage quota was exceeded, so we evicted old snapshots."
**Related:** cloud saves, save data, storage quota, platform services

### snapshots (save snapshots)
**Meaning:** Timestamped save states kept for rollback and conflict resolution in save sync. Snapshots are bounded by quota and managed by the title or platform.
**Usage:** "Keep three snapshots so a corrupted save can roll back one version."
**Related:** cloud saves, save sync, save conflict, storage quota

### user settings (platform preferences)
**Meaning:** Console-level user preferences such as language, accessibility and privacy that titles must read and respect. Settings can change while a title runs or is suspended.
**Usage:** "Re-read user settings on resume; the user changed language in the dashboard."
**Related:** platform services, localisation, accessibility, suspend/resume

### privacy settings (data preferences)
**Meaning:** User-controlled platform settings governing data sharing, online visibility and personalised content. Games must honour privacy settings and not assume consent.
**Usage:** "Privacy settings disabled the leaderboard, so the game hid the ranking UI."
**Related:** privacy, platform services, parental controls, user settings

### parental controls (family settings)
**Meaning:** Platform features letting guardians restrict content ratings, play time and purchases for child accounts. Titles must respect these limits and communicate them.
**Usage:** "Parental controls hid the unrated mode, so the game filtered it from the menu."
**Related:** age rating, platform services, privacy, account system

### age verification (age gate)
**Meaning:** Platform mechanisms verifying a user's age for mature content access, driven by account or regional rules. Age gates affect store listings and in-title flows.
**Usage:** "The age verification gate blocked the mature content until confirmed."
**Related:** age rating, parental controls, platform services, privacy

### content filters (content restrictions)
**Meaning:** Platform or publisher filters limiting visible content by rating, language or user preference. Filters are applied by the title honouring platform signals.
**Usage:** "Content filters removed the explicit language option when the setting was on."
**Related:** age rating, parental controls, localisation, platform services

### messaging (platform messaging)
**Meaning:** Platform-provided text messaging between users, either through system UI or title integration. Messaging is optional and privacy-controlled.
**Usage:** "Use platform messaging for invites instead of building our own inbox."
**Related:** platform services, invitations, friends list, privacy

### social feed (activity feed)
**Meaning:** Platform-aggregated activity from a user's games and friends, optionally surfaced in titles. Feeds are platform-managed and not a game obligation.
**Usage:** "The social feed pulled our screenshot automatically; we did not integrate it."
**Related:** platform services, friends list, privacy, screenshots

### screenshots (capture and share)
**Meaning:** Platform capture of game imagery with sharing to social features or external services. Screenshot integration is optional but expected by users.
**Usage:** "Screenshots capture through the platform, so do not overlay debug text on them."
**Related:** platform services, video capture, privacy, store metadata

### video capture (gameplay recording)
**Meaning:** Platform recording of gameplay for sharing or storage, subject to platform rules and storage. Video capture interacts with performance and storage budgets.
**Usage:** "Video capture uses platform storage, so keep our replay files separate."
**Related:** screenshots, platform services, storage quota, performance

### cross-platform play (cross-play)
**Meaning:** Matching and playing with users on other platforms, coordinated by publisher or platform services. Cross-play must respect platform account and privacy rules.
**Usage:** "Cross-play requires account linking on both sides, not just a server flag."
**Related:** matchmaking, account linking, platform services, sessions

### online infrastructure (network backend)
**Meaning:** The platform or publisher servers backing matchmaking, leaderboards, saves and social features. Console games cannot assume PC-style self-hosted infrastructure.
**Usage:** "The online infrastructure handles matchmaking; we only call the SDK entry points."
**Related:** matchmaking, platform services, networking, sessions

### network services (platform networking)
**Meaning:** Platform-provided networking primitives such as NAT traversal, session hosting and relay, reducing the need for custom networking. Console networking differs from PC sockets.
**Usage:** "Use platform networking for NAT traversal instead of opening ports manually."
**Related:** networking, matchmaking, sessions, platform services

### NAT traversal (hole punching)
**Meaning:** Techniques letting consoles behind home routers connect directly for peer play, often provided by platform services. Console NAT is more constrained than PC.
**Usage:** "NAT traversal through the platform service avoided manual port forwarding."
**Related:** networking, matchmaking, platform services, sessions

### relay (server relay)
**Meaning:** A server forwarding traffic when direct connections fail, used by platform networking for peer sessions. Relays have bandwidth and latency limits.
**Usage:** "The relay kept the match alive when direct peer connection failed."
**Related:** NAT traversal, networking, sessions, platform services

### latency (network latency)
**Meaning:** The delay in network communication, measured and managed differently on consoles than PC. Console latency budgets affect matchmaking and session design.
**Usage:** "Latency spiked on the relay, so we fell back to server-hosted sessions."
**Related:** networking, matchmaking, sessions, platform services

### bandwidth (network bandwidth)
**Meaning:** The throughput available to console online services, often shared with downloads and updates. Bandwidth affects streaming, voice and session size.
**Usage:** "The bandwidth budget forced us to reduce the session tick rate."
**Related:** networking, hardware budgets, matchmaking, platform services

### online presence integration (status display)
**Meaning:** Showing and updating the user's platform presence and activity within a title. Presence integration is optional but improves social feel.
**Usage:** "Update presence on match start, not every frame, or the API rate-limits us."
**Related:** presence, friends list, platform services, matchmaking

### rate limiting (service rate limits)
**Meaning:** Platform limits on how often titles can call service APIs, such as presence or stats. Rate limits require batching and caching in title code.
**Usage:** "We hit the rate limit on presence, so the game batches updates every thirty seconds."
**Related:** platform services, networking, caching, API design

### caching (service caching)
**Meaning:** Storing platform service results locally to reduce calls and tolerate offline, such as entitlements or profiles. Caches must have expiry and refresh policies.
**Usage:** "Cache the entitlement result for the session, but refresh on account switch."
**Related:** platform services, entitlement, offline mode, networking

### offline mode (local play without services)
**Meaning:** A title's ability to function without platform connectivity, degrading gracefully for online features. Offline mode is a certification and user expectation.
**Usage:** "Offline mode still saves locally and queues achievements until reconnect."
**Related:** platform services, offline queue, cloud saves, network errors

### degraded mode (partial service availability)
**Meaning:** Running with reduced features when platform services are partially unavailable, such as no friends but working saves. Degraded modes must be designed, not accidental.
**Usage:** "Degraded mode hid the friends panel but kept single-player fully playable."
**Related:** offline mode, platform services, network errors, user interface

### service status (service health)
**Meaning:** Platform information about the availability of accounts, store or online services, queryable by titles. Titles must handle service status changes gracefully.
**Usage:** "The service status check told us accounts were down, so we started offline."
**Related:** platform services, network errors, offline mode, degraded mode

### service outage (platform downtime)
**Meaning:** Periods when platform services are unavailable, requiring titles to degrade gracefully rather than fail. Outages are expected and must be tested.
**Usage:** "The service outage lasted an hour; the game stayed playable offline throughout."
**Related:** offline mode, degraded mode, network errors, platform services

### maintenance window (scheduled downtime)
**Meaning:** Planned platform service unavailability announced in advance, which titles and stores must tolerate. Maintenance windows affect downloads, purchases and entitlement checks.
**Usage:** "The maintenance window blocked store purchases, so the game queued the request."
**Related:** platform services, network errors, offline mode, store packaging

### account switching (profile change)
**Meaning:** Changing the signed-in console user while a title runs, invalidating user-bound state such as saves, entitlements and achievements. Titles must rebind or revalidate on switch.
**Usage:** "Account switching cleared the cached entitlements and revalidated the new profile."
**Related:** user profiles, entitlement, saves, suspend/resume

### guest play (temporary account)
**Meaning:** Playing under a limited or temporary profile without full account registration, with restricted persistence and services. Guest play must not corrupt entitled saves.
**Usage:** "Guest play kept progress in a separate slot, not the primary user's save."
**Related:** user profiles, saves, account system, platform services

### family account (child account)
**Meaning:** A platform account type for minors, subject to parental controls and restrictions. Titles must respect family-account limits and communicate them.
**Usage:** "The family account could not buy DLC, so the store prompt explained why."
**Related:** parental controls, account system, entitlement, platform services

### subscription (platform subscription)
**Meaning:** A recurring platform membership granting services or content access, checked through entitlements. Subscriptions can expire mid-session and must degrade gracefully.
**Usage:** "The subscription expired mid-session, so the game switched to free-mode content."
**Related:** entitlement, platform services, account system, store packaging

### entitlement cache (cached entitlements)
**Meaning:** Locally stored entitlement results to avoid repeated service calls and support offline play. Caches must be bounded, expire and handle revocation.
**Usage:** "The entitlement cache served the offline launch after the service outage."
**Related:** entitlement, platform services, offline mode, caching

### entitlement revocation (losing access)
**Meaning:** The event where an entitlement is removed, such as a refund or subscription lapse, requiring titles to relock content. Revocation must be handled mid-session.
**Usage:** "Entitlement revocation locked the DLC content and showed a clear message."
**Related:** entitlement, refunds, platform services, store packaging

### platform identity federation (linked identities)
**Meaning:** Mapping platform accounts to publisher accounts across platforms for cross-progression and cross-play. Federation is optional and revocable.
**Usage:** "Identity federation linked the console account to the publisher profile for cross-play."
**Related:** account linking, cross-platform play, account system, entitlement

### service SDK (platform service API)
**Meaning:** The SDK surface exposing platform services to titles, including accounts, matchmaking, achievements and cloud saves. Service SDK calls are asynchronous and entitlement-gated.
**Usage:** "The service SDK handles sign-in; we only read the result and cache it."
**Related:** platform services, account system, matchmaking, achievements

### async service calls (non-blocking service API)
**Meaning:** Platform service APIs designed to complete asynchronously through callbacks, handles or events. Titles must not block frames on service calls.
**Usage:** "Every async service call returns a handle we poll on the service thread."
**Related:** platform services, callbacks, threading, network errors

### service callbacks (service event callbacks)
**Meaning:** Platform-invoked functions notifying titles of service events such as sign-in changes, invitations or session state. Callbacks have strict threading and timing rules.
**Usage:** "The service callback fired on the service thread, so we marshalled to main."
**Related:** platform services, callbacks, threading, lifecycle

### service errors (platform service failures)
**Meaning:** Structured failures from platform service calls, distinct from network errors and requiring specific handling. Service errors can be retryable or fatal.
**Usage:** "The service error was retryable, so the game backed off instead of failing."
**Related:** platform services, error codes, network errors, retry policy

### retry policy (service retry)
**Meaning:** The title's strategy for retrying failed platform service calls, including backoff and limits. Retries must not hammer rate-limited APIs.
**Usage:** "The retry policy used exponential backoff to respect the service rate limit."
**Related:** platform services, service errors, rate limiting, networking

### timeout (service timeout)
**Meaning:** The maximum time a title waits for a platform service operation before treating it as failed. Timeouts prevent hangs on unresponsive services.
**Usage:** "The service timeout was five seconds, then we fell back to offline mode."
**Related:** platform services, async service calls, network errors, retry policy

### service monitoring (service health checks)
**Meaning:** Title-side observation of platform service responsiveness and errors, logging failures for support. Monitoring helps distinguish title bugs from service outages.
**Usage:** "Service monitoring showed the platform API was slow, not our code."
**Related:** platform services, service errors, diagnostics, network errors

### diagnostics (service diagnostics)
**Meaning:** Logging and reporting of platform service interactions for debugging and support, within privacy rules. Diagnostics must not leak personal data.
**Usage:** "Diagnostics logged the service call IDs so support could trace the failure."
**Related:** platform services, privacy, diagnostics, networking

### privacy compliance (data handling)
**Meaning:** Platform and legal rules governing personal data collection, storage and sharing by titles. Privacy compliance affects services, analytics and user-generated content.
**Usage:** "Privacy compliance required consent before any analytics or personalised content."
**Related:** privacy, platform services, parental controls, legal

### data minimisation (limited data collection)
**Meaning:** The principle of collecting only the personal data a title needs, driven by platform and legal rules. Data minimisation simplifies privacy compliance.
**Usage:** "We applied data minimisation and dropped the optional telemetry fields."
**Related:** privacy, platform services, privacy compliance, analytics

### consent (user consent)
**Meaning:** Explicit or implicit user permission required before collecting personal data or enabling social features. Consent flows must be clear and revocable.
**Usage:** "The consent dialog appeared before the first analytics event, as required."
**Related:** privacy, platform services, privacy compliance, parental controls

### user-generated content (UGC moderation)
**Meaning:** Platform and publisher obligations for hosting, filtering and reporting player-created content. UGC rules affect certification and privacy.
**Usage:** "UGC moderation required a report-and-block path before submission."
**Related:** privacy, platform services, certification, moderation

### moderation (content moderation)
**Meaning:** Tools and processes for reviewing and acting on user-generated content and communication. Moderation is a platform expectation for UGC titles.
**Usage:** "Moderation tools flagged the offending name before it reached other players."
**Related:** user-generated content, privacy, platform services, certification

### reporting (content reporting)
**Meaning:** Platform or publisher mechanisms letting users report problematic content or behaviour. Reporting is often required for UGC certification.
**Usage:** "The reporting button filed a ticket with the moderation queue automatically."
**Related:** user-generated content, moderation, platform services, privacy

### blocking (user blocking)
**Meaning:** Platform or publisher features letting users stop seeing another user's content or communication. Blocking must be respected by matchmaking and messaging.
**Usage:** "Blocking excluded the user from future matchmaking lobbies automatically."
**Related:** friends list, messaging, platform services, privacy

### notifications (platform notifications)
**Meaning:** Platform-delivered alerts to users about game events, invites or updates, subject to platform rules. Notifications require user permission and privacy care.
**Usage:** "The notification asked permission before sending match reminders."
**Related:** platform services, invitations, privacy, user settings

### push notifications (remote notifications)
**Meaning:** Server-initiated notifications delivered to the console, used for events and invites. Push notifications are platform-managed and optional.
**Usage:** "The push notification woke the console and launched the game with context."
**Related:** notifications, deep link, platform services, invitations

### deep linking (service deep links)
**Meaning:** Launching a title with context from platform services, store links or notifications, carrying parameters. Deep links affect launch and entitlement state.
**Usage:** "The deep link carried the lobby ID, so the game joined directly."
**Related:** launch, notifications, platform services, store packaging

### cross-save (cross-device saves)
**Meaning:** Synchronising saves across consoles and possibly other platforms through platform cloud or publisher accounts. Cross-save must handle conflicts and offline play.
**Usage:** "Cross-save merged the laptop and console progress without a conflict prompt."
**Related:** cloud saves, cross-progression, save sync, account linking

### save migration (save version migration)
**Meaning:** Converting saves between game versions or platforms so progress survives updates. Migration failures are a common certification and support issue.
**Usage:** "The save migration handled the v1 to v2 schema change transparently."
**Related:** save data, patching, cloud saves, platform services

### persistence (persistent data)
**Meaning:** Data a title stores locally or through platform services across sessions, including saves, settings and caches. Persistence must survive termination and updates.
**Usage:** "Persist the settings under the title's storage root, not the package."
**Related:** save data, title storage, cloud saves, platform services

### configuration (runtime configuration)
**Meaning:** Runtime settings and flags a title reads from platform services or local storage, such as difficulty or language. Configuration must respect user settings and defaults.
**Usage:** "Read the configuration from user settings before falling back to defaults."
**Related:** user settings, platform services, localisation, persistence

### telemetry (service telemetry)
**Meaning:** Title-collected operational data about service usage and errors, subject to privacy rules. Telemetry helps distinguish title bugs from platform issues.
**Usage:** "Telemetry showed the service timeout rate spiked during the outage."
**Related:** platform services, privacy, diagnostics, network errors

### analytics (player analytics)
**Meaning:** Title-collected data about player behaviour and progression, used for design and support under privacy rules. Analytics must honour consent and data minimisation.
**Usage:** "Analytics tracked session length without storing personal identifiers."
**Related:** telemetry, privacy, platform services, persistence

### localisation services (language services)
**Meaning:** Platform-provided localisation support such as language detection, font fallback and text rendering for multiple languages. Localisation services reduce per-title work.
**Usage:** "The localisation services detected the system language at first launch."
**Related:** localisation, user settings, platform services, certification

### accessibility services (platform accessibility)
**Meaning:** Platform features supporting accessibility such as subtitles, remapping, text size and audio cues. Games must respect and integrate accessibility settings.
**Usage:** "Accessibility services provided the remapping framework instead of our own."
**Related:** user settings, certification, platform services, input

### input services (platform input)
**Meaning:** Platform-provided input handling such as controller support, remapping and input events, distinct from raw device polling. Input services handle focus and disconnection.
**Usage:** "Use platform input services for pad disconnects instead of polling devices directly."
**Related:** input, certification, platform services, user settings

### controller support (platform controller)
**Meaning:** Platform standards for controller connectivity, disconnection and profile binding that titles must honour. Controller support is a certification area.
**Usage:** "Controller support through the platform service handled hot-plug automatically."
**Related:** input, certification, platform services, suspend/resume

### friends integration (social graph integration)
**Meaning:** Title-side use of the platform friends graph to show friends, invite them or display presence. Friends integration is optional but expected.
**Usage:** "The friends integration invited a friend directly into the lobby via the platform."
**Related:** friends list, invitations, presence, platform services

### social features (platform social)
**Meaning:** The collection of platform social capabilities including friends, messaging, parties, feeds and sharing. Social features are integrated through SDK calls, not custom backends.
**Usage:** "The social features cover parties and feeds; we only surface our own activity."
**Related:** friends list, party, messaging, platform services

### platform integration (services integration)
**Meaning:** The overall work of connecting a title to platform services through the SDK, handling lifecycle, errors and privacy. Integration is incremental and testable per service.
**Usage:** "Platform integration started with sign-in and ended with cloud saves and achievements."
**Related:** platform services, account system, matchmaking, achievements

### service versioning (service API versioning)
**Meaning:** Platform versioning of service APIs and their compatibility guarantees across SDK and firmware versions. Service versioning affects long-term title maintenance.
**Usage:** "The service versioning guaranteed the old API would still work for two years."
**Related:** platform SDK, API versioning, platform services, firmware

### backwards compatibility (service compatibility)
**Meaning:** Platform guarantees that older titles continue working with updated services and firmware. Backwards compatibility reduces maintenance but is not absolute.
**Usage:** "The backwards compatibility promise let the launch title run on the new console."
**Related:** platform services, firmware, store packaging, entitlement

### forward compatibility (future-proofing)
**Meaning:** Designing titles and services to tolerate future platform changes without breakage. Forward compatibility is planned, not guaranteed.
**Usage:** "Forward compatibility meant our service calls still worked after the SDK update."
**Related:** platform services, API versioning, firmware, platform SDK
