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

### camera sensor (image sensor)
**Meaning:** The chip behind the lens that turns light into electrical signals for each pixel. Larger sensors generally collect more light, which lowers noise in dim rooms and allows a shallower depth of field.
**Usage:** "That webcam has a tiny sensor, so give it more light or it'll look grainy."
**Related:** image noise, aperture, exposure time, focal length
**Plain:** The sensor is the part of a camera that actually catches the picture, like film did in older cameras.
**Simple:** A wide bucket catches more rain than a cup in the same shower. A bigger sensor catches more light.

### aperture (f-stop)
**Meaning:** The adjustable opening in a lens, given as an f-number. A smaller number means a wider opening, more light and a shallower depth of field. Each full stop doubles or halves the light.
**Usage:** "Open up to f/2.8, the room is dark and we want the background soft."
**Related:** exposure time, ND filter, bokeh, depth of field
**Plain:** The aperture is the hole in the lens that lets light in. Confusingly, a smaller number means a bigger hole.
**Simple:** Like the pupil of your eye, it widens in a dim room and narrows in bright sun.

### exposure time (shutter speed)
**Meaning:** How long the sensor collects light for each frame, written as a fraction of a second. Longer times brighten the picture and blur motion, and video often uses about half the frame interval, such as 1/60 at 30 fps.
**Usage:** "The hands look choppy because your shutter is at 1/1000, slow it down."
**Related:** motion blur, aperture, flicker, ND filter
**Plain:** It is how long the camera "keeps its eye open" for every single picture in a video.
**Simple:** Holding a bucket under a tap for longer fills it more, but anything moving in front of the camera smears.

### motion blur
**Meaning:** The streak a moving subject leaves within one frame because it moved while the shutter was open. Some blur makes video look natural, while too much loses detail and too little looks stuttery.
**Usage:** "We want a bit of motion blur on the dancer, don't crank the shutter."
**Related:** exposure time, frame rate, slow motion, image stabilization
**Plain:** Motion blur is the smear you see on fast moving things in a picture.
**Simple:** Wave your hand quickly before your eyes and it looks like a soft fan instead of five sharp fingers.

### ND filter (neutral density filter)
**Meaning:** A darkening filter on the lens that cuts light evenly across colors. Outdoors it lets you keep a wide aperture and a natural shutter speed without overexposing.
**Usage:** "Screw on the ND filter, we're at noon and I still want the background blurred."
**Related:** aperture, exposure time, motion blur, exposure histogram
**Plain:** An ND filter is like dark glass for the camera lens that lets in less light without tinting the picture.
**Simple:** Sunglasses for a camera: the beach looks the same, only less blinding.

### focal length
**Meaning:** A lens property in millimeters that, together with sensor size, sets how wide the view is and how large subjects appear. Short values suit small rooms and wide shots, long ones give close-ups from a distance.
**Usage:** "Use a shorter focal length, the desk and both hosts don't fit in the frame."
**Related:** prime lens vs zoom lens, camera sensor, aperture, shot size
**Plain:** Focal length, in millimeters, tells whether a lens sees a wide area or only a small part up close.
**Simple:** Looking through a doorway shows the whole room, looking through a rolled-up paper tube shows one chair.

### prime lens vs zoom lens
**Meaning:** A prime has one fixed focal length, while a zoom covers a range. Primes are often sharper or brighter for the price, zooms let an operator reframe without moving or changing lenses.
**Usage:** "For the static interview take a fast prime, for the concert we need the zoom."
**Related:** focal length, aperture, bokeh, shot size
**Plain:** One kind of lens has a single fixed view, the other can go from wide to close-up with a twist.
**Simple:** A prime is like one good chef's knife, a zoom is the multitool that does several jobs.

### autofocus (focus hunting)
**Meaning:** The camera adjusting the lens to keep the subject sharp, using contrast, phase or face detection. Focus hunting is when it keeps shifting back and forth, often in low light or when a hand or product enters the shot.
**Usage:** "Lock focus manually, it keeps hunting every time I hold something up."
**Related:** focus peaking, aperture, depth of field, face tracking
**Plain:** Autofocus makes the picture sharp by itself. Sometimes it can't decide and the image pulses in and out of focus.
**Simple:** Like someone squinting and moving a page nearer and farther, unsure where it reads best.

### bokeh
**Meaning:** The visual quality of the out-of-focus areas, shaped by the lens design and aperture. Creators favor a soft background to separate themselves from a busy room, which also tends to be easier to compress.
**Usage:** "Move further from the wall and you'll get nicer bokeh behind you."
**Related:** aperture, focal length, depth of field, camera sensor
**Plain:** Bokeh is how the blurry background looks in a photo or video, for example lights turning into soft circles.
**Simple:** Holiday lights behind a person become glowing dots while the face stays sharp.

### image noise (video noise)
**Meaning:** Random grain and color speckles, strongest in dim scenes with high ISO or gain. Because it changes every frame, encoders spend bitrate on it or smear it away, hurting quality of the rest.
**Usage:** "Add a lamp before you raise the bitrate, that noise is eating the whole stream."
**Related:** camera sensor, complexity, noise reduction, ISO
**Plain:** Image noise is the dancing grain you see in video shot in poor light.
**Simple:** Like snow falling in front of the scene, every picture differs, so the video can't be packed as tightly.

