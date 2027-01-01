### spatialization (positional audio)
**Meaning:** The technique of assigning directional cues and distance attenuation to audio sources so the listener perceives sound origin in 3D space.
**Usage:** "Spatialization makes the footstep sound closer when the character moves toward the listener; HRTF renders the direction."
**Related:** HRTF, attenuation, audio source, listener offset
**Plain:** Sound sources get direction and fade-with-distance cues, so a listener hears where each sound comes from in 3D space.
**Simple:** With headphones, you hear footsteps behind you and to the left, getting louder as they come closer.

### occlusion (audio occlusion)
**Meaning:** The attenuation or filtering of sound when it is blocked by geometry between source and listener; simulates muffled audio.
**Usage:** "Occlusion from the wall reduces high frequencies; the sound becomes muffled behind the concrete."
**Related:** geometry blocking, low-pass filter, audio filtering, portals
**Plain:** When a wall or object sits between a sound and the listener, the sound gets quieter or filtered, so it seems muffled.
**Simple:** Music from the neighbor's room sounds dull and muffled through the wall.

### DSP (Digital Signal Processing)
**Meaning:** The mathematical manipulation of audio signals in real time; includes filters, effects, mixing, and format conversion.
**Usage:** "DSP chain applies reverb send, compression, and EQ before the audio reaches the output bus."
**Related:** filters, effects chain, mix bus, real-time processing
**Plain:** Changing audio signals with math while they play, including filters, effects, mixing and converting between formats.
**Simple:** In a video call app, your voice has its echo removed and its volume evened out as you speak.

### mixing (audio mixing)
**Meaning:** The process of combining multiple audio tracks into a final output; volume, panning, and spatialization are balanced per source.
**Usage:** "Mixing the music, SFX, and UI cues at 80% overall level keeps the mix balanced across headphones and speakers."
**Related:** volume, panning, bus routing, loudness
**Plain:** Combining many audio tracks into one final output, setting each source's volume, left-right placement and position in space so they balance.
**Simple:** Music, footsteps and menu clicks are each turned up or down until every one can be heard clearly.

### voice budgeting
**Meaning:** The allocation of a limited number of simultaneous audio voices/instances; exceeding the budget drops or streames voices.
**Usage:** "Voice budgeting caps simultaneous gunshots at 16; extra instances are attenuated or disabled."
**Related:** voice limit, audio pool, instance management, priority
**Plain:** Only a limited number of sounds can play at the same time, so each gets a share of that limit. When more are triggered, the extras are dropped or handled another way.
**Simple:** In a huge battle, only some gunshots are heard; once the limit is reached, the extra ones stay silent.

### HRTF (Head-Related Transfer Function)
**Meaning:** A set of filters that simulate how sound is modified by the human head, ears, and torso; essential for accurate spatial audio perception.
**Usage:** "HRTF makes the overhead drone sound like it's above; without it, the sound appears at ear level."
**Related:** spatialization, binaural audio, ear filters, localization
**Plain:** A set of filters copying how a person's head, ears and upper body change a sound before it is heard. It lets listeners tell where sounds come from, including above or below.
**Simple:** On headphones, a drone sounds clearly overhead, not just level with your ears.

---
### master bus and bus hierarchy (submix buses)
**Meaning:** Audio routing in layers from individual voices into category buses (effect, music, voice) and finally a master bus controlling overall output.
**Usage:** "Route gunshots to the Effects bus so the master limiter only sees the summed mix."
**Related:** mixing, ducking, limiter, submix routing
**Plain:** Sounds are routed in layers: each sound goes into a group channel such as effects, music or voice, and those groups feed one master channel that controls the overall output.
**Simple:** Separate sliders for music, effects and dialogue, plus one main volume slider that turns all of them down together.

### ducking (sidechain ducking)
**Meaning:** Automatically lowering one bus (usually music or ambience) whenever another (voice dialogue) plays.
**Usage:** "Ducking drops the music 6 dB under dialogue and releases when the line ends."
**Related:** sidechain compression, bus hierarchy, dialogue mix, mix snapshots
**Plain:** One group of sounds, usually music or background noise, is automatically turned down whenever another group, usually spoken dialogue, plays.
**Simple:** When a character starts talking, the background music softens, then rises back when they finish.

### compression, limiting, and gating (dynamics processing)
**Meaning:** Dynamics tools: compression narrows loud-quiet range, limiting caps peaks, and gating silences signal below a threshold.
**Usage:** "A limiter on the master catches the explosion peaks; compression evens the dialogue."
**Related:** ducking, loudness normalization, brickwall limiter, dynamics range
**Plain:** Tools that control loudness: compression shrinks the gap between loud and quiet, limiting stops peaks above a ceiling, and gating mutes sound that falls below a set level.
**Simple:** An explosion never blasts past a set loudness, soft lines get evened out, and faint hiss between words is muted.

### convolution reverb (impulse response reverb)
**Meaning:** Reverb generated by convolving audio with a recorded impulse response of a real space.
**Usage:** "Convolution reverb from the cathedral capture is the only way the hall sounds right."
**Related:** algorithmic reverb, early reflections, impulse response, reverb zones
**Plain:** Echo is created by combining a sound with a recording of how a real space responds to one short, sharp sound, so the audio sounds like it was played there.
**Simple:** Clap once in a cathedral and record it; any sound can then be made to echo just like that cathedral.

### algorithmic reverb
**Meaning:** Procedural reverb synthesizing reflections with feedback delay networks, cheaper and more tweakable than convolution.
**Usage:** "Algorithmic reverb on the weapon voices; convolution only for hero spaces."
**Related:** convolution reverb, early reflections, late reverb, feedback delay network
**Plain:** Echo is generated by calculation, using delays that feed back into each other, rather than from a recording of a real space. It is cheaper and easier to adjust than recorded-space echo.
**Simple:** A slider makes a room sound bigger or smaller, with the echo built from scratch instead of from a recording.

### early reflections vs late reverb
**Meaning:** Early reflections are the first distinct bounces giving space cues; late reverb is the diffuse tail that follows.
**Usage:** "Boost early reflections for size, trim the late tail so dialogue stays intelligible."
**Related:** convolution reverb, algorithmic reverb, intelligibility, room size
**Plain:** Early reflections are the first separate echoes off nearby surfaces, which tell you about the space. Late reverb is the blurry, fading tail of echo that follows.
**Simple:** Shout in a gym: first a quick slap back from the wall, then a long, fuzzy fade of echo.

### reverb zone (portal reverb area)
**Meaning:** A spatial volume applying a reverb setting, blended at boundaries so interiors and exteriors sound different.
**Usage:** "Reverb zone in the cave mouth crossfades to open-air ambience over three meters."
**Related:** audio zones, portal system, ambience beds, occlusion
**Plain:** An area in the game world that applies its own echo setting, blending into neighboring areas at the edges so indoors and outdoors sound different.
**Simple:** Walking into a cave, your footsteps echo more and more, then fade back to open air as you leave.

### dry/wet mix (parallel signal blend)
**Meaning:** The balance between the original dry signal and processed wet signal, such as reverb send level.
**Usage:** "Wet mix at 20 percent keeps the gunshot dry and close while the hall fills in."
**Related:** send levels, reverb, effects inserts, bus routing
**Plain:** The balance between the original, unchanged sound (dry) and the version with effects added (wet), such as how much echo is mixed in.
**Simple:** A voice stays mostly clear and close, with just a little echo added behind it.

### ambience bed (ambient loop layers)
**Meaning:** Looping background sound layers (wind, city hum, birds) crossfaded by location and time of day.
**Usage:** "Ambience beds stack per zone; the forest bed fades out as we enter the cave."
**Related:** loop crossfade, audio zones, adaptive music, location audio
**Plain:** Looping background sound layers, like wind, city hum or birds, faded in and out depending on location and time of day.
**Simple:** Walking from the forest into the city, birdsong fades out and traffic hum fades in.

### one-shot vs loop (one-shot sound, looping sound)
**Meaning:** One-shots play once to completion (gunshot, door slam); loops repeat seamlessly for continuous sources (engine, rain).
**Usage:** "One-shot for the explosion, loop for the generator hum; mixing them up wasted voices."
**Related:** streaming audio, voice budgeting, loop points, crossfade loops
**Plain:** One-shot sounds play once to the end, like a gunshot or a door slam. Looping sounds repeat without a gap for things that keep going, like an engine or rain.
**Simple:** A door slams once, while the rain keeps pattering on without any noticeable restart.

### streaming audio vs resident audio
**Meaning:** Streaming plays compressed audio from disk with a small buffer, while resident audio keeps decoded clips in memory.
**Usage:** "Stream the music tracks; keep weapon one-shots resident for instant triggering."
**Related:** audio banks, preload, memory budget, codec compression
**Plain:** Streaming plays compressed audio straight from storage, keeping only a small part loaded at a time. Resident audio keeps clips fully unpacked in memory, ready to play instantly.
**Simple:** A long song plays a bit at a time from the disc, while a short gunshot sits ready the moment you fire.

