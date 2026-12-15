# Graphics Translation

Terms for moving rendering between graphics APIs, shader models, and fixed-function hardware.

### API translation layer (graphics translation layer)
**Meaning:** A runtime or compile-time layer that intercepts calls to one graphics API and reissues them in another. Fidelity, state tracking and performance all live in this layer.
**Usage:** "The API translation layer replays the guest draw calls into host Vulkan commands."
**Related:** shader translation, render state mapping, graphics driver shim, D3D to Vulkan

### D3D to Vulkan translation (Direct3D to Vulkan mapping)
**Meaning:** Conceptual and practical mapping between Direct3D-style immediate APIs and explicit APIs such as Vulkan. Resource lifetimes and explicit synchronisation are the hard gap.
**Usage:** "D3D to Vulkan translation spends most of its code on barrier insertion."
**Related:** API translation layer, explicit versus implicit APIs, resource lifetime mapping

### explicit versus implicit graphics APIs (explicit API gap)
**Meaning:** The difference between APIs where the driver manages memory and synchronisation, and APIs where the application must state them explicitly. Translation must synthesise the explicit parts.
**Usage:** "Explicit versus implicit graphics APIs is why the translator inserts barriers the original never wrote."
**Related:** D3D to Vulkan translation, synchronisation insertion, resource lifetime mapping

### shader translation (shader recompilation)
**Meaning:** Converting shaders from one shading language or bytecode to another while preserving output. Translation covers semantics, precision and built-in variables.
**Usage:** "Shader translation regenerated the guest vertex shaders as host SPIR-V."
**Related:** shader recompilation, fixed-function to shader conversion, precision mapping

### shader recompilation (shader recompile)
**Meaning:** Compiling recovered or translated shader source into the host shader binary format. Recompilation may go through an intermediate language with optimisations.
**Usage:** "Shader recompilation happens at build time so no runtime compiler ships."
**Related:** shader translation, intermediate shader language, offline shader compilation

### intermediate shader language (shader IR)
**Meaning:** A portable shader form between guest bytecode and host binaries, used to retarget efficiently. One lifter plus many backends beats pairwise translators.
**Usage:** "The intermediate shader language let one lifter feed three host backends."
**Related:** shader translation, IR lifter, shader recompilation, backend retargeting

### fixed-function to shader conversion (fixed pipeline emulation)
**Meaning:** Rebuilding old fixed-function transform and lighting stages as programmable shaders. Emulated stages must reproduce per-vertex and per-fragment quirks.
**Usage:** "Fixed-function to shader conversion turned the light model into a vertex shader."
**Related:** shader translation, render state mapping, legacy lighting model, texture environment

### texture environment emulation (texture combiner emulation)
**Meaning:** Reproducing fixed-function texture blending stages with fragment shaders. Stage order and clamping are the usual fidelity losses.
**Usage:** "Texture environment emulation rebuilt the three-stage blend as one fragment program."
**Related:** fixed-function to shader conversion, render state mapping, shader translation

### render-state mapping (state translation)
**Meaning:** Translating pipeline state (blend, depth, cull, scissor) between APIs with different state groupings. Unmapped state is the silent visual bug.
**Usage:** "Render-state mapping missed the alpha-test state, so cutout foliage rendered solid."
**Related:** API translation layer, pipeline state object, state cache, fixed-function conversion

### pipeline state object (PSO mapping)
**Meaning:** Baked pipeline state in explicit APIs, versus freely changeable state in implicit ones. Translators prebuild or key PSOs by state combination.
**Usage:** "Pipeline state object creation dominates our first-frame hitch."
**Related:** render-state mapping, explicit versus implicit graphics APIs, state cache

### state cache (state tracking cache)
**Meaning:** Remembering current pipeline state so the translator only emits changes. Incorrect caches are the top source of phantom visual differences.
**Usage:** "The state cache assumed a default blend state the guest had changed earlier."
**Related:** render-state mapping, dirty state tracking, API translation layer

### dirty state tracking (state change tracking)
**Meaning:** Marking which state slots changed since the last draw so only deltas are emitted. Tracking must cover every state the guest API can mutate.
**Usage:** "Dirty state tracking missed the scissor rect changed by an extension call."
**Related:** state cache, render-state mapping, API translation layer

### texture format conversion (texture swizzling conversion)
**Meaning:** Re-encoding guest texture pixels and layouts into host-preferred formats. Conversion includes swizzle, tiling and compression differences.
**Usage:** "Texture format conversion blocks on the console's tiled layout."
**Related:** texture swizzle, tiled versus linear textures, compression translation, asset conversion

