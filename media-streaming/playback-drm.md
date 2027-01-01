# Playback and DRM

### DRM (digital rights management)
**Meaning:** Technologies combining encryption, licences and device rules to control who can play content and how.
**Usage:** "DRM decides whether the 4K rung is even offered to this device."
**Related:** Widevine, FairPlay, PlayReady, license server
**Plain:** Digital rights management (DRM) combines scrambling, licences and device rules to control who can play a video and how.
**Simple:** Your rented movie plays on your TV, but the app won't show it on an unapproved device or after the rental ends.

### license server (licence server)
**Meaning:** The service issuing decryption keys and usage rules to authorised players after entitlement checks.
**Usage:** "Playback died because the license server rejected the device certificate."
**Related:** DRM, entitlement, key delivery
**Plain:** A licence server hands out the keys that unscramble a video, plus usage rules, to players that pass a check on whether they are allowed.
**Simple:** You press play, the app asks a gatekeeper for permission, and only after a yes does the movie start.

### entitlement (rights check)
**Meaning:** Verifying a user or device is allowed to play a title, tier, or resolution before keys are issued.
**Usage:** "Entitlement says free tier, so the license server only unlocks SD."
**Related:** license server, subscription tier
**Plain:** Entitlement is checking whether a user or device may play a certain title, plan tier or picture quality before unlock keys are handed out.
**Simple:** A free-plan user can watch the show, but only in standard quality; the sharp version stays locked.

### content key
**Meaning:** The symmetric key that actually scrambles media segments, delivered wrapped inside a licence.
**Usage:** "Rotate the content key per title and the whole catalogue stays safe."
**Related:** key rotation, CENC, encryption
**Plain:** A secret code protects video pieces. The app gets this code inside a license to unscramble the pieces and show the video.
**Simple:** A music app plays a song. It needs a hidden code from the store to unlock each part of the song.

### encryption key (track key)
**Meaning:** A per-track key used with CENC to encrypt samples in packaged media.
**Usage:** "Audio and video tracks each get their own encryption key."
**Related:** content key, CENC
**Plain:** A track key is the secret value used to scramble the audio or video samples of one track in a packaged video file.
**Simple:** The video and the soundtrack are each locked in their own box, each with a different key.

### key ID (KID)
**Meaning:** An identifier naming which content key decrypts a track, carried in packaging metadata.
**Usage:** "The KID in the manifest tells the license server which key to send."
**Related:** content key, PSSH
**Plain:** A key ID is a label naming which unlock key opens a track. It travels with the video's details so the player knows which key to ask for.
**Simple:** A locked box has a tag saying "key #7", so you ask the key keeper for exactly that one.

### PSSH box (protection system specific header)
**Meaning:** MP4 metadata identifying the DRM system and the data needed to request a licence.
**Usage:** "Players scan PSSH boxes to discover which DRM systems a package supports."
**Related:** CENC, Widevine, FairPlay
**Plain:** A PSSH box is a piece of info inside an MP4 video file naming which protection system is used and what's needed to request a licence.
**Simple:** A note taped to a locked case says which locksmith to call and what to tell them to get the key.

### Widevine
**Meaning:** Google's DRM system dominant on Android, Chrome and many TVs, with security levels L1-L3.
**Usage:** "Widevine L1 is required before we unlock HD on Android TV."
**Related:** DRM, L1/L3, PlayReady
**Plain:** Widevine is Google's video protection system, widely used on Android, Chrome and many TVs. It has security levels L1 to L3.
**Simple:** Your Android phone plays a paid movie only after quietly proving to the service it can keep the movie protected.

### Widevine L1 / L2 / L3
**Meaning:** Widevine security levels: L1 hardware-backed, L3 software-only, with L2 in between, gating resolution.
**Usage:** "L3 devices get SD only; that is the Widevine level doing its job."
**Related:** Widevine, security level, resolution gating
**Plain:** Widevine security levels: L1 protects content using the device's hardware, L3 uses only software, and L2 is in between. Higher levels can unlock sharper video.
**Simple:** On one phone a show streams in crisp quality; on an older phone the same app only offers a blurrier version.

### FairPlay Streaming
**Meaning:** Apple's DRM system for HLS playback on Apple platforms, using FPS certificates and key requests.
**Usage:** "FairPlay needs an application certificate swapped at the key server."
**Related:** DRM, HLS, FPS
**Plain:** FairPlay Streaming is Apple's video protection system for streaming on Apple devices, using certificates and key requests.
**Simple:** Your iPad plays a rented film only after checking in with the store's key service, behind the scenes.

### FPS (FairPlay Streaming, legacy name)
**Meaning:** The older name for Apple's FairPlay DRM stack used in native and Safari players.
**Usage:** "Legacy FPS apps still need the certificate renewal path tested."
**Related:** FairPlay Streaming, certificate
**Plain:** FPS is short for FairPlay Streaming, Apple's system for locking paid video so only approved apps and the Safari browser can unlock and play it.
**Simple:** A rented film on an iPhone plays only after the app fetches its unlock key; copied elsewhere, the file won't play.

### PlayReady
**Meaning:** Microsoft's DRM system used on Windows, Xbox and many smart TV platforms.
**Usage:** "PlayReady covers the Windows boxes in the fleet."
**Related:** DRM, Widevine, FairPlay
**Plain:** PlayReady is Microsoft's video protection system, used on Windows, Xbox and many smart TVs.
**Simple:** You rent a movie on your Xbox, and it plays there while copies elsewhere won't open.

### multi-DRM
**Meaning:** Supporting several DRM systems so one catalogue plays on every platform family.
**Usage:** "Multi-DRM is table stakes for a global consumer service."
**Related:** CENC, Widevine, FairPlay, PlayReady
**Plain:** Multi-DRM means supporting several video protection systems at once, so one library of videos plays on every kind of device.
**Simple:** The same paid show plays on an iPhone, an Android tablet and a Windows laptop, each using its own lock.

### CENC (common encryption)
**Meaning:** The ISO common scrambling scheme allowing one encrypted package to be licensed by multiple DRMs.
**Usage:** "CENC plus multi-DRM means encrypt once, license anywhere."
**Related:** multi-DRM packaging, content key
**Plain:** Common encryption (CENC) is a standard way to scramble a video once so that several different protection systems can each unlock it.
**Simple:** One lockbox that opens with keys from three different locksmiths, so you don't need three boxes.

