# Capture and Production

### capture card
**Meaning:** Hardware ingesting HDMI/SDI video into a computer for recording, streaming or monitoring.
**Usage:** "The capture card is why the camera looks better than the webcam."
**Related:** HDMI capture, SDI, ingest

### HDMI capture
**Meaning:** Ingesting an HDMI signal into a host via USB/PCIe capture hardware.
**Usage:** "HDMI capture adds a frame; budget it in live latency."
**Related:** capture card, latency

### SDI (serial digital interface)
**Meaning:** The professional broadcast cabling standard carrying uncompressed video and embedded audio over coax.
**Usage:** "SDI runs through the whole facility; HDMI is for endpoints."
**Related:** 3G-SDI, 12G-SDI, embedded audio

### 3G-SDI / 12G-SDI
**Meaning:** SDI generations carrying HD 1080p60 and 4K60 respectively over single coax links.
**Usage:** "12G-SDI simplified the 4K truck wiring enormously."
**Related:** SDI, bandwidth

### camera pipeline (sensor to output)
**Meaning:** The chain from sensor readout through ISP processing to encoded or SDI output.
**Usage:** "Every camera pipeline stage is a place colour can go wrong."
**Related:** ISP, colour processing

### image signal processor (ISP)
**Meaning:** Camera hardware/software performing demosaicing, noise reduction, tone mapping and sharpening.
**Usage:** "The ISP decides more of the final look than the lens does."
**Related:** demosaicing, tone mapping

### demosaicing (debayering)
**Meaning:** Reconstructing full-colour pixels from a Bayer-filtered sensor's single-channel samples.
**Usage:** "Bad demosaicing fringes every high-contrast edge."
**Related:** Bayer pattern, ISP

### Bayer pattern
**Meaning:** The RGGB colour-filter mosaic on most sensors, source of the demosaicing problem.
**Usage:** "Bayer sensors are why raw frames need debayering at all."
**Related:** demosaicing, sensor

### RAW video / camera RAW
**Meaning:** Minimally processed sensor data preserving maximum latitude for post-production.
**Usage:** "RAW gives the colourist room; the encoder gets the leftovers."
**Related:** mezzanine codec, ProRes RAW

### log recording (log profile)
**Meaning:** A flat, low-contrast gamma preserving dynamic range for later grading.
**Usage:** "Log looks washed out on set; trust the LUT preview, not your eyes."
**Related:** LUT, gamma, HDR

### LUT (look-up table, colour)
**Meaning:** A mapping from log/camera colours to a display-ready look, applied for monitoring or finishing.
**Usage:** "The LUT on the monitor is a preview; the grade uses the RAW."
**Related:** log recording, colour grading

### colour grading
**Meaning:** Deliberately shaping colour and tone of finished picture for look and consistency.
**Usage:** "Grading fixes the camera mismatch more than any encoder setting."
**Related:** LUT, colour spaces

### white balance
**Meaning:** Neutralising the colour cast of the illuminant so whites render white.
**Usage:** "Mixed lighting makes white balance a compromise, not a setting."
**Related:** colour temperature

### colour temperature (Kelvin)
**Meaning:** The warmth/coolness measure of light in Kelvin, e.g. 3200K tungsten vs 5600K daylight.
**Usage:** "Set colour temperature per light source or skin tones drift."
**Related:** white balance

### exposure (aperture/shutter/ISO triangle)
**Meaning:** Image brightness governed jointly by aperture, shutter speed and sensor gain (ISO).
**Usage:** "Stop down for depth, but watch shutter speed on fast action."
**Related:** ISO, shutter angle

### shutter angle
**Meaning:** Shutter exposure expressed as a fraction of frame time, standardised at 180 degrees for filmic motion blur.
**Usage:** "A 180-degree shutter angle gives natural motion blur at 24p."
**Related:** frame rate, motion blur

### ISO / gain (camera)
**Meaning:** Sensor/electronic amplification trading brightness against noise.
**Usage:** "Pushing ISO buys light and pays in grain the encoder then fights."
**Related:** noise, denoising

### dynamic range (camera/scene)
**Meaning:** The ratio between brightest and darkest detail simultaneously captured.
**Usage:** "High dynamic range scenes need log or HDR pipelines to survive."
**Related:** HDR, log recording

