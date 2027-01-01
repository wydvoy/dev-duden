### HD Wallet (Hierarchical Deterministic)
**Meaning:** A wallet architecture derived from a single master seed (mnemonic phrase), allowing unlimited child key generation through deterministic derivation paths while supporting account recovery from the seed alone.
**Usage:** "The HD wallet generates a new address for each transaction using the BIP-32 derivation path m/44'/60'/0'/0/0."
**Related:** Mnemonic phrase, derivation path, account abstraction, seed phrase
**Plain:** An HD wallet makes many keys from one secret seed, using fixed rules. Because the same seed always gives the same keys, keeping the seed lets you restore them all.
**Simple:** You write down one phrase. Your wallet turns it into the same keys every time, so a new phone gets them all back.

### Seed Phrase
**Meaning:** A human-readable list of 12-24 words that encodes the master seed for HD wallet key derivation, serving as the single point of recovery for all associated accounts and funds.
**Usage:** "Write down the seed phrase on metal backup; losing it means permanent loss of all derived accounts."
**Related:** Mnemonic phrase, HD wallet, BIP-39, recovery
**Plain:** A seed phrase is a list of 12 to 24 words that can rebuild a wallet's keys. Losing it can mean losing access to the funds, and anyone who has it can control them.
**Simple:** Your wallet app breaks. You type your seed words into a new app, and all your accounts reappear. Without the words, they stay gone.

### Multisig (Multi-signature)
**Meaning:** A transaction requiring approval from a predefined subset of specified owners before execution, enabling collective control and reducing single-point-of-failure risk for shared funds.
**Usage:** "The DAO uses a 3-of-5 multisig wallet so no single member can unilaterally move funds."
**Related:** Threshold signature, Gnosis Safe, owner, approval
**Plain:** A multisig wallet needs several people to agree before money can be moved. This makes it safer because no one person can control the funds alone.
**Simple:** Five friends share a piggy bank. To take money out, at least three must agree and sign the request.

### Account Abstraction
**Meaning:** A contract wallet design that makes smart contract functionality indistinguishable from EOA (externally owned account) behavior, enabling features like social recovery, session keys, and gas payment in any token.
**Usage:** "Account abstraction allows the wallet to sponsor gas via ERC-20 payment without changing the user's EOA."
**Related:** ERC-4337, smart contract wallet, session key, social recovery
**Plain:** Account abstraction lets a wallet run by blockchain code act like an ordinary account but follow custom rules. These can allow recovery through trusted contacts, temporary keys, and paying network fees in other tokens.
**Simple:** Your wallet is set up so trusted friends can approve a reset. You lose your phone, they approve, and you regain access.

### Session Key
**Meaning:** A time-limited or capability-derived key that grants restricted on-chain actions without exposing the user's primary private key, often used in gaming and DeFi for short-duration permissions.
**Usage:** "The session key enables the game to sign moves for 30 minutes without revealing the wallet's master seed."
**Related:** Account abstraction, capability, limited permission, signing flow
**Plain:** A session key is a temporary key that allows limited actions on a blockchain without sharing the main private key, used for short-term access in games and DeFi.
**Simple:** You play a game that needs to make moves on your blockchain account. Instead of giving it your main secret code, it gets a short-term pass that expires after 30 minutes.

### Hardware Wallet
**Meaning:** A physical device that generates and stores private keys offline, signing transactions when physically confirmed by the user, providing strong protection against remote key theft.
**Usage:** "The hardware wallet signs the Ethereum transaction on-device and displays the recipient address for verification."
**Related:** Cold storage, private key, seed phrase, signing flow
**Plain:** A hardware wallet is a physical device that creates and stores private keys offline. It signs a transaction only after you confirm it on the device, which greatly reduces the risk of remote theft.
**Simple:** You plug in your hardware wallet to send crypto. Its screen shows the recipient address, and it signs (approves) only after you press its button.

### BIP-32
**Meaning:** The standard defining hierarchical deterministic wallet key derivation, allowing a master key to generate child keys in a deterministic tree structure using chaincode and index paths.
**Usage:** "BIP-32 enables the wallet to derive child keys from the mnemonic using m/44'/60'/0'/0/0."
**Related:** HD wallet, mnemonic, derivation path, chaincode
**Plain:** BIP-32 is a standard for making many keys from one master key. Each child key comes from its parent plus an index number, so the same path always gives the same key.
**Simple:** Your wallet starts from one master key. Following the path "branch 2, then branch 5" always ends at the same child key.

### BIP-39
**Meaning:** The standard specifying a mnemonic code word list and master seed generation, mapping 12-24 words to a deterministic seed used by BIP-32 and BIP-44.
**Usage:** "The wallet uses BIP-39 to convert the 24-word seed phrase into a binary master seed."
**Related:** Mnemonic phrase, seed, HD wallet, entropy
**Plain:** BIP-39 is a standard that turns a list of 12 to 24 words into a seed number. The same words always give the same seed, which wallets use to generate keys.
**Simple:** A wallet shows you 12 words. Later, you type the same words into a new wallet, and it rebuilds the same keys.

### Ed25519
**Meaning:** A modern public-key signature system using the Edwards-curve Digital Signature Algorithm, offering 256-bit security with smaller key sizes and faster verification than secp256k1.
**Usage:** "Many modern wallets now support Ed25519 for more efficient signature validation."
**Related:** secp256k1, signature, key pair, cryptography
**Plain:** Ed25519 is a digital signature method built on a specific elliptic curve, a type of math formula. A private key signs a message, and anyone with the public key can check it.
**Simple:** You sign a note with your private key. A friend checks it with your public key, and the check fails if anyone changed the note.

### Schnorr
**Meaning:** A signature scheme that enables aggregation (multiple signatures into one) and threshold signatures, improving multi-sig efficiency and script flexibility on-chain.
**Usage:** "Schnorr signature aggregation reduces multisig transaction size and gas costs."
**Related:** Multi-signature, aggregation, ECDSA, Ed25519
**Plain:** Schnorr is a signature scheme that lets several signers combine their signatures into one. This can make multi-signer transactions smaller, which can lower fees on blockchains.
**Simple:** Five friends approve one payment. Instead of attaching five signatures, they attach one combined signature, so the payment takes less space.

### secp256k1
**Meaning:** The elliptic curve used by Bitcoin and Ethereum for key pairs and ECDSA signatures, offering 256-bit security with 64-byte signatures and public keys.
**Usage:** "Ethereum addresses derive from secp256k1 public keys via Keccak-256 hashing."
**Related:** ECDSA, Ed25519, key pair, signature
**Plain:** secp256k1 is the elliptic curve, a type of math formula, that Bitcoin and Ethereum use for key pairs and digital signatures. A private key signs, and the public key checks.
**Simple:** You sign a payment with your private key. Anyone can check it with your public key, and the check fails if the payment was changed.

### ECDSA (Elliptic Curve Digital Signature Algorithm)
**Meaning:** A digital signature algorithm using elliptic curve cryptography to authenticate transactions, where anyone can verify but only the private key holder can sign.
**Usage:** "ECDSA signatures authenticate Ethereum transactions from the sender's private key."
**Related:** secp256k1, Ed25519, signature, verification
**Plain:** ECDSA is a method to prove ownership of a digital key without sharing it. A sender signs a message with their private key, and anyone can check the signature to confirm it came from them.
**Simple:** You send a message with a secret code. Anyone can check the code to see it came from you, but only you can create the code.

