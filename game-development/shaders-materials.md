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
**Meaning:** A modern, cross-platform shading language that outputs multiple formats (HLSL, GLSL, SPIR-V) from a single source.
**Usage:** "Slang lets us maintain one shader source tree that compiles to HLSL for DX12 and GLSL for Vulkan."
**Related:** cross-compilation, HLSL/GLSL output, source management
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
