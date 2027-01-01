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

### production phase (full production)
**Meaning:** The main stage of a project, after pre-production has proven the design, when the full team builds levels, assets and features to plan. It is usually the longest and most expensive stage, so late changes of direction cost the most here.
**Usage:** "We can't still be debating the combat system, we're in full production."
**Related:** pre-production phase (game pre-production), post-production, vertical slice
**Plain:** The long middle stretch where most of the game actually gets built.
**Simple:** Building a house after the plans are approved: now the walls go up, and moving a room is expensive.

### post-production
**Meaning:** The stage after content and features are essentially in, spent on fixing bugs, balancing, optimizing, certification and release preparation. New features are meant to stop, because each one adds risk close to shipping.
**Usage:** "That idea is great, but we're in post-production, put it on the update list."
**Related:** production phase (full production), code freeze (feature freeze), release candidate (RC)
**Plain:** The finishing stage, when the game is built and the team polishes it and fixes problems before release.
**Simple:** Proofreading a finished book: you correct mistakes, but you don't add a new chapter.

### milestone
**Meaning:** A dated checkpoint with a defined state of the game, such as a playable level or all features in. Publishers often review milestones before releasing payment, so what counts as met is written down in advance.
**Usage:** "The milestone is Friday and the publisher expects the second biome to be playable end to end."
**Related:** alpha, beta and gold (game milestones), acceptance criteria (definition of done), roadmap
**Plain:** An agreed date by which certain parts of the game must be working.
**Simple:** On a long hike, agreeing to reach the lake by noon tells everyone whether you're on track.

### vertical slice
**Meaning:** A short, polished section of the game that includes all the main systems and art at intended final quality. It shows that the team can build the whole thing, and gives a basis for estimates and funding decisions.
**Usage:** "The publisher won't sign until they've played a vertical slice."
**Related:** horizontal slice, prototype (gameplay prototype, paper prototype), pre-production phase (game pre-production)
**Plain:** One small piece of the game made to finished quality, to show what the full game will be like.
**Simple:** Baking one complete slice of a layer cake, with every layer and the icing, before ordering the whole wedding cake.

### minimum viable product (MVP game)
**Meaning:** The smallest version of a game that real players can meaningfully play and judge: the core loop with only what it needs. It is used to learn whether the idea holds attention before building more content.
**Usage:** "MVP is one arena, three enemies and a score, no shop yet."
**Related:** core loop, prototype (gameplay prototype, paper prototype), proof of concept
**Plain:** The simplest playable version that is enough to find out whether people like the game.
**Simple:** Selling just one flavor of lemonade first to see if anyone stops at your stand.

### nightly build
**Meaning:** A build produced automatically from the latest committed code and assets, usually overnight, so the team and testers have a fresh version each morning. A failed one points to changes from the previous day.
**Usage:** "The nightly failed on a missing texture reference, who touched the forest level yesterday?"
**Related:** build number (version number), smoke test (sanity check), continuous integration
**Plain:** A new copy of the game that a computer puts together every night from everyone's latest work.
**Simple:** A bakery that bakes overnight, so there's fresh bread to taste and check each morning.

### release candidate (RC)
**Meaning:** A build believed good enough to ship, which becomes the release unless testing finds a serious problem. Only fixes for such problems go in, and each one produces a new candidate that is tested again.
**Usage:** "RC2 has a save corruption issue, so we're cutting RC3 tonight."
**Related:** gold master, code freeze (feature freeze), regression (regression testing)
**Plain:** A version that could be the final one if nobody finds a serious fault in it.
**Simple:** The dress rehearsal in full costume: if nothing goes badly wrong, this is the show the audience gets.

### gold master
**Meaning:** The final approved build sent off for manufacturing or store release. The name comes from the master disc used for copying. Reaching "gold" doesn't end the work, since day one and later patches are common.
**Usage:** "We went gold on Monday, and everything still open goes into the day one patch."
**Related:** release candidate (RC), alpha, beta and gold (game milestones), certification
**Plain:** The finished version of the game that gets copied and sold.
**Simple:** The final signed-off proof that the printer uses to print every copy of a book.

