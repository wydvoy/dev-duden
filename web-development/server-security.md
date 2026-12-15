# Server Security

Injection, SSRF, XXE, upload and path handling, deserialisation, and security headers on the server.

### SQL injection
**Meaning:** Attacker input concatenated into a SQL string so it executes as code, reading or destroying data. Parameterised queries make input data, never syntax.
**Usage:** "The login form concatenated the username, classic SQL injection."
**Related:** parameterised query, ORM safety, input validation

### Parameterised query (prepared statement)
**Meaning:** A SQL statement with placeholders and separately bound values, so the database parses structure once and values never become syntax. It is the SQL injection cure.
**Usage:** "Bind it as a parameter, string-building the query is the vulnerability."
**Related:** SQL injection, ORM safety

### ORM safety
**Meaning:** Using an ORM's parameterised APIs instead of raw string-built queries, and treating raw-query escape hatches as dangerous. ORMs do not protect code that concatenates.
**Usage:** "The ORM was safe until someone dropped to a raw query with f-strings."
**Related:** SQL injection, parameterised query, raw query

### Raw query
**Meaning:** Hand-written SQL executed outside the parameterised path, often with string interpolation. Every interpolation is an injection candidate.
**Usage:** "Audit the one raw query, it interpolates the sort column directly."
**Related:** ORM safety, SQL injection, allowlist

### Allowlist (whitelist)
**Meaning:** Permitting only known-good values, the standard defence when parameters cannot be bound, such as sort columns and table names. Deny-listing known-bad is the weaker opposite.
**Usage:** "Sort columns cannot be bound, so allowlist them against the schema."
**Related:** input validation, raw query, SQL injection

### Command injection (OS command injection)
**Meaning:** Attacker input reaching a shell command string, so extra commands execute with the server's privileges. Avoiding the shell entirely is the structural fix.
**Usage:** "The filename went into a shell string, textbook command injection."
**Related:** argument array, shell, least privilege

### Argument array (exec without shell)
**Meaning:** Executing a program with an explicit argument list and no shell, so metacharacters in values stay inert. `execFile`/`execve` style APIs do this.
**Usage:** "Pass an argument array, never build a shell string from the filename."
**Related:** command injection, shell injection

