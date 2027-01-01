# Authentication and Authorisation

Identity, sessions, OAuth 2.0, OpenID Connect, tokens, MFA, passkeys, and access control models.

### Authentication (AuthN)
**Meaning:** Proving who a user or client is, for example with a password, a passkey, or a token. It answers identity, not permissions.
**Usage:** "AuthN passed, the session was issued, the 403 is an authorisation problem."
**Related:** authorisation, identity, credential
**Plain:** Proving who a user or app is, for example with a password, a passkey or a token. It settles identity only, not what that person is allowed to do.
**Simple:** A guard checks your ID at the office door. That proves who you are, but not which rooms you may enter.

### Authorisation (AuthZ)
**Meaning:** Deciding what an already-authenticated principal may do to a specific resource. It is checked per action and per object, not once at login.
**Usage:** "The user is authenticated but not authorised to refund that order."
**Related:** authentication, RBAC, ABAC, policy
**Plain:** Deciding what an already signed-in user may do to a specific thing. The check happens for each action and each item, not just once when they sign in.
**Simple:** You're inside the office, but your key card opens only your own team's room, not the finance room.

### Identity provider (IdP)
**Meaning:** The service that authenticates users and issues tokens or assertions about them, such as an enterprise directory. Applications trust the IdP instead of storing passwords.
**Usage:** "Delegate login to the IdP, the app never sees the password."
**Related:** SSO, OIDC, SAML, federation
**Plain:** A service that checks who users are and hands out signed proof of it to other apps. Those apps trust that proof instead of storing passwords themselves.
**Simple:** You tap "Sign in with Google" on a game. Google checks your password; the game only gets told it's you.

### Credential
**Meaning:** The secret or proof a principal presents, such as a password, private key, or token. Credentials are verified, never merely displayed.
**Usage:** "Rotate the credential, it was printed in a debug log."
**Related:** password hash, token, secret
**Plain:** The secret or proof someone shows to prove who they are, such as a password, a private key or a token. The receiver checks it, rather than just trusting it on sight.
**Simple:** Your house key is the proof you live there. The lock tests it; just waving it at the door does nothing.

### OAuth 2.0
**Meaning:** The authorisation framework where a client obtains access tokens from an authorisation server to call APIs on a user's behalf. It defines flows, not identity.
**Usage:** "OAuth 2.0 gives the app a scoped token, it does not tell it who the user is."
**Related:** OIDC, access token, grant type, PKCE
**Plain:** A standard way for an app to get permission tokens from a trusted login service so it can use another service for you. It handles permission, not who you are.
**Simple:** A photo printing app asks to read your cloud photos. You approve, and it gets a pass to read photos, nothing else.

### Grant type
**Meaning:** The OAuth 2.0 flow used to obtain a token: authorisation code, client credentials, device code, and others. The flow must match the client type.
**Usage:** "Browser apps use the authorisation code grant with PKCE, never the implicit flow."
**Related:** OAuth 2.0, authorisation code flow, PKCE
**Plain:** One of several set ways, in the OAuth permission standard, for an app to get a token. Which way to use depends on the kind of app asking.
**Simple:** A website, a smart TV and a background program each get their pass through a different door, matched to what they can do.

### Authorisation code flow
**Meaning:** The OAuth flow where the browser is redirected to consent and returns with a short-lived code the app exchanges server-side for tokens. It is the default for web apps.
**Usage:** "The code is single-use, exchange it on the server immediately."
**Related:** grant type, PKCE, client secret
**Plain:** The browser sends you to a login service to approve access, then back with a short-lived one-time code. The app's server trades that code for access passes (tokens); most web apps use this.
**Simple:** At a coat check you get a paper ticket. Behind the counter, staff swap that ticket for your coat.

### PKCE (Proof Key for Code Exchange)
**Meaning:** An OAuth extension where the client sends a hashed code challenge with the authorisation request and the plain verifier at exchange. It stops code interception on public clients.
**Usage:** "`code_challenge` plus PKCE means a stolen code is useless without the verifier."
**Related:** authorisation code flow, code verifier, code challenge
**Plain:** An add-on to the OAuth code flow: the app sends a scrambled check value first, then the original secret when trading the code. A stolen code is then useless without that secret.
**Simple:** You tear a ticket in half and keep one piece. Only someone with the matching half can collect the prize.

### Client credentials grant
**Meaning:** The OAuth flow where a confidential client requests a token using only its own credentials, with no user involved. It is for service-to-service calls.
**Usage:** "The worker uses client credentials to fetch its scoped token."
**Related:** grant type, access token, scope
**Plain:** A way for one program to get a token using only its own secret, with no person signing in. It is meant for services talking to other services.
**Simple:** A delivery robot badges into the warehouse with its own card. No person logs in for it.

### Device code flow
**Meaning:** An OAuth flow for devices without a browser, where the user approves on a separate device using a code. TVs and CLI tools use it.
**Usage:** "Poll with the device code until the user approves on their phone."
**Related:** grant type, polling, user code
**Plain:** A sign-in method for devices without a proper browser: the device shows a short code, and you approve it on another device, like your phone.
**Simple:** Your TV shows "Go to the site and enter ABCD". You type it on your phone, and the TV signs in.

### Implicit flow (deprecated)
**Meaning:** The old OAuth flow that returned tokens directly in the redirect URL fragment. It leaked tokens into history and logs and is deprecated in favour of the code flow with PKCE.
**Usage:** "Migrate off the implicit flow, tokens in the URL fragment are a leak."
**Related:** grant type, PKCE, authorisation code flow
**Plain:** An old OAuth method that put tokens straight into the web address after login. They leaked into browser history and logs, so it was replaced by the code flow with PKCE.
**Simple:** Writing your locker combination on the outside of an envelope: anyone who handles it can read it.

### Access token
**Meaning:** The short-lived bearer credential presented to an API to prove authorisation for a scope. It is not an identity proof by itself.
**Usage:** "The access token expired mid-request, refresh silently and retry once."
**Related:** refresh token, JWT, scope, bearer token
**Plain:** A short-lived pass an app shows to a service to prove it may do certain things. It shows permission, not who the user is by itself.
**Simple:** A day pass at a theme park lets you on the rides until tonight, but it has no name on it.

### Refresh token
**Meaning:** The long-lived credential used to obtain new access tokens without re-authentication. It must be stored carefully and rotated, because compromise yields persistent access.
**Usage:** "Rotate the refresh token on every use and reuse-detect the old one."
**Related:** access token, token rotation, token revocation
**Plain:** A long-lived pass used to get fresh short-lived passes without signing in again. It must be stored safely and replaced, since a stolen one gives lasting access.
**Simple:** A season ticket lets you collect a new day wristband each morning without queueing at the main desk again.

### ID token
**Meaning:** The OpenID Connect token carrying authenticated identity claims about the user, signed by the issuer. It is for the client, never sent to APIs.
**Usage:** "Read the user's name from the ID token, send the access token to the API."
**Related:** OIDC, JWT, claims
**Plain:** A signed token from a login service that tells the app who the user is, such as their name or email. The app reads it itself and never sends it on to other services.
**Simple:** A name badge you get at a conference desk: it tells the organizer who you are, but doesn't open any doors.

### Bearer token
**Meaning:** A token whose mere possession authorises the call: whoever presents it is trusted. It must travel only over TLS and be short-lived.
**Usage:** "It is a bearer token, so a log leak is a full credential leak."
**Related:** access token, TLS, token lifetime
**Plain:** A token where simply having it is enough: whoever shows it is trusted. So it must be sent only over encrypted connections and expire quickly.
**Simple:** A concert ticket with no name. Whoever holds it walks in, so if you drop it, the finder gets your seat.

### Scope (OAuth scope)
**Meaning:** A named permission requested with a token request, such as `read:orders` or `openid`. The server grants at most the requested, allowed subset.
**Usage:** "Request only the scopes you call with, extra scopes widen the blast radius."
**Related:** OAuth 2.0, least privilege, consent
**Plain:** A named permission an app asks for along with a token, like reading orders. The login service grants at most what was asked and allowed.
**Simple:** A babysitter's key opens the front door and kitchen, not the safe. The note lists exactly which rooms.

### Consent screen
**Meaning:** The authorisation server page where the user approves the requested scopes for a client application. It is the trust boundary the user actually sees.
**Usage:** "The consent screen lists the scopes, so do not ask for `offline_access` lightly."
**Related:** OAuth 2.0, scope, authorisation server
**Plain:** The page on a login service where you approve which permissions an app gets. It is the one point where you, the user, see and decide what to share.
**Simple:** A pop-up says "This quiz app wants your name and friend list". You tap Allow or Cancel.

### Authorisation server
**Meaning:** The OAuth/OIDC service that authenticates users, obtains consent, and issues tokens. It holds the signing keys clients verify against.
**Usage:** "Publish the JWKS from the authorisation server so clients can verify tokens."
**Related:** OAuth 2.0, OIDC, JWKS
**Plain:** The service that signs users in, asks them to approve permissions, and hands out tokens. It holds the signing keys that other apps use to check those tokens.
**Simple:** The passport office checks who you are and stamps your passport. Border guards compare the stamp with the office's official seal.

