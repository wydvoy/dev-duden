# Mobile data and networking

Requests, storage and sync in mobile apps.

### networking layer (API client)
**Meaning:** The part of an app that builds requests, adds authentication, handles errors and retries, and decodes responses into typed objects. Keeping it in one place means screens never deal with raw HTTP and behavior stays consistent.
**Usage:** "Put the auth header in the networking layer, not in every screen."
**Related:** interceptor, Retrofit, URLSession, repository pattern
**Plain:** The one part of an app responsible for talking to the servers on behalf of all the screens.
**Simple:** Like a company's mail room: departments hand over letters and get replies without knowing the postage rules.

### HTTP request (mobile)
**Meaning:** A message from an app to a server to read or change data, with a method, address, headers and sometimes a body. On phones it can be slow, cut off or sent twice, so handle errors, timeouts and safe retries.
**Usage:** "The HTTP request succeeds but returns 401, our token isn't being attached."
**Related:** status code, HTTPS, timeout (request timeout), retry with backoff
**Plain:** The way an app asks a server for something or sends it something. HTTP is the language of the web.
**Simple:** Opening your order history makes the app send a note saying "give me this person's orders".

### JSON parsing
**Meaning:** Turning the JSON text from a server into objects the app can use, typically with kotlinx.serialization, Moshi or Swift's Codable. Handle missing and unknown fields, and parse large payloads off the main thread.
**Usage:** "JSON parsing of that huge feed is on the main thread, that's the stutter on refresh."
**Related:** Codable, kotlinx.serialization, decoding error, nullable field
**Plain:** Reading the structured text a server sends and turning it into information the app can work with. JSON is a common text format for data.
**Simple:** Copying details from a handwritten order slip into the right boxes on a cash register screen.

### serialization (model mapping)
**Meaning:** Converting objects to text or bytes for sending or storing, and back again. Apps often keep separate network, database and screen models and map between them, so a server change does not ripple through every screen.
**Usage:** "Map the response model to our own type, don't bind the UI straight to the JSON shape."
**Related:** JSON parsing, Parcelable, Codable, repository pattern
**Plain:** Packing the app's information into a form that can be saved or sent, and unpacking it later.
**Simple:** Taking a shelf apart to fit a box, then reassembling it in the new room, perhaps with different labels.

### decoding error (JSON mismatch)
**Meaning:** A failure that happens when a server response does not fit the app's model, such as a missing required field, a changed type or a new enum value. Old app versions stay in use, so server changes must stay compatible.
**Usage:** "The backend added a new status and older builds throw a decoding error on the whole list."
**Related:** Codable, nullable field, API versioning, JSON parsing
**Plain:** The server sent information in a different shape than the app expected, so the app couldn't read it.
**Simple:** A form-reading machine that rejects the whole page because someone wrote a word where a number belongs.

### nullable field
**Meaning:** A value in a server response that may be null or absent. The app's model should declare it optional and decide what to show, because assuming it is always there leads to decoding failures or crashes.
**Usage:** "Make avatarUrl a nullable field, new accounts don't have one yet."
**Related:** null safety, Optional, decoding error, JSON parsing
**Plain:** A piece of information from the server that is sometimes simply not there.
**Simple:** The "middle name" box on a form: many people leave it empty, and the system must cope.

### pagination (paged loading)
**Meaning:** Loading a long list in portions as the user scrolls, instead of all at once. The app has to show loading and error rows, avoid requesting the same page twice and keep the position when data refreshes.
**Usage:** "The feed loads everything at once, add pagination before it chokes older phones."
**Related:** cursor pagination, infinite scroll, Paging library, lazy list
**Plain:** The app fetches a long list a bit at a time as you scroll down.
**Simple:** A waiter bringing courses as you finish, instead of piling the whole dinner on the table.

### cursor pagination
**Meaning:** Fetching the next page by sending back a marker the server gave with the last one, rather than a page number. It avoids duplicates and gaps when new items arrive, which is common in mobile feeds.
**Usage:** "New posts shift the page numbers and we show duplicates, switch to cursor pagination."
**Related:** pagination, next page token, offset pagination, infinite scroll
**Plain:** The app remembers exactly where it stopped in a list and asks for what comes after that point.
**Simple:** A bookmark instead of a page number: even if pages are added in front, you resume at the same sentence.

### polling
**Meaning:** Asking the server at intervals whether something changed. It is simple but wakes the radio, drains battery and uses data, and the system throttles it in the background, so push messages or a live connection often serve better.
**Usage:** "Polling every few seconds for order status is eating battery, send a push instead."
**Related:** push vs pull, push notification, WebSocket (mobile), battery drain
**Plain:** The app keeps asking the server "anything new?" again and again.
**Simple:** Walking to the mailbox every ten minutes, when a doorbell for deliveries would save your legs.

### WebSocket (mobile)
**Meaning:** A long-lived two-way connection between app and server, used for chat, presence and live data. Phones drop it when the app is suspended or the network changes, so the app reconnects, catches up on missed messages and uses push while away.
**Usage:** "The WebSocket dies in the background, fetch the missed messages when we reconnect."
**Related:** push notification, heartbeat, server-sent events (SSE), reconnection backoff
**Plain:** A connection that stays open so the app and server can send each other messages at any moment.
**Simple:** An open phone call instead of sending letters, which you have to redial after going through a tunnel.

### server-sent events (SSE)
**Meaning:** A standard way for a server to push a stream of text events to a client over one open HTTP response. Apps use it for one-way live updates such as progress or streamed replies, and must reconnect after network loss or suspension.
**Usage:** "We only need server to app, so use server-sent events instead of a WebSocket."
**Related:** WebSocket (mobile), HTTP streaming, last event ID, polling
**Plain:** The server keeps the line open and sends the app news as it happens. The app only listens.
**Simple:** A radio broadcast: updates keep coming in, but you can't talk back through it.

### push vs pull
**Meaning:** The two ways new data reaches an app. With push the server sends a message through the platform's push service when something happens, and with pull the app asks on its own. Push delivery is not guaranteed, so apps often combine both.
**Usage:** "Use push to say there's news and pull to fetch it, don't trust the payload to be complete."
**Related:** push notification, polling, background fetch, Firebase Cloud Messaging (FCM)
**Plain:** Either the server taps the app on the shoulder, or the app goes and asks.
**Simple:** A friend texting you that the tickets are out, versus you checking the website every hour.

### timeout (request timeout)
**Meaning:** The limit after which an app stops waiting for a connection or response and reports failure. On mobile networks it must allow for slow links, and a timed out request may still have reached the server.
**Usage:** "The request timeout hits on slow connections, and the order went through anyway."
**Related:** retry with backoff, idempotency key (mobile retry), latency, request cancellation
**Plain:** How long the app waits for an answer before giving up.
**Simple:** Hanging up after the phone rings too long, without knowing whether they were just about to answer.

