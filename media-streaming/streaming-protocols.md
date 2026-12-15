# Streaming Protocols

### adaptive streaming (ABR streaming)
**Meaning:** Delivering several renditions and letting the player switch between them as network conditions change.
**Usage:** "Adaptive streaming is why playback survives a congested mobile network."
**Related:** ABR heuristics, rendition, manifest

### HLS (HTTP Live Streaming)
**Meaning:** Apple's HTTP-based streaming protocol using playlists of short segments over ordinary web infrastructure.
**Usage:** "HLS is mandatory on Apple devices and the default everywhere else."
**Related:** DASH, m3u8, segment

### DASH (Dynamic Adaptive Streaming over HTTP)
**Meaning:** The ISO standard adaptive streaming protocol driven by an MPD manifest, codec-agnostic and widely used on Android and smart TVs.
**Usage:** "DASH gives us codec freedom that HLS historically constrained."
**Related:** HLS, MPD, CMAF

### MPD (media presentation description)
**Meaning:** The XML manifest in MPEG-DASH describing periods, adaptation sets, representations and segment availability.
**Usage:** "The MPD must publish segment timelines that match the actual files."
**Related:** DASH, master playlist, manifest

### master playlist (HLS)
**Meaning:** The top-level HLS playlist listing variant streams, audio renditions, subtitles and DRM options.
**Usage:** "Players read the master playlist first, then pick a variant."
**Related:** media playlist, variant, HLS

### media playlist
**Meaning:** An HLS playlist listing the segments of one rendition in order, with durations and discontinuity tags.
**Usage:** "The media playlist is where segment timing bugs actually live."
**Related:** master playlist, segment, playlist

### m3u8
**Meaning:** The text playlist format used by HLS, identified by its file extension and #EXTM3U header.
**Usage:** "If the m3u8 is cached stale, live viewers see a frozen tail."
**Related:** HLS, master playlist

### segment (media segment)
**Meaning:** A short, independently decodable chunk of a rendition, typically 2-10 seconds, fetched over HTTP.
**Usage:** "Shorter segments switch faster but cost more requests."
**Related:** GOP, chunk, CMAF chunk

### segment duration
**Meaning:** The nominal length of each media segment, trading start-up and switching agility against overhead.
**Usage:** "Six-second live segments were too long for sports interaction; we went to two."
**Related:** segment, latency, GOP alignment

### CMAF (common media application format)
**Meaning:** A specification unifying HLS and DASH packaging around fragmented MP4 chunks and segments, enabling one encode for both.
**Usage:** "CMAF packaging lets us serve HLS and DASH from the same files."
**Related:** fragmented MP4, HLS, DASH

### CMAF chunk
**Meaning:** A small CMAF fragment, often sub-second, transferred incrementally within a segment for low latency.
**Usage:** "Chunked CMAF made low-latency live viable over plain HTTP."
**Related:** CMAF, chunked transfer, segment

### fragmented MP4 (fMP4)
**Meaning:** An MP4 variant structured into media fragments (moof/mdat) suitable for streaming and incremental delivery.
**Usage:** "Fragmented MP4 is the shared substrate of CMAF, HLS and DASH."
**Related:** CMAF, MP4, moof box

### moof box (movie fragment box)
**Meaning:** The MP4 fragment header describing the samples in the following media data box.
**Usage:** "Players parse moof boxes to play fragments before they fully download."
**Related:** fragmented MP4, mdat box

### init segment (initialisation segment)
**Meaning:** The first CMAF segment carrying codec configuration and track structure needed to decode media segments.
**Usage:** "No init segment, no playback: the player needs it before media."
**Related:** media segment, CMAF, moov box

### media segment (CMAF)
**Meaning:** A CMAF segment containing one or more chunks of media data following the init segment.
**Usage:** "Media segments are the files the CDN actually caches and serves."
**Related:** init segment, segment duration

### RTMP (real-time messaging protocol)
**Meaning:** Adobe's original live ingest and streaming protocol over TCP ports 1935, still common for pushing feeds to encoders.
**Usage:** "RTMP ingest is simple, but it adds latency and has no standard encryption."
**Related:** RTMPS, ingest, SRT

### RTMPS
**Meaning:** RTMP wrapped in TLS, encrypting the traditional ingest path.
**Usage:** "Use RTMPS anywhere the feed crosses an untrusted network."
**Related:** RTMP, TLS, contribution feed

