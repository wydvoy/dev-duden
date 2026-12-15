# Certification

### certification (platform certification, compliance testing)
**Meaning:** The platform holder's formal verification that a game meets technical, legal and quality requirements before release. Passing certification is a gate to store publication, not a suggestion.
**Usage:** "Certification blocked the launch until the suspend crash was fixed and resubmitted."
**Related:** TRC, TCR, submission, testkit

### Technical Requirements Checklist (TRC)
**Meaning:** A platform's published set of mandatory technical requirements covering stability, saves, input, networking, localisation and system integration. Exact lists are platform-specific and versioned.
**Usage:** "Map every TRC item to an owner before the first submission."
**Related:** certification, TCR, XR, compliance

### Technical Certification Requirements (TCR)
**Meaning:** The certification requirements document used by a platform holder as the checklist for approval. TCR items are tested by platform testers against submitted builds.
**Usage:** "That TCR clause on save-slot deletion finally explains the failed test."
**Related:** TRC, certification, test cases, submission

### XR (Extended Requirements)
**Meaning:** Additional certification requirements beyond the base checklist, often covering accessibility, online behaviour or regional rules. XR items are easy to miss because they sit outside the core list.
**Usage:** "We passed the base list but failed XR on controller remapping, so add it to the tracker."
**Related:** TRC, TCR, certification, accessibility

### certification test case (cert case, test-kit case)
**Meaning:** A single platform-authored scenario verifying one requirement, with steps, expected results and pass criteria. Testers run them identically against every submission.
**Usage:** "Reproduce certification test case 4.12 locally before asking for a retest."
**Related:** TRC, TCR, compliance testing, automated checks

### compliance testing
**Meaning:** Systematic checking of a build against platform requirements, usually on testkits by the platform holder or an approved lab. It complements, and does not replace, the studio's own QA.
**Usage:** "Compliance testing found the offline save bug our online-heavy QA never hit."
**Related:** certification, testkit, QA, submission

### submission (title submission, cert submission)
**Meaning:** Delivering a candidate package, metadata and supporting materials to the platform holder for certification and store release. A submission freezes a build until a verdict returns.
**Usage:** "Freeze the submission build; patches restart the review clock."
**Related:** certification, gold master, package, submission portal

### submission portal (partner portal)
**Meaning:** The platform holder's secure web system for accounts, SDK downloads, submissions, reports and sales data. All formal communication with certification flows through it.
**Usage:** "Read the failure report in the submission portal, not the email summary."
**Related:** developer account, certification report, waiver, resubmission

### gold master (final master, GM)
**Meaning:** The exact package build intended for manufacturing or store publication after certification. Any change after gold master approval creates a new submission.
**Usage:** "No code changes after gold master approval without a new certification pass."
**Related:** submission, master build, store packaging, day-one patch

### master build (release candidate, RC build)
**Meaning:** A late build functionally complete and intended to become the gold master after fixes. Teams distinguish RCs from daily builds by test scope and change freeze.
**Usage:** "This master build goes to certification; feature branches merge after the verdict."
**Related:** gold master, release candidate, change freeze, submission

### release candidate (RC)
**Meaning:** A candidate build expected to ship if certification and final QA pass, often the submission itself. A failed candidate spawns a new RC rather than a patch to the old one.
**Usage:** "Tag the release candidate and build the submission package from that tag only."
**Related:** master build, gold master, submission, build reproducibility

### certification report (failure report)
**Meaning:** The platform holder's itemised verdict listing passed and failed requirements with reproduction steps. Vague reports get clarification requests through the portal.
**Usage:** "The certification report blames save handling, not the crash the team chased all week."
**Related:** submission portal, TCR, waiver, resubmission

### pass/fail verdict (certification verdict)
**Meaning:** The platform decision approving or rejecting a submission for release. A fail returns specific defects; a pass usually carries conditions about patches and later builds.
**Usage:** "A pass/fail verdict with conditions still lets us set the launch date."
**Related:** certification report, submission, waiver, conditional pass

### conditional pass
**Meaning:** Approval granted while listed minor defects remain, provided they are fixed in a specified patch or by a deadline. It is not permission to ignore the items.
**Usage:** "Accept the conditional pass only after legal confirms the rating note fix window."
**Related:** pass/fail verdict, waiver, day-one patch, certification

