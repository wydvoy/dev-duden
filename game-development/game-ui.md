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

### game UI (user interface)
**Meaning:** Everything through which players read information and give commands on screen, including menus, health bars, prompts and inventory. Good game UI stays readable during action and works with the input devices of each platform.
**Usage:** "Combat feels fine, but the UI hides the enemy you're aiming at."
**Related:** HUD, menu flow, gamepad navigation, UX designer
**Plain:** UI means user interface: the buttons, menus and bars you see and use while playing.
**Simple:** A car's dashboard and pedals: they tell you what's going on and let you act on it.

### minimap (mini-map, radar)
**Meaning:** A small map in a corner of the screen showing the area around the player, with markers for allies, enemies and objectives. It may rotate with the camera or keep north at the top.
**Usage:** "Give players an option to lock the minimap north instead of rotating it."
**Related:** compass bar, waypoint marker, fog of war, HUD
**Plain:** A tiny map on screen that shows where you are and what is nearby.
**Simple:** The little moving map on a navigation screen, showing your car and the next turn.

### compass bar (heading strip)
**Meaning:** A horizontal strip, usually at the top of the screen, that scrolls as the camera turns and shows directions and icons for nearby places or targets. It takes less space than a minimap and keeps eyes forward.
**Usage:** "We dropped the minimap and put quest icons on the compass bar."
**Related:** minimap, waypoint marker, minimal HUD, fog of war
**Plain:** A band across the top of the screen showing which way you face and which way things are.
**Simple:** Turn your head and north slides sideways along the strip, with a flag marking where the village lies.

### waypoint marker (off-screen indicator)
**Meaning:** An icon that shows where a target is, drawn over it when visible and clamped to the screen edge, often with an arrow, when it isn't. It may also show the distance.
**Usage:** "The marker flips to the wrong edge when the objective is behind the camera."
**Related:** compass bar, minimap, world-to-screen projection, quest log
**Plain:** A floating sign that points you to where you need to go, even when you can't see it.
**Simple:** An arrow at the edge of the screen saying "your friend is over that way, 40 meters".

### boss health bar
**Meaning:** A large, prominent bar, often with the boss's name, showing the remaining health of a major enemy. Marks or multiple bars signal phase changes so players can pace the fight.
**Usage:** "Add a notch at 50 percent so people see the second phase coming."
**Related:** boss fight, boss phase, segmented health bar, HUD
**Plain:** A big bar that shows how close you are to beating the main enemy.
**Simple:** A progress bar for the fight: when it's half empty, the dragon gets angry and changes tactics.

### stamina and mana bars
**Meaning:** Meters for limited resources that actions consume, typically stamina for sprinting and dodging and mana for spells. They sit in the HUD or beside the character and often fade out when full.
**Usage:** "Flash the stamina bar when a dodge fails, players think the input was lost."
**Related:** HUD, resource management, cooldown indicator, minimal HUD
**Plain:** Bars showing how much energy or magic your character has left.
**Simple:** A phone battery for your hero: sprinting drains it, resting fills it again.

### segmented health bar (health ticks)
**Meaning:** A health bar divided into blocks or marked with ticks that each represent a fixed amount, so players can judge remaining health and damage at a glance. Some games only regenerate up to the next segment.
**Usage:** "With one tick per 100 health, players instantly see who's tanky."
**Related:** delayed damage bar, boss health bar, HUD, hit points
**Plain:** A health bar cut into pieces so it's easier to count how much is left.
**Simple:** A chocolate bar in squares: you see at once that three remain.

### delayed damage bar (ghost bar)
**Meaning:** A second, lighter bar behind the health bar that holds the old value briefly and then shrinks to the new one, showing how much was just lost. It makes big hits and combos easy to read.
**Usage:** "Add a ghost bar so the damage from that combo is visible."
**Related:** segmented health bar, hit feedback, game feel, tweening
**Plain:** A fading strip shows the chunk of health you just lost before it disappears.
**Simple:** After a hit, a pale slice lingers for a moment, like the foam line showing where your drink was before the gulp.

### cooldown indicator (radial cooldown sweep)
**Meaning:** A visual on an ability icon showing how long until it can be used again, often a shade that sweeps around like a clock hand, sometimes with seconds. A flash or sound can mark readiness.
**Usage:** "The radial sweep ends before the ability is actually ready, sync it to the timer."
**Related:** cooldown, ability system, buff icons, HUD
**Plain:** A little animation on a skill button that shows when you can use it again.
**Simple:** A clock-shaped shadow shrinking over the fireball icon. Once it's gone, you can cast again.