### voice stealing and virtual voices (voice management)
**Meaning:** When voice limits are exceeded, least-important inaudible voices are stolen or virtualized (tracked but silent) until audible again.
**Usage:** "Voice stealing was cutting off the hero's footsteps; raise its priority over distant rain."
**Related:** voice budgeting, virtual voices, priority classes, distance culling
**Plain:** When too many sounds want to play, the least important ones that can't be heard well are cut off, or kept tracked but silent until they would be heard again.
**Simple:** Distant rain goes quiet so the hero's footsteps can still be heard, and the rain returns when things calm down.

### distance attenuation curve (rolloff curve)
**Meaning:** How volume (and filtering) falls with listener distance, shaped per sound from linear to custom curves.
**Usage:** "The attenuation curve makes the waterfall vanish by 80 meters; extend the tail."
**Related:** spatialization, rolloff mode, Doppler effect, occlusion filtering
**Plain:** A per-sound setting for how volume, and sometimes muffling, changes as the listener moves away, ranging from a straight steady drop to a custom shape.
**Simple:** A waterfall roars up close, fades as you walk away, and finally goes silent far off.

### Doppler effect (audio)
**Meaning:** Pitch shifting of a moving sound source as it approaches or recedes from the listener, computed from relative velocity.
**Usage:** "Doppler on the passing train sells the speed; disable it for UI sounds."
**Related:** spatialization, velocity, pitch modulation, moving emitters
**Plain:** A moving sound's pitch shifts higher as it approaches the listener and lower as it moves away, worked out from how fast they move relative to each other.
**Simple:** A train horn sounds higher as it rushes toward you, then drops lower the instant it passes.

### occlusion vs obstruction (audio)
**Meaning:** Occlusion is sound blocked by a surface between source and listener (filtered); obstruction is the listener being inside geometry (near-total muffle).
**Usage:** "Occlusion lowpasses the shot through the wall; obstruction nearly silences it in the closet."
**Related:** occlusion raycast, lowpass filtering, portals, obstruction factor
**Plain:** Occlusion is when a surface between a sound and the listener filters the sound. Obstruction is when the listener is inside an enclosed shape, which muffles the sound almost completely.
**Simple:** A shot through a wall sounds dull; hiding inside a closet, you barely hear it at all.

### footstep surface system (material-based footsteps)
**Meaning:** Footstep sounds selected by the surface material underfoot, with variation pools per material.
**Usage:** "Footstep surface system swaps gravel for marble in the chapel; same clip, new material tag."
**Related:** surface tags, variation pools, Foley triggers, locomotion audio
**Plain:** Footstep sounds are chosen by the material under the character's feet, with several variations for each material so steps don't repeat exactly.
**Simple:** Walking from gravel onto marble, the footsteps change from crunching to clicking.

### Foley (recorded action sounds)
**Meaning:** Real-world recorded sounds of actions and contacts (footsteps, cloth, props) performed to picture or gameplay.
**Usage:** "Foley session recorded the armor steps; library footsteps never matched the plate."
**Related:** footsteps, prop sounds, sound design, recorded effects
**Plain:** Sounds of real actions and contacts, such as footsteps, rustling cloth or handled props, recorded by people performing them to match the picture or gameplay.
**Simple:** Someone shakes a leather jacket in a studio to make the swish of a hero's coat.

### procedural audio (synthesized sound effects)
**Meaning:** Generating sound at runtime with DSP synthesis instead of playing recordings, for engines, impacts, or infinite variation.
**Usage:** "Procedural audio synthesizes every skid; recorded skids repeated noticeably within seconds."
**Related:** DSP synthesis, granular synthesis, physical modeling, variation
**Plain:** Sound is created by calculation while the game runs, instead of playing recordings. It suits engines and impacts, and gives endless variation.
**Simple:** Every tire skid sounds a little different, because each one is made fresh instead of replayed from a recording.

---
### audio middleware (Wwise / FMOD-style systems)
**Meaning:** Dedicated audio engines integrated into the game, providing mixing, spatialization, and event systems beyond the engine's basics.
**Usage:** "Audio middleware lets the sound designer mix without a programmer in the loop."
**Related:** audio banks, events and switches, DSP graph, integration
**Plain:** A separate sound engine added to the game, giving mixing, 3D sound placement and event-triggered sounds beyond what the game engine offers by itself.
**Simple:** A sound designer changes how explosions sound in their own tool, and the game uses it without anyone rewriting code.

### audio bank (sound bank)
**Meaning:** A packaged collection of audio assets loaded as a unit, streamed or preloaded per level, area, or language.
**Usage:** "Load the cave bank on zone entry; unloading it frees 300 MB."
**Related:** streaming audio, preload, asset bundles, memory management
**Plain:** A game groups many sound files into one package and loads or unloads the whole package together, for example per level, area or language.
**Simple:** Walking into a cave, the game grabs one box holding every drip and echo sound, then puts that box away when you leave.

### audio compression codecs (Vorbis, Opus, ADPCM)
**Meaning:** Formats trading quality against size and decode cost, chosen per content type from music streams to tiny one-shots.
**Usage:** "Opus for voice chat, Vorbis for music, ADPCM for the ancient UI blips."
**Related:** streaming, sample rate, bit depth, decode cost
**Plain:** Sound formats that squeeze audio files smaller. Each one balances sound quality, file size and how much work playback takes, so games pick different ones for music, voices and short clicks.
**Simple:** A game stores its long background song in one shrunk format and its tiny menu beeps in another, so both play well without filling the disc.

### sample rate and bit depth
**Meaning:** Audio fidelity parameters: samples per second and bits per sample, affecting bandwidth, CPU, and quality ceiling.
**Usage:** "44.1 kHz and 16-bit is plenty for game one-shots; music streams get the budget instead."
**Related:** codecs, loudness, mixing quality, oversampling
**Plain:** Two settings that decide how detailed recorded sound is: how many times per second the sound is measured, and how precisely each measurement is stored. Higher values cost more space and processing.
**Simple:** A voice clip recorded with fewer snapshots per second sounds muffled, like a phone call; more snapshots make it crisp but the file grows.

### loudness normalization (LUFS targeting)
**Meaning:** Measuring loudness in LUFS and adjusting gain so content meets platform loudness targets consistently.
**Usage:** "Dialogue normalized to minus 23 LUFS so explosions don't bury lines on TV speakers."
**Related:** LUFS, dynamic range, limiter, mix snapshots
**Plain:** Measuring how loud audio actually sounds to people (in a unit called LUFS) and turning the volume up or down so it hits a fixed loudness target.
**Simple:** Every scene's speech is adjusted to the same loudness, so you never grab the remote when a quiet chat follows a loud battle.

### mix snapshot / mix state blending
**Meaning:** Saved mixer configurations (bus levels, effects) blended over time to adapt audio to game states like combat or menus.
**Usage:** "Mix snapshot for stealth dulls the highs and raises the footsteps bus."
**Related:** ducking, parameter-driven audio, adaptive music, bus levels
**Plain:** Saved sets of volume and effect settings for the game's sound mixer. The game blends smoothly from one set to another as the situation changes, such as entering combat or a menu.
**Simple:** You crouch to sneak; the music softens and your footsteps get louder, then everything slides back when you stand up.

### adaptive music (vertical layers and horizontal re-sequencing)
**Meaning:** Music that reacts to gameplay through layered stems faded by intensity or re-sequenced segments matched to state changes.
**Usage:** "Adaptive music adds the percussion layer when combat starts; no hard cut."
**Related:** music stems, intensity layers, stingers, mix snapshots
**Plain:** Music that follows the gameplay, either by fading separate instrument layers in and out with the action, or by jumping to different music sections when the game's situation changes.
**Simple:** Exploring, you hear soft flutes. An enemy appears and drums join in smoothly, without the song stopping or restarting.

### music stem (layer / stem crossfade)
**Meaning:** An individual instrument or section track of a score, crossfaded in and out by game intensity.
**Usage:** "Each stem is a bus; tension just raises the string stem gain."
**Related:** adaptive music, vertical layering, crossfades, intensity parameter
**Plain:** One separate instrument or section track from a piece of game music. The game fades these tracks in and out as the action gets more or less intense.
**Simple:** The calm song plays strings alone. As a monster approaches, a separate drum track rises underneath the same song.

### stinger (sting, musical punctuation)
**Meaning:** A short musical hit accenting an event, such as discovering an area or taking a fatal blow.
**Usage:** "A low stinger marks the boss reveal; too many stingers and they stop meaning anything."
**Related:** adaptive music, one-shots, event accents, UI sounds
**Plain:** A short musical hit that marks a single event, such as finding a new area or taking a deadly blow.
**Simple:** You open a secret door and hear a quick, dramatic chord, like a 'ta-da' just for that moment.

### loop points and crossfade loops (sample-accurate looping)
**Meaning:** Zero-crossing-accurate loop points, often with crossfaded tails, so looping audio has no click or gap.
**Usage:** "Crossfade loop on the rain bed removed the pump every eight seconds."
**Related:** ambience beds, loops, streaming audio, seamless playback
**Plain:** Exact restart points for a looping sound clip, picked where the sound wave passes through zero (silence level), often with the end blended into the start, so repeating has no click or gap.
**Simple:** A rain clip restarts at an instant of silence, and its end fades into its start, so you never hear a pop or pause.

