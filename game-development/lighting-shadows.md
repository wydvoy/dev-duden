### ray tracing (RT)
**Meaning:** A rendering technique that simulates light paths by tracing rays through the scene, computing direct and indirect lighting with physical accuracy.
**Usage:** "Enabling RT reflections adds ~4ms on the RTX 4080; we blend with screen-space reflections for performance."
**Related:** path tracing, screen-space reflections, denoising, GI
**Plain:** A way of drawing images that imitates how light travels by following lines of light through the scene, calculating both direct and bounced lighting realistically.
**Simple:** A game traces lines from your eye through each dot on screen to see what they hit and how lights reach that spot.

### path tracing (PT)
**Meaning:** A fully recursive ray tracing algorithm that evaluates all light transport paths; the theoretical foundation of physically based rendering.
**Usage:** "Pure path tracing at 1080p/60fps still requires denoising; we use a hybrid approach."
**Related:** ray tracing, indirect lighting, BRDF, render quality
**Plain:** A form of ray tracing that keeps following light as it bounces, considering all the ways light can reach a point. It is the basis of realistic physically based images.
**Simple:** A beam of light from a lamp bounces off the floor, then a mirror, then a wall before reaching your eye, and every bounce gets counted.

### global illumination (GI)
**Meaning:** Light that bounces off surfaces multiple times, filling in indirect lighting and soft shadows; essential for realistic indirect light.
**Usage:** "Baked GI gives us cheap indirect light; dynamic GI is too expensive for real-time."
**Related:** light bounces, indirect lighting, precomputed lightmaps
**Plain:** Light that bounces off surfaces several times, filling scenes with indirect light and soft shadows, which is key for realistic lighting.
**Simple:** Sunlight hits only the floor by the window, yet the whole room glows softly because light bounces off the floor and walls.

### BRDF / BSDF (BRDF/BSDF)
**Meaning:** Bidirectional Reflectance Distribution Function / Bidirectional Scattering Distribution Function; describes how light is reflected/scattered at a surface point.
**Usage:** "Our PBR BRDF uses theGGX distribution; it handles anisotropic highlights correctly."
**Related:** material shading, microfacet theory, geometry function
**Plain:** A description of how light reflects off a surface at one point (BRDF), or more broadly also passes through or scatters (BSDF), for each incoming and outgoing direction.
**Simple:** Shine a torch at a mirror, chalk and frosted glass. Each sends the light off differently, and that difference is what's described.

### PBR (Physically Based Rendering)
**Meaning:** A shading model that accurately represents real-world material behavior using energy conservation and measurable parameters (albedo, roughness, metalness).
**Usage:** "Switching to PBR unified our material pipeline across console and PC."
**Related:** energy conservation, metalness/roughness, IBL, shader graph
**Plain:** A shading approach that mimics how real materials handle light, never reflecting more light than arrives, using measurable settings like base colour, roughness and how metallic it is.
**Simple:** A gold ring and a rubber ball in a game look right under any lighting, because each follows how its real material behaves.

### ambient occlusion (AO)
**Meaning:** A shading approximation that darkens creases and enclosed spaces where ambient light cannot reach; simulates occlusion from indirect lighting.
**Usage:** "Screen-space AO adds depth to the scene without extra geometry passes."
**Related:** depth-based occlusion, horizon-based AO, screen-space
**Plain:** A shading shortcut that darkens creases and enclosed spaces where surrounding soft light can't easily reach.
**Simple:** The corners where walls meet the floor and the gaps between a sofa's cushions look slightly darker, like in a real room.

### baked lighting / lightmaps
**Meaning:** Precomputed lighting data stored in texture maps (lightmaps) and applied at runtime; static lights use these for free shading.
**Usage:** "Baked lightmaps for the courtyard give us 50+ indirect light sources at zero cost."
**Related:** static lighting, lightmap UV, probe placement, light probes
**Plain:** Lighting is worked out ahead of time and saved into special images (lightmaps). While the game runs, those images are simply laid over surfaces, so lights that never move cost almost nothing.
**Simple:** Before you play, the game paints the courtyard's sunlight onto the stones. During play, the bright patches are already there, like a painted wall.

### light probes
**Meaning:** Point or area samples in world space that store indirect lighting information; used to light dynamic objects in otherwise static GI environments.
**Usage:** "Light probes interpolate GI for the moving character; shadows stay consistent."
**Related:** probing radius, baked GI, dynamic objects, reflection probes
**Plain:** Small points placed around a level record how much bounced light reaches them. Moving characters borrow light from nearby points, so they match a scene whose lighting was worked out in advance.
**Simple:** A hero walks from a sunny hall into a red-lit cave. Little markers along the way hand over warmer, redder light as the hero passes.

### volumetrics
**Meaning:** Volume rendering techniques that simulate participating media (fog, smoke, fire) using scattering and absorption coefficients.
**Usage:** "Volumetric fog rays sell the atmosphere; we sample the density buffer along the view ray."
**Related:** Ray marching, density, scattering coefficient, height fog
**Plain:** Techniques that draw fog, smoke or fire as a filled space. Light gets partly soaked up and partly scattered by the material inside, instead of only bouncing off surfaces.
**Simple:** Sunlight enters a dusty barn. The air itself glows in beams, and the far wall looks hazy behind the floating dust.

### peter-panning (shadow peter-panning)
**Meaning:** Shadow acne artifact where shadows appear to detach from the casting object, as if the shadow is a few units behind.
**Usage:** "Peter-panning occurs when the light depth bias is too low; we add a world-space bias."
**Related:** shadow acne, light bias, depth margin, contact hardening
**Plain:** A shadow glitch where the shadow looks detached from the object that casts it, sitting slightly away from it as if pushed back a little.
**Simple:** A character stands on the floor, but their shadow starts a step behind their shoes, as if they were floating.

### light leaks
**Meaning:** Unwanted brightness bleeding around shadow boundaries or through geometry, often from insufficient shadow bias or radius sampling.
**Usage:** "Light leaks around the window frame; we need to tighten the shadow map filtering."
**Related:** soft shadows, filtering, shadow acne, bias
**Plain:** Brightness sneaks into places that should be dark, around shadow edges or through walls. Shadow settings that are too loose or too rough are a common cause.
**Simple:** A closed room should be dark, yet a thin bright line glows along the bottom of the wall where outside sunlight sneaks through.

### shadow bias
**Meaning:** A depth offset applied during shadow mapping to prevent acne; expressed as a scale (lambda) and units (delta).
**Usage:** "Increasing shadow bias eliminates acne but may cause peter-panning; we balance both."
**Related:** shadow acne, peter-panning, slope scale, normalization
**Plain:** A small depth offset used when checking shadows, so a surface doesn't wrongly shadow itself. Too little leaves striped speckles; too much can make shadows detach from objects.
**Simple:** Shadows look like zebra stripes on a ball. Nudge one slider and the stripes vanish, but push it too far and the shadow floats away.

### banding (color banding)
**Meaning:** Visible steps in smooth gradients, typically in depth or normal buffers, caused by low bit depth or quantization.
**Usage:** "Color banding in the sky gradient; we dither the export to break up the steps."
**Related:** gradient quantization, dithering, bit depth, normals
**Plain:** Smooth color fades show visible steps instead of a gentle blend. This happens when too few shades are available to store the fade, so nearby colors get rounded to the same value.
**Simple:** A sunset sky should fade gently from orange to purple, but instead it shows clear stripes, like a stack of paint swatches.

### shimmering (alias/shimmer)
**Meaning:** High-frequency temporal aliasing where texture or geometry appears to flicker or shimmer during motion, often from insufficient mip level selection.
**Usage:** "Shimmering on distant grass; we add LOD bias to the normal map sampling."
**Related:** mipmapping, texture filtering, temporal aliasing, anti-aliasing
**Plain:** Fine textures or thin shapes flicker and sparkle while the camera moves, because the screen can't show their tiny details cleanly. A poorly chosen smaller version of the texture is a common cause.
**Simple:** You walk across a field and the distant grass twinkles and flickers, even though nothing in the field is actually moving.

### specular aliasing
**Meaning:** High-frequency specular highlights that break up into jagged or flickering patterns due to undersampling the specular lobe.
**Usage:** "Specular aliasing on polished metal; we use importance sampling and mip-level LOD."
**Related:** microfacet distribution, importance sampling, BRDF sampling, mip levels
**Plain:** Shiny highlights on a surface break into jagged or flickering spots because the shine is checked at too few points to capture its tiny, sharp shape.
**Simple:** A polished sword turns in your hand, and its bright gleam sparkles and jitters in little dots instead of gliding smoothly.

### z-fighting (depth fighting)
**Meaning:** Flickering where two surfaces lie at almost the same depth, so limited depth precision makes different pixels pick a different winner each frame. Fixes are separating the surfaces, a depth bias, moving the near plane out or using reversed Z.
**Usage:** "The baseboard is z-fighting with the wall, so move it out a few millimetres or push the near plane further away."
**Related:** depth buffer precision, near/far planes, floating-point depth, offset
**Plain:** Two surfaces sit at almost exactly the same depth, so the renderer can't tell which is in front. Pixels flip between them and the surfaces flicker.
**Simple:** A poster is glued flat to a wall. As you walk past, patches of wall and poster flicker through each other.

