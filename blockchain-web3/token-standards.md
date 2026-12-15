### ERC-20 (Fungible Token)
**Meaning:** The standard interface for fungible tokens on Ethereum, defining total supply, balanceOf, transfer, allowance, and approve functions for interchangeable token economics.
**Usage:** "Most DeFi tokens follow ERC-20 so they can be traded on any decentralized exchange."
**Related:** Token standard, transfer, approval, allowance, mint

### ERC-721 (Non-Fungible Token)
**Meaning:** The standard interface for unique, non-fungible tokens on Ethereum, each with a tokenId identifying a distinct digital asset and supporting metadata, ownership, and transfer.
**Usage:** "The collectible game uses ERC-721 to represent each unique sword as a non-fungible token."
**Related:** Token standard, tokenId, metadata, ownership, transfer

### ERC-1155 (Semi-Fungible/Multi-Token)
**Meaning:** A hybrid token standard that supports both fungible and non-fungible tokens within a single contract, enabling efficient batch transfers and reduced gas costs for mixed asset types.
**Usage:** "The marketplace uses ERC-1155 to represent both game tokens (fungible) and character skins (non-fungible)."
**Related:** Token standard, batch transfer, operator, operator operator

### Tokenomics
**Meaning:** The economic model of a cryptocurrency or token, covering supply schedule, distribution, inflation/deflation mechanisms, incentives, and utility within its ecosystem.
**Usage:** "The tokenomics allocate 30% to community rewards, 20% to investors, and 50% to development and treasury."
**Related:** Supply, distribution, emissions, utility, incentive

### Vesting
**Meaning:** A schedule that gradually releases tokens to investors, team, or advisors from a locked smart contract over a defined period, preventing immediate dumping.
**Usage:** "Team tokens vest over 4 years with a 1-year cliff, aligning long-term commitment."
**Related:** Unlock, cliff, linear, cliff period, release schedule

### Emissions
**Meaning:** The programmed release of new tokens over time, typically used to reward participants (liquidity providers, stakers, miners) and fund protocol development.
**Usage:** "The protocol's emissions decrease 15% each quarter, gradually reducing inflation."
**Related:** Inflation, reward, distribution, supply increase, treasury

### Governance Token
**Meaning:** A token granting on-chain voting rights, proposal rights, or parameter-changing power in a decentralized organization, often alongside economic incentives.
**Usage:** "UNI token holders vote on proposal changes to the treasury and fee parameters."
**Related:** Voting, DAO, proposal, quorum, voting power

### NFT Metadata
**Meaning:** On-chain or off-chain data describing an NFT's attributes (name, description, image, traits), typically stored via IPFS with a URI pointer in the token contract.
**Usage:** "The NFT contract points to IPFS metadata containing the artwork URL and trait definitions."
**Related:** IPFS, URI, traits, rarity, tokenURI

### ERC-4626 (Tokenized Vault)
**Meaning:** A standard interface for yield-bearing vaults with deposit, mint, withdraw, redeem, and share accounting, enabling consistent composability across DeFi.
**Usage:** "ERC-4626 vaults let aggregators treat all strategies through a uniform interface."
**Related:** Vault, shares, deposit, yield

### ERC-2612 (Permit)
**Meaning:** An extension allowing gasless token approvals via signed messages (EIP-712), eliminating the separate approve transaction.
**Usage:** "Permit lets users approve tokens with a signature instead of a gas-paying transaction."
**Related:** Approval, EIP-712, gasless

### ERC-2981 (NFT Royalties)
**Meaning:** A standard interface for signaling royalty percentages and recipients on secondary NFT sales, enabling marketplaces to honor creator fees.
**Usage:** "ERC-2981 lets the NFT contract declare a 5% royalty to the original creator."
**Related:** Royalty, NFT, secondary sales

### ERC-4907 (Rentable NFT)
**Meaning:** A standard for rentable NFTs where ownership and usage rights are separated temporally, with a user address and expiry timestamp.
**Usage:** "Rentable NFT lands grant gameplay rights to renters without transferring ownership."
**Related:** Rental, user rights, expiry

### ERC-6551 (Token Bound Accounts)
**Meaning:** A standard binding a smart contract wallet to each NFT, giving tokens their own accounts for holding assets and interacting on-chain.
**Usage:** "Token-bound accounts let NFTs own other NFTs and participate in DeFi autonomously."
**Related:** NFT wallet, account abstraction

