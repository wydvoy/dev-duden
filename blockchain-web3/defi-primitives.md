### Automated Market Maker (AMM)
**Meaning:** A decentralized exchange protocol that uses liquidity pools and algorithmic pricing instead of order books, enabling trustless token swaps via constant product or other pricing formulas.
**Usage:** "The AMM route found the cheapest path across Uniswap V2 and SushiSwap for the arbitrage opportunity."
**Related:** Liquidity pool, constant product, slippage, price impact
**Plain:** An automated market maker lets people swap tokens against a shared pool instead of matching buyers with sellers. A formula sets the price from how much of each token the pool holds.
**Simple:** A machine holds apples and oranges. You add apples and take oranges; as apples pile up, the machine charges more apples per orange.

### Liquidity Pool
**Meaning:** A pool of tokens locked in a smart contract that provides trading pairs for AMMs, with liquidity providers receiving LP tokens representing their share and entitling them to fees.
**Usage:** "Providers deposit ETH and USDC into the liquidity pool to earn trading fees proportionally."
**Related:** LP token, provider, fee, impermanent loss
**Plain:** A liquidity pool is a stash of tokens held by a smart contract, a self-running blockchain program, so people can trade against it. Those who add tokens get LP tokens proving their share and earn trading fees.
**Simple:** You and a friend put coins in a swap box. Each swap pays a small fee, split by how much each of you put in.

### Impermanent Loss
**Meaning:** The unrealized loss liquidity providers experience when the price ratio of deposited assets changes compared to simply holding the tokens outside the pool, potentially reducing or eliminating deposited value.
**Usage:** "The IL calculator shows providers would have earned more by holding ETH and BTC rather than providing liquidity."
**Related:** Liquidity pool, price ratio, rebalancing, yield farming
**Plain:** Impermanent loss is the shortfall between what a pool deposit is worth and what the same tokens would be worth if simply held. It appears when the tokens' price ratio changes, because the pool rebalances your holdings.
**Simple:** ETH soars after you deposit ETH and BTC. Traders buy the pool's cheap ETH, leaving your share worth less than just holding.

### Lending/Collateral
**Meaning:** A money market protocol allowing users to deposit assets as collateral and borrow other assets up to a loan-to-value ratio, with interest rates supplied by algorithmic pricing based on utilization.
**Usage:** "Users deposit ETH as collateral to borrow DAI against a 75% loan-to-value ratio."
**Related:** Loan-to-value, liquidation, utilization, interest rate
**Plain:** Users lock up assets as collateral, which is security for a loan, and can borrow up to a set share of its value. Interest rates rise as more of the available funds are borrowed.
**Simple:** You leave your bike as security and may borrow only part of its value. When most of the lending pot is borrowed, interest rises.

### Liquidation
**Meaning:** The process where a protocol automatically seizes undercollateralized collateral from a borrower's position to restore the protocol's health and protect lenders from bad debt.
**Usage:** "The liquidation bot sniped the undercollateralized position when ETH dropped below the liquidation threshold."
**Related:** Collateral, health factor, liquidation incentive, bad debt
**Plain:** Liquidation is when a lending protocol automatically takes a borrower's collateral because its value has fallen too low to safely cover the loan. This protects lenders from losses.
**Simple:** You pledged coins to borrow cash. The coins' price falls until they barely cover the loan, so the lender's system takes them to repay it.

### Stablecoin
**Meaning:** A cryptocurrency pegged to a stable asset (typically USD) via collateralization, algorithmic mechanisms, or reserve backing, providing price stability for trading, lending, and payments.
**Usage:** "The USDC stablecoin maintains its $1 peg through reserve assets and audited attestations."
**Related:** Peg, collateralization, redemption, depeg
**Plain:** A stablecoin is a cryptocurrency designed to hold a steady price, usually one US dollar. It tries to do this by being backed by reserves or collateral, or by rules that adjust its supply.
**Simple:** An issuer holds a dollar for each coin and promises to swap a coin back for one, so the price stays near a dollar.

### Oracle
**Meaning:** A third-party service or on-chain mechanism that provides external data (prices, events, results) to smart contracts, enabling DeFi protocols to react to real-world information.
**Usage:** "The price oracle reports ETH/USD at $1,850, influencing lending rates and trade execution."
**Related:** Price feed, data feed, manipulator, validator
**Plain:** An oracle is a trusted source that tells smart contracts about real-world data, like prices. This lets apps like DeFi platforms adjust their actions based on current events.
**Simple:** A smart contract needs to know the price of apples. An oracle checks the market and tells it, so the contract can charge the right price.

