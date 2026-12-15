# Privacy and Compliance

### Personally identifiable information (PII)
**Meaning:** Information that identifies or could identify a specific person, such as names, emails, account numbers and precise locations. Its handling is regulated and must be minimized by design.
**Usage:** "Scan the logs for PII before they get shipped to the analytics lake."
**Related:** Personal data, Data minimization, Sensitive data

### Personal data (GDPR term)
**Meaning:** In European privacy law, any information relating to an identified or identifiable person: broader than direct identifiers. Pseudonymized data usually still counts as personal data.
**Usage:** "Under GDPR, even hashed emails are personal data until proven otherwise."
**Related:** PII, Pseudonymization, Data subject rights

### Sensitive data (special category data)
**Meaning:** Personal data deserving heightened protection, such as health, biometric, political or religious information. Processing it usually needs an explicit legal basis and consent.
**Usage:** "Health notes are sensitive data: keep them out of the general feature store."
**Related:** PII, Consent, Access control

### Data minimization
**Meaning:** The principle of collecting and keeping only the data necessary for the stated purpose. It shrinks breach impact and compliance scope at once.
**Usage:** "Drop the free-text field from the form: we never use it, so stop collecting it."
**Related:** Purpose limitation, Retention, PII

### Purpose limitation
**Meaning:** The rule that data collected for one purpose may not be reused for incompatible purposes without a new legal basis. Analytics reuse of product data often violates it.
**Usage:** "Support transcripts were collected for support, not training: that is a purpose limitation problem."
**Related:** Data minimization, Consent, Governance

### Consent (lawful basis)
**Meaning:** A freely given, specific, informed permission to process personal data, one of several lawful bases under privacy law. It must be withdrawable and recorded.
**Usage:** "Record the consent timestamp with the data, or you cannot prove you had it."
**Related:** Opt-in, Withdrawal of consent, Lawful basis

### Lawful basis (legal basis for processing)
**Meaning:** The recognized justification for processing personal data: consent, contract, legitimate interest, legal obligation and others. Every processing purpose needs one named.
**Usage:** "Name the lawful basis in the data inventory before the feature ships."
**Related:** Consent, Purpose limitation, Governance

### Opt-in / opt-out
**Meaning:** Mechanisms where processing starts only after affirmative agreement (opt-in) or continues unless the person objects (opt-out). Marketing data usually requires opt-in.
**Usage:** "Default the training-data opt-in off and record every choice."
**Related:** Consent, Withdrawal of consent, Preference center

### Withdrawal of consent
**Meaning:** A data subject's act of revoking prior consent, which stops further processing on that basis. Systems must propagate it to training sets and backups schedules.
**Usage:** "Withdrawal of consent must purge the data from the next training run, not just the UI."
**Related:** Consent, Right to erasure, Data subject rights

### Data subject rights (DSR, data subject access requests)
**Meaning:** Rights individuals hold over their data: access, correction, deletion, portability, restriction and objection. Companies must answer requests within statutory deadlines.
**Usage:** "The DSR queue is why we track which tables hold a given user's rows."
**Related:** Right to erasure, Right of access, Data inventory

### Right of access (access request, DSAR)
**Meaning:** A person's right to obtain a copy of their personal data and learn how it is processed. It requires assembling data across every system that holds it.
**Usage:** "The access request took three weeks because nobody knew where the data lived."
**Related:** Data subject rights, Data inventory, Lineage

### Right to erasure (right to be forgotten)
**Meaning:** A person's right to have their personal data deleted under defined conditions. It collides with backups, logs and trained models, all of which need a plan.
**Usage:** "Erasure must cover the feature store, the vector index and the backups within 30 days."
**Related:** Data subject rights, Retention, Machine unlearning

### Right to portability (data portability)
**Meaning:** A person's right to receive their data in a structured, machine-readable format to move it elsewhere. It forces clean export paths, not screenshots.
**Usage:** "The portability export must be real JSON, not a PDF dump."
**Related:** Data subject rights, Interoperability, Export

### Data retention (retention policy, retention schedule)
**Meaning:** Rules defining how long each category of data is kept before deletion. Retention is both a privacy obligation and a storage-cost lever.
**Usage:** "The retention policy deletes raw prompts after 30 days, aggregates after a year."
**Related:** Retention (engineering), Data minimization, Lifecycle policy

