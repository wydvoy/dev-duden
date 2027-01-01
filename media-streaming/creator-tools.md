# Creator, Editing and Broadcasting Tools

Live production setups, OBS concepts, chat integrations and video editing terms used by streamers and the developers who build for them.

### OBS Studio (Open Broadcaster Software)
**Meaning:** A free, open-source program for recording and live streaming that composes sources such as cameras, windows and media into scenes, then encodes the result. It is extended through plugins, scripts and a WebSocket remote control interface.
**Usage:** "Reproduce it in a clean OBS Studio profile first, a third-party plugin may be causing the crash."
**Related:** live production software, browser source, scene collection, encoder overload
**Plain:** A free program that mixes your camera, screen and sound into one show and sends it out live or saves it.
**Simple:** It is a home TV studio control desk that happens to be a free download.

### browser source (OBS browser source)
**Meaning:** A source in streaming software that renders a web page, usually with a transparent background, as a layer in the scene. Overlays, alerts and chat widgets are commonly built this way, so they are ordinary HTML, CSS and JavaScript.
**Usage:** "Ship the scoreboard as a browser source so streamers only have to paste a URL."
**Related:** OBS Studio, stream overlay, stream alerts
**Plain:** A web page shown as one layer of a live video. It lets people add live graphics without installing anything extra.
**Simple:** Like taping a see-through sheet with a live scoreboard over your TV picture.

### scene collection and profile (OBS)
**Meaning:** Two separate groups of saved OBS settings. A scene collection stores scenes and their sources, while a profile stores output, video and streaming settings. Switching one does not switch the other.
**Usage:** "Import the scene collection, but keep your own profile or you'll inherit my bitrate."
**Related:** OBS Studio, browser source, bitrate
**Plain:** One saved set holds what viewers see, and the other holds how it is sent or recorded. You can swap each one separately.
**Simple:** The stage decorations are packed in one box and the lighting and sound settings in another.

### virtual camera
**Meaning:** A software device that appears to the operating system as a webcam but outputs video produced by a program. It lets a composed scene or processed image be used in any video call app.
**Usage:** "Select the virtual camera in the meeting app and your whole OBS scene shows up as the webcam."
**Related:** OBS Studio, getUserMedia, virtual audio device
**Plain:** A pretend webcam. Other apps think it is a real camera, but the picture comes from a program.
**Simple:** A puppet sitting in your chair during the call, showing whatever you tell it to.

### virtual audio device (virtual audio cable, audio loopback device)
**Meaning:** A software audio device whose output is made available as an input, so one application's sound can be routed into another without physical cabling. Careless routing can create echo or feedback loops.
**Usage:** "Route the music player through a virtual audio device so it gets its own fader."
**Related:** virtual camera, mix-minus, audio interface
**Plain:** A pretend sound cable inside the computer. It carries sound from one program to another.
**Simple:** Like a pipe under the floor carrying music from one room straight into the next.

### replay buffer (instant replay recording)
**Meaning:** A recording mode that continuously keeps only the last configured number of seconds of encoded video and writes them to disk on demand. It captures unexpected moments without recording the whole session.
**Usage:** "Bind a hotkey to save the replay buffer so we catch the last 60 seconds after a good play."
**Related:** live clipping, OBS Studio, ring buffer
**Plain:** The program always remembers the last short stretch of video. Press a key and it saves that stretch.
**Simple:** A dashcam that only keeps the latest minute until you press the save button.

### hybrid MP4 and hybrid MOV (OBS recording formats)
**Meaning:** Recording formats in OBS that write the file in fragments, then finalise it as a regular MP4 or MOV when recording stops. An interrupted recording can usually be recovered, while a completed file stays widely compatible.
**Usage:** "Switch recordings to hybrid MP4 so a power cut doesn't cost us the whole session."
**Related:** fragmented MP4, MP4, MKV, OBS Studio
**Plain:** Video files saved in small safe pieces while recording. If the computer crashes, most of the video survives.
**Simple:** Writing a diary page by page and binding it at the end: spill coffee midway and earlier pages survive.

### obs-websocket (OBS remote control API)
**Meaning:** The WebSocket interface built into OBS Studio since version 28 that lets external programs switch scenes, change sources, control outputs and subscribe to events. Protect it with a password, because a connected client can control the broadcast.
**Usage:** "The bot talks to obs-websocket to switch to the break scene when the timer starts."
**Related:** OBS Studio, control surface, WebSocket
**Plain:** A way for other programs to press the buttons in the streaming software for you.
**Simple:** A remote control for your studio desk that other apps can hold.

### game capture vs window capture vs display capture
**Meaning:** Three ways to capture a screen in streaming software. Game capture hooks the game's rendered frames, window capture records one application window, and display capture records the whole monitor, including notifications. A black picture often means the wrong method or GPU is in use.
**Usage:** "Use game capture instead of display capture so chat popups never leak onto the stream."
**Related:** OBS Studio, capture card, screen capture protection
**Plain:** You can film just the game, just one window, or everything on the screen. Filming everything may also show private messages.
**Simple:** Photographing one painting, one wall, or the entire room with your laundry in it.

### stream overlay
**Meaning:** Graphics layered over live video, such as a camera frame, scoreboard, goal bar or chat box. Dynamic overlays are often web pages fed by platform events over a WebSocket.
**Usage:** "Keep the stream overlay clear of the minimap, viewers need to read it."
**Related:** browser source, lower third, stream alerts
**Plain:** Extra pictures and text placed on top of a live video.
**Simple:** Stickers on a window: you still see the street, plus whatever the stickers say.

### stream alerts (follow and donation alerts)
**Meaning:** Short on-screen animations and sounds triggered when a viewer follows, subscribes, donates or raids. Alert systems queue events so that a burst does not play all animations at once.
**Usage:** "Test the stream alerts with a fake raid, the queue froze when 40 events arrived together."
**Related:** Twitch EventSub, browser source, stream overlay
**Plain:** A little animation or sound that plays when a viewer does something special, such as donating.
**Simple:** The bell above a shop door that rings every time a customer walks in.

### Twitch EventSub
**Meaning:** Twitch's event subscription service, which notifies an application about events such as follows, chat messages, or a stream going live. Events are delivered through webhooks, WebSockets or conduits, so consumers need to handle repeated deliveries and reconnects.
**Usage:** "Subscribe to stream.online in EventSub instead of polling the API every minute."
**Related:** webhook, stream alerts, stream chatbot, idempotency
**Plain:** A service that tells your program when something happens on a Twitch channel, so it need not keep asking.
**Simple:** Asking the baker to phone you when the bread is ready instead of walking over every five minutes.

### stream chatbot (chat bot)
**Meaning:** A program that joins a live stream's chat to run commands, post timed messages and moderate viewers. It needs scoped credentials and must respect the platform's message rate limits.
**Usage:** "The stream chatbot answers !specs, so I don't have to repeat my hardware every ten minutes."
**Related:** Twitch EventSub, rate limiting, OAuth scope
**Plain:** A helper program in the chat that answers common questions and removes bad messages.
**Simple:** A friendly host at a party who answers the same question all night and shows troublemakers out.

