### ERC-20 (Fungible Token)
**Meaning:** The standard interface for fungible tokens on Ethereum, defining total supply, balanceOf, transfer, allowance, and approve functions for interchangeable token economics.
**Usage:** "Most DeFi tokens follow ERC-20 so they can be traded on any decentralized exchange."
**Related:** Token standard, transfer, approval, allowance
**Plain:** ERC-20 is a standard set of functions for fungible tokens on Ethereum, where every unit is interchangeable. It covers total supply, checking balances, transfers, and letting another party spend a set amount (allowance).
**Simple:** Ana sends Ben 5 tokens. The contract lowers her balance by 5 and raises his by 5; any 5 tokens are interchangeable.

### ERC-721 (Non-Fungible Token)
**Meaning:** The standard interface for unique, non-fungible tokens on Ethereum, each with a tokenId identifying a distinct digital asset and supporting metadata, ownership, and transfer.
**Usage:** "The collectible game uses ERC-721 to represent each unique sword as a non-fungible token."
**Related:** tokenId, metadata, ownership, transfer
**Plain:** ERC-721 is an Ethereum standard for unique tokens. Each has its own tokenId (an ID number), so the contract can track who owns that exact item and move it between owners.
**Simple:** A game gives every sword its own ID number. Trading sword #7 moves only that exact sword, and the game records its new owner.

### ERC-1155 (Semi-Fungible/Multi-Token)
**Meaning:** A hybrid token standard that supports both fungible and non-fungible tokens within a single contract, enabling efficient batch transfers and reduced gas costs for mixed asset types.
**Usage:** "The marketplace uses ERC-1155 to represent both game tokens (fungible) and character skins (non-fungible)."
**Related:** Token standard, batch transfer, operator, operator operator
**Plain:** ERC-1155 is a token standard where one contract manages both identical tokens, like coins, and unique ones, like collectibles. It can move many token types in one batch transaction, which can lower fees.
**Simple:** A game sends a player some coins and one rare hat in a single transaction, so one fee covers both instead of two.

### Tokenomics
**Meaning:** The economic model of a cryptocurrency or token, covering supply schedule, distribution, inflation/deflation mechanisms, incentives, and utility within its ecosystem.
**Usage:** "The tokenomics allocate 30% to community rewards, 20% to investors, and 50% to development and treasury."
**Related:** Supply, distribution, emissions, utility
**Plain:** Tokenomics is the economic design of a cryptocurrency token: how many tokens exist, who receives them, how supply changes over time, and what the token is used for.
**Simple:** A game pays players new coins for finishing quests, and charges coins to buy items. Rules set how many coins exist and who gets them.

### Vesting
**Meaning:** A schedule that gradually releases tokens to investors, team, or advisors from a locked smart contract over a defined period, preventing immediate dumping.
**Usage:** "Team tokens vest over 4 years with a 1-year cliff, aligning long-term commitment."
**Related:** Unlock, cliff, linear, release schedule
**Plain:** Vesting releases tokens to a team or investors gradually through a smart contract (a blockchain program), so they can't all be sold at once. A cliff is an initial wait before any tokens unlock.
**Simple:** A team's tokens sit in a locked box. Nothing opens for one year, then more unlocks gradually until year four.

### Emissions
**Meaning:** The programmed release of new tokens over time, typically used to reward participants (liquidity providers, stakers, miners) and fund protocol development.
**Usage:** "The protocol's emissions decrease 15% each quarter, gradually reducing inflation."
**Related:** Inflation, reward, distribution, supply increase
**Plain:** Emissions are new tokens that a protocol's code releases on a set schedule to reward participants, such as stakers, and to fund development. A schedule can lower the release rate over time.
**Simple:** A game's rules pay new coins to players each day. Each season the daily amount shrinks, so fewer new coins appear.

### Governance Token
**Meaning:** A token granting on-chain voting rights, proposal rights, or parameter-changing power in a decentralized organization, often alongside economic incentives.
**Usage:** "UNI token holders vote on proposal changes to the treasury and fee parameters."
**Related:** Voting, DAO, proposal, quorum
**Plain:** A governance token gives its holder voting power over decisions in a decentralized group, such as changing fees or spending the shared treasury. It may also carry financial rewards.
**Simple:** Each player holds voting coins. The group proposes spending its treasure on a new ship, and players use their coins to vote yes or no.

### NFT Metadata
**Meaning:** On-chain or off-chain data describing an NFT's attributes (name, description, image, traits), typically stored via IPFS with a URI pointer in the token contract.
**Usage:** "The NFT contract points to IPFS metadata containing the artwork URL and trait definitions."
**Related:** IPFS, URI, traits, tokenURI
**Plain:** NFT metadata is descriptive data about an NFT, such as its name, image and traits. The NFT contract usually holds a link pointing to where this data is stored.
**Simple:** An NFT is like a museum ticket with a web address. Opening the address shows the artwork's name, picture and details.

### ERC-4626 (Tokenized Vault)
**Meaning:** A standard interface for yield-bearing vaults with deposit, mint, withdraw, redeem, and share accounting, enabling consistent composability across DeFi.
**Usage:** "ERC-4626 vaults let aggregators treat all strategies through a uniform interface."
**Related:** Vault, shares, deposit, yield
**Plain:** A shared rulebook for vaults that earn returns. Every vault offers the same actions (deposit, withdraw, and tracking your share), so other apps can plug into any of them the same way.
**Simple:** Every vending machine takes the same coins and has the same buttons, so you can use any machine without learning a new one.

### ERC-2612 (Permit)
**Meaning:** An extension allowing gasless token approvals via signed messages (EIP-712), eliminating the separate approve transaction.
**Usage:** "Permit lets users approve tokens with a signature instead of a gas-paying transaction."
**Related:** Approval, EIP-712, gasless
**Plain:** ERC-2612 lets a token owner approve a spender by signing a message instead of sending an approval transaction. The owner pays no fee for that step; whoever submits the signature pays.
**Simple:** You sign a permission slip for a shop. The shop turns it in and pays the handling fee, so you skip a separate approval step.

### ERC-2981 (NFT Royalties)
**Meaning:** A standard interface for signaling royalty percentages and recipients on secondary NFT sales, enabling marketplaces to honor creator fees.
**Usage:** "ERC-2981 lets the NFT contract declare a 5% royalty to the original creator."
**Related:** Royalty, NFT, secondary sales
**Plain:** ERC-2981 lets an NFT contract state who should receive a royalty and what percentage on resales. Marketplaces can read this information and choose whether to pay it.
**Simple:** An artist's NFT says 'pay me 5% on resales.' A marketplace reads that note and, if it honors it, sends the artist 5%.

### ERC-4907 (Rentable NFT)
**Meaning:** A standard for rentable NFTs where ownership and usage rights are separated temporally, with a user address and expiry timestamp.
**Usage:** "Rentable NFT lands grant gameplay rights to renters without transferring ownership."
**Related:** Rental, user rights, expiry
**Plain:** ERC-4907 lets an NFT owner give another address the right to use the NFT until an expiry time. The owner keeps ownership, and the renter's use rights end at expiry.
**Simple:** You rent a game's virtual land. You can play on it until the end date, but the owner still owns it. Then your access ends.