### ghosting (temporal ghosting)
**Meaning:** A trailing artifact in temporally rendered effects (TAA, motion blur) where previous frames leave faint imprints.
**Usage:** "Temporal ghosting from TAA; we increase the history buffer length or add a reset trigger."
**Related:** motion vectors, history accumulation, disocclusion, TAA
**Plain:** A trailing glitch in effects that reuse earlier frames, such as smoothing or motion blur. Faint copies of an object from past frames linger behind it.
**Simple:** A car races across the screen and leaves a faint see-through copy of itself trailing behind for a moment.

### smearing (motion smear)
**Meaning:** Over-blurring of fast-moving objects in temporally accumulated buffers, making them appear smeared across the frame.
**Usage:** "Smearing on the spinning wheel; we adjust the motion vector quality or reduce accumulation steps."
**Related:** motion vectors, TAA, accumulation length, temporal stability
**Plain:** Fast-moving objects get blurred too much because the image builds up across frames, so they look smeared across the screen instead of sharp.
**Simple:** A spinning bicycle wheel turns into a muddy gray smudge, and you can't see its spokes at all.

---
### shadow map
**Meaning:** A depth texture rendered from a light's viewpoint, storing distance to occluders so receivers can test whether they sit in shadow.
**Usage:** "The shadow map only covers 40 meters; tighten its bounds or the texels get huge."
**Related:** shadow bias, texel density, cascaded shadow maps, shadow resolution
**Plain:** An image drawn from a light's point of view that records how far away the nearest blocking object is. Other surfaces check it to see whether something blocks the light, putting them in shadow.
**Simple:** Pretend you are the lamp and note how close each object is to you. Anything sitting behind something closer stays in the dark.

### cascaded shadow maps (CSM, cascade shadow maps)
**Meaning:** Shadow maps split into concentric frustum slices, each with increasing texel size, giving crisp shadows near the camera and coarse shadows far away.
**Usage:** "CSM splits are too even; push the first cascade closer so nearby shadows stop crawling."
**Related:** shadow map, cascade seam, shadow distance, shadow fade
**Plain:** Shadow detail is split into several zones by distance from the camera. Nearby zones get sharp, detailed shadows, while each zone further away gets blurrier ones.
**Simple:** Shadows of rocks at your feet are crisp, shadows of trees across the field are softer, and mountain shadows far away are blurry.

### normal bias
**Meaning:** A receiver-side shadow bias that offsets the shading point along its normal before the depth test, reducing acne on slanted surfaces.
**Usage:** "Acne on the ramp was worst at grazing angles; normal bias scaled by texel size fixed it."
**Related:** shadow bias, shadow acne, slope-scale depth bias, texel size
**Plain:** A shadow fix that nudges each point outward from its surface, in the direction the surface faces, before checking for shadow. This reduces striped speckles on slanted surfaces.
**Simple:** A ramp is covered in stripy dark speckles. Lift each spot a hair off the surface before testing for shade, and the ramp looks clean.

### slope-scale depth bias
**Meaning:** A depth bias proportional to surface slope relative to the light, applied in the shadow depth comparison to stop self-shadowing on angled faces.
**Usage:** "Raise slope-scale bias a touch on the cliff faces; the flat ground is fine where it is."
**Related:** normal bias, shadow acne, shadow bias, depth bias
**Plain:** A shadow fix that adds more depth offset the more steeply a surface is tilted away from the light, so angled faces stop wrongly shadowing themselves.
**Simple:** Flat ground looks fine, but a steep cliff shows stripes. A setting gives the tilted cliff extra room while leaving the flat ground alone.

### texel snapping (shadow texel snapping)
**Meaning:** Quantizing the shadow camera position to shadow-map texel increments so the map stays stable in world space as the camera moves.
**Usage:** "Without texel snapping the whole shadow field swims whenever the camera pans."
**Related:** shadow map, shadow swimming, texel density, shadow jitter
**Plain:** The shadow's viewpoint is moved only in whole steps matching the shadow image's grid, so shadows stay fixed in place in the world while the camera moves.
**Simple:** A shadow drawn on graph paper only shifts by whole squares, so when you look around, the tree's shadow stays perfectly still.

### shadow swimming
**Meaning:** Artifacts where shadows appear to crawl or swim over surfaces as the camera moves, usually from texel misalignment or unstable shadow maps.
**Usage:** "Shadow swimming on the warehouse floor; snap the shadow camera to texel increments."
**Related:** texel snapping, shadow crawling, shadow jitter, shadow map
**Plain:** Shadows seem to crawl or slide over surfaces as the camera moves. The shadow image's grid not lining up from frame to frame is the usual cause.
**Simple:** You turn the camera and the fence's shadow on the floor wiggles and slides slightly, even though the fence and sun never moved.

### shadow crawling
**Meaning:** Slow creeping or boiling of shadow edges frame to frame, typically at grazing angles or low shadow resolution.
**Usage:** "Crawling along the roofline at dawn; bump the cascade resolution for the first slice."
**Related:** shadow swimming, shadow aliasing, cascade resolution
**Plain:** Shadow edges creep or bubble from frame to frame, often when light hits a surface at a very low angle or the shadow detail is low.
**Simple:** At sunrise, the edge of a roof's shadow keeps fizzing and creeping along the street while everything stands still.

### shadow terminator problem
**Meaning:** A hard, incorrect shadow boundary on curved surfaces lit at grazing angles, where smooth normals make the terminator shift or self-shadow.
**Usage:** "That dark band on the ball is the shadow terminator problem; soften it or move the light."
**Related:** terminator softening, shadow acne, normal bias, diffuse GI
**Plain:** On curved, smoothly shaded shapes lit from a low angle, the line between light and dark becomes hard and wrong, sometimes shifting or darkening the shape's own surface.
**Simple:** A ball lit from the side shows a sharp, ugly dark band where a soft fade into shade should be.

### shadow acne
**Meaning:** Striped self-shadowing artifacts on lit surfaces, caused by depth comparison precision errors between the shadow map and receiver depth.
**Usage:** "Striped acne on the sphere; the bias is too low for this texel density."
**Related:** shadow bias, normal bias, slope-scale depth bias, shadow map
**Plain:** Stripes or speckles of false shadow on lit surfaces. They appear because tiny depth-checking errors make a surface look like it is blocking its own light.
**Simple:** A sunny white wall is covered in thin dark stripes, as if the wall were casting shade on itself.

### cascade seam
**Meaning:** A visible line where adjacent shadow cascades meet, appearing as a brightness step or resolution change across the seam.
**Usage:** "There's a hard cascade seam across the road; blend the cascades over a wider band."
**Related:** cascaded shadow maps, shadow fade, cascade blending, LOD popping
**Plain:** A visible line where two neighboring shadow zones meet, showing a jump in brightness or sharpness across the line.
**Simple:** Walking down a road, you see a straight line across it: crisp shadows on one side, blurry ones on the other.

### shadow popping (cascade pop)
**Meaning:** A sudden visible change when an object crosses a cascade boundary or shadow distance threshold and its shadow resolution or presence flips.
**Usage:** "Shadows pop at 30 meters; fade them out over the last 10 meters instead of cutting."
**Related:** shadow fade, cascade seam, shadow distance, LOD popping
**Plain:** A sudden visible change when an object crosses into another shadow zone or past the shadow distance limit, so its shadow abruptly changes sharpness or switches on or off.
**Simple:** You walk away from a tree, and at one exact step its shadow suddenly blinks out instead of slowly disappearing.

### shadow fade (distance fade)
**Meaning:** Gradually fading shadows out with distance so they disappear without a visible cut-off line.
**Usage:** "The shadow distance ends mid-field; add a fade band so the cut-off is invisible."
**Related:** shadow distance, shadow popping, cascade seam, shadow quality
**Plain:** Shadows grow gradually fainter as they get far from the camera, so they vanish smoothly instead of ending at a visible cut-off line.
**Simple:** As you look down a long road, the lamp-post shadows grow lighter and lighter until they gently disappear.

### contact shadow (contact hardening)
**Meaning:** Darkening tight to the contact area where an object meets a surface, grounding it visually even when the shadow map is too coarse.
**Usage:** "Feet float without contact shadows; add a short-range contact darkening pass."
**Related:** ambient occlusion, blob shadow, penumbra, shadow radius
**Plain:** Extra darkening placed right where an object touches a surface. This makes it look firmly placed, even when the normal shadow is too rough to show that small dark area.
**Simple:** A character's feet seem to hover over the floor. A thin dark rim right under each shoe makes them look truly standing.

