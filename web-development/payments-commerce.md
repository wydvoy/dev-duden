# Payments and Commerce

Card compliance, tokenisation, strong customer authentication, payment lifecycles, and fraud vocabulary.

### PCI DSS (Payment Card Industry Data Security Standard)
**Meaning:** The security standard for anyone who stores, processes or transmits card data, currently version 4.0.1. The card brands sort merchants into levels by yearly transactions, which decides how compliance is proven. Hosted payment fields keep most card data away from your systems and cut the effort.
**Usage:** "PCI DSS scope is the whole game: hosted fields keep us SAQ-A."
**Related:** SAQ, cardholder data, tokenisation
**Plain:** A security standard for everyone who stores, handles or sends card data. How strictly you must prove it depends on how many payments you take, and most shops reduce the work by using a payment provider.
**Simple:** A café lets a certified payment company handle every card swipe, so the café itself has far fewer security rules to follow.

### SAQ (Self-Assessment Questionnaire)
**Meaning:** The PCI questionnaire tier matching how much card data you touch: SAQ-A for fully outsourced hosted fields, up to SAQ-D for merchants storing data. Your tier follows your architecture.
**Usage:** "Hosted checkout puts us on SAQ-A, the attestation is one page."
**Related:** PCI DSS, hosted fields, compliance
**Plain:** A security questionnaire businesses fill in for the card-security standard. Which version you get depends on how much card data your setup touches, from fully handed off to a processor up to storing it yourself.
**Simple:** A shop that never touches card numbers fills in a one-page checklist; one that keeps them on file gets a thick binder.

### Cardholder data (CHD)
**Meaning:** The primary account number, expiry, and cardholder name (and service codes) regulated by PCI DSS. Everything else is sensitive authentication data or out of scope.
**Usage:** "Cardholder data never touches our servers, the processor tokenises it."
**Related:** PCI DSS, sensitive authentication data, tokenisation
**Plain:** Cardholder data is the card number, expiry date and cardholder name, plus certain service codes, which the card-security rules protect. Other card details fall into a separate, stricter category or outside the rules.
**Simple:** The name, long number and expiry printed on the front of your card are the parts the rules guard.

### Sensitive authentication data (SAD)
**Meaning:** Data like CVV/CVC, PIN, and full track data that may never be stored after authorisation, even encrypted. Copying it into logs is an instant violation.
**Usage:** "The CVV hit the logs, that's sensitive authentication data, purge and rotate."
**Related:** cardholder data, PCI DSS, PAN
**Plain:** Secret card details, like the security code, PIN and full magnetic-stripe data, that must never be kept after a payment is approved, not even encrypted. Letting them slip into logs breaks the rules immediately.
**Simple:** A waiter may glance at the three-digit code on the back to pay, but must never write it on the order pad.

### PAN (Primary Account Number)
**Meaning:** The 16-19 digit card number itself, identified by its BIN/IIN prefix and Luhn checksum. Truncation and masking rules format how it may be displayed.
**Usage:** "Show only first six last four of the PAN, never the middle digits."
**Related:** cardholder data, BIN, Luhn check
**Plain:** The long card number itself. Its first digits identify the issuing bank, its last digit is a typo check, and rules limit how much of it may be shown.
**Simple:** A receipt shows only "•••• 4821" instead of your whole card number.

### BIN / IIN (Bank Identification Number)
**Meaning:** The first 6-8 digits identifying the issuing bank and card product, used for routing, fraud signals, and detecting test cards. Modern BINs are 8 digits.
**Usage:** "The BIN lookup says prepaid, raise the fraud score."
**Related:** PAN, issuer, fraud screening
**Plain:** The first six to eight digits of a card number, identifying which bank issued it and what kind of card it is. Payments use them for routing, fraud signals and spotting test cards.
**Simple:** Like an area code, the first digits of your card tell a shop which bank and card type it is dealing with.

### Luhn check (mod-10)
**Meaning:** The checksum every genuine PAN passes, used to catch typos and test numbers locally. Passing Luhn proves nothing about validity, only shape.
**Usage:** "Luhn filters typos at the form, the issuer decides the rest."
**Related:** PAN, validation, test card
**Plain:** A quick math check every real card number passes, used to catch typing mistakes right in the form. Passing it only means the number looks right, not that the card exists or works.
**Simple:** You mistype one digit and the form instantly turns red, before contacting any bank.

### Tokenisation (payment tokenisation)
**Meaning:** Replacing card data with a vault token the merchant stores and reuses, while the real PAN stays with the processor or network. Network tokens also carry cryptograms per transaction.
**Usage:** "Tokenisation means our database holds tokens, no PAN anywhere."
**Related:** payment token, vault, PCI DSS scope
**Plain:** Card details are swapped for a stand-in code (a token) the shop stores and reuses, while the real card number stays with the payment company or card network. Some tokens also create a one-time code per purchase.
**Simple:** A coat check keeps your coat and gives you a numbered ticket; you hold the ticket, never the coat room key.

### Payment token
**Meaning:** The surrogate reference for a payment instrument, safe to store and charge against through the vault provider. Tokens are scoped to the merchant and revocable.
**Usage:** "Charge the payment token for the renewal, the card never re-enters."
**Related:** tokenisation, vault, stored credential
**Plain:** A stand-in code for a customer's card or account that's safe to store and charge through the company holding the real details. It works only for that shop and can be cancelled.
**Simple:** A gym keeps a membership tag for your card, so it bills you monthly; the tag is useless at any other gym.

### Vault (payment vault)
**Meaning:** The PCI-scoped store mapping tokens to PANs, operated by the processor. Merchants query it; they do not replicate it.
**Usage:** "The processor's vault holds the PAN, our token is useless elsewhere."
**Related:** tokenisation, PCI DSS
**Plain:** A highly protected store, run by the payment processor, that links each stand-in code to the real card number. Shops ask it to charge a token, but never keep their own copy.
**Simple:** A bank safe-deposit room: you hold box number 12, the bank holds the contents, and you never copy them home.

### Card vault migration / token portability
**Meaning:** Moving tokens between processors, which often requires vault-to-vault transfer programs because tokens are processor-specific. It is a procurement project, not a copy job.
**Usage:** "Token portability drove the processor switch timeline, budget months."
**Related:** vault, tokenisation, vendor lock-in
**Plain:** Moving saved card stand-in codes from one payment processor to another. Each processor's codes work only with it, so the move usually needs a special transfer between their secure stores and takes careful planning.
**Simple:** Switching gyms, your old gym's member card won't open the new doors; both gyms must arrange to move your membership.

### Hosted fields
**Meaning:** Iframes from the processor collecting card inputs directly, so the PAN travels browser-to-processor and never touches the merchant page or server. Skeptical CSP framing is the integration cost.
**Usage:** "Hosted fields keep our PCI scope at SAQ-A."
**Related:** SAQ, iframes, PCI DSS scope
**Plain:** The card-number boxes on a checkout page are actually small embedded windows from the payment processor. Card details go straight from the browser to the processor, never through the shop's page or server.
**Simple:** A sealed drop box from the bank sits in a shop: you slip your card details in, and only the bank opens it.

### Hosted payment page (redirect)
**Meaning:** Checkout completed on the processor's domain, returning the buyer by redirect with a result token. Card data never enters your origin at all.
**Usage:** "The hosted page handles 3DS, we just consume the webhook result."
**Related:** redirect flow, 3DS, webhook
**Plain:** The buyer is sent to the payment processor's own website to pay, then sent back with a result. Card details never enter the shop's website at all.
**Simple:** At a market stall, you're walked to the bank's booth to pay, then return to collect your goods with a receipt.

### Payment intent
**Meaning:** A server-created object declaring amount, currency, and payment methods before collection, moving through requires-payment-method -> requires-confirmation -> succeeded states. It is the modern API centrepiece.
**Usage:** "Create the payment intent server-side, confirm it client-side."
**Related:** confirmation, payment method, idempotency key
**Plain:** The shop's server first creates a record stating the amount, currency and allowed payment types, before collecting payment details. The record then moves through stages, such as needing a payment method, needing confirmation, and succeeded.
**Simple:** A restaurant writes the bill first; it waits for your card, then your tap to confirm, then gets marked paid.

### Payment method
**Meaning:** The customer's chosen instrument: card, wallet, bank debit, buy-now-pay-later. Each has its own authorisation, refund, and authentication rules.
**Usage:** "Enable payment methods per market, cards dominate one, wallets another."
**Related:** payment intent, card, wallet
**Plain:** The way a customer chooses to pay, such as a card, phone wallet, bank transfer or pay-later plan. Each has its own rules for approval, refunds and checking identity.
**Simple:** At checkout you pick card, phone tap or pay in four installments, and each follows its own refund rules.

### Authorisation (payment authorisation)
**Meaning:** The issuer's approval hold on funds for a payment, before capture and settlement. Authorisation is not settlement, and holds expire.
**Usage:** "Authorised is not captured, settle within the hold window or re-authorise."
**Related:** capture, settlement, hold expiry
**Plain:** The card's bank approves a payment and puts the money on hold, before it's actually taken. A hold isn't a completed payment, and it expires if not used.
**Simple:** A hotel holds some money on your card at check-in; nothing is taken yet, and the hold eventually disappears.

### Capture (settlement capture)
**Meaning:** Finalising an authorised payment, moving funds from hold to settlement. Auto-capture runs immediately; manual capture suits pre-orders and hotels.
**Usage:** "Manual capture after shipment, card schemes allow 7 days."
**Related:** authorisation, settlement, delayed capture
**Plain:** Finishing an approved payment, so the held money moves on toward the shop. It can happen automatically right away, or later by hand, which suits pre-orders and hotels.
**Simple:** A bookstore holds the money when you pre-order, and only takes it the day the book ships.

### Settlement
**Meaning:** The batch process delivering captured funds to the merchant via acquirer, minus fees, on a payout schedule. Settlement date is accounting time, not payment time.
**Usage:** "Settlement lands T+2, cash-flow planning uses that date."
**Related:** capture, payout, acquirer
**Plain:** Captured payments are gathered in batches and sent to the shop through its bank, minus fees, on a set schedule. The settlement date is when money arrives for accounting, not when the customer paid.
**Simple:** A lemonade stand's card sales from Monday land in its bank account later in the week, minus the card company's cut.

### Payout
**Meaning:** The transfer of settled funds to the merchant's bank account, net of fees and reserves. Marketplaces pay out to sellers; platforms to merchants.
**Usage:** "The payout is net of interchange and the rolling reserve."
**Related:** settlement, marketplace, reserve
**Plain:** The money a payment provider sends to a business's bank account from settled payments, after fees and any held-back amounts. Marketplaces send payouts to their sellers; platforms send them to their merchants.
**Simple:** A craft marketplace sends a seller their week's earnings, minus its fee, straight into the seller's bank account.

