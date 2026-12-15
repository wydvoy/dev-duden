### MEV (Maximal Extractable Value)
**Meaning:** The maximum value that can be extracted from block production by reordering, including, or censoring transactions within a block, beyond the base block rewards and gas fees.
**Usage:** "MEV searchers compete in the mempool to maximize value through sophisticated ordering strategies."
**Related:** Searcher, builder, relay, block, transaction

### Front-running
**Meaning:** The practice of inserting a transaction ahead of a known pending order to profit from price movements, typically by buying before a large trade drives up the price.
**Usage:** "The trader was front-run by a bot that saw the pending DEX swap in the mempool."
**Related:** Mempool, pending order, gas price, sandwich

### Back-running
**Meaning:** The practice of inserting a transaction immediately after a known pending order to profit from its price impact, often by selling into the price move the first order creates.
**Usage:** "The bot back-ran the large swap by selling the newly received tokens at the inflated price."
**Related:** Mempool, price impact, swap, liquidity

### Sandwich Attack
**Meaning:** A MEV strategy where a bot places a buy order before and a sell order after a victim's trade, capturing the price movement caused by the victim's order execution.
**Usage:** "The sandwich attack extracted 5 ETH by buying before and selling after the victim's large swap."
**Related:** Front-running, back-running, DEX, liquidity pool

### Searcher
**Meaning:** An actor (often automated) that scans the mempool for profitable opportunities, constructs specialized transactions, and submits them to builders for inclusion in blocks.
**Usage:** "Searchers use algorithms to detect arbitrage, liquidation, and sandwich opportunities in the mempool."
**Related:** MEV, builder, relay, transaction, mempool

### Builder
**Meaning:** An actor that assembles transactions into blocks, often purchasing bundles from searchers to maximize MEV, and submits the block to the relay for block proposal.
**Usage:** "The builder constructs the winning block by combining base transactions with MEV bundles."
**Related:** Block, searcher, relay, proposer, consensus

### Relay
**Meaning:** A service that forwards blocks between builders and proposers, enabling the separation of block construction and block proposal in the consensus layer.
**Usage:** "The relay receives candidate blocks from builders and forwards them to the proposer."
**Related:** Builder, proposer, block, consensus, MEV

### Transaction Ordering
**Meaning:** The process by which transactions are sequenced within a block, determined by gas price, priority fee, or sophisticated MEV strategies that reorder for maximum value.
**Usage:** "Transaction ordering in Ethereum follows gas price, but MEV can override this via private mempools."
**Related:** Mempool, gas price, priority fee, block, ordering

### Private Mempool
**Meaning:** A restricted mempool access model where only authorized participants (e.g., searchers, builders) can view pending transactions, reducing public front-running and sandwich attacks.
**Usage:** "Flashbots' private mempool limits public visibility of pending transactions to mitigate sandwich attacks."
**Related:** Mempool, searcher, builder, public, censorship

### Bundle (MEV Bundle)
**Meaning:** A pre-ordered set of transactions submitted as an atomic unit to builders, guaranteeing execution in sequence and allowing searchers to execute multi-step MEV strategies atomically.
**Usage:** "The searcher submitted a bundle containing a buy, the victim's trade, and a sell to sandwich the order."
**Related:** Atomic, searcher, builder, Flashbots, ordering

### Flashbots
**Meaning:** A MEV infrastructure ecosystem (Protect, Auction, Relay) that enables private transaction submission, bundle auctions, and MEV redistribution to mitigate harmful extraction.
**Usage:** "Traders use Flashbots Protect to submit swaps privately and avoid sandwich attacks."
**Related:** Bundle, private mempool, relay, MEV auction

### Mempool (Memory Pool)
**Meaning:** A node's local collection of unconfirmed transactions waiting to be included in blocks, sorted typically by gas price and arrival time.
**Usage:** "The public mempool exposes pending swaps to searchers, enabling front-running."
**Related:** Transaction pool, pending, gas price, ordering

