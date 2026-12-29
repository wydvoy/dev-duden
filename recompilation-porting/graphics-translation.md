# Graphics Translation

Terms for moving rendering between graphics APIs, shader models, and fixed-function hardware.

### API translation layer (graphics translation layer)
**Meaning:** A runtime or compile-time layer that intercepts calls to one graphics API and reissues them in another. Fidelity, state tracking and performance all live in this layer.
**Usage:** "The API translation layer replays the guest draw calls into host Vulkan commands."
**Related:** shader translation, render state mapping, graphics driver shim, D3D to Vulkan
**Plain:** A layer that catches a program's requests to one graphics system and re-sends them in the language of another, either while running or ahead of time. Accuracy, tracking settings and speed are all decided here.
**Simple:** An interpreter hears a guest ordering food in French and repeats each order to the kitchen in English.

### D3D to Vulkan translation (Direct3D to Vulkan mapping)
**Meaning:** Conceptual and practical mapping between Direct3D-style immediate APIs and explicit APIs such as Vulkan. Resource lifetimes and explicit synchronisation are the hard gap.
**Usage:** "D3D to Vulkan translation spends most of its code on barrier insertion."
**Related:** API translation layer, explicit versus implicit APIs, resource lifetime mapping
**Plain:** Mapping drawing requests written for Direct3D, a graphics system that handles much automatically, onto Vulkan, where the program must spell everything out. Tracking how long resources live and when work must wait is the hard part.
**Simple:** A guest used to a hotel that cleans automatically moves to a rental where they must schedule every cleaning themselves.

### explicit versus implicit graphics APIs (explicit API gap)
**Meaning:** The difference between APIs where the driver manages memory and synchronisation, and APIs where the application must state them explicitly. Translation must synthesise the explicit parts.
**Usage:** "Explicit versus implicit graphics APIs is why the translator inserts barriers the original never wrote."
**Related:** D3D to Vulkan translation, synchronisation insertion, resource lifetime mapping
**Plain:** Some graphics systems let the graphics driver (the software controlling the graphics card) manage memory and timing; others make the program state them. Translating from the first kind means adding those missing instructions.
**Simple:** At a full-service restaurant the waiter times every course. At a self-serve one you decide when each dish comes, so someone must plan it.

### shader translation (shader recompilation)
**Meaning:** Converting shaders from one shading language or bytecode to another while preserving output. Translation covers semantics, precision and built-in variables.
**Usage:** "Shader translation regenerated the guest vertex shaders as host SPIR-V."
**Related:** shader recompilation, fixed-function to shader conversion, precision mapping
**Plain:** Converting shaders (small programs that decide how pixels and shapes are drawn) from one shader language or format into another while keeping the same output. This covers meaning, number precision and built-in values.
**Simple:** A recipe written in cups is rewritten in grams, so the cake comes out the same in a different kitchen.

### shader recompilation (shader recompile)
**Meaning:** Compiling recovered or translated shader source into the host shader binary format. Recompilation may go through an intermediate language with optimisations.
**Usage:** "Shader recompilation happens at build time so no runtime compiler ships."
**Related:** shader translation, intermediate shader language, offline shader compilation
**Plain:** Turning recovered or translated shader code (small drawing programs) into the format the new machine's graphics card runs. This may pass through an in-between language and include speed-ups along the way.
**Simple:** You rewrite a song's sheet music, then record it onto a format the new music player can actually play.

### intermediate shader language (shader IR)
**Meaning:** A portable shader form between guest bytecode and host binaries, used to retarget efficiently. One lifter plus many backends beats pairwise translators.
**Usage:** "The intermediate shader language let one lifter feed three host backends."
**Related:** shader translation, IR lifter, shader recompilation, backend retargeting
**Plain:** A portable in-between form for shaders (small drawing programs), sitting between the original format and each target machine's format. One converter into it plus one converter out per target beats writing a converter for every pair.
**Simple:** Translators all go through English: anyone can translate into English once, and English gets translated out to every other language.

### fixed-function to shader conversion (fixed pipeline emulation)
**Meaning:** Rebuilding old fixed-function transform and lighting stages as programmable shaders. Emulated stages must reproduce per-vertex and per-fragment quirks.
**Usage:** "Fixed-function to shader conversion turned the light model into a vertex shader."
**Related:** shader translation, render state mapping, legacy lighting model, texture environment
**Plain:** Rebuilding the built-in, non-programmable shape-moving and lighting steps of old graphics cards as programmable shaders (small drawing programs). The rebuilt steps must copy the old hardware's quirks too.
**Simple:** An old camera's built-in sepia filter is recreated as a photo-app filter, matching even its odd faded corners.

### texture environment emulation (texture combiner emulation)
**Meaning:** Reproducing fixed-function texture blending stages with fragment shaders. Stage order and clamping are the usual fidelity losses.
**Usage:** "Texture environment emulation rebuilt the three-stage blend as one fragment program."
**Related:** fixed-function to shader conversion, render state mapping, shader translation
**Plain:** Recreating old graphics cards' fixed picture-blending steps using pixel shaders (small programs that colour each pixel). The order of steps and value limits are where accuracy is usually lost.
**Simple:** Stacking colour cellophane sheets on a lamp in order, then recreating the same blended colour with a single dial on a smart bulb.

### render-state mapping (state translation)
**Meaning:** Translating pipeline state (blend, depth, cull, scissor) between APIs with different state groupings. Unmapped state is the silent visual bug.
**Usage:** "Render-state mapping missed the alpha-test state, so cutout foliage rendered solid."
**Related:** API translation layer, pipeline state object, state cache, fixed-function conversion
**Plain:** Translating drawing settings like blending, depth, hiding back faces and clipping rectangles between graphics systems that group them differently. A setting that gets missed causes quiet visual bugs.
**Simple:** Moving a game scene to a new engine, you forget the see-through setting, so glass windows quietly show up as solid blocks.

