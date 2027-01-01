### MEV (Maximal Extractable Value)
**Meaning:** The maximum value that can be extracted from block production by reordering, including, or censoring transactions within a block, beyond the base block rewards and gas fees.
**Usage:** "MEV searchers compete in the mempool to maximize value through sophisticated ordering strategies."
**Related:** Searcher, builder, relay, transaction
**Plain:** MEV is the extra profit someone who builds a block can earn by choosing which transactions to include, leave out, or put first, beyond normal rewards and fees.
**Simple:** A block builder picks the order of waiting transactions. Putting a profitable one first earns them extra money.

### Front-running
**Meaning:** The practice of inserting a transaction ahead of a known pending order to profit from price movements, typically by buying before a large trade drives up the price.
**Usage:** "The trader was front-run by a bot that saw the pending DEX swap in the mempool."
**Related:** Mempool, pending order, gas price, sandwich
**Plain:** Front-running means placing your own transaction ahead of someone's visible pending order, so you profit when their order moves the price.
**Simple:** You see a shopper about to buy many apples. You buy first, the price rises after their purchase, and you sell yours for more.

### Back-running
**Meaning:** The practice of inserting a transaction immediately after a known pending order to profit from its price impact, often by selling into the price move the first order creates.
**Usage:** "The bot back-ran the large swap by selling the newly received tokens at the inflated price."
**Related:** Mempool, price impact, swap, liquidity
**Plain:** A trader sends a transaction right after someone else's pending order to profit from the price change that order causes.
**Simple:** You see a big trade coming. You send your own trade right after to sell at the higher price it creates.

### Sandwich Attack
**Meaning:** A MEV strategy where a bot places a buy order before and a sell order after a victim's trade, capturing the price movement caused by the victim's order execution.
**Usage:** "The sandwich attack extracted 5 ETH by buying before and selling after the victim's large swap."
**Related:** Front-running, back-running, DEX, liquidity pool
**Plain:** A bot places a buy just before a trader's order and a sell just after it, profiting from the price shift the trader's order causes.
**Simple:** A bot buys a coin just before your big buy. Your buy raises the price, so the bot sells right after for a gain.

### Searcher
**Meaning:** An actor (often automated) that scans the mempool for profitable opportunities, constructs specialized transactions, and submits them to builders for inclusion in blocks.
**Usage:** "Searchers use algorithms to detect arbitrage, liquidation, and sandwich opportunities in the mempool."
**Related:** MEV, builder, transaction, mempool
**Plain:** A searcher is a person or automated program that scans pending transactions for profit opportunities, builds its own transactions to capture them, and sends them to block builders to include.
**Simple:** A robot reads the public list of waiting payments, spots a profitable gap, and sends its own request to a block builder to include.

### Builder
**Meaning:** An actor that assembles transactions into blocks, often purchasing bundles from searchers to maximize MEV, and submits the block to the relay for block proposal.
**Usage:** "The builder constructs the winning block by combining base transactions with MEV bundles."
**Related:** searcher, relay, proposer, consensus
**Plain:** A builder assembles transactions, including paid bundles from searchers, into a block ordered to earn the most value, then offers that block to a relay so a proposer can choose it.
**Simple:** A builder packs payments into one box, putting the most profitable first, then hands it to a relay so a proposer can pick it.

### Relay
**Meaning:** A service that forwards blocks between builders and proposers, enabling the separation of block construction and block proposal in the consensus layer.
**Usage:** "The relay receives candidate blocks from builders and forwards them to the proposer."
**Related:** Builder, proposer, consensus, MEV
**Plain:** A relay transfers blocks from builders to proposers, letting them work separately in the consensus process.
**Simple:** A builder makes a block, then a relay sends it to the proposer who adds it to the chain.

### Transaction Ordering
**Meaning:** The process by which transactions are sequenced within a block, determined by gas price, priority fee, or sophisticated MEV strategies that reorder for maximum value.
**Usage:** "Transaction ordering in Ethereum follows gas price, but MEV can override this via private mempools."
**Related:** Mempool, gas price, priority fee, block
**Plain:** Transaction ordering is how transactions are sequenced in a block, usually by the fee paid. Block builders can instead reorder them, such as by placing bundles, to earn more.
**Simple:** At a busy counter, whoever tips most gets served first. A rival tips more, or pays the clerk privately, and jumps ahead of you.