### Enhanced Broadcasting (multitrack video, client-side ladder)
**Meaning:** A streaming mode, introduced by Twitch, in which the streamer's own GPU encodes several quality levels and uploads all of them. Viewers get quality options without server transcoding, at the cost of more upload bandwidth and encoder load.
**Usage:** "With Enhanced Broadcasting the streamer sends the 480p rendition too, so mobile viewers stop buffering."
**Related:** encoding ladder, simulcast, Enhanced RTMP, NVENC
**Plain:** The streamer's computer sends the video in several sizes, so the platform does not need to make them.
**Simple:** A restaurant supplier delivering small, medium and large portions so the kitchen never has to cut anything.

### stream delay (broadcast delay)
**Meaning:** An intentional pause between what happens and when viewers see it, added in the encoder or by the platform. Competitive events use it to stop opponents from exploiting the broadcast, but it makes live chat interaction awkward.
**Usage:** "Set a two-minute stream delay for the finals so nobody can feed positions to a team."
**Related:** glass-to-glass latency, stream sniping, live streaming (live video)
**Plain:** The live video is held back on purpose, so nobody can use it to cheat.
**Simple:** Reading out a rival's chess moves only after the game has moved on, so hints arrive too late.

### stream sniping
**Meaning:** Watching an opponent's live broadcast to learn their position or plans and gain an advantage against them in a game. Countermeasures include stream delay, hidden lobby codes and anonymous player names.
**Usage:** "Hide the lobby code in streamer mode, stream sniping ruined the last community night."
**Related:** stream delay, live streaming (live video), game capture vs window capture vs display capture
**Plain:** Cheating by watching another player's live video to see where they are.
**Simple:** Playing cards against someone who is sitting in front of a mirror.

### VOD track (separate archive audio)
**Meaning:** A separate audio track sent alongside a live stream and used for the saved recording instead of the live mix. Streamers use it to leave out music that could get the archive muted; it does not grant any music rights.
**Usage:** "Take the music off the VOD track so the replay isn't muted tomorrow."
**Related:** video on demand (VOD), Content ID matching, multitrack recording
**Plain:** The saved video can have different sound from the live show, for example without the background music.
**Simple:** A wedding video where the band was live in the hall but left off the copy sent to guests.

### control surface (Stream Deck, macro pad)
**Meaning:** A physical panel of programmable keys, dials or faders that triggers software actions such as changing scenes or muting a microphone. Many offer a plugin SDK so developers can show live state on the keys.
**Usage:** "Write a control surface plugin so the key turns red while the mic is live."
**Related:** obs-websocket, tally, production switcher
**Plain:** A small box of buttons that you can program to do things in your software.
**Simple:** A TV remote where you decide what every button does.

### IRL streaming (in real life streaming)
**Meaning:** Live streaming from outdoors or on the move, typically over mobile networks. Setups rely on adaptive bitrate, loss-tolerant transport and a relay that shows a fallback scene when the connection drops.
**Usage:** "For IRL streaming, send SRT to a relay so a tunnel doesn't end the broadcast."
**Related:** bonded cellular, SRT (Secure Reliable Transport), ingest server
**Plain:** Broadcasting live while walking around instead of sitting at a desk. The main challenge is a shaky mobile connection.
**Simple:** A reporter walking through a city whose studio shows a still picture whenever the signal fades.

### PTZ camera (pan-tilt-zoom camera)
**Meaning:** A camera whose direction and zoom are controlled remotely, through protocols such as VISCA, ONVIF or NDI. One operator can run several cameras and recall saved positions called presets.
**Usage:** "Map the PTZ camera presets to keys so one person can cover the whole panel."
**Related:** camera aiming, NDI, control surface
**Plain:** A camera that can turn and zoom by remote control.
**Simple:** An owl on a pole that turns its head wherever you point.

### two-PC streaming setup (dual PC streaming)
**Meaning:** A setup in which one computer runs the game and a second captures, encodes and broadcasts it, usually through a capture card or network video. It removes encoding load from the game machine but complicates audio routing.
**Usage:** "With hardware encoders this good, a two-PC streaming setup is rarely worth the extra audio headaches."
**Related:** capture card, NVENC, NDI, encoder overload
**Plain:** One computer plays the game while another handles the broadcast.
**Simple:** One person cooks while another films, so neither slows the other down.

### Content ID matching (automated copyright claims)
**Meaning:** Automated comparison of uploaded video and audio against reference files supplied by rights holders, best known from YouTube's Content ID. A match can block, monetise or track the upload, and it is separate from a legal takedown notice.
**Usage:** "The trailer got a Content ID claim because the licensed track is also in the label's reference library."
**Related:** video fingerprinting, DMCA takedown, VOD track
**Plain:** A system that checks uploads for copied music or video. The owner can then block it or earn money from it.
**Simple:** A librarian who recognises a borrowed paragraph from any book within seconds.

### DMCA takedown (notice and takedown, copyright strike)
**Meaning:** A formal notice under US copyright law asking an online service to remove allegedly infringing material. Hosts act on valid notices to keep their liability protection, and the uploader can answer with a counter-notice.
**Usage:** "We need an intake form and an audit trail for DMCA takedown requests before user uploads go live."
**Related:** Content ID matching, user-generated content requirements
**Plain:** A legal request telling a website to remove something that may have been copied without permission.
**Simple:** A shop owner asking a market to clear a stall selling copies, with the stallholder allowed to object.

### vertical video (9:16, short-form video)
**Meaning:** Video framed taller than wide, usually 9:16, for full-screen viewing on phones. Converting landscape footage requires reframing, and interface buttons cover parts of the image, so safe areas matter.
**Usage:** "Render a vertical video crop with the captions above the button area."
**Related:** aspect ratio, safe area, live clipping
**Plain:** Video made to fill a phone held upright.
**Simple:** A portrait painting instead of a landscape one: tall people fit, wide beaches do not.

### NLE (non-linear editor, video editing software)
**Meaning:** Video editing software in which clips can be placed, trimmed and rearranged in any order on a timeline without altering the source files. Examples include DaVinci Resolve, Premiere Pro and Final Cut Pro.
**Usage:** "Deliver constant frame rate files, the NLE drifts out of sync on variable frame rate recordings."
**Related:** proxy editing, EDL, variable frame rate
**Plain:** A program for cutting and arranging video in any order while the original recordings stay untouched.
**Simple:** Arranging photos in an album with removable corners instead of cutting up the negatives.

### proxy editing (proxy workflow)
**Meaning:** Editing with small, easy-to-decode copies of the footage, then relinking to the full-quality originals for grading and export. It keeps playback smooth on modest hardware, but relinking needs matching names and timecode.
**Usage:** "Generate half-resolution proxies overnight, nobody can scrub the 8K files on a laptop."
**Related:** NLE, mezzanine codec, intra-only codec, timecode
**Plain:** You edit light copies of the video, and the program swaps in the full-quality files at the end.
**Simple:** Planning furniture with cardboard cut-outs before carrying in the heavy sofa.

### J-cut and L-cut (split edit)
**Meaning:** Edits in which sound and picture change at different times. In a J-cut the next clip's audio starts before its picture; in an L-cut the previous clip's audio continues under the new picture.
**Usage:** "Use a J-cut there so we hear the engine before we see the car."
**Related:** NLE, B-roll, switcher transition
**Plain:** The sound changes a little before or after the picture, which makes the switch feel smoother.
**Simple:** Hearing the sea before you come over the hill and see it.

