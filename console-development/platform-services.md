# Platform Services

### platform services (online services, platform features)
**Meaning:** Console-provided network and account features such as accounts, friends, matchmaking, achievements, cloud saves and messaging. Services are accessed through SDK calls, not raw sockets to a desktop-style backend.
**Usage:** "The platform services handle sign-in; we only cache the entitlement result."
**Related:** account system, matchmaking, achievements, cloud saves
**Plain:** Online and account features provided by the console, such as accounts, friends, matchmaking, achievements, cloud saves and messages. Games use them by asking the console maker's kit, not by talking to their own servers directly.
**Simple:** Your game shows your friends list and unlocks a trophy, all handled by the console's own system rather than the game's makers.

### account system (platform account)
**Meaning:** The platform's identity layer issuing user accounts, tokens and profiles that titles consume for sign-in, entitlements and social features. Console accounts are distinct from in-game accounts.
**Usage:** "Map the platform account ID to our profile on first sign-in, never before."
**Related:** platform services, entitlement, account linking, profile
**Plain:** The console's system for identifying people, giving out accounts, sign-in passes and profiles that games use for sign-in, purchases and social features. It is separate from any account inside a game.
**Simple:** You turn on the console as "Sam," and every game knows you're Sam without asking you to make a new account.

### sign-in (authentication, platform sign-in)
**Meaning:** Authenticating the active console user to platform services through the SDK, often without the game ever seeing credentials. Sign-in can be implicit through the console profile.
**Usage:** "Do not prompt for credentials; sign-in flows through the console profile."
**Related:** account system, session token, entitlement, offline mode
**Plain:** Proving to the console's online services who the current player is, through the console maker's kit. The game often never sees passwords, and sign-in can happen automatically through the console's user profile.
**Simple:** You pick your profile when the console starts, and the game connects online without ever asking for your password.

### session token (service session)
**Meaning:** A time-limited token representing an authenticated session with platform services, renewable without user action. Tokens can expire during suspend or long sessions.
**Usage:** "Refresh the session token after resume; it expired while we were suspended."
**Related:** sign-in, account system, suspend/resume, entitlement
**Plain:** A temporary pass showing a player is signed in to the console's online services. It can be renewed without asking the player, but may run out during sleep mode or long play sessions.
**Simple:** Like a wristband at a theme park that staff quietly swap for a new one before the old one stops working.

### session expiry (token expiry)
**Meaning:** The event where a platform session token lapses, requiring silent or user-visible renewal. Titles must handle expiry gracefully mid-gameplay.
**Usage:** "Session expiry during a match forced a silent re-authentication, not a disconnect."
**Related:** session token, sign-in, suspend/resume, network errors
**Plain:** The moment a temporary sign-in pass for the console's online services runs out and must be renewed, either quietly or by asking the player. Games must handle this calmly, even mid-game.
**Simple:** Halfway through a match, your sign-in pass runs out. The game quietly gets a new one, and you keep playing.

### cross-progression (cross-platform saves)
**Meaning:** Syncing game progress across platforms through a publisher account or platform cloud saves. Cross-progression must survive platform switches and offline play. Linking is optional, revocable and must not gate core gameplay.
**Usage:** "Cross-progression needs a merge policy for conflicting saves from two consoles."
**Related:** cloud saves, account linking, save sync, platform services
**Plain:** Keeping a player's game progress in step across different consoles and PCs, through a game-company account or the console's online saves. It must keep working when players switch devices or play offline.
**Simple:** You reach level 10 on your console, then pick up your phone version later and start at level 10.

### account linking (cross-platform linking)
**Meaning:** Binding a console account to a publisher account so progress and entitlements sync across platforms. Linking is optional, revocable and must not gate core gameplay.
**Usage:** "Offer account linking in settings, but never require it for single-player."
**Related:** account system, cross-progression, entitlement, profile
**Plain:** Connecting a console account to an account with the game's publisher so progress and purchases carry across devices. Players choose whether to link, can undo it, and can still play the main game without it.
**Simple:** In settings, you can link your console account to the game company's account, but story mode works fine either way.

### profile (platform profile)
**Meaning:** The platform-side representation of a user, including display name, avatar, ID and settings consumed by titles. Profiles differ from in-game profiles and can change mid-session.
**Usage:** "Read the platform profile for the display name; do not cache it forever."
**Related:** account system, user profiles, privacy, platform services
**Plain:** The console's record of a player, including display name, picture, ID number and settings that games read. It is separate from any profile inside a game and can change while a game is running.
**Simple:** You change your display name in the console settings mid-game, and the game's scoreboard shows the new name.

### player identity (platform identity)
**Meaning:** The stable platform identifier for a user across sessions and titles, distinct from display names. Identity is used for friends, matchmaking and entitlement.
**Usage:** "Key all persistence on platform identity, not the user-chosen display name."
**Related:** account system, profile, matchmaking, entitlement
**Plain:** The permanent ID number the console gives a player, which stays the same across sessions and games, unlike display names. It is used for friends, matchmaking and tracking what the player owns.
**Simple:** You rename yourself from "Dragon" to "Wizard," but your saved games and friends still find you, because your hidden ID didn't change.

### friends list (friend graph)
**Meaning:** The platform-maintained social graph a title can query to show friends, invite them or display presence. Friends data is privacy-controlled and can change at runtime.
**Usage:** "Query the friends list lazily; do not block the title screen on it."
**Related:** platform services, presence, invitations, privacy
**Plain:** The console's own list of who is friends with whom, which a game can look up to show friends, invite them or show if they're online. It follows privacy settings and can change while the game runs.
**Simple:** Your game shows your console friends and lets you invite one, but someone who hides their activity stays hidden.

### presence (online status)
**Meaning:** The platform-tracked availability state of a user, such as online, busy or offline, surfaced to titles. Presence changes must not stall gameplay threads.
**Usage:** "Update presence asynchronously; the friends overlay must not block frame rendering."
**Related:** friends list, platform services, matchmaking, privacy
**Plain:** The console's record of whether a player is online, busy or offline, which games can show. Updating it must not freeze the game while it waits.
**Simple:** Your friend starts a game, and next to their name on your screen, "Offline" switches to "Online."

### invitations (game invitations)
**Meaning:** Platform-delivered invites to join a game or session, handled through SDK calls and deep links. Invitations can arrive while suspended or in the background.
**Usage:** "Handle invitations at the lifecycle boundary, not mid-match, or suspend loses them."
**Related:** matchmaking, deep link, platform services, suspend/resume
**Plain:** Invites from the console to join a friend's game. The game must catch them even when it was paused or in the background as the invite arrived.
**Simple:** A friend's invite arrives while the game is paused. When you resume, it opens their match instead of losing the invite.

### party (voice party, group chat)
**Meaning:** Platform-managed voice and chat groups a title can join, leaving game code out of voice transport unless it wants it. Party integration is optional but often expected.
**Usage:** "Join the platform party for voice instead of building our own voice stack."
**Related:** voice chat, platform services, matchmaking, social features
**Plain:** A voice and chat group managed by the console itself. Games can join it, so they don't have to build their own voice system unless they want to.
**Simple:** Friends chat through the console while switching between games, and the talk keeps going without any game handling it.

