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

### Base
**Meaning:** An Ethereum layer 2 rollup started by Coinbase. It began on the OP Stack and has since moved to its own codebase and upgrade schedule. It runs EVM contracts, pays gas in ETH and posts its data to Ethereum.
**Usage:** "We deploy to Base first, fees are low enough that users barely notice them."
**Related:** rollup, OP Mainnet (Optimism), OP Stack, sequencer
**Plain:** Base is a cheaper, faster network that sits on top of Ethereum and reports its results back to it. The company Coinbase started it.
**Simple:** An express lane beside a busy road: you travel there cheaply, and the record of your trip still ends up on the main road.

### Polygon
**Meaning:** A family of Ethereum scaling networks and tools. The best known is Polygon PoS, an EVM chain with its own validator set that saves checkpoints to Ethereum. Its native token is POL.
**Usage:** "The loyalty NFTs live on Polygon PoS, because minting thousands of them on Ethereum would cost too much."
**Related:** sidechain, EVM, Polygon CDK and AggLayer, proof of stake
**Plain:** Polygon is a group of networks that help Ethereum handle more activity for less money. Apps use it when tiny fees matter.
**Simple:** A second checkout counter next to the main shop: cheaper and quicker, and it sends its totals back to the main shop now and then.

### BNB Smart Chain (BSC)
**Meaning:** An EVM-compatible layer 1 tied to the Binance ecosystem, where BNB pays gas. A small validator set produces blocks quickly and cheaply, at the price of less decentralization than Ethereum.
**Usage:** "The same Solidity code runs on BSC, we only changed the RPC URL and the token addresses."
**Related:** EVM, validator, proof of stake, BEP-20
**Plain:** BSC is a blockchain that works much like Ethereum but is cheaper. Fewer computers run it, so you rely on a smaller group.
**Simple:** A small committee decides faster than a big assembly, but you have to trust those few people more.

### Avalanche (AVAX)
**Meaning:** A proof-of-stake platform with several chains, where the C-Chain runs EVM contracts and AVAX pays fees. Projects can also launch their own layer 1 networks with their own validators and rules.
**Usage:** "Point the wallet at the Avalanche C-Chain, the contract isn't on the other chains."
**Related:** EVM, finality, layer 1, subnet
**Plain:** Avalanche is a blockchain system where apps run much as on Ethereum and transactions are confirmed fast. Projects can also set up their own separate chain.
**Simple:** A business park with one public building for everyone and room for companies to put up their own buildings with their own house rules.

### Cosmos (ATOM)
**Meaning:** An ecosystem of independent chains, many built with the Cosmos SDK, each with its own validators and token. They exchange messages and assets through IBC (Inter-Blockchain Communication). ATOM is the token of one of them, the Cosmos Hub.
**Usage:** "We're launching our own Cosmos chain so we control fees and upgrades, and IBC connects us to the others."
**Related:** IBC, Cosmos SDK, CosmWasm, appchain
**Plain:** Cosmos is a family of separate blockchains that can talk to each other. Each one runs itself.
**Simple:** Separate countries with their own governments that agree on a common way to send parcels between them.

### Cardano (ADA)
**Meaning:** A proof-of-stake blockchain with native tokens and an extended UTXO model for smart contracts. ADA pays fees and is staked, and contracts check whether a transaction may spend an output instead of changing shared account balances.
**Usage:** "On Cardano we can work out the fee and script result off-chain before we submit."
**Related:** extended UTXO (eUTXO), Plutus and Aiken, staking, native token
**Plain:** Cardano is a blockchain with its own coin, ADA. It keeps track of money as separate chunks, a bit like banknotes, rather than one running account balance.
**Simple:** Paying with a wallet of notes: you hand over whole notes and get new ones back as change.

### Plutus and Aiken
**Meaning:** Languages for Cardano smart contracts. Plutus is the original platform, with contracts written in Haskell. Aiken is a newer language made only for on-chain scripts. Both compile to the same low-level code that Cardano nodes run.
**Usage:** "We rewrote the validator in Aiken, the build is faster and the script is smaller than our Plutus one."
**Related:** Cardano (ADA), extended UTXO (eUTXO), validator script, Haskell
**Plain:** These are two programming languages for writing programs on the Cardano blockchain. Aiken is the simpler, newer one.
**Simple:** Two different languages for writing the same kind of rule that decides whether some coins may be spent.

### extended UTXO (eUTXO)
**Meaning:** A version of Bitcoin's unspent output model in which an output can carry data and be locked by a script. To spend it, a transaction supplies input that the script checks against the whole transaction. Cardano uses it.
**Usage:** "With eUTXO, two users can't spend the same pool output at once, so we batch their orders."
**Related:** UTXO, Cardano (ADA), datum, Plutus and Aiken
**Plain:** Money sits in separate boxes, and each box can hold a note and a lock with rules. Opening a box uses it up and creates new ones.
**Simple:** A sealed envelope with cash and instructions: whoever opens it must follow them, and the envelope can't be used again.

### Tron (TRX)
**Meaning:** A layer 1 blockchain with EVM-like contracts, where a small elected group of super representatives produces blocks. TRX is its native coin, and the chain carries a large share of USDT transfers.
**Usage:** "Check the address prefix, the user sent USDT on Tron but our deposit page expects Ethereum."
**Related:** TRC-20, delegated proof of stake, stablecoin, TRON energy and bandwidth
**Plain:** Tron is a blockchain that many people use to send digital dollars cheaply. A small elected group keeps it running.
**Simple:** A popular money transfer counter that many people use because it's cheap for small transfers, run by a handful of elected clerks.

### TRON energy and bandwidth
**Meaning:** The two resources a Tron transaction uses. Bandwidth covers the size of the transaction data, and energy covers running smart contract code. Accounts get them by staking TRX or else pay by burning TRX.
**Usage:** "The USDT transfer failed with out of energy, the sending wallet had no staked TRX and no spare balance."
**Related:** Tron (TRX), gas, staking, transaction fee
**Plain:** Sending things on Tron uses up two kinds of allowance. If you don't have enough, you pay with the coin TRX instead.
**Simple:** Like a phone plan: you have included minutes and data, and once they run out you pay from your credit.