### Private Key
**Meaning:** A secret cryptographic key that proves ownership and authorizes transactions, stored securely and never meant to be shared, as possession equals control of funds.
**Usage:** "The private key signs transactions offline, never leaving the hardware wallet."
**Related:** Public key, seed phrase, signing
**Plain:** A private key is a secret number that proves you control crypto funds. Anyone who has it can approve spending from your account, so it must never be shared.
**Simple:** Your private key is like a house key. Lose it and you're locked out. If someone copies it, they can walk in and take everything.

### Public Key
**Meaning:** A publicly shareable cryptographic key derived from a private key, used by others to verify signatures and send assets to the corresponding address.
**Usage:** "The public key lets anyone verify that a signature came from the private key holder."
**Related:** Private key, address derivation, verification
**Plain:** A public key is a code made from your private key that is safe to share. Others use it to check your signatures, and your address is made from it.
**Simple:** You post a signed note and share your public key. Your friend uses it to check the note came from you unchanged.

### Address Derivation
**Meaning:** The process of generating a blockchain address from a public key (e.g., last 20 bytes of Keccak-256 hash for Ethereum), creating the destination for funds.
**Usage:** "Address derivation hashes the secp256k1 public key to produce the Ethereum address."
**Related:** Public key, hash, checksum
**Plain:** Address derivation turns a public key into a shorter blockchain address using a fixed scrambling step called hashing. In Ethereum, the address is the last 20 bytes of the hash.
**Simple:** You run your long public key through the same scrambling steps each time and get the same short code. People send money to that code.

