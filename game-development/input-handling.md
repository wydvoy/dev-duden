# Input Handling

Terms for reading, mapping and buffering player input.

### WASD (WASD keys, WASD movement)
**Meaning:** The standard PC control layout using W, A, S and D for forward, left, back and right movement, with the mouse for aiming. Games should bind by physical key position so the layout works on AZERTY and other keyboards.
**Usage:** "Bind WASD by scan code, not key character, so French AZERTY players get the same layout."
**Related:** input mapping (control remapping layer), mouse look, keyboard rollover
**Plain:** The common way to move in computer games: the W, A, S and D keys work like arrow keys while the mouse steers.
**Simple:** Your left hand drives the car while your right hand points where to look.

### invert Y (inverted look, invert Y-axis)
**Meaning:** An option that flips vertical camera control so pushing up looks down, matching flight-stick conventions. Widely expected; it should be separate for mouse and controller and apply to every camera mode.
**Usage:** "Apply invert Y to the aiming camera and the drone camera too, or inverted players crash on the drone section."
**Related:** input remapping / accessibility, mouse look, stick response curve
**Plain:** A setting that flips up and down for looking around, so pushing up makes you look down, like an aeroplane control stick.
**Simple:** Pulling back on a plane's stick makes the nose go up.

### virtual joystick (on-screen stick, touch controls)
**Meaning:** A touch-screen control that imitates a gamepad stick and buttons, often appearing where the thumb first touches. It lacks physical feedback, so dead zones, size and placement matter greatly for comfort.
**Usage:** "Make the virtual joystick float to wherever the thumb lands so players don't miss the stick."
**Related:** input dead zone (stick dead zone), cross-platform input, gestures
**Plain:** A drawn joystick on a phone or tablet screen that you move with your thumb, standing in for a real controller.
**Simple:** A picture of a steering wheel you drag with your finger instead of gripping a real one.

### hold vs toggle input
**Meaning:** Whether a stateful action like sprinting, crouching or aiming stays active only while its button is held, or switches on and off with each press. Offering both is a common accessibility requirement.
**Usage:** "Add a hold vs toggle setting for aim; holding the trigger for long fights hurts some players."
**Related:** input remapping / accessibility, input modifiers and triggers, accessibility options
**Plain:** Whether you keep a button pressed to keep doing something, like running, or press once to start and again to stop.
**Simple:** A doorbell rings only while pressed; a light switch stays on after you flip it.

### analog vs digital input (axis vs button)
**Meaning:** Analog inputs such as sticks and triggers report continuous values, typically −1 to 1 or 0 to 1, while digital inputs like buttons and keys report only pressed or released. Games often convert between them with thresholds or ramping.
**Usage:** "The trigger is analog, so treat anything past 0.5 as a digital press for the menu."
**Related:** input dead zone (stick dead zone), stick response curve, action mapping
**Plain:** Some controls report how far you push them, like a stick; others only report on or off, like a key.
**Simple:** A dimmer knob for lights versus a plain on-off switch.

### input routing (input focus, UI vs gameplay input)
**Meaning:** Deciding which system receives each input event, such as an open menu, a text field or the player character, and stopping it from reaching others. Usually done with an input stack, focus or context layers.
**Usage:** "Push the chat window onto the input stack so typing W doesn't also walk the character forward."
**Related:** input mapping (control remapping layer), action mapping, pause menu
**Plain:** Making sure each key or button press goes to the right place, like a menu when one is open, and not to the game behind it too.
**Simple:** A receptionist putting a call through to one office, not ringing every phone in the building.

### mouse smoothing and acceleration
**Meaning:** Mouse smoothing averages movement over several samples, adding latency; mouse acceleration scales cursor or camera movement by speed. Competitive players usually want raw input with both disabled for consistent aim.
**Usage:** "Use raw input and turn off mouse acceleration by default, so a flick always moves the same distance."
**Related:** input latency, turn rate (sensitivity curve), polling rate
**Plain:** Smoothing softens jerky mouse moves but adds a slight delay; acceleration makes fast moves go further than slow ones. Many players switch both off.
**Simple:** A shopping trolley that drifts after you stop pushing, versus one that stops exactly where your hands stop.

### gyro aiming (motion aiming, gyro controls)
**Meaning:** Using a controller's or phone's gyroscope to turn the camera or fine-tune aim by tilting and rotating the device, usually combined with stick input and optionally enabled only while aiming.
**Usage:** "Enable gyro aiming only when the aim trigger is held so walking around doesn't drift the camera."
**Related:** Gyroscope, motion controls, aim assist
**Plain:** Aiming in a game by tilting the controller or phone, which senses its own movement, instead of only using the thumbsticks.
**Simple:** Pointing a torch: you turn your wrist and the beam follows.

