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
