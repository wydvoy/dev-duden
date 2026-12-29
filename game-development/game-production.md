# Game Production

Terms for how games are planned, built and shipped as a team.

### alpha, beta and gold (game milestones)
**Meaning:** Common game production milestones: alpha usually means feature complete and playable end to end, beta content complete and focused on bug fixing, and gold the release candidate approved for manufacturing or store submission.
**Usage:** "We hit alpha next month, so new features after that need a producer's sign-off."
**Related:** vertical slice, release candidate, certification, content lock
**Plain:** Checkpoints in making a game: alpha means every feature works roughly, beta means all content is in and being polished, gold means finished and ready to ship.
**Simple:** Like building a house: walls up, then every room furnished, then final inspection and keys handed over.

### prototype (gameplay prototype, paper prototype)
**Meaning:** A quick, throwaway build or mock-up made to test whether a mechanic or idea is fun or feasible before committing to production. Paper prototypes use cards and sketches; gameplay prototypes use greyboxed levels and placeholder art.
**Usage:** "Let's prototype the grappling hook in a greybox before anyone models the levels."
**Related:** vertical slice, greybox, game mechanics, playtesting
**Plain:** A rough, quick version of a game idea made only to find out whether it is fun or works, before spending real effort.
**Simple:** Like testing a new board game with handwritten cards before paying to print fancy ones.

### bug severity and priority (A/B/C bugs, blocker, showstopper)
**Meaning:** Classifying defects by impact, often as A, B and C classes or blocker, critical, major and minor, and separately by fix priority. Release gates usually require zero open blockers or A bugs before submission.
**Usage:** "It's an A bug: the save corrupts on the second boss, so it blocks the certification build."
**Related:** bug report (defect report, issue), bug lifecycle, crash triage, alpha, beta and gold
**Plain:** Sorting game bugs by how bad they are, from game-breaking to cosmetic, and deciding which must be fixed before release.
**Simple:** A mechanic fixes the brakes before a squeaky door, and the car won't leave the garage until the brakes work.

### crunch (crunch time)
**Meaning:** Sustained mandatory or expected overtime, often weeks or months, to hit a milestone or launch date. Widely seen as harmful to health, quality and staff retention, and a long-running issue in the games industry.
**Usage:** "If the plan only works with crunch, the scope is wrong, so cut features now."
**Related:** alpha, beta and gold, scope creep, burnout
**Plain:** Long stretches where a team is pushed to work extra hours, often nights and weekends, to finish a game by a deadline. It wears people out.
**Simple:** Cramming every night for weeks before exams, then feeling exhausted and making careless mistakes.

### Early Access release (paid early access game)
**Meaning:** Selling an unfinished game publicly while development continues, using player feedback and revenue to shape it before a full 1.0 release. Stores label such games so buyers know features and stability may change.
**Usage:** "We'll go into Early Access with three biomes and add the rest based on what players ask for."
**Related:** live service, roadmap, vertical slice, patching and updates
**Plain:** Buying a game before it's finished, playing it while the makers keep building it, and helping shape it with your feedback.
**Simple:** Eating at a restaurant during soft opening, when the menu is still changing based on what guests say.

### game jam
**Meaning:** A time-limited event, commonly 48 or 72 hours, where people or small teams build a game from scratch, usually around a theme announced at the start. Used for learning, prototyping and team-building.
**Usage:** "That mechanic started as a game jam entry, so the code needs a rewrite before production."
**Related:** prototype, vertical slice, scope
**Plain:** An event where people make a whole small game in a weekend or so, often around a surprise theme.
**Simple:** A bake-off where everyone gets a secret ingredient and two hours to make a cake.

