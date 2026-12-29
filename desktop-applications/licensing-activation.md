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
