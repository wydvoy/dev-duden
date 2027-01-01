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

### sprite in GameMaker (sprite origin)
**Meaning:** An asset holding one or more image frames, with an origin point and a collision mask. The origin is the spot placed at the instance's x and y and the center for rotation and scaling.
**Usage:** "Set the origin to the feet, or the character sinks into the floor when spawned."
**Related:** sprite_index and image_index, image_xscale and image_angle, collision mask, GameMaker object
**Plain:** A sprite is the picture or animation an object wears. Its origin is the point used to position it.
**Simple:** A pin through a paper cut-out: where you stick the pin decides where it sits and how it spins.

### sprite_index and image_index (GameMaker)
**Meaning:** Built-in instance variables: sprite_index selects which sprite is shown and image_index the current frame, counted from zero. image_speed controls how fast the frames advance.
**Usage:** "Set sprite_index to the run sprite and reset image_index to zero."
**Related:** sprite in GameMaker, image_xscale and image_angle, draw_self, animation state
**Plain:** One setting picks the character's picture set, the other picks which picture in it is showing.
**Simple:** Choosing a flipbook, then choosing which page is open.

### image_xscale and image_angle (GameMaker)
**Meaning:** Built-in variables that change how an instance's sprite is drawn and usually its collision mask. image_xscale stretches horizontally, with -1 mirroring it, and image_angle rotates it in degrees, counterclockwise.
**Usage:** "Set image_xscale to -1 when moving left so you don't need a second sprite."
**Related:** sprite in GameMaker, sprite_index and image_index, collision mask, draw_self
**Plain:** Settings that stretch, mirror or turn a character's picture.
**Simple:** Holding a drawing up to a mirror makes the hero face the other way, and tilting the paper turns them.

### instance_create_layer (GameMaker spawning)
**Meaning:** A GameMaker function that creates a new instance of an object at given x and y positions on a named room layer and returns a reference to it.
**Usage:** "Spawn the bullet with instance_create_layer and set its direction right after."
**Related:** instance_destroy, GameMaker object, room layer, object pooling
**Plain:** The instruction that puts a new copy of something, such as an enemy, into the level.
**Simple:** Placing a new coin token on a chosen spot of one sheet in a stack of see-through sheets.

### instance_destroy (GameMaker)
**Meaning:** A GameMaker function that removes an instance, by default the one running the code, and runs its Destroy event, followed by Clean Up.
**Usage:** "Call instance_destroy when health hits zero and drop the loot in the Destroy event."
**Related:** instance_create_layer, Destroy event, Clean Up event, self, other and noone
**Plain:** The instruction that takes an object out of the game.
**Simple:** When a balloon pops, it disappears, but first it can make its bang and scatter confetti.

### with statement (GML)
**Meaning:** A GML construct that runs a block in the scope of another instance, struct or every instance of an object. Inside it, self is the target and other is the one that ran the with.
**Usage:** "Use with (obj_enemy) to freeze every enemy in one go."
**Related:** self, other and noone, GML scope, GameMaker object, instance
**Plain:** A way of telling other things in the game "do this yourself", one or many at once.
**Simple:** A teacher says "everyone in blue, sit down" and each child in blue does it.

### self, other and noone (GML keywords)
**Meaning:** In GML, self refers to the instance or struct running the code, other to the second party, such as the instance hit in a collision, and noone means that no instance was found.
**Usage:** "Check that the result isn't noone before reading other variables from it."
**Related:** with statement, GameMaker Collision event, instance, null reference error
**Plain:** Short words for "me", "the other one" and "nobody".
**Simple:** In a game of tag: I am self, the one I touched is other, and an empty playground is noone.

### instance, local and global variables (GML scope)
**Meaning:** Instance variables belong to one instance and last as long as it does. Local variables, declared with var, exist only while the current event or function runs. Global variables, prefixed global., persist for the whole game.
**Usage:** "Keep score in global.score, and use var for the loop counter."
**Related:** with statement, variable scope, persistent object, struct and constructor
**Plain:** Some values belong to one character, some are temporary scraps, and some are shared by the whole game.
**Simple:** Your pocket, a scrap of paper you throw away after adding up, and the scoreboard on the wall.

