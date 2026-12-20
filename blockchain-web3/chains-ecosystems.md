# Chains & Ecosystems

Terms for the major blockchains, networks and the ecosystems built around them.

### Bitcoin (BTC)
**Meaning:** The first cryptocurrency, launched in 2009, and the proof-of-work blockchain that runs it. It uses a UTXO model, a capped supply of 21 million coins, and a deliberately limited scripting language.
**Usage:** "We settle on Bitcoin for treasury but run the app logic on an L2 with cheaper fees."
**Related:** Proof of Work (PoW), UTXO, cryptocurrency, Hash Rate
**Plain:** Bitcoin is the first digital currency that runs without a bank. Thousands of computers keep a shared record of who owns which coins.
**Simple:** Like a public notebook copied to thousands of houses, so nobody can secretly rewrite who paid whom.

### Ethereum (ETH, ether)
**Meaning:** A public blockchain that runs smart contracts on the Ethereum Virtual Machine, with ether (ETH) as its native currency for paying gas. It has used proof of stake since 2022.
**Usage:** "The contract is deployed on Ethereum mainnet, but most users reach it through an L2."
**Related:** EVM, smart contract, Proof of Stake (PoS), Gas
**Plain:** Ethereum is a shared worldwide computer where people run small programs that handle money. Its own currency, ether, pays for running them.
**Simple:** Like a vending machine everyone can use and inspect; you pay a coin, and it follows its rules exactly.

### UTXO (unspent transaction output)
**Meaning:** A discrete chunk of coins created by a transaction output and not yet spent. In UTXO chains such as Bitcoin, a wallet's balance is the sum of its UTXOs, and each spend consumes whole outputs and creates new ones, including change.
**Usage:** "The wallet had to merge forty tiny UTXOs, so the transaction was huge and the fee went up."
**Related:** Bitcoin, coin selection, account model vs UTXO model, transaction
**Plain:** In some cryptocurrencies, money is tracked as separate unspent pieces rather than one balance. Spending uses up whole pieces and hands back change.
**Simple:** Paying 7 with a 10 banknote: the 10 is used up and you get a new 3 as change.

### Bitcoin Script (Script)
**Meaning:** Bitcoin's small, stack-based, deliberately non-Turing-complete language for locking and unlocking coins. A spending input's unlocking script and the output's locking script must together evaluate to true for the spend to be valid.
**Usage:** "That output uses a 2-of-3 multisig locking script, so we need two signatures in the witness."
**Related:** UTXO (unspent transaction output), Multisig (Multi-signature), Taproot, SegWit (Segregated Witness)
**Plain:** Bitcoin Script is the simple built-in language that sets the conditions for spending bitcoin, such as which signatures are needed. A payment is only valid if it meets those conditions.
**Simple:** A lockbox with a rule taped on it: open only with two of these three keys. Script is how Bitcoin writes that rule.

### coinbase transaction (generation transaction)
**Meaning:** The first transaction in every block, created by the miner, which has no real inputs and pays out the new block subsidy plus the block's transaction fees. Its outputs cannot be spent until 100 blocks later.
**Usage:** "The pool payout is in the coinbase transaction, so it stays locked until it hits 100 confirmations."
**Related:** Block Reward, Mining Pool, Transaction Fee (Block Fee), Proof of Work (PoW)
**Plain:** The coinbase transaction is the first entry in each new Bitcoin block. It creates brand-new coins and pays them, plus the fees, to whoever produced the block.
**Simple:** Like a clerk who finishes each ledger page and writes its first line paying themselves a set bonus plus that page's fees.

### ENS (Ethereum Name Service)
**Meaning:** A naming system of smart contracts on Ethereum that maps human-readable names like alice.eth to addresses, content hashes and other records. Names are owned as NFTs and resolved by wallets and dApps through resolver contracts.
**Usage:** "Let users paste an ENS name in the recipient field and resolve it to an address before signing."
**Related:** Ethereum (ETH, ether), NFT (non-fungible token), smart contract, crypto wallet (wallet)
**Plain:** ENS (Ethereum Name Service) lets people use short names like alice.eth instead of long, unreadable wallet addresses on the Ethereum blockchain.
**Simple:** Like saving a number as Mum in your phone instead of typing the full phone number every time.

### EVM-compatible chain (EVM chain)
**Meaning:** A blockchain that runs the Ethereum Virtual Machine or a close equivalent, so Solidity contracts, wallets, RPC methods and developer tools built for Ethereum work with little or no change. Many layer 1s and most rollups are EVM-compatible.
**Usage:** "Since it's an EVM-compatible chain, we can deploy the same contracts and just switch the RPC URL and chain ID."
**Related:** EVM (Ethereum Virtual Machine), Solidity, Rollup, JSON-RPC
**Plain:** An EVM-compatible chain is a blockchain that runs Ethereum-style programs. Apps and tools made for Ethereum work on it almost unchanged.
**Simple:** Like a phone charger with a standard plug: any phone made for that plug works, whichever brand built the charger.

