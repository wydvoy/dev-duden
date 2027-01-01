# 2D Games

Terms for sprites, tilemaps and other 2D game building blocks.

### parallax scrolling
**Meaning:** A 2D technique where background layers scroll at different speeds relative to the camera, with distant layers moving slower, creating an illusion of depth. Usually implemented as a per-layer scroll factor.
**Usage:** "Set the mountains to a 0.2 parallax factor and the trees to 0.6 so the scene feels deep."
**Related:** sprite, tilemap, camera follow, depth cue
**Plain:** A trick in 2D games where far-away background pictures slide more slowly than near ones, making a flat scene look deep.
**Simple:** Like looking out a train window: nearby fences rush past while distant hills barely move.

### sprite (2D sprite, sprite renderer)
**Meaning:** A 2D image drawn as a game object, usually a textured quad positioned by a transform, often cut from a sprite sheet or texture atlas. The basic unit of 2D graphics for characters, items and effects.
**Usage:** "Pack the enemy sprites into one atlas so they batch into a single draw call."
**Related:** flipbook texture (sprite sheet animation), texture atlas, tilemap, draw call
**Plain:** A flat picture in a game, like a character or coin, that can be moved around the screen.
**Simple:** Like a paper cut-out puppet you slide across a stage backdrop.

### tilemap (tileset, tile-based level)
**Meaning:** A grid where each cell references a tile from a tileset, used to build 2D levels from small reusable images. Tiles can carry collision and metadata, and engines render them efficiently in chunks.
**Usage:** "Paint the platforms on the tilemap and give the ground tiles a composite collider."
**Related:** sprite, tile collision, autotiling, level design
**Plain:** A way of building 2D game levels from a grid of small, reusable square pictures, like ground, wall and grass pieces.
**Simple:** Like building a floor from bathroom tiles chosen from a box of a few designs.

### isometric projection (isometric view)
**Meaning:** A parallel projection that shows three axes at equal angles, giving a 3D-looking top-down view without perspective. Games usually use a 2:1 dimetric approximation and need depth sorting so objects overlap correctly.
**Usage:** "The tiles are 64 by 32 for the 2:1 isometric look, and we sort by the tile's y."
**Related:** perspective vs orthographic projection (camera projection), tilemap (tileset, tile-based level), sorting layers and order in layer (2D draw order)
**Plain:** A way of drawing a game world from an angle above so you see tops and sides, but faraway things don't get smaller.
**Simple:** Like a city-building game where you look down at a corner of each house and every house stays the same size.

### nine-slice scaling (9-slice sprite)
**Meaning:** Splitting an image into a three-by-three grid so the four corners keep their size, the edges stretch or tile in one direction and the centre fills the rest, letting one small image make UI panels and buttons of any size.
**Usage:** "Make the dialog frame a nine-slice so it doesn't blur the corners when the text gets longer."
**Related:** sprite (2D sprite, sprite renderer), UI scaling and resolution independence (safe areas), texture atlas (packing)
**Plain:** A trick for stretching a picture of a box or button so its corners stay sharp while only the middle and edges grow.
**Simple:** Like a picture frame where the fancy corners stay the same while the straight sides get longer for a bigger photo.

### pixel-perfect rendering (pixel art camera)
**Meaning:** Rendering low-resolution pixel art so each art pixel maps to a whole number of screen pixels, using integer scaling, point filtering and pixel snapping, which prevents blurry, uneven or shimmering pixels when the camera moves.
**Usage:** "Turn on the pixel-perfect camera; at 1.5x scale some pixels were doubling and others weren't."
**Related:** pixel art, sprite (2D sprite, sprite renderer), texture filtering (point, bilinear, trilinear)
**Plain:** Displaying blocky, retro-style game art so every tiny square stays crisp and the same size, even when the screen is bigger.
**Simple:** Like enlarging a cross-stitch pattern by exactly double or triple, so every stitch stays an even square.

### sorting layers and order in layer (2D draw order)
**Meaning:** Settings that decide which 2D sprites draw on top of others: sprites are grouped into named layers such as background, characters and foreground, and an order number sorts them within each layer, often supplemented by sorting on Y position.
**Usage:** "Put the tree canopy on the foreground sorting layer so the player walks behind it."
**Related:** sprite (2D sprite, sprite renderer), isometric projection (isometric view), painter's algorithm
**Plain:** Rules telling a 2D game which pictures to draw in front of others, so characters can walk behind trees or in front of walls.
**Simple:** Like stacking paper cut-outs on a table: whatever goes down last sits on top.

