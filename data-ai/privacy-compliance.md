# Privacy and Compliance

### Personally identifiable information (PII)
**Meaning:** Information that identifies or could identify a specific person, such as names, emails, account numbers and precise locations. Its handling is regulated and must be minimized by design.
**Usage:** "Scan the logs for PII before they get shipped to the analytics lake."
**Related:** Personal data, Data minimization, Sensitive data
**Plain:** Information that points, or could point, to one specific person, such as a name, email, account number or exact location. Laws regulate how it is handled, and systems should collect as little as possible.
**Simple:** A lost wallet with a driver's license tells a stranger exactly whose it is and where they live.

### Personal data (GDPR term)
**Meaning:** In European privacy law, any information relating to an identified or identifiable person: broader than direct identifiers. Pseudonymized data usually still counts as personal data.
**Usage:** "Under GDPR, even hashed emails are personal data until proven otherwise."
**Related:** PII, Pseudonymization, Data subject rights
**Plain:** Under European privacy law, any information about a person who is or can be identified, which is broader than just names or IDs. Data with names swapped for codes usually still counts.
**Simple:** A shop swaps your name for "Customer 417", but your shopping history still points to you.

### Sensitive data (special category data)
**Meaning:** Personal data deserving heightened protection, such as health, biometric, political or religious information. Processing it usually needs an explicit legal basis and consent.
**Usage:** "Health notes are sensitive data: keep them out of the general feature store."
**Related:** PII, Consent, Access control
**Plain:** Personal data that needs extra protection, such as health, fingerprint or face, political or religious details. Using it generally requires a specific legal reason, often the person's explicit permission.
**Simple:** A fitness app knowing your step count is one thing; knowing your heart condition needs much stronger care.

### Data minimization
**Meaning:** The principle of collecting and keeping only the data necessary for the stated purpose. It shrinks breach impact and compliance scope at once.
**Usage:** "Drop the free-text field from the form: we never use it, so stop collecting it."
**Related:** Purpose limitation, Retention, PII
**Plain:** The rule of collecting and keeping only the data actually needed for the stated purpose. Less stored data means less harm if it leaks and fewer rules to follow.
**Simple:** A pizza app asks for your address and phone, not your birthday or job.

### Purpose limitation
**Meaning:** The rule that data collected for one purpose may not be reused for incompatible purposes without a new legal basis. Analytics reuse of product data often violates it.
**Usage:** "Support transcripts were collected for support, not training: that is a purpose limitation problem."
**Related:** Data minimization, Consent, Governance
**Plain:** Data collected for one reason may not be reused for an unrelated reason without a new legal basis. For example, using product data for unrelated analysis can break this rule.
**Simple:** You give a delivery app your address for food, and it starts selling it to a moving company.

### Consent (lawful basis)
**Meaning:** A freely given, specific, informed permission to process personal data, one of several lawful bases under privacy law. It must be withdrawable and recorded.
**Usage:** "Record the consent timestamp with the data, or you cannot prove you had it."
**Related:** Opt-in, Withdrawal of consent, Lawful basis
**Plain:** A person's free, specific and informed permission to use their personal data, one of several legal grounds under privacy law. It must be recorded and the person must be able to take it back.
**Simple:** A photo app asks "May we use your pictures to suggest albums?" You tap yes, then switch it off later.

### Lawful basis (legal basis for processing)
**Meaning:** The recognized justification for processing personal data: consent, contract, legitimate interest, legal obligation and others. Every processing purpose needs one named.
**Usage:** "Name the lawful basis in the data inventory before the feature ships."
**Related:** Consent, Purpose limitation, Governance
**Plain:** A company names the legal reason it is allowed to use someone's personal information, such as the person agreeing or a contract needing it. Each separate use needs its own named reason.
**Simple:** Before a shop saves your address, it writes down why: you ordered a parcel, and they need somewhere to send it.

### Opt-in / opt-out
**Meaning:** Mechanisms where processing starts only after affirmative agreement (opt-in) or continues unless the person objects (opt-out). Marketing data usually requires opt-in.
**Usage:** "Default the training-data opt-in off and record every choice."
**Related:** Consent, Withdrawal of consent, Preference center
**Plain:** With opt-in, a company may use your information only after you say yes. With opt-out, it carries on using it until you say no.
**Simple:** One newsletter box starts empty and waits for your tick. Another starts ticked, and emails keep coming until you untick it.

### Withdrawal of consent
**Meaning:** A data subject's act of revoking prior consent, which stops further processing on that basis. Systems must propagate it to training sets and backups schedules.
**Usage:** "Withdrawal of consent must purge the data from the next training run, not just the UI."
**Related:** Consent, Right to erasure, Data subject rights
**Plain:** A person takes back permission they gave earlier, so the company must stop using their information on that basis. The change has to reach every copy, including training data and backups.
**Simple:** You turn off photo sharing in an app. The company stops using your photos everywhere, even in the copies it saved for training.

### Data subject rights (DSR, data subject access requests)
**Meaning:** Rights individuals hold over their data: access, correction, deletion, portability, restriction and objection. Companies must answer requests within statutory deadlines.
**Usage:** "The DSR queue is why we track which tables hold a given user's rows."
**Related:** Right to erasure, Right of access, Data inventory
**Plain:** Rights people have over information about them: to see it, fix it, delete it, take it elsewhere, limit its use or object. Companies must answer these requests within legal deadlines.
**Simple:** You ask a music app what it knows about you, fix your wrong birthday, then ask it to delete everything.

### Right of access (access request, DSAR)
**Meaning:** A person's right to obtain a copy of their personal data and learn how it is processed. It requires assembling data across every system that holds it.
**Usage:** "The access request took three weeks because nobody knew where the data lived."
**Related:** Data subject rights, Data inventory, Lineage
**Plain:** A person can ask for a copy of their personal information and how it is used. The company must gather it from every place it is stored.
**Simple:** You ask a game company what it stores about you, and they send your profile, purchases and chat logs in one bundle.

### Right to erasure (right to be forgotten)
**Meaning:** A person's right to have their personal data deleted under defined conditions. It collides with backups, logs and trained models, all of which need a plan.
**Usage:** "Erasure must cover the feature store, the vector index and the backups within 30 days."
**Related:** Data subject rights, Retention, Machine unlearning
**Plain:** A person can ask a company to delete their personal information, under certain conditions. Copies in backups, records of activity and trained AI models make this hard, so each needs a plan.
**Simple:** You close your fitness app account and ask it to forget you. Your runs vanish from the app and from its stored backup copies too.

### Right to portability (data portability)
**Meaning:** A person's right to receive their data in a structured, machine-readable format to move it elsewhere. It forces clean export paths, not screenshots.
**Usage:** "The portability export must be real JSON, not a PDF dump."
**Related:** Data subject rights, Interoperability, Export
**Plain:** A person can get their information in an organized file that another program can read, so they can move it to another service. A screenshot or printout does not count.
**Simple:** You leave one playlist app and download your playlists as a file. A new app opens the file and rebuilds them.

### Data retention (retention policy, retention schedule)
**Meaning:** Rules defining how long each category of data is kept before deletion. Retention is both a privacy obligation and a storage-cost lever.
**Usage:** "The retention policy deletes raw prompts after 30 days, aggregates after a year."
**Related:** Retention (engineering), Data minimization, Lifecycle policy
**Plain:** Rules that say how long each kind of information is kept before it is deleted. Keeping less for less time protects people and also lowers storage costs.
**Simple:** A chat app keeps your messages for one month, then clears them, like a fridge emptied every Sunday.

### Retention schedule (deletion schedule)
**Meaning:** The per-dataset table of retention periods and deletion methods. It is the auditable answer to 'why do you still have this?'
**Usage:** "Put every table on the retention schedule or the audit finding writes itself."
**Related:** Retention policy, Data inventory, Governance
**Plain:** A table listing each set of stored information, how long it is kept and how it gets deleted. It lets a company prove why it still holds something.
**Simple:** A shop's binder lists each kind of record, how long it stays and how it is destroyed, so staff can show why something remains.

### Anonymization (anonymisation)
**Meaning:** Transforming data so a person can no longer be identified by any reasonably available means, taking it out of privacy-law scope. True anonymization must resist linkage attacks.
**Usage:** "Anonymization failed here: three quasi-identifiers re-identified everyone."
**Related:** Pseudonymization, k-anonymity, De-identification
**Plain:** Changing information so no one can reasonably tell who it is about anymore, which puts it outside privacy law. It must hold up even when someone combines it with other information.
**Simple:** A survey keeps answers but removes names, towns and birthdays, so nobody can match any answer to a classmate.

### Pseudonymization
**Meaning:** Replacing identifiers with tokens or keys so data is still personal but not directly identifying. It protects in use but data remains regulated and reversible by the key holder.
**Usage:** "Pseudonymization with a vaulted key lets analytics link rows without exposing emails."
**Related:** Anonymization, Tokenization, Personal data
**Plain:** Swapping names or emails for codes so the information no longer shows who someone is directly. Whoever holds the code list can still reverse it, so privacy law still applies.
**Simple:** A teacher grades papers marked only with numbers. The list matching numbers to students stays locked in her drawer.

### De-identification
**Meaning:** The general process of removing or transforming identifiers to reduce re-identification risk, covering anonymization and pseudonymization techniques. Its strength is judged against motivated-attacker models.
**Usage:** "De-identification review re-ran the linkage attack before release."
**Related:** Anonymization, Pseudonymization, Re-identification risk
**Plain:** Removing or changing the details that point to a person, to lower the chance anyone works out who they are. It covers both full anonymization and swapping names for codes.
**Simple:** Before sharing class results, the school removes names, blurs exact ages and swaps student numbers for random ones.