### moiré
**Meaning:** False wavy or rainbow patterns that appear when fine regular detail, such as a striped shirt or LED wall, interferes with the sensor's pixel grid. Changing distance, angle, focus or clothing reduces it.
**Usage:** "Ask the presenter to swap that pinstripe shirt, the moiré is crawling all over it."
**Related:** camera sensor, aliasing, depth of field, scaling
**Plain:** Moiré is the strange rippling pattern that shows up when a camera films very fine stripes or screens.
**Simple:** Look through two fences one behind the other and you see large waves that neither fence has.

### flicker (light flicker, 50 Hz and 60 Hz)
**Meaning:** Pulsing brightness or rolling bands caused by lights or screens that vary with the mains or their dimmer while the camera exposes. Matching shutter speed and frame rate to the local mains frequency usually removes it.
**Usage:** "We're in a 50 Hz country, set the shutter to 1/50 or the lamps will flicker."
**Related:** exposure time, frame rate, refresh rate, rolling shutter
**Plain:** Some lamps blink too fast to see, but a camera can catch it, and the video seems to pulse.
**Simple:** Two turn signals blinking at different speeds drift in and out of step. Camera and lamp do the same.

### three-point lighting (key, fill and back light)
**Meaning:** A standard setup with a main key light, a softer fill that lifts the shadows and a back light that separates the subject from the background. Creators scale it from studios down to desk streams.
**Usage:** "Your face is fine but you melt into the wall, add a back light."
**Related:** softbox, color rendering index (CRI), exposure histogram, chroma key
**Plain:** Three lamps with different jobs make a person on camera look clear and rounded instead of flat.
**Simple:** One lamp does the lighting, a second softens the shadows, and a third outlines your hair from behind.

### softbox
**Meaning:** A lamp enclosure with reflective sides and a white diffusing front that turns a small bright source into a larger soft one. It gives gentle shadow edges on faces.
**Usage:** "Bring the softbox closer, the light gets softer and you can dim it."
**Related:** three-point lighting, diffuser, ring light, color rendering index (CRI)
**Plain:** A softbox spreads a lamp's light so faces look smoother and shadows aren't harsh.
**Simple:** Like sunlight on a cloudy day compared with the hard shadows at a clear noon.

### color rendering index (CRI)
**Meaning:** A score up to 100 for how faithfully a light source shows colors compared with a reference light. Low-CRI lamps can make skin look dull or greenish on camera, which is hard to fix later.
**Usage:** "Cheap LED panels with low CRI make everyone look ill, get ones rated 95 or so."
**Related:** white balance, softbox, color correction, three-point lighting
**Plain:** CRI tells how natural colors look under a lamp. The closer to 100, the better.
**Simple:** A red apple that looks brownish under a parking lot lamp looks red again by a window.

### color correction
**Meaning:** The technical pass that fixes exposure, contrast and white balance and matches shots from different cameras, done before creative grading gives the video a style.
**Usage:** "Correct both cameras so the skin tones match before anyone talks about a look."
**Related:** color grading, white balance, waveform monitor, LUT
**Plain:** Color correction fixes pictures that came out too dark, too orange or different from one another.
**Simple:** Cleaning and straightening a room before you decorate it.

### histogram (exposure histogram)
**Meaning:** A graph counting pixels by brightness from black on the left to white on the right. A pile against either edge warns that shadow or highlight detail is being clipped.
**Usage:** "The histogram is slammed to the right, drop the exposure before the shirt burns out."
**Related:** zebra pattern, waveform monitor, exposure time, aperture
**Plain:** It is a small chart on the camera showing how much of the picture is dark, medium or bright.
**Simple:** Like sorting all the pixels into boxes from black to white. An overflowing end box means detail got lost.

### zebra pattern
**Meaning:** Diagonal stripes that a camera or monitor overlays on areas above a chosen brightness level. Operators use it to spot overexposure or to set skin tones while shooting, and it is not recorded.
**Usage:** "Set zebras high and back off until the stripes on the forehead disappear."
**Related:** exposure histogram, focus peaking, waveform monitor, clipping
**Plain:** Zebra stripes on the camera screen warn you that parts of the picture are too bright.
**Simple:** Like a teacher hatching the spots on your page that need attention, on a copy only you can see.

### focus peaking
**Meaning:** A monitoring aid that highlights high-contrast edges with a bright color to show which parts of the image are sharpest. It helps manual focusing on small screens and is not part of the recording.
**Usage:** "Turn on peaking and roll focus until the eyes light up red."
**Related:** autofocus, zebra pattern, depth of field, clean HDMI
**Plain:** The camera screen draws colored outlines around whatever is sharp.
**Simple:** Like a highlighter that marks only the crisp edges, so you know where the focus landed.