### retry with backoff
**Meaning:** Repeating a failed request after pauses that grow each time, often with some randomness, and stopping after a limit. It suits temporary network and server errors, not rejected input, and keeps many phones from hammering a recovering server.
**Usage:** "Retry with backoff on 503, but don't retry a 400, it'll never succeed."
**Related:** exponential backoff, jitter, idempotency key (mobile retry), timeout (request timeout)
**Plain:** The app tries again after a failure, waiting a little longer each time.
**Simple:** Knocking, waiting a minute, knocking again, then waiting five: better than pounding the door nonstop.

### idempotency key (mobile retry)
**Meaning:** A unique value the app creates for an action and sends with every attempt. The server remembers it and performs the action only once, so a retry after a lost response cannot charge or order twice.
**Usage:** "Generate the idempotency key when they tap pay and reuse it on every retry."
**Related:** retry with backoff, timeout (request timeout), UUID, payment processing
**Plain:** A tag on a request so the server recognizes a repeat and doesn't do the same thing again.
**Simple:** A numbered deposit slip: hand it in twice and the teller sees the number and books the money once.

### request cancellation
**Meaning:** Stopping a network call that is no longer needed, for instance when the user leaves the screen or types a new search. It saves data and stops late results from overwriting newer ones, though the server may already have acted.
**Usage:** "Add request cancellation to the search, so each keystroke drops the previous call."
**Related:** structured concurrency, CancellationException, debouncing, race condition
**Plain:** Telling the app to stop waiting for something nobody wants anymore.
**Simple:** Calling off a taxi once your friend offers a ride, before it drives across town for nothing.

### interceptor
**Meaning:** A hook in an HTTP client that sees every request and response, used to add headers and tokens, log traffic, retry or refresh credentials. OkHttp has them built in, and the order in which they run matters.
**Usage:** "Add the token in an interceptor instead of passing it to every call."
**Related:** OkHttp, networking layer, token refresh race, logging
**Plain:** A checkpoint that every message to or from the server passes, where things can be added or noted.
**Simple:** A mail clerk who stamps the company address on every outgoing envelope so writers never have to.

### access token and refresh token
**Meaning:** An access token is a short-lived credential sent with API requests. A longer-lived refresh token is used to obtain a new one without asking for the password, so the app stores it in protected storage and clears it on sign-out.
**Usage:** "The access token expired, use the refresh token and only log them out if that fails."
**Related:** OAuth login (mobile), secure token storage, token refresh race, JWT in mobile apps
**Plain:** A short-term pass for daily use and a longer-term one for getting fresh passes, so you don't keep typing your password.
**Simple:** A day ticket you show at each ride and a season voucher you swap for a new day ticket.

### token refresh race
**Meaning:** Several requests failing at once with an expired access token and each starting its own refresh. If refresh tokens rotate, the later attempts use an invalidated one and sign the user out, so allow one refresh and let others wait for it.
**Usage:** "Random logouts after idle time? Sounds like a token refresh race."
**Related:** refresh token, mutex, interceptor, refresh token rotation
**Plain:** Many parts of the app try to renew the login at the same moment and trip each other up.
**Simple:** Five family members each rushing to trade in the same single-use voucher: only the first one succeeds.

### OAuth login (mobile)
**Meaning:** Signing in through a provider by opening its page in the system browser or an authentication session, then returning to the app through a verified redirect with a code. The app exchanges it for tokens using PKCE and never sees the password.
**Usage:** "OAuth login comes back to the browser and not the app, check the redirect URI."
**Related:** PKCE, deep link, Custom Tabs, ASWebAuthenticationSession
**Plain:** Logging in on the provider's own page, which then sends you back to the app with proof that you did.
**Simple:** A venue sends you to the box office to show your ID, and you return with a wristband.

### PKCE (Proof Key for Code Exchange)
**Meaning:** An OAuth addition where the app creates a random secret per login, sends its hash at the start and the secret itself when exchanging the code. A stolen authorization code is useless without it, which matters because apps cannot keep a fixed client secret.
**Usage:** "Make sure the SDK uses PKCE, a client secret in the app protects nothing."
**Related:** OAuth login (mobile), authorization code, code verifier, deep link
**Plain:** A one-time secret that proves the app finishing a login is the same one that started it.
**Simple:** Tearing a ticket in half at drop-off: only the person holding the matching half gets the coat back.

### JWT in mobile apps
**Meaning:** A signed token in JSON format that an app receives at login and sends with requests. Its contents are readable by anyone holding it, so keep it in protected storage, do not put secrets in it and let the server verify it.
**Usage:** "Don't trust the role in the JWT on the client alone, the server has to check the signature and claims."
**Related:** access token, claims, secure token storage, token expiry
**Plain:** A sealed digital pass showing who you are. Anyone can read it, but changing it breaks the seal. JWT means JSON Web Token.
**Simple:** A name badge with a hologram: everyone can read the name, nobody can convincingly alter it.

### single sign-on (SSO)
**Meaning:** One login that works across several apps, often through a company identity provider. On phones it relies on the shared system browser session, a broker app or platform extensions, since apps cannot read each other's storage.
**Usage:** "SSO between our two apps breaks because one of them uses an embedded WebView."
**Related:** OAuth login (mobile), identity provider, OpenID Connect, enterprise app
**Plain:** Log in once and several apps know who you are.
**Simple:** One staff badge that opens the office, the canteen and the parking garage.

### magic link
**Meaning:** A single-use, short-lived link sent by email that signs the user in when tapped. In apps it should be a verified app link or universal link so it opens the app, and people reading mail on another device need a fallback.
**Usage:** "The magic link opens in the mail app's browser instead of our app, fix the universal link."
**Related:** universal link, Android App Links, passwordless authentication, deep link
**Plain:** A special link in an email that logs you in without a password.
**Simple:** A one-time entry pass mailed to you: show it once at the door and it's used up.

### OTP autofill (SMS code)
**Meaning:** The system offering a one-time code from a text message so users do not retype it. iOS suggests it above the keyboard for fields marked as one-time code, and Android has APIs such as SMS Retriever that avoid broad SMS permission.
**Usage:** "Set the field's content type to one-time code so OTP autofill shows up."
**Related:** one-time password, SMS Retriever API, textContentType, autofill
**Plain:** When a login code arrives by text message, the phone offers to fill it in for you. OTP means one-time password.
**Simple:** A helper reads the number off the slip that just arrived and offers to write it in the box.

