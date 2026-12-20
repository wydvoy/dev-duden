# Encoding Pipeline

### transcoding
**Meaning:** Decoding a stream and re-encoding it into a different codec, rendition set, or bitrate ladder.
**Usage:** "The transcoding farm turns one mezzanine into the full adaptive ladder."
**Related:** transmuxing, encoding ladder, rendition
**Plain:** A video is fully unpacked and then packed again in a different video format, set of quality versions or data rate.
**Simple:** One high-quality movie file goes in, and out come small, medium and large versions for different screens.

### transmuxing (remuxing light)
**Meaning:** Repackaging elementary streams into a different container without re-encoding the audio or video.
**Usage:** "Transmuxing TS to fragmented MP4 is instant because nothing is re-encoded."
**Related:** transcoding, container, packaging
**Plain:** The already-compressed audio and video are moved into a different wrapper format without compressing them again.
**Simple:** You move clothes from a suitcase into a backpack; the clothes stay exactly the same, only the bag changes.

### remux
**Meaning:** Informal term for changing container or streaming format while keeping encoded streams untouched.
**Usage:** "Just remux it for HLS; the video itself does not need a new encode."
**Related:** transmuxing, container
**Plain:** An informal word for changing the wrapper or streaming format while leaving the compressed audio and video untouched.
**Simple:** You pour juice from a bottle into a jug; the juice stays the same, only the holder changes.

### container (media container)
**Meaning:** A file or stream format wrapping audio, video, subtitles and metadata, such as MP4, Matroska or MPEG-TS.
**Usage:** "The container is the box; the codecs inside are what differ."
**Related:** codec, MP4, MPEG-TS, fragmented MP4
**Plain:** A file or stream format that bundles audio, video, subtitles and extra information together. Common examples are MP4 and Matroska.
**Simple:** A lunchbox holds a sandwich, an apple and a note; different lunchboxes can carry the same food.

### elementary stream
**Meaning:** A single coded audio or video stream without container wrapping.
**Usage:** "Mux the elementary streams into the package format at the end."
**Related:** container, bitstream
**Plain:** A single compressed audio or video track on its own, without any wrapper format around it.
**Simple:** Just the soundtrack of a movie, on its own, before it's packed together with the picture.

### encoding ladder
**Meaning:** The set of renditions at increasing resolutions and bitrates offered for adaptive streaming.
**Usage:** "Our ladder has six rungs from 360p to 4K, plus audio variants."
**Related:** rendition, ABR, bitrate ladder
**Plain:** The set of versions of one video at increasing picture sizes and data rates, offered so the player can switch between them.
**Simple:** One show comes in tiny, small, medium, HD and 4K, and your phone picks a step that fits your connection.

### rendition
**Meaning:** One encoded variant at a specific resolution, bitrate and codec within an adaptive presentation.
**Usage:** "Each rendition ships as its own playlist in the master manifest."
**Related:** encoding ladder, representation, variant
**Plain:** A rendition is a version of a video with set details like size, quality and format. It's part of a group that lets the video adjust to different devices and internet speeds.
**Simple:** A video has different versions for phones, tablets and TVs. Each version is ready for a specific screen size and internet speed.

### representation (DASH)
**Meaning:** The DASH term for a single rendition stream described in the MPD.
**Usage:** "A new representation appears in the MPD for every ladder rung."
**Related:** rendition, MPD, adaptation set
**Plain:** In one common streaming standard, the name for a single quality version of a video, listed in its description file.
**Simple:** A menu lists the same pizza in small, medium and large; each size is its own listed option.

### variant (HLS)
**Meaning:** The HLS term for a rendition listed in a master playlist with its bandwidth attributes.
**Usage:** "Add a variant entry for the new 720p rung to the master playlist."
**Related:** rendition, master playlist, HLS
**Plain:** A variant is one version of a video (say, a certain picture size) listed in the main HLS playlist, together with how much network speed it needs.
**Simple:** A menu lists the same movie three ways: small for slow internet, medium, and sharp for fast internet. Each line is one choice.

### adaptation set
**Meaning:** In DASH, a group of representations carrying the same kind of content, for example all video rungs.
**Usage:** "Video representations live in one adaptation set, audio in another."
**Related:** representation, MPD
**Plain:** In the DASH streaming format, an adaptation set groups all versions of the same kind of content, such as every quality level of the video.
**Simple:** A shelf holds the same film in small, medium and large copies. Another shelf holds only the soundtrack copies.

### hardware encoding
**Meaning:** Encoding on dedicated silicon in GPUs or appliances, very fast but usually less efficient than software encoders.
**Usage:** "Hardware encoding keeps live ingest latency low; we pay in bits."
**Related:** software encoding, NVENC, Quick Sync
**Plain:** Hardware encoding compresses video using a special chip built for that job, often in a graphics card. It is very fast, but files usually come out bigger for the same quality.
**Simple:** A game console records your match instantly while you play, but the saved clip takes up more space than a slowly made one.

### software encoding
**Meaning:** Encoding on general-purpose CPU with libraries such as x264, x265 or SVT-AV1, maximising quality per bit.
**Usage:** "Software encoding wins for VOD where hours are acceptable."
**Related:** hardware encoding, encoder preset
**Plain:** Software encoding compresses video using the computer's main processor and encoding programs. It is slower but squeezes out the best picture for each bit of file size.
**Simple:** A laptop spends all night shrinking a holiday video, and the result looks great while staying small enough to email.

### NVENC
**Meaning:** NVIDIA's hardware video encoder in its GPUs, used for fast live and cloud encoding.
**Usage:** "NVENC at a good preset is close enough for live sports."
**Related:** hardware encoding, Quick Sync, VideoToolbox
**Plain:** NVENC is the built-in video compression chip in NVIDIA graphics cards, used to turn video into streamable files quickly, live or in the cloud.
**Simple:** A streamer's graphics card shrinks their game footage as they play, so the stream goes out with barely any slowdown.

### Quick Sync
**Meaning:** Intel's integrated-GPU hardware encoder for low-latency encode on commodity machines.
**Usage:** "Quick Sync is fine for contribution feeds where latency matters most."
**Related:** NVENC, hardware encoding
**Plain:** Quick Sync is the video compression feature built into Intel's processors' graphics, letting ordinary computers compress video quickly with little delay.
**Simple:** An everyday office laptop sends a live video of a meeting with almost no lag, thanks to a helper built into its chip.

### VideoToolbox
**Meaning:** Apple's hardware H.264/HEVC encode and decode framework on macOS and iOS.
**Usage:** "VideoToolbox gives us hardware encode on every Mac and iPhone."
**Related:** NVENC, Quick Sync, hardware encoding
**Plain:** VideoToolbox is Apple's built-in toolkit on Macs, iPhones and iPads for compressing and playing back common video formats using dedicated hardware.
**Simple:** An iPhone app shrinks your recorded clip into a smaller file using a chip built just for video, leaving the main processor free.

