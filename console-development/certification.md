# Certification

### certification (platform certification, compliance testing)
**Meaning:** The platform holder's formal verification that a game meets technical, legal and quality requirements before release. Passing certification is a gate to store publication, not a suggestion.
**Usage:** "Certification blocked the launch until the suspend crash was fixed and resubmitted."
**Related:** TRC, TCR, submission, testkit
**Plain:** A platform owner checks if a game works correctly, follows rules, and is of good quality. Passing this check is needed to publish the game, not just a recommendation.
**Simple:** You finish your game, but the store says it has a bug. You fix it and send it again to get approved for sale.

### Technical Requirements Checklist (TRC)
**Meaning:** A platform's published set of mandatory technical requirements covering stability, saves, input, networking, localisation and system integration. Exact lists are platform-specific and versioned.
**Usage:** "Map every TRC item to an owner before the first submission."
**Related:** certification, TCR, XR, compliance
**Plain:** A platform's published list of mandatory technical rules a game must meet, covering things like stability, saves, input, networking and language support. Exact lists differ by platform and change between versions.
**Simple:** Your platform's checklist covers saving data. You test saving, see it fail, and fix it before sending the game for approval.

### Technical Certification Requirements (TCR)
**Meaning:** The certification requirements document used by a platform holder as the checklist for approval. TCR items are tested by platform testers against submitted builds.
**Usage:** "That TCR clause on save-slot deletion finally explains the failed test."
**Related:** TRC, certification, test cases, submission
**Plain:** The platform holder's requirements document, used as the checklist for approving a game. Platform testers check each item against the build you submit.
**Simple:** A tester follows a checklist line about save slots and tries it on your submitted game. The game fails the line, so the test fails.

### XR (Extended Requirements)
**Meaning:** Additional certification requirements beyond the base checklist, often covering accessibility, online behaviour or regional rules. XR items are easy to miss because they sit outside the core list.
**Usage:** "We passed the base list but failed XR on controller remapping, so add it to the tracker."
**Related:** TRC, TCR, certification, accessibility
**Plain:** Extra certification rules a console game must pass beyond the main checklist, often about accessibility, online behavior or regional laws. They are easy to miss because they sit outside the core list.
**Simple:** Your school project meets every point on the grading sheet, but a note on the back also asks for a title page.

### certification test case (cert case, test-kit case)
**Meaning:** A single platform-authored scenario verifying one requirement, with steps, expected results and pass criteria. Testers run them identically against every submission.
**Usage:** "Reproduce certification test case 4.12 locally before asking for a retest."
**Related:** TRC, TCR, compliance testing, automated checks
**Plain:** A test scenario created by the platform to check if a submission meets a specific requirement. Testers follow the same steps each time to ensure fair evaluation.
**Simple:** The platform gives you a recipe to check if your game works right. You follow the steps exactly, like baking a cake, to see if it passes.

### compliance testing
**Meaning:** Systematic checking of a build against platform requirements, usually on testkits by the platform holder or an approved lab. It complements, and does not replace, the studio's own QA.
**Usage:** "Compliance testing found the offline save bug our online-heavy QA never hit."
**Related:** certification, testkit, QA, submission
**Plain:** The platform holder, or an approved lab, checks a game build against the platform's requirements on special developer consoles. It adds to the studio's own testing and does not replace it.
**Simple:** A tester unplugs the internet and saves. The save fails, a bug the studio's online-heavy testing missed, so the platform reports it.

### submission (title submission, cert submission)
**Meaning:** Delivering a candidate package, metadata and supporting materials to the platform holder for certification and store release. A submission freezes a build until a verdict returns.
**Usage:** "Freeze the submission build; patches restart the review clock."
**Related:** certification, gold master, package, submission portal
**Plain:** Sending a finished game package and its details to the console maker for approval and store release. The build is frozen until the maker returns a verdict.
**Simple:** A studio sends its game to the console maker. It then can't change that version, because any fix would restart the review.

### submission portal (partner portal)
**Meaning:** The platform holder's secure web system for accounts, SDK downloads, submissions, reports and sales data. All formal communication with certification flows through it.
**Usage:** "Read the failure report in the submission portal, not the email summary."
**Related:** developer account, certification report, waiver, resubmission
**Plain:** A secure website where developers log in to access tools, submit their games, check sales, and get official feedback. All official communication happens here.
**Simple:** You log into a website to upload your game, see how many copies sold, and read messages from the game company.

### gold master (final master, GM)
**Meaning:** The exact package build intended for manufacturing or store publication after certification. Any change after gold master approval creates a new submission.
**Usage:** "No code changes after gold master approval without a new certification pass."
**Related:** submission, master build, store packaging, day-one patch
**Plain:** The final version of a game or app is locked after approval. Any changes require starting over with certification.
**Simple:** You finish your game. The team signs off. If you tweak anything, you have to restart the approval process.

### master build (release candidate, RC build)
**Meaning:** A late build functionally complete and intended to become the gold master after fixes. Teams distinguish RCs from daily builds by test scope and change freeze.
**Usage:** "This master build goes to certification; feature branches merge after the verdict."
**Related:** gold master, release candidate, change freeze, submission
**Plain:** A master build is a nearly finished version of a game or app that's ready for final testing. It's different from regular builds because changes are limited, and it's tested more thoroughly before becoming the official release.
**Simple:** You finish your game. You test it one last time, then lock the changes so no one can add new features before it's released.

