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