### Resource server
**Meaning:** The API that accepts access tokens and enforces the scopes and claims on each request. It validates issuer, audience, expiry, and signature.
**Usage:** "The resource server rejects tokens minted for a different audience."
**Related:** OAuth 2.0, audience claim, JWT validation
**Plain:** The service that receives tokens with each request and checks them: who issued it, who it's for, whether it expired, and its signature. Then it allows only the permitted actions.
**Simple:** A bouncer reads your wristband: right club, tonight's date, real stamp. Only then does he let you into the right area.

### OpenID Connect (OIDC)
**Meaning:** The identity layer on OAuth 2.0 that adds an ID token, standard claims like `email` and `name`, discovery, and userinfo. It answers who the user is.
**Usage:** "OIDC discovery gives us the issuer's endpoints and keys in one document."
**Related:** OAuth 2.0, ID token, discovery document
**Plain:** A layer on top of OAuth that adds a signed ID token and standard details like email and name, so apps learn who the user is, not just what they may do.
**Simple:** Besides handing the app a pass, the login service now adds a name tag saying who you are.

### Discovery document
**Meaning:** The `/.well-known/openid-configuration` JSON an OIDC issuer publishes: endpoints, supported grants, algorithms, and the JWKS URI. Clients bootstrap trust from it.
**Usage:** "Fetch the discovery document once, then cache the issuer's keys."
**Related:** OIDC, JWKS, issuer
**Plain:** A public file a login service puts at a fixed web address listing its addresses, supported methods and where its keys live. Apps read it to set themselves up.
**Simple:** A shop's front-door sign lists opening hours, the entrance and where to pay, so newcomers know how everything works.

### JWKS (JSON Web Key Set)
**Meaning:** The published set of public keys, identified by `kid`, that verifies tokens from an issuer. Rotation adds new keys before retiring old ones.
**Usage:** "The `kid` in the header picks the key out of the JWKS."
**Related:** JWT, signing key, key rotation
**Plain:** A published list of public keys, each with an ID, that apps use to check that a login service's tokens are real. New keys are added before old ones are removed.
**Simple:** A bank posts sample signatures of each manager. A label on each check tells you which sample to compare against.

### JWT (JSON Web Token)
**Meaning:** A compact signed token of three base64url parts: header, payload claims, and signature. Common formats are JWS (signed) and JWE (encrypted).
**Usage:** "Verify the JWT signature and `exp` on every request, decoding is not verifying."
**Related:** claims, JWS, bearer token, signature
**Plain:** A compact token made of three encoded parts: a header, a set of statements about the user, and a signature that shows nobody changed it.
**Simple:** A sealed envelope with a label, a note inside, and a wax seal. A broken seal means someone tampered with it.

### JWS (JSON Web Signature)
**Meaning:** The signed form of a JWT where integrity and origin are proven by the signature but the payload is readable by anyone. A JWT is not encrypted just because it is signed.
**Usage:** "A JWS is tamper-evident, not confidential, never put secrets in claims."
**Related:** JWT, JWE, signature
**Plain:** A signed token whose contents anyone can read, but whose signature proves who made it and that it wasn't changed. Being signed doesn't make it secret.
**Simple:** A postcard with your signature: anyone can read the message, but nobody can change it without it showing.

### JWE (JSON Web Encryption)
**Meaning:** A JWT whose payload is encrypted for a specific recipient, so claims stay confidential. It is rarer than JWS because APIs usually need only integrity.
**Usage:** "We use JWE when the token itself carries sensitive claims."
**Related:** JWT, JWS, encryption
**Plain:** A token whose contents are scrambled so only the intended receiver can read them. It's less common, since most services just need to know it wasn't changed.
**Simple:** A locked letter box only the recipient has the key to. The mail carrier sees the box, not the letter.
### Claims
**Meaning:** The name/value statements inside a token or assertion: `sub`, `iss`, `aud`, `exp`, `scope`, custom fields. Each claim has a validator and a consumer.
**Usage:** "Check `aud` first, half our rejects were tokens for the wrong service."
**Related:** JWT, standard claims, custom claims
**Plain:** The individual statements inside a token, such as who it's about, who made it, who it's for, and when it expires. Each one gets checked by whoever relies on it.
**Simple:** A concert wristband says the band, the date and "VIP". The guard checks each line before letting you in.

### Standard claims (registered claims)
**Meaning:** The JWT claims defined by the specs: `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`. `exp` is seconds since the epoch and is mandatory in practice.
**Usage:** "Reject when `exp` is missing, an undated token never dies."
**Related:** claims, JWT, expiry
**Plain:** The standard set of statements defined for tokens, such as issuer, subject, audience and expiry time. The expiry is effectively required in practice.
**Simple:** Every parcel label has the same boxes: from, to, and a deliver-by date. A label without a date gets refused.

### Issuer (iss)
**Meaning:** The token's `iss` claim, the exact identifier of the authority that minted it. Validation compares it byte-for-byte, including trailing slashes.
**Usage:** "The trailing slash on `iss` broke validation until we copied it exactly."
**Related:** claims, discovery document, audience
**Plain:** The part of a token naming exactly who created it. Checkers compare it character by character, so even a missing slash at the end makes it fail.
**Simple:** A letter signed "Ms. Lee" when you expected "Ms Lee". The strict secretary rejects it over the dot.

### Audience (aud)
**Meaning:** The `aud` claim naming the intended recipient service. A token for one audience must be rejected by every other service.
**Usage:** "Always validate `aud`, otherwise a token for billing calls the admin API."
**Related:** claims, issuer, resource server
**Plain:** The part of a token naming which service it is meant for. Every other service must refuse it.
**Simple:** A movie ticket for Screen 3 gets you into Screen 3 only. Screen 5's usher turns you away.

### Subject (sub)
**Meaning:** The `sub` claim identifying the principal the token is about, stable and unique at the issuer. It is usually an opaque id, not an email.
**Usage:** "Key the account on `sub`, emails change and get reused."
**Related:** claims, user id, identity
**Plain:** The part of a token that names who it is about. It stays the same and is unique for that login service, usually a random ID rather than an email.
**Simple:** Your library card number stays the same even if you change your email or name.

### Expiry (exp)
**Meaning:** The time after which a token is invalid, and the reason access tokens are short-lived. Clocks must be reasonably synchronised to validate it.
**Usage:** "Five minutes of `exp` plus a refresh beats a day-long token in a cookie."
**Related:** claims, refresh token, clock skew
**Plain:** The time after which a token stops working. Access tokens are kept short-lived for safety, and computer clocks need to roughly agree to check it.
**Simple:** A parking ticket valid until 3 pm. At 3:01 the warden says it no longer counts.

### Token lifetime
**Meaning:** How long a token remains valid, set by the issuer per grant and client. Shorter lifetimes shrink the window but increase refresh traffic.
**Usage:** "Shorten the token lifetime instead of building a revocation list."
**Related:** expiry, refresh token, revocation
**Plain:** How long a token stays valid, set by whoever issues it. Shorter lifetimes limit the damage of a stolen token but mean renewing it more often.
**Simple:** A hotel key card that works one day instead of a week. Losing it matters less, but you visit reception more.

### Session cookie
**Meaning:** A cookie carrying an opaque session identifier that the server resolves to server-side session state. The cookie holds a reference, not the data.
**Usage:** "The session cookie is just an id, all state lives on the server."
**Related:** session, cookie attributes, CSRF
**Plain:** A cookie holding only a random ID. The server looks that ID up to find your login details stored on its side, so the cookie itself contains no personal data.
**Simple:** A cloakroom ticket with a number. The coat stays behind the counter; the ticket just points to it.

### Session
**Meaning:** The server-side record of an authenticated user's state between requests, keyed by a session id. It can be revoked instantly, unlike a self-contained token.
**Usage:** "Deleting the session logs the user out everywhere, no token chase needed."
**Related:** session cookie, session fixation, idle timeout
**Plain:** The record a server keeps about a signed-in user between requests, found by a session ID. The server can delete it at once, instantly logging the user out.
**Simple:** The front desk keeps a list of guests checked in. Cross your name off, and your key card stops working.

### Session fixation
**Meaning:** An attack where the attacker sets a known session id before login and the app keeps it afterwards, so the victim's authenticated session is known. Regenerating the id at login prevents it.
**Usage:** "Rotate the session id at login or you are open to session fixation."
**Related:** session, session cookie, authentication
**Plain:** An attack where someone plants a known session ID in a victim's browser before login, and the app keeps it after login, so the attacker shares the session. A new ID at login prevents it.
**Simple:** Someone hands you a locker key they copied. You use that locker, and they open it too. Getting a new lock at check-in stops this.

### Idle timeout
**Meaning:** Forcing re-authentication after a period without activity, separate from the absolute session lifetime. It limits an unattended logged-in browser.
**Usage:** "Idle timeout at 15 minutes on the admin console, absolute at eight hours."
**Related:** session, absolute timeout, re-authentication
**Plain:** Signing someone out after a stretch with no activity, separate from the overall time limit. It protects a logged-in screen left unattended.
**Simple:** Your banking app logs you out after you leave your phone on the table untouched for a while.