### waiver request (certification waiver, exception request)
**Meaning:** A formal ask to ship despite failing a specific requirement, with justification, risk analysis and often a fix commitment. Waivers are discretionary and require platform approval in the portal.
**Usage:** "File the waiver request with video evidence instead of arguing in email."
**Related:** certification report, platform holder, risk, submission portal

### resubmission (re-submission)
**Meaning:** Sending a corrected build after a certification failure, with a report addressing each failed item. Resubmissions are queued like new submissions and may repeat full testing.
**Usage:** "The resubmission must include fixes for all three failed cases or it bounces immediately."
**Related:** submission, certification report, regression testing, gold master

### delta submission (incremental submission)
**Meaning:** A resubmission scoped to changed requirements when only a patch or minor fix changed. The platform decides how much retesting a delta submission receives.
**Usage:** "Request a delta submission for the text-only fix; the gameplay build is unchanged."
**Related:** resubmission, patch, certification scope, regression

### full submission (full cert pass)
**Meaning:** A complete certification run over the whole requirement set for a new title or major build. Full passes are longer and stricter than delta checks.
**Usage:** "A full submission after an engine upgrade is safer than re-arguing every delta."
**Related:** delta submission, certification, regression testing, submission

### certification slot (cert queue, submission slot)
**Meaning:** Booked capacity in the platform holder's test queue for a submission. Slots are scheduled around milestones and can bottleneck launch dates.
**Usage:** "Our certification slot moved a week, so the marketing beat has to move too."
**Related:** submission, scheduling, launch planning, queue

### crash-free requirement
**Meaning:** The expectation that a title must not crash across defined flows, soak sessions and system events. A single reproducible crash can fail an otherwise complete submission.
**Usage:** "The crash-free requirement failed us on the suspend-under-load soak, not on normal play."
**Related:** stability, soak testing, suspend handling, certification

### soak testing (endurance testing)
**Meaning:** Long-duration running to surface leaks, fragmentation and rare-event failures invisible in short sessions. Certification soaks target exactly the bugs quick QA misses.
**Usage:** "Soak testing caught a handle leak at hour six that short plays never reached."
**Related:** stability, handle budget, memory leaks, certification

### stability testing
**Meaning:** Repeated and varied execution to confirm a build does not crash, hang or corrupt state. Console stability includes lifecycle churn, not just gameplay hours.
**Usage:** "Stability testing now includes fifty suspend/resume cycles per run."
**Related:** soak testing, crash-free requirement, lifecycle, QA

### hang detection (freeze detection)
**Meaning:** Platform or tester identification of a build that stops responding without crashing. Hangs often fail certification as severely as crashes.
**Usage:** "Hang detection flagged the loading screen spin as a failed submission."
**Related:** stability, watchdog, deadlock, certification

### infinite loading (stuck loading screen)
**Meaning:** A load that never completes because assets, network or save operations deadlock silently. Certification treats endless loading as a hang failure.
**Usage:** "Infinite loading after resume traced to a network retry that never timed out."
**Related:** hang detection, loading, network errors, timeouts

### suspend handling test
**Meaning:** Certification scenarios suspending and resuming a title through dashboard, power and account events. Every suspend path must preserve state and restore cleanly.
**Usage:** "Pass the suspend handling test with network play active, not only in offline menus."
**Related:** suspend/resume, lifecycle, certification test cases, quick resume

### save data requirements
**Meaning:** Rules that saves must survive crashes, power loss, suspend termination and storage pressure without corruption. Corrupt or vanished progress is a classic cert failure.
**Usage:** "Save data requirements failed our build because the temp file became the real save."
**Related:** save integrity, atomic writes, storage quota, certification

### save corruption (corrupted save)
**Meaning:** Irrecoverable or unreadable save data caused by torn writes, version mismatches or interrupted updates. Platforms expect detection and graceful handling, not a crash.
**Usage:** "Save corruption after yanking power traced to writing the save in place, not atomically."
**Related:** save data requirements, atomic save, power loss, recovery

### atomic save (safe save write)
**Meaning:** Writing a save so either the complete old or complete new state survives any interruption. Atomic writes use staging files, checksums and ordered rename or commit operations.
**Usage:** "Make the save atomic: write, flush, verify, then swap the slots."
**Related:** save corruption, save integrity, power loss, storage

### network error handling (offline behaviour)
**Meaning:** The required graceful behaviour when connections fail, drop or are unavailable, including messages and retry policy. Certification deliberately breaks networks mid-session.
**Usage:** "Network error handling failed when the cable pull froze the shop flow."
**Related:** certification test cases, offline mode, retry policy, timeouts

