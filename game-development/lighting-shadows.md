### ray tracing (RT)
**Meaning:** A rendering technique that simulates light paths by tracing rays through the scene, computing direct and indirect lighting with physical accuracy.
**Usage:** "Enabling RT reflections adds ~4ms on the RTX 4080; we blend with screen-space reflections for performance."
**Related:** path tracing, screen-space reflections, denoising, GI

### path tracing (PT)
**Meaning:** A fully recursive ray tracing algorithm that evaluates all light transport paths; the theoretical foundation of physically based rendering.
**Usage:** "Pure path tracing at 1080p/60fps still requires denoising; we use a hybrid approach."
**Related:** ray tracing, indirect lighting, BRDF, render quality

### global illumination (GI)
**Meaning:** Light that bounces off surfaces multiple times, filling in indirect lighting and soft shadows; essential for realistic indirect light.
**Usage:** "Baked GI gives us cheap indirect light; dynamic GI is too expensive for real-time."
**Related:** light bounces, indirect lighting, precomputed lightmaps

### BRDF / BSDF (BRDF/BSDF)
**Meaning:** Bidirectional Reflectance Distribution Function / Bidirectional Scattering Distribution Function; describes how light is reflected/scattered at a surface point.
**Usage:** "Our PBR BRDF uses theGGX distribution; it handles anisotropic highlights correctly."
**Related:** material shading, microfacet theory, geometry function

### PBR (Physically Based Rendering)
**Meaning:** A shading model that accurately represents real-world material behavior using energy conservation and measurable parameters (albedo, roughness, metalness).
**Usage:** "Switching to PBR unified our material pipeline across console and PC."
**Related:** energy conservation, metalness/roughness, IBL, shader graph

### ambient occlusion (AO)
**Meaning:** A shading approximation that darkens creases and enclosed spaces where ambient light cannot reach; simulates occlusion from indirect lighting.
**Usage:** "Screen-space AO adds depth to the scene without extra geometry passes."
**Related:** depth-based occlusion, horizon-based AO, screen-space

### baked lighting / lightmaps
**Meaning:** Precomputed lighting data stored in texture maps (lightmaps) and applied at runtime; static lights use these for free shading.
**Usage:** "Baked lightmaps for the courtyard give us 50+ indirect light sources at zero cost."
**Related:** static lighting, lightmap UV, probe placement, light probes

### light probes
**Meaning:** Point or area samples in world space that store indirect lighting information; used to light dynamic objects in otherwise static GI environments.
**Usage:** "Light probes interpolate GI for the moving character; shadows stay consistent."
**Related:** probing radius, baked GI, dynamic objects, reflection probes

### volumetrics
**Meaning:** Volume rendering techniques that simulate participating media (fog, smoke, fire) using scattering and absorption coefficients.
**Usage:** "Volumetric fog rays sell the atmosphere; we sample the density buffer along the view ray."
**Related:** Ray marching, density, scattering coefficient, height fog

### shadow acne
**Meaning:** Artifacts in shadow mapping where depth comparison fails near the light's geometry, producing "pimples" or leaking shadows.
**Usage:** "Shadow acne on the geometry near the light bias; we increased the bias slightly."
**Related:** shadow mapping, depth comparison, bias scale, slope scale

### peter-panning (shadow peter-panning)
**Meaning:** Shadow acne artifact where shadows appear to detach from the casting object, as if the shadow is a few units behind.
**Usage:** "Peter-panning occurs when the light depth bias is too low; we add a world-space bias."
**Related:** shadow acne, light bias, depth margin, contact hardening

### light leaks
**Meaning:** Unwanted brightness bleeding around shadow boundaries or through geometry, often from insufficient shadow bias or radius sampling.
**Usage:** "Light leaks around the window frame; we need to tighten the shadow map filtering."
**Related:** soft shadows, filtering, shadow acne, bias

### shadow bias
**Meaning:** A depth offset applied during shadow mapping to prevent acne; expressed as a scale (lambda) and units (delta).
**Usage:** "Increasing shadow bias eliminates acne but may cause peter-panning; we balance both."
**Related:** shadow acne, peter-panning, slope scale, normalization

### banding (color banding)
**Meaning:** Visible steps in smooth gradients, typically in depth or normal buffers, caused by low bit depth or quantization.
**Usage:** "Color banding in the sky gradient; we dither the export to break up the steps."
**Related:** gradient quantization, dithering, bit depth, normals