### 2D skeletal animation (cutout animation)
**Meaning:** Animating 2D characters by attaching sprite parts or a deformable mesh to a bone hierarchy and keyframing the bones, instead of drawing every frame. Tools such as Spine and engine 2D animation packages support skinning, IK and blending.
**Usage:** "Switch the boss to 2D skeletal animation; frame-by-frame was 400 sprites per move."
**Related:** skeletal animation (skeleton), skinning / vertex skinning, sprite (2D sprite, sprite renderer), IK/FK (Inverse/Forward Kinematics)
**Plain:** Moving a flat 2D character by giving it bones and bending them, rather than drawing a new picture for every step of the movement.
**Simple:** Like a paper puppet with pinned joints: move the arm piece and you get a new pose without redrawing.

### autotiling (rule tiles)
**Meaning:** A tilemap feature that picks the correct tile variant automatically from each cell's neighbours, such as edges, corners and inner corners, using rules or bitmasks, so designers paint terrain with one brush instead of placing every border tile.
**Usage:** "Set up a rule tile for the cliffs so the corners fix themselves when you paint."
**Related:** tilemap (tileset, tile-based level), procedural content generation (PCG), editor (level editor / world editor)
**Plain:** A level-making helper that chooses the right edge and corner pieces by looking at the tiles around each spot.
**Simple:** Like a jigsaw that picks the right edge piece for you as soon as you place a piece next to the border.

### Tiled (Tiled Map Editor)
**Meaning:** A free, open-source editor for tile maps with layers, objects, custom properties and automapping rules, whose files can be loaded by nearly every 2D engine and framework.
**Usage:** "Put the spawn points on an object layer in Tiled and read them by class name."
**Related:** tilemap, LDtk, autotiling, level editor
**Plain:** A free program for drawing 2D game levels from tiles.
**Simple:** A mosaic kit whose finished picture works in any game.

### LDtk (Level Designer Toolkit)
**Meaning:** A free 2D level editor with typed entities, automatic tile rules and a world view of connected rooms, made by a developer of Dead Cells.
**Usage:** "Define the chest as an LDtk entity with a loot field, then the code never guesses."
**Related:** Tiled, autotiling, metroidvania, data-driven design
**Plain:** A modern free tool for building 2D levels and linking them into a world.
**Simple:** A dolls' house plan showing every room and how the doors connect.

### Aseprite
**Meaning:** A pixel art editor with layers, frames, onion skinning, palettes and tags, that exports sprite sheets with a data file and can be run from the command line.
**Usage:** "Export from Aseprite with tags so the engine knows which frames are 'run'."
**Related:** pixel art, sprite sheet, onion skinning, animation tags
**Plain:** A drawing program made for small pixel pictures and their animations.
**Simple:** Squared paper and felt pens with a flip-book built in.

### sprite sheet (sprite strip)
**Meaning:** One image containing many frames or sprites in a grid or packed layout, with data on where each lies. Leaving a pixel or two of padding prevents neighbours from bleeding in.
**Usage:** "There's a line above the head, add padding to the sprite sheet."
**Related:** texture atlas, sprite, flipbook texture, texture bleeding
**Plain:** One big picture holding all the small pictures of a character.
**Simple:** A sheet of stickers.

### integer scaling
**Meaning:** Enlarging pixel art only by whole numbers such as 2, 3 or 4, so every pixel stays the same size and square. Leftover screen area is filled with borders or more of the world.
**Usage:** "The face looks wobbly because we scale by 2.5, switch to integer scaling."
**Related:** pixel-perfect rendering, texture filtering, letterboxing, stretch mode
**Plain:** Making small pictures bigger only two, three or four times, never in between.
**Simple:** Building a bigger mosaic by using four equal tiles for each old one.

### limited palette (colour ramp palette)
**Meaning:** Restricting art to a small, chosen set of colours so that everything fits together. Ramps go from dark to light, often shifting hue on the way.
**Usage:** "Everything clashes, redraw it in one 32-colour limited palette."
**Related:** pixel art, hue shifting, palette swap, color script
**Plain:** Using only a few chosen colours for the whole game.
**Simple:** Cooking with five ingredients that go well together.