### ERC-6551 (Token Bound Accounts)
**Meaning:** A standard binding a smart contract wallet to each NFT, giving tokens their own accounts for holding assets and interacting on-chain.
**Usage:** "Token-bound accounts let NFTs own other NFTs and participate in DeFi autonomously."
**Related:** NFT wallet, account abstraction
**Plain:** ERC-6551 gives each NFT its own smart contract wallet. The wallet can hold tokens and other NFTs, and the NFT's current owner controls what the wallet does.
**Simple:** A game character NFT carries a backpack holding a sword NFT. Whoever owns the character controls the backpack, and it goes with the character if sold.

### EIP-7702 (EOA delegation)
**Meaning:** An Ethereum change from the Pectra upgrade of May 2025 that lets an ordinary account point to contract code and act like a smart wallet, for example to batch actions or have fees sponsored. The delegation stays until it is changed or cleared, so signing a malicious one can empty the account.
**Usage:** "With EIP-7702 the user approves and swaps in one transaction, without moving to a new wallet."
**Related:** Account abstraction, delegation, EOA upgrade
**Plain:** EIP-7702 lets a regular wallet use the abilities of a smart contract, such as doing several things in one step. The setting stays active until it is changed, so it must only be given to trusted code.
**Simple:** A plain wallet normally sends one action per transaction. By borrowing a helper contract's code, it can pay two bills in one transaction.

### Supply (Token Supply)
**Meaning:** The total number of tokens in existence, tracked as totalSupply on-chain and influencing scarcity and market capitalization.
**Usage:** "Total supply is capped at 1 billion tokens with no mint function after launch."
**Related:** Circulating supply, max supply, mint
**Plain:** Token supply is the total number of tokens that exist, recorded on the blockchain as totalSupply. Fewer tokens can make each one scarcer, and supply helps determine total market value.
**Simple:** A game counts 100 gold coins in existence. If the game can make more, the count grows; if it can't, the count stays fixed.

### Minting (Token Mint)
**Meaning:** Creating new tokens and assigning them to an address, typically restricted to authorized minters or triggered by deposits/collateralization.
**Usage:** "Only the bridge contract can mint wrapped tokens backed by locked collateral."
**Related:** Supply increase, issuance, burning inverse
**Plain:** Minting is making new tokens and giving them to a specific wallet. It usually needs permission or requires depositing something of value first.
**Simple:** You hand a bridge desk one real gold bar. Only the desk can print a matching paper receipt, and it gives that to you.

### Burning (Token Burn)
**Meaning:** Permanently destroying tokens by sending them to an irrecoverable address or removing them from totalSupply, reducing circulating supply.
**Usage:** "The protocol burns 0.1% of transaction fees to make the token deflationary."
**Related:** Supply reduction, deflationary, burn address
**Plain:** Burning permanently destroys tokens, either by sending them to an address nobody can use or by subtracting them from the total supply. This reduces the number of tokens available.
**Simple:** A game shreds 10 coins from a player's wallet as a fee. Those coins can never be used again, so fewer coins exist.

### Transfer / TransferFrom
**Meaning:** Core ERC-20 functions moving tokens between addresses; transferFrom requires prior allowance from the owner to a spender.
**Usage:** "DEX routers use transferFrom with the user's allowance to pull tokens for swaps."
**Related:** Allowance, approval, ERC-20
**Plain:** In ERC-20, transfer sends tokens from your own address to another. transferFrom lets an approved spender move an owner's tokens, up to the allowance the owner granted.
**Simple:** You tell a friend they may spend up to a set amount from your wallet. At the shop, they pay from your balance while you're away.

### Allowance (Approval)
**Meaning:** The amount a spender is authorized to transfer from an owner's balance, set via approve() and consumed by transferFrom().
**Usage:** "Users grant unlimited allowance to reduce approval gas costs, though phishing risk rises."
**Related:** Approve, transferFrom, spender
**Plain:** An allowance is the maximum amount of a user's tokens that another address, the spender, may move. The owner sets it with approve(), and each transferFrom() use reduces it.
**Simple:** You tell a shop it may charge your card up to $10. Each charge lowers what's left, and it can't take more.

### approve() / Approval Phishing
**Meaning:** The ERC-20 function setting spender allowances; its abuse in phishing sites tricks users into granting draining permissions.
**Usage:** "Fake approve sites trick users into granting unlimited allowances to drainers."
**Related:** Allowance, phishing, permit
**Plain:** approve() is the ERC-20 function that lets a spender move your tokens. In approval phishing, fake sites trick people into granting that permission to a scammer, who can then drain their tokens.
**Simple:** A fake prize site asks you to click 'approve.' That gives a scammer permission to take your tokens, so your wallet can empty later.

### Metadata (Token Metadata)
**Meaning:** Descriptive data about a token (name, symbol, decimals for ERC-20; image/traits for NFTs) used by wallets and marketplaces for display.
**Usage:** "Wallets read ERC-20 metadata to display the correct symbol and decimal places."
**Related:** Name, symbol, decimals, tokenURI
**Plain:** Metadata describes a token's details like name, symbol, and image. Wallets and marketplaces use this data to show users accurate information about their tokens.
**Simple:** Your wallet shows a token's name and picture because the token has a label and image attached to it.

### TokenURI (ERC-721 metadata pointer)
**Meaning:** A function returning a URI (often IPFS) pointing to an NFT's metadata JSON containing name, image, description, and attributes.
**Usage:** "tokenURI returns the IPFS CID where the artwork and traits are stored."
**Related:** Metadata, IPFS, NFT
**Plain:** tokenURI is a function that, given an NFT's ID number, returns a link to a file describing it. That file lists the NFT's name, image and traits, and is often stored on IPFS.
**Simple:** A wallet asks an NFT's contract for its link. The link opens a file with the NFT's picture and name, so the wallet displays them.

### Seaport / Royalty Enforcement
**Meaning:** Marketplace protocols and optional royalty enforcement mechanisms (e.g., operator-filter registries) attempting to guarantee creator royalties on secondary sales.
**Usage:** "Collections enforce royalties via on-chain allowlists blocking zero-royalty marketplaces."
**Related:** Royalties, marketplace, enforcement
**Plain:** Seaport is an NFT marketplace protocol. Some collections add optional royalty enforcement, such as on-chain lists of allowed marketplaces, to try to make sure creators get paid on resales.
**Simple:** An artist's NFT contract keeps a list of approved marketplaces. A marketplace that skips the artist's fee isn't listed, so trading the NFT there is blocked.

### Soulbound Token (SBT / ERC-5192)
**Meaning:** A non-transferable token representing credentials, achievements, or identity, locked to the holder's address to prevent trading.
**Usage:** "Soulbound tokens certify hackathon attendance without any resale market."
**Related:** Non-transferable, credential, identity
**Plain:** A token that proves something about a person, like their skills or history, and can't be sold or moved to someone else's account.
**Simple:** A coding class gives you a badge locked to your account. If you try to sell or give it away, the transfer fails.

### Wrapped Token (Token Representation)
**Meaning:** A token representing a locked underlying asset on another chain or custody, pegged 1:1 and redeemable for the original.
**Usage:** "WBTC is an ERC-20 wrapped token backed by BTC held by a custodian."
**Related:** Bridge, peg, redemption, lock-mint
**Plain:** A wrapped token is a token on one blockchain that stands for an asset locked elsewhere, such as BTC held by a custodian. It is designed to match the original 1:1 and be redeemable for it.
**Simple:** You leave a gold coin with a vault and get a digital note. Turning in the note should get the same coin back.

