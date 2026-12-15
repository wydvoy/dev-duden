# Payments and Commerce

Card compliance, tokenisation, strong customer authentication, payment lifecycles, and fraud vocabulary.

### PCI DSS (Payment Card Industry Data Security Standard)
**Meaning:** The card-brand security standard governing anyone storing, processing, or transmitting card data, with four compliance levels by transaction volume. Scope reduction via a compliant processor is the usual strategy.
**Usage:** "PCI DSS scope is the whole game: hosted fields keep us SAQ-A."
**Related:** SAQ, cardholder data, tokenisation

### SAQ (Self-Assessment Questionnaire)
**Meaning:** The PCI questionnaire tier matching how much card data you touch: SAQ-A for fully outsourced hosted fields, up to SAQ-D for merchants storing data. Your tier follows your architecture.
**Usage:** "Hosted checkout puts us on SAQ-A, the attestation is one page."
**Related:** PCI DSS, hosted fields, compliance

### Cardholder data (CHD)
**Meaning:** The primary account number, expiry, and cardholder name (and service codes) regulated by PCI DSS. Everything else is sensitive authentication data or out of scope.
**Usage:** "Cardholder data never touches our servers, the processor tokenises it."
**Related:** PCI DSS, sensitive authentication data, tokenisation

### Sensitive authentication data (SAD)
**Meaning:** Data like CVV/CVC, PIN, and full track data that may never be stored after authorisation, even encrypted. Copying it into logs is an instant violation.
**Usage:** "The CVV hit the logs, that's sensitive authentication data, purge and rotate."
**Related:** cardholder data, PCI DSS, PAN

### PAN (Primary Account Number)
**Meaning:** The 16-19 digit card number itself, identified by its BIN/IIN prefix and Luhn checksum. Truncation and masking rules format how it may be displayed.
**Usage:** "Show only first six last four of the PAN, never the middle digits."
**Related:** cardholder data, BIN, Luhn check

### BIN / IIN (Bank Identification Number)
**Meaning:** The first 6-8 digits identifying the issuing bank and card product, used for routing, fraud signals, and detecting test cards. Modern BINs are 8 digits.
**Usage:** "The BIN lookup says prepaid, raise the fraud score."
**Related:** PAN, issuer, fraud screening

### Luhn check (mod-10)
**Meaning:** The checksum every genuine PAN passes, used to catch typos and test numbers locally. Passing Luhn proves nothing about validity, only shape.
**Usage:** "Luhn filters typos at the form, the issuer decides the rest."
**Related:** PAN, validation, test card

### Tokenisation (payment tokenisation)
**Meaning:** Replacing card data with a vault token the merchant stores and reuses, while the real PAN stays with the processor or network. Network tokens also carry cryptograms per transaction.
**Usage:** "Tokenisation means our database holds tokens, no PAN anywhere."
**Related:** payment token, vault, PCI DSS scope

### Payment token
**Meaning:** The surrogate reference for a payment instrument, safe to store and charge against through the vault provider. Tokens are scoped to the merchant and revocable.
**Usage:** "Charge the payment token for the renewal, the card never re-enters."
**Related:** tokenisation, vault, stored credential

### Vault (payment vault)
**Meaning:** The PCI-scoped store mapping tokens to PANs, operated by the processor. Merchants query it; they do not replicate it.
**Usage:** "The processor's vault holds the PAN, our token is useless elsewhere."
**Related:** tokenisation, PCI DSS

### Card vault migration / token portability
**Meaning:** Moving tokens between processors, which often requires vault-to-vault transfer programs because tokens are processor-specific. It is a procurement project, not a copy job.
**Usage:** "Token portability drove the processor switch timeline, budget months."
**Related:** vault, tokenisation, vendor lock-in

### Hosted fields
**Meaning:** Iframes from the processor collecting card inputs directly, so the PAN travels browser-to-processor and never touches the merchant page or server. Skeptical CSP framing is the integration cost.
**Usage:** "Hosted fields keep our PCI scope at SAQ-A."
**Related:** SAQ, iframes, PCI DSS scope

