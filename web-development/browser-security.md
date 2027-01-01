# Browser Security

Same-origin policy, XSS, CSRF, CORS, CSP, clickjacking, cookies and embedding attacks in the browser.

### Same-origin policy (SOP)
**Meaning:** The browser rule that scripts from one origin cannot read another origin's DOM, storage, or non-simple responses. It is the foundation every other browser control builds on.
**Usage:** "The iframe's DOM is off-limits under the same-origin policy, we talk over postMessage."
**Related:** origin, CORS, cross-origin isolation
**Plain:** A browser rule: code from one website can't read another website's pages, saved data or most responses. Other browser protections build on this.
**Simple:** A shopping site you have open can't peek into your email tab, even though both are in the same browser.

### Cross-origin
**Meaning:** Any request, resource, or document whose origin differs from the page's, in scheme, host, or port. Cross-origin by default means no read access.
**Usage:** "The API is cross-origin, so CORS headers decide what the page may read."
**Related:** origin, CORS, same-origin policy
**Plain:** Anything coming from a different origin than the page, meaning a different scheme (like http or https), host or port. By default the page can't read it.
**Simple:** Your recipe site tries to read your bank site's page. The browser treats them as strangers and keeps the bank's page closed.

### CORS (Cross-Origin Resource Sharing)
**Meaning:** The header mechanism (`Access-Control-Allow-Origin` and friends) by which a server opts in to cross-origin reads. Without it the response is blocked from script even though the request happened.
**Usage:** "The request succeeded but CORS blocked the read, the allow-origin header is missing."
**Related:** preflight, same-origin policy, origin
**Plain:** A way for a server to use response headers (extra labels) to allow pages from other websites to read its responses. Without them, the browser hides the response from the page's code.
**Simple:** A weather service lists which websites may show its forecast. Sites not on its list get the reply blocked by the browser.

### CORS preflight
**Meaning:** The automatic `OPTIONS` request the browser sends before a non-simple cross-origin request, asking permission with `Access-Control-Request-*` headers. Simple requests skip it.
**Usage:** "Custom headers trigger a preflight, cache it or every call pays two round trips."
**Related:** CORS, simple request, preflight cache
**Plain:** Before certain requests to another website, the browser first sends a quick permission check describing what it plans to send. Only if the server agrees does the real request go.
**Simple:** Before bringing a big group to a restaurant, you call ahead to ask if they accept groups; only after a yes do you all go.

### Simple request
**Meaning:** A cross-origin request using a safe method and only simple headers, which the browser sends directly without preflight. The response is still unreadable without CORS approval.
**Usage:** "A form POST is a simple request, which is exactly why CSRF works."
**Related:** CORS preflight, CSRF
**Plain:** A request to another website that uses only basic, safe-looking forms, so the browser sends it straight away without asking first. The page still can't read the reply without permission.
**Simple:** A normal sign-up form sends straight away to another site; the browser asks no permission first.

### Preflight cache
**Meaning:** The browser's `Access-Control-Max-Age` cache of preflight results per origin and credentials. Short values protect against change but cost a round trip each time.
**Usage:** "Raise `Access-Control-Max-Age` or the preflight cache expires between calls."
**Related:** CORS preflight, TTL caching
**Plain:** The browser remembers a server's earlier 'yes, you may' answer for a set time, so it doesn't repeat the permission check on every request. Short times mean more extra round trips.
**Simple:** A bouncer remembers your face for an hour, so you skip the ID check each time you step back in.

### Access-Control-Allow-Origin (ACAO)
**Meaning:** The CORS response header naming which origins may read the resource, or `*` for any. Wildcard with credentials is rejected by browsers.
**Usage:** "Echo the exact origin, `*` with credentials mode throws in the browser."
**Related:** CORS, credentials mode
**Plain:** A response label naming which websites may read this response, or a star for any site. Browsers refuse the star when logins or cookies are included.
**Simple:** A note on the door says 'Only Anna may read this.' Without her name listed, other visitors are turned away.

### Credentials mode (CORS credentials)
**Meaning:** Whether a fetch/XHR includes cookies and auth headers cross-origin, controlled by `credentials: 'include'`. The server must answer with a specific origin, not `*`.
**Usage:** "Set `credentials: 'include'` and allow that exact origin, or cookies never ride along."
**Related:** CORS, ACAO, cookie
**Plain:** A setting deciding whether a request to another website includes your cookies and login details. If it does, the server must name the exact allowed website, not 'anyone'.
**Simple:** You bring your membership card to a partner gym. They only accept it if your home gym is on their named list.

### XSS (Cross-Site Scripting)
**Meaning:** Injecting attacker script into a page that runs in a victim's browser with the site's origin and session. Output encoding and CSP are the defences.
**Usage:** "That comment field is an XSS, the script ran for every reader."
**Related:** stored XSS, reflected XSS, DOM XSS, CSP
**Plain:** An attack where someone sneaks their own code into a website, and it runs in other visitors' browsers as if the site wrote it. Safely displaying user text prevents it.
**Simple:** A prankster's comment on a forum secretly makes every reader's screen show a fake login box.

### Stored XSS (persistent XSS)
**Meaning:** XSS where the payload is saved (a comment, profile, product name) and executes for everyone who later views it. It is the most damaging form.
**Usage:** "Stored XSS in the display name fired for the whole admin team."
**Related:** XSS, output encoding, input validation
**Plain:** A cross-site scripting attack where the harmful code is saved on the site, such as in a comment, and runs for everyone who later views it. The most damaging kind.
**Simple:** A poisoned profile name triggers trouble for every person who opens that profile, day after day.

### Reflected XSS
**Meaning:** XSS where the payload arrives in the current request (a search term in the URL) and is reflected unencoded into the response. It needs a victim to click or be sent the link.
**Usage:** "The reflected XSS lives in the `q` parameter the error page echoes."
**Related:** XSS, output encoding
**Plain:** A cross-site scripting attack where the harmful code rides in the current request, like a search term in a link, and the page echoes it back unsafely. The victim must open that link.
**Simple:** A trick link puts strange text in a search box, and the results page shows it in a way that makes it run.