### k-anonymity
**Meaning:** A privacy property where every record's quasi-identifiers match at least k-1 other records. It resists simple linkage but not all inference attacks.
**Usage:** "k-anonymity at k=5 still leaked diagnoses through rare combinations."
**Related:** Anonymization, Quasi-identifier, l-diversity
**Plain:** A privacy rule for a shared table: every person must look identical, on details like age and town, to at least k-1 others (k is a chosen number). Simple matching is blocked, but some details can still leak.
**Simple:** In a released list, each mix of age group and town appears at least five times, so no single row stands out.

### l-diversity
**Meaning:** A strengthening of k-anonymity requiring at least l well-represented sensitive values within each equivalence class. It blocks attribute-disclosure attacks k-anonymity misses.
**Usage:** "l-diversity closed the leak where every match shared the same diagnosis."
**Related:** k-anonymity, t-closeness, Anonymization
**Plain:** A stronger version of k-anonymity. Each group of matching people must also contain several different private values, such as illnesses, so being in the group reveals little.
**Simple:** Five patients look alike in a list. If all five had flu, you'd know yours; with five different illnesses, you can't tell.

### t-closeness
**Meaning:** A privacy criterion requiring the distribution of a sensitive attribute within each group to stay close to its global distribution. It limits what membership reveals.
**Usage:** "t-closeness with a tight threshold made the release defensible."
**Related:** l-diversity, k-anonymity, Differential privacy
**Plain:** A privacy rule where the mix of a private value, such as illnesses, inside each group of matching people must stay close to the mix across everyone. Group membership then reveals little.
**Simple:** Overall, one in ten people in a list has asthma. Every look-alike group also shows about one in ten, so no group gives anything away.

### Quasi-identifier
**Meaning:** An attribute that seems innocuous alone but identifies people in combination, such as ZIP code, birth date and sex. They are the attack surface of anonymization.
**Usage:** "ZIP plus birth date is a quasi-identifier pair: treat the combo as identifying."
**Related:** k-anonymity, Re-identification risk, PII
**Plain:** A detail that seems harmless alone but can point to one person when combined with others, such as postcode, birth date and gender. Hiding people means handling these combinations.
**Simple:** Knowing someone lives on your street says little. Add their birthday and that they're a woman, and only your neighbour fits.

### Re-identification risk (re-identification attack)
**Meaning:** The risk that supposedly anonymous data is linked back to individuals using external data. Regulators judge anonymization by this risk, not by intent.
**Usage:** "Re-identification risk assessment is mandatory before sharing the dataset."
**Related:** Anonymization, Quasi-identifier, Linkage attack
**Plain:** The risk that information believed to be anonymous gets matched back to real people using other available information. Regulators judge anonymization by this risk, not by good intentions.
**Simple:** A running app shares maps of runs without names. Neighbours spot one route that starts and ends at a known house.

### Differential privacy (DP)
**Meaning:** A formal privacy guarantee limiting how much any one person's data can influence a query result or model, via calibrated noise. It gives measurable, composable protection.
**Usage:** "Add Laplace noise for differential privacy so no single user moves the counts."
**Related:** Privacy budget (epsilon), Laplace mechanism, Federated learning
**Plain:** A provable privacy promise: carefully sized random noise is added so any one person's information can only change a result or AI model by a limited amount. The protection can be measured and added up.
**Simple:** A class reports average pocket money with a little randomness added. Whether or not you joined, the number looks about the same.

### Privacy budget (epsilon, ε)
**Meaning:** The total privacy-loss allowance in differential privacy, spent as queries or training steps consume it. Lower epsilon means stronger privacy and noisier results.
**Usage:** "We spent half the privacy budget in the first week: throttle the queries."
**Related:** Differential privacy, Composition, Utility trade-off
**Plain:** The total amount of privacy loss allowed when using differential privacy. Each question or training step uses some up; a smaller budget means stronger privacy but fuzzier answers.
**Simple:** You get ten tokens for questions about a secret survey. Each answer costs one, and fuzzier answers cost less.

### Privacy-utility tradeoff
**Meaning:** The tension between privacy protection and data usefulness: stronger privacy, less signal. Every privacy mechanism prices this tradeoff explicitly.
**Usage:** "The privacy-utility tradeoff at epsilon 1.0 still answered the trend question."
**Related:** Privacy budget, Differential privacy, Anonymization
**Plain:** The tug-of-war between protecting people and keeping information useful: more protection usually means less detail to learn from. Each privacy method sets a price for this balance.
**Simple:** A blurrier class photo hides faces better, but you also can't count who wore hats anymore.

### Laplace mechanism (DP noise)
**Meaning:** Adding noise drawn from a Laplace distribution scaled to a query's sensitivity, the classic differential-privacy primitive. It bounds what the output reveals about any individual.
**Usage:** "The Laplace mechanism on the counts gave us epsilon-differential privacy."
**Related:** Differential privacy, Sensitivity, Gaussian mechanism
**Plain:** A classic way to add differential privacy: random noise from a sharply peaked spread is added to a result, sized to how much one person could change it. It limits what the answer reveals about anyone.
**Simple:** A count of 52 club members is published as 54 or 49, wobbling just enough that one person joining makes no visible difference.

### Gaussian mechanism (DP-SGD noise)
**Meaning:** Adding Gaussian noise to gradients or statistics as in DP-SGD training. It is the standard noise for (epsilon, delta)-differential privacy.
**Usage:** "DP-SGD clips per-example gradients and adds Gaussian noise each step."
**Related:** DP-SGD, Differential privacy, Gradient clipping
**Plain:** Adding random noise shaped like a normal bell curve to statistics or to the updates made while training an AI model. It is the usual noise for a slightly relaxed form of differential privacy.
**Simple:** Each time a robot tunes its guesses from photos, a little random static is mixed in, so no single photo leaves a clear mark.

### DP-SGD (differentially private stochastic gradient descent)
**Meaning:** Training with per-example gradient clipping and added Gaussian noise so the final model satisfies differential privacy. It costs accuracy and compute versus plain SGD.
**Usage:** "DP-SGD at epsilon 8 kept most of the accuracy on this tabular model."
**Related:** Gaussian mechanism, Privacy budget, Federated learning
**Plain:** A way to train an AI model with differential privacy. Each example's push on the model is capped, then random noise is added, which costs some accuracy and extra computing.
**Simple:** Each student may move the class vote only a little, and some random votes are mixed in, so no one's choice stands out.

### Federated learning
**Meaning:** Training a shared model across devices or organizations that keep their raw data local, exchanging only model updates. Data never centralizes, but updates can still leak information.
**Usage:** "Federated learning trains on hospital data without any hospital exporting records."
**Related:** DP-SGD, Secure aggregation, Model averaging
**Plain:** Several devices or organizations train one shared AI model while keeping their raw information at home, sending only model updates. Data is never pooled, though updates can still leak hints.
**Simple:** Phones each learn your typing habits locally, then send only small lessons to build a better shared keyboard, never your messages.

### Secure aggregation
**Meaning:** A cryptographic protocol letting a server sum participants' model updates without seeing any individual update. It closes the update-leakage hole in federated learning.
**Usage:** "Secure aggregation means the server learns only the average gradient."
**Related:** Federated learning, Homomorphic encryption, Privacy
**Plain:** A coded method that lets a server add up everyone's model updates without seeing any single one. It plugs the leak where updates in federated learning could reveal personal details.
**Simple:** Classmates put folded numbers into a box that only shows the total. The teacher learns the sum, never anyone's number.

### Cross-device vs cross-silo federation
**Meaning:** Cross-device federation trains across many small devices; cross-silo across a few organizations. They differ in participation, heterogeneity and governance.
**Usage:** "Cross-silo federation fits five hospitals; cross-device fits a million phones."
**Related:** Federated learning, Secure aggregation, Data governance
**Plain:** Two kinds of shared training: cross-device uses huge numbers of small devices like phones; cross-silo uses a few organizations like hospitals. They differ in who joins, how varied they are and how they're managed.
**Simple:** A million phones each teach a keyboard a little; separately, five hospitals team up to teach one scan reader.

### Membership inference attack
**Meaning:** An attack determining whether a specific record was in a model's training set, from its outputs or confidence. It is the canonical privacy failure of trained models.
**Usage:** "Membership inference succeeded on the rare-disease model: retrain with DP."
**Related:** Differential privacy, Model inversion, Memorization
**Plain:** An attack that works out whether a specific person's record was used to train an AI model, by studying its answers or how sure it seems. It is the classic privacy leak of trained models.
**Simple:** Someone notices a photo app is extra sure about one face, and guesses that person's photo was in its training pictures.

### Model inversion (attribute inference)
**Meaning:** An attack reconstructing training inputs or sensitive attributes from a model's outputs. Confidence scores and gradients are the usual leakage channels.
**Usage:** "Model inversion recovered faces from the classifier's confidence vector."
**Related:** Membership inference attack, DP-SGD, Memorization
**Plain:** An attack that rebuilds training examples or private details by studying an AI model's outputs. How sure the model says it is, and its internal adjustments, are the usual leaks.
**Simple:** By watching how confident a face app is with each guess, someone sketches a blurry picture of a person it learned from.