### texture swizzle (texture tiling swizzle)
**Meaning:** The hardware-specific permuting of texels inside a texture for efficient sampling. Formats must be untiled before the host GPU can sample them.
**Usage:** "Texture swizzle patterns differ per generation, so the converter parameterises by block size."
**Related:** texture format conversion, tiled versus linear textures, block linear layout, Morton order

### tiled versus linear textures (tiled texture layout)
**Meaning:** Tiled textures scatter texels in cache-friendly tiles; linear textures store rows contiguously. Host APIs want one or the other, so ports convert both ways.
**Usage:** "Tiled versus linear textures decided whether we convert at load or at build."
**Related:** texture swizzle, texture format conversion, upload path

### block linear layout (blocked texture layout)
**Meaning:** A tiled layout grouping texels into blocks tuned for a specific GPU's cache lines. Block shapes vary by hardware generation.
**Usage:** "Block linear layout needs the exact block dimensions per texture dimension."
**Related:** texture swizzle, tiled versus linear textures, texture format conversion

### Morton order (Z-order swizzle)
**Meaning:** A bit-interleaving ordering used by some tiled formats to improve locality. De-interleaving recovers linear rows.
**Usage:** "Morton order de-interleaving turned the swizzled atlas back into rows."
**Related:** texture swizzle, block linear layout, texture format conversion

### texture compression translation (compressed texture conversion)
**Meaning:** Transcoding between GPU texture compression schemes, or decompressing when no equivalent exists. Transcoding quality and ratios must be revalidated.
**Usage:** "Texture compression translation recompresses to the host block format at build time."
**Related:** texture format conversion, block compression, decompression fallback, asset conversion

### block compression (BCn-style compression)
**Meaning:** Texture compression dividing images into small blocks encoded independently. Guest and host block formats rarely share encodings.
**Usage:** "Block compression ratios differ, so VRAM budgets were recomputed per target."
**Related:** texture compression translation, texture format conversion, VRAM accounting

### coordinate-system differences (coordinate convention mapping)
**Meaning:** Differences in axis handedness, up direction, and forward direction between guest and host conventions. A wrong map mirrors the world.
**Usage:** "Coordinate-system differences flipped the world handedness until the projection matrix compensated."
**Related:** handedness conversion, projection mapping, view matrix conventions

### handedness conversion (left-handed to right-handed)
**Meaning:** Converting between left-rounded and right-handed coordinate systems, with winding-order consequences. Front-face culling flips when handedness flips.
**Usage:** "Handedness conversion required reversing triangle winding everywhere."
**Related:** coordinate-system differences, winding order, cull mode mapping, projection mapping

### winding order (triangle winding)
**Meaning:** The clockwise or anticlockwise vertex order defining a triangle's front face. Translation must keep culling results identical after any axes flip.
**Usage:** "Winding order was backwards on every mirrored mesh after conversion."
**Related:** handedness conversion, cull mode mapping, coordinate-system differences

### cull mode mapping (backface culling translation)
**Meaning:** Mapping guest face-culling states onto host states after handedness or projection changes. Culled-static geometry reveals wrong mappings first.
**Usage:** "Cull mode mapping had to flip because the clip-space Y axis inverted."
**Related:** winding order, clip-space differences, render-state mapping

### clip-space differences (clip space mapping)
**Meaning:** Differences in normalised device coordinates, especially depth range and Y direction between APIs. Depth range zero-to-one versus minus-one-to-one is the classic.
**Usage:** "Clip-space differences remap depth in the projection matrix."
**Related:** coordinate-system differences, depth range mapping, projection mapping, reversed depth

### depth range mapping (NDC depth range)
**Meaning:** Translating between depth.clip ranges such as 0..1 and -1..1, usually inside the projection matrix. Forgetting it stretches all depth precision.
**Usage:** "Depth range mapping was folded into the projection rewrite."
**Related:** clip-space differences, projection mapping, depth precision, reversed-depth handling

### reversed depth handling (reversed-z translation)
**Meaning:** Reproducing legacy reversed-depth tricks on APIs that natively support or forbid them. Precision profiles change completely.
**Usage:** "Reversed depth handling gave distant geometry its precision back."
**Related:** depth range mapping, depth precision, clip-space differences

### projection mapping (projection matrix translation)
**Meaning:** Rebuilding guest projection matrices for the host clip and depth conventions. Field of view and near-plane choices must stay equivalent.
**Usage:** "Projection mapping preserved the original near plane because gameplay tuning depended on it."
**Related:** clip-space differences, coordinate-system differences, depth range mapping