### confirm/cancel button swap (accept button layout)
**Meaning:** Platforms and regions differ in which face button confirms and which cancels, so games read the system setting or platform rules to assign them, and button prompts must update to match.
**Usage:** "Read the platform's confirm setting at boot, or Japanese players back out of every menu."
**Related:** input glyphs (button prompt icons), certification / TRC / XR requirements, localization
**Plain:** Different consoles and countries use different buttons for "yes" and "back", so games must swap them to match what players expect.
**Simple:** Some countries drive on the left, others on the right; a car hire firm has to set things up for each.

### XInput
**Meaning:** A Windows API for Xbox-style controllers, offering a fixed layout of sticks, triggers and buttons for up to four pads plus rumble. Many PC games default to it; other controllers need mapping layers or newer APIs.
**Usage:** "XInput caps out at four pads, so local eight-player needs the newer input API."
**Related:** cross-platform input, controller support, haptics
**Plain:** A Windows system for reading Xbox-style game controllers, which many PC games use by default.
**Simple:** A standard plug socket: devices built for it just work, others need an adapter.

### keyboard rollover and ghosting (NKRO)
**Meaning:** Rollover is how many keys a keyboard can report pressed at once; ghosting is when some key combinations register wrongly or not at all. Cheap keyboards can block combos like diagonal movement plus jump, so bindings should be tested.
**Usage:** "Players report that W+A+Space doesn't jump; that's keyboard ghosting, so let them rebind jump."
**Related:** WASD, input mapping, polling rate
**Plain:** Some keyboards can only notice a few keys pressed together; extra presses may be ignored or misread, which can break game controls.
**Simple:** A waiter who can only carry three plates at once and drops the fourth.

### polling rate (report rate)
**Meaning:** How often an input device sends its state to the computer, measured in Hz, such as 125, 1000 or 8000 for mice. Higher rates cut average input delay and smooth motion but increase CPU load.
**Usage:** "At a 125 Hz polling rate the mouse adds up to 8 ms of delay, so test aim at 1000 Hz."
**Related:** input latency, mouse smoothing and acceleration, frame rate
**Plain:** How many times per second a mouse or controller tells the computer what it's doing. More often means less delay.
**Simple:** A friend texting you updates every minute versus every second during a race.

### motion controls (motion input)
**Meaning:** Input from motion sensors such as accelerometers and gyroscopes, or tracked controllers in VR, turning physical movement like swinging, tilting or pointing into game actions.
**Usage:** "Keep the motion controls optional; not every player can swing their arms for an hour."
**Related:** gyro aiming, Gyroscope, VR controllers
**Plain:** Controlling a game by moving your body or the controller, such as swinging it like a racket, instead of only pressing buttons.
**Simple:** Swinging a remote like a tennis racket to hit the ball on screen.

### input modifiers and triggers (hold, tap, double-tap actions)
**Meaning:** Rules in an input system that turn raw presses into actions: triggers decide when an action fires, such as on hold, tap or double-tap, and modifiers transform values, such as negating an axis or applying dead zones.
**Usage:** "Add a hold trigger of 0.4 seconds to the interact action so tap opens doors and hold picks up items."
**Related:** action mapping (intent-based input), input dead zone, hold vs toggle input
**Plain:** Rules that decide what a button press means, like a quick tap doing one thing and a long press doing another.
**Simple:** Tapping a phone icon opens the app; holding it lets you move it.

### input system (input handling)
**Meaning:** The part of a game that reads keyboards, mice, gamepads and touch and turns the signals into game actions. It deals with rebinding, device switching, deadzones and timing so gameplay code doesn't care which hardware is used.
**Usage:** "Gameplay should ask the input system for jump, never for the space key."
**Related:** action mapping, input polling, gamepad, input buffering
**Plain:** The part of a game that notices what you press and decides what it means.
**Simple:** An interpreter who hears buttons, sticks and taps and tells the game simply "jump".

### action mapping (input actions)
**Meaning:** Defining named actions such as jump or interact and binding one or more physical controls to each. Gameplay code checks the action, which makes rebinding and supporting several devices much easier.
**Usage:** "Add an interact action with both E and the south button bound to it."
**Related:** key rebinding, action map, input system, gamepad
**Plain:** Giving each move a name and saying which buttons trigger it.
**Simple:** A chart that says "ring the bell" can be done with the left hand or the right.

### action map (control scheme, input context)
**Meaning:** A named set of actions and bindings active in one situation, such as on foot, driving or in menus. Switching maps lets the same button mean different things without clashes.
**Usage:** "You can still shoot from the pause screen because we never switched to the UI action map."
**Related:** action mapping, input consumption, UI navigation, vehicle handling
**Plain:** A group of button meanings that applies in one situation.
**Simple:** The same knob opens a door in the hallway and sets the heat on the stove.

