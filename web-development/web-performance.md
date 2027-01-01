# Web Performance

Core Web Vitals, the critical rendering path, loading strategies, and budgets.

### Core Web Vitals
**Meaning:** Google's field metrics for user experience: LCP, INP, and CLS, measured at the 75th percentile over real visits. They are ranking and quality signals, not lab scores.
**Usage:** "Core Web Vitals are green at p75, the lab Lighthouse number is theatre."
**Related:** LCP, INP, CLS, field data
**Plain:** Google's three measurements of real visitors' experience: loading speed, response to taps and clicks, and visual stability. They are judged on actual visits, not test runs.
**Simple:** A recipe site checks real visitors' phones: does the main photo appear fast, do buttons respond quickly, does the page stay still?

### LCP (Largest Contentful Paint)
**Meaning:** When the largest visible content element finishes rendering, scored on the largest candidate, not the last paint. Good is at or under 2.5 s at p75.
**Usage:** "LCP is the hero image, compress it and the metric follows."
**Related:** Core Web Vitals, FCP, render-blocking resource
**Plain:** The time until the biggest visible piece of content, like a main image or text block, finishes appearing. It counts the largest item, not whatever happens to draw last.
**Simple:** On a news page, the clock stops when the big headline photo appears, not when a tiny footer icon finally shows.

### INP (Interaction to Next Paint)
**Meaning:** The latency from a user interaction to the next painted frame, replacing FID, scored at the worst (near-worst) interaction per page view. Good is at or under 200 ms.
**Usage:** "INP is the whole page's responsiveness, one slow handler poisons it."
**Related:** Core Web Vitals, long task, event loop
**Plain:** How long a page takes to visibly respond after a click, tap or keypress, judged by roughly its slowest such moment during the visit. It replaced an older measure of the first input only.
**Simple:** You tap "Add to cart" and the button takes a moment to change. That lag, at its worst during your visit, is measured.

### FID (First Input Delay) (retired)
**Meaning:** The retired metric measuring delay to first interaction handler start, replaced by INP which covers the full interaction-to-paint. FID-only tuning misses most jank.
**Usage:** "FID looked fine while INP was terrible, we optimise INP now."
**Related:** INP, Core Web Vitals
**Plain:** An older, retired measure of how long a page waited before starting to handle the first tap or click. Its replacement measures the full time until the screen updates, catching more slowness.
**Simple:** A waiter greets you quickly, but your food takes ages. The old score only counted the greeting.

### CLS (Cumulative Layout Shift)
**Meaning:** The sum of unexpected layout-shift scores as content moves after render, scored in session windows. Reserving space for images and ads keeps it at or under 0.1.
**Usage:** "CLS spikes when the banner inserts, reserve its height up front."
**Related:** Core Web Vitals, layout shift, aspect-ratio
**Plain:** A score adding up how much content unexpectedly jumps around after the page appears, counted in short time windows. Reserving space for images and ads keeps it low.
**Simple:** You go to tap a link, an ad pops in above it, and everything slides down so you tap the wrong thing.

### Layout shift
**Meaning:** A visible element changing its start position between frames without user input. Late fonts, images, and injected banners are the usual causes.
**Usage:** "That layout shift is the webfont swap, use `font-display: optional` or preloads."
**Related:** CLS, font-display, aspect-ratio
**Plain:** A visible element moves to a new position between screen updates without the user doing anything. Late-loading fonts, images and inserted banners usually cause it.
**Simple:** You start reading an article, then a photo loads above and the paragraph jumps down the screen.

### TTFB (Time to First Byte)
**Meaning:** The time from request to the first response byte, exposing network, TLS, and server wait. Good is under roughly 800 ms; it excludes document download time.
**Usage:** "TTFB is 900 ms, the origin render is the problem, not the network."
**Related:** critical rendering path, SSR, edge caching
**Plain:** The time from sending a request until the first piece of the reply arrives. It covers network, secure connection setup and server waiting, but not downloading the rest of the page.
**Simple:** You order at a counter. The time until the cashier says the first word back, not until your food is ready.

### FCP (First Contentful Paint)
**Meaning:** The moment the browser first paints text or an image from the page. It signals the critical path cleared, even if the largest content is still coming.
**Usage:** "FCP at 900 ms means the CSS block is the next thing to attack."
**Related:** LCP, critical rendering path, render-blocking resource
**Plain:** The moment the browser first draws any text or image from the page. It shows the page has started appearing, even if the main content is still on its way.
**Simple:** A blank white screen suddenly shows the site's logo and title, even though the big photo is still loading.

### Critical rendering path
**Meaning:** The sequence (HTML parse, CSSOM, render tree, layout, paint) that must complete for first paint. Anything blocking it delays every visual metric.
**Usage:** "A render-blocking stylesheet sits right on the critical rendering path."
**Related:** CSSOM, render tree, FCP
**Plain:** The steps a browser must finish before drawing anything: reading the page, reading its styles, working out layout, then painting. Anything that holds up these steps delays everything visible.
**Simple:** You can't serve a cake until you mix, pour and bake it. If baking stalls, nothing reaches the table.

### Render-blocking resource
**Meaning:** A stylesheet (or synchronous script) in the head that the browser must fetch and apply before painting. Inlining critical CSS or deferring it shortens the block.
**Usage:** "That one stylesheet is a render-blocking resource on every page."
**Related:** critical rendering path, critical CSS, FCP
**Plain:** A style file, or a script that must run first, which the browser has to download and apply before drawing the page. Putting key styles directly in the page or loading the rest later shortens the wait.
**Simple:** A page stays blank until one big style file arrives from a slow server, then everything appears at once.

### Critical CSS
**Meaning:** The minimal above-the-fold styles inlined in the HTML head so first paint needs no stylesheet fetch. The rest loads asynchronously or deferred.
**Usage:** "Inline the critical CSS and load the full sheet async."
**Related:** render-blocking resource, CSS splitting
**Plain:** The small set of styles needed for what shows on screen first, placed directly inside the page so it can draw without fetching a separate file. The remaining styles load afterwards.
**Simple:** A shop opens with just the front window decorated right away, and the back rooms get decorated afterwards.

### JavaScript blocking (parser-blocking script)
**Meaning:** A classic `<script>` without `defer`/`async` that pauses HTML parsing until fetched and executed. Modules are deferred by default.
**Usage:** "The parser-blocking analytics script stalls the whole document."
**Related:** defer, async script, module script
**Plain:** A script added to a page without special loading options pauses the browser from reading the rest of the page until it downloads and runs. Module scripts wait automatically instead.
**Simple:** A page stops loading halfway while a tracking script downloads, leaving the bottom of the page blank.