### buff icons (status effect icons)
**Meaning:** Small symbols showing active effects such as speed boosts or poison, often with a remaining-time ring and stack count. Helpful and harmful effects need to be distinguishable by shape, not only color.
**Usage:** "Put debuffs in their own row, they get lost among the buffs."
**Related:** status effect, cooldown indicator, tooltip, icon design
**Plain:** Tiny pictures that tell you what is currently helping or hurting your character, and for how long.
**Simple:** A snail icon with a shrinking ring means you're slowed, and roughly when it will wear off.

### charge meter (power gauge)
**Meaning:** A bar or ring that fills while the player holds a button and sets the strength of a throw, shot or jump on release. It may mark a sweet spot or overcharge zone.
**Usage:** "Mark the perfect release window on the charge meter."
**Related:** input buffering, timing window, game feel, HUD
**Plain:** A gauge that grows while you hold a button, showing how powerful the action will be.
**Simple:** Drawing a bow: the longer you pull, the fuller the bar and the farther the arrow flies.

### turn order display (initiative bar)
**Meaning:** A row or column of portraits in turn-based games showing who acts now and next. It updates when speed effects or delays change the order, and can preview how a chosen action would shift it.
**Usage:** "Preview on the initiative bar where the enemy lands if we stun it."
**Related:** turn-based combat, initiative, HUD, status effect
**Plain:** A line of little faces showing whose turn is coming.
**Simple:** A queue ticket display listing the next few numbers, so you know when you're up.

### action prompt (button prompt)
**Meaning:** An on-screen icon or label telling the player which input performs an action right now, such as holding a button to open a door. Icons should match the active device and the player's key bindings.
**Usage:** "The prompt still shows keyboard keys after I picked up the gamepad."
**Related:** contextual prompt, input remapping, quick time event, onboarding
**Plain:** A small hint on screen that says which button to press.
**Simple:** A sign on a door saying "push", except it names the button on your controller.

### contextual prompt
**Meaning:** A hint that appears only when an interaction is possible, for example near a lever, item or character, and disappears when you leave. When several targets overlap, the game must pick one clearly.
**Usage:** "The prompt flickers between the chest and the torch, add a priority rule."
**Related:** action prompt, trigger volume, interaction system, minimal HUD
**Plain:** A message that only shows up when you're close to something you can use.
**Simple:** Walk up to a horse and "ride" appears. Walk away and it vanishes.

### dialogue box (text box)
**Meaning:** A panel that presents spoken lines, usually with the speaker's name or portrait, a way to advance and sometimes choices. Its size and font must cope with long translations and small screens.
**Usage:** "The German line overflows the dialogue box, let it paginate."
**Related:** dialogue system, typewriter text effect, text expansion, subtitle
**Plain:** The on-screen box where characters' words appear.
**Simple:** A speech bubble in a comic, placed at the bottom of the screen with the speaker's name on top.

### typewriter text effect
**Meaning:** Revealing dialogue letter by letter to suggest speech and pace reading, often with soft blip sounds. Players expect a button press to show the full line at once and a speed setting.
**Usage:** "First press should finish the typewriter effect, not skip the line."
**Related:** dialogue box, text speed setting, rich text tags, accessibility
**Plain:** Text appears one letter at a time, as if being typed.
**Simple:** A character's words trickle onto the screen. Press the button and the whole sentence pops up.

### tooltip (hover info)
**Meaning:** A small panel that appears when a player points at or selects an item, skill or icon, showing stats and explanations. It must stay on screen and have a gamepad or touch equivalent of hovering.
**Usage:** "Show the damage difference against the equipped weapon in the tooltip."
**Related:** nested tooltips, hover and pressed states, item comparison, inventory
**Plain:** A little box that explains something when you point at it.
**Simple:** Hover over a sword and a card pops up with its strength and price.

### nested tooltips
**Meaning:** Tooltips containing highlighted terms that open further tooltips, used in strategy and role-playing games with interlocking rules. A lock or delay keeps the first box open while the player moves into it.
**Usage:** "Let players pin the tooltip so they can hover the word bleed inside it."
**Related:** tooltip, glossary, information hierarchy, onboarding
**Plain:** An explanation box with words you can point at to open another explanation.
**Simple:** Footnotes with their own footnotes: "poison" in a sword's description opens a card explaining poison.

