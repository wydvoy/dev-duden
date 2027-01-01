# Podcasting and Voice Audio

Podcast feeds and measurement, microphones, recording practice and audio processing for spoken content.

### podcast RSS feed
**Meaning:** An XML file that lists a podcast's episodes and metadata and that podcast apps poll for updates. It makes podcasting an open format: a show can appear in many apps while its creator controls one feed address.
**Usage:** "Leave a 301 redirect when you move hosts, or subscribers stay on the old podcast RSS feed."
**Related:** podcast enclosure, podcast hosting, Podcasting 2.0
**Plain:** A list of episodes that podcast apps check regularly to see if there is something new.
**Simple:** A noticeboard outside the club that every member's app walks past to look for new posters.

### podcast enclosure (enclosure tag)
**Meaning:** The RSS element that points to an episode's media file and states its URL, size in bytes and MIME type. Apps use it to download or stream the episode, so the host should support HEAD and byte-range requests.
**Usage:** "Validation fails because the podcast enclosure has no MIME type."
**Related:** podcast RSS feed, range requests, podcast GUID
**Plain:** The part of the episode list that says where the sound file is, how big it is and what type it is.
**Simple:** The parcel label on a listing: where to collect it, how heavy it is and what is inside.

### podcast GUID (episode GUID)
**Meaning:** A globally unique identifier in the feed that apps use to recognise an episode. If it changes after publication, apps may treat the episode as new and show or download it again.
**Usage:** "Don't derive the podcast GUID from the title, fixing a typo would duplicate the episode."
**Related:** podcast RSS feed, podcast enclosure, idempotency
**Plain:** A permanent ID for each episode, so apps know which ones they already have.
**Simple:** A library book's barcode: the cover can change, but the scanner still knows the book.

### Podcasting 2.0 (podcast namespace)
**Meaning:** A community effort that adds open RSS tags to podcast feeds for features such as transcripts, chapters, credits and listener payments. Apps ignore tags they do not know, so support varies between them.
**Usage:** "Add the Podcasting 2.0 transcript tag, several apps will pick up the captions from it."
**Related:** podcast RSS feed, WebVTT, chapter markers
**Plain:** Extra open features for podcasts, such as text transcripts and chapters. Not every app shows all of them.
**Simple:** Adding new labels to a food package: old shops still sell it, newer ones can read more.

### podcast hosting (podcast host)
**Meaning:** A service that stores episode files, generates the RSS feed, serves downloads and reports statistics. Directories such as Apple Podcasts mainly list the feed; for conventional audio shows, the files come from the host.
**Usage:** "The podcast hosting provider was down, so every app failed at once."
**Related:** podcast RSS feed, podcast download, CDN
**Plain:** The company that stores the episodes and hands them to every podcast app.
**Simple:** The bakery behind several cafés: the menus differ, but the bread comes from one oven.

### dynamic ad insertion in podcasts (DAI, podcast ad stitching)
**Meaning:** Inserting advertisements into an episode file when it is requested, chosen by factors such as location or date, instead of baking them in permanently. Different listeners can receive files of different length, which breaks fixed timestamps and chapters.
**Usage:** "Chapters drift by 30 seconds because dynamic ad insertion made the pre-roll longer."
**Related:** server-side ad insertion (SSAI) delivery, podcast download, ad pod
**Plain:** Adverts are added when you download the episode, so two people may hear different ones.
**Simple:** A magazine whose advert pages are slipped in at the kiosk, depending on the town.

### podcast download (IAB podcast measurement)
**Meaning:** The common audience metric for podcasts, counted from server logs after filtering bots, partial requests and repeats. A download shows that a file was delivered, not that someone listened.
**Usage:** "Raw hits are three times the podcast download count because players send many range requests."
**Related:** CDN logging, range requests, dynamic ad insertion in podcasts
**Plain:** A count of how often an episode was fetched. It does not prove that anyone listened.
**Simple:** Counting newspapers dropped at doors, without knowing who read them.

### double-ender (local recording)
**Meaning:** A remote interview technique where each participant's audio is recorded on their own device and the files are combined later. It avoids call compression and dropouts, but separate clocks can drift and need aligning.
**Usage:** "The call glitched, but we have a double-ender, so the published audio is clean."
**Related:** multitrack recording, audio clock, lip-sync measurement
**Plain:** Each person records themselves, and the good-quality recordings are joined afterwards.
**Simple:** Two people each filming their side of a phone call, then playing both films together.

### multitrack recording (separate tracks per speaker)
**Meaning:** Recording every microphone or source onto its own track instead of one mixed file. Problems on one voice can then be fixed without affecting the others.
**Usage:** "Turn on multitrack recording so we can cut the cough without losing the answer."
**Related:** double-ender, isolated recording, digital audio workstation
**Plain:** Every voice is saved separately, so you can fix one without touching the rest.
**Simple:** Keeping salad ingredients in separate bowls so anyone can still remove the onions.

### mix-minus (N-1 mix)
**Meaning:** A return feed that contains the full programme except the recipient's own signal. It lets remote guests hear everyone else without hearing their own delayed voice as an echo.
**Usage:** "The caller hears themselves because we sent the full mix instead of a mix-minus."
**Related:** echo cancellation, virtual audio device, audio mixing
**Plain:** You send a guest all the sound except their own voice, so they do not hear an echo.
**Simple:** A group photo sent to each person with only themselves cropped out.

### noise gate (gate)
**Meaning:** An audio processor that silences or lowers a signal while it stays below a threshold. It removes background sound between phrases, but not while someone speaks, and a threshold set too high cuts off word endings.
**Usage:** "Lower the noise gate threshold, it's swallowing the ends of your sentences."
**Related:** noise suppression, limiter (audio), dynamic range compression (audio)
**Plain:** It closes the microphone when nobody is speaking, so the room noise disappears between sentences.
**Simple:** A door that opens only for a firm knock and ignores the wind.

### de-esser
**Meaning:** A processor that reduces harsh "s" and "sh" sounds by turning down a narrow high-frequency range only when it becomes too strong. Overuse makes a speaker seem to lisp.
**Usage:** "Add a light de-esser after the compressor, the sibilance got sharper."
**Related:** equalizer, dynamic range compression (audio), pop filter
**Plain:** It softens sharp hissing sounds in speech without making the whole voice dull.
**Simple:** Sunglasses that darken only when a bright flash appears.

### equalizer (EQ, equalisation)
**Meaning:** A tool that raises or lowers chosen frequency ranges of a sound. In voice work, a high-pass filter removes rumble and small cuts reduce muddiness or harshness.
**Usage:** "Use the equalizer to cut below 80 Hz, the desk thumps are all down there."
**Related:** de-esser, gain staging, digital audio workstation
**Plain:** It makes the low, middle or high parts of a sound louder or quieter.
**Simple:** Adjusting the bass and treble knobs on a stereo, only with many more knobs.

### audio clipping (digital clipping)
**Meaning:** Distortion that occurs when a signal exceeds the highest level a system can represent and its peaks are cut flat. Turning a clipped recording down later does not restore the lost waveform.
**Usage:** "That crackle is audio clipping at the input, so lower the mic gain and record again."
**Related:** gain staging, true peak, limiter (audio)
**Plain:** The sound is too loud for the equipment, so it crackles. Making it quieter later does not repair it.
**Simple:** A tall person in a photo with the top of their head outside the frame.

### gain staging
**Meaning:** Setting the level at every step of an audio chain so the signal stays well above the noise but below clipping. An error at an early stage is carried through everything that follows.
**Usage:** "Fix the gain staging at the interface instead of boosting 20 dB in post."
**Related:** audio clipping, noise floor, audio interface
**Plain:** Choosing a sensible loudness at each step, so the sound is neither noisy nor distorted.
**Simple:** Passing water along a line of cups: too little gets lost, too much spills at the first cup.

### room tone
**Meaning:** A recording of the quiet background sound of a location with nobody speaking. Editors lay it under gaps and cuts, because total digital silence sounds like a dropout.
**Usage:** "Record thirty seconds of room tone before the guest leaves."
**Related:** noise floor, multitrack recording, NLE
**Plain:** A recording of an "empty" room. It fills gaps so that cuts are not noticeable.
**Simple:** Keeping a spare tin of the wall paint to touch up the patches invisibly.

### cardioid pattern (microphone polar pattern)
**Meaning:** A microphone pickup pattern that is most sensitive at the front and least sensitive at the rear. Other patterns include omnidirectional and figure-8, and the choice decides how much room and keyboard sound gets in.
**Usage:** "Put the keyboard behind the mic, it's a cardioid pattern and rejects sound from there."
**Related:** condenser vs dynamic microphone, noise suppression
**Plain:** The microphone mainly hears what is in front of it and hears little from behind.
**Simple:** A torch beam for sound: bright ahead, dark behind.