### Defer (defer attribute)
**Meaning:** `defer` scripts execute after parsing, in document order, before `DOMContentLoaded`, never blocking paint. Classic scripts get it free; modules are deferred by default.
**Usage:** "Add `defer` so the script stops blocking the parser."
**Related:** async script, parser-blocking script, DOMContentLoaded
**Plain:** A script marked "defer" downloads in the background and runs only after the page is fully read, in the order the scripts appear. It never stops the page from being drawn.
**Simple:** Helpers arrive at a party during setup but wait quietly until the room is ready, then work in their listed order.

### Async script
**Meaning:** An `async` script that executes as soon as downloaded, in arbitrary order, potentially mid-parse. It suits independent beacons, not code that needs the DOM.
**Usage:** "Async order is download order, never depend on it for sequencing."
**Related:** defer, parser-blocking script
**Plain:** A script marked "async" downloads in the background and runs as soon as it arrives, in any order, possibly while the page is still being read. It suits independent scripts like visit counters.
**Simple:** Three delivery drivers arrive whenever they can, and each unloads immediately, so the order is never predictable.

### Lazy loading (lazy-load)
**Meaning:** Postponing off-screen resources (images, iframes, routes, components) until likely needed, via `loading=lazy` or IntersectionObserver. Content near the fold must not be lazy.
**Usage:** "Lazy-load below-fold images, eager-load the hero or LCP tanks."
**Related:** IntersectionObserver, code splitting, fetchpriority
**Plain:** Waiting to load off-screen things, like images, embedded frames or app sections, until the user is about to reach them. Content near the top of the screen should not wait.
**Simple:** A long photo gallery only loads pictures as you scroll toward them, instead of all hundred at once.

### Eager loading
**Meaning:** Fetching a resource immediately, the default for above-the-fold and LCP elements. Eager is a prioritisation choice, not an oversight.
**Usage:** "The hero image is eager with high priority, everything else lazy."
**Related:** lazy loading, fetchpriority, preload
**Plain:** Fetching something right away, which is the default and the right choice for what shows at the top of the page. Loading it immediately is a deliberate priority choice.
**Simple:** A shop's homepage banner loads instantly, while product photos further down wait until you scroll.

### Preload (`rel=preload`)
**Meaning:** A link hint fetching a resource at high priority early, before the browser would discover it, for fonts and hero images. Overuse starves everything else.
**Usage:** "Preload the hero font sparingly, five preloads cancel each other out."
**Related:** prefetch, fetchpriority, resource hints
**Plain:** A hint in the page asking the browser to fetch an important file early and with high priority, before it would normally notice it, like a font or main image. Too many of these slow everything else.
**Simple:** Before the page asks for the headline font, the browser already fetches it, so the title appears in the right style immediately.

### Prefetch (`rel=prefetch`)
**Meaning:** A low-priority hint fetching a resource for a likely future navigation, such as the next page's document or a route chunk. It spends idle bandwidth only.
**Usage:** "Prefetch the next route's chunk on hover, not on page load."
**Related:** preload, resource hints, code splitting
**Plain:** A low-priority hint asking the browser to fetch something the user will probably need next, like the next page. It only uses spare network time.
**Simple:** While you read page one of a story, the browser quietly fetches page two, so tapping Next feels instant.

### Resource hints
**Meaning:** The family of `<link>` hints (`preconnect`, `preload`, `prefetch`, `dns-prefetch`, `modulepreload`) steering when and how the browser fetches. Each trades bandwidth against latency.
**Usage:** "Resource hints are a budget too, hint only what the first paint needs."
**Related:** preload, prefetch, preconnect
**Plain:** A group of page hints that tell the browser when and how to fetch things early, such as connecting ahead, fetching key files or preparing the next page. Each trades extra data for less waiting.
**Simple:** A cafe tells the kitchen in advance: warm the oven, prep the salad, bake tomorrow's bread only if there's spare time.

### Preconnect (`rel=preconnect`)
**Meaning:** A hint opening a connection (DNS, TCP, TLS) to an origin early, removing handshake latency from the first real request. It costs a socket per hinted origin.
**Usage:** "Preconnect to the font origin, the TLS handshake was half of TTFB."
**Related:** resource hints, dns-prefetch, connection
**Plain:** A hint telling the browser to set up a connection to another server early, including finding its address and securing it. The first real request then skips that setup, but each hint uses up a connection.
**Simple:** Before you open the video, the app already dials the video server, so playback starts without the usual wait.

### DNS-prefetch
**Meaning:** The earlier, lighter hint resolving only DNS for an origin. `preconnect` supersedes it where the connection will surely be used.
**Usage:** "dns-prefetch on the analytics domain won 80 ms on cold loads."
**Related:** preconnect, resource hints
**Plain:** An older, lighter hint that only looks up another server's address in advance, without connecting. A full preconnect hint replaces it when the connection will definitely be used.
**Simple:** You look up a friend's address before leaving home, but you haven't started driving there yet.

### Modulepreload
**Meaning:** Preloading an ES module and its dependencies so dynamic imports resolve instantly. Bundlers emit it for split chunks the page will need soon.
**Usage:** "Modulepreload the route chunks the tab UI will open."
**Related:** resource hints, dynamic import, code splitting
**Plain:** A hint that fetches a piece of JavaScript code split into a module, plus the pieces it depends on, ahead of time. When the page later asks for it, it is ready immediately.
**Simple:** Before you click the Settings tab, its code is already fetched, so the tab opens with no pause.

### fetchpriority
**Meaning:** The priority hint (`high`/`normal`/`low`) on images and resource fetches, letting LCP candidates outrank background work. `fetchpriority=high` on the hero, `low` selectors elsewhere.
**Usage:** "Set `fetchPriority=high` on the LCP image, lazy `low` on the rest."
**Related:** preload, lazy loading, LCP
**Plain:** A setting on images and other downloads that marks them as high, normal or low priority. The main visible image can then load ahead of less important background downloads.
**Simple:** A page marks its big header photo as urgent, so it loads before the small icons at the bottom.