### shimmering (alias/shimmer)
**Meaning:** High-frequency temporal aliasing where texture or geometry appears to flicker or shimmer during motion, often from insufficient mip level selection.
**Usage:** "Shimmering on distant grass; we add LOD bias to the normal map sampling."
**Related:** mipmapping, texture filtering, temporal aliasing, anti-aliasing

### specular aliasing
**Meaning:** High-frequency specular highlights that break up into jagged or flickering patterns due to undersampling the specular lobe.
**Usage:** "Specular aliasing on polished metal; we use importance sampling and mip-level LOD."
**Related:** microfacet distribution, importance sampling, BRDF sampling, mip levels

### z-fighting (texture acne)
**Meaning:** Visible pixel-level fighting between two geometry layers occupying the same depth range, typically from insufficient precision.
**Usage:** "Z-fighting between the baseboard and the floor tile; we offset the Z slightly or increase depth precision."
**Related:** depth buffer precision, near/far planes, floating-point depth, offset

### LOD popping
**Meaning:** Same as LOD popping (see rendering-pipeline.md); visible discontinuity when switching LOD levels.
**Usage:** "LOD popping at the 30m radius; we added a blend transition to smooth the swap."
**Related:** continuous LOD, LOD blending, screen-space error, lod bias

### ghosting (temporal ghosting)
**Meaning:** A trailing artifact in temporally rendered effects (TAA, motion blur) where previous frames leave faint imprints.
**Usage:** "Temporal ghosting from TAA; we increase the history buffer length or add a reset trigger."
**Related:** motion vectors, history accumulation, disocclusion, TAA

### smearing (motion smear)
**Meaning:** Over-blurring of fast-moving objects in temporally accumulated buffers, making them appear smeared across the frame.
**Usage:** "Smearing on the spinning wheel; we adjust the motion vector quality or reduce accumulation steps."
**Related:** motion vectors, TAA, accumulation length, temporal stability

---
### shadow map
**Meaning:** A depth texture rendered from a light's viewpoint, storing distance to occluders so receivers can test whether they sit in shadow.
**Usage:** "The shadow map only covers 40 meters; tighten its bounds or the texels get huge."
**Related:** shadow bias, texel density, cascaded shadow maps, shadow resolution

### cascaded shadow maps (CSM, cascade shadow maps)
**Meaning:** Shadow maps split into concentric frustum slices, each with increasing texel size, giving crisp shadows near the camera and coarse shadows far away.
**Usage:** "CSM splits are too even; push the first cascade closer so nearby shadows stop crawling."
**Related:** shadow map, cascade seam, shadow distance, shadow fade

### normal bias
**Meaning:** A receiver-side shadow bias that offsets the shading point along its normal before the depth test, reducing acne on slanted surfaces.
**Usage:** "Acne on the ramp was worst at grazing angles; normal bias scaled by texel size fixed it."
**Related:** shadow bias, shadow acne, slope-scale depth bias, texel size

### slope-scale depth bias
**Meaning:** A depth bias proportional to surface slope relative to the light, applied in the shadow depth comparison to stop self-shadowing on angled faces.
**Usage:** "Raise slope-scale bias a touch on the cliff faces; the flat ground is fine where it is."
**Related:** normal bias, shadow acne, shadow bias, depth bias

### texel snapping (shadow texel snapping)
**Meaning:** Quantizing the shadow camera position to shadow-map texel increments so the map stays stable in world space as the camera moves.
**Usage:** "Without texel snapping the whole shadow field swims whenever the camera pans."
**Related:** shadow map, shadow swimming, texel density, shadow jitter

### shadow swimming
**Meaning:** Artifacts where shadows appear to crawl or swim over surfaces as the camera moves, usually from texel misalignment or unstable shadow maps.
**Usage:** "Shadow swimming on the warehouse floor; snap the shadow camera to texel increments."
**Related:** texel snapping, shadow crawling, shadow jitter, shadow map

### shadow crawling
**Meaning:** Slow creeping or boiling of shadow edges frame to frame, typically at grazing angles or low shadow resolution.
**Usage:** "Crawling along the roofline at dawn; bump the cascade resolution for the first slice."
**Related:** shadow swimming, shadow aliasing, cascade resolution