### Data poisoning (training-data poisoning)
**Meaning:** Deliberately corrupting training data so a model learns attacker-chosen behavior or errors. Provenance and outlier checks are the defenses.
**Usage:** "Data poisoning through the feedback form taught the model a backdoor phrase."
**Related:** Backdoor attack, Data curation, Provenance
**Plain:** Someone deliberately feeds bad examples into training so an AI model learns wrong or chosen behavior. Checking where data came from and spotting odd examples are the defenses.
**Simple:** Pranksters keep labelling cat photos as dogs on a sharing site, and a pet app trained from it starts mixing them up.

### Backdoor attack (trojan attack)
**Meaning:** Planting a trigger in training data so the model misbehaves only when the trigger appears. It passes clean validation and fires in production.
**Usage:** "A backdoor attack hid in 0.1% of labels with a rare token trigger."
**Related:** Data poisoning, Trigger, Model security
**Plain:** Hidden bad examples in training teach an AI model to misbehave only when a secret trigger appears. Normal tests look fine, so it surfaces only after release.
**Simple:** A sign-reading app works perfectly, until it sees a stop sign with a small yellow sticker and reads speed limit.

### Model extraction (model stealing)
**Meaning:** Cloning a model's behavior by querying it extensively and training a copy. Rate limits, output rounding and API design raise the cost.
**Usage:** "Model extraction burned through our quota policy: add per-key budgets."
**Related:** Rate limiting, API security, Membership inference attack
**Plain:** Copying what an AI model does by sending it huge numbers of questions and training a lookalike on the answers. Limits on requests and less exact outputs make it more costly.
**Simple:** A rival asks a paid translation app thousands of sentences, saves every reply, and teaches their own app to answer the same way.

### Tokenization (data tokenization, vaulting)
**Meaning:** Replacing sensitive values with surrogate tokens, with the mapping kept in a secure vault. Payment and identity data are tokenized to shrink compliance scope.
**Usage:** "Tokenization moved raw card numbers into the vault; everything else sees tokens."
**Related:** Pseudonymization, Vault, PCI scope
**Plain:** Sensitive values, like card numbers, are swapped for stand-in codes, while the real values are kept in a locked, separate store. Fewer systems handle the real data, so fewer face strict rules.
**Simple:** A coat check gives you ticket 47 for your coat. Staff pass the ticket around; only the cloakroom knows which coat it is.

### Format-preserving encryption (FPE)
**Meaning:** Encryption whose ciphertext keeps the original format, such as a valid-looking card number shape. It lets legacy systems store encrypted values in fixed fields.
**Usage:** "Format-preserving encryption keeps the SSN column type-correct after encryption."
**Related:** Encryption at rest, Tokenization, Pseudonymization
**Plain:** Encryption (scrambling with a key) that keeps the original shape, so a scrambled card number still looks like a card number. Old systems with fixed-size boxes can store it unchanged.
**Simple:** A sixteen-digit card number is scrambled into a different sixteen-digit number, so it still fits the form's sixteen boxes.

### Encryption at rest
**Meaning:** Encrypting stored data so files and disks are unreadable without keys. It is baseline hygiene, not a substitute for access control.
**Usage:** "Encryption at rest covers lost disks; row-level access control covers curious insiders."
**Related:** Encryption in transit, Key management, Access control
**Plain:** Stored information is scrambled so files and disks can't be read without the right key. It is a basic safeguard, but it doesn't replace controlling who may look.
**Simple:** A stolen laptop shows only gibberish without the password, but a coworker who logs in can still read everything.

### Encryption in transit (TLS)
**Meaning:** Encrypting data while it moves over networks, normally via TLS. It protects against network observers, not against the endpoints.
**Usage:** "Encryption in transit is on everywhere; the gap was plaintext inside the service."
**Related:** TLS, Encryption at rest, Key management
**Plain:** Information is scrambled while it travels across a network, usually with TLS (the standard secure-connection method). It stops eavesdroppers along the way, not the computers at either end.
**Simple:** Your message travels in a locked box from your phone to the server. Someone on the café wifi sees only the box.

### Key management (KMS)
**Meaning:** The generation, storage, rotation and revocation of cryptographic keys, usually via a dedicated key-management service. Weak key handling voids encryption entirely.
**Usage:** "Rotate keys in the KMS quarterly and per-tenant keys for regulated tenants."
**Related:** Encryption at rest, Envelope encryption, Access control
**Plain:** Creating, storing, replacing and cancelling the secret keys that lock and unlock scrambled information, usually with a dedicated key service. If keys are handled carelessly, the scrambling protects nothing.
**Simple:** A hotel makes new room key cards, keeps spares in a safe, swaps codes regularly and cancels lost cards right away.

### Envelope encryption
**Meaning:** Encrypting data with a data key, then encrypting that key with a master key held in a KMS. It makes rotation cheap and per-object keys practical.
**Usage:** "Envelope encryption means rotating the master key re-wraps thousands of data keys instantly."
**Related:** Key management, Encryption at rest, KMS
**Plain:** Information is scrambled with its own key, then that key is scrambled with a main key kept in a key service. Changing the main key is cheap, and every item can have its own key.
**Simple:** Each diary has its own small key. All small keys sit in one box with a master lock, so you only change one lock.

### Access control (authorization)
**Meaning:** Rules determining which identities may read, write or administer which data. Least-privilege access control is the default posture.
**Usage:** "Tighten access control so analysts see aggregates, not row-level PII."
**Related:** Least privilege, RBAC, ABAC
**Plain:** Rules deciding who may read, change or manage which information. The usual starting point is giving people only the access they truly need.
**Simple:** At a school, students open their own lockers, teachers open the classroom cupboard, and only the caretaker holds every key.

### Role-based access control (RBAC)
**Meaning:** Permissions assigned to roles, with users inheriting them by membership. It is the common default for table- and system-level authorization.
**Usage:** "RBAC grants the support role read access to tickets, nothing more."
**Related:** Access control, ABAC, Least privilege
**Plain:** Permissions are given to roles, like support or admin, and people get them by being assigned that role. It is the common default for deciding who can access what.
**Simple:** In a game server, anyone given the moderator badge can mute players; regular members can't, until they're given the badge.

### Attribute-based access control (ABAC)
**Meaning:** Access decisions computed from attributes of user, resource and context, such as region or clearance. It expresses fine-grained policies RBAC cannot.
**Usage:** "ABAC lets EU data stay readable only by EU-tagged identities."
**Related:** RBAC, Policy engine, Data residency
**Plain:** Access is decided by checking details about the person, the information and the situation, such as region or clearance level. It allows finer rules than roles alone.
**Simple:** A door opens only for staff whose badge says Europe, during work hours, for rooms tagged Europe.

### Column-level security (column masking)
**Meaning:** Restricting or masking specific columns per viewer, such as hiding SSNs while showing names. It is the granularity where PII protection actually happens.
**Usage:** "Column masking shows support the last four digits only."
**Related:** Dynamic masking, RBAC, PII
**Plain:** Specific columns in a table are hidden or partly covered depending on who is looking, like hiding ID numbers while showing names. This is where personal details get protected in practice.
**Simple:** Support staff see your name and only the last four digits of your card; the rest shows as stars.

### Dynamic data masking
**Meaning:** Masking sensitive values at query time based on the viewer's role, while stored data stays whole. It avoids proliferating masked copies.
**Usage:** "Dynamic masking applies at read time: one table, different views per role."
**Related:** Column-level security, Pseudonymization, Access control
**Plain:** Sensitive values are covered up at the moment someone looks, based on their role, while the stored information stays complete. No separate covered-up copies are needed.
**Simple:** One contact list: a manager sees full phone numbers, while an intern opening the same list sees only the first three digits.

### Row-level security (RLS)
**Meaning:** Database policies filtering rows per viewer, implementing tenant or region isolation in queries. It is a hard requirement for multi-tenant data.
**Usage:** "Row-level security makes cross-tenant leakage impossible at the query layer."
**Related:** ABAC, Multi-tenancy, Access control
**Plain:** Database rules that show each viewer only the rows they're allowed to see, for example only their own company's records. Apps shared by many customers need this to keep them apart.
**Simple:** Two shops use the same booking app. Each shop sees only its own customers' bookings, never the other shop's.

### Data residency (data localization)
**Meaning:** Requirements that data be stored and processed within a specific jurisdiction. Residency shapes region selection for storage, compute and backups.
**Usage:** "Data residency pins EU health data to EU regions, backups included."
**Related:** ABAC, Sovereign cloud, Compliance
**Plain:** Rules that information must be stored and handled inside a particular country or region. This decides where storage, computers and backup copies can be located.
**Simple:** A European clinic's records must stay on computers in Europe, so even the backup copies can't be kept in another country.

### Cross-border transfer (data transfer mechanism)
**Meaning:** Moving personal data between jurisdictions under a legal mechanism such as adequacy decisions or standard contracts. Transfers are regulated events, not plumbing.
**Usage:** "Document the cross-border transfer basis before replicating the EU table to the US."
**Related:** Data residency, SCCs, Governance
**Plain:** Moving personal information from one country's legal area to another under an approved legal arrangement, such as an official approval or a standard contract. Each move is a regulated event.
**Simple:** Before a German shop copies customer lists to a US office computer, its lawyers sign an approved agreement covering that move.

### Data inventory (record of processing activities, RoPA)
**Meaning:** The register of where personal data lives, why it is processed, its lawful basis and retention. It is the map every DSR and audit starts from.
**Usage:** "The data inventory lists 43 systems holding user data: three were surprises."
**Related:** Data subject rights, Governance, Lineage
**Plain:** A list of where a company keeps personal information, why it uses it, its legal reason and how long it keeps it. Every request or check starts from this map.
**Simple:** A company's spreadsheet shows: emails in the newsletter tool for updates, kept two years; addresses in shipping, kept one year.