### B-roll (cutaway footage)
**Meaning:** Supplementary footage shown while the main audio or story continues, such as close-ups, locations or screen recordings. It illustrates the point and hides cuts in the primary footage, called A-roll.
**Usage:** "Cover the edit in the interview with B-roll of the build screen."
**Related:** J-cut and L-cut, NLE
**Plain:** Extra shots shown while someone keeps talking. They make the video richer and hide where it was cut.
**Simple:** While grandma tells the recipe, you watch her hands kneading the dough.

### EDL (edit decision list, AAF, FCPXML, timeline interchange)
**Meaning:** Files that describe an edit, meaning which clip ranges appear where, so a project can move between editing, colour and audio tools. An EDL is a simple list of cuts, while AAF and FCPXML carry more, although effects often do not survive.
**Usage:** "Export an AAF for the sound mixer and check that the clip handles are included."
**Related:** NLE, timecode, OpenTimelineIO
**Plain:** Files that tell another editing program how a video was cut together.
**Simple:** Handing over a recipe with the steps in order rather than the finished cake.

### OpenTimelineIO (OTIO)
**Meaning:** An open-source API and file format for editorial timelines, holding clips, timing, tracks, transitions and markers but not the media itself. Pipeline tools use it, with adapters, to exchange cuts between applications.
**Usage:** "Generate the rough cut as OpenTimelineIO so the editor can open it instead of a flattened MP4."
**Related:** EDL, NLE, media asset management
**Plain:** An open way to store the plan of an edited video so that different programs can read it.
**Simple:** Sheet music any orchestra can play, with no recording included.

### video editing
**Meaning:** Selecting, cutting and arranging footage and sound into a finished video, with titles, color and effects. Editors usually work non-destructively, so the original files stay untouched until export.
**Usage:** "The stream was three hours, editing it down to ten minutes is the real work."
**Related:** editing timeline, rough cut and final cut, color correction, render queue
**Plain:** Taking raw recordings, cutting out the dull parts and putting the good ones together into one video.
**Simple:** Like making a photo album from a holiday's thousand snapshots: choose, order and add captions.

### editing timeline
**Meaning:** The editor's main workspace, where clips, audio, titles and effects sit on stacked tracks along a time axis. Upper video tracks generally cover lower ones.
**Usage:** "Put the logo on the top track of the timeline so nothing hides it."
**Related:** video editing, clip, adjustment layer, ripple edit and roll edit
**Plain:** The long strip at the bottom of an editing program where you arrange what happens when.
**Simple:** Like laying out dominoes in order on a long table, with extra rows for music and text.

### clip (video clip)
**Meaning:** A segment of media used as a unit in an editor, pointing to part of a source file. On streaming platforms it also means a short highlight that viewers cut from a broadcast and share.
**Usage:** "Someone clipped that fail on stream and it's already everywhere."
**Related:** editing timeline, trimming, highlight reel, VOD
**Plain:** A short piece of video, either a building block in editing or a shared moment from a live stream.
**Simple:** Like cutting one paragraph out of a long article to show a friend.

### jump cut
**Meaning:** A cut between two parts of the same shot, which makes the subject appear to jump. Online creators use it deliberately to remove pauses and mistakes, or hide it with a zoom or B-roll.
**Usage:** "Punch in ten percent on every other jump cut so it looks intentional."
**Related:** B-roll, video transition, trimming, 180-degree rule
**Plain:** A piece is cut from the middle of one continuous shot, so the person seems to hop slightly.
**Simple:** Blink while someone is moving and they seem to have skipped a step.

### ripple edit and roll edit
**Meaning:** A ripple edit trims a clip and shifts everything after it, changing total length. A roll edit moves the cut point between two clips, lengthening one and shortening the other so the total stays the same.
**Usage:** "Roll the cut a few frames later, don't ripple it or the music goes out of sync."
**Related:** trimming, editing timeline, jump cut, lip sync
**Plain:** Two ways to adjust a cut: one slides everything that follows, the other only moves the border between two pieces.
**Simple:** Removing a book from a shelf and pushing the rest along, versus moving a divider between two stacks.

### trimming (trim in and out points)
**Meaning:** Adjusting where a clip starts and ends by setting in and out points, without altering the source file. With stream copy, cuts can only land cleanly at keyframes.
**Usage:** "Trim the dead air at the start before you upload."
**Related:** clip, ripple edit and roll edit, keyframe, LosslessCut
**Plain:** Cutting off the unwanted beginning and end of a video.
**Simple:** Like snipping the blurry edges off a photo strip while keeping the negatives safe.

### keyframing (animation keyframe)
**Meaning:** Setting values such as position, scale or opacity at chosen times in an editor, which then calculates the in-between frames. These markers are unrelated to a codec's keyframes.
**Usage:** "Add two keyframes on scale for a slow push in."
**Related:** motion graphics, motion tracking, easing, masking
**Plain:** You mark how something should look at certain moments, and the program fills in the movement between them.
**Simple:** Pin a paper star at the left at second one and the right at second three, and it glides across by itself.

### video transition
**Meaning:** The way one shot changes into the next, such as a plain cut, cross dissolve, wipe or fade to black. Cuts are the default, and other styles signal a change of time, place or mood.
**Usage:** "Lose the star wipe, a straight cut works better here."
**Related:** jump cut, stinger transition, crossfade, editing timeline
**Plain:** How one scene turns into the next, for example instantly or by slowly blending.
**Simple:** Turning a page quickly versus letting one slide slowly over the other.

### adjustment layer
**Meaning:** A clip with no picture of its own placed on an upper track, whose effects apply to everything beneath it for its duration. It lets one change cover many clips.
**Usage:** "Put the grade on an adjustment layer instead of copying it to forty clips."
**Related:** editing timeline, color correction, masking, LUT
**Plain:** A see-through layer that changes the look of everything under it.
**Simple:** Tinted glass laid over a row of photos colors them all without painting any.

### masking (video mask)
**Meaning:** Defining a shape or region so an effect, blur or layer applies only inside or outside it. Masks can be feathered for soft edges and keyframed or tracked to follow movement.
**Usage:** "Mask the license plate and track it, then blur only inside the mask."
**Related:** motion tracking, VFX compositing, alpha channel, keyframing
**Plain:** Choosing which part of the picture an effect touches and leaving the rest alone.
**Simple:** Painter's tape around a window frame so the paint only goes where you want.

### motion tracking (video tracking)
**Meaning:** Analyzing footage to follow a point, surface or object across frames and applying that movement to text, masks or blur. It struggles when the target is hidden, blurred or changes shape.
**Usage:** "Track their head and attach the blur so you don't keyframe every frame."
**Related:** masking, keyframing, VFX compositing, face tracking
**Plain:** The software follows a moving thing so that a label or blur moves along with it.
**Simple:** A spotlight operator keeping the beam on a dancer wherever they go.

