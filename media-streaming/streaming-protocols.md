# Streaming Protocols

### adaptive streaming (ABR streaming)
**Meaning:** Delivering several renditions and letting the player switch between them as network conditions change.
**Usage:** "Adaptive streaming is why playback survives a congested mobile network."
**Related:** ABR heuristics, rendition, manifest
**Plain:** A video service prepares several quality versions of the same video, and the player switches between them as the connection gets faster or slower.
**Simple:** Your show turns blurry on weak café Wi-Fi but keeps playing, then sharpens again at home.

### HLS (HTTP Live Streaming)
**Meaning:** Apple's HTTP-based streaming protocol using playlists of short segments over ordinary web infrastructure.
**Usage:** "HLS is mandatory on Apple devices and the default everywhere else."
**Related:** DASH, m3u8, segment
**Plain:** A streaming method from Apple that splits video into short pieces and lists them in playlist files, all delivered by ordinary web servers.
**Simple:** A long movie is cut into small clips with a numbered list; your phone downloads and plays them in order.

### DASH (Dynamic Adaptive Streaming over HTTP)
**Meaning:** The ISO standard adaptive streaming protocol driven by an MPD manifest, codec-agnostic and widely used on Android and smart TVs.
**Usage:** "DASH gives us codec freedom that HLS historically constrained."
**Related:** HLS, MPD, CMAF
**Plain:** An international standard for adaptive streaming that works with any video compression format, common on Android and smart TVs. A description file lists the available pieces and quality versions for the player.
**Simple:** A smart TV reads a menu of video pieces at different qualities and grabs whichever fits the current connection.

### MPD (media presentation description)
**Meaning:** The XML manifest in MPEG-DASH describing periods, adaptation sets, representations and segment availability.
**Usage:** "The MPD must publish segment timelines that match the actual files."
**Related:** DASH, master playlist, manifest
**Plain:** The structured text file in DASH streaming that tells the player how a video is organized: its sections, the available quality and language options, and when each piece can be downloaded.
**Simple:** Like a TV guide for one show: which parts exist, which languages and sizes, and when each part is ready.

### master playlist (HLS)
**Meaning:** The top-level HLS playlist listing variant streams, audio renditions, subtitles and DRM options.
**Usage:** "Players read the master playlist first, then pick a variant."
**Related:** media playlist, variant, HLS
**Plain:** The top-level file in HLS streaming listing all versions of a stream, such as qualities, audio languages, subtitles and copy-protection options. The player reads it first, then picks one.
**Simple:** A restaurant's main menu lists pizza sizes and drinks; you pick one before the kitchen starts sending food.

### media playlist
**Meaning:** An HLS playlist listing the segments of one rendition in order, with durations and discontinuity tags.
**Usage:** "The media playlist is where segment timing bugs actually live."
**Related:** master playlist, segment, playlist
**Plain:** An HLS file listing, in order, the short video pieces for one quality version, with each piece's length and markers where the timing breaks.
**Simple:** A numbered list of clips, each with its length, for the high-quality version only.

### m3u8
**Meaning:** The text playlist format used by HLS, identified by its file extension and #EXTM3U header.
**Usage:** "If the m3u8 is cached stale, live viewers see a frozen tail."
**Related:** HLS, master playlist
**Plain:** The plain-text playlist file type used by HLS streaming. Its name ends in .m3u8 and it begins with a fixed header line.
**Simple:** You open a small text file and see video clip names, one per line, for your player to fetch.

### segment (media segment)
**Meaning:** A short, independently decodable chunk of a rendition, typically 2-10 seconds, fetched over HTTP.
**Usage:** "Shorter segments switch faster but cost more requests."
**Related:** GOP, chunk, CMAF chunk
**Plain:** A short piece of one quality version of a video, usually a few seconds long, that a player downloads separately and can play without earlier pieces.
**Simple:** A movie arrives as a stack of short clips; each one plays fine on its own, one after another.

### segment duration
**Meaning:** The nominal length of each media segment, trading start-up and switching agility against overhead.
**Usage:** "Six-second live segments were too long for sports interaction; we went to two."
**Related:** segment, latency, GOP alignment
**Plain:** How long each video piece is meant to be. Shorter pieces let playback start and change quality faster, but mean more downloads to handle.
**Simple:** Cutting a cake into small slices lets you serve faster, but you wash many more plates.

### CMAF (common media application format)
**Meaning:** A specification unifying HLS and DASH packaging around fragmented MP4 chunks and segments, enabling one encode for both.
**Usage:** "CMAF packaging lets us serve HLS and DASH from the same files."
**Related:** fragmented MP4, HLS, DASH
**Plain:** A shared packaging format that stores video in pieces both HLS and DASH streaming can use, so one prepared set of files serves both.
**Simple:** One box of puzzle pieces fits two different puzzle boards, so you don't buy two boxes.

### CMAF chunk
**Meaning:** A small CMAF fragment, often sub-second, transferred incrementally within a segment for low latency.
**Usage:** "Chunked CMAF made low-latency live viable over plain HTTP."
**Related:** CMAF, chunked transfer, segment
**Plain:** A very small part of a video piece, often under a second, sent as soon as it's ready instead of waiting for the whole piece, which lowers delay.
**Simple:** A baker hands out cookies as each tray finishes instead of waiting to fill the whole box.

### fragmented MP4 (fMP4)
**Meaning:** An MP4 variant structured into media fragments (moof/mdat) suitable for streaming and incremental delivery.
**Usage:** "Fragmented MP4 is the shared substrate of CMAF, HLS and DASH."
**Related:** CMAF, MP4, moof box
**Plain:** A version of the common MP4 video file split into small fragments, each with its own header and media, so it can be streamed and played piece by piece.
**Simple:** A book printed as separate booklets, each with its own contents page, so you can read before the rest arrives.

### moof box (movie fragment box)
**Meaning:** The MP4 fragment header describing the samples in the following media data box.
**Usage:** "Players parse moof boxes to play fragments before they fully download."
**Related:** fragmented MP4, mdat box
**Plain:** The header inside each MP4 fragment that describes the audio and video pieces in the media data that follows it.
**Simple:** A packing slip on top of each box lists what's inside, so you can unpack before the next box arrives.

### init segment (initialisation segment)
**Meaning:** The first CMAF segment carrying codec configuration and track structure needed to decode media segments.
**Usage:** "No init segment, no playback: the player needs it before media."
**Related:** media segment, CMAF, moov box
**Plain:** The first piece of a stream, holding setup details like which compression format is used and how tracks are arranged. The player needs it before decoding any media pieces.
**Simple:** Before building furniture, you read the instruction sheet; without it the boxes of parts make no sense.

### media segment (CMAF)
**Meaning:** A CMAF segment containing one or more chunks of media data following the init segment.
**Usage:** "Media segments are the files the CDN actually caches and serves."
**Related:** init segment, segment duration
**Plain:** A piece of a CMAF stream holding the actual audio or video, in one or more small chunks, that comes after the setup piece.
**Simple:** After the instruction sheet, the boxes of actual furniture parts arrive one by one.

### RTMP (real-time messaging protocol)
**Meaning:** A live streaming protocol originally from Macromedia and Adobe that runs over TCP, usually on port 1935. Flash playback is gone, but RTMP is still the most common way to send a live feed from an encoder to a platform.
**Usage:** "RTMP ingest is simple, but plain RTMP isn't encrypted, so use RTMPS."
**Related:** RTMPS, ingest, SRT, OBS Studio
**Plain:** An older way to send live video over the internet. Viewers no longer watch with it, but streamers still use it to send their feed to platforms.
**Simple:** A gamer's streaming app pushes live gameplay to the streaming site's server so it can be prepared for viewers.

### RTMPS
**Meaning:** RTMP wrapped in TLS, encrypting the traditional ingest path.
**Usage:** "Use RTMPS anywhere the feed crosses an untrusted network."
**Related:** RTMP, TLS, contribution feed
**Plain:** RTMP with encryption added, so a live feed being sent to a server can't be read along the way.
**Simple:** Same delivery truck, but now the cargo is in a locked box only the receiver can open.

### SRT (Secure Reliable Transport)
**Meaning:** An open low-latency transport over UDP with encryption and packet-loss recovery, popular for contribution links.
**Usage:** "SRT over the public internet replaced our expensive satellite backup."
**Related:** RIST, RTP, contribution feed
**Plain:** An open method for sending live video quickly over the internet. It encrypts the feed and recovers lost data, and is popular for sending feeds from venues to production.
**Simple:** A reporter's feed from a stadium crosses a shaky connection, yet missing bits get resent and the studio sees clean video.

### RIST (Reliable Internet Stream Transport)
**Meaning:** A UDP-based reliable transport standard for contribution and distribution over unmanaged networks.
**Usage:** "RIST gives SRT-like resilience with a multi-vendor ecosystem."
**Related:** SRT, RTP
**Plain:** A standard way to send live video reliably over the open internet, recovering lost data, used both to bring feeds in for production and to send them out to distributors.
**Simple:** Video gear from three brands follows the same rules, so feeds arrive whole across a messy connection.