### SRT (Secure Reliable Transport)
**Meaning:** An open low-latency transport over UDP with encryption and packet-loss recovery, popular for contribution links.
**Usage:** "SRT over the public internet replaced our expensive satellite backup."
**Related:** RIST, RTP, contribution feed

### RIST (Reliable Internet Stream Transport)
**Meaning:** A UDP-based reliable transport standard for contribution and distribution over unmanaged networks.
**Usage:** "RIST gives SRT-like resilience with a multi-vendor ecosystem."
**Related:** SRT, RTP

### RTP (real-time transport protocol)
**Meaning:** The IETF packet format for real-time audio and video over UDP, carrying timestamps and sequence numbers.
**Usage:** "RTP timestamps drive lip sync independently of arrival time."
**Related:** RTCP, SRTP, packetisation

### RTCP (RTP control protocol)
**Meaning:** Companion feedback protocol reporting loss, jitter and timing for RTP streams.
**Usage:** "RTCP receiver reports tell the sender exactly how bad the loss is."
**Related:** RTP, jitter, packet loss

### SRTP (secure RTP)
**Meaning:** RTP with encryption and authentication, mandatory in WebRTC media paths.
**Usage:** "WebRTC media is SRTP whether the app cares or not."
**Related:** RTP, DTLS-SRTP, encryption

### WebRTC (as streaming protocol)
**Meaning:** Browser-native real-time media transport used for interactive and ultra-low-latency streaming.
**Usage:** "For chat-like latency, WebRTC beats HLS by seconds every time."
**Related:** realtime communication, SFU, WHIP

### WHIP (WebRTC-HTTP ingestion protocol)
**Meaning:** A standard HTTP signalling method for publishing a WebRTC stream to a server.
**Usage:** "WHIP replaced our proprietary publish endpoint with a standard."
**Related:** WHEP, WebRTC, ingest

### WHEP (WebRTC-HTTP egress protocol)
**Meaning:** HTTP signalling for subscribing to a WebRTC stream published elsewhere.
**Usage:** "WHEP makes WebRTC playback as simple as an HLS URL."
**Related:** WHIP, WebRTC

### chunked transfer encoding
**Meaning:** HTTP transfer where data is sent in chunks as produced, enabling progressive low-latency delivery.
**Usage:** "Chunked transfer is the trick that makes CMAF chunks arrive sub-segment."
**Related:** CMAF chunk, HTTP/1.1, low-latency streaming

### chunked CMAF / LL-HLS
**Meaning:** Apple and DASH low-latency modes delivering partial segments and blocking playlist reloads.
**Usage:** "LL-HLS shaved our live latency from thirty seconds to under five."
**Related:** CMAF chunk, blocking reload, part playlist

### blocking playlist reload (LL-HLS)
**Meaning:** A playlist request that waits server-side until new segments are available, avoiding polling waste.
**Usage:** "Blocking reloads keep low-latency players tight without hammering the CDN."
**Related:** LL-HLS, media playlist

### part (LL-HLS part)
**Meaning:** A sub-segment CMAF chunk in low-latency HLS, published via preload hints.
**Usage:** "Parts are how LL-HLS gets below segment-duration latency."
**Related:** CMAF chunk, segment

### preload hint
**Meaning:** An HLS tag pointing players to a part that is still being written.
**Usage:** "Preload hints let players fetch early parts speculatively."
**Related:** LL-HLS, part

### server-side parts / part playlist
**Meaning:** The low-latency playlist view exposing partial segments without waiting for completion.
**Usage:** "The part playlist is the low-latency player's source of truth."
**Related:** media playlist, LL-HLS

### live vs VOD packaging
**Meaning:** The difference between packaging a sliding live window of segments versus a complete immutable file set.
**Usage:** "Live packaging needs DVR windows and sliding playlists; VOD does not."
**Related:** sliding window, DVR window, manifest

### sliding window (live window)
**Meaning:** The manifest-visible tail of a live event, dropping expired segments as new ones arrive.
**Usage:** "A too-short sliding window breaks long pause-and-resume viewing."
**Related:** DVR window, live playlist

### DVR window
**Meaning:** The portion of a live stream available for catch-up playback behind the live edge.
**Usage:** "Broadcasters promise a six-hour DVR window in the manifest."
**Related:** sliding window, live edge

