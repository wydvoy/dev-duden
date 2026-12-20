### Reentrancy Attack
**Meaning:** A vulnerability where a malicious contract recursively calls back into the victim contract before state updates complete, allowing it to drain funds by exploiting checks-effects-interactions ordering flaws.
**Usage:** "The attacker used a reentrancy fallback to withdraw Ether multiple times before the balance was updated."
**Related:** Checks-effects-interactions, reentrancy guard, snapshot, proxy
**Plain:** A contract that sends money before updating its records can be called back mid-payment, letting the caller withdraw repeatedly against the same balance. Updating records before paying out is the standard defense.
**Simple:** A clerk pays you before crossing off your balance. You ask again mid-payment, so the clerk pays again from the same balance.

### Oracle Manipulation
**Meaning:** An attack that feeds false or inflated price data into a protocol's oracle, allowing attackers to exploit pricing logic and drain funds from affected contracts.
**Usage:** "The attacker manipulated the Chainlink price feed via a flash loan to liquidate undercollateralized positions."
**Related:** Price feed, Chainlink, manipulator, validation
**Plain:** An oracle is a service that feeds outside data, like prices, to a blockchain app. Oracle manipulation means supplying false prices so the app's rules, such as loans, release money wrongly.
**Simple:** A lending app trusts one price report. Someone pushes that report to show a coin as worth more, so the app lends too much against it.

### Price Manipulation
**Meaning:** Artificially inflating or deflating an asset's market price through coordinated trading (e.g., whale swaps, wash trading) to trigger protocol actions like liquidations or liquidations.
**Usage:** "The attacker used a series of large swaps to skew the oracle price and trigger forced collateral liquidations."
**Related:** Oracle, price feed, whale, arbitrage
**Plain:** Price manipulation is pushing an asset's price up or down with large or deceptive trades. A protocol relying on that price may wrongly trigger liquidations, which are forced sales of loan collateral.
**Simple:** A trader dumps a huge amount of a coin, so its price drops. A lending app reads the low price and sells a borrower's pledged coins.

### Signature Replay
**Meaning:** The reuse of a valid on-chain signature from a prior transaction, allowing an attacker to replay it and execute unintended actions if the protocol lacks nonce or replay protection.
**Usage:** "The replay attack used an old signed message to authorize a token transfer to the attacker's address."
**Related:** Nonce, replay protection, ECDSA, signature
**Plain:** Signature replay means reusing a valid signed approval a second time. It works only when the system doesn't mark each signature as used, for example with a one-time number called a nonce.
**Simple:** You sign a note approving a 1-token payment. The system never marks it used, so someone resubmits it, and another token leaves your account.

### Governance Attack
**Meaning:** An exploit targeting on-chain voting or decision-making systems, such as quorum manipulation, vote buying, or proposal flooding, to alter protocol parameters or upgrade logic maliciously.
**Usage:** "The governance attack passed a malicious proposal by bribing enough voters to meet the quorum threshold."
**Related:** Vote, quorum, proposal, DAO
**Plain:** A governance attack exploits a blockchain project's voting system, for example by buying votes or flooding proposals, to pass changes that harm the project or benefit the attacker.
**Simple:** A club votes on its rules. Someone pays enough members to vote yes, and a harmful rule passes.

### Bridge Exploit
**Meaning:** An attack on cross-chain asset transfer protocols that leverages bugs in lock/mint or burn/release mechanisms to drain assets from one chain to another.
**Usage:** "The bridge exploit drained $100M by manipulating the proof verification logic on the destination chain."
**Related:** Lock-mint, two-way peg, proof verification, chain
**Plain:** A bridge exploit abuses a bug in how a bridge locks, mints, burns, or releases tokens between chains. The attacker can withdraw assets that were never properly deposited.
**Simple:** A bridge holds locked coins and gives out matching ones. A bug lets a thief claim matching coins without locking any, so the vault drains.

