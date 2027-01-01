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

### graphics API
**Meaning:** The interface a program uses to tell the graphics hardware what to draw. In a port, the original one often doesn't exist on the target, so its calls are rewritten or translated to something the new system supports.
**Usage:** "The game logic ports fine, most of the work is swapping out the graphics API."
**Related:** Direct3D (D3D), Vulkan, Metal, hardware renderer
**Plain:** It is the set of commands a program uses to ask the graphics chip to draw. Different machines understand different sets, so porting means translating them.
**Simple:** A waiter's order slips written for one kitchen must be rewritten before another kitchen can cook from them.

### Direct3D (D3D)
**Meaning:** Microsoft's 3D graphics interface for Windows and Xbox, part of DirectX. Ports of Windows games to other systems either rewrite the renderer or run it through a translation layer that turns Direct3D calls into Vulkan or another interface.
**Usage:** "The game only has a D3D renderer, so on Linux it goes through a translation layer."
**Related:** Vulkan, HLSL (High-Level Shader Language), DXIL, graphics API
**Plain:** Direct3D is how programs on Windows ask the graphics chip to draw 3D scenes. Other systems need a go-between to understand it.
**Simple:** A film recorded in one language that needs an interpreter before an audience elsewhere can follow it.

### OpenGL and OpenGL ES
**Meaning:** Long-standing cross-platform graphics interfaces, with ES being the reduced form for phones and embedded devices. Many ports target them because they run widely and are simpler than newer interfaces, although Apple has deprecated both on its platforms.
**Usage:** "The handheld build uses OpenGL ES, so we dropped the desktop-only features from the shaders."
**Related:** Vulkan, ANGLE, GLSL, graphics API
**Plain:** These are older, widely supported ways for programs to draw graphics. The ES version is a slimmer one for smaller devices.
**Simple:** A common travel adapter: not the newest design, but it fits sockets almost everywhere.

### Vulkan
**Meaning:** A cross-platform, low-level graphics interface from the Khronos Group that gives explicit control over memory, pipelines and synchronization. Translation layers and emulators often target it because its predictable, detailed model can express what older interfaces did.
**Usage:** "We moved the translator to Vulkan and could finally control when pipelines get compiled."
**Related:** Direct3D (D3D), SPIR-V, Vulkan extension, render pass mapping
**Plain:** Vulkan is a modern way to command the graphics chip very precisely. Tools that convert old games often use it as their destination.
**Simple:** A manual gearbox: more work for the driver, but you decide exactly what happens and when.

### Metal
**Meaning:** Apple's own low-level graphics and compute interface. A port to macOS or iOS either writes a Metal renderer or uses a layer such as MoltenVK that maps Vulkan onto it, since Apple offers no native Vulkan and has deprecated OpenGL.
**Usage:** "For the Mac build we run the Vulkan renderer on top of Metal instead of writing a new one."
**Related:** Vulkan, OpenGL and OpenGL ES, graphics API
**Plain:** Metal is Apple's way for programs to use the graphics chip. Games moved to Apple devices have to speak it, directly or through a translator.
**Simple:** A country with its own plug shape: bring a native plug or use an adapter.

### WebGL and WebGPU
**Meaning:** Graphics interfaces available to programs in a web browser. WebGL follows the OpenGL ES model, while WebGPU is a newer design closer to Vulkan, Metal and Direct3D 12. Web ports use them to draw without installing anything.
**Usage:** "The browser build falls back to WebGL when WebGPU isn't available."
**Related:** WebAssembly port (browser port), OpenGL and OpenGL ES, Vulkan
**Plain:** These let a web page use the graphics chip, so a ported game can run right in the browser. WebGPU is the newer of the two.
**Simple:** Two generations of stage equipment in the same theater. The newer one offers finer control over the show.

### shader
**Meaning:** A small program that runs on the graphics chip to position geometry or color pixels. Ports often have to translate shaders, because the originals were compiled for another chip, and fixed console effects may need shaders written to imitate them.
**Usage:** "The water looks flat because that shader didn't translate correctly."
**Related:** HLSL (High-Level Shader Language), GLSL, SPIR-V, shader cache
**Plain:** A shader is a tiny program that decides how things look on screen, such as light, color and shine. A new machine needs it rewritten in its own form.
**Simple:** Stage lighting instructions that must be rewritten when the show moves to a theater with different lamps.

