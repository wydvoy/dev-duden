### HLSL (High-Level Shader Language)
**Meaning:** Microsoft's shading language for DirectX 11/12; compiles to DXBC/SPV and integrates with the D3D compiler pipeline.
**Usage:** "Our particle shaders are written in HLSL; the fxc compiler targets DXIL for the pipeline state."
**Related:** GLSL, Slang, DXBC, compile pipeline
**Plain:** Microsoft's programming language for writing shaders (small programs that decide how things look) for DirectX, Windows' graphics toolkit. Its code is turned into a format the graphics card can run.
**Simple:** A recipe written in one cookbook's style, which a specific kitchen understands and turns into the dish.

### GLSL (OpenGL Shading Language)
**Meaning:** The Khronos shading language for OpenGL and Vulkan; widely portable across platforms and APIs.
**Usage:** "GLSL compute shaders handle our fluid simulation; the SPIR-V backend feeds Vulkan."
**Related:** Vulkan, SPIR-V, cross-platform, OpenGL
**Plain:** A language for writing shaders (small programs that decide how things look) for the OpenGL and Vulkan graphics toolkits. It works across many devices and operating systems.
**Simple:** A recipe written in a common style that kitchens in many different countries can all follow.

### Slang
**Meaning:** An open-source shading language, compatible with most HLSL code and hosted by Khronos, with modules, generics and automatic differentiation. One source compiles to several targets, including SPIR-V, HLSL, GLSL, Metal, WGSL and CUDA.
**Usage:** "Slang lets us keep one shader source and build SPIR-V for Vulkan and Metal for the Mac version."
**Related:** HLSL, shader compilation, shader cross-compilation, WGSL
**Plain:** A newer language for writing shaders (small programs that decide how things look). You write the code once and it can be converted into several other shader languages.
**Simple:** You write a story once, and a translator turns it into English, Spanish and French editions automatically.

### material graph
**Meaning:** A node-based authoring interface that generates shader code (HLSL/GLSL) under the hood; artists connect textures and parameters visually.
**Usage:** "The material graph outputs PBR shaders; the artist adjusts roughness without touching code."
**Related:** node graph, shader generation, artist workflow, PBR
**Plain:** A visual editor where artists connect boxes for images and settings with lines, and the tool writes the shader code (the look-defining program) behind the scenes.
**Simple:** Snapping together puzzle pieces labeled "wood color" and "shiny" produces a polished table look, without writing anything.

### texture compression (BC / ASTC)
**Meaning:** Block-compressed texture formats: BC (S3TC) for DirectX, ASTC for modern GPUs; each offers different bit-rate/quality trade-offs.
**Usage:** "BC7 gives us high-quality HDR normal maps at 8bpp; ASTC is our go-to for mobile VR."
**Related:** BC1-BC7, ASTC, bit-rate, quality
**Plain:** Special ways of squeezing texture images into small fixed-size blocks the graphics card can read directly. Different formats trade file size against picture quality.
**Simple:** Packing clothes into vacuum bags: tighter squeezing saves suitcase room, but shirts come out more wrinkled.

### mip maps
**Meaning:** Precomputed down-sampled texture levels; the GPU selects the appropriate level based on distance to avoid aliasing and reduce memory bandwidth.
**Usage:** "Trilinear filtering with mip LOD bias reduces far-field shimmering on the ground plane."
**Related:** minification, anisotropy, LOD, texture bandwidth
**Plain:** Smaller, pre-shrunk copies of a texture image. The graphics card picks a smaller copy for faraway surfaces, which avoids flickering patterns and saves memory reading.
**Simple:** A billboard far down the road shows a simplified version of the poster, while up close you see the full detailed one.

### normal mapping
**Meaning:** A technique that stores perturbed surface normals in a texture to fake high-detail geometry without additional geometry.
**Usage:** "Tangent-space normal mapping adds surface detail; the artist paints detail in the normal channel."
**Related:** tangent basis, object-space, height map, bumps
**Plain:** An image stores tiny tilts for each spot on a surface, so lighting makes a flat surface look bumpy without adding real shape.
**Simple:** A flat wall painted with clever shading looks like rough bricks when light hits it, though you could slide your hand across it smoothly.

### parallax mapping
**Meaning:** A technique that offsets texture coordinates based on view direction to simulate depth from a height or normal map.
**Usage:** "Approximate parallax mapping gives the brick facade depth without extra geometry."
**Related:** depth illusion, view-dependent offset, relief mapping
**Plain:** Shifting where an image is read from based on viewing angle, so a flat surface seems to have depth, guided by a height image.
**Simple:** A flat sticker of a brick wall seems to have deep gaps between bricks as you walk past at an angle.

### decals
**Meaning:** Overlaid geometry or projected textures that stick to surfaces; used for bullet holes, blood spills, scorch marks.
**Usage:** "Projected decals on the wall respond to lighting; the shader blends them with the base material."
**Related:** projected texturing, surface adhesion, material override, fade distance
**Plain:** Images or extra pieces placed onto surfaces to add details like bullet holes, spills or burn marks.
**Simple:** A soccer ball hits a white wall in a game and leaves a muddy round mark stuck on it.

### subsurface scattering (SSS)
**Meaning:** A shading model that simulates light penetrating and scattering beneath a surface material (skin, wax, marble).
**Usage:** "SSS on the character's ear gives a realistic illuminated edge; the shader samples a radial profile."
**Related:** volume rendering, diffusion profile, skin shading, transmissive
**Plain:** A shading method that imitates light entering a material, spreading underneath the surface, and coming back out, as in skin, wax or marble.
**Simple:** Hold a flashlight behind your fingers and they glow red at the edges.

### anisotropy
**Meaning:** A material property that makes highlights stretch along a preferred direction (e.g., brushed metal, fur, fabric).
**Usage:** "Anisotropic roughness makes the metal look brushed; we modify the GGX distribution to stretch the lobe."
**Related:** highlight direction, GGX, cloth, fur rendering
**Plain:** A material quality that stretches shiny highlights along one direction, as seen on brushed metal, fur or fabric.
**Simple:** A brushed steel pot shows a long thin streak of light instead of a round shiny dot.

---
### vertex shader
**Meaning:** The shader stage transforming object-space vertices to clip space and passing per-vertex data to the fragment stage.
**Usage:** "Skinning happens in the vertex shader; the bone palette is packed into a texture."
**Related:** fragment shader, skinning, attributes, interpolation
**Plain:** The shader step that takes each corner point of a 3D shape, moves it to its spot on the screen, and passes data along to the pixel-coloring step.
**Simple:** Each pin on a cardboard model is moved to where it should appear on a photo, before anyone paints the picture.

### fragment shader (pixel shader)
**Meaning:** The per-pixel shader computing final color from interpolated varyings, textures, and lighting inputs.
**Usage:** "The whole PBR model lives in the fragment shader; vertex cost is trivial by comparison."
**Related:** vertex shader, BRDF, G-buffer, screen-space derivatives
**Plain:** The shader step that works out the final color of each pixel, using values blended from the shape's corners, images and lighting.
**Simple:** Painting a coloring page square by square, choosing each square's shade based on where the lamp is.

### tessellation shader stages (hull / domain shader)
**Meaning:** Hull shaders subdivide patches and domain shaders place the generated vertices, enabling displacement at tessellation time.
**Usage:** "Hull factors scale with distance so the terrain displacement doesn't explode up close."
**Related:** displacement mapping, LOD, patch subdivision, vertex shader
**Plain:** Two stages that add detail to surfaces: the first decides how finely to split each patch, and the second places the new points, which can then be pushed in or out.
**Simple:** One worker decides how many stitches a quilt square gets; another places each stitch, letting some puff up into bumps.

### compute shader use cases (GPU compute in shaders)
**Meaning:** General-purpose GPU work dispatched from the shader pipeline, such as particles, culling, and reduction passes.
**Usage:** "The compute shader culls instances against the frustum before the vertex stage ever sees them."
**Related:** GPU particles, async compute, dispatch, reduction pass
**Plain:** Ways to use general graphics card computing inside the drawing process, for jobs like moving particles, skipping unseen objects, or adding up large lists.
**Simple:** Before painting a crowd scene, an assistant crosses out everyone standing outside the camera's view.

### ray generation / closest-hit / miss shaders
**Meaning:** Shaders invoked per ray: generation spawns rays, closest-hit shades the nearest hit, and miss handles rays that hit nothing.
**Usage:** "Closest-hit writes only albedo and normal; the full shading happens in the G-buffer pass."
**Related:** ray tracing, path tracing, ray queries, payload
**Plain:** Shader programs that run for each light ray: one launches rays, one colors the nearest thing a ray hits, and one decides what happens when a ray hits nothing.
**Simple:** Throwing balls in a dark room: one person throws, another paints where each ball lands first, a third notes misses that fly out the window.

### shader permutation (shader variant explosion)
**Meaning:** All combinations of shader keywords compiled as separate programs; unchecked combinations cause compile hitching and memory bloat.
**Usage:** "Variant explosion hit 4,000 permutations; strip the unused feature combos."
**Related:** uber shader, shader keywords, PSO cache, compile hitch
**Plain:** Every combination of on/off shader features gets built as its own separate program. Too many combinations cause slow building, stutters and wasted memory.
**Simple:** A pizza shop pre-making every possible topping combination ends up with thousands of pizzas and no room in the fridge.

### uber shader
**Meaning:** One large shader handling many material features via branches and keywords, traded against variant count and instruction cost.
**Usage:** "The uber shader compiles once but every pixel pays for branches it doesn't need."
**Related:** shader permutation, material graph, branchless code
**Plain:** One big shader that handles many material features by checking switches, which means fewer separate programs but more work for every pixel.
**Simple:** A Swiss Army knife does everything, but it's heavier to carry than just the one tool you needed.

### shader bytecode (DXIL, SPIR-V)
**Meaning:** Intermediate shader assembly (DirectX IL or SPIR-V) compiled by the driver for the target hardware.
**Usage:** "The SPIR-V validates fine; the driver compiler is rejecting the DXIL path."
**Related:** shader model, driver compilation, HLSL, GLSL
**Plain:** A middle-step version of shader code that is not yet tied to one graphics card. The graphics driver then turns it into instructions for the specific hardware.
**Simple:** Sheet music any orchestra can read; each band then decides exactly how its own instruments play it.

### shader model levels (SM 5, SM 6.x)
**Meaning:** Capability tiers defining available shader features, from compute support to mesh shaders and ray tracing stages.
**Usage:** "Mesh shaders need SM 6.5; gate the feature at runtime for older cards."
**Related:** DXIL, capability bits, feature detection, SPIR-V
**Plain:** Numbered levels saying which shader features a graphics card supports, from general computing up to newer features like light-ray tracing.
**Simple:** A game's box says "requires level 6"; an older console only reaches level 5, so some features stay switched off.

### constant buffer (cbuffer, uniform buffer)
**Meaning:** A buffer of shader constants (matrices, light params) bound once per draw or per pass instead of per-parameter uniforms.
**Usage:** "Pack the per-object constants into one cbuffer; uniform-per-parameter was killing the batch."
**Related:** push constants, descriptor binding, per-draw data, root constants
**Plain:** A block of fixed values for shaders, such as positions and light settings, handed over all at once for each drawing step rather than one value at a time.
**Simple:** Handing the cook one tray with every ingredient instead of passing each spice separately.

### push constants (root constants)
**Meaning:** Small shader constants embedded directly in the command stream, cheap to update per draw without a buffer binding.
**Usage:** "Push the material index as a root constant; no descriptor churn for the common case."
**Related:** constant buffer, root signature, descriptor heap, per-draw constants
**Plain:** A few tiny values written directly into the list of drawing commands, making them very cheap to change for each object without setting up separate memory.
**Simple:** Scribbling "extra cheese" right on the order ticket instead of filing a whole separate form.

