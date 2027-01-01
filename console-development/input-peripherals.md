# Input & Peripherals

Terms for controllers, haptics and other console input devices.

### user-controller pairing (controller-to-user association)
**Meaning:** The console platform's mapping between each physical controller and a signed-in user profile, which titles must query and react to when controllers connect, disconnect or are handed to another player. Certification checks that input, saves and achievements follow the right user.
**Usage:** "When the pad reconnects, ask the platform for its paired user instead of assuming it's still player one."
**Related:** local player controller assignment (device pairing), primary user (active user), user profiles (system user slots), user-initiated sign-out handling
**Plain:** How a console keeps track of which controller belongs to which signed-in person, so the game gives progress and rewards to the right player.
**Simple:** Like a coat check ticket: each controller carries a tag saying whose it is, even if it gets passed around.

### local multiplayer (multiple local users)
**Meaning:** Several players on one console at the same time, each with their own controller and often their own signed-in profile. Titles must handle per-user saves, guest accounts, sign-in prompts and split-screen or shared-screen views.
**Usage:** "In local multiplayer, player two can be a guest, so don't try to write achievements for that profile."
**Related:** co-op (couch co-op, online co-op), split-screen (local multiplayer cameras), guest user (temporary profile), user-controller pairing (controller-to-user association)
**Plain:** Several people playing together on the same console in the same room, each with their own controller and sometimes their own account.
**Simple:** Friends on one sofa, each holding a controller, playing the same game on one TV.

### controller speaker and light bar
**Meaning:** Output features built into some console controllers: a small speaker for short sound effects close to the player and a programmable light that games can tint to show player colour, health or alerts. Platform APIs expose them per controller.
**Usage:** "Flash the light bar red at low health and play the reload click through the controller speaker."
**Related:** haptics (rumble, force feedback), user-controller pairing (controller-to-user association), audio output, accessibility
**Plain:** Some game controllers have a tiny speaker and a coloured light that the game can use to play sounds or show status right in the player's hands.
**Simple:** Your controller glows red when your character is hurt and makes a click sound when you reload.

### touchpad and touchscreen input (console)
**Meaning:** Touch surfaces on a controller or a handheld console's screen that report touch positions, gestures and clicks as game input alongside buttons and sticks. Titles must handle multitouch, coordinate mapping and docked modes where the screen is unavailable.
**Usage:** "Map the map screen to the touchpad, but keep a button fallback because handheld touch disappears when docked."
**Related:** input mapping, gesture recognition, user-controller pairing (controller-to-user association), docked vs handheld mode (hybrid console modes)
**Plain:** Touch-sensitive areas on a controller or a handheld console's screen that games can read as input, like swipes and taps.
**Simple:** Swiping across the middle of your controller to open the game's map, like swiping on a phone.

### DirectInput (DInput)
**Meaning:** The older Windows API for joysticks, wheels and gamepads, part of DirectX. It handles arbitrary axes and buttons but knows no standard layout, so games need mappings per device; XInput and GameInput have largely replaced it for gamepads.
**Usage:** "The old flight stick only shows up through DirectInput, so keep that path."
**Related:** XInput, GameInput, force feedback wheel, device enumeration
**Plain:** An older way for Windows games to read joysticks and unusual controllers.
**Simple:** A switchboard with numbered but unlabelled switches: everything works, but you must find out yourself which one is the kitchen light.

### force feedback wheel (sim racing wheel, FFB)
**Meaning:** A steering wheel controller with a motor that pushes back according to the game's physics, such as tyre grip and road bumps. The game must send torque updates at a high, steady rate, or the wheel feels rough or oscillates.
**Usage:** "Run the force feedback wheel update on the physics thread, not once per rendered frame."
**Related:** DirectInput, haptics, polling rate, vehicle physics
**Plain:** A steering wheel for games that pulls and shakes like a real car's.
**Simple:** Walking a strong dog: the lead tells your hand exactly what is happening at the other end.

