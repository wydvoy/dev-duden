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