### hue shifting (colour ramp shading)
**Meaning:** Moving shadows towards cooler and highlights towards warmer hues, or the other way round, instead of just adding black or white. It makes small art look richer.
**Usage:** "The grass looks dirty since you shade with black; hue shift the dark green to blue."
**Related:** limited palette, pixel art, value hierarchy, color temperature
**Plain:** Changing the colour a little in light and shadow, not only its brightness.
**Simple:** Snow shadows that look blue instead of grey.

### jaggies and pixel clusters (pixel line cleanup)
**Meaning:** Uneven steps in a drawn pixel line, and the groups of same-coloured pixels that form shapes. Clean lines change step length gradually, and single stray pixels are avoided.
**Usage:** "Fix the jaggies on the cape, the steps go 3, 1, 4, 1."
**Related:** pixel art, manual anti-aliasing, geometric aliasing, silhouette readability
**Plain:** Bumps in a pixel line that make it look rough.
**Simple:** A staircase where one step is suddenly twice as high.

### sub-pixel animation (pixel art motion)
**Meaning:** Suggesting movement smaller than one pixel by changing the colours of neighbouring pixels, so an idle breath or a turn appears smooth at low resolution.
**Usage:** "The idle only moves a full pixel up and down, use sub-pixel animation on the shoulders."
**Related:** pixel art, idle animation, frame-by-frame animation, anti-aliasing
**Plain:** Making tiny movements by changing colours and not moving the shape.
**Simple:** Lights along a sign that seem to run although no bulb moves.

### frame-by-frame animation (traditional sprite animation)
**Meaning:** Drawing each pose of a movement separately, which gives full control of shape and timing but costs much more work than moving parts of a puppet.
**Usage:** "Do the attack frame by frame and the idle with bones."
**Related:** 2D skeletal animation, smear frames, sprite sheet, timing and spacing
**Plain:** Drawing every single picture of a movement by hand.
**Simple:** A flip-book in the corner of a school notebook.

### 2D lighting with normal maps (lit sprites)
**Meaning:** Giving flat sprites a normal map so they react to light direction and look rounded or carved. It can break a hand-painted style if light is already drawn in.
**Usage:** "Paint the sprites flat if you want normal-mapped lighting, or you get two suns."
**Related:** normal mapping, sprite, URP, shadow caster
**Plain:** Making flat drawings catch the light as if they had depth.
**Simple:** Shining a torch sideways across a coin.

### shadow caster (2D occluder)
**Meaning:** A shape attached to a 2D object that blocks 2D lights and throws a shadow, usually simpler than the sprite's outline.
**Usage:** "Give the crates a square shadow caster, the pixel-exact one kills the frame rate."
**Related:** 2D lighting with normal maps, shadow map, collider, Light Occluder
**Plain:** A simple outline that tells 2D light where to stop.
**Simple:** Your hand in front of a lamp on the wall.

### room-based camera (screen transition)
**Meaning:** A 2D camera that stays inside one room and slides or cuts to the next when the player leaves, as in many metroidvanias.
**Usage:** "Freeze the player during the room transition or they die to enemies they can't see."
**Related:** camera bounds, metroidvania, camera dead zone, LDtk
**Plain:** The view stays in one room and jumps to the next as you go through the door.
**Simple:** Turning the page of a comic book.

### tile collision with slopes (heightmask tiles)
**Meaning:** 2D collision in which each tile stores its floor height per column, so characters can walk on ramps and curves without physics bodies.
**Usage:** "Read the tile height at the feet's centre, not at both corners, or slopes jitter."
**Related:** tilemap, slope handling, character controller, step offset
**Plain:** Letting characters walk smoothly on sloped tiles.
**Simple:** A wheelchair ramp drawn on squared paper.

### tile bleeding (seams between tiles)
**Meaning:** Thin lines between tiles caused by texture sampling just outside a tile's area or by fractional camera positions. Extruded tile edges, point filtering and pixel snapping fix it.
**Usage:** "Those flickering lines are tile bleeding, extrude the tileset by one pixel."
**Related:** edge padding, sprite sheet, texture filtering, pixel-perfect rendering
**Plain:** Fine cracks that show up between neighbouring level tiles.
**Simple:** Wallpaper strips that don't quite meet.