### struct and constructor (GML)
**Meaning:** A struct is a lightweight bundle of named variables and methods that isn't placed in a room. A constructor is a function marked with the constructor keyword and called with new to create structs of one kind.
**Usage:** "Make an Item constructor so every inventory entry has the same fields."
**Related:** script function, ds_list and ds_map, GML array, GameMaker object
**Plain:** A custom template for bundles of information, such as an item with a name and a price.
**Simple:** A blank character sheet that you photocopy and fill in for each new hero.

### script function (GameMaker script asset)
**Meaning:** A function defined in a script asset, which any object or event in the project can call. One script can hold several functions, which keeps shared logic such as damage rules in one place.
**Usage:** "Move the damage formula into a script function so player and enemies use the same one."
**Related:** struct and constructor, with statement, code reuse, GML scope
**Plain:** A named set of instructions written once and used anywhere in the game.
**Simple:** A recipe card in the drawer that every cook can follow, instead of each writing their own.

### ds_list and ds_map (GameMaker data structures)
**Meaning:** GameMaker's built-in resizable list and key-value map, referenced by handles. They aren't freed automatically, so destroy them with ds_list_destroy or ds_map_destroy. Arrays and structs often replace them in newer code.
**Usage:** "Destroy that ds_map in the Clean Up event or it leaks on every respawn."
**Related:** GML array, struct and constructor, memory leak, Clean Up event
**Plain:** Containers for storing lists or labeled values, which you have to throw away yourself when done.
**Simple:** Borrowed crates: handy for sorting things, but if you never return them, they pile up.

### GML array
**Meaning:** An ordered collection accessed by a zero-based index, used for inventories, enemy waves or grid rows. Arrays can be nested, can grow, and are freed automatically when nothing refers to them.
**Usage:** "Store the wave contents in an array and step through it with array_length."
**Related:** ds_list and ds_map, struct and constructor, index out of range, 2D array for grids
**Plain:** A numbered list of values, starting at number zero.
**Simple:** A row of lockers numbered from 0, each holding one thing you can fetch by its number.

### GameMaker Collision event (other instance)
**Meaning:** An event that runs when an instance's collision mask overlaps an instance of a chosen object. Inside it, other refers to the object touched, so you can damage, collect or push back.
**Usage:** "In the player's collision event with the coin, add a point and destroy other."
**Related:** self, other and noone, collision mask, instance_destroy, hitbox
**Plain:** Instructions that run automatically when two things in the game touch.
**Simple:** When the hero bumps into a coin, the coin vanishes and the score goes up.

### draw_self (GameMaker default drawing)
**Meaning:** A function that draws the instance's current sprite with its position, frame, scale, angle, color and alpha. Adding a Draw event replaces automatic drawing, so call draw_self there if the sprite should still appear.
**Usage:** "The enemy turned invisible when you added a Draw event, call draw_self first."
**Related:** Draw event, sprite_index and image_index, image_xscale and image_angle, sprite in GameMaker
**Plain:** The instruction that draws a character's normal picture when you write your own drawing steps.
**Simple:** You offer to decorate the cake yourself, so you must remember to put the cake out too.

### Async event (GameMaker HTTP, save and load)
**Meaning:** A family of GameMaker events triggered when background operations such as web requests, asynchronous saving or loading and dialogs finish or report progress. The details arrive in the async_load map.
**Usage:** "Check the request id in the Async HTTP event before reading the result."
**Related:** asynchronous code, ds_list and ds_map, save system, HTTP request
**Plain:** The game keeps running while something slow happens, and gets told when it's done.
**Simple:** You send a letter and carry on with your day until the reply drops through the door.