### blob shadow
**Meaning:** A cheap dark gradient decal projected under an object, used instead of a real shadow map on low-end hardware or tiny props.
**Usage:** "Mobile build uses blob shadows under pickups; full shadow maps were too expensive."
**Related:** planar shadow, contact shadow, fake shadow, shadow catcher
**Plain:** A cheap fake shadow: a soft dark blot placed under an object instead of a real shadow. Used on weaker devices or for very small items.
**Simple:** In a phone game, each coin floating above the floor has a simple dark circle under it, no matter where the sun is.

### planar shadow (projected shadow)
**Meaning:** A projected, flattened shadow rendered onto a plane, historically used for characters on flat ground before shadow maps were affordable.
**Usage:** "The old planar shadow still works for the lobby; the floor is perfectly flat."
**Related:** blob shadow, shadow catcher, shadow map
**Plain:** An object's shape is squashed flat onto a single flat surface and drawn as a dark shadow. This older method only works well on flat ground.
**Simple:** A dancer's dark silhouette is copied and squashed flat onto the smooth floor, sliding along as the dancer moves.

### shadow catcher
**Meaning:** An invisible material or plane that receives shadows but renders nothing else, used to ground composited or transparent objects.
**Usage:** "The glass table is invisible but catches shadows; that's the shadow catcher plane."
**Related:** planar shadow, transparent shadow receiving, composited object
**Plain:** An invisible surface that shows only the shadows falling on it and nothing else. It makes added or see-through objects look like they sit on something.
**Simple:** A virtual cup is placed on a real-photo table. The table surface is invisible, yet the cup's shadow appears on it.

### percentage-closer filtering (PCF, PCF soft shadows)
**Meaning:** Filtering the shadow map comparison over a small kernel of texels so shadow edges soften instead of aliasing hard.
**Usage:** "PCF with a 3x3 kernel softened the edge but the contact still looks detached."
**Related:** PCSS, shadow radius, penumbra, shadow filtering
**Plain:** When checking a shadow, several neighboring points are tested and the results are averaged, so shadow edges come out softer instead of jagged.
**Simple:** A shadow edge looks like stairs. Checking the spots around each pixel and blending them turns the stairs into a soft, smooth edge.

### percentage-closer soft shadows (PCSS)
**Meaning:** A two-step soft shadow technique that estimates occluder size, then filters with a matching penumbra width for contact-hard, distant-soft shadows.
**Usage:** "PCSS gives us tight contact under the crate and soft shadows down the wall; worth the cost here."
**Related:** PCF, penumbra, shadow radius, soft shadows
**Plain:** Shadows are made in two steps: first estimate how much blocking object sits between surface and light, then blur to match, so shadows are sharp at contact and softer farther away.
**Simple:** A pole's shadow is crisp where it touches the ground and grows softer and fuzzier toward its far tip.

### variance shadow maps (VSM)
**Meaning:** Shadow maps storing depth mean and variance, blurred to produce soft shadows, though prone to light leaking through thin geometry.
**Usage:** "VSM blur leaks light through the thin wall; we fell back to PCF for interiors."
**Related:** EVSM, light leak, shadow blur radius, soft shadows
**Plain:** Shadow images that store an average depth and how much depths vary, then blur them for soft shadows. A known downside is light sneaking through thin walls.
**Simple:** Soft blurry shadows look lovely in a garden, but inside a hut, light shines through the thin wall where shadow should be.

### exponential variance shadow maps (EVSM)
**Meaning:** An extension of variance shadow maps using exponential depth moments, reducing light bleeding compared to plain VSM.
**Usage:** "EVSM cut most of the bleeding; remaining leak is only at the thinnest geometry."
**Related:** variance shadow maps, light leak, soft shadows, moment shadows
**Plain:** An improved version of variance shadow maps that stores depth in a stretched, exponential form. This reduces light wrongly sneaking through compared with the plain version.
**Simple:** Light used to glow through a hut's thin wall. With the improved shadows, the wall stays dark except along its very thinnest edge.

### linearly transformed cosines (LTC)
**Meaning:** An area-light shading method that transforms the light shape analytically for realistic soft specular and diffuse from rect lights.
**Usage:** "Rect lights with LTC finally look like real ceiling panels instead of point glows."
**Related:** rect area light, area light specular, soft shadows, physical lights
**Plain:** A way to light objects from flat glowing shapes, like rectangles, by reshaping the light mathematically. It produces realistic soft shine and soft brightness from panel lights.
**Simple:** A ceiling panel's reflection on a shiny floor shows as a long, soft glowing rectangle instead of a tiny bright dot.

---
### shadow atlas
**Meaning:** A single texture packing multiple shadow maps (for many lights) into tiles, so many shadow-casting lights can share one render target.
**Usage:** "The atlas is full; the street lights are evicting each other's shadow tiles."
**Related:** shadow map, shadow cache, light culling, tile management
**Plain:** One large image split into tiles, each holding the shadow image for a different light. Many lights can then share one drawing space for their shadows.
**Simple:** Twenty street lamps each need a shadow picture. All twenty are packed like stamps onto one sheet; when it's full, some lamps lose theirs.

### shadow cache (shadow atlas cache)
**Meaning:** Reusing rendered shadow maps across frames for static lights and casters instead of re-rendering them every frame.
**Usage:** "Enable the shadow cache for interiors; nothing moving means we render each map once."
**Related:** shadow atlas, static shadow, GPU cost, invalidation
**Plain:** Shadow images for lights and objects that don't move are kept and reused across frames instead of being redrawn every frame.
**Simple:** A room's lamp and furniture never move, so their shadows are drawn once and simply reused every moment after.

### virtual shadow maps (VSM in page-table sense, virtual shadow mapping)
**Meaning:** A paged shadow system that streams high-resolution shadow tiles on demand around the camera, avoiding one fixed-resolution map per light.
**Usage:** "Virtual shadow maps give us cinematic close-up shadows without a 16k single map."
**Related:** shadow map, texture streaming, mip paging, shadow resolution
**Plain:** A shadow system that loads sharp shadow tiles only where needed around the camera, instead of keeping one giant fixed-size shadow image for each light.
**Simple:** Like a map app loading detailed streets only where you're looking, sharp shadows fill in near the player while far areas stay simple.

### shadow resolution (shadow map resolution)
**Meaning:** The texel count of a shadow map, trading sharpness against memory and render cost.
**Usage:** "Drop the far cascade to 1024; near shadows keep 2048 where players actually look."
**Related:** texel density, shadow map, cascade resolution, shadow quality
**Plain:** How many pixels a shadow image has. More pixels give sharper shadows but use more memory and take longer to draw.
**Simple:** A tree's shadow drawn with few pixels looks blocky; with many more pixels the leaves show clearly, but the game works harder.

### texel density (lighting)
**Meaning:** How many shadow or lightmap texels cover a world area; uneven density makes some surfaces sharp and others blobby.
**Usage:** "Texel density is half on the back wall, so its shadows look smeared compared to the front."
**Related:** shadow resolution, lightmap texel density, cascade distribution
**Plain:** How many shadow or lighting pixels cover each patch of the world. When this is uneven, some surfaces look sharp and others look blotchy.
**Simple:** Two walls get the same lamp, but one has fewer shadow pixels spread across it, so its shadows look smudgy next to the other's.

### penumbra and umbra
**Meaning:** The umbra is the fully shadowed core of a shadow; the penumbra is the partially lit fringe around it, widening with distance and light size.
**Usage:** "The penumbra stretches 2 meters at the wall; shrink the light source radius to tighten it."
**Related:** soft shadows, PCSS, light radius, shadow radius
**Plain:** The umbra is the fully dark core of a shadow. The penumbra is the half-lit fringe around it, which widens with a bigger light or a greater distance.
**Simple:** Under a desk lamp, your hand's shadow has a solid dark middle and soft fading edges that widen as you lift your hand.

### shadow radius (PCF kernel radius)
**Meaning:** The world-space filter width used when sampling a shadow map, controlling softness independently of map resolution.
**Usage:** "Increase the shadow radius for the overcast preset so edges go properly soggy."
**Related:** PCF, PCSS, penumbra, contact hardening
**Plain:** How wide an area is blended when reading a shadow, measured in the game world. It sets how soft shadow edges look, separately from the shadow image's detail.
**Simple:** Turn one slider and a box's shadow goes from a crisp edge to a fuzzy, cloudy-day edge, without changing anything else.

### directional light
**Meaning:** A light with direction but no position, such as the sun, casting parallel rays across the whole scene.
**Usage:** "The directional light drives the outdoor shadows; its angle sets the time of day."
**Related:** point light, spot light, shadow camera bounds, sun angle
**Plain:** A light with a direction but no position, like the sun. Its rays travel in parallel across the whole scene.
**Simple:** In a game, every tree's shadow points the same way, because the sun's light falls on all of them from one direction.