### XRP Ledger (XRPL)
**Meaning:** A public ledger built for payments and token exchange, with XRP as its native asset. Validators agree on each new ledger within seconds, and every server chooses a list of validators it trusts, called a Unique Node List, instead of mining or staking.
**Usage:** "Set a destination tag on the XRPL payment, otherwise the exchange can't tell whose deposit it is."
**Related:** consensus, validator, destination tag, trust line
**Plain:** The XRP Ledger is a network made for sending money quickly. Each participant decides which record keepers it listens to.
**Simple:** You pick a panel of referees you trust, and a payment counts once enough of them agree.

### Stellar (XLM)
**Meaning:** A payment network for moving currencies and issued tokens, with XLM as its native coin. Its Stellar Consensus Protocol is a federated agreement system in which each node chooses which others it relies on. Soroban adds smart contracts.
**Usage:** "The anchor issues the euro token on Stellar, and users need a trustline before they can receive it."
**Related:** anchor, trustline, Soroban, consensus
**Plain:** Stellar is a network for sending money and digital versions of currencies across borders, quickly and cheaply.
**Simple:** Like a money changer network: you send one currency and the other person can receive another.

### Litecoin (LTC)
**Meaning:** An early cryptocurrency derived from Bitcoin's code. It targets a block every 2.5 minutes, uses the Scrypt proof-of-work algorithm and has a larger maximum supply of 84 million coins.
**Usage:** "Our payment backend treats Litecoin almost like Bitcoin, only the address formats and confirmation times differ."
**Related:** proof of work, UTXO, Scrypt, block time
**Plain:** Litecoin is a digital coin modeled on Bitcoin that confirms payments more often.
**Simple:** A bus on the same kind of route as Bitcoin's, but leaving every two and a half minutes instead of every ten.

### Dogecoin (DOGE)
**Meaning:** A cryptocurrency that started as a joke based on an internet dog meme. It runs its own proof-of-work chain, uses Scrypt, is often mined together with Litecoin and has no fixed supply cap.
**Usage:** "Dogecoin has no supply cap, so don't hardcode a maximum in the market data service."
**Related:** meme coin, proof of work, merged mining, Litecoin (LTC)
**Plain:** Dogecoin is a digital coin that began as a joke but is really traded. New coins keep being created.
**Simple:** A joke collector's token that people ended up actually using, printed by a press that never stops.

### Bitcoin Cash (BCH)
**Meaning:** A cryptocurrency created by a 2017 hard fork of Bitcoin, after disagreement over how to scale. It raised the block size limit so more transactions fit on the chain itself.
**Usage:** "Double-check the network, a Bitcoin Cash address isn't the same thing as a Bitcoin address."
**Related:** hard fork, block size (block weight), Litecoin (LTC), chain split
**Plain:** Bitcoin Cash split off from Bitcoin because some people wanted bigger blocks. It is now a separate coin.
**Simple:** A club argued about whether to buy bigger buses, and the group that wanted them left to start its own line.

### Ethereum Classic (ETC)
**Meaning:** The Ethereum chain that continued without the 2016 rollback of the DAO hack. It still runs EVM contracts and still uses proof of work, and it is a separate network from today's Ethereum.
**Usage:** "Make sure the chain ID is right, we don't want this deployment landing on Ethereum Classic."
**Related:** DAO hack, hard fork, EVM, chain ID
**Plain:** When a big theft happened, most of Ethereum chose to undo it. Ethereum Classic is the version that left history as it was.
**Simple:** Two copies of a diary: in one a page was corrected after a robbery, in the other it stays exactly as written.

### Sui
**Meaning:** A layer 1 proof-of-stake blockchain whose contracts are written in Move and whose data is organized as objects. Transactions that touch unrelated objects can run in parallel, and SUI pays for gas.
**Usage:** "On Sui the coin is an object you own, so transfer the object instead of updating a balance mapping."
**Related:** Move, Sui object model, parallel execution (multithreading), Aptos
**Plain:** Sui is a blockchain that treats each digital item as its own thing with an owner, which helps it handle many actions at once.
**Simple:** Every item has its own name tag, so two people trading different items don't wait for each other.

### Sui object model
**Meaning:** Sui's way of storing state as objects with unique IDs and owners. An object can belong to one address, belong to another object, be shared or be immutable. Transactions on separate owned objects don't conflict and can run in parallel.
**Usage:** "Make the leaderboard a shared object and each player profile an owned one, so profile updates don't queue up."
**Related:** Sui, owned object, shared object, Move
**Plain:** Each thing on Sui is stored separately and says who controls it. Things that only you control can be handled without waiting for others.
**Simple:** Your own locker can be opened anytime, while the shared office cupboard needs people to take turns.

### Aptos
**Meaning:** A layer 1 proof-of-stake blockchain that uses the Move language and an account-based resource model. It executes many transactions in parallel optimistically and redoes those that turn out to conflict.
**Usage:** "The Aptos module stores the resource under the user's account, so read it from there."
**Related:** Move, Block-STM, Sui, resource
**Plain:** Aptos is a blockchain that tries to run many transactions at the same time and fixes the ones that got in each other's way.
**Simple:** Several cashiers work at once, and if two grabbed the same last item, one of them redoes the sale.

### Block-STM
**Meaning:** A parallel execution engine used by Aptos. It runs the transactions of a block at once on the assumption that they don't clash, tracks what each read and wrote, and re-executes the conflicting ones so the result matches running them in block order.
**Usage:** "Throughput drops when everyone writes the same counter, Block-STM has to keep re-executing those transactions."
**Related:** Aptos, optimistic concurrency, parallel execution (multithreading), Sealevel
**Plain:** A method for processing many transactions at once and then redoing any that used outdated information. The final result is the same as doing them one by one.
**Simple:** Several people fill in sums at once. Whoever used a number that has since changed simply redoes their sum.

