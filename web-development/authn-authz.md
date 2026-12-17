# Authentication and Authorisation

Identity, sessions, OAuth 2.0, OpenID Connect, tokens, MFA, passkeys, and access control models.

### Authentication (AuthN)
**Meaning:** Proving who a user or client is, for example with a password, a passkey, or a token. It answers identity, not permissions.
**Usage:** "AuthN passed, the session was issued, the 403 is an authorisation problem."
**Related:** authorisation, identity, credential

### Authorisation (AuthZ)
**Meaning:** Deciding what an already-authenticated principal may do to a specific resource. It is checked per action and per object, not once at login.
**Usage:** "The user is authenticated but not authorised to refund that order."
**Related:** authentication, RBAC, ABAC, policy

### Identity provider (IdP)
**Meaning:** The service that authenticates users and issues tokens or assertions about them, such as an enterprise directory. Applications trust the IdP instead of storing passwords.
**Usage:** "Delegate login to the IdP, the app never sees the password."
**Related:** SSO, OIDC, SAML, federation

### Credential
**Meaning:** The secret or proof a principal presents, such as a password, private key, or token. Credentials are verified, never merely displayed.
**Usage:** "Rotate the credential, it was printed in a debug log."
**Related:** password hash, token, secret

### OAuth 2.0
**Meaning:** The authorisation framework where a client obtains access tokens from an authorisation server to call APIs on a user's behalf. It defines flows, not identity.
**Usage:** "OAuth 2.0 gives the app a scoped token, it does not tell it who the user is."
**Related:** OIDC, access token, grant type, PKCE

### Grant type
**Meaning:** The OAuth 2.0 flow used to obtain a token: authorisation code, client credentials, device code, and others. The flow must match the client type.
**Usage:** "Browser apps use the authorisation code grant with PKCE, never the implicit flow."
**Related:** OAuth 2.0, authorisation code flow, PKCE

### Authorisation code flow
**Meaning:** The OAuth flow where the browser is redirected to consent and returns with a short-lived code the app exchanges server-side for tokens. It is the default for web apps.
**Usage:** "The code is single-use, exchange it on the server immediately."
**Related:** grant type, PKCE, client secret

### PKCE (Proof Key for Code Exchange)
**Meaning:** An OAuth extension where the client sends a hashed code challenge with the authorisation request and the plain verifier at exchange. It stops code interception on public clients.
**Usage:** "`code_challenge` plus PKCE means a stolen code is useless without the verifier."
**Related:** authorisation code flow, code verifier, code challenge

### Client credentials grant
**Meaning:** The OAuth flow where a confidential client requests a token using only its own credentials, with no user involved. It is for service-to-service calls.
**Usage:** "The worker uses client credentials to fetch its scoped token."
**Related:** grant type, access token, scope

### Device code flow
**Meaning:** An OAuth flow for devices without a browser, where the user approves on a separate device using a code. TVs and CLI tools use it.
**Usage:** "Poll with the device code until the user approves on their phone."
**Related:** grant type, polling, user code

### Implicit flow (deprecated)
**Meaning:** The old OAuth flow that returned tokens directly in the redirect URL fragment. It leaked tokens into history and logs and is deprecated in favour of the code flow with PKCE.
**Usage:** "Migrate off the implicit flow, tokens in the URL fragment are a leak."
**Related:** grant type, PKCE, authorisation code flow

### Access token
**Meaning:** The short-lived bearer credential presented to an API to prove authorisation for a scope. It is not an identity proof by itself.
**Usage:** "The access token expired mid-request, refresh silently and retry once."
**Related:** refresh token, JWT, scope, bearer token

### Refresh token
**Meaning:** The long-lived credential used to obtain new access tokens without re-authentication. It must be stored carefully and rotated, because compromise yields persistent access.
**Usage:** "Rotate the refresh token on every use and reuse-detect the old one."
**Related:** access token, token rotation, token revocation

### ID token
**Meaning:** The OpenID Connect token carrying authenticated identity claims about the user, signed by the issuer. It is for the client, never sent to APIs.
**Usage:** "Read the user's name from the ID token, send the access token to the API."
**Related:** OIDC, JWT, claims

### Bearer token
**Meaning:** A token whose mere possession authorises the call: whoever presents it is trusted. It must travel only over TLS and be short-lived.
**Usage:** "It is a bearer token, so a log leak is a full credential leak."
**Related:** access token, TLS, token lifetime