### code freeze (feature freeze)
**Meaning:** A point after which no new features or unapproved changes enter the build, only fixes that have been reviewed. A feature freeze stops new functionality, while a code freeze is stricter and limits changes to code at all.
**Usage:** "Feature freeze is Thursday, anything not merged by then waits for the next update."
**Related:** string freeze (text lock), content lock (asset lock), release candidate (RC)
**Plain:** A deadline after which the team stops adding things and only fixes problems.
**Simple:** Once the guests are on their way you stop trying new dishes and only rescue what's already cooking.

### bug (game bug)
**Meaning:** Behavior that differs from what the game is meant to do, from clipping through walls to lost saves. A useful report states what happened, what was expected, steps to reproduce, the build number and a screenshot or video.
**Usage:** "File it as a bug with the build number and a clip, I can't fix what I can't reproduce."
**Related:** repro steps and repro rate (reproduction steps), bug severity and priority (A/B/C bugs, blocker, showstopper), bug tracker (issue tracker)
**Plain:** A mistake in the game that makes it act in a way nobody intended.
**Simple:** A vending machine that takes your coin and gives the wrong snack has a fault in how it works.

### bug triage
**Meaning:** A regular review where leads sort new bug reports, set severity and priority, assign owners and decide what will not be fixed. Near release the bar for fixing rises, since every change can break something else.
**Usage:** "Bring it to triage, I'm not sure a rare UI overlap is worth touching this late."
**Related:** bug severity and priority (A/B/C bugs, blocker, showstopper), won't fix and known shippable, zero bug release (ZBR, zero bug bounce)
**Plain:** A meeting to decide which problems to fix first, which later and which not at all.
**Simple:** A busy emergency room sees the broken leg before the scraped knee.

### regression (regression testing)
**Meaning:** A defect in something that used to work, introduced by a later change. Regression testing reruns checks on existing features and previously fixed bugs, by hand or automatically, especially before a release.
**Usage:** "Double jump is broken again, that's a regression from yesterday's movement refactor."
**Related:** smoke test (sanity check), test plan and test cases (game QA), nightly build
**Plain:** Something that worked before stops working after a change.
**Simple:** You fix the dripping tap, and then notice the shower, which was fine, has lost its hot water.

### bug tracker (issue tracker)
**Meaning:** A tool that records each bug or task with a description, status, owner, priority and history. It is the team's shared view of what is broken, being fixed or waiting for verification.
**Usage:** "If it's not in the tracker it doesn't exist, please don't just mention it in chat."
**Related:** bug triage, backlog (production backlog), repro steps and repro rate (reproduction steps)
**Plain:** A shared list of problems, showing who is working on each one and whether it's fixed.
**Simple:** A repair shop's job board, where every car has a card saying what's wrong and who has it.

### smoke test (sanity check)
**Meaning:** A short check that a new build starts and its basic paths work, such as reaching the menu, loading a level and saving. It runs before deeper testing so nobody wastes time on a broken build.
**Usage:** "Smoke test failed, the build crashes on the title screen, don't send it to QA."
**Related:** nightly build, regression (regression testing), test plan and test cases (game QA)
**Plain:** A quick first look to make sure the new version isn't completely broken.
**Simple:** Turning the key to see that the car starts before planning a long test drive.

### edge case
**Meaning:** An unusual situation at the limits of what the game expects, such as pausing during a death, a full inventory receiving a quest item or a controller unplugged mid-save. Testers hunt them because normal play rarely covers them.
**Usage:** "Edge case: what if the boss dies on the same frame as the player?"
**Related:** exploratory testing (ad hoc testing), progression blocker (blocker bug), monkey testing (random input testing)
**Plain:** A rare or odd situation that the makers may not have thought about.
**Simple:** A ticket machine works fine until someone pays with forty small coins at once.

### crash
**Meaning:** The game stops unexpectedly or freezes beyond recovery. Fixing it relies on the log, call stack or crash dump, the build number and matching debug symbols, and games often collect these automatically with the player's consent.
**Usage:** "Grab the crash dump and log before restarting, otherwise we have nothing to go on."
**Related:** crash reporting, call stack, repro steps and repro rate (reproduction steps)
**Plain:** The game suddenly closes or locks up.
**Simple:** A record player that stops mid-song: to repair it you want to know exactly what it was doing when it stopped.