### pipeline state object (PSO mapping)
**Meaning:** Baked pipeline state in explicit APIs, versus freely changeable state in implicit ones. Translators prebuild or key PSOs by state combination.
**Usage:** "Pipeline state object creation dominates our first-frame hitch."
**Related:** render-state mapping, explicit versus implicit graphics APIs, state cache
**Plain:** A bundle of drawing settings locked together in advance, required by some graphics systems, while others let settings change freely. Translators build these bundles ahead of time or look them up by setting combination.
**Simple:** Instead of turning each oven knob for every dish, you save one preset per knob combination and pick the matching preset by name.

### state cache (state tracking cache)
**Meaning:** Remembering current pipeline state so the translator only emits changes. Incorrect caches are the top source of phantom visual differences.
**Usage:** "The state cache assumed a default blend state the guest had changed earlier."
**Related:** render-state mapping, dirty state tracking, API translation layer
**Plain:** Remembering the current drawing settings so a translator only sends what changed. If the remembered settings are wrong, mysterious visual differences appear.
**Simple:** You assume the stereo is still at normal volume, but someone changed it earlier, so your next song blasts.

### dirty state tracking (state change tracking)
**Meaning:** Marking which state slots changed since the last draw so only deltas are emitted. Tracking must cover every state the guest API can mutate.
**Usage:** "Dirty state tracking missed the scissor rect changed by an extension call."
**Related:** state cache, render-state mapping, API translation layer
**Plain:** Marking which drawing settings changed since the last draw so only those changes get sent. It must watch every setting the original graphics system can change.
**Simple:** A checklist ticks each room you rearranged, so movers only redo those rooms, but they miss the closet nobody ticked.

### texture format conversion (texture swizzling conversion)
**Meaning:** Re-encoding guest texture pixels and layouts into host-preferred formats. Conversion includes swizzle, tiling and compression differences.
**Usage:** "Texture format conversion blocks on the console's tiled layout."
**Related:** texture swizzle, tiled versus linear textures, compression translation, asset conversion
**Plain:** Re-encoding picture data from the original system into the layout and format the new graphics card prefers. This includes reordered pixels, tile layouts and different compression.
**Simple:** Photos from an old camera are converted so the new phone's gallery can open them, including untangling their odd file order.

### texture swizzle (texture tiling swizzle)
**Meaning:** The hardware-specific permuting of texels inside a texture for efficient sampling. Formats must be untiled before the host GPU can sample them.
**Usage:** "Texture swizzle patterns differ per generation, so the converter parameterises by block size."
**Related:** texture format conversion, tiled versus linear textures, block linear layout, Morton order
**Plain:** A hardware-specific shuffling of the pixels inside a picture so the graphics card can read nearby pixels faster. The pixels must be unshuffled before a different graphics card can use them.
**Simple:** A deck of cards sorted in a dealer's special pattern must be re-sorted into normal order before another dealer can use it.

### tiled versus linear textures (tiled texture layout)
**Meaning:** Tiled textures scatter texels in cache-friendly tiles; linear textures store rows contiguously. Host APIs want one or the other, so ports convert both ways.
**Usage:** "Tiled versus linear textures decided whether we convert at load or at build."
**Related:** texture swizzle, texture format conversion, upload path
**Plain:** Tiled pictures store pixels in small square patches for faster reading; linear pictures store them row by row. Target graphics systems want one or the other, so ports convert in both directions.
**Simple:** A mosaic stored as small square tiles versus a scarf knitted one row at a time. Both show the same picture.

### block linear layout (blocked texture layout)
**Meaning:** A tiled layout grouping texels into blocks tuned for a specific GPU's cache lines. Block shapes vary by hardware generation.
**Usage:** "Block linear layout needs the exact block dimensions per texture dimension."
**Related:** texture swizzle, tiled versus linear textures, texture format conversion
**Plain:** A tiled way of storing picture pixels in blocks shaped to suit one specific graphics card's memory reads. The block shapes change between hardware generations.
**Simple:** Egg cartons hold eggs in a 2-by-6 block for one shop and a 3-by-4 block for another. You must know which to unpack.

### Morton order (Z-order swizzle)
**Meaning:** A bit-interleaving ordering used by some tiled formats to improve locality. De-interleaving recovers linear rows.
**Usage:** "Morton order de-interleaving turned the swizzled atlas back into rows."
**Related:** texture swizzle, block linear layout, texture format conversion
**Plain:** A way of ordering pixels by weaving the bits of the row and column numbers together, keeping nearby pixels close in memory. Unweaving them restores normal rows.
**Simple:** Reading a grid in a zigzag Z pattern, square by square, then rewriting the letters back into plain rows.

### texture compression translation (compressed texture conversion)
**Meaning:** Transcoding between GPU texture compression schemes, or decompressing when no equivalent exists. Transcoding quality and ratios must be revalidated.
**Usage:** "Texture compression translation recompresses to the host block format at build time."
**Related:** texture format conversion, block compression, decompression fallback, asset conversion
**Plain:** Converting picture data from one graphics card's compression scheme to another, or fully unpacking it when no match exists. Quality and size savings must be rechecked afterwards.
**Simple:** Zipped photos from one app get unzipped and rezipped in the style a new app understands, then you check they still look sharp.

### block compression (BCn-style compression)
**Meaning:** Texture compression dividing images into small blocks encoded independently. Guest and host block formats rarely share encodings.
**Usage:** "Block compression ratios differ, so VRAM budgets were recomputed per target."
**Related:** texture compression translation, texture format conversion, VRAM accounting
**Plain:** Shrinking pictures by splitting them into small blocks, each squeezed separately. Different graphics cards rarely use the same block encoding.
**Simple:** A mural is cut into postcard-sized squares and each is described in a short note, but two shops use different note styles.