### ACES (Academy Color Encoding System)
**Meaning:** A standardized color management framework that converts footage from different cameras into a common wide color space and then renders it for each kind of display. It keeps grading consistent across facilities and deliveries.
**Usage:** "We have three camera brands on this film, so the grade runs in ACES."
**Related:** color primaries, gamut mapping, color correction, LUT
**Plain:** ACES is an agreed way to handle color so footage from different cameras fits together and looks right on different screens.
**Simple:** Translating every speaker into one common language first, then from that into each audience's own.

### color primaries
**Meaning:** The exact chromaticities of the red, green and blue that a video color space mixes from, such as BT.709 or BT.2020. Interpreting footage with the wrong primaries makes colors look dull or oversaturated.
**Usage:** "The reds are off because the file has BT.2020 primaries and you treated it as 709."
**Related:** gamut mapping, color metadata tags, BT.709, BT.2020
**Plain:** They define which exact shades of red, green and blue a video uses to mix all its colors.
**Simple:** The same paint recipe made with a different red gives a different orange.

### gamut mapping
**Meaning:** Converting colors from a wider color space to a narrower one so that out-of-range colors are brought inside without obvious clipping or hue shifts. It matters when wide-gamut masters go to standard screens.
**Usage:** "The neon signs turn into flat blobs in the SDR version, fix the gamut mapping."
**Related:** color primaries, tone mapping, ACES, SDR
**Plain:** Some screens can't show the richest colors, so those are adjusted to the closest ones the screen can manage.
**Simple:** Copying a painting with a smaller box of crayons: you pick near matches and keep the shading visible.

### nits (candela per square meter)
**Meaning:** The common name for candela per square meter, a unit of screen luminance. HDR masters and displays are described by their peak and average nit levels, and a display that cannot reach them must tone map.
**Usage:** "It was mastered at 1000 nits, but this TV tops out far lower."
**Related:** MaxCLL and MaxFALL, SDR, tone mapping, HDR
**Plain:** Nits measure how bright a screen glows. More nits means it can show more dazzling highlights.
**Simple:** A phone that stays readable in sunshine puts out more nits than one that fades away.

### MaxCLL and MaxFALL
**Meaning:** HDR10 static metadata values. MaxCLL is the brightest single pixel in the whole video and MaxFALL the highest average brightness of any one frame, both in nits. Displays may use them to plan tone mapping.
**Usage:** "The delivery spec wants MaxCLL and MaxFALL filled in, run the analysis on the final render."
**Related:** nits, HDR10, tone mapping, mastering display metadata
**Plain:** Two numbers attached to a bright-range video: how bright the brightest dot gets and how bright the brightest whole picture gets.
**Simple:** Like telling a mover the heaviest single item and the heaviest full box before they plan the job.

### SDR (standard dynamic range)
**Meaning:** Conventional video brightness and contrast, typically BT.709 color with a reference display around 100 nits. It remains the safe default that nearly every player shows correctly, and HDR content is often tone mapped down to it.
**Usage:** "Export an SDR version too, half our viewers won't see HDR."
**Related:** nits, tone mapping, HDR, BT.709
**Plain:** SDR, or standard dynamic range, is ordinary video, without the extra bright highlights of newer HDR screens.
**Simple:** A regular lamp rather than one that can also flare like sunlight.

### color metadata tags (primaries, transfer, matrix)
**Meaning:** Fields in a video stream or container that declare its color primaries, transfer function and YUV matrix. Players rely on them to convert correctly, and missing or wrong values make them guess and shift the colors.
**Usage:** "The upload looks faded, check what ffprobe reports for transfer and matrix."
**Related:** color primaries, washed-out colors, color range, ffprobe
**Plain:** These are labels in a video file that tell the player how to turn the stored numbers back into the right colors.
**Simple:** A recipe that says whether "cup" means the American or the metric one. Guess wrong and the cake changes.

### washed-out colors
**Meaning:** A symptom where video looks gray, flat or pale. Common causes are limited and full range mismatches, HDR shown on an SDR path without tone mapping, and wrong color tags.
**Usage:** "The blacks are gray on stream, it's probably full versus limited range."
**Related:** color range, color metadata tags, tone mapping, SDR
**Plain:** The video looks faded, as if seen through fog, usually because two settings disagree about how to read the colors.
**Simple:** A photocopy of a photocopy, where black has turned into gray.

### pan, tilt and zoom (camera moves)
**Meaning:** Pan rotates the camera left or right, tilt rotates it up or down, and zoom changes the focal length to enlarge or widen the view. PTZ cameras do all three by remote control.
**Usage:** "Start wide, then slowly pan to the guest and zoom in."
**Related:** PTZ camera, focal length, shot size, gimbal
**Plain:** These are the three basic camera moves: turning sideways, looking up or down, and getting closer with the lens.
**Simple:** Shaking your head "no" is a pan, nodding "yes" is a tilt, and using binoculars is a zoom.

### shot size (wide, medium, close-up)
**Meaning:** How large the subject appears in the frame, from a wide shot showing the setting through a medium shot from about the waist to a close-up of the face. Directors call them to control emphasis and variety.
**Usage:** "Give me a close-up on the guest, camera two stays on the wide."
**Related:** focal length, lead room, rule of thirds, 180-degree rule
**Plain:** It means how near the picture seems: the whole room, a person from the waist up, or just a face.
**Simple:** Seeing a friend across the park, across the table or nose to nose.