### Absolute timeout
**Meaning:** The maximum lifetime of a session regardless of activity. It bounds even a continuously used session.
**Usage:** "Even active users re-authenticate at the absolute timeout."
**Related:** idle timeout, session, token lifetime
**Plain:** The maximum time a session can last, no matter how active the user is. After it, everyone signs in again.
**Simple:** A theme park closes at midnight. Even if you're still riding, everyone leaves at closing time.

### SAML (Security Assertion Markup Language)
**Meaning:** The enterprise federation protocol where an IdP sends a signed XML assertion to a service provider over a browser redirect or POST. It predates OIDC and dominates corporate SSO.
**Usage:** "The enterprise customer uses SAML, the assertion is signed XML."
**Related:** SSO, federation, assertion, service provider
**Plain:** An older standard companies use so a login service can send a signed statement about a user to an app, passed through the browser. It is common for workplace single sign-on.
**Simple:** Your office login service hands your browser a signed note saying who you are, and the payroll site trusts the note.

### Assertion (SAML assertion)
**Meaning:** The signed XML statement from an IdP containing the subject, conditions, and attributes or groups. The service provider validates signature and audience before trusting it.
**Usage:** "Validate the assertion's `NotOnOrAfter` and signature every login."
**Related:** SAML, service provider, federation
**Plain:** A signed statement from a login service naming the user, conditions like a time limit, and details such as their groups. The app checks the signature and recipient before trusting it.
**Simple:** A signed letter from the school office saying who you are and which club you belong to, valid until Friday.

### Service provider (SP)
**Meaning:** In SAML, the application that consumes assertions and establishes its own session for the user. The IdP is the identity provider on the other side.
**Usage:** "As service provider we trust assertions only from the configured IdP."
**Related:** SAML, identity provider, SSO
**Plain:** In SAML, the app that receives signed statements from the login service and then starts its own signed-in session for the user.
**Simple:** The gym reads the signed letter from your employer and gives you your own gym pass.

### SSO (Single Sign-On)
**Meaning:** Authenticating once at an identity provider and being signed in to many applications that trust it. The mechanism is federation, not a shared password.
**Usage:** "SSO means one IdP login opens the wiki, the CRM, and billing."
**Related:** SAML, OIDC, federation, identity provider
**Plain:** Signing in once at a central login service and then being signed in to many apps that trust it. It works through trust between services, not by sharing one password.
**Simple:** You log in to your school account once in the morning, and email, homework and the library all open without asking again.

### Federation (identity federation)
**Meaning:** The trust relationship where one organisation's IdP vouches for its users to another organisation's applications. Metadata exchange establishes the keys and endpoints.
**Usage:** "Federate with the customer's IdP instead of provisioning local accounts."
**Related:** SSO, SAML, OIDC, trust
**Plain:** A trust arrangement where one organisation's login service vouches for its people to another organisation's apps. They exchange keys and addresses to set this up.
**Simple:** A partner gym lets you in because your own gym vouches for you. You never sign up at the second gym.

### MFA (Multi-Factor Authentication)
**Meaning:** Requiring two or more factor types to sign in: something you know, have, or are. A second password-like secret is not a second factor.
**Usage:** "Password plus a passkey satisfies MFA, two passwords do not."
**Related:** factor, authenticator app, passkey, step-up authentication
**Plain:** Signing in with two or more different kinds of proof: something you know, something you have, or something you are. Two passwords still count as only one kind.
**Simple:** You type your PIN at the cash machine and insert your card. Knowing the PIN alone isn't enough.

### Factor (authentication factor)
**Meaning:** One category of proof: knowledge, possession, or inherence. Assurance comes from combining categories, not duplicating one.
**Usage:** "A code by email and a backup code are the same factor, know-how."
**Related:** MFA, possession factor, knowledge factor
**Plain:** One kind of proof used to sign in: something you know, something you have, or something you are. Security comes from mixing kinds, not repeating one.
**Simple:** A password and a fingerprint are two kinds. Two passwords are still the same kind.

### TOTP (Time-based One-Time Password)
**Meaning:** Codes derived from a shared secret and the current time window, shown by authenticator apps. The secret enrolment step is the security-critical part.
**Usage:** "TOTP codes are six digits because the window, not the length, is the control."
**Related:** MFA, authenticator app, OTP
**Plain:** Short codes made from a secret shared with an app and the current time, so each code works only briefly. Setting up the shared secret safely is the most important part.
**Simple:** An app on your phone shows a new six-digit number every few moments. You type it in before it changes.

### Authenticator app
**Meaning:** An app generating TOTP codes or approving prompts from a shared secret or key pair. Push approval is vulnerable to fatigue attacks without number matching.
**Usage:** "Number matching in the authenticator app stopped the fatigue approvals."
**Related:** TOTP, MFA, push fatigue
**Plain:** An app on your phone that shows changing sign-in codes or asks you to approve logins. Approval pop-ups can be abused by spamming users until they tap yes, unless they must match a number.
**Simple:** Your phone asks, "Is this you signing in? Pick the number shown on screen: 42". A random pop-up can't trick you.

### Step-up authentication
**Meaning:** Requiring stronger authentication for a sensitive action than for ordinary browsing, such as a passkey check before changing payout details. It is scoped to the action.
**Usage:** "Step-up with a fresh passkey before showing the payment method."
**Related:** MFA, re-authentication, risk-based authentication
**Plain:** Asking for stronger proof right before a risky action than for normal browsing, like a fresh passkey check before changing payout details. It applies only to that action.
**Simple:** You browse your bank app freely, but sending money makes it ask for your fingerprint again.

### Passkey
**Meaning:** A WebAuthn credential backed by an asymmetric key pair, the private key held by the authenticator or device. Sign-in is phishing-resistant because the origin is bound into the signature.
**Usage:** "Passkeys remove the password entirely, the site gets a public key."
**Related:** WebAuthn, public key credential, discoverable credential
**Plain:** A sign-in method that replaces passwords with a key pair: the private key stays on your device. Each sign-in is tied to the real site, so fake sites can't use it.
**Simple:** You unlock a site with your phone's fingerprint. A look-alike scam site asks, but your phone refuses to answer it.

### WebAuthn (Web Authentication API)
**Meaning:** The browser API for creating and asserting passkeys with `navigator.credentials`, keyed to the site's origin. Phishing sites cannot collect a reusable secret from it.
**Usage:** "WebAuthn binds the credential to our origin, so lookalike domains get nothing."
**Related:** passkey, credential creation, assertion
**Plain:** The browser feature websites use to create and use passkeys. Each key is tied to the exact site, so a fake site can't collect anything it could reuse.
**Simple:** Your phone keeps a separate key for each real website. A fake shop with a similar name gets nothing.

### Discoverable credential (resident key)
**Meaning:** A passkey stored on the authenticator that identifies itself during sign-in, so the user need not type a username first. It enables usernameless login.
**Usage:** "With a discoverable credential the login form is one tap."
**Related:** passkey, WebAuthn, usernameless flow
**Plain:** A passkey stored on your device that tells the site who you are during sign-in, so you don't need to type a username first.
**Simple:** You open the site, tap "Sign in", touch your fingerprint, and you're in. No typing your name at all.

### Attestation
**Meaning:** The authenticator's signed statement about a credential's origin and model, returned at registration. Relying parties may require it for enterprise assurance levels.
**Usage:** "Require attestation for admin passkeys so only managed hardware enrols."
**Related:** WebAuthn, credential creation, assurance
**Plain:** A signed statement from the security device, given when a passkey is set up, saying what kind of device made it. Some sites require it to allow only approved hardware.
**Simple:** A company lets staff register only work-issued security keys, because each key proves its maker and model.

### RBAC (Role-Based Access Control)
**Meaning:** Permissions assigned to roles, and roles assigned to users, with least privilege drawn along the role boundaries. It scales when roles match job functions.
**Usage:** "RBAC says support can read orders but the refund role is finance-only."
**Related:** ABAC, permission, role, least privilege
**Plain:** Giving permissions to roles, then giving roles to people, so each person gets only what their job needs. It works well when roles match real job duties.
**Simple:** At a restaurant, cooks can use the kitchen and cashiers the till. Give someone the cook role, and they get the kitchen.

### Role
**Meaning:** A named bundle of permissions in RBAC, assigned to users instead of granting permissions individually. Role explosion is the failure mode.
**Usage:** "Collapse those six overlapping roles before an audit finds them."
**Related:** RBAC, permission, group
**Plain:** A named bundle of permissions assigned to people instead of granting each permission one by one. Too many overlapping roles is the usual problem.
**Simple:** A "Teacher" badge opens classrooms and the staff room. Give a new hire the badge instead of each key.

### Permission
**Meaning:** A single allowed action on a resource type, such as `orders:refund`. Authorisation checks permissions, roles are just bundles of them.
**Usage:** "Check the `orders:refund` permission at the handler, not just the role name."
**Related:** RBAC, ABAC, policy
**Plain:** One allowed action on one kind of thing, such as refunding orders. Access checks look at permissions; roles are just groups of them.
**Simple:** A key that opens only the supply cupboard. It does one thing, for one door.