### point light attenuation
**Meaning:** How a point light's intensity falls off with distance, following physical inverse-square falloff inside a cutoff range.
**Usage:** "Point light attenuation kills the falloff at 6 meters; the corridor behind it goes black."
**Related:** inverse-square falloff, light range, physically correct lighting, spot light
**Plain:** How a light that shines in all directions from one point gets dimmer with distance. Real light fades with the square of distance, and the game stops it entirely past a set range.
**Simple:** A campfire brightly lights nearby faces, dimly lights tents further out, and past a certain distance the dark woods get no light at all.

### spotlight cone and falloff
**Meaning:** A spot light emits within a cone angle with a soft falloff at the cone edge, defined by inner and outer cone angles.
**Usage:** "The outer cone is too wide; the stage spill is washing out the front row."
**Related:** point light, light attenuation, penumbra, stage lighting
**Plain:** A spotlight shines inside a cone. Between an inner and outer cone angle, the light fades out softly instead of ending at a hard edge.
**Simple:** A stage spotlight makes a bright circle on the floor, with a soft fading ring around it before the dark.

### rect area light (rect light)
**Meaning:** A rectangular emissive area light producing soft, directionally stretched highlights and shadows like a window or ceiling panel.
**Usage:** "Rect area lights on the ceiling gave us those long soft highlights on the floor."
**Related:** linearly transformed cosines, area light specular, point light, IBL
**Plain:** A glowing rectangle that gives off light, like a window or ceiling panel. It creates soft shadows and long, stretched shiny highlights.
**Simple:** A tall window lights a room, making long soft glints on the polished floor and gentle, blurry shadows behind chairs.

### light cookie (gobo, projected texture)
**Meaning:** A texture projected through a light to shape its pattern, such as window-frame light or dappled foliage shadows.
**Usage:** "The cookie through the porch light fakes the window pattern on the wall."
**Related:** spotlight, projected texture, fake shadows, light function
**Plain:** An image placed in front of a light to shape the pattern it casts, such as window-frame shapes or leafy dappled shade.
**Simple:** A lamp shines through a cut-out of a window, painting a cross-shaped pattern of light on the wall.

### light units (lux, candela, lumens, nits)
**Meaning:** Physical units for light: lumens for total flux, candela for intensity per steradian, lux for illuminance, and nits for luminance.
**Usage:** "Swap the presets to physical units; 800 candela reads right for a street lamp."
**Related:** physically correct lighting, inverse-square falloff, HDR exposure, intensity scale
**Plain:** Real-world measures of light: lumens for total light given off, candela for brightness in one direction, lux for light landing on a surface, and nits for how bright a surface looks.
**Simple:** A lamp's box lists the total light it gives off, while a phone's spec sheet lists how bright its screen looks to your eyes.

### inverse-square falloff
**Meaning:** Physical light attenuation where intensity drops with the square of distance, so doubling distance quarters the brightness.
**Usage:** "Inverse-square falloff means our torch dies fast; bump intensity instead of removing falloff."
**Related:** point light attenuation, light units, physically correct lighting, light range
**Plain:** Light gets dimmer with the square of distance, so doubling the distance leaves only a quarter of the brightness.
**Simple:** Hold a flashlight close to a wall and the spot is bright; step back twice as far, and the spot is much dimmer.

### physically correct lighting (physical light units mode)
**Meaning:** A lighting mode where intensities use real-world units and falloff, making exposure predictable across scenes and hardware.
**Usage:** "Switching to physically correct lighting broke every old preset; re-authored the lamp intensities."
**Related:** light units, inverse-square falloff, exposure, legacy lighting
**Plain:** A lighting mode where brightness uses real-world units and real fading with distance. This keeps exposure predictable across different scenes and devices.
**Simple:** A street lamp is set to the brightness of a real street lamp, and it looks right in the city level and the village level alike.

### emissive (emissive material)
**Meaning:** A surface or material that emits light into the scene without being a dynamic light source, often feeding bloom and IBL.
**Usage:** "The emissive strip doesn't light the room, but bloom makes it read as a real light source."
**Related:** bloom, IBL, indirect lighting, fake light
**Plain:** A surface that glows by itself without acting as a full light. It often feeds glow effects and reflections rather than lighting the room directly.
**Simple:** A neon sign glows brightly and seems to blur outward, but the wall beside it doesn't actually get brighter.

### image-based lighting (IBL, image based lighting)
**Meaning:** Lighting from an environment image or probe capture that supplies ambient diffuse and specular reflections to materials.
**Usage:** "IBL from the sky capture fixed the flat metal; the car finally picks up the horizon."
**Related:** reflection probe, irradiance probe, environment map, skylight
**Plain:** Lighting taken from a picture of the surroundings, such as a sky photo. That picture supplies the soft surrounding light and the reflections on materials.
**Simple:** A shiny car in a game reflects the sky and hills around it, because its lighting comes from a photo of that scene.

### reflection probe
**Meaning:** A capture point that records the surrounding scene into a cubemap or irradiance volume for specular and ambient lighting nearby.
**Usage:** "Add a reflection probe in the tunnel; the old one still shows daylight."
**Related:** light probe, cubemap, probe blending, irradiance volume
**Plain:** A spot that captures the surrounding scene in every direction. Nearby shiny and dimly lit surfaces use this capture for their reflections and soft light.
**Simple:** A chrome ball in a tunnel shows daylight in its reflection until a fresh capture inside the tunnel shows dark walls instead.

### irradiance probe
**Meaning:** A probe storing diffuse ambient light (often as spherical harmonics) sampled by surfaces instead of a full environment reflection.
**Usage:** "Irradiance probes in the cave carry the bounce; no direct lights down there."
**Related:** reflection probe, spherical harmonics, lightmap, ambient light
**Plain:** A point that stores only the soft surrounding light at its location, often in a compact math form. Surfaces read it instead of a full reflection image.
**Simple:** Markers in a dark cave remember the faint reddish glow bouncing off the walls, and a passing explorer picks up that tint.

### skylight (ambient skylight)
**Meaning:** Ambient lighting derived from the sky or environment, filling shadows with sky color and energy.
**Usage:** "The skylight is too blue at noon; tie its color to the sun elevation."
**Related:** IBL, environment light, hemisphere light, ambient occlusion
**Plain:** Soft surrounding light that comes from the sky or environment. It fills shadows with the sky's color and brightness.
**Simple:** On a sunny day, the shade under a tree isn't black; it has a soft bluish tint from the open sky above.

---
### hemisphere light
**Meaning:** A simple ambient light blending a sky color from above with a ground color from below, based on surface normal direction.
**Usage:** "The hemisphere light gives cheap sky bounce; tweak ground color for the desert sand."
**Related:** skylight, ambient light, IBL, normal-based lighting
**Plain:** A simple surrounding light that mixes a sky color from above with a ground color from below, depending on which way each surface faces.
**Simple:** A character in a desert gets blue light on top of their hat and warm sandy light under their chin.

### ambient light (flat ambient)
**Meaning:** A constant light added to all surfaces regardless of direction, used sparingly to lift pure-black areas.
**Usage:** "Flat ambient at 0.05 stops pitch black corners without killing the mood."
**Related:** hemisphere light, skylight, AO, exposure
**Plain:** A fixed amount of light added evenly to every surface, no matter which way it faces. It's used lightly to keep areas from being pure black.
**Simple:** In a dark dungeon, every corner gets the same faint glow, so you can still make out the walls.

### probe blending (light probe stitching)
**Meaning:** Blending between nearby light or reflection probes so lighting transitions smoothly as objects move through the volume.
**Usage:** "Probe blending pops at the doorway; widen the blend distance between interior and exterior probes."
**Related:** reflection probe, irradiance probe, light probe leak, tetrahedral blending
**Plain:** Mixing the stored lighting from nearby capture points, so lighting changes smoothly as an object moves between them.
**Simple:** A character walks from a warm indoor room to a cold blue street, and their color shifts gradually instead of snapping at the door.

### light probe leak
**Meaning:** Light from a bright area bleeding through walls into probes on the dark side, because probes sample space the wall should block.
**Usage:** "Probe leak under the stairs; the probe is sampling the lit corridor through the wall."
**Related:** probe blending, light leak, irradiance probe, occluder-aware probes
**Plain:** Light from a bright area wrongly shows up behind a wall, because a capture point on the dark side samples space that the wall should block.
**Simple:** Under a dark staircase, a character suddenly glows as if lit, because the hidden spot picked up light from the bright hall next door.

### spherical harmonics (SH lighting)
**Meaning:** A compact mathematical basis for storing smooth directional lighting, used to compress probe ambient into a few coefficients per probe.
**Usage:** "SH probes store only nine coefficients; enough for diffuse bounce, useless for sharp reflections."
**Related:** irradiance probe, light probe compression, ambient lighting, IBL
**Plain:** A compact mathematical way to store smooth light coming from different directions in only a few numbers per point. Good for soft light, not sharp reflections.
**Simple:** A few numbers remember that light is warm from the left and cool from above, enough to tint a statue but not to reflect a face.

