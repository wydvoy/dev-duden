# Store and Distribution

### Google Play Console
**Meaning:** Google's developer portal for publishing Android apps, managing releases, pricing, and analytics. Play Console governs tracks, policies, and payments.
**Usage:** "Create the production release in Play Console and start the rollout."
**Related:** App Bundle, Release Track, Play Integrity, Data Safety
**Plain:** Google's website where developers publish Android apps and manage releases, prices and statistics. It controls test groups, policy checks and payments.
**Simple:** You upload your new game version in one dashboard, set it free, and press the button to send it to players.

### App Review (Apple)
**Meaning:** Apple's human-plus-automated review of submitted apps against the App Store Review Guidelines. Review typically takes 24-48 hours per submission.
**Usage:** "App Review rejected us for the missing account-deletion flow."
**Related:** Guidelines, Rejection, Expedited Review, Resolution Center
**Plain:** Apple's check of each submitted app, by people and automated tools, against its published rules. An app must pass before it appears on the App Store.
**Simple:** You submit your to-do app; a reviewer finds users can't delete their accounts, and sends it back for fixing.

### Review Guidelines (App Store Review Guidelines)
**Meaning:** Apple's published rules covering safety, performance, business, design, and legal compliance. Guideline 4.2 (minimum functionality) and 5.1.1 (privacy) cause frequent rejections.
**Usage:** "Guideline 4.2 flagged the web-wrapper build as spam."
**Related:** App Review, Policy, Rejection Reasons, Minimum Functionality
**Plain:** Apple's published rules apps must follow, covering safety, performance, business, design and legal matters. Apps rejected in review are usually pointed to a specific numbered rule they broke.
**Simple:** Your app just shows a website inside a frame, and Apple's rulebook says that's too little, so it's rejected.

### Resolution Center
**Meaning:** Apple's in-portal messaging thread for review rejections and responses. Developers reply with fixes, notes, or appeals inside the same submission.
**Usage:** "Reply in Resolution Center with the demo credentials and a video."
**Related:** App Review, Rejection, Appeal, Review Notes
**Plain:** A message thread inside Apple's developer website where reviewers explain rejections and developers reply. Developers send fixes, explanations or appeals within the same submission.
**Simple:** The reviewer writes "we can't log in"; you reply in the same thread with a test login and a short video.

### Review Notes (Notes for Review)
**Meaning:** Developer-supplied explanations, demo accounts, and activation steps for reviewers. Clear review notes cut rejection cycles dramatically.
**Usage:** "Put the test account and unlock steps in the review notes."
**Related:** App Review, Demo Account, Metadata, Submission
**Plain:** Information a developer gives reviewers, such as test accounts, explanations and steps to unlock features. Clear notes help reviewers check the app without sending it back.
**Simple:** You add a note: "Log in as test@example.com, then tap the gear three times to see the hidden menu."

### Expedited Review
**Meaning:** Apple's faster review lane for time-sensitive fixes and events, granted on request. Expedited reviews still enforce the full guidelines.
**Usage:** "Request expedited review: the outage fix can't wait two days."
**Related:** App Review, Urgent Fix, Submission, SLA
**Plain:** Apple's faster review option for urgent fixes or time-limited events, given when the developer asks. The app must still follow all the usual rules.
**Simple:** Your app crashes for everyone, so you ask Apple to review the fix first; it still gets fully checked.

### Release Track (Play)
**Meaning:** Play channels (internal, closed, open, production) controlling who receives builds. Tracks sequence testing before general availability.
**Usage:** "Promote the build from closed testing to the production track."
**Related:** Closed Testing, Staged Rollout, Internal Testing, Open Testing
**Plain:** Google Play's delivery groups, from internal testers through closed and open tests to everyone, controlling who gets each version. A version moves through them step by step before reaching all users.
**Simple:** A new game version goes first to the team, then to invited friends, then to volunteers, and finally to everyone.

### Internal Testing (Play)
**Meaning:** Play's fastest track delivering builds to listed testers within minutes without review. Internal testing suits CI artifacts and smoke tests.
**Usage:** "Send every CI build to internal testing for the team."
**Related:** Release Track, Closed Testing, Tester List, App Bundle
**Plain:** Google Play's quickest test group, delivering builds within minutes to a listed set of testers without waiting for review. It suits automatically built versions and quick checks.
**Simple:** You finish a change at lunch, and ten minutes later your teammates' phones already have the new version to try.

### Closed Testing (Play)
**Meaning:** Play's track distributing builds to named testers before production, requiring minimum tester counts for new personal accounts. Closed tests catch policy and crash issues early.
**Usage:** "Run two weeks of closed testing to satisfy the new-account rule."
**Related:** Release Track, Open Testing, Production, Tester Management
**Plain:** A Google Play test track that sends builds to invited testers before public release, catching policy and crash problems early. New personal accounts must recruit a minimum number of testers.
**Simple:** Invited friends play the new game and hit a crash, which gets fixed before anyone else can download it.

### Open Testing (Play)
**Meaning:** Play's public beta track anyone can join from an opt-in link. Open testing gathers broad feedback before production rollout.
**Usage:** "Open the beta to the community through the open testing link."
**Related:** Closed Testing, Production, Beta, Feedback
**Plain:** A public beta on Google Play that anyone can join through a sign-up link. It gathers feedback from many people before the full release.
**Simple:** You post a link on your forum; anyone who taps it gets the beta version before the official launch.

### Staged Rollout (Phased Release)
**Meaning:** Releasing to a growing percentage of users over days to catch crashes at limited blast radius. iOS phased release ramps 1% daily over seven days.
**Usage:** "Pause the staged rollout at 10%: crash reports are spiking."
**Related:** Phased Release, Gradual Rollout, Halt Rollout, Percentage Rollout
**Plain:** Releasing a new version to a growing share of users over several days, so problems affect only a few people at first. It allows spotting crashes before everyone has the update.
**Simple:** Only a handful of players get the update on Monday; more get it each day, unless crash reports start piling up.

### Phased Release (Apple)
**Meaning:** App Store Connect's automatic seven-day ramp from 1% to 100% of users. Developers can pause or resume the ramp daily.
**Usage:** "Enable phased release so a bad build only hits 1% on day one."
**Related:** Staged Rollout, Release Ramp, Pause, Monitoring
**Plain:** Apple's automatic seven-day release that starts with a small share of users and grows until everyone gets the update. Developers can pause or resume it.
**Simple:** Your update reaches only a few people on day one, and by day seven it reaches everyone, unless you pause it.

### Halt / Pause Rollout
**Meaning:** Stopping a staged rollout's progression while investigating issues. Pausing preserves the current percentage without advancing.
**Usage:** "Halt the rollout until the hotfix clears closed testing."
**Related:** Staged Rollout, Rollback, Incident Response, Monitoring
**Plain:** Stopping a gradual release from reaching more users while a problem is investigated. Users who already have the update keep it, and the share stays where it was.
**Simple:** Half the players have the new version when crashes appear; you hit Pause, and the other half keep the old one.

### Rollback / Release Rollback
**Meaning:** Reverting production users to the previous stable build. Play supports quick rollback to the last good release.
**Usage:** "Rollback production to yesterday's build while we debug."
**Related:** Halt Rollout, Previous Release, Hotfix, Incident
**Plain:** Sending users back to the previous working version of the app after a bad release. Google Play lets developers quickly return to the last good release.
**Simple:** Today's update breaks checkout, so you switch everyone back to yesterday's version while you fix it.

### Managed Publishing (Play)
**Meaning:** The Play setting holding approved releases until the developer manually publishes. Managed publishing separates review approval from release timing.
**Usage:** "Keep managed publishing on so Friday approvals don't ship Friday night."
**Related:** Review, Release Timing, Production Track, Scheduling
**Plain:** A Google Play setting that keeps approved versions waiting until the developer publishes them by hand. Passing review and going live become separate decisions.
**Simple:** The update is approved Friday afternoon, but it sits waiting until you press Publish on Monday morning.

### Pre-Register / Coming Soon (Play)
**Meaning:** Play listings that collect interest before launch, enabling install on release day. Pre-registration builds an install base for launch spikes.
**Usage:** "Open pre-registration two weeks before the launch date."
**Related:** Product Page, Launch, Wishlist, Release Date
**Plain:** Google Play store pages that let people sign up before an app launches, so it can install on release day. This builds a crowd of users ready for launch.
**Simple:** You tap "Pre-register" for a new game, and on launch day it downloads to your phone automatically.

### Product Page (Store Listing)
**Meaning:** The public store page: title, screenshots, description, ratings, and policy disclosures. Listings are localized per market and A/B tested.
**Usage:** "Localize the product page screenshots for the German market."
**Related:** Metadata, Localization, Screenshots, ASO
**Plain:** The public app store page showing the app's title, screenshots, description, ratings and privacy information. Developers translate it for each country and test different versions of it.
**Simple:** Before downloading a puzzle game, you scroll through its pictures, read its description, and check its star rating.

### App Store Optimization (ASO)
**Meaning:** Optimizing title, keywords, and visuals for store search ranking and conversion. ASO treats the listing as a landing page under constant test.
**Usage:** "ASO test: new first screenshot lifted conversion 8%."
**Related:** Product Page, Keywords, Icon Test, Conversion Rate
**Plain:** Improving an app's store title, keywords and images so it ranks higher in store search and more visitors install it. The store page is treated like an advertisement that is always being tested.
**Simple:** You swap the first screenshot for a brighter one, and more people who see the page tap Install.

### Custom Product Page (Apple)
**Meaning:** Alternate App Store product pages per campaign, feature, or audience segment. Custom pages tailor messaging without changing the default listing.
**Usage:** "Launch a custom product page for the holiday campaign link."
**Related:** Product Page, Deep Link, Campaign, In-App Events
**Plain:** Extra versions of an App Store page made for a specific ad campaign, feature or group of people. Each can show different text and images without changing the main page.
**Simple:** People tapping the holiday ad see a snowy store page, while everyone else sees the usual one.

### In-App Events (Apple)
**Meaning:** Timed promotional events (quests, live streams, sales) surfaced on product pages. In-app events drive re-engagement from the store itself.
**Usage:** "Schedule the tournament as an in-app event for Friday."
**Related:** Product Page, Engagement, Metadata, Promotion
**Plain:** Time-limited happenings inside an app, like challenges, live streams or sales, advertised on its App Store page. They encourage people to come back to the app from the store.
**Simple:** The App Store shows a banner: "Weekend tournament starts Friday," and you reopen the game you'd forgotten.

### Preview Video / App Preview
**Meaning:** A short video on the store page demonstrating the app in use. Previews must capture real gameplay/UI per store rules.
**Usage:** "Replace the app preview: reviewers flagged the fake UI capture."
**Related:** Product Page, Screenshots, Video Requirements, Metadata
**Plain:** A short video on the app store page showing the app being used. Store rules require it to show the real app, not made-up screens.
**Simple:** Before downloading, you watch a short clip of someone actually playing the game, not a cartoon trailer.

### Screenshot Requirements
**Meaning:** Store rules on size, count, and device classes for screenshots. Mis-sized or device-mismatched screenshots cause metadata rejections.
**Usage:** "The 6.9-inch screenshots are missing, so the listing is incomplete."
**Related:** Product Page, Device Classes, Metadata, Localization
**Plain:** App store rules about the size, number and device types of screenshots. Wrong sizes or the wrong device's screenshots get the store information rejected.
**Simple:** Your app page is held back because you uploaded small-phone pictures but none for the big phone the store asks for.

### Age Rating (IARC / Apple Age Bands)
**Meaning:** Content ratings assigned by questionnaire (violence, gambling, mature themes) controlling storefront visibility. Ratings map differently per region.
**Usage:** "Update the age rating questionnaire for the new gambling mechanic."
**Related:** Content Rating, IARC, Questionnaire, Regional Ratings
**Plain:** A content rating, based on a questionnaire about things like violence, gambling or mature themes, that controls who can see and download the app in each store. Ratings differ between regions.
**Simple:** You add a betting minigame, answer the questions again, and the game becomes hidden from younger users' store.

### Content Rating (IARC)
**Meaning:** The International Age Rating Coalition questionnaire producing ratings per territory from one submission. IARC ratings feed both Play and other stores.
**Usage:** "Complete the IARC questionnaire once; Play derives regional ratings."
**Related:** Age Rating, Questionnaire, Territory Ratings
**Plain:** A single questionnaire from an international age-rating group that produces age ratings for many regions at once. Google Play and some other stores use these ratings.
**Simple:** You fill in one survey about your game's content, and it gets the right age label in many countries.