### hspeed, vspeed and direction (GameMaker motion)
**Meaning:** Built-in instance variables for movement. hspeed and vspeed move the instance that many pixels per step horizontally and vertically, while direction (an angle in degrees) and speed describe the same motion, and changing one pair updates the other.
**Usage:** "Give the bullet a speed of 12 and point direction at the mouse."
**Related:** instance_create_layer, image_xscale and image_angle, delta time, Step event
**Plain:** Settings that say how fast something moves and which way, without writing the movement yourself.
**Simple:** Tell a toy boat "go north-east, this fast" and it keeps sailing until you say otherwise.

### move_and_collide in GameMaker
**Meaning:** A built-in GML function that moves the calling instance by a given x and y amount, stops or slides it when it meets the objects or tiles you name as solid, and returns an array of what it hit. It saves writing your own pixel-by-pixel collision loop.
**Usage:** "I replaced my while loops with move_and_collide and the player now slides up slopes properly."
**Related:** place_meeting, instance_place, tile collision, collision mask
**Plain:** A ready-made command in the GameMaker engine that moves a character without letting it pass through walls. It also reports what the character bumped into.
**Simple:** Like pushing a suitcase along a wall at an angle: it can't go through, so it slides along and you feel what it touched.

### collision_line and collision_rectangle (GameMaker)
**Meaning:** GML functions that check whether any instance of a given object touches a line or a rectangular area you specify. They return the id of one instance found or the value noone, and are typical for line-of-sight tests and area triggers.
**Usage:** "Use collision_line from the guard to the player, and if a wall is in the way he can't see you."
**Related:** place_meeting, collision mask, line of sight, noone
**Plain:** These commands ask the game whether something is sitting on a straight line or inside a box on the map. The answer is which object it found, or nothing.
**Simple:** Stretching a string between two people in a room: if a cupboard gets in its way, they can't see each other.

### instance_place and instance_nearest (GameMaker)
**Meaning:** Two GML lookup functions. instance_place returns the instance the caller would touch at a given position, using its collision mask, while instance_nearest returns the closest instance of an object by distance, whether touching or not. Both give noone when nothing qualifies.
**Usage:** "instance_place tells you which coin you touched, so destroy that one and not every coin in the room."
**Related:** place_meeting, collision mask, distance_to_object, noone
**Plain:** One command finds the exact thing your character is bumping into. The other finds the closest thing of a kind, even if it is far away.
**Simple:** One is noticing whose foot you stepped on. The other is looking around for the nearest free seat.

### point_direction and lengthdir_x (GameMaker angles)
**Meaning:** point_direction gives the angle in degrees from one point to another, with 0 pointing right and angles growing counterclockwise. lengthdir_x and lengthdir_y turn a length and such an angle back into horizontal and vertical offsets, used for aiming, orbiting and shooting.
**Usage:** "Get the angle to the mouse with point_direction, then spawn the bullet at lengthdir_x and lengthdir_y from the gun."
**Related:** image_angle, vector, direction and speed, trigonometry
**Plain:** One command works out which way something lies. The others work out how far to step sideways and up or down to go that way.
**Simple:** "Head northeast for ten steps" becomes "about seven steps east and seven steps north."

### approach function (GameMaker helper)
**Meaning:** A small script many GameMaker developers write themselves that moves a number toward a target by a fixed step and never passes it. It is commonly used for acceleration, friction, fading and smooth counters in step events.
**Usage:** "hsp = approach(hsp, 0, friction_amount) and the player stops cleanly without jittering around zero."
**Related:** lerp, clamp, acceleration, Step event
**Plain:** A homemade helper that changes a value bit by bit until it reaches a goal, and then stops exactly there.
**Simple:** Filling a glass a splash at a time, where the last splash is made smaller so it doesn't spill over.

### depth and layers (GameMaker draw order)
**Meaning:** The system that decides what is drawn in front in a GameMaker room. Instances, tiles and backgrounds sit on layers with a depth number, and lower depth draws on top. Code can set an instance's depth directly, often to minus its y position for top-down games.
**Usage:** "Set depth = -y each step so the character walks behind the tree when standing higher up."
**Related:** room layer, draw order, Draw event, y-sorting
**Plain:** It controls which things cover other things on screen, such as a character passing behind a tree.
**Simple:** A stack of clear sheets with drawings on them. Whatever is on the top sheet hides what lies underneath.

