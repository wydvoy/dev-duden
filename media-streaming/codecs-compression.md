# Codecs and Compression

### codec (coder-decoder)
**Meaning:** A system that encodes raw audio or video into a compressed bitstream and decodes it back for playback, trading quality for size and bandwidth.
**Usage:** "Pick the codec based on device support first, quality second."
**Related:** encoding, decoding, bitstream, compression

### lossy compression
**Meaning:** Compression that discards data the eye or ear is unlikely to notice, permanently reducing fidelity in exchange for much smaller files.
**Usage:** "Streaming video is always lossy, so tune it rather than chase perfection."
**Related:** lossless compression, quantization, perceptual quality

### lossless compression
**Meaning:** Compression that reconstructs the original signal exactly, used for mastering and archival rather than distribution.
**Usage:** "Keep the lossless master and only derive lossy deliverables from it."
**Related:** mezzanine file, archive, lossy compression

### H.264 (AVC, Advanced Video Coding)
**Meaning:** The widely compatible video codec defined by MPEG-4 Part 10, offering good quality at moderate bitrates across nearly all devices.
**Usage:** "H.264 is still our compatibility baseline for older TVs and browsers."
**Related:** H.265, VP9, AV1, profile

### AVC (Advanced Video Coding)
**Meaning:** The ITU/ISO name for H.264, emphasising its standardisation rather than a vendor implementation.
**Usage:** "The spec sheet just lists AVC, which is H.264 by another name."
**Related:** H.264, HEVC, VVC

### H.265 (HEVC, High Efficiency Video Coding)
**Meaning:** The successor to H.264 that roughly halves bitrate at the same quality by using larger blocks and better inter prediction.
**Usage:** "Moving the 4K ladder to H.265 cut our CDN bill by about a third."
**Related:** H.264, AV1, coding tree unit

### HEVC (High Efficiency Video Coding)
**Meaning:** The formal name for H.265, standardised as ITU H.265 and ISO MPEG-H Part 2.
**Usage:** "HEVC playback needs hardware support on most mobile devices."
**Related:** H.265, High Efficiency

### AV1 (AOMedia Video 1)
**Meaning:** A royalty-free codec from the Alliance for Open Media designed to beat HEVC and VP9, with strong tools for film grain and screen content.
**Usage:** "AV1 gives us the best quality per bit, but encodes painfully slowly."
**Related:** VP9, royalty-free codec, film grain synthesis

### VP9
**Meaning:** Google's open video codec used widely in web streaming, predecessor to AV1 and a strong option where HEVC licensing is a concern.
**Usage:** "YouTube and Chrome made VP9 the default WebM video option."
**Related:** AV1, VP8, WebM

### VP8
**Meaning:** The first widely adopted open web video codec, now largely superseded by VP9 and AV1.
**Usage:** "VP8 only survives in legacy WebRTC calls."
**Related:** VP9, WebRTC

### VVC (Versatile Video Coding, H.266)
**Meaning:** The newest mainstream codec generation, targeting roughly half the bitrate of HEVC at the cost of far higher complexity.
**Usage:** "VVC is promising for broadcast, but decoder support is still thin."
**Related:** HEVC, AV1, future codec

### profile
**Meaning:** A defined subset of codec features; a decoder supporting a profile guarantees it can handle any stream in that profile.
**Usage:** "Make sure the profile matches what set-top boxes actually support."
**Related:** level, tier, compatibility

### level
**Meaning:** Limits on resolution, frame rate, and bitrate within a codec; higher levels allow larger, faster streams.
**Usage:** "That 4K60 stream needs level 5.1 or the TV will reject it."
**Related:** profile, tier, constraints

### GOP (group of pictures)
**Meaning:** A run of frames starting with an intra-coded frame followed by predicted frames, forming the basic unit for seeking and segment alignment.
**Usage:** "Align the GOP to the segment duration or players will stutter on switches."
**Related:** I-frame, segment, closed GOP

### I-frame (intra frame, keyframe)
**Meaning:** A frame coded entirely on its own, without reference to other frames; expensive in bits but independently decodable.
**Usage:** "Every segment starts with an I-frame so clients can join mid-stream."
**Related:** P-frame, B-frame, keyframe interval

### keyframe
**Meaning:** Any frame that can be decoded independently, usually an I-frame marking the start of a GOP or segment.
**Usage:** "Drop a keyframe at every scene cut to keep quality clean."
**Related:** I-frame, GOP, scene cut