### condenser vs dynamic microphone
**Meaning:** Two common microphone types. Condensers use a charged diaphragm, need power and capture fine detail, while dynamics use a moving coil, need more gain and are often more forgiving in untreated rooms.
**Usage:** "In that echoey office, a dynamic microphone close to the mouth will beat the expensive condenser."
**Related:** phantom power, cardioid pattern, gain staging
**Plain:** One type picks up more fine detail, and the other is sturdier and often better in noisy rooms.
**Simple:** A fine paintbrush against a thick marker: one shows every hair, the other forgives a shaky hand.

### phantom power (48 V)
**Meaning:** A DC supply, usually 48 volts, sent through a balanced microphone cable to power condenser microphones and active devices. It comes from the audio interface or mixer and must be switched on there.
**Usage:** "No signal from the condenser? Check that phantom power is enabled on input one."
**Related:** condenser vs dynamic microphone, audio interface
**Plain:** Power for a microphone that travels through its own sound cable, so it needs no battery.
**Simple:** Like a desk phone that works without a wall plug because the phone line feeds it.

### audio interface (USB audio interface)
**Meaning:** A device that connects microphones, instruments and speakers to a computer, containing preamps and converters between analogue and digital signals. Its driver and buffer size strongly influence monitoring delay.
**Usage:** "Plug the mic into the audio interface, not the laptop jack, and set both to 48 kHz."
**Related:** ASIO, phantom power, gain staging, sampling rate
**Plain:** A box that turns microphone sound into data for a computer, and back into sound for speakers.
**Simple:** An interpreter between a singer who speaks electricity and a computer that speaks numbers.

### pop filter (plosive filter)
**Meaning:** A mesh or foam screen between mouth and microphone that disperses bursts of air from sounds like "p" and "b". These plosives otherwise cause low-frequency thumps that are awkward to repair.
**Usage:** "Those thumps are plosives, add a pop filter and speak slightly past the mic."
**Related:** equalizer, de-esser, cardioid pattern
**Plain:** A small screen that stops puffs of breath from hitting the microphone and making a thump.
**Simple:** A sieve under a tap: the water still arrives, but the hard splash is gone.

### VST plugin (Virtual Studio Technology, VST3)
**Meaning:** An audio effect or instrument in Steinberg's widely supported plugin format, loaded inside a host such as an audio workstation or OBS. Alternatives include Apple's Audio Units, AAX for Pro Tools and the open CLAP format.
**Usage:** "Ship the compressor as a VST plugin and an Audio Unit so both platforms are covered."
**Related:** digital audio workstation, equalizer, plugin lifecycle
**Plain:** An add-on that gives music or audio software a new effect or instrument.
**Simple:** A new lens that clips onto many different cameras.

### ASIO (Audio Stream Input/Output)
**Meaning:** A low-latency audio driver interface from Steinberg, used mainly on Windows, that gives professional software a direct path to an audio device instead of the normal system mixer. Smaller buffers cut delay but raise the risk of crackling.
**Usage:** "Switch the DAW to ASIO and drop the buffer to 128 samples for live monitoring."
**Related:** audio interface, digital audio workstation, sampling rate
**Plain:** A fast route between music software and sound hardware, so you hear yourself with little delay.
**Simple:** An express lift that skips the lobby where everyone else has to queue.

### text-based editing (transcript editing)
**Meaning:** Editing audio or video by changing its transcript: deleting words in the text removes the matching part of the recording. It depends on accurate word timestamps, and cuts still need checking by ear.
**Usage:** "Do the rough cut with text-based editing, then smooth the joins in the timeline."
**Related:** Speech-to-text (STT, ASR), NLE, room tone
**Plain:** You edit a recording like a document. Delete a sentence, and that part of the sound disappears too.
**Simple:** Crossing out a line in a script and having the actor instantly forget it.

### WAV (Waveform Audio File Format, Broadcast Wave)
**Meaning:** A RIFF-based audio container that usually holds uncompressed PCM. Classic WAV files are limited to about 4 GB by 32-bit size fields, and Broadcast Wave adds production metadata such as a time reference.
**Usage:** "Record to WAV and only make the MP3 at the very end."
**Related:** PCM, FLAC, sampling rate, bit depth (audio)
**Plain:** A sound file that usually keeps every detail. It is large, so it suits recording more than sharing.
**Simple:** The original clay sculpture, kept safe while small plaster copies are handed out.

### DAW (digital audio workstation)
**Meaning:** Software for recording, editing and mixing audio on a timeline of tracks, such as Reaper. Podcasters use it to cut mistakes, set levels, apply effects and export the finished episode.
**Usage:** "Drop each speaker on a separate track in the DAW so we can clean them up one by one."
**Related:** multitrack recording, audio plugin, mixing, master bus
**Plain:** A DAW, short for digital audio workstation, is a program for recording and editing sound. You can stack voices and music and change each one on its own.
**Simple:** It's like a word processor for sound: you can cut out a cough, move a sentence and paste in an intro.

### waveform (audio waveform)
**Meaning:** The drawn shape of an audio signal's amplitude over time, shown on each track in an editor. Editors read it to find pauses, clicks and clipped peaks and to place cuts precisely.
**Usage:** "Zoom into the waveform and cut in the quiet gap between the two words."
**Related:** amplitude, clipping, DAW, spectrogram
**Plain:** A waveform is the squiggly picture of a recording. Tall parts are loud and flat parts are quiet.
**Simple:** Like a heartbeat line on a hospital monitor, you can see where something happened. A flat stretch means nobody was talking.

### decibel (dB)
**Meaning:** A logarithmic unit that expresses the ratio between two sound or signal levels. In audio work, about 6 dB doubles or halves the amplitude, and an absolute figure only makes sense with a reference such as dBFS or dB SPL.
**Usage:** "Pull the music down by 12 dB so it sits under the voice."
**Related:** dBFS, loudness, audio gain, headroom
**Plain:** The decibel, written dB, is the unit for how much louder or quieter one sound is than another. The scale grows in steps that multiply, not add.
**Simple:** It works like counting zeros: every 20 dB means the sound wave is ten times bigger, and another 20 dB makes it ten times bigger again.

### dBFS (decibels relative to full scale)
**Meaning:** The level scale of digital audio, where 0 dBFS is the largest value a fixed-point format can hold and all normal levels are negative. Anything pushed above it in such a format is clipped.
**Usage:** "Keep the voice peaking around -10 dBFS and you'll never hit the ceiling."
**Related:** clipping, headroom, decibel, true peak
**Plain:** dBFS measures digital sound levels downward from the loudest value possible. Zero is the limit, and numbers with a minus sign are quieter.
**Simple:** It's like measuring how far your head is below a ceiling. At zero you touch it, and pushing higher flattens the top of the sound.

### headroom (audio headroom)
**Meaning:** The space in decibels between the loudest peak of a signal and the point where it clips. Leaving headroom while recording means a sudden laugh or shout survives without distortion.
**Usage:** "Turn the input down a bit, we have almost no headroom and the guest laughs loudly."
**Related:** clipping, dBFS, audio gain, limiter
**Plain:** Headroom is the safety margin above your normal recording level. It catches unexpected loud moments so they don't come out crackly.
**Simple:** Pour a glass only three quarters full, and a sudden bump won't spill the drink.

### noise floor (audio noise floor)
**Meaning:** The level of constant background noise in a recording, coming from the room, fans, cables and electronics when nobody speaks. Anything quieter than it gets buried, and heavy compression or gain raises it along with the voice.
**Usage:** "The noise floor jumps when the air conditioner kicks in, so switch it off while we record."
**Related:** signal-to-noise ratio, hiss, noise gate, noise reduction
**Plain:** The noise floor is the sound you still hear when everyone is silent. The lower it is, the cleaner the recording.
**Simple:** In a quiet field you can hear a whisper, but next to a running fridge the whisper disappears into the hum.

### signal-to-noise ratio (audio SNR)
**Meaning:** The difference in level between the wanted sound, usually a voice, and the background noise, given in decibels. Speaking closer to the microphone raises it more effectively than turning up the gain, which boosts noise too.
**Usage:** "Move the mic closer to your mouth, the SNR is terrible from across the desk."
**Related:** noise floor, proximity effect, audio gain, noise reduction
**Plain:** Signal-to-noise ratio, or SNR, says how clearly a voice stands out from the noise around it. A higher number sounds cleaner.
**Simple:** Talking to a friend at arm's length in a busy café is easy. From across the room, their words mix into the chatter.