### Static Analysis for Contracts
**Meaning:** Automated tools and techniques that examine Solidity/EVM bytecode without executing it, identifying vulnerabilities like reentrancy, overflow, and unauthorized access patterns before deployment.
**Usage:** "The CI pipeline runs static analysis to catch reentrancy risks before the contract goes live."
**Related:** Vulnerability detection, Solidity, bytecode, scanning
**Plain:** Static analysis uses automated tools to read a smart contract's code without running it. The tools flag likely weaknesses, such as an unsafe order of steps or missing permission checks, before launch.
**Simple:** Before a game launches, a tool reads its code without playing it. It flags a spot where players could cheat, so developers fix it first.

### Access Control Vulnerability
**Meaning:** A flaw where privileged functions lack proper authorization checks, allowing unauthorized users to execute admin actions like minting tokens or withdrawing funds.
**Usage:** "The missing onlyOwner check let anyone call withdrawFunds and drain the treasury."
**Related:** OnlyOwner, authorization, privilege escalation
**Plain:** An access control vulnerability is a missing permission check on a powerful action, such as withdrawing funds or creating tokens. Without it, any user can perform actions meant only for admins.
**Simple:** A game chest should open only for its owner, but its button has no check. A stranger clicks it and takes all the coins.

### Integer Overflow/Underflow
**Meaning:** Arithmetic errors where calculations exceed the maximum value for a data type (overflow) or go below zero (underflow), historically mitigated by Solidity 0.8+ checked arithmetic.
**Usage:** "Pre-0.8 contracts needed SafeMath to prevent silent integer overflow wrapping balances."
**Related:** SafeMath, Solidity 0.8, checked arithmetic
**Plain:** When numbers in a program get too big or too small for their storage space, they wrap around to incorrect values, causing errors. Newer versions of Solidity prevent this by checking calculations.
**Simple:** Your game's score counter hits 999, then adds 1. Instead of showing 1000, it goes back to 0, making it seem like you lost points.

### Front-Running / Sandwich (Security View)
**Meaning:** Exploiting pending transactions visible in the mempool to profit at user expense, treated as a security/economic attack vector in DeFi applications.
**Usage:** "MEV bots front-run large DEX orders by monitoring the public mempool."
**Related:** MEV, mempool, ordering
**Plain:** Front-running means spotting a user's pending transaction in the public waiting area (the mempool) and submitting your own first to profit. A sandwich places one trade before and one after the user's, worsening their price.
**Simple:** A bot sees your buy order waiting, buys first so the price rises, you pay more, and the bot then sells for profit.

### Denial of Service (DoS) in Contracts
**Meaning:** Attacks making contracts unusable, e.g., gas griefing via unbounded loops, reverting fallbacks, or blocking withdrawals through malicious token interactions.
**Usage:** "The DoS attack planted an array that made the distribution loop exceed block gas limits."
**Related:** Gas griefing, unbounded loop, fallback
**Plain:** A denial-of-service attack makes a contract unusable for others. For example, a list that grows too large can make a function exceed the block's gas (computing fee) limit, so it always fails.
**Simple:** A payout program must pay everyone on a list. An attacker adds many entries, so the job costs more than a block allows and always fails.

### Flash Loan Attack
**Meaning:** Using uncollateralized flash loans to temporarily manipulate prices or governance in a single transaction, then repaying the loan after extracting profit.
**Usage:** "The flash loan attack inflated the oracle price, drained lending pools, and repaid within one block."
**Related:** Flash loan, oracle manipulation, price manipulation
**Plain:** A flash loan attack borrows funds with no collateral and repays them within one transaction. In between, the attacker uses the borrowed money to sway prices or votes and keep the profit.
**Simple:** A trader borrows a huge sum and must repay it within a single step. In between, they swing a shop's price board, profit, then repay.