### NEAR Protocol (NEAR)
**Meaning:** A sharded proof-of-stake layer 1 with readable account names such as alice.near and contracts written mainly in Rust or JavaScript and compiled to WebAssembly. NEAR pays fees and storage.
**Usage:** "On NEAR a call to another contract is asynchronous, so handle the result in a callback."
**Related:** sharding, WebAssembly, access key, Borsh
**Plain:** NEAR is a blockchain that splits its work into parts and lets you use a readable name instead of a long address.
**Simple:** Like sending mail to a name on a doorbell instead of copying a long string of digits.

### sharding
**Meaning:** Splitting a blockchain's work or data across groups of validators so each node handles only part of it. This raises capacity, but shards need safe ways to exchange messages and to make sure data stays available.
**Usage:** "With sharding, a call to a contract on another shard finishes a block or two later, so don't assume it's instant."
**Related:** data availability, throughput (transactions per second, TPS), rollup, validator
**Plain:** Instead of every computer checking everything, the work is divided between groups. The network can then do more at once.
**Simple:** Teachers split a big pile of exams so each grades only a share, then they combine the results.

### TON (The Open Network)
**Meaning:** A sharded proof-of-stake blockchain closely tied to Telegram, where mini apps can connect wallets and take payments. Every account is a contract, and contracts talk through asynchronous messages. Its native coin is Gram, called Toncoin until 2026.
**Usage:** "The mini app connects the wallet through TON Connect and waits for the message chain to finish."
**Related:** sharding, FunC and Tact (TON languages), Jetton, TON Connect
**Plain:** TON is a blockchain used from inside the Telegram messaging app, for example to pay in small apps there.
**Simple:** Contracts send each other letters instead of making phone calls, so replies arrive later.

### FunC and Tact (TON languages)
**Meaning:** Two languages for TON contracts. FunC is the older low-level, C-like language, and Tact is a higher-level one with friendlier syntax. Both have been superseded by Tolk, which the official TON documentation now recommends.
**Usage:** "This wallet contract is still in FunC, so read it before you port anything to Tolk."
**Related:** TON (The Open Network), Tolk, TVM, smart contract
**Plain:** These are programming languages for writing programs on the TON blockchain. A newer one, Tolk, is now suggested for fresh projects.
**Simple:** Like driving the same car with a manual or an automatic gearbox: one gives more control, the other is easier.

### Algorand (ALGO)
**Meaning:** A proof-of-stake layer 1 that picks block proposers and voting committees at random using cryptographic sortition. Blocks are final as soon as they are added, and ALGO pays fees.
**Usage:** "On Algorand the user has to opt in to the asset before you can send it to them."
**Related:** proof of stake, finality, verifiable random function (VRF), committee
**Plain:** Algorand is a blockchain that chooses by secret lottery who gets to confirm the next batch of payments.
**Simple:** A jury drawn by lot for each case, so nobody knows in advance whom to pressure.

### Tezos (XTZ)
**Meaning:** A proof-of-stake blockchain that changes its own protocol through on-chain voting. Approved upgrades activate without splitting the network by hand, XTZ is its coin, and validators are called bakers.
**Usage:** "The next Tezos protocol upgrade passed the vote, so update the node before it activates."
**Related:** on-chain governance, baker, hard fork, Michelson
**Plain:** Tezos is a blockchain whose users vote on changes to its rules, and accepted changes switch on automatically.
**Simple:** A club whose rulebook includes how to vote on new rules, and the winning rule takes effect on a set date.

### Hedera (HBAR)
**Meaning:** A public ledger that uses hashgraph consensus instead of a chain of mined blocks. A governing council of organizations oversees the network, HBAR pays fees, and it offers services for tokens, consensus timestamps and EVM contracts.
**Usage:** "We only need tamper-proof ordering for the audit trail, so post the hashes to Hedera's consensus service."
**Related:** hashgraph, DAG-based ledger (directed acyclic graph), consensus (blockchain consensus), finality
**Plain:** Hedera is a shared record system run under a council of organizations, where computers quickly agree on the order of events by passing news around.
**Simple:** People pass on gossip, including who told them what, until everyone can work out the order things happened in.

### Internet Computer (ICP, canister)
**Meaning:** A network that hosts whole applications in smart contracts called canisters, which hold code and memory and can serve web pages directly. Developers pay for computing and storage with cycles, obtained by burning ICP.
**Usage:** "The canister ran out of cycles, top it up or the frontend stops responding."
**Related:** smart contract, WebAssembly, cycles, dApp
**Plain:** A blockchain network that can run an entire website or app itself, not just the money part. ICP is its coin.
**Simple:** A vending machine filled with prepaid credits: the app keeps serving as long as it has credit left.

### Monad
**Meaning:** An EVM-compatible layer 1 designed for high throughput. It executes transactions in parallel optimistically, keeps the same results as one-by-one execution, and separates agreeing on block order from executing the block.
**Usage:** "Our Solidity contracts run unchanged on Monad, just check that no hot storage slot serializes everything."
**Related:** parallel execution (multithreading), EVM, Block-STM, throughput (transactions per second, TPS)
**Plain:** Monad is a blockchain that runs the same programs as Ethereum but tries to process many of them at once.
**Simple:** The same recipes, cooked on several stoves at once, with the dishes still served in the ordered sequence.

### Hyperliquid (HyperEVM)
**Meaning:** A layer 1 blockchain with an on-chain order book for perpetual and spot trading built into the protocol. HyperEVM is its EVM environment, where Solidity contracts run alongside and can interact with that exchange.
**Usage:** "The vault contract sits on HyperEVM and reads positions from the core order book."
**Related:** order book, perpetual futures, EVM, layer 1
**Plain:** Hyperliquid is a blockchain built around a trading exchange. HyperEVM is the part where developers add their own programs.
**Simple:** A market hall with the trading floor built in, and rented stalls around it where others set up their own services.