### audio gain (input gain)
**Meaning:** The amplification applied to a microphone or line signal before it is recorded or processed. Set too low, the voice sits near the noise. Set too high, peaks clip and cannot be fully repaired afterward.
**Usage:** "Set the gain while the guest talks at full volume, not while they're mumbling a test."
**Related:** microphone preamp, clipping, headroom, fader
**Plain:** Gain is how much the weak microphone signal gets boosted on the way in. It decides how strong your recording is from the start.
**Simple:** It's like how sensitive your ear is set to be: too little and you miss soft words, too much and a shout hurts.

### volume vs gain
**Meaning:** Gain sets how strongly a signal is amplified on the way into the recording or processing chain, so it affects clipping and tone. Volume sets how loud the result is played or sent on, without changing what was captured.
**Usage:** "Turning up your headphone volume won't help, the gain on the interface is what's too low."
**Related:** audio gain, fader, clipping, makeup gain
**Plain:** Gain is how strongly your voice is picked up. Volume is how loud you hear it back.
**Simple:** Gain is how close a camera zooms when taking the photo, volume is how big you show the print. Enlarging the print doesn't fix a bad shot.

### fader
**Meaning:** A slider on a mixing desk or in software that sets how much of a channel's signal goes into the mix. It normally acts after gain and inserts, so moving it cannot remove clipping that happened earlier.
**Usage:** "Ride the fader on the guest channel, they keep leaning away from the mic."
**Related:** audio gain, mixing console, master bus, automation
**Plain:** A fader is a sliding control for how loud one voice or instrument is in the final sound.
**Simple:** Each person at a choir recording gets their own volume slider, and you nudge one down when that singer stands out.

### pan (panning)
**Meaning:** Setting how much of a sound goes to the left and right channels, which places it in the stereo picture. Podcasts usually keep voices near the center, since strong panning is tiring on headphones.
**Usage:** "Pan the two hosts only slightly left and right, not hard to one ear."
**Related:** mono and stereo, stereo image, master bus, fader
**Plain:** Panning decides whether a sound seems to come from the left, the middle or the right.
**Simple:** It's like seating speakers around a table: one a little to your left, one a little to your right.

### mono and stereo
**Meaning:** Mono audio has one channel, so every speaker plays the same signal. Stereo has separate left and right channels that can carry width and direction. Spoken word is often published in mono to halve the uncompressed data.
**Usage:** "Record each mic in mono, we only need stereo for the intro music."
**Related:** pan, joint stereo, downmix, surround channel layout
**Plain:** Mono is one sound track for both ears. Stereo has a different one for each ear, so things can seem to be left or right.
**Simple:** With stereo headphones a passing car moves from one ear to the other. In mono it only gets louder and quieter.

### audio bus (submix)
**Meaning:** A path that collects several channels so they can be processed and leveled together, for example all voices or all music. One compressor or fader on the bus then affects the whole group.
**Usage:** "Route all three mics to a voice bus and put the EQ there once."
**Related:** master bus, send and return, mixing, stem
**Plain:** An audio bus gathers several sounds into one group. You can then change the whole group with a single control.
**Simple:** Instead of dimming ten lamps one by one, you wire them to one switch for the living room.

### master bus (stereo out)
**Meaning:** The last channel in a mixer, where all tracks and buses come together before export or streaming. It is the usual place for final limiting and loudness metering.
**Usage:** "Put the limiter on the master bus so nothing goes over during the live show."
**Related:** audio bus, limiter, integrated loudness, mixdown
**Plain:** The master bus is the final stop for all the sound. Whatever comes out of it is what listeners hear.
**Simple:** Like the mouth of a river where all the side streams meet, anything done there affects all the water.

### send and return (aux send)
**Meaning:** A routing method where a copy of a channel's signal is sent to a shared effect, and the effect's output is mixed back in through a return channel. The original stays dry, and several channels can share one reverb.
**Usage:** "Don't insert reverb on every track, set up one return and send each voice to it."
**Related:** insert effect, audio bus, reverb, wet and dry signal
**Plain:** Send and return means sending a copy of a sound to an effect and adding the result back. The original sound stays as it was.
**Simple:** You photocopy a drawing, color only the copy and lay it faintly over the original. How much you send decides how strong it looks.

### insert effect
**Meaning:** An effect placed directly in a channel's signal chain, so the whole signal passes through it and comes out changed. EQ, compressors and gates are typically inserts, and their order in the chain changes the sound.
**Usage:** "Put the gate first in the inserts, before the compressor brings the room noise up."
**Related:** send and return, audio plugin, compressor, noise gate
**Plain:** An insert effect sits right in the path of one sound and changes all of it.
**Simple:** A coffee filter in the machine: all the water has to go through it before it reaches the cup.

### plugin (audio plugin)
**Meaning:** An add-on that runs inside a DAW or streaming app and provides an effect or instrument, such as a de-noiser or compressor. Common formats include VST and AU, and a crashing or slow plugin can take the host app down or add latency.
**Usage:** "The stream audio lags since I added that denoise plugin, try bypassing it."
**Related:** DAW, insert effect, VST, audio latency
**Plain:** A plugin is an extra tool you add to audio software, for example to remove noise or to make a voice sound fuller.
**Simple:** Like clip-on lenses for a phone camera: the phone stays the same, and each attachment adds one new ability.

### reverb
**Meaning:** The dense tail of reflections a room adds to a sound. In voice recording it is usually unwanted and hard to remove later, so people treat the room or mic closely, and add artificial reverb only for effect.
**Usage:** "The guest sounds like they're in a bathroom, ask them to move somewhere with curtains to cut the reverb."
**Related:** room tone, echo, acoustic treatment, audio restoration
**Plain:** Reverb is the ringing a room adds to your voice because sound bounces off the walls.
**Simple:** Clap in an empty stairwell and the sound hangs around. Clap in a room full of cushions and it stops at once.

### delay (audio delay)
**Meaning:** Either an effect that repeats a sound after a set time, or a time offset applied to a source to line it up with another. Streamers use the offset to make microphone audio match a camera picture that arrives late.
**Usage:** "Add a 200 millisecond delay on the mic, the camera is behind and the lips don't match."
**Related:** lip sync, audio latency, echo, sync offset
**Plain:** Audio delay means holding a sound back for a moment, either to make an echo or so it matches the picture.
**Simple:** If thunder in a video came before the lightning, you would hold the sound back a bit until both arrive together.

### compressor attack and release
**Meaning:** Attack is how quickly a compressor starts reducing level after the signal passes the threshold, and release is how quickly it stops afterward. Too fast can sound flat or pumping, too slow lets peaks through or keeps quiet words ducked.
**Usage:** "The background noise swells after every sentence, your release is too fast."
**Related:** compressor threshold and ratio, makeup gain, limiter, pumping
**Plain:** These settings control how fast an automatic volume control turns loud sound down and how fast it lets go again.
**Simple:** Like a driver's foot on the brake: attack is how fast you press it, release is how fast you lift off.

### compressor threshold and ratio
**Meaning:** The threshold is the level above which a compressor acts, and the ratio sets how strongly. At 4:1, every 4 dB of input above the threshold comes out as only 1 dB above it.
**Usage:** "Lower the threshold until the loud bits get caught, and keep the ratio gentle for speech."
**Related:** compressor attack and release, makeup gain, limiter, dynamic range
**Plain:** One setting decides when the automatic volume control kicks in, the other how hard it pushes loud sounds down.
**Simple:** A teacher who only steps in when the class gets louder than talking level, and then firmly or gently.

### makeup gain
**Meaning:** Extra level applied after a compressor to restore the loudness lost when it turned down the peaks. Because it raises everything, it also lifts quiet room noise.
**Usage:** "Add a few dB of makeup gain, the compressed voice is now quieter than the jingle."
**Related:** compressor threshold and ratio, noise floor, loudness normalization, limiter
**Plain:** After loud parts have been turned down, makeup gain turns the whole thing back up.
**Simple:** You trim the tallest bushes in a photo, then enlarge the photo so the garden fills the frame again, weeds included.

### sidechain compression (ducking)
**Meaning:** Compression where the level of one signal controls the gain of another, typically lowering music whenever the host speaks and raising it again in pauses. It saves drawing volume changes by hand.
**Usage:** "Set up ducking on the music bus so it drops automatically when someone talks."
**Related:** compressor attack and release, audio bus, voice-over, automation
**Plain:** Ducking turns the music down by itself when someone speaks and brings it back when they stop.
**Simple:** A polite radio in the kitchen that gets quieter each time you open your mouth.

### expander (audio expander)
**Meaning:** A dynamics processor that reduces the level of signals below a threshold, widening the gap between quiet and loud. It is gentler than a noise gate, turning room noise and breaths down instead of cutting them off.
**Usage:** "Swap the gate for an expander, the gate keeps chopping off the ends of words."
**Related:** noise gate, compressor threshold and ratio, noise floor, downward expansion
**Plain:** An expander makes quiet sounds even quieter, so background noise is less noticeable between words.
**Simple:** Like dimming the hallway light instead of switching it off: the clutter fades but nothing changes with a jolt.