### CBCS (cipher-based content protection scheme)
**Meaning:** A newer CENC mode encrypting in blocks, required for FairPlay with modern codecs such as AV1.
**Usage:** "AV1 FairPlay needs CBCS mode in the packager."
**Related:** CENC, FairPlay, AV1
**Plain:** CBCS is a mode of common encryption that scrambles the video in blocks. It's needed for Apple's FairPlay with newer video formats like AV1.
**Simple:** A newer movie format plays on an iPhone only if it was locked using the particular style Apple's player understands.

### EME (Encrypted Media Extensions)
**Meaning:** The W3C browser API letting web players load DRM modules, request licences and attach media keys.
**Usage:** "EME is how a browser page becomes a secure player."
**Related:** MSE, CDM, MediaKeySession
**Plain:** Encrypted Media Extensions (EME) is a browser feature letting web video players load protection modules, request licences and attach unlock keys to videos.
**Simple:** You watch a paid series in a browser tab, and the page quietly proves you're allowed before the episode starts.

### MSE (Media Source Extensions)
**Meaning:** The browser API appending streaming segments to a media element, usually paired with EME.
**Usage:** "MSE feeds the segments; EME makes sure only licensed ones play."
**Related:** EME, source buffer
**Plain:** Media Source Extensions (MSE) is a browser feature letting a web player feed video pieces into the page's video player one by one. It's usually paired with EME.
**Simple:** A web player keeps adding short video chunks to the queue as you watch, like adding train cars while it rolls.

### CDM (content decryption module)
**Meaning:** The browser- or OS-provided DRM component that handles licences and decryption under EME.
**Usage:** "If the CDM is missing, EME throws before a single frame plays."
**Related:** EME, Widevine, codec support
**Plain:** A content decryption module (CDM) is the part built into a browser or operating system that handles licences and unscrambles protected video.
**Simple:** A browser without its built-in unlocker shows an error the moment you press play on a paid movie.

### MediaKeySession
**Meaning:** An EME session object managing a licence exchange and the keys for a presentation.
**Usage:** "Expired MediaKeySessions are a classic cause of mid-title stops."
**Related:** EME, licence persistence
**Plain:** A MediaKeySession is a browser object that manages one licence exchange and the unlock keys for a video being played.
**Simple:** Halfway through a film, the permission pass expires and the picture stops until a new pass is fetched.

### persistent licence
**Meaning:** A DRM licence stored on device for offline playback within its rules window.
**Usage:** "Persistent licences expire after 30 days offline; warn travellers."
**Related:** offline playback, licence expiry
**Plain:** A persistent licence is a protection licence saved on the device, allowing offline playback for as long as its rules allow.
**Simple:** You download episodes before a flight and watch them offline, until the saved permission runs out.

### licence duration / rental window
**Meaning:** Time-bound permission (e.g. 48 hours after first play) enforced by the licence and device clock.
**Usage:** "The rental window is enforced by the licence, not the manifest."
**Related:** persistent licence, entitlement
**Plain:** Licence duration or rental window is time-limited permission to play, enforced by the licence and the device's clock.
**Simple:** You rent a movie, start it Friday night, and after the rental period ends it won't play anymore.

### offline playback (download to go)
**Meaning:** Playing downloaded, DRM-protected segments without a network connection under licence rules.
**Usage:** "Offline playback downloads encrypted segments plus a persistent licence."
**Related:** persistent licence, DRM
**Plain:** A streaming app saves locked pieces of a video on your device so you can watch without internet. The pieces only unlock and play within the rules that came with the download.
**Simple:** You download a movie before a flight. In airplane mode it still plays, because the permission to watch was saved along with it.

### secure video path / protected media path
**Meaning:** A hardware route from decryption to display that keeps plaintext frames out of general-purpose memory.
**Usage:** "HD requires the secure video path; simulators silently downgrade."
**Related:** L1, HDCP, hardware DRM
**Plain:** Unlocked video frames travel through a sealed hardware route straight from unlocking to the screen. They never sit in the device's ordinary memory, where other programs could copy them.
**Simple:** A sealed pipe carries a movie from the locked box straight to the TV screen, so nobody can reach in halfway and grab pictures.

### HDCP (high-bandwidth digital content protection)
**Meaning:** Link encryption between source and display preventing perfect digital copies over HDMI/DisplayPort.
**Usage:** "An HDCP handshake failure turns 4K into a black screen."
**Related:** secure video path, HDMI, display output
**Plain:** A device sending video, like a streaming box, scrambles the picture on the cable to the screen. Only an approved screen can unscramble it, which blocks perfect digital copies along the way.
**Simple:** A game console sends movies to the TV in secret code. If someone plugs a recorder in between, it only catches scrambled noise.

### HDCP 2.x
**Meaning:** Modern HDCP versions required for premium 4K/HDR outputs on external displays.
**Usage:** "Chromecast-class dongles negotiate HDCP 2.2 for 4K casting."
**Related:** HDCP, output protection
**Plain:** The newer versions of the cable-scrambling standard between a video source and an external screen. Premium 4K and HDR video (very sharp, high-contrast picture) only plays when both ends support them.
**Simple:** An old monitor plays a show in normal quality, but the sharpest version refuses to appear until you plug in a newer TV.

### output protection (desired restrictions)
**Meaning:** Licence rules constraining outputs such as analogue ports, HDCP level, or mirroring.
**Usage:** "Output protection in the licence caps the TV output to HDCP 1.4."
**Related:** HDCP, licence rules
**Plain:** The permission to play a video includes rules about where the picture may go next. They can block old-style video sockets, demand a certain level of cable scrambling, or forbid mirroring the screen.
**Simple:** A movie plays on your laptop, but when you connect the projector through an old cable, the picture goes black.

### analogue hole / analogue output restriction
**Meaning:** Limits on analogue audio/video outputs that could be captured without copy protection.
**Usage:** "Analogue video out is disabled by output protection on premium titles."
**Related:** output protection, HDCP
**Plain:** Old-style analog video and audio sockets send an unprotected signal that a recorder could capture. Limits switch off or restrict these sockets while protected content is playing.
**Simple:** A player's old yellow video socket stays dark during a new film, so a tape recorder plugged into it captures nothing.