### shadow terminator problem
**Meaning:** A hard, incorrect shadow boundary on curved surfaces lit at grazing angles, where smooth normals make the terminator shift or self-shadow.
**Usage:** "That dark band on the ball is the shadow terminator problem; soften it or move the light."
**Related:** terminator softening, shadow acne, normal bias, diffuse GI

### shadow acne
**Meaning:** Striped self-shadowing artifacts on lit surfaces, caused by depth comparison precision errors between the shadow map and receiver depth.
**Usage:** "Striped acne on the sphere; the bias is too low for this texel density."
**Related:** shadow bias, normal bias, slope-scale depth bias, shadow map

### cascade seam
**Meaning:** A visible line where adjacent shadow cascades meet, appearing as a brightness step or resolution change across the seam.
**Usage:** "There's a hard cascade seam across the road; blend the cascades over a wider band."
**Related:** cascaded shadow maps, shadow fade, cascade blending, LOD popping

### shadow popping (cascade pop)
**Meaning:** A sudden visible change when an object crosses a cascade boundary or shadow distance threshold and its shadow resolution or presence flips.
**Usage:** "Shadows pop at 30 meters; fade them out over the last 10 meters instead of cutting."
**Related:** shadow fade, cascade seam, shadow distance, LOD popping

### shadow fade (distance fade)
**Meaning:** Gradually fading shadows out with distance so they disappear without a visible cut-off line.
**Usage:** "The shadow distance ends mid-field; add a fade band so the cut-off is invisible."
**Related:** shadow distance, shadow popping, cascade seam, shadow quality

### contact shadow (contact hardening)
**Meaning:** Darkening tight to the contact area where an object meets a surface, grounding it visually even when the shadow map is too coarse.
**Usage:** "Feet float without contact shadows; add a short-range contact darkening pass."
**Related:** ambient occlusion, blob shadow, penumbra, shadow radius

### blob shadow
**Meaning:** A cheap dark gradient decal projected under an object, used instead of a real shadow map on low-end hardware or tiny props.
**Usage:** "Mobile build uses blob shadows under pickups; full shadow maps were too expensive."
**Related:** planar shadow, contact shadow, fake shadow, shadow catcher

### planar shadow (projected shadow)
**Meaning:** A projected, flattened shadow rendered onto a plane, historically used for characters on flat ground before shadow maps were affordable.
**Usage:** "The old planar shadow still works for the lobby; the floor is perfectly flat."
**Related:** blob shadow, shadow catcher, shadow map

### shadow catcher
**Meaning:** An invisible material or plane that receives shadows but renders nothing else, used to ground composited or transparent objects.
**Usage:** "The glass table is invisible but catches shadows; that's the shadow catcher plane."
**Related:** planar shadow, transparent shadow receiving, composited object

### percentage-closer filtering (PCF, PCF soft shadows)
**Meaning:** Filtering the shadow map comparison over a small kernel of texels so shadow edges soften instead of aliasing hard.
**Usage:** "PCF with a 3x3 kernel softened the edge but the contact still looks detached."
**Related:** PCSS, shadow radius, penumbra, shadow filtering

### percentage-closer soft shadows (PCSS)
**Meaning:** A two-step soft shadow technique that estimates occluder size, then filters with a matching penumbra width for contact-hard, distant-soft shadows.
**Usage:** "PCSS gives us tight contact under the crate and soft shadows down the wall; worth the cost here."
**Related:** PCF, penumbra, shadow radius, soft shadows

### variance shadow maps (VSM)
**Meaning:** Shadow maps storing depth mean and variance, blurred to produce soft shadows, though prone to light leaking through thin geometry.
**Usage:** "VSM blur leaks light through the thin wall; we fell back to PCF for interiors."
**Related:** EVSM, light leak, shadow blur radius, soft shadows

### exponential variance shadow maps (EVSM)
**Meaning:** An extension of variance shadow maps using exponential depth moments, reducing light bleeding compared to plain VSM.
**Usage:** "EVSM cut most of the bleeding; remaining leak is only at the thinnest geometry."
**Related:** variance shadow maps, light leak, soft shadows, moment shadows

### linearly transformed cosines (LTC)
**Meaning:** An area-light shading method that transforms the light shape analytically for realistic soft specular and diffuse from rect lights.
**Usage:** "Rect lights with LTC finally look like real ceiling panels instead of point glows."
**Related:** rect area light, area light specular, soft shadows, physical lights