### Refund
**Meaning:** Returning captured funds to the original payment instrument, creating a negative settlement entry. Refunds to a different card are generally prohibited.
**Usage:** "Refund to the original instrument only, or the scheme fines you."
**Related:** chargeback, reversal, partial refund
**Plain:** A shop sends money from a completed payment back to the same card or account the customer paid with. Sending it to a different card is generally not allowed.
**Simple:** You return shoes you bought with your blue card. The shop puts the money back on that same blue card, not your friend's.

### Partial refund
**Meaning:** Returning part of a captured payment, common for partial returns and adjustments. The remainder stays settled.
**Usage:** "Issue a partial refund for the returned item, keep the shipping charge."
**Related:** refund, capture
**Plain:** A shop gives back only part of a completed payment, such as the price of one returned item. The rest of the payment stays with the shop.
**Simple:** You return one of three shirts. The shop gives back that shirt's price but keeps the rest, including the delivery cost.

### Reversal (authorisation reversal)
**Meaning:** Releasing an uncaptured authorisation hold before settlement. It refunds nothing because nothing settled.
**Usage:** "Void the authorisation with a reversal, capture never happened."
**Related:** authorisation, refund, void
**Plain:** A shop cancels a payment that was only approved and put on hold, before any money actually moved. The held amount is freed, so nothing needs to be refunded.
**Simple:** A hotel holds money on your card at check-in. You cancel before paying, so the hold simply disappears and no money ever left.

### Void
**Meaning:** Cancelling an authorised-but-unsettled transaction, releasing the hold. After capture a void is impossible and a refund is required.
**Usage:** "Void within the hour, after batch cutoff it's a refund."
**Related:** reversal, capture, settlement
**Plain:** A shop cancels an approved payment before the money is collected, which frees the held amount. Once the money has been collected, cancelling is no longer possible and a refund is needed instead.
**Simple:** You order pizza, then cancel straight away. The shop drops the charge. Cancel after they've taken the money, and you wait for a refund.

### Chargeback (dispute)
**Meaning:** The issuer forcibly reversing a settled payment after a cardholder dispute, with fees and evidence deadlines. Chargeback ratio is a monitored merchant-health metric.
**Usage:** "The chargeback arrived with a 7-day evidence deadline, attach the delivery proof."
**Related:** dispute, representment, refund
**Plain:** After a customer complains to their bank, the bank forcibly takes back a completed payment from the shop, adding fees and deadlines for the shop to answer. Card companies track how often this happens to each shop.
**Simple:** You tell your bank a parcel never came. The bank pulls the money back out of the shop's account and charges the shop a fee.

### Dispute (payment dispute)
**Meaning:** The formal cardholder claim process after a chargeback, where merchant evidence may reverse the debit. Reasons map to products not received, fraud, cancelled recurring, and more.
**Usage:** "Contest the dispute with tracking data, the reason code is 'product not received'."
**Related:** chargeback, reason code, evidence
**Plain:** The formal process after a customer challenges a card payment, where the shop can send proof that might win the money back. Each claim names a reason, like an item never arriving or fraud.
**Simple:** A customer says the toy never arrived. The shop shows the delivery photo, and the bank decides whether the shop keeps the money.

### Representment
**Meaning:** The merchant's evidence submission arguing a chargeback should be reversed. Win rates depend on reason code and documentation quality.
**Usage:** "Representment won on the AVS mismatch, the address proof was complete."
**Related:** chargeback, dispute, evidence pack
**Plain:** The shop sends evidence to the bank arguing that money taken back after a customer complaint should be returned to the shop. Success depends on the complaint's reason and how good the proof is.
**Simple:** A buyer claims they never got a lamp. The shop sends the signed delivery slip, hoping the bank gives the money back.