### Retention schedule (deletion schedule)
**Meaning:** The per-dataset table of retention periods and deletion methods. It is the auditable answer to 'why do you still have this?'
**Usage:** "Put every table on the retention schedule or the audit finding writes itself."
**Related:** Retention policy, Data inventory, Governance

### Anonymization (anonymisation)
**Meaning:** Transforming data so a person can no longer be identified by any reasonably available means, taking it out of privacy-law scope. True anonymization must resist linkage attacks.
**Usage:** "Anonymization failed here: three quasi-identifiers re-identified everyone."
**Related:** Pseudonymization, k-anonymity, De-identification

### Pseudonymization
**Meaning:** Replacing identifiers with tokens or keys so data is still personal but not directly identifying. It protects in use but data remains regulated and reversible by the key holder.
**Usage:** "Pseudonymization with a vaulted key lets analytics link rows without exposing emails."
**Related:** Anonymization, Tokenization, Personal data

### De-identification
**Meaning:** The general process of removing or transforming identifiers to reduce re-identification risk, covering anonymization and pseudonymization techniques. Its strength is judged against motivated-attacker models.
**Usage:** "De-identification review re-ran the linkage attack before release."
**Related:** Anonymization, Pseudonymization, Re-identification risk

### k-anonymity
**Meaning:** A privacy property where every record's quasi-identifiers match at least k-1 other records. It resists simple linkage but not all inference attacks.
**Usage:** "k-anonymity at k=5 still leaked diagnoses through rare combinations."
**Related:** Anonymization, Quasi-identifier, l-diversity

### l-diversity
**Meaning:** A strengthening of k-anonymity requiring at least l well-represented sensitive values within each equivalence class. It blocks attribute-disclosure attacks k-anonymity misses.
**Usage:** "l-diversity closed the leak where every match shared the same diagnosis."
**Related:** k-anonymity, t-closeness, Anonymization

### t-closeness
**Meaning:** A privacy criterion requiring the distribution of a sensitive attribute within each group to stay close to its global distribution. It limits what membership reveals.
**Usage:** "t-closeness with a tight threshold made the release defensible."
**Related:** l-diversity, k-anonymity, Differential privacy

### Quasi-identifier
**Meaning:** An attribute that seems innocuous alone but identifies people in combination, such as ZIP code, birth date and sex. They are the attack surface of anonymization.
**Usage:** "ZIP plus birth date is a quasi-identifier pair: treat the combo as identifying."
**Related:** k-anonymity, Re-identification risk, PII

### Re-identification risk (re-identification attack)
**Meaning:** The risk that supposedly anonymous data is linked back to individuals using external data. Regulators judge anonymization by this risk, not by intent.
**Usage:** "Re-identification risk assessment is mandatory before sharing the dataset."
**Related:** Anonymization, Quasi-identifier, Linkage attack

### Differential privacy (DP)
**Meaning:** A formal privacy guarantee limiting how much any one person's data can influence a query result or model, via calibrated noise. It gives measurable, composable protection.
**Usage:** "Add Laplace noise for differential privacy so no single user moves the counts."
**Related:** Privacy budget (epsilon), Laplace mechanism, Federated learning

### Privacy budget (epsilon, ε)
**Meaning:** The total privacy-loss allowance in differential privacy, spent as queries or training steps consume it. Lower epsilon means stronger privacy and noisier results.
**Usage:** "We spent half the privacy budget in the first week: throttle the queries."
**Related:** Differential privacy, Composition, Utility trade-off

### Privacy-utility tradeoff
**Meaning:** The tension between privacy protection and data usefulness: stronger privacy, less signal. Every privacy mechanism prices this tradeoff explicitly.
**Usage:** "The privacy-utility tradeoff at epsilon 1.0 still answered the trend question."
**Related:** Privacy budget, Differential privacy, Anonymization

### Laplace mechanism (DP noise)
**Meaning:** Adding noise drawn from a Laplace distribution scaled to a query's sensitivity, the classic differential-privacy primitive. It bounds what the output reveals about any individual.
**Usage:** "The Laplace mechanism on the counts gave us epsilon-differential privacy."
**Related:** Differential privacy, Sensitivity, Gaussian mechanism

