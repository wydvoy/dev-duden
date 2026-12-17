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