### acceptance criteria (definition of done)
**Meaning:** Concrete, checkable conditions a feature or asset must meet before it counts as finished, such as working with a gamepad, having sound and holding the frame rate. A definition of done applies the same baseline to all work.
**Usage:** "The inventory isn't done, the acceptance criteria say it has to work without a mouse."
**Related:** user story (feature ticket), milestone, test plan and test cases (game QA)
**Plain:** A checklist that says when a piece of work is really finished.
**Simple:** A room counts as painted only when two coats are on, the edges are clean and the covers are gone.

### user story (feature ticket)
**Meaning:** A short description of a feature from the player's point of view, what they want to do and why, which the team discusses and breaks into tasks. It keeps attention on the experience rather than the implementation.
**Usage:** "The ticket says players want to compare two weapons without leaving the shop."
**Related:** acceptance criteria (definition of done), backlog (production backlog), agile sprint (sprint planning)
**Plain:** One or two sentences saying what a player should be able to do and why.
**Simple:** A note on the fridge: "I want to see what's for dinner so I can shop on the way home."

### agile sprint (sprint planning)
**Meaning:** A fixed period, commonly one to four weeks, in which a team commits to a set of tasks chosen in sprint planning and ends with a playable result to review. Unfinished work goes back to be reprioritized.
**Usage:** "Don't add it mid-sprint, bring it to planning on Monday."
**Related:** Scrum and Kanban in studios, backlog (production backlog), iteration loop (design iteration)
**Plain:** A short block of time with an agreed to-do list, after which the team looks at what got done.
**Simple:** Deciding on Sunday which chores fit into this week, then checking next Sunday how it went.

### Scrum and Kanban in studios
**Meaning:** Two common ways to organize work. Scrum uses fixed sprints with planning and review, while Kanban moves tasks across a board with limits on work in progress. Studios often mix them, for example Kanban for art and bug fixing.
**Usage:** "Features run in sprints, but live bugs go on a Kanban board because you can't plan them."
**Related:** agile sprint (sprint planning), backlog (production backlog), waterfall planning
**Plain:** Two methods teams use to decide what to work on and to see how it's going.
**Simple:** One is planning a week of meals in advance, the other is cooking each order as it arrives, a few pans at a time.

### waterfall planning
**Meaning:** Planning a project as fixed phases done one after another, such as design, build, then test. It suits well-understood, contract-bound work, but games often need to change direction after playtests, which it handles poorly.
**Usage:** "Waterfall works for the port, but not for a new mechanic we haven't proven."
**Related:** iteration loop (design iteration), Scrum and Kanban in studios, roadmap
**Plain:** Doing each stage of a project completely before starting the next one.
**Simple:** Writing a whole recipe book and printing it before anyone has tasted a single dish.

### roadmap
**Meaning:** A high-level view of planned features, content and releases in rough order and timeframes. Public ones set player expectations, especially in Early Access and live games, so they are usually kept less precise than internal plans.
**Usage:** "Don't put co-op on the public roadmap until we know we can ship it."
**Related:** milestone, Early Access release (paid early access game), backlog (production backlog)
**Plain:** A rough plan showing what is coming and in which order.
**Simple:** A road trip sketch listing the towns you hope to pass, without exact arrival times.

### schedule and time estimation (padding)
**Meaning:** Predicting how long tasks take and arranging them on a calendar. Estimates for untried work are often far too low, so teams add buffer for bugs, rework, absence and integration, and revise as they learn.
**Usage:** "You said two days for the dialogue system, let's plan a week and be happy if it's less."
**Related:** risk list (risk register), milestone, scope creep (feature creep), dependency (blocked task)
**Plain:** Guessing how long the work will take and leaving extra time for surprises.
**Simple:** The drive takes an hour with empty roads, so you leave an hour and a half before for your flight check-in.

### burn rate (runway)
**Meaning:** Burn rate is what a studio spends each month, mostly on salaries. Runway is how many months its money lasts at that rate. Both decide how much scope is affordable and when new funding must be in place.
**Usage:** "At our burn rate we have nine months of runway, and the game needs twelve."
**Related:** game budget, publisher and developer (publishing deal), scope creep (feature creep)
**Plain:** How fast the money is being spent, and how long until it runs out.
**Simple:** With 100 liters in a tank and 10 used each day, you have ten days before you're dry.