### Gaussian mechanism (DP-SGD noise)
**Meaning:** Adding Gaussian noise to gradients or statistics as in DP-SGD training. It is the standard noise for (epsilon, delta)-differential privacy.
**Usage:** "DP-SGD clips per-example gradients and adds Gaussian noise each step."
**Related:** DP-SGD, Differential privacy, Gradient clipping

### DP-SGD (differentially private stochastic gradient descent)
**Meaning:** Training with per-example gradient clipping and added Gaussian noise so the final model satisfies differential privacy. It costs accuracy and compute versus plain SGD.
**Usage:** "DP-SGD at epsilon 8 kept most of the accuracy on this tabular model."
**Related:** Gaussian mechanism, Privacy budget, Federated learning

### Federated learning
**Meaning:** Training a shared model across devices or organizations that keep their raw data local, exchanging only model updates. Data never centralizes, but updates can still leak information.
**Usage:** "Federated learning trains on hospital data without any hospital exporting records."
**Related:** DP-SGD, Secure aggregation, Model averaging

### Secure aggregation
**Meaning:** A cryptographic protocol letting a server sum participants' model updates without seeing any individual update. It closes the update-leakage hole in federated learning.
**Usage:** "Secure aggregation means the server learns only the average gradient."
**Related:** Federated learning, Homomorphic encryption, Privacy

### Cross-device vs cross-silo federation
**Meaning:** Cross-device federation trains across many small devices; cross-silo across a few organizations. They differ in participation, heterogeneity and governance.
**Usage:** "Cross-silo federation fits five hospitals; cross-device fits a million phones."
**Related:** Federated learning, Secure aggregation, Data governance

### Membership inference attack
**Meaning:** An attack determining whether a specific record was in a model's training set, from its outputs or confidence. It is the canonical privacy failure of trained models.
**Usage:** "Membership inference succeeded on the rare-disease model: retrain with DP."
**Related:** Differential privacy, Model inversion, Memorization

### Model inversion (attribute inference)
**Meaning:** An attack reconstructing training inputs or sensitive attributes from a model's outputs. Confidence scores and gradients are the usual leakage channels.
**Usage:** "Model inversion recovered faces from the classifier's confidence vector."
**Related:** Membership inference attack, DP-SGD, Memorization

### Data poisoning (training-data poisoning)
**Meaning:** Deliberately corrupting training data so a model learns attacker-chosen behavior or errors. Provenance and outlier checks are the defenses.
**Usage:** "Data poisoning through the feedback form taught the model a backdoor phrase."
**Related:** Backdoor attack, Data curation, Provenance

### Backdoor attack (trojan attack)
**Meaning:** Planting a trigger in training data so the model misbehaves only when the trigger appears. It passes clean validation and fires in production.
**Usage:** "A backdoor attack hid in 0.1% of labels with a rare token trigger."
**Related:** Data poisoning, Trigger, Model security

### Model extraction (model stealing)
**Meaning:** Cloning a model's behavior by querying it extensively and training a copy. Rate limits, output rounding and API design raise the cost.
**Usage:** "Model extraction burned through our quota policy: add per-key budgets."
**Related:** Rate limiting, API security, Membership inference attack

### Tokenization (data tokenization, vaulting)
**Meaning:** Replacing sensitive values with surrogate tokens, with the mapping kept in a secure vault. Payment and identity data are tokenized to shrink compliance scope.
**Usage:** "Tokenization moved raw card numbers into the vault; everything else sees tokens."
**Related:** Pseudonymization, Vault, PCI scope

### Format-preserving encryption (FPE)
**Meaning:** Encryption whose ciphertext keeps the original format, such as a valid-looking card number shape. It lets legacy systems store encrypted values in fixed fields.
**Usage:** "Format-preserving encryption keeps the SSN column type-correct after encryption."
**Related:** Encryption at rest, Tokenization, Pseudonymization

### Encryption at rest
**Meaning:** Encrypting stored data so files and disks are unreadable without keys. It is baseline hygiene, not a substitute for access control.
**Usage:** "Encryption at rest covers lost disks; row-level access control covers curious insiders."
**Related:** Encryption in transit, Key management, Access control

### Encryption in transit (TLS)
**Meaning:** Encrypting data while it moves over networks, normally via TLS. It protects against network observers, not against the endpoints.
**Usage:** "Encryption in transit is on everywhere; the gap was plaintext inside the service."
**Related:** TLS, Encryption at rest, Key management