### confirmation dialog (are you sure)
**Meaning:** A popup asking the player to confirm a hard-to-undo action such as deleting a save, selling a rare item or quitting with unsaved progress. Overusing it trains players to click through, so undo is sometimes better.
**Usage:** "Default the delete-save dialog to No."
**Related:** modal window, save slot, shop screen, split stack dialog
**Plain:** A "do you really want to do this?" question that protects you from mistakes.
**Simple:** Before your only legendary sword is sold, the game stops and asks you once more.

### skill tree screen
**Meaning:** The screen showing skills as connected nodes, with which ones are owned, available or locked and what they cost. It needs clear paths, previews and navigation that works with a stick as well as a mouse.
**Usage:** "On gamepad, moving right from fireball jumps across the whole skill tree screen."
**Related:** skill tree, gamepad navigation, tooltip, progression system
**Plain:** A diagram where you choose which new abilities your character learns, step by step.
**Simple:** A subway map of powers: you can only reach the next station after buying the one before it.

### shop screen (store UI)
**Meaning:** The interface for browsing, previewing and buying items, showing prices, currency held, ownership and comparisons. Real-money stores also need clear prices and purchase confirmation, following platform and legal rules.
**Usage:** "Gray out what the player can't afford and show how much gold is missing."
**Related:** in-game economy, soft currency, confirmation dialog, disabled button state
**Plain:** The screen where you look at what's for sale in the game and buy it.
**Simple:** A shop window with price tags, plus a note showing how much is in your purse.

### splash screen (logo screens)
**Meaning:** The logos of publisher, studio, engine or middleware shown when a game starts, sometimes required by license terms. Players appreciate being able to skip them after the first view, where rules allow.
**Usage:** "Load the main menu behind the splash screens so the logos aren't wasted time."
**Related:** loading screen, title screen, first-launch setup, background loading
**Plain:** The company logos that flash up before the game's menu appears.
**Simple:** The studio logos before a film starts.

### game over screen
**Meaning:** The screen after failure or the end of a run, offering retry, load or quit and sometimes a summary of what happened. A fast retry keeps frustration low in difficult games.
**Usage:** "Put retry on the first button so the game over screen costs one press."
**Related:** respawn, checkpoint, results tally animation, roguelike
**Plain:** The screen that tells you the attempt is over and lets you try again.
**Simple:** The arcade's "continue?" countdown after your last life is gone.

### results tally animation
**Meaning:** The end-of-match sequence where score, experience and rewards count up with sounds and filling bars. It makes progress feel earned and should be skippable or able to jump to the final values.
**Usage:** "Let a second press complete the tally instantly."
**Related:** victory screen, experience points, tweening, reward loop
**Plain:** The numbers ticking upwards after a round to show what you earned.
**Simple:** Coins clinking into a jar one after another while the total climbs.

### victory screen (podium)
**Meaning:** The screen celebrating the winners of a match, often with a podium, character poses, key statistics and rewards. Online games may use the moment to save results and prepare the next lobby.
**Usage:** "Show the top three on the podium with their chosen emotes."
**Related:** results tally animation, emote wheel, match lobby, leaderboard
**Plain:** The winners' celebration shown when a match ends.
**Simple:** A medal ceremony: first place in the middle and highest, second and third beside them.

### character select screen
**Meaning:** The screen where players choose a fighter, hero or class, with portraits, previews and key traits. Multiplayer versions also handle locked-in picks, duplicates and a countdown.
**Usage:** "Keep the model preview loading in the background so scrolling the roster doesn't stutter."
**Related:** roster, match lobby, character class, gamepad navigation
**Plain:** The screen where you pick who you want to play as.
**Simple:** Choosing your token before a board game, except each token has its own powers.

### credits (credits roll)
**Meaning:** The list of people, companies, licensed assets and libraries that contributed to a game, often scrolling after the ending and reachable from the menu. Some licenses require specific attribution text there.
**Usage:** "Add the font's license notice to the credits before release."
**Related:** asset license, open source, splash screen, main menu
**Plain:** The list of everyone and everything that helped make the game.
**Simple:** The scrolling names at the end of a film.

### diegetic interface
**Meaning:** Information shown by things that exist in the game world and that the character could see, such as ammo on a weapon's display or health as a light on the suit. It helps immersion but can be harder to read.
**Usage:** "Put the ammo counter on the gun itself and drop it from the HUD."
**Related:** spatial and meta UI, diegetic map, minimal HUD, immersion
**Plain:** The information is part of the game's world instead of floating on your screen.
**Simple:** Checking the wristwatch your character wears, not a clock pasted in the corner of the screen.