### game budget
**Meaning:** The planned total cost of making and releasing a game: people, contractors, tools, licenses, testing, localization, marketing and post-launch support. Team size times months usually dominates, and marketing is easy to underestimate.
**Usage:** "There's nothing left in the budget for localization because we didn't plan it at the start."
**Related:** burn rate (runway), AAA, AA and indie games (game budget tiers), publisher and developer (publishing deal)
**Plain:** All the money set aside to build the game, tell people about it and look after it afterwards.
**Simple:** Planning a wedding: food and venue are obvious, but forget the invitations and photos and you'll come up short.

### risk list (risk register)
**Meaning:** A maintained list of things that could derail the project, each with likelihood, impact, an owner and a plan to reduce it. Reviewing it often pushes the team to test the scariest unknowns early.
**Usage:** "Online co-op is top of the risk list, so we prototype netcode before any content."
**Related:** schedule and time estimation (padding), proof of concept, kill criteria (project cancellation)
**Plain:** A written list of what might go wrong and what the team will do about it.
**Simple:** Before a picnic you note that it might rain, so you decide in advance which shelter to use.

### dependency (blocked task)
**Meaning:** A link where one piece of work can't start or finish until another is done, such as animation waiting on a final rig. Spotting these early lets producers reorder work or use placeholders so nobody sits idle.
**Usage:** "I'm blocked on the rig, can you give me a temporary skeleton so I can start the attacks?"
**Related:** schedule and time estimation (padding), game producer (producer), risk list (risk register)
**Plain:** One job has to wait for another job to be finished first.
**Simple:** You can't hang pictures until the walls are up.

### outsourced QA (external testing studio)
**Meaning:** Hiring a specialist company to test the game, for extra testers, many hardware setups, languages or certification checks. It works best with clear builds, a test plan and a named contact who answers questions quickly.
**Usage:** "The external QA team starts Monday, send them the build and the known issues list so they don't refile them."
**Related:** QA tester (game tester), compatibility testing (hardware matrix testing), localization QA (LQA, linguistic testing)
**Plain:** Paying another company to hunt for problems in your game. QA means quality assurance.
**Simple:** Asking a professional inspector to check a house, since they know where to look and you have seen it too often.

### strike team
**Meaning:** A small temporary group drawn from different disciplines to solve one urgent or stubborn problem, such as loading times or a weak tutorial. It has a clear goal and dissolves once that is met.
**Usage:** "Performance is still bad, let's put a strike team on it: one programmer, one artist, one designer."
**Related:** pod structure (feature team), game producer (producer), bug bash
**Plain:** A few people pulled together for a short time to fix one particular problem.
**Simple:** When the basement floods, a few neighbors with buckets drop what they're doing until it's dry.

### pod structure (feature team)
**Meaning:** Organizing a studio into small standing teams, each with the design, code, art, audio and testing skills to own a feature or area from start to finish. It cuts handoffs but needs coordination to keep the game consistent.
**Usage:** "The movement pod can change the dash without waiting on another department."
**Related:** strike team, lead (lead designer, lead programmer), generalist vs specialist
**Plain:** Small mixed teams that each take care of one part of the game.
**Simple:** Instead of separate departments for walls, wiring and paint, one crew finishes the whole kitchen.

### solo developer (solo dev)
**Meaning:** One person handling design, code, art, audio, marketing and release, sometimes buying assets or hiring help for parts. Success depends heavily on keeping scope small and finishing.
**Usage:** "As a solo dev I picked a top-down style so I only have to draw each room once."
**Related:** AAA, AA and indie games (game budget tiers), hobby project (side project), scope creep (feature creep)
**Plain:** Someone who makes a game mostly on their own.
**Simple:** A one-person food truck: the same person cooks, takes money, cleans and paints the sign.

### hobby project (side project)
**Meaning:** A game made in spare time for enjoyment or learning, without a budget or deadline forced by income. Keeping it small and setting modest goals helps, since motivation is the resource that usually runs out.
**Usage:** "It's a side project, if I get two evenings a week on it I'm happy."
**Related:** solo developer (solo dev), game jam, game dev portfolio
**Plain:** A game someone makes for fun in their free time.
**Simple:** A model railway in the basement: it grows when you feel like it, and nobody is waiting for it.