### release candidate (RC)
**Meaning:** A candidate build expected to ship if certification and final QA pass, often the submission itself. A failed candidate spawns a new RC rather than a patch to the old one.
**Usage:** "Tag the release candidate and build the submission package from that tag only."
**Related:** master build, gold master, submission, build reproducibility
**Plain:** A release candidate is a build expected to ship if certification and final testing pass. If it fails, the team makes a new candidate instead of patching that one.
**Simple:** The team tags one build and sends it for approval. It fails, so they make a fresh candidate instead of patching it.

### certification report (failure report)
**Meaning:** The platform holder's itemised verdict listing passed and failed requirements with reproduction steps. Vague reports get clarification requests through the portal.
**Usage:** "The certification report blames save handling, not the crash the team chased all week."
**Related:** submission portal, TCR, waiver, resubmission
**Plain:** The platform holder's itemized verdict lists each requirement passed or failed, with steps to repeat each problem. If a report is vague, developers ask for clarification through the portal.
**Simple:** The report lists a failed item with steps. The developer follows the steps, sees the problem happen, and knows what to fix.

### pass/fail verdict (certification verdict)
**Meaning:** The platform decision approving or rejecting a submission for release. A fail returns specific defects; a pass usually carries conditions about patches and later builds.
**Usage:** "A pass/fail verdict with conditions still lets us set the launch date."
**Related:** certification report, submission, waiver, conditional pass
**Plain:** The platform's decision to approve or reject a submission for release. A fail returns specific defects; a pass usually comes with conditions about patches and later builds.
**Simple:** The console maker rejects a game and lists its bugs. After the fixes, it approves the game, with conditions on future patches.

### conditional pass
**Meaning:** Approval granted while listed minor defects remain, provided they are fixed in a specified patch or by a deadline. It is not permission to ignore the items.
**Usage:** "Accept the conditional pass only after legal confirms the rating note fix window."
**Related:** pass/fail verdict, waiver, day-one patch, certification
**Plain:** A conditional pass lets a project proceed with small issues, but those issues must be fixed by a certain time or in a specific update.
**Simple:** You get to launch your game, but you must fix the broken menu by next week.

### waiver request (certification waiver, exception request)
**Meaning:** A formal ask to ship despite failing a specific requirement, with justification, risk analysis and often a fix commitment. Waivers are discretionary and require platform approval in the portal.
**Usage:** "File the waiver request with video evidence instead of arguing in email."
**Related:** certification report, platform holder, risk, submission portal
**Plain:** A formal request to ship a game despite failing one specific requirement. It gives reasons, the risks, and often a promise to fix it, and the platform may approve or refuse.
**Simple:** A game fails one rule. The studio sends a video and a fix promise asking to ship anyway, and the platform decides yes or no.

### resubmission (re-submission)
**Meaning:** Sending a corrected build after a certification failure, with a report addressing each failed item. Resubmissions are queued like new submissions and may repeat full testing.
**Usage:** "The resubmission must include fixes for all three failed cases or it bounces immediately."
**Related:** submission, certification report, regression testing, gold master
**Plain:** After a build fails certification, you send a new version with fixes and a report. It joins the queue for testing again, just like a new submission.
**Simple:** Your game fails testing. You fix the errors, write why, and send it again. It waits in line for testers to check it all over.

### delta submission (incremental submission)
**Meaning:** A resubmission scoped to changed requirements when only a patch or minor fix changed. The platform decides how much retesting a delta submission receives.
**Usage:** "Request a delta submission for the text-only fix; the gameplay build is unchanged."
**Related:** resubmission, patch, certification scope, regression
**Plain:** A delta submission is a resubmission limited to the parts a small fix or patch changed. The platform decides how much retesting it receives.
**Simple:** A studio fixes only some text and asks for a smaller review. Gameplay is unchanged, so the platform may retest less.

### full submission (full cert pass)
**Meaning:** A complete certification run over the whole requirement set for a new title or major build. Full passes are longer and stricter than delta checks.
**Usage:** "A full submission after an engine upgrade is safer than re-arguing every delta."
**Related:** delta submission, certification, regression testing, submission
**Plain:** A full submission is a complete certification check of every platform requirement, used for a new game or a major build. It takes longer and is stricter than a delta check.
**Simple:** A studio upgrades its game engine, the core software running the game, so the platform rechecks every requirement, not only changed ones.

### certification slot (cert queue, submission slot)
**Meaning:** Booked capacity in the platform holder's test queue for a submission. Slots are scheduled around milestones and can bottleneck launch dates.
**Usage:** "Our certification slot moved a week, so the marketing beat has to move too."
**Related:** submission, scheduling, launch planning, queue
**Plain:** A reserved time in the platform holder's testing schedule for a game. It can affect when the game is released.
**Simple:** You book a time to test your game. If it's delayed, your whole launch plan might need to change.

### crash-free requirement
**Meaning:** The expectation that a title must not crash across defined flows, soak sessions and system events. A single reproducible crash can fail an otherwise complete submission.
**Usage:** "The crash-free requirement failed us on the suspend-under-load soak, not on normal play."
**Related:** stability, soak testing, suspend handling, certification
**Plain:** A game must run without crashing during specific tests, like long play sessions or system events. One crash during these tests can stop the game from being approved.
**Simple:** You test a game for hours, then pause it. If it crashes when you pause, the game fails even if it worked before.

### soak testing (endurance testing)
**Meaning:** Long-duration running to surface leaks, fragmentation and rare-event failures invisible in short sessions. Certification soaks target exactly the bugs quick QA misses.
**Usage:** "Soak testing caught a handle leak at hour six that short plays never reached."
**Related:** stability, handle budget, memory leaks, certification
**Plain:** A test runs for a long time to find slow problems like memory leaks or rare errors that short tests miss. It checks if the system stays stable under continuous use.
**Simple:** You leave a game running for hours. If it slowly uses more memory until it crashes, the test finds that problem.