### screen capture protection (secure surface)
**Meaning:** OS mechanisms preventing screenshots or screen recording of protected video surfaces.
**Usage:** "Android FLAG_SECURE keeps DRM video out of screenshots."
**Related:** secure video path, Widevine
**Plain:** The operating system (the device's core software) blocks screenshots and screen recordings of the area showing protected video, so the captured image shows that area blank.
**Simple:** You screenshot a movie scene to send a friend. The picture comes out completely black.

### AirPlay / casting restrictions
**Meaning:** DRM and platform rules limiting wireless mirroring of protected content to external displays.
**Usage:** "Casting restrictions block mirroring premium content to uncertified targets."
**Related:** HDCP, output protection
**Plain:** Copy-protection and platform rules can stop protected videos from being sent wirelessly to another screen. Mirroring to a TV or stick that isn't approved may be blocked.
**Simple:** You try to beam a paid movie from your phone to a friend's cheap TV stick. The TV just shows an error.

### watermarking (forensic watermarking)
**Meaning:** Embedding a per-session or per-user identifier into media so leaks can be traced to a viewer.
**Usage:** "Forensic watermarking puts a viewer ID in every frame invisibly."
**Related:** session watermark, leak tracing
**Plain:** A hidden code unique to a viewer or viewing session is woven into the video. If a copy leaks, the code inside it points back to the viewer who watched it.
**Simple:** Every guest's copy of a secret recipe has one tiny, different misspelling. When a copy shows up online, the misspelling reveals who shared it.

### session-based watermark
**Meaning:** A watermark unique to one playback session, applied at encode or edge for leak attribution.
**Usage:** "Session-based watermarking makes every pirated copy traceable."
**Related:** forensic watermarking, A/B watermarking
**Plain:** A hidden mark unique to one single playback session is added, either when the video is prepared or at the server delivering it. A leaked copy can then be traced to that session.
**Simple:** Each time anyone presses play, the film gets a fresh invisible stamp, like a ticket number, so a leaked copy points to that exact viewing.

### A/B segment watermarking
**Meaning:** Two differently watermarked variants of each segment swapped per session at the edge.
**Usage:** "A/B segment watermarking personalises video at CDN scale cheaply."
**Related:** session watermark, edge personalisation
**Plain:** Each short piece of a video is prepared in two versions with different hidden marks. The delivery server picks A or B for each piece per viewer, so the sequence of picks forms a unique pattern.
**Simple:** A puzzle has two slightly different versions of every piece. Each buyer gets a unique mix, so a copied puzzle reveals whose box it came from.

### robust watermark vs fragile watermark
**Meaning:** Robust marks survive re-encoding and capture; fragile marks vanish if content is altered.
**Usage:** "Robust watermarks survive a camcorder in a cinema; fragile ones would not."
**Related:** forensic watermarking, tamper detection
**Plain:** A robust hidden mark survives the video being re-compressed or filmed off a screen. A fragile mark disappears as soon as the content is changed at all.
**Simple:** Someone films a movie off a cinema screen. One hidden stamp still shows in the shaky copy; a delicate second stamp has vanished.

### visible watermark / overlay
**Meaning:** A persistent on-screen logo or identifier, deterrent rather than forensic.
**Usage:** "A visible watermark deters casual sharing but annoys paying viewers."
**Related:** forensic watermarking, letterboxing concerns
**Plain:** A logo or name stays on screen the whole time a video plays. Its job is to discourage sharing, not to secretly trace who leaked a copy.
**Simple:** A preview video has a big logo across the corner the whole time, so few people bother passing it around.

### DRM certificate (device / app certificate)
**Meaning:** A credential proving a player or app instance is genuine, presented to the licence server.
**Usage:** "An expired DRM certificate blocks FairPlay playback service-wide."
**Related:** FairPlay, provisioning
**Plain:** A digital ID card that proves a player or app copy is genuine. The app shows it to the server that grants viewing permission before protected video can play.
**Simple:** A movie app shows its ID card at the ticket desk. A fake app with no card gets turned away, and nothing plays.

### provisioning (DRM provisioning)
**Meaning:** Initial registration of a device or CDM with a DRM system, exchanging certificates.
**Usage:** "First playback is slow because CDM provisioning happens then."
**Related:** certificate, CDM
**Plain:** The first-time registration of a device, or its video-unlocking software, with a copy-protection service. They exchange digital ID cards so later requests to watch protected video are trusted.
**Simple:** The first time a new phone plays a paid movie, it signs up and gets its membership card, so that first start takes a bit longer.

### device binding
**Meaning:** Tying licences or downloads to a specific device so they cannot be freely copied.
**Usage:** "Device binding is why downloads need the same handset to play."
**Related:** persistent licence, entitlement
**Plain:** Viewing rights or downloads are tied to one specific device. Copying the file to another device doesn't help, because the permission only unlocks it on the original.
**Simple:** You download a show on your tablet, then copy the file to your laptop. The laptop refuses to play it.

### concurrent stream limits
**Meaning:** DRM or account rules capping simultaneous plays per subscription.
**Usage:** "Concurrent stream limits are enforced at licence issuance."
**Related:** entitlement, licence server
**Plain:** Account or copy-protection rules cap how many videos one subscription can play at the same moment. Once the cap is reached, a new play is refused.
**Simple:** Four family members watch on one account. When a fifth presses play, the app says too many screens are in use.

### geo-restriction / geo-blocking (DRM context)
**Meaning:** Licence rules denying playback outside licensed territories, checked via IP and account signals.
**Usage:** "Geo-restriction is enforced before the licence server issues keys."
**Related:** entitlement, territory rights
**Plain:** Viewing rules refuse playback outside the countries where a video is licensed. The service checks where you seem to be, using your internet address and account details, before granting permission.
**Simple:** On holiday abroad, you open your streaming app and a favorite show says it isn't available in this country.

### territory rights
**Meaning:** Geographic licensing boundaries for content that the platform must honour technically.
**Usage:** "Territory rights decide which catalogue a viewer even sees."
**Related:** geo-restriction, entitlement
**Plain:** Content is licensed separately for different regions. The platform must enforce those boundaries in its software, so each region only gets the titles it has rights to.
**Simple:** Two friends in different countries open the same app, and each sees a different list of movies.

### studio DRM requirements (MPAA / studio security)
**Meaning:** The content-owner security mandates (DRM levels, domain limits, watermarking) for premium releases.
**Usage:** "Studio DRM requirements dictate the 4K gating matrix."
**Related:** Widevine L1, HDCP, watermarking
**Plain:** Film and TV owners set security conditions before releasing premium titles, such as required protection levels, limits on linked devices, and hidden tracing marks. Platforms must meet them to offer those titles.
**Simple:** A studio hands over its newest film only after the app proves it has every required lock: approved devices, a device limit, hidden stamps.

### domain (DRM domain)
**Meaning:** A group of devices sharing rights under one account on some DRM systems, e.g. PlayReady domains.
**Usage:** "Register the TV in the domain so downloads play in the living room."
**Related:** PlayReady, device binding
**Plain:** On some copy-protection systems, several devices are grouped under one account and share the same viewing rights. Content allowed for the group plays on any device in it.
**Simple:** You add your living room TV to the family group, and the movie downloaded on your phone now plays there too.

### revocation
**Meaning:** Invalidating compromised device certificates or keys so they can no longer obtain licences.
**Usage:** "Revocation lists are how a leaked CDM key gets killed."
**Related:** certificate, robust key rotation
**Plain:** When a device's digital ID or keys are stolen or broken, the service cancels them. After that, that device can no longer get permission to play protected content.
**Simple:** A hotel cancels a key card that was copied. The copy still looks the same but no longer opens any door.

### robust key rotation
**Meaning:** Changing content keys and certificates on a schedule or after compromise to limit exposure.
**Usage:** "Rotate keys per release window, not per title, to balance cost."
**Related:** revocation, content key
**Plain:** The secret keys that lock videos, and the digital IDs around them, are replaced on a schedule or after a leak. A stolen key then only unlocks a limited amount of content.
**Simple:** An office changes its door code regularly. Someone who learned an old code finds it no longer opens the door.

### licence proxy / key server concepts
**Meaning:** Intermediary services translating player requests into DRM-vendor licence exchanges.
**Usage:** "The licence proxy hides vendor quirks behind one endpoint."
**Related:** license server, multi-DRM
**Plain:** A middle service sits between the video player and a copy-protection company's permission server. It translates the player's requests into each company's own format and passes the answers back.
**Simple:** A hotel concierge takes your request in plain words and calls the right ticket office in each country's own language for you.

### DRM error codes (player handling)
**Meaning:** Normalised errors from CDM/licence failures that players map to user messages and telemetry.
**Usage:** "Map DRM error codes carefully or users see hex gibberish."
**Related:** EME, telemetry
**Plain:** When unlocking protected video fails, the different failures are turned into a standard set of codes. The player maps each to a clear message for the viewer and records it for developers.
**Simple:** Instead of showing 'Error 0x8004', a movie app says 'This device can't play this title' and quietly notes the problem for its makers.

### ClearKey (org.w3.clearkey)
**Meaning:** A simple key system that browsers supporting encrypted media have to include. The decryption key is handed to the player in the open, so it is useful for testing the encryption pipeline but does not protect content.
**Usage:** "ClearKey is perfect for CI tests and useless for protecting content."
**Related:** DRM, EME, Widevine, CENC
**Plain:** ClearKey is a simple open copy-protection method where the raw unlocking key is handed straight to the player. Since it hides nothing, it is meant only for tests and demos.
**Simple:** A practice safe has its combination taped on the front. Great for learning how safes open, useless for guarding valuables.

### test stream / DRM test vectors
**Meaning:** Public or internal reference streams exercising each DRM path end-to-end.
**Usage:** "Run DRM test vectors in CI before every player release."
**Related:** ClearKey, QA
**Plain:** Reference videos, public or in-house, built to go through every copy-protection path from start to finish. Developers play them to check each unlocking route still works.
**Simple:** Before releasing a new player, a team plays a set of sample locked videos, one for each lock type, and checks each one opens.

### secure player / SDK player
**Meaning:** A hardened player component integrating EME/native DRM, ads and analytics under one API.
**Usage:** "The secure player SDK handles licences so apps do not each reinvent EME."
**Related:** EME, CDM
**Plain:** A ready-made, hardened video player component that apps can build in. It handles copy-protection unlocking, ads and viewing statistics behind one shared set of commands.
**Simple:** Instead of each app building its own movie player with locks and ads, they all plug in one sturdy ready-made player.

### native player DRM (AVPlayer/ExoPlayer class)
**Meaning:** Platform media frameworks (Apple AVFoundation, Android ExoPlayer/Media3 class) with built-in DRM.
**Usage:** "Native player DRM integration differs per platform; budget for it."
**Related:** FairPlay, Widevine, EME
**Plain:** The video-playing tools built into phone and computer platforms, such as Apple's and Android's, come with their own copy-protection support, so apps don't write the unlocking themselves.
**Simple:** An iPhone app and an Android app both play the same paid show, each using the phone's own built-in movie player.

### protected content / premium content
**Meaning:** Content whose owners require DRM, HDCP or watermarking before distribution.
**Usage:** "Premium content triggers the full studio security checklist."
**Related:** studio DRM requirements, content encryption
**Plain:** Videos whose owners demand copy protection, scrambled screen connections or hidden tracing marks before they may be distributed. Without those protections in place, a platform can't offer them.
**Simple:** A brand-new blockbuster arrives with a list of required locks, while a free cooking clip can go out as is.

### DRM-free content
**Meaning:** Content intentionally served without encryption or licensing, common for previews and public media.
**Usage:** "Trailers are DRM-free so they embed anywhere."
**Related:** ClearKey, preview streams
**Plain:** Content deliberately sent out without locking or viewing permissions. Anyone with the file can play it, which suits previews and public videos.
**Simple:** A movie trailer can be dropped onto any website and plays right away, with no sign-in or unlocking needed.

### licence acquisition latency
**Meaning:** Delay spent exchanging messages with the license server before playback can start.
**Usage:** "Pre-fetching licences during buffering hides acquisition latency."
**Related:** start-up latency, license server
**Plain:** The waiting time spent exchanging messages with the server that grants viewing permission. Protected video can't start playing until this exchange finishes.
**Simple:** You press play and watch a spinner while the app asks the movie service for permission; only then does the film begin.

### key ladder / key hierarchy
**Meaning:** Layered keys where device keys unwrap licence keys that unwrap content keys.
**Usage:** "The key ladder keeps plaintext keys in hardware at every rung."
**Related:** content key, CDM
**Plain:** Keys are stacked in layers. A key built into the device unlocks the permission's key, which in turn unlocks the key that opens the actual video.
**Simple:** A key on your keyring opens a lockbox holding a second key, which opens a drawer holding the key to the movie safe.

### content protection in manifests
**Meaning:** Manifest signalling (PSSH, SAMPLE-AES,FairPlay SKD URIs) telling players how content is protected.
**Usage:** "If content protection signalling mismatches the files, playback never starts."
**Related:** PSSH, manifest
**Plain:** The playlist file that tells a player where the video pieces are also states how they are locked and where to fetch keys. The player reads this to know how to unlock playback.
**Simple:** A video's table of contents includes a note: 'Chapters are locked; get the key at this desk.' The player follows it before starting.

### SAMPLE-AES / fairplay SKD URI
**Meaning:** Legacy per-sample AES signalling used by FairPlay HLS key delivery.
**Usage:** "Old HLS packages used SAMPLE-AES with SKD URIs for keys."
**Related:** FairPlay, CENC historical path
**Plain:** An older method in Apple's FairPlay streaming where each small chunk of audio or video is locked separately, and the playlist gives a special address for fetching the key.
**Simple:** In an old photo album, every single picture has its own little lock, and a note in the front says where to pick up keys.

### encryption in transit for licences
**Meaning:** TLS and certificate pinning protecting licence exchanges between player and server.
**Usage:** "Licence traffic must be TLS-pinned; keys are the crown jewels."
**Related:** license server, TLS
**Plain:** Messages between the player and the permission server travel over an encrypted connection. The player also checks it's talking to the exact expected server, so keys can't be intercepted or faked.
**Simple:** The app passes the movie key through a sealed tube, but only after checking the other end carries the exact expected stamp.

### HTMLMediaElement (video element, <video>)
**Meaning:** The browser DOM interface behind the video and audio elements, providing playback controls, events, buffering state and properties like currentTime. Web players attach Media Source Extensions and EME to it for adaptive and protected streaming.
**Usage:** "Listen for the waiting event on the HTMLMediaElement to measure rebuffering."
**Related:** MSE (Media Source Extensions), EME (Encrypted Media Extensions), video player, DOM
**Plain:** The built-in part of a web browser that plays video and sound on a web page, with play, pause and seek controls.
**Simple:** The built-in TV screen in a hotel room: every channel box plugs into it.

### seeking (seek, frame-accurate seek)
**Meaning:** Jumping to a different playback position in media. A player usually decodes from the nearest preceding keyframe; frame-accurate seeking then decodes forward to the exact frame, so long keyframe intervals make seeks slower.
**Usage:** "Seeking lands two seconds early because we snap to the keyframe instead of decoding forward."
**Related:** keyframe interval, keyframe, trick-play, video player
**Plain:** Skipping to a different point in a video or song, such as dragging the progress bar.
**Simple:** Flipping a book to chapter 7 instead of reading from the first page.

### video player (media player, player SDK)
**Meaning:** The client component that loads manifests, chooses renditions with adaptive bitrate logic, fetches segments, handles DRM, decodes and renders audio and video, and reports playback metrics. Examples include browser players built on MSE and native player SDKs.
**Usage:** "The player SDK reports startup time per session, so we can see the regression after the CDN change."
**Related:** ABR client (player logic), HTMLMediaElement, playback buffer (player buffer), DRM
**Plain:** The software in an app or web page that fetches a video, picks the best quality for your connection and plays it on screen.
**Simple:** A jukebox that finds the record, picks the right speed and plays it through the speakers.

### autoplay policy (muted autoplay)
**Meaning:** Browser rules that block media from playing automatically with sound unless the user has interacted with the page or the site meets engagement criteria. Muted autoplay is generally allowed, so players start muted and offer an unmute button.
**Usage:** "play() rejected because of the autoplay policy; start muted and show a tap-to-unmute badge."
**Related:** video player (media player, player SDK), Media Session API (lock screen and media keys controls), user gesture
**Plain:** Browsers stop videos from playing sound by themselves when a page opens. Videos may start silently, and sound comes on once the person taps or clicks.
**Simple:** Like a shop video wall playing silently until you press a button to hear the sound.

### continue watching (resume position)
**Meaning:** A feature that stores a viewer's playback position and progress so they can resume a title later, often on another device. Players report position periodically to a backend, and the home screen shows a row of unfinished titles.
**Usage:** "Send a heartbeat every 30 seconds so continue watching is accurate across TV and phone."
**Related:** video player (media player, player SDK), playback session, heartbeat
**Plain:** The app remembers where you stopped a show so you can pick up at the same moment later, even on a different device.
**Simple:** Like a bookmark that moves with you from the paper book to the e-reader, opening exactly where you stopped.

### player state machine (loading, playing, buffering, ended)
**Meaning:** The set of states a media player can be in, such as idle, loading, playing, paused, buffering, seeking, ended and error, and the allowed transitions between them. UIs and analytics react to these state change events.
**Usage:** "Fire the rebuffer metric only on the playing-to-buffering transition in the player state machine."
**Related:** finite state machine (FSM), video player (media player, player SDK), rebuffering (stalling)
**Plain:** A video player is always in one clear situation, like loading, playing, paused or waiting for data, and moves between them by fixed rules.
**Simple:** Like a traffic light that is always red, yellow or green and only changes in a set order.

### SourceBuffer (MSE buffer management)
**Meaning:** The Media Source Extensions object a web player appends media segments into for one track type. The player monitors its buffered time ranges, waits for updateend between appends, and removes old data to avoid quota errors.
**Usage:** "We hit QuotaExceededError because nobody called remove() on the SourceBuffer for content behind the playhead."
**Related:** MSE (Media Source Extensions), fragmented MP4 (fMP4), video player (media player, player SDK)
**Plain:** The holding area in a web page's video player where downloaded chunks of video are placed before they play, and cleared out after.
**Simple:** Like a conveyor belt of sushi plates: the kitchen keeps adding plates ahead and clears empty ones behind you.

### WebCodecs
**Meaning:** A browser API that gives JavaScript low-level access to the browser's hardware and software video and audio encoders and decoders, frame by frame. It suits video editors, cloud gaming and custom streaming that need more control than a video element.
**Usage:** "Decode the frames with WebCodecs and draw them to a canvas so we control latency ourselves."
**Related:** codec (coder-decoder), MSE (Media Source Extensions), WebTransport, cloud gaming (game streaming)
**Plain:** A way for web pages to compress and uncompress video and sound one picture at a time, using the same machinery the browser uses itself.
**Simple:** Like getting into the kitchen yourself instead of ordering from the menu: you handle each ingredient directly.

### video fingerprinting (perceptual hashing, content matching)
**Meaning:** Identifying audio or video by computing compact perceptual fingerprints that stay similar after re-encoding, cropping or speed changes, then matching them against a reference database. Platforms use it to detect copyrighted or banned uploads.
**Usage:** "The upload was flagged within seconds because its audio fingerprint matched the label's reference track."
**Related:** hash function, Content moderation (moderation API), DRM (digital rights management)
**Plain:** A way to recognise a video or song by a short summary of how it looks and sounds, even if it was compressed, cropped or slightly changed.
**Simple:** Like recognising a friend's face in a blurry photo; the details change, but the overall features still match.

### Media Capabilities API (decoding support detection)
**Meaning:** A browser API that reports whether a given codec, resolution, frame rate and bitrate configuration is supported, and whether it will play smoothly and power-efficiently. Players use it to choose renditions better than canPlayType.
**Usage:** "Ask the Media Capabilities API before offering the 4K AV1 rendition; it reports the decode isn't power-efficient here."
**Related:** codecs string (RFC 6381 codec identifiers), adaptive streaming (ABR streaming), WebCodecs
**Plain:** A question a web page can ask the browser: can this device play this kind of video smoothly and without draining the battery?
**Simple:** Like asking a car rental desk whether the car handles mountain roads before booking it for a ski trip.

### Media Session API (lock screen and media keys controls)
**Meaning:** A browser API that publishes metadata such as title, artist and artwork for playing media and handles actions like play, pause, seek and next track. It connects web players to lock screens, notifications and hardware media keys.
**Usage:** "Set the Media Session metadata so the podcast title and artwork show on the phone's lock screen."
**Related:** video player (media player, player SDK), autoplay policy (muted autoplay), playback controls
**Plain:** Lets a website's music or video player show its title and picture on the phone's lock screen and respond to the keyboard's play and skip buttons.
**Simple:** You press the pause key on your keyboard and the song playing in a browser tab stops, with its cover shown on screen.

### playback rate (playback speed)
**Meaning:** The speed multiplier at which media plays, such as 0.5x or 2x. Players change it with a property like playbackRate and usually apply pitch correction so faster or slower speech keeps a natural voice.
**Usage:** "Cap playback rate at 2x on low-end devices; the audio time-stretching chokes beyond that."
**Related:** video player (media player, player SDK), time stretching, audio/video sync
**Plain:** How fast a video or recording plays compared to normal. Speeding up or slowing down usually keeps voices sounding natural instead of high or deep.
**Simple:** Listening to a podcast at 1.5x speed: you finish sooner, but the host doesn't sound like a cartoon chipmunk.

### hls.js
**Meaning:** An open-source JavaScript library that plays HLS in browsers by fetching segments and feeding them to Media Source Extensions. It is needed where the video element cannot play HLS itself.
**Usage:** "Use native HLS where it's reliable and fall back to hls.js everywhere else."
**Related:** HLS, MSE, Shaka Player, SourceBuffer
**Plain:** A helper that lets a web page play a common type of streamed video when the browser cannot do it alone.
**Simple:** An interpreter who whispers the film's dialogue to a viewer who does not know the language.

### Shaka Player
**Meaning:** An open-source JavaScript player library for adaptive streaming that supports DASH and HLS, DRM through EME and offline storage. It is often chosen when a web app needs protected content.
**Usage:** "Configure the Widevine license URL in Shaka Player and log its error codes."
**Related:** hls.js, DASH, EME, Widevine
**Plain:** Ready-made code for playing streamed videos on a website, including protected films.
**Simple:** Buying a complete engine for your car instead of casting the pistons yourself.

### VLC (libVLC)
**Meaning:** A free, open-source media player from VideoLAN with built-in support for a wide range of formats and network streams. Its engine, libVLC, can be embedded in applications.
**Usage:** "If VLC plays the stream but our app doesn't, the problem is in our player, not the encoder."
**Related:** FFmpeg, video player, RTSP
**Plain:** A free player that opens almost any video or sound file.
**Simple:** A master key ring that fits nearly every door in the building.

### yt-dlp (youtube-dl fork)
**Meaning:** An open-source command-line tool, forked from youtube-dl, that extracts and downloads media from many websites and can merge separate streams with FFmpeg. It breaks when sites change, and terms of service and copyright still apply.
**Usage:** "Pin and regularly update yt-dlp, extractors break whenever a site changes."
**Related:** FFmpeg, muxing, HLS
**Plain:** A tool that saves videos from websites to your computer. You still need the right to do so.
**Simple:** A video recorder for the web that needs a new manual whenever a channel changes its signal.

### self-hosted media server (Plex, Jellyfin, Emby)
**Meaning:** Software that organises a personal library of films, shows and music and streams it to apps on other devices. When a device cannot play a file directly, the server transcodes it live, which demands far more processing power.
**Usage:** "Jellyfin is transcoding because the TV can't decode that subtitle format, so convert the subtitles."
**Related:** transcoding, transmuxing, hardware encoding
**Plain:** Your own small streaming service at home, using films and music you already have.
**Simple:** A private cinema in the cellar that sends each film to whichever room asks for it.

### playback controls
**Meaning:** The player interface for play and pause, volume, the timeline, captions, quality and fullscreen. Custom controls must work with keyboard, touch and screen readers, and hide during playback without becoming hard to bring back.
**Usage:** "Our custom playback controls can't be reached with Tab, fix that before launch."
**Related:** scrubbing, quality selector (quality menu), subtitle and audio menu, fullscreen mode (Fullscreen API)
**Plain:** The buttons and bar you use to run a video: play, pause, sound and jumping around.
**Simple:** The buttons on an old tape recorder, moved onto the screen.

### scrubbing
**Meaning:** Dragging the playhead along a player timeline to find a moment, ideally with preview pictures following. Smoothness depends on keyframe spacing and what is buffered, so players often show thumbnail sprites and seek properly only on release.
**Usage:** "Scrubbing is laggy because keyframes are ten seconds apart."
**Related:** contact sheet, playback controls, buffer (media buffer)
**Plain:** Sliding the little dot on the video bar back and forth to find the part you want.
**Simple:** Flicking through a book's pages with your thumb until the picture you remember flashes by.

### fullscreen mode (Fullscreen API)
**Meaning:** Showing the player across the whole screen. Web code calls requestFullscreen on the player container, after a user gesture, to keep custom controls. Phone browsers differ, and iPhone Safari has long favored its native fullscreen video player.
**Usage:** "Our overlay vanishes in fullscreen on iPhone because the system player takes over."
**Related:** playback controls, picture-in-picture (PiP), embed (embedded player)
**Plain:** Making the video fill your whole screen, hiding everything else.
**Simple:** Stepping up to a window until you see only the view and none of the room.

### picture-in-picture (PiP)
**Meaning:** A small floating video window that keeps playing on top while the viewer uses other apps or pages. Browsers offer it for video elements through the Picture-in-Picture API, and mobile apps must opt in and supply controls.
**Usage:** "Pause analytics counts PiP viewers as gone, but they're still watching."
**Related:** fullscreen mode (Fullscreen API), playback controls, facecam
**Plain:** The video shrinks into a little window in the corner so you can keep watching while doing something else.
**Simple:** A small TV on the kitchen counter that you glance at while cooking.

### subtitle and audio menu
**Meaning:** The player control listing available caption tracks, audio languages and audio description. It reads the tracks declared in the manifest, needs clear language labels and should remember the viewer's choice across episodes.
**Usage:** "The subtitle and audio menu shows 'und' twice, set language and name on those tracks."
**Related:** EXT-X-MEDIA, SDH (subtitles for the deaf and hard of hearing), playback controls
**Plain:** The menu where you pick the spoken language and whether text appears on screen.
**Simple:** The language buttons on a museum audio guide, plus a switch for the written version.

### skip intro and next episode markers
**Meaning:** Time ranges attached to an episode that tell the player where the opening, recap and closing credits begin and end, so it can offer skip or next buttons. They are set by hand or detected from repeating audio and picture.
**Usage:** "The skip intro button shows up mid-scene, the markers are from the old cut."
**Related:** metadata (media metadata), playback controls, timestamp
**Plain:** Hidden time notes that tell the app when to show "Skip intro" or "Next episode".
**Simple:** Bookmarks slipped into a book where the preface ends and where the next chapter starts.

### preload attribute (none, metadata, auto)
**Meaning:** An HTML attribute on video and audio that hints how much to fetch before play: nothing, just information such as duration and size, or as much as the browser likes. Browsers may ignore it, especially on mobile data.
**Usage:** "Set preload=\"none\" on that list, ten videos are downloading before anyone clicks."
**Related:** time to first frame (TTFF), poster frame (video poster), data saver mode
**Plain:** A hint telling the web browser whether to start fetching a video before you ask to watch it.
**Simple:** Telling a waiter: bring nothing yet, just the menu, or start cooking now.

### NotAllowedError (play() failed)
**Meaning:** The error with which the promise from video.play() is rejected when the browser's autoplay rules block it, typically sound without a prior user gesture. Code should catch it and show a play button or retry muted.
**Usage:** "play() threw NotAllowedError, start muted and offer an unmute button."
**Related:** NotSupportedError (no supported source), MediaError codes, playback controls
**Plain:** The browser refused to start a video with sound because you hadn't clicked anything yet.
**Simple:** A library rule: no radio may switch itself on. Someone has to press the button.

### NotSupportedError (no supported source)
**Meaning:** The rejection from play() when the element has no source it can use, because of an unsupported codec or container, a wrong MIME type, a broken URL or an error page returned instead of media.
**Usage:** "NotSupportedError on Firefox only, check which codecs that file actually has."
**Related:** canPlayType and isTypeSupported, source element and type attribute, format not supported (unsupported codec)
**Plain:** The browser tried to play and found nothing it is able to open.
**Simple:** You put a disc in the player and it says it can't read any of it, whether the disc is wrong or empty.

### MediaError codes
**Meaning:** The numeric code on a media element's error property: 1 aborted by the user, 2 network failure, 3 decoding failure and 4 source not supported. The accompanying message text differs between browsers, so log both with the source URL.
**Usage:** "We get MediaError code 3 on a handful of files, so it's decoding, not the CDN."
**Related:** NotSupportedError (no supported source), NotAllowedError (play() failed), streaming analytics
**Plain:** A short number the browser gives to say what kind of thing went wrong with a video.
**Simple:** Warning lights in a car: one for fuel, one for the engine, so you know where to look first.

### source element and type attribute
**Meaning:** Child source elements let one video or audio tag list several files, and the browser takes the first it thinks it can play. A type with MIME type and codecs string lets it skip unplayable ones without downloading them.
**Usage:** "List the AV1 source first with its codecs in type, then the H.264 fallback."
**Related:** canPlayType and isTypeSupported, NotSupportedError (no supported source), MIME type for streaming (application/vnd.apple.mpegurl)
**Plain:** A web page can offer the same video in several formats, and the browser picks one it understands.
**Simple:** A leaflet rack with several languages: you take the first one you can read.

### canPlayType and isTypeSupported
**Meaning:** Two capability checks. canPlayType on a media element answers "probably", "maybe" or an empty string for a MIME type. MediaSource.isTypeSupported returns true or false for feeding that type through Media Source Extensions. Include the codecs string for a useful answer.
**Usage:** "Call isTypeSupported with the full codec string before picking the HEVC ladder."
**Related:** source element and type attribute, NotSupportedError (no supported source), HLS support in browsers (native HLS)
**Plain:** Questions a web page can ask the browser: "can you play this kind of video?"
**Simple:** Asking a guest about food before cooking: "yes", "I think so" or a silent shake of the head.

### QuotaExceededError (SourceBuffer full)
**Meaning:** The exception from appendBuffer when the browser's memory allowance for a SourceBuffer is used up. Players remove already watched ranges and limit how far ahead they buffer, which matters most at high bitrates and on TVs.
**Usage:** "On 4K the TV throws QuotaExceededError, trim the back buffer more aggressively."
**Related:** buffer (media buffer), smart TV app (Tizen, webOS), dash.js
**Plain:** The browser's holding space for upcoming video is full, and old pieces must be cleared out before more fit.
**Simple:** A dish rack with no free slot: put away the dry plates before adding wet ones.

### HLS support in browsers (native HLS)
**Meaning:** Safari and Apple platforms play HLS playlists directly in a video element. Browsers without native support need a JavaScript player such as hls.js on top of Media Source Extensions. Native support has been spreading, so detect the capability instead of guessing from the browser name.
**Usage:** "Use native HLS where canPlayType says yes and load hls.js only elsewhere."
**Related:** canPlayType and isTypeSupported, Video.js, CORS for video (cross-origin segments)
**Plain:** HLS, HTTP Live Streaming, is a common way of sending video. Some browsers understand it on their own, others need a helper script.
**Simple:** Some phones open a file type out of the box, others need you to add a small app first.

### Video.js
**Meaning:** A long-standing open-source JavaScript web video player that wraps the video element with its own skin and controls, supports HLS and DASH streaming and can be extended with plugins for ads, analytics and quality menus.
**Usage:** "We're on Video.js, so add the quality menu with a plugin instead of writing it."
**Related:** dash.js, Plyr and Vidstack, playback controls
**Plain:** A free ready-made video player that website builders drop into their pages and customize.
**Simple:** A flat-pack kitchen: the main units are done, and you bolt on the extras you want.

### dash.js
**Meaning:** The open-source JavaScript player developed by the DASH Industry Forum, now part of the SVTA, as a reference implementation for playing MPEG-DASH through Media Source Extensions, including adaptive bitrate logic, DRM and low-latency live.
**Usage:** "Reproduce it in the dash.js reference player to see whether the bug is ours or in the manifest."
**Related:** Video.js, SegmentTemplate ($Number$ and $Time$), QuotaExceededError (SourceBuffer full)
**Plain:** A free script that lets web pages play video sent in the DASH format, which adjusts quality as you watch.
**Simple:** An official sample machine built to the standard: if your tape fails there too, suspect the tape.

### Plyr and Vidstack
**Meaning:** Web player libraries centered on a clean, themeable and accessible interface over HTML video, audio and embeds. Plyr is a lightweight skin over the native element, and Vidstack offers components for building custom player layouts. Streaming formats rely on libraries such as hls.js.
**Usage:** "Design wants a custom look, try Vidstack components before building controls from scratch."
**Related:** Video.js, playback controls, embed (embedded player)
**Plain:** Free building kits that give a website's video player a tidy, consistent look.
**Simple:** A new faceplate for a car radio: same radio underneath, nicer buttons on top.

### mpv
**Meaning:** A free command line based media player with high-quality video output, FFmpeg decoding, detailed configuration and scripting in Lua or JavaScript. Developers use it to test streams and inspect stats, and other apps embed it through libmpv.
**Usage:** "Open the playlist URL in mpv and press i to see the codec and dropped frames."
**Related:** ffplay, subtitle formats (SRT, VTT, ASS), decoder
**Plain:** A small, very adjustable video player that people who like to tinker are fond of.
**Simple:** A manual camera: not many buttons on show, but nearly everything can be set the way you like.

### Chromecast and Google Cast
**Meaning:** Google's system for playing media on a TV or speaker from a phone or browser. The sender passes a request to a receiver app on the device, which loads the stream itself, so URLs, tokens, codecs and CORS must work from there.
**Usage:** "Casting fails because the signed URL is locked to the phone's IP address."
**Related:** AirPlay, DLNA, token (playback token), CORS for video (cross-origin segments)
**Plain:** You tap a button on your phone and the TV plays the video, fetching it on its own while the phone acts as remote.
**Simple:** You don't carry the pizza to your friend, you phone in the order and it is delivered straight to their door.

### AirPlay
**Meaning:** Apple's protocol for sending video, audio or a screen mirror to Apple TV, speakers and compatible TVs. With video, the receiver can often fetch the stream itself. Web and app players must allow it and test DRM and subtitles there.
**Usage:** "AirPlay shows audio only, check how the player sets up the protected stream."
**Related:** Chromecast and Google Cast, HLS support in browsers (native HLS), set-top box (streaming stick)
**Plain:** Apple's way of throwing what's on your phone or computer onto a TV or speaker without a cable.
**Simple:** Passing the song from your headphones to the living room stereo with one tap.

### DLNA
**Meaning:** An older home network standard, built on UPnP, for devices to discover media servers and play their files on TVs and consoles. Format support varies a lot between devices, so servers often transcode. Its certification body has since wound down.
**Usage:** "The TV sees the DLNA server but refuses the MKV, enable transcoding."
**Related:** Chromecast and Google Cast, AirPlay, format not supported (unsupported codec)
**Plain:** A way for gadgets on your home network to find each other's videos and music. It stands for Digital Living Network Alliance.
**Simple:** A shared shelf at home that the TV can browse, though it may not be able to read every book on it.

### smart TV app (Tizen, webOS)
**Meaning:** A streaming app running on the TV itself, on Samsung's Tizen, LG's webOS and similar systems, usually as a web app. Older models have old browser engines, little memory, remote-only navigation and their own DRM and codec limits.
**Usage:** "The smart TV app crashes on older webOS sets, transpile further down and shrink the buffer."
**Related:** set-top box (streaming stick), QuotaExceededError (SourceBuffer full), HbbTV
**Plain:** The video app that lives inside a television. Older TVs are slow and need extra care.
**Simple:** Cooking in a tiny old kitchen: the dish is possible, but not everything fits on the counter at once.

### set-top box (streaming stick)
**Meaning:** A separate device plugged into a TV to add streaming apps, such as a Roku or Fire TV stick or an operator's box. Each platform has its own SDK, certification rules, remote input and hardware decoding limits.
**Usage:** "It works in the browser, but the streaming stick needs its own build and store review."
**Related:** smart TV app (Tizen, webOS), HDMI-CEC, Chromecast and Google Cast
**Plain:** A small gadget you plug into a TV so it can play online video.
**Simple:** Adding a new brain to an old TV through one of its sockets.

### HbbTV
**Meaning:** Hybrid Broadcast Broadband TV, a standard common in Europe that lets a broadcast channel launch web-based apps on the TV, often from the red button, for catch-up video, extra information or targeted ads over the internet.
**Usage:** "The HbbTV app has to start from a signal in the broadcast and survive a very old browser engine."
**Related:** smart TV app (Tizen, webOS), FAST channel (free ad-supported streaming TV), set-top box (streaming stick)
**Plain:** A system that mixes normal TV with internet extras, often opened with the red button on the remote.
**Simple:** A magazine article with a code that takes you to the online video about it.

### media key errors (EME key status)
**Meaning:** States the browser's Encrypted Media Extensions report per decryption key, such as usable, expired, output-restricted or internal-error. A key that isn't usable stops or limits playback, so players watch keystatuseschange and renew licenses or drop to allowed renditions.
**Usage:** "The HD key reports output-restricted on that monitor, fall back to the SD rendition."
**Related:** HD only in some browsers (software DRM limits), token (playback token), MediaError codes
**Plain:** Messages saying why the digital key that unlocks a protected video isn't working, for example because it has run out.
**Simple:** A hotel key card flashing red: expired, wrong door or faulty, and each needs a different fix.

### HD only in some browsers (software DRM limits)
**Meaning:** Studios and services often restrict high resolutions to devices with hardware-backed DRM. Browsers that only have software protection, such as typical desktop Chrome or Firefox with Widevine L3, get a lower cap even on a fast connection and a sharp screen.
**Usage:** "It's not our encoder, that browser has software DRM so the license only unlocks the lower renditions."
**Related:** media key errors (EME key status), bitrate cap (quality cap), black screen with audio
**Plain:** Some browsers can't protect films well enough against copying, so services only give them a less sharp picture.
**Simple:** A museum lends the real painting only to halls with proper locks. Others get a smaller print.