### P-frame (predicted frame)
**Meaning:** A frame coded as differences from a previous reference frame, much cheaper than an I-frame.
**Usage:** "Most frames in the GOP are P-frames referencing earlier pictures."
**Related:** B-frame, I-frame, inter prediction

### B-frame (bidirectionally predicted frame)
**Meaning:** A frame predicted from both a past and a future reference, giving the best compression but adding decode latency.
**Usage:** "Disable B-frames for low-latency live if the delay hurts more than the bitrate saves."
**Related:** P-frame, reordering delay, reference frame

### intra coding
**Meaning:** Coding a picture using only information within that picture, exploiting spatial redundancy.
**Usage:** "Intra coding is what makes keyframes expensive but self-contained."
**Related:** inter coding, I-frame

### inter coding
**Meaning:** Coding a picture as motion-compensated differences from other frames, exploiting temporal redundancy.
**Usage:** "Good inter coding is where most of the compression actually comes from."
**Related:** motion estimation, P-frame, B-frame

### macroblock
**Meaning:** In H.264, a 16x16 block that is further partitioned for prediction and transform; the basic processing unit of a frame.
**Usage:** "The encoder evaluates many modes per macroblock to find the cheapest one."
**Related:** coding tree unit, block partitioning

### coding tree unit (CTU)
**Meaning:** In HEVC and later codecs, the largest coding block, recursively split into smaller units as needed.
**Usage:** "Larger CTUs in HEVC are a big reason it beats H.264 on 4K."
**Related:** macroblock, quadtree, block partitioning

### block partitioning
**Meaning:** Splitting a picture into blocks of varying sizes so flat areas use large blocks and detail uses small ones.
**Usage:** "Adaptive partitioning lets the encoder spend bits only where detail exists."
**Related:** CTU, quadtree, AV1 partition

### motion estimation
**Meaning:** Searching reference frames for blocks that match the current block, storing motion vectors instead of pixel data.
**Usage:** "Motion estimation is usually the most expensive part of encoding."
**Related:** motion vector, motion compensation, inter prediction

### motion vector
**Meaning:** A displacement pointing from a current block to its best match in a reference frame.
**Usage:** "A zero motion vector means that part of the scene barely moved."
**Related:** motion estimation, motion compensation

### motion compensation
**Meaning:** Predicting a block by copying pixels from a reference frame at the motion vector offset.
**Usage:** "Compensation failures show up as ghosting around fast movement."
**Related:** motion estimation, residual

### residual
**Meaning:** The difference between the actual block and its prediction, which is transformed and coded.
**Usage:** "If prediction is good, the residual is tiny and cheap to encode."
**Related:** motion compensation, transform, quantization

### transform coding
**Meaning:** Converting residual pixels in the frequency domain (e.g. DCT) so energy concentrates into few coefficients.
**Usage:** "Transform coding is why flat areas compress to almost nothing."
**Related:** DCT, quantization, entropy coding

### DCT (discrete cosine transform)
**Meaning:** The frequency transform at the heart of JPEG and most video codecs, separating smooth structure from detail.
**Usage:** "Quantizing DCT coefficients is where the visible loss is decided."
**Related:** transform coding, quantization, wavelet

### quantization
**Meaning:** Rounding transform coefficients to fewer distinct values, the main lossy step where quality and bitrate are traded.
**Usage:** "Raise quantization and the file shrinks, but blocking artifacts appear."
**Related:** quantizer parameter, QP, DCT

### quantizer parameter (QP)
**Meaning:** A codec control where higher values quantize more coarsely, producing lower bitrate and lower quality.
**Usage:** "Sweep QP from 28 to 38 and compare VMAF before picking a default."
**Related:** quantization, CQP, rate control

### entropy coding
**Meaning:** The final lossless stage that assigns shorter codes to more probable symbols, such as CABAC or Huffman coding.
**Usage:** "Entropy coding squeezes out the last 10-15% with zero quality loss."
**Related:** CABAC, CAVLC, Huffman coding

### CABAC (context-adaptive binary arithmetic coding)
**Meaning:** H.264/HEVC's arithmetic entropy coder that adapts probabilities by context, beating simpler table-based codes.
**Usage:** "CABAC costs CPU compared to CAVLC but saves noticeable bitrate."
**Related:** entropy coding, CAVLC

### CAVLC (context-adaptive variable-length coding)
**Meaning:** H.264's faster table-based entropy mode, trading a small bitrate penalty for lower complexity.
**Usage:** "Use CAVLC only on constrained hardware; CABAC is the default."
**Related:** CABAC, entropy coding

