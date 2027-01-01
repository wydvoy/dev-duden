# Game Cameras

Terms for camera rigs, framing and camera behavior in games.

### orbit camera (arcball camera, orbital camera)
**Meaning:** A camera that rotates around a fixed target point at a set distance, driven by yaw and pitch input, often with zoom changing the radius. Used in editors, model viewers, strategy games and some third-person views.
**Usage:** "Clamp the orbit camera's pitch to 80 degrees so it never flips over the top of the model."
**Related:** third-person camera, polar coordinates, gimbal lock, Field of View (FOV)
**Plain:** A camera that circles around one point, always looking at it, while the player drags to spin it and scrolls to move closer or further.
**Simple:** Walking around a statue in a museum while always keeping your eyes on it.

### over-the-shoulder camera (OTS camera, shoulder cam)
**Meaning:** A third-person camera placed behind and offset to one side of the character, giving a clear view ahead for aiming while keeping the character on screen. Games often let players swap the shoulder.
**Usage:** "Swap the over-the-shoulder camera to the left when the player hugs a wall on the right side."
**Related:** third-person camera (spring arm, camera boom), crosshair (reticle), aim assist, FPS and TPS
**Plain:** A camera that sits just behind the character's shoulder, so you see what they see ahead while still seeing part of them.
**Simple:** Peeking past a friend's shoulder to read the map they are holding.

### fixed camera angles (static camera, authored cameras)
**Meaning:** Designer-placed camera positions that stay still or only pan, with the view switching as the player enters trigger zones. They allow cinematic framing and hidden threats, at the cost of control consistency when directions flip between cuts.
**Usage:** "Keep the movement relative to the old camera until the stick is released, or players walk back through the fixed camera cut."
**Related:** cutscene, trigger volume, tank controls, rule of thirds
**Plain:** The game uses cameras placed by its makers in set spots, switching to a new one as you walk into each area, like security cameras.
**Simple:** Walking through a shop while the view jumps between the ceiling security cameras.

### rail camera (dolly camera, camera track)
**Meaning:** A camera that moves along a predefined path or spline, usually with its position on the track chosen from the player's progress or a timeline. Common in cutscenes, side-scrollers and on-rails sections.
**Usage:** "Put the corridor on a rail camera and map the player's distance along the hallway to the track position."
**Related:** spline, Catmull-Rom spline, cutscene, fixed camera angles
**Plain:** A camera that slides along a path laid out in advance, instead of moving freely, much like a film camera on tracks.
**Simple:** A film crew pushing a camera along metal tracks beside running actors.

### camera dead zone (soft zone, follow window)
**Meaning:** A region of the screen inside which the followed target can move without the camera reacting; the camera moves only when the target leaves it. A soft zone around it adds gradual catch-up, reducing jitter and motion sickness.
**Usage:** "Widen the camera dead zone horizontally so small hops don't wobble the whole screen."
**Related:** camera damping (camera smoothing), camera look-ahead (camera lead), camera bounds (camera confiner)
**Plain:** An area in the middle of the screen where the character can move around without the camera following. The camera only moves when the character reaches the edge.
**Simple:** A dog on a long leash can wander a bit before the walker has to step after it.

### ultrawide support (21:9 and 32:9 support)
**Meaning:** Making a game render and lay out correctly on 21:9 and 32:9 displays: widening the field of view, anchoring HUD elements to safe edges, and handling cutscenes and menus authored for 16:9, often with pillarboxing or optional HUD centering.
**Usage:** "For ultrawide support, keep the HUD in a centred 16:9 box by default and let players stretch it."
**Related:** aspect ratio (display), FOV scaling, UI scaling and resolution independence, HUD
**Plain:** Making a game look right on very wide monitors, so the view widens and the menus and on-screen info still sit in sensible places.
**Simple:** A wide cinema screen showing a film made for an old TV; you fix the edges instead of stretching faces.

### head bob (view bob, camera bob)
**Meaning:** A small rhythmic up-down and side-to-side motion of a first-person camera synced to footsteps, giving a sense of walking. It can cause motion sickness, so games usually offer a setting to reduce or disable it.
**Usage:** "Tie the head bob to stride length, not time, and add a toggle in accessibility settings."
**Related:** first-person camera (viewmodel, weapon FOV), accessibility options, screen shake
**Plain:** In first-person games the view gently bounces with each step to feel like walking. Because it can make some people queasy, games let you turn it off.
**Simple:** Filming with a phone while walking: the picture bounces slightly with each step.

