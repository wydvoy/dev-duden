# Capture and Production

### capture card
**Meaning:** Hardware ingesting HDMI/SDI video into a computer for recording, streaming or monitoring.
**Usage:** "The capture card is why the camera looks better than the webcam."
**Related:** HDMI capture, SDI, ingest
**Plain:** A capture card is hardware that takes a video signal from a camera or game console cable and feeds it into a computer to record, stream or watch.
**Simple:** A streamer plugs a game console into a small box. The box sends the game picture into the laptop so it can go live.

### HDMI capture
**Meaning:** Ingesting an HDMI signal into a host via USB/PCIe capture hardware.
**Usage:** "HDMI capture adds a frame; budget it in live latency."
**Related:** capture card, latency
**Plain:** HDMI capture takes the picture coming out of an HDMI cable and brings it into a computer through a small device. It can add a short delay.
**Simple:** A camera's video cable goes into a little box plugged into a laptop. The camera's view appears in a window on the laptop.

### SDI (serial digital interface)
**Meaning:** The professional broadcast cabling standard carrying uncompressed video and embedded audio over coax.
**Usage:** "SDI runs through the whole facility; HDMI is for endpoints."
**Related:** 3G-SDI, 12G-SDI, embedded audio
**Plain:** SDI is the professional cable standard used in TV studios. One coax cable carries uncompressed, full-quality video with the sound embedded in the same signal.
**Simple:** In a TV studio, one cable runs from each camera to the control room, carrying both picture and microphone sound.

### 3G-SDI / 12G-SDI
**Meaning:** SDI generations carrying HD 1080p60 and 4K60 respectively over single coax links.
**Usage:** "12G-SDI simplified the 4K truck wiring enormously."
**Related:** SDI, bandwidth
**Plain:** These are newer versions of SDI cables. The first carries full HD at smooth motion, the newer one carries 4K, each over a single cable.
**Simple:** A TV truck once needed four cables for one 4K camera's picture. The newer version carries the same picture down just one cable.

### camera pipeline (sensor to output)
**Meaning:** The chain from sensor readout through ISP processing to encoded or SDI output.
**Usage:** "Every camera pipeline stage is a place colour can go wrong."
**Related:** ISP, colour processing
**Plain:** A camera pipeline is the chain of steps from light hitting the sensor, through processing that cleans and colors the image, to the final video output.
**Simple:** Light hits the camera chip, the camera cleans and colors it, then shrinks it into a file. Each step changes how the picture looks.

### image signal processor (ISP)
**Meaning:** Camera hardware/software performing demosaicing, noise reduction, tone mapping and sharpening.
**Usage:** "The ISP decides more of the final look than the lens does."
**Related:** demosaicing, tone mapping
**Plain:** An image signal processor is the camera part that turns raw sensor readings into a picture. It fills in colors, removes noise, adjusts brightness and sharpens edges.
**Simple:** Two phones have the same lens, but one makes sunset photos look warm and crisp because its picture-cleaning chip works differently.

### demosaicing (debayering)
**Meaning:** Reconstructing full-colour pixels from a Bayer-filtered sensor's single-channel samples.
**Usage:** "Bad demosaicing fringes every high-contrast edge."
**Related:** Bayer pattern, ISP
**Plain:** Each spot on a camera sensor records only one color. Demosaicing estimates the two missing colors for every spot using its neighbors, producing full-color pixels.
**Simple:** A grid of dots shows only red, green or blue each. The camera guesses each dot's full color from the dots around it.

### Bayer pattern
**Meaning:** The RGGB colour-filter mosaic on most sensors, source of the demosaicing problem.
**Usage:** "Bayer sensors are why raw frames need debayering at all."
**Related:** demosaicing, sensor
**Plain:** Most camera sensors cover their light-catching spots with a repeating grid of tiny red, green and blue filters, with twice as many green. Each spot sees one color.
**Simple:** Picture a tiled floor: green, red, green, blue, repeating. Each tile only lets in its own color of light.

### RAW video / camera RAW
**Meaning:** Minimally processed sensor data preserving maximum latitude for post-production.
**Usage:** "RAW gives the colourist room; the encoder gets the leftovers."
**Related:** mezzanine codec, ProRes RAW
**Plain:** RAW video keeps the sensor's readings with very little processing. Colors and brightness can still be adjusted widely later during editing.
**Simple:** A photo looks too dark. Because the camera saved the untouched sensor data, the editor brightens it without the picture falling apart.

### log recording (log profile)
**Meaning:** A flat, low-contrast gamma preserving dynamic range for later grading.
**Usage:** "Log looks washed out on set; trust the LUT preview, not your eyes."
**Related:** LUT, gamma, HDR
**Plain:** Log recording saves video with a flat, gray-looking curve so very bright and very dark details are both kept. The colors are set properly later.
**Simple:** The camera screen shows a dull, washed-out beach. Later the editor adds color and contrast, and both the sky and shadows still have detail.

### LUT (look-up table, colour)
**Meaning:** A mapping from log/camera colours to a display-ready look, applied for monitoring or finishing.
**Usage:** "The LUT on the monitor is a preview; the grade uses the RAW."
**Related:** log recording, colour grading
**Plain:** A LUT is a table that turns each recorded color into a matching display color. It gives flat-looking footage a finished look on a monitor or in the final edit.
**Simple:** Flat gray footage plays on the director's screen. One switch applies a preset, and suddenly it shows rich colors like the finished movie.

### colour grading
**Meaning:** Deliberately shaping colour and tone of finished picture for look and consistency.
**Usage:** "Grading fixes the camera mismatch more than any encoder setting."
**Related:** LUT, colour spaces
**Plain:** Colour grading is deliberately adjusting the colors and brightness of finished footage to create a mood and make all shots match each other.
**Simple:** Two shots of the same scene look different shades. An editor warms both up until they match and feel like a sunny afternoon.