### rule of thirds
**Meaning:** A framing guideline that divides the picture into a three by three grid and places eyes, horizons or subjects on the lines or their crossings. It is a starting point, not a fixed law.
**Usage:** "Move the camera so your eyes sit on the top third line."
**Related:** lead room, shot size, framing grid, 180-degree rule
**Plain:** Imagine the screen cut into nine boxes and put the important things where the lines are, not dead center.
**Simple:** Like drawing a tic-tac-toe grid over the view and placing the person on one of the lines.

### lead room (looking room)
**Meaning:** Space left in the frame in the direction a person looks or moves, often discussed together with headroom above them. Without it the subject seems to crowd the edge of the picture.
**Usage:** "They're looking left, so shift them right and give them some lead room."
**Related:** rule of thirds, shot size, headroom, 180-degree rule
**Plain:** Leave some empty space in front of where someone is looking, so they don't seem squashed against the side.
**Simple:** A runner in a photo looks better with track ahead of them than with their nose touching the border.

### 180-degree rule
**Meaning:** Keeping all cameras on one side of an imaginary line between two subjects, so each stays on the same side of the screen across cuts. Crossing the line makes people appear to swap places.
**Usage:** "Don't put camera three behind the host, you'll break the 180 rule."
**Related:** shot size, jump cut, multicam editing, rule of thirds
**Plain:** Film two people talking from one side only, so the person on the left stays on the left.
**Simple:** Watching a soccer match from one stand, a team attacks the same direction. Jump to the opposite stand and it flips.

### gimbal
**Meaning:** A motorized mount that senses movement and rotates the camera on up to three axes to keep it level and steady while the operator walks. It must be balanced, and it does not remove up-and-down bounce completely.
**Usage:** "Balance the camera on the gimbal first or the motors will overheat."
**Related:** image stabilization, pan, tilt and zoom, action camera
**Plain:** A gimbal is a handheld holder with motors that keeps the camera steady when you move.
**Simple:** A chicken's head stays still while you move its body. A gimbal does that for a camera.

### image stabilization (OIS, EIS)
**Meaning:** Reducing camera shake in video. Optical stabilization moves a lens element or sensor to counter motion, while electronic stabilization shifts and crops the image in software, losing some field of view.
**Usage:** "Turn off EIS on the tripod shot, it's cropping and making the picture wobble."
**Related:** gimbal, camera sensor, action camera, motion blur
**Plain:** Stabilization makes shaky handheld video look calmer, either with moving parts or by trimming the edges cleverly.
**Simple:** Carrying a full cup while your hand adjusts to every step so it doesn't slosh.

### action camera (GoPro)
**Meaning:** A small rugged camera with a wide-angle lens, mounted on a helmet, bike or board, often with strong stabilization and live streaming support. Heat and battery life limit long sessions.
**Usage:** "Run the action cam on external power or it'll die halfway through the ride stream."
**Related:** image stabilization, webcam, focal length, mobile streaming
**Plain:** A tiny tough camera you strap to your head or bike to film while your hands are busy.
**Simple:** Like an extra pair of eyes stuck to your helmet that doesn't mind rain or bumps.

### webcam
**Meaning:** A small camera connected to or built into a computer for calls and streams, usually controlled through standard USB video drivers. Automatic exposure and white balance may need locking to stop the picture shifting mid-stream.
**Usage:** "Disable auto exposure on the webcam, it pumps every time the game screen changes."
**Related:** UVC, DSLR and mirrorless as webcam, camera sensor, autofocus
**Plain:** A webcam is the little camera on or above a computer screen used for video calls.
**Simple:** The peephole through which people on the other end see you at your desk.

### DSLR and mirrorless as webcam (clean HDMI)
**Meaning:** Using a photo camera as a video source, through a capture card or vendor software. Clean HDMI means the output carries only the picture, without focus boxes or menus. Overheating, auto power-off and battery life need checking.
**Usage:** "Enable clean HDMI, viewers can see your shutter speed in the corner."
**Related:** webcam, capture card, focal length, aperture
**Plain:** A good photo camera can serve as a webcam, if you can get its picture out without the on-screen symbols.
**Simple:** Showing guests the window view without the stickers on the glass.

### UVC (USB Video Class)
**Meaning:** The USB standard for video devices that lets operating systems use webcams and many capture cards with built-in drivers. It also defines common controls such as exposure and white balance.
**Usage:** "It's a UVC capture card, so it should just appear as a camera on any laptop."
**Related:** webcam, capture card, MJPEG, UAC
**Plain:** UVC is a shared rule that lets cameras plugged in by USB work without installing anything extra.
**Simple:** Like a standard wall socket: any lamp that follows it simply works.

### IP camera (network camera)
**Meaning:** A camera with its own network address that encodes video itself and serves or pushes it over the network, commonly with RTSP. Streamers and security systems pull its feed into recording or production software.
**Usage:** "Add the IP camera as a media source using its RTSP address."
**Related:** RTSP, ONVIF, NVR and DVR, Power over Ethernet
**Plain:** A network camera sends its pictures over your network, like a small computer with a lens. IP means internet protocol.
**Simple:** Instead of a cable to one screen, it has its own address that other devices can visit to watch.

