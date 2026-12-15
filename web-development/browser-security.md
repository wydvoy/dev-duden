# Browser Security

Same-origin policy, XSS, CSRF, CORS, CSP, clickjacking, cookies and embedding attacks in the browser.

### Same-origin policy (SOP)
**Meaning:** The browser rule that scripts from one origin cannot read another origin's DOM, storage, or non-simple responses. It is the foundation every other browser control builds on.
**Usage:** "The iframe's DOM is off-limits under the same-origin policy, we talk over postMessage."
**Related:** origin, CORS, cross-origin isolation

### Cross-origin
**Meaning:** Any request, resource, or document whose origin differs from the page's, in scheme, host, or port. Cross-origin by default means no read access.
**Usage:** "The API is cross-origin, so CORS headers decide what the page may read."
**Related:** origin, CORS, same-origin policy

### CORS (Cross-Origin Resource Sharing)
**Meaning:** The header mechanism (`Access-Control-Allow-Origin` and friends) by which a server opts in to cross-origin reads. Without it the response is blocked from script even though the request happened.
**Usage:** "The request succeeded but CORS blocked the read, the allow-origin header is missing."
**Related:** preflight, same-origin policy, origin

### CORS preflight
**Meaning:** The automatic `OPTIONS` request the browser sends before a non-simple cross-origin request, asking permission with `Access-Control-Request-*` headers. Simple requests skip it.
**Usage:** "Custom headers trigger a preflight, cache it or every call pays two round trips."
**Related:** CORS, simple request, preflight cache

### Simple request
**Meaning:** A cross-origin request using a safe method and only simple headers, which the browser sends directly without preflight. The response is still unreadable without CORS approval.
**Usage:** "A form POST is a simple request, which is exactly why CSRF works."
**Related:** CORS preflight, CSRF

### Preflight cache
**Meaning:** The browser's `Access-Control-Max-Age` cache of preflight results per origin and credentials. Short values protect against change but cost a round trip each time.
**Usage:** "Raise `Access-Control-Max-Age` or the preflight cache expires between calls."
**Related:** CORS preflight, TTL caching

### Access-Control-Allow-Origin (ACAO)
**Meaning:** The CORS response header naming which origins may read the resource, or `*` for any. Wildcard with credentials is rejected by browsers.
**Usage:** "Echo the exact origin, `*` with credentials mode throws in the browser."
**Related:** CORS, credentials mode

### Credentials mode (CORS credentials)
**Meaning:** Whether a fetch/XHR includes cookies and auth headers cross-origin, controlled by `credentials: 'include'`. The server must answer with a specific origin, not `*`.
**Usage:** "Set `credentials: 'include'` and allow that exact origin, or cookies never ride along."
**Related:** CORS, ACAO, cookie

### XSS (Cross-Site Scripting)
**Meaning:** Injecting attacker script into a page that runs in a victim's browser with the site's origin and session. Output encoding and CSP are the defences.
**Usage:** "That comment field is an XSS, the script ran for every reader."
**Related:** stored XSS, reflected XSS, DOM XSS, CSP

### Stored XSS (persistent XSS)
**Meaning:** XSS where the payload is saved (a comment, profile, product name) and executes for everyone who later views it. It is the most damaging form.
**Usage:** "Stored XSS in the display name fired for the whole admin team."
**Related:** XSS, output encoding, input validation

### Reflected XSS
**Meaning:** XSS where the payload arrives in the current request (a search term in the URL) and is reflected unencoded into the response. It needs a victim to click or be sent the link.
**Usage:** "The reflected XSS lives in the `q` parameter the error page echoes."
**Related:** XSS, output encoding

### DOM XSS (DOM-based XSS)
**Meaning:** XSS where the flaw is in client-side code: attacker-controlled data (hash, query, postMessage) flows into a dangerous sink like `innerHTML`. No server reflection is involved.
**Usage:** "The DOM XSS is the hash fragment written with `innerHTML`, fix the sink."
**Related:** XSS, innerHTML, source and sink

### Source and sink (taint flow)
**Meaning:** In XSS analysis, the source is where attacker data enters and the sink is where it executes, such as `innerHTML`, `document.write`, or `eval`. Fixes break the flow at encoding or the sink.
**Usage:** "Trace it from the `location.hash` source to the `innerHTML` sink."
**Related:** DOM XSS, XSS, code review

### InnerHTML (unsafe sink)
**Meaning:** Assigning a string to `innerHTML` parses it as markup, including event-handler attributes that execute. The safe alternative is `textContent` or a sanitiser.
**Usage:** "Never put user text in `innerHTML`, use `textContent`."
**Related:** DOM XSS, sanitisation, textContent