### Liquid Staking Token (LST)
**Meaning:** A token representing staked assets plus accrued rewards, tradable and composable in DeFi while the underlying remains staked.
**Usage:** "stETH LSTs can be lent as collateral while still earning staking rewards."
**Related:** Staking derivative, Lido, receipt token
**Plain:** A liquid staking token is a receipt for cryptocurrency you locked (staked) to earn rewards. It reflects your stake plus earned rewards, and you can trade or lend it while the original stays locked.
**Simple:** You lock coins in a rewards program and get a receipt token. You lend the receipt out while your locked coins keep earning.

### LRT (liquid restaking token)
**Meaning:** A transferable token that represents a restaked position, meaning staked assets also pledged to secure other services. Holders can use it elsewhere while it tracks rewards, and it carries the added slashing risk of those services.
**Usage:** "Accepting an LRT as collateral means we inherit the slashing risk of every service behind it."
**Related:** Restaking, Liquid Staking Token (LST), slashing
**Plain:** A liquid restaking token is a tradable receipt for locked (staked) cryptocurrency that also backs extra services. Penalties for misbehavior there can reduce what the receipt is worth.
**Simple:** You pledge one deposit for two jobs and get a claim ticket you can trade. A penalty at either job shrinks what the ticket is worth.

### Governance Power / Voting Power
**Meaning:** The weight a token holder's vote carries, often proportional to holdings but sometimes modified by delegation, locks, or quadratic systems.
**Usage:** "Delegating voting power transfers governance weight without moving tokens."
**Related:** Delegation, vote, quorum
**Plain:** A holder's voting power is how much their vote counts. It is often based on tokens held, but delegation, locked tokens, or special formulas can change it.
**Simple:** In a club, each coin is one vote. If you hand your votes to a friend, their vote weighs more, but your coins stay put.

### Snapshot Voting
**Meaning:** Off-chain signaling votes using token balances at a snapshot block height, used for lightweight DAO governance via platforms like Snapshot.
**Usage:** "Snapshot voting tallies off-chain signatures weighted by governance token balances."
**Related:** Off-chain governance, signaling, quorum
**Plain:** Snapshot voting counts votes using each person's token balance at one recorded moment. Members sign their votes off the blockchain, so it's a lightweight way to gauge opinion rather than a direct on-chain change.
**Simple:** A club writes down everyone's coin count at noon. Votes are weighed by that list, so coins bought after noon add no weight.

### Timelock (Governance Delay)
**Meaning:** A mandatory delay between governance proposal passage and execution, giving users time to react or exit before parameter changes apply.
**Usage:** "Timelocked upgrades enforce a 48-hour delay before new logic activates."
**Related:** Governance, delay, security
**Plain:** A rule in blockchain governance makes people wait before changes take effect, letting others prepare or leave.
**Simple:** A group votes to change a game rule. They must wait two days before the new rule starts, so players can adjust.

### ERC-1400 (Security Token Standard)
**Meaning:** A standard for security tokens with partitions, controllers, and document attachments, designed for regulated financial instruments.
**Usage:** "ERC-1400 partitions represent tranches of a tokenized bond issuance."
**Related:** Security token, compliance, partitions
**Plain:** ERC-1400 is a standard for regulated security tokens. It lets an issuer split tokens into separate groups called partitions, name controllers who can manage transfers, and attach legal documents.
**Simple:** A company borrows money from investors in two groups with different terms. The token tracks each person's amount per group and links the contract papers.

### ERC-3643 (T-REX Token)
**Meaning:** A standard for permissioned tokens, such as tokenized securities, first known as T-REX. It is compatible with ERC-20, but every transfer checks the holder's verified on-chain identity and the compliance rules.
**Usage:** "ERC-3643 tokens verify holder identity before any transfer executes."
**Related:** security token, KYC, ERC-20, compliance
**Plain:** ERC-3643 tokens check if the person sending or receiving has proper identity and permissions before allowing a transfer.
**Simple:** Sending a T-REX token checks your ID first, like a bank verifying your name before letting you move money.

### Inflationary vs Deflationary Token
**Meaning:** Classification by supply trajectory: inflationary tokens increase supply over time, deflationary decrease via burns, each affecting holder incentives.
**Usage:** "Inflationary emissions reward early stakers while deflationary burns reward holders."
**Related:** Supply schedule, burn, emissions
**Plain:** Inflationary tokens grow in supply over time, such as through rewards. Deflationary tokens shrink in supply, often by burning, meaning permanently destroying, tokens. These supply changes affect holder incentives.
**Simple:** A club hands out new coins every month. Another club destroys some coins each month. So the first club's coin supply grows, the second's shrinks.

### Utility Token
**Meaning:** A token providing access to a protocol's features (fees discount, staking requirements, gas payment) rather than equity-like returns.
**Usage:** "The utility token pays transaction fees at a discount on the exchange."
**Related:** Access token, fee payment, native token
**Plain:** A utility token gives users special access to a service's features, like paying lower fees or using certain functions, but doesn't promise financial gains like owning a share.
**Simple:** You use a token to get a discount on app fees, like a loyalty card that saves you money each time you use the service.

### Security Token (Tokenized Security)
**Meaning:** A token representing regulated financial securities (stocks, bonds) subject to securities laws and transfer restrictions.
**Usage:** "Security tokens require accredited investor verification for every trade."
**Related:** Regulation, KYC, restricted transfers
**Plain:** A security token is a digital version of a financial asset like a stock. It follows strict rules about who can buy or sell it.
**Simple:** A security token is like a stock certificate, but stored on a computer. Only approved people can trade it.

### Memecoin (Meme Token)
**Meaning:** A cryptocurrency created around internet memes or cultural phenomena, driven primarily by community speculation rather than utility.
**Usage:** "Memecoins experience extreme volatility driven purely by social hype cycles."
**Related:** Community token, speculation, pump
**Plain:** A type of cryptocurrency based on internet memes or trends, valued mainly by how much people are talking about it online, not by any real-world use.
**Simple:** A group of friends start a coin named after a funny cat video. Its price jumps when they post about it on social media.

### Stable-Value / Pegged Token (Wrapped Stable)
**Meaning:** Tokens pegged to external assets via lock-mint mechanisms, e.g., wrapped stablecoins representing cross-chain USD.
**Usage:** "Cross-chain USDT representations are pegged tokens backed by locked native USDT."
**Related:** Wrapped token, lock-mint, peg, bridge
**Plain:** A token is tied to a real-world value like USD. It's created by locking an equivalent amount of the real asset on another blockchain.
**Simple:** You lock a dollar in a vault. Someone gets a digital token that acts like that dollar on another app.

### Decimals (Token Decimals)
**Meaning:** The precision unit for token amounts (e.g., 18 for ETH, 6 for USDC), determining smallest indivisible units and display formatting.
**Usage:** "USDC uses 6 decimals, so 1 USDC equals 1,000,000 base units."
**Related:** Base units, precision, ERC-20
**Plain:** Decimals set how finely one token can be split. With 6 decimals, one token equals 1,000,000 tiny base units, and one base unit is the smallest amount that can be sent.
**Simple:** A token has 6 decimals, so one token splits into 1,000,000 tiny pieces. You can send 0.000001, but not half of that piece.