### DOM XSS (DOM-based XSS)
**Meaning:** XSS where the flaw is in client-side code: attacker-controlled data (hash, query, postMessage) flows into a dangerous sink like `innerHTML`. No server reflection is involved.
**Usage:** "The DOM XSS is the hash fragment written with `innerHTML`, fix the sink."
**Related:** XSS, innerHTML, source and sink
**Plain:** A cross-site scripting attack caused by the page's own browser code, which takes outside data, such as part of the link, and inserts it unsafely. The server isn't involved.
**Simple:** The page copies whatever comes after the # in a link straight into itself, so a crafted link changes what the page does.

### Source and sink (taint flow)
**Meaning:** In XSS analysis, the source is where attacker data enters and the sink is where it executes, such as `innerHTML`, `document.write`, or `eval`. Fixes break the flow at encoding or the sink.
**Usage:** "Trace it from the `location.hash` source to the `innerHTML` sink."
**Related:** DOM XSS, XSS, code review
**Plain:** Tracing unsafe data: the source is where outside data enters a page, and the sink is where it could run as code. Fixes break that path.
**Simple:** A leaky pipe: water enters at the tap and floods the floor at the end. Fix any point between to stop the flood.

### InnerHTML (unsafe sink)
**Meaning:** Assigning a string to `innerHTML` parses it as markup, including event-handler attributes that execute. The safe alternative is `textContent` or a sanitiser.
**Usage:** "Never put user text in `innerHTML`, use `textContent`."
**Related:** DOM XSS, sanitisation, textContent
**Plain:** Setting a page element's innerHTML to a text string makes the browser read it as page code, so hidden actions inside can run. Inserting it as plain text is the safe choice.
**Simple:** A sign printer that obeys any instructions written on the sign, instead of just printing the words.

### Sanitisation (HTML sanitisation)
**Meaning:** Parsing untrusted HTML and stripping dangerous tags, attributes, and URLs before insertion, as DOMPurify does. It is a defence with a maintenance cost, not a substitute for encoding.
**Usage:** "Sanitise the imported rich text, the payload hid in an `href`."
**Related:** XSS, innerHTML, trusted types
**Plain:** Cleaning untrusted page code by removing risky tags, attributes and links before inserting it. Helpful but needs upkeep, and it doesn't replace safely displaying text.
**Simple:** Airport security removes sharp items from your bag before you board, but lets the clothes through.

### Trusted Types
**Meaning:** A CSP feature requiring dangerous sinks like `innerHTML` to receive values produced by explicit policy functions. It turns string flows into audited transformations.
**Usage:** "Trusted Types enforces the sanitiser at the sink, bypasses throw."
**Related:** CSP, sanitisation, DOM XSS
**Plain:** A browser feature that forces risky insert points to accept only values made by approved cleaning functions. Plain text passed in directly is rejected.
**Simple:** A bank teller only accepts checks stamped by the approval desk; an unstamped check is refused at the window.

### CSRF (Cross-Site Request Forgery)
**Meaning:** Tricking a logged-in browser into issuing a state-changing request with its cookies; the server cannot tell it was forged. SameSite cookies and anti-CSRF tokens stop it.
**Usage:** "That GET-based delete is a CSRF waiting for a malicious link."
**Related:** SameSite, CSRF token, CORS, simple request
**Plain:** An attack that tricks your logged-in browser into sending an action to a site, carrying your cookies. The site can't tell you didn't mean it.
**Simple:** A sneaky link on another page silently tells your bank to send money, and your browser tags along your login.

### CSRF token (anti-CSRF token)
**Meaning:** An unpredictable per-session value required on state-changing requests and checked against the session. Cross-origin forms cannot know it, so the forgery fails.
**Usage:** "Require the CSRF token on every mutating form post."
**Related:** CSRF, session, synchroniser token pattern
**Plain:** A secret, hard-to-guess value the site gives your session and requires on every action that changes something. A forged request from another site doesn't know it, so it fails.
**Simple:** Your cloakroom ticket has a secret number. Someone pretending to be you without the ticket can't collect your coat.

### SameSite cookie
**Meaning:** The cookie attribute restricting whether a cookie is sent on cross-site requests: `Strict`, `Lax`, or `None`. It is the browser-enforced CSRF defence for cookies.
**Usage:** "`SameSite=Lax` blocks the cross-site POST cookie, the forged request arrives anonymous."
**Related:** cookie attributes, CSRF, Lax
**Plain:** A cookie setting that decides whether the browser sends the cookie when another site triggers the request: Strict, Lax or None. It's a built-in defense against forged requests.
**Simple:** You scan your gym card at the door yourself and get in. A stranger's website tries to use your card for you, and it is refused.

### SameSite=Lax
**Meaning:** The default-ish mode sending the cookie on top-level safe navigations but not on cross-site POSTs, subresources, or iframes. It breaks only cross-site POST return flows.
**Usage:** "`Lax` still allows the top-level GET redirect with the session cookie."
**Related:** SameSite, CSRF
**Plain:** A cookie setting that sends the cookie when you click a link to the site, but not when another site submits a form or loads hidden content.
**Simple:** You walk into your gym and get let in. But a form secretly sent from another site arrives without your membership card.

### SameSite=Strict
**Meaning:** The mode never sending the cookie on any cross-site request, including arriving from a link. It is the strongest and the most surprising to users.
**Usage:** "`Strict` logs users out when they follow a link from email, expect complaints."
**Related:** SameSite, session cookie
**Plain:** A cookie setting that never sends the cookie on requests started by another site, even clicking a link to it. Strongest protection, but it can surprise users.
**Simple:** You click a link from an email to your favorite store and find yourself logged out, even though you were signed in.

