# Codecs and Compression

### codec (coder-decoder)
**Meaning:** A system that encodes raw audio or video into a compressed bitstream and decodes it back for playback, trading quality for size and bandwidth.
**Usage:** "Pick the codec based on device support first, quality second."
**Related:** encoding, decoding, bitstream, compression
**Plain:** A codec turns raw audio or video into a compressed file to save space, then turns it back for playback. Smaller files usually mean some loss in quality.
**Simple:** A huge camera video gets shrunk to send to a friend. Their phone unpacks it and plays it, looking slightly less sharp.

### lossy compression
**Meaning:** Compression that discards data the eye or ear is unlikely to notice, permanently reducing fidelity in exchange for much smaller files.
**Usage:** "Streaming video is always lossy, so tune it rather than chase perfection."
**Related:** lossless compression, quantization, perceptual quality
**Plain:** Lossy compression makes files much smaller by permanently throwing away details people are unlikely to notice. The removed details cannot be recovered.
**Simple:** You save a photo as a small file. It looks fine, but zooming in shows blocky smudges that weren't in the original.

### lossless compression
**Meaning:** Compression that reconstructs the original signal exactly, used for mastering and archival rather than distribution.
**Usage:** "Keep the lossless master and only derive lossy deliverables from it."
**Related:** mezzanine file, archive, lossy compression
**Plain:** Lossless compression makes files smaller while still allowing the exact original to be rebuilt. It is used for master copies and archives.
**Simple:** A song is zipped into a smaller file. Unzipped, it is identical to the original, down to every note.

### H.264 (AVC, Advanced Video Coding)
**Meaning:** The widely compatible video codec defined by MPEG-4 Part 10, offering good quality at moderate bitrates across nearly all devices.
**Usage:** "H.264 is still our compatibility baseline for older TVs and browsers."
**Related:** H.265, VP9, AV1, profile
**Plain:** H.264 is a widely supported video codec (a way to compress video). It gives good quality at moderate file sizes and plays on nearly every device.
**Simple:** You share a video, and it plays on an old smart TV, a new phone and a web browser without trouble.

### AVC (Advanced Video Coding)
**Meaning:** The ITU/ISO name for H.264, emphasising its standardisation rather than a vendor implementation.
**Usage:** "The spec sheet just lists AVC, which is H.264 by another name."
**Related:** H.264, HEVC, VVC
**Plain:** AVC is the official standards name for H.264. Both names refer to the same video compression format.
**Simple:** One box says 'AVC' and another says 'H.264', yet both videos play on the same phone because they're the same thing.

### H.265 (HEVC, High Efficiency Video Coding)
**Meaning:** The successor to H.264 that roughly halves bitrate at the same quality by using larger blocks and better inter prediction.
**Usage:** "Moving the 4K ladder to H.265 cut our CDN bill by about a third."
**Related:** H.264, AV1, coding tree unit
**Plain:** A video format (a set of rules for squeezing video into fewer bits) that came after H.264. It uses bigger picture blocks and better guessing between frames to need roughly half the data for the same quality.
**Simple:** A movie that once filled two memory cards now fits on one, and it looks just as sharp on your TV.

### HEVC (High Efficiency Video Coding)
**Meaning:** The formal name for H.265, standardised as ITU H.265 and ISO MPEG-H Part 2.
**Usage:** "HEVC playback needs hardware support on most mobile devices."
**Related:** H.265, High Efficiency
**Plain:** The official name for the H.265 video format. Two standards groups published it together, so the same format carries both names.
**Simple:** One song gets listed as "Track 5" on the album and by its title on the radio. Same song, two names.

### AV1 (AOMedia Video 1)
**Meaning:** A royalty-free codec from the Alliance for Open Media designed to beat HEVC and VP9, with strong tools for film grain and screen content.
**Usage:** "AV1 gives us the best quality per bit, but encodes painfully slowly."
**Related:** VP9, royalty-free codec, film grain synthesis
**Plain:** A video format from a group of tech companies that anyone can use without paying patent fees. It aims to squeeze video smaller than HEVC and VP9, and handles film grain and screen recordings especially well.
**Simple:** A free recipe that makes the same cake with less flour than the paid recipes, though baking it takes longer.

### VP9
**Meaning:** Google's open video codec used widely in web streaming, predecessor to AV1 and a strong option where HEVC licensing is a concern.
**Usage:** "YouTube and Chrome made VP9 the default WebM video option."
**Related:** AV1, VP8, WebM
**Plain:** Google's open video format, widely used for streaming on the web. It came before AV1 and is a popular choice when paying patent fees for HEVC is a concern.
**Simple:** A video site plays your clip in a free format so the site avoids paying fees for each viewer.

### VP8
**Meaning:** The first widely adopted open web video codec, now largely superseded by VP9 and AV1.
**Usage:** "VP8 only survives in legacy WebRTC calls."
**Related:** VP9, WebRTC
**Plain:** The first open video format that many websites adopted. Newer formats, VP9 and AV1, have mostly replaced it.
**Simple:** An old browser game still plays its video in an older format, while new apps have moved on to newer ones.

### VVC (Versatile Video Coding, H.266)
**Meaning:** The successor to HEVC, finished in 2020, aiming for about half the bitrate at the same quality at the cost of much more computing. It is used in some broadcasting, but patent licensing and limited device support slow it down, and AV1 and AV2 compete with it.
**Usage:** "VVC saves bandwidth on paper, but too few of our viewers' devices can decode it."
**Related:** HEVC, AV1, AV2, hardware decoder
**Plain:** A video format that needs about half the data of HEVC at the same quality. It takes far more computing work, and many devices can't play it.
**Simple:** A new packing method fits a suitcase's clothes into half the space, but folding everything takes much longer.

### profile
**Meaning:** A defined subset of codec features; a decoder supporting a profile guarantees it can handle any stream in that profile.
**Usage:** "Make sure the profile matches what set-top boxes actually support."
**Related:** level, tier, compatibility
**Plain:** A named set of features chosen from a video format. A player that supports a profile can play any video made with only those features.
**Simple:** A TV box says "plays Main profile." Any video made with just those features plays on it, no surprises.

### level
**Meaning:** Limits on resolution, frame rate, and bitrate within a codec; higher levels allow larger, faster streams.
**Usage:** "That 4K60 stream needs level 5.1 or the TV will reject it."
**Related:** profile, tier, constraints
**Plain:** A set of limits within a video format on picture size, frames per second and data per second. Higher levels allow bigger, faster video, and a player rejects video above the level it supports.
**Simple:** A TV that handles up to a certain size refuses a giant, super-smooth video and shows an error instead.

### GOP (group of pictures)
**Meaning:** A run of frames starting with an intra-coded frame followed by predicted frames, forming the basic unit for seeking and segment alignment.
**Usage:** "Align the GOP to the segment duration or players will stutter on switches."
**Related:** I-frame, segment, closed GOP
**Plain:** A run of video frames that starts with one complete picture, followed by frames stored only as changes. Players jump to and split video at these starting points.
**Simple:** You drag a video slider, and playback snaps to the nearest full picture before continuing.

### I-frame (intra frame, keyframe)
**Meaning:** A frame coded entirely on its own, without reference to other frames; expensive in bits but independently decodable.
**Usage:** "Every segment starts with an I-frame so clients can join mid-stream."
**Related:** P-frame, B-frame, keyframe interval
**Plain:** A video frame stored completely on its own, without relying on any other frame. It takes lots of data, but a player can show it without anything before it.
**Simple:** You join a live stream midway, and the picture appears clearly as soon as a full frame arrives.

### keyframe
**Meaning:** Any frame that can be decoded independently, usually an I-frame marking the start of a GOP or segment.
**Usage:** "Drop a keyframe at every scene cut to keep quality clean."
**Related:** I-frame, GOP, scene cut
**Plain:** Any video frame a player can show without needing other frames, usually marking where a group of frames or a video piece begins.
**Simple:** You skip ahead in a cartoon, and the player waits for a complete drawing before showing anything.

### P-frame (predicted frame)
**Meaning:** A frame coded as differences from a previous reference frame, much cheaper than an I-frame.
**Usage:** "Most frames in the GOP are P-frames referencing earlier pictures."
**Related:** B-frame, I-frame, inter prediction
**Plain:** A video frame stored only as the changes from an earlier frame. Because it records what moved instead of the whole picture, it takes far less data than a full frame.
**Simple:** In a flipbook, a page only notes "the ball moved right" instead of redrawing the whole scene.

### B-frame (bidirectionally predicted frame)
**Meaning:** A frame predicted from both a past and a future reference, giving the best compression but adding decode latency.
**Usage:** "Disable B-frames for low-latency live if the delay hurts more than the bitrate saves."
**Related:** P-frame, reordering delay, reference frame
**Plain:** A video frame built from changes compared with both an earlier and a later frame. This saves the most data, but the player must wait for the later frame first, adding delay.
**Simple:** To draw page five of a flipbook, you peek at both page four and page six, then fill in between.

### intra coding
**Meaning:** Coding a picture using only information within that picture, exploiting spatial redundancy.
**Usage:** "Intra coding is what makes keyframes expensive but self-contained."
**Related:** inter coding, I-frame
**Plain:** Squeezing one picture using only what is inside that same picture, such as repeated patterns or flat areas, without looking at other frames.
**Simple:** A painter describes a blue sky as "all blue across the top" instead of listing every spot.

### inter coding
**Meaning:** Coding a picture as motion-compensated differences from other frames, exploiting temporal redundancy.
**Usage:** "Good inter coding is where most of the compression actually comes from."
**Related:** motion estimation, P-frame, B-frame
**Plain:** Squeezing a video frame by describing how it differs from other frames, using what moved, instead of storing the whole picture again.
**Simple:** A video of a person talking saves only their moving lips, reusing the unchanged background from before.

### macroblock
**Meaning:** In H.264, a 16x16 block that is further partitioned for prediction and transform; the basic processing unit of a frame.
**Usage:** "The encoder evaluates many modes per macroblock to find the cheapest one."
**Related:** coding tree unit, block partitioning
**Plain:** In the H.264 video format, a square of 16 by 16 pixels (picture dots) that the encoder handles as one unit, often splitting it further to find the cheapest way to store it.
**Simple:** A photo gets cut into a grid of small squares, and each square is packed away separately.

### coding tree unit (CTU)
**Meaning:** In HEVC and later codecs, the largest coding block, recursively split into smaller units as needed.
**Usage:** "Larger CTUs in HEVC are a big reason it beats H.264 on 4K."
**Related:** macroblock, quadtree, block partitioning
**Plain:** In HEVC and newer video formats, the largest square block a picture is cut into. Each one can be split again into smaller pieces where more detail is needed.
**Simple:** A big square of blue sky stays whole, while the square holding a face gets cut into tiny pieces.

### block partitioning
**Meaning:** Splitting a picture into blocks of varying sizes so flat areas use large blocks and detail uses small ones.
**Usage:** "Adaptive partitioning lets the encoder spend bits only where detail exists."
**Related:** CTU, quadtree, AV1 partition
**Plain:** Cutting a picture into blocks of different sizes, so plain areas use big blocks and detailed areas use small ones, spending data only where it matters.
**Simple:** A puzzle uses huge pieces for the empty sky and tiny pieces for the busy crowd below.

### motion estimation
**Meaning:** Searching reference frames for blocks that match the current block, storing motion vectors instead of pixel data.
**Usage:** "Motion estimation is usually the most expensive part of encoding."
**Related:** motion vector, motion compensation, inter prediction
**Plain:** The encoder searches earlier or later frames for a block that matches the current one. It then saves a pointer to that match instead of the block's pixels.
**Simple:** Seeing a soccer ball in the next frame, you note "same ball, moved a bit left" instead of redrawing it.

### motion vector
**Meaning:** A displacement pointing from a current block to its best match in a reference frame.
**Usage:** "A zero motion vector means that part of the scene barely moved."
**Related:** motion estimation, motion compensation
**Plain:** An arrow-like note saying how far and which way to shift from the current block to find its best match in a reference frame (an already shown picture).
**Simple:** A note says "the car is three steps right of where it was," so the car never gets redrawn.

### motion compensation
**Meaning:** Predicting a block by copying pixels from a reference frame at the motion vector offset.
**Usage:** "Compensation failures show up as ghosting around fast movement."
**Related:** motion estimation, residual
**Plain:** Building a block of the current frame by copying pixels from an earlier frame, shifted by the distance and direction its motion vector gives.
**Simple:** To show a bird mid-flight, the player copies the bird from the last frame and slides it up a little.

### residual
**Meaning:** The difference between the actual block and its prediction, which is transformed and coded.
**Usage:** "If prediction is good, the residual is tiny and cheap to encode."
**Related:** motion compensation, transform, quantization
**Plain:** The leftover difference between a real block of the picture and the encoder's guess for it. Only this difference is processed and stored.
**Simple:** You guess a photo looks like yesterday's, then only write down the one new sock on the floor.