### pitch and gain randomization (variation without repetition)
**Meaning:** Slight random pitch, timing, and gain offsets per trigger so repeated sounds don't feel identical.
**Usage:** "Randomize pitch plus or minus 5 percent on gunshots; identical cracks gave us away."
**Related:** variation pools, round-robin samples, procedural variation
**Plain:** Each time a sound plays, its pitch, timing and volume shift slightly at random, so repeated sounds don't feel exactly identical.
**Simple:** Every sword clang sounds a little higher or softer than the last one, so a long fight never feels like one sound on repeat.

### variation pool / random container (round-robin selection)
**Meaning:** A set of similar sounds played in rotation or randomly, avoiding machine-gun repetition of the same sample.
**Usage:** "Round-robin container for footsteps; random picks repeated the wet step twice."
**Related:** pitch randomization, sample pools, container playback
**Plain:** A set of similar sounds for one action. The game plays them in turn or picks randomly, so the same recording doesn't repeat back to back.
**Simple:** Your character walks across gravel, and each step plays a different crunch from a small pile of recorded steps.

### audio priority and distance culling (voice limits)
**Meaning:** Ranking voices by importance and distance so limited hardware voices go to what the player can hear and cares about.
**Usage:** "Audio priority demoted distant crowd chatter; the quest giver kept his voice."
**Related:** voice stealing, virtual voices, voice budgeting
**Plain:** Hardware can only play a limited number of sounds at once (voices), so the game ranks sounds by importance and distance and drops the ones the player won't notice.
**Simple:** In a busy market, far-off crowd chatter goes quiet so the shopkeeper talking to you always comes through clearly.

### binaural rendering (3D audio for headphones)
**Meaning:** Rendering spatial audio with HRTF filtering for headphone listening, improving front-back and elevation cues.
**Usage:** "Binaural rendering on headphones made the footsteps behind unambiguous."
**Related:** HRTF, spatialization, ambisonics, headphone mix
**Plain:** Shaping sound with filters that copy how your head and ears change incoming sound, so headphone listeners can tell front from back and up from down.
**Simple:** Wearing headphones, you hear footsteps and instantly know they are behind you and a little above, on the stairs.

### ambisonics (360 audio capture and playback)
**Meaning:** A full-sphere audio representation capturing direction in all dimensions, rotated by head tracking at playback.
**Usage:** "Ambisonics for the VR environment beds; rotating the mix with the head sells presence."
**Related:** binaural rendering, spatialization, head tracking, 360 audio
**Plain:** A way to record and store sound from every direction around a point. On playback, the whole sound field rotates to match where the listener turns their head.
**Simple:** In a virtual forest headset, you turn your head and the birdsong stays in the same treetop instead of turning with you.

### audio zones and portals (sound propagation spaces)
**Meaning:** Partitioning the world into acoustic zones connected by portals, so occlusion and reverb change at thresholds.
**Usage:** "Audio portals at the doorway muffle the ballroom band from the corridor."
**Related:** reverb zones, occlusion, propagation spaces, indoor-outdoor blends
**Plain:** The game world is split into sound areas linked by openings (portals), so muffling and echo change as sound or the listener passes through those openings.
**Simple:** Standing in a hallway, the party music from the ballroom sounds muffled through the doorway, then gets clear when you step inside.

### underwater audio filtering (submersion lowpass)
**Meaning:** Applying lowpass filtering and altered reverb when the listener goes underwater, a submersion state effect.
**Usage:** "Underwater filtering cuts everything above 800 Hz; surface sounds swell back on breaching."
**Related:** occlusion filtering, submersion state, lowpass, medium transitions
**Plain:** When the listener goes underwater, the game cuts high-pitched sounds and changes the echo, so everything sounds muffled until they surface.
**Simple:** You dive into a lake and the shouting above turns to dull thumps; you pop up and the voices are sharp again.

### proximity voice chat (positional voice)
**Meaning:** Voice chat attenuated and spatialized by speaker position, so nearby players sound near and distant ones fade.
**Usage:** "Proximity voice chat made the stealth whisper work; shouting carries further."
**Related:** spatialization, attenuation curves, voice chat DSP, noise suppression
**Plain:** Voice chat where each player's voice comes from their character's position, so nearby players sound close and faraway players fade out.
**Simple:** You whisper to a teammate beside you; the enemy across the map can't hear you, but a shout carries farther.

### echo cancellation and noise suppression (voice DSP)
**Meaning:** Voice processing removing speaker echo and background noise so chat stays intelligible on open mics.
**Usage:** "Noise suppression clipped the keyboard but also the consonants; lighten it."
**Related:** voice chat, DSP chains, gain control, open-mic detection
**Plain:** Processing voice chat to remove the echo of your own speakers and background noise, so speech stays clear when a microphone is always on.
**Simple:** Your friend's game audio and barking dog vanish from the call, leaving only their voice.

### parameter-driven audio (continuous game parameters)
**Meaning:** Sounds driven by continuous values (speed, health, tension) mapped to pitch, filters, and layer gains every frame.
**Usage:** "Parameter-driven engine audio tracks RPM directly; events would just stutter."
**Related:** RTPC-style parameters, adaptive music, continuous control, mix snapshots
**Plain:** Sounds controlled by game values that change smoothly, like speed or health. Every frame those values adjust pitch, filtering or layer volumes.
**Simple:** As you press the gas in a racing game, the engine hum rises smoothly with your speed instead of jumping between a few recordings.

### switch and state based audio (music states, game states)
**Meaning:** Discrete audio states and switches (weapon equipped, surface, combat state) selecting which sounds and music play.
**Usage:** "State based audio swaps the battle music when combat state flips to exploration."
**Related:** adaptive music, switches, game-state audio, containers
**Plain:** Sound chosen from fixed options and states, such as which weapon is held, what surface you walk on, or whether you are in combat.
**Simple:** Your boots sound like crunching snow on snow and clacking on wood, and battle music switches on only when a fight begins.

### LFE channel (subwoofer channel)
**Meaning:** The low-frequency effects channel routed only to a subwoofer in surround layouts, carrying deep explosions and rumble.
**Usage:** "Keep the LFE for the cannon only; dialogue leaking there sounds broken on woofers."
**Related:** surround mix, 5.1/7.1 layouts, bass management, subwoofer
**Plain:** A separate sound channel in surround setups that goes only to the subwoofer (the bass speaker), carrying deep rumbles like explosions.
**Simple:** A cannon fires and the floor shakes from the bass box, while the voices still come from the main speakers.

### headphone vs speaker mix translation
**Meaning:** Checking mixes on both playback systems because reverb, bass, and spatial cues translate very differently.
**Usage:** "The mix fell apart on TV speakers; the sub content was carrying the impacts."
**Related:** loudness normalization, binaural rendering, mix checking, reference monitors
**Plain:** Testing a game's sound mix on both headphones and speakers, because echo, bass and sense of direction can come across very differently on each.
**Simple:** The explosions shake on headphones, but on a thin TV speaker they sound weak, so the sound designer adjusts them.

### audio listener and audio source (emitter)
**Meaning:** The audio listener is the point, usually on the camera or player, from which sound is heard; audio sources are positioned emitters in the scene. The engine uses their positions for volume falloff, panning, Doppler and occlusion.
**Usage:** "Move the audio listener to the character in third person, or footsteps pan oddly when the camera orbits."
**Related:** spatial audio, attenuation, sound effects, Doppler effect
**Plain:** The listener is the game's pair of ears, usually on the camera; sources are spots in the world that make sound. Distance and direction between them shape what you hear.
**Simple:** Like standing in a park: a dog barking near your left ear is loud on that side, a distant car is faint.

### sound effects (SFX)
**Meaning:** All non-music game sounds, such as footsteps, weapons, impacts, UI clicks and ambience, usually triggered by gameplay events and often randomised in pitch and variation to avoid repetition.
**Usage:** "Add three footstep SFX variations per surface and randomise the pitch slightly."
**Related:** audio listener and audio source, procedural audio (synthesized sound effects), audio middleware, mix snapshot / mix state blending
**Plain:** SFX (sound effects) are all the sounds in a game other than music, like footsteps, explosions and button clicks.
**Simple:** Like the clinks, door creaks and footsteps added to a film, separate from its soundtrack.

### Wwise (Audiokinetic Wwise)
**Meaning:** A widely used commercial game audio middleware with an authoring tool and runtime engine; sound designers build events, containers, mixing and game-driven parameters in the tool, and the game triggers them by name through the API.
**Usage:** "The footsteps are a Wwise switch container; code just posts the Play_Footstep event and sets the surface switch."
**Related:** audio middleware (Wwise / FMOD-style systems), FMOD Studio, audio event (sound event), audio bank (sound bank)
**Plain:** A popular program for building and mixing all the sounds in a video game, which then plays them in the game when told to.
**Simple:** Like a music mixing desk that sound designers set up, and the game just presses the right buttons while you play.

