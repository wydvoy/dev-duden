# Game accessibility

Making games playable for more people.

### accessibility (game accessibility)
**Meaning:** Removing unnecessary barriers so people with visual, hearing, motor or cognitive disabilities can play, through options such as remapping, subtitles, difficulty settings and contrast. Planning it early is far cheaper than adding it late.
**Usage:** "Accessibility isn't a patch for later, build remapping into the input system now."
**Related:** control remapping, subtitle and caption systems, Game Accessibility Guidelines, difficulty
**Plain:** Designing a game so that more people can play it, including those who see, hear, move or process things differently.
**Simple:** A ramp next to the stairs lets wheelchair users in, and parents with strollers are grateful too.

### high contrast mode
**Meaning:** A display option that replaces detailed art with strong flat colors or outlines for the player, enemies, items and hazards against a muted background, so players with low vision can tell them apart.
**Usage:** "High contrast mode needs an outline on the traps too, they blend into the floor."
**Related:** outline shader, colorblind mode, visual clarity, accessibility
**Plain:** A setting that makes important things in the game stand out in bold colors.
**Simple:** Using a highlighter on the few lines of a long letter that you really must see.

### screen reader support (menu narration)
**Meaning:** Having menus and on-screen text read aloud, through the platform's screen reader or built-in narration. Because many engines draw their own interface, developers must expose labels, focus order and state changes themselves.
**Usage:** "The narrator says button five times, our menu items have no labels."
**Related:** screen reader, text to speech, focus order, UI navigation
**Plain:** The game reads menus out loud so blind players can find their way through them.
**Simple:** A friend reading you the restaurant menu and telling you which dish your finger is on.

### text-to-speech and speech-to-text chat
**Meaning:** Chat features that convert typed messages into spoken audio and voice into written text. They let players who are deaf, hard of hearing, nonverbal or unable to type take part in team communication.
**Usage:** "Turn on speech-to-text so the callouts show up in the chat box."
**Related:** voice chat, text chat, subtitle and caption systems, ping system
**Plain:** The game can read written messages aloud and write down spoken ones, so teammates can talk in whichever way suits them.
**Simple:** An interpreter between two people: one writes notes, the other speaks, and both follow the conversation.

### color not as the only signal (shape coding)
**Meaning:** A design rule that information carried by color, such as team or item rarity, is also shown by shape, symbol, pattern, text or position. It helps colorblind players and anyone in poor viewing conditions.
**Usage:** "Give each rarity its own icon frame, purple and blue look identical to some players."
**Related:** colorblind mode, icon design, UI readability, high contrast mode
**Plain:** Never rely on color alone to tell things apart, add a shape or label too.
**Simple:** Traffic lights also use position: red is on top, so you can read them without telling red from green.

### adaptive controller
**Meaning:** An input device built for customization, with large buttons and ports for external switches, pedals and joysticks. Games work well with it when inputs are remappable and several devices can act together.
**Usage:** "Test with an adaptive controller, our hold-two-buttons combo may be impossible on it."
**Related:** control remapping, switch access, copilot mode, accessibility
**Plain:** A game controller you can rearrange to suit your body, for example with foot pedals or big push pads.
**Simple:** A building set for controls: plug in the buttons you can reach, wherever you can reach them.

### switch access (single switch play)
**Meaning:** Playing with one or a few simple on/off buttons, operated by hand, head, foot or breath. Games support it with automation, scanning menus that highlight choices in turn, and generous timing.
**Usage:** "For single switch play, let the character walk automatically and use the switch to jump."
**Related:** adaptive controller, scanning, auto-run, adjustable timing
**Plain:** A way to play using just a button or two, for people who can't use a normal controller.
**Simple:** A light moves across menu choices one by one, and you press your button when it reaches the one you want.

### adjustable game speed
**Meaning:** An option to slow the whole game or parts of it, giving players more time to see, decide and act. It must scale physics, timers and animations consistently, and online modes usually can't offer it.
**Usage:** "Offer a 70 percent speed setting, it saves us from making a separate easy pattern."
**Related:** time scale, delta time, difficulty, adjustable timing
**Plain:** A setting that makes the game run slower so you have more time to react.
**Simple:** Playing a tricky song at half tempo until your fingers can keep up.

### adjustable timing (QTE auto-complete)
**Meaning:** Options that lengthen, remove or automate timed inputs, including quick time events, which are prompts to press a button within a short window. They help players with slower reactions or limited movement.
**Usage:** "Add a setting to auto-complete QTEs, some players can't get past the bridge scene."
**Related:** quick time event, adjustable game speed, button mashing alternative, reaction time
**Plain:** You can give yourself longer to press a button, or let the game do it for you.
**Simple:** An automatic door that stays open longer for someone who walks slowly.