### Rug Pull (Liquidity Pull)
**Meaning:** A scam where developers withdraw liquidity from a DEX pool, causing token price to crash to zero and trapping holders unable to sell.
**Usage:** "The rug pull drained $5M in minutes when the team removed all ETH from the liquidity pool."
**Related:** Liquidity removal, exit scam, honeypot
**Plain:** Developers pull the money out of a token's trading pool, the shared pot that buyers and sellers trade against. With nothing left to trade against, the token's price collapses and holders can't sell.
**Simple:** A school swap table has a shared pile of snacks. The organizer takes the whole pile, so your leftover tokens can't be swapped for anything.

### Honeypot Token
**Meaning:** A malicious token contract that allows buying but prevents selling (or imposes impossible conditions), trapping victims' funds while creators extract value.
**Usage:** "The honeypot let users buy the token but reverted every sell attempt."
**Related:** Sell restriction, trap, scam
**Plain:** A fake cryptocurrency contract lets people buy tokens but stops them from selling. The creators keep the money while users can't get theirs out.
**Simple:** You buy a game coin, but when you try to sell it, the game says 'no sale' and keeps your coin.

### Phishing / Address Poisoning
**Meaning:** Deceptive tactics tricking users into signing malicious transactions or sending funds to attacker-controlled addresses mimicking legitimate ones.
**Usage:** "Address poisoning sent look-alike addresses to trick users into copying the wrong one."
**Related:** Wallet drainer, signature phishing
**Plain:** Scams that trick users into sending money to an attacker's address or signing a harmful transaction. In address poisoning, the attacker plants a look-alike address in a user's history, hoping it gets copied by mistake.
**Simple:** A stranger sends a tiny payment from a look-alike of your friend's address. You copy it from history to pay your friend; the stranger gets it.

### Wallet Drain / Signature Drain (Permit Phishing)
**Meaning:** Tricks users into signing malicious permits/approvals (e.g., unlimited ERC-20 approvals, NFT approvals) granting attackers control over wallet assets.
**Usage:** "The phishing site tricked users into signing an unlimited permit, draining their wallets."
**Related:** Permit, approval, phishing, unlimited allowance
**Plain:** A phishing attack tricks users into approving actions that let attackers take control of their cryptocurrency wallet funds.
**Simple:** A fake website asks you to sign a permission, then takes all your crypto coins.

### Permit (ERC-2612) Abuse
**Meaning:** Exploiting gasless signed approvals (permits) by tricking users into signing malicious permits that authorize token transfers without on-chain transactions.
**Usage:** "Permit phishing stole funds via a single off-chain signature authorizing transfers."
**Related:** ERC-2612, signature, approval
**Plain:** Permits let users approve token spending by signing a message instead of sending a paid blockchain transaction. In this abuse, a scammer tricks someone into signing one, then uses it to move their tokens.
**Simple:** A fake site asks you to sign a note saying 'this person may spend my coins.' The scammer then uses your note to take them.

### Approval Phishing
**Meaning:** A social engineering attack presenting a fake transaction that looks benign but actually grants token approvals to an attacker contract.
**Usage:** "Approval phishing sites mimic DEX interfaces to harvest unlimited token allowances."
**Related:** Wallet drainer, permit, spoofing
**Plain:** A scam tricks users into approving a fake transaction that lets attackers take their tokens. The user thinks they're making a harmless trade, but their tokens are given away.
**Simple:** You click a link that looks like a game store. It asks to approve a trade, then steals your coins without you noticing.

### MEV / Sandwich (Security Context)
**Meaning:** From a security perspective, MEV extraction harms users through unfair ordering, considered an economic security issue for DeFi protocols.
**Usage:** "Integrating private transaction submission mitigated sandwich MEV for traders."
**Related:** MEV, Flashbots, private mempool
**Plain:** MEV is profit made by choosing the order of transactions. In a sandwich, someone places their trades just before and after yours, so you get a worse price; private transaction submission helps hide your trade.
**Simple:** A card's price rises with each purchase. Someone cuts ahead of you and buys, so you pay more, then they sell right after you.