### octahedral probe encoding
**Meaning:** Encoding a direction or normal in two components by mapping it onto an octahedron, a compact alternative for probe storage.
**Usage:** "Octahedral encoding halves probe storage with no visible loss on diffuse."
**Related:** spherical harmonics, probe compression, normal encoding, cubemap
**Plain:** A way to store a direction using just two numbers by mapping it onto an eight-sided shape. This saves space when storing lighting captures.
**Simple:** Instead of three numbers for where an arrow points, unfold an eight-sided gem flat and mark one spot; two measurements find that spot.

### screen-space ambient occlusion (SSAO, screen space AO)
**Meaning:** Ambient occlusion computed per-pixel from the depth buffer, darkening crevices and contact areas in screen space.
**Usage:** "SSAO grounding improved the props, but it halos at the screen edges on thin geometry."
**Related:** GTAO, HBAO, bent normals, contact shadow
**Plain:** Darkening of creases and corners worked out from the image on screen, pixel by pixel, using how far away each pixel is.
**Simple:** Cracks between bricks and corners under a shelf get a soft darker shade, making the room look more solid.

### horizon-based ambient occlusion (HBAO)
**Meaning:** An SSAO variant that marches rays in screen space to find the horizon angle and estimates occlusion more accurately than depth-only sampling.
**Usage:** "HBAO fixed the mushy corners SSAO left around the crates."
**Related:** SSAO, GTAO, ambient occlusion, horizon search
**Plain:** A version of screen-based corner darkening that searches outward on screen to find how much each point is hemmed in, giving more accurate results than simpler versions.
**Simple:** Corners around stacked crates used to look muddy; now the darkness sits tightly in each corner and fades out cleanly.

### ground-truth ambient occlusion (GTAO)
**Meaning:** A screen-space AO approximation using horizon angles from depth and normals, designed to match offline ground-truth occlusion closely.
**Usage:** "GTAO matches the baked AO well enough that we dropped the bake for dynamic objects."
**Related:** HBAO, SSAO, baked AO, bent normals
**Plain:** A screen-based way to darken creases and corners that uses distance and surface direction, aiming to match slow, carefully calculated results closely.
**Simple:** Shadows tucked into a statue's folds look almost exactly like a slow, carefully prepared version, but they're worked out live as it moves.

### bent normal
**Meaning:** A modified surface normal pointing away from occluders, used by AO methods to bend ambient lighting realistically.
**Usage:** "Bent normals from the AO bake stop the wall looking uniformly dark in corners."
**Related:** GTAO, HBAO, AO bake, hemisphere lighting
**Plain:** A surface direction adjusted to point toward the most open side, away from blocking objects. It helps surrounding light bend realistically into corners.
**Simple:** In a corner, the wall takes soft light from the open room side instead of looking evenly dark everywhere.

### baked ambient occlusion (precomputed AO)
**Meaning:** Ambient occlusion precomputed into lightmaps or vertex data at build time, giving stable contact darkening at no runtime cost.
**Usage:** "Baked AO in the lightmap grounds every static prop; dynamic actors still need SSAO."
**Related:** lightmap, vertex AO, GTAO, contact shadow
**Plain:** Corner and crease darkening worked out before the game runs and saved into lighting images or the shape's points. It looks steady and costs nothing while playing.
**Simple:** A crate's corners are pre-painted darker where it meets the floor, so it looks grounded the moment the level loads.

### lightmap texel density
**Meaning:** The number of lightmap texels per world area; inconsistent density causes uneven shadow sharpness and bleeding across a level.
**Usage:** "Lightmap texel density doubles on the roof; rescale UVs so the whole level matches."
**Related:** texel density, lightmap UV, lightmap bleeding, UV2
**Plain:** How many lighting-image pixels cover each patch of a level. If this varies, shadow sharpness and color bleeding look uneven from place to place.
**Simple:** The roof got twice as many light pixels as the walls, so its shadows look crisp while the walls' shadows look smudged.

### lightmap UV channel (UV2, second UV set)
**Meaning:** A dedicated, non-overlapping UV layout for lightmaps, separate from the texture UVs used for shading.
**Usage:** "The mesh has no UV2; the lightmap looks like noise until we generate a proper second set."
**Related:** lightmap texel density, lightmap packing, unwrapping, AO bake
**Plain:** A second, separate way of unfolding a 3D shape onto a flat image, used only for the lighting image. Its pieces must not overlap.
**Simple:** A box is unfolded twice: one flat layout holds its painted pattern, and a second layout with no overlapping pieces holds its pre-made shadows.

### lightmap bleeding (texel bleeding, dilation)
**Meaning:** Light or color leaking across lightmap atlas borders and UV seams because padded texels sample neighboring islands.
**Usage:** "Bleeding streaks along the wall edge; increase padding and dilation in the bake."
**Related:** lightmap padding, mip bleeding, atlas packing, light leak
**Plain:** Light or color leaks across the edges between pieces in a lighting image, because pixels near a border pick up colors from neighboring pieces.
**Simple:** A white wall shows a thin streak of red along its edge, borrowed from the red floor stored right next to it in the image.

### lightmap padding and dilation
**Meaning:** Extending lightmap island edges outward with sampled colors so mip levels and filtering do not pull in black or foreign texels.
**Usage:** "More dilation killed the black fringe at distance; mip bleeding was the culprit."
**Related:** lightmap bleeding, mip bleeding, atlas gutter
**Plain:** The edges of each piece in a lighting image are stretched outward with matching colors. This keeps blurring and smaller versions from pulling in black or unrelated colors.
**Simple:** Around each cut-out shape on a sheet, you paint a margin in the same color, so trimming slightly off doesn't show white paper.

### lightmap bake resolution (texel resolution per mesh)
**Meaning:** The chosen lightmap resolution for an object or area, controlling shadow detail versus bake time and memory.
**Usage:** "Hero props bake at 512, walls at 128; bake time dropped by half."
**Related:** lightmap texel density, bake time, memory budget
**Plain:** The level of detail chosen for an object's or area's lighting image. Higher detail gives sharper shadows but takes longer to prepare and uses more memory.
**Simple:** The hero's statue gets a detailed lighting image, while plain hallway walls get a rough one, so preparing the level finishes sooner.

### mixed lighting modes (baked / realtime / shadowmask)
**Meaning:** Per-light settings choosing baked-only, realtime-only, or mixed lighting where shadows update realtime but indirect stays baked.
**Usage:** "Put the moving spotlight in shadowmask mode; the bounce stays baked, the shadow updates."
**Related:** baked lighting, realtime GI, shadowmask, lightmap
**Plain:** Settings for each light choosing whether its lighting is prepared ahead, worked out live, or mixed: shadows update live while bounced light stays prepared ahead.
**Simple:** A swinging lamp's shadow moves as it swings, while the soft glow it bounces off the walls stays the same.

### light shaft (god rays, volumetrics shaft)
**Meaning:** Visible beams of light through openings, produced by volumetric scattering or screen-space radial blur from a bright source.
**Usage:** "God rays through the blinds sell the dusty interior; keep the volumetric shaft subtle."
**Related:** volumetrics, participating media, scattering, fog
**Plain:** Visible beams of light pouring through openings. They are made by simulating light scattering in the air, or by blurring outward from a bright spot on screen.
**Simple:** Sun beams stream through church windows, making bright stripes in the dusty air.

### volumetric fog (height fog volume)
**Meaning:** Fog with density varying by height and volume, so fog pools in valleys and interiors while ridges stay clear.
**Usage:** "Exponential height fog fills the valley; the hilltops stay readable."
**Related:** height fog, participating media, scattering, extinction
**Plain:** Fog whose thickness changes with height and place, so it gathers in valleys and indoors while higher ground stays clear.
**Simple:** At dawn, thick fog fills the valley below while the hilltop where you stand is clear.

### participating media
**Meaning:** A volume (fog, smoke, fire) that absorbs and scatters light throughout its extent, the basis of volumetric rendering.
**Usage:** "The smoke is a participating medium; density is modulated by the noise texture."
**Related:** volumetrics, scattering phase function, extinction, transmittance
**Plain:** A space filled with fog, smoke or fire that soaks up and scatters light throughout itself. Drawing such spaces is the basis of fog and smoke effects.
**Simple:** A flashlight beam crosses a smoky room, and you see the whole beam because the smoke catches the light.

### scattering phase function (Rayleigh / Mie)
**Meaning:** The angular distribution of scattered light: Rayleigh scatters blue at small particles (sky), Mie scatters forward strongly (haze, sunsets).
**Usage:** "Mie forward scattering gives the sunset glow; Rayleigh alone goes grey at dusk."
**Related:** anisotropic scattering, participating media, Henyey-Greenstein, sky rendering
**Plain:** Describes which directions light goes after hitting tiny particles. Very small particles (Rayleigh) scatter blue light, making the sky blue; larger ones (Mie) send light mostly forward, as in haze.
**Simple:** The midday sky looks blue, while looking toward the sun through haze shows a bright white glow around it.

