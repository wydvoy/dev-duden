# Game UI

Terms for the HUD, menus and other on-screen interface of games.

### crosshair (reticle)
**Meaning:** An aiming indicator drawn at screen centre or at the weapon's aim point, often expanding to show current spread and changing on hit to confirm damage (hit marker).
**Usage:** "Make the crosshair bloom while sprinting so players see their accuracy is worse."
**Related:** HUD, hitscan, bullet spread, aim assist
**Plain:** The small marker in the middle of the screen in shooting games that shows where you are aiming.
**Simple:** Like the cross lines in a pair of binoculars or a camera viewfinder showing the exact centre.

### health bar (world-space UI, overhead bar)
**Meaning:** A bar or label showing a character's health, either fixed on the HUD or attached to the character in 3D space and billboarded toward the camera, often hidden at distance or when full.
**Usage:** "Only show enemy health bars in world space after they've taken damage."
**Related:** HUD, health system, billboarding (camera-facing quads), UI canvas
**Plain:** A bar that empties as a character gets hurt, shown on screen or floating over the character's head.
**Simple:** Like a fuel gauge for a character's life, shrinking with each hit.

### HUD (heads-up display)
**Meaning:** The on-screen overlay that shows gameplay information such as health, ammo, minimap, objectives and prompts, drawn on top of the game view. Designers balance clarity against clutter and may move information into the world (diegetic UI).
**Usage:** "Hide the HUD during cutscenes and fade the ammo counter when it's full."
**Related:** health bar, crosshair, diegetic UI, UI canvas
**Plain:** HUD (heads-up display) is the information drawn over the game picture, like your health, score, ammo and a small map.
**Simple:** Like a car dashboard showing speed and fuel while you still watch the road.

### damage numbers (floating combat text)
**Meaning:** Numbers that pop up at the hit location showing damage dealt or healing done, often coloured or sized by type and critical hits. They are usually world-anchored UI drawn in screen space with brief animation.
**Usage:** "Stack the damage numbers upward and merge hits within 100 ms, or the shotgun hides the enemy."
**Related:** health bar (world-space UI, overhead bar), HUD, juice, damage system
**Plain:** Numbers that pop up over enemies when you hit them, showing how much harm you did.
**Simple:** A cash register flashing the price each time you scan an item.

### screen-space vs world-space UI
**Meaning:** Screen-space UI is drawn as a flat overlay at fixed screen positions, like a HUD; world-space UI lives in the 3D scene as objects, such as signs or panels, and is affected by depth and perspective. VR usually requires world-space UI.
**Usage:** "Move the inventory panel to world-space UI in VR; a screen overlay glued to the face makes people sick."
**Related:** HUD, health bar (world-space UI, overhead bar), diegetic interface (diegetic UI)
**Plain:** Some game menus sit flat on top of the screen, others float inside the 3D game world like signs you can walk around.
**Simple:** A sticker on your glasses versus a poster on the wall you're looking at.

### assist mode (accessibility difficulty options)
**Meaning:** A set of granular options that reduce challenge for accessibility or preference, such as slowing game speed, invincibility, infinite stamina or skipping sections. Unlike fixed difficulty levels, players choose exactly which aids they need.
**Usage:** "Assist mode lets you set game speed to 70 percent without touching enemy damage."
**Related:** accessibility options, difficulty curve, dynamic difficulty adjustment (DDA), hold vs toggle
**Plain:** Settings that let players make specific parts of a game easier, like slowing it down, so more people can finish it.
**Simple:** Like training wheels you can add to just one wheel, or both, depending on what you need.

### item comparison tooltip
**Meaning:** A popup shown when hovering or selecting an item that compares its stats with the currently equipped item, typically with green and red arrows or numbers showing gains and losses.
**Usage:** "The comparison tooltip should show DPS change, not just raw damage."
**Related:** inventory system, equipment and gear, item rarity tiers, HUD
**Plain:** A small box that pops up next to a new item, showing whether it's better or worse than what you're using.
**Simple:** Like a shop label saying this phone has a better camera but worse battery than yours.