### zkSync (ZKsync Era)
**Meaning:** An Ethereum layer 2 zero-knowledge rollup that proves its transactions are correct with validity proofs. It has native account abstraction, so any account can have custom signing and fee logic.
**Usage:** "Use a paymaster on ZKsync so new users don't need ETH for their first transaction."
**Related:** zk-rollup, account abstraction, paymaster, validity proof
**Plain:** A cheaper network on top of Ethereum that sends mathematical proof that its bookkeeping is right.
**Simple:** Instead of Ethereum redoing all the homework, it checks a short certificate showing the homework was done correctly.

### Scroll and Linea
**Meaning:** Two Ethereum layer 2 zero-knowledge rollups that aim to behave like the EVM, so existing Solidity contracts and tools work with little or no change. Each proves its blocks correct to Ethereum.
**Usage:** "Deploy the same contracts to Scroll and Linea, then compare the fee and proving delays."
**Related:** zk-rollup, zkEVM, zkSync (ZKsync Era), validity proof
**Plain:** These are two cheaper networks built on Ethereum that work almost the same way, and they prove to Ethereum that their results are correct.
**Simple:** Like two copy shops that work with your original files as they are and stamp each job as checked.

### OP Mainnet (Optimism)
**Meaning:** An Ethereum layer 2 optimistic rollup run by the Optimism ecosystem, which created the OP Stack. Results are assumed valid unless challenged with a fault proof, so native withdrawals to Ethereum take about a week.
**Usage:** "Native withdrawals from OP Mainnet wait out the challenge period, so show that clearly in the UI."
**Related:** optimistic rollup, OP Stack, Superchain, fault proof
**Plain:** A cheaper network on top of Ethereum that trusts its results at first but lets anyone dispute a wrong one.
**Simple:** A receipt that counts right away but can be contested for a week before the money leaves for good.

### Superchain
**Meaning:** A planned and partly realized network of layer 2 chains built on the OP Stack that share technical standards, upgrade processes and governance under Optimism, with easier communication between them as a goal.
**Usage:** "As a Superchain member we take the shared upgrades instead of patching our own fork."
**Related:** OP Stack, OP Mainnet (Optimism), rollup, interoperability
**Plain:** A group of related networks built from the same parts and following shared rules.
**Simple:** Shops of one franchise: each runs its own counter, but they share equipment standards and updates.

### Arbitrum Orbit
**Meaning:** A toolkit for launching your own chain on Arbitrum's technology, usually a layer 3 settling on Arbitrum or a layer 2 settling on Ethereum. The operator chooses settings such as the gas token and how data is published.
**Usage:** "The game gets its own Orbit chain, so a busy mint elsewhere doesn't raise our fees."
**Related:** rollup, appchain, OP Stack, data availability
**Plain:** A kit that lets a team start its own blockchain on top of Arbitrum, with some rules it picks itself.
**Simple:** Buying a franchise kit: the machinery is ready, and you decide the menu and the prices.

### Polygon CDK and AggLayer
**Meaning:** Polygon CDK (chain development kit) is a toolkit for launching layer 2 chains, with zero-knowledge proofs as an option. AggLayer is a shared layer that connects such chains so assets and messages can move between them more safely.
**Usage:** "We built the chain with CDK and plugged it into AggLayer to get bridging without our own validator set."
**Related:** Polygon, zk-rollup, cross-chain bridge, appchain
**Plain:** One tool helps teams build their own blockchain, and the other links those chains so things can move between them.
**Simple:** A kit for building houses on a street, plus the shared road that connects them.

### Celestia
**Meaning:** A modular blockchain that orders transaction data and makes it available, without executing it. Rollups post their data there, and light nodes can check availability by sampling small random pieces.
**Usage:** "We publish the rollup's batches to Celestia instead of Ethereum to cut data costs."
**Related:** data availability, data availability sampling, monolithic vs modular blockchain, rollup
**Plain:** A network whose job is to store and order other blockchains' data so anyone can check it was published.
**Simple:** A public notice board: it guarantees the notice was posted and in what order, not that its contents are right.

### EigenLayer and EigenDA
**Meaning:** EigenLayer is an Ethereum restaking protocol where staked ETH or other tokens also secure extra services, with added slashing risk. EigenDA is a data availability service built on it that rollups use to publish data.
**Usage:** "Restaking through EigenLayer adds yield, but read which services can slash you."
**Related:** restaking, AVS (actively validated service), slashing, data availability
**Plain:** Money already locked up to protect Ethereum can be pledged again to protect other services, for extra rewards and extra risk. EigenDA stores data for other networks.
**Simple:** Using one security deposit to guarantee two rentals: more income, but either landlord can take a cut if you break the rules.

### AVS (actively validated service)
**Meaning:** A service that relies on restaked assets and operators for its security, such as a data availability layer or an oracle. Operators opt in, run its software and can be slashed under the rules the service defines.
**Usage:** "Before we delegate, check which AVSs the operator runs and what each can slash."
**Related:** EigenLayer and EigenDA, restaking, slashing, operator
**Plain:** An extra service protected by people who have put money on the line to run it honestly.
**Simple:** A security guard takes on a second site and loses part of the deposit if they neglect it.

### Sepolia and Hoodi (Ethereum testnets)
**Meaning:** Two public Ethereum test networks with worthless ETH. Sepolia is the usual choice for testing apps and contracts, and Hoodi is meant for testing validators, staking and protocol infrastructure. Testnets are retired and replaced over time, so check which ones are current.
**Usage:** "Deploy to Sepolia for the frontend demo, and use Hoodi if you're testing the validator setup."
**Related:** testnet, faucet, mainnet, chain ID
**Plain:** These are practice copies of Ethereum where the money isn't real, so mistakes cost nothing.
**Simple:** A driving practice ground with two areas: one for car drivers and one for the people who maintain the roads.