### white balance
**Meaning:** Neutralising the colour cast of the illuminant so whites render white.
**Usage:** "Mixed lighting makes white balance a compromise, not a setting."
**Related:** colour temperature, colour grading
**Plain:** White balance adjusts the colors so the tint of the light source is removed and white objects look white instead of orange or blue.
**Simple:** Under kitchen bulbs, a white plate looks orange in the photo. After adjusting, the plate looks plain white again.

### colour temperature (Kelvin)
**Meaning:** The warmth/coolness measure of light in Kelvin, e.g. 3200K tungsten vs 5600K daylight.
**Usage:** "Set colour temperature per light source or skin tones drift."
**Related:** white balance, lighting
**Plain:** Colour temperature describes how warm (orange) or cool (blue) light is, measured in Kelvin. Indoor bulbs are lower and warmer; daylight is higher and cooler.
**Simple:** A lamp gives a cozy orange glow, while light from the window looks bluish. The camera sees them as different colors.

### exposure (aperture/shutter/ISO triangle)
**Meaning:** Image brightness governed jointly by aperture, shutter speed and sensor gain (ISO).
**Usage:** "Stop down for depth, but watch shutter speed on fast action."
**Related:** ISO, shutter angle
**Plain:** Exposure is how bright a picture turns out. Three settings work together: how wide the lens opens, how long the shutter stays open, and how much the sensor boosts the signal.
**Simple:** Your photo is too dark. You open the lens wider, keep the shutter open longer, or turn up the boost, and it brightens.

### shutter angle
**Meaning:** Shutter exposure expressed as a fraction of frame time, standardised at 180 degrees for filmic motion blur.
**Usage:** "A 180-degree shutter angle gives natural motion blur at 24p."
**Related:** frame rate, motion blur
**Plain:** Shutter angle describes how long each frame is exposed as a share of the time per frame. A half-frame exposure, written as 180 degrees, gives natural-looking motion blur.
**Simple:** A runner filmed with each frame exposed half the time looks smoothly blurred, like in movies, not choppy and sharp.

### ISO / gain (camera)
**Meaning:** Sensor/electronic amplification trading brightness against noise.
**Usage:** "Pushing ISO buys light and pays in grain the encoder then fights."
**Related:** noise, denoising
**Plain:** ISO or gain boosts the sensor's signal to make the picture brighter. The more it is boosted, the more grainy speckles appear.
**Simple:** In a dark room you turn up the camera's boost. The picture gets brighter, but faces fill with grainy dots.

### dynamic range (camera/scene)
**Meaning:** The ratio between brightest and darkest detail simultaneously captured.
**Usage:** "High dynamic range scenes need log or HDR pipelines to survive."
**Related:** HDR, log recording
**Plain:** Dynamic range is the span between the brightest and darkest details a camera can capture at the same time without losing them.
**Simple:** Filming a person by a sunny window: the camera either loses the bright sky to white or the person's face to black.

### BT.709 (Rec. 709)
**Meaning:** The HD colour space defining primaries, transfer (gamma ~2.4/ BT.1886) and luma coefficients for SDR HD.
**Usage:** "BT.709 is the default assumption for SDR HD delivery."
**Related:** BT.2020, BT.601, colour space
**Plain:** BT.709 is the standard that defines colors and brightness for regular HD video. It sets which red, green and blue are used and how brightness is stored.
**Simple:** A TV show made in a studio looks the same on your living-room TV because both follow the same HD color rulebook.

### BT.2020 (Rec. 2020)
**Meaning:** The UHD colour space with wider (P3-like-plus) primaries used for HDR and 4K.
**Usage:** "BT.2020 primaries carry the HDR gamut your TV advertises."
**Related:** BT.709, P3, HDR
**Plain:** BT.2020 is the color standard for 4K and HDR video. It allows a much wider range of colors than regular HD video.
**Simple:** A new 4K TV shows a deeper red on a sports car than an older HD TV ever could.

### BT.601 (Rec. 601)
**Meaning:** The legacy SD colour space still encountered in archival and broadcast conversions.
**Usage:** "BT.601 conversions on SD archives shift reds if matrices mismatch."
**Related:** BT.709, colour conversion
**Plain:** BT.601 is the older color standard for standard-definition video. It still matters when converting old archive footage, because using the wrong standard shifts colors.
**Simple:** An old home video gets copied to a modern format with the wrong color rules, and everyone's red shirts turn slightly orange.

### colour space (generic)
**Meaning:** A defined colour model with primaries, white point and transfer function, e.g. sRGB, P3, BT.2020.
**Usage:** "State the colour space or 'red' means nothing between teams."
**Related:** BT.709, BT.2020, P3
**Plain:** A colour space is an agreed definition of colors: which exact red, green and blue are used, what counts as white, and how brightness is stored. Examples include sRGB and BT.2020.
**Simple:** Two designers both pick 'bright red', but on different color rulebooks their reds look different until they agree on one.

### Display P3
**Meaning:** Apple's wide-gamut sRGB-relative space used on modern phones and laptops.
**Usage:** "Display P3 photos look oversaturated when forced into BT.709."
**Related:** sRGB, BT.2020
**Plain:** Display P3 is a color standard from Apple used on many modern phones and laptops. It covers more colors than sRGB, the standard for most screens and web images.
**Simple:** A photo of a flower looks vivid on a new phone. On an older monitor, the same petals look a bit duller.

### sRGB
**Meaning:** The standard IEC colour space for screens and web images with gamma 2.2 transfer.
**Usage:** "sRGB is the safe SDR assumption for web thumbnails."
**Related:** Display P3, BT.709
**Plain:** sRGB is the standard color definition for most screens and web images. It sets which colors are used and how brightness is stored.
**Simple:** You upload a picture to a website, and it looks about the same on your laptop, your friend's phone and the office monitor.

### transfer function (EOTF/OETF)
**Meaning:** The nonlinear encoding/decoding of light intensity, e.g. gamma, PQ and HLG curves.
**Usage:** "Mismatched transfer functions wash out every midtone."
**Related:** gamma, PQ, HLG
**Plain:** A transfer function is the curve that turns light brightness into stored numbers and back again. Gamma, PQ and HLG are different curves; using the wrong one distorts brightness.
**Simple:** A video saved with one brightness curve plays back with another. Every face and gray wall looks faded and washed out.