### pre-production phase (game pre-production)
**Meaning:** The project phase after concept and before full production, where a small team prototypes core mechanics, proves the tools and pipeline, sets scope and budget, and often builds a vertical slice.
**Usage:** "Keep the team small in pre-production until the vertical slice proves the combat is fun."
**Related:** prototype, vertical slice, alpha, beta and gold, production
**Plain:** The planning and testing stage of making a game, before the big team joins, used to prove the idea works and plan the work.
**Simple:** Building a test kitchen and trying recipes before opening a restaurant.

### AAA, AA and indie games (game budget tiers)
**Meaning:** Informal industry tiers by budget and scale: AAA games are big-budget productions from large studios and publishers, AA sits in the middle, and indie games come from small, often self-funded teams; the labels describe scope, not quality.
**Usage:** "With twelve people we're AA at best, so drop the open world and the motion-capture shoot."
**Related:** publisher and developer (publishing deal), scope creep (feature creep), game production, live service
**Plain:** Labels for how big and expensive a game is to make: very large studio games, middle-sized ones, and small independent ones.
**Simple:** Like a blockbuster film, a mid-budget film and a short film made by friends.

### scope creep (feature creep)
**Meaning:** The uncontrolled growth of a project's features or content beyond the original plan, without matching time or staff, a leading cause of delays, crunch and cancelled games.
**Usage:** "Fishing minigame, pets, now housing; that's scope creep, park it for post-launch."
**Related:** vertical slice, crunch, prioritization, milestone
**Plain:** When a project keeps adding new ideas and features beyond what was planned, until it takes far longer than expected.
**Simple:** Like a kitchen renovation that keeps adding new cupboards until the budget runs out.

### repro steps and repro rate (reproduction steps)
**Meaning:** The exact sequence of actions that makes a bug happen, written in a bug report, and the fraction of attempts in which it actually occurs, such as 3 out of 10, which guides priority and how a fix is verified.
**Usage:** "Repro rate is 2 in 20; attach a save right before the cutscene so engineering can retry quickly."
**Related:** bug report (defect report, issue), in-game bug reporter (bug capture tool), QA (quality assurance), deterministic reproduction
**Plain:** The list of steps to make a problem happen again, plus how often it happens when you try.
**Simple:** Like telling a mechanic 'the squeak happens when I brake going downhill, about half the time.'

### publisher and developer (publishing deal)
**Meaning:** In games, the developer is the studio that makes the game, while the publisher funds, markets and distributes it, often under a publishing deal that trades advances against revenue share and milestone approvals.
**Usage:** "The publishing deal pays on milestone delivery, so slipping the beta delays our payroll."
**Related:** milestone, indie games (game budget tiers), greenlight (greenlight gate, pitch), recoupment
**Plain:** The developer is the team that makes the game; the publisher pays for it, advertises it and gets it into stores.
**Simple:** Like an author who writes a book and the publishing house that pays, prints and sells it.

### first playable (first playable milestone)
**Meaning:** An early production milestone where the core gameplay loop is playable end to end for the first time, usually with placeholder art, proving the game's main mechanics work before scaling up content.
**Usage:** "First playable is due in March: one level, greybox art, but you can win and lose."
**Related:** prototype (gameplay prototype, paper prototype), vertical slice, game milestones (alpha, beta, gold), blockout (greybox, whitebox)
**Plain:** The first point in development when you can actually play the main part of the game from start to finish, even if it looks rough.
**Simple:** Like the first test drive of a car with no paint or seats, just to see if it runs.

### greenlight (greenlight gate, pitch)
**Meaning:** An approval checkpoint where leadership or a publisher reviews a pitch, prototype or vertical slice and decides whether to fund the project into its next phase, such as pre-production or full production.
**Usage:** "If the vertical slice lands, we get greenlight for full production and twenty more hires."
**Related:** vertical slice, publisher and developer (publishing deal), first playable (first playable milestone), milestone
**Plain:** The moment when the people with the money approve a game idea to continue to its next, bigger stage of development.
**Simple:** Like a TV pilot episode: if the network likes it, the full series gets made.