### Delegatecall Storage Collision
**Meaning:** A bug where delegatecall executes implementation code that overwrites the proxy's storage slots due to misaligned layouts, corrupting state or enabling hijack.
**Usage:** "The initializer overwrote the admin slot via delegatecall storage collision."
**Related:** Delegatecall, proxy, storage layout
**Plain:** A proxy contract borrows another contract's code to run on its own saved data. If the two lay out that data differently, the code overwrites the wrong items, such as the admin, breaking the contract or allowing takeover.
**Simple:** A clerk fills your form using a helper's instructions. The helper expects different boxes, so it overwrites the 'manager' box with the wrong name.

### Uninitialized Proxy / Implementation
**Meaning:** An upgradeable proxy or implementation left without initialized state, allowing attackers to call initialize and seize ownership/admin rights.
**Usage:** "The uninitialized implementation allowed anyone to become owner and self-destruct it."
**Related:** Initializer, proxy, takeover
**Plain:** An upgradeable contract is deployed without running its one-time setup step. Because no owner is set yet, anyone can run that setup themselves and become the owner or admin.
**Simple:** A new club has no president until someone signs the setup sheet. Nobody did, so the first stranger to sign becomes president.

### Self-Destruct (Now Limited)
**Meaning:** An opcode destroying a contract and sending funds to a beneficiary, restricted post-Cancun (EIP-6780) to same-transaction creation cases, historically abused to force-feed Ether.
**Usage:** "Force-feeding via self-destruct bypassed receive checks to fund contracts unwillingly."
**Related:** SELFDESTRUCT, EIP-6780, force send
**Plain:** SELFDESTRUCT is an instruction that sends a contract's Ether to a chosen address. Since EIP-6780, it only deletes the contract if run in the same transaction that created it, but the Ether transfer still happens.
**Simple:** A shop owner can push the till money onto a neighbor, who can't refuse it. Now the shop only disappears if it opened that same day.

### Force Send (Ether Forced Transfer)
**Meaning:** Sending Ether to a contract without calling its receive/fallback, via self-destruct or miner/validator manipulation, breaking balance assumptions.
**Usage:** "Force sending ETH broke the contract's balance accounting invariants."
**Related:** Self-destruct, miner manipulation
**Plain:** Sending Ether to a contract without using its usual methods, like through self-destruct or miner actions, messes up its balance tracking.
**Simple:** You send ETH to a robot without asking it first, and it gets confused about how much money it has.

### Reorg Attack / Double-Spend (Security)
**Meaning:** Rewriting recent chain history to reverse payments, exploiting probabilistic finality on PoW chains or shallow confirmations.
**Usage:** "Exchanges demand 12 confirmations to prevent reorg double-spend attacks."
**Related:** Reorg, finality, confirmation
**Plain:** A hacker changes recent blockchain records to undo a payment, exploiting the chance that a transaction might not be fully confirmed yet.
**Simple:** You send money, but a hacker changes the blockchain to take it back before it's fully locked in.

### Dust Attack / Address Poisoning (second sense)
**Meaning:** Sending tiny amounts to many addresses to de-anonymize holders by linking addresses via dust patterns (privacy attack).
**Usage:** "Dust attacks tagged wallets to trace exchange withdrawal clusters."
**Related:** Privacy, UTXO, clustering
**Plain:** An attacker sends tiny amounts of cryptocurrency to many addresses, then watches how the dust moves. When it is spent together with other funds, the attacker can link those addresses and guess they share an owner.
**Simple:** A stranger slips a marked penny into many purses. When someone pays with that penny plus other coins, the stranger sees those coins share an owner.