### BT.709 (Rec. 709)
**Meaning:** The HD colour space defining primaries, transfer (gamma ~2.4/ BT.1886) and luma coefficients for SDR HD.
**Usage:** "BT.709 is the default assumption for SDR HD delivery."
**Related:** BT.2020, BT.601, colour space

### BT.2020 (Rec. 2020)
**Meaning:** The UHD colour space with wider (P3-like-plus) primaries used for HDR and 4K.
**Usage:** "BT.2020 primaries carry the HDR gamut your TV advertises."
**Related:** BT.709, P3, HDR

### BT.601 (Rec. 601)
**Meaning:** The legacy SD colour space still encountered in archival and broadcast conversions.
**Usage:** "BT.601 conversions on SD archives shift reds if matrices mismatch."
**Related:** BT.709, colour conversion

### colour space (generic)
**Meaning:** A defined colour model with primaries, white point and transfer function, e.g. sRGB, P3, BT.2020.
**Usage:** "State the colour space or 'red' means nothing between teams."
**Related:** BT.709, BT.2020, P3

### Display P3
**Meaning:** Apple's wide-gamut sRGB-relative space used on modern phones and laptops.
**Usage:** "Display P3 photos look oversaturated when forced into BT.709."
**Related:** sRGB, BT.2020

### sRGB
**Meaning:** The standard IEC colour space for screens and web images with gamma 2.2 transfer.
**Usage:** "sRGB is the safe SDR assumption for web thumbnails."
**Related:** Display P3, BT.709

### transfer function (EOTF/OETF)
**Meaning:** The nonlinear encoding/decoding of light intensity, e.g. gamma, PQ and HLG curves.
**Usage:** "Mismatched transfer functions wash out every midtone."
**Related:** gamma, PQ, HLG

### gamma correction
**Meaning:** Applying a power curve to match perceived brightness to linear light values.
**Usage:** "Gamma correction allocates more codes to shadows where eyes care."
**Related:** transfer function, BT.1886

### BT.1886
**Meaning:** The BT.709 EOTF standard matching CRT-like display gamma for SDR mastering.
**Usage:** "Master SDR to BT.1886 and HDR to PQ on the same timeline carefully."
**Related:** BT.709, PQ

### HDR (high dynamic range)
**Meaning:** Video with simultaneous bright highlights, deep shadows and wide colour beyond SDR.
**Usage:** "HDR is mastered to a nit peak, not just 'brighter SDR'."
**Related:** PQ, HLG, Dolby Vision

### PQ (perceptual quantizer, ST 2084)
**Meaning:** The absolute-luminance transfer function up to 10,000 nits used by HDR10/Dolby Vision.
**Usage:** "PQ encodes absolute nits, so displays tone-map to their peak."
**Related:** HDR, HLG, mastering

### HLG (hybrid log-gamma)
**Meaning:** A broadcast HDR system backward-compatible with SDR, scaling by display via OETF inverse.
**Usage:** "HLG lets one feed serve SDR and HDR TVs."
**Related:** PQ, HDR broadcast

### HDR10 (and HDR10+)
**Meaning:** Static-metadata HDR (HDR10) or dynamic-metadata-enhanced (HDR10+) formats based on PQ/BT.2020.
**Usage:** "HDR10+ adapts tone mapping scene by scene; HDR10 is one curve."
**Related:** PQ, dynamic metadata

### Dolby Vision
**Meaning:** Dolby's HDR system with dynamic metadata and optional profile layers for exact display mapping.
**Usage:** "Dolby Vision profile 5/8 choices affect every TV platform."
**Related:** HDR10+, dynamic metadata, FEL/BL

### Dolby Vision FEL/BL (full enhancement layer / base layer)
**Meaning:** Dolby Vision's optional full-resolution enhancement layer over a base HDR10-compatible layer.
**Usage:** "Dropping the FEL saves bits; the base layer still plays everywhere."
**Related:** Dolby Vision, enhancement layer

### mastering display metadata (MDM)
**Meaning:** Metadata describing the mastering display's peak luminance and colour volume for tone mapping.
**Usage:** "Wrong mastering display metadata makes TVs mis-map every five per cent."
**Related:** SEI message, HDR10

### tone mapping
**Meaning:** Compressing HDR brightness/colour into a display's smaller capabilities intelligibly.
**Usage:** "Tone mapping decides whether highlights clip or roll off gracefully."
**Related:** PQ, HLG, dynamic metadata