### HLSL (High-Level Shader Language)
**Meaning:** Microsoft's C-like language for writing shaders for Direct3D. When a Windows or Xbox game is ported, its HLSL can be compiled to SPIR-V or converted to other shader languages so the same effects run elsewhere.
**Usage:** "We keep the shaders in HLSL and compile them to SPIR-V for the Vulkan build."
**Related:** GLSL, SPIR-V, DXIL, Direct3D (D3D)
**Plain:** HLSL, short for High-Level Shader Language, is how many Windows games describe their visual effects. Converters turn it into forms other systems understand.
**Simple:** A knitting pattern written in one shorthand, converted so knitters used to another shorthand can make the same sweater.

### GLSL
**Meaning:** The OpenGL Shading Language, a C-like language for shaders that the driver compiles at run time. Ports and emulators often generate GLSL text from original effects, and must handle differences between desktop and ES versions.
**Usage:** "The GLSL compiles on desktop but fails on the phone, probably a precision qualifier."
**Related:** OpenGL and OpenGL ES, HLSL (High-Level Shader Language), SPIR-V
**Plain:** GLSL is the language for visual effects that goes with OpenGL. Many ports write their effects in it because so many devices accept it.
**Simple:** A recipe handed to each kitchen as text, and every cook prepares it for their own stove on the spot.

### SPIR-V
**Meaning:** A binary intermediate format for shaders and compute kernels, defined by the Khronos Group and accepted by Vulkan. Shader translators produce it from HLSL, GLSL or console shader code, and other tools can turn it back into readable languages.
**Usage:** "Dump the SPIR-V the translator produced and run it through the validator."
**Related:** Vulkan, GLSL, HLSL (High-Level Shader Language), DXIL
**Plain:** SPIR-V is a halfway form for graphics programs, made for machines to read. Converters aim for it, and the graphics driver finishes the job.
**Simple:** Flat-pack furniture: made in one place in a standard form, assembled for the room where it ends up.

### DXIL
**Meaning:** DirectX Intermediate Language, the LLVM-based bytecode for shaders used by Direct3D 12 and Shader Model 6. Translation layers running such games on Vulkan have to convert DXIL to SPIR-V, which is more involved than handling the older bytecode.
**Usage:** "This title ships DXIL only, so the translation layer needs its DXIL converter for every shader."
**Related:** SPIR-V, HLSL (High-Level Shader Language), Direct3D (D3D), shader cache
**Plain:** DXIL is the compiled form of graphics effects in newer Windows games. To run them elsewhere, it must be converted into another compiled form.
**Simple:** A sealed set of assembly instructions in one system of symbols that must be redrawn in another before anyone can build.

### ANGLE
**Meaning:** An open-source layer from Google that implements OpenGL ES on top of Direct3D, Vulkan, Metal and desktop OpenGL. Ports use it to keep one OpenGL ES renderer while relying on the better supported native interface of each system.
**Usage:** "Ship ANGLE with the Windows build, some of those old OpenGL drivers are hopeless."
**Related:** OpenGL and OpenGL ES, WebGL and WebGPU, driver bug workaround
**Plain:** ANGLE is a translator that lets a program draw with one set of graphics commands, even on systems that prefer a different set.
**Simple:** A universal remote: you press the same buttons, and it sends whatever signal each television understands.

### software renderer
**Meaning:** Code that computes every pixel on the processor, without the graphics chip. Emulators and ports use one as an accuracy reference or fallback, because it can copy original rounding and drawing rules exactly, at the price of speed and often resolution.
**Usage:** "If the glitch disappears in the software renderer, the bug is in our GPU backend."
**Related:** hardware renderer, framebuffer emulation, half-pixel offset
**Plain:** The main processor draws the whole picture itself, dot by dot. It is slow, but it can imitate old machines very faithfully.
**Simple:** Painting a poster by hand: slow, but every brush stroke goes exactly where you want it.