### shader resource view (SRV) and unordered access view (UAV)
**Meaning:** Views binding buffers or textures for reading (SRV) or read-write compute access (UAV) in shaders.
**Usage:** "The UAV fence is missing; the compute pass races the raster pass on that buffer."
**Related:** descriptors, bindless shading, compute shader, barriers
**Plain:** Ways of connecting memory to shaders: one type only allows reading, the other allows reading and writing during computing work.
**Simple:** A library book you may only read, versus a shared notebook where you can both read and write.

### sampler state (texture sampler settings)
**Meaning:** Filtering, wrapping, comparison, and anisotropy settings controlling how a texture is sampled in a shader.
**Usage:** "Sampler clamp versus wrap was the seam bug; the skybox edge bled black."
**Related:** texture filtering, mip bias, wrap modes, comparison sampler
**Plain:** Settings that control how a shader reads a texture image: how it smooths pixels, what happens past the edge, and how it handles slanted views.
**Simple:** A wallpaper roll either repeats the pattern past the edge or just stretches the last strip, depending on your choice.

### explicit texture LOD (textureLod, textureGrad)
**Meaning:** Sampling a texture at a chosen mip level or with explicit gradients instead of hardware-derived implicit LOD.
**Usage:** "Use textureLod in the shadow pass; implicit derivatives are garbage on divergent branches."
**Related:** screen-space derivatives, mip mapping, texture sampling
**Plain:** The shader chooses exactly which shrunken copy of a texture to read, or supplies its own size-change information, instead of letting the graphics card guess automatically.
**Simple:** You tell the printer exactly which photo size to use instead of letting it pick based on the frame.

### screen-space derivatives (ddx, ddy, fwidth)
**Meaning:** Per-pixel differences of a value across neighboring pixels, used for analytic AA, procedural detail fading, and normal perturbation.
**Usage:** "Fade the procedural detail by fwidth so it doesn't sparkle at distance."
**Related:** explicit texture LOD, analytic AA, procedural texturing
**Plain:** Values showing how much something changes from one pixel to its neighbor. Shaders use them to smooth edges, fade fine detail at a distance, and tweak lighting.
**Simple:** Far away, a striped floor's stripes get thinner than a pixel. The game sees colors jumping between neighboring pixels and blurs them so they stop flickering.

### barycentric coordinates (in fragment shading)
**Meaning:** Weights locating a fragment inside its triangle, used for wireframes, curvature debug views, and procedural variation.
**Usage:** "Barycentric debug view shows the tessellation; the interior is starved of vertices."
**Related:** interpolation, wireframe shading, tessellation
**Plain:** Three weights that say where a pixel sits inside its triangle, measured as closeness to each corner. They help draw wireframes, debug views and variations.
**Simple:** In a triangle-shaped park, you describe your spot as "mostly near the fountain, a bit near the gate, barely near the cafe."

### perspective-correct interpolation
**Meaning:** Interpolation corrected for perspective so attributes vary linearly in world space rather than screen space.
**Usage:** "Turn off perspective correction and the texture swims; hardware does it for free anyway."
**Related:** interpolation, varyings, texture distortion, rasterization
**Plain:** Blending values across a shape while accounting for depth, so textures and colors spread evenly on the actual 3D surface rather than evenly across the flat screen.
**Simple:** A checkered floor stretching away keeps its squares shrinking naturally with distance instead of looking warped and sliding.

### tangent-space normal mapping
**Meaning:** Perturbing lighting normals per-pixel with a tangent-space normal map for surface detail without extra geometry.
**Usage:** "Tangent-space normal maps carry the brick detail; geometry stays a flat box."
**Related:** MikkTSpace, normal mapping, tangents, derived normals
**Plain:** Lighting tilts stored in an image are measured relative to the surface itself, so each pixel's lighting can show detail without extra shape.
**Simple:** A sticker of rivets wraps around a curved pipe and still catches light correctly, wherever the pipe bends.

### MikkTSpace (standard tangent computation)
**Meaning:** The widely used algorithm for consistent tangent vectors, ensuring normal maps authored once look right in every DCC and engine.
**Usage:** "Tangents from MikkTSpace fixed the seam shading mismatch between the baker and the runtime."
**Related:** tangent-space normal mapping, normal map baking, seams
**Plain:** A widely used standard method for working out surface directions, so a bumpy-look image made in one tool appears the same in every other tool and game engine.
**Simple:** Two artists make a bumpy brick image in different programs; with the same agreed method, the bricks look equally bumpy in both.

### triplanar mapping
**Meaning:** Projecting a texture from three axis planes and blending by normal direction, avoiding UV seams on organic or hard-surface meshes.
**Usage:** "Triplanar rock killed the stretched cliffs; blend weights follow the world normal."
**Related:** world-space texturing, procedural texturing, UV seams, terrain materials
**Plain:** Projecting a texture from three directions and blending them based on which way each surface faces, avoiding stretched or seamed textures.
**Simple:** Spray-painting a rock statue from the front, side and top, so no face ends up smeared or blank.

### procedural texturing (shader-generated texture detail)
**Meaning:** Generating texture patterns (noise, wear, masks) in the shader instead of shipping image files.
**Usage:** "Procedural grunge in the shader saves 40 MB of textures on the concrete set."
**Related:** noise functions, fbm, domain warping, triplanar mapping
**Plain:** Creating texture patterns like noise, wear or masks with code inside the shader instead of storing image files.
**Simple:** Instead of printing wallpaper, a machine paints random rust spots fresh on each wall as it goes.

### value noise / Perlin / simplex / Worley noise
**Meaning:** Families of procedural noise: value and Perlin for smooth blotches, simplex as a faster gradient variant, Worley for cellular patterns.
**Usage:** "Worley noise drives the cracked mud; simplex handles the cloud layer."
**Related:** fbm, procedural texturing, domain warping, cellular patterns
**Plain:** Kinds of code-made random patterns: value and Perlin noise give smooth blotches, simplex is a faster smooth variant, and Worley creates cell-like patterns.
**Simple:** One pattern looks like fluffy clouds; another looks like cracked dry mud split into cells.

### fractal brownian motion (fbm)
**Meaning:** Summing noise octaves at decreasing amplitude and increasing frequency to create natural-looking multi-scale detail.
**Usage:** "Four-octave fbm on the rust mask reads well; six octaves just sparkle."
**Related:** noise functions, procedural texturing, domain warping, lacunarity
**Plain:** Adding several layers of noise, each with finer detail and less strength than the last, to create natural-looking patterns at many sizes.
**Simple:** A mountain outline: big peaks, then smaller bumps on them, then tiny rocky jags on those.

### domain warping
**Meaning:** Distorting noise coordinates with another noise field to break regularity and create marble-like or flame-like flow.
**Usage:** "Domain warping turned plain fbm into convincing malachite veins."
**Related:** fbm, noise functions, procedural texturing
**Plain:** Bending the input of a noise pattern using a second noise pattern, which breaks up regular shapes into swirling, flowing ones like marble or flames.
**Simple:** Stirring a cup of coffee with cream turns neat blobs into twisting marble swirls.

### signed distance fields in shaders (SDF shading)
**Meaning:** Using distance-to-edge values stored in textures to draw crisp shapes, soft shadows, and text at any scale.
**Usage:** "SDF text stays crisp at 4K from the same atlas that serves 720p."
**Related:** analytic AA, text rendering, soft particles, shape rendering
**Plain:** Storing, for each spot, its distance to a shape's edge, so shapes, soft shadows and text can be drawn sharply at any size.
**Simple:** Tiny letters on a game sign stay razor sharp even when you zoom right up to them.

---
### height-to-normal conversion (derived normal maps)
**Meaning:** Computing a normal map from a heightfield, either at authoring time or in the shader, to shade relief without geometry.
**Usage:** "Derive normals from the height in the shader; the artist only paints height."
**Related:** tangent-space normal mapping, displacement mapping, parallax occlusion mapping
**Plain:** Turning a height image (lighter means higher) into a surface direction image, either beforehand or in the shader, so surfaces look raised without extra shape.
**Simple:** An artist paints only light and dark spots for bumps, and the game makes them catch light like real dents.

### parallax occlusion mapping (POM)
**Meaning:** Ray-marching a heightfield in the fragment shader to shift UVs and fake deep relief, stronger than parallax mapping.
**Usage:** "POM on the cobblestones reads deep, but grazing angles tear at the silhouettes."
**Related:** parallax mapping, displacement mapping, heightmap, relief shading
**Plain:** The shader steps through a height image along the viewing direction to shift where it reads the texture, faking deep bumps more convincingly than simple parallax mapping.
**Simple:** Flat cobblestones look deeply raised as you walk past, though seen sideways the edges look wrong.

### displacement mapping (vertex displacement)
**Meaning:** Actually moving vertices along normals by a height texture, changing silhouettes, typically fed by a tessellation stage.
**Usage:** "Displacement needs tessellation density; on the low LOD the cliffs go smooth."
**Related:** tessellation shaders, parallax occlusion mapping, heightfield
**Plain:** Actually moving the points of a shape based on a height image, so outlines really change. It usually needs the shape split into many small pieces first.
**Simple:** A flat clay sheet pressed onto a mold gets real hills and valleys you can see from the side.

### metalness / roughness workflow
**Meaning:** The dominant PBR authoring model: metalness (0 dielectric, 1 metal) plus roughness controlling highlight spread.
**Usage:** "Metalness workflow: paint the metal mask once; rust and paint fall out of roughness."
**Related:** specular workflow, PBR, GGX, material authoring
**Plain:** The common way of describing realistic materials: one value says whether it's metal or not, and another says how rough it is, which controls how spread out shine looks.
**Simple:** Two sliders: one makes a spoon metal or plastic, the other makes it mirror-polished or dull.

### specular workflow (specular / glossiness)
**Meaning:** The alternative PBR model authoring specular intensity directly instead of deriving it from metalness, common in older engines.
**Usage:** "Specular workflow port was painful; every dielectric material needed its F0 repainted."
**Related:** metalness workflow, F0, PBR conversion
**Plain:** An alternative way of describing realistic materials where artists set shine strength directly instead of deriving it from a metal setting. Older engines often use it.
**Simple:** Instead of choosing "metal" or "plastic", you paint exactly how shiny each spot of the toy should be.

### clearcoat layer (clearcoat shading)
**Meaning:** A thin transparent top layer over a base material, producing a second sharp reflection like car paint or varnished wood.
**Usage:** "Clearcoat on the car paint gives that second tight highlight over the flake base."
**Related:** sheen layer, layered materials, specular, energy conservation
**Plain:** A thin clear layer on top of a material that adds a second sharp reflection, like car paint or varnished wood.
**Simple:** A red car shows its glittery paint underneath plus a separate crisp reflection of the sky on its glossy top.

### sheen layer (retro-reflective fuzz)
**Meaning:** A fabric-like retroreflective sheen at grazing angles, modeled as a grazing-boosted lobe over the base diffuse.
**Usage:** "Sheen makes the velvet read as velvet only at glancing angles; flat-on stays dark."
**Related:** clearcoat layer, cloth shading, grazing Fresnel, fuzz
**Plain:** A soft shine that appears when fabric is seen at shallow angles, added on top of the base color to imitate fuzzy materials like velvet.
**Simple:** A velvet cushion looks dark from straight above but glows softly along its edges from the side.