### feature complete and content complete (FC, CC)
**Meaning:** Production milestones: feature complete means every planned system and mechanic is implemented, even if rough; content complete means all levels, assets, dialogue and other content are in the build. After each, work shifts from adding to finishing and fixing.
**Usage:** "We're feature complete, so the new crafting idea goes on the post-launch list."
**Related:** alpha, beta and gold, content lock, code freeze, vertical slice
**Plain:** Two checkpoints in making a game: first every feature is built, then every level, picture and line of text is in. After that the team only polishes.
**Simple:** Like a house where all rooms are built first, then later all the furniture is moved in.

### zero bug release (ZBR, zero bug bounce)
**Meaning:** The milestone where the count of open bugs that must be fixed before shipping first reaches zero. Teams track whether it stays there; new finds make it bounce back up until the build stabilises near release.
**Usage:** "We hit zero bug bounce on Tuesday, but two crash reports came in overnight."
**Related:** alpha, beta and gold, release candidate, known shippable, bug triage
**Plain:** The moment when there are no remaining serious bugs that would stop the game from shipping, even if new ones may still appear.
**Simple:** Like clearing every must-fix item on a home inspection list, then hoping the inspector doesn't find another.

### game postmortem (project postmortem)
**Meaning:** A retrospective written or held after a game ships, reviewing what went right and wrong across design, production, technology and business. Unlike an incident postmortem it covers the whole project and feeds lessons into the next one.
**Usage:** "Put the crunch in the asset pipeline into the postmortem so we fix it next project."
**Related:** postmortem, retrospective, crunch, milestone
**Plain:** After a game is released, the team looks back at the whole project and writes down what worked well and what went badly.
**Simple:** Like a sports team watching the season's highlights and mistakes before training for next year.

### technical design document (TDD, tech design doc)
**Meaning:** A document describing how a game's systems will be built: architecture, engine choices, data formats, tools, pipelines, budgets and technical risks. It complements the game design document, which says what the game is.
**Usage:** "Before we prototype streaming, write up the approach in the technical design document."
**Related:** game design document (GDD), architecture decision record, technical debt, one-pager
**Plain:** A written plan explaining how programmers will build the game's systems, which tools they'll use and what could go wrong.
**Simple:** Like the builder's wiring and plumbing plans, alongside the architect's drawings of how the house should look.

### game producer (producer)
**Meaning:** The role that keeps a game project on track: planning schedules and milestones, managing scope, coordinating disciplines and external partners, removing blockers and tracking risks. Producers protect the team's ability to ship rather than owning the creative vision.
**Usage:** "Ask the producer whether the boss fight still fits in this milestone."
**Related:** project manager, scope creep, milestone, creative director
**Plain:** The person on a game team who organizes the plan, the deadlines and who does what, so the game actually gets finished.
**Simple:** Like a film producer making sure the cast, crew, budget and shooting days all line up.

### creative director and game director
**Meaning:** Senior leadership roles that own a game's vision. The creative director sets the overall tone, story and style; the game director owns how the game plays and makes final calls on design and feature trade-offs. Studios split or merge these differently.
**Usage:** "The game director cut the stealth section because it broke the pacing."
**Related:** game producer, game design document (GDD), lead designer, pillars
**Plain:** The leaders who decide what the game should feel like and make the final calls when the team disagrees about it.
**Simple:** Like a head chef who decides the menu's style and approves every dish before it goes out.

### cut content
**Meaning:** Features, levels, characters or assets removed from a game before release, usually for time, budget, quality or pacing reasons. Remnants often stay in the shipped files and are later found by players and dataminers.
**Usage:** "That desert level is cut content now; strip its assets from the shipping build."
**Related:** scope creep, feature complete and content complete, content lock, datamining
**Plain:** Parts of a game that were made, or started, but removed before the game came out.
**Simple:** Like scenes filmed for a movie that end up on the cutting-room floor.