### rate control
**Meaning:** Encoder logic that spends the available bitrate budget across frames to hit a target size or bandwidth.
**Usage:** "Bad rate control is why sports encodes pulse between blurry and sharp."
**Related:** CBR, VBR, bitrate budget

### CBR (constant bitrate)
**Meaning:** Encoding that holds bitrate nearly steady over time, suiting broadcast pipes and strict channel limits.
**Usage:** "The satellite transponder needs CBR, so peaks are clipped by the buffer."
**Related:** VBR, rate control, VBV buffer

### VBR (variable bitrate)
**Meaning:** Encoding that lets bitrate float with scene complexity, giving better average quality for a target size.
**Usage:** "VBR two-pass is the right call for file-based VOD delivery."
**Related:** CBR, CRF, two-pass encoding

### capped VBR (constrained VBR)
**Meaning:** Variable bitrate with a maximum ceiling, combining quality efficiency with a peak bandwidth guarantee.
**Usage:** "Set capped VBR for live: efficient normally, never over the channel cap."
**Related:** VBR, CBR, peak bitrate

### CRF (constant rate factor)
**Meaning:** In x264/x265-style encoders, a quality-based mode that aims for constant perceptual quality rather than constant bitrate.
**Usage:** "CRF 23 is our starting point; then we check the resulting bitrates."
**Related:** CQP, QP, VBR

### CQP (constant quantization parameter)
**Meaning:** Encoding with a fixed quantizer for every frame, giving uniform quality steps but unpredictable bitrate.
**Usage:** "CQP is simple for tests, but useless when you must hit a delivery bitrate."
**Related:** QP, CRF, rate control

### bitrate (bit rate)
**Meaning:** The amount of coded data per second, usually expressed in bits per second or megabits per second.
**Usage:** "That ladder rung at 8 Mbps is really for wired 4K viewers."
**Related:** bandwidth, throughput, ladder

### target bitrate
**Meaning:** The average bitrate an encode is instructed to meet over a whole title or segment run.
**Usage:** "Two-pass encoding actually hits the target bitrate closely."
**Related:** rate control, VBR

### peak bitrate
**Meaning:** The highest short-term bitrate an encoder may emit, constrained by buffer and network limits.
**Usage:** "Watch peak bitrate, not just average, when sizing a live channel."
**Related:** VBV buffer, muxrate

### VBV buffer (video buffering verifier)
**Meaning:** A hypothetical decoder buffer whose occupancy limits how bursty an encoded stream may be.
**Usage:** "If VBV underflows, the decoder starves and frames drop."
**Related:** HRD, buffer model, peak bitrate

### HRD (hypothetical reference decoder)
**Meaning:** The formal buffer model in codec standards defining legal bitstream timing and buffering.
**Usage:** "Broadcast compliance checks are basically HRD simulations."
**Related:** VBV buffer, compliance

### psychovisual optimization
**Meaning:** Encoder tweaks that preserve detail the eye notices and sacrifice detail it does not, at equal bitrate.
**Usage:** "Psychovisual tuning buys perceived quality without spending an extra megabit."
**Related:** perceptual quality, rate control

### denoising (pre-filter)
**Meaning:** Removing sensor noise before encoding so the encoder wastes no bits on random detail.
**Usage:** "A light denoise before encoding cleaned up the low-light footage a lot."
**Related:** film grain, preprocessing, encoder tuning

### deblocking filter
**Meaning:** An in-loop filter in modern codecs that smooths block boundaries introduced by quantization.
**Usage:** "The deblocking filter is invisible until you turn it off and see squares."
**Related:** SAO, loop filter

### SAO (sample adaptive offset)
**Meaning:** An HEVC in-loop step that offsets samples by category to correct systematic prediction errors.
**Usage:** "SAO is a small HEVC tool with a measurable quality payoff."
**Related:** deblocking filter, loop filter

### film grain synthesis
**Meaning:** An AV1 tool that removes grain before encoding and regenerates statistically similar grain at decode.
**Usage:** "Film grain synthesis is why AV1 handles old movies so much better."
**Related:** AV1, denoising

### intra refresh
**Meaning:** Gradually refreshing a column of blocks with intra coding over successive frames instead of periodic keyframes.
**Usage:** "Intra refresh gives smooth error recovery without keyframe bitrate spikes."
**Related:** I-frame, recovery point SEI