### default controls (control layout)
**Meaning:** The key and button arrangement players get before changing anything. It should follow genre conventions and platform expectations, since most players never open the settings.
**Usage:** "Jump on the top face button is a strange default, move it to the bottom one."
**Related:** key rebinding, action mapping, platform conventions, onboarding
**Plain:** The button setup the game starts with.
**Simple:** A new remote where the big button in the middle is already play.

### mouse sensitivity (DPI, eDPI, cm/360)
**Meaning:** How far the view or cursor moves for a given mouse movement. DPI is the mouse's counts per inch, eDPI is DPI times in-game sensitivity, and cm/360 is the hand travel for a full turn.
**Usage:** "Don't multiply mouse sensitivity by delta, the mouse motion is already a per-frame distance."
**Related:** raw input, mouse look, mouse acceleration, field of view
**Plain:** How much the view turns when you move the mouse a little. DPI means dots per inch.
**Simple:** A bike gear: with a high one, a small push of the pedals carries you far.

### raw input (raw mouse input)
**Meaning:** Reading movement counts straight from the mouse, bypassing the operating system's pointer speed and acceleration. Shooters offer it so the same hand movement always produces the same turn.
**Usage:** "Aim feels inconsistent on Windows unless raw input is on."
**Related:** mouse sensitivity, mouse acceleration, mouse look, input latency
**Plain:** The game listens to the mouse itself, without the computer adjusting the movement first.
**Simple:** Hearing a story directly from your friend, not a version someone polished on the way.

### mouse look (free look)
**Meaning:** Turning the camera or character by moving the mouse, usually yaw from horizontal and pitch from vertical motion. Pitch is clamped to avoid flipping over, and an invert option is expected.
**Usage:** "Clamp the pitch in mouse look or you can somersault the camera."
**Related:** mouse sensitivity, cursor lock, first-person camera, gimbal lock
**Plain:** Looking around in a game by moving the mouse.
**Simple:** Turning your head: slide the mouse right and you see what is to your right.

### cursor lock (mouse capture)
**Meaning:** Hiding the pointer and keeping it inside the game window while reporting only relative movement, so the player can turn endlessly. Games release it in menus and when the window loses focus.
**Usage:** "Release the cursor lock on pause, people can't click the resume button."
**Related:** mouse look, raw input, window focus, pause menu
**Plain:** The mouse pointer is held and hidden so it can't slip out of the game.
**Simple:** A treadmill for the mouse: you can keep moving without ever reaching an edge.

### gamepad (controller)
**Meaning:** A handheld input device with two thumb sticks, a D-pad, face buttons, triggers and bumpers. Games read it through the engine or platform API, often with both digital on/off values and analog values that show how far something is pushed.
**Usage:** "The menu works with a mouse, but you can't navigate it with a gamepad yet."
**Related:** analog stick, D-pad (directional pad), face buttons (A, B, X, Y), Steam Input
**Plain:** The thing you hold in both hands to play a game. The game has to be told what every button and stick on it should do.
**Simple:** Like a TV remote built for playing: each button sends its own signal, and the game decides what that signal does.

### D-pad (directional pad)
**Meaning:** The cross-shaped control on a gamepad that reports up, down, left and right as simple on/off presses, with diagonals from two at once. Games use it for menus, quick item selection and precise 2D movement.
**Usage:** "Map weapon switching to the D-pad so the thumbs can stay on the sticks during a fight."
**Related:** analog stick, gamepad (controller), SOCD cleaning (opposite directions), face buttons (A, B, X, Y)
**Plain:** The plus-shaped button on a controller. Each arm is either pressed or not, which makes it good for exact steps.
**Simple:** Arrow keys squeezed into one cross under your thumb: one press moves the menu cursor exactly one line.

### analog stick
**Meaning:** A thumb-operated lever that reports direction and how far it is tilted as two axis values, usually between -1 and 1. Games apply a dead zone and often a response curve before turning those values into movement or camera rotation.
**Usage:** "Tilt the analog stick a little and the character should walk, not sprint."
**Related:** dead zone, stick drift, response curve, D-pad (directional pad)
**Plain:** The little joystick you push with your thumb. The game notices not only which way you push but also how hard.
**Simple:** Like a car's gas pedal that also points: a gentle nudge makes the character creep, a full push makes them run.

