# Encoding Pipeline

### transcoding
**Meaning:** Decoding a stream and re-encoding it into a different codec, rendition set, or bitrate ladder.
**Usage:** "The transcoding farm turns one mezzanine into the full adaptive ladder."
**Related:** transmuxing, encoding ladder, rendition

### transmuxing (remuxing light)
**Meaning:** Repackaging elementary streams into a different container without re-encoding the audio or video.
**Usage:** "Transmuxing TS to fragmented MP4 is instant because nothing is re-encoded."
**Related:** transcoding, container, packaging

### remux
**Meaning:** Informal term for changing container or streaming format while keeping encoded streams untouched.
**Usage:** "Just remux it for HLS; the video itself does not need a new encode."
**Related:** transmuxing, container

### container (media container)
**Meaning:** A file or stream format wrapping audio, video, subtitles and metadata, such as MP4, Matroska or MPEG-TS.
**Usage:** "The container is the box; the codecs inside are what differ."
**Related:** codec, MP4, MPEG-TS, fragmented MP4

### elementary stream
**Meaning:** A single coded audio or video stream without container wrapping.
**Usage:** "Mux the elementary streams into the package format at the end."
**Related:** container, bitstream

### encoding ladder
**Meaning:** The set of renditions at increasing resolutions and bitrates offered for adaptive streaming.
**Usage:** "Our ladder has six rungs from 360p to 4K, plus audio variants."
**Related:** rendition, ABR, bitrate ladder

### rendition
**Meaning:** One encoded variant at a specific resolution, bitrate and codec within an adaptive presentation.
**Usage:** "Each rendition ships as its own playlist in the master manifest."
**Related:** encoding ladder, representation, variant

### representation (DASH)
**Meaning:** The DASH term for a single rendition stream described in the MPD.
**Usage:** "A new representation appears in the MPD for every ladder rung."
**Related:** rendition, MPD, adaptation set

### variant (HLS)
**Meaning:** The HLS term for a rendition listed in a master playlist with its bandwidth attributes.
**Usage:** "Add a variant entry for the new 720p rung to the master playlist."
**Related:** rendition, master playlist, HLS

### adaptation set
**Meaning:** In DASH, a group of representations carrying the same kind of content, for example all video rungs.
**Usage:** "Video representations live in one adaptation set, audio in another."
**Related:** representation, MPD

### hardware encoding
**Meaning:** Encoding on dedicated silicon in GPUs or appliances, very fast but usually less efficient than software encoders.
**Usage:** "Hardware encoding keeps live ingest latency low; we pay in bits."
**Related:** software encoding, NVENC, Quick Sync

### software encoding
**Meaning:** Encoding on general-purpose CPU with libraries such as x264, x265 or SVT-AV1, maximising quality per bit.
**Usage:** "Software encoding wins for VOD where hours are acceptable."
**Related:** hardware encoding, encoder preset

### NVENC
**Meaning:** NVIDIA's hardware video encoder in its GPUs, used for fast live and cloud encoding.
**Usage:** "NVENC at a good preset is close enough for live sports."
**Related:** hardware encoding, Quick Sync, VideoToolbox

### Quick Sync
**Meaning:** Intel's integrated-GPU hardware encoder for low-latency encode on commodity machines.
**Usage:** "Quick Sync is fine for contribution feeds where latency matters most."
**Related:** NVENC, hardware encoding

### VideoToolbox
**Meaning:** Apple's hardware H.264/HEVC encode and decode framework on macOS and iOS.
**Usage:** "VideoToolbox gives us hardware encode on every Mac and iPhone."
**Related:** NVENC, Quick Sync, hardware encoding

### two-pass encoding
**Meaning:** Encoding twice: a first analysis pass gathers statistics, a second spends bits optimally against a target.
**Usage:** "Two-pass VBR is how we hit tight file-size targets without quality cliffs."
**Related:** VBR, rate control, lookahead

### single-pass encoding
**Meaning:** Encoding in one pass with real-time rate control, necessary for live but less optimal than two-pass.
**Usage:** "Live sports uses single-pass; VOD premieres use two-pass."
**Related:** two-pass encoding, live encoding

### live encoding
**Meaning:** Encoding a contribution feed in real time into an adaptive ladder for immediate streaming.
**Usage:** "Live encoding starts playout while the event is still running."
**Related:** contribution feed, segment, latency