### Image optimisation
**Meaning:** Serving appropriately sized, modern-format (WebP/AVIF), compressed images, ideally responsive via `srcset`/`sizes`. It is usually the largest single page-weight win.
**Usage:** "Image optimisation cut the homepage from 4 MB to 900 KB."
**Related:** srcset, responsive images, compression
**Plain:** Sending images at the right size, in modern compressed file formats, and offering different sizes for different screens. It is usually the biggest single way to make pages lighter.
**Simple:** A shop shrinks its giant camera photos into smaller, lighter files, and the homepage loads much faster on phones.

### Responsive images (`srcset`/`sizes`)
**Meaning:** Offering multiple image widths and letting the browser pick by viewport and density via `srcset` and `sizes`. Fixed 2000 px images on phones are pure waste.
**Usage:** "The `sizes` attribute was wrong, phones downloaded the desktop image."
**Related:** image optimisation, picture element
**Plain:** A page offers several widths of the same image, and the browser picks one that fits the screen size and sharpness. Small screens then don't download huge images.
**Simple:** A phone downloads a small version of a beach photo while a big monitor gets the large one.

### Compression (gzip/Brotli)
**Meaning:** Shrinking text payloads at servetime: Brotli ahead of gzip for static text, applied at the CDN or server. Precompressed assets cache best.
**Usage:** "Brotli at the edge halved the JavaScript transfer."
**Related:** minification, transfer size, CDN
**Plain:** A server squeezes text files, like page code and scripts, into smaller packages before sending them, and the browser unpacks them. Brotli usually shrinks text better than the older gzip method.
**Simple:** Like vacuum-packing clothes for a trip: the suitcase is smaller to carry, and they puff back out when unpacked.

### Minification
**Meaning:** Removing whitespace, comments and shortening names in emitted JS/CSS/HTML. It compounds with compression but does not replace code splitting.
**Usage:** "Minification plus Brotli took the bundle to a quarter of its source size."
**Related:** compression, bundler, tree shaking
**Plain:** Removing spaces, line breaks and comments, and shortening names in code files before shipping them. It adds to the benefit of compression, but does not replace splitting code into smaller pieces.
**Simple:** A long recipe is rewritten with short abbreviations and no notes. The cook still gets the same dish, from a shorter page.

### Performance budget
**Meaning:** Hard ceilings on metrics or bytes per page type (for example 200 KB JS, LCP under 2.5 s) enforced in CI. Budgets turn regressions into build failures.
**Usage:** "The bundle budget failed the build at 212 KB, split the chart library."
**Related:** bundle size, CI, Lighthouse
**Plain:** Firm limits on speed measurements or file sizes for each kind of page, checked automatically whenever code changes. Going over the limit makes the build fail instead of slipping through.
**Simple:** A team agrees the homepage must stay light. When someone adds a huge chart tool, the automatic check rejects the change.

### Bundle size (JavaScript weight)
**Meaning:** The transferred or parsed size of shipped JS, the dominant mobile cost. Parse and compile time hurt even when bytes are cached.
**Usage:** "Bundle size is the budget we watch, gzip lies about parse cost."
**Related:** performance budget, code splitting, tree shaking
**Plain:** How much JavaScript code an app sends to the browser. On phones it is often the biggest cost, because reading and running the code takes time even when it is already downloaded.
**Simple:** A shopping site trims its code from a thick book to a thin booklet, and cheap phones open it much faster.

### Lighthouse
**Meaning:** The lab audit tool scoring a page's performance, accessibility, and best practices under throttling. Lab scores guide fixes; field data judges users.
**Usage:** "Lighthouse flagged the render-blocking CSS, CrUX confirmed it's real."
**Related:** field data, Core Web Vitals, lab data
**Plain:** A testing tool that scores a page's speed, accessibility and good practices on a simulated slow device. These test scores help find fixes, while real visitors' data shows what users actually experience.
**Simple:** A developer runs the test, sees "big unused style file", fixes it, and the page's score goes up.

### Field data (CrUX / RUM)
**Meaning:** Metrics from real users' browsers: CrUX aggregates, RUM beacons per session. Web Vitals compliance is judged on field p75, never lab runs.
**Usage:** "Field data says LCP p75 is 3.1 s, the lab phone disagrees."
**Related:** Core Web Vitals, RUM, Lighthouse
**Plain:** Speed measurements collected from real visitors' browsers, either Google's summary of many visits or the site's own per-visit reports. Official performance scores are judged on this, not on test runs.
**Simple:** A test phone says the page is fast, but real visitors on older phones report it slow, and their numbers count.

### RUM (Real User Monitoring)
**Meaning:** Beacons from real sessions reporting Web Vitals and custom timings to analytics. It is the only way to see segment and device reality.
**Usage:** "RUM shows INP is a low-end Android problem, not a desktop one."
**Related:** PerformanceObserver, field data, analytics
**Plain:** Real visitors' browsers send small reports of speed measurements back to the site's analytics. It shows how different devices and groups of users actually experience the site.
**Simple:** A game site sees from visitor reports that only cheap phones lag, while laptops load quickly.

### Long task (performance sense)
**Meaning:** Main-thread work over 50 ms that blocks interaction and paint, tracked via the Long Tasks API. Splitting and yielding are the cures.
**Usage:** "Hydration is one 600 ms long task, yield between components."
**Related:** INP, main thread, scheduler.yield
**Plain:** A stretch of work over 50 milliseconds on the browser's main thread, during which the page cannot respond or redraw. Breaking work up and pausing between pieces fixes it.
**Simple:** You tap a button while the page is busy sorting a huge list, and nothing happens until the sorting is done.

### Scheduler.yield
**Meaning:** The API yielding the main thread cooperatively so pending input and paint run between chunks of work. It replaces manual timer slicing.
**Usage:** "Chunk the import with `scheduler.yield` instead of setTimeout hacks."
**Related:** long task, main thread, INP
**Plain:** A browser feature that lets long-running code pause briefly so waiting taps, clicks and screen updates can happen, then continue. It replaces older tricks using timers to split work.
**Simple:** A cook filling a big order stops briefly to hand a waiting customer their coffee, then returns to the order.

### Task slicing / chunking work
**Meaning:** Breaking long synchronous work into pieces scheduled across frames so the page stays responsive. It trades total time for responsiveness.
**Usage:** "Chunk the render into slices, the tab froze on the single pass."
**Related:** scheduler.yield, long task, requestAnimationFrame
**Plain:** Splitting a long piece of work into small pieces spread over time so the page keeps responding. The whole job takes a bit longer, but the page never freezes.
**Simple:** Instead of washing all the dishes nonstop, you wash a few, answer the door, then wash a few more.