### SameSite=None
**Meaning:** The mode allowing the cookie everywhere cross-site, which requires `Secure`. It exists for legitimate cross-site embedding and reopens CSRF, so tokens are still needed.
**Usage:** "`None; Secure` for the embedded widget, plus a CSRF token on its actions."
**Related:** SameSite, Secure, CSRF token
**Plain:** A cookie setting that sends the cookie on all requests from other sites, but only over secure connections. Useful for embedded widgets, but forged-request protection is still needed.
**Simple:** A chat bubble from one company appears inside a shop's site and still remembers you, so it must double-check each action.

### HttpOnly cookie
**Meaning:** The flag making a cookie invisible to `document.cookie`, so XSS cannot read it. Session theft must then ride requests rather than steal the value.
**Usage:** "HttpOnly stopped the XSS stealing the session value, it could only ride along."
**Related:** cookie attributes, XSS, session cookie
**Plain:** A cookie flag that hides the cookie from the page's own code. Injected harmful code then can't copy the login cookie, though it can still trigger requests that carry it.
**Simple:** Your hotel key card works on the door, but nobody can read the code off it, even if they grab your bag.

### Secure cookie
**Meaning:** The flag restricting a cookie to HTTPS connections only. Without it, a network attacker can read or fixate the cookie over plaintext.
**Usage:** "Set `Secure` or the session cookie leaks on the HTTP redirect."
**Related:** cookie attributes, HTTPS, SameSite=None
**Plain:** A cookie flag that lets the browser send the cookie only over encrypted connections. Without it, someone watching the network could read or plant the cookie.
**Simple:** You only hand over your house key inside a locked room, never out on the street where anyone could see.

### Cookie attributes
**Meaning:** The directives on `Set-Cookie`: `Path`, `Domain`, `Max-Age`/`Expires`, `HttpOnly`, `Secure`, `SameSite`, `Partitioned`. Each has a security or scope effect.
**Usage:** "Audit the cookie attributes, two cookies were missing `HttpOnly`."
**Related:** HttpOnly, Secure, SameSite, cookie scope
**Plain:** The settings attached to a cookie when a server sets it, controlling where it's sent, how long it lasts, whether page code can read it, and whether other sites can trigger it.
**Simple:** A parking pass printed with rules: valid one month, this garage only, and only at the main entrance.

### Cookie scope (Domain/Path)
**Meaning:** The hosts and paths a cookie is sent to, widened by `Domain` and narrowed by `Path`. A broad `Domain` shares the cookie with every subdomain.
**Usage:** "The loose `Domain` sent the session cookie to the user-content subdomain."
**Related:** cookie attributes, subdomain takeover, origin
**Plain:** The websites and folders a cookie is sent to. A wider domain setting shares it with every subdomain (sites under the same main name), while a path narrows it.
**Simple:** A key that opens every flat in the building, not just yours, means any neighbor's door can use it.

### CSP (Content Security Policy)
**Meaning:** A response header or meta tag declaring allowed sources per resource type, blocking inline script and `eval` unless allowed. It is the browser's XSS blast-radius limiter.
**Usage:** "CSP in report-only first, watch the violations, then enforce."
**Related:** CSP directive, nonce, report-only
**Plain:** A response setting listing which places a page may load scripts, styles and other files from. It blocks unlisted code, limiting damage if harmful code sneaks in.
**Simple:** A school only lets in visitors whose names are on today's list; anyone else is stopped at the gate.

### CSP directive
**Meaning:** One `name sources` pair in a policy: `script-src`, `style-src`, `img-src`, `connect-src`, `frame-ancestors`, `base-uri`, `default-src` as fallback. Each controls one resource class.
**Usage:** "`frame-ancestors 'none'` is the directive that stops clickjacking."
**Related:** CSP, frame-ancestors, clickjacking
**Plain:** One rule inside a content security policy, naming allowed places for one kind of file, such as scripts, images or styles. A default rule covers types left unlisted.
**Simple:** A guest list with separate sections: who may bring food, who may bring music, who may bring decorations.

### CSP nonce
**Meaning:** A per-response random value, `nonce-...`, whitelisted in `script-src` so specific inline scripts run while others are blocked. It must be fresh per response.
**Usage:** "Nonce the inline bootstrap script, a static nonce is no nonce."
**Related:** CSP, inline script, hash source
**Plain:** A fresh random code made for each page load. Only inline scripts marked with that exact code may run; all others are blocked.
**Simple:** Each night the club picks a new password. Only performers who know tonight's word get on stage.

### CSP hash source
**Meaning:** A `sha256-...` whitelist entry naming the exact bytes of an allowed inline script or style. Any change to the block breaks it, which is the point.
**Usage:** "The CSP hash broke when the template added a trailing space."
**Related:** CSP, nonce, inline script
**Plain:** An allow-list entry holding a fingerprint of one exact inline script or style. If even one character of it changes, the fingerprint no longer matches and it is blocked.
**Simple:** A guard allows in only the person matching an exact photo. A new haircut means the photo no longer matches.

### Report-only mode (CSP report-only)
**Meaning:** The `Content-Security-Policy-Report-Only` variant that logs violations without blocking, used to tune a policy before enforcing it. Reports go to `report-uri`/`report-to`.
**Usage:** "Run report-only for a week, the violations list is the rollout plan."
**Related:** CSP, violation report
**Plain:** A trial mode for a content security policy that records what would have been blocked without actually blocking it, so the rules can be tuned before enforcing them.
**Simple:** A new parking rule starts with warning notes on windshields instead of fines, so the city learns what breaks.