### live edge
**Meaning:** The newest available point of a live stream, where the encoder has most recently written.
**Usage:** "Stay a few segments behind the live edge or you will stall constantly."
**Related:** latency budget, segment duration

### start-up latency (player start-up)
**Meaning:** Time from request to first frame, driven by manifest, init segment and first media segment fetches.
**Usage:** "Start-up latency is mostly manifest and first-segment sizing."
**Related:** time to first frame, QoE

### time to first frame (TTFF)
**Meaning:** The viewer-perceived delay until video actually appears.
**Usage:** "TTFF under two seconds is the metric users actually feel."
**Related:** start-up latency, QoE

### low-latency streaming
**Meaning:** Streaming engineered for one-to-five-second glass-to-glass delay while retaining adaptive HTTP delivery.
**Usage:** "Low-latency streaming needs chunked CMAF, not just short segments."
**Related:** LL-HLS, CMAF chunk, latency

### ultra-low latency (ULL)
**Meaning:** Sub-second to ~2s delivery, typically WebRTC-based, for interactive experiences.
**Usage:** "Auctions and gaming need ultra-low latency; WebRTC territory."
**Related:** WebRTC, latency

### glass-to-glass latency
**Meaning:** Total delay from camera lens to viewer screen across capture, encode, transport and decode.
**Usage:** "Quote glass-to-glass latency, not just player buffer delay."
**Related:** latency budget, end-to-end latency

### end-to-end latency
**Meaning:** The full pipeline delay from source event to rendered frame.
**Usage:** "Every encoder setting is a latency budget negotiation."
**Related:** glass-to-glass latency, buffer

### playback buffer (player buffer)
**Meaning:** Media downloaded ahead of playhead to absorb network variation.
**Usage:** "A healthy playback buffer is insurance against throughput dips."
**Related:** buffer health, rebuffering

### manifest (streaming manifest)
**Meaning:** The document describing presentations, renditions and segment locations for a title or live event.
**Usage:** "A stale manifest is the number-one cause of phantom live bugs."
**Related:** MPD, master playlist

### playlist (generic)
**Meaning:** Any manifest listing media in presentation order for a client to fetch sequentially.
**Usage:** "Refresh the playlist before every segment decision."
**Related:** media playlist, master playlist

### discontinuity (HLS discontinuity)
**Meaning:** A marker that segment timing or encoding parameters change, requiring player state reset.
**Usage:** "Miss the discontinuity tag and audio drifts after the ad break."
**Related:** HLS, timeline discontinuity

### period (DASH period)
**Meaning:** A DASH timeline section with a consistent presentation configuration, e.g. main content versus ads.
**Usage:** "Insert a new period at the ad break so switching stays clean."
**Related:** MPD, adaptation set

### timeline discontinuity (in manifests)
**Meaning:** A break in timestamp continuity the player must handle by re-syncing decoders.
**Usage:** "Timeline discontinuities are normal at splices; players must expect them."
**Related:** discontinuity, PTS

### multi-period presentation
**Meaning:** A DASH presentation composed of several periods with different content or configurations.
**Usage:** "Multi-period presentations carry the match and the ads in one event."
**Related:** period, SSAI

### HTTP progressive download
**Meaning:** Playing a normal MP4 file over HTTP while it downloads, using faststart metadata.
**Usage:** "Progressive download still appears in simple embeds and previews."
**Related:** faststart, MP4

### faststart (moov at front)
**Meaning:** An MP4 with the moov metadata box placed before media data so playback can begin early.
**Usage:** "Without faststart the player waits for the whole file before starting."
**Related:** progressive download, moov box

### moov box
**Meaning:** The MP4 metadata box describing tracks, samples and timing; must precede media for streaming.
**Usage:** "A trailing moov box is the classic 'video will not play' bug."
**Related:** faststart, fragmented MP4

### MPEG-TS (transport stream)
**Meaning:** The broadcast packetised transport carrying audio, video and tables in 188-byte packets.
**Usage:** "MPEG-TS survives messy networks because every packet resyncs."
**Related:** container, broadcast, PAT/PMT

### PAT / PMT (program tables)
**Meaning:** MPEG-TS tables mapping programs to their elementary streams and types.
**Usage:** "If the PMT lies, the decoder never finds the video stream."
**Related:** MPEG-TS, PSI/SI