### Key management (KMS)
**Meaning:** The generation, storage, rotation and revocation of cryptographic keys, usually via a dedicated key-management service. Weak key handling voids encryption entirely.
**Usage:** "Rotate keys in the KMS quarterly and per-tenant keys for regulated tenants."
**Related:** Encryption at rest, Envelope encryption, Access control

### Envelope encryption
**Meaning:** Encrypting data with a data key, then encrypting that key with a master key held in a KMS. It makes rotation cheap and per-object keys practical.
**Usage:** "Envelope encryption means rotating the master key re-wraps thousands of data keys instantly."
**Related:** Key management, Encryption at rest, KMS

### Access control (authorization)
**Meaning:** Rules determining which identities may read, write or administer which data. Least-privilege access control is the default posture.
**Usage:** "Tighten access control so analysts see aggregates, not row-level PII."
**Related:** Least privilege, RBAC, ABAC

### Role-based access control (RBAC)
**Meaning:** Permissions assigned to roles, with users inheriting them by membership. It is the common default for table- and system-level authorization.
**Usage:** "RBAC grants the support role read access to tickets, nothing more."
**Related:** Access control, ABAC, Least privilege

### Attribute-based access control (ABAC)
**Meaning:** Access decisions computed from attributes of user, resource and context, such as region or clearance. It expresses fine-grained policies RBAC cannot.
**Usage:** "ABAC lets EU data stay readable only by EU-tagged identities."
**Related:** RBAC, Policy engine, Data residency

### Column-level security (column masking)
**Meaning:** Restricting or masking specific columns per viewer, such as hiding SSNs while showing names. It is the granularity where PII protection actually happens.
**Usage:** "Column masking shows support the last four digits only."
**Related:** Dynamic masking, RBAC, PII

### Dynamic data masking
**Meaning:** Masking sensitive values at query time based on the viewer's role, while stored data stays whole. It avoids proliferating masked copies.
**Usage:** "Dynamic masking applies at read time: one table, different views per role."
**Related:** Column-level security, Pseudonymization, Access control

### Row-level security (RLS)
**Meaning:** Database policies filtering rows per viewer, implementing tenant or region isolation in queries. It is a hard requirement for multi-tenant data.
**Usage:** "Row-level security makes cross-tenant leakage impossible at the query layer."
**Related:** ABAC, Multi-tenancy, Access control

### Data residency (data localization)
**Meaning:** Requirements that data be stored and processed within a specific jurisdiction. Residency shapes region selection for storage, compute and backups.
**Usage:** "Data residency pins EU health data to EU regions, backups included."
**Related:** ABAC, Sovereign cloud, Compliance

### Cross-border transfer (data transfer mechanism)
**Meaning:** Moving personal data between jurisdictions under a legal mechanism such as adequacy decisions or standard contracts. Transfers are regulated events, not plumbing.
**Usage:** "Document the cross-border transfer basis before replicating the EU table to the US."
**Related:** Data residency, SCCs, Governance

### Data inventory (record of processing activities, RoPA)
**Meaning:** The register of where personal data lives, why it is processed, its lawful basis and retention. It is the map every DSR and audit starts from.
**Usage:** "The data inventory lists 43 systems holding user data: three were surprises."
**Related:** Data subject rights, Governance, Lineage

### Data classification (data sensitivity labeling)
**Meaning:** Labeling data by sensitivity level (public, internal, confidential, restricted) to drive controls. Classification decides encryption, access and sharing rules.
**Usage:** "Auto-classify new columns so restricts inherit controls on day one."
**Related:** Sensitive data, Access control, Governance

### Data governance (model/data governance)
**Meaning:** The policies, ownership and accountability structures deciding how data and models are created, used and retired. It is decision rights, not tooling.
**Usage:** "Data governance names an owner per dataset; orphaned tables get deleted."
**Related:** Data steward, Model registry, Policy

### Data steward (data owner)
**Meaning:** The accountable person for a dataset's quality, access and lifecycle. Stewardship is the human layer governance assigns to every dataset.
**Usage:** "Every table needs a data steward before prod, or it does not ship."
**Related:** Data governance, Data catalog, Retention