### Sanitisation (HTML sanitisation)
**Meaning:** Parsing untrusted HTML and stripping dangerous tags, attributes, and URLs before insertion, as DOMPurify does. It is a defence with a maintenance cost, not a substitute for encoding.
**Usage:** "Sanitise the imported rich text, the payload hid in an `href`."
**Related:** XSS, innerHTML, trusted types

### Trusted Types
**Meaning:** A CSP feature requiring dangerous sinks like `innerHTML` to receive values produced by explicit policy functions. It turns string flows into audited transformations.
**Usage:** "Trusted Types enforces the sanitiser at the sink, bypasses throw."
**Related:** CSP, sanitisation, DOM XSS

### CSRF (Cross-Site Request Forgery)
**Meaning:** Tricking a logged-in browser into issuing a state-changing request with its cookies; the server cannot tell it was forged. SameSite cookies and anti-CSRF tokens stop it.
**Usage:** "That GET-based delete is a CSRF waiting for a malicious link."
**Related:** SameSite, CSRF token, CORS, simple request

### CSRF token (anti-CSRF token)
**Meaning:** An unpredictable per-session value required on state-changing requests and checked against the session. Cross-origin forms cannot know it, so the forgery fails.
**Usage:** "Require the CSRF token on every mutating form post."
**Related:** CSRF, session, synchroniser token pattern

### SameSite cookie
**Meaning:** The cookie attribute restricting whether a cookie is sent on cross-site requests: `Strict`, `Lax`, or `None`. It is the browser-enforced CSRF defence for cookies.
**Usage:** "`SameSite=Lax` blocks the cross-site POST cookie, the forged request arrives anonymous."
**Related:** cookie attributes, CSRF, Lax

### SameSite=Lax
**Meaning:** The default-ish mode sending the cookie on top-level safe navigations but not on cross-site POSTs, subresources, or iframes. It breaks only cross-site POST return flows.
**Usage:** "`Lax` still allows the top-level GET redirect with the session cookie."
**Related:** SameSite, CSRF

### SameSite=Strict
**Meaning:** The mode never sending the cookie on any cross-site request, including arriving from a link. It is the strongest and the most surprising to users.
**Usage:** "`Strict` logs users out when they follow a link from email, expect complaints."
**Related:** SameSite, session cookie

### SameSite=None
**Meaning:** The mode allowing the cookie everywhere cross-site, which requires `Secure`. It exists for legitimate cross-site embedding and reopens CSRF, so tokens are still needed.
**Usage:** "`None; Secure` for the embedded widget, plus a CSRF token on its actions."
**Related:** SameSite, Secure, CSRF token

### HttpOnly cookie
**Meaning:** The flag making a cookie invisible to `document.cookie`, so XSS cannot read it. Session theft must then ride requests rather than steal the value.
**Usage:** "HttpOnly stopped the XSS stealing the session value, it could only ride along."
**Related:** cookie attributes, XSS, session cookie

### Secure cookie
**Meaning:** The flag restricting a cookie to HTTPS connections only. Without it, a network attacker can read or fixate the cookie over plaintext.
**Usage:** "Set `Secure` or the session cookie leaks on the HTTP redirect."
**Related:** cookie attributes, HTTPS, SameSite=None

### Cookie attributes
**Meaning:** The directives on `Set-Cookie`: `Path`, `Domain`, `Max-Age`/`Expires`, `HttpOnly`, `Secure`, `SameSite`, `Partitioned`. Each has a security or scope effect.
**Usage:** "Audit the cookie attributes, two cookies were missing `HttpOnly`."
**Related:** HttpOnly, Secure, SameSite, cookie scope

### Cookie scope (Domain/Path)
**Meaning:** The hosts and paths a cookie is sent to, widened by `Domain` and narrowed by `Path`. A broad `Domain` shares the cookie with every subdomain.
**Usage:** "The loose `Domain` sent the session cookie to the user-content subdomain."
**Related:** cookie attributes, subdomain takeover, origin

### CSP (Content Security Policy)
**Meaning:** A response header or meta tag declaring allowed sources per resource type, blocking inline script and `eval` unless allowed. It is the browser's XSS blast-radius limiter.
**Usage:** "CSP in report-only first, watch the violations, then enforce."
**Related:** CSP directive, nonce, report-only

