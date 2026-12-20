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