### Hall effect stick (magnetic analog stick)
**Meaning:** An analog stick that senses position with magnets and Hall sensors instead of rubbing contacts. Without contact wear it is far less prone to stick drift, although it still needs calibration and a small dead zone.
**Usage:** "Even on a Hall effect stick the centre is not exactly zero, so keep the dead zone."
**Related:** TMR stick, stick drift, input dead zone
**Plain:** A controller stick that uses magnets, so nothing rubs and wears out.
**Simple:** A hovering train: with no wheels on the rail, nothing gets ground down.

### TMR stick (tunnel magnetoresistance stick)
**Meaning:** A contactless analog stick that reads a magnet with tunnel magnetoresistance sensors. Like Hall effect sticks it avoids contact wear, and it typically offers high resolution at lower power, which suits wireless controllers.
**Usage:** "The new pad uses TMR sticks, so we can offer a smaller default dead zone."
**Related:** Hall effect stick, stick drift, input dead zone, polling rate
**Plain:** A newer kind of magnet-based controller stick that is precise and uses little battery.
**Simple:** A compass needle read by a very sharp eye that hardly gets tired.

### stick drift (analog drift)
**Meaning:** Unwanted input from an analog stick that no one is touching, usually caused by worn sensors or debris. Games reduce its effect with an adjustable dead zone and by not switching the active input device on tiny stick movement.
**Usage:** "The menu scrolls by itself because of stick drift; ignore input below the threshold."
**Related:** input dead zone, Hall effect stick, controller support, input requirements
**Plain:** The game thinks you are moving the stick although nobody is touching it.
**Simple:** A shopping trolley with a bent wheel that always pulls to the left.

### adaptive controller (accessibility controller)
**Meaning:** A controller made for players with limited mobility, with large programmable buttons and ports for external switches, pedals or joysticks. Games support it best through full remapping, hold-to-toggle options and no forced simultaneous presses.
**Usage:** "Playtest the quick-time events on an adaptive controller before we lock the bindings."
**Related:** remappable bindings, accessibility requirements, controller assist, input glyphs
**Plain:** A game controller for people with disabilities, to which different buttons and pedals can be connected.
**Simple:** A kitchen with worktops, handles and switches that can be placed where each cook reaches them.

### controller assist (Copilot mode, assist controller)
**Meaning:** A system feature that merges two controllers into one input, so two people or two devices control the same player. The game sees a single controller, but may receive unusual combinations such as opposite directions at once.
**Usage:** "With controller assist, both triggers and all face buttons can arrive in the same frame."
**Related:** adaptive controller, user-controller pairing, accessibility services
**Plain:** Two controllers act as one, so a helper can play the same character together with you.
**Simple:** A driving school car with a second set of pedals for the instructor.

### rear paddles (back buttons, grip buttons)
**Meaning:** Extra buttons on the back of a controller, pressed without lifting the thumbs from the sticks. On many controllers they duplicate standard buttons in the system settings, while some APIs, such as Steam Input, expose them as separate inputs.
**Usage:** "Don't put a unique action on the rear paddles, since most players don't have them."
**Related:** Steam Input, remappable bindings, controller support
**Plain:** Additional buttons on the underside of a controller for the fingers that otherwise just hold it.
**Simple:** Shift paddles behind a steering wheel: change gear without taking your hands off.

### impulse triggers (trigger rumble)
**Meaning:** Small vibration motors in the triggers of Xbox controllers, driven separately from the main rumble motors. They suit local effects such as weapon recoil or wheel slip, but do not change resistance as adaptive triggers do.
**Usage:** "Send the brake lock to the left impulse trigger and leave the body rumble alone."
**Related:** adaptive triggers, haptics, GameInput
**Plain:** Tiny motors that make only the trigger under your finger buzz.
**Simple:** A phone that vibrates only at the spot your fingertip is touching.