### hardware renderer
**Meaning:** A renderer that hands the drawing to the host's graphics chip through a graphics API. In emulators it allows high speed and higher internal resolution, but original effects the chip can't express directly need special handling.
**Usage:** "The hardware renderer runs four times faster but gets the shadows wrong in this game."
**Related:** software renderer, graphics API, upscaling artifacts (texture seams)
**Plain:** The emulator lets your graphics chip draw the picture. That is fast and sharp, although some old visual tricks come out differently.
**Simple:** Using a printing press to copy a painting: quick and crisp, but some brush textures don't carry over.

### framebuffer emulation
**Meaning:** Recreating the way original games read, reuse or modify the finished picture in memory, for effects such as motion blur, pause-screen backgrounds or mirrors. Without it, these effects turn black, frozen or garbled.
**Usage:** "The pause screen is black because framebuffer emulation is turned off."
**Related:** framebuffer readback, hardware renderer, eDRAM
**Plain:** Old games often took the picture they had just drawn and used it again for special effects. The emulator has to let them do that.
**Simple:** Photographing a finished chalk drawing and using the photo as a poster inside the next drawing.

### framebuffer readback
**Meaning:** Copying a rendered image from graphics memory back to memory the processor can read. It stalls the pipeline and costs speed, but some games inspect pixels for their logic or effects, so emulators offer it as an option.
**Usage:** "That minigame checks the colors you painted, so it needs framebuffer readback to score you."
**Related:** framebuffer emulation, unified memory architecture, hardware renderer
**Plain:** The computer fetches the drawn picture back from the graphics chip so the program can look at it. This is slow but sometimes necessary.
**Simple:** Walking back to the print shop to check what was printed before you can write the next line.

### upscaling artifacts (texture seams)
**Meaning:** Visual faults that appear when a game is drawn above its original resolution, such as thin lines between tiles, gaps in geometry or misaligned 2D pieces. At the low original resolution these small errors were hidden.
**Usage:** "At higher resolution you get texture seams all over the menu, so we clamp the sampling there."
**Related:** texture atlas bleeding, integer scaling, half-pixel offset
**Plain:** Making an old game sharper can reveal thin lines and small holes that were always there but too coarse to see.
**Simple:** A model that looks smooth from across the room shows its glue joints when viewed up close.

### texture filtering differences (three-point filtering)
**Meaning:** Mismatches in how hardware smooths enlarged textures. The Nintendo 64 blends three neighboring texels, while modern chips usually blend four, so a port needs a custom shader to reproduce the original look, especially on small icons and text.
**Usage:** "The edges of the font look different, we need three-point filtering in the shader."
**Related:** shader, upscaling artifacts (texture seams), Reality Coprocessor (RCP)
**Plain:** Old and new machines soften stretched images in different ways. A port has to imitate the old method if it should look the same.
**Simple:** Two painters blending the edge between colors, one mixing three nearby shades and the other four.

### integer scaling
**Meaning:** Enlarging the original picture only by whole-number factors, so every source pixel becomes an equally sized square block. It avoids blur and uneven pixel widths in ports of 2D games, usually leaving black borders on screens that don't divide evenly.
**Usage:** "Turn on integer scaling, otherwise the pixel art shimmers when the camera scrolls."
**Related:** aspect ratio, CRT shader, dithering
**Plain:** The picture is made exactly two, three or four times bigger, never in between. That keeps old pixel graphics crisp and even.
**Simple:** Copying a mosaic where each small tile always becomes the same number of new tiles, never one and a half.

### dithering
**Meaning:** Mixing pixels of available colors in fine patterns to suggest shades the original hardware couldn't show. On tube screens the patterns blurred together, but sharp upscaled output exposes them, so ports and emulators may filter or remove them.
**Usage:** "The shadows look like a checkerboard now, add an option to turn off dithering."
**Related:** CRT shader, integer scaling, interlacing and deinterlacing
**Plain:** Dithering places dots of different colors side by side so the eye sees a color in between. On sharp modern screens the dots become visible.
**Simple:** A newspaper photo made of black dots looks gray from a distance and spotted up close.

