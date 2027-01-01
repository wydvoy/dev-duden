### Optimistic Rollup
**Meaning:** A Layer-2 scaling solution that assumes transaction validity by default, publishes calldata on-chain, and uses fraud proofs to challenge invalid state changes during a dispute window.
**Usage:** "Optimistic rollups achieve high throughput by executing transactions off-chain and only posting proofs on-chain."
**Related:** Fraud proof, validity proof, rollup, bridge
**Plain:** Optimistic Rollup assumes transactions are valid by default. It posts transaction data on-chain and allows challenges if someone finds an error within a set time.
**Simple:** You send a message. The system trusts it's okay, but if someone says it's wrong, they can prove it before time runs out.

### ZK-Rollup
**Meaning:** A Layer-2 scaling solution that generates cryptographic validity proofs (zero-knowledge proofs) for batches of transactions, allowing immediate finality without a dispute window.
**Usage:** "ZK-rollups provide immediate transaction finality via succinct validity proofs."
**Related:** Validity proof, zk-SNARK, rollup, bridge
**Plain:** A ZK-rollup groups many transactions off the main chain and creates a cryptographic proof that they were done correctly. The main chain checks that one proof instead of re-running every transaction.
**Simple:** A clerk gets one stamped proof that 10 payments add up correctly. Checking that proof, not each payment, lets the clerk accept all 10.

### State Channel
**Meaning:** A bi-directional off-chain payment channel where participants sign mutual updates and only settle the final state on-chain, enabling near-instant and feeless transactions.
**Usage:** "State channels allow users to make hundreds of micropayments without on-chain fees per transaction."
**Related:** Payment channel, atomic settlement, closing transaction, multisig
**Plain:** A state channel lets two people send money back and forth quickly without using the main blockchain. They agree on the final amount and only record that once on the blockchain.
**Simple:** Two friends send each other money through a shared app. They only write the final balance on the blockchain, not every single payment.

### Sidechain
**Meaning:** An independent blockchain that runs parallel to the mainnet, connected via a two-way peg, with its own consensus and block producers, enabling interoperability and scalability.
**Usage:** "The sidechain processes high-frequency trades while anchoring final proofs to the mainnet."
**Related:** Two-way peg, federation, merge mining, interoperability
**Plain:** A sidechain is a separate blockchain linked to a main chain so assets can move between them. It has its own block producers and agreement rules, so it doesn't inherit the main chain's security.
**Simple:** A side road joins the highway at two ends. Cars can switch between them, but the side road has its own police and rules.

### Validity Proof
**Meaning:** A cryptographic proof (e.g., zk-proof) that mathematically verifies the correctness of off-chain execution, allowing on-chain state updates without re-executing all transactions.
**Usage:** "Validity proofs enable the rollup to commit state changes instantly with certainty."
**Related:** Zero-knowledge proof, zk-SNARK, fraud proof, proof system
**Plain:** A validity proof checks if off-chain actions are correct without redoing them. It lets the blockchain update its records safely.
**Simple:** You solve a puzzle off-screen. A magic stamp shows your answer is right, so the game board updates without checking the whole puzzle again.

### Fraud Proof
**Meaning:** A dispute mechanism where a party submits a proof that a rollup batch's execution is incorrect, challenging the operator and potentially slashing their bond if the challenge succeeds.
**Usage:** "A fraud proof can invalidate an optimistic rollup batch and revert its state changes."
**Related:** Optimistic rollup, dispute window, challenge, bond
**Plain:** A fraud proof is a way to challenge a blockchain operator's work. If the challenge is correct, the operator's bond is taken as punishment.
**Simple:** You see a wrong transaction on a blockchain. You show the mistake, and the person who added it loses their deposit.

### Sequencer
**Meaning:** The entity or algorithm that orders and batches transactions for a rollup, typically operating as a centralized or permissioned service before final settlement on L1.
**Usage:** "The rollup sequencer reorders transactions for maximum efficiency before posting to Ethereum."
**Related:** Transaction ordering, mempool, block builder, latency
**Plain:** A service that orders transactions for a rollup (a side network handling many transactions cheaply) and bundles them into batches before they are settled on the main chain. Often one company runs it.
**Simple:** A deli ticket machine decides who's served first, then the cashier sends the whole morning's orders to head office together.

### Bridging
**Meaning:** The process of locking assets on one chain and minting representation tokens on another, enabling cross-chain transfer of value and state.
**Usage:** "Users bridge ETH to the rollup by locking it on L1 and receiving rollup-native tokens."
**Related:** Lock-mint, two-way peg, exit, wrapped token
**Plain:** Bridging moves value between blockchains by locking assets on one and creating matching tokens on another. This lets users use their assets across different networks.
**Simple:** You lock coins in a vault on one blockchain. The other blockchain then issues matching tokens you can spend there.

### Withdrawal Delay
**Meaning:** The time it takes to move assets from a rollup back to the main chain. Optimistic rollups wait for a challenge period, typically about seven days; ZK rollups only need the validity proof to be published and checked, which usually takes minutes to hours.
**Usage:** "Optimistic rollups typically enforce a 7-day withdrawal delay for security."
**Related:** Exit, challenge period, bond, bridge
**Plain:** The waiting time when you move funds from a faster side network back to the main chain. Some networks wait about a week so errors can be disputed, others only until a mathematical proof is checked.
**Simple:** You ask to take coins back out. They're held for a set waiting period, so anyone who spots a bad result can object first.