### voice chat (platform voice)
**Meaning:** Platform-provided voice communication between users, either in-party or in-game through platform APIs. Voice must respect privacy, mute and suspend rules.
**Usage:** "Voice chat ducks game audio automatically, but we must still duck on suspend."
**Related:** party, audio ducking, platform services, privacy
**Plain:** Voice talk between players provided by the console, either in a party or inside the game. It must respect privacy settings, muting, and what happens when the game is paused.
**Simple:** You mute a noisy player and stop hearing them, even after pausing and going back into the match.

### matchmaking (online matchmaking)
**Meaning:** Platform or publisher matchmaking services pairing players into sessions, accessed through SDK calls or publisher servers. Console matchmaking differs from PC server browsers.
**Usage:** "Matchmaking runs through the platform service, not our PC server list."
**Related:** platform services, sessions, networking, online services
**Plain:** A service that groups players into matches, run by the console maker or game publisher. Games reach it through provided tools, unlike PC games that often list servers to browse.
**Simple:** You press Find Match and the game puts you with other players, instead of you picking from a long list.

### session (online session, game session)
**Meaning:** A shared play instance coordinating multiple players, hosted on platform or publisher infrastructure. Sessions must handle joins, leaves and host migration.
**Usage:** "Session membership changes must update the lobby without a full reload."
**Related:** matchmaking, networking, platform services, lobby
**Plain:** One shared round of play linking several players, hosted on the console maker's or publisher's servers. It must handle players joining, leaving, and hosting moving to someone else.
**Simple:** The player hosting your match quits, and the game hands hosting to someone else so everyone keeps playing.

### lobby (pre-game session)
**Meaning:** The pre-match gathering place where players join, ready up and configure before a session starts. Lobbies are platform- or publisher-managed and suspend-sensitive.
**Usage:** "The lobby must survive suspend; players expect to resume where they were."
**Related:** session, matchmaking, platform services, suspend/resume
**Plain:** The waiting area before a match, where players join, mark themselves ready and choose settings. It must survive the console pausing the game.
**Simple:** Players gather in a waiting room, pick a map and press Ready. When everyone's ready, the match begins.

### leaderboards (online rankings)
**Meaning:** Platform or publisher-hosted ranking services storing and displaying player scores. Leaderboards are optional features with their own APIs and quotas.
**Usage:** "Submit the score to the platform leaderboard, not our own PC scoreboard."
**Related:** platform services, achievements, networking, persistence
**Plain:** A hosted service that stores player scores and shows rankings. Games use it optionally, through its own tools and within usage limits.
**Simple:** After a race, your time posts online and you see you're tenth among all your friends.

### achievements (platform achievements)
**Meaning:** Platform-tracked milestones awarded by a title, synced to the user's profile and displayed across the console. Achievements require correct triggering and offline queueing.
**Usage:** "Trigger achievements through the platform API; do not fake them with debug flags."
**Related:** trophies, platform services, offline queue, certification
**Plain:** Milestones the console tracks when a game awards them, shown on the player's profile. The game must trigger them correctly and hold them until it's back online.
**Simple:** You beat the final boss, a pop-up says Champion unlocked, and it appears on your profile for friends to see.

### trophies (trophy system)
**Meaning:** A platform's achievement-like award system with bronze, silver, gold and platinum tiers, synced to the user profile. Trophies must work offline and sync later.
**Usage:** "Trophies queue offline and sync when the platform services reconnect."
**Related:** achievements, platform services, offline queue, persistence
**Plain:** A console's award system with bronze, silver, gold and platinum levels, shown on the player's profile. Awards earned offline must be stored and sent later.
**Simple:** You earn a gold trophy on a plane with no internet. Once home and online, it shows on your profile.

### trophy sync (award synchronisation)
**Meaning:** The process pushing locally earned awards to the platform and pulling remote state, often after reconnect. Sync conflicts and offline queues are common sources of bugs.
**Usage:** "Trophy sync failed offline, so queue the award locally and retry on reconnect."
**Related:** trophies, achievements, offline queue, platform services
**Plain:** The process that sends awards earned on the console up to the online service and pulls back what's stored there, often after reconnecting. Mismatches and waiting lists cause many bugs.
**Simple:** Your notebook lists badges earned on a trip. Back home, you copy them to the club's board and check theirs.

### offline queue (queued service calls)
**Meaning:** A local store of service operations, such as achievements or stats, deferred until connectivity returns. Offline queues must be bounded and survive termination.
**Usage:** "The offline queue capped at a thousand entries or the title storage fills."
**Related:** trophies, achievements, platform services, storage quota
**Plain:** A local list of online actions, such as awards or stats, held until the connection returns. The list needs a size limit and must survive the game closing.
**Simple:** Letters you write during a storm wait in a box by the door, then all get mailed once the roads reopen.

### cloud saves (save sync, online save storage)
**Meaning:** Platform-hosted storage synchronising save data across consoles for a user, with quota and conflict rules. Cloud saves are a certification and user expectation area.
**Usage:** "Cloud saves must merge gracefully when two consoles wrote different progress."
**Related:** save data, save sync, account system, platform services
**Plain:** Online storage run by the console maker that keeps a player's saved progress matched across consoles, with limits on space and rules for when copies disagree.
**Simple:** You play at home, then sign in on a friend's console, and your progress is waiting where you left off.

### save sync (save synchronisation)
**Meaning:** Reconciling local saves with platform cloud storage, handling conflicts, merges and offline writes. Sync failures must not corrupt local saves.
**Usage:** "Save sync retried on reconnect instead of failing the session outright."
**Related:** cloud saves, save data, platform services, offline mode
**Plain:** Matching the save on the console with the online copy, handling disagreements and saves made offline. A failed match-up must never damage the save on the console.
**Simple:** Your game tries to upload today's progress. The internet drops, so the save stays safe on the console and uploads later.

### save conflict (conflicting saves)
**Meaning:** Divergent save states between local and cloud copies, requiring merge or user-choice policies. Conflicts are common after offline play or account switching.
**Usage:** "The save conflict prompted the user instead of silently overwriting progress."
**Related:** cloud saves, save sync, save data, platform services
**Plain:** The console's save and the online save have gone different ways, so the game must merge them or ask the player which to keep. It often follows offline play or switching accounts.
**Simple:** You played offline on two consoles. Next time, the game asks: keep level 8 from home or level 6 from the cabin?

### cloud storage quota (save storage limit)
**Meaning:** The platform-defined space limit for a title's cloud save data, often small per user. Quota exhaustion must degrade gracefully, not fail saves.
**Usage:** "The cloud storage quota was exceeded, so we evicted old snapshots."
**Related:** cloud saves, save data, storage quota, platform services
**Plain:** The most online space a game may use for each player's saves, set by the console maker and often small. When it's full, the game should cope smoothly instead of failing to save.
**Simple:** Your locker holds only five books. When it's full, you take out the oldest one instead of leaving your new book outside.

### snapshots (save snapshots)
**Meaning:** Timestamped save states kept for rollback and conflict resolution in save sync. Snapshots are bounded by quota and managed by the title or platform.
**Usage:** "Keep three snapshots so a corrupted save can roll back one version."
**Related:** cloud saves, save sync, save conflict, storage quota
**Plain:** Dated copies of saved progress kept so the game can roll back or settle disagreements between copies. How many can be kept is limited by the storage space allowed.
**Simple:** Your save gets scrambled, so the game loads yesterday's copy and you lose only one day's play.