### passkey sign-in (passkeys in apps)
**Meaning:** Signing in with a public key credential in place of a password. The user confirms with biometrics or screen lock, the private key signs the server's challenge, and the app must be associated with the website domain.
**Usage:** "Passkey sign-in fails on the test build, the domain association file doesn't list this app."
**Related:** Credential Manager, ASAuthorization, WebAuthn, associated domains
**Plain:** Logging in by unlocking your phone, with no password to remember or have stolen.
**Simple:** Like a key that only turns in the real front door, so a fake door built by a trickster gets nothing.

### social login
**Meaning:** Letting users sign in with an existing account such as Google or Apple. It shortens sign-up, but needs server-side token checks, account linking and, under App Store rules, may require offering a privacy-focused alternative.
**Usage:** "Adding social login for one provider means checking what App Review expects alongside it."
**Related:** Sign in with Apple, OAuth login (mobile), account linking, Credential Manager
**Plain:** Signing into an app with an account you already have, instead of making a new password.
**Simple:** Showing your library card to join the sports hall next door, instead of filling in a new form.

### secure token storage
**Meaning:** Keeping login tokens in the Keychain on iOS, or encrypted with a key held in the Android Keystore, instead of plain preferences or files. It lowers the risk of theft from backups or compromised devices, and tokens should still expire and be revocable.
**Usage:** "The refresh token is in plain SharedPreferences, move it to secure token storage."
**Related:** Keychain, Android Keystore, refresh token, data protection
**Plain:** Putting your login proof in the phone's locked drawer rather than leaving it lying around.
**Simple:** Keeping your spare house key in a lockbox instead of under the doormat.

### reachability (connectivity check)
**Meaning:** Detecting whether the device has a usable network path. A positive result does not promise that your server will answer, so use it for hints and for retrying when the connection returns, and still handle request failures.
**Usage:** "Don't block the button on a reachability check, just send the request and handle the error."
**Related:** NWPathMonitor, ConnectivityManager, offline mode, captive portal
**Plain:** The app checking whether the phone seems to be connected at all.
**Simple:** Seeing that the road is open doesn't mean the shop at the end of it is.

### ConnectivityManager
**Meaning:** The Android system service that reports active networks and their capabilities, such as whether they are validated, metered or Wi-Fi. Apps register a NetworkCallback to follow changes instead of asking repeatedly.
**Usage:** "Register a callback with ConnectivityManager and resume the uploads when a network appears."
**Related:** NetworkCallback, NetworkCapabilities, metered connection, WorkManager
**Plain:** The part of Android that can tell an app what kind of internet connection the phone has right now.
**Simple:** A station announcer who calls out when a train line opens or closes, so you needn't keep checking the platform.

### NWPathMonitor
**Meaning:** A class in Apple's Network framework that reports changes to the device's network path, including whether it is satisfied, expensive such as cellular or a hotspot, or constrained by Low Data Mode.
**Usage:** "Use NWPathMonitor and hold the video prefetch when the path is expensive."
**Related:** Network framework, reachability (connectivity check), Low Data Mode, URLSession
**Plain:** An Apple tool that tells an app when the connection changes and whether using data might cost money.
**Simple:** A car's dashboard that tells you when you've left the free road and entered a toll section.

### metered connection
**Meaning:** A network where data is limited or paid for, such as most cellular plans and some hotspots. Apps should postpone large downloads, uploads and prefetching there, or ask first, and honor the system's data saver settings.
**Usage:** "Only sync the offline maps on unmetered Wi-Fi unless the user says otherwise."
**Related:** Data Saver, Low Data Mode, WorkManager constraints, download manager
**Plain:** An internet connection where using lots of data costs money or eats your allowance.
**Simple:** Like a taxi meter running: you don't take the scenic route unless the passenger asks.

### captive portal
**Meaning:** A Wi-Fi network that requires signing in or accepting terms on a web page before real internet access works. The phone looks connected, but app requests fail or receive the portal's page instead of data.
**Usage:** "Parsing failed because a captive portal returned HTML where we expected JSON."
**Related:** reachability (connectivity check), decoding error, TLS error, offline mode
**Plain:** The login page at hotel or airport Wi-Fi. Until you complete it, apps can't really reach the internet.
**Simple:** You're inside the building, but a receptionist won't let you past the lobby until you sign the guest book.

### flaky network (lossy connection)
**Meaning:** A weak or unstable link where packets get lost, responses stall and connections drop midway. It is normal on the move, so apps need timeouts, retries, resumable transfers and screens that keep what the user typed.
**Usage:** "On a flaky network the upload restarts from zero every time, make it resumable."
**Related:** retry with backoff, network throttling, resumable upload, offline mode
**Plain:** Internet that keeps cutting in and out, as in a train or a basement.
**Simple:** A phone call with bad reception: you repeat yourself and pick up where you left off.

### network throttling (Network Link Conditioner)
**Meaning:** Deliberately slowing or degrading a connection during testing, with bandwidth limits, added delay and packet loss. Apple offers Network Link Conditioner and the Android Emulator has network speed settings. It reveals missing loading states and bad timeouts.
**Usage:** "Turn on network throttling and try checkout, I bet the button can be tapped twice."
**Related:** flaky network (lossy connection), latency (mobile latency), Network Link Conditioner, timeout (request timeout)
**Plain:** Making the internet slow on purpose to see how the app copes.
**Simple:** Practicing a fire drill with one stairway blocked, to find problems before a real bad day.

### Wi-Fi to cellular handover
**Meaning:** The moment the phone switches between Wi-Fi and mobile data, changing its IP address. Open connections and transfers can stall or break, so apps retry safely, resume uploads and reconnect live sockets.
**Usage:** "The call drops when people walk out of the office, handle the Wi-Fi to cellular handover."
**Related:** reconnection backoff, NetworkCallback, resumable upload, HTTP/3
**Plain:** Your phone switching from home internet to mobile data, which can interrupt whatever was loading.
**Simple:** Changing trains mid-journey: if the connection is missed, you need to know how to continue.

### local database
**Meaning:** A structured store inside the app's private storage, usually SQLite through Room or Core Data and SwiftData. It supports queries, offline use and fast screens, and needs migrations when the schema changes between app versions.
**Usage:** "Save the catalog in a local database so the list opens without waiting for the network."
**Related:** SQLite, Room, SwiftData, data migration
**Plain:** An organized store of information kept on the phone itself.
**Simple:** A card index in your own drawer: you can look things up without calling the main office.

### key-value storage
**Meaning:** Simple persistent storage of small values under names, such as UserDefaults on Apple platforms and DataStore or SharedPreferences on Android. It suits settings and flags, not large lists, relations or secrets.
**Usage:** "The chosen theme goes in key-value storage, the messages don't."
**Related:** UserDefaults, Jetpack DataStore, SharedPreferences, secure token storage
**Plain:** A small notebook where the app jots down simple settings, each under its own label.
**Simple:** Labeled sticky notes: "language: German", "sound: off". Fine for a few facts, useless as an archive.