### spatial and meta UI (non-diegetic UI types)
**Meaning:** Two of the four common categories of game UI. Spatial UI sits in the 3D world but isn't known to characters, like a floating name tag. Meta UI fits the story but lies on the screen, like blood splatter at low health. The others are diegetic and non-diegetic.
**Usage:** "The outline around loot is spatial UI, the frost on the screen edges is meta."
**Related:** diegetic interface, HUD, name tag, screen effect
**Plain:** Two in-between styles of showing information: floating in the world, or smeared on the screen to tell part of the story.
**Simple:** An arrow hovering over a treasure chest is spatial. Raindrops on your view during a storm are meta.

### minimal HUD (immersive HUD)
**Meaning:** A heads-up display that stays mostly empty and reveals health, ammo or objectives only when they change or the player asks. Important warnings still need a dependable signal.
**Usage:** "Fade the stamina bar out two seconds after it refills."
**Related:** HUD clutter, contextual prompt, diegetic interface, HUD customization
**Plain:** HUD means heads-up display, the information on screen. A minimal one shows it only when you need it.
**Simple:** A car that lights up the fuel warning only when the tank is nearly empty.

### HUD customization
**Meaning:** Options that let players move, scale, fade or hide HUD elements, sometimes saved as layouts. It helps competitive players, different screen sizes and accessibility needs.
**Usage:** "Let them drag the minimap and save it per profile."
**Related:** HUD, safe area, settings menu, accessibility
**Plain:** You can rearrange the on-screen information to suit yourself.
**Simple:** Moving the apps on your phone's home screen to where your thumb likes them.

### HUD clutter
**Meaning:** So many bars, markers, numbers and popups on screen that they hide the action and compete for attention. Typical fixes are removing, grouping, fading or showing elements only in context.
**Usage:** "In big fights the HUD clutter is so bad you can't see the boss."
**Related:** minimal HUD, information hierarchy, damage numbers, HUD customization
**Plain:** The screen is so full of information that you can't see the game.
**Simple:** A windshield covered in sticky notes: each may be useful, but you can't see the road.

### information hierarchy (visual hierarchy)
**Meaning:** Arranging UI so the most urgent information is noticed first, using size, contrast, position and motion. In combat, low health should stand out far more than a quest reminder.
**Usage:** "Everything is the same size and bright yellow, there's no hierarchy."
**Related:** HUD clutter, UI mockup, icon design, game UI
**Plain:** Designing the screen so your eyes go to the most important thing first.
**Simple:** A newspaper's huge headline is read before the small print. A flashing heart beats a tiny coin counter.

### icon design (readable icons)
**Meaning:** Making pictures that players recognize instantly at small sizes, with distinct silhouettes, strong contrast and little fine detail. Icons should remain distinguishable without relying on color.
**Usage:** "Those two potion icons only differ in hue, change the bottle shape too."
**Related:** iconography, silhouette, colorblind mode, UI atlas
**Plain:** Drawing small symbols that are clear at a glance.
**Simple:** A road sign works because you understand it while driving past. A detailed painting wouldn't.

### iconography (icon set)
**Meaning:** The consistent visual language of a game's icons, with shared shapes, colors and framing for categories such as weapons, buffs and currencies. New icons follow the same rules so players can guess their meaning.
**Usage:** "All debuffs get a jagged frame, keep that across the icon set."
**Related:** icon design, style guide, buff icons, UI atlas
**Plain:** A matching family of symbols that means the same things everywhere in the game.
**Simple:** Like traffic signs: once you know that red circles forbid things, a new one makes sense immediately.

### UI atlas (UI sprite sheet)
**Meaning:** One larger texture holding many interface images, each used by its coordinates. It lets the engine batch UI drawing with fewer texture switches, but needs padding so neighbors don't bleed into each other.
**Usage:** "Put all the button and icon sprites in one atlas to cut draw calls."
**Related:** texture atlas, draw call, batching, sprite sheet
**Plain:** Many small interface pictures packed onto one big sheet so the computer can draw them faster.
**Simple:** A sheet of stickers you keep at hand, instead of fetching each sticker from a separate envelope.

### UI mockup (HUD mockup)
**Meaning:** A static image of a planned screen, often laid over a gameplay screenshot, used to judge layout, readability and style before anything is built. It shows looks, not behavior.
**Usage:** "Paste the HUD mockup over a night level and check the text still reads."
**Related:** wireframe, prototype, information hierarchy, game UI
**Plain:** A picture of what a game screen is meant to look like, made before it really works.
**Simple:** A drawing of a new kitchen: you can judge the layout, but the taps don't run.

