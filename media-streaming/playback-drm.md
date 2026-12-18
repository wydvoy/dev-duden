# Playback and DRM

### DRM (digital rights management)
**Meaning:** Technologies combining encryption, licences and device rules to control who can play content and how.
**Usage:** "DRM decides whether the 4K rung is even offered to this device."
**Related:** Widevine, FairPlay, PlayReady, license server

### license server (licence server)
**Meaning:** The service issuing decryption keys and usage rules to authorised players after entitlement checks.
**Usage:** "Playback died because the license server rejected the device certificate."
**Related:** DRM, entitlement, key delivery

### entitlement (rights check)
**Meaning:** Verifying a user or device is allowed to play a title, tier, or resolution before keys are issued.
**Usage:** "Entitlement says free tier, so the license server only unlocks SD."
**Related:** license server, subscription tier

### content key
**Meaning:** The symmetric key that actually scrambles media segments, delivered wrapped inside a licence.
**Usage:** "Rotate the content key per title and the whole catalogue stays safe."
**Related:** key rotation, CENC, encryption

### encryption key (track key)
**Meaning:** A per-track key used with CENC to encrypt samples in packaged media.
**Usage:** "Audio and video tracks each get their own encryption key."
**Related:** content key, CENC

### key ID (KID)
**Meaning:** An identifier naming which content key decrypts a track, carried in packaging metadata.
**Usage:** "The KID in the manifest tells the license server which key to send."
**Related:** content key, PSSH

### PSSH box (protection system specific header)
**Meaning:** MP4 metadata identifying the DRM system and the data needed to request a licence.
**Usage:** "Players scan PSSH boxes to discover which DRM systems a package supports."
**Related:** CENC, Widevine, FairPlay

### Widevine
**Meaning:** Google's DRM system dominant on Android, Chrome and many TVs, with security levels L1-L3.
**Usage:** "Widevine L1 is required before we unlock HD on Android TV."
**Related:** DRM, L1/L3, PlayReady

### Widevine L1 / L2 / L3
**Meaning:** Widevine security levels: L1 hardware-backed, L3 software-only, with L2 in between, gating resolution.
**Usage:** "L3 devices get SD only; that is the Widevine level doing its job."
**Related:** Widevine, security level, resolution gating

### FairPlay Streaming
**Meaning:** Apple's DRM system for HLS playback on Apple platforms, using FPS certificates and key requests.
**Usage:** "FairPlay needs an application certificate swapped at the key server."
**Related:** DRM, HLS, FPS

### FPS (FairPlay Streaming, legacy name)
**Meaning:** The older name for Apple's FairPlay DRM stack used in native and Safari players.
**Usage:** "Legacy FPS apps still need the certificate renewal path tested."
**Related:** FairPlay Streaming, certificate

### PlayReady
**Meaning:** Microsoft's DRM system used on Windows, Xbox and many smart TV platforms.
**Usage:** "PlayReady covers the Windows boxes in the fleet."
**Related:** DRM, Widevine, FairPlay

### multi-DRM
**Meaning:** Supporting several DRM systems so one catalogue plays on every platform family.
**Usage:** "Multi-DRM is table stakes for a global consumer service."
**Related:** CENC, Widevine, FairPlay, PlayReady

### CENC (common encryption)
**Meaning:** The ISO common scrambling scheme allowing one encrypted package to be licensed by multiple DRMs.
**Usage:** "CENC plus multi-DRM means encrypt once, license anywhere."
**Related:** multi-DRM packaging, content key

### CBCS (cipher-based content protection scheme)
**Meaning:** A newer CENC mode encrypting in blocks, required for FairPlay with modern codecs such as AV1.
**Usage:** "AV1 FairPlay needs CBCS mode in the packager."
**Related:** CENC, FairPlay, AV1

### EME (Encrypted Media Extensions)
**Meaning:** The W3C browser API letting web players load DRM modules, request licences and attach media keys.
**Usage:** "EME is how a browser page becomes a secure player."
**Related:** MSE, CDM, MediaKeySession

### MSE (Media Source Extensions)
**Meaning:** The browser API appending streaming segments to a media element, usually paired with EME.
**Usage:** "MSE feeds the segments; EME makes sure only licensed ones play."
**Related:** EME, source buffer

### CDM (content decryption module)
**Meaning:** The browser- or OS-provided DRM component that handles licences and decryption under EME.
**Usage:** "If the CDM is missing, EME throws before a single frame plays."
**Related:** EME, Widevine, codec support