### CRT shader
**Meaning:** A shader that imitates a cathode ray tube screen with scanlines, color masks, glow and soft edges. Emulators and ports offer it because old art was often drawn with that blur in mind.
**Usage:** "Try the waterfall with the CRT shader on, the stripes blend into transparency."
**Related:** dithering, integer scaling, overscan, shader
**Plain:** CRT means the bulky old tube television. This filter makes a modern screen look like one, which often suits old games.
**Simple:** Like putting old photos behind slightly frosted glass so the grain softens into what you remember.

### interlacing and deinterlacing
**Meaning:** Interlacing sends alternate lines of a picture in turns, as old television signals did. Deinterlacing combines them into full frames for modern screens, and ports of consoles that used interlaced modes must choose a method to avoid combing and flicker.
**Usage:** "The menu runs in an interlaced mode, so without deinterlacing the text jitters."
**Related:** overscan, vsync and refresh rate, PAL speed difference (50 Hz vs 60 Hz)
**Plain:** Old televisions drew every second line, then the lines in between. Modern screens need the two halves put together properly.
**Simple:** Two people take turns filling odd and even rows of a crossword. Merge them badly and the words look jagged.

### overscan
**Meaning:** The outer part of the picture that old televisions usually hid beyond the screen edge. Games could leave junk, unfinished scrolling tiles or margins there, which a port shows unless it crops the area or draws into it properly.
**Usage:** "Those flickering columns on the left are in the overscan, crop them by default."
**Related:** aspect ratio, CRT shader, field of view scaling (FOV)
**Plain:** Old TVs cut off the edges of the picture, so developers didn't always tidy them. On a new screen the mess can show.
**Simple:** The unpainted strip of a picture that the frame used to cover, now visible in a bigger frame.

### sprite and tile rendering
**Meaning:** The drawing method of older consoles, where backgrounds are grids of small reusable tiles and moving objects are sprites, combined by dedicated hardware line by line. A port or emulator has to reproduce its priorities, limits and mid-frame changes.
**Usage:** "The status bar only works if sprite and tile rendering happens one scanline at a time."
**Related:** PPU (picture processing unit), software renderer, cartridge mapper (memory mapper)
**Plain:** Old machines built each picture from small square stamps for the scenery, plus movable cut-outs for characters.
**Simple:** A felt board: repeated patches form the ground and sky, and loose figures move on top.

### affine texture warping (PS1 wobble)
**Meaning:** Distortion where textures bend and swim on surfaces seen at an angle, because the PlayStation stretched them across triangles without perspective correction. Ports and emulators can keep it for authenticity or correct it using depth information.
**Usage:** "The floor tiles bend when you walk, that's affine texture warping and it's there on real hardware."
**Related:** subpixel precision (PGXP), GTE (Geometry Transformation Engine), PlayStation 1 (PS1, PSX)
**Plain:** On the first PlayStation, patterns on walls and floors seem to wobble as you move. The hardware took a shortcut when drawing them.
**Simple:** A patterned cloth pulled flat across a tilted triangle, where the stripes kink instead of shrinking into the distance.

### subpixel precision (PGXP)
**Meaning:** Keeping fractions of a pixel for vertex positions. The PlayStation rounded them to whole pixels, which makes models jitter. PGXP is an emulator technique that tracks the more precise values from the geometry calculations and uses them when drawing.
**Usage:** "Enable PGXP and the character's face stops shaking."
**Related:** affine texture warping (PS1 wobble), GTE (Geometry Transformation Engine), PlayStation 1 (PS1, PSX)
**Plain:** The old console snapped every corner of a shape to the nearest dot, so things trembled. This method remembers the finer positions.
**Simple:** Moving a game piece only square by square looks jumpy. Letting it stop between squares makes the motion smooth.

### Z-fighting after upscaling
**Meaning:** Flickering where two nearly coplanar surfaces compete in the depth buffer, appearing or getting worse in a port that renders at higher resolution or with different depth precision. Decals and shadows drawn on floors are typical victims.
**Usage:** "The road markings flicker at high resolution, add a small depth bias to stop the Z-fighting."
**Related:** depth buffer format differences, upscaling artifacts (texture seams), hardware renderer
**Plain:** Two surfaces sit almost in the same place and the computer keeps changing its mind about which is in front, so they flicker.
**Simple:** Two sheets of paper pressed flat together, where you see patches of one poking through the other.