### Symbol / Name (Token Metadata)
**Meaning:** Human-readable identifiers for tokens (name like "USD Coin", symbol "USDC") retrieved via ERC-20 metadata functions.
**Usage:** "Wallets fetch name and symbol on-chain to display the correct token label."
**Related:** Metadata, decimals
**Plain:** A token's name, like USD Coin, and symbol, like USDC, are readable labels. Apps and wallets read them from the token's code on the blockchain to show which token you hold.
**Simple:** Your wallet asks the token's online program for its symbol, then shows "USDC" beside your balance, so you know which coin you're sending.

### Total Supply Function
**Meaning:** The ERC-20 view function returning the current total minted minus burned tokens in existence.
**Usage:** "totalSupply() shows 1 billion tokens minted with 50 million burned."
**Related:** ERC-20, mint, burn, supply
**Plain:** A function in a blockchain app shows how many tokens have been created and destroyed. It subtracts the burned tokens from the total minted ones.
**Simple:** You check a game's token counter. It shows 1 billion tokens made, but 50 million were removed, so 950 million are left.

### BalanceOf Function
**Meaning:** The ERC-20 view function returning an address's token balance in base units.
**Usage:** "balanceOf checks how many tokens the wallet currently holds."
**Related:** ERC-20, balance, address, transfer
**Plain:** balanceOf is a read-only token function. You give it a wallet address, and it returns how many tokens that address holds, counted in the token's smallest units.
**Simple:** An app asks the token, "How much does this address hold?" The token answers with a number, like a bank balance lookup by account number.

### Owner / Ownership (Token Contract)
**Meaning:** The privileged address controlling minting, pausing, or upgrading a token contract, often transferred to multisigs or DAOs over time.
**Usage:** "Token ownership was transferred from the deployer to the DAO multisig."
**Related:** Ownable, admin, multisig
**Plain:** The owner of a token contract can change how tokens are created, paused, or upgraded. This control is often passed to groups like multisig wallets or DAOs for shared management.
**Simple:** A group of people share control of a digital treasure box. They decide who can add new treasures, lock the box, or change its rules.

### Pausable Token
**Meaning:** An ERC-20 with emergency pause functionality halting transfers during incidents or compliance events.
**Usage:** "The pausable token froze transfers during the exploit investigation."
**Related:** Pause, emergency, circuit breaker
**Plain:** A type of cryptocurrency that can be temporarily stopped from being moved, usually during emergencies or legal issues.
**Simple:** Imagine a digital toy that can be locked so no one can trade it while a problem is fixed.

### Blacklist / Blocklist (Token)
**Meaning:** Address lists where sanctioned or compromised addresses are blocked from transferring tokens, used for compliance and incident response.
**Usage:** "The stablecoin issuer blacklisted the exploit addresses, freezing stolen funds."
**Related:** Freeze, compliance, OFAC
**Plain:** A blacklist is a list of addresses that a token blocks from transferring. Issuers use it for sanctions compliance or to stop stolen funds from moving.
**Simple:** A game bans a cheater's account from trading items. Because the account is on the ban list, its items cannot be moved.

### Freeze Function
**Meaning:** A token function freezing an address's balance (preventing transfers) used by issuers for sanctions, court orders, or hack response.
**Usage:** "Freeze functions let the issuer immobilize funds at court-ordered addresses."
**Related:** Blacklist, seize, compliance
**Plain:** An issuer can stop someone from moving their token balance by using a freeze function, often because of legal issues or security threats.
**Simple:** A game admin locks a player's coins so they can't spend them, maybe because they broke the rules.

### airdrop (token airdrop)
**Meaning:** Distributing tokens for free to many addresses, often to early users or holders as a reward or to spread governance. Large airdrops usually use a Merkle tree so recipients claim their own share.
**Usage:** "The airdrop claim uses a Merkle proof so we don't pay gas to send to every address."
**Related:** token (crypto token), hash tree (Merkle tree sense), address
**Plain:** An airdrop is when a crypto project gives free tokens to many people, often early users, to reward them or spread ownership.
**Simple:** Like a shop mailing free vouchers to its regular customers.

### EIP (Ethereum Improvement Proposal)
**Meaning:** A design document proposing a change or standard for Ethereum, from core protocol upgrades to application conventions. EIPs move through statuses such as draft and final, and ERCs are the application-level subset.
**Usage:** "That fee change is EIP-1559; read the spec before changing the gas logic."
**Related:** ERC (Ethereum Request for Comments), Base Fee (EIP-1559), Ethereum
**Plain:** An EIP is a written proposal for changing or standardizing something in Ethereum. The community reviews it before it is adopted.
**Simple:** Like a numbered motion submitted at a town meeting before it can become a rule.

### ERC (Ethereum Request for Comments)
**Meaning:** An EIP category defining application-level standards, such as token interfaces, that contracts follow so wallets and apps interoperate. Examples are ERC-20 fungible tokens and ERC-721 NFTs.
**Usage:** "It's a plain ERC-20, so every wallet shows the balance without custom code."
**Related:** EIP (Ethereum Improvement Proposal), token (crypto token), NFT
**Plain:** An ERC is an agreed standard for how certain Ethereum programs, like tokens, should behave, so all apps and wallets can work with them.
**Simple:** Like standard plug shapes: any device with the right plug fits any socket.

### NFT (non-fungible token)
**Meaning:** A token with a unique ID, usually following ERC-721 or ERC-1155, recording ownership of a specific item such as art, a ticket or an in-game asset. The media is usually stored off-chain and referenced by metadata.
**Usage:** "The NFT just points to a metadata URL, so pin it on IPFS or the image can vanish."
**Related:** ERC (Ethereum Request for Comments), NFT Metadata, token (crypto token)
**Plain:** An NFT is a one-of-a-kind digital token that records who owns a particular item, like a piece of art or a ticket.
**Simple:** Like a numbered concert ticket: each one is unique, unlike interchangeable banknotes.

### token (crypto token)
**Meaning:** A digital asset issued by a smart contract on an existing blockchain, as opposed to the chain's native coin. Tokens can represent currency, governance rights, stablecoins or unique items, typically following an ERC standard.
**Usage:** "Users need ETH for gas even though they're only moving the token."
**Related:** ERC (Ethereum Request for Comments), cryptocurrency, NFT, smart contract
**Plain:** A token is a digital asset created by a program on an existing blockchain, rather than the blockchain's own built-in currency.
**Simple:** Like arcade tokens issued by one arcade, used inside a country that has its own official money.

### allowlist mint (presale mint)
**Meaning:** An NFT or token mint phase restricted to pre-approved addresses, usually enforced with a Merkle proof or a signature from the project, often at a lower price or before the public sale.
**Usage:** "Allowlist addresses get a Merkle proof from the site and can mint two hours before public."
**Related:** Minting (Token Mint), Merkle Proof, NFT (non-fungible token), Allowlist (whitelist)
**Plain:** An allowlist mint is an early sale where only pre-approved wallets can create new NFTs or tokens, often before everyone else and sometimes cheaper.
**Simple:** Like a concert presale where only people on the fan-club list can buy tickets first.