---
### shadow atlas
**Meaning:** A single texture packing multiple shadow maps (for many lights) into tiles, so many shadow-casting lights can share one render target.
**Usage:** "The atlas is full; the street lights are evicting each other's shadow tiles."
**Related:** shadow map, shadow cache, light culling, tile management

### shadow cache (shadow atlas cache)
**Meaning:** Reusing rendered shadow maps across frames for static lights and casters instead of re-rendering them every frame.
**Usage:** "Enable the shadow cache for interiors; nothing moving means we render each map once."
**Related:** shadow atlas, static shadow, GPU cost, invalidation

### virtual shadow maps (VSM in page-table sense, virtual shadow mapping)
**Meaning:** A paged shadow system that streams high-resolution shadow tiles on demand around the camera, avoiding one fixed-resolution map per light.
**Usage:** "Virtual shadow maps give us cinematic close-up shadows without a 16k single map."
**Related:** shadow map, texture streaming, mip paging, shadow resolution

### shadow resolution (shadow map resolution)
**Meaning:** The texel count of a shadow map, trading sharpness against memory and render cost.
**Usage:** "Drop the far cascade to 1024; near shadows keep 2048 where players actually look."
**Related:** texel density, shadow map, cascade resolution, shadow quality

### texel density (lighting)
**Meaning:** How many shadow or lightmap texels cover a world area; uneven density makes some surfaces sharp and others blobby.
**Usage:** "Texel density is half on the back wall, so its shadows look smeared compared to the front."
**Related:** shadow resolution, lightmap texel density, cascade distribution

### penumbra and umbra
**Meaning:** The umbra is the fully shadowed core of a shadow; the penumbra is the partially lit fringe around it, widening with distance and light size.
**Usage:** "The penumbra stretches 2 meters at the wall; shrink the light source radius to tighten it."
**Related:** soft shadows, PCSS, light radius, shadow radius

### shadow radius (PCF kernel radius)
**Meaning:** The world-space filter width used when sampling a shadow map, controlling softness independently of map resolution.
**Usage:** "Increase the shadow radius for the overcast preset so edges go properly soggy."
**Related:** PCF, PCSS, penumbra, contact hardening

### directional light
**Meaning:** A light with direction but no position, such as the sun, casting parallel rays across the whole scene.
**Usage:** "The directional light drives the outdoor shadows; its angle sets the time of day."
**Related:** point light, spot light, shadow camera bounds, sun angle

### point light attenuation
**Meaning:** How a point light's intensity falls off with distance, following physical inverse-square falloff inside a cutoff range.
**Usage:** "Point light attenuation kills the falloff at 6 meters; the corridor behind it goes black."
**Related:** inverse-square falloff, light range, physically correct lighting, spot light

### spotlight cone and falloff
**Meaning:** A spot light emits within a cone angle with a soft falloff at the cone edge, defined by inner and outer cone angles.
**Usage:** "The outer cone is too wide; the stage spill is washing out the front row."
**Related:** point light, light attenuation, penumbra, stage lighting

### rect area light (rect light)
**Meaning:** A rectangular emissive area light producing soft, directionally stretched highlights and shadows like a window or ceiling panel.
**Usage:** "Rect area lights on the ceiling gave us those long soft highlights on the floor."
**Related:** linearly transformed cosines, area light specular, point light, IBL

### light cookie (gobo, projected texture)
**Meaning:** A texture projected through a light to shape its pattern, such as window-frame light or dappled foliage shadows.
**Usage:** "The cookie through the porch light fakes the window pattern on the wall."
**Related:** spotlight, projected texture, fake shadows, light function

### light units (lux, candela, lumens, nits)
**Meaning:** Physical units for light: lumens for total flux, candela for intensity per steradian, lux for illuminance, and nits for luminance.
**Usage:** "Swap the presets to physical units; 800 candela reads right for a street lamp."
**Related:** physically correct lighting, inverse-square falloff, HDR exposure, intensity scale

### inverse-square falloff
**Meaning:** Physical light attenuation where intensity drops with the square of distance, so doubling distance quarters the brightness.
**Usage:** "Inverse-square falloff means our torch dies fast; bump intensity instead of removing falloff."
**Related:** point light attenuation, light units, physically correct lighting, light range

### physically correct lighting (physical light units mode)
**Meaning:** A lighting mode where intensities use real-world units and falloff, making exposure predictable across scenes and hardware.
**Usage:** "Switching to physically correct lighting broke every old preset; re-authored the lamp intensities."
**Related:** light units, inverse-square falloff, exposure, legacy lighting