### Web worker offloading
**Meaning:** Moving CPU-heavy parsing, hashing, image work, and diffing off the main thread to a worker. Message cost replaces blocking cost.
**Usage:** "Offload the CSV parse to a worker, the main thread was at 100%."
**Related:** web worker, main thread, structured clone
**Plain:** Moving heavy computing work, like reading big files or editing images, from the page's main thread to a separate background helper (a web worker). Passing messages back and forth costs a little, but the page stays responsive.
**Simple:** A photo app sends a filter job to a helper in the back, so you can keep scrolling while it works.

### Main-thread cost (parse/compile/execute)
**Meaning:** The CPU a browser spends parsing, compiling, and running JS, significant even for cached bundles on low-end devices. Less JS beats faster JS.
**Usage:** "Main-thread cost is the mobile tax, ship less JavaScript."
**Related:** bundle size, long task, INP
**Plain:** The processor time a browser spends reading, preparing and running JavaScript. It matters even when files are already downloaded, especially on cheaper devices, so sending less code helps most.
**Simple:** Two phones load the same cached game page. The older phone still takes much longer to read and run its code.

### Font loading (`font-display`)
**Meaning:** How text renders while a webfont loads: `swap` shows fallback first, `optional` may skip the font, `block` hides text. It trades CLS against readability delay.
**Usage:** "`font-display: swap` caused the layout shift, reserve the fallback metrics."
**Related:** layout shift, preload, CLS
**Plain:** A style setting choosing how text appears while a custom font loads: show a backup font first, maybe skip the custom font, or hide text briefly. Each balances text jumping against waiting to read.
**Simple:** A blog shows its words in a plain font right away, then they switch to the fancy font once it arrives.

### Font preload
**Meaning:** Preloading the one or two critical woff2 files so text paints in the right face early. Preloading every weight defeats the purpose.
**Usage:** "Preload only the two text weights, the rest lazy-load on use."
**Related:** preload, font-display, resource hints
**Plain:** Telling the browser early to fetch the one or two most important font files, so text appears in the right style sooner. Preloading every font weight wastes the benefit.
**Simple:** A news site fetches only its regular and bold fonts upfront; the rarely used italic waits until needed.

### FOIT / FOUT
**Meaning:** Flash of invisible text (`block` period) and flash of unstyled text (fallback swap) during webfont loading. `swap` accepts FOUT to avoid FOIT.
**Usage:** "FOIT hid the headline for two seconds on slow 3G."
**Related:** font-display, layout shift
**Plain:** Two effects while a custom font loads: text is briefly invisible, or text first shows in a plain font, then switches. Swapping fonts accepts the second to avoid the first.
**Simple:** Option one: the headline area stays blank, then text appears. Option two: plain letters appear, then change to fancy ones.

### CLS session window
**Meaning:** The 5-second sliding windows CLS scores in, so one late shift does not poison a whole long visit. Shifts after interaction are excluded for a grace period.
**Usage:** "The CLS session window saved us from one banner insertion."
**Related:** CLS, layout shift
**Plain:** Layout shifts are grouped into short time windows, and the score uses these windows rather than the whole visit, so one late jump doesn't ruin a long visit. Shifts right after a user action are briefly ignored.
**Simple:** During a long reading session, one ad jump counts in its own short window, not against the whole hour.

### Largest content candidate
**Meaning:** The element currently winning the LCP race: the biggest visible text block or image. Optimising a different element changes nothing until it wins.
**Usage:** "The LCP candidate is the hero image, optimise that, not the headline."
**Related:** LCP, fetchpriority, image optimisation
**Plain:** The element currently counted as the biggest visible text block or image for the largest-content timing. Speeding up a different element changes nothing unless it becomes the biggest one.
**Simple:** You speed up a small logo, but the score stays the same, because the large banner photo is still the one measured.

### Interaction (INP candidate)
**Meaning:** Any discrete user input (click, tap, keypress) whose latency to next paint INP measures. Scroll and pinch-zoom are excluded.
**Usage:** "INP counts the worst click, not the average, fix the slowest handler."
**Related:** INP, long task
**Plain:** Any single click, tap or keypress whose time until the screen updates is measured for responsiveness. Scrolling and pinch-zooming are not counted.
**Simple:** Tapping a Like button is measured; swiping down the feed is not.

### Server response time (TTFB components)
**Meaning:** TTFB decomposed into waiting (server processing) and time-to-first-byte transfer; `server-timing` headers expose the server's share. High waiting means slow origin code.
**Usage:** "Server-Timing shows the database took 700 of the 900 ms."
**Related:** TTFB, Server-Timing, SSR
**Plain:** Time to first response split into parts: how long the server spends working, and how long the first piece takes to travel back. A special reply setting can show the server's share; long waiting means slow server code.
**Simple:** A slow pizza delivery: was it the kitchen cooking slowly, or the drive? The receipt shows the kitchen took longest.

### Server-Timing header
**Meaning:** The response header exposing server-side timings (db, cache, render) to browsers and devtools. It pinpoints where TTFB is spent.
**Usage:** "The Server-Timing header blames the search query, not the network."
**Related:** TTFB, observability, performance
**Plain:** A reply setting where the server reports how long its own steps took, like database lookups, cache checks and building the page. Developer tools display it to show where waiting time goes.
**Simple:** A takeaway receipt lists time spent finding ingredients and time spent cooking, so you can see the cooking was the slow part.

### Early hints (103 Early Hints)
**Meaning:** An interim `103` response that lets a server send preload and preconnect hints before the final response is ready. The browser can fetch assets while the server is still working. It helps most when the server needs time to build the page.
**Usage:** "Early hints started the font download while the server was still rendering."
**Related:** preload, TTFB, critical rendering path
**Plain:** A quick early reply the server sends while still preparing the real page, telling the browser which files to start fetching. Downloads overlap with the server's work.
**Simple:** A waiter brings bread and drinks while your meal is still cooking, so you aren't just sitting and waiting.

### HTTP/2 and HTTP/3 (performance sense)
**Meaning:** Multiplexed transports removing per-request connection costs: HTTP/2 over TCP, HTTP/3 over QUIC/UDP with 0-RTT resumption. They change how aggressively you bundle.
**Usage:** "HTTP/3 cut mobile TTFB by skipping the TCP+TLS handshake tax."
**Related:** TTFB, connection, multiplexing
**Plain:** Newer web connection versions that carry many requests at once over one connection, avoiding setup for each. HTTP/3 uses a different transport that reconnects faster, and both change how much files need bundling.
**Simple:** Instead of one checkout lane per item, one cashier scans your whole basket at once on the same counter.