### Scope (OAuth scope)
**Meaning:** A named permission requested with a token request, such as `read:orders` or `openid`. The server grants at most the requested, allowed subset.
**Usage:** "Request only the scopes you call with, extra scopes widen the blast radius."
**Related:** OAuth 2.0, least privilege, consent

### Consent screen
**Meaning:** The authorisation server page where the user approves the requested scopes for a client application. It is the trust boundary the user actually sees.
**Usage:** "The consent screen lists the scopes, so do not ask for `offline_access` lightly."
**Related:** OAuth 2.0, scope, authorisation server

### Authorisation server
**Meaning:** The OAuth/OIDC service that authenticates users, obtains consent, and issues tokens. It holds the signing keys clients verify against.
**Usage:** "Publish the JWKS from the authorisation server so clients can verify tokens."
**Related:** OAuth 2.0, OIDC, JWKS

### Resource server
**Meaning:** The API that accepts access tokens and enforces the scopes and claims on each request. It validates issuer, audience, expiry, and signature.
**Usage:** "The resource server rejects tokens minted for a different audience."
**Related:** OAuth 2.0, audience claim, JWT validation

### OpenID Connect (OIDC)
**Meaning:** The identity layer on OAuth 2.0 that adds an ID token, standard claims like `email` and `name`, discovery, and userinfo. It answers who the user is.
**Usage:** "OIDC discovery gives us the issuer's endpoints and keys in one document."
**Related:** OAuth 2.0, ID token, discovery document

### Discovery document
**Meaning:** The `/.well-known/openid-configuration` JSON an OIDC issuer publishes: endpoints, supported grants, algorithms, and the JWKS URI. Clients bootstrap trust from it.
**Usage:** "Fetch the discovery document once, then cache the issuer's keys."
**Related:** OIDC, JWKS, issuer

### JWKS (JSON Web Key Set)
**Meaning:** The published set of public keys, identified by `kid`, that verifies tokens from an issuer. Rotation adds new keys before retiring old ones.
**Usage:** "The `kid` in the header picks the key out of the JWKS."
**Related:** JWT, signing key, key rotation

### JWT (JSON Web Token)
**Meaning:** A compact signed token of three base64url parts: header, payload claims, and signature. Common formats are JWS (signed) and JWE (encrypted).
**Usage:** "Verify the JWT signature and `exp` on every request, decoding is not verifying."
**Related:** claims, JWS, bearer token, signature

### JWS (JSON Web Signature)
**Meaning:** The signed form of a JWT where integrity and origin are proven by the signature but the payload is readable by anyone. A JWT is not encrypted just because it is signed.
**Usage:** "A JWS is tamper-evident, not confidential, never put secrets in claims."
**Related:** JWT, JWE, signature

### JWE (JSON Web Encryption)
**Meaning:** A JWT whose payload is encrypted for a specific recipient, so claims stay confidential. It is rarer than JWS because APIs usually need only integrity.
**Usage:** "We use JWE when the token itself carries sensitive claims."
**Related:** JWT, JWS, encryption
### Claims
**Meaning:** The name/value statements inside a token or assertion: `sub`, `iss`, `aud`, `exp`, `scope`, custom fields. Each claim has a validator and a consumer.
**Usage:** "Check `aud` first, half our rejects were tokens for the wrong service."
**Related:** JWT, standard claims, custom claims

### Standard claims (registered claims)
**Meaning:** The JWT claims defined by the specs: `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`. `exp` is seconds since the epoch and is mandatory in practice.
**Usage:** "Reject when `exp` is missing, an undated token never dies."
**Related:** claims, JWT, expiry

### Issuer (iss)
**Meaning:** The token's `iss` claim, the exact identifier of the authority that minted it. Validation compares it byte-for-byte, including trailing slashes.
**Usage:** "The trailing slash on `iss` broke validation until we copied it exactly."
**Related:** claims, discovery document, audience

### Audience (aud)
**Meaning:** The `aud` claim naming the intended recipient service. A token for one audience must be rejected by every other service.
**Usage:** "Always validate `aud`, otherwise a token for billing calls the admin API."
**Related:** claims, issuer, resource server

### Subject (sub)
**Meaning:** The `sub` claim identifying the principal the token is about, stable and unique at the issuer. It is usually an opaque id, not an email.
**Usage:** "Key the account on `sub`, emails change and get reused."
**Related:** claims, user id, identity