### Bitcoin signet and testnet4
**Meaning:** Two public Bitcoin test networks with worthless coins. Testnet4 is mined by proof of work like mainnet, while signet blocks must be signed by chosen keys, which makes block production steady and predictable.
**Usage:** "Run the integration tests on signet, testnet4 block times jump around too much."
**Related:** testnet, regtest, faucet, proof of work
**Plain:** Practice versions of Bitcoin where coins have no value. One is more predictable than the other.
**Simple:** Two rehearsal stages: one where anyone can set the timing and one with an appointed timekeeper.

### regtest
**Meaning:** Bitcoin Core's regression test mode, a private chain on your own machine. You mine blocks on demand with a command, so coins and confirmations appear instantly and nothing touches a public network.
**Usage:** "Start bitcoind with -regtest and mine 101 blocks so the first coinbase becomes spendable."
**Related:** bitcoind and bitcoin-cli, Bitcoin signet and testnet4, coinbase transaction, testnet
**Plain:** A private pretend Bitcoin on your own computer, where you decide when new blocks appear.
**Simple:** A toy cash register at home: you create the money and press the button whenever you want a sale to go through.

### Solana devnet
**Meaning:** A public Solana cluster for development and testing. Its SOL is free from faucets or airdrops and has no value, and programs deployed there are separate from mainnet.
**Usage:** "Switch the CLI to devnet before you deploy, you're still pointing at mainnet."
**Related:** faucet, Solana CLI, solana-test-validator, testnet
**Plain:** A practice version of the Solana network with play money.
**Simple:** A practice kitchen with pretend ingredients: you try recipes without wasting real food.

### solana-test-validator
**Meaning:** A command-line program that runs a single-node Solana cluster on your machine. It offers a local RPC, unlimited test SOL and can clone accounts or programs from a public cluster for testing.
**Usage:** "Start solana-test-validator with the token program cloned, then run the tests against localhost."
**Related:** Solana CLI, Solana devnet, local chain, Anchor
**Plain:** A tool that runs a private mini Solana on your own computer for trying out programs.
**Simple:** A model railway on your table: same rules as the real line, but you can reset it whenever you like.

### Solana CLI
**Meaning:** The command-line tools for Solana, used to create keypairs, choose a cluster, check balances, request test airdrops, deploy and manage programs and read cluster information.
**Usage:** "Run solana config get first, so you know which cluster and keypair the CLI is using."
**Related:** keypair, Solana devnet, solana-test-validator, airdrop
**Plain:** A set of typed commands for working with the Solana network from your computer.
**Simple:** A remote control for Solana: one button shows your balance, another uploads your program.

### Solana account (account data)
**Meaning:** The basic unit of storage on Solana: an address with a balance in lamports, an owner program, a data byte array and an executable flag. Only the owner program may change the data.
**Usage:** "Programs don't hold their state inside themselves, so pass the counter account into the instruction."
**Related:** lamport, rent exemption, program derived address (PDA), Solana instruction
**Plain:** Everything on Solana is stored in small records, each with some money, a manager and some data. Programs are kept separate from what they remember.
**Simple:** A labeled box in a warehouse: only the assigned keeper may rearrange what's inside.

### Solana instruction
**Meaning:** One call to a program, made of the program's address, a list of the accounts it will use and input data bytes. A transaction contains one or more instructions that succeed or fail together.
**Usage:** "Put the account creation and the initialize instruction in the same transaction."
**Related:** Solana account (account data), transaction, signer and writable accounts, compute units
**Plain:** A single request to one program, listing everything it needs to touch. Several requests can be bundled so they all happen or none do.
**Simple:** A work order naming the worker, the items to handle and what to do with them.

### signer and writable accounts
**Meaning:** Flags on each account passed to a Solana instruction. Signer means that address approved the transaction, and writable means its contents may change. The runtime uses writability to decide which transactions can run in parallel.
**Usage:** "The instruction fails because the vault isn't marked writable in the client."
**Related:** Solana instruction, Sealevel, signature, program derived address (PDA)
**Plain:** Each request states who agreed to it and which records it is allowed to change.
**Simple:** On a form you tick who signs and which files may be edited, so others know which files are free to use meanwhile.

### Sealevel
**Meaning:** Solana's runtime for executing transactions in parallel. Each transaction lists the accounts it reads and writes up front, so ones that don't write to the same accounts can run at the same time on several cores.
**Usage:** "All our users write to one global account, so Sealevel can't run them in parallel."
**Related:** parallel execution (multithreading), signer and writable accounts, Solana instruction, Block-STM
**Plain:** The part of Solana that handles many transactions at once when they don't touch the same records.
**Simple:** Two people editing different files can work at once, but two editing the same file must take turns.

### Gulf Stream and Turbine
**Meaning:** Two Solana networking methods. Gulf Stream forwards transactions to upcoming block leaders instead of keeping a public mempool. Turbine spreads new blocks by splitting them into small pieces relayed through a tree of validators.
**Usage:** "Gulf Stream sends the transaction toward the next leaders, so a stale blockhash or low priority fee hurts quickly."
**Related:** mempool, leader schedule, validator, gossip protocol (gossipsub)
**Plain:** One method sends your payment straight to whoever makes the next blocks. The other shares new blocks in small pieces so they spread fast.
**Simple:** Letters go directly to the next person on duty, and a big notice is cut up and passed on in a chain.

### upgrade authority (Solana)
**Meaning:** The address allowed to replace the code of a deployed upgradeable Solana program. It can be moved to a multisig or removed, which makes the program permanently immutable.
**Usage:** "Move the upgrade authority to the multisig before launch, not to one developer's laptop key."
**Related:** upgradeable contract, multisig, Solana CLI, immutability (ledger immutability)
**Plain:** The key that can swap out a program's code after it is live. Whoever holds it can change how the program behaves.
**Simple:** The master key to a machine's control panel: keep it safe, or throw it away so nobody can reprogram it.