### ONVIF
**Meaning:** An open industry standard, developed by the ONVIF forum, for how network video devices are discovered, configured, controlled and streamed across vendors. Support is split into profiles, so check which one a device implements.
**Usage:** "The recorder finds the camera over ONVIF, but pan and tilt need the right profile."
**Related:** IP camera, RTSP, NVR and DVR, PTZ camera
**Plain:** ONVIF is a common language that lets security cameras and recorders from different makers work together.
**Simple:** Like a universal remote agreement, so one recorder can talk to cameras of many brands.

### NVR and DVR (surveillance recorders)
**Meaning:** An NVR records video from network cameras that already encode it. A DVR takes analog or coaxial camera signals and encodes them itself. Both store, search and play back footage.
**Usage:** "Those old coax cameras need a DVR, the NVR only talks to IP ones."
**Related:** IP camera, ONVIF, RTSP, retention period
**Plain:** These are boxes that save security camera footage. NVR is for network cameras, DVR for older cable cameras.
**Simple:** One clerk files letters that arrive already typed, the other has to type up handwritten ones first.

### HDMI
**Meaning:** High-Definition Multimedia Interface, a connector carrying uncompressed or lightly compressed digital video and audio between consumer devices. It is short-range, non-locking and may enforce HDCP copy protection.
**Usage:** "That HDMI run is too long, use SDI or an extender."
**Related:** DisplayPort, SDI, HDCP, capture card
**Plain:** HDMI is the common cable that carries picture and sound to a TV or screen.
**Simple:** The garden hose between camera and screen: fine across a room, weak over a very long distance.

### DisplayPort
**Meaning:** A digital display interface common on computers and monitors, carrying video and audio with high resolutions and refresh rates. It can drive several monitors from one port and also runs over USB-C.
**Usage:** "Use DisplayPort for the high refresh monitor and keep HDMI for the capture card."
**Related:** HDMI, refresh rate, USB-C alternate mode, multi-stream transport
**Plain:** DisplayPort is a computer screen cable, a cousin of HDMI, often used for fast gaming monitors.
**Simple:** Two kinds of plug for the same job, like two bottle caps with different threads.

### HDMI splitter
**Meaning:** A device that duplicates one HDMI input to several outputs, for example a monitor and a capture card. All outputs may be limited to the format the weakest display supports, depending on how it negotiates.
**Usage:** "Since adding the splitter we only get 60 Hz, it's matching the capture card."
**Related:** HDMI, handshake, capture card, EDID
**Plain:** A splitter sends the same picture from one cable to two or more screens or devices.
**Simple:** A headphone splitter for video: two people get the same show from one player.

### converter box (SDI to HDMI converter)
**Meaning:** A small device that changes a video signal from one interface to another, such as professional SDI to HDMI or back. Some also scale or change frame rate, and a plain one passes only formats both sides support.
**Usage:** "Put a converter at the monitor end so we can run SDI across the hall."
**Related:** SDI, HDMI, capture card, video format detection
**Plain:** A converter box lets professional video gear and ordinary screens understand each other.
**Simple:** Like a travel plug adapter: the electricity is the same, the shape of the connection changes.

### video format detection (signal lock)
**Meaning:** A device sensing the resolution, frame rate and scan type of an incoming signal and locking to it. Lock is lost when the source changes format or the cable is marginal, which shows as a black frame or restart.
**Usage:** "The switcher shows no lock because the camera is outputting 25 fps and we're set to 60."
**Related:** no signal, handshake, frame rate, SDI
**Plain:** The equipment works out what kind of picture is coming in before it can show it.
**Simple:** Like tuning a radio until the station comes in clearly. Until then you get nothing useful.

### no signal
**Meaning:** The message or blank state shown when an input receives no usable picture. Check source power and output, cable, selected input, supported resolution and frame rate, and copy protection.
**Usage:** "Capture card says no signal, set the console to 1080p and reseat the HDMI."
**Related:** video format detection, handshake, HDCP, capture card
**Plain:** The screen or recorder is saying that no picture it can use is arriving.
**Simple:** A doorbell that stays silent: nobody pressed it, the wire is broken, or you're listening at the wrong door.

### handshake (HDMI handshake)
**Meaning:** The exchange when HDMI devices connect, where the source reads the display's capabilities and they authenticate HDCP if content is protected. A failed or repeated exchange causes black screens, flicker or wrong resolution.
**Usage:** "Power cycle the receiver, the HDMI handshake got stuck after sleep."
**Related:** HDCP, EDID, HDMI splitter, no signal
**Plain:** When two devices are connected by HDMI, they first agree on what picture to send. If they don't agree, the screen stays dark.
**Simple:** Two strangers working out which language they share before the conversation can start.

### refresh rate (Hz)
**Meaning:** How many times per second a display redraws, in hertz. It differs from the video's frame rate, and when the two don't divide evenly, frames are held unevenly and motion judders.
**Usage:** "24 fps footage judders on a 60 Hz screen, switch the output refresh rate to match."
**Related:** frame rate, judder, variable refresh rate, DisplayPort
**Plain:** Refresh rate is how often a screen updates its picture each second, measured in hertz (Hz).
**Simple:** A flipbook viewer that turns 60 pages a second, even if the artist only drew 30 different ones.