### Private Mempool
**Meaning:** A restricted mempool access model where only authorized participants (e.g., searchers, builders) can view pending transactions, reducing public front-running and sandwich attacks.
**Usage:** "Flashbots' private mempool limits public visibility of pending transactions to mitigate sandwich attacks."
**Related:** Mempool, searcher, builder, censorship
**Plain:** A private mempool holds pending transactions where only approved parties, such as builders, can see them. Hiding them from the public reduces front-running and sandwich attacks.
**Simple:** You hand your order to a trusted clerk instead of posting it on a public board, so fewer strangers can see it and jump ahead.

### Bundle (MEV Bundle)
**Meaning:** A pre-ordered set of transactions submitted as an atomic unit to builders, guaranteeing execution in sequence and allowing searchers to execute multi-step MEV strategies atomically.
**Usage:** "The searcher submitted a bundle containing a buy, the victim's trade, and a sell to sandwich the order."
**Related:** Atomic, searcher, builder, Flashbots
**Plain:** A bundle is a set of transactions sent to a builder as one unit in a fixed order. They are included together in that order, or not at all.
**Simple:** You staple three order slips together and hand them to a clerk. The clerk processes all three in order, or none at all.

### Flashbots
**Meaning:** A MEV infrastructure ecosystem (Protect, Auction, Relay) that enables private transaction submission, bundle auctions, and MEV redistribution to mitigate harmful extraction.
**Usage:** "Traders use Flashbots Protect to submit swaps privately and avoid sandwich attacks."
**Related:** Bundle, private mempool, relay, MEV auction
**Plain:** Flashbots is a set of services for sending transactions privately and auctioning transaction bundles. It aims to limit harmful profit-taking from transaction ordering and share some of that value.
**Simple:** You send your trade through a private door instead of the public lobby, so fewer bots spot it early and jump ahead.

### Mempool (Memory Pool)
**Meaning:** A node's local collection of unconfirmed transactions waiting to be included in blocks, sorted typically by gas price and arrival time.
**Usage:** "The public mempool exposes pending swaps to searchers, enabling front-running."
**Related:** Transaction pool, pending, gas price, ordering
**Plain:** A mempool is a network computer's waiting list of transactions not yet in a block, usually ordered by fee offered and arrival time.
**Simple:** You send a payment and it waits in a public line before joining a block. Anyone watching the line can see it and react first.

### Arbitrage (Cross-DEX / Cyclical)
**Meaning:** Exploiting price differences for the same asset across exchanges or within a single pool, buying low on one venue and selling high on another atomically.
**Usage:** "The arbitrage bot bought ETH on Uniswap and sold it on SushiSwap within the same block via flash loan."
**Related:** Flash loan, price discrepancy, searcher
**Plain:** A trader buys the same asset at a lower price on one exchange and sells it at a higher price on another, making a profit from the price difference in a single transaction.
**Simple:** You buy a toy for $5 at one store and sell it for $10 at another, all in one quick trip to make a $5 profit.

### Liquidation Bot / Liquidator
**Meaning:** An automated actor monitoring lending positions for health factor deterioration and executing liquidations to earn liquidation incentives before others.
**Usage:** "Liquidation bots raced to liquidate the undercollateralized loans when ETH crashed 20%."
**Related:** Lending, health factor, liquidation incentive, MEV
**Plain:** A liquidation bot watches crypto loans and, when a borrower's pledged collateral falls too low in value, steps in to close the position and earn a reward before rival bots do.
**Simple:** A pawn shop holds a bike for a loan. When the bike's value drops too low, the first worker to settle it earns a bonus.

### JIT Liquidity (Just-In-Time)
**Meaning:** A MEV strategy where a searcher adds large liquidity narrowly around a victim's swap, captures fees from the range, then removes liquidity immediately after.
**Usage:** "JIT liquidity providers sandwich large swaps by adding concentrated liquidity only for that block."
**Related:** Liquidity pool, concentrated liquidity, fee capture
**Plain:** A trader adds a large amount to a trading pool just before a big swap, earns fees from that swap, then withdraws right afterward.
**Simple:** You lend extra cash to a currency booth just before a big customer arrives. You earn a cut of its fee, then take your cash back.