### file storage in apps
**Meaning:** Saving documents and media as files in the app's sandbox folders or in shared locations the user picks. Which folder you use decides whether a file is backed up, may be deleted by the system or disappears on uninstall.
**Usage:** "Don't put downloads the user asked for in the cache directory, the system may wipe them."
**Related:** app sandbox, scoped storage, cache directory, Documents directory
**Plain:** Keeping pictures and documents in folders on the phone, some private to the app and some shared.
**Simple:** Your desk drawers versus the office shelf: where you put a paper decides who sees it and when it gets cleared.

### ORM and DAO (data access object)
**Meaning:** A DAO groups the database queries behind named methods, and an ORM maps rows to objects. On Android, Room uses DAO interfaces and checks SQL at compile time, while Core Data and SwiftData manage object graphs.
**Usage:** "Add the query to the DAO instead of writing SQL in the view model."
**Related:** Room, local database, entity, repository pattern
**Plain:** Helper code that translates between the database's tables and the items the app works with.
**Simple:** An archivist: you ask for "Anna's orders" by name and never search the shelves yourself.

### entity (database entity)
**Meaning:** In mobile persistence, a class or model definition describing one kind of stored record, such as an @Entity class in Room mapped to a table, or an entity in a Core Data model. Changing it usually requires a migration.
**Usage:** "You added a column to the entity without a migration, existing users will crash on launch."
**Related:** Room, Core Data, ORM and DAO, data migration
**Plain:** The template for one kind of saved thing, such as a contact with a name and number.
**Simple:** A blank index card design: every saved contact fills in the same boxes.

### query on the main thread
**Meaning:** A database read or write run on the UI thread, which freezes the screen when data grows or storage is slow. Room refuses it by default, and with other stores you should move work to a background context or dispatcher.
**Usage:** "It's fine with ten rows, but that query on the main thread will hang with ten thousand."
**Related:** blocking the main thread, suspend function, background context, StrictMode
**Plain:** The part of the app that draws the screen is busy looking things up, so the screen stutters.
**Simple:** The only barista leaves the counter to search the stockroom while customers wait.

### database transaction
**Meaning:** A group of writes that either all succeed or all have no effect. Apps use it so that a sync interrupted by a crash or process kill does not leave half-saved data, and it makes many inserts faster.
**Usage:** "Wrap the delete and insert in one database transaction, or a kill leaves the list empty."
**Related:** atomicity, rollback, Room, local database
**Plain:** Several changes treated as one: either all of them happen or none do.
**Simple:** Moving money between two jars: you never want it to leave one and fail to land in the other.

### full-text search (on-device search)
**Meaning:** Searching words inside stored content with a prepared index, such as SQLite's FTS extensions, so results appear quickly and offline. The index must stay in step with the data and handle accents, word forms and several languages.
**Usage:** "LIKE queries crawl over the notes, set up full-text search."
**Related:** SQLite FTS, search index, local database, Core Spotlight
**Plain:** Finding any word in your saved notes or messages quickly, without internet.
**Simple:** The index at the back of a cookbook: look up "ginger" and jump to the right pages instead of reading them all.

### cache invalidation (mobile)
**Meaning:** Deciding when data stored on the phone is out of date and must be refetched or removed, using age limits, server version tags, push messages or user actions. Sign-out must clear the previous user's cached data too.
**Usage:** "After logout the next user still sees the old avatar, our cache invalidation misses images."
**Related:** ETag, time to live (TTL), app cache, pull to refresh
**Plain:** Knowing when a saved copy is too old to trust.
**Simple:** Yesterday's bus timetable on your fridge is handy until the routes change, and someone has to replace it.

### stale-while-revalidate (cached first)
**Meaning:** Showing saved data immediately, even if possibly old, while fetching a fresh copy in the background and updating the screen when it arrives. Apps feel fast this way, but should not use it where old values could mislead, such as balances.
**Usage:** "Use cached first for the feed, but never for the account balance without a timestamp."
**Related:** cache invalidation, offline-first, single source of truth, app cache
**Plain:** The app shows what it saved last time right away, then quietly swaps in newer information.
**Simple:** Glancing at the menu you remember while the waiter fetches today's printed one.

### single source of truth
**Meaning:** One authoritative place for each piece of data, often the local database in offline-capable apps. Network results are written there and screens observe it, so two screens cannot disagree about the same item.
**Usage:** "Don't update the UI from the response, write to the database, it's our single source of truth."
**Related:** repository pattern, unidirectional data flow, observer pattern, offline-first
**Plain:** One official copy that every part of the app reads, so they all show the same thing.
**Simple:** One shared family calendar instead of four private ones that drift apart.

### repository pattern
**Meaning:** A class or interface that offers the app data in domain terms and hides whether it comes from the network, database or cache. It decides freshness and sync, and can be replaced with a fake in tests.
**Usage:** "The view model asks the repository for orders and doesn't care where they come from."
**Related:** single source of truth, clean architecture, networking layer, dependency injection
**Plain:** A go-between that hands the app its data, wherever that data is actually kept.
**Simple:** Asking a shop assistant for an item: they check the shelf or the warehouse, and you just receive it.

### conflict resolution
**Meaning:** Rules for what happens when the same data was changed in two places, typically offline on a phone and on the server. Options include newest wins, merging field by field, server priority or asking the user.
**Usage:** "Two people edit the same task offline, what's our conflict resolution?"
**Related:** last write wins, offline-first, version number, CRDT
**Plain:** Deciding what to keep when two devices changed the same thing differently.
**Simple:** Two people repaint the same sign while apart: someone must decide which wording stays, or combine them.

### last write wins
**Meaning:** A conflict rule where the most recent change replaces earlier ones. It is easy to build but silently discards edits, and phone clocks can be wrong, so server time or version numbers are safer for deciding what is latest.
**Usage:** "Last write wins is fine for the theme setting, not for shared notes."
**Related:** conflict resolution, timestamp, optimistic locking, delta sync
**Plain:** Whoever saved last gets their version kept, and the other change is lost.
**Simple:** Two people chalk a message on the same board: only the later one can be read.

### delta sync
**Meaning:** Transferring only records that changed or were deleted since the last successful sync, usually tracked with a server token or version. It saves data and battery, and needs deletion markers and a full resync when the token expires.
**Usage:** "Deleted items keep coming back, our delta sync never sends tombstones."
**Related:** sync token, tombstone, offline-first, conflict resolution
**Plain:** The app only downloads what's different since last time, not everything again.
**Simple:** Asking a friend "what's new since Tuesday?" instead of having them retell their whole life.