### depth buffer format differences
**Meaning:** Differences between platforms in how per-pixel distance is stored, including bit width, integer or floating point encoding, and value range. A translator must convert or remap these values, or effects that read depth and overlapping surfaces go wrong.
**Usage:** "The fog breaks because of depth buffer format differences, the original range doesn't match ours."
**Related:** Z-fighting after upscaling, framebuffer emulation, render pass mapping
**Plain:** Machines record how far away each dot of the picture is in different ways. Moving a game means converting those measurements correctly.
**Simple:** One carpenter writes distances in inches and another in centimeters. Read them unconverted and nothing fits.

### half-pixel offset
**Meaning:** A small shift caused by graphics interfaces placing pixel centers differently, notably Direct3D 9 compared with later ones and OpenGL. Uncorrected, it produces blurry 2D art, seams or edges that are off by one pixel.
**Usage:** "The UI text is slightly blurry, looks like the classic half-pixel offset from the D3D9 path."
**Related:** upscaling artifacts (texture seams), Direct3D (D3D), OpenGL and OpenGL ES
**Plain:** Two systems disagree on whether a dot's position means its corner or its middle. The picture ends up nudged by a tiny amount.
**Simple:** One person measures from the edge of each floor tile, another from its center. Everything lands half a tile off.

### render pass mapping
**Meaning:** Grouping an old program's stream of draw calls into the explicit render passes of interfaces such as Vulkan and Metal. The original could switch targets and read results at any moment, and doing this naively splits passes and costs speed, especially on mobile chips.
**Usage:** "Our render pass mapping opens a new pass on every clear, no wonder the phone is slow."
**Related:** Vulkan, Metal, framebuffer emulation
**Plain:** Newer graphics systems want drawing work organized in batches. Old games drew in any order, so the translator has to sort it into batches.
**Simple:** Doing errands scattered through the day versus grouping everything in one neighborhood into a single trip.

### descriptor and binding mapping
**Meaning:** Assigning the textures, buffers and samplers that the original code bound to numbered slots onto the descriptor sets or binding model of the target interface. The translated shaders and the runtime must agree, or effects read the wrong resource.
**Usage:** "The wrong texture shows on the sword, check the descriptor and binding mapping for slot 3."
**Related:** constant buffer mapping (uniform buffer), SPIR-V, Vulkan
**Plain:** A graphics program asks for its pictures and data by slot number. The translator must make sure each number still leads to the right item.
**Simple:** Moving to a new set of lockers and keeping a list of which old number is now which door.

### constant buffer mapping (uniform buffer)
**Meaning:** Getting values such as matrices, colors and light settings into the buffers a translated shader reads, in the byte layout the target expects. Different packing, alignment and matrix order rules are common sources of broken visuals.
**Usage:** "The model is inside out because the constant buffer mapping flips the matrix order."
**Related:** descriptor and binding mapping, shader, HLSL (High-Level Shader Language)
**Plain:** Small settings are passed to graphics programs in a fixed arrangement. A new system may expect another arrangement, so the values must be repacked.
**Simple:** A pill organizer with days in a different order: same pills, but you must refill it correctly.

### shader stutter
**Meaning:** Brief freezes during play when a translator or emulator meets a new shader or render state and has to compile it before drawing. It is most noticeable on first visits to areas and effects.
**Usage:** "The first explosion always hitches, that's shader stutter and it won't happen the second time."
**Related:** async shader compilation, shader cache, pipeline library (graphics pipeline library)
**Plain:** The game pauses for a moment because the computer is preparing a new visual effect for the first time.
**Simple:** A musician stops the song to learn an unfamiliar chord, then plays it without pause from then on.