### governance proposal (on-chain proposal)
**Meaning:** A formal request in a DAO or protocol to change parameters, spend treasury funds or upgrade contracts, voted on by token holders. On-chain proposals carry executable calls that run automatically, usually after a timelock, if the vote passes quorum.
**Usage:** "The fee change passed the governance proposal; it executes after the two-day timelock."
**Related:** DAO (decentralized autonomous organization), Governance Token, Governance Attack, Timelock (Governance Delay)
**Plain:** A governance proposal is a suggested change to a crypto project that token holders vote on. If it passes, the change can happen automatically.
**Simple:** Like a motion at a members' club meeting: members vote, and if it passes the rule changes.

### IPFS (InterPlanetary File System)
**Meaning:** A peer-to-peer protocol that stores and retrieves files by content identifier (a hash of the content) instead of location. Content stays available only while some node pins it, so projects use pinning services; widely used for NFT metadata.
**Usage:** "Put the metadata on IPFS and pin it with two providers, or it may vanish."
**Related:** IPFS CID (IPFS content address), content-addressed storage (CAS), NFT Metadata, Arweave and Filecoin (decentralized storage networks)
**Plain:** IPFS (InterPlanetary File System) is a shared network for storing files where each file is found by a fingerprint of its content, not by which server holds it.
**Simple:** Like asking a library for a book by its exact contents; any branch with a matching copy can hand it over.

### Merkle airdrop (Merkle distributor)
**Meaning:** A token distribution where the eligible addresses and amounts are hashed into a Merkle tree and only the root is stored on-chain. Each recipient claims by submitting a Merkle proof, which is far cheaper than pushing tokens to everyone.
**Usage:** "We only store the Merkle root; the claim page serves each user their proof."
**Related:** airdrop (token airdrop), Merkle Proof, pull over push (withdrawal pattern), Merkle Tree
**Plain:** A Merkle airdrop gives out free tokens by publishing one short fingerprint of the full recipient list. Each person then claims their share with a small proof they are on it.
**Simple:** Like posting a sealed winners list; each winner brings a ticket that proves their name is on it to collect the prize.

### native coin (native token, gas token)
**Meaning:** A blockchain's built-in currency, like ETH on Ethereum or SOL on Solana, handled by the protocol itself rather than a token contract. It pays transaction fees and staking, and on EVM chains is sent via msg.value rather than ERC-20 transfers.
**Usage:** "Handle the native coin separately; it's not an ERC-20, so transferFrom won't work."
**Related:** ERC-20 (Fungible Token), Gas, Ethereum (ETH, ether), msg.sender and msg.value
**Plain:** A native coin is the currency built into a blockchain itself, like ether on Ethereum. It is used to pay the network's fees.
**Simple:** Like a country's own official money, compared with store gift cards that only work through a particular shop.

### NFT marketplace
**Meaning:** A platform where users list, buy, sell and bid on NFTs, typically settling trades through smart contracts that take signed off-chain orders, transfer tokens and pay creator royalties where enforced. Examples include OpenSea, Blur and Magic Eden.
**Usage:** "Listings are signed off-chain; the marketplace contract only moves the NFT when someone fills the order."
**Related:** NFT (non-fungible token), ERC-2981 (NFT Royalties), ERC-721 (Non-Fungible Token), Approval Phishing
**Plain:** An NFT marketplace is a website where people buy and sell NFTs, which are unique digital items like art or collectibles recorded on a blockchain.
**Simple:** Like an online auction site for one-of-a-kind trading cards, where ownership changes hands automatically when you pay.

### on-chain vs off-chain metadata (NFT metadata storage)
**Meaning:** The choice of where an NFT's attributes and media live: fully in contract storage or generated by contract code (on-chain), or at a URI pointing to IPFS, Arweave or a web server (off-chain). Off-chain is cheaper but can change or disappear.
**Usage:** "The art is on-chain SVG, so even if the website dies the NFT still renders."
**Related:** NFT Metadata, TokenURI (ERC-721 metadata pointer), IPFS (InterPlanetary File System), Arweave and Filecoin (decentralized storage networks)
**Plain:** This is the choice between storing an NFT's picture and details directly on the blockchain, which is permanent but costly, or elsewhere online, which is cheaper but can vanish.
**Simple:** Like engraving a name onto a trophy versus taping a paper label on it that could peel off.

### RWA tokenization (real-world asset tokenization)
**Meaning:** Representing off-chain assets such as treasury bills, bonds, real estate or invoices as blockchain tokens, backed by a legal structure and a custodian, so they can be traded, settled or used as collateral on-chain. Ownership rights depend on that off-chain structure.
**Usage:** "The vault holds tokenized T-bills, so stablecoin reserves earn yield on-chain."
**Related:** Security Token (Tokenized Security), tokenization, Stablecoin, KYC (Know Your Customer)
**Plain:** RWA (real-world asset) tokenization turns ownership of physical or traditional things, like buildings or government bonds, into digital tokens that can be traded on a blockchain.
**Simple:** Like a cloakroom ticket for your coat: the ticket is easy to pass around, but the real coat stays with the attendant.

### Arweave and Filecoin (decentralized storage networks)
**Meaning:** Two blockchain-based storage networks. Arweave sells permanent storage for a one-time fee funded by an endowment; Filecoin runs a marketplace where providers are paid to store data for set terms and prove storage cryptographically.
**Usage:** "Store the final artwork on Arweave so it's paid for permanently, not on a pinning plan."
**Related:** IPFS (InterPlanetary File System), on-chain vs off-chain metadata (NFT metadata storage), DePIN (Decentralized Physical Infrastructure Networks), content-addressed storage (CAS)
**Plain:** Arweave and Filecoin are networks where independent computers store files for payment in crypto. Arweave aims for permanent storage; Filecoin rents storage for set periods.
**Simple:** Arweave is like paying once for a storage locker you keep forever; Filecoin is like renting a storage unit by the year.

### IPFS CID (IPFS content address)
**Meaning:** A self-describing identifier for content in IPFS, built from a cryptographic hash of the data plus codec and hash-type information. The same content always gets the same CID, so any change produces a new one and content can be verified on retrieval.
**Usage:** "We updated the image, so the CID changed; update the tokenURI to the new one."
**Related:** IPFS (InterPlanetary File System), content-addressed storage (CAS), Content hash, TokenURI (ERC-721 metadata pointer)
**Plain:** A CID (content identifier) is the unique fingerprint-style address of a file on IPFS. Change even one pixel and the file gets a completely different address.
**Simple:** Like a fingerprint for a document: anyone can check a copy matches, and any edit gives a new fingerprint.

### DAO treasury
**Meaning:** The pool of tokens and assets held by a DAO's smart contracts or multisig, spent only through governance proposals and votes. Treasury management covers diversification, runway and grant budgets.
**Usage:** "The grant passed, so the treasury will stream the funds over six months instead of paying it all upfront."
**Related:** DAO (decentralized autonomous organization), Governance Token, Multisig (Multi-signature), Timelock (Governance Delay)
**Plain:** The shared money of an online group that runs itself by voting. Funds move only when members approve a proposal.
**Simple:** Like a club's bank account where any payment needs a member vote, and the rules are enforced by code.