### two-pass encoding
**Meaning:** Encoding twice: a first analysis pass gathers statistics, a second spends bits optimally against a target.
**Usage:** "Two-pass VBR is how we hit tight file-size targets without quality cliffs."
**Related:** VBR, rate control, lookahead
**Plain:** Two-pass encoding compresses a video twice. The first run studies which parts are hard or easy; the second spends file size where it matters most to hit a target.
**Simple:** You skim a whole book first, then plan how many pages to summarize each chapter, giving more to the exciting parts.

### single-pass encoding
**Meaning:** Encoding in one pass with real-time rate control, necessary for live but less optimal than two-pass.
**Usage:** "Live sports uses single-pass; VOD premieres use two-pass."
**Related:** two-pass encoding, live encoding
**Plain:** Single-pass encoding compresses video in one go, deciding file size as it goes. It is needed for live video but makes less ideal choices than two passes.
**Simple:** A commentator describes a football match as it happens, with no chance to rewatch and plan the best words.

### live encoding
**Meaning:** Encoding a contribution feed in real time into an adaptive ladder for immediate streaming.
**Usage:** "Live encoding starts playout while the event is still running."
**Related:** contribution feed, segment, latency
**Plain:** Live encoding compresses an incoming video feed as it happens, making several quality versions at once so viewers can watch right away.
**Simple:** A concert is filmed, and seconds later fans on phones and TVs watch it in whatever quality their internet allows.

### VOD encoding (file-based encoding)
**Meaning:** Offline encoding of an existing file into a ladder with full analysis passes and quality checks.
**Usage:** "VOD encoding can afford per-title optimisation and slow presets."
**Related:** live encoding, per-title encoding
**Plain:** VOD encoding compresses an already finished video file into several quality versions, with time for careful analysis and quality checks before anyone watches.
**Simple:** A finished movie sits overnight while a computer carefully makes small, medium and large copies, checking each one before release.

### per-title encoding
**Meaning:** Choosing ladder resolutions and bitrates per title based on measured complexity, rather than one fixed ladder.
**Usage:** "Per-title encoding saves huge bitrate on animation versus action."
**Related:** encoding ladder, convex hull, complexity analysis
**Plain:** Per-title encoding measures how complex each video is, then picks its own set of picture sizes and file sizes, instead of using one fixed set for everything.
**Simple:** A simple cartoon gets small files that still look sharp, while a busy action movie gets bigger files to stay clear.

### per-scene encoding
**Meaning:** Optimising encoding decisions scene by scene within a title for the best quality-bitrate trade-off.
**Usage:** "Per-scene encoding targets each cut's ideal resolution and bitrate."
**Related:** per-title encoding, scene cut, convex hull
**Plain:** Per-scene encoding makes compression choices separately for each scene inside one video, balancing picture quality against file size scene by scene.
**Simple:** A quiet dialogue scene gets a small file budget, and the explosion right after gets a much bigger one.

### convex hull (Pareto frontier)
**Meaning:** The set of resolution-bitrate points with no better alternative, used to pick the optimal ladder.
**Usage:** "Only points on the convex hull deserve a place in the ladder."
**Related:** per-title encoding, encoding ladder
**Plain:** The convex hull is the set of size-and-quality combinations where no other option gives better quality for the same file size. These best options are used to build the set of versions.
**Simple:** Shopping for phone plans, you keep only plans where nothing else gives more data for the same price, and ignore the rest.

### bitrate ladder (see encoding ladder)
**Meaning:** Alias emphasising the bitrate steps offered to adaptive players across network conditions.
**Usage:** "Test the bitrate ladder on real throttled connections, not just theory."
**Related:** encoding ladder, rendition
**Plain:** Bitrate ladder is another name for the encoding ladder, stressing the steps of data speed offered so a player can switch to match the viewer's connection.
**Simple:** On a train, the video drops to a blurrier step as signal weakens, then climbs back to sharp at the station.

### scene-cut detection
**Meaning:** Finding frames where the scene changes so the encoder can place a keyframe and reset prediction.
**Usage:** "Scene-cut detection keeps the first frames after a cut from smearing."
**Related:** keyframe, GOP, shot boundary
**Plain:** Scene-cut detection finds the frames where a video jumps to a new scene, so the encoder can start fresh there with a complete picture instead of building on the old one.
**Simple:** A movie cuts from a beach to a city street, and the new shot appears crisp instead of smeared with sand colors.

### shot boundary
**Meaning:** The frame where one camera shot ends and another begins, a natural GOP boundary.
**Usage:** "Force a shot boundary keyframe or the transition ghosts for half a second."
**Related:** scene-cut detection, keyframe
**Plain:** A shot boundary is the frame where one camera shot ends and the next begins, a natural place to start a new group of frames in compression.
**Simple:** In a film, the camera switches from the hero's face to a wide street view. That switch frame is the boundary.

### flash frame / fade handling
**Meaning:** Encoder care around fades and flashes so rate control does not starve or overspend on transient frames.
**Usage:** "That fade to black made the encoder spike; fade handling fixed it."
**Related:** weighted prediction, rate control
**Plain:** Flash and fade handling is extra care the encoder takes around camera flashes and fades, so it doesn't waste or starve file size on frames that only last a moment.
**Simple:** A movie fades to black, and the picture stays smooth instead of turning blocky or suddenly using a huge chunk of data.

### preprocessing (pre-processing)
**Meaning:** Steps before encoding such as deinterlacing, scaling, denoising and colour conversion.
**Usage:** "Preprocessing bugs look exactly like encoder bugs in the output."
**Related:** deinterlacing, scaling, colour conversion
**Plain:** Preprocessing is the cleanup done to video before compression, such as fixing old line-by-line images, resizing, removing grain and converting colors.
**Simple:** Before baking, you wash, peel and slice the apples. The pie is only as good as that prep.

### deinterlacing
**Meaning:** Converting interlaced broadcast fields into full progressive frames for modern displays.
**Usage:** "Deinterlacing badly leaves combing on every moving edge."
**Related:** interlaced video, progressive video, bob weaving
**Plain:** Deinterlacing turns old broadcast video, where each image is stored as two half-images of alternating lines, into complete full frames that modern screens expect.
**Simple:** An old TV recording shows jagged comb lines on moving cars until it's fixed, then the cars look smooth.

### interlaced video
**Meaning:** Video storing alternate field lines per frame, designed for old CRT broadcast displays.
**Usage:** "Archival broadcast tapes arrive interlaced and need deinterlacing."
**Related:** progressive video, deinterlacing, field
**Plain:** Interlaced video stores each frame as two halves: one with the odd lines, one with the even lines, captured a moment apart. It was designed for old tube TVs.
**Simple:** Like painting every other stripe of a fence, then coming back a moment later to paint the stripes in between.

### progressive video
**Meaning:** Video in which each frame is drawn line by line in full, the modern streaming standard.
**Usage:** "Always deliver progressive; players assume it."
**Related:** interlaced video, frame rate
**Plain:** Progressive video draws every line of each frame in order, top to bottom, so each picture is complete. It is the standard way video is streamed today.
**Simple:** A flipbook where every page is a full drawing, not half a drawing finished on the next page.