### user settings (platform preferences)
**Meaning:** Console-level user preferences such as language, accessibility and privacy that titles must read and respect. Settings can change while a title runs or is suspended.
**Usage:** "Re-read user settings on resume; the user changed language in the dashboard."
**Related:** platform services, localisation, accessibility, suspend/resume
**Plain:** Console-wide preferences such as language, accessibility and privacy that games must read and follow. They can change while the game is running or paused.
**Simple:** You switch the console to Spanish while the game is paused. When you return, the game's menus are in Spanish.

### privacy settings (data preferences)
**Meaning:** User-controlled platform settings governing data sharing, online visibility and personalised content. Games must honour privacy settings and not assume consent.
**Usage:** "Privacy settings disabled the leaderboard, so the game hid the ranking UI."
**Related:** privacy, platform services, parental controls, user settings
**Plain:** Player-controlled console settings for data sharing, who can see you online, and personalized content. Games must follow them and never assume the player agreed.
**Simple:** You set your profile to private, so the game hides your name from the public score list.

### age verification (age gate)
**Meaning:** Platform mechanisms verifying a user's age for mature content access, driven by account or regional rules. Age gates affect store listings and in-title flows.
**Usage:** "The age verification gate blocked the mature content until confirmed."
**Related:** age rating, parental controls, platform services, privacy
**Plain:** Console checks that confirm a player is old enough before showing mature content, based on account or regional rules. They affect store listings and what appears inside games.
**Simple:** Before a mature-rated game opens, the console asks you to confirm your age. Until you do, the game stays locked.

### content filters (content restrictions)
**Meaning:** Platform or publisher filters limiting visible content by rating, language or user preference. Filters are applied by the title honouring platform signals.
**Usage:** "Content filters removed the explicit language option when the setting was on."
**Related:** age rating, parental controls, localisation, platform services
**Plain:** Settings that hide content based on age rating, language or personal choice. The game applies them by following signals from the console.
**Simple:** With the family filter on, the game bleeps swear words and hides the gory option from the menu.

### messaging (platform messaging)
**Meaning:** Platform-provided text messaging between users, either through system UI or title integration. Messaging is optional and privacy-controlled.
**Usage:** "Use platform messaging for invites instead of building our own inbox."
**Related:** platform services, invitations, friends list, privacy
**Plain:** Text messages between players provided by the console, through its own screens or inside games. Games may use it optionally, and privacy settings control it.
**Simple:** You send a friend a join-me message through the console's inbox instead of a chat box the game built.

### social feed (activity feed)
**Meaning:** Platform-aggregated activity from a user's games and friends, optionally surfaced in titles. Feeds are platform-managed and not a game obligation.
**Usage:** "The social feed pulled our screenshot automatically; we did not integrate it."
**Related:** platform services, friends list, privacy, screenshots
**Plain:** A stream the console builds of what a player and their friends do in games. Games may show it but don't have to; the console manages it.
**Simple:** Your friend's new high score shows up on your console's home screen, like a post in a photo app.

### screenshots (capture and share)
**Meaning:** Platform capture of game imagery with sharing to social features or external services. Screenshot integration is optional but expected by users.
**Usage:** "Screenshots capture through the platform, so do not overlay debug text on them."
**Related:** platform services, video capture, privacy, store metadata
**Plain:** The console captures pictures of the game and lets players share them to social features or other services. Games don't have to support it, but players expect it.
**Simple:** You press the share button during a boss fight and the picture appears on your profile for friends.

### video capture (gameplay recording)
**Meaning:** Platform recording of gameplay for sharing or storage, subject to platform rules and storage. Video capture interacts with performance and storage budgets.
**Usage:** "Video capture uses platform storage, so keep our replay files separate."
**Related:** screenshots, platform services, storage quota, performance
**Plain:** The console records gameplay for sharing or keeping, following its own rules and using its storage. Recording competes with the game for speed and space.
**Simple:** You score an amazing goal, the console records the clip, and you share it with friends.

### cross-platform play (cross-play)
**Meaning:** Matching and playing with users on other platforms, coordinated by publisher or platform services. Cross-play must respect platform account and privacy rules.
**Usage:** "Cross-play requires account linking on both sides, not just a server flag."
**Related:** matchmaking, account linking, platform services, sessions
**Plain:** Players on different consoles or PCs can match and play together, arranged by publisher or console services. It must follow each platform's account and privacy rules.
**Simple:** You on a console and your cousin on a computer race each other in the same match.

### online infrastructure (network backend)
**Meaning:** The platform or publisher servers backing matchmaking, leaderboards, saves and social features. Console games cannot assume PC-style self-hosted infrastructure.
**Usage:** "The online infrastructure handles matchmaking; we only call the SDK entry points."
**Related:** matchmaking, platform services, networking, sessions
**Plain:** The servers run by the console maker or publisher that power matchmaking, rankings, saves and social features. Console games can't simply run their own servers the way PC games sometimes do.
**Simple:** Behind each match, faraway computers pair you with players, hold your scores and keep your saves.

### network services (platform networking)
**Meaning:** Platform-provided networking primitives such as NAT traversal, session hosting and relay, reducing the need for custom networking. Console networking differs from PC sockets.
**Usage:** "Use platform networking for NAT traversal instead of opening ports manually."
**Related:** networking, matchmaking, sessions, platform services
**Plain:** Ready-made networking tools from the console maker, such as helping consoles connect through home routers, hosting sessions and passing traffic along, so games need less custom networking code.
**Simple:** Instead of laying your own phone lines, you use the building's switchboard to call friends in other apartments.

### NAT traversal (hole punching)
**Meaning:** Techniques letting consoles behind home routers connect directly for peer play, often provided by platform services. Console NAT is more constrained than PC.
**Usage:** "NAT traversal through the platform service avoided manual port forwarding."
**Related:** networking, matchmaking, platform services, sessions
**Plain:** Ways to let two consoles behind home routers connect straight to each other, since routers normally block unexpected incoming connections. Console services often provide this.
**Simple:** Two friends in gated buildings each tell a shared doorman, who arranges for both gates to let the other's messages through.

### relay (server relay)
**Meaning:** A server forwarding traffic when direct connections fail, used by platform networking for peer sessions. Relays have bandwidth and latency limits.
**Usage:** "The relay kept the match alive when direct peer connection failed."
**Related:** NAT traversal, networking, sessions, platform services
**Plain:** A server that passes messages between players when they cannot connect directly. It keeps the session going, but it has limits on speed and adds delay.
**Simple:** Two kids can't hear each other across a field, so a friend in the middle repeats every message.

### latency (network latency)
**Meaning:** The delay in network communication, measured and managed differently on consoles than PC. Console latency budgets affect matchmaking and session design.
**Usage:** "Latency spiked on the relay, so we fell back to server-hosted sessions."
**Related:** networking, matchmaking, sessions, platform services
**Plain:** The delay before a message sent over the network arrives. Consoles set limits on acceptable delay, which shape how players are matched and how sessions are designed.
**Simple:** You press jump, and your character jumps a moment later because the message travels far.

### bandwidth (network bandwidth)
**Meaning:** The throughput available to console online services, often shared with downloads and updates. Bandwidth affects streaming, voice and session size.
**Usage:** "The bandwidth budget forced us to reduce the session tick rate."
**Related:** networking, hardware budgets, matchmaking, platform services
**Plain:** How much data a console can send and receive at once, often shared with downloads and updates. It limits streaming, voice and how big a session can be.
**Simple:** A game download is running, so your voice chat gets choppy, like one hose feeding two sprinklers.

