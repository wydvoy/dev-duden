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

### toast and notification queue (in-game popups)
**Meaning:** Short messages such as "item received" that appear without stopping play. A queue with limits, grouping and priorities prevents them from covering the screen.
**Usage:** "Group the pickups, twelve toasts for twelve coins is silly."
**Related:** HUD, UI animation, quest tracker, achievements
**Plain:** Small messages that pop up and vanish by themselves.
**Simple:** A friend passing you little notes in class, one after the other.

### UI animation (menu transitions, button feedback)
**Meaning:** Movement of interface elements when they appear, react or leave. It should be short, never delay input and be possible to skip or reduce.
**Usage:** "The menu animation takes 600 ms and blocks input, cut it to 150 and let me press through."
**Related:** tweening, juice, reduced motion option, easing functions
**Plain:** Making buttons and menus move a little so they feel alive.
**Simple:** A drawer that glides shut, but never traps your fingers.

### focus state and selection highlight
**Meaning:** The visible mark on the menu item that a controller or keyboard would activate. Without it, controller players are lost, and colour alone isn't enough.
**Usage:** "I can't see what's selected from the sofa, add scale and an outline to the focus state."
**Related:** controller navigation, input routing, colorblind modes, Common UI
**Plain:** A clear sign that shows which button you're on.
**Simple:** The glowing number of the lift floor you've picked.

### inventory UX (sort, compare, quick transfer)
**Meaning:** The comfort functions that make managing items bearable: sorting, filtering, stacking, comparing, moving everything at once and marking junk. Players spend many hours there.
**Usage:** "Add 'sell all junk' before the next content patch, it's worth more than three swords."
**Related:** inventory system, item comparison tooltip, grid inventory, quality of life feature
**Plain:** Making it quick and pleasant to look after your items.
**Simple:** A kitchen in which every drawer is where you expect it.

### quality of life feature (QoL)
**Meaning:** A small improvement that removes annoyance without changing the core, such as faster menus, a sort button or remembering the last choice.
**Usage:** "This patch has no new levels, only quality of life, and the reviews went up."
**Related:** inventory UX, accessibility options, balance patch, friction
**Plain:** A small change that makes playing more comfortable.
**Simple:** A cup holder in the car.

### text size and readability (couch distance, 10-foot UI)
**Meaning:** Choosing font size, contrast and line length so that text can be read from a sofa, on a handheld and on a small window. Many games offer a scale setting.
**Usage:** "At 720p on the handheld the body text is 9 pixels high, nobody can read it."
**Related:** UI scaling and resolution independence, subtitle and caption systems, Steam Deck Verified, contrast ratio
**Plain:** Making sure words in a game are big and clear enough.
**Simple:** A road sign you can read at full speed.

### reduced motion option (screen shake slider)
**Meaning:** Settings that lower or switch off camera shake, flashes, bobbing and big menu movement for players who feel sick or hurt by them.
**Usage:** "Multiply all shake by one global slider, then the reduced motion option is a five-minute job."
**Related:** screen shake, photosensitivity warning, accessibility options, head bob
**Plain:** A setting that calms the picture for those who need it.
**Simple:** Asking the bus driver to take the bends more gently.

### save slot screen (load game menu)
**Meaning:** The menu for choosing a saved game, with picture, place, play time and date, and with protection against overwriting or deleting by accident.
**Usage:** "Show the chapter and a thumbnail in the save slot, 'Save 7' tells me nothing."
**Related:** save systems, autosave, cloud saves, confirmation dialog
**Plain:** The list of your saved games.
**Simple:** Labelled jam jars, with the date on the lid.

### loading screen tips
**Meaning:** Short hints or lore shown while loading. They only help if there is time to read them and if they fit the player's progress.
**Usage:** "Pick tips by chapter; telling me how to jump after twenty hours is insulting."
**Related:** loading screen, hint system, tutorial, lore and codex
**Plain:** Little pieces of advice while you wait.
**Simple:** Magazines in a dentist's waiting room.

### title screen (press any key, attract mode)
**Meaning:** The first interactive screen, which sets the mood and in browser or console games also collects the first button press for sound and controller assignment.
**Usage:** "Keep 'press any key', it unlocks the audio and tells us which pad is player one."
**Related:** main menu and front end, audio unlock, player controller assignment, key art
**Plain:** The very first screen of a game.
**Simple:** The curtain and music before the play begins.

### in-game map screen
**Meaning:** A full map with markers, filters, zoom and the player's position. In 3D worlds several floors and unexplored areas are the usual problems.
**Usage:** "Fade the other floors on the map screen, the tower is just a pile of lines."
**Related:** minimap, fog of war, fast travel, waypoint marker
**Plain:** A big map you can open to see where you are.
**Simple:** The plan at the mall entrance with "you are here".

### ping system (contextual ping)
**Meaning:** Letting a player mark a place, enemy or item for teammates with one button, giving fast communication without voice chat.
**Usage:** "One button, and the ping says 'enemy' or 'loot here' depending on what I aim at."
**Related:** proximity voice chat, waypoint marker, world-to-screen projection, toxic behaviour
**Plain:** Pointing at something so your team sees it too.
**Simple:** Tapping your friend and pointing at the bird.