### field (video field)
**Meaning:** One half of an interlaced frame, containing alternate lines captured at a distinct instant.
**Usage:** "Each field is only half a picture but a full moment in time."
**Related:** interlaced video, deinterlacing
**Plain:** A field is one half of an interlaced frame: every other line of the picture, captured at its own moment in time.
**Simple:** A camera snaps every other row of a scene, then a split second later snaps the rows in between. One snap is a field.

### bob weaving
**Meaning:** Deinterlacing by treating each field as its own frame versus weaving fields together.
**Usage:** "Bob deinterlacing keeps motion smooth at the cost of vertical detail."
**Related:** deinterlacing, weave
**Plain:** Bob and weave are two ways to fix old interlaced video. Bob turns each half-image into its own frame; weave combines two half-images into one frame.
**Simple:** Bob: show each half-sketch stretched to full size. Weave: lay two half-sketches together into one picture.

### scaling (resampling)
**Meaning:** Changing spatial resolution, ideally with a high-quality filter to avoid ringing or blur.
**Usage:** "Cheap scaling filters are visible on every text overlay."
**Related:** downscaling, upscaling, lanczos filter
**Plain:** Scaling changes how many pixels a video has, making it bigger or smaller. A good method avoids blur or ghostly edges around sharp details.
**Simple:** Resizing a photo of a sign on your phone: a careful resize keeps the letters crisp, a sloppy one makes them fuzzy.

### downscaling
**Meaning:** Reducing resolution for lower ladder rungs, which should be filtered to avoid aliasing.
**Usage:** "Downscaling with a lanczos filter kept the 360p rung watchable."
**Related:** scaling, upscaling
**Plain:** Downscaling reduces a video's pixel size to make lower-quality versions. It should be smoothed carefully, or fine patterns turn into jagged, shimmering artifacts.
**Simple:** A striped shirt shrunk badly on a small video starts showing wavy, flickering patterns that weren't there.

### upscaling
**Meaning:** Increasing resolution beyond the source, useful for display but adding no new information.
**Usage:** "Upscaling DVD rips for 4K manifests is pointless and expensive."
**Related:** super-resolution, scaling
**Plain:** Upscaling enlarges a video beyond its original pixel size so it fills a bigger screen, but it adds no real new detail.
**Simple:** Blowing up a small photo to poster size makes it bigger, but faces don't get any sharper.

### super-resolution
**Meaning:** ML-based upscaling that synthesises plausible detail beyond the source resolution.
**Usage:** "Super-resolution on archive content is impressive but must be labelled."
**Related:** upscaling, enhancement
**Plain:** Super-resolution uses machine learning to enlarge video and invent believable fine detail that was not in the original.
**Simple:** An old blurry family video gets enlarged, and the computer paints in sharp-looking hair strands that it guessed.

### frame rate (fps)
**Meaning:** The number of frames shown per second, such as 24p film or 50/60p sports.
**Usage:** "Sports looks wrong at 24 fps; shoot and deliver 50 or 60."
**Related:** frame rate conversion, temporal resolution
**Plain:** Frame rate is how many still pictures a video shows each second. Films commonly use 24; sports often use 50 or 60 for smoother motion.
**Simple:** A flipbook flipped slowly looks jerky; flipped faster, the stick figure's running looks smooth.

### frame rate conversion
**Meaning:** Changing frame rate, for example 24p film to 25p broadcast, with duplication or interpolation trade-offs.
**Usage:** "Frame rate conversion from 24 to 25 speeds film up by 4 percent."
**Related:** pulldown, judder, fps
**Plain:** Frame rate conversion changes how many pictures per second a video has, by repeating frames, blending new ones, or slightly speeding it up, each with trade-offs.
**Simple:** A film with 24 pictures per second must fill a TV showing 25, so it is sped up slightly to fit.

### telecine pulldown (3:2 pulldown)
**Meaning:** The NTSC method of mapping 24 fps film into 60-field video by uneven field repetition.
**Usage:** "Bad inverse telecine leaves a visible cadence in the film."
**Related:** inverse telecine, frame rate conversion
**Plain:** Telecine pulldown fits 24-frame-per-second film into 60-half-image-per-second US TV video by repeating half-images in an uneven pattern.
**Simple:** Twenty-four photos must fill sixty slots, so some photos are shown twice and others three times, in a repeating pattern.

### inverse telecine (IVTC)
**Meaning:** Recovering the original progressive frames from a telecined interlaced transfer.
**Usage:** "Run IVTC before encoding or motion cadence breaks."
**Related:** telecine pulldown, deinterlacing
**Plain:** Inverse telecine undoes pulldown: it finds and removes the repeated half-images so the original full film frames come back.
**Simple:** Someone removes all the duplicate photos from a slideshow, leaving each original photo exactly once.

### judder
**Meaning:** Uneven motion from irregular frame display timing, notably 24p on 60 Hz without proper handling.
**Usage:** "Slow pans judder on mismatched displays; that is display cadence, not the encode."
**Related:** frame rate conversion, cadence
**Plain:** Judder is jerky, uneven motion that happens when frames are shown at irregular times, such as film played on a screen that refreshes at a different pace.
**Simple:** A slow camera sweep across a mountain on TV stutters instead of gliding smoothly.

### variable frame rate (VFR)
**Meaning:** Video whose frames are not evenly spaced in time, common in screen recordings and phone captures.
**Usage:** "VFR timestamps break naive players; normalise to CFR on ingest."
**Related:** CFR, timestamps, PTS
**Plain:** Variable frame rate video has frames that are not evenly spaced in time. It's common in screen recordings and phone videos, and some players mishandle it.
**Simple:** A screen recording grabs many pictures while you scroll, but only a few while the screen sits still.

### constant frame rate (CFR)
**Meaning:** Video with evenly spaced frame timestamps, the safe assumption for streaming players.
**Usage:** "Convert VFR screen captures to CFR before packaging."
**Related:** VFR, timestamps
**Plain:** Constant frame rate video has frames evenly spaced in time, which streaming players safely expect.
**Simple:** A metronome ticks steadily, and a new picture appears on every tick, never early or late.

### PTS (presentation timestamp)
**Meaning:** The time at which a frame or sample must be presented to the viewer, in stream timebase units.
**Usage:** "Check PTS monotonicity first when audio drifts out of sync."
**Related:** DTS, timestamps, timebase
**Plain:** A presentation timestamp (PTS) is the time label saying exactly when a frame of video or bit of audio should be shown or played to the viewer.
**Simple:** Each slide in a show has a sticky note: "show at 0:05", "show at 0:10", so sound and pictures stay together.

### DTS (decoding timestamp)
**Meaning:** The time at which a frame must be fed to the decoder, which precedes PTS when B-frames reorder pictures.
**Usage:** "Negative PTS-DTS offsets are normal when B-frames are used."
**Related:** PTS, reordering, decoding delay
**Plain:** A decoding timestamp (DTS) says when a frame must be handed to the decoder (the part that unpacks video). It can come before the display time when frames are stored out of order.
**Simple:** A chef cooks the sauce before the pasta, even though the pasta goes on the plate first. Cooking order differs from serving order.