### QA tester (game tester)
**Meaning:** A quality assurance role that plays builds to find, reproduce and report defects with clear steps, severity and evidence, and verifies fixes. Work includes structured test passes, regression checks and certification compliance, not just free play.
**Usage:** "Get a QA tester to repro the crash on a retail kit before we escalate."
**Related:** QA (quality assurance), test plan, bug report, regression testing
**Plain:** A person who plays unfinished versions of a game to find problems and writes clear reports so developers can fix them.
**Simple:** Like a car test driver who deliberately tries every switch and bump, then lists what rattles.

### test plan and test cases (game QA)
**Meaning:** A test plan defines what QA will cover for a build or feature, how, and with what priority; test cases are the individual steps with expected results. Together they give repeatable coverage and show what has and hasn't been tested.
**Usage:** "Add test cases for controller disconnect to the multiplayer test plan."
**Related:** QA tester, test case design, regression testing, certification test case
**Plain:** A written list of what testers will check in a game, with step-by-step checks and the result each one should give.
**Simple:** Like a pilot's preflight checklist: each item says what to check and what 'okay' looks like.

### progression blocker (blocker bug)
**Meaning:** A bug that prevents the player from advancing, such as a door that won't open, a quest that won't complete or a missing trigger. Usually rated top severity because no workaround exists in normal play.
**Usage:** "The elevator not arriving is a progression blocker; it goes ahead of every visual bug."
**Related:** severity, stuck spot, soft lock, bug triage
**Plain:** A bug that stops a player from moving forward in the game at all, so they can't finish it.
**Simple:** Like a locked door on the only road out of town with no key anywhere.

### stuck spot (stuck point)
**Meaning:** A place in a level where the player or an NPC can become trapped by geometry or collision, unable to move or escape without reloading. Found by testers hugging walls and jumping into corners, and fixed with collision blockers or geometry edits.
**Usage:** "There's a stuck spot behind the crates; add a blocking volume."
**Related:** collision mesh, progression blocker, soft lock, navigation mesh
**Plain:** A spot in a game world where your character gets trapped between objects and can't move out.
**Simple:** Like a shopping trolley wedged between two posts that won't roll forward or back.

### playthrough (full playthrough)
**Meaning:** Playing a game or build from start to finish, for testing, timing or review. Full playthroughs catch issues that isolated tests miss, such as broken progression, save problems, pacing and difficulty spikes.
**Usage:** "Do a full playthrough on the release candidate with a fresh save."
**Related:** playtesting, progression blocker, speedrun, QA tester
**Plain:** Playing a game all the way from the beginning to the end.
**Simple:** Like reading a book cover to cover instead of skimming a few chapters.

### focus testing (focus group)
**Meaning:** Structured play sessions with recruited players from the target audience, followed by surveys or group discussion, to gauge appeal, understanding and preferences. Focus tests collect opinions, while usability tests observe behaviour.
**Usage:** "Focus testing said the art reads too childish for the core audience."
**Related:** playtesting, games user research, A/B test, target audience
**Plain:** Inviting typical players to try a game and asking what they liked, disliked and understood.
**Simple:** Like a bakery letting a group of regulars taste a new cake and asking for honest opinions.

### games user research (GUR, game usability testing)
**Meaning:** A discipline that studies how players actually experience a game, using observed play sessions, think-aloud, surveys, telemetry and biometrics to find usability problems and check whether design intent lands.
**Usage:** "User research showed nobody found the map key, so we're adding a prompt."
**Related:** playtesting, focus testing, telemetry, first-time user experience (FTUE)
**Plain:** Researchers watch real players and measure their reactions to find where a game confuses or frustrates them.
**Simple:** Like watching someone use a new kitchen to see which cupboards they open by mistake.