### CEX-DEX Arbitrage
**Meaning:** Arbitrage between centralized exchange prices and decentralized exchange prices, typically executed by searchers with deep capital and low latency.
**Usage:** "CEX-DEX arbitrageurs keep Uniswap prices aligned with Binance within seconds."
**Related:** Arbitrage, latency, price alignment
**Plain:** Traders profit from price gaps between company-run exchanges and blockchain-based exchanges, buying where the price is lower and selling where it is higher. Speed and large funds matter.
**Simple:** A coin is cheaper on a company-run exchange than a blockchain one. You buy cheap, sell dear quickly, and keep the difference.

### Ordering Fairness
**Meaning:** The degree to which transaction ordering respects arrival time or is manipulation-resistant, a key consideration for exchanges and sequencers.
**Usage:** "Fair ordering protocols ensure first-come-first-served sequencing to prevent MEV manipulation."
**Related:** Sequencer, time-lock, ordering, fairness
**Plain:** Ordering fairness measures how closely transactions are processed in arrival order and how hard it is for anyone to manipulate that order.
**Simple:** Two people join a queue. Fair rules serve the earlier one first, even if the later one offers extra money to cut ahead.

### MEV Auction / Block Auction
**Meaning:** A competitive bidding process where builders bid for block space or proposers auction block production rights to the highest MEV-extracting bidder.
**Usage:** "The block auction awarded the right to build the next block to the highest-bidding searcher consortium."
**Related:** Builder, auction, proposer, PBS
**Plain:** In a block auction, builders bid to pay the validator chosen for the next block so their block is picked. The highest-paying block usually wins.
**Simple:** Several bakers offer a shop owner money to sell their cake today. The owner picks the highest offer, so that baker's cake is displayed.

### Proposer Payment / Block Reward Sharing
**Meaning:** Compensation flowing from builders to proposers for including MEV-rich blocks, a key incentive in PBS/MEV-Boost architectures.
**Usage:** "Builders pay proposers 90% of extracted MEV to win the block auction."
**Related:** MEV-Boost, PBS, builder, proposer
**Plain:** Builders pay the proposer, the validator chosen to add the next block, for including their profitable block. This payment gives proposers a strong reason to pick it.
**Simple:** A baker pays a shop owner to display the baker's cake, because it will sell well. The payment gives the owner a reason to pick it.

### Order Flow (Transaction Flow)
**Meaning:** The stream of user transactions entering the mempool or private ordering channels, valuable to searchers and validators for MEV extraction.
**Usage:** "Order flow auctions sell the right to back-run user swaps to the highest bidder."
**Related:** Mempool, private flow, searcher
**Plain:** Order flow is the stream of user transactions arriving through the public waiting list or private channels. Searchers and validators value it because seeing these orders early lets them profit from ordering.
**Simple:** Customers' orders pour into a shop. Traders value seeing them first, because knowing a big order is coming lets them plan a profitable move.

### Order Flow Auction (OFA)
**Meaning:** A mechanism where wallets/intents auction back-running rights on user flow to searchers, redistributing MEV value back to users.
**Usage:** "Order flow auctions returned $0.02 per swap to users instead of pure searcher extraction."
**Related:** Back-running, intent, MEV redistribution
**Plain:** In an order flow auction, a wallet auctions searchers the right to back-run a user's transaction, meaning to place their own right after it. Some of the value goes back to the user.
**Simple:** Your wallet lets bidders compete for the right to act right after your trade. The winner's payment is partly passed back to you.

### Intent-Based MEV / Solver Competition
**Meaning:** Competition among solvers to fulfill user intents optimally, effects MEV by internalizing ordering and routing within solver bundles.
**Usage:** "Solver competition for intents reduced sandwich extraction by guaranteeing execution prices."
**Related:** Intent, solver, aggregator, CoW
**Plain:** Users state the result they want, such as swapping one coin for another, and solvers compete to deliver it. Solvers choose the ordering and routing themselves, changing how MEV profit arises.
**Simple:** You tell several couriers where your parcel must go. They compete, plan the route themselves, and the best offer wins your delivery.

### Atomic Arbitrage
**Meaning:** Arbitrage executed atomically within a single transaction (often via flash loan) guaranteeing profit or complete reversion with no capital risk.
**Usage:** "Atomic arbitrage guarantees either profit or a full revert with no principal at risk."
**Related:** Flash loan, atomicity, searcher
**Plain:** Atomic arbitrage does the buy and sell inside one all-or-nothing transaction, often with borrowed funds. If the profit isn't there, the whole transaction cancels, so the trader's principal isn't at risk.
**Simple:** You ask a clerk to buy a game and resell it elsewhere as one package. If the resale won't pay, the clerk cancels both.