### high-pass filter (low-cut filter)
**Meaning:** A filter that lets frequencies above a cutoff through and reduces those below it. On a voice it removes desk thumps, traffic rumble and handling noise, often with a cutoff somewhere around 80 to 100 Hz.
**Usage:** "Turn on the low cut on the mic channel, I can hear every truck outside."
**Related:** low-pass filter, equalizer, plosive, mains hum
**Plain:** A high-pass filter removes very deep sounds and keeps the higher ones. It gets rid of rumble without harming speech much.
**Simple:** Like a sieve that lets the voice through and holds back the heavy thuds from footsteps and passing trucks.

### low-pass filter (high-cut filter)
**Meaning:** A filter that keeps frequencies below a cutoff and reduces those above. Editors use it to tame hiss or to make audio sound muffled, as if heard through a wall, and converters rely on one to prevent aliasing.
**Usage:** "Put a low-pass on the flashback voice so it sounds far away."
**Related:** high-pass filter, equalizer, aliasing, hiss
**Plain:** A low-pass filter removes the very high sounds, which makes audio duller and softer.
**Simple:** Music from the neighbor's apartment: the deep beat comes through the wall, while the bright details stay behind.

### frequency response
**Meaning:** How strongly a microphone, speaker or headphone reproduces each frequency compared with the others, usually drawn as a curve. A flat curve is faithful, while bumps color the voice, for example with extra presence.
**Usage:** "This mic has a lift around 5 kHz in its frequency response, which is why voices sound so crisp."
**Related:** frequency, equalizer, proximity effect, microphone
**Plain:** Frequency response shows which low and high tones a device makes stronger or weaker.
**Simple:** Like tinted glasses: perfectly clear ones show true colors, tinted ones make some stand out more than others.

### frequency (audio frequency, hertz)
**Meaning:** The number of vibration cycles per second, measured in hertz and heard as pitch. Human hearing spans roughly 20 Hz to 20 kHz, and EQ and filters work by boosting or cutting chosen parts of that range.
**Usage:** "Find the frequency of that whistle and notch it out with the EQ."
**Related:** equalizer, sample rate, spectrogram, pitch
**Plain:** Frequency is how fast the air vibrates. Fast vibration sounds high, slow vibration sounds deep. Hertz (Hz) means times per second.
**Simple:** A short guitar string trembles quickly and sounds high, a long thick one swings slowly and sounds low.

### spectrogram (spectral view)
**Meaning:** A display of audio with time across, frequency up and level as color or brightness. Editors use it to spot and paint out a cough, phone ring or whistle that a waveform does not show clearly.
**Usage:** "Switch to spectral view, the phone beep is that thin bright line near the top."
**Related:** waveform, FFT, audio restoration, frequency
**Plain:** A spectrogram is a colored picture showing which high and low tones are in a recording at each moment.
**Simple:** Like sheet music drawn by the computer: you can see a squeak sitting high up, apart from the voice.

### FFT (spectrum analyzer)
**Meaning:** The fast Fourier transform splits a short block of audio into its frequency components. Audio tools use it for live spectrum displays, noise reduction and spectral editing. A larger block shows finer pitch detail but reacts more slowly.
**Usage:** "Open the analyzer with a bigger FFT size, I need to separate the hum from the bass notes."
**Related:** spectrogram, frequency, equalizer, noise reduction
**Plain:** FFT, short for fast Fourier transform, is a calculation that tells which tones make up a sound. It drives the jumping bars in audio programs.
**Simple:** Like tasting a smoothie and listing how much banana, berry and milk went into it.

### mains hum (ground loop hum)
**Meaning:** A steady low buzz at the power grid frequency, 50 or 60 Hz, and its multiples. It often comes from a ground loop between connected devices or from audio cables running beside power cables.
**Usage:** "The hum stops when I unplug the laptop charger, so it's a ground loop."
**Related:** noise floor, XLR, balanced audio, high-pass filter
**Plain:** Mains hum is a deep constant buzz that leaks from the electricity supply into the sound.
**Simple:** Like hearing a fridge droning behind every sentence, except it travels through the cables.

### hiss (microphone hiss)
**Meaning:** A steady, broad noise heard mostly in the high frequencies, produced by microphone and preamp electronics. It becomes obvious when a quiet source or weak microphone needs a lot of gain.
**Usage:** "That dynamic mic needs so much gain on this interface that the hiss is louder than I'd like."
**Related:** noise floor, microphone preamp, audio gain, noise reduction
**Plain:** Hiss is the soft "shhh" under a recording, made by the electronics themselves.
**Simple:** When you crank up a stereo with nothing playing, you hear a rush like a distant shower.

### plosive
**Meaning:** A thump in a recording caused by the burst of air from sounds like p and b hitting the microphone capsule. A pop filter, windscreen or placing the mic slightly off to the side prevents most of it.
**Usage:** "Angle the mic a bit to the side, every 'podcast' is a plosive."
**Related:** pop filter, proximity effect, high-pass filter, sibilance
**Plain:** A plosive is the boomy pop you hear when someone says a p or b right into a microphone.
**Simple:** Hold your hand before your mouth and say "pop": that puff of air is what bangs into the microphone.

### sibilance
**Meaning:** Harsh, piercing energy on s, sh and similar consonants in a voice recording, usually somewhere in the upper frequencies. A de-esser turns down only those moments, and changing the mic angle also helps.
**Usage:** "Run a de-esser on my co-host, the sibilance hurts on earbuds."
**Related:** de-esser, plosive, equalizer, frequency response
**Plain:** Sibilance is when every "s" in a recording sounds sharp and whistling.
**Simple:** Like one cymbal hidden in a sentence that crashes each time someone says "sunshine".

### proximity effect
**Meaning:** The boost in low frequencies that directional microphones produce as the sound source gets closer. Hosts use it for a warm radio voice, but too much makes speech boomy and muddy, and moving around changes the tone.
**Usage:** "You sound boomy because of the proximity effect, back off a few centimeters."
**Related:** cardioid pattern, high-pass filter, plosive, frequency response
**Plain:** With many microphones, the closer you speak, the deeper your voice sounds.
**Simple:** The late-night radio host voice comes partly from almost kissing the microphone.

### USB microphone
**Meaning:** A microphone with its preamp and analog-to-digital converter built in, so it connects straight to a computer and appears as an audio device. It is simple to set up, but running several at once is awkward compared with one audio interface.
**Usage:** "A USB mic is fine for a solo show, get an interface once you have two hosts in the room."
**Related:** XLR, audio interface, microphone preamp, ADC and DAC
**Plain:** A USB microphone plugs into a computer like a mouse and works without extra boxes. USB is the common computer socket.
**Simple:** It's the all-in-one coffee pod machine of microphones: plug it in and go, with fewer things to adjust or expand.

### XLR
**Meaning:** A locking circular connector, three-pin for microphones, that carries a balanced signal into a mixer or audio interface. Balanced wiring rejects interference over long cables, and the same cable can supply phantom power to condenser mics.
**Usage:** "Use XLR for the guest mics, the cable run is too long for anything unbalanced."
**Related:** phantom power, balanced audio, audio interface, USB microphone
**Plain:** XLR is the sturdy three-pin plug used by professional microphones. It clicks into place and keeps noise out.
**Simple:** Like a seatbelt buckle for sound: it latches so nobody can yank it loose by accident.

### lavalier microphone (lav mic, clip-on mic)
**Meaning:** A very small microphone clipped to clothing near the chest, wired or connected to a wireless transmitter. It keeps a steady distance to the mouth in interviews but can pick up rustling fabric and more room sound than a close desk mic.
**Usage:** "Clip the lav under the collar and check that the scarf doesn't rub on it."
**Related:** shotgun microphone, wireless transmitter, omnidirectional pattern, dual-system sound
**Plain:** A lavalier is a tiny microphone you clip on your shirt, as seen on TV guests.
**Simple:** Like a brooch that listens: wherever you walk, it stays the same distance from your mouth.

### shotgun microphone
**Meaning:** A long, highly directional microphone that favors sound from straight ahead and reduces sound from the sides. It is aimed at the speaker from just outside the frame, and can sound odd in small echoing rooms.
**Usage:** "Put the shotgun on a pole just above the shot and point it at their chest."
**Related:** lavalier microphone, boom pole, polar pattern, reverb
**Plain:** A shotgun microphone listens mostly in the direction it points. It can record a person while staying out of the picture.
**Simple:** Like looking through a cardboard tube: you catch what is straight ahead and much less of what's beside you.