### Yield Strategy
**Meaning:** A compounding or rebalancing approach that automatically moves deposited assets across protocols (e.g., AMM LPs, lending markets) to maximize APY, often using vault contracts.
**Usage:** "The yield farm strategy auto-compounds harvested rewards every 8 hours to boost APY."
**Related:** APY, compounding, vault, strategy
**Plain:** A yield strategy is an automated plan, often run by a program called a vault, that moves deposited funds between lending or trading pools and reinvests earnings, aiming for higher returns.
**Simple:** You hand coins to a helper who shifts them to the pool paying best, then adds your earnings back in so they earn too.

### Flash Loan
**Meaning:** An uncollateralized loan that must be borrowed and repaid within a single transaction block, enabling capital-efficient strategies like arbitrage, liquidation, and self-repaying swaps.
**Usage:** "The flash loan arbitrage bot borrowed 1 million DGE, swapped across exchanges, and repaid the loan plus fee, all in one block."
**Related:** Uncollateralized, single transaction, liquidation, arbitrage
**Plain:** A flash loan is a loan with no collateral that must be borrowed and repaid within one transaction. If it isn't repaid by the end, the whole transaction is cancelled, as if the loan never happened.
**Simple:** A bot borrows cash, uses it for a trade, and repays in one step. If repayment fails, everything is undone and the lender keeps its money.

### Constant Product (x*y=k)
**Meaning:** The AMM pricing formula where the product of reserve quantities remains constant, determining swap prices and slippage based on trade size relative to pool depth.
**Usage:** "The constant product curve ensures price increases exponentially as reserves deplete during large swaps."
**Related:** AMM, pricing curve, Uniswap V2, slippage
**Plain:** A pool following this rule keeps the product of its two token amounts (x times y) constant. Each swap changes both amounts, so larger trades relative to the pool get a worse price.
**Simple:** A basket holds 100 apples and 100 oranges. You add 10 apples. To keep apples times oranges at 10,000, you receive only 9.1 oranges.

### Concentrated Liquidity
**Meaning:** A liquidity provision model (Uniswap V3+) allowing providers to concentrate liquidity within specific price ranges rather than across the full curve, improving capital efficiency but requiring active management.
**Usage:** "Concentrated liquidity providers set narrow ETH/USDC ranges to maximize fee earnings."
**Related:** Range, tick, Uniswap V3, active management
**Plain:** Liquidity providers deposit funds into a specific price range for a token pair. They earn fees when trades happen within that range, but must actively adjust the range as prices change.
**Simple:** You offer coins only between two prices. While the market price stays inside, trades use your coins and pay you fees; outside, you earn nothing.

### Liquidity Provider (LP)
**Meaning:** A participant who deposits assets into a liquidity pool and receives LP tokens proportional to their share, earning trading fees and potential incentives.
**Usage:** "Liquidity providers earn 0.3% of each swap executed against the pool."
**Related:** Liquidity pool, LP token, fee share
**Plain:** A liquidity provider adds money to a shared fund, gets tokens showing their share, and earns fees from trades made using that fund.
**Simple:** You add coins to a swap box and get a receipt. Each swap pays a small fee, split by receipt share.

### LP Token
**Meaning:** A receipt token representing a liquidity provider's share of a pool, redeemable for the underlying assets plus accrued fees, tradable on secondary markets.
**Usage:** "LP tokens appreciate as trading fees accrue to the pool's reserves."
**Related:** Liquidity provider, pool share, redemption
**Plain:** When you add money to a shared pool, you get an LP token showing your share. It can be sold later, and it gains value as fees from trades are added to the pool.
**Simple:** You put $100 into a pool. You get a token. Later, the pool earns $10 in fees. Your token is now worth more.

### Slippage
**Meaning:** The difference between expected price and executed price for a trade, caused by market movement or low liquidity during the transaction's execution window.
**Usage:** "Setting 1% slippage tolerance protects against price movement flipping the trade unprofitable."
**Related:** Price impact, tolerance, execution
**Plain:** Slippage happens when the price of an item changes during a trade, making the final price different from what was expected. It occurs because the market moves or there isn't enough liquidity.
**Simple:** You buy a candy bar for $1, but by the time the store gets your money, the price went up to $1.05. You pay the higher price.

### Price Impact
**Meaning:** The change in an asset's price caused by a single large trade, directly proportional to trade size relative to available liquidity depth.
**Usage:** "A $10M swap caused 5% price impact due to shallow liquidity in the pool."
**Related:** Slippage, liquidity depth, market impact
**Plain:** A big trade can push an asset's price up or down, depending on how much of it is available to buy or sell.
**Simple:** You trade $10M in a pool with little money. The price jumps 5% because there's not enough to balance the trade.

### APY (Annual Percentage Yield)
**Meaning:** The effective annual rate of return including compounding interest, commonly used to advertise lending, staking, and liquidity mining yields.
**Usage:** "The vault advertises 12.4% APY from lending plus token incentives."
**Related:** APR, yield, compounding, return
**Plain:** APY shows how much money you earn in a year from an investment, including interest on both your original money and the interest you've already earned.
**Simple:** You put $100 in a bank paying 10% APY. After a year you have $110, then next year's interest is figured on $110.