### Statistical Arbitrage (Latency Race)
**Meaning:** High-frequency strategies racing on price updates and mempool visibility to capture fleeting discrepancies before prices converge.
**Usage:** "Latency races on price feeds let statistical arbitragers capture micro-discrepancies."
**Related:** HFT, latency, price race
**Plain:** Traders use very fast computers to spot brief price gaps between markets and trade on them before rivals do. The fastest captures the gap before prices even out.
**Simple:** Two shoppers spot a candy bar cheaper online than in the store. Both race to buy and resell; the faster one profits before prices match.

### MEV supply chain
**Meaning:** The chain of parties that carry a transaction from a user into a block and compete for the value of its ordering: wallets and RPC services, searchers, block builders, relays and block proposers.
**Usage:** "Map the MEV supply chain first so we know who can see the swap before it lands in a block."
**Related:** MEV (Maximal Extractable Value), Searcher, Builder, Relay
**Plain:** A user's transaction passes through several parties before it is recorded in a block (a batch of records). Some arrange the order to earn extra money.
**Simple:** Your concert request goes through an app, a ticket agent and a queue manager before reaching the door, and each can affect your place in line.

### Censorship (Transaction Censorship)
**Meaning:** Deliberate exclusion of specific transactions or addresses from blocks by builders/proposers, often for compliance or competitive reasons.
**Usage:** "Builder censorship delayed sanctioned addresses, sparking debate over neutral relays."
**Related:** Inclusion, OFAC, builder policy
**Plain:** Censorship is when builders or proposers deliberately leave certain transactions or addresses out of blocks, often to follow legal rules or to gain a competitive edge.
**Simple:** A mail clerk refuses to load one sender's letters on the truck because of a rule, so those letters wait for another truck.

### inclusion list (FOCIL, EIP-7805)
**Meaning:** A list of transactions that a block must contain, so that builders can't censor them. Ethereum's design FOCIL, EIP-7805, lets a committee of validators publish such lists for every slot, and it is planned for the Hegota upgrade.
**Usage:** "With inclusion lists a builder can't silently leave out a valid transaction."
**Related:** Censorship, proposer, block builder, Proposer-Builder Separation
**Plain:** An inclusion list names transactions that a block's creators must include. This limits their ability to ignore or delay those transactions, even when leaving them out would be more profitable.
**Simple:** A baker must bake an order from a waiting list, even though another order would pay more. So no customer is ignored.

### Threshold Encryption / Encrypted Mempool
**Meaning:** Mempools encrypting transactions until ordering is fixed, preventing front-running by hiding contents from searchers and builders until committed.
**Usage:** "Encrypted mempools use threshold decryption after ordering to eliminate sandwich attacks."
**Related:** Privacy, ordering, fairness, encryption
**Plain:** An encrypted mempool keeps waiting transactions locked until their order is fixed. A group of key holders then unlocks them together, so searchers and builders can't read them early to reorder for profit.
**Simple:** Sealed letters are lined up first. Only then does a group of keyholders open them together, so nobody can peek early and cut ahead.

### Time-Boost / Order-Fairness by Delay
**Meaning:** Mechanisms imposing artificial delays or time-based ordering to enforce fairness (e.g., Arbitrum Timeboost auctioning priority).
**Usage:** "Timeboost auctions express lanes for faster ordering priority in exchange for fees."
**Related:** Arbitrum, ordering, express lane
**Plain:** Some systems make ordering depend on time. In Arbitrum's Timeboost, people bid for priority, and everyone else's transactions are held briefly, so the highest bidder's transactions can be ordered first.
**Simple:** At a ticket window, one person pays to skip a short waiting time. Everyone else waits a moment, so the payer is served first.

### Express Lane (Timeboost)
**Meaning:** A paid priority lane in sequencers (e.g., Arbitrum Timeboost) allowing transactions to jump ahead for a fee, monetizing ordering rights transparently.
**Usage:** "Express lane bids give searchers 200ms ordering advantage for arbitrage."
**Related:** Timeboost, ordering, auction
**Plain:** An express lane is a paid fast route for transactions in a rollup, such as Arbitrum's Timeboost. The winning bidder skips a short delay that other users' transactions face, so theirs are ordered first.
**Simple:** A shop sells one fast checkout pass. The pass holder pays, skips the short hold everyone else waits, and gets served first.