### ERC-2771 (trusted forwarder)
**Meaning:** An Ethereum standard for meta-transactions where a trusted forwarder contract verifies a user's signed request and calls the target contract, appending the real sender's address. The recipient reads it via _msgSender() instead of msg.sender.
**Usage:** "Our contract inherits ERC2771Context, so _msgSender() returns the user even when the relayer's forwarder makes the call."
**Related:** meta-transaction (gasless transaction), relayer, EIP-712 (typed structured data signing)
**Plain:** A standard that lets someone else submit a blockchain action for you while the app still knows the action really came from you.
**Simple:** A courier delivers your signed letter; the office trusts the courier and treats the letter as coming from you, not the courier.

### fee-on-transfer token (tax token)
**Meaning:** A fungible token that deducts a fee from every transfer, so the recipient gets less than the amount sent. Contracts that assume the sent amount arrived break; they must measure balance changes instead.
**Usage:** "The vault credited the full deposit, but it was a fee-on-transfer token, so we were short two percent on every deposit."
**Related:** ERC-20 (Fungible Token), rebasing token (elastic supply token), integer overflow
**Plain:** A digital token that keeps a small cut every time it is sent. Apps that expect the full amount to arrive can get their books wrong.
**Simple:** You send someone 100 coins, but a toll booth on the way keeps 3, so only 97 arrive.

### GameFi (play-to-earn, P2E)
**Meaning:** Blockchain games whose in-game items and currencies are tokens or NFTs players can trade for real value. Designs must balance token emission against sinks, or the economy inflates and collapses.
**Usage:** "The GameFi token crashed because emissions from quests far outpaced anything players could spend them on."
**Related:** NFT (non-fungible token), tokenomics, economy balance, virtual currency sinks and faucets (economy sources and sinks)
**Plain:** Video games where items and coins you earn are tradeable crypto assets with real money value.
**Simple:** Like an arcade where prize tickets can be sold for cash, so the prize desk must not print tickets faster than people redeem them.

### lazy minting
**Meaning:** Deferring the creation of an NFT on-chain until it is first bought or claimed. The creator signs a voucher off-chain, and the buyer's transaction mints the token and pays the gas.
**Usage:** "We use lazy minting so artists can list a thousand pieces without paying gas for ones that never sell."
**Related:** NFT (non-fungible token), EIP-712 (typed structured data signing), Minting (Token Mint), gas
**Plain:** Creating a digital collectible on the blockchain only when someone actually buys it, so the creator does not pay upfront fees.
**Simple:** A bakery shows a cake in the catalog and only bakes it when someone orders, with the buyer covering the oven cost.

### quadratic voting
**Meaning:** A voting scheme where casting n votes on one option costs n squared credits, so voters can express strong preferences but at rising cost. It limits domination by large holders compared with one-token-one-vote.
**Usage:** "Switch the grants round to quadratic voting so a single whale can't decide every allocation."
**Related:** Governance Token, Governance Power / Voting Power, Sybil Attack, DAO (decentralized autonomous organization)
**Plain:** A voting method where each extra vote for the same choice costs more than the last, so caring a lot is allowed but buying an election is hard.
**Simple:** One vote costs 1 coin, two votes cost 4, three cost 9, so piling votes on one choice quickly gets expensive.

### rebasing token (elastic supply token)
**Meaning:** A token whose balances change automatically, by adjusting total supply or a shares-to-balance ratio, to track yield or a price target. Integrating contracts that cache balances can lose or misreport funds.
**Usage:** "Wrap the rebasing token before depositing, because our pool snapshots balances and would miss the daily rebase."
**Related:** ERC-20 (Fungible Token), fee-on-transfer token (tax token), liquid staking, Wrapped Token (Token Representation)
**Plain:** A digital token where the amount in your wallet goes up or down by itself, without you sending or receiving anything.
**Simple:** Like a savings jar that refills itself with interest overnight, so yesterday's count no longer matches today's.

### WETH (Wrapped Ether)
**Meaning:** An ERC-20 token redeemable one-to-one for ETH through a simple deposit and withdraw contract. It exists because ETH itself does not follow ERC-20, so protocols use WETH to treat it like every other token.
**Usage:** "Wrap the ETH to WETH first, the pool only accepts ERC-20 tokens."
**Related:** wrapped token, ERC-20, native coin
**Plain:** Ether in a standard token form so that more apps can use it. You can always change it back.
**Simple:** Swapping cash for casino chips because the tables take only chips.

### ERC-165 (interface detection, supportsInterface)
**Meaning:** A standard function that lets a contract declare which interfaces it implements. Marketplaces and wallets call it to distinguish, for example, ERC-721 from ERC-1155 contracts, but the answer is only a claim.
**Usage:** "The marketplace doesn't recognise the collection because supportsInterface lacks the ERC-721 ID."
**Related:** ERC-721, ERC-1155, function selector
**Plain:** A standard question for contracts: "Do you support this feature?" The contract answers yes or no.
**Simple:** Asking at a hotel desk whether they have a pool before you unpack your swimsuit.

### ERC-6909 (minimal multi-token)
**Meaning:** A leaner multi-token interface than ERC-1155 that manages many token IDs in one contract without mandatory callbacks or batch functions. It saves gas and adds allowances per token ID; Uniswap v4 uses it for internal claims.
**Usage:** "Use ERC-6909 for the internal balances, we don't need ERC-1155 callbacks."
**Related:** ERC-1155, Uniswap v4 hooks, allowance
**Plain:** A simpler and cheaper way for one contract to manage many kinds of tokens.
**Simple:** One wallet with labelled pockets instead of a separate purse for every currency.

### ERC-8004 (trustless agents)
**Meaning:** A draft Ethereum standard that defines registries for the identity, reputation and validation of autonomous software agents. It helps agents discover and assess each other across organisations, but registration alone does not prove that an agent is trustworthy.
**Usage:** "Register the agent through ERC-8004 so other services can find its endpoints and feedback."
**Related:** x402, ERC-721, AI agent, attestation
**Plain:** A proposed public directory for software agents, with IDs, reviews and checks of their work.
**Simple:** A trade register with customer reviews: being listed does not make the plumber good.

### Governor contract (OpenZeppelin Governor, on-chain voting)
**Meaning:** A contract that runs on-chain governance: it accepts proposals, counts votes from token voting power, checks quorum and executes approved calls, often through a timelock. Badly chosen thresholds can block decisions or make takeover cheap.
**Usage:** "Set the Governor voting delay to two days so holders can delegate before the snapshot."
**Related:** governance proposal, timelock, DAO, voting power
**Plain:** A program that collects votes on a proposal and carries it out if enough people agree.
**Simple:** A ballot box that counts itself and then flips the switch the voters chose.

### vesting cliff
**Meaning:** The initial part of a vesting schedule during which nothing is released; at its end, a first portion unlocks at once and the rest usually follows gradually. Large cliffs ending together can create selling pressure.
**Usage:** "Team tokens have a one-year vesting cliff, then unlock monthly over three years."
**Related:** vesting, tokenomics, circulating supply
**Plain:** You must wait a set time before receiving anything. After that, the first part arrives in one go.
**Simple:** A new fruit tree gives nothing for a year, then a first basket and regular harvests.

