# Streaming basics

Basic words of digital video, audio and streaming.

### streaming (media streaming)
**Meaning:** Delivering audio or video so playback starts while the rest is still on its way. The player keeps a small buffer and usually switches quality to match the connection. It covers both on-demand libraries and live broadcasts.
**Usage:** "Don't make them download the whole lecture, set up streaming."
**Related:** buffer (media buffer), bandwidth, encoding (video encoding), media server (streaming media server)
**Plain:** Watching or listening while the file is still arriving, without waiting for all of it.
**Simple:** Drinking from a running tap instead of waiting for the whole bucket to fill first.

### digital video
**Meaning:** Moving pictures stored as a sequence of frames with timing, each frame a grid of pixels. Raw video is enormous, so it is nearly always compressed with a codec and packed with audio into a container.
**Usage:** "Digital video looks like one file, but picture and sound are separate tracks inside."
**Related:** frame (video frame), compression (media compression), container (media container), digital audio
**Plain:** A video as a computer keeps it: many still pictures shown quickly, usually squeezed to save space.
**Simple:** A huge flip book, stored cleverly so that mostly the changes between pages are written down.

### digital audio
**Meaning:** Sound stored as samples of a waveform taken many thousands of times per second, typically compressed with codecs such as AAC or Opus. In a stream it is its own track, synchronized with video by timestamps.
**Usage:** "The digital audio is 44.1 kHz and the project is 48 kHz, resample it before it drifts."
**Related:** channel (audio channel, stream channel), audio ladder, audio out of sync (audio desync)
**Plain:** Sound turned into numbers so computers can save and send it.
**Simple:** Tracing a wavy line by marking thousands of dots along it every second, then joining them again.

### stream
**Meaning:** A continuous, timed flow of media data. It can mean one track inside a file, such as the English audio, or a whole live broadcast from a creator to viewers, so say which one you mean.
**Usage:** "The file has three streams: one video and two audio."
**Related:** streaming (media streaming), container (media container), FFmpeg stream mapping (-map), source (input source)
**Plain:** Sound or video flowing bit by bit, either one part of a file or a whole live show.
**Simple:** A river of small pieces in the right order, which you enjoy as it passes.

### frame (video frame)
**Meaning:** One picture in a video, with a timestamp saying when to show it. In compressed form a frame may be complete on its own or only describe differences from others, which affects seeking, editing and recovery from loss.
**Usage:** "Export the frame at ten seconds as the thumbnail."
**Related:** pixel, timestamp, frame timing (frame pacing), decoding (video decoding)
**Plain:** A single still picture out of the many that make a video move.
**Simple:** One page of a flip book.

### resolution (video resolution)
**Meaning:** The width and height of the picture in pixels, such as 1920x1080, often shortened to 1080p. It sets an upper bound on detail, but a high resolution at too low a bitrate can look worse than a smaller, well-fed one.
**Usage:** "At 2 Mbps drop the resolution to 720p, it'll look cleaner."
**Related:** pixel, bandwidth, quality selector (quality menu), file size (video file size)
**Plain:** How many dots the picture is wide and tall. More dots can show finer detail.
**Simple:** A mosaic with more, smaller tiles can show a face better, provided there's enough care spent on each.

### pixel
**Meaning:** The smallest element of a picture. In video, brightness is usually stored for every pixel while color is shared between neighbors, a technique called chroma subsampling, and each value has a bit depth such as 8 or 10 bits.
**Usage:** "The red text looks smeared because color is shared across pixels in 4:2:0."
**Related:** resolution (video resolution), stride (pitch, line size), frame (video frame)
**Plain:** One tiny dot of the picture with its own brightness and color.
**Simple:** A single bead in a bead picture.

### bandwidth
**Meaning:** The amount of data per second a connection can carry, measured in bits per second. A stream's bitrate must fit below the viewer's available bandwidth with some headroom, or the buffer drains and playback stalls or drops in quality.
**Usage:** "The top rendition needs more bandwidth than most phones get on the train."
**Related:** throughput, buffer (media buffer), upload speed (upstream bandwidth), bitrate cap (quality cap)
**Plain:** How much your internet connection can carry each second. More means sharper video without waiting.
**Simple:** The width of a pipe: a thin one can't fill the bath as fast as the water drains.

### throughput
**Meaning:** The data rate a player actually achieves, measured as segment size divided by download time. Adaptive players estimate it over recent segments to pick the next quality, and very small or cached responses can skew the estimate.
**Usage:** "Measured throughput is fine, so the stalls aren't the network, look at decoding."
**Related:** bandwidth, buffer (media buffer), CMAF chunk
**Plain:** How fast the video is really arriving, as opposed to how fast your connection could be in theory.
**Simple:** The road allows 100, but what counts for arrival is the speed you managed in traffic.