### coordinate-system differences (coordinate convention mapping)
**Meaning:** Differences in axis handedness, up direction, and forward direction between guest and host conventions. A wrong map mirrors the world.
**Usage:** "Coordinate-system differences flipped the world handedness until the projection matrix compensated."
**Related:** handedness conversion, projection mapping, view matrix conventions
**Plain:** Different systems use different directions for axes and up. Mapping them wrong makes the world look mirrored.
**Simple:** Drawing a house on paper, then flipping it left-right makes it look wrong until you adjust the view.

### handedness conversion (left-handed to right-handed)
**Meaning:** Converting between left-rounded and right-handed coordinate systems, with winding-order consequences. Front-face culling flips when handedness flips.
**Usage:** "Handedness conversion required reversing triangle winding everywhere."
**Related:** coordinate-system differences, winding order, cull mode mapping, projection mapping
**Plain:** Converting between left-handed and right-handed 3D coordinate systems (rules for which way each axis points). Doing so flips which side of a triangle counts as the front, so hidden-face settings must flip too.
**Simple:** You draw a triangle clockwise, then flip your map left to right. It now runs anticlockwise, so what you called its front must be swapped.

### winding order (triangle winding)
**Meaning:** The clockwise or anticlockwise vertex order defining a triangle's front face. Translation must keep culling results identical after any axes flip.
**Usage:** "Winding order was backwards on every mirrored mesh after conversion."
**Related:** handedness conversion, cull mode mapping, coordinate-system differences
**Plain:** The clockwise or anticlockwise order of a triangle's corner points, which decides which side counts as its front. Any axis flip during translation must keep the same faces hidden.
**Simple:** Draw a triangle clockwise on glass. Seen from behind, the same strokes go anticlockwise, so it looks like the back.

### cull mode mapping (backface culling translation)
**Meaning:** Mapping guest face-culling states onto host states after handedness or projection changes. Culled-static geometry reveals wrong mappings first.
**Usage:** "Cull mode mapping had to flip because the clip-space Y axis inverted."
**Related:** winding order, clip-space differences, render-state mapping
**Plain:** Matching the original setting for which triangle faces to skip drawing onto the new system after the coordinate or camera rules change. Wrong mappings show up first as missing or inside-out shapes.
**Simple:** A shop hides the back of each sign. After the signs are turned around, you must change which side counts as back, or the fronts vanish.

### clip-space differences (clip space mapping)
**Meaning:** Differences in normalised device coordinates, especially depth range and Y direction between APIs. Depth range zero-to-one versus minus-one-to-one is the classic.
**Usage:** "Clip-space differences remap depth in the projection matrix."
**Related:** coordinate-system differences, depth range mapping, projection mapping, reversed depth
**Plain:** Graphics systems disagree on the final screen coordinate rules, especially the range used for depth and which way up is. Depth running from zero to one versus minus one to one is the classic case.
**Simple:** Two rulers: one measures zero to ten, the other minus five to five. You must convert before comparing distances.

### depth range mapping (NDC depth range)
**Meaning:** Translating between depth.clip ranges such as 0..1 and -1..1, usually inside the projection matrix. Forgetting it stretches all depth precision.
**Usage:** "Depth range mapping was folded into the projection rewrite."
**Related:** clip-space differences, projection mapping, depth precision, reversed-depth handling
**Plain:** Translating between the depth ranges graphics systems use, such as zero to one versus minus one to one, usually inside the camera's projection maths. Forgetting it stretches and wastes depth accuracy.
**Simple:** Converting a thermometer that reads minus ten to ten into one reading zero to twenty, so every reading still lands right.

### reversed depth handling (reversed-z translation)
**Meaning:** Reproducing legacy reversed-depth tricks on APIs that natively support or forbid them. Precision profiles change completely.
**Usage:** "Reversed depth handling gave distant geometry its precision back."
**Related:** depth range mapping, depth precision, clip-space differences
**Plain:** Recreating an old trick that flips how distance is recorded, so far-away objects keep sharper depth accuracy, on graphics systems that either support or block it. How accuracy is spread changes completely.
**Simple:** A measuring tape with tiny marks near the far end instead of the near end, so distant objects get the finest measurements.

### projection mapping (projection matrix translation)
**Meaning:** Rebuilding guest projection matrices for the host clip and depth conventions. Field of view and near-plane choices must stay equivalent.
**Usage:** "Projection mapping preserved the original near plane because gameplay tuning depended on it."
**Related:** clip-space differences, coordinate-system differences, depth range mapping
**Plain:** Rebuilding the original camera maths (projection matrices, which turn 3D scenes into a flat image) for the new system's screen and depth rules. The field of view and nearest visible distance must stay the same.
**Simple:** Swapping camera lenses but keeping the same zoom and closest focus distance, so the photo looks exactly as before.

### viewport and scissor mapping (viewport translation)
**Meaning:** Translating viewport origin, size and scissor rectangles between APIs with opposite Y origins. Off-by-one rows show up as seams.
**Usage:** "Viewport and scissor mapping flipped the origin row to match the host convention."
**Related:** clip-space differences, render-state mapping, coordinate-system differences
**Plain:** Translating the drawing area's position, size and clipping rectangles between graphics systems that start counting rows from opposite edges. Being off by one row shows up as visible lines.
**Simple:** One map counts streets from the top, another from the bottom. Miscount by one and your picture frame hangs a row too low.

### Y-flip handling (vertical flip conversion)
**Meaning:** Flipping image or framebuffer rows where APIs disagree on origin. Texture uploads and readbacks flip in opposite directions.
**Usage:** "Y-flip handling is centralised so screenshots and textures flip exactly once."
**Related:** viewport and scissor mapping, texture upload flip, framebuffer blit
**Plain:** Flipping picture rows upside down where graphics systems disagree on whether the image starts at the top or bottom. Uploading pictures and reading them back need flips in opposite directions.
**Simple:** A printer feeds paper face-down, so everything comes out upside down unless you flip it exactly once before printing.