### radial menu (weapon wheel, pie menu)
**Meaning:** A circular menu whose options are arranged around a centre and chosen by direction, ideal for analogue sticks and mouse flicks. Often slows or pauses time while open to select weapons, items or commands.
**Usage:** "Put the grenades on the radial menu so the d-pad is free for emotes."
**Related:** hotbar, controller navigation, HUD, loadout
**Plain:** A round menu where you pick an option by pushing the stick or mouse towards it.
**Simple:** Like a clock face where you point at a number to choose it.

### loadout
**Meaning:** The set of weapons, equipment, abilities or perks a player picks before a match or mission. Loadout systems handle slots, restrictions and saved presets, and are a key lever for player choice and balance.
**Usage:** "Let players save three loadouts so switching between rounds is quick."
**Related:** equipment and gear, perks and talents, game balance, radial menu
**Plain:** The equipment and abilities a player chooses to bring before starting a round or mission.
**Simple:** Like packing a backpack before a hike: you choose what you take and can't change mid-trail.

### hotbar (quick slots, action bar)
**Meaning:** A row of numbered slots on the HUD where players bind abilities, items or spells for one-key or one-button use. Common in RPGs, MMOs and survival games, often with cooldown overlays.
**Usage:** "Healing potions should snap into the first empty hotbar slot on pickup."
**Related:** HUD, cooldown, inventory system, radial menu
**Plain:** A bar along the edge of the screen holding the items or moves you use most, each on its own key.
**Simple:** Like speed-dial buttons on an old phone for the people you call most.

### hit marker
**Meaning:** A brief crosshair effect, often a small X with a sound, that confirms a shot hit a target; variants show headshots, kills or armor breaks. It gives immediate feedback in shooters, especially at range.
**Usage:** "The hit marker fires on the client; confirm it against the server or it lies under lag."
**Related:** crosshair, game feel, damage numbers, kill feed
**Plain:** A quick mark on the aiming point that tells a player their shot actually hit.
**Simple:** Like the ding a fairground target makes when your ball lands.

### damage direction indicator (hit indicator)
**Meaning:** A HUD element, usually an arc or arrow around the screen centre, that shows which direction incoming damage came from so players can turn and respond, especially to off-screen attackers.
**Usage:** "The damage direction indicator should point to the shooter's position at the moment of the hit."
**Related:** HUD, hit marker, visual sound cues, crosshair
**Plain:** A mark on the screen showing which way an attack came from when your character gets hurt.
**Simple:** Like feeling a tap on your shoulder and knowing which side to turn to.

### kill feed
**Meaning:** A HUD list, usually in a screen corner, showing recent eliminations in a multiplayer match: who killed whom and with what, sometimes headshots or assists. It informs players of match flow they didn't witness.
**Usage:** "Add teammates' downs to the kill feed so you know when to push."
**Related:** HUD, scoreboard, spectator mode, multiplayer
**Plain:** A running list on screen showing which players just knocked out which others in an online match.
**Simple:** Like a sports ticker that scrolls each goal as it happens.

### scoreboard (match scoreboard)
**Meaning:** A screen or overlay listing each player or team in a match with stats such as score, kills, deaths, objectives and ping, usually opened by holding a button and shown again at match end.
**Usage:** "Hide enemy loadouts from the scoreboard in ranked mode."
**Related:** kill feed, leaderboards, ranked mode, HUD
**Plain:** A table showing how each player or team is doing in the current match.
**Simple:** Like the board at a football stadium showing the score and who scored.

### main menu and front end
**Meaning:** The front end is everything outside gameplay: title screen, main menu, mode select, settings, lobbies and store. It is often a separate state or scene with its own flow, and its speed and clarity shape first impressions.
**Usage:** "Front end load time is eight seconds; get the main menu up before streaming the background."
**Related:** game state, settings menu, title screen, loading screen
**Plain:** The menus you see before and between playing, such as the title screen and the screen to start a game.
**Simple:** Like the lobby of a cinema, where you choose a film before entering a screen.

### settings menu (options menu)
**Meaning:** The menu where players adjust graphics, audio, controls, language, gameplay and accessibility options, with changes saved to a config and ideally applied without a restart.
**Usage:** "Apply resolution changes in the settings menu with a 15-second revert timer."
**Related:** accessibility options, configuration persistence, main menu and front end, key remapping
**Plain:** The screen where players change things like picture quality, sound volume and controls.
**Simple:** Like the settings app on a phone for brightness, ringtone and language.