### transform coding
**Meaning:** Converting residual pixels in the frequency domain (e.g. DCT) so energy concentrates into few coefficients.
**Usage:** "Transform coding is why flat areas compress to almost nothing."
**Related:** DCT, quantization, entropy coding
**Plain:** Turning the leftover differences in a block into a mix of smooth patterns and fine-detail patterns, so most of the information ends up in just a few numbers.
**Simple:** A plain grey wall gets described as "one shade of grey" instead of a hundred separate dot colors.

### DCT (discrete cosine transform)
**Meaning:** The frequency transform at the heart of JPEG and most video codecs, separating smooth structure from detail.
**Usage:** "Quantizing DCT coefficients is where the visible loss is decided."
**Related:** transform coding, quantization, wavelet
**Plain:** A math step used in JPEG photos and most video formats. It turns a block of pixels into a list of numbers that separates the smooth overall shape from fine detail.
**Simple:** A song gets split into its deep bass and its high squeaks, so you can turn down the squeaks you barely hear.

### quantization
**Meaning:** Rounding transform coefficients to fewer distinct values, the main lossy step where quality and bitrate are traded.
**Usage:** "Raise quantization and the file shrinks, but blocking artifacts appear."
**Related:** quantizer parameter, QP, DCT
**Plain:** Rounding the numbers that describe a picture to fewer possible values. This is where detail is permanently lost, and it decides the trade between file size and quality.
**Simple:** A box of 64 crayons gets swapped for 8. The drawing still works, but subtle shades blur together.

### quantizer parameter (QP)
**Meaning:** A codec control where higher values quantize more coarsely, producing lower bitrate and lower quality.
**Usage:** "Sweep QP from 28 to 38 and compare VMAF before picking a default."
**Related:** quantization, CQP, rate control
**Plain:** A setting in a video encoder. Higher values round the picture's numbers more roughly, giving smaller files with lower quality; lower values do the opposite.
**Simple:** Turn a photo-saving slider up and the file shrinks, but faces start looking blotchy.

### entropy coding
**Meaning:** The final lossless stage that assigns shorter codes to more probable symbols, such as CABAC or Huffman coding.
**Usage:** "Entropy coding squeezes out the last 10-15% with zero quality loss."
**Related:** CABAC, CAVLC, Huffman coding
**Plain:** The last packing step, which loses nothing: common symbols get short codes and rare ones get long codes, so the total gets smaller. CABAC and Huffman coding are examples.
**Simple:** In texts to friends, you write "k" for the word you send most, and spell rare words in full.

### CABAC (context-adaptive binary arithmetic coding)
**Meaning:** H.264/HEVC's arithmetic entropy coder that adapts probabilities by context, beating simpler table-based codes.
**Usage:** "CABAC costs CPU compared to CAVLC but saves noticeable bitrate."
**Related:** entropy coding, CAVLC
**Plain:** The packing method in H.264 and HEVC that keeps updating its guesses about what comes next, based on nearby data. It squeezes better than simpler table-based methods but needs more computing.
**Simple:** A phone keyboard learns which word you usually type next and saves more keystrokes than a fixed shortcut list.

### CAVLC (context-adaptive variable-length coding)
**Meaning:** H.264's faster table-based entropy mode, trading a small bitrate penalty for lower complexity.
**Usage:** "Use CAVLC only on constrained hardware; CABAC is the default."
**Related:** CABAC, entropy coding
**Plain:** A faster, simpler packing method in H.264 that looks up codes from fixed tables. Files come out slightly larger, but weaker devices can handle it more easily.
**Simple:** Using a printed shortcut list instead of a learning keyboard: quicker to use, but you type a bit more.

### rate control
**Meaning:** Encoder logic that spends the available bitrate budget across frames to hit a target size or bandwidth.
**Usage:** "Bad rate control is why sports encodes pulse between blurry and sharp."
**Related:** CBR, VBR, bitrate budget
**Plain:** Encoder logic that decides how much data each frame may use, so the whole video meets a target file size or fits a network's speed.
**Simple:** With a set allowance, you spend more on busy action scenes and less on quiet ones, staying within budget.

### CBR (constant bitrate)
**Meaning:** Encoding that holds bitrate nearly steady over time, suiting broadcast pipes and strict channel limits.
**Usage:** "The satellite transponder needs CBR, so peaks are clipped by the buffer."
**Related:** VBR, rate control, VBV buffer
**Plain:** Encoding that keeps the amount of data per second almost the same throughout, fitting channels with strict fixed limits such as broadcast links.
**Simple:** A garden hose always pours the same amount of water per second, whether the plants need it or not.

### VBR (variable bitrate)
**Meaning:** Encoding that lets bitrate float with scene complexity, giving better average quality for a target size.
**Usage:** "VBR two-pass is the right call for file-based VOD delivery."
**Related:** CBR, CRF, two-pass encoding
**Plain:** Encoding that lets the amount of data per second rise and fall with how busy each scene is, giving better overall quality for the same file size.
**Simple:** A video spends lots of data on an explosion and very little on a quiet, still sunset.

### capped VBR (constrained VBR)
**Meaning:** Variable bitrate with a maximum ceiling, combining quality efficiency with a peak bandwidth guarantee.
**Usage:** "Set capped VBR for live: efficient normally, never over the channel cap."
**Related:** VBR, CBR, peak bitrate
**Plain:** Variable bitrate encoding with a set maximum. Data per second still rises and falls with the scene, but never goes above the ceiling.
**Simple:** A water tap flows more for big jobs and less for small ones, but a valve stops it ever gushing past a limit.

### CRF (constant rate factor)
**Meaning:** In x264/x265-style encoders, a quality-based mode that aims for constant perceptual quality rather than constant bitrate.
**Usage:** "CRF 23 is our starting point; then we check the resulting bitrates."
**Related:** CQP, QP, VBR
**Plain:** A mode in encoders like x264 and x265 that aims to keep how good the video looks steady, letting the file size end up wherever that requires.
**Simple:** You ask for "good-looking" and let the file grow on busy scenes and shrink on calm ones.

### CQP (constant quantization parameter)
**Meaning:** Encoding with a fixed quantizer for every frame, giving uniform quality steps but unpredictable bitrate.
**Usage:** "CQP is simple for tests, but useless when you must hit a delivery bitrate."
**Related:** QP, CRF, rate control
**Plain:** Encoding where every frame uses the same fixed rounding setting. Quality steps stay even, but the file size per second is unpredictable.
**Simple:** A photo app saves every picture at one fixed quality setting, so detailed photos come out huge and plain ones tiny.

### bitrate (bit rate)
**Meaning:** The amount of coded data per second, usually expressed in bits per second or megabits per second.
**Usage:** "That ladder rung at 8 Mbps is really for wired 4K viewers."
**Related:** bandwidth, throughput, ladder
**Plain:** How much encoded data a video or audio stream uses each second, usually counted in bits or megabits per second.
**Simple:** A sharp movie on your TV uses more data each second than the same movie on a small phone.

### target bitrate
**Meaning:** The average bitrate an encode is instructed to meet over a whole title or segment run.
**Usage:** "Two-pass encoding actually hits the target bitrate closely."
**Related:** rate control, VBR
**Plain:** The average amount of data per second an encoder is told to aim for across a whole video or a run of its pieces.
**Simple:** You plan to spend about five coins a day on snacks over a month, some days more, some less.

### peak bitrate
**Meaning:** The highest short-term bitrate an encoder may emit, constrained by buffer and network limits.
**Usage:** "Watch peak bitrate, not just average, when sizing a live channel."
**Related:** VBV buffer, muxrate
**Plain:** The highest amount of data per second an encoder may send over a short stretch, limited by the player's waiting area and the network's capacity.
**Simple:** A delivery van may carry extra on a busy day, but never more than its cargo space fits.

### VBV buffer (video buffering verifier)
**Meaning:** A hypothetical decoder buffer whose occupancy limits how bursty an encoded stream may be.
**Usage:** "If VBV underflows, the decoder starves and frames drop."
**Related:** HRD, buffer model, peak bitrate
**Plain:** An imaginary waiting area in a player that the encoder checks against. How full it would get limits how much data the stream may send in sudden bursts.
**Simple:** A sink drains at a steady speed; pour in too fast and it overflows, too slow and it runs dry.

### HRD (hypothetical reference decoder)
**Meaning:** The formal buffer model in codec standards defining legal bitstream timing and buffering.
**Usage:** "Broadcast compliance checks are basically HRD simulations."
**Related:** VBV buffer, compliance
**Plain:** A model player defined in video format standards. A video stream counts as valid only if its timing and data arrival would work with this model's waiting area.
**Simple:** A practice track checks that a train's schedule never makes it arrive too early or too late at each station.

### psychovisual optimization
**Meaning:** Encoder tweaks that preserve detail the eye notices and sacrifice detail it does not, at equal bitrate.
**Usage:** "Psychovisual tuning buys perceived quality without spending an extra megabit."
**Related:** perceptual quality, rate control
**Plain:** Encoder adjustments that keep the details people notice and drop the ones they don't, using the same amount of data per second.
**Simple:** A video keeps the sparkle in a person's eyes sharp while quietly blurring the boring wall behind them.

### denoising (pre-filter)
**Meaning:** Removing sensor noise before encoding so the encoder wastes no bits on random detail.
**Usage:** "A light denoise before encoding cleaned up the low-light footage a lot."
**Related:** film grain, preprocessing, encoder tuning
**Plain:** Cleaning random speckles from camera footage before encoding, so the encoder doesn't waste data storing meaningless detail.
**Simple:** A dark party video loses its grainy fuzz before saving, and the file comes out smaller and cleaner.

### deblocking filter
**Meaning:** An in-loop filter in modern codecs that smooths block boundaries introduced by quantization.
**Usage:** "The deblocking filter is invisible until you turn it off and see squares."
**Related:** SAO, loop filter
**Plain:** A smoothing step built into modern video formats that softens the visible edges between blocks left behind by rounding.
**Simple:** Blurry squares on a video call get their edges smoothed, so a face looks less like a tiled floor.

### SAO (sample adaptive offset)
**Meaning:** An HEVC in-loop step that offsets samples by category to correct systematic prediction errors.
**Usage:** "SAO is a small HEVC tool with a measurable quality payoff."
**Related:** deblocking filter, loop filter
**Plain:** A step inside HEVC that sorts pixels into groups and nudges each group's values up or down to fix errors the prediction keeps making.
**Simple:** Every pixel in a sky came out a bit too dark, so the player brightens that group just slightly.

### film grain synthesis
**Meaning:** An AV1 tool that removes grain before encoding and regenerates statistically similar grain at decode.
**Usage:** "Film grain synthesis is why AV1 handles old movies so much better."
**Related:** AV1, denoising
**Plain:** An AV1 feature that removes film grain before encoding, then the player adds back new grain that looks similar instead of storing the original speckles.
**Simple:** An old movie's grainy look gets wiped off to save space, and your TV sprinkles fresh, similar grain back on.

### intra refresh
**Meaning:** Gradually refreshing a column of blocks with intra coding over successive frames instead of periodic keyframes.
**Usage:** "Intra refresh gives smooth error recovery without keyframe bitrate spikes."
**Related:** I-frame, recovery point SEI
**Plain:** Instead of sending a full picture every so often, the encoder refreshes one column of blocks at a time, frame by frame, until the whole picture is renewed.
**Simple:** A painter repaints a fence one plank per day, instead of the whole fence at once every month.

### reference frame
**Meaning:** A previously decoded picture stored in the decoded picture buffer and used for prediction.
**Usage:** "Long-term reference frames help on static surveillance shots."
**Related:** decoded picture buffer, B-frame
**Plain:** An already decoded picture kept in the player's memory so later frames can be built from it.
**Simple:** The player remembers the empty stage, so the next frame only needs to add the singer walking on.

### decoded picture buffer (DPB)
**Meaning:** Decoder memory holding reference pictures available for inter prediction.
**Usage:** "DPB size is a level constraint that limits how many references an encoder can use."
**Related:** reference frame, level
**Plain:** Memory in a video player that holds the already decoded pictures that later frames can copy from.
**Simple:** A small shelf holds the last few photos, so new pictures can borrow pieces from them.

### slice
**Meaning:** A independently decodable portion of a picture, useful for parallelism and error resilience.
**Usage:** "Sliced encoding lets each core handle a band of the frame."
**Related:** tile, wavefront parallel processing
**Plain:** A part of a picture that can be decoded on its own. This lets several processors work at once and keeps damage from spreading if data is lost.
**Simple:** A pizza cut into strips: if one strip falls on the floor, the others are still fine to eat.