### wireframe (menu wireframe)
**Meaning:** A plain sketch of a menu or HUD screen showing boxes, labels and placement without final art. Teams use it to settle structure and navigation cheaply before styling.
**Usage:** "Wireframe the inventory first, art comes after we agree on the layout."
**Related:** UI mockup, menu flow, UX designer, prototype
**Plain:** A rough black-and-white plan of a screen.
**Simple:** A floor plan showing where the rooms go, with no paint or furniture yet.

### menu flow (screen flow diagram)
**Meaning:** A diagram of all screens and the actions that lead between them, from title screen to match and back. It exposes dead ends, missing back paths and too many steps to common tasks.
**Usage:** "The menu flow shows four clicks just to change the volume mid-match."
**Related:** wireframe, menu stack, UX designer, game state
**Plain:** A map showing which screen leads to which.
**Simple:** A route map of rooms and doors, which quickly reveals a room with no way back out.

### menu stack (screen stack)
**Meaning:** Managing open screens as a stack: each new screen goes on top, and Back closes the top one and returns focus to the one beneath. It keeps navigation and pause behavior predictable.
**Usage:** "Push the settings screen onto the stack so B returns to pause."
**Related:** stack and queue in games, menu flow, modal window, gamepad navigation
**Plain:** Screens pile up like cards, and the back button removes the top one.
**Simple:** Opening pause, then settings, then controls is like stacking three folders. Close them one by one to get back.

### modal window (blocking popup)
**Meaning:** A popup that takes all input until the player answers or closes it, such as a purchase confirmation or disconnect notice. Gamepad focus and clicks must not reach the screen behind it.
**Usage:** "You can still click the shop behind the modal, block that input."
**Related:** confirmation dialog, menu stack, click-through bug, gamepad navigation
**Plain:** A box that demands an answer before you can do anything else.
**Simple:** A guard stepping into the doorway: you deal with them first, then walk on.

### tabs and sub-menus (shoulder button tabs)
**Meaning:** Splitting a large menu into pages such as items, map and quests, commonly switched with the shoulder buttons on a gamepad. The active tab must be obvious and each should remember its position.
**Usage:** "LB and RB should cycle the tabs from anywhere in the inventory."
**Related:** gamepad navigation, menu flow, information hierarchy, button prompt
**Plain:** A big menu is divided into pages you can flip between with the top buttons of the controller.
**Simple:** Divider tabs in a ring binder: flip straight to the section you want.

### gamepad navigation (focus navigation)
**Meaning:** Moving a highlight between UI elements with the d-pad or stick and confirming with a button. Every element needs a sensible neighbor in each direction, and a screen must start with something focused.
**Usage:** "The options menu opens with nothing selected, so the gamepad does nothing."
**Related:** virtual cursor, hover and pressed states, menu stack, input handling
**Plain:** Using a controller to hop from button to button, since there is no mouse.
**Simple:** A TV remote: arrows move the highlight across the tiles and OK picks one.

### virtual cursor (free cursor on console)
**Meaning:** A pointer moved with the analog stick in menus of games that would otherwise need a mouse. It is flexible for dense layouts but usually benefits from acceleration, slowdown over targets or snapping.
**Usage:** "Make the virtual cursor stick slightly to skill nodes."
**Related:** gamepad navigation, aim assist, skill tree screen, mouse cursor
**Plain:** An on-screen pointer you steer with the controller stick.
**Simple:** Like a computer mouse, but you push a thumbstick to slide the arrow around.

### drag and drop (inventory dragging)
**Meaning:** Picking up an item icon with mouse or finger, moving it and releasing it on a slot to equip, swap, split or discard it. Invalid drops must return the item, and controllers need a pick-and-place alternative.
**Usage:** "Dropping a potion outside the bag deletes it, send it back to its slot instead."
**Related:** inventory, split stack dialog, touch controls layout, gamepad navigation
**Plain:** You grab an item on screen, pull it somewhere else and let go.
**Simple:** Moving a chess piece with your fingers. If the square isn't allowed, it goes back where it was.

### split stack dialog (quantity selector)
**Meaning:** A small control for choosing how many units of a stacked item to move, sell, craft or drop, with a slider or plus and minus buttons and shortcuts for one, half or all.
**Usage:** "Add a max button to the quantity selector, nobody wants to press plus 99 times."
**Related:** inventory, item stack, shop screen, confirmation dialog
**Plain:** A small box that asks "how many?" when you have a pile of the same thing.
**Simple:** You own 60 arrows and want to sell 20, so you slide the bar to 20.