### framebuffer format mapping (render target format translation)
**Meaning:** Mapping guest colour and depth buffer formats onto host equivalents with matching channels and precision. Alpha semantics differ per format.
**Usage:** "Framebuffer format mapping chose a ten-bit-per-channel target to preserve banding behaviour."
**Related:** texture format conversion, render target, precision mapping, colour format
**Plain:** Matching the original colour and depth image formats to equivalents on the new system, with the same colour channels and precision. Transparency values behave differently between formats.
**Simple:** Moving paint to a new palette, you pick tubes with the same shades and fineness so gradients still look the same.

### colour space translation (colour primaries conversion)
**Meaning:** Converting between colour spaces, including legacy assumptions that framebuffers are already final. Gamma handling hides here.
**Usage:** "Colour space translation caught a double gamma correction in the blit path."
**Related:** gamma handling, sRGB conversion, tone mapping legacy, framebuffer format mapping
**Plain:** Converting between colour systems, including old assumptions that the final image needs no further adjustment. Brightness curve (gamma) mistakes often hide here.
**Simple:** Printing a photo already brightened by the camera, then brightening it again, makes it look washed out.

### gamma handling (gamma correction mapping)
**Meaning:** Reproducing or removing guest gamma assumptions when the host pipeline expects linear or sRGB-correct data. Double correction washes out the image.
**Usage:** "Gamma handling had to be removed from the port because the host pipeline applies it."
**Related:** colour space translation, sRGB conversion, legacy lighting model
**Plain:** Keeping or removing the original program's brightness curve adjustments (gamma) when the new system expects plain or already-standardised colour data. Applying the adjustment twice makes the image look washed out.
**Simple:** A photo app auto-brightens your picture, then you brighten it again manually, and everything turns pale and faded.

### sRGB conversion (sRGB format mapping)
**Meaning:** Treating guest 8-bit textures as sRGB or linear as the original hardware did. Guessing wrong shifts every texture's brightness.
**Usage:** "sRGB conversion flags were wrong on half the UI textures."
**Related:** gamma handling, texture format conversion, colour space translation
**Plain:** Deciding whether the original game's pictures should be treated as using the standard brightness-adjusted colour format (sRGB) or plain values, as the original hardware did. Guessing wrong makes every picture too bright or dark.
**Simple:** Reading a recipe in Fahrenheit as if it were Celsius: everything comes out wrong, though the numbers look fine.

### precision mapping (shader precision translation)
**Meaning:** Mapping guest shader numeric precision (half, float, fixed) onto host precision options. Reduced precision can be a visible feature, not a bug.
**Usage:** "Precision mapping kept the guest's half-precision lighting because banding depended on it."
**Related:** shader translation, floating-point ABI differences, fixed-point emulation
**Plain:** Matching the number precision used in the original shaders (small drawing programs), such as half, full or fixed-step numbers, to options on the new system. Lower precision can be part of the intended look.
**Simple:** An old game's sky shows visible colour stripes, and players love it, so the remake keeps the same rough colour steps.

### fixed-point shader emulation (fixed-point pipeline emulation)
**Meaning:** Reproducing fixed-point arithmetic stages of legacy graphics hardware in shaders. Range and saturation must match the old units.
**Usage:** "Fixed-point shader emulation clamps exactly where the old hardware clamped."
**Related:** precision mapping, fixed-function to shader conversion, saturation mapping
**Plain:** Recreating the fixed-step number maths of old graphics hardware in shaders (small drawing programs). Value ranges and the points where numbers stop growing must match the old chips.
**Simple:** An old car speedometer stops at 120. The new digital dashboard is built to stop at exactly 120 too.

### vertex format translation (vertex layout conversion)
**Meaning:** Rebuilding vertex buffers with the guest's attribute layout for host input declarations. Stride and component types must align.
**Usage:** "Vertex format translation repacked the interleaved guest buffer into planar host streams."
**Related:** API translation layer, buffer layout conversion, attribute mapping
**Plain:** Rebuilding the lists of 3D shape points so their layout matches what the new system's input settings expect. The spacing between points and the kinds of numbers must line up.
**Simple:** Items are packed as name, colour, then size. The new shelf expects each in its own fixed-width slot and order, so you repack them to fit.

### attribute mapping (vertex attribute translation)
**Meaning:** Mapping guest vertex attributes (position, normal, colour, uv sets) onto host shader inputs. Extra uv channels are the usual casualty.
**Usage:** "Attribute mapping dropped the second uv set the lightmap needed."
**Related:** vertex format translation, shader input mapping, buffer layout conversion
**Plain:** Matching each piece of point data in the original, like position, facing direction, colour and picture coordinates, to inputs on the new system's shaders. Extra picture-coordinate sets are what usually gets lost.
**Simple:** Moving furniture to a new house, the second lamp gets left behind, so one room ends up without its extra light.

### index buffer conversion (index format translation)
**Meaning:** Converting guest index buffers between 16-bit and 32-bit element widths. Narrow indices overflow silently on large meshes.
**Usage:** "Index buffer conversion widened indices where the guest used restart values."
**Related:** vertex format translation, buffer layout conversion, large mesh handling
**Plain:** Converting the lists that say which points form each triangle between small (16-bit) and large (32-bit) number sizes. Small numbers quietly wrap around on very large models.
**Simple:** A ticket counter only shows up to 9999. After that it resets to zero, and new tickets clash with old ones.

### deferred versus forward translation (rendering path translation)
**Meaning:** Reproducing a guest forward renderer on a host deferred pipeline, or the reverse. Lighting cost models invert between the two.
**Usage:** "Deferred versus forward translation forced a lighting rewrite, not a shim."
**Related:** API translation layer, lighting model translation, pipeline architecture
**Plain:** Recreating an original renderer that lights each object as it is drawn on a new system that lights the whole screen afterwards, or the reverse. What makes lighting expensive is opposite between the two.
**Simple:** One painter shades each apple as it's painted; another paints everything first, then shades the whole canvas. Switching styles means rethinking every light.