### Rollup
**Meaning:** A Layer-2 scaling solution that executes transactions off-chain and posts compressed data and proofs to the main chain (L1), inheriting L1 security and vastly increasing throughput.
**Usage:** "Rollups batch thousands of transactions into a single L1 commitment to slash gas costs."
**Related:** Optimistic rollup, ZK-rollup, L1, batch
**Plain:** A rollup runs many transactions off the main chain, then posts compressed data and proofs back to it. It relies on the main chain for security while handling more transactions at lower cost.
**Simple:** A shop tallies hundreds of sales in a back room, then sends head office one short summary, so head office does far less work.

### Batch / Batch Commitment
**Meaning:** A bundle of multiple transactions grouped by the sequencer and submitted together to L1 as a single batch, with state root and data availability commitments.
**Usage:** "Each batch contains 100s of transactions committed with a single state root on L1."
**Related:** Sequencer, state root, batch root, data availability
**Plain:** A batch is a bundle of transactions the sequencer submits together to the main chain (L1). It carries a state root, a short fingerprint of the balances, plus a commitment that the data is published.
**Simple:** A courier packs many parcels into one box, labels it with a summary of what changed, so one trip replaces many.

### Canonical Bridge (Native Bridge)
**Meaning:** The official bridge contract shipped with a rollup or sidechain, providing trust-minimized asset transfers between L1 and L2 via lock-mint and burn-release mechanisms.
**Usage:** "Deposits via the canonical bridge are secured by the rollup's Ethereum settlement contract."
**Related:** Bridge, lock-mint, burn-release, trusted bridge
**Plain:** A canonical bridge is the official bridge shipped with a rollup or sidechain. It locks assets on one chain and issues matching tokens on the other, using contracts meant to limit extra trust.
**Simple:** You deposit coins into the network's own official bridge. It locks them on the main chain and issues matching tokens on the other chain.

### Trusted Bridge (Federated Bridge)
**Meaning:** A bridge relying on a federation or multisig committee to validate cross-chain transfers, offering faster settlement but weaker trust assumptions than canonical bridges.
**Usage:** "The trusted bridge uses a 7-of-10 federation to authorize withdrawals faster than the canonical bridge."
**Related:** Federation, multisig, canonical bridge, validator set
**Plain:** A trusted bridge relies on a federation, a fixed group of approvers, to confirm transfers between blockchains. It can be faster than the official bridge, but users must trust enough approvers to act honestly.
**Simple:** A bank vault opens once enough committee members sign. Transfers move faster, but you must trust those members to act honestly.

### Liquidity Network (Fast Bridge)
**Meaning:** A third-party liquidity provider system enabling near-instant cross-chain transfers by fronting liquidity on destination chain and settling later via canonical bridges.
**Usage:** "Fast bridges use liquidity networks to give users instant L2 balances while settlement takes hours."
**Related:** Canonical bridge, liquidity provider, settlement, rebalance
**Plain:** A liquidity network allows quick transfers between blockchains by using its own funds to give immediate access, then settling the actual transfer later through regular bridges.
**Simple:** You send money from Ethereum to another chain. The network gives you the funds right away, then fixes the transfer later using a regular bridge.

### Exit / Withdrawal (L2 to L1)
**Meaning:** The process of moving assets from a rollup back to the parent chain, involving burning L2 tokens and unlocking corresponding L1 assets after proof verification.
**Usage:** "The L2-to-L1 exit burns rollup tokens and releases the locked ETH after the challenge window."
**Related:** Deposit, burn-release, withdrawal delay, canonical bridge
**Plain:** When you move assets from a rollup to the main chain, the rollup tokens are destroyed and the main chain assets are released after checking the proof.
**Simple:** You send ETH from a rollup to the main chain. The rollup tokens disappear, and your ETH appears on the main chain after verification.

### Deposit (L1 to L2)
**Meaning:** The canonical bridge operation locking assets on L1 and minting equivalent tokens on L2, where the depositor receives L2-native representation.
**Usage:** "Depositing ETH to the rollup locks it on L1 and mints the equivalent on L2."
**Related:** Lock-mint, canonical bridge, wrapped token
**Plain:** A deposit locks your assets in a contract on the main blockchain. The rollup then creates an equivalent token for you to use there.
**Simple:** You hand 1 ETH to a locked vault on the main chain. The rollup then shows 1 ETH in your wallet to spend.

### Lock-and-Mint (Lock-Mint)
**Meaning:** A bridging mechanism where assets are locked in a contract on the source chain and equivalent representation tokens are minted on the destination chain.
**Usage:** "Lock-and-mint bridges represent wrapped BTC (WBTC) backed by BTC locked in custody."
**Related:** Burn-release, wrapped token, bridge
**Plain:** To move assets between blockchains, you lock them in a contract on the original chain, and get new tokens on the target chain that match their value.
**Simple:** You put a Bitcoin in a safe on one computer, then get a copy of it as a new token on another computer.

### Burn-and-Release (Burn-Mint Inverse)
**Meaning:** The inverse of lock-mint, where representation tokens are burned on the destination chain and corresponding underlying assets are released on the source chain.
**Usage:** "Burn-and-release removes wrapped tokens from supply before unlocking native assets."
**Related:** Lock-mint, exit, bridge
**Plain:** When wrapped tokens are burned (destroyed) on one network, the same amount of the original asset is released on its home network. This shrinks the wrapped token supply.
**Simple:** You lock a gold coin in a vault and get a paper receipt. Tearing up the receipt makes the vault hand your coin back.