### Mixed content
**Meaning:** An HTTPS page loading HTTP subresources, which browsers block for active content and upgrade or warn for passive. It usually means a forgotten hardcoded `http://` URL.
**Usage:** "The blocked script is mixed content, the CDN URL was still http."
**Related:** HTTPS, CSP, upgrade-insecure-requests
**Plain:** A secure (https) page that loads some files over plain insecure http. Browsers block the risky ones, like scripts, and upgrade or warn about others, like images.
**Simple:** A sealed envelope holding one open postcard; anyone along the way can read or swap that postcard.

### Upgrade-insecure-requests
**Meaning:** A CSP directive telling the browser to rewrite HTTP subresource requests to HTTPS automatically. It repairs mixed content without editing markup.
**Usage:** "`upgrade-insecure-requests` rescued the legacy pages' images."
**Related:** mixed content, CSP, HTTPS
**Plain:** A content security policy rule telling the browser to automatically load insecure http files over secure https instead. It fixes mixed content without editing the page.
**Simple:** A mail room quietly moves every postcard into a sealed envelope before sending it on.

### Clickjacking (UI redressing)
**Meaning:** Embedding a page in a transparent iframe over attacker UI so clicks land on the victim site's buttons. `frame-ancestors` and `X-Frame-Options` are the defences.
**Usage:** "Clickjacking on the settings page, the invisible frame stole the confirm click."
**Related:** frame-ancestors, X-Frame-Options, UI redress
**Plain:** An attack that places a real site in an invisible frame over a fake page, so your clicks on the fake button actually press the real site's button.
**Simple:** You tap a 'Win a prize' button, but an invisible layer above it was really your bank's 'Send money' button.

### X-Frame-Options
**Meaning:** The legacy header (`DENY`/`SAMEORIGIN`) forbidding framing by other origins. Modern CSP `frame-ancestors` supersedes it, but both are often sent.
**Usage:** "Send both `X-Frame-Options` and `frame-ancestors` for old browsers."
**Related:** clickjacking, frame-ancestors, CSP directive
**Plain:** An older response setting that forbids other websites from showing this page inside a frame, either always or except on the same site. Newer rules replace it, but both are often sent.
**Simple:** A painting labeled 'not for display in other galleries' can't be hung anywhere but its home museum.

### Frame-ancestors
**Meaning:** The CSP directive listing origins allowed to embed this page in a frame, click, or object. `'none'` and `'self'` are the common values.
**Usage:** "`frame-ancestors 'self'` ended the clickjacking reports."
**Related:** CSP directive, clickjacking, X-Frame-Options
**Plain:** A content security policy rule listing which websites may show this page inside a frame. Common values allow no site or only the page's own site.
**Simple:** A band lets only its own venue put its show on the big screen; other venues get a blank screen.

### DOM clobbering
**Meaning:** An attack where attacker-controlled markup defines globals (a named form or element becomes `window.name`), corrupting code that references bare globals. Scoping and sanitisation prevent it.
**Usage:** "DOM clobbering turned `window.config` into a form node and crashed the bundle."
**Related:** XSS, named properties, sanitisation
**Plain:** An attack where injected page markup creates elements whose names overwrite global names the page's code relies on, quietly changing what that code does. Careful naming and cleaning prevent it.
**Simple:** Someone sticks a fake label named 'Exit' on a closet door, and people following the 'Exit' signs walk into the closet.

### postMessage origin validation
**Meaning:** Checking `event.origin` (and usually `event.source`) in a `message` listener before acting, because any origin can post. Skipping it accepts commands from arbitrary sites.
**Usage:** "Validate `event.origin` in the postMessage handler or any site can drive the widget."
**Related:** postMessage, cross-origin, XSS
**Plain:** When a page receives a message from another window, it checks which website sent it before acting, because any site can send messages. Skipping the check lets any site give orders.
**Simple:** Before following a note slipped under your door, you check the sender's name, since anyone in town can slip notes.

### postMessage targetOrigin
**Meaning:** The second argument to `postMessage` naming the only origin allowed to receive the message. `'*'` broadcasts it to whoever owns the window next.
**Usage:** "Pass the exact `targetOrigin`, `'*'` leaks the payload to the next occupant of the frame."
**Related:** postMessage, origin validation, data leak
**Plain:** When a page sends a message to another window, it names the one website allowed to receive it. Using a star sends it to whatever site happens to be in that window.
**Simple:** You address a letter to a specific person, not 'whoever lives here now', since the house may have new owners.

### Window opener (window.opener)
**Meaning:** The reference a new tab/window holds to its opener, letting `window.opener.location` navigate the original tab. `rel="noopener"` severs it.
**Usage:** "Reverse tabnabbing rode `window.opener`, add `rel=noreferrer noopener`."
**Related:** tabnabbing, rel=noopener, cross-origin navigation
**Plain:** A link from a newly opened tab back to the tab that opened it, which lets the new tab send the original tab to a different address. A 'noopener' setting on the link cuts it.
**Simple:** A guest you let in keeps a remote for your TV and can change your channel while you're away.

### Tabnabbing
**Meaning:** A malicious opened page navigating its opener tab to a phishing copy when the user looks away. `noopener` on the link removes the handle.
**Usage:** "Give every `target=_blank` link `rel=noopener` against tabnabbing."
**Related:** window opener, phishing
**Plain:** A harmful page, opened from a link, secretly swaps the original tab for a fake copy, like a fake login page, while you're looking elsewhere. A 'noopener' setting on links prevents it.
**Simple:** You return to your email tab, but it now shows a look-alike login page asking for your password.

### Referrer-Policy
**Meaning:** The header controlling how much of the URL is sent in the `Referer` header: `no-referrer`, `same-origin`, `strict-origin-when-cross-origin`. It stops URL tokens leaking to third parties.
**Usage:** "The reset token leaked via Referer to the ad network, set `strict-origin`."
**Related:** security headers, Referer leakage
**Plain:** A response setting controlling how much of the current page's address is shared with the next site you visit or load from. It stops private bits of addresses leaking to outsiders.
**Simple:** When a store calls a delivery company, it mentions only the store's name, not your full order details.