### optimistic update (rollback on failure)
**Meaning:** Changing the screen and local data right away, as if the server had already agreed, then confirming in the background. If the request fails, the app restores the old value or marks the item as unsent and tells the user.
**Usage:** "Make the like button an optimistic update and roll it back if the call fails."
**Related:** rollback, offline mode, queue (work queue), latency (mobile latency)
**Plain:** The app acts as if your change worked at once, and undoes it if it turns out it didn't.
**Simple:** A waiter writes "done" next to your order change before checking with the cook, and corrects it if the cook says no.

### file upload (multipart upload)
**Meaning:** Sending a photo or document to a server, often as a multipart request with form fields, showing progress. Large files benefit from resumable chunks and from system background transfer features, so leaving the app does not restart them.
**Usage:** "The video file upload dies when they lock the phone, use a background session."
**Related:** presigned URL, resumable upload, URLSession background transfer, WorkManager
**Plain:** Sending a file from your phone to a server, ideally without starting over if interrupted.
**Simple:** Moving house in several labeled boxes: if the van breaks down, only the missing boxes need another trip.

### image upload compression
**Meaning:** Resizing and re-encoding photos on the phone before sending them, since camera originals are much larger than most screens need. Apply the correct orientation and consider stripping location metadata.
**Usage:** "We're uploading full camera photos as avatars, add image upload compression."
**Related:** image downsampling, JPEG, HEIF, EXIF metadata
**Plain:** Making a photo smaller before sending it, to save time and mobile data.
**Simple:** Mailing a postcard-sized print instead of a poster when the receiver only has a small frame.

### presigned URL (direct upload)
**Meaning:** A temporary signed address your backend issues so the app can upload or download one object directly with cloud storage. The app never holds storage credentials, and the link expires and can be limited to a method.
**Usage:** "Request a presigned URL and send the photo straight to storage, not through our API."
**Related:** object storage, file upload, backend, API key in an app
**Plain:** A short-lived special link that lets the app put a file into online storage without getting the keys to it.
**Simple:** A one-time delivery code for a parcel locker: it opens only that one box, and it soon stops working.

### download manager
**Meaning:** A system facility for long downloads that continue outside the app's screen, such as Android's DownloadManager or background sessions in URLSession on iOS. The app is told when the file is ready and handles retries only where the system does not.
**Usage:** "Hand the large map file to the download manager so it survives the app being closed."
**Related:** DownloadManager, URLSession background transfer, WorkManager, metered connection
**Plain:** The phone takes over a big download and finishes it even while you do other things.
**Simple:** Asking the post office to hold and deliver a large parcel instead of standing there waiting for it.

### image downsampling
**Meaning:** Decoding a large picture at roughly the size it will be shown instead of at full resolution. Memory use depends on pixel dimensions, not file size, so this prevents out of memory crashes in photo lists. Image libraries do it automatically.
**Usage:** "The gallery gets killed for memory, we need image downsampling for the thumbnails."
**Related:** OutOfMemoryError, Coil, Glide, image caching
**Plain:** Loading a smaller version of a big photo when only a small one is shown, so the phone doesn't run out of memory.
**Simple:** For a stamp-sized preview you don't unroll the whole billboard poster on your desk.

### CDN for app assets
**Meaning:** A content delivery network that serves images, media and downloadable content from servers close to users. Apps fetch faster and the backend carries less load, provided files have versioned addresses and sensible cache headers.
**Usage:** "Serve the product photos from a CDN and put a hash in the file name so updates show."
**Related:** cache headers, image caching, content hash, backend
**Plain:** Copies of an app's pictures and files kept on computers around the world, so they arrive quickly. CDN means content delivery network.
**Simple:** A chain with a depot in every town: your package comes from nearby, not from the factory abroad.

### BFF (backend for frontend)
**Meaning:** A server layer built for one client, such as the mobile app, that combines several services into responses shaped for its screens. It cuts round trips and payload size, at the cost of another service to run and version.
**Usage:** "The home screen needs six calls, let the BFF return it in one."
**Related:** API gateway, GraphQL, latency (mobile latency), backend
**Plain:** A helper server that gathers everything the app needs and hands it over in one neat package.
**Simple:** A personal shopper who visits six stores and brings you one bag.

### serverless backend (Cloud Functions)
**Meaning:** Server code run on demand by a cloud provider, triggered by app requests or events, with no servers to manage. Apps use it for payments, notifications and anything needing secrets, keeping in mind cold start delays and access checks.
**Usage:** "Verify the purchase in a Cloud Function, the app can't be trusted to do it."
**Related:** Cloud Functions, Backend as a Service (BaaS), cold start, webhook
**Plain:** Small pieces of server code that a cloud company runs only when needed, so you don't look after a server yourself.
**Simple:** Calling a taxi when you need one instead of owning a car that sits in the garage.

### Firebase Authentication
**Meaning:** Google's hosted sign-in service for apps, supporting email and password, phone numbers, federated providers and anonymous users. The app receives ID tokens that your backend or Firebase security rules check.
**Usage:** "Use Firebase Authentication for sign-in and verify the ID token on our server."
**Related:** ID token, Firebase security rules, anonymous authentication, social login
**Plain:** A ready-made Google service that handles signing users into an app, so developers don't build it themselves.
**Simple:** Hiring a professional doorman to check everyone's ID instead of training your own.

### Cloud Firestore
**Meaning:** Google's hosted document database in Firebase, organizing data as documents in collections. Mobile SDKs offer live listeners and a local cache for offline use, and security rules, not app code, control who may read or write.
**Usage:** "Listen to the Cloud Firestore document and the screen updates when the driver moves."
**Related:** Firebase security rules, snapshot listener, Firebase Realtime Database, offline mode
**Plain:** An online store of information from Google that can update apps the moment something changes, and keeps a copy for offline use.
**Simple:** A shared online notebook: edit a page and everyone looking at it sees the change.

### Firebase Realtime Database
**Meaning:** Firebase's original hosted database, storing data as one large JSON tree and syncing changes to connected clients. It suits simple, frequently updated state such as presence, while Cloud Firestore offers richer queries and structure.
**Usage:** "Keep the online indicator in Realtime Database, it handles disconnects nicely."
**Related:** Cloud Firestore, onDisconnect, Firebase security rules, JSON
**Plain:** An older Google service that keeps app data online and passes changes to every connected phone right away.
**Simple:** One big shared whiteboard: someone writes a new score and every watcher sees it at once.

### Supabase (mobile backend)
**Meaning:** A hosted backend built on Postgres that a mobile app uses for sign-in, data, file storage and live updates through client libraries. Because the app talks to the database almost directly, row level security rules on the server decide what each user may read or change.
**Usage:** "Turn on row level security before shipping, the Supabase key inside the app can be pulled out by anyone."
**Related:** Firebase, AWS Amplify, row level security, MBaaS
**Plain:** Supabase is a ready-made server side for apps. It handles logins, stores data and files, and can update the screen when something changes.
**Simple:** Like renting a furnished office instead of building one: desks, locks and filing cabinets are there, but you still decide who gets which key.