### anisotropic highlight (stretched specular)
**Meaning:** A specular lobe stretched along a tangent direction, producing brushed metal, hair, and vinyl highlights.
**Usage:** "Anisotropic highlights along the brush direction sell the machined aluminum."
**Related:** anisotropy, GGX, hair shading, brushed surfaces
**Plain:** A shiny highlight stretched along one direction, producing the look of brushed metal, hair or vinyl.
**Simple:** A brushed aluminum laptop lid shows a long streak of light following its fine grooves.

### cloth shading model
**Meaning:** Fabric shading combining sheen, wrap lighting, and anisotropic highlights for believable garments.
**Usage:** "Cloth shading on the cape: sheen at the folds, wrap in the shadowed side."
**Related:** sheen layer, wrap lighting, anisotropy, fabric translucency
**Plain:** A fabric shading approach combining soft edge shine, light wrapping into shadowed areas, and stretched highlights to make clothing look believable.
**Simple:** A hero's cape glows softly at its folds and never turns pitch black on the shadowed side.

### wrap lighting (subsurface approximation)
**Meaning:** Softening Lambertian wrap so light bleeds around the terminator, cheaply faking subsurface scattering for skin and wax.
**Usage:** "Wrap lighting on the skin shader fakes the SSS glow through the ear at sunset."
**Related:** subsurface scattering, terminator, translucent shading, skin
**Plain:** Letting light spread a little past where a surface stops facing the light, a cheap way to imitate light glowing through skin or wax.
**Simple:** A character's face at sunset has a warm soft edge where light meets shadow, instead of a sharp black line.

### translucent shading and thickness (SSS thickness term)
**Meaning:** A translucency term using light shining through thin geometry, modulated by a thickness map for leaves, ears, and wax.
**Usage:** "Thickness map makes the leaf glow where the sun is behind it."
**Related:** subsurface scattering, wrap lighting, transmission, backlighting
**Plain:** A shading term that lets light shine through thin parts of an object, controlled by a thickness image so thinner areas glow more, as in leaves, ears or wax.
**Simple:** A leaf glows bright green where the sun shines from behind, but its thick stem stays dark.

### eye shading (cornea, iris, sclera layers)
**Meaning:** Layered eye shading combining a sharp corneal highlight, detailed iris texture, and moist sclera specular.
**Usage:** "Eye shading lives or dies on the corneal highlight; kill it and the character looks dead."
**Related:** specular highlight, SSS, face shading, clearcoat
**Plain:** Shading eyes in layers: a sharp shiny spot on the clear front, a detailed colored iris, and a moist sheen on the white part.
**Simple:** A character's eyes get a tiny bright sparkle; remove it and they suddenly look lifeless.

### hair shading (Marschner-inspired approximation)
**Meaning:** Strand-based hair shading using shifted specular lobes (primary and secondary highlights) rather than surface BRDFs.
**Usage:** "Hair shading with two shifted lobes gives the twin-band highlight real hair has."
**Related:** anisotropic highlight, Kajiya-Kay, strand rendering, specular lobes
**Plain:** Shading hair as thin strands with two shifted shiny bands, instead of treating it like a solid surface.
**Simple:** A ponytail shows a bright white shine band and a fainter tinted band just below it, like real hair.

### toon / cel shader ramp bands
**Meaning:** Quantizing lighting into discrete bands with ramp textures, producing flat cartoon shading with hard terminators.
**Usage:** "The toon ramp has three bands; add a shadow tint band for the anime look."
**Related:** cel shading, ramp texture, outline shader, quantization
**Plain:** Lighting is cut into a few flat bands using a lookup strip, giving cartoon shading with hard lines between light and shadow.
**Simple:** A character's arm has exactly three shades, light, middle and dark, with sharp borders like an anime drawing.

### inverted-hull outline shader
**Meaning:** Drawing a backface-expanded black shell behind a mesh to fake a cartoon outline.
**Usage:** "Inverted hull outlines break on hard edges; try the fragment-depth outline instead."
**Related:** toon shading, outline pass, depth outline, cel shading
**Plain:** Drawing a slightly larger, inside-out black copy of a model behind it, so its edges peek out as a cartoon outline.
**Simple:** A cutout of a cat placed on a slightly bigger black cutout shows a neat black border all around.

### Fresnel rim effect
**Meaning:** Brightening at grazing view angles, from subtle rim light to strong wet or magical glow effects.
**Usage:** "Fresnel rim on the potion bottle sells the glass; on the character it just looks like frost."
**Related:** Schlick Fresnel, grazing angle, specular, rim lighting
**Plain:** Surfaces get brighter at edges seen from a shallow angle, used for anything from a subtle rim light to a wet or magical glow.
**Simple:** A glass potion bottle shows bright glowing edges while its middle looks clear.

### Schlick Fresnel equation (Fresnel approximation)
**Meaning:** The standard cheap approximation of Fresnel reflectance as a function of view angle and F0.
**Usage:** "Schlick with F0 0.04 for dielectrics; metals take their base color as F0."
**Related:** Fresnel rim effect, F0, GGX, PBR
**Plain:** A standard, cheap formula estimating how much a surface reflects depending on viewing angle and its base reflectiveness.
**Simple:** Look straight down into a lake and see the bottom; look across it and it reflects the sky like a mirror.

### GGX distribution (Trowbridge-Reitz)
**Meaning:** The microfacet normal distribution most modern PBR uses, relating roughness to the spread of reflection directions.
**Usage:** "GGX with roughness remapped; the old Beckmann highlights looked dead in comparison."
**Related:** Beckmann, Cook-Torrance, microfacet, roughness
**Plain:** The most common formula modern realistic shading uses to describe how roughness spreads out reflections across tiny surface bumps.
**Simple:** A glossy phone screen shows a tight sharp light spot; a scuffed plastic case spreads it into a wide soft glow.

### Beckmann distribution
**Meaning:** An older microfacet distribution with tighter highlights than GGX, still seen in legacy and mobile shaders.
**Usage:** "Beckmann on the mobile path saves instructions; GGX is only on the desktop preset."
**Related:** GGX, Blinn-Phong, microfacet models
**Plain:** An older formula for how tiny surface bumps spread reflections, producing tighter highlights than the newer common formula. It still appears in older and phone game shaders.
**Simple:** A shiny marble shows a small crisp light dot with barely any soft glow spreading around it.

### Blinn-Phong and Phong models
**Meaning:** Classic empirical specular models using reflected-vector or half-vector alignment, predating physically based shading.
**Usage:** "Blinn-Phong is fine for the stylized props; PBR only matters on the hero assets."
**Related:** Lambert diffuse, GGX, legacy shading, specular exponent
**Plain:** Classic shine formulas based on matching the light's bounce direction with the viewing direction. They came before realistic, physics-based shading.
**Simple:** A cartoon apple gets a simple white shiny dot that moves as you turn your head.

### Lambert diffuse and Burley diffuse
**Meaning:** Lambert is constant diffuse; Burley's Disney diffuse adds retroreflection and roughness effects for more believable cloth and skin.
**Usage:** "Burley diffuse stopped the terminator going dead-black on the fabric."
**Related:** Cook-Torrance, cloth shading, wrap lighting, sheen
**Plain:** Two ways to shade matte surfaces: Lambert gives an even soft brightness, while Burley adds roughness effects and brighter edges for more believable cloth and skin.
**Simple:** A cotton shirt in a game keeps a soft glow along its shadowed edge instead of fading into flat black.

### Cook-Torrance specular model
**Meaning:** The microfacet specular model combining distribution, geometry, and Fresnel terms (DGF) used by most PBR implementations.
**Usage:** "Our Cook-Torrance splits into D, G, F functions shared by every material."
**Related:** GGX, Smith geometry, Schlick Fresnel, microfacet
**Plain:** The standard formula for realistic shine, combining three parts: how tiny bumps spread light, how they shadow each other, and how reflection changes with angle.
**Simple:** A shiny car's look comes from three checks: surface roughness, bumps shading each other, and stronger reflections at shallow angles.

### Smith geometry term (shadowing-masking function)
**Meaning:** The G term accounting for microfacets shadowing and masking each other, preventing energy gain at grazing angles.
**Usage:** "Without Smith G the metal blows out white at grazing angles."
**Related:** Cook-Torrance, GGX, energy conservation
**Plain:** A lighting formula part that accounts for tiny bumps on a surface blocking light from each other. Without it, surfaces seen at a very low angle wrongly look brighter than physics allows.
**Simple:** Light skims across a rough metal table. Tiny ridges shade their neighbours, so the edge glows softly instead of flaring bright white.

### energy compensation for multi-scattering (specular energy conservation)
**Meaning:** Adding back energy lost to single-scattering microfacet models, brightening rough metals and dielectrics at grazing angles.
**Usage:** "Multi-scattering compensation fixed the dull rough gold; single-scatter GGX was leaking energy."
**Related:** Smith geometry, GGX, environment BRDF, metals
**Plain:** A fix that adds back light that simple roughness models lose when light bounces several times between tiny bumps. Rough metals and shiny plastics then look brighter, especially when seen at low angles.
**Simple:** A rough gold coin looked dull on screen because bounced light was ignored. Adding that light back made it glow warm gold.

### environment BRDF LUT (precomputed specular LUT)
**Meaning:** A lookup texture integrating specular BRDF over the hemisphere per roughness and view angle, used for image-based lighting.
**Usage:** "The split-sum LUT approximates the env specular; close enough with a good PMREM."
**Related:** prefiltered environment map, PMREM, IBL, split-sum approximation
**Plain:** A small precomputed image that stores how shiny reflections behave for each roughness level and viewing angle. Lighting code looks values up in it instead of doing heavy math for every pixel.
**Simple:** Like a times table taped to the wall: instead of multiplying every time, you glance at the chart and read the answer.

### prefiltered environment map (PMREM mips)
**Meaning:** An environment map pre-blurred into mip levels by roughness, sampled per-pixel for glossy reflections.
**Usage:** "PMREM blur chain makes rough surfaces reflect correctly without tracing."
**Related:** environment BRDF LUT, cubemap, IBL, roughness mips
**Plain:** A picture of the surroundings saved in several copies, each blurrier than the last. Smooth surfaces read the sharp copy and rough surfaces read a blurry one to get matching reflections.
**Simple:** A polished car mirrors the trees sharply, while a scuffed bucket next to it shows only soft green blobs from the same scene.

### cubemap sampling and seam handling
**Meaning:** Sampling a cubemap across face edges; seams appear unless filtering and cube size are handled carefully.
**Usage:** "Seam line down the sky reflection; the cubemap needs proper mip padding."
**Related:** prefiltered environment map, reflection probe, cube seams
**Plain:** Reading colours from a cube-shaped picture of the surroundings (six square faces). Where two faces meet, a visible line can appear unless the edges are blended and sized carefully.
**Simple:** Six photos are folded into a box around a game sky. A thin line shows where two photos meet, like a badly hung wallpaper seam.

### screen-space subsurface scattering (separable SSS)
**Meaning:** Approximating light spreading under the skin by blurring the diffuse lighting in screen space with a scattering profile, masked to subsurface materials.
**Usage:** "The screen-space SSS radius is in pixels, so the face goes waxy in close-ups; scale it with depth."
**Related:** subsurface scattering, skin shading, translucent shading and thickness
**Plain:** Faking light that soaks into skin and spreads out by softly blurring the lighting of finished image pixels, following a pattern of how far light travels, only on skin-like materials.
**Simple:** Shine a torch at your fingertip and it glows red around the edges. A game mimics this by gently smudging the light on faces.