### APR (Annual Percentage Rate)
**Meaning:** The nominal annual interest rate without compounding effects, contrasted with APY which accounts for periodic reinvestment.
**Usage:** "The lending pool offers 8% APR, compounding to about 8.3% APY with hourly interest accrual."
**Related:** APY, interest rate, nominal
**Plain:** The yearly interest rate stated as a plain figure, ignoring interest earned on earlier interest. APY, by contrast, counts that reinvested interest, so it comes out higher.
**Simple:** A piggy bank adds coins only on your original savings. If it also added coins on those added coins, you'd end with more.

### Utilization Rate
**Meaning:** In lending protocols, the ratio of borrowed assets to total supplied assets, influencing interest rates via kinked curves that spike rates at high utilization.
**Usage:** "When utilization hit 90%, borrowing rates spiked to 25% to attract more lenders."
**Related:** Lending, interest rate curve, supply, borrow
**Plain:** A lending app checks how much of the money people deposited is being borrowed. When most is borrowed, it raises interest rates to encourage more deposits.
**Simple:** Friends pool coins in a jar. When nearly all are lent out, the jar raises its borrowing fee, drawing in more coins.

### Health Factor
**Meaning:** A metric in lending protocols (e.g., Aave) measuring a position's safety: below 1.0 means liquidatable, higher values indicate safer collateralization.
**Usage:** "The account health factor dropped to 0.95, exposing the position to liquidation."
**Related:** Liquidation, collateral ratio, risk
**Plain:** A health factor is a safety score for a crypto loan. Below 1.0, the lender can sell the collateral, the assets you pledged, to repay the debt; higher scores are safer.
**Simple:** You pledged coins for a loan. Your safety score slips to 0.95, below 1, so the system can sell your coins to repay it.

### Loan-to-Value (LTV)
**Meaning:** The maximum borrow amount as a percentage of collateral value, set per asset based on volatility to keep protocols solvent.
**Usage:** "ETH collateral allows 75% LTV while volatile altcoins are capped at 50%."
**Related:** Collateral, borrowing power, liquidation threshold
**Plain:** A loan limit is set as a percentage of the value of the item used as security. This percentage depends on how much the item's value can change, to protect the lending system.
**Simple:** A lender lets you borrow 75% of a calmer coin's value but only 50% of a wildly swinging one, since its value could crash.

### Liquidation Threshold
**Meaning:** The collateralization ratio at which a position becomes eligible for liquidation, typically higher than the maximum LTV to provide buffer.
**Usage:** "The liquidation threshold of 80% triggers liquidation when LTV exceeds it."
**Related:** LTV, health factor, liquidation
**Plain:** The liquidation threshold is the debt-to-collateral percentage where a loan can be forcibly closed: past it, the pledged assets can be sold to repay the debt. It sits above the borrowing limit as a buffer.
**Simple:** You pledge $1,000 of coins. Your debt rises to $810, over the 80% line, so someone can sell your coins to repay it.

### Liquidation Bonus / Incentive
**Meaning:** A discount (e.g., 5%) offered to liquidators who repay debt and seize collateral, compensating gas costs and risk.
**Usage:** "Liquidators earn a 5% bonus by repaying the debt and claiming the discounted collateral."
**Related:** Liquidation, incentive, discount
**Plain:** Someone pays off a loan and takes the asset used as security. They receive a small reduction in price as payment for taking on the risk and expense of this process.
**Simple:** A game lets you buy a rare sword. If someone fails to pay, you buy it for less, covering their debt and your costs.

### Bad Debt
**Meaning:** Unrecoverable debt remaining after liquidation when collateral value falls below outstanding loans, socialized across lenders or treasury.
**Usage:** "The protocol wrote off $2M in bad debt after collateral crashed below loan values."
**Related:** Liquidation, insolvency, socialization
**Plain:** When borrowed money can't be paid back because the security used to guarantee it is worth less than the loan, the loss is shared among all lenders or the system's fund.
**Simple:** Friends pool money and lend $100, holding a house as security. It sells for only $70, so they split the $30 loss.

### Overcollateralized (Loan)
**Meaning:** A loan backed by collateral worth more than the borrowed amount, the dominant DeFi lending model protecting lenders from default.
**Usage:** "Overcollateralized loans require $150 of ETH to borrow $100 of DAI."
**Related:** Undercollateralized, collateral, LTV
**Plain:** An overcollateralized loan requires collateral worth more than the amount borrowed, giving lenders a cushion if the borrower can't repay.
**Simple:** You lock $150 of ETH to borrow $100. If you don't repay, the lender sells it and recovers $100, unless ETH fell over a third.

