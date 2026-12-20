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