### latency (stream latency)
**Meaning:** The delay from something happening in front of the camera to the viewer seeing it. Encoding, segment length, CDN and player buffer all add to it, ranging from under a second with WebRTC to many seconds with ordinary HLS or DASH.
**Usage:** "Chat gets spoiled by the neighbors, get stream latency under five seconds."
**Related:** latency budget, buffer (media buffer), live chat, live latency drift
**Plain:** How far behind real life the live picture is.
**Simple:** Your neighbor cheers for the goal while your screen still shows the player running toward the net.

### latency budget
**Meaning:** A target for total delay, divided into allowances for capture, encoding, upload, processing, delivery, player buffer and display. It shows where time goes and forces choices, since shrinking one stage's buffer usually lowers resilience.
**Usage:** "We have two seconds in the latency budget and the player buffer already eats all of it."
**Related:** latency (stream latency), buffer (media buffer), SRT latency setting
**Plain:** A plan that says how much delay each step from camera to screen is allowed to add.
**Simple:** Leaving for a train: so many minutes to dress, walk and buy a ticket, and they must add up.

### buffer (media buffer)
**Meaning:** Media held ready ahead of the playback position, or between pipeline stages, to absorb uneven delivery and processing. A bigger buffer resists network dips but adds delay and memory use. When it runs empty, playback stalls.
**Usage:** "The buffer drops to zero every time the Wi-Fi hiccups."
**Related:** latency (stream latency), throughput, queue (media queue), QuotaExceededError (SourceBuffer full)
**Plain:** A small stock of video downloaded in advance so short network hiccups don't interrupt watching.
**Simple:** A water tank on the roof keeps the shower running while the supply sputters.

### encoding (video encoding)
**Meaning:** Converting raw or previously decoded frames into a compressed format such as H.264, HEVC or AV1. Settings trade quality, bitrate and speed against each other, and streaming usually needs several encodes of the same source.
**Usage:** "Encoding is the slow step, the upload finished ages ago."
**Related:** encoder, decoding (video decoding), compression (media compression), encoding profile (encoder profile)
**Plain:** Squeezing video into a smaller form so it can be saved or sent.
**Simple:** Vacuum-packing clothes before a trip: it takes effort once and saves a lot of room.

### decoding (video decoding)
**Meaning:** Reconstructing pictures from compressed video. Phones, TVs and graphics cards have hardware decoders for common codecs. Software decoding works more widely but uses much more power and may drop frames at high resolutions.
**Usage:** "The fan spins up because decoding fell back to software."
**Related:** decoder, encoding (video encoding), format not supported (unsupported codec), frame (video frame)
**Plain:** Unpacking compressed video back into pictures the screen can show.
**Simple:** Adding water to instant soup to get the meal back just before eating.

### encoder
**Meaning:** The software or hardware that compresses audio or video, such as x264, a graphics card's video engine or a box at a venue. In live streaming, "the encoder" often means the whole program or device sending to the platform.
**Usage:** "The encoder says it's connected, but the platform shows offline."
**Related:** encoding (video encoding), decoder, going live (start streaming), encoder overload (encoder falling behind real time)
**Plain:** The tool that squeezes sound and picture into a sendable form.
**Simple:** A packer at a warehouse who fits goods tightly into boxes before they ship.

### decoder
**Meaning:** The software or chip that turns compressed media back into frames or audio samples. It needs to support the codec, profile, level and bit depth of the stream, and hardware decoders can handle only a limited number at once.
**Usage:** "That old TV's decoder can't do 10-bit HEVC, serve it the H.264 ladder."
**Related:** encoder, decoding (video decoding), black screen with audio
**Plain:** The part of a device that unpacks video or sound so you can see and hear it.
**Simple:** A music box mechanism that turns the bumps on a drum back into a tune, if the drum fits.

### compression (media compression)
**Meaning:** Reducing media size by exploiting repetition within and between frames and by discarding detail people barely perceive. Video and audio for delivery are nearly always lossy, so each further re-encode loses a bit more.
**Usage:** "Confetti and snow are a nightmare for compression, raise the bitrate for that segment."
**Related:** encoding (video encoding), blocking artifact, file size (video file size), content-aware encoding (CAE)
**Plain:** Making video and sound files much smaller, mostly by not writing the same thing twice and dropping what you won't miss.
**Simple:** Instead of redrawing the whole wall for every picture, note "same as before, only the cat moved".

### channel (audio channel, stream channel)
**Meaning:** In audio, one signal path feeding a speaker position, as in mono, stereo or 5.1. On platforms and in broadcasting, a named place where a creator or station streams. Context decides which is meant.
**Usage:** "The mic only comes out of the left channel."
**Related:** digital audio, audio ladder, broadcaster (streamer), FAST channel (free ad-supported streaming TV)
**Plain:** Either one of the separate sound lines, like left and right, or a creator's own page where their shows appear.
**Simple:** Left and right earbuds each get their own. A TV channel is the other meaning: a place you tune to.

### session (playback session)
**Meaning:** One viewing attempt from the play request until the viewer leaves or the video ends. Analytics group startup time, rebuffering, errors and watched minutes by session ID, and services may limit how many run at once per account.
**Usage:** "Give me the logs for that one playback session, not the whole day."
**Related:** streaming analytics, token (playback token), time to first frame (TTFF)
**Plain:** One sitting of watching one video, from pressing play to closing it.
**Simple:** A single visit to a cinema: ticket in at the door, everything until you walk out.