### MediaKeySession
**Meaning:** An EME session object managing a licence exchange and the keys for a presentation.
**Usage:** "Expired MediaKeySessions are a classic cause of mid-title stops."
**Related:** EME, licence persistence

### persistent licence
**Meaning:** A DRM licence stored on device for offline playback within its rules window.
**Usage:** "Persistent licences expire after 30 days offline; warn travellers."
**Related:** offline playback, licence expiry

### licence duration / rental window
**Meaning:** Time-bound permission (e.g. 48 hours after first play) enforced by the licence and device clock.
**Usage:** "The rental window is enforced by the licence, not the manifest."
**Related:** persistent licence, entitlement

### offline playback (download to go)
**Meaning:** Playing downloaded, DRM-protected segments without a network connection under licence rules.
**Usage:** "Offline playback downloads encrypted segments plus a persistent licence."
**Related:** persistent licence, DRM

### secure video path / protected media path
**Meaning:** A hardware route from decryption to display that keeps plaintext frames out of general-purpose memory.
**Usage:** "HD requires the secure video path; simulators silently downgrade."
**Related:** L1, HDCP, hardware DRM

### HDCP (high-bandwidth digital content protection)
**Meaning:** Link encryption between source and display preventing perfect digital copies over HDMI/DisplayPort.
**Usage:** "An HDCP handshake failure turns 4K into a black screen."
**Related:** secure video path, HDMI, display output

### HDCP 2.x
**Meaning:** Modern HDCP versions required for premium 4K/HDR outputs on external displays.
**Usage:** "Chromecast-class dongles negotiate HDCP 2.2 for 4K casting."
**Related:** HDCP, output protection

### output protection (desired restrictions)
**Meaning:** Licence rules constraining outputs such as analogue ports, HDCP level, or mirroring.
**Usage:** "Output protection in the licence caps the TV output to HDCP 1.4."
**Related:** HDCP, licence rules

### analogue hole / analogue output restriction
**Meaning:** Limits on analogue audio/video outputs that could be captured without copy protection.
**Usage:** "Analogue video out is disabled by output protection on premium titles."
**Related:** output protection, HDCP

### screen capture protection (secure surface)
**Meaning:** OS mechanisms preventing screenshots or screen recording of protected video surfaces.
**Usage:** "Android FLAG_SECURE keeps DRM video out of screenshots."
**Related:** secure video path, Widevine

### AirPlay / casting restrictions
**Meaning:** DRM and platform rules limiting wireless mirroring of protected content to external displays.
**Usage:** "Casting restrictions block mirroring premium content to uncertified targets."
**Related:** HDCP, output protection

### watermarking (forensic watermarking)
**Meaning:** Embedding a per-session or per-user identifier into media so leaks can be traced to a viewer.
**Usage:** "Forensic watermarking puts a viewer ID in every frame invisibly."
**Related:** session watermark, leak tracing

### session-based watermark
**Meaning:** A watermark unique to one playback session, applied at encode or edge for leak attribution.
**Usage:** "Session-based watermarking makes every pirated copy traceable."
**Related:** forensic watermarking, A/B watermarking

### A/B segment watermarking
**Meaning:** Two differently watermarked variants of each segment swapped per session at the edge.
**Usage:** "A/B segment watermarking personalises video at CDN scale cheaply."
**Related:** session watermark, edge personalisation

### robust watermark vs fragile watermark
**Meaning:** Robust marks survive re-encoding and capture; fragile marks vanish if content is altered.
**Usage:** "Robust watermarks survive a camcorder in a cinema; fragile ones would not."
**Related:** forensic watermarking, tamper detection

### visible watermark / overlay
**Meaning:** A persistent on-screen logo or identifier, deterrent rather than forensic.
**Usage:** "A visible watermark deters casual sharing but annoys paying viewers."
**Related:** forensic watermarking, letterboxing concerns

### DRM certificate (device / app certificate)
**Meaning:** A credential proving a player or app instance is genuine, presented to the licence server.
**Usage:** "An expired DRM certificate blocks FairPlay playback service-wide."
**Related:** FairPlay, provisioning

### provisioning (DRM provisioning)
**Meaning:** Initial registration of a device or CDM with a DRM system, exchanging certificates.
**Usage:** "First playback is slow because CDM provisioning happens then."
**Related:** certificate, CDM

### device binding
**Meaning:** Tying licences or downloads to a specific device so they cannot be freely copied.
**Usage:** "Device binding is why downloads need the same handset to play."
**Related:** persistent licence, entitlement

### concurrent stream limits
**Meaning:** DRM or account rules capping simultaneous plays per subscription.
**Usage:** "Concurrent stream limits are enforced at licence issuance."
**Related:** entitlement, licence server