### ABAC (Attribute-Based Access Control)
**Meaning:** Authorisation decisions computed from attributes of the subject, resource, action and environment, such as department, ownership, or time. It is finer-grained than RBAC.
**Usage:** "ABAC allows the edit because the owner attribute matches the requester."
**Related:** RBAC, policy engine, attributes
**Plain:** Deciding access from details about the person, the thing, the action and the situation, like department, ownership or time of day. It is finer-grained than roles alone.
**Simple:** You can edit a shared document only because you are listed as its owner, regardless of your job title.

### Policy (access control policy)
**Meaning:** The written rules deciding who may do what, expressed in code or a policy engine. A policy nobody can read is an incident waiting to be found.
**Usage:** "Put the policy in the policy engine so every service enforces the same rules."
**Related:** ABAC, RBAC, policy engine
**Plain:** The written rules deciding who may do what, kept in code or a dedicated rules tool. Rules nobody can read tend to hide problems.
**Simple:** A pool sign: "Under-12s only with an adult; deep end after 5 pm for members." Everyone follows the same list.

### Policy engine
**Meaning:** A service or library evaluating policies centrally, such as OPA, rather than each app reimplementing checks. It returns allow/deny with reasons.
**Usage:** "Centralise the checks in the policy engine, the services just ask."
**Related:** policy, ABAC, authorisation
**Plain:** One central service or library that checks access rules for many apps, instead of each app writing its own checks. It answers allow or deny, with reasons.
**Simple:** Every shop in a mall asks one security desk whether a visitor may enter staff areas, and gets yes or no.

### Least privilege
**Meaning:** Granting the minimum permissions a principal needs, for the minimum time. Scopes, roles, and break-glass access all serve it. It applies to the app process and its database user too.
**Usage:** "The deploy token had admin scopes, least privilege says read-only plus one job."
**Related:** scope, RBAC, permission
**Plain:** Giving each person or program only the permissions it needs, and only for as long as needed. This also applies to the app itself and its database account.
**Simple:** A dog sitter gets a key to the back door for one week, not the keys to the whole house forever.

### Token refresh (refresh flow)
**Meaning:** Exchanging a refresh token for a new access token without user interaction. Silent refresh in SPAs must be designed against the cookie and CORS model.
**Usage:** "Refresh silently before expiry so the user never sees a forced logout."
**Related:** refresh token, access token, silent renewal
**Plain:** An app swaps its long-lived refresh token for a new short-lived access token without asking the user to sign in again.
**Simple:** Your music app keeps playing all evening; behind the scenes it quietly renews its pass so you're never kicked out.

### Token rotation
**Meaning:** Issuing a new refresh token on each use and invalidating the old one, with reuse detection to catch theft. Rotation turns a stolen token into an alarm.
**Usage:** "Reuse of a rotated refresh token revokes the whole family."
**Related:** refresh token, reuse detection, token family
**Plain:** Each time a refresh token is used, a new one is issued and the old one stops working. If someone tries an old one again, that signals theft.
**Simple:** A bus pass gets swapped for a fresh one at each ride. If someone shows yesterday's pass, the driver knows it was copied.

### Reuse detection
**Meaning:** Treating presentation of an already-rotated refresh token as theft and revoking the token family. It is the canary for refresh-token compromise.
**Usage:** "Reuse detection fired, so every session for that user was revoked."
**Related:** token rotation, refresh token, revocation
**Plain:** When an already-replaced refresh token shows up again, the server treats it as stolen and cancels the whole chain of related tokens.
**Simple:** Two people show up with the same used concert ticket. Staff cancel every ticket from that order until it's sorted out.

### Token revocation
**Meaning:** Invalidating tokens before their natural expiry, which stateless JWTs cannot do alone. Short lifetimes, blocklists, and session stores are the practical tools.
**Usage:** "Password change revokes refresh tokens, access tokens die within five minutes."
**Related:** JWT, session, blocklist
**Plain:** Making tokens stop working before they would normally expire. Self-contained tokens can't be cancelled alone, so short lifetimes, block lists and server-side sessions are used.
**Simple:** You lose your gym card, and the front desk adds it to a "do not accept" list so it stops working today.

### Password hashing
**Meaning:** Storing a slow, salted hash (bcrypt, scrypt, Argon2id) instead of the password, so a database leak does not yield usable passwords. Fast hashes like MD5 are unsuitable.
**Usage:** "Store an Argon2id hash, a leaked table of SHA-1s is a credential list."
**Related:** salt, bcrypt, Argon2, credential
**Plain:** Storing a deliberately slow, scrambled version of each password, mixed with random data, instead of the password itself. A stolen database then doesn't reveal usable passwords.
**Simple:** The site keeps a blended smoothie of your password. It can check a new smoothie matches, but can't unblend it.

### Salt
**Meaning:** A unique random value stored with each password hash, defeating precomputed rainbow tables and identical-password detection. It is not secret.
**Usage:** "The salt is per-user and stored beside the hash, the hash is the secret work."
**Related:** password hashing, hash
**Plain:** A unique random value saved with each scrambled password, making ready-made lookup tables useless and hiding when two people share a password. It doesn't need to be secret.
**Simple:** Two people both pick "sunshine", but each gets a different random sprinkle added, so their stored versions look nothing alike.

### API key
**Meaning:** A long-lived shared secret identifying a client application, usually presented in a header. It proves the app, not a user, and suits server-to-server calls.
**Usage:** "The API key identifies the partner app, the user scopes live inside its token."
**Related:** credential, bearer token, secret management
**Plain:** A long-lived secret string that identifies an app, usually sent with each request. It proves which app is calling, not which user, and suits server-to-server use.
**Simple:** A shop's account number on a supplier order: it says which shop ordered, not which employee placed it.

### Client secret
**Meaning:** The confidential client's password in OAuth, used to authenticate token requests. Public clients like SPAs must not embed one.
**Usage:** "Never ship a client secret in browser JavaScript, use PKCE instead."
**Related:** OAuth 2.0, PKCE, confidential client
**Plain:** The password an app itself uses when asking a login service for tokens. Apps running in browsers or on phones must not include one, since anyone could read it.
**Simple:** A restaurant's private supplier password stays in the office, never printed on the menu customers take home.

### Confidential client
**Meaning:** An OAuth client able to keep a secret, typically a server-side app. It gets the client credentials and stronger flows than a public client.
**Usage:** "This is a confidential client, so the code exchange is authenticated."
**Related:** public client, client secret, OAuth 2.0
**Plain:** An app that can keep a secret safe, usually one running on its own server. It can use stronger sign-in methods than apps that can't.
**Simple:** A bank vault can store the master key; a paper flyer handed out on the street can't.

### Public client
**Meaning:** An OAuth client that cannot keep a secret, such as a browser SPA or mobile app. It relies on PKCE and short-lived tokens.
**Usage:** "An SPA is a public client, PKCE is the protection, not a secret."
**Related:** confidential client, PKCE, OAuth 2.0
**Plain:** An app that can't keep a secret, such as one in a browser or on a phone, since users can look inside. It relies on a fresh one-time check per sign-in and short-lived access passes.
**Simple:** A phone game can't hide a password, since anyone can look inside it. Each sign-in, it invents a fresh secret, shown only at the end.

### JIT provisioning (just-in-time provisioning)
**Meaning:** Creating the local account on first SSO login from the IdP's claims, instead of pre-provisioning every user. Deprovisioning still needs a lifecycle hook.
**Usage:** "JIT provisioning creates the account at first login, disable on the IdP locks them out."
**Related:** SSO, provisioning, SCIM
**Plain:** Creating a user's account in an app automatically the first time they sign in through single sign-on, using details from the login service. Removing accounts still needs a separate process.
**Simple:** A new employee's first visit to the office cafeteria app creates their account on the spot from their work login.

### SCIM (System for Cross-domain Identity Management)
**Meaning:** The standard protocol for provisioning and deprovisioning users and groups between an IdP and applications. It keeps accounts in sync including leavers.
**Usage:** "SCIM removes the leaver's account within the hour, no ticket needed."
**Related:** provisioning, SSO, deprovisioning
**Plain:** A standard way for a login service to automatically create, update and remove user accounts and groups in other apps, so people who leave lose access everywhere.
**Simple:** When someone quits, HR removes them once, and their access to email, chat and files disappears everywhere.

### Account lockout
**Meaning:** Temporarily rejecting authentication after repeated failures to slow guessing. It must be balanced against denial-of-service on real users.
**Usage:** "Lockout after ten failures with exponential delay, not a permanent ban."
**Related:** rate limiting, brute force, credential stuffing
**Plain:** Temporarily refusing sign-in after several wrong attempts, to slow down guessing. It must be balanced so attackers can't lock out real users on purpose.
**Simple:** Your phone says "Try again in a minute" after you enter the wrong code too many times.

### Credential stuffing
**Meaning:** Automating logins with username/password pairs leaked from other breaches. Rate limiting, breached-password checks, and MFA blunt it.
**Usage:** "Credential stuffing hit us after another site's leak, the breached-password list caught most."
**Related:** brute force, MFA, rate limiting
**Plain:** Attackers automatically try username and password pairs leaked from other sites, hoping people reused them. Limits on attempts, leaked-password checks and extra sign-in steps make it much harder.
**Simple:** Your password leaked from an old forum. Someone tries the same email and password on your shopping account.