### online presence integration (status display)
**Meaning:** Showing and updating the user's platform presence and activity within a title. Presence integration is optional but improves social feel.
**Usage:** "Update presence on match start, not every frame, or the API rate-limits us."
**Related:** presence, friends list, platform services, matchmaking
**Plain:** The game shows and updates what the player is doing on the console's status display, which friends can see. It's optional but makes the game feel more social.
**Simple:** Your friend list shows Playing Desert Level next to your name, so friends know they can join.

### rate limiting (service rate limits)
**Meaning:** Platform limits on how often titles can call service APIs, such as presence or stats. Rate limits require batching and caching in title code.
**Usage:** "We hit the rate limit on presence, so the game batches updates every thirty seconds."
**Related:** platform services, networking, caching, API design
**Plain:** The console's services cap how often a game may call them, for things like status or stats. Games must group requests together and reuse recent answers to stay under the cap.
**Simple:** A ticket booth serves you only once per minute, so you bring your whole family's order in one trip.

### caching (service caching)
**Meaning:** Storing platform service results locally to reduce calls and tolerate offline, such as entitlements or profiles. Caches must have expiry and refresh policies.
**Usage:** "Cache the entitlement result for the session, but refresh on account switch."
**Related:** platform services, entitlement, offline mode, networking
**Plain:** Keeping answers from online services on the console, such as what the player owns or their profile, to make fewer calls and work offline. Stored answers need expiry and refresh rules.
**Simple:** You write a friend's phone number on your hand instead of asking each time, but recheck it next week.

### offline mode (local play without services)
**Meaning:** A title's ability to function without platform connectivity, degrading gracefully for online features. Offline mode is a certification and user expectation.
**Usage:** "Offline mode still saves locally and queues achievements until reconnect."
**Related:** platform services, offline queue, cloud saves, network errors
**Plain:** The game keeps working without a connection to online services, switching off online features smoothly. Console makers and players both expect this.
**Simple:** On a plane, the game still lets you play and save, and just greys out the online match button.

### degraded mode (partial service availability)
**Meaning:** Running with reduced features when platform services are partially unavailable, such as no friends but working saves. Degraded modes must be designed, not accidental.
**Usage:** "Degraded mode hid the friends panel but kept single-player fully playable."
**Related:** offline mode, platform services, network errors, user interface
**Plain:** The game keeps running with some features off when only part of the online services is down, for example no friends list but working saves. It must be planned on purpose.
**Simple:** The friends list won't load, so the game hides that panel, but your solo adventure plays and saves normally.

### service status (service health)
**Meaning:** Platform information about the availability of accounts, store or online services, queryable by titles. Titles must handle service status changes gracefully.
**Usage:** "The service status check told us accounts were down, so we started offline."
**Related:** platform services, network errors, offline mode, degraded mode
**Plain:** Information from the console maker about whether accounts, the store or online services are working, which games can check. Games must react calmly when it changes.
**Simple:** The game checks a status board, sees sign-in is down, and starts you in offline play instead of freezing.

### service outage (platform downtime)
**Meaning:** Periods when platform services are unavailable, requiring titles to degrade gracefully rather than fail. Outages are expected and must be tested.
**Usage:** "The service outage lasted an hour; the game stayed playable offline throughout."
**Related:** offline mode, degraded mode, network errors, platform services
**Plain:** A time when the console's online services are down. Games should keep working with fewer features instead of breaking, and this case must be tested.
**Simple:** The online servers go down for an hour, and you keep playing the story without noticing.

### maintenance window (scheduled downtime)
**Meaning:** Planned platform service unavailability announced in advance, which titles and stores must tolerate. Maintenance windows affect downloads, purchases and entitlement checks.
**Usage:** "The maintenance window blocked store purchases, so the game queued the request."
**Related:** platform services, network errors, offline mode, store packaging
**Plain:** A planned, announced period when online services are offline. Games and stores must cope with it, since downloads, purchases and checks of what you own may not work.
**Simple:** The store posts closed Sunday morning for repairs, so your purchase waits until it reopens.

### guest play (temporary account)
**Meaning:** Playing under a limited or temporary profile without full account registration, with restricted persistence and services. Guest play must not corrupt entitled saves.
**Usage:** "Guest play kept progress in a separate slot, not the primary user's save."
**Related:** user profiles, saves, account system, platform services
**Plain:** Playing with a temporary profile instead of a full account, so less is saved and fewer online features work. It must never damage the main player's saves.
**Simple:** Your cousin plays as Guest. Their progress goes in a separate slot, and your own saved game stays untouched.

### family account (child account)
**Meaning:** A platform account type for minors, subject to parental controls and restrictions. Titles must respect family-account limits and communicate them.
**Usage:** "The family account could not buy DLC, so the store prompt explained why."
**Related:** parental controls, account system, entitlement, platform services
**Plain:** An account type for children, controlled by parents' settings and limits. Games must follow those limits and explain them to the player.
**Simple:** A child taps Buy, and the game explains that this account can't make purchases without a parent.

### subscription (platform subscription)
**Meaning:** A recurring platform membership granting services or content access, checked through entitlements. Subscriptions can expire mid-session and must degrade gracefully.
**Usage:** "The subscription expired mid-session, so the game switched to free-mode content."
**Related:** entitlement, platform services, account system, store packaging
**Plain:** A paid membership that renews regularly and unlocks services or content, checked through records of what a player owns. If it ends mid-game, the game must switch smoothly to what's still available.
**Simple:** Your membership runs out during a match. You finish, then the bonus maps lock while the free ones stay.

### entitlement cache (cached entitlements)
**Meaning:** Locally stored entitlement results to avoid repeated service calls and support offline play. Caches must be bounded, expire and handle revocation.
**Usage:** "The entitlement cache served the offline launch after the service outage."
**Related:** entitlement, platform services, offline mode, caching
**Plain:** A local copy of what content a player owns, so the game asks online services less often and can start offline. It needs limits, an expiry, and handling for lost access.
**Simple:** The internet is down, but the game remembers you bought the expansion and lets you play it.

### entitlement revocation (losing access)
**Meaning:** The event where an entitlement is removed, such as a refund or subscription lapse, requiring titles to relock content. Revocation must be handled mid-session.
**Usage:** "Entitlement revocation locked the DLC content and showed a clear message."
**Related:** entitlement, refunds, platform services, store packaging
**Plain:** Access to content is taken away, for example after a refund or an ended membership. The game must lock that content again, even in the middle of play.
**Simple:** You get a refund for a bonus level, so it locks and a message explains why.

### platform identity federation (linked identities)
**Meaning:** Mapping platform accounts to publisher accounts across platforms for cross-progression and cross-play. Federation is optional and revocable.
**Usage:** "Identity federation linked the console account to the publisher profile for cross-play."
**Related:** account linking, cross-platform play, account system, entitlement
**Plain:** Linking a player's accounts on different consoles to one publisher account, so progress and cross-platform play carry over. It is optional, and the link can be removed.
**Simple:** You link your console and computer accounts, and your unlocked characters show up on both.

### service SDK (platform service API)
**Meaning:** The SDK surface exposing platform services to titles, including accounts, matchmaking, achievements and cloud saves. Service SDK calls are asynchronous and entitlement-gated.
**Usage:** "The service SDK handles sign-in; we only read the result and cache it."
**Related:** platform services, account system, matchmaking, achievements
**Plain:** The set of tools a console maker gives game developers for its online services, like sign-in, matchmaking, awards and cloud saves. Its calls finish later rather than instantly, and some need the right permissions.
**Simple:** The game uses the console's ready-made sign-in screen, then just reads who signed in.