### Canonical Token (Native Asset Representation)
**Meaning:** The official L2 representation of an L1 asset minted by the canonical bridge, distinguished from third-party wrapped versions by its trust assumptions.
**Usage:** "Canonical ETH on the rollup is minted 1:1 against locked ETH on L1."
**Related:** Wrapped token, canonical bridge, deposit
**Plain:** The canonical token is the official layer-2 copy of a layer-1 asset, created by the rollup's own bridge when the original is locked. Third-party wrapped copies depend on different parties you must trust.
**Simple:** You lock 1 ETH in the official vault on the main chain. The rollup then gives you 1 ETH to spend there, backed by the locked one.

### Sequencer Decentralization
**Meaning:** The effort to replace a single sequencer with a decentralized network of sequencers or shared sequencing layer, reducing censorship and single-point-of-failure risks.
**Usage:** "Shared sequencing lets multiple rollups use the same decentralized sequencer set."
**Related:** Sequencer, shared sequencer, censorship resistance
**Plain:** A sequencer orders transactions on a rollup, and often one party runs it. Decentralization shares that job among many operators, reducing the risk that one party can block transactions or halt the system.
**Simple:** One clerk sorts all the mail and can hold back a letter. Now several clerks take turns, so a letter held by one gets sorted by another.

### Shared Sequencer
**Meaning:** A sequencing service shared across multiple rollups, providing common ordering, MEV management, and atomic cross-rollup composability.
**Usage:** "The shared sequencer enables atomic transactions across three different rollups in one block."
**Related:** Sequencer, cross-rollup, atomicity
**Plain:** A shared sequencer is one ordering service used by several rollups. Because it orders their transactions together, actions that span those rollups can be arranged to succeed or fail together.
**Simple:** Three kitchens share one order board. A meal needing dishes from two kitchens is cooked together, so either both dishes come out or neither does.

### Based Rollup
**Meaning:** A rollup design where L1 block proposers sequence transactions (based on L1), inheriting L1 censorship resistance and avoiding a separate sequencer set.
**Usage:** "Based rollups let Ethereum proposers include rollup transactions directly in L1 blocks."
**Related:** Sequencer, L1 proposer, censorship resistance
**Plain:** A based rollup lets the main blockchain's block proposers order its transactions. It inherits that chain's resistance to censorship and needs no separate group of sequencers.
**Simple:** A rollup skips hiring its own orderers. Ethereum's block proposers, who pick transactions for each block, add the rollup's transactions into their blocks.

### Sovereign Rollup
**Meaning:** A rollup that posts data availability to another chain but maintains its own consensus and fork choice rule, independent of the DA layer's finality.
**Usage:** "Sovereign rollups fork independently while using Ethereum only for data availability."
**Related:** DA layer, fork choice, independence
**Plain:** A sovereign rollup stores its transaction data on another chain but decides for itself which transactions are valid and which version of its history to follow.
**Simple:** A class posts its notes on a public board but votes by its own rules on which notes count. The board only stores them.

### Validium
**Meaning:** A scaling solution similar to ZK-rollup but keeping data off-chain with a Data Availability Committee (DAC), trading trust assumptions for lower cost.
**Usage:** "Validium stores transaction data off-chain committee-held rather than on Ethereum."
**Related:** ZK-rollup, DAC, off-chain data
**Plain:** Validium uses proofs to show transactions are valid but keeps the transaction data off the main chain with a committee. That costs less, but you must trust the committee to keep the data available.
**Simple:** You give receipts to a few friends instead of pinning them on a public board. It's cheaper, but if they lose them, you can't prove yours.

### Volition
**Meaning:** A hybrid scaling mode where users choose per-transaction between on-chain data posting (rollup) and off-chain DAC data (validium) based on cost and privacy needs.
**Usage:** "Volition lets NFT transfers use cheap off-chain data while swaps post full on-chain data."
**Related:** Rollup, validium, DAC, data availability choice
**Plain:** Volition allows users to choose for each transaction whether to post data on the blockchain or use off-chain storage, depending on cost and privacy needs.
**Simple:** For each parcel you choose: a cheap drop-off kept by a trusted group, or a pricier public locker anyone can check.

### Plasma Chain
**Meaning:** An early L2-child chain architecture where a parent chain commits state roots and users exit via fraud proofs against operators, though largely superseded by rollups.
**Usage:** "Plasma used exit games and fraud proofs but suffered from data withholding issues."
**Related:** Exit game, fraud proof, child chain, superseded
**Plain:** A Plasma chain is a child blockchain that records only summaries on a main chain. Users can leave by proving fraud, but operators could withhold data, leaving users unable to prove it.
**Simple:** A side ledger sends only summaries to the main ledger. If its keeper hides the entries, you can't prove a wrong one.

### Exit Game
**Meaning:** A mechanism in optimistic systems where users can exit to L1 by proving ownership, with operators able to challenge fraudulent exits during a dispute period.
**Usage:** "Plasma's exit game let users withdraw directly from the parent chain with Merkle proofs."
**Related:** Fraud proof, challenge, optimistic
**Plain:** An exit game is a set of rules for leaving a layer-2 network. You show proof you own the assets, and during a waiting period others can challenge your exit if it's fraudulent.
**Simple:** You claim your coat with a ticket. For a waiting period someone can show the ticket is fake, and if so, you get no coat.

### Challenge Period (Dispute Window)
**Meaning:** The timeframe (typically 7 days for optimistic rollups) during which anyone can submit fraud proofs against a batch before it finalizes on L1.
**Usage:** "The 7-day challenge period gives watchtowers time to detect and dispute invalid batches."
**Related:** Fraud proof, optimistic rollup, bond
**Plain:** After an optimistic rollup posts a batch to the main chain, there is a waiting period, often 7 days, when anyone can prove it invalid. If no one does, the batch becomes final.
**Simple:** Scores are posted on a wall for a week. If someone proves one is wrong, it's thrown out before grades become final.