### boom arm
**Meaning:** A jointed desk-mounted arm that holds a microphone close to the speaker's mouth and swings out of the way when not in use. It also keeps typing and desk bumps further from the mic.
**Usage:** "Get a boom arm so you stop hunching over the desk stand."
**Related:** shock mount, pop filter, proximity effect, boom pole
**Plain:** A boom arm is a bendable holder that brings the microphone to your mouth instead of you leaning to it.
**Simple:** It works like an adjustable desk lamp, only with a microphone where the bulb would be.

### shock mount
**Meaning:** A holder that suspends a microphone on elastic bands or soft dampers so vibrations from the stand, desk or floor do not reach the capsule as thumps and rumble.
**Usage:** "Add a shock mount, every time you rest your elbow the listeners hear it."
**Related:** boom arm, high-pass filter, pop filter, handling noise
**Plain:** A shock mount is a springy cradle that stops bumps from being heard in the recording.
**Simple:** Like a hammock: someone can kick the posts and the person lying in it barely feels a jolt.

### microphone preamp (preamp)
**Meaning:** The first amplifier stage, raising a weak microphone signal to line level before conversion or mixing. Its gain range and noise matter, especially with low-output dynamic microphones.
**Usage:** "The built-in preamp runs out of gain with that mic, so we added an inline booster."
**Related:** audio gain, XLR, hiss, audio interface
**Plain:** A preamp makes the tiny signal from a microphone strong enough for other equipment to use.
**Simple:** Like a hearing aid for the mixer: the microphone whispers and the preamp turns it into a normal speaking voice.

### audio driver
**Meaning:** The software layer that lets recording and streaming programs exchange audio with sound hardware, including virtual devices that only exist in software. Its type and buffer settings affect latency, crackles and which apps can share the device.
**Usage:** "Install the interface maker's driver, the generic one gives us too much latency."
**Related:** audio buffer size, WASAPI, audio latency, virtual audio device
**Plain:** An audio driver is the helper software that lets your computer's programs talk to a microphone or sound card.
**Simple:** Like an interpreter between two people: the program and the sound box only understand each other through it.

### WASAPI
**Meaning:** The Windows Audio Session API, which programs use for capture and playback. Shared mode mixes several apps, exclusive mode gives one app direct access to the device, and loopback mode records what is playing on an output.
**Usage:** "Use WASAPI loopback to grab the game sound without a virtual cable."
**Related:** desktop audio, audio driver, Core Audio, audio latency
**Plain:** WASAPI is the built-in Windows doorway that programs use to record and play sound. API means a way for programs to ask the system for something.
**Simple:** Like a studio booking desk: apps either share the room with others or reserve it all to themselves.

### Core Audio
**Meaning:** The audio system of Apple's operating systems, including macOS and iOS, providing low-latency capture, playback and mixing. Mac recording apps talk to interfaces through it, and several devices can be combined into an aggregate device.
**Usage:** "Create an aggregate device in Core Audio so both interfaces show up as one."
**Related:** audio driver, WASAPI, ALSA, audio latency
**Plain:** Core Audio is the part of Apple computers and phones that handles all sound going in and out.
**Simple:** It's the building's central wiring for sound: every app plugs into it instead of running its own cables.

### ALSA
**Meaning:** Advanced Linux Sound Architecture, the Linux kernel's sound drivers and its user-space library. Sound servers such as PipeWire and PulseAudio sit on top of it, and using a device directly can lock other apps out.
**Usage:** "The card doesn't even show up in ALSA, so this is a driver problem and not your streaming app."
**Related:** PipeWire, PulseAudio, JACK, audio driver
**Plain:** ALSA is the basic layer in Linux that makes sound cards and microphones work.
**Simple:** Like the plumbing in the walls: taps and showers vary, but the water comes through these pipes.

### PulseAudio
**Meaning:** A Linux sound server that sits above ALSA, mixing audio from several apps and offering per-app volume and device switching. Many distributions have moved to PipeWire, which accepts PulseAudio clients.
**Usage:** "This old recording script still speaks PulseAudio, and it runs fine through the PipeWire compatibility layer."
**Related:** PipeWire, ALSA, JACK, desktop audio
**Plain:** PulseAudio is a Linux program that lets several apps play sound at once and lets you set each one's volume.
**Simple:** Like a host who collects everyone's song requests and blends them into one speaker.

### PipeWire
**Meaning:** A Linux media server that routes audio and video between apps and devices with low latency. It offers compatibility with PulseAudio and JACK, and screen capture on Wayland commonly runs through it.
**Usage:** "Open the patchbay and wire the game's PipeWire output only into the stream, not the call."
**Related:** PulseAudio, JACK, ALSA, Wayland screen capture
**Plain:** PipeWire is the Linux service that connects sound and video from one program or device to another.
**Simple:** Like an old telephone switchboard where you plug any caller into any line.

### JACK (JACK Audio Connection Kit)
**Meaning:** A sound server for professional audio that connects programs and devices in a freely patchable graph with low, predictable latency. It runs all clients in step, so one slow client can cause dropouts for the others.
**Usage:** "Route the soundboard into the DAW over JACK and record it on its own track."
**Related:** PipeWire, ALSA, audio buffer size, buffer underrun
**Plain:** JACK lets audio programs pass sound to each other quickly, as if they were connected with virtual cables.
**Simple:** A guitarist chains pedals with short cables in any order. JACK does that between programs.

### audio buffer size
**Meaning:** The number of samples a device processes per block. Smaller buffers cut monitoring delay but give the computer less time per block, which risks crackles. People record with small buffers and often raise them for mixing.
**Usage:** "Bump the buffer to 256 samples, we're getting pops with all those plugins."
**Related:** buffer underrun, audio latency, sample rate, audio driver
**Plain:** The buffer size is how much sound the computer collects before working on it. Small is quicker, large is safer.
**Simple:** Carrying one plate at a time gets food out fast but keeps you running. A full tray is slower yet easier to manage.

### buffer underrun (xrun, audio crackling)
**Meaning:** A dropout that happens when the computer does not deliver the next block of audio before the device needs it, heard as clicks, crackles or gaps. CPU spikes, tiny buffers and heavy plugins are usual causes.
**Usage:** "We got an xrun in the middle of the interview, close the browser and raise the buffer."
**Related:** audio buffer size, audio latency, audio driver, audio plugin
**Plain:** A buffer underrun is when the sound supply runs dry for a split second and you hear a click or stutter.
**Simple:** Like a conveyor belt where the worker is late placing the next box, so a gap passes by.

### audio latency (monitoring latency)
**Meaning:** The delay between sound entering the microphone and reaching the headphones or output, added up from converters, buffers, drivers and processing. Even a few tens of milliseconds makes speaking while listening to yourself distracting.
**Usage:** "I hear myself twice, turn off software monitoring to get rid of the latency."
**Related:** audio buffer size, direct monitoring, audio driver, delay
**Plain:** Audio latency is the short wait between making a sound and hearing it come back through the computer.
**Simple:** Like a bad video call where your own words echo back a beat late and you start stumbling.

### direct monitoring
**Meaning:** An audio interface feature that sends the microphone signal straight to the headphones inside the hardware, bypassing the computer. It removes noticeable delay, but you do not hear effects added in software.
**Usage:** "Flip the direct monitor switch and mute the track's software monitoring, or you'll get an echo."
**Related:** audio latency, sidetone, audio interface, audio buffer size
**Plain:** Direct monitoring lets you hear yourself instantly, because the sound goes to your headphones without a detour through the computer.
**Simple:** Looking in a mirror shows you at once, while watching yourself on a delayed video feed does not.

### sidetone (mic monitoring)
**Meaning:** Playback of your own microphone in your headset while you talk, often done by the headset or its driver. It stops people from shouting when closed headphones block out their own voice.
**Usage:** "Turn up sidetone in the headset software so you stop yelling on stream."
**Related:** direct monitoring, audio latency, closed-back headphones, audio gain
**Plain:** Sidetone means hearing your own voice in your headset as you speak.
**Simple:** With fingers in your ears you lose track of how loud you are. Sidetone gives that sense back.

### sample (audio sample)
**Meaning:** One measurement of a sound wave's amplitude at a single instant, per channel. Digital audio is a long row of them, taken thousands of times per second. In music production the word also means a reused sound clip.
**Usage:** "There's a click just a few samples long, zoom all the way in and redraw it."
**Related:** sample rate, bit depth, PCM, ADC and DAC
**Plain:** A sample is one snapshot number of a sound. Many thousands in a row make up a recording.
**Simple:** Like single dots in a connect-the-dots drawing: join enough of them closely and the curve of the sound appears.