### iteration loop (design iteration)
**Meaning:** The cycle of building a change, playing it, learning from what happened and adjusting. The shorter one pass takes, the more passes a team can afford, so fast tools and tunable values pay off directly.
**Usage:** "Expose those numbers in the inspector, a two-minute rebuild per tweak kills our iteration."
**Related:** rapid prototyping (fail fast), playtesting, hot reload
**Plain:** Try something, see how it plays, change it and try again.
**Simple:** Seasoning soup: taste, add a pinch of salt, taste again.

### rapid prototyping (fail fast)
**Meaning:** Building rough, throwaway versions in hours or days to test one question, such as whether a grappling hook is fun. Weak ideas are dropped early, before art and polish have been spent on them.
**Usage:** "Give it two days with gray boxes, if it isn't fun by then we drop it."
**Related:** prototype (gameplay prototype, paper prototype), find the fun, game jam
**Plain:** Making quick rough versions to find out early whether an idea works.
**Simple:** Folding a paper airplane to test a wing shape before carving one from wood.

### find the fun
**Meaning:** The early effort of trying variations until one core activity is enjoyable on its own, before planning content around it. The phrase admits that fun often can't be predicted from a document.
**Usage:** "We're not planning levels yet, we're still finding the fun in the throwing."
**Related:** rapid prototyping (fail fast), core loop, prototype (gameplay prototype, paper prototype)
**Plain:** Experimenting until the main thing you do in the game actually feels enjoyable.
**Simple:** Kicking a ball around with different made-up rules until one version makes everyone want another round.

### proof of concept
**Meaning:** A small test showing that a particular idea or technical problem can be solved, such as hundreds of units on screen or physics over the network. It answers feasibility, not whether the whole game is good.
**Usage:** "Do a proof of concept for destructible terrain on the weakest target device first."
**Related:** prototype (gameplay prototype, paper prototype), tech demo, vertical slice, risk list (risk register)
**Plain:** A quick experiment to show that something can be done at all.
**Simple:** Before building a treehouse, you hang from the branch to see that it holds.

### studio (game studio)
**Meaning:** A company or team that develops games, from a few people to hundreds across several locations. It may be independent, owned by a publisher or platform holder, or work for hire on other companies' titles.
**Usage:** "We're a five-person studio, so everyone wears at least two hats."
**Related:** publisher and developer (publishing deal), work for hire (contract development), first-party, second-party and third-party studios
**Plain:** The company or group of people who make a game.
**Simple:** Like a band: a named group with different roles that creates something together, sometimes backed by a label.

### first-party, second-party and third-party studios
**Meaning:** Console terms for a studio's tie to the platform maker. First-party studios are owned by it, third-party ones are independent and may ship anywhere, and second-party is an informal label for independents making exclusives with its funding.
**Usage:** "As a third-party studio we still have to pass each platform's certification."
**Related:** studio (game studio), publisher and developer (publishing deal), certification
**Plain:** Whether a studio belongs to the company that makes the console, works closely with it, or is on its own.
**Simple:** A store's own bakery, a local baker who supplies only that store, and a brand sold everywhere.

### lead (lead designer, lead programmer)
**Meaning:** The person responsible for one discipline's direction, quality and people. A lead sets standards, reviews work, plans with production and helps others grow, often while doing less hands-on work than before.
**Usage:** "Run the new save system past the lead programmer before you build on it."
**Related:** game producer (producer), creative director and game director, pod structure (feature team)
**Plain:** The person in charge of the designers, programmers or artists, who guides their work.
**Simple:** A head chef tastes the dishes, decides how things are done and helps the cooks, and still cooks now and then.

### game designer
**Meaning:** The person who defines how a game plays: rules, goals, systems, content and the experience they should create. They prototype, write specifications, tune values and change them based on playtests, working closely with programmers and artists.
**Usage:** "Ask the designer what should happen when you drop the key item, the code can do either."
**Related:** systems designer and economy designer (numbers designer), level design, creative director and game director
**Plain:** Someone who decides what players do in a game and what makes it enjoyable.
**Simple:** The person who invents a board game's rules and keeps changing them after watching friends play.

### quest designer and combat designer (design specializations)
**Meaning:** Designers who focus on one area. A quest designer builds objectives, flow, dialogue triggers and rewards, while a combat designer shapes moves, enemy behavior, encounters and damage numbers. Larger studios split roles this way.
**Usage:** "The combat designer wants more wind-up on the ogre, the quest designer just needs it to drop the ring."
**Related:** game designer, generalist vs specialist, combat design
**Plain:** Designers who each look after one part of a game, such as its missions or its fights.
**Simple:** On a film set, one person plans the chase scenes while another plots the mystery.

