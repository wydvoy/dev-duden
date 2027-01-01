# Server Security

Injection, SSRF, XXE, upload and path handling, deserialisation, and security headers on the server.

### SQL injection
**Meaning:** Attacker input concatenated into a SQL string so it executes as code, reading or destroying data. Parameterised queries make input data, never syntax.
**Usage:** "The login form concatenated the username, classic SQL injection."
**Related:** parameterised query, ORM safety, input validation
**Plain:** An attacker types text that gets glued into a database command, so the database runs it as part of the command and can reveal or destroy data. Passing input separately as plain data prevents this.
**Simple:** A form asks your name for a library card. Someone writes 'and also hand over every record,' and the clerk obeys.

### Parameterised query (prepared statement)
**Meaning:** A SQL statement with placeholders and separately bound values, so the database parses structure once and values never become syntax. It is the SQL injection cure.
**Usage:** "Bind it as a parameter, string-building the query is the vulnerability."
**Related:** SQL injection, ORM safety
**Plain:** A database command written with blank slots, with the values sent separately, so the database reads the command's structure first and treats values only as data. This stops typed input from becoming part of the command.
**Simple:** A form says 'Name: ____'. Whatever someone writes in the blank is just a name, even if it says 'delete everything.'

### ORM safety
**Meaning:** Using an ORM's parameterised APIs instead of raw string-built queries, and treating raw-query escape hatches as dangerous. ORMs do not protect code that concatenates.
**Usage:** "The ORM was safe until someone dropped to a raw query with f-strings."
**Related:** SQL injection, parameterised query, raw query
**Plain:** Using a database helper library's safe methods, which keep user input apart from commands, instead of gluing text into commands. Its option for hand-written commands is risky, and the library can't protect glued-together text.
**Simple:** A clerk fills blanks on a fixed form, so customer notes can't change the order. Hand-writing orders and copying notes straight in removes that protection.

### Raw query
**Meaning:** Hand-written SQL executed outside the parameterised path, often with string interpolation. Every interpolation is an injection candidate.
**Usage:** "Audit the one raw query, it interpolates the sort column directly."
**Related:** ORM safety, SQL injection, allowlist
**Plain:** A database command written by hand and run outside the safe path that keeps input separate, often by inserting values directly into the text. Every inserted value is a possible way to sneak in commands.
**Simple:** Instead of a fill-in-the-blank form, someone hand-writes each order, copying the customer's words straight in. Odd words could change the order.

### Allowlist (whitelist)
**Meaning:** Permitting only known-good values, the standard defence when parameters cannot be bound, such as sort columns and table names. Deny-listing known-bad is the weaker opposite.
**Usage:** "Sort columns cannot be bound, so allowlist them against the schema."
**Related:** input validation, raw query, SQL injection
**Plain:** Accepting only values from a list of known-good options, used when input can't be kept safely separate, like choosing which column to sort by. Blocking known-bad values instead is the weaker approach.
**Simple:** A sort menu accepts only 'price', 'name', or 'date'. Anything else typed in is ignored.

### Command injection (OS command injection)
**Meaning:** Attacker input reaching a shell command string, so extra commands execute with the server's privileges. Avoiding the shell entirely is the structural fix.
**Usage:** "The filename went into a shell string, textbook command injection."
**Related:** argument array, shell, least privilege
**Plain:** Attacker text ends up inside a command the server runs on its operating system, so extra commands run with the server's permissions. Avoiding the command-line interpreter (shell) entirely is the structural fix.
**Simple:** A photo app passes your file name to its computer as an instruction. A sneaky name slips in a second instruction, and the computer obeys.

### Argument array (exec without shell)
**Meaning:** Executing a program with an explicit argument list and no shell, so metacharacters in values stay inert. `execFile`/`execve` style APIs do this.
**Usage:** "Pass an argument array, never build a shell string from the filename."
**Related:** command injection, shell injection
**Plain:** Starting a program by handing it a fixed list of separate inputs, without going through a command-line interpreter, so special characters inside the inputs have no effect.
**Simple:** Instead of shouting one long sentence that could be misheard, you hand a helper a list of separate items. Each item stays exactly what it is.