### VOD encoding (file-based encoding)
**Meaning:** Offline encoding of an existing file into a ladder with full analysis passes and quality checks.
**Usage:** "VOD encoding can afford per-title optimisation and slow presets."
**Related:** live encoding, per-title encoding

### per-title encoding
**Meaning:** Choosing ladder resolutions and bitrates per title based on measured complexity, rather than one fixed ladder.
**Usage:** "Per-title encoding saves huge bitrate on animation versus action."
**Related:** encoding ladder, convex hull, complexity analysis

### per-scene encoding
**Meaning:** Optimising encoding decisions scene by scene within a title for the best quality-bitrate trade-off.
**Usage:** "Per-scene encoding targets each cut's ideal resolution and bitrate."
**Related:** per-title encoding, scene cut, convex hull

### convex hull (Pareto frontier)
**Meaning:** The set of resolution-bitrate points with no better alternative, used to pick the optimal ladder.
**Usage:** "Only points on the convex hull deserve a place in the ladder."
**Related:** per-title encoding, encoding ladder

### bitrate ladder (see encoding ladder)
**Meaning:** Alias emphasising the bitrate steps offered to adaptive players across network conditions.
**Usage:** "Test the bitrate ladder on real throttled connections, not just theory."
**Related:** encoding ladder, rendition

### scene-cut detection
**Meaning:** Finding frames where the scene changes so the encoder can place a keyframe and reset prediction.
**Usage:** "Scene-cut detection keeps the first frames after a cut from smearing."
**Related:** keyframe, GOP, shot boundary

### shot boundary
**Meaning:** The frame where one camera shot ends and another begins, a natural GOP boundary.
**Usage:** "Force a shot boundary keyframe or the transition ghosts for half a second."
**Related:** scene-cut detection, keyframe

### flash frame / fade handling
**Meaning:** Encoder care around fades and flashes so rate control does not starve or overspend on transient frames.
**Usage:** "That fade to black made the encoder spike; fade handling fixed it."
**Related:** weighted prediction, rate control

### preprocessing (pre-processing)
**Meaning:** Steps before encoding such as deinterlacing, scaling, denoising and colour conversion.
**Usage:** "Preprocessing bugs look exactly like encoder bugs in the output."
**Related:** deinterlacing, scaling, colour conversion

### deinterlacing
**Meaning:** Converting interlaced broadcast fields into full progressive frames for modern displays.
**Usage:** "Deinterlacing badly leaves combing on every moving edge."
**Related:** interlaced video, progressive video, bob weaving

### interlaced video
**Meaning:** Video storing alternate field lines per frame, designed for old CRT broadcast displays.
**Usage:** "Archival broadcast tapes arrive interlaced and need deinterlacing."
**Related:** progressive video, deinterlacing, field

### progressive video
**Meaning:** Video in which each frame is drawn line by line in full, the modern streaming standard.
**Usage:** "Always deliver progressive; players assume it."
**Related:** interlaced video, frame rate

### field (video field)
**Meaning:** One half of an interlaced frame, containing alternate lines captured at a distinct instant.
**Usage:** "Each field is only half a picture but a full moment in time."
**Related:** interlaced video, deinterlacing

### bob weaving
**Meaning:** Deinterlacing by treating each field as its own frame versus weaving fields together.
**Usage:** "Bob deinterlacing keeps motion smooth at the cost of vertical detail."
**Related:** deinterlacing, weave

### scaling (resampling)
**Meaning:** Changing spatial resolution, ideally with a high-quality filter to avoid ringing or blur.
**Usage:** "Cheap scaling filters are visible on every text overlay."
**Related:** downscaling, upscaling, lanczos filter

### downscaling
**Meaning:** Reducing resolution for lower ladder rungs, which should be filtered to avoid aliasing.
**Usage:** "Downscaling with a lanczos filter kept the 360p rung watchable."
**Related:** scaling, upscaling

### upscaling
**Meaning:** Increasing resolution beyond the source, useful for display but adding no new information.
**Usage:** "Upscaling DVD rips for 4K manifests is pointless and expensive."
**Related:** super-resolution, scaling

### super-resolution
**Meaning:** ML-based upscaling that synthesises plausible detail beyond the source resolution.
**Usage:** "Super-resolution on archive content is impressive but must be labelled."
**Related:** upscaling, enhancement

