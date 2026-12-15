# Store and Distribution

### Google Play Console
**Meaning:** Google's developer portal for publishing Android apps, managing releases, pricing, and analytics. Play Console governs tracks, policies, and payments.
**Usage:** "Create the production release in Play Console and start the rollout."
**Related:** App Bundle, Release Track, Play Integrity, Data Safety

### App Store Connect
**Meaning:** Apple's portal for submitting iOS apps, managing metadata, pricing, TestFlight, and analytics. App Store Connect is the center of Apple's distribution process.
**Usage:** "Submit the build for review from App Store Connect tonight."
**Related:** TestFlight, App Review, IPA, Metadata

### App Review (Apple)
**Meaning:** Apple's human-plus-automated review of submitted apps against the App Store Review Guidelines. Review typically takes 24-48 hours per submission.
**Usage:** "App Review rejected us for the missing account-deletion flow."
**Related:** Guidelines, Rejection, Expedited Review, Resolution Center

### Review Guidelines (App Store Review Guidelines)
**Meaning:** Apple's published rules covering safety, performance, business, design, and legal compliance. Guideline 4.2 (minimum functionality) and 5.1.1 (privacy) cause frequent rejections.
**Usage:** "Guideline 4.2 flagged the web-wrapper build as spam."
**Related:** App Review, Policy, Rejection Reasons, Minimum Functionality

### Resolution Center
**Meaning:** Apple's in-portal messaging thread for review rejections and responses. Developers reply with fixes, notes, or appeals inside the same submission.
**Usage:** "Reply in Resolution Center with the demo credentials and a video."
**Related:** App Review, Rejection, Appeal, Review Notes

### Review Notes (Notes for Review)
**Meaning:** Developer-supplied explanations, demo accounts, and activation steps for reviewers. Clear review notes cut rejection cycles dramatically.
**Usage:** "Put the test account and unlock steps in the review notes."
**Related:** App Review, Demo Account, Metadata, Submission

### Expedited Review
**Meaning:** Apple's faster review lane for time-sensitive fixes and events, granted on request. Expedited reviews still enforce the full guidelines.
**Usage:** "Request expedited review: the outage fix can't wait two days."
**Related:** App Review, Urgent Fix, Submission, SLA

### Release Track (Play)
**Meaning:** Play channels (internal, closed, open, production) controlling who receives builds. Tracks sequence testing before general availability.
**Usage:** "Promote the build from closed testing to the production track."
**Related:** Closed Testing, Staged Rollout, Internal Testing, Open Testing

### Internal Testing (Play)
**Meaning:** Play's fastest track delivering builds to listed testers within minutes without review. Internal testing suits CI artifacts and smoke tests.
**Usage:** "Send every CI build to internal testing for the team."
**Related:** Release Track, Closed Testing, Tester List, App Bundle

### Closed Testing (Play)
**Meaning:** Play's track distributing builds to named testers before production, requiring minimum tester counts for new personal accounts. Closed tests catch policy and crash issues early.
**Usage:** "Run two weeks of closed testing to satisfy the new-account rule."
**Related:** Release Track, Open Testing, Production, Tester Management

### Open Testing (Play)
**Meaning:** Play's public beta track anyone can join from an opt-in link. Open testing gathers broad feedback before production rollout.
**Usage:** "Open the beta to the community through the open testing link."
**Related:** Closed Testing, Production, Beta, Feedback

### Staged Rollout (Phased Release)
**Meaning:** Releasing to a growing percentage of users over days to catch crashes at limited blast radius. iOS phased release ramps 1% daily over seven days.
**Usage:** "Pause the staged rollout at 10%: crash reports are spiking."
**Related:** Phased Release, Gradual Rollout, Halt Rollout, Percentage Rollout

### Phased Release (Apple)
**Meaning:** App Store Connect's automatic seven-day ramp from 1% to 100% of users. Developers can pause or resume the ramp daily.
**Usage:** "Enable phased release so a bad build only hits 1% on day one."
**Related:** Staged Rollout, Release Ramp, Pause, Monitoring

### Halt / Pause Rollout
**Meaning:** Stopping a staged rollout's progression while investigating issues. Pausing preserves the current percentage without advancing.
**Usage:** "Halt the rollout until the hotfix clears closed testing."
**Related:** Staged Rollout, Rollback, Incident Response, Monitoring

