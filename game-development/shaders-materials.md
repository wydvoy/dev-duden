### HLSL (High-Level Shader Language)
**Meaning:** Microsoft's shading language for DirectX 11/12; compiles to DXBC/SPV and integrates with the D3D compiler pipeline.
**Usage:** "Our particle shaders are written in HLSL; the fxc compiler targets DXIL for the pipeline state."
**Related:** GLSL, Slang, DXBC, compile pipeline

### GLSL (OpenGL Shading Language)
**Meaning:** The Khronos shading language for OpenGL and Vulkan; widely portable across platforms and APIs.
**Usage:** "GLSL compute shaders handle our fluid simulation; the SPIR-V backend feeds Vulkan."
**Related:** Vulkan, SPIR-V, cross-platform, OpenGL

### Slang
**Meaning:** A modern, cross-platform shading language that outputs multiple formats (HLSL, GLSL, SPIR-V) from a single source.
**Usage:** "Slang lets us maintain one shader source tree that compiles to HLSL for DX12 and GLSL for Vulkan."
**Related:** cross-compilation, HLSL/GLSL output, source management

### material graph
**Meaning:** A node-based authoring interface that generates shader code (HLSL/GLSL) under the hood; artists connect textures and parameters visually.
**Usage:** "The material graph outputs PBR shaders; the artist adjusts roughness without touching code."
**Related:** node graph, shader generation, artist workflow, PBR

### texture compression (BC / ASTC)
**Meaning:** Block-compressed texture formats: BC (S3TC) for DirectX, ASTC for modern GPUs; each offers different bit-rate/quality trade-offs.
**Usage:** "BC7 gives us high-quality HDR normal maps at 8bpp; ASTC is our go-to for mobile VR."
**Related:** BC1-BC7, ASTC, bit-rate, quality, VRAM budget

### mip maps
**Meaning:** Precomputed down-sampled texture levels; the GPU selects the appropriate level based on distance to avoid aliasing and reduce memory bandwidth.
**Usage:** "Trilinear filtering with mip LOD bias reduces far-field shimmering on the ground plane."
**Related:** minification, anisotropy, LOD, texture bandwidth

### normal mapping
**Meaning:** A technique that stores perturbed surface normals in a texture to fake high-detail geometry without additional geometry.
**Usage:** "Tangent-space normal mapping adds surface detail; the artist paints detail in the normal channel."
**Related:** tangent basis, object-space, height map, bumps

### parallax mapping
**Meaning:** A technique that offsets texture coordinates based on view direction to simulate depth from a height or normal map.
**Usage:** "Approximate parallax mapping gives the brick facade depth without extra geometry."
**Related:** depth illusion, view-dependent offset, relief mapping

### decals
**Meaning:** Overlaid geometry or projected textures that stick to surfaces; used for bullet holes, blood spills, scorch marks.
**Usage:** "Projected decals on the wall respond to lighting; the shader blends them with the base material."
**Related:** projected texturing, surface adhesion, material override, fade distance

### subsurface scattering (SSS)
**Meaning:** A shading model that simulates light penetrating and scattering beneath a surface material (skin, wax, marble).
**Usage:** "SSS on the character's ear gives a realistic illuminated edge; the shader samples a radial profile."
**Related:** volume rendering, diffusion profile, skin shading, transmissive

### anisotropy
**Meaning:** A material property that makes highlights stretch along a preferred direction (e.g., brushed metal, fur, fabric).
**Usage:** "Anisotropic roughness makes the metal look brushed; we modify the GGX distribution to stretch the lobe."
**Related:** highlight direction, GGX, cloth, fur rendering

---
### vertex shader
**Meaning:** The shader stage transforming object-space vertices to clip space and passing per-vertex data to the fragment stage.
**Usage:** "Skinning happens in the vertex shader; the bone palette is packed into a texture."
**Related:** fragment shader, skinning, attributes, interpolation

### fragment shader (pixel shader)
**Meaning:** The per-pixel shader computing final color from interpolated varyings, textures, and lighting inputs.
**Usage:** "The whole PBR model lives in the fragment shader; vertex cost is trivial by comparison."
**Related:** vertex shader, BRDF, G-buffer, screen-space derivatives