### Data Safety (Play)
**Meaning:** Play Console's disclosure of data collected, shared, purposes, and security practices. Data Safety must match actual SDK behavior.
**Usage:** "Declare the analytics SDK's device ID in Data Safety or face removal."
**Related:** Privacy Label, Data Collection, SDK Declaration, Policy
**Plain:** Google Play's section where developers state what user data their app collects and shares, why, and how it is protected. This must match what the app and its built-in add-ons really do.
**Simple:** A store page shows "collects location, not shared," and that has to be true for the app's hidden add-ons too.

### Data Collection Declaration
**Meaning:** The formal statement of what user data an app and its SDKs collect, share, and retain. Declarations are audited against binary behavior.
**Usage:** "Audit every SDK against the data collection declaration."
**Related:** Data Safety, SDK Inventory, Privacy, Accuracy
**Plain:** A formal statement of what user data an app and its built-in add-ons collect, share and keep. Stores check these statements against what the app really does.
**Simple:** You list "email address, kept for login only," and the store checks your app isn't quietly sending more.

### SDK Inventory / SDK Declaration
**Meaning:** The list of third-party SDKs embedded in the app and their data practices. Both stores increasingly require SDK-level declarations.
**Usage:** "The SDK inventory missed the attribution SDK added last sprint."
**Related:** Third-Party SDK, Data Safety, Privacy Manifest, Dependencies
**Plain:** A list of the outside code kits (SDKs, ready-made add-ons from other companies) inside an app, and what data each one handles. Both major app stores increasingly require these details.
**Simple:** You list every borrowed piece in your app, like the ad tool and crash reporter, and what each one collects.

### Account Deletion Requirement
**Meaning:** Apple and Google rules requiring in-app account deletion when account creation is supported. Deletion must remove data, not just disable login.
**Usage:** "Add the account deletion flow: review rejects account apps without it."
**Related:** Guideline 5.1.1(v), Privacy, Data Deletion, Account Settings
**Plain:** If an app lets people create an account, Apple and Google require it to also let them delete that account inside the app. Deleting must actually erase their data, not just block signing in.
**Simple:** You sign up for a recipe app. Later you tap Delete Account in settings, and your saved recipes and profile are truly erased.

### Kids Category / Designed for Families
**Meaning:** Store programs for children with stricter ads, data, and design rules. Kids-category apps face additional review and monetization limits.
**Usage:** "Designed for Families bans personalized ads in our kids' mode."
**Related:** Age Rating, COPPA, Ads Policy, Family Policy
**Plain:** App stores run special programs for apps made for children. Those apps must follow stricter rules about ads, collecting information and design, and they get extra review and limits on how they make money.
**Simple:** A coloring app for six-year-olds shows no ads based on what the child taps, and never asks for their home address.

### Teacher / Education Distribution
**Meaning:** Store channels for schools: Apple School Manager volume purchasing, Google Play education collections. Education distribution adds management controls.
**Usage:** "Deploy through Apple School Manager to the district devices."
**Related:** Volume Purchasing, MDM, Education, Bulk Deployment
**Plain:** App stores offer special channels for schools to buy apps in bulk and send them to students' devices. These channels also give schools extra controls over how the apps are managed.
**Simple:** A school buys one reading app for every class tablet at once, and teachers decide which tablets get it.

### Managed Google Play (Android Enterprise)
**Meaning:** Google's enterprise store letting organizations approve and deploy private apps to managed devices. Managed Play controls work-profile app catalogs.
**Usage:** "Publish the internal app to Managed Google Play for field devices."
**Related:** Android Enterprise, Work Profile, Private App, MDM
**Plain:** Google's store for companies, where an organization picks which apps, including private in-house ones, its managed work phones can install. It controls the app list shown in a phone's separate work section.
**Simple:** A delivery company's drivers open the work section of their phones and see only the route app and the company's own tools.

### Private App (Play)
**Meaning:** An Android app published only to an organization via Managed Google Play, invisible to consumers. Private apps skip public-store review.
**Usage:** "Ship the warehouse app as a private app to the org's devices."
**Related:** Managed Google Play, Organization, Enterprise, Internal Distribution
**Plain:** An organization can distribute an Android app privately through managed Google Play. Only people in the selected organizations can find it through their work accounts.
**Simple:** You see the warehouse scanner app in your employer’s managed Play store. Searching the public store from your personal account doesn’t show it.

### Volume Purchasing (Apple Business/School Manager)
**Meaning:** Bulk buying and deploying apps through Apple Business or School Manager. Volume apps are pushed by MDM without redemption codes.
**Usage:** "Push the app via volume purchasing to every supervised iPad."
**Related:** MDM, Managed Distribution, Apple Business Manager, Licenses
**Plain:** A company or school buys many copies of an app at once through Apple's business or school service. Its device management tool then installs them on devices directly, with no codes to type in.
**Simple:** A school pays once for thirty copies of a drawing app, and it appears on every classroom iPad overnight without anyone entering codes.

### TestFlight (Distribution)
**Meaning:** Apple's beta pipeline for internal (100) and external (10,000) testers with Feedback collection. Builds expire after 90 days in TestFlight.
**Usage:** "External TestFlight needs Beta App Review before testers see it."
**Related:** Beta App Review, Internal Testing, Feedback, Expiry
**Plain:** Apple's service for sending test versions of an app to testers before release and collecting their feedback. Team testers and outside testers have separate size limits, and each test version stops working 90 days after upload.
**Simple:** A friend gets an invite, installs your unfinished game early, and taps a button to send you a screenshot of a bug.

### Beta App Review
**Meaning:** Apple's lighter-weight review required before external TestFlight distribution. Beta review checks crashes, metadata, and guideline basics.
**Usage:** "Beta App Review cleared it in a day; external testers get it tomorrow."
**Related:** TestFlight, App Review, External Testing, Expedited
**Plain:** A lighter check Apple performs before outside testers can get a test version through TestFlight. It looks for crashes, correct store details and basic rule-following.
**Simple:** Before strangers can try your early game, a store reviewer opens it once to make sure it starts and matches its description.

### Internal vs External Testers (TestFlight)
**Meaning:** Internal testers (team members) skip beta review; external testers are public invites who require it. The groups map to risk tolerance.
**Usage:** "Internal testers get builds instantly; externals wait for beta review."
**Related:** TestFlight, Beta Review, Tester Groups, Invites
**Plain:** In TestFlight, internal testers are your own team members and get new test versions without review. External testers are invited people outside the team, and their versions must pass Apple's beta review first.
**Simple:** Your teammate gets the new test version right away, while your cousin must wait until the store approves it.

### Build Expiry (TestFlight 90-Day)
**Meaning:** TestFlight builds stop launching 90 days after upload. Expired builds force fresh uploads for continued testing.
**Usage:** "The test build expired mid-sprint: upload a fresh one."
**Related:** TestFlight, Build Versioning, Upload, Staleness
**Plain:** A test version uploaded to TestFlight stops opening 90 days after upload. To keep testing, the developer has to upload a fresh version.
**Simple:** A tester taps the game icon months later and it won't open anymore, until the developer sends a brand new test copy.

### Versioning (Marketing Version / Build Number)
**Meaning:** The pair of human version (1.2.0) and monotonically increasing build number (42). Apple and Play enforce increasing version codes per release.
**Usage:** "Bump the build number: Play rejects duplicate versionCode 41."
**Related:** versionCode, CFBundleVersion, Semantic Versioning, Release Train
**Plain:** An app carries two numbers: a version people see, like 1.2.0, and a build number that only ever goes up. The stores reject a new upload whose number doesn't go higher than before.
**Simple:** Your app shows version 2.0 to users, but behind it each upload is counted 41, 42, 43, never repeating.

### Semantic Versioning (Mobile)
**Meaning:** MAJOR.MINOR.PATCH conventions signaling breaking vs compatible changes. Mobile teams adapt semver to monthly trains plus hotfixes.
**Usage:** "Breaking API change bumps major to 3.0.0 across both stores."
**Related:** Versioning, Release Train, Changelog, Hotfix
**Plain:** A version number in three parts, major.minor.patch, where raising each part signals how big a change is: changes that break older things, compatible additions, or small fixes. Mobile teams adjust this to regular monthly releases plus urgent fixes.
**Simple:** A game goes from 2.3.1 to 2.3.2 for a tiny fix, and to 3.0.0 when old save files stop working.

### Release Train
**Meaning:** A scheduled cadence bundling features into periodic store releases. Trains trade freshness for review predictability.
**Usage:** "The feature missed the release train; it rides the next one."
**Related:** Releases, Cutoff, Cherry-Pick, Hotfix Branch
**Plain:** A fixed schedule where a team gathers whatever features are ready and releases them to the stores together at regular intervals. Features that aren't ready wait for the next scheduled release.
**Simple:** A music app ships updates on the first of each month. Dark mode isn't finished by then, so it waits for next month's update.

### Release Notes (What's New)
**Meaning:** The user-facing changelog shown on update prompts and store pages. Release notes are localized and character-limited per store.
**Usage:** "Localize the What's New notes before submitting the rollout."
**Related:** Changelog, Localization, Product Page, Update Prompt
**Plain:** The short list of changes users see on the store page and in update prompts. Each store limits its length, and it is often translated for different languages.
**Simple:** Your phone shows an update for a music app: “What's New: playlists can now be shared, and a skipping bug is fixed.”

### Expedited / Hotfix Release
**Meaning:** Out-of-band patches bypassing the normal train for critical fixes. Hotfixes still pass review but skip feature freeze.
**Usage:** "Ship a hotfix release straight to production bypassing the train."
**Related:** Expedited Review, Release Train, Rollback, Cherry-Pick
**Plain:** An urgent fix released outside the normal schedule because something serious broke. It still goes through store review but skips the usual cutoff for new features.
**Simple:** A shopping app's checkout button stops working on Friday, so the team ships just that fix the same day instead of waiting a month.

### Cherry-Pick (Release Branching)
**Meaning:** Copying selected commits onto a release branch for a targeted fix. Cherry-picks keep hotfixes minimal and reviewable.
**Usage:** "Cherry-pick just the crash fix onto the 2.4 release branch."
**Related:** Hotfix, Release Branch, Backport, Git Cherry-Pick
**Plain:** Copying only specific chosen changes from the main work onto the version being released, to deliver one targeted fix. This keeps urgent fixes small and easy to check.
**Simple:** From a pile of ten unfinished changes, a developer pulls out just the one crash fix and adds it to the version going out.

### App Store Search Ads (Apple Search Ads)
**Meaning:** Apple's auction ads placed in App Store search results by keyword. Search Ads drive installs directly in the storefront.
**Usage:** "Bid on competitor keywords in Apple Search Ads this quarter."
**Related:** ASO, Paid Acquisition, Keywords, Campaign
**Plain:** Paid ads Apple shows in App Store search results. Developers bid on search words, and the highest bids win placement, aiming to get people to install right from the store.
**Simple:** You search “budget” in the App Store, and the first result is a money app that paid to appear there.

### Google Ads (App Campaigns)
**Meaning:** Google's automated app-install campaigns bidding across Search, Play, and YouTube inventory. App campaigns optimize for installs and in-app actions.
**Usage:** "Feed app campaigns the right events or it optimizes for junk installs."
**Related:** UAC, Acquisition, Attribution, SKAdNetwork
**Plain:** Google's automated ads for getting app installs. Google places them across its search, Play store and YouTube, and adjusts them toward installs or chosen actions inside the app.
**Simple:** A puzzle game's ad shows up in your YouTube video and in Play store results, both leading to the install button.

### Deferred Deep Linking (Install Referrer)
**Meaning:** Preserving campaign parameters through install so the app opens the intended screen after first launch. Play Install Referrer carries the parameters.
**Usage:** "Deferred deep link lands new users on the shared product page."
**Related:** Deep Link, Attribution, Install Referrer, Campaign Parameters
**Plain:** Information from the link someone tapped is kept through the app install, so on first launch the app opens the exact screen the link pointed to. On Android, Play Install Referrer carries that information.
**Simple:** A friend sends you a link to a jacket. You install the shop app, open it, and the jacket is waiting on screen.

### Install Referrer (Play)
**Meaning:** The API returning referrer strings from the install click, carrying UTM and campaign data. The referrer bridges store click to first launch.
**Usage:** "Read the Install Referrer once on first launch and persist attribution."
**Related:** Deferred Deep Linking, Attribution, UTM, Play Console
**Plain:** A Google Play tool that tells a newly installed app which link or ad led to the install, including campaign details. It connects the tap in the store to the app's first launch.
**Simple:** A new user opens a cooking app, and it quietly learns they came from a holiday cookie ad.