### Solana program (on-chain program)
**Meaning:** Solana's name for a smart contract: stateless executable code, usually written in Rust, deployed to an account. Programs keep no state themselves; all data lives in separate accounts passed into each instruction.
**Usage:** "The program itself is stateless, so pass the vault account and its PDA into the instruction."
**Related:** smart contract, Solana (SOL), PDA (Program Derived Address), Anchor framework (Solana Anchor)
**Plain:** On the Solana blockchain, a program is what other blockchains call a smart contract: code that runs on the network. Its data is kept separately from the code.
**Simple:** A calculator app that keeps no notes: you hand it the paper sheets to work on, and it writes results back onto them.

### replace-by-fee (RBF)
**Meaning:** A Bitcoin node policy that lets a sender replace an unconfirmed transaction with a new version paying a higher fee, typically to speed up confirmation. Bitcoin Core relays such replacements for any transaction by default since 2024 (full RBF), so unconfirmed payments are never final.
**Usage:** "The withdrawal is stuck at 2 sat/vB; bump it with RBF instead of waiting."
**Related:** Mempool (Memory Pool), CPFP (Child Pays For Parent), Transaction Fee (Block Fee), double spend
**Plain:** Replace-by-fee (RBF) lets you resend a waiting Bitcoin payment with a bigger fee so it gets processed sooner. The new version replaces the old one.
**Simple:** Your parcel sits in the slow queue, so you pay extra for express. The courier swaps your ticket for the faster one.

### SegWit (Segregated Witness)
**Meaning:** A 2017 Bitcoin soft fork that moves signature data (the witness) out of the part of a transaction used for its ID, fixing transaction malleability and effectively raising block capacity via block weight. It enabled the Lightning Network.
**Usage:** "Use native SegWit addresses for withdrawals; the fees are noticeably lower."
**Related:** Bech32 address (bc1 address), Lightning Network, Taproot, Soft Fork
**Plain:** SegWit (Segregated Witness) was a Bitcoin upgrade that stores signatures separately from the main payment details. This fixed a bug and let more payments fit in each block.
**Simple:** Like putting the signature pages in a separate envelope so the form itself is smaller and nobody can tamper with its reference number.

### Solana (SOL)
**Meaning:** A high-throughput proof-of-stake layer 1 blockchain that orders transactions with Proof of History and executes non-conflicting transactions in parallel, because each transaction declares the accounts it reads and writes. Its native coin is SOL.
**Usage:** "We moved the order matching to Solana because fees are fractions of a cent."
**Related:** Proof of History (PoH), Layer 1 (L1, base layer), Solana program (on-chain program), Proof of Stake (PoS)
**Plain:** Solana is a fast, low-fee blockchain. It can handle many transactions at the same time, and its own currency is called SOL.
**Simple:** A supermarket with many checkouts: shoppers whose carts don't overlap get served at the same time instead of one long line.

### Taproot
**Meaning:** A 2021 Bitcoin soft fork adding Schnorr signatures, key aggregation and Merkelized script trees (MAST), so complex spending conditions can look like ordinary single-signature payments and only the used branch is revealed.
**Usage:** "With Taproot, the cooperative multisig spend looks like a normal single-sig payment on-chain."
**Related:** Schnorr, Bitcoin Script (Script), SegWit (Segregated Witness), Merkle Tree
**Plain:** Taproot is a Bitcoin upgrade that makes complex payment rules cheaper and more private. Shared or conditional payments can look just like a normal one-person payment.
**Simple:** A contract with many backup clauses where you only have to show the clause you actually used, not the whole thick binder.

### Anchor framework (Solana Anchor)
**Meaning:** The most widely used Rust framework for writing Solana programs. Its macros generate account validation, serialization and an IDL, cutting boilerplate and preventing common account-checking bugs; it also ships TypeScript clients and a test runner.
**Usage:** "Add a has_one constraint in the Anchor accounts struct so nobody can pass in someone else's vault."
**Related:** Solana program (on-chain program), PDA (Program Derived Address), Rust, smart contract
**Plain:** Anchor is a toolkit that makes it easier and safer to write programs for the Solana blockchain. It writes much of the repetitive safety-check code for you.
**Simple:** A pre-printed form with the boxes already labeled, so you can't accidentally put your address where your name should go.

### Bech32 address (bc1 address)
**Meaning:** The address format for native SegWit and Taproot Bitcoin outputs, starting with bc1 on mainnet. It uses lowercase characters and a checksum that detects typos; Taproot addresses use the Bech32m variant (bc1p).
**Usage:** "The withdrawal form rejected the bc1p address because it only validated legacy Bech32."
**Related:** SegWit (Segregated Witness), Taproot, Bitcoin (BTC)
**Plain:** A Bech32 address is the modern style of Bitcoin address that starts with bc1. It has built-in error checking that catches most typing mistakes.
**Simple:** Like a bank account number with a check digit at the end: one wrong digit and the form immediately says it is invalid.

