### affordance
**Meaning:** What an object or control lets a person do, given its properties and their abilities. It exists whether or not it is noticed.
**Usage:** "The whole card is clickable, but nothing shows that affordance."
**Related:** signifier, discoverability and secrets, mental model

### signifier
**Meaning:** A perceivable cue that shows where and how to act, such as a handle, an underline or a label.
**Usage:** "Add a drag handle as a signifier, otherwise nobody knows the rows can be reordered."
**Related:** affordance, focus visible, information scent

### progressive disclosure
**Meaning:** Showing the few options most people need first and revealing the rest on request, without hiding that more exists.
**Usage:** "With progressive disclosure the export dialog shows three fields and an "advanced" section."
**Related:** information scent, Hick's law, first-time user experience

### information scent
**Meaning:** How well a link, label or icon predicts what lies behind it, so people can judge whether a path leads to their goal.
**Usage:** ""Resources" has no information scent, so rename it "API reference"."
**Related:** wayfinding, progressive disclosure, recognition over recall

### visual hierarchy
**Meaning:** Ordering elements by size, contrast, colour, position and space so attention goes to the most important one first.
**Usage:** "Three buttons with equal weight means there is no visual hierarchy."
**Related:** Gestalt principles, legibility, readability

### Gestalt principles
**Meaning:** Rules of how people group what they see: proximity, similarity, continuity, closure, common region and figure-ground.
**Usage:** "By the Gestalt principle of proximity, that label reads as belonging to the field below."
**Related:** visual hierarchy, consistency and standards, legibility

### Fitts's law
**Meaning:** The time to reach a target grows with distance and shrinks with target size, so frequent targets should be big and close. Screen edges act as very large targets.
**Usage:** "By Fitts's law the delete button should not sit right next to save."
**Related:** Hick's law, visual hierarchy, controller navigation

### Hick's law (Hick-Hyman law)
**Meaning:** The time to decide grows logarithmically with the number of equally likely options.
**Usage:** "Hick's law is a reason to group the 24 actions, not to hide them."
**Related:** progressive disclosure, Fitts's law, recognition over recall

### recognition over recall
**Meaning:** Letting people pick from visible options instead of remembering names, codes or earlier values.
**Usage:** "Show the recent customers, because recognition over recall beats typing the customer number."
**Related:** mental model, information scent, contextual prompt

### consistency and standards
**Meaning:** Using the same word, position and behaviour for the same thing inside a product and across its platform.
**Usage:** "Escape closes every other panel, so consistency says it closes this one too."
**Related:** mental model, recognition over recall, signifier

### mental model
**Meaning:** A person's internal idea of how a system works, which they use to predict what will happen.
**Usage:** "Users think "archive" means delete, so their mental model does not match ours."
**Related:** affordance, consistency and standards, domain model

### wayfinding
**Meaning:** Helping people know where they are, where they can go and how to get back, through landmarks, signs and structure.
**Usage:** "Breadcrumb links and a stable sidebar fixed most of the wayfinding complaints."
**Related:** weenie, waypoint marker, minimap, information scent

### minimap (overview map)
**Meaning:** A small constant overview of a larger space showing position, surroundings and points of interest.
**Usage:** "The minimap pulled eyes off the world, so we replaced it with a compass strip."
**Related:** compass bar, waypoint marker, wayfinding

### compass bar
**Meaning:** A strip that shows heading and the direction of nearby targets without showing a full map.
**Usage:** "The compass bar shows bearing only, and distance appears when you aim at the marker."
**Related:** minimap, waypoint marker, diegetic interface

### waypoint marker (objective marker)
**Meaning:** An on-screen or in-world indicator for a chosen destination, with rules for occlusion, distance and the screen edge.
**Usage:** "The waypoint marker clamps to the safe area and fades within ten metres."
**Related:** wayfinding, compass bar, safe area

### contextual prompt (context-sensitive hint)
**Meaning:** A hint or action shown only where and when it applies.
**Usage:** "The contextual prompt appears after two failed attempts, not on every door."
**Related:** teach by doing, progressive disclosure, signifier

### controller navigation (directional focus navigation)
**Meaning:** Moving focus through an interface with a stick, d-pad, remote or arrow keys, with a predictable order and no traps.
**Usage:** "Controller navigation skips the disabled tab and remembers the last focused row."
**Related:** focus visible, accessibility, safe area

### legibility (viewing-distance legibility)
**Meaning:** Whether characters can be told apart at the real viewing distance, size, contrast and motion.
**Usage:** "At three metres 18 px fails legibility, so the TV layout uses 28 px as its minimum."
**Related:** safe area, visual hierarchy, accessibility

### diegetic interface (diegetic UI)
**Meaning:** Interface elements that exist inside the fictional world and that characters could see, such as an ammo counter on the weapon.
**Usage:** "Health is a diegetic interface on the suit's spine, so the screen stays clean."
**Related:** compass bar, environmental storytelling, readability

### motion comfort (motion sickness mitigation)
**Meaning:** Design that avoids nausea from conflicting visual and physical motion: stable frame rate, reduced shake and bob, adjustable field of view and a stable reference.
**Usage:** "Motion comfort options include zero shake, zero head bob and a centre dot."
**Related:** screen shake, camera damping, reduced motion

### perceived latency
**Meaning:** How long a wait feels, which depends on feedback and progress as much as on elapsed time.
**Usage:** "The request still takes 800 ms, but perceived latency dropped once the row appeared at once."
**Related:** optimistic UI, skeleton screen, instant feedback

### optimistic UI (optimistic update)
**Meaning:** Showing the expected result of an action before the server confirms it, with a defined way to roll back and explain a failure.
**Usage:** "Optimistic UI marks the task done at once and restores it with a message if the save fails."
**Related:** client prediction, perceived latency, idempotency

### skeleton screen
**Meaning:** A placeholder with the shape of the coming content, shown while it loads so the layout does not jump.
**Usage:** "Use the skeleton screen only above 300 ms, below that it just flickers."
**Related:** perceived latency, layout shift, loading masking

### instant feedback
**Meaning:** Acknowledging an input within about 100 ms, even when the result takes longer.
**Usage:** "The button presses in immediately, and that instant feedback stopped the double submits."
**Related:** perceived latency, optimistic UI, flow state

### loading masking (hidden loading)
**Meaning:** Covering a load with something useful or natural, such as a corridor, an elevator, a transition or a step the person must do anyway.
**Usage:** "The elevator ride is loading masking for the next zone and lasts as long as streaming needs."
**Related:** asset streaming, skeleton screen, prefetching