### metadata (media metadata)
**Meaning:** Information about media beyond the picture and sound: title, duration, resolution, codec, frame rate, language, rotation, chapters and rights. Players and pipelines rely on it, and wrong or missing values cause odd behavior.
**Usage:** "ffprobe shows the language metadata is empty on both audio tracks."
**Related:** EXIF, container (media container), asset (media asset), timestamp
**Plain:** Facts that describe a video or song, such as its name and length, stored alongside it.
**Simple:** The label on a jam jar: what is inside, when it was made, how much there is.

### cache (media cache)
**Meaning:** Stored copies of segments, manifests and images close to viewers, on CDN edges or devices. Segments can be cached for a long time because they don't change, while live manifests need very short lifetimes or players see stale lists.
**Usage:** "The edge cache is holding the live playlist for a minute, lower its max-age."
**Related:** stale playlist (playlist not updating), long-tail content, media server (streaming media server)
**Plain:** Nearby spare copies of video pieces, so every viewer doesn't have to fetch from one faraway computer.
**Simple:** A stack of today's newspapers at each kiosk instead of everyone driving to the printing plant.

### queue (media queue)
**Meaning:** An ordered waiting line in media software: packets or frames between pipeline stages, jobs waiting for an encoder, or a viewer's list of videos up next. A steadily growing queue means the consumer can't keep up.
**Usage:** "The transcode queue has been growing since noon, add workers."
**Related:** buffer (media buffer), pipeline (media pipeline), frame buffer pool, watch folder (hot folder)
**Plain:** Things lined up waiting their turn, such as videos to be converted or to be played next.
**Simple:** The line at a car wash: if cars arrive faster than they are washed, it stretches down the street.

### thread (encoder threads)
**Meaning:** A unit of parallel execution inside an encoder, decoder or player. Encoders such as x264 expose a thread count, which affects speed, memory use and slightly quality, while players separate network, decoding and rendering work.
**Usage:** "Cap the encoder threads per job so eight parallel encodes don't fight over the cores."
**Related:** multithreading (threaded encoding and decoding), chunked encoding (parallel segment encoding), encoder overload (encoder falling behind real time)
**Plain:** One of several workers inside a program, each doing part of the video job at the same time.
**Simple:** Several hands in a gift wrapping team: one cuts paper, one folds, one tapes.

### multithreading (threaded encoding and decoding)
**Meaning:** Spreading video work across CPU cores by processing several frames at once, or slices and tiles within a frame. Frame threading scales well but adds delay, slice threading keeps latency low at some quality cost, and extra cores give diminishing returns.
**Usage:** "For the live feed use sliced threads, frame multithreading adds too much delay."
**Related:** thread (encoder threads), chunked encoding (parallel segment encoding), latency budget
**Plain:** The video program uses several parts of the processor at once so packing and unpacking go faster.
**Simple:** Four people do a jigsaw: one each on separate puzzles is quick overall, all four on one finishes that one sooner but they bump elbows.

### render (video export)
**Meaning:** Computing the final frames from an edit's timeline, with cuts, effects and titles, and encoding them into a file. Time depends on effects, resolution, codec and whether hardware encoding is used.
**Usage:** "The render is at 60 percent, the color effects are what's slow."
**Related:** export settings, master file (video master), image sequence, preview
**Plain:** The editing program builds the finished video file from all your cuts and effects.
**Simple:** Baking after preparing: everything is laid out, now the oven turns it into the actual cake.

### export settings
**Meaning:** The choices made when saving an edited video: container, codec, resolution, frame rate, bitrate or quality level, color space and audio format. Match the source frame rate and the destination's advice to avoid needless conversion.
**Usage:** "Check the export settings, you saved 25 fps footage as 30."
**Related:** preset (export preset), render (video export), file size (video file size), bitrate recommendation (platform bitrate limits)
**Plain:** The options you pick when saving a video, which decide its sharpness, size and where it will play.
**Simple:** Choosing paper size and color or black and white before you print.

### upload (video upload)
**Meaning:** Transferring a finished video file to a platform or storage, which then checks and processes it. Large files need resumable transfer, and the service should validate type, size and length before spending money on encoding.
**Usage:** "The upload finished, but it'll show as processing for a while."
**Related:** multipart upload for video (resumable upload, tus), video processing (platform processing), upload speed (upstream bandwidth)
**Plain:** Sending your video from your device to a website.
**Simple:** Handing your parcel over the counter: it's with them now, but not yet delivered.

### video processing (platform processing)
**Meaning:** The work a platform does after upload before a video is fully available: inspecting the file, creating renditions, thumbnails and captions, and running checks. Lower qualities often appear first and higher ones later.
**Usage:** "It only offers 360p because processing of the 4K version isn't done yet."
**Related:** upload (video upload), transcoding options (quality options), webhook (encoding finished callback)
**Plain:** The waiting time while a website prepares your uploaded video in different qualities.
**Simple:** A photo lab developing your film and printing several sizes before you can collect them.