### lighting model translation (lighting emulation)
**Meaning:** Rebuilding guest light evaluation (per-vertex, per-pixel, clustered) in host shaders. Eval frequency is visible in specular highlights.
**Usage:** "Lighting model translation kept per-vertex diffuse because the look depended on it."
**Related:** fixed-function to shader conversion, deferred versus forward translation, legacy lighting model
**Plain:** Rebuilding how the original game calculates light, whether per corner, per pixel or in grouped regions, inside the new system's shaders. How often light is calculated is visible in shiny highlights.
**Simple:** A ball shaded only at a few dots looks soft and blotchy; shaded at every spot it gleams. The remake keeps the blotchy look.

### legacy lighting model (fixed-function lighting)
**Meaning:** The pre-shader lighting equations and light-count limits of older hardware. Ports emulate the look, not just the API.
**Usage:** "The legacy lighting model caps lights per vertex, and the shader honours the cap."
**Related:** lighting model translation, fixed-function to shader conversion, render-state mapping
**Plain:** The built-in lighting formulas and light-count limits of older graphics hardware from before programmable shaders. Ports recreate how it looked, not just the calls used.
**Simple:** An old stage allows only eight spotlights per actor, so the remake's lighting also stops at eight to keep the same look.

### shadow mapping translation (shadow technique conversion)
**Meaning:** Adapting guest shadow techniques (planar blobs, shadow maps, cascades) to host equivalents. Bias conventions differ per API.
**Usage:** "Shadow mapping translation fixed the acne by matching the guest bias scaling."
**Related:** render-state mapping, depth precision, lighting model translation
**Plain:** Shadows from the old game are rebuilt with the new machine's shadow methods. Each graphics system nudges shadows by a different small offset, so that setting must be converted too.
**Simple:** An old game's soft blob under a hero is redrawn on a new console, and speckled dark spots vanish once the offset matches.

### fog emulation (legacy fog translation)
**Meaning:** Rebuilding fixed-function fog in shaders or host fog states. Fog colour and density equations must match per-fragment.
**Usage:** "Fog emulation matched the exp2 density so distant levels faded identically."
**Related:** fixed-function to shader conversion, render-state mapping, colour space translation
**Plain:** Old games could switch on built-in fog with one setting. A port rebuilds that fog in its own drawing code, matching the colour and how fast it thickens for every pixel.
**Simple:** Far-off hills in a remake fade into grey mist exactly as gently as they did on the old cartridge.

### texture upload path (texture staging path)
**Meaning:** The route pixels take from guest layout to host GPU memory, including staging buffers and flips. Upload cost dominates load times on converted formats.
**Usage:** "Texture upload path decompresses on a worker thread to hide the conversion."
**Related:** texture format conversion, staging buffer, asynchronous upload
**Plain:** Pictures for surfaces travel from the old game's layout, through temporary holding memory and any flipping, into the graphics chip's memory. Converting formats on this route often decides how long loading takes.
**Simple:** A wall picture gets unpacked, flipped upright, set on a waiting shelf, then handed to the graphics card before the level appears.

### staging buffer (transfer buffer)
**Meaning:** Host memory used to stage converted data before GPU upload. Size and lifetime rules differ per API.
**Usage:** "Staging buffer reuse cut upload hitches during level loads."
**Related:** texture upload path, texture format conversion, buffer layout conversion
**Plain:** A staging buffer is ordinary memory where converted data waits before it is copied to the graphics chip. Each graphics system has its own rules for its size and how long it lives.
**Simple:** A waiter sets plates on a side counter before carrying the whole tray to the table at once.

### asynchronous upload (async texture upload)
**Meaning:** Uploading textures on a copy queue or worker while rendering continues. Async paths hide conversion cost but complicate lifetime.
**Usage:** "Asynchronous upload hides the swizzle cost behind the loading screen."
**Related:** texture upload path, staging buffer, pipeline parallelism
**Plain:** Surface pictures are sent to the graphics chip in the background while drawing carries on. This hides conversion work, but makes it harder to know when each picture can be safely freed.
**Simple:** While the loading screen spins, helpers quietly unpack and deliver wall pictures, so the level appears without stutter.

### render target aliasing (framebuffer reuse mapping)
**Meaning:** Reusing guest render targets as transient host resources with matching lifetimes. Aliasing rules differ and misuse corrupts frames.
**Usage:** "Render target aliasing in the guest meant two targets shared memory we had to separate."
**Related:** framebuffer format mapping, resource lifetime mapping, transient resources
**Plain:** An old game's offscreen drawing areas are reused as short-lived areas on the new machine, sharing memory only when their lifetimes match. Getting the rules wrong scrambles frames.
**Simple:** Two sketches share one whiteboard: the first is erased before the second starts. Start early, and both drawings smear together.

### resource lifetime mapping (resource ownership translation)
**Meaning:** Mapping guest implicit resource lifetimes onto explicit host create and destroy calls. Leaks and use-after-free both come from this gap.
**Usage:** "Resource lifetime mapping refcounts every guest texture for the explicit host API."
**Related:** explicit versus implicit graphics APIs, API translation layer, synchronisation insertion
**Plain:** Old graphics systems created and freed resources automatically. A port must add explicit create and destroy steps for each, otherwise memory leaks or something gets used after being freed.
**Simple:** A library used to shelve books by itself. Now someone must return each book, or shelves overflow and readers grab already-removed ones.

### synchronisation insertion (barrier insertion)
**Meaning:** Inserting host execution and memory barriers the implicit guest API provided automatically. Missing barriers give intermittent corruption.
**Usage:** "Synchronisation insertion after every render-target write fixed the flicker."
**Related:** resource lifetime mapping, explicit versus implicit graphics APIs, API translation layer
**Plain:** A port adds explicit wait points that the old graphics system handled on its own, so one step finishes writing before the next reads. Missing ones cause occasional glitches.
**Simple:** A painter waits for the wall to dry before hanging a poster. Skip the wait, and the poster sometimes smudges.

