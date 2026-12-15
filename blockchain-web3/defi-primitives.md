### Automated Market Maker (AMM)
**Meaning:** A decentralized exchange protocol that uses liquidity pools and algorithmic pricing instead of order books, enabling trustless token swaps via constant product or other pricing formulas.
**Usage:** "The AMM route found the cheapest path across Uniswap V2 and SushiSwap for the arbitrage opportunity."
**Related:** Liquidity pool, constant product, slippage, price impact

### Liquidity Pool
**Meaning:** A pool of tokens locked in a smart contract that provides trading pairs for AMMs, with liquidity providers receiving LP tokens representing their share and entitling them to fees.
**Usage:** "Providers deposit ETH and USDC into the liquidity pool to earn trading fees proportionally."
**Related:** LP token, provider, fee, impermanent loss

### Impermanent Loss
**Meaning:** The unrealized loss liquidity providers experience when the price ratio of deposited assets changes compared to simply holding the tokens outside the pool, potentially reducing or eliminating deposited value.
**Usage:** "The IL calculator shows providers would have earned more by holding ETH and BTC rather than providing liquidity."
**Related:** Liquidity pool, price ratio, rebalancing, yield farming

### Lending/Collateral
**Meaning:** A money market protocol allowing users to deposit assets as collateral and borrow other assets up to a loan-to-value ratio, with interest rates supplied by algorithmic pricing based on utilization.
**Usage:** "Users deposit ETH as collateral to borrow DAI against a 75% loan-to-value ratio."
**Related:** Loan-to-value, liquidation, utilization, interest rate

### Liquidation
**Meaning:** The process where a protocol automatically seizes undercollateralized collateral from a borrower's position to restore the protocol's health and protect lenders from bad debt.
**Usage:** "The liquidation bot sniped the undercollateralized position when ETH dropped below the liquidation threshold."
**Related:** Collateral, health factor, liquidation incentive, bad debt

### Stablecoin
**Meaning:** A cryptocurrency pegged to a stable asset (typically USD) via collateralization, algorithmic mechanisms, or reserve backing, providing price stability for trading, lending, and payments.
**Usage:** "The USDC stablecoin maintains its $1 peg through reserve assets and audited attestations."
**Related:** Peg, collateralization, redemption, depeg, fiat-backed

### Oracle
**Meaning:** A third-party service or on-chain mechanism that provides external data (prices, events, results) to smart contracts, enabling DeFi protocols to react to real-world information.
**Usage:** "The price oracle reports ETH/USD at $1,850, influencing lending rates and trade execution."
**Related:** Price feed, data feed, Chainlink, manipulator, validator

### Yield Strategy
**Meaning:** A compounding or rebalancing approach that automatically moves deposited assets across protocols (e.g., AMM LPs, lending markets) to maximize APY, often using vault contracts.
**Usage:** "The yield farm strategy auto-compounds harvested rewards every 8 hours to boost APY."
**Related:** APY, compounding, vault, strategy, reward

### Flash Loan
**Meaning:** An uncollateralized loan that must be borrowed and repaid within a single transaction block, enabling capital-efficient strategies like arbitrage, liquidation, and self-repaying swaps.
**Usage:** "The flash loan arbitrage bot borrowed 1 million DGE, swapped across exchanges, and repaid the loan plus fee, all in one block."
**Related:** Uncollateralized, single transaction, interest, liquidation, arbitrage

### Constant Product (x*y=k)
**Meaning:** The AMM pricing formula where the product of reserve quantities remains constant, determining swap prices and slippage based on trade size relative to pool depth.
**Usage:** "The constant product curve ensures price increases exponentially as reserves deplete during large swaps."
**Related:** AMM, pricing curve, Uniswap V2, slippage

### Concentrated Liquidity
**Meaning:** A liquidity provision model (Uniswap V3+) allowing providers to concentrate liquidity within specific price ranges rather than across the full curve, improving capital efficiency but requiring active management.
**Usage:** "Concentrated liquidity providers set narrow ETH/USDC ranges to maximize fee earnings."
**Related:** Range, tick, Uniswap V3, active management

### Liquidity Provider (LP)
**Meaning:** A participant who deposits assets into a liquidity pool and receives LP tokens proportional to their share, earning trading fees and potential incentives.
**Usage:** "Liquidity providers earn 0.3% of each swap executed against the pool."
**Related:** Liquidity pool, LP token, fee share