### CSP directive
**Meaning:** One `name sources` pair in a policy: `script-src`, `style-src`, `img-src`, `connect-src`, `frame-ancestors`, `base-uri`, `default-src` as fallback. Each controls one resource class.
**Usage:** "`frame-ancestors 'none'` is the directive that stops clickjacking."
**Related:** CSP, frame-ancestors, clickjacking

### CSP nonce
**Meaning:** A per-response random value, `nonce-...`, whitelisted in `script-src` so specific inline scripts run while others are blocked. It must be fresh per response.
**Usage:** "Nonce the inline bootstrap script, a static nonce is no nonce."
**Related:** CSP, inline script, hash source

### CSP hash source
**Meaning:** A `sha256-...` whitelist entry naming the exact bytes of an allowed inline script or style. Any change to the block breaks it, which is the point.
**Usage:** "The CSP hash broke when the template added a trailing space."
**Related:** CSP, nonce, inline script

### Report-only mode (CSP report-only)
**Meaning:** The `Content-Security-Policy-Report-Only` variant that logs violations without blocking, used to tune a policy before enforcing it. Reports go to `report-uri`/`report-to`.
**Usage:** "Run report-only for a week, the violations list is the rollout plan."
**Related:** CSP, violation report

### Mixed content
**Meaning:** An HTTPS page loading HTTP subresources, which browsers block for active content and upgrade or warn for passive. It usually means a forgotten hardcoded `http://` URL.
**Usage:** "The blocked script is mixed content, the CDN URL was still http."
**Related:** HTTPS, CSP, upgrade-insecure-requests

### Upgrade-insecure-requests
**Meaning:** A CSP directive telling the browser to rewrite HTTP subresource requests to HTTPS automatically. It repairs mixed content without editing markup.
**Usage:** "`upgrade-insecure-requests` rescued the legacy pages' images."
**Related:** mixed content, CSP, HTTPS

### Clickjacking (UI redressing)
**Meaning:** Embedding a page in a transparent iframe over attacker UI so clicks land on the victim site's buttons. `frame-ancestors` and `X-Frame-Options` are the defences.
**Usage:** "Clickjacking on the settings page, the invisible frame stole the confirm click."
**Related:** frame-ancestors, X-Frame-Options, UI redress

### X-Frame-Options
**Meaning:** The legacy header (`DENY`/`SAMEORIGIN`) forbidding framing by other origins. Modern CSP `frame-ancestors` supersedes it, but both are often sent.
**Usage:** "Send both `X-Frame-Options` and `frame-ancestors` for old browsers."
**Related:** clickjacking, frame-ancestors, CSP directive

### Frame-ancestors
**Meaning:** The CSP directive listing origins allowed to embed this page in a frame, click, or object. `'none'` and `'self'` are the common values.
**Usage:** "`frame-ancestors 'self'` ended the clickjacking reports."
**Related:** CSP directive, clickjacking, X-Frame-Options

### DOM clobbering
**Meaning:** An attack where attacker-controlled markup defines globals (a named form or element becomes `window.name`), corrupting code that references bare globals. Scoping and sanitisation prevent it.
**Usage:** "DOM clobbering turned `window.config` into a form node and crashed the bundle."
**Related:** XSS, named properties, sanitisation

### postMessage origin validation
**Meaning:** Checking `event.origin` (and usually `event.source`) in a `message` listener before acting, because any origin can post. Skipping it accepts commands from arbitrary sites.
**Usage:** "Validate `event.origin` in the postMessage handler or any site can drive the widget."
**Related:** postMessage, cross-origin, XSS

### postMessage targetOrigin
**Meaning:** The second argument to `postMessage` naming the only origin allowed to receive the message. `'*'` broadcasts it to whoever owns the window next.
**Usage:** "Pass the exact `targetOrigin`, `'*'` leaks the payload to the next occupant of the frame."
**Related:** postMessage, origin validation, data leak

### Window opener (window.opener)
**Meaning:** The reference a new tab/window holds to its opener, letting `window.opener.location` navigate the original tab. `rel="noopener"` severs it.
**Usage:** "Reverse tabnabbing rode `window.opener`, add `rel=noreferrer noopener`."
**Related:** tabnabbing, rel=noopener, cross-origin navigation

### Tabnabbing
**Meaning:** A malicious opened page navigating its opener tab to a phishing copy when the user looks away. `noopener` on the link removes the handle.
**Usage:** "Give every `target=_blank` link `rel=noopener` against tabnabbing."
**Related:** window opener, phishing

### Referrer-Policy
**Meaning:** The header controlling how much of the URL is sent in the `Referer` header: `no-referrer`, `same-origin`, `strict-origin-when-cross-origin`. It stops URL tokens leaking to third parties.
**Usage:** "The reset token leaked via Referer to the ad network, set `strict-origin`."
**Related:** security headers, Referer leakage