### Hosted payment page (redirect)
**Meaning:** Checkout completed on the processor's domain, returning the buyer by redirect with a result token. Card data never enters your origin at all.
**Usage:** "The hosted page handles 3DS, we just consume the webhook result."
**Related:** redirect flow, 3DS, webhook

### Payment intent
**Meaning:** A server-created object declaring amount, currency, and payment methods before collection, moving through requires-payment-method -> requires-confirmation -> succeeded states. It is the modern API centrepiece.
**Usage:** "Create the payment intent server-side, confirm it client-side."
**Related:** confirmation, payment method, idempotency key

### Payment method
**Meaning:** The customer's chosen instrument: card, wallet, bank debit, buy-now-pay-later. Each has its own authorisation, refund, and authentication rules.
**Usage:** "Enable payment methods per market, cards dominate one, wallets another."
**Related:** payment intent, card, wallet

### Authorisation (payment authorisation)
**Meaning:** The issuer's approval hold on funds for a payment, before capture and settlement. Authorisation is not settlement, and holds expire.
**Usage:** "Authorised is not captured, settle within the hold window or re-authorise."
**Related:** capture, settlement, hold expiry

### Capture (settlement capture)
**Meaning:** Finalising an authorised payment, moving funds from hold to settlement. Auto-capture runs immediately; manual capture suits pre-orders and hotels.
**Usage:** "Manual capture after shipment, card schemes allow 7 days."
**Related:** authorisation, settlement, delayed capture

### Settlement
**Meaning:** The batch process delivering captured funds to the merchant via acquirer, minus fees, on a payout schedule. Settlement date is accounting time, not payment time.
**Usage:** "Settlement lands T+2, cash-flow planning uses that date."
**Related:** capture, payout, acquirer

### Payout
**Meaning:** The transfer of settled funds to the merchant's bank account, net of fees and reserves. Marketplaces pay out to sellers; platforms to merchants.
**Usage:** "The payout is net of interchange and the rolling reserve."
**Related:** settlement, marketplace, reserve

### Refund
**Meaning:** Returning captured funds to the original payment instrument, creating a negative settlement entry. Refunds to a different card are generally prohibited.
**Usage:** "Refund to the original instrument only, or the scheme fines you."
**Related:** chargeback, reversal, partial refund

### Partial refund
**Meaning:** Returning part of a captured payment, common for partial returns and adjustments. The remainder stays settled.
**Usage:** "Issue a partial refund for the returned item, keep the shipping charge."
**Related:** refund, capture

### Reversal (authorisation reversal)
**Meaning:** Releasing an uncaptured authorisation hold before settlement. It refunds nothing because nothing settled.
**Usage:** "Void the authorisation with a reversal, capture never happened."
**Related:** authorisation, refund, void

### Void
**Meaning:** Cancelling an authorised-but-unsettled transaction, releasing the hold. After capture a void is impossible and a refund is required.
**Usage:** "Void within the hour, after batch cutoff it's a refund."
**Related:** reversal, capture, settlement

### Chargeback (dispute)
**Meaning:** The issuer forcibly reversing a settled payment after a cardholder dispute, with fees and evidence deadlines. Chargeback ratio is a monitored merchant-health metric.
**Usage:** "The chargeback arrived with a 7-day evidence deadline, attach the delivery proof."
**Related:** dispute, representment, refund

### Dispute (payment dispute)
**Meaning:** The formal cardholder claim process after a chargeback, where merchant evidence may reverse the debit. Reasons map to products not received, fraud, cancelled recurring, and more.
**Usage:** "Contest the dispute with tracking data, the reason code is 'product not received'."
**Related:** chargeback, reason code, evidence

### Representment
**Meaning:** The merchant's evidence submission arguing a chargeback should be reversed. Win rates depend on reason code and documentation quality.
**Usage:** "Representment won on the AVS mismatch, the address proof was complete."
**Related:** chargeback, dispute, evidence pack