### Ratings & Reviews Prompt (In-App Review)
**Meaning:** Store-provided flows asking satisfied users to rate without leaving the app: Play In-App Review and Apple's requestReview. Prompt timing is policy-constrained.
**Usage:** "Trigger the in-app review prompt after a successful checkout, not at launch."
**Related:** SKStoreReviewController, Review API, Rating Prompt, Policy
**Plain:** A rating window provided by Apple or Google that lets users rate an app without leaving it. Store rules limit when and how often the app may show it.
**Simple:** Right after you finish booking a trip, a small box pops up asking for stars, and you tap five without leaving the app.

### Review Response (Developer Reply)
**Meaning:** Public replies to user reviews on the store allowing clarification and support. Thoughtful replies lift conversion and star averages.
**Usage:** "Reply to the 1-star review with steps and a contact: it converted others."
**Related:** Ratings, Support, Product Page, Reputation
**Plain:** A public answer a developer writes under a user's review on the store page, used to clarify issues or offer help.
**Simple:** Under a one-star review saying “I can't log in,” the developer replies with steps to fix it and a support email.

### Rating Transparency / Fake Reviews Ban
**Meaning:** Store prohibitions on incentivized or fabricated ratings. Fake-review schemes trigger removal and account penalties.
**Usage:** "Never incentivize reviews with in-app currency: that's a ban."
**Related:** Review Manipulation, Policy, Enforcement, Account Standing
**Plain:** Store rules forbid fake ratings and rewarding people for reviews. Apps caught using such schemes can be removed and the developer's account penalized.
**Simple:** A game offering free gems for five-star reviews gets pulled from the store.

### Policy Violation / Enforcement (Play)
**Meaning:** Play actions ranging from warnings and app removal to developer-account termination for policy breaches. Repeat violations escalate penalties.
**Usage:** "A policy violation removed the app until we fixed the declaration."
**Related:** Enforcement, Appeal Process, Account Termination, Remediation
**Plain:** When an app breaks Google Play's rules, Google can respond with a warning, remove the app or close the developer's whole account. Repeated breaches lead to harsher penalties.
**Simple:** A flashlight app secretly collecting contacts first gets a warning, then disappears from the store when it happens again.

### Appeal (Store Appeal)
**Meaning:** The formal request to overturn a rejection or enforcement decision with evidence. Appeals succeed on documented compliance, not pleading.
**Usage:** "Appeal with the screen recording showing the deletion flow works."
**Related:** Resolution Center, Rejection, Evidence, Reinstatement
**Plain:** A formal request asking the store to reverse a rejection or penalty, backed by evidence. Appeals succeed when they show proof the app follows the rules.
**Simple:** Your app gets rejected, so you send the store a short video proving the missing button actually exists and works.

### Developer Account Standing (Good Standing)
**Meaning:** The account health record tracking violations, strikes, and trust standing. Standing determines expedited handling, fees, and termination risk.
**Usage:** "Two more strikes and the account standing hits termination review."
**Related:** Policy Violation, Enforcement, Trust, Account Health
**Plain:** The store's record of a developer account's rule breaks and penalties. That record affects how the store treats the account, including how close it is to being closed.
**Simple:** Like a driver's license with points: each rule break adds a point, and too many means losing the license.

### Developer Program Fee
**Meaning:** The annual Apple Developer Program ($99) and one-time Play registration ($25) fees for publishing rights. Fees gate store submission privileges.
**Usage:** "Renew the developer program fee before the membership lapses."
**Related:** Enrollment, Membership, Publishing Rights, Renewal
**Plain:** The fees developers pay for the right to publish: Apple charges a yearly membership, and Google Play a one-time registration. Without paying, apps can't be submitted to the store.
**Simple:** A student finishes their first game, pays the yearly membership, and only then can send it to the App Store.

### D-U-N-S Number (Apple Enrollment)
**Meaning:** The Data Universal Numbering System identifier required for organizational Apple Developer enrollment. D-U-N-S verifies legal entities.
**Usage:** "Enrollment stalled waiting on the D-U-N-S number for the subsidiary."
**Related:** Enrollment, Legal Entity, Verification, Organization Account
**Plain:** A business ID number Apple requires when an organization, rather than a single person, signs up as a developer. It confirms the company really exists as a legal business.
**Simple:** A bakery wants its own app listed under the bakery's name, so it first looks up its official business ID number.

### Tax and Banking (Store Payouts)
**Meaning:** The tax forms and bank details required to sell apps and receive payouts. Incomplete tax/banking blocks paid apps and subscriptions.
**Usage:** "Complete the tax forms in App Store Connect or sales pause."
**Related:** Payouts, Revenue, Paid Apps, Contracts
**Plain:** Tax forms and bank details a developer must fill in before selling apps or getting paid by the store. If they're incomplete, paid apps and subscriptions are blocked.
**Simple:** Your paid app sells copies, but no money arrives until you enter your bank account and fill out the tax forms.

### Paid Apps / Pricing Tiers
**Meaning:** Upfront-price tiers converting to absolute prices per region. Pricing is set per storefront matrix and adjusted for currency.
**Usage:** "Raise the price tier; regional matrices update automatically."
**Related:** Pricing, Revenue, Tier Matrix, Regional Pricing
**Plain:** A paid app is bought upfront. The developer picks a price level, and the store turns it into actual prices for each country, adjusted for local currency.
**Simple:** You set your game to the three-dollar level, and players in Japan and Germany automatically see matching prices in yen and euros.

### Subscriptions (Auto-Renewable)
**Meaning:** Recurring in-app purchases renewing automatically until cancelled, with intro offers and family sharing variants. Subscriptions require grace-period handling.
**Usage:** "Handle billing retry and grace periods for the auto-renewable subscription."
**Related:** IAP, Grace Period, Intro Offer, ROC (RevenueCat)
**Plain:** Purchases inside an app that charge again automatically each period until the user cancels. They can include free trials and family sharing, and apps must handle short gaps when a payment fails.
**Simple:** Your music app charges every month on its own; when your card is expired, you keep listening a few days while you fix it.

### Subscription Groups (Apple)
**Meaning:** Apple groupings where users hold one active subscription per group, with upgrade/downgrade paths. Groups prevent stacking competitor tiers.
**Usage:** "Put Monthly and Yearly in one group so upgrades replace, not duplicate."
**Related:** Subscriptions, Upgrade/Downgrade, Cross-Grade, Entitlement
**Plain:** Apple groups related subscription options so a user can have only one active option per group at a time. Switching between them upgrades or downgrades instead of paying twice.
**Simple:** You switch a video app from monthly to yearly, and the monthly plan is replaced instead of charging you for both.

### Introductory Offer / Promotional Offer
**Meaning:** Trial or discounted subscription periods to convert users, with strict eligibility rules. Intro offers are powerful but policy-fenced.
**Usage:** "Offer a 7-day intro trial only to users who never subscribed."
**Related:** Subscription, Free Trial, Eligibility, Win-Back
**Plain:** Free trials or discounted periods meant to turn people into subscribers. Stores set strict rules about who qualifies, for example only people who never subscribed before.
**Simple:** A fitness app gives you the first week free, but your sister, who subscribed last year, doesn't see that offer.

### Win-Back Offer (Apple)
**Meaning:** Icons and offers shown to lapsed subscribers to re-convert via the store sheet. Win-backs target churned users at renewal moments.
**Usage:** "Send win-back offers to users churned in the last 90 days."
**Related:** Subscription, Churn, Re-Engagement, Offers
**Plain:** Apple offers shown to people whose subscription ended, inviting them back through the store's purchase screen with a deal.
**Simple:** You cancelled a meditation app in spring; in summer the store shows you three months at half price if you return.

### External Purchase Link (Store Rules Exception)
**Meaning:** Region-specific allowances to link out to web purchases (EU DMA, US court rulings, South Korea). External links carry mandated disclosures and fees vary.
**Usage:** "The external purchase link needs the mandated warning sheet in the US."
**Related:** Steering, DMA, Web Purchase, Compliance
**Plain:** In certain countries, store rules allow apps to link to a website for purchases instead of using the store's payment. These links must show required warnings, and fees vary by place.
**Simple:** A reading app shows “Buy on our website,” and before leaving, a store notice warns you you're heading outside the store.

### Alternative Marketplace (EU DMA)
**Meaning:** EU Digital Markets Act marketplaces distributing iOS apps outside the App Store. Alternative stores change fees, review, and notarization flows.
**Usage:** "Alternative marketplaces in the EU require notarization plus their own review."
**Related:** DMA, Notarization, Core Technology Commission, Third-Party Stores
**Plain:** Under a European Union law, iPhone apps there can be offered through app stores other than Apple's. Using them changes the fees, the review process and Apple's basic safety check.
**Simple:** In Europe, you download a game from a different store app on your iPhone, not the usual App Store.

### Core Technology Commission (CTC, Apple EU fee)
**Meaning:** Apple's 5 percent commission in the EU on sales of digital goods, also for apps sold outside the App Store. It replaced the Core Technology Fee, a charge per install above one million a year, at the start of 2026.
**Usage:** "Drop the per-install fee from the model, in the EU we now pay the Core Technology Commission on sales."
**Related:** Alternative Marketplace, DMA, Revenue Share, App Store commission
**Plain:** A share of digital sales that Apple takes in the European Union, even when an app is sold elsewhere. It replaced an older fee per download.
**Simple:** The mall no longer charges per visitor, but takes a small cut of what you sell, even at your stall outside.

### Regional Pricing (Price Matrix)
**Meaning:** Store-managed conversion of base prices into local currencies with taxes. Regional matrices include affordability adjustments per market.
**Usage:** "Let regional pricing handle the 40 storefronts automatically."
**Related:** Pricing Tiers, Currency, Taxes, Localization
**Plain:** The store automatically converts a developer's base price into local prices for each country, including taxes, and may adjust them so they fit what people there can afford.
**Simple:** You price a sticker pack at one dollar, and the store shows players in India and Brazil fitting local prices automatically.

### Price Point / Tier Change
**Meaning:** Moving an app between price tiers or subscription price points. Tier changes propagate on store schedules and affect live subscribers.
**Usage:** "A price point change re-prices renewals at the next cycle."
**Related:** Pricing, Subscriptions, Renewals, Store Schedule
**Plain:** Moving an app or subscription to a different price level. The new price rolls out on the store's schedule and also affects people who already subscribe.
**Simple:** A podcast app raises its monthly price; current subscribers see the new amount at their next renewal.

### Free App / Freemium
**Meaning:** Free-to-install apps monetizing via ads, IAP, or subscriptions. Freemium conversion funnels are modeled on activation and paywall timing.
**Usage:** "Freemium funnel: free install, onboarding, then the paywall."
**Related:** Monetization, Paywall, IAP, Conversion Funnel
**Plain:** An app that is free to install and earns money through ads, purchases inside the app or subscriptions. Teams study when free users start paying, like after setup or at the payment screen.
**Simple:** A language app is free to download; after a few lessons, it offers extra features if you pay.

### Paywall
**Meaning:** The screen gating premium features behind purchase or trial. Paywalls are A/B tested for message, price, and timing.
**Usage:** "A/B test the paywall headline and the monthly anchor price."
**Related:** Freemium, Subscription, Conversion, Onboarding
**Plain:** A screen that blocks premium features until the user buys or starts a trial. Teams often test different wording, prices and timing to see what works.
**Simple:** You tap “Export in HD” in a video editor and a screen appears: “Unlock with Pro, try free for a week.”

### Restore Purchases
**Meaning:** The required mechanism re-granting owned non-consumable and subscription entitlements on new devices. Missing restore flows cause rejections and support tickets.
**Usage:** "Add Restore Purchases to settings: App Review checks for it."
**Related:** IAP, Entitlement, Transaction Restore, Review Requirement
**Plain:** A required button that gives users back things they already bought, like permanent unlocks or subscriptions, when they switch devices. Apps missing it can be rejected by the store.
**Simple:** You get a new phone, reinstall your puzzle game, tap Restore Purchases, and the levels you paid for unlock again.

### Receipt Validation (Server-Side)
**Meaning:** Verifying store receipts server-side before granting entitlements. Client-only validation is bypassable; servers must verify signatures and status.
**Usage:** "Validate receipts on the server; the client check is cosmetic."
**Related:** App Store Server API, Play Developer API, RTDN, Entitlement Grant
**Plain:** The app's own server checks the store's proof of purchase before unlocking paid content. Checks done only on the phone can be cheated, so the server confirms the proof is genuine and still valid.
**Simple:** Before a game gives you gold coins, its main computer asks the store, “Did this person really pay?” and waits for yes.