### reference frame
**Meaning:** A previously decoded picture stored in the decoded picture buffer and used for prediction.
**Usage:** "Long-term reference frames help on static surveillance shots."
**Related:** decoded picture buffer, B-frame

### decoded picture buffer (DPB)
**Meaning:** Decoder memory holding reference pictures available for inter prediction.
**Usage:** "DPB size is a level constraint that limits how many references an encoder can use."
**Related:** reference frame, level

### slice
**Meaning:** A independently decodable portion of a picture, useful for parallelism and error resilience.
**Usage:** "Sliced encoding lets each core handle a band of the frame."
**Related:** tile, wavefront parallel processing

### tile
**Meaning:** A rectangular region of a picture coded independently, enabling parallel encoding and region-based streaming.
**Usage:** "Tiles let us parallelise 4K encodes across cores cleanly."
**Related:** slice, wavefront parallel processing

### wavefront parallel processing (WPP)
**Meaning:** HEVC parallelism where block rows are coded with a slight lag so cores work concurrently.
**Usage:** "WPP gives us multicore speed without the bitrate hit of tiles."
**Related:** tile, slice

### entropy slice / dependent slice
**Meaning:** Slice variants that share prediction context with neighbours while remaining partly independent for parallelism.
**Usage:** "Dependent slices keep most of the compression and still parallelise well."
**Related:** slice, CABAC

### screen content coding
**Meaning:** Codec tools optimised for text, graphics and sharp edges rather than natural camera video.
**Usage:** "Screen content tools matter for remote desktop and coding screencasts."
**Related:** AV1, palette mode

### palette mode
**Meaning:** A coding mode for screen content that codes colours by index into a small palette.
**Usage:** "Palette mode crushes slide decks and UI captures beautifully."
**Related:** screen content coding, intra block copy

### intra block copy (intra BC)
**Meaning:** Prediction from elsewhere in the same picture, powerful for repeated UI elements and text.
**Usage:** "Intra BC is why AV1 and HEVC screen content look so clean."
**Related:** palette mode, screen content coding

### AAC (Advanced Audio Coding)
**Meaning:** The dominant lossy audio codec for streaming, succeeding MP3 with better quality at low bitrates and multi-channel support.
**Usage:** "AAC at 128 kbps stereo is our default non-dialogue profile."
**Related:** Opus, MP3, audio ladder

### Opus
**Meaning:** A low-latency, royalty-free audio codec excelling at speech in WebRTC and variable networks.
**Usage:** "Opus adapts from music down to intelligible speech as the network drops."
**Related:** AAC, WebRTC audio, FEC

### MP3 (MPEG-1 Audio Layer III)
**Meaning:** The original mainstream lossy audio codec, largely superseded by AAC and Opus for streaming.
**Usage:** "MP3 only shows up now for legacy podcast compatibility."
**Related:** AAC, Opus

### FLAC (Free Lossless Audio Codec)
**Meaning:** A lossless audio codec compressing CD-quality audio roughly in half without any quality loss.
**Usage:** "Ship FLAC in the master package; derive AAC and Opus from it."
**Related:** lossless compression, ALAC

### audio bitrate
**Meaning:** The coded size of an audio track per second, typically tens to hundreds of kilobits for stereo streaming.
**Usage:** "At low video rungs, audio bitrate is half the total budget."
**Related:** bitrate, audio ladder

### channel-based audio
**Meaning:** Audio identified by fixed speaker channels such as 5.1 surround, as opposed to object-based spatial formats.
**Usage:** "Our 5.1 AAC rung is channel-based audio in a standard layout."
**Related:** object-based audio, Dolby Atmos, 5.1 surround

### sampling rate
**Meaning:** How many times per second audio is sampled, commonly 48 kHz for video production.
**Usage:** "Keep everything at 48 kHz unless a deliverable spec says otherwise."
**Related:** sample depth, resampling

### bit depth (audio)
**Meaning:** The resolution of each audio sample, with 16-bit standard for distribution and 24-bit for production.
**Usage:** "Record at 24-bit so you have headroom to master later."
**Related:** sampling rate, dynamic range

### perceptual quality
**Meaning:** How good media looks or sounds to viewers, as opposed to raw signal fidelity numbers.
**Usage:** "Optimise for perceptual quality, then verify with viewers, not just PSNR."
**Related:** psychovisual optimization, VMAF