### decoding delay (reorder delay)
**Meaning:** The buffer delay caused by B-frame reordering between decoding and presentation order.
**Usage:** "B-frames add a frame or two of decoding delay you must budget for."
**Related:** B-frame, DTS, latency
**Plain:** Decoding delay is the short wait caused when frames are unpacked in a different order than they are shown, so the player must hold some frames back.
**Simple:** You receive puzzle pieces in a shuffled order, so you wait a moment to sort them before showing the picture.

### timebase
**Meaning:** The unit of stream timestamps, expressing ticks per second for PTS/DTS values.
**Usage:** "A wrong timebase makes 25 fps look like 90,000 fps maths on paper."
**Related:** PTS, DTS
**Plain:** A timebase is the unit that video time labels are counted in: how many ticks make up one second.
**Simple:** One clock counts in seconds, another in tiny ticks. Reading the wrong clock makes a short video seem wildly long.

### timestamp handling / timestamp correction
**Meaning:** Normalising, offsetting and repairing timestamps at ingest so segments and subtitles stay in sync.
**Usage:** "Most lip-sync bugs are timestamp handling bugs, not codec bugs."
**Related:** PTS, DTS, muxing
**Plain:** Timestamp correction fixes and lines up the time labels in incoming video, so pieces, sound and subtitles stay in sync.
**Simple:** A movie's voices lag behind the lips until the time labels are fixed; then speech matches mouths again.

### muxing
**Meaning:** Combining elementary audio, video and subtitle streams into a container or transport stream.
**Usage:** "Muxing mistakes drop subtitle tracks even when encodes are perfect."
**Related:** demuxing, container, transmuxing
**Plain:** Muxing bundles separate audio, video and subtitle streams into one file or stream that players can open.
**Simple:** Packing a lunchbox: sandwich, juice and a note go into one box you can carry together.

### demuxing
**Meaning:** Splitting a container into its elementary streams for processing or re-encoding.
**Usage:** "Demux first, then you can process audio and video independently."
**Related:** muxing, elementary stream
**Plain:** Demuxing splits a media file into its separate streams, such as audio, video and subtitles, so each can be worked on alone.
**Simple:** Unpacking a lunchbox so you can heat the soup and chill the drink separately.

### ingest
**Meaning:** Getting content into the processing system, including validation, normalisation and metadata capture.
**Usage:** "Ingest rejects files with broken timecode before they waste encodes."
**Related:** contribution, transcoding, QC
**Plain:** Ingest is bringing new video into a processing system: checking it is valid, tidying its format and recording details about it.
**Simple:** A library receives a donated book, checks pages aren't missing, adds a label and logs it before shelving.

### mezzanine ingest
**Meaning:** Accepting a high-quality intermediate file as the canonical source for all renditions.
**Usage:** "Mezzanine ingest means every ladder rung derives from one master."
**Related:** mezzanine codec, transcoding
**Plain:** Mezzanine ingest accepts one high-quality master file as the official source, and every lower-quality version is made from it.
**Simple:** A bakery keeps one perfect recipe card, and every size of cake is baked from that card, never from another cake.

### QC (quality control)
**Meaning:** Automated and human checks on ingested or encoded media for errors before publication.
**Usage:** "QC flagged frozen frames in rung three that no one spotted by eye."
**Related:** loudness QC, compliance checking
**Plain:** Quality control (QC) is checking video, by tools and by people, for problems like frozen frames or missing sound before it is published.
**Simple:** Before a movie goes live, a checker spots a few seconds where the picture freezes, and it gets fixed first.

### loudness normalisation (at encode)
**Meaning:** Adjusting audio gain to a loudness target during packaging so playback levels are consistent.
**Usage:** "Apply loudness normalisation at encode, not in the player."
**Related:** LUFS, true peak, dynamic range compression
**Plain:** Loudness normalisation at encode adjusts the volume of the audio while the video is being prepared, so everything plays at a consistent level.
**Simple:** You switch from a quiet show to an ad, and it isn't suddenly blasting; both sound about equally loud.

### GOP alignment (segment alignment)
**Meaning:** Aligning keyframes exactly with segment boundaries so players can switch renditions cleanly.
**Usage:** "GOP alignment is non-negotiable for adaptive switching."
**Related:** GOP, segment, CMAF
**Plain:** GOP alignment puts complete pictures (keyframes) exactly at the start of every segment in every quality version, so players can switch quality cleanly.
**Simple:** Every copy of a book starts each chapter on the same page, so you can swap copies mid-read without losing your place.

### closed GOP at segments
**Meaning:** Ensuring each segment starts with a closed GOP so it decodes standalone.
**Usage:** "Open GOPs at segment edges cause a glitch on every rendition switch."
**Related:** closed GOP, segment
**Plain:** A closed GOP at each segment means every segment begins with a group of frames that doesn't depend on earlier frames, so it can be played on its own.
**Simple:** Each episode of a series recaps what you need, so you can start any episode without watching the one before.

### storyboard / thumbnail sprites
**Meaning:** Tile images sampled across a title used for scrub thumbnails and preview rails.
**Usage:** "Generate storyboard tiles during encoding so seeking previews are free."
**Related:** thumbnails, trick-play, sprite sheet
**Plain:** Storyboard or thumbnail sprites are images made of many small snapshots taken across a video, shown as previews when you drag along the timeline.
**Simple:** Dragging your finger along a video's progress bar, little preview pictures pop up showing what's at each moment.

### trick-play
**Meaning:** Fast-forward, rewind and scrubbing modes using thumbnails, I-frames or special streams.
**Usage:** "Trick-play over thumbnails feels instant even on slow networks."
**Related:** storyboard, I-frame trick mode
**Plain:** Trick-play covers fast-forward, rewind and scrubbing, using small preview pictures, key frames or special streams to show where you are.
**Simple:** Holding fast-forward on a show, you see quick snapshots flying by until you let go at the right scene.

### I-frame trick mode
**Meaning:** Playing only keyframes rapidly to simulate fast-forward at low cost.
**Usage:** "I-frame trick mode is the cheap classic for 8x playback."
**Related:** trick-play, keyframe
**Plain:** I-frame trick mode fast-forwards by showing only the complete key frames in quick succession, which is cheap to do.
**Simple:** Flipping through a photo album by looking only at the first photo of each page.

### subtitle burn-in
**Meaning:** Rendering subtitles into the picture itself, as opposed to carrying them as a separate track.
**Usage:** "Burn-in subtitles cannot be turned off, so prefer sidecar tracks."
**Related:** sidecar subtitles, closed captions
**Plain:** Subtitles are permanently added to the video image. They cannot be removed or adjusted separately from the video.
**Simple:** The words on the screen are part of the video, like painted on. You can't turn them off without changing the whole picture.

### sidecar subtitle track
**Meaning:** A separate timed-text track delivered alongside video, selectable by the viewer.
**Usage:** "Sidecar tracks let viewers toggle languages without a re-encode."
**Related:** WebVTT, TTML, subtitle burn-in
**Plain:** A sidecar subtitle track is a separate file of timed text delivered alongside the video, which viewers can turn on or switch.
**Simple:** You pick Spanish subtitles from the menu, and the words appear without changing the movie itself.