### geo-restriction / geo-blocking (DRM context)
**Meaning:** Licence rules denying playback outside licensed territories, checked via IP and account signals.
**Usage:** "Geo-restriction is enforced before the licence server issues keys."
**Related:** entitlement, territory rights

### territory rights
**Meaning:** Geographic licensing boundaries for content that the platform must honour technically.
**Usage:** "Territory rights decide which catalogue a viewer even sees."
**Related:** geo-restriction, entitlement

### studio DRM requirements (MPAA / studio security)
**Meaning:** The content-owner security mandates (DRM levels, domain limits, watermarking) for premium releases.
**Usage:** "Studio DRM requirements dictate the 4K gating matrix."
**Related:** Widevine L1, HDCP, watermarking

### domain (DRM domain)
**Meaning:** A group of devices sharing rights under one account on some DRM systems, e.g. PlayReady domains.
**Usage:** "Register the TV in the domain so downloads play in the living room."
**Related:** PlayReady, device binding

### revocation
**Meaning:** Invalidating compromised device certificates or keys so they can no longer obtain licences.
**Usage:** "Revocation lists are how a leaked CDM key gets killed."
**Related:** certificate, robust key rotation

### robust key rotation
**Meaning:** Changing content keys and certificates on a schedule or after compromise to limit exposure.
**Usage:** "Rotate keys per release window, not per title, to balance cost."
**Related:** revocation, content key

### licence proxy / key server concepts
**Meaning:** Intermediary services translating player requests into DRM-vendor licence exchanges.
**Usage:** "The licence proxy hides vendor quirks behind one endpoint."
**Related:** license server, multi-DRM

### DRM error codes (player handling)
**Meaning:** Normalised errors from CDM/licence failures that players map to user messages and telemetry.
**Usage:** "Map DRM error codes carefully or users see hex gibberish."
**Related:** EME, telemetry

### freewheel / clear-key
**Meaning:** ClearKey is a simple open DRM-labelling scheme using raw keys, for tests and demos only.
**Usage:** "ClearKey is perfect for CI tests and useless for protecting content."
**Related:** DRM, test streams

### test stream / DRM test vectors
**Meaning:** Public or internal reference streams exercising each DRM path end-to-end.
**Usage:** "Run DRM test vectors in CI before every player release."
**Related:** ClearKey, QA

### secure player / SDK player
**Meaning:** A hardened player component integrating EME/native DRM, ads and analytics under one API.
**Usage:** "The secure player SDK handles licences so apps do not each reinvent EME."
**Related:** EME, CDM

### native player DRM (AVPlayer/ExoPlayer class)
**Meaning:** Platform media frameworks (Apple AVFoundation, Android ExoPlayer/Media3 class) with built-in DRM.
**Usage:** "Native player DRM integration differs per platform; budget for it."
**Related:** FairPlay, Widevine, EME

### protected content / premium content
**Meaning:** Content whose owners require DRM, HDCP or watermarking before distribution.
**Usage:** "Premium content triggers the full studio security checklist."
**Related:** studio DRM requirements, content encryption

### DRM-free content
**Meaning:** Content intentionally served without encryption or licensing, common for previews and public media.
**Usage:** "Trailers are DRM-free so they embed anywhere."
**Related:** ClearKey, preview streams

### licence acquisition latency
**Meaning:** Delay spent exchanging messages with the license server before playback can start.
**Usage:** "Pre-fetching licences during buffering hides acquisition latency."
**Related:** start-up latency, license server

### key ladder / key hierarchy
**Meaning:** Layered keys where device keys unwrap licence keys that unwrap content keys.
**Usage:** "The key ladder keeps plaintext keys in hardware at every rung."
**Related:** content key, CDM

### content protection in manifests
**Meaning:** Manifest signalling (PSSH, SAMPLE-AES,FairPlay SKD URIs) telling players how content is protected.
**Usage:** "If content protection signalling mismatches the files, playback never starts."
**Related:** PSSH, manifest

### SAMPLE-AES / fairplay SKD URI
**Meaning:** Legacy per-sample AES signalling used by FairPlay HLS key delivery.
**Usage:** "Old HLS packages used SAMPLE-AES with SKD URIs for keys."
**Related:** FairPlay, CENC historical path

### encryption in transit for licences
**Meaning:** TLS and certificate pinning protecting licence exchanges between player and server.
**Usage:** "Licence traffic must be TLS-pinned; keys are the crown jewels."
**Related:** license server, TLS