### hit flash (damage flash)
**Meaning:** Colouring a sprite or model white or red for a few frames when it is hit. It is the cheapest clear feedback for damage and must stay short to avoid flicker problems.
**Usage:** "Add an 80 ms hit flash before you spend time on blood effects."
**Related:** hitstop, juice, hit reaction, photosensitivity warning
**Plain:** The character lights up for a moment when it gets hit.
**Simple:** A blink of the car lights when you press the key.

### 2D game (2D game development)
**Meaning:** A game whose play happens on a flat plane, built from sprites, tiles and a camera that looks straight at them. Compared with 3D it needs no models or lighting setup by default, but animation usually has to be drawn frame by frame or rigged from flat parts.
**Usage:** "Let's make our first one a 2D game, so we aren't stuck on modeling and camera angles for months."
**Related:** sprite, tilemap, orthographic camera
**Plain:** A game made of flat pictures where you move left, right, up and down, but not into the depth of the screen.
**Simple:** A paper cutout theater: the figures slide across the stage, and you never walk around behind them.

### pixel art resolution (base resolution)
**Meaning:** The small canvas size a pixel art game is drawn for, such as 320x180, which is then scaled up to fill the screen. Scaling by a whole number keeps every art pixel the same size, and 320x180 fits 1080p exactly six times.
**Usage:** "Pick the base resolution before anyone draws a tile, changing it later means redoing the art."
**Related:** integer scaling, point filtering, pixel perfect camera
**Plain:** The game is first drawn as a tiny picture and then blown up. The tiny size decides how blocky everything looks and how much fits on screen.
**Simple:** A cross-stitch pattern has a fixed number of squares. Bigger squares make a bigger picture, but never add more detail.

### top-down game
**Meaning:** A game seen from above, straight down or at a slight angle, where characters move freely in all directions on the ground plane. There is usually no gravity pulling toward the bottom of the screen, and drawing order often depends on vertical position.
**Usage:** "It's a top-down game, so diagonal movement needs to be normalized or you run faster that way."
**Related:** Y-sorting, grid pathfinding, isometric sorting
**Plain:** You look down on the game world, a bit like at a map, and walk around on it in any direction.
**Simple:** Like watching toy figures on a table from above while you push them around.

### sprite animation speed (frames per second of a sprite)
**Meaning:** How many animation pictures a sprite shows per second, separate from the game's frame rate. Each picture can also have its own duration, so an attack can hold its wind-up longer and snap through the swing.
**Usage:** "The walk looks like skating, bump the sprite to 12 frames per second or slow the character down."
**Related:** sprite sheet, animation on twos, animation speed matching
**Plain:** It is how quickly the drawings of a moving character swap. Too slow looks choppy, too fast looks frantic.
**Simple:** A flip book: flick the pages faster and the little figure runs faster, even though the drawings stay the same.

### Y-sorting (depth by position)
**Meaning:** Drawing 2D objects in order of their vertical position, so those lower on the screen appear in front of those higher up. The sort point is normally placed at the feet, so a character can walk both in front of and behind a tree.
**Usage:** "The player is drawn over the fence even when standing behind it, turn on Y-sorting and move the pivot to the base."
**Related:** top-down game, draw order, isometric sorting
**Plain:** Whatever stands lower on the screen counts as closer to you, so it is painted on top of things behind it.
**Simple:** In a class photo, the front row covers part of the row behind, and the front row is lower in the picture.

### tile size (16x16, 32x32)
**Meaning:** The width and height in pixels of one square in a tile-based map. It sets how detailed the art can be, how big characters are relative to the world, and how finely levels and collisions can be laid out.
**Usage:** "We went with 16x16 tiles, so the hero is one tile wide and two tall."
**Related:** tilemap, pixel art resolution, collision tiles
**Plain:** Game maps are often built from small square pictures, and this is how big each square is.
**Simple:** Mosaic stones: small stones allow finer shapes but you need many more of them to cover the floor.

### collision tiles (tile collision layers)
**Meaning:** Tiles, or a separate invisible layer of the map, that carry collision shapes telling physics which cells are solid, sloped, one-way or harmful. Keeping collision apart from the visuals lets you redecorate a level without breaking movement.
**Usage:** "You fall through that floor because someone repainted it on the visual layer and never added collision."
**Related:** tilemap, collision layer, one-way platform
**Plain:** Some squares of the map are marked as solid, so characters bump into them or stand on them. Others are just scenery.
**Simple:** On a stage set, some crates are real wood you can stand on and others are only painted on the backdrop.