### RTP (real-time transport protocol)
**Meaning:** The IETF packet format for real-time audio and video over UDP, carrying timestamps and sequence numbers.
**Usage:** "RTP timestamps drive lip sync independently of arrival time."
**Related:** RTCP, SRTP, packetisation
**Plain:** A standard packet format for sending live audio and video quickly. Each packet carries a sequence number and a timestamp, so the receiver can order them and play each at the right moment.
**Simple:** Numbered, time-stamped postcards arrive jumbled; you sort them by number and read each at its stamped time.

### RTCP (RTP control protocol)
**Meaning:** Companion feedback protocol reporting loss, jitter and timing for RTP streams.
**Usage:** "RTCP receiver reports tell the sender exactly how bad the loss is."
**Related:** RTP, jitter, packet loss
**Plain:** A companion to RTP where receivers report back to senders about lost data, uneven arrival and timing for a live audio or video stream.
**Simple:** A listener on a call keeps texting the speaker: "Missed a few words, your voice keeps lagging."

### SRTP (secure RTP)
**Meaning:** RTP with encryption and authentication, mandatory in WebRTC media paths.
**Usage:** "WebRTC media is SRTP whether the app cares or not."
**Related:** RTP, DTLS-SRTP, encryption
**Plain:** RTP with encryption plus a check that packets weren't tampered with. Browser video calls always use it for audio and video.
**Simple:** Every postcard in a call is sealed in an envelope with a tamper sticker before it's mailed.

### WHIP (WebRTC-HTTP ingestion protocol)
**Meaning:** A standard HTTP signalling method for publishing a WebRTC stream to a server.
**Usage:** "WHIP replaced our proprietary publish endpoint with a standard."
**Related:** WHEP, WebRTC, ingest
**Plain:** A standard way to start sending a live browser video stream to a server using ordinary web requests, instead of a custom setup.
**Simple:** A streamer pastes one web link into their app, presses Go Live, and the video flows to the server.

### WHEP (WebRTC-HTTP egress protocol)
**Meaning:** HTTP signalling for subscribing to a WebRTC stream published elsewhere.
**Usage:** "WHEP makes WebRTC playback as simple as an HLS URL."
**Related:** WHIP, WebRTC
**Plain:** A standard way to start watching a live browser video stream, published by someone else, using ordinary web requests.
**Simple:** A viewer opens a single web link and the live stream starts playing.

### chunked transfer encoding
**Meaning:** HTTP transfer where data is sent in chunks as produced, enabling progressive low-latency delivery.
**Usage:** "Chunked transfer is the trick that makes CMAF chunks arrive sub-segment."
**Related:** CMAF chunk, HTTP/1.1, low-latency streaming
**Plain:** A way for a web server to send a response in pieces as each one is produced, so the receiver can start using data before everything is finished.
**Simple:** A friend reads you a story over the phone as they write it, sentence by sentence.

### chunked CMAF / LL-HLS
**Meaning:** Apple and DASH low-latency modes delivering partial segments and blocking playlist reloads.
**Usage:** "LL-HLS shaved our live latency from thirty seconds to under five."
**Related:** CMAF chunk, blocking reload, part playlist
**Plain:** Low-latency modes of HLS and DASH that send partial video pieces as they're made, and let a player's playlist request wait until something new is ready instead of asking repeatedly.
**Simple:** You wait at the mailbox and get each page of a letter the moment it's written, not the whole letter later.

### blocking playlist reload (LL-HLS)
**Meaning:** A playlist request that waits server-side until new segments are available, avoiding polling waste.
**Usage:** "Blocking reloads keep low-latency players tight without hammering the CDN."
**Related:** LL-HLS, media playlist
**Plain:** A live video player asks for a playlist containing a specific upcoming clip. The server holds the request open until it can list that clip or the wait times out.
**Simple:** You watch a live goal. Your player asks once for the next clip, and the server replies when the clip is ready.

### part (LL-HLS part)
**Meaning:** A sub-segment CMAF chunk in low-latency HLS, published via preload hints.
**Usage:** "Parts are how LL-HLS gets below segment-duration latency."
**Related:** CMAF chunk, segment
**Plain:** In low-latency HLS, a part is a tiny piece of a video segment, announced early with a hint so players can fetch it before the full segment exists.
**Simple:** A live show reaches viewers in tiny slices, so they're only a moment behind instead of several seconds.

### preload hint
**Meaning:** An HLS tag pointing players to a part that is still being written.
**Usage:** "Preload hints let players fetch early parts speculatively."
**Related:** LL-HLS, part
**Plain:** A line in an HLS playlist telling players where the next part will be while it is still being written, so they can request it ahead of time.
**Simple:** A sign says "next fries: tray 3" while they're still frying, so you stand ready at tray 3.

### server-side parts / part playlist
**Meaning:** The low-latency playlist view exposing partial segments without waiting for completion.
**Usage:** "The part playlist is the low-latency player's source of truth."
**Related:** media playlist, LL-HLS
**Plain:** The low-latency playlist that lists partial video pieces as soon as they exist, without waiting for whole segments to finish.
**Simple:** A live scoreboard updates after every point, not only at the end of each set.

### live vs VOD packaging
**Meaning:** The difference between packaging a sliding live window of segments versus a complete immutable file set.
**Usage:** "Live packaging needs DVR windows and sliding playlists; VOD does not."
**Related:** sliding window, DVR window, manifest
**Plain:** Live packaging keeps a moving set of recent video pieces that changes as the event goes on. On-demand packaging creates a complete, fixed set of files that never changes.
**Simple:** A live sports stream keeps adding new clips and dropping old ones; a movie's clips are all ready and never change.

### sliding window (live window)
**Meaning:** The manifest-visible tail of a live event, dropping expired segments as new ones arrive.
**Usage:** "A too-short sliding window breaks long pause-and-resume viewing."
**Related:** DVR window, live playlist
**Plain:** The most recent stretch of a live event that the playlist currently lists. As new pieces are added, the oldest ones drop off.
**Simple:** A live stream lets you rewind only the last few minutes; older moments have already scrolled away.

### DVR window
**Meaning:** The portion of a live stream available for catch-up playback behind the live edge.
**Usage:** "Broadcasters promise a six-hour DVR window in the manifest."
**Related:** sliding window, live edge
**Plain:** The part of a live stream behind the newest moment that viewers can still rewind into and watch.
**Simple:** Joining a live match late, you rewind to kickoff and watch from there.

### live edge
**Meaning:** The newest available point of a live stream, where the encoder has most recently written.
**Usage:** "Stay a few segments behind the live edge or you will stall constantly."
**Related:** latency budget, segment duration
**Plain:** The newest point of a live stream, where the most recent video piece has just been produced.
**Simple:** The "LIVE" button on a stream jumps you to the very latest moment being broadcast.

### start-up latency (player start-up)
**Meaning:** Time from request to first frame, driven by manifest, init segment and first media segment fetches.
**Usage:** "Start-up latency is mostly manifest and first-segment sizing."
**Related:** time to first frame, QoE
**Plain:** The time from pressing play to the first frame, mostly spent fetching the stream's description file, its setup piece and the first video piece.
**Simple:** You press play and wait while the app fetches the menu, the instructions, and the first clip.

### time to first frame (TTFF)
**Meaning:** The viewer-perceived delay until video actually appears.
**Usage:** "TTFF under two seconds is the metric users actually feel."
**Related:** start-up latency, QoE
**Plain:** How long a viewer waits after starting a video until a picture actually appears on screen.
**Simple:** You tap a video and count the moments of black screen before anything shows.

### low-latency streaming
**Meaning:** Streaming engineered for one-to-five-second glass-to-glass delay while retaining adaptive HTTP delivery.
**Usage:** "Low-latency streaming needs chunked CMAF, not just short segments."
**Related:** LL-HLS, CMAF chunk, latency
**Plain:** Streaming built to keep the delay from camera to screen within roughly one to five seconds, while still using ordinary web delivery that adjusts quality to the connection.
**Simple:** Watching a live match online, you see the goal just seconds after the stadium crowd cheers.

### ultra-low latency (ULL)
**Meaning:** Sub-second to ~2s delivery, typically WebRTC-based, for interactive experiences.
**Usage:** "Auctions and gaming need ultra-low latency; WebRTC territory."
**Related:** WebRTC, latency
**Plain:** Delivery with a delay of about two seconds or less, often under one, usually using browser real-time call technology, for experiences where viewers interact live.
**Simple:** In a live online auction, your bid shows up while the auctioneer is still talking about the item.

### glass-to-glass latency
**Meaning:** Total delay from camera lens to viewer screen across capture, encode, transport and decode.
**Usage:** "Quote glass-to-glass latency, not just player buffer delay."
**Related:** latency budget, end-to-end latency
**Plain:** The full delay from light hitting the camera lens to the picture showing on the viewer's screen, counting capture, compression, sending and unpacking.
**Simple:** You wave at a camera and count how long until your wave appears on a phone across the room.

### end-to-end latency
**Meaning:** The full pipeline delay from source event to rendered frame.
**Usage:** "Every encoder setting is a latency budget negotiation."
**Related:** glass-to-glass latency, buffer
**Plain:** The full delay through every step, from something happening at the source to its frame appearing on screen.
**Simple:** A ball is kicked at the stadium; you see it on your TV a few moments later.

