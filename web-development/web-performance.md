# Web Performance

Core Web Vitals, the critical rendering path, loading strategies, and budgets.

### Core Web Vitals
**Meaning:** Google's field metrics for user experience: LCP, INP, and CLS, measured at the 75th percentile over real visits. They are ranking and quality signals, not lab scores.
**Usage:** "Core Web Vitals are green at p75, the lab Lighthouse number is theatre."
**Related:** LCP, INP, CLS, field data

### LCP (Largest Contentful Paint)
**Meaning:** When the largest visible content element finishes rendering, scored on the largest candidate, not the last paint. Good is at or under 2.5 s at p75.
**Usage:** "LCP is the hero image, compress it and the metric follows."
**Related:** Core Web Vitals, FCP, render-blocking resource

### INP (Interaction to Next Paint)
**Meaning:** The latency from a user interaction to the next painted frame, replacing FID, scored at the worst (near-worst) interaction per page view. Good is at or under 200 ms.
**Usage:** "INP is the whole page's responsiveness, one slow handler poisons it."
**Related:** Core Web Vitals, long task, event loop

### FID (First Input Delay) (retired)
**Meaning:** The retired metric measuring delay to first interaction handler start, replaced by INP which covers the full interaction-to-paint. FID-only tuning misses most jank.
**Usage:** "FID looked fine while INP was terrible, we optimise INP now."
**Related:** INP, Core Web Vitals

### CLS (Cumulative Layout Shift)
**Meaning:** The sum of unexpected layout-shift scores as content moves after render, scored in session windows. Reserving space for images and ads keeps it at or under 0.1.
**Usage:** "CLS spikes when the banner inserts, reserve its height up front."
**Related:** Core Web Vitals, layout shift, aspect-ratio

### Layout shift
**Meaning:** A visible element changing its start position between frames without user input. Late fonts, images, and injected banners are the usual causes.
**Usage:** "That layout shift is the webfont swap, use `font-display: optional` or preloads."
**Related:** CLS, font-display, aspect-ratio

### TTFB (Time to First Byte)
**Meaning:** The time from request to the first response byte, exposing network, TLS, and server wait. Good is under roughly 800 ms; it excludes document download time.
**Usage:** "TTFB is 900 ms, the origin render is the problem, not the network."
**Related:** critical rendering path, SSR, edge caching

### FCP (First Contentful Paint)
**Meaning:** The moment the browser first paints text or an image from the page. It signals the critical path cleared, even if the largest content is still coming.
**Usage:** "FCP at 900 ms means the CSS block is the next thing to attack."
**Related:** LCP, critical rendering path, render-blocking resource

### Critical rendering path
**Meaning:** The sequence (HTML parse, CSSOM, render tree, layout, paint) that must complete for first paint. Anything blocking it delays every visual metric.
**Usage:** "A render-blocking stylesheet sits right on the critical rendering path."
**Related:** CSSOM, render tree, FCP

### Render-blocking resource
**Meaning:** A stylesheet (or synchronous script) in the head that the browser must fetch and apply before painting. Inlining critical CSS or deferring it shortens the block.
**Usage:** "That one stylesheet is a render-blocking resource on every page."
**Related:** critical rendering path, critical CSS, FCP

### Critical CSS
**Meaning:** The minimal above-the-fold styles inlined in the HTML head so first paint needs no stylesheet fetch. The rest loads asynchronously or deferred.
**Usage:** "Inline the critical CSS and load the full sheet async."
**Related:** render-blocking resource, CSS splitting

### JavaScript blocking (parser-blocking script)
**Meaning:** A classic `<script>` without `defer`/`async` that pauses HTML parsing until fetched and executed. Modules are deferred by default.
**Usage:** "The parser-blocking analytics script stalls the whole document."
**Related:** defer, async script, module script

### Defer (defer attribute)
**Meaning:** `defer` scripts execute after parsing, in document order, before `DOMContentLoaded`, never blocking paint. Classic scripts get it free; modules are deferred by default.
**Usage:** "Add `defer` so the script stops blocking the parser."
**Related:** async script, parser-blocking script, DOMContentLoaded

### Async script
**Meaning:** An `async` script that executes as soon as downloaded, in arbitrary order, potentially mid-parse. It suits independent beacons, not code that needs the DOM.
**Usage:** "Async order is download order, never depend on it for sequencing."
**Related:** defer, parser-blocking script