### Reason code (dispute reason)
**Meaning:** The numeric/category label (10.x web, 13.x consumer disputes in Visa's scheme) classifying chargebacks. Monitoring by reason code finds product bugs masquerading as fraud.
**Usage:** "Reason-code 10.4 spikes mean the cancel button lies, fix the flow."
**Related:** chargeback, dispute

### 3DS (3-D Secure)
**Meaning:** The issuer-authentication protocol (Visa Secure, Mastercard Identity Check) adding a challenge or frictionless risk check to card payments. It shifts fraud liability when applied.
**Usage:** "3DS frictionless approval still lands most EU traffic, challenges are the exception."
**Related:** SCA, liability shift, challenge

### SCA (Strong Customer Authentication)
**Meaning:** The European PSD2 requirement for two-factor authentication on electronic payments, with exemptions and transaction-risk analysis. It is the regulatory driver behind 3DS2 in Europe.
**Usage:** "SCA mandated the 3DS challenge on every EU card payment over threshold."
**Related:** 3DS, PSD2, exemptions

### Liability shift
**Meaning:** The rule moving fraud-chargeback liability to the issuer when 3DS authentication was applied and passed. It does not cover non-fraud disputes.
**Usage:** "Liability shift applies, this fraud chargeback comes back to the issuer."
**Related:** 3DS, chargeback, fraud

### Frictionless flow (risk-based exemption)
**Meaning:** 3DS approval without a visible challenge, decided by issuer risk scoring and exemptions like TRA. It is the default good path and improves conversion.
**Usage:** "Frictionless rate is 92%, the challenge flow is the conversion leak."
**Related:** 3DS, SCA, challenge

### Challenge flow (3DS challenge)
**Meaning:** The visible issuer step (app approval, OTP, biometric) inside 3DS when risk demands it. Abandonment concentrates here, so UX and fallback matter.
**Usage:** "Challenge abandonment spiked on OTP delivery delays, add bank-app fallback."
**Related:** 3DS, frictionless flow, abandonment

### ECI (Electronic Commerce Indicator)
**Meaning:** The 3DS value (05/06/07 in legacy) telling schemes how authenticated a transaction was, driving liability shift. Modern flows carry it in the cryptogram/EMVCo fields.
**Usage:** "ECI 05 means fully authenticated, the acquirer routes it accordingly."
**Related:** 3DS, liability shift

### AVS (Address Verification Service)
**Meaning:** The issuer check comparing the billing address/ postcode against card records, returning match levels. Mismatches feed fraud scoring, not automatic declines.
**Usage:** "AVS partial match plus a velocity hit raised the score past threshold."
**Related:** CVV, fraud screening, issuer

### CVV/CVC/CID (Card Verification Value)
**Meaning:** The 3-digit (or 4 on Amex) code printed on the card proving physical possession at entry. It validates the session and is never stored post-authorisation.
**Usage:** "Check the CVC at checkout, then destroy it, storage is banned."
**Related:** sensitive authentication data, AVS

### Interchange (interchange fee)
**Meaning:** The fee from acquirer to issuer per transaction, set by card networks and varying by card type, channel, and region. It is the floor of merchant pricing.
**Usage:** "Interchange-plus pricing shows the true cost line by line."
**Related:** acquirer, scheme fee, merchant service charge

### Scheme fee (network fee)
**Meaning:** The card network's per-transaction assessment on top of interchange. Together they form most of the merchant service charge.
**Usage:** "The scheme fee doubled on cross-border, that's the pricing page surprise."
**Related:** interchange, merchant service charge

### Merchant service charge (MSC)
**Meaning:** The blended or interchange-plus total percentage and fixed fee a merchant pays per transaction. Blended pricing hides card-mix risk from the merchant.
**Usage:** "Blended MSC at 2.9% overcharges us on premium cards, go interchange-plus."
**Related:** interchange, scheme fee, acquirer

### Acquirer (merchant acquirer)
**Meaning:** The licensed institution settling card transactions to merchants and bearing scheme membership. Processors may front for acquirers or be the acquirer itself.
**Usage:** "The acquirer underwrites the account and sets the reserve."
**Related:** issuer, processor, settlement

### Issuer (card issuer)
**Meaning:** The bank that issued the cardholder's card and approves or declines authorisations. Issuer risk rules drive declines no merchant setting overrides.
**Usage:** "Soft declines are issuer-side, retry logic belongs in the payment intent states."
**Related:** acquirer, authorisation, decline

### Processor (payment processor)
**Meaning:** The technology company integrating gateways, vaults, fraud tools, and settlement for merchants. Some processors are also acquirers; many are not.
**Usage:** "The processor abstracts three acquirers behind one API."
**Related:** acquirer, gateway, tokenisation

### Gateway (payment gateway)
**Meaning:** The service routing authorisation requests between merchant, processor/acquirer, and issuer. Gateways also host fraud screens and token vaults.
**Usage:** "Route through a second gateway for failover on issuer timeouts."
**Related:** processor, acquirer, authorisation

### Soft decline
**Meaning:** A temporary refusal (insufficient funds, issuer unavailable) where retrying later or with another method often succeeds. Distinguished from hard declines like stolen card.
**Usage:** "Soft decline on first attempt, our retry schedule recovered 30%."
**Related:** decline, retry, issuer

### Hard decline
**Meaning:** A permanent refusal (closed account, reported stolen, invalid card) where retrying the same instrument is pointless. The customer must supply a new method.
**Usage:** "Hard decline is terminal, prompt for a different card immediately."
**Related:** soft decline, decline code

### Decline code
**Meaning:** The issuer/gateway classification of a refusal (51 insufficient funds, 05 do not honour, etc.) guiding retry and UX copy. Mapping them well is where recovery rates are won.
**Usage:** "Map decline codes to specific recovery copy, generic 'failed' converts nobody."
**Related:** soft decline, hard decline, dunning

### Dunning (dunning management)
**Meaning:** The retry, notification, and recovery programme for failed recurring payments. Smart retries by decline code and card-updater tokens recover much of involuntary churn.
**Usage:** "Dunning with account updater recovered a fifth of failed renewals."
**Related:** decline code, recurring billing, involuntary churn

### Involuntary churn
**Meaning:** Subscribers lost to payment failures rather than cancellation intent. It is measured separately because dunning, not product, is the fix.
**Usage:** "Involuntary churn is 40% of our losses, attackers: expired cards."
**Related:** dunning, recurring billing

### Account updater (network token updater)
**Meaning:** The card-network service pushing changed PANs (new expiry, reissued card) to merchants/processors so stored credentials keep working. It silently prevents a class of declines.
**Usage:** "Account updater fixed the expiry declines before customers noticed."
**Related:** tokenisation, network token, dunning

### Stored credential (COF credential)
**Meaning:** A tokenised card-on-file agreement governing recurring and merchant-initiated transactions, with its own mandate and notification rules. Initial and subsequent MITs are distinguished.
**Usage:** "Register the stored credential at first payment so renewals are MITs."
**Related:** MIT, tokenisation, recurring billing

### MIT (Merchant-Initiated Transaction)
**Meaning:** A charge initiated by the merchant under a prior agreement, without the cardholder present. Schemes require the initial customer-initiated transaction reference (MIT exemption) to flow.
**Usage:** "The renewal is an MIT, carry the original transaction reference."
**Related:** stored credential, CIT, exemptions

### CIT (Customer-Initiated Transaction)
**Meaning:** A payment the cardholder triggers in the moment, distinct from merchant-initiated renewals. SCA treatment differs between the two.
**Usage:** "First purchase is CIT, renewals follow as MITs under the mandate."
**Related:** MIT, SCA

### Recurring billing (subscription billing)
**Meaning:** Scheduled charges against a stored credential on a plan cadence, with trial, proration, and dunning attached. It is a lifecycle system, not a cron job.
**Usage:** "Recurring billing owns proration and dunning, the checkout only enrols."
**Related:** subscription, dunning, stored credential

### Subscription (billing subscription)
**Meaning:** The recurring entitlement with plan, price, status (trialing, active, past_due, cancelled), and renewal anchors. Payment method and subscription are separate objects.
**Usage:** "The subscription is past_due, dunning owns its recovery attempts."
**Related:** recurring billing, proration, entitlement

### Proration (prorated billing)
**Meaning:** Charging or crediting the unused slice of a period when a plan changes mid-cycle. Credit balances and invoice items carry the fractions.
**Usage:** "Proration credited the downgrade, the invoice shows both slices."
**Related:** subscription, invoice, plan change

### Invoice (payment invoice)
**Meaning:** The billed document for a subscription period or one-off charge, with line items, tax, payments applied, and due state. Invoices and payment intents are related but distinct.
**Usage:** "The invoice is open, the payment intent retries against it."
**Related:** payment intent, subscription, tax

### Checkout session
**Meaning:** A hosted or embedded checkout object bundling line items, success/cancel URLs, and payment-method options into one redirect or widget. It defers amount integrity to the server.
**Usage:** "Create the checkout session server-side, prices never come from the client."
**Related:** hosted payment page, payment intent, line items

### Line items
**Meaning:** The priced components of a checkout or invoice: description, quantity, unit amount, tax treatment. Server-defined line items are the anti-tampering boundary.
**Usage:** "Compute line items on the server, the client only names products."
**Related:** checkout session, invoice, amount integrity

### Amount integrity (server-side pricing)
**Meaning:** The rule that amounts, discounts, and tax are computed server-side from trusted data. Client-supplied totals are display hints at best.
**Usage:** "The client total was a suggestion, server line items charged €19."
**Related:** line items, checkout session, tampering

### Webhooks for payments (payment webhooks)
**Meaning:** Signed provider events (succeeded, failed, dispute opened) delivered asynchronously to fulfil orders. Checkout redirects are hints; webhooks are the truth.
**Usage:** "Fulfil on the payment webhook, the redirect return lies during outages."
**Related:** webhook, webhook signature, idempotency

### Webhook signature (payments)
**Meaning:** The HMAC over the raw payment-webhook body with the endpoint secret, verified before any fulfilment. Replay tolerance windows bound timestamp attacks.
**Usage:** "Verify the payment webhook signature over raw bytes, then enqueue."
**Related:** webhooks for payments, HMAC

### Event id (payment event deduplication)
**Meaning:** The provider's stable event identifier used to deduplicate webhook deliveries, since retries repeat the same event. Processing must be idempotent per event id.
**Usage:** "Deduplicate on the provider event id, refunds delivered twice."
**Related:** webhooks for payments, idempotency key

### Idempotency key (payments)
**Meaning:** The client-supplied uniqueness key (UUID header) making payment creation retries safe: same key returns the same payment intent, never a second charge. Servers persist key->result for 24 h+.
**Usage:** "Retry checkout creation with the same idempotency key, one intent only."
**Related:** payment intent, deduplication

### Fraud screening (fraud checks)
**Meaning:** Pre/post-authorisation risk scoring from device, velocity, AVS/CVV, BIN, and behavioural signals, with allow/review/decline outcomes. Screening thresholds trade conversion against loss.
**Usage:** "Fraud screening put the order in manual review, velocity tripped it."
**Related:** velocity check, risk score, chargeback

### Risk score
**Meaning:** The numeric probability a transaction is fraudulent, produced by rules or models, mapped to actions. Scores need calibration monitoring, not just thresholds.
**Usage:** "The risk score drifted after the attacker tools updated, recalibrate weekly."
**Related:** fraud screening, velocity check

### Velocity check (velocity limits)
**Meaning:** Counting attempts per card, IP, device, or account in a window to catch testing and bursts. Card-testing attacks are visible first in velocity.
**Usage:** "Velocity limits stopped the card-testing run within minutes."
**Related:** fraud screening, card testing

### Card testing (carding)
**Meaning:** Small authorisation attempts cycling stolen card numbers to find live ones, often via donations or $0.50 charges. Rate limits and CAPTCHA-free friction are the answers.
**Usage:** "Card testing burned 4,000 micro-charges, the velocity rule killed it."
**Related:** velocity check, fraud screening

### Friendly fraud
**Meaning:** A legitimate cardholder disputing a real purchase (forgot, buyer's remorse, family member used card). Evidence and clear descriptors, not fraud tools, win these.
**Usage:** "Friendly fraud is half our chargebacks, the descriptor fix cut them."
**Related:** chargeback, dispute, descriptor

### Descriptor (statement descriptor)
**Meaning:** The text on the cardholder statement identifying merchant and transaction. Clear descriptors measurably reduce friendly-fraud disputes.
**Usage:** "The descriptor said the parent company name, disputes spiked."
**Related:** friendly fraud, chargeback

### Rolling reserve
**Meaning:** A percentage of settlements withheld by the acquirer against future chargebacks, released after a delay. High-risk categories carry reserves.
**Usage:** "The rolling reserve is 10% for 180 days, price it into margin."
**Related:** payout, acquirer, chargeback

### Reserve (processor reserve)
**Meaning:** Funds held back from payout as collateral against disputes and refunds. Reserves appear in marketplace and high-risk onboarding.
**Usage:** "A reserve appeared after the dispute spike, cash flow tightens."
**Related:** rolling reserve, payout

### Marketplace / platform payments (split payments)
**Meaning:** Collecting one buyer payment and splitting it between platform commission and seller payout, with KYC'd connected accounts. Funds-flow regulation decides who may hold money.
**Usage:** "Marketplace payouts need destination charges so sellers are merchants of record."
**Related:** payout, connected account, commission

### Connected account (platform account)
**Meaning:** A seller/provider account under a platform's payments umbrella, receiving its split of transactions. Onboarding, tax forms, and payout schedules attach here.
**Usage:** "Onboard each seller as a connected account before their first payout."
**Related:** marketplace, payout, KYC

### KYC (Know Your Customer)
**Meaning:** Identity verification legally required before a merchant or seller can transact or receive payouts. Failed KYC blocks payout, not checkout.
**Usage:** "Payouts held until KYC completes, the seller dashboard shows what's missing."
**Related:** connected account, compliance, KYB

### KYB (Know Your Business)
**Meaning:** Business-entity verification for merchants and sellers: registration, owners, sanctions screening. It parallels KYC at company level.
**Usage:** "KYB checks the company registry and beneficial owners before activation."
**Related:** KYC, compliance

### PSD2 (Payment Services Directive 2)
**Meaning:** The EU directive mandating SCA, open-banking access, and licensing for payment services. It is the law behind European 3DS challenges.
**Usage:** "PSD2 SCA exemptions decide how many challenges we send."
**Related:** SCA, 3DS, open banking

### Open banking (payment initiation)
**Meaning:** Bank-account payments initiated through regulated APIs with the account holder's consent, an alternative rail to cards. It trades card protections for lower cost.
**Usage:** "Open banking payouts skip card fees but lose chargeback cover."
**Related:** PSD2, bank transfer, SEPA

### SEPA (Single Euro Payments Area)
**Meaning:** The European credit-transfer and direct-debit schemes, including instant SEPA credit transfers. Direct debit mandates mirror card-on-file stored credentials.
**Usage:** "SEPA direct debit powers the subscriptions in the eurozone."
**Related:** open banking, direct debit mandate

### Direct debit mandate
**Meaning:** The standing authorisation for SEPA (or ACH) debits against a bank account, signed once and charged repeatedly. Revocation and notification rules are scheme-defined.
**Usage:** "The SEPA mandate reference rides every debit file."
**Related:** SEPA, recurring billing, stored credential

### ACH (Automated Clearing House)
**Meaning:** The US batch bank-transfer network for debits and credits, underlying many US recurring payments. Settlement is slower and returns differ from cards.
**Usage:** "ACH debits settle in days, dunning differs from card retries."
**Related:** direct debit mandate, recurring billing

### Test mode / test cards
**Meaning:** Sandbox environments and published test PANs (4242..., forcing declines with specific numbers) for exercising flows without real money. Live-mode misuse is a classic incident.
**Usage:** "Test mode cards simulate 3DS failure and declines per number."
**Related:** sandbox, decline code, staging

### Live mode / production keys
**Meaning:** Real-money credentials, separated from test keys by environment and scope, never committed or logged. Key rotation and restricted keys limit blast radius.
**Usage:** "Prod keys live only in the server env, restricted to charges only."
**Related:** API key, secrets management, test mode

### Restricted key (scoped API key)
**Meaning:** A processor key limited to specific resources (read-only events, charges-only) for embeds and jobs. Least privilege applied to payment credentials.
**Usage:** "The worker gets a restricted key that can create intents, nothing else."
**Related:** live mode, API key, least privilege

### Reconciliation (payment reconciliation)
**Meaning:** Matching internal orders to processor settlements, payouts, fees, and refunds daily. Unreconciled breaks are where revenue leaks hide.
**Usage:** "Daily reconciliation found €40k of uncaptured authorisations."
**Related:** settlement, payout, accounting

### Refund lag / refund timing
**Meaning:** The days between refund issuance and cardholder-visible credit, set by issuer/scheme timelines. Support copy must quote the scheme window, not hope.
**Usage:** "Quote 5-10 business days for refunds, the issuer controls the rest."
**Related:** refund, issuer

### Currency / minor units (amount in cents)
**Meaning:** Payment amounts are integers in the currency's minor unit (cents, pence; zero-decimal currencies like JPY take whole units). Floats for money are bugs in waiting.
**Usage:** "Send 1999 for €19.99, floats rounded a cent away in testing."
**Related:** amount integrity, decimal arithmetic

### Zero-decimal currency
**Meaning:** Currencies (JPY, KRW, HUF and others) with no minor unit, where the amount is the whole number. Assuming ×100 undercharges by 100×.
**Usage:** "JPY is zero-decimal, our ×100 handler charged a hundredth."
**Related:** currency, minor units

### FX / currency conversion (payments)
**Meaning:** Converting charge or payout currency, with the provider's rate, markup, and DCC rules (dynamic currency conversion offered at checkout). Quotes expire quickly.
**Usage:** "DCC markup was 7%, finance disabled it for conversion loss."
**Related:** currency, settlement, payout

### DCC (Dynamic Currency Conversion)
**Meaning:** Offering cardholders payment in their home currency at the point of sale, at a marked-up rate. It converts at checkout; the merchant still settles base.
**Usage:** "DCC converted tourists at +6%, opt-out UX hid it until complaints."
**Related:** FX, currency conversion

### Tax on payments (VAT/GST handling)
**Meaning:** Computing indirect tax per jurisdiction on line items before capture, with marketplace facilitator rules shifting liability. Tax is part of the charged amount in most APIs.
**Usage:** "Tax lines ride the invoice, marketplace rules make us liable in some states."
**Related:** invoice, line items, marketplace facilitator

### Marketplace facilitator (deemed supplier)
**Meaning:** The platform legally responsible for collecting and remitting VAT/GST on third-party sales in many jurisdictions. It decides who files what where.
**Usage:** "As marketplace facilitator we remit VAT on seller sales in the EU."
**Related:** marketplace, tax on payments

### Chargeback guarantee / payment guarantee
**Meaning:** A provider absorbing eligible fraud chargebacks for covered transactions: for a fee and under rules. It transfers risk, not the need for controls.
**Usage:** "The chargeback guarantee covers fraud reason codes only, product disputes stay ours."
**Related:** chargeback, liability shift

### Radar / fraud rules engine (processor tools)
**Meaning:** The processor's configurable rule/model layer scoring transactions (velocity, blocklists, risk bands) feeding allow/review/block actions. Rules need the same changelog discipline as code.
**Usage:** "Tune the radar rule, the new BIN range is testing us."
**Related:** fraud screening, risk score

### Blocklist (deny list)
**Meaning:** Explicitly refused cards, emails, IPs, or devices for fraud/carding patterns. Blocklists need expiry and review or they fossilise into false positives.
**Usage:** "The blocklist caught the card-testing ring, review it monthly."
**Related:** velocity check, fraud screening

### Manual review (payment review queue)
**Meaning:** Human inspection of flagged transactions before capture, with service-level deadlines before holds expire. Review queues are a fraud-cost centre that must be sized.
**Usage:** "Manual review clears in 4 hours, inside the authorisation window."
**Related:** authorisation, hold expiry, fraud screening

### Hold expiry (authorisation window)
**Meaning:** The scheme deadline (commonly 7 days, longer for some MCCs) to capture after authorisation before the hold lapses. Expiry forces re-authorisation.
**Usage:** "Hold expiry hit at day 7, the shipment delay cost a re-auth."
**Related:** authorisation, capture

### Delayed capture (manual capture)
**Meaning:** Authorising now and capturing later, for preorders, hotels, and fulfilment-later flows. It needs explicit void/expiry handling.
**Usage:** "Delayed capture at shipment, authorise at order for the travel stock."
**Related:** capture, authorisation, hold expiry
