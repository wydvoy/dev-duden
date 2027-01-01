# Licensing & Activation

Terms for software licenses, keys and activation in desktop apps.

### software licensing (license key, product key)
**Meaning:** Mechanisms that control who may use commercial software and how, such as license keys, online activation, subscriptions, seat counts or trial periods, typically validated by signed license files or a license server.
**Usage:** "License checks fail offline, so cache a signed license file with a grace period."
**Related:** activation (app activation), license server (licence server), trial period
**Plain:** The way software makers make sure only people who paid can use their program, often with a code you enter or an online check.
**Simple:** Typing the long code from the box to unlock the full version of a program.

### product activation (license activation)
**Meaning:** An online check that binds a purchased license key to a specific machine or account by sending a device fingerprint to a license server, which returns a signed activation token. It limits how many devices one license can run on.
**Usage:** "Activation failed because the customer already used all three seats; deactivate the old laptop first."
**Related:** software licensing (license key, product key), node-locked license (hardware fingerprint), offline activation, DRM (digital rights management)
**Plain:** A step where software checks online that your purchase code is valid and ties it to your computer, so the same code can't be used everywhere.
**Simple:** Registering a new phone with your carrier before it lets you make calls.

### trial version (trialware, time-limited trial)
**Meaning:** A build or licensing mode that lets users evaluate software for free for a limited time or with limited features, then requires a purchase. Trial state is usually enforced through a license file, server check or stored first-run date.
**Usage:** "Resetting the clock shouldn't extend the trial; check expiry against the license server."
**Related:** product activation (license activation), freemium, software licensing (license key, product key), feature flag
**Plain:** A free version you can try for a while, or with some features locked, before you have to buy it.
**Simple:** A gym giving you a free one-week pass before asking you to sign up.

### node-locked license (hardware-locked license)
**Meaning:** A license valid only on one specific machine, identified by a fingerprint built from hardware or OS identifiers such as disk serial, MAC address or machine ID. Fingerprints must tolerate small hardware changes to avoid locking out legitimate users.
**Usage:** "A RAM upgrade shouldn't invalidate a node-locked license; weight the fingerprint toward the motherboard ID."
**Related:** product activation (license activation), floating license, software licensing (license key, product key), offline activation (manual activation)
**Plain:** A software license tied to one particular computer, recognised by details of its hardware. It won't run on another machine.
**Simple:** A key cut for one specific door that won't open any other house.

### offline activation (manual activation)
**Meaning:** A way to activate a license on a machine without internet: the app produces a request code, the user brings it to a connected device or portal, and enters the signed response code back into the app.
**Usage:** "The lab PCs are air-gapped, so support offline activation with a request file."
**Related:** product activation (license activation), node-locked license (hardware-locked license), air gap, license file
**Plain:** Unlocking software on a computer with no internet by swapping codes through another device.
**Simple:** Phoning a hotel desk with your booking number and getting a door code read back to you.

### floating license (concurrent license)
**Meaning:** A license pool shared by many users, where a server hands out a limited number of seats at a time. When a client crashes, its seat must expire through a heartbeat or lease.
**Usage:** "We bought ten floating licenses for thirty engineers, and the eleventh has to wait."
**Related:** node-locked license, license lease, software licensing, per-seat pricing
**Plain:** A company buys a number of simultaneous uses, and anyone may take a free one.
**Simple:** A gym with ten lockers and fifty members: whoever comes first gets one.

### license lease (license checkout, license borrowing)
**Meaning:** A time-limited grant from a license server that the app must renew regularly. If renewals stop, the seat is freed; checking out a longer lease allows offline work.
**Usage:** "Check out a two-week lease before the trip so the app works without the VPN."
**Related:** floating license, offline activation, license grace period, heartbeat
**Plain:** Permission to use a program for a limited time, which it keeps renewing in the background.
**Simple:** A parking ticket you must top up before it runs out.

### license file (signed license file)
**Meaning:** A file holding the customer, features and expiry date, signed with the vendor's private key. The app verifies it offline with a public key, so editing the file invalidates it.
**Usage:** "Put the expiry date in the signed license file, not in the registry."
**Related:** digital signature, software licensing, offline activation, feature entitlement
**Plain:** A file that proves what you bought. Changing its contents makes it invalid.
**Simple:** A concert ticket with a hologram: alter the seat number and it no longer passes.