### Anchor IDL (interface definition)
**Meaning:** A JSON file generated from an Anchor program that lists its instructions, accounts, types, events and errors. Client libraries read it to build calls and decode data without hand-writing byte layouts.
**Usage:** "Regenerate the client after the change, the frontend still uses the old IDL."
**Related:** Anchor, ABI, account discriminator, Borsh
**Plain:** A written description of what a Solana program offers and what it expects, so other software can use it correctly.
**Simple:** The instruction sheet for a machine: which buttons exist and what each one needs.

### account discriminator
**Meaning:** A short tag at the start of an Anchor account's data, by default eight bytes derived from the type name. Anchor checks it so one kind of account can't be passed off as another.
**Usage:** "When you filter accounts over RPC, match on the discriminator at offset zero."
**Related:** Anchor IDL (interface definition), Solana account (account data), Borsh, type confusion
**Plain:** A small label at the front of stored data that says what kind of record it is.
**Simple:** A colored sticker on a folder, so nobody files an invoice as a contract.

### Borsh
**Meaning:** Binary Object Representation Serializer for Hashing, a compact binary format with one deterministic encoding for each value. NEAR and many Solana programs, including Anchor ones, use it for instruction data and stored state.
**Usage:** "Decode the account with the same Borsh schema, field order matters because nothing is labeled."
**Related:** serialization, Anchor IDL (interface definition), account discriminator, ABI encoding
**Plain:** A way of packing data into bytes that always gives the same result for the same input, without storing field names.
**Simple:** Filling fixed boxes on a form in a set order, so no labels are needed to read it back.

### Jito (Solana bundles and tips)
**Meaning:** Solana infrastructure for MEV (maximal extractable value). It lets senders group transactions into bundles that execute in order and all-or-nothing, attaching a tip so validators running its software include them.
**Usage:** "Send the swap and the repayment as a Jito bundle with a tip, so they land together or not at all."
**Related:** MEV, priority fee, bundle, validator
**Plain:** A service that lets you send several Solana transactions as a package, with an extra payment to get them processed.
**Simple:** A sealed parcel sent by courier with a tip: everything inside arrives together, in order, or nothing does.

### transaction expired: block height exceeded
**Meaning:** A Solana error meaning the recent blockhash in a transaction became too old before it was included, so it can no longer land. Fetch a fresh blockhash, sign again and check the first attempt didn't succeed.
**Usage:** "We got block height exceeded during the busy period, add a priority fee and resend with a new blockhash."
**Related:** recent blockhash, priority fee, transaction lifecycle, retry
**Plain:** Your payment waited too long in line and its time limit ran out, so it was dropped.
**Simple:** A coupon that expired before you reached the till: get a fresh one and try again.

### CosmWasm
**Meaning:** A smart contract platform for Cosmos SDK chains, where contracts are usually written in Rust and compiled to WebAssembly. Contracts have separate instantiate, execute and query entry points and can send messages across chains.
**Usage:** "Upload the Wasm once, then instantiate a separate CosmWasm contract for each market."
**Related:** Cosmos (ATOM), WebAssembly, IBC, smart contract
**Plain:** A system that lets developers put their own programs on Cosmos family blockchains.
**Simple:** A slot in the blockchain where you plug in your own program, like adding an app to a phone.

### Inter-chain security (shared security)
**Meaning:** An arrangement where a smaller chain is protected by the validators and stake of a larger one, so it needs no validator set of its own. The Cosmos Hub offered this as Interchain Security but decided to phase it out. Polkadot shares security with its parachains.
**Usage:** "With shared security we launch without recruiting validators, but we pay the provider chain part of our fees."
**Related:** validator, slashing, parachain and relay chain, Cosmos (ATOM)
**Plain:** A young blockchain borrows the guards of a bigger one instead of hiring its own.
**Simple:** A small shop in a mall relies on the mall's security team and pays for the service.

### parachain and relay chain
**Meaning:** Polkadot's design in which a central relay chain provides shared security and coordination, while parachains are application-specific chains with their own logic. Relay chain validators check parachain blocks, and parachains exchange messages.
**Usage:** "Our runtime runs as a parachain, the relay chain validators handle finality."
**Related:** Substrate (Polkadot SDK), Inter-chain security (shared security), XCM, finality
**Plain:** One main chain protects many specialized side chains that each do their own job.
**Simple:** Several stalls share one market's security guards and main gate, but each sells its own goods.

### Substrate (Polkadot SDK)
**Meaning:** A Rust framework for building custom blockchains from reusable modules, now part of the Polkadot SDK. The result can run as a standalone chain or connect to Polkadot as a parachain, with its runtime compiled to WebAssembly.
**Usage:** "Bump the Polkadot SDK version and fix the weights before you propose the runtime upgrade."
**Related:** Substrate pallet, parachain and relay chain, runtime upgrade, WebAssembly
**Plain:** A toolkit for building your own blockchain from ready-made parts.
**Simple:** Building with construction blocks: you pick the pieces you need and add your own.

### ink!
**Meaning:** A Rust-based language for writing smart contracts in the Polkadot ecosystem, built as an embedded domain-specific language with attribute macros. Its team ended active development in 2026, so check the status before starting a new project.
**Usage:** "The ink! contract uses a Mapping for balances, so nothing large gets loaded at once."
**Related:** Substrate (Polkadot SDK), Rust, WebAssembly, smart contract
**Plain:** A way to write blockchain programs for Polkadot family networks using the Rust programming language.
**Simple:** Ordinary Rust with a few extra labels telling the blockchain which parts users may call.

### Substrate pallet
**Meaning:** A reusable module of blockchain runtime logic, with its own storage, events, errors and callable functions. A runtime combines pallets such as balances, staking or governance with custom ones.
**Usage:** "Write the auction logic as its own pallet so it can be benchmarked and tested separately."
**Related:** Substrate (Polkadot SDK), runtime, extrinsic, parachain and relay chain
**Plain:** A ready-made building block that adds one ability to a custom blockchain.
**Simple:** Like a drawer unit in a modular kitchen: you add the ones you need and they fit the same frame.

