### mesh simplification (decimation)
**Meaning:** Reducing a mesh's triangle count while keeping its shape, usually by collapsing edges in order of the least visible error; the basis of automatic LOD generation.
**Usage:** "Auto-decimate to 50% for LOD1, but lock the silhouette edges or the roofline caves in."
**Related:** LOD, virtualized geometry, silhouette detail

### weighted normals (face-weighted normals)
**Meaning:** Vertex normals weighted toward the largest faces, so flat surfaces stay flat and bevelled edges catch the light, without a baked normal map.
**Usage:** "Weighted normals on the crate give clean flat sides and soft edges with no bake at all."
**Related:** bevelled edges, smoothing groups, normal mapping

### smoothing groups (hard and soft edges)
**Meaning:** Marking which mesh edges shade smoothly and which shade as hard creases, which splits vertex normals at hard edges and must match UV seams for clean normal map bakes.
**Usage:** "Set hard edges where the UVs split, or the bake shows black gradients on every corner."
**Related:** weighted normals, tangent-space normal mapping, MikkTSpace

### kitbashing
**Meaning:** Building new models fast by combining parts from existing kits and libraries, then unifying them with materials and detail.
**Usage:** "Kitbash the generator from the pipe and vent kit, then give it its own trim and decals."
**Related:** modular kit, trim sheet, mesh decals

### modular kit (modular assets)
**Meaning:** A set of pieces built on a shared grid and pivot rules, such as walls, floors and corners, that snap together into many layouts.
**Usage:** "Keep every piece on the 4 m grid with its pivot in the corner, or the kit won't snap."
**Related:** kitbashing, level instance, texel density

### trim sheet
**Meaning:** A texture of tileable horizontal strips, such as edges, panels or mouldings, that many meshes map their UVs onto, giving high detail at low texture cost.
**Usage:** "Map the door frame to the metal trim sheet instead of giving it a unique 2K texture."
**Related:** tileable texture, texture atlas, mesh decals

### tileable texture (seamless texture)
**Meaning:** A texture whose edges match so it repeats without visible seams, used for large surfaces, often with anti-tiling to hide the repetition.
**Usage:** "The concrete tiles every 2 m and you can see the pattern; mix in a detail map and some decals."
**Related:** texture bombing, trim sheet, detail map

### curvature map
**Meaning:** A baked texture marking convex edges and concave cavities, used as a mask for edge wear, dirt and highlights.
**Usage:** "Drive the edge wear from the curvature map so paint chips only on exposed corners."
**Related:** edge wear, grime mask, ambient occlusion

### set dressing
**Meaning:** Placing props and small details in a built space so it looks used and lived in and supports the story and gameplay, after the main layout is done.
**Usage:** "The barracks are blocked out; set dressing should show who slept here and how they left."
**Related:** environmental storytelling, clutter, kitbashing

### composition (visual composition)
**Meaning:** Arranging shapes, light, colour and empty space in a view so the eye goes where the designer wants and the scene reads at a glance.
**Usage:** "From the cliff entrance the composition pulls you right, but the objective is on the left."
**Related:** leading lines, value hierarchy, silhouette readability

### leading lines
**Meaning:** Lines in the scene, such as roads, rivers, cables or light edges, that pull the player's eye and steps toward a goal.
**Usage:** "Use the broken wall as a leading line toward the tower so players don't need a waypoint."
**Related:** composition, readability, value hierarchy

### value hierarchy (value structure)
**Meaning:** Arranging light and dark values so the most important element has the strongest contrast and the rest steps back, checked by viewing the scene in greyscale.
**Usage:** "In greyscale the pickups vanish into the floor; they need a value step above everything around them."
**Related:** composition, silhouette readability, readability

### color script (colour script)
**Meaning:** A planned sequence of colour moods across a game or level, often as a strip of small paintings, so palette and lighting carry the emotional arc.
**Usage:** "The colour script goes warm in the village and drains to grey-green in the swamp; the lighting should follow it."
**Related:** composition, colour grading LUT, time-of-day lighting

### silhouette readability
**Meaning:** How well a character, enemy or object is recognised from its outline alone, at gameplay distance and in motion.
**Usage:** "Fill the enemies in solid black; if you can't tell the sniper from the grunt, the silhouettes need work."
**Related:** readability, rim light, value hierarchy

### scale reference (human scale)
**Meaning:** Familiar objects such as doors, stairs, railings or people placed in a scene so the player can judge size and distance.
**Usage:** "The canyon looks tiny until you put a rope bridge with a person on it for scale."
**Related:** composition, modular kit, set dressing

### clutter (prop density)
**Meaning:** Small props that fill a space; enough makes it feel real, too much hides paths and pickups and costs draw calls.
**Usage:** "Clear the clutter off the walking line; players keep snagging on the crates."
**Related:** set dressing, readability, draw call batching
