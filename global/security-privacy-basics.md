# Security and privacy basics

Security and privacy words every developer needs.

### cybersecurity (information security, infosec)
**Meaning:** Protecting computers, networks and data against unauthorized access, misuse, damage and outages. It combines technology, processes and people, with the usual goals of confidentiality, integrity and availability.
**Usage:** "Patching and backups are boring, but that's most of everyday cybersecurity."
**Related:** vulnerability, encryption, least privilege, incident response
**Plain:** Keeping computers and information safe from people who shouldn't get at them, change them or take them down.
**Simple:** Like looking after a house: locks, knowing who has keys, a smoke alarm and copies of important papers.

### authentication vs authorization (authn, authz)
**Meaning:** Authentication checks who someone is, for example with a password or passkey. Authorization then decides what that identity may do. A logged-in user can still be refused an action.
**Usage:** "Login works, so it's not authentication. The 403 means authorization is denying you."
**Related:** login, role-based access control (RBAC), access token, least privilege
**Plain:** First the system checks who you are. Then it checks what you're allowed to do. These are two separate steps.
**Simple:** At a hotel, showing your passport proves who you are. Your key card only opens your own room.

### login (sign-in)
**Meaning:** The process of proving your identity to an account, typically with a username and password, a passkey or an external provider. On success the system starts a session or issues a token.
**Usage:** "Rate-limit the login endpoint so nobody can hammer it with guesses."
**Related:** authentication, session, single sign-on (SSO), two-factor authentication
**Plain:** Showing an app that you are the owner of an account so it lets you in.
**Simple:** Giving your name and showing your membership card at the gym desk before you get to the machines.

### password hashing (salt)
**Meaning:** Storing only a one-way scrambled value of each password, never the password itself. A random salt per user makes equal passwords look different, and a deliberately slow algorithm such as Argon2 or bcrypt makes guessing expensive.
**Usage:** "Never store plain passwords, use a proper password hashing function with a salt."
**Related:** hash function, login, data breach, brute-force attack
**Plain:** The service keeps a scrambled fingerprint of your password that can't be turned back. At login it scrambles what you type and compares.
**Simple:** You can turn fruit into a smoothie but not back. The salt is an extra ingredient that differs for every glass.

### password manager
**Meaning:** An application that generates and stores a different strong password for every account in an encrypted vault, unlocked with one master password or device key. Many fill in logins only on the matching site.
**Usage:** "Put the team's shared logins in the password manager, not in a chat message."
**Related:** password hashing, two-factor authentication, passkey, credential stuffing
**Plain:** A locked digital safe that remembers all your passwords, so you only need to remember one.
**Simple:** A key cabinet: every door has its own key, and you only carry the one that opens the cabinet.

### two-factor authentication (2FA, MFA)
**Meaning:** Requiring a second kind of proof besides the password, such as a code from an app, a security key or a fingerprint. MFA means multi-factor authentication. A stolen password alone is then not enough.
**Usage:** "Turn on 2FA for the registry account before you publish anything."
**Related:** authentication, passkey, one-time password, phishing
**Plain:** You need two different things to get in, for example something you know and something you have.
**Simple:** A cash machine wants your card and your PIN. Finding only one of them doesn't get anyone your money.

### passkey (WebAuthn)
**Meaning:** A login credential based on a key pair: the private key stays on your device or synced keychain and the service stores only the public key. It is tied to the website, which makes it resistant to phishing. WebAuthn is the web standard behind it.
**Usage:** "Add passkey login, people can sign in with their fingerprint."
**Related:** public key and private key, two-factor authentication, phishing, biometrics
**Plain:** A passkey lets you sign in by unlocking your phone or computer instead of typing a password.
**Simple:** A key that only works when it recognizes the real front door. A fake door gets nothing from it.

### single sign-on (SSO)
**Meaning:** Signing in once with a central identity provider and then using several applications without separate passwords. It is commonly built with SAML or OpenID Connect and lets a company disable access in one place.
**Usage:** "New hires get everything through SSO, no extra accounts to create."
**Related:** identity provider, SAML, OpenID Connect, login
**Plain:** One login opens many different apps, often all the tools at a workplace.
**Simple:** A festival wristband checked once at the gate gets you to every stage without showing your ticket again.