### Watchtower
**Meaning:** An independent party monitoring rollup batches posted on L1, verifying correctness and submitting fraud proofs if invalid state transitions are detected.
**Usage:** "Watchtowers scrutinize every batch root against locally recomputed state."
**Related:** Fraud proof, challenge, bond
**Plain:** A watchtower is an independent watcher that rechecks every batch of rollup transactions posted to the main chain. If it finds an invalid result, it submits a proof of the error to challenge the batch.
**Simple:** A checker redoes the math on every posted receipt. When one doesn't add up, they show their working to the judge, who rejects it.

### Bond (Rollup Bond)
**Meaning:** A stake posted by sequencers or provers that can be slashed if they submit invalid batches or fail to respond to fraud proof challenges.
**Usage:** "The sequencer posted a 250 ETH bond slashed upon a successful fraud proof."
**Related:** Slashing, fraud proof, stake
**Plain:** Sequencers and provers post a security deposit. If they act dishonestly or fail to respond to challenges, they lose this deposit.
**Simple:** A stall owner leaves a deposit with the market office. If a customer proves they sold fake goods, the office keeps the deposit.

### Forced Inclusion (Censorship Escape Hatch)
**Meaning:** A mechanism allowing users to bypass a censoring sequencer by submitting transactions directly to the L1 inbox contract, guaranteeing eventual inclusion.
**Usage:** "Forced inclusion via the L1 inbox ensures sequencer censorship can't permanently block users."
**Related:** Sequencer, censorship resistance, L1 inbox
**Plain:** If a sequencer refuses a transaction, you can send it to a contract on the main blockchain that works as an inbox. This guarantees it will eventually be included.
**Simple:** A game server ignores your move. You mail it to head office instead, and the office makes sure the server eventually plays it.

### L1 Inbox / Inbox Contract
**Meaning:** The L1 contract address where forced transactions and batch commitments are posted, enabling censorship resistance and sequencer bypass.
**Usage:** "Delayed transactions in the L1 inbox are picked up by the sequencer within 24 hours."
**Related:** Forced inclusion, sequencer, delay buffer
**Plain:** The L1 inbox is a contract on the main blockchain where users can post transactions and where batch records are stored. If the sequencer ignores a user, the posted transaction can still be included later.
**Simple:** A clerk ignores your order. You drop it in a public order box at head office, so it still gets filled later.

### DA Layer (Data Availability Layer)
**Meaning:** The blockchain or system providing data availability guarantees for rollups, ranging from Ethereum calldata/blobs to dedicated DA chains like Celestia or EigenDA.
**Usage:** "Rollups post data to Ethereum's DA layer via blobs for security and availability sampling."
**Related:** Data availability, blob, Celestia
**Plain:** The system where a rollup (a side network handling many transactions cheaply) publishes its transaction data so anyone can download and check it. It may be Ethereum itself or a separate chain built for storing such data.
**Simple:** A club posts every receipt on a public noticeboard, so any member can check the books, even if the treasurer disappears.

### Blob (EIP-4844 Blob)
**Meaning:** A large data chunk (128KB) carried in blob transactions, stored temporarily (~18 days) by the network for rollup data posting at low cost.
**Usage:** "ZK-rollups post validity-relevant data as blobs, slashing costs versus calldata."
**Related:** Blob transaction, DA layer, EIP-4844, calldata
**Plain:** A blob is a large chunk of data, 128KB, attached to a special transaction on Ethereum. The network keeps it for about 18 days, which lets rollups post their data at low cost.
**Simple:** A rollup sends a big parcel to a storage locker that empties itself after about 18 days. Because it's temporary, renting it costs less.

### Batch Root / Block Root
**Meaning:** A cryptographic commitment to a sequencer batch's contents, enabling fraud proofs to pinpoint disputed transactions.
**Usage:** "The batch root hashes all transaction hashes in the sequencer's block."
**Related:** State root, commitment, fraud proof
**Plain:** A batch root is a short code computed from every transaction in a batch. If any transaction changes, the code changes, which lets a challenger point to a disputed transaction.
**Simple:** A teacher seals all homework in one envelope stamped with a code from its contents. If one page is swapped, the code won't match.

### L2 Block
**Meaning:** A block produced by the rollup sequencer containing a batch of user transactions, with its own block number and hash before L1 settlement.
**Usage:** "L2 blocks arrive every 250ms from the sequencer for near-instant confirmations."
**Related:** Sequencer, batch, block time
**Plain:** An L2 block is a bundle of user transactions put together by a rollup's sequencer. It gets its own block number and hash, a unique fingerprint, before it settles on the main chain.
**Simple:** A cashier bundles the latest customers' orders into a numbered batch, stamped with a unique code, before sending it to head office.

### Fast Finality (Soft Confirmation)
**Meaning:** A sequencer's immediate (pre-L1) confirmation that a transaction is included, offering instant UX before cryptographic L1 finality proves it.
**Usage:** "Based rollups provide fast finality by letting L1 proposers give pre-confirmations."
**Related:** Pre-confirmation, sequencer, finality
**Plain:** Fast finality is the sequencer's immediate promise that your transaction is included, before the main chain confirms it. It feels instant, but it isn't fully settled until the main chain proves it.
**Simple:** A cashier stamps your receipt 'accepted' at once, so you can leave. The bank's official record comes later and makes it permanent.