### tessellation shader stages (hull / domain shader)
**Meaning:** Hull shaders subdivide patches and domain shaders place the generated vertices, enabling displacement at tessellation time.
**Usage:** "Hull factors scale with distance so the terrain displacement doesn't explode up close."
**Related:** displacement mapping, LOD, patch subdivision, vertex shader

### compute shader use cases (GPU compute in shaders)
**Meaning:** General-purpose GPU work dispatched from the shader pipeline, such as particles, culling, and reduction passes.
**Usage:** "The compute shader culls instances against the frustum before the vertex stage ever sees them."
**Related:** GPU particles, async compute, dispatch, reduction pass

### ray generation / closest-hit / miss shaders
**Meaning:** Shaders invoked per ray: generation spawns rays, closest-hit shades the nearest hit, and miss handles rays that hit nothing.
**Usage:** "Closest-hit writes only albedo and normal; the full shading happens in the G-buffer pass."
**Related:** ray tracing, path tracing, ray queries, payload

### shader permutation (shader variant explosion)
**Meaning:** All combinations of shader keywords compiled as separate programs; unchecked combinations cause compile hitching and memory bloat.
**Usage:** "Variant explosion hit 4,000 permutations; strip the unused feature combos."
**Related:** uber shader, shader keywords, PSO cache, compile hitch

### uber shader
**Meaning:** One large shader handling many material features via branches and keywords, traded against variant count and instruction cost.
**Usage:** "The uber shader compiles once but every pixel pays for branches it doesn't need."
**Related:** shader permutation, material graph, branchless code

### shader bytecode (DXIL, SPIR-V)
**Meaning:** Intermediate shader assembly (DirectX IL or SPIR-V) compiled by the driver for the target hardware.
**Usage:** "The SPIR-V validates fine; the driver compiler is rejecting the DXIL path."
**Related:** shader model, driver compilation, HLSL, GLSL

### shader model levels (SM 5, SM 6.x)
**Meaning:** Capability tiers defining available shader features, from compute support to mesh shaders and ray tracing stages.
**Usage:** "Mesh shaders need SM 6.5; gate the feature at runtime for older cards."
**Related:** DXIL, capability bits, feature detection, SPIR-V

### constant buffer (cbuffer, uniform buffer)
**Meaning:** A buffer of shader constants (matrices, light params) bound once per draw or per pass instead of per-parameter uniforms.
**Usage:** "Pack the per-object constants into one cbuffer; uniform-per-parameter was killing the batch."
**Related:** push constants, descriptor binding, per-draw data, root constants

### push constants (root constants)
**Meaning:** Small shader constants embedded directly in the command stream, cheap to update per draw without a buffer binding.
**Usage:** "Push the material index as a root constant; no descriptor churn for the common case."
**Related:** constant buffer, root signature, descriptor heap, per-draw constants

### shader resource view (SRV) and unordered access view (UAV)
**Meaning:** Views binding buffers or textures for reading (SRV) or read-write compute access (UAV) in shaders.
**Usage:** "The UAV fence is missing; the compute pass races the raster pass on that buffer."
**Related:** descriptors, bindless shading, compute shader, barriers

### sampler state (texture sampler settings)
**Meaning:** Filtering, wrapping, comparison, and anisotropy settings controlling how a texture is sampled in a shader.
**Usage:** "Sampler clamp versus wrap was the seam bug; the skybox edge bled black."
**Related:** texture filtering, mip bias, wrap modes, comparison sampler

### explicit texture LOD (textureLod, textureGrad)
**Meaning:** Sampling a texture at a chosen mip level or with explicit gradients instead of hardware-derived implicit LOD.
**Usage:** "Use textureLod in the shadow pass; implicit derivatives are garbage on divergent branches."
**Related:** screen-space derivatives, mip mapping, texture sampling

### screen-space derivatives (ddx, ddy, fwidth)
**Meaning:** Per-pixel differences of a value across neighboring pixels, used for analytic AA, procedural detail fading, and normal perturbation.
**Usage:** "Fade the procedural detail by fwidth so it doesn't sparkle at distance."
**Related:** explicit texture LOD, analytic AA, procedural texturing