### motion graphics
**Meaning:** Animated text, shapes, icons and charts made for intros, lower thirds and explainer videos, often built as reusable templates with editable fields.
**Usage:** "Make the lower third a motion graphics template so anyone can change the name."
**Related:** keyframing, Adobe After Effects, lower third, stinger transition
**Plain:** Moving titles and drawings that appear in videos to introduce or explain something.
**Simple:** A poster that comes alive: the words slide in and the arrows grow.

### VFX compositing (visual effects compositing)
**Meaning:** Layering footage, computer-generated elements and mattes into one believable shot, matching color, light, grain and motion. It covers work such as screen replacement, green screen and object removal.
**Usage:** "The phone screen gets composited in later, so put tracking markers on it."
**Related:** chroma key, masking, motion tracking, alpha channel
**Plain:** Combining separate pictures so they look as if they were filmed together. VFX means visual effects.
**Simple:** A collage so carefully lit and cut that you can't find the edges.

### render queue
**Meaning:** A list of export jobs, each with its range, format and destination, that an editing or compositing application processes in order, often unattended.
**Usage:** "Add the vertical and horizontal versions to the render queue and let it run overnight."
**Related:** render cache, HandBrake, export preset, video editing
**Plain:** A waiting line of videos to be produced, handled one after another.
**Simple:** Several loads of laundry lined up, each with its own wash setting.

### render cache (preview render)
**Meaning:** Pre-rendered frames of heavy timeline sections stored on disk so playback runs smoothly. The cache is rebuilt when those clips or effects change and can grow very large.
**Usage:** "Playback stutters on the graded part, render the cache and delete old caches if the disk fills."
**Related:** proxy editing, render queue, editing timeline, scratch disk
**Plain:** The program prepares difficult parts in advance so they play without stuttering while you edit.
**Simple:** Cooking the slow dish ahead of time so serving it later takes a moment.

### offline media (media offline)
**Meaning:** The state where an editing project can't find a clip's source file because it was moved, renamed, deleted or its drive is disconnected. Relinking points the project to the file again.
**Usage:** "Half the timeline says media offline, plug the footage drive back in."
**Related:** relinking, proxy editing, conforming, project file
**Plain:** The editing program knows it needs a video file but can't find it.
**Simple:** A library card that points to a shelf where the book no longer is.

### conforming (online edit)
**Meaning:** Rebuilding an edit with the full-quality source media, replacing proxies or offline files, then checking cuts, effects and timing before finishing and export. It often uses an EDL or XML from the editor.
**Usage:** "Conform to the camera originals before the colorist touches anything."
**Related:** proxy editing, offline media, EDL, rough cut and final cut
**Plain:** After editing with small stand-in files, the program switches back to the high-quality originals.
**Simple:** Planning a garden with paper cut-outs, then placing the real plants exactly where the cut-outs lay.

### rough cut and final cut
**Meaning:** A rough cut is the first full assembly showing structure and order, without polish. The final cut is the approved edit, with timing locked so sound, color and graphics can be finished.
**Usage:** "Send the rough cut today, notes on color can wait until picture lock."
**Related:** picture lock, video editing, conforming, color correction
**Plain:** The first version shows the story in order. The last one is the version everyone agrees to release.
**Simple:** A pencil draft of a comic versus the inked pages that go to print.

### video resolution mismatch (project settings)
**Meaning:** Source clips differ from the sequence or project in resolution, aspect ratio or frame rate, leading to black bars, cropping, soft scaling or judder. Set the project to the delivery format and choose how clips are scaled.
**Usage:** "Your sequence is 1080p30 but the footage is 4K60, that explains the odd motion."
**Related:** scaling, frame rate conversion, letterboxing, editing timeline
**Plain:** The video pieces and the project don't agree on picture size or speed, so things look cropped, bordered or jerky.
**Simple:** Putting different sized photos into one frame size: some get borders, others get their edges cut off.

### Adobe Premiere Pro
**Meaning:** Adobe's professional non-linear video editor, used for film, television and online content. It works closely with After Effects and Audition and is sold by subscription.
**Usage:** "Send me the Premiere project with the media collected, not just the project file."
**Related:** Adobe After Effects, DaVinci Resolve, Final Cut Pro, editing timeline
**Plain:** A well known paid program for cutting and finishing videos.
**Simple:** A fully equipped workshop for video that you rent by the month.

### DaVinci Resolve
**Meaning:** A Blackmagic Design application combining editing, color grading, visual effects through Fusion and audio through Fairlight. It is known for its node-based grading and has a capable free version.
**Usage:** "Edit in whatever you like, but we're grading it in Resolve."
**Related:** color correction, Adobe Premiere Pro, node-based grading, LUT
**Plain:** A video editing program famous for adjusting color, available free with a paid version that adds more.
**Simple:** One building with an edit room, a paint studio and a sound booth next to each other.

### Final Cut Pro
**Meaning:** Apple's video editor for Mac, also offered on iPad, built around the magnetic timeline, where clips close gaps and stay attached to each other. It uses Apple hardware acceleration well.
**Usage:** "In Final Cut the music is connected to that clip, so it moves along when you shift it."
**Related:** Adobe Premiere Pro, DaVinci Resolve, ProRes, editing timeline
**Plain:** Apple's professional program for editing video.
**Simple:** Clips behave like magnets: remove one and the neighbors snap together.

### CapCut
**Meaning:** A video editor from ByteDance for phones, desktop and web, popular for short vertical videos, with templates, automatic captions and effects. Check its terms before using it for client material.
**Usage:** "Throw it in CapCut, auto-caption it and post the vertical version."
**Related:** vertical video, automatic captions, clip, video transition
**Plain:** An easy editing app used a lot for short videos on social media.
**Simple:** A craft kit with ready-made stickers and frames: quick results without learning a studio.

### Kdenlive and Shotcut
**Meaning:** Two free, open-source video editors built on the MLT media framework, available on several operating systems including Linux. Both offer multitrack timelines and FFmpeg-based format support.
**Usage:** "On the Linux box we cut the tutorials in Kdenlive."
**Related:** MLT framework, FFmpeg, DaVinci Resolve, editing timeline
**Plain:** Free programs for editing video that anyone can use and inspect.
**Simple:** Two community-built workbenches with the same kind of motor underneath and different layouts on top.

### Adobe After Effects
**Meaning:** Adobe's application for motion graphics, compositing and visual effects, built on layers and keyframes. It is used for shots and titles more than for cutting long programs.
**Usage:** "Animate the intro in After Effects and render it with transparency."
**Related:** motion graphics, VFX compositing, Adobe Premiere Pro, alpha channel
**Plain:** A program for creating animated titles and special effects for videos.
**Simple:** The special effects bench: you build a few dazzling seconds there, then drop them into the film.

### Audacity
**Meaning:** A free, open-source multitrack audio recorder and editor for major desktop systems. Podcasters use it to record, cut, reduce noise and export, and version 4 added non-destructive editing, while older versions often change the audio directly.
**Usage:** "Record a backup in Audacity in case the call software drops."
**Related:** DAW, noise reduction, audio normalization, WAV
**Plain:** A free program for recording and cleaning up sound, often the first one people try.
**Simple:** A basic kitchen knife for audio: free, handy and enough for most everyday cutting.