### FMOD Studio
**Meaning:** A commercial game audio middleware whose authoring tool uses a DAW-style timeline for events, with parameters, markers and a mixer, plus a runtime API the game calls; popular with indie and mid-size teams.
**Usage:** "The engine sound is an FMOD event with an RPM parameter; just update it every frame."
**Related:** audio middleware (Wwise / FMOD-style systems), Wwise (Audiokinetic Wwise), FMOD timeline and logic markers, audio event (sound event)
**Plain:** A popular program for creating and arranging a game's sounds and music, which the game then plays as you do things.
**Simple:** Like a music app where you lay out sounds on a timeline, and the game hits play at the right moment.

### EQ (equalization)
**Meaning:** Boosting or cutting the level of specific frequency ranges in a sound with filters such as high-pass, low-pass, shelf and parametric bands; used to clean up recordings, make sounds sit together in the mix or simulate distance and muffling.
**Usage:** "High-pass the ambience at 120 Hz with EQ so it stops muddying the music."
**Related:** DSP (Digital Signal Processing), mixing (audio mixing), occlusion (audio occlusion), compression, limiting, and gating (dynamics processing)
**Plain:** Turning up or down certain parts of a sound, like the deep bass or the sharp highs, to make it clearer or fit better with other sounds.
**Simple:** Like the bass and treble knobs on a car stereo.

### audio event (sound event)
**Meaning:** A named, authored audio action that game code triggers, such as Play_Footstep, which can start, stop or change sounds with all its variations and logic defined by the sound designer rather than in code.
**Usage:** "Code only posts the audio event; which gunshot sample plays is the sound designer's call."
**Related:** audio middleware (Wwise / FMOD-style systems), Wwise (Audiokinetic Wwise), FMOD Studio, animation notifiers
**Plain:** A named sound trigger, like 'door opens', that the game fires, while the sound designer decides what it actually sounds like.
**Simple:** Like a doorbell button: the visitor just presses it, and the homeowner chooses which chime plays.

### Wwise containers (switch, blend, sequence, random)
**Meaning:** Wwise's building blocks for organising sounds inside an event: random containers pick a variation, sequence containers play in order, switch containers choose by game state such as surface, and blend containers crossfade children by a game parameter.
**Usage:** "Put the footsteps in a switch container by surface, each holding a random container of six steps."
**Related:** Wwise (Audiokinetic Wwise), variation pool / random container (round-robin selection), switch and state based audio (music states, game states), parameter-driven audio (continuous game parameters)
**Plain:** Ways to group sounds in a popular game audio tool so the game picks a random one, plays them in order, picks one by situation or blends them smoothly.
**Simple:** Like a jukebox that can shuffle songs, play an album in order, or pick a playlist depending on the mood of the room.

### ADSR envelope (attack, decay, sustain, release)
**Meaning:** A four-stage shape that controls how a sound's level, or another parameter, changes over time: attack rises to peak, decay falls to the sustain level held while the note lasts, and release fades out after it ends.
**Usage:** "Give the engine hum a 200 ms attack in the ADSR so it doesn't click when it starts."
**Related:** procedural audio (synthesized sound effects), DSP (Digital Signal Processing), granular synthesis, loop points and crossfade loops (sample-accurate looping)
**Plain:** A way to shape how a sound starts, holds and fades: how fast it gets loud, how much it settles, how long it stays and how slowly it dies away.
**Simple:** Like a piano note that hits hard, softens a bit, rings while you hold the key and fades when you let go.

### barks (short character voice lines)
**Meaning:** Short, context-triggered voice lines that characters shout during gameplay, such as 'Reloading!', 'Grenade!' or 'Where did he go?', chosen by a system that tracks cooldowns and priority to avoid repetition.
**Usage:** "The guards repeat the same bark every five seconds; add a cooldown and more variations."
**Related:** dialogue system (dialogue tree, branching dialogue), voice-over pipeline (VO pipeline), NPC (non-player character), audio event (sound event)
**Plain:** Short phrases game characters call out during play, like 'Reloading!' or 'Over there!', to show what they're doing or thinking.
**Simple:** Like a football player shouting 'Man on!' or 'Pass it!' during the game.

### voice-over pipeline (VO pipeline)
**Meaning:** The workflow for game dialogue audio: script and line database, placeholder text-to-speech, casting and recording sessions, editing and mastering, localization into other languages, and automated import with line IDs into the game.
**Usage:** "The VO pipeline auto-imports by line ID, so renaming lines in the script breaks the build."
**Related:** localization, barks (short character voice lines), dialogue system (dialogue tree, branching dialogue), lip sync (phoneme to viseme)
**Plain:** The whole process of getting spoken lines into a game, from writing scripts and recording actors to translating and putting the audio in.
**Simple:** Like making a radio drama: write the script, book actors, record, edit, then dub it into other languages.

### musical quantization (beat-synced transitions)
**Meaning:** Delaying music changes, such as switching segments, adding layers or firing stingers, until the next musical boundary like a beat, bar or marker, so interactive music transitions stay in time with the track.
**Usage:** "Quantize the combat transition to the next bar; switching on the exact frame sounds like a skip."
**Related:** adaptive music (vertical layers and horizontal re-sequencing), stinger (sting, musical punctuation), FMOD timeline and logic markers, music stem (layer / stem crossfade)
**Plain:** Waiting for the right moment in the beat before changing a game's music, so the change sounds musical instead of abrupt.
**Simple:** Like a DJ waiting for the end of a bar before dropping the next track.

### FMOD timeline and logic markers
**Meaning:** In FMOD Studio, an event's timeline holds audio clips laid out in time, and logic markers such as loop regions, destination markers, transition markers and tempo markers control where playback loops or jumps, often based on parameters.
**Usage:** "Put a loop region on the combat section and a transition marker to the outro when intensity drops to zero."
**Related:** FMOD Studio, musical quantization (beat-synced transitions), adaptive music (vertical layers and horizontal re-sequencing), loop points and crossfade loops (sample-accurate looping)
**Plain:** A track of sounds laid out in time inside a popular game audio tool, with signposts telling the music where to repeat or jump to next.
**Simple:** Like a song sheet marked 'repeat this chorus until the dancers stop, then jump to the ending'.

### acoustic simulation (Steam Audio, sound propagation)
**Meaning:** Computing how sound travels through 3D level geometry, including occlusion, reflections, reverb and paths around corners, often by ray tracing acoustic rays at runtime or baking results; Steam Audio is a widely used free plugin for it.
**Usage:** "Bake the reverb probes with Steam Audio so the cathedral sounds different from the corridor."
**Related:** occlusion (audio occlusion), sound diffraction (audio pathing around corners), convolution reverb (impulse response reverb), audio zones and portals (sound propagation spaces)
**Plain:** Working out how sound bounces, echoes and gets blocked in a game's 3D spaces, so a cave sounds like a cave and walls muffle voices.
**Simple:** Like hearing a friend's voice echo in a tunnel but sound muffled through a closed door.

### sound diffraction (audio pathing around corners)
**Meaning:** Modelling sound bending around obstacles and through openings, by finding paths from source to listener around edges or via portals, so a sound behind a corner comes from the doorway direction and is filtered rather than fully muffled.
**Usage:** "With diffraction the gunfire in the next room comes from the doorway, not through the wall."
**Related:** occlusion vs obstruction (audio), acoustic simulation (Steam Audio, sound propagation), audio zones and portals (sound propagation spaces), spatialization (positional audio)
**Plain:** How a game makes sounds bend around corners and through doorways, so you hear them coming from the opening, not straight through walls.
**Simple:** Like hearing music from another room seem to come out of the open door rather than through the wall.

### HDR audio (dynamic loudness window)
**Meaning:** A mixing approach where sounds keep real-world loudness values and a moving window, set by the loudest sounds currently playing, decides what is audible; quieter sounds drop out automatically during loud moments, keeping the mix clear.
**Usage:** "With HDR audio the explosion pushes the window up and the birdsong just disappears until it's quiet again."
**Related:** mixing (audio mixing), ducking (sidechain ducking), compression, limiting, and gating (dynamics processing), audio priority and distance culling (voice limits)
**Plain:** A way of mixing game sound so loud events automatically push quieter sounds out of the way, like real ears do, keeping the important sounds clear.
**Simple:** Like not hearing birds at all while a train roars past, then noticing them again once it's gone.

### Dolby Atmos for games (height channels)
**Meaning:** An object-based surround format that adds height channels and places sounds as objects in 3D rather than in fixed speaker channels; for games it is supported mainly on Xbox and Windows PC, rendering to speakers, soundbars or headphones.
**Usage:** "Route the helicopter as an Atmos object so it's actually overhead on height speakers."
**Related:** spatialization (positional audio), binaural rendering (3D audio for headphones), surround / immersive mixing (5.1, Atmos concepts generically), HRTF (Head-Related Transfer Function)
**Plain:** A surround sound system that can place game sounds above you as well as around you, on speakers or headphones.
**Simple:** Like hearing a helicopter clearly pass over your head, not just from the left or right.

### granular synthesis
**Meaning:** A sound synthesis technique that chops audio into tiny grains, a few milliseconds each, and replays them with varied pitch, position, density and overlap, producing evolving textures; used in games for engines, wind, rain and stretchable ambiences.
**Usage:** "The engine uses granular synthesis from one recorded rev-up, so RPM changes stay smooth."
**Related:** procedural audio (synthesized sound effects), DSP (Digital Signal Processing), ADSR envelope (attack, decay, sustain, release), parameter-driven audio (continuous game parameters)
**Plain:** Making new sounds by cutting a recording into tiny pieces and replaying them in different ways, which creates smooth, changing textures.
**Simple:** Like cutting a recording of rain into thousands of tiny snippets and shuffling them to make endless rain that never repeats.