### command buffer translation (draw call translation)
**Meaning:** Converting recorded guest draw commands into host command buffers. Translation preserves ordering unless the host allows reordering.
**Usage:** "Command buffer translation kept guest ordering because effects depended on it."
**Related:** API translation layer, draw call batching, synchronisation insertion
**Plain:** A port converts the old game's recorded list of drawing instructions into the new machine's instruction lists. The order stays the same unless the new machine allows reshuffling.
**Simple:** A recipe card from an old cookbook is rewritten for a new oven, every step kept in its original order.

### draw call batching (draw submission batching)
**Meaning:** Merging guest draws into fewer host submissions where state allows. Batching must not change ordering guarantees guests relied on.
**Usage:** "Draw call batching halved CPU submission cost on the translation layer."
**Related:** command buffer translation, state cache, API translation layer
**Plain:** A port merges many small drawing requests into fewer larger ones where settings match. The merge must keep any drawing order the original game depended on.
**Simple:** Instead of mailing fifty postcards one by one, you bundle them into one envelope, still stacked in the same order.

### graphics driver shim (GPU driver compatibility shim)
**Meaning:** A shim presenting a guest-compatible graphics interface over the host driver. Shims absorb format, state and lifetime differences.
**Usage:** "The graphics driver shim is the only place API differences are allowed to live."
**Related:** API translation layer, platform abstraction layer, OS API shim
**Plain:** A thin layer makes the new machine's graphics driver (the software that runs the graphics chip) look like what the old game expects. It handles differences in formats, settings and cleanup.
**Simple:** A travel plug adapter lets your old charger fit a foreign wall socket without changing the charger.

### hardware capability probing (GPU feature detection port)
**Meaning:** Querying host GPU capabilities and degrading guest features to fit. Capability matrices drive per-target shader and format choices.
**Usage:** "Hardware capability probing disabled the guest's layered targets on the low-end host."
**Related:** feature fallback, texture format conversion, shader translation, capability matrix
**Plain:** A port asks the new machine's graphics chip what it can do, then scales back the old game's features to fit. The answers decide which drawing methods and formats each machine gets.
**Simple:** Before a race game starts, it checks your laptop and quietly turns off fancy reflections it cannot handle.

### feature fallback graphics (graphics feature degradation)
**Meaning:** Defined reductions (lower texture precision, fewer lights) when host hardware cannot match guest features. Fallbacks are chosen per target tier.
**Usage:** "Feature fallback graphics dropped per-pixel fog on the weakest target."
**Related:** hardware capability probing, lighting model translation, accuracy budget
**Plain:** When a machine can't match the original's graphics, a port switches to planned, simpler versions, such as fewer lights or blurrier surfaces. Which downgrades apply depends on how strong the machine is.
**Simple:** On an old tablet, a game shows two street lamps instead of ten, but every road still looks right.

### blit translation (framebuffer blit mapping)
**Meaning:** Translating guest-to-guest framebuffer copies, including format conversion and flips. Blits hide half the presentation bugs.
**Usage:** "Blit translation owned the final present flip and format conversion."
**Related:** Y-flip handling, framebuffer format mapping, presentation path
**Plain:** Copies of whole images between offscreen drawing areas are rebuilt on the new machine, including colour-format conversion and flipping upside down. Many display bugs hide in these copies.
**Simple:** A finished picture is photocopied onto a new sheet, flipped right way up, and recoloured to fit the frame.

### presentation path (final present translation)
**Meaning:** The route from the last render target to the display, including vsync, colour conversion and scaling. Presentation differences read as judder or washout.
**Usage:** "Presentation path owns vsync mode and the final colour conversion."
**Related:** blit translation, colour space translation, frame pacing
**Plain:** The finished picture travels from the last drawing area to the screen, through timing to the monitor's refresh, colour conversion and resizing. Differences here show up as stutter or faded colours.
**Simple:** A game looks great inside, but if the final hand-off to your TV is wrong, motion jerks and colours look washed out.

### DXVK
**Meaning:** An open-source translation layer that implements Direct3D 8, 9, 10 and 11 on top of Vulkan, commonly used with Wine and Proton to run Windows games on Linux with good performance.
**Usage:** "Switch the game to DXVK and the stutter from the old D3D path goes away."
**Related:** Wine, Vulkan, Direct3D, compatibility layer
**Plain:** A tool that converts the graphics instructions Windows games use into a different graphics system available on Linux.
**Simple:** Like converting a recipe from cups to grams so a kitchen with only a scale can still cook it.

### emulator upscaling (internal resolution scaling)
**Meaning:** An option in emulators and ports that renders 3D scenes at a multiple of the original console's native resolution, then outputs the sharper image. It improves clarity but can break effects that assumed the original pixel size.
**Usage:** "At 4x internal resolution scaling the bloom effect misaligns, so we fixed the shader to use normalised coordinates."
**Related:** render resolution (internal resolution), widescreen hack, HD texture pack, emulator (embedded sense, e.g. QEMU)
**Plain:** An emulator setting that draws an old game's 3D graphics at a much higher resolution than the original machine could, making it look sharper.
**Simple:** Like redrawing an old cartoon on a bigger canvas so the lines stay crisp on a large modern TV.

### MoltenVK
**Meaning:** An open-source implementation of a large subset of the Vulkan graphics API that runs on Apple's Metal, translating Vulkan calls and SPIR-V shaders. It lets Vulkan applications and translation layers run on macOS and iOS.
**Usage:** "The Mac build uses MoltenVK, so we avoid Vulkan features it cannot map to Metal."
**Related:** Vulkan, Metal (Apple graphics API), SPIRV-Cross, DXVK
**Plain:** A free translation layer that lets programs written for one graphics system, Vulkan, run on Apple devices, which only use Apple's own system, Metal.
**Simple:** Like a plug adapter that lets a European appliance work in an American socket.