### perpetual license (perpetual fallback license)
**Meaning:** A one-time purchase that allows using a given version indefinitely, often with a limited period of updates. A perpetual fallback license lets former subscribers keep an older version.
**Usage:** "After the subscription ends, the perpetual fallback license keeps version 5 usable."
**Related:** software licensing, trial version, customer churn, per-seat pricing
**Plain:** You pay once and may keep using that version forever, though newer versions may cost extra.
**Simple:** Buying a cookbook instead of paying monthly for a recipe website.

### feature entitlement (license entitlement, edition gating)
**Meaning:** A right recorded in a license that unlocks a specific feature, limit or edition. Checking entitlements rather than plan names lets sales change plans without a new release.
**Usage:** "Check the export entitlement, not whether the plan is called Pro."
**Related:** feature flag, license file, software licensing, per-seat pricing
**Plain:** A note in your license saying which extras you may use.
**Simple:** A theme park wristband with a stamp for each ride you paid for.

### license grace period (offline grace period)
**Meaning:** The time an app keeps working after it can no longer confirm its license, for example while offline or after expiry. It prevents a server outage from locking out paying customers.
**Usage:** "Set a fourteen-day grace period so our license server outage doesn't stop anyone working."
**Related:** license lease, product activation, billing grace period, fail closed
**Plain:** Extra days in which a program keeps working even though it cannot check the license.
**Simple:** A landlord who allows a few days' delay before calling the rent late.

### license dongle (hardware key, USB dongle)
**Meaning:** A physical device, usually USB, that must be connected for the software to run. It allows offline licensing and moving between machines but is easily lost and may need its own driver or runtime.
**Usage:** "The CNC software won't start without the license dongle plugged in."
**Related:** node-locked license, offline activation, game DRM, Hardware Security Module
**Plain:** A small plug-in device that a program needs to see before it will run.
**Simple:** A car that starts only when the key is in it, whoever is driving.

### shareware (nagware)
**Meaning:** Software distributed free to copy and try, with payment requested for continued use or full features. Nagware is a form that keeps showing reminders until it is paid for.
**Usage:** "The tool is classic shareware: everything works, but a dialog asks you to register."
**Related:** trial version, perpetual license, freemium, product-led growth
**Plain:** Programs you may try and pass on for free, with a request to pay if you keep using them.
**Simple:** A roadside fruit stand with an honesty box.

### EULA (end-user license agreement)
**Meaning:** The contract that sets out what a user may do with installed software, such as copying limits, liability and termination. Installers often require accepting it, and silent installs need a switch to do so.
**Usage:** "Pass the accept-EULA switch, or the unattended install will hang."
**Related:** software licensing, silent install, open source license, terms of service
**Plain:** The legal agreement you accept before using a program.
**Simple:** The rules on the back of a ski pass that you accept by using the lift.

### freemium app (free tier)
**Meaning:** A desktop app usable for free with basic features, where a paid key or account unlocks more. The app must check entitlement, work sensibly offline and never lock users out of their own files after downgrading.
**Usage:** "Keep opening and exporting in the free tier, charge for the batch tools."
**Related:** feature entitlement (license entitlement, edition gating), subscription license, trial period, license key validation (checksum key, signed key)
**Plain:** The basic program costs nothing, and extras cost money.
**Simple:** A park with free entry where you pay to rent a boat.

### subscription license
**Meaning:** A license that stays valid only while payments continue. The desktop app rechecks it from time to time, caches the result with a grace period for offline use and has to handle lapses without destroying access to data.
**Usage:** "Give a two-week offline grace period before the subscription license check locks anything."
**Related:** perpetual license (perpetual fallback license), license server, freemium app (free tier), grace period
**Plain:** You pay regularly to keep using the program, and it stops or shrinks if you stop paying.
**Simple:** A gym membership, as opposed to buying your own weights.

### per-seat license (volume license)
**Meaning:** Licensing priced by the number of named users or machines. Companies buy seats in volume and expect one key or central management, reassignment when staff change and counts they can audit.
**Usage:** "They bought fifty seats, so the admin needs a page to free one when someone leaves."
**Related:** license server, activation limit (device limit), license deactivation (license transfer), floating license
**Plain:** A company pays for each person or computer that will use the program.
**Simple:** Buying one bus pass for every employee who rides, and passing it on when someone leaves.