### dynamic metadata (HDR)
**Meaning:** Per-scene or per-frame HDR parameters letting displays adapt mapping over time.
**Usage:** "Dynamic metadata is why HDR10+ looks better than HDR10 on cheap TVs."
**Related:** HDR10+, Dolby Vision

### chroma subsampling (production quality)
**Meaning:** Reducing colour resolution (4:2:0, 4:2:2, 4:4:4) at capture/editing stages with quality consequences.
**Usage:** "Chroma-keying in 4:2:0 is misery; shoot 4:2:2 for effects."
**Related:** 4:2:2, 4:4:4, keying

### 4:2:2 chroma subsampling
**Meaning:** Half horizontal chroma resolution only, the broadcast production standard.
**Usage:** "4:2:2 is plenty for broadcast; 4:2:0 is for delivery."
**Related:** 4:2:0, chroma subsampling

### 4:4:4 (no subsampling)
**Meaning:** Full resolution for luma and both chromas, used for graphics, VFX and some contribution.
**Usage:** "Text graphics want 4:4:4 all the way to the encoder."
**Related:** chroma subsampling, graphics

### chroma keying (green screen)
**Meaning:** Extracting a subject against a solid colour backdrop for compositing.
**Usage:** "Chroma keying lives or dies on clean, evenly lit backing."
**Related:** 4:2:2, spill suppression

### spill suppression
**Meaning:** Removing green/blue colour spill cast onto subjects during keying.
**Usage:** "Spill suppression rescues hair edges the keyer would eat."
**Related:** chroma keying

### frame sync / genlock
**Meaning:** Locking sources to a common reference so switching is glitch-free.
**Usage:** "Genlock the cameras or the switcher tears every transition."
**Related:** reference signal, house sync

### house sync / blackburst / tri-level sync
**Meaning:** Facility reference signals aligning all equipment timing.
**Usage:** "House sync failures show as rolling bars across every source."
**Related:** genlock

### timecode
**Meaning:** Frame-accurate time addressing (HH:MM:SS:FF) identifying each frame in production.
**Usage:** "Timecode is how edits, captions and automation find the same frame."
**Related:** timestamps, drop-frame

### drop-frame timecode
**Meaning:** NTSC timecode skipping frame numbers to keep clock time aligned with real time at 29.97 fps.
**Usage:** "Drop-frame numbering confuses everyone once; document it."
**Related:** timecode, 29.97

### 23.976 / 29.97 / 59.94 (fractional rates)
**Meaning:** NTSC-derived rates slightly below integers (24000/1001 etc.) for colour compatibility history.
**Usage:** "23.976 vs 24 is a real distinction in subtitle timing."
**Related:** frame rates, pulldown

### audio sampling (production)
**Meaning:** Digital capture rate, standard 48 kHz in video production, 96 kHz in music production.
**Usage:** "48 kHz everywhere avoids resampling artefacts in timelines."
**Related:** sampling rate, bit depth

### embedded audio (in SDI/HDMI)
**Meaning:** Audio channels carried inside the video interface signal rather than separate cables.
**Usage:** "Embedded audio died with the bad cable; check the SDI embedder first."
**Related:** SDI, HDMI

### audio mixing (production sense)
**Meaning:** Balancing dialogue, music and effects levels and pans into the programme mix.
**Usage:** "Mixing dialogue intelligibility matters more than music loudness."
**Related:** mastering, loudness

### dialogue intelligibility
**Meaning:** Clarity of spoken words against music/effects, the primary broadcast audio goal.
**Usage:** "Dialogue intelligibility complaints mean the mix, not the codec."
**Related:** mixing, loudness normalisation

### mastering (audio)
**Meaning:** Final loudness, limiting and encoding preparation of the finished mix for a distribution target.
**Usage:** "Mastering to -14 LUFS for streaming is not mixing; it is delivery prep."
**Related:** LUFS, true peak, loudness normalisation

### loudness (LUFS/LKFS)
**Meaning:** Perceptual loudness measured in LUFS integrated over programme segments.
**Usage:** "Target loudness differs: broadcast -23 LUFS, streaming about -14 to -16."
**Related:** EBU R128, CALM Act

### true peak
**Meaning:** The highest inter-sample peak level, capped (e.g. -1 dBTP) to prevent clipping after encoding.
**Usage:** "True peak -1 dBTP leaves headroom codecs will otherwise eat."
**Related:** loudness, limiting