### Model governance
**Meaning:** Oversight of models across their lifecycle (approval, validation, monitoring, retirement) with accountable owners. Regulated industries treat models like financial instruments.
**Usage:** "Model governance gates release on validation sign-off from risk."
**Related:** Model card, Model registry, Validation

### Model registry
**Meaning:** The governed catalog of model versions with owners, metrics, approvals and deployment states. It makes 'which model is live' an auditable fact.
**Usage:** "Promote through the model registry: no side-channel deploys."
**Related:** Model governance, Versioning, Model card

### Auditing (audit log, access audit)
**Meaning:** Immutable records of who accessed or changed data and models, retained for investigation and compliance. Audit trails turn disputes into lookups.
**Usage:** "Audit logs caught the analyst querying a restricted table at midnight."
**Related:** Governance, Tamper-evident log, Compliance

### Compliance (regulatory compliance)
**Meaning:** Meeting legal and standards obligations (GDPR, HIPAA, PCI DSS, SOC 2 and sector rules) with evidence. Compliance is demonstrated, not asserted.
**Usage:** "Compliance wants the evidence pack, not a slide saying we are compliant."
**Related:** Audit, Governance, Data inventory

### GDPR (General Data Protection Regulation)
**Meaning:** The EU's comprehensive privacy regulation governing personal-data processing, with records, rights and breach duties. Its concepts (controller, processor, lawful basis) shape global practice.
**Usage:** "GDPR gave us the 72-hour breach clock and the DSR deadlines."
**Related:** Personal data, Data subject rights, Controller/processor

### Controller vs processor
**Meaning:** The controller decides why and how personal data is processed; the processor acts on the controller's instructions. Contracts and liability follow the roles.
**Usage:** "We are the controller for product data and a processor for enterprise tenants."
**Related:** GDPR, DPA, Governance

### Data processing agreement (DPA)
**Meaning:** The contract between controller and processor binding the processor to instructions, security and deletion duties. No DPA, no lawful vendor processing.
**Usage:** "Sign the DPA before the vendor touches a single production row."
**Related:** Controller vs processor, Vendor risk, Compliance

### HIPAA (Health Insurance Portability and Accountability Act)
**Meaning:** The US law governing protected health information, imposing safeguards, minimum-necessary access and breach notification. Its controls shape health-data systems everywhere.
**Usage:** "HIPAA's minimum-necessary rule decides who sees which fields."
**Related:** PHI, Minimum necessary, BAA

### Protected health information (PHI)
**Meaning:** Individually identifiable health information under HIPAA, tied to care, payment or the person. PHI triggers the strictest handling tier in health systems.
**Usage:** "Keep PHI out of the general lake: it lives in the HIPAA boundary."
**Related:** HIPAA, Sensitive data, De-identification

### Business associate agreement (BAA)
**Meaning:** The contract a HIPAA covered entity requires from vendors handling PHI. It allocates safeguards and breach duties between the parties.
**Usage:** "No BAA, no PHI: that is the whole vendor review in one line."
**Related:** HIPAA, DPA, Vendor risk

### PCI DSS (Payment Card Industry Data Security Standard)
**Meaning:** The standard securing cardholder data, enforced by card brands through acquirers. Scope reduction via tokenization is the main engineering strategy.
**Usage:** "Tokenization shrank our PCI DSS scope to two services."
**Related:** Tokenization, Cardholder data, Compliance

### Cardholder data (CHD)
**Meaning:** Payment card numbers and related sensitive authentication data regulated by PCI DSS. It must never be stored after authorization (sensitive auth data) and is minimized otherwise.
**Usage:** "Cardholder data never touches the analytics cluster: tokenized at checkout."
**Related:** PCI DSS, Tokenization, Sensitive data

### SOC 2
**Meaning:** An auditing framework attesting to controls over security, availability, confidentiality and processing integrity. Its reports are the enterprise trust document.
**Usage:** "Enterprise prospects ask for the SOC 2 report before the pilot."
**Related:** Compliance, Audit, Controls

### CCPA/CPRA (California Consumer Privacy Act)
**Meaning:** California's consumer-privacy law granting access, deletion, correction and opt-out-of-sale rights, strengthened by the CPRA. Its thresholds and definitions differ from GDPR.
**Usage:** "CCPA's opt-out-of-sale right forced a do-not-sell flag through the ad pipeline."
**Related:** Data subject rights, Opt-out, Personal data