### skin shading
**Meaning:** The shading model for human skin: subsurface scattering for soft red falloff, two specular lobes for the oily layer, and micro-detail for pores.
**Usage:** "The faces look like plastic because the skin uses one specular lobe; add the second, rougher one."
**Related:** screen-space subsurface scattering, eye shading, wrap lighting
**Plain:** The recipe for making skin look real: light that spreads softly under the surface with a reddish glow, two layers of shine for oily skin, and tiny pore detail.
**Simple:** A game face looked like a plastic doll. Adding a soft red glow, a faint oily sheen and tiny pores made it look alive.

### ray marching (sphere tracing)
**Meaning:** Rendering by stepping along a ray in increments and sampling a field at each step. Sphere tracing uses a signed distance field to take the largest safe step, enabling fractals, clouds, fog volumes and soft shapes without triangles.
**Usage:** "The clouds are ray marched through a 3D noise texture with 64 steps, then upscaled."
**Related:** Signed Distance Field (SDF), signed distance fields in shaders (SDF shading), volumetric fog
**Plain:** A drawing method that walks along each line of sight in small steps, checking at each step whether it has hit something or passed through fog.
**Simple:** Walking through a dark room with your arm out, taking steps as big as the distance to the nearest wall allows.

### texture filtering (point, bilinear, trilinear)
**Meaning:** How the GPU computes a color when a texture is sampled between texels or at a different scale. Point (nearest) filtering keeps hard pixel edges, bilinear blends four texels, and trilinear also blends between mip levels; anisotropic improves oblique angles.
**Usage:** "Set the sprite atlas to point filtering or the pixel art will look blurry."
**Related:** mip maps, sampler state (texture sampler settings), anisotropic filtering (AF) as texture anti-aliasing
**Plain:** The rule that decides how a picture on a 3D surface looks when stretched or shrunk: blocky and crisp, or smooth and blended.
**Simple:** Enlarging a small photo: either you see chunky squares, or the squares are softened into a smooth blur.

### material blend mode (opaque, masked, translucent)
**Meaning:** A material setting that defines how its pixels combine with what is behind: opaque writes fully, masked discards pixels below an alpha threshold, and translucent blends. It controls sorting, depth writes, lighting support and cost.
**Usage:** "Switch the leaves from translucent to masked so they sort correctly and write depth."
**Related:** alpha testing (cutout), blending / alpha blending, order-independent transparency (OIT), premultiplied alpha and additive blending
**Plain:** A setting that says whether a surface is solid, has see-through cut-out holes, or is partly see-through like glass.
**Simple:** A wall, a lace curtain and a tinted window: three ways to block what is behind.

### premultiplied alpha and additive blending
**Meaning:** Additive blending adds a surface's colour to what is behind, making it brighter, which suits glows and fire. Premultiplied alpha stores colour already multiplied by opacity, giving correct filtering and compositing and letting one blend state do both.
**Usage:** "Use premultiplied alpha for the sparks so they can be both additive and occluding without fringes."
**Related:** blending / alpha blending, material blend mode (opaque, masked, translucent), particle system (emitter), bloom
**Plain:** Two ways of mixing see-through effects with the picture behind: adding light to make things glow, or storing colours so soft edges mix cleanly.
**Simple:** A torch beam only adds light to a wall; a frosted window both hides part of the view and adds its own colour.

### dissolve shader (noise-threshold dissolve)
**Meaning:** An effect that makes an object disappear or appear by comparing a noise texture against an animated threshold and discarding pixels below it, often adding a glowing edge band near the threshold.
**Usage:** "Enemies dissolve on death: noise threshold from 0 to 1 over a second with an orange edge."
**Related:** alpha testing (cutout), value noise / Perlin / simplex / Worley noise, step and smoothstep, emissive
**Plain:** A visual effect where an object breaks up into patchy holes and vanishes, often with glowing edges, like burning paper.
**Simple:** A sheet of paper held over a flame, holes spreading with glowing edges until it's gone.

### unlit shader
**Meaning:** A shader that outputs colour without computing scene lighting, shadows or reflections. It is cheap and used for UI, skies, emissive effects, particles and stylized looks where lighting is painted in.
**Usage:** "The hologram uses an unlit shader so the shadows don't darken it."
**Related:** shading model (lit, unlit, subsurface, cloth), emissive, toon / cel shader ramp bands, non-photorealistic rendering (NPR, stylized rendering)
**Plain:** A surface look that ignores lights and shadows in the scene, always showing its colours exactly as given.
**Simple:** A glow-in-the-dark sticker that looks the same in a bright room or a dark one.

### vertex animation texture (VAT)
**Meaning:** A technique that bakes per-frame vertex positions and normals of an animation or simulation into textures, which the vertex shader reads to play it back cheaply on the GPU, ideal for crowds, destruction and fluids.
**Usage:** "The building collapse is a VAT, so it costs one draw call and no physics at runtime."
**Related:** vertex shader, GPU instancing, skeletal animation, texture baking
**Plain:** Recording how every point of a 3D model moves into an image, so the graphics card can replay the animation very cheaply.
**Simple:** A flipbook where each page records where every dot of a drawing sits, replayed by flipping.

### vertex colors (vertex color painting)
**Meaning:** Colour or data values stored per mesh vertex and interpolated across triangles. Shaders often use the channels as masks, such as blending moss onto rocks, wind strength on foliage or ambient occlusion.
**Usage:** "Paint red vertex colour where the moss goes and the material blends it in."
**Related:** vertex buffer, terrain blending, world position offset (WPO, vertex offset), texture masking
**Plain:** Colours or values stored at each corner point of a 3D model, which the look of the surface can use, for example to know where to add moss.
**Simple:** Dabbing paint on the corners of a tile and letting the colour fade smoothly between them.

### texture arrays (2D array textures)
**Meaning:** A single GPU texture resource holding a stack of same-sized, same-format 2D slices, sampled with a slice index. It avoids atlas bleeding and lets many materials or terrain layers share one binding.
**Usage:** "Terrain layers live in a texture array, so one shader can index all sixteen."
**Related:** texture atlas (packing), terrain splatmap (texture splatting), volume textures (3D textures), bindless resources
**Plain:** One texture that holds a stack of same-sized images, so the game can pick any of them by number.
**Simple:** A ring binder of identical-sized photos where you just say 'page 7'.

### volume textures (3D textures)
**Meaning:** Textures with width, height and depth, sampled with three coordinates and filtered in all three. They store volumetric fog, 3D noise, colour-grading LUTs, vector fields and baked volumetric simulations.
**Usage:** "The colour grade is a 32-cubed volume texture LUT sampled at the end of post."
**Related:** volumetric fog, color grading (LUT), texture arrays (2D array textures), value noise / Perlin / simplex / Worley noise
**Plain:** Textures that fill a block of space instead of a flat sheet, used for things like fog, smoke or colour adjustments.
**Simple:** A stack of see-through slides that together describe a whole cloud, not just one flat picture.

### step and smoothstep (shader thresholds)
**Meaning:** Shader functions for thresholding: step(edge, x) returns 0 or 1 depending on whether x is below the edge, and smoothstep(a, b, x) returns a smooth S-curve from 0 to 1 between two edges.
**Usage:** "Use smoothstep instead of step on the dissolve edge to get rid of the aliasing."
**Related:** linear interpolation (lerp, inverse lerp, remap), saturate (clamp to 0-1), dissolve shader (noise-threshold dissolve), easing curves (bezier tangents)
**Plain:** Two basic math tools in graphics code: one flips sharply from off to on at a point, the other fades smoothly from off to on.
**Simple:** A light switch versus a dimmer you turn slowly between two marks.

### swizzling (vector component swizzling)
**Meaning:** Shader syntax that selects, reorders or repeats vector components by name, such as v.xyz, c.bgr or v.xxxx, which compiles to near-free register operations.
**Usage:** "Just swizzle it to .zyx instead of building a new float3."
**Related:** HLSL (High-Level Shader Language), GLSL (OpenGL Shading Language), vector, texture swizzle (texture tiling swizzle)
**Plain:** A shortcut in graphics code for picking and rearranging the parts of a group of numbers, like taking colour channels in a different order.
**Simple:** Rearranging a phone number's digits by naming their positions: give me the third, then the first.

### UV panning (scrolling UVs, panner)
**Meaning:** Animating texture coordinates by adding time multiplied by a speed, so a texture scrolls across a surface. It is a cheap staple for water, lava, conveyor belts, energy beams and VFX.
**Usage:** "The waterfall is just two panning normal maps at different speeds."
**Related:** UV mapping (UV unwrapping, UV coordinates), flow map, UV distortion (noise-offset UVs), tiling and offset (UV scale and translation)
**Plain:** Sliding an image across a surface over time so it looks like it is moving, such as water flowing or lava creeping.
**Simple:** A treadmill belt with a painted pattern that seems to stream past while the machine stays put.

### UV distortion (noise-offset UVs)
**Meaning:** Offsetting texture coordinates by values from a noise, normal or flow texture before sampling, so the sampled image wobbles or warps. It is used for heat haze, water, magic and stylized fire.
**Usage:** "Distort the fire UVs with a scrolling noise so the flames don't look like a sticker."
**Related:** UV panning (scrolling UVs, panner), flow map, heat shimmer (heat haze), distortion pass (screen-space distortion)
**Plain:** Wobbling where a surface reads its image from, so the picture looks wavy, like looking through water or hot air.
**Simple:** Looking at a poster through a rippled glass shower door.

### world position offset (WPO, vertex offset)
**Meaning:** A material output that moves vertices in world space inside the vertex shader, for effects such as wind sway, waves and wobble without changing the mesh. The name comes from Unreal; other engines call it vertex offset or displacement.
**Usage:** "The foliage sways with world position offset driven by a global wind texture."
**Related:** vertex shader, vertex colors (vertex color painting), vertex animation texture (VAT), tessellation shader stages (hull / domain shader)
**Plain:** A way for the surface look of an object to also move its shape slightly, so trees sway or water waves without extra animation.
**Simple:** Blowing on a field of paper grass cut-outs so each blade bends, without making new grass.

### world-aligned texturing (world-space UVs)
**Meaning:** Sampling textures using world position instead of the mesh's UVs, so patterns tile continuously across separate objects and stay consistent when they are scaled. Triplanar mapping is the common three-axis form.
**Usage:** "Use world-aligned texturing on the modular walls so the brick lines up across pieces."
**Related:** triplanar mapping, UV mapping (UV unwrapping, UV coordinates), texture bombing (anti-tiling, stochastic texturing), tiling and offset (UV scale and translation)
**Plain:** Placing a texture based on where something is in the world, not on the object itself, so the pattern lines up across neighbouring pieces.
**Simple:** Wallpaper hung across a whole room, so the pattern flows from one wall panel to the next.

### depth intersection highlight (intersection glow)
**Meaning:** An effect that compares a surface's depth with the scene depth behind it and brightens or adds foam where the gap is small, highlighting where it meets other geometry, as on force fields, shields and shorelines.
**Usage:** "The shield glows where it cuts the floor using a depth intersection highlight."
**Related:** soft particles (depth fade), hologram and force field shaders, scene depth, Fresnel rim effect
**Plain:** A glow or foam line drawn where a surface touches other objects, like the bright edge where a force field meets the ground.
**Simple:** Foam forming exactly where waves meet the rocks.

### scene color sampling (grab pass, opaque texture)
**Meaning:** Reading a copy of the already-rendered opaque scene from inside a transparent material, so it can offset or tint what is behind it for refraction, distortion and frosted glass. Engines expose it as a grab pass, opaque texture or scene color node.
**Usage:** "The water refracts by sampling scene color with a normal-map offset."
**Related:** refraction, glass and refraction shaders, distortion pass (screen-space distortion), render texture (render to texture, RTT)
**Plain:** Letting a see-through surface look at the picture already drawn behind it, so it can bend or blur it like real glass or water.
**Simple:** Holding a magnifying glass over a page: what you see is the page, bent.