### Connection reuse / keep-alive
**Meaning:** Reusing TCP/TLS connections across requests instead of paying new handshakes. Browsers manage pools per origin; `preconnect` warms them.
**Usage:** "Keep-alive was off at the origin, every asset paid a handshake."
**Related:** preconnect, HTTP/2
**Plain:** Keeping a connection to a server open and reusing it for later requests instead of setting up a new secure connection each time. Browsers keep a pool of connections for each site.
**Simple:** Staying on the phone with a shop for several questions instead of hanging up and redialing for each one.

### Third-party performance budget
**Meaning:** Byte and timing ceilings for embedded tags, widgets, and ads, which run with page privileges and budgets. Unbudgeted third parties are the common regression.
**Usage:** "The chat widget ate the whole JS budget, give third parties their own cap."
**Related:** performance budget, third-party script risk
**Plain:** Limits on the size and time cost of outside add-ons placed on a page, like ads, chat widgets and trackers. Add-ons without limits are a common reason pages become slower.
**Simple:** A blog allows only a small chat widget; when a new ad tag is much heavier, it is rejected.

### Animation performance (compositor-friendly)
**Meaning:** Animating only `transform` and `opacity` on promoted layers so frames composite without layout or paint. Animating width/left/top forces reflow per frame.
**Usage:** "Animate `transform` only, the width animation reflows on every frame."
**Related:** compositing layer, reflow, requestAnimationFrame
**Plain:** Animating only movement, scaling and see-through effects so the browser can redraw frames without recalculating the page layout. Animating width or position forces the layout to be recalculated every frame.
**Simple:** A sliding menu moves smoothly by shifting its picture, while changing its width every frame makes it stutter.

### `content-visibility`
**Meaning:** The CSS property letting the browser skip rendering off-screen subtree content until approached, cutting initial layout/paint cost on long pages. `contain-intrinsic-size` reserves its space.
**Usage:** "`content-visibility: auto` made the 4,000-row table scrollable instantly."
**Related:** CLS, layout, render tree
**Plain:** A style setting that lets the browser skip drawing sections that are off-screen until the user scrolls near them. A companion setting reserves their space so the page doesn't jump.
**Simple:** On a long article, comments far down aren't drawn until you scroll close, so the top appears quicker.

### Speculation Rules (prefetch/prerender)
**Meaning:** JSON rules for the browser to prefetch or fully prerender likely next navigations (hover or viewport-triggered). Prerendered pages activate instantly on click.
**Usage:** "Speculation Rules prerender the next docs page on link hover."
**Related:** prefetch, prerendering, resource hints
**Plain:** Instructions in a page telling the browser to fetch, or fully prepare in the background, the pages a user will likely open next, based on hovering or what's visible. Prepared pages appear instantly when clicked.
**Simple:** You hover over "Next chapter" and the browser quietly builds that page, so clicking shows it instantly.

### Prerendering (navigation prerender)
**Meaning:** Fully loading and rendering the next page in a hidden process so navigation is instant. Distinct from SSG prerendering of static HTML.
**Usage:** "Prerendering the pricing page made the click feel instant."
**Related:** speculation rules, prefetch, SSG
**Plain:** A browser loads the next page in the background while you're still on the current one. This makes switching pages feel faster because the page is already ready.
**Simple:** You click a link, but the page loads instantly because it was already being loaded in the background.

### Service worker performance (offline/fast repeat)
**Meaning:** Repeat visits served from Cache Storage skip network and parse for the shell, improving return-visit metrics. First-visit metrics are unaffected.
**Usage:** "The service worker made repeat LCP 300 ms, first visits unchanged."
**Related:** Cache Storage, service worker, LCP
**Plain:** A background helper (service worker) stores the app's basic page parts, so repeat visits load them from the device instead of the network. The very first visit is not faster.
**Simple:** The second time you open a news app, its frame appears instantly from your phone, even before new stories arrive.

### Resource timing
**Meaning:** Per-resource timing breakdowns (DNS, connect, TLS, request, response) exposed via PerformanceObserver. It pinpoints which asset class is slow.
**Usage:** "Resource timing showed TLS was 40% of the font load."
**Related:** PerformanceObserver, TTFB, preconnect
**Plain:** A browser tracks how long each website element takes to load. It shows which part, like connecting to a server, is causing delays.
**Simple:** You open a webpage. The browser shows that waiting to connect to the server took most of the time to load the font.

### Web Vitals library (web-vitals)
**Meaning:** The small Google library wrapping PerformanceObserver into LCP/INP/CLS callbacks with correct session-window math. Hand-rolled versions usually mis-score CLS.
**Usage:** "Use the web-vitals library, my CLS implementation double-counted shifts."
**Related:** Core Web Vitals, PerformanceObserver, RUM
**Plain:** A small Google code library that measures the three main real-visitor speed scores and reports them, using the correct counting rules. Homemade versions often score layout jumps wrongly.
**Simple:** A site adds a tiny script that reports each visitor's loading, response and page-jump scores back to its dashboard.

### above the fold
**Meaning:** The part of a page visible in the viewport without scrolling. Content there drives first impressions and metrics like LCP, so it is loaded with priority while content below is lazy loaded.
**Usage:** "Don't lazy-load the hero image, it's above the fold and it's our LCP element."
**Related:** LCP (Largest Contentful Paint), lazy loading, browser viewport (layout viewport, visual viewport)
**Plain:** Above the fold means the part of a web page you see right away, before you scroll down.
**Simple:** The top half of a folded newspaper on a stand, the part passers-by see first.

### bfcache (back/forward cache)
**Meaning:** A browser optimization that keeps a fully loaded page, including its JavaScript state, in memory when the user navigates away, so Back or Forward restores it instantly. Unload handlers, open connections and Cache-Control: no-store can make pages ineligible.
**Usage:** "Remove the unload listener, it's blocking bfcache and making back navigations slow."
**Related:** Main thread, Service worker performance (offline/fast repeat), Core Web Vitals
**Plain:** The back/forward cache keeps a page you just left frozen in memory, so pressing Back shows it instantly, just as you left it.
**Simple:** Bookmarking a page in a book with your notes still clipped in, so flipping back needs no searching.