### PSI/SI (program-specific information)
**Meaning:** Broadcast metadata tables describing services, events and stream composition.
**Usage:** "PSI/SI is how a TV knows what channels and events exist."
**Related:** PAT/PMT, EPG

### PES (packetized elementary stream)
**Meaning:** The layer wrapping elementary streams into TS packets with presentation timestamps.
**Usage:** "PES headers carry the PTS that keeps audio and video aligned."
**Related:** MPEG-TS, PTS

### MPEG-DASH segment timeline
**Meaning:** Explicit listing of segment start times in the MPD for precise live alignment.
**Usage:** "Segment timelines end most live-edge guessing games."
**Related:** MPD, segment timing

### segment availability window
**Meaning:** The time range of segments a live DASH presentation currently offers.
**Usage:** "Outside the availability window, the client must move to the live edge."
**Related:** MPD, live edge

### UTCTiming (DASH)
**Meaning:** Clock synchronisation in the MPD so clients can compute segment availability in wall-clock time.
**Usage:** "UTCTiming errors make clients request segments that do not exist yet."
**Related:** MPD, wall-clock sync

### publish point / availability start time
**Meaning:** The wall-clock moment a live presentation became available for segment addressing.
**Usage:** "AST drift breaks every segment URL calculation downstream."
**Related:** MPD, UTCTiming

### HTTP/2 and HTTP/3 for streaming
**Meaning:** Modern HTTP versions improving multiplexing and loss recovery for segment delivery.
**Usage:** "HTTP/3 helps on lossy mobile links by avoiding head-of-line blocking."
**Related:** chunked transfer, CDN delivery

### range requests (HTTP byte range)
**Meaning:** Partial-content requests letting servers deliver chosen byte ranges of files or segments.
**Usage:** "Range requests power seeking in progressive MP4 playback."
**Related:** progressive download, seeking

### byte-range segments (DASH/HLS)
**Meaning:** Segments addressed as byte ranges within one large media file instead of separate files.
**Usage:** "Byte-range segments reduce file counts on huge catalogues."
**Related:** segment, single-file packaging

### single-file packaging
**Meaning:** Storing one media file per rendition and addressing segments by byte range.
**Usage:** "Single-file packaging simplifies storage but complicates CDN rules."
**Related:** byte-range segments, multi-file packaging

### multi-file packaging
**Meaning:** Storing each segment as its own object, the common CMAF/HLS layout.
**Usage:** "Multi-file packaging maps naturally onto object storage and CDNs."
**Related:** single-file packaging, segment

### ingest protocol (RTMP/SRT/WebRTC)
**Meaning:** The transport by which live sources hand feeds to encoders.
**Usage:** "Choose the ingest protocol by latency and loss tolerance, not habit."
**Related:** RTMP, SRT, WHIP

### contribution encoding
**Meaning:** High-quality encoding of a venue feed for transport to the encoding head-end.
**Usage:** "Contribution encoding quality caps everything downstream."
**Related:** contribution feed, mezzanine codec

### distribution encoding
**Meaning:** The final per-viewer renditions produced for CDN delivery after contribution.
**Usage:** "Contribution is intermediate; distribution encoding is what viewers see."
**Related:** encoding ladder, transcode

### origin server (streaming origin)
**Meaning:** The system generating and storing segments that CDNs pull from.
**Usage:** "Origin shield rules decide how many CDN edges hit the origin."
**Related:** CDN, origin shield, segment

### shield / midgress (origin concepts)
**Meaning:** Intermediate caching or pull layers reducing origin load from many edge caches.
**Usage:** "Origin shields keep a premiere spike from melting the origin."
**Related:** origin server, CDN tier

### pull vs push packaging
**Meaning:** Whether edges pull segments from origin on demand or the origin pushes them out.
**Usage:** "Pull packaging scales better for long-tail catalogues."
**Related:** origin server, JIT packaging

### live origin / packager
**Meaning:** The live system segmenting, packaging and publishing manifests for an event.
**Usage:** "The live packager is where CMAF chunks get their timings."
**Related:** packaging, CMAF

### packager (streaming packager)
**Meaning:** Software converting encoded streams into HLS/DASH/CMAF packages with manifests and DRM.
**Usage:** "The packager, not the encoder, owns segment boundary correctness."
**Related:** packaging, transmuxing