### gamma correction
**Meaning:** Applying a power curve to match perceived brightness to linear light values.
**Usage:** "Gamma correction allocates more codes to shadows where eyes care."
**Related:** transfer function, BT.1886
**Plain:** Gamma correction applies a curve to brightness values so they match how our eyes see light. It spends more detail on dark tones, where eyes notice differences most.
**Simple:** Without the curve, a night photo's shadows look like flat black blobs. With it, you can see the steps on a dark staircase.

### BT.1886
**Meaning:** The BT.709 EOTF standard matching CRT-like display gamma for SDR mastering.
**Usage:** "Master SDR to BT.1886 and HDR to PQ on the same timeline carefully."
**Related:** BT.709, PQ
**Plain:** BT.1886 is the standard that defines how a screen should turn HD video numbers into brightness. It copies the behavior of old tube TVs for regular, non-HDR video.
**Simple:** An editor sets the studio monitor to match how old tube TVs showed brightness, so the show looks right on home TVs.

### HDR (high dynamic range)
**Meaning:** Video with simultaneous bright highlights, deep shadows and wide colour beyond SDR.
**Usage:** "HDR is mastered to a nit peak, not just 'brighter SDR'."
**Related:** PQ, HLG, Dolby Vision
**Plain:** HDR video can show very bright highlights, deep shadows and wider colors at the same time, beyond what regular video can show.
**Simple:** In a movie, the sun glints off a car while a dark alley beside it still shows every brick.

### PQ (perceptual quantizer, ST 2084)
**Meaning:** The absolute-luminance transfer function up to 10,000 nits used by HDR10/Dolby Vision.
**Usage:** "PQ encodes absolute nits, so displays tone-map to their peak."
**Related:** HDR, HLG, mastering
**Plain:** PQ is a brightness curve for HDR video that stores exact, real brightness levels, up to very high values. Each screen then adjusts them to what it can actually show.
**Simple:** A video stores the sun as extremely bright. A cheaper TV that can't go that bright dims it to its own maximum.

### HLG (hybrid log-gamma)
**Meaning:** A broadcast HDR system backward-compatible with SDR, scaling by display via OETF inverse.
**Usage:** "HLG lets one feed serve SDR and HDR TVs."
**Related:** PQ, HDR broadcast
**Plain:** HLG is an HDR format made for TV broadcasts. The same signal looks normal on older regular TVs and brighter on HDR TVs.
**Simple:** One live football broadcast goes out. Grandma's old TV shows it normally, while the new TV next door shows brighter sunlight.

### HDR10 (and HDR10+)
**Meaning:** Static-metadata HDR (HDR10) or dynamic-metadata-enhanced (HDR10+) formats based on PQ/BT.2020.
**Usage:** "HDR10+ adapts tone mapping scene by scene; HDR10 is one curve."
**Related:** PQ, dynamic metadata
**Plain:** HDR10 and HDR10+ are HDR video formats. HDR10 sends one set of brightness settings for the whole video; HDR10+ adds settings that can change scene by scene.
**Simple:** A movie has a dark cave and a bright beach. One format uses one setting for both; the other adjusts for each scene.

### Dolby Vision
**Meaning:** Dolby's HDR system with dynamic metadata and optional profile layers for exact display mapping.
**Usage:** "Dolby Vision profile 5/8 choices affect every TV platform."
**Related:** HDR10+, dynamic metadata, FEL/BL
**Plain:** Dolby Vision is Dolby's HDR video format. It sends settings that change during the video so each screen can show the picture as closely as possible to how it was made.
**Simple:** A film plays on a cheap TV and an expensive one. Both adjust each scene using hints sent along with the movie.

### Dolby Vision FEL/BL (full enhancement layer / base layer)
**Meaning:** Dolby Vision's optional full-resolution enhancement layer over a base HDR10-compatible layer.
**Usage:** "Dropping the FEL saves bits; the base layer still plays everywhere."
**Related:** Dolby Vision, enhancement layer
**Plain:** Dolby Vision can send a basic HDR picture any compatible screen can play, plus an optional full-size extra layer that adds detail for screens that support it.
**Simple:** A movie arrives as a main picture plus an add-on sheet. Basic TVs play the main picture; fancier TVs also use the add-on.

### mastering display metadata (MDM)
**Meaning:** Metadata describing the mastering display's peak luminance and colour volume for tone mapping.
**Usage:** "Wrong mastering display metadata makes TVs mis-map every five per cent."
**Related:** SEI message, HDR10
**Plain:** This is information sent with HDR video describing the screen it was finished on: how bright it got and which colors it showed. Other screens use it to adjust brightness.
**Simple:** A note with the movie says, 'Made on a very bright screen.' Your dimmer TV reads it and turns the brightness down accordingly.

### tone mapping
**Meaning:** Compressing HDR brightness/colour into a display's smaller capabilities intelligibly.
**Usage:** "Tone mapping decides whether highlights clip or roll off gracefully."
**Related:** PQ, HLG, dynamic metadata
**Plain:** Tone mapping squeezes the very bright and colorful parts of HDR video into what a particular screen can actually show, while keeping them looking natural.
**Simple:** A movie has a blazing sunset your TV can't fully show. The TV gently dims the brightest parts so the clouds keep their detail.

### dynamic metadata (HDR)
**Meaning:** Per-scene or per-frame HDR parameters letting displays adapt mapping over time.
**Usage:** "Dynamic metadata is why HDR10+ looks better than HDR10 on cheap TVs."
**Related:** HDR10+, Dolby Vision
**Plain:** Dynamic metadata is HDR information that changes per scene or per frame. It lets a screen adjust how it shows brightness as the video goes on.
**Simple:** During a movie, the TV gets new hints when the story moves from a dark room to a bright snowy field.