### single vs multiple scattering
**Meaning:** Single scattering traces light bouncing once in a volume; multiple scattering accounts for light bouncing repeatedly, costing more but looking deeper.
**Usage:** "Multiple scattering in the fog removed the flat grey; clouds finally have internal shading."
**Related:** scattering phase function, volumetrics, transmittance, extinction
**Plain:** Single scattering follows light bouncing once inside fog or smoke. Multiple scattering follows repeated bounces, which costs more to compute but looks deeper and softer.
**Simple:** A cloud drawn with one bounce looks thin and flat; with many bounces it looks puffy and bright inside.

### practical light
**Meaning:** A light source that is visible in the scene as an object, such as a lamp, screen or torch, rather than a hidden fill light.
**Usage:** "Every light in the bar should be a practical; put a fixture wherever the light is coming from."
**Related:** motivated lighting, emissive, rect area light
**Plain:** A light that appears as a visible object in the scene, such as a lamp, screen or torch, rather than a hidden light added only to brighten things.
**Simple:** A desk lamp sits on the table in view, glowing, and it's also what lights the character's face.

### motivated lighting
**Meaning:** Lighting placed so each source has a believable origin in the world, such as a window, lamp or fire, even when its exact position or strength is cheated.
**Usage:** "That rim on the boss has no motivation; hang a lantern behind him so the light makes sense."
**Related:** practical light, three-point lighting, rim light
**Plain:** Lighting placed so each light seems to come from something believable in the world, like a window, lamp or fire, even if its exact spot or strength is adjusted.
**Simple:** A face is lit warmly from the left, and a fireplace sits on the left, so the light seems natural.

### three-point lighting (key, fill, rim)
**Meaning:** The classic setup of a strong key light, a softer fill light on the shadow side and a rim light from behind to separate the subject from the background.
**Usage:** "Cutscene faces look flat; start from three-point lighting and then motivate each light."
**Related:** fill light, rim light, motivated lighting
**Plain:** A classic setup of three lights: a strong main light, a softer light filling the shadow side, and a light from behind outlining the subject against the background.
**Simple:** A video interview: a bright lamp in front, a dim one softening the other cheek, and a glow behind the head.

### rim light (back light)
**Meaning:** A light placed behind the subject that outlines its silhouette with a bright edge, separating it from the background.
**Usage:** "Add a cool rim on the player in dark caves so the silhouette still reads."
**Related:** three-point lighting, Fresnel rim effect, silhouette readability
**Plain:** A light placed behind the subject that draws a bright outline along its edge, making it stand apart from the background.
**Simple:** A singer stands in front of a dark curtain, and a light behind them makes their hair glow along the edges.

### fill light (bounce card)
**Meaning:** A soft, low-intensity light that lifts the shadow side of a subject; in film it often comes from a white bounce card, in games from a shadowless local light.
**Usage:** "Use a shadowless fill on the dialogue camera instead of raising the ambient for the whole level."
**Related:** three-point lighting, rim light, ambient light
**Plain:** A soft, dim light that brightens the shadowed side of a subject. In films it often comes from a white board reflecting light; in games, from a light that casts no shadow.
**Simple:** A photographer holds a white board below a face, and the dark side of the chin gets gently brighter.

### time-of-day lighting (day-night cycle)
**Meaning:** Lighting driven by the in-game clock, moving the sun and moon and changing sky, fog, exposure and GI so the scene stays correct at every hour.
**Usage:** "At 6 pm the time-of-day curve drops the sun intensity too fast; the exposure can't keep up."
**Related:** physical sun and sky intensity, real-time GI, exposure adaptation, moonlight
**Plain:** Lighting that follows the in-game clock. The sun and moon move, and the sky, fog, brightness and bounced light change so each hour looks right.
**Simple:** As the game clock turns from noon to evening, shadows stretch, the sky turns orange, then the moon rises.

### cascade blending (cascade transition)
**Meaning:** Fading between two shadow cascades over a band near their border, sampling both and blending, so the resolution change is not a visible line.
**Usage:** "Widen the cascade blend band to 10%; the seam is visible on the road when you drive."
**Related:** cascaded shadow maps, cascade seam, shadow popping
**Plain:** Two neighboring shadow zones are mixed together over a band near their border, using both, so the switch in sharpness doesn't show as a line.
**Simple:** Shadows on a road get gradually softer over several steps, instead of switching from crisp to blurry at one sharp line.

### screen-space shadows
**Meaning:** Short shadow rays marched through the depth buffer toward the light to add small-scale shadows that the shadow map is too coarse to capture.
**Usage:** "Turn on screen-space shadows for the main light; the fingers don't shadow the cheek at all."
**Related:** contact shadow, shadow map, hierarchical-Z (HZB)
**Plain:** Short checks from each pixel toward the light, using the on-screen distance information, add small shadows that the main shadow image is too coarse to catch.
**Simple:** Tiny shadows appear under a character's buttons and in the creases of their sleeves.

### distance field shadows (mesh distance fields)
**Meaning:** Shadows traced by sphere-marching signed distance fields of the meshes, giving soft, wide shadows at long range far more cheaply than shadow maps.
**Usage:** "Past the last cascade we switch to distance field shadows, so mountains still shadow the valley."
**Related:** signed distance fields in shaders, cascaded shadow maps, distance field AO
**Plain:** Shadows found by stepping toward the light using stored distances to the nearest surface of each object. This gives soft, wide shadows far away much more cheaply than shadow images.
**Simple:** Distant mountains cast soft shadows across the whole valley, without the game drawing a huge shadow picture.

### distance field AO (DFAO)
**Meaning:** Ambient occlusion computed by cone-tracing mesh distance fields, covering much larger distances than screen-space AO and not depending on what is on screen.
**Usage:** "DFAO darkens under the bridge even when the bridge deck is off-screen; SSAO never could."
**Related:** distance field shadows, skylight occlusion, screen-space ambient occlusion
**Plain:** Corner and crease darkening worked out using stored distances to nearby surfaces. It reaches much further than screen-based methods and works even for things not on screen.
**Simple:** A tall building just off-screen still darkens the alley beside it as you walk past.

### cloud shadows
**Meaning:** Moving shadows cast by clouds onto the landscape, usually from a projected cloud density texture or by tracing the volumetric clouds toward the sun.
**Usage:** "Cloud shadows make the open plains feel alive; scroll them with the wind so they match the sky."
**Related:** volumetric clouds, light cookie, wind system, directional light
**Plain:** Moving shadows that clouds cast on the land. They usually come from a cloud pattern image projected down, or by tracing toward the sun through the clouds.
**Simple:** Dark patches drift slowly across green hills as clouds pass in front of the sun.

### micro-shadowing
**Meaning:** Shadowing from surface detail too small for geometry, approximated by using the AO map or normal map to darken the direct light in crevices.
**Usage:** "The brick normal map looks pasted on under the sun; apply micro-shadowing from the AO channel."
**Related:** ambient occlusion, specular occlusion, normal mapping
**Plain:** Shadows from surface detail too small to be modeled as shape. The direct light is darkened in tiny cracks using existing detail images.
**Simple:** Sunlight on an old brick wall leaves the thin gaps between bricks darker than the faces of the bricks.

### specular highlight
**Meaning:** The bright spot where a light reflects toward the viewer; its size and sharpness come from the surface roughness, its colour from the specular or metal colour.
**Usage:** "The highlight on the helmet is too small for that roughness; check the roughness map isn't inverted."
**Related:** GGX distribution, roughness map, specular aliasing, anisotropic highlight
**Plain:** The bright spot where light reflects toward the viewer. Smoother surfaces give a smaller, sharper spot; its color comes from the surface's shine or metal color.
**Simple:** A shiny red apple has a small, sharp white dot of light; a dull clay pot has a broad, faint glow.

### exponential height fog
**Meaning:** Analytic fog whose density falls off exponentially with height, evaluated per pixel from the camera ray without volumetric sampling; cheap and smooth for valleys and horizons.
**Usage:** "Keep exponential height fog for the distance and only use volumetric fog near the camera."
**Related:** volumetric fog, aerial perspective, atmospheric haze
**Plain:** Cheap fog that gets thinner smoothly the higher you go, calculated directly for each pixel along the view instead of sampling through the air step by step.
**Simple:** From a mountain, you see thick fog low in the valley that thins smoothly upward, leaving the sky clear.

### light layers (light linking, lighting channels)
**Meaning:** An engine feature that restricts which objects a light affects by matching layer or channel bitmasks between lights and meshes. It lets artists add character-only rim lights or keep interior lights from touching exterior geometry.
**Usage:** "Put the cinematic rim light on lighting channel 2 so it only hits the hero, not the walls behind him."
**Related:** rim light (back light), collision layer / mask, three-point lighting (key, fill, rim)
**Plain:** A setting that decides which objects a light is allowed to shine on. Other objects in the scene simply ignore that light.
**Simple:** A stage spotlight that lights only the lead actor, while the scenery next to them stays dark.