### auto-aim option (aim assist for accessibility)
**Meaning:** Optional stronger aiming help, such as snapping or locking onto targets, beyond ordinary aim assist. It helps players with limited precision, and in multiplayer it is usually restricted to keep matches fair.
**Usage:** "In story mode let auto-aim snap fully, there's no one it's unfair to."
**Related:** aim assist, lock-on targeting, sensitivity, difficulty
**Plain:** The game helps you point at enemies if aiming precisely is hard for you.
**Simple:** Bumpers in a bowling lane guide the ball, so you still throw it but can't miss entirely.

### button mashing alternative (hold instead of mash)
**Meaning:** A setting that replaces rapid repeated presses with holding a button or a single press. It removes a barrier for players with pain, fatigue or limited dexterity without changing the scene itself.
**Usage:** "Mashing to lift the gate hurts some players, make hold-to-fill an option."
**Related:** quick time event, control remapping, toggle vs hold, adjustable timing
**Plain:** Instead of hammering a button many times, you can just keep it pressed.
**Simple:** A tap that runs while you hold it, not a pump you have to work up and down.

### skip puzzle or encounter option
**Meaning:** Letting players move past a puzzle, fight or sequence they can't complete, often offered after repeated failures or from the pause menu. Story flags and rewards must still be set correctly after skipping.
**Usage:** "If you skip the puzzle, the door flag never gets set and you're softlocked."
**Related:** softlock, difficulty, invincibility option, hint system
**Plain:** A choice to jump over a part you're stuck on so you can keep enjoying the rest.
**Simple:** Turning past a crossword you can't solve to get on with the magazine.

### invincibility option (no-fail mode)
**Meaning:** A setting where the player can't die or fail, so they can explore, learn or follow the story. Developers must handle pits, crush hazards and scripted defeats so it doesn't trap anyone.
**Usage:** "With no-fail on you fall into the pit forever, respawn the player instead."
**Related:** difficulty, assist mode, respawn, skip puzzle or encounter option
**Plain:** A setting where you can't lose, for people who want to see the game without the pressure.
**Simple:** Riding with training wheels: you still steer and pedal, but you won't tip over.

### arachnophobia mode
**Meaning:** An option that replaces or alters spiders, for example with blobs or simpler creatures, for players with a fear of them. Behavior and hitboxes usually stay the same, and sounds should change too.
**Usage:** "Arachnophobia mode swaps the model, but the skittering audio still plays."
**Related:** content warning, accessibility, model swap, hitbox
**Plain:** A setting that turns the spiders into something less scary.
**Simple:** Swapping the rubber spider in a haunted house for a bouncing ball: the surprise stays, the creepy legs are gone.

### navigation assistance (path guidance line)
**Meaning:** Optional help finding the way, such as a line on the ground, a compass marker, a camera nudge or automatic walking to the objective. It usually follows the pathfinding route, not a straight line.
**Usage:** "The guidance line points through the wall, use the navmesh path."
**Related:** pathfinding, navmesh, waypoint, objective reminder
**Plain:** The game can show you where to go so you don't get lost.
**Simple:** Colored floor stripes in a hospital that you follow straight to the right department.

### audio navigation cues (sonar ping)
**Meaning:** Sounds placed or triggered to tell players where things are, such as a ping from the objective or a tone near a ledge. With spatial audio, blind and low-vision players can orient by direction and volume.
**Usage:** "Add a sonar ping that gets louder and faster as you approach the exit."
**Related:** spatial audio, audio cue, screen reader support, navigation assistance
**Plain:** Noises that guide you toward things when you can't see them well.
**Simple:** Calling a lost phone and walking toward the ringing.

### mono audio option
**Meaning:** A setting that mixes all channels together so each ear or speaker gets the same sound. It helps players with hearing loss in one ear, who would otherwise miss sounds panned to that side.
**Usage:** "With mono on, direction is lost, so add a visual hint for footsteps."
**Related:** stereo, panning, visual sound indicator, volume sliders
**Plain:** Both ears hear everything, so nothing important gets lost on one side.
**Simple:** Sharing one earbud works only if the whole song comes through that single bud.