### HD haptics (voice-coil haptics, HD Rumble)
**Meaning:** Controller vibration made with fast linear or voice-coil actuators that play detailed waveforms instead of spinning an unbalanced weight. Effects are often authored like audio, so older rumble values need conversion or a separate asset set.
**Usage:** "Author the rain as HD haptics from the audio track and keep plain rumble as the fallback."
**Related:** haptics, adaptive triggers, controller speaker and light bar
**Plain:** Very fine controller vibration that can feel like raindrops or footsteps, not just a general shaking.
**Simple:** The difference between drumming on a table with your fist and with your fingertips.

### detachable controllers (Joy-Con)
**Meaning:** Controllers that slide or snap onto a handheld console and can be used attached, as a pair or as single small pads. Games must handle style changes while running and declare which grips they support.
**Usage:** "Pause and show the controller screen when the detachable controllers come off mid-game."
**Related:** docked vs handheld mode, user-controller pairing, controller disconnect, local multiplayer
**Plain:** Controllers you can take off the console and use together or share with a second player.
**Simple:** A two-part sofa: one long seat, or two armchairs when a friend visits.

### mouse and keyboard support on console (MKB)
**Meaning:** Accepting a mouse and keyboard as input on a console. It needs its own bindings, prompts and text entry, and multiplayer games often separate or label these players because pointer aiming differs from stick aiming with aim assist.
**Usage:** "Put mouse and keyboard players in their own pool unless they join a controller party."
**Related:** aim assist, input glyphs, matchmaking, input abstraction layer
**Plain:** Playing console games with a computer mouse and keyboard instead of a controller.
**Simple:** Letting cyclists into a running race: allowed, but better scored in their own group.

### toys-to-life figures (amiibo, NFC figures)
**Meaning:** Collectible figures or cards that a game reads, and sometimes writes, through a near-field reader in the controller, console or an accessory. The game should treat the figure as optional, handle removal during a write and register it to the right user.
**Usage:** "Lock the prompt until the write finishes, or an amiibo lifted early loses its data."
**Related:** NFC / RFID, touchpad and touchscreen input, downloadable content
**Plain:** Placing a small toy figure on the controller to unlock something in the game.
**Simple:** Tapping a hotel key card on the lift panel to reach your own floor.

### gamepad (controller)
**Meaning:** The main input device of a console, with sticks, D-pad, face buttons, bumpers and triggers. Console games are designed so every function, including menus and text entry, works with it alone.
**Usage:** "Every screen has to be usable with just the gamepad, there's no mouse on the sofa."
**Related:** analog stick (thumbstick), face buttons, button mapping (input mapping), user-controller pairing (controller-to-user association)
**Plain:** A gamepad is the handheld device with sticks and buttons used to play.
**Simple:** A TV remote for games: everything you want to do has to be reachable with the keys on it.

### analog stick (thumbstick)
**Meaning:** A small stick reporting two axis values, so a game knows both direction and how far it is pushed. Console games use it for movement and camera and must apply dead zones and curves.
**Usage:** "A gentle push on the left stick should walk, a full push should run."
**Related:** dead zone (stick dead zone), response curve (stick sensitivity curve), stick drift (analog drift), Hall effect stick (magnetic analog stick)
**Plain:** It is the little thumb lever on a controller that you can tilt in any direction, gently or all the way.
**Simple:** A tap handle: a small turn gives a trickle, a full turn gives a strong stream.

### trigger (analog trigger)
**Meaning:** A lower shoulder control that reports how far it is pulled, typically as a value from released to fully pressed. Games use it for throttle or braking, or apply a threshold to treat it as a button.
**Usage:** "Feed the right trigger value straight into the throttle, don't treat it as on or off."
**Related:** bumper (shoulder button), adaptive triggers, axis value (raw input value), impulse triggers (trigger rumble)
**Plain:** It is the button under your index finger that notices whether you squeeze a little or a lot.
**Simple:** The gas pedal in a car: press lightly to creep, press hard to speed up.

