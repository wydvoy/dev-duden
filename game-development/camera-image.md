### ACES (Academy Color Encoding System)
**Meaning:** A film industry system for colour encoding and output transforms. In games the name often means a filmic tone curve fitted to it.
**Usage:** "The ACES curve shifts our saturated blues toward purple, so check the neon signs."
**Related:** tone mapping, AgX, colour grading

### AgX
**Meaning:** A display transform that moves bright saturated colours smoothly toward white and avoids the hue shifts of simpler filmic curves.
**Usage:** "With AgX the fire goes to a pale yellow instead of clipping to flat orange."
**Related:** ACES, tone mapping, HDR

### exposure adaptation (auto exposure, eye adaptation)
**Meaning:** Adjusting exposure over time to scene brightness, usually from a histogram, with limits and separate speeds for bright and dark.
**Usage:** "Exposure adaptation pumps when a lamp enters the frame, so clamp it to two stops."
**Related:** tone mapping, physical camera, light units

### physical camera (aperture, shutter, ISO)
**Meaning:** A virtual camera controlled with real lens settings, where one setting affects exposure, depth of field or motion blur as on a real camera.
**Usage:** "With the physical camera at f/1.8 the background blurs and the exposure rises, so raise the shutter speed."
**Related:** exposure adaptation, depth of field, motion blur

### bokeh
**Meaning:** The look of out-of-focus areas, especially the shape and edge of bright spots formed by the aperture.
**Usage:** "The bokeh is hexagonal because the lens profile has six blades."
**Related:** depth of field, physical camera, lens distortion

### halation
**Meaning:** A soft, often reddish glow around bright edges caused by light scattering back inside film stock.
**Usage:** "Keep halation below bloom, it should only show on hard backlight."
**Related:** post-process bloom, film grain, colour grading

### image stability
**Meaning:** How free a moving image is from shimmer, crawl, flicker and ghosting. Still screenshots cannot show it.
**Usage:** "The screenshot is sharp but image stability is poor, so judge it in a slow pan."
**Related:** temporal aliasing, shimmering, ghosting

### reference matching (photo target)
**Meaning:** Recreating a chosen photograph in the engine under the same camera and light to find what the renderer or assets get wrong.
**Usage:** "Reference matching showed our asphalt was twice as bright as the photo."
**Related:** look development, A/B capture, PBR

### look development (look-dev)
**Meaning:** Finalising how materials and assets look under neutral, repeatable lighting before they go into real scenes.
**Usage:** "The jacket passed look development under three HDRIs, so the problem is the level lighting."
**Related:** reference matching, image-based lighting, material layering

### HDR rendering (scene-referred rendering)
**Meaning:** Rendering lighting into floating-point buffers in real physical ranges, far above display white, and only compressing to the display at the end with tone mapping.
**Usage:** "Keep the lighting buffer in HDR; clamping to 1.0 before bloom is why the sun looks dull."
**Related:** tone mapping, linear colour space, post-process bloom, exposure adaptation

### filmic tone curve
**Meaning:** A tone mapping curve with a soft toe for shadows and a long shoulder that rolls highlights off to white, imitating film instead of clipping.
**Usage:** "The filmic shoulder keeps the sky from clipping, but raise the toe so night scenes aren't crushed."
**Related:** ACES, AgX, post-process tonemapper, colour grading LUT

### EV100 (exposure value at ISO 100)
**Meaning:** A single number for exposure, combining aperture, shutter and ISO and normalised to ISO 100; each step of 1 doubles or halves the light, which keeps exposure tuning tied to real light values.
**Usage:** "Lock exposure at EV100 14 for the noon test; then the sun at 100,000 lux should read correctly."
**Related:** physical camera, exposure adaptation, light units

### local exposure (local tone mapping)
**Meaning:** Exposure that varies across the image, usually from a blurred luminance pyramid, so bright windows and dark interiors are both readable in the same frame.
**Usage:** "With local exposure on you can see into the room and out the window without the outside blowing out."
**Related:** exposure adaptation, filmic tone curve, HDR rendering

### per-object motion blur
**Meaning:** Motion blur driven by per-pixel velocity from each object's own movement, so a spinning wheel or swinging sword blurs even when the camera is still.
**Usage:** "Camera-only blur misses the sword swing; write object velocities so it blurs on its own."
**Related:** post-process motion blur, velocity buffer, post-process motion vector pass

### lens distortion (post-process)
**Meaning:** Bending the rendered image to imitate a real lens, usually barrel distortion toward the edges, sometimes used to match live footage or to sell a wide lens.
**Usage:** "Add a touch of barrel distortion on the bodycam view, then crop so the edges don't show black."
**Related:** post-process chromatic aberration, post-process vignette, cine camera

### cine camera (filmback, focal length, sensor size)
**Meaning:** A camera set up like a real film camera, with focal length in millimetres and a sensor or filmback size, so field of view and depth of field behave as they would on set.
**Usage:** "Use a 35 mm lens on a Super 35 filmback for the cutscene; the depth of field will match the reference."
**Related:** physical camera, post-process depth of field, bokeh