### dynamic range settings (night mode audio)
**Meaning:** A player-facing audio option that sets how much the game's mix is compressed: a wide range for home theatres, and a narrow night mode that lowers loud peaks and raises quiet sounds for small speakers or late-night play.
**Usage:** "Night mode squashes explosions by 12 dB so players don't wake the neighbours."
**Related:** dynamic range compression (audio), loudness normalization (LUFS targeting), headphone vs speaker mix translation, compression, limiting, and gating (dynamics processing)
**Plain:** A game sound setting that makes loud bangs quieter and soft sounds louder, so you can play at night without waking anyone.
**Simple:** Like turning on night mode on a TV so explosions don't wake the baby but voices stay clear.

### sound designer and audio implementer (technical sound designer)
**Meaning:** Game audio roles: the sound designer creates and edits the sounds themselves, while the audio implementer or technical sound designer hooks them into the game through middleware, events, parameters and scripts, and keeps memory and voice budgets in check.
**Usage:** "The sound designer made the new gun layers; the implementer still needs to wire the distance tails into the event."
**Related:** audio middleware (Wwise / FMOD-style systems), Foley (recorded action sounds), audio event (sound event), voice budgeting
**Plain:** The people behind game sound: one creates the sounds, the other sets them up so they play at the right time in the game.
**Simple:** Like a chef who cooks the dishes and a waiter who makes sure each one reaches the right table at the right time.

### audio spline emitters (river and line sources)
**Meaning:** Sound sources placed along a spline or line, such as rivers, roads or shorelines, where the emitter moves to the nearest point to the listener or spreads across several points, so the sound follows the shape instead of coming from one spot.
**Usage:** "Use a spline emitter for the river; a single point source makes it sound like a fountain."
**Related:** audio listener and audio source (emitter), spatialization (positional audio), ambience bed (ambient loop layers), spline
**Plain:** A sound placed along a line, like a river or highway, so it seems to come from the whole thing rather than one point.
**Simple:** Like walking along a stream and always hearing it beside you, not from one fixed spot behind.

### digital audio workstation (DAW, Reaper, Ableton, FL Studio)
**Meaning:** Software for recording, arranging, editing and mixing sound and music. Game audio work often uses it to export many short variations in one batch.
**Usage:** "Lay the footsteps out in the DAW and batch-render them as 24 separate files."
**Related:** sound effects, music stem, variation pool, audio plugin
**Plain:** A program for making and mixing music and sound.
**Simple:** A recording studio that fits in a laptop.

### sfxr-style sound generator (jsfxr, Bfxr, ChipTone)
**Meaning:** Small tools that make retro sound effects such as jumps, coins and explosions from a few sliders and random buttons. They suit jams, prototypes and pixel games.
**Usage:** "Use jsfxr for placeholder sounds today, silence makes the prototype feel broken."
**Related:** procedural audio, chiptune, placeholder audio, game jam
**Plain:** A tiny tool that makes beeps and booms for games at the press of a button.
**Simple:** A toy keyboard with one key for "coin" and another for "boom".

### chiptune (tracker music, 8-bit music)
**Meaning:** Music in the style of old sound chips with simple waveforms and few voices, often written in tracker programs that show notes as columns.
**Usage:** "Three channels and a noise drum are enough for the chiptune boss theme."
**Related:** sfxr-style sound generator, adaptive music, pixel art, PSG
**Plain:** Music that sounds like old game consoles.
**Simple:** A song played by a very talented doorbell.

### placeholder audio (temp sound)
**Meaning:** Temporary sounds added early so timing and feel can be judged. They need a clear name or tag so none of them ships by mistake.
**Usage:** "Tag all placeholder audio with TMP and let the build fail if any is left."
**Related:** placeholder art, sfxr-style sound generator, asset licence check, asset validation
**Plain:** Stand-in sounds until the real ones are made.
**Simple:** Humming a tune because the band hasn't arrived yet.

### sound layering
**Meaning:** Building one effect from several sounds, each with its own job, such as a click for attack, a body for weight and a tail for space.
**Usage:** "The punch lacks weight, layer a low thump under the slap."
**Related:** sound effects, Foley, transient and tail, EQ
**Plain:** Putting several sounds together to make one better sound.
**Simple:** A sandwich: bread, filling and sauce are each dull alone.

### transient and tail (sound anatomy)
**Meaning:** The short sharp start of a sound, which makes it feel immediate, and its decay, which tells of size and space. Silence before the start of a file makes controls feel slow.
**Usage:** "There are 40 ms of silence before the transient, cut it and the jump feels instant."
**Related:** sound layering, ADSR envelope, reverb, responsiveness
**Plain:** The first crack of a sound and the fading rest of it.
**Simple:** The clap of thunder, then the long rumble.

### UI sounds (interface audio)
**Meaning:** Short sounds for hovering, confirming, cancelling and errors in menus. As they repeat constantly, they are quiet, short and related in pitch or material.
**Usage:** "Make cancel the same sound as confirm, only lower, and halve the volume of hover."
**Related:** sound effects, juice, pitch and gain randomization, menu navigation
**Plain:** Little sounds that menus make when you press something.
**Simple:** The soft click of a good pen.

### mixing for small speakers (phone speaker check)
**Meaning:** Checking that important sounds survive on phones and laptops, which play hardly any bass, by adding middle and high content to low effects.
**Usage:** "The boss steps vanish on a phone, add some mid crunch to the low boom."
**Related:** headphone vs speaker mix translation, EQ, LFE channel, mixing
**Plain:** Making sure that the game still sounds right on a tiny phone speaker.
**Simple:** Whispering the message in a clear voice, as the line is bad.

### silence and dynamic contrast (audio pacing)
**Meaning:** Planning quiet moments so that loud ones have an effect and ears can rest. Constant full loudness makes everything seem equally unimportant.
**Usage:** "Drop the music out for ten seconds before the boss door."
**Related:** adaptive music, difficulty curve, loudness normalization, ambience bed
**Plain:** Using quiet on purpose, so the loud parts feel big.
**Simple:** The hush before everyone shouts "surprise!".

### audio sprite (combined sound file)
**Meaning:** Many short sounds packed into one audio file with a list of start and end times, so a browser loads one file and not dozens.
**Usage:** "Pack the UI sounds into an audio sprite and save forty requests."
**Related:** Howler.js, sprite sheet, audio bank, initial download size
**Plain:** One sound file with lots of little sounds in it.
**Simple:** One tape with all the jingles, and a note of when each begins.

### generative music (procedural music)
**Meaning:** Music created by rules while the game runs, choosing notes, rhythms or fragments according to the situation, so it doesn't loop audibly.
**Usage:** "Let the generative music pick from five safe notes, then nothing sounds wrong."
**Related:** adaptive music, procedural audio, musical quantization, granular synthesis
**Plain:** Music that the game makes up as you play.
**Simple:** Wind chimes: always in tune, never twice the same.

### sound concurrency (max instances, voice limiting per sound)
**Meaning:** A rule that limits how many copies of the same sound or group may play at once and what happens beyond that, such as stopping the oldest. It prevents twenty explosions from becoming one distorted wall of noise.
**Usage:** "Set footstep concurrency to six and drop the quietest; the crowd is eating all our voices."
**Related:** voice stealing and virtual voices, audio priority and distance culling, object pooling, compression, limiting, and gating
**Plain:** A limit on how often the same sound can play at the same time.
**Simple:** Like a teacher who lets three children speak at once at most, so you can still understand something.

### leitmotif (character theme)
**Meaning:** A short recurring musical phrase linked to a character, place or idea. By changing its tempo, instrument or key, the score can remind players of someone or hint at a twist without a word.
**Usage:** "Play the villain's leitmotif on a music box in the first village; attentive players will notice."
**Related:** adaptive music, music stem, foreshadowing, stinger
**Plain:** A little tune that belongs to a character and returns whenever they matter.
**Simple:** Like recognising a friend by their knock before you open the door.

### soundscape (ambient sound design)
**Meaning:** The complete acoustic picture of a place: constant background, random details such as birds or creaks, and distant events, layered and changing with time or weather. It tells players where they are even with closed eyes.
**Usage:** "The forest soundscape needs silence before the wolf, so mute the birds ten seconds earlier."
**Related:** ambience bed, audio spline emitters, silence and dynamic contrast, reverb zone
**Plain:** All the background sounds that together make a place feel real.
**Simple:** Close your eyes at a railway station: rolling cases, a far-off announcement, pigeons. You know exactly where you are.

### walla (crowd murmur)
**Meaning:** Unintelligible background chatter recorded or assembled to suggest a crowd. Single recognisable words stand out badly when looped, so it is kept vague and enriched with occasional separate shouts or laughs.
**Usage:** "One voice in the walla says pizza every eleven seconds; cut it out."
**Related:** ambience bed, barks, soundscape, loop points and crossfade loops
**Plain:** The murmur of many people talking, in which no single word can be understood.
**Simple:** Like a restaurant heard through the wall: plenty of voices, not one sentence.