### tile
**Meaning:** A rectangular region of a picture coded independently, enabling parallel encoding and region-based streaming.
**Usage:** "Tiles let us parallelise 4K encodes across cores cleanly."
**Related:** slice, wavefront parallel processing
**Plain:** A rectangular region of a picture encoded independently, so several processors can work in parallel and a viewer can fetch only certain regions.
**Simple:** A big poster gets split into squares, and four friends each color their own square at the same time.

### wavefront parallel processing (WPP)
**Meaning:** HEVC parallelism where block rows are coded with a slight lag so cores work concurrently.
**Usage:** "WPP gives us multicore speed without the bitrate hit of tiles."
**Related:** tile, slice
**Plain:** In HEVC, rows of blocks are encoded with each row starting slightly behind the one above, so several processor cores can work at the same time.
**Simple:** Four people paint stripes on a wall, each starting just after the person above gets a little ahead.

### entropy slice / dependent slice
**Meaning:** Slice variants that share prediction context with neighbours while remaining partly independent for parallelism.
**Usage:** "Dependent slices keep most of the compression and still parallelise well."
**Related:** slice, CABAC
**Plain:** Kinds of slices that share some context with neighbouring slices for better compression, while staying separate enough for several processors to work on them at once.
**Simple:** Classmates write separate paragraphs of a story but glance at each other's notes so it flows together.

### screen content coding
**Meaning:** Codec tools optimised for text, graphics and sharp edges rather than natural camera video.
**Usage:** "Screen content tools matter for remote desktop and coding screencasts."
**Related:** AV1, palette mode
**Plain:** Video format features designed for text, graphics and sharp edges, such as screen recordings, rather than footage from a camera.
**Simple:** A recording of someone typing in an app keeps the letters crisp instead of turning them blurry.

### palette mode
**Meaning:** A coding mode for screen content that codes colours by index into a small palette.
**Usage:** "Palette mode crushes slide decks and UI captures beautifully."
**Related:** screen content coding, intra block copy
**Plain:** A way to encode screen recordings where each pixel stores a number pointing to a color in a small list, instead of the full color.
**Simple:** A paint-by-numbers kit: each spot says "3" for blue rather than describing the exact shade.

### intra block copy (intra BC)
**Meaning:** Prediction from elsewhere in the same picture, powerful for repeated UI elements and text.
**Usage:** "Intra BC is why AV1 and HEVC screen content look so clean."
**Related:** palette mode, screen content coding
**Plain:** Building a block by copying another part of the same picture, which works well for repeated text and on-screen buttons.
**Simple:** A screen shows ten identical icons; the video stores one and says "copy it here" nine times.

### AAC (Advanced Audio Coding)
**Meaning:** The dominant lossy audio codec for streaming, succeeding MP3 with better quality at low bitrates and multi-channel support.
**Usage:** "AAC at 128 kbps stereo is our default non-dialogue profile."
**Related:** Opus, MP3, audio ladder
**Plain:** The most common audio format for streaming that drops some sound detail to save space. It followed MP3, sounds better at small sizes and supports surround sound.
**Simple:** A music app plays a song that sounds clear on your earbuds while using little of your phone data.

### Opus
**Meaning:** A low-latency, royalty-free audio codec excelling at speech in WebRTC and variable networks.
**Usage:** "Opus adapts from music down to intelligible speech as the network drops."
**Related:** AAC, WebRTC audio, FEC
**Plain:** A free-to-use audio format with very little delay. It is especially good for voices in live calls and adjusts as network speed changes.
**Simple:** On a video call with weak signal, music fades, but your friend's voice still comes through clearly.

### MP3 (MPEG-1 Audio Layer III)
**Meaning:** The original mainstream lossy audio codec, largely superseded by AAC and Opus for streaming.
**Usage:** "MP3 only shows up now for legacy podcast compatibility."
**Related:** AAC, Opus
**Plain:** The first audio format that dropped sound detail to save space and became widely used. Streaming services now mostly use AAC and Opus instead.
**Simple:** An old music player full of songs from years ago still plays them, while new apps use newer formats.

### FLAC (Free Lossless Audio Codec)
**Meaning:** A lossless audio codec compressing CD-quality audio roughly in half without any quality loss.
**Usage:** "Ship FLAC in the master package; derive AAC and Opus from it."
**Related:** lossless compression, ALAC
**Plain:** An audio format that shrinks music without losing any sound detail, often to about half the size of the original CD audio.
**Simple:** Zipping a song shrinks it, and unzipping it gives back exactly the same sound, nothing missing.

### audio bitrate
**Meaning:** The coded size of an audio track per second, typically tens to hundreds of kilobits for stereo streaming.
**Usage:** "At low video rungs, audio bitrate is half the total budget."
**Related:** bitrate, audio ladder
**Plain:** How much data an audio track uses each second. For stereo streaming this is usually tens to hundreds of kilobits.
**Simple:** A podcast set to a lower quality downloads faster, but voices sound a bit thinner.

### channel-based audio
**Meaning:** Audio identified by fixed speaker channels such as 5.1 surround, as opposed to object-based spatial formats.
**Usage:** "Our 5.1 AAC rung is channel-based audio in a standard layout."
**Related:** object-based audio, Dolby Atmos, 5.1 surround
**Plain:** Audio split into fixed speaker channels, such as 5.1 surround, where each track goes to a set speaker, unlike formats that place sounds freely in space.
**Simple:** In a living room, the left speaker always plays the left track and the center speaker plays the voices.

### sampling rate
**Meaning:** How many times per second audio is sampled, commonly 48 kHz for video production.
**Usage:** "Keep everything at 48 kHz unless a deliverable spec says otherwise."
**Related:** sample depth, resampling
**Plain:** How many times per second a sound's level is measured and recorded. 48 kHz (48,000 times a second) is common for video.
**Simple:** A movie's sound gets measured many thousands of times every second, like snapshots of a wiggling string.

### bit depth (audio)
**Meaning:** The resolution of each audio sample, with 16-bit standard for distribution and 24-bit for production.
**Usage:** "Record at 24-bit so you have headroom to master later."
**Related:** sampling rate, dynamic range
**Plain:** How precisely each audio measurement is stored. 16-bit is standard for listening copies, while 24-bit is used during recording and editing.
**Simple:** A ruler with tiny millimeter marks catches soft whispers that a ruler with only big marks would miss.

### perceptual quality
**Meaning:** How good media looks or sounds to viewers, as opposed to raw signal fidelity numbers.
**Usage:** "Optimise for perceptual quality, then verify with viewers, not just PSNR."
**Related:** psychovisual optimization, VMAF
**Plain:** How good video or audio looks or sounds to real people, rather than how closely the numbers match the original.
**Simple:** Two clips score the same on a math test, yet viewers clearly say one looks better.

### PSNR (peak signal-to-noise ratio)
**Meaning:** A simple mathematical fidelity metric comparing encoded output to a reference, useful but weakly aligned with perception.
**Usage:** "PSNR said they were equal; viewers strongly preferred the other encode."
**Related:** VMAF, SSIM, perceptual quality
**Plain:** A simple math score comparing an encoded video to the original, pixel by pixel. It is useful but often disagrees with what viewers actually notice.
**Simple:** A score says two photos are equally close to the original, but your eyes spot ugly blotches in one.

### SSIM (structural similarity index)
**Meaning:** A perceptual-adjacent metric comparing luminance, contrast and structure rather than raw pixel error.
**Usage:** "SSIM is a better quick check than PSNR, but still not a viewer."
**Related:** PSNR, VMAF
**Plain:** A score that compares brightness, contrast and the shapes in an image against the original, rather than raw pixel differences, so it tracks human eyes more closely.
**Simple:** A score notices that a face's outline got smudged, even though most of the dots are nearly correct.

### VMAF (video multimethod assessment fusion)
**Meaning:** A machine-learned quality metric trained on human ratings, widely used to compare encodes and build ladders.
**Usage:** "We set the ladder rungs where VMAF gains flatten out."
**Related:** PSNR, SSIM, quality metric
**Plain:** A video quality score made by a computer program that learned from human ratings. It is widely used to compare encodes and pick quality steps.
**Simple:** A program watches two versions of a cartoon and predicts which one people would rate higher.

### encoder preset (speed preset)
**Meaning:** A bundled trade-off between encoding speed and compression efficiency, from ultrafast to veryslow.
**Usage:** "Drop the preset one notch and measure whether the bitrate saving is worth the time."
**Related:** software encoding, hardware encoding, compute cost
**Plain:** A named bundle of encoder settings trading speed against how small the file gets, ranging from "ultrafast" to "veryslow". Slower presets squeeze files smaller.
**Simple:** Pick "fast" and the video saves in minutes; pick "slow" and it takes hours but the file is smaller.

### tune (encoder tuning)
**Meaning:** Preset adjustments targeting a content type such as film, animation, or fast-action sports.
**Usage:** "The animation tune fixes those flat-colour banding problems."
**Related:** psychovisual optimization, preset
**Plain:** Extra adjustments on top of a preset, aimed at a kind of content such as film, animation or fast sports.
**Simple:** Choosing the "cartoon" setting keeps big flat colors smooth instead of streaky.

### chroma subsampling
**Meaning:** Storing colour at lower resolution than luma because vision is less sensitive to colour detail. Common formats are 4:4:4 (full colour), 4:2:2 and 4:2:0.
**Usage:** "4:2:0 subsampling is why red text on black looks fuzzy."
**Related:** 4:2:0, chroma, colour resolution
**Plain:** Storing color at lower detail than brightness, because eyes notice color detail less. Common formats are 4:4:4 (full color), 4:2:2 and 4:2:0.
**Simple:** A coloring book keeps sharp black outlines, but the colors are filled in with a fat marker.

### 4:2:0 (chroma subsampling format)
**Meaning:** The dominant format where chroma is sampled at half width and half height of luma.
**Usage:** "Almost every streaming device expects 4:2:0 video."
**Related:** 4:2:2, 4:4:4, chroma subsampling
**Plain:** The most common color format, where color is stored at half the width and half the height of the brightness detail.
**Simple:** Four neighbouring dots each keep their own brightness, but all four share one color.

### 10-bit video
**Meaning:** Video with 1024 levels per channel instead of 256, reducing banding in gradients and HDR.
**Usage:** "Encode HDR in 10-bit or the sky will band visibly."
**Related:** bit depth, HDR, banding
**Plain:** Video that allows 1024 shades per color channel instead of 256. The finer steps reduce visible stripes in smooth color fades and high-brightness video.
**Simple:** A sunset sky fades smoothly from orange to purple instead of showing visible stripes of color.

### banding
**Meaning:** Visible contour steps in smooth gradients caused by too few code values or aggressive quantization.
**Usage:** "That dark sky scene banded badly at the lower ladder rungs."
**Related:** quantization, dithering, 10-bit video
**Plain:** Visible stripe-like steps in what should be a smooth color fade, caused by too few available shades or by heavy rounding during compression.
**Simple:** A dark night sky in a show looks like stacked rings of slightly different blues.

### dithering
**Meaning:** Adding tiny noise before quantization to break up banding steps into an unnoticeable texture.
**Usage:** "Proper dithering hides banding better than extra bitrate."
**Related:** banding, quantization
**Plain:** Adding tiny random noise before rounding colors, so the stripe-like steps break up into a fine texture people don't notice.
**Simple:** A newspaper photo uses scattered tiny dots, and from a distance the sky looks smoothly shaded.

### artifact (compression artifact)
**Meaning:** A visible or audible error introduced by lossy compression, such as blocking, ringing or mosquito noise.
**Usage:** "Confetti scenes expose mosquito artifacts around every edge."
**Related:** blocking, ringing, quantization
**Plain:** A visible or audible flaw created by compression that throws away detail, such as blocky squares, ripples near edges, or buzzing speckles.
**Simple:** A streamed concert shows ugly squares over the crowd and fuzz around the fireworks.

### blocking artifact
**Meaning:** Square block boundaries visible when quantization is too coarse for a smooth area.
**Usage:** "Blocking around the presenter's face means that rung is too low."
**Related:** artifact, quantization, deblocking filter
**Plain:** Square edges that show up in the picture when rounding is too rough for a smooth area.
**Simple:** A blue sky in a low-quality video turns into a patchwork of visible squares.

### ringing artifact
**Meaning:** False ripples near sharp edges caused by transform coefficient truncation.
**Usage:** "Credits and subtitles are where ringing shows up first."
**Related:** artifact, transform coding
**Plain:** Faint false ripples next to sharp edges, caused by dropping some of the numbers that describe fine detail.
**Simple:** White subtitle letters have faint ghost outlines rippling around them.