### closed beta and open beta
**Meaning:** Pre-release test phases. A closed beta limits access by invite, key or sign-up for controlled feedback and confidentiality; an open beta lets anyone play, testing scale, matchmaking and servers, and often doubles as marketing.
**Usage:** "Closed beta is for balance feedback; open beta is where we find out if login survives."
**Related:** alpha, beta and gold, early access, server stress test, telemetry
**Plain:** Test versions of a game before launch: first only invited players get in, later anyone can join.
**Simple:** Like a restaurant's soft opening for friends, then an opening weekend open to everyone.

### server stress test (server slam, technical test)
**Meaning:** A time-limited public test where many players are invited at once to load-test backend services such as login, matchmaking and databases before launch. Gameplay feedback is secondary; the goal is finding capacity limits and failure modes.
**Usage:** "The server slam peaked at 300k concurrents before the queue service fell over."
**Related:** stress testing, closed beta and open beta, load testing, matchmaking
**Plain:** A short public test where lots of players join at the same time to see whether the game's servers cope.
**Simple:** Like inviting the whole neighbourhood over to check whether the new bridge holds the crowd.

### localization QA (LQA, linguistic testing)
**Meaning:** Testing translated versions of a game in context: checking text for translation errors, truncation and overflow, missing strings, font and character support, culturally wrong content and voice-subtitle mismatches.
**Usage:** "LQA flagged German button labels overflowing on the settings screen."
**Related:** localization pipeline, pseudo-localization, QA tester, subtitle and caption systems
**Plain:** Checking each translated version of a game while playing it, to catch mistranslations, cut-off text and missing words.
**Simple:** Like a native speaker proofreading a translated menu printed on the actual menu card.

### debug cheats (god mode, noclip, level select)
**Meaning:** Developer-only commands that bypass normal play to speed up testing: invincibility, flying through walls, jumping to any level, spawning items or setting game state. They are stripped or disabled in retail builds.
**Usage:** "Use noclip to get to the checkpoint, then turn god mode off and test the fight."
**Related:** debug console, cheat code policy, build configurations, QA tester
**Plain:** Secret shortcuts developers use while making a game, like being unbeatable or walking through walls, to test things quickly.
**Simple:** Like a builder's master key that opens every door in a building under construction.

### modding and mod support
**Meaning:** Modding is players changing or extending a game with new content, rules or tools. Mod support means the developer helps by exposing data formats, scripting, editors, load order handling and distribution, often extending a game's lifespan.
**Usage:** "If we ship mod support, keep the item data in plain text files."
**Related:** mod compatibility surface, user-generated content (UGC), scripting language, workshop
**Plain:** Players creating their own add-ons and changes for a game, and the official tools a developer provides to make that easier.
**Simple:** Like a toy kit that comes with spare parts and instructions so children can build their own designs.

### concept phase (ideation, conception)
**Meaning:** The earliest phase of game development, where a small team explores ideas, target audience, pillars and reference material and produces pitches or prototypes before pre-production commits budget.
**Usage:** "We're still in concept phase, so throw away anything that isn't proving the hook."
**Related:** pre-production, one-pager, prototype, game pillars
**Plain:** The very first stage of making a game, when the team brainstorms and tries ideas before deciding what to build.
**Simple:** Like sketching many floor plans on napkins before hiring anyone to build a house.

### content lock (asset lock)
**Meaning:** A production point after which no new levels, assets or text may be added, only fixes. It stabilises builds for testing and gives localization, voice recording and certification a fixed set of content.
**Usage:** "Content lock is Friday; after that, no new strings or the translators can't finish."
**Related:** feature complete and content complete, code freeze, string freeze, alpha, beta and gold
**Plain:** A deadline after which nothing new can be put into the game, only mistakes fixed.
**Simple:** Like a print deadline for a magazine: after it, articles can be corrected but not added.