### embedded timecode (LTC and VITC)
**Meaning:** Time labels for each frame carried with the material. LTC is encoded as an audio-like signal on a wire or track, while VITC sits in the vertical blanking lines of the video. Editors use them to align sources.
**Usage:** "Feed LTC into the camera's spare audio channel so post can sync it."
**Related:** timecode, jam sync, clapperboard, dual-system sound
**Plain:** Every frame gets a time stamp that travels with the recording, either as a sound signal or hidden in the picture.
**Simple:** Like page numbers printed on each sheet, so two copies can be lined up exactly.

### jam sync
**Meaning:** Setting a device's timecode generator from a master source, after which it runs on its own. Several cameras and recorders then share matching time, though they drift and need re-jamming during long days.
**Usage:** "Re-jam all the cameras after lunch."
**Related:** embedded timecode, genlock, dual-system sound, clapperboard
**Plain:** All cameras and recorders get their clocks set to the same time from one source.
**Simple:** Friends setting their watches together in the morning, and checking again later because watches wander.

### clapperboard (slate)
**Meaning:** A board showing scene, take and roll, with a hinged stick that is snapped in view of the camera. The visible closing and the sharp sound give editors a common point to line up picture and audio.
**Usage:** "You forgot to clap on take four, I had to sync it by lip movement."
**Related:** dual-system sound, embedded timecode, jam sync, waveform
**Plain:** The striped board that snaps at the start of a shot helps match the sound to the picture later.
**Simple:** The editor finds the frame where the stick hits and the spike of the clap, and slides them together.

### dual-system sound
**Meaning:** Recording audio on a separate recorder while the camera records picture, then syncing them in post. It allows better microphones and levels, at the cost of keeping files, clocks and naming organized.
**Usage:** "We shoot dual-system, so keep the camera's scratch audio on for syncing."
**Related:** clapperboard, embedded timecode, jam sync, ADR
**Plain:** The picture and the good sound are recorded on two different devices and joined afterward.
**Simple:** One person films a speech while another records it up close, and later the two are matched.

### outside broadcast (OB van, OB truck)
**Meaning:** Producing live television away from the studio from a truck or van fitted with switching, audio, replay and transmission gear. Crews plug venue cameras and microphones into it and send out the finished program.
**Usage:** "The OB truck arrives at six, cabling has to be done by then."
**Related:** remote production, vision mixer, satellite uplink, intercom
**Plain:** A TV control room on wheels that drives to stadiums and events to broadcast from there.
**Simple:** A food truck for television: the whole kitchen comes to the event.

### remote production (REMI, at-home production)
**Meaning:** Producing a live event where cameras and microphones are on site but switching, mixing and graphics happen at a central facility, linked by contribution feeds. It saves travel but depends on reliable, low-latency links.
**Usage:** "We're doing this match REMI, only the camera crew goes to the venue."
**Related:** outside broadcast, cloud production, contribution feed, intercom
**Plain:** The cameras are at the event, but the people choosing and mixing the shots sit somewhere else.
**Simple:** A conductor leading musicians in another building through screens and headphones, with no time to lose on the line.

### cloud production
**Meaning:** Running switching, audio mixing, graphics and recording as software on cloud servers, operated from browsers or control panels. Capacity is rented per event, and latency, sync and uplink quality need planning.
**Usage:** "Spin up the cloud production stack an hour early and stop it after the show."
**Related:** remote production, SRT, vision mixer, virtual machine
**Plain:** The control room runs on rented computers over the internet instead of on equipment in a building.
**Simple:** Renting a fully equipped kitchen for one evening instead of building your own.

### run of show (rundown)
**Meaning:** The ordered, timed list of segments, clips, graphics and speakers for a live program. The whole crew follows it, and the director or producer updates timings as the show runs long or short.
**Usage:** "The sponsor slot moved up, update the rundown so graphics sees it."
**Related:** cue, teleprompter, intercom, technical rehearsal
**Plain:** It is the minute-by-minute plan of a live show, so everyone knows what comes next.
**Simple:** Like a wedding timetable: speeches at seven, cake at eight, and one person keeping everyone on it.

### cue
**Meaning:** A signal or marker that tells a person or system to start something, such as a countdown to the presenter, a go on a video clip, or a cue point in playback software.
**Usage:** "Wait for my cue before you roll the intro."
**Related:** run of show, intercom, tally light, IFB
**Plain:** A cue is the "now" signal that tells someone or something to begin.
**Simple:** The starting whistle at a race: nothing happens until it sounds.

### teleprompter
**Meaning:** A screen that scrolls the script in front of the camera lens, reflected on angled glass so the speaker reads while looking into the camera. Scroll speed is set by an operator, pedal or app.
**Usage:** "Slow the teleprompter down, they sound like they're racing."
**Related:** run of show, voice-over, IFB, cue
**Plain:** A teleprompter shows the words right where the camera is, so the presenter can read while looking at you.
**Simple:** Like song lyrics scrolling at karaoke, placed exactly where your eyes should be.