### ERC-7702 (EOA Delegation)
**Meaning:** A recent standard (Prague) allowing EOAs to delegate code execution to smart contracts temporarily, enabling batching and sponsorship for existing accounts.
**Usage:** "ERC-7702 lets an EOA temporarily act as a smart wallet for batched transactions."
**Related:** Account abstraction, delegation, EOA upgrade

### Supply (Token Supply)
**Meaning:** The total number of tokens in existence, tracked as totalSupply on-chain and influencing scarcity and market capitalization.
**Usage:** "Total supply is capped at 1 billion tokens with no mint function after launch."
**Related:** Circulating supply, max supply, mint

### Minting (Token Mint)
**Meaning:** Creating new tokens and assigning them to an address, typically restricted to authorized minters or triggered by deposits/collateralization.
**Usage:** "Only the bridge contract can mint wrapped tokens backed by locked collateral."
**Related:** Supply increase, issuance, burning inverse

### Burning (Token Burn)
**Meaning:** Permanently destroying tokens by sending them to an irrecoverable address or removing them from totalSupply, reducing circulating supply.
**Usage:** "The protocol burns 0.1% of transaction fees to make the token deflationary."
**Related:** Supply reduction, deflationary, burn address

### Transfer / TransferFrom
**Meaning:** Core ERC-20 functions moving tokens between addresses; transferFrom requires prior allowance from the owner to a spender.
**Usage:** "DEX routers use transferFrom with the user's allowance to pull tokens for swaps."
**Related:** Allowance, approval, ERC-20

### Allowance (Approval)
**Meaning:** The amount a spender is authorized to transfer from an owner's balance, set via approve() and consumed by transferFrom().
**Usage:** "Users grant unlimited allowance to reduce approval gas costs, though phishing risk rises."
**Related:** Approve, transferFrom, spender

### approve() / Approval Phishing
**Meaning:** The ERC-20 function setting spender allowances; its abuse in phishing sites tricks users into granting draining permissions.
**Usage:** "Fake approve sites trick users into granting unlimited allowances to drainers."
**Related:** Allowance, phishing, permit

### Metadata (Token Metadata)
**Meaning:** Descriptive data about a token (name, symbol, decimals for ERC-20; image/traits for NFTs) used by wallets and marketplaces for display.
**Usage:** "Wallets read ERC-20 metadata to display the correct symbol and decimal places."
**Related:** Name, symbol, decimals, tokenURI

### TokenURI (ERC-721 metadata pointer)
**Meaning:** A function returning a URI (often IPFS) pointing to an NFT's metadata JSON containing name, image, description, and attributes.
**Usage:** "tokenURI returns the IPFS CID where the artwork and traits are stored."
**Related:** Metadata, IPFS, NFT

### Seaport / Royalty Enforcement
**Meaning:** Marketplace protocols and optional royalty enforcement mechanisms (e.g., operator-filter registries) attempting to guarantee creator royalties on secondary sales.
**Usage:** "Collections enforce royalties via on-chain allowlists blocking zero-royalty marketplaces."
**Related:** Royalties, marketplace, enforcement

### Soulbound Token (SBT / ERC-5192)
**Meaning:** A non-transferable token representing credentials, achievements, or identity, locked to the holder's address to prevent trading.
**Usage:** "Soulbound tokens certify hackathon attendance without any resale market."
**Related:** Non-transferable, credential, identity

### Wrapped Token (Token Representation)
**Meaning:** A token representing a locked underlying asset on another chain or custody, pegged 1:1 and redeemable for the original.
**Usage:** "WBTC is an ERC-20 wrapped token backed by BTC held by a custodian."
**Related:** Bridge, peg, redemption, lock-mint

### Liquid Staking Token (LST)
**Meaning:** A token representing staked assets plus accrued rewards, tradable and composable in DeFi while the underlying remains staked.
**Usage:** "stETH LSTs can be lent as collateral while still earning staking rewards."
**Related:** Staking derivative, Lido, receipt token

### REI / Restaking Token Concepts
**Meaning:** Tokens representing restaked positions securing multiple services, amplifying yield and slashing exposure across networks.
**Usage:** "Restaking tokens aggregate deposits securing many AVSs simultaneously."
**Related:** Restaking, EigenLayer, AVS

### Governance Power / Voting Power
**Meaning:** The weight a token holder's vote carries, often proportional to holdings but sometimes modified by delegation, locks, or quadratic systems.
**Usage:** "Delegating voting power transfers governance weight without moving tokens."
**Related:** Delegation, vote, quorum

### Snapshot Voting
**Meaning:** Off-chain signaling votes using token balances at a snapshot block height, used for lightweight DAO governance via platforms like Snapshot.
**Usage:** "Snapshot voting tallies off-chain signatures weighted by governance token balances."
**Related:** Off-chain governance, signaling, quorum

