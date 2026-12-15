### HD Wallet (Hierarchical Deterministic)
**Meaning:** A wallet architecture derived from a single master seed (mnemonic phrase), allowing unlimited child key generation through deterministic derivation paths while supporting account recovery from the seed alone.
**Usage:** "The HD wallet generates a new address for each transaction using the BIP-32 derivation path m/44'/60'/0'/0/0."
**Related:** Mnemonic phrase, derivation path, account abstraction, seed phrase

### Seed Phrase
**Meaning:** A human-readable list of 12-24 words that encodes the master seed for HD wallet key derivation, serving as the single point of recovery for all associated accounts and funds.
**Usage:** "Write down the seed phrase on metal backup; losing it means permanent loss of all derived accounts."
**Related:** Mnemonic phrase, HD wallet, BIP-39, recovery

### Multisig (Multi-signature)
**Meaning:** A transaction requiring approval from a predefined subset of specified owners before execution, enabling collective control and reducing single-point-of-failure risk for shared funds.
**Usage:** "The DAO uses a 3-of-5 multisig wallet so no single member can unilaterally move funds."
**Related:** Threshold signature, Gnosis Safe, owner, approval

### Account Abstraction
**Meaning:** A contract wallet design that makes smart contract functionality indistinguishable from EOA (externally owned account) behavior, enabling features like social recovery, session keys, and gas payment in any token.
**Usage:** "Account abstraction allows the wallet to sponsor gas via ERC-20 payment without changing the user's EOA."
**Related:** ERC-4337, smart contract wallet, session key, social recovery

### Session Key
**Meaning:** A time-limited or capability-derived key that grants restricted on-chain actions without exposing the user's primary private key, often used in gaming and DeFi for short-duration permissions.
**Usage:** "The session key enables the game to sign moves for 30 minutes without revealing the wallet's master seed."
**Related:** Account abstraction, capability, limited permission, signing flow

### Hardware Wallet
**Meaning:** A physical device that generates and stores private keys offline, signing transactions when physically confirmed by the user, providing strong protection against remote key theft.
**Usage:** "The hardware wallet signs the Ethereum transaction on-device and displays the recipient address for verification."
**Related:** Cold storage, private key, seed phrase, signing flow

### BIP-32
**Meaning:** The standard defining hierarchical deterministic wallet key derivation, allowing a master key to generate child keys in a deterministic tree structure using chaincode and index paths.
**Usage:** "BIP-32 enables the wallet to derive child keys from the mnemonic using m/44'/60'/0'/0/0."
**Related:** HD wallet, mnemonic, derivation path, chaincode

### BIP-39
**Meaning:** The standard specifying a mnemonic code word list and master seed generation, mapping 12-24 words to a deterministic seed used by BIP-32 and BIP-44.
**Usage:** "The wallet uses BIP-39 to convert the 24-word seed phrase into a binary master seed."
**Related:** Mnemonic phrase, seed, HD wallet, entropy

### Ed25519
**Meaning:** A modern public-key signature system using the Edwards-curve Digital Signature Algorithm, offering 256-bit security with smaller key sizes and faster verification than secp256k1.
**Usage:** "Many modern wallets now support Ed25519 for more efficient signature validation."
**Related:** secp256k1, signature, key pair, cryptography

### Schnorr
**Meaning:** A signature scheme that enables aggregation (multiple signatures into one) and threshold signatures, improving multi-sig efficiency and script flexibility on-chain.
**Usage:** "Schnorr signature aggregation reduces multisig transaction size and gas costs."
**Related:** Multi-signature, aggregation, ECDSA, Ed25519

### secp256k1
**Meaning:** The elliptic curve used by Bitcoin and Ethereum for key pairs and ECDSA signatures, offering 256-bit security with 64-byte signatures and public keys.
**Usage:** "Ethereum addresses derive from secp256k1 public keys via Keccak-256 hashing."
**Related:** ECDSA, Ed25519, key pair, signature