### Priority Fee Auction / Gas Auction
**Meaning:** Competition via priority fees/tips to secure earlier block inclusion, an early form of ordering market distinct from MEV bundles.
**Usage:** "Gas auctions spiked priority fees to 500 gwei during NFT mint congestion."
**Related:** Priority fee, gas price, congestion
**Plain:** Users compete by offering higher tips so their transactions are included in a block sooner. When many people want space at once, tips rise and higher tips usually get earlier spots.
**Simple:** At a crowded ticket sale, buyers offer bigger tips to the seller. The seller serves the biggest tippers first, so they get in sooner.

### Builder Competition / Centralization
**Meaning:** Market concentration among block builders (due to capital, RPC access, builder advantages) raising centralization concerns in PBS ecosystems.
**Usage:** "Builder centralization sees the top 3 builders construct 90% of blocks."
**Related:** PBS, centralization, relays
**Plain:** Builder centralization means a small number of block builders create most blocks. That reduces competition and gives those few more influence over which transactions get included.
**Simple:** A few bakeries bake most of a town's bread. If they refuse some orders, customers have few other places to go.

### Relay Centralization / Trusted Relay Risk
**Meaning:** Reliance on trusted relays that can censor, delay, or manipulate blocks, a centralization risk in MEV-Boost architectures.
**Usage:** "Relay centralization fears prompted development of permissionless relay alternatives."
**Related:** Relay, trust, censorship
**Plain:** Trusted relays in blockchain systems can control which blocks are shared, creating a central point of failure. This risks censorship, delays, or manipulation of transactions.
**Simple:** A gatekeeper decides which cars can enter a highway. If they block some, traffic gets stuck and others get delayed.

### MEV Redistribution / Value Return
**Meaning:** Mechanisms returning extracted MEV to users, LPs, or stakers (fee switches, order flow auctions, PBS payments) instead of pure extractor profit.
**Usage:** "MEV redistribution via order-flow auctions returned 30% of extracted value to traders."
**Related:** Order flow, PBS, value sharing
**Plain:** MEV is profit made by controlling transaction order. Redistribution sends part of that profit back to users, liquidity providers, or stakers, for example through order-flow auctions, instead of leaving it all with the extractors.
**Simple:** A reseller profits by grabbing early spots in line. A new rule makes them give part of that profit back to the people behind.

### Burn of MEV / MEV Burn Mechanisms
**Meaning:** Protocols burning a portion of extracted MEV or using it to fund public goods, aligning incentives away from pure extraction.
**Usage:** "The protocol burns 50% of MEV fees, benefiting all token holders via deflation."
**Related:** Burn, redistribution, alignment
**Plain:** MEV burn destroys part of the profit made from controlling transaction order, instead of letting extractors keep it. Some designs spend that value on public goods instead.
**Simple:** A rule shreds part of a reseller's profit, or spends it on a community project, so grabbing early spots in line pays less.

### Cross-Domain MEV (Cross-Rollup / Cross-Chain)
**Meaning:** MEV opportunities spanning multiple chains or rollups, e.g., L1-L2 arbitrage, sequencer ordering across domains, shared sequencer exploitation.
**Usage:** "Cross-domain MEV spans Ethereum and Arbitrum simultaneously via shared sequencers."
**Related:** Cross-rollup, shared sequencer, atomicity
**Plain:** Cross-domain MEV is profit from transaction ordering that spans several blockchains or rollups, such as exploiting price gaps between Ethereum and Arbitrum.
**Simple:** A coin is cheaper on one blockchain than another. A trader buys it there, sells it on the other, and keeps the gap.

### Indexer / Mempool Visibility (RPC MEV)
**Meaning:** The visibility advantage from controlling RPC endpoints or mempool views, enabling earlier transaction observation and MEV extraction.
**Usage:** "RPC-level mempool visibility gave the searcher a 50ms head start on every order."
**Related:** RPC, latency, mempool, visibility
**Plain:** Whoever controls an RPC endpoint, the gateway users send transactions through, can see pending transactions before others do. That early view lets them act first and profit from transaction order.
**Simple:** A mailroom clerk sees customers' orders before anyone else. Knowing them early, the clerk can act first and profit.