### Reason code (dispute reason)
**Meaning:** The numeric/category label (10.x web, 13.x consumer disputes in Visa's scheme) classifying chargebacks. Monitoring by reason code finds product bugs masquerading as fraud.
**Usage:** "Reason-code 10.4 spikes mean the cancel button lies, fix the flow."
**Related:** chargeback, dispute
**Plain:** A label, often a number, that says why a customer challenged a card payment. Watching which labels appear most can reveal app problems, such as a broken cancel button, that look like fraud.
**Simple:** Many customers complain they couldn't stop a subscription. The shop sees the same complaint label pile up and finds its cancel button is broken.

### 3DS (3-D Secure)
**Meaning:** The issuer-authentication protocol (Visa Secure, Mastercard Identity Check) adding a challenge or frictionless risk check to card payments. It shifts fraud liability when applied.
**Usage:** "3DS frictionless approval still lands most EU traffic, challenges are the exception."
**Related:** SCA, liability shift, challenge
**Plain:** An extra check where the customer's bank confirms the buyer during an online card payment, silently or by asking them to prove who they are. When it passes, responsibility for fraud losses can move from shop to bank.
**Simple:** Buying sneakers online, your banking app pops up asking 'Is this you?' You tap Yes, and the purchase goes through.

### SCA (Strong Customer Authentication)
**Meaning:** The European PSD2 requirement for two-factor authentication on electronic payments, with exemptions and transaction-risk analysis. It is the regulatory driver behind 3DS2 in Europe.
**Usage:** "SCA mandated the 3DS challenge on every EU card payment over threshold."
**Related:** 3DS, PSD2, exemptions
**Plain:** A European rule requiring two separate proofs of identity, such as a phone plus a fingerprint, for electronic payments, with some exceptions for low-risk cases. It is why European card payments often trigger an extra bank check.
**Simple:** Paying for concert tickets in Spain, you enter your card, then also confirm with your fingerprint in your bank's app before it goes through.

### Liability shift
**Meaning:** The rule moving fraud-chargeback liability to the issuer when 3DS authentication was applied and passed. It does not cover non-fraud disputes.
**Usage:** "Liability shift applies, this fraud chargeback comes back to the issuer."
**Related:** 3DS, chargeback, fraud
**Plain:** When the customer's bank ran its extra identity check and it passed, the bank, not the shop, pays for later fraud complaints. Complaints about other problems, like missing items, are not covered.
**Simple:** A stolen card buys a camera, but the bank's 'Is this you?' check had passed. The bank covers the loss instead of the shop.

### Frictionless flow (risk-based exemption)
**Meaning:** 3DS approval without a visible challenge, decided by issuer risk scoring and exemptions like TRA. It is the default good path and improves conversion.
**Usage:** "Frictionless rate is 92%, the challenge flow is the conversion leak."
**Related:** 3DS, SCA, challenge
**Plain:** The customer's bank approves a card payment during its extra identity check without showing the buyer anything, based on its own risk judgment. This is the normal smooth path, and fewer people give up at checkout.
**Simple:** You buy a book online and hit Pay. Your bank quietly decides you look trustworthy, so no extra popup appears.

### Challenge flow (3DS challenge)
**Meaning:** The visible issuer step (app approval, OTP, biometric) inside 3DS when risk demands it. Abandonment concentrates here, so UX and fallback matter.
**Usage:** "Challenge abandonment spiked on OTP delivery delays, add bank-app fallback."
**Related:** 3DS, frictionless flow, abandonment
**Plain:** The visible step in the bank's extra check, where the buyer must approve in their banking app, type a one-time code, or use a fingerprint. Many buyers give up here, so a smooth design and backup options matter.
**Simple:** At checkout a box asks for a code texted to your phone. The text never arrives, so you close the page and buy nothing.

### ECI (Electronic Commerce Indicator)
**Meaning:** The 3DS value (05/06/07 in legacy) telling schemes how authenticated a transaction was, driving liability shift. Modern flows carry it in the cryptogram/EMVCo fields.
**Usage:** "ECI 05 means fully authenticated, the acquirer routes it accordingly."
**Related:** 3DS, liability shift
**Plain:** A value attached to an online card payment saying how thoroughly the customer's bank checked the buyer. It helps decide whether the bank or the shop pays if fraud is later reported.
**Simple:** A parcel carries a sticker saying 'signature checked' or 'not checked.' If something goes wrong later, that sticker decides who pays.

### AVS (Address Verification Service)
**Meaning:** The issuer check comparing the billing address/ postcode against card records, returning match levels. Mismatches feed fraud scoring, not automatic declines.
**Usage:** "AVS partial match plus a velocity hit raised the score past threshold."
**Related:** CVV, fraud screening, issuer
**Plain:** The card's bank compares the billing address or postcode the buyer typed with the address it has on file and reports how well they match. A mismatch raises suspicion but does not automatically block the payment.
**Simple:** You type your card and an old address. The bank notices the postcode doesn't match, so the shop looks at the order more carefully.

### CVV/CVC/CID (Card Verification Value)
**Meaning:** The 3-digit (or 4 on Amex) code printed on the card proving physical possession at entry. It validates the session and is never stored post-authorisation.
**Usage:** "Check the CVC at checkout, then destroy it, storage is banned."
**Related:** sensitive authentication data, AVS
**Plain:** The short three- or four-digit code printed on a card, which suggests the buyer has the card in hand. Shops use it to check the payment, then must never keep it afterward.
**Simple:** Checkout asks for the three digits on the back of your card. You flip it over and type them; the shop forgets them after paying.

### Interchange (interchange fee)
**Meaning:** The fee from acquirer to issuer per transaction, set by card networks and varying by card type, channel, and region. It is the floor of merchant pricing.
**Usage:** "Interchange-plus pricing shows the true cost line by line."
**Related:** acquirer, scheme fee, merchant service charge
**Plain:** A fee paid on each card payment from the shop's bank to the customer's card bank, set by the card networks. It varies by card type, sales channel and region, and is the lowest cost a shop pays.
**Simple:** Every time you tap your card at a café, a small slice of the price travels to your own bank as its cut.

### Scheme fee (network fee)
**Meaning:** The card network's per-transaction assessment on top of interchange. Together they form most of the merchant service charge.
**Usage:** "The scheme fee doubled on cross-border, that's the pricing page surprise."
**Related:** interchange, merchant service charge
**Plain:** A per-payment charge from the card network itself, added on top of the fee that goes to the customer's bank. Together these two fees make up most of what a shop pays to accept cards.
**Simple:** A café pays a small fee to your bank for each card tap, plus another little fee to the card brand whose logo is on it.

### Merchant service charge (MSC)
**Meaning:** The blended or interchange-plus total percentage and fixed fee a merchant pays per transaction. Blended pricing hides card-mix risk from the merchant.
**Usage:** "Blended MSC at 2.9% overcharges us on premium cards, go interchange-plus."
**Related:** interchange, scheme fee, acquirer
**Plain:** The total a shop pays per card payment, usually a percentage plus a fixed amount. With one flat blended rate, the shop can't see that some cards cost more to accept than others.
**Simple:** A bakery pays the same small cut on every card sale, whether customers use cheap basic cards or expensive reward cards.

### Acquirer (merchant acquirer)
**Meaning:** The licensed institution settling card transactions to merchants and bearing scheme membership. Processors may front for acquirers or be the acquirer itself.
**Usage:** "The acquirer underwrites the account and sets the reserve."
**Related:** issuer, processor, settlement
**Plain:** The licensed financial company that collects card payments for a shop and pays the money into its account, as a member of the card networks. A payment company may be one or work on its behalf.
**Simple:** A shop's bank collects all its card sales each day and deposits the total into the shop's account.

### Issuer (card issuer)
**Meaning:** The bank that issued the cardholder's card and approves or declines authorisations. Issuer risk rules drive declines no merchant setting overrides.
**Usage:** "Soft declines are issuer-side, retry logic belongs in the payment intent states."
**Related:** acquirer, authorisation, decline
**Plain:** The bank that gave the customer their card and decides whether to approve or decline each payment. Its own risk rules can decline a purchase, and no shop setting can change that.
**Simple:** You try to buy a guitar online. Your bank, which gave you the card, says no, and the shop can't do anything about it.

### Processor (payment processor)
**Meaning:** The technology company integrating gateways, vaults, fraud tools, and settlement for merchants. Some processors are also acquirers; many are not.
**Usage:** "The processor abstracts three acquirers behind one API."
**Related:** acquirer, gateway, tokenisation
**Plain:** A technology company that connects a shop to everything card payments need: sending payments, storing cards safely, fraud checks, and paying out money. Some also act as the licensed company collecting payments; many don't.
**Simple:** An online shop plugs in one payment service, which handles cards, catches suspicious orders, and sends the money to the shop's bank.

### Gateway (payment gateway)
**Meaning:** The service routing authorisation requests between merchant, processor/acquirer, and issuer. Gateways also host fraud screens and token vaults.
**Usage:** "Route through a second gateway for failover on issuer timeouts."
**Related:** processor, acquirer, authorisation
**Plain:** A service that passes a payment approval request from the shop to the payment companies and the customer's bank, then carries the answer back. It often also screens for fraud and stores cards safely.
**Simple:** You click Pay. A messenger carries your card request to your bank and runs back with 'approved' or 'declined' for the shop.

### Soft decline
**Meaning:** A temporary refusal (insufficient funds, issuer unavailable) where retrying later or with another method often succeeds. Distinguished from hard declines like stolen card.
**Usage:** "Soft decline on first attempt, our retry schedule recovered 30%."
**Related:** decline, retry, issuer
**Plain:** A payment refused for a temporary reason, such as not enough money right now or the bank being unreachable. Trying again later or with another method often works, unlike a permanent refusal such as a stolen card.
**Simple:** Your game subscription fails because your account is nearly empty. After payday, the app tries again and the payment goes through.

### Hard decline
**Meaning:** A permanent refusal (closed account, reported stolen, invalid card) where retrying the same instrument is pointless. The customer must supply a new method.
**Usage:** "Hard decline is terminal, prompt for a different card immediately."
**Related:** soft decline, decline code
**Plain:** A payment refused for a permanent reason, such as a closed account, a card reported stolen, or an invalid card. Retrying the same card won't work, so the customer must use a different payment method.
**Simple:** Your music app says your card was cancelled. Retrying does nothing; you must add a new card to keep listening.

### Decline code
**Meaning:** The issuer/gateway classification of a refusal (51 insufficient funds, 05 do not honour, etc.) guiding retry and UX copy. Mapping them well is where recovery rates are won.
**Usage:** "Map decline codes to specific recovery copy, generic 'failed' converts nobody."
**Related:** soft decline, hard decline, dunning
**Plain:** A short code from the bank or payment service saying why a payment was refused, such as not enough money. Shops use it to decide whether to retry and what message to show the customer.
**Simple:** Instead of just 'Payment failed,' the app says 'Not enough money on this card, try another one,' because it understood why.

### Dunning (dunning management)
**Meaning:** The retry, notification, and recovery programme for failed recurring payments. Smart retries by decline code and card-updater tokens recover much of involuntary churn.
**Usage:** "Dunning with account updater recovered a fifth of failed renewals."
**Related:** decline code, recurring billing, involuntary churn
**Plain:** The process of retrying failed subscription payments, notifying customers, and helping them fix their payment details. Retrying based on why a payment failed, plus automatically updated card details, wins back many customers who never meant to leave.
**Simple:** Your streaming payment fails. The service emails you, tries again a few days later, and reminds you to update your card.

### Involuntary churn
**Meaning:** Subscribers lost to payment failures rather than cancellation intent. It is measured separately because dunning, not product, is the fix.
**Usage:** "Involuntary churn is 40% of our losses, attackers: expired cards."
**Related:** dunning, recurring billing
**Plain:** Subscribers a business loses because their payments failed, not because they chose to cancel. It is counted separately because better payment recovery, not product changes, fixes it.
**Simple:** A fan of a game loses their membership because their card expired, even though they never wanted to quit.

### Account updater (network token updater)
**Meaning:** The card-network service pushing changed PANs (new expiry, reissued card) to merchants/processors so stored credentials keep working. It silently prevents a class of declines.
**Usage:** "Account updater fixed the expiry declines before customers noticed."
**Related:** tokenisation, network token, dunning
**Plain:** A card network service that sends a card's new number or expiry date to shops that stored the old one, so saved cards keep working. It quietly prevents payments failing after a card is replaced.
**Simple:** Your bank mails you a new card. Your music app's monthly charge still works, because it automatically received the new expiry date.

### Stored credential (COF credential)
**Meaning:** A tokenised card-on-file agreement governing recurring and merchant-initiated transactions, with its own mandate and notification rules. Initial and subsequent MITs are distinguished.
**Usage:** "Register the stored credential at first payment so renewals are MITs."
**Related:** MIT, tokenisation, recurring billing
**Plain:** An agreement letting a shop keep a customer's card on file, stored as a stand-in code, for repeat or shop-started charges. It has its own permission and notification rules, and treats the first charge differently from later ones.
**Simple:** You save your card when first buying a meal kit. Next month, the company charges that saved card without you typing it again.

### MIT (Merchant-Initiated Transaction)
**Meaning:** A charge initiated by the merchant under a prior agreement, without the cardholder present. Schemes require the initial customer-initiated transaction reference (MIT exemption) to flow.
**Usage:** "The renewal is an MIT, carry the original transaction reference."
**Related:** stored credential, CIT, exemptions
**Plain:** A charge the shop starts by itself, without the customer present, based on permission the customer gave earlier. The charge must carry a reference to the original payment the customer made.
**Simple:** Your gym charges your saved card each month while you sleep, pointing back to the first payment you made when signing up.

### CIT (Customer-Initiated Transaction)
**Meaning:** A payment the cardholder triggers in the moment, distinct from merchant-initiated renewals. SCA treatment differs between the two.
**Usage:** "First purchase is CIT, renewals follow as MITs under the mandate."
**Related:** MIT, SCA
**Plain:** A payment the customer starts themselves at that moment, unlike later charges the shop starts on its own. The two kinds follow different identity-check rules in Europe.
**Simple:** You tap Buy Now and confirm in your bank app. Later monthly renewals happen without you, but this first one was yours.

### Recurring billing (subscription billing)
**Meaning:** Scheduled charges against a stored credential on a plan cadence, with trial, proration, and dunning attached. It is a lifecycle system, not a cron job.
**Usage:** "Recurring billing owns proration and dunning, the checkout only enrols."
**Related:** subscription, dunning, stored credential
**Plain:** Charging a saved payment method on a regular schedule according to a plan, while also managing free trials, mid-period plan changes, and retries after failures. It is a whole lifecycle, not just a timer that charges cards.
**Simple:** Your video app gives a free week, then charges monthly, adjusts the price when you upgrade, and retries if your card fails.

### Subscription (billing subscription)
**Meaning:** The recurring entitlement with plan, price, status (trialing, active, past_due, cancelled), and renewal anchors. Payment method and subscription are separate objects.
**Usage:** "The subscription is past_due, dunning owns its recovery attempts."
**Related:** recurring billing, proration, entitlement
**Plain:** A record of a customer's ongoing access, with its plan, price, status (such as trial, active, overdue or cancelled) and renewal dates. The payment method is stored separately from the subscription itself.
**Simple:** Your account page shows: Premium plan, active, renews on the 5th. Changing your card doesn't change any of that.

### Proration (prorated billing)
**Meaning:** Charging or crediting the unused slice of a period when a plan changes mid-cycle. Credit balances and invoice items carry the fractions.
**Usage:** "Proration credited the downgrade, the invoice shows both slices."
**Related:** subscription, invoice, plan change
**Plain:** When a customer changes plans partway through a billing period, the business charges or credits only the unused part of that period. The bill shows these partial amounts as separate lines.
**Simple:** Halfway through the month you switch to a cheaper plan. The app credits half the old price and charges half the new one.

### Invoice (payment invoice)
**Meaning:** The billed document for a subscription period or one-off charge, with line items, tax, payments applied, and due state. Invoices and payment intents are related but distinct.
**Usage:** "The invoice is open, the payment intent retries against it."
**Related:** payment intent, subscription, tax
**Plain:** A bill for a subscription period or a single charge, listing items, tax, payments already applied, and whether it is still due. It is linked to, but separate from, the actual attempt to take payment.
**Simple:** Your monthly bill lists your plan, tax, and total, marked 'unpaid' until your card charge goes through.

### Checkout session
**Meaning:** A hosted or embedded checkout object bundling line items, success/cancel URLs, and payment-method options into one redirect or widget. It defers amount integrity to the server.
**Usage:** "Create the checkout session server-side, prices never come from the client."
**Related:** hosted payment page, payment intent, line items
**Plain:** A ready-made checkout page or widget that bundles the items, where to send the buyer after paying or cancelling, and payment choices. The server, not the buyer's browser, must decide the prices.
**Simple:** You click Buy on a T-shirt shop and land on a payment page already showing your items, with the shop's own prices filled in.

### Line items
**Meaning:** The priced components of a checkout or invoice: description, quantity, unit amount, tax treatment. Server-defined line items are the anti-tampering boundary.
**Usage:** "Compute line items on the server, the client only names products."
**Related:** checkout session, invoice, amount integrity
**Plain:** The individual priced entries in a checkout or bill: what it is, how many, the price per unit, and how tax applies. Setting these on the server stops buyers from changing prices.
**Simple:** Your receipt lists two mugs at 8 each and one poster at 12, plus tax, so you see each part of the total.

### Amount integrity (server-side pricing)
**Meaning:** The rule that amounts, discounts, and tax are computed server-side from trusted data. Client-supplied totals are display hints at best.
**Usage:** "The client total was a suggestion, server line items charged €19."
**Related:** line items, checkout session, tampering
**Plain:** The rule that prices, discounts and tax are worked out on the shop's own server from trusted data. Any total sent from the buyer's browser is only for display, never what gets charged.
**Simple:** A buyer edits the page so the total shows 1 coin. The shop ignores it and charges the real price from its own list.

### Webhooks for payments (payment webhooks)
**Meaning:** Signed provider events (succeeded, failed, dispute opened) delivered asynchronously to fulfil orders. Checkout redirects are hints; webhooks are the truth.
**Usage:** "Fulfil on the payment webhook, the redirect return lies during outages."
**Related:** webhook, webhook signature, idempotency
**Plain:** Signed messages the payment provider sends to the shop's server when something happens, such as a payment succeeding, failing, or being disputed. The shop should fulfil orders based on these, not on the buyer returning to the site.
**Simple:** You pay, then your browser crashes. The shop still ships your order, because the payment company separately told it 'paid.'

### Event id (payment event deduplication)
**Meaning:** The provider's stable event identifier used to deduplicate webhook deliveries, since retries repeat the same event. Processing must be idempotent per event id.
**Usage:** "Deduplicate on the provider event id, refunds delivered twice."
**Related:** webhooks for payments, idempotency key
**Plain:** A fixed label the payment provider gives each event, so the shop can spot repeat deliveries of the same message. The shop must act only once per label, even if the message arrives several times.
**Simple:** The payment company sends the 'refund done' message twice. The shop sees the same tag both times and gives the money back only once.

### Fraud screening (fraud checks)
**Meaning:** Pre/post-authorisation risk scoring from device, velocity, AVS/CVV, BIN, and behavioural signals, with allow/review/decline outcomes. Screening thresholds trade conversion against loss.
**Usage:** "Fraud screening put the order in manual review, velocity tripped it."
**Related:** velocity check, risk score, chargeback
**Plain:** Checking a payment's risk before or after approval, using signals like the device, recent attempt counts, and address or card-code matches, then allowing, reviewing, or declining it. Stricter checks stop more fraud but block more genuine buyers.
**Simple:** A shop sees ten orders from one phone in a minute and holds the newest one for a person to check before shipping.

### Risk score
**Meaning:** The numeric probability a transaction is fraudulent, produced by rules or models, mapped to actions. Scores need calibration monitoring, not just thresholds.
**Usage:** "The risk score drifted after the attacker tools updated, recalibrate weekly."
**Related:** fraud screening, velocity check
**Plain:** A number estimating how likely a payment is to be fraud, produced by rules or a trained model and linked to actions. Scores must be checked over time to stay accurate, not just compared against a cutoff.
**Simple:** Every order gets a number from 1 to 100. Orders above 80 are paused, so staff look at them before sending anything.

### Velocity check (velocity limits)
**Meaning:** Counting attempts per card, IP, device, or account in a window to catch testing and bursts. Card-testing attacks are visible first in velocity.
**Usage:** "Velocity limits stopped the card-testing run within minutes."
**Related:** fraud screening, card testing
**Plain:** Counting how many payment attempts come from one card, network address, device, or account within a time window to catch sudden bursts. Criminals testing stolen cards usually show up here first.
**Simple:** A shop notices one laptop tried fifty different cards in five minutes and stops it from trying more.

### Card testing (carding)
**Meaning:** Small authorisation attempts cycling stolen card numbers to find live ones, often via donations or $0.50 charges. Rate limits and CAPTCHA-free friction are the answers.
**Usage:** "Card testing burned 4,000 micro-charges, the velocity rule killed it."
**Related:** velocity check, fraud screening
**Plain:** Criminals try many stolen card numbers with tiny payments, often fake donations, to find which still work. Limiting attempts and adding obstacles that slow automated tries are the main defences.
**Simple:** A charity site suddenly gets hundreds of tiny donations from different cards. Someone is checking which stolen cards still work.

### Friendly fraud
**Meaning:** A legitimate cardholder disputing a real purchase (forgot, buyer's remorse, family member used card). Evidence and clear descriptors, not fraud tools, win these.
**Usage:** "Friendly fraud is half our chargebacks, the descriptor fix cut them."
**Related:** chargeback, dispute, descriptor
**Plain:** A real cardholder challenges a genuine purchase, perhaps because they forgot it, regretted it, or a family member used the card. Clear evidence and recognisable statement names, not fraud tools, help shops win these.
**Simple:** A parent sees a strange game charge and complains to the bank, not knowing their kid bought extra coins in the game.

### Descriptor (statement descriptor)
**Meaning:** The text on the cardholder statement identifying merchant and transaction. Clear descriptors measurably reduce friendly-fraud disputes.
**Usage:** "The descriptor said the parent company name, disputes spiked."
**Related:** friendly fraud, chargeback
**Plain:** The text on a customer's bank statement that names the shop and the purchase. Clear, recognisable text noticeably reduces complaints from customers who don't remember buying something.
**Simple:** Your statement says 'SunnyBooks Store' instead of a strange company name, so you remember the book and don't complain.

### Rolling reserve
**Meaning:** A percentage of settlements withheld by the acquirer against future chargebacks, released after a delay. High-risk categories carry reserves.
**Usage:** "The rolling reserve is 10% for 180 days, price it into margin."
**Related:** payout, acquirer, chargeback
**Plain:** The company that collects a shop's card payments holds back a percentage of its takings to cover future customer complaints, releasing each amount after a set delay. Higher-risk businesses often face this.
**Simple:** Each week a travel shop receives most of its sales money, but a slice stays locked away for months in case customers demand money back.

### Reserve (processor reserve)
**Meaning:** Funds held back from payout as collateral against disputes and refunds. Reserves appear in marketplace and high-risk onboarding.
**Usage:** "A reserve appeared after the dispute spike, cash flow tightens."
**Related:** rolling reserve, payout
**Plain:** Money a payment provider holds back from a shop's payouts as security in case of refunds or customer complaints. It is common for marketplaces and higher-risk businesses when they sign up.
**Simple:** After many customer complaints, the payment company keeps some of a shop's earnings locked up instead of sending everything.

### Marketplace / platform payments (split payments)
**Meaning:** Collecting one buyer payment and splitting it between platform commission and seller payout, with KYC'd connected accounts. Funds-flow regulation decides who may hold money.
**Usage:** "Marketplace payouts need destination charges so sellers are merchants of record."
**Related:** payout, connected account, commission
**Plain:** A platform collects one payment from a buyer, then splits it between its own fee and the seller's share, with each seller's identity verified. Financial regulations decide who is allowed to hold the money in between.
**Simple:** You buy a handmade mug on a craft site. Most of your payment goes to the potter, and the site keeps a small fee.

### Connected account (platform account)
**Meaning:** A seller/provider account under a platform's payments umbrella, receiving its split of transactions. Onboarding, tax forms, and payout schedules attach here.
**Usage:** "Onboard each seller as a connected account before their first payout."
**Related:** marketplace, payout, KYC
**Plain:** A seller's account placed under a platform's payment setup, which receives that seller's share of each sale. The seller's sign-up checks, tax forms, and payout schedule belong to this account.
**Simple:** A ride app gives each driver their own earnings account, where their share of every trip lands before the weekly payout.

### KYC (Know Your Customer)
**Meaning:** Identity verification legally required before a merchant or seller can transact or receive payouts. Failed KYC blocks payout, not checkout.
**Usage:** "Payouts held until KYC completes, the seller dashboard shows what's missing."
**Related:** connected account, compliance, KYB
**Plain:** Legally required identity checks on a person before they can sell or receive payouts. If the check fails, the seller cannot be paid, but buyers can still pay at checkout.
**Simple:** A new seller uploads a photo of their passport. Until it's approved, their sales money waits and can't be paid out.

### KYB (Know Your Business)
**Meaning:** Business-entity verification for merchants and sellers: registration, owners, sanctions screening. It parallels KYC at company level.
**Usage:** "KYB checks the company registry and beneficial owners before activation."
**Related:** KYC, compliance
**Plain:** Verifying a business before it can sell or receive payments: checking its official registration, who owns it, and whether it appears on government lists of banned parties. It is the company-level version of checking a person's identity.
**Simple:** Before a bakery can take online orders, the payment company looks up its official registration and confirms who owns it.

### PSD2 (Payment Services Directive 2)
**Meaning:** The EU directive behind strong customer authentication, open banking access and the licensing of payment services. Its successors, PSD3 and the directly applicable Payment Services Regulation, were adopted in December 2026 and are expected to apply from about late 2028.
**Usage:** "PSD2 still applies today, but plan the payee name check for the new regulation."
**Related:** SCA, 3DS, open banking, PSD3 and PSR
**Plain:** A European Union law that requires stronger identity checks for payments and lets licensed apps access bank accounts with permission. New rules that will replace it have been adopted, but don't apply yet.
**Simple:** Because of a European law, your bank asks you to confirm in its app before an online shop can take your money.

### Open banking (payment initiation)
**Meaning:** Bank-account payments initiated through regulated APIs with the account holder's consent, an alternative rail to cards. It trades card protections for lower cost.
**Usage:** "Open banking payouts skip card fees but lose chargeback cover."
**Related:** PSD2, bank transfer, SEPA
**Plain:** Payments made straight from a bank account through official bank connections, with the account holder's permission, instead of a card. It usually costs less but gives up card protections, such as forcing money back through the bank.
**Simple:** At checkout you pick your bank, approve in its app, and money moves directly from your account, with no card involved.

### SEPA (Single Euro Payments Area)
**Meaning:** The European credit-transfer and direct-debit schemes, including instant SEPA credit transfers. Direct debit mandates mirror card-on-file stored credentials.
**Usage:** "SEPA direct debit powers the subscriptions in the eurozone."
**Related:** open banking, direct debit mandate
**Plain:** European systems for euro bank transfers and automatic bank withdrawals, including instant transfers. Permission for automatic withdrawals works much like saving a card for repeat charges.
**Simple:** You pay rent to a landlord in another euro country as easily as paying someone in your own town.

### Direct debit mandate
**Meaning:** The standing authorisation for SEPA (or ACH) debits against a bank account, signed once and charged repeatedly. Revocation and notification rules are scheme-defined.
**Usage:** "The SEPA mandate reference rides every debit file."
**Related:** SEPA, recurring billing, stored credential
**Plain:** A lasting permission a customer signs once, allowing a business to take money from their bank account repeatedly. Rules for cancelling it and notifying the customer come from the payment network.
**Simple:** You sign one form at the gym. From then on, the membership fee leaves your bank account each month without you doing anything.

### ACH (Automated Clearing House)
**Meaning:** The US batch bank-transfer network for debits and credits, underlying many US recurring payments. Settlement is slower and returns differ from cards.
**Usage:** "ACH debits settle in days, dunning differs from card retries."
**Related:** direct debit mandate, recurring billing
**Plain:** The United States network that moves bank transfers in batches, behind many repeat payments such as bills. Money takes longer to arrive than with cards, and returned payments are handled differently.
**Simple:** Your US electricity bill is pulled from your bank account. The payment completes days later, not instantly like a card tap.

### Test mode / test cards
**Meaning:** Sandbox environments and published test PANs (4242..., forcing declines with specific numbers) for exercising flows without real money. Live-mode misuse is a classic incident.
**Usage:** "Test mode cards simulate 3DS failure and declines per number."
**Related:** sandbox, decline code, staging
**Plain:** A practice setup with published fake card numbers that let developers try payment flows without real money; certain numbers deliberately cause failures. Accidentally mixing practice and real settings is a well-known mistake.
**Simple:** Building a shop, you type a fake card number like 4242 4242. The order 'succeeds' but no real money moves.

### Live mode / production keys
**Meaning:** Real-money credentials, separated from test keys by environment and scope, never committed or logged. Key rotation and restricted keys limit blast radius.
**Usage:** "Prod keys live only in the server env, restricted to charges only."
**Related:** API key, secrets management, test mode
**Plain:** Secret keys that move real money, kept separate from practice keys and never saved into code or logs. Replacing them regularly and limiting what each can do reduces damage if one leaks.
**Simple:** A shop keeps its real payment password locked in one safe place, never written in notes, and changes it now and then.

### Restricted key (scoped API key)
**Meaning:** A processor key limited to specific resources (read-only events, charges-only) for embeds and jobs. Least privilege applied to payment credentials.
**Usage:** "The worker gets a restricted key that can create intents, nothing else."
**Related:** live mode, API key, least privilege
**Plain:** A payment service key that can only do certain things, such as read events or create charges, given to parts of an app that need just that. It gives each part only the minimum access it needs.
**Simple:** A hotel gives the cleaner a key that opens guest rooms but not the safe. If it's lost, the cash stays protected.

### Reconciliation (payment reconciliation)
**Meaning:** Matching internal orders to processor settlements, payouts, fees, and refunds daily. Unreconciled breaks are where revenue leaks hide.
**Usage:** "Daily reconciliation found €40k of uncaptured authorisations."
**Related:** settlement, payout, accounting
**Plain:** Matching the shop's own order records daily against what the payment provider says was collected, paid out, charged in fees, and refunded. Mismatches are where lost money often hides.
**Simple:** At closing, a café compares the cash drawer to the receipts and spots three sales that were never actually paid.

### Refund lag / refund timing
**Meaning:** The days between refund issuance and cardholder-visible credit, set by issuer/scheme timelines. Support copy must quote the scheme window, not hope.
**Usage:** "Quote 5-10 business days for refunds, the issuer controls the rest."
**Related:** refund, issuer
**Plain:** The days between a shop issuing a refund and the customer seeing the money back on their card, set by the card's bank and network. Support messages should state that official window instead of guessing.
**Simple:** The shop refunds your jacket today, but your bank app shows the money only several days later.

### Currency / minor units (amount in cents)
**Meaning:** Payment amounts are integers in the currency's minor unit (cents, pence; zero-decimal currencies like JPY take whole units). Floats for money are bugs in waiting.
**Usage:** "Send 1999 for €19.99, floats rounded a cent away in testing."
**Related:** amount integrity, decimal arithmetic
**Plain:** Payment amounts are sent as whole numbers in the currency's smallest unit, so 19.99 euros becomes 1999 cents. Currencies with no smaller unit, like the yen, use the whole amount.
**Simple:** To charge 19.99 euros, the shop sends the number 1999, counting cents, so no cent gets lost by rounding.

### Zero-decimal currency
**Meaning:** Currencies (JPY, KRW, HUF and others) with no minor unit, where the amount is the whole number. Assuming ×100 undercharges by 100×.
**Usage:** "JPY is zero-decimal, our ×100 handler charged a hundredth."
**Related:** currency, minor units
**Plain:** Currencies, like the Japanese yen, that have no smaller unit, so the amount sent is simply the whole number. Wrongly treating them as having cents makes the charged amount off by a factor of 100.
**Simple:** A shop sells a 1,000 yen toy but wrongly treats yen like cents, so the customer is charged only 10 yen.

### FX / currency conversion (payments)
**Meaning:** Converting charge or payout currency, with the provider's rate, markup, and DCC rules (dynamic currency conversion offered at checkout). Quotes expire quickly.
**Usage:** "DCC markup was 7%, finance disabled it for conversion loss."
**Related:** currency, settlement, payout
**Plain:** Changing the currency of a charge or payout, using the provider's exchange rate plus a markup, and rules for letting shoppers pay in their home currency at checkout. Quoted rates expire quickly.
**Simple:** You buy a jacket from a US shop with euros. The payment company swaps the money, keeping a small extra cut.

### DCC (Dynamic Currency Conversion)
**Meaning:** Offering cardholders payment in their home currency at the point of sale, at a marked-up rate. It converts at checkout; the merchant still settles base.
**Usage:** "DCC converted tourists at +6%, opt-out UX hid it until complaints."
**Related:** FX, currency conversion
**Plain:** At checkout, a traveller is offered the chance to pay in their home currency at a marked-up exchange rate. The conversion happens right there, but the shop still receives its own local currency.
**Simple:** In Tokyo, the card machine asks 'Pay in euros?' Tapping yes shows a familiar price, but at a worse exchange rate.

### Tax on payments (VAT/GST handling)
**Meaning:** Computing indirect tax per jurisdiction on line items before capture, with marketplace facilitator rules shifting liability. Tax is part of the charged amount in most APIs.
**Usage:** "Tax lines ride the invoice, marketplace rules make us liable in some states."
**Related:** invoice, line items, marketplace facilitator
**Plain:** Working out sales taxes like VAT for each region on each item before the money is collected; platform rules can make a marketplace responsible for that tax. In most payment services, tax is part of the charged amount.
**Simple:** Your cart shows the headphones' price plus tax based on where you live, and both are charged together.

### Marketplace facilitator (deemed supplier)
**Meaning:** The platform legally responsible for collecting and remitting VAT/GST on third-party sales in many jurisdictions. It decides who files what where.
**Usage:** "As marketplace facilitator we remit VAT on seller sales in the EU."
**Related:** marketplace, tax on payments
**Plain:** A platform that, in many countries, is legally responsible for collecting and paying sales tax on goods other sellers sell through it. This decides who must report and pay which tax, and where.
**Simple:** You buy a phone case from a small seller on a big shopping site. The site, not the seller, collects the tax and pays the government.

### Chargeback guarantee / payment guarantee
**Meaning:** A provider absorbing eligible fraud chargebacks for covered transactions: for a fee and under rules. It transfers risk, not the need for controls.
**Usage:** "The chargeback guarantee covers fraud reason codes only, product disputes stay ours."
**Related:** chargeback, liability shift
**Plain:** A provider pays for eligible fraud complaints on covered payments, in return for a fee and under set rules. It moves the risk to the provider but doesn't remove the need for the shop's own fraud checks.
**Simple:** A shop pays a fee. When a stolen card buys a TV, the provider covers the loss, but not complaints about broken items.

### Radar / fraud rules engine (processor tools)
**Meaning:** The processor's configurable rule/model layer scoring transactions (velocity, blocklists, risk bands) feeding allow/review/block actions. Rules need the same changelog discipline as code.
**Usage:** "Tune the radar rule, the new BIN range is testing us."
**Related:** fraud screening, risk score
**Plain:** A settings layer inside a payment provider where shops use rules or models to score payments, with signals like attempt counts and blocked lists, then allow, review, or block them. Rule changes need careful records, like code.
**Simple:** A shop adds a rule: block orders when one card fails five times in an hour. The next burst of failures gets stopped automatically.

### Blocklist (deny list)
**Meaning:** Explicitly refused cards, emails, IPs, or devices for fraud/carding patterns. Blocklists need expiry and review or they fossilise into false positives.
**Usage:** "The blocklist caught the card-testing ring, review it monthly."
**Related:** velocity check, fraud screening
**Plain:** A list of cards, emails, network addresses, or devices refused because of past fraud. Entries need expiry dates and regular review, or they end up wrongly blocking genuine customers.
**Simple:** A shop bans a phone after scam orders. Months later, that resold phone belongs to an honest buyer who keeps getting refused.

### Manual review (payment review queue)
**Meaning:** Human inspection of flagged transactions before capture, with service-level deadlines before holds expire. Review queues are a fraud-cost centre that must be sized.
**Usage:** "Manual review clears in 4 hours, inside the authorisation window."
**Related:** authorisation, hold expiry, fraud screening
**Plain:** Staff inspect flagged payments before the money is collected, with deadlines so they finish before the approval hold runs out. Review teams cost money, so they must be sized to the workload.
**Simple:** An expensive order looks odd, so it waits in a line. A staff member checks and approves it before the card hold runs out.

### Hold expiry (authorisation window)
**Meaning:** The scheme deadline (commonly 7 days, longer for some MCCs) to capture after authorisation before the hold lapses. Expiry forces re-authorisation.
**Usage:** "Hold expiry hit at day 7, the shipment delay cost a re-auth."
**Related:** authorisation, capture
**Plain:** The deadline, commonly seven days and sometimes longer, for collecting money after a payment was approved. If it passes, the hold disappears and the payment must be approved again.
**Simple:** A shop approves your card when you order, but shipping takes too long. The hold vanishes, and they must ask your bank again.

### Delayed capture (manual capture)
**Meaning:** Authorising now and capturing later, for preorders, hotels, and fulfilment-later flows. It needs explicit void/expiry handling.
**Usage:** "Delayed capture at shipment, authorise at order for the travel stock."
**Related:** capture, authorisation, hold expiry
**Plain:** A shop gets a payment approved now but collects the money later, such as at shipping or hotel checkout. It must handle cancelling the hold or the hold running out.
**Simple:** A hotel checks your card when you book, but only takes the money when you check out.

### digital wallet (Apple Pay, Google Pay)
**Meaning:** A payment method where a card stored on a phone or browser is replaced by a device-specific token and payments are confirmed with biometrics or a device PIN. Merchants receive the token and a cryptogram instead of the real card number.
**Usage:** "Offer Apple Pay and Google Pay at checkout, it cuts mobile drop-off."
**Related:** tokenization, payment gateway, checkout, 3-D Secure
**Plain:** A way to pay with your phone or browser, which keeps your card safely stored and confirms payment with your fingerprint, face or code.
**Simple:** Like tapping your phone at the till instead of handing over your bank card.

### shopping cart (basket)
**Meaning:** The e-commerce feature that holds products a customer intends to buy, with quantities and prices, until checkout. It may live in a session, cookie, local storage or server database and must be revalidated at checkout.
**Usage:** "Persist the shopping cart server-side so it survives switching devices."
**Related:** checkout, session, payment gateway
**Plain:** The online equivalent of a shopping trolley: a list of things you plan to buy that you can change before paying.
**Simple:** Exactly like a supermarket trolley you fill up and wheel to the till.

### authorization hold (pre-authorization, auth hold)
**Meaning:** A temporary reservation of funds on a customer's card after an authorization succeeds, before the merchant captures the payment. Holds expire after a network-defined period and are used by hotels, car rentals and stores that charge only when goods ship.
**Usage:** "Place an authorization hold at checkout and capture only when the order ships."
**Related:** Capture (settlement capture), Payment intent, Issuer (card issuer), Settlement
**Plain:** An authorization hold is when a shop reserves money on your card without actually taking it yet. The money is set aside until the shop finalizes or releases it.
**Simple:** A hotel blocking a deposit on your card at check-in, then charging only what you actually spent when you leave.

### billing cycle (billing period)
**Meaning:** The recurring interval, such as monthly or yearly, at the end of which a subscription is charged and an invoice is generated. Its anchor date determines renewals, proration and when usage counters reset.
**Usage:** "Align the upgrade to the next billing cycle so we don't have to prorate."
**Related:** Recurring billing (subscription billing), Proration (prorated billing), Invoice (payment invoice)
**Plain:** A billing cycle is the regular period, like a month, after which a service charges you again.
**Simple:** Your phone plan charging you on the 5th of every month, no matter which day you signed up for extras.

### BNPL (Buy Now, Pay Later)
**Meaning:** A checkout payment method where a provider pays the merchant upfront and the customer repays in installments, often interest-free. The merchant pays a fee and the provider takes the credit and fraud risk.
**Usage:** "Offering BNPL at checkout lifted average order value on the higher-priced items."
**Related:** Payment method, Checkout session, PSP (Payment Service Provider)
**Plain:** BNPL, short for Buy Now, Pay Later, lets you get something today and pay for it in a few smaller parts over the next weeks.
**Simple:** Buying a 200-euro jacket and paying 50 euros now and 50 every two weeks after.

### card network (card scheme)
**Meaning:** The organization, such as Visa or Mastercard, that operates the rails and rules connecting card issuers and acquirers. It routes authorizations, clears and settles transactions, and sets interchange fees and dispute rules.
**Usage:** "The decline came back from the card network, not our processor."
**Related:** Issuer (card issuer), Acquirer (merchant acquirer), Settlement, Chargeback (dispute)
**Plain:** A card network is the company behind the logo on your card, like Visa or Mastercard. It connects your bank and the shop's bank so card payments go through.
**Simple:** A postal system between banks: it carries the payment request from the shop's bank to yours and brings the answer back.

### card-not-present transaction (CNP)
**Meaning:** A card payment where the card isn't physically shown to the merchant, such as online, in-app or phone orders. CNP payments carry higher fraud risk and liability, so they rely on checks like CVV, 3-D Secure and fraud screening.
**Usage:** "Most of our chargebacks are CNP fraud, so turn on 3DS for risky orders."
**Related:** 3DS (3-D Secure), Fraud screening (fraud checks), Chargeback (dispute), POS (point of sale)
**Plain:** A card-not-present payment is when you pay with your card without handing it over, like shopping online. These are easier for fraudsters, so extra checks are common.
**Simple:** Reading your card number to a pizza shop over the phone instead of tapping it at the counter.

### cart abandonment (checkout abandonment)
**Meaning:** When shoppers add items to a cart or start checkout but leave without buying. The abandonment rate is a key e-commerce metric, reduced through shorter checkout, more payment methods and reminder emails.
**Usage:** "Cart abandonment spikes at the shipping step, so show delivery costs earlier."
**Related:** Checkout session, conversion rate, A/B test
**Plain:** Cart abandonment is when online shoppers put things in their basket but leave the site without paying.
**Simple:** Filling a shopping trolley in a supermarket, seeing the long queue, and walking out leaving it in the aisle.

### coupon (discount code, promo code)
**Meaning:** A code or rule that reduces the price of an order or subscription, as a fixed amount or percentage, often with limits on duration, products or redemptions. Billing systems apply it before tax and record it on the invoice.
**Usage:** "The coupon applies only to the first three billing cycles, then full price kicks in."
**Related:** Pricing plan, Invoice (payment invoice), Checkout session
**Plain:** A coupon is a code you enter when paying to get money off, like 10 percent off your first order.
**Simple:** Typing SPRING10 at checkout and watching the total drop by ten percent.

### free trial (trial period)
**Meaning:** A period during which a customer can use a paid product without being charged, after which a subscription converts to paid or expires. Trials may require a payment method upfront and are tracked by trial-to-paid conversion.
**Usage:** "Send the reminder three days before the free trial converts so we avoid surprise chargebacks."
**Related:** Subscription (billing subscription), billing cycle, Recurring billing (subscription billing)
**Plain:** A free trial lets you use a paid service for free for a limited time, after which you start paying or lose access.
**Simple:** A gym letting you train free for two weeks before your monthly membership starts.

### fulfillment (order fulfillment)
**Meaning:** The process of getting a sold order to the customer: picking, packing, shipping and tracking for physical goods, or provisioning access for digital ones. It is triggered after payment and feeds order status and returns.
**Usage:** "Kick off fulfillment only after the payment is captured, not on authorization."
**Related:** order management system, inventory management, Capture (settlement capture)
**Plain:** Fulfillment is everything that happens after you buy something online to get it to you: packing, shipping and tracking.
**Simple:** The warehouse worker grabbing your shoes off the shelf, boxing them and handing them to the courier.

### inventory management (stock management)
**Meaning:** Tracking stock levels per product and location, reserving units for open orders and adjusting counts for sales, returns and restocks. It prevents overselling, often with reservations that expire if checkout isn't completed.
**Usage:** "Reserve the stock when checkout starts and release it after 15 minutes, otherwise we oversell."
**Related:** SKU (Stock Keeping Unit), order management system, fulfillment
**Plain:** Inventory management is keeping count of how many of each item a shop has, so it doesn't sell things it doesn't actually have.
**Simple:** Tickets for a concert: once a seat is held in someone's basket, no one else can grab it until it's released.

### merchant of record (MoR)
**Meaning:** The legal entity that sells to the end customer and is responsible for collecting payment, charging and remitting sales tax or VAT, handling refunds and chargebacks. Using a third-party MoR offloads global tax compliance from the product company.
**Usage:** "Going through a merchant of record means we don't have to register for VAT in every country."
**Related:** Tax on payments (VAT/GST handling), PSP (Payment Service Provider), Chargeback (dispute), Refund
**Plain:** The merchant of record is the company officially selling you something. It's responsible for the payment, the taxes and any refunds, even if someone else made the product.
**Simple:** A bookshop selling a publisher's novel: you pay the shop, and the shop handles receipts, tax and returns.

### order management system (OMS)
**Meaning:** The system that tracks orders through their lifecycle, from placement and payment to fulfillment, cancellation and returns. It coordinates inventory, payments and shipping, often across several sales channels.
**Usage:** "The OMS marks the order shipped once the carrier label is created."
**Related:** fulfillment, inventory management, Payment intent
**Plain:** An order management system keeps track of every order a business receives, from the moment you buy to when it arrives or gets returned.
**Simple:** The ticket rail in a restaurant kitchen showing each order, which ones are cooking and which have gone out.

### POS (point of sale)
**Meaning:** The place and system where an in-person sale is completed, including the terminal, software and card reader. Modern POS systems take card-present payments, print receipts and sync sales with inventory.
**Usage:** "The POS syncs stock with the web shop, so the last unit can't sell twice."
**Related:** card-not-present transaction, inventory management, Acquirer (merchant acquirer)
**Plain:** A POS, or point of sale, is the till and card reader where you pay in a physical shop, along with the software behind it.
**Simple:** The checkout counter at a café: the screen, the card machine and the receipt printer together.

### pricing plan (pricing tier, plan)
**Meaning:** A named package of features, limits and price, such as Free, Pro or Enterprise, that customers subscribe to. Plans drive feature entitlements, billing amounts and upgrade or downgrade logic.
**Usage:** "Gate SSO behind the Enterprise pricing plan and show an upgrade prompt on Pro."
**Related:** Subscription (billing subscription), feature entitlements, Proration (prorated billing), usage-based billing
**Plain:** A pricing plan is one of the packages a service offers, each with its own price and features, like basic, standard and premium.
**Simple:** Streaming service levels: basic with ads, standard in HD, premium with 4K and more screens.

### product catalog
**Meaning:** The structured collection of products a business sells, with variants, attributes, prices, images and availability. Storefronts, search, feeds and billing all read from it, so it is usually the source of truth for SKUs and prices.
**Usage:** "Add the new sizes as variants in the product catalog, not as separate products."
**Related:** SKU (Stock Keeping Unit), inventory management, pricing plan
**Plain:** A product catalog is the organized list of everything a shop sells, with details like sizes, colors, prices and photos.
**Simple:** A furniture store's printed catalog listing each sofa, its fabric options, dimensions and price.

### PSP (payment service provider)
**Meaning:** A company that lets merchants accept many payment methods through one integration, handling processing, acquiring connections, fraud tools and payouts. Examples include Stripe and Adyen.
**Usage:** "We'd need a second PSP for local payment methods in that market."
**Related:** payment gateway, Acquirer (merchant acquirer), payment orchestration, merchant of record
**Plain:** A payment service provider is a company that handles taking payments for online shops, like cards and wallets, so each shop doesn't have to connect to banks itself.
**Simple:** A ticket agent that sells seats for many theaters: the theaters plug in once and the agent handles the payments.

### SKU (Stock Keeping Unit)
**Meaning:** A unique code a seller assigns to each distinct sellable item, usually one per variant such as size and color. SKUs key inventory, pricing, orders and reporting, unlike barcodes, which are shared across sellers.
**Usage:** "Each color and size combo gets its own SKU so stock counts stay accurate."
**Related:** product catalog, inventory management, order management system
**Plain:** A SKU, or Stock Keeping Unit, is a shop's own code for each exact product it sells, like a red T-shirt in size medium.
**Simple:** A label reading TSHIRT-RED-M on a shelf, so staff know exactly which shirt is running out.

### usage-based billing (metered billing, pay-as-you-go)
**Meaning:** Charging customers based on measured consumption, such as API calls, active seats or gigabytes stored, over a billing period. Usage events are metered, aggregated and rated against prices, often alongside a base fee.
**Usage:** "Usage-based billing means we have to make metering idempotent or customers get double-charged."
**Related:** Recurring billing (subscription billing), billing cycle, idempotency, pricing plan
**Plain:** Usage-based billing means you pay for how much you actually use, not a fixed price.
**Simple:** An electricity bill: the meter counts what you used this month, and you pay for exactly that.

### credit note (credit memo)
**Meaning:** An accounting document issued against an existing invoice to reduce the amount owed, for refunds, discounts or billing errors. Invoices are not edited after issue, so credit notes keep the record auditable.
**Usage:** "Don't edit the finalized invoice, issue a credit note for the overcharge."
**Related:** Invoice (payment invoice), Refund, Partial refund
**Plain:** A credit note is an official document saying a business owes you back some money from a bill it already sent, for example after a return.
**Simple:** A shop slip saying 'you're owed 20 euros from receipt 1234' instead of rewriting the old receipt.

### IBAN (International Bank Account Number)
**Meaning:** A standardized account identifier of up to 34 characters containing a country code, check digits and the domestic bank and account number. It is required for SEPA transfers and its check digits catch most typing errors.
**Usage:** "Validate the IBAN check digits client-side before we create the SEPA mandate."
**Related:** SEPA (Single Euro Payments Area), Open banking (payment initiation), checksum
**Plain:** An IBAN, or International Bank Account Number, is a standard bank account number that works across countries, starting with a country code.
**Simple:** A full postal address with country and postcode, so a parcel from abroad reaches exactly the right door.

### instant payments (real-time payments, RTP)
**Meaning:** Account-to-account bank transfers that clear and settle within seconds, around the clock, through schemes such as SEPA Instant, FedNow, UPI or Pix. Funds are final immediately, which helps payouts but makes fraud recovery harder.
**Usage:** "Pay out sellers via instant payments so they get the money before the weekend."
**Related:** SEPA (Single Euro Payments Area), Open banking (payment initiation), Settlement, ACH (Automated Clearing House)
**Plain:** Instant payments are bank transfers that arrive within seconds, any time of day, instead of taking a day or more.
**Simple:** Sending a friend money for lunch and seeing it in their account before the bill arrives.

### MCC (Merchant Category Code)
**Meaning:** A four-digit code assigned to a merchant that classifies its type of business, such as 5812 for restaurants. Card networks and issuers use it for interchange fees, rewards, risk rules and spending restrictions.
**Usage:** "Our MCC got classified as digital goods, which is why some corporate cards decline."
**Related:** card network, Issuer (card issuer), Acquirer (merchant acquirer)
**Plain:** An MCC, or Merchant Category Code, is a number that labels what kind of business a shop is, like restaurant or petrol station.
**Simple:** Your bank app sorting a payment under 'Groceries' because the store's code says supermarket.

### network tokenization (network tokens)
**Meaning:** Replacing a card's primary account number with a token issued by the card network that is bound to one merchant or device. Network tokens update automatically when cards are reissued and improve approval rates and security.
**Usage:** "Switching stored cards to network tokens cut our expired-card declines."
**Related:** PAN (Primary Account Number), Tokenization (data tokenization, vaulting), Account updater (network token updater), card network
**Plain:** Network tokenization swaps your real card number for a stand-in number that only works for one shop. If your card is replaced, the stand-in keeps working.
**Simple:** A hotel key card that only opens your room and gets reprogrammed automatically, instead of handing out the master key.

### payment link
**Meaning:** A shareable URL that opens a hosted checkout page for a fixed amount or product, without the merchant building a checkout. It is sent by email, chat or QR code and is common for invoices and small sellers.
**Usage:** "Just send the customer a payment link, we don't need a cart for one-off invoices."
**Related:** Checkout session, PSP (Payment Service Provider), Invoice (payment invoice)
**Plain:** A payment link is a web link that takes someone straight to a page where they can pay you, no online shop needed.
**Simple:** Texting a friend a link to pay their share of the concert tickets with a card.

### payment orchestration
**Meaning:** A layer that connects a merchant to multiple payment providers and routes each transaction by rules such as cost, approval rate, currency or outage status. It adds failover and reduces dependence on a single provider.
**Usage:** "With payment orchestration we can fail over to the second processor when the first one is down."
**Related:** PSP (Payment Service Provider), Acquirer (merchant acquirer), failover
**Plain:** Payment orchestration is a system that picks which payment company handles each payment, sending it to the best or cheapest option and switching if one fails.
**Simple:** A travel app choosing the cheapest airline for each trip and rebooking you if a flight is cancelled.

### smart retries (payment retry)
**Meaning:** Automatically retrying failed recurring charges on a schedule chosen from decline codes and historical success patterns, such as after payday. It recovers revenue from soft declines and is a core part of dunning.
**Usage:** "Smart retries recovered a third of the failed renewals without emailing anyone."
**Related:** Dunning (dunning management), Recurring billing (subscription billing), retry policy (service retry)
**Plain:** Smart retries means trying a failed subscription payment again later, at a time it's more likely to go through, instead of giving up.
**Simple:** Calling a friend back in the evening instead of during work hours because they're more likely to pick up.

### PSD3 and PSR (EU payment services reform)
**Meaning:** The EU package that will replace PSD2: a directive on licensing and supervision, and a directly applicable regulation on conduct, fraud liability and authentication. Parliament adopted it in December 2026, and most rules apply 21 months after the texts enter into force.
**Usage:** "Read the PSR fraud liability rules now, but keep building to PSD2 until they apply."
**Related:** PSD2, SCA, open banking, SEPA
**Plain:** New EU rules for payment companies that will take the place of the current ones.
**Simple:** A new highway code that has been voted through, while drivers still follow the old one for now.

### agentic commerce (agent checkout)
**Meaning:** Shopping in which an AI agent finds, selects and pays for goods on a person's behalf. Open questions are how the agent proves its mandate, which limits apply and who is liable for a wrong purchase, and several competing protocols address them.
**Usage:** "For agentic commerce we need a clean product feed and a checkout API before anything else."
**Related:** WebMCP, tool calling, payment intent, API
**Plain:** Letting an AI assistant shop and pay for you.
**Simple:** Sending a teenager to the shop with a list and a fixed amount of cash.

### Wero
**Meaning:** A European payment wallet run by the European Payments Initiative, built on instant account-to-account transfers. It started with payments between people and is expanding to online shops in participating countries.
**Usage:** "Add Wero next to cards for customers in Germany."
**Related:** instant payments, SEPA, digital wallet, open banking
**Plain:** A European way to pay by phone straight from your bank account.
**Simple:** Handing cash across the table, except the notes travel from bank to bank.

### Tap to Pay (SoftPOS)
**Meaning:** Accepting contactless cards and wallets directly on an ordinary phone, with no separate card reader. The app must use a certified provider's kit, since the phone acts as the payment terminal.
**Usage:** "The market stalls can use Tap to Pay on their phones instead of renting terminals."
**Related:** POS, digital wallet, NFC, PCI DSS
**Plain:** Using a normal phone as the card machine.
**Simple:** A market seller who holds out their own phone, and you tap your card on it.

### interchange-plus pricing (IC++)
**Meaning:** A pricing model in which the merchant pays actual interchange and card network costs plus a fixed, visible markup from the processor. It is more transparent than one blended rate, but harder to forecast.
**Usage:** "At our volume, interchange-plus is cheaper than the flat rate."
**Related:** interchange, scheme fee, merchant service charge, acquirer
**Plain:** Paying the real card costs plus a known extra, instead of one flat fee.
**Simple:** A builder who bills materials at cost and adds a stated fee for the work.

### online payment (card payment on a website)
**Meaning:** A customer pays on a website, usually through a payment provider. The card is authorized by the customer's bank, the money is captured, and the provider pays it out to the shop later, minus fees.
**Usage:** "The payment shows as succeeded, but the money only hits our account with the next payout."
**Related:** payment provider, authorization and capture, payout, webhook
**Plain:** You type your card details on a site, your bank approves, and the shop receives the money some days later.
**Simple:** A waiter notes your card and the till confirms it at once, but the restaurant's bank account is topped up later.

### Stripe
**Meaning:** A payment service that web apps integrate through an API and ready-made interface components to take payments, run subscriptions and send payouts. Card details go to Stripe, and webhooks tell your server what happened.
**Usage:** "Don't mark the order paid from the browser, wait for the Stripe webhook."
**Related:** payment provider, webhook, Stripe Checkout and Payment Element, test mode
**Plain:** A company that handles the money side for websites, so they don't have to process card numbers themselves.
**Simple:** A hired cashier who takes the money at your stall and tells you when each customer has paid.

### PayPal
**Meaning:** An online wallet and payment provider. On a website, shoppers approve the payment in a PayPal window or redirect using their account, and the shop's server then captures it through PayPal's API.
**Usage:** "The user approved in the PayPal popup, but we never captured, so no money moved."
**Related:** express checkout, authorization and capture, payment provider
**Plain:** A service that lets you pay online from an account without typing your card details into every shop.
**Simple:** A trusted go-between: you tell it to pay the shop, and the shop never sees your wallet.

### Adyen and Mollie
**Meaning:** Two payment providers based in the Netherlands and common in European web shops. Adyen mainly serves larger businesses across online and in-store payments, while Mollie focuses on simple setup for small and medium ones.
**Usage:** "The client already has a Mollie account, so wire up their checkout instead of adding another provider."
**Related:** payment provider, bank transfer and iDEAL (local payment methods), Stripe
**Plain:** Companies that let online shops accept many ways of paying through a single connection.
**Simple:** One adapter plug that fits many kinds of sockets, here many cards and local payment methods.

### Stripe Checkout and Payment Element
**Meaning:** Two ways to collect payment with Stripe. Checkout is a prebuilt payment page, hosted by Stripe or embedded in your site. Payment Element is a form component you place inside your own checkout, with more control and more code.
**Usage:** "Start with Checkout and switch to the Payment Element only if design really needs it."
**Related:** Stripe, hosted checkout, PCI DSS, webhook
**Plain:** You can either use a finished payment page or build your own page with a secure card box dropped into it.
**Simple:** Renting a ready-made market stall, or building your own stall and installing a rented cash register.

### guest checkout
**Meaning:** Letting a shopper buy without creating an account, usually with just an email and delivery details. It removes a step that drives people away, and an account can be offered after the purchase.
**Usage:** "Add guest checkout, half the drop-off is at the sign-up screen."
**Related:** abandoned cart email, conversion rate, shopping cart
**Plain:** You can buy something without signing up or choosing a password first.
**Simple:** Buying bread at a bakery without joining their loyalty club.

### add to cart button
**Meaning:** The control that puts a chosen product, variant and quantity into the shopping cart. It should give clear feedback, prevent accidental repeat clicks and check stock and price on the server.
**Usage:** "Disable the add to cart button until a size is picked."
**Related:** shopping cart, product variant, optimistic update
**Plain:** The button that puts an item in your online basket so you can pay for it later.
**Simple:** Dropping a can into your supermarket trolley: it's yours to carry, but not bought yet.

### order confirmation page (thank-you page)
**Meaning:** The page shown after checkout with the order summary. Reaching it doesn't prove payment, since the URL can be opened directly or the payment can still fail, so fulfillment should rely on the provider's webhook.
**Usage:** "Never unlock the download just because someone loaded the thank-you page."
**Related:** webhook, order status (pending, paid, shipped), redirect
**Plain:** The "thank you for your order" page. It is a friendly message, not the shop's proof that money arrived.
**Simple:** A "see you soon" sign at a shop's exit: walking past it doesn't show you paid at the till.

### order status (pending, paid, shipped)
**Meaning:** The field saying where an order is in its life, such as pending, paid, shipped, cancelled or refunded. Only allowed transitions should happen, usually triggered by payment webhooks and warehouse actions.
**Usage:** "It jumped from cancelled to shipped, we need a check on status transitions."
**Related:** state machine, webhook, fulfillment
**Plain:** The label that tells where your order currently is, from waiting for payment to on its way.
**Simple:** A parcel moves along stations, and it can't arrive at "delivered" before it has left the warehouse.

### product variant
**Meaning:** One specific version of a product, such as a blue shirt in size M, usually with its own SKU, stock count and sometimes price or image. The cart and order should reference the variant, not just the product.
**Usage:** "Stock is tracked per variant, so small can be sold out while large is still available."
**Related:** SKU, inventory, add to cart button
**Plain:** The exact choice of an item, such as its size and color.
**Simple:** "Ice cream" is the product, "two scoops of mango in a cone" is the exact variant you get handed.

### overselling (stock race)
**Meaning:** Selling more units than are in stock because two checkouts read the same count before either one updates it. Shops prevent it with an atomic database update or by reserving stock during payment.
**Usage:** "Decrement the stock with a condition in the same query, or we'll oversell during the drop."
**Related:** race condition, atomic operation, inventory reservation
**Plain:** Two people buy the last item at the same moment and the shop promises it to both.
**Simple:** Two ticket sellers see one free seat on their own screens and both sell it.

### shipping rates at checkout
**Meaning:** The delivery prices offered during checkout, calculated from destination, weight or size, order value and chosen speed, using fixed tables or a carrier's API. The server must recalculate them before charging.
**Usage:** "Rates only load after the postcode is entered, show an estimate earlier."
**Related:** checkout, carrier API, abandoned cart email
**Plain:** How much delivery costs, which depends on where the parcel goes, how heavy it is and how fast it should arrive.
**Simple:** Mailing a postcard across town costs less than sending a heavy box overseas by express.

### sales tax and VAT calculation
**Meaning:** Working out the tax on an order from the buyer's location, the seller's obligations, the product type and whether the buyer is a business. Rules differ by country and state and change, so shops often use a tax service.
**Usage:** "The business customer gave a valid VAT ID, so the reverse charge applies on this invoice."
**Related:** VAT ID, reverse charge, invoice, merchant of record
**Plain:** Figuring out how much tax to add to a purchase, which depends on who buys what and where.
**Simple:** The same chocolate bar can carry a different tax in two neighboring countries, so the till must know where it is.

### double charge (duplicate payment)
**Meaning:** A customer billed twice for one purchase, often after a double click, a retry after a timeout or a repeated request. An idempotency key makes the provider treat repeats as the same payment.
**Usage:** "Send an idempotency key with the payment request, the mobile retry charged them twice."
**Related:** idempotency key, retry, refund, webhook
**Plain:** You pay once in your mind but your card is charged two times, usually because the request was sent again.
**Simple:** Pressing the elevator button twice should still bring one elevator. Payments need the same rule built in.

### insufficient funds
**Meaning:** A card decline meaning the bank refused the payment because the balance or credit limit is too low. The shop should show a clear message and let the customer choose another payment method.
**Usage:** "Subscription renewal failed with insufficient funds, the retry schedule will try again."
**Related:** card decline, dunning, payment method
**Plain:** The bank says there isn't enough money or credit available for this purchase.
**Simple:** The card machine beeps "declined" because the account can't cover the bill.

### subscription cancellation (cancel at period end)
**Meaning:** Ending a recurring plan, either immediately or when the paid period runs out. With cancel at period end, access stays until that date and no further charge is made, and the user can often undo it before then.
**Usage:** "They cancelled at period end, so keep Pro enabled until the renewal date."
**Related:** subscription, entitlement (feature access by plan), MRR and churn, proration
**Plain:** Stopping a monthly or yearly plan, often while still keeping what you already paid for until the time is up.
**Simple:** You tell the gym you won't renew, and you can still train until the month you paid for ends.

### upgrade and downgrade (plan change)
**Meaning:** Moving a subscriber to a more or less expensive plan. The price difference is often prorated for the time left, upgrades usually apply at once, and downgrades often at the next renewal.
**Usage:** "Preview the prorated amount before they confirm the upgrade."
**Related:** proration, subscription, entitlement (feature access by plan)
**Plain:** Switching to a bigger or smaller plan, with the price adjusted to match.
**Simple:** Moving to a better train seat halfway: you pay the difference only for the rest of the ride.

### customer portal (billing portal)
**Meaning:** A self-service page where subscribers update payment methods, download invoices, change plans or cancel. Payment providers offer hosted versions that an app links to with a short-lived session.
**Usage:** "Don't build card update forms, just redirect to the billing portal."
**Related:** subscription, invoice, Stripe
**Plain:** The page where you manage your own payments and bills without writing to support.
**Simple:** An online counter for your membership where you can swap cards and print receipts yourself.

### entitlement (feature access by plan)
**Meaning:** A record of what a user or team may use based on what they pay for, such as features, seats or limits. The app checks it on the server and updates it when billing events arrive.
**Usage:** "Gate the export on the entitlement, not on the plan name."
**Related:** feature flag, subscription, paywall, webhook
**Plain:** The list of things your payment allows you to do in an app.
**Simple:** A festival wristband whose color decides which areas you can enter.

### paywall
**Meaning:** A barrier on a website that shows content only to paying users, either completely or after some free views. A paywall that only hides text with CSS or script can be bypassed, so the server should withhold it.
**Usage:** "The full article is still in the HTML, that paywall is only cosmetic."
**Related:** entitlement (feature access by plan), metered paywall, subscription, structured data
**Plain:** A "pay to keep reading" barrier on a website.
**Simple:** A magazine sealed in plastic at the kiosk, with only the cover and first teaser visible.

### MRR and churn
**Meaning:** MRR, monthly recurring revenue, is the subscription income expected per month. Churn is the share of customers or revenue lost in a period through cancellations or failed payments.
**Usage:** "MRR is flat because new signups only just cover churn."
**Related:** subscription, subscription cancellation (cancel at period end), dunning, LTV
**Plain:** How much money subscriptions bring in each month, and how many paying customers drop away.
**Simple:** A bathtub: new subscribers are the tap, churn is the drain, MRR is how much water is in it.

### abandoned cart email
**Meaning:** An automated message to a shopper who added items and entered an email but didn't finish checkout. Sending it is subject to consent and privacy rules, and it shouldn't go out if the order was completed.
**Usage:** "Cancel the abandoned cart job as soon as the payment webhook arrives."
**Related:** transactional email, conversion rate, background job, GDPR
**Plain:** A reminder email that says you left something in your online basket.
**Simple:** A shop assistant calling after you, "you left your things on the counter, still want them?"

### e-commerce platform (online shop system)
**Meaning:** Software that provides product catalog, cart, checkout, payments, orders and an admin area, either as a hosted service or self-hosted software, so a shop isn't built from scratch.
**Usage:** "Use a shop platform for the catalog and write custom code only for the configurator."
**Related:** headless commerce, CMS, checkout, plugin
**Plain:** A ready-made system for running an online shop.
**Simple:** Renting a fitted shop with shelves and a till instead of building the building yourself.

### headless commerce
**Meaning:** A setup where a commerce backend handles products, carts and orders through APIs, while the storefront is built separately with your own frontend. It gives design freedom at the cost of building and maintaining more.
**Usage:** "We went headless, so the storefront is our own Next.js app talking to the shop API."
**Related:** headless CMS, storefront API, e-commerce platform (online shop system)
**Plain:** The shop's behind-the-scenes system and the pages customers see are built separately and talk to each other.
**Simple:** A restaurant kitchen that cooks for a dining room someone else designed and furnished.

### bank transfer and iDEAL (local payment methods)
**Meaning:** Ways to pay without a card whose popularity differs by country, such as bank transfers or iDEAL in the Netherlands, which is moving to the European brand Wero. Some confirm at once, others take days, so the order flow must handle pending payments.
**Usage:** "Bank transfers stay pending for days, don't cancel the order after an hour."
**Related:** Wero, order status (pending, paid, shipped), webhook, SEPA
**Plain:** People in different countries like to pay in different ways, often straight from their bank account.
**Simple:** In one country everyone pays through their banking app, next door they prefer an invoice and transfer later.

### pay button (express checkout)
**Meaning:** A one-tap button such as Apple Pay or Google Pay that uses payment and address details stored in a wallet, skipping most checkout forms. It appears only on supported devices and browsers.
**Usage:** "Put the express checkout button above the form on the product page."
**Related:** digital wallet, guest checkout, conversion rate, tokenization
**Plain:** A button that lets you pay with details your phone or browser already has, without typing them.
**Simple:** Tapping a travel card at the gate instead of queuing to buy a ticket.

### stablecoin payment
**Meaning:** Paying with a crypto token meant to track a currency such as the US dollar, sent over a blockchain from the buyer's wallet. Confirmed transfers are hard to reverse, and the peg isn't guaranteed.
**Usage:** "For stablecoin payments we wait for enough confirmations and check the exact token and network."
**Related:** stablecoin, crypto wallet, payment provider, block confirmation
**Plain:** Paying online with digital money designed to stay worth about the same as a normal currency.
**Simple:** Paying with arcade tokens that are meant to be worth one dollar each, handed over directly and hard to get back.