### camera bounds (camera confiner, camera limits)
**Meaning:** Constraints that keep a camera inside a defined area, usually the level's edges, so it never shows empty space beyond the map. The camera's view rectangle, not just its centre, is clamped to the shape.
**Usage:** "Add a camera confiner per room so the view stops at the wall instead of showing the void."
**Related:** camera dead zone, 2D games, scene (level, map)
**Plain:** Limits that stop the game's camera from moving past the edges of the level, so players never see the empty area outside it.
**Simple:** A puppet show where the curtain frame always hides the backstage, however far the puppets walk.

### world-to-screen projection (screen-to-world, unproject)
**Meaning:** Converting a 3D world position into 2D screen pixels using the camera's view and projection matrices, and the reverse, turning a screen point into a world ray or point. Used for nameplates, markers and mouse picking.
**Usage:** "Unproject the mouse position to a ray and raycast it against the ground to place the building."
**Related:** projection matrix, raycasting, health bar (world-space UI, overhead bar), camera
**Plain:** Working out where something in the 3D game world appears on your flat screen, or which spot in the world sits under your mouse pointer.
**Simple:** Pointing at a mountain on a photo and finding which real mountain that is on the map.

### FOV scaling (Hor+, Vert-, aspect ratio scaling)
**Meaning:** Rules for how the field of view adapts to aspect ratio. Hor+ keeps vertical FOV fixed so wider screens see more horizontally; Vert- keeps horizontal FOV fixed and crops the top and bottom, which penalises ultrawide displays.
**Usage:** "Switch to Hor+ so ultrawide players see more of the sides instead of losing the top of the screen."
**Related:** Field of View (FOV), ultrawide support, aspect ratio (display)
**Plain:** Rules for how much of the game world you see when the screen shape changes. Good scaling shows more at the sides on wider screens rather than cutting off top and bottom.
**Simple:** Opening a window wider lets you see more of the street, without the window getting shorter.

### rule of thirds (shot composition)
**Meaning:** A framing guideline that places important subjects along lines dividing the frame into thirds, rather than dead centre. In games it guides cutscene shots and third-person camera offsets.
**Usage:** "Shift the character to the left third in the dialogue camera so there's room for the subtitles on the right."
**Related:** over-the-shoulder camera, cutscene, cine camera
**Plain:** A picture-making tip: imagine the screen split into three by three boxes and put the important things on those lines, not in the exact middle.
**Simple:** Taking a holiday photo with the horizon low and your friend off to one side looks better than centring everything.

### dolly zoom (vertigo effect, contra-zoom)
**Meaning:** A camera effect that moves the camera toward or away from a subject while changing the field of view in the opposite direction, keeping the subject the same size while the background appears to stretch or squeeze.
**Usage:** "Trigger a dolly zoom when the player spots the boss, keep him the same size and let the hall stretch behind."
**Related:** Field of View (FOV), rail camera, cutscene
**Plain:** A camera trick where the camera moves closer while zooming out, so the person stays the same size but the background seems to stretch away. It feels dizzying.
**Simple:** A film scene where a character stays still but the corridor behind them suddenly seems to grow longer.

### game camera (camera system)
**Meaning:** The code and settings that decide what the player sees: position, angle, field of view, following, collision with walls and transitions. A good camera goes unnoticed and shows what's needed to act.
**Usage:** "The combat is fine, the game camera just hides the enemy behind pillars."
**Related:** camera follow, field of view, camera collision, cinemachine
**Plain:** The invisible eye through which you see the game, and the rules for how it moves.
**Simple:** A camera operator walking with an actor, keeping the important things in the picture.

### camera follow (follow camera)
**Meaning:** A camera that tracks a target, usually with smoothing, offsets and a dead zone instead of rigidly sticking to it. It is commonly updated after the target has moved each frame to avoid jitter.
**Usage:** "Add some damping to the follow camera, it jerks with every step."
**Related:** dead zone, interpolation, camera jitter, camera offset
**Plain:** The view moves along with your character, smoothly rather than stiffly.
**Simple:** Walking a dog on a loose leash: you drift after it, not copying every sniff.

### free camera control (right-stick camera)
**Meaning:** Letting the player rotate the view around the character, typically with the right stick or mouse. It needs sensitivity and invert options, limits on pitch and handling for walls between camera and character.
**Usage:** "Add invert Y for the right-stick camera, people will riot without it."
**Related:** orbit camera, mouse orbit limits, sensitivity, camera collision
**Plain:** You decide where to look while your character moves.
**Simple:** Walking around a statue to see it from any side you like.