### triggers and bumpers
**Meaning:** The shoulder controls of a gamepad. Bumpers are usually simple on/off buttons, while triggers on most modern controllers report how far they are pulled, which games use for throttle, braking, aiming or drawing a bow.
**Usage:** "Put the grenade on a bumper and keep the triggers for aiming and firing."
**Related:** gamepad (controller), analog stick, force feedback, face buttons (A, B, X, Y)
**Plain:** The buttons your index fingers rest on at the back of a controller. The lower ones can often tell a light squeeze from a full pull.
**Simple:** A bumper is a light switch, on or off. A trigger is more like a faucet that you can open a little or all the way.

### face buttons (A, B, X, Y)
**Meaning:** The four main buttons under the right thumb. Their labels and positions differ between controller families, some use shapes instead of letters, so games should bind actions by position and show the icons that match the connected device.
**Usage:** "The tutorial says press A, but on this controller that letter sits in a different spot."
**Related:** gamepad (controller), last-used device detection (device switching), Steam Input
**Plain:** The four round buttons on the right side of a controller. Different controllers print different letters or symbols on them.
**Simple:** Two elevators label the ground floor "G" and "0". Same place, different name, so a sign has to use the right one.

### stick drift
**Meaning:** A hardware fault where an analog stick reports movement although nobody touches it, usually from wear or dirt in the sensor. A game notices it as a camera or character that creeps, and a larger or adjustable dead zone hides small amounts.
**Usage:** "The camera slowly turns on its own, probably stick drift, so let players raise the dead zone."
**Related:** analog stick, dead zone, gyro calibration (gyro drift)
**Plain:** A worn controller stick thinks it is being pushed when it isn't. Things in the game move by themselves.
**Simple:** Like a kitchen scale that shows a few grams with nothing on it. Ignoring tiny readings hides the problem.

### button mashing
**Meaning:** Pressing a button again and again as fast as possible, used on purpose in struggle or power-up events, or done by players who don't know the moves. Designers often offer a hold option instead, because rapid pressing is hard for some players.
**Usage:** "Add a setting that turns the button mashing in the escape scene into a simple hold."
**Related:** button hold (long press), turbo button (autofire, rapid fire), quick time event
**Plain:** Hitting a button over and over, as quickly as you can. Some games ask for it, and it can tire or hurt hands.
**Simple:** Like pumping up a bike tire by hand: the faster you pump, the faster the bar fills.

### button hold (long press)
**Meaning:** An input that counts only after a button stays down for a set time, so one button can do two things, for example tap to reload and hold to pick up. A filling icon usually shows the progress and releasing early cancels.
**Usage:** "Make dropping the weapon a long press, people keep doing it by accident."
**Related:** double tap, just pressed vs held (button down, button up), button mashing
**Plain:** Keeping a button pressed for a moment to do something different from a quick press.
**Simple:** A doorbell you tap rings once, but the power button on a computer has to be held before it forces a shutdown.

### double tap
**Meaning:** Two presses of the same control within a short time window, read as a separate command such as a dodge or sprint. The game may have to delay or undo the single-press action, which can make controls feel slower.
**Usage:** "Double tap forward to sprint is triggering whenever people just adjust their position."
**Related:** button hold (long press), input buffering, chord input (button combination)
**Plain:** Pressing something twice quickly to get a different action than pressing it once.
**Simple:** Like double-clicking a file to open it. Click too slowly and the computer treats it as two single clicks.

### chord input (button combination)
**Meaning:** An action triggered by pressing two or more buttons together, such as both bumpers for a special ability. The game needs a small grace window, since fingers never land in exactly the same frame.
**Usage:** "The super move chord fails half the time, give the second button a few frames of leeway."
**Related:** input buffering, double tap, input conflict (double-bound key)
**Plain:** Pressing several buttons at once to do one thing.
**Simple:** Like a piano chord: several keys struck together make one sound, even if the fingers arrive a hair apart.

### input polling vs events
**Meaning:** Two ways a game reads controls. Polling asks every frame whether something is down, which suits movement. Events report each change as it happens, which suits jumps, menus and typing, where a quick press must not be overlooked.
**Usage:** "Poll the stick for walking, but handle jump as an event so short taps still count."
**Related:** just pressed vs held (button down, button up), missed input (dropped input), game loop
**Plain:** The game can keep checking whether a button is pressed, or it can wait to be told when something changes.
**Simple:** Polling is looking out the window every minute for a visitor. An event is the doorbell ringing when they arrive.

### just pressed vs held (button down, button up)
**Meaning:** The difference between the one frame in which a button goes down or up and the whole stretch in which it stays down. Jumping or firing a single shot reacts to the change, while walking or charging reacts to the held state.
**Usage:** "You're checking held, so one tap fires three shots. Use just pressed."
**Related:** input polling vs events, button hold (long press), missed input (dropped input)
**Plain:** A game can react at the moment you press a button, for as long as you keep it down, or when you let go.
**Simple:** With a car horn, the sound lasts while you hold it. With a light switch, only the moment you flip it matters.