### LP Token
**Meaning:** A receipt token representing a liquidity provider's share of a pool, redeemable for the underlying assets plus accrued fees, tradable on secondary markets.
**Usage:** "LP tokens appreciate as trading fees accrue to the pool's reserves."
**Related:** Liquidity provider, pool share, redemption

### Slippage
**Meaning:** The difference between expected price and executed price for a trade, caused by market movement or low liquidity during the transaction's execution window.
**Usage:** "Setting 1% slippage tolerance protects against price movement flipping the trade unprofitable."
**Related:** Price impact, tolerance, execution

### Price Impact
**Meaning:** The change in an asset's price caused by a single large trade, directly proportional to trade size relative to available liquidity depth.
**Usage:** "A $10M swap caused 5% price impact due to shallow liquidity in the pool."
**Related:** Slippage, liquidity depth, market impact

### APY (Annual Percentage Yield)
**Meaning:** The effective annual rate of return including compounding interest, commonly used to advertise lending, staking, and liquidity mining yields.
**Usage:** "The vault advertises 12.4% APY from lending plus token incentives."
**Related:** APR, yield, compounding, return

### APR (Annual Percentage Rate)
**Meaning:** The nominal annual interest rate without compounding effects, contrasted with APY which accounts for periodic reinvestment.
**Usage:** "The lending pool offers 8% APR, compounding to about 8.3% APY with hourly interest accrual."
**Related:** APY, interest rate, nominal

### Utilization Rate
**Meaning:** In lending protocols, the ratio of borrowed assets to total supplied assets, influencing interest rates via kinked curves that spike rates at high utilization.
**Usage:** "When utilization hit 90%, borrowing rates spiked to 25% to attract more lenders."
**Related:** Lending, interest rate curve, supply, borrow

### Health Factor
**Meaning:** A metric in lending protocols (e.g., Aave) measuring a position's safety: below 1.0 means liquidatable, higher values indicate safer collateralization.
**Usage:** "The account health factor dropped to 0.95, exposing the position to liquidation."
**Related:** Liquidation, collateral ratio, risk

### Loan-to-Value (LTV)
**Meaning:** The maximum borrow amount as a percentage of collateral value, set per asset based on volatility to keep protocols solvent.
**Usage:** "ETH collateral allows 75% LTV while volatile altcoins are capped at 50%."
**Related:** Collateral, borrowing power, liquidation threshold

### Liquidation Threshold
**Meaning:** The collateralization ratio at which a position becomes eligible for liquidation, typically higher than the maximum LTV to provide buffer.
**Usage:** "The liquidation threshold of 80% triggers liquidation when LTV exceeds it."
**Related:** LTV, health factor, liquidation

### Liquidation Bonus / Incentive
**Meaning:** A discount (e.g., 5%) offered to liquidators who repay debt and seize collateral, compensating gas costs and risk.
**Usage:** "Liquidators earn a 5% bonus by repaying the debt and claiming the discounted collateral."
**Related:** Liquidation, incentive, discount

### Bad Debt
**Meaning:** Unrecoverable debt remaining after liquidation when collateral value falls below outstanding loans, socialized across lenders or treasury.
**Usage:** "The protocol wrote off $2M in bad debt after collateral crashed below loan values."
**Related:** Liquidation, insolvency, socialization

### Overcollateralized (Loan)
**Meaning:** A loan backed by collateral worth more than the borrowed amount, the dominant DeFi lending model protecting lenders from default.
**Usage:** "Overcollateralized loans require $150 of ETH to borrow $100 of DAI."
**Related:** Undercollateralized, collateral, LTV

### Undercollateralized (Loan)
**Meaning:** A loan where collateral is worth less than or equal to the debt (or reputation-based), higher risk and typically only in permissioned or credit-based systems.
**Usage:** "Undercollateralized lending requires off-chain credit checks and legal agreements."
**Related:** Overcollateralized, credit, risk

### Rehypothecation
**Meaning:** The reuse of pledged collateral by the protocol (e.g., lent out again in a recursive loop) to generate additional yield, increasing leverage and risk.
**Usage:** "Rehypothecation allowed the same ETH to collateralize multiple nested loans in a leverage loop."
**Related:** Leverage, recursive borrowing, collateral reuse

