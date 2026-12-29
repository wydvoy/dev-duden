### mesh simplification (decimation)
**Meaning:** Reducing a mesh's triangle count while keeping its shape, usually by collapsing edges in order of the least visible error; the basis of automatic LOD generation.
**Usage:** "Auto-decimate to 50% for LOD1, but lock the silhouette edges or the roofline caves in."
**Related:** LOD, virtualized geometry, silhouette detail
**Plain:** A 3D shape is made from many small triangles. Simplification removes triangles while keeping the shape, merging first where the change is least visible, to make cheaper far-away versions.
**Simple:** A detailed statue made of 10,000 tiny pieces gets rebuilt with 2,000 pieces. From across the room it looks the same.

### weighted normals (face-weighted normals)
**Meaning:** Vertex normals weighted toward the largest faces, so flat surfaces stay flat and bevelled edges catch the light, without a baked normal map.
**Usage:** "Weighted normals on the crate give clean flat sides and soft edges with no bake at all."
**Related:** bevelled edges, smoothing groups, normal mapping
**Plain:** Each corner point of a 3D model takes its lighting direction mostly from the largest surface touching it, so flat sides stay flat and rounded edges catch light, with no baked extra image.
**Simple:** A game crate's flat sides look perfectly flat, while its slightly rounded corners catch a thin line of light.

### smoothing groups (hard and soft edges)
**Meaning:** Marking which mesh edges shade smoothly and which shade as hard creases, which splits vertex normals at hard edges and must match UV seams for clean normal map bakes.
**Usage:** "Set hard edges where the UVs split, or the bake shows black gradients on every corner."
**Related:** weighted normals, tangent-space normal mapping, MikkTSpace
**Plain:** Artists mark which edges of a 3D model shade smoothly and which shade as sharp creases. Sharp edges should sit where the model's flattened texture layout is cut, or baked lighting looks smeared.
**Simple:** A dice model: the artist marks its twelve edges as sharp creases, so each face shades cleanly instead of blurring into a soft ball.

### kitbashing
**Meaning:** Building new models fast by combining parts from existing kits and libraries, then unifying them with materials and detail.
**Usage:** "Kitbash the generator from the pipe and vent kit, then give it its own trim and decals."
**Related:** modular kit, trim sheet, mesh decals
**Plain:** Artists build a new 3D model quickly by combining parts from existing collections, then give it matching materials and details so it looks like one object.
**Simple:** Like building a spaceship from leftover pieces of several toy sets, then painting it all one colour so it looks designed together.

### modular kit (modular assets)
**Meaning:** A set of pieces built on a shared grid and pivot rules, such as walls, floors and corners, that snap together into many layouts.
**Usage:** "Keep every piece on the 4 m grid with its pivot in the corner, or the kit won't snap."
**Related:** kitbashing, level instance, texel density
**Plain:** A set of 3D pieces like walls, floors and corners, all made to the same grid size with matching anchor points, so they snap together into many different layouts.
**Simple:** Like building blocks: every wall piece is the same width, so you can click them together into a hallway, a room or a maze.

### trim sheet
**Meaning:** A texture of tileable horizontal strips, such as edges, panels or mouldings, that many meshes map their UVs onto, giving high detail at low texture cost.
**Usage:** "Map the door frame to the metal trim sheet instead of giving it a unique 2K texture."
**Related:** tileable texture, texture atlas, mesh decals
**Plain:** One image holds horizontal strips of detail like edges, panels or trim. Many objects reuse those strips, so they look detailed while the game stores only one small image.
**Simple:** Ten different doors all borrow the same strip of painted metal edging from one shared picture, instead of each getting its own.

### tileable texture (seamless texture)
**Meaning:** A texture whose edges match so it repeats without visible seams, used for large surfaces, often with anti-tiling to hide the repetition.
**Usage:** "The concrete tiles every 2 m and you can see the pattern; mix in a detail map and some decals."
**Related:** texture bombing, trim sheet, detail map
**Plain:** A surface image whose edges match up, so it can repeat across a large area with no visible lines. Extra tricks often hide the repeating pattern.
**Simple:** Like bathroom wallpaper: each roll lines up perfectly with the next, so the wall looks like one continuous pattern.

### curvature map
**Meaning:** A baked texture marking convex edges and concave cavities, used as a mask for edge wear, dirt and highlights.
**Usage:** "Drive the edge wear from the curvature map so paint chips only on exposed corners."
**Related:** edge wear, grime mask, ambient occlusion
**Plain:** A precomputed image that marks the sticking-out edges and sunken crevices of a model. Artists use it to place wear, dirt and highlights in the right spots.
**Simple:** A painted toy robot: paint scrapes off only its sharp corners, while dust collects in the grooves between its parts.

### set dressing
**Meaning:** Placing props and small details in a built space so it looks used and lived in and supports the story and gameplay, after the main layout is done.
**Usage:** "The barracks are blocked out; set dressing should show who slept here and how they left."
**Related:** environmental storytelling, clutter, kitbashing
**Plain:** After a space's main layout is built, artists place small objects and details so it looks lived in and helps tell its story and guide play.
**Simple:** An empty bedroom gets an unmade bed, a half-eaten sandwich and a backpack by the door. Now someone clearly just left in a hurry.