### Rollback / Release Rollback
**Meaning:** Reverting production users to the previous stable build. Play supports quick rollback to the last good release.
**Usage:** "Rollback production to yesterday's build while we debug."
**Related:** Halt Rollout, Previous Release, Hotfix, Incident

### Managed Publishing (Play)
**Meaning:** The Play setting holding approved releases until the developer manually publishes. Managed publishing separates review approval from release timing.
**Usage:** "Keep managed publishing on so Friday approvals don't ship Friday night."
**Related:** Review, Release Timing, Production Track, Scheduling

### Pre-Register / Coming Soon (Play)
**Meaning:** Play listings that collect interest before launch, enabling install on release day. Pre-registration builds an install base for launch spikes.
**Usage:** "Open pre-registration two weeks before the launch date."
**Related:** Product Page, Launch, Wishlist, Release Date

### Product Page (Store Listing)
**Meaning:** The public store page: title, screenshots, description, ratings, and policy disclosures. Listings are localized per market and A/B tested.
**Usage:** "Localize the product page screenshots for the German market."
**Related:** Metadata, Localization, Screenshots, ASO

### App Store Optimization (ASO)
**Meaning:** Optimizing title, keywords, and visuals for store search ranking and conversion. ASO treats the listing as a landing page under constant test.
**Usage:** "ASO test: new first screenshot lifted conversion 8%."
**Related:** Product Page, Keywords, Icon Test, Conversion Rate

### Custom Product Page (Apple)
**Meaning:** Alternate App Store product pages per campaign, feature, or audience segment. Custom pages tailor messaging without changing the default listing.
**Usage:** "Launch a custom product page for the holiday campaign link."
**Related:** Product Page, Deep Link, Campaign, In-App Events

### In-App Events (Apple)
**Meaning:** Timed promotional events (quests, live streams, sales) surfaced on product pages. In-app events drive re-engagement from the store itself.
**Usage:** "Schedule the tournament as an in-app event for Friday."
**Related:** Product Page, Engagement, Metadata, Promotion

### Preview Video / App Preview
**Meaning:** A short video on the store page demonstrating the app in use. Previews must capture real gameplay/UI per store rules.
**Usage:** "Replace the app preview: reviewers flagged the fake UI capture."
**Related:** Product Page, Screenshots, Video Requirements, Metadata

### Screenshot Requirements
**Meaning:** Store rules on size, count, and device classes for screenshots. Mis-sized or device-mismatched screenshots cause metadata rejections.
**Usage:** "The 6.9-inch screenshots are missing, so the listing is incomplete."
**Related:** Product Page, Device Classes, Metadata, Localization

### Age Rating (IARC / Apple Age Bands)
**Meaning:** Content ratings assigned by questionnaire (violence, gambling, mature themes) controlling storefront visibility. Ratings map differently per region.
**Usage:** "Update the age rating questionnaire for the new gambling mechanic."
**Related:** Content Rating, IARC, Questionnaire, Regional Ratings

### Content Rating (IARC)
**Meaning:** The International Age Rating Coalition questionnaire producing ratings per territory from one submission. IARC ratings feed both Play and other stores.
**Usage:** "Complete the IARC questionnaire once; Play derives regional ratings."
**Related:** Age Rating, Questionnaire, Territory Ratings

### Data Safety (Play)
**Meaning:** Play Console's disclosure of data collected, shared, purposes, and security practices. Data Safety must match actual SDK behavior.
**Usage:** "Declare the analytics SDK's device ID in Data Safety or face removal."
**Related:** Privacy Label, Data Collection, SDK Declaration, Policy

### Privacy Nutrition Label (Apple)
**Meaning:** App Store Connect's structured disclosure of data types collected and linked to identity. The label renders on the product page.
**Usage:** "Fix the label: we link the email for marketing but said we don't."
**Related:** Data Safety, Privacy Manifest, Data Linked to You, Tracking

### Data Collection Declaration
**Meaning:** The formal statement of what user data an app and its SDKs collect, share, and retain. Declarations are audited against binary behavior.
**Usage:** "Audit every SDK against the data collection declaration."
**Related:** Data Safety, SDK Inventory, Privacy, Accuracy