### Hyperledger Besu
**Meaning:** An open-source Ethereum execution client written in Java under the Linux Foundation's decentralized trust projects. It can join public networks and also run permissioned networks with consensus such as QBFT.
**Usage:** "For the consortium network we run Besu with QBFT and an allowlist of node keys."
**Related:** execution client, permissioned blockchain, QBFT, Geth (go-ethereum)
**Plain:** Software that runs an Ethereum computer node, either on the public network or on a private one for chosen members.
**Simple:** The same car model can be used on public roads or on a company's own fenced grounds.

### chaincode
**Meaning:** Hyperledger Fabric's name for a smart contract: a program, written for example in Go, JavaScript or Java, that reads and updates the ledger. Organizations approve its definition on a channel before it runs.
**Usage:** "Bump the chaincode version, then each organization has to approve it before we commit."
**Related:** smart contract, Fabric channel, endorsement policy, world state
**Plain:** The program that holds the business rules in a Fabric blockchain.
**Simple:** The agreed office procedure written as software, used only after the participating companies sign off on it.

### Fabric channel
**Meaning:** In Hyperledger Fabric, a separate ledger and communication path shared only by its member organizations. Each channel has its own chaincode and policies, and outsiders don't receive its transactions.
**Usage:** "Put the pricing agreement on its own channel so the other suppliers never see it."
**Related:** chaincode, permissioned blockchain, private data collection, ordering service
**Plain:** A private room inside a shared business network, where only invited companies see the records.
**Simple:** A group chat inside a company: members see its messages, others don't even get them.

### Corda
**Meaning:** A permissioned ledger platform for financial institutions and other businesses. Data is shared only with the parties to a transaction instead of with everyone, and notaries prevent the same input from being spent twice.
**Usage:** "In Corda the counterparty and notary see the deal, the other banks don't."
**Related:** permissioned blockchain, distributed ledger technology (DLT), notary, chaincode
**Plain:** A shared record system for companies where each deal is only visible to those involved.
**Simple:** Two parties sign a contract and a notary checks that the same asset wasn't sold twice.

### Bitcoin address types (P2PKH, P2SH, P2WPKH, P2TR)
**Meaning:** Common ways Bitcoin outputs are locked: P2PKH pays to a public key hash, P2SH to a script hash, P2WPKH is the native SegWit key hash form and P2TR is Taproot. The address text reflects the type.
**Usage:** "Addresses starting with bc1p are Taproot, so make sure the validator accepts bech32m."
**Related:** scriptPubKey and witness, SegWit, Taproot, bech32
**Plain:** Bitcoin has several address styles, and each says how the coins are locked and what is needed to spend them.
**Simple:** Different kinds of locks on lockboxes: one opens with a single key, another needs a set of conditions.

### scriptPubKey and witness
**Meaning:** The scriptPubKey is the locking condition stored in a Bitcoin output. The witness is the SegWit data, such as signatures, that a spending transaction provides to satisfy it, kept apart from the part that defines the transaction id.
**Usage:** "The node rejected the spend because the witness doesn't match the scriptPubKey."
**Related:** SegWit, Bitcoin address types (P2PKH, P2SH, P2WPKH, P2TR), UTXO, Bitcoin Script
**Plain:** One part is the lock on the coins, the other is the proof that opens it.
**Simple:** A padlock on a box and the key you present when you want to open it.

### BIP (Bitcoin Improvement Proposal)
**Meaning:** A design document that proposes a change, standard or process for Bitcoin, such as a wallet format or a consensus rule. Publishing one doesn't mean it has been accepted or activated.
**Usage:** "The wallet derives addresses following BIP 84, so another wallet can restore the same seed."
**Related:** soft fork, Bitcoin Core, seed phrase, Ethereum roadmap
**Plain:** A written suggestion for how Bitcoin should work or how software should handle something.
**Simple:** A suggestion posted for everyone to discuss: it only matters if people actually adopt it.

### transaction malleability
**Meaning:** The ability to change a signed transaction's id without changing what it does, for example by altering signature encoding before confirmation. SegWit fixed the common form for SegWit inputs, which made protocols like Lightning practical.
**Usage:** "Don't track pre-SegWit payments by txid alone, malleability can change it before it confirms."
**Related:** SegWit, transaction id, Lightning channel (payment channel), digital signature
**Plain:** A quirk where the same payment could get a different reference number before it was recorded.
**Simple:** A parcel gets a new tracking number on the way: the contents arrive, but your old number finds nothing.

### locktime (nLockTime)
**Meaning:** A Bitcoin transaction field that stops it from being mined before a given block height or time. It is enforced when at least one input has a non-final sequence number.
**Usage:** "Set the locktime to the current height, it discourages miners from reorganizing to take the fees."
**Related:** timelock, block height, Lightning channel (payment channel), sequence number
**Plain:** A setting that says a Bitcoin payment can't be recorded before a certain moment.
**Simple:** A post-dated check: you can hand it over today, but it can't be cashed before the date.

### covenant (Bitcoin covenant)
**Meaning:** A proposed script rule that restricts how coins may be spent next, for instance only to set destinations or amounts. Bitcoin would need a soft fork for general covenants, and several designs are under discussion.
**Usage:** "A covenant would let the vault force withdrawals through a delay address."
**Related:** BIP (Bitcoin Improvement Proposal), soft fork, Tapscript, timelock
**Plain:** An idea for Bitcoin where coins carry rules about where they may go next.
**Simple:** Gift money that can only be spent at certain shops, even after it leaves your hand.

### Tapscript
**Meaning:** The script rules used when a Taproot output is spent through one of its scripts. It uses Schnorr signatures, replaces the old multisig opcode with OP_CHECKSIGADD and leaves room for future opcodes.
**Usage:** "In Tapscript you build the threshold with OP_CHECKSIGADD, OP_CHECKMULTISIG is disabled."
**Related:** Taproot, Schnorr signature, Bitcoin Script, soft fork
**Plain:** The newer rulebook for spending conditions in Bitcoin's Taproot upgrade.
**Simple:** An updated edition of the lock manual, used only for the newest kind of lock.