### bundle analyzer (bundle visualizer)
**Meaning:** A tool that maps a JavaScript bundle's contents, typically as a treemap of modules by size, to show which dependencies and code make up the shipped files. It is used to find duplicate, oversized or accidentally included packages.
**Usage:** "The bundle analyzer shows we're shipping the full date library twice."
**Related:** Bundle size (JavaScript weight), Tree shaking, Code splitting, bundler (JS bundler)
**Plain:** A bundle analyzer shows, like a picture, what makes up a website's code files and how big each part is, so developers can spot what to trim.
**Simple:** Emptying a heavy suitcase onto the bed to see which items take up the most room.

### modern image formats (WebP, AVIF)
**Meaning:** Image formats that compress far better than JPEG and PNG at similar quality while supporting transparency and, for AVIF, HDR and wide color. They are served with picture element fallbacks or content negotiation to cut page weight.
**Usage:** "Serving AVIF with a WebP fallback shaved a megabyte off the product page."
**Related:** Image optimisation, Responsive images (`srcset`/`sizes`), LCP (Largest Contentful Paint)
**Plain:** WebP and AVIF are newer kinds of image files that look just as good as older formats but are much smaller, so web pages load faster.
**Simple:** Vacuum-packing clothes for a trip: the same clothes, much less space in the bag.

### PageSpeed Insights and WebPageTest
**Meaning:** Web performance testing tools. PageSpeed Insights runs a Lighthouse lab audit and shows real-user Core Web Vitals field data; WebPageTest runs detailed lab tests from chosen locations, devices and networks with waterfalls and filmstrips.
**Usage:** "PageSpeed Insights says the field LCP is poor, so rerun it on WebPageTest with a slow 4G profile."
**Related:** Lighthouse, Core Web Vitals, Field data (CrUX / RUM), waterfall chart
**Plain:** These are free tools that test how fast a web page loads and point out what's slowing it down, using test runs and data from real visitors.
**Simple:** Taking your car to a garage that times it on a test track and also checks how it has driven for real owners.

### unnecessary re-render (wasted render)
**Meaning:** A component rendering again without any change to its output, usually because a parent re-rendered or props got new object identities. Excessive re-renders waste main-thread time and are fixed with memoization, stable references or state colocation.
**Usage:** "Every keystroke re-renders the whole sidebar, memoize the list."
**Related:** Virtual DOM, props, Main thread, INP (Interaction to Next Paint)
**Plain:** An unnecessary re-render is when an app redraws part of the screen even though nothing in it changed, wasting effort and slowing things down.
**Simple:** Repainting the whole room every time you hang a new picture on one wall.

### TBT (Total Blocking Time)
**Meaning:** A lab metric summing, for every long main-thread task between First Contentful Paint and Time to Interactive, the time beyond 50 milliseconds. It approximates how unresponsive a page is during load and correlates with INP.
**Usage:** "TBT jumped after adding the analytics script, it runs one big task on load."
**Related:** Long task (performance sense), FCP (First Contentful Paint), INP (Interaction to Next Paint), Lighthouse
**Plain:** Total Blocking Time measures how long a page was too busy to respond to taps or clicks while it was loading.
**Simple:** Adding up all the moments a waiter was too busy to take your order during the first half hour.

### TTI (Time to Interactive)
**Meaning:** A lab metric marking when a page has rendered content and its main thread has been quiet enough, with no long tasks for five seconds, to respond reliably to input. Lighthouse has removed it in favour of TBT and INP.
**Usage:** "TTI looks fine in the lab, but real users still see slow INP on low-end phones."
**Related:** TBT (Total Blocking Time), INP (Interaction to Next Paint), Long task (performance sense), Hydration
**Plain:** Time to Interactive is how long it takes until a web page not only looks ready but actually responds when you tap or click.
**Simple:** A shop with lights on and doors open, but staff still unpacking boxes; it's truly open once someone can serve you.

### virtual scrolling (list virtualization, windowing)
**Meaning:** Rendering only the list or grid rows currently visible in the viewport plus a small buffer, and reusing DOM nodes as the user scrolls. It keeps lists of thousands of items fast by bounding DOM size and render work.
**Usage:** "Virtualize the table, rendering 20,000 rows at once is killing scroll performance."
**Related:** infinite scroll, DOM, Main thread, IntersectionObserver
**Plain:** Virtual scrolling means only drawing the items you can see on screen in a long list, and swapping them as you scroll, so the page stays fast.
**Simple:** A train window: you only see a few metres of the landscape at a time, but the whole countryside is still out there.

### waterfall chart (network waterfall)
**Meaning:** A timeline view, as in DevTools or WebPageTest, showing each resource request as a bar with phases like DNS, connect, wait and download. It reveals request chains, blocking resources and late-discovered assets.
**Usage:** "The waterfall shows the font isn't requested until the CSS finishes, preload it."
**Related:** browser DevTools (developer tools), TTFB (Time to First Byte), critical rendering path, PageSpeed Insights and WebPageTest
**Plain:** A waterfall chart shows every file a web page loads as a bar on a timeline, so you can see what waits on what and what takes longest.
**Simple:** A cooking schedule showing when each dish starts and finishes, revealing that dessert waited for the oven the roast was using.

### CSS sprites (image sprites)
**Meaning:** A technique that combines many small images, such as icons, into one image file and shows each piece with background-position. It cut HTTP requests under HTTP/1.1 and has been largely replaced by SVG icons and HTTP/2.
**Usage:** "The old toolbar still uses CSS sprites, we can swap them for an SVG icon set."
**Related:** sprite (2D sprite, sprite renderer), CSS (Cascading Style Sheets), HTTP/2
**Plain:** CSS sprites put many small pictures into one big image file, and the page shows only the part it needs each time, which used to make sites load faster.
**Simple:** A sheet of stamps: you tear off the one you need instead of buying each stamp in its own envelope.

### hydration cost
**Meaning:** The time and main-thread work spent downloading, parsing and executing JavaScript to attach event handlers and state to server-rendered HTML. High hydration cost delays interactivity, so it is reduced with partial, selective or island-based hydration.
**Usage:** "The page paints fast from SSR, but hydration cost pushes INP over budget on mid-range phones."
**Related:** Hydration, Partial hydration, Selective hydration, Main thread
**Plain:** Hydration cost is the extra work a browser does to make a page that already looks ready actually respond to clicks. Too much of it makes the page feel frozen at first.
**Simple:** A shop front fully dressed, but the staff still need time to switch on the tills before anyone can pay.