### sample rate mismatch
**Meaning:** A conflict where devices, project or files use different sample rates, commonly 44.1 and 48 kHz. Depending on how it is handled, audio plays at the wrong speed and pitch, clicks, or slowly drifts out of sync with video.
**Usage:** "Voices sound slightly high and the sync drifts, check for a sample rate mismatch between OBS and the mic."
**Related:** sample, audio drift, resampling, lip sync
**Plain:** It happens when two pieces of equipment disagree about how many sound snapshots make one second.
**Simple:** Flip a flipbook faster than it was drawn and everything happens too quickly.

### Nyquist frequency
**Meaning:** Half the sample rate, the upper limit of the frequencies a digital recording can represent correctly. At 48 kHz it is 24 kHz, and content above it must be filtered out before sampling.
**Usage:** "At 16 kHz sampling the Nyquist frequency is only 8 kHz, that's why the call sounds dull."
**Related:** sample, aliasing, low-pass filter, sample rate
**Plain:** The highest tone a digital recording can hold is half the number of snapshots taken per second. That limit is the Nyquist frequency.
**Simple:** To see a swing go back and forth you need at least two glances per swing, one on each side.

### aliasing (audio aliasing)
**Meaning:** False lower tones that appear when frequencies above the Nyquist limit are sampled or generated without filtering. It can arise in conversion, careless downsampling and distortion effects, and is hard to remove once recorded.
**Usage:** "That metallic whistle after resampling is aliasing, use a resampler with a proper filter."
**Related:** Nyquist frequency, low-pass filter, sample rate, resampling
**Plain:** Aliasing is when sounds too high to record come out as wrong, lower tones that were never there.
**Simple:** On film, a fast spinning wheel can seem to turn slowly backward, because the camera looked too seldom.

### ADC and DAC (analog-to-digital and digital-to-analog converter)
**Meaning:** An ADC turns the electrical signal from a microphone into samples, and a DAC turns samples back into a signal for headphones or speakers. Both are inside audio interfaces, USB microphones and phones.
**Usage:** "The noise is before the ADC, so fix the cable and don't blame the software."
**Related:** sample, audio interface, sample rate, bit depth
**Plain:** One chip turns sound signals into numbers the computer can store, and another turns the numbers back into something you can hear.
**Simple:** One person writes down a melody as notes, another plays it back from the page.

### 32-bit float audio
**Meaning:** A sample format storing values as floating-point numbers with enormous range, so levels above 0 dBFS inside files or mixers can be turned down without damage. It cannot fix a microphone or analog stage that already distorted.
**Usage:** "Record in 32-bit float and you don't have to babysit the levels as much."
**Related:** dBFS, clipping, bit depth, headroom
**Plain:** It is a way of saving sound that handles very quiet and very loud moments, so a wrong level can usually be corrected later.
**Simple:** Like a photo that still holds detail in the glare, so you can darken it afterward and see the clouds.

### audio normalization
**Meaning:** Applying one gain change to a whole file or clip so that it reaches a chosen target, either a peak level or a loudness value. The relation between quiet and loud parts stays the same.
**Usage:** "Normalize each episode to our target before upload so they don't jump around."
**Related:** peak normalization vs loudness normalization, integrated loudness, compressor threshold and ratio, limiter
**Plain:** Normalization turns a whole recording up or down until it reaches the level you asked for.
**Simple:** Resizing a photo to fit a frame: the whole picture gets bigger or smaller, and nothing inside it moves.

### peak normalization vs loudness normalization
**Meaning:** Peak normalization scales audio so its highest sample hits a target, regardless of how loud it sounds. Loudness normalization scales to a measured perceived level in LUFS, so episodes and songs sound similarly loud.
**Usage:** "Both files peak at -1 but one sounds way quieter, switch to loudness normalization."
**Related:** audio normalization, integrated loudness, LUFS, true peak
**Plain:** One method looks only at the single loudest instant. The other looks at how loud the whole thing feels to your ears.
**Simple:** Judging rooms by their tallest object versus how full they feel: one tall lamp says little about the clutter.

### LRA (loudness range)
**Meaning:** A measure, in loudness units, of how much loudness varies across a program, ignoring the most extreme moments. A high value suits films, while speech for noisy commutes usually benefits from a low one.
**Usage:** "The LRA is huge because the interview has whispers and shouting, compress it a bit."
**Related:** integrated loudness, dynamic range, compressor threshold and ratio, EBU R 128
**Plain:** Loudness range tells how far apart the quiet and loud parts of a show are.
**Simple:** Like the gap between the warmest and coldest hours of a day, leaving out a freak gust.

### integrated loudness
**Meaning:** The average perceived loudness of a whole program, measured in LUFS with quiet gaps gated out. Broadcasters and streaming platforms use it as the number a file is checked or adjusted against.
**Usage:** "Integrated loudness is -19 LUFS, bring it up to what the platform asks for."
**Related:** LUFS, LRA, EBU R 128, audio normalization
**Plain:** It is one number for how loud an entire episode sounds from start to end.
**Simple:** Like your average speed for a whole trip, not the speed at any one moment, with long stops left out.

### EBU R 128
**Meaning:** The European Broadcasting Union's loudness recommendation. It targets an integrated loudness of -23 LUFS and sets a true peak limit, so programs and channels do not jump in volume.
**Usage:** "This goes to a public broadcaster, so deliver it to R 128."
**Related:** integrated loudness, LUFS, LRA, ATSC A/85 and CALM Act
**Plain:** EBU R 128 is a shared European rule for how loud TV and radio programs should be. EBU stands for European Broadcasting Union.
**Simple:** Like an agreed speed limit for sound, so you don't grab the remote each time the next program starts.

### ATSC A/85 and CALM Act
**Meaning:** ATSC A/85 is the US recommended practice for measuring and controlling TV loudness, with -24 LKFS as its usual target. The CALM Act is the law that led regulators to require commercials to follow it.
**Usage:** "Check the spot against A/85, the station rejects ads that come in hot."
**Related:** EBU R 128, integrated loudness, LUFS, broadcast quality
**Plain:** These are American rules that stop TV ads from blasting louder than the show around them.
**Simple:** A guest at a dinner party may talk, but not through a megaphone while everyone else speaks normally.

### ReplayGain
**Meaning:** A method that analyzes a track's or album's loudness and stores the suggested adjustment as metadata. Supporting players apply it during playback, leaving the audio data itself unchanged.
**Usage:** "Write ReplayGain tags to the music library instead of re-encoding every file."
**Related:** audio normalization, ID3 tag, integrated loudness, gapless playback
**Plain:** ReplayGain is a note saved with each song telling the player how much to turn it up or down.
**Simple:** Like a sticky label on each jar saying "use a little less of this one", while the contents stay untouched.

### fade-in and fade-out
**Meaning:** A gradual ramp of level from silence at the start of audio, or down to silence at the end. Short fades also hide the clicks that hard cuts in the middle of a waveform can cause.
**Usage:** "Put a tiny fade on both ends of that cut, it clicks."
**Related:** crossfade, waveform, clip gain, automation
**Plain:** A fade-in brings sound up gently from nothing, and a fade-out lets it drift away to silence.
**Simple:** Like a dimmer switch for sound instead of an on and off button.

### crossfade (audio crossfade)
**Meaning:** An overlap where the outgoing audio fades down while the incoming audio fades up, smoothing an edit. Matching the room noise on both sides helps make the join inaudible.
**Usage:** "Add a short crossfade between the two takes so the room tone doesn't jump."
**Related:** fade-in and fade-out, room tone, video transition, gapless playback
**Plain:** A crossfade blends one sound into the next, so there is no sudden break.
**Simple:** Two overlapping strips of tape: the join is gentler than two edges that only touch.

### clip gain
**Meaning:** A level change applied to one region of audio on the timeline, before the track's effects and fader. Editors use it to even out a quiet answer so the compressor receives a steady signal.
**Usage:** "Raise the clip gain on that mumbled sentence instead of automating the fader."
**Related:** fader, audio gain, compressor threshold and ratio, audio normalization
**Plain:** Clip gain changes the loudness of just one piece of a recording.
**Simple:** Fixing one faint word with a highlighter instead of changing the ink for the whole page.

### noise reduction (audio cleanup)
**Meaning:** Processing that lowers unwanted background noise in a recording, often by learning a noise profile from a silent stretch or with a trained model. Pushed too hard it leaves watery, robotic artifacts on the voice.
**Usage:** "Grab five seconds of room noise for the profile and apply noise reduction gently."
**Related:** noise floor, hiss, audio restoration, room tone
**Plain:** Noise reduction cleans fan whir and hiss out of a recording after it was made.
**Simple:** Like erasing pencil smudges around a drawing: rub too hard and you take the lines with them.