### HandBrake
**Meaning:** A free, open-source video transcoder with device presets and a queue, producing common containers such as MP4 and MKV with codecs like H.264, HEVC and AV1. It re-encodes, so it is not a lossless cutter.
**Usage:** "The export is huge, run it through HandBrake with the web preset."
**Related:** transcoding, CRF, LosslessCut, render queue
**Plain:** A free app that converts videos into smaller or more widely playable files.
**Simple:** Like retyping a long letter in shorter words so it fits on one page: handier to send, but not identical to the original.

### LosslessCut
**Meaning:** A free tool built on FFmpeg that cuts and joins video and audio by copying streams without re-encoding. It is very fast and keeps quality, but cuts are most reliable at keyframes.
**Usage:** "Use LosslessCut to pull the highlights out of the six-hour recording."
**Related:** stream copy, trimming, keyframe, FFmpeg
**Plain:** An app that trims videos in seconds without lowering their quality.
**Simple:** Cutting a loaf at the existing slices: quick and clean, but only where the slices are.

### Streamlabs
**Meaning:** A live streaming product suite that includes a desktop app based on OBS, plus web overlays, alerts and tipping tools that can also be added to other software as browser sources.
**Usage:** "I stay on plain OBS and just add the Streamlabs alert box as a browser source."
**Related:** OBS source, browser source, stream alerts, OBS scene
**Plain:** A set of tools for live streamers, with a streaming program and on-screen pop-ups for donations or new followers.
**Simple:** A starter kit for a market stall: the table, the signs and a bell that rings for each tip.

### vMix and Wirecast
**Meaning:** Commercial live production programs that switch between cameras, media and remote guests, add graphics and record or stream the result. vMix runs on Windows, Wirecast on Windows and macOS.
**Usage:** "The event runs in vMix because we need replay and six inputs."
**Related:** vision mixer, OBS scene, NDI, program and preview bus
**Plain:** Paid programs that turn a computer into a small TV control room.
**Simple:** A director's desk in one box: pick the camera, add the name tag, send it out.

### StreamYard and Restream Studio (browser studio)
**Meaning:** Web-based live studios where a host and invited guests join from a browser, with layouts, banners and comments composited on the provider's servers and sent to one or more platforms.
**Usage:** "Send the guest a browser studio link, they don't need to install anything."
**Related:** restreaming, cloud production, WebRTC, vMix and Wirecast
**Plain:** Websites that let you host a live show with guests without installing video software.
**Simple:** A rented online stage: guests walk on through a link, and you arrange who stands where.

### OBS source
**Meaning:** In OBS Studio, a single element placed in a scene, such as a camera, display or game capture, image, text, browser page or audio input. Sources can be layered, moved, filtered and reused across scenes.
**Usage:** "The webcam is black, remove the source and add it again with the right device."
**Related:** OBS scene, OBS filter, browser source, game capture
**Plain:** Each thing you put on your stream in OBS, the free streaming program, is a source, like your camera or a picture.
**Simple:** One cut-out in a collage: the photo, the caption and the sticker are separate pieces you can move.

### OBS filter
**Meaning:** A processing step attached to a source or scene in OBS, such as noise suppression, gain, compressor, crop or chroma key. Filters run in list order, so rearranging them changes the result.
**Usage:** "Add a noise suppression filter to the mic before the compressor."
**Related:** OBS source, chroma key, noise gate, compressor threshold and ratio
**Plain:** A filter changes how one thing on your stream looks or sounds, for example removing a green background.
**Simple:** Glasses for a single source: put them on the camera and only the camera picture changes.

### OBS scene
**Meaning:** A saved arrangement of sources with their positions and settings that you switch to during a stream, such as starting soon, gameplay or break.
**Usage:** "Bind a hotkey to the break scene so you can step away instantly."
**Related:** OBS source, studio mode, stinger transition, scene collection
**Plain:** A ready-made screen layout in the streaming program that you can jump to with one click.
**Simple:** Stage sets in a theater: the lights go down and the kitchen becomes a garden.

### OBS canvas and output resolution
**Meaning:** The base canvas is the resolution you arrange scenes on, and the output resolution is what gets encoded. Downscaling lowers encoder load and bitrate needs, and mismatched aspect ratios cause black bars.
**Usage:** "Keep the canvas at 1440p and scale the output to 1080p for the stream."
**Related:** OBS scene, stream bitrate setting, scaling, rendering lag
**Plain:** One setting is the size of the workspace you design on, the other is the size viewers receive.
**Simple:** You paint on a large poster and send people a smaller print of it.

### studio mode (OBS)
**Meaning:** An OBS view with preview and program side by side, letting you prepare or edit the next scene and then transition it to air. Without it, changes to the active scene show immediately.
**Usage:** "Turn on studio mode so viewers don't watch you drag the overlay around."
**Related:** OBS scene, program and preview bus, video transition, multiview
**Plain:** You get a private view of the next screen, fix it, and only then show it to your audience.
**Simple:** A dressing room beside the stage: change there, then walk out when ready.

### audio mixer (OBS mixer)
**Meaning:** The OBS dock listing each active audio source with a level meter, volume slider and mute button. Its advanced properties set monitoring, sync offset and which recording tracks each source goes to.
**Usage:** "Watch the mixer, if the mic stays in the red, turn it down."
**Related:** desktop audio, OBS filter, fader, monitoring
**Plain:** A panel where you see how loud each sound is and turn it up, down or off.
**Simple:** A row of volume sliders with bouncing lights, one for your voice, one for the game, one for music.

### desktop audio
**Meaning:** The capture of whatever the computer plays through an output device, including game sound, music and notification pings, mixed into a stream or recording. Per-application capture can separate sources.
**Usage:** "Your call is on desktop audio, so chat heard the whole conversation."
**Related:** audio mixer, WASAPI, push-to-talk and push-to-mute, virtual audio device
**Plain:** All the sounds your computer plays, passed on to your viewers.
**Simple:** Like holding a microphone up to your speakers: everything they play goes out, private pings included.

### push-to-talk and push-to-mute
**Meaning:** Hotkey modes where the microphone is live only while the key is held, or silenced only while it is held. They keep keyboard noise, coughs or side conversations off the stream or call.
**Usage:** "Bind push-to-mute to a side mouse button for when you sneeze."
**Related:** audio mixer, noise gate, hotkey, cough button
**Plain:** Hold a key to speak, or hold a key to go silent.
**Simple:** A walkie-talkie button, or the hand you put over the phone to shout to someone in the house.

### stream bitrate setting
**Meaning:** The amount of data per second the encoder sends for video and audio. It must fit within both the platform's limits and your real upload speed with spare margin, or frames get dropped.
**Usage:** "Upload is only 8 megabit, so set the stream bitrate to around 5000 kbps."
**Related:** constant bitrate, network dropped frames, upload bandwidth, OBS canvas and output resolution
**Plain:** How much data your stream sends every second. More looks better, as long as your internet can carry it.
**Simple:** A water pipe to your viewers: pushing more than it holds makes it back up.