### stability testing
**Meaning:** Repeated and varied execution to confirm a build does not crash, hang or corrupt state. Console stability includes lifecycle churn, not just gameplay hours.
**Usage:** "Stability testing now includes fifty suspend/resume cycles per run."
**Related:** soak testing, crash-free requirement, lifecycle, QA
**Plain:** Stability testing checks if a game or app keeps working without crashing, freezing, or messing up data. It tests how it handles being turned on and off, paused, or interrupted many times.
**Simple:** You play a game for a while, then pause and restart it many times. If it never crashes or loses your progress, it passes the test.

### hang detection (freeze detection)
**Meaning:** Platform or tester identification of a build that stops responding without crashing. Hangs often fail certification as severely as crashes.
**Usage:** "Hang detection flagged the loading screen spin as a failed submission."
**Related:** stability, watchdog, deadlock, certification
**Plain:** A system checks if a game or app stops working but doesn't crash. This can stop it from being approved.
**Simple:** Your game loads a level, then freezes. The tester sees this and marks it as failed.

### infinite loading (stuck loading screen)
**Meaning:** A load that never completes because assets, network or save operations deadlock silently. Certification treats endless loading as a hang failure.
**Usage:** "Infinite loading after resume traced to a network retry that never timed out."
**Related:** hang detection, loading, network errors, timeouts
**Plain:** Infinite loading is a loading screen that never finishes because the game waits on a download, save, or network reply that never completes, with no error shown. Certification counts it as a freeze failure.
**Simple:** A game asks the server for data, but the reply never comes. The loading screen spins forever, with no error message.

### suspend handling test
**Meaning:** Certification scenarios suspending and resuming a title through dashboard, power and account events. Every suspend path must preserve state and restore cleanly.
**Usage:** "Pass the suspend handling test with network play active, not only in offline menus."
**Related:** suspend/resume, lifecycle, certification test cases, quick resume
**Plain:** A certification check that suspends and resumes a game through events like the dashboard, power events, or account changes. The game must keep its state and restore cleanly each time.
**Simple:** A tester sends your game to the console's home screen, then back. It must resume in the same spot, even during online play.

### save data requirements
**Meaning:** Rules that saves must survive crashes, power loss, suspend termination and storage pressure without corruption. Corrupt or vanished progress is a classic cert failure.
**Usage:** "Save data requirements failed our build because the temp file became the real save."
**Related:** save integrity, atomic writes, storage quota, certification
**Plain:** Platform rules say saved progress must survive crashes, power loss, suspend shutdowns, and low storage without damage. Corrupted or vanished progress is a classic way to fail certification.
**Simple:** A tester cuts the console's power mid-save. After restart, the game still loads the player's progress. A broken save would fail certification.

### save corruption (corrupted save)
**Meaning:** Irrecoverable or unreadable save data caused by torn writes, version mismatches or interrupted updates. Platforms expect detection and graceful handling, not a crash.
**Usage:** "Save corruption after yanking power traced to writing the save in place, not atomically."
**Related:** save data requirements, atomic save, power loss, recovery
**Plain:** Save corruption is saved progress that can't be read, often because a save was only partly written, versions didn't match, or an update was interrupted. Platforms expect the game to detect it and cope without crashing.
**Simple:** You pull the plug while a game is saving. The half-written file can't be read next time, so your progress is lost.

### atomic save (safe save write)
**Meaning:** Writing a save so either the complete old or complete new state survives any interruption. Atomic writes use staging files, checksums and ordered rename or commit operations.
**Usage:** "Make the save atomic: write, flush, verify, then swap the slots."
**Related:** save corruption, save integrity, power loss, storage
**Plain:** An atomic save is written so that, after any interruption, either the complete old save or the complete new one survives. It writes to a temporary file, checks it, then switches over.
**Simple:** The game writes your new save to a spare file, checks it, then swaps it in. A power cut leaves a complete save.

### network error handling (offline behaviour)
**Meaning:** The required graceful behaviour when connections fail, drop or are unavailable, including messages and retry policy. Certification deliberately breaks networks mid-session.
**Usage:** "Network error handling failed when the cable pull froze the shop flow."
**Related:** certification test cases, offline mode, retry policy, timeouts
**Plain:** When a network connection fails, drops, or is unavailable, the game must handle it gracefully, with clear messages and a retry plan. Certification deliberately cuts the network mid-session to test this.
**Simple:** A player opens the game's shop, then the network cable is pulled. The game shows an offline message and retries instead of freezing.

### connection loss (network disconnect)
**Meaning:** Mid-session loss of the platform or game-server connection, distinct from never connecting. Titles must distinguish the two and preserve local progress.
**Usage:** "Simulate connection loss at match end; that is where rewards used to vanish."
**Related:** network error handling, session expiry, offline mode, autosave
**Plain:** During a game, if the internet link breaks, the game should keep your progress. It should also tell you the difference between losing the link and never having one.
**Simple:** You're playing a game online. Your Wi-Fi cuts out, but your game saves your score. It shows a message saying you were disconnected, not that you never connected.

### mandatory update handling (forced patch)
**Meaning:** The requirement to handle platform or game updates that block play until installed. Titles must detect, explain and route to the update flow instead of erroring.
**Usage:** "Mandatory update handling must survive launching from a suspended state."
**Related:** day-one patch, system update, package versions, store
**Plain:** A game must check for updates when starting. If one is needed, it stops the game and guides the player to install it, instead of showing an error.
**Simple:** You open a game, but it stops and says, 'Update needed.' You click to download it, then restart the game.