### emissive (emissive material)
**Meaning:** A surface or material that emits light into the scene without being a dynamic light source, often feeding bloom and IBL.
**Usage:** "The emissive strip doesn't light the room, but bloom makes it read as a real light source."
**Related:** bloom, IBL, indirect lighting, fake light

### image-based lighting (IBL, image based lighting)
**Meaning:** Lighting from an environment image or probe capture that supplies ambient diffuse and specular reflections to materials.
**Usage:** "IBL from the sky capture fixed the flat metal; the car finally picks up the horizon."
**Related:** reflection probe, irradiance probe, environment map, skylight

### reflection probe
**Meaning:** A capture point that records the surrounding scene into a cubemap or irradiance volume for specular and ambient lighting nearby.
**Usage:** "Add a reflection probe in the tunnel; the old one still shows daylight."
**Related:** light probe, IBL, cubemap, probe blending, irradiance volume

### irradiance probe
**Meaning:** A probe storing diffuse ambient light (often as spherical harmonics) sampled by surfaces instead of a full environment reflection.
**Usage:** "Irradiance probes in the cave carry the bounce; no direct lights down there."
**Related:** reflection probe, spherical harmonics, lightmap, ambient light

### skylight (ambient skylight)
**Meaning:** Ambient lighting derived from the sky or environment, filling shadows with sky color and energy.
**Usage:** "The skylight is too blue at noon; tie its color to the sun elevation."
**Related:** IBL, environment light, hemisphere light, ambient occlusion

---
### hemisphere light
**Meaning:** A simple ambient light blending a sky color from above with a ground color from below, based on surface normal direction.
**Usage:** "The hemisphere light gives cheap sky bounce; tweak ground color for the desert sand."
**Related:** skylight, ambient light, IBL, normal-based lighting

### ambient light (flat ambient)
**Meaning:** A constant light added to all surfaces regardless of direction, used sparingly to lift pure-black areas.
**Usage:** "Flat ambient at 0.05 stops pitch black corners without killing the mood."
**Related:** hemisphere light, skylight, AO, exposure

### probe blending (light probe stitching)
**Meaning:** Blending between nearby light or reflection probes so lighting transitions smoothly as objects move through the volume.
**Usage:** "Probe blending pops at the doorway; widen the blend distance between interior and exterior probes."
**Related:** reflection probe, irradiance probe, light probe leak, tetrahedral blending

### light probe leak
**Meaning:** Light from a bright area bleeding through walls into probes on the dark side, because probes sample space the wall should block.
**Usage:** "Probe leak under the stairs; the probe is sampling the lit corridor through the wall."
**Related:** probe blending, light leak, irradiance probe, occluder-aware probes

### spherical harmonics (SH lighting)
**Meaning:** A compact mathematical basis for storing smooth directional lighting, used to compress probe ambient into a few coefficients per probe.
**Usage:** "SH probes store only nine coefficients; enough for diffuse bounce, useless for sharp reflections."
**Related:** irradiance probe, light probe compression, ambient lighting, IBL

### octahedral probe encoding
**Meaning:** Encoding a direction or normal in two components by mapping it onto an octahedron, a compact alternative for probe storage.
**Usage:** "Octahedral encoding halves probe storage with no visible loss on diffuse."
**Related:** spherical harmonics, probe compression, normal encoding, cubemap

### screen-space ambient occlusion (SSAO, screen space AO)
**Meaning:** Ambient occlusion computed per-pixel from the depth buffer, darkening crevices and contact areas in screen space.
**Usage:** "SSAO grounding improved the props, but it halos at the screen edges on thin geometry."
**Related:** GTAO, HBAO, bent normals, contact shadow

### horizon-based ambient occlusion (HBAO)
**Meaning:** An SSAO variant that marches rays in screen space to find the horizon angle and estimates occlusion more accurately than depth-only sampling.
**Usage:** "HBAO fixed the mushy corners SSAO left around the crates."
**Related:** SSAO, GTAO, ambient occlusion, horizon search

### ground-truth ambient occlusion (GTAO)
**Meaning:** A screen-space AO approximation using horizon angles from depth and normals, designed to match offline ground-truth occlusion closely.
**Usage:** "GTAO matches the baked AO well enough that we dropped the bake for dynamic objects."
**Related:** HBAO, SSAO, baked AO, bent normals