### gradient mapping (color ramp)
**Meaning:** Remapping a grayscale value through a colour gradient texture or curve, so one grayscale mask can produce rich colouring. It is cheap and common in VFX, stylized art and recolouring variants.
**Usage:** "The fire is one grayscale flipbook with a gradient map from white through orange to smoke."
**Related:** toon / cel shader ramp bands, palette swap (color swap shader), color grading (LUT), flipbook texture (sprite sheet animation)
**Plain:** Turning shades of grey into colours by looking each shade up on a colour strip, like dark grey to red and light grey to yellow.
**Simple:** A paint-by-numbers where 1 means dark red, 2 means orange and 3 means yellow.

### palette swap (color swap shader)
**Meaning:** Recolouring sprites or materials by replacing their colours through an index or lookup table, producing variants such as enemy tiers or team colours without new textures. It originated with indexed-colour hardware.
**Usage:** "The elite goblins are just a palette swap of the regular ones."
**Related:** gradient mapping (color ramp), palette mode, sprite, color grading (LUT)
**Plain:** Changing a character's colours by swapping its colour list, so the same drawing can appear as, say, a red or a blue version.
**Simple:** The same T-shirt design printed in red for one team and blue for another.

### shading model (lit, unlit, subsurface, cloth)
**Meaning:** A per-material choice of which lighting equation the renderer uses, such as default lit, unlit, subsurface, clear coat, hair or cloth, each tuned to how a class of surfaces interacts with light.
**Usage:** "Set the skin to the subsurface shading model; default lit makes it look like plastic."
**Related:** physically based rendering (PBR), cloth shading model, subsurface scattering (SSS), unlit shader
**Plain:** The kind of light behaviour a surface uses in a game engine, for example ordinary, skin-like, fabric-like or ignoring light.
**Simple:** Choosing whether a model is made of plastic, skin or velvet before shining a lamp on it.

### non-photorealistic rendering (NPR, stylized rendering)
**Meaning:** Rendering aimed at artistic styles rather than physical realism, such as toon shading, outlines, painterly, watercolour or sketch looks, often built on custom lighting ramps and post-processing.
**Usage:** "The art direction is NPR, so we tune lighting ramps by eye, not by physics."
**Related:** toon / cel shader ramp bands, inverted-hull outline shader, hatching and painterly shaders, physically based rendering (PBR)
**Plain:** Drawing a game to look like a cartoon, painting or sketch instead of like a photograph.
**Simple:** A comic book version of a city instead of a photo of it.

### PS1-style rendering (vertex snapping, affine textures)
**Meaning:** A retro look imitating mid-1990s console 3D: vertices snapped to a coarse pixel grid so models jitter, affine texture mapping that warps textures, low resolution, dithering and no texture filtering.
**Usage:** "For the PS1-style look we snap vertices to a 320x240 grid and turn off perspective correction."
**Related:** affine transformation, ordered dithering (Bayer matrix), pixel art, texture filtering
**Plain:** A deliberate old-fashioned look that copies early 3D games, with wobbly shapes, stretchy textures and chunky pixels.
**Simple:** A new film shot to look like a grainy 1990s home video on purpose.

### ordered dithering (Bayer matrix)
**Meaning:** Dithering that compares each pixel against a repeating threshold matrix, typically a Bayer matrix, to turn smooth gradients into fixed patterns of on/off pixels. It is used for retro looks, low-colour output and dithered transparency.
**Usage:** "Dither the shading with a 4x4 Bayer matrix to get that limited-palette look."
**Related:** dithering, blue-noise sampling pattern (spatial dithering pattern), dithered transparency (screen-door transparency), PS1-style rendering (vertex snapping, affine textures)
**Plain:** A way of faking in-between shades with only a few colours by arranging dots in a regular pattern.
**Simple:** Newspaper photos made of tiny dots that look grey from a distance.

### dithered transparency (screen-door transparency)
**Meaning:** Faking transparency by discarding a pattern of pixels so more of the background shows through, instead of blending. It avoids sorting and keeps depth writes; temporal anti-aliasing often smooths the pattern into a soft fade.
**Usage:** "Fade the LOD with dithered transparency so we don't need a sorted translucent pass."
**Related:** dithered LOD transition (LOD crossfade), alpha testing (cutout), ordered dithering (Bayer matrix), TAA (temporal anti-aliasing)
**Plain:** Making something look see-through by leaving out some of its dots in a pattern, so what is behind peeks through the gaps.
**Simple:** A mesh screen door: solid wires, yet from a step back you see the garden through it.

### camera occlusion fade (see-through walls)
**Meaning:** Detecting geometry between the camera and the player character, usually with raycasts or a screen-space mask, and fading or dithering it out so the character stays visible.
**Usage:** "Use camera occlusion fade on the roofs so the player is visible inside buildings."
**Related:** dithered transparency (screen-door transparency), raycasting (raycast, line trace), camera collision, x-ray silhouette (occluded outline)
**Plain:** When a wall gets between the game camera and your character, the wall turns see-through so you can still see yourself.
**Simple:** Trees in a model town that you lift away whenever they block your view of the toy car.

### x-ray silhouette (occluded outline)
**Meaning:** Drawing a character's colored outline or silhouette when it is hidden behind other geometry, using a depth test set to pass only when occluded or a stencil mask, so players can track allies, enemies or themselves.
**Usage:** "Teammates get an x-ray silhouette when they're behind walls."
**Related:** stencil test / stencil buffer, depth buffer (depth-stencil buffer), camera occlusion fade (see-through walls), outline shader
**Plain:** Showing a coloured shape of a character through walls, so you know where they are even when something blocks the view.
**Simple:** Seeing someone's shadow on a curtain and knowing exactly where they're standing.

### shell texturing (fur shells)
**Meaning:** Rendering fur, grass or moss by drawing a mesh many times as slightly inflated layers, each masked by noise with increasing cutoff, so the stacked layers read as strands.
**Usage:** "The fur is 24 shells; past that the fill-rate cost on the GPU explodes."
**Related:** fur and hair rendering, alpha testing (cutout), grass blades, fill rate (pixel fill rate)
**Plain:** Making fur or grass by stacking many thin see-through copies of a surface, each with a few more holes, so together they look like strands.
**Simple:** A stack of see-through sheets each dotted in the same places, which together look like a carpet of tiny pillars.

### interior mapping (fake interiors)
**Meaning:** A shader technique that simulates rooms behind building windows by raytracing a virtual box inside each window cell and sampling wall, floor and ceiling textures or a cubemap, without any interior geometry.
**Usage:** "Every skyscraper window uses interior mapping, so the city has rooms with zero extra meshes."
**Related:** parallax mapping, cubemap, box projection (parallax-corrected cubemap), parallax occlusion mapping (POM)
**Plain:** A trick that paints a believable room behind each window of a building, with depth that changes as you move, though the room doesn't exist.
**Simple:** A shoebox diorama glued behind a window, except it's painted on the glass and still looks deep.

### glass and refraction shaders
**Meaning:** Materials for windows, bottles and liquids that combine Fresnel reflection, screen-space or cubemap refraction, absorption tint and roughness blur to imitate glass and water.
**Usage:** "The bottle shader mixes a Fresnel reflection with scene-color refraction and a green tint."
**Related:** refraction, scene color sampling (grab pass, opaque texture), Fresnel rim effect, material blend mode (opaque, masked, translucent)
**Plain:** Surface looks that make objects behave like glass or water: shiny at angles, slightly tinted, and bending what is behind them.
**Simple:** Looking through a glass of water: the straw behind seems bent and your reflection shows at the edges.

### texture sampling wrap modes (repeat, clamp, mirror)
**Meaning:** Sampler address modes that decide what a texture returns for coordinates outside the 0 to 1 range: repeat tiles it, clamp extends the edge pixels, mirror flips each tile, and border returns a fixed color.
**Usage:** "The decal streaks because the sampler is set to repeat; use clamp."
**Related:** sampler state (texture sampler settings), UV mapping (UV unwrapping, UV coordinates), tiling and offset (UV scale and translation), texture filtering
**Plain:** Settings that decide what a picture does when a surface asks for a spot past its edge: repeat itself, stretch its border, or flip.
**Simple:** Wallpaper that either repeats, stretches its last strip, or alternates mirrored panels.

### tiling and offset (UV scale and translation)
**Meaning:** Basic material parameters that multiply texture coordinates to repeat a texture more or fewer times (tiling) and add to them to shift it (offset). Animating the offset gives UV panning.
**Usage:** "Set tiling to 4 so the floor tiles aren't the size of a door."
**Related:** UV mapping (UV unwrapping, UV coordinates), texture sampling wrap modes (repeat, clamp, mirror), UV panning (scrolling UVs, panner), texture bombing (anti-tiling, stochastic texturing)
**Plain:** Two simple settings: how many times a picture repeats across a surface, and how far it is slid over.
**Simple:** Choosing how many floor tiles fit across a kitchen and where the first one starts.

### matcap (material capture)
**Meaning:** A shading technique that colours a surface by looking up a pre-rendered or painted sphere image using the view-space normal. It captures lighting and material in one texture, so it is very cheap, but the lighting moves with the camera.
**Usage:** "The sculpt preview uses a clay matcap; it's cheap and reads shape well."
**Related:** unlit shader, non-photorealistic rendering (NPR, stylized rendering), normal mapping, environment map
**Plain:** Shading an object by copying colours from a single picture of a lit ball, so any shape looks like it's made of that material.
**Simple:** Painting a statue by checking each spot against a photo of a shiny ball and copying the matching colour.

### saturate (clamp to 0-1)
**Meaning:** An HLSL intrinsic that clamps a value to the 0 to 1 range, often free on GPUs as an instruction modifier. It is used everywhere in shaders to keep lighting terms, masks and blend weights valid.
**Usage:** "Saturate the dot product so back faces don't get negative light."
**Related:** step and smoothstep (shader thresholds), linear interpolation (lerp, inverse lerp, remap), HLSL (High-Level Shader Language), clamp
**Plain:** A tiny function in graphics code that keeps a number between 0 and 1, cutting off anything below or above.
**Simple:** A glass that can't be less than empty or more than full; extra just spills off.

### pixel depth offset (PDO)
**Meaning:** Writing a modified depth value per pixel from a material, pushing pixels slightly deeper so that intersections with terrain or other meshes become soft, jittered blends instead of hard seams.
**Usage:** "Add pixel depth offset to the rocks so they blend into the landscape."
**Related:** terrain blending, depth buffer (depth-stencil buffer), dithered transparency (screen-door transparency), parallax occlusion mapping (POM)
**Plain:** A trick that nudges how far away each dot of a surface seems, so where a rock meets the ground looks blended instead of sharply cut.
**Simple:** Smudging the seam where two clay pieces meet so you can't tell where one ends.

### half-Lambert (Half Lambert lighting)
**Meaning:** A diffuse lighting term that remaps N·L from the range -1 to 1 into 0 to 1 and usually squares it, so light wraps around the dark side of objects. It softens shading and is a staple of stylized characters.
**Usage:** "Half-Lambert keeps the characters' shadow sides from going pitch black."
**Related:** Lambert diffuse and Burley diffuse, wrap lighting (subsurface approximation), toon / cel shader ramp bands, non-photorealistic rendering (NPR, stylized rendering)
**Plain:** A softer way to light objects in a game, where the shadowed side gets a bit of light too, so characters never look too harsh.
**Simple:** Lighting a face with a lamp plus a white card on the other side to soften shadows.