### version compatibility (save/package compatibility)
**Meaning:** The obligation for a build to handle saves and content created by other versions gracefully. Incompatible data must migrate or fail with a clear message.
**Usage:** "Version compatibility testing loads a launch save into the patched build."
**Related:** save migration, patching, backward compatibility, certification
**Plain:** A game must handle saves made by other versions. It should convert old data so it works, or show a clear message when it can't.
**Simple:** You load a save from an older version. The game converts it so you can play, or says clearly why it can't.

### input requirements
**Meaning:** Certification rules for controllers, disconnected pads, remapping and default bindings. A title must remain navigable under platform input events at all times.
**Usage:** "Input requirements failed us when pad disconnect left the menu unreachable."
**Related:** controller handling, accessibility, suspend/resume, TRC
**Plain:** Console approval rules about controllers: unplugged controllers, changing which button does what, and default layouts. The game must stay usable whatever the controller does.
**Simple:** Your controller battery dies mid-menu. When you plug in another, you can still move around and pick options.

### controller disconnect (pad disconnect handling)
**Meaning:** Losing the active input device mid-play, which must pause safely and allow reconnection or profile switching. Console titles cannot assume the PC keyboard fallback exists.
**Usage:** "Controller disconnect during a cutscene must not skip the cutscene or crash."
**Related:** input requirements, lifecycle, primary user, certification
**Plain:** When a game controller is lost during play, the game pauses to prevent issues and lets the player reconnect or switch profiles. It can't rely on a keyboard as a backup.
**Simple:** During a movie in a game, if your controller stops working, the game pauses so you can plug it back in or try a different profile.

### display requirements
**Meaning:** Rules for supported resolutions, aspect ratios, overscan and safe-area text placement on televisions of varying quality. Text outside the safe area is a common failure.
**Usage:** "Display requirements pushed our HUD text inside the conservative safe area."
**Related:** platform graphics, safe area, overscan, localisation
**Plain:** A game must follow platform rules for screen resolutions, aspect ratios, overscan (edge cropping) and safe areas on TVs of varying quality. Text outside the safe area often fails certification.
**Simple:** Some TVs crop the screen edges. Your subtitles sit at the very edge and get cut off, so you move them inward.

### safe area (title-safe area)
**Meaning:** The central portion of the picture guaranteed visible on all displays after overscan cropping. Critical text and prompts belong inside it.
**Usage:** "Move the subtitles into the safe area or certification will flag them cropped."
**Related:** display requirements, overscan, UI layout, localisation
**Plain:** The safe area is the part of the screen that won't be cut off on any TV or monitor. Important text and buttons must stay inside it to be seen by everyone.
**Simple:** You design a game menu. You move the start button to the middle so it shows up on all TVs, even old ones that cut off the edges.

### audio requirements
**Meaning:** Certification expectations for output levels, ducking under system sounds, voice chat and suspend silence. Games must never blast audio over dashboard or suspend transitions.
**Usage:** "Audio requirements failed the build because music kept playing while suspended."
**Related:** suspend handling, voice chat, mixing, system OS
**Plain:** Certification expects a game to control its sound levels, lower its audio for system sounds and voice chat, and stay silent when suspended. Music playing during suspend can fail the build.
**Simple:** You leave a game for the console's home menu, but its music keeps playing over the menu, so testers fail the game.

### audio ducking (ducking under system audio)
**Meaning:** Reducing game audio volume when system sounds, voice chat or notifications take priority. Platforms expect prompt ducking on focus loss.
**Usage:** "Audio ducking must engage within a frame of the voice-chat overlay opening."
**Related:** audio requirements, suspend/resume, voice chat, mixing
**Plain:** When system sounds or voice chat start, the game's audio volume lowers to let them be heard clearly. This happens quickly when the system gains attention.
**Simple:** You're playing a game with music on. A friend calls, and the game's music gets quieter so you can hear them.

### localisation requirements
**Meaning:** Obligations to support required languages, fonts, text expansion and regional formatting in shipped builds. Untranslated or overflowing text fails certification in each region.
**Usage:** "Localisation requirements need font fallback for every shipped language at submission."
**Related:** region codes, text expansion, safe area, store metadata
**Plain:** A game must support the languages, fonts, text lengths and regional formats required for each release region. Missing translations or text that overflows its space can fail certification there.
**Simple:** A game's German menu has long words that spill out of the buttons. Testers see the cut-off text and fail the game for that region.

### language selection (system language)
**Meaning:** The user's console language setting that titles must honour before any in-game choice. Platform rules often require respecting it on first launch.
**Usage:** "First launch must follow system language, not our saved PC test default."
**Related:** locale handling, localisation, user settings, certification
**Plain:** The console uses the language set by the user in its settings. Games must use this language first when starting for the first time.
**Simple:** Your console is set to Spanish. When you start a new game, the menus and text are in Spanish, not English.

### accessibility requirements
**Meaning:** Certification or platform guidelines for subtitles, remapping, colour contrast, text size and alternative input. Scope varies by platform and period but is increasingly mandatory.
**Usage:** "Accessibility requirements now cover remappable buttons, so wire the mapper through every menu."
**Related:** XR, input requirements, subtitles, localisation
**Plain:** Platform guidelines may require accessibility features such as subtitles, remappable buttons, readable colour contrast, adjustable text size and alternative input. Which are mandatory varies by platform and period, but more are becoming required.
**Simple:** A tester can't read tiny subtitles and finds no size setting. The platform's guidelines expect one, so the team adds it.