### 4:2:2 chroma subsampling
**Meaning:** Half horizontal chroma resolution only, the broadcast production standard.
**Usage:** "4:2:2 is plenty for broadcast; 4:2:0 is for delivery."
**Related:** 4:2:0, chroma subsampling
**Plain:** 4:2:2 keeps full detail for brightness but stores color at half the detail across each line. It is the usual standard for TV production.
**Simple:** A picture keeps every sharp edge of light and dark, but colors are painted with a slightly wider brush side to side.

### 4:4:4 (no subsampling)
**Meaning:** Full resolution for luma and both chromas, used for graphics, VFX and some contribution.
**Usage:** "Text graphics want 4:4:4 all the way to the encoder."
**Related:** chroma subsampling, graphics
**Plain:** 4:4:4 keeps full detail for both brightness and color in every pixel. It is used for graphics and visual effects where sharp colored edges matter.
**Simple:** Small red text on a blue background stays crisp, with no blurry color halo around the letters.

### chroma keying (green screen)
**Meaning:** Extracting a subject against a solid colour backdrop for compositing.
**Usage:** "Chroma keying lives or dies on clean, evenly lit backing."
**Related:** 4:2:2, spill suppression
**Plain:** Chroma keying cuts a person out of a shot filmed in front of a single solid color, usually green, so they can be placed onto another background.
**Simple:** A weather presenter stands before a green wall. On screen, the green is replaced by a moving weather map behind them.

### spill suppression
**Meaning:** Removing green/blue colour spill cast onto subjects during keying.
**Usage:** "Spill suppression rescues hair edges the keyer would eat."
**Related:** chroma keying, green screen
**Plain:** Spill suppression removes the green or blue tint that bounces from the colored backdrop onto the person during keying, so their edges look natural.
**Simple:** A presenter's hair glows faintly green from the green wall behind. A fix removes the green so the hair looks normal.

### frame sync / genlock
**Meaning:** Locking sources to a common reference so switching is glitch-free.
**Usage:** "Genlock the cameras or the switcher tears every transition."
**Related:** reference signal, house sync
**Plain:** Genlock locks several video sources to one shared timing signal, so switching between them happens cleanly without glitches.
**Simple:** Three cameras film a show. Because they all tick in step, cutting from one to another never shows a jump or flicker.

### house sync / blackburst / tri-level sync
**Meaning:** Facility reference signals aligning all equipment timing.
**Usage:** "House sync failures show as rolling bars across every source."
**Related:** genlock, frame synchronization
**Plain:** These are timing signals sent throughout a studio building so every piece of video equipment works in step with the same beat.
**Simple:** Every camera and screen in the studio listens to one shared beat, like musicians following a single conductor.

### timecode
**Meaning:** Frame-accurate time addressing (HH:MM:SS:FF) identifying each frame in production.
**Usage:** "Timecode is how edits, captions and automation find the same frame."
**Related:** timestamps, drop-frame
**Plain:** Timecode gives every frame of video an exact address in hours, minutes, seconds and frames, so people and tools can find the same frame.
**Simple:** An editor says 'cut at 01:02:15:10', and everyone jumps to exactly the same moment in the video.

### drop-frame timecode
**Meaning:** NTSC timecode skipping frame numbers to keep clock time aligned with real time at 29.97 fps.
**Usage:** "Drop-frame numbering confuses everyone once; document it."
**Related:** timecode, 29.97
**Plain:** Drop-frame timecode skips certain frame numbers in a slightly-slower-than-30 frame rate, so the time shown stays in step with real clock time.
**Simple:** A video's counter jumps from frame 59 straight past two numbers every so often, so an hour-long show reads exactly one hour.

### 23.976 / 29.97 / 59.94 (fractional rates)
**Meaning:** NTSC-derived rates slightly below integers (24000/1001 etc.) for colour compatibility history.
**Usage:** "23.976 vs 24 is a real distinction in subtitle timing."
**Related:** frame rates, pulldown
**Plain:** These are frame rates set slightly below whole numbers, such as 29.97 instead of 30, a leftover from early color TV. They differ from whole-number rates.
**Simple:** Subtitles made for 24 frames per second slowly drift out of sync on a video running at 23.976.

### audio sampling (production)
**Meaning:** Digital capture rate, standard 48 kHz in video production, 96 kHz in music production.
**Usage:** "48 kHz everywhere avoids resampling artefacts in timelines."
**Related:** sampling rate, bit depth
**Plain:** Audio sampling rate is how many times per second sound is measured when recorded. Video production normally uses 48,000 times per second.
**Simple:** Two clips recorded at different rates are dropped into one project. The app must convert one, which can add faint glitches.

### embedded audio (in SDI/HDMI)
**Meaning:** Audio channels carried inside the video interface signal rather than separate cables.
**Usage:** "Embedded audio died with the bad cable; check the SDI embedder first."
**Related:** SDI, HDMI
**Plain:** Embedded audio is sound carried inside the same cable and signal as the video, instead of in separate audio cables.
**Simple:** One video cable runs from the camera. When it fails, both the picture and the microphone sound vanish together.

### audio mixing (production sense)
**Meaning:** Balancing dialogue, music and effects levels and pans into the programme mix.
**Usage:** "Mixing dialogue intelligibility matters more than music loudness."
**Related:** mastering, loudness
**Plain:** Audio mixing balances the volume and left-right position of dialogue, music and sound effects into one finished soundtrack for a show.
**Simple:** In a movie scene, the music is turned down when actors speak and an explosion is placed on the left speaker.

### dialogue intelligibility
**Meaning:** Clarity of spoken words against music/effects, the primary broadcast audio goal.
**Usage:** "Dialogue intelligibility complaints mean the mix, not the codec."
**Related:** mixing, loudness normalisation
**Plain:** Dialogue intelligibility is how clearly spoken words can be understood over music and sound effects. It is the main goal of TV sound.
**Simple:** Viewers keep turning on subtitles because background music drowns out what the actors are saying.