### frame rate (fps)
**Meaning:** The number of frames shown per second, such as 24p film or 50/60p sports.
**Usage:** "Sports looks wrong at 24 fps; shoot and deliver 50 or 60."
**Related:** frame rate conversion, temporal resolution

### frame rate conversion
**Meaning:** Changing frame rate, for example 24p film to 25p broadcast, with duplication or interpolation trade-offs.
**Usage:** "Frame rate conversion from 24 to 25 speeds film up by 4 percent."
**Related:** pulldown, judder, fps

### telecine pulldown (3:2 pulldown)
**Meaning:** The NTSC method of mapping 24 fps film into 60-field video by uneven field repetition.
**Usage:** "Bad inverse telecine leaves a visible cadence in the film."
**Related:** inverse telecine, frame rate conversion

### inverse telecine (IVTC)
**Meaning:** Recovering the original progressive frames from a telecined interlaced transfer.
**Usage:** "Run IVTC before encoding or motion cadence breaks."
**Related:** telecine pulldown, deinterlacing

### judder
**Meaning:** Uneven motion from irregular frame display timing, notably 24p on 60 Hz without proper handling.
**Usage:** "Slow pans judder on mismatched displays; that is display cadence, not the encode."
**Related:** frame rate conversion, cadence

### variable frame rate (VFR)
**Meaning:** Video whose frames are not evenly spaced in time, common in screen recordings and phone captures.
**Usage:** "VFR timestamps break naive players; normalise to CFR on ingest."
**Related:** CFR, timestamps, PTS

### constant frame rate (CFR)
**Meaning:** Video with evenly spaced frame timestamps, the safe assumption for streaming players.
**Usage:** "Convert VFR screen captures to CFR before packaging."
**Related:** VFR, timestamps

### PTS (presentation timestamp)
**Meaning:** The time at which a frame or sample must be presented to the viewer, in stream timebase units.
**Usage:** "Check PTS monotonicity first when audio drifts out of sync."
**Related:** DTS, timestamps, timebase

### DTS (decoding timestamp)
**Meaning:** The time at which a frame must be fed to the decoder, which precedes PTS when B-frames reorder pictures.
**Usage:** "Negative PTS-DTS offsets are normal when B-frames are used."
**Related:** PTS, reordering, decoding delay

### decoding delay (reorder delay)
**Meaning:** The buffer delay caused by B-frame reordering between decoding and presentation order.
**Usage:** "B-frames add a frame or two of decoding delay you must budget for."
**Related:** B-frame, DTS, latency

### timebase
**Meaning:** The unit of stream timestamps, expressing ticks per second for PTS/DTS values.
**Usage:** "A wrong timebase makes 25 fps look like 90,000 fps maths on paper."
**Related:** PTS, DTS

### timestamp handling / timestamp correction
**Meaning:** Normalising, offsetting and repairing timestamps at ingest so segments and subtitles stay in sync.
**Usage:** "Most lip-sync bugs are timestamp handling bugs, not codec bugs."
**Related:** PTS, DTS, muxing

### muxing
**Meaning:** Combining elementary audio, video and subtitle streams into a container or transport stream.
**Usage:** "Muxing mistakes drop subtitle tracks even when encodes are perfect."
**Related:** demuxing, container, transmuxing

### demuxing
**Meaning:** Splitting a container into its elementary streams for processing or re-encoding.
**Usage:** "Demux first, then you can process audio and video independently."
**Related:** muxing, elementary stream

### ingest
**Meaning:** Getting content into the processing system, including validation, normalisation and metadata capture.
**Usage:** "Ingest rejects files with broken timecode before they waste encodes."
**Related:** contribution, transcoding, QC

### mezzanine ingest
**Meaning:** Accepting a high-quality intermediate file as the canonical source for all renditions.
**Usage:** "Mezzanine ingest means every ladder rung derives from one master."
**Related:** mezzanine codec, transcoding

### QC (quality control)
**Meaning:** Automated and human checks on ingested or encoded media for errors before publication.
**Usage:** "QC flagged frozen frames in rung three that no one spotted by eye."
**Related:** loudness QC, compliance checking

### loudness normalisation (at encode)
**Meaning:** Adjusting audio gain to a loudness target during packaging so playback levels are consistent.
**Usage:** "Apply loudness normalisation at encode, not in the player."
**Related:** LUFS, true peak, dynamic range compression

