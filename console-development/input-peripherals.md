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