### async service calls (non-blocking service API)
**Meaning:** Platform service APIs designed to complete asynchronously through callbacks, handles or events. Titles must not block frames on service calls.
**Usage:** "Every async service call returns a handle we poll on the service thread."
**Related:** platform services, callbacks, threading, network errors
**Plain:** Requests to online services that answer later, through a callback or a status check, instead of making the game wait. The game must keep drawing frames while it waits.
**Simple:** You order food, get a buzzer, and keep chatting with friends until it buzzes, instead of standing frozen at the counter.

### service callbacks (service event callbacks)
**Meaning:** Platform-invoked functions notifying titles of service events such as sign-in changes, invitations or session state. Callbacks have strict threading and timing rules.
**Usage:** "The service callback fired on the service thread, so we marshalled to main."
**Related:** platform services, callbacks, threading, lifecycle
**Plain:** Functions in the game that the console calls to report events, such as a sign-in change, an invite or a session update. They come with strict rules about when and where they run.
**Simple:** You leave your number with the shop, and they call you the moment your parcel arrives.

### service errors (platform service failures)
**Meaning:** Structured failures from platform service calls, distinct from network errors and requiring specific handling. Service errors can be retryable or fatal.
**Usage:** "The service error was retryable, so the game backed off instead of failing."
**Related:** platform services, error codes, network errors, retry policy
**Plain:** Specific failure reports from online services, separate from connection problems. Each needs its own handling: some can be retried, others can't.
**Simple:** The store says busy, try again soon, or card declined. You wait on the first and give up on the second.

### retry policy (service retry)
**Meaning:** The title's strategy for retrying failed platform service calls, including backoff and limits. Retries must not hammer rate-limited APIs.
**Usage:** "The retry policy used exponential backoff to respect the service rate limit."
**Related:** platform services, service errors, rate limiting, networking
**Plain:** The game's plan for trying failed service requests again, including waiting longer between attempts and stopping after a limit, so it doesn't flood busy services.
**Simple:** A friend doesn't answer, so you call again after one minute, then five, then stop for the day.

### timeout (service timeout)
**Meaning:** The maximum time a title waits for a platform service operation before treating it as failed. Timeouts prevent hangs on unresponsive services.
**Usage:** "The service timeout was five seconds, then we fell back to offline mode."
**Related:** platform services, async service calls, network errors, retry policy
**Plain:** The longest a game waits for an online service to answer before treating the request as failed. It stops the game from hanging forever on a service that never replies.
**Simple:** You wait at the café for a friend, give up after the agreed time, and head home.

### service monitoring (service health checks)
**Meaning:** Title-side observation of platform service responsiveness and errors, logging failures for support. Monitoring helps distinguish title bugs from service outages.
**Usage:** "Service monitoring showed the platform API was slow, not our code."
**Related:** platform services, service errors, diagnostics, network errors
**Plain:** The game watches how quickly online services respond and logs failures for support. This helps tell a game bug apart from a service outage.
**Simple:** Your notes show the shop's phone kept ringing out, so the problem was theirs, not your phone.

### diagnostics (service diagnostics)
**Meaning:** Logging and reporting of platform service interactions for debugging and support, within privacy rules. Diagnostics must not leak personal data.
**Usage:** "Diagnostics logged the service call IDs so support could trace the failure."
**Related:** platform services, privacy, diagnostics, networking
**Plain:** Logs and reports of the game's dealings with online services, used for fixing bugs and helping support. They must follow privacy rules and never expose personal details.
**Simple:** A help desk sees request 42 failed at sign-in in the log, but not the player's home address.

### privacy compliance (data handling)
**Meaning:** Platform and legal rules governing personal data collection, storage and sharing by titles. Privacy compliance affects services, analytics and user-generated content.
**Usage:** "Privacy compliance required consent before any analytics or personalised content."
**Related:** privacy, platform services, parental controls, legal
**Plain:** Following platform and legal rules about how a game collects, stores and shares personal information. It affects online features, usage tracking and player-created content.
**Simple:** Before tracking which levels you play, the game asks your permission and lets you say no.

### data minimisation (limited data collection)
**Meaning:** The principle of collecting only the personal data a title needs, driven by platform and legal rules. Data minimisation simplifies privacy compliance.
**Usage:** "We applied data minimisation and dropped the optional telemetry fields."
**Related:** privacy, platform services, privacy compliance, analytics
**Plain:** Collecting only the personal information the game truly needs, as platform and legal rules require. Collecting less makes following privacy rules simpler.
**Simple:** A sign-up form asks only for a nickname, not your birthday, address or phone number.

### consent (user consent)
**Meaning:** Explicit or implicit user permission required before collecting personal data or enabling social features. Consent flows must be clear and revocable.
**Usage:** "The consent dialog appeared before the first analytics event, as required."
**Related:** privacy, platform services, privacy compliance, parental controls
**Plain:** The player's permission, given clearly or implied, needed before collecting personal data or turning on social features. Asking must be clear, and the player can take permission back.
**Simple:** A pop-up asks whether to share your play stats. You tap Yes, and later switch it off in settings.

### user-generated content (UGC moderation)
**Meaning:** Platform and publisher obligations for hosting, filtering and reporting player-created content. UGC rules affect certification and privacy.
**Usage:** "UGC moderation required a report-and-block path before submission."
**Related:** privacy, platform services, certification, moderation
**Plain:** Duties of console makers and publishers when hosting player-created content: filtering it and letting players report it. These rules affect approval and privacy.
**Simple:** A player uploads a custom level with a rude sign. Others report it, and it gets removed.

### moderation (content moderation)
**Meaning:** Tools and processes for reviewing and acting on user-generated content and communication. Moderation is a platform expectation for UGC titles.
**Usage:** "Moderation tools flagged the offending name before it reached other players."
**Related:** user-generated content, privacy, platform services, certification
**Plain:** Tools and processes for reviewing player-created content and chat and taking action on it. Console makers expect it from games with player content.
**Simple:** A reviewer spots a player with an offensive name and changes it before others see it.

### reporting (content reporting)
**Meaning:** Platform or publisher mechanisms letting users report problematic content or behaviour. Reporting is often required for UGC certification.
**Usage:** "The reporting button filed a ticket with the moderation queue automatically."
**Related:** user-generated content, moderation, platform services, privacy
**Plain:** A way for players to flag harmful content or behavior to the console maker or publisher. Games with player content are often required to include it.
**Simple:** Someone sends you mean messages. You tap Report, and the complaint goes to the game's review team.

### blocking (user blocking)
**Meaning:** Platform or publisher features letting users stop seeing another user's content or communication. Blocking must be respected by matchmaking and messaging.
**Usage:** "Blocking excluded the user from future matchmaking lobbies automatically."
**Related:** friends list, messaging, platform services, privacy
**Plain:** A feature that lets a player stop seeing another player's content or messages. Matchmaking and messaging must also respect the block.
**Simple:** You block a rude player, and you stop getting their messages or landing in their matches.

### notifications (platform notifications)
**Meaning:** Platform-delivered alerts to users about game events, invites or updates, subject to platform rules. Notifications require user permission and privacy care.
**Usage:** "The notification asked permission before sending match reminders."
**Related:** platform services, invitations, privacy, user settings
**Plain:** Alerts the console shows players about game events, invites or updates, following platform rules. They need the player's permission and care with private details.
**Simple:** Your console pops up a note that your friend invited you to race while you're on the home screen.