### Lazy loading (lazy-load)
**Meaning:** Postponing off-screen resources (images, iframes, routes, components) until likely needed, via `loading=lazy` or IntersectionObserver. Content near the fold must not be lazy.
**Usage:** "Lazy-load below-fold images, eager-load the hero or LCP tanks."
**Related:** IntersectionObserver, code splitting, fetchpriority

### Eager loading
**Meaning:** Fetching a resource immediately, the default for above-the-fold and LCP elements. Eager is a prioritisation choice, not an oversight.
**Usage:** "The hero image is eager with high priority, everything else lazy."
**Related:** lazy loading, fetchpriority, preload

### Preload (`rel=preload`)
**Meaning:** A link hint fetching a resource at high priority early, before the browser would discover it, for fonts and hero images. Overuse starves everything else.
**Usage:** "Preload the hero font sparingly, five preloads cancel each other out."
**Related:** prefetch, fetchpriority, resource hints

### Prefetch (`rel=prefetch`)
**Meaning:** A low-priority hint fetching a resource for a likely future navigation, such as the next page's document or a route chunk. It spends idle bandwidth only.
**Usage:** "Prefetch the next route's chunk on hover, not on page load."
**Related:** preload, resource hints, code splitting

### Resource hints
**Meaning:** The family of `<link>` hints (`preconnect`, `preload`, `prefetch`, `dns-prefetch`, `modulepreload`) steering when and how the browser fetches. Each trades bandwidth against latency.
**Usage:** "Resource hints are a budget too, hint only what the first paint needs."
**Related:** preload, prefetch, preconnect

### Preconnect (`rel=preconnect`)
**Meaning:** A hint opening a connection (DNS, TCP, TLS) to an origin early, removing handshake latency from the first real request. It costs a socket per hinted origin.
**Usage:** "Preconnect to the font origin, the TLS handshake was half of TTFB."
**Related:** resource hints, dns-prefetch, connection

### DNS-prefetch
**Meaning:** The earlier, lighter hint resolving only DNS for an origin. `preconnect` supersedes it where the connection will surely be used.
**Usage:** "dns-prefetch on the analytics domain won 80 ms on cold loads."
**Related:** preconnect, resource hints

### Modulepreload
**Meaning:** Preloading an ES module and its dependencies so dynamic imports resolve instantly. Bundlers emit it for split chunks the page will need soon.
**Usage:** "Modulepreload the route chunks the tab UI will open."
**Related:** resource hints, dynamic import, code splitting

### fetchpriority
**Meaning:** The priority hint (`high`/`normal`/`low`) on images and resource fetches, letting LCP candidates outrank background work. `fetchpriority=high` on the hero, `low` selectors elsewhere.
**Usage:** "Set `fetchPriority=high` on the LCP image, lazy `low` on the rest."
**Related:** preload, lazy loading, LCP

### Image optimisation
**Meaning:** Serving appropriately sized, modern-format (WebP/AVIF), compressed images, ideally responsive via `srcset`/`sizes`. It is usually the largest single page-weight win.
**Usage:** "Image optimisation cut the homepage from 4 MB to 900 KB."
**Related:** srcset, responsive images, compression

### Responsive images (`srcset`/`sizes`)
**Meaning:** Offering multiple image widths and letting the browser pick by viewport and density via `srcset` and `sizes`. Fixed 2000 px images on phones are pure waste.
**Usage:** "The `sizes` attribute was wrong, phones downloaded the desktop image."
**Related:** image optimisation, picture element

### Compression (gzip/Brotli)
**Meaning:** Shrinking text payloads at servetime: Brotli ahead of gzip for static text, applied at the CDN or server. Precompressed assets cache best.
**Usage:** "Brotli at the edge halved the JavaScript transfer."
**Related:** minification, transfer size, CDN

### Minification
**Meaning:** Removing whitespace, comments and shortening names in emitted JS/CSS/HTML. It compounds with compression but does not replace code splitting.
**Usage:** "Minification plus Brotli took the bundle to a quarter of its source size."
**Related:** compression, bundler, tree shaking

### Performance budget
**Meaning:** Hard ceilings on metrics or bytes per page type (for example 200 KB JS, LCP under 2.5 s) enforced in CI. Budgets turn regressions into build failures.
**Usage:** "The bundle budget failed the build at 212 KB, split the chart library."
**Related:** bundle size, CI, Lighthouse