### Cross-origin isolation
**Meaning:** A page opted into a dedicated origin and no shared memory (`SharedArrayBuffer`) via COOP and COEP headers. It closes Spectre-class side channels from cross-origin content.
**Usage:** "Cross-origin isolation via COOP/COEP unlocked `SharedArrayBuffer` for the editor."
**Related:** COOP, COEP, Spectre, SharedArrayBuffer
**Plain:** A page opts into a protected mode, using two response settings, that keeps other sites' windows and files apart from it. This unlocks powerful features while blocking certain sneaky data leaks.
**Simple:** A lab worker enters a sealed clean room; nothing from outside comes in unless approved, so sensitive tests can run safely.

### COOP (Cross-Origin-Opener-Policy)
**Meaning:** The header severing `window.opener` relationships and, with `same-origin`, enabling cross-origin isolation. It also blocks popup-based token flows that need opener access.
**Usage:** "COOP `same-origin` broke the popup that read its opener, restructure the flow."
**Related:** cross-origin isolation, window opener
**Plain:** A response setting that cuts the link between this page and windows it opens or was opened by. Its strictest setting helps enable isolation, but breaks pop-up logins that need that link.
**Simple:** A bridge between two houses is removed. Safer, but neighbors can no longer pass notes across.

### COEP (Cross-Origin-Embedder-Policy)
**Meaning:** The header declaring a page will embed only cross-origin resources that opt in with CORP or CORS. Combined with COOP it grants cross-origin isolation.
**Usage:** "COEP `require-corp` blocked the un-CORP'd font CDN until we added headers."
**Related:** cross-origin isolation, CORP, CORS
**Plain:** A response setting where a page promises to load files from other sites only if those files explicitly agree to it. Together with the opener setting, it enables isolation.
**Simple:** A party host only allows guests who brought a signed RSVP; anyone without one is turned away at the door.

### CORP (Cross-Origin-Resource-Policy)
**Meaning:** The header a resource sends (`same-origin`, `same-site`, `cross-origin`) declaring who may embed it. It is the opt-in COEP pages require.
**Usage:** "The image CDN needed CORP `cross-origin` for the isolated dashboard."
**Related:** COEP, CORS, cross-origin isolation
**Plain:** A setting a file sends to say who may embed it: the same website, the same wider site, or anyone. Isolated pages require it from files they load.
**Simple:** A photo marked 'family only' can be hung in family homes, while one marked 'anyone' can go in any gallery.

### Permissions-Policy (Feature-Policy)
**Meaning:** The header delegating or denying powerful browser features per origin: camera, microphone, geolocation, payment. It is an allowlist for capabilities, not content.
**Usage:** "Permissions-Policy disables camera on the marketing pages entirely."
**Related:** security headers, capability delegation
**Plain:** A response setting that lets a site allow or deny powerful browser features, like camera, microphone, location or payments, for itself and embedded pages from other sites.
**Simple:** A parent lets the babysitter use the TV but not the car, and each visiting friend gets no keys at all.

### Subresource Integrity (SRI)
**Meaning:** The `integrity` attribute pinning a script or stylesheet to a hash, so a compromised CDN cannot serve altered code. Mismatches block the resource.
**Usage:** "SRI hash mismatch blocked the CDN script after the silent update."
**Related:** integrity hash, CDN, supply chain
**Plain:** A page attribute that pins a script or style file to a fingerprint of its expected contents. If the file served doesn't match, perhaps tampered with, the browser refuses it.
**Simple:** A delivery comes with a seal number. If the box's seal doesn't match the receipt, you refuse the package.

### Third-party script risk
**Meaning:** The exposure from embedded tags and widgets: they run with first-party origin privileges and can read the page, leak data, or be compromised. Audits and CSP are the controls.
**Usage:** "That chat widget reads every keystroke on checkout, third-party script risk is real."
**Related:** CSP, supply chain, tag manager
**Plain:** Scripts and widgets from other companies run with the same powers as the site's own code, so they can read the page, leak data or be hacked. Reviews and loading rules limit this.
**Simple:** You let a contractor into your house to fix the sink, and they can also open every drawer.

### XS-Leak / cross-site leak
**Meaning:** Inferring cross-origin state (logged in, a record exists) from timing, resource-load, or status side channels. Resource isolation and uniform responses reduce the signal.
**Usage:** "The image load timing was an XS-Leak on whether the invoice existed."
**Related:** same-origin policy, timing attack, cross-origin isolation
**Plain:** A site guesses private facts about you on another site, like whether you're logged in, by watching side clues such as load times or error responses, without reading it directly.
**Simple:** Watching how long a friend pauses before answering 'Is anyone home?' tells you the answer without being told.

### Spectre (browser mitigations)
**Meaning:** Speculative-execution side channels made the browser remove shared memory and tighten cross-origin timers. Site isolation is the structural mitigation.
**Usage:** "Spectre is why `SharedArrayBuffer` needs cross-origin isolation now."
**Related:** cross-origin isolation, site isolation, side channel
**Plain:** A processor flaw let code sneakily infer data it shouldn't see by timing tricks. Browsers responded by removing shared memory, blurring precise timers, and separating sites into different processes.
**Simple:** After learning thieves listened through walls, the hotel moved guests into separate buildings and stopped clocks from ticking loudly.

### Site isolation
**Meaning:** The browser architecture placing different sites in different processes, so a compromised renderer cannot read another site's memory. It is why cross-origin iframes are heavyweight.
**Usage:** "Site isolation means the ad iframe cannot touch the page's process at all."
**Related:** Spectre, cross-origin, process model
**Plain:** The browser runs each website in its own separate process (a walled-off running program), so a broken or hacked page can't read another site's memory. This makes embedding other sites costlier.
**Simple:** Each bank customer gets a private booth with solid walls, so nobody overhears the next conversation.