### audio restoration (declick, declip)
**Meaning:** Repair of damaged recordings with specialized tools that remove clicks, reconstruct clipped peaks, reduce crackle or cut out intrusions. The results are estimates of the lost signal, so a good retake still beats repair.
**Usage:** "The guest's track is clipped, run declip first and see what's salvageable."
**Related:** clipping, noise reduction, spectrogram, plosive
**Plain:** Audio restoration fixes recordings that came out with clicks or distortion, by guessing what should have been there.
**Simple:** A restorer filling a crack in an old painting by matching the colors around it.

### phase cancellation (comb filtering)
**Meaning:** Loss or coloring of sound when two copies of the same signal arrive slightly apart, such as one voice in two microphones. Some frequencies reinforce and others cancel, giving a thin, hollow tone.
**Usage:** "Mute the other mic when they're not talking, the bleed is causing comb filtering."
**Related:** polarity inversion, noise gate, delay, mic bleed
**Plain:** When the same voice reaches two microphones at slightly different times and the signals are mixed, parts of it disappear.
**Simple:** Two people pushing a swing out of step: some pushes help, others work against each other.

### polarity inversion (phase flip)
**Meaning:** Flipping a signal upside down, turning positive values negative. It fixes sources that cancel because one is wired or captured reversed, but it does not correct a time offset between them.
**Usage:** "The two mics sound hollow together, try the polarity button on one channel."
**Related:** phase cancellation, XLR, mono and stereo, delay
**Plain:** It turns the sound wave upside down so that two recordings add up instead of wiping each other out.
**Simple:** Two rowers pulling in opposite directions go nowhere. Turn one around and the boat moves.

### time stretching (pitch-preserving speed change)
**Meaning:** Changing the duration or playback speed of audio without changing its pitch. Podcast apps use it for faster listening, and editors use it to fit a line or ad into a fixed slot.
**Usage:** "Time-stretch the read so it fits the thirty-second slot without sounding like a chipmunk."
**Related:** gapless playback, podcatcher, resampling, pitch shifting
**Plain:** Time stretching makes speech faster or slower while the voice stays at its normal height.
**Simple:** Listening at 1.5 times speed and the host talks quickly, but doesn't turn into a squeaky cartoon character.

### stem (audio stems)
**Meaning:** A mixed-down file of one group of sounds, such as all dialogue, all music or all effects, that lines up with the others. Delivering stems lets someone rebalance or replace a part without the full project.
**Usage:** "Send stems with the final mix so they can swap the music for the international version."
**Related:** audio bus, mixdown, stem separation, voice-over
**Plain:** Stems are a finished mix delivered in a few layers, such as voices in one file and music in another.
**Simple:** Like getting a sandwich with bread, filling and sauce packed apart, so one can still be changed.

### stem separation (vocal isolation)
**Meaning:** Software, usually a trained model, that splits a finished mix into parts such as vocals, drums and other instruments. It helps rescue dialogue from music, though it can leave artifacts and bleed.
**Usage:** "We lost the multitrack, so run stem separation and see if the interview is usable without the music."
**Related:** stem, noise reduction, audio restoration, multitrack recording
**Plain:** Stem separation pulls a mixed recording apart again, for example into the singing and the music.
**Simple:** Like picking the raisins out of a baked cake: mostly possible, with a few crumbs stuck to them.

### show notes
**Meaning:** The text published with a podcast episode, usually in the feed's description, with a summary, links mentioned, guest details and timestamps. Apps differ in how much formatting they display.
**Usage:** "Put the link in the show notes, nobody will type a URL they heard once."
**Related:** RSS feed, podcast chapters, podcast transcript, podcatcher
**Plain:** Show notes are the written description under an episode, with links and times for the topics.
**Simple:** Like the back cover and index of a booklet that come with the recording.

### podcast chapters
**Meaning:** Timestamped markers with titles, and sometimes images or links, that divide an episode into sections. They are stored in the audio file, the feed or a separate chapters file, depending on what apps support.
**Usage:** "Add chapters so people can skip our twenty minutes of small talk."
**Related:** show notes, ID3 tag, RSS feed, podcatcher
**Plain:** Chapters are bookmarks inside an episode that let you jump straight to a topic.
**Simple:** Like the scene menu on a DVD, you pick the part you want without winding through the rest.

### podcast transcript
**Meaning:** A written version of everything said in an episode, ideally with speaker names and timestamps. It helps deaf and hard-of-hearing people, makes episodes searchable, and can be linked from the feed for apps to display.
**Usage:** "Auto-generate the transcript, then fix the guest's name before it goes out."
**Related:** show notes, speech-to-text, captions, RSS feed
**Plain:** A transcript is the whole episode written out, so you can read or search it instead of listening.
**Simple:** Like getting the script of a play, you can find one line without sitting through the whole performance.

### podcast directory (Apple Podcasts, Spotify)
**Meaning:** A catalog where listeners find shows. A publisher submits the RSS feed once, and the directory reads it for episodes and artwork. Some services copy the audio to their own servers, others fetch it from yours.
**Usage:** "The feed validates, now submit it to the directories."
**Related:** RSS feed, podcatcher, podcast artwork, podcast hosting
**Plain:** A podcast directory is a big searchable list of shows inside apps, such as Apple Podcasts or Spotify.
**Simple:** Like a phone book: your show stays where it is, and the book tells people how to reach it.

### podcatcher (podcast app)
**Meaning:** An app that subscribes to podcast RSS feeds, checks them for new episodes and downloads or streams the audio. Its refresh timing explains why a new episode appears at different moments for different listeners.
**Usage:** "The episode is live, your podcatcher just hasn't refreshed the feed yet."
**Related:** RSS feed, podcast directory, podcast chapters, enclosure
**Plain:** A podcatcher is the app on your phone that follows shows and fetches new episodes for you.
**Simple:** Like a newspaper subscription: new issues turn up without you going to the shop.

### podcast trailer and episode type
**Meaning:** Feed metadata, such as the iTunes episode type tag, that marks an episode as full, trailer or bonus. Apps use it to show a trailer as a preview and to keep bonus material apart from the numbered run.
**Usage:** "Mark that upload as a trailer, or it shows up as episode one."
**Related:** RSS feed, podcast directory, show notes, season and episode number
**Plain:** A small label tells podcast apps whether an upload is a normal episode, a preview or an extra.
**Simple:** Like the labels on a film disc: main feature, trailer and bonus scenes.

### podcast artwork (cover art)
**Meaning:** The square image that represents a show, referenced in the RSS feed and shown in directories and players. Directories set size and format requirements, and it has to stay readable as a tiny thumbnail.
**Usage:** "The title on the cover art is unreadable on a phone, make it bigger."
**Related:** RSS feed, podcast directory, ID3 tag, thumbnail
**Plain:** Cover art is the square picture you see next to a podcast in your app.
**Simple:** Like a book cover on a crowded shelf, it has to be recognizable from a few steps away.

### video podcast (vodcast)
**Meaning:** A podcast released with video, through video platforms or as video files in a feed. It needs cameras, lighting and larger uploads, and many shows publish an audio-only version from the same recording.
**Usage:** "If we're doing a video podcast, everyone needs headphones that don't look ridiculous."
**Related:** RSS feed, clip, multicam editing, show notes
**Plain:** A video podcast is a talk show you can watch as well as hear.
**Simple:** Radio with a window into the studio: you can still just listen, or also see who's laughing.

### host-read ad
**Meaning:** An advertisement spoken by the show's host in their own voice, either baked into the episode or recorded as a segment inserted later. It is often sold at a higher rate than a produced spot.
**Usage:** "Record the host-read separately so we can swap it out next quarter."
**Related:** dynamic ad insertion, baked-in ad, podcast prefix, sponsorship
**Plain:** The presenter reads the ad themselves, often with a personal word about the product.
**Simple:** A shopkeeper recommending something across the counter, compared with a printed poster on the wall.

### podcast prefix (tracking prefix)
**Meaning:** A measurement service's address placed in front of the audio file URL in the feed. Each request passes through it, gets logged and is redirected to the real file, which gives download statistics but also shares listener request data.
**Usage:** "Add the analytics prefix in the host settings, and mention it in the privacy policy."
**Related:** RSS feed, HTTP redirect, dynamic ad insertion, download analytics
**Plain:** A tracking prefix is a detour added to an episode's web address, so each download can be counted on the way.
**Simple:** A doorman who notes each visitor and then points them to the room they wanted.

### ID3 tag (MP3 metadata)
**Meaning:** A block of metadata inside an MP3 file holding fields such as title, artist, album, cover image and chapter markers. Players read it when the file is offline or shared outside a feed.
**Usage:** "The file shows up as 'final_v3' in the car, fix the ID3 tags before upload."
**Related:** MP3, podcast chapters, podcast artwork, metadata
**Plain:** ID3 tags are the labels inside an MP3 that tell a player the title and who made it.
**Simple:** Like a name tag sewn into a coat: wherever it ends up, you can tell whose it is.