### SDK Inventory / SDK Declaration
**Meaning:** The list of third-party SDKs embedded in the app and their data practices. Both stores increasingly require SDK-level declarations.
**Usage:** "The SDK inventory missed the attribution SDK added last sprint."
**Related:** Third-Party SDK, Data Safety, Privacy Manifest, Dependencies

### Account Deletion Requirement
**Meaning:** Apple and Google rules requiring in-app account deletion when account creation is supported. Deletion must remove data, not just disable login.
**Usage:** "Add the account deletion flow: review rejects account apps without it."
**Related:** Guideline 5.1.1(v), Privacy, Data Deletion, Account Settings

### Kids Category / Designed for Families
**Meaning:** Store programs for children with stricter ads, data, and design rules. Kids-category apps face additional review and monetization limits.
**Usage:** "Designed for Families bans personalized ads in our kids' mode."
**Related:** Age Rating, COPPA, Ads Policy, Family Policy

### Teacher / Education Distribution
**Meaning:** Store channels for schools: Apple School Manager volume purchasing, Google Play education collections. Education distribution adds management controls.
**Usage:** "Deploy through Apple School Manager to the district devices."
**Related:** Volume Purchasing, MDM, Education, Bulk Deployment

### Managed Google Play (Android Enterprise)
**Meaning:** Google's enterprise store letting organizations approve and deploy private apps to managed devices. Managed Play controls work-profile app catalogs.
**Usage:** "Publish the internal app to Managed Google Play for field devices."
**Related:** Android Enterprise, Work Profile, Private App, MDM

### Private App (Play)
**Meaning:** An Android app published only to an organization via Managed Google Play, invisible to consumers. Private apps skip public-store review.
**Usage:** "Ship the warehouse app as a private app to the org's devices."
**Related:** Managed Google Play, Organization, Enterprise, Internal Distribution

### Volume Purchasing (Apple Business/School Manager)
**Meaning:** Bulk buying and deploying apps through Apple Business or School Manager. Volume apps are pushed by MDM without redemption codes.
**Usage:** "Push the app via volume purchasing to every supervised iPad."
**Related:** MDM, Managed Distribution, Apple Business Manager, Licenses

### TestFlight (Distribution)
**Meaning:** Apple's beta pipeline for internal (100) and external (10,000) testers with Feedback collection. Builds expire after 90 days in TestFlight.
**Usage:** "External TestFlight needs Beta App Review before testers see it."
**Related:** Beta App Review, Internal Testing, Feedback, Expiry

### Beta App Review
**Meaning:** Apple's lighter-weight review required before external TestFlight distribution. Beta review checks crashes, metadata, and guideline basics.
**Usage:** "Beta App Review cleared it in a day; external testers get it tomorrow."
**Related:** TestFlight, App Review, External Testing, Expedited

### Internal vs External Testers (TestFlight)
**Meaning:** Internal testers (team members) skip beta review; external testers are public invites who require it. The groups map to risk tolerance.
**Usage:** "Internal testers get builds instantly; externals wait for beta review."
**Related:** TestFlight, Beta Review, Tester Groups, Invites

### Build Expiry (TestFlight 90-Day)
**Meaning:** TestFlight builds stop launching 90 days after upload. Expired builds force fresh uploads for continued testing.
**Usage:** "The test build expired mid-sprint: upload a fresh one."
**Related:** TestFlight, Build Versioning, Upload, Staleness

### Versioning (Marketing Version / Build Number)
**Meaning:** The pair of human version (1.2.0) and monotonically increasing build number (42). Apple and Play enforce increasing version codes per release.
**Usage:** "Bump the build number: Play rejects duplicate versionCode 41."
**Related:** versionCode, CFBundleVersion, Semantic Versioning, Release Train

### Semantic Versioning (Mobile)
**Meaning:** MAJOR.MINOR.PATCH conventions signaling breaking vs compatible changes. Mobile teams adapt semver to monthly trains plus hotfixes.
**Usage:** "Breaking API change bumps major to 3.0.0 across both stores."
**Related:** Versioning, Release Train, Changelog, Hotfix

