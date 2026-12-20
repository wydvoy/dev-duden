### playtesting
**Meaning:** Watching people use the build with a question to answer, without helping them, and recording behaviour more than opinions.
**Usage:** "In playtesting seven of nine people missed the door, so it is a lighting problem."
**Related:** play heatmap, first-time user experience, blind review
**Plain:** Watching people use a build of the game with a specific question in mind, without helping them, and noting what they do more than what they say.
**Simple:** You watch a friend play your level silently and notice they walk past the hidden door every time.

### play heatmap (event heatmap)
**Meaning:** A map that colours locations by how often something happened there, such as deaths, clicks or pauses.
**Usage:** "The play heatmap shows 60 percent of deaths at one blind corner."
**Related:** telemetry, playtesting, readability
**Plain:** A map that colours each place by how often something happened there, such as players dying, clicking or stopping.
**Simple:** A map of a level glows bright red at one corner because nearly everyone fell off the ledge there.

### small-object culling (contribution culling)
**Meaning:** Skipping objects whose projected size falls below a pixel threshold, per view and per shadow pass.
**Usage:** "Small-object culling at two pixels removed 4,000 draws from the shadow pass."
**Related:** distance culling, occlusion culling, HLOD
**Plain:** The game skips drawing objects that would appear smaller than a set number of pixels on screen. The check is done separately for each view and for each shadow being drawn.
**Simple:** From far away, a pebble would be smaller than a dot on the screen, so the game just leaves it out.

### GPU timer (timestamp query)
**Meaning:** Timestamps written into the command stream to measure how long GPU passes take, read back some frames later.
**Usage:** "Check the GPU timer per pass, the total alone does not show that fog doubled."
**Related:** profiler capture, frame budget, async compute
**Plain:** Time markers are placed among the graphics chip's (GPU's) instructions to measure how long each drawing stage takes. The results are read back a few frames later.
**Simple:** A stopwatch clicks at the start and end of each step of baking a cake, so you see which step takes longest.

### zero-allocation frame (allocation-free frame)
**Meaning:** A frame that makes no heap allocations in steady state, so the allocator and garbage collector cannot cause spikes.
**Usage:** "The zero-allocation frame test fails the build when the combat loop allocates."
**Related:** object pooling, arena / linear allocator, GC pressure
**Plain:** Once the game is running steadily, each frame grabs no new memory. That way memory bookkeeping and automatic cleanup cannot cause sudden pauses.
**Simple:** A cook preps every bowl before dinner service, so nobody has to stop mid-rush to wash dishes.

### audio LOD (sound level of detail)
**Meaning:** Reducing audio cost with distance or importance, for example fewer layers, simpler spatialisation or lower update rates.
**Usage:** "With audio LOD distant crowds collapse into one loop."
**Related:** voice budgeting, distance attenuation curve, HRTF
**Plain:** Sounds that are far away or less important are made cheaper to play, for example with fewer layers, simpler direction effects or less frequent updates.
**Simple:** Nearby, you hear each fan in a stadium cheering separately; from far away, it becomes one blended roar.

### floating origin (origin rebasing, large-world coordinates)
**Meaning:** Keeping coordinates near zero by shifting the world around the camera or storing positions in higher precision. A 32-bit float steps by about one millimetre beyond 8 km.
**Usage:** "Vertices jitter 20 km out, so we need a floating origin or 64-bit positions."
**Related:** floating-point determinism, physics timestep, world streaming
**Plain:** Positions are kept close to zero by shifting the world around the camera, or stored with more precision. Ordinary numbers lose accuracy far from the centre, making objects shake visibly.
**Simple:** A huge map is drawn in pieces, and you always unfold the piece you're standing on to the middle of the table.