### anime-style face shading (SDF face shadow)
**Meaning:** Stylized face lighting that uses a hand-authored threshold map, often a signed distance field, to decide where the shadow edge falls for each light direction, instead of using geometric normals that create messy shadows on faces.
**Usage:** "The face uses an SDF shadow map so the nose shadow sweeps cleanly as the light turns."
**Related:** toon / cel shader ramp bands, signed distance fields in shaders (SDF shading), non-photorealistic rendering (NPR, stylized rendering), half-Lambert (Half Lambert lighting)
**Plain:** A way to light cartoon-style faces with clean, deliberate shadow shapes drawn by artists, instead of the messy shadows real lighting would create.
**Simple:** An illustrator choosing exactly where a face's shadow falls, rather than tracing a real photo.

### hatching and painterly shaders
**Meaning:** Non-photorealistic shaders that imitate pen hatching, using tonal art maps of stroke textures chosen by brightness, or brush painting, using filters such as Kuwahara to flatten detail into paint-like strokes.
**Usage:** "Darker areas switch to denser hatching textures from the tonal art map."
**Related:** non-photorealistic rendering (NPR, stylized rendering), post-process cel-shading / toon pipeline, gradient mapping (color ramp), post-processing
**Plain:** Graphics effects that make a game look like a pen drawing with crossed lines, or like a painting with brush strokes.
**Simple:** A sketch artist shading darker spots with more crossed lines.

### hologram and force field shaders
**Meaning:** Common effect shaders that combine a Fresnel rim glow, scrolling scanlines or noise, transparency or additive blending, flicker and a depth intersection highlight to sell holograms, shields and energy barriers.
**Usage:** "The force field is Fresnel rim plus scrolling hex pattern plus intersection glow."
**Related:** Fresnel rim effect, depth intersection highlight (intersection glow), UV panning (scrolling UVs, panner), premultiplied alpha and additive blending
**Plain:** Effects that make objects look like glowing sci-fi projections or energy shields, with bright edges, moving lines and flicker.
**Simple:** A ghostly blue projection like in sci-fi films, with lines rolling across it.

### reoriented normal mapping (normal map blending)
**Meaning:** A method for combining a detail normal map with a base normal map that rotates the detail normal into the frame of the base normal, preserving both. Simpler approaches such as UDN and whiteout blending are cheaper but flatten detail.
**Usage:** "Blend the detail normal with RNM; linear blending was flattening the bumps."
**Related:** normal mapping, tangent-space normal mapping, detail texture, height-to-normal conversion (derived normal maps)
**Plain:** A correct way to combine two bumpy-surface images, like large dents and fine scratches, so both remain visible.
**Simple:** Laying fine fabric over a lumpy cushion so you still feel both the lumps and the weave.

### MaterialX
**Meaning:** An open standard and library for describing materials and look-development node graphs so they can move between authoring tools, renderers and engines while keeping their appearance.
**Usage:** "We export the shader networks as MaterialX so lookdev and the engine stay in sync."
**Related:** OpenPBR, material graph, physically based rendering (PBR), USD (Universal Scene Description)
**Plain:** A shared file format for describing what surfaces look like, so they look the same across different 3D programs.
**Simple:** A recipe card format that any kitchen can read, so the dish tastes the same everywhere.

### OpenPBR
**Meaning:** An open physically based surface shading model specification, developed under the Academy Software Foundation, that unifies Autodesk Standard Surface and Adobe Standard Material into one standard for portable materials.
**Usage:** "We map our master material to OpenPBR parameters so assets render consistently in DCC tools."
**Related:** MaterialX, physically based rendering (PBR), BRDF / BSDF (BRDF/BSDF), shading model (lit, unlit, subsurface, cloth)
**Plain:** A shared, public definition of how realistic surfaces should react to light, so different programs show the same material alike.
**Simple:** A common rulebook so paint looks the same whichever brand of lamp you shine on it.

### normal matrix (inverse transpose)
**Meaning:** The matrix used to transform surface normals: the inverse transpose of the model matrix's upper 3 by 3 part. With non-uniform scaling the ordinary matrix would tilt normals off the surface and make lighting wrong.
**Usage:** "The stretched sphere is lit wrong because the shader uses the model matrix instead of the normal matrix."
**Related:** non-uniform scale, surface normal, model-view-projection, tangent-space normal mapping
**Plain:** A special calculation that keeps surface directions correct when an object is stretched.
**Simple:** Like toothpicks stuck straight into a balloon: squash it, and they need straightening to stand upright again.

### depth reconstruction (world position from depth)
**Meaning:** Calculating a pixel's 3D position from the depth buffer and the inverse view-projection matrix. Fog, decals, outlines and ambient occlusion use it to avoid storing positions separately; the depth convention must match the platform.
**Usage:** "The decal smears on one platform; the depth reconstruction assumes the wrong clip range."
**Related:** depth buffer, deferred decals, screen-space effects, reverse-Z
**Plain:** Working out where each pixel sits in the 3D world from its distance to the camera.
**Simple:** Like finding a spot on a map knowing the direction you're facing and how many steps it is away.

### Kuwahara filter (painterly filter)
**Meaning:** An image filter that replaces each pixel with the average of the calmest neighbouring region, smoothing texture while keeping edges. The result resembles brush strokes, but large radii are expensive.
**Usage:** "Try a Kuwahara pass at half resolution before you repaint every texture by hand."
**Related:** hatching and painterly shaders, non-photorealistic rendering, post-process sharpening, stylized VFX
**Plain:** An effect that makes a game picture look as if it had been painted with a brush.
**Simple:** Like squinting at a scene until small details melt into patches but the outlines stay.

### halftone shader (comic dots)
**Meaning:** A shader that shows tone through dots or lines of changing size instead of smooth shading, imitating printed comics. Dots fixed to the screen appear to slide over moving objects, so the anchoring needs a deliberate choice.
**Usage:** "Anchor the halftone to the object, or the dots swim every time she walks."
**Related:** ordered dithering, toon / cel shader ramp bands, hatching and painterly shaders, non-photorealistic rendering
**Plain:** An effect that draws shadows as patterns of dots, as in old comics.
**Simple:** Hold a newspaper photo close to your nose: the grey turns out to be black dots of different sizes.

### smooth minimum (smin, SDF blending)
**Meaning:** A function that takes the smaller of two values but rounds the transition, used to melt signed distance shapes into each other. The blend size controls how far the bulge reaches.
**Usage:** "Join the arms with a smooth minimum so the slime looks like one body."
**Related:** signed distance fields in shaders, metaballs, ray marching, step and smoothstep
**Plain:** A bit of maths that melts two shapes together with a soft, rounded joint.
**Simple:** Like two drops of water on a window that touch and suddenly become one.

### metaballs (blobby surfaces)
**Meaning:** Round shapes that merge smoothly when they come close, computed as the surface where their combined field reaches a threshold. They are used for slime, lava lamps and fluids, in 2D often by blurring circles and thresholding.
**Usage:** "For the 2D slime, blur the circles into a render texture and threshold it: cheap metaballs."
**Related:** smooth minimum, marching cubes, signed distance fields in shaders, real-time fluid simulation
**Plain:** Soft balls that flow into each other when they get close.
**Simple:** Like the blobs in a lava lamp, stretching towards each other and joining.

### jump flooding (JFA, jump flood algorithm)
**Meaning:** A GPU method that finds the nearest seed point for each pixel, with only small errors, in a few passes with halving steps. It gives wide outlines, distance fields and Voronoi patterns at a cost that barely grows with width.
**Usage:** "A 30 pixel outline with blur is slow; use jump flooding and the width is almost free."
**Related:** signed distance fields in shaders, post-process outline / toon shading, compute shader, Voronoi
**Plain:** A fast way for the graphics chip to find the closest marked point for every pixel.
**Simple:** Like news spreading by phoning people far away first and the neighbours last: everyone knows after a few calls.

### separable blur (two-pass Gaussian blur)
**Meaning:** Blurring an image with one horizontal and one vertical pass instead of one large two-dimensional filter, which cuts the samples from the square of the width to twice the width. Kawase and dual filter blurs work differently and are often cheaper still for wide glows.
**Usage:** "Split it into a separable blur; you're taking 441 samples per pixel."
**Related:** post-process bloom, post-process depth of field, jump flooding, fragment shader
**Plain:** Blurring first sideways and then up and down, which looks the same but is much less work.
**Simple:** Like spreading butter: a few strokes across, a few strokes down, and the whole slice is covered.

### polar coordinate UVs (radial UVs)
**Meaning:** Converting texture coordinates into angle and distance from a centre, so that patterns run in circles or outward rays. Used for portals, cooldown rings, shockwaves and whirlpools; a visible seam appears where the angle wraps.
**Usage:** "Use polar UVs for the portal and scroll the radius, and it will suck inwards."
**Related:** polar coordinates, UV panning, UV distortion, shockwave effect
**Plain:** Bending a texture into a circle, so its rows become rings.
**Simple:** Like twisting a striped paper strip into a lollipop swirl.

### scan reveal shader (sonar pulse, terrain scan)
**Meaning:** A full-screen or world-space effect in which a ring grows from a point and highlights everything it passes, using world position and distance. It reveals objects for gameplay without extra interface.
**Usage:** "Fire the scan reveal from the player's feet and let loot glow for three seconds after it passes."
**Related:** depth reconstruction, shockwave effect, depth intersection highlight, x-ray silhouette
**Plain:** A glowing ring that sweeps across the world and shows hidden things.
**Simple:** Like dropping a stone in a pond, where the ripple lights up every fish it passes.

### mask texture (grayscale mask, channel mask)
**Meaning:** A greyscale image that tells a shader where an effect applies and how strongly: white fully, black not at all. Several masks are usually packed into the colour channels of one texture.
**Usage:** "Paint a mask for the glowing runes and put it in the blue channel."
**Related:** channel packing, gradient mapping, dissolve shader, grime mask
**Plain:** A black and white picture that decides where an effect shows up.
**Simple:** Like masking tape when painting a wall: the colour goes only where the tape isn't.

### shader
**Meaning:** A small program that runs on the GPU, typically for every vertex or pixel, to position geometry and compute colors. Games use shaders for surfaces, lighting, water, outlines and screen effects, and they are compiled per platform.
**Usage:** "Write a shader for the dissolve effect instead of swapping textures."
**Related:** vertex shader, fragment shader, material, HLSL
**Plain:** A shader is a tiny program that tells the graphics chip how something should look.
**Simple:** One instruction sheet given to thousands of painters, each coloring a single dot with it at the same time.

### material
**Meaning:** The asset that says how a surface looks: which shader it uses plus that shader's settings, such as textures, color, roughness and transparency. Many objects can share one material, and variations change only the values.
**Usage:** "Make a material instance for the red car, don't duplicate the whole shader."
**Related:** shader, texture, PBR, material instance
**Plain:** A material describes what something seems to be made of, such as shiny metal or rough wood.
**Simple:** One chair shape, three materials: it looks like oak, plastic or steel.

### uniform (shader uniform)
**Meaning:** A value the CPU passes to a shader that stays the same for all vertices and pixels of one draw call, such as time, a light color or a transformation matrix. Code can update it between draws without recompiling.
**Usage:** "Drive the flash with a uniform from the damage script."
**Related:** constant buffer, shader, varying, material
**Plain:** It's a setting sent from the game to the shader that every pixel reads the same way.
**Simple:** The room temperature on a wall display: everyone sees the same number while they do their own work.