### OAuth (sign in with)
**Meaning:** A standard that lets an app get limited access to your account at another service without seeing your password, using a token you approved. "Sign in with" buttons usually add OpenID Connect on top to prove who you are.
**Usage:** "We use OAuth to read the calendar, the user only grants that one scope."
**Related:** access token, scope, OpenID Connect, single sign-on (SSO)
**Plain:** You allow one app to do certain things with your account elsewhere, without handing it your password.
**Simple:** A valet key starts the car and parks it but doesn't open the trunk, and you keep your main key.

### access token (bearer token)
**Meaning:** A string a client sends with requests to show it has been granted access, usually limited in scope and lifetime. A bearer token works for whoever holds it, so protect it like a password.
**Usage:** "The access token expired, use the refresh token to get a new one."
**Related:** refresh token, OAuth, JWT, scope
**Plain:** A temporary digital pass that an app shows each time it asks for something.
**Simple:** A cinema ticket: whoever holds it gets in, only for that film, and it's worthless afterwards.

### JWT (JSON Web Token)
**Meaning:** A compact token format that carries claims, such as a user ID and expiry time, as JSON with a signature or encryption. Signed tokens can be checked for tampering, but anyone holding one can read its content.
**Usage:** "Don't put anything private in the JWT, it's only signed, not encrypted."
**Related:** access token, digital signature, claims, session
**Plain:** A small digital ID card saying who you are and until when it's valid, with a seal showing nobody altered it.
**Simple:** A sealed clear envelope: anyone can read the letter inside, but changing it breaks the seal.

### API key
**Meaning:** A secret string an application sends with requests so a service can identify the caller, apply limits and bill usage. It usually identifies a project or app rather than a person.
**Usage:** "Keep the API key on the server, anything in the frontend can be read by users."
**Related:** secret, environment variable, rate limiting, access token
**Plain:** A long password for programs. It tells a service which app is asking.
**Simple:** A company fuel card: the station sees which account to bill and its limit, and anyone who steals the card can use it.

### secret (credentials)
**Meaning:** Any value that grants access and must stay private, such as a password, API key, token or private key. Secrets are kept out of code and logs and are replaced if they may have leaked.
**Usage:** "That's a secret, load it from the environment and keep it out of the logs."
**Related:** secrets manager, environment variable, key rotation, API key
**Plain:** Anything that unlocks a system and therefore must not be seen by others.
**Simple:** The code to your home alarm: you don't write it on the front door or mention it in a group chat.

### leaked secret in Git
**Meaning:** A key or password that was committed to a repository. Deleting it in a later commit leaves it in the history, so it must be revoked and replaced. Secret scanning can catch it, ideally before the push.
**Usage:** "The token is in an old commit, rotate it now and clean the history after."
**Related:** key rotation, secret scanning, Git history rewrite, .gitignore
**Plain:** If a password ends up saved in the project's history, assume others may have it and change it.
**Simple:** You printed your PIN in a newsletter. Removing it from the next issue doesn't help, you need a new PIN.

### secrets manager (vault)
**Meaning:** A service that stores secrets encrypted, controls who and what may read them, records access and supports replacing them regularly. Applications fetch secrets from it at run time instead of keeping them in files.
**Usage:** "The app pulls the database password from the vault on startup."
**Related:** secret, key rotation, audit log, least privilege
**Plain:** A guarded safe that hands passwords and keys only to the programs allowed to have them.
**Simple:** A staffed key desk: you show who you are, get only the keys you're cleared for, and it's written down.

### encryption (plaintext, ciphertext)
**Meaning:** Transforming readable data, the plaintext, into unreadable ciphertext with an algorithm and a key. Only someone with the right key can reverse it. Use established libraries rather than inventing your own scheme.
**Usage:** "The backups are useless to a thief because of the encryption."
**Related:** symmetric vs asymmetric encryption, key management, hash function, end-to-end encryption
**Plain:** Encryption scrambles information so that only people with the key can read it.
**Simple:** A letter in a locked box: anyone can carry the box, only the key holder can read the letter.