### subtitle conversion
**Meaning:** Translating between timed-text formats such as SRT, WebVTT and TTML with timing preserved.
**Usage:** "Subtitle conversion bugs are usually timing scale bugs."
**Related:** WebVTT, TTML, sidecar subtitle track
**Plain:** Subtitle conversion changes subtitles from one text format to another while keeping each line's timing correct.
**Simple:** Subtitles saved for one app are converted for another, and each line still pops up as the character speaks.

### closed captions
**Meaning:** Text tracks describing dialogue and significant sounds for accessibility, toggleable like subtitles.
**Usage:** "Closed captions are legally required on much broadcast-originated content."
**Related:** subtitles, accessibility, CEA-608/708
**Plain:** Closed captions are text describing dialogue and important sounds, for people who can't hear the audio, and they can be switched on or off.
**Simple:** Captions show "[door slams]" and "[phone rings]" along with what people say, when switched on.

### CEA-608 / CEA-708
**Meaning:** Legacy and modern US caption standards carried in broadcast video payloads.
**Usage:** "Extract CEA-708 captions and convert them to WebVTT for players."
**Related:** closed captions, WebVTT
**Plain:** CEA-608 and CEA-708 are the older and newer US standards for carrying captions inside broadcast TV signals.
**Simple:** An old TV and a newer TV each read captions hidden in the broadcast, using their own rulebook.

### audio description track
**Meaning:** An accessibility track narrating visuals for blind and low-vision viewers, mixed at playback.
**Usage:** "Ship the audio description track as a separate selectable audio rendition."
**Related:** accessibility, audio ladder
**Plain:** An audio description track is an extra sound track that narrates what's happening on screen, for viewers who are blind or have low vision.
**Simple:** A voice quietly says, "She opens the letter and smiles," between lines of dialogue.

### loudness measurement (in pipeline)
**Meaning:** Measuring integrated and short-term loudness during processing to hit regulatory targets.
**Usage:** "Loudness measurement at ingest catches ads that would blast viewers."
**Related:** LUFS, EBU R128, CALM Act
**Plain:** Loudness measurement during processing checks how loud audio is overall and over short moments, to meet legal volume limits.
**Simple:** A checker flags an ad that would suddenly blast viewers, before it ever reaches anyone's TV.

### encoder farm / encode queue
**Meaning:** Pooled workers executing many encode jobs with scheduling, retries and priority classes.
**Usage:** "The encode queue backs up every premiere morning; prioritise live jobs."
**Related:** transcoding, cloud encoding
**Plain:** An encoder farm or encode queue is a shared pool of computers working through many video compression jobs, with priorities and retries when jobs fail.
**Simple:** A busy kitchen takes order tickets, cooks urgent ones first, and remakes any dish that comes out wrong.

### cloud encoding
**Meaning:** Elasticity-based transcoding using rented compute, scaling workers to demand.
**Usage:** "Cloud encoding absorbs launch-day spikes without owned hardware."
**Related:** encoder farm, hardware encoding
**Plain:** Cloud encoding compresses video on rented computers online, adding more machines when demand rises and fewer when it drops.
**Simple:** On launch day, a video service borrows many extra computers for an hour, then hands them back when it's quiet.

### Just-in-time packaging (JITP)
**Meaning:** Repackaging or transcoding on first request and caching the result, rather than pre-building everything.
**Usage:** "JIT packaging keeps the catalogue lean; popular titles warm the cache."
**Related:** packaging, transmuxing, cache
**Plain:** Just-in-time packaging prepares a video in the needed format only when someone first asks for it, then saves the result for later viewers.
**Simple:** A café makes a rare drink only when someone orders it, then keeps a batch ready for the next customer.

### per-title optimisation workflow
**Meaning:** Measuring a title, probing candidate encodes, and selecting its ladder from the convex hull automatically.
**Usage:** "The per-title optimisation workflow rebuilt our entire catalogue ladder."
**Related:** convex hull, per-title encoding
**Plain:** A per-title optimisation workflow automatically measures a video, tries out test compressions, and picks its set of quality versions from the best options.
**Simple:** A tailor measures each customer, tries a few fittings, then cuts the suit sizes that fit best.

### probe (media probe)
**Meaning:** Extracting stream metadata such as codecs, resolution, frame rate and duration with a tool like ffprobe.
**Usage:** "Always probe the source; filenames lie about codecs constantly."
**Related:** ingest, metadata
**Plain:** A media probe reads details from a video file, such as its format, picture size, frames per second and length.
**Simple:** Before cooking, you read the label: what's inside, how big it is, how long it keeps. The file's name might lie.

### ffprobe / mediainfo concepts
**Meaning:** Tools reporting stream structure and properties used to drive automated encode decisions. (Named as examples of the tool class.)
**Usage:** "Probe in CI so a bad upload fails before it burns a transcode."
**Related:** probe, ingest
**Plain:** Tools like ffprobe and mediainfo report how a media file is built and its properties, so automated systems can decide how to process it.
**Simple:** A checker reads an uploaded video's details and rejects a broken file before any time is wasted on it.

### generational loss (encoding cascading)
**Meaning:** Quality degradation accumulating each time lossy media is decoded and re-encoded.
**Usage:** "Re-encoding a proxy instead of the mezzanine added visible mush."
**Related:** mezzanine codec, transcoding
**Plain:** Generational loss is quality that gets worse each time a compressed video is unpacked and compressed again.
**Simple:** Photocopying a photocopy of a photocopy: each copy gets blurrier until the text is hard to read.

### tandem encoding
**Meaning:** Encoding an already-encoded stream again, compounding loss and artifacts.
**Usage:** "Tandem encoding is why we forbid ladder-to-ladder transcodes."
**Related:** generational loss, transcoding
**Plain:** Tandem encoding compresses a video that was already compressed, stacking up the losses and visual glitches.
**Simple:** Saving a fuzzy online photo, then shrinking and sharing it again, makes it blockier every time.

### smart rendering / stream copy
**Meaning:** Re-encoding only segments around a cut while copying untouched segments bit-exactly.
**Usage:** "Smart rendering keeps edits fast without a full re-encode."
**Related:** stream copy, GOP
**Plain:** Smart rendering re-compresses only the parts of a video near an edit, and copies the untouched parts exactly as they were.
**Simple:** Trimming the start of a long home video finishes in seconds, because only the bit near the cut gets redone.

### stream copy (copy codec)
**Meaning:** Copying streams unchanged into a new container without decoding or re-encoding.
**Usage:** "Stream copy is the fastest possible remux."
**Related:** transmuxing, smart rendering
**Plain:** Stream copy moves audio and video unchanged into a new file type, without unpacking or recompressing them.
**Simple:** Moving clothes from one suitcase to another without unfolding them. Same clothes, new bag, done quickly.

### chapter markers in pipeline
**Meaning:** Timed chapter points embedded during packaging for navigation and ad-break logic.
**Usage:** "Embed chapters at encode time so players inherit them for free."
**Related:** metadata, segmentation
**Plain:** Chapter markers are timed points added while preparing a video, used to jump between sections and to plan ad breaks.
**Simple:** In a movie menu, you pick "Chapter 5" and jump straight to the car chase.