### whoosh and riser (movement and tension sounds)
**Meaning:** Two building blocks of sound design: a whoosh is a short air sound for fast movement such as swings or menu changes, and a riser is a sound that climbs in pitch or volume to build tension before a hit.
**Usage:** "The whoosh has to peak just before the blade connects, not after."
**Related:** sound layering, stinger, transient and tail, slash trail mesh
**Plain:** One is the swish of something moving fast, the other a rising sound that says something is about to happen.
**Simple:** A whoosh is the swing of a skipping rope; a riser is the roller coaster clanking up to the top.

### scratch VO (temp voice, placeholder dialogue)
**Meaning:** Quick temporary voice recordings by the team, or synthetic voices, used to test timing, length and clarity of lines before actors are booked. Each file must be tracked so that none ships by accident.
**Usage:** "Record scratch VO this week, because half these lines will be rewritten after the playtest."
**Related:** voice-over pipeline, placeholder audio, barks, cutscene
**Plain:** Rough voice recordings used until the real actors record the lines.
**Simple:** Like humming the melody to the band before the singer arrives.

### AudioWorklet (browser audio thread)
**Meaning:** A Web Audio feature that runs custom JavaScript or WebAssembly audio processing on the audio rendering thread. It replaces the old ScriptProcessorNode and avoids crackle when the main thread is busy.
**Usage:** "Move the synth into an AudioWorklet; every garbage collection currently clicks."
**Related:** Web Audio API, procedural audio, audio unlock, WebAssembly
**Plain:** A way for web pages to create sound in a separate lane, so that it doesn't stutter.
**Simple:** Like giving the drummer a separate room, so that arguments in the kitchen don't break the beat.

### game audio
**Meaning:** All sound in a game, including music, effects, ambience and voice, together with the systems that trigger, mix and position it in response to play. It is both a creative discipline and an implementation job.
**Usage:** "Game audio isn't just making the files, someone has to wire every one to an event."
**Related:** audio implementation, sound design, audio middleware
**Plain:** Everything you hear while playing, and the machinery that decides when and how it plays.
**Simple:** A live radio play where the sound crew must react to whatever the actors suddenly decide to do.

### game music (soundtrack, OST)
**Meaning:** Music written or licensed for a game. In play it often loops, layers and switches with the situation, while the original soundtrack (OST) is the version arranged for listening on its own.
**Usage:** "The OST track is three minutes, but in game it needs to loop and drop to a calm version."
**Related:** adaptive music, loop points, composer
**Plain:** The songs and background music of a game, which often change with what you are doing.
**Simple:** A pianist at a silent movie who plays softly in quiet scenes and hammers the keys during the chase.

### composer
**Meaning:** In game development, the person who writes the music, planning loops, layers and transitions so it can follow play. They work with audio designers or middleware and often deliver stems instead of only finished tracks.
**Usage:** "Ask the composer for stems so we can bring the drums in when combat starts."
**Related:** adaptive music, spotting session
**Plain:** The person who creates a game's music and makes sure it can stretch and change as people play.
**Simple:** Someone writing music for a dance with no fixed length, so each part must join cleanly to any other.

### 2D vs 3D sound (non-spatial sound)
**Meaning:** A 2D sound plays the same regardless of positions, suiting menus, music and narration. A 3D sound is attached to a point in the world and changes in volume and direction as source or listener moves.
**Usage:** "The click is silent far from the origin because it's set to 3D, make it 2D."
**Related:** spatialization, audio listener, attenuation
**Plain:** Some sounds are simply played to you, others come from a spot in the game world and fade as you walk away.
**Simple:** A voice in your headphones stays put, while a ringing phone on a desk gets louder as you approach.

### footsteps (footstep sounds)
**Meaning:** Walking sounds triggered by animation events or movement, varied by surface, speed and footwear. They give feedback about the ground and warn of nearby characters, so stealth and competitive games mix them carefully.
**Usage:** "Raycast for the surface type and pick the footstep set from that."
**Related:** animation event, sound variation, audio cue
**Plain:** The sounds of walking, which change on wood, gravel or water and can reveal that someone is near.
**Simple:** At home you can tell from the creak of the stairs that someone is coming up.

### reverb
**Meaning:** The tail of reflections that tells a listener about a space. Games apply it through zones or calculate it from geometry, so the same gunshot sounds dry in a field and long in a cave.
**Usage:** "Put a reverb zone in the tunnel and fade it out near the exits."
**Related:** audio zone, sound occlusion, spatialization
**Plain:** The lingering echo that makes a sound feel like it is in a bathroom, a church or outdoors.
**Simple:** Clap in an empty stairwell and then in a closet full of coats, and hear the difference.

### low-pass filter
**Meaning:** An effect that cuts frequencies above a set point, leaving the lows. Game audio uses it for sounds behind walls, far away or heard underwater, and to muffle the mix in a pause menu or near death.
**Usage:** "Drive the low-pass cutoff from the occlusion check so the voice dulls behind the door."
**Related:** sound occlusion, attenuation, audio mixer
**Plain:** A filter that takes away the bright, high parts of a sound so it seems muffled.
**Simple:** A neighbor's party through the wall: you hear the thumping bass but not the words.

### volume (gain, decibel)
**Meaning:** Volume is how loud audio plays, and gain is the factor applied to the signal. Decibels are a logarithmic scale: about minus 6 dB halves the amplitude, and roughly minus 10 dB sounds about half as loud.
**Usage:** "Don't feed the slider straight into amplitude, convert it to decibels or the bottom half does nothing."
**Related:** volume sliders, audio clipping, audio mixer
**Plain:** How loud something is. It is often measured in decibels, a scale where equal steps feel more even to our ears.
**Simple:** Going from one lamp to two is obvious, going from twenty to twenty-one is barely noticeable, and loudness behaves similarly.

### volume sliders (audio settings)
**Meaning:** Player controls for the loudness of categories such as master, music, effects and voice, usually mapped to mixer buses with a curve that feels even. The values are saved between sessions.
**Usage:** "The music slider also lowers dialogue, those are routed to the same bus."
**Related:** audio bus, audio mixer, volume
**Plain:** Settings that let you turn music, sound effects and speech up or down separately.
**Simple:** Separate taps for hot and cold water let you get just the mix you like.

### panning (stereo panning)
**Meaning:** Distributing a sound between the left and right channels to place it across the stereo field. In games it usually follows the source's position relative to the camera or listener, often keeping total loudness steady.
**Usage:** "Pan the coin sound by its screen position, just don't go fully to one side."
**Related:** spatialization, mono vs stereo files, attenuation
**Plain:** Sending more of a sound to one ear or speaker so it seems to come from that side.
**Simple:** Slide a singer across the stage and the voice seems to move from your left to your right.

### mono vs stereo files
**Meaning:** Mono files have one channel and stereo files two. Positioned effects are usually mono because the engine pans them from their location, while music, wide ambiences and interface sounds often stay stereo. Stereo takes twice the raw data.
**Usage:** "That explosion ignores direction because it's a stereo file, downmix it to mono."
**Related:** spatialization, panning, sound budget
**Plain:** A mono sound is a single track, a stereo one has separate left and right. Sounds placed in the world work best as one track.
**Simple:** A single firefly can be put anywhere in the garden, but a painted backdrop already has its own left and right.

### audio clipping (distortion, peaking)
**Meaning:** Harsh distortion when a signal exceeds the maximum level and its peaks are cut flat. In games it often comes from many sounds adding up at once, so mixes leave headroom and use limiters on the master bus.
**Usage:** "Twenty explosions at once and the master clips, limit the voices and add a limiter."
**Related:** headroom, limiter, voice limiting
**Plain:** A crackly, harsh noise when sound is louder than the system can reproduce.
**Simple:** A glass filled past the brim: whatever doesn't fit is simply lost off the top.

### audio latency (sound delay)
**Meaning:** The time between a game event and the player hearing it, from audio buffering, processing, the operating system and the output device. Wireless headphones can add a lot, which matters for rhythm and action games.
**Usage:** "Hits sound late on Bluetooth, add a latency offset in the options."
**Related:** audio buffer size, audio calibration, input lag
**Plain:** The small wait between something happening on screen and its sound reaching your ears.
**Simple:** You see a drummer far across a field hit the drum before you hear it.

### audio buffer size
**Meaning:** The number of samples prepared at a time for the sound device. A small buffer lowers delay but risks dropouts if the game can't refill it in time, while a large one is safer but later.
**Usage:** "Raise the buffer size on low-end phones, the crackles matter more than a few milliseconds."
**Related:** audio latency, audio crackling, sample rate
**Plain:** How much sound the game prepares ahead. Less means quicker response, more means fewer glitches.
**Simple:** Carrying water in a small cup gets the first sip there fast, but you must keep running back without ever being late.