### connection loss (network disconnect)
**Meaning:** Mid-session loss of the platform or game-server connection, distinct from never connecting. Titles must distinguish the two and preserve local progress.
**Usage:** "Simulate connection loss at match end; that is where rewards used to vanish."
**Related:** network error handling, session expiry, offline mode, autosave

### mandatory update handling (forced patch)
**Meaning:** The requirement to handle platform or game updates that block play until installed. Titles must detect, explain and route to the update flow instead of erroring.
**Usage:** "Mandatory update handling must survive launching from a suspended state."
**Related:** day-one patch, system update, package versions, store

### version compatibility (save/package compatibility)
**Meaning:** The obligation for a build to handle saves and content created by other versions gracefully. Incompatible data must migrate or fail with a clear message.
**Usage:** "Version compatibility testing loads a launch save into the patched build."
**Related:** save migration, patching, backward compatibility, certification

### input requirements
**Meaning:** Certification rules for controllers, disconnected pads, remapping and default bindings. A title must remain navigable under platform input events at all times.
**Usage:** "Input requirements failed us when pad disconnect left the menu unreachable."
**Related:** controller handling, accessibility, suspend/resume, TRC

### controller disconnect (pad disconnect handling)
**Meaning:** Losing the active input device mid-play, which must pause safely and allow reconnection or profile switching. Console titles cannot assume the PC keyboard fallback exists.
**Usage:** "Controller disconnect during a cutscene must not skip the cutscene or crash."
**Related:** input requirements, lifecycle, primary user, certification

### display requirements
**Meaning:** Rules for supported resolutions, aspect ratios, overscan and safe-area text placement on televisions of varying quality. Text outside the safe area is a common failure.
**Usage:** "Display requirements pushed our HUD text inside the conservative safe area."
**Related:** platform graphics, safe area, overscan, localisation

### safe area (title-safe area)
**Meaning:** The central portion of the picture guaranteed visible on all displays after overscan cropping. Critical text and prompts belong inside it.
**Usage:** "Move the subtitles into the safe area or certification will flag them cropped."
**Related:** display requirements, overscan, UI layout, localisation

### overscan
**Meaning:** Television cropping of picture edges historically, now mostly a safe-area design constraint. PC monitors show the full frame; living-room displays may not.
**Usage:** "Dashboard overlays plus overscan hid our button prompts, so shrink the HUD."
**Related:** safe area, display output, television, UI

### audio requirements
**Meaning:** Certification expectations for output levels, ducking under system sounds, voice chat and suspend silence. Games must never blast audio over dashboard or suspend transitions.
**Usage:** "Audio requirements failed the build because music kept playing while suspended."
**Related:** suspend handling, voice chat, mixing, system OS

### audio ducking (ducking under system audio)
**Meaning:** Reducing game audio volume when system sounds, voice chat or notifications take priority. Platforms expect prompt ducking on focus loss.
**Usage:** "Audio ducking must engage within a frame of the voice-chat overlay opening."
**Related:** audio requirements, suspend/resume, voice chat, mixing

### localisation requirements
**Meaning:** Obligations to support required languages, fonts, text expansion and regional formatting in shipped builds. Untranslated or overflowing text fails certification in each region.
**Usage:** "Localisation requirements need font fallback for every shipped language at submission."
**Related:** region codes, text expansion, safe area, store metadata

### language selection (system language)
**Meaning:** The user's console language setting that titles must honour before any in-game choice. Platform rules often require respecting it on first launch.
**Usage:** "First launch must follow system language, not our saved PC test default."
**Related:** locale handling, localisation, user settings, certification

### accessibility requirements
**Meaning:** Certification or platform guidelines for subtitles, remapping, colour contrast, text size and alternative input. Scope varies by platform and period but is increasingly mandatory.
**Usage:** "Accessibility requirements now cover remappable buttons, so wire the mapper through every menu."
**Related:** XR, input requirements, subtitles, localisation

### age rating (content rating)
**Meaning:** The official classification, such as age-based board ratings, required before a game can be sold in a region. Ratings are obtained from rating bodies and declared in store metadata.
**Usage:** "The age rating certificate must match the submitted build's content exactly."
**Related:** store packaging, region codes, content descriptors, legal

### content descriptors (rating descriptors)
**Meaning:** Standard labels describing violence, language, gambling or other content factors behind an age rating. They must accurately describe the submitted game.
**Usage:** "Content descriptors missed the simulated gambling, so resubmit the rating evidence."
**Related:** age rating, store metadata, legal review, certification