### vertex and fragment stages (data flow)
**Meaning:** The vertex stage reads per-vertex data and outputs a position plus values such as UVs and normals. The rasterizer interpolates those across each triangle, and the fragment stage receives them to compute that fragment's color.
**Usage:** "Calculate it in the vertex stage and pass it down, it barely changes across the triangle."
**Related:** interpolation, varying, rasterization, fragment shader
**Plain:** One step handles the corners of each triangle, and the next colors the dots in between using blended information from those corners.
**Simple:** Pick paint colors at three corners, and the area between fades smoothly from one to another.

### UV coordinates in shaders (UV space)
**Meaning:** Two coordinates, usually from 0 to 1, that say where on a texture to read. Shaders scroll, tile, rotate or distort them to animate water, flags or fire. Values outside the range repeat or clamp according to the sampler.
**Usage:** "Add time to the UV's x value and the conveyor belt scrolls."
**Related:** texture sampling, UV mapping, wrap mode, noise texture
**Plain:** They are the address on a picture that tells the shader which spot to copy the color from.
**Simple:** Slide wrapping paper around a box: the box stays still and the pattern seems to travel.

### SV_Position and semantics (HLSL)
**Meaning:** Semantics are labels in HLSL, such as POSITION or TEXCOORD0, that tell the pipeline what shader inputs and outputs are for. SV_Position is a system value: the vertex shader outputs the clip space position, and the pixel shader reads pixel coordinates.
**Usage:** "In the pixel shader SV_Position is already in pixels, don't treat it like a UV."
**Related:** HLSL, clip space, vertex shader, screen space
**Plain:** HLSL means High-Level Shader Language. These labels tell the graphics chip what each value is meant to be.
**Simple:** Tags on moving boxes: "kitchen" or "fragile" says where each goes and how to treat it.

### WGSL (WebGPU Shading Language)
**Meaning:** The shader language of WebGPU, with its own syntax and strict typing. Engines and libraries targeting WebGPU write it directly or translate from other shader languages into it.
**Usage:** "The GLSL effect needs a WGSL version for the web build."
**Related:** WebGPU, GLSL, HLSL, wgpu
**Plain:** It's the language used to write small graphics programs for modern browser graphics.
**Simple:** The same recipe written in the language that this particular kitchen's cooks read.

### numthreads and thread groups (compute dispatch size)
**Meaning:** In HLSL, numthreads sets how many threads form one group, and Dispatch says how many groups to launch. Their product covers the work, so sizes are rounded up and shaders check bounds at the edges.
**Usage:** "The right edge of the image stays black because you round the dispatch count down."
**Related:** compute shader, warp and wavefront, groupshared memory, SV_DispatchThreadID
**Plain:** You tell the graphics chip how big each team of workers is and how many teams to send.
**Simple:** To paint 100 fence boards with teams of 8, you need 13 teams, and some in the last one have nothing to do.

### structured buffer (storage buffer)
**Meaning:** A GPU buffer holding an array of records, such as particle positions or instance data, that shaders index freely. Some are read-only, others writable by compute shaders. The layout in code and shader must match exactly.
**Usage:** "Particles are garbled because the C# struct and the structured buffer have different padding."
**Related:** compute shader, indirect draw, constant buffer, memory alignment
**Plain:** It's a long list in graphics memory that shaders can look things up in, and sometimes write to.
**Simple:** A row of numbered pigeonholes, each holding the same kind of card.

### groupshared memory (compute barriers)
**Meaning:** Fast memory shared by the threads of one compute group, declared as groupshared in HLSL. Since threads run at their own pace, a barrier makes them wait so writes are finished before others read.
**Usage:** "The blur flickers randomly, there's no group barrier after filling the groupshared cache."
**Related:** compute shader, numthreads and thread groups, synchronization, race condition
**Plain:** Workers in one team share a small notepad and must sometimes wait for each other before reading it.
**Simple:** Nobody starts copying from the whiteboard until the last person has finished writing on it.

### branching in shaders (if in shaders)
**Meaning:** Using if statements or loops in GPU code. A branch on a value equal for the whole draw is usually cheap, while one that differs between neighboring pixels can make the hardware execute both sides. Measure before replacing branches with tricks.
**Usage:** "That if is on a uniform, leave it, the branch isn't your problem."
**Related:** warp and wavefront, shader variant, uniform, profiling
**Plain:** "If this, then that" in a graphics program is sometimes free and sometimes costly, depending on whether nearby pixels agree.
**Simple:** A tour group walking together: if half want the museum and half the park, everyone ends up visiting both.

### shader instruction count
**Meaning:** The number of GPU instructions a compiled shader contains, shown by many material editors. It's a rough guide to cost, but loops, texture reads, overdraw and hardware differences mean only profiling shows the real time.
**Usage:** "The instruction count doubled with that noise node, is it worth it?"
**Related:** shader, overdraw, GPU profiler, texture sample cost
**Plain:** It counts the small steps a graphics program needs, which hints at how heavy it is.
**Simple:** Counting the steps in a recipe: a long one is likely slower, though one step saying "simmer for hours" changes everything.

### half precision (half, mediump, 16-bit floats)
**Meaning:** Using 16-bit floating point numbers, written half in HLSL dialects or mediump in GLSL ES, which can be faster and save power, especially on mobile GPUs. Their limited accuracy can break large positions, long-running time values and fine texture coordinates.
**Usage:** "Colors can stay half precision, but keep world position in full float."
**Related:** floating-point precision, mobile optimization, tile-based GPU, HLSL
**Plain:** The shader works with rougher numbers, which is quicker but not good enough for everything.
**Simple:** Measuring flour by the cup is fine for pancakes, not for medicine.

### texture sample cost (dependent texture reads)
**Meaning:** Every texture read takes bandwidth and time, more with high filtering or cache-unfriendly patterns. A dependent read uses coordinates computed in the fragment shader, which hurt some older mobile GPUs because data couldn't be fetched early.
**Usage:** "Pack the three masks into one texture, that cuts two samples per pixel."
**Related:** channel packing, mipmapping, texture cache, memory bandwidth
**Plain:** Each time a shader looks something up in a picture it costs a little, and millions of pixels add up.
**Simple:** One trip to the shelf for a binder with three lists beats three separate trips.

### noise texture (precomputed noise)
**Meaning:** An image filled with random-looking values, such as Perlin or Voronoi patterns, that shaders sample instead of computing noise per pixel. It drives dissolves, water distortion and flicker, and should usually tile without visible seams.
**Usage:** "Sample a noise texture for the dissolve, the math version is too slow on phones."
**Related:** procedural noise, UV coordinates in shaders, dissolve effect, texture sampling
**Plain:** It's a ready-made picture of random blotches that effects read from to look irregular and natural.
**Simple:** Using a rubber stamp with a speckle pattern instead of drawing every dot yourself.

### blue noise texture
**Meaning:** A texture of random-looking values spread so evenly that it has no visible clumps or gaps. Shaders sample it for dithering, soft fades and randomized ray offsets, because its fine grain is much less noticeable than plain random noise.
**Usage:** "Use the blue noise texture for the dither fade, the white noise one looks blotchy."
**Related:** dithering, white noise, banding, temporal anti-aliasing
**Plain:** Blue noise is a speckle pattern where the dots are spread out evenly. Games use it to hide rough edges and color steps without anyone noticing the pattern.
**Simple:** Trees in a planned orchard with slightly uneven spacing look natural but leave no big bare patches. Scattering seeds blindly leaves clumps and holes.

### hash function in shaders (GPU random)
**Meaning:** A small function that turns an input such as a UV coordinate, cell number or seed into a number that looks random. Shaders have no built-in random generator, and the same input always gives the same output, so patterns stay stable from frame to frame.
**Usage:** "Hash the cell ID so every brick gets its own shade without needing a texture."
**Related:** noise, seed, Voronoi noise, procedural texture
**Plain:** It is a recipe that scrambles a position into a number that seems random. The graphics card uses it to make each tile, star or blade look a little different.
**Simple:** Like a fixed rule that turns each house number into a paint color. It looks random along the street, but house 12 always gets the same color.

### curl noise
**Meaning:** A noise field built from the curl (rotation) of another noise field, so the flow swirls without points where particles pile up or spread apart. Games use it to move smoke, sparks, fog and magic effects in a fluid-like way without simulating fluid.
**Usage:** "Add a bit of curl noise to the embers so they drift and swirl instead of flying straight up."
**Related:** particle system, flow map, Perlin noise, turbulence
**Plain:** Curl noise is a math trick that makes particles swirl like smoke in the air. It looks like real wind eddies but costs much less than simulating them.
**Simple:** Leaves floating in a stirred pond circle around in eddies. They keep moving and don't all collect in one spot.

### Truchet tiles
**Meaning:** Square tiles with a simple asymmetric design, such as two quarter circles, that are rotated randomly from cell to cell. Placed side by side, they form long winding curves or maze-like patterns, and shaders can generate them from a few lines of math.
**Usage:** "The circuit floor is just Truchet tiles, each cell picks its rotation from a hash."
**Related:** procedural texture, UV tiling, hash function, pattern
**Plain:** These are identical little squares, each turned a random way. Together they make complex-looking paths even though every piece is the same.
**Simple:** Identical toy railway curve pieces laid in random directions on a grid soon join into long, snaking routes.

### time in shaders (_Time, TIME)
**Meaning:** A built-in value that counts seconds and keeps rising, such as _Time.y in Unity or TIME in Godot. Shaders add it to UVs or feed it into sine waves to scroll, pulse and wobble surfaces without any script updating the material.
**Usage:** "Multiply TIME by 0.2 and add it to the UVs, that gives you the scrolling river."
**Related:** UV scrolling, sine wave, vertex animation, uniform
**Plain:** Shaders, the small programs that color the screen, can read a running clock. Using that number makes surfaces move, flash or ripple on their own.
**Simple:** A merry-go-round moves according to how long it has been running. The longer the time, the further each horse has traveled around.

### frac, floor and mod (repeating patterns)
**Meaning:** Math functions that shaders use to repeat things: floor rounds down to give a cell number, frac (fract in GLSL) keeps the part after the decimal point, and mod gives the remainder of a division. Together they turn one coordinate into stripes, grids, checkerboards and tiles.
**Usage:** "Frac the UVs times ten for the grid, and floor them to know which cell you're in."
**Related:** UV tiling, step function, checkerboard pattern, procedural texture
**Plain:** These small math operations split a surface into equal repeating pieces. One tells you which piece you are in and another where you are inside it.
**Simple:** On a clock, 14 o'clock shows as 2 because counting wraps around after 12. Shaders wrap positions the same way to repeat a pattern.

### power and contrast (pow, remap a mask)
**Meaning:** Reshaping a grayscale mask, usually between 0 and 1, to make it sharper or softer. Raising it to a power above 1 darkens the middle values and tightens highlights, a power below 1 brightens them, and remapping stretches a chosen range to full black and white.
**Usage:** "The rim light is too wide, pow the fresnel by 4 to tighten it."
**Related:** mask, remap, smoothstep, fresnel effect
**Plain:** A mask is a black and white picture that says where an effect appears. These tools make its edges crisper or gentler.
**Simple:** Turning up the contrast on a photo makes grays move toward black or white, so shapes stand out more sharply.

### normal map strength (flatten normal)
**Meaning:** A control for how strongly a normal map bends the lighting. Blending the sampled normal toward the flat direction weakens bumps and scratches, and scaling its sideways components before renormalizing makes them stronger.
**Usage:** "Drop the normal strength to 0.5, the plaster looks like gravel up close."
**Related:** normal map, tangent space, detail map, roughness
**Plain:** A normal map is an image that fakes small bumps with lighting. This setting decides how deep those fake bumps look.
**Simple:** It works like a slider for the shadows in a drawn brick wall. Faint shading looks nearly flat, strong shading looks deeply carved.