### symmetric vs asymmetric encryption
**Meaning:** Symmetric encryption uses the same key to encrypt and decrypt and is fast. Asymmetric encryption uses a public and private key pair, which avoids sharing a secret in advance but is slower. Protocols like TLS combine them.
**Usage:** "Use asymmetric keys to agree on a session key, then switch to symmetric for the data."
**Related:** public key and private key, TLS, key exchange, encryption
**Plain:** One method uses one shared key for locking and unlocking. The other uses two different keys that belong together.
**Simple:** A shared house key versus a mailbox slot: anyone can drop mail in, only the owner's key gets it out.

### public key and private key
**Meaning:** A mathematically linked key pair. The public key can be shared with anyone, to verify signatures or encrypt for the owner. The private key stays secret, to sign or decrypt.
**Usage:** "Send me your public key for the server, never the private one."
**Related:** asymmetric encryption, digital signature, SSH key, certificate
**Plain:** You get two matching keys: one you hand out freely and one you keep to yourself.
**Simple:** You give out open padlocks that only you can unlock. Anyone can lock a box for you, nobody else can open it.

### digital signature
**Meaning:** A value created with a private key over some data, which anyone with the public key can check. A valid signature shows the data came from the key holder and hasn't changed. It doesn't hide the data.
**Usage:** "The installer's digital signature doesn't verify, don't run it."
**Related:** public key and private key, hash function, code signing, certificate
**Plain:** A digital seal that proves who sent something and that nobody changed it on the way.
**Simple:** A wax seal only you can make, which breaks if anyone opens the letter.

### TLS certificate (SSL certificate)
**Meaning:** A file that binds a domain name to a public key and is signed by a certificate authority. Browsers check it when connecting over HTTPS to confirm they reached the right server. SSL is the old name of TLS.
**Usage:** "The site shows a warning because the TLS certificate expired last night."
**Related:** HTTPS, certificate authority (CA), public key, Let's Encrypt
**Plain:** A website's ID card. It lets your browser check that it reached the real site before sending anything private.
**Simple:** A shop displays a license with its address, issued by an office you trust, with an expiry date.

### certificate authority (CA)
**Meaning:** An organization that checks control over a domain or identity and signs certificates for it. Operating systems and browsers ship a list of authorities they trust, so a signature from one of them is accepted.
**Usage:** "Our internal CA isn't in the container's trust store, that's why the request fails."
**Related:** TLS certificate, trust store, chain of trust, Let's Encrypt
**Plain:** A trusted office that confirms a website really belongs to whoever claims it.
**Simple:** A passport office: border guards don't know you, but they trust the office that issued your passport.

### end-to-end encryption (E2EE)
**Meaning:** Data is encrypted on the sender's device and only decrypted on the recipient's device, so the servers in between cannot read it. It doesn't protect a compromised device and may leave metadata visible.
**Usage:** "With end-to-end encryption the server only relays ciphertext, so we can't search messages there."
**Related:** encryption, public key and private key, metadata, encryption at rest and in transit
**Plain:** Only you and the person you're writing to can read the message, not even the company that delivers it.
**Simple:** A locked box the courier carries but can't open. The courier still sees who sent it and where it goes.

### encryption at rest and in transit
**Meaning:** At rest means stored data, such as databases, disks and backups, is encrypted. In transit means data is encrypted while traveling over a network, usually with TLS. Neither protects against someone using valid access.
**Usage:** "The audit asks for encryption at rest and in transit, including the backups."
**Related:** TLS, disk encryption, key management, end-to-end encryption
**Plain:** Information is scrambled both while it sits on a disk and while it is being sent somewhere.
**Simple:** Valuables locked in a safe at home, and in a locked case while you carry them across town.