### first person vs third person
**Meaning:** The choice between viewing through the character's eyes or from behind. First person suits precise aiming and immersion, third person shows the character and surroundings but needs more animation and camera collision work.
**Usage:** "If we go third person we need a full body and a lot more animations."
**Related:** perspective, field of view, view model, over-the-shoulder camera
**Plain:** Either you see what your character sees, or you watch your character from outside.
**Simple:** Riding a bike yourself versus watching a friend ride from just behind.

### field of view setting (FOV slider)
**Meaning:** A slider for how wide an angle the camera shows. A higher value shows more at the sides but stretches the edges and draws more, while a low one feels zoomed and can cause nausea, especially on monitors.
**Usage:** "PC players will expect an FOV slider, don't lock it at 60."
**Related:** reduced motion option, focal length, aspect ratio, ultrawide
**Plain:** A setting for how much of the world fits on your screen at once.
**Simple:** Looking through a cardboard tube shows little. Take it away and you see the whole room.

### camera auto-rotation (camera recentering)
**Meaning:** The camera gently turning back behind the character or toward the movement direction after the player stops steering it. It helps navigation but can fight the player, so delay, speed and an off switch matter.
**Usage:** "Recentering kicks in too fast and keeps yanking the view while I'm looking around."
**Related:** free camera control, camera follow, damping, input priority
**Plain:** The view swings back behind your character on its own.
**Simple:** A desk lamp with a spring arm that slowly returns to its usual spot when you let go.

### group framing (multi-target camera)
**Meaning:** A camera that adjusts position and zoom to keep several characters or targets in view, based on the box that contains them. Limits on zoom keep characters readable when they drift far apart.
**Usage:** "Use the bounds of all four players and clamp the zoom."
**Related:** camera zoom, dynamic split screen, bounding box, local multiplayer
**Plain:** The view zooms out or in so everyone stays on screen.
**Simple:** A family photographer stepping back so that the cousins at both ends fit into the shot.

### dynamic split screen
**Meaning:** A local multiplayer view that shows one shared screen while players are close and divides it when they move apart, merging again when they meet. It requires rendering two views and a smooth transition.
**Usage:** "Performance drops when the dynamic split screen kicks in, we're rendering twice."
**Related:** split screen, couch co-op, group framing, viewport
**Plain:** The screen is shared when you're together and splits into two when you wander off.
**Simple:** Two friends read one map side by side, then each takes their own copy when they walk different ways.

### camera zoom
**Meaning:** Showing more or less of the scene by moving the camera closer or farther, narrowing the field of view, or changing orthographic size in 2D. Speed, limits and zooming toward the cursor affect how it feels.
**Usage:** "Zoom toward the mouse pointer, not the screen center."
**Related:** field of view, orthographic camera, strategy camera, level of detail
**Plain:** Bringing things closer to see detail, or pulling back to see the bigger picture.
**Simple:** Spreading two fingers on a phone map to read street names, then pinching to see the whole town.

### strategy camera (RTS camera)
**Meaning:** An overhead camera for strategy games that the player pans, zooms and sometimes rotates over the map, independent of any character. It needs map bounds, terrain height handling and shortcuts to jump to events.
**Usage:** "The RTS camera clips into mountains when zoomed in, follow the terrain height."
**Related:** edge scrolling, camera zoom, minimap, isometric camera rig
**Plain:** A bird's-eye view you can slide around to watch over your whole army or town.
**Simple:** Leaning over a model railway and moving your head to whichever corner needs attention.

### edge scrolling (edge panning)
**Meaning:** Moving the view when the mouse pointer reaches the screen border, common in strategy games. It needs a sensible margin, speed settings, an off option and cursor confinement in windowed or multi-monitor setups.
**Usage:** "Edge panning fires when I mouse to the second monitor, lock the cursor."
**Related:** strategy camera, cursor confinement, panning, minimap
**Plain:** Push the mouse to the side of the screen and the view slides that way.
**Simple:** Like a shopping cart that rolls on while you lean against the handle.

### isometric camera rig
**Meaning:** A fixed angled overhead view, in 3D usually an orthographic camera turned 45 degrees and tilted downward on a pivot that follows the player. True isometric tilt is about 35 degrees, and many games use other angles.
**Usage:** "Parent the camera to a pivot and rotate that in 90 degree steps for the isometric rig."
**Related:** orthographic camera, isometric projection, camera follow, occlusion fading
**Plain:** A slanted view from above where faraway things don't get smaller, showing tops and two sides.
**Simple:** Looking down at a toy town from one corner, high enough to see roofs and walls together.