### normal map looks wrong (not marked as normal, green flipped)
**Meaning:** A common lighting bug where a normal map was imported as an ordinary color texture. The engine then applies color conversion and the wrong compression to direction data, so the shading looks dented, too strong or tilted. If the import type is right, the usual second suspect is a flipped green channel.
**Usage:** "The wall shading is off everywhere, that texture was never marked as a normal map in the import settings."
**Related:** normal map, texture import settings, sRGB, tangent space
**Plain:** A normal map stores directions, not colors, to fake small bumps. If the engine treats it as a normal picture, the bumps look wrong until you fix an import setting.
**Simple:** Run a page of map coordinates through a photo filter that brightens it, and every number shifts a little. The map still loads, but it points to the wrong places.

### view direction (camera vector)
**Meaning:** The direction from the point being shaded toward the camera. Shaders compare it with the surface normal to compute specular highlights, rim light and fresnel effects, and use it for parallax tricks that make flat surfaces look deep.
**Usage:** "Dot the view direction with the normal, then invert it for your outline glow."
**Related:** surface normal, dot product, fresnel effect, specular highlight
**Plain:** It is the arrow pointing from a spot on an object to your viewpoint. Shine and glowing edges depend on it, so they move when the camera moves.
**Simple:** The glare on a wet road slides along as you walk, because the angle between the road and your eyes keeps changing.

### roughness vs smoothness
**Meaning:** Two scales for the same material property, how sharp or blurry reflections are. Unreal and Godot use roughness, where 0 is mirror-like, while Unity's standard lit materials use smoothness, where 1 is mirror-like. Smoothness is usually just one minus roughness.
**Usage:** "These textures were made for roughness, so invert them before plugging into Unity's smoothness."
**Related:** PBR, metallic map, specular highlight, channel packing
**Plain:** Both settings say how polished a surface is, only counted from opposite ends. Using one as the other makes shiny things dull and dull things shiny.
**Simple:** A glass that is 70 percent full is also 30 percent empty. Reading the wrong number gives you the opposite idea.

### energy conservation
**Meaning:** The rule in physically based shading that a surface can't send out more light than it receives. Light that is reflected as a highlight is taken away from the diffuse color, and blurrier highlights are dimmer but wider.
**Usage:** "Don't add the specular on top at full diffuse, that breaks energy conservation and the armor glows."
**Related:** PBR, BRDF, fresnel effect, roughness
**Plain:** A surface can't reflect more light than hits it. Keeping to this rule makes materials look believable under any lighting.
**Simple:** You have one bucket of water to pour into two cups. The more goes into one, the less is left for the other.

### F0 (base reflectivity, specular level)
**Meaning:** The share of light a surface reflects when you look straight at it. Most nonmetals sit around 4 percent, while metals reflect much more and tint the reflection with their base color. Reflectivity rises toward grazing angles.
**Usage:** "Leave F0 at the default for plastic, only gems and water really need a different value."
**Related:** fresnel effect, metallic map, PBR, IOR
**Plain:** It is how much a surface mirrors its surroundings when seen head on. Metals mirror a lot, things like wood or plastic only a little.
**Simple:** Looking straight down into a calm lake you see the bottom with a faint reflection. Looking across it, the lake mirrors the sky.

### albedo range check (PBR validation)
**Meaning:** Checking that base color textures of nonmetals are neither near black nor near white, and that metal values are bright enough. Values outside believable ranges make scenes look flat or blown out and react badly to changes in lighting, so tools and debug views highlight them.
**Usage:** "The albedo check flags the snow as too bright, tone it down before we relight the level."
**Related:** albedo, PBR, base color map, color space
**Plain:** Albedo is the plain color of a surface without light or shadow. This check makes sure no color is unrealistically dark or bright.
**Simple:** Even fresh snow doesn't reflect all light and even coal reflects some. A color of pure white or pure black is a warning sign.

### metal without reflections looks black (missing environment)
**Meaning:** A metallic PBR material has almost no diffuse color, so what you see is mostly reflection. Without a sky, reflection probe or other environment to mirror, it renders black or very dark, often in test scenes or indoors.
**Usage:** "Your sword isn't broken, the room just has no reflection probe, so the metal has nothing to show."
**Related:** reflection probe, metallic map, skybox, PBR
**Plain:** Shiny metal mostly shows what is around it. If the game gives it nothing to mirror, it looks black.
**Simple:** A mirror in a completely dark room looks black, even though nothing is wrong with the mirror.

### water shader
**Meaning:** A shader that builds the look of water from several effects: waves from vertex offsets or scrolling normal maps, color that deepens with water depth, refraction of what lies below, reflections and foam along edges.
**Usage:** "The water shader needs the depth texture enabled, otherwise the shoreline fade doesn't work."
**Related:** scrolling normal map, refraction, depth texture, stylized water foam
**Plain:** It is the program that makes a flat surface look like water. It adds moving ripples, see-through shallows, darker deep areas and foam.
**Simple:** A stage painter layers blue paint, glitter and white edges to fake a sea. The shader stacks its layers the same way, but moving.

### grass shader (grass blades in a shader)
**Meaning:** A shader that draws and animates large amounts of grass, usually as instanced blade meshes or textured cards. It varies height and color per blade, sways the tips with wind noise while roots stay fixed, and can bend blades away from characters.
**Usage:** "Mask the wind by UV height in the grass shader, right now the whole blade slides around."
**Related:** GPU instancing, vertex animation, wind noise, alpha clipping
**Plain:** It is a program that lets the graphics card show a whole meadow. Each blade can sway in the wind and move aside as a character walks through.
**Simple:** A field of tall grass ripples in gusts. The stems stay planted while the tips swing the most.

### fire shader (flame shader)
**Meaning:** A shader that fakes flames by scrolling noise upward over a flame-shaped mask, distorting it and mapping the result to a color gradient from bright core to dark edge. It is usually transparent or additive and placed on flat cards or simple meshes.
**Usage:** "The torch is two quads with a fire shader, way cheaper than hundreds of particles."
**Related:** noise texture, UV distortion, gradient map, additive blending
**Plain:** It is a small program that makes a flat shape flicker like a flame. Moving random patterns are cut and colored to look like fire.
**Simple:** A fake fireplace lights an orange cloth that flutters upward. The shape stays put while the movement inside sells the flame.

### fullscreen shader (screen shader)
**Meaning:** A shader that runs once for every pixel of the screen after the scene is drawn, reading the finished image as a texture. Games use it for damage vignettes, underwater tints, pixelation, screen transitions and other effects.
**Usage:** "The underwater wobble is a fullscreen shader, just toggle it when the camera goes below the surface."
**Related:** post-processing, render texture, vignette, UV distortion
**Plain:** It is a filter laid over the whole picture of the game. It can tint, blur or distort everything you see at once.
**Simple:** Putting on tinted glasses changes the color of everything in view, while the objects themselves stay the same.

### stylized water foam (edge foam)
**Meaning:** White lines or patches where water touches shores, rocks and characters. Shaders usually compare the water surface depth with the depth of the scene behind it, mark the shallow spots and break the band up with noise.
**Usage:** "The foam band gets huge at low camera angles, clamp the depth difference."
**Related:** depth texture, water shader, noise texture, smoothstep
**Plain:** Foam is the white edge drawn where water meets something solid. It helps you see where the water ends and makes it look alive.
**Simple:** Waves at a beach leave a frothy white rim on the sand and around rocks. Cartoon games draw that rim as a clean line.

### subgraph (reusable shader nodes)
**Meaning:** A group of shader graph nodes saved as its own asset with inputs and outputs, then used as a single node in other graphs. Changing the subgraph updates every shader that uses it. Unreal calls its version a material function.
**Usage:** "Put the triplanar setup into a subgraph, we're copying those nodes into every rock shader."
**Related:** shader graph, material function, custom function node, node-based editor
**Plain:** It is a bundle of building blocks for visual effects that you save once and reuse. Fixing it in one place fixes it everywhere.
**Simple:** A saved spice mix goes into many dishes. Improve the mix once and every dish that uses it tastes better.

### custom function node (custom HLSL node)
**Meaning:** A node in a visual shader editor that runs code you write yourself, such as HLSL, with the graph feeding its inputs and reading its outputs. It is used for loops, custom lighting or math that would be messy or impossible with standard nodes.
**Usage:** "This blur needs a loop, so I wrote it in a custom function node instead of forty sample nodes."
**Related:** shader graph, HLSL, subgraph, shader code
**Plain:** Visual tools let you build effects by connecting boxes. This special box holds written code for things the ready-made boxes can't do.
**Simple:** A meal kit gives you prepared parts, and one step says to cook your own sauce. That step is the custom box.

### ShaderMaterial parameter from script (set shader parameter)
**Meaning:** Changing a shader's input value from game code, such as flash amount or dissolve progress. Godot calls set_shader_parameter on a ShaderMaterial, and other engines have similar calls. Materials shared between objects change all of them unless each has its own copy or per-instance value.
**Usage:** "Set the hit_flash shader parameter to 1 on damage and tween it back to 0."
**Related:** uniform, material instance, tween, hit flash
**Plain:** Game code can turn the knobs of a visual effect while the game runs, for example making an enemy flash white when hit.
**Simple:** A dimmer switch changes how bright a lamp is without replacing the lamp. The code turns the dimmer, the effect stays the same.

### two-sided material (double-sided rendering)
**Meaning:** A material that draws both the front and back faces of a mesh by turning off back-face culling. It suits leaves, cloth, paper and other thin surfaces, but costs more pixel work and may need flipped normals on the back for correct lighting.
**Usage:** "Mark the flag as two-sided, it disappears when you walk behind it."
**Related:** back-face culling, normal, alpha clipping, overdraw
**Plain:** Game surfaces are often visible from one side only, to save work. This setting makes them visible from both sides.
**Simple:** A sheet of paper can be seen from either side. A painted stage wall that is only decorated in front looks like nothing from behind.

### depth write and depth test modes (ZWrite, ZTest)
**Meaning:** Two material settings for the depth buffer. Depth test decides whether a pixel is drawn based on what is already closer, and depth write decides whether it records its own distance. Transparent effects usually test but don't write, and see-through-wall highlights change the test.
**Usage:** "Set ZTest to Always on the quest marker so it shows through walls."
**Related:** depth buffer, render queue, transparency sorting, stencil buffer
**Plain:** The game remembers how far away each pixel on screen is. These settings decide whether something hides behind closer things and whether it hides others.
**Simple:** Painting on a wall, you check if a poster already covers the spot, then decide whether your sticker should block later ones.

### Book of Shaders
**Meaning:** A free online beginner's guide to fragment shaders written in GLSL, with live examples you can edit in the browser. It walks through shapes, colors, patterns and noise, which carry over to shaders in game engines with some syntax changes.
**Usage:** "Work through the shapes chapter of the Book of Shaders before you try that magic circle effect."
**Related:** fragment shader, GLSL, Shadertoy, procedural texture
**Plain:** It is a website that teaches how to write the small programs that color pixels. You change the examples and see the result right away.
**Simple:** It is like a coloring book that teaches drawing, where every page lets you change the lines and watch the picture react.

### shader compile error
**Meaning:** A failure to turn shader code or a node graph into a program the graphics card can run, caused by typos, mismatched types, missing variables or unsupported features. The affected material usually shows as magenta, falls back to a default look or disappears.
**Usage:** "Everything turned pink on the build machine, check the log for a shader compile error."
**Related:** pink material, shader variant, HLSL, error log
**Plain:** The program that draws a surface has a mistake, so the computer can't use it. The object then looks bright pink, plain or invisible.
**Simple:** A printer with a broken instruction file prints an error page instead of your picture. The message tells you which line to fix.