### mastering (audio)
**Meaning:** Final loudness, limiting and encoding preparation of the finished mix for a distribution target.
**Usage:** "Mastering to -14 LUFS for streaming is not mixing; it is delivery prep."
**Related:** LUFS, true peak, loudness normalisation
**Plain:** Audio mastering is the final step after mixing. It sets overall loudness, limits peaks and prepares the soundtrack for a specific platform, such as streaming or broadcast.
**Simple:** A finished song is adjusted so it plays at the right volume on a music app, neither quieter nor louder than others.

### loudness (LUFS/LKFS)
**Meaning:** Perceptual loudness measured in LUFS integrated over programme segments.
**Usage:** "Target loudness differs: broadcast -23 LUFS, streaming about -14 to -16."
**Related:** EBU R128, CALM Act
**Plain:** Loudness, measured in LUFS, describes how loud audio sounds to people, averaged over a programme. Platforms set target loudness levels.
**Simple:** You switch from a TV show to an ad, and neither suddenly blasts, because both were set to the same perceived loudness.

### true peak
**Meaning:** The highest inter-sample peak level, capped (e.g. -1 dBTP) to prevent clipping after encoding.
**Usage:** "True peak -1 dBTP leaves headroom codecs will otherwise eat."
**Related:** loudness, limiting
**Plain:** True peak is the highest level a sound wave actually reaches, including between stored measurements. It is kept below a limit so the sound doesn't distort after compression.
**Simple:** A drum hit looks safe on the meter. After the song is shrunk into a small file, it crackles because its real peak was higher.

### limiter (audio)
**Meaning:** A dynamics processor capping peaks with minimal distortion for delivery compliance.
**Usage:** "The limiter is not a loudness tool; the meter after it is."
**Related:** true peak, compression (audio)
**Plain:** A limiter is an audio tool that stops sound peaks from going above a set level, with as little distortion as possible.
**Simple:** A singer suddenly shouts into the microphone. The volume never jumps past the ceiling, so speakers don't crackle.

### dynamic range compression (audio)
**Meaning:** Reducing level variation so quiet parts remain audible on small speakers and noisy rooms.
**Usage:** "Dynamic range compression for phones is different from cinema mixes."
**Related:** limiter, loudness
**Plain:** Dynamic range compression narrows the gap between loud and quiet parts of audio, so quiet sounds stay audible on small speakers and in noisy rooms.
**Simple:** Watching a movie on a phone on a bus, whispers become easier to hear while explosions get less loud.

### surround / immersive mixing (5.1, Atmos concepts generically)
**Meaning:** Multi-speaker/object mixing where placement is part of the mix, with fold-downs for stereo.
**Usage:** "Check the stereo fold-down; most viewers hear exactly that."
**Related:** object-based audio, Dolby Atmos
**Plain:** Surround mixing places sounds across many speakers around the listener, and position is part of the mix. It also has a version folded down to two speakers.
**Simple:** A helicopter sound moves from the front speakers to the ones behind you. On headphones, the same scene still plays in plain stereo.

### object-based audio
**Meaning:** Audio described as objects with positions rendered to the playback system, e.g. Atmos/ MPEG-H concepts.
**Usage:** "Object-based audio renders the same mix to soundbar or cinema."
**Related:** channel-based audio, immersive mixing
**Plain:** Object-based audio stores sounds as objects with positions instead of fixed speaker channels. The playback device works out how to play them on its own speakers.
**Simple:** A bird is marked 'above, left'. A soundbar and a cinema each place it overhead using whatever speakers they have.

### binaural audio
**Meaning:** Two-channel audio capturing/set up for headphone spatial perception.
**Usage:** "Binaural renders explode the mix budget for headphone-first releases."
**Related:** spatial audio, object-based audio
**Plain:** Binaural audio is two-channel sound recorded or prepared so that, on headphones, it feels like sounds come from specific directions around you.
**Simple:** Wearing headphones, you hear someone whisper just behind your right ear, though nobody is there.

### lip-sync measurement (production)
**Meaning:** Measuring audio-video offset in frames/milleseconds against tolerance standards.
**Usage:** "Lip-sync measurement at QC catches offsets humans argue about later."
**Related:** PTS, synchronisation
**Plain:** Lip-sync measurement checks how far sound and picture are out of step, in frames or milliseconds, and compares it against an allowed limit.
**Simple:** A tester plays a clip of a clapper board and checks the clap sound arrives at the same frame the board closes.

### audio clock / word clock
**Meaning:** The master sample clock synchronising digital audio devices in a facility.
**Usage:** "Word clock drift is the silent killer of long recordings."
**Related:** sync, sample rate
**Plain:** A word clock is the master timing signal that makes all digital audio devices in a studio take their sound measurements in perfect step.
**Simple:** Several recorders all follow one ticking clock. Without it, after an hour, their tracks slowly slide out of line.

### video wall / multiviewer
**Meaning:** Tiled monitoring of many sources simultaneously in control rooms.
**Usage:** "The multiviewer is where operators spot failures before viewers do."
**Related:** monitoring, QC
**Plain:** A multiviewer shows many video feeds at once, tiled on one or more screens, so control room staff can watch all sources together.
**Simple:** A wall of screens in a control room shows twelve camera views at once, and someone spots one camera has gone black.

### waveform monitor / vectorscope
**Meaning:** Instruments measuring luma/chroma levels and colour phase/gamut for broadcast compliance.
**Usage:** "Waveform says legal; eyes say pretty. You need both."
**Related:** legal range, scopes
**Plain:** A waveform monitor and vectorscope are measuring tools that show video brightness and color levels as graphs, to check them against broadcast rules.
**Simple:** A graph beside the picture shows a bright sky spiking above a line, warning that it is too bright for TV.

### legal range (broadcast legal)
**Meaning:** Signal levels within broadcast-specified limits (16-235 luma, 16-240 chroma) avoiding clipping/overshoot.
**Usage:** "Legal range violations get rejected at the playout QC gate."
**Related:** signal range, waveform monitor
**Plain:** Legal range means keeping video signal levels for brightness and color inside the limits broadcast rules allow, so nothing clips or overshoots.
**Simple:** A show is sent to a TV channel, and it is bounced back because some white areas were brighter than allowed.