### Release Train
**Meaning:** A scheduled cadence bundling features into periodic store releases. Trains trade freshness for review predictability.
**Usage:** "The feature missed the release train; it rides the next one."
**Related:** Releases, Cutoff, Cherry-Pick, Hotfix Branch

### Release Notes (What's New)
**Meaning:** The user-facing changelog shown on update prompts and store pages. Release notes are localized and character-limited per store.
**Usage:** "Localize the What's New notes before submitting the rollout."
**Related:** Changelog, Localization, Product Page, Update Prompt

### Expedited / Hotfix Release
**Meaning:** Out-of-band patches bypassing the normal train for critical fixes. Hotfixes still pass review but skip feature freeze.
**Usage:** "Ship a hotfix release straight to production bypassing the train."
**Related:** Expedited Review, Release Train, Rollback, Cherry-Pick

### Cherry-Pick (Release Branching)
**Meaning:** Copying selected commits onto a release branch for a targeted fix. Cherry-picks keep hotfixes minimal and reviewable.
**Usage:** "Cherry-pick just the crash fix onto the 2.4 release branch."
**Related:** Hotfix, Release Branch, Backport, Git Cherry-Pick

### App Store Search Ads (Apple Search Ads)
**Meaning:** Apple's auction ads placed in App Store search results by keyword. Search Ads drive installs directly in the storefront.
**Usage:** "Bid on competitor keywords in Apple Search Ads this quarter."
**Related:** ASO, Paid Acquisition, Keywords, Campaign

### Google Ads (App Campaigns)
**Meaning:** Google's automated app-install campaigns bidding across Search, Play, and YouTube inventory. App campaigns optimize for installs and in-app actions.
**Usage:** "Feed app campaigns the right events or it optimizes for junk installs."
**Related:** UAC, Acquisition, Attribution, SKAdNetwork

### Deferred Deep Linking (Install Referrer)
**Meaning:** Preserving campaign parameters through install so the app opens the intended screen after first launch. Play Install Referrer carries the parameters.
**Usage:** "Deferred deep link lands new users on the shared product page."
**Related:** Deep Link, Attribution, Install Referrer, Campaign Parameters

### Install Referrer (Play)
**Meaning:** The API returning referrer strings from the install click, carrying UTM and campaign data. The referrer bridges store click to first launch.
**Usage:** "Read the Install Referrer once on first launch and persist attribution."
**Related:** Deferred Deep Linking, Attribution, UTM, Play Console

### Ratings & Reviews Prompt (In-App Review)
**Meaning:** Store-provided flows asking satisfied users to rate without leaving the app: Play In-App Review and Apple's requestReview. Prompt timing is policy-constrained.
**Usage:** "Trigger the in-app review prompt after a successful checkout, not at launch."
**Related:** SKStoreReviewController, Review API, Rating Prompt, Policy

### Review Response (Developer Reply)
**Meaning:** Public replies to user reviews on the store allowing clarification and support. Thoughtful replies lift conversion and star averages.
**Usage:** "Reply to the 1-star review with steps and a contact: it converted others."
**Related:** Ratings, Support, Product Page, Reputation

### Rating Transparency / Fake Reviews Ban
**Meaning:** Store prohibitions on incentivized or fabricated ratings. Fake-review schemes trigger removal and account penalties.
**Usage:** "Never incentivize reviews with in-app currency: that's a ban."
**Related:** Review Manipulation, Policy, Enforcement, Account Standing

### Policy Violation / Enforcement (Play)
**Meaning:** Play actions ranging from warnings and app removal to developer-account termination for policy breaches. Repeat violations escalate penalties.
**Usage:** "A policy violation removed the app until we fixed the declaration."
**Related:** Enforcement, Appeal Process, Account Termination, Remediation

### Appeal (Store Appeal)
**Meaning:** The formal request to overturn a rejection or enforcement decision with evidence. Appeals succeed on documented compliance, not pleading.
**Usage:** "Appeal with the screen recording showing the deletion flow works."
**Related:** Resolution Center, Rejection, Evidence, Reinstatement

### Developer Account Standing (Good Standing)
**Meaning:** The account health record tracking violations, strikes, and trust standing. Standing determines expedited handling, fees, and termination risk.
**Usage:** "Two more strikes and the account standing hits termination review."
**Related:** Policy Violation, Enforcement, Trust, Account Health