### bumper (shoulder button)
**Meaning:** The digital button above each trigger, labeled L1 and R1 on PlayStation, LB and RB on Xbox and L and R on Nintendo. It is only pressed or not, and often switches weapons or menu tabs.
**Usage:** "Put tab switching on the bumpers, the triggers are already zooming the map."
**Related:** trigger (analog trigger), face buttons, button mapping (input mapping), button prompt (input glyph)
**Plain:** Bumpers are the two small buttons at the top edge of a controller, under your index fingers.
**Simple:** A light switch: it is either on or off, unlike the dimmer-style trigger below it.

### D-pad (directional pad)
**Meaning:** The cross-shaped digital control for up, down, left and right. Console games use it for menu navigation, quick item slots and precise steps, usually alongside the left stick.
**Usage:** "Menus need to move with both the D-pad and the stick, testers always try both."
**Related:** analog stick (thumbstick), face buttons, fight stick (arcade stick), gamepad (controller)
**Plain:** The D-pad (directional pad) is the plus-shaped button for moving in four directions.
**Simple:** The arrow keys on a keyboard, arranged as a cross under one thumb.

### face buttons
**Meaning:** The four main buttons under the right thumb. PlayStation labels them with shapes, Xbox and Nintendo with A, B, X and Y in different positions, so code should address them by position and show platform-correct icons.
**Usage:** "Bind jump to the bottom face button, not to the letter A."
**Related:** confirm and cancel button convention (button swap), button prompt (input glyph), button mapping (input mapping), SDL gamepad support (SDL controller mapping)
**Plain:** These are the four round buttons on the right side of a controller that do the main actions.
**Simple:** "The top left drawer" means the same in every kitchen, while what is written on the label may differ.

### confirm and cancel button convention (button swap)
**Meaning:** Which face button accepts and which goes back. Nintendo confirms with the right button, Xbox and PS5 with the bottom one, and older Japanese PlayStation releases used Circle. Games follow the platform's convention.
**Usage:** "On Switch the menus accept with B, the confirm and cancel swap never made it into the port."
**Related:** face buttons, input requirements, button prompt (input glyph), locale and region handling (system locale)
**Plain:** Different consoles use different buttons for "yes" and "back", and a game should do what that console's owners expect.
**Simple:** Drivers expect the same pedal layout in every car; swap two and everyone presses the wrong one.

### dead zone (stick dead zone)
**Meaning:** A small range around a stick's center that the game ignores, because worn or imperfect sticks rarely rest at exactly zero. Too large feels sluggish; too small lets the camera or character drift.
**Usage:** "Make the dead zone adjustable, players with worn pads are seeing the camera creep."
**Related:** stick drift (analog drift), axis value (raw input value), response curve (stick sensitivity curve), analog stick (thumbstick)
**Plain:** The game pretends a tiny nudge of the stick didn't happen, so nothing moves by itself.
**Simple:** A doorbell that ignores a fly landing on it and rings only for a real press.

### response curve (stick sensitivity curve)
**Meaning:** A function that converts how far a stick is tilted into movement or turn speed. A curve that starts gently gives fine aiming near the center while keeping fast turns at the edge.
**Usage:** "The camera feels twitchy, try a curve with less speed in the first half of the stick."
**Related:** dead zone (stick dead zone), analog stick (thumbstick), aim assist, axis value (raw input value)
**Plain:** It decides how fast something moves for each amount you push the stick.
**Simple:** A shower knob where the first turn changes the temperature only slightly, and the last part changes it a lot.

### axis value (raw input value)
**Meaning:** The number an SDK reports for one stick direction or trigger, often between -1 and 1 or 0 and 1. The game applies its own dead zone, curve and scaling before using it.
**Usage:** "Log the raw axis value, I think this pad never returns to zero."
**Related:** dead zone (stick dead zone), response curve (stick sensitivity curve), input polling (controller state read), analog stick (thumbstick)
**Plain:** It is the number telling the game exactly how far a stick or trigger is moved right now.
**Simple:** Like a bathroom scale reading: the plain number, before anyone decides what it means.