### light baking (lightmap baking, GPU lightmapper)
**Meaning:** Precomputing lighting, shadows and bounce light offline and storing the result in lightmaps or probes. Bake time drives artist iteration speed, so modern engines offer GPU lightmappers that bake much faster than CPU path tracers.
**Usage:** "The CPU bake took four hours; switching to the GPU lightmapper got it under ten minutes."
**Related:** baked lighting / lightmaps, light probes, global illumination (GI), lightmap bake resolution (texel resolution per mesh)
**Plain:** Working out how light falls in a level ahead of time and saving the result. The game then shows that stored lighting instead of calculating it while you play.
**Simple:** Like painting shadows onto a model house once, instead of moving real lamps around every time someone looks at it.

### light function (light function material)
**Meaning:** An Unreal Engine material applied to a light that modulates its intensity per pixel, for example to make it flicker, project moving caustics or cast cloud patterns. It is evaluated at runtime and adds shading cost.
**Usage:** "Drive the torch flicker with a light function instead of animating the intensity in Blueprint."
**Related:** light cookie (gobo, projected texture), cloud shadows, material
**Plain:** A small effect attached to a light that changes its brightness across the scene or over time, such as flickering or rippling patterns.
**Simple:** A campfire light that pulses unevenly, or sunlight on a pool floor that ripples like water.

### lightmap denoiser (OIDN, OptiX denoiser)
**Meaning:** A filter that removes path-tracing noise from baked lightmaps so bakes can use far fewer samples. Common choices are Intel Open Image Denoise (OIDN) and NVIDIA's OptiX denoiser, both built into engine lightmappers.
**Usage:** "Turn on the OIDN denoiser and drop samples to 256; the bake looks the same in a quarter of the time."
**Related:** light baking (lightmap baking, GPU lightmapper), real-time denoiser (NRD-style denoising), path tracing (PT)
**Plain:** A cleanup step for precomputed lighting. It smooths away the grainy speckles left by a quick lighting calculation, so the result looks clean without waiting longer.
**Simple:** Like a photo app smoothing the grain out of a picture taken in a dim room.

### ambient cube (ambient light cube)
**Meaning:** A compact ambient lighting representation storing six colors, one per axis direction, and blending them by the surface normal. Popularized by Valve's Source engine, it is a cheap alternative to spherical harmonics for probe lighting.
**Usage:** "For the low-end path we sample an ambient cube per probe instead of full L2 spherical harmonics."
**Related:** spherical harmonics (SH lighting), light probes, ambient light (flat ambient)
**Plain:** A cheap way to store the soft background light around an object as just six colors, one for each direction: up, down, left, right, front and back.
**Simple:** Imagine standing in a room and noting six colors: the ceiling glow, the floor bounce and four walls.

### light complexity (overlapping light cost)
**Meaning:** The rendering cost of many dynamic lights affecting the same pixels, since each overlapping light adds shading work. Engines provide a light complexity view mode that heat-maps this overlap so artists can trim radii or lights.
**Usage:** "Light complexity is solid red in the market square; shrink those lamp radii or bake half of them."
**Related:** point light attenuation, overdraw reduction (overdraw optimization, fill-rate optimization), frame budget
**Plain:** How much extra work the computer does when many lights shine on the same spot. More overlapping lights means each pixel takes longer to draw.
**Simple:** Five people shining torches on the same desk: every torch uses up batteries, but the desk barely gets any brighter.

### color temperature (Kelvin, warm and cool light)
**Meaning:** A description of how warm or cool a light looks, measured in kelvin: candles are around 1,900 K, daylight around 5,500 to 6,500 K. Contrary to everyday language, lower values are warmer orange and higher values are bluer.
**Usage:** "Set the lamps to 2,700 kelvin and the moon to something cool, and the room finally reads as night."
**Related:** light units, warm and cool contrast, white balance, practical light
**Plain:** A number that says whether light looks orange like a candle or blue like an overcast sky.
**Simple:** A glowing coal is orange, and a hotter welding spark is bluish white: the hotter the glow, the bluer it looks.

### warm and cool contrast (complementary light)
**Meaning:** Lighting a scene with a warm and a cool colour against each other, such as orange lamps in blue dusk. It separates subject from background and guides attention, but loses its power if both cover equal areas.
**Usage:** "Make the exit the only warm light in a cool corridor and nobody will get lost."
**Related:** color temperature, composition, color script, signposting
**Plain:** Mixing orange and blue light so that one stands out clearly against the other.
**Simple:** Like a lit window in a snowy street: your eye goes there before you decide to look.

### high-key and low-key lighting
**Meaning:** Two overall lighting styles: high-key is bright with soft shadows and little contrast, low-key is mostly dark with strong contrast and a few lit areas. The choice sets the mood, but low-key scenes still need readable gameplay.
**Usage:** "Low-key is right for the crypt, as long as the enemies keep a rim light."
**Related:** three-point lighting, value hierarchy, rim light, exposure adaptation
**Plain:** One style is bright and cheerful with few shadows, the other dark and dramatic with only small lit areas.
**Simple:** A toothpaste advert compared with a detective film.

### negative fill (light subtraction)
**Meaning:** Removing or blocking bounce and ambient light on one side of a subject so that shadows deepen and form becomes clearer. In engines it is done with dark cards, lower ambient light or volumes that exclude the skylight.
**Usage:** "The face is flat; instead of another lamp, try negative fill on the left."
**Related:** fill light, three-point lighting, ambient light, light linking
**Plain:** Making one side darker on purpose instead of adding more light.
**Simple:** Like drawing the curtain on one side of the room so that a face looks less flat.

### catchlight (eye light)
**Meaning:** The small reflection of a light source in a character's eye. Without it, eyes look dull or dead, so cutscenes often add a dedicated light that affects only the eyes.
**Usage:** "She looks lifeless in the close-up; give her a catchlight."
**Related:** eye shading, light linking, three-point lighting, uncanny valley
**Plain:** The tiny bright spot in an eye that makes a character look alive.
**Simple:** Look at a photo with the glint painted out of the eyes: the smile stays, but nobody seems home.

### light rig (character light rig)
**Meaning:** A saved set of lights placed around a character or camera, often moving with it, for menus, cutscenes and portraits. It gives consistent results across scenes but must be blended with the level's own light.
**Usage:** "Attach the hero light rig in dialogue scenes and fade it out when control returns."
**Related:** three-point lighting, light layers, cine camera, look development
**Plain:** A ready-made group of lights that travels with a character so that they always look good.
**Simple:** Like a photographer's assistants who follow the star around with lamps and reflectors.

### light source (light types)
**Meaning:** An object that adds light to a scene. Engines typically offer directional lights for sun or moon, point lights for bulbs, spot lights for cones and area lights for glowing surfaces, each with different costs and shadow behavior.
**Usage:** "Use one directional light for the sun and keep the point lights few."
**Related:** directional light, point light, spot light, area light
**Plain:** Anything in the game that gives off light. There are different kinds for the sun, lamps and flashlights.
**Simple:** A sunny sky, a ceiling bulb, a flashlight and a bright window each light a room in their own way.

### point light
**Meaning:** A light that shines equally in all directions from a single position, fading with distance up to a set range. It is used for bulbs, torches and explosions, and its shadows are relatively expensive.
**Usage:** "Shorten the point light's range, it's lighting the next room through the wall."
**Related:** spot light, light attenuation, point light shadows (cubemap shadows), light source (light types)
**Plain:** A light that glows outward in every direction from one spot, like a light bulb.
**Simple:** A bare bulb hanging in the middle of a room: bright nearby, weaker in the far corners.

### diffuse and specular light
**Meaning:** Diffuse light is scattered evenly by a surface and looks about the same from any viewpoint. Specular light reflects mainly in one direction, making highlights that move with the camera and grow sharper on smoother surfaces.
**Usage:** "The metal looks like plastic because the specular is barely there."
**Related:** roughness, PBR, BRDF, specular highlight
**Plain:** Surfaces either spread light softly in all directions or bounce it into a bright shiny spot.
**Simple:** Chalk looks matte from everywhere. A polished apple has a glint that slides as you move your head.

### direct and indirect light
**Meaning:** Direct light travels from a lamp or the sky straight to a surface. Indirect light has bounced off other surfaces first, filling shadows and carrying their color, and it is much more expensive to compute.
**Usage:** "The shadows are pitch black because we have direct light only."
**Related:** global illumination, light baking, ambient occlusion, light probe
**Plain:** Some light comes straight from the lamp, and some arrives after bouncing off walls and floors.
**Simple:** Under a table no lamp shines on you directly, yet you can still see thanks to light bouncing off the floor.

### soft shadows
**Meaning:** Shadows whose edges fade gradually, because a light with some size is only partly hidden there. Games imitate this by filtering shadow maps, varying blur with distance or tracing several rays toward the light.
**Usage:** "Soften the shadows a bit, they look cut out with scissors on a cloudy day."
**Related:** hard shadows, shadow mapping, percentage closer filtering (PCF), area light
**Plain:** Shadows with blurry edges, like the ones you see under a big lamp or a cloudy sky.
**Simple:** Your hand's shadow under a long ceiling tube has fuzzy borders, more so the higher you hold it.