### Developer Program Fee
**Meaning:** The annual Apple Developer Program ($99) and one-time Play registration ($25) fees for publishing rights. Fees gate store submission privileges.
**Usage:** "Renew the developer program fee before the membership lapses."
**Related:** Enrollment, Membership, Publishing Rights, Renewal

### D-U-N-S Number (Apple Enrollment)
**Meaning:** The Data Universal Numbering System identifier required for organizational Apple Developer enrollment. D-U-N-S verifies legal entities.
**Usage:** "Enrollment stalled waiting on the D-U-N-S number for the subsidiary."
**Related:** Enrollment, Legal Entity, Verification, Organization Account

### Tax and Banking (Store Payouts)
**Meaning:** The tax forms and bank details required to sell apps and receive payouts. Incomplete tax/banking blocks paid apps and subscriptions.
**Usage:** "Complete the tax forms in App Store Connect or sales pause."
**Related:** Payouts, Revenue, Paid Apps, Contracts

### Paid Apps / Pricing Tiers
**Meaning:** Upfront-price tiers converting to absolute prices per region. Pricing is set per storefront matrix and adjusted for currency.
**Usage:** "Raise the price tier; regional matrices update automatically."
**Related:** Pricing, Revenue, Tier Matrix, Regional Pricing

### Subscriptions (Auto-Renewable)
**Meaning:** Recurring in-app purchases renewing automatically until cancelled, with intro offers and family sharing variants. Subscriptions require grace-period handling.
**Usage:** "Handle billing retry and grace periods for the auto-renewable subscription."
**Related:** IAP, Grace Period, Intro Offer, ROC (RevenueCat)

### Subscription Groups (Apple)
**Meaning:** Apple groupings where users hold one active subscription per group, with upgrade/downgrade paths. Groups prevent stacking competitor tiers.
**Usage:** "Put Monthly and Yearly in one group so upgrades replace, not duplicate."
**Related:** Subscriptions, Upgrade/Downgrade, Cross-Grade, Entitlement

### Introductory Offer / Promotional Offer
**Meaning:** Trial or discounted subscription periods to convert users, with strict eligibility rules. Intro offers are powerful but policy-fenced.
**Usage:** "Offer a 7-day intro trial only to users who never subscribed."
**Related:** Subscription, Free Trial, Eligibility, Win-Back

### Win-Back Offer (Apple)
**Meaning:** Icons and offers shown to lapsed subscribers to re-convert via the store sheet. Win-backs target churned users at renewal moments.
**Usage:** "Send win-back offers to users churned in the last 90 days."
**Related:** Subscription, Churn, Re-Engagement, Offers

### External Purchase Link (Store Rules Exception)
**Meaning:** Region-specific allowances to link out to web purchases (EU DMA, US court rulings, South Korea). External links carry mandated disclosures and fees vary.
**Usage:** "The external purchase link needs the mandated warning sheet in the US."
**Related:** Steering, DMA, Web Purchase, Compliance

### Alternative Marketplace (EU DMA)
**Meaning:** EU Digital Markets Act marketplaces distributing iOS apps outside the App Store. Alternative stores change fees, review, and notarization flows.
**Usage:** "Alternative marketplaces in the EU require notarization plus their own review."
**Related:** DMA, Notarization, Core Technology Commission, Third-Party Stores

### Core Technology Commission (Apple CTF)
**Meaning:** Apple's per-install fee for alternative-distribution apps exceeding one million installs. The CTF reshapes alternative-store economics.
**Usage:** "Model the CTF into the EU pricing before choosing marketplaces."
**Related:** Alternative Marketplace, DMA, Fees, Install Threshold

### Regional Pricing (Price Matrix)
**Meaning:** Store-managed conversion of base prices into local currencies with taxes. Regional matrices include affordability adjustments per market.
**Usage:** "Let regional pricing handle the 40 storefronts automatically."
**Related:** Pricing Tiers, Currency, Taxes, Localization

### Price Point / Tier Change
**Meaning:** Moving an app between price tiers or subscription price points. Tier changes propagate on store schedules and affect live subscribers.
**Usage:** "A price point change re-prices renewals at the next cycle."
**Related:** Pricing, Subscriptions, Renewals, Store Schedule