### BIP-44
**Meaning:** A derivation path standard for HD wallets (m/purpose'/coin_type'/account'/change/index) ensuring consistent account structures across different cryptocurrencies.
**Usage:** "BIP-44 path m/44'/60'/0'/0/0 derives the first Ethereum account from the seed."
**Related:** BIP-32, derivation path, HD wallet
**Plain:** BIP-44 is a standard path, like folder directions, for creating wallet accounts from one seed. The path includes the coin type, account and address numbers, so compatible wallets rebuild the same addresses.
**Simple:** A seed works like a master key. Give two compatible wallets the same seed and the same path, and both find the same Ethereum address.

### Passphrase (BIP-39 Optional)
**Meaning:** An optional extra word/password appended to the mnemonic seed, creating a distinct wallet (a "25th word") for plausible deniability or additional security.
**Usage:** "Adding a passphrase creates a separate wallet from the same seed phrase for hidden funds."
**Related:** Seed phrase, BIP-39, hidden wallet
**Plain:** A passphrase is an extra word or password added to a seed phrase, creating a different wallet for extra security or to hide funds.
**Simple:** You use the same seed phrase but add a secret word, making a new wallet that others can't find.

### Social Recovery Wallet
**Meaning:** A smart contract wallet allowing designated guardians to help recover access if the user loses their key, without any single guardian having unilateral control.
**Usage:** "Social recovery lets three trusted contacts approve a key rotation if the primary key is lost."
**Related:** Account abstraction, guardians, recovery, smart wallet
**Plain:** A social recovery wallet lets trusted contacts, called guardians, approve a new key if you lose yours. No single guardian can take over the wallet alone.
**Simple:** You lose your phone. Three friends you chose each approve a new key, so you regain your wallet and no one friend can take it.

### Smart Contract Wallet
**Meaning:** A wallet implemented as a smart contract (account abstraction) supporting programmable logic like multisig, recovery, spending limits, and gas sponsorship.
**Usage:** "Smart contract wallets enable batched transactions and programmable spending rules."
**Related:** Account abstraction, ERC-4337, multisig
**Plain:** A smart contract wallet is an account run by a program on the blockchain, so it can follow rules you set, such as needing several approvals or a spending limit.
**Simple:** Your wallet is like a bank account with built-in rules: it won't pay out until enough people approve, and it stops at your limit.

### EOA (Externally Owned Account)
**Meaning:** A standard Ethereum account controlled by a private key (not a contract), capable of initiating transactions but lacking programmable logic.
**Usage:** "EOAs pay gas in ETH and cannot batch multiple operations atomically like contract wallets."
**Related:** Smart contract wallet, account abstraction
**Plain:** An EOA is an Ethereum account controlled by a private key. It can start transactions but has no built-in program logic, unlike a contract wallet.
**Simple:** You sign each payment yourself with your private key. The account can't follow rules on its own, like paying a bill automatically each month.

### ERC-4337 (Account Abstraction Standard)
**Meaning:** The Ethereum standard for account abstraction using EntryPoint contracts and UserOperations, enabling gasless transactions, batching, and custom authentication.
**Usage:** "The ERC-4337 wallet uses a bundler to submit UserOperations to the EntryPoint contract."
**Related:** Account abstraction, UserOperation, EntryPoint, bundler
**Plain:** An Ethereum standard that lets wallets be small programs with their own rules. It allows someone else to pay the fees, several actions bundled into one, and custom ways to approve actions.
**Simple:** Your wallet app lets a friend cover the fee and sends three payments with one tap, approved by your fingerprint.

### UserOperation (UserOp)
**Meaning:** The pseudotransaction format in ERC-4337 that encodes intent for account abstraction wallets, containing sender, nonce, callData, gas limits, and signature.
**Usage:** "The bundler collects UserOperations from the mempool and submits them to the EntryPoint."
**Related:** ERC-4337, EntryPoint, bundler, mempool
**Plain:** A UserOperation is a signed request that tells a smart wallet what to do. It lists the sender, a counter that stops repeats, the action, fee limits, and the signature.
**Simple:** You write a request: what to do and how much fee to allow. You sign it, so the wallet knows it really came from you.

### EntryPoint (ERC-4337)
**Meaning:** The singleton contract every ERC-4337 wallet interacts with, handling UserOperation verification, execution, and nonce management.
**Usage:** "All UserOperations flow through the EntryPoint contract for validation and execution."
**Related:** ERC-4337, UserOperation, bundler
**Plain:** A single contract handles all actions for ERC-4337 wallets, checking if operations are allowed, running them, and keeping track of used commands.
**Simple:** A special box checks every action from a wallet, makes sure it's okay, does it, and keeps a list of what's already been done.

### Bundler (ERC-4337)
**Meaning:** An actor that collects UserOperations from the mempool, bundles them into a single transaction, and submits to the EntryPoint while earning compensation.
**Usage:** "Bundlers compete to include UserOperations efficiently and earn the paymaster fees."
**Related:** ERC-4337, UserOperation, mempool
**Plain:** A bundler gathers multiple user actions, combines them into one transaction, and sends it to the blockchain, getting paid for doing so.
**Simple:** A bundler collects several user requests, packs them into one message, and sends it to the blockchain, then gets a reward.

### Paymaster (ERC-4337)
**Meaning:** A contract/entity that sponsors gas for UserOperations, allowing users to pay fees in ERC-20 tokens or have fees covered entirely by a dApp.
**Usage:** "The paymaster sponsors gas for new users, enabling gasless onboarding."
**Related:** ERC-4337, gas sponsorship, UserOperation
**Plain:** A paymaster is a contract that pays the gas fee for a user's transaction. The user can pay in another token instead, or the app can cover it completely.
**Simple:** A game app pays the network fee for your move, so you can start playing without owning any coins for fees.

### WebAuthn / Passkey Wallet
**Meaning:** A wallet authenticated via WebAuthn (passkeys) using device biometrics and secure enclaves, replacing seed phrases with fingerprint/face authentication.
**Usage:** "Passkey wallets let users sign in with Face ID instead of managing a seed phrase."
**Related:** Biometric, WebAuthn, account abstraction
**Plain:** A wallet uses your device's fingerprint or face scan to log in, instead of a secret phrase. It keeps your keys safe in a secure part of the device.
**Simple:** You open your wallet with Face ID, not a password. Your phone holds your keys safely, like a vault.

### MPC Wallet (Multi-Party Computation)
**Meaning:** A wallet where key shares are distributed among multiple parties and signing occurs via cryptographic collaboration without any single party holding the full key.
**Usage:** "MPC wallets split key shares between the user, the app, and a recovery partner."
**Related:** Threshold signature, key shares, custody
**Plain:** An MPC wallet splits control of a key into shares held by different parties. They sign together using cryptographic math, so no single party ever holds the full key.
**Simple:** Three friends each hold a secret piece. To approve a payment, they run a joint calculation, so no friend ever sees the whole key.

### Threshold Signature Scheme (TSS)
**Meaning:** A cryptographic protocol where a threshold of participants collaboratively create a signature without revealing individual key shares, enabling distributed custody.
**Usage:** "The 2-of-3 threshold signature requires any two parties to co-sign a withdrawal."
**Related:** MPC, multisig, Schnorr
**Plain:** In a threshold signature scheme, several people each hold a key share. A set minimum, such as two of three, must cooperate to make one valid signature without revealing their shares.
**Simple:** Three friends hold key shares. Any two can approve a withdrawal together, but one friend alone can't, and nobody reveals their share.

### Shamir's Secret Sharing
**Meaning:** A secret sharing scheme splitting a seed into N shares where any K shares can reconstruct the secret, used for backup and recovery distributed storage.
**Usage:** "Shamir sharing splits the seed into 5 shares requiring any 3 to reconstruct."
**Related:** Threshold, backup, recovery
**Plain:** A secret is divided into parts and stored in different places. To recover it, you need a certain number of those parts, not all of them.
**Simple:** You split a treasure map into 5 pieces and hide them. To find the treasure, you need at least 3 pieces, not all 5.

### Cold Wallet / Cold Storage
**Meaning:** Storage of private keys entirely offline (hardware wallet, paper) disconnected from any network, minimizing attack surface for long-term holdings.
**Usage:** "Cold storage keeps the treasury keys on an air-gapped hardware device."
**Related:** Hardware wallet, hot wallet, offline signing
**Plain:** A cold wallet keeps private keys completely offline, such as on a hardware device or paper. This makes them much harder for online attackers to reach, so people use it for long-term holdings.
**Simple:** You keep your wallet's private key on paper in a drawer, not on your phone, so online hackers have no network path to it.

### Hot Wallet
**Meaning:** A wallet connected to the internet with keys accessible for signing, convenient for frequent use but exposed to online attacks.
**Usage:** "Hot wallets hold small operating balances for instant payments."
**Related:** Cold wallet, online wallet
**Plain:** A hot wallet is a digital wallet connected to the internet, allowing quick access to funds for frequent transactions, but it's more vulnerable to online threats.
**Simple:** You keep a little cash in your pocket for quick spending, but it's easier for thieves to steal than money in a safe.

### Air-Gapped Signing
**Meaning:** Signing transactions on an offline device and transmitting only the signature via QR/USB to an online broadcaster, never exposing the private key.
**Usage:** "Air-gapped signing uses QR codes to transfer unsigned transactions to the cold wallet."
**Related:** Hardware wallet, offline, cold storage
**Plain:** Air-gapped signing means an offline device signs a transaction. Only the signature leaves it, by QR code or USB, and an online device broadcasts it, so the private key never touches the internet.
**Simple:** An offline device scans a payment's QR code and signs it. You scan the result with your online phone, which sends it.

### Watch-Only Wallet
**Meaning:** A wallet that can view balances and addresses but cannot sign transactions, providing monitoring without key exposure.
**Usage:** "The watch-only wallet on accounting software tracks treasury balances without signing ability."
**Related:** Public key, monitoring, read-only
**Plain:** A watch-only wallet shows a wallet's balances and addresses but holds no private keys, so it can't sign or send transactions. People can monitor funds without exposing the keys.
**Simple:** An accountant opens a watch-only wallet to read balances. She tries to send coins, but it refuses because it lacks the secret key that approves payments.

### Key Rotation
**Meaning:** The process of replacing a wallet's signing key with a new one, typically possible in smart contract wallets but requiring asset migration in EOAs.
**Usage:** "Smart wallets support key rotation by updating the owner key without moving funds."
**Related:** Smart contract wallet, recovery, security hygiene
**Plain:** A smart wallet can change its secret code to a new one, keeping the same money safe. Regular wallets need to move funds when changing codes.
**Simple:** Your smart wallet gets a new secret code, like a new house key, but your money stays in the same safe.

### Signing Flow (Transaction Signing)
**Meaning:** The sequence from constructing a transaction, hashing it, signing with private key, and broadcasting the signed payload to the network.
**Usage:** "The signing flow displays decoded data on the hardware screen for user confirmation."
**Related:** Hardware wallet, ECDSA, broadcast
**Plain:** Signing flow is the sequence for approving a payment: build the transaction, shrink it to a short fingerprint, create a signature with your secret key, then send the signed transaction to the network.
**Simple:** After you approve the amount, your wallet stamps the payment with your secret key, which proves it's yours. It sends the stamped payment to the network.

### Blind Signing (Blind Sign)
**Meaning:** Signing a transaction hash without displaying or understanding its contents, a dangerous practice in hardware wallets that can hide malicious operations.
**Usage:** "Blind signing opaque calldata risks authorizing unintended token approvals."
**Related:** Clear signing, hardware wallet, security
**Plain:** Blind signing means approving a transaction without being able to read what it does. A hidden harmful action, like giving someone permission to spend your tokens, could be inside.
**Simple:** Your wallet screen shows only random characters. You tap approve anyway, not knowing it might give a stranger permission to spend your tokens.

### Clear Signing
**Meaning:** Displaying human-readable transaction details (recipient, amount, function) on the signing device before approval, preventing blind signing attacks.
**Usage:** "Clear signing shows the exact token transfer details on the hardware wallet screen."
**Related:** Blind signing, hardware wallet, verification
**Plain:** Clear signing means the signing device shows readable details, like the recipient and amount, before you approve. This helps you spot a wrong or unexpected transaction.
**Simple:** Your phone shows a message: 'Send 5 tokens to Alice.' You check it's correct, then tap approve.

### account nonce (transaction nonce)
**Meaning:** A per-account counter included in each transaction in account-model chains; transactions must use consecutive nonces, which orders them and prevents replay. A gap leaves later transactions pending.
**Usage:** "Nonce 41 is stuck, so everything after it is queued; replace it with a higher fee."
**Related:** nonce, transaction (blockchain transaction), account model vs UTXO model
**Plain:** An account nonce is a counter that numbers each transaction from an account. It keeps them in order and stops the same one being reused.
**Simple:** Like numbered cheques: cheque 42 cannot clear before 41, and each number works once.

### address (blockchain address)
**Meaning:** A public identifier that funds and calls are sent to, derived from a public key or a contract's creation data. On Ethereum it is a 20-byte hex string; Bitcoin uses several encoded formats.
**Usage:** "Double-check the checksum on that address before you send anything."
**Related:** Address Derivation, crypto wallet, transaction
**Plain:** A blockchain address is like an account number that others can send crypto to. It is made from a public key and is safe to share.
**Simple:** Like your email address: share it freely so people can send things, but only your password opens the inbox.

### browser extension wallet (injected wallet)
**Meaning:** A crypto wallet that runs as a browser extension and injects a provider object into web pages, letting dApps request accounts and signatures that the user approves in a pop-up. MetaMask is the best-known example.
**Usage:** "If no injected wallet is found, fall back to WalletConnect for mobile users."
**Related:** crypto wallet, dApp, Hot Wallet
**Plain:** A browser extension wallet is a crypto wallet added to your web browser. Websites can ask it to approve payments, and you confirm each one.
**Simple:** Like a card reader at the shop till that always asks you to confirm before charging.

### crypto wallet (wallet)
**Meaning:** Software or hardware that stores private keys, derives addresses and signs transactions. The coins themselves stay on the blockchain; the wallet controls them by holding the keys.
**Usage:** "Back up the seed phrase before funding the wallet."
**Related:** HD Wallet (Hierarchical Deterministic), Hardware Wallet, address, custodial vs non-custodial wallet
**Plain:** A crypto wallet keeps the secret keys that prove you own your coins and lets you approve payments. The coins themselves live on the blockchain.
**Simple:** Like a keyring: the money stays in the safe, but whoever holds the key controls it.

### custodial vs non-custodial wallet
**Meaning:** A custodial wallet is one where a provider such as an exchange holds the private keys for you; a non-custodial wallet keeps keys under the user's sole control, so the user bears full responsibility for backups.
**Usage:** "Onboarding uses a custodial wallet, then users can export to non-custodial later."
**Related:** crypto wallet, CEX (centralized exchange), Hot Wallet
**Plain:** With a custodial wallet, a company holds your secret keys for you. With a non-custodial one, only you hold them, and losing them means losing access.
**Simple:** Leaving your valuables in a hotel safe run by staff versus keeping them in your own lockbox.

### chain ID (EIP-155)
**Meaning:** A number identifying a specific EVM network, such as 1 for Ethereum mainnet. EIP-155 includes it in transaction signatures so a transaction signed for one chain cannot be replayed on another.
**Usage:** "The wallet rejected the request because the dApp sent chain ID 1 while the user was on the testnet."
**Related:** Hybrid / Cross-Chain Replay, account nonce (transaction nonce), EIP-712 (typed structured data signing)
**Plain:** A number that tells which blockchain network something is meant for. Signing it in stops a payment for one network being copied onto another.
**Simple:** Like a country code on a cheque, so a cheque written for one country's bank can't be cashed in another.

### checksum address (EIP-55)
**Meaning:** An Ethereum address written with mixed upper and lower case letters derived from its hash, so wallets can detect most typing or copying errors. Address bytes are unchanged; only the casing encodes the check.
**Usage:** "The import failed checksum validation, so someone mistyped a character in that address."
**Related:** crypto wallet (wallet), checksum (artifact checksum), Phishing / Address Poisoning
**Plain:** A way of writing a crypto address with specific capital letters so software can spot if a character was typed wrong.
**Simple:** Like the last digit of a bank card number, which lets the shop's machine catch a mistyped number.

### connect wallet (wallet connection)
**Meaning:** The dApp flow where the site asks the user's wallet for permission to read their accounts and current chain, usually via the injected provider or WalletConnect. Connecting grants visibility only; every transaction still needs separate approval.
**Usage:** "Gate the mint button behind connect wallet, and re-check the chain ID whenever the wallet switches networks."
**Related:** EIP-1193 provider (window.ethereum), WalletConnect, Sign-In with Ethereum (SIWE, EIP-4361), browser extension wallet (injected wallet)
**Plain:** The step where a crypto website asks your wallet app to share your address. It lets the site see your account but cannot move funds without asking again.
**Simple:** Like showing your library card at the desk: they know who you are, but still need your signature to lend anything.

### EIP-1193 provider (window.ethereum)
**Meaning:** The standard JavaScript interface that wallets expose to web pages, with a request({method, params}) call and events like accountsChanged and chainChanged. Libraries such as ethers and viem wrap it.
**Usage:** "Don't call the wallet directly; go through the EIP-1193 provider so any compliant wallet works."
**Related:** connect wallet (wallet connection), EIP-6963 (multi-wallet discovery), JSON-RPC, browser extension wallet (injected wallet)
**Plain:** A standard way for a crypto wallet in your browser to talk to websites, so any site can work with any compatible wallet.
**Simple:** Like a standard power socket: any plug that follows the shape works, whichever company made the appliance.

### EIP-191 (personal_sign)
**Meaning:** A standard for signing arbitrary messages by prefixing them with "\x19Ethereum Signed Message:\n" and the length before hashing. The prefix ensures a signed message can never be a valid transaction.
**Usage:** "Login uses personal_sign on a nonce string, so a stolen signature can't be replayed as a transaction."
**Related:** EIP-712 (typed structured data signing), Digital signature, Sign-In with Ethereum (SIWE, EIP-4361)
**Plain:** A standard way for a wallet to sign a plain text message. A fixed label is added first so the signature can't be misused as a payment.
**Simple:** Like stamping "for identification only" on a photocopy of your passport so nobody can use it for anything else.

### EIP-712 (typed structured data signing)
**Meaning:** A standard for signing structured data with named, typed fields and a domain separator (contract, chain ID, version). Wallets can show users readable fields instead of an opaque hash, and signatures cannot be reused across apps.
**Usage:** "Switch the order signatures to EIP-712 so users see the token, amount and expiry in the wallet popup."
**Related:** EIP-191 (personal_sign), ERC-2612 (Permit), chain ID (EIP-155), Wallet Drain / Signature Drain (Permit Phishing)
**Plain:** A standard that lets wallets show you exactly what you are signing, field by field, and ties the signature to one app and network.
**Simple:** Like signing a filled-in form with labelled boxes instead of a blank page of gibberish.

### meta-transaction (gasless transaction)
**Meaning:** A pattern where the user signs an intent off-chain and a relayer submits it on-chain and pays the gas, so users need no native token. Implemented via forwarders like ERC-2771, permit signatures or account abstraction paymasters.
**Usage:** "Onboarding uses meta-transactions so new users can mint without first buying ETH for gas."
**Related:** ERC-2771 (trusted forwarder), relayer, Paymaster (ERC-4337), ERC-2612 (Permit)
**Plain:** A way to use a blockchain app without paying the network fee yourself. You sign what you want, and a service sends it and pays the fee.
**Simple:** You sign a parcel form and the shop pays the postage for you.

### JSON keystore (encrypted key file)
**Meaning:** A JSON file holding a private key encrypted with a password through a key derivation function such as scrypt and AES. Tools like geth, Foundry and ethers can import and decrypt it.
**Usage:** "Store the deployer as a JSON keystore and enter the password at deploy time, never as plaintext in .env."
**Related:** Private Key, Seed Phrase, KDF (key derivation function), deployer key management (private key management)
**Plain:** A file that stores a crypto private key locked with a password, so the file alone is useless to a thief.
**Simple:** Like a safe you can carry around: having the box isn't enough without the combination.

### deployer key management (private key management)
**Meaning:** Practices for protecting keys that deploy and own smart contracts: hardware wallets, encrypted keystores, separate hot deployer and cold admin keys, and transferring ownership to a multisig after deployment.
**Usage:** "After deploy, the script transfers ownership to the Safe so a leaked deployer key can't touch the protocol."
**Related:** JSON keystore (encrypted key file), Multisig (Multi-signature), Hardware Wallet, Safe (Gnosis Safe)
**Plain:** How teams keep the secret keys that control their blockchain programs safe, often by locking them in hardware and handing control to a group.
**Simple:** Like a builder handing the master keys to the building's owners' committee instead of keeping them on a hook in the van.

### relayer
**Meaning:** An off-chain service that takes users' signed messages and submits them as on-chain transactions, paying gas and handling nonces and retries. Used for meta-transactions, bridges and account abstraction bundlers.
**Usage:** "The relayer's hot wallet ran dry overnight, so every gasless claim was stuck in the queue."
**Related:** meta-transaction (gasless transaction), ERC-2771 (trusted forwarder), Bundler (ERC-4337)
**Plain:** A service that sends signed requests to the blockchain on someone else's behalf and pays the fees to do it.
**Simple:** Like a messenger who carries your signed note to the office and pays the entry fee at the door.

### Safe (Gnosis Safe)
**Meaning:** The most widely used smart contract wallet for multisig, requiring M of N owner signatures to execute a transaction. Teams and DAOs use it to hold treasuries and admin rights, with modules and guards for extra rules.
**Usage:** "Admin rights sit in a 3-of-5 Safe, so one compromised laptop can't upgrade the contract."
**Related:** Multisig (Multi-signature), Smart Contract Wallet, DAO treasury, deployer key management (private key management)
**Plain:** A popular crypto wallet that needs several people to approve a payment before it goes through.
**Simple:** Like a bank account that needs three of five directors to sign every cheque.

### self-custody
**Meaning:** Holding your own private keys so only you control your crypto assets, instead of trusting an exchange or custodian. It removes counterparty risk but makes key backup and security your responsibility.
**Usage:** "Move long-term holdings to self-custody on a hardware wallet; the exchange account is only for trading."
**Related:** custodial vs non-custodial wallet, Seed Phrase, Hardware Wallet
**Plain:** Keeping control of your crypto yourself instead of leaving it with a company. Nobody can freeze it, but nobody can recover it if you lose the key.
**Simple:** Keeping cash in your own safe at home rather than in a bank: full control, but lose the key and it's gone.

### Sign-In with Ethereum (SIWE, EIP-4361)
**Meaning:** A standard login flow where the user signs a formatted message containing the domain, address, nonce and expiry with their wallet, and the server verifies the signature to create a session. It replaces passwords with wallet ownership.
**Usage:** "We verify the SIWE message server-side and check the nonce and domain before issuing the session cookie."
**Related:** EIP-191 (personal_sign), connect wallet (wallet connection), cookie-based authentication (session authentication), nonce
**Plain:** A way to log into a website by signing a message with your crypto wallet, instead of using a password.
**Simple:** Like getting into a members' club by signing a guestbook entry that only your pen can produce.

### stuck transaction (speed up, cancel)
**Meaning:** A pending transaction that won't confirm, usually because its fee is too low, and that blocks later transactions with higher nonces. It is fixed by resending with the same nonce and a higher fee: same payload to speed up, a zero-value self-transfer to cancel.
**Usage:** "Your approve is stuck at nonce 41; send a cancel with the same nonce and higher priority fee."
**Related:** account nonce (transaction nonce), Base Fee (EIP-1559), Mempool (Memory Pool)
**Plain:** A blockchain payment that sits waiting because the fee offered was too low. You fix it by sending a replacement with a bigger fee.
**Simple:** Like a letter with too little postage stuck at the sorting office; you send a new one with proper stamps to take its place.

### WalletConnect
**Meaning:** An open protocol that connects dApps to wallets on other devices through an encrypted relay, usually started by scanning a QR code or a deep link. The wallet keeps the keys and approves each request.
**Usage:** "Desktop users without an extension can scan the WalletConnect QR with their phone wallet."
**Related:** connect wallet (wallet connection), EIP-1193 provider (window.ethereum), Hot Wallet
**Plain:** A standard that lets a crypto website on your computer talk to the wallet app on your phone, usually by scanning a QR code.
**Simple:** Like pairing headphones: scan once, and your phone and the website can talk securely.

### CoinJoin
**Meaning:** A Bitcoin privacy technique where many users combine their inputs into one transaction with equal-value outputs, making it hard to link which input paid which output. No party takes custody of the coins.
**Usage:** "The chain analysis flagged those UTXOs because they came out of a CoinJoin round."
**Related:** UTXO (unspent transaction output), stealth address
**Plain:** A way for several Bitcoin users to bundle their payments into one, so outsiders can't easily tell whose money went where.
**Simple:** Ten people put identical banknotes into one hat and each takes one out; nobody can trace which note was whose.

### EIP-6963 (multi-wallet discovery)
**Meaning:** A standard where each browser wallet announces itself through window events with its name, icon and EIP-1193 provider, so dApps can list every installed wallet instead of fighting over the single window.ethereum slot.
**Usage:** "With EIP-6963 the modal shows both installed wallets rather than whichever extension loaded last."
**Related:** EIP-1193 provider (window.ethereum), browser extension wallet (injected wallet), connect wallet (wallet connection)
**Plain:** A standard that lets a website see every crypto wallet installed in your browser, so you can pick one instead of the browser choosing for you.
**Simple:** Like a hotel lobby where every taxi waits in line with its sign up, instead of the first one grabbing every guest.

### embedded wallet (wallet-as-a-service)
**Meaning:** A crypto wallet built into an app and created at sign-up with an email or social login, with keys split by MPC or held in secure enclaves. Users skip seed phrases and extensions, trading some control for convenience.
**Usage:** "New players get an embedded wallet on email login and can export the key later if they want self-custody."
**Related:** MPC Wallet (Multi-Party Computation), self-custody, Account Abstraction, custodial vs non-custodial wallet
**Plain:** A crypto wallet that an app creates for you automatically when you sign up with your email, so you never deal with secret recovery words.
**Simple:** Like a store card that comes with your account: no separate wallet to set up before you can pay.

### PSBT (Partially Signed Bitcoin Transaction, BIP 174)
**Meaning:** A standard format for a Bitcoin transaction that is not yet fully signed, carrying the inputs, scripts and signatures collected so far. It lets wallets, hardware signers and multisig participants pass a transaction around for signing.
**Usage:** "Export the PSBT, sign it on the hardware wallet, then import it back to broadcast."
**Related:** Multisig (Multi-signature), Hardware Wallet, UTXO (unspent transaction output)
**Plain:** A file format for a Bitcoin payment that still needs one or more signatures, so it can be passed between devices or people to sign.
**Simple:** Like a contract passed around the office for each person to sign before it's sent off.

### approval revocation (revoke approvals)
**Meaning:** Setting an old token allowance back to zero so a contract can no longer spend your tokens. It limits damage if an approved contract is later exploited or turns out to be malicious.
**Usage:** "After the router exploit, tell users to revoke approvals for the old contract right away."
**Related:** Allowance (Approval), Approval Phishing, ERC-2612 (Permit), Wallet Drain / Signature Drain (Permit Phishing)
**Plain:** Cancelling the permission you once gave an app to spend your crypto tokens, so it can't take them later.
**Simple:** Like cancelling a standing order at your bank for a gym you no longer use.

### signature components (v, r, s)
**Meaning:** The three values making up an Ethereum ECDSA signature: r and s from the elliptic curve math, and v, a recovery id that lets ecrecover derive the signer's public key. Contracts check s is in the lower half to prevent malleability.
**Usage:** "Split the signature into v, r, s before calling ecrecover, and reject high-s values."
**Related:** ECDSA (Elliptic Curve Digital Signature Algorithm), Selector / Signature Malleability (ECDSA), Digital signature
**Plain:** The three numbers that make up a digital signature on Ethereum. Together they prove who signed and let anyone work out the signer's address.
**Simple:** Like a signature, a date and a witness stamp on a document: together they prove who signed.

### stealth address
**Meaning:** A one-time receiving address derived from a recipient's published public key and a random value chosen by the sender, so payments cannot be linked to the recipient's known identity. Only the recipient can detect and spend them.
**Usage:** "Donations go to stealth addresses, so observers can't total up what the main address received."
**Related:** CoinJoin, zero-knowledge proof (ZKP, ZK proof), Private Key
**Plain:** A fresh, single-use address created for each payment to you, so others can't see all your payments in one place.
**Simple:** Like giving each sender a different PO box number that only you can open, all secretly yours.

### vanity address
**Meaning:** A crypto address with a chosen prefix or pattern, found by generating huge numbers of keys until one matches. Weak generators have been exploited to recover private keys, and look-alike addresses are used in address poisoning.
**Usage:** "Don't trust that vanity address; the generator it used had a weak random seed."
**Related:** Phishing / Address Poisoning, Private Key, CREATE / CREATE2
**Plain:** A crypto address picked to contain a recognizable word or pattern, found by trying random keys until one fits.
**Simple:** Like buying a personalised car number plate, except you get it by rolling dice millions of times.

### x402 (HTTP 402 payments)
**Meaning:** An open protocol that uses HTTP status 402 for machine-readable payments. The server states its price, the client retries with a signed payment, and the server or a facilitator verifies and settles it, often in stablecoins. It is aimed at APIs and software agents.
**Usage:** "Put the report endpoint behind x402 so agents can pay per request without an account."
**Related:** USDC and USDT, ERC-8004, EIP-712, relayer
**Plain:** A way for programs to pay for a web page or service automatically, without signing up first.
**Simple:** A turnstile that names its price and opens as soon as you drop in the coin.

### EIP-5792 (wallet_sendCalls, atomic batching)
**Meaning:** A wallet interface that lets an app submit several calls together, ask which capabilities the wallet supports and track the batch's status. Approve and swap can become one confirmation, but apps need a fallback for wallets without it.
**Usage:** "Check wallet_getCapabilities, then send approve and deposit in one wallet_sendCalls batch."
**Related:** EIP-1193 provider, account abstraction, EIP-7702, paymaster
**Plain:** An app can hand your wallet several steps at once, so you confirm just one time.
**Simple:** Signing one delivery note for five parcels instead of one note for each.

### ERC-1271 (contract signature validation, isValidSignature)
**Meaning:** A standard function through which a smart contract confirms whether a signature is valid for it. Apps that only use ecrecover reject smart contract wallets, because a contract address has no private key of its own.
**Usage:** "Login fails for Safe users because we never call ERC-1271."
**Related:** smart contract wallet, ecrecover, Safe, ERC-6492
**Plain:** A way to check a signature from a wallet that is itself a program and not a single key.
**Simple:** Phoning a company to ask whether a letter was authorised, instead of comparing one person's handwriting.

### ERC-6492 (signatures for undeployed accounts)
**Meaning:** A signature wrapper that lets apps verify messages from a smart account that has a known address but is not deployed yet. It includes the deployment data, so a verifier can simulate deployment and then run the ERC-1271 check.
**Usage:** "New passkey users can't sign in until we support ERC-6492, their account isn't deployed yet."
**Related:** ERC-1271, smart contract wallet, CREATE / CREATE2
**Plain:** It lets apps check signatures from a wallet that has an address but does not yet exist on the chain.
**Simple:** Accepting mail for a house still on the drawing board because the building plans are attached.

### modular smart account (ERC-7579)
**Meaning:** A smart contract wallet whose features, such as validators, executors, hooks and fallback handlers, are installable modules. ERC-7579 standardises their interface so modules can work across wallet vendors; a malicious module can take over the account.
**Usage:** "Install the session key validator as an ERC-7579 module instead of forking the wallet."
**Related:** smart contract wallet, session key, ERC-4337, account abstraction
**Plain:** A wallet that can be extended with add-ons. Each add-on has to be trusted, because it may gain control.
**Simple:** A pocketknife with swappable tools, one of which could cut you if badly made.

### xpub (extended public key)
**Meaning:** A BIP-32 public key plus chain code from which all non-hardened child addresses can be derived without private keys. It enables watch-only wallets and shop payment addresses, but anyone who has it can see the related transaction history.
**Usage:** "Give the shop server the xpub, never the seed, so it can create addresses but not spend."
**Related:** BIP-32, watch-only wallet, HD wallet, output descriptor
**Plain:** A key that can create and watch your receiving addresses but cannot spend. Sharing it reveals your history.
**Simple:** A window onto your letterbox: others can see all your post but cannot take it.

### output descriptor (Bitcoin wallet descriptor)
**Meaning:** A text string that states exactly which scripts and keys a Bitcoin wallet uses, including derivation paths and a checksum. For a multisig wallet, back it up beside the seeds, since seeds alone may not show how to rebuild the addresses.
**Usage:** "Save the output descriptor with the multisig backup, not just the seed phrases."
**Related:** xpub, Miniscript, multisig, BIP-32
**Plain:** A line of text that explains how a Bitcoin wallet is built, so it can be restored properly.
**Simple:** Keeping the assembly instructions in the same box as the furniture parts.

### MuSig2 and FROST (Schnorr multi-party signing)
**Meaning:** Protocols that let several parties create one ordinary Schnorr signature. MuSig2 requires every participant, while FROST needs only a chosen threshold. On chain the result looks like a single signer, which saves space and improves privacy.
**Usage:** "Use FROST for the three-of-five treasury key and MuSig2 where both parties always sign."
**Related:** Schnorr, Taproot, threshold signature scheme, multisig
**Plain:** Several people sign together, but outsiders see only one normal signature.
**Simple:** A band whose members each play one note, while the audience hears a single chord.

### coin selection (UTXO selection, change output)
**Meaning:** How a wallet chooses which unspent outputs to use as inputs, sending any excess back in a change output. The choice affects fees and privacy, because inputs spent together appear to share an owner.
**Usage:** "Tune coin selection to avoid creating change when an exact match exists."
**Related:** UTXO, address clustering, dust limit, PSBT
**Plain:** The wallet picks which pieces of bitcoin to spend and gets change back.
**Simple:** Choosing notes and coins from your purse: exact money leaves no change jingling in your pocket.

### dust limit (dust output)
**Meaning:** The value below which nodes normally refuse to relay a Bitcoin output, because spending it would cost a large share of its worth or more. The threshold is a relay policy, not a consensus rule, and depends on the output type. Wallets normally add such tiny change to the fee instead.
**Usage:** "The change is below the dust limit, so the wallet adds it to the miner fee."
**Related:** UTXO, coin selection, Dust Attack, transaction fee
**Plain:** The smallest amount the network will normally pass along. Anything less is hardly worth the cost of spending it.
**Simple:** Posting a one-cent coin in an envelope that needs a full-price stamp.

### silent payments (BIP 352)
**Meaning:** A Bitcoin protocol with one reusable public address from which each sender derives a unique on-chain address, without contacting the recipient. It improves privacy, but receiving wallets must scan transactions, which takes more work.
**Usage:** "Put a silent payments address on the donation page so gifts can't be linked to each other."
**Related:** stealth address, xpub, Taproot, address clustering
**Plain:** You can publish one address, yet every payment lands at a different hidden one.
**Simple:** A single published phone number that rings a different secret phone for each caller.

### derivation path
**Meaning:** A string such as m/44'/60'/0'/0/0 that tells a hierarchical deterministic wallet which child key to compute from the seed. The same seed with a different path gives different addresses.
**Usage:** "The balance shows zero after restore, the other wallet used a different derivation path."
**Related:** HD wallet (hierarchical deterministic), BIP-32, BIP-44, seed phrase
**Plain:** One backup phrase can produce many accounts. The path says which one you mean.
**Simple:** A building, floor and door number: the same building holds many flats, and a wrong number opens a different one.

### entropy (wallet entropy)
**Meaning:** The randomness used to create a seed or private key, measured in bits. A BIP-39 phrase of 12 words encodes 128 bits, and weak random number generators make keys that can be guessed.
**Usage:** "Never roll your own entropy for key generation, use the system's secure random source."
**Related:** seed phrase, BIP-39, private key, brain wallet
**Plain:** It is how unpredictable the secret behind a wallet is. More real randomness means nobody can guess it.
**Simple:** A lock code picked by shuffling cards well is safe. One based on your birthday is not.

### key pair
**Meaning:** A private key together with the public key derived from it. The private key signs, anyone can check signatures with the public key, and blockchain addresses are usually derived from the public key.
**Usage:** "Generate a fresh key pair for the deployer and fund only what it needs."
**Related:** private key, public key, address derivation, ECDSA (Elliptic Curve Digital Signature Algorithm)
**Plain:** Two linked keys: a secret one for approving actions and a shareable one for checking them.
**Simple:** A personal seal you keep locked away, and a printed sample that lets anyone confirm a stamp is yours.

### MetaMask
**Meaning:** A widely used wallet, available as a browser extension and mobile app, for Ethereum and other EVM chains, with support expanded to some non-EVM networks. It injects a provider that web apps use to request accounts and signatures.
**Usage:** "Test the flow in MetaMask and one mobile wallet, they handle chain switching differently."
**Related:** browser extension wallet (injected wallet), EIP-1193 provider (window.ethereum), WalletConnect, self-custody
**Plain:** A popular app that holds your crypto keys and lets websites ask you to approve actions.
**Simple:** A key ring in your browser: a site can ask you to unlock something, and you decide whether to turn the key.

### Phantom
**Meaning:** A self-custody wallet, as a browser extension and mobile app, that became popular on Solana and also supports other chains. Web apps connect to it to request signatures.
**Usage:** "The Solana adapter finds Phantom fine, but we still need a fallback for other wallets."
**Related:** Solana (SOL), browser extension wallet (injected wallet), signature request, SPL token (Solana Program Library token)
**Plain:** A well-known wallet app for holding coins and approving actions, especially on the Solana blockchain.
**Simple:** A card holder first made for one city's transit pass that later got slots for other cities' cards.

### Ledger and Trezor
**Meaning:** Two well-known makers of hardware wallets, small devices that keep private keys isolated from the computer and require confirmation on the device to sign. Users should check transaction details on its screen.
**Usage:** "Each signer on the multisig uses a Ledger or Trezor, no hot keys."
**Related:** hardware wallet, blind signing (blind sign), clear signing, cold wallet / cold storage
**Plain:** These are brands of pocket devices that guard your crypto keys away from your computer.
**Simple:** A separate stamp that stays in your pocket: the computer prepares the paper, but only your device stamps it.

### seed phrase backup (metal backup)
**Meaning:** An offline copy of recovery words, on paper or stamped into metal, kept where fire, water or loss are unlikely to destroy it. Anyone who reads it can take the funds, so it is never photographed or typed into websites.
**Usage:** "Put the metal backup in a separate location from the hardware wallet."
**Related:** seed phrase, wallet recovery (restore wallet), Shamir's Secret Sharing, passphrase (BIP-39 optional)
**Plain:** A safe written copy of the secret words that can bring your wallet back if the device is gone.
**Simple:** A spare house key in a fireproof box: it saves you when the first is lost, and opens the door for whoever finds it.

### wallet recovery (restore wallet)
**Meaning:** Rebuilding access on a new device, usually by entering the seed phrase, which regenerates the same keys. Passphrase and derivation path must also match, and smart accounts may use guardians instead.
**Usage:** "Do a test restore before moving real funds into that wallet."
**Related:** seed phrase, derivation path, social recovery wallet, guardian (recovery guardian)
**Plain:** Getting your wallet back after losing a phone or computer, using your backup.
**Simple:** Your coins were never inside the phone. With the backup words, a new phone can cut the same keys again.

### guardian (recovery guardian)
**Meaning:** A person, device or service that a smart account trusts to help restore access, typically by approving a key change with a threshold of other guardians. Guardians cannot spend funds on their own in a well-designed setup.
**Usage:** "Add your second device and a colleague as guardians, with two of three to recover."
**Related:** social recovery wallet, smart contract wallet, account abstraction, key rotation
**Plain:** A trusted helper who can confirm it's really you when you lose your key.
**Simple:** Two friends who can both vouch for you to a locksmith, though neither can enter your home alone.

### spending limit (wallet spending policy)
**Meaning:** A rule in a smart account that caps how much a key or module can spend, per transaction or time window. Larger amounts need more signatures or a delay, which limits the damage from one stolen key.
**Usage:** "Give the ops key a daily spending limit, anything bigger goes through the multisig."
**Related:** session key, smart contract wallet, modular smart account (ERC-7579), Safe (Gnosis Safe)
**Plain:** A cap on how much can go out without extra approval.
**Simple:** A child's card lets them buy lunch, but a bicycle needs a parent to agree.

### token approval prompt (spending cap request)
**Meaning:** The wallet dialog shown when an app asks to let a contract spend your tokens, showing the spender and amount. Check both, since an unlimited or unfamiliar approval can be used to take the tokens later.
**Usage:** "Users abandon at the approval prompt, ask for the exact amount instead of unlimited."
**Related:** allowance (approval), infinite approval (unlimited allowance), approval revocation (revoke approvals), Permit2
**Plain:** Your wallet asks whether a program may take some of your coins, and up to how much.
**Simple:** Signing a direct debit form: read who may withdraw and what the maximum is before signing.

### signature request
**Meaning:** A wallet popup asking the user to sign a message or transaction with their key. Signing a message costs no gas but can still authorize orders or token spending, so its content matters.
**Usage:** "Use typed data for the signature request so users can actually read what they're approving."
**Related:** EIP-712 (typed structured data signing), EIP-191 (personal_sign), blind signing (blind sign), wallet drain / signature drain (permit phishing)
**Plain:** Your wallet asks you to approve something with your secret key. Even a free signature can have costly effects.
**Simple:** Someone hands you a paper to sign. It costs nothing to sign, but it could be a contract.

### user rejected request (error 4001)
**Meaning:** The provider error defined by EIP-1193 that a wallet returns when the user declines a connection, signature or transaction. Apps should treat it as a normal outcome, not a failure to retry automatically.
**Usage:** "Don't log 4001 as an incident, the user just clicked reject."
**Related:** EIP-1193 provider (window.ethereum), signature request, connect wallet (wallet connection)
**Plain:** The code a website gets when you press "no" in your wallet.
**Simple:** A guest declines dessert: note it and move on instead of offering it again and again.

### account switching (accountsChanged event)
**Meaning:** The wallet provider's accountsChanged event fires when the user changes or disconnects accounts. The app must refresh balances, permissions and sessions, or it may act on the previous account's data.
**Usage:** "The UI still shows the old balance after switching, we're not listening to accountsChanged."
**Related:** EIP-1193 provider (window.ethereum), connect wallet (wallet connection), Sign-In with Ethereum (SIWE, EIP-4361), wrong network error
**Plain:** When you pick a different account in your wallet, the website has to notice and update what it shows.
**Simple:** A hotel desk should check your new room key, not keep charging the previous guest's room.

### add network (wallet_addEthereumChain)
**Meaning:** A wallet method, defined by EIP-3085, through which an app asks to add an EVM chain with its chain ID, RPC URL, name and currency. The user approves it, and a malicious RPC URL can show false data.
**Usage:** "If switching fails with unknown chain, fall back to wallet_addEthereumChain."
**Related:** chain ID (EIP-155), wrong network error, RPC node provider (node-as-a-service), EIP-1193 provider (window.ethereum)
**Plain:** A website asks your wallet to learn about a new blockchain, and you say yes or no.
**Simple:** Adding a new radio station by its frequency: check who gave you the number before trusting what you hear.

### ENS reverse record (primary name)
**Meaning:** An ENS setting that maps an address back to a name, which apps show instead of the hex string. The app should verify that the name also resolves forward to the same address.
**Usage:** "Set your primary name so the leaderboard shows it instead of 0x followed by noise."
**Related:** ENS (Ethereum Name Service), address (blockchain address), checksum address (EIP-55), phishing / address poisoning
**Plain:** ENS gives wallet addresses readable names. This setting picks which name is shown for your address.
**Simple:** Caller ID: the phone shows a name for a number, and you confirm that calling the name reaches that number.

### memo (destination tag)
**Meaning:** An extra identifier required on some chains when sending to an exchange, which uses one shared address for many customers. Leaving it out can delay or lose the credit until support intervenes.
**Usage:** "The deposit arrived without a destination tag, so the exchange can't tell whose it is."
**Related:** deposit address, CEX (centralized exchange), custodial vs non-custodial wallet
**Plain:** A reference number that tells the exchange which customer the money is for.
**Simple:** Sending a bank transfer to a big company: without your invoice number, they can't tell who paid.

### deposit address
**Meaning:** An address an exchange or service shows you for incoming funds, controlled by the service. It is specific to an asset and network, and sending something unsupported there can lose it.
**Usage:** "Double check the network on the deposit address page before you send."
**Related:** memo (destination tag), address (blockchain address), custodial vs non-custodial wallet, BEP-20 and TRC-20
**Plain:** The place you send coins to add them to your account at a company. They hold the key, not you.
**Simple:** A bank's night deposit slot: you drop money in, and the bank credits your account.

### hot, warm and cold wallet split (treasury custody)
**Meaning:** A custody setup that keeps small operating balances in online hot wallets, a buffer in warm wallets needing extra approval, and most funds in offline cold storage. A compromise then reaches only part of the funds.
**Usage:** "Keep two days of withdrawals hot and sweep the rest to cold."
**Related:** hot wallet, cold wallet / cold storage, multisig (multi-signature), DAO treasury
**Plain:** Money is split by how quickly it must be reachable. The more there is, the harder it is to get at.
**Simple:** Cash in your pocket, some in a locked drawer and savings in a bank vault.

### qualified custodian (institutional custody)
**Meaning:** A regulated institution, as defined by local law, that safeguards client assets with required controls and segregation. Funds and institutions may be obliged to use one, and clients depend on it rather than holding keys.
**Usage:** "Legal says the fund's assets have to sit with a qualified custodian, not in our multisig."
**Related:** custodial vs non-custodial wallet, self-custody, HSM (hardware security module), proof of reserves (PoR)
**Plain:** A licensed company that looks after crypto for others under official rules.
**Simple:** Storing valuables in a supervised safe deposit company instead of under your own floorboards.

### HSM (hardware security module)
**Meaning:** A tamper-resistant device that generates and holds keys and signs inside its boundary, so services never handle the raw key. Exchanges and custodians add policies on what it may sign, and must check that it supports the curve their chain uses.
**Usage:** "The hot wallet signs through the HSM, which refuses anything above the limit."
**Related:** cloud KMS signing, MPC wallet (multi-party computation), secp256k1, trusted execution environment (TEE, SGX)
**Plain:** An HSM, or hardware security module, is a locked machine that uses secret keys without ever handing them out.
**Simple:** A stamping machine sealed in a case: you pass in documents, but you can never take the stamp out.

### cloud KMS signing
**Meaning:** Signing transactions with a key held in a cloud key management service, where the application sends a digest and gets a signature back. Access rules and audit logs then become the main protection.
**Usage:** "Move the relayer to KMS signing so the private key isn't in an environment variable."
**Related:** HSM (hardware security module), relayer, deployer key management (private key management), secp256k1
**Plain:** KMS, or key management service, keeps the secret key in a provider's system, and your program only asks it to sign.
**Simple:** Asking a notary to stamp your papers: you get the stamp's mark, never the stamp itself.

### brain wallet
**Meaning:** A key derived from a phrase a person memorizes, often by hashing it. Human-chosen phrases are predictable, and attackers search for them automatically, so funds are frequently stolen.
**Usage:** "Don't use a brain wallet from a song lyric, bots drain those."
**Related:** entropy (wallet entropy), private key, seed phrase, key pair
**Plain:** A wallet whose secret is a sentence you made up and remember. It is much easier to guess than it feels.
**Simple:** Using a famous movie quote as the code to your safe: millions of people know it.

### paper wallet
**Meaning:** A private key or seed printed or written on paper, often with QR codes, as offline storage. It is rarely recommended now because of insecure generation, physical damage and risky spending, where leftover change can be mishandled.
**Usage:** "Sweep the old paper wallet into the hardware wallet instead of sending part of it."
**Related:** cold wallet / cold storage, WIF (Wallet Import Format), change address, seed phrase
**Plain:** Your secret key written on a sheet of paper. It is offline, but fragile and easy to misuse.
**Simple:** A treasure map on a napkin: nobody can hack it, but coffee, fire or a curious visitor can ruin you.

### WIF (Wallet Import Format)
**Meaning:** A Base58Check text encoding of a Bitcoin private key, with a version byte, optional compression flag and checksum. Mainnet keys start with 5, K or L, and whoever has the string controls the funds.
**Usage:** "The tool expects a WIF, not the raw hex key."
**Related:** private key, paper wallet, Bech32 address (bc1 address), secp256k1
**Plain:** A compact written form of a Bitcoin secret key that wallet programs can read and check for typos.
**Simple:** A long code with a built-in check digit, like on a bank card, so a mistyped character gets caught.

### burner wallet (throwaway wallet)
**Meaning:** A separate wallet holding only small amounts, used for untrusted mints, new apps or testing. If a site tricks it into a bad approval, the main holdings are not exposed.
**Usage:** "Mint with a burner and move the NFT to cold storage afterwards."
**Related:** hot wallet, wallet drain / signature drain (permit phishing), self-custody, approval phishing
**Plain:** A spare wallet with little in it for risky places.
**Simple:** Taking only a bit of cash into a crowded street fair and leaving your real wallet at home.

### change address
**Meaning:** In Bitcoin, an address belonging to the sender that receives what is left after paying, since each spent output is consumed whole. Wallets generate fresh ones automatically.
**Usage:** "The second output isn't another recipient, it's the change address."
**Related:** UTXO (unspent transaction output), coin selection (UTXO selection, change output), address reuse, HD wallet (hierarchical deterministic)
**Plain:** When you pay with more than needed, the rest comes back to a new address of yours.
**Simple:** Paying for a 7 coffee with a 10 note: the 3 returns to your own pocket.

### address reuse
**Meaning:** Using one Bitcoin address for many payments, which links those transactions and balances to one owner for anyone watching. Wallets avoid it by giving a new address each time.
**Usage:** "Generate a new invoice address per order, address reuse exposes our whole revenue."
**Related:** change address, address clustering, silent payments (BIP 352), xpub (extended public key)
**Plain:** Getting paid at the same address again and again lets others add up what you receive.
**Simple:** Using one public tip jar with a glass wall: everyone can watch it fill and count your earnings.