### coin pickup (collectible counter)
**Meaning:** A common first feature: an item with a trigger area that, on touching the player, adds to a score, plays a sound and removes itself. The counter is stored in one place and the on-screen label updates from it.
**Usage:** "The coin counts twice because the trigger fires again before the coin is destroyed, disable its collider first."
**Related:** trigger volume, signal, HUD
**Plain:** You touch a coin, it disappears with a sound and your number at the top of the screen goes up.
**Simple:** Like picking up a token and dropping it in a jar: it leaves the floor and the jar's count rises by one.

### pixel jitter (sprite shimmering)
**Meaning:** Sprites in pixel art appearing to wobble, change width or crawl while moving, because their positions or scale don't line up with the pixel grid. Common remedies are snapping what is drawn to whole pixels and scaling by integers only.
**Usage:** "The character's outline flickers while walking, snap the sprite to the grid but keep the real position as a float."
**Related:** pixel perfect camera, integer scaling, sub-pixel jitter
**Plain:** The little pictures seem to tremble as they move, because they land between the dots they are drawn with.
**Simple:** Placing square bricks on a baseplate: a brick can't sit half a stud over, so it hops to one side or the other.

### rotoscoping
**Meaning:** Animating by tracing over filmed footage frame by frame, which gives 2D characters lifelike weight and timing. Game artists often reduce the frame count and push key poses afterwards, since traced motion can feel floaty in play.
**Usage:** "We filmed the sword swing in the parking lot and rotoscoped it into eight sprite frames."
**Related:** reference footage, sprite animation, keyframe
**Plain:** An artist draws over a video of a real person, one picture at a time, so the drawing moves like the person did.
**Simple:** Like tracing a photo through thin paper, done again for every moment of a jump.

### outline sprites (selective outlining)
**Meaning:** Giving a sprite an edge line so it reads clearly against the background. Selective outlining varies the line's color or drops it where light hits, instead of using one solid black border, which keeps shapes readable but softer.
**Usage:** "The goblin vanishes into the forest tiles, give it a dark outline and lighten it on the side facing the sun."
**Related:** silhouette, pixel art, readability
**Plain:** A border drawn around a character so you can spot it quickly. Smart outlines are darker in some places and lighter or missing in others.
**Simple:** A coloring book figure stands out because of its lines, even on a busy page.

### dithering in pixel art
**Meaning:** Alternating pixels of two colors in a checker or other pattern so the eye blends them into an in-between shade. It stretches a small palette and adds texture, but can look noisy on moving sprites or after non-integer scaling.
**Usage:** "Use a bit of dithering for the sky gradient, but keep it off the character."
**Related:** color palette, 1-bit art, color banding
**Plain:** Mixing dots of two colors so that from a distance you seem to see a third one.
**Simple:** Sprinkle black and white grains closely together and from across the room the patch looks gray.

### infinite scrolling background
**Meaning:** A backdrop that seems endless because a tileable image is repeated, either by moving two or more copies and wrapping the one that leaves the screen, or by shifting the texture's coordinates. The left and right edges must match to hide the seam.
**Usage:** "There's a gap in the sky every few seconds, the second copy is placed one pixel too far."
**Related:** parallax scrolling, texture wrapping, endless runner
**Plain:** One picture is reused again and again so the scenery never seems to stop.
**Simple:** Like the loop of painted hills rolling behind an actor who pretends to ride a horse.

### chunk spawning in runners (segment spawning)
**Meaning:** Building an endless runner's course by placing prebuilt level segments ahead of the player and removing or reusing those left behind. Segments are picked at random within rules for difficulty and for entrances and exits that connect fairly.
**Usage:** "Don't let two gap segments spawn back to back, tag them and filter the random pick."
**Related:** endless runner, object pooling, procedural generation
**Plain:** The game keeps adding ready-made pieces of track in front of you and clears away the ones behind.
**Simple:** Laying toy train track ahead of a moving train by lifting pieces it has already passed.