### AWS Amplify
**Meaning:** Amazon's set of libraries and tools that connects mobile and web apps to AWS services for sign-in, data, storage and server functions. App developers describe the backend in code, and Amplify creates the cloud resources and the client configuration.
**Usage:** "We use Amplify for login and photo uploads, so nobody had to wire up the AWS services by hand."
**Related:** Firebase, Supabase (mobile backend), Amazon Cognito, MBaaS
**Plain:** A toolkit from Amazon that lets an app use Amazon's online services, such as logins and file storage, without building them from scratch.
**Simple:** A travel adapter for your app: one plug on your side, and several of Amazon's sockets work behind it.

### OneSignal
**Meaning:** A hosted service for sending push notifications and other messages to iOS and Android users through one SDK and dashboard. It still delivers through Apple's and Google's push services but adds audience segments, scheduling and delivery statistics.
**Usage:** "Marketing wants to schedule campaigns themselves, so we added OneSignal on top of APNs and FCM."
**Related:** Firebase Cloud Messaging (FCM), Push Notification (APNs), push token (device token, registration token), notification fatigue
**Plain:** A service that helps an app team send alerts to users' phones, choose who gets them and see how many were opened.
**Simple:** A mailing agency: you write the message and pick the audience, and it hands the letters to the two postal companies that actually deliver.

### push token (device token, registration token)
**Meaning:** An identifier issued by Apple's or Google's push service that addresses one app installation on one device. The app sends it to your server, which must replace it when it changes and delete it when the push service reports it as no longer valid.
**Usage:** "Upload the push token on every app start, and drop the old ones when FCM says they're unregistered."
**Related:** Firebase Cloud Messaging (FCM), Push Notification (APNs), OneSignal, notification payload
**Plain:** A long code that works like an address for one installed app. Your server needs it to send a notification to that particular phone.
**Simple:** A pager number handed out when you check in. If you check out and come back, you may get a new one.

### notification payload
**Meaning:** The data inside a push message, usually JSON, holding the title, text, sound, badge and your own fields such as a target screen. APNs and FCM limit its size to about 4 KB for normal messages, so apps send IDs and fetch large content afterwards.
**Usage:** "Don't put the whole order into the payload, just send the order ID and load it when the user opens it."
**Related:** data message vs notification message, push token (device token, registration token), rich notification, Notification Service Extension (NSE)
**Plain:** The contents of a push message: what the alert says plus a little hidden information for the app. Only a small amount fits.
**Simple:** A postcard has room for a short note and a reference number, not the whole parcel's contents.

### data message vs notification message
**Meaning:** In Firebase Cloud Messaging, a notification message is displayed by the system or SDK when the app is in the background, while a data message only carries key-value pairs that your code handles. Data messages give more control but can be delayed or restricted by background limits.
**Usage:** "Switch to a data message if we need to decrypt the text before anything is shown."
**Related:** Firebase Cloud Messaging (FCM), notification payload, Silent Push (Background Remote Notification), background execution limits (Android background restrictions)
**Plain:** One kind of push message appears on screen by itself. The other is delivered quietly to the app, which decides what to do with it.
**Simple:** A flyer pinned on your door for you to read, versus a note handed to your assistant who decides whether to bother you.

### notification tap handling
**Meaning:** The code that runs when a user touches a notification and takes them to the matching screen with the right data. It has to work whether the app is in the foreground, in the background or not running at all, and usually builds a sensible back stack.
**Usage:** "Tapping the message notification opens the home screen after a cold start, the tap handling ignores the chat ID."
**Related:** Deep Link / Universal Link, PendingIntent, notification payload, back stack (task back stack)
**Plain:** What the app does when you touch an alert. A good app opens exactly the thing the alert was about.
**Simple:** Ringing the doorbell labeled "apartment 3" should get you to apartment 3, not leave you standing in the lobby.

### notification actions
**Meaning:** Buttons or a text reply field attached to a notification, such as Reply, Archive or Mark as done. The app registers them and handles the chosen action, often in the background without opening its interface.
**Usage:** "Add an inline reply action so people can answer without opening the chat."
**Related:** PendingIntent, rich notification, notification tap handling, Notification Channel
**Plain:** Extra buttons right on an alert that let you do something quickly without opening the app.
**Simple:** A delivery slip with checkboxes for "leave with neighbor" or "try tomorrow", so you answer without visiting the depot.

### rich notification
**Meaning:** A notification that shows more than plain text, such as a large image, video preview, progress or custom layout. On iOS, a notification service extension can download media before display, and a content extension can provide its own expanded view.
**Usage:** "The rich notification shows the product photo, but only if the extension finishes the download in time."
**Related:** Notification Service Extension (NSE), notification actions, notification payload, Live Activities (Dynamic Island)
**Plain:** An alert that includes a picture or other extras instead of only a line of text.
**Simple:** The difference between a text saying "your pizza is coming" and one that shows the pizza with a progress line underneath.

### provisional notification authorization
**Meaning:** An iOS option that lets an app deliver notifications quietly, straight to Notification Center, without first showing the permission prompt. The user can then choose from the notification itself to keep them, make them prominent or turn them off.
**Usage:** "Request provisional authorization at first launch and ask for banners later, once they've seen what we send."
**Related:** permission priming (pre-permission prompt, soft ask), Runtime Permission, notification fatigue, Push Notification (APNs)
**Plain:** A trial mode on iPhone: the app's alerts arrive silently in the list, and you decide afterwards whether you want them.
**Simple:** A new neighbor slips a newsletter under your door instead of knocking, and you say later whether you'd like more.

### notification fatigue
**Meaning:** The point where users get so many or so irrelevant notifications that they ignore them, mute the app or uninstall it. Teams limit frequency, separate message types into channels and let users choose what they receive.
**Usage:** "Opt-outs jumped after the daily promo push, that's notification fatigue."
**Related:** Notification Channel, uninstall rate, provisional notification authorization, retention (day 1, day 7, day 30)
**Plain:** People get tired of too many alerts from an app and switch them off or delete the app.
**Simple:** A car alarm that goes off every night: after a week nobody in the street looks up anymore.

### geofence
**Meaning:** A virtual boundary, usually a circle around a point, that the phone's operating system watches and reports when the device enters or leaves it. Apps use it for reminders or store check-ins, and it needs location permission, often including background access.
**Usage:** "Register a geofence around the store so the pickup code appears when the customer arrives."
**Related:** background location, Core Location, Fused Location Provider, location accuracy (precise vs approximate)
**Plain:** An invisible fence drawn on a map. When your phone crosses it, an app can react, for example with a reminder.
**Simple:** Your phone reminds you to buy milk as you walk up to the supermarket, not while you are still at your desk.