### Undercollateralized (Loan)
**Meaning:** A loan where collateral is worth less than or equal to the debt (or reputation-based), higher risk and typically only in permissioned or credit-based systems.
**Usage:** "Undercollateralized lending requires off-chain credit checks and legal agreements."
**Related:** Overcollateralized, credit, risk
**Plain:** A loan where the pledged assets are worth less than the amount borrowed, which is riskier for lenders. It often relies on the borrower's reputation or credit history instead.
**Simple:** You pledge $50 to borrow $100. The lender agrees because a credit check and signed agreement suggest you'll repay.

### Rehypothecation
**Meaning:** The reuse of pledged collateral by the protocol (e.g., lent out again in a recursive loop) to generate additional yield, increasing leverage and risk.
**Usage:** "Rehypothecation allowed the same ETH to collateralize multiple nested loans in a leverage loop."
**Related:** Leverage, recursive borrowing, collateral reuse
**Plain:** Rehypothecation is when a lending platform reuses assets you pledged as security, for example by lending them out again. This can earn extra yield but increases risk.
**Simple:** You pledge ETH for a loan. The platform lends that pledged ETH to someone else, so the same ETH now carries risk in two places.

### Recursive Lending / Leverage Loop
**Meaning:** Repeatedly depositing borrowed assets as collateral to borrow more, amplifying exposure, commonly used to farm incentives or levered yield.
**Usage:** "The leverage loop borrowed stETH against ETH repeatedly, reaching 5x exposure."
**Related:** Leverage, rehypothecation, loop
**Plain:** Recursive lending means pledging an asset to borrow, then pledging what you borrowed to borrow again, repeatedly. Each round increases how much price movement affects you, magnifying gains and losses.
**Simple:** You pledge coins to borrow other coins, pledge those to borrow more, and repeat. Now a price swing hits a much bigger pile.

### Stablecoin Types (Fiat-backed/Crypto-backed/Algorithmic)
**Meaning:** Categories by backing: fiat-backed (reserves), crypto-backed (overcollateralized on-chain), algorithmic (supply adjustment), and commodity-backed stablecoins.
**Usage:** "USDT is fiat-backed, DAI is crypto-backed, and the failed UST was purely algorithmic."
**Related:** Peg mechanism, reserve, seigniorage
**Plain:** Stablecoins are grouped by what backs their value: reserves of real money, extra crypto locked on a blockchain, supply changes by code, or physical goods.
**Simple:** Three tokens promise $1: one is backed by reserve money, one by extra locked crypto, and one, UST, only by code that adjusted supply.

### Depeg (De-pegging)
**Meaning:** When a stablecoin loses its intended peg to the reference asset (e.g., trading at $0.92 instead of $1), usually due to reserve concerns or bank run dynamics.
**Usage:** "USDC briefly depegged to $0.88 during the SVB bank failure panic."
**Related:** Peg, stablecoin, confidence crisis
**Plain:** A stablecoin's value drops below its target, like $0.92 instead of $1, often because people lose trust in the system holding its reserves.
**Simple:** A digital dollar coin is supposed to be worth $1. But if everyone tries to cash it in at once, its value might drop to $0.90.

### Basis / Funding (Perpetual Futures)
**Meaning:** In perpetual swaps, the funding rate exchanged between long and short holders to anchor perp price to spot index, preventing drift.
**Usage:** "Positive funding means longs pay shorts when perps trade above spot."
**Related:** Perpetual, funding rate, derivatives
**Plain:** Perpetual futures have no expiry, so a regular funding payment keeps their price near the real market price. When the contract trades higher, buyers betting on a rise pay sellers betting on a fall.
**Simple:** A contract trades above ETH's market price. Traders betting on a rise pay those betting on a fall, nudging the contract price back down.

### Perpetual Futures (Perps)
**Meaning:** Derivative contracts tracking an asset's price without expiration, using funding payments to keep perp price tethered to spot.
**Usage:** "Traders go long ETH perps with 10x leverage without worrying about futures expiry."
**Related:** Derivatives, leverage, funding
**Plain:** Perpetual futures are contracts that follow an asset's price and never expire. Regular payments between traders keep the contract price close to the asset's market price.
**Simple:** You hold an ETH contract with no end date. Traders on one side pay the other regularly, which keeps the contract price near ETH's real price.

### Options (On-chain)
**Meaning:** Contracts granting the right (not obligation) to buy/sell an asset at a strike price before expiry, used for hedging and speculation on DeFi protocols.
**Usage:** "He bought ETH call options expiring Friday to hedge upside exposure cheaply."
**Related:** Derivatives, strike, expiry, hedging
**Plain:** An on-chain option is a contract you pay for that gives you the right, not the duty, to buy or sell something at a set price before a deadline. People use it to protect against price moves or bet on them.
**Simple:** You pay $1 for the right to buy a coin at $10 this week. If it soars to $20, buy at $10; if it sinks, skip.