### Expiry (exp)
**Meaning:** The time after which a token is invalid, and the reason access tokens are short-lived. Clocks must be reasonably synchronised to validate it.
**Usage:** "Five minutes of `exp` plus a refresh beats a day-long token in a cookie."
**Related:** claims, refresh token, clock skew

### Token lifetime
**Meaning:** How long a token remains valid, set by the issuer per grant and client. Shorter lifetimes shrink the window but increase refresh traffic.
**Usage:** "Shorten the token lifetime instead of building a revocation list."
**Related:** expiry, refresh token, revocation

### Session cookie
**Meaning:** A cookie carrying an opaque session identifier that the server resolves to server-side session state. The cookie holds a reference, not the data.
**Usage:** "The session cookie is just an id, all state lives on the server."
**Related:** session, cookie attributes, CSRF

### Session
**Meaning:** The server-side record of an authenticated user's state between requests, keyed by a session id. It can be revoked instantly, unlike a self-contained token.
**Usage:** "Deleting the session logs the user out everywhere, no token chase needed."
**Related:** session cookie, session fixation, idle timeout

### Session fixation
**Meaning:** An attack where the attacker sets a known session id before login and the app keeps it afterwards, so the victim's authenticated session is known. Regenerating the id at login prevents it.
**Usage:** "Rotate the session id at login or you are open to session fixation."
**Related:** session, session cookie, authentication

### Idle timeout
**Meaning:** Forcing re-authentication after a period without activity, separate from the absolute session lifetime. It limits an unattended logged-in browser.
**Usage:** "Idle timeout at 15 minutes on the admin console, absolute at eight hours."
**Related:** session, absolute timeout, re-authentication

### Absolute timeout
**Meaning:** The maximum lifetime of a session regardless of activity. It bounds even a continuously used session.
**Usage:** "Even active users re-authenticate at the absolute timeout."
**Related:** idle timeout, session, token lifetime

### SAML (Security Assertion Markup Language)
**Meaning:** The enterprise federation protocol where an IdP sends a signed XML assertion to a service provider over a browser redirect or POST. It predates OIDC and dominates corporate SSO.
**Usage:** "The enterprise customer uses SAML, the assertion is signed XML."
**Related:** SSO, federation, assertion, service provider

### Assertion (SAML assertion)
**Meaning:** The signed XML statement from an IdP containing the subject, conditions, and attributes or groups. The service provider validates signature and audience before trusting it.
**Usage:** "Validate the assertion's `NotOnOrAfter` and signature every login."
**Related:** SAML, service provider, federation

### Service provider (SP)
**Meaning:** In SAML, the application that consumes assertions and establishes its own session for the user. The IdP is the identity provider on the other side.
**Usage:** "As service provider we trust assertions only from the configured IdP."
**Related:** SAML, identity provider, SSO

### SSO (Single Sign-On)
**Meaning:** Authenticating once at an identity provider and being signed in to many applications that trust it. The mechanism is federation, not a shared password.
**Usage:** "SSO means one IdP login opens the wiki, the CRM, and billing."
**Related:** SAML, OIDC, federation, identity provider

### Federation (identity federation)
**Meaning:** The trust relationship where one organisation's IdP vouches for its users to another organisation's applications. Metadata exchange establishes the keys and endpoints.
**Usage:** "Federate with the customer's IdP instead of provisioning local accounts."
**Related:** SSO, SAML, OIDC, trust

### MFA (Multi-Factor Authentication)
**Meaning:** Requiring two or more factor types to sign in: something you know, have, or are. A second password-like secret is not a second factor.
**Usage:** "Password plus a passkey satisfies MFA, two passwords do not."
**Related:** factor, authenticator app, passkey, step-up authentication

### Factor (authentication factor)
**Meaning:** One category of proof: knowledge, possession, or inherence. Assurance comes from combining categories, not duplicating one.
**Usage:** "A code by email and a backup code are the same factor, know-how."
**Related:** MFA, possession factor, knowledge factor

### TOTP (Time-based One-Time Password)
**Meaning:** Codes derived from a shared secret and the current time window, shown by authenticator apps. The secret enrolment step is the security-critical part.
**Usage:** "TOTP codes are six digits because the window, not the length, is the control."
**Related:** MFA, authenticator app, OTP

### Authenticator app
**Meaning:** An app generating TOTP codes or approving prompts from a shared secret or key pair. Push approval is vulnerable to fatigue attacks without number matching.
**Usage:** "Number matching in the authenticator app stopped the fatigue approvals."
**Related:** TOTP, MFA, push fatigue