### composition (visual composition)
**Meaning:** Arranging shapes, light, colour and empty space in a view so the eye goes where the designer wants and the scene reads at a glance.
**Usage:** "From the cliff entrance the composition pulls you right, but the objective is on the left."
**Related:** leading lines, value hierarchy, silhouette readability
**Plain:** Arranging shapes, light, colour and empty space in a view so the viewer's eye goes where the designer wants and the scene is understood at a glance.
**Simple:** A dark forest scene with one glowing cabin window. Your eye jumps straight to the window before anything else.

### leading lines
**Meaning:** Lines in the scene, such as roads, rivers, cables or light edges, that pull the player's eye and steps toward a goal.
**Usage:** "Use the broken wall as a leading line toward the tower so players don't need a waypoint."
**Related:** composition, readability, value hierarchy
**Plain:** Lines in a scene, such as roads, rivers, cables or edges of light, that draw the player's eye and steps toward a goal.
**Simple:** A winding river path leads straight to a castle on the hill, and players follow it without any arrow on the map.

### value hierarchy (value structure)
**Meaning:** Arranging light and dark values so the most important element has the strongest contrast and the rest steps back, checked by viewing the scene in greyscale.
**Usage:** "In greyscale the pickups vanish into the floor; they need a value step above everything around them."
**Related:** composition, silhouette readability, readability
**Plain:** Arranging lights and darks so the most important thing has the strongest contrast and the rest fades back. Artists check it by viewing the scene in black and white only.
**Simple:** In a black-and-white photo of the level, a bright coin stands out sharply against the dark floor around it.

### color script (colour script)
**Meaning:** A planned sequence of colour moods across a game or level, often as a strip of small paintings, so palette and lighting carry the emotional arc.
**Usage:** "The colour script goes warm in the village and drains to grey-green in the swamp; the lighting should follow it."
**Related:** composition, colour grading LUT, time-of-day lighting
**Plain:** A planned order of colour moods across a game or level, often painted as a strip of small pictures, so colours and lighting follow the story's emotions.
**Simple:** A comic page goes from sunny yellows in the happy village to gloomy greens and greys as heroes enter the swamp.

### silhouette readability
**Meaning:** How well a character, enemy or object is recognised from its outline alone, at gameplay distance and in motion.
**Usage:** "Fill the enemies in solid black; if you can't tell the sniper from the grunt, the silhouettes need work."
**Related:** readability, rim light, value hierarchy
**Plain:** How easily you can recognise a character, enemy or object from its outline alone, from a typical play distance and while it moves.
**Simple:** Colour every enemy solid black. If you can still tell the archer from the giant by shape alone, they're easy to read.

### scale reference (human scale)
**Meaning:** Familiar objects such as doors, stairs, railings or people placed in a scene so the player can judge size and distance.
**Usage:** "The canyon looks tiny until you put a rope bridge with a person on it for scale."
**Related:** composition, modular kit, set dressing
**Plain:** Familiar objects like doors, stairs, railings or people placed in a scene so the player can judge how big and how far away things are.
**Simple:** A canyon looks small until a tiny person walks across a rope bridge over it. Suddenly it feels enormous.

### clutter (prop density)
**Meaning:** Small props that fill a space; enough makes it feel real, too much hides paths and pickups and costs draw calls.
**Usage:** "Clear the clutter off the walking line; players keep snagging on the crates."
**Related:** set dressing, readability, draw call batching
**Plain:** Small objects that fill a space. Some makes it feel real, but too many hide paths and items and make the game slower to draw.
**Simple:** A storeroom stuffed with boxes feels real, but the key you need is hidden behind them and you keep bumping into crates.

### high-poly and low-poly (polycount)
**Meaning:** A high-poly model is a detailed sculpt with millions of polygons used as a source; a low-poly model is the optimised, game-ready mesh. Polycount is the triangle budget an asset is allowed for its role and platform.
**Usage:** "Keep the hero prop under 15k triangles and bake the bevels from the high-poly."
**Related:** texture baking, LOD (level-of-detail), retopology, normal map
**Plain:** High-poly means a very detailed 3D model with lots of tiny surfaces; low-poly is a simpler version light enough for a game to run smoothly.
**Simple:** Like a marble statue next to a cardboard cut-out with a photo of the statue printed on it.

### texture baking (normal map baking, high-to-low bake)
**Meaning:** Projecting detail from a high-poly mesh onto the UVs of a low-poly mesh to generate textures such as normal, ambient occlusion and curvature maps, so the simple mesh looks detailed when lit.
**Usage:** "The bake has artifacts at the hard edges; split the UVs there and increase the cage."
**Related:** high-poly and low-poly, UV mapping, normal map, ambient occlusion
**Plain:** Copying the fine detail of a complex 3D model into image files that are wrapped onto a simpler model, so it looks detailed but runs fast.
**Simple:** Like taking a rubbing of a coin onto paper and gluing it to a smooth disc.