### vulnerability (security hole)
**Meaning:** A flaw in software, hardware, configuration or process that an attacker could use to gain access, steal data or disrupt a service. It is found by reviews, scanners and testing and fixed by patching or reconfiguring.
**Usage:** "The scanner found a vulnerability in one of our dependencies, let's update today."
**Related:** exploit, CVE, security patch, penetration test
**Plain:** A weak spot in a system that someone with bad intentions could take advantage of.
**Simple:** A basement window that doesn't latch. Nothing has happened yet, but someone could get in.

### CVE (Common Vulnerabilities and Exposures)
**Meaning:** A public catalog that gives publicly disclosed vulnerabilities unique IDs, so vendors, scanners and teams can refer to the same issue. Severity is rated separately, often with a CVSS score.
**Usage:** "Is there a CVE for this, and does it affect the version we run?"
**Related:** vulnerability, CVSS, security patch, dependency scanning
**Plain:** A worldwide numbering system for known security holes, so everyone talks about the same one.
**Simple:** Like a recall number for a faulty car part: look it up to see whether your model is affected.

### zero-day
**Meaning:** A vulnerability that is being exploited or is publicly known before the vendor has a fix available. Until a patch arrives, teams rely on workarounds, blocking and closer monitoring.
**Usage:** "It's a zero-day, so turn the feature off until there's a patch."
**Related:** vulnerability, exploit, security patch, defense in depth
**Plain:** A security hole with no repair yet. The makers have had zero days to fix it before it became a danger.
**Simple:** Burglars learn of a lock's weakness before a replacement exists, so you add a chain for now.

### exploit
**Meaning:** Code or a technique that takes advantage of a vulnerability to make a system do something it shouldn't. A public exploit makes patching urgent, and defenders watch logs and alerts for signs of its use.
**Usage:** "There's a public exploit now, so that update can't wait until next sprint."
**Related:** vulnerability, security patch, zero-day, intrusion detection
**Plain:** The actual trick or tool that uses a weak spot to break in or cause harm.
**Simple:** The loose window latch is the weakness. The bent wire that flips it open is the exploit.

### security patch
**Meaning:** An update that fixes a vulnerability. Applying it promptly matters because attackers study published fixes and target systems that are still unpatched.
**Usage:** "Roll the security patch out to staging this morning and production this afternoon."
**Related:** vulnerability, CVE, patch management, hotfix
**Plain:** A repair for a security weakness, delivered as a software update. Installing it closes the gap.
**Simple:** The manufacturer sends a better lock part. It only helps once you've actually fitted it.

### malware (virus, ransomware)
**Meaning:** Software written to harm, spy or extort. A virus spreads by attaching itself to other files, while ransomware encrypts data and demands payment. Updates, limited rights, endpoint protection and tested backups reduce the damage.
**Usage:** "If it's ransomware, isolate the machine first and restore from a clean backup."
**Related:** phishing, antivirus, backup, endpoint protection
**Plain:** Any program made to do damage. Ransomware, for example, locks your files and asks for money.
**Simple:** A stranger sneaks into your home, changes the locks on your cupboards and wants payment for the key.

### phishing
**Meaning:** Fraudulent messages or websites that pose as a trusted sender to get passwords, codes or payments, or to make someone open a harmful file. Checking the real address, reporting suspicious mail and phishing-resistant logins help.
**Usage:** "That password reset mail is phishing, look at the sender's domain."
**Related:** social engineering, passkey, two-factor authentication, spoofing
**Plain:** Fake emails or messages that pretend to be from someone you trust so you give away your login.
**Simple:** A caller claiming to be your bank asks for your PIN "to protect your account". The real bank never does.

### social engineering
**Meaning:** Manipulating people into revealing information or granting access, using urgency, authority or helpfulness instead of technical flaws. Training, clear verification steps and a no-blame reporting culture counter it.
**Usage:** "Someone rang the helpdesk posing as a manager, classic social engineering."
**Related:** phishing, security awareness, pretexting, authentication
**Plain:** Tricking a person into opening the door, rather than breaking the lock.
**Simple:** Someone in a work jacket carrying a big box asks you to hold the office door, and you do.