### streaming encoder choice (x264 vs NVENC)
**Meaning:** Choosing between software encoding on the CPU, such as x264, and a dedicated encoder block on the graphics card, such as NVENC. Hardware encoding leaves more CPU for the game, x264 offers more presets to trade CPU for quality.
**Usage:** "Switch to NVENC, x264 is stealing frames from the game."
**Related:** hardware encoder, preset, encoding speed, encoder efficiency
**Plain:** You decide which part of the computer turns your video into stream data: the main processor or a special part of the graphics card.
**Simple:** Wash dishes by hand while also cooking, or let the built-in dishwasher do it.

### OBS log file (log analyzer)
**Meaning:** The text log OBS writes for each session, recording system details, settings, errors and lagged or dropped frame statistics. Uploading it to the OBS log analyzer highlights common problems.
**Usage:** "Reproduce the stutter, stop the stream and post the log file link."
**Related:** rendering lag, network dropped frames, encoding speed, audio buffer size
**Plain:** A diary the streaming program keeps, which helpers read to find out what went wrong.
**Simple:** A flight recorder for your stream: afterward it shows what happened and when.

### rendering lag (render lag)
**Meaning:** Frames OBS misses because the GPU cannot composite the scene in time, usually because a game is using it fully. Capping the game's frame rate or lowering graphics settings typically helps.
**Usage:** "The stats show 12 percent render lag, cap the game at 60 fps."
**Related:** network dropped frames, OBS log file, encoding speed, frame rate
**Plain:** The graphics card is too busy to put your stream picture together, so viewers see stutter.
**Simple:** A painter asked to do two walls at once can't finish the stream's wall on time.

### network dropped frames
**Meaning:** Frames the streaming software discards because the connection to the ingest server cannot take data as fast as the encoder produces it. Lower the bitrate, try another ingest server or fix the network, such as weak Wi-Fi.
**Usage:** "Dropped frames are all network, plug in a cable before touching encoder settings."
**Related:** stream bitrate setting, ingest, upload bandwidth, rendering lag
**Plain:** Some pictures are thrown away because your internet upload can't keep up, and viewers see freezes.
**Simple:** A conveyor belt that jams: new parcels keep arriving, so some get pulled off and never shipped.

### bandwidth test mode
**Meaning:** A way of sending a real stream to a platform's ingest server without going live, so viewers see nothing. The creator uses it to check whether the chosen bitrate holds up without dropped frames. Some platforms support it through an extra flag on the stream key.
**Usage:** "Turn on bandwidth test mode and push 6000 kbps for ten minutes before tonight's show."
**Related:** upload speed (upstream bandwidth), speed test for streaming, going live (start streaming), encoder overload (encoder falling behind real time)
**Plain:** A practice broadcast that nobody can watch. It shows whether your internet connection can keep up before a real audience arrives.
**Simple:** Like a band's sound check in an empty hall: everything plays at full volume, but the doors are still closed.

### OBS plugin
**Meaning:** An add-on installed into OBS Studio that adds new sources, filters, transitions, outputs or docks, such as sending one program to several platforms at once. Plugins run as native code inside OBS, so a broken or outdated one can crash it.
**Usage:** "OBS started crashing after the update, disable that old OBS plugin and try again."
**Related:** Lua and Python scripts in OBS, background removal (virtual background), encoder
**Plain:** An extra piece you install into OBS, the free program many people use to stream, to give it features it did not ship with.
**Simple:** Like clipping a new lens onto a camera: the camera stays the same but can suddenly do something it couldn't before.

### Lua and Python scripts in OBS
**Meaning:** Small programs loaded through the Scripts window of OBS Studio that react to events and change scenes, sources or text, such as a countdown timer or automatic scene switching. Lua works out of the box, while Python needs a compatible Python installation.
**Usage:** "A short Lua script updates the countdown text and jumps to the main scene when it hits zero."
**Related:** OBS plugin, workflow (media workflow), preset (export preset)
**Plain:** Short instructions you add to the streaming program so it does routine jobs by itself, like running a timer on screen.
**Simple:** A timer switch on a lamp: you set it once and the light comes on without anyone touching it.

### background removal (virtual background)
**Meaning:** Separating the person in a camera picture from the room behind them without a green screen, usually with a machine learning model that builds a mask for every frame. The background is then hidden, blurred or replaced. Hair, fast hands and poor light are where it typically fails.
**Usage:** "The background removal keeps eating the headset, add more front light or switch to the green screen."
**Related:** facecam, VTuber (virtual avatar streaming), premultiplied alpha, OBS plugin
**Plain:** Software cuts you out of your camera picture and hides the room, so viewers see only you or a different backdrop.
**Simple:** Like cutting your figure out of a photo with scissors and gluing it onto a postcard, done again many times a second.

### VTuber (virtual avatar streaming)
**Meaning:** A creator who appears on stream or video as an animated 2D or 3D character instead of on camera. Software tracks face, eyes and sometimes body through a camera or sensors and moves the avatar live, which is then captured by the streaming program as a source.
**Usage:** "The VTuber setup drops tracking when the room is dark, so the avatar's eyes keep freezing."
**Related:** facecam, background removal (virtual background), OBS plugin
**Plain:** A streamer who shows up as a cartoon character that copies their face and movements, so the audience never sees the real person.
**Simple:** A hand puppet that talks when you talk, except your face is the hand and the puppet lives on screen.

### facecam
**Meaning:** The small camera picture of the creator laid over gameplay or a screen share, usually in a corner. In the streaming program it is its own source with crop, position and filters, placed so it doesn't cover health bars, menus or chat overlays.
**Usage:** "Move the facecam to the top left, right now it hides the minimap."
**Related:** background removal (virtual background), source (input source), VTuber (virtual avatar streaming)
**Plain:** The little window in the corner of a stream where you see the person's face while they play or explain something.
**Simple:** Like the small box with a sign language interpreter on the news: the main picture stays, and a person is added in one corner.

### streaming platform (Twitch, YouTube Live, Kick)
**Meaning:** A service that takes in a creator's live feed, transcodes it into several qualities, delivers it to the audience and adds chat, discovery and payments around it. Each platform sets its own ingest settings, content rules and revenue terms.
**Usage:** "Check the streaming platform's bitrate limit before you raise it, anything above may get rejected."
**Related:** going live (start streaming), live chat, transcoding options (quality options), bitrate recommendation (platform bitrate limits)
**Plain:** A website or app where people broadcast live video and others watch and chat. It handles the technical work of getting the picture to everyone.
**Simple:** A shopping mall for live shows: you bring your act, and the building supplies the stage, the entrance, the crowd flow and the cash desk.

### Twitch Affiliate and Partner
**Meaning:** Twitch's two creator status levels. Affiliate is the entry level with modest streaming and audience requirements, and Partner is a higher, reviewed level with extra perks. Tools such as subscriptions and Bits no longer depend on them, but a channel needs one of the two to be paid out.
**Usage:** "We hit Twitch Affiliate last week, so the money from subs can finally be paid out."
**Related:** donation and tips (Super Chat, Bits), channel points, emote, creator monetization (YouTube Partner Program)
**Plain:** Two badges of standing on the streaming site Twitch. A channel needs one of them before Twitch pays out the money it has earned.
**Simple:** Like a market where anyone may sell, but the till is only paid out to registered sellers, and long-standing ones get a better stall.