### async shader compilation
**Meaning:** Compiling shaders on background threads while the game keeps running. It avoids freezes, but an object whose shader is not ready may be invisible or drawn with a stand-in for a few frames.
**Usage:** "With async shader compilation the stutter is gone, but doors sometimes pop in a moment late."
**Related:** shader stutter, shader cache, pipeline library (graphics pipeline library)
**Plain:** The computer prepares new visual effects on the side without stopping the game. Some things may show up slightly late.
**Simple:** A stagehand builds the next prop backstage while the play goes on, and it appears when finished.

### shader cache
**Meaning:** A store of already translated and compiled shaders, kept on disk by emulators, translation layers or drivers. Later runs load them and skip the compile pauses, though a driver or translator update can make the cache invalid.
**Usage:** "After the update the shader cache was rebuilt, so the first race stuttered again."
**Related:** shader stutter, async shader compilation, pipeline library (graphics pipeline library)
**Plain:** Once a visual effect has been prepared, it is saved. Next time the computer reuses it and doesn't pause.
**Simple:** Keeping a translated letter in a drawer so you don't have to translate it again.

### pipeline library (graphics pipeline library)
**Meaning:** A Vulkan extension that lets parts of a graphics pipeline be compiled separately ahead of time and linked quickly later. Translation layers use it to compile shaders when a game loads them, which greatly reduces stutter at first draw.
**Usage:** "With graphics pipeline library support in the driver, most of the hitching just went away."
**Related:** shader stutter, Vulkan extension, shader cache
**Plain:** The graphics system can prepare pieces of an effect early and snap them together at the last moment, so there is less waiting during play.
**Simple:** Chopping ingredients in the morning so each dish only needs quick assembly when ordered.

### Vulkan extension
**Meaning:** An optional addition to the Vulkan core that a driver may or may not support. Translation layers often require certain extensions to mimic Direct3D or console behavior, and fall back or refuse to run when a driver lacks them.
**Usage:** "The old laptop driver is missing a Vulkan extension the translation layer requires."
**Related:** Vulkan, pipeline library (graphics pipeline library), driver bug workaround
**Plain:** An extra feature some graphics software offers and some doesn't. Conversion tools may depend on it to work properly.
**Simple:** Not every rental car has a tow hitch. If your trip needs one, you must check first.

### driver bug workaround
**Meaning:** Code that detects a particular graphics driver or chip with a known fault and takes a different path, such as rewriting a shader or disabling a feature. Emulators and ports collect many of these because they stress unusual corners of the graphics stack.
**Usage:** "Add a driver bug workaround for that mobile GPU and leave the fast path on for everyone else."
**Related:** Vulkan extension, ANGLE, software renderer
**Plain:** Sometimes the software that runs the graphics chip has a flaw. The program notices which one you have and avoids the problem.
**Simple:** Knowing one stair is loose, you step over it in that house and walk normally elsewhere.

### RenderDoc
**Meaning:** A free, open-source graphics debugger that captures a single frame and lets you inspect every draw call, texture, buffer and pipeline state. Port and translator developers use it to find exactly which call produces a wrong pixel.
**Usage:** "Grab a RenderDoc capture of the broken shadow and step through the draw calls."
**Related:** apitrace, shader, graphics API
**Plain:** RenderDoc freezes one picture of a game and shows how it was drawn step by step, which helps find drawing mistakes.
**Simple:** Like replaying a time-lapse of a painting to see which stroke smudged the face.

### apitrace
**Meaning:** An open-source tool that records the graphics calls a program makes and replays them later without the program. Developers of translation layers use traces to reproduce rendering bugs and compare output across drivers or versions.
**Usage:** "Send us an apitrace of the menu and we can reproduce it without owning the game."
**Related:** RenderDoc, driver bug workaround, regression test
**Plain:** It writes down every drawing command a program sends, so others can play them back and see the same problem.
**Simple:** Like a player piano roll: it captures each key press so the tune can be replayed without the pianist.

### Fast3D and F3DEX2
**Meaning:** Graphics microcode for the Nintendo 64's signal processor, which defines the command lists games use to draw. Fast3D is the early version and F3DEX2 a later, extended one. Ports interpret or translate these commands into modern graphics calls.
**Usage:** "The port's renderer reads F3DEX2 display lists and turns them into OpenGL draws."
**Related:** RSP (Reality Signal Processor), RDP (Reality Display Processor), macro recovery
**Plain:** These are two editions of the drawing vocabulary many Nintendo 64 games used. A port must read that vocabulary and draw the same things.
**Simple:** Two editions of a sign language dictionary. An interpreter has to know which one the speaker learned.

