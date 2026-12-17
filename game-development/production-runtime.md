### playtesting
**Meaning:** Watching people use the build with a question to answer, without helping them, and recording behaviour more than opinions.
**Usage:** "In playtesting seven of nine people missed the door, so it is a lighting problem."
**Related:** play heatmap, first-time user experience, blind review

### play heatmap (event heatmap)
**Meaning:** A map that colours locations by how often something happened there, such as deaths, clicks or pauses.
**Usage:** "The play heatmap shows 60 percent of deaths at one blind corner."
**Related:** telemetry, playtesting, readability

### small-object culling (contribution culling)
**Meaning:** Skipping objects whose projected size falls below a pixel threshold, per view and per shadow pass.
**Usage:** "Small-object culling at two pixels removed 4,000 draws from the shadow pass."
**Related:** distance culling, occlusion culling, HLOD

### GPU timer (timestamp query)
**Meaning:** Timestamps written into the command stream to measure how long GPU passes take, read back some frames later.
**Usage:** "Check the GPU timer per pass, the total alone does not show that fog doubled."
**Related:** profiler capture, frame budget, async compute

### zero-allocation frame (allocation-free frame)
**Meaning:** A frame that makes no heap allocations in steady state, so the allocator and garbage collector cannot cause spikes.
**Usage:** "The zero-allocation frame test fails the build when the combat loop allocates."
**Related:** object pooling, arena / linear allocator, GC pressure

### audio LOD (sound level of detail)
**Meaning:** Reducing audio cost with distance or importance, for example fewer layers, simpler spatialisation or lower update rates.
**Usage:** "With audio LOD distant crowds collapse into one loop."
**Related:** voice budgeting, distance attenuation curve, HRTF

### floating origin (origin rebasing, large-world coordinates)
**Meaning:** Keeping coordinates near zero by shifting the world around the camera or storing positions in higher precision. A 32-bit float steps by about one millimetre beyond 8 km.
**Usage:** "Vertices jitter 20 km out, so we need a floating origin or 64-bit positions."
**Related:** floating-point determinism, physics timestep, world streaming