### raid and host
**Meaning:** Ways of sending your audience to another channel. A raid moves your viewers into the other channel's page and announces their arrival in its chat, usually as your stream ends. Hosting showed another channel's stream inside your own page, a feature Twitch has since removed.
**Usage:** "Before you hit stop, raid someone from the same category so the chat has somewhere to go."
**Related:** live chat, viewer, follower-only mode, channel points
**Plain:** When a streamer finishes, they can take the whole audience along to visit another streamer's live show.
**Simple:** A street musician ends the set and walks the crowd around the corner to a friend who is just starting to play.

### channel points
**Meaning:** A free, channel-specific reward currency that viewers collect by watching and taking part, then spend on rewards the creator defines, such as highlighting a message or triggering a sound. Redemptions can be read through the platform's API to drive effects on stream.
**Usage:** "Hook the channel points reward to the scene switcher so chat can flip the camera upside down."
**Related:** Twitch API (Helix), live chat, Twitch Affiliate and Partner
**Plain:** Play money you earn just by watching a channel. You spend it on small things that happen in the show.
**Simple:** Like stamps on a café card: you collect them by showing up and swap them for a treat the owner chose.

### emote
**Meaning:** A small custom picture that viewers insert into live chat by typing its code, often reserved for subscribers of a channel. Creators upload them in set sizes, the platform reviews them, and over time they become part of the community's shared language.
**Usage:** "The new emote is unreadable at the small chat size, simplify the outline."
**Related:** live chat, Twitch Affiliate and Partner, chat moderation (AutoMod, moderators)
**Plain:** A tiny picture made for one channel that people drop into the chat to react, a bit like a private emoji.
**Simple:** An inside joke turned into a sticker: members of the club get it at once, outsiders just see a funny face.

### live chat
**Meaning:** The stream of viewer messages shown beside a live video. It runs over its own connection, separate from the video, so stream delay means viewers react to moments the creator saw seconds earlier. It can be read by bots and shown as an overlay.
**Usage:** "Live chat is answering the question from half a minute ago, switch to the low latency mode."
**Related:** latency (stream latency), chat moderation (AutoMod, moderators), emote, slow mode and follower-only mode
**Plain:** The message window next to a live broadcast where the audience writes comments that the streamer can read and answer.
**Simple:** Like people in the front row calling out to a performer, except they type, and the performer hears them a moment late.

### chat moderation (AutoMod, moderators)
**Meaning:** Keeping stream chat free of spam and abuse through automated filters and trusted people. AutoMod, Twitch's filter, holds suspicious messages until a moderator approves or denies them. Human moderators can delete messages, time users out or ban them.
**Usage:** "Raise the AutoMod level for tonight and ask two moderators to watch the queue."
**Related:** slow mode and follower-only mode, live chat, emote
**Plain:** Software and helpers check what viewers write and remove insults, scams and junk so the chat stays pleasant.
**Simple:** A doorman and a bouncer at a party: one stops obvious troublemakers at the entrance, the other steps in when someone misbehaves inside.

### slow mode and follower-only mode
**Meaning:** Chat restrictions a creator can switch on at any moment. Slow mode makes each viewer wait a set time between messages, and follower-only mode lets only accounts that have followed the channel, often for a minimum period, write at all. Both blunt spam waves.
**Usage:** "We're getting a hate raid, turn on follower-only mode and slow mode right now."
**Related:** chat moderation (AutoMod, moderators), live chat, raid and host
**Plain:** Two switches that calm a chat: one makes people wait between messages, the other lets only followers write.
**Simple:** In a noisy meeting, the chair says one comment per person per minute, and newcomers listen first before they speak.

### donation and tips (Super Chat, Bits)
**Meaning:** Money viewers send to a creator during a stream, through platform features such as YouTube's Super Chat or Twitch's Bits, or through third-party payment pages. Platform features take a share, and payments often trigger an on-screen alert.
**Usage:** "The tip alert didn't fire for that Super Chat, reconnect the overlay."
**Related:** creator monetization (YouTube Partner Program), channel points, Twitch Affiliate and Partner
**Plain:** Viewers can pay a streamer a bit of money while watching, often with a highlighted message so it gets noticed.
**Simple:** Dropping coins into a busker's hat, and the musician stops to thank you by name.

### creator monetization (YouTube Partner Program)
**Meaning:** The ways a channel earns money: shares of ad and subscription revenue, channel memberships, viewer payments, shopping and sponsorships. On YouTube most of these require joining the YouTube Partner Program, which has audience thresholds and content policies that must keep being met.
**Usage:** "The video was demonetized, so creator monetization for it is limited until the review finishes."
**Related:** RPM and CPM (creator revenue), donation and tips (Super Chat, Bits), watch time
**Plain:** How people who make videos get paid, for example from ads or from fans. On YouTube they first have to be accepted into a program.
**Simple:** A food stall owner earns from several places: the meals, tips in the jar, and a drinks brand paying for the umbrella.

### RPM and CPM (creator revenue)
**Meaning:** CPM is what advertisers pay per thousand ad impressions. RPM is what the creator actually earns per thousand video views, counting all revenue in the report and after the platform's share. RPM is usually much lower, since not every view shows an ad.
**Usage:** "The CPM went up in December, but our RPM barely moved because most views are on Shorts."
**Related:** creator monetization (YouTube Partner Program), watch time, audience retention
**Plain:** Two money figures for videos. One is what advertisers pay for a thousand ads, the other is what the creator keeps for a thousand views.
**Simple:** A fruit grower sees the shop price of apples, but what lands in their pocket per crate is a good deal less.

### watch time
**Meaning:** The total time viewers have spent watching a video or channel. Platforms treat it as a sign that content holds interest and use it among other signals in recommendations, and creators track it against monetization thresholds and video length.
**Usage:** "The longer cut gets fewer clicks but far more watch time."
**Related:** audience retention, click-through rate (thumbnail CTR), creator monetization (YouTube Partner Program)
**Plain:** All the minutes people spent watching your videos, added together. Sites tend to show more of what keeps people watching.
**Simple:** A shop counting not just how many walked in, but how long everyone stayed browsing.

### audience retention
**Meaning:** The share of viewers still watching at each moment of a video, shown as a curve in creator analytics. Steep drops point to slow intros or weak sections, and bumps show parts people rewatched. Editors use it to shape the next video.
**Usage:** "Audience retention falls off a cliff during the sponsor read, move it later."
**Related:** watch time, click-through rate (thumbnail CTR), streaming analytics
**Plain:** A chart showing at which points people stop watching a video and which parts they replay.
**Simple:** A teacher noticing exactly when students start looking out of the window, then rewriting that part of the lesson.

### click-through rate (thumbnail CTR)
**Meaning:** The percentage of times a shown thumbnail and title led someone to start the video. It depends heavily on where the video was shown and to whom, so creators compare it across similar traffic sources and read it together with retention.
**Usage:** "CTR doubled after the new thumbnail, but check retention to make sure it isn't just bait."
**Related:** thumbnail, audience retention, video SEO (title, description, tags)
**Plain:** Out of all the people who saw your video's little preview picture, the share who actually clicked on it.
**Simple:** A hundred people walk past a shop window and five step inside: the window did its job for five in a hundred.