### ad marker insertion (live pipeline)
**Meaning:** Signaling ad break opportunities in manifests and streams for server-side ad insertion.
**Usage:** "Ad marker insertion at encode time keeps SSAI breaks frame-accurate."
**Related:** SCTE-35, SSAI, manifest
**Plain:** Ad marker insertion adds signals to a live stream that say where an ad break may go, so the server can place ads there.
**Simple:** During a live match, a hidden note says "break here", and at that exact moment an ad slides in.

### encoder settings validation
**Meaning:** Checking codec parameters against target device and delivery specifications before encoding.
**Usage:** "Validate encoder settings against the spec matrix or TVs reject the stream."
**Related:** profile, level, compliance
**Plain:** Encoder settings validation checks the planned compression settings against what target devices and delivery rules accept, before encoding starts.
**Simple:** Before baking, you check the oven can reach the recipe's temperature, instead of finding out the cake failed.

### compliance checking (bitstream)
**Meaning:** Verifying an encoded stream obeys codec profile, level and buffering rules.
**Usage:** "Run compliance checking in CI; decoders forgive sins that broadcasters do not."
**Related:** HRD, VBV buffer
**Plain:** Bitstream compliance checking verifies a compressed video follows its format's rules for capability level and data flow, so strict players will accept it.
**Simple:** A forgiving phone plays a video fine, but a strict TV would refuse it. A checker catches the rule-break first.

### film-to-video (FtV) transfer issues
**Meaning:** Problems converting film scans to video ranges and frame rates, including range and cadence errors.
**Usage:** "Most dull-looking transfers are range errors, not bad encodes."
**Related:** dynamic range, telecine pulldown
**Plain:** Film-to-video transfer issues are problems when turning scanned film into video, such as wrong brightness range or uneven frame pacing.
**Simple:** An old film looks dull and grey on TV, not because it was filmed badly, but because it was converted wrong.

### range (signal range: full vs legal)
**Meaning:** Whether pixel values span full 0-255 or the broadcast legal 16-235 luma range.
**Usage:** "Double range conversion washes everything out; check full versus legal range."
**Related:** colour conversion, BT.601
**Plain:** Signal range says whether pixel brightness values use the full span (0–255) or the narrower broadcast span (16–235). Mixing them up makes video look washed out or too dark.
**Simple:** A movie's blacks turn foggy grey because one step treated the picture as using a different brightness scale than it did.

### colour conversion in pipeline
**Meaning:** Transforming between colour spaces and ranges when sources and deliverables differ.
**Usage:** "Colour conversion mistakes are the top cause of washed-out encodes."
**Related:** BT.709, BT.2020, signal range
**Plain:** Colour conversion changes video from one way of describing colours to another when the source and the finished files use different ones.
**Simple:** A bright red car turns dull orange on screen because the colors were translated with the wrong rules.

### bitstream filtering
**Meaning:** Transforming coded streams without full decode, such as adding SEI messages or extracting tracks.
**Usage:** "Bitstream filtering adds the HDR SEI without a re-encode."
**Related:** SEI message, transmuxing
**Plain:** Bitstream filtering changes compressed video data without fully unpacking it, for example adding extra info tags or pulling out one track.
**Simple:** Adding a sticker to a sealed package's label without opening the box and repacking everything inside.

### head-end (encoding head-end)
**Meaning:** The central facility and systems producing broadcast or streaming outputs from contribution feeds.
**Usage:** "The head-end encodes all channels into the adaptive ladder."
**Related:** live encoding, contribution feed
**Plain:** A head-end is the central place and equipment that take incoming video feeds and produce the finished broadcast or streaming channels.
**Simple:** Live feeds from stadiums and studios arrive at one control center, which turns them into the channels you watch at home.

### contribution feed (in pipeline)
**Meaning:** The high-quality feed delivered from venue to encoder, before any distribution encoding.
**Usage:** "Protect the contribution feed quality; no ladder rung can exceed it."
**Related:** ingest, mezzanine codec
**Plain:** A contribution feed is the high-quality video sent from an event venue to the encoder, before it's compressed for viewers. Viewer versions can't look better than it.
**Simple:** A camera crew sends crisp footage from the stadium to the studio; every phone and TV version is made from that.

### encode job / workflow DAG
**Meaning:** A directed graph of processing steps (ingest, encode, package, QC) with dependencies and retries.
**Usage:** "The workflow DAG retries packaging without redoing expensive encodes."
**Related:** encoder farm, pipeline orchestration
**Plain:** An encode workflow graph maps the steps for processing a video (bring in, compress, package, check), which steps wait on others, and what to retry.
**Simple:** A recipe chart: chop, then cook, then plate. If plating fails, you redo only plating, not the cooking.

### pixel format (pix_fmt)
**Meaning:** The memory layout of decoded pixels, such as yuv420p or yuv420p10le, including bit depth.
**Usage:** "A pixel format mismatch silently converts your 10-bit source to 8-bit."
**Related:** chroma subsampling, bit depth
**Plain:** Pixel format describes how decoded pixels are laid out in memory, including how many bits store each color value.
**Simple:** A detailed photo saved with fewer color shades quietly loses its smooth sky gradient, showing visible bands.

### hardware-accelerated pipeline (zero-copy)
**Meaning:** Moving frames through GPU encode without returning to CPU memory, preserving speed and latency.
**Usage:** "Zero-copy pipelines are how 4K60 live encode stays real-time."
**Related:** hardware encoding, NVENC
**Plain:** A zero-copy hardware pipeline keeps video frames on the graphics chip from start to finish of encoding, never copying them back to main memory, which keeps it fast.
**Simple:** Instead of carrying each dish back and forth between two kitchens, the cook prepares everything at one station, so food comes out faster.

### FFmpeg (libavcodec, libavformat, libav* libraries)
**Meaning:** An open-source command-line toolkit and set of libraries for decoding, encoding, transcoding, filtering, muxing and streaming almost any audio and video format. Its libraries power many players, editors and encoding pipelines.
**Usage:** "Just remux it with FFmpeg using -c copy; there's no need to re-encode."
**Related:** transcoding, muxing, ffprobe / mediainfo concepts, codec
**Plain:** A free, widely used program that can open, convert, cut and combine almost any audio or video file.
**Simple:** A universal kitchen gadget that can chop, blend, slice and juice almost any ingredient.

### video resolution names (SD, HD, 720p, 1080p, 4K UHD, 8K)
**Meaning:** Common names for frame sizes: SD around 480 or 576 lines, HD 1280×720, Full HD 1920×1080, 4K UHD 3840×2160 and 8K 7680×4320. The trailing p or i means progressive or interlaced scanning.
**Usage:** "Cap the mobile ladder at 1080p; 4K UHD renditions just burn bandwidth on phones."
**Related:** encoding ladder, rendition, progressive video, interlaced video
**Plain:** Labels for how many dots make up each video picture. Higher numbers, like 4K, mean more detail and bigger files.
**Simple:** Like photo prints: a postcard, a poster and a billboard of the same picture.