### GOP alignment (segment alignment)
**Meaning:** Aligning keyframes exactly with segment boundaries so players can switch renditions cleanly.
**Usage:** "GOP alignment is non-negotiable for adaptive switching."
**Related:** GOP, segment, CMAF

### closed GOP at segments
**Meaning:** Ensuring each segment starts with a closed GOP so it decodes standalone.
**Usage:** "Open GOPs at segment edges cause a glitch on every rendition switch."
**Related:** closed GOP, segment

### storyboard / thumbnail sprites
**Meaning:** Tile images sampled across a title used for scrub thumbnails and preview rails.
**Usage:** "Generate storyboard tiles during encoding so seeking previews are free."
**Related:** thumbnails, trick-play, sprite sheet

### trick-play
**Meaning:** Fast-forward, rewind and scrubbing modes using thumbnails, I-frames or special streams.
**Usage:** "Trick-play over thumbnails feels instant even on slow networks."
**Related:** storyboard, I-frame trick mode

### I-frame trick mode
**Meaning:** Playing only keyframes rapidly to simulate fast-forward at low cost.
**Usage:** "I-frame trick mode is the cheap classic for 8x playback."
**Related:** trick-play, keyframe

### subtitle burn-in
**Meaning:** Rendering subtitles into the picture itself, as opposed to carrying them as a separate track.
**Usage:** "Burn-in subtitles cannot be turned off, so prefer sidecar tracks."
**Related:** sidecar subtitles, closed captions

### sidecar subtitle track
**Meaning:** A separate timed-text track delivered alongside video, selectable by the viewer.
**Usage:** "Sidecar tracks let viewers toggle languages without a re-encode."
**Related:** WebVTT, TTML, subtitle burn-in

### subtitle conversion
**Meaning:** Translating between timed-text formats such as SRT, WebVTT and TTML with timing preserved.
**Usage:** "Subtitle conversion bugs are usually timing scale bugs."
**Related:** WebVTT, TTML, sidecar subtitle track

### closed captions
**Meaning:** Text tracks describing dialogue and significant sounds for accessibility, toggleable like subtitles.
**Usage:** "Closed captions are legally required on much broadcast-originated content."
**Related:** subtitles, accessibility, CEA-608/708

### CEA-608 / CEA-708
**Meaning:** Legacy and modern US caption standards carried in broadcast video payloads.
**Usage:** "Extract CEA-708 captions and convert them to WebVTT for players."
**Related:** closed captions, WebVTT

### audio description track
**Meaning:** An accessibility track narrating visuals for blind and low-vision viewers, mixed at playback.
**Usage:** "Ship the audio description track as a separate selectable audio rendition."
**Related:** accessibility, audio ladder

### loudness measurement (in pipeline)
**Meaning:** Measuring integrated and short-term loudness during processing to hit regulatory targets.
**Usage:** "Loudness measurement at ingest catches ads that would blast viewers."
**Related:** LUFS, EBU R128, CALM Act

### encoder farm / encode queue
**Meaning:** Pooled workers executing many encode jobs with scheduling, retries and priority classes.
**Usage:** "The encode queue backs up every premiere morning; prioritise live jobs."
**Related:** transcoding, cloud encoding

### cloud encoding
**Meaning:** Elasticity-based transcoding using rented compute, scaling workers to demand.
**Usage:** "Cloud encoding absorbs launch-day spikes without owned hardware."
**Related:** encoder farm, hardware encoding

### Just-in-time packaging (JITP)
**Meaning:** Repackaging or transcoding on first request and caching the result, rather than pre-building everything.
**Usage:** "JIT packaging keeps the catalogue lean; popular titles warm the cache."
**Related:** packaging, transmuxing, cache

### per-title optimisation workflow
**Meaning:** Measuring a title, probing candidate encodes, and selecting its ladder from the convex hull automatically.
**Usage:** "The per-title optimisation workflow rebuilt our entire catalogue ladder."
**Related:** convex hull, per-title encoding

### probe (media probe)
**Meaning:** Extracting stream metadata such as codecs, resolution, frame rate and duration with a tool like ffprobe.
**Usage:** "Always probe the source; filenames lie about codecs constantly."
**Related:** ingest, metadata