### Sybil in Oracles / Validator Sets
**Meaning:** Creating fake oracle nodes or validators to skew data feeds or consensus votes, undermining decentralized oracle networks.
**Usage:** "Sybil resistance via staking prevents fake oracle nodes from skewing price feeds."
**Related:** Oracle network, validator set, staking
**Plain:** A person creates many fake nodes to control data or votes in a decentralized network, making the system unreliable.
**Simple:** You make 100 fake robot helpers to vote for your favorite candy, tricking the class into thinking it's the most popular.

### Key Compromise / Private Key Leak
**Meaning:** Exposure of a private key through malware, phishing, or insecure storage, giving attackers full control of associated funds.
**Usage:** "A compromised key drained the hot wallet within minutes of the leak."
**Related:** Private key, theft, hardware wallet
**Plain:** A private key is stolen by hackers through tricks or weak security, letting them take control of digital money stored with that key.
**Simple:** Someone gets your secret code by clicking a fake link. They then take all the money from your online wallet.

### Supply Chain Attack (Contract Libraries)
**Meaning:** Compromising widely-used libraries, compiler toolchains, or dependencies to inject backdoors into deployed contracts.
**Usage:** "The compromised npm package injected malicious code into the deployment scripts."
**Related:** Dependency, library, trojan
**Plain:** Attackers tamper with common tools or code libraries that developers rely on to build smart contracts. Hidden backdoors then get copied into the contracts built with them.
**Simple:** A bakery's trusted flour supplier is secretly tampered with. Cakes baked with that flour carry the hidden contamination, though the baker followed the recipe.

### Compiler Bug / Solidity Bug
**Meaning:** Vulnerabilities arising from Solidity compiler bugs (optimizer, ABI encoder) producing incorrect bytecode despite correct source code.
**Usage:** "The optimizer bug silently miscompiled the vault's withdraw logic."
**Related:** Solidity, optimizer, bytecode
**Plain:** A compiler is the tool that translates written code into the instructions the blockchain runs. A bug in it can produce faulty instructions, so a contract misbehaves even though its source code was correct.
**Simple:** You write a correct recipe, but the translator drops a step. The cook follows the translation, so the dish comes out wrong.

### Selector / Signature Malleability (ECDSA)
**Meaning:** ECDSA signatures can be altered to produce alternative valid signatures for the same message, enabling replay if protocols don't deduplicate.
**Usage:** "Signature malleability let attackers create variant signatures bypassing replay checks."
**Related:** ECDSA, replay, s-value
**Plain:** With ECDSA, a common digital signature method, someone can alter a valid signature into a different-looking one that still verifies for the same message. If a system blocks reuse by remembering exact signatures, the altered copy gets through.
**Simple:** A club logs each used ticket's number. Someone alters the number, but the ticket still scans as valid, so the club lets it in again.

### Low-S / High-S Malleability
**Meaning:** ECDSA signature malleability where given (r,s) also (r, n-s) valid, requiring low-s normalization to prevent duplicate signature attacks.
**Usage:** "Enforcing low-s signatures prevents malleable transaction variants."
**Related:** ECDSA, malleability, canonical signatures
**Plain:** Each valid signature made with ECDSA, a common digital signature method, has a twin with a mirrored second number that also verifies. Requiring the smaller one, called low-s, leaves one accepted form, so altered duplicates are rejected.
**Simple:** Two mirror-image stamps both prove a form is real. The office accepts only the left-leaning one, so a mirrored copy gets turned away.

### Hybrid / Cross-Chain Replay
**Meaning:** Replaying signed messages across chains (e.g., same signature valid on Ethereum and a fork) lacking chain ID/domain separation.
**Usage:** "Missing chain IDs allowed replaying Ethereum signatures on BSC."
**Related:** Chain ID, EIP-712 domain, replay
**Plain:** A signed message can be reused on a second blockchain if it doesn't include which chain it is meant for. Someone can copy the signature there and repeat the action without new approval.
**Simple:** You sign a check that doesn't name a bank. A stranger cashes it at a second bank with a matching account, so you pay twice.