### intercom (talkback)
**Meaning:** The closed voice system crew members use during a production, with channels or party lines for director, cameras, audio and others. It is separate from the program audio so the audience never hears it.
**Usage:** "Camera two, check your intercom, you're not answering."
**Related:** IFB, tally light, cue, run of show
**Plain:** The headsets the crew use to talk to each other during a show without viewers hearing.
**Simple:** Walkie-talkies backstage while the play goes on out front.

### IFB (interruptible foldback)
**Meaning:** An earpiece feed to on-air talent that carries program or mix-minus audio and lets the director or producer talk over it. Without mix-minus, remote presenters would hear their own voice delayed.
**Usage:** "I'll count you down on the IFB."
**Related:** intercom, mix-minus, cue, sidetone
**Plain:** It is the small earpiece through which a TV presenter hears instructions while live. IFB stands for interruptible foldback.
**Simple:** Like a prompter whispering in your ear during a speech, with the audience none the wiser.

### clean feed (program without graphics)
**Meaning:** A version of the program output without logos, captions and on-screen text, supplied so another broadcaster or editor can add their own. It may also omit commentary, depending on the agreement.
**Usage:** "Record a clean feed as well, the highlights team doesn't want our lower thirds."
**Related:** downstream keyer, bug, lower third, program and preview bus
**Plain:** The same show, but without any logos or writing on top.
**Simple:** Getting the photo before anyone stuck captions on it, so you can write your own.

### program and preview bus (PGM/PVW)
**Meaning:** The two rows on a vision mixer. Program holds the source on air now, preview holds the next one for checking, and a cut or transition swaps it onto program.
**Usage:** "Line up camera three on preview and take it on my count."
**Related:** vision mixer, tally light, studio mode, video transition
**Plain:** One screen shows what viewers see, the other what will be shown next.
**Simple:** A DJ plays one record to the room while cueing the next in headphones.

### downstream keyer (DSK)
**Meaning:** A switcher stage that overlays graphics such as logos, clocks or lower thirds after the scene transitions, so they stay in place while the pictures underneath change.
**Usage:** "Put the sponsor logo on the DSK so it doesn't vanish on every cut."
**Related:** alpha channel, luma key, bug, vision mixer
**Plain:** A DSK lays text or logos on top of the finished picture, and they stay there when cameras change.
**Simple:** A sticker on the TV screen: the program changes behind it, the sticker doesn't.

### alpha channel (key and fill)
**Meaning:** Per-pixel transparency information for graphics. In broadcast hardware it is often sent as two signals, fill with the colors and key as a grayscale matte telling the switcher how opaque each pixel is.
**Usage:** "The lower third has a black box behind it, the key signal isn't connected."
**Related:** downstream keyer, luma key, ProRes 4444, lower third
**Plain:** It records which parts of a graphic are see-through, so only the title shows over the video.
**Simple:** A stencil: one sheet says what color to paint, the cut-out says where the paint goes.

### luma key
**Meaning:** Keying that makes pixels transparent according to brightness, for example dropping a black background behind white text or a light flare. It fails when the subject shares the brightness being removed.
**Usage:** "The smoke clip is on black, just luma key it over the shot."
**Related:** chroma key, alpha channel, downstream keyer, luma
**Plain:** It removes the very dark or very bright parts of one picture so another shows through.
**Simple:** White chalk writing on a blackboard: make everything black vanish and only the words float over your video.

### picture-in-picture layout (PiP layout)
**Meaning:** A composition with a small video window inset over a full-screen source, such as a face camera over gameplay or a slide. Placement should avoid covering interface elements, captions and platform overlays.
**Usage:** "Move the PiP to the top right, it's hiding the game's health bar."
**Related:** OBS scene, facecam, split screen, safe area
**Plain:** A small picture sits in a corner of a bigger one, so you see both at once.
**Simple:** Like a postage stamp on an envelope, showing the presenter while the slides fill the rest.

### stinger transition
**Meaning:** A short animated video with transparency that wipes across the screen while the switcher cuts between sources underneath. The cut point has to be set to the moment the animation covers the whole frame.
**Usage:** "The old scene flashes through, move the stinger's transition point later."
**Related:** video transition, alpha channel, OBS scene, motion graphics
**Plain:** A quick animation, often with a logo, flies across the screen to hide the switch between two views.
**Simple:** A magician sweeps a cloth past, and when it's gone the scene behind has changed.

### bug (channel logo)
**Meaning:** In broadcasting, the small semi-transparent logo kept in a corner of the picture to identify the channel or stream. It is placed inside safe areas, and static bugs can contribute to screen burn-in.
**Usage:** "Keep the bug clear of where the platform puts its own buttons."
**Related:** downstream keyer, clean feed, safe area, lower third
**Plain:** The little logo in the corner of a TV picture is called a bug. It tells you which channel you're watching.
**Simple:** Like a maker's stamp in the corner of a plate, small and always there.