### Synthetic Asset
**Meaning:** A tokenized derivative representing another asset's price (e.g., synthetic stocks, commodities) backed by collateral pools on-chain.
**Usage:** "Synthetic Tesla shares track TSLA price without holding actual equity."
**Related:** Derivative, collateral, tracking
**Plain:** A synthetic asset is a token whose price follows another asset, such as a stock, without owning it. Crypto locked in an on-chain pool backs it.
**Simple:** You hold a token that moves with Tesla's share price, though you own no Tesla shares. Locked crypto in a pool backs it.

### Collateralized Debt Position (CDP)
**Meaning:** A position where a borrower locks collateral and mints a debt token (e.g., DAI) against it, maintaining a collateralization ratio above liquidation threshold.
**Usage:** "The CDP held 200% ETH collateral backing minted DAI until repaid."
**Related:** Lending, minting, DAI, ratio
**Plain:** A borrower locks up cryptocurrency as security and borrows another digital asset, keeping the value of the security high enough to avoid losing it.
**Simple:** You put your ETH in a vault to borrow DAI. If ETH drops too much, the vault takes it to pay back the loan.

### Mint/Burn (Token Issuance)
**Meaning:** Creating new tokens (mint) or destroying existing tokens (burn) to adjust supply, commonly tied to collateral deposits/withdrawals in CDP systems.
**Usage:** "Minting DAI creates new tokens backed by locked ETH collateral."
**Related:** Supply, CDP, redemption
**Plain:** Minting adds new tokens to a system, often when someone locks up another asset as security. Burning removes tokens, usually when the asset is released.
**Simple:** You lock ETH and receive new DAI. When you hand the DAI back to unlock your ETH, that DAI is destroyed.

### Yield Farming
**Meaning:** Strategy of moving capital between DeFi protocols to capture the highest yields, often stacking lending, LP, and incentive rewards.
**Usage:** "Yield farmers chase the highest APY pools, rotating capital weekly across protocols."
**Related:** Liquidity mining, APY chasing, incentives
**Plain:** People move money between online services to get the most rewards, using loans, trading pairs, and special bonuses.
**Simple:** You put money in a savings account that pays 5% interest, then move it to another that pays 10% the next day.

### Liquidity Mining
**Meaning:** Distributing governance tokens as incentives to liquidity providers or stakers to bootstrap usage and decentralize ownership.
**Usage:** "Liquidity mining rewards early LPs with governance tokens worth more than trading fees."
**Related:** Yield farming, incentives, emissions
**Plain:** Liquidity mining gives tokens to people who add money to a pool, encouraging them to help a new system grow and share control.
**Simple:** You put money in a shared pool to help a new app. In return, you get special tokens that let you vote on its future.

### Vault (Yield Vault)
**Meaning:** A contract that aggregates deposits and automatically allocates them across yield strategies, issuing vault shares representing fractional ownership.
**Usage:** "The vault auto-compounds lending rewards and rebalances between pools daily."
**Related:** ERC-4626, share token, strategy
**Plain:** A vault collects money from many users and uses it to earn interest through different methods, giving each user a share of the total earnings.
**Simple:** You and friends pool money in a shared piggy bank. It puts the money to work, and earnings are split by each person's deposit.

### Governance (DeFi Protocol)
**Meaning:** On-chain voting by token holders to adjust protocol parameters (fees, collateral factors, upgrades), governed via timelocks and multisigs or DAOs.
**Usage:** "Governance voted to lower liquidation thresholds after risk analysis."
**Related:** DAO, voting, parameters, timelock
**Plain:** Governance lets people who hold a project's tokens vote on changes to how its app works, like fees or upgrades. Built-in waiting periods and shared approvals slow down hasty changes.
**Simple:** Coin holders vote to lower an app's fees. The change then waits a set delay before starting, giving users time to react.

### CEX (centralized exchange)
**Meaning:** A cryptocurrency exchange run by a company that holds users' funds in custody and matches orders on an internal order book, settling on-chain only for deposits and withdrawals.
**Usage:** "Prices on the CEX moved first, and the DEX pools caught up a block later."
**Related:** DEX (decentralized exchange), custodial vs non-custodial wallet, CEX-DEX Arbitrage
**Plain:** A centralized exchange is a company-run marketplace for buying and selling crypto. The company holds your coins while they are on the platform.
**Simple:** Like a currency exchange booth that keeps your cash in its safe until you withdraw it.