### Bundle size (JavaScript weight)
**Meaning:** The transferred or parsed size of shipped JS, the dominant mobile cost. Parse and compile time hurt even when bytes are cached.
**Usage:** "Bundle size is the budget we watch, gzip lies about parse cost."
**Related:** performance budget, code splitting, tree shaking

### Lighthouse
**Meaning:** The lab audit tool scoring a page's performance, accessibility, and best practices under throttling. Lab scores guide fixes; field data judges users.
**Usage:** "Lighthouse flagged the render-blocking CSS, CrUX confirmed it's real."
**Related:** field data, Core Web Vitals, lab data

### Field data (CrUX / RUM)
**Meaning:** Metrics from real users' browsers: CrUX aggregates, RUM beacons per session. Web Vitals compliance is judged on field p75, never lab runs.
**Usage:** "Field data says LCP p75 is 3.1 s, the lab phone disagrees."
**Related:** Core Web Vitals, RUM, Lighthouse

### RUM (Real User Monitoring)
**Meaning:** Beacons from real sessions reporting Web Vitals and custom timings to analytics. It is the only way to see segment and device reality.
**Usage:** "RUM shows INP is a low-end Android problem, not a desktop one."
**Related:** PerformanceObserver, field data, analytics

### Long task (performance sense)
**Meaning:** Main-thread work over 50 ms that blocks interaction and paint, tracked via the Long Tasks API. Splitting and yielding are the cures.
**Usage:** "Hydration is one 600 ms long task, yield between components."
**Related:** INP, main thread, scheduler.yield

### Scheduler.yield
**Meaning:** The API yielding the main thread cooperatively so pending input and paint run between chunks of work. It replaces manual timer slicing.
**Usage:** "Chunk the import with `scheduler.yield` instead of setTimeout hacks."
**Related:** long task, main thread, INP

### Task slicing / chunking work
**Meaning:** Breaking long synchronous work into pieces scheduled across frames so the page stays responsive. It trades total time for responsiveness.
**Usage:** "Chunk the render into slices, the tab froze on the single pass."
**Related:** scheduler.yield, long task, requestAnimationFrame

### Web worker offloading
**Meaning:** Moving CPU-heavy parsing, hashing, image work, and diffing off the main thread to a worker. Message cost replaces blocking cost.
**Usage:** "Offload the CSV parse to a worker, the main thread was at 100%."
**Related:** web worker, main thread, structured clone

### Main-thread cost (parse/compile/execute)
**Meaning:** The CPU a browser spends parsing, compiling, and running JS, significant even for cached bundles on low-end devices. Less JS beats faster JS.
**Usage:** "Main-thread cost is the mobile tax, ship less JavaScript."
**Related:** bundle size, long task, INP

### Font loading (`font-display`)
**Meaning:** How text renders while a webfont loads: `swap` shows fallback first, `optional` may skip the font, `block` hides text. It trades CLS against readability delay.
**Usage:** "`font-display: swap` caused the layout shift, reserve the fallback metrics."
**Related:** layout shift, preload, CLS

### Font preload
**Meaning:** Preloading the one or two critical woff2 files so text paints in the right face early. Preloading every weight defeats the purpose.
**Usage:** "Preload only the two text weights, the rest lazy-load on use."
**Related:** preload, font-display, resource hints

### FOIT / FOUT
**Meaning:** Flash of invisible text (`block` period) and flash of unstyled text (fallback swap) during webfont loading. `swap` accepts FOUT to avoid FOIT.
**Usage:** "FOIT hid the headline for two seconds on slow 3G."
**Related:** font-display, layout shift

### CLS session window
**Meaning:** The 5-second sliding windows CLS scores in, so one late shift does not poison a whole long visit. Shifts after interaction are excluded for a grace period.
**Usage:** "The CLS session window saved us from one banner insertion."
**Related:** CLS, layout shift

### Largest content candidate
**Meaning:** The element currently winning the LCP race: the biggest visible text block or image. Optimising a different element changes nothing until it wins.
**Usage:** "The LCP candidate is the hero image, optimise that, not the headline."
**Related:** LCP, fetchpriority, image optimisation

### Interaction (INP candidate)
**Meaning:** Any discrete user input (click, tap, keypress) whose latency to next paint INP measures. Scroll and pinch-zoom are excluded.
**Usage:** "INP counts the worst click, not the average, fix the slowest handler."
**Related:** INP, long task