### limiter (audio)
**Meaning:** A dynamics processor capping peaks with minimal distortion for delivery compliance.
**Usage:** "The limiter is not a loudness tool; the meter after it is."
**Related:** true peak, compression (audio)

### dynamic range compression (audio)
**Meaning:** Reducing level variation so quiet parts remain audible on small speakers and noisy rooms.
**Usage:** "Dynamic range compression for phones is different from cinema mixes."
**Related:** limiter, loudness

### surround / immersive mixing (5.1, Atmos concepts generically)
**Meaning:** Multi-speaker/object mixing where placement is part of the mix, with fold-downs for stereo.
**Usage:** "Check the stereo fold-down; most viewers hear exactly that."
**Related:** object-based audio, Dolby Atmos

### object-based audio
**Meaning:** Audio described as objects with positions rendered to the playback system, e.g. Atmos/ MPEG-H concepts.
**Usage:** "Object-based audio renders the same mix to soundbar or cinema."
**Related:** channel-based audio, immersive mixing

### binaural audio
**Meaning:** Two-channel audio capturing/set up for headphone spatial perception.
**Usage:** "Binaural renders explode the mix budget for headphone-first releases."
**Related:** spatial audio, object-based audio

### lip-sync measurement (production)
**Meaning:** Measuring audio-video offset in frames/milleseconds against tolerance standards.
**Usage:** "Lip-sync measurement at QC catches offsets humans argue about later."
**Related:** PTS, synchronisation

### audio clock / word clock
**Meaning:** The master sample clock synchronising digital audio devices in a facility.
**Usage:** "Word clock drift is the silent killer of long recordings."
**Related:** sync, sample rate

### video wall / multiviewer
**Meaning:** Tiled monitoring of many sources simultaneously in control rooms.
**Usage:** "The multiviewer is where operators spot failures before viewers do."
**Related:** monitoring, QC

### waveform monitor / vectorscope
**Meaning:** Instruments measuring luma/chroma levels and colour phase/gamut for broadcast compliance.
**Usage:** "Waveform says legal; eyes say pretty. You need both."
**Related:** legal range, scopes

### legal range (broadcast legal)
**Meaning:** Signal levels within broadcast-specified limits (16-235 luma, 16-240 chroma) avoiding clipping/overshoot.
**Usage:** "Legal range violations get rejected at the playout QC gate."
**Related:** signal range, waveform monitor

### safe area / title safe
**Meaning:** Margins guaranteeing graphics survive overscan and cropping on varied displays.
**Usage:** "Keep text inside title-safe or older TVs crop your lower-third."
**Related:** overscan, graphics

### overscan
**Meaning:** Displays showing slightly less than the full frame, cropping edges.
**Usage:** "Overscan is why logos never sit at the very edge."
**Related:** safe area

### letterbox / pillarbox
**Meaning:** Black bars fitting one aspect ratio inside another display frame.
**Usage:** "Pillarboxing 4:3 archive inside 16:9 wastes a third of the screen."
**Related:** aspect ratio, burn-in

### aspect ratio (display)
**Meaning:** Width-to-height shape of the displayed picture, e.g. 16:9, 2.39:1 cinema.
**Usage:** "Aspect ratio metadata is where stretched faces are born."
**Related:** SAR, pillarbox

### anamorphic capture
**Meaning:** Squeezing wide images onto the sensor with anamorphic lenses, unsqueezed for display.
**Usage:** "Anamorphic footage risks everything on correct desqueeze metadata."
**Related:** pixel aspect ratio, desqueeze

### desqueeze
**Meaning:** Horizontally expanding anamorphic images by the squeeze factor for correct proportions.
**Usage:** "Forget the desqueeze and actors turn into pool noodles."
**Related:** anamorphic capture

### tally (camera tally light)
**Meaning:** The on-air indicator showing which camera feeds the switched output.
**Usage:** "Tally discipline prevents presenting to the wrong camera live."
**Related:** switching, production gallery

### gallery / control room (production)
**Meaning:** The technical directing space switching cameras, graphics and playback for a show.
**Usage:** "The gallery calls the show; the encoder just transmits it."
**Related:** vision mixing, switching

### vision mixing (switching)
**Meaning:** Cutting/mixing between sources on the production switcher.
**Usage:** "Vision mixing timing decides whether transitions feel live or late."
**Related:** transition, switcher