### Front-End Compromise / DNS Hijack
**Meaning:** Attackers compromising a protocol's web frontend (DNS, hosting, CDN) to redirect users to malicious contracts or phishing pages.
**Usage:** "DNS hijack redirected DEX users to a fake site draining approvals."
**Related:** Phishing, DNS, frontend security
**Plain:** Hackers take control of a website's front-end parts, like DNS or hosting, to trick users into going to fake sites that steal their information or funds.
**Simple:** Someone changes the website's address book so when you type in the real site, you go to a fake one that steals your login details.

### Governance Snapshot Attack (Flash Governance)
**Meaning:** Temporarily borrowing tokens (flash loan) to vote on governance proposals, bypassing holding-period requirements.
**Usage:** "Flash-loaned governance tokens passed a malicious proposal in one block."
**Related:** Flash loan, governance, snapshot
**Plain:** A hacker borrows tokens for a short time to vote on a blockchain decision, avoiding the usual waiting period needed to hold tokens.
**Simple:** Someone borrows coins for a moment to vote on a rule change, then returns them before others notice.

### Vote Buying / Bribe Markets
**Meaning:** Markets paying voters to direct votes (e.g., Curve bribe markets) potentially distorting governance toward rent extraction.
**Usage:** "Bribe markets paid voters to direct emissions toward specific pools."
**Related:** Governance, bribes, Curve wars
**Plain:** In some online voting systems, people can pay others to vote a certain way, which might make decisions favor those who pay instead of what's best for everyone.
**Simple:** A group offers money to voters to choose their project. The voters pick the paid option, even if it's not the best for everyone.

### Timelock Bypass / Upgrade Hijack
**Meaning:** Circumventing timelock delays or seizing upgrade authority to deploy malicious logic without community review period.
**Usage:** "The attacker bypassed the timelock by exploiting the guardian multisig."
**Related:** Timelock, upgrade, admin
**Plain:** A timelock forces a delay before contract changes take effect, so users can review them. An attacker who skips the delay or seizes upgrade power can slip in harmful code with no warning.
**Simple:** A club posts rule changes first so members can object. A sneaky officer skips the posting and changes a rule instantly, so nobody can object.

### Pause / Circuit Breaker Abuse
**Meaning:** Malicious or compromised pausers freezing contracts indefinitely, or attackers triggering emergency pauses to trap funds.
**Usage:** "A compromised pauser key froze withdrawals for three days."
**Related:** Pausable, emergency, admin key
**Plain:** A person with control over a pause function can stop a contract forever, or an attacker can use an emergency pause to lock money inside.
**Simple:** Someone with a special key stops a money box, trapping cash inside so no one can take it out.

### Centralization Risk (Admin Key)
**Meaning:** Risk from privileged keys (owner, upgrader, minter) that can alter contracts unilaterally, a security audit focal point.
**Usage:** "Auditors flagged the single EOA owner key as a centralization honeypot."
**Related:** Admin key, multisig, timelock
**Plain:** A single key can change a blockchain app's rules without others' approval, making it vulnerable if that key is lost or stolen.
**Simple:** The app's owner has a secret code that lets them change the game's rules, which is risky if someone steals that code.

### Formal Verification (Contracts)
**Meaning:** Mathematical proof techniques verifying contract properties (invariants, absence of reentrancy) across all executions, beyond testing.
**Usage:** "Formal verification proved the vault invariant never allows over-withdrawal."
**Related:** Fuzzing, invariants, proof
**Plain:** Formal verification uses mathematical proof to show a contract's rules hold in every possible case, not just tested ones. For example, it can prove no one withdraws more than their balance.
**Simple:** Instead of testing a few withdrawals, you prove from a piggy bank's design that no deposit-and-withdraw sequence pays out more than it holds.