### transaction index (position in block)
**Meaning:** The place of a transaction within its block, starting at zero. It determines execution order, so it matters for trading outcomes and for sorting events from the same block.
**Usage:** "Order the events by block number, then transaction index, then log index."
**Related:** MEV, event log, block height, sandwich attack
**Plain:** The spot a transaction has in line inside its batch.
**Simple:** Your place number in a queue decides whether you get the last ticket.

### private RPC (MEV-protected RPC)
**Meaning:** An RPC endpoint that sends your transaction directly to block builders or a protected relay instead of the public mempool, so others can't easily sandwich or front-run it. You trust the operator, and inclusion may be slower.
**Usage:** "Send the big swap through the private RPC so bots can't see it coming."
**Related:** mempool, sandwich attack, backrun rebate (MEV rebate), block builder
**Plain:** A private route for your transaction, so others can't spot it and jump ahead.
**Simple:** Handing your bid in a sealed envelope instead of announcing it in the room.

### backrun rebate (MEV rebate)
**Meaning:** A share of the profit a searcher makes by trading right after your transaction, paid back to you or your wallet. It is offered through private order flow services that auction the right to backrun.
**Usage:** "With the protected endpoint the user gets part of the backrun value back."
**Related:** MEV, private RPC (MEV-protected RPC), searcher, arbitrage
**Plain:** If your trade creates a profit chance for a bot, you get some of that profit back.
**Simple:** Someone earns by tidying up after your big purchase and hands you a slice of the fee.

### batch auction (CoW Protocol)
**Meaning:** Collecting orders over a short window and settling them together at uniform prices, matching opposite trades directly where possible. Solvers compete to find the best result, which makes sandwiching much harder. CoW Protocol uses this.
**Usage:** "Sign the order as an intent and let the solvers settle it in the next batch."
**Related:** solver, MEV, sandwich attack, intent
**Plain:** Many trade requests are gathered and completed together at a fair shared price.
**Simple:** Instead of serving shoppers one by one, a market matches all buyers and sellers of apples at one price.

### toxic order flow
**Meaning:** Trades from parties with better or faster information, such as arbitrageurs acting on price moves elsewhere. Liquidity providers tend to lose on them, unlike on ordinary trades that just earn fees.
**Usage:** "Most of the volume in this pool is toxic, so fees don't cover what LPs lose."
**Related:** loss versus rebalancing (LVR), arbitrage, liquidity provider, swap fee (pool fee tier)
**Plain:** Trades made by people who know something you don't, so you usually lose on them.
**Simple:** A shop that sells at yesterday's price to customers who already know the price has risen.

### loss versus rebalancing (LVR)
**Meaning:** A measure of what liquidity providers lose because arbitrageurs trade against stale pool prices, compared with a portfolio that rebalances at current market prices. It grows with volatility.
**Usage:** "Fees need to exceed LVR, otherwise providing liquidity loses against just rebalancing."
**Related:** impermanent loss, toxic order flow, arbitrage, automated market maker (AMM)
**Plain:** The money lost when a pool's price lags behind the real market and quick traders exploit the gap. LVR is short for loss versus rebalancing.
**Simple:** A money changer with a slow price board: quick customers trade before it updates.

### spam transactions (failed arbitrage spam)
**Meaning:** Large numbers of speculative transactions, mostly from bots, that try to capture opportunities and often fail or do nothing. Cheap fees make this attractive and they take up block space.
**Usage:** "Most of that block is failed arbitrage spam, which is why our fees jumped."
**Related:** MEV, network congestion, failed transaction (reverted transaction), priority fee
**Plain:** Bots send piles of attempts hoping a few succeed, clogging the network.
**Simple:** Many people dialing a radio contest at once, clogging the lines though only one wins.

### first come, first served ordering (FCFS)
**Meaning:** A sequencing rule that orders transactions by arrival time rather than by fee. It discourages fee bidding but rewards low network delay, so competitors invest in speed and may send duplicates.
**Usage:** "The sequencer is FCFS, so our bot's location matters more than its tip."
**Related:** sequencer, priority fee, latency (transaction latency), MEV
**Plain:** Whoever arrives first gets processed first, so speed matters more than money.
**Simple:** A queue at a bakery: the early arrival gets the fresh bread, however much others would pay.