### Data classification (data sensitivity labeling)
**Meaning:** Labeling data by sensitivity level (public, internal, confidential, restricted) to drive controls. Classification decides encryption, access and sharing rules.
**Usage:** "Auto-classify new columns so restricts inherit controls on day one."
**Related:** Sensitive data, Access control, Governance
**Plain:** Labelling information by how sensitive it is, such as public, internal, confidential or restricted. The label decides how it is locked, who can see it and whether it can be shared.
**Simple:** A school stamps the lunch menu public, staff rotas internal, and student health notes restricted, each with its own cabinet.

### Data governance (model/data governance)
**Meaning:** The policies, ownership and accountability structures deciding how data and models are created, used and retired. It is decision rights, not tooling.
**Usage:** "Data governance names an owner per dataset; orphaned tables get deleted."
**Related:** Data steward, Model registry, Policy
**Plain:** The rules, owners and responsibilities that decide how information and AI models are created, used and retired. It is about who decides, not about which tools are used.
**Simple:** Every shared folder at a club has a named person in charge; folders nobody claims get cleared out.

### Data steward (data owner)
**Meaning:** The accountable person for a dataset's quality, access and lifecycle. Stewardship is the human layer governance assigns to every dataset.
**Usage:** "Every table needs a data steward before prod, or it does not ship."
**Related:** Data governance, Data catalog, Retention
**Plain:** The person responsible for a set of information: its quality, who may use it and when it is retired. Governance gives every dataset such a person.
**Simple:** One volunteer looks after the club's member list, fixes mistakes, decides who may view it and deletes old entries.

### Model governance
**Meaning:** Oversight of models across their lifecycle (approval, validation, monitoring, retirement) with accountable owners. Regulated industries treat models like financial instruments.
**Usage:** "Model governance gates release on validation sign-off from risk."
**Related:** Model card, Model registry, Validation
**Plain:** Oversight of AI models through their whole life: approval, testing, monitoring and retirement, each with a responsible owner. Tightly regulated industries handle models with the care they give money products.
**Simple:** A bank's new loan scoring program can't go live until a separate team signs off, and someone checks it monthly afterwards.

### Model registry
**Meaning:** The governed catalog of model versions with owners, metrics, approvals and deployment states. It makes 'which model is live' an auditable fact.
**Usage:** "Promote through the model registry: no side-channel deploys."
**Related:** Model governance, Versioning, Model card
**Plain:** A managed catalogue of AI model versions, listing owners, test scores, approvals and which version is running. It makes it provable which model is live.
**Simple:** Like a library catalogue for a photo app's sorting programs: each version, who made it, its scores, and a tag showing which one is live.

### Auditing (audit log, access audit)
**Meaning:** Immutable records of who accessed or changed data and models, retained for investigation and compliance. Audit trails turn disputes into lookups.
**Usage:** "Audit logs caught the analyst querying a restricted table at midnight."
**Related:** Governance, Tamper-evident log, Compliance
**Plain:** Records that can't be altered showing who viewed or changed information and models, kept for investigations and legal checks. Disputes become a matter of looking it up.
**Simple:** A building's door log shows every badge swipe. When a file goes missing, staff check who entered the room that night.

### Compliance (regulatory compliance)
**Meaning:** Meeting legal and standards obligations (GDPR, HIPAA, PCI DSS, SOC 2 and sector rules) with evidence. Compliance is demonstrated, not asserted.
**Usage:** "Compliance wants the evidence pack, not a slide saying we are compliant."
**Related:** Audit, Governance, Data inventory
**Plain:** Meeting legal and industry rules about information, such as privacy and payment security rules, and being able to prove it. Showing evidence matters, not just saying so.
**Simple:** A restaurant passes its hygiene inspection by showing fridge temperature logs, not by telling the inspector it's clean.

### GDPR (General Data Protection Regulation)
**Meaning:** The EU's comprehensive privacy regulation governing personal-data processing, with records, rights and breach duties. Its concepts (controller, processor, lawful basis) shape global practice.
**Usage:** "GDPR gave us the 72-hour breach clock and the DSR deadlines."
**Related:** Personal data, Data subject rights, Controller/processor
**Plain:** The European Union's broad privacy law covering how personal information is used, with record keeping, people's rights and duties after leaks. Its ideas shape privacy practice worldwide.
**Simple:** A European shopper asks an online store for all data about them, and the store must reply within the legal deadline.

### Controller vs processor
**Meaning:** The controller decides why and how personal data is processed; the processor acts on the controller's instructions. Contracts and liability follow the roles.
**Usage:** "We are the controller for product data and a processor for enterprise tenants."
**Related:** GDPR, DPA, Governance
**Plain:** The controller decides why and how personal information is used; the processor only handles it following the controller's instructions. Contracts and legal responsibility follow these roles.
**Simple:** A gym decides to email its members; a mailing company sends the emails exactly as the gym tells it to.

### Data processing agreement (DPA)
**Meaning:** The contract between controller and processor binding the processor to instructions, security and deletion duties. No DPA, no lawful vendor processing.
**Usage:** "Sign the DPA before the vendor touches a single production row."
**Related:** Controller vs processor, Vendor risk, Compliance
**Plain:** The contract where a company handling information for another promises to follow its instructions, protect the information and delete it when asked. Without one, using that vendor isn't lawful.
**Simple:** A school signs papers with a photo company: use pupils' pictures only for class photos, keep them locked up, delete them afterwards.

### HIPAA (Health Insurance Portability and Accountability Act)
**Meaning:** The US law governing protected health information, imposing safeguards, minimum-necessary access and breach notification. Its controls shape health-data systems everywhere.
**Usage:** "HIPAA's minimum-necessary rule decides who sees which fields."
**Related:** PHI, Minimum necessary, BAA
**Plain:** A US law protecting health information that identifies people. It requires safeguards, limits access to only what's necessary and demands notice after leaks.
**Simple:** A US hospital receptionist can see appointment times but not test results, because the job doesn't need them.

### Protected health information (PHI)
**Meaning:** Individually identifiable health information under HIPAA, tied to care, payment or the person. PHI triggers the strictest handling tier in health systems.
**Usage:** "Keep PHI out of the general lake: it lives in the HIPAA boundary."
**Related:** HIPAA, Sensitive data, De-identification
**Plain:** Health information under the US health privacy law that can be tied to a specific person, linked to their care, payments or identity. It gets the strictest handling in health systems.
**Simple:** A lab result showing your name and blood test is kept in a locked area, away from the hospital's general files.

### Business associate agreement (BAA)
**Meaning:** The contract a HIPAA covered entity requires from vendors handling PHI. It allocates safeguards and breach duties between the parties.
**Usage:** "No BAA, no PHI: that is the whole vendor review in one line."
**Related:** HIPAA, DPA, Vendor risk
**Plain:** A contract a US healthcare provider requires from any vendor handling patients' protected health information. It splits responsibility for safeguards and for reporting leaks.
**Simple:** Before a billing company may see a clinic's patient records, it must sign a promise to protect them and report any leak.

### PCI DSS (Payment Card Industry Data Security Standard)
**Meaning:** The standard securing cardholder data, enforced by card brands through acquirers. Scope reduction via tokenization is the main engineering strategy.
**Usage:** "Tokenization shrank our PCI DSS scope to two services."
**Related:** Tokenization, Cardholder data, Compliance
**Plain:** The security rulebook for protecting payment card information, enforced by the card companies. Swapping card numbers for stand-in codes, so fewer systems touch them, is the main approach.
**Simple:** An online shop lets a payment service handle card numbers, so its own website never stores one and has fewer checks to pass.

### Cardholder data (CHD)
**Meaning:** Payment card numbers and related sensitive authentication data regulated by PCI DSS. It must never be stored after authorization (sensitive auth data) and is minimized otherwise.
**Usage:** "Cardholder data never touches the analytics cluster: tokenized at checkout."
**Related:** PCI DSS, Tokenization, Sensitive data
**Plain:** Payment card numbers and related details covered by the card security rules. Certain secret checking details must never be kept after a payment is approved, and the rest is kept to a minimum.
**Simple:** After you pay, the shop's receipt shows only the last four card digits; the three-digit security code is never saved.

### SOC 2
**Meaning:** An auditing framework attesting to controls over security, availability, confidentiality and processing integrity. Its reports are the enterprise trust document.
**Usage:** "Enterprise prospects ask for the SOC 2 report before the pilot."
**Related:** Compliance, Audit, Controls
**Plain:** An outside audit confirming a company's safeguards for security, availability, confidentiality and correct processing. The resulting report is what big business customers ask for to trust a supplier.
**Simple:** Before a hospital signs up for a scheduling app, it asks for the independent auditor's report on how the app protects data.

### CCPA/CPRA (California Consumer Privacy Act)
**Meaning:** California's consumer-privacy law granting access, deletion, correction and opt-out-of-sale rights, strengthened by the CPRA. Its thresholds and definitions differ from GDPR.
**Usage:** "CCPA's opt-out-of-sale right forced a do-not-sell flag through the ad pipeline."
**Related:** Data subject rights, Opt-out, Personal data
**Plain:** California's consumer privacy law giving people rights to see, delete and correct their information and to stop it being sold, later strengthened. Its details differ from Europe's privacy law.
**Simple:** A Californian taps a do-not-sell-my-info link on a shopping site, and the site stops passing their details to advertisers.