### safe area / title safe
**Meaning:** Margins guaranteeing graphics survive overscan and cropping on varied displays.
**Usage:** "Keep text inside title-safe or older TVs crop your lower-third."
**Related:** overscan, graphics
**Plain:** Safe area is a margin inside the edges of the picture. Keeping text and graphics within it makes them stay visible even when screens crop the edges.
**Simple:** A news name banner sits slightly inward from the bottom edge, so even an older TV that crops the edges shows it fully.

### overscan
**Meaning:** Displays showing slightly less than the full frame, cropping edges.
**Usage:** "Overscan is why logos never sit at the very edge."
**Related:** safe area, cropping
**Plain:** Overscan is when a screen shows slightly less than the full picture, cutting off a thin strip around the edges.
**Simple:** A channel logo placed at the very corner disappears on some TVs, because the screen trims the picture's edges.

### letterbox / pillarbox
**Meaning:** Black bars fitting one aspect ratio inside another display frame.
**Usage:** "Pillarboxing 4:3 archive inside 16:9 wastes a third of the screen."
**Related:** aspect ratio, burn-in
**Plain:** Letterbox and pillarbox add black bars to fit a picture of one shape onto a screen of another shape. Letterbox bars are top and bottom; pillarbox bars are at the sides.
**Simple:** An old square-ish TV show plays on a wide TV, with black strips on the left and right.

### aspect ratio (display)
**Meaning:** Width-to-height shape of the displayed picture, e.g. 16:9, 2.39:1 cinema.
**Usage:** "Aspect ratio metadata is where stretched faces are born."
**Related:** SAR, pillarbox
**Plain:** Aspect ratio is the shape of a picture, written as width compared to height, such as 16:9 for most TVs.
**Simple:** A wide movie stretched onto a square-ish screen makes everyone's faces look tall and thin.

### anamorphic capture
**Meaning:** Squeezing wide images onto the sensor with anamorphic lenses, unsqueezed for display.
**Usage:** "Anamorphic footage risks everything on correct desqueeze metadata."
**Related:** pixel aspect ratio, desqueeze
**Plain:** Anamorphic capture uses special lenses to squeeze a wide scene sideways onto the camera sensor. The picture is stretched back out for viewing.
**Simple:** Footage straight from the camera shows tall, skinny people. Once stretched back sideways, they look normal in a wide shot.

### desqueeze
**Meaning:** Horizontally expanding anamorphic images by the squeeze factor for correct proportions.
**Usage:** "Forget the desqueeze and actors turn into pool noodles."
**Related:** anamorphic capture, pixel aspect ratio
**Plain:** Desqueeze stretches squeezed footage back out sideways by the right amount, so people and objects regain their correct shapes.
**Simple:** A clip shows everyone weirdly thin. Applying the stretch setting widens the picture, and faces look normal again.

### tally (camera tally light)
**Meaning:** The on-air indicator showing which camera feeds the switched output.
**Usage:** "Tally discipline prevents presenting to the wrong camera live."
**Related:** switching, production gallery
**Plain:** A tally light is a small light on a camera that turns on when that camera is the one currently going out live.
**Simple:** A red light glows on top of camera two, so the presenter turns to look straight into it.

### gallery / control room (production)
**Meaning:** The technical directing space switching cameras, graphics and playback for a show.
**Usage:** "The gallery calls the show; the encoder just transmits it."
**Related:** vision mixing, switching
**Plain:** The gallery, or control room, is the room where the team chooses which cameras, graphics and clips go out during a show.
**Simple:** Behind the studio, a director watches many screens and calls out 'camera three, now!' as the show airs.

### vision mixing (switching)
**Meaning:** Cutting/mixing between sources on the production switcher.
**Usage:** "Vision mixing timing decides whether transitions feel live or late."
**Related:** transition, switcher
**Plain:** Vision mixing is choosing and switching between video sources, such as cameras, on a production switcher to make the show's output.
**Simple:** During a talk show, someone presses buttons to cut from the host's close-up to the guest as they start talking.

### switcher transition (cut/mix/wipe)
**Meaning:** How the output moves between sources: hard cut, dissolve mix, or wipe effect.
**Usage:** "A clean cut beats a fancy wipe on news; pace decides."
**Related:** vision mixing, crossfade
**Plain:** A switcher transition is how the output changes from one source to another: an instant cut, a gradual dissolve, or a wipe that slides across.
**Simple:** The picture of the host fades smoothly into the guest instead of snapping instantly from one to the other.

### lower third (graphic)
**Meaning:** On-screen text banners in the lower frame identifying people/topics.
**Usage:** "Lower thirds are why safe-area discipline exists."
**Related:** safe area, graphics
**Plain:** A lower third is a text banner shown in the bottom part of the picture, naming the person speaking or the topic.
**Simple:** During a news interview, a bar at the bottom shows the guest's name and job title.

### graphics insertion (CG)
**Meaning:** Overlaying generated text/scores/bugs onto live pictures.
**Usage:** "Graphics insertion latency shows instantly on sports scores."
**Related:** lower third, CG
**Plain:** Graphics insertion places computer-made text, scores and logos on top of a live picture as it is broadcast.
**Simple:** During a football match, the score box in the corner updates the moment a goal is scored.

### replay / EVS-style server (generic instant replay)
**Meaning:** Production servers recording multiple angles for instant replay and highlights.
**Usage:** "Instant replay servers are the heartbeat of live sports production."
**Related:** iso recording, multiviewer
**Plain:** A replay server records many camera angles at once so operators can quickly play back moments and build highlights during a live event.
**Simple:** Seconds after a goal, viewers see it again from three different angles in slow motion.

### isolated recording (ISO feed)
**Meaning:** Recording each camera/source separately for post-production flexibility.
**Usage:** "ISO recordings let the edit rebuild the show after the live event."
**Related:** replay, recording
**Plain:** An ISO feed is a separate recording of each camera or source, alongside the main show, so editors can rebuild or rework it later.
**Simple:** After a live concert, the editor uses the drummer camera's own recording to add a shot the live show missed.