### FDV (fully diluted valuation)
**Meaning:** A token's price multiplied by its total or maximum supply instead of the circulating supply. A large gap between FDV and market capitalisation shows that many tokens are still to be released.
**Usage:** "Market cap looks small, but the FDV is ten times higher because most tokens are locked."
**Related:** circulating supply, supply cap, vesting cliff, tokenomics
**Plain:** The value of all tokens if every one already existed on the market. It can be far higher than today's market value.
**Simple:** Pricing a whole cake by the one slice on display while nine more wait in the kitchen.

### wash trading
**Meaning:** Trading an asset with oneself or with colluding accounts to fake volume, demand or price history. On-chain metrics and reward programmes based on volume are easy targets, so analysts filter linked wallets.
**Usage:** "Exclude wash trading before you rank collections by volume."
**Related:** blockchain analytics, address clustering, NFT marketplace, Sybil attack
**Plain:** Someone buys from themselves again and again so that an item looks popular.
**Simple:** A busker's friends walking past in circles, dropping the same coin into the hat.

### BEP-20 and TRC-20
**Meaning:** Fungible token standards on BNB Smart Chain (BEP-20) and Tron (TRC-20) that closely follow the ERC-20 interface. The same asset on these chains is a different contract, and funds don't move between them by themselves.
**Usage:** "The user withdrew USDT as BEP-20 but the service only credits Ethereum deposits, check which network they picked."
**Related:** ERC-20 (Fungible Token), EVM-compatible chain (EVM chain), bridging, deposit address
**Plain:** These are the token rulebooks of two other blockchains, modeled on Ethereum's. A coin's network matters when you send it.
**Simple:** Two railway systems run similar trains, but a ticket and track from one won't take you onto the other.

### burn address (dead address)
**Meaning:** An address for which no one is believed to hold a private key, such as 0x000000000000000000000000000000000000dEaD. Tokens sent there are out of use for good, though some contracts still count them in total supply.
**Usage:** "They sent the LP tokens to the burn address, so that liquidity can't be pulled."
**Related:** burning (token burn), buyback and burn, circulating supply, Proof of Burn
**Plain:** It is an account nobody can open. Anything sent there stays there forever.
**Simple:** Dropping money into a mailbox that has no door: everyone can see it went in, and nobody can take it out.

### safeTransfer (SafeERC20)
**Meaning:** A helper in OpenZeppelin's SafeERC20 library that calls a token's transfer and reverts if the call fails or returns false, while accepting tokens that return nothing. It also exists for transferFrom.
**Usage:** "Use safeTransfer everywhere, some of these tokens don't return a bool."
**Related:** missing return value tokens (USDT quirk), ERC-20 (Fungible Token), OpenZeppelin Contracts, unchecked external call (unchecked return value)
**Plain:** It is a careful way to move tokens that notices failures, even with tokens that report results oddly.
**Simple:** A delivery check that accepts a signature or a silent nod, but raises the alarm at a clear "no".

### missing return value tokens (USDT quirk)
**Meaning:** Older tokens, USDT on Ethereum being the best known, whose transfer or approve returns no boolean although ERC-20 specifies one. Contracts that expect the value revert when decoding, so wrapper libraries are used.
**Usage:** "The integration reverts only with USDT, it's the missing return value again."
**Related:** safeTransfer (SafeERC20), ABI decoding (abi.decode), ERC-20 (Fungible Token), fee-on-transfer token (tax token)
**Plain:** Some popular tokens don't answer "done" after a payment, which confuses programs waiting for that answer.
**Simple:** A clerk who stamps your form but never says "done", while your script won't move on until hearing it.

### NFT collection
**Meaning:** A set of NFTs issued under one contract or, on some chains, one collection account, sharing a name and usually an art style or purpose. Marketplaces group listings, floor price and volume by collection.
**Usage:** "Filter by collection contract address, there are copycats with the same name."
**Related:** token ID (tokenId), floor price, generative NFT collection (PFP collection), ERC-721 (Non-Fungible Token)
**Plain:** An NFT is a unique digital item on a blockchain. A collection is a family of them released together.
**Simple:** A series of trading cards: each card is its own, but they all belong to the same set.

### token ID (tokenId)
**Meaning:** The number that identifies a specific token within an ERC-721 or ERC-1155 contract. The contract address plus token ID points to one asset, and in ERC-721 each ID has a single owner.
**Usage:** "Store the contract address together with the tokenId, the number alone isn't unique."
**Related:** ERC-721 (Non-Fungible Token), ERC-1155 (Semi-Fungible/Multi-Token), TokenURI (ERC-721 metadata pointer), NFT collection
**Plain:** It is the serial number of one digital item within its set.
**Simple:** Seat 14 exists in many theaters, so you need the theater and the seat number to know which chair is meant.

### NFT traits (attributes)
**Meaning:** Named properties listed in an NFT's metadata, such as background or headwear, that describe what sets an item apart. Marketplaces use them for filtering and rarity, and they are only as permanent as the metadata storage.
**Usage:** "The traits don't show up because the metadata uses the wrong field name for attributes."
**Related:** rarity (NFT rarity), NFT metadata, generative NFT collection (PFP collection), on-chain vs off-chain metadata (NFT metadata storage)
**Plain:** These are the listed features of a digital collectible, like hair color or hat.
**Simple:** A character card listing eye color, weapon and outfit, so you can search for all archers in green.

### NFT reveal
**Meaning:** The later step where placeholder metadata is replaced with each token's real image and traits. Teams delay it so buyers cannot pick rare items at mint, and the token-to-art assignment should be provably unmanipulated.
**Usage:** "Reveal is Friday, we'll swap the base URI once the random offset is on chain."
**Related:** TokenURI (ERC-721 metadata pointer), Chainlink VRF, rarity (NFT rarity), allowlist mint (presale mint)
**Plain:** Buyers first get a blank cover and find out later which artwork they actually received.
**Simple:** A sealed sticker pack: you pay first and see which stickers you got when it is opened.

### generative NFT collection (PFP collection)
**Meaning:** A collection whose images are assembled by a script from layered traits, producing many unique variations, often meant as profile pictures. Trait weights set how common each feature is.
**Usage:** "The generator needs a rule so the helmet and the long hair layers never combine."
**Related:** NFT traits (attributes), rarity (NFT rarity), NFT collection, NFT reveal
**Plain:** A program mixes hairstyles, clothes and backgrounds to make thousands of different avatars. PFP means profile picture.
**Simple:** A dress-up doll set where a computer puts together every outfit, and no two dolls look exactly alike.

### fractional NFT (fractionalization)
**Meaning:** Locking an NFT in a contract and issuing fungible tokens that represent shares of it, so several people can hold part of the value. Buyout rules decide how the original can be redeemed, and shares may be treated as securities.
**Usage:** "Fractionalizing it gives liquidity, but who can trigger the buyout?"
**Related:** ERC-20 (Fungible Token), ERC-721 (Non-Fungible Token), Security Token (Tokenized Security), vault (yield vault)
**Plain:** One unique digital item is split into many small shares that can be bought and sold.
**Simple:** Several friends co-own one painting, each holding a ticket for a slice of its sale price.

### open edition
**Meaning:** An NFT release with no fixed supply cap, where anyone can mint during a set window. The final count depends on demand, so scarcity comes only from the window closing.
**Usage:** "We're doing a 24-hour open edition, so the supply is whatever people mint."
**Related:** Minting (Token Mint), supply cap (max supply), lazy minting, NFT collection
**Plain:** Everyone who wants a copy can get one until the deadline, with no limit on how many are made.
**Simple:** A poster sold only on festival weekend: as many as people buy, then never again.