### age rating (content rating)
**Meaning:** The official classification, such as age-based board ratings, required before a game can be sold in a region. Ratings are obtained from rating bodies and declared in store metadata.
**Usage:** "The age rating certificate must match the submitted build's content exactly."
**Related:** store packaging, region codes, content descriptors, legal
**Plain:** An age rating is an official classification of a game's content, issued by a rating body. A game needs one before sale in a region, and it must match the submitted game.
**Simple:** A studio sends its game to a rating body, which gives it an age label. The store needs that label before selling it.

### content descriptors (rating descriptors)
**Meaning:** Standard labels describing violence, language, gambling or other content factors behind an age rating. They must accurately describe the submitted game.
**Usage:** "Content descriptors missed the simulated gambling, so resubmit the rating evidence."
**Related:** age rating, store metadata, legal review, certification
**Plain:** A game's content descriptors list specific elements like violence or gambling that influence its age rating. They must match the game's actual content.
**Simple:** A game with a gambling mini-game needs a descriptor saying so, so parents know to check it before letting kids play.

### black screen failure (failure to display)
**Meaning:** Launching to a permanently black or frozen first frame, a severe certification defect signalling GPU or display initialisation failure. It fails submissions immediately.
**Usage:** "The black screen failure only happened on the retail testkit's display mode."
**Related:** hang detection, display requirements, GPU initialisation, crash
**Plain:** A black screen failure is when a game launches to a permanently black or frozen first frame. It can signal that the graphics chip or display didn't start, and it fails certification immediately.
**Simple:** You start a game and the screen stays black. Testers can't see anything, so they reject the game right away.

### first-frame failure
**Meaning:** Failure to present a correct initial frame within the allowed launch window. Platforms measure time-to-first-frame as part of launch quality.
**Usage:** "First-frame failure on the older model traced to shader compilation at boot."
**Related:** launch performance, shader compilation, cold boot, certification
**Plain:** First-frame failure is when a game doesn't show a correct first image within the allowed launch time. Platforms measure this time as part of launch quality.
**Simple:** A game prepares its graphics programs during startup, so its first picture appears after the time limit and the launch test fails.

### boot time requirement (launch time limit)
**Meaning:** Platform expectations for maximum time from launch selection to interactive title screen. Excessive splash or loading time can fail certification.
**Usage:** "The boot time requirement limits our unskippable intro on cold launch."
**Related:** cold boot, first-frame failure, loading optimisation, performance
**Plain:** A console requires games to show the main menu quickly after starting. Long loading screens might stop the game from being approved.
**Simple:** When you start a game, the menu must appear fast. If it takes too long, the game won't pass checks.

### performance certification expectations
**Meaning:** Minimum frame-rate, hitch and responsiveness bars a platform expects at submission, even without a single published number. Consistently poor pacing draws failure reports.
**Usage:** "Performance certification expectations failed the build despite a passing average frame rate."
**Related:** hardware budgets, frame pacing, frame-rate, certification
**Plain:** Platforms expect a game to meet minimum standards for frame rate, hitches (sudden stutters) and responsiveness, even without one published number. Poor pacing can fail it even when the average looks fine.
**Simple:** A game averages a good frame rate, but freezes briefly at times. Testers notice the stutter, so the game fails.

### frame-rate requirement (minimum frame rate)
**Meaning:** A platform or publisher bar for sustained rendering rate under defined scenes. Average rates hide hitches that certification testers reliably notice.
**Usage:** "The frame-rate requirement is judged on the worst checkpoint, not the menu average."
**Related:** performance certification, frame pacing, hardware budgets, certification
**Plain:** A frame-rate requirement is a platform or publisher standard for how steadily a game draws images in defined scenes. Testers judge the worst moments, since an average can hide stutters.
**Simple:** A menu runs smoothly, but a busy checkpoint stutters. Testers judge the checkpoint, so the game fails despite the smooth menu.

### memory certification (memory ceiling tests)
**Meaning:** Platform verification that a title stays within its allocated RAM and storage budgets across play, suspend and streaming peaks. Peak measurement matters more than idle size.
**Usage:** "Memory certification caught the streaming peak that idle menus never trigger."
**Related:** physical memory budget, hardware budgets, testkit, peak usage
**Plain:** A game is checked to make sure it doesn't use more memory than allowed, especially during intense moments like loading new areas. The test focuses on the highest memory use, not just normal times.
**Simple:** A game loads a big level, using lots of memory. The test checks if it stays under the allowed limit, even when the level is fully loaded.

### storage requirement (install size limits)
**Meaning:** Platform limits and expectations for installed package size, mandatory installs and download data. Oversize packages can fail store or certification review.
**Usage:** "The storage requirement forced us to split audio into a downloadable pack."
**Related:** package size, install optimisation, store packaging, hardware budgets
**Plain:** Platforms limit how large a game's installed package can be, including required installs and download data. Packages that are too large can fail store or certification review.
**Simple:** A game's install is too big for the platform's limit. The team moves audio into a separate download, so the main package fits.

### online requirements (network service requirements)
**Meaning:** Rules for titles using platform online services, including sign-in, privacy, graceful degradation and entitlement messaging. Offline-capable modes must still be tested.
**Usage:** "Online requirements demand clear messaging when sign-in fails at launch."
**Related:** platform services, account system, network error handling, privacy
**Plain:** A game needs to handle online features properly. If players can't sign in, the game must show a clear message and let them play offline if possible.
**Simple:** Your game tries to connect to the internet. If it can't, it shows a message and lets you play without internet.

### privacy requirements (user data requirements)
**Meaning:** Platform rules governing personal data, chat, voice, analytics and user-generated content. Violations can block certification regardless of technical quality.
**Usage:** "Privacy requirements blocked voice chat until consent and moderation were wired."
**Related:** parental controls, user-generated content, account system, legal
**Plain:** A platform sets strict rules about how user data like messages and voice recordings must be handled. Breaking these rules stops your app from being approved, even if it works well technically.
**Simple:** Your game lets players chat. The platform says you must ask for permission first and check for bad words. Without that, your game can't be published.