### missed input (dropped input)
**Meaning:** A press the game never acts on, often because a one-frame "just pressed" flag is read inside a fixed physics update that didn't run that frame, or because the action wasn't allowed yet. Storing the press briefly until it is used fixes most cases.
**Usage:** "Jumps get dropped on high refresh screens because we read the button in the physics update."
**Related:** input buffering, fixed timestep, just pressed vs held (button down, button up)
**Plain:** You press a button and nothing happens, because the game was not looking at that exact moment or was not ready.
**Simple:** Someone knocks while you're not listening. If they leave a note, you still find out a moment later.

### input history (input display)
**Meaning:** A list of the player's most recent presses and directions, often with frame counts, shown on screen in training modes. Fighting game players and developers use it to see why a move did or didn't come out.
**Usage:** "Turn on the input display, you're pressing punch one frame before the direction is finished."
**Related:** input buffering, frame data, training mode, input recording (input playback)
**Plain:** A running list on screen of what you just pressed, so you can check your own timing.
**Simple:** Like the recent calls list on a phone: you can look back and see exactly what you dialed and in which order.

### input recording (input playback)
**Meaning:** Saving every input with its frame number and feeding it back later to repeat a session. It is used for replays, automated tests and bug reproduction, and only gives the same result if the game simulation is deterministic.
**Usage:** "Attach the input recording to the bug so we can play back the exact crash."
**Related:** deterministic simulation, replay system, input history (input display), automated testing
**Plain:** The game writes down what you pressed and when, and can later press it all again by itself.
**Simple:** Like a player piano: the roll stores which keys were struck and when, and the piano performs the song again.

### controller hot-plugging (device disconnect)
**Meaning:** Handling a controller being connected, disconnected or running out of battery while the game runs. The game should detect the change, assign the device to the right player and usually pause when an active controller is lost.
**Usage:** "If the battery dies mid-fight, pause the game and show a reconnect message."
**Related:** last-used device detection (device switching), gamepad (controller), local multiplayer, pause menu
**Plain:** The game notices when a controller is plugged in or drops out, without needing a restart.
**Simple:** Like headphones: when you pull them out, a good player app pauses the music instead of blasting it from the speaker.

### last-used device detection (device switching)
**Meaning:** Watching which input device sent the latest meaningful input and switching button prompts, cursor visibility and menu focus to match it. Small stick noise or mouse jitter should be ignored so the icons don't flicker back and forth.
**Usage:** "Touch the mouse and the prompts should change to keyboard keys right away."
**Related:** controller hot-plugging (device disconnect), face buttons (A, B, X, Y), input prompts
**Plain:** If you switch from keyboard to controller, the on-screen hints change to show the controller's buttons.
**Simple:** Like a shop assistant who hears you speak another language and answers in that one from then on.

### DirectInput
**Meaning:** An older Microsoft DirectX interface for reading joysticks, wheels and other controllers on Windows. Newer games mostly use XInput or newer APIs for gamepads, but DirectInput still matters for many wheels, flight sticks and legacy devices.
**Usage:** "The old wheel only shows up through DirectInput, XInput doesn't see it at all."
**Related:** XInput, DirectX, Raw Input, SDL gamepad mapping (controller database)
**Plain:** An older way for Windows games to talk to controllers. Some special equipment still depends on it.
**Simple:** Like an old style of wall socket that newer houses rarely use, but that some older appliances still need.

### Steam Input
**Meaning:** Valve's controller layer in Steam that reads many kinds of controllers and lets players remap them per game. Developers can define named actions through its API, so bindings and button icons follow whatever device the player uses.
**Usage:** "With Steam Input on, check we aren't receiving the same press twice."
**Related:** action mapping, SDL gamepad mapping (controller database), input remapping, gamepad (controller)
**Plain:** A helper built into the Steam game platform that lets almost any controller work and lets you change what its buttons do.
**Simple:** Like a travel plug adapter: whatever plug you bring, the game gets a shape it understands.

### SDL gamepad mapping (controller database)
**Meaning:** A text description that tells SDL, a widely used library, which raw button and axis numbers of a particular controller correspond to standard gamepad controls. A community-maintained database collects these mappings so unusual devices work without custom code.
**Usage:** "This no-name pad has swapped buttons, add its line from the controller database."
**Related:** SDL, Steam Input, gamepad (controller), input remapping
**Plain:** A big list that tells games which button is which on many different controllers.
**Simple:** Like a phrasebook: one controller says "button 3", and the list translates that into "the jump button on the left".