### brute-force attack (credential stuffing)
**Meaning:** Trying large numbers of passwords or keys until one works. Credential stuffing reuses username and password pairs leaked elsewhere. Rate limits, lockouts, MFA and unique passwords stop or slow it, and spikes of failed logins reveal it.
**Usage:** "Thousands of failed logins from one range, looks like credential stuffing."
**Related:** rate limiting, two-factor authentication, password manager, audit log
**Plain:** An attacker keeps guessing passwords automatically, sometimes using ones stolen from other websites.
**Simple:** Trying every key on a huge ring at one door. A guard who stops you after five tries spoils the plan.

### DDoS attack (distributed denial of service)
**Meaning:** Flooding a service with traffic or requests from many sources so real users can't reach it. It shows up as a sudden load spike and is mitigated with CDNs, filtering, rate limiting and provider protection.
**Usage:** "This traffic isn't a launch success, it's a DDoS, turn on the protection mode."
**Related:** rate limiting, CDN, botnet, availability
**Plain:** So much fake traffic is sent to a website that real visitors can't get through.
**Simple:** Hundreds of people crowd a small shop doorway with no intention of buying, so actual customers stay outside.

### cross-site scripting (XSS)
**Meaning:** A vulnerability where attacker-supplied content runs as script in other users' browsers because a site inserts it into a page unsafely. Output escaping and sanitizing allowed HTML prevent it, and a Content Security Policy limits the damage.
**Usage:** "We render that comment as raw HTML, which is an XSS hole."
**Related:** input sanitization, Content Security Policy, escaping, injection
**Plain:** A website accidentally treats text someone typed as instructions, which then run in other visitors' browsers.
**Simple:** A noticeboard where a pinned note isn't just read: everyone who sees it has to do what it says.

### man-in-the-middle attack (MITM)
**Meaning:** Someone secretly sits between two parties and reads or alters their traffic while each believes they talk directly to the other. TLS with proper certificate checks prevents it, and certificate warnings are a sign to stop.
**Usage:** "Disabling certificate checks opens us to a man-in-the-middle attack."
**Related:** TLS certificate, HTTPS, certificate pinning, encryption
**Plain:** A hidden person in the middle of your connection can listen in or change messages unless they are properly protected.
**Simple:** A messenger who opens your letters, rewrites them, reseals them and delivers them as if nothing happened.

### OWASP Top 10
**Meaning:** A regularly updated list from the Open Worldwide Application Security Project of major security risks in web applications, such as broken access control and injection. Teams use it as a baseline for training and reviews.
**Usage:** "Let's check the new endpoints against the OWASP Top 10 in review."
**Related:** injection, broken access control, penetration test, secure coding
**Plain:** A well-known list of the ten biggest kinds of security mistakes in websites, kept by a nonprofit group.
**Simple:** Like a checklist of the most common causes of house fires: a good place to start looking.

### penetration test (pentest)
**Meaning:** An authorized, scoped exercise in which testers try to break into a system the way an attacker might, then report what they found and how to fix it. Written permission comes first.
**Usage:** "The pentest found we could see other customers' invoices by changing an ID."
**Related:** ethical hacking, vulnerability, red team, security audit
**Plain:** Experts are hired to try to break in, so the weak spots are found by friends before enemies.
**Simple:** You ask a locksmith to try getting into your house and tell you which door gave way.

### bug bounty
**Meaning:** A program that pays or credits outside researchers for reporting vulnerabilities within stated rules and scope. It complements testing and needs someone to triage and answer reports.
**Usage:** "That report came in through the bug bounty, triage it today."
**Related:** responsible disclosure, ethical hacking, vulnerability, triage
**Plain:** A company offers rewards to people who find security problems and report them properly.
**Simple:** A finder's reward: spot a broken fence in the park, tell the caretaker and get paid for it.

### ethical hacking (white hat)
**Meaning:** Using attacker techniques with the owner's permission to find and report weaknesses. White hats stay within an agreed scope, protect the data they encounter and help get problems fixed.
**Usage:** "Ethical hacking without written permission is just hacking."
**Related:** penetration test, bug bounty, responsible disclosure, red team
**Plain:** People who test security by trying to break in, with permission, in order to make things safer.
**Simple:** A hired tester climbs the wall the company asked about, then reports how to stop others doing the same.