### switcher transition (cut/mix/wipe)
**Meaning:** How the output moves between sources: hard cut, dissolve mix, or wipe effect.
**Usage:** "A clean cut beats a fancy wipe on news; pace decides."
**Related:** vision mixing

### lower third (graphic)
**Meaning:** On-screen text banners in the lower frame identifying people/topics.
**Usage:** "Lower thirds are why safe-area discipline exists."
**Related:** safe area, graphics

### graphics insertion (CG)
**Meaning:** Overlaying generated text/scores/bugs onto live pictures.
**Usage:** "Graphics insertion latency shows instantly on sports scores."
**Related:** lower third, CG

### replay / EVS-style server (generic instant replay)
**Meaning:** Production servers recording multiple angles for instant replay and highlights.
**Usage:** "Instant replay servers are the heartbeat of live sports production."
**Related:** iso recording, multiviewer

### isolated recording (ISO feed)
**Meaning:** Recording each camera/source separately for post-production flexibility.
**Usage:** "ISO recordings let the edit rebuild the show after the live event."
**Related:** replay, recording

### multicam workflow
**Meaning:** Shooting/editing with several synchronised cameras covering one event.
**Usage:** "Multicam workflows sync by timecode and audio waveform."
**Related:** timecode, sync

### sync (production synchronisation)
**Meaning:** Keeping picture, sound and devices aligned to a common time reference.
**Usage:** "Multicam sync errors are found by waveform, not by watching."
**Related:** timecode, lip-sync measurement

### on-set monitoring (confidence monitoring)
**Meaning:** Checking the actual programme output signal as the audience chain sees it.
**Usage:** "Confidence monitoring catches encoder failures before viewers tweet."
**Related:** multiviewer, QC

### playout (production sense)
**Meaning:** Scheduled automated playback of programmes, ads and fillers to the transmission chain.
**Usage:** "Playout automation runs the channel; humans supervise exceptions."
**Related:** automation, transmission

### transmission chain
**Meaning:** The path from playout through encoding/muxing to broadcast or streaming distribution.
**Usage:** "Trace the transmission chain end-to-end before blaming the encoder."
**Related:** head-end, contribution

### production switcher / vision mixer (hardware)
**Meaning:** The console and processing selecting/mixing sources into the programme feed.
**Usage:** "The vision mixer hardware sets transition quality ceilings."
**Related:** vision mixing

### router (broadcast routing)
**Meaning:** Matrix systems routing any source to any destination in the facility.
**Usage:** "Broadcast routers make 'any source anywhere' a button press."
**Related:** SDI, facility

### fibre contribution (generic)
**Meaning:** Sending high-quality feeds between venues and facilities over fibre links.
**Usage:** "Fibre contribution beats satellite on latency and cost."
**Related:** contribution feed, SRT

### bonded cellular (generic live uplink)
**Meaning:** Aggregating multiple mobile links into one reliable live contribution feed.
**Usage:** "Bonded cellular put a live camera in places fibre cannot reach."
**Related:** contribution, encoding

### camera aiming / framing (production basics)
**Meaning:** Composition choices (headroom, thirds, look room) shaping the recorded picture.
**Usage:** "Headroom errors cannot be encoded away later."
**Related:** aspect ratio, safe area

### depth of field
**Meaning:** The zone of acceptable sharpness governed by aperture, focal length and sensor size.
**Usage:** "Shallow depth of field looks cinematic and focuses badly live."
**Related:** exposure, aperture

### rolling shutter
**Meaning:** CMOS readout exposing line-by-line, distorting fast motion and flashes.
**Usage:** "Rolling shutter turns spinning wheels into jelly."
**Related:** global shutter, sensor

### global shutter
**Meaning:** Sensors exposing the whole frame simultaneously, avoiding rolling artefacts.
**Usage:** "Global shutter costs money; sports pays it gladly."
**Related:** rolling shutter

### frame grab / still capture (production)
**Meaning:** Extracting a single high-quality frame for publicity, thumbnails or analysis.
**Usage:** "Frame grabs from the mezzanine beat screenshots every time."
**Related:** thumbnail, mezzanine codec

### thumbnail generation (capture stage)
**Meaning:** Selecting and rendering representative stills from video for catalogues and players.
**Usage:** "Thumbnail generation at ingest powers the whole browsing experience."
**Related:** storyboard, frame grab