### playback buffer (player buffer)
**Meaning:** Media downloaded ahead of playhead to absorb network variation.
**Usage:** "A healthy playback buffer is insurance against throughput dips."
**Related:** buffer health, rebuffering
**Plain:** Video a player downloads ahead of what you're currently watching, so short slowdowns in the connection don't interrupt playback.
**Simple:** The gray bar ahead of the play dot shows what's already loaded, so a weak signal doesn't stop the video.

### manifest (streaming manifest)
**Meaning:** The document describing presentations, renditions and segment locations for a title or live event.
**Usage:** "A stale manifest is the number-one cause of phantom live bugs."
**Related:** MPD, master playlist
**Plain:** A file describing what a video or live event contains: its quality versions and where each piece can be downloaded.
**Simple:** A treasure map lists every chest and where it's buried, so you know where to dig next.

### playlist (generic)
**Meaning:** Any manifest listing media in presentation order for a client to fetch sequentially.
**Usage:** "Refresh the playlist before every segment decision."
**Related:** media playlist, master playlist
**Plain:** Any list that tells a player which media pieces to fetch and in what order to play them.
**Simple:** A music app's queue tells it which song comes next, one after another.

### discontinuity (HLS discontinuity)
**Meaning:** A marker that segment timing or encoding parameters change, requiring player state reset.
**Usage:** "Miss the discontinuity tag and audio drifts after the ad break."
**Related:** HLS, timeline discontinuity
**Plain:** A marker in an HLS playlist saying timing or encoding settings change at this point, so the player must reset before continuing.
**Simple:** Before an ad break, a note warns the player the next clips use different settings, so it resets before playing them.

### period (DASH period)
**Meaning:** A DASH timeline section with a consistent presentation configuration, e.g. main content versus ads.
**Usage:** "Insert a new period at the ad break so switching stays clean."
**Related:** MPD, adaptation set
**Plain:** A section of a DASH stream's timeline where the setup stays the same, such as the main show versus an ad break.
**Simple:** A broadcast runs the show, switches to ads, then back, each part with its own settings.

### timeline discontinuity (in manifests)
**Meaning:** A break in timestamp continuity the player must handle by re-syncing decoders.
**Usage:** "Timeline discontinuities are normal at splices; players must expect them."
**Related:** discontinuity, PTS
**Plain:** A break where timestamps in a stream jump instead of continuing smoothly, so the player must re-sync its decoders (the parts that unpack video and audio).
**Simple:** A clock suddenly jumps from 10:05 to 3:00 at an ad break, and the player resets its own clock to match.

### multi-period presentation
**Meaning:** A DASH presentation composed of several periods with different content or configurations.
**Usage:** "Multi-period presentations carry the match and the ads in one event."
**Related:** period, SSAI
**Plain:** A DASH stream made of several sections, each with different content or settings, played as one presentation.
**Simple:** One stream carries the match, then an ad, then the match again, joined into one viewing.

### HTTP progressive download
**Meaning:** Playing a normal MP4 file over HTTP while it downloads, using faststart metadata.
**Usage:** "Progressive download still appears in simple embeds and previews."
**Related:** faststart, MP4
**Plain:** Playing a regular MP4 video file over the web while it is still downloading, which works when the file's description data comes first.
**Simple:** You click a video link and it starts playing while the loading bar is still filling.

### faststart (moov at front)
**Meaning:** An MP4 with the moov metadata box placed before media data so playback can begin early.
**Usage:** "Without faststart the player waits for the whole file before starting."
**Related:** progressive download, moov box
**Plain:** An MP4 file arranged with its description data (the moov box) before the video data, so a player can begin playing before the whole file arrives.
**Simple:** A recipe book with its table of contents at the front lets you start cooking without flipping to the last page.

### moov box
**Meaning:** The MP4 metadata box describing tracks, samples and timing; must precede media for streaming.
**Usage:** "A trailing moov box is the classic 'video will not play' bug."
**Related:** faststart, fragmented MP4
**Plain:** The part of an MP4 file holding its description data: its tracks, individual frames and timing. For streaming, it must come before the video data.
**Simple:** A furniture box with the instructions at the bottom: you dig through everything before you can start building.

### MPEG-TS (transport stream)
**Meaning:** The broadcast packetised transport carrying audio, video and tables in 188-byte packets.
**Usage:** "MPEG-TS survives messy networks because every packet resyncs."
**Related:** container, broadcast, PAT/PMT
**Plain:** A broadcast format that carries audio, video and program information together in many small packets of the same fixed size.
**Simple:** A TV signal arrives as a stream of identical small envelopes, each holding bits of picture, sound or channel info.

### PAT / PMT (program tables)
**Meaning:** MPEG-TS tables mapping programs to their elementary streams and types.
**Usage:** "If the PMT lies, the decoder never finds the video stream."
**Related:** MPEG-TS, PSI/SI
**Plain:** Tables inside an MPEG-TS stream. The first lists the programs (channels); each program's table lists its audio, video and other streams and their types.
**Simple:** A TV signal's index says: "Channel 5 has this picture stream and these two sound streams."

### PSI/SI (program-specific information)
**Meaning:** Broadcast metadata tables describing services, events and stream composition.
**Usage:** "PSI/SI is how a TV knows what channels and events exist."
**Related:** PAT/PMT, EPG
**Plain:** Information tables sent inside a broadcast signal that describe the available channels, scheduled shows and which streams make up each channel.
**Simple:** Your TV's on-screen guide knows every channel and tonight's shows because the signal carries that list.

### PES (packetized elementary stream)
**Meaning:** The layer wrapping elementary streams into TS packets with presentation timestamps.
**Usage:** "PES headers carry the PTS that keeps audio and video aligned."
**Related:** MPEG-TS, PTS
**Plain:** The layer that wraps raw audio or video data into broadcast packets, adding timestamps that say when each piece should be shown or played.
**Simple:** Each film reel gets a label saying exactly when to play it, so sound and picture stay together.

### MPEG-DASH segment timeline
**Meaning:** Explicit listing of segment start times in the MPD for precise live alignment.
**Usage:** "Segment timelines end most live-edge guessing games."
**Related:** MPD, segment timing
**Plain:** A list in a DASH description file giving the exact start time of every video piece, so players know precisely which pieces exist in a live stream.
**Simple:** A train timetable lists each departure, so you don't guess when the next train comes.

### segment availability window
**Meaning:** The time range of segments a live DASH presentation currently offers.
**Usage:** "Outside the availability window, the client must move to the live edge."
**Related:** MPD, live edge
**Plain:** The range of time during which a live DASH stream currently offers video pieces for download.
**Simple:** A bakery shelf holds only the last hour's bread; older loaves are gone and later ones aren't baked yet.

### UTCTiming (DASH)
**Meaning:** Clock synchronisation in the MPD so clients can compute segment availability in wall-clock time.
**Usage:** "UTCTiming errors make clients request segments that do not exist yet."
**Related:** MPD, wall-clock sync
**Plain:** Clock information in a DASH description file that lets players match their clocks to the server, so they can work out which video pieces exist right now.
**Simple:** A phone with a fast clock asks for the 3:05 clip at 3:00, before it exists; syncing clocks fixes that.

### publish point / availability start time
**Meaning:** The wall-clock moment a live presentation became available for segment addressing.
**Usage:** "AST drift breaks every segment URL calculation downstream."
**Related:** MPD, UTCTiming
**Plain:** The real-world moment when a live stream became available. Players count from it to work out the address of each video piece.
**Simple:** A stream started at noon with a new clip each minute, so at 12:30 your player asks for clip 30.

### HTTP/2 and HTTP/3 for streaming
**Meaning:** Modern HTTP versions improving multiplexing and loss recovery for segment delivery.
**Usage:** "HTTP/3 helps on lossy mobile links by avoiding head-of-line blocking."
**Related:** chunked transfer, CDN delivery
**Plain:** Newer versions of the web's request system that carry many downloads over one connection at once and recover better from lost data, helping deliver video pieces.
**Simple:** On shaky phone signal, one lost piece no longer holds up every download behind it, so the video keeps flowing.

### range requests (HTTP byte range)
**Meaning:** Partial-content requests letting servers deliver chosen byte ranges of files or segments.
**Usage:** "Range requests power seeking in progressive MP4 playback."
**Related:** progressive download, seeking
**Plain:** A web request asking for only a chosen part of a file, by byte position, instead of the whole thing.
**Simple:** You drag a video's slider to the middle, and the app downloads only that part of the file.

### byte-range segments (DASH/HLS)
**Meaning:** Segments addressed as byte ranges within one large media file instead of separate files.
**Usage:** "Byte-range segments reduce file counts on huge catalogues."
**Related:** segment, single-file packaging
**Plain:** Video pieces identified as byte positions inside one big file, instead of being stored as separate small files.
**Simple:** Instead of a hundred chapter booklets, one book where each chapter is found as "pages 40 to 52".

### single-file packaging
**Meaning:** Storing one media file per rendition and addressing segments by byte range.
**Usage:** "Single-file packaging simplifies storage but complicates CDN rules."
**Related:** byte-range segments, multi-file packaging
**Plain:** Storing each quality version as one media file and fetching pieces from it by byte position.
**Simple:** One long scroll per language; readers ask for "inches 10 to 20" instead of separate pages.