### PSNR (peak signal-to-noise ratio)
**Meaning:** A simple mathematical fidelity metric comparing encoded output to a reference, useful but weakly aligned with perception.
**Usage:** "PSNR said they were equal; viewers strongly preferred the other encode."
**Related:** VMAF, SSIM, perceptual quality

### SSIM (structural similarity index)
**Meaning:** A perceptual-adjacent metric comparing luminance, contrast and structure rather than raw pixel error.
**Usage:** "SSIM is a better quick check than PSNR, but still not a viewer."
**Related:** PSNR, VMAF

### VMAF (video multimethod assessment fusion)
**Meaning:** A machine-learned quality metric trained on human ratings, widely used to compare encodes and build ladders.
**Usage:** "We set the ladder rungs where VMAF gains flatten out."
**Related:** PSNR, SSIM, quality metric

### encoder preset (speed preset)
**Meaning:** A bundled trade-off between encoding speed and compression efficiency, from ultrafast to veryslow.
**Usage:** "Drop the preset one notch and measure whether the bitrate saving is worth the time."
**Related:** software encoding, hardware encoding, compute cost

### tune (encoder tuning)
**Meaning:** Preset adjustments targeting a content type such as film, animation, or fast-action sports.
**Usage:** "The animation tune fixes those flat-colour banding problems."
**Related:** psychovisual optimization, preset

### chroma subsampling
**Meaning:** Storing colour at lower resolution than luma because vision is less sensitive to colour detail. Common formats are 4:4:4 (full colour), 4:2:2 and 4:2:0.
**Usage:** "4:2:0 subsampling is why red text on black looks fuzzy."
**Related:** 4:2:0, chroma, colour resolution

### 4:2:0 (chroma subsampling format)
**Meaning:** The dominant format where chroma is sampled at half width and half height of luma.
**Usage:** "Almost every streaming device expects 4:2:0 video."
**Related:** 4:2:2, 4:4:4, chroma subsampling

### 10-bit video
**Meaning:** Video with 1024 levels per channel instead of 256, reducing banding in gradients and HDR.
**Usage:** "Encode HDR in 10-bit or the sky will band visibly."
**Related:** bit depth, HDR, banding

### banding
**Meaning:** Visible contour steps in smooth gradients caused by too few code values or aggressive quantization.
**Usage:** "That dark sky scene banded badly at the lower ladder rungs."
**Related:** quantization, dithering, 10-bit video

### dithering
**Meaning:** Adding tiny noise before quantization to break up banding steps into an unnoticeable texture.
**Usage:** "Proper dithering hides banding better than extra bitrate."
**Related:** banding, quantization

### artifact (compression artifact)
**Meaning:** A visible or audible error introduced by lossy compression, such as blocking, ringing or mosquito noise.
**Usage:** "Confetti scenes expose mosquito artifacts around every edge."
**Related:** blocking, ringing, quantization

### blocking artifact
**Meaning:** Square block boundaries visible when quantization is too coarse for a smooth area.
**Usage:** "Blocking around the presenter's face means that rung is too low."
**Related:** artifact, quantization, deblocking filter

### ringing artifact
**Meaning:** False ripples near sharp edges caused by transform coefficient truncation.
**Usage:** "Credits and subtitles are where ringing shows up first."
**Related:** artifact, transform coding

### mosquito noise
**Meaning:** Unstable noise around moving edges where the encoder cannot decide details frame to frame.
**Usage:** "Water and confetti are mosquito-noise machines at low bitrates."
**Related:** artifact, psychovisual optimization

### mezzanine codec
**Meaning:** A high-quality intra-only intermediate codec used for editing and transcoding generations.
**Usage:** "Deliver a mezzanine file so future encodes do not cascade generational loss."
**Related:** lossless compression, intermediate codec, ProRes

### ProRes (Apple ProRes)
**Meaning:** Apple's variable intra-frame mezzanine codec family used throughout professional production.
**Usage:** "ProRes 422 HQ is our standard mezzanine for archive."
**Related:** mezzanine codec, DNxHR, intra-only codec

### DNxHR
**Meaning:** Avid's mezzanine codec family for production and archive workflows.
**Usage:** "DNxHR SQ balances size and quality nicely for editorial."
**Related:** ProRes, mezzanine codec

### intra-only codec
**Meaning:** A codec where every frame is coded independently, trading size for editability and resilience.
**Usage:** "Intra-only intermediates make frame-accurate cutting trivial."
**Related:** ProRes, DNxHR, mezzanine codec