### license key validation (checksum key, signed key)
**Meaning:** Checking that an entered key is genuine. A checksum only catches typos and is easy to forge, while a digitally signed key can be verified offline with a public key. Online checks add revocation and seat limits.
**Usage:** "Sign the license data and ship only the public key, the app can verify it offline."
**Related:** software cracking (keygen, patched binary), license server, public-key cryptography, activation limit (device limit)
**Plain:** The program checks that the code you typed really came from the seller.
**Simple:** A banknote's watermark is easy to check and hard to fake, unlike a serial number that merely looks right.

### license server
**Meaning:** A server, run by the vendor or inside the customer's network, that issues, counts and checks licenses. With floating licenses, apps borrow a seat at start and return it on exit, and they need a plan for an unreachable server.
**Usage:** "Nobody can start the CAD tool because the license server is down."
**Related:** floating license, per-seat license (volume license), activation limit (device limit), grace period
**Plain:** A computer that keeps count of who is currently allowed to use the program.
**Simple:** A rack of visitor badges at a front desk: take one to enter, hang it back when you leave.

### activation limit (device limit)
**Meaning:** The maximum number of machines on which one license can be active. The vendor records activations and should let users release old devices, since reinstalls and new hardware otherwise use up the allowance.
**Usage:** "They hit the three-device limit after replacing a laptop, add self-service deactivation."
**Related:** license deactivation (license transfer), machine fingerprint (hardware ID, HWID), license server, per-seat license (volume license)
**Plain:** Your purchase works on only a certain number of computers.
**Simple:** A family ticket admits four; a fifth person has to wait until someone leaves.

### machine fingerprint (hardware ID, HWID)
**Meaning:** A value derived from hardware or system identifiers that recognizes a computer for license activation. It should tolerate small changes, be hashed to protect privacy and can be spoofed or duplicated by virtual machine clones.
**Usage:** "Their fingerprint changes with every dock, stop including the network adapter."
**Related:** activation limit (device limit), golden image (reference image), hashing, license key validation (checksum key, signed key)
**Plain:** A kind of ID number for your computer, worked out from its parts.
**Simple:** Recognizing a car by a mix of color, dents and plate, and still knowing it after one new tire.

### license deactivation (license transfer)
**Meaning:** Releasing a license from one computer so it can be activated on another, from inside the app or a web account. There also has to be a way for machines that are broken or lost.
**Usage:** "Add a Deactivate button so people can move their license before selling the PC."
**Related:** activation limit (device limit), license server, per-seat license (volume license), machine fingerprint (hardware ID, HWID)
**Plain:** Freeing your license from an old computer so you can use it on a new one.
**Simple:** Handing back the key to your old locker before getting one for the new.

### software cracking (keygen, patched binary)
**Meaning:** Bypassing license checks with forged keys or a modified program. Client-side checks can't be made unbreakable, so vendors rely on signed licenses, code signing, server-side value and fair pricing, without punishing paying users.
**Usage:** "Don't spend a month on anti-cracking tricks, sign the licenses and move on."
**Related:** license key validation (checksum key, signed key), code obfuscation (.NET obfuscator), reverse engineering, code signing certificate
**Plain:** Illegally tampering with a program so it works without paying. Cracked downloads often carry malware.
**Simple:** Picking a shop's lock: better locks deter most people, but no lock stops every determined thief.

### open source license compliance (third-party notices)
**Meaning:** Meeting the terms of the libraries shipped inside an app: including copyright and license texts, and for copyleft licenses such as GPL or LGPL, offering source or allowing relinking as required. Generate the notices from the actual dependencies.
**Usage:** "Add the third-party notices file to the installer and check nothing GPL slipped in."
**Related:** about dialog (version info), copyleft, permissive license, software bill of materials
**Plain:** Following the rules of the free code you built on, such as naming its authors.
**Simple:** Crediting the photographers in your calendar and keeping the promises you made to use their pictures.

### merchant of record (Paddle, Lemon Squeezy)
**Meaning:** A service that is the legal seller of your software: it takes payment, handles sales tax and VAT, refunds and invoices, then pays you. Some also issue license keys. Paddle is one example. Lemon Squeezy stops processing payments in March 2027 in favor of Stripe Managed Payments.
**Usage:** "Use a merchant of record so we don't have to register for VAT in every country."
**Related:** license key validation (checksum key, signed key), webhook, perpetual license (perpetual fallback license), subscription license
**Plain:** A company that sells your program on your behalf and takes care of the payment paperwork and taxes.
**Simple:** A consignment shop that rings up the sale, handles the receipt and hands you your share.