### multi-file packaging
**Meaning:** Storing each segment as its own object, the common CMAF/HLS layout.
**Usage:** "Multi-file packaging maps naturally onto object storage and CDNs."
**Related:** single-file packaging, segment
**Plain:** Storing every video piece as its own separate file, the usual layout for CMAF and HLS.
**Simple:** A photo album where every picture is its own loose print in a numbered sleeve.

### ingest protocol (RTMP/SRT/WebRTC)
**Meaning:** The transport by which live sources hand feeds to encoders.
**Usage:** "Choose the ingest protocol by latency and loss tolerance, not habit."
**Related:** RTMP, SRT, WHIP
**Plain:** The method a live source, like a camera or streaming app, uses to hand its feed to the servers that compress it for viewers.
**Simple:** A gamer's app sends live gameplay to the streaming site, whose servers then prepare it for viewers.

### contribution encoding
**Meaning:** High-quality encoding of a venue feed for transport to the encoding head-end.
**Usage:** "Contribution encoding quality caps everything downstream."
**Related:** contribution feed, mezzanine codec
**Plain:** Compressing a live feed from a venue at high quality to send it to the central facility where the final versions are made.
**Simple:** A stadium camera sends a crisp, detailed feed to the TV studio, which later makes smaller copies for viewers.

### distribution encoding
**Meaning:** The final per-viewer renditions produced for CDN delivery after contribution.
**Usage:** "Contribution is intermediate; distribution encoding is what viewers see."
**Related:** encoding ladder, transcode
**Plain:** Making the final quality versions of a video that viewers receive through content delivery networks (servers spread around the world), after the high-quality feed arrives.
**Simple:** The studio turns one crisp feed into phone-size, laptop-size and TV-size versions for viewers.

### origin server (streaming origin)
**Meaning:** The system generating and storing segments that CDNs pull from.
**Usage:** "Origin shield rules decide how many CDN edges hit the origin."
**Related:** CDN, origin shield, segment
**Plain:** The main server that creates and stores video pieces, which content delivery networks (servers spread around the world) then fetch and pass to viewers.
**Simple:** A central bakery bakes all the bread; neighborhood shops pick up loaves from it to sell.

### shield / midgress (origin concepts)
**Meaning:** Intermediate caching or pull layers reducing origin load from many edge caches.
**Usage:** "Origin shields keep a premiere spike from melting the origin."
**Related:** origin server, CDN tier
**Plain:** A middle layer of caches (stored copies) between many edge servers and the main server, so the edges fetch from it instead of all hitting the main server.
**Simple:** Shops get bread from a regional warehouse instead of every shop calling the central bakery at once.

### pull vs push packaging
**Meaning:** Whether edges pull segments from origin on demand or the origin pushes them out.
**Usage:** "Pull packaging scales better for long-tail catalogues."
**Related:** origin server, JIT packaging
**Plain:** Whether nearby servers fetch video pieces from the main server only when viewers ask, or the main server sends pieces out to them ahead of time.
**Simple:** A shop orders a book only when a customer asks for it, or the publisher ships every new book to all shops.

### live origin / packager
**Meaning:** The live system segmenting, packaging and publishing manifests for an event.
**Usage:** "The live packager is where CMAF chunks get their timings."
**Related:** packaging, CMAF
**Plain:** The live system that slices an event's incoming video into short pieces, packages them, and keeps publishing the updated list of pieces that players read.
**Simple:** During a live match, a machine slices the game into short clips and keeps updating the menu so every phone grabs the newest clip.

### packager (streaming packager)
**Meaning:** Software converting encoded streams into HLS/DASH/CMAF packages with manifests and DRM.
**Usage:** "The packager, not the encoder, owns segment boundary correctness."
**Related:** packaging, transmuxing
**Plain:** Software that takes already-compressed video and turns it into ready-to-stream formats, adding the list of pieces (a manifest) and the copy protection that players need.
**Simple:** A finished movie goes in; out come neat numbered clips plus a menu card telling any phone which clip to play next.

### packaging (streaming sense)
**Meaning:** Segmenting and wrapping encoded renditions into a deliverable streaming format.
**Usage:** "Packaging bugs look like encoder bugs to everyone downstream."
**Related:** packager, CMAF, segment
**Plain:** The step that cuts already-compressed video versions into pieces and wraps them in a format players can stream. It comes after compression, not before.
**Simple:** Like cutting a baked cake into labeled slices and boxing them, so each guest's plate gets the right slice.

### multi-DRM packaging
**Meaning:** Packaging one set of segments so multiple DRM systems can protect them, via common encryption.
**Usage:** "Multi-DRM packaging avoids storing three encrypted copies of everything."
**Related:** CENC, Widevine, FairPlay
**Plain:** Video pieces are packaged and locked once using a shared encryption scheme, so several different copy-protection systems can each unlock the same files instead of needing separate copies.
**Simple:** One locked box of movie clips opens with an Apple key, a Google key or a Microsoft key, so the store keeps just one box.

### common encryption (CENC)
**Meaning:** The shared scrambling scheme letting one packaged asset be licensed by several DRM systems.
**Usage:** "CENC is why a single CMAF package serves every DRM vendor."
**Related:** DRM, multi-DRM packaging, encryption key
**Plain:** A shared way of scrambling video so one packaged copy can be unlocked by several different copy-protection systems, each issuing its own permission to play.
**Simple:** One locked mailbox with a slot that fits keys from three different landlords, so each tenant opens the same box.

### LL-DASH (low-latency DASH)
**Meaning:** DASH low-latency mode using chunked transfer, availability windows and stricter timing.
**Usage:** "LL-DASH brings HLS-style latency to the DASH ecosystem."
**Related:** DASH, CMAF chunk, chunked transfer
**Plain:** A faster mode of the DASH streaming format. Video is sent in small chunks while still being made, with stricter timing about when each piece is ready.
**Simple:** A live match is sent to your phone in tiny bits while it's still being filmed, so the goal shows up seconds after it happens.

### WebSocket signalling for streaming
**Meaning:** Persistent bidirectional signalling channels used to negotiate WebRTC streaming sessions.
**Usage:** "WebSocket signalling carries the SDP exchange for each viewer session."
**Related:** WebRTC, SDP, signalling
**Plain:** An always-open, two-way connection between viewer and server used to agree on how a live video call or stream will be set up, before any video flows.
**Simple:** Before a video call starts, two phones keep a phone line open, trading notes on which video format and route each can use.

### SDP (session description protocol, streaming use)
**Meaning:** The text format describing media lines, codecs and transport candidates in session setup.
**Usage:** "A malformed SDP offer is the classic failed WebRTC join."
**Related:** signalling, ICE, codec negotiation
**Plain:** A text format listing what a media session will use: which audio and video streams, which compression formats, and which network addresses each side can be reached at.
**Simple:** Before a video chat, each phone sends a short note: 'I can send video and sound, in these formats, reachable at these addresses.'

### session setup / join flow
**Meaning:** The exchange by which a client authenticates, negotiates media and begins receiving a stream.
**Usage:** "Most start-up latency for WebRTC is the join flow, not the media."
**Related:** signalling, SDP
**Plain:** The back-and-forth in which a viewer's app proves who it is, agrees on media settings with the server, and then starts receiving the stream.
**Simple:** You tap Join on a live class: the app shows your ticket, agrees on video quality, then the teacher appears.

### multicast streaming (IP multicast)
**Meaning:** One-to-many network delivery where routers replicate a stream only where receivers exist.
**Usage:** "Multicast is unbeatable inside a managed network; useless on the public internet."
**Related:** broadcast, CDN, unicast
**Plain:** One stream is sent once, and network routers make copies only along paths that lead to someone watching, instead of the sender sending a separate copy to each viewer.
**Simple:** A teacher reads one story aloud; hallway speakers switch on only in classrooms where children are actually listening.

### unicast streaming
**Meaning:** One-to-one delivery of a stream copy per viewer, the public-internet default.
**Usage:** "Unicast scales by CDN, not by network replication."
**Related:** multicast, CDN
**Plain:** Each viewer gets their own separate copy of the stream sent directly to them. This is the normal way video travels over the public internet.
**Simple:** A pizza shop delivers a separate pizza to each house that ordered, even when ten neighbors ordered the same one.

### broadcast streaming (in IP contexts)
**Meaning:** Sending the same stream to all receivers, historically via satellite or managed multicast.
**Usage:** "Broadcast streaming economics differ completely from unicast CDN delivery."
**Related:** multicast, contribution, distribution
**Plain:** The same stream is sent to every receiver at once, traditionally over satellite or a closely controlled private network, rather than a separate copy per viewer.
**Simple:** A radio tower plays one song, and every radio tuned in hears it at the same moment.

### ABR client (player logic)
**Meaning:** The player-side algorithm choosing renditions based on throughput and buffer state.
**Usage:** "The ABR client, not the server, decides what the viewer watches."
**Related:** ABR heuristics, throughput estimation
**Plain:** Code inside the video player that keeps choosing which quality version to download next, based on how fast downloads are going and how much video is already saved up.
**Simple:** Your train enters a tunnel; the player notices downloads slowing and quietly switches the show to a blurrier version so it keeps playing.