### generalist vs specialist
**Meaning:** A generalist can do several kinds of work reasonably well, which small teams need. A specialist goes deep in one, such as rendering or facial animation, which large productions need. Many developers combine broad basics with one strength.
**Usage:** "For a team of four we want a generalist who can code and also hook up UI and audio."
**Related:** solo developer (solo dev), pod structure (feature team), game dev portfolio
**Plain:** Someone who can help with many things versus someone who is an expert in one.
**Simple:** A village handyman fixes most things around the house, while a piano tuner does one thing extremely well.

### game dev portfolio
**Meaning:** A short selection of work shown when applying or pitching: playable builds, videos and code or art samples, with a clear note of what you did yourself. A few finished, polished pieces beat many abandoned ones.
**Usage:** "Put the playable web build at the top of your portfolio, reviewers won't download a zip."
**Related:** game jam, hobby project (side project), generalist vs specialist
**Plain:** A collection of your best game work to show people who might hire you.
**Simple:** A photographer's album of their strongest pictures, not every shot on the camera.

### Game Developers Conference (GDC)
**Meaning:** A large yearly industry event, now branded GDC Festival of Gaming, usually in San Francisco, with talks on design, programming, art and business, an expo floor and many meetings. Recorded talks are a widely used learning source.
**Usage:** "There's a good GDC talk on camera systems, watch it before we rewrite ours."
**Related:** game postmortem (project postmortem), game design pitch deck, studio (game studio)
**Plain:** A big annual gathering where people who make games share what they've learned and meet each other.
**Simple:** A trade fair and a series of lessons in one, for people whose job is making games.

### design review
**Meaning:** A session where a feature or document is examined against the project's goals before or after it is built. Reviewers raise risks, unclear rules and cost, and the outcome is a list of decisions and changes.
**Usage:** "Let's do a design review on crafting before anyone starts the UI."
**Related:** playtesting, iteration loop (design iteration), one-page design (one-pager)
**Plain:** A team discussion about whether an idea for the game does what it is supposed to.
**Simple:** Family members look over the vacation plan and point out the missed train connection before anything is booked.

### blind playtest (silent observation)
**Meaning:** A test where players get no explanation or help and the team stays silent while watching. It shows whether the game teaches itself, because every hint from a developer hides a problem real players would face alone.
**Usage:** "Blind playtest means you sit on your hands, even when they walk past the door three times."
**Related:** playtesting, think-aloud test, games user research (GUR, game usability testing)
**Plain:** People try the game cold while the makers watch quietly and don't help.
**Simple:** Handing someone your assembly instructions and saying nothing, to see if they can build the chair.

### think-aloud test
**Meaning:** A usability method where testers say what they are looking at, expecting and deciding as they play. It reveals wrong assumptions that watching alone misses, though talking can slow reactions and change behavior in fast games.
**Usage:** "In the think-aloud she said she assumed the red barrel was a health item."
**Related:** games user research (GUR, game usability testing), blind playtest (silent observation), playtesting
**Plain:** The player talks through their thoughts while playing so the makers can hear where they get confused.
**Simple:** A passenger saying "I think we turn here" out loud tells you why they're about to take the wrong road.

### kill criteria (project cancellation)
**Meaning:** Conditions agreed in advance under which a project or feature is stopped, such as a failed prototype goal, missed funding or poor retention in a test. Deciding early limits losses and reduces attachment bias.
**Usage:** "If testers don't want a second run by March, that's our kill criterion, we move on."
**Related:** risk list (risk register), greenlight (greenlight gate, pitch), proof of concept
**Plain:** Rules set beforehand that say when to give up on an idea.
**Simple:** Before fishing you decide that if nothing bites by noon, you go home.

### source of truth (design data ownership)
**Meaning:** The single authoritative place for a value or decision, such as one data table for weapon stats, with everything else generated from or pointing to it. Clear ownership stops copies from drifting apart.
**Usage:** "Is the damage in the spreadsheet or the prefab the source of truth? Pick one."
**Related:** game design document (GDD), data table, data-driven design (table / asset-driven tuning)
**Plain:** The one official place to look, so people don't work from different versions.
**Simple:** One family calendar on the wall instead of each person keeping their own with different dates.