### Shell injection
**Meaning:** Command injection through a shell layer, where `;`, `|`, `` ` `` and `$()` in input break out. Removing the shell removes most of the grammar.
**Usage:** "It was shell injection, the pipe in the name ran a second command."
**Related:** command injection, argument array

### SSRF (Server-Side Request Forgery)
**Meaning:** Making the server fetch attacker-chosen URLs, reaching internal metadata services and admin endpoints the attacker cannot touch directly. URL allowlists and metadata protections are the defences.
**Usage:** "The image fetcher was SSRF, it happily fetched the cloud metadata address."
**Related:** URL fetching, metadata service, allowlist

### Cloud metadata service (IMDS)
**Meaning:** The link-local endpoint (169.254.169.254) where cloud instances fetch temporary credentials. SSRF's prize target, mitigated by IMDSv2 tokens and hop limits.
**Usage:** "Block egress to the metadata service, that is the SSRF jackpot."
**Related:** SSRF, IMDSv2, credentials

### IMDSv2 (Instance Metadata Service v2)
**Meaning:** The token-required mode of cloud metadata access, requiring a PUT with a hop-limit header. It blocks simple GET-based SSRF from reaching credentials.
**Usage:** "IMDSv2 token-required means the SSRF GET gets nothing."
**Related:** cloud metadata service, SSRF

### URL fetching (server-side fetch)
**Meaning:** Any feature where the server retrieves a user-supplied URL: import, preview, webhook test. Each is an SSRF candidate until validated.
**Usage:** "Every server-side URL fetcher needs an SSRF review before launch."
**Related:** SSRF, allowlist, DNS rebinding

### DNS rebinding
**Meaning:** An attack where a hostname first resolves to a public IP for validation, then to an internal IP for the fetch, defeating check-then-fetch defences. Pinning the resolved IP closes it.
**Usage:** "DNS rebinding beat the allowlist check, validate after resolving, per request."
**Related:** SSRF, TOCTOU, IP pinning

### TOCTOU (Time-of-check to time-of-use)
**Meaning:** A race where the checked state changes before use, exploited in URL validation, file handling, and permissions. The fix is checking and using atomically.
**Usage:** "The allowlist check and the fetch raced, a TOCTOU in the fetcher."
**Related:** DNS rebinding, SSRF, race condition

### XXE (XML External Entity injection)
**Meaning:** An XML parser feature where an attacker-defined entity triggers file reads or network requests when the document is parsed. Disabling external entities is the fix.
**Usage:** "XXE in the SOAP endpoint read `/etc/passwd` into the response."
**Related:** XML parser, Billion Laughs, entity expansion

### Billion Laughs (entity expansion)
**Meaning:** Exponential entity expansion in XML (or YAML anchors) that exhausts memory from a small payload. Parser limits on expansions and depth are the defence.
**Usage:** "Billion Laughs took the parser down with a 2 KB file."
**Related:** XXE, XML parser, denial of service

### XML parser hardening
**Meaning:** Disabling DTDs, external entities, and expansion in XML parsers, and preferring JSON where possible. Defaults vary-dangerously by library.
**Usage:** "Harden the XML parser: no DTDs, no external entities, capped expansion."
**Related:** XXE, Billion Laughs, deserialisation

### File upload handling
**Meaning:** Accepting user files safely: validating content type by sniffing, storing outside the web root, renaming, scanning, and serving with safe dispositions. Extension checks alone are not validation.
**Usage:** "Store uploads outside the web root with generated names, never the client's filename."
**Related:** content-type sniffing, path traversal, webshell

### Unrestricted file upload
**Meaning:** An upload endpoint accepts executable files into a web-accessible path, letting an attacker drop a webshell. It is a top server-side vulnerability class.
**Usage:** "Unrestricted upload gave remote code execution, the avatar became a shell."
**Related:** file upload handling, webshell, content-type sniffing

### Webshell
**Meaning:** A small script uploaded to a server that executes attacker commands over HTTP. It is the usual prize of an upload or traversal flaw.
**Usage:** "Hunt for the webshell, the upload endpoint has been open for months."
**Related:** unrestricted file upload, RCE, path traversal

### Content-type sniffing (MIME sniffing)
**Meaning:** Browsers guessing a resource's type from its bytes when the declared type is loose, turning an image upload into executable HTML. `X-Content-Type-Options: nosniff` stops it.
**Usage:** "Nosniff stopped the browser sniffing the avatar into HTML."
**Related:** file upload handling, nosniff, MIME

### Path traversal (directory traversal)
**Meaning:** Using `../` sequences in a filename parameter to escape the intended directory and read or write elsewhere. Canonicalising and prefix-checking the resolved path is the fix.
**Usage:** "Path traversal in the `file` parameter read the config two levels up."
**Related:** canonicalisation, file upload handling, arbitrary file read

### Directory traversal / arbitrary file read
**Meaning:** The impact side of path traversal: reading files the app user can access but the attacker should not. Error pages that echo paths aid it.
**Usage:** "Arbitrary file read via `../` in the download handler."
**Related:** path traversal, canonicalisation

### Canonicalisation (path normalisation)
**Meaning:** Resolving `.`, `..`, symlinks and encodings to one absolute path before checking prefixes. Checking the raw string is bypassed by encoding tricks.
**Usage:** "Canonicalise first, then check the prefix, `%2e%2e%2f` sails past a string check."
**Related:** path traversal, URL encoding, symlink

### Deserialisation risks (unsafe deserialisation)
**Meaning:** Parsing untrusted serialised objects (Java pickle, PHP `unserialize`, YAML tags, .NET formatters) whose construction executes code or builds dangerous graphs. JSON data-only formats avoid the class.
**Usage:** "Pickle deserialisation of uploads is remote code execution with extra steps."
**Related:** XXE, YAML, gadget chain

### Gadget chain
**Meaning:** A sequence of existing classes whose setters and deserialisers chain into code execution, exploited through unsafe deserialisation. Patching the library breaks the chain.
**Usage:** "The gadget chain in the logging library turned parsing into RCE."
**Related:** deserialisation risks, RCE

### YAML deserialisation (unsafe loads)
**Meaning:** YAML loading with arbitrary object tags (`!!python/object`, Ruby symbols) that instantiates attacker-chosen classes. Safe loaders that produce only plain data are required.
**Usage:** "Switch to the safe YAML loader, the tags were instantiating objects."
**Related:** deserialisation risks, gadget chain, JSON

### Prototype pollution (server)
**Meaning:** Merging attacker JSON so `__proto__` keys overwrite `Object.prototype`, altering defaults across the process. Rejecting `__proto__`/`constructor` keys is the guard.
**Usage:** "The JSON merge accepted `__proto__` and polluted every default config."
**Related:** deserialisation risks, deep merge, JSON

### Mass assignment (overposting)
**Meaning:** Binding all request fields onto a model, letting clients set privileged fields like `isAdmin` or `role` that were never meant to be client-writable. Explicit allowlists prevent it.
**Usage:** "Mass assignment let users set `role=admin` in the signup payload."
**Related:** allowlist, input validation, DTO

### Input validation
**Meaning:** Checking type, range, length, and format on the server for every field, regardless of client-side checks. It is necessary but never a substitute for parameterisation.
**Usage:** "Validate on the server, the client check is a suggestion the attacker ignores."
**Related:** allowlist, mass assignment, output encoding

### Output encoding
**Meaning:** Escaping data for its destination context (HTML, attribute, URL, JS) at render time, neutralising stored payloads. Framework auto-escaping does it by default.
**Usage:** "Auto-escaping output killed the stored XSS, no sanitiser needed."
**Related:** XSS, stored XSS, context-aware encoding

### Security headers
**Meaning:** Response headers setting browser policy defaults: CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame controls. They cost nothing and close whole classes.
**Usage:** "Add the security headers at the edge so no service forgets them."
**Related:** CSP, HSTS, nosniff

### HSTS (HTTP Strict Transport Security)
**Meaning:** A header telling browsers to use HTTPS for this host for `max-age` seconds, defeating downgrade and cookie interception on first visits. `includeSubDomains` widens it.
**Usage:** "HSTS preload stops the SSL-strip on the first visit entirely."
**Related:** HTTPS, security headers, transport security

### X-Content-Type-Options (nosniff)
**Meaning:** The header `nosniff` forbidding browsers from MIME-sniffing a response away from its declared type. It stops uploaded content becoming HTML.
**Usage:** "Add `nosniff` everywhere user content is served."
**Related:** content-type sniffing, security headers

### Strict-Transport-Security / preload
**Meaning:** Submitting a domain to browser preload lists so HSTS applies before the first visit. It is permanent-ish and demands every subdomain serve HTTPS.
**Usage:** "Preload only once every subdomain is HTTPS clean."
**Related:** HSTS, HTTPS

### Server header disclosure (fingerprinting)
**Meaning:** `Server`, `X-Powered-By` and verbose error pages revealing versions attackers can target. Generic banners are cheap hygiene.
**Usage:** "Strip the version banners, fingerprinting feeds the exploit search."
**Related:** information disclosure, error handling

### Verbose errors (error disclosure)
**Meaning:** Stack traces, SQL errors, and paths in responses that hand attackers maps of the system. Production errors should be generic with a correlation id server-side.
**Usage:** "The SQL error in the 500 page is a reconnaissance gift, sanitise it."
**Related:** information disclosure, correlation id

### Information disclosure
**Meaning:** Leaking internal details, versions, paths, tokens, or existence of accounts through responses and errors. It rarely pays alone; it enables everything else.
**Usage:** "User-enumeration via different login errors is information disclosure."
**Related:** verbose errors, user enumeration

### User enumeration
**Meaning:** Learning whether an account exists from differing responses or timing on login or reset flows. Uniform messages and constant-ish handling close it.
**Usage:** "The reset flow confirmed registered emails, textbook user enumeration."
**Related:** information disclosure, timing attack

### Timing attack
**Meaning:** Inferring secrets from how long operations take, such as string-compare token checks. Constant-time comparison removes the signal.
**Usage:** "Compare tokens in constant time, `==` leaks the prefix byte by byte."
**Related:** constant-time comparison, user enumeration, side channel

### Constant-time comparison
**Meaning:** Comparing secrets so duration does not depend on how many leading bytes match. Standard library helpers exist for exactly this.
**Usage:** "Use the constant-time compare for the HMAC, early-exit leaks it."
**Related:** timing attack, HMAC, webhook signature

### Race condition (server)
**Meaning:** Two requests interleaving so both pass a check (balance, coupon, limit) before either records its effect. Atomic updates and unique constraints are the fix.
**Usage:** "The double-spend was a race condition, two requests both read the balance."
**Related:** TOCTOU, idempotency, unique constraint

### Unique constraint (defence in depth)
**Meaning:** A database-enforced uniqueness rule that backs application checks, including under concurrency. It converts races into clean errors.
**Usage:** "The unique constraint on the email is the real guard, the pre-check just improves the message."
**Related:** race condition, idempotency key

### Least privilege (server process)
**Meaning:** Running the app and its database user with only needed permissions, so a flaw's blast radius stays small. `SELECT`-only where possible.
**Usage:** "The app connects as a user that can DROP tables, least privilege says otherwise."
**Related:** privilege separation, sandboxing

### Sandbox (execution sandbox)
**Meaning:** Running untrusted code/parsers/templates in an isolated process with limited syscalls, filesystem, and network. Template and plugin engines need it most.
**Usage:** "Render the user templates in a sandbox with no filesystem access."
**Related:** least privilege, template injection

### Server-side template injection (SSTI)
**Meaning:** Attacker template syntax evaluated by the server engine, reaching its objects and functions for code execution. Never render user input as a template.
**Usage:** "SSTI in the email template name gave full server access."
**Related:** sandbox, code injection, output encoding

### Code injection
**Meaning:** Attacker input evaluated as code by `eval`-like APIs, template engines, or expression languages. Banning evaluation of untrusted strings is the rule.
**Usage:** "Any `eval` on request data is code injection by design."
**Related:** SSTI, command injection, sandbox

### Zip Slip (archive traversal)
**Meaning:** Archive entries with `../` paths escaping the extraction directory during unzip. Canonicalising entry paths on extract is the fix.
**Usage:** "Zip Slip in the import job wrote outside the sandbox directory."
**Related:** path traversal, canonicalisation, file upload handling

### Archive bomb (zip bomb)
**Meaning:** A tiny compressed archive expanding to enormous output, exhausting disk or memory on extraction. Ratio and total-size limits are the defence.
**Usage:** "The zip bomb expanded to 40 GB, cap the ratio and the total size."
**Related:** Billion Laughs, denial of service, file upload handling

### XML bomb / entity expansion (server)
**Meaning:** The server-side denial-of-service family covering XXE expansion, zip bombs, and deeply nested JSON. Size and depth limits at ingress are the common answer.
**Usage:** "Ingress limits on size, depth and expansion stopped the parser bombs."
**Related:** Billion Laughs, archive bomb, XXE

### Regex DoS (ReDoS)
**Meaning:** Catastrophic backtracking in a regex on crafted input, pinning a CPU thread. Linear-time engines or bounded patterns fix it.
**Usage:** "That validation regex is ReDoS, the crafted email hung the worker."
**Related:** denial of service, input validation

### Denial of service (application layer)
**Meaning:** Exhausting application resources with requests: expensive queries, huge payloads, slow loris connections. Limits at every layer are the defence.
**Usage:** "The expensive report endpoint needed rate limits, it was an application-layer DoS."
**Related:** rate limiting, ReDoS, resource limits

### Resource limits (payload/timeout caps)
**Meaning:** Hard caps on request size, parse time, query time, and decompression ratio, enforced before expensive work starts. They bound every parser bug.
**Usage:** "Cap body size and parse time at the edge, parsers fail safe then."
**Related:** denial of service, archive bomb

### Secrets management (server)
**Meaning:** Keeping credentials out of code and images, injected at runtime from a vault or environment, rotated and scoped. Committed secrets are compromised secrets.
**Usage:** "The secret was in the image layer for a year, move to runtime injection."
**Related:** environment variables, credential rotation, vault

### Environment variable (secret handling)
**Meaning:** Runtime configuration injected by the platform, the standard secret carrier outside code. Still needs scoping and rotation; not a vault by itself.
**Usage:** "Pass the database password as an environment variable, never bake it in."
**Related:** secrets management, configuration

### Dependency vulnerability (known CVE)
**Meaning:** A published flaw in a library version you ship, tracked via advisories and lockfiles. Patching cadence, not wishful thinking, keeps the window small.
**Usage:** "The scanner flagged a critical CVE in the transitive parser, upgrade the lockfile."
**Related:** supply chain, lockfile, patching

### Supply-chain attack (server)
**Meaning:** Compromising code through dependencies, build steps, or registries rather than your source. Pins, hashes, and minimal install scripts are the controls.
**Usage:** "The supply-chain attack rode a postinstall script, pin and hash everything."
**Related:** integrity hash, postinstall script, dependency vulnerability