### bullet pattern spawner
**Meaning:** A component that fires many projectiles according to rules for angle, speed, count and timing, producing rings, spirals, fans or waves. Designers tune these values as data, and the bullets are usually pooled because hundreds can be on screen.
**Usage:** "Give the spawner a rotation per shot and you get the spiral for free."
**Related:** object pooling, bullet hell, emitter
**Plain:** A part of the game that shoots lots of bullets in shapes, such as circles or swirls, that you have to weave through.
**Simple:** A spinning lawn sprinkler: turn it while it sprays and the drops form curving arms.

### 2D camera follow
**Meaning:** Logic that moves a 2D game's camera with the player, usually with smoothing, a dead zone where small movements are ignored, some look-ahead in the direction of travel, and limits so it never shows outside the level.
**Usage:** "The camera follow is too stiff, add a small dead zone so every hop doesn't shake the screen."
**Related:** camera dead zone, camera smoothing, pixel perfect camera
**Plain:** The view travels along with your character so you can see where you're going.
**Simple:** A person filming a running dog lets it move a little in the frame before swinging the camera after it.

### point filtering (nearest neighbor for pixel art)
**Meaning:** A texture sampling mode that takes the color of the closest pixel instead of blending neighbors. It keeps enlarged pixel art sharp and blocky, and is usually set per texture or as a project default.
**Usage:** "Switch the sprite import to point filtering, bilinear is smearing the edges."
**Related:** bilinear filtering, integer scaling, blurry pixel art
**Plain:** A setting that tells the game to enlarge pictures as crisp squares and not to smooth them.
**Simple:** Copying graph paper art bigger by making each square larger, with no soft shading added between squares.

### blurry pixel art (filtering and compression)
**Meaning:** A common import problem where sprites look soft or discolored, usually because of smooth texture filtering, lossy texture compression, mipmaps, downscaling on import or non-integer screen scaling. Each has its own setting to check.
**Usage:** "If the pixel art is blurry, check filter mode first, then compression, then the window scale."
**Related:** point filtering, texture compression, integer scaling
**Plain:** The crisp little squares come out fuzzy because the program tries to smooth or shrink the picture to save space.
**Simple:** Like a saved-and-resaved photo of a crossword: the sharp lines turn smudgy.

### sprite padding (extrude edges)
**Meaning:** Empty space between images in an atlas, often with each image's border pixels copied outward, so sampling near an edge doesn't pick up a neighbor. It prevents thin lines and color bleeding between tiles, especially when the camera moves or zooms.
**Usage:** "Those flickering seams between floor tiles go away if you extrude the tile edges by a pixel or two."
**Related:** texture atlas, texture bleeding, tilemap
**Plain:** A little extra margin around each small picture so the game doesn't accidentally grab a sliver of the one next to it.
**Simple:** Painting slightly past the masking tape, so no bare stripe shows when the edge is a hair off.

### collision shape for sprites (feet hitbox)
**Meaning:** The physics shape attached to a sprite, usually much simpler and smaller than the picture. In top-down games a box or capsule around the feet collides with walls, while a separate larger area receives hits.
**Usage:** "The hero gets stuck on the doorway because the collider covers the whole sprite, shrink it to the feet."
**Related:** hitbox, hurtbox, Y-sorting
**Plain:** The invisible shape that actually bumps into things. It is often only part of the character you see.
**Simple:** A tall hat can pass through a hanging branch in the game, because only the shoes are checked against the scenery.

### bitmask autotiling (47-tile blob, 16-tile set)
**Meaning:** Picking a tile's picture automatically by encoding which neighbors share its terrain as bits of a number. Checking four sides gives 16 variants. Also checking corners, where they matter, gives the 47-tile blob set.
**Usage:** "Paint the terrain as one type and let the bitmask pick edges and corners."
**Related:** autotiling, tilemap, dual-grid tilemap
**Plain:** The map editor looks at what is next to each square and chooses the matching edge or corner picture by itself.
**Simple:** Like a jigsaw helper that sees which sides of a gap have neighbors and hands you the one piece that fits.

### dual-grid tilemap
**Meaning:** A technique with two grids offset by half a tile: one stores the terrain type of each cell, the other draws tiles that each look at the four cells they overlap. Two terrains then need only 16 tiles, often fewer with rotation.
**Usage:** "We switched to a dual-grid setup, so the artist draws 16 tiles instead of 47."
**Related:** bitmask autotiling, tilemap, autotiling
**Plain:** A trick where the pictures are placed shifted half a square from the map data, which makes smooth borders with far fewer drawings.
**Simple:** Laying a rug over the point where four floor squares meet, so its pattern only depends on those four.