### mosquito noise
**Meaning:** Unstable noise around moving edges where the encoder cannot decide details frame to frame.
**Usage:** "Water and confetti are mosquito-noise machines at low bitrates."
**Related:** artifact, psychovisual optimization
**Plain:** Flickering, buzzing speckles around moving edges, where the encoder keeps changing its mind about the detail from frame to frame.
**Simple:** In a low-quality video, splashing water has tiny dots swarming and flickering around every wave.

### mezzanine codec
**Meaning:** A high-quality intra-only intermediate codec used for editing and transcoding generations.
**Usage:** "Deliver a mezzanine file so future encodes do not cascade generational loss."
**Related:** lossless compression, intermediate codec, ProRes
**Plain:** A high-quality format where every frame stands alone, used as a middle copy for editing and for making other versions without piling up quality loss.
**Simple:** A studio keeps one clean master copy and makes every phone and TV version from it, never from copies of copies.

### ProRes (Apple ProRes)
**Meaning:** Apple's variable intra-frame mezzanine codec family used throughout professional production.
**Usage:** "ProRes 422 HQ is our standard mezzanine for archive."
**Related:** mezzanine codec, DNxHR, intra-only codec
**Plain:** Apple's family of high-quality formats, each storing every frame on its own, used widely in professional video editing as a middle copy.
**Simple:** A film editor cuts scenes from big, crisp files before making the small version people stream.

### DNxHR
**Meaning:** Avid's mezzanine codec family for production and archive workflows.
**Usage:** "DNxHR SQ balances size and quality nicely for editorial."
**Related:** ProRes, mezzanine codec
**Plain:** Avid's family of high-quality video formats used as middle copies for editing and for storing footage long term.
**Simple:** A TV studio stores its show in large, clean files so editors can work on it years later.

### intra-only codec
**Meaning:** A codec where every frame is coded independently, trading size for editability and resilience.
**Usage:** "Intra-only intermediates make frame-accurate cutting trivial."
**Related:** ProRes, DNxHR, mezzanine codec
**Plain:** A video format where every frame is stored on its own. Files are bigger, but editing at any frame is easy and damage stays in one frame.
**Simple:** Like a stack of separate photos instead of a flipbook: you can pull out any single photo cleanly.

### codec licensing
**Meaning:** Patent royalties and licence terms that can apply to codecs such as HEVC, influencing format choices.
**Usage:** "Licensing cost is part of why AV1 keeps winning green-field projects."
**Related:** royalty-free codec, patent pool
**Plain:** Patent fees and license rules that can apply to some video formats, such as HEVC, and that affect which format a company chooses.
**Simple:** A toy maker picks a free design over one that charges a small fee for every toy sold.

### royalty-free codec
**Meaning:** A codec available without per-unit patent royalties, typically governed by an open alliance.
**Usage:** "VP9 and AV1 became defaults partly because they are royalty-free."
**Related:** AV1, VP9, codec licensing
**Plain:** A video or audio format that can be used without paying a fee for each device or copy, usually managed by an open group of companies.
**Simple:** A free board game rulebook anyone can print and use without paying the inventor per copy.

### patent pool
**Meaning:** A shared licensing arrangement where one entity licenses a bundle of codec patents.
**Usage:** "HEVC's fragmented patent pools complicate budgeting."
**Related:** codec licensing, royalty-free codec
**Plain:** An arrangement where one organization collects many patents for a format and licenses them together as one bundle.
**Simple:** Instead of asking ten bakers for their recipes one by one, you buy all ten from one shop.

### decoder capability
**Meaning:** The profiles, levels and features a device can decode in hardware or software.
**Usage:** "Never ship a profile the decoder capability data says is rare."
**Related:** profile, level, device compatibility
**Plain:** The list of video formats, profiles, levels and features a device can play, either with special chips or with general software.
**Simple:** An old tablet plays regular videos fine but shows an error for a newer, fancier format.

### hardware decoder
**Meaning:** Dedicated silicon in a device that decodes video efficiently without draining battery or CPU.
**Usage:** "If it is not hardware-decoded, the phone gets hot and throttles."
**Related:** hardware encoding, software decoding
**Plain:** A special chip inside a device that plays video efficiently, without heavily using the main processor or the battery.
**Simple:** A phone plays a movie for hours staying cool, because a tiny chip handles the video work.

### SAR (storage aspect ratio) / display aspect ratio
**Meaning:** The pixel grid's stored shape versus the shape it must be displayed at, via pixel aspect ratio.
**Usage:** "Confusing SAR and DAR is how everything ends up stretched."
**Related:** pixel aspect ratio, anamorphic video
**Plain:** The shape of the stored grid of pixels compared with the shape the picture should be shown at. The pixel shape setting converts one into the other.
**Simple:** A video stored squished shows people as tall and skinny until the player stretches it back out.

### pixel aspect ratio (PAR)
**Meaning:** The width-to-height ratio of a single pixel, non-square in legacy broadcast formats.
**Usage:** "Apply PAR on playout or the anamorphic master looks wrong."
**Related:** SAR, display aspect ratio
**Plain:** The width compared with the height of one single pixel. Older TV formats used pixels that were not square.
**Simple:** A circle looks like an egg until the player knows each dot is a little wider than it is tall.

### macroblock tree (MB-tree)
**Meaning:** Encoder analysis propagating future-frame complexity backwards to allocate bits smarter.
**Usage:** "MB-tree is why x264 handles scene changes gracefully at low bitrate."
**Related:** rate control, lookahead
**Plain:** Encoder analysis that checks how much later frames will copy from each block, then gives more data to blocks that get reused a lot.
**Simple:** A video spends extra care on a still background that the next hundred frames will keep copying.

### lookahead
**Meaning:** Encoder analysis of future frames before committing bits, improving rate-control and scene decisions.
**Usage:** "More lookahead means better quality and a slower encode."
**Related:** MB-tree, two-pass encoding
**Plain:** The encoder examines upcoming frames before deciding how much data to spend now, leading to better choices about budget and scene changes.
**Simple:** A shopper checks the whole list before buying, saving money for the expensive item near the end.

### open GOP
**Meaning:** A GOP whose leading B-frames reference the previous GOP, improving compression but complicating splicing.
**Usage:** "Open GOPs save bits but break naive segment splicing."
**Related:** GOP, closed GOP, splicing
**Plain:** A group of frames whose first predicted frames also borrow from the previous group. This saves data but makes cutting and joining video pieces harder.
**Simple:** A chapter that starts with "as she said earlier" makes no sense if you rip it out of the book.

### closed GOP
**Meaning:** A GOP where no frame references outside it, making each segment independently decodable.
**Usage:** "Use closed GOPs at every segment boundary for clean switching."
**Related:** open GOP, GOP, segment
**Plain:** A group of frames where no frame depends on anything outside the group, so each piece of video can be decoded on its own.
**Simple:** Each chapter of a book stands alone, so you can start reading at any chapter without confusion.

### hierarchical B-frames
**Meaning:** B-frames arranged in quality layers so lower layers serve as references for higher ones.
**Usage:** "Hierarchical B-frames give better compression for the same reference count."
**Related:** B-frame, temporal scalability
**Plain:** B-frames arranged in layers, where frames in lower layers serve as starting points for frames in higher layers, improving compression.
**Simple:** In a flipbook, you draw every fourth page first, then use those to fill in the pages between.

### temporal scalability
**Meaning:** Structuring frames so dropping higher temporal layers still yields a coherent lower-frame-rate picture.
**Usage:** "Temporal scalability lets decoders shed frames gracefully under load."
**Related:** hierarchical B-frames, SVC
**Plain:** Arranging frames in layers so a player can drop the top layers and still show smooth video at a lower frame rate.
**Simple:** A busy phone skips every other frame of a game replay, and it still plays smoothly, just choppier.

### weighted prediction
**Meaning:** Predicting frames with brightness offsets or scaling, helping fades and lighting changes.
**Usage:** "Weighted prediction tames that strobing concert lighting nicely."
**Related:** inter prediction, fade handling
**Plain:** Predicting a frame from another while also brightening, darkening or scaling it, which helps with fades and lighting changes.
**Simple:** As a movie fades to black, the next frame is just "the last one, a bit darker."

### adaptive quantization (AQ)
**Meaning:** Varying quantization strength within a frame so visually important areas get more bits.
**Usage:** "AQ rescues faces in dark scenes without raising overall bitrate much."
**Related:** quantization, psychovisual optimization
**Plain:** Changing how roughly different parts of the same frame are rounded, so areas people look at get more data.
**Simple:** In a dark scene, a face stays clear while the shadowy corner behind it is allowed to go blurry.

### trellis quantization
**Meaning:** Searching combinations of coefficient levels for the best rate-distortion trade-off.
**Usage:** "Trellis costs encode time but noticeably cleans up low-bitrate rungs."
**Related:** quantization, rate-distortion optimization
**Plain:** Trying many combinations of rounded values for a block and picking the one with the best balance of file size and quality.
**Simple:** Packing a suitcase, you try several arrangements and keep the one that fits the most with the fewest wrinkles.

### rate-distortion optimization (RDO)
**Meaning:** Choosing coding decisions that minimise distortion for a given bit cost, the core encoder optimisation.
**Usage:** "Better RDO is most of what separates a good encoder from a fast one."
**Related:** trellis quantization, encoder preset
**Plain:** Making each encoding decision by weighing how much data it costs against how much it damages the picture, and picking the best balance.
**Simple:** For each corner of a picture, the encoder asks: "Is this extra detail worth the space it takes?"

### error resilience
**Meaning:** Features letting a stream recover from packet loss without long-lasting corruption.
**Usage:** "Broadcast links demand error resilience tools turned on."
**Related:** intra refresh, slice, FEC
**Plain:** Features that let a video stream recover when some data is lost on the network, instead of staying damaged for a long time.
**Simple:** A video call freezes for a moment when signal drops, then clears up instead of staying garbled.

### SEI message (supplemental enhancement information)
**Meaning:** Metadata carried in the bitstream for display, mastering, or recovery signalling beyond core video data.
**Usage:** "The SEI carries the HDR mastering display metadata to the TV."
**Related:** mastering display metadata, bitstream metadata
**Plain:** Extra notes travel inside a video stream alongside the picture data. They tell the screen things like how bright the video was mastered, or help the player recover, without being part of the image itself.
**Simple:** A movie arrives at your TV with a tiny note tucked inside saying how bright it was made to look, so the TV adjusts.

### keyframe interval (GOP length, IDR interval)
**Meaning:** The distance, in frames or seconds, between keyframes in an encoded video. Shorter intervals improve seek accuracy, channel-change speed and segment alignment for streaming but cost bitrate; streaming often uses 2 seconds aligned to segment boundaries.
**Usage:** "Set the keyframe interval to two seconds so every HLS segment starts on an IDR frame."
**Related:** GOP (group of pictures), keyframe, GOP alignment (segment alignment), segment duration
**Plain:** How often a video stores a full picture instead of just the changes. More frequent full pictures make jumping around easier but the file bigger.
**Simple:** A flipbook with a complete drawing every tenth page and only small tweaks in between.

### PCM (pulse-code modulation, raw audio)
**Meaning:** Uncompressed digital audio made of amplitude samples taken at a fixed rate and bit depth, such as 48 kHz 16-bit. It is the format decoders output and encoders take in, and what WAV files usually contain.
**Usage:** "Decode to PCM first, then resample to 48 kHz before feeding the AAC encoder."
**Related:** sampling rate, bit depth (audio), AAC (Advanced Audio Coding), codec
**Plain:** PCM (pulse-code modulation) is plain, uncompressed digital sound: a long list of measurements of the sound wave taken many thousands of times a second.
**Simple:** Like measuring the sea level every second and writing every number down, nothing summarised.

### YUV (YCbCr, luma and chroma)
**Meaning:** A colour representation that separates brightness (luma, Y) from two colour-difference channels (chroma, Cb and Cr). Because eyes are less sensitive to colour detail, chroma can be subsampled, which is why nearly all video codecs work in YUV.
**Usage:** "The frames come out of the decoder as YUV 4:2:0; convert to RGB only for display."
**Related:** chroma subsampling, 4:2:0 (chroma subsampling format), pixel format (pix_fmt), codec
**Plain:** A way of storing colour that keeps brightness separate from colour. Video uses it because people notice brightness detail much more than colour detail.
**Simple:** A black-and-white photo with a soft colour wash on top still looks right to us.

### bits per pixel (bitrate vs resolution vs frame rate)
**Meaning:** A rule-of-thumb metric that divides bitrate by pixels per second (width × height × frame rate) to judge whether a bitrate is enough for a resolution and frame rate. Too few bits per pixel causes visible compression artifacts.
**Usage:** "At 3 Mbps, 1080p60 gives too few bits per pixel; drop to 720p and it'll look cleaner."
**Related:** bitrate ladder, resolution, frame rate
**Plain:** A quick way to check whether a video's data budget is big enough for its size and smoothness. Spreading too little data over too many pixels looks blocky.
**Simple:** Like spreading the same amount of butter over more slices of bread: at some point each slice gets too thin.

