# GameMaker

Events, functions and concepts of the GameMaker engine and its GML language.

### GameMaker object and instance (object parent)
**Meaning:** In GameMaker, an object is a template holding events, a sprite and default values, and an instance is one copy of it living in a room. Objects can have a parent and inherit its events, for example one parent for all enemies.
**Usage:** "Give every enemy the same parent object so one collision event covers all of them."
**Related:** GameMaker room, prefab, inheritance, GameMaker events
**Plain:** The object is the blueprint, and each instance is one thing in the game built from it.
**Simple:** One gingerbread cutter, twenty gingerbread men: the cutter is the object, each biscuit is an instance.

### GameMaker room (room editor, room_goto)
**Meaning:** The GameMaker equivalent of a scene or level: a space with layers for instances, tiles, backgrounds and assets, plus camera and viewport settings. Non-persistent instances are destroyed when the game moves to another room.
**Usage:** "The player vanished after the door because the object isn't persistent across rooms."
**Related:** GameMaker object and instance, scene, tilemap, camera bounds
**Plain:** One screen or level in a GameMaker game, including everything placed in it.
**Simple:** Like a stage set: when the scene changes, everything not carried by an actor is cleared away.

### GameMaker events (Create, Step and Draw events)
**Meaning:** The main GameMaker callbacks: Create runs once when an instance appears, Step runs every frame for logic, and Draw runs every frame for rendering. Adding any code to Draw replaces the default drawing, so the sprite vanishes unless draw_self is called.
**Usage:** "You added a Draw event for the health bar and forgot draw_self, so the enemy is invisible."
**Related:** update loop, MonoBehaviour lifecycle, GameMaker object and instance, Draw GUI event
**Plain:** The moments at which a GameMaker object runs its code: once at birth, then every frame to think and to be drawn.
**Simple:** Get dressed once in the morning, then all day long: think, move, be seen.

### Draw GUI event (GameMaker HUD drawing)
**Meaning:** A GameMaker event that draws in a separate screen-fixed layer after the room, so elements stay in place and are not moved or zoomed by the camera. It is the usual spot for health bars, menus and dialogue boxes.
**Usage:** "Move the score to Draw GUI; right now it scrolls away with the camera."
**Related:** HUD, screen-space vs world-space UI, GameMaker events, GameMaker surface
**Plain:** The place in GameMaker for drawing things that stay fixed on screen, such as the score.
**Simple:** Like a sticker on your window: the landscape moves past, the sticker stays put.

### place_meeting (GameMaker collision check)
**Meaning:** A GML function that tests whether an instance would touch a given object or tilemap if it stood at a certain position. Checking the next position before moving is the basis of most hand-written GameMaker movement code.
**Usage:** "Check place_meeting at x plus hsp before you move, then slide up to the wall pixel by pixel."
**Related:** collide and slide, overlap query, ground check
**Plain:** A check that asks whether you would bump into something if you moved there.
**Simple:** Like stretching out a foot in the dark to feel for the wall before you take the step.

### GameMaker surface (application_surface)
**Meaning:** An off-screen image in video memory that GameMaker can draw to and then draw as a picture, used for lighting, masks and post-processing. Surfaces are volatile and can disappear, for example when the window is minimised, so code must check and recreate them.
**Usage:** "Check surface_exists every frame, because the lighting surface is gone after alt-tab."
**Related:** render target / framebuffer, render texture, shader, Draw GUI event
**Plain:** A temporary canvas a game can paint on before showing it. It can be wiped at any time, so the game must be ready to repaint it.
**Simple:** Like drawing on a steamed-up mirror: useful for a moment, but be ready to draw it again.

### GameMaker alarm (alarm event, time source)
**Meaning:** A countdown on an instance that triggers an Alarm event when it reaches zero, measured in game steps rather than seconds. Time sources are the newer, more flexible option and can count in seconds as well as frames.
**Usage:** "Set the alarm to 60 for the reload; at 60 frames per second that's one second."
**Related:** cooldown, delta time, GameMaker events, tick interval
**Plain:** A small countdown in a GameMaker object that runs some code when time is up.
**Simple:** Like an egg timer that counts heartbeats instead of seconds: a faster pulse makes it ring sooner.

### texture page (GameMaker texture group)
**Meaning:** A large image onto which GameMaker packs many sprites, so they can be drawn without switching textures. Texture groups control which assets share pages and can be loaded together, which affects texture swaps and memory.
**Usage:** "Put the boss sprites in their own texture group so their pages aren't in memory all game."
**Related:** texture atlas, sprite sheet, draw call batching, texture memory budget
**Plain:** One big picture that holds many small game images, so the computer can fetch them together.
**Simple:** Like a sheet of stickers: you carry one sheet instead of fifty loose stickers.

### YYC (YoYo Compiler, GameMaker VM vs YYC)
**Meaning:** The GameMaker export option that translates GML into native code through a C++ toolchain, instead of running it as bytecode in the virtual machine. Builds take longer, but logic-heavy games usually run faster.
**Usage:** "Test in the VM for quick builds, then ship YYC and run the regression pass on that build."
**Related:** GameMaker, ahead-of-time compilation, bytecode, GMRT
**Plain:** A GameMaker build option that turns the game's code into faster machine instructions, at the cost of a longer build.
**Simple:** Like translating a whole book in advance instead of having an interpreter whisper every sentence.

### GMRT (GameMaker new runtime)
**Meaning:** GameMaker's next-generation runtime and build toolchain, offered alongside the long-standing GMS2 runtime. It launched on desktop in April 2026 and was still in beta across platforms late that year. Projects moved to it need testing, since behaviour and supported features can differ from the older runtime.
**Usage:** "Try the project on GMRT in a branch, but keep shipping on the current runtime for now."
**Related:** YYC, GameMaker, runtime, migration
**Plain:** The new engine core that runs games made with GameMaker, offered next to the older one.
**Simple:** Like fitting a new motor into a familiar car: the steering wheel looks the same, but take a test drive first.