### Brute force (password guessing)
**Meaning:** Systematically trying passwords or codes against an account. Slow hashes, throttling, and MFA make it uneconomical.
**Usage:** "Lockout plus slow hashing is what makes brute force pointless."
**Related:** credential stuffing, password hashing, rate limiting
**Plain:** Trying password after password, or code after code, against one account. Slow password storage, limits on attempts and extra sign-in steps make it too costly.
**Simple:** Someone tries every number on a bike lock, 0000, 0001, 0002, until it opens.

### Remember me
**Meaning:** A long-lived cookie extending a session beyond the browser session, usually tied to a rotating token. It must be revocable and never carry the main credential.
**Usage:** "Remember-me is a separate rotating token, theft revokes just that series."
**Related:** session cookie, refresh token, token rotation
**Plain:** A long-lasting cookie that keeps you signed in after closing the browser, usually tied to a token that changes. It must be cancellable and never contain your actual password.
**Simple:** You tick "Keep me signed in" and the next morning the site still knows you, without your password stored in the browser.

### Break-glass access
**Meaning:** Emergency administrative access that bypasses normal controls under alarm and audit, for when the usual path is broken. It is loud by design.
**Usage:** "Break-glass requires two approvers and pages the on-call, bypass is never silent."
**Related:** least privilege, audit log, emergency access
**Plain:** Emergency admin access that skips normal steps when the usual way is broken. It triggers alarms and is recorded, so its use is always noticed.
**Simple:** A fire alarm glass box: break it in an emergency to open the door, and the alarm sounds for everyone.

### Audit log (auth audit)
**Meaning:** The append-only record of authentication and authorisation events with actor, action, target and time. It answers who did what after the incident.
**Usage:** "The audit log showed the token was used from a new country at 03:00."
**Related:** break-glass access, observability, compliance
**Plain:** A record that is only added to, never edited, of sign-ins and access decisions: who did what, to what, and when. It answers questions after something goes wrong.
**Simple:** A visitor book at reception: each line shows who came in, which room, and what time. Nobody erases lines.

### Implicit grant abuse / token leakage (log leakage)
**Meaning:** Access tokens ending up in URLs, browser history, analytics, or logs where they remain usable until expiry. URLs are the worst carrier.
**Usage:** "Tokens in the redirect URL ended up in the analytics tool, shorten the lifetime."
**Related:** access token, implicit flow, log hygiene
**Plain:** Access tokens ending up in web addresses, browser history, analytics or logs, where anyone who finds them can still use them until they expire. Web addresses are the worst place.
**Simple:** You share a link to a page, and the link secretly contains your login pass. Whoever clicks it is you.

### cookie-based authentication (session authentication)
**Meaning:** An authentication scheme where the server creates a session after login and stores its ID in a cookie, which the browser sends automatically on each request. It needs HttpOnly, Secure and SameSite settings plus CSRF protection.
**Usage:** "For the web app, stick to cookie-based auth; the mobile client uses tokens."
**Related:** cookie (HTTP cookie), token-based authentication, HttpOnly cookie, CSRF
**Plain:** A login method where the website remembers you by giving your browser a small note after you sign in, which the browser shows on each visit.
**Simple:** Like a wristband at a festival: show it at each gate instead of buying a ticket again.

### login and logout (sign-in, sign-out)
**Meaning:** The flow in which a user proves their identity to start an authenticated session (login) and ends it (logout). A correct logout invalidates the session or tokens on the server, not just in the browser.
**Usage:** "Logout must revoke the refresh token too, clearing the cookie isn't enough."
**Related:** cookie-based authentication (session authentication), MFA, password reset flow (forgot password)
**Plain:** Signing in proves who you are so a website lets you use your account; signing out ends that access so others can't use it.
**Simple:** Like checking into a hotel to get a room key and returning the key when you leave.

### one-time password (one-time code)
**Meaning:** A short code (OTP) valid for a single login or verification, delivered by SMS, email or an authenticator app, or generated by algorithms like TOTP. It is commonly a second factor or passwordless login step.
**Usage:** "Rate-limit OTP attempts, a six-digit code can be brute-forced otherwise."
**Related:** TOTP (Time-based One-Time Password), MFA, login and logout (sign-in, sign-out)
**Plain:** A code that works only once, sent to your phone or email or shown in an app, used to prove it's really you when signing in.
**Simple:** Like a single-use ticket stub that gets torn when you enter.

### password reset flow (forgot password)
**Meaning:** The flow that lets a user regain access by requesting a reset, receiving a single-use, short-lived token by email or SMS, and setting a new password. Responses should not reveal whether an account exists.
**Usage:** "The password reset token must expire after one use and within an hour."
**Related:** one-time password (one-time code), account enumeration, login and logout (sign-in, sign-out)
**Plain:** The steps a website offers when you forget your password: it sends you a special link or code so you can choose a new one.
**Simple:** Like the landlord leaving a spare key with a trusted neighbour after checking it's really you.

### token-based authentication
**Meaning:** Authentication in which the client presents a signed or opaque token, usually in an Authorization: Bearer header, on each request instead of relying on a server session. Tokens such as JWTs can be validated statelessly but are hard to revoke early.
**Usage:** "The API uses token-based auth, so the mobile app sends a bearer token with every call."
**Related:** Access token, Bearer token, JWT, cookie-based authentication (session authentication)
**Plain:** A login method where, after you sign in, the app receives a digital pass and shows it with every request to prove who you are.
**Simple:** Like a cinema ticket: staff check the ticket itself without looking you up on a list.

### email verification (email confirmation)
**Meaning:** Confirming that a user controls the email address they gave, usually by sending a single-use link or code that must be returned. It prevents typo accounts and abuse, and gates actions such as password resets.
**Usage:** "Unverified accounts can browse but can't post until email verification completes."
**Related:** sign-up flow (registration), magic link (email sign-in link), password reset flow (forgot password)
**Plain:** Checking that an email address really belongs to the person signing up, by sending a link or code they must click or type in.
**Simple:** Like a shop mailing a postcard with a code to prove you really live at the address you gave.

### HTTP Basic authentication (Basic auth)
**Meaning:** An HTTP authentication scheme in which the client sends 'username:password' base64-encoded in the Authorization header with every request. Base64 is not encryption, so it is only safe over HTTPS, and browsers offer no real logout.
**Usage:** "Staging is behind Basic auth so search engines and random visitors stay out."
**Related:** Header: Authorization, Bearer token, HTTPS (HTTP Secure)
**Plain:** A simple way for a website to ask for a username and password, sent along with every request. It is only safe on encrypted connections.
**Simple:** Like showing your ID card at the door every single time you walk into the same room.

### log out everywhere (global session revocation)
**Meaning:** Invalidating all of a user's active sessions and refresh tokens across devices at once, typically after a password change or suspected compromise. It needs server-side session state or a token version check, since stateless tokens remain valid until expiry.
**Usage:** "Changing the password should trigger log out everywhere, including mobile refresh tokens."
**Related:** Session management, JWT revocation (token denylist), refresh token
**Plain:** A button or action that signs a person out on every phone, tablet and computer at once, for example after their password may have been stolen.
**Simple:** Like changing the locks so every copy of the old key stops working at once.

### magic link (email sign-in link)
**Meaning:** A passwordless sign-in method that emails the user a short-lived, single-use link containing a token; opening it authenticates the session. Security depends on the email account, and links must expire quickly and be bound to one use.
**Usage:** "Magic links expire after fifteen minutes and die after the first click."
**Related:** passwordless authentication, email verification (email confirmation), one-time password (one-time code)
**Plain:** A way to sign in without a password: the site emails you a special link, and clicking it logs you in.
**Simple:** Like a hotel texting you a one-time door code instead of handing you a key.

### passwordless authentication
**Meaning:** Signing users in without a password, using possession or biometric factors such as passkeys, magic links, emailed or texted one-time codes, or push approvals. Passkeys are phishing-resistant; email and SMS methods are only as strong as those channels.
**Usage:** "We're going passwordless: passkeys first, with an email code as fallback."
**Related:** Passkey, magic link (email sign-in link), WebAuthn (Web Authentication API), MFA (Multi-Factor Authentication)
**Plain:** Logging in without typing a password, for example with your fingerprint, a phone prompt or a link sent by email.
**Simple:** Like unlocking your car with the key fob in your pocket instead of remembering a combination.

### recovery codes (backup codes)
**Meaning:** A set of single-use codes issued when a user enables multi-factor authentication, to be stored offline and used to sign in if the second factor is lost. They are stored hashed and each is burned on use.
**Usage:** "Show the recovery codes once at MFA setup and make the user confirm they saved them."
**Related:** MFA (Multi-Factor Authentication), TOTP (Time-based One-Time Password), Account recovery
**Plain:** A short list of spare codes you keep somewhere safe, so you can still log in if you lose the phone you normally use for the second step.
**Simple:** Like a spare house key left with a trusted neighbor for when you lose your own.