### list virtualization (recycling scroll list)
**Meaning:** Creating only enough row widgets to fill the visible area and refilling them with new data while scrolling. It keeps large inventories, leaderboards and server lists fast.
**Usage:** "The server browser builds 2,000 rows at once, switch to a recycling list."
**Related:** object pooling, scroll view, leaderboard, draw call
**Plain:** The game only builds the rows you can see and reuses them as you scroll.
**Simple:** A shop with ten price frames that swaps the cards inside, rather than making a frame for every product.

### safe area (title-safe area, notch area)
**Meaning:** The part of the screen where UI won't be hidden by TV overscan, phone notches, rounded corners or system bars. Important text and buttons are kept inside it, often with an adjustable margin.
**Usage:** "The ammo counter sits under the notch, anchor it to the safe area."
**Related:** anchors and pivots, aspect ratio support, platform certification, HUD
**Plain:** The zone of the screen that is sure to be visible on every device.
**Simple:** Keeping faces away from the edge of a photo so the frame doesn't cover them.

### anchors and pivots (UI anchoring)
**Meaning:** An anchor ties an element to a point or edges of its parent, such as the top right corner. The pivot is the point of the element itself used for positioning, rotating and scaling. Together they keep layouts stable across screen sizes.
**Usage:** "Anchor the minimap top right, otherwise it drifts off on wide screens."
**Related:** aspect ratio support, safe area, resolution scaling, UI layout
**Plain:** Rules that pin buttons to a spot on the screen so they stay put when the screen changes size.
**Simple:** A magnet stuck in the top corner of the fridge stays in that corner, however large the fridge is.

### aspect ratio support
**Meaning:** Making the game look and play correctly on different width-to-height shapes, such as 16:9, ultrawide or phone screens, by adjusting camera view and UI layout or adding black bars.
**Usage:** "On ultrawide the menu background ends halfway, and on 4:3 the score gets cut off."
**Related:** anchors and pivots, safe area, letterboxing, field of view
**Plain:** The game has to fit screens that are wide, narrow or almost square.
**Simple:** A film shown on an old square television needs black strips or loses its sides.

### right-to-left UI (RTL layout)
**Meaning:** Adapting menus for languages such as Arabic and Hebrew by aligning and ordering elements from right to left and shaping text correctly. Things with a fixed real direction, such as the game world or media controls, aren't simply mirrored.
**Usage:** "The Arabic build mirrors the menu, but the letters aren't joined, we need text shaping."
**Related:** localization, text expansion, font fallback, anchors and pivots
**Plain:** For languages read from right to left, menus are flipped to match and the letters displayed properly.
**Simple:** A book in Hebrew opens from what English readers would call the back.

### SDF font (signed distance field text)
**Meaning:** Text rendering that stores in a texture each pixel's distance to the letter's edge, letting a shader draw crisp letters at many sizes and add outlines or glows cheaply. Very small text may still need care.
**Usage:** "Switch the title to an SDF font so it stops looking blurry when scaled."
**Related:** text outline and drop shadow, shader, UI atlas, bitmap font
**Plain:** A clever way of storing letters so they stay sharp when enlarged.
**Simple:** Instead of a photo of a letter, the game keeps a map of where its edge is, and redraws it at any size.

### text outline and drop shadow
**Meaning:** Adding a contrasting border or offset shadow around text so subtitles, damage numbers and HUD values stay readable over bright or busy scenes. A translucent backing panel is the stronger alternative.
**Usage:** "White text vanishes on the snow level, give it an outline."
**Related:** SDF font, subtitle options, contrast, information hierarchy
**Plain:** A dark edge or shadow around letters so you can read them on any background.
**Simple:** White street names get a black border so they show up against clouds as well as against night.

### rich text tags (inline icons)
**Meaning:** Markup inside a string that changes color, size or style or inserts images, for example a button icon within a sentence. Syntax differs between engines, and player-typed text should have tags escaped or stripped.
**Usage:** "Use an inline sprite tag so the prompt shows the actual button."
**Related:** action prompt, dialogue box, localization, SDF font
**Plain:** Small codes in a sentence that make some words colored or put pictures between them.
**Simple:** "Collect 5 [coin picture] to open the red door", with the word red actually shown in red.