### Dolby Atmos (object-based audio delivery)
**Meaning:** An immersive audio format that adds height and positioned sound objects to channel beds, rendered to the listener's speakers or headphones. Streaming services deliver it mainly in Dolby Digital Plus with Joint Object Coding, and discs in TrueHD.
**Usage:** "Atmos only plays when the device signals E-AC-3 JOC support; otherwise we serve the 5.1 rendition."
**Related:** Dolby Atmos for games (height channels), Dolby Digital (AC-3) and Dolby Digital Plus (E-AC-3), surround / immersive mixing (5.1, Atmos concepts generically)
**Plain:** A surround sound format where sounds can be placed anywhere, including above you, and adjusted to whatever speakers you have.
**Simple:** Like rain in a film that seems to fall from the ceiling, not just from speakers left and right.

### Dolby Digital (AC-3) and Dolby Digital Plus (E-AC-3)
**Meaning:** Surround audio codecs widely used in broadcast, discs and streaming: AC-3 supports up to 5.1 channels, while E-AC-3 is more efficient, supports more channels and can carry Dolby Atmos metadata.
**Usage:** "Add an E-AC-3 5.1 rendition to the HLS ladder for living-room devices and keep AAC stereo for phones."
**Related:** AAC (Advanced Audio Coding), Dolby Atmos (object-based audio delivery), downmixing (surround fold-down to stereo)
**Plain:** Common formats for squeezing surround sound into a small file or stream for TV, discs and streaming apps.
**Simple:** Like vacuum-packing a set of six speakers' worth of sound so it fits through a small pipe.

### downmixing (surround fold-down to stereo)
**Meaning:** Combining multi-channel audio such as 5.1 into fewer channels, usually stereo, using defined mixing coefficients so dialogue and effects stay balanced. Players or encoders do it when the device cannot play all channels.
**Usage:** "Dialogue is too quiet on phones because the downmix buries the centre channel."
**Related:** Dolby Digital (AC-3) and Dolby Digital Plus (E-AC-3), audio channels, loudness normalization
**Plain:** Turning surround sound with many speakers into two-speaker sound, so it still sounds right on headphones or a TV.
**Simple:** Like summarising a six-person conversation for someone who can only listen with two ears, keeping every voice audible.

### IDR frame (instantaneous decoder refresh)
**Meaning:** A special keyframe in H.264 and HEVC that clears the decoder's reference list, so no later frame refers to anything before it. Streaming segments usually start with one so players can join or seek cleanly there.
**Usage:** "Segments must begin with an IDR, or players joining mid-stream show green garbage until the next one."
**Related:** keyframe interval (GOP length, IDR interval), closed GOP, GOP (group of pictures)
**Plain:** A full picture in a video stream that lets a player start fresh from that point, without needing anything that came before.
**Simple:** Like a chapter that recaps the whole story so far, so you can start reading right there.

### long GOP vs all-intra
**Meaning:** Two video coding approaches: long GOP codecs predict most frames from neighbouring ones for high compression, while all-intra codecs compress every frame on its own, using more bits but making editing and frame-accurate cuts easy.
**Usage:** "Shoot in all-intra for the edit, then deliver in long GOP for streaming."
**Related:** GOP (group of pictures), intra-only codec, IDR frame (instantaneous decoder refresh), mezzanine file
**Plain:** Two ways of compressing video: store mostly changes between frames to save space, or store every frame fully so editing is easy.
**Simple:** Like writing a diary that says 'same as yesterday, except...' versus writing each day out in full.

### NAL unit (network abstraction layer unit)
**Meaning:** The basic packet of an H.264, HEVC or VVC bitstream, consisting of a short header that gives its type, followed by a payload such as a coded slice or parameter set. Packaging and streaming tools operate on NAL units.
**Usage:** "The depacketizer drops NAL units with the wrong type, so the SPS never reaches the decoder."
**Related:** SPS / PPS / VPS (parameter sets), Annex B vs AVCC (length-prefixed) bitstream format, OBU (open bitstream unit, AV1)
**Plain:** The small labelled chunks that a compressed video stream is cut into. Each label says what the chunk holds, like picture data or settings.
**Simple:** Like parcels in a delivery van, each with a label saying whether it holds furniture, screws or instructions.

### hardware video decode APIs (NVDEC, VA-API, MediaCodec)
**Meaning:** Platform interfaces that let software hand compressed video to dedicated GPU or system-on-chip decoder hardware: NVDEC on NVIDIA GPUs, VA-API mainly on Linux, and MediaCodec on Android. They cut CPU use and power for playback and transcoding.
**Usage:** "Decode with VA-API and keep the frames on the GPU, or the CPU copy eats the whole budget."
**Related:** hardware acceleration, planar and semi-planar pixel formats (NV12, I420, P010), codec
**Plain:** Ways for programs to let the graphics chip do the heavy work of unpacking video, so the main processor stays free and battery lasts.
**Simple:** Like sending your laundry to a dedicated machine instead of washing it by hand in the sink.

### SPS / PPS / VPS (parameter sets)
**Meaning:** Header structures in H.264 and HEVC bitstreams that carry decoder configuration such as profile, resolution and coding tools: the sequence, picture and (in HEVC) video parameter sets. A decoder needs them before it can decode any frame.
**Usage:** "Repeat the SPS and PPS before every IDR so late joiners can start decoding."
**Related:** NAL unit (network abstraction layer unit), IDR frame (instantaneous decoder refresh), codec
**Plain:** Settings packed into a video stream that tell the player how the video was made, like its size. Without them the player can't show any picture.
**Simple:** Like the instructions page in a flat-pack box: without it, the parts make no sense.

### zero-latency encoding (low-latency tuning, no B-frames)
**Meaning:** Encoder settings that remove lookahead, frame reordering and B-frames, and limit buffering so each frame is output as soon as it is encoded. It trades some compression efficiency for minimal delay in calls, game streaming and remote desktop.
**Usage:** "Use the zero-latency tune with no B-frames; reordering alone adds two frames of delay."
**Related:** B-frame, lookahead (encoder), glass-to-glass latency
**Plain:** Encoder settings that send each video frame out immediately instead of waiting to compress better, so live video has almost no delay.
**Simple:** Like a translator speaking each sentence right away instead of waiting for the whole paragraph to polish it.

### Annex B vs AVCC (length-prefixed) bitstream format
**Meaning:** Two ways to frame H.264 and HEVC NAL units: Annex B separates them with start codes and puts parameter sets in-band, used in transport streams; AVCC prefixes each with its length and stores parameter sets in the container header, used in MP4.
**Usage:** "The decoder expects Annex B, so convert the MP4 samples by swapping length prefixes for start codes."
**Related:** NAL unit (network abstraction layer unit), SPS / PPS / VPS (parameter sets), MPEG-TS (transport stream)
**Plain:** Two ways of marking where each chunk of compressed video begins: a special marker pattern, or a number saying how long the chunk is.
**Simple:** Like separating songs on a tape with a beep, versus writing each song's length on the label.

### LCEVC (Low Complexity Enhancement Video Coding, MPEG-5 Part 2)
**Meaning:** An MPEG standard that adds a lightweight enhancement layer on top of a lower-resolution base stream from any codec, such as H.264 or HEVC, improving quality or saving bitrate with little extra decoding cost.
**Usage:** "Encode the base layer in H.264 at 540p and let LCEVC lift it to 1080p on capable players."
**Related:** scalable video coding (SVC), codec, Dolby Vision FEL/BL (full enhancement layer / base layer)
**Plain:** A video add-on that sends a smaller basic picture plus a light layer of extra detail, so viewers get sharper video using less data.
**Simple:** Like sending a small photo plus a page of touch-up notes that a printer uses to make a sharp poster.

### MV-HEVC (Multiview HEVC, spatial video)
**Meaning:** An extension of HEVC that encodes two or more views, such as left and right eye images, in one stream, predicting one view from the other to save bits. It is used for stereoscopic 3D and spatial video recordings.
**Usage:** "The headset expects MV-HEVC, so side-by-side stereo files need re-encoding first."
**Related:** HEVC (H.265), stereoscopic 3D, NAL unit (network abstraction layer unit)
**Plain:** A video format that stores two slightly different pictures, one for each eye, efficiently in a single file, for 3D viewing.
**Simple:** Like a stereo photo viewer card, but stored cleverly so the two nearly identical pictures take little extra space.

### OBU (Open Bitstream Unit, AV1)
**Meaning:** The basic packet of an AV1 bitstream, with a header giving its type, such as sequence header, frame header, tile group or metadata, followed by its payload. It plays the role NAL units play in H.264 and HEVC.
**Usage:** "The packager has to keep the sequence header OBU in the av1C box, or browsers won't decode it."
**Related:** AV1, NAL unit (network abstraction layer unit), codec
**Plain:** The small labelled chunks an AV1 video stream is made of. Each label says what kind of information the chunk carries.
**Simple:** Like labelled boxes on a moving truck: 'kitchen', 'bedroom', 'instructions', so the unpacker knows what each is.

### HE-AAC and xHE-AAC (High-Efficiency AAC)
**Meaning:** AAC profiles for low bitrates: HE-AAC adds spectral band replication (and v2 parametric stereo) to sound good at around 32 to 64 kbps, while xHE-AAC uses USAC coding with built-in loudness control and seamless bitrate switching down to very low rates.
**Usage:** "Use xHE-AAC on the radio app; it stays listenable at 16 kbps on bad mobile links."
**Related:** AAC (Advanced Audio Coding), loudness normalization, adaptive bitrate streaming (ABR)
**Plain:** Versions of a common audio format designed to keep music and speech sounding good even with very little data.
**Simple:** Like a skilled sketch artist who captures a face with just a few lines when paper is scarce.

### AV2 (AOMedia Video 2)
**Meaning:** The successor to AV1 from the Alliance for Open Media, with version 1.0 of the specification published in 2026. It targets better compression under a royalty-free policy, but adoption depends on fast encoders and new hardware decoders.
**Usage:** "Track AV2, but keep shipping AV1 and H.264 until devices can decode it in hardware."
**Related:** AV1, VVC, royalty-free codec, hardware decoder
**Plain:** A newer way to shrink video even further than before. Many devices still need time to support it.
**Simple:** A better way of folding clothes that your old suitcase does not have straps for yet.

### JPEG XS
**Meaning:** A lightweight, visually lossless codec with latency of a few video lines, designed for live production and professional video over IP. It uses far more bandwidth than delivery codecs in exchange for very low delay and complexity.
**Usage:** "Send the camera feeds as JPEG XS, H.264 would add too much delay for the switcher."
**Related:** mezzanine codec, SMPTE ST 2110, intra-only codec
**Plain:** It shrinks professional video only a little, but almost instantly and without visible loss.
**Simple:** Squeezing a sponge lightly as it passes, rather than stopping to wring it dry.

### BD-rate (Bjontegaard delta rate)
**Meaning:** The average bitrate difference between two encoders at equal measured quality, calculated from their rate-distortion curves. A negative value means the tested encoder needs less bitrate; the result depends on the content and quality metric.
**Usage:** "The new preset gives a BD-rate of minus 6 percent on VMAF, but encodes twice as slowly."
**Related:** rate-distortion optimization, VMAF, PSNR, convex hull
**Plain:** A number showing how much less data one video encoder needs for the same picture quality.
**Simple:** Comparing two cars by the fuel each needs for the same trips at the same speeds.

### IAMF (Immersive Audio Model and Formats, Eclipsa Audio)
**Meaning:** An open, royalty-free specification from the Alliance for Open Media for immersive audio that adapts to the listener's speakers or headphones. It supports channel-based and scene-based audio, and version 2, published in 2026, adds audio objects. Eclipsa Audio is the consumer brand name built on it.
**Usage:** "Offer an IAMF track next to the stereo mix and let the player choose."
**Related:** Dolby Atmos, object-based audio, binaural audio, AV1
**Plain:** An open format for surround sound that adjusts itself to your speakers or headphones.
**Simple:** Furniture plans that rearrange themselves to suit whichever room you live in.

### ALAC (Apple Lossless Audio Codec)
**Meaning:** Apple's lossless audio codec, open source since 2011 and usually stored in M4A files. It serves the same purpose as FLAC and is mostly chosen for compatibility with Apple software.
**Usage:** "Convert the FLAC archive to ALAC for the iPhone library, no quality is lost."
**Related:** FLAC, lossless compression, AAC
**Plain:** A way to make music files smaller without losing any sound, used mainly on Apple devices.
**Simple:** A vacuum bag for a duvet: smaller in the cupboard, exactly the same on the bed.