### camera and view in GameMaker (viewport)
**Meaning:** A camera defines which rectangle of the room is visible, and a view shows that camera on a viewport, an area of the game window with its own size. The ratio between the two sets the zoom.
**Usage:** "The camera is 320 by 180 and the viewport 1280 by 720, so every pixel is drawn four times as big."
**Related:** room, application surface, aspect ratio, pixel perfect rendering
**Plain:** The camera picks which part of the level you see, and the viewport says how large that picture appears in the window.
**Simple:** Holding an empty picture frame over a big map, then enlarging what is inside the frame to fill your wall.

### display_set_gui_size (GameMaker)
**Meaning:** A GML function that sets the width and height of the coordinate space used by the Draw GUI events. It lets the HUD be laid out at one resolution that is scaled to the window, independent of the game camera.
**Usage:** "Call display_set_gui_size(640, 360) once and the health bar stays in the same spot on every monitor."
**Related:** Draw GUI event, HUD, viewport, aspect ratio
**Plain:** It fixes the size of the invisible grid on which health bars and scores are placed, so they look the same on big and small screens.
**Simple:** Designing a poster on a standard sheet and letting the printer enlarge it to fit the wall.

### tile set and tile layer (GameMaker)
**Meaning:** A tile set is an image cut into equal squares, and a tile layer is a grid in a room that places those squares to build scenery. Tiles are much cheaper than separate instances and can also be checked in code for collisions.
**Usage:** "Paint the ground with the tile set on its own layer and keep objects for things that actually do something."
**Related:** autotiling, room editor, tilemap, tile collision
**Plain:** A level is built from a small box of picture pieces that are used again and again on a grid.
**Simple:** Bathroom tiles: a few designs, repeated many times, cover a whole floor.

### tilemap_get_at_pixel (GameMaker tile collision)
**Meaning:** A GML function that returns the tile data at a room position on a given tilemap. Games check it at the edges of a character's collision box, treating any non-empty tile as solid, to collide with level geometry without wall instances.
**Usage:** "Check both bottom corners with tilemap_get_at_pixel, otherwise you fall through when only one foot is on the ledge."
**Related:** tilemap, layer_tilemap_get_id, bounding box, tile_get_index
**Plain:** It asks the level grid which piece lies at a certain spot, so the game knows whether a character can stand or walk there.
**Simple:** Like tapping the floor ahead with your foot to find out whether there is ground or a hole.

### part_system and part_type (GameMaker particles)
**Meaning:** GameMaker's code interface for particles. A part type describes how one kind of particle looks and moves, and a part system holds and draws the particles you emit. Both must be destroyed when no longer needed, or memory leaks.
**Usage:** "Create the dust part type once at room start and just burst particles from it on every landing."
**Related:** particle emitter, Particle System editor, Clean Up event, memory leak
**Plain:** It is how a GameMaker game makes sparks, dust or rain: you describe one tiny speck and then release many of them.
**Simple:** Choose the confetti first, then throw handfuls of it whenever there is something to celebrate.

### Sequences (GameMaker)
**Meaning:** A GameMaker asset with a timeline editor for arranging sprites, objects, sounds and text and animating them with keyframes. Sequences are used for cutscenes, menu animations and multi-part bosses, and can be placed in rooms or started from code.
**Usage:** "The intro is one Sequence, so the artist can retime it without touching any GML."
**Related:** keyframe, cutscene, animation curve, layer_sequence_create
**Plain:** A tool for planning who appears, moves and makes a sound at which moment, like editing a short film inside the game.
**Simple:** A stage script that says: at second two the curtain opens, at second four the actor walks in.

### animation curve asset in GameMaker
**Meaning:** A resource holding one or more editable curves that code or Sequences read to get a value at a point from 0 to 1. Developers use it to shape easing, jump arcs or difficulty ramps visually instead of with formulas.
**Usage:** "Read the menu slide from an animation curve and we can tweak the bounce without changing code."
**Related:** easing, Sequences, animcurve_channel_evaluate, lerp
**Plain:** A hand-drawn line that tells the game how something should speed up, slow down or grow over time.
**Simple:** Drawing the shape of a roller coaster once and letting the cart follow its height.