### mouse cursor (custom cursor)
**Meaning:** Replacing the system pointer with game art that changes with context, such as a sword over enemies or a hand over items. A hardware cursor stays responsive even when the frame rate drops.
**Usage:** "Show the talk bubble cursor when hovering a friendly character."
**Related:** virtual cursor, hover and pressed states, contextual prompt, cursor lock
**Plain:** The game's own pointer picture, which hints at what clicking will do.
**Simple:** The arrow turns into a pickaxe over a rock, so you know a click will mine it.

### hover and pressed states (button states)
**Meaning:** Distinct looks and sounds for a button that is idle, pointed at or focused, held down and released. They confirm that input registered and show what will be activated.
**Usage:** "The focused state is so faint that gamepad players can't tell where they are."
**Related:** disabled button state, gamepad navigation, UI sound, game feel
**Plain:** A button changes its look when you point at it or press it.
**Simple:** A real doorbell moves in when pushed. An on-screen button shrinks and clicks to feel the same.

### disabled button state (grayed out)
**Meaning:** A dimmed button that shows an option exists but can't be used now. A tooltip or short label should say why, and the difference shouldn't rely on color alone.
**Usage:** "Why is Craft grayed out? Say which material is missing."
**Related:** hover and pressed states, tooltip, shop screen, accessibility
**Plain:** A faded button you can't press yet, ideally with the reason shown.
**Simple:** A "buy" button fades when you're three coins short and tells you so.

### notification badge (red dot)
**Meaning:** A small dot or number on an icon signaling new items, claimable rewards or unread messages. It should clear once viewed, since badges that stick or multiply get ignored or feel pushy.
**Usage:** "The red dot on mail never clears after you read everything."
**Related:** daily reward, inventory, mail system, HUD clutter
**Plain:** A little dot that tells you there is something new to look at.
**Simple:** The flag raised on a mailbox: something arrived, and it goes down once you've collected it.

### brightness calibration screen (gamma setup)
**Meaning:** A startup or settings screen where the player adjusts brightness until a faint symbol is barely visible, so dark scenes look as intended on their display. It sets an output correction, often called gamma.
**Usage:** "Half the players say the caves are pitch black, add the calibration screen to first launch."
**Related:** gamma correction, first-launch setup, HDR, quality presets
**Plain:** A quick test that tunes the picture to your screen, so shadows are neither invisible nor washed out.
**Simple:** Turn the slider until the dim logo can only just be seen against black.

### first-launch setup (initial settings)
**Meaning:** The short sequence on first start for language, subtitles, brightness, volume and key accessibility options, before any story or sound plays unexpectedly. Choices stay changeable later.
**Usage:** "Subtitle options belong in first-launch setup, the intro already has dialogue."
**Related:** accessibility, subtitle options, brightness calibration screen, onboarding
**Plain:** A few questions the first time you start, so the game suits you from the beginning.
**Simple:** Setting up a new phone: pick your language and text size before using it.

### subtitle options (size, background, speaker names)
**Meaning:** Settings that control subtitle text size, background opacity, speaker labels and often captions for important sounds. They help players who are deaf or hard of hearing, play without sound or read slowly.
**Usage:** "Add a backing box and speaker names, the crowd scene is unreadable."
**Related:** accessibility, closed captions, text outline and drop shadow, dialogue box
**Plain:** Choices for how the written words of speech look and what they include.
**Simple:** Bigger letters on a dark strip, with "Guard:" in front so you know who shouted.

### menu music and ambience
**Meaning:** The looping music and background sounds of title and menu screens that set the tone before play. They need clean loops, respect for volume settings and smooth fades into gameplay.
**Usage:** "The menu track restarts every time you leave settings, keep it playing."
**Related:** audio loop, crossfade, audio mixer, title screen
**Plain:** The music and quiet sounds you hear while choosing things before the game starts.
**Simple:** Soft music in a cinema before the film: it sets the mood and fades as the show begins.

### chat window UI
**Meaning:** The in-game panel for reading and typing messages, with channels such as team and all, fading history and mute or report options. While typing, keys must not trigger game actions.
**Usage:** "Typing W in chat makes my character walk forward, block game input."
**Related:** quick chat, UI event bubbling, content moderation, input focus
**Plain:** The box where players type messages to each other during a game.
**Simple:** A group chat in the corner of the screen, with one room for your team and one for everyone.

### spectator HUD (observer interface)
**Meaning:** An interface for watching a match, showing information such as all players' health, resources, abilities and score, with camera and player switching. In live competitive play the feed is often delayed to prevent cheating.
**Usage:** "Casters need both teams' cooldowns on the observer HUD."
**Related:** spectator mode, esports, HUD, replay system
**Plain:** A special screen layout for people watching rather than playing.
**Simple:** A televised card game where viewers see everyone's hand, which the players themselves can't.