### Ogg (Ogg container, .ogg)
**Meaning:** An open container format from the Xiph.Org Foundation, most often holding Opus or Vorbis audio. The file extension therefore does not tell you which codec is inside.
**Usage:** "The file is Ogg, but check whether it's Opus or Vorbis before you blame the decoder."
**Related:** Opus, container, WebM, demuxing
**Plain:** An open type of file wrapper for sound. Different kinds of compressed audio can sit inside it.
**Simple:** A plain lunchbox: you recognise the box, but must open it to see the sandwich.

### encoder efficiency (compression efficiency)
**Meaning:** How much picture or sound quality an encoder delivers per bit, usually compared as the bitrate needed to reach equal quality. It depends on codec, implementation and settings, and better efficiency often costs more compute.
**Usage:** "The hardware encoder is fast, but the software one is more efficient at this bitrate."
**Related:** BD-rate, encoding speed, VMAF, preset
**Plain:** It is how good the video can look for a given file size.
**Simple:** Two people pack the same suitcase: the better packer fits in more clothes, and often takes longer.

### spatial compression vs temporal compression
**Meaning:** Spatial compression removes redundancy within a single picture, like JPEG. Temporal compression removes redundancy between pictures by describing changes and motion, which saves far more but makes frames depend on each other.
**Usage:** "The editing codec only compresses spatially, which is why the files are huge and scrubbing is smooth."
**Related:** intra prediction, inter coding, keyframe, intra-only codec
**Plain:** One way shrinks each picture on its own. The other stores mostly what changed since another picture.
**Simple:** Describing every room of an apartment daily, versus saying "same as yesterday, but the chair moved".

### predictive coding (prediction)
**Meaning:** The core idea in video and audio codecs of estimating a value from already decoded data and storing only the difference, called the residual. Good predictions leave small residuals that compress well.
**Usage:** "Confetti kills prediction, so the residual is huge and the bitrate spikes."
**Related:** intra prediction, motion compensation, residual, quantization
**Plain:** The computer guesses what comes next and only saves how wrong the guess was.
**Simple:** Instead of writing each day's temperature, you write "two degrees warmer than yesterday".

### intra prediction
**Meaning:** Predicting a block from neighboring pixels already decoded in the same frame, for example by extending an edge in a chosen direction or averaging. Keyframes rely on it because they reference no other picture.
**Usage:** "Keyframes look soft at low bitrate since they only have intra prediction to work with."
**Related:** inter coding, keyframe, macroblock, residual
**Plain:** The encoder guesses a patch of a picture from the pixels right next to it.
**Simple:** If a fence reaches the edge of one puzzle piece, you expect it to carry on into the next.

### luma
**Meaning:** The brightness component of a video picture, the Y in YUV or YCbCr. It carries most visible detail, so codecs and subsampling schemes keep it at full resolution.
**Usage:** "The blur is in luma too, so it's not just chroma subsampling."
**Related:** chroma, chroma subsampling, YUV, luma key
**Plain:** Luma is the black and white part of the picture, showing how light or dark each spot is.
**Simple:** A black and white photo of your family still shows who's who. That part is the luma.

### chroma
**Meaning:** The color-difference components of video, Cb and Cr, stored apart from brightness. Eyes resolve color less finely, so delivery formats often keep it at reduced resolution, which can blur colored text.
**Usage:** "Red text on the overlay looks fuzzy because chroma is at half resolution."
**Related:** luma, chroma subsampling, color depth, YUV
**Plain:** Chroma is the color information in a video, saved separately from light and dark and often in less detail.
**Simple:** A sharp pencil drawing with loosely brushed watercolor on top still looks detailed.

### color depth (bits per channel)
**Meaning:** The number of bits used for each color component, which sets how many levels it can take: 256 at 8-bit and 1024 at 10-bit. Higher depth reduces visible banding in gradients and is usual for HDR.
**Usage:** "The sky has stripes, encode in 10-bit if the players can handle it."
**Related:** banding, Main 10 profile, HDR, chroma
**Plain:** It is how many steps there are between the darkest and brightest of each color. More steps give smoother shades.
**Simple:** A staircase with many small steps looks almost like a ramp, one with few looks blocky.

### frame size (encoded frame size)
**Meaning:** The number of bytes one compressed picture occupies. Keyframes are far larger than predicted frames, which creates bitrate spikes that buffers and networks have to absorb. It is not the same as resolution.
**Usage:** "Each keyframe is ten times the usual frame size, no wonder the upload hiccups."
**Related:** keyframe, VBV buffer, bitrate, GOP
**Plain:** How much data a single compressed picture takes, which varies a lot from picture to picture.
**Simple:** Most days you get a thin letter, and now and then a thick parcel that has to fit through the slot.

### B-frame count (bframes setting)
**Meaning:** The maximum number of consecutive B-frames an encoder may place. More can improve efficiency on steady content but adds reordering delay, and some low-latency or WebRTC setups require none.
**Usage:** "Set bframes to zero, the WebRTC player stutters with reordered frames."
**Related:** B-frame, decoding timestamp, reference frame count, low latency
**Plain:** A setting for how many in-between pictures, which look both backward and forward, may follow one another.
**Simple:** Like filling gaps in a story from what came before and after: it saves words but you must wait for the "after".

### reference frame count (refs)
**Meaning:** How many previously decoded pictures the encoder may search and the decoder must keep in memory. More refs give small quality gains at a CPU cost, and codec levels cap them according to resolution.
**Usage:** "The old TV box refuses the file, lower refs so it fits the level."
**Related:** inter coding, decoded picture buffer, codec level, B-frame count
**Plain:** The number of earlier pictures that may be used as material for building new ones.
**Simple:** A cook may keep only a few recipe cards open on the counter, because the counter is small.

### main, high and baseline profile
**Meaning:** H.264 profiles, each defining which coding tools a stream may use. Baseline omits B-frames and CABAC for simple devices, Main adds them, and High adds further tools such as 8x8 transforms and is the usual choice today.
**Usage:** "Encode High profile unless you really have to support ancient hardware."
**Related:** codec level, CABAC, Main 10 profile, transcoding
**Plain:** These are feature sets of a common video format. Simpler sets play on more old devices, richer ones compress better.
**Simple:** A basic, standard and full toolbox: a device can only build what it has the tools for.

### Main 10 profile
**Meaning:** The HEVC profile that allows up to 10 bits per channel with 4:2:0 color. HDR10 and HLG delivery normally use it, and a decoder limited to the 8-bit Main profile cannot play it.
**Usage:** "The HDR master has to be HEVC Main 10, plain Main won't carry it."
**Related:** color depth, HEVC, HDR10, HLG
**Plain:** A variant of the HEVC video format that stores finer color steps, needed for most high-contrast HDR video.
**Simple:** A paint set with more shades between each color, which only some easels are built to hold.

### tier (HEVC Main tier, High tier)
**Meaning:** A second limit alongside the codec level that sets the maximum bitrate and buffer. In HEVC and AV1, Main tier covers ordinary delivery, while High tier allows much higher rates at upper levels for professional use.
**Usage:** "The file is tagged High tier, that's why the consumer player rejects it."
**Related:** codec level, HEVC, AV1, maximum bitrate
**Plain:** A class that says how much data per second a video may use, on top of its picture size and speed class.
**Simple:** Two trucks of the same size, one licensed to carry a much heavier load.

### quadtree
**Meaning:** In video coding, a partitioning method that splits a square block into four equal squares, recursively where detail demands it. HEVC coding tree units use it, and newer codecs add other split shapes.
**Usage:** "Flat wall stays as one big block, the face gets split down the quadtree."
**Related:** superblock, macroblock, coding tree unit, motion search
**Plain:** A picture block is cut into four, and busy pieces are cut into four again, while plain areas stay large.
**Simple:** Folding a map into quarters and zooming further only on the quarter with the crowded city.

### superblock (AV1 superblock)
**Meaning:** The largest coding unit in VP9 and AV1: 64x64 pixels in VP9, and 64x64 or 128x128 in AV1. The encoder partitions each into smaller blocks to fit the detail.
**Usage:** "With 128 superblocks the big flat areas cost less, but threading changes a bit."
**Related:** quadtree, AV1, VP9, macroblock
**Plain:** The biggest tile a newer video format cuts each picture into before splitting it further.
**Simple:** A large sheet of dough that gets cut into smaller shapes only where needed.

### loop filter (in-loop filter)
**Meaning:** Filtering applied inside the encode and decode loop, so the cleaned picture is what later frames predict from. Deblocking is the classic example, and it must behave identically in every decoder.
**Usage:** "Don't turn off the loop filter to save CPU, the blocks will propagate."
**Related:** deblocking filter, CDEF, loop restoration filter, inter coding
**Plain:** A cleanup step built into the video format that smooths rough edges before the picture is reused.
**Simple:** Correcting a page before photocopying from it, so the smudge doesn't appear in every later copy.

### CDEF (constrained directional enhancement filter)
**Meaning:** An AV1 in-loop filter that detects the dominant edge direction in small blocks and smooths along it to remove ringing, with limits that keep real detail. It runs after deblocking.
**Usage:** "The halos around the subtitles are gone once CDEF is enabled."
**Related:** loop filter, loop restoration filter, AV1, ringing artifacts
**Plain:** It cleans up faint ripples next to sharp lines in a compressed picture, following the direction of the line.
**Simple:** Sanding wood along the grain removes splinters without blurring the shape.

### loop restoration filter
**Meaning:** The last in-loop filtering stage in AV1, applied after deblocking and CDEF. Per region the encoder chooses Wiener or self-guided filtering, or none, and signals the parameters to recover lost detail.
**Usage:** "Loop restoration costs some decode time, but the fine texture holds up better."
**Related:** CDEF, loop filter, ALF, AV1
**Plain:** A final touch-up that tries to bring back some of the fine detail lost when the video was squeezed.
**Simple:** A photo restorer gently sharpening each area with whatever brush suits it.

### ALF (adaptive loop filter)
**Meaning:** A VVC in-loop filter whose coefficients the encoder derives to bring the decoded picture closer to the original, choosing them by local texture class. The coefficients are sent in the stream.
**Usage:** "ALF gives a nice gain in VVC, but it isn't free on the decoder."
**Related:** loop filter, loop restoration filter, VVC, Wiener filter
**Plain:** The encoder works out the best touch-up settings for each kind of area and sends them along with the video.
**Simple:** A tailor who leaves fitting instructions with the suit, different ones for sleeves and pants.

### Huffman coding
**Meaning:** A lossless method giving frequent symbols short bit patterns and rare ones long patterns. Baseline JPEG, MP3 and AAC use it as the final packing step after lossy processing.
**Usage:** "Optimizing the Huffman tables shrinks the JPEG without touching quality."
**Related:** arithmetic coding, run-length encoding, entropy coding, quantization
**Plain:** Things that happen often get short codes and rare things get long ones, so the file gets smaller without losing anything.
**Simple:** Morse code gives the common letter E a single dot and the rare Q a long signal.

### arithmetic coding
**Meaning:** Lossless entropy coding that represents a whole sequence of symbols as a narrowing numeric interval, so likely symbols can cost less than one bit each. CABAC in H.264 and HEVC is an adaptive binary form.
**Usage:** "Switching from CAVLC to arithmetic coding saves bitrate at the same picture quality."
**Related:** Huffman coding, CABAC, entropy coding, run-length encoding
**Plain:** A cleverer packing method than giving each item its own code, which can squeeze very predictable data further.
**Simple:** Instead of buying a whole ticket per item, you share one ticket and pay only for the fraction each item takes.

### run-length encoding (RLE)
**Meaning:** Storing a run of identical values as the value or marker plus a count. Codecs apply variants of it to the long runs of zeros left after transform and quantization.
**Usage:** "After quantization it's mostly zeros, so run-length coding crushes it."
**Related:** zigzag scan, quantization matrix, Huffman coding, DC and AC coefficients
**Plain:** RLE means writing "twenty zeros" instead of writing zero twenty times.
**Simple:** A shopping list saying "6 eggs" rather than "egg, egg, egg, egg, egg, egg".

### zigzag scan (coefficient scan)
**Meaning:** The order in which a block of transform coefficients is read into a row, starting at low frequencies and moving diagonally toward high ones, so that the trailing zeros cluster. Some codecs use other scan patterns.
**Usage:** "The zigzag scan puts all those high-frequency zeros at the end of the block."
**Related:** DC and AC coefficients, run-length encoding, quantization matrix, DCT
**Plain:** The numbers in a small square are read in a snaking order that puts all the empty ones together at the end.
**Simple:** Packing a row of boxes so all the full ones come first and one note can say "the rest are empty".