### Arbitrage (Cross-DEX / Cyclical)
**Meaning:** Exploiting price differences for the same asset across exchanges or within a single pool, buying low on one venue and selling high on another atomically.
**Usage:** "The arbitrage bot bought ETH on Uniswap and sold it on SushiSwap within the same block via flash loan."
**Related:** Flash loan, price discrepancy, searcher

### Liquidation Bot / Liquidator
**Meaning:** An automated actor monitoring lending positions for health factor deterioration and executing liquidations to earn liquidation incentives before others.
**Usage:** "Liquidation bots raced to liquidate the undercollateralized loans when ETH crashed 20%."
**Related:** Lending, health factor, liquidation incentive, MEV

### JIT Liquidity (Just-In-Time)
**Meaning:** A MEV strategy where a searcher adds large liquidity narrowly around a victim's swap, captures fees from the range, then removes liquidity immediately after.
**Usage:** "JIT liquidity providers sandwich large swaps by adding concentrated liquidity only for that block."
**Related:** Liquidity pool, concentrated liquidity, fee capture

### CEX-DEX Arbitrage
**Meaning:** Arbitrage between centralized exchange prices and decentralized exchange prices, typically executed by searchers with deep capital and low latency.
**Usage:** "CEX-DEX arbitrageurs keep Uniswap prices aligned with Binance within seconds."
**Related:** Arbitrage, latency, price alignment

### Ordering Fairness
**Meaning:** The degree to which transaction ordering respects arrival time or is manipulation-resistant, a key consideration for exchanges and sequencers.
**Usage:** "Fair ordering protocols ensure first-come-first-served sequencing to prevent MEV manipulation."
**Related:** Sequencer, time-lock, ordering, fairness

### MEV Auction / Block Auction
**Meaning:** A competitive bidding process where builders bid for block space or proposers auction block production rights to the highest MEV-extracting bidder.
**Usage:** "The block auction awarded the right to build the next block to the highest-bidding searcher consortium."
**Related:** Builder, auction, proposer, PBS

### Proposer Payment / Block Reward Sharing
**Meaning:** Compensation flowing from builders to proposers for including MEV-rich blocks, a key incentive in PBS/MEV-Boost architectures.
**Usage:** "Builders pay proposers 90% of extracted MEV to win the block auction."
**Related:** MEV-Boost, PBS, builder, proposer

### Order Flow (Transaction Flow)
**Meaning:** The stream of user transactions entering the mempool or private ordering channels, valuable to searchers and validators for MEV extraction.
**Usage:** "Order flow auctions sell the right to back-run user swaps to the highest bidder."
**Related:** Mempool, private flow, searcher

### Order Flow Auction (OFA)
**Meaning:** A mechanism where wallets/intents auction back-running rights on user flow to searchers, redistributing MEV value back to users.
**Usage:** "Order flow auctions returned $0.02 per swap to users instead of pure searcher extraction."
**Related:** Back-running, intent, MEV redistribution

### Intent-Based MEV / Solver Competition
**Meaning:** Competition among solvers to fulfill user intents optimally, effects MEV by internalizing ordering and routing within solver bundles.
**Usage:** "Solver competition for intents reduced sandwich extraction by guaranteeing execution prices."
**Related:** Intent, solver, aggregator, CoW

### Atomic Arbitrage
**Meaning:** Arbitrage executed atomically within a single transaction (often via flash loan) guaranteeing profit or complete reversion with no capital risk.
**Usage:** "Atomic arbitrage guarantees either profit or a full revert with no principal at risk."
**Related:** Flash loan, atomicity, searcher

### Statistical Arbitrage (Latency Race)
**Meaning:** High-frequency strategies racing on price updates and mempool visibility to capture fleeting discrepancies before prices converge.
**Usage:** "Latency races on price feeds let statistical arbitragers capture micro-discrepancies."
**Related:** HFT, latency, price race

### SEO / MEV Supply Chain
**Meaning:** The ecosystem of actors (searchers, builders, relays, proposers, RPCs) that compose the MEV supply chain from transaction origin to block inclusion.
**Usage:** "The MEV supply chain spans wallets, RPCs, searchers, builders, relays, and proposers."
**Related:** PBS, builder, relay, proposer