### throughput estimation
**Meaning:** Measuring recent download speeds to predict what rendition the network can sustain.
**Usage:** "Aggressive throughput estimation causes oscillation between rungs."
**Related:** ABR heuristics, bandwidth estimation
**Plain:** The player measures how fast recent pieces downloaded and uses that to guess which video quality the connection can keep up with next.
**Simple:** The last few clips downloaded quickly, so the app guesses it can handle the sharp version of the next clip.

### manifest updating (live)
**Meaning:** Regenerating and publishing playlists/MPDs as live segments become available.
**Usage:** "Manifest updating cadence is a latency knob in its own right."
**Related:** media playlist, live origin
**Plain:** During a live stream, the server keeps rewriting and republishing the list of available video pieces each time new pieces are ready, so players can find them.
**Simple:** A café's chalkboard menu gets a new line every few minutes as each fresh batch of muffins comes out of the oven.

### event playlist (@EVENT / VOD playlist)
**Meaning:** A complete live playlist retained from start, allowing full-event catch-up from the beginning.
**Usage:** "Event playlists let late joiners rewind to kick-off."
**Related:** media playlist, DVR window
**Plain:** A live playlist that keeps every piece from the start of the event instead of dropping old ones, so viewers can jump back to the beginning.
**Simple:** You join a concert stream late and drag the slider all the way back to watch the opening song.

### discontinuity sequence
**Meaning:** A counter in HLS incremented at discontinuities so players can detect track changes.
**Usage:** "Bump the discontinuity sequence whenever the rendition structure changes."
**Related:** discontinuity, media playlist
**Plain:** A counter in an HLS playlist that goes up each time the stream has a break, such as a switch in format or source, so players know to reset rather than glitch.
**Simple:** A TV show cuts to an ad from another company; a number ticks up so your player knows the picture is about to change.

### target duration (#EXT-X-TARGETDURATION)
**Meaning:** The HLS playlist tag that gives an upper limit for the length of the media segments, in whole seconds. Players use it to decide how often to reload a live playlist and how far from the live edge to start.
**Usage:** "One segment is longer than the target duration, so strict players reject the playlist."
**Related:** media playlist, segment duration
**Plain:** A line in an HLS playlist stating the longest any video piece will run. Players use it to plan how much to buffer and how often to check for updates.
**Simple:** A playlist promises no clip runs longer than a set limit, so your phone plans how much to save up around that limit.

### media sequence number
**Meaning:** The HLS counter numbering segments so clients can detect gaps and slides.
**Usage:** "A skipped media sequence number means a vanished segment."
**Related:** media playlist, sliding window
**Plain:** A counter in an HLS playlist numbering the video pieces in order, so a player can spot when a piece is missing or older pieces have dropped off the list.
**Simple:** Clips arrive numbered 41, 42, 44. The player notices 43 never showed up.

### playlist type (VOD/EVENT)
**Meaning:** HLS declarations of whether a playlist is complete, an event recording, or a sliding live window.
**Usage:** "Mislabelled playlist type makes players treat a finished VOD as live."
**Related:** event playlist, media playlist
**Plain:** A label in an HLS playlist saying whether it is a finished recording, a growing event that keeps everything, or a moving live window that drops old pieces.
**Simple:** A playlist marked finished lets you skip to the end; one marked live keeps adding new clips as you watch.

### live streaming (live video)
**Meaning:** Delivering video to viewers while it is being captured, through ingest, real-time encoding, packaging and CDN delivery. Latency from camera to screen ranges from tens of seconds with standard HLS to under a second with WebRTC.
**Usage:** "For live streaming we need redundant encoders; there's no second take if one dies."
**Related:** glass-to-glass latency, live encoding, low-latency streaming, ingest
**Plain:** Sending video over the internet to viewers as it happens, so they watch an event at nearly the same time it takes place.
**Simple:** Watching a football match online as it is played, not a recording afterward.

### MP4 (ISO base media file format, ISOBMFF)
**Meaning:** The widely used container format (MPEG-4 Part 14) built on the ISO base media file format, holding video, audio, subtitles and metadata in nested boxes like ftyp, moov and mdat. Fragmented MP4 and CMAF use the same box structure.
**Usage:** "Move the moov box to the front of the MP4 so playback can start before the download finishes."
**Related:** fragmented MP4 (fMP4), moov box, container (media container), CMAF (common media application format)
**Plain:** MP4 is the most common video file type. It packs the picture, sound and extra details into one file in labelled sections.
**Simple:** A labelled lunchbox with separate compartments for the sandwich, fruit and note.

### video on demand (VOD)
**Meaning:** Pre-recorded media that viewers can start, pause and seek whenever they want, as opposed to live streaming. VOD assets are encoded and packaged ahead of time, allowing slower, higher-quality encoding.
**Usage:** "For VOD we can afford two-pass encoding; live has to settle for single pass."
**Related:** live streaming, VOD encoding (file-based encoding), live vs VOD packaging, OTT (over-the-top streaming)
**Plain:** VOD (video on demand) means videos stored ready for you to watch any time you like, rather than at a scheduled broadcast time.
**Simple:** Picking a film from a streaming library tonight instead of waiting for it on TV.

### audio track selection (multi-language audio, alternate audio)
**Meaning:** Offering several audio renditions of the same content, such as dubbed languages, audio description or commentary, and letting the player or user choose. HLS uses EXT-X-MEDIA groups and DASH uses separate audio adaptation sets.
**Usage:** "Add the Spanish dub as an alternate audio rendition and default the track from the device language."
**Related:** HLS (HTTP Live Streaming), DASH (Dynamic Adaptive Streaming over HTTP), forced subtitles (forced narratives), audio description
**Plain:** A video offers several soundtracks, such as different languages or a narrated version for blind viewers, and you pick which one to hear.
**Simple:** On a DVD menu you pick English, French or a director's commentary; the picture stays the same, only the sound changes.

### codecs string (RFC 6381 codec identifiers)
**Meaning:** A precise text identifier for a codec, profile and level, such as avc1.64001f or mp4a.40.2, defined by RFC 6381. It appears in HLS and DASH manifests and MIME types so players can check support before downloading.
**Usage:** "Fix the CODECS attribute in the master playlist; it says avc1.42e01e but the stream is High profile."
**Related:** codec (coder-decoder), HLS (HTTP Live Streaming), Media Capabilities API (decoding support detection), MIME type
**Plain:** A short code that names exactly which kind of compression a video uses, so a player can tell in advance whether it can play it.
**Simple:** Like a battery label such as AA, 1.5 V; you check it before buying to know it fits your remote.

### EXT-X-PROGRAM-DATE-TIME and EXT-X-DATERANGE (HLS timed metadata tags)
**Meaning:** HLS playlist tags: PROGRAM-DATE-TIME maps a segment to absolute wall-clock time, and DATERANGE marks timed events such as ad breaks, SCTE-35 signals or chapters with start time, duration and attributes.
**Usage:** "Use EXT-X-PROGRAM-DATE-TIME to sync the live score overlay and DATERANGE to mark the ad break."
**Related:** HLS (HTTP Live Streaming), timed metadata (ID3 in HLS, emsg in DASH), SCTE-35 (ad cue markers, splice information), server-side ad insertion (SSAI) delivery
**Plain:** Labels inside a streaming playlist that say what real-world time each piece of video was recorded, and mark special moments such as ad breaks.
**Simple:** Like a recorded match where captions say what time it was live, plus sticky notes marking where the halftime ads go.

### ingest server (ingest point)
**Meaning:** The server that receives a broadcaster's contribution stream, typically over RTMP, SRT or WebRTC, authenticates it with a stream key, and hands it to transcoding and packaging. Platforms run ingest points in many regions close to broadcasters.
**Usage:** "Point OBS at the nearest ingest server; the far one drops packets and causes encoder buffering."
**Related:** ingest protocol (RTMP/SRT/WebRTC), stream key (ingest key), media server (streaming media server), transcoding
**Plain:** The receiving computer that a live streamer sends their video to first, before it is processed and sent out to viewers.
**Simple:** Like the post office counter where you hand in a parcel; from there it gets sorted and delivered to everyone.

### media server (streaming media server)
**Meaning:** Server software that ingests, transcodes, packages, records or relays live and on-demand audio and video over protocols such as RTMP, SRT, RTSP, WebRTC, HLS and DASH. It sits between sources and players or a CDN.
**Usage:** "Run a media server next to the cameras to pull RTSP and repackage it as HLS for the browser."
**Related:** ingest server (ingest point), RTSP (Real Time Streaming Protocol), HLS (HTTP Live Streaming), SFU (Selective Forwarding Unit)
**Plain:** Software that receives video and sound, converts them into formats players understand, and sends them out to many viewers.
**Simple:** Like a radio station's control room that takes in feeds from studios and phone lines and sends one clean broadcast out.

### multistreaming (restreaming, simulcasting to platforms)
**Meaning:** Sending one live broadcast to several streaming platforms at once, either by encoding multiple outputs locally or by pushing one stream to a relay service that fans it out to each platform's ingest server.
**Usage:** "Use a restreaming relay so the creator uploads once and we fan out to all three platforms."
**Related:** ingest server (ingest point), stream key (ingest key), RTMP (real-time messaging protocol)
**Plain:** Broadcasting one live video to several streaming websites at the same time, so viewers on each site can watch.
**Simple:** Like one speaker at a conference whose talk is relayed to three overflow rooms at once.