### Lightning invoice (BOLT 11)
**Meaning:** A text string, often shown as a QR code, that requests a Lightning payment. It encodes the amount if set, the payment hash, the recipient, an expiry and optional routing hints, and is meant to be paid once.
**Usage:** "The invoice expired while the customer was looking for their wallet, generate a new one."
**Related:** Lightning channel (payment channel), multi-hop payment (payment routing), payment hash, preimage
**Plain:** A one-time payment request for Bitcoin's fast network, usually scanned as a QR code.
**Simple:** A bill with a barcode: scan it, pay once, and it's no longer good after its deadline.

### Lightning channel (payment channel)
**Meaning:** A two-party arrangement funded by an on-chain Bitcoin transaction, where the parties update their shares off-chain with signed transactions. Only opening and closing need to touch the chain.
**Usage:** "Open a bigger channel, ours is too small to route that payment."
**Related:** Lightning invoice (BOLT 11), inbound liquidity (channel liquidity), multi-hop payment (payment routing), settlement
**Plain:** Two people lock some bitcoin together and pay each other many times quickly, recording only the start and the end publicly.
**Simple:** A bar tab: you settle many drinks between you and pay the final total once.

### inbound liquidity (channel liquidity)
**Meaning:** The funds on the other side of your Lightning channels, which limit how much you can receive. Opening a channel yourself gives you outbound capacity, so you need others' funds or spending to gain inbound.
**Usage:** "The shop can't receive the payment because we have no inbound liquidity yet."
**Related:** Lightning channel (payment channel), multi-hop payment (payment routing), Lightning invoice (BOLT 11), submarine swap
**Plain:** How much money can flow toward you on the Lightning network right now.
**Simple:** Beads on a string: you can only receive if beads are sitting on the other person's end.

### multi-hop payment (payment routing)
**Meaning:** A Lightning payment passed through a chain of channels between sender and receiver. Hash and time locks make each hop conditional, so intermediaries can't keep the money, and they earn a small routing fee.
**Usage:** "Routing failed at the third hop for lack of liquidity, retry with another path."
**Related:** Lightning channel (payment channel), inbound liquidity (channel liquidity), HTLC, Lightning invoice (BOLT 11)
**Plain:** Your payment travels through several middlemen to reach someone you aren't directly connected to, and none can pocket it.
**Simple:** Passing a sealed envelope through friends, where each gets their small tip only if it reaches the end.

### Liquid Network
**Meaning:** A Bitcoin sidechain operated by a federation of members who sign blocks and hold the pegged-in bitcoin. It offers about one-minute blocks, confidential amounts and issuing other assets. You trust the federation.
**Usage:** "The exchanges settle in L-BTC on Liquid, it's quicker than waiting on the main chain."
**Related:** sidechain, Rootstock (RSK), wrapped bitcoin (WBTC), peg (soft peg, hard peg)
**Plain:** A side network for bitcoin run by a group of companies, faster and with more private amounts.
**Simple:** A members' cloakroom: you hand in your coat, use a token inside, and trust the staff to return it.

### Rootstock (RSK)
**Meaning:** A Bitcoin sidechain that runs EVM-compatible contracts, secured through merged mining by Bitcoin miners. Its coin, RBTC, is pegged to bitcoin through a bridge that relies on a group of functionaries.
**Usage:** "We can reuse our Solidity code on Rootstock and pay gas in RBTC."
**Related:** sidechain, merged mining, EVM, Liquid Network
**Plain:** A side network linked to Bitcoin that can run Ethereum-style programs.
**Simple:** A workshop built next to the vault, where your bitcoin-backed tokens can be put to work.

### BitVM
**Meaning:** A design for checking complex off-chain computation on Bitcoin without changing its consensus rules. An operator claims a result, and if it is wrong a challenger can prove it with a small on-chain step and penalize the operator.
**Usage:** "The bridge uses a BitVM-style scheme, so it stays honest as long as one challenger is watching."
**Related:** fraud proof, Tapscript, optimistic rollup, cross-chain bridge
**Plain:** A way to let Bitcoin settle disputes about big calculations without doing the whole calculation itself.
**Simple:** A referee who doesn't watch the whole match but checks the one disputed moment when someone objects.

### Ethereum Foundation (EF)
**Meaning:** A nonprofit that funds and coordinates Ethereum research, development and community work through grants and teams. It doesn't own or control the network, which independent client teams, validators and users run.
**Usage:** "We applied for an EF grant to keep maintaining the testing library."
**Related:** Ethereum roadmap, client (blockchain client), grant, decentralization
**Plain:** An organization that supports work on Ethereum. It helps out but can't switch the network on or off.
**Simple:** Like a charity that funds park maintenance without owning the visitors or deciding what they do.

### Ethereum roadmap
**Meaning:** The loosely agreed set of planned protocol improvements, such as cheaper rollup data, better staking and simpler node operation, delivered in network upgrades. Plans are discussed openly and can change.
**Usage:** "Check the roadmap before you design around this limit, an upcoming upgrade may change it."
**Related:** EIP, hard fork, Ethereum Foundation (EF), danksharding
**Plain:** A shared plan for how Ethereum should improve over time. It is not a fixed promise.
**Simple:** A city's building plan: the direction is clear, but dates and details still move.

### Farcaster and Lens
**Meaning:** Decentralized social network protocols where identity and follow relationships are anchored on chain, while much content is stored off chain. Different apps can read the same social graph.
**Usage:** "The user signs in with their Farcaster ID, and we pull their follows from the network."
**Related:** decentralized identity (DID), on-chain vs off-chain (on-chain data, off-chain data), wallet, dApp
**Plain:** Social media systems where your account belongs to you and can be used in different apps.
**Simple:** Keeping your phone number when you switch providers: your contacts come with you.