### LoAF (Long Animation Frames API)
**Meaning:** A browser performance API that reports animation frames taking longer than 50 milliseconds and attributes the delay to the scripts, styles and layout work involved. It succeeds the Long Tasks API for diagnosing poor INP.
**Usage:** "LoAF attribution points at a third-party script's event listener behind our slow INP."
**Related:** Long task (performance sense), INP (Interaction to Next Paint), requestAnimationFrame
**Plain:** The Long Animation Frames API helps developers find out why a page felt stuck, by recording slow screen updates and which code caused them.
**Simple:** A dashcam that saves the clip whenever the car hesitates, so you can see exactly what caused it.

### Navigation Timing and User Timing APIs
**Meaning:** Browser performance APIs. Navigation Timing exposes timestamps for a page load's phases such as DNS, connection, response and DOM events; User Timing lets code add custom marks and measures that appear in DevTools and monitoring.
**Usage:** "Add a User Timing mark when the search results render so RUM can report it."
**Related:** TTFB (Time to First Byte), Field data (CrUX / RUM), browser DevTools (developer tools)
**Plain:** These browser tools let developers measure how long each step of loading a page took, and add their own timing checkpoints too.
**Simple:** A race with official split times at each checkpoint, plus your own stopwatch for when you tied your shoe.

### Speed Index
**Meaning:** A lab metric measuring how quickly a page's visible content fills in during load, computed from video frames of visual progress. A lower score means more of the page appears earlier, even if loading finishes at the same time.
**Usage:** "Inlining the critical CSS dropped Speed Index by almost a second."
**Related:** FCP (First Contentful Paint), LCP (Largest Contentful Paint), Lighthouse, PageSpeed Insights and WebPageTest
**Plain:** Speed Index measures how quickly a web page looks filled in as it loads, not just when it finishes.
**Simple:** Two kitchens finishing at the same time, but one serves starters early, so guests feel fed sooner.

### soft navigation (SPA navigation)
**Meaning:** A page change that a single-page app makes with JavaScript, without loading a new document. Core Web Vitals were built for full loads and do not count these views separately; Chrome now has an API for measuring them, and its field data reports them as experimental metrics.
**Usage:** "The product view looks fast in the report because soft navigations aren't counted separately."
**Related:** SPA, Core Web Vitals, Navigation API, RUM
**Plain:** Moving to another view inside a web app without the browser loading a new page.
**Simple:** Changing the scenery on stage while the audience stays seated.

### font subsetting (unicode-range)
**Meaning:** Removing unneeded characters from a font file, or splitting it into parts loaded through unicode-range only when needed. It shrinks downloads a lot, but a missing character appears in a fallback font.
**Usage:** "Subset the font to Latin and drop it from 200 to 20 kilobytes."
**Related:** web font, font loading, FOIT / FOUT, variable font
**Plain:** Shipping only the letters of a typeface that a page really uses.
**Simple:** Packing the four spices you'll cook with, not the whole rack.

### variable font (font variations)
**Meaning:** A single font file that contains a continuous range of styles, such as every weight from thin to black. It can replace several files, though for one or two weights static files may be smaller.
**Usage:** "Load one variable font instead of five weights and set font-weight freely."
**Related:** web font, font subsetting, font loading, CSS custom properties
**Plain:** One font file that can appear in many thicknesses or widths.
**Simple:** A dimmer switch instead of a drawer full of different bulbs.

### latency (network delay)
**Meaning:** The time data needs to travel between browser and server and back, separate from how much fits through per second. A page with many dependent requests pays it again and again, so web developers use CDNs, connection reuse and fewer round trips.
**Usage:** "The files are tiny, it's latency: every request goes to the other side of the world and back."
**Related:** round-trip time, bandwidth, CDN, critical request chain
**Plain:** It is the waiting time between asking a website for something and the answer starting to arrive.
**Simple:** A phone call over a long distance line: each answer comes a moment late, however short your questions are.

### bandwidth and download size
**Meaning:** Bandwidth is how much data a connection can carry per second, download size is how much a page asks for. Together they shape transfer time, so web developers compress, resize images and split code, especially for mobile users.
**Usage:** "On a weak mobile link that 4 MB hero image alone takes ages, serve a smaller one."
**Related:** page weight, compression, latency, responsive images
**Plain:** One is how wide the pipe to your device is, the other is how much has to flow through it.
**Simple:** Filling a bathtub through a thin hose takes far longer than filling a glass.

### page weight (page size)
**Meaning:** The total amount of data a browser downloads to show a page: HTML, CSS, JavaScript, images, fonts and third-party files. Lighter pages load faster and cost users less data, though JavaScript also costs processing time beyond its bytes.
**Usage:** "Page weight doubled since the redesign, mostly fonts and an uncompressed banner."
**Related:** performance budget, compression, lazy loading, bundle size
**Plain:** It is how heavy a web page is, meaning how much has to be downloaded to see it.
**Simple:** A suitcase: every extra item makes it slower to carry up the stairs.

### slow 3G simulation (network throttling)
**Meaning:** Using browser developer tools to limit speed and add delay, so you see how a site behaves on a weak connection. Names and values of the presets differ between tools. It imitates real networks only roughly.
**Usage:** "Throttle to slow 3G and you'll see the button shows long before the script that handles it arrives."
**Related:** DevTools, latency, loading state, lab data
**Plain:** Developers make their own fast internet act slow to feel what visitors with poor reception experience.
**Simple:** Training with a heavy backpack to learn how the walk feels for someone carrying a load.

### CPU throttling in DevTools
**Meaning:** A developer tools setting that slows JavaScript and rendering by a chosen factor to imitate weaker devices. It is relative to your own computer, so it only approximates a real phone, which you should still test.
**Usage:** "It feels instant on my laptop, but with 4x CPU throttling the menu takes half a second."
**Related:** DevTools, long task, Performance panel, device emulation
**Plain:** CPU means the processor. This setting makes your computer act slower, so you notice what would lag on a cheap phone.
**Simple:** Trying a recipe on one small burner to see whether dinner is still ready on time.

### Performance panel (performance recording)
**Meaning:** The part of browser developer tools that records a page while you use it and shows a timeline of JavaScript, style, layout, painting and network activity. It helps find long tasks and the code that caused them.
**Usage:** "Record a performance trace while you open the filter, then look for the long task."
**Related:** flame chart, long task, main thread, DevTools
**Plain:** It films what the browser is busy doing, moment by moment, so you can see what makes a page slow.
**Simple:** A sports replay in slow motion that shows exactly where the runner lost time.