### Data breach (breach notification)
**Meaning:** Unauthorized acquisition or disclosure of data, triggering legal notification duties on regulatory clocks (72 hours under GDPR). Response speed and evidence decide penalties.
**Usage:** "The breach clock starts at discovery: get forensics moving immediately."
**Related:** Incident response, GDPR, Audit

### Incident response (privacy incident)
**Meaning:** The coordinated process to contain, investigate and notify around a security or privacy incident. It is rehearsed before it is needed or it is improvised badly.
**Usage:** "Incident response runbook names legal before engineering, deliberately."
**Related:** Data breach, Governance, Communication plan

### Machine unlearning (unlearning)
**Meaning:** Removing a specific training example's influence from a trained model without full retraining. Exact unlearning usually means retraining; approximate methods trade guarantees for cost.
**Usage:** "Machine unlearning after a deletion request is why we shard training by user."
**Related:** Right to erasure, Federated learning, Sharded training

### Sharded training (SISA training)
**Meaning:** Training on isolated shards so a deletion request only forces retraining the shard containing that record. It makes exact unlearning affordable.
**Usage:** "Sharded training by user makes the erasure request a one-shard retrain."
**Related:** Machine unlearning, Right to erasure, Retraining

### Synthetic data (privacy-preserving synthetic data)
**Meaning:** Artificially generated data mimicking real distributions without copying real individuals. Done well it enables sharing; done naively it memorizes and leaks.
**Usage:** "Privacy-preserving synthetic data lets partners develop against realistic shapes."
**Related:** Anonymization, Differential privacy, Data sharing

### Privacy-enhancing technologies (PETs)
**Meaning:** The umbrella for techniques such as differential privacy, federated learning, secure enclaves and homomorphic encryption. PETs are how analytics survives privacy constraints.
**Usage:** "The PETs roadmap sequences DP first, federated learning second."
**Related:** Differential privacy, Federated learning, Secure enclave

### Confidential computing (trusted execution environment, TEE)
**Meaning:** Hardware-isolated compute that processes encrypted data inside a secure enclave, including in-use encryption. It enables joint computation on data nobody can inspect.
**Usage:** "Confidential computing runs the joint model inside a TEE neither party can peer into."
**Related:** Encryption in use, Secure aggregation, Trusted execution

### Homomorphic encryption (HE)
**Meaning:** Encryption permitting computation directly on ciphertexts, with results decryptable by the key holder. It is powerful and still orders of magnitude slower than plaintext.
**Usage:** "Homomorphic encryption scored the records ten thousand times slower: fine for batch, dead for interactive."
**Related:** PETs, Confidential computing, Secure aggregation

### Data clean room
**Meaning:** A controlled environment where parties compute jointly on data without exposing raw records to each other. Advertising and retail measurement standardized on clean rooms.
**Usage:** "The data clean room joins campaign and sales data without either side seeing rows."
**Related:** PETs, Confidential computing, Privacy

### Purpose-bound access (purpose-based access control)
**Meaning:** Access granted only for a declared purpose, checked against the requester's stated intent. It operationalizes purpose limitation in the access layer.
**Usage:** "Purpose-bound access blocks the support export from the marketing query."
**Related:** Purpose limitation, ABAC, Access control

### Privacy by design (privacy engineering)
**Meaning:** Building privacy protections into architecture from the start (minimization, defaults, encryption, deletion) rather than bolting them on. It is the engineering discipline behind the regulations.
**Usage:** "Privacy by design means the deletion path is designed before the collection path."
**Related:** Data minimization, Governance, Secure by design

### Privacy impact assessment (DPIA)
**Meaning:** A structured assessment of privacy risks for a processing activity, required for high-risk processing under GDPR. It forces risks and mitigations onto paper before launch.
**Usage:** "The DPIA flagged the vector index retention before the launch review."
**Related:** Governance, Risk assessment, Compliance

### Third-party risk (vendor risk management)
**Meaning:** Assessing the privacy and security posture of vendors holding your data. A vendor's breach becomes your notification headline.
**Usage:** "Third-party risk review blocked the analytics vendor on its subprocessors."
**Related:** DPA, BAA, Compliance