### viewport and scissor mapping (viewport translation)
**Meaning:** Translating viewport origin, size and scissor rectangles between APIs with opposite Y origins. Off-by-one rows show up as seams.
**Usage:** "Viewport and scissor mapping flipped the origin row to match the host convention."
**Related:** clip-space differences, render-state mapping, coordinate-system differences

### Y-flip handling (vertical flip conversion)
**Meaning:** Flipping image or framebuffer rows where APIs disagree on origin. Texture uploads and readbacks flip in opposite directions.
**Usage:** "Y-flip handling is centralised so screenshots and textures flip exactly once."
**Related:** viewport and scissor mapping, texture upload flip, framebuffer blit

### framebuffer format mapping (render target format translation)
**Meaning:** Mapping guest colour and depth buffer formats onto host equivalents with matching channels and precision. Alpha semantics differ per format.
**Usage:** "Framebuffer format mapping chose a ten-bit-per-channel target to preserve banding behaviour."
**Related:** texture format conversion, render target, precision mapping, colour format

### colour space translation (colour primaries conversion)
**Meaning:** Converting between colour spaces, including legacy assumptions that framebuffers are already final. Gamma handling hides here.
**Usage:** "Colour space translation caught a double gamma correction in the blit path."
**Related:** gamma handling, sRGB conversion, tone mapping legacy, framebuffer format mapping

### gamma handling (gamma correction mapping)
**Meaning:** Reproducing or removing guest gamma assumptions when the host pipeline expects linear or sRGB-correct data. Double correction washes out the image.
**Usage:** "Gamma handling had to be removed from the port because the host pipeline applies it."
**Related:** colour space translation, sRGB conversion, legacy lighting model

### sRGB conversion (sRGB format mapping)
**Meaning:** Treating guest 8-bit textures as sRGB or linear as the original hardware did. Guessing wrong shifts every texture's brightness.
**Usage:** "sRGB conversion flags were wrong on half the UI textures."
**Related:** gamma handling, texture format conversion, colour space translation

### precision mapping (shader precision translation)
**Meaning:** Mapping guest shader numeric precision (half, float, fixed) onto host precision options. Reduced precision can be a visible feature, not a bug.
**Usage:** "Precision mapping kept the guest's half-precision lighting because banding depended on it."
**Related:** shader translation, floating-point ABI differences, fixed-point emulation

### fixed-point shader emulation (fixed-point pipeline emulation)
**Meaning:** Reproducing fixed-point arithmetic stages of legacy graphics hardware in shaders. Range and saturation must match the old units.
**Usage:** "Fixed-point shader emulation clamps exactly where the old hardware clamped."
**Related:** precision mapping, fixed-function to shader conversion, saturation mapping

### vertex format translation (vertex layout conversion)
**Meaning:** Rebuilding vertex buffers with the guest's attribute layout for host input declarations. Stride and component types must align.
**Usage:** "Vertex format translation repacked the interleaved guest buffer into planar host streams."
**Related:** API translation layer, buffer layout conversion, attribute mapping

### attribute mapping (vertex attribute translation)
**Meaning:** Mapping guest vertex attributes (position, normal, colour, uv sets) onto host shader inputs. Extra uv channels are the usual casualty.
**Usage:** "Attribute mapping dropped the second uv set the lightmap needed."
**Related:** vertex format translation, shader input mapping, buffer layout conversion

### index buffer conversion (index format translation)
**Meaning:** Converting guest index buffers between 16-bit and 32-bit element widths. Narrow indices overflow silently on large meshes.
**Usage:** "Index buffer conversion widened indices where the guest used restart values."
**Related:** vertex format translation, buffer layout conversion, large mesh handling

### deferred versus forward translation (rendering path translation)
**Meaning:** Reproducing a guest forward renderer on a host deferred pipeline, or the reverse. Lighting cost models invert between the two.
**Usage:** "Deferred versus forward translation forced a lighting rewrite, not a shim."
**Related:** API translation layer, lighting model translation, pipeline architecture

### lighting model translation (lighting emulation)
**Meaning:** Rebuilding guest light evaluation (per-vertex, per-pixel, clustered) in host shaders. Eval frequency is visible in specular highlights.
**Usage:** "Lighting model translation kept per-vertex diffuse because the look depended on it."
**Related:** fixed-function to shader conversion, deferred versus forward translation, legacy lighting model

### legacy lighting model (fixed-function lighting)
**Meaning:** The pre-shader lighting equations and light-count limits of older hardware. Ports emulate the look, not just the API.
**Usage:** "The legacy lighting model caps lights per vertex, and the shader honours the cap."
**Related:** lighting model translation, fixed-function to shader conversion, render-state mapping