### black screen failure (failure to display)
**Meaning:** Launching to a permanently black or frozen first frame, a severe certification defect signalling GPU or display initialisation failure. It fails submissions immediately.
**Usage:** "The black screen failure only happened on the retail testkit's display mode."
**Related:** hang detection, display requirements, GPU initialisation, crash

### first-frame failure
**Meaning:** Failure to present a correct initial frame within the allowed launch window. Platforms measure time-to-first-frame as part of launch quality.
**Usage:** "First-frame failure on the older model traced to shader compilation at boot."
**Related:** launch performance, shader compilation, cold boot, certification

### boot time requirement (launch time limit)
**Meaning:** Platform expectations for maximum time from launch selection to interactive title screen. Excessive splash or loading time can fail certification.
**Usage:** "The boot time requirement limits our unskippable intro on cold launch."
**Related:** cold boot, first-frame failure, loading optimisation, performance

### performance certification expectations
**Meaning:** Minimum frame-rate, hitch and responsiveness bars a platform expects at submission, even without a single published number. Consistently poor pacing draws failure reports.
**Usage:** "Performance certification expectations failed the build despite a passing average frame rate."
**Related:** hardware budgets, frame pacing, frame-rate, certification

### frame-rate requirement (minimum frame rate)
**Meaning:** A platform or publisher bar for sustained rendering rate under defined scenes. Average rates hide hitches that certification testers reliably notice.
**Usage:** "The frame-rate requirement is judged on the worst checkpoint, not the menu average."
**Related:** performance certification, frame pacing, hardware budgets, certification

### memory certification (memory ceiling tests)
**Meaning:** Platform verification that a title stays within its allocated RAM and storage budgets across play, suspend and streaming peaks. Peak measurement matters more than idle size.
**Usage:** "Memory certification caught the streaming peak that idle menus never trigger."
**Related:** physical memory budget, hardware budgets, testkit, peak usage

### storage requirement (install size limits)
**Meaning:** Platform limits and expectations for installed package size, mandatory installs and download data. Oversize packages can fail store or certification review.
**Usage:** "The storage requirement forced us to split audio into a downloadable pack."
**Related:** package size, install optimisation, store packaging, hardware budgets

### online requirements (network service requirements)
**Meaning:** Rules for titles using platform online services, including sign-in, privacy, graceful degradation and entitlement messaging. Offline-capable modes must still be tested.
**Usage:** "Online requirements demand clear messaging when sign-in fails at launch."
**Related:** platform services, account system, network error handling, privacy

### privacy requirements (user data requirements)
**Meaning:** Platform rules governing personal data, chat, voice, analytics and user-generated content. Violations can block certification regardless of technical quality.
**Usage:** "Privacy requirements blocked voice chat until consent and moderation were wired."
**Related:** parental controls, user-generated content, account system, legal

### user-generated content requirements (UGC rules)
**Meaning:** Certification obligations for hosting, filtering and reporting player-created content and communication. Platforms hold publishers responsible for their titles' UGC paths.
**Usage:** "User-generated content requirements need a report-and-block path before submission."
**Related:** privacy requirements, moderation, online services, certification

### advertising and branding rules
**Meaning:** Platform constraints on logos, splash screens, cross-promotion and third-party trademarks in a title and its metadata. Unapproved branding can fail legal review.
**Usage:** "Advertising and branding rules removed the rival store badge from the pause menu."
**Related:** legal review, store metadata, splash screen, certification

### splash screen requirements
**Meaning:** Rules on duration, skippability and content of logos shown at launch, including platform and rating marks. Timed splash sequences are a PC habit consoles restrict.
**Usage:** "Splash screen requirements cap the logo sequence and forbid blocking input."
**Related:** boot time, first-frame failure, branding, certification

### legal review (platform legal check)
**Meaning:** Platform examination of a title and store listing for trademark, rating, privacy and regional-law compliance. Legal findings arrive alongside technical certification results.
**Usage:** "Legal review flagged the unlicensed font before technical testing even started."
**Related:** certification report, age rating, privacy requirements, store metadata

### regional submission (per-region certification)
**Meaning:** Meeting differing legal, rating and localisation requirements for each sales region. A build approved in one region may need changes for another.
**Usage:** "Regional submission split the build language set by rating territory."
**Related:** region codes, age rating, localisation, store packaging