### UV mapping (UV unwrapping, UV coordinates)
**Meaning:** Unfolding a 3D mesh's surface into a flat 2D layout so each vertex gets U and V texture coordinates telling the renderer which part of an image covers it. Seams, stretching and texel density are the main concerns.
**Usage:** "The UV seams are on the face; move them behind the hairline."
**Related:** texture baking, texel density, texture atlas, high-poly and low-poly
**Plain:** Unfolding a 3D object's surface flat so a 2D picture can be painted onto it and wrapped back around.
**Simple:** Like peeling an orange in one piece, laying the peel flat, drawing on it, then putting it back.

### retopology (retopo)
**Meaning:** Rebuilding a clean, lower-polygon mesh over a high-resolution sculpt or scan, with good edge flow for deformation and UVs, so detail can be baked into normal maps for real-time use.
**Usage:** "Sculpt is done; retopo it to under 20k tris and bake the normals from the high poly."
**Related:** model topology (edge loops, edge flow), normal map baking, high poly and low poly, UV unwrapping
**Plain:** Redrawing a very detailed 3D model as a simpler one with neat, even shapes, so it runs fast in a game but still looks detailed.
**Simple:** Like tracing a detailed drawing with a few clean lines, then painting the fine details back on.

### model topology (edge loops, edge flow)
**Meaning:** The arrangement of vertices, edges and faces in a mesh; good topology uses mostly quads and edge loops that follow form and muscle lines so the model shades cleanly, deforms well when animated and is easy to edit.
**Usage:** "Add two more edge loops around the elbow, the topology collapses when the arm bends."
**Related:** retopology (retopo), skinning, polygon mesh, smoothing groups (hard and soft edges)
**Plain:** How the tiny flat pieces that make up a 3D model are laid out. A tidy layout bends and looks smooth when the character moves.
**Simple:** Like the seams on clothing: well-placed seams let a sleeve bend at the elbow without bunching.

### shape language
**Meaning:** Using basic shapes to express character: circles tend to feel friendly, squares stable and triangles dangerous or fast. Applied consistently, it separates factions, enemies and places at a glance.
**Usage:** "The healers are all circles, so why does this one have spikes? It breaks our shape language."
**Related:** silhouette readability, art bible, concept art, enemy archetypes
**Plain:** Choosing round, square or pointed shapes on purpose to make things feel friendly, solid or dangerous.
**Simple:** Think of a teddy bear and a shark: soft circles say hug me, sharp triangles say keep away.

### hero asset (hero prop)
**Meaning:** An object that players see up close or that matters to the story, and which therefore gets far more polygons, texture space and time than background items. Naming hero assets early protects the art budget.
**Usage:** "The locket is a hero asset, so it gets its own 2K texture; the plates share an atlas."
**Related:** art budget, set dressing, key art, texel density
**Plain:** An especially important object in a game that gets extra care and detail.
**Simple:** Like the wedding cake at a party: it gets three days of work while the crisps go in a bowl.

### roughness breakup (roughness variation)
**Meaning:** Uneven shininess painted into a surface, such as smudges, wear and damp spots, instead of a single roughness value. It is often what makes a material look real, because highlights change as the camera moves.
**Usage:** "The metal looks like plastic because there's no roughness breakup; add fingerprints and wipe marks."
**Related:** roughness map, edge wear, grime mask, metalness / roughness workflow
**Plain:** Making a surface shinier in some spots and duller in others, as real things are.
**Simple:** Like a phone screen held to the light: the glass is one piece, but the fingerprints give it away.

### foliage card (leaf card, alpha card)
**Meaning:** A flat piece of geometry with a cut-out texture of leaves or grass, arranged in groups to fake dense vegetation cheaply. Large empty areas around the leaves waste fill rate, so cards are cut close to the shape.
**Usage:** "Trim the foliage cards tighter; half the overdraw is empty pixels."
**Related:** alpha testing, quad overdraw, hair cards, foliage translucency
**Plain:** A flat picture of leaves on a simple shape, used many times to make a full bush.
**Simple:** Like a stage forest of painted cardboard trees that looks thick from the seats.

### matte painting and backdrop (distant vista art)
**Meaning:** A painted or composited image, or a set of simple distant meshes, showing scenery the player can never reach. It adds scale at low cost, but must match the game's fog, light direction and horizon.
**Usage:** "The backdrop mountains are lit from the left and our sun is on the right."
**Related:** vista, sky dome, draw distance, aerial perspective
**Plain:** A picture of far-off scenery placed behind the playable world.
**Simple:** Like the painted harbour behind a theatre stage: nobody can sail there, but the town feels real.

### per-instance variation (color variation, instance random)
**Meaning:** Small random differences in colour, size, rotation or wear between copies of the same object, driven by instance data or world position. It breaks up repetition without extra textures or materials.
**Usage:** "Add per-instance hue variation to the roof tiles, because the whole village looks stamped."
**Related:** GPU instancing, detail normal and macro variation, procedural scattering, vertex colors
**Plain:** Giving each copy of an object a slightly different look so that it doesn't seem copied.
**Simple:** Like a tray of homemade biscuits: one recipe, but no two are exactly the same brown.