### character creator (character customization)
**Meaning:** A UI and system for designing a player character's appearance, and sometimes background or class, using sliders, presets, morph targets, hairstyles and colours. Choices are saved and applied to the in-game model.
**Usage:** "The character creator's nose slider breaks the helmet clipping."
**Related:** morph targets (blend shapes), character class, cosmetics, avatar
**Plain:** The screen where players design how their character looks, like face, hair and clothes.
**Simple:** Like dressing a doll and choosing its hairstyle before taking it out to play.

### quest tracker (objective tracker)
**Meaning:** A HUD element listing the active quest's current objectives and progress, often with distance and a linked waypoint. Players choose which quests to track from the quest log.
**Usage:** "The quest tracker should update to 3/5 as soon as the herb is picked."
**Related:** quest giver and quest log, waypoint marker, HUD, main quest and side quests
**Plain:** A small list on screen reminding you what your current task is and how much is left.
**Simple:** Like a sticky note on the fridge saying 'buy milk, two out of three errands done'.

### grid inventory (Tetris inventory, spatial inventory)
**Meaning:** An inventory UI where items occupy shapes of several cells in a grid, so space depends on item size and arrangement, not just count. Players rotate and pack items, adding a resource-management puzzle.
**Usage:** "The rifle takes a 4x1 in the grid inventory, so let players rotate it."
**Related:** inventory system, encumbrance, survival meters, item comparison tooltip
**Plain:** A backpack shown as a grid of squares where bigger items take up more squares, so you must pack carefully.
**Simple:** Like packing a car boot: a few big suitcases can leave no room for small bags.

### hold vs toggle options
**Meaning:** Settings that let players switch actions normally performed by holding a button, such as aim, sprint or crouch, to toggle on and off with a press. They reduce strain and help players with limited mobility.
**Usage:** "Add hold vs toggle for aim; holding the trigger for whole fights is tiring."
**Related:** accessibility options, assist mode, key remapping, one-handed mode
**Plain:** A setting that lets you press a button once to keep an action going, instead of holding the button down.
**Simple:** Like a torch you click on and off, instead of one you must squeeze to stay lit.

### photosensitivity warning (epilepsy warning)
**Meaning:** A notice shown at startup or in the manual warning that flashing lights and patterns may trigger seizures in people with photosensitive epilepsy, ideally backed by options to reduce flashes and by testing against flash-rate guidelines.
**Usage:** "The lightning effect fails the flash analysis; reduce it, don't just rely on the photosensitivity warning."
**Related:** accessibility options, settings menu, motion comfort, accessibility audit
**Plain:** A message warning that flashing lights in the game could cause seizures for some people, often with settings to reduce them.
**Simple:** Like the warning before a concert that strobe lights will be used.

### hint system (escalating hints)
**Meaning:** A system that helps stuck players, often detecting lack of progress and escalating from subtle nudges to explicit solutions, or offering hints on demand. It keeps puzzles fair without making them trivial.
**Usage:** "After two minutes stuck, the hint system has the companion glance at the lever."
**Related:** contextual prompt, assist mode, puzzle design, onboarding
**Plain:** A feature that gives stuck players clues, starting small and becoming clearer if they're still stuck.
**Simple:** Like a crossword book with a first-letter clue, then the whole answer at the back.

### visual sound cues (sound visualization)
**Meaning:** An accessibility feature that shows important sounds on screen, such as footsteps, gunfire or dialogue direction, using icons, arcs or radar markers, so deaf and hard-of-hearing players get the same information.
**Usage:** "Enemy footsteps need visual sound cues, or deaf players lose every flank."
**Related:** subtitle and caption systems, accessibility options, damage direction indicator, spatial audio
**Plain:** Symbols on screen showing where important sounds are coming from, for players who can't hear them.
**Simple:** Like a doorbell that flashes a light as well as ringing.

### one-handed mode (one-handed controls)
**Meaning:** An accessibility control scheme that lets a game be played with a single hand, by remapping actions to one side of the controller, combining inputs and adding toggles or auto actions.
**Usage:** "One-handed mode moves camera to the left stick and auto-runs forward."
**Related:** accessibility options, hold vs toggle, key remapping, assist mode
**Plain:** A control setup that makes a game fully playable using only one hand.
**Simple:** Like a kitchen tool designed so you can open a jar with one hand.