### DeFi (decentralized finance)
**Meaning:** Financial services such as trading, lending and derivatives built from public smart contracts instead of banks or brokers. Protocols are composable, so one can call or build on another.
**Usage:** "Our DeFi integration routes deposits into a lending pool for yield."
**Related:** Automated Market Maker (AMM), Lending/Collateral, DEX (decentralized exchange), TVL
**Plain:** DeFi means financial services like lending and trading that run as programs on a blockchain, without a bank in the middle.
**Simple:** Like a bank where every counter is a public machine with posted rules and no staff.

### DEX (decentralized exchange)
**Meaning:** An exchange where trades execute through smart contracts, typically AMM liquidity pools or on-chain order books, so users trade directly from their own wallets without a custodian.
**Usage:** "Route the swap through the DEX aggregator to split it across pools."
**Related:** Automated Market Maker (AMM), Liquidity Pool, CEX (centralized exchange), token swap
**Plain:** A decentralized exchange lets people trade crypto directly from their own wallets. Programs on the blockchain handle the trade, not a company.
**Simple:** Like a self-service swap machine on the street: nobody holds your coins, you trade straight from your pocket.

### token swap (swap)
**Meaning:** Exchanging one token for another in a single on-chain transaction, usually through a DEX that prices the trade against liquidity pools, subject to fees and slippage.
**Usage:** "Set a 0.5% slippage limit on the swap so it reverts if the price moves."
**Related:** DEX (decentralized exchange), Automated Market Maker (AMM), slippage
**Plain:** A token swap trades one kind of crypto token for another in one step, usually through an automated exchange.
**Simple:** Like a coin machine at the airport that turns your euros into dollars on the spot.

### TVL (total value locked)
**Meaning:** The total market value of assets deposited in a DeFi protocol or chain's smart contracts, used as a rough measure of adoption. It moves with token prices, not just deposits.
**Usage:** "TVL doubled this month, but mostly because ETH rallied."
**Related:** DeFi (decentralized finance), Liquidity Pool, Lending/Collateral
**Plain:** Total value locked is how much money people have deposited into a crypto service. It is used as a rough sign of how popular it is.
**Simple:** Like counting how much cash is sitting in all of a bank's vaults.

### Chainlink (Chainlink oracle network)
**Meaning:** A decentralized oracle network whose independent node operators fetch and aggregate off-chain data, most widely price feeds, and publish it to smart contracts. It also offers verifiable randomness (VRF), automation and cross-chain messaging (CCIP).
**Usage:** "Read the price from the Chainlink feed and reject it if updatedAt is too stale."
**Related:** Oracle, Oracle Manipulation, Chainlink VRF, TWAP oracle (time-weighted average price)
**Plain:** Chainlink is a network that brings outside information, like current prices, onto blockchains so smart contracts can use it.
**Simple:** Like a panel of independent reporters whose combined reading of the stock price gets posted on a public board.

### DEX aggregator (swap aggregator)
**Meaning:** A service that finds the best execution for a token swap by searching many decentralized exchanges and splitting or routing the trade across pools, returning a single transaction that executes the route with slippage protection.
**Usage:** "Route swaps through an aggregator; on large trades the split route saves almost a percent."
**Related:** DEX (decentralized exchange), Slippage, Liquidity Pool, Automated Market Maker (AMM)
**Plain:** A DEX aggregator checks many crypto exchanges at once and splits your trade between them to get you the best overall price.
**Simple:** Like a flight comparison site that books part of your trip with one airline and part with another to get the cheapest total.

### TWAP oracle (time-weighted average price)
**Meaning:** A price oracle that reports an asset's average price over a time window, computed from accumulated on-chain prices such as Uniswap's cumulative ticks. Averaging makes single-block price manipulation, like flash-loan attacks, far more expensive, at the cost of lag.
**Usage:** "Use a 30-minute TWAP for collateral pricing; spot price can be moved with a flash loan."
**Related:** Oracle Manipulation, Flash Loan Attack, Uniswap, Chainlink (Chainlink oracle network)
**Plain:** A TWAP (time-weighted average price) oracle gives smart contracts an average price over a period instead of the latest price, making brief fake price spikes much harder.
**Simple:** Like judging a shop's prices by its average over a month, not by one flash sale on a single afternoon.

### Uniswap
**Meaning:** A widely used decentralized exchange protocol on Ethereum and other chains built on automated market makers. v2 popularized the constant-product pool, v3 added concentrated liquidity and v4 added hooks, and its designs are widely forked.
**Usage:** "Seed a Uniswap v3 pool with a narrow range around the launch price."
**Related:** Automated Market Maker (AMM), Liquidity Pool, DEX (decentralized exchange), Slippage
**Plain:** Uniswap is a popular crypto exchange run entirely by smart contracts. People trade against shared pools of tokens instead of with a company in the middle.
**Simple:** Like a self-service currency booth where the exchange rate shifts automatically depending on how much of each currency is left inside.