### bent normal
**Meaning:** A modified surface normal pointing away from occluders, used by AO methods to bend ambient lighting realistically.
**Usage:** "Bent normals from the AO bake stop the wall looking uniformly dark in corners."
**Related:** GTAO, HBAO, AO bake, hemisphere lighting

### baked ambient occlusion (precomputed AO)
**Meaning:** Ambient occlusion precomputed into lightmaps or vertex data at build time, giving stable contact darkening at no runtime cost.
**Usage:** "Baked AO in the lightmap grounds every static prop; dynamic actors still need SSAO."
**Related:** lightmap, vertex AO, GTAO, contact shadow

### lightmap texel density
**Meaning:** The number of lightmap texels per world area; inconsistent density causes uneven shadow sharpness and bleeding across a level.
**Usage:** "Lightmap texel density doubles on the roof; rescale UVs so the whole level matches."
**Related:** texel density, lightmap UV, lightmap bleeding, UV2

### lightmap UV channel (UV2, second UV set)
**Meaning:** A dedicated, non-overlapping UV layout for lightmaps, separate from the texture UVs used for shading.
**Usage:** "The mesh has no UV2; the lightmap looks like noise until we generate a proper second set."
**Related:** lightmap texel density, lightmap packing, unwrapping, AO bake

### lightmap bleeding (texel bleeding, dilation)
**Meaning:** Light or color leaking across lightmap atlas borders and UV seams because padded texels sample neighboring islands.
**Usage:** "Bleeding streaks along the wall edge; increase padding and dilation in the bake."
**Related:** lightmap padding, mip bleeding, atlas packing, light leak

### lightmap padding and dilation
**Meaning:** Extending lightmap island edges outward with sampled colors so mip levels and filtering do not pull in black or foreign texels.
**Usage:** "More dilation killed the black fringe at distance; mip bleeding was the culprit."
**Related:** lightmap bleeding, mip bleeding, atlas gutter

### lightmap bake resolution (texel resolution per mesh)
**Meaning:** The chosen lightmap resolution for an object or area, controlling shadow detail versus bake time and memory.
**Usage:** "Hero props bake at 512, walls at 128; bake time dropped by half."
**Related:** lightmap texel density, bake time, memory budget

### mixed lighting modes (baked / realtime / shadowmask)
**Meaning:** Per-light settings choosing baked-only, realtime-only, or mixed lighting where shadows update realtime but indirect stays baked.
**Usage:** "Put the moving spotlight in shadowmask mode; the bounce stays baked, the shadow updates."
**Related:** baked lighting, realtime GI, shadowmask, lightmap

### light shaft (god rays, volumetrics shaft)
**Meaning:** Visible beams of light through openings, produced by volumetric scattering or screen-space radial blur from a bright source.
**Usage:** "God rays through the blinds sell the dusty interior; keep the volumetric shaft subtle."
**Related:** volumetrics, participating media, scattering, fog

### volumetric fog (height fog volume)
**Meaning:** Fog with density varying by height and volume, so fog pools in valleys and interiors while ridges stay clear.
**Usage:** "Exponential height fog fills the valley; the hilltops stay readable."
**Related:** height fog, participating media, scattering, extinction

### participating media
**Meaning:** A volume (fog, smoke, fire) that absorbs and scatters light throughout its extent, the basis of volumetric rendering.
**Usage:** "The smoke is a participating medium; density is modulated by the noise texture."
**Related:** volumetrics, scattering phase function, extinction, transmittance

### scattering phase function (Rayleigh / Mie)
**Meaning:** The angular distribution of scattered light: Rayleigh scatters blue at small particles (sky), Mie scatters forward strongly (haze, sunsets).
**Usage:** "Mie forward scattering gives the sunset glow; Rayleigh alone goes grey at dusk."
**Related:** anisotropic scattering, participating media, Henyey-Greenstein, sky rendering

### single vs multiple scattering
**Meaning:** Single scattering traces light bouncing once in a volume; multiple scattering accounts for light bouncing repeatedly, costing more but looking deeper.
**Usage:** "Multiple scattering in the fog removed the flat grey; clouds finally have internal shading."
**Related:** scattering phase function, volumetrics, transmittance, extinction

### practical light
**Meaning:** A light source that is visible in the scene as an object, such as a lamp, screen or torch, rather than a hidden fill light.
**Usage:** "Every light in the bar should be a practical; put a fixture wherever the light is coming from."
**Related:** motivated lighting, emissive, rect area light