### racing wheel support (steering wheel)
**Meaning:** Code and settings that let a steering wheel with pedals and shifter drive the game: reading rotation range and pedal axes, handling calibration and binding, and sending force feedback to the motor. Steering usually needs different handling from a thumb stick.
**Usage:** "Wheel players say steering feels twitchy, we're still applying the gamepad smoothing to them."
**Related:** force feedback, DirectInput, dead zone, flight stick (HOTAS)
**Plain:** Making a game work properly with a toy-like steering wheel and foot pedals.
**Simple:** A thumb stick is steering with one fingertip. A wheel turns much further, so the game has to read it differently.

### force feedback
**Meaning:** Motors in a wheel or joystick that push against the player's hands, driven by the game to convey tire grip, road surface, collisions or weapon kick. It differs from plain rumble because it applies directed force.
**Usage:** "When the front tires lose grip, the force feedback should go light in your hands."
**Related:** racing wheel support (steering wheel), haptic feedback, rumble settings (vibration slider), physics simulation
**Plain:** The controller pushes back, so you can feel what the car or plane in the game is doing.
**Simple:** Like walking a dog on a leash: you don't just hold it, you feel it pull left or right.

### flight stick (HOTAS)
**Meaning:** A joystick, often paired with a separate throttle in a setup called HOTAS (hands on throttle and stick), used in flight and space games. It has many axes and buttons, so the game needs flexible binding and per-axis dead zones and curves.
**Usage:** "Let HOTAS users bind every axis, including inverting the throttle."
**Related:** racing wheel support (steering wheel), input remapping, DirectInput, dead zone
**Plain:** A control stick like in an airplane cockpit, sometimes with a second handle for speed.
**Simple:** One hand tilts the stick to turn the plane, the other slides the throttle forward to go faster.

### arcade stick (fight stick, leverless controller)
**Meaning:** A flat box controller with large arcade-style buttons and either a joystick lever or, in leverless models, direction buttons instead. Fighting game players use them, and games must treat the directions as digital and handle opposite presses by a clear rule.
**Usage:** "On a leverless you can hold left and right together, so check our SOCD handling."
**Related:** SOCD cleaning (opposite directions), D-pad (directional pad), input buffering
**Plain:** A controller that looks like the panel of an arcade machine, popular for fighting games.
**Simple:** Instead of tiny thumb buttons, you get big ones you tap with several fingers, like playing drums on a tabletop.

### light gun
**Meaning:** A gun-shaped pointer for shooting at targets on the screen. Classic models detect the light of a CRT television's scanning beam, which fails on flat screens, so modern versions use cameras, infrared markers or motion sensors.
**Usage:** "The original relies on light gun timing, so the port maps aiming to a pointer instead."
**Related:** arcade game, motion controls, CRT filter
**Plain:** A toy pistol that tells the game where on the screen you are aiming.
**Simple:** Old ones watched for the flash as the TV drew the picture dot by dot, like noticing exactly when a passing spotlight hits you.

### dance pad
**Meaning:** A floor mat or metal platform with arrow panels that players step on in rhythm games. It acts like a set of buttons, but games must allow several at once, including opposite arrows, and not treat those as an error.
**Usage:** "Jumps on left and right don't register on the dance pad because we cancel opposite inputs."
**Related:** rhythm game, SOCD cleaning (opposite directions), latency calibration
**Plain:** A mat with arrows that you step on to play, usually in time with music.
**Simple:** A giant keyboard for your feet: stepping on the left arrow is the same as pressing a left key.

### touch input (touchscreen gestures)
**Meaning:** Controlling a game by touching the screen, through taps, holds, drags, swipes and pinches. Each finger gets an ID and position, and the game has to separate gestures from each other and from on-screen buttons.
**Usage:** "A drag that starts on the fire button shouldn't also turn the camera."
**Related:** multi-touch, swipe control, virtual joystick
**Plain:** Playing by touching and sliding your fingers on a phone or tablet screen.
**Simple:** Tap to pick a card, drag it onto the table: your finger does what a mouse would do on a computer.

### swipe control
**Meaning:** A command given by sliding a finger quickly across the screen, such as changing lanes, jumping or slicing. The game checks distance, speed and direction against thresholds, scaled to screen density so it feels alike on different devices.
**Usage:** "Fire the swipe as soon as the finger passes the threshold, don't wait for it to lift."
**Related:** touch input (touchscreen gestures), multi-touch, endless runner
**Plain:** Flicking your finger across the screen to move or turn a character.
**Simple:** Like turning a page in a photo app: a quick flick to the left counts, a tiny wobble doesn't.