### Chainlink VRF
**Meaning:** Chainlink's service that delivers random numbers to smart contracts together with a cryptographic proof, checked on-chain, that the value was generated correctly and not manipulated by the oracle, miners or users.
**Usage:** "Pick the raffle winner with Chainlink VRF; blockhash randomness can be gamed by validators."
**Related:** VRF (Verifiable Random Function), on-chain randomness (weak randomness), Chainlink (Chainlink oracle network), Oracle
**Plain:** Chainlink VRF gives smart contracts random numbers along with proof that nobody rigged them, useful for fair lotteries or games.
**Simple:** Like a lottery draw filmed and sealed by a notary, so anyone can check the balls weren't swapped.

### order book DEX (CLOB DEX)
**Meaning:** A decentralized exchange that matches buy and sell limit orders in a central limit order book (CLOB), like traditional exchanges, rather than trading against AMM pools. Usually run on high-throughput chains, appchains or with off-chain matching and on-chain settlement.
**Usage:** "Market makers prefer the order book DEX because they can quote tight limit orders."
**Related:** DEX (decentralized exchange), Automated Market Maker (AMM), Appchain (Application-Specific Chain), Front-running
**Plain:** An order book DEX is a crypto exchange where people post the prices they want to buy or sell at, and matching orders are paired up, much like a stock exchange.
**Simple:** Like a market noticeboard where buyers and sellers pin their prices, and a deal happens when two notes match.

### proof of reserves (PoR)
**Meaning:** An attestation, often using Merkle trees of customer balances and signed on-chain addresses, that a custodian such as an exchange holds assets at least equal to its customers' deposits. Without liabilities and audits it can still hide debts.
**Usage:** "Publish proof of reserves monthly, with a Merkle root so each user can check their balance is included."
**Related:** Merkle Proof, custodial vs non-custodial wallet, Stablecoin, Merkle Tree
**Plain:** Proof of reserves is when a crypto company publicly shows that it really holds enough coins to cover all its customers' deposits.
**Simple:** Like a bank opening its vault for a public count and letting each customer check their deposit is on the list.

### USDC and USDT (USD Coin, Tether)
**Meaning:** The two largest fiat-backed stablecoins, each a token pegged to the US dollar and issued on many blockchains by a company (Circle and Tether) holding reserves mostly in cash and short-term US Treasuries. Issuers handle minting and redemption and can freeze addresses.
**Usage:** "Accept both USDC and USDT, but check the token contract per chain; the decimals differ on some."
**Related:** Stablecoin, ERC-20 (Fungible Token), proof of reserves (PoR), Minting (Token Mint)
**Plain:** USDC and USDT are the most popular stablecoins: digital tokens meant to always be worth one US dollar, backed by money their issuing companies hold.
**Simple:** Like casino chips worth exactly one dollar each, because the cashier keeps a real dollar behind the counter for every chip.

### Uniswap v4 hooks (pool hooks)
**Meaning:** External contracts attached to a Uniswap v4 pool that run at defined points, such as before or after a swap. They enable custom fees, orders or oracles, but a faulty or malicious hook can put a pool's users at risk.
**Usage:** "Implement the dynamic fee as a hook, and audit it like any other contract that touches funds."
**Related:** Uniswap, liquidity pool, concentrated liquidity, reentrancy
**Plain:** Small add-ons that change how a trading pool behaves before or after each trade.
**Simple:** A referee who may step in before and after every move in a board game.

### tick (concentrated liquidity price tick)
**Meaning:** A discrete price point at which liquidity positions can start or end in a concentrated liquidity pool. Tick spacing limits which points are usable, and a swap that crosses many initialised ticks costs more gas.
**Usage:** "Round the user's price range to the pool's tick spacing before you mint the position."
**Related:** concentrated liquidity, Uniswap, price impact
**Plain:** One of the fixed price steps where trading money can be placed or removed.
**Simple:** The holes in a belt: you can fasten it only at certain points.

### StableSwap (Curve invariant)
**Meaning:** A market maker formula introduced by Curve for assets that should trade near the same value. It keeps slippage very low around the peg, but the price moves sharply once the pool becomes strongly unbalanced.
**Usage:** "Use a StableSwap pool for the two dollar tokens, constant product would waste most of the liquidity."
**Related:** Constant Product, stablecoin, depeg, liquidity pool
**Plain:** A trading formula for tokens worth nearly the same, such as two digital dollars. Swaps between them cost little.
**Simple:** Changing a ten-euro note into coins: simple until the till has almost no coins left.

### Aave
**Meaning:** A decentralised lending protocol in which suppliers earn interest and borrowers take overcollateralised loans from shared pools. It popularised flash loans and uses a health factor to decide when a position can be liquidated.
**Usage:** "Supply the collateral to Aave, then alert when the health factor drops below 1.3."
**Related:** Lending/Collateral, health factor, flash loan, liquidation
**Plain:** A service where people lend and borrow digital money without a bank. Borrowers must leave a larger deposit.
**Simple:** A pawnshop with no clerk, where the rules on the wall run themselves.