### isometric sorting (depth by y position)
**Meaning:** Ordering objects in an isometric view so nearer ones cover farther ones. Screen height works for flat ground and small objects, but tall, wide or stacked pieces need sorting by grid position and height, or splitting into parts.
**Usage:** "The long table sorts wrong when you walk past it, split it into one sprite per tile."
**Related:** isometric projection, Y-sorting, draw order
**Plain:** In a slanted top view, the game must work out what is in front of what, or characters appear on top of walls they stand behind.
**Simple:** Stacking paper cutouts on a desk: you must lay the farthest one down first and the nearest one last.

### fake height in top-down games (z-axis jump)
**Meaning:** Simulating jumps and thrown objects in a flat game by keeping a separate height value. The sprite is drawn shifted upward by that height while its shadow and collision position stay on the ground, and gravity acts only on the height.
**Usage:** "Give the grenade a fake z value and let the shadow show where it will land."
**Related:** top-down game, drop shadow, Y-sorting
**Plain:** The game pretends something is in the air by drawing it higher while its shadow stays on the floor.
**Simple:** Toss a ball over a sunny floor: the gap between ball and shadow tells you how high it is.

### HD-2D (sprites in 3D scenes)
**Meaning:** A visual style that places pixel art characters in 3D environments with modern lighting, depth of field and particle effects. Sprites typically face the camera, and much of the work goes into making their lighting and shadows match the scene.
**Usage:** "For an HD-2D look, the sprites need to cast shadows or they seem pasted on."
**Related:** billboard, pixel art, depth of field
**Plain:** Old-style blocky characters walking through a three-dimensional world with rich light and blur effects.
**Simple:** Flat paper figures placed in a detailed miniature model and photographed with a real lamp.

### sub-pixel jitter (camera pixel snapping)
**Meaning:** Shaking that appears when a low-resolution camera and moving objects round their fractional positions to whole pixels at different moments. Typical fixes snap the camera and sprites consistently, or render with an offset and shift the final upscaled image smoothly.
**Usage:** "The player buzzes only while the camera eases in, the camera and sprite are rounding out of step."
**Related:** pixel jitter, pixel perfect camera, 2D camera follow
**Plain:** The view and the character each round their position a little differently, so the character seems to twitch.
**Simple:** Two people walking side by side but stepping only on whole floor tiles, out of rhythm, seem to jerk back and forth.

### destructible tiles
**Meaning:** Map tiles that can be damaged or removed during play. Breaking one means updating the tilemap, its collision and neighboring edge pictures, spawning debris, and remembering the change if the level is saved.
**Usage:** "Destructible tiles are easy, the pain is rebuilding the collision and saving which bricks are gone."
**Related:** tilemap, collision tiles, bitmask autotiling
**Plain:** Blocks in the map that you can smash or dig away, after which you can walk where they were.
**Simple:** Pulling a brick out of a toy wall: a hole appears, and the bricks beside it now show a bare side.

### pre-rendered sprites (3D to 2D sprites)
**Meaning:** Sprites made by rendering a 3D model from fixed angles, one image per animation frame and direction. The game draws them as ordinary 2D, getting consistent 3D-looking detail at the cost of memory and less freedom to change angles.
**Usage:** "Render the troll from eight directions and pack the frames into an atlas."
**Related:** sprite sheet, texture atlas, isometric sorting
**Plain:** A 3D figure is photographed inside the computer from several sides, and the game shows those photos.
**Simple:** Taking pictures of a clay model from eight sides and then flipping between the pictures instead of carrying the clay.

### 1-bit art
**Meaning:** A style that uses only two colors, often but not always black and white. Shape, outlines, patterns and dithering carry all the information, so silhouettes and contrast between foreground and background need extra care.
**Usage:** "In 1-bit the enemies blend into the floor, invert them or add a white border."
**Related:** dithering in pixel art, color palette, silhouette
**Plain:** Pictures made from just two colors. Every dot is either one or the other.
**Simple:** A rubber stamp print: ink or bare paper, and shading has to be faked with lines and dots.