### multi-touch
**Meaning:** Tracking several fingers on the screen at the same time, each with its own ID, so a player can move with one thumb while aiming or jumping with the other. Code that only follows the first touch breaks this.
**Usage:** "Jumping stops the movement stick, we're not handling multi-touch."
**Related:** touch input (touchscreen gestures), virtual joystick, swipe control
**Plain:** The screen can notice more than one finger at once.
**Simple:** Like a piano that plays every key you hold down, not just the first one you pressed.

### tilt controls (accelerometer)
**Meaning:** Steering or moving by leaning the device, read from the accelerometer, often combined with the gyroscope. The game should let the player set the neutral holding angle and filter out shaky readings.
**Usage:** "Calibrate tilt when the race starts, so people lying on the sofa can still drive straight."
**Related:** gyro aiming, gyro calibration (gyro drift), motion controls, dead zone
**Plain:** You control the game by tipping your phone left, right, forward or back.
**Simple:** Like rolling a marble on a tray: tip the tray and the ball in the game rolls that way.

### gyro calibration (gyro drift)
**Meaning:** Measuring what a gyroscope reports while the controller lies still and subtracting that offset. Without it, small sensor errors add up and the aim or camera slowly rotates on its own.
**Usage:** "Ask the player to set the pad on a table, then calibrate the gyro."
**Related:** gyro aiming, stick drift, flick stick, tilt controls (accelerometer)
**Plain:** Teaching the motion sensor what "holding still" looks like, so the view doesn't slide by itself.
**Simple:** Like pressing the zero button on a scale with an empty bowl on it before you start weighing.

### flick stick
**Meaning:** An aiming scheme where tilting the right stick turns the camera straight to that direction and rotating the stick keeps turning with it, while the gyroscope handles fine and vertical aim. It is used in shooters with motion-capable controllers.
**Usage:** "Flick stick lets you snap around to the guy behind you and finish the aim with gyro."
**Related:** gyro aiming, analog stick, aim assist, gyro calibration (gyro drift)
**Plain:** Point the stick where you want to look and you turn there at once. Small corrections are made by moving the controller.
**Simple:** Someone shouts "behind you" and you spin straight to face them, then adjust your eyes the last little bit.

### aim acceleration (look acceleration)
**Meaning:** A setting that raises camera turn speed the longer or further a stick stays pushed, allowing small precise aiming and fast turns on the same control. Too much makes the aim hard to predict, so players usually get an option to reduce it.
**Usage:** "Lower the look acceleration, people overshoot targets on every turn."
**Related:** mouse smoothing and acceleration, response curve, ADS sensitivity (zoom sensitivity), aim assist
**Plain:** The view turns slowly at first and then faster while you keep pushing.
**Simple:** Like scrolling a long list: holding the key starts gently and then races ahead, which is quick but easy to overshoot.

### ADS sensitivity (zoom sensitivity)
**Meaning:** A separate look speed used while aiming down sights (ADS) or through a scope, where the narrower field of view makes the same movement feel much faster. Shooters usually offer it as a multiplier, sometimes per zoom level.
**Usage:** "Scoped aiming is way too jumpy, add a separate ADS sensitivity slider."
**Related:** field of view, aim assist, aim acceleration (look acceleration)
**Plain:** How fast the view turns while you are zoomed in to aim, set apart from the normal speed.
**Simple:** Through binoculars a tiny twitch of your hands swings the picture wildly, so you move more carefully.

### SOCD cleaning (opposite directions)
**Meaning:** The rule a game or controller applies to simultaneous opposing cardinal directions (SOCD), such as left and right together: cancel both, let the last press win or give one priority. Without a rule, movement can behave oddly or give unfair advantages.
**Usage:** "Our SOCD cleaning turns left plus right into neutral."
**Related:** arcade stick (fight stick, leverless controller), D-pad (directional pad), input conflict (double-bound key)
**Plain:** The game's rule for what happens when you press two opposite directions at once.
**Simple:** One person says "go left" while another says "go right". You stand still, or you listen to whoever spoke last.

### turbo button (autofire, rapid fire)
**Meaning:** A controller or game feature that repeats a button press automatically while it is held. Games may offer it as an accessibility or comfort option, while competitive games often forbid it or cap the fire rate.
**Usage:** "Add an autofire toggle to the shooter so nobody has to tap through the whole stage."
**Related:** button mashing, button hold (long press), accessibility options
**Plain:** Hold the button once and the game presses it many times for you.
**Simple:** Like a stapler that keeps stapling while you squeeze, instead of needing one squeeze per staple.