### barycentric coordinates (in fragment shading)
**Meaning:** Weights locating a fragment inside its triangle, used for wireframes, curvature debug views, and procedural variation.
**Usage:** "Barycentric debug view shows the tessellation; the interior is starved of vertices."
**Related:** interpolation, wireframe shading, tessellation

### perspective-correct interpolation
**Meaning:** Interpolation corrected for perspective so attributes vary linearly in world space rather than screen space.
**Usage:** "Turn off perspective correction and the texture swims; hardware does it for free anyway."
**Related:** interpolation, varyings, texture distortion, rasterization

### tangent-space normal mapping
**Meaning:** Perturbing lighting normals per-pixel with a tangent-space normal map for surface detail without extra geometry.
**Usage:** "Tangent-space normal maps carry the brick detail; geometry stays a flat box."
**Related:** MikkTSpace, normal mapping, tangents, derived normals

### MikkTSpace (standard tangent computation)
**Meaning:** The widely used algorithm for consistent tangent vectors, ensuring normal maps authored once look right in every DCC and engine.
**Usage:** "Tangents from MikkTSpace fixed the seam shading mismatch between the baker and the runtime."
**Related:** tangent-space normal mapping, normal map baking, seams

### triplanar mapping
**Meaning:** Projecting a texture from three axis planes and blending by normal direction, avoiding UV seams on organic or hard-surface meshes.
**Usage:** "Triplanar rock killed the stretched cliffs; blend weights follow the world normal."
**Related:** world-space texturing, procedural texturing, UV seams, terrain materials

### procedural texturing (shader-generated texture detail)
**Meaning:** Generating texture patterns (noise, wear, masks) in the shader instead of shipping image files.
**Usage:** "Procedural grunge in the shader saves 40 MB of textures on the concrete set."
**Related:** noise functions, fbm, domain warping, triplanar mapping

### value noise / Perlin / simplex / Worley noise
**Meaning:** Families of procedural noise: value and Perlin for smooth blotches, simplex as a faster gradient variant, Worley for cellular patterns.
**Usage:** "Worley noise drives the cracked mud; simplex handles the cloud layer."
**Related:** fbm, procedural texturing, domain warping, cellular patterns

### fractal brownian motion (fbm)
**Meaning:** Summing noise octaves at decreasing amplitude and increasing frequency to create natural-looking multi-scale detail.
**Usage:** "Four-octave fbm on the rust mask reads well; six octaves just sparkle."
**Related:** noise functions, procedural texturing, domain warping, lacunarity

### domain warping
**Meaning:** Distorting noise coordinates with another noise field to break regularity and create marble-like or flame-like flow.
**Usage:** "Domain warping turned plain fbm into convincing malachite veins."
**Related:** fbm, noise functions, procedural texturing

### signed distance fields in shaders (SDF shading)
**Meaning:** Using distance-to-edge values stored in textures to draw crisp shapes, soft shadows, and text at any scale.
**Usage:** "SDF text stays crisp at 4K from the same atlas that serves 720p."
**Related:** analytic AA, text rendering, soft particles, shape rendering

---
### height-to-normal conversion (derived normal maps)
**Meaning:** Computing a normal map from a heightfield, either at authoring time or in the shader, to shade relief without geometry.
**Usage:** "Derive normals from the height in the shader; the artist only paints height."
**Related:** tangent-space normal mapping, displacement mapping, parallax occlusion mapping

### parallax occlusion mapping (POM)
**Meaning:** Ray-marching a heightfield in the fragment shader to shift UVs and fake deep relief, stronger than parallax mapping.
**Usage:** "POM on the cobblestones reads deep, but grazing angles tear at the silhouettes."
**Related:** parallax mapping, displacement mapping, heightmap, relief shading

### displacement mapping (vertex displacement)
**Meaning:** Actually moving vertices along normals by a height texture, changing silhouettes, typically fed by a tessellation stage.
**Usage:** "Displacement needs tessellation density; on the low LOD the cliffs go smooth."
**Related:** tessellation shaders, parallax occlusion mapping, heightfield