### Recursive Lending / Leverage Loop
**Meaning:** Repeatedly depositing borrowed assets as collateral to borrow more, amplifying exposure, commonly used to farm incentives or levered yield.
**Usage:** "The leverage loop borrowed stETH against ETH repeatedly, reaching 5x exposure."
**Related:** Leverage, rehypothecation, loop

### Stablecoin Types (Fiat-backed/Crypto-backed/Algorithmic)
**Meaning:** Categories by backing: fiat-backed (reserves), crypto-backed (overcollateralized on-chain), algorithmic (supply adjustment), and commodity-backed stablecoins.
**Usage:** "USDT is fiat-backed, DAI is crypto-backed, and the failed UST was purely algorithmic."
**Related:** Peg mechanism, reserve, seigniorage

### Depeg (De-pegging)
**Meaning:** When a stablecoin loses its intended peg to the reference asset (e.g., trading at $0.92 instead of $1), usually due to reserve concerns or bank run dynamics.
**Usage:** "USDC briefly depegged to $0.88 during the SVB bank failure panic."
**Related:** Peg, stablecoin, confidence crisis

### Basis / Funding (Perpetual Futures)
**Meaning:** In perpetual swaps, the funding rate exchanged between long and short holders to anchor perp price to spot index, preventing drift.
**Usage:** "Positive funding means longs pay shorts when perps trade above spot."
**Related:** Perpetual, funding rate, derivatives

### Perpetual Futures (Perps)
**Meaning:** Derivative contracts tracking an asset's price without expiration, using funding payments to keep perp price tethered to spot.
**Usage:** "Traders go long ETH perps with 10x leverage without worrying about futures expiry."
**Related:** Derivatives, leverage, funding

### Options (On-chain)
**Meaning:** Contracts granting the right (not obligation) to buy/sell an asset at a strike price before expiry, used for hedging and speculation on DeFi protocols.
**Usage:** "He bought ETH call options expiring Friday to hedge upside exposure cheaply."
**Related:** Derivatives, strike, expiry, hedging

### Synthetic Asset
**Meaning:** A tokenized derivative representing another asset's price (e.g., synthetic stocks, commodities) backed by collateral pools on-chain.
**Usage:** "Synthetic Tesla shares track TSLA price without holding actual equity."
**Related:** Derivative, collateral, tracking

### Collateralized Debt Position (CDP)
**Meaning:** A position where a borrower locks collateral and mints a debt token (e.g., DAI) against it, maintaining a collateralization ratio above liquidation threshold.
**Usage:** "The CDP held 200% ETH collateral backing minted DAI until repaid."
**Related:** Lending, minting, DAI, ratio

### Mint/Burn (Token Issuance)
**Meaning:** Creating new tokens (mint) or destroying existing tokens (burn) to adjust supply, commonly tied to collateral deposits/withdrawals in CDP systems.
**Usage:** "Minting DAI creates new tokens backed by locked ETH collateral."
**Related:** Supply, CDP, redemption

### Yield Farming
**Meaning:** Strategy of moving capital between DeFi protocols to capture the highest yields, often stacking lending, LP, and incentive rewards.
**Usage:** "Yield farmers chase the highest APY pools, rotating capital weekly across protocols."
**Related:** Liquidity mining, APY chasing, incentives

### Liquidity Mining
**Meaning:** Distributing governance tokens as incentives to liquidity providers or stakers to bootstrap usage and decentralize ownership.
**Usage:** "Liquidity mining rewards early LPs with governance tokens worth more than trading fees."
**Related:** Yield farming, incentives, emissions

### Vault (Yield Vault)
**Meaning:** A contract that aggregates deposits and automatically allocates them across yield strategies, issuing vault shares representing fractional ownership.
**Usage:** "The vault auto-compounds lending rewards and rebalances between pools daily."
**Related:** ERC-4626, share token, strategy

### ERC-4626 (Tokenized Vault Standard)
**Meaning:** A standard interface for yield-bearing vaults with deposit/withdraw/shares accounting, enabling composability and consistent integrations.
**Usage:** "ERC-4626 vaults let aggregators treat all strategies through a uniform interface."
**Related:** Vault, shares, deposit, yield

### Governance (DeFi Protocol)
**Meaning:** On-chain voting by token holders to adjust protocol parameters (fees, collateral factors, upgrades), governed via timelocks and multisigs or DAOs.
**Usage:** "Governance voted to lower liquidation thresholds after risk analysis."
**Related:** DAO, voting, parameters, timelock