### multicam workflow
**Meaning:** Shooting/editing with several synchronised cameras covering one event.
**Usage:** "Multicam workflows sync by timecode and audio waveform."
**Related:** timecode, sync
**Plain:** A multicam workflow films one event with several cameras whose recordings are lined up in time, so editors can switch between angles.
**Simple:** Three phones film a wedding speech. In the editing app, all three line up, and you pick the best angle moment by moment.

### sync (production synchronisation)
**Meaning:** Keeping picture, sound and devices aligned to a common time reference.
**Usage:** "Multicam sync errors are found by waveform, not by watching."
**Related:** timecode, lip-sync measurement
**Plain:** Production sync keeps picture, sound and all equipment lined up to one shared time reference, so everything matches moment to moment.
**Simple:** A clap on set appears in the picture and the sound recording at exactly the same instant when lined up.

### on-set monitoring (confidence monitoring)
**Meaning:** Checking the actual programme output signal as the audience chain sees it.
**Usage:** "Confidence monitoring catches encoder failures before viewers tweet."
**Related:** multiviewer, QC
**Plain:** Confidence monitoring means watching the actual final output signal, the same one viewers receive, to catch problems along the way.
**Simple:** A technician watches the channel exactly as viewers get it and notices the picture froze before anyone at home complains.

### playout (production sense)
**Meaning:** Scheduled automated playback of programmes, ads and fillers to the transmission chain.
**Usage:** "Playout automation runs the channel; humans supervise exceptions."
**Related:** automation, transmission
**Plain:** Playout is the automatic, scheduled playing of shows, ads and filler clips into the path that sends a channel out to viewers.
**Simple:** At exactly 8:00 the evening show starts, then the ads roll, all on a schedule with nobody pressing play.

### transmission chain
**Meaning:** The path from playout through encoding/muxing to broadcast or streaming distribution.
**Usage:** "Trace the transmission chain end-to-end before blaming the encoder."
**Related:** head-end, contribution
**Plain:** The transmission chain is the full path a channel takes, from scheduled playback through compression and packaging to broadcast or streaming viewers.
**Simple:** A show leaves the studio's playback machine, gets shrunk and packed, then travels out to TVs and phones at home.

### production switcher / vision mixer (hardware)
**Meaning:** The console and processing selecting/mixing sources into the programme feed.
**Usage:** "The vision mixer hardware sets transition quality ceilings."
**Related:** vision mixing, live production
**Plain:** A production switcher, or vision mixer, is the console and hardware that selects and blends video sources into the show's main output.
**Simple:** A big desk full of buttons lets an operator fade between four cameras and a video clip during a live show.

### router (broadcast routing)
**Meaning:** Matrix systems routing any source to any destination in the facility.
**Usage:** "Broadcast routers make 'any source anywhere' a button press."
**Related:** SDI, facility
**Plain:** A broadcast router is a system that can connect any video or audio source in a building to any destination.
**Simple:** With one button press, camera five's picture is sent to the recording machine in another room.

### fibre contribution (generic)
**Meaning:** Sending high-quality feeds between venues and facilities over fibre links.
**Usage:** "Fibre contribution beats satellite on latency and cost."
**Related:** contribution feed, SRT
**Plain:** Fibre contribution sends high-quality video feeds between venues and studios over fibre-optic cable (glass strands carrying light).
**Simple:** A live concert's video travels from the stadium to the TV studio through glass cables under the city.

### bonded cellular (generic live uplink)
**Meaning:** Aggregating multiple mobile links into one reliable live contribution feed.
**Usage:** "Bonded cellular put a live camera in places fibre cannot reach."
**Related:** contribution, encoding
**Plain:** Bonded cellular combines several mobile data connections at once into one live video feed, making it more reliable than any single connection.
**Simple:** A reporter's backpack holds several phone connections. Together they send live video from a crowded street with no cables.

### camera aiming / framing (production basics)
**Meaning:** Composition choices (headroom, thirds, look room) shaping the recorded picture.
**Usage:** "Headroom errors cannot be encoded away later."
**Related:** aspect ratio, safe area
**Plain:** Framing is how a shot is arranged: space above the head, placement along thirds of the picture, and room in the direction a person looks.
**Simple:** A person looking right is placed on the left side of the shot, leaving open space in front of their gaze.

### depth of field
**Meaning:** The zone of acceptable sharpness governed by aperture, focal length and sensor size.
**Usage:** "Shallow depth of field looks cinematic and focuses badly live."
**Related:** exposure, aperture
**Plain:** Depth of field is the range of distance in a picture that looks sharp. It depends on how wide the lens opens, the lens and the sensor size.
**Simple:** A portrait shows a sharp face while the trees behind are soft and blurry.

### rolling shutter
**Meaning:** CMOS readout exposing line-by-line, distorting fast motion and flashes.
**Usage:** "Rolling shutter turns spinning wheels into jelly."
**Related:** global shutter, sensor
**Plain:** A rolling shutter records the picture one line at a time from top to bottom, so fast-moving objects and flashes come out bent or partly lit.
**Simple:** Filming a spinning fan from a car, the blades look curved and wobbly like jelly.

### global shutter
**Meaning:** Sensors exposing the whole frame simultaneously, avoiding rolling artefacts.
**Usage:** "Global shutter costs money; sports pays it gladly."
**Related:** rolling shutter, exposure time
**Plain:** A global shutter captures the whole picture at the same instant, so fast motion does not bend or warp the way line-by-line capture can.
**Simple:** A tennis racket swung at full speed still looks straight in every frame, with no bent or wobbly edges.

### frame grab / still capture (production)
**Meaning:** Extracting a single high-quality frame for publicity, thumbnails or analysis.
**Usage:** "Frame grabs from the mezzanine beat screenshots every time."
**Related:** thumbnail, mezzanine codec
**Plain:** A frame grab pulls a single high-quality still image out of video, for publicity, thumbnails or close study.
**Simple:** A sports site takes one sharp frame of the winning goal and uses it as the article's photo.