### MSL (Metal Shading Language)
**Meaning:** Apple's C++-based language for writing GPU shaders and compute kernels for the Metal API. Ports to Apple platforms translate HLSL or GLSL shaders into MSL, often via SPIR-V tooling or Apple's converters.
**Usage:** "The shader cross-compiler outputs MSL for the iOS build and HLSL for Windows."
**Related:** Metal (Apple graphics API), HLSL (High-Level Shader Language), SPIRV-Cross, Metal Shader Converter
**Plain:** The programming language used to write small graphics programs that run on the graphics chip in Apple devices.
**Simple:** Like a regional dialect: the same lighting recipe must be rewritten in Apple's wording to work on an iPhone.

### SPIRV-Cross
**Meaning:** An open-source tool and library that converts SPIR-V shader bytecode back into high-level shading languages such as GLSL, HLSL and MSL, and reflects shader resources. It is a common step in cross-platform shader pipelines.
**Usage:** "We compile HLSL to SPIR-V once, then SPIRV-Cross emits the MSL and GLSL variants."
**Related:** shader bytecode (DXIL, SPIR-V), glslang, MSL (Metal Shading Language), naga
**Plain:** A free tool that converts graphics programs from a neutral compiled form into the specific languages different systems need, such as Apple's or OpenGL's.
**Simple:** Like turning one picture-only instruction sheet into written manuals in several different languages.

### VKD3D-Proton
**Meaning:** An open-source implementation of Direct3D 12 on top of Vulkan, maintained for Proton, that translates D3D12 calls and DXIL shaders so Windows games run on Linux. It complements DXVK, which covers Direct3D 9 to 11.
**Usage:** "The DX12 path works on the Linux handheld through VKD3D-Proton, but the DX11 path uses DXVK."
**Related:** DXVK, Proton (Steam Play), Direct3D 12 (D3D12, DirectX 12), D3D to Vulkan translation
**Plain:** A free translation layer that lets Windows games using Microsoft's newer DirectX 12 graphics run on Linux, by turning those graphics commands into Vulkan ones.
**Simple:** Like an interpreter at an embassy, turning one country's official requests into the language the host country's staff speak.

### widescreen hack (widescreen patch)
**Meaning:** A patch or emulator option that adjusts a 4:3 game's projection, field of view and often HUD placement so it renders correctly on 16:9 or wider screens instead of stretching. It may reveal unrendered or culled areas at the edges.
**Usage:** "The widescreen hack works, but enemies pop in at the edges because the game culls to the old frustum."
**Related:** aspect ratio (display), FOV scaling (Hor+, Vert-, aspect ratio scaling), emulator upscaling, culling (frustum culling)
**Plain:** A modification that lets an old game made for square-ish TVs fill a modern wide screen properly, showing more of the scene instead of stretching it.
**Simple:** Like widening a theatre stage so the audience sees more scenery, rather than stretching the actors to fill the space.

### DXBC (DirectX bytecode)
**Meaning:** The legacy compiled shader bytecode format used by Direct3D 10 and 11, produced by the FXC compiler. Translation layers such as DXVK convert DXBC to SPIR-V, and it has been superseded by DXIL for Direct3D 12 and Shader Model 6.
**Usage:** "Older titles ship only DXBC, so the translation layer needs a separate DXBC-to-SPIR-V path."
**Related:** shader bytecode (DXIL, SPIR-V), DXVK, Direct3D 11 (D3D11, DirectX 11), HLSL (High-Level Shader Language)
**Plain:** The older compiled format of Windows graphics programs used by DirectX 10 and 11 games. Translation tools must convert it to run those games elsewhere.
**Simple:** Like an old document format: newer software replaced it, but many games still use it, so converters must still read it.

### gl4es
**Meaning:** An open-source library that implements desktop OpenGL, including legacy fixed-function features, on top of OpenGL ES. It lets older desktop games and applications run on mobile, ARM boards and handhelds that only provide OpenGL ES drivers.
**Usage:** "The port loads gl4es because the handheld GPU only exposes OpenGL ES 2."
**Related:** OpenGL (OpenGL ES), fixed-function to shader conversion, Zink, box64 / box86
**Plain:** A free translation layer that lets programs written for full desktop graphics run on phones and small devices that only support a lighter version.
**Simple:** Like a converter that lets a full-size desktop game controller work with a tablet that only has a small port.

### glslang
**Meaning:** The Khronos reference compiler front end that validates GLSL and HLSL shaders and compiles them to SPIR-V. It is used both as a command-line tool and as a library inside engines and shader pipelines.
**Usage:** "CI runs glslang validation on every shader so syntax errors fail before packaging."
**Related:** GLSL (OpenGL Shading Language), SPIRV-Cross, shader bytecode (DXIL, SPIR-V), shader compilation (DXC, SPIR-V)
**Plain:** The official checker and compiler for graphics programs written in common shader languages, turning them into a neutral compiled form graphics drivers accept.
**Simple:** Like the official grammar checker and translator that turns a draft letter into a standard form every post office accepts.

### Metal Shader Converter
**Meaning:** Apple's tool and library that converts compiled DXIL shaders, the Direct3D 12 shader format, directly into Metal libraries. It helps bring Windows games to macOS without rewriting shaders by hand.
**Usage:** "We feed DXC output to Metal Shader Converter instead of maintaining separate MSL sources."
**Related:** MSL (Metal Shading Language), shader bytecode (DXIL, SPIR-V), Metal (Apple graphics API), SPIRV-Cross
**Plain:** An Apple tool that converts graphics programs compiled for Windows games into the form Apple's graphics system uses, making Mac ports easier.
**Simple:** Like a converter box that turns a foreign TV signal into one your own TV can display.