### location accuracy (precise vs approximate)
**Meaning:** The level of position detail a user grants an app: precise, typically within meters, or approximate, which only reveals a rough area. Both iOS and Android let users choose the rough option, so apps must still work or explain why they need more.
**Usage:** "The weather screen is fine with approximate location, only navigation should ask for precise."
**Related:** Runtime Permission, Core Location, geofence, Fused Location Provider
**Plain:** You can tell an app exactly where you are, or only roughly which neighborhood or town you're in.
**Simple:** Telling a caller "I'm in the north of the city" instead of giving your street and house number.

### background location
**Meaning:** Access to the device's position while the app is not visible, used for navigation, tracking workouts or geofencing. Both platforms require a separate permission or capability, show indicators to the user, and stores reject apps that can't justify it.
**Usage:** "Play wants a video showing why we need background location, otherwise the update won't pass."
**Related:** location accuracy (precise vs approximate), geofence, Foreground Service, Background Modes
**Plain:** An app knows where you are even when you aren't using it. Phones guard this closely because it can follow your whole day.
**Simple:** Asking a friend for directions once is different from having them walk behind you all week.

### geocoding
**Meaning:** Converting a written address or place name into map coordinates, with reverse geocoding turning coordinates back into an address. Apps call a platform or map provider service for it, which may have rate limits, costs and ambiguous results.
**Usage:** "Debounce the address field, we're firing a geocoding request on every keystroke."
**Related:** map SDK (Google Maps SDK, Mapbox), Core Location, location accuracy (precise vs approximate)
**Plain:** Finding the exact spot on a map for an address, or the address for a spot.
**Simple:** Like looking a street up in an atlas index to get the grid square, or pointing at a square and reading off the street.

### map SDK (Google Maps SDK, Mapbox)
**Meaning:** A library that renders an interactive, zoomable map inside a mobile app and lets you add markers, routes and custom styles. It needs an API key or token, often bills by usage and loads map tiles over the network or from an offline cache.
**Usage:** "Restrict the maps API key to our bundle ID, or someone else will run up the bill."
**Related:** geocoding, MapKit, API key, marker clustering
**Plain:** A ready-made building block that puts a movable map into an app, so developers don't have to draw the world themselves.
**Simple:** Buying a printed wall map and sticking your own pins on it, rather than surveying the country first.

### Bluetooth scanning and pairing (BLE in apps)
**Meaning:** The flow an app uses to find nearby Bluetooth devices from their advertisements, connect to one and, where needed, pair so the link is encrypted and remembered. Android and iOS require permissions for it, and scans should be stopped early to save battery.
**Usage:** "Stop the BLE scan as soon as we find the sensor, otherwise it keeps draining the battery."
**Related:** GATT (services and characteristics), Core Bluetooth, iBeacon (Bluetooth beacon), Runtime Permission
**Plain:** The app looks for nearby gadgets such as watches or sensors, connects to one and remembers it. BLE means Bluetooth Low Energy.
**Simple:** Calling out names in a waiting room, finding your person, and swapping numbers so you recognize each other next time.

### GATT (services and characteristics)
**Meaning:** The Generic Attribute Profile, which organizes a Bluetooth Low Energy device's data into services containing characteristics, each identified by a UUID. A phone app reads, writes or subscribes to characteristics, for example to get a heart rate sensor's live values.
**Usage:** "Subscribe to the characteristic for notifications instead of reading it in a loop."
**Related:** Bluetooth scanning and pairing (BLE in apps), Core Bluetooth, UUID
**Plain:** The way a small Bluetooth gadget arranges its information, so a phone knows where to look for each value. GATT stands for Generic Attribute Profile.
**Simple:** A cabinet with labeled drawers: the "battery" drawer holds a "charge level" card you can read or watch for changes.

### iBeacon (Bluetooth beacon)
**Meaning:** A small transmitter that repeatedly broadcasts an identifier over Bluetooth Low Energy so nearby phones can tell which place they are close to. iBeacon is Apple's format, and apps with location permission can react when entering or leaving a beacon region.
**Usage:** "The museum app shows the right exhibit text when it picks up that room's beacon."
**Related:** geofence, Bluetooth scanning and pairing (BLE in apps), Core Location
**Plain:** A tiny radio tag fixed to a wall that tells nearby phones "you are here". It works indoors, where satellite positioning is weak.
**Simple:** A lighthouse for phones: it just keeps flashing its own signature, and passing ships work out that they are near it.

### Wi-Fi Direct and Nearby Connections
**Meaning:** Ways for phones to exchange data directly without an internet connection or router. Wi-Fi Direct is a Wi-Fi standard for device-to-device links, while Google's Nearby Connections API picks among Bluetooth and Wi-Fi methods and handles discovery and transfer.
**Usage:** "Use Nearby Connections for the offline multiplayer lobby, there's no router on the train."
**Related:** Bluetooth scanning and pairing (BLE in apps), Multipeer Connectivity, peer-to-peer
**Plain:** Two phones talk to each other directly, for example to send photos or play together, without any internet.
**Simple:** Handing a note straight to the person next to you instead of sending it by mail.

### NFC tag reading (NDEF)
**Meaning:** Reading small records, such as a link or ID, from a passive NFC tag by holding the phone very close to it. NDEF is the standard record format, and apps use platform APIs such as Core NFC or Android's NFC classes.
**Usage:** "Write the asset ID as an NDEF record and the app opens that machine's page on tap."
**Related:** NFC (Near Field Communication), Deep Link / Universal Link, QR code
**Plain:** Your phone reads information from a small sticker or card just by touching it. NDEF means NFC Data Exchange Format.
**Simple:** A luggage label that reads itself aloud when you tap it with your phone.

### Google Pay and Apple Pay
**Meaning:** Wallet services that let users pay in shops or apps with cards stored on their phone or watch. Apps receive an encrypted payment token instead of the card number and pass it to a payment processor; they are meant for physical goods and services, not store-billed digital content.
**Usage:** "Add Apple Pay and Google Pay to checkout so nobody has to type a card number on the bus."
**Related:** payment SDK (Stripe SDK), in-app purchase (IAP), tokenization, NFC (Near Field Communication)
**Plain:** Paying with your phone using a card you saved once. The shop gets a one-off code rather than your real card number.
**Simple:** A coat check ticket for your card: the shop gets the ticket that works for this purchase, and the card stays safely with the attendant.

### payment SDK (Stripe SDK)
**Meaning:** A provider's library that collects payment details in its own secure fields and sends them directly to the processor, returning a token or status to the app. Your server creates the payment with a secret key, and the app holds only a publishable key.
**Usage:** "The secret key stays on the server, the app only gets the client secret for this one payment."
**Related:** Google Pay and Apple Pay, tokenization, PCI DSS, Receipt Validation (Server-Side)
**Plain:** A ready-made part for taking card payments inside an app. Card numbers go straight to the payment company, not through your own servers.
**Simple:** The card terminal a café rents: the barista never handles your card details, the machine talks to the bank.