### sliding session (sliding expiration)
**Meaning:** A session timeout that resets on each user activity, so active users stay signed in while idle sessions expire; contrasted with absolute expiry, which ends a session at a fixed time regardless. Many apps combine both: a sliding idle timeout and an absolute cap.
**Usage:** "Use a 30-minute sliding session but force re-login after 12 hours absolute."
**Related:** Session management, refresh token, session fixation
**Plain:** A login that stays active as long as you keep using the site, and ends after a period of not doing anything.
**Simple:** Like a parking meter that adds time whenever you're seen nearby, but a ticket comes once you've walked away too long.

### token storage (cookie vs web storage)
**Meaning:** The choice of where a browser app keeps auth tokens. HttpOnly, Secure, SameSite cookies are unreadable by JavaScript and so survive XSS theft but need CSRF defenses; localStorage or sessionStorage is easy to use but readable by any injected script.
**Usage:** "Move the refresh token out of localStorage into an HttpOnly cookie."
**Related:** cookie (HTTP cookie), localStorage, CSRF (Cross-Site Request Forgery), Stored XSS (persistent XSS)
**Plain:** Deciding where a website keeps the secret pass that proves you are logged in, with trade-offs between convenience and how easily attackers can steal it.
**Simple:** Like choosing between a locked mailbox only the postman can open and a pinboard anyone in the hall can read.

### sign-up flow (registration)
**Meaning:** The process of creating a new user account: collecting identity details, validating them, creating credentials, and often verifying email and accepting terms. Its design affects conversion, abuse resistance and how accounts are later recovered.
**Usage:** "Every extra field in the sign-up flow cost us about two percent conversion."
**Related:** email verification (email confirmation), social login (federated sign-in), CAPTCHA (bot challenge)
**Plain:** The steps a new person goes through to create an account on a website or app.
**Simple:** Like filling in the form to get a library card before you can borrow books.

### SMS 2FA (SMS one-time code)
**Meaning:** A second authentication factor in which a one-time code is texted to the user's phone. It is better than a password alone but weak against SIM swapping, number porting and phishing, so standards treat it as a restricted factor.
**Usage:** "Offer SMS 2FA only as fallback; push users to an authenticator app or passkey."
**Related:** MFA (Multi-Factor Authentication), TOTP (Time-based One-Time Password), SIM swapping
**Plain:** An extra login step where a code is sent to your phone by text message. Better than a password alone, but criminals can sometimes hijack phone numbers.
**Simple:** Like a bank texting a code before a big withdrawal, unless a thief convinced the phone shop to move your number.

### social login (federated sign-in)
**Meaning:** Signing in with an existing account at an identity provider such as Google, Apple or GitHub, using OAuth 2.0 and OpenID Connect. The app receives a verified identity without handling a password, but must handle linking and providers' email privacy relays.
**Usage:** "Social login doubled sign-ups, but we need account linking for users who already registered by email."
**Related:** OAuth 2.0, OpenID Connect (OIDC), SSO (Single Sign-On)
**Plain:** Logging in to a site by using an account you already have elsewhere, like a Google or Apple account, instead of creating a new password.
**Simple:** Like entering a partner gym by showing your main gym membership card.

### HOTP (HMAC-based One-Time Password)
**Meaning:** A one-time password algorithm (RFC 4226) that derives each code from a shared secret and an incrementing counter using HMAC, then truncates it to a few digits. TOTP is HOTP with the counter replaced by the current time step.
**Usage:** "The hardware tokens use HOTP, so the server tracks a counter window to handle skipped presses."
**Related:** TOTP (Time-based One-Time Password), HMAC (Hash-based Message Authentication Code), MFA (Multi-Factor Authentication)
**Plain:** A method for making one-time login codes from a shared secret and a counter that goes up each time a code is used.
**Simple:** Like numbered raffle tickets that both you and the door attendant can predict, each one valid only once.

### JWT revocation (token denylist)
**Meaning:** Invalidating a JSON Web Token before its expiry, which stateless validation cannot do by itself. Common approaches are a denylist of revoked token IDs checked on each request, a per-user token version, or short-lived access tokens paired with revocable refresh tokens.
**Usage:** "Keep access tokens at five minutes and use a denylist only for emergency revocation."
**Related:** JWT (JSON Web Token), refresh token, log out everywhere (global session revocation)
**Plain:** A way to cancel a digital login pass before it would normally run out, by keeping a list of cancelled passes and checking it.
**Simple:** Like a bouncer with a list of cancelled wristbands, since the wristbands themselves still look valid.

### ReBAC (Relationship-Based Access Control)
**Meaning:** An authorization model in which permissions follow from relationships between subjects and objects, such as 'member of team that owns folder', evaluated as a graph. It was popularized by Google's Zanzibar paper and open-source systems such as OpenFGA and SpiceDB.
**Usage:** "Sharing inherits through folders now, which is a natural fit for ReBAC."
**Related:** RBAC (Role-Based Access Control), ABAC (Attribute-Based Access Control), Access control (authorization)
**Plain:** Deciding who may do what based on how people and things are connected, such as 'you can edit this file because you're on the team that owns its folder'.
**Simple:** Like a party where you get in because you're a friend of the host's sister, not because of a ticket.

### user impersonation (admin impersonation)
**Meaning:** A support feature letting authorized staff act in the application as a specific user to reproduce issues. Safe designs require explicit permission, show a visible banner, block sensitive actions, and record every impersonated action in an audit log under the staff member's identity.
**Usage:** "Support can use impersonation to see the broken dashboard, but payouts are blocked and every click is logged."
**Related:** audit log (audit trail), least privilege, RBAC (Role-Based Access Control)
**Plain:** A tool that lets a support person see and use an app as if they were a particular customer, to find a problem, with everything they do recorded.
**Simple:** Like a mechanic driving your car around the block to hear the strange noise, with a dashcam running.

### OAuth 2.1
**Meaning:** A consolidation of OAuth 2.0 and its later security advice into one specification: PKCE is required for the code flow, redirect URIs must match exactly (local ports excepted), and the implicit and password grants are gone. It is still an IETF draft, though widely followed.
**Usage:** "Build the client to OAuth 2.1, so code flow with PKCE and nothing else."
**Related:** OAuth 2.0, PKCE, implicit flow, refresh token
**Plain:** A tidied-up version of the rules for letting one app act for you in another.
**Simple:** A cookbook's new edition with the recipes that made people ill taken out.

### DPoP (Demonstrating Proof of Possession)
**Meaning:** An OAuth extension, RFC 9449, that binds tokens to a key pair held by the client. Each request carries a signed proof, so a stolen token alone is useless to someone without the private key.
**Usage:** "Bind the refresh tokens with DPoP, the browser client can't keep a secret."
**Related:** Bearer token, access token, public client, token theft / impersonation
**Plain:** A method that makes a digital pass work only for the device it was issued to.
**Simple:** A ticket that is only valid together with your signature at the gate.

### FedCM (Federated Credential Management)
**Meaning:** A browser API in which the browser itself shows the sign-in choice for identity providers such as social logins. It lets federated login work without third-party cookies or tracking redirects. Chromium-based browsers support it, Firefox and Safari do not.
**Usage:** "Our one-tap login broke with cookies blocked, move it to FedCM."
**Related:** social login, identity provider, third-party cookie, OpenID Connect
**Plain:** A way for the browser to handle "sign in with..." buttons itself and more privately.
**Simple:** A host who introduces two guests only after you nod, so nobody has to follow you around to learn who you are.

### DBSC (Device Bound Session Credentials)
**Meaning:** A protocol that ties a login session to a private key kept on the device, ideally in hardware, and renews short-lived cookies only after proof of that key. Stolen cookies soon stop working; Chrome offers it on Windows and is adding macOS, while other browsers may ignore it.
**Usage:** "Add DBSC to the admin area, infostealers grab cookies faster than we can revoke them."
**Related:** session cookie, DPoP, token rotation, TPM
**Plain:** A method that makes a stolen login useless on any other computer.
**Simple:** A coat check stub that must be re-stamped every few minutes with a ring only you wear.

### Digital Credentials API (wallet credentials)
**Meaning:** A browser API with which a site can request verified data, such as an age proof or driving license, from the user's digital wallet, usually on their phone. Selective disclosure lets it ask for a single fact instead of the whole document.
**Usage:** "Request only over 18 through the Digital Credentials API, we don't want birth dates in our logs."
**Related:** FedCM, passkey, KYC, claims
**Plain:** A way for websites to ask your phone's digital wallet for an official proof.
**Simple:** Showing the bouncer a card that says "over 18" and nothing else.

### token exchange (RFC 8693)
**Meaning:** An OAuth grant that trades one token for another with a different audience, scope or subject. Services use it to call the next service on a user's behalf without forwarding the original, more powerful token.
**Usage:** "Don't pass the user's token downstream, do a token exchange for the billing API."
**Related:** audience, scope, access token, least privilege
**Plain:** Swapping one digital pass for another that fits just the next door.
**Simple:** Trading your main ticket at a desk for a wristband valid in one room.