### GX (GameCube graphics API)
**Meaning:** Nintendo's graphics library for the GameCube, also the basis of Wii graphics. Ports built from decompiled code have to reimplement its calls, including vertex formats and TEV stages, on a modern graphics interface.
**Usage:** "The decomp still calls GX everywhere, so the port needs a layer that understands it."
**Related:** TEV (texture environment unit), Aurora (GX reimplementation), GameCube and Wii
**Plain:** GX is the set of drawing commands GameCube games use. A PC doesn't understand it, so porters must provide a replacement.
**Simple:** A machine expects one specific remote control. To use it elsewhere you build something that answers every button.

### Aurora (GX reimplementation)
**Meaning:** An open-source compatibility layer that implements the GX interface of the GameCube and Wii, plus controller and window handling, on top of modern graphics interfaces. It lets decompiled game code be compiled for PC while keeping its original drawing calls.
**Usage:** "Link the decomp against Aurora and you don't have to rewrite the renderer by hand."
**Related:** GX (GameCube graphics API), portable decompilation (PC port from decomp), TEV (texture environment unit)
**Plain:** Aurora stands in for the GameCube's drawing system. The old game code asks for things as before, and it draws them on a modern computer.
**Simple:** A stand-in actor who knows all the same cues, so the rest of the cast doesn't change a line.

### vsync and refresh rate
**Meaning:** Vsync ties frame presentation to the display's refresh cycle to prevent tearing. Original games often timed their logic to a fixed refresh, so a port has to keep that speed on monitors that refresh faster or slightly differently.
**Usage:** "On a 144 Hz monitor the game runs way too fast because it assumes one update per vsync."
**Related:** fixed timestep, variable refresh rate (VRR), frame rate dependent logic (physics tied to frame rate)
**Plain:** The screen redraws many times a second. Old games used that rhythm as their clock, and new screens may tick at another speed.
**Simple:** A dancer who steps once per drumbeat will rush if a faster drummer takes over.

### variable refresh rate (VRR)
**Meaning:** A display feature that refreshes whenever a new frame is ready, within a supported range. It lets emulators and ports show unusual original frame rates smoothly, without the stutter or tearing a fixed rate would cause.
**Usage:** "With VRR the odd console frame rate plays back without any judder."
**Related:** vsync and refresh rate, frame drop, audio synchronization (sync to audio)
**Plain:** The screen waits for the game instead of redrawing on its own schedule. Old games with odd speeds then look smooth.
**Simple:** A bus that leaves when passengers are ready instead of on a timetable that never quite fits them.

### ray tracing mod (RTX Remix)
**Meaning:** A modification that replaces an old game's lighting, and often its materials and models, with ray-traced rendering. RTX Remix is NVIDIA's toolkit for this, which captures the draw calls of compatible classic DirectX games without needing their source code.
**Usage:** "The ray tracing mod hooks the old renderer, so nobody had to touch the game code."
**Related:** Direct3D (D3D), shader, enhanced port
**Plain:** A fan or tool gives an old game realistic light and shadows by stepping in where the game sends its drawing commands.
**Simple:** Relighting an old stage play with modern lamps while the actors perform exactly as before.

### texture atlas bleeding
**Meaning:** Colors from a neighboring image in a shared texture leaking into the edge of another, caused by filtering or slightly inaccurate coordinates. It often shows up when a port raises resolution or replaces the original smoothing method.
**Usage:** "There's a green line above the health icon, that's texture atlas bleeding from the sprite next to it."
**Related:** upscaling artifacts (texture seams), texture filtering differences (three-point filtering), half-pixel offset
**Plain:** Many small pictures are stored together on one sheet. When enlarged, a sliver of the next picture can sneak into view.
**Simple:** Cutting stickers from a crowded sheet and catching a bit of the neighboring sticker along one edge.