### input conflict (double-bound key)
**Meaning:** One key or button assigned to two actions that are active at the same time, so a press does both or only one of them. Rebinding menus should warn about it and offer to swap the bindings.
**Usage:** "E is bound to both interact and lean right, the remap screen needs a conflict warning."
**Related:** input remapping, action mapping, input consumption (consume event)
**Plain:** The same button is set up for two things at once, so pressing it causes confusion.
**Simple:** One light switch wired to both the lamp and the garbage disposal: you can't get one without the other.

### southpaw layout (stick swap)
**Meaning:** A controller preset that swaps the sticks, so the right stick moves the character and the left one aims or looks. It is offered for players who prefer aiming with the left thumb, sometimes with triggers swapped too.
**Usage:** "We have a southpaw preset, but the sprint click didn't move over with the stick."
**Related:** left-handed controls, analog stick, input remapping
**Plain:** The two thumb sticks trade jobs: moving on the right, looking around on the left.
**Simple:** Like moving the computer mouse to your left hand because that hand is better at precise work.

### left-handed controls
**Meaning:** Control layouts that put the demanding actions on the left hand: mirrored keyboard bindings, swapped mouse buttons, swapped sticks or a flipped touchscreen layout. Full remapping is the most reliable way to cover individual needs.
**Usage:** "Left-handed players can't reach anything comfortably on WASD, ship an arrow key preset."
**Related:** southpaw layout (stick swap), input remapping, accessibility options
**Plain:** A way to set up the buttons so the game is comfortable for people who use their left hand more.
**Simple:** Like left-handed scissors: the same tool, arranged so the other hand can use it properly.

### AZERTY and QWERTZ layouts (scan codes)
**Meaning:** Keyboard layouts that place letters differently from QWERTY, so WASD breaks if a game binds by letter. Reading scan codes, which identify the physical key position, keeps movement in place, while on-screen prompts show the local letter.
**Usage:** "French players can't walk forward, bind by scan code instead of the key letter."
**Related:** scan code, input remapping, localization, action mapping
**Plain:** Keyboards in some countries have letters in other spots. A good game goes by where the key is, not what is printed on it.
**Simple:** Say "the key next to the Tab key" rather than "the Q key": that description works on every country's keyboard.

### rumble settings (vibration slider)
**Meaning:** Options that let players reduce or switch off controller or phone vibration, sometimes separately for triggers or types of events. They serve comfort, accessibility, noise and battery life, and should apply immediately with a test pulse.
**Usage:** "Give them a vibration slider, not just on or off."
**Related:** haptic feedback, force feedback, accessibility options
**Plain:** A setting for how strongly the controller shakes, including not at all.
**Simple:** Like the volume knob on a radio, but for the buzzing you feel in your hands.

### text entry with a controller (on-screen keyboard)
**Meaning:** Letting players type names or chat without a physical keyboard, usually through an on-screen or platform keyboard navigated with the stick or D-pad. Shortcuts for delete, space and confirm, plus a length limit, make it far less tedious.
**Usage:** "Call the platform's on-screen keyboard for the character name instead of building our own."
**Related:** D-pad (directional pad), user interface, profanity filter, localization
**Plain:** Typing with a game controller by picking letters one by one from a picture of a keyboard.
**Simple:** Like entering a Wi-Fi password on a TV with the remote: move to a letter, press OK, repeat.

### voice commands
**Meaning:** Controlling parts of a game by speaking, such as ordering squad members, using speech recognition to match words or phrases to actions. Delay and recognition errors mean it usually complements buttons and doesn't replace them.
**Usage:** "Keep voice commands optional, every order also needs a button."
**Related:** speech recognition, accessibility options, radial menu, action mapping
**Plain:** You say a word out loud and the game does something.
**Simple:** Saying "follow me" to a game character works like telling a smart speaker to turn off the lights.

### eye tracking input
**Meaning:** Using a sensor that estimates where the player is looking, on a monitor or inside a headset, to aim, select menu items, move the camera or render in more detail at the gaze point. It needs per-player calibration.
**Usage:** "Use eye tracking to highlight the item, but confirm with a button so looking doesn't buy things."
**Related:** foveated rendering, virtual reality, accessibility options, gyro aiming
**Plain:** The game can tell where your eyes are looking and react to that.
**Simple:** Like a waiter who notices which dish you keep glancing at, but still waits for you to say yes.

### input consumption (consume event)
**Meaning:** Marking an input event as handled so that systems further down the chain ignore it. It stops a click on a menu button from also firing the weapon behind it.
**Usage:** "The pause menu needs to consume the confirm press, or the character jumps when you close it."
**Related:** input polling vs events, event bubbling, input conflict (double-bound key), user interface
**Plain:** Once one part of the game has used your button press, nobody else gets to use it too.
**Simple:** The first person to answer a ringing phone takes the call, and it stops ringing for everyone else.