### changelog (internal patch notes)
**Meaning:** A record of what changed between builds, written for the team: fixes, new features, tuning values and known issues. It tells testers what to check and helps trace when a problem appeared.
**Usage:** "Check the changelog, jump height changed in yesterday's build, so it's not a bug."
**Related:** build number (version number), regression (regression testing), nightly build
**Plain:** A list of what is different in the new version.
**Simple:** A note on a shared recipe saying "less sugar this time, baked five minutes longer".

### build number (version number)
**Meaning:** A unique identifier stamped into each build, often shown on screen in test versions. Bug reports and playtest notes quote it so the team can match behavior to the exact code and content.
**Usage:** "Which build number were you on? That crash was fixed two builds ago."
**Related:** nightly build, changelog (internal patch notes), bug tracker (issue tracker)
**Plain:** A label that tells exactly which copy of the game someone was playing.
**Simple:** The batch code on a food package, which shows which production run it came from.

### save compatibility testing
**Meaning:** Loading save files from earlier released versions in a new build to confirm progress, inventory and world state survive. Teams keep a library of old saves, and migrate data by version number when formats change.
**Usage:** "We renamed an item ID, so run the old saves before this patch goes out."
**Related:** object serialization (saving object data), deserialization (loading saved data), regression (regression testing)
**Plain:** Checking that players don't lose their progress after an update.
**Simple:** After changing the locks, you check that everyone's existing keys still open the door.

### test coverage for content (coverage map)
**Meaning:** Tracking which levels, quests, items, paths and platforms have actually been tested on which build. A matrix or map heat view shows gaps that a pass or fail count would hide.
**Usage:** "Coverage shows nobody has tried the optional cave since the lighting rework."
**Related:** test plan and test cases (game QA), exploratory testing (ad hoc testing), performance test run (automated flythrough, perf test)
**Plain:** Keeping track of which parts of the game someone has checked and which nobody has looked at yet.
**Simple:** Crossing streets off a map as you deliver flyers, so you can see which ones you missed.

### burnout (team health)
**Meaning:** Lasting exhaustion, cynicism and falling performance from sustained pressure, often tied to long crunch and unclear goals. Teams reduce it with realistic scope, protected time off, workload checks and leads who act on early signs.
**Usage:** "Three people are working every weekend, that's a burnout risk, we need to cut scope."
**Related:** crunch (crunch time), scope creep (feature creep), schedule and time estimation (padding)
**Plain:** Being so worn down by long stress that you can't care or work well anymore.
**Simple:** A phone that is used all day and never properly charged eventually shuts down.

### NDA (non-disclosure agreement)
**Meaning:** A contract in which people agree to keep specified information confidential, common for playtesters, contractors, publisher talks and access to console development kits. It covers what may not be shared and for how long.
**Usage:** "Testers sign the NDA before they get a key, and no streaming."
**Related:** closed beta and open beta, publisher and developer (publishing deal), dev kit
**Plain:** A signed promise not to tell others about something. NDA stands for non-disclosure agreement.
**Simple:** A friend shows you a surprise party plan only after you promise not to tell anyone.

### game design pitch deck
**Meaning:** A short slide presentation that sells a game idea to a publisher or investor: the hook, genre, audience, look, core loop, team, schedule and budget. It is usually paired with a playable build or footage.
**Usage:** "Put the gameplay clip on slide two of the pitch deck, nobody reads the lore first."
**Related:** greenlight (greenlight gate, pitch), publisher and developer (publishing deal), vertical slice
**Plain:** A few slides explaining why the game is worth paying for.
**Simple:** Showing a shop owner a sample, a price and a picture of the packaging so they agree to stock your jam.

### localization kit (loc kit)
**Meaning:** The package sent to translators: exportable text files with string IDs, context notes, a glossary, character descriptions, length limits and screenshots or a build. A good kit prevents many translation errors.
**Usage:** "The loc kit needs speaker names, German has to know who's talking to whom."
**Related:** translation context (string comments), glossary for translators (term base), string freeze (text lock)
**Plain:** Everything translators need to put the game into another language correctly.
**Simple:** Leaving a house sitter the keys, a list and notes about the cat, not just the address.