### audio crackling (pops, buffer underrun)
**Meaning:** Clicks or stutter heard when the sound device runs out of prepared samples, typically from CPU spikes, slow streaming or too small a buffer. Pops can also come from sounds starting or stopping abruptly without a short fade.
**Usage:** "The crackling lines up with the autosave hitch, the audio thread is starving."
**Related:** audio buffer size, audio streaming, fade-in and fade-out
**Plain:** Snaps and stutters in the sound, often because the computer couldn't keep up for a moment.
**Simple:** A conveyor belt feeding a machine: if the parts arrive late, the machine bangs on empty.

### WAV vs OGG vs MP3
**Meaning:** WAV usually holds uncompressed audio, quick to play and good for short effects. Ogg Vorbis and MP3 are lossy and much smaller, suiting music. MP3 encoders add padding that can break loops, so games often prefer OGG.
**Usage:** "Keep the gunshots as WAV and ship the music as OGG."
**Related:** audio compression, audio streaming, loop points
**Plain:** Three kinds of sound file. One keeps everything and is large, the other two shrink the sound by dropping detail you barely hear.
**Simple:** A suitcase packed ready to wear versus vacuum-packed clothes that save space but need unpacking.

### music crossfade (audio crossfade)
**Meaning:** Lowering one track while raising another over a short time to change music or ambience smoothly. Equal-power curves avoid a dip in the middle, and timing the switch to the beat helps tracks fit.
**Usage:** "Crossfade over two seconds when you walk from the village into the forest."
**Related:** fade-in and fade-out, adaptive music, tempo
**Plain:** One piece of music gently takes over from another instead of cutting off.
**Simple:** Two dimmer switches turned in opposite directions, one lamp taking over from the other.

### fade-in and fade-out
**Meaning:** Gradually raising a sound from silence or lowering it to silence. Games use fades for scene changes, starting and stopping loops and removing clicks, usually with a curve instead of an instant volume change.
**Usage:** "Give the engine loop a short fade-out, stopping it dead makes a pop."
**Related:** music crossfade, volume, audio crackling
**Plain:** Sound that slowly appears or slowly disappears.
**Simple:** A car radio eased down with the knob instead of yanking out the plug.

### battle music (combat music transition)
**Meaning:** Music that takes over or intensifies when combat begins and relaxes afterwards. Transitions are often timed to beats or bars, with a delay before leaving combat so the track doesn't flip back and forth.
**Usage:** "Wait a few seconds after the last enemy drops before leaving the battle music."
**Related:** adaptive music, music crossfade, hysteresis
**Plain:** The tense music that starts when a fight breaks out and calms down when it ends.
**Simple:** A sports stadium organ that picks up when the home team attacks.

### boss theme
**Meaning:** A distinctive piece written for a major enemy encounter, often with an intro, a loop and new sections or layers for each phase of the fight. It signals stakes and gives the enemy an identity.
**Usage:** "Cue the second section of the boss theme when the health bar hits half."
**Related:** boss phase, adaptive music, leitmotif
**Plain:** Special music for an important, tough opponent, which often changes as the fight goes on.
**Simple:** A wrestler's entrance song: you know who has arrived before you see them.

### victory and defeat jingles
**Meaning:** Short musical phrases, often called stingers, played when a level or match is won or lost. They give instant emotional feedback and should cut or duck the background music cleanly.
**Usage:** "Duck the level music and fire the win jingle on the same frame as the banner."
**Related:** stinger, audio cue, ducking
**Plain:** Brief tunes that tell you right away that you won or lost.
**Simple:** The cheerful ding of a finished microwave, or the sad trombone after a joke falls flat.

### diegetic music (in-world radio)
**Meaning:** Music with a source inside the game world, such as a radio or street band, that characters could hear. It is usually positioned, filtered and affected by the room, unlike the background score.
**Usage:** "Make the jukebox diegetic, muffle it when you step outside."
**Related:** spatialization, low-pass filter, non-diegetic sound
**Plain:** Music that actually plays inside the story, so the characters hear it too.
**Simple:** A song from a café speaker in a film scene, not the soundtrack only the audience hears.

### audio cue
**Meaning:** A sound that tells the player something happened or is about to, such as low health, a cooldown ready or an attack from behind. Good cues are distinct, consistent and paired with a visual for accessibility.
**Usage:** "There's no audio cue for the parry window, players keep missing it."
**Related:** game feedback, sound signature, telegraphing
**Plain:** A sound that gives you information, so you know something without having to look.
**Simple:** A kettle whistles and you know the water is ready from the next room.

### sound signature (audio identity)
**Meaning:** A recognizable sonic character belonging to one weapon, character, ability or event, so players can identify it by ear. It relies on distinct pitch, rhythm and texture that survive a busy mix.
**Usage:** "The sniper needs its own sound signature, right now it blends in with the rifles."
**Related:** audio cue, readability, weapon sound design
**Plain:** A sound so particular that you know who or what made it without seeing it.
**Simple:** You can tell which family member is home by how they jingle their keys.

### weapon sound design (gunshot layers)
**Meaning:** Building a weapon's sound from layers such as the initial transient, low body, mechanical action and environmental tail, with variations per shot and distance so it feels powerful and doesn't repeat.
**Usage:** "Swap the tail layer indoors and keep the punch and mechanism the same."
**Related:** sound layering, reverb, sound variation
**Plain:** A game gun's bang is put together from several sounds so it feels heavy and fits the place.
**Simple:** A thunderclap has a sharp crack, a deep boom and a rumble that rolls away.

### creature sounds (monster vocals)
**Meaning:** Vocal sounds for invented beings, made by layering and processing recordings of animals, voices and objects. Sets for idle, alert, attack, pain and death share a character so the creature reads as one being.
**Usage:** "Pitch the walrus down under the human snarl and you've got the ogre."
**Related:** pitch shifting, sound layering, sound signature
**Plain:** Growls and screeches for monsters, mixed together from real animals and people.
**Simple:** A dragon drawing borrows a lizard, a bat and a snake, and sound designers do that with voices.

### room tone
**Meaning:** The faint background sound of an apparently silent space, used under indoor scenes and dialogue. It prevents dead digital silence and smooths gaps between edited voice lines.
**Usage:** "Lay some room tone under the dialogue so the pauses don't drop to nothing."
**Related:** soundscape, noise floor, voice recording session
**Plain:** The soft hush every room has, which a game adds so quiet moments don't sound switched off.
**Simple:** Even a "silent" kitchen has a fridge hum and a far-off street.

### sound library (SFX pack)
**Meaning:** A collection of ready-made sound effects sold or shared under a license. Teams should check what the license allows, and usually edit and layer the sounds so they don't sound like everyone else's.
**Usage:** "That door creak is from a popular pack, layer something on it and check the license."
**Related:** royalty-free music, sound layering, asset store
**Plain:** A bundle of recorded sounds you can use in your game, following its rules for use. SFX means sound effects.
**Simple:** A box of craft supplies: handy ready pieces, best cut and combined into something of your own.

### field recording
**Meaning:** Capturing sounds on location, such as forests, markets or machinery, for use as effects or ambience. Recordists record long takes, limit wind and handling noise and note where each came from.
**Usage:** "We did field recording at a scrapyard and got all our metal impacts."
**Related:** soundscape, sound library, Foley
**Plain:** Going out with a microphone to record real sounds.
**Simple:** A photographer collects views on a walk, and a recordist collects noises the same way.

### sound budget (audio memory budget)
**Meaning:** The limits set for audio on a target platform: memory for loaded sounds, simultaneous voices, CPU for effects and storage size. Teams meet them through compression, streaming, mono files and voice limits.
**Usage:** "Music has to stream, it's blowing the whole audio memory budget on handheld."
**Related:** voice limiting, audio streaming, memory budget
**Plain:** A cap on how much sound the game may hold and play at once, so it still runs well.
**Simple:** A small backpack forces you to pick which things come along and fold them tight.

### audio implementation
**Meaning:** Connecting sound assets to the game: defining events, choosing variations, setting attenuation and buses and passing values such as speed or health, in engine tools or middleware.
**Usage:** "The sounds are delivered, implementation is what's left, nothing triggers them yet."
**Related:** audio middleware, audio event, audio mixer
**Plain:** The work of making the right sound play at the right moment in the right way.
**Simple:** Having bells is not enough, someone has to wire each one to its own button.

### audio bug (missing sound, stuck loop)
**Meaning:** A fault in playback, such as a silent event, a loop that never stops, doubled triggers or sound cut off by voice limits. Logging events and an audio profiler show what played, where and why it stopped.
**Usage:** "The chainsaw keeps buzzing after death, we never send the stop event."
**Related:** audio profiler, voice limiting, audio event
**Plain:** Something wrong with the sound: it doesn't play, plays twice or never stops.
**Simple:** A doorbell button that sticks keeps ringing long after the visitor has gone.

### spotting session
**Meaning:** A review where audio designers, composer and directors go through footage or a build and decide where music and sound are needed, what they should convey and who delivers them.
**Usage:** "Book a spotting session for level three before the composer starts writing."
**Related:** composer, audio pass, asset list
**Plain:** A meeting where the team walks through the game and notes where each sound or piece of music should go.
**Simple:** Walking through a new house and marking on the walls where every light switch should be.