### polling rate
**Meaning:** How many times per second a controller reports or is asked for its state, measured in hertz. It differs between devices and between wired and wireless links, and affects input delay and motion precision.
**Usage:** "The pad reports much faster than we render, so don't throw away the gyro samples in between."
**Related:** input polling (controller state read), input latency (system latency), motion sensor (gyroscope, accelerometer), frame rate (FPS target)
**Plain:** It is how often the controller tells the console what you are doing.
**Simple:** A parent checking on a child every minute notices trouble sooner than one checking every ten.

### input polling (controller state read)
**Meaning:** Code reading the current state of buttons, sticks and triggers, typically once per frame or on a separate thread. Reading as late as possible before game logic reduces the delay between press and reaction.
**Usage:** "Move the input polling to right before the simulation step and you save almost a frame of lag."
**Related:** polling rate, edge detection (pressed this frame), input latency (system latency), input services (platform input)
**Plain:** The game keeps asking the controller which buttons are down at this moment.
**Simple:** A waiter who takes the order just before the kitchen starts cooking, not long in advance.

### edge detection (pressed this frame)
**Meaning:** Comparing this frame's button state with the previous one to tell a new press or release from a held button. Without it, one press can confirm several menus in a row.
**Usage:** "The dialog closes instantly because we check held instead of pressed this frame."
**Related:** input polling (controller state read), input buffering, button mapping (input mapping), axis value (raw input value)
**Plain:** The game notices the moment a button goes down, not just that it is being held.
**Simple:** A visitor counter counts each person walking through the door once, not every second they stand in it.

### input buffering
**Meaning:** Remembering a button press for a few frames and carrying it out as soon as the character is able. It makes combos and jumps feel fair despite tight timing and some display delay.
**Usage:** "Buffer the jump for a few frames so pressing it just before landing still works."
**Related:** edge detection (pressed this frame), input latency (system latency), responsiveness (system responsiveness), game mode (TV game mode)
**Plain:** If you press a button a tiny bit too early, the game remembers it and does it at the right moment.
**Simple:** You press the elevator button while the doors are still closing, and it remembers your floor.

### button mapping (input mapping)
**Meaning:** The table that connects physical controls to game actions such as jump or interact. Keeping game code on actions lets each console use its own layout and prompts without changing logic.
**Usage:** "Don't check for the Cross button in gameplay code, go through the input mapping."
**Related:** control remapping (rebinding), button prompt (input glyph), platform abstraction layer, face buttons
**Plain:** It is the list saying which button does what in the game.
**Simple:** A label sheet for a fuse box: change the label list and the rest of the house wiring stays.

### control remapping (rebinding)
**Meaning:** A settings feature that lets players assign actions to other buttons. It is an important accessibility option, must avoid conflicts that lock someone out of menus and should update on-screen prompts.
**Usage:** "After rebinding dodge, the tutorial still shows the old button."
**Related:** button mapping (input mapping), accessibility requirements, adaptive controller (accessibility controller), button prompt (input glyph)
**Plain:** Players can change which button does which action to suit their hands.
**Simple:** Rearranging the apps on your phone so the ones you use most sit under your thumb.

### button prompt (input glyph)
**Meaning:** The on-screen icon telling players what to press. Console games must show the symbols of the controller in use, switch them when the device changes and use the platform holder's approved names and art.
**Usage:** "Swap the glyphs when the player picks up a different controller, not only at boot."
**Related:** face buttons, control remapping (rebinding), advertising and branding rules, Steam Input
**Plain:** It is the little picture of a button on screen that says "press this now".
**Simple:** A sign showing the exact kind of key you need, not a key from another building.