### preview
**Meaning:** A fast, reduced-quality look at the result before committing: proxy playback in an editor, the preview pane of streaming software, or a private test of a live feed. It can hide problems that show only at full quality.
**Usage:** "Check the preview for the overlay position before you go live."
**Related:** render (video export), bandwidth test mode, ffplay
**Plain:** A quick rough look at how it will turn out, before it's final or public.
**Simple:** Looking in the mirror before leaving for the party.

### quality selector (quality menu)
**Meaning:** The player menu listing available renditions plus an Auto option. Auto lets adaptive logic switch with conditions, while a manual choice pins one level and may cause stalls if the connection can't sustain it.
**Usage:** "Users pick 1080p in the quality selector and then report buffering."
**Related:** bitrate cap (quality cap), transcoding options (quality options), playback controls, bandwidth
**Plain:** The gear menu where you choose how sharp the video should be, or let the player decide.
**Simple:** The gears on a bicycle: automatic picks for you, or you lock one in even on a steep hill.

### file size (video file size)
**Meaning:** How much storage a video takes, roughly total bitrate times duration, divided by eight to get bytes. Resolution raises it only indirectly, through the bitrate chosen. Container overhead adds a little.
**Usage:** "At 8 Mbps an hour is about 3.6 GB, check the file size limit before exporting."
**Related:** compression (media compression), duration (media duration), export settings
**Plain:** How much room a video needs. Longer videos and more data per second make it bigger.
**Simple:** A tap filling a bucket: the amount depends on how strong the flow is and how long it runs.

### duration (media duration)
**Meaning:** The playing length of a file or stream, taken from container metadata or computed from timestamps. Live streams report an unknown or growing value, and damaged or badly joined files can claim lengths far from the truth.
**Usage:** "The player shows infinite duration because it's still treating it as live."
**Related:** timestamp, metadata (media metadata), file size (video file size), EXT-X-ENDLIST
**Plain:** How long a video or audio piece lasts.
**Simple:** The running time on a film poster, except a live match has none until the final whistle.

### timestamp
**Meaning:** The time value on each frame or audio chunk, in units of a timebase, telling a player when to present it. Decoding and presentation timestamps can differ when frames are reordered. Gaps or jumps cause stutter and sync errors.
**Usage:** "The timestamps restart at zero halfway through, that's why seeking breaks."
**Related:** non-monotonous DTS warning, RTP timestamp, audio out of sync (audio desync), frame (video frame)
**Plain:** A time label on each piece of video and sound saying when to show or play it.
**Simple:** Numbers on pages of a script so picture and sound actors stay on the same line.

### clock drift (media clock drift)
**Meaning:** The slow divergence between clocks that should run at the same rate, such as a microphone, a camera and a receiver's sound card. Over long sessions buffers fill or empty and sync slips, so receivers resample or adjust playout.
**Usage:** "Sync is fine at the start and half a second off after three hours, that's clock drift."
**Related:** audio out of sync (audio desync), timestamp, buffer (media buffer)
**Plain:** Two devices count time at very slightly different speeds, and the difference piles up.
**Simple:** Two wall clocks set together: one gains a second an hour, and by next week they clearly disagree.

### audio out of sync (audio desync)
**Meaning:** Sound leading or lagging the picture. Causes include unequal processing delay on capture, dropped frames, variable frame rate sources, bad timestamps and clock drift. A constant offset is fixed with a delay setting, a growing one needs the cause removed.
**Usage:** "Audio is 200 ms ahead, add a sync offset to the mic."
**Related:** clock drift (media clock drift), timestamp, subtitle offset (subtitle sync)
**Plain:** Lips move at one moment and you hear the words at another.
**Simple:** A badly dubbed film where the door slams on screen after you've already heard the bang.

### file extension vs codec
**Meaning:** An extension such as .mp4 hints at the container only. Inside, the video might be H.264, HEVC or AV1 and the audio AAC or Opus, so one file plays on a device and its lookalike doesn't. Inspect with ffprobe.
**Usage:** "Both are .mp4, but one is HEVC, check the codec, not the file extension."
**Related:** container (media container), format not supported (unsupported codec), canPlayType and isTypeSupported
**Plain:** The ending of a file name doesn't tell you how the video inside was compressed.
**Simple:** Two identical envelopes can hold letters in different languages, and you may read only one of them.

### format not supported (unsupported codec)
**Meaning:** A playback failure because the device can't handle the file's codec, profile, bit depth or container. The remedy is to serve a rendition the device supports or transcode to a widely playable combination such as H.264 with AAC in MP4.
**Usage:** "We get format not supported on old Androids, add an H.264 fallback."
**Related:** file extension vs codec, decoder, NotSupportedError (no supported source)
**Plain:** Your device doesn't know how to unpack this particular video.
**Simple:** A DVD from another region: the disc is fine, but this player can't use it.