### Cosmos SDK
**Meaning:** An open-source Go framework for building application-specific blockchains from modules (bank, staking, governance) on top of CometBFT (formerly Tendermint) consensus, with IBC for talking to other chains.
**Usage:** "We built the exchange as a Cosmos SDK appchain so we control block times and fees."
**Related:** Appchain (Application-Specific Chain), Tendermint, IBC (Inter-Blockchain Communication), Proof of Stake (PoS)
**Plain:** Cosmos SDK is a toolkit for building your own blockchain from ready-made parts, such as payments, staking and voting, which can then connect to other chains.
**Simple:** Like building a house from a kit of standard walls, doors and plumbing instead of cutting every board yourself.

### CPFP (Child Pays For Parent)
**Meaning:** A Bitcoin fee-bumping technique where the recipient (or sender, via change) spends an unconfirmed output with a high-fee child transaction, so miners include the low-fee parent to collect the combined fee.
**Usage:** "We can't RBF the customer's deposit, so spend its output with CPFP to pull it into a block."
**Related:** replace-by-fee (RBF), Mempool (Memory Pool), UTXO (unspent transaction output), Transaction Fee (Block Fee)
**Plain:** CPFP (Child Pays For Parent) speeds up a stuck Bitcoin payment by making a second payment from it with a big fee. Miners must process both together to earn that fee.
**Simple:** A taxi won't take your cheap fare, so your friend riding with you pays a big tip; the driver takes you both.

### Ordinals (inscriptions)
**Meaning:** A Bitcoin protocol that numbers individual satoshis and attaches data such as images or text to them via witness data in Taproot transactions, creating NFT-like digital artifacts on Bitcoin without changing its consensus rules.
**Usage:** "Our indexer skips inscription data, so it won't track which sats carry Ordinals."
**Related:** satoshi (sat), Taproot, NFT (non-fungible token), SegWit (Segregated Witness)
**Plain:** Ordinals give each smallest unit of bitcoin its own serial number and let people attach pictures or text to it. This creates collectibles stored directly on Bitcoin.
**Simple:** Like writing a tiny drawing on a specific numbered banknote, so that exact note becomes a collectible.

### PDA (Program Derived Address)
**Meaning:** A Solana address derived deterministically from a program ID and seeds, chosen to lie off the ed25519 curve so no private key exists. Only the owning program can sign for it, making PDAs the standard way to hold program-controlled state and funds.
**Usage:** "Derive the escrow as a PDA from the order ID so the program can sign the release itself."
**Related:** Solana program (on-chain program), Anchor framework (Solana Anchor), Private Key, Solana (SOL)
**Plain:** A PDA (Program Derived Address) is a Solana account address that no person holds a key for. Only a specific program can control it, so it can safely hold funds or data.
**Simple:** A safe-deposit box that only opens for the bank's machine, following set rules; no customer or employee has a key.

### Polkadot (DOT)
**Meaning:** A proof-of-stake network where a central relay chain provides shared security and messaging for many connected application chains (parachains, now also called rollups), which buy blockspace on the relay chain. Chains are built with the Polkadot SDK (Substrate).
**Usage:** "Instead of recruiting our own validators, we'd secure the chain as a Polkadot parachain."
**Related:** Appchain (Application-Specific Chain), Cross-Chain Messaging, Proof of Stake (PoS), Cosmos SDK
**Plain:** Polkadot is a blockchain network where many specialised chains plug into one central chain, which protects them all and lets them exchange messages.
**Simple:** Like shops in a mall: each runs its own business, but the mall provides shared security guards and corridors between them.

### privacy coin (Monero, Zcash)
**Meaning:** A cryptocurrency designed to hide sender, receiver and amount by default or option, using techniques such as ring signatures and stealth addresses (Monero) or zero-knowledge proofs (Zcash shielded transactions). Many exchanges delist them for compliance reasons.
**Usage:** "The exchange delisted the privacy coins because they couldn't meet the travel rule."
**Related:** zero-knowledge proof (ZKP, ZK proof), crypto mixer (coin mixer, tumbler), Travel Rule (FATF Travel Rule), blockchain analytics (chain analysis)
**Plain:** A privacy coin is a cryptocurrency built so outsiders can't see who paid whom or how much, unlike most blockchains where every payment is public.
**Simple:** Like sending money in a sealed envelope instead of on a postcard everyone in the sorting office can read.

### rent (Solana rent, rent exemption)
**Meaning:** On Solana, the lamport deposit an account must hold to occupy on-chain storage, proportional to its data size. Accounts must be rent-exempt (holding about two years' worth); closing the account refunds the deposit.
**Usage:** "Close the temporary accounts after settlement so users get their rent back."
**Related:** Solana (SOL), Solana program (on-chain program), PDA (Program Derived Address), smart contract
**Plain:** On the Solana blockchain, storing data costs a refundable deposit based on how much space it takes. Deleting the data returns the deposit.
**Simple:** Like a locker deposit at the swimming pool: bigger lockers need a bigger deposit, and you get it back when you empty it.