### Data breach (breach notification)
**Meaning:** Unauthorized acquisition or disclosure of data, triggering legal notification duties on regulatory clocks (72 hours under GDPR). Response speed and evidence decide penalties.
**Usage:** "The breach clock starts at discovery: get forensics moving immediately."
**Related:** Incident response, GDPR, Audit
**Plain:** Information is taken or revealed without permission, which starts legal clocks to notify regulators and people, such as 72 hours in Europe. How fast and well a company responds affects penalties.
**Simple:** A store learns its customer list leaked on Monday and must tell the regulator by Thursday, explaining what happened.

### Incident response (privacy incident)
**Meaning:** The coordinated process to contain, investigate and notify around a security or privacy incident. It is rehearsed before it is needed or it is improvised badly.
**Usage:** "Incident response runbook names legal before engineering, deliberately."
**Related:** Data breach, Governance, Communication plan
**Plain:** The planned process for containing, investigating and reporting a security or privacy problem. It must be practised beforehand, or it gets made up badly in the moment.
**Simple:** Like a school fire drill: everyone knows who calls whom and where to go, so the real alarm doesn't cause chaos.

### Machine unlearning (unlearning)
**Meaning:** Removing a specific training example's influence from a trained model without full retraining. Exact unlearning usually means retraining; approximate methods trade guarantees for cost.
**Usage:** "Machine unlearning after a deletion request is why we shard training by user."
**Related:** Right to erasure, Federated learning, Sharded training
**Plain:** Removing the effect of particular training examples from an already trained AI model without training it all again. Exact removal usually means retraining; faster methods give weaker guarantees.
**Simple:** A photo app learned from your pictures. After you ask, it's adjusted so it behaves as if it never saw them.

### Sharded training (SISA training)
**Meaning:** Training on isolated shards so a deletion request only forces retraining the shard containing that record. It makes exact unlearning affordable.
**Usage:** "Sharded training by user makes the erasure request a one-shard retrain."
**Related:** Machine unlearning, Right to erasure, Retraining
**Plain:** Training separate pieces of an AI model on separate slices of the information, so deleting one record only means retraining the slice that held it. This makes exact removal affordable.
**Simple:** A quiz team splits study cards into ten piles, each studied by one member. Removing one card means only that member restudies.

### Synthetic data (privacy-preserving synthetic data)
**Meaning:** Artificially generated data mimicking real distributions without copying real individuals. Done well it enables sharing; done naively it memorizes and leaks.
**Usage:** "Privacy-preserving synthetic data lets partners develop against realistic shapes."
**Related:** Anonymization, Differential privacy, Data sharing
**Plain:** Made-up information that copies the overall patterns of real information without copying real people. Done well, it can be shared safely; done carelessly, it can copy and leak real records.
**Simple:** A game studio makes fake player profiles with realistic ages and play times, so partners can test without seeing real players.

### Privacy-enhancing technologies (PETs)
**Meaning:** The umbrella for techniques such as differential privacy, federated learning, secure enclaves and homomorphic encryption. PETs are how analytics survives privacy constraints.
**Usage:** "The PETs roadmap sequences DP first, federated learning second."
**Related:** Differential privacy, Federated learning, Secure enclave
**Plain:** The family of methods that let people analyse information while protecting privacy, such as adding noise, training on devices, secure hardware areas and computing on scrambled data.
**Simple:** A toolbox for a class survey: add fuzz to answers, keep answers on each phone, or count them inside a sealed box.

### Confidential computing (trusted execution environment, TEE)
**Meaning:** Hardware-isolated compute that processes encrypted data inside a secure enclave, including in-use encryption. It enables joint computation on data nobody can inspect.
**Usage:** "Confidential computing runs the joint model inside a TEE neither party can peer into."
**Related:** Encryption in use, Secure aggregation, Trusted execution
**Plain:** Special hardware creates a sealed area where information is processed while kept hidden, even during use. Several parties can compute on combined information that none of them can look inside.
**Simple:** Two bakeries put their secret recipes into a sealed machine that reports which sells better, without either bakery seeing the other's recipe.

### Homomorphic encryption (HE)
**Meaning:** Encryption permitting computation directly on ciphertexts, with results decryptable by the key holder. It is powerful and still orders of magnitude slower than plaintext.
**Usage:** "Homomorphic encryption scored the records ten thousand times slower: fine for batch, dead for interactive."
**Related:** PETs, Confidential computing, Secure aggregation
**Plain:** Encryption (scrambling with a key) that still allows calculations on the scrambled values; only the key holder can unlock the result. It works, but is far slower than normal computing.
**Simple:** You send a locked box of numbers to a helper who adds them without opening it. Only your key opens the answer.

### Data clean room
**Meaning:** A controlled environment where parties compute jointly on data without exposing raw records to each other. Advertising and retail measurement standardized on clean rooms.
**Usage:** "The data clean room joins campaign and sales data without either side seeing rows."
**Related:** PETs, Confidential computing, Privacy
**Plain:** A controlled space where companies combine their information to calculate shared results without showing each other the raw records. Advertising and retail commonly use them to measure results.
**Simple:** A cereal brand and a supermarket learn how many ad viewers bought cereal, but neither sees the other's customer list.

### Purpose-bound access (purpose-based access control)
**Meaning:** Access granted only for a declared purpose, checked against the requester's stated intent. It operationalizes purpose limitation in the access layer.
**Usage:** "Purpose-bound access blocks the support export from the marketing query."
**Related:** Purpose limitation, ABAC, Access control
**Plain:** Access is granted only for a stated reason, and requests are checked against that reason. It puts the rule of using data only for its purpose into the access system.
**Simple:** A support worker can open your order to fix a refund, but opening it for an ad campaign is blocked.

### Privacy by design (privacy engineering)
**Meaning:** Building privacy protections into architecture from the start (minimization, defaults, encryption, deletion) rather than bolting them on. It is the engineering discipline behind the regulations.
**Usage:** "Privacy by design means the deletion path is designed before the collection path."
**Related:** Data minimization, Governance, Secure by design
**Plain:** Building privacy protections in from the start, such as collecting less, safe default settings, scrambling and a way to delete, instead of adding them later.
**Simple:** A new journaling app is planned with a delete-everything button and private-by-default entries before anyone writes the first screen.

### Privacy impact assessment (DPIA)
**Meaning:** A structured assessment of privacy risks for a processing activity, required for high-risk processing under GDPR. It forces risks and mitigations onto paper before launch.
**Usage:** "The DPIA flagged the vector index retention before the launch review."
**Related:** Governance, Risk assessment, Compliance
**Plain:** A structured check of privacy risks for a planned use of personal information, required in Europe for high-risk uses. Risks and fixes get written down before launch.
**Simple:** Before a school installs face-scanning doors, staff list what could go wrong, like misused photos, and how they'll prevent it.

### Third-party risk (vendor risk management)
**Meaning:** Assessing the privacy and security posture of vendors holding your data. A vendor's breach becomes your notification headline.
**Usage:** "Third-party risk review blocked the analytics vendor on its subprocessors."
**Related:** DPA, BAA, Compliance
**Plain:** Checking how well outside suppliers protect your information before and while they hold it. If a supplier leaks your customers' information, the damage lands on you.
**Simple:** Before letting a delivery company see customer addresses, a shop asks how they store them and who else can reach them.

### Subprocessor
**Meaning:** A vendor engaged by your processor that also handles personal data, such as a cloud host. They must be disclosed and objectable under most DPAs.
**Usage:** "Publish the subprocessor list: customers get 30 days to object."
**Related:** Processor, DPA, Third-party risk
**Plain:** A company hired by your vendor that also handles personal information, such as a cloud hosting company. Most contracts require it to be listed so customers can object.
**Simple:** Your email service stores mail on another company's computers, and its website lists that company so you can object.

### Data subject verification (identity proofing for DSRs)
**Meaning:** Confirming a requester is who they claim before fulfilling data rights requests. Weak verification turns DSRs into an exfiltration channel.
**Usage:** "Verify identity before the DSAR export leaves: the inbox alone is not proof."
**Related:** Data subject rights, Right of access, Fraud prevention
**Plain:** Confirming that the person making a request about their information really is that person before acting on it. Weak checks let strangers trick a company into handing over someone's information.
**Simple:** Someone emails asking for your account history. The app first asks for a code sent to your phone before sending anything.

### Training-data provenance (data provenance for models)
**Meaning:** Records of what data, from where, under what rights, trained a model. Provenance answers both licence audits and deletion requests years later.
**Usage:** "Training-data provenance lists every corpus with its licence and consent basis."
**Related:** Dataset datasheet, Right to erasure, Governance
**Plain:** Records of which information trained an AI model, where it came from and under what permissions. These records answer licence checks and deletion requests years later.
**Simple:** A recipe app keeps a list of every cookbook its AI model learned from, with each book's permission note.

### Licence compliance for data (data licensing)
**Meaning:** Honoring the terms (attribution, non-commercial, no-derivatives) attached to datasets and scraped content. Violations surface as takedowns and retraining bills.
**Usage:** "Licence compliance flagged two corpora that forbid commercial training."
**Related:** Provenance, Copyright, Model card
**Plain:** Following the conditions attached to datasets and collected web content, such as giving credit, non-commercial use only or no modified versions. Breaking them leads to removal demands and costly retraining.
**Simple:** A photo set says free for school projects only. A company uses it in a paid app and must remove it and redo the work.