### Fetch metadata (Sec-Fetch-*)
**Meaning:** Request headers (`Sec-Fetch-Site`, `-Mode`, `-Dest`) telling the server how the browser initiated the request, used for CSRF and resource-policy checks. They are forbidden headers scripts cannot forge.
**Usage:** "Reject state-changing requests whose `Sec-Fetch-Site` is cross-site."
**Related:** CSRF, security headers, request forgery
**Plain:** Extra labels the browser adds to each request saying where it came from and how it started. Page scripts can't fake them, so servers use them to spot forged requests.
**Simple:** Every letter at the post office gets an official stamp showing which town sent it, and senders can't print that stamp themselves.

### CORS (credentialed mode) / simple vs non-simple
**Meaning:** The split between requests the browser sends without asking (simple) and those it preflights (non-simple). State-changing simple requests are the CSRF surface.
**Usage:** "Form posts are simple requests, that is why CSRF tokens exist."
**Related:** simple request, CORS preflight, CSRF
**Plain:** Requests to another website are split into ones the browser sends straight away (simple) and ones it checks permission for first (non-simple). Simple requests that change things are where forged-request attacks happen.
**Simple:** A shop accepts a plain postcard order without calling you, so a prankster can mail one in your name.

### cookie (HTTP cookie)
**Meaning:** A small name/value item a server asks the browser to store via the Set-Cookie header, which the browser then sends back on matching requests. Cookies carry sessions, preferences and tracking IDs and are scoped by domain, path and attributes.
**Usage:** "The session cookie isn't sent because its domain doesn't match the subdomain."
**Related:** Cookie attributes, Header: Cookie, cookie-based authentication (session authentication), third-party cookie
**Plain:** A small piece of information a website saves in your browser, such as that you're signed in, and gets back on later visits.
**Simple:** Like a coat-check ticket: you keep it, and showing it later lets them recognise what's yours.

### third-party cookie
**Meaning:** A cookie set by a domain other than the site in the address bar, typically by embedded ads, analytics or widgets, which allows tracking across sites. Several browsers block them by default and others restrict or partition them.
**Usage:** "The embedded login breaks in Safari because it relies on a third-party cookie."
**Related:** cookie (HTTP cookie), SameSite cookie, Cookie attributes, cross-site tracking
**Plain:** A small note saved in your browser by a company other than the website you are visiting, often used to follow you across different sites.
**Simple:** Like a shop letting another company slip a tracking card into your bag that every other shop can read.

### rel="noopener" / rel="noreferrer"
**Meaning:** Link attributes for target="_blank" links: noopener stops the new page from getting window.opener and redirecting the original tab (reverse tabnabbing); noreferrer also omits the Referer header. Modern browsers apply noopener by default for _blank links.
**Usage:** "Add noreferrer to outbound links so partner sites don't see our internal URLs."
**Related:** Same-origin policy (SOP), Header: Referer, Referrer-Policy
**Plain:** Settings on a link that stop the newly opened page from secretly changing the page you came from, and optionally hide which page sent you.
**Simple:** Like handing a visitor a map to another shop without giving them a key to your own back door.

### sandboxed iframe (sandbox attribute)
**Meaning:** An iframe with the sandbox attribute, which applies strict restrictions by default, blocking scripts, forms, popups, top-level navigation and same-origin access, then re-enables selected ones with tokens like allow-scripts. Combining allow-scripts and allow-same-origin on same-origin content defeats it.
**Usage:** "Render user HTML in a sandboxed iframe with allow-scripts only, on a separate origin."
**Related:** iframe (inline frame), Same-origin policy (SOP), CSP (Content Security Policy)
**Plain:** A way to show content from someone else inside a web page while locking it in a box where it cannot do much harm.
**Simple:** Like letting a guest's child play in a playpen instead of loose in the house.

### CHIPS (partitioned cookies)
**Meaning:** Cookies Having Independent Partitioned State: cookies set with the Partitioned attribute are stored separately for each top-level site, so an embedded third-party service keeps state per site but cannot track users across sites.
**Usage:** "The embedded chat widget needs Partitioned on its cookie, since Safari and Firefox block unpartitioned third-party cookies."
**Related:** cookie (HTTP cookie), third-party cookie, SameSite=None
**Plain:** A kind of browser cookie that an embedded service can use on one website, but which is kept separate on every other website, so it cannot follow you around.
**Simple:** Like a café loyalty card that only works at one branch, so no branch knows where else you go.

### HTML Sanitizer API (setHTML)
**Meaning:** A browser API for inserting untrusted HTML with elements and attributes that could run scripts removed. Element.setHTML() is meant as a safer replacement for innerHTML; support still differs between browsers, so check it or keep a library fallback.
**Usage:** "Use setHTML for the comment preview and fall back to the sanitizer library."
**Related:** InnerHTML, HTML sanitisation, XSS, Trusted Types
**Plain:** A built-in browser tool that cleans foreign page content before showing it.
**Simple:** A sieve that lets the soup through but keeps back the bones.

### browser fingerprinting (device fingerprinting)
**Meaning:** Recognizing a browser by combining traits such as fonts, screen size, graphics output and settings, without storing anything on the device. It serves tracking as well as fraud detection, and privacy rules can still require consent.
**Usage:** "Clearing cookies doesn't help, the fraud vendor uses browser fingerprinting."
**Related:** third-party cookie, user-agent sniffing, bot detection, cookie consent
**Plain:** Recognising your device from its many small settings instead of a stored file.
**Simple:** Knowing a neighbour by their walk, coat and dog without asking their name.

### Reporting API (Reporting-Endpoints)
**Meaning:** A browser mechanism that sends reports about CSP violations, deprecated features, crashes and similar problems to an endpoint the site names in a header. It shows what breaks for real visitors.
**Usage:** "Point the Reporting API at our collector before we enforce the new CSP."
**Related:** CSP, report-only mode, RUM, HTTP header
**Plain:** A way for browsers to tell a site's owner about problems visitors run into.
**Simple:** Guests' complaint cards that land on the manager's desk by themselves.