### rumble (vibration)
**Meaning:** Vibration from motors inside a controller, set by strength and duration to mark hits, engines or explosions. Games need an option to turn it off and should stop it when paused or suspended.
**Usage:** "The pad keeps rumbling on the pause screen, zero the motors when we lose focus."
**Related:** haptic feedback, impulse triggers (trigger rumble), HD haptics (voice-coil haptics, HD Rumble), suspend/resume semantics
**Plain:** The controller shakes in your hands when something happens in the game.
**Simple:** A phone buzzing in your pocket, only here it buzzes harder for a crash than for a bump.

### adaptive triggers
**Meaning:** Triggers on the PS5 DualSense whose resistance a game can change while playing, such as a stiffening bowstring, a jammed weapon or a brake pedal. Players can weaken or disable the effect in system settings.
**Usage:** "Give the rifle a clear break point in the adaptive trigger, but never require force to progress."
**Related:** DualSense, trigger (analog trigger), haptic feedback, accessibility requirements
**Plain:** The buttons under your fingers can become harder to press to match what happens in the game.
**Simple:** Squeezing a brake lever on a bicycle, you feel it push back more the further you pull.

### haptic feedback
**Meaning:** Precise, varied vibration that conveys textures and events, such as rain, gravel or a sword strike, through actuators in controllers like the DualSense. It is often authored as waveforms, much like audio.
**Usage:** "The sound designer is authoring haptic feedback for each surface the player walks on."
**Related:** rumble (vibration), HD haptics (voice-coil haptics, HD Rumble), DualSense, adaptive triggers
**Plain:** Haptic means related to touch: the controller makes fine little vibrations that feel different for different things.
**Simple:** With your eyes closed, you can tell whether a finger taps, scratches or drums on your palm.

### gyro aiming (motion controls)
**Meaning:** Aiming or turning the camera by tilting the controller, read from its gyroscope. Players often combine it with the right stick, using the stick for large turns and the gyro for fine correction.
**Usage:** "Add a sensitivity slider and a button to pause gyro aiming so players can recenter."
**Related:** motion sensor (gyroscope, accelerometer), aim assist, analog stick (thumbstick), response curve (stick sensitivity curve)
**Plain:** You turn the controller itself a little to point where you want in the game.
**Simple:** Nudging a flashlight to move the spot of light exactly onto something.

### motion sensor (gyroscope, accelerometer)
**Meaning:** Sensors in most current console controllers: the gyroscope measures rotation speed and the accelerometer measures acceleration including gravity. Games combine them to estimate how the pad is being held and moved.
**Usage:** "Use the accelerometer to correct gyro drift, otherwise the steering slowly goes off center."
**Related:** gyro aiming (motion controls), camera accessory (motion camera), polling rate, calibration
**Plain:** Tiny parts inside the controller notice when you tilt, turn or shake it.
**Simple:** The same thing that makes your phone picture flip when you turn the phone sideways.

### aim assist
**Meaning:** Help that makes stick aiming at targets easier, for example by slowing the crosshair near an enemy or pulling gently toward it. Cross-play games often tune or restrict it to keep matches with mouse players fair.
**Usage:** "Lower the aim assist slowdown in ranked, mouse players say pads stick to them."
**Related:** response curve (stick sensitivity curve), cross-play matchmaking pool, gyro aiming (motion controls), analog stick (thumbstick)
**Plain:** The game gives a small helping hand when you aim with a thumb stick.
**Simple:** Bumpers in a bowling lane that nudge a slightly crooked ball back toward the pins.

### controller battery level
**Meaning:** The remaining charge of a wireless controller, shown by the system and on some platforms readable by games. A game should cope calmly when a pad runs empty, by pausing and asking for reconnection.
**Usage:** "If the battery dies mid-race, pause and show the reconnect screen."
**Related:** controller disconnect (pad disconnect handling), controller pairing (Bluetooth pairing), system overlay (guide button, home menu), battery level API (handheld power state)
**Plain:** It shows how much power the wireless gamepad has left.
**Simple:** The fuel gauge of a car: you want warning before you stop in the middle of the road.