### streamer mode
**Meaning:** A setting for broadcasting that hides things such as player names, lobby codes or account details and may replace licensed music to avoid copyright claims.
**Usage:** "Streamer mode should mask the invite code, or viewers will crowd the lobby."
**Related:** chat window UI, privacy setting, licensed music, match lobby
**Plain:** A switch for people who show their game live online, so private details and risky music stay hidden.
**Simple:** Covering your address on a parcel before showing it on camera.

### touch controls layout (thumb zones)
**Meaning:** Placing virtual sticks and buttons within comfortable reach of the thumbs, away from screen edges that trigger system gestures, with large enough hit areas. Players often appreciate being able to move and resize them.
**Usage:** "The dodge button is too far up, nobody's thumb reaches it."
**Related:** virtual joystick, safe area, HUD customization, mobile game
**Plain:** Arranging on-screen buttons on a phone so your thumbs can reach them easily.
**Simple:** The light switch belongs by the door at hand height, not up near the ceiling.

### platform-specific UI
**Meaning:** Adapting menus and prompts per platform, for example larger text and focus navigation on TVs, touch targets on phones and mouse-friendly lists on PC. Consoles also require correct button icons and wording.
**Usage:** "The PC inventory grid is unusable on a phone, it needs its own layout."
**Related:** safe area, gamepad navigation, platform certification, touch controls layout
**Plain:** The same game shows differently arranged menus depending on the device.
**Simple:** A book printed in large type for reading from the sofa and in compact type for the desk.

### immediate mode GUI (Dear ImGui)
**Meaning:** A style of UI where code declares widgets again every frame and reacts to them directly. Dear ImGui is a popular C++ library of this kind for in-game debug panels and development tools.
**Usage:** "Add a slider for gravity in the ImGui debug panel."
**Related:** immediate mode vs retained mode UI, debug drawing, console command, editor scripting
**Plain:** A quick way for developers to add buttons and sliders inside a game while building it.
**Simple:** A temporary control panel with knobs for jump height and enemy speed that players never see.

### UI event bubbling (UI raycast blocking)
**Meaning:** The rules for which element gets a click or touch: the engine finds the topmost hit element, which may consume the event or pass it up to its parents. Invisible panels that block raycasts are a common cause of dead buttons.
**Usage:** "The button doesn't respond because a transparent image on top is catching the clicks."
**Related:** click-through bug, input handling, modal window, widget tree
**Plain:** The game works out which thing on screen you actually clicked and who should react.
**Simple:** A sheet of clear glass over a button: you see the button, but your finger only touches the glass.

### click-through bug
**Meaning:** A bug where a click or tap on the interface also reaches the game world behind it, for example moving the character or firing while pressing a menu button. The fix is to mark UI input as handled.
**Usage:** "Closing the map also swings the sword, classic click-through."
**Related:** UI event bubbling, modal window, input handling, raycast
**Plain:** One click does two things: it presses a button and also acts in the game behind it.
**Simple:** Tapping "close" on a popup and accidentally ordering the item underneath.

### diegetic map (in-world map item)
**Meaning:** A map that exists as an object in the game world, held by the character while the world keeps running around them. It adds immersion and risk, but needs readable scale and quick access.
**Usage:** "With the diegetic map, enemies can sneak up while you're reading it."
**Related:** diegetic interface, minimap, compass bar, immersion
**Plain:** Your character unfolds an actual map instead of the game showing a separate map screen.
**Simple:** A hiker stops to read a paper map and might not notice the cow walking up behind.

### emote wheel
**Meaning:** A radial menu opened with a held button, from which players pick a gesture, voice line or marker by pointing in a direction. Players learn positions by muscle memory, so keep them stable.
**Usage:** "Don't reorder the emote wheel after updates, people press it blind."
**Related:** quick chat, radial menu, ping system, gamepad navigation
**Plain:** A round menu that lets you wave, cheer or send a quick signal.
**Simple:** Flick the stick up to wave, right to clap, like choosing an hour on a clock face.

### quick chat (preset messages)
**Meaning:** A set of fixed phrases such as "need help" or "good game" that players send with a few inputs. The phrases can be shown in each reader's language and leave less room for abuse than free text.
**Usage:** "Map quick chat to the d-pad so console players can call for help."
**Related:** emote wheel, chat window UI, ping system, localization
**Plain:** Ready-made short messages you can send without typing.
**Simple:** Like hand signals on a building site: a few agreed messages everyone understands at once.