### in-app chat SDK
**Meaning:** A vendor or open-source package that adds messaging to an app with ready-made screens, a client library and a hosted backend. It covers delivery, history, typing indicators and push, while the app team still handles identity, moderation and data protection.
**Usage:** "Buying a chat SDK saves us months, but check where it stores the messages."
**Related:** WebSocket, push token (device token, registration token), content moderation
**Plain:** A prebuilt messaging feature that developers plug into their app instead of writing their own chat.
**Simple:** Installing a ready-made intercom system in a building rather than pulling wires and soldering handsets yourself.

### on-device machine learning (TensorFlow Lite, LiteRT)
**Meaning:** Running a trained model directly on the phone, using its CPU, GPU or neural accelerator, instead of calling a server. It works offline and keeps data local, but models must be small; LiteRT is the newer name of TensorFlow Lite.
**Usage:** "Quantize the model before bundling it, the full version is too big and too slow on older phones."
**Related:** Core ML, ML Kit, model quantization, Gemini Nano (AICore)
**Plain:** The phone does the "smart" work itself, such as recognizing objects in a photo, without sending the photo anywhere.
**Simple:** A bird guide in your pocket that you can use in a forest with no signal, instead of mailing your photo to an expert.

### camera permission and capture flow
**Meaning:** The sequence of explaining why the camera is needed, requesting access, handling refusal, showing a preview and saving the captured photo or video. For a simple photo, apps can hand off to the system camera instead and avoid building their own capture screen.
**Usage:** "If they deny the camera, show a button to the settings instead of a black preview."
**Related:** Usage Description (Privacy - Camera Usage Description), CameraX and Camera2 (Android camera APIs), permission priming (pre-permission prompt, soft ask), AVFoundation
**Plain:** The steps between tapping "take a photo" and having the picture, including asking you whether the app may use the camera.
**Simple:** A visiting photographer rings the bell, says why they're there, waits to be let in, and leaves politely if you say no.

### gallery access (photo library access)
**Meaning:** Reading from or writing to the user's photos and videos. Modern system photo pickers hand the app only the items the user selects without broad permission, while full or limited library access has to be requested and justified.
**Usage:** "We only need one avatar, use the photo picker and drop the library permission."
**Related:** Android photo picker, Scoped Storage, MediaStore, Runtime Permission
**Plain:** An app getting at your pictures. Usually it can ask you to pick just the ones you want to share.
**Simple:** Handing a printer two photos from your album instead of leaving them the whole shoebox.

### audio session (audio focus)
**Meaning:** The system arrangement deciding how an app's sound interacts with calls, music and other apps. iOS apps configure an AVAudioSession category and handle interruptions, and Android apps request audio focus and pause or lower volume when they lose it.
**Usage:** "Our video keeps playing over incoming calls, we never handle the audio focus loss."
**Related:** AVFoundation, Media3 and ExoPlayer, Foreground Service
**Plain:** The rules for who gets to make sound. When a call comes in, your music app should pause and resume afterwards.
**Simple:** A talking stick in a meeting: whoever holds it speaks, and the others lower their voice or wait.

### speech recognition on device
**Meaning:** Turning spoken words into text using recognizers built into the phone's operating system, without sending the audio to your own servers. Availability and accuracy depend on language and device, and some system recognizers may use the network unless on-device mode is requested.
**Usage:** "Check that offline recognition is supported for that language before hiding the keyboard."
**Related:** on-device machine learning (TensorFlow Lite, LiteRT), Runtime Permission, text to speech
**Plain:** You talk and the phone writes it down, ideally without your voice leaving the device.
**Simple:** A note taker sitting inside your phone, typing what you say even while you're in airplane mode.

### share sheet (sharesheet)
**Meaning:** The system panel that opens when a user shares text, links or files, listing apps and contacts that can receive them. The app supplies the content and its type, and the system handles the choice and the handover.
**Usage:** "Don't build your own share buttons, just open the share sheet with the link and a preview image."
**Related:** Share Extension, Intent, Intent Filter, FileProvider
**Plain:** The menu that slides up when you tap "share", offering the apps you can send something to.
**Simple:** A hotel concierge asks where your parcel should go and passes it to the courier you point at.

### clipboard
**Meaning:** The phone's shared copy and paste area, which apps use to offer copy buttons and read pasted text. Recent iOS and Android versions notify users or ask when apps read it, and sensitive values should be flagged or kept off it.
**Usage:** "Don't read the clipboard on launch, users get a paste warning and think we're spying."
**Related:** pasteboard leakage (iOS clipboard exposure), autofill, share sheet (sharesheet)
**Plain:** The temporary spot where copied text waits until you paste it. Other apps may be able to see what's there.
**Simple:** A shared whiteboard in an office: handy for passing a number along, a bad place to write your password.

### contacts and calendar access
**Meaning:** Permission-protected reading or writing of the user's address book and events, used for invites, friend finding or adding appointments. Often a system contact picker or event editor is enough, so the app never needs access to everything.
**Usage:** "To add the booking we can open the calendar editor, no calendar permission required."
**Related:** Runtime Permission, Usage Description (Privacy - Camera Usage Description), data minimization, ContentProvider
**Plain:** An app looking into your address book or calendar. It has to ask you first, and often only needs one entry.
**Simple:** Asking a friend for one phone number rather than borrowing their whole address book.

### URL encoding of deep link parameters
**Meaning:** Escaping spaces, ampersands, slashes and other reserved characters in values put into a link, so the app receives them unchanged. Forgetting it cuts off or splits parameters, and decoding twice corrupts them.
**Usage:** "The search deep link breaks on 'Tom & Jerry', encode the query parameter."
**Related:** Deep Link / Universal Link, navigation argument (route parameter), percent-encoding
**Plain:** Special characters in a link are rewritten as codes so the link doesn't fall apart. A space is written as a short code, for example.
**Simple:** Wrapping a fragile item before mailing it, so no sharp edge tears the package open on the way.

### clock skew on devices
**Meaning:** A phone's clock being wrong or deliberately changed, which can make valid tokens look expired, unlock time-limited offers or fail certificate checks. Apps rely on server time for anything that matters and use a monotonic clock to measure durations.
**Usage:** "Users who set their clock forward get the daily reward again, compare against server time."
**Related:** JWT expiry, monotonic clock, Time Zone Handling (Mobile), Receipt Validation (Server-Side)
**Plain:** The phone's clock shows the wrong time, and things that depend on the time start misbehaving.
**Simple:** If your kitchen calendar is a week ahead, you'll throw out milk that is still perfectly good.