### SCTE-35 (ad cue markers, splice information)
**Meaning:** A standard for signalling splice points, such as ad breaks and programme boundaries, inside a video stream. Markers travel in MPEG-TS or are carried into HLS and DASH manifests so downstream systems can insert or replace ads.
**Usage:** "The ad didn't play because the SCTE-35 cue arrived after the segment boundary."
**Related:** VAST and VMAP (video ad serving templates), ad marker insertion (live pipeline), MPEG-TS (transport stream), manifest (streaming manifest)
**Plain:** SCTE-35 is a standard signal hidden inside a TV stream that says "an ad break starts here" or "the show resumes here".
**Simple:** Like a stage manager's cue card telling the crew exactly when the interval begins.

### WebVTT (Web Video Text Tracks)
**Meaning:** A plain-text subtitle and caption format with timed cues, optional styling and positioning, used by the HTML track element and supported in HLS and DASH. Files usually use the .vtt extension.
**Usage:** "Convert the SRT to WebVTT and add it as a subtitle rendition in the HLS manifest."
**Related:** sidecar subtitle track, closed captions, subtitle conversion, HLS (HTTP Live Streaming)
**Plain:** WebVTT is a simple text file format that holds subtitles with timings, so web video players show the right words at the right moment.
**Simple:** A script with timestamps: "0:05 to 0:08 — Where are you going?"

### audio resampling (sample rate conversion)
**Meaning:** Converting digital audio from one sample rate to another, such as 44.1 kHz to 48 kHz, using filtering to avoid aliasing and artefacts. Pipelines resample so all tracks match the rate the encoder or device expects.
**Usage:** "The pops come from naive resampling; use a proper sinc resampler when converting to 48 kHz."
**Related:** sample rate and bit depth, scaling (resampling), audio codec
**Plain:** Changing how many sound snapshots per second an audio file has, so it matches what a device or format expects without sounding worse.
**Simple:** Like converting a recipe for six people to one for eight while keeping the same taste.

### filtergraph (FFmpeg filters)
**Meaning:** A chain or graph of filters, such as scale, crop, overlay or audio mix, that FFmpeg applies to decoded frames, described as a text expression with labelled inputs and outputs. Complex filtergraphs combine several streams.
**Usage:** "Do the logo overlay and scale in one filtergraph so we only decode once."
**Related:** FFmpeg, pixel format (pix_fmt), GStreamer (pipeline-based media framework)
**Plain:** A recipe of steps for a video tool to apply to video and sound, like resizing, cropping or adding a logo, written as one line.
**Simple:** Like a photo app's chain of edits: crop, brighten, add a frame, all applied in order.

### GStreamer (pipeline-based media framework)
**Meaning:** An open-source, plugin-based multimedia framework where applications build pipelines of linked elements for sources, decoders, filters, encoders and sinks. It is widely used in Linux devices, embedded systems and streaming servers.
**Usage:** "Prototype the pipeline with gst-launch, then move it into the app once the caps negotiate."
**Related:** FFmpeg, filtergraph (FFmpeg filters), hardware video decode APIs (NVDEC, VA-API, MediaCodec)
**Plain:** A free toolkit for building video and audio processing by connecting ready-made blocks: read, decode, change, encode, send.
**Simple:** Like building a water system from pipe pieces: tap, filter, heater, shower, each snapped onto the next.

### linear channel (24/7 stream, playout channel)
**Meaning:** A continuous, scheduled stream that plays programmes, ads and live events in sequence like a traditional TV channel, assembled by playout from VOD files and live sources and delivered over streaming formats.
**Usage:** "The FAST service runs 40 linear channels built from the VOD library with a cloud playout."
**Related:** master control (MCR) and playout automation, EPG (electronic program guide), streaming business models (SVOD, AVOD, TVOD, FAST)
**Plain:** A streaming channel that runs all day on a schedule, like regular TV, instead of letting you pick what to watch.
**Simple:** Like a radio station that plays a set programme around the clock, rather than a playlist you choose.

### live-to-VOD (live archive)
**Meaning:** Turning a recorded live stream into an on-demand asset, usually by reusing or repackaging the live segments, trimming start and end, and replacing ads, so viewers can watch it after the event.
**Usage:** "Live-to-VOD should publish within minutes of the final whistle using the live segments."
**Related:** video on demand (VOD), cloud DVR (nDVR, network DVR), live vs VOD packaging
**Plain:** Making a recording of a live broadcast available to watch any time afterwards.
**Simple:** Like a concert that was streamed live and is then posted so people can watch it later.

### MKV (Matroska)
**Meaning:** An open, flexible media container format that can hold any number of video, audio and subtitle tracks, chapters and attachments. It is popular for archives and downloads; WebM is a restricted subset of it.
**Usage:** "Remux the MKV to MP4 for streaming; the codecs are fine, the container isn't."
**Related:** container format, WebM, MOV (QuickTime File Format)
**Plain:** A file type for videos that can bundle the picture, several soundtracks, subtitles and chapters together in one file.
**Simple:** Like a box set that holds the film, extra soundtracks and subtitle booklets in one case.

### MOV (QuickTime File Format)
**Meaning:** Apple's media container format, organised in atoms (boxes), and the basis for the ISO base media file format used by MP4. It is common for camera files and production masters such as ProRes.
**Usage:** "The camera delivers ProRes in MOV; transcode to MP4 with H.264 for review copies."
**Related:** MKV (Matroska), ISO BMFF (ISO base media file format), ProRes
**Plain:** A video file type made by Apple, widely used by cameras and editing software, and the ancestor of the common MP4 format.
**Simple:** Like the original recipe that a popular dish was later based on; both share the same basic structure.

### planar and semi-planar pixel formats (NV12, I420, P010)
**Meaning:** Common raw YUV 4:2:0 frame layouts: I420 stores Y, U and V in three separate planes; NV12 stores Y then interleaved UV (semi-planar); P010 is the 10-bit semi-planar form. Hardware decoders and encoders often require NV12 or P010.
**Usage:** "The decoder outputs NV12 but the filter wants I420, so we're paying for a conversion every frame."
**Related:** pixel format (pix_fmt), chroma subsampling, hardware video decode APIs (NVDEC, VA-API, MediaCodec)
**Plain:** Different ways of arranging a video frame's brightness and colour data in memory. Tools must agree on the same arrangement or convert between them.
**Simple:** Like storing a deck of cards either sorted into three piles by type or in one brightness pile plus one mixed colour pile.

### SRT subtitles (SubRip text format)
**Meaning:** A simple plain-text subtitle format of numbered cues, each with start and end timestamps and lines of text. It is widely supported in players but usually converted to WebVTT or other formats for streaming.
**Usage:** "Convert the SRT to WebVTT for HLS; players won't load SRT sidecars directly."
**Related:** sidecar subtitle track, subtitle conversion, WebVTT
**Plain:** A simple text file listing subtitles with the times each line should appear and disappear.
**Simple:** Like a script with stopwatch times next to each line saying when it should show on screen.

