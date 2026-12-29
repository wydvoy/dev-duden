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

### SPL token (Solana Program Library token)
**Meaning:** A fungible or non-fungible token managed by Solana's shared token program instead of its own deployed contract. A mint account defines the token, and separate token accounts hold each owner's balance.
**Usage:** "Creating an SPL token means creating a mint account, there's no contract to deploy."
**Related:** associated token account, Token-2022, ERC-20, Solana
**Plain:** A token on Solana. All such tokens use one shared program instead of each bringing its own.
**Simple:** Many shops issuing gift cards through one card company instead of each building its own card system.

### Token-2022 (Token Extensions Program)
**Meaning:** A newer Solana token program that adds optional built-in features, such as transfer fees, transfer hooks, metadata and confidential transfers. Its program ID differs from the original token program, so integrations must support both.
**Usage:** "The deposit failed because our code assumes the old token program and this mint uses Token-2022."
**Related:** SPL token, fee-on-transfer token, associated token account
**Plain:** A newer version of Solana's token system with extra features. Apps must be adapted to handle it.
**Simple:** A new series of banknotes with extra security strips: older vending machines need an update to accept them.

### associated token account (ATA)
**Meaning:** The standard Solana account that holds one wallet's balance of one token, at an address derived from the wallet, the mint and the token program. Because it needs rent, someone must fund its creation before the first transfer.
**Usage:** "Create the recipient's associated token account in the same transaction if it doesn't exist."
**Related:** SPL token, PDA, rent
**Plain:** A wallet's own compartment for one kind of token on Solana. It has to be opened before the token can arrive.
**Simple:** A coat rack with one hook per coat: a new coat needs its hook screwed in first.

### cross-program invocation (CPI)
**Meaning:** A call from one Solana program to another within the same transaction. Signer and writable permissions pass along to the called program, so its identity must be checked before trusting it.
**Usage:** "Validate the token program's address before the CPI, or an attacker can pass in a fake one."
**Related:** PDA, Anchor framework, SPL token, unchecked external call
**Plain:** One program on Solana asks another to do a job as part of the same operation.
**Simple:** A travel agent booking your hotel with your passport in hand, so it had better be the real hotel.

### compute units (CU, compute budget)
**Meaning:** Solana's measure of the processing a transaction uses, capped by a limit the transaction can request. In legacy and version 0 transactions the priority fee is a price multiplied by the requested units, so asking for far more than needed wastes money; version 1 states the priority fee as a total.
**Usage:** "Simulate first and set the compute unit limit slightly above what the transaction actually used."
**Related:** gas limit, priority fee, transaction simulation
**Plain:** A count of how much computing work a Solana transaction may do.
**Simple:** Reserving a restaurant table for twelve when four are coming, and paying by the chair.

### lamport
**Meaning:** The smallest unit of SOL, equal to one billionth of a SOL. Programs and RPC responses use integer lamports, and displaying them without conversion makes balances wrong by a factor of a billion.
**Usage:** "The API returns lamports, divide by 10^9 before showing the balance."
**Related:** Solana, wei and gwei, satoshi
**Plain:** The tiniest piece of Solana's coin. One billion of them make one SOL.
**Simple:** Like counting a bank balance in crumbs of a cent, so no fractions are ever needed.

### recent blockhash and durable nonce
**Meaning:** Solana transactions include a recent blockhash that prevents replay and makes them expire after a short window. A durable nonce, stored in a special account, replaces it when signing may take longer, for example in an offline multisig.
**Usage:** "The hardware wallet approvals take an hour, so use a durable nonce instead of a recent blockhash."
**Related:** account nonce, air-gapped signing, stuck transaction
**Plain:** Solana transactions go stale quickly. A special stored value lets one stay valid until it is used.
**Simple:** A day ticket expires at midnight, while a voucher stays good until you hand it over.

### versioned transaction and address lookup table (ALT)
**Meaning:** Solana's numbered transaction formats. Version 0 can refer to accounts by short indexes into on-chain address lookup tables, while version 1, live since 2026, allows larger transactions but lists all accounts inline and does not support the tables.
**Usage:** "The swap touches 40 accounts, so build a version 0 transaction with a lookup table."
**Related:** recent blockhash and durable nonce, compute units, calldata
**Plain:** Numbered layouts for Solana transactions. The newer ones make room for more accounts or more data in one operation.
**Simple:** Writing speed-dial numbers on a small card because the full phone numbers would not fit.