### hard shadows
**Meaning:** Shadows with a crisp border between lit and unlit, as produced by a very small or very distant light. They are cheap and suit stylized or retro looks, though low shadow resolution makes the edges jagged.
**Usage:** "For the low-poly style we're keeping hard shadows."
**Related:** soft shadows, shadow mapping, stencil shadows, shadow resolution
**Plain:** Shadows with sharp, clear outlines and no blurry edge.
**Simple:** A single small flashlight in a dark room throws a shadow of your hand with edges like a paper cutout.

### shadow distance
**Meaning:** The range from the camera within which real-time shadows are rendered. A shorter distance gives sharper nearby shadows and costs less, while beyond it objects lose shadows unless baked or fading methods cover them.
**Usage:** "Shadows pop in ten meters ahead, increase the shadow distance or fade them out."
**Related:** cascaded shadow maps, shadow resolution, level of detail, draw distance
**Plain:** How far away from your viewpoint the game still bothers to draw shadows.
**Simple:** Like a flashlight's reach: you see detail up close, and beyond a certain point the game doesn't draw that detail at all.

### casting and receiving shadows (cast shadows setting)
**Meaning:** Per-object options deciding whether a mesh throws shadows and whether shadows appear on it. Turning casting off for tiny or far objects saves draw work, and some surfaces such as skies or effects should receive none.
**Usage:** "Disable cast shadows on the grass tufts, nobody will notice and we gain frames."
**Related:** shadow mapping, draw call, contact shadows, static and dynamic objects (light baking flags)
**Plain:** For each object you can choose whether it makes a shadow and whether other shadows can fall on it.
**Simple:** A pencil can throw a shadow on the desk, and the desk can catch it. The two are separate switches.

### point light shadows (cubemap shadows)
**Meaning:** Shadows from an omnidirectional light are often stored in a cube shadow map, which means rendering the nearby scene six times, once per face. That is why many games limit how many point lights cast shadows.
**Usage:** "Every torch casting shadows is six extra passes, turn it off on most of them."
**Related:** cubemap (environment cubemap), shadow mapping, point light, draw call
**Plain:** A lamp that shines every way needs the game to check for shadows in six directions, which is costly.
**Simple:** To photograph a whole room from its center you take six pictures: four walls, floor and ceiling.

### static and dynamic objects (light baking flags)
**Meaning:** Marking an object as static tells the engine it won't move, so it can take part in precomputed lighting and receive a lightmap. Dynamic objects are lit at runtime or from light probes.
**Usage:** "The door is marked static, so its shadow stays on the floor after it opens."
**Related:** light baking, lightmap, light probe, casting and receiving shadows (cast shadows setting)
**Plain:** You tell the game which things never move, so it can work out their lighting once in advance.
**Simple:** A mural's painted shadow works for a statue bolted down, but looks wrong if the statue walks away.

### black splotches in baked light (lightmap artifacts)
**Meaning:** Dark spots or patches after baking, commonly caused by overlapping lightmap UVs, geometry that intersects or faces the wrong way, too little padding or too few samples. Checking the UV view and bake settings usually finds the cause.
**Usage:** "Black splotches on that arch, I bet its lightmap UVs overlap."
**Related:** lightmap, UV unwrapping, light baking, lightmap seams (visible joins)
**Plain:** Odd dark stains on surfaces after the game's lighting has been calculated in advance.
**Simple:** Wallpaper cut with overlapping pieces: where two claim the same spot, the pattern comes out wrong.

### lightmap seams (visible joins)
**Meaning:** Visible lines or brightness jumps where separate lightmap UV islands or modular pieces meet, because each side was baked and filtered separately. More padding, higher resolution, seam stitching or better UV layout reduce them.
**Usage:** "You can see a lightmap seam between every wall module."
**Related:** lightmap, UV unwrapping, modular level kit, black splotches in baked light (lightmap artifacts)
**Plain:** A thin line shows where two pieces of a surface meet because their stored lighting doesn't quite match.
**Simple:** Two wall panels painted on different days: same color on the can, but you can still see where they join.

### overexposed scene (blown highlights)
**Meaning:** Areas of the image clipped to plain white, losing all detail, because lights, sky or exposure are too strong for the display range. Fixes include lowering intensity, adjusting exposure and using tone mapping.
**Usage:** "The snow is totally blown out, pull the exposure down."
**Related:** tone mapping, auto exposure, HDR rendering, scene too dark (crushed blacks)
**Plain:** Parts of the picture are so bright that they turn into flat white blobs.
**Simple:** A photo taken straight into a sunny window: the view outside becomes a white rectangle.

### scene too dark (crushed blacks)
**Meaning:** Dark areas that collapse into solid black so shape and detail vanish, due to weak fill light, exposure, color grading or the player's screen. Developers check with histograms on several displays and offer a brightness setting.
**Usage:** "On my laptop the cave is just black, we're crushing the shadows in the grade."
**Related:** overexposed scene (blown highlights), color grading, gamma correction, night lighting readability
**Plain:** The picture is so dark that you can't make out what is there.
**Simple:** A black cat on a black sofa at night: you know something is there, but you can't see its shape.

### fake light (light sprite, glow card)
**Meaning:** A textured plane, sprite or additive mesh that looks like a light beam, halo or pool of light without lighting anything. It is very cheap and used for distant lamps, window glows and shafts of light.
**Usage:** "Don't add real lights down the street, glow cards will do."
**Related:** additive blending, billboard, bloom, decal
**Plain:** A picture of glowing light placed in the scene, which looks like a lamp effect without being a real light.
**Simple:** A stage set paints a warm yellow window on the backdrop instead of building a lit room behind it.

### flickering light (light animation)
**Meaning:** Changing a light's brightness, color or position over time with curves or noise to suggest fire, candles or a faulty tube. Harsh rapid flashing can trigger seizures, so keep it gentle and offer a way to reduce it.
**Usage:** "Drive the torch flicker with smooth noise, random values every frame look like a strobe."
**Related:** Perlin noise, point light, animation curve, photosensitivity
**Plain:** Making a light waver like a candle or a broken lamp.
**Simple:** A candle flame dances and the shadows on the wall breathe with it, without jumping wildly.

### night lighting readability
**Meaning:** Making night scenes look dark while players can still see paths, enemies and items. Common tools are a bluish moon fill, rim light on characters, warm points of interest and a lifted black level.
**Usage:** "Add a rim light to the enemies, they vanish into the trees at night."
**Related:** scene too dark (crushed blacks), rim lighting, color grading, lighting as guidance (light leads the player)
**Plain:** Night in a game should feel dark but still let you see what matters.
**Simple:** Movie night scenes are lit bluish and fairly bright, so you believe it's night yet see every face.

### maximum lights per object (additional light limit)
**Meaning:** A cap in many forward renderers on how many lights can affect one object or screen area. Lights beyond it are ignored or simplified, so they seem to pop off. Smaller ranges, split meshes or other rendering paths help.
**Usage:** "The floor is one giant mesh, so it hits the light limit and half the lamps drop out."
**Related:** forward rendering, deferred rendering, clustered shading, point light
**Plain:** Some games can only handle a few lights on one object, so extra lamps just stop having an effect on it.
**Simple:** A power strip with four sockets: the fifth lamp stays dark until something else is unplugged.

### indoor lighting (interior light setup)
**Meaning:** Lighting enclosed rooms, where daylight enters through openings and most brightness comes from bounced light. It relies on global illumination or baking, local reflection probes, controlled exposure and care against light leaking through walls.
**Usage:** "The indoor setup needs a reflection probe per room or the floor mirrors the sky."
**Related:** direct and indirect light, light leaking, reflection probe, light baking
**Plain:** Making rooms look naturally lit by windows and lamps, including light bouncing around.
**Simple:** Open one curtain in a white room and the whole room brightens, not just the patch the sun hits.

### golden hour and blue hour
**Meaning:** Two lighting moods taken from photography. Golden hour has a low warm sun with long shadows, and blue hour has cool soft light with the sun just below the horizon. Games use them to set mood and guide color choices.
**Usage:** "Shift the village to golden hour, noon makes everything look flat."
**Related:** directional light, day night cycle, color grading, skybox
**Plain:** The warm glow just before sunset and the soft blue light just after it, used to give scenes a feeling.
**Simple:** The same street feels cozy in orange evening sun and quiet or lonely in blue dusk.

### Cornell box
**Meaning:** A standard test scene: a small room with a white floor, ceiling and back wall, one red and one green side wall, a ceiling light and a few objects. It makes errors in bounced light, shadows and color bleeding easy to spot.
**Usage:** "Before testing our GI on the whole level, check it in a Cornell box."
**Related:** global illumination, path tracing, color bleeding, rendering equation
**Plain:** A simple test room that graphics programmers use to check whether light behaves correctly.
**Simple:** In a room with one red wall, a white box beside it should pick up a faint pink tint.