### RTSP (Real Time Streaming Protocol)
**Meaning:** A control protocol for starting, pausing and stopping media sessions, with the media itself usually carried over RTP. It is the standard way IP cameras, NVRs and many media servers expose live video.
**Usage:** "The camera only speaks RTSP, so the media server pulls it and repackages it for browsers."
**Related:** RTP (Real-time Transport Protocol), media server (streaming media server), IP camera
**Plain:** A way for devices like security cameras to let other programs start, pause and stop watching their live video.
**Simple:** Like a TV remote for a security camera: it tells the camera to play or stop, while the picture travels separately.

### stream key (ingest key)
**Meaning:** A secret token that identifies and authorizes a broadcaster's channel when pushing a live stream to an ingest server, usually appended to the RTMP URL. Anyone holding it can broadcast as that channel, so it must be kept private and be rotatable.
**Usage:** "Rotate the stream key; it was visible in the screenshot of the encoder settings."
**Related:** ingest server (ingest point), RTMP (real-time messaging protocol), secret rotation
**Plain:** A secret code a streamer pastes into their broadcasting software so the platform knows which channel the video belongs to.
**Simple:** Like the key to a radio studio: whoever has it can go on air under that station's name.

### timed metadata (ID3 in HLS, emsg in DASH)
**Meaning:** Data synchronized to the media timeline and carried in-band with the stream, such as ID3 tags in HLS segments or emsg boxes in DASH, used for ad markers, live scores, polls or quiz prompts. Players surface it as cue events at the right moment.
**Usage:** "Inject the quiz question as timed metadata so every viewer sees it exactly when the host asks."
**Related:** EXT-X-PROGRAM-DATE-TIME and EXT-X-DATERANGE (HLS timed metadata tags), SCTE-35 (ad cue markers, splice information), HLS (HTTP Live Streaming)
**Plain:** Extra information packed inside a video stream at exact moments, so the app can show something, like a poll or an ad, in sync with the picture.
**Simple:** During a live quiz show, the answer buttons pop up on your phone exactly when the host asks the question.

### broadcast standards (ATSC 3.0, DVB)
**Meaning:** Digital television transmission standards for terrestrial, cable and satellite delivery: ATSC is used mainly in North America and South Korea, DVB in Europe and much of the world. ATSC 3.0 is IP-based and supports HEVC, HDR and hybrid broadband delivery.
**Usage:** "The ATSC 3.0 feed is IP-based, so we can reuse our DASH packager for the broadcast path."
**Related:** MPEG-TS (transport stream), HEVC (High Efficiency Video Coding), DASH (Dynamic Adaptive Streaming over HTTP)
**Plain:** The agreed technical rules for sending TV over the air, cable or satellite, which differ between regions of the world.
**Simple:** Like different countries using different plug sockets; a TV built for one standard may not pick up channels in another.

### FLV (Flash Video container)
**Meaning:** A legacy container format from the Flash era that carries H.264 or older video with AAC or MP3 audio. Flash playback is gone, but FLV framing still lives on inside RTMP ingest.
**Usage:** "The ingest server unwraps the FLV tags from RTMP and remuxes the H.264 into fMP4."
**Related:** RTMP (real-time messaging protocol), transmuxing (remuxing light), MP4 (ISO base media file format, ISOBMFF)
**Plain:** An old video file format from the days of Flash web video. It is rarely used for files now but still carries live streams behind the scenes.
**Simple:** Like an old shipping crate design no store uses anymore, but the delivery trucks still load goods in it.

### mdat and sidx boxes (MP4 boxes)
**Meaning:** Structures in the ISO base media file format: mdat holds the raw media samples, while sidx is a segment index listing the byte offsets and durations of subsegments. Players use sidx to fetch DASH segments by HTTP byte range.
**Usage:** "The player issues a range request for the sidx first, then fetches each segment's moof and mdat by offset."
**Related:** MP4 (ISO base media file format, ISOBMFF), fragmented MP4 (fMP4), byte-range segments (DASH/HLS)
**Plain:** Named sections inside a video file: one holds the actual picture and sound data, and another is a table of contents saying where each part starts.
**Simple:** Like a book's chapters plus its contents page; the contents page lets you jump straight to page 214.

### Media over QUIC (MoQ)
**Meaning:** An emerging IETF protocol for live and interactive media delivered over QUIC or WebTransport using a publish-subscribe model with relays. It aims to combine near-WebRTC latency with CDN-style scale.
**Usage:** "We're prototyping MoQ to see if we can get sub-second latency without running an SFU fleet."
**Related:** QUIC, WebTransport, WebRTC (Web Real-Time Communication), low-latency streaming
**Plain:** A new internet standard in development for sending live video with very little delay to huge numbers of viewers at once.
**Simple:** Like upgrading from mailing match recordings to a live radio feed that still reaches a whole stadium of listeners.

### MPEG-TS over UDP and RTP (broadcast IP transport)
**Meaning:** Carrying MPEG transport stream packets over UDP, often multicast, or wrapped in RTP, for broadcast contribution, headends and IPTV. Forward error correction or SRT is often added because plain UDP has no retransmission.
**Usage:** "The headend receives the channels as MPEG-TS over multicast UDP, with FEC for packet loss."
**Related:** MPEG-TS (transport stream), RTP (Real-time Transport Protocol), SRT (Secure Reliable Transport), multicast streaming (IP multicast)
**Plain:** Sending TV channels across a network as a steady stream of small packets, without waiting to check that each one arrived.
**Simple:** Like broadcasting on a walkie-talkie: everyone tuned in hears it, but if a word is missed, nobody repeats it.

### WebTransport
**Meaning:** A browser API for low-latency, bidirectional communication with a server over HTTP/3 and QUIC, offering multiple reliable streams and unreliable datagrams without head-of-line blocking. It suits games, live media and real-time data.
**Usage:** "Move the game state updates to WebTransport datagrams so a lost packet doesn't stall the whole connection."
**Related:** HTTP/3, QUIC, WebSocket, Media over QUIC (MoQ)
**Plain:** A modern way for web pages to exchange data with a server very quickly in both directions, where one lost message does not hold up the rest.
**Simple:** Like several separate checkout lanes instead of one; if one customer's card fails, the other lanes keep moving.

### Enhanced RTMP (E-RTMP)
**Meaning:** An extension of RTMP and FLV, developed by the Veovera Software Organization, that adds signalling for codecs such as HEVC, AV1, VP9 and Opus, and for multiple tracks. Encoder and server must both support the features used; standard RTMP video was effectively tied to older codecs such as H.264.
**Usage:** "The ingest accepts HEVC only over Enhanced RTMP, so update the encoder first."
**Related:** RTMP, Enhanced Broadcasting, FLV, AV1
**Plain:** An update to an old live video method so that it can carry newer, more efficient video types.
**Simple:** An old railway line fitted with new signals so that modern trains can use it.

### MediaMTX
**Meaning:** An open-source, ready-to-run media server and proxy that receives and republishes live streams across protocols such as RTSP, RTMP, SRT, WebRTC and HLS. It is popular for making IP cameras viewable in a browser.
**Usage:** "Put MediaMTX in front of the RTSP cameras and read them over WebRTC in the dashboard."
**Related:** RTSP, media server, WHEP, transmuxing
**Plain:** A program that takes in a live video in one format and offers it in several others.
**Simple:** A travel adapter with every type of socket, but for live video.

### Shaka Packager
**Meaning:** An open-source command-line tool and library that packages encoded media for DASH and HLS and can encrypt it with common encryption. It does not transcode, so the input must already be encoded.
**Usage:** "Encode with FFmpeg, then let Shaka Packager write the CMAF segments and both manifests."
**Related:** packager, CMAF, CENC, FFmpeg
**Plain:** A tool that slices finished videos into pieces for streaming and can lock them. It does not change the picture.
**Simple:** A worker who cuts, wraps and labels cheese but never makes any.

### MP4 box (atom)
**Meaning:** The basic unit of the ISO base media file format: a size, a four-character type and a payload that may contain further boxes. Readers skip types they don't know. "Atom" is the older QuickTime name.
**Usage:** "Dump the MP4 boxes and check that moov comes before mdat."
**Related:** ftyp box (major brand), mdat and sidx boxes (MP4 boxes), sample table (stbl), Bento4 and GPAC (MP4Box)
**Plain:** A labeled block inside a video file. The file is built from many of these, some nested inside others.
**Simple:** Moving boxes with a label and a size written on each, and smaller boxes packed inside.

### ftyp box (major brand)
**Meaning:** The box near the start of an MP4-family file that names a major brand and compatible brands, telling readers which specifications the file follows. An unexpected brand can make a strict device refuse an otherwise normal file.
**Usage:** "The TV rejects it because of the major brand in the ftyp box, remux it."
**Related:** MP4 box (atom), mfra and styp boxes, container (media container)
**Plain:** A small tag at the front of a video file saying which flavor of the format it is.
**Simple:** The cover line saying which edition of a manual you're holding, before you read on.