### account (user account)
**Meaning:** The record a web app keeps for one person: a unique ID, sign-in methods such as email and password or a social login, profile data and permissions. Apps also have to support changing, disabling and deleting it.
**Usage:** "Deleting an account should also end its sessions and revoke its API keys."
**Related:** authentication, sign-up flow, session, account recovery
**Plain:** An account is how a website remembers who you are between visits, with your login details and your saved things.
**Simple:** A gym membership: your card identifies you, and your file says what you've booked and what you're allowed to use.

### password policy (password requirements)
**Meaning:** The rules a site applies when users set a password. Current guidance favors a reasonable minimum length, a generous maximum, any characters allowed and blocking known breached passwords, over forced symbols and regular expiry.
**Usage:** "Drop the must-have-a-symbol rule, raise the minimum length and check against breach lists."
**Related:** password strength meter, leaked password check, NIST guidelines, password hashing
**Plain:** These are the rules for choosing a password on a website. Longer and unusual beats short with a few odd symbols.
**Simple:** A long silly sentence you can remember is harder to guess than a short word with a 1 and an exclamation mark stuck on.

### password manager (password autofill)
**Meaning:** A browser feature or app that generates, stores and fills passwords. Sites support it with real form elements, autocomplete values such as current-password and new-password, and by not blocking pasting.
**Usage:** "Autofill puts the email into the search box, set the autocomplete attributes on the login form."
**Related:** autocomplete attribute, passkey, password policy, credential stuffing
**Plain:** It's a program that remembers all your passwords and types them in for you. A good website lets it do its job.
**Simple:** A locked key cabinet that hands you the right key at each door, so every door can have a different one.

### leaked password check (Have I Been Pwned)
**Meaning:** Rejecting passwords that already appear in known data breaches when users sign up or change them. The Have I Been Pwned password API allows this by sending only the first part of the password's hash, so the password itself never leaves your server.
**Usage:** "Add the breach check at sign-up, half these accounts use passwords that leaked years ago."
**Related:** credential stuffing, password policy, k-anonymity, data breach
**Plain:** The website checks whether your chosen password is on a list of stolen ones, and asks for another if it is.
**Simple:** Refusing to install a lock whose key is already known to have been copied and passed around among burglars.

### bcrypt and Argon2 (password hash functions)
**Meaning:** Deliberately slow, salted hash functions for storing passwords. The server saves only the result and checks a login by hashing again. Argon2id also costs a lot of memory and is a common recommendation for new systems; bcrypt only reads the first 72 bytes.
**Usage:** "Replace that SHA-256 with Argon2id and rehash each user at their next login."
**Related:** salt, password hashing, pepper, work factor
**Plain:** Websites shouldn't keep your actual password. They keep a scrambled version that can't be turned back and takes real effort to guess.
**Simple:** Mixing paint from a secret recipe takes effort. The same recipe gives the same color again, but nobody can unmix the color to read the recipe.

### pepper (password pepper)
**Meaning:** A secret value added to password hashing that is the same for many users and kept outside the database, for example in a secrets manager or hardware module. An attacker who steals only the database then can't test guesses against the hashes.
**Usage:** "Keep the pepper in the secrets manager, not in the same table as the hashes."
**Related:** salt, password hashing, secrets manager, HMAC
**Plain:** An extra secret mixed into stored passwords and kept somewhere else. Someone who steals the password list alone can't work with it.
**Simple:** A recipe copy is stolen, but one secret ingredient was never written in the book, so the dish can't be reproduced.

### re-authentication (sudo mode)
**Meaning:** Asking an already signed-in user to prove their identity again before a sensitive action, such as changing the email, deleting the account or creating an API token. The confirmation usually stays valid for a short window.
**Usage:** "Put sudo mode in front of the billing page, a stolen session shouldn't be enough."
**Related:** session, step-up authentication, multi-factor authentication, session hijacking
**Plain:** Even though you're logged in, the site asks for your password or fingerprint again before doing something risky.
**Simple:** You're already inside the bank, but moving your savings still means showing your ID at the counter.

### session management (active devices list)
**Meaning:** How a web app creates, stores, renews and ends logins. It includes secure cookies, expiry times, a new session ID at sign-in, logout that works on the server and often a page listing active devices that users can sign out.
**Usage:** "Password reset has to kill every other session, right now old laptops stay logged in."
**Related:** session cookie, session ID, token revocation, session fixation
**Plain:** The website keeps track of where you're logged in, for how long, and lets you log those places out.
**Simple:** A list of everyone holding a spare key to your apartment, with the option to take any key back.

### invalid credentials message
**Meaning:** The single, vague error shown when a login fails, whether the email is unknown or the password is wrong. It stops attackers from finding out which addresses have accounts. Sign-up and password reset should avoid revealing this too.
**Usage:** "Don't say no user with that email, just say the email or password is incorrect."
**Related:** account enumeration, rate limiting, password reset, login form
**Plain:** When a login fails, the site doesn't say which part was wrong, so strangers can't find out who has an account there.
**Simple:** A doorman who only says "you're not getting in" and never reveals whether your friend is on the guest list.

### redirect URI (callback URL)
**Meaning:** The address in your app where an external login provider sends the user back with the authorization code. It must be registered with the provider and should match exactly, so codes can't be delivered to someone else's site.
**Usage:** "Add the preview deployment's callback URL in the Google console or login fails there."
**Related:** OAuth, authorization code flow, redirect_uri_mismatch, open redirect
**Plain:** After you log in through another company, this is the page it sends you back to. Only addresses registered beforehand are accepted.
**Simple:** A courier who only delivers to the addresses on file, even if someone calls and gives a new one.

### redirect_uri_mismatch
**Meaning:** The OAuth error a login provider returns when the callback address in the request isn't one registered for the app. Typical causes are http versus https, a trailing slash, a different port or a new preview domain.
**Usage:** "redirect_uri_mismatch on staging, the registered URL has a trailing slash and ours doesn't."
**Related:** redirect URI, OAuth client ID, authorization code flow, environment variables
**Plain:** The login company refuses to send you back because the website's return address doesn't exactly match the one it has on record.
**Simple:** A parcel is refused because the ID says "12 Oak Street" and the label says "12a Oak Street".

### state parameter (OAuth state)
**Meaning:** A random value the app sends when starting an OAuth login and checks when the user returns. A missing or different value means the response doesn't belong to a login this browser started, which protects against cross-site request forgery.
**Usage:** "Invalid state usually means the cookie holding it didn't survive the redirect."
**Related:** OAuth, CSRF, PKCE, nonce
**Plain:** The website hands out a random ticket number before sending you to log in elsewhere and checks it when you come back.
**Simple:** A coat check: you only get a coat back if your ticket matches the one you were given when handing it over.

### nonce (OpenID Connect nonce)
**Meaning:** A random one-time value the app puts into an OpenID Connect login request. The provider copies it into the ID token, and the app checks that it matches, so a captured token can't be replayed in another login.
**Usage:** "Store the nonce with the session and reject the ID token if it differs."
**Related:** OpenID Connect, ID token, state parameter, replay attack
**Plain:** A random number used once for one login. It shows that the proof of identity was made for this attempt and isn't an old one being reused.
**Simple:** On a video call you ask someone to hold up a random word you just picked. An old recording couldn't show it.

### token expired error (jwt expired)
**Meaning:** The rejection you get when a token's expiry time, the exp claim, has passed. The client should get a new access token with its refresh token, or send the user to log in again, instead of retrying with the old one.
**Usage:** "Catch the jwt expired error, refresh once and replay the request."
**Related:** access token, refresh token, clock skew, JWT
**Plain:** Your digital entry pass has run out. The app needs a fresh one, often without you noticing, or asks you to log in again.
**Simple:** A day ticket at a museum: it was real yesterday, but today the gate turns it away.

### signing key rotation (kid)
**Meaning:** Regularly replacing the key that signs tokens without logging everyone out. Each token header carries a kid (key ID), and verifiers keep both old and new public keys, often fetched from a JWKS endpoint, until old tokens have expired.
**Usage:** "Publish the new key in the JWKS first, then start signing with it."
**Related:** JWKS, JWT, public key, token verification
**Plain:** The secret used to stamp login passes gets swapped from time to time. For a while both the old and new stamps are accepted.
**Simple:** A shop introduces a new voucher stamp but honors vouchers with the old stamp until they expire.

### JWT secret (HS256 and RS256)
**Meaning:** The key material behind a token's signature. With HS256 one shared secret both signs and verifies, so every verifier could also forge tokens. With RS256 a private key signs and a public key verifies. Verifiers must fix the accepted algorithm.
**Usage:** "Use RS256 here, the other services only need to verify, they shouldn't hold the signing secret."
**Related:** JWT, HMAC, public key cryptography, signing key rotation
**Plain:** A website signs its login passes with a secret so nobody can fake them. Either one secret does both jobs, or one key signs and another only checks.
**Simple:** A wax seal: with one shared stamp every checker could seal letters too, while a sample impression only lets them compare.

### clock skew (leeway)
**Meaning:** Small differences between the clocks of the server that issues a token and the one that checks it, which can make a fresh token look not yet valid or already expired. Libraries offer a leeway setting, and servers should sync time with NTP.
**Usage:** "Token used before issued? Allow a bit of leeway and check NTP on that box."
**Related:** NTP, JWT, token expired error, nbf claim
**Plain:** Two computers disagree slightly about the time, so one rejects a login pass the other just created. A small tolerance fixes it.
**Simple:** Your watch is two minutes fast, so you think the shop is closed while its clock says there's still time.