### green screen glitch (decoder corruption)
**Meaning:** Green, purple or smeared areas where picture data is missing or wrongly decoded, from lost packets, a damaged file, starting without a keyframe or a faulty hardware decoder. It is unrelated to the green screen used for keying.
**Usage:** "If the green screen glitch goes away with hardware decoding off, it's the driver."
**Related:** decoder, blocking artifact, black screen with audio
**Plain:** The picture turns green or messy because the device couldn't rebuild it properly.
**Simple:** A jigsaw with missing pieces: the gaps show the bare table instead of the scene.

### black screen with audio
**Meaning:** Sound plays while the picture stays black. Common causes are a video codec or profile the device can't decode, copy protection refusing the display or capture tool, a graphics driver problem or a hardware acceleration bug.
**Usage:** "Black screen with audio only when screen sharing, that's the DRM doing its job."
**Related:** format not supported (unsupported codec), HD only in some browsers (software DRM limits), decoder
**Plain:** You hear the video but see nothing.
**Simple:** A radio play you didn't ask for: the soundtrack got through and the pictures were stopped on the way.

### going live (start streaming)
**Meaning:** The point where an encoder connects with its stream key and starts sending, and the platform makes the broadcast visible. Some platforms publish immediately, others offer a preview step first. Check audio, scenes and title beforehand.
**Usage:** "We're going live in five, mute the desktop notifications."
**Related:** bandwidth test mode, encoder, premiere (video premiere), state (stream state)
**Plain:** The moment your broadcast starts and people can watch it.
**Simple:** The red "on air" lamp lighting up in a radio studio.

### broadcaster (streamer)
**Meaning:** The person, organization or system originating a stream. In product terms it is the side that holds the stream key, runs the encoder or publishes tracks, with different permissions, dashboards and network needs from viewers.
**Usage:** "The broadcaster's upload is the bottleneck, every viewer sees the same drops."
**Related:** viewer, upload speed (upstream bandwidth), channel (audio channel, stream channel)
**Plain:** The one sending the live video out for others to watch.
**Simple:** The radio host at the microphone, as opposed to everyone listening at home.

### viewer
**Meaning:** The person or playing client on the receiving end of a stream. Services count concurrent viewers and unique viewers differently, and each one brings their own device, network and screen, which is why several renditions exist.
**Usage:** "One viewer buffering is their network, a thousand is our problem."
**Related:** broadcaster (streamer), concurrent viewers (peak capacity), session (playback session)
**Plain:** Someone watching, or the device they watch on.
**Simple:** A single seat in the audience, each with its own view of the stage.

### subscriber (stream subscriber)
**Meaning:** In real-time media, a client receiving another participant's published track from a server, with its own chosen quality. On creator platforms it means a follower or, on Twitch, a paying supporter, so name the sense you mean.
**Usage:** "Each stream subscriber on a weak link gets the low layer, the others keep HD."
**Related:** room (call room), participant (peer), Twitch Affiliate and Partner
**Plain:** Either a device receiving someone's video in a call, or a fan who signed up to a channel, sometimes by paying.
**Simple:** Someone on a newsletter list gets each issue sent to them after signing up once.

### relay
**Meaning:** A server that receives media and forwards it onward without decoding it, to cross firewalls, reach more regions or fan out to more clients. TURN servers relay WebRTC traffic when peers can't connect directly. It costs bandwidth and adds a little delay.
**Usage:** "That call goes through a relay, which explains the extra delay."
**Related:** gateway (media gateway), passthrough, media server (streaming media server)
**Plain:** A middle computer that passes the stream along unchanged.
**Simple:** A runner in a relay race who takes the baton and hands it on unchanged.

### gateway (media gateway)
**Meaning:** A server that bridges different media worlds, such as taking WebRTC in and producing RTMP or HLS out, or joining phone calls to an app. It translates signaling and packaging, and transcodes when codecs differ.
**Usage:** "The gateway converts the browser's Opus audio to AAC for the RTMP output."
**Related:** relay, PSTN gateway (dial-in number), passthrough
**Plain:** A translator between two systems that send video or calls in different ways.
**Simple:** A travel plug adapter that also changes the voltage.

### client (streaming client)
**Meaning:** The app, browser, TV or device that requests, buffers, decodes and shows media. In HTTP streaming the client does much of the deciding, choosing which quality to fetch next based on its buffer and speed.
**Usage:** "The server's fine, it's one client version requesting the wrong segments."
**Related:** media server (streaming media server), buffer (media buffer), viewer
**Plain:** The program on your side that fetches and plays the video.
**Simple:** A diner at a self-service buffet who decides how much to put on the plate each round.

### encoding profile (encoder profile)
**Meaning:** A saved, named set of encoder settings, including codec, resolutions, bitrates, keyframe interval and audio options, applied consistently to every job of a kind. It differs from a codec profile such as H.264 High, which limits which coding features are used.
**Usage:** "Use the vertical encoding profile for anything coming from the mobile app."
**Related:** preset (export preset), encoding (video encoding), watch folder (hot folder)
**Plain:** A stored recipe of settings, so all videos of one type are converted the same way.
**Simple:** A coffee machine's saved "large latte" button: same amounts every time.