### ticker (crawl)
**Meaning:** A line of text scrolling horizontally along the bottom of the picture with headlines, scores or alerts, fed live from a graphics system. It must scroll slowly enough to read and survive small screens.
**Usage:** "The ticker still shows last night's score, refresh the feed."
**Related:** lower third, downstream keyer, bug, motion graphics
**Plain:** The moving strip of news or scores that slides along the bottom of the screen.
**Simple:** A paper ribbon of headlines pulled steadily past a window.

### slow motion (high frame rate capture)
**Meaning:** Recording at a higher frame rate than playback, so action is stretched in time, for example 120 fps played at 30 runs at quarter speed. It needs faster shutter speeds and more light, and usually loses live audio.
**Usage:** "Shoot the pour at 120 so we can slow it down cleanly."
**Related:** frame rate, exposure time, motion blur, frame interpolation
**Plain:** The camera takes many more pictures each second, and showing them at normal pace makes the action look slow.
**Simple:** A drop of water takes a blink to splash. With enough snapshots, you can watch it crown for several seconds.

### time-lapse
**Meaning:** Capturing frames at long intervals and playing them at normal frame rate, compressing hours into seconds. Fixed exposure and white balance help avoid flicker between frames.
**Usage:** "Set the camera to one frame every ten seconds for the stage build time-lapse."
**Related:** slow motion, frame rate, flicker, interval shooting
**Plain:** One picture is taken every so often, and played together they make slow changes look fast.
**Simple:** A flower opening over a whole day unfolds before your eyes in a few seconds.

### SMPTE color bars
**Meaning:** A standard test image of colored and gray bars defined by SMPTE, the Society of Motion Picture and Television Engineers. Used with test tone, it verifies that levels and colors survive a signal chain and helps adjust monitors.
**Usage:** "Send bars and tone down the link before the show so the far end can line up."
**Related:** test pattern, waveform monitor, color correction, broadcast quality
**Plain:** The striped color screen TV crews use to check that equipment shows colors and brightness correctly.
**Simple:** Like a printer test page: if a stripe looks wrong, something on the way needs adjusting.

### slate (holding slate, standby screen)
**Meaning:** A still image or loop shown when the live program is not yet on, paused or lost. Encoders and packagers can insert it automatically on signal loss so viewers don't see a dead player.
**Usage:** "If the venue feed drops, the packager should switch to the slate."
**Related:** failover, no signal, ingest, ad insertion
**Plain:** A waiting picture, such as "starting soon", shown when there's nothing live to show.
**Simple:** The sign hung on a shop door saying "back in five minutes" instead of leaving people puzzled.

### test pattern (test signal)
**Meaning:** A generated picture, tone or counter fed into a stream or signal chain to check connectivity, levels, sync and scaling without a real source. Moving elements reveal freezes, and flash-and-beep patterns reveal audio offset.
**Usage:** "Push the FFmpeg test source to ingest first and see if the key works."
**Related:** SMPTE color bars, lip sync, ingest, glass-to-glass latency
**Plain:** An artificial picture or beep used to check that everything is connected before the real show.
**Simple:** Saying "one, two, three" into a microphone before the speech starts.

### MADI
**Meaning:** Multichannel Audio Digital Interface, standardized as AES10, which carries many channels of digital audio, up to 64 at 48 kHz, over one coaxial or fiber link. It connects stage boxes, consoles and broadcast trucks.
**Usage:** "One MADI fiber takes all the stage inputs to the truck."
**Related:** AES3, audio over IP, outside broadcast, SFP and fiber in broadcast
**Plain:** MADI sends dozens of sound channels down a single professional cable.
**Simple:** Instead of a thick bundle of wires from the stage, one thin cable carries every microphone.

### AES3 (AES/EBU)
**Meaning:** A professional standard for carrying two channels of digital audio over one balanced cable, coax or optical link, with the clock embedded in the signal. It is a studio counterpart of consumer S/PDIF.
**Usage:** "Feed the transmitter over AES3 so there's no extra conversion."
**Related:** XLR, MADI, word clock, S/PDIF
**Plain:** A professional way to pass stereo sound as numbers from one studio device to another.
**Simple:** Handing over the sheet of exact figures instead of reading them aloud and having them retyped.

### SFP and fiber in broadcast
**Meaning:** SFP modules are small pluggable transceivers that let broadcast gear send SDI or IP video over optical fiber. Fiber covers long distances and is immune to electrical interference, but module type, wavelength and connectors must match.
**Usage:** "The link is dark because one end has a single-mode SFP and we ran multimode."
**Related:** SDI, SMPTE ST 2110, MADI, outside broadcast
**Plain:** Small plug-in parts turn video signals into light, which travels long distances through thin glass cables.
**Simple:** Flashing a flashlight down a very long glass tube, with a matching reader at the other end.

### broadcast quality
**Meaning:** Meeting a broadcaster's technical delivery requirements, such as resolution, frame rate, codec, legal video levels, loudness and captions. There is no single universal standard, so the buyer's specification decides.
**Usage:** "'Broadcast quality' means nothing here, ask the channel for their delivery spec."
**Related:** EBU R 128, quality control, legal levels, mezzanine file
**Plain:** The file or feed is good enough, by written technical rules, for a TV channel to air it.
**Simple:** Like a parcel that must fit the courier's size and weight limits before they'll take it.