### custom claim
**Meaning:** An extra field an application adds to a token, such as a role or tenant ID, beyond the standard ones like sub and exp. The server can read it without a database lookup, but it stays unchanged until the token is renewed and is readable by whoever holds it.
**Usage:** "Put the tenant ID in a custom claim, but don't stuff the whole permission list in there."
**Related:** JWT, access token, role-based access control, ID token
**Plain:** Extra information written into your login pass, such as which company you belong to, so the website doesn't have to look it up each time.
**Simple:** A conference badge that also says "speaker": staff see it at once, but changing it means printing a new badge.

### push approval (MFA push fatigue)
**Meaning:** A second login factor where an app on your phone asks you to approve the sign-in. In push fatigue attacks, someone with a stolen password floods the user with prompts until one is accepted. Number matching, prompt limits and passkeys counter this.
**Usage:** "Turn on number matching, people were tapping approve just to make the popups stop."
**Related:** multi-factor authentication, number matching, passkey, TOTP
**Plain:** Your phone asks "is this you?" when someone logs in. Never tap yes for a login you didn't start, however often it asks.
**Simple:** A stranger rings your doorbell twenty times at night, hoping you'll buzz them in just to get some sleep.

### security key (YubiKey, FIDO2)
**Meaning:** A small hardware device that signs a login challenge with a private key that never leaves it. Websites use it through WebAuthn as a second factor or passwordless login. The signature is tied to the site's domain, which defeats fake login pages.
**Usage:** "Admins need a security key, and register a spare in case one gets lost."
**Related:** WebAuthn, FIDO2, passkey, multi-factor authentication
**Plain:** A little gadget you plug in or tap to prove it's you. It only answers the real website, so copycat pages get nothing useful.
**Simple:** A physical key that refuses to fit a fake lock, even one that looks exactly like yours.

### biometric login (Touch ID, Windows Hello)
**Meaning:** Signing in to a website by unlocking a passkey on your device with a fingerprint, face or device PIN. The browser uses WebAuthn, and the site receives only a signature made with the stored key, never the biometric data.
**Usage:** "Our login button triggers Touch ID through WebAuthn, we never see the fingerprint."
**Related:** passkey, WebAuthn, platform authenticator, multi-factor authentication
**Plain:** You log in with your finger or face. Your device checks that itself and only tells the website that the check worked.
**Simple:** A safe at home opens with your thumb and hands out a signed note. The bank sees the note, never your thumb.

### SIM swapping
**Meaning:** A fraud where someone persuades or bribes a mobile carrier to move your phone number to their SIM, so SMS login codes and reset links reach them. For web apps this means SMS is a weak factor; authenticator apps or passkeys are safer.
**Usage:** "Don't let SMS alone reset the password, one SIM swap and the account is gone."
**Related:** SMS one-time password, account recovery, account takeover, passkey
**Plain:** A criminal gets your phone number moved to their phone and then receives the codes meant for you. A sudden loss of signal can be a warning.
**Simple:** Someone convinces the post office to forward your mail to their house, including the letters with your bank codes.

### phishing (fake login page)
**Meaning:** Luring users to a page that imitates a site's sign-in form to collect passwords and codes. Web teams counter it with passkeys, which only work on the real domain, clear sender authentication for email and prompt takedown of look-alike domains.
**Usage:** "Someone registered our name with an extra letter and copied the login page, report it now."
**Related:** passkey, typosquatting, SPF, multi-factor authentication
**Plain:** A fake copy of a website that tricks you into typing your password. Check the web address before you sign in.
**Simple:** A fake ATM front stuck over the real one: it looks normal and quietly keeps your card details.

### account recovery
**Meaning:** The paths that let users regain access after losing a password, phone or passkey, such as email reset links, backup codes or a support process. It must be as well protected as login, because attackers target the weakest way in.
**Usage:** "We added 2FA but support still resets it after one email, that's the hole."
**Related:** password reset, backup codes, magic link, account takeover
**Plain:** The ways to get back into your account when you're locked out. They need to be safe, or someone else could use them to get in.
**Simple:** A spare key left with a neighbor helps when you're locked out, but only if the neighbor checks it's really you.

### account linking
**Meaning:** Connecting several sign-in methods, such as Google, GitHub and a password, to one user record. Linking automatically by email address is risky unless the provider verified the email, because someone could claim another person's account.
**Usage:** "They signed up with a password and later used Google, now they have two accounts."
**Related:** social login, OAuth, email verification, account takeover
**Plain:** Making sure that logging in with different buttons still opens the same account, after checking it's really the same person.
**Simple:** One library card and one phone app, both tied to your name, show the same borrowed books.

### guest account (anonymous user)
**Meaning:** A temporary identity that lets visitors use a site, fill a cart or try a feature before signing up. The data is tied to a cookie or anonymous session and has to be moved over when they register.
**Usage:** "Merge the guest cart into the account on sign-up, otherwise the items vanish."
**Related:** anonymous session, sign-up flow, account linking, guest checkout
**Plain:** You can try a website without registering. If you sign up later, what you already did should come with you.
**Simple:** A shopping basket you carry before you have a loyalty card. At the counter, everything in it still counts.

### Auth.js and Better Auth (login libraries)
**Meaning:** Open-source libraries that add sign-in to JavaScript and TypeScript apps. They handle OAuth providers, sessions and database adapters inside your own codebase, so user data stays with you, unlike a hosted login service.
**Usage:** "We used Better Auth with the Postgres adapter, social login took an afternoon."
**Related:** OAuth, session management, NextAuth.js, auth providers
**Plain:** Ready-made building blocks for adding login to a website, so developers don't have to write the risky parts themselves.
**Simple:** Buying a tested lock and fitting it in your own door, instead of forging one yourself or hiring a guard company.

### Auth0, Clerk and Keycloak (auth providers)
**Meaning:** Identity products that run login for your application. Auth0 and Clerk are hosted services, while Keycloak is open-source software you host yourself. They cover sign-up, social login, multi-factor authentication and issue tokens your app verifies.
**Usage:** "We moved login to Keycloak so all three apps share one user base."
**Related:** OpenID Connect, single sign-on, identity provider, JWT
**Plain:** Instead of building login yourself, you let a specialized service or server handle it. Your app just trusts its answer.
**Simple:** An office building hires one reception desk to check IDs for every company inside.

### Passport.js
**Meaning:** Authentication middleware for Node.js, often used with Express. Each login method, such as a local password or an OAuth provider, is a separate strategy plugged into the same request flow.
**Usage:** "Add the GitHub strategy to Passport and wire up the two routes."
**Related:** Express, middleware, OAuth, session
**Plain:** A code package for Node.js servers that checks who is logging in, with add-ons for each way of signing in.
**Simple:** A universal travel plug: one socket on your side, a different adapter for each country's outlet.

### LDAP and Active Directory login
**Meaning:** Letting employees sign in to a web app with their company account. The server checks credentials against a directory over LDAP and can read group memberships for roles. Many companies now expose the same accounts through SAML or OpenID Connect instead.
**Usage:** "The intranet binds to Active Directory over LDAPS and maps AD groups to app roles."
**Related:** single sign-on, SAML, OpenID Connect, directory service
**Plain:** Staff use their normal work username and password on an internal website, which asks the company's central list of users if they're right.
**Simple:** One staff badge opens the cafeteria, printer and parking garage, because all of them check the same personnel list.

### B2B organizations (team accounts, invitations)
**Meaning:** An account model for business software where users belong to organizations or teams. Members join by invitation, hold a role per organization and may belong to several, and billing and data are owned by the organization.
**Usage:** "Invites expire after a week, and the last owner can't leave the organization."
**Related:** multi-tenant web app, role-based access control, single sign-on, tenant isolation check
**Plain:** A company signs up as a group, invites its people and decides what each may do. The work belongs to the company, not one person.
**Simple:** A shared clubhouse: members get invited, the treasurer has extra keys, and the equipment stays when someone leaves.

### tenant isolation check
**Meaning:** Verification that every query and action is limited to the current customer's data, for example by always filtering on the tenant ID taken from the session, never from user input. Teams test it by logging in as one customer and requesting another's records.
**Usage:** "This report query has no tenant filter, it returns every customer's invoices."
**Related:** multi-tenancy, IDOR, row-level security, access control
**Plain:** One software service serves many companies, and it must make sure each only ever sees its own information.
**Simple:** Lockers in a shared gym: your key opens yours only, even if you know the neighbor's locker number.

### default admin password
**Meaning:** A preset login shipped with a CMS, database panel or template, such as admin with a well-known password. Automated scans try these constantly, so it must be changed or disabled before launch, ideally forced at first sign-in.
**Usage:** "The staging CMS is public and still has the default admin password, change it today."
**Related:** credential stuffing, hardening, admin panel, secrets management
**Plain:** Some software arrives with a standard password that everyone can look up. Change it before anyone else can reach it.
**Simple:** A new suitcase lock set to 000. Leave it that way and it hardly locks anything.