### push notifications (remote notifications)
**Meaning:** Server-initiated notifications delivered to the console, used for events and invites. Push notifications are platform-managed and optional.
**Usage:** "The push notification woke the console and launched the game with context."
**Related:** notifications, deep link, platform services, invitations
**Plain:** A server sends a message to your console without you asking, such as an invite or event alert. The console manages these messages, and games don't have to use them.
**Simple:** Your friend starts a match, and your console shows an alert inviting you, though you never asked for it.

### deep linking (service deep links)
**Meaning:** Launching a title with context from platform services, store links or notifications, carrying parameters. Deep links affect launch and entitlement state.
**Usage:** "The deep link carried the lobby ID, so the game joined directly."
**Related:** launch, notifications, platform services, store packaging
**Plain:** A game is started from a store link, alert or other system screen, and the link carries extra details. The game opens straight to the right place instead of the main menu.
**Simple:** You tap your friend's invite message, and the game opens directly into their waiting room, skipping the menus.

### cross-save (cross-device saves)
**Meaning:** Synchronising saves across consoles and possibly other platforms through platform cloud or publisher accounts. Cross-save must handle conflicts and offline play.
**Usage:** "Cross-save merged the laptop and console progress without a conflict prompt."
**Related:** cloud saves, cross-progression, save sync, account linking
**Plain:** Your saved game progress is kept in sync between consoles and sometimes other devices through an online account. It must handle clashing saves and times when you played offline.
**Simple:** You beat a level on your laptop, then pick up your console at home and continue from that exact level.

### save migration (save version migration)
**Meaning:** Converting saves between game versions or platforms so progress survives updates. Migration failures are a common certification and support issue.
**Usage:** "The save migration handled the v1 to v2 schema change transparently."
**Related:** save data, patching, cloud saves, platform services
**Plain:** When a game updates and changes how saves are stored, old saves are converted to the new layout so progress isn't lost. Failed conversions often cause rejected releases and player complaints.
**Simple:** After a big game update, you load your old save and your character, items and finished levels are all still there.

### persistence (persistent data)
**Meaning:** Data a title stores locally or through platform services across sessions, including saves, settings and caches. Persistence must survive termination and updates.
**Usage:** "Persist the settings under the title's storage root, not the package."
**Related:** save data, title storage, cloud saves, platform services
**Plain:** A game keeps information like saves, settings and temporary files on the console or online between play sessions. That information must stay even when the game is closed or updated.
**Simple:** You set the volume low, quit the game, and next week it starts with the volume still low.

### configuration (runtime configuration)
**Meaning:** Runtime settings and flags a title reads from platform services or local storage, such as difficulty or language. Configuration must respect user settings and defaults.
**Usage:** "Read the configuration from user settings before falling back to defaults."
**Related:** user settings, platform services, localisation, persistence
**Plain:** A game reads settings such as difficulty or language while it runs, from the console's system settings or its own stored files. It should follow the player's choices first, then sensible defaults.
**Simple:** Your console is set to Spanish, so the game opens in Spanish without asking you.

### telemetry (service telemetry)
**Meaning:** Title-collected operational data about service usage and errors, subject to privacy rules. Telemetry helps distinguish title bugs from platform issues.
**Usage:** "Telemetry showed the service timeout rate spiked during the outage."
**Related:** platform services, privacy, diagnostics, network errors
**Plain:** A game sends back data about how its online features are working and when they fail, following privacy rules. This helps tell apart problems in the game from problems with the console's services.
**Simple:** The game quietly notes each time joining a match fails, and the team sees those failures jump during an outage.

### analytics (player analytics)
**Meaning:** Title-collected data about player behaviour and progression, used for design and support under privacy rules. Analytics must honour consent and data minimisation.
**Usage:** "Analytics tracked session length without storing personal identifiers."
**Related:** telemetry, privacy, platform services, persistence
**Plain:** A game collects information about how players play and progress, to improve the design and help players. It must ask permission where required and collect only what it needs.
**Simple:** The team learns most players quit at the same tricky jump, so they make that jump a little easier.

### localisation services (language services)
**Meaning:** Platform-provided localisation support such as language detection, font fallback and text rendering for multiple languages. Localisation services reduce per-title work.
**Usage:** "The localisation services detected the system language at first launch."
**Related:** localisation, user settings, platform services, certification
**Plain:** The console offers built-in help for showing games in many languages, like spotting the player's language and drawing different alphabets. Each game then does less of that work itself.
**Simple:** A Japanese player starts a new game, and the menus appear in Japanese with the right characters, no setup needed.

### accessibility services (platform accessibility)
**Meaning:** Platform features supporting accessibility such as subtitles, remapping, text size and audio cues. Games must respect and integrate accessibility settings.
**Usage:** "Accessibility services provided the remapping framework instead of our own."
**Related:** user settings, certification, platform services, input
**Plain:** The console provides built-in features that help more people play, such as subtitles, button changes, bigger text and sound cues. Games are expected to follow and use those settings.
**Simple:** You turn on subtitles in the console settings, and every game you open shows subtitles without changing anything.

### input services (platform input)
**Meaning:** Platform-provided input handling such as controller support, remapping and input events, distinct from raw device polling. Input services handle focus and disconnection.
**Usage:** "Use platform input services for pad disconnects instead of polling devices directly."
**Related:** input, certification, platform services, user settings
**Plain:** The console provides ready-made handling of controllers: button presses, button changes and controllers connecting or disconnecting. Games use this instead of checking each device directly.
**Simple:** Your controller battery dies mid-race, and the game pauses by itself and asks you to reconnect.

### controller support (platform controller)
**Meaning:** Platform standards for controller connectivity, disconnection and profile binding that titles must honour. Controller support is a certification area.
**Usage:** "Controller support through the platform service handled hot-plug automatically."
**Related:** input, certification, platform services, suspend/resume
**Plain:** Consoles set rules for how games must react when controllers connect, disconnect or switch to another player profile. Following these rules is checked before a game can be released.
**Simple:** You unplug your controller, plug in a different one, and the game asks which player you are.

### friends integration (social graph integration)
**Meaning:** Title-side use of the platform friends graph to show friends, invite them or display presence. Friends integration is optional but expected.
**Usage:** "The friends integration invited a friend directly into the lobby via the platform."
**Related:** friends list, invitations, presence, platform services
**Plain:** A game uses the console's built-in friends list to show your friends, see who is online and invite them. Games don't have to do this, but players expect it.
**Simple:** In the game lobby you see which friends are online and send one an invite with a single button.

### social features (platform social)
**Meaning:** The collection of platform social capabilities including friends, messaging, parties, feeds and sharing. Social features are integrated through SDK calls, not custom backends.
**Usage:** "The social features cover parties and feeds; we only surface our own activity."
**Related:** friends list, party, messaging, platform services
**Plain:** The console's set of built-in social tools: friends, messaging, group chats, activity feeds and sharing. Games connect to these through the console's tools instead of building their own.
**Simple:** You finish a level and a share button posts your screenshot to your friends' feed on the console.