### video SEO (title, description, tags)
**Meaning:** Writing titles, descriptions, captions, chapters and tags so search and recommendation systems understand what a video is about and the right viewers find it. On YouTube, title, thumbnail and description matter far more than tags.
**Usage:** "For video SEO, put the error message people search for right in the title."
**Related:** click-through rate (thumbnail CTR), thumbnail, auto-generated captions, metadata (media metadata)
**Plain:** SEO means search engine optimization: describing a video clearly so people searching for that topic can find it.
**Simple:** Labeling a jar "strawberry jam, 2026" instead of "stuff" so whoever looks for jam finds it.

### premiere (video premiere)
**Meaning:** Publishing a finished, pre-recorded video as a scheduled event. It gets a watch page with a countdown ahead of time, everyone watches together with live chat, and afterwards it stays as a normal video.
**Usage:** "Upload it today and set a premiere for Friday evening so we can answer questions in chat."
**Related:** going live (start streaming), live chat, unlisted and private video, upload (video upload)
**Plain:** A ready-made video that is first shown at an announced time, so viewers can watch it together and chat.
**Simple:** A cinema opening night: the film was finished long ago, but everyone sees it for the first time together.

### unlisted and private video
**Meaning:** Two restricted visibility settings. An unlisted video can be watched by anyone who has the link but doesn't appear in search or on the channel page. A private video can be watched only by the owner and accounts specifically invited.
**Usage:** "Send the client an unlisted link, but keep the raw interview private."
**Related:** premiere (video premiere), upload (video upload), token (playback token)
**Plain:** Unlisted means anyone with the web address can watch it. Private means only the people you name can.
**Simple:** Unlisted is a house with no sign that anyone can enter if told the address. Private is a locked door with a guest list.

### YouTube Shorts, Reels and TikTok
**Meaning:** Feeds of short upright videos that viewers swipe through, chosen mainly by a recommendation system instead of by subscriptions. Creators export in a 9:16 shape, keep key content clear of the on-screen buttons and try to hook viewers in the first seconds.
**Usage:** "Cut three vertical clips from the stream for Shorts, Reels and TikTok."
**Related:** aspect ratio cropping (smart crop), audience retention, export settings
**Plain:** Apps and sections showing short phone-shaped videos one after another, picked to match what you seem to like.
**Simple:** A tray of tiny free samples passing by: you taste one, and if it's dull the next is already there.

### end screen and cards
**Meaning:** Clickable elements a YouTube creator adds to a video. End screens appear in the final seconds and point to other videos, playlists or a subscribe button. Cards are small prompts that can appear at chosen moments during playback.
**Usage:** "Leave a calm outro so the end screen doesn't cover the code on screen."
**Related:** audience retention, watch time, thumbnail
**Plain:** Little buttons laid over a YouTube video that suggest what to watch next.
**Simple:** The "next in this series" page at the back of a book, plus the odd footnote along the way.

### auto-generated captions
**Meaning:** Captions a platform creates by running speech recognition on the audio. They save a lot of typing but often get names, technical terms, accents and punctuation wrong, so creators review and correct them or upload their own subtitle file.
**Usage:** "The auto-generated captions turned our library name into nonsense, fix those lines."
**Related:** speech-to-text for captions (ASR), subtitles, subtitle formats (SRT, VTT, ASS)
**Plain:** Subtitles written by a computer that listens to the video. They are handy but make mistakes.
**Simple:** A friend taking notes while you talk fast: most of it is right, but the unusual names come out strange.

### royalty-free music
**Meaning:** Music licensed once, for a fee or sometimes free, that a creator may use without paying for each view or play. The license still sets limits, such as platforms or commercial use, and tracks can still draw Content ID claims that need proof of license.
**Usage:** "It's royalty-free music, but save the license in case a claim shows up."
**Related:** copyright strike vs Content ID claim, fair use (reaction content), creator monetization (YouTube Partner Program)
**Plain:** Music you may use in your videos without paying again every time someone watches. It still comes with rules.
**Simple:** Buying a poster once and hanging it for years, though the receipt may say you can't print copies to sell.

### copyright strike vs Content ID claim
**Meaning:** A Content ID claim is an automatic match on one video that may block it, track it or send its ad money to the rights holder, without penalizing the channel. A copyright strike follows a legal removal request, and repeated strikes can end the channel.
**Usage:** "Relax, it's a Content ID claim, not a copyright strike, we can just swap the song."
**Related:** royalty-free music, fair use (reaction content), creator monetization (YouTube Partner Program)
**Plain:** A claim affects a single video, often only its earnings. A strike is a formal penalty against your whole account.
**Simple:** A claim is a neighbor saying that apple tree branch is theirs. A strike is an official warning, and too many get you evicted.

### fair use (reaction content)
**Meaning:** A doctrine in US law that allows some use of copyrighted material without permission, judged case by case on purpose, nature, amount used and market effect. Commentary that adds something new stands a better chance than replaying a whole video with little remark.
**Usage:** "Pausing once to laugh doesn't make it fair use, add real commentary or use shorter clips."
**Related:** copyright strike vs Content ID claim, royalty-free music, live chat
**Plain:** A legal exception that sometimes lets you show bits of other people's work, for example to discuss it. It is never automatic.
**Simple:** A film critic may show a short scene to explain a point, but may not screen the whole movie and nod along.

### YouTube Data API and Live Streaming API
**Meaning:** Google's web interfaces for managing YouTube from code. The Data API handles videos, uploads, playlists and comments, and the Live Streaming API creates broadcasts and streams and reads live chat. Calls need credentials and count against a daily quota.
**Usage:** "Poll chat less often, the YouTube Live Streaming API calls are eating our quota."
**Related:** Twitch API (Helix), upload (video upload), live chat, webhook (encoding finished callback)
**Plain:** A way for programs to do YouTube chores, such as uploading a video or setting up a live show, without clicking through the website. API means application programming interface.
**Simple:** A drive-through window for software: it orders from a fixed menu, and there's a limit on how much per day.

### Twitch API (Helix)
**Meaning:** Helix is the current version of Twitch's web API, used to read and manage channels, streams, clips, subscriptions and channel point rewards. Requests carry a client ID and an OAuth token with the needed scopes and are rate limited.
**Usage:** "Helix returns 401, the token expired or it's missing the scope for subscriptions."
**Related:** channel points, YouTube Data API and Live Streaming API, webhook (encoding finished callback)
**Plain:** The official doorway through which other programs ask Twitch for channel information or change settings, after proving they are allowed.
**Simple:** A staff desk where you show your badge, then ask for the guest list or request a clip. No badge, no answer.

### transcoding options (quality options)
**Meaning:** The lower-resolution versions a streaming platform makes from a creator's single upload so viewers on weak connections can still watch. Some platforms don't guarantee them for every live channel, in which case everyone must receive the original bitrate.
**Usage:** "We don't always get transcoding options yet, so stay at 4500 kbps or phone viewers will buffer."
**Related:** quality selector (quality menu), bitrate cap (quality cap), Twitch Affiliate and Partner
**Plain:** The choice of picture qualities viewers can pick from. The platform has to make the smaller versions from what the streamer sends.
**Simple:** A bakery that also cuts its big loaf into half loaves: if it skips that, every customer must carry the whole thing.