### controller pairing (Bluetooth pairing)
**Meaning:** Linking a wireless controller to a console so the two remember each other, through a cable, a sync button or Bluetooth depending on the platform. It is separate from assigning that controller to a user in a game.
**Usage:** "The kit doesn't see the pad, plug it in with a cable once to pair it."
**Related:** user-controller pairing (controller-to-user association), wireless dongle (controller adapter), controller disconnect (pad disconnect handling), detachable controllers (Joy-Con)
**Plain:** You introduce the controller to the console once, so it can connect wirelessly afterwards.
**Simple:** Saving a friend's number in your phone so you can reach them again without asking.

### wireless dongle (controller adapter)
**Meaning:** A small USB receiver that connects wireless controllers or headsets to a console or PC using their own radio link or Bluetooth. Consoles accept only approved devices, so unofficial adapters may stop working after system updates.
**Usage:** "The tester's pad goes through a third-party dongle, retest with a direct connection."
**Related:** third-party controller (licensed accessory), controller pairing (Bluetooth pairing), input latency (system latency), system software update (OS update)
**Plain:** A dongle is a tiny plug-in receiver that lets a wireless controller talk to a machine.
**Simple:** A travel adapter for plugs: it joins two things that wouldn't fit together directly.

### fight stick (arcade stick)
**Meaning:** A controller with an arcade-style joystick and large buttons, popular for fighting games. It usually appears to the console as a gamepad with digital directions only, so games must not require analog sticks.
**Usage:** "Character select doesn't respond to the fight stick because we only read the left analog stick."
**Related:** D-pad (directional pad), third-party controller (licensed accessory), input buffering, button mapping (input mapping)
**Plain:** It is a box with a joystick and big buttons, like on an old arcade machine.
**Simple:** A full-size piano keyboard next to a phone app: same notes, but your hands have real keys to hit.

### light gun
**Meaning:** A gun-shaped pointer that older consoles used for shooting games, detecting where it aimed from the light of a CRT screen. It doesn't work that way on modern flat TVs, so re-releases map it to sticks, motion or pointers.
**Usage:** "The original relies on light gun timing, our re-release has to fake it with gyro aiming."
**Related:** gyro aiming (motion controls), NTSC and PAL timing (60 Hz and 50 Hz versions), emulator (development emulator), camera accessory (motion camera)
**Plain:** It is a toy-like gun you point at the TV to shoot things in old games.
**Simple:** The gun looks for a flash at the spot it faces, much as your eye catches a camera flash in a dark room.

### dance mat and instrument controllers
**Meaning:** Special input devices for rhythm and party games, such as floor mats, toy guitars and drum kits. Games need per-device mapping and timing calibration, and console support depends on approved hardware.
**Usage:** "Add a calibration screen, the drum kit hits register late on this TV."
**Related:** third-party controller (licensed accessory), input latency (system latency), game mode (TV game mode), button mapping (input mapping)
**Plain:** These are controllers shaped like something else: a mat you step on or a pretend instrument you play.
**Simple:** Practicing on a floor piano: your feet press the keys instead of your fingers.

### headset and microphone (headset jack)
**Meaning:** Audio hardware for private game sound and voice chat, connected by a controller jack, USB or wireless. The system routes audio and handles mute and permissions, and games react to devices being added or removed.
**Usage:** "Unplugging the headset mid-match left voice chat playing nowhere, handle the device change."
**Related:** voice chat (platform voice), audio requirements, party (voice party, group chat), privacy settings (data preferences)
**Plain:** Headphones with a microphone let you hear the game privately and talk to other players.
**Simple:** A phone headset: you hear the other side in your ears and they hear you through the little mic.