### Step-up authentication
**Meaning:** Requiring stronger authentication for a sensitive action than for ordinary browsing, such as a passkey check before changing payout details. It is scoped to the action.
**Usage:** "Step-up with a fresh passkey before showing the payment method."
**Related:** MFA, re-authentication, risk-based authentication

### Passkey
**Meaning:** A WebAuthn credential backed by an asymmetric key pair, the private key held by the authenticator or device. Sign-in is phishing-resistant because the origin is bound into the signature.
**Usage:** "Passkeys remove the password entirely, the site gets a public key."
**Related:** WebAuthn, public key credential, discoverable credential

### WebAuthn (Web Authentication API)
**Meaning:** The browser API for creating and asserting passkeys with `navigator.credentials`, keyed to the site's origin. Phishing sites cannot collect a reusable secret from it.
**Usage:** "WebAuthn binds the credential to our origin, so lookalike domains get nothing."
**Related:** passkey, credential creation, assertion

### Discoverable credential (resident key)
**Meaning:** A passkey stored on the authenticator that identifies itself during sign-in, so the user need not type a username first. It enables usernameless login.
**Usage:** "With a discoverable credential the login form is one tap."
**Related:** passkey, WebAuthn, usernameless flow

### Attestation
**Meaning:** The authenticator's signed statement about a credential's origin and model, returned at registration. Relying parties may require it for enterprise assurance levels.
**Usage:** "Require attestation for admin passkeys so only managed hardware enrols."
**Related:** WebAuthn, credential creation, assurance

### RBAC (Role-Based Access Control)
**Meaning:** Permissions assigned to roles, and roles assigned to users, with least privilege drawn along the role boundaries. It scales when roles match job functions.
**Usage:** "RBAC says support can read orders but the refund role is finance-only."
**Related:** ABAC, permission, role, least privilege

### Role
**Meaning:** A named bundle of permissions in RBAC, assigned to users instead of granting permissions individually. Role explosion is the failure mode.
**Usage:** "Collapse those six overlapping roles before an audit finds them."
**Related:** RBAC, permission, group

### Permission
**Meaning:** A single allowed action on a resource type, such as `orders:refund`. Authorisation checks permissions, roles are just bundles of them.
**Usage:** "Check the `orders:refund` permission at the handler, not just the role name."
**Related:** RBAC, ABAC, policy

### ABAC (Attribute-Based Access Control)
**Meaning:** Authorisation decisions computed from attributes of the subject, resource, action and environment, such as department, ownership, or time. It is finer-grained than RBAC.
**Usage:** "ABAC allows the edit because the owner attribute matches the requester."
**Related:** RBAC, policy engine, attributes

### Policy (access control policy)
**Meaning:** The written rules deciding who may do what, expressed in code or a policy engine. A policy nobody can read is an incident waiting to be found.
**Usage:** "Put the policy in the policy engine so every service enforces the same rules."
**Related:** ABAC, RBAC, policy engine

### Policy engine
**Meaning:** A service or library evaluating policies centrally, such as OPA, rather than each app reimplementing checks. It returns allow/deny with reasons.
**Usage:** "Centralise the checks in the policy engine, the services just ask."
**Related:** policy, ABAC, authorisation

### Least privilege
**Meaning:** Granting the minimum permissions a principal needs, for the minimum time. Scopes, roles, and break-glass access all serve it. It applies to the app process and its database user too.
**Usage:** "The deploy token had admin scopes, least privilege says read-only plus one job."
**Related:** scope, RBAC, permission

### Token refresh (refresh flow)
**Meaning:** Exchanging a refresh token for a new access token without user interaction. Silent refresh in SPAs must be designed against the cookie and CORS model.
**Usage:** "Refresh silently before expiry so the user never sees a forced logout."
**Related:** refresh token, access token, silent renewal

### Token rotation
**Meaning:** Issuing a new refresh token on each use and invalidating the old one, with reuse detection to catch theft. Rotation turns a stolen token into an alarm.
**Usage:** "Reuse of a rotated refresh token revokes the whole family."
**Related:** refresh token, reuse detection, token family

### Reuse detection
**Meaning:** Treating presentation of an already-rotated refresh token as theft and revoking the token family. It is the canary for refresh-token compromise.
**Usage:** "Reuse detection fired, so every session for that user was revoked."
**Related:** token rotation, refresh token, revocation

### Token revocation
**Meaning:** Invalidating tokens before their natural expiry, which stateless JWTs cannot do alone. Short lifetimes, blocklists, and session stores are the practical tools.
**Usage:** "Password change revokes refresh tokens, access tokens die within five minutes."
**Related:** JWT, session, blocklist