### Timelock (Governance Delay)
**Meaning:** A mandatory delay between governance proposal passage and execution, giving users time to react or exit before parameter changes apply.
**Usage:** "Timelocked upgrades enforce a 48-hour delay before new logic activates."
**Related:** Governance, delay, security

### ERC-1400 (Security Token Standard)
**Meaning:** A standard for security tokens with partitions, controllers, and document attachments, designed for regulated financial instruments.
**Usage:** "ERC-1400 partitions represent tranches of a tokenized bond issuance."
**Related:** Security token, compliance, partitions

### ERC-3643 (T-REX Token)
**Meaning:** A permissioned token standard (formerly ERC-1400 based) integrating identity verification and compliance checks on every transfer.
**Usage:** "ERC-3643 tokens verify holder identity before any transfer executes."
**Related:** Permissioned, KYC, compliance

### Inflationary vs Deflationary Token
**Meaning:** Classification by supply trajectory: inflationary tokens increase supply over time, deflationary decrease via burns, each affecting holder incentives.
**Usage:** "Inflationary emissions reward early stakers while deflationary burns reward holders."
**Related:** Supply schedule, burn, emissions

### Utility Token
**Meaning:** A token providing access to a protocol's features (fees discount, staking requirements, gas payment) rather than equity-like returns.
**Usage:** "The utility token pays transaction fees at a discount on the exchange."
**Related:** Access token, fee payment, native token

### Security Token (Tokenized Security)
**Meaning:** A token representing regulated financial securities (stocks, bonds) subject to securities laws and transfer restrictions.
**Usage:** "Security tokens require accredited investor verification for every trade."
**Related:** Regulation, KYC, restricted transfers

### Memecoin (Meme Token)
**Meaning:** A cryptocurrency created around internet memes or cultural phenomena, driven primarily by community speculation rather than utility.
**Usage:** "Memecoins experience extreme volatility driven purely by social hype cycles."
**Related:** Community token, speculation, pump

### Stable-Value / Pegged Token (Wrapped Stable)
**Meaning:** Tokens pegged to external assets via lock-mint mechanisms, e.g., wrapped stablecoins representing cross-chain USD.
**Usage:** "Cross-chain USDT representations are pegged tokens backed by locked native USDT."
**Related:** Wrapped token, lock-mint, peg, bridge

### Decimals (Token Decimals)
**Meaning:** The precision unit for token amounts (e.g., 18 for ETH, 6 for USDC), determining smallest indivisible units and display formatting.
**Usage:** "USDC uses 6 decimals, so 1 USDC equals 1,000,000 base units."
**Related:** Base units, precision, ERC-20

### Symbol / Name (Token Metadata)
**Meaning:** Human-readable identifiers for tokens (name like "USD Coin", symbol "USDC") retrieved via ERC-20 metadata functions.
**Usage:** "Wallets fetch name and symbol on-chain to display the correct token label."
**Related:** Metadata, decimals

### Total Supply Function
**Meaning:** The ERC-20 view function returning the current total minted minus burned tokens in existence.
**Usage:** "totalSupply() shows 1 billion tokens minted with 50 million burned."
**Related:** ERC-20, mint, burn, supply

### BalanceOf Function
**Meaning:** The ERC-20 view function returning an address's token balance in base units.
**Usage:** "balanceOf checks how many tokens the wallet currently holds."
**Related:** ERC-20, balance, address, transfer

### Owner / Ownership (Token Contract)
**Meaning:** The privileged address controlling minting, pausing, or upgrading a token contract, often transferred to multisigs or DAOs over time.
**Usage:** "Token ownership was transferred from the deployer to the DAO multisig."
**Related:** Ownable, admin, multisig

### Pausable Token
**Meaning:** An ERC-20 with emergency pause functionality halting transfers during incidents or compliance events.
**Usage:** "The pausable token froze transfers during the exploit investigation."
**Related:** Pause, emergency, circuit breaker

### Blacklist / Blocklist (Token)
**Meaning:** Address lists where sanctioned or compromised addresses are blocked from transferring tokens, used for compliance and incident response.
**Usage:** "The stablecoin issuer blacklisted the exploit addresses, freezing stolen funds."
**Related:** Freeze, compliance, OFAC

### Freeze Function
**Meaning:** A token function freezing an address's balance (preventing transfers) used by issuers for sanctions, court orders, or hack response.
**Usage:** "Freeze functions let the issuer immobilize funds at court-ordered addresses."
**Related:** Blacklist, seize, compliance