### Fuzzing (Contract Fuzzing)
**Meaning:** Automated testing feeding random/adversarial inputs to contracts to discover crashes, invariant violations, and edge-case bugs.
**Usage:** "Fuzzing found the rounding error causing share-price manipulation."
**Related:** Property testing, invariants, Echidna
**Plain:** A tool feeds many random or unusual inputs into a smart contract to find hidden problems. It looks for crashes, broken rules, or edge cases that normal testing might miss.
**Simple:** A tester types thousands of random and odd amounts into a money app. One huge amount crashes it, revealing a bug to fix.

### Audit Terms: Critical/High/Medium/Low/Info
**Meaning:** Severity classifications in security audits ranking findings from fund-draining critical issues to informational gas/style suggestions.
**Usage:** "The audit flagged two critical findings: unprotected initializer and reentrancy."
**Related:** Audit report, severity, remediation
**Plain:** Security audits label each finding by seriousness: critical, high, medium, low, or info. Critical issues can drain funds, while info notes are only suggestions, such as style or gas savings.
**Simple:** A reviewer inspects an app. A bug that could empty accounts gets marked 'critical', a minor glitch 'low', and a naming tip 'info'.

### Bug Bounty (Smart Contract)
**Meaning:** Programs paying researchers for responsible vulnerability disclosure, with payouts scaling by severity and amounts at risk.
**Usage:** "The $500K bug bounty encouraged white-hat reporting of the bridge flaw."
**Related:** Responsible disclosure, Immunefi
**Plain:** A program pays people to find and report security issues in smart contracts, with bigger rewards for more serious problems.
**Simple:** A game offers cash for finding hidden flaws in its code, paying more if the flaw could let players steal others' coins.

### White-Hat Rescue / Grey-Hat Intervention
**Meaning:** Ethical hackers exploiting vulnerabilities to rescue funds or demonstrate risk, then returning funds minus a bounty.
**Usage:** "The white-hat rescued funds via the same bug before black-hats discovered it."
**Related:** Responsible disclosure, rescue
**Plain:** An ethical hacker uses a flaw to move at-risk funds to safety before criminals can take them, then returns the funds to their owners, keeping only a bounty.
**Simple:** A neighbor finds your shed unlocked, moves your bikes inside before thieves come, then hands them back and keeps a small reward.

### Slither / Static Analyzers
**Meaning:** Popular static analysis tools (Slither, Mythril, Aderyn) scanning Solidity for known vulnerability patterns and anti-patterns.
**Usage:** "Slither flagged the unchecked external call and shadowing warnings pre-audit."
**Related:** Static analysis, Mythril, detectors
**Plain:** Static analyzers scan smart contracts for known security issues and bad practices before they are used. They look for patterns that could cause problems, like unsafe code or hidden risks.
**Simple:** Before launching a game, a tool checks the code for mistakes like a door that can't be locked, which might let players cheat.

### Mythril / Symbolic Execution
**Meaning:** Symbolic execution tools exploring contract paths with symbolic inputs to find exploits, bugs, and assertion failures automatically.
**Usage:** "Mythril's symbolic execution discovered the integer overflow path."
**Related:** Symbolic execution, fuzzing, analysis
**Plain:** A tool runs a smart contract's code with placeholder values instead of real ones, exploring its possible paths to find problems like overflows or failed checks automatically.
**Simple:** Checking a recipe, you write 'X cups' for the sugar and follow each 'if' step, spotting which values of X ruin the dish.

### Invariant Testing
**Meaning:** Property-based tests asserting system-wide invariants (solvency, conservation) hold under random sequences of actions.
**Usage:** "Invariant tests ensure total shares never exceed total assets."
**Related:** Fuzzing, property tests, Echidna, Foundry
**Plain:** Invariant testing runs many random sequences of actions and checks after each one that key rules, like total shares never exceeding total assets, still hold.
**Simple:** A tester randomly adds and removes coins from a piggy bank thousands of times, checking after each step that the count never goes below zero.