### platform integration (services integration)
**Meaning:** The overall work of connecting a title to platform services through the SDK, handling lifecycle, errors and privacy. Integration is incremental and testable per service.
**Usage:** "Platform integration started with sign-in and ended with cloud saves and achievements."
**Related:** platform services, account system, matchmaking, achievements
**Plain:** All the work of connecting a game to the console's online services, like sign-in, saves and trophies, including handling errors and privacy. It is done and tested one service at a time.
**Simple:** The team first gets sign-in working, then online saves, then trophies, testing each before moving to the next.

### service versioning (service API versioning)
**Meaning:** Platform versioning of service APIs and their compatibility guarantees across SDK and firmware versions. Service versioning affects long-term title maintenance.
**Usage:** "The service versioning guaranteed the old API would still work for two years."
**Related:** platform SDK, API versioning, platform services, firmware
**Plain:** The console maker numbers each version of its online services and promises how long older versions keep working. This affects how much upkeep a game needs over the years.
**Simple:** A game released years ago still loads its online leaderboard, because the console still supports the older version it uses.

### backwards compatibility (service compatibility)
**Meaning:** Platform guarantees that older titles continue working with updated services and firmware. Backwards compatibility reduces maintenance but is not absolute.
**Usage:** "The backwards compatibility promise let the launch title run on the new console."
**Related:** platform services, firmware, store packaging, entitlement
**Plain:** The console maker promises that older games keep working after the console's system or services update. This saves developers work, but the promise has limits.
**Simple:** You put an old game disc into your new console, and it still starts and plays.

### forward compatibility (future-proofing)
**Meaning:** Designing titles and services to tolerate future platform changes without breakage. Forward compatibility is planned, not guaranteed.
**Usage:** "Forward compatibility meant our service calls still worked after the SDK update."
**Related:** platform services, API versioning, firmware, platform SDK
**Plain:** Building a game so it keeps working when the console's system changes in the future. Developers plan for this, but nothing guarantees it will work.
**Simple:** The console gets a big system update, and the game you bought last year keeps running fine.

### Epic Online Services (EOS)
**Meaning:** A free, engine-agnostic set of cross-platform online services from Epic Games, including accounts and friends, lobbies, matchmaking, voice, achievements, player data storage, crossplay identity linking and Easy Anti-Cheat, usable on any store or platform.
**Usage:** "We use EOS lobbies so PC and console players can join the same party."
**Related:** cross-platform play (cross-play), lobby (pre-game session), account linking (cross-platform linking), cheating / anti-cheat
**Plain:** Free online features from Epic Games that let players on different devices and stores find each other, play together and keep progress.
**Simple:** Like a shared meeting hall that people from different neighbourhoods can all walk into to play together.

### Steam Workshop
**Meaning:** Steam's built-in system for publishing, browsing and subscribing to user-generated content such as mods, maps and skins, where subscribed items download and update automatically and are exposed to the game through Steamworks UGC APIs.
**Usage:** "Expose the level editor export to Workshop so players can subscribe to each other's maps."
**Related:** user-generated content (UGC), mod compatibility surface (modding hooks), Steamworks (Steamworks SDK)
**Plain:** A part of Steam where players share things they made for a game, like new levels or costumes, and others add them with one click.
**Simple:** Like a community library shelf: you take a player-made level, and it shows up in your game automatically.

### Steam Input
**Meaning:** Steam's controller abstraction layer that reads almost any gamepad and lets players or developers remap it, either to keyboard and mouse input or, through the action-set API, to named in-game actions with correct button glyphs.
**Usage:** "Use Steam Input action sets so the prompts show the right PlayStation or Xbox buttons."
**Related:** action mapping (intent-based input), input glyphs (button prompt icons), Steam Deck Verified (Deck compatibility rating)
**Plain:** A Steam feature that makes many kinds of game controllers work with a game and lets players change which button does what.
**Simple:** Like a universal remote that can be set up to work with any TV, whatever brand it is.

### online ID and account ID (platform user identifiers)
**Meaning:** Platform-issued identifiers for users: a display name or online ID that players see and may change, and a stable numeric account ID that titles should use for saves, backends and matchmaking. Using the wrong one breaks after renames.
**Usage:** "Key the backend profile on the account ID, not the online ID, because players can change their name."
**Related:** sign-in (authentication, platform sign-in), user profiles (system user slots), privacy requirements (user data requirements), primary user (active user)
**Plain:** The names and numbers a console service gives each player: a visible name they can change, and a hidden fixed number games should rely on.
**Simple:** Your nickname can change, but your passport number stays the same; the bank should file you by the passport number.

### online multiplayer subscription gate (online play entitlement)
**Meaning:** A platform rule that online multiplayer requires an active paid subscription. Titles must check the entitlement before online play and show the platform's upsell or error flow, while free-to-play games may be exempt.
**Usage:** "Check the online play entitlement before matchmaking and call the subscription upsell if it's missing."
**Related:** entitlement check, sign-in (authentication, platform sign-in), certification, free-to-play
**Plain:** Many consoles require a paid membership to play online with others, so games must check for it and show the sign-up option if it's missing.
**Simple:** Like a gym where the pool is members-only: staff check your card and point you to sign-up if you don't have one.

### platform text filtering (profanity filter, string validation)
**Meaning:** A platform service that checks or masks offensive, personal or unsafe content in player-entered text such as names, chat and descriptions, applying regional rules. Certification often requires using it before showing text to others.
**Usage:** "Run clan names through the platform text filter before they show up in other players' lobbies."
**Related:** user-generated content (UGC moderation), content filters (content restrictions), chat moderation, certification
**Plain:** A console service that checks words typed by players, like names or chat, and blocks or hides rude or unsafe ones.
**Simple:** Like a moderator reading each sign before it's posted on a community notice board.

### activities and game help (deep-linked activity cards)
**Meaning:** Console system UI that shows game objectives, progress and hints as cards, which players can select to jump directly into a specific mission or mode. Titles report activity start, progress and end and handle the deep links.
**Usage:** "Report the activity start when the mission loads so the card shows progress and the deep link works."
**Related:** deep link, system overlay (guide button, home menu), achievements (trophies), platform services
**Plain:** Cards shown in the console's menus that describe what you can do in a game and let you jump straight to it.
**Simple:** Like a bookmark that opens a cookbook straight to tonight's recipe instead of the cover.

### cross-play opt-out (crossplay toggle)
**Meaning:** A setting, often required by platform rules, that lets players disable matchmaking with players on other platforms, plus how the title respects platform-level cross-network preferences and communicates the setting to matchmaking.
**Usage:** "If the player turns off the crossplay toggle, matchmaking must only fill the lobby from the same platform."
**Related:** cross-platform play (cross-play), matchmaking, user settings (platform preferences), certification
**Plain:** An option that lets players choose not to be matched with people playing on other kinds of consoles or computers.
**Simple:** Like choosing to play cards only with people from your own club rather than anyone in the park.

### gamertag and XUID (Xbox user identifiers)
**Meaning:** The two identities of an Xbox user: the gamertag is the visible, changeable name, while the XUID is the permanent numeric ID. Store data against the XUID, and use the gamertag only for display.
**Usage:** "The leaderboard lost their score because we used the gamertag instead of the XUID as the key."
**Related:** online ID and account ID, player identity, profile, leaderboards
**Plain:** An Xbox player has a public name that can change and a hidden number that never does.
**Simple:** Your nickname may change every year, but your passport number identifies you.