### Pre-confirmation
**Meaning:** A promise (often economically bonded) by a sequencer or proposer that a transaction will be included in the next L1/rollup block, enabling instant UX.
**Usage:** "Pre-confirmations from the proposer let exchanges credit deposits within a second."
**Related:** Fast finality, soft confirmation, bonding
**Plain:** A pre-confirmation is a promise from a sequencer or proposer that your transaction will go into the next block, often backed by a deposit they'd lose if they break it. You see the result at once.
**Simple:** A courier promises your parcel rides the next truck and leaves a deposit. You get a receipt now; if he breaks the promise, he loses it.

### Soft Finality
**Meaning:** Sequencer-level finality that is reversible only by sequencer misbehavior, distinct from hard L1 finality proven by validity/fraud proofs.
**Usage:** "Users treat soft finality as final after sequencer receipts, though L1 proves it minutes later."
**Related:** Pre-confirmation, sequencer, hard finality
**Plain:** Soft finality means a transaction is considered complete once a sequencer confirms it, but it can be reversed if the sequencer acts improperly. This is different from hard finality, which is proven by the blockchain's security layer.
**Simple:** A cashier stamps your payment 'done' and you leave. It's only undone if the cashier cheats, and the bank's later record makes it permanent.

### Hard Finality (L1 Finality)
**Meaning:** Irreversible settlement on the parent chain after L1 confirms the rollup batch (via proof verification or challenge expiry), inheriting L1 security.
**Usage:** "Hard finality arrives when Ethereum finalizes the block containing the proof."
**Related:** L1 finality, validity proof, fraud proof expiry
**Plain:** Hard finality means a rollup batch can't be reversed once the main chain (L1) verifies its proof or its challenge window ends undisputed. From then on, it relies on L1's security.
**Simple:** You send tokens through a rollup. Once Ethereum verifies the proof for your batch, the payment is locked in and can't be reversed.

### Interoperability (Cross-Rollup / Cross-Chain)
**Meaning:** The ability for assets, messages, or state to move seamlessly between chains/rollups, often via bridges, shared sequencers, or messaging protocols.
**Usage:** "Interoperability layers let a swap span Ethereum, Arbitrum, and Base atomically."
**Related:** Bridge, messaging, cross-chain
**Plain:** Interoperability is the ability for assets, messages, or data to move between separate blockchains or rollups. It usually works through bridges, shared sequencers, or messaging protocols.
**Simple:** You send a game token into a bridge on one chain. A matching token appears on the other chain, so you can use it there.

### Cross-Chain Messaging
**Meaning:** A protocol enabling contracts on different chains to send authenticated messages and trigger actions, forming the basis for bridges and omnichain applications.
**Usage:** "Cross-chain messaging lets the L1 governance contract update parameters on three rollups."
**Related:** Bridge, message passing, interoperability
**Plain:** Cross-chain messaging lets a smart contract (a program on a blockchain) send an authenticated message to a contract on another chain and trigger an action there. Bridges are built on it.
**Simple:** A program on Ethereum sends a signed note to a program on Polygon. Polygon's program checks the note is genuine, then moves a token.

### Optimistic Bridge
**Meaning:** A bridge using optimistic assumptions with fraud proofs, where transfers finalize after a challenge period unless disputed.
**Usage:** "The optimistic bridge releases funds after 7 days unless a fraud proof intervenes."
**Related:** Fraud proof, challenge period, bridge
**Plain:** An optimistic bridge assumes transfers are valid. During a waiting period, anyone can challenge a transfer with a fraud proof; if no one does, the transfer finalizes.
**Simple:** You send tokens across a bridge and they wait in a holding period. If nobody proves the transfer is fake, the tokens are released to you.

### ZK Bridge
**Meaning:** A bridge using validity proofs to verify source chain state, enabling trustless cross-chain transfers confirmed by cryptographic proofs.
**Usage:** "ZK bridges prove source-chain locks with succinct proofs verified on the destination chain."
**Related:** Validity proof, light client, bridge
**Plain:** A ZK bridge uses a cryptographic validity proof to show the destination chain that something really happened on the source chain, such as coins being locked. This removes the need to trust a middleman.
**Simple:** You lock coins on Chain A. Chain B gets a short mathematical proof of the lock, checks it, then releases matching coins.

### Light-Client Bridge
**Meaning:** A bridge that verifies the source chain's headers on the destination chain using a light client, achieving trustless verification at higher operational cost.
**Usage:** "Light-client bridges relay block headers between chains for canonical state verification."
**Related:** Light client, header relay, verification
**Plain:** A light-client bridge runs a small verifier on the destination chain that checks the source chain's block headers. This proves transfers are real without trusting a middleman, but costs more to operate.
**Simple:** Chain B keeps a small checker. When Chain A's newest block summary arrives, the checker verifies it follows the rules, then accepts transfers backed by it.

### Liquidity Fragmentation
**Meaning:** The splitting of liquidity across many chains/rollups, reducing depth, increasing slippage, and complicating routing for traders.
**Usage:** "Liquidity fragmentation across 30 rollups forces routers to split orders across venues."
**Related:** Aggregation, routing, slippage
**Plain:** Liquidity fragmentation means the funds available for trading are split across many chains and rollups. Each pool is shallower, so large trades move prices more and are harder to route.
**Simple:** A town's apples are split among many tiny stalls. Each has few apples, so buying many raises the price, and you must visit several stalls.