### Cross-origin isolation
**Meaning:** A page opted into a dedicated origin and no shared memory (`SharedArrayBuffer`) via COOP and COEP headers. It closes Spectre-class side channels from cross-origin content.
**Usage:** "Cross-origin isolation via COOP/COEP unlocked `SharedArrayBuffer` for the editor."
**Related:** COOP, COEP, Spectre, SharedArrayBuffer

### COOP (Cross-Origin-Opener-Policy)
**Meaning:** The header severing `window.opener` relationships and, with `same-origin`, enabling cross-origin isolation. It also blocks popup-based token flows that need opener access.
**Usage:** "COOP `same-origin` broke the popup that read its opener, restructure the flow."
**Related:** cross-origin isolation, window opener

### COEP (Cross-Origin-Embedder-Policy)
**Meaning:** The header declaring a page will embed only cross-origin resources that opt in with CORP or CORS. Combined with COOP it grants cross-origin isolation.
**Usage:** "COEP `require-corp` blocked the un-CORP'd font CDN until we added headers."
**Related:** cross-origin isolation, CORP, CORS

### CORP (Cross-Origin-Resource-Policy)
**Meaning:** The header a resource sends (`same-origin`, `same-site`, `cross-origin`) declaring who may embed it. It is the opt-in COEP pages require.
**Usage:** "The image CDN needed CORP `cross-origin` for the isolated dashboard."
**Related:** COEP, CORS, cross-origin isolation

### Permissions-Policy (Feature-Policy)
**Meaning:** The header delegating or denying powerful browser features per origin: camera, microphone, geolocation, payment. It is an allowlist for capabilities, not content.
**Usage:** "Permissions-Policy disables camera on the marketing pages entirely."
**Related:** security headers, capability delegation

### Subresource Integrity (SRI)
**Meaning:** The `integrity` attribute pinning a script or stylesheet to a hash, so a compromised CDN cannot serve altered code. Mismatches block the resource.
**Usage:** "SRI hash mismatch blocked the CDN script after the silent update."
**Related:** integrity hash, CDN, supply chain

### Third-party script risk
**Meaning:** The exposure from embedded tags and widgets: they run with first-party origin privileges and can read the page, leak data, or be compromised. Audits and CSP are the controls.
**Usage:** "That chat widget reads every keystroke on checkout, third-party script risk is real."
**Related:** CSP, supply chain, tag manager

### Prototype pollution (browser side)
**Meaning:** In client code, merging attacker JSON into objects can pollute `Object.prototype` and alter defaults app-wide. Deep-extending untrusted objects is the trigger.
**Usage:** "The deep merge polluted the prototype, every config inherited the attacker's flag."
**Related:** sanitisation, JSON, JavaScript

### XS-Leak / cross-site leak
**Meaning:** Inferring cross-origin state (logged in, a record exists) from timing, resource-load, or status side channels. Resource isolation and uniform responses reduce the signal.
**Usage:** "The image load timing was an XS-Leak on whether the invoice existed."
**Related:** same-origin policy, timing attack, cross-origin isolation

### Spectre (browser mitigations)
**Meaning:** Speculative-execution side channels made the browser remove shared memory and tighten cross-origin timers. Site isolation is the structural mitigation.
**Usage:** "Spectre is why `SharedArrayBuffer` needs cross-origin isolation now."
**Related:** cross-origin isolation, site isolation, side channel

### Site isolation
**Meaning:** The browser architecture placing different sites in different processes, so a compromised renderer cannot read another site's memory. It is why cross-origin iframes are heavyweight.
**Usage:** "Site isolation means the ad iframe cannot touch the page's process at all."
**Related:** Spectre, cross-origin, process model

### Fetch metadata (Sec-Fetch-*)
**Meaning:** Request headers (`Sec-Fetch-Site`, `-Mode`, `-Dest`) telling the server how the browser initiated the request, used for CSRF and resource-policy checks. They are forbidden headers scripts cannot forge.
**Usage:** "Reject state-changing requests whose `Sec-Fetch-Site` is cross-site."
**Related:** CSRF, security headers, request forgery

### CORS (credentialed mode) / simple vs non-simple
**Meaning:** The split between requests the browser sends without asking (simple) and those it preflights (non-simple). State-changing simple requests are the CSRF surface.
**Usage:** "Form posts are simple requests, that is why CSRF tokens exist."
**Related:** simple request, CORS preflight, CSRF