### sample table (stbl)
**Meaning:** The set of boxes inside an MP4 track that lists, for every sample, its duration, size, position in the file, composition offset and whether it is a sync sample. Players use it to play and seek non-fragmented files.
**Usage:** "Seeking lands wrong because the sync entries in the sample table are missing."
**Related:** moov atom not found, MP4 box (atom), edit list (elst), timestamp
**Plain:** The detailed index of a video file: where every picture is and when it should appear.
**Simple:** A book's table of contents that lists every single paragraph with its page and reading order.

### edit list (elst)
**Meaning:** An MP4 box that maps the movie timeline onto a track's media, used to skip encoder priming samples, offset a track's start or remove frames without rewriting data. Players and tools that ignore it show sync offsets.
**Usage:** "Audio is a few frames late in one player only, it's ignoring the edit list."
**Related:** sample table (stbl), audio out of sync (audio desync), fast seek vs accurate seek (-ss position)
**Plain:** A note in a video file saying "start playing from here" or "begin this track a bit later".
**Simple:** Stage directions: skip the first line, and the violins come in two beats after the drums.

### mfra and styp boxes
**Meaning:** Helper boxes in fragmented MP4. The mfra box, at the end of a file, indexes random access points so players can find fragments. The styp box starts a media segment and declares its brands, as ftyp does for a whole file.
**Usage:** "The packager validator complains that our segments lack a styp box."
**Related:** ftyp box (major brand), MP4 box (atom), CMAF chunk
**Plain:** Two small helper parts in some video files: one is a finding aid, the other a label on each piece.
**Simple:** An index at the back of a book, and a title slip on each loose chapter.

### MIME type for streaming (application/vnd.apple.mpegurl)
**Meaning:** The Content-Type a server sends so clients know what they got: application/vnd.apple.mpegurl for HLS playlists, application/dash+xml for DASH manifests, video/mp4 for MP4 and fMP4, video/mp2t for transport stream segments. Wrong values can block playback.
**Usage:** "The bucket serves the m3u8 as text/plain, set the MIME type."
**Related:** CORS for video (cross-origin segments), source element and type attribute, HLS support in browsers (native HLS)
**Plain:** A label the server attaches to each file saying what kind of thing it is. MIME began as an email standard for the same purpose.
**Simple:** A sticker on a parcel reading "glass" or "food" so the receiver handles it correctly.

### EXT-X-STREAM-INF
**Meaning:** The HLS multivariant playlist tag that describes one variant stream with attributes such as BANDWIDTH, RESOLUTION, CODECS and FRAME-RATE, followed by the URI of its media playlist. Players use it to choose and switch quality.
**Usage:** "Add CODECS to each EXT-X-STREAM-INF line or some players pick blind."
**Related:** EXT-X-MEDIA, bandwidth attribute (BANDWIDTH, AVERAGE-BANDWIDTH), EXTINF
**Plain:** A line in a video's playlist file that describes one quality version and where to find it.
**Simple:** One row of a menu: portion size, ingredients and where to order it.

### EXT-X-MEDIA
**Meaning:** The HLS tag declaring alternative renditions, such as audio languages, subtitles, closed captions or video angles, grouped by GROUP-ID and referenced from variant streams. NAME, LANGUAGE, DEFAULT and AUTOSELECT shape what the player's menu offers.
**Usage:** "The German track is missing because its EXT-X-MEDIA group ID doesn't match the variants."
**Related:** EXT-X-STREAM-INF, subtitle and audio menu, audio ladder
**Plain:** A playlist line announcing an extra choice, such as another language or subtitles.
**Simple:** The program note saying headsets with French commentary are available for this show.

### EXTINF
**Meaning:** The HLS media playlist tag placed before each segment URI, giving that segment's duration in seconds, usually with decimals. Players add these up for the timeline and seeking, so values that don't match the real media cause drift.
**Usage:** "Every EXTINF says 6.000 but the segments run 6.4 seconds, fix the keyframe interval."
**Related:** EXT-X-ENDLIST, duration (media duration), EXT-X-MAP
**Plain:** A playlist line telling how long the next piece of video lasts.
**Simple:** The running time printed beside each track on an album sleeve.

### EXT-X-KEY
**Meaning:** The HLS tag saying how following segments are encrypted: the METHOD, such as NONE, AES-128 or SAMPLE-AES, the key URI and optionally an initialization vector and key format for DRM systems. It applies until another one changes it.
**Usage:** "The player fetches the EXT-X-KEY URI without auth and gets a 401."
**Related:** EXT-X-MAP, media key errors (EME key status), token (playback token)
**Plain:** A playlist line telling the player the following pieces are locked, and where to get the key.
**Simple:** A note on a row of lockers: these are locked, collect the key at the front desk.

### EXT-X-MAP
**Meaning:** The HLS tag giving the URI of the initialization section, which holds the codec and track setup that following segments need. It is required for fragmented MP4 segments, and a missing or wrong one leaves them undecodable.
**Usage:** "The fMP4 segments won't play, the playlist has no EXT-X-MAP."
**Related:** MP4 box (atom), EXTINF, MIME type for streaming (application/vnd.apple.mpegurl)
**Plain:** A playlist line pointing to the small setup file the player needs before it can read the video pieces.
**Simple:** The instruction leaflet you read once before any of the parts make sense.

### EXT-X-ENDLIST
**Meaning:** The HLS tag stating that the media playlist is complete and no segments will be added. With it a player treats the content as finished and seekable to the end. Without it the player keeps reloading, as for live.
**Usage:** "The recording still shows a LIVE badge, append EXT-X-ENDLIST when the stream stops."
**Related:** stale playlist (playlist not updating), duration (media duration), EXTINF
**Plain:** The "the end" line in a video playlist, telling the player to stop looking for more.
**Simple:** The words "last episode" so nobody sits waiting for next week's.

### SegmentTemplate ($Number$ and $Time$)
**Meaning:** The DASH manifest element that gives a URL pattern for segments, filled in with placeholders such as $RepresentationID$, $Number$ or $Time$. Players compute addresses instead of reading a list, so timing values must match what the packager writes.
**Usage:** "The 404s are from SegmentTemplate, startNumber is off by one."
**Related:** dash.js, 404 on live segments, clock drift (media clock drift)
**Plain:** A fill-in-the-blank web address the player uses to work out where each next video piece is.
**Simple:** "House number __ on Oak Street": count up and you find each one without a printed list.

### bandwidth attribute (BANDWIDTH, AVERAGE-BANDWIDTH)
**Meaning:** Values in bits per second that a manifest declares for each quality. In HLS, BANDWIDTH is the peak segment bitrate and AVERAGE-BANDWIDTH the average, audio and container overhead included. Understated peaks make players choose a level they can't sustain.
**Usage:** "Set BANDWIDTH from the measured peak, not the encoder target, or players will stall."
**Related:** EXT-X-STREAM-INF, throughput, content-aware encoding (CAE)
**Plain:** A number telling the player how much internet speed each quality version needs.
**Simple:** A suitcase tag giving the weight, so you know before lifting whether you can manage it.

### stale playlist (playlist not updating)
**Meaning:** A live media playlist that no longer gains new segments, because the encoder or packager stopped or a cache keeps serving an old copy. Players reach the last segment and stall. Compare the sequence number at the origin and at the edge.
**Usage:** "Origin is fine, the edge has a stale playlist cached."
**Related:** cache (media cache), 404 on live segments, failover (stream failover)
**Plain:** The list of video pieces for a live show has stopped growing, so the player runs out and waits.
**Simple:** A departure board frozen an hour ago: trains may be running, but you're reading old news.

### live latency drift
**Meaning:** A viewer's distance behind the live edge slowly growing, usually because each stall or pause adds delay that isn't recovered, or clocks differ. Players counter it by speeding up slightly or skipping ahead once it passes a limit.
**Usage:** "After two hours some viewers are thirty seconds behind, that's live latency drift."
**Related:** latency catch-up (live speed-up), latency (stream latency), buffer (media buffer)
**Plain:** The longer you watch a live show, the further behind real time you can slip.
**Simple:** Pause a football match for the doorbell twice and you're now minutes behind the neighbors.

### latency catch-up (live speed-up)
**Meaning:** A player technique that raises playback speed slightly, often a few percent with pitch preserved, to return toward the target distance from the live edge. Larger gaps are closed by seeking. It needs enough buffer to speed through.
**Usage:** "Enable latency catch-up but cap it, people notice music running fast."
**Related:** live latency drift, latency (stream latency), dash.js
**Plain:** The player runs a tiny bit faster than normal until it's close to the live moment again.
**Simple:** A walker who fell behind the group steps a little quicker instead of sprinting.

### RTP payload type
**Meaning:** A seven-bit field in each RTP packet identifying the format of its contents. A few numbers are fixed by standard, while codecs such as Opus or H.264 get dynamic numbers agreed in SDP for that session.
**Usage:** "The receiver drops everything because the payload type doesn't match what the SDP offered."
**Related:** RTP sequence number, SSRC (synchronization source), packetization
**Plain:** A small number on each packet saying how its sound or picture was compressed. RTP is the Real-time Transport Protocol.
**Simple:** A colored sticker on parcels, where both sides agreed beforehand that blue means audio.