### certification lab (external test lab)
**Meaning:** An approved external laboratory that runs compliance testing for publishers. Labs use the same testkits and checklists but add scheduling and cost considerations.
**Usage:** "Book the certification lab early; their queue aligns with every publisher's milestone."
**Related:** compliance testing, testkit, scheduling, submission

### pre-certification testing (pre-submission testing)
**Meaning:** Studio-side testing modelled on platform requirements before formal submission. Good pre-certification catches cheap failures before they consume a submission slot.
**Usage:** "Pre-certification testing runs the full TRC list on a testkit every Friday."
**Related:** certification, internal QA, compliance testing, testkit

### internal QA (host QA versus kit QA)
**Meaning:** The studio's own quality assurance, split between PC host testing and on-console kit testing. Console-only defects need kit QA, however good host coverage looks.
**Usage:** "Internal QA signs the kit build separately; host passes do not count toward cert readiness."
**Related:** QA, testkit, devkit, host build

### automated cert checks (automated compliance)
**Meaning:** Platform-run static and runtime analyses checking packages, symbols, assets and common rule violations before human testing. Obvious failures are rejected without a full slot.
**Usage:** "Automated cert checks rejected the package for a missing rating icon two minutes in."
**Related:** certification, package validation, submission portal, static analysis

### package validation (submission package checks)
**Meaning:** Automated verification of package format, signatures, metadata and content rules at upload. Failing validation prevents a submission from entering the queue.
**Usage:** "Package validation found an unsigned patch file before it wasted a cert slot."
**Related:** automated cert checks, signing, store packaging, submission

### symbolic link content (package content violations)
**Meaning:** Symbolic links, absolute paths or disallowed files inside a submission package. Console packages are hermetic, and anything escaping the package root is rejected.
**Usage:** "Remove the symbolic link content; the packer must copy real files into the package."
**Related:** package validation, sandboxing, store packaging, security

### debug code in retail build (retail build hygiene)
**Meaning:** Debug menus, cheat codes, logging endpoints and test hooks accidentally shipped in a retail package. Platforms scan for and reject retail builds carrying development backdoors.
**Usage:** "Debug code in the retail build failed automated checks, even behind a flag."
**Related:** retail kit, security, automated cert checks, build configuration

### cheat code policy (retail cheat restrictions)
**Meaning:** Platform limits on hidden cheats and debug unlocks in retail titles, especially where they affect achievements or online fairness. Some platforms forbid or tightly scope them.
**Usage:** "The cheat code policy means our PC god-mode key cannot ship enabled on consoles."
**Related:** achievements, online fairness, retail build, certification

### achievement/trophy compliance
**Meaning:** Requirements that platform awards trigger correctly, without debug shortcuts, across accounts and offline queues. Broken award sync is a certification defect.
**Usage:** "Achievement/trophy compliance failed because debug unlocks voted on the test account."
**Related:** platform services, trophies, offline queue, entitlement

### save-slot requirements (save slot rules)
**Meaning:** Platform expectations for visible save slots, deletion confirmations and corruption messaging. Hidden or undeletable saves frustrate users and fail checks.
**Usage:** "Save-slot requirements require a clear delete confirmation outside the autosave flow."
**Related:** save data, user interface, storage quota, certification

### autosave requirements
**Meaning:** Expectations that progress is preserved at reasonable points without user-managed saves only. Titles must communicate autosave state in understandable language.
**Usage:** "Autosave requirements mean the HUD icon appears whenever we write, no exceptions."
**Related:** save data, suspend handling, user interface, certification

### power-loss safety
**Meaning:** The expectation that yanking power, battery death or system shutdown mid-write cannot corrupt saves or installs. Platforms test abrupt power loss deliberately.
**Usage:** "Power-loss safety is why the save uses two slots with checksums."
**Related:** atomic save, save corruption, certification test cases, storage

### install completeness (mandatory install rules)
**Meaning:** Rules about what must be installed before play versus streamed or downloaded, including offline first-launch capability. A title that cannot start offline may fail.
**Usage:** "Install completeness requires the campaign playable from the disc install alone."
**Related:** package format, streaming, offline mode, store packaging

### language pack submission
**Meaning:** Submitting regional language content as separate packs that must certify with the base package. Mismatched packs fail version checks at install.
**Usage:** "The language pack submission was rejected for mismatching the base package version."
**Related:** localisation, DLC packaging, package versioning, region codes
