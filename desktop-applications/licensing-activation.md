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