### user-generated content requirements (UGC rules)
**Meaning:** Certification obligations for hosting, filtering and reporting player-created content and communication. Platforms hold publishers responsible for their titles' UGC paths.
**Usage:** "User-generated content requirements need a report-and-block path before submission."
**Related:** privacy requirements, moderation, online services, certification
**Plain:** Approval rules for games that let players create, share or talk. The game maker must provide ways to host, filter and report that content, and the platform holds them responsible.
**Simple:** A game lets players name their pets. It must hide rude names and offer a button to report one.

### advertising and branding rules
**Meaning:** Platform constraints on logos, splash screens, cross-promotion and third-party trademarks in a title and its metadata. Unapproved branding can fail legal review.
**Usage:** "Advertising and branding rules removed the rival store badge from the pause menu."
**Related:** legal review, store metadata, splash screen, certification
**Plain:** A game must follow platform rules about logos, splash screens, cross-promotion and other companies' trademarks. Unapproved branding can fail legal review and block approval.
**Simple:** A game's pause menu shows a rival store's badge. Platform reviewers flag it, so the team removes it before approval.

### splash screen requirements
**Meaning:** Rules on duration, skippability and content of logos shown at launch, including platform and rating marks. Timed splash sequences are a PC habit consoles restrict.
**Usage:** "Splash screen requirements cap the logo sequence and forbid blocking input."
**Related:** boot time, first-frame failure, branding, certification
**Plain:** Splash screen requirements set rules for the logos shown at launch: how long they last, whether players can skip them, and what they show, including platform and rating marks. Consoles restrict timed logo sequences.
**Simple:** A game's logo sequence runs long and ignores button presses. Platform rules cap its length and forbid blocking input, so the team shortens it.

### legal review (platform legal check)
**Meaning:** Platform examination of a title and store listing for trademark, rating, privacy and regional-law compliance. Legal findings arrive alongside technical certification results.
**Usage:** "Legal review flagged the unlicensed font before technical testing even started."
**Related:** certification report, age rating, privacy requirements, store metadata
**Plain:** A platform checks a game's name, description, and content for legal issues like trademarks or privacy rules. This happens before the game is approved for sale.
**Simple:** You name your game 'Super Mario Clone.' The platform says it can't use 'Mario' because it's a trademark.

### certification lab (external test lab)
**Meaning:** An approved external laboratory that runs compliance testing for publishers. Labs use the same testkits and checklists but add scheduling and cost considerations.
**Usage:** "Book the certification lab early; their queue aligns with every publisher's milestone."
**Related:** compliance testing, testkit, scheduling, submission
**Plain:** An approved outside lab runs a publisher's compliance tests with the standard testkits (test consoles) and checklists, but adds booking queues and fees.
**Simple:** You book an outside lab to test your game, but other studios booked first, so you wait for a slot and pay a fee.

### pre-certification testing (pre-submission testing)
**Meaning:** Studio-side testing modelled on platform requirements before formal submission. Good pre-certification catches cheap failures before they consume a submission slot.
**Usage:** "Pre-certification testing runs the full TRC list on a testkit every Friday."
**Related:** certification, internal QA, compliance testing, testkit
**Plain:** Before formally submitting a game, a studio tests it against the platform's own requirements. This catches cheap, easy-to-fix failures early, so they don't use up one of the limited submission slots.
**Simple:** A studio checks its game against the platform's rules list on a test console, finds a failure, fixes it, and only then submits.

### internal QA (host QA versus kit QA)
**Meaning:** The studio's own quality assurance, split between PC host testing and on-console kit testing. Console-only defects need kit QA, however good host coverage looks.
**Usage:** "Internal QA signs the kit build separately; host passes do not count toward cert readiness."
**Related:** QA, testkit, devkit, host build
**Plain:** A game studio tests its own games on both PC and consoles. Problems that only happen on consoles need special testing on actual consoles.
**Simple:** You test a game on your PC and find no bugs. But when you play it on a console, the controls stop working.

### automated cert checks (automated compliance)
**Meaning:** Platform-run static and runtime analyses checking packages, symbols, assets and common rule violations before human testing. Obvious failures are rejected without a full slot.
**Usage:** "Automated cert checks rejected the package for a missing rating icon two minutes in."
**Related:** certification, package validation, submission portal, static analysis
**Plain:** The platform automatically checks game files for required elements and common mistakes before human testers. If something is clearly wrong, the game is blocked from being tested further.
**Simple:** You upload your game. The system checks for a rating icon. If it's missing, the game can't move forward.

### package validation (submission package checks)
**Meaning:** Automated verification of package format, signatures, metadata and content rules at upload. Failing validation prevents a submission from entering the queue.
**Usage:** "Package validation found an unsigned patch file before it wasted a cert slot."
**Related:** automated cert checks, signing, store packaging, submission
**Plain:** When a game package is uploaded, the system automatically checks its format, digital signatures (proof of who made it) and required information. If a check fails, the submission can't join the queue.
**Simple:** You upload your game, but it's missing its digital signature, a stamp proving who made it. The upload is refused and never joins the review line.

### symbolic link content (package content violations)
**Meaning:** Symbolic links, absolute paths or disallowed files inside a submission package. Console packages are hermetic, and anything escaping the package root is rejected.
**Usage:** "Remove the symbolic link content; the packer must copy real files into the package."
**Related:** package validation, sandboxing, store packaging, security
**Plain:** A game package must be self-contained. Shortcuts to files elsewhere (symbolic links), absolute paths (full addresses on your computer) and other banned files aren't allowed, and anything reaching outside the package is rejected.
**Simple:** You pack a game with a shortcut pointing to a file on your own computer. The package must hold real files, so it is rejected.