### DAI and USDS (Sky, formerly MakerDAO)
**Meaning:** Dollar stablecoins from one protocol, backed by a shared pool of crypto, USDC and Treasury exposure. DAI came from MakerDAO, which rebranded as Sky in 2024 and introduced USDS as an upgraded token. The two exist side by side as separate contracts and convert one-to-one through an official converter.
**Usage:** "Check which one the user holds, DAI and USDS have different contract addresses."
**Related:** Collateralized Debt Position, stablecoin, USDC and USDT
**Plain:** Two digital dollars backed by the same pool of assets. DAI is the older token, USDS is the newer one, and you can swap one for the other.
**Simple:** Old and new versions of a voucher, both accepted at par but printed with different numbers.

### yield tokenization (principal token and yield token, Pendle)
**Meaning:** Splitting a yield-bearing asset into a principal token, redeemable at maturity, and a yield token that receives the income until then. Holders can lock in a fixed rate or speculate on future yield.
**Usage:** "Buying the principal token at a discount gives us a fixed rate until maturity."
**Related:** Yield Strategy, liquid staking token, ERC-4626
**Plain:** An investment is split into two parts: the original amount and the earnings. Each can be sold separately.
**Simple:** Selling an orchard's trees to one person and this year's apples to another.

### bonding curve
**Meaning:** A formula in a contract that sets a token's price from its supply, so each purchase raises the price and each sale lowers it. Token launch platforms use it to provide trading before a normal liquidity pool exists.
**Usage:** "The token trades on a bonding curve until it reaches the threshold, then liquidity moves to a DEX."
**Related:** Automated Market Maker, memecoin, price impact
**Plain:** A built-in rule makes a token more expensive as more are bought and cheaper as they are sold.
**Simple:** Concert tickets where every ticket sold makes the next one cost a little more.

### pull oracle (Pyth, on-demand price update)
**Meaning:** An oracle design in which signed price updates are kept off-chain and the user's transaction submits one when needed. Prices can be fresher and cheaper than constant pushing, but contracts must check age and confidence.
**Usage:** "With a pull oracle, reject any price older than 30 seconds."
**Related:** oracle, Chainlink, oracle staleness check
**Plain:** Price data is brought to the chain only when somebody needs it, instead of being posted all the time.
**Simple:** Phoning for the time when you need it, rather than having someone call you every minute.

### oracle staleness check (heartbeat check)
**Meaning:** A validation that a price feed's last update is recent enough before a contract uses it. Without it, a stalled feed can let users borrow or liquidate at an outdated price.
**Usage:** "Compare updatedAt with the feed's heartbeat, we're missing an oracle staleness check."
**Related:** oracle, pull oracle, oracle manipulation, bad debt
**Plain:** The program checks that a price is fresh before using it.
**Simple:** Looking at the date on the milk before pouring it into your coffee.

### slippage tolerance (minAmountOut, swap deadline)
**Meaning:** The limits a trader attaches to a swap: a minimum amount to receive and a time after which it must fail. Setting the minimum to zero or using a meaningless deadline leaves the trade open to sandwich attacks and bad execution.
**Usage:** "Never hardcode minAmountOut to zero, compute it from a quote and the user's slippage tolerance."
**Related:** slippage, sandwich attack, token swap
**Plain:** You state the worst price you will accept and how long the offer stands. Otherwise the trade is cancelled.
**Simple:** Telling a friend: buy the tickets only if they cost under 50 and only before noon.

### prediction market (outcome tokens)
**Meaning:** A market where people trade shares that pay out depending on a future event, so prices act as rough probability estimates. The critical part is resolution: who or what decides the outcome and how disputes are handled. Rules differ by country.
**Usage:** "Write the resolution source into the prediction market before opening it, or the payout will be disputed."
**Related:** oracle, synthetic asset, automated market maker
**Plain:** People buy and sell shares in what they think will happen. The price shows how likely the crowd considers it.
**Simple:** A betting pool where the odds move each time a friend changes their mind.

### on-ramp and off-ramp (fiat on-ramp)
**Meaning:** Services that convert ordinary money into crypto assets and back, usually with identity checks and payment processing. Apps commonly embed a provider, so fees, supported countries and failed payments become part of the user experience.
**Usage:** "Users drop out at the on-ramp because card verification takes five minutes."
**Related:** CEX, stablecoin, USDC and USDT
**Plain:** The entrance and exit between normal bank money and digital coins.
**Simple:** The exchange desk at a fairground where cash becomes ride tokens, and leftover tokens become cash.