### cognitive accessibility
**Meaning:** Making a game easier to understand and remember: clear goals, consistent controls, reminders, replayable tutorials, less information at once and time to process. It helps players with memory, attention or learning difficulties.
**Usage:** "After a week away nobody remembers the quest, add a recap on load."
**Related:** objective reminder, tutorial, UI readability, accessibility
**Plain:** Helping players who find it hard to keep track of lots of things to still follow and enjoy the game.
**Simple:** A recipe with numbered steps and one action each is far easier than a long paragraph.

### dyslexia-friendly font
**Meaning:** A typeface option meant to make letters easier to tell apart. Evidence for special dyslexia fonts is mixed, so generous spacing, adequate size, short lines and a plain clear font matter at least as much.
**Usage:** "Offer a clearer font option and bump the line spacing in the quest log."
**Related:** text size, line spacing, UI readability, localization
**Plain:** A different lettering style and roomier layout for people who find reading hard.
**Simple:** Large, well spaced signs in a train station are easier to read in a hurry than cramped fancy script.

### large touch targets
**Meaning:** Buttons and other tap areas on touchscreens that are big enough and spaced apart so imprecise fingers hit the intended one. The tappable area can be larger than the visible icon.
**Usage:** "Pad the pause button's hit area, people keep missing it on small phones."
**Related:** touch controls, safe area, UI scaling, virtual joystick
**Plain:** Buttons on a screen that are easy to hit, even with large or shaky fingers.
**Simple:** A wide light switch panel can be hit with an elbow while your hands are full.

### accessibility tags (store accessibility labels)
**Meaning:** Labels on store pages listing which accessibility features a game supports, such as remapping, subtitles or adjustable text. Studios declare them, so each claim should be tested before it is ticked.
**Usage:** "Don't tick the subtitle size tag until the cutscenes respect it too."
**Related:** store page, accessibility, subtitle and caption systems, certification
**Plain:** Badges in a game shop that tell you whether a game has the helpful options you need before you buy it.
**Simple:** Allergy labels on food let you check before buying, and they had better be accurate.

### granular difficulty options (difficulty sliders)
**Meaning:** Separate settings for parts of the challenge, such as damage taken, enemy health, timing windows and puzzle hints. Players can ease what blocks them while keeping the rest demanding.
**Usage:** "One player wants hard combat and easy platforming, so split the sliders."
**Related:** difficulty, assist mode, adjustable timing, balance
**Plain:** Instead of just easy or hard, you can set each kind of challenge on its own.
**Simple:** A car seat with separate levers for height, distance and backrest fits more people than three fixed positions.

### Game Accessibility Guidelines
**Meaning:** A freely available online list of accessibility recommendations for games, sorted into basic, intermediate and advanced levels and grouped by areas such as motor, vision, hearing and cognitive. Teams use it as a planning checklist.
**Usage:** "Let's cover everything in the basic tier of the Game Accessibility Guidelines before beta."
**Related:** Xbox Accessibility Guidelines, accessibility, disabled playtesters, checklist
**Plain:** A public checklist of ideas for making games playable by more people, starting with the easiest ones.
**Simple:** A packing list split into must bring, good to bring and nice extras.

### Xbox Accessibility Guidelines (XAG)
**Meaning:** Microsoft's published recommendations for accessible games, with detailed entries on topics such as text, contrast, input and audio, including examples. Developers on any platform can use them for design and testing.
**Usage:** "XAG has concrete minimum text sizes, check our HUD against them."
**Related:** Game Accessibility Guidelines, accessibility, certification, UI readability
**Plain:** A set of advice from the company behind Xbox on building games that more people can use.
**Simple:** A building handbook showing how wide doors should be, useful even if you build for another town.

### disabled playtesters (accessibility consultant)
**Meaning:** Testing with players who actually have disabilities, or hiring consultants with that lived experience, to find barriers that teams miss when guessing or simulating. Involve them early, and pay them for their time.
**Usage:** "Our blind playtester found that the main menu traps focus, nobody else had noticed."
**Related:** playtesting, accessibility, user research, screen reader support
**Plain:** Asking the people affected to try the game, because they know best what gets in the way.
**Simple:** To learn whether shoes pinch, ask the person wearing them.

### objective reminder
**Meaning:** A way to see the current goal again, through a button, a pause menu entry, a quest log or a repeated hint. It helps players who return after a break or have trouble with memory.
**Usage:** "Bind a key that shows the current objective for a few seconds."
**Related:** quest log, cognitive accessibility, HUD, waypoint
**Plain:** A quick way to check what you were supposed to be doing.
**Simple:** A sticky note on the fridge that says why you walked into the kitchen.