### Feather (GameMaker code checker)
**Meaning:** The code analysis built into the GameMaker IDE that reads GML as you type and flags likely mistakes such as wrong argument types or unused variables. It uses JSDoc comments to learn what your own functions expect.
**Usage:** "Feather complains that you're passing a string into damage, fix that before it crashes in a boss fight."
**Related:** GML, JSDoc, static analysis, autocomplete
**Plain:** A helper in the GameMaker editor that points out probable errors in your code before you run the game.
**Simple:** Like the red underline in a text editor, but for game instructions instead of spelling.

### GML Visual (drag and drop)
**Meaning:** GameMaker's visual scripting mode, where game logic is built by dragging action blocks into events and filling in their fields. It can be used instead of typing GML, and projects can be converted to code to learn how it is written.
**Usage:** "Start the jam newcomers on GML Visual and move them to code once events make sense."
**Related:** GML, visual scripting, object events, action block
**Plain:** A way to program a game by stacking ready-made blocks, with no typing of code.
**Simple:** Building instructions from picture cards such as "move", "jump" and "play sound" laid out in order.

### buffer (GameMaker save data)
**Meaning:** A block of memory in GameMaker that you write values into one after another and read back in the same order. Games use buffers to build binary save files, load them asynchronously and pack network messages.
**Usage:** "Read the fields in exactly the order you wrote them, or the buffer gives you garbage after loading."
**Related:** buffer_write, serialization, ds_map, json_stringify
**Plain:** A temporary container where the game lines up its data byte by byte before saving it or sending it.
**Simple:** Packing boxes into a narrow van: you can only make sense of them if you know the loading order.

### ini file (GameMaker ini_open)
**Meaning:** A plain text file of sections and key-value pairs that GML reads and writes between ini_open and ini_close. It suits small data such as volume settings and high scores, but players can easily edit it.
**Usage:** "Write the volume to the ini and call ini_close, or nothing is actually saved."
**Related:** save file, game_save_id, ini_write_real, JSON save data
**Plain:** A small readable text file where the game notes settings and scores so it remembers them next time.
**Simple:** A sticky note on the fridge with lines like "volume: 7" and "best score: 4200".

### mp_grid and mp_potential_step (GameMaker pathfinding)
**Meaning:** Two built-in approaches to getting around obstacles. An mp_grid divides the room into cells, marks blocked ones and computes a path, while mp_potential_step moves directly toward a goal and steers around things locally, which is simpler but can get stuck.
**Usage:** "The enemies keep getting trapped in that U-shaped wall with mp_potential_step, switch to an mp_grid."
**Related:** pathfinding, A* algorithm, path asset, obstacle avoidance
**Plain:** One method plans the whole route on a map of squares first. The other just heads for the goal and dodges whatever is in front.
**Simple:** Checking a maze map before walking, versus walking toward the exit and swerving when you hit a hedge.

### GameMaker shader (shader_set)
**Meaning:** A small program run on the graphics card to change how things are drawn, written in GameMaker usually in GLSL ES. Code calls shader_set, draws sprites or surfaces, then shader_reset. Typical uses are hit flashes, outlines, palette swaps and screen effects.
**Usage:** "Wrap the draw_self call in shader_set and shader_reset so only the damaged enemy flashes white."
**Related:** surface, fragment shader, uniform, application surface
**Plain:** A little program that recolors or distorts pictures while the game draws them, for effects such as flashing or glowing.
**Simple:** Holding a tinted glass in front of one toy: that toy looks different, and the rest stay as they were.

### persistent object (GameMaker)
**Meaning:** An object with the Persistent option enabled, so its instances are not destroyed when the game changes rooms. It is used for managers, music controllers and the player, and placing one in a revisited room can create duplicates.
**Usage:** "The music plays twice because the persistent controller sits in the menu room and gets created again on return."
**Related:** room, global variable, singleton, Room Start event
**Plain:** A game thing that stays alive when you move to another level, together with what it remembers.
**Simple:** The backpack you carry from room to room, while the furniture stays where it is.