### Copyright and training data (text and data mining exceptions)
**Meaning:** The contested legal ground of training on copyrighted works, varying by jurisdiction's text-and-data-mining rules and opt-outs. Engineers feel it as dataset eligibility, not doctrine.
**Usage:** "Copyright review removed the news archive our crawler had ingested."
**Related:** Data licensing, Provenance, Governance
**Plain:** The disputed legal question of training AI models on copyrighted works, which differs by country's rules and owners' opt-out choices. For builders, it decides which material may be used.
**Simple:** A team removes a newspaper's articles from its AI model's study pile because the newspaper said no to such use.

### AI Act / model regulation (EU AI Act risk tiers)
**Meaning:** The EU's risk-based AI law, with banned uses, heavy duties for high-risk systems and transparency rules for others. Bans have applied since February 2025, rules for general-purpose models since August 2025 and most transparency duties since August 2026. High-risk duties were postponed to December 2027 and, for AI in regulated products, August 2028.
**Usage:** "Our hiring tool is high-risk under the AI Act, so the documentation must be ready by December 2027."
**Related:** Model governance, Compliance, System card
**Plain:** The European Union's law that sorts AI uses by risk, from banned to barely regulated. It takes effect in steps, and the strictest duties start in late 2027.
**Simple:** A chat helper for recipes gets light rules, while an AI model that ranks job applicants needs heavy paperwork and human checks.

### High-risk AI system (regulated use case)
**Meaning:** An AI application in a regulated domain (hiring, credit, health, education access) carrying strict documentation, oversight and accuracy duties. Classification follows the use case, not the model.
**Usage:** "Screening CVs makes it a high-risk AI system, whatever the model card says."
**Related:** AI Act, Model governance, Bias evaluation
**Plain:** An AI use in a sensitive area like hiring, lending, health or school admissions, which brings strict duties for records, human oversight and accuracy. The use decides this, not the model itself.
**Simple:** The same AI model that sorts holiday photos becomes high-risk once a company uses it to filter job applications.

### Human oversight (meaningful human control)
**Meaning:** The requirement that a competent human can intervene in or override automated decisions, with authority and information to do so. Rubber-stamp approval does not qualify.
**Usage:** "Human oversight means the reviewer sees the evidence, not just an approve button."
**Related:** Human-in-the-loop, High-risk AI system, Approval gate
**Plain:** A capable person must be able to step in and override an automated decision, with the authority and information to do so. Clicking approve without real review doesn't count.
**Simple:** A loan app suggests rejecting someone, and a staff member reviews the full application and decides to approve it instead.

### Explainability duty (right to explanation)
**Meaning:** Obligations to explain automated decisions affecting people, explaining main factors in understandable terms. It constrains black-box rejection in regulated decisions.
**Usage:** "The explainability duty means the credit model ships with reason codes."
**Related:** Interpretability, SHAP, High-risk AI system
**Plain:** Duties to explain automated decisions about people, giving the main reasons in understandable words. It limits unexplained rejections in regulated decisions.
**Simple:** A bank app declines a loan and lists why: income too low for the amount, and two late payments last year.

### Model risk management (MRM)
**Meaning:** The banking-origin discipline of inventorying, validating and monitoring models proportional to their risk. It is the template regulators reuse for AI governance.
**Usage:** "Model risk management requires independent validation before the lending model ships."
**Related:** Model governance, Validation, Model registry
**Plain:** A practice from banking of listing, testing and watching models with care matched to how much harm they could cause. Regulators reuse it as a template for overseeing AI.
**Simple:** A bank keeps a list of every scoring program, testing its loan-approval one most carefully because mistakes there cost most.

### Independent validation (second-line validation)
**Meaning:** Review of a model by a team independent of its builders, checking data, metrics and limitations. Separation of duties is the point.
**Usage:** "Independent validation redid the evals from raw data and found the leakage."
**Related:** Model risk management, Evaluation, Governance
**Plain:** A team separate from the builders reviews a model, checking its data, scores and weaknesses. Keeping the reviewers separate is the whole point.
**Simple:** A student's maths homework is checked by a different teacher, who redoes the sums and finds an answer copied from the key.

### Data protection officer (DPO)
**Meaning:** The accountable privacy role advising on and monitoring compliance, independent of delivery pressure. Mandatory under GDPR for many controllers.
**Usage:** "The data protection officer vetoed the retention plan on day one."
**Related:** Governance, GDPR, Privacy by design
**Plain:** A person responsible for advising on and monitoring privacy rules, independent of pressure to ship quickly. Europe's privacy law requires many organizations to have one.
**Simple:** A company's privacy officer stops a plan to keep customer recordings forever, even though the product team wanted it.

### Privacy review (launch review)
**Meaning:** The gate where privacy, legal and security examine a feature's data handling before release. Findings block launch until mitigated or accepted.
**Usage:** "Privacy review is last in the launch checklist for a reason."
**Related:** Launch gate, DPIA, Governance
**Plain:** A checkpoint where privacy, legal and security staff examine how a new feature handles information before release. Problems block launch until fixed or formally accepted.
**Simple:** A new location-sharing feature waits until reviewers confirm it's off by default and location history is deleted after a week.

### shadow AI
**Meaning:** The use of AI tools at work without the knowledge or approval of the organisation, for example pasting customer data into a private chatbot account. Bans alone rarely work; approved tools and clear rules do more.
**Usage:** "Half the team uses personal accounts, so shadow AI is our real data risk."
**Related:** data processing agreement, zero data retention, AI literacy
**Plain:** Staff use AI tools at work that nobody has checked or allowed.
**Simple:** Taking confidential papers to the copy shop because the office copier is locked.

### zero data retention (ZDR)
**Meaning:** An agreement with an AI provider that prompts and outputs are not stored after the request has been processed. It is usually contractual, may exclude certain features and is different from a promise not to train on the data.
**Usage:** "Check whether the batch endpoint is covered, zero data retention often excludes features that store data."
**Related:** data retention, data processing agreement, LLM API, training-data provenance
**Plain:** The AI company promises not to keep what you send it.
**Simple:** A translator who shreds the letter once the translation is handed over.

### AI literacy (AI literacy duty)
**Meaning:** The knowledge people need to use AI systems sensibly, including limits and risks. The EU AI Act has addressed it since February 2025 for organisations that provide or deploy AI; the 2026 amendments softened the wording to supporting its development.
**Usage:** "The onboarding covers AI literacy: what the tool may be used for and when to check its output."
**Related:** AI Act / model regulation, shadow AI, automation bias, human oversight
**Plain:** Knowing enough about AI to use it sensibly and spot its mistakes.
**Simple:** You do not need to be a mechanic to drive, but you should know what the brake does.

### NIST AI RMF and ISO/IEC 42001 (AI governance frameworks)
**Meaning:** Two reference points for managing AI risk. The NIST AI Risk Management Framework is voluntary US guidance built on the functions govern, map, measure and manage. ISO/IEC 42001 is an international standard for an AI management system that can be certified.
**Usage:** "The customer asks for ISO 42001, so our NIST AI RMF mapping is a good start but no certificate."
**Related:** model governance, AI Act / model regulation, model risk management, SOC 2
**Plain:** Two guides for handling the risks of AI. One is advice, the other can earn you a certificate.
**Simple:** A healthy-eating guide versus an inspected kitchen with a certificate on the wall.

### AI bill of materials (AIBOM, ML-BOM)
**Meaning:** A machine-readable inventory of what an AI system is made of, such as models, datasets, versions, licences and dependencies. It extends the software bill of materials so that affected systems can be found when a component turns out to be a problem.
**Usage:** "Add the base model and its licence to the AIBOM before release."
**Related:** SBOM, model card, training-data provenance, supply chain attack
**Plain:** A list of every ingredient in an AI product.
**Simple:** The ingredients label that tells you which jars to recall when one spice was bad.

### privacy
**Meaning:** People's ability to control what information about them is collected, used and shared. In data and AI work it shapes what may be gathered, trained on, prompted with or logged, and for how long.
**Usage:** "Before we log full prompts, check what that does to user privacy."
**Related:** personal data (PII), data minimization, consent, anonymization
**Plain:** Your right to decide who learns things about you and what they do with them.
**Simple:** Telling your doctor about a problem doesn't mean your boss or an advertiser gets to hear it.

### privacy policy (privacy notice)
**Meaning:** A public statement of what personal data an organization collects, why, on what legal basis, who receives it, how long it is kept and what rights people have. Training models or sending data to AI vendors may need to appear in it.
**Usage:** "The privacy notice doesn't mention model training, legal has to update it first."
**Related:** consent management platform (CMP), legitimate interest, transparency obligation (AI disclosure duty)
**Plain:** The page that tells you what a company does with information about you.
**Simple:** A notice at a building entrance saying cameras record, why, and how long the footage is kept.

### cookie consent (consent banner)
**Meaning:** Asking visitors before a site stores or reads cookies and similar data that aren't strictly necessary, such as for analytics or advertising. It also decides which tracking data may flow into your warehouse and models.
**Usage:** "Conversion data dropped because the consent banner now blocks analytics until people accept."
**Related:** consent management platform (CMP), tracking pixel, GDPR
**Plain:** The pop-up asking whether a website may save small files that track what you do.
**Simple:** A shop assistant asks before noting down which shelves you look at, and doesn't if you say no.

### consent management platform (CMP)
**Meaning:** Software that shows consent choices, records who agreed to what and when, and passes those signals to tags, analytics and data pipelines so they act accordingly.
**Usage:** "Join on the CMP's consent flag before adding anyone to the training table."
**Related:** cookie consent (consent banner), purpose limitation, audit log
**Plain:** A tool that remembers what each person agreed to and tells other systems.
**Simple:** A guest list with notes: this person is fine with photos, that one isn't, and the photographer checks it.