### one-page design (one-pager)
**Meaning:** A single-page summary of a game, feature or level that captures its goal, core mechanics, player experience and key visuals. It aligns a team quickly and is easier to keep current than a full design document.
**Usage:** "Before the meeting, write a one-pager for the grappling hook."
**Related:** game design document (GDD), technical design document (TDD), concept phase, pitch
**Plain:** A short one-page description of a game or feature so everyone quickly understands the idea.
**Simple:** Like the back cover of a book: enough to know what it's about without reading it.

### horizontal slice
**Meaning:** A build containing every major system or the whole game flow at rough, placeholder quality, used to prove structure, scope and connections. It contrasts with a vertical slice, which brings a small section to final quality.
**Usage:** "The horizontal slice shows all twelve levels as greybox, start to credits."
**Related:** vertical slice, greyboxing, prototype, milestone
**Plain:** A rough version of the whole game, with every part present but unpolished, to check that it all fits together.
**Simple:** Like a pencil sketch of an entire painting before colouring any part of it.

### exploratory testing (ad hoc testing)
**Meaning:** Unscripted testing where testers use their knowledge and curiosity to probe a game freely, designing tests as they go. It finds unexpected bugs and odd interactions that scripted test cases miss.
**Usage:** "Give the team an afternoon of exploratory testing on the new physics before we write cases."
**Related:** test plan and test cases, bug bash, QA tester, edge case
**Plain:** Testers play around freely, trying unusual things to see what breaks, instead of following a fixed list.
**Simple:** Like poking around a new phone's settings to see what happens, rather than reading the manual.

### bug bash
**Meaning:** A scheduled session where much of the team, not just QA, plays a build together to find as many bugs as possible, often focused on a feature and sometimes with prizes. Reports are triaged afterwards.
**Usage:** "Friday's bug bash is on the co-op mode; everyone grab a kit."
**Related:** exploratory testing, QA tester, playtesting, bug triage
**Plain:** An event where the whole team stops normal work to play the game and hunt for bugs together.
**Simple:** Like a family spending an afternoon searching the house for everything that needs fixing before guests arrive.

### won't fix and known shippable
**Meaning:** Bug resolutions for defects a team decides not to fix before release. Won't fix closes the bug as not worth changing; known shippable marks a minor issue accepted for launch, often to be patched later.
**Usage:** "Mark the flickering puddle as known shippable; it's not worth risking the renderer now."
**Related:** bug triage, severity, zero bug release, technical debt
**Plain:** Labels a team gives to bugs it has decided to leave in the game, either for good or until a later update.
**Simple:** Like moving into a new flat with a squeaky door you decide to live with for now.

### gameplay programmer
**Meaning:** The programmer who implements what the player does and feels: movement, combat, abilities, cameras and interactions, together with designers. The code changes often, so tunable values and fast iteration matter more than perfect architecture.
**Usage:** "Pair the gameplay programmer with the designer for a day; the jump will be right by evening."
**Related:** game feel, tuning knobs, engine programmer, player verbs
**Plain:** The person who writes the code for what happens when you press a button in a game.
**Simple:** Like a toy maker who keeps bending the spring until the frog jumps just right.

### engine and tools programmer (engine programmer, tools programmer)
**Meaning:** Engine programmers build the underlying systems such as rendering, memory, streaming and platform support, while tools programmers build editors and pipelines for the team. Both have the other developers as their users.
**Usage:** "The tools programmer saved each artist twenty minutes a day with one import button."
**Related:** game engine, asset pipeline, gameplay programmer, technical artist
**Plain:** Programmers who build the machinery behind a game and the tools colleagues use to make it.
**Simple:** One builds the kitchen, one sharpens the knives, and the others can finally cook.

### systems designer and economy designer (numbers designer)
**Meaning:** Designers who create the rules and numbers behind a game, such as combat, progression, crafting, rewards and prices, and test how they interact. Spreadsheets and simulations are as much their tools as the editor.
**Usage:** "Ask the systems designer whether the new sword breaks the upgrade curve before we ship it."
**Related:** balance spreadsheet, core loop, damage formula, virtual currency sinks and faucets
**Plain:** People who design the rules, numbers and rewards that hold a game together.
**Simple:** Like whoever invents a board game's prices and dice rules, instead of drawing the board.