### token launch allocation (token distribution)
**Meaning:** The planned split of a token's supply among groups such as team, investors, treasury and community, with their lockups and vesting. It shapes who has voting power and when large amounts may reach the market.
**Usage:** "Look at the allocation, insiders hold over half and their cliff ends in spring."
**Related:** tokenomics, vesting, token unlock, airdrop (token airdrop)
**Plain:** It is the plan for who gets how much of a new coin and when they can use it.
**Simple:** Cutting a cake before the party: how big each group's slice is, and which slices stay in the fridge for later.

### token sink
**Meaning:** A mechanism that takes tokens out of circulation, permanently by burning or temporarily by locking or spending into a treasury. Projects and game economies use it to offset new issuance.
**Usage:** "Rewards mint faster than the crafting fee burns, we need a bigger token sink."
**Related:** burning (token burn), emissions, Inflationary vs Deflationary Token, GameFi (play-to-earn, P2E)
**Plain:** It is any use that removes coins from the market, so they don't just keep piling up.
**Simple:** A bathtub drain: if the tap keeps running and nothing drains, the water overflows.

### buyback and burn
**Meaning:** A policy where a protocol uses revenue or treasury funds to buy its own token on the market and destroy it, reducing supply. It does not guarantee a price rise, especially if new emissions outpace the burn.
**Usage:** "Governance is voting on a buyback and burn funded from swap fees."
**Related:** burn (token burn), DAO treasury, token sink, circulating supply
**Plain:** The project buys back some of its own coins and destroys them, so fewer remain.
**Simple:** A club buys back some of its own raffle tickets and tears them up, so each remaining ticket is a larger share.

### snapshot (token holder snapshot)
**Meaning:** A record of token balances or ownership as of a specific block, used to decide who may vote or claim an airdrop. Taking it at a past or unannounced block limits buying in just to qualify.
**Usage:** "The snapshot was taken at last week's block, buying now won't get you the airdrop."
**Related:** airdrop (token airdrop), Merkle airdrop (Merkle distributor), governance snapshot attack (flash governance), snapshot voting
**Plain:** It notes who owned what at one exact moment, and rewards or votes are based on that.
**Simple:** A teacher takes attendance at nine sharp: arriving later doesn't put you on that day's list.

### delegation (vote delegation)
**Meaning:** Assigning your token voting power to another address, which then votes with it while you keep the tokens. In some governor contracts, holders must delegate even to themselves before their balance counts.
**Usage:** "Delegate to yourself before the snapshot block or your tokens won't count."
**Related:** governance token, governance power / voting power, Governor contract (OpenZeppelin Governor, on-chain voting), governance quorum (proposal quorum)
**Plain:** You let someone else vote on your behalf without giving them your coins. You can change your choice later.
**Simple:** Asking a neighbor who follows local politics to vote for you at the residents' meeting, while your flat stays yours.

### governance quorum (proposal quorum)
**Meaning:** The minimum voting power that must take part, or vote in favor, depending on the protocol, for a proposal to be valid. A proposal with a majority still fails if the quorum is not reached.
**Usage:** "It had 90 percent yes but missed quorum, so we have to resubmit."
**Related:** governance proposal (on-chain proposal), Governor contract (OpenZeppelin Governor, on-chain voting), delegation (vote delegation), DAO (decentralized autonomous organization)
**Plain:** Enough votes must be cast, or the result doesn't count. This stops a handful of people deciding alone.
**Simple:** Three members can't repaint a whole clubhouse just because the other fifty stayed home.

### governance forum (temperature check)
**Meaning:** The off-chain place where a DAO discusses ideas before a formal vote. A temperature check is a quick, non-binding poll that shows whether a proposal has enough support to draft in detail.
**Usage:** "Post it on the forum and run a temperature check before spending gas on an on-chain proposal."
**Related:** governance proposal (on-chain proposal), snapshot voting, DAO (decentralized autonomous organization), governance quorum (proposal quorum)
**Plain:** Members talk an idea through and take an informal poll before holding the official vote.
**Simple:** Asking the group chat who'd be up for a trip before booking anything.

### mint authority and freeze authority (Solana)
**Meaning:** Keys recorded on a Solana token mint: the mint authority can create more supply, and the freeze authority can freeze holders' token accounts. Revoking an authority removes that power permanently.
**Usage:** "The mint authority isn't revoked, so they can print more supply whenever they like."
**Related:** SPL token (Solana Program Library token), Token-2022 (Token Extensions Program), associated token account (ATA), freeze function
**Plain:** These are special powers over a token: making more of it, or locking someone's holdings. Buyers check who still has them.
**Simple:** Whoever has the printing press can make more tickets, and whoever has the stamp can void yours.

### Metaplex
**Meaning:** A set of Solana programs and tools for digital assets, including token metadata, NFT standards such as Metaplex Core, compressed NFTs and minting utilities. Many Solana NFT apps build on it.
**Usage:** "The name and image come from the Metaplex metadata, not from the SPL mint itself."
**Related:** SPL token (Solana Program Library token), compressed NFT (cNFT, state compression), NFT metadata, Solana program (on-chain program)
**Plain:** It is a common toolkit on the Solana blockchain for creating digital collectibles and giving them names and pictures.
**Simple:** A standard label printer that a whole market uses, so every stall's items are described the same way.

### ERC-404 (hybrid token)
**Meaning:** An experimental, unofficial token design that links fungible balances with NFTs, minting or burning NFTs as holders cross whole-token amounts. It is not a finalized ERC and may behave unexpectedly in apps built for ERC-20 or ERC-721.
**Usage:** "Test that ERC-404 token in the pool first, transfers can mint NFTs and the gas gets ugly."
**Related:** ERC-20 (Fungible Token), ERC-721 (Non-Fungible Token), fractional NFT (fractionalization)
**Plain:** It is a token that acts partly like money and partly like a collectible. It is not an official standard.
**Simple:** Collect enough puzzle pieces and you get a picture. Give one piece away and the picture is gone.

### ERC-777
**Meaning:** A fungible token standard with operators and send and receive hooks that notify accounts during transfers. Those hooks hand control to external code, which enabled reentrancy attacks, so it is rarely chosen for new tokens.
**Usage:** "The pool assumed plain ERC-20 behavior, but this is ERC-777 and the hook can reenter."
**Related:** ERC-20 (Fungible Token), reentrancy attack, receive hook (onERC721Received), checks-effects-interactions (CEI)
**Plain:** An older kind of token that could run code while being moved. That convenience opened the door to theft.
**Simple:** A courier who lets the recipient place new orders mid-handover, before the sender has updated the records.

### POAP (Proof of Attendance Protocol)
**Meaning:** An NFT badge recording that someone took part in an event, named after the platform that popularized the idea and has since shut down. Claim links or codes controlled who got one, so a badge shows a claim rather than proving presence.
**Usage:** "Old conference POAPs can still gate the holder channel, but remember claim links got shared."
**Related:** NFT (non-fungible token), Soulbound Token (SBT / ERC-5192), allowlist mint (presale mint)
**Plain:** It is a digital souvenir showing you were at an event, like a collectible wristband.
**Simple:** A stamp in a hiking booklet from each summit hut, kept as a record of where you've been.