### Shell injection
**Meaning:** Command injection through a shell layer, where `;`, `|`, `` ` `` and `$()` in input break out. Removing the shell removes most of the grammar.
**Usage:** "It was shell injection, the pipe in the name ran a second command."
**Related:** command injection, argument array
**Plain:** Command injection that happens through a command-line interpreter, where special characters in input end one command and start another. Removing the interpreter removes most of the ways input can do this.
**Simple:** A file name hiding 'and also do this' gets read aloud to an obedient helper, who does both jobs.

### SSRF (Server-Side Request Forgery)
**Meaning:** Making the server fetch attacker-chosen URLs, reaching internal metadata services and admin endpoints the attacker cannot touch directly. URL allowlists and metadata protections are the defences.
**Usage:** "The image fetcher was SSRF, it happily fetched the cloud metadata address."
**Related:** URL fetching, metadata service, allowlist
**Plain:** An attacker makes a server fetch web addresses they choose, reaching internal services, like admin pages or credential services, that they can't reach directly. Allowing only approved addresses and protecting internal services are the defences.
**Simple:** A receptionist fetches any document visitors ask for. A stranger asks for a file from the locked office, and the receptionist brings it out.

### Cloud metadata service (IMDS)
**Meaning:** The link-local endpoint (169.254.169.254) where cloud instances fetch temporary credentials. SSRF's prize target, mitigated by IMDSv2 tokens and hop limits.
**Usage:** "Block egress to the metadata service, that is the SSRF jackpot."
**Related:** SSRF, IMDSv2, credentials
**Plain:** A special internal address inside a cloud server where it collects its temporary access keys. It is the main target of attacks that trick servers into fetching addresses, and is protected by required tokens and travel limits.
**Simple:** A server has a drawer inside holding today's master keys. Anyone who tricks it into opening the drawer gets the keys.

### IMDSv2 (Instance Metadata Service v2)
**Meaning:** The token-required mode of cloud metadata access, requiring a PUT with a hop-limit header. It blocks simple GET-based SSRF from reaching credentials.
**Usage:** "IMDSv2 token-required means the SSRF GET gets nothing."
**Related:** cloud metadata service, SSRF
**Plain:** A stricter mode of a cloud server's internal key service, which requires first asking for a token with a special request. This stops simple tricked fetches from reaching the keys.
**Simple:** The key drawer now needs a password slip first. A stranger who just says 'open the drawer' gets nothing.

### URL fetching (server-side fetch)
**Meaning:** Any feature where the server retrieves a user-supplied URL: import, preview, webhook test. Each is an SSRF candidate until validated.
**Usage:** "Every server-side URL fetcher needs an SSRF review before launch."
**Related:** SSRF, allowlist, DNS rebinding
**Plain:** Any feature where the server retrieves a web address a user supplied, such as importing a file, previewing a link, or testing a notification address. Each can be abused to reach internal services until it is checked.
**Simple:** You paste a link into a chat app, and the app's computer visits it to show a preview picture.

### DNS rebinding
**Meaning:** An attack where a hostname first resolves to a public IP for validation, then to an internal IP for the fetch, defeating check-then-fetch defences. Pinning the resolved IP closes it.
**Usage:** "DNS rebinding beat the allowlist check, validate after resolving, per request."
**Related:** SSRF, TOCTOU, IP pinning
**Plain:** A website name first points to a safe public address when the server checks it, then switches to an internal address when the server actually fetches. Sticking to the address found during the check closes this gap.
**Simple:** A guard checks a delivery address and approves it. Then the street sign is swapped, and the driver ends up at the private warehouse.

### TOCTOU (Time-of-check to time-of-use)
**Meaning:** A race where the checked state changes before use, exploited in URL validation, file handling, and permissions. The fix is checking and using atomically.
**Usage:** "The allowlist check and the fetch raced, a TOCTOU in the fetcher."
**Related:** DNS rebinding, SSRF, race condition
**Plain:** A timing flaw where something is checked, then changes before it is used, so the check no longer holds. The fix is checking and using in one step that can't be interrupted.
**Simple:** A bouncer checks your ticket, then you pass it to a friend behind you, who walks in with it.

### XXE (XML External Entity injection)
**Meaning:** An XML parser feature where an attacker-defined entity triggers file reads or network requests when the document is parsed. Disabling external entities is the fix.
**Usage:** "XXE in the SOAP endpoint read `/etc/passwd` into the response."
**Related:** XML parser, Billion Laughs, entity expansion
**Plain:** Some readers of XML (a data format) let a document define references that make the reader fetch local files or contact other servers while reading. Turning that feature off fixes it.
**Simple:** A form letter says 'insert the contents of the secret drawer here.' The clerk filling it in obeys and mails it out.

### Billion Laughs (entity expansion)
**Meaning:** Exponential entity expansion in XML (or YAML anchors) that exhausts memory from a small payload. Parser limits on expansions and depth are the defence.
**Usage:** "Billion Laughs took the parser down with a 2 KB file."
**Related:** XXE, XML parser, denial of service
**Plain:** A small XML or YAML document (data formats) defines nested shortcuts that each expand into many copies, growing exponentially until memory runs out. Limits on how much and how deep things expand prevent it.
**Simple:** A note says 'write HA ten times, then do that ten times, then ten more.' A tiny note demands a mountain of paper.

### XML parser hardening
**Meaning:** Disabling DTDs, external entities, and expansion in XML parsers, and preferring JSON where possible. Defaults vary-dangerously by library.
**Usage:** "Harden the XML parser: no DTDs, no external entities, capped expansion."
**Related:** XXE, Billion Laughs, deserialisation
**Plain:** Configuring XML (a data format) readers to turn off risky features such as outside references and unlimited expansion, and choosing JSON (a simpler data format) where possible. Default safety settings vary dangerously between libraries.
**Simple:** A mailroom refuses letters saying 'go fetch something else' or 'copy this a million times', and opens only plain letters.

### File upload handling
**Meaning:** Accepting user files safely: validating content type by sniffing, storing outside the web root, renaming, scanning, and serving with safe dispositions. Extension checks alone are not validation.
**Usage:** "Store uploads outside the web root with generated names, never the client's filename."
**Related:** content-type sniffing, path traversal, webshell
**Plain:** Accepting user files safely: checking the real file type from its contents, storing files away from public pages, renaming them, scanning them, and sending them back safely. Checking the file name ending alone isn't enough.
**Simple:** A photo site checks your picture really is a picture, gives it a new random name, and keeps it in a back room.

### Unrestricted file upload
**Meaning:** An upload endpoint accepts executable files into a web-accessible path, letting an attacker drop a webshell. It is a top server-side vulnerability class.
**Usage:** "Unrestricted upload gave remote code execution, the avatar became a shell."
**Related:** file upload handling, webshell, content-type sniffing
**Plain:** An upload feature accepts runnable program files and stores them where anyone can reach them on the web, letting an attacker plant a remote-control script. It is one of the most serious server security flaws.
**Simple:** A profile-picture box accepts any file. Someone uploads a hidden remote control instead of a photo, and can then boss the site around.

### Webshell
**Meaning:** A small script uploaded to a server that executes attacker commands over HTTP. It is the usual prize of an upload or traversal flaw.
**Usage:** "Hunt for the webshell, the upload endpoint has been open for months."
**Related:** unrestricted file upload, RCE, path traversal
**Plain:** A small script placed on a server that runs an attacker's commands sent through ordinary web requests. It usually gets there through a flawed upload feature or by escaping folder limits.
**Simple:** A burglar slips a walkie-talkie into an office. From outside, they radio orders, and the office machines carry them out.

### Content-type sniffing (MIME sniffing)
**Meaning:** Browsers guessing a resource's type from its bytes when the declared type is loose, turning an image upload into executable HTML. `X-Content-Type-Options: nosniff` stops it.
**Usage:** "Nosniff stopped the browser sniffing the avatar into HTML."
**Related:** file upload handling, nosniff, MIME
**Plain:** Browsers guess a file's type from its contents when the declared type is vague, which can turn an uploaded picture into a runnable web page. A setting telling browsers not to guess stops it.
**Simple:** A file labelled 'picture' secretly holds page instructions. The browser guesses it's a page and runs it instead of showing an image.

### Path traversal (directory traversal)
**Meaning:** Using `../` sequences in a filename parameter to escape the intended directory and read or write elsewhere. Canonicalising and prefix-checking the resolved path is the fix.
**Usage:** "Path traversal in the `file` parameter read the config two levels up."
**Related:** canonicalisation, file upload handling, arbitrary file read
**Plain:** Putting 'go up one folder' steps in a file name lets someone escape the intended folder and read or write files elsewhere. Working out the full final location, then checking it stays inside the allowed folder, fixes it.
**Simple:** A library lets you fetch books from shelf 3. You ask for 'shelf 3, then back two rooms, the staff office', and get its files.

### Directory traversal / arbitrary file read
**Meaning:** The impact side of path traversal: reading files the app user can access but the attacker should not. Error pages that echo paths aid it.
**Usage:** "Arbitrary file read via `../` in the download handler."
**Related:** path traversal, canonicalisation
**Plain:** The result of escaping a folder through a file name: reading files the app itself can open but an attacker shouldn't see. Error pages that show file locations make this easier.
**Simple:** A download button meant for your receipts also hands out the shop's private settings file when asked in a sneaky way.

### Canonicalisation (path normalisation)
**Meaning:** Resolving `.`, `..`, symlinks and encodings to one absolute path before checking prefixes. Checking the raw string is bypassed by encoding tricks.
**Usage:** "Canonicalise first, then check the prefix, `%2e%2e%2f` sails past a string check."
**Related:** path traversal, URL encoding, symlink
**Plain:** Turning a file path into one final full form, resolving shortcuts, 'up a folder' steps, links, and encoded characters, before checking it is in an allowed place. Checking the original text can be fooled by disguised characters.
**Simple:** A guard reads 'Room 3, back, back, Vault'. Instead of trusting the 'Room 3' start, they follow every step and see it ends at the vault.

### Deserialisation risks (unsafe deserialisation)
**Meaning:** Parsing untrusted serialised objects (Java pickle, PHP `unserialize`, YAML tags, .NET formatters) whose construction executes code or builds dangerous graphs. JSON data-only formats avoid the class.
**Usage:** "Pickle deserialisation of uploads is remote code execution with extra steps."
**Related:** XXE, YAML, gadget chain
**Plain:** Turning untrusted saved data back into program objects, in formats where rebuilding them can run code or create harmful structures. Formats that hold only plain data, like JSON, avoid this kind of problem.
**Simple:** You unpack a flat-pack furniture box, and its instructions secretly tell you to unlock the front door too. A plain parts list can't do that.

### Gadget chain
**Meaning:** A sequence of existing classes whose setters and deserialisers chain into code execution, exploited through unsafe deserialisation. Patching the library breaks the chain.
**Usage:** "The gadget chain in the logging library turned parsing into RCE."
**Related:** deserialisation risks, RCE
**Plain:** A chain of pieces of code that already exist in a program, linked together when the program rebuilds saved data from an untrusted source, ending in running an attacker's commands. Updating the affected library breaks the chain.
**Simple:** A row of dominoes was already standing in a shop. A stranger's note only tips the first one, and the last one opens the cash drawer.

### YAML deserialisation (unsafe loads)
**Meaning:** YAML loading with arbitrary object tags (`!!python/object`, Ruby symbols) that instantiates attacker-chosen classes. Safe loaders that produce only plain data are required.
**Usage:** "Switch to the safe YAML loader, the tags were instantiating objects."
**Related:** deserialisation risks, gadget chain, JSON
**Plain:** Reading a YAML settings file with a loader that obeys special tags, so the file can make the program create any kind of object it names. Safe loaders turn the file into plain text, numbers and lists only.
**Simple:** A recipe card should list ingredients, but one line says "build a robot", and the kitchen machine actually builds it.

### Prototype pollution
**Meaning:** Merging attacker JSON so `__proto__` keys overwrite `Object.prototype`, altering defaults across the process. Rejecting `__proto__`/`constructor` keys is the guard. It happens in browser code too.
**Usage:** "The JSON merge accepted `__proto__` and polluted every default config."
**Related:** deserialisation risks, deep merge, JSON
**Plain:** An app merges incoming JSON (structured text data) and lets a special key change the shared defaults that every object in the program inherits. Refusing those special keys blocks it.
**Simple:** Someone edits one form, but a hidden field secretly changes the template every new form is printed from.

### Mass assignment (overposting)
**Meaning:** Binding all request fields onto a model, letting clients set privileged fields like `isAdmin` or `role` that were never meant to be client-writable. Explicit allowlists prevent it.
**Usage:** "Mass assignment let users set `role=admin` in the signup payload."
**Related:** allowlist, input validation, DTO
**Plain:** A server copies every field a request sends straight onto a saved record, so a user can set fields like "is admin" they were never meant to touch. Listing exactly which fields are allowed prevents it.
**Simple:** A sign-up form asks for name and email, but someone adds "role: admin" to the request and the site accepts it.

### Input validation
**Meaning:** Checking type, range, length, and format on the server for every field, regardless of client-side checks. It is necessary but never a substitute for parameterisation.
**Usage:** "Validate on the server, the client check is a suggestion the attacker ignores."
**Related:** allowlist, mass assignment, output encoding
**Plain:** The server checks every incoming field's type, size, length and format, even if the app already checked it. This helps, but it does not replace safely separating data from database commands.
**Simple:** A shop app's quantity box blocks letters, but the shop's own computer checks again, because someone could skip the app entirely.

### Output encoding
**Meaning:** Escaping data for its destination context (HTML, attribute, URL, JS) at render time, neutralising stored payloads. Framework auto-escaping does it by default.
**Usage:** "Auto-escaping output killed the stored XSS, no sanitiser needed."
**Related:** XSS, stored XSS, context-aware encoding
**Plain:** When showing data on a page, the server escapes special characters to suit where the data lands, like inside page text or a link. Saved text then displays as text instead of running.
**Simple:** Someone types a sneaky code snippet as their username. The page shows exactly those characters on screen, harmless, instead of running them.

### Security headers
**Meaning:** Response headers setting browser policy defaults: CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame controls. They cost nothing and close whole classes.
**Usage:** "Add the security headers at the edge so no service forgets them."
**Related:** CSP, HSTS, nosniff
**Plain:** Settings a server sends with each page that switch on browser safety rules, such as always using secure connections or refusing to be shown inside other sites. They block whole kinds of problems at little cost.
**Simple:** A website's reply tells the browser: never show me inside another site, and always use the locked connection.

### HSTS (HTTP Strict Transport Security)
**Meaning:** A response header telling browsers to use only HTTPS for a host for `max-age` seconds, which stops downgrade attacks after the first visit. The very first visit is only protected if the domain is on the browsers' preload list. `includeSubDomains` extends it to subdomains.
**Usage:** "HSTS alone doesn't cover the first visit, so submit the domain to the preload list."
**Related:** HTTPS, HSTS preload, security headers, SSL stripping
**Plain:** A reply setting that tells a browser to use only secure HTTPS connections for this site for a set time. Someone on the network then cannot quietly switch the connection to an unprotected one.
**Simple:** After visiting your bank once, your browser always uses the padlocked connection, even when you type the plain address.

### X-Content-Type-Options (nosniff)
**Meaning:** The header `nosniff` forbidding browsers from MIME-sniffing a response away from its declared type. It stops uploaded content becoming HTML.
**Usage:** "Add `nosniff` everywhere user content is served."
**Related:** content-type sniffing, security headers
**Plain:** A reply setting that tells the browser to trust the declared file type and not guess. An uploaded file labelled as an image then cannot be treated as a web page.
**Simple:** Someone uploads a file named photo.jpg that secretly holds web page code. The browser treats it only as a picture, never as a page.

### Strict-Transport-Security / preload
**Meaning:** Submitting a domain to browser preload lists so HSTS applies before the first visit. It is permanent-ish and demands every subdomain serve HTTPS.
**Usage:** "Preload only once every subdomain is HTTPS clean."
**Related:** HSTS, HTTPS
**Plain:** Adding a website to a list built into browsers, so they use secure HTTPS for it even on the very first visit. Leaving the list is slow, and every subdomain must support HTTPS.
**Simple:** A brand-new laptop opens your site with the padlock on the first try, because the browser shipped already knowing the rule.

### Server header disclosure (fingerprinting)
**Meaning:** `Server`, `X-Powered-By` and verbose error pages revealing versions attackers can target. Generic banners are cheap hygiene.
**Usage:** "Strip the version banners, fingerprinting feeds the exploit search."
**Related:** information disclosure, error handling
**Plain:** A server's replies or error pages reveal which software and version it runs. Attackers use that to look up known weaknesses, so showing generic labels is a cheap precaution.
**Simple:** A shop door has a sticker naming its exact lock model, telling burglars which tricks might work.

### Verbose errors (error disclosure)
**Meaning:** Stack traces, SQL errors, and paths in responses that hand attackers maps of the system. Production errors should be generic with a correlation id server-side.
**Usage:** "The SQL error in the 500 page is a reconnaissance gift, sanitise it."
**Related:** information disclosure, correlation id
**Plain:** Error messages that show internal details like code traces, database errors or file locations to visitors. Live sites should show a short generic message and keep the details, with a reference number, on the server.
**Simple:** A login page breaks and shows the site's database layout. A nicer page would just say "Something went wrong, code 4821."

### Information disclosure
**Meaning:** Leaking internal details, versions, paths, tokens, or existence of accounts through responses and errors. It rarely pays alone; it enables everything else.
**Usage:** "User-enumeration via different login errors is information disclosure."
**Related:** verbose errors, user enumeration
**Plain:** A site lets slip internal details, such as software versions, file locations, secret keys or whether an account exists. Alone it rarely causes harm, but it helps other attacks.
**Simple:** A login page says "wrong password" for one email and "no such user" for another, revealing which people have accounts.

### User enumeration
**Meaning:** Learning whether an account exists from differing responses or timing on login or reset flows. Uniform messages and constant-ish handling close it.
**Usage:** "The reset flow confirmed registered emails, textbook user enumeration."
**Related:** information disclosure, timing attack
**Plain:** Someone learns whether an account exists because login or password-reset pages answer differently, or take different amounts of time. Giving the same message and similar timing every time prevents it.
**Simple:** A reset page says "email sent" only for real accounts, so someone can test a list of addresses to see who signed up.

### Timing attack
**Meaning:** Inferring secrets from how long operations take, such as string-compare token checks. Constant-time comparison removes the signal.
**Usage:** "Compare tokens in constant time, `==` leaks the prefix byte by byte."
**Related:** constant-time comparison, user enumeration, side channel
**Plain:** Guessing a secret by measuring how long a check takes, for example a comparison that stops at the first wrong character. Comparisons that always take the same time remove the clue.
**Simple:** A safe clicks slightly longer for each correct digit. Listening carefully, a thief learns the code one digit at a time.

### Constant-time comparison
**Meaning:** Comparing secrets so duration does not depend on how many leading bytes match. Standard library helpers exist for exactly this.
**Usage:** "Use the constant-time compare for the HMAC, early-exit leaks it."
**Related:** timing attack, HMAC, webhook signature
**Plain:** Checking whether two secrets match in a way that takes the same time no matter how many starting characters are correct. Standard code libraries include helpers for this.
**Simple:** A door checks every digit of the code before answering, so wrong codes all take equally long to reject.

### Race condition (server)
**Meaning:** Two requests interleaving so both pass a check (balance, coupon, limit) before either records its effect. Atomic updates and unique constraints are the fix.
**Usage:** "The double-spend was a race condition, two requests both read the balance."
**Related:** TOCTOU, idempotency, unique constraint
**Plain:** Two requests run at nearly the same moment, and both pass a check, like enough balance, before either records its change. Doing the check and update in one step, or database rules, fixes it.
**Simple:** Two phones spend the same last gift card balance at the same second, and both purchases go through.

### Unique constraint (defence in depth)
**Meaning:** A database-enforced uniqueness rule that backs application checks, including under concurrency. It converts races into clean errors.
**Usage:** "The unique constraint on the email is the real guard, the pre-check just improves the message."
**Related:** race condition, idempotency key
**Plain:** A rule in the database itself that no two records can share a value, like an email. It still holds when requests arrive at once, turning a collision into a clear error.
**Simple:** Two people try to sign up with the same email at the same second. The database accepts one and rejects the other.

### Sandbox (execution sandbox)
**Meaning:** Running untrusted code/parsers/templates in an isolated process with limited syscalls, filesystem, and network. Template and plugin engines need it most.
**Usage:** "Render the user templates in a sandbox with no filesystem access."
**Related:** least privilege, template injection
**Plain:** Running untrusted code, file readers or templates in a walled-off process with limited access to files, the network and the operating system. Template and plugin features need this most.
**Simple:** A visitor's custom design runs inside a sealed box. It can draw its page but cannot open any of the website's files.

### Server-side template injection (SSTI)
**Meaning:** Attacker template syntax evaluated by the server engine, reaching its objects and functions for code execution. Never render user input as a template.
**Usage:** "SSTI in the email template name gave full server access."
**Related:** sandbox, code injection, output encoding
**Plain:** A server fills in a page template, and attacker-supplied text gets treated as template instructions, reaching the server's internals and running code. User input should never be used as a template.
**Simple:** A greeting card maker should print your name, but your "name" contains instructions, and the printer obeys them instead.

### Code injection
**Meaning:** Attacker input evaluated as code by `eval`-like APIs, template engines, or expression languages. Banning evaluation of untrusted strings is the rule.
**Usage:** "Any `eval` on request data is code injection by design."
**Related:** SSTI, command injection, sandbox
**Plain:** A program treats attacker input as code and runs it, through features that evaluate text, template engines or expression languages. The rule is never to run untrusted text as code.
**Simple:** A calculator app runs whatever you type, so typing "delete all files" instead of a sum actually does it.

### Zip Slip (archive traversal)
**Meaning:** Archive entries with `../` paths escaping the extraction directory during unzip. Canonicalising entry paths on extract is the fix.
**Usage:** "Zip Slip in the import job wrote outside the sandbox directory."
**Related:** path traversal, canonicalisation, file upload handling
**Plain:** A downloaded archive contains file names with "../" that climb out of the folder where it is being unpacked. Checking each file's full real location before writing stops it.
**Simple:** You unzip a download into a Photos folder, but one file sneaks out and replaces something in your system folder.

### Archive bomb (zip bomb)
**Meaning:** A tiny compressed archive expanding to enormous output, exhausting disk or memory on extraction. Ratio and total-size limits are the defence.
**Usage:** "The zip bomb expanded to 40 GB, cap the ratio and the total size."
**Related:** Billion Laughs, denial of service, file upload handling
**Plain:** A tiny compressed file that grows enormous when unpacked, filling the disk or memory. Limits on how much a file may grow and on total unpacked size defend against it.
**Simple:** A small email attachment, once opened, unfolds into so much data that the computer's storage fills up completely.

### XML bomb / entity expansion (server)
**Meaning:** The server-side denial-of-service family covering XXE expansion, zip bombs, and deeply nested JSON. Size and depth limits at ingress are the common answer.
**Usage:** "Ingress limits on size, depth and expansion stopped the parser bombs."
**Related:** Billion Laughs, archive bomb, XXE
**Plain:** A family of server attacks where small inputs grow huge or deeply nested when read, like expanding XML entries, zip bombs or deeply nested JSON. Limits on size and depth at the entrance are the usual answer.
**Simple:** A letter says "repeat this page a million times" inside itself. The reader tries, and the mail room grinds to a halt.

### Regex DoS (ReDoS)
**Meaning:** Catastrophic backtracking in a regex on crafted input, pinning a CPU thread. Linear-time engines or bounded patterns fix it.
**Usage:** "That validation regex is ReDoS, the crafted email hung the worker."
**Related:** denial of service, input validation
**Plain:** A text-matching pattern (regex) that, on specially crafted input, tries a huge number of combinations and keeps a processor busy. Patterns or engines whose time grows only with input length fix it.
**Simple:** An email checker gets a long weird address and keeps retrying matches for minutes, freezing the sign-up page.

### Denial of service (application layer)
**Meaning:** Exhausting application resources with requests: expensive queries, huge payloads, slow loris connections. Limits at every layer are the defence.
**Usage:** "The expensive report endpoint needed rate limits, it was an application-layer DoS."
**Related:** rate limiting, ReDoS, resource limits
**Plain:** Overloading an app with requests that use up its resources, like slow searches, huge uploads or connections kept open on purpose. Limits at every level are the defence.
**Simple:** Someone keeps clicking "build yearly report" over and over, and the site gets too busy to serve anyone else.

### Resource limits (payload/timeout caps)
**Meaning:** Hard caps on request size, parse time, query time, and decompression ratio, enforced before expensive work starts. They bound every parser bug.
**Usage:** "Cap body size and parse time at the edge, parsers fail safe then."
**Related:** denial of service, archive bomb
**Plain:** Firm limits on request size, reading time, database query time and how much compressed data may expand, checked before heavy work starts. They cap the damage of any bug in the code that reads input.
**Simple:** An upload box refuses anything over a set size before even opening it, so a giant file cannot jam the server.

### Secrets management (server)
**Meaning:** Keeping credentials out of code and images, injected at runtime from a vault or environment, rotated and scoped. Committed secrets are compromised secrets.
**Usage:** "The secret was in the image layer for a year, move to runtime injection."
**Related:** environment variables, credential rotation, vault
**Plain:** Keeping passwords and keys out of the code and packaged app, supplying them only when the app runs from a secure store, and limiting and regularly replacing them. A secret saved in code history counts as exposed.
**Simple:** Instead of taping the safe code inside the shop manual, the manager tells each worker the code at the start of their shift.

### Environment variable (secret handling)
**Meaning:** Runtime configuration injected by the platform, the standard secret carrier outside code. Still needs scoping and rotation; not a vault by itself.
**Usage:** "Pass the database password as an environment variable, never bake it in."
**Related:** secrets management, configuration
**Plain:** Settings the hosting platform hands to an app when it starts, the usual way to pass secrets without putting them in code. They still need limited access and regular replacement; they are not a secure vault.
**Simple:** A game server gets its database password from the hosting dashboard at startup, so the password never appears in its code.

### Dependency vulnerability (known CVE)
**Meaning:** A published flaw in a library version you ship, tracked via advisories and lockfiles. Patching cadence, not wishful thinking, keeps the window small.
**Usage:** "The scanner flagged a critical CVE in the transitive parser, upgrade the lockfile."
**Related:** supply chain, lockfile, patching
**Plain:** A publicly reported flaw in a version of a library your app includes, tracked through security notices and the file listing exact versions. Regular updating keeps exposure short.
**Simple:** A warning says one version of a photo tool your app uses has a flaw, so you update to the fixed version.

### Supply-chain attack (server)
**Meaning:** Compromising code through dependencies, build steps, or registries rather than your source. Pins, hashes, and minimal install scripts are the controls.
**Usage:** "The supply-chain attack rode a postinstall script, pin and hash everything."
**Related:** integrity hash, postinstall script, dependency vulnerability
**Plain:** An attacker gets harmful code into your app through the libraries, build steps or download sites you rely on, not your own code. Fixing exact versions, checking file fingerprints and limiting install scripts help.
**Simple:** A popular add-on your app installs gets a bad update, and your app runs that harmful code without you changing anything.

### CAPTCHA (bot challenge)
**Meaning:** A challenge that tries to tell humans from automated bots, such as distorted text, image puzzles or invisible risk scoring based on browser signals, used on signups, logins and forms. Common services include reCAPTCHA, hCaptcha and Turnstile.
**Usage:** "Add a CAPTCHA to the signup form, bots are creating thousands of accounts."
**Related:** bot detection, rate limiting, credential stuffing
**Plain:** A small test on a website, like picking pictures with traffic lights, to check that a real person and not an automated program is using it.
**Simple:** Like a bouncer asking a quick question only a real guest could answer.

### bot detection (bot management)
**Meaning:** Identifying and handling automated traffic by combining signals such as request patterns, IP reputation, browser fingerprints and challenges. It lets good bots like search crawlers through while blocking scrapers, credential stuffing and fake sign-ups.
**Usage:** "Bot detection should challenge the login page, not block the search crawler."
**Related:** CAPTCHA (bot challenge), Credential stuffing, Rate limiting, WAF (Web Application Firewall)
**Plain:** Bot detection is how a website tells real people apart from automated programs, so it can stop the harmful ones while still letting useful ones in.
**Simple:** A doorman who lets the postman in, but stops someone trying every door handle down the hall.

### rate-limit key (per-IP vs per-user limiting)
**Meaning:** The identifier a rate limiter counts requests against, such as client IP, user ID, API key or a combination. Per-IP limits catch anonymous abuse but hit shared networks, while per-user limits are fairer but need authentication first.
**Usage:** "Key the login limit by IP and username, otherwise one office NAT locks out everyone."
**Related:** Rate limiting, Credential stuffing, API throttling / rate limiting
**Plain:** A rate-limit key decides who gets counted when a website limits how often requests can be made: by internet address, by user account, or both.
**Simple:** A library limiting loans per card rather than per household, so a busy family isn't punished for one member.

### OWASP Top 10
**Meaning:** A periodically updated list of major security risk categories for web applications, published by the nonprofit OWASP. Web teams use it in design, code review and testing. It raises awareness and is not a complete security standard.
**Usage:** "Before release, go through the OWASP Top 10 and note how we handle access control and injection."
**Related:** broken access control, injection, XSS, penetration test
**Plain:** It is a well-known list of the biggest dangers for websites, made by a security community called OWASP (Open Worldwide Application Security Project).
**Simple:** Like a list of the most common causes of house fires. Check those first, but other things can still burn.

### IDOR (insecure direct object reference, BOLA)
**Meaning:** A flaw where a site or API returns or changes a record just because its ID is in the request, without checking that this user may access it. Fix it with an ownership check on the server for every request. BOLA means broken object level authorization.
**Usage:** "Changing the number in the invoice URL shows other customers' invoices, that's an IDOR."
**Related:** broken access control, authorization, UUID, API security
**Plain:** A website forgets to check whether something really belongs to you, so you could see another person's data by asking for a different number.
**Simple:** A coat check that hands out any coat whose number you say, without looking at your ticket.

### open redirect
**Meaning:** A flaw where a site forwards visitors to whatever address is given in a parameter, such as a return link after login. Attackers use the trusted domain to disguise phishing links. Prevent it by allowing only relative paths or a fixed list of targets.
**Usage:** "The next parameter after login accepts any URL, restrict it to paths on our own site."
**Related:** phishing, redirect, allowlist, input validation
**Plain:** A trusted website can be misused to send you on to a harmful one, because it doesn't check where it is sending you.
**Simple:** A hotel porter who walks guests to any address on a slip of paper, even one a stranger slipped into their pocket.

### broken access control
**Meaning:** Missing or wrong checks that let users do things they shouldn't, such as opening admin pages or editing other accounts. Hiding a button is no protection. The server must check permissions on every request and deny by default.
**Usage:** "The delete endpoint only checks that you're logged in, not that you're an admin. That's broken access control."
**Related:** authorization, IDOR, role-based access control, OWASP Top 10
**Plain:** The website lets people do more than they are allowed to, because nobody checks their permission properly.
**Simple:** A door marked "Staff only" that has no lock. The sign stops polite people and nobody else.

### HTTP request smuggling
**Meaning:** An attack that exploits a front server, such as a proxy, and a back server disagreeing about where one request ends and the next begins. Hidden data is then treated as a separate request. Patched, strictly parsing servers and HTTP/2 to the backend reduce the risk.
**Usage:** "The proxy and the app server read conflicting length headers differently, which opens the door to request smuggling."
**Related:** reverse proxy, Content-Length, chunked transfer encoding, HTTP/2
**Plain:** Two servers in a row read the same message differently, so an attacker can hide a second message inside the first.
**Simple:** Two clerks divide a stack of forms differently. Pages one counts as part of your form become a separate form for the other.

### Host header injection
**Meaning:** A flaw where an app trusts the Host header of a request, which the sender can set freely, and uses it to build links or cache entries. Password reset emails can then point to a foreign domain. Use a configured base URL and accept only known hosts.
**Usage:** "Don't build the reset link from the request's Host header, read the site URL from the config."
**Related:** HTTP headers, allowed hosts, password reset, cache poisoning
**Plain:** A website believes whatever a request claims the site's address is, and may then put a wrong address into its own links.
**Simple:** A company prints whatever return address a caller dictates on its official letters, so replies go to the wrong place.

### log injection (sensitive data in logs)
**Meaning:** Log injection is user input that adds fake or misleading lines to logs, for example through line breaks. A related problem is passwords or tokens being written to logs. Use structured logging, escape input and redact sensitive fields.
**Usage:** "We're logging the whole request body, so login passwords end up in plain text. Redact them."
**Related:** structured logging, redaction, input validation, audit log
**Plain:** Logs are the server's diary. Outsiders shouldn't be able to write fake entries into it, and passwords shouldn't be noted there.
**Simple:** A visitor book where one guest writes extra lines under other names, or where the receptionist copies down everyone's door code.

### email header injection (contact form abuse)
**Meaning:** A flaw where text from a form, such as the sender or subject, goes unchecked into email headers, so line breaks can add recipients and turn the site into a spam sender. Reject line breaks, use a proper mail library and rate limit the form.
**Usage:** "Strip newlines from the email field, or the contact form can be used to mail strangers."
**Related:** input validation, spam, rate limiting, SMTP
**Plain:** A contact form can be tricked into sending mail to many other people if the website doesn't check what is typed into it.
**Simple:** You give a secretary a note for addressing one envelope, and hidden lines on it add a hundred more recipients.

### honeypot field
**Meaning:** A form field hidden from people but present in the HTML. Simple bots fill in every field, so a value there marks the submission as spam. It is cheap and invisible to users, but smarter bots get past it.
**Usage:** "Add a honeypot to the signup form first, maybe we won't need a CAPTCHA at all."
**Related:** spam bot, CAPTCHA, form validation, rate limiting
**Plain:** It is a trap box on a form that people never see. Only automated programs fill it in, which gives them away.
**Simple:** A note only a photocopier can read says "sign here too". Whoever signs that spot isn't a person.

### Turnstile and reCAPTCHA
**Meaning:** Services that help a website tell people from bots on forms and logins. Turnstile comes from Cloudflare, reCAPTCHA from Google. The page gets a token from the service, and your server must verify it before trusting the request.
**Usage:** "The widget shows up fine, but we never verify the token on the server, so bots just post to the API directly."
**Related:** CAPTCHA, bot protection, rate limiting, honeypot field
**Plain:** These are checks that try to make sure a real person, not a program, is using a website form.
**Simple:** A doorman gives real guests a wristband, and the bar still has to look at it before serving.

### WAF for websites (web application firewall)
**Meaning:** A filter in front of a website that inspects HTTP requests and blocks suspicious ones, such as common injection patterns or abusive traffic. It is often part of a CDN or hosting service. It adds a layer of protection but doesn't fix flaws in the code.
**Usage:** "The WAF is blocking our editors because their article contains SQL examples, add an exception for the CMS route."
**Related:** reverse proxy, CDN, rate limiting, OWASP Top 10
**Plain:** A web application firewall is a guard that checks visitors' requests and turns away the ones that look like attacks.
**Simple:** A mail room opens suspicious parcels before they reach the office. The office should still lock its own cupboards.

### Helmet (security header middleware)
**Meaning:** A Node.js package, mostly used with Express, that sets security related HTTP response headers with sensible defaults, such as Content-Security-Policy and Strict-Transport-Security. The policy often needs adjusting to the scripts and resources your site really loads.
**Usage:** "We added Helmet and the analytics script stopped loading, the content security policy needs that domain."
**Related:** Content-Security-Policy, HSTS, Express, middleware
**Plain:** Helmet is a small add-on for a web server that tells browsers to be more careful with your site.
**Simple:** Like handling labels on a parcel, such as "do not open elsewhere", that the delivery service actually obeys.

### encryption at rest and in transit
**Meaning:** In transit means data is encrypted while it travels, for a website usually with HTTPS, and also between app and database. At rest means stored data such as disks and backups is encrypted. Neither protects against an app that hands data to the wrong user.
**Usage:** "The host encrypts the database at rest, but we still need TLS on the connection from the app."
**Related:** HTTPS, TLS, database backup, key management
**Plain:** Information is scrambled both while it is being sent and while it is saved, so outsiders who get hold of it can't read it.
**Simple:** Valuables travel in a locked case and are kept in a safe once they arrive.

### penetration test (pentest)
**Meaning:** An authorized, agreed attempt by security testers to break into a web application, to find weaknesses before real attackers do. Scope, time window and rules are set in writing, and the result is a report with findings and fixes.
**Usage:** "The pentest report lists two access control issues, let's fix those before the customer audit."
**Related:** OWASP Top 10, vulnerability scan, security audit, bug bounty
**Plain:** Experts are asked to attack your website on purpose, with permission, to find the holes so you can close them.
**Simple:** You hire someone to try every door and window of your shop and tell you which ones opened.

### exposed .env or .git folder
**Meaning:** A deployment mistake where private files can be downloaded by URL: .env holds secrets such as database passwords, and .git can reveal source code and history. Serve only the public folder, block dotfiles and change any secret that was exposed.
**Usage:** "The web root points at the project folder, so the .env file is downloadable. Fix it and rotate every key."
**Related:** secrets management, web root, environment variables, secret rotation
**Plain:** Private files with passwords or the program's code accidentally sit where anyone on the internet can fetch them.
**Simple:** The note with your safe combination is lying in the shop window.

### directory listing
**Meaning:** A web server setting that shows a clickable list of a folder's files when there is no index page. It can reveal backups, uploads or config files that were never meant to be found. Turn it off unless you want a public file index.
**Usage:** "Anyone can browse our uploads folder, disable directory listing on the server."
**Related:** web server, index file, autoindex, information disclosure
**Plain:** The server shows visitors a list of all files in a folder, including ones they were not supposed to know about.
**Simple:** Asking for one document and being handed the list of everything in the cabinet.

### debug mode in production
**Meaning:** Leaving a framework's development mode on for the live site, so errors show stack traces, settings or even an interactive console to visitors. It leaks information and can allow code execution. Turn it off and send details to server logs instead.
**Usage:** "The error page shows our database host, someone deployed with debug mode still on."
**Related:** stack trace, error tracking, environment variables, production
**Plain:** The live website still shows the detailed technical messages meant only for developers, which gives away inside information.
**Simple:** A restaurant serving dinner with the recipe notes, supplier bills and storeroom key on the tray.