### compressed NFT (cNFT, state compression)
**Meaning:** An NFT on Solana whose data is stored as a leaf of a Merkle tree, with only the tree's root kept in account state. Minting becomes very cheap, but reading and transferring depend on indexers that supply the full data and proofs.
**Usage:** "Mint the million loyalty badges as compressed NFTs, normal accounts would cost a fortune in rent."
**Related:** Merkle proof, NFT, blockchain indexer
**Plain:** A cheaper kind of digital collectible. The chain stores a small fingerprint rather than every item in full.
**Simple:** Keeping one sealed stamp for a whole warehouse instead of a guarded safe for each box.

### Alpenglow (Votor)
**Meaning:** A redesign of Solana's consensus, activated on mainnet in October 2026. Its voting component, Votor, replaces TowerBFT and on-chain vote transactions with directly exchanged, aggregated votes, aiming for finality in well under a second.
**Usage:** "After Alpenglow, shorten the finality timeout in the checkout, it was tuned for the old 13-second wait."
**Related:** Solana, finality, BLS signature aggregation, commitment levels
**Plain:** A major change to how Solana's computers agree, so that payments become final much faster.
**Simple:** A committee that switches from posting letters to raising hands in the same room.

### commitment levels (processed, confirmed, finalized)
**Meaning:** Solana RPC settings that state how settled the returned data must be. Processed means only that the node executed the transaction, so it can still be dropped. Since the Alpenglow upgrade in October 2026, confirmed and finalized describe the same final state, and confirmed is due to be removed.
**Usage:** "Show the pending payment at processed, but release the goods only at finalized."
**Related:** Alpenglow, finality, RPC node provider, confirmation
**Plain:** A setting that says how certain you want to be before trusting an answer from Solana: seen for now, or settled for good.
**Simple:** A waiter noting your order can still change it; once the kitchen has served the plate, it is settled.

### Firedancer (Frankendancer)
**Meaning:** An independent Solana validator client written in C by Jump Crypto, intended to improve performance and client diversity. Frankendancer was the earlier hybrid that combined its networking parts with the Agave client; its support ended when Alpenglow activated in October 2026.
**Usage:** "Move some validators to Firedancer so one client bug can't take all of them down."
**Related:** client diversity, validator, Solana
**Plain:** A second, separately written program for running the Solana network. If one program has a bug, the other may keep going.
**Simple:** A hospital with two generators from different makers, so one design flaw cannot cause a blackout.

### OP_RETURN (Bitcoin data output)
**Meaning:** A Bitcoin Script opcode that makes an output provably unspendable, used to attach small pieces of data to a transaction. Nodes need not keep such outputs in the UTXO set, unlike data hidden in fake addresses.
**Usage:** "Timestamp the document by putting its hash in an OP_RETURN output."
**Related:** Bitcoin Script, UTXO, Ordinals
**Plain:** A way to write a short note into a Bitcoin transaction. No coins can be spent from that note.
**Simple:** Writing a memo in the reference field of a bank transfer that everybody can read.

### Runes and BRC-20 (Bitcoin fungible tokens)
**Meaning:** Two conventions for issuing fungible tokens on Bitcoin. BRC-20 stores JSON instructions in inscriptions, while Runes uses OP_RETURN data tied to UTXOs. Balances are interpreted by indexers, not enforced by Bitcoin's consensus.
**Usage:** "Don't spend that UTXO as a fee, it carries Runes and the wallet doesn't recognise them."
**Related:** Ordinals, OP_RETURN, UTXO, blockchain indexer
**Plain:** Ways to create other tokens on top of Bitcoin. Bitcoin itself does not know about them, so special software keeps count.
**Simple:** Players agreeing that marked coins are worth ten points, while the bank sees ordinary coins.

### HTLC (hash time-locked contract)
**Meaning:** A conditional payment that the recipient can claim by revealing a secret before a deadline, after which the sender can take a refund. It links payments across Lightning channels and enables atomic swaps between chains.
**Usage:** "Leave enough blocks between the two HTLC deadlines, or the middle node can lose money."
**Related:** Lightning Network, Bitcoin timelocks, token swap
**Plain:** A payment locked with both a secret and a timer. The right secret unlocks it, otherwise the money goes back.
**Simple:** A parcel locker: enter the code by Friday, or the parcel returns to the sender.