### Chain Abstraction
**Meaning:** A UX paradigm hiding chain complexity (gas tokens, bridges, addresses) so users interact via intent without manually switching networks.
**Usage:** "Chain abstraction lets users pay with USDC on any chain while the solver handles bridging."
**Related:** Intent, solver, UX, abstraction
**Plain:** Chain abstraction hides blockchain details such as gas tokens, bridges, and separate addresses. A user states what they want, and the app handles the network switching behind the scenes.
**Simple:** You tap pay with USDC, a dollar-linked coin. The app bridges it to the shop's chain for you, so you never switch networks yourself.

### Intent (Transaction Intent)
**Meaning:** A user-declared desired outcome (e.g., swap X for at least Y) that solvers/relayers compete to fulfill across chains and venues.
**Usage:** "The intent specifies the minimum output, letting solvers find the optimal cross-chain route."
**Related:** Solver, chain abstraction, routing
**Plain:** A user tells a system what they want to achieve, like trading one item for another. Others then race to find the best way to make it happen.
**Simple:** You want to trade a cat for at least three fish. A helper finds the best place to get the most fish for your cat.

### Solver (Intent Solver)
**Meaning:** An actor that fulfills user intents by finding optimal routes, providing liquidity, and executing multi-step transactions atomically.
**Usage:** "Solvers compete to fulfill the intent at the best price across all DEXs and bridges."
**Related:** Intent, aggregator, routing
**Plain:** A solver is a party that fulfills a user's stated request. It finds a good route, supplies funds if needed, and runs the steps together so they all succeed or none do.
**Simple:** You ask for a game coin at the best price. Competing solvers compare stores, and the winner buys it and delivers it to you in one step.

### Appchain (Application-Specific Chain)
**Meaning:** A dedicated blockchain built for a single application, optimizing throughput and customization while interfacing with broader ecosystems via bridges.
**Usage:** "The trading appchain batches order matching off the main chain for sub-second finality."
**Related:** Sidechain, rollup, specialization, L3
**Plain:** An appchain is a blockchain built for one application only, so it can be tuned to that app's speed and needs. It still links to other blockchains through bridges.
**Simple:** A trading app runs its own chain, so its orders aren't stuck behind other apps' traffic. It uses a bridge to move coins to other chains.

### L3 (Layer 3)
**Meaning:** A chain built atop a rollup (L2), inheriting L2 security and posting to L1 via the L2, enabling application-specific scaling atop generic rollups.
**Usage:** "Gaming L3s settle eventually to Arbitrum Orbit L2s, then to Ethereum L1."
**Related:** Rollup, appchain, Orbit, recursive scaling
**Plain:** An L3 is a blockchain built on top of a rollup (L2). It inherits the L2's security and posts its data to the main chain (L1) through it, letting one application scale.
**Simple:** A game runs its own chain on top of a rollup. The game's records go to the rollup, which then posts them to Ethereum.

### Recursive Scaling
**Meaning:** Building chains-on-chains (L3 atop L2 atop L1) to compound throughout, with each layer inheriting security from its parent.
**Usage:** "Recursive scaling via L3s on Arbitrum rollups pushes throughput exponentially."
**Related:** L3, rollup, layering
**Plain:** Recursive scaling stacks chains on chains, such as an L3 on an L2 on L1. Each layer inherits security from the one below and aims to add more capacity.
**Simple:** A game runs trades on its own chain atop a rollup. The rollup bundles them for Ethereum, so Ethereum receives one batch, not every trade.

### Layer 1 (L1, base layer)
**Meaning:** The base blockchain that orders transactions, reaches consensus and provides final settlement, such as Ethereum or Bitcoin. Layer 2 systems post data or proofs to it.
**Usage:** "Posting data to L1 is our biggest cost, so we batch more per submission."
**Related:** Layer 2 (L2), mainnet, Rollup
**Plain:** Layer 1 is the main blockchain itself, the base that records and secures everything.
**Simple:** The main road that everything ultimately joins.

### Layer 2 (L2)
**Meaning:** A network built on top of a Layer 1 blockchain that executes transactions off the base chain and posts data or proofs back to it, gaining throughput and lower fees while inheriting much of L1's security. Rollups are the dominant form.
**Usage:** "We moved the game to an L2 because mainnet gas made every move cost a dollar."
**Related:** Layer 1 (L1), Rollup, zero-knowledge proof
**Plain:** A Layer 2 is a faster, cheaper network that sits on top of a main blockchain. It processes many transactions, then reports the results back to the main chain.
**Simple:** Like a tab at a bar: many small orders, settled with the bank in one payment at the end.

### IBC (Inter-Blockchain Communication)
**Meaning:** A protocol, originating in the Cosmos ecosystem, that lets independent chains pass authenticated messages and tokens using on-chain light clients of each other plus off-chain relayers, without a trusted bridge operator.
**Usage:** "Transfer the tokens over IBC; the relayer just carries packets, it can't forge them."
**Related:** Cosmos SDK, Cross-Chain Messaging, Light Client, bridge (bridge)
**Plain:** IBC (Inter-Blockchain Communication) is a standard way for separate blockchains to send each other messages and tokens securely, with each chain checking the other's records itself.
**Simple:** Like two countries' post offices that can each verify the other's official stamps, so couriers can't tamper with the letters.

### Lightning Network
**Meaning:** A layer 2 payment network on Bitcoin made of two-party payment channels funded on-chain. Payments move off-chain between channel updates and route across multiple channels using hashed timelock contracts, giving near-instant, low-fee payments.
**Usage:** "Small tips go over Lightning; only channel opens and closes hit the chain."
**Related:** State Channel, Bitcoin (BTC), SegWit (Segregated Witness), Layer 1 (L1, base layer)
**Plain:** The Lightning Network sits on top of Bitcoin so people can send small payments instantly and cheaply, only recording the final totals on the main blockchain.
**Simple:** Like running a bar tab all night and settling the bill once at the end, rather than paying per drink.