### naga
**Meaning:** A shader translator written in Rust, part of the wgpu project, that parses WGSL, SPIR-V and GLSL into an intermediate representation, validates it, and writes SPIR-V, HLSL, MSL, GLSL or WGSL. It powers shader handling in wgpu-based engines and browsers.
**Usage:** "Our WGSL shaders go through naga at startup to produce MSL on Mac and HLSL on Windows."
**Related:** WebGPU, SPIRV-Cross, MSL (Metal Shading Language), glslang
**Plain:** A free tool that translates graphics programs between several shader languages, so one version can run on Windows, Mac, Linux and in web browsers.
**Simple:** Like a universal translator that reads one recipe and rewrites it for kitchens in several countries.

### scanline timing (raster effects)
**Meaning:** Visual effects on older hardware produced by changing video registers partway through drawing a frame, timed to specific scanlines, such as split scrolling or colour changes. Emulators and ports must reproduce the timing or the effect breaks.
**Usage:** "The status bar wobbles because our scanline timing fires the scroll change one line late."
**Related:** vertical blank (VBlank), cycle-accurate emulation, MMIO emulation, CRT filter (scanline shader, CRT shader)
**Plain:** Old games changed screen settings while the picture was still being drawn, line by line, to create special effects. Emulators must copy that exact timing.
**Simple:** Like a painter switching brush colour halfway down a wall in one sweep; switch a moment late and the stripe is in the wrong place.

### Zink
**Meaning:** A Mesa driver that implements OpenGL on top of Vulkan, translating OpenGL calls and shaders into Vulkan. It lets devices with only Vulkan drivers run OpenGL applications and helps ports avoid maintaining separate OpenGL drivers.
**Usage:** "On that GPU the OpenGL driver is buggy, so we run the game through Zink instead."
**Related:** OpenGL (OpenGL ES), Vulkan, gl4es, DXVK
**Plain:** A free graphics driver that lets programs written for the older OpenGL graphics system run on devices that only support the newer Vulkan system.
**Simple:** Like an old remote that still works because a small adapter translates its signals for a new TV.

### RT64 (Nintendo 64 renderer)
**Meaning:** An open-source renderer for Nintendo 64 emulators and recompiled ports that interprets the console's display lists on modern graphics APIs. It supports high resolutions, widescreen, frame interpolation and texture packs without changing the game's own drawing code.
**Usage:** "RT64 needs matching IDs on these matrices, or the interpolation smears the camera cut."
**Related:** N64Recomp, display list, high frame rate interpolation, HD texture pack
**Plain:** A graphics program that shows Nintendo 64 games sharply and smoothly on modern computers.
**Simple:** An orchestra playing an old music box tune from the original punched strip.

### ubershader fallback (emulator ubershaders)
**Meaning:** Emulating a console's configurable graphics pipeline with one large shader that reads the settings at runtime, used until the specialised shader has compiled. It avoids compile stutter but costs much more GPU time.
**Usage:** "Use the ubershader fallback only until the async compile is done; it halves the frame rate on laptops."
**Related:** uber shader, shader cache, fixed-function to shader conversion, stutter
**Plain:** A slow but universal graphics program steps in until the fast, specialised one is ready.
**Simple:** A substitute teacher who can cover every subject until the specialist arrives.

### high frame rate interpolation (HFR, transform interpolation)
**Meaning:** Drawing extra frames between unchanged game logic steps by interpolating object and camera transforms. Unlike changing the tick rate it keeps the gameplay timing, but objects need stable identities and teleports or camera cuts must be excluded.
**Usage:** "Logic stays at 20 Hz; HFR interpolation gives us 120 fps without touching the physics."
**Related:** frame rate unlock, RT64, update-rate preservation, fixed timestep
**Plain:** The port draws extra in-between pictures so that motion looks smoother while the game itself runs at its old pace.
**Simple:** A flip book where an artist adds pages between the originals: smoother, but the story takes equally long.

### display list (graphics command list, GBI)
**Meaning:** On consoles such as the Nintendo 64 and GameCube, a list of drawing commands in memory that the graphics processor works through. Ports and recompilers either interpret these lists at runtime or convert them to modern draw calls.
**Usage:** "Dump the display list for that frame and check where the texture is set."
**Related:** RSP microcode, command buffer, RT64, draw call translation
**Plain:** A to-do list of drawing steps that the game hands to the graphics chip.
**Simple:** A shopping list handed to someone else, who works through it line by line.

### Mesa (Mesa 3D Graphics Library)
**Meaning:** The open-source project that provides most OpenGL and Vulkan drivers on Linux, for example RADV for AMD and ANV for Intel, plus software renderers and layered drivers such as Zink. Its version often explains differences between Linux machines.
**Usage:** "Include the Mesa version in the bug report; the artefact is gone in the newest release."
**Related:** lavapipe, Zink, DXVK, driver overhead
**Plain:** The free software that connects games on Linux to most graphics cards.
**Simple:** The plumbing in a rented house: nobody thinks about it until an old pipe makes the shower behave strangely.

### lavapipe (Mesa software Vulkan)
**Meaning:** Mesa's Vulkan driver that renders on the CPU instead of a GPU. It is slow, but it allows rendering tests on servers without graphics hardware and helps to tell application errors from GPU driver bugs.
**Usage:** "Run the golden image tests on lavapipe so the CI runner needs no GPU."
**Related:** SwiftShader, Mesa, WARP, headless testing
**Plain:** A program that draws 3D graphics with the ordinary processor, without a graphics card.
**Simple:** Digging a ditch with a spade: slow, but it works where no digger can go.

### WARP (Windows Advanced Rasterization Platform)
**Meaning:** Microsoft's software rasteriser for Direct3D, included in Windows. It serves as a fallback without a usable GPU and as a comparison device in tests: if an error also appears on WARP, the hardware driver is probably not the cause.
**Usage:** "Repeat the test on WARP; if the triangle is still missing, it's our bug."
**Related:** lavapipe, SwiftShader, headless testing, GPU crash
**Plain:** A part of Windows that draws 3D graphics without a graphics card.
**Simple:** A spare bicycle in the garage: much slower than the car, but it always starts.