### __Host- prefix (cookie prefixes)
**Meaning:** A name prefix that makes the browser accept a cookie only if it is Secure, has Path=/ and sets no Domain attribute. It stops subdomains from planting or overwriting that cookie; __Secure- is the weaker variant.
**Usage:** "Rename the session cookie to __Host-session so a subdomain can't overwrite it."
**Related:** Secure cookie, cookie scope, session fixation, SameSite cookie
**Plain:** A special beginning of a cookie's name that makes the browser apply strict rules to it.
**Simple:** A registered letter: the post office refuses it unless every rule is met.

### No 'Access-Control-Allow-Origin' header is present
**Meaning:** A console error saying the browser blocked your script from reading a response from another origin, because the server didn't send a header permitting your site. The fix belongs on that server, or behind your own backend, not in frontend headers.
**Usage:** "No Access-Control-Allow-Origin header, add our domain to the API's CORS config."
**Related:** CORS, preflight request, same-origin policy, CORS proxy
**Plain:** The browser won't let your page read data from another website unless that website says it's allowed.
**Simple:** A librarian won't hand you another member's file unless that member has signed a note allowing it.

### Refused to load because it violates the Content Security Policy
**Meaning:** A console error naming a script, style or other resource the browser blocked because the page's Content Security Policy doesn't allow its source. Check which directive is named, then add the exact source, a nonce or a hash.
**Usage:** "The analytics script is refused by CSP, add its host to script-src."
**Related:** Content Security Policy, nonce, strict-dynamic, report-only mode
**Plain:** The website told the browser which sources it trusts, and something from elsewhere was turned away.
**Simple:** A party with a guest list: someone not on it is stopped at the door, even if you meant to invite them.

### unsafe-inline and unsafe-eval
**Meaning:** Content Security Policy keywords that relax protection. unsafe-inline allows inline scripts or styles, including injected ones; unsafe-eval allows turning strings into code. Prefer nonces or hashes and remove code that needs eval.
**Usage:** "With unsafe-inline in script-src, the CSP barely stops any XSS."
**Related:** Content Security Policy, XSS, nonce, eval()
**Plain:** Two settings that loosen a website's safety rules. They make things work easily but let attackers' code run more easily too.
**Simple:** Telling a guard to accept any note found inside the building, including one an intruder just wrote.

### strict-dynamic
**Meaning:** A Content Security Policy keyword that extends the trust of a script allowed by nonce or hash to the scripts it creates. Browsers that support it then ignore host allowlists, which suits apps with loaders that add scripts dynamically.
**Usage:** "Use a per-request nonce with strict-dynamic instead of maintaining that long host list."
**Related:** Content Security Policy, nonce, script-src, XSS
**Plain:** A trusted script may bring in further scripts, and the browser accepts them without listing every address.
**Simple:** A verified contractor may bring their own crew inside without each person being on the list.

### eval()
**Meaning:** A JavaScript function that executes a string as code. With user-controlled text it opens the door to script injection, it hinders optimization and strict CSPs block it. Use JSON.parse for data and plain object lookups for choosing behavior.
**Usage:** "Don't eval the response, it's JSON, just parse it."
**Related:** XSS, Content Security Policy, JSON.parse, code injection
**Plain:** A command that runs whatever text it is given as if it were program code, which is dangerous with text from strangers.
**Simple:** A robot that does whatever is written on any note handed to it.

### secure context
**Meaning:** A page delivered in a way the browser trusts, mainly HTTPS or localhost. Powerful features such as service workers, geolocation, camera access and the Web Crypto subtle API only work there.
**Usage:** "The clipboard call fails on the phone because the LAN IP over http isn't a secure context."
**Related:** HTTPS, localhost, service worker, mixed content
**Plain:** Some browser abilities only work on websites with an encrypted connection, or on your own computer while developing.
**Simple:** A bank only discusses your account in a private room, not shouted across the street.

### Not secure warning
**Meaning:** The browser's address bar label for pages loaded over plain HTTP, or with certain certificate and content problems. Serve the site over HTTPS with a valid certificate and redirect HTTP traffic.
**Usage:** "The new domain shows Not secure, the certificate hasn't been issued yet."
**Related:** HTTPS, TLS certificate, HSTS, mixed content
**Plain:** The browser is warning that what you type on this page could be read or changed on the way.
**Simple:** Sending a postcard instead of a sealed letter: anyone handling it can read it.

### browser sandbox
**Meaning:** The restrictions that keep web page code away from your computer. Scripts can't read arbitrary files, run programs or touch other sites' data; access to cameras, files or location goes through browser APIs and user permission.
**Usage:** "A web app can't just scan the disk, the sandbox only gives you files the user picks."
**Related:** same-origin policy, site isolation, permissions, File System Access API
**Plain:** Websites run in a fenced area, so visiting one doesn't give it control of your computer.
**Simple:** A children's sandbox: they can build anything inside it, but the sand doesn't belong in the living room.

### DOMPurify
**Meaning:** A JavaScript library that removes dangerous elements and attributes from untrusted HTML before it is inserted into the page, protecting against cross-site scripting. Sanitize right before use and keep the library updated.
**Usage:** "Run the comment HTML through DOMPurify before it goes into innerHTML."
**Related:** XSS, sanitization, innerHTML, Trusted Types
**Plain:** A cleaning tool for text with formatting that users submit, which strips out anything that could run as harmful code.
**Simple:** Airport security for a suitcase: the clothes pass through, the dangerous items are taken out.