### debug code in retail build (retail build hygiene)
**Meaning:** Debug menus, cheat codes, logging endpoints and test hooks accidentally shipped in a retail package. Platforms scan for and reject retail builds carrying development backdoors.
**Usage:** "Debug code in the retail build failed automated checks, even behind a flag."
**Related:** retail kit, security, automated cert checks, build configuration
**Plain:** Test tools, like debug menus or cheat codes, are sometimes left in the final sale version by mistake. Platforms scan for them and reject builds that contain them.
**Simple:** A developer leaves a hidden bug-fixing menu in the version sent for sale. The platform's scan finds it and rejects the game.

### cheat code policy (retail cheat restrictions)
**Meaning:** Platform limits on hidden cheats and debug unlocks in retail titles, especially where they affect achievements or online fairness. Some platforms forbid or tightly scope them.
**Usage:** "The cheat code policy means our PC god-mode key cannot ship enabled on consoles."
**Related:** achievements, online fairness, retail build, certification
**Plain:** Console platforms restrict or block cheat codes in retail games to keep online play fair and achievements meaningful. Developers can't include hidden cheat features that break these rules.
**Simple:** A game's secret invincibility feature can't work on consoles, so players can't use it to beat online challenges unfairly.

### achievement/trophy compliance
**Meaning:** Requirements that platform awards trigger correctly, without debug shortcuts, across accounts and offline queues. Broken award sync is a certification defect.
**Usage:** "Achievement/trophy compliance failed because debug unlocks voted on the test account."
**Related:** platform services, trophies, offline queue, entitlement
**Plain:** A game must award achievements or trophies correctly through the platform, never by debug shortcuts. Each player account must get its own awards, and awards earned offline must be saved and synced later.
**Simple:** You beat a level with no internet. The game records your trophy, and when you go online it appears on your account.

### save-slot requirements (save slot rules)
**Meaning:** Platform expectations for visible save slots, deletion confirmations and corruption messaging. Hidden or undeletable saves frustrate users and fail checks.
**Usage:** "Save-slot requirements require a clear delete confirmation outside the autosave flow."
**Related:** save data, user interface, storage quota, certification
**Plain:** A game must show its save slots clearly, let players delete a save after a clear confirmation, and tell them if a save is damaged. Hidden or undeletable saves fail certification checks.
**Simple:** A game hides its delete option, so you can't remove an old save. The platform fails it until a delete button asking 'Are you sure?' appears.

### autosave requirements
**Meaning:** Expectations that progress is preserved at reasonable points without user-managed saves only. Titles must communicate autosave state in understandable language.
**Usage:** "Autosave requirements mean the HUD icon appears whenever we write, no exceptions."
**Related:** save data, suspend handling, user interface, certification
**Plain:** A game automatically saves progress at key moments, like after completing a task. Players must see clear signs when this happens, like a visible icon.
**Simple:** You finish a level, and a star icon pops up on screen showing your progress was saved.

### power-loss safety
**Meaning:** The expectation that yanking power, battery death or system shutdown mid-write cannot corrupt saves or installs. Platforms test abrupt power loss deliberately.
**Usage:** "Power-loss safety is why the save uses two slots with checksums."
**Related:** atomic save, save corruption, certification test cases, storage
**Plain:** A game or app is designed to protect data when power cuts out suddenly. It uses backup methods to prevent loss or corruption.
**Simple:** You're saving your game when the power goes out. The game uses a second copy to make sure your progress isn't lost.

### install completeness (mandatory install rules)
**Meaning:** Rules about what must be installed before play versus streamed or downloaded, including offline first-launch capability. A title that cannot start offline may fail.
**Usage:** "Install completeness requires the campaign playable from the disc install alone."
**Related:** package format, streaming, offline mode, store packaging
**Plain:** Rules set which parts of a game must be installed before play and which can be streamed or downloaded later. A game that can't start offline on first launch may fail.
**Simple:** You install a game from a disc and go offline. It won't start until it downloads more files, so it may fail certification.

### language pack submission
**Meaning:** Submitting regional language content as separate packs that must certify with the base package. Mismatched packs fail version checks at install.
**Usage:** "The language pack submission was rejected for mismatching the base package version."
**Related:** localisation, DLC packaging, package versioning, region codes
**Plain:** A language pack holds a game's content for one region's language and is submitted separately. It must be certified with the base game, and a pack whose version doesn't match fails at install.
**Simple:** A studio updates its game but sends a Spanish pack built for the older version. The install check finds the mismatch and the pack fails.

### Steam Deck Verified (Deck compatibility rating)
**Meaning:** Valve's rating of how well a Steam game works on Steam Deck: Verified, Playable, Unsupported or Unknown. It checks controller support, readable text, performance and whether launchers and anti-cheat work. Similar ratings now exist for Steam Machine and Steam Frame, plus a simpler SteamOS compatibility label.
**Usage:** "We're one step from Deck Verified; the launcher still needs a mouse to click Play."
**Related:** Proton (Steam Play), Steam Input, certification (platform certification, compliance testing), docked vs handheld mode (hybrid console modes)
**Plain:** A rating Valve gives games on its Steam Deck handheld, showing how well each game works there, from fully checked to not supported.
**Simple:** Like a 'works with this charger' sticker on a box: it tells buyers the game runs well on their handheld.