### legitimate interest
**Meaning:** A legal basis under the GDPR for processing personal data when an organization's real need is not overridden by the person's rights and expectations. It requires a documented balancing test, and people can object.
**Usage:** "If we rely on legitimate interest for fraud scoring, write up the balancing test."
**Related:** GDPR, consent, data protection impact assessment (DPIA)
**Plain:** A lawful reason to use personal data without asking, if the need is fair and doesn't harm people's rights too much.
**Simple:** A shop may use cameras against theft, but not point one into the changing room.

### profiling (automated decision-making)
**Meaning:** Automatically analyzing personal data to evaluate or predict things about a person, such as credit risk or interests. The GDPR limits decisions based solely on automated processing that have legal or similarly significant effects.
**Usage:** "The model only ranks applicants, but if nobody really reviews it, it's an automated decision."
**Related:** GDPR, human-in-the-loop, algorithmic fairness, data protection impact assessment (DPIA)
**Plain:** A computer judges what kind of person you are from your data, and sometimes decides things about you.
**Simple:** An app looks at your spending and decides on its own that you don't get the loan.

### biometric data
**Meaning:** Data from measuring physical or behavioral traits, such as face, voice or fingerprint. Under the GDPR, biometric data used to identify someone uniquely is a special category with stricter conditions, and some other laws require explicit written consent.
**Usage:** "Storing voice prints counts as biometric data, so we need a separate consent step."
**Related:** personal data (PII), GDPR, face recognition, likeness rights (voice and face consent)
**Plain:** Information from your body, such as your face or fingerprint, that can identify you and is protected more strictly.
**Simple:** You can change a stolen password, but you can't get a new fingerprint.

### children's data (COPPA)
**Meaning:** Personal data of minors, which gets extra legal protection. In the US, COPPA requires verifiable parental consent before online services collect data from children under 13, and other laws set their own age limits and duties.
**Usage:** "If the app is aimed at kids, COPPA applies before a single event gets logged."
**Related:** consent, GDPR, data minimization, age verification
**Plain:** Information about children is protected more strongly, and often a parent must agree first.
**Simple:** Like a school trip: the child wants to go, but a parent has to sign the slip.

### linkage attack
**Meaning:** Re-identifying people by matching a dataset without names against other data that shares attributes such as birth date, ZIP code and sex. Reducing detail, aggregating and differential privacy lower the risk.
**Usage:** "Dropping names isn't enough, a linkage attack can use ZIP code and birth date."
**Related:** anonymization, k-anonymity, differential privacy, pseudonymization
**Plain:** Finding out who someone is by combining separate pieces of information that seemed harmless alone.
**Simple:** "A tall left-handed nurse on Elm Street" has no name, but neighbors know exactly who that is.

### redaction (masking private text)
**Meaning:** Removing or replacing sensitive values, such as names, account numbers or keys, before text is shared, logged, labeled or sent to a model. Automatic redaction misses cases, so sample and check its output.
**Usage:** "Redact the customer numbers before the transcript goes into the prompt."
**Related:** PII detection (PII scrubbing, Presidio), pseudonymization, data minimization
**Plain:** Blacking out private details before other people or programs see a text.
**Simple:** Covering the account number with tape before showing someone your bank letter.

### PII detection (PII scrubbing, Presidio)
**Meaning:** Finding personal data in text or other data using patterns, checksums and named entity recognition, then masking or removing it. Presidio is an open-source framework from Microsoft for this. No detector catches everything.
**Usage:** "Run Presidio over the logs before they land in the training bucket."
**Related:** redaction (masking private text), named entity recognition, personal data (PII)
**Plain:** Software that searches text for things like names and phone numbers and hides them. PII means information that identifies a person.
**Simple:** Running a highlighter over a letter for every name and number, then cutting those bits out.

### training on user data (model training opt-out)
**Meaning:** Whether a vendor or product uses people's inputs, outputs or feedback to train models. Defaults differ between consumer and business plans, so check the terms, opt-out settings and retention periods.
**Usage:** "Confirm our plan excludes training on our data before anyone pastes contracts in."
**Related:** zero data retention, third-party risk (vendor risk management), privacy policy (privacy notice)
**Plain:** Whether what you type into an AI service can later be used to teach the AI, and whether you can say no.
**Simple:** Asking a print shop whether they keep copies of your documents to use as samples.

### legal hold
**Meaning:** An instruction to preserve data relevant to a dispute or investigation, suspending normal deletion schedules for it, including in logs, datasets and chat histories.
**Usage:** "Pause the retention job for those accounts, they're under legal hold."
**Related:** retention policy, audit log, data deletion in backups, right to erasure
**Plain:** An order not to delete certain records because they may be needed in a court case.
**Simple:** You usually throw out old receipts, but not the ones for the item you're arguing about.

### data deletion in backups
**Meaning:** Handling erasure requests when copies exist in backups and snapshots. Common approaches are letting backups expire on schedule, reapplying deletions after a restore or destroying a per-person encryption key.
**Usage:** "Keep a deletion list and replay it after any restore, or erased users come back."
**Related:** right to erasure, crypto-shredding, retention policy, legal hold
**Plain:** Making sure deleted information also disappears from spare copies, or at least never comes back from them.
**Simple:** You tear up a photo, but must remember not to reprint it from the old memory card.

### sovereign cloud (digital sovereignty)
**Meaning:** Cloud services set up so that data, operations and access fall under a particular jurisdiction's control, for example with local staff and operators. Offers vary, so check who can access data and which laws can still reach it.
**Usage:** "The ministry requires a sovereign cloud, EU data centers alone aren't enough."
**Related:** data residency, regional endpoint, data localization
**Plain:** An online computing service built so that one country's or region's laws and people stay in charge of it.
**Simple:** Keeping your valuables in a local vault run by local staff, not one whose owner abroad holds a spare key.

### standard contractual clauses (SCCs)
**Meaning:** Contract terms adopted by the European Commission that parties sign to transfer personal data to countries without an adequacy decision. They usually come with an assessment of the destination's laws and any extra safeguards needed.
**Usage:** "The vendor processes in a third country, so attach the SCCs to the agreement."
**Related:** GDPR, EU-US Data Privacy Framework (adequacy decision), data processing agreement (DPA)
**Plain:** Ready-made EU contract wording in which the receiver promises to protect data sent abroad.
**Simple:** A standard rental agreement: both sides sign fixed terms instead of inventing their own protections.

### EU-US Data Privacy Framework (adequacy decision)
**Meaning:** An arrangement, backed by a European Commission adequacy decision, that lets personal data go from the EU to US organizations certified under it. Earlier arrangements were struck down in court, so teams watch its legal status.
**Usage:** "Check whether the provider is certified under the framework, otherwise we need SCCs."
**Related:** standard contractual clauses (SCCs), GDPR, data residency
**Plain:** An agreement that allows data to be sent from Europe to US companies that signed up to follow certain privacy rules.
**Simple:** A trusted-traveler list: companies on it pass through the border with less paperwork, as long as the program stands.

### supervisory authority (data protection authority)
**Meaning:** An independent public body that enforces data protection law, handles complaints, investigates, issues orders and fines, and receives breach notifications.
**Usage:** "If the leak is notifiable, the supervisory authority has to hear from us within 72 hours."
**Related:** GDPR, data breach notification, privacy fine (GDPR penalty)
**Plain:** The official office that checks whether organizations treat personal data lawfully.
**Simple:** Like a food inspector, but for personal information: it visits, takes complaints and can issue penalties.

### privacy fine (GDPR penalty)
**Meaning:** A monetary penalty for breaking privacy law. Under the GDPR, the most serious violations can cost up to 20 million euros or 4 percent of worldwide annual turnover, whichever is higher, and authorities can also order processing to stop.
**Usage:** "The fine is bad, but an order to delete the training set would hurt more."
**Related:** supervisory authority (data protection authority), GDPR, data breach
**Plain:** Money an organization must pay for mishandling people's personal information.
**Simple:** A speeding ticket that grows with the company's size, and sometimes the car is taken off the road too.

### joint controllers
**Meaning:** Two or more organizations that together decide why and how personal data is processed. Under the GDPR they must set out who handles which duties, and people can exercise their rights against any of them.
**Usage:** "We both choose what the shared dataset is for, so we're probably joint controllers."
**Related:** data controller, data processor, data processing agreement (DPA), GDPR
**Plain:** Organizations that decide together what happens to personal data and share the responsibility.
**Simple:** Two neighbors who jointly put up a camera and choose where it points are both answerable for it.

### deployer vs provider (AI Act roles)
**Meaning:** Under the EU AI Act, a provider develops an AI system or model, or has it developed, and places it on the market under its own name. A deployer uses a system under its own authority. Obligations differ, and substantial changes can make you a provider.
**Usage:** "We bought the screening tool, so we're the deployer, unless we rebrand or retrain it."
**Related:** EU AI Act, high-risk AI system, general-purpose AI model (GPAI)
**Plain:** The EU rules treat the maker of an AI system and the one using it differently.
**Simple:** A carmaker must build a safe car, and a taxi firm must use it properly. Rebadge and rebuild it, and you become the maker.