### ffprobe / mediainfo concepts
**Meaning:** Tools reporting stream structure and properties used to drive automated encode decisions. (Named as examples of the tool class.)
**Usage:** "Probe in CI so a bad upload fails before it burns a transcode."
**Related:** probe, ingest

### generational loss (encoding cascading)
**Meaning:** Quality degradation accumulating each time lossy media is decoded and re-encoded.
**Usage:** "Re-encoding a proxy instead of the mezzanine added visible mush."
**Related:** mezzanine codec, transcoding

### tandem encoding
**Meaning:** Encoding an already-encoded stream again, compounding loss and artifacts.
**Usage:** "Tandem encoding is why we forbid ladder-to-ladder transcodes."
**Related:** generational loss, transcoding

### smart rendering / stream copy
**Meaning:** Re-encoding only segments around a cut while copying untouched segments bit-exactly.
**Usage:** "Smart rendering keeps edits fast without a full re-encode."
**Related:** stream copy, GOP

### stream copy (copy codec)
**Meaning:** Copying streams unchanged into a new container without decoding or re-encoding.
**Usage:** "Stream copy is the fastest possible remux."
**Related:** transmuxing, smart rendering

### chapter markers in pipeline
**Meaning:** Timed chapter points embedded during packaging for navigation and ad-break logic.
**Usage:** "Embed chapters at encode time so players inherit them for free."
**Related:** metadata, segmentation

### ad marker insertion (live pipeline)
**Meaning:** Signaling ad break opportunities in manifests and streams for server-side ad insertion.
**Usage:** "Ad marker insertion at encode time keeps SSAI breaks frame-accurate."
**Related:** SCTE-35, SSAI, manifest

### encoder settings validation
**Meaning:** Checking codec parameters against target device and delivery specifications before encoding.
**Usage:** "Validate encoder settings against the spec matrix or TVs reject the stream."
**Related:** profile, level, compliance

### compliance checking (bitstream)
**Meaning:** Verifying an encoded stream obeys codec profile, level and buffering rules.
**Usage:** "Run compliance checking in CI; decoders forgive sins that broadcasters do not."
**Related:** HRD, VBV buffer

### film-to-video (FtV) transfer issues
**Meaning:** Problems converting film scans to video ranges and frame rates, including range and cadence errors.
**Usage:** "Most dull-looking transfers are range errors, not bad encodes."
**Related:** dynamic range, telecine pulldown

### range (signal range: full vs legal)
**Meaning:** Whether pixel values span full 0-255 or the broadcast legal 16-235 luma range.
**Usage:** "Double range conversion washes everything out; check full versus legal range."
**Related:** colour conversion, BT.601

### colour conversion in pipeline
**Meaning:** Transforming between colour spaces and ranges when sources and deliverables differ.
**Usage:** "Colour conversion mistakes are the top cause of washed-out encodes."
**Related:** BT.709, BT.2020, signal range

### bitstream filtering
**Meaning:** Transforming coded streams without full decode, such as adding SEI messages or extracting tracks.
**Usage:** "Bitstream filtering adds the HDR SEI without a re-encode."
**Related:** SEI message, transmuxing

### head-end (encoding head-end)
**Meaning:** The central facility and systems producing broadcast or streaming outputs from contribution feeds.
**Usage:** "The head-end encodes all channels into the adaptive ladder."
**Related:** live encoding, contribution feed

### contribution feed (in pipeline)
**Meaning:** The high-quality feed delivered from venue to encoder, before any distribution encoding.
**Usage:** "Protect the contribution feed quality; no ladder rung can exceed it."
**Related:** ingest, mezzanine codec

### encode job / workflow DAG
**Meaning:** A directed graph of processing steps (ingest, encode, package, QC) with dependencies and retries.
**Usage:** "The workflow DAG retries packaging without redoing expensive encodes."
**Related:** encoder farm, pipeline orchestration

### pixel format (pix_fmt)
**Meaning:** The memory layout of decoded pixels, such as yuv420p or yuv420p10le, including bit depth.
**Usage:** "A pixel format mismatch silently converts your 10-bit source to 8-bit."
**Related:** chroma subsampling, bit depth

### hardware-accelerated pipeline (zero-copy)
**Meaning:** Moving frames through GPU encode without returning to CPU memory, preserving speed and latency.
**Usage:** "Zero-copy pipelines are how 4K60 live encode stays real-time."
**Related:** hardware encoding, NVENC