### metalness / roughness workflow
**Meaning:** The dominant PBR authoring model: metalness (0 dielectric, 1 metal) plus roughness controlling highlight spread.
**Usage:** "Metalness workflow: paint the metal mask once; rust and paint fall out of roughness."
**Related:** specular workflow, PBR, GGX, material authoring

### specular workflow (specular / glossiness)
**Meaning:** The alternative PBR model authoring specular intensity directly instead of deriving it from metalness, common in older engines.
**Usage:** "Specular workflow port was painful; every dielectric material needed its F0 repainted."
**Related:** metalness workflow, F0, PBR conversion

### clearcoat layer (clearcoat shading)
**Meaning:** A thin transparent top layer over a base material, producing a second sharp reflection like car paint or varnished wood.
**Usage:** "Clearcoat on the car paint gives that second tight highlight over the flake base."
**Related:** sheen layer, layered materials, specular, energy conservation

### sheen layer (retro-reflective fuzz)
**Meaning:** A fabric-like retroreflective sheen at grazing angles, modeled as a grazing-boosted lobe over the base diffuse.
**Usage:** "Sheen makes the velvet read as velvet only at glancing angles; flat-on stays dark."
**Related:** clearcoat layer, cloth shading, grazing Fresnel, fuzz

### anisotropic highlight (stretched specular)
**Meaning:** A specular lobe stretched along a tangent direction, producing brushed metal, hair, and vinyl highlights.
**Usage:** "Anisotropic highlights along the brush direction sell the machined aluminum."
**Related:** anisotropy, GGX, hair shading, brushed surfaces

### cloth shading model
**Meaning:** Fabric shading combining sheen, wrap lighting, and anisotropic highlights for believable garments.
**Usage:** "Cloth shading on the cape: sheen at the folds, wrap in the shadowed side."
**Related:** sheen layer, wrap lighting, anisotropy, fabric translucency

### wrap lighting (subsurface approximation)
**Meaning:** Softening Lambertian wrap so light bleeds around the terminator, cheaply faking subsurface scattering for skin and wax.
**Usage:** "Wrap lighting on the skin shader fakes the SSS glow through the ear at sunset."
**Related:** subsurface scattering, terminator, translucent shading, skin

### translucent shading and thickness (SSS thickness term)
**Meaning:** A translucency term using light shining through thin geometry, modulated by a thickness map for leaves, ears, and wax.
**Usage:** "Thickness map makes the leaf glow where the sun is behind it."
**Related:** subsurface scattering, wrap lighting, transmission, backlighting

### eye shading (cornea, iris, sclera layers)
**Meaning:** Layered eye shading combining a sharp corneal highlight, detailed iris texture, and moist sclera specular.
**Usage:** "Eye shading lives or dies on the corneal highlight; kill it and the character looks dead."
**Related:** specular highlight, SSS, face shading, clearcoat

### hair shading (Marschner-inspired approximation)
**Meaning:** Strand-based hair shading using shifted specular lobes (primary and secondary highlights) rather than surface BRDFs.
**Usage:** "Hair shading with two shifted lobes gives the twin-band highlight real hair has."
**Related:** anisotropic highlight, Kajiya-Kay, strand rendering, specular lobes

### toon / cel shader ramp bands
**Meaning:** Quantizing lighting into discrete bands with ramp textures, producing flat cartoon shading with hard terminators.
**Usage:** "The toon ramp has three bands; add a shadow tint band for the anime look."
**Related:** cel shading, ramp texture, outline shader, quantization

### inverted-hull outline shader
**Meaning:** Drawing a backface-expanded black shell behind a mesh to fake a cartoon outline.
**Usage:** "Inverted hull outlines break on hard edges; try the fragment-depth outline instead."
**Related:** toon shading, outline pass, depth outline, cel shading

### Fresnel rim effect
**Meaning:** Brightening at grazing view angles, from subtle rim light to strong wet or magical glow effects.
**Usage:** "Fresnel rim on the potion bottle sells the glass; on the character it just looks like frost."
**Related:** Schlick Fresnel, grazing angle, specular, rim lighting