### motivated lighting
**Meaning:** Lighting placed so each source has a believable origin in the world, such as a window, lamp or fire, even when its exact position or strength is cheated.
**Usage:** "That rim on the boss has no motivation; hang a lantern behind him so the light makes sense."
**Related:** practical light, three-point lighting, rim light

### three-point lighting (key, fill, rim)
**Meaning:** The classic setup of a strong key light, a softer fill light on the shadow side and a rim light from behind to separate the subject from the background.
**Usage:** "Cutscene faces look flat; start from three-point lighting and then motivate each light."
**Related:** fill light, rim light, motivated lighting

### rim light (back light)
**Meaning:** A light placed behind the subject that outlines its silhouette with a bright edge, separating it from the background.
**Usage:** "Add a cool rim on the player in dark caves so the silhouette still reads."
**Related:** three-point lighting, Fresnel rim effect, silhouette readability

### fill light (bounce card)
**Meaning:** A soft, low-intensity light that lifts the shadow side of a subject; in film it often comes from a white bounce card, in games from a shadowless local light.
**Usage:** "Use a shadowless fill on the dialogue camera instead of raising the ambient for the whole level."
**Related:** three-point lighting, rim light, ambient light

### time-of-day lighting (day-night cycle)
**Meaning:** Lighting driven by the in-game clock, moving the sun and moon and changing sky, fog, exposure and GI so the scene stays correct at every hour.
**Usage:** "At 6 pm the time-of-day curve drops the sun intensity too fast; the exposure can't keep up."
**Related:** physical sun and sky intensity, real-time GI, exposure adaptation, moonlight

### cascade blending (cascade transition)
**Meaning:** Fading between two shadow cascades over a band near their border, sampling both and blending, so the resolution change is not a visible line.
**Usage:** "Widen the cascade blend band to 10%; the seam is visible on the road when you drive."
**Related:** cascaded shadow maps, cascade seam, shadow popping

### screen-space shadows
**Meaning:** Short shadow rays marched through the depth buffer toward the light to add small-scale shadows that the shadow map is too coarse to capture.
**Usage:** "Turn on screen-space shadows for the main light; the fingers don't shadow the cheek at all."
**Related:** contact shadow, shadow map, hierarchical-Z (HZB)

### distance field shadows (mesh distance fields)
**Meaning:** Shadows traced by sphere-marching signed distance fields of the meshes, giving soft, wide shadows at long range far more cheaply than shadow maps.
**Usage:** "Past the last cascade we switch to distance field shadows, so mountains still shadow the valley."
**Related:** signed distance fields in shaders, cascaded shadow maps, distance field AO

### distance field AO (DFAO)
**Meaning:** Ambient occlusion computed by cone-tracing mesh distance fields, covering much larger distances than screen-space AO and not depending on what is on screen.
**Usage:** "DFAO darkens under the bridge even when the bridge deck is off-screen; SSAO never could."
**Related:** distance field shadows, skylight occlusion, screen-space ambient occlusion

### cloud shadows
**Meaning:** Moving shadows cast by clouds onto the landscape, usually from a projected cloud density texture or by tracing the volumetric clouds toward the sun.
**Usage:** "Cloud shadows make the open plains feel alive; scroll them with the wind so they match the sky."
**Related:** volumetric clouds, light cookie, wind system, directional light

### micro-shadowing
**Meaning:** Shadowing from surface detail too small for geometry, approximated by using the AO map or normal map to darken the direct light in crevices.
**Usage:** "The brick normal map looks pasted on under the sun; apply micro-shadowing from the AO channel."
**Related:** ambient occlusion, specular occlusion, normal mapping

### specular highlight
**Meaning:** The bright spot where a light reflects toward the viewer; its size and sharpness come from the surface roughness, its colour from the specular or metal colour.
**Usage:** "The highlight on the helmet is too small for that roughness; check the roughness map isn't inverted."
**Related:** GGX distribution, roughness map, specular aliasing, anisotropic highlight

### exponential height fog
**Meaning:** Analytic fog whose density falls off exponentially with height, evaluated per pixel from the camera ray without volumetric sampling; cheap and smooth for valleys and horizons.
**Usage:** "Keep exponential height fog for the distance and only use volumetric fog near the camera."
**Related:** volumetric fog, aerial perspective, atmospheric haze