### shadow mapping translation (shadow technique conversion)
**Meaning:** Adapting guest shadow techniques (planar blobs, shadow maps, cascades) to host equivalents. Bias conventions differ per API.
**Usage:** "Shadow mapping translation fixed the acne by matching the guest bias scaling."
**Related:** render-state mapping, depth precision, lighting model translation

### fog emulation (legacy fog translation)
**Meaning:** Rebuilding fixed-function fog in shaders or host fog states. Fog colour and density equations must match per-fragment.
**Usage:** "Fog emulation matched the exp2 density so distant levels faded identically."
**Related:** fixed-function to shader conversion, render-state mapping, colour space translation

### texture upload path (texture staging path)
**Meaning:** The route pixels take from guest layout to host GPU memory, including staging buffers and flips. Upload cost dominates load times on converted formats.
**Usage:** "Texture upload path decompresses on a worker thread to hide the conversion."
**Related:** texture format conversion, staging buffer, asynchronous upload

### staging buffer (transfer buffer)
**Meaning:** Host memory used to stage converted data before GPU upload. Size and lifetime rules differ per API.
**Usage:** "Staging buffer reuse cut upload hitches during level loads."
**Related:** texture upload path, texture format conversion, buffer layout conversion

### asynchronous upload (async texture upload)
**Meaning:** Uploading textures on a copy queue or worker while rendering continues. Async paths hide conversion cost but complicate lifetime.
**Usage:** "Asynchronous upload hides the swizzle cost behind the loading screen."
**Related:** texture upload path, staging buffer, pipeline parallelism

### render target aliasing (framebuffer reuse mapping)
**Meaning:** Reusing guest render targets as transient host resources with matching lifetimes. Aliasing rules differ and misuse corrupts frames.
**Usage:** "Render target aliasing in the guest meant two targets shared memory we had to separate."
**Related:** framebuffer format mapping, resource lifetime mapping, transient resources

### resource lifetime mapping (resource ownership translation)
**Meaning:** Mapping guest implicit resource lifetimes onto explicit host create and destroy calls. Leaks and use-after-free both come from this gap.
**Usage:** "Resource lifetime mapping refcounts every guest texture for the explicit host API."
**Related:** explicit versus implicit graphics APIs, API translation layer, synchronisation insertion

### synchronisation insertion (barrier insertion)
**Meaning:** Inserting host execution and memory barriers the implicit guest API provided automatically. Missing barriers give intermittent corruption.
**Usage:** "Synchronisation insertion after every render-target write fixed the flicker."
**Related:** resource lifetime mapping, explicit versus implicit graphics APIs, API translation layer

### command buffer translation (draw call translation)
**Meaning:** Converting recorded guest draw commands into host command buffers. Translation preserves ordering unless the host allows reordering.
**Usage:** "Command buffer translation kept guest ordering because effects depended on it."
**Related:** API translation layer, draw call batching, synchronisation insertion

### draw call batching (draw submission batching)
**Meaning:** Merging guest draws into fewer host submissions where state allows. Batching must not change ordering guarantees guests relied on.
**Usage:** "Draw call batching halved CPU submission cost on the translation layer."
**Related:** command buffer translation, state cache, API translation layer

### graphics driver shim (GPU driver compatibility shim)
**Meaning:** A shim presenting a guest-compatible graphics interface over the host driver. Shims absorb format, state and lifetime differences.
**Usage:** "The graphics driver shim is the only place API differences are allowed to live."
**Related:** API translation layer, platform abstraction layer, OS API shim

### hardware capability probing (GPU feature detection port)
**Meaning:** Querying host GPU capabilities and degrading guest features to fit. Capability matrices drive per-target shader and format choices.
**Usage:** "Hardware capability probing disabled the guest's layered targets on the low-end host."
**Related:** feature fallback, texture format conversion, shader translation, capability matrix

### feature fallback graphics (graphics feature degradation)
**Meaning:** Defined reductions (lower texture precision, fewer lights) when host hardware cannot match guest features. Fallbacks are chosen per target tier.
**Usage:** "Feature fallback graphics dropped per-pixel fog on the weakest target."
**Related:** hardware capability probing, lighting model translation, accuracy budget

### blit translation (framebuffer blit mapping)
**Meaning:** Translating guest-to-guest framebuffer copies, including format conversion and flips. Blits hide half the presentation bugs.
**Usage:** "Blit translation owned the final present flip and format conversion."
**Related:** Y-flip handling, framebuffer format mapping, presentation path

### presentation path (final present translation)
**Meaning:** The route from the last render target to the display, including vsync, colour conversion and scaling. Presentation differences read as judder or washout.
**Usage:** "Presentation path owns vsync mode and the final colour conversion."
**Related:** blit translation, colour space translation, frame pacing