### iframe embedding policy (allow attribute)
**Meaning:** The allow attribute on an iframe grants the embedded page specific features such as camera, microphone, fullscreen or payment. It works together with the Permissions-Policy header, and the sandbox attribute can restrict the frame further.
**Usage:** "The video call widget can't use the mic until you add it to the iframe's allow list."
**Related:** iframe, Permissions-Policy, sandbox attribute, cross-origin
**Plain:** A website that shows another page inside it decides which abilities, like using the camera, that inner page gets.
**Simple:** A host tells a visiting repair person which rooms they may enter and which tools they may use.

### public suffix list (eTLD+1, same-site)
**Meaning:** A community-maintained list of endings under which different owners register names, such as co.uk or github.io. Browsers use it to find a site, the suffix plus one label (eTLD+1), which governs cookie limits and same-site rules.
**Usage:** "You can't set a cookie for all of github.io, it's on the public suffix list."
**Related:** same-site, SameSite cookie, cookie domain, origin
**Plain:** A list that helps browsers tell where one owner's web addresses end and another's begin.
**Simple:** Apartments sharing a street address belong to different people, so the mail rules treat each apartment separately.

### subdomain takeover
**Meaning:** A DNS record still points a subdomain to a hosting service where the resource was deleted, so someone else can claim it and serve content under your name. Audit DNS records and remove them before deleting the service.
**Usage:** "The old campaign CNAME still points to a removed app, delete it before someone claims it."
**Related:** CNAME record, dangling DNS, cookie domain, phishing
**Plain:** A forgotten web address of yours still points to an empty spot that a stranger could move into.
**Simple:** Your old sign still directs visitors to a rented stall you gave up, and someone else now rents it.

### Storage Access API
**Meaning:** A browser API that lets an embedded third-party iframe ask to use its own cookies when they're blocked by default, through document.requestStorageAccess. Browsers may require a user click and prior visits, and can show a permission prompt.
**Usage:** "The embedded player thinks you're logged out, call requestStorageAccess on click."
**Related:** third-party cookies, iframe, tracking prevention, CHIPS
**Plain:** A way for a service shown inside another website to ask permission to recognize you there.
**Simple:** A visiting doctor asks before opening your file from their own practice while at another clinic.

### tracking prevention (ITP, Total Cookie Protection)
**Meaning:** Browser features that limit following users across sites, such as Safari's Intelligent Tracking Prevention and Firefox's Total Cookie Protection. They block or partition third-party cookies and may shorten some storage lifetimes, which can break embeds and logins.
**Usage:** "Login in the iframe works in Chrome but not Safari, that's tracking prevention."
**Related:** third-party cookies, cookie partitioning, Storage Access API, privacy
**Plain:** Browsers stop companies from following you from website to website, which sometimes also breaks features that relied on it.
**Simple:** Giving each shop its own separate loyalty card, so they can't compare where else you've been.

### Private Network Access (local network access)
**Meaning:** Browser restrictions on public websites sending requests to devices on your home or office network or to your own computer, such as routers and printers. Chrome's current version, Local Network Access, asks the user for permission. It replaced the earlier Private Network Access plan, in which the device itself had to approve by CORS preflight.
**Usage:** "Our hosted dashboard can't reach the device on the LAN anymore, the browser wants permission."
**Related:** CORS, private IP address, CSRF, permissions
**Plain:** Browsers keep internet websites from quietly talking to gadgets in your home.
**Simple:** A delivery driver can ring the front door but can't wander through to your appliances without being let in.

### malicious browser extension
**Meaning:** An add-on that abuses its permissions to read page content, steal session cookies, inject ads or change what you submit. It may have turned bad after an update. Sites can't fully defend against it; users should limit and review extensions.
**Usage:** "That injected banner isn't ours, check the customer's extensions."
**Related:** extension permissions, session hijacking, script injection, content script
**Plain:** A small browser add-on that secretly spies on or alters the websites you visit.
**Simple:** A helper you let into your house to water plants who also reads your mail.

### Magecart attack (web skimming)
**Meaning:** Malicious JavaScript planted on a shop, often through a compromised third-party script, that copies card and personal data from checkout forms. Defenses include strict CSP, subresource integrity, script inventories, monitoring changes and hosted payment fields.
**Usage:** "An unknown domain appears in the checkout requests, treat it as possible skimming."
**Related:** XSS, subresource integrity, Content Security Policy, PCI DSS
**Plain:** Criminals sneak code into an online shop that copies your card details while you type them.
**Simple:** A hidden camera over the payment terminal that records card numbers while the shop carries on as normal.

### security.txt
**Meaning:** A text file at /.well-known/security.txt that tells security researchers how to report vulnerabilities, with contact details, an expiry date and optional policy links. It is defined in RFC 9116.
**Usage:** "Add a security.txt so the next person who finds a bug doesn't have to guess who to email."
**Related:** responsible disclosure, well-known URI, vulnerability report, bug bounty
**Plain:** A small file on a website saying whom to tell if you find a security problem.
**Simple:** A sign by the door: "Found a broken window? Call this number."

### secrets in frontend code (exposed API key)
**Meaning:** Private keys or passwords included in JavaScript or config sent to browsers, where anyone can read them, even minified. Keep secrets on the server and proxy the calls; a key that has leaked must be revoked, not just removed.
**Usage:** "The admin key is in the bundle, rotate it now and move the call server-side."
**Related:** environment variables, API key, secret rotation, backend for frontend
**Plain:** Anything a website sends to your browser can be looked at, so passwords for services must never be in it.
**Simple:** Taping the safe's code inside a brochure you hand to every visitor.

### client-side validation isn't security
**Meaning:** Checks in the browser, such as required fields or price limits, only help honest users. Anyone can change the page or send requests directly, so the server has to validate every value and permission again.
**Usage:** "The discount limit is only in the form, someone can just send 100 percent to the API."
**Related:** request validation, server-side validation, access control, parameter tampering
**Plain:** Rules checked only on your own screen can be skipped, so the website's server must check them too.
**Simple:** A "please pay here" sign works for honest shoppers, but the shop still needs a cashier who checks.