### Real-Time Developer Notifications (RTDN)
**Meaning:** Play's push notifications for subscription and transaction lifecycle events. RTDNs keep entitlements synced without polling.
**Usage:** "Handle RTDN renewal events to extend entitlements instantly."
**Related:** Developer API, Subscription Lifecycle, Webhook, Polling
**Plain:** Google Play sends instant messages to a developer's server whenever a subscription or purchase changes. This keeps access up to date without the server repeatedly asking.
**Simple:** When your music subscription renews, the store immediately tells the app's company, so your access continues without a hiccup.

### App Store Server Notifications (Apple)
**Meaning:** Apple's server-to-server notifications for subscription renewals, refunds, and expirations. Handling them keeps backend entitlements accurate.
**Usage:** "Process the DID_RENEW notification before the user complains."
**Related:** RTDN, Webhook, Subscription, Server API
**Plain:** Apple's server sends messages directly to a developer's server about subscription renewals, refunds and expirations. Handling them keeps the developer's records of who gets access correct.
**Simple:** Your yearly subscription renews overnight, and Apple instantly tells the app's company to keep your premium features on.

### Refund Handling (Store-Mediated)
**Meaning:** Store-processed refunds where the developer is notified and access adjusted. Refund rates feed account health review.
**Usage:** "Revoke entitlement on the REFUND notification within the hour."
**Related:** IAP, Chargeback, Entitlement Revocation, Notifications
**Plain:** The store processes refunds and notifies the developer, who should then remove the matching access. How often refunds happen also counts toward the account's health record.
**Simple:** You get your money back for a game expansion, and the next time you open the game, those bonus levels are locked.

### Family Sharing (iOS)
**Meaning:** Apple's feature sharing purchased apps and subscriptions across family members. Family sharing affects entitlement checks for shared content.
**Usage:** "Family sharing grants the sister's account full premium access."
**Related:** Subscriptions, Shared Entitlement, Purchase Sharing, Accounts
**Plain:** Apple's feature that lets family members share apps and subscriptions one person bought. Apps must account for this when deciding who has access to shared content.
**Simple:** Mom subscribes to a cartoon app, and her kids' iPads unlock it too without paying again.

### Promo Codes (Apple / Play)
**Meaning:** Codes redeeming apps or subscriptions free, used for press, partners, and testing. Promo codes are limited in count and duration.
**Usage:** "Send reviewers promo codes for the premium tier, not test builds."
**Related:** Distribution, Press, Free Access, Codes
**Plain:** Codes that give an app or subscription for free, often handed to press, partners or testers. Each store limits how many codes you get and how long they last.
**Simple:** A journalist types in a code you emailed and gets your paid drawing app free to write a review.

### Offer Codes (Apple Subscriptions)
**Meaning:** Renewable promo codes for subscription discounts distributed outside the store. Offer codes support creators and win-backs with unique links.
**Usage:** "Creators distribute offer codes that redeem a discounted year."
**Related:** Promo Codes, Subscriptions, Discount, Campaign
**Plain:** Apple codes that give subscription discounts and can be shared outside the store, for example by creators or to win back old users, often with unique links.
**Simple:** A video creator shares a code with fans that gives a year of a fitness app at a lower price.

### Gift Cards / Redeem Codes
**Meaning:** Prepaid store codes topping up store balances for purchases. Regional availability and fee structures vary.
**Usage:** "Gift cards are the only payment rail in some markets: support them."
**Related:** Payments, Regional, Balance, Store Credit
**Plain:** Prepaid store cards or codes that add money to a person's store balance for buying apps. Where they're available and what fees apply differ by region.
**Simple:** A teen gets a store gift card for their birthday, scratches off the code, and uses it to buy a game.

### Store Connect API / Play Developer API
**Meaning:** Programmatic interfaces for managing listings, builds, reports, and subscriptions. APIs power CI publishing and analytics pipelines.
**Usage:** "Automate rollout percentage changes through the Play Developer API."
**Related:** Fastlane, API Publishing, Automation, Reports API
**Plain:** Apple and Google offer ways for programs to manage store listings, uploads, reports and subscriptions automatically instead of by clicking. Teams use them to publish updates and gather numbers automatically.
**Simple:** Instead of logging in and clicking, a script uploads the new version and changes the store description by itself every week.

### Sales and Trends (Reports)
**Meaning:** Store reports on downloads, revenue, territories, and devices. Trends data drives pricing and market decisions monthly.
**Usage:** "Sales and Trends shows Brazil overtook Germany this month."
**Related:** Analytics, Reports API, Revenue, Territories
**Plain:** Store reports showing downloads, earnings, countries and devices for an app. Teams use them to make pricing and market decisions.
**Simple:** A developer opens the store report and sees that this month more downloads came from Brazil than from Germany.

### Financial Reports (Payouts Reconciliation)
**Meaning:** Monthly store financial statements reconciling gross sales, store cut, taxes, and net payouts. Finance reconciles against bank deposits.
**Usage:** "Reconcile the financial report against the payout before closing books."
**Related:** Payouts, Revenue Share, Taxes, Reconciliation
**Plain:** Monthly statements from the store that break down total sales, the store's share, taxes and the money actually paid out. A company's finance team matches them against deposits in the bank.
**Simple:** An accountant compares the store's monthly statement with the bank account and checks that the payout amounts match.

### Revenue Share (Store Cut)
**Meaning:** The part of an app's sales a store keeps. The classic rate is 30 percent, or 15 percent for small developers and longer subscriptions. Since 2025 and 2026 the rates differ by region, for example lower fees with separate billing charges on Google Play in the US and Europe, so check the current terms.
**Usage:** "Don't calculate with a flat 30 percent, the store fee now depends on the region and the payment method."
**Related:** Small Business Program, Commission, Subscription Renewal Rate, Fees
**Plain:** The share of sales the app store keeps. It used to be 30 percent almost everywhere, or 15 for small developers, but now depends on the store and region.
**Simple:** You sell a game for ten dollars, and the store keeps one to three of them, depending on where the buyer lives.

### Small Business Program (Apple)
**Meaning:** Apple's reduced 15% commission for developers earning under $1M annually. Enrollment and continued eligibility are monitored yearly.
**Usage:** "We qualify for the Small Business Program until revenue crosses a million."
**Related:** Revenue Share, Commission, Eligibility, Enrollment
**Plain:** An Apple program that lowers the store's share of sales to 15% for developers earning under $1 million a year. Apple checks each year that developers still qualify.
**Simple:** A two-person studio earns a little each month, so Apple keeps a smaller slice of every sale than it would from a giant company.

### Preorder (Apple)
**Meaning:** Allowing users to pre-order a paid app before release, auto-delivering at launch. Preorders build day-one install spikes.
**Usage:** "Open the preorder page a month out to stack the launch-day spike."
**Related:** Coming Soon, Launch, Product Page, Release Date
**Plain:** Users can order a paid app before it's released, and it downloads automatically on launch day. This creates a surge of installs on the first day.
**Simple:** You order a new puzzle game a month early; on release morning, it's already on your phone.

### Coming Soon (Google Play)
**Meaning:** Play's pre-launch listing collecting pre-registrations for games and apps. Coming-soon pages mirror preorder mechanics on Play.
**Usage:** "The Coming Soon page collected 50k pre-registrations for launch."
**Related:** Pre-Register, Product Page, Launch Spike
**Plain:** Google Play's early store page for an upcoming app or game where people can sign up before launch. It works like a preorder on Play.
**Simple:** You tap “Pre-register” on an upcoming racing game, and on launch day your phone tells you it's ready.