### rollup stages (Stage 0, Stage 1, Stage 2)
**Meaning:** A maturity scale, introduced by L2BEAT, for how far a rollup still depends on trusted operators. Stage 0 is largely operator-controlled, Stage 1 has working proofs with a limited security council, and Stage 2 is governed mainly by code.
**Usage:** "It's a Stage 0 rollup, so tell users that a small group can still upgrade the bridge."
**Related:** rollup, fraud proof, validity proof, Centralization Risk
**Plain:** A scale showing how much you must trust the people running a faster chain. A higher stage needs less trust.
**Simple:** Learning to cycle: held by a parent, then a hand hovering nearby, then riding alone.

### CCTP (Cross-Chain Transfer Protocol)
**Meaning:** Circle's protocol for moving USDC between chains by burning it on the source chain and minting it on the destination after Circle attests to the burn. It avoids wrapped USDC, but relies on Circle's attestation service. Since 2026 it also supports other tokens, such as EURC, some of which are locked instead of burned.
**Usage:** "Use CCTP so users receive native USDC and not a bridged copy."
**Related:** USDC and USDT, Burn-and-Release, bridging, canonical token
**Plain:** A way to move digital dollars between blockchains. They are destroyed on one chain and created again on the other, so no stand-in copies are needed.
**Simple:** Handing in a cheque at one branch, where it is shredded, and getting cash at another.

### cross-chain messaging protocols (LayerZero, CCIP, Wormhole, Hyperlane)
**Meaning:** Networks that deliver messages and token transfers between contracts on different chains. They differ in who verifies a message, such as oracle networks, guardian sets or configurable verifiers, so the application's security depends on that choice.
**Usage:** "Before picking a cross-chain messaging protocol, write down who could forge a message."
**Related:** Cross-Chain Messaging, trusted bridge, bridge exploit, IBC
**Plain:** Services that carry messages between separate blockchains. The key question is who confirms that a message is genuine.
**Simple:** Rival courier firms between two islands, each with a different way of checking the sender's seal.

### ERC-7683 (cross-chain intents standard)
**Meaning:** A draft standard for expressing cross-chain orders so that different solver networks can fill them through common order structures and settlement interfaces. Users state the desired result, and a filler advances the funds and is repaid later.
**Usage:** "Emit ERC-7683 orders so any compatible filler can compete for them."
**Related:** intent, solver, chain abstraction, liquidity fragmentation
**Plain:** A common order form for moving or swapping assets between chains. Different companies can compete to fulfil it.
**Simple:** One standard job slip on a noticeboard that any handyman in town can read and accept.

### EVM equivalence vs EVM compatibility
**Meaning:** EVM equivalence means a chain behaves like Ethereum down to opcodes, gas and tooling assumptions, so existing bytecode runs unchanged. EVM compatibility is looser: Solidity code mostly works, but some behavior or compilation differs.
**Usage:** "It's only EVM compatible, not equivalent, so rerun the gas and deployment tests there."
**Related:** EVM-compatible chain (EVM chain), zkEVM (zero-knowledge EVM), PUSH0 opcode, rollup
**Plain:** The EVM, or Ethereum Virtual Machine, runs Ethereum apps. Some chains copy it exactly, others only closely enough for most apps.
**Simple:** One phone charger fits like the original in every way. A cheaper one works too, but not with fast charging.

### batcher (batch submitter)
**Meaning:** The rollup service that collects ordered L2 transactions, compresses them and posts them to L1 as calldata or blobs. If it stops, L2 blocks may keep appearing but are not yet secured by L1.
**Usage:** "The batcher ran out of ETH for gas, so nothing has been posted to L1 for an hour."
**Related:** sequencer, batch / batch commitment, L1 data fee, blob (EIP-4844 blob)
**Plain:** It is the program that bundles many transactions from a cheaper side network and files them on the main blockchain.
**Simple:** A clerk collects a day's receipts, packs them into one envelope and mails it to head office.

### L1 data fee
**Meaning:** The part of a rollup transaction fee that covers publishing its data to Ethereum. It depends on the transaction's compressed size and L1 calldata or blob prices, and is charged in addition to L2 execution gas.
**Usage:** "Execution is cheap here, almost the whole fee is the L1 data fee because of that huge calldata."
**Related:** batcher (batch submitter), blob base fee (blob gas price), compression (rollup data compression), gas
**Plain:** On a side network you also pay a share of the cost of saving your transaction on the main blockchain.
**Simple:** An online order with a low item price plus a shipping charge that depends on how big your parcel is.

### compression (rollup data compression)
**Meaning:** Shrinking transaction batches before posting them to L1, using general compression and compact encodings such as replacing repeated addresses with indexes. Less posted data means lower fees for rollup users.
**Usage:** "Better compression on the batches cut our L1 costs without changing a single contract."
**Related:** batcher (batch submitter), L1 data fee, blob transaction (EIP-4844), calldata
**Plain:** The network squeezes transaction records into less space before storing them on the main chain, which makes each one cheaper.
**Simple:** Vacuum bags let you fit more clothes in one suitcase, so the baggage fee per shirt goes down.

