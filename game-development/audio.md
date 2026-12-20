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