### Subprocessor
**Meaning:** A vendor engaged by your processor that also handles personal data, such as a cloud host. They must be disclosed and objectable under most DPAs.
**Usage:** "Publish the subprocessor list: customers get 30 days to object."
**Related:** Processor, DPA, Third-party risk

### Data subject verification (identity proofing for DSRs)
**Meaning:** Confirming a requester is who they claim before fulfilling data rights requests. Weak verification turns DSRs into an exfiltration channel.
**Usage:** "Verify identity before the DSAR export leaves: the inbox alone is not proof."
**Related:** Data subject rights, Right of access, Fraud prevention

### Retention (pipeline schedules): see data-engineering
**Meaning:** Cross-reference: engineering retention of pipeline outputs is covered in data-engineering.md; this file covers legal retention duties.
**Usage:** "Legal retention sets the floor; engineering compaction sets the file count."
**Related:** Retention policy, Lifecycle policy, Medallion architecture

### Training-data provenance (data provenance for models)
**Meaning:** Records of what data, from where, under what rights, trained a model. Provenance answers both licence audits and deletion requests years later.
**Usage:** "Training-data provenance lists every corpus with its licence and consent basis."
**Related:** Dataset datasheet, Right to erasure, Governance

### Licence compliance for data (data licensing)
**Meaning:** Honoring the terms (attribution, non-commercial, no-derivatives) attached to datasets and scraped content. Violations surface as takedowns and retraining bills.
**Usage:** "Licence compliance flagged two corpora that forbid commercial training."
**Related:** Provenance, Copyright, Model card

### Copyright and training data (text and data mining exceptions)
**Meaning:** The contested legal ground of training on copyrighted works, varying by jurisdiction's text-and-data-mining rules and opt-outs. Engineers feel it as dataset eligibility, not doctrine.
**Usage:** "Copyright review removed the news archive our crawler had ingested."
**Related:** Data licensing, Provenance, Governance

### AI Act / model regulation (EU AI Act risk tiers)
**Meaning:** The EU's risk-based AI regulation classifying systems from unacceptable (banned) to minimal, with heavy duties for high-risk uses. Providers must document, log and oversee accordingly.
**Usage:** "The AI Act risk tier decides how much documentation the copilot needs."
**Related:** Model governance, Compliance, System card

### High-risk AI system (regulated use case)
**Meaning:** An AI application in a regulated domain (hiring, credit, health, education access) carrying strict documentation, oversight and accuracy duties. Classification follows the use case, not the model.
**Usage:** "Screening CVs makes it a high-risk AI system, whatever the model card says."
**Related:** AI Act, Model governance, Bias evaluation

### Human oversight (meaningful human control)
**Meaning:** The requirement that a competent human can intervene in or override automated decisions, with authority and information to do so. Rubber-stamp approval does not qualify.
**Usage:** "Human oversight means the reviewer sees the evidence, not just an approve button."
**Related:** Human-in-the-loop, High-risk AI system, Approval gate

### Explainability duty (right to explanation)
**Meaning:** Obligations to explain automated decisions affecting people, explaining main factors in understandable terms. It constrains black-box rejection in regulated decisions.
**Usage:** "The explainability duty means the credit model ships with reason codes."
**Related:** Interpretability, SHAP, High-risk AI system

### Model risk management (MRM)
**Meaning:** The banking-origin discipline of inventorying, validating and monitoring models proportional to their risk. It is the template regulators reuse for AI governance.
**Usage:** "Model risk management requires independent validation before the lending model ships."
**Related:** Model governance, Validation, Model registry

### Independent validation (second-line validation)
**Meaning:** Review of a model by a team independent of its builders, checking data, metrics and limitations. Separation of duties is the point.
**Usage:** "Independent validation redid the evals from raw data and found the leakage."
**Related:** Model risk management, Evaluation, Governance

### Data protection officer (DPO)
**Meaning:** The accountable privacy role advising on and monitoring compliance, independent of delivery pressure. Mandatory under GDPR for many controllers.
**Usage:** "The data protection officer vetoed the retention plan on day one."
**Related:** Governance, GDPR, Privacy by design

### Privacy review (launch review)
**Meaning:** The gate where privacy, legal and security examine a feature's data handling before release. Findings block launch until mitigated or accepted.
**Usage:** "Privacy review is last in the launch checklist for a reason."
**Related:** Launch gate, DPIA, Governance