### Server response time (TTFB components)
**Meaning:** TTFB decomposed into waiting (server processing) and time-to-first-byte transfer; `server-timing` headers expose the server's share. High waiting means slow origin code.
**Usage:** "Server-Timing shows the database took 700 of the 900 ms."
**Related:** TTFB, Server-Timing, SSR

### Server-Timing header
**Meaning:** The response header exposing server-side timings (db, cache, render) to browsers and devtools. It pinpoints where TTFB is spent.
**Usage:** "The Server-Timing header blames the search query, not the network."
**Related:** TTFB, observability, performance

### Early hints (103 Early Hints)
**Meaning:** The interim `103` response letting servers send preload hints before the final response exists, overlapping server work with asset downloads. It shaves TTFB off the critical path.
**Usage:** "Early hints started the font download while SSR still rendered."
**Related:** preload, TTFB, critical rendering path

### HTTP/2 and HTTP/3 (performance sense)
**Meaning:** Multiplexed transports removing per-request connection costs: HTTP/2 over TCP, HTTP/3 over QUIC/UDP with 0-RTT resumption. They change how aggressively you bundle.
**Usage:** "HTTP/3 cut mobile TTFB by skipping the TCP+TLS handshake tax."
**Related:** TTFB, connection, multiplexing

### Connection reuse / keep-alive
**Meaning:** Reusing TCP/TLS connections across requests instead of paying new handshakes. Browsers manage pools per origin; `preconnect` warms them.
**Usage:** "Keep-alive was off at the origin, every asset paid a handshake."
**Related:** preconnect, HTTP/2

### Third-party performance budget
**Meaning:** Byte and timing ceilings for embedded tags, widgets, and ads, which run with page privileges and budgets. Unbudgeted third parties are the common regression.
**Usage:** "The chat widget ate the whole JS budget, give third parties their own cap."
**Related:** performance budget, third-party script risk

### Animation performance (compositor-friendly)
**Meaning:** Animating only `transform` and `opacity` on promoted layers so frames composite without layout or paint. Animating width/left/top forces reflow per frame.
**Usage:** "Animate `transform` only, the width animation reflows on every frame."
**Related:** compositing layer, reflow, requestAnimationFrame

### `content-visibility`
**Meaning:** The CSS property letting the browser skip rendering off-screen subtree content until approached, cutting initial layout/paint cost on long pages. `contain-intrinsic-size` reserves its space.
**Usage:** "`content-visibility: auto` made the 4,000-row table scrollable instantly."
**Related:** CLS, layout, render tree

### Speculation Rules (prefetch/prerender)
**Meaning:** JSON rules for the browser to prefetch or fully prerender likely next navigations (hover or viewport-triggered). Prerendered pages activate instantly on click.
**Usage:** "Speculation Rules prerender the next docs page on link hover."
**Related:** prefetch, prerendering, resource hints

### Prerendering (navigation prerender)
**Meaning:** Fully loading and rendering the next page in a hidden process so navigation is instant. Distinct from SSG prerendering of static HTML.
**Usage:** "Prerendering the pricing page made the click feel instant."
**Related:** speculation rules, prefetch, SSG

### Service worker performance (offline/fast repeat)
**Meaning:** Repeat visits served from Cache Storage skip network and parse for the shell, improving return-visit metrics. First-visit metrics are unaffected.
**Usage:** "The service worker made repeat LCP 300 ms, first visits unchanged."
**Related:** Cache Storage, service worker, LCP

### PerformanceObserver (Web Vitals measurement)
**Meaning:** The API delivering LCP, INP/CLS entries, long tasks, and resource timing to page code for RUM beacons. It is how field numbers get collected.
**Usage:** "Wire a PerformanceObserver to send LCP on `visibilitychange`."
**Related:** RUM, Core Web Vitals, field data

### Resource timing
**Meaning:** Per-resource timing breakdowns (DNS, connect, TLS, request, response) exposed via PerformanceObserver. It pinpoints which asset class is slow.
**Usage:** "Resource timing showed TLS was 40% of the font load."
**Related:** PerformanceObserver, TTFB, preconnect

### Web Vitals library (web-vitals)
**Meaning:** The small Google library wrapping PerformanceObserver into LCP/INP/CLS callbacks with correct session-window math. Hand-rolled versions usually mis-score CLS.
**Usage:** "Use the web-vitals library, my CLS implementation double-counted shifts."
**Related:** Core Web Vitals, PerformanceObserver, RUM