### quantization matrix (scaling list)
**Meaning:** A table giving a separate quantization step for each frequency position in a transform block, usually rounding fine detail more coarsely than broad shapes because eyes notice it less.
**Usage:** "A flatter scaling list keeps film grain better at this bitrate."
**Related:** quantization, DCT, psychovisual optimization, DC and AC coefficients
**Plain:** A chart that tells the encoder how roughly it may round each part of the picture's detail.
**Simple:** When budgeting, you count rent to the euro but round snack money generously.

### DC and AC coefficients
**Meaning:** After a transform such as the DCT, the DC coefficient represents a block's average value and the AC coefficients describe how it varies at increasing frequencies. Heavy quantization zeros many AC values.
**Usage:** "At that bitrate only the DC survives, so every block turns into a flat square."
**Related:** DCT, quantization matrix, zigzag scan, blocking artifacts
**Plain:** One number says how bright a small square is overall, and the others describe the details inside it.
**Simple:** "The wall is mostly beige" is the DC. "With thin stripes and a small stain" is the AC.

### wavelet transform
**Meaning:** A transform that separates a signal into coarse and detail bands at several scales, applied to large tiles or whole pictures. JPEG 2000 uses it, so heavy compression looks blurry instead of blocky.
**Usage:** "Digital cinema packages use JPEG 2000, so it's wavelet rather than DCT."
**Related:** JPEG 2000, DCT, CineForm, quantization
**Plain:** It splits a picture into a rough version plus layers of finer detail, which can be trimmed separately.
**Simple:** A sketch first, then a sheet of finer lines, then the finest. Drop the last sheet and it only looks softer.

### skip block (skip mode)
**Meaning:** A block coded with almost no data: the decoder predicts its motion from neighbors or references and copies the pixels without any residual. Static backgrounds are mostly skip blocks.
**Usage:** "The slideshow is nearly all skip blocks, that's why the bitrate is tiny."
**Related:** inter coding, merge mode, motion vector, residual
**Plain:** If a patch of picture hasn't changed in a way worth mentioning, the video just says "use what you had".
**Simple:** On a weekly timetable you only mark changes. Blank slots mean "as usual".

### merge mode
**Meaning:** An inter prediction mode in HEVC and VVC where a block takes its motion vectors and reference choice from a neighboring or earlier candidate, signaling only an index instead of full motion data.
**Usage:** "The whole panning background codes as merge, so motion costs next to nothing."
**Related:** skip block, motion vector, inter coding, HEVC
**Plain:** A piece of the picture says "move the same way as my neighbor" instead of spelling out its own movement.
**Simple:** Ordering "same as them" at a table instead of reading out the whole dish again.

### sub-pixel motion (quarter-pel)
**Meaning:** Motion vectors with precision finer than one pixel, such as half or quarter pixel. The codec interpolates the reference picture to create the in-between samples, which matches real movement better at some compute cost.
**Usage:** "Turning off subpel refinement makes the encode faster and slow pans noticeably worse."
**Related:** motion vector, motion search, inter coding, encoding speed
**Plain:** The video can describe movements smaller than one dot on the screen.
**Simple:** A ruler with quarter marks between the whole numbers measures a short step more exactly.

### global motion and warped motion
**Meaning:** AV1 tools that model movement with a transformation, including zoom, rotation and shear, instead of only per-block shifts. Global motion applies a model per reference frame, warped motion derives one locally.
**Usage:** "Warped motion helps a lot on that drone orbit shot."
**Related:** motion vector, inter coding, AV1, motion search
**Plain:** When the camera turns or zooms, the format can describe that one movement instead of many small separate ones.
**Simple:** Saying "the whole photo was rotated a little" is shorter than giving new positions for every object.

### search range (motion search range)
**Meaning:** The distance around a starting point within which the encoder looks for a matching block in a reference frame. A wider range catches fast motion but costs more compute.
**Usage:** "Fast sports at 4K need a larger search range or it misses the ball."
**Related:** motion vector, inter coding, sub-pixel motion, preset
**Plain:** How far the encoder looks around when it tries to find where a piece of picture moved from.
**Simple:** Looking for your keys only on the table is quick. Searching the whole apartment finds more but takes longer.

### complexity (content complexity)
**Meaning:** How hard a piece of video is to compress, driven by detail, noise and unpredictable motion. Water, confetti and grain need far more bits than a talking head for the same quality.
**Usage:** "Per-title encoding gives the cartoon fewer bits because its complexity is low."
**Related:** per-title encoding, CRF, image noise, constant bitrate
**Plain:** Some scenes are much harder to shrink than others because so much is changing.
**Simple:** Describing a blank wall takes one sentence. Describing a crowd throwing confetti takes pages.

### constrained quality (CQ mode)
**Meaning:** Rate control that targets a quality level but limits bitrate with a ceiling, so easy scenes use less and hard scenes cannot exceed the cap. Names differ between encoders, and plain CQP itself fixes the quantizer without a cap.
**Usage:** "Use CQ with a max rate so the file stays good but never blows past the CDN budget."
**Related:** CRF, VBV buffer, variable bitrate, maximum bitrate
**Plain:** The encoder aims for a steady look, spending less where it can, but never more than a set limit.
**Simple:** Buy whatever the recipe needs, but never spend more than what's in your wallet.

### ABR rate control (average bitrate mode)
**Meaning:** An encoder mode that aims for a chosen mean bitrate over the whole file while letting it vary locally. It predicts file size well, but in one pass quality can waver. It is unrelated to adaptive bitrate streaming.
**Usage:** "Use two-pass ABR if the file has to land near a fixed size."
**Related:** two-pass encoding, CRF, constant bitrate, adaptive bitrate streaming
**Plain:** You tell the encoder how much data per second to use on average, and it moves it around between easy and hard parts.
**Simple:** A monthly allowance: you spend more on some days and less on others, but it evens out.

### bit reservoir
**Meaning:** An MP3 feature, with a counterpart in AAC, letting easy frames leave space that a later demanding frame can borrow, so quality varies less while the average rate stays constant.
**Usage:** "Even at CBR the bit reservoir lets a drum hit grab extra bits."
**Related:** psychoacoustic model, constant bitrate, LAME, VBV buffer
**Plain:** Bits saved during easy moments of a song are used when the sound gets complicated.
**Simple:** Saving a bit of pocket money in quiet weeks to afford one bigger thing later.

### psychoacoustic model
**Meaning:** The part of a lossy audio encoder that estimates what human hearing will not notice, from hearing thresholds and masking, and decides where quantization noise can hide.
**Usage:** "The psychoacoustic model throws away the stuff under the cymbal crash."
**Related:** auditory masking, LAME, quantization, transparency
**Plain:** A set of rules about human hearing that tells the program which sound details it can drop without you noticing.
**Simple:** A packer who leaves behind the things you would never miss on the trip.

### auditory masking
**Meaning:** The effect where a loud sound makes quieter sounds close in frequency or time inaudible. Lossy codecs use it to spend fewer bits on masked parts and to place quantization noise beneath louder content.
**Usage:** "The artifacts only show in the quiet passages, masking hides them elsewhere."
**Related:** psychoacoustic model, quantization, frequency, transparency
**Plain:** A loud noise can completely cover up a soft one, so the soft one doesn't need to be saved so carefully.
**Simple:** You can't hear a friend whisper while a train passes.

### spectral band replication (SBR)
**Meaning:** A technique where the encoder transmits the lower frequencies and a small amount of guidance, and the decoder reconstructs the highs from them. HE-AAC uses it to sound fuller at low bitrates.
**Usage:** "The radio stream is HE-AAC, so the top end is SBR, not the real thing."
**Related:** HE-AAC, parametric stereo, AAC, frequency
**Plain:** The high tones are not stored in full. The player recreates them from the lower ones with a few hints.
**Simple:** Saving the bottom half of a pattern plus a note on how it continues upward.

### parametric stereo
**Meaning:** Coding a mono downmix plus compact parameters describing level and phase differences, from which the decoder recreates a stereo image. HE-AAC v2 uses it at very low bitrates.
**Usage:** "At this tiny bitrate parametric stereo sounds better than forcing real stereo."
**Related:** spectral band replication, joint stereo, mono and stereo, HE-AAC
**Plain:** One sound channel is sent along with short notes on how to spread it left and right again.
**Simple:** Sending one black and white sketch with notes saying "this part goes on the left".

### encoder delay and padding (priming samples)
**Meaning:** Extra silent or meaningless samples that block-based codecs add at the start, for filter warm-up, and at the end, to fill the last frame. Players need this information to trim them for sync and gapless playback.
**Usage:** "The loop clicks because the AAC priming samples aren't being trimmed."
**Related:** gapless playback, AAC, Opus, lip sync
**Plain:** Compressing sound can add a tiny bit of blank audio at both ends, which the player should skip.
**Simple:** Like the empty leader on a tape before the music starts.

### transparency (transparent encoding)
**Meaning:** In lossy coding, the point where viewers or listeners cannot reliably distinguish the encoded version from the source in a fair test. It depends on the content, equipment and audience, so no single bitrate guarantees it.
**Usage:** "Blind test it, if nobody can pick the original we've hit transparency."
**Related:** objective vs subjective quality, CRF, psychoacoustic model, visually lossless
**Plain:** The squeezed copy is so good that people can't tell it from the original.
**Simple:** A copy of a key that you only recognize as a copy if someone tells you.

### objective vs subjective quality
**Meaning:** Objective quality is a score computed by a metric such as PSNR, SSIM or VMAF. Subjective quality comes from people rating samples under controlled conditions. Metrics are faster and cheaper but don't always agree with viewers.
**Usage:** "PSNR says they're equal, but our viewers clearly prefer the second encode."
**Related:** VMAF, mean opinion score, PSNR, SSIM
**Plain:** One way measures picture quality by calculation, the other by asking real people.
**Simple:** A thermometer reads the same in two rooms, yet people say one feels much colder.

### VQA (video quality assessment)
**Meaning:** The field and methods for estimating how good processed video looks, through human studies and automatic metrics. Streaming teams use it to tune encoding ladders and catch regressions.
**Usage:** "Run the VQA job on the new ladder before we ship it."
**Related:** VMAF, objective vs subjective quality, bitrate ladder, BRISQUE and NIQE
**Plain:** VQA, video quality assessment, means judging how good a video looks after it has been processed.
**Simple:** Taste testing for video, done both by people and by a measuring tool.

### BRISQUE and NIQE (no-reference metrics)
**Meaning:** Image quality metrics that score a picture without the original, based on how far its statistics depart from natural images. They suit user uploads and live contribution, but can misjudge stylized or grainy content.
**Usage:** "We have no source for uploads, so we flag bad ones with NIQE."
**Related:** VQA, VMAF, quality control, objective vs subjective quality
**Plain:** These scores guess how bad a picture looks without having a good version to compare with.
**Simple:** You can tell a soup tastes burnt without first tasting the unburnt pot.

### CAMBI (banding metric)
**Meaning:** Contrast Aware Multiscale Banding Index, a no-reference metric from Netflix that detects visible color banding in smooth gradients. It complements metrics like VMAF, which can miss banding.
**Usage:** "VMAF looks fine, but CAMBI flags the sunset scene."
**Related:** banding, color depth, VMAF, dithering
**Plain:** A measurement of how much a smooth sky or shadow has broken into visible stripes.
**Simple:** A checker that counts where a ramp has turned into stairs.

### encoding speed (encode fps)
**Meaning:** The number of frames an encoder completes per second, often shown as a multiple of real time. A live encode must stay at or above the source frame rate, with margin, or frames drop and delay grows.
**Usage:** "We're at 0.8x, use a faster preset or the stream falls behind."
**Related:** preset, encoder efficiency, hardware encoder, dropped frames
**Plain:** How fast the computer turns raw video into compressed video. For live shows it must keep up with the camera.
**Simple:** A translator in a live speech who falls behind gets further lost with every sentence.

### MPEG (Moving Picture Experts Group)
**Meaning:** The ISO and IEC standards group behind MPEG-2, AVC, HEVC, AAC, MP4 and DASH. People also say "an MPEG" for a video file, which says little about the actual codec or container.
**Usage:** "'It's an MPEG' isn't enough, run ffprobe and tell me the codec."
**Related:** MPEG-2, HEVC, MP4, MPEG-DASH
**Plain:** MPEG is a group of experts who write shared rules for video and sound files, and also a loose nickname for such files.
**Simple:** Like a committee that decides plug shapes so devices from different makers fit together.

### MPEG-2
**Meaning:** A family of standards from the 1990s whose video codec is used on DVDs and in much digital television, and whose transport stream is still widely used in broadcast and HLS. The codec needs far more bitrate than modern ones.
**Usage:** "The cable headend still wants MPEG-2 video in a transport stream."
**Related:** MPEG-TS, H.262, DVD, transcoding
**Plain:** An older format for digital video, known from DVDs and many TV broadcasts.
**Simple:** An older delivery truck that still runs on many routes but carries less per liter of fuel.