### responsible disclosure
**Meaning:** Reporting a vulnerability privately to the owner and allowing reasonable time for a fix before details are published. It is also called coordinated disclosure.
**Usage:** "Our security page explains responsible disclosure and where to send reports."
**Related:** bug bounty, CVE, vulnerability, security advisory
**Plain:** If you find a security hole, you quietly tell the people who can fix it before telling the world.
**Simple:** You notice a neighbor's spare key in plain sight and tell them, not the whole street.

### least privilege
**Meaning:** Giving each user, service and process only the permissions it needs for its job, and only as long as needed. It limits what a mistake or a stolen account can damage.
**Usage:** "The report job only needs read access, least privilege, remember."
**Related:** role-based access control (RBAC), authorization, zero trust, service account
**Plain:** Everyone gets just enough access to do their work and nothing more.
**Simple:** The dog walker gets a key to the front door, not to the safe.

### role-based access control (RBAC)
**Meaning:** Permissions are attached to roles such as admin, editor or viewer, and users or services are assigned roles. This is easier to manage and audit than granting rights one person at a time.
**Usage:** "Don't add her permissions one by one, give her the editor role."
**Related:** authorization, least privilege, permissions, audit log
**Plain:** What you can do depends on your role in the system, not on a personal list.
**Simple:** In a theater, ushers, actors and technicians each get the keys that come with their job.

### zero trust
**Meaning:** A security approach that trusts no request just because it comes from inside the network. Every access is authenticated, authorized and encrypted, based on identity, device and context.
**Usage:** "Under zero trust, being on the office Wi-Fi no longer gets you into the admin panel."
**Related:** least privilege, authentication, network segmentation, single sign-on (SSO)
**Plain:** Nobody is trusted automatically, even inside the company. Each request has to prove itself.
**Simple:** A building where every room checks your badge, instead of only the front entrance.

### sandbox
**Meaning:** An isolated environment that limits what code can access, such as files, network or other processes. It is used to run untrusted or experimental code without putting the real system at risk.
**Usage:** "Run that unknown script in a sandbox with no network access."
**Related:** virtual machine, container, permissions, isolation
**Plain:** A fenced-off play area for software where it can't harm the rest of the computer.
**Simple:** A child's sandpit: dig and make a mess inside it, and the garden stays as it was.

### security by obscurity
**Meaning:** Relying on attackers not knowing how something works or where it is, such as a hidden admin URL, as the protection. It may slow someone down but is no substitute for real authentication and encryption.
**Usage:** "A secret URL isn't access control, that's security by obscurity."
**Related:** authentication, Kerckhoffs's principle, defense in depth, encryption
**Plain:** Hoping something stays safe only because nobody knows about it. Once someone finds it, there is no protection.
**Simple:** Hiding the house key under the doormat and leaving it at that.

### defense in depth
**Meaning:** Using several independent layers of protection, such as input checks, access control, network rules, monitoring and backups, so that one failure doesn't expose everything.
**Usage:** "The firewall is not enough, we want defense in depth with checks in the app too."
**Related:** least privilege, firewall, zero trust, monitoring
**Plain:** Having more than one safeguard, so if one fails another still holds.
**Simple:** A castle with a moat, a wall, a locked keep and a guard. Crossing the water isn't the end.

### supply chain attack
**Meaning:** Compromising something victims trust and pull in, such as a package, build tool, update server or vendor, to reach them indirectly. Pinned versions, verified signatures, dependency review and protected build accounts reduce the risk.
**Usage:** "A maintainer account got hijacked, check whether we installed the bad release."
**Related:** dependency, lock file, code signing, software bill of materials
**Plain:** Instead of attacking you directly, someone tampers with a tool or ingredient you already trust.
**Simple:** Nobody breaks into your kitchen. The spoiled ingredient arrives sealed from your usual supplier.