### Bitcoin timelocks (CLTV, CSV)
**Meaning:** Script and transaction rules that prevent coins from being spent before a time or block height. CheckLockTimeVerify uses an absolute point, while CheckSequenceVerify counts from when the coins were confirmed.
**Usage:** "Add a CSV path so the backup key works only after the coins have sat for a year."
**Related:** HTLC, Bitcoin Script, Miniscript, timelock
**Plain:** Rules that stop coins from being spent until a certain date or until enough time has passed.
**Simple:** A safe that opens on a fixed date, or one that opens 30 days after you shut it.

### Miniscript
**Meaning:** A structured language for writing Bitcoin spending conditions that can be analysed and compiled to Bitcoin Script. Wallets can determine which keys and timelocks satisfy a policy, which makes complex custody setups safer to support.
**Usage:** "Express the inheritance policy in Miniscript so any compatible wallet can sign for it."
**Related:** Bitcoin Script, output descriptor, Bitcoin timelocks
**Plain:** A clearer way to write the rules for spending bitcoins, so that software can check and understand them.
**Simple:** Building with standard bricks that click together instead of carving each piece from stone.

### Stratum (mining pool protocol, Stratum V2)
**Meaning:** The protocol miners use to receive work from a mining pool and submit results. Stratum V2 adds encryption and efficiency, and can let miners choose the transactions in their block instead of leaving that to the pool.
**Usage:** "Move the farm to Stratum V2 so nobody on the path can hijack the hash rate."
**Related:** Mining Pool, hash rate, nonce (PoW nonce)
**Plain:** The language that mining machines and their pool use to hand out work and report results.
**Simple:** A foreman handing out search areas by radio and workers calling in whatever they find.

### OP Stack (Optimism rollup framework)
**Meaning:** The open-source software from the Optimism ecosystem for building optimistic rollups, with modular execution, sequencing and settlement components. Many layer 2 chains use it or began from it, so they share addresses, tooling and quirks.
**Usage:** "It's an OP Stack chain, so the standard bridge contracts work the same way."
**Related:** Optimistic Rollup, layer 2, appchain
**Plain:** A ready-made kit for launching a faster chain on top of Ethereum.
**Simple:** Franchise kitchens built from the same plan: different signs, same ovens in the same places.

### Arbitrum (Nitro, Stylus)
**Meaning:** An optimistic rollup ecosystem on Ethereum with interactive fraud proofs. Its Nitro software runs EVM contracts, and Stylus additionally lets developers write contracts in languages that compile to WebAssembly, such as Rust.
**Usage:** "Move the hashing-heavy contract to Rust with Stylus on Arbitrum and compare the gas."
**Related:** Optimistic Rollup, fraud proof, OP Stack, express lane
**Plain:** A popular faster network built on top of Ethereum. It also supports programs written in Rust.
**Simple:** A side road beside a busy motorway that still reports to the same traffic court.

### Starknet and Cairo
**Meaning:** Starknet is a zero-knowledge rollup on Ethereum that uses STARK proofs, and Cairo is the language for its contracts and provable programs. It is not EVM-compatible by default, so Solidity contracts need rewriting and every account is a smart contract.
**Usage:** "We can't just redeploy, the contract has to be rewritten in Cairo for Starknet."
**Related:** ZK-Rollup, zk-STARK, account abstraction, EVM-compatible chain
**Plain:** A faster network that proves its work to Ethereum with mathematics. It uses its own programming language.
**Simple:** Moving to a country with better trains but a different language on every form.

### Hyperledger Fabric (permissioned blockchain)
**Meaning:** An open-source framework for private ledgers run by known organisations. Members are identified by certificates, contracts are called chaincode, and channels restrict data to selected parties; there is no built-in coin or public mining.
**Usage:** "All five suppliers are known companies, so Hyperledger Fabric fits better than a public chain."
**Related:** Proof of Authority, blockchain, smart contract
**Plain:** A shared record book for a closed group of companies. Only approved members can take part.
**Simple:** A members-only club ledger, rather than a guest book on the street.