### Free App / Freemium
**Meaning:** Free-to-install apps monetizing via ads, IAP, or subscriptions. Freemium conversion funnels are modeled on activation and paywall timing.
**Usage:** "Freemium funnel: free install, onboarding, then the paywall."
**Related:** Monetization, Paywall, IAP, Conversion Funnel

### Paywall
**Meaning:** The screen gating premium features behind purchase or trial. Paywalls are A/B tested for message, price, and timing.
**Usage:** "A/B test the paywall headline and the monthly anchor price."
**Related:** Freemium, Subscription, Conversion, Onboarding

### Restore Purchases
**Meaning:** The required mechanism re-granting owned non-consumable and subscription entitlements on new devices. Missing restore flows cause rejections and support tickets.
**Usage:** "Add Restore Purchases to settings: App Review checks for it."
**Related:** IAP, Entitlement, Transaction Restore, Review Requirement

### Receipt Validation (Server-Side)
**Meaning:** Verifying store receipts server-side before granting entitlements. Client-only validation is bypassable; servers must verify signatures and status.
**Usage:** "Validate receipts on the server; the client check is cosmetic."
**Related:** App Store Server API, Play Developer API, RTDN, Entitlement Grant

### Real-Time Developer Notifications (RTDN)
**Meaning:** Play's push notifications for subscription and transaction lifecycle events. RTDNs keep entitlements synced without polling.
**Usage:** "Handle RTDN renewal events to extend entitlements instantly."
**Related:** Developer API, Subscription Lifecycle, Webhook, Polling

### App Store Server Notifications (Apple)
**Meaning:** Apple's server-to-server notifications for subscription renewals, refunds, and expirations. Handling them keeps backend entitlements accurate.
**Usage:** "Process the DID_RENEW notification before the user complains."
**Related:** RTDN, Webhook, Subscription, Server API

### Refund Handling (Store-Mediated)
**Meaning:** Store-processed refunds where the developer is notified and access adjusted. Refund rates feed account health review.
**Usage:** "Revoke entitlement on the REFUND notification within the hour."
**Related:** IAP, Chargeback, Entitlement Revocation, Notifications

### Family Sharing (iOS)
**Meaning:** Apple's feature sharing purchased apps and subscriptions across family members. Family sharing affects entitlement checks for shared content.
**Usage:** "Family sharing grants the sister's account full premium access."
**Related:** Subscriptions, Shared Entitlement, Purchase Sharing, Accounts

### Promo Codes (Apple / Play)
**Meaning:** Codes redeeming apps or subscriptions free, used for press, partners, and testing. Promo codes are limited in count and duration.
**Usage:** "Send reviewers promo codes for the premium tier, not test builds."
**Related:** Distribution, Press, Free Access, Codes

### Offer Codes (Apple Subscriptions)
**Meaning:** Renewable promo codes for subscription discounts distributed outside the store. Offer codes support creators and win-backs with unique links.
**Usage:** "Creators distribute offer codes that redeem a discounted year."
**Related:** Promo Codes, Subscriptions, Discount, Campaign

### Gift Cards / Redeem Codes
**Meaning:** Prepaid store codes topping up store balances for purchases. Regional availability and fee structures vary.
**Usage:** "Gift cards are the only payment rail in some markets: support them."
**Related:** Payments, Regional, Balance, Store Credit

### Store Connect API / Play Developer API
**Meaning:** Programmatic interfaces for managing listings, builds, reports, and subscriptions. APIs power CI publishing and analytics pipelines.
**Usage:** "Automate rollout percentage changes through the Play Developer API."
**Related:** Fastlane, API Publishing, Automation, Reports API

### Sales and Trends (Reports)
**Meaning:** Store reports on downloads, revenue, territories, and devices. Trends data drives pricing and market decisions monthly.
**Usage:** "Sales and Trends shows Brazil overtook Germany this month."
**Related:** Analytics, Reports API, Revenue, Territories

### Financial Reports (Payouts Reconciliation)
**Meaning:** Monthly store financial statements reconciling gross sales, store cut, taxes, and net payouts. Finance reconciles against bank deposits.
**Usage:** "Reconcile the financial report against the payout before closing books."
**Related:** Payouts, Revenue Share, Taxes, Reconciliation