### thumbnail generation (capture stage)
**Meaning:** Selecting and rendering representative stills from video for catalogues and players.
**Usage:** "Thumbnail generation at ingest powers the whole browsing experience."
**Related:** storyboard, frame grab
**Plain:** Thumbnail generation picks and creates representative still images from a video, for use in catalogues and video players.
**Simple:** Scrolling a streaming app, every show has a small preview picture taken from inside its own video.

### NDI (Network Device Interface)
**Meaning:** A video-over-IP protocol and SDK for sending and receiving low-latency, compressed video, audio and control between devices and software on a local network, with automatic discovery of sources.
**Usage:** "Send the slides as an NDI source and the vision mixer picks them up without any capture card."
**Related:** SMPTE ST 2110 (professional media over IP), live production software (scenes and sources), video over IP
**Plain:** A way to send live video and sound between cameras, computers and mixers over a normal office network, with very little delay.
**Simple:** Like plugging every camera into the office Wi-Fi instead of running a separate video cable to each one.

### live production software (scenes and sources)
**Meaning:** Software that mixes cameras, screen captures, images and overlays into composed scenes and switches between them for recording or live streaming; open-source examples are widely used for streaming.
**Usage:** "Build a 'starting soon' scene with the countdown source and switch to the camera scene at the top of the hour."
**Related:** NDI (Network Device Interface), RTMP ingest, scene switching
**Plain:** Programs that let you combine cameras, your screen and graphics into layouts, and switch between them while streaming live.
**Simple:** Like a TV control desk on your laptop: pick the camera view, add a banner, and switch shots live.

### master control (MCR) and playout automation
**Meaning:** The broadcast facility and software that assemble a channel's final output, playing programmes, ads, graphics and live feeds to air on a schedule and monitoring it. Automation follows the playlist while operators handle exceptions.
**Usage:** "Master control switched to the backup playout server when the primary froze mid-break."
**Related:** playout (production sense), linear channel (24/7 stream, playout channel), EPG (electronic program guide)
**Plain:** The central room and software that puts a TV channel on air, playing shows and ads in order and watching for problems.
**Simple:** Like a railway control room making sure every train leaves on schedule and switching tracks when something breaks.

### SMPTE ST 2110 (professional media over IP)
**Meaning:** A suite of broadcast standards for carrying uncompressed or lightly compressed video, audio and ancillary data as separate, precisely timed IP streams synchronised with PTP. It replaces SDI cabling in IP-based studios.
**Usage:** "In the 2110 plant audio is its own stream, so we can route it independently of the video."
**Related:** NDI (Network Device Interface), PTP (Precision Time Protocol), SDI (serial digital interface)
**Plain:** A professional TV standard for sending top-quality video and sound over computer networks, with each part sent separately but kept perfectly in time.
**Simple:** Like sending a film's picture, music and subtitles on separate lanes of a highway, all arriving in perfect step.

### HDR gain map (Ultra HDR, adaptive HDR photo)
**Meaning:** Extra image data stored with a standard-range photo that tells a display how much to brighten each area to recreate the HDR version. Older software shows the normal image, while re-encoding tools that drop the map silently remove the HDR.
**Usage:** "The resizer strips the HDR gain map, so uploads look flat on new phones."
**Related:** HDR, tone mapping, dynamic range, modern image formats
**Plain:** A normal photo with hidden notes about where it should glow. Screens that understand the notes show brighter highlights.
**Simple:** A colouring page with faint marks saying where to add glitter if you have some.

### EDID (Extended Display Identification Data)
**Meaning:** A data block a display sends to a source over HDMI or DisplayPort describing supported resolutions, refresh rates and audio formats. Missing or wrong EDID through adapters and capture devices leads to black screens or low resolutions.
**Usage:** "The splitter reports a 1080p EDID, that's why the console won't offer 4K."
**Related:** HDMI capture, HDCP, capture card
**Plain:** A short description a screen sends to tell the connected device what it can show.
**Simple:** A guest handing the cook a card that lists what they can and cannot eat.

### HDMI ARC and eARC (Audio Return Channel)
**Meaning:** An HDMI feature that sends audio from a TV back to a soundbar or receiver over the same cable used for video. The enhanced version, eARC, has enough bandwidth for uncompressed multichannel and lossless formats.
**Usage:** "Atmos falls back to the compressed version because that port only supports ARC, not eARC."
**Related:** Dolby Atmos, Dolby Digital, lip-sync measurement
**Plain:** The TV can send its sound back to the speakers through the cable that is already there.
**Simple:** A one-way street that gains a small return lane for the sound.

### Dante (networked audio)
**Meaning:** A proprietary audio-over-IP technology from Audinate that carries many uncompressed channels with low latency over standard Ethernet. Venues and studios use it to replace analogue cabling with network routing.
**Usage:** "Prioritise the Dante traffic on that switch, we're hearing dropouts when backups run."
**Related:** AES67, SMPTE ST 2110, audio clock, QoS
**Plain:** A system that carries professional sound over normal network cables instead of thick audio cables.
**Simple:** Replacing dozens of garden hoses with one pipe that keeps every drink separate.

### AES67
**Meaning:** An interoperability standard for high-performance audio over IP that defines common timing, transport and stream formats. It lets products from different audio networking systems exchange streams, but leaves discovery largely to other methods.
**Usage:** "Turn on AES67 mode so the console can receive streams from the other vendor's boxes."
**Related:** Dante, SMPTE ST 2110, RTP, audio clock
**Plain:** A shared rulebook that lets professional network sound gear from different makers work together.
**Simple:** A common language that lets chefs from different countries run one kitchen.

### NMOS (Networked Media Open Specifications)
**Meaning:** A family of open specifications from AMWA for discovering, connecting and controlling devices in IP-based media facilities. It complements ST 2110, which moves the media but does not say how devices are found or connected.
**Usage:** "The receiver supports ST 2110, but without NMOS we have to enter every multicast address by hand."
**Related:** SMPTE ST 2110, router (broadcast routing), AES67
**Plain:** Common rules that help studio devices find each other on a network and connect.
**Simple:** The phone book and switchboard for a building where the phone lines are already laid.