### preset (export preset)
**Meaning:** A ready-made bundle of export or encoder settings for a target, such as a video site, a phone or an archive. In encoders such as x264, "preset" instead means the speed versus compression efficiency level, from ultrafast to veryslow.
**Usage:** "Pick the 1080p export preset and only change the frame rate."
**Related:** export settings, encoding profile (encoder profile), encoder overload (encoder falling behind real time)
**Plain:** A one-click choice of settings that suits a certain purpose.
**Simple:** The "delicates" program on a washing machine: someone already chose temperature and spin for you.

### workflow (media workflow)
**Meaning:** The ordered steps content passes through, such as ingest, quality check, edit, transcode, captioning, approval and publishing, with the people and systems for each. Automating it needs clear states, retries and a place to see stuck items.
**Usage:** "The media workflow stalls at approval because nobody gets notified."
**Related:** pipeline (media pipeline), state (stream state), watch folder (hot folder), webhook (encoding finished callback)
**Plain:** The chain of tasks that takes a video from raw recording to published.
**Simple:** A newspaper story goes from reporter to editor to layout to print, in that order.

### pipeline (media pipeline)
**Meaning:** Connected processing stages that media flows through, such as demux, decode, filter, encode and mux, often running at once with queues between them. The slowest stage sets the speed, and frameworks such as GStreamer are built around this idea.
**Usage:** "Profile the pipeline, I bet the CPU scaler is the slow stage, not the encoder."
**Related:** queue (media queue), frame buffer pool, workflow (media workflow), decoding (video decoding)
**Plain:** A row of processing steps where video passes from one to the next.
**Simple:** A car wash: soak, scrub, rinse and dry, and a slow dryer holds up every car behind.

### asset (media asset)
**Meaning:** One managed piece of content together with its source file, renditions, captions, images, metadata and usage rights, tracked under an ID. Video APIs and asset management systems create, search and delete at this level.
**Usage:** "Delete the asset through the API, removing one file leaves the renditions behind."
**Related:** metadata (media metadata), master file (video master), API (video API)
**Plain:** Everything belonging to one video or recording, handled as a single item.
**Simple:** A library book's record covers the copy, its cover, its description and who may borrow it.

### source (input source)
**Meaning:** Where media comes from: a camera, microphone, screen capture, file, network feed or, in streaming software, any element placed in a scene. Its quality and timing set the ceiling for everything downstream.
**Usage:** "The source is already blurry, no bitrate will fix that."
**Related:** sink (output sink), encoder, facecam, going live (start streaming)
**Plain:** The place where the picture or sound originally comes from.
**Simple:** The spring at the start of a stream: muddy there means muddy all the way down.

### sink (output sink)
**Meaning:** The endpoint of a media pipeline that consumes data, such as a display, speaker, file writer or network output. A sink that blocks or runs on its own clock can back up every stage before it.
**Usage:** "The pipeline hangs because the file sink is on a slow network drive."
**Related:** source (input source), pipeline (media pipeline), queue (media queue)
**Plain:** The final stop where the sound or picture ends up, such as a screen or a file.
**Simple:** The drain at the end of the plumbing: if it clogs, water backs up through every pipe.

### passthrough
**Meaning:** Carrying compressed audio or video onward unchanged, as in copying streams into a new container or forwarding surround audio to a receiver. It is fast and lossless, but nothing can be filtered and the receiver must support the format.
**Usage:** "Use passthrough for the audio, there's no reason to encode it twice."
**Related:** source quality passthrough (original rendition), container (media container), relay
**Plain:** Sending sound or picture through exactly as it is, without unpacking and repacking it.
**Simple:** Forwarding a sealed letter in a new outer envelope without rewriting it.

### compressed bitstream
**Meaning:** The sequence of bits in a codec's defined format, containing headers and coded pictures or audio, before any container wraps it. Tools parse it to find keyframes, parameters and errors without fully decoding.
**Usage:** "The container is fine, the compressed bitstream itself is missing its parameter sets."
**Related:** encoder, decoder, container (media container), packetization
**Plain:** The squeezed video or sound data itself, written in a strict format a player knows how to read.
**Simple:** Sheet music in notation: not the sound yet, but everything needed to play it.

### frame timing (frame pacing)
**Meaning:** Presenting each frame at the right moment and for an even duration. A stream can have the right average frame rate yet stutter when some frames show twice and others are skipped, from capture jitter or a mismatched display refresh.
**Usage:** "It's a solid 60 on average, but the frame pacing is awful."
**Related:** motion smoothness (24 vs 60 fps look), VRR (variable refresh rate), timestamp, 24p playback (cinema mode)
**Plain:** Showing the pictures at steady intervals so movement doesn't jerk.
**Simple:** A drummer can play the right number of beats per minute and still sound wrong if they are uneven.