### prohibited AI practices (unacceptable risk)
**Meaning:** Uses of AI that the EU AI Act bans outright, such as social scoring, harmful manipulation, untargeted scraping of face images to build recognition databases and emotion recognition at work or school, with narrow exceptions for some.
**Usage:** "Reading employees' emotions from webcam video is a prohibited practice, drop that feature."
**Related:** EU AI Act, high-risk AI system, biometric data
**Plain:** Some uses of AI are forbidden in the EU because they are considered too harmful to people's rights.
**Simple:** Like banned building materials: you may not use them at all, however carefully you plan to.

### general-purpose AI model (GPAI)
**Meaning:** The EU AI Act's term for a model that can perform a wide range of tasks and be built into many systems. Providers have documentation and copyright duties, and models with systemic risk carry more, such as evaluation and incident reporting.
**Usage:** "Our supplier offers the GPAI model, we need their documentation for our own system."
**Related:** EU AI Act, deployer vs provider (AI Act roles), technical documentation (conformity assessment), foundation model
**Plain:** An all-round AI model that can be used for many different things, with special rules for whoever makes it.
**Simple:** An engine sold to many vehicle builders: its maker must explain how it works and what it was built from.

### transparency obligation (AI disclosure duty)
**Meaning:** Legal duties, for example in the EU AI Act, to tell people when they are interacting with an AI system and to mark or disclose certain AI-generated or manipulated content such as deepfakes.
**Usage:** "The support chat has to say it's a bot at the start of the conversation."
**Related:** EU AI Act, AI-generated content label, watermarking, deepfake
**Plain:** The duty to tell people when they are dealing with a machine or looking at computer-made media.
**Simple:** A phone line that says "you are speaking with an automated assistant" before you tell it your problem.

### technical documentation (conformity assessment)
**Meaning:** The records showing how an AI system was designed, trained, tested and monitored and how it meets legal requirements. Under the EU AI Act, high-risk systems need it for conformity assessment before they reach the market.
**Usage:** "Start the technical documentation now, reconstructing the data choices later is painful."
**Related:** EU AI Act, model card, high-risk AI system, audit log
**Plain:** A thorough file proving how an AI system was built and checked, so it can be approved.
**Simple:** A house's building file with plans, materials and inspection reports that you show before anyone may move in.

### AI policy (acceptable use policy)
**Meaning:** An organization's written rules on which AI tools staff may use, what data may go into them, which uses need approval and who checks the output.
**Usage:** "The AI policy says no customer data in personal accounts, use the company workspace."
**Related:** AI inventory (use case register), responsible AI, shadow AI, trade secret leakage
**Plain:** A company's rules for what employees may and may not do with AI tools.
**Simple:** Like rules for a company car: who may drive it, what for and what must never go in the trunk.

### AI inventory (use case register)
**Meaning:** A maintained list of the AI systems and use cases in an organization, with owner, purpose, data, vendor, risk level and review status. It is the basis for governance and regulatory checks.
**Usage:** "Add the new summarizer to the AI inventory with an owner before it goes live."
**Related:** AI policy (acceptable use policy), model registry, data protection impact assessment (DPIA)
**Plain:** A list of all the places a company uses AI, who is responsible and how risky each one is.
**Simple:** The list a school keeps of every fire extinguisher, where it is and who checks it.

### indemnification (copyright shield)
**Meaning:** A contract promise by a vendor to defend or pay for certain claims, such as copyright claims over model output. It usually has conditions and exclusions, for example if safeguards were switched off or inputs infringed rights.
**Usage:** "Their copyright shield doesn't cover fine-tuned models, read the exclusions."
**Related:** third-party risk (vendor risk management), data licensing, terms of service
**Plain:** The supplier promises to cover some legal costs if someone sues over what its AI produced, under certain conditions.
**Simple:** A warranty: the maker pays if the product causes a covered problem, but not if you tampered with it.

### trade secret leakage
**Meaning:** Confidential material, such as source code, formulas or plans, leaving the organization's control, for instance by being pasted into an unapproved AI service. It can weaken legal protection, so approved tools and data loss prevention matter.
**Usage:** "Someone pasted the pricing algorithm into a public chatbot, treat it as a leak."
**Related:** AI policy (acceptable use policy), shadow AI, data loss prevention (DLP), training on user data (model training opt-out)
**Plain:** A company's secrets end up somewhere outside where it can no longer control them.
**Simple:** Discussing the secret family recipe loudly on a crowded train: you can't take it back.

### secrets vault
**Meaning:** A service that stores passwords, API keys and tokens encrypted, controls who or what may read them, logs access and supports rotation. Pipelines fetch secrets at run time instead of keeping them in code or notebooks.
**Usage:** "Take the warehouse password out of the notebook and read it from the vault."
**Related:** secret rotation, API key, least privilege, audit log
**Plain:** A locked, guarded store for passwords and keys that programs use.
**Simple:** A hotel key cabinet that only opens for authorized staff and notes who took which key.

### tamper-evident log
**Meaning:** A record designed so that later changes or deletions can be detected, for example by chaining entry hashes or writing to storage that can't be overwritten. It supports audits of who accessed data or changed a model.
**Usage:** "Send access events to the tamper-evident log so nobody can quietly edit history."
**Related:** audit log, hash chain, WORM storage, access review (recertification)
**Plain:** A diary where you can tell if someone later altered or removed a page.
**Simple:** A notebook with sewn, numbered pages: a torn-out sheet leaves an obvious gap.

### break-glass access (emergency access)
**Meaning:** A controlled way to get elevated rights, such as reading production data, during an emergency. Access is time-limited, requires a reason, raises an alert and is reviewed afterwards.
**Usage:** "The pipeline is down at night, use break-glass and file the reason."
**Related:** least privilege, access review (recertification), tamper-evident log, role-based access control (RBAC)
**Plain:** A special emergency key that gives extra access for a short time, and everyone can see it was used.
**Simple:** The fire alarm box with a glass cover: anyone can break it in an emergency, but not unnoticed.

### access review (recertification)
**Meaning:** A periodic check in which data or system owners confirm that each person and service account still needs its permissions, and remove the rest.
**Usage:** "The quarterly access review found three former contractors still able to query the warehouse."
**Related:** least privilege, role-based access control (RBAC), audit log, data owner
**Plain:** Regularly checking who can still see which data and taking away access that is no longer needed.
**Simple:** Once in a while you ask who still has a key to the flat, and collect the ones from old roommates.

### ISO 27001
**Meaning:** The international standard ISO/IEC 27001 for an information security management system: assessing risks, choosing controls and improving them. Certification by an auditor shows the process exists within a stated scope, not that nothing can go wrong.
**Usage:** "Ask the labeling vendor for their ISO 27001 certificate and check what the scope covers."
**Related:** SOC 2, third-party risk (vendor risk management), ISO/IEC 42001
**Plain:** A widely recognized standard showing that an organization manages the security of information in an organized way.
**Simple:** A hygiene certificate for a kitchen: it shows proper routines are followed and checked, not that no dish will ever go bad.

### DORA and NIS2
**Meaning:** Two EU laws on security and resilience. DORA, the Digital Operational Resilience Act, covers financial entities and their IT providers. NIS2 is a directive setting cybersecurity and incident reporting duties for essential and important sectors.
**Usage:** "The bank falls under DORA, so our data platform contract needs exit and incident clauses."
**Related:** third-party risk (vendor risk management), ISO 27001, incident reporting, GDPR
**Plain:** EU rules that require banks and other important organizations to protect their computer systems and report serious problems.
**Simple:** Like safety rules for hospitals' backup power: key services must be able to cope when something fails.

### FERPA
**Meaning:** The Family Educational Rights and Privacy Act, a US law protecting student education records at schools that receive certain federal funding. It controls disclosure and gives parents, and later adult students, access rights.
**Usage:** "Grades going into the tutoring model means FERPA, check the school's agreement first."
**Related:** children's data (COPPA), personal data (PII), data processing agreement (DPA)
**Plain:** A US law that keeps students' school records private.
**Simple:** A school can't hand your report card to a stranger just because they ask.

### LGPD and PIPL
**Meaning:** LGPD is Brazil's general data protection law and PIPL is China's Personal Information Protection Law. Both set rights and duties for handling personal data and can apply to organizations outside the country, and PIPL adds strict rules for transfers abroad.
**Usage:** "Users in Brazil and China are in the dataset, so check LGPD and PIPL before moving it."
**Related:** GDPR, data residency, standard contractual clauses (SCCs)
**Plain:** Brazil's and China's main laws about how personal information may be used.
**Simple:** Driving abroad: your car is the same, but you must follow each country's traffic rules.

### data ethics
**Meaning:** Judging whether collecting or using data is right, beyond whether it is legal: who benefits, who could be harmed, whether people would expect it and whether some groups are treated unfairly.
**Usage:** "It's legal to infer that from shopping data, but data ethics says ask whether we should."
**Related:** responsible AI, algorithmic fairness, purpose limitation, profiling (automated decision-making)
**Plain:** Asking whether using information in a certain way is fair and decent, not just allowed.
**Simple:** You may be able to hear your neighbors through the wall, but that doesn't make it right to take notes.

### responsible AI
**Meaning:** The practice of turning principles such as fairness, safety, privacy, transparency and accountability into concrete checks, owners and sign-offs across the life of an AI system.
**Usage:** "Responsible AI here means a bias test, a named owner and a rollback plan before launch."
**Related:** data ethics, AI policy (acceptable use policy), model card, human-in-the-loop
**Plain:** Building and using AI carefully, so that it is fair and safe and someone answers for it.
**Simple:** Before a new playground opens, someone tests the swings, signs the report and is responsible for repairs.