### camera accessory (motion camera)
**Meaning:** A camera connected to a console to track a player's body or head, or to show their face while streaming. Games using it need permission, must handle poor lighting and should work without it where possible.
**Usage:** "The motion camera loses the player in a dim room, show a hint about lighting."
**Related:** motion sensor (gyroscope, accelerometer), broadcasting (live streaming from console), privacy requirements (user data requirements), PlayStation VR2 (PS VR2)
**Plain:** It is a camera for the console that can see your movements or put your face on a live stream.
**Simple:** A mirror that watches you dance and lets the game copy your steps.

### HOTAS (hands on throttle-and-stick)
**Meaning:** A flight control set with a joystick in one hand and a throttle in the other. Some console flight and space games support licensed models, which add many axes and buttons that need their own mapping.
**Usage:** "The HOTAS throttle reads inverted, let players flip each axis in settings."
**Related:** axis value (raw input value), button mapping (input mapping), force feedback wheel (sim racing wheel, FFB), third-party controller (licensed accessory)
**Plain:** HOTAS (hands on throttle-and-stick) is a pretend cockpit control set for flying games.
**Simple:** Like a pilot: one hand steers with the stick, the other pushes the lever for speed.

### XInput
**Meaning:** Microsoft's simple Windows interface for Xbox-style controllers, reporting buttons, sticks, triggers and vibration for up to four pads. Newer console-style code on Microsoft platforms often uses GameInput instead.
**Usage:** "The PC build only uses XInput, so PlayStation pads aren't detected without a wrapper."
**Related:** GameInput (Microsoft GameInput API), DirectInput (DInput), Xbox Wireless Controller, SDL gamepad support (SDL controller mapping)
**Plain:** XInput is a standard way for Windows games to read an Xbox-type controller.
**Simple:** A form with fixed boxes: easy to fill in for one controller shape, with no room for extra gadgets.

### SDL gamepad support (SDL controller mapping)
**Meaning:** The part of SDL that presents many controllers as one standard layout, using a database that maps each device's raw inputs. Games code against positions and can still ask which type of pad is connected for prompts.
**Usage:** "This odd pad has its buttons scrambled, add a mapping string for SDL."
**Related:** SDL (Simple DirectMedia Layer on consoles), Steam Input, button mapping (input mapping), button prompt (input glyph)
**Plain:** A free software library translates many different controllers into one common layout for the game.
**Simple:** An interpreter who turns many accents into one language, so the listener only needs to learn that one.

### split-screen input routing
**Meaning:** Delivering each controller's input to the right local player and screen section. On consoles each pad may be tied to a user profile, so joining, leaving and reconnecting must keep players and saves matched.
**Usage:** "When player two reconnects they take over player one's car, fix the routing by device ID."
**Related:** user-controller pairing (controller-to-user association), local multiplayer (multiple local users), split-screen rendering cost, controller disconnect (pad disconnect handling)
**Plain:** When several people play on one screen, each controller must move only its own character.
**Simple:** A hotel switchboard connecting each call to the right room.

### third-party controller (licensed accessory)
**Meaning:** A controller or accessory made by a company other than the platform holder, under a license that lets it authenticate with the console. Features such as motion or trigger effects can differ or be missing.
**Usage:** "This licensed pad has no motion sensor, so don't hide the only way to aim behind gyro."
**Related:** wireless dongle (controller adapter), fight stick (arcade stick), feature detection (capability detection), rear paddles (back buttons, grip buttons)
**Plain:** It is a gamepad from another brand that the console maker has approved.
**Simple:** A phone charger from another company that carries the official approval mark, but may lack fast charging.

### game mode (TV game mode)
**Meaning:** A television setting that skips most picture processing to reduce delay between a button press and the image. Consoles can request it automatically over HDMI on supporting TVs.
**Usage:** "Before you file an input lag bug, check that the test TV is in game mode."
**Related:** auto low latency mode (ALLM), input latency (system latency), variable refresh rate (VRR), display output (AV output, video output)
**Plain:** It is a TV setting that shows the game's picture sooner, so controls feel quicker.
**Simple:** Sending a photo straight away instead of first adding filters to it.