### save indicator (saving icon)
**Meaning:** An on-screen icon shown while the game writes save data, telling players not to power off or remove storage. Platform requirements often specify its presence and minimum display time.
**Usage:** "Keep the save indicator up for at least a second, even if the write finishes faster."
**Related:** autosave requirements, save data requirements, atomic save (safe save write), certification
**Plain:** A small icon a game shows while it is saving progress, warning players not to switch off the console.
**Simple:** The little spinning disc in the corner that means 'don't turn me off right now'.

### insufficient storage handling (storage space checks)
**Meaning:** Checking free space before creating saves or downloading content, and when space is short, telling the player how much is needed and offering a way out instead of failing silently or corrupting data. It is a common certification requirement.
**Usage:** "Query free space before the first save and show the platform's insufficient storage dialog with the exact amount."
**Related:** save data requirements, system dialogs (platform error UI), cloud storage quota (save storage limit), certification
**Plain:** Making sure there is enough room on the console before saving or downloading, and clearly telling the player how much space to free if there isn't.
**Simple:** Checking a suitcase has room before packing the gifts, and saying 'clear two shirts' rather than just zipping it and breaking it.

### user-initiated sign-out handling
**Meaning:** Correctly reacting when the active user signs out of their profile mid-game, for example by stopping saves for that user, returning to the title screen and prompting for a new user, without crashing or writing to the wrong profile.
**Usage:** "Cert flagged our sign-out handling: we kept autosaving after the primary user signed out."
**Related:** primary user (active user), sign-in (authentication, platform sign-in), user-controller pairing (controller-to-user association), certification
**Plain:** Making sure a game copes safely when the player logs out of their console account while playing, without crashing or saving to the wrong account.
**Simple:** Someone leaves a shared table mid-game; you stop writing scores in their name and ask who's playing now.

### platform concept approval (pitch approval)
**Meaning:** A review some platform holders ask for before or during development, in which a game's concept and release plan are submitted for approval. It is separate from the technical certification of the final build. Xbox dropped the step for ID@Xbox developers in December 2026.
**Usage:** "Concept approval came back, so we can request dev kits and a product ID."
**Related:** certification, platform holder, age rating, SKU (stock keeping unit, platform build variant)
**Plain:** Getting a console maker to say yes to a game idea and its plans before or while it is made, separate from the final quality check.
**Simple:** Like showing your landlord a renovation plan before you start, long before the final inspection.

### Lotcheck (Nintendo certification)
**Meaning:** Nintendo's name for the final check a game or patch must pass before release on its platforms. It is the counterpart of Sony's and Microsoft's certification, and a failed check means fixing the issue and submitting again.
**Usage:** "Lotcheck found the missing controller prompt, so we need a resubmission slot."
**Related:** certification, submission, resubmission, Technical Requirements Checklist
**Plain:** Nintendo's final inspection that every game must pass before it can be sold.
**Simple:** The vehicle inspection your car must pass before it is allowed on the road.

### CERO (Computer Entertainment Rating Organization)
**Meaning:** The Japanese rating body for games, with ratings A, B, C, D and Z, where Z is limited to adults. A CERO rating is normally needed for console releases in Japan and may require changed violence or gore in that build.
**Usage:** "The CERO version needs the reduced gore setting locked in the Japanese build."
**Related:** age rating, content descriptors, regional submission, USK
**Plain:** The organisation that decides which age groups a game is suitable for in Japan.
**Simple:** A film board in one country that asks for a cut other countries never requested.

### USK (German age rating body)
**Meaning:** The organisation responsible for game age ratings in Germany, with the levels 0, 6, 12, 16 and 18. Its ratings are tied to German youth protection law, and since 2023 its criteria also consider features such as chats and purchase pressure.
**Usage:** "Budget time for the USK, because the PEGI rating does not cover Germany."
**Related:** age rating, content descriptors, CERO, regional submission
**Plain:** The organisation that sets the age labels on games in Germany.
**Simple:** A height sign at a fairground ride, set by the local authority instead of the ride's maker.

### photosensitivity test (Harding test, flash test)
**Meaning:** A check of footage or gameplay for flashes, red flicker and high-contrast patterns that can trigger seizures in people with photosensitive epilepsy. Passing it lowers the risk but does not make a game safe for everyone.
**Usage:** "The boss's lightning fails the photosensitivity test, so cap it at three flashes per second."
**Related:** accessibility requirements, pre-certification testing, post-processing
**Plain:** A test that looks for flashing or flickering scenes that could cause seizures.
**Simple:** Checking a stage show's strobe lights before the audience is let in.

### console loudness target (integrated loudness target)
**Meaning:** A recommended average loudness for the whole game mix, so players need not reach for the remote between titles. Sony's published recommendation for home consoles is about -24 LUFS, measured over at least 30 minutes of typical play, with a true peak limit of -1 dBTP.
**Usage:** "We measure at -19, so bring the music bus down to meet the console loudness target."
**Related:** loudness normalization, audio requirements, dynamic range
**Plain:** A recommended average volume, so that one game isn't suddenly much louder than the next.
**Simple:** Neighbours agreeing on a party volume so that no house drowns out the others.

### Steam Machine Verified (Steam Machine compatibility rating)
**Meaning:** Valve's compatibility rating for its SteamOS living-room PC, extending the Steam Deck programme. Games need full controller support and a playable 30 frames per second at 1080p in the default configuration. A game that is Verified on Steam Deck is also Verified here.
**Usage:** "We're Deck Verified, so Steam Machine Verified comes with it, but test the 1080p default anyway."
**Related:** Steam Deck Verified, SteamOS, Proton, controller support
**Plain:** A label in the Steam shop that says a game runs well on Valve's small living-room computer.
**Simple:** A sticker on a pan that says it has been tested on this type of cooker.