### translation context (string comments)
**Meaning:** Notes attached to each text entry saying where it appears, who says it, what variables mean and how much space there is. Without them a word like "Open" or "Charge" is often translated wrongly.
**Usage:** "Add a string comment, is \"Fire\" the element or the button that shoots?"
**Related:** localization kit (loc kit), glossary for translators (term base), localization QA (LQA, linguistic testing)
**Plain:** A short explanation next to each piece of text so translators know what it means there.
**Simple:** Being asked to translate the word "bank" without knowing whether it's about money or a river.

### glossary for translators (term base)
**Meaning:** A list of names, items, skills and recurring terms with their approved translation in each language and notes on meaning. It keeps wording consistent across translators, updates and marketing.
**Usage:** "Check the term base, we already decided what the mana resource is called in French."
**Related:** localization kit (loc kit), translation context (string comments), translation memory
**Plain:** A word list that makes sure special names are translated the same way every time.
**Simple:** A family agreeing to all call the spare room "the office" so nobody gets confused.

### string freeze (text lock)
**Meaning:** A deadline after which in-game text may not be added or changed, except for approved fixes, so translation, voice recording and language testing can be completed. Late edits have to be redone in every language.
**Usage:** "String freeze was Friday, changing that tooltip now means nine translations."
**Related:** code freeze (feature freeze), content lock (asset lock), localization kit (loc kit)
**Plain:** A point where the words in the game stop changing so they can all be translated.
**Simple:** Once the menus are at the printer in several languages, you can't keep renaming dishes.

### untranslated string (missing translation key)
**Meaning:** Text that shows up in the wrong language or as a raw identifier such as menu_start, because an entry is missing, misspelled or hard-coded. A fallback language and automated missing-key checks catch most cases.
**Usage:** "The French build shows QUEST_07_TITLE on screen, someone forgot the key."
**Related:** localization QA (LQA, linguistic testing), localization kit (loc kit), pseudolocalization
**Plain:** A spot where the game shows a code name or the wrong language instead of proper text.
**Simple:** A gift tag that still says "NAME HERE" because nobody filled it in.

### plural rules (grammar in variables)
**Meaning:** Languages have different plural forms, word genders and word order, so joining text fragments with numbers breaks. Localization systems use whole sentences with named variables and per-language plural and gender variants.
**Usage:** "Don't build \"You got \" plus count plus \" coins\", Polish needs several plural forms."
**Related:** localization kit (loc kit), translation context (string comments), untranslated string (missing translation key)
**Plain:** Sentences with numbers or names in them change shape differently in each language.
**Simple:** English says one mouse but two mice, and other languages have even more versions depending on the number.

### culturalization
**Meaning:** Adapting content beyond language, such as symbols, gestures, colors, maps, religious references and violence, so a game is acceptable and understood in a target region. It also covers legal and rating requirements that can force changes.
**Usage:** "Flag the hand gesture for culturalization review, it reads very differently in some markets."
**Related:** localization kit (loc kit), age rating, localization QA (LQA, linguistic testing)
**Plain:** Adjusting pictures and topics, not only words, so the game suits people in another country.
**Simple:** A visitor learns that a friendly hand sign at home is rude abroad and uses a different one.

### fan translation
**Meaning:** A translation made by players, often for a game never released in their language, through mod files or patches. Developers can support it with editable text files and fonts. Doing it without permission can raise copyright issues.
**Usage:** "Keep the text in plain files so a fan translation can drop in without unpacking anything."
**Related:** modding and mod support, localization kit (loc kit), untranslated string (missing translation key)
**Plain:** Players translating a game themselves so others who speak their language can enjoy it.
**Simple:** A neighbor who writes the instructions of an imported board game in your language and shares copies.

### backlog (production backlog)
**Meaning:** The ordered list of features, fixes and tasks not yet started. The team refines and reorders it as priorities change, and takes work from the top. An item being listed is no promise that it will be built.
**Usage:** "Nice idea, it goes in the backlog, and we'll see if it ever reaches the top."
**Related:** agile sprint (sprint planning), user story (feature ticket), bug tracker (issue tracker)
**Plain:** A to-do list of everything still waiting, with the most important at the top.
**Simple:** The stack of jobs around the house that you pick from when you have a free weekend.