### joint stereo
**Meaning:** An encoding mode in codecs such as MP3 that exploits similarity between left and right, often by storing their sum and difference. It usually gives better quality per bit than coding both channels separately.
**Usage:** "Leave the encoder on joint stereo, forcing plain stereo only wastes bits here."
**Related:** mono and stereo, LAME, parametric stereo, bitrate
**Plain:** Joint stereo saves space by storing what both ears share only once, plus the differences.
**Simple:** Two nearly identical shopping lists: write one out, then note only what's different on the other.

### LAME
**Meaning:** A widely used open-source MP3 encoder, built into many audio tools. It offers constant, average and variable bitrate modes, and its presets are the usual way to choose quality for an export.
**Usage:** "Export the episode through LAME with a variable bitrate preset."
**Related:** ID3 tag, joint stereo, psychoacoustic model, constant bitrate
**Plain:** LAME is a free tool that turns recordings into MP3 files.
**Simple:** Like a skilled suitcase packer: same clothes, and it decides how to fold them into a smaller case.

### Vorbis (Ogg Vorbis)
**Meaning:** A royalty-free lossy audio codec usually stored in the Ogg container. It is still found in games and older streams, while Opus has taken over most new uses.
**Usage:** "The old jingles are in Vorbis, convert them only if the player can't read it."
**Related:** Opus, Ogg container, lossy compression, Theora
**Plain:** Vorbis is an older free way of shrinking sound files, often seen with the ending .ogg.
**Simple:** Like an older model of suitcase: it still closes fine, but newer ones hold more in the same space.

### M4A
**Meaning:** A file extension for audio-only files in the MP4 container. Inside is usually lossy AAC or lossless ALAC, so the extension alone does not tell you the quality.
**Usage:** "The guest sent an M4A from their phone, check whether it's AAC before assuming it's lossless."
**Related:** MP4, AAC, ALAC, container format
**Plain:** M4A is a type of sound file, common on Apple devices and phones. The same ending can hold compressed or exact copies.
**Simple:** A lunch box with a label on the lid: you still have to open it to know what's inside.

### AIFF (Audio Interchange File Format)
**Meaning:** An uncompressed audio file format introduced by Apple, usually holding PCM samples like WAV. It is common in Mac music workflows, and files are large.
**Usage:** "Deliver WAV or AIFF to the editor, not MP3."
**Related:** WAV, PCM, lossless audio, M4A
**Plain:** AIFF stores sound without squeezing it, so nothing is lost but the files are big.
**Simple:** Like moving furniture fully assembled: nothing can go wrong putting it together, but it fills the van.

### Web Audio API (AudioContext)
**Meaning:** A browser interface for processing sound as a graph of connected nodes inside an AudioContext, for mixing, filtering and analysis. Web recorders use it for level meters, and autoplay rules usually require a user action before it starts.
**Usage:** "The meter stays flat until you click, because the AudioContext is still suspended."
**Related:** AudioWorklet, getUserMedia, MediaRecorder, autoplay policy
**Plain:** It is the toolkit websites use to play, mix and measure sound in the browser. API means a set of commands for programs.
**Simple:** Like a box of effect pedals in the browser that you chain together with cables.

### AudioWorklet
**Meaning:** A Web Audio feature for running your own sample-processing code on the audio rendering thread, away from the page's main thread. Used for custom gates, meters or encoders, its code must finish within each block or the audio glitches.
**Usage:** "Move the noise gate into an AudioWorklet so UI updates stop making it crackle."
**Related:** Web Audio API, audio buffer size, Web Worker, buffer underrun
**Plain:** It lets a website process sound in a separate fast lane, so a busy page doesn't make it stutter.
**Simple:** A drummer keeping time in a separate booth, undisturbed by the chatter in the main room.

### internet radio (Icecast, SHOUTcast)
**Meaning:** A continuous live audio stream that a server sends to many listeners over HTTP. A source client encodes the mix and sends it to a server such as Icecast or SHOUTcast, where listeners join at the current point.
**Usage:** "Point the encoder at the Icecast mount and check the stream in a browser."
**Related:** live streaming, HTTP, source client, constant bitrate
**Plain:** Internet radio is a station that plays over the web. Everyone who tunes in hears the same moment.
**Simple:** Like a tap that is always running: you hold your cup under it whenever you like and get what flows right then.

### gapless playback
**Meaning:** Playing consecutive tracks with no added silence between them. Players need to know the extra delay and padding that encoders like MP3 and AAC add, and to prepare the next track in advance.
**Usage:** "The live album clicks between tracks, the player isn't handling gapless playback."
**Related:** encoder delay and padding, crossfade, audio buffer size, M4A
**Plain:** Songs that run into each other on an album play that way, without a tiny pause in between.
**Simple:** Like a relay race where the next runner is already moving when the baton arrives.

### MIDI
**Meaning:** Musical Instrument Digital Interface, a protocol that sends events such as note on, note off and knob movements instead of audio. Podcasters and streamers also use MIDI controllers for faders and sound-effect buttons.
**Usage:** "Map the MIDI pads to the jingles so you can fire them live."
**Related:** DAW, fader, soundboard, automation
**Plain:** MIDI carries instructions such as "play this note" or "turn this up", not the sound itself.
**Simple:** Like sheet music handed to a player: it says what to play, and the instrument makes the noise.

### text-to-speech (TTS voiceover)
**Meaning:** Software-generated narration from written text, used in videos, stream alerts and audio versions of content. Producers check pronunciation of names, pacing, usage rights and any platform rules on labeling synthetic voices.
**Usage:** "The TTS reads the sponsor's name wrong, spell it phonetically in the script."
**Related:** voice-over, SSML, audio description, stream alerts
**Plain:** Text-to-speech, or TTS, means a computer reads written words aloud in a made voice.
**Simple:** Like a narrator who never needs a break but may stumble over your town's odd name.

### voice-over (VO)
**Meaning:** Narration recorded apart from the picture and laid over it, by a speaker who is not seen saying the words. The picture edit and the read are timed to each other, and music is usually ducked underneath.
**Usage:** "Lock the script before we book the VO, re-recording one line never matches."
**Related:** sidechain compression, ADR, text-to-speech, room tone
**Plain:** A voice-over, or VO, is the voice of a narrator you hear while watching something else.
**Simple:** A nature film shows a penguin while someone in a quiet booth explains what it is doing.

### ADR (automated dialogue replacement)
**Meaning:** Re-recording lines in a studio while watching the scene, to replace production audio that was noisy or to change a line. The new take has to match lip movement, performance and room sound.
**Usage:** "A plane ruined that whole exchange, we'll need ADR."
**Related:** voice-over, Foley, lip sync, dual-system sound
**Plain:** ADR, short for automated dialogue replacement, means actors record their lines again later to replace bad sound.
**Simple:** Like lip-syncing to your own earlier performance, so that the words match your mouth on screen.

### Foley
**Meaning:** Everyday sound effects performed and recorded in sync with the picture, such as footsteps, cloth movement and handling objects. It fills in or improves what the set microphones captured poorly.
**Usage:** "The walking scene is dead silent, send it to Foley."
**Related:** ADR, sound design, voice-over, sound effects library
**Plain:** Foley is the craft of acting out sounds in a studio to go with what you see on screen.
**Simple:** Someone watches the actor walk and steps in a tray of gravel at the same pace.

### surround channel layout (5.1, 7.1)
**Meaning:** The set and order of speaker channels in a multichannel track, such as left, right, center, LFE and surrounds for 5.1. Standards and tools order them differently, so a wrong mapping puts dialogue in the wrong speaker.
**Usage:** "Dialogue is coming out of the rear left, the channel layout got mapped wrong on export."
**Related:** LFE, downmix, mono and stereo, object-based audio
**Plain:** It says how many speakers a soundtrack is made for and which sound goes to which one. In 5.1, five are normal speakers and one is for bass.
**Simple:** Like a seating plan for six guests: if the name cards get swapped, people end up in the wrong chairs.

### LFE (low-frequency effects channel, subwoofer channel)
**Meaning:** The separate band-limited channel in surround formats, the ".1", meant for extra deep effects such as explosions. It is not the same as the subwoofer output, which may also carry bass redirected from other speakers.
**Usage:** "Keep the voice out of the LFE, it only belongs to the rumbles."
**Related:** surround channel layout, low-pass filter, bass management, downmix
**Plain:** LFE is a special track for very deep booms, usually played by the big bass speaker.
**Simple:** In an orchestra it is the one giant drum saved for moments that should shake the floor.