### sequencer downtime (sequencer outage)
**Meaning:** A period when a rollup's sequencer stops accepting or ordering transactions, so L2 activity stalls. Funds stay recorded, and rollups with forced inclusion let users submit transactions through L1 after a delay.
**Usage:** "During the sequencer outage oracle prices froze, so the lending app should wait a grace period before liquidating."
**Related:** sequencer, forced inclusion (censorship escape hatch), sequencer decentralization, liveness
**Plain:** The single service that lines up transactions on a side network goes offline, and apps there stop responding for a while.
**Simple:** The only ticket window closes. Your money is safe, but you queue or use the slow counter at head office.

### data availability committee (DAC)
**Meaning:** A named group of parties that stores a chain's transaction data off chain and signs that it is available. Users trust that enough members will serve the data, which is cheaper than posting it to L1 but weaker.
**Usage:** "It's a validium with a seven-member DAC, so check how many signatures the contract requires."
**Related:** validium, data availability (DA), DA layer (data availability layer), volition
**Plain:** A few known organizations promise to keep the records and hand them out on request, in place of the main blockchain.
**Simple:** Several trusted neighbors each keep a copy of your spare key and promise to answer the door when you need it.

### security council
**Meaning:** A group of signers, usually acting through a multisig, that can upgrade or pause a rollup's contracts in emergencies, such as a bug in the proof system. Its power and signing threshold are a trust assumption users should check.
**Usage:** "The security council can upgrade instantly, so the fraud proofs aren't the last word yet."
**Related:** rollup stages (Stage 0, Stage 1, Stage 2), multisig (multi-signature), timelock (governance delay), emergency pause (guardian, pause guardian)
**Plain:** A small trusted committee that can step in and change or freeze the system if something goes badly wrong.
**Simple:** Building managers hold a master key for emergencies. That helps in a flood, but you must trust who holds it.

### bridged token vs native token (USDC.e)
**Meaning:** A bridged token is a representation minted by a bridge against funds locked on another chain, while a natively issued one comes from the asset's issuer on that chain. USDC.e commonly labels bridged USDC, which is a separate contract from native USDC.
**Usage:** "The pool uses USDC.e, but the user is holding native USDC, so the swap needs an extra hop."
**Related:** canonical bridge (native bridge), lock-and-mint (lock-mint), wrapped token (token representation), CCTP (Cross-Chain Transfer Protocol)
**Plain:** Two coins can look alike but come from different sources: one is a stand-in made by a transfer service, the other comes from the issuer.
**Simple:** A voucher for a brand's gift card, handed out by a reseller, is not the same as the card the brand itself sells.

### wrong network error
**Meaning:** The state where a wallet is connected to a different chain than the app requires, so contract reads or transactions would fail or hit the wrong addresses. Apps compare chain IDs and prompt the user to switch.
**Usage:** "Users keep hitting the wrong network error, show a switch button instead of just a red banner."
**Related:** chain ID (EIP-155), add network (wallet_addEthereumChain), connect wallet (wallet connection), EIP-1193 provider (window.ethereum)
**Plain:** Your wallet is set to one blockchain while the website expects another. Switching the setting usually fixes it.
**Simple:** Trying to use a transit card from one city on another city's buses.

### rollup-as-a-service (RaaS)
**Meaning:** A provider that deploys and runs a rollup for a project, typically covering the sequencer, batcher, bridge contracts and explorer on an existing rollup framework. The client trades control and independence for faster setup.
**Usage:** "We went with a RaaS provider, but we need to know who holds the upgrade keys."
**Related:** rollup, OP Stack (Optimism rollup framework), appchain (application-specific chain), sequencer
**Plain:** RaaS, short for rollup-as-a-service, means paying a company to set up and run your own side network for you.
**Simple:** Renting a fully staffed food truck instead of buying one and learning to keep the engine running.

### interactive fraud proof (bisection game)
**Meaning:** A dispute protocol where challenger and proposer repeatedly halve a disputed computation until they reach a single step. Only that step is then executed on L1 to decide who was wrong, and the loser forfeits a bond.
**Usage:** "The bisection game narrows millions of instructions down to one, so L1 barely has to compute anything."
**Related:** fraud proof, optimistic rollup, challenge period (dispute window), output root proposer (state proposer)
**Plain:** Two sides who disagree about a long calculation keep cutting it in half until they find the exact step in question, which a judge checks.
**Simple:** Two people disagree about a long sum. They compare halfway totals again and again until one single addition is left to check.

### ZK proving cost (proof generation time)
**Meaning:** The hardware, money and time needed to generate validity proofs for batches of transactions. It affects L2 fees and how quickly state finalizes on L1, and is far higher than the cost of verifying the proof.
**Usage:** "Proving cost dominates our bill at low traffic, so we batch longer and accept slower finality."
**Related:** validity proof, ZK-rollup, GPU proving (proof acceleration), recursive proof and proof aggregation (proof recursion, folding)
**Plain:** Producing a mathematical proof that transactions were handled correctly takes a lot of computing, which users partly pay for.
**Simple:** Writing out a full audited report takes days, while a reviewer can check its signature page in a minute.

### output root proposer (state proposer)
**Meaning:** The rollup role that periodically submits a commitment to L2 state, called an output root, to a contract on L1. Withdrawals are proven against it, and in optimistic rollups it can be challenged before it counts.
**Usage:** "Withdrawals can't be proven yet because the proposer hasn't posted an output root past that block."
**Related:** state root, challenge period (dispute window), exit / withdrawal (L2 to L1), batcher (batch submitter)
**Plain:** It is the participant that regularly reports to the main blockchain a fingerprint of the side network's current balances.
**Simple:** A branch manager sends head office a signed closing balance each evening, which auditors can dispute for a while.