### flame chart
**Meaning:** A chart in profiling tools that shows function calls over time as stacked bars: width is duration, and the stacking shows which function called which. Wide bars point to where the time goes in a recording.
**Usage:** "That wide block in the flame chart is us formatting every date on each keystroke."
**Related:** profiler, call stack, Performance panel, self time
**Plain:** It is a picture showing which parts of the program ran, for how long, and which part started which.
**Simple:** A day planner drawn in blocks: "cooking" is long, and inside it sits a big "searching for the pan".

### Coverage tab (unused JavaScript)
**Meaning:** A Chrome DevTools tool that shows how much of each loaded JavaScript and CSS file actually ran or applied. Code unused on first load may be a candidate for splitting, but it can be needed after clicks, so interact before deciding.
**Usage:** "Coverage shows most of the chart library is unused on the home page, load it lazily."
**Related:** code splitting, tree shaking, lazy loading, bundle analyzer
**Plain:** It shows which downloaded parts of a page were never used, so they can be sent later or dropped.
**Simple:** Checking after a trip which clothes in your suitcase you never wore.

### memory profiling (heap snapshot)
**Meaning:** Inspecting which objects a web page keeps in memory. Comparing heap snapshots taken before and after repeating an action shows what keeps growing, such as detached DOM nodes or forgotten event listeners, and what still holds a reference to them.
**Usage:** "Take a heap snapshot, open and close the dialog ten times, take another and compare."
**Related:** memory leak, garbage collection, detached DOM node, event listener
**Plain:** It is a photo of everything the page is holding in memory, used to find things that should have been thrown away.
**Simple:** Photograph a room before and after each party. Whatever keeps piling up is what nobody clears away.

### lab data
**Meaning:** Performance measurements taken in a controlled test with a set device and network, for example by Lighthouse. Results are fairly repeatable and good for debugging and comparing versions, but can differ a lot from what real visitors experience.
**Usage:** "Lab data says loading is fine, but the field numbers from real users are much worse."
**Related:** field data, Lighthouse, Core Web Vitals, real user monitoring
**Plain:** These are speed results from a test run under set conditions, not from real visitors.
**Simple:** A car's fuel use measured on a test stand, which differs from your own commute in traffic.

### 75th percentile (p75)
**Meaning:** The value that 75 percent of measured visits are at or below. Core Web Vitals are judged at p75, so a page passes a metric only if at least three quarters of visits meet the target, which an average could hide.
**Usage:** "Our median load looks great, but p75 is over the limit, so slow phones are dragging us down."
**Related:** percentile, median, field data, Core Web Vitals
**Plain:** Line up all visits from fastest to slowest and look at the one three quarters of the way along.
**Simple:** Sort 100 deliveries by time: the 75th tells you the longest wait for the quickest three quarters of customers.

### perceived performance
**Meaning:** How fast a site feels to users, which can differ from measured time. Showing content early, reacting to clicks at once, optimistic updates and stable layouts make the same wait feel shorter.
**Usage:** "The request still takes a second, but showing the new comment immediately makes it feel instant."
**Related:** optimistic UI, skeleton screen, loading indicator, FCP
**Plain:** It is about how quick a website seems to the person using it, not just what a stopwatch says.
**Simple:** A waiter who brings water and bread at once makes the wait for the meal feel shorter.

### third-party script facade
**Meaning:** A lightweight stand-in, such as a static video thumbnail or chat button, shown in place of a heavy third-party widget. The real script loads only when the user interacts, which speeds up the first load.
**Usage:** "Replace the embedded video with a facade, it pulls in a lot of script before anyone presses play."
**Related:** lazy loading, third-party script, page weight, embed
**Plain:** A simple picture of a button or video stands in until you actually click it. Only then is the real thing fetched.
**Simple:** A shop puts an empty game box on the shelf and fetches the real one from the back when you ask.

### memoization
**Meaning:** Caching a function's result for the same inputs so it isn't computed again. Web apps use it for expensive calculations, derived state and repeated lookups within one request. React offers it through hooks such as useMemo. It costs memory, so use it where measuring shows a need.
**Usage:** "Memoize the filtered list, we're sorting thousands of rows on every keystroke."
**Related:** useMemo, caching, rerender, pure function
**Plain:** The program remembers an answer it already worked out and reuses it when asked the same thing again.
**Simple:** After measuring your window once, you write the size down instead of measuring again each time you shop for curtains.

### compression dictionary (shared dictionary)
**Meaning:** Data the browser and server both already have, used as a reference while compressing, for example the previous version of a JavaScript bundle. Mostly only the differences take space. It works with Brotli or Zstandard where browser and server support it.
**Usage:** "With a shared dictionary, returning visitors download only a sliver of the new bundle."
**Related:** Brotli, Zstandard, HTTP caching, content encoding
**Plain:** The server uses files you already have as a reference, so it only needs to send what is new.
**Simple:** Telling a friend "same recipe as last week, but add ginger" instead of reading out the whole thing.

### Save-Data (data saver mode)
**Meaning:** A signal that the user wants less data used, sent by some browsers as the Save-Data request header and readable through navigator.connection.saveData. Sites can answer with smaller images, no autoplay or fewer extras. Support is limited.
**Usage:** "If Save-Data is on, skip preloading the video."
**Related:** HTTP header, page weight, prefers-reduced-data, responsive images
**Plain:** Your browser can tell a website you are trying to save mobile data, so it sends a leaner version.
**Simple:** You ask for a small portion, and a thoughtful cook leaves off the extra sides too.

### critical request chain
**Meaning:** A sequence of important files where each one is only discovered after the previous one arrives, such as HTML, then CSS, then a font. Every link adds a round trip before the page can show properly, so inline, preload or flatten the chain.
**Usage:** "The font is third in the chain behind two stylesheets, preload it."
**Related:** preload, render-blocking resource, latency, waterfall chart
**Plain:** Some files can only be requested after another one has arrived, so the waiting adds up.
**Simple:** A treasure hunt where each clue reveals the next, so you can't fetch them all at once.

### performance regression
**Meaning:** A change that makes a site noticeably slower or heavier than before, such as a new dependency growing the bundle. Performance budgets in CI and field monitoring per release catch it before or soon after users notice.
**Usage:** "The last release added 300 KB to the bundle, that's a performance regression."
**Related:** performance budget, bundle size, real user monitoring, CI
**Plain:** A new version of the website is slower than the old one.
**Simple:** After new shelves were fitted, it suddenly takes twice as long to find anything in the shop.