### Featured / Editorial Featuring
**Meaning:** Store editorial placement (Today's featured apps, collections, and category picks) driving organic spikes. Featuring is curated, not purchasable on Apple.
**Usage:** "Editorial featuring doubled our installs for a weekend."
**Related:** ASO, Organic Growth, Curation, Spotlights
**Plain:** Store editors choose apps to highlight on the front page, in collections or category picks, causing big jumps in downloads. On Apple, this placement can't be bought.
**Simple:** Your little weather app appears on the store's front page one Saturday, and downloads suddenly pour in.

### Category (Store Category)
**Meaning:** The primary store taxonomy (Finance, Health, Games) determining browse placement and featured eligibility. Category choice affects ASO and policy scrutiny.
**Usage:** "Finance category subjects us to stricter review and disclosures."
**Related:** ASO, Policy Scrutiny, Browse, Primary Category
**Plain:** The main section an app is listed under in the store, such as Finance, Health or Games. It decides where people find the app when browsing, and some sections get stricter checks.
**Simple:** A budget app listed under Finance sits next to banking apps and faces tougher review than a game.

### Device Category / Form Factor
**Meaning:** Phone, tablet, TV, or wear targets determining required assets and listings. Multi-form-factor apps ship separate presentations per device class.
**Usage:** "Tablet screenshots are mandatory now that we claim iPad support."
**Related:** Screenshots, Device Classes, Responsive Design, Listing Assets
**Plain:** The kinds of devices an app is made for, like phones, tablets, TVs or watches. Each one needs its own screenshots and store presentation.
**Simple:** Once your drawing app says it works on iPads, the store asks for iPad-sized screenshots too.

### Beta Testing (Store Programs)
**Meaning:** Structured pre-release testing through store tracks and TestFlight programs. Beta programs gather crash and feedback data before production.
**Usage:** "Beta testing on the closed track caught the payment crash."
**Related:** Closed Testing, TestFlight, Feedback, Pre-Production
**Plain:** Planned testing of an app before public release, using the stores' testing tracks and Apple's TestFlight. Testers' crash reports and feedback help catch problems before everyone gets the app.
**Simple:** Fifty volunteers try your new shopping app early, and one of them finds the pay button crashes.

### Phased Rollout Monitoring
**Meaning:** Watching crashes, ANR, and reviews during staged releases before advancing percentages. Monitoring dashboards gate each ramp step.
**Usage:** "Phased rollout monitoring held us at 20% during the incident."
**Related:** Staged Rollout, Crash-Free Rate, ANR Rate, Dashboards
**Plain:** Watching crashes, freezes and reviews while an update reaches a growing share of users in steps. The team only moves to the next, larger group if those signs look healthy.
**Simple:** An update goes to a few users first; when crash reports jump, the team pauses instead of sending it to everyone.

### Crash-Free Rate / ANR Rate (Vitals)
**Meaning:** Play vitals metrics (daily crash/ANR rates per user) flagging quality regressions. Poor vitals suppress featuring and trigger warnings.
**Usage:** "The ANR rate breached the bad-behavior threshold; halt the rollout."
**Related:** Android Vitals, Bad Behavior, Thresholds, Quality
**Plain:** Google Play quality numbers showing how often users experience crashes or frozen screens (when the app stops responding) each day. Bad numbers trigger warnings and make featuring less likely.
**Simple:** Your chat app keeps freezing for many users, and the store dashboard turns red with a warning.

### Android Vitals
**Meaning:** Play Console's quality dashboard measuring crashes, ANRs, wake locks, and slow rendering. Vitals thresholds drive featuring and removal risk.
**Usage:** "Android Vitals shows excess wake locks from the sync service."
**Related:** Crash-Free Rate, ANR Rate, Bad Behavior, Quality
**Plain:** Google Play Console's dashboard that measures app quality, including crashes, frozen screens, battery-draining background activity and slow drawing on screen. Poor results affect featuring and risk removal.
**Simple:** A developer opens a dashboard and sees their weather app keeps waking phones at night and draining batteries.

### Bad Behavior (Play)
**Meaning:** Play's umbrella of quality and policy offenses (high crash rates, spam, deceptive behavior) risking removal. Bad-behavior status accumulates strikes.
**Usage:** "Repeated bad behavior puts the whole catalog at risk."
**Related:** Policy Violation, Enforcement, Vitals, Strikes
**Plain:** Google Play's catch-all label for quality and rule problems, such as frequent crashes, spam or tricking users, which can lead to removal. Each offense adds to the account's penalties.
**Simple:** A developer's crashy, spammy app earns repeated warnings until the store threatens to pull all their other apps too.

### Spam Policy (Play)
**Meaning:** Play's ban on repetitive, low-value, or cloned apps flooding categories. Spam removals punish template-generated catalogs.
**Usage:** "The spam policy removed our 40 near-identical flashlight clones."
**Related:** Minimum Functionality, Clones, Catalog Quality, Removal
**Plain:** Google Play bans flooding the store with repetitive, low-value or copied apps. Developers who mass-produce near-identical apps from one template get them removed.
**Simple:** Someone uploads forty flashlight apps that differ only in color, and the store removes them all.

### Deceptive Behavior Policy
**Meaning:** Play's prohibition on misleading listings, fake functionality, and impersonation. Deceptive listings are removed even if the binary is clean.
**Usage:** "Deceptive behavior: the listing promised features the app lacks."
**Related:** Policy, Listing Accuracy, Impersonation, Removal
**Plain:** Google Play forbids misleading store pages, fake features and pretending to be another app or company. A misleading listing is removed even if the app itself is harmless.
**Simple:** A store page promises a photo editor removes backgrounds, but the app can't, so it gets taken down.

### News / Targeted Policy Areas (Regulated Categories)
**Meaning:** Categories with extra gates (health, finance, kids, news) requiring declarations, qualifications, or licenses. Regulated apps face documentation review.
**Usage:** "Health category needs the declaration and qualified reviewer access."
**Related:** Categories, Declarations, Documentation, Compliance
**Plain:** Some store categories, such as health, finance, kids and news, have extra requirements. Apps there must submit statements, show qualifications or hold licenses, and their documents get reviewed.
**Simple:** A medicine reminder app must fill out extra forms and prove who's behind it before the store will list it.

### Government / Election Apps Rules
**Meaning:** Extra scrutiny for election-related apps: provenance, misinformation, and official-source requirements. Election apps face manual review in policy windows.
**Usage:** "Election rules require disclosing the publishing entity prominently."
**Related:** Regulated Categories, Policy, Verification, Misinformation
**Plain:** Apps related to elections get extra checking: who made them, whether they spread false information, and whether they come from official sources. During sensitive periods they are reviewed by people by hand.
**Simple:** A voting-info app must clearly show which organization made it before the store accepts it near election day.

### Blockchain / Crypto App Rules
**Meaning:** Store policies governing crypto wallets, exchanges, and NFT features, including regional bans and mining prohibitions. Crypto apps need licenses in many regions.
**Usage:** "Crypto rules ban on-device mining and require exchange licensing."
**Related:** Regulated Categories, NFT, Wallet, Regional Bans
**Plain:** Store rules for apps dealing with digital currencies, such as wallets, trading apps and collectible features. Some regions ban them, using the phone to create new coins is forbidden, and many places require licenses.
**Simple:** A coin-trading app needs a license to appear in some countries and isn't allowed to make your phone generate coins.

### Gambling App Rules
**Meaning:** Store requirements restricting real-money gambling by jurisdiction and licensing. Gambling apps are geo-fenced and ID-verified.
**Usage:** "Gambling rules geo-fence the app to licensed states only."
**Related:** Regulated Categories, Geo-Fencing, Licensing, Age Gating
**Plain:** Store rules that limit real-money betting apps based on local laws and licenses. Such apps may only work in allowed areas and must confirm users' identities.
**Simple:** A betting app checks your ID and your location, and refuses to work once you cross into a place where betting is banned.

### Health App Rules
**Meaning:** Rules for medical claims, HealthKit data use, and clinical advice disclaimers. Health apps cannot diagnose without regulatory clearance.
**Usage:** "Health rules blocked the diagnosis claim without clearance."
**Related:** HealthKit, Medical Claims, Disclaimers, Regulated
**Plain:** Store rules for health apps covering medical claims, use of health data and disclaimers about medical advice. An app may not diagnose illness unless regulators have approved it.
**Simple:** A step-counting app can show your walks, but can't tell you you're sick unless health authorities approved it.

### VPN App Rules
**Meaning:** Store rules requiring VPN apps to disclose data handling and prohibiting traffic selling deception. VPN apps undergo enhanced privacy review.
**Usage:** "VPN rules made us publish the no-logs audit before approval."
**Related:** VPN, Privacy Review, Data Handling, Network Extension
**Plain:** Store rules requiring apps that hide or reroute internet traffic to clearly explain how they handle user data, and banning them from secretly selling it. These apps face extra privacy review.
**Simple:** A privacy app must spell out what it does with your browsing before the store lets you download it.

### Target API Level Requirement
**Meaning:** Play's annual requirement that new apps target a recent Android API level. Stale targets block submission for updates.
**Usage:** "The target API level requirement forces the annual SDK bump."
**Related:** Target SDK, API Level, Submission Gate, Annual Update
**Plain:** Each year, Google Play requires apps to declare support for a recent version of Android. Apps aimed at an outdated version can't submit updates until they're brought up to date.
**Simple:** A developer tries to upload a fix, and the store refuses until the app is updated for a newer phone system.

### Target SDK Version (targetSdk)
**Meaning:** The API level the app declares behavior compatibility with, gating permission and behavior changes. Raising targetSdk activates new platform rules.
**Usage:** "Bumping targetSdk enables the new notification permission behavior."
**Related:** Compile SDK, Min SDK, Behavior Changes, API Level
**Plain:** The Android version an app says it was designed and tested for. Raising this number turns on that version's newer rules, such as changes to how permissions work.
**Simple:** A developer updates their app to say “built for the newest Android,” and suddenly it must ask before reading your photos.

### Minimum SDK (minSdk)
**Meaning:** The oldest Android version the app supports. minSdk trades reach against modern APIs and security defaults.
**Usage:** "Raising minSdk to 26 drops 2% of devices but unlocks modern crypto."
**Related:** Target SDK, Device Reach, API Gating, Compat Libraries
**Plain:** The oldest Android version an app will install on. Setting it lower reaches more phones, while setting it higher allows newer features and safety defaults.
**Simple:** A game supports phones from up to eight years old, so your grandpa's old phone can still play it.

### Compile SDK (compileSdk)
**Meaning:** The API level compiled against, providing the newest framework stubs. compileSdk can exceed targetSdk but usually matches it.
**Usage:** "compileSdk 35 while targetSdk stays 34 until behavior changes clear."
**Related:** Target SDK, Min SDK, Gradle, API Level
**Plain:** The Android version whose newest tools an app is built with. It can be newer than the version the app declares it targets, though they usually match.
**Simple:** A developer builds with the latest toolbox, so the newest features are available to use, even if the app doesn't rely on them yet.

### 16 KB Page Size Requirement (Android 15+)
**Meaning:** Play's requirement that native libraries support 16 KB memory pages for newer devices. Misaligned .so files fail install on 16 KB devices.
**Usage:** "Rebuild the native libs for 16 KB pages or installs fail on new Pixels."
**Related:** Page Size, Native Libraries, Alignment, Device Compatibility
**Plain:** Google Play requires apps with built-in low-level code to work with newer phones that manage memory in bigger 16 KB chunks. If that code isn't arranged for this, the app fails to install on those phones.
**Simple:** Like a shelf with wider slots: books cut for the old narrow slots won't fit, so the app can't be put on newer phones.

### Architecture (ABI) Submission Rules
**Meaning:** Play requirements to ship 64-bit native code and per-ABI splits. 32-bit-only apps are blocked from modern submission.
**Usage:** "Ship arm64 splits; 32-bit-only builds can't update anymore."
**Related:** AAB, Split APK, 64-bit, ABI
**Plain:** Google Play requires apps containing low-level code built for specific phone processors to include a 64-bit version, and supports separate downloads for each processor type. Apps with only older 32-bit code are blocked.
**Simple:** A game made only for older phone chips gets turned away from the store until a version for modern chips is added.

### App Store (Apple App Store)
**Meaning:** Apple's marketplace for distributing apps to iPhone, iPad, Mac, Apple Watch, Apple TV and Vision Pro users. Apps are submitted through App Store Connect, pass App Review, and in-app digital purchases generally use Apple's payment system.
**Usage:** "The build is approved, but we'll release it on the App Store manually on Monday."
**Related:** App Store Connect, Review Guidelines (App Store Review Guidelines), StoreKit, Google Play Store
**Plain:** Apple's official online shop where people find, buy and download apps for their Apple devices.
**Simple:** A supermarket that checks every product before it goes on the shelf.

### Google Play Store (Google Play)
**Meaning:** Google's main marketplace for distributing Android apps and games. Developers publish through the Play Console, upload Android App Bundles, use testing tracks and staged rollouts, and sell in-app digital goods through Play Billing.
**Usage:** "Roll the update out to 10% on Google Play first and watch the crash rate."
**Related:** App Store (Apple App Store), AAB (Android App Bundle), Target API Level Requirement, staged rollout
**Plain:** Google's official online shop where Android phone users find, buy and download apps.
**Simple:** The main market hall in town where Android app makers set up their stalls.

### StoreKit (StoreKit 2)
**Meaning:** Apple's framework for in-app purchases and subscriptions: loading products, making purchases, verifying signed transactions and checking entitlements. StoreKit 2 offers a Swift async API with JWS-signed transactions.
**Usage:** "With StoreKit 2 we check Transaction.currentEntitlements on launch instead of parsing receipts."
**Related:** App Store (Apple App Store), App Store Server Notifications (Apple), in-app purchase, entitlement (rights check)
**Plain:** Apple's built-in tool that lets apps sell extras and subscriptions inside the app and check what a user has paid for.
**Simple:** A shop's till system that rings up sales and remembers who bought a membership.

### Ad Hoc distribution (iOS)
**Meaning:** An iOS distribution method that installs signed builds directly on up to 100 devices per type registered by UDID in a provisioning profile, used for testing outside TestFlight and the App Store.
**Usage:** "Register the client's iPad UDID and send an Ad Hoc build for the demo."
**Related:** Provisioning Profile, UDID (Unique Device Identifier), TestFlight (Distribution), Enterprise Signing (In-House)
**Plain:** A way to give a test version of an iPhone app to a short, registered list of specific devices, without going through the App Store.
**Simple:** A private screening for a guest list of named people before the film reaches cinemas.

### consumable and non-consumable purchase (in-app purchase types)
**Meaning:** In-app purchase types: consumables are used up and can be bought repeatedly, like game coins, while non-consumables are bought once, owned permanently and must be restorable across devices.
**Usage:** "Gems are consumable; the ad-free upgrade is non-consumable, so it needs Restore Purchases."
**Related:** Subscriptions (Auto-Renewable), Restore Purchases, StoreKit (StoreKit 2), Google Play Billing Library
**Plain:** Two kinds of things you can buy inside an app: items that get used up and bought again, and items you buy once and keep.
**Simple:** Buying coffee every morning versus buying the coffee mug once and keeping it.

### Google Play Billing Library
**Meaning:** Google's Android library for selling digital goods and subscriptions through Google Play, handling product queries, purchase flows, acknowledgement and querying owned purchases, with server-side verification.
**Usage:** "Acknowledge the purchase within three days, or Play Billing refunds it automatically."
**Related:** Receipt Validation (Server-Side), Real-Time Developer Notifications (RTDN), consumable and non-consumable purchase, Subscriptions (Auto-Renewable)
**Plain:** Google's toolkit for Android apps to sell things inside the app, like upgrades or subscriptions, with payment handled by Google Play.
**Simple:** A shop inside a mall using the mall's own tills, so the mall handles every card payment.

### mobile ads SDK (AdMob)
**Meaning:** A library integrated into an app to request and display ads, such as banners, interstitials, rewarded and native ads, handling targeting, consent, mediation across ad networks and revenue reporting; Google AdMob is a widely used example.
**Usage:** "Show the rewarded ad only after the consent form, and preload it so it opens instantly."
**Related:** App Tracking Transparency (ATT), IDFA (Identifier for Advertisers), SDK Inventory / SDK Declaration, Free App / Freemium
**Plain:** A piece of ready-made code app makers add to show adverts inside their app and earn money when people see or tap them.
**Simple:** Renting the side of your house to a billboard company: they bring the posters, you get paid.

### Android developer verification
**Meaning:** Google's programme requiring developers to verify their identity and register their package names, including for apps distributed outside Play. Enforcement began on 30 September 2026 for participating app stores in Brazil, Indonesia, Singapore and Thailand; Google plans to extend it to certified devices worldwide in 2027.
**Usage:** "Finish Android developer verification for the sideloaded build too, not just the Play one."
**Related:** Side-loading, Google Play Protect, Developer Account Standing, Alternative Marketplace
**Plain:** Google wants to know who is behind each Android app, even those that do not come from its own store.
**Simple:** Market traders must show ID for a stall licence, even on the street outside the market hall.

### Digital Asset Links (assetlinks.json)
**Meaning:** A JSON file hosted on a website that declares which Android apps, identified by package name and signing certificate, belong to it. App Links and Trusted Web Activities depend on it, and a wrong fingerprint quietly breaks them.
**Usage:** "App Links fail in production because assetlinks.json only lists the upload key fingerprint."
**Related:** App Link, Trusted Web Activity, App Signing by Google Play, apple-app-site-association file
**Plain:** A file on a website that confirms which Android app officially belongs to it.
**Simple:** A shop's website lists its official delivery partner, so you know whom to open the door to.

### apple-app-site-association file (AASA)
**Meaning:** A JSON file served from a domain's well-known path that lists which Apple apps may handle its links, passkeys or App Clips. Apple devices usually fetch it through Apple's CDN, so changes can take time to appear.
**Usage:** "Universal links broke because the AASA file is served behind a redirect."
**Related:** Associated Domains, Deep Link / Universal Link, Digital Asset Links, App Clips
**Plain:** A file on a website that tells Apple devices which app is allowed to open its links.
**Simple:** A door list at reception naming who may collect post for the company.

### AdAttributionKit
**Meaning:** Apple's privacy-preserving framework for measuring which ad led to an install or re-engagement, building on SKAdNetwork and also covering alternative marketplaces. Reports arrive delayed and without user identifiers.
**Usage:** "Register the new campaigns with AdAttributionKit so we can measure re-engagement as well."
**Related:** SKAdNetwork, App Tracking Transparency, attribution, Alternative Marketplace
**Plain:** Apple's way of telling advertisers that an ad worked without revealing who saw it.
**Simple:** A turnstile counts how many people came through each gate but not their names.

### RevenueCat
**Meaning:** A hosted service and SDK that wraps App Store, Google Play and web billing behind one API for subscriptions, entitlements and paywalls. It saves building receipt validation yourself but adds a dependency and a fee at scale.
**Usage:** "RevenueCat tells us whether the user has the pro entitlement, whichever store they paid in."
**Related:** StoreKit, Google Play Billing Library, Receipt Validation, Paywall
**Plain:** A service that handles app subscriptions across the different stores in one place.
**Simple:** One accountant who deals with every bank, so you read a single statement.

### billing grace period (subscription grace period)
**Meaning:** The time after a failed subscription renewal in which the user keeps access while the store retries payment. If it still fails, access stops during billing retry or account hold until the payment is fixed.
**Usage:** "Turn on the billing grace period so an expired card doesn't lock out paying users."
**Related:** Subscriptions, Real-Time Developer Notifications, App Store Server Notifications, customer churn
**Plain:** Extra days during which a subscription keeps working after a payment fails, so the card can be fixed.
**Simple:** A library lets you keep borrowing for a week while you renew your expired card.

### trader status (EU DSA trader declaration)
**Meaning:** A declaration, driven by the EU Digital Services Act, of whether a developer distributes apps as a trader. Traders' contact details are shown publicly. Apple removes apps without a status from its EU stores, and Google Play requires existing accounts to declare by February 2027.
**Usage:** "Set the trader status before release, or the app won't be available in the EU App Store."
**Related:** App Store Connect, Google Play Console, Developer Account Standing, Alternative Marketplace
**Plain:** App makers must say whether they act as a business. If they do, their contact details are shown to the public.
**Simple:** A market stall must display the owner's name if it sells for a living.

### age signals (Declared Age Range API, Play Age Signals API)
**Meaning:** APIs from Apple and Google that give an app a user's age range, not the birth date, to support age assurance laws. Which users and regions are covered changes with the law, so apps must handle missing answers.
**Usage:** "Check the age signals before enabling chat, and fall back to the restricted mode."
**Related:** Kids Category / Designed for Families, Age Rating, Data Safety, parental consent
**Plain:** A way for an app to learn a user's rough age group from the phone's system or store without learning their birthday.
**Simple:** A festival wristband shows you are over 18 without showing your passport.

### Firebase App Distribution
**Meaning:** A Firebase service for sending pre-release Android and iOS builds to testers by email or link, without store review. iOS builds still need the testers' devices covered by the provisioning profile.
**Usage:** "Push the nightly build to QA with Firebase App Distribution."
**Related:** TestFlight, Internal Testing, Ad Hoc distribution, Firebase
**Plain:** A service for sending unfinished versions of an app to a chosen group of testers.
**Simple:** Handing sample dishes to friends before they go on the restaurant menu.

### app store submission
**Meaning:** Sending a signed build with its listing texts, screenshots, privacy answers and review information to a store for approval. Submission is done in App Store Connect or Play Console, and incomplete details delay it.
**Usage:** "Submission is blocked until someone fills in the data safety form."
**Related:** App Review (Apple), Google Play Console, build upload (Transporter, Play upload), app rejection
**Plain:** Handing your finished app and its description to the store so it can be checked and published.
**Simple:** Entering a cake in a show: the cake plus the filled-in entry card, or it isn't judged.

### app rejection
**Meaning:** A store refusing an app or update, citing the guideline or policy it breaks. The developer fixes the issue and resubmits, replies with clarification or files an appeal.
**Usage:** "Rejected for no demo account, add credentials to the review notes and resubmit."
**Related:** Review Guidelines (App Store Review Guidelines), Appeal (Store Appeal), Resolution Center, Review Notes (Notes for Review)
**Plain:** The store says no to your app for now and tells you which rule it broke.
**Simple:** A building inspector refuses sign-off and points at the missing handrail.

### store review time
**Meaning:** The wait between submitting a build and the store's decision. It ranges from hours to days or longer for new accounts and sensitive categories, so releases shouldn't depend on a fixed timing.
**Usage:** "Don't promise Friday, leave buffer for review time."
**Related:** app store submission, Expedited Review, Managed Publishing (Play), Release Train
**Plain:** How long you wait for the store to check your app.
**Simple:** Like waiting for a passport renewal: usually quick, now and then not, so don't book the flight for the next morning.

### production release
**Meaning:** A version made available to all users on the public store track, as opposed to internal or beta testing. It is often rolled out in stages, and a bad one is fixed by a new version, not by pulling it back from devices.
**Usage:** "The build passed closed testing, promote it to production at ten percent."
**Related:** Release Track (Play), Staged Rollout (Phased Release), beta version, Phased Rollout Monitoring
**Plain:** The real, public version that everyone can download.
**Simple:** The book is in the shops now, no longer a draft passed among friends.

### beta version
**Meaning:** A pre-release build given to a limited group or volunteers to find bugs and gather feedback before public launch. It is distributed through TestFlight, Play testing tracks or similar services.
**Usage:** "The fix is in the beta version, ask them to try it before we ship."
**Related:** beta tester, TestFlight (Distribution), Open Testing (Play), production release
**Plain:** An early version of an app that may still have problems, offered to people willing to try it.
**Simple:** A preview night at a theater, where a few things may still go wrong before opening.

### soft launch
**Meaning:** Releasing an app first in a few selected countries to measure retention, stability and revenue and fix problems before a wider launch. The markets chosen should behave somewhat like the main ones.
**Usage:** "We're soft launching in two small markets until day 7 retention improves."
**Related:** launch day, retention (day 1, day 7, day 30), Staged Rollout (Phased Release), Regional Pricing (Price Matrix)
**Plain:** A quiet first release in a small area, to learn before telling the whole world.
**Simple:** A restaurant opening to the neighbors for a few weeks before printing flyers.

### app name, subtitle and keywords
**Meaning:** The store text fields that strongly affect search visibility. Apple has a name, subtitle and hidden keyword field, while Google Play uses the title, short description and full description instead of a keyword field.
**Usage:** "Don't repeat words from the title in the keyword field, it wastes characters."
**Related:** App Store Optimization (ASO), Product Page (Store Listing), store listing localization, Spam Policy (Play)
**Plain:** The words on the app's store page that help people find it when they search.
**Simple:** The label and index words on a jar: without them it sits unnoticed at the back of the cupboard.

### feature graphic
**Meaning:** A wide banner image, 1024 by 500 pixels, required for a Google Play listing. It serves as the cover of the preview video and appears in promotional placements.
**Usage:** "The feature graphic has tiny text that's unreadable on phones."
**Related:** Product Page (Store Listing), Screenshot Requirements, Preview Video / App Preview, Featured / Editorial Featuring
**Plain:** A wide promotional picture for an app in Google's store.
**Simple:** The poster above a movie theater entrance that gives you the idea before you read anything.

### store listing localization
**Meaning:** Providing translated and culturally adapted names, descriptions and screenshots per language for the store page. It can improve search and installs in a market, and should match what the app itself supports.
**Usage:** "The German listing shows English screenshots, regenerate them per locale."
**Related:** Localization (Cross-Platform), App Store Optimization (ASO), Custom Product Page (Apple), app name, subtitle and keywords
**Plain:** The app's store page written and illustrated in the local language.
**Simple:** A menu translated for visitors, with photos of dishes you actually serve them.

### store listing experiments (product page optimization)
**Meaning:** Tests run by the store that show different icons, screenshots or texts to portions of visitors and compare install rates. Google calls them store listing experiments and Apple product page optimization.
**Usage:** "Run the new icon as an experiment and let it collect enough traffic before deciding."
**Related:** conversion rate (store conversion), A/B Testing (Experiments, Mobile), Product Page (Store Listing), Custom Product Page (Apple)
**Plain:** Trying two versions of the store page to see which gets more downloads.
**Simple:** A baker puts two different signs out on alternate halves of the street and counts who walks in.

### app category ranking (top charts)
**Meaning:** An app's position in a store's lists for free, paid or top-earning apps, overall or per category. Rankings are driven by recent downloads and other signals, and the exact formulas are not published.
**Usage:** "The ad burst pushed us up the category chart for two days."
**Related:** Category (Store Category), download (app install count), user acquisition (UA), Featured / Editorial Featuring
**Plain:** The store's league table showing which apps are popular right now.
**Simple:** A music chart: a sudden rush of buyers lifts a song, and it slides once they stop.

### download (app install count)
**Meaning:** The number of times an app was fetched or installed, as reported by stores or analytics. Definitions differ between first installs, reinstalls, updates and devices, so figures from different tools rarely match.
**Usage:** "Are those downloads first-time installs or do they include reinstalls?"
**Related:** active installs, organic install, CPI (cost per install), Sales and Trends (Reports)
**Plain:** How many times people have put the app on their phone. It doesn't say whether they still use it.
**Simple:** Counting gym sign-ups tells you nothing about who still shows up.

### active installs
**Meaning:** The number of devices that currently have the app installed, based on devices recently seen by the store. It is lower than total downloads and shows real reach better.
**Usage:** "A hundred thousand downloads but only twenty thousand active installs."
**Related:** download (app install count), uninstall rate, DAU and MAU, update adoption
**Plain:** How many phones still have the app on them now.
**Simple:** Not how many plants you ever bought, but how many are still on the windowsill.

### DAU and MAU
**Meaning:** Daily and monthly active users: the number of unique users who used the app within a day or a 30-day window. What counts as active must be defined, and background events shouldn't count.
**Usage:** "DAU spiked because the silent push woke the app and we counted that as a session."
**Related:** stickiness (DAU/MAU ratio), Analytics SDK (Mobile), Event Taxonomy (Mobile Analytics), retention (day 1, day 7, day 30)
**Plain:** How many different people used the app today, and how many in the past month.
**Simple:** A library counting today's visitors and, separately, everyone who came at least once this month.

### stickiness (DAU/MAU ratio)
**Meaning:** Daily active users divided by monthly active users, indicating how often monthly users come back on a given day. A higher value suggests habitual use, though a sensible level depends on the kind of app.
**Usage:** "Stickiness is low, but it's a tax app, nobody needs it daily."
**Related:** DAU and MAU, retention (day 1, day 7, day 30), churn (app churn)
**Plain:** A measure of how often regular users return: every day or only now and then.
**Simple:** Of all the people who visited the bakery this month, what share is in line this morning?

### retention (day 1, day 7, day 30)
**Meaning:** The share of a group of new users who open the app again a given number of days after install. Early drop-off usually points to onboarding, performance or unmet expectations.
**Usage:** "Day 1 retention improved after we removed the forced sign-up."
**Related:** cohort (user cohort), churn (app churn), funnel (app funnel), stickiness (DAU/MAU ratio)
**Plain:** How many newcomers come back after one day, one week or one month.
**Simple:** Of ten people who tried the dance class, how many turn up the following week?

### churn (app churn)
**Meaning:** The loss of users or subscribers over a period, through no longer opening the app, uninstalling or canceling. For subscriptions, voluntary cancellations and failed payments are tracked separately because they need different fixes.
**Usage:** "A good part of our churn is just expired cards, turn on the grace period."
**Related:** retention (day 1, day 7, day 30), billing grace period (subscription grace period), subscription cancellation and expiry, Win-Back Offer (Apple)
**Plain:** People stopping using or paying for the app.
**Simple:** A leaky bucket: new water pours in while some keeps running out of the holes.

### uninstall rate
**Meaning:** The proportion of installs or users that remove the app within a period. Neither platform tells the app directly, so it is read from store statistics or estimated from push delivery failures.
**Usage:** "Uninstalls jumped right after we added the full-screen ads."
**Related:** active installs, churn (app churn), notification fatigue, app size (download size vs install size)
**Plain:** How many people delete the app after installing it.
**Simple:** Counting how many free samples end up in the trash by the exit.

### cohort (user cohort)
**Meaning:** A group of users who share a starting point, such as installing in the same week or from the same campaign, followed over time. Comparing cohorts shows whether product changes actually improved behavior.
**Usage:** "The cohort that got the new onboarding retains better at day 7."
**Related:** retention (day 1, day 7, day 30), LTV (lifetime value), A/B Testing (Experiments, Mobile), mobile attribution (MMP)
**Plain:** A batch of users who started around the same time, watched together.
**Simple:** A school year group: you compare how this year's class does against last year's at the same age.

### conversion rate (store conversion)
**Meaning:** The share of people who see an app's store listing and then install it. It depends on icon, screenshots, ratings, price and where the visitors came from, so compare similar traffic sources.
**Usage:** "New screenshots lifted store conversion for search traffic."
**Related:** store listing experiments (product page optimization), App Store Optimization (ASO), funnel (app funnel), organic install
**Plain:** Out of everyone who looks at the app's page, how many download it.
**Simple:** Of the people who stop at a market stall, how many walk away with a bag.

### funnel (app funnel)
**Meaning:** An ordered series of steps, such as install, sign-up, first action and purchase, measured to see how many users reach each one. A sharp drop between steps shows where to look.
**Usage:** "The funnel loses half the users at the notification permission screen."
**Related:** conversion rate (store conversion), Tracking Plan (Analytics), retention (day 1, day 7, day 30), paywall
**Plain:** A step-by-step count showing where people give up on the way to a goal.
**Simple:** Runners passing checkpoints in a race: fewer at each one, and a big gap shows where the hill is.

### user acquisition (UA)
**Meaning:** The work of bringing in new users through paid ads, store search, referrals, content and partnerships. Teams compare what a user costs to acquire with what that user is expected to earn.
**Usage:** "UA wants to scale the campaign, but the payback period is too long."
**Related:** CPI (cost per install), LTV (lifetime value), mobile attribution (MMP), Google Ads (App Campaigns)
**Plain:** Getting new people to install your app.
**Simple:** A new shop handing out flyers, putting up signs and asking regulars to bring a friend.

### organic install
**Meaning:** An install not attributed to any paid ad, typically from store search, browsing, word of mouth or a website. Attribution tools count whatever they can't match to a campaign here, so some are actually paid.
**Usage:** "Organic installs rise whenever the campaigns run, people see the ad and search later."
**Related:** user acquisition (UA), mobile attribution (MMP), App Store Optimization (ASO), Install Referrer (Play)
**Plain:** Someone found and installed the app on their own, without clicking a paid ad.
**Simple:** A diner who wandered in because the smell was good, not because of a voucher.

### CPI (cost per install)
**Meaning:** Advertising spend divided by the number of installs it produced. A cheap install is only worthwhile if those users stay and earn more than they cost.
**Usage:** "That network has a low CPI but almost nobody returns the next day."
**Related:** user acquisition (UA), LTV (lifetime value), Google Ads (App Campaigns), retention (day 1, day 7, day 30)
**Plain:** How much ad money it takes to get one new install.
**Simple:** Spend 100 on flyers, 50 people join: each new member cost you 2.

### LTV (lifetime value)
**Meaning:** The total revenue, or better margin, one user is expected to bring over their whole time with the app. It is estimated from retention and spending, so early predictions are uncertain.
**Usage:** "If LTV after store fees is below CPI, every install loses money."
**Related:** CPI (cost per install), ARPU and ARPPU, cohort (user cohort), churn (app churn)
**Plain:** What an average user is worth to the app in money over all the time they stay.
**Simple:** A coffee regular isn't worth one cup but every cup until they move away.

### ARPU and ARPPU
**Meaning:** Average revenue per user divides income by all active users in a period, and average revenue per paying user divides it only by those who paid. Together they show whether to improve the paying share or the spend.
**Usage:** "ARPPU is healthy, ARPU is tiny, so hardly anyone converts."
**Related:** LTV (lifetime value), monetization (app monetization), paywall, MRR (monthly recurring revenue)
**Plain:** The average money per user, and the average per user who actually pays.
**Simple:** Splitting the tip jar over every customer, or only over those who dropped something in.

### MRR (monthly recurring revenue)
**Meaning:** The predictable subscription income per month, with annual or other plans converted to a monthly amount. It excludes one-off purchases and ad income, and teams track new, expanded, canceled and recovered parts.
**Usage:** "Count the yearly plan as one twelfth per month in MRR."
**Related:** Subscriptions (Auto-Renewable), churn (app churn), RevenueCat, LTV (lifetime value)
**Plain:** The steady subscription money that comes in each month.
**Simple:** A gym adding up its monthly memberships, not the water bottles sold at the desk.

### free trial
**Meaning:** A period of free subscription access that renews into paid billing unless canceled. Stores manage it, and the paywall must clearly state the length, the price afterwards and that it renews.
**Usage:** "State the price after the free trial next to the button, review rejects it otherwise."
**Related:** Introductory Offer / Promotional Offer, paywall, Subscriptions (Auto-Renewable), dark pattern
**Plain:** Try the paid features free for a while. If you don't cancel, you start paying.
**Simple:** A newspaper delivered free for a week, with the bill starting the week after unless you call.

### monetization (app monetization)
**Meaning:** The ways an app earns money: paid downloads, in-app purchases, subscriptions, ads or sales of physical goods and services. The choice affects design, store fees, privacy duties and which payment method is allowed.
**Usage:** "Decide on monetization early, a paywall bolted on later feels like one."
**Related:** in-app purchase (IAP), hybrid monetization, paywall, Revenue Share (Store Cut)
**Plain:** The way an app makes money for its maker.
**Simple:** A museum may charge at the door, sell guidebooks, offer a yearly pass or put sponsors' names on the wall.

### in-app purchase (IAP)
**Meaning:** Buying digital content or features inside an app through the store's billing system, such as coins, an unlock or a subscription. The store takes a share, and apps must deliver, record and restore what was bought.
**Usage:** "Acknowledge the IAP on Android or Google refunds it automatically."
**Related:** consumable and non-consumable purchase (in-app purchase types), Google Play Billing Library, StoreKit (StoreKit 2), Restore Purchases
**Plain:** Paying for extras from within an app, with the money going through the app store.
**Simple:** Buying more tokens at a counter inside the arcade, run by the landlord who keeps a cut.

### hybrid monetization
**Meaning:** Combining income sources in one app, usually ads for free users plus purchases or a subscription that unlocks extras or removes ads. The mix has to avoid ads putting off the people most likely to pay.
**Usage:** "Subscribers see no ads, everyone else gets rewarded videos."
**Related:** monetization (app monetization), banner, interstitial and rewarded ads, in-app purchase (IAP), paywall
**Plain:** An app that earns in more than one way at once.
**Simple:** A streaming service with a free plan that has commercials and a paid plan without.

### banner, interstitial and rewarded ads
**Meaning:** Three common formats: a banner is a strip that stays on screen, an interstitial fills the screen at a break, and a rewarded ad is watched by choice in exchange for something in the app.
**Usage:** "Show the interstitial between levels, never while someone is mid-task."
**Related:** mobile ads SDK (AdMob), eCPM and fill rate, ad mediation, monetization (app monetization)
**Plain:** A small ad strip, a full-page ad between steps, or an ad you choose to watch to get a bonus.
**Simple:** A poster along the wall, a commercial break, and a free snack for hearing a short pitch.

### eCPM and fill rate
**Meaning:** eCPM is the effective ad revenue per thousand impressions, and fill rate is the share of ad requests that actually receive an ad. Looking at only one misleads, since a high price with few filled requests earns little.
**Usage:** "The new network has great eCPM but a terrible fill rate in our region."
**Related:** ad mediation, banner, interstitial and rewarded ads, mobile ads SDK (AdMob), ARPU and ARPPU
**Plain:** How much a thousand ad views earn, and how often there is actually an ad to show when asked.
**Simple:** A taxi's fare per ride matters, and so does how often a passenger is waiting at all.

### ad mediation
**Meaning:** A layer that lets several ad networks compete for each ad slot, through ordered priority lists or real-time bidding. It aims to raise revenue and fill rate, at the cost of extra SDKs to maintain and declare.
**Usage:** "Every mediation adapter adds to app size and to our privacy declarations."
**Related:** eCPM and fill rate, mobile ads SDK (AdMob), SDK Inventory / SDK Declaration, app-ads.txt
**Plain:** A go-between that asks several ad companies and picks the best offer.
**Simple:** Getting quotes from several buyers before selling your old car to the highest.

### app-ads.txt
**Meaning:** A text file on the developer's website listing which ad companies are authorized to sell the app's ad inventory, following an IAB Tech Lab standard. Buyers use it to reject spoofed inventory, and a missing entry can reduce revenue.
**Usage:** "Add the new network's line to app-ads.txt before turning it on."
**Related:** ad mediation, mobile ads SDK (AdMob), eCPM and fill rate
**Plain:** A public list saying who is really allowed to sell advertising space in your app.
**Simple:** A list at the box office naming the official ticket resellers, so buyers can spot fakes.

### GDPR consent in apps (consent management platform)
**Meaning:** Asking users in the European Economic Area for permission before tracking or processing data that needs consent, usually through a consent SDK. Refusing must be as easy as accepting, and SDKs must wait for the answer.
**Usage:** "The ad SDK initializes before the consent dialog, that's a problem."
**Related:** App Tracking Transparency (ATT), Data Safety (Play), mobile ads SDK (AdMob), dark pattern
**Plain:** The app asks before following you for ads. GDPR is the European data protection law.
**Simple:** A photographer asks before taking your picture, and "no" gets the same friendly nod as "yes".

### ATT opt-in rate
**Meaning:** The share of users shown Apple's App Tracking Transparency prompt who allow tracking. It affects access to the advertising identifier and therefore ad revenue and attribution, and apps may not reward or pressure people to agree.
**Usage:** "Opt-in rate went up when we asked after the first session instead of at launch."
**Related:** App Tracking Transparency (ATT), IDFA (Identifier for Advertisers), SKAdNetwork, permission priming (pre-permission prompt, soft ask)
**Plain:** How many iPhone users say yes when an app asks to track them across other apps.
**Simple:** Out of everyone asked whether they'd like the loyalty card, the share who take it.

### mobile attribution (MMP)
**Meaning:** Determining which ad, link or channel led to an install or later action. A mobile measurement partner collects signals from its SDK, ad networks and platform frameworks and reports them in one place, within privacy limits.
**Usage:** "The MMP and the ad network disagree because their attribution windows differ."
**Related:** AppsFlyer, Adjust and Branch, SKAdNetwork, AdAttributionKit, Install Referrer (Play)
**Plain:** Working out which ad brought a new user. MMP means mobile measurement partner, a company that does the counting.
**Simple:** Asking new customers "how did you hear about us?", except software tries to answer it for them.

### AppsFlyer, Adjust and Branch
**Meaning:** Commercial services with SDKs for measuring which campaigns drive installs and in-app events, and for links that route users to the right screen, even after installing first. Each added SDK must be covered in privacy declarations.
**Usage:** "Branch handles the referral link, so the friend lands on the invite screen after install."
**Related:** mobile attribution (MMP), Deferred Deep Linking (Install Referrer), SDK Inventory / SDK Declaration, Deep Link / Universal Link
**Plain:** Companies that help app makers see which ads work and make links that open the right place in an app.
**Simple:** A coded voucher that tells the shop which leaflet you got and which shelf you wanted.

### Google Advertising ID (GAID, AAID)
**Meaning:** A resettable identifier on Android devices with Google Play services, used for advertising and measurement. Users can delete it, after which apps receive zeros, and apps targeting recent versions must declare a permission to read it.
**Usage:** "Don't use the advertising ID as a user ID, it can vanish or change."
**Related:** IDFA (Identifier for Advertisers), mobile attribution (MMP), Data Safety (Play), mobile ads SDK (AdMob)
**Plain:** A number Android gives for ad purposes, which you can reset or remove.
**Simple:** A nickname you give advertisers that you can change or take back whenever you like.

### privacy policy (app privacy policy)
**Meaning:** A public page stating what data the app and its SDKs collect, why, who receives it, how long it is kept and how to delete it. Both major stores require a link, and it must match their privacy declarations.
**Usage:** "We added crash reporting, so the privacy policy and the store labels need updating."
**Related:** Privacy Nutrition Label, Data Safety (Play), Account Deletion Requirement, Privacy Manifest (Required Reason APIs)
**Plain:** A page explaining what the app learns about you and what it does with it.
**Simple:** The notice at a building entrance saying cameras are recording, who sees the footage and how long it's kept.

### COPPA and children's apps
**Meaning:** COPPA is a US law requiring parental consent before collecting personal data from children under 13. Apps aimed at children also face stricter store rules on ads, tracking, external links and purchases, and other regions have their own laws.
**Usage:** "This targets kids, so the analytics and ad SDKs have to be checked for COPPA."
**Related:** Kids Category / Designed for Families, age signals (Declared Age Range API, Play Age Signals API), Age Rating (IARC / Apple Age Bands), GDPR consent in apps (consent management platform)
**Plain:** Extra rules that protect children's information. COPPA stands for Children's Online Privacy Protection Act.
**Simple:** A playground has stricter safety rules than a parking lot, because of who is playing there.

### DMA (Digital Markets Act for apps)
**Meaning:** An EU law placing duties on large gatekeeper platforms, including Apple and Google. For app developers it affects alternative app stores, sideloading and steering users to outside payment options, with platform-specific terms and fees that keep changing.
**Usage:** "Check the current EU terms before we add an external payment link under the DMA."
**Related:** Alternative Marketplace (EU DMA), install from web (Web Distribution in the EU), External Purchase Link (Store Rules Exception), Core Technology Commission (CTC, Apple EU fee)
**Plain:** A European law that makes the biggest phone platforms allow more choice in where to get apps and how to pay.
**Simple:** A mall owner who also runs the only cash register is told to let shops use their own.

### F-Droid
**Meaning:** A community-run app store and repository for free and open-source Android apps. It usually builds apps from their source code itself and labels features some users may dislike, and users can add other repositories.
**Usage:** "To get into F-Droid we need a build without the proprietary SDKs."
**Related:** Side-loading (Sideloading), APK (Android Package), Build Variants (Gradle build types, product flavors), Installer Verification
**Plain:** An alternative Android app store that only offers apps whose code anyone can inspect.
**Simple:** A community market where every jar comes with its full recipe.

### Amazon Appstore, Galaxy Store and AppGallery
**Meaning:** App stores run by Amazon, Samsung and Huawei as alternatives to Google Play. Amazon's now runs only on its own devices, such as Fire tablets, and each store has its own account, review and sometimes billing or services SDKs.
**Usage:** "The AppGallery build can't use Google Play services, so maps and push need swapping."
**Related:** Google Play Store (Google Play), Device Fragmentation (Android), Build Variants (Gradle build types, product flavors)
**Plain:** Other shops for Android apps, run by device makers or Amazon.
**Simple:** Selling your jam in three more shops, each with its own shelf rules and paperwork.

### APKMirror
**Meaning:** A website hosting APK files of Android apps, including older versions, and checking that their signatures match the original developer's. Installing from it is sideloading, and split APKs may need a companion installer.
**Usage:** "Grab the previous release from APKMirror to reproduce the upgrade bug."
**Related:** APK (Android Package), Side-loading (Sideloading), Split APK, Signature Scheme v2
**Plain:** A website where you can download Android app files outside the official store.
**Simple:** An archive of back issues, where each copy is checked to carry the publisher's genuine seal.

### install from web (Web Distribution in the EU)
**Meaning:** An Apple option in the European Union that lets eligible developers offer their own iOS apps for download from their registered website. Apps must be notarized, and a system sheet shows details of the app and its developer before the user installs it.
**Usage:** "Web Distribution only covers EU users, so we still need the App Store release too."
**Related:** DMA (Digital Markets Act for apps), Alternative Marketplace (EU DMA), Notarization (macOS), Side-loading (Sideloading)
**Plain:** In the EU, some iPhone apps can be downloaded straight from the maker's website.
**Simple:** Buying eggs at the farm gate, from a farm that has passed an inspection, instead of only at the supermarket.

### bundletool
**Meaning:** Google's command-line tool that builds Android App Bundles and turns them into the APK sets a device would receive. Developers use it to test splits locally before uploading.
**Usage:** "Use bundletool to install the bundle on a real phone and check the language splits."
**Related:** AAB (Android App Bundle), Split APK, ADB (Android Debug Bridge), Play Feature Delivery (dynamic feature module)
**Plain:** A tool that turns the package meant for the store into installable files for a particular phone.
**Simple:** Taking a whole furniture catalog order and packing just the parts one customer's room needs.

### build upload (Transporter, Play upload)
**Meaning:** Sending the signed package to the store's servers: an IPA to App Store Connect via Xcode, Transporter or CI tools, or a bundle to Play Console or its API. Each upload needs a new build number or version code.
**Usage:** "Upload rejected, that version code was already used."
**Related:** IPA (iOS App Store Package), AAB (Android App Bundle), versionCode and versionName, Fastlane (xcodebuild / gym / match)
**Plain:** Transferring the finished app file to the store.
**Simple:** Dropping a numbered envelope at the office: a second one with the same number is handed back.

### pre-launch report
**Meaning:** A Play Console feature that installs an uploaded testing build on real devices, crawls it automatically and reports crashes, performance, accessibility and security findings. A test login helps it get past sign-in screens.
**Usage:** "The pre-launch report found a crash on a tablet nobody here owns."
**Related:** Google Play Console, Firebase Test Lab, monkey test (UI Exerciser Monkey), Closed Testing (Play)
**Plain:** Google automatically tries your app on several phones before release and tells you what broke.
**Simple:** A trial run by a crew of robot shoppers who try every door before opening day.

### 12 testers rule (closed testing requirement)
**Meaning:** Google Play's requirement that newer personal developer accounts run a closed test with at least 12 testers opted in for 14 days in a row before they can apply for production access. Organization accounts are not subject to it.
**Usage:** "Start the closed test now, we need twelve people opted in for two weeks."
**Related:** Closed Testing (Play), tester feedback and invite link, Google Play Console, production release
**Plain:** New individual developers must have a dozen people test their app for two weeks before Google lets them publish it.
**Simple:** A new driver needs supervised practice hours before being allowed on the road alone.

### tester feedback and invite link
**Meaning:** The way people join a test, through an email invitation, public link or tester list, and send back screenshots and comments. TestFlight has built-in feedback, and Play shows private feedback in the console.
**Usage:** "Send the opt-in link, installing from search won't give them the beta."
**Related:** TestFlight (Distribution), Internal vs External Testers (TestFlight), Open Testing (Play), beta tester
**Plain:** A link that lets chosen people try an unfinished app and report back.
**Simple:** An invitation to a tasting evening, with comment cards on every table.

### app transfer
**Meaning:** Moving an app from one developer account to another while keeping its identity, ratings and users. Conditions apply, and things tied to the team, such as keychain access groups, push keys or integrations, may need rework.
**Usage:** "Plan the app transfer carefully, the team ID changes and stored logins may be lost."
**Related:** Team ID, Bundle ID, App Store Connect, Google Play Console
**Plain:** Handing an app over to a new owner without users having to install a different one.
**Simple:** A café changes owners but keeps its name and regulars; some locks and accounts still need changing.

### account termination (developer ban)
**Meaning:** A store permanently closing a developer account for serious or repeated violations, removing its apps and usually barring new or related accounts. Keeping policy notices answered and SDKs compliant helps avoid it.
**Usage:** "Fix the policy strike today, repeated ones can end in account termination."
**Related:** Policy Violation / Enforcement (Play), Appeal (Store Appeal), Developer Account Standing (Good Standing), unpublishing an app (removed from sale)
**Plain:** The store shuts a developer out and takes their apps down.
**Simple:** A stallholder who keeps breaking market rules loses the spot, and can't return under a cousin's name.

### unpublishing an app (removed from sale)
**Meaning:** Taking an app off the store so new users can't find or install it. People who already have it keep it and may be able to redownload or update it depending on the store, so the backend often has to keep running.
**Usage:** "We unpublished it, but the old clients still hit the API every day."
**Related:** Force Upgrade (Forced Update), active installs, subscription cancellation and expiry, Kill Switch
**Plain:** Removing an app from the store. It doesn't vanish from phones that already have it.
**Simple:** A book goes out of print, but the copies on people's shelves stay there.

### update adoption
**Meaning:** The speed and share at which users move to a new app version. Because old versions linger for months, servers must stay backward compatible or enforce a minimum version.
**Usage:** "Adoption is slow, keep the old endpoint until the previous version is nearly gone."
**Related:** API Versioning (Mobile Backends), Force Upgrade (Forced Update), in-app updates (Play In-App Updates API), automatic updates
**Plain:** How quickly people get the newest version onto their phones.
**Simple:** After a new bus timetable, some riders still show up with the old leaflet for weeks.

### automatic updates
**Meaning:** The store installing new app versions in the background without the user confirming each one, often only on Wi-Fi or while charging. Users can turn it off, so not everyone gets a release promptly.
**Usage:** "Auto-update hasn't reached them yet, tell them to update manually from the store page."
**Related:** update adoption, Phased Release (Apple), in-app updates (Play In-App Updates API), versionCode and versionName
**Plain:** Your phone updates apps by itself.
**Simple:** A magazine subscription that puts the new issue on your table without you going to the kiosk.

### app portfolio
**Meaning:** The whole set of apps one developer or company publishes. Shared code, accounts and cross-promotion help, but a policy problem on the account can affect all of them.
**Usage:** "Move the login into a shared module, we have five apps in the portfolio."
**Related:** account termination (developer ban), Monorepo (Mobile), user acquisition (UA), app transfer
**Plain:** All the apps that one maker has out.
**Simple:** A bakery chain's shops: one recipe book serves them all, and one scandal hurts every branch.

### launch day
**Meaning:** The day an app goes public, coordinated with marketing and support. Teams get approval in advance and release manually, watch crashes and server load and have fixes and kill switches ready.
**Usage:** "Get it approved early and hold the release, so launch day is just a button press."
**Related:** Phased Rollout Monitoring, Managed Publishing (Play), Pre-Register / Coming Soon (Play), Kill Switch
**Plain:** The day the app first becomes available to everyone.
**Simple:** Opening night: the rehearsals are done, and someone stands by the fuse box just in case.

### chargeback and refund abuse
**Meaning:** Users or fraudsters getting money back through the store or bank while keeping what they bought. Apps watch refund notifications and revoke entitlements or balances on the server.
**Usage:** "They buy coins, spend them and request a refund, handle the refund notification."
**Related:** Refund Handling (Store-Mediated), App Store Server Notifications (Apple), Real-Time Developer Notifications (RTDN), Receipt Validation (Server-Side)
**Plain:** Someone gets their money back but tries to keep the goods.
**Simple:** Returning a dress for a refund after wearing it to the party.

### subscription cancellation and expiry
**Meaning:** Canceling turns off auto-renewal, but access normally continues until the paid period ends, when the subscription expires. Apps should check the current expiry and state rather than lock users out at the moment of canceling.
**Usage:** "They canceled yesterday, but they've paid until the end of the month, don't remove access."
**Related:** Subscriptions (Auto-Renewable), billing grace period (subscription grace period), churn (app churn), Receipt Validation (Server-Side)
**Plain:** Stopping the renewal isn't the same as losing access. You keep what you already paid for.
**Simple:** Giving notice on a parking space: you may still park there until the month you paid for runs out.

### upgrade, downgrade and crossgrade
**Meaning:** Switching between subscription plans: to a higher tier, a lower one or an equivalent one with a different length. The store decides or lets you choose when it takes effect and how money is prorated.
**Usage:** "The downgrade only applies at the next renewal, so keep premium until then."
**Related:** Subscription Groups (Apple), Google Play Billing Library, StoreKit (StoreKit 2), Subscriptions (Auto-Renewable)
**Plain:** Changing to a bigger, smaller or equally sized paid plan.
**Simple:** Swapping seats at a season-ticket office: a better row, a cheaper one, or the same row on different days.