### Schlick Fresnel equation (Fresnel approximation)
**Meaning:** The standard cheap approximation of Fresnel reflectance as a function of view angle and F0.
**Usage:** "Schlick with F0 0.04 for dielectrics; metals take their base color as F0."
**Related:** Fresnel rim effect, F0, GGX, PBR

### GGX distribution (Trowbridge-Reitz)
**Meaning:** The microfacet normal distribution most modern PBR uses, relating roughness to the spread of reflection directions.
**Usage:** "GGX with roughness remapped; the old Beckmann highlights looked dead in comparison."
**Related:** Beckmann, Cook-Torrance, microfacet, roughness

### Beckmann distribution
**Meaning:** An older microfacet distribution with tighter highlights than GGX, still seen in legacy and mobile shaders.
**Usage:** "Beckmann on the mobile path saves instructions; GGX is only on the desktop preset."
**Related:** GGX, Blinn-Phong, microfacet models

### Blinn-Phong and Phong models
**Meaning:** Classic empirical specular models using reflected-vector or half-vector alignment, predating physically based shading.
**Usage:** "Blinn-Phong is fine for the stylized props; PBR only matters on the hero assets."
**Related:** Lambert diffuse, GGX, legacy shading, specular exponent

### Lambert diffuse and Burley diffuse
**Meaning:** Lambert is constant diffuse; Burley's Disney diffuse adds retroreflection and roughness effects for more believable cloth and skin.
**Usage:** "Burley diffuse stopped the terminator going dead-black on the fabric."
**Related:** Cook-Torrance, cloth shading, wrap lighting, sheen

### Cook-Torrance specular model
**Meaning:** The microfacet specular model combining distribution, geometry, and Fresnel terms (DGF) used by most PBR implementations.
**Usage:** "Our Cook-Torrance splits into D, G, F functions shared by every material."
**Related:** GGX, Smith geometry, Schlick Fresnel, microfacet

### Smith geometry term (shadowing-masking function)
**Meaning:** The G term accounting for microfacets shadowing and masking each other, preventing energy gain at grazing angles.
**Usage:** "Without Smith G the metal blows out white at grazing angles."
**Related:** Cook-Torrance, GGX, energy conservation

### energy compensation for multi-scattering (specular energy conservation)
**Meaning:** Adding back energy lost to single-scattering microfacet models, brightening rough metals and dielectrics at grazing angles.
**Usage:** "Multi-scattering compensation fixed the dull rough gold; single-scatter GGX was leaking energy."
**Related:** Smith geometry, GGX, environment BRDF, metals

### environment BRDF LUT (precomputed specular LUT)
**Meaning:** A lookup texture integrating specular BRDF over the hemisphere per roughness and view angle, used for image-based lighting.
**Usage:** "The split-sum LUT approximates the env specular; close enough with a good PMREM."
**Related:** prefiltered environment map, PMREM, IBL, split-sum approximation

### prefiltered environment map (PMREM mips)
**Meaning:** An environment map pre-blurred into mip levels by roughness, sampled per-pixel for glossy reflections.
**Usage:** "PMREM blur chain makes rough surfaces reflect correctly without tracing."
**Related:** environment BRDF LUT, cubemap, IBL, roughness mips

### cubemap sampling and seam handling
**Meaning:** Sampling a cubemap across face edges; seams appear unless filtering and cube size are handled carefully.
**Usage:** "Seam line down the sky reflection; the cubemap needs proper mip padding."
**Related:** prefiltered environment map, reflection probe, cube seams

### screen-space subsurface scattering (separable SSS)
**Meaning:** Approximating light spreading under the skin by blurring the diffuse lighting in screen space with a scattering profile, masked to subsurface materials.
**Usage:** "The screen-space SSS radius is in pixels, so the face goes waxy in close-ups; scale it with depth."
**Related:** subsurface scattering, skin shading, translucent shading and thickness

### skin shading
**Meaning:** The shading model for human skin: subsurface scattering for soft red falloff, two specular lobes for the oily layer, and micro-detail for pores.
**Usage:** "The faces look like plastic because the skin uses one specular lobe; add the second, rougher one."
**Related:** screen-space subsurface scattering, eye shading, wrap lighting