### codec licensing
**Meaning:** Patent royalties and licence terms that can apply to codecs such as HEVC, influencing format choices.
**Usage:** "Licensing cost is part of why AV1 keeps winning green-field projects."
**Related:** royalty-free codec, patent pool

### royalty-free codec
**Meaning:** A codec available without per-unit patent royalties, typically governed by an open alliance.
**Usage:** "VP9 and AV1 became defaults partly because they are royalty-free."
**Related:** AV1, VP9, codec licensing

### patent pool
**Meaning:** A shared licensing arrangement where one entity licenses a bundle of codec patents.
**Usage:** "HEVC's fragmented patent pools complicate budgeting."
**Related:** codec licensing, royalty-free codec

### decoder capability
**Meaning:** The profiles, levels and features a device can decode in hardware or software.
**Usage:** "Never ship a profile the decoder capability data says is rare."
**Related:** profile, level, device compatibility

### hardware decoder
**Meaning:** Dedicated silicon in a device that decodes video efficiently without draining battery or CPU.
**Usage:** "If it is not hardware-decoded, the phone gets hot and throttles."
**Related:** hardware encoding, software decoding

### SAR (storage aspect ratio) / display aspect ratio
**Meaning:** The pixel grid's stored shape versus the shape it must be displayed at, via pixel aspect ratio.
**Usage:** "Confusing SAR and DAR is how everything ends up stretched."
**Related:** pixel aspect ratio, anamorphic video

### pixel aspect ratio (PAR)
**Meaning:** The width-to-height ratio of a single pixel, non-square in legacy broadcast formats.
**Usage:** "Apply PAR on playout or the anamorphic master looks wrong."
**Related:** SAR, display aspect ratio

### macroblock tree (MB-tree)
**Meaning:** Encoder analysis propagating future-frame complexity backwards to allocate bits smarter.
**Usage:** "MB-tree is why x264 handles scene changes gracefully at low bitrate."
**Related:** rate control, lookahead

### lookahead
**Meaning:** Encoder analysis of future frames before committing bits, improving rate-control and scene decisions.
**Usage:** "More lookahead means better quality and a slower encode."
**Related:** MB-tree, two-pass encoding

### open GOP
**Meaning:** A GOP whose leading B-frames reference the previous GOP, improving compression but complicating splicing.
**Usage:** "Open GOPs save bits but break naive segment splicing."
**Related:** GOP, closed GOP, splicing

### closed GOP
**Meaning:** A GOP where no frame references outside it, making each segment independently decodable.
**Usage:** "Use closed GOPs at every segment boundary for clean switching."
**Related:** open GOP, GOP, segment

### hierarchical B-frames
**Meaning:** B-frames arranged in quality layers so lower layers serve as references for higher ones.
**Usage:** "Hierarchical B-frames give better compression for the same reference count."
**Related:** B-frame, temporal scalability

### temporal scalability
**Meaning:** Structuring frames so dropping higher temporal layers still yields a coherent lower-frame-rate picture.
**Usage:** "Temporal scalability lets decoders shed frames gracefully under load."
**Related:** hierarchical B-frames, SVC

### weighted prediction
**Meaning:** Predicting frames with brightness offsets or scaling, helping fades and lighting changes.
**Usage:** "Weighted prediction tames that strobing concert lighting nicely."
**Related:** inter prediction, fade handling

### adaptive quantization (AQ)
**Meaning:** Varying quantization strength within a frame so visually important areas get more bits.
**Usage:** "AQ rescues faces in dark scenes without raising overall bitrate much."
**Related:** quantization, psychovisual optimization

### trellis quantization
**Meaning:** Searching combinations of coefficient levels for the best rate-distortion trade-off.
**Usage:** "Trellis costs encode time but noticeably cleans up low-bitrate rungs."
**Related:** quantization, rate-distortion optimization

### rate-distortion optimization (RDO)
**Meaning:** Choosing coding decisions that minimise distortion for a given bit cost, the core encoder optimisation.
**Usage:** "Better RDO is most of what separates a good encoder from a fast one."
**Related:** trellis quantization, encoder preset

### error resilience
**Meaning:** Features letting a stream recover from packet loss without long-lasting corruption.
**Usage:** "Broadcast links demand error resilience tools turned on."
**Related:** intra refresh, slice, FEC

### SEI message (supplemental enhancement information)
**Meaning:** Metadata carried in the bitstream for display, mastering, or recovery signalling beyond core video data.
**Usage:** "The SEI carries the HDR mastering display metadata to the TV."
**Related:** mastering display metadata, bitstream metadata