### compatibility testing (hardware matrix testing)
**Meaning:** Running a game on a chosen range of graphics cards, drivers, operating systems, screens and controllers to find problems limited to certain setups. The selection is based on what players really own.
**Usage:** "It only crashes on one laptop GPU; add that model to the compatibility matrix."
**Related:** device tiers / hardware tiers, test plan and test cases, QA tester, crash reporting
**Plain:** Trying a game on many different computers and devices to see where it breaks.
**Simple:** Like trying a new key in every door of the building, not just in your own.

### monkey testing (random input testing)
**Meaning:** Automatically sending random inputs to a game for hours to provoke crashes, soft locks and leaks that planned tests miss. Recording the random seed or the inputs is vital, or a found crash cannot be repeated.
**Usage:** "The monkey test found a crash after six hours of opening and closing the map."
**Related:** soak test, automated gameplay testing, fuzzing, exploratory testing
**Plain:** Letting a program press random buttons to see whether the game falls over.
**Simple:** Like handing the remote control to a toddler: if it survives the afternoon, it's robust.

### performance test run (automated flythrough, perf test)
**Meaning:** An automated trip through a level along fixed paths or positions that records frame time and memory for every build. Comparing the results shows which change made the game slower.
**Usage:** "The nightly perf run shows the market dropped three milliseconds since Tuesday's build."
**Related:** frame budget, build farm / CI for games, regression test, rail camera
**Plain:** A robot tour through the game that measures how smoothly each place runs.
**Simple:** Like driving the same test route every night and noting the fuel used, so a leak shows at once.

### playtest survey (post-playtest questionnaire)
**Meaning:** A short set of questions given after a play session, mixing ratings with open answers. It captures feelings and memory, but should be compared with what observers saw, because players often misjudge why they struggled.
**Usage:** "Eighty percent say it was easy in the survey, but the recordings show them stuck for ten minutes."
**Related:** playtesting, games user research, focus testing, play heatmap
**Plain:** Questions players answer after trying a game, to learn how it felt.
**Simple:** Like asking guests about dinner while also checking what they left on their plates.

### kill your darlings (cutting features)
**Meaning:** The advice to remove ideas one loves when they do not serve the game. In production it is a scope decision: a cut made early is cheap, while a cut near release wastes art, code and testing.
**Usage:** "The boat level is beautiful and nobody finishes it; time to kill our darlings."
**Related:** scope creep, cut content, design pillars, focus testing
**Plain:** Being willing to throw away your favourite idea if the whole gets better without it.
**Simple:** Like taking your cleverest joke out of a wedding speech because it stops the story dead.

### asset list (asset tracker, content list)
**Meaning:** A table of everything a game needs, such as models, sounds, animations and texts, with owner, status, priority and estimate. It turns a vague vision into countable work and exposes impossible scope early.
**Usage:** "The asset list says 240 props and one prop artist, so let's cut before we start."
**Related:** asset pipeline, outsourcing, art budget, game producer
**Plain:** A list of every picture, sound and model that a game needs, and who is making it.
**Simple:** Like the shopping list for a feast: writing it down is when you notice the oven is too small.

### work for hire (contract development)
**Meaning:** An arrangement in which a studio builds a game or part of one for a client for a fee, while the client normally owns the result. It pays the bills with low risk, but brings little or no share of later success.
**Usage:** "Work for hire keeps the lights on this year, but we want our own IP next."
**Related:** publisher and developer, outsourcing, milestone payment, intellectual property
**Plain:** Making a game for someone else for a fixed payment, while they keep the rights.
**Simple:** Like painting a house for money: you get paid, but you don't get to live in it.