### motion smoothness (24 vs 60 fps look)
**Meaning:** How fluid movement appears, driven by frame rate, shutter blur and display behavior. 24 fps is associated with the film look, while 50 or 60 fps suits sports and games, showing fast action more clearly at a higher data cost.
**Usage:** "Shoot the interview at 24 but the skate clips at 60."
**Related:** frame timing (frame pacing), motion smoothing (soap opera effect), degradation preference
**Plain:** More pictures per second make movement look more fluid, fewer give a cinema-like feel. fps means frames per second.
**Simple:** A flip book with more pages per second turns a jerky hop into a glide.

### downtime (stream outage)
**Meaning:** Time during which viewers can't watch, whether the source, encoder, origin, CDN or player failed. It is measured from the viewer's side, since internal dashboards can look healthy while a region sees nothing.
**Usage:** "The stream outage lasted four minutes, all from one dead venue encoder."
**Related:** redundancy (stream redundancy), failover (stream failover), streaming analytics
**Plain:** The stretch of time when the broadcast doesn't work for the people trying to watch.
**Simple:** A shop with its shutters down: it doesn't matter to customers which part inside broke.

### redundancy (stream redundancy)
**Meaning:** Running duplicate parts, such as two encoders, two network links, two ingest points or two CDNs, so one failure doesn't stop the broadcast. The copies must be independent and aligned in timing for a clean switch.
**Usage:** "Give the final real redundancy, both encoders on one power strip doesn't count."
**Related:** failover (stream failover), downtime (stream outage), peak traffic (prime time peak)
**Plain:** Having a spare of the important parts already running, in case one breaks.
**Simple:** A concert keeps a second microphone switched on beside the first.

### failover (stream failover)
**Meaning:** The automatic switch to a backup input, encoder, origin or CDN when the primary stops or degrades. It needs a health check that notices frozen or black output, not only lost connections, and should be rehearsed before the event.
**Usage:** "Failover didn't trigger because the primary was still sending a frozen picture."
**Related:** redundancy (stream redundancy), downtime (stream outage), stale playlist (playlist not updating)
**Plain:** When the main setup fails, the system switches to the backup on its own.
**Simple:** Emergency lights coming on the moment the power cuts out.

### event (live event)
**Meaning:** A scheduled broadcast with a defined start and end, such as a match or launch, whose audience arrives all at once. It calls for rehearsals, capacity reservations with the CDN, backup paths and people watching dashboards.
**Usage:** "Freeze deployments the day before the live event."
**Related:** peak traffic (prime time peak), redundancy (stream redundancy), concurrent viewers (peak capacity), going live (start streaming)
**Plain:** A show broadcast at a set time, with lots of people tuning in together.
**Simple:** A wedding: one chance, everyone arrives at once, so you rehearse beforehand.

### state (stream state)
**Meaning:** Where a broadcast or asset is in its lifecycle, such as idle, connecting, live, ended or errored. Backends update it from webhooks or API polling, and the interface shows the matching player, countdown or message.
**Usage:** "The page still says live because we missed the webhook that changes the stream state."
**Related:** webhook (encoding finished callback), workflow (media workflow), going live (start streaming)
**Plain:** The current situation of a broadcast: not started, running, finished or broken.
**Simple:** The status board at an airport: scheduled, boarding, departed or canceled.

### token (playback token)
**Meaning:** A signed, expiring string, often a JWT or a CDN-specific signature, attached to a media request to show the viewer may watch. The server or edge verifies it and may restrict asset, time window, referrer or address.
**Usage:** "Issue the playback token from the backend, never ship the signing key in the app."
**Related:** 403 on segments (expired token), session (playback session), geo-blocked error (not available in your country)
**Plain:** A temporary digital pass that lets your player fetch a video you're allowed to see.
**Simple:** A wristband at a festival: it shows you paid, and it stops being valid afterwards.

### API (video API)
**Meaning:** A web interface, or a browser interface, through which code works with video: creating uploads and live streams, reading processing status, listing assets and issuing playback URLs. Secret keys stay on the server, and long jobs report back asynchronously.
**Usage:** "The video API returns the upload URL, the browser sends the file straight to it."
**Related:** SDK (player SDK, streaming SDK), webhook (encoding finished callback), asset (media asset)
**Plain:** The set of requests your program can make to a video service. API means application programming interface.
**Simple:** An order form for a print shop: fill in the fields, and they do the work and tell you when it's ready.

### SDK (player SDK, streaming SDK)
**Meaning:** A packaged library that adds playback, live publishing or calling to an app, handling codecs, buffering, DRM and analytics hooks on each platform. It saves much native work but adds size, vendor ties and upgrade chores.
**Usage:** "The player SDK handles offline downloads, we don't need to build that."
**Related:** API (video API), libwebrtc, Agora, Twilio and Daily (CPaaS video)
**Plain:** A ready-made toolbox that app builders plug in to get video features. SDK means software development kit.
**Simple:** A cake mix: most of the work is already in the box, though the flavor choices are the maker's.