### SSRC (synchronization source)
**Meaning:** A 32-bit identifier, chosen randomly, that marks which source an RTP packet belongs to, so audio, video and several senders sharing a connection can be told apart. Statistics and media servers are keyed on it.
**Usage:** "The SFU rewrites the SSRC when switching layers, so the receiver sees one continuous track."
**Related:** RTP payload type, RTP sequence number, webrtc-internals
**Plain:** A random ID number showing which microphone or camera stream a packet came from.
**Simple:** Each runner's bib number lets officials sort the crowd crossing the line.

### RTP sequence number
**Meaning:** A 16-bit counter that increases by one with each packet from a source. Receivers use it to detect loss, put reordered packets back in order and request retransmission. It wraps around to zero, which code must handle.
**Usage:** "Gaps in the RTP sequence numbers show the loss happens before the media server."
**Related:** RTP timestamp, SSRC (synchronization source), robotic voice (choppy audio)
**Plain:** Each packet of a live call is numbered, so the other side can spot missing or shuffled ones.
**Simple:** Numbered pages sent one at a time: if 7 never arrives, you know exactly what to ask for.

### RTP timestamp
**Meaning:** The field giving the sampling instant of a packet's content in units of the codec's clock, such as 90 kHz for video. Packets of one frame share it. RTCP sender reports map it to wall-clock time to align audio with video.
**Usage:** "Lip sync is off because nobody uses the sender reports to line up the RTP timestamps."
**Related:** RTP sequence number, timestamp, audio out of sync (audio desync), clock drift (media clock drift)
**Plain:** A time mark on each packet saying when its sound or picture was captured.
**Simple:** The time stamped on holiday photos, which lets you match them with a recording from the same day.

### packetization
**Meaning:** Splitting or grouping coded media into packets that fit the network, following the codec's payload format. A large video frame is fragmented across many packets, and losing one can spoil the whole frame unless it is resent or protected.
**Usage:** "The H.264 packetization mode differs between the two ends."
**Related:** compressed bitstream, RTP payload type, RTP sequence number
**Plain:** Cutting sound and video data into small parcels that can travel over a network.
**Simple:** Shipping a large wardrobe as several flat boxes: lose one and you can't finish building it.

### RTMP handshake
**Meaning:** The opening exchange on an RTMP connection, in which client and server swap fixed-format blocks, named C0 to C2 and S0 to S2, before any commands. Only after it can the encoder connect and publish. Failures often mean a wrong port or a TLS mismatch.
**Usage:** "The RTMP handshake times out, check whether the server expects rtmps."
**Related:** RTMP chunk stream, NGINX RTMP module, going live (start streaming)
**Plain:** The greeting two computers exchange before a live video can be sent with RTMP, the Real-Time Messaging Protocol.
**Simple:** Saying hello and hearing hello back on the phone before you start talking.

### RTMP chunk stream
**Meaning:** The layer of RTMP that cuts audio, video and command messages into small chunks with compact headers and interleaves them on one TCP connection, so a large video frame doesn't block audio. The chunk size can be renegotiated.
**Usage:** "The parser breaks because it ignores the new chunk size on the RTMP chunk stream."
**Related:** RTMP handshake, packetization, CMAF chunk
**Plain:** RTMP slices its messages into little pieces and mixes them, so sound keeps flowing while a big picture is sent.
**Simple:** A checkout where the clerk lets a customer with one item slip in between a huge cart's batches.

### SRT caller, listener and rendezvous
**Meaning:** The three ways to set up an SRT connection. A caller initiates, a listener waits on a port, and in rendezvous mode both sides connect to each other at once to cross firewalls. This is independent of which side sends the video.
**Usage:** "Make the cloud side the listener and the venue the caller, then no port forwarding on site."
**Related:** SRT latency setting, gateway (media gateway), media server (streaming media server)
**Plain:** Rules for who makes the first contact when setting up an SRT video link. SRT means Secure Reliable Transport.
**Simple:** One person phones, the other waits by the phone, or both dial each other at an agreed moment.

### SRT latency setting
**Meaning:** The delay buffer in milliseconds that SRT keeps so lost packets can be resent before they are needed. It is usually set to several times the round-trip time, more on lossy links, and the higher of the two sides' values applies.
**Usage:** "Raise the SRT latency setting to 800 ms, the link from the venue keeps losing packets."
**Related:** SRT caller, listener and rendezvous, latency budget, packetization
**Plain:** A waiting window that gives missing bits time to be sent again. Longer is safer but adds delay.
**Simple:** Holding dinner a few minutes so a late guest can still join before it's served.

### Zixi
**Meaning:** A commercial protocol and software platform for moving live video reliably over the public internet or other lossy networks, using retransmission, error correction and bonding, with tools to manage and monitor broadcast contribution and distribution.
**Usage:** "The partner only hands off over Zixi, so we need a gateway that speaks it."
**Related:** SRT latency setting, gateway (media gateway), redundancy (stream redundancy)
**Plain:** A paid product that helps broadcasters send live video over the internet without it breaking up.
**Simple:** A courier firm that tracks every parcel and resends lost ones, hired for valuable deliveries.

### Smooth Streaming (Microsoft Smooth Streaming)
**Meaning:** Microsoft's adaptive streaming over HTTP, using fragmented MP4 and an XML client manifest, once common with Silverlight and on some TVs. It has largely been replaced by HLS and DASH and survives mainly in legacy services.
**Usage:** "One old set-top model only takes Smooth Streaming, so the packager still produces it."
**Related:** HDS (HTTP Dynamic Streaming), set-top box (streaming stick), container (media container)
**Plain:** An older Microsoft way of sending video that changes quality to suit your connection.
**Simple:** An old cassette format: a few machines still play it, but new ones use something else.

### HDS (HTTP Dynamic Streaming)
**Meaning:** Adobe's adaptive streaming format for Flash Player, using F4M manifests and fragmented files over HTTP. It went out of use along with Flash, and remaining HDS outputs are usually migrated to HLS or DASH.
**Usage:** "Remove the HDS output from the packager, nothing has played it in years."
**Related:** Smooth Streaming (Microsoft Smooth Streaming), LHLS (community low-latency HLS), MIME type for streaming (application/vnd.apple.mpegurl)
**Plain:** A retired method Adobe used for streaming video to its Flash plugin.
**Simple:** A key for a lock that has since been removed from the door.

### LHLS (community low-latency HLS)
**Meaning:** A community approach to lower HLS delay that advertises upcoming segments early and delivers them with chunked transfer while they are produced. It preceded Apple's official Low-Latency HLS, which works differently with partial segments, and is rarely used now.
**Usage:** "That player option is for old LHLS, our packager does Apple's low-latency version."
**Related:** CMAF chunk, latency (stream latency), HLS support in browsers (native HLS)
**Plain:** An early, unofficial trick for making live video arrive sooner, before an official version existed.
**Simple:** A homemade shortcut across a field that people used until a proper path was built.

### NGINX RTMP module
**Meaning:** A third-party module for the NGINX web server that accepts RTMP publishing and can relay it, record it or package it as HLS or DASH, often calling FFmpeg for transcoding. It is a popular simple self-hosted ingest, though it sees limited maintenance.
**Usage:** "Stand up the NGINX RTMP module to test OBS locally before paying for a service."
**Related:** RTMP handshake, SRS (Simple Realtime Server), Wowza Streaming Engine, relay
**Plain:** An add-on that lets a common free web server receive live video.
**Simple:** Adding a loading dock to a shop so it can also take deliveries of a new kind.

### Wowza Streaming Engine
**Meaning:** A commercial, self-hosted media server that ingests protocols such as RTMP, SRT and WebRTC, can transcode and repackage to formats such as HLS and DASH, and is extended with Java modules and a REST API.
**Usage:** "Write the auth check as a Wowza module so bad stream keys are rejected at ingest."
**Related:** SRS (Simple Realtime Server), NGINX RTMP module, gateway (media gateway)
**Plain:** Paid software you run yourself that receives live video and prepares it for viewers.
**Simple:** A ready-fitted broadcast control room in a box that you install in your own building.

### SRS (Simple Realtime Server)
**Meaning:** An open-source media server written in C++ that handles RTMP, WebRTC, HLS, HTTP-FLV and SRT, converting between several of them. It is used for self-hosted live streaming and low-latency setups.
**Usage:** "SRS can take the OBS RTMP feed and hand it to browsers over WebRTC."
**Related:** NGINX RTMP module, Wowza Streaming Engine, Pion
**Plain:** A free server program that receives live video in one way and can pass it on in others.
**Simple:** A switchboard operator who takes a call on one line and connects it through on another.

### Bento4 and GPAC (MP4Box)
**Meaning:** Two open-source toolkits for MP4 and streaming packaging. Bento4 offers command line tools such as mp4dump and mp4dash, and GPAC provides MP4Box for muxing, fragmenting, inspecting boxes and producing DASH and HLS.
**Usage:** "Run mp4dump from Bento4 to see why the init segment looks wrong."
**Related:** MP4 box (atom), EXT-X-MAP, sample table (stbl)
**Plain:** Free tools for looking inside video files and cutting them up for streaming.
**Simple:** A watchmaker's kit: open the case, see each part and reassemble it in a new arrangement.