### MPEG-4 Part 2 (DivX, Xvid)
**Meaning:** An MPEG-4 video compression standard that DivX and Xvid implement, popular for early internet video files, often in AVI. It is a different codec from H.264, which is MPEG-4 Part 10.
**Usage:** "That archive is Xvid in AVI, transcode it to H.264 for the web player."
**Related:** H.264, AVI, MPEG-2, transcoding
**Plain:** An older way of shrinking video, behind many files shared in the early days of the internet.
**Simple:** A previous generation of zip bag: it held films small enough to pass around, before better ones came.

### Theora
**Meaning:** A royalty-free video codec from the Xiph.Org Foundation, derived from VP3 and usually stored in Ogg. Early open web video used it, but VP9 and AV1 have replaced it and major browsers no longer play it.
**Usage:** "The old .ogv files are Theora, convert them, browsers no longer play them."
**Related:** Vorbis, Ogg container, VP9, AV1
**Plain:** An older free video format that is now mostly retired.
**Simple:** Like a ticket machine that still sits in the station while everyone has moved to the new ones.

### MJPEG (Motion JPEG)
**Meaning:** Video sent as a sequence of independent JPEG images, with no compression between frames. Webcams and capture devices use it to fit high resolutions through USB with little latency, at a much higher bitrate than inter-frame codecs.
**Usage:** "Switch the webcam to MJPEG, raw video only gets 5 fps at 1080p over this port."
**Related:** UVC, spatial compression vs temporal compression, webcam, JPEG
**Plain:** A video that is simply many separately squeezed photos shown one after another.
**Simple:** A flipbook where each page is drawn completely, even if only an eyebrow moved.

### VC-1
**Meaning:** A video codec from Microsoft, standardized by SMPTE, used in Windows Media and supported on Blu-ray. New content rarely uses it, so it mainly matters for archives and disc playback.
**Usage:** "That disc rip is VC-1, some of our players can't decode it."
**Related:** Blu-ray, H.264, MPEG-2, transcoding
**Plain:** An older Microsoft video format, still found on some discs and old files.
**Simple:** An old cassette size that a few machines still accept but nobody records on anymore.

### EVC (Essential Video Coding, MPEG-5 Part 1)
**Meaning:** An MPEG video codec with a baseline profile built from older or royalty-free technology and a main profile with more advanced tools, intended to make licensing simpler. Adoption has been limited.
**Usage:** "EVC is on the radar, but none of our players decode it."
**Related:** HEVC, VVC, LCEVC, codec licensing
**Plain:** A newer video format designed so that the fees and rights around it are less complicated.
**Simple:** A recipe deliberately written with freely available ingredients, plus an optional fancier version.

### AC-4
**Meaning:** A Dolby audio codec more efficient than AC-3 and E-AC-3, with support for immersive and object audio, dialogue enhancement and alternative language mixes. It is part of some next-generation broadcast standards.
**Usage:** "The ATSC 3.0 chain carries AC-4, check the receiver handles it."
**Related:** AC-3, E-AC-3, object-based audio, ATSC 3.0
**Plain:** A newer Dolby way of packing TV sound, which can let viewers do things like make speech clearer.
**Simple:** A meal delivered with sauce separate, so each person can add more or less.

### DTS audio codec (Digital Theater Systems)
**Meaning:** A family of multichannel audio codecs, including DTS core and the lossless DTS-HD Master Audio, common on discs. In video discussions, DTS also means decoding timestamp, which is unrelated.
**Usage:** "The TV can't play the DTS track, add an AC-3 or AAC fallback."
**Related:** AC-3, surround channel layout, decoding timestamp, audio passthrough
**Plain:** A surround sound format found on many films. The same letters are also used for a timing label in video.
**Simple:** Like two different people called Sam: check whether you mean the sound format or the time stamp.

### LC3
**Meaning:** Low Complexity Communication Codec, the mandatory audio codec of Bluetooth LE Audio. It gives better quality than the older SBC codec at lower bitrates with little processing and short frames.
**Usage:** "These earbuds support LE Audio, so the link uses LC3."
**Related:** Bluetooth LE Audio, SBC, Opus, audio latency
**Plain:** A newer way of sending sound to wireless earbuds and hearing aids using little battery.
**Simple:** Folding a letter neatly so the same message fits in a smaller envelope with little effort.

### Speex
**Meaning:** An open, royalty-free lossy codec designed for speech, used in early voice chat and internet calls. Its developers consider it obsoleted by Opus.
**Usage:** "The legacy voice app still sends Speex, transcode it to Opus at the gateway."
**Related:** Opus, Vorbis, G.722, VoIP
**Plain:** An older free format for sending voices over the internet.
**Simple:** An old handset that did the job until a better phone took its place.

### G.722 (HD voice)
**Meaning:** An ITU-T speech codec that samples at 16 kHz and typically runs at 64 kbit/s, carrying roughly twice the audio bandwidth of G.711. Common on VoIP phones and for simple voice contribution.
**Usage:** "Force G.722 on the call-in line so the guest doesn't sound like a landline."
**Related:** G.711, Opus, VoIP, SIP
**Plain:** A telephone sound format that keeps more of the high tones, so voices sound clearer than on old phone lines.
**Simple:** Opening a window wider: more of the voice gets through, including the crisp "s" and "f".

### Lyra and neural audio codecs
**Meaning:** Codecs that use trained neural networks to compress speech or audio into very small representations and synthesize it back. Lyra from Google targets speech at very low bitrates. Output can sound natural yet differ subtly from the original.
**Usage:** "On that satellite link a neural codec keeps speech understandable where Opus struggles."
**Related:** Opus, speech codec, bitrate, neural video codec
**Plain:** These use artificial intelligence to send a voice with very little data and rebuild it at the other end.
**Simple:** A friend who knows your voice well could act out your words from a few short notes.

### neural video codec (learned video compression)
**Meaning:** A codec where learned networks replace some or all hand-designed tools such as motion estimation, transforms and filters. Research shows strong efficiency, but decoding cost and bit-exact behavior across hardware are obstacles.
**Usage:** "Neural codecs look great in papers, but our viewers' phones can't decode them yet."
**Related:** encoder efficiency, Lyra and neural audio codecs, AV1, BD-rate
**Plain:** A video format where the shrinking and rebuilding is done by trained artificial intelligence instead of fixed rules.
**Simple:** An artist who redraws the scene from brief notes, which needs a skilled artist at the receiving end too.

### CineForm
**Meaning:** A wavelet-based intermediate codec designed for editing, with high bit depth and fast decoding. GoPro acquired it and later released it as open source.
**Usage:** "Transcode the footage to CineForm before the grade."
**Related:** wavelet transform, ProRes, DNxHR, intermediate codec
**Plain:** A video format made for editing: files are big, but the computer handles them easily and quality holds up.
**Simple:** Vegetables washed and chopped in advance take more fridge space but make cooking quick.

### FFV1
**Meaning:** A lossless, open video codec developed within the FFmpeg project and specified by the IETF. Archives favor it, often in Matroska, because it restores every pixel and can store checksums to detect damage.
**Usage:** "Digitize the tapes to FFV1 in MKV for the preservation copy."
**Related:** lossless compression, Matroska, HuffYUV and UT Video, FFmpeg
**Plain:** A free video format that shrinks files without losing anything, popular for keeping old recordings safe.
**Simple:** Vacuum-packing a coat: smaller in storage, and exactly the same coat when unpacked.

### HuffYUV and UT Video
**Meaning:** Lossless video codecs built for speed, used as capture or intermediate formats. They need little CPU but produce very large files, so disk throughput and space become the limit.
**Usage:** "Record the screen in UT Video, then compress properly after the session."
**Related:** FFV1, lossless compression, Huffman coding, intermediate codec
**Plain:** Formats that save video exactly and quickly, at the cost of huge files.
**Simple:** Tossing clothes into a big box unfolded but complete: very fast, and it takes up half the room.

### H.262, H.263 and H.264 naming (ITU vs MPEG names)
**Meaning:** ITU-T and ISO/IEC publish some codecs jointly under two names: H.262 is MPEG-2 Video and H.264 is MPEG-4 AVC, Part 10. H.263 is an ITU codec, not identical to MPEG-4 Part 2, though that builds on similar ideas.
**Usage:** "AVC and H.264 are the same thing, stop listing them as two options."
**Related:** MPEG, MPEG-2, H.264, MPEG-4 Part 2
**Plain:** Two standards organizations gave the same video formats their own names, which is why one format can be called two things.
**Simple:** One book sold under different titles in two countries.

### Alliance for Open Media (AOM)
**Meaning:** An industry consortium that develops royalty-free media technology, including the AV1 video codec, its successor AV2, the AVIF image format and the IAMF immersive audio format.
**Usage:** "AV1 comes from AOM, that's why the licensing story differs from HEVC."
**Related:** AV1, libaom, AVIF, codec licensing
**Plain:** A group of tech companies that jointly create video and sound formats meant to be free to use.
**Simple:** Neighbors building a shared road so nobody has to pay a toll to one owner.

### libaom
**Meaning:** The reference AV1 encoder and decoder library from the Alliance for Open Media. It offers strong compression efficiency and is slow at high quality settings, though faster modes support real-time use.
**Usage:** "Use libaom with a high cpu-used value or the encode takes all night."
**Related:** AV1, SVT-AV1, dav1d, rav1e
**Plain:** The original software for making and playing AV1 video, careful but not quick.
**Simple:** A master craftsman who produces very neat work and needs patience from the customer.

### dav1d
**Meaning:** An open-source AV1 software decoder from the VideoLAN community, written with heavy use of assembly and multithreading. Browsers and players use it when hardware decoding is missing.
**Usage:** "This phone has no AV1 hardware, so it falls back to dav1d and warms up."
**Related:** AV1, libaom, hardware decoding, FFmpeg
**Plain:** A fast free program that plays AV1 video on devices without a dedicated chip for it.
**Simple:** A very quick reader who can manage a difficult script aloud without special equipment.

### rav1e
**Meaning:** An open-source AV1 encoder written in Rust under the Xiph.Org umbrella, with assembly for speed-critical parts. It is an alternative to libaom and SVT-AV1.
**Usage:** "Try rav1e on the stills pipeline and compare it against SVT-AV1."
**Related:** AV1, libaom, SVT-AV1, AVIF
**Plain:** Another free program for turning video into the AV1 format, built with the Rust programming language.
**Simple:** A second bakery making the same kind of bread with its own recipe.

### OpenH264
**Meaning:** Cisco's open-source H.264 encoder and decoder, focused on Constrained Baseline and real-time use. Cisco also offers prebuilt binaries whose patent license fees it covers, which browsers such as Firefox use.
**Usage:** "Firefox downloads the OpenH264 plugin for H.264 in WebRTC calls."
**Related:** H.264, WebRTC, x264, codec licensing
**Plain:** A free piece of software for a very common video format, offered by Cisco with the usual license costs handled.
**Simple:** A shared ticket someone else paid for, valid if you use it exactly as handed to you.

### libvpx
**Meaning:** The open-source reference library from the WebM project, led by Google, for encoding and decoding VP8 and VP9. FFmpeg and WebRTC use it, and its speed settings matter greatly for VP9 encode time.
**Usage:** "Enable row multithreading in libvpx or the VP9 job crawls."
**Related:** VP9, VP8, WebM, libaom
**Plain:** The main software toolkit for two free web video formats, VP8 and VP9.
**Simple:** The one engine that many different cars share to drive this kind of video.

### fdk-aac
**Meaning:** The Fraunhofer FDK AAC library, a high-quality encoder and decoder supporting profiles such as HE-AAC. Its license is not GPL compatible, so distributing FFmpeg builds with it is restricted.
**Usage:** "Our FFmpeg build has no libfdk_aac for license reasons, use the native AAC encoder."
**Related:** AAC, HE-AAC, FFmpeg, codec licensing
**Plain:** A well regarded tool for making AAC sound files, with terms that limit how it may be shared.
**Simple:** An excellent borrowed tool that you may use but can't simply pack into a kit you give away.

### JM and HM (reference software)
**Meaning:** The official reference encoders and decoders for H.264 (JM) and HEVC (HM). They demonstrate correct bitstream behavior and serve as research baselines, but are far too slow for production.
**Usage:** "Decode the broken stream with HM to see whether the file or our player is at fault."
**Related:** compliance checking, H.264, HEVC, BD-rate
**Plain:** Official sample programs that show exactly how a video format is meant to work.
**Simple:** The standard kilogram weight: not used for daily shopping, but the one others are checked against.