### Censorship (Transaction Censorship)
**Meaning:** Deliberate exclusion of specific transactions or addresses from blocks by builders/proposers, often for compliance or competitive reasons.
**Usage:** "Builder censorship delayed sanctioned addresses, sparking debate over neutral relays."
**Related:** Inclusion, OFAC, builder policy

### Inclusion List (EIP-7805-ish / Inclusion Lists)
**Meaning:** A protocol mechanism requiring proposers/builders to include transactions from an inclusion list in blocks, limiting censorship and MEV discretion.
**Usage:** "Inclusion lists force builders to include user transactions even when unprofitable for MEV."
**Related:** Censorship resistance, proposer, builder constraints

### Threshold Encryption / Encrypted Mempool
**Meaning:** Mempools encrypting transactions until ordering is fixed, preventing front-running by hiding contents from searchers and builders until committed.
**Usage:** "Encrypted mempools use threshold decryption after ordering to eliminate sandwich attacks."
**Related:** Privacy, ordering, fairness, encryption

### Time-Boost / Order-Fairness by Delay
**Meaning:** Mechanisms imposing artificial delays or time-based ordering to enforce fairness (e.g., Arbitrum Timeboost auctioning priority).
**Usage:** "Timeboost auctions express lanes for faster ordering priority in exchange for fees."
**Related:** Arbitrum, ordering, express lane

### Express Lane (Timeboost)
**Meaning:** A paid priority lane in sequencers (e.g., Arbitrum Timeboost) allowing transactions to jump ahead for a fee, monetizing ordering rights transparently.
**Usage:** "Express lane bids give searchers 200ms ordering advantage for arbitrage."
**Related:** Timeboost, ordering, auction

### Priority Fee Auction / Gas Auction
**Meaning:** Competition via priority fees/tips to secure earlier block inclusion, an early form of ordering market distinct from MEV bundles.
**Usage:** "Gas auctions spiked priority fees to 500 gwei during NFT mint congestion."
**Related:** Priority fee, gas price, congestion

### Builder Competition / Centralization
**Meaning:** Market concentration among block builders (due to capital, RPC access, builder advantages) raising centralization concerns in PBS ecosystems.
**Usage:** "Builder centralization sees the top 3 builders construct 90% of blocks."
**Related:** PBS, centralization, relays

### Relay Centralization / Trusted Relay Risk
**Meaning:** Reliance on trusted relays that can censor, delay, or manipulate blocks, a centralization risk in MEV-Boost architectures.
**Usage:** "Relay centralization fears prompted development of permissionless relay alternatives."
**Related:** Relay, trust, censorship

### MEV Redistribution / Value Return
**Meaning:** Mechanisms returning extracted MEV to users, LPs, or stakers (fee switches, order flow auctions, PBS payments) instead of pure extractor profit.
**Usage:** "MEV redistribution via order-flow auctions returned 30% of extracted value to traders."
**Related:** Order flow, PBS, value sharing

### Burn of MEV / MEV Burn Mechanisms
**Meaning:** Protocols burning a portion of extracted MEV or using it to fund public goods, aligning incentives away from pure extraction.
**Usage:** "The protocol burns 50% of MEV fees, benefiting all token holders via deflation."
**Related:** Burn, redistribution, alignment

### Cross-Domain MEV (Cross-Rollup / Cross-Chain)
**Meaning:** MEV opportunities spanning multiple chains or rollups, e.g., L1-L2 arbitrage, sequencer ordering across domains, shared sequencer exploitation.
**Usage:** "Cross-domain MEV spans Ethereum and Arbitrum simultaneously via shared sequencers."
**Related:** Cross-rollup, shared sequencer, atomicity

### Indexer / Mempool Visibility (RPC MEV)
**Meaning:** The visibility advantage from controlling RPC endpoints or mempool views, enabling earlier transaction observation and MEV extraction.
**Usage:** "RPC-level mempool visibility gave the searcher a 50ms head start on every order."
**Related:** RPC, latency, mempool, visibility