### Revenue Share (Store Cut)
**Meaning:** The percentage split between store and developer: typically 70/30, dropping to 85/15 for small businesses/subscriptions year two. Programs vary by enrollment.
**Usage:** "The small-business program cuts our store fee to 15%."
**Related:** Small Business Program, Commission, Subscription Renewal Rate, Fees

### Small Business Program (Apple)
**Meaning:** Apple's reduced 15% commission for developers earning under $1M annually. Enrollment and continued eligibility are monitored yearly.
**Usage:** "We qualify for the Small Business Program until revenue crosses a million."
**Related:** Revenue Share, Commission, Eligibility, Enrollment

### Preorder (Apple)
**Meaning:** Allowing users to pre-order a paid app before release, auto-delivering at launch. Preorders build day-one install spikes.
**Usage:** "Open the preorder page a month out to stack the launch-day spike."
**Related:** Coming Soon, Launch, Product Page, Release Date

### Coming Soon (Google Play)
**Meaning:** Play's pre-launch listing collecting pre-registrations for games and apps. Coming-soon pages mirror preorder mechanics on Play.
**Usage:** "The Coming Soon page collected 50k pre-registrations for launch."
**Related:** Pre-Register, Product Page, Launch Spike

### Featured / Editorial Featuring
**Meaning:** Store editorial placement (Today's featured apps, collections, and category picks) driving organic spikes. Featuring is curated, not purchasable on Apple.
**Usage:** "Editorial featuring doubled our installs for a weekend."
**Related:** ASO, Organic Growth, Curation, Spotlights

### Category (Store Category)
**Meaning:** The primary store taxonomy (Finance, Health, Games) determining browse placement and featured eligibility. Category choice affects ASO and policy scrutiny.
**Usage:** "Finance category subjects us to stricter review and disclosures."
**Related:** ASO, Policy Scrutiny, Browse, Primary Category

### Device Category / Form Factor
**Meaning:** Phone, tablet, TV, or wear targets determining required assets and listings. Multi-form-factor apps ship separate presentations per device class.
**Usage:** "Tablet screenshots are mandatory now that we claim iPad support."
**Related:** Screenshots, Device Classes, Responsive Design, Listing Assets

### Beta Testing (Store Programs)
**Meaning:** Structured pre-release testing through store tracks and TestFlight programs. Beta programs gather crash and feedback data before production.
**Usage:** "Beta testing on the closed track caught the payment crash."
**Related:** Closed Testing, TestFlight, Feedback, Pre-Production

### Phased Rollout Monitoring
**Meaning:** Watching crashes, ANR, and reviews during staged releases before advancing percentages. Monitoring dashboards gate each ramp step.
**Usage:** "Phased rollout monitoring held us at 20% during the incident."
**Related:** Staged Rollout, Crash-Free Rate, ANR Rate, Dashboards

### Crash-Free Rate / ANR Rate (Vitals)
**Meaning:** Play vitals metrics (daily crash/ANR rates per user) flagging quality regressions. Poor vitals suppress featuring and trigger warnings.
**Usage:** "The ANR rate breached the bad-behavior threshold; halt the rollout."
**Related:** Android Vitals, Bad Behavior, Thresholds, Quality

### Android Vitals
**Meaning:** Play Console's quality dashboard measuring crashes, ANRs, wake locks, and slow rendering. Vitals thresholds drive featuring and removal risk.
**Usage:** "Android Vitals shows excess wake locks from the sync service."
**Related:** Crash-Free Rate, ANR Rate, Bad Behavior, Quality

### Bad Behavior (Play)
**Meaning:** Play's umbrella of quality and policy offenses (high crash rates, spam, deceptive behavior) risking removal. Bad-behavior status accumulates strikes.
**Usage:** "Repeated bad behavior puts the whole catalog at risk."
**Related:** Policy Violation, Enforcement, Vitals, Strikes

### Spam Policy (Play)
**Meaning:** Play's ban on repetitive, low-value, or cloned apps flooding categories. Spam removals punish template-generated catalogs.
**Usage:** "The spam policy removed our 40 near-identical flashlight clones."
**Related:** Minimum Functionality, Clones, Catalog Quality, Removal

### Deceptive Behavior Policy
**Meaning:** Play's prohibition on misleading listings, fake functionality, and impersonation. Deceptive listings are removed even if the binary is clean.
**Usage:** "Deceptive behavior: the listing promised features the app lacks."
**Related:** Policy, Listing Accuracy, Impersonation, Removal

### News / Targeted Policy Areas (Regulated Categories)
**Meaning:** Categories with extra gates (health, finance, kids, news) requiring declarations, qualifications, or licenses. Regulated apps face documentation review.
**Usage:** "Health category needs the declaration and qualified reviewer access."
**Related:** Categories, Declarations, Documentation, Compliance

### Government / Election Apps Rules
**Meaning:** Extra scrutiny for election-related apps: provenance, misinformation, and official-source requirements. Election apps face manual review in policy windows.
**Usage:** "Election rules require disclosing the publishing entity prominently."
**Related:** Regulated Categories, Policy, Verification, Misinformation

### Blockchain / Crypto App Rules
**Meaning:** Store policies governing crypto wallets, exchanges, and NFT features, including regional bans and mining prohibitions. Crypto apps need licenses in many regions.
**Usage:** "Crypto rules ban on-device mining and require exchange licensing."
**Related:** Regulated Categories, NFT, Wallet, Regional Bans

### Gambling App Rules
**Meaning:** Store requirements restricting real-money gambling by jurisdiction and licensing. Gambling apps are geo-fenced and ID-verified.
**Usage:** "Gambling rules geo-fence the app to licensed states only."
**Related:** Regulated Categories, Geo-Fencing, Licensing, Age Gating

### Health App Rules
**Meaning:** Rules for medical claims, HealthKit data use, and clinical advice disclaimers. Health apps cannot diagnose without regulatory clearance.
**Usage:** "Health rules blocked the diagnosis claim without clearance."
**Related:** HealthKit, Medical Claims, Disclaimers, Regulated

### VPN App Rules
**Meaning:** Store rules requiring VPN apps to disclose data handling and prohibiting traffic selling deception. VPN apps undergo enhanced privacy review.
**Usage:** "VPN rules made us publish the no-logs audit before approval."
**Related:** VPN, Privacy Review, Data Handling, Network Extension

### Target API Level Requirement
**Meaning:** Play's annual requirement that new apps target a recent Android API level. Stale targets block submission for updates.
**Usage:** "The target API level requirement forces the annual SDK bump."
**Related:** Target SDK, API Level, Submission Gate, Annual Update

### Target SDK Version (targetSdk)
**Meaning:** The API level the app declares behavior compatibility with, gating permission and behavior changes. Raising targetSdk activates new platform rules.
**Usage:** "Bumping targetSdk enables the new notification permission behavior."
**Related:** Compile SDK, Min SDK, Behavior Changes, API Level

### Minimum SDK (minSdk)
**Meaning:** The oldest Android version the app supports. minSdk trades reach against modern APIs and security defaults.
**Usage:** "Raising minSdk to 26 drops 2% of devices but unlocks modern crypto."
**Related:** Target SDK, Device Reach, API Gating, Compat Libraries

### Compile SDK (compileSdk)
**Meaning:** The API level compiled against, providing the newest framework stubs. compileSdk can exceed targetSdk but usually matches it.
**Usage:** "compileSdk 35 while targetSdk stays 34 until behavior changes clear."
**Related:** Target SDK, Min SDK, Gradle, API Level

### 16 KB Page Size Requirement (Android 15+)
**Meaning:** Play's requirement that native libraries support 16 KB memory pages for newer devices. Misaligned .so files fail install on 16 KB devices.
**Usage:** "Rebuild the native libs for 16 KB pages or installs fail on new Pixels."
**Related:** Page Size, Native Libraries, Alignment, Device Compatibility

### Architecture (ABI) Submission Rules
**Meaning:** Play requirements to ship 64-bit native code and per-ABI splits. 32-bit-only apps are blocked from modern submission.
**Usage:** "Ship arm64 splits; 32-bit-only builds can't update anymore."
**Related:** AAB, Split APK, 64-bit, ABI