### audit log (audit trail)
**Meaning:** A record of security-relevant actions showing who did what, to what and when. It is protected against changes and used to investigate incidents and prove compliance.
**Usage:** "Check the audit log to see who changed that permission."
**Related:** logging, accountability, compliance, monitoring
**Plain:** A diary of important actions in a system, so you can later find out who did what.
**Simple:** The sign-out sheet for the company van: who took it, when, and when it came back.

### CAPTCHA
**Meaning:** A challenge or background check meant to tell humans from automated programs, used against spam and mass sign-ups. It adds friction, can exclude people with disabilities and isn't a complete defense against bots.
**Usage:** "Bots are flooding the signup form, add a CAPTCHA there but not on every page."
**Related:** bot protection, rate limiting, accessibility, spam
**Plain:** The little test that asks you to show you're a person and not a program, for example by picking pictures.
**Simple:** A gate with a puzzle that most people solve quickly and many simple robots can't.

### GDPR (data protection law)
**Meaning:** The General Data Protection Regulation, the European Union law on processing personal data. It requires a legal basis, limits what is collected and gives people rights such as access and deletion, also affecting many companies outside the EU.
**Usage:** "Under GDPR we need a way to delete a user's data when they ask."
**Related:** personal data, consent, privacy policy, anonymization
**Plain:** European rules on how organizations may use information about people, and what rights those people have over it.
**Simple:** If a shop keeps a card about you, you may ask to see it, correct it or often have it thrown away.

### privacy policy (cookie banner)
**Meaning:** A privacy policy states what personal data a service collects, why, who gets it and what users can do. A cookie banner asks for consent where the law requires it, typically for tracking rather than strictly necessary cookies.
**Usage:** "We added a new analytics tool, so the privacy policy and cookie banner need updating."
**Related:** GDPR, consent, cookie, tracking
**Plain:** The page explaining what a website does with your information, and the popup asking your permission to track you.
**Simple:** A sign at a shop door says cameras are recording and why, and for extras the shop asks you first.

### anonymization vs pseudonymization
**Meaning:** Anonymization changes data so people can no longer reasonably be identified. Pseudonymization replaces identifiers with codes that can be linked back using extra information, so under GDPR it still counts as personal data.
**Usage:** "Hashed email addresses are pseudonymization, not anonymization."
**Related:** personal data, GDPR, data masking, hash function
**Plain:** One removes the link to a person for good. The other swaps names for codes that someone can still trace back.
**Simple:** A survey with no names at all versus one with numbers, where a locked list says who is which number.

### SOC 2 and ISO 27001
**Meaning:** Two common ways to show that a company manages security. SOC 2 is an auditor's report on controls against criteria such as security and availability. ISO 27001 is a certifiable international standard for an information security management system.
**Usage:** "Big customers keep asking for SOC 2 or ISO 27001 before they sign."
**Related:** compliance, audit, security policy, risk management
**Plain:** Checks by independent outsiders that a company takes care of security in an organized way.
**Simple:** Like a hygiene inspection for a café: an outsider checks the routines so customers don't have to.

### data breach
**Meaning:** An incident in which protected or personal data is accessed, copied or exposed by someone not authorized to do so. It calls for containment, investigation and often notifying authorities and affected people.
**Usage:** "A public storage bucket is enough to cause a data breach."
**Related:** incident response, personal data, encryption, GDPR
**Plain:** Private information gets into the wrong hands, whether through an attack or a mistake.
**Simple:** A filing cabinet of customer records is left on the sidewalk, and strangers have been looking through it.

### input sanitization
**Meaning:** Removing or neutralizing dangerous parts of untrusted input before it is used, such as stripping unsafe HTML. It goes together with validation, escaping output for its destination and parameterized queries.
**Usage:** "Sanitize the HTML from the editor before we store or show it."
**Related:** input validation, escaping, cross-site scripting (XSS), SQL injection
**Plain:** Cleaning up what users type so it can't be mistaken for commands.
**Simple:** Washing vegetables from outside before they go into your food, so you don't cook the dirt.