### TTML and IMSC (Timed Text Markup Language, IMSC1)
**Meaning:** TTML is a W3C XML format for timed subtitles and captions with styling and positioning; IMSC is its constrained profile for internet delivery. Both are common in DASH, CMAF and broadcast or studio deliveries.
**Usage:** "The DASH packager wants IMSC1 text tracks, so convert the SRT files to TTML first."
**Related:** WebVTT (Web Video Text Tracks), closed captions, sidecar subtitle track, DASH (Dynamic Adaptive Streaming over HTTP)
**Plain:** A text file format that says which subtitle words to show, when, where on screen and in what style. IMSC is a stricter version made for online video.
**Simple:** Like a theatre prompt script listing each line with the exact second it appears and where on the screen it sits.

### WebM
**Meaning:** An open media container based on a subset of Matroska, designed for the web. It carries VP8, VP9 or AV1 video with Vorbis or Opus audio and plays natively in major browsers.
**Usage:** "Serve a WebM with AV1 as the first source and fall back to MP4 for older Safari."
**Related:** VP9, AV1 (AOMedia Video 1), Opus, MP4 (ISO base media file format, ISOBMFF)
**Plain:** An open, royalty-free file format for video on websites. It wraps the compressed picture and sound so browsers can play them directly.
**Simple:** Like a standard lunchbox that fits in every school locker; what matters is the food packed inside, the box just makes it portable.

### x264 / x265 / SVT-AV1 (open-source software encoders)
**Meaning:** Widely used open-source encoders that compress video to H.264 (x264), HEVC (x265) and AV1 (SVT-AV1) on the CPU. They expose presets trading encoding speed against compression efficiency and are built into tools like FFmpeg.
**Usage:** "Bump x264 from veryfast to medium for VOD; we have the CPU budget and it saves about ten percent bitrate."
**Related:** H.264 (AVC, Advanced Video Coding), HEVC (High Efficiency Video Coding), AV1 (AOMedia Video 1), transcoding
**Plain:** Free programs that shrink video files into common formats. You choose between finishing fast and making the file as small as possible.
**Simple:** Like packing a suitcase: throw things in quickly, or take time folding carefully so more fits in the same bag.

### 360-degree video (equirectangular projection, cubemap projection)
**Meaning:** Spherical video that captures every viewing direction and stores it as flat 2D frames using a projection such as equirectangular or cubemap. The player unwraps the frame onto a sphere and shows the part the viewer looks at.
**Usage:** "Switch the 360 encode to cubemap; equirectangular wastes bits stretching the poles."
**Related:** cubemap sampling and seam handling, transcoding, video player (media player, player SDK)
**Plain:** Video that records in every direction at once. It is saved as a flat stretched picture, and the player bends it back into a sphere you can look around.
**Simple:** Like a world map that flattens the round globe; the player wraps it back into a globe and you look around inside it.

### encoder overload (encoder falling behind real time)
**Meaning:** A live encoding condition where the encoder cannot process frames as fast as they arrive, usually from too little CPU or GPU or too slow a preset. It causes dropped frames, rising latency or stuttering output.
**Usage:** "The stream stutters because of encoder overload; drop the preset to veryfast or switch to the hardware encoder."
**Related:** live streaming, frame drops, x264 / x265 / SVT-AV1 (open-source software encoders), rebuffering (stalling)
**Plain:** The computer compressing a live video cannot keep up with the incoming pictures, so frames get skipped and viewers see stutter.
**Simple:** Like a cashier scanning slower than customers arrive; the queue grows until some customers simply leave.

### forced subtitles (forced narratives)
**Meaning:** A subtitle track or flagged events shown even when the viewer has subtitles off, used to translate foreign-language dialogue, signs or on-screen text that the main audio does not explain. Players select them automatically to match the audio language.
**Usage:** "Flag the Elvish lines as forced subtitles so English viewers see them without turning captions on."
**Related:** closed captions, sidecar subtitle track, audio track selection (multi-language audio, alternate audio)
**Plain:** Subtitles that appear even with subtitles switched off, only for moments the viewer could not otherwise understand, like a character speaking another language.
**Simple:** In an English film, a character speaks Japanese for one scene, and the translation appears on screen automatically.

### IMF (Interoperable Master Format)
**Meaning:** A SMPTE standard for delivering high-quality masters as separate components, such as video, audio and subtitle files, plus composition playlists that describe each version. New versions reuse shared assets instead of duplicating full masters.
**Usage:** "The studio delivered an IMF package, so the French cut is just a new CPL plus the dubbed audio."
**Related:** MXF (Material Exchange Format), mezzanine codec, media asset management (MAM)
**Plain:** A professional way to deliver a finished film as separate parts plus a list that says how to assemble each version, such as each language or edit.
**Simple:** Like a LEGO set with one parts bag and several instruction booklets, each building a slightly different model from the same bricks.

### live captioning (real-time ASR captions)
**Meaning:** Generating captions for a live stream as it happens, typically with automatic speech recognition or a human stenographer. The text is inserted as embedded captions or a WebVTT track with only seconds of delay.
**Usage:** "Turn on live captioning for the keynote; the ASR adds about three seconds of delay to the caption track."
**Related:** closed captions, Speech-to-text (STT, ASR), WebVTT (Web Video Text Tracks), live streaming
**Plain:** Writing out the spoken words of a live broadcast as text on screen within seconds, usually by software that recognises speech (automatic speech recognition).
**Simple:** Like a fast typist at a conference turning every word into text on a screen just behind the speaker.

### live clipping (highlight clips)
**Meaning:** Creating short, shareable clips from a live stream or on-demand video by selecting start and end points, often while the event is still running. Clips are usually cut on segment boundaries or quickly re-encoded.
**Usage:** "Live clipping lets the social team post the goal within a minute of it happening."
**Related:** live-to-VOD, HLS (HTTP Live Streaming), transcoding, DVR window
**Plain:** Cutting a short piece out of a live broadcast so it can be shared right away, often while the event is still going on.
**Simple:** While a football match is still on, the winning goal already appears as a 20-second video you can share.

### media asset management (MAM)
**Meaning:** A system that stores, catalogues, versions and tracks media files such as video, audio and images along with rich metadata and rights information. It drives workflows like ingest, review, transcoding and delivery.
**Usage:** "Register the new masters in the MAM so rights and subtitles are linked before we transcode."
**Related:** IMF (Interoperable Master Format), mezzanine ingest, transcoding, metadata
**Plain:** A system that keeps a company's video and audio files organised, labelled and searchable, including who may use them and which versions exist.
**Simple:** Like a library catalogue for a TV station's videos, telling you where each one is, which edition, and who may borrow it.

### MXF (Material Exchange Format)
**Meaning:** A SMPTE container format used in professional broadcast and post-production for mezzanine, archive and delivery files. It wraps video, audio and rich metadata and is the basis of IMF packages.
**Usage:** "The broadcaster wants XDCAM HD in MXF, not an MP4, for playout."
**Related:** IMF (Interoperable Master Format), mezzanine codec, MP4 (ISO base media file format, ISOBMFF), container
**Plain:** A professional file wrapper used by TV broadcasters and studios to store high-quality video, sound and descriptive information together.
**Simple:** Like the sturdy shipping crate used between factories, rather than the gift box sold in shops.