### ECDSA (Elliptic Curve Digital Signature Algorithm)
**Meaning:** A digital signature algorithm using elliptic curve cryptography to authenticate transactions, where anyone can verify but only the private key holder can sign.
**Usage:** "ECDSA signatures authenticate Ethereum transactions from the sender's private key."
**Related:** secp256k1, Ed25519, signature, verification

### Private Key
**Meaning:** A secret cryptographic key that proves ownership and authorizes transactions, stored securely and never meant to be shared, as possession equals control of funds.
**Usage:** "The private key signs transactions offline, never leaving the hardware wallet."
**Related:** Public key, seed phrase, signing

### Public Key
**Meaning:** A publicly shareable cryptographic key derived from a private key, used by others to verify signatures and send assets to the corresponding address.
**Usage:** "The public key lets anyone verify that a signature came from the private key holder."
**Related:** Private key, address derivation, verification

### Address Derivation
**Meaning:** The process of generating a blockchain address from a public key (e.g., last 20 bytes of Keccak-256 hash for Ethereum), creating the destination for funds.
**Usage:** "Address derivation hashes the secp256k1 public key to produce the Ethereum address."
**Related:** Public key, hash, checksum

### BIP-44
**Meaning:** A derivation path standard for HD wallets (m/purpose'/coin_type'/account'/change/index) ensuring consistent account structures across different cryptocurrencies.
**Usage:** "BIP-44 path m/44'/60'/0'/0/0 derives the first Ethereum account from the seed."
**Related:** BIP-32, derivation path, HD wallet

### Passphrase (BIP-39 Optional)
**Meaning:** An optional extra word/password appended to the mnemonic seed, creating a distinct wallet (a "25th word") for plausible deniability or additional security.
**Usage:** "Adding a passphrase creates a separate wallet from the same seed phrase for hidden funds."
**Related:** Seed phrase, BIP-39, hidden wallet

### Social Recovery Wallet
**Meaning:** A smart contract wallet allowing designated guardians to help recover access if the user loses their key, without any single guardian having unilateral control.
**Usage:** "Social recovery lets three trusted contacts approve a key rotation if the primary key is lost."
**Related:** Account abstraction, guardians, recovery, smart wallet

### Smart Contract Wallet
**Meaning:** A wallet implemented as a smart contract (account abstraction) supporting programmable logic like multisig, recovery, spending limits, and gas sponsorship.
**Usage:** "Smart contract wallets enable batched transactions and programmable spending rules."
**Related:** Account abstraction, ERC-4337, multisig

### EOA (Externally Owned Account)
**Meaning:** A standard Ethereum account controlled by a private key (not a contract), capable of initiating transactions but lacking programmable logic.
**Usage:** "EOAs pay gas in ETH and cannot batch multiple operations atomically like contract wallets."
**Related:** Smart contract wallet, account abstraction

### ERC-4337 (Account Abstraction Standard)
**Meaning:** The Ethereum standard for account abstraction using EntryPoint contracts and UserOperations, enabling gasless transactions, batching, and custom authentication.
**Usage:** "The ERC-4337 wallet uses a bundler to submit UserOperations to the EntryPoint contract."
**Related:** Account abstraction, UserOperation, EntryPoint, bundler

### UserOperation (UserOp)
**Meaning:** The pseudotransaction format in ERC-4337 that encodes intent for account abstraction wallets, containing sender, nonce, callData, gas limits, and signature.
**Usage:** "The bundler collects UserOperations from the mempool and submits them to the EntryPoint."
**Related:** ERC-4337, EntryPoint, bundler, mempool

### EntryPoint (ERC-4337)
**Meaning:** The singleton contract every ERC-4337 wallet interacts with, handling UserOperation verification, execution, and nonce management.
**Usage:** "All UserOperations flow through the EntryPoint contract for validation and execution."
**Related:** ERC-4337, UserOperation, bundler

### Bundler (ERC-4337)
**Meaning:** An actor that collects UserOperations from the mempool, bundles them into a single transaction, and submits to the EntryPoint while earning compensation.
**Usage:** "Bundlers compete to include UserOperations efficiently and earn the paymaster fees."
**Related:** ERC-4337, UserOperation, mempool

### Paymaster (ERC-4337)
**Meaning:** A contract/entity that sponsors gas for UserOperations, allowing users to pay fees in ERC-20 tokens or have fees covered entirely by a dApp.
**Usage:** "The paymaster sponsors gas for new users, enabling gasless onboarding."
**Related:** ERC-4337, gas sponsorship, UserOperation

### WebAuthn / Passkey Wallet
**Meaning:** A wallet authenticated via WebAuthn (passkeys) using device biometrics and secure enclaves, replacing seed phrases with fingerprint/face authentication.
**Usage:** "Passkey wallets let users sign in with Face ID instead of managing a seed phrase."
**Related:** Biometric, WebAuthn, account abstraction

### MPC Wallet (Multi-Party Computation)
**Meaning:** A wallet where key shares are distributed among multiple parties and signing occurs via cryptographic collaboration without any single party holding the full key.
**Usage:** "MPC wallets split key shares between the user, the app, and a recovery partner."
**Related:** Threshold signature, key shares, custody

### Threshold Signature Scheme (TSS)
**Meaning:** A cryptographic protocol where a threshold of participants collaboratively create a signature without revealing individual key shares, enabling distributed custody.
**Usage:** "The 2-of-3 threshold signature requires any two parties to co-sign a withdrawal."
**Related:** MPC, multisig, Schnorr

### Shamir's Secret Sharing
**Meaning:** A secret sharing scheme splitting a seed into N shares where any K shares can reconstruct the secret, used for backup and recovery distributed storage.
**Usage:** "Shamir sharing splits the seed into 5 shares requiring any 3 to reconstruct."
**Related:** Threshold, backup, recovery

### Cold Wallet / Cold Storage
**Meaning:** Storage of private keys entirely offline (hardware wallet, paper) disconnected from any network, minimizing attack surface for long-term holdings.
**Usage:** "Cold storage keeps the treasury keys on an air-gapped hardware device."
**Related:** Hardware wallet, hot wallet, offline signing

### Hot Wallet
**Meaning:** A wallet connected to the internet with keys accessible for signing, convenient for frequent use but exposed to online attacks.
**Usage:** "Hot wallets hold small operating balances for instant payments."
**Related:** Cold wallet, online wallet

### Air-Gapped Signing
**Meaning:** Signing transactions on an offline device and transmitting only the signature via QR/USB to an online broadcaster, never exposing the private key.
**Usage:** "Air-gapped signing uses QR codes to transfer unsigned transactions to the cold wallet."
**Related:** Hardware wallet, offline, cold storage

### Watch-Only Wallet
**Meaning:** A wallet that can view balances and addresses but cannot sign transactions, providing monitoring without key exposure.
**Usage:** "The watch-only wallet on accounting software tracks treasury balances without signing ability."
**Related:** Public key, monitoring, read-only

### Key Rotation
**Meaning:** The process of replacing a wallet's signing key with a new one, typically possible in smart contract wallets but requiring asset migration in EOAs.
**Usage:** "Smart wallets support key rotation by updating the owner key without moving funds."
**Related:** Smart contract wallet, recovery, security hygiene

### Signing Flow (Transaction Signing)
**Meaning:** The sequence from constructing a transaction, hashing it, signing with private key, and broadcasting the signed payload to the network.
**Usage:** "The signing flow displays decoded data on the hardware screen for user confirmation."
**Related:** Hardware wallet, ECDSA, broadcast

### Blind Signing (Blind Sign)
**Meaning:** Signing a transaction hash without displaying or understanding its contents, a dangerous practice in hardware wallets that can hide malicious operations.
**Usage:** "Blind signing opaque calldata risks authorizing unintended token approvals."
**Related:** Clear signing, hardware wallet, security

### Clear Signing
**Meaning:** Displaying human-readable transaction details (recipient, amount, function) on the signing device before approval, preventing blind signing attacks.
**Usage:** "Clear signing shows the exact token transfer details on the hardware wallet screen."
**Related:** Blind signing, hardware wallet, verification