### gamerscore (Xbox achievement points)
**Meaning:** The points an Xbox player collects through achievements across all games. Each game has a fixed budget, traditionally 1,000 points for the base game, and later content gets its own allowance. In December 2026 Xbox announced a smaller class for short games with 250 points.
**Usage:** "We have 40 gamerscore left, so the last two achievements get 20 each."
**Related:** achievements, achievement/trophy compliance, trophies
**Plain:** Points an Xbox player earns for completing challenges in games.
**Simple:** A stamp booklet that every shop in town adds stamps to, each with its own maximum.

### platinum trophy (completion trophy)
**Meaning:** The top PlayStation trophy, awarded automatically when a player has earned all other trophies of a game's base set. A single unobtainable or bugged trophy blocks it, so every trophy condition needs testing.
**Usage:** "If the online trophy can't be earned after server shutdown, nobody gets the platinum trophy."
**Related:** trophies, trophy sync, achievement/trophy compliance
**Plain:** The highest award of a PlayStation game, given when you have earned all its other awards.
**Simple:** The certificate you receive only when every single stamp of the hiking trail is in your book.

### friend code (Nintendo friend code)
**Meaning:** A 12-digit number used to send friend requests on Nintendo systems without searching for a public name. It limits unwanted contact, but adds friction, so games often add rooms, nearby play or links.
**Usage:** "Let players join by room code so they don't have to exchange friend codes first."
**Related:** friends list, invitations, player identity, lobby
**Plain:** A number you give someone so they can add you as a friend on a Nintendo console.
**Simple:** An unlisted phone number: nobody finds you in a directory, so you must hand it out yourself.

### Remote Play (home streaming, PlayStation Remote Play)
**Meaning:** Streaming a game from the player's own console or PC to another device over the network. The game still runs on the original machine, so it must cope with added latency, small screens and possibly missing touchpad or motion input.
**Usage:** "The parry window feels unfair over Remote Play, so test it with 80 ms added."
**Related:** cloud gaming, input latency, text size and readability, touchpad and touchscreen input
**Plain:** Playing the game that runs on your console at home on your phone or another screen.
**Simple:** Phoning someone at home to press the buttons for you while they hold a camera to the screen, just much faster.

### Steam Cloud (Auto-Cloud)
**Meaning:** Valve's file synchronisation for saves and settings. Developers either call the Steam Remote Storage API or configure Auto-Cloud with file paths and patterns, and must keep machine-specific settings out of the synced files.
**Usage:** "Exclude the graphics config from Steam Cloud, or the Deck inherits the desktop's 4K setting."
**Related:** cloud saves, save conflict, Steamworks, save sync
**Plain:** Steam copies your saved games to the internet so you can continue on another computer.
**Simple:** A shared family calendar: write it down in one place and it appears on every phone.

### console ban (device ban, hardware ban)
**Meaning:** Blocking a specific console from online services because of tampering, fraud or serious cheating. It targets the hardware identity rather than the account, so later owners are affected too, and games must handle the refused sign-in gracefully.
**Usage:** "The test unit shows a console ban, so every network call fails with the same error."
**Related:** hardware identity, modchip, sign-in, service errors
**Plain:** A certain console is no longer allowed online, no matter who uses it.
**Simple:** A stolen car's number plate on a list: every barrier stays closed, whoever is driving.

### platform token exchange
**Meaning:** The console gets a token proving the signed-in user, and the game backend validates it with the platform and returns its own session token. The game then uses that session instead of the platform proof.
**Usage:** "After resume the platform token has expired, redo the exchange before calling our backend."
**Related:** authentication ticket (server-side token verification), session token (service session), session expiry (token expiry), account linking (cross-platform linking)
**Plain:** The game trades your console sign-in for its own pass to the game's online services.
**Simple:** At a hotel you show your passport at reception and get a room key to use from then on.

### rich presence
**Meaning:** A status line in a player's platform profile describing what they are doing, such as the map or mode, sometimes with a way to join. Strings are defined and localized in the platform portal or SDK.
**Usage:** "Rich presence still says main menu while the player is in a boss fight."
**Related:** presence (online status), friends list (friend graph), activities and game help (deep-linked activity cards), localisation services (language services)
**Plain:** Your friends can see a short note about what you are doing in the game right now.
**Simple:** A status card on a colleague's door saying "in a meeting, room two".

### achievement unlock (stat-based achievement)
**Meaning:** The game reporting an event or progress value so the platform grants an achievement or trophy. It should fire once the condition is met, survive offline play and not re-trigger wrongly after loading a save.
**Usage:** "The kill count resets on load, so the stat-based achievement never reaches its target."
**Related:** achievements (platform achievements), trophy sync (award synchronisation), offline queue (queued service calls), achievement/trophy compliance
**Plain:** When you reach a goal, the game tells the console, which records an award on your profile.
**Simple:** A coffee card that fills up stamp by stamp and gives a reward at the tenth.

### cloud gaming (Xbox Cloud Gaming)
**Meaning:** The game runs on console hardware in a data center and streams video to phones, browsers or TVs, sending input back. Developers should consider small screens, touch controls and added delay.
**Usage:** "On cloud gaming the tiny inventory text is unreadable on a phone."
**Related:** Remote Play (home streaming, PlayStation Remote Play), Game Pass and PlayStation Plus, input latency (system latency), PlayStation Portal
**Plain:** The game runs on a computer far away, and you see it as live video while your button presses travel there.
**Simple:** Steering a remote-controlled boat while watching it through a camera.

### tournament support (esports integration)
**Meaning:** Features that let organized competitions run with a console game, such as custom lobbies, bracket or platform event integration, locked settings and verified results. Online and on-site events may need different paths.
**Usage:** "Add a private lobby with locked rules, organizers can't run brackets through public matchmaking."
**Related:** spectator mode, lobby (pre-game session), LAN play (local wireless play), leaderboards (online rankings)
**Plain:** These are the tools that let people hold proper competitions with a game.
**Simple:** A sports hall that provides a scoreboard, fixed rules and a referee's table for match day.

### spectator mode
**Meaning:** Joining a match to watch without affecting it, with camera controls and sometimes a short delay to prevent passing on information. On consoles it adds session slots, extra network data and privacy considerations.
**Usage:** "Delay the spectator feed, or a friend watching can call out where enemies are."
**Related:** tournament support (esports integration), broadcasting (live streaming from console), session (online session, game session), interpolation (network interpolation)
**Plain:** You can watch others play from inside the game without joining in.
**Simple:** Sitting in the stands: you see the whole match but can't touch the ball.

### broadcasting (live streaming from console)
**Meaning:** Sending live gameplay to a video platform using the console's built-in features. Games can use the SDK to block scenes or audio that may not be shared, such as licensed music or private information.
**Usage:** "Flag the licensed-music cutscene so it's excluded from broadcasting."
**Related:** video capture (gameplay recording), screenshots (capture and share), privacy settings (data preferences), spectator mode
**Plain:** Your console can show your game live on the internet while you play.
**Simple:** A live radio show from your living room, with a cover-up button for things that mustn't go on air.

### spoiler block (recording restriction)
**Meaning:** A restriction a console title places on chosen scenes, such as an ending, so players cannot screenshot, record or broadcast them through the system's capture features. The game switches it on through the platform SDK and off again when the scene is over.
**Usage:** "Turn the spoiler block on before the final boss cutscene and remember to release it in the credits."
**Related:** video capture, screenshot, broadcasting, certification requirements
**Plain:** The game tells the console not to record certain parts, so story secrets don't spread through clips made with the built-in recording button.
**Simple:** A theater asks the audience to put phones away during the twist at the end.