### packaging (streaming sense)
**Meaning:** Segmenting and wrapping encoded renditions into a deliverable streaming format.
**Usage:** "Packaging bugs look like encoder bugs to everyone downstream."
**Related:** packager, CMAF, segment

### multi-DRM packaging
**Meaning:** Packaging one set of segments so multiple DRM systems can protect them, via common encryption.
**Usage:** "Multi-DRM packaging avoids storing three encrypted copies of everything."
**Related:** CENC, Widevine, FairPlay

### common encryption (CENC)
**Meaning:** The shared scrambling scheme letting one packaged asset be licensed by several DRM systems.
**Usage:** "CENC is why a single CMAF package serves every DRM vendor."
**Related:** DRM, multi-DRM packaging, encryption key

### LL-DASH (low-latency DASH)
**Meaning:** DASH low-latency mode using chunked transfer, availability windows and stricter timing.
**Usage:** "LL-DASH brings HLS-style latency to the DASH ecosystem."
**Related:** DASH, CMAF chunk, chunked transfer

### WebSocket signalling for streaming
**Meaning:** Persistent bidirectional signalling channels used to negotiate WebRTC streaming sessions.
**Usage:** "WebSocket signalling carries the SDP exchange for each viewer session."
**Related:** WebRTC, SDP, signalling

### SDP (session description protocol, streaming use)
**Meaning:** The text format describing media lines, codecs and transport candidates in session setup.
**Usage:** "A malformed SDP offer is the classic failed WebRTC join."
**Related:** signalling, ICE, codec negotiation

### session setup / join flow
**Meaning:** The exchange by which a client authenticates, negotiates media and begins receiving a stream.
**Usage:** "Most start-up latency for WebRTC is the join flow, not the media."
**Related:** signalling, SDP

### multicast streaming (IP multicast)
**Meaning:** One-to-many network delivery where routers replicate a stream only where receivers exist.
**Usage:** "Multicast is unbeatable inside a managed network; useless on the public internet."
**Related:** broadcast, CDN, unicast

### unicast streaming
**Meaning:** One-to-one delivery of a stream copy per viewer, the public-internet default.
**Usage:** "Unicast scales by CDN, not by network replication."
**Related:** multicast, CDN

### broadcast streaming (in IP contexts)
**Meaning:** Sending the same stream to all receivers, historically via satellite or managed multicast.
**Usage:** "Broadcast streaming economics differ completely from unicast CDN delivery."
**Related:** multicast, contribution, distribution

### ABR client (player logic)
**Meaning:** The player-side algorithm choosing renditions based on throughput and buffer state.
**Usage:** "The ABR client, not the server, decides what the viewer watches."
**Related:** ABR heuristics, throughput estimation

### throughput estimation
**Meaning:** Measuring recent download speeds to predict what rendition the network can sustain.
**Usage:** "Aggressive throughput estimation causes oscillation between rungs."
**Related:** ABR heuristics, bandwidth estimation

### manifest updating (live)
**Meaning:** Regenerating and publishing playlists/MPDs as live segments become available.
**Usage:** "Manifest updating cadence is a latency knob in its own right."
**Related:** media playlist, live origin

### event playlist (@EVENT / VOD playlist)
**Meaning:** A complete live playlist retained from start, allowing full-event catch-up from the beginning.
**Usage:** "Event playlists let late joiners rewind to kick-off."
**Related:** media playlist, DVR window

### discontinuity sequence
**Meaning:** A counter in HLS incremented at discontinuities so players can detect track changes.
**Usage:** "Bump the discontinuity sequence whenever the rendition structure changes."
**Related:** discontinuity, media playlist

### targeted duration (#EXT-X-TARGETDURATION)
**Meaning:** The HLS declaration of the maximum segment duration players must buffer around.
**Usage:** "Lying about target duration breaks player buffer maths."
**Related:** media playlist, segment duration

### media sequence number
**Meaning:** The HLS counter numbering segments so clients can detect gaps and slides.
**Usage:** "A skipped media sequence number means a vanished segment."
**Related:** media playlist, sliding window

### playlist type (VOD/EVENT)
**Meaning:** HLS declarations of whether a playlist is complete, an event recording, or a sliding live window.
**Usage:** "Mislabelled playlist type makes players treat a finished VOD as live."
**Related:** event playlist, media playlist