### embed (embedded player)
**Meaning:** A platform's or video host's player placed in a web page, usually as an iframe. It brings adaptive playback and controls with little work, while autoplay, fullscreen and other features must be allowed on the iframe, and privacy notices may be needed.
**Usage:** "Lazy-load the embed, it pulls a lot of scripts on first paint."
**Related:** video hosting, fullscreen mode (Fullscreen API), poster frame (video poster)
**Plain:** A video from another service shown inside your own web page.
**Simple:** A framed window in your wall that looks into the cinema next door.

### podcast
**Meaning:** A series of audio, sometimes video, episodes published through an RSS feed that apps subscribe to. Producers care about consistent loudness, clear speech and accurate episode metadata, and hosting services handle files and download statistics.
**Usage:** "Normalize the podcast loudness before exporting the MP3."
**Related:** digital audio, metadata (media metadata), upload (video upload)
**Plain:** A talk or story show in episodes that you follow in an app and listen to whenever you like.
**Simple:** A radio series that drops into your phone like a magazine subscription drops into your mailbox.

### webinar
**Meaning:** A live online presentation with a few speakers and a larger, mostly listening audience who use chat or questions. It is usually built as one-to-many streaming, sometimes with a call for the speakers, then recorded for later viewing.
**Usage:** "For the webinar, only the hosts get cameras, everyone else uses the question box."
**Related:** event (live event), video conferencing (video call), live chat, concurrent viewers (peak capacity)
**Plain:** A seminar held over the internet, where you mostly watch and type questions.
**Simple:** A lecture hall where the speaker is on stage and the audience passes notes forward.

### watch party (co-watching)
**Meaning:** Several people in different places watching the same video together, with play, pause and seek kept in sync and often chat or voice alongside. Each usually streams their own copy while a sync service shares the playback position.
**Usage:** "In the watch party one user's ad break throws everyone else out of sync."
**Related:** session (playback session), latency (stream latency), live chat, clock drift (media clock drift)
**Plain:** Friends in different places watching the same thing at the same moment and chatting about it.
**Simple:** Two people start the same film on a count of three while on the phone, except software does the counting.

### video conferencing (video call)
**Meaning:** Two-way or group live video where everyone both sends and receives. Conversation needs delay well under half a second, so it uses real-time transport such as WebRTC and accepts lower quality instead of buffering.
**Usage:** "Don't use HLS for a video call, people will talk over each other."
**Related:** room (call room), mesh call (peer-to-peer call), latency (stream latency), double talk
**Plain:** Talking to people live with picture and sound, where replies need to feel immediate.
**Simple:** Chatting across a table versus sending each other recorded messages.

### upload speed (upstream bandwidth)
**Meaning:** The data rate from your connection to the internet, which limits the bitrate a streamer can send. Home connections are often much slower upward than downward, and other uploads or cloud backups compete for it.
**Usage:** "Your upload speed is 8 Mbps, don't stream at 9."
**Related:** bandwidth, speed test for streaming, stable connection (wired vs Wi-Fi streaming), broadcaster (streamer)
**Plain:** How fast you can send things out to the internet, often slower than how fast you receive.
**Simple:** A wide road into town and a narrow one leading out.

### stable connection (wired vs Wi-Fi streaming)
**Meaning:** An upload with steady rate and little loss. Wired Ethernet avoids the interference and signal dips of Wi-Fi, which matters more for live streaming than a high peak figure, because a short drop means lost frames for every viewer.
**Usage:** "Plug in a cable, the dropped frames line up with the microwave running."
**Related:** upload speed (upstream bandwidth), redundancy (stream redundancy), robotic voice (choppy audio)
**Plain:** An internet link that doesn't wobble or cut out. A cable is usually steadier than wireless.
**Simple:** A tap with a smooth trickle beats one that gushes and then sputters.

### speed test for streaming
**Meaning:** Measuring upload rate, ideally toward the platform's ingest region and over several minutes, before picking a bitrate. Leave generous headroom below the result, since audio, protocol overhead and variation also need room.
**Usage:** "The speed test says 10, so stream around 6 and keep the rest as headroom."
**Related:** upload speed (upstream bandwidth), bandwidth test mode, bitrate recommendation (platform bitrate limits)
**Plain:** Checking how fast your internet can send before you choose your broadcast quality.
**Simple:** Checking a bridge's weight limit and loading the truck well under it.

### bitrate recommendation (platform bitrate limits)
**Meaning:** The video and audio bitrates a platform advises or caps for each resolution and frame rate. Going above may be rejected or hurt viewers without quality options, going far below looks blocky. Check the current help pages, since values change.
**Usage:** "Follow the platform's bitrate recommendation for 720p60 instead of guessing."
**Related:** streaming platform (Twitch, YouTube Live, Kick), export settings, transcoding options (quality options)
**Plain:** The amount of data per second a video site suggests you send for a given picture size.
**Simple:** Parcel rules at the post counter: too big gets refused, and the guide says what fits.