### camera cut vs blend
**Meaning:** Switching between camera views either instantly (cut) or by moving smoothly from one to the other (blend). Blends keep orientation, cuts are quick and dramatic but can flip movement controls or confuse.
**Usage:** "Cut instead of blend there, the blend flies straight through the wall."
**Related:** cinemachine, camera trigger zone, cutscene, interpolation
**Plain:** The view either jumps to a new angle or glides there.
**Simple:** Flipping a TV channel versus slowly turning your head to look at something else.

### camera trigger zone
**Meaning:** An invisible volume that changes camera behavior when the player enters it, such as a new angle, distance or fixed view. Overlapping zones need priorities and blending so the view doesn't flicker.
**Usage:** "Put a camera trigger zone at the cliff so it pulls back for the view."
**Related:** trigger volume, camera cut vs blend, level design, priority
**Plain:** An unseen area that tells the view to change when you walk into it.
**Simple:** A porch light with a sensor: step into its range and the scene changes.

### auto-scroll camera (auto-scroller)
**Meaning:** A camera that advances on its own at a set speed or along a path, forcing the player to keep up. The screen edges act as walls or danger, and checkpoints must reset the scroll position.
**Usage:** "The auto-scroller restarts at the checkpoint but the camera stays ahead."
**Related:** forced scrolling, side-scroller, checkpoint, pacing
**Plain:** The screen keeps moving whether you're ready or not, and you must stay inside it.
**Simple:** Walking on a moving treadmill: stop and you're carried off the back.

### vertical camera snapping (platform snapping)
**Meaning:** In platformers, holding the camera's height during jumps and moving it only when the character lands on a new level, with exceptions for long falls. It keeps the view from bouncing with every hop.
**Usage:** "Snap the camera height on landing, but follow right away on long drops."
**Related:** camera follow, dead zone, platformer, camera offset
**Plain:** The view doesn't bob with each jump and only moves up or down once you've reached a new floor.
**Simple:** A stage spotlight that ignores a dancer's hops but follows when they climb to the balcony.

### camera offset
**Meaning:** Shifting the camera so the character isn't centered, for example looking ahead in the movement or aim direction or sitting over one shoulder. It shows more of what matters and needs smooth changes.
**Usage:** "Offset the camera toward where the player faces so they see what's coming."
**Related:** look-ahead, over-the-shoulder camera, camera follow, framing
**Plain:** The view sits a bit to one side of your character to show more of what's ahead.
**Simple:** A car driver looks down the road in front, not at the middle of their own car.

### camera sway (idle sway)
**Meaning:** A slow, slight movement of the view or held weapon while the player stands still, suggesting breathing or weight. It adds life, but too much disturbs aim or causes discomfort, so it should be adjustable.
**Usage:** "Tone down the idle sway when aiming down sights."
**Related:** head bob, weapon sway, procedural animation, reduced motion option
**Plain:** The view drifts very gently, as if a living person were holding it.
**Simple:** Even when you stand still, your phone camera moves a little with your breath.

### handheld camera effect
**Meaning:** Small irregular motion, usually driven by smooth noise, that imitates a camera held by a person. It is common in cutscenes and found-footage styles, and should stay subtle during gameplay.
**Usage:** "Add a bit of noise-based handheld motion to the interrogation cutscene."
**Related:** Perlin noise, screen shake, cutscene, cinematography
**Plain:** A slight wobble that makes a scene look filmed by someone standing there.
**Simple:** Home videos jiggle a little, and that's why they feel like you were really there.

### mouse orbit limits (pitch clamp)
**Meaning:** Restricting how far up or down the camera can rotate, typically just short of straight up and down. Without the clamp the view can flip over or move into the ground.
**Usage:** "Clamp pitch to plus or minus 89 degrees or the view flips at the top."
**Related:** Euler angles, gimbal lock, orbit camera, free camera control
**Plain:** A stop that keeps you from tipping the view so far that it turns upside down.
**Simple:** Your neck lets you look at the sky, but not bend so far back that you see the world upside down.

### camera jitter (camera stutter)
**Meaning:** A shaky or juddering view often caused by the camera and its target updating at different times, such as physics movement at a fixed rate and camera movement every frame. Interpolation and correct update order fix it.
**Usage:** "Move the camera in the late update, the jitter comes from the update order."
**Related:** interpolation, fixed timestep, camera follow, frame pacing
**Plain:** The picture shakes or stutters although nothing should be shaking.
**Simple:** Filming from a second bus that stops and starts out of step with the one you're watching.