### game_set_speed and delta_time (GameMaker frame rate)
**Meaning:** game_set_speed sets the target number of game steps per second, and delta_time holds the microseconds that passed since the previous step. Multiplying movement by delta_time keeps speed consistent when the frame rate varies.
**Usage:** "Divide delta_time by a million to get seconds before you multiply it with the speed."
**Related:** frame rate, frame-rate independence, Step event, fps_real
**Plain:** One setting says how often the game should update each second. The other measures how long the last update really took.
**Simple:** A walker who was delayed takes a longer stride, so they still cover the same distance per minute.

### subpixel movement in GameMaker (fractional speed)
**Meaning:** Handling speeds smaller than one pixel per step, such as 1.4, without jitter or getting stuck in walls. A common method adds the fraction to a remainder variable and moves the instance only by whole pixels.
**Usage:** "Keep the leftover in x_remainder so collisions stay pixel exact and slow walking still works."
**Related:** pixel perfect rendering, collision detection, delta_time, round and floor
**Plain:** The game saves the tiny leftover parts of a step until they add up to a whole dot on screen.
**Simple:** Keeping loose change in a jar until it is enough to swap for a full coin.

### show_debug_message (GameMaker output)
**Meaning:** A GML function that prints text or values to the IDE's Output window while the game runs. Developers use it to trace variables and event order without drawing anything on screen.
**Usage:** "Drop a show_debug_message in the Create event so we see how often that object really spawns."
**Related:** debugger, Output window, draw_text, string formatting
**Plain:** It lets the game write notes to its maker in a side window, which players never see.
**Simple:** A cyclist calling out each checkpoint by radio, so the coach knows where they are.

### unable to find instance (GameMaker error)
**Meaning:** A runtime crash raised when code reads or writes a variable through an object or instance that does not exist at that moment, for example after the player was destroyed. Checking with instance_exists first prevents it.
**Usage:** "The enemy reads obj_player.x after you die and crashes with unable to find any instance."
**Related:** instance_exists, noone, instance_destroy, runtime error
**Plain:** The game tried to ask something about a character or object that is not there, and stopped.
**Simple:** Phoning someone who has moved out and having no way to continue until they answer.

### variable not set before reading it (GameMaker error)
**Meaning:** A runtime crash raised when code reads a variable that was never given a value in that scope. Usual causes are a typo, declaring it in a later event than the one using it, or looking on the wrong instance.
**Usage:** "Variable not set before reading it: you initialize hp in Step, move it to Create."
**Related:** Create event, variable scope, variable_instance_exists, Feather
**Plain:** The game was asked for a piece of information that nobody had written down yet.
**Simple:** Checking a scoreboard line that was never filled in, so there is nothing to read.

### surface doesn't exist (GameMaker surface_exists)
**Meaning:** Surfaces are off-screen drawing targets that live in video memory and can be lost at any time, for example on window changes or when a mobile app is backgrounded. Code must test surface_exists before use and recreate and redraw a missing one.
**Usage:** "Crashes after alt-tab usually mean you create the surface once and never check surface_exists."
**Related:** surface, application surface, video memory, Draw event
**Plain:** A temporary drawing board kept by the graphics card may be wiped without warning, so the game has to check it is still there.
**Simple:** A chalk drawing on the sidewalk: look whether rain washed it away before pointing at it.

### GameMaker extension (native add-on)
**Meaning:** A package that adds functions to GML from outside code, such as native libraries, platform SDKs or JavaScript. Extensions are how games reach store purchases, ads, achievements and other features the engine doesn't cover itself.
**Usage:** "The Android build fails since the update, the ads extension needs a newer SDK version."
**Related:** SDK, native library, in-app purchase, asset package
**Plain:** An add-on that teaches the engine new tricks, such as talking to an app store.
**Simple:** A travel adapter that lets your plug work with a socket it wasn't made for.