### audio pass
**Meaning:** A focused round of work that reviews and improves all sound in a level or scene, adding missing effects, balancing levels, placing ambience and fixing transitions.
**Usage:** "The art is locked, so the cave is ready for an audio pass."
**Related:** polish, mixing, spotting session
**Plain:** A stage where the team goes over one part of the game just to make it sound right.
**Simple:** Rereading a letter only to check the spelling, ignoring everything else for now.

### voice recording session (voice booth)
**Meaning:** A booked session where actors record lines in a treated space, following a script with context, line IDs and pronunciation notes. A director captures a few takes, and the chosen ones are cleaned and named for the game.
**Usage:** "Put the context column in the script or the actor will whisper a line shouted across a battlefield."
**Related:** voice-over, dialogue system, localization
**Plain:** Actors read the game's lines into a microphone in a quiet booth while someone guides them.
**Simple:** Like taking several photos of the same pose and keeping the best one.

### voice line processing (radio voice effect)
**Meaning:** Applying effects to recorded speech to fit a source: band limiting and distortion for radios, ring modulation for robots, pitch and reverb changes for ghosts or giants. It can be baked into files or applied at runtime.
**Usage:** "Keep the clean take and add the radio filter at runtime, so it drops when he's in the room."
**Related:** low-pass filter, pitch shifting, reverb
**Plain:** Changing a recorded voice so it sounds like it comes through a walkie-talkie or from a monster.
**Simple:** Talking into a tin can makes your voice sound hollow and strange.

### gibberish speech (Simlish, text beeps)
**Meaning:** Invented speech sounds or short blips that accompany dialogue instead of recorded words. They convey mood and who is talking, cost far less than full voice acting and need no dubbing, while text carries the meaning.
**Usage:** "Give each villager a different beep pitch and we can skip voice-over entirely."
**Related:** voice-over, dialogue system, pitch shifting
**Plain:** Characters make nonsense sounds or beeps while their words appear as text.
**Simple:** A muffled grown-up voice in a cartoon: no words, yet you know someone is being scolded.

### dialogue priority (voice line queue)
**Meaning:** Rules deciding which spoken line plays when several are requested: higher priority lines interrupt or come first, others wait briefly or are dropped. Stale barks are discarded instead of played late.
**Usage:** "The reload bark is cutting off story dialogue, lower its priority."
**Related:** barks, dialogue system, ducking
**Plain:** The game decides who gets to speak so characters don't all talk at once.
**Simple:** In a meeting, a fire warning interrupts anything, while small talk waits or gets forgotten.

### repetition fatigue
**Meaning:** The annoyance players feel when they hear the same line or effect over and over. Audio teams counter it with several variants, random pitch and volume, no immediate repeats and cooldowns on frequent lines.
**Usage:** "One grunt for every hit causes repetition fatigue within minutes, record six."
**Related:** sound variation, pitch shifting, cooldown
**Plain:** Hearing the same sound too often becomes tiring and irritating.
**Simple:** A favorite song set as your alarm soon stops being a favorite.

### dynamic mixing
**Meaning:** Changing levels and effects at runtime according to game state, such as ducking ambience during speech or boosting nearby threats in combat, through mixer snapshots, sidechains or priority rules.
**Usage:** "Use dynamic mixing to pull the music back when the player is nearly dead."
**Related:** ducking, mixer snapshot, audio mixer
**Plain:** The game keeps adjusting which sounds are loud, so the important ones can be heard.
**Simple:** At dinner you lower your voice and turn down the radio when someone takes a phone call.

### focus mute (mute in background)
**Meaning:** Silencing or pausing game audio when the window loses focus or the app goes to the background, often as a setting. Handling the focus events also means resuming sound cleanly on return.
**Usage:** "Add a mute-in-background toggle, some players want to hear the queue pop while alt-tabbed."
**Related:** window focus, pause menu, audio settings
**Plain:** The game goes quiet when you switch to another program.
**Simple:** A friend stops chatting while you answer the door and carries on when you come back.

### licensed music (music licensing)
**Meaning:** Using existing songs with permission from rights holders, typically both for the composition and the recording. Licenses limit platforms, territory, duration and streaming, and an expired one can force removing tracks from a game.
**Usage:** "Add a streamer mode that swaps out the licensed music so videos don't get flagged."
**Related:** royalty-free music, sync license, streamer mode
**Plain:** To put a known song in a game you need permission from its owners, usually paid and with rules.
**Simple:** Borrowing a painting for an exhibition: you may show it as agreed, for as long as agreed.

### royalty-free music
**Meaning:** Music licensed so you don't pay per copy sold or per play, usually after a one-time fee or under set terms. It isn't necessarily free or without restrictions, so read the license for games, trailers and streaming.
**Usage:** "The track is royalty-free, but does the license cover use inside a game?"
**Related:** licensed music, sound library, asset license
**Plain:** Music you can use without paying again each time, though there are still rules and sometimes an upfront price.
**Simple:** Buying a cookbook once and cooking from it for years, without being allowed to reprint it.

### audio description
**Meaning:** Spoken narration of important visual information, such as actions, settings and expressions in cutscenes or trailers, for blind and low-vision players. It is timed around dialogue and offered as an option.
**Usage:** "The twist is purely visual, so the cutscene needs audio description."
**Related:** accessibility, screen reader, cutscene
**Plain:** A narrator says what is happening on screen for people who can't see it well.
**Simple:** A friend at the movies whispers "she's hiding the letter in her coat".

### audio game (sound-only game)
**Meaning:** A game designed to be played entirely by ear, using spatial sound, speech and cues in place of graphics. Such games are playable by blind players and depend on very clear sound design.
**Usage:** "In our audio game you aim by centering the enemy's growl in your headphones."
**Related:** spatialization, audio cue, accessibility
**Plain:** A game you play by listening, with no need to see a screen.
**Simple:** Playing hide-and-seek blindfolded and finding your friend by their giggle.

### beat detection (music sync)
**Meaning:** Finding beats so gameplay can follow the music, either by analyzing the signal for onsets and tempo or, more reliably for known tracks, by authored markers or a fixed BPM timed against the audio clock.
**Usage:** "Skip runtime beat detection for our own tracks, just store the BPM and first beat offset."
**Related:** tempo, audio calibration, rhythm game
**Plain:** The game works out where the beat falls so things can happen in time with the music.
**Simple:** Tapping your foot along to a song, then clapping exactly when it lands.

### audio calibration (rhythm offset)
**Meaning:** A setting that shifts timing to compensate for delay from speakers, headphones and the display. Players tap along or adjust a slider, and the game applies the offset when judging hits and drawing notes.
**Usage:** "Everyone's hits read late on TVs, run the calibration screen on first launch."
**Related:** audio latency, input lag, beat detection
**Plain:** A quick adjustment so the game's timing matches what you actually see and hear.
**Simple:** Setting a watch that runs a bit behind, so it agrees with the station clock.

### surround sound (5.1, 7.1)
**Meaning:** Playback with several speakers around the listener, such as five or seven plus a low-frequency channel. Engines pan positioned sounds across them and often keep dialogue in the center, with a downmix for stereo.
**Usage:** "Check the 5.1 downmix, the rear ambience is drowning dialogue on stereo."
**Related:** spatialization, downmix, panning
**Plain:** Speakers placed all around you, so sounds can come from behind as well as the front. The .1 is an extra bass speaker.
**Simple:** Sitting in the middle of a circle of singers, you can tell which side each voice is on.

### stereo widening
**Meaning:** Processing that makes audio seem broader than the speaker spacing, by changing differences between the left and right channels. Overdoing it weakens the center and can cause cancellation when played in mono.
**Usage:** "Widen the ambient pad a little, but check it in mono."
**Related:** panning, mono vs stereo files, mixing
**Plain:** An effect that makes sound feel more spread out around you.
**Simple:** A choir shuffling further apart on stage sounds bigger, though the middle can start to feel thin.

### pitch shifting
**Meaning:** Raising or lowering how high a sound is. Games often do it by changing playback speed, which also changes length, for random variation, engine revs or slow motion, while other methods keep duration fixed.
**Usage:** "Randomize the pitch a few percent on each pickup so it doesn't drill into your head."
**Related:** repetition fatigue, sound variation, time stretching
**Plain:** Making a sound higher or deeper.
**Simple:** Play a recording too fast and voices turn squeaky, too slow and they boom.

### MIDI
**Meaning:** A standard for note events such as pitch, timing and velocity, not recorded sound. Game composers use it to write with virtual instruments, and some games use it for rhythm charts or music generated at runtime.
**Usage:** "Export the MIDI too, we can spawn notes in the rhythm level from it."
**Related:** composer, virtual instrument, beat detection
**Plain:** A file of instructions saying which notes to play and when, without containing any actual sound. MIDI means Musical Instrument Digital Interface.
**Simple:** Sheet music rather than a recording: it sounds different depending on who plays it.

### tempo (BPM)
**Meaning:** The speed of music in beats per minute. In games it sets the grid for beat-synced transitions and rhythm gameplay: at 120 BPM a beat lasts half a second and a four-beat bar two seconds.
**Usage:** "Queue the switch to the next bar, the tempo's 140 so the wait is short."
**Related:** beat detection, adaptive music
**Plain:** How fast the music goes, counted in beats per minute (BPM).
**Simple:** A marching band steps to the drum: faster drum, faster feet.