### Password hashing
**Meaning:** Storing a slow, salted hash (bcrypt, scrypt, Argon2id) instead of the password, so a database leak does not yield usable passwords. Fast hashes like MD5 are unsuitable.
**Usage:** "Store an Argon2id hash, a leaked table of SHA-1s is a credential list."
**Related:** salt, bcrypt, Argon2, credential

### Salt
**Meaning:** A unique random value stored with each password hash, defeating precomputed rainbow tables and identical-password detection. It is not secret.
**Usage:** "The salt is per-user and stored beside the hash, the hash is the secret work."
**Related:** password hashing, hash

### API key
**Meaning:** A long-lived shared secret identifying a client application, usually presented in a header. It proves the app, not a user, and suits server-to-server calls.
**Usage:** "The API key identifies the partner app, the user scopes live inside its token."
**Related:** credential, bearer token, secret management

### Client secret
**Meaning:** The confidential client's password in OAuth, used to authenticate token requests. Public clients like SPAs must not embed one.
**Usage:** "Never ship a client secret in browser JavaScript, use PKCE instead."
**Related:** OAuth 2.0, PKCE, confidential client

### Confidential client
**Meaning:** An OAuth client able to keep a secret, typically a server-side app. It gets the client credentials and stronger flows than a public client.
**Usage:** "This is a confidential client, so the code exchange is authenticated."
**Related:** public client, client secret, OAuth 2.0

### Public client
**Meaning:** An OAuth client that cannot keep a secret, such as a browser SPA or mobile app. It relies on PKCE and short-lived tokens.
**Usage:** "An SPA is a public client, PKCE is the protection, not a secret."
**Related:** confidential client, PKCE, OAuth 2.0

### JIT provisioning (just-in-time provisioning)
**Meaning:** Creating the local account on first SSO login from the IdP's claims, instead of pre-provisioning every user. Deprovisioning still needs a lifecycle hook.
**Usage:** "JIT provisioning creates the account at first login, disable on the IdP locks them out."
**Related:** SSO, provisioning, SCIM

### SCIM (System for Cross-domain Identity Management)
**Meaning:** The standard protocol for provisioning and deprovisioning users and groups between an IdP and applications. It keeps accounts in sync including leavers.
**Usage:** "SCIM removes the leaver's account within the hour, no ticket needed."
**Related:** provisioning, SSO, deprovisioning

### Account lockout
**Meaning:** Temporarily rejecting authentication after repeated failures to slow guessing. It must be balanced against denial-of-service on real users.
**Usage:** "Lockout after ten failures with exponential delay, not a permanent ban."
**Related:** rate limiting, brute force, credential stuffing

### Credential stuffing
**Meaning:** Automating logins with username/password pairs leaked from other breaches. Rate limiting, breached-password checks, and MFA blunt it.
**Usage:** "Credential stuffing hit us after another site's leak, the breached-password list caught most."
**Related:** brute force, MFA, rate limiting

### Brute force (password guessing)
**Meaning:** Systematically trying passwords or codes against an account. Slow hashes, throttling, and MFA make it uneconomical.
**Usage:** "Lockout plus slow hashing is what makes brute force pointless."
**Related:** credential stuffing, password hashing, rate limiting

### Remember me
**Meaning:** A long-lived cookie extending a session beyond the browser session, usually tied to a rotating token. It must be revocable and never carry the main credential.
**Usage:** "Remember-me is a separate rotating token, theft revokes just that series."
**Related:** session cookie, refresh token, token rotation

### Break-glass access
**Meaning:** Emergency administrative access that bypasses normal controls under alarm and audit, for when the usual path is broken. It is loud by design.
**Usage:** "Break-glass requires two approvers and pages the on-call, bypass is never silent."
**Related:** least privilege, audit log, emergency access

### Audit log (auth audit)
**Meaning:** The append-only record of authentication and authorisation events with actor, action, target and time. It answers who did what after the incident.
**Usage:** "The audit log showed the token was used from a new country at 03:00."
**Related:** break-glass access, observability, compliance

### Implicit grant abuse / token leakage (log leakage)
**Meaning:** Access tokens ending up in URLs, browser history, analytics, or logs where they remain usable until expiry. URLs are the worst carrier.
**Usage:** "Tokens in the redirect URL ended up in the analytics tool, shorten the lifetime."
**Related:** access token, implicit flow, log hygiene
