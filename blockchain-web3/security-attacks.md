### Reentrancy Attack
**Meaning:** A vulnerability where a malicious contract recursively calls back into the victim contract before state updates complete, allowing it to drain funds by exploiting checks-effects-interactions ordering flaws.
**Usage:** "The attacker used a reentrancy fallback to withdraw Ether multiple times before the balance was updated."
**Related:** Checks-effects-interactions, reentrancy guard, snapshot, proxy

### Oracle Manipulation
**Meaning:** An attack that feeds false or inflated price data into a protocol's oracle, allowing attackers to exploit pricing logic and drain funds from affected contracts.
**Usage:** "The attacker manipulated the Chainlink price feed via a flash loan to liquidate undercollateralized positions."
**Related:** Price feed, data feed, Chainlink, manipulator, validation

### Price Manipulation
**Meaning:** Artificially inflating or deflating an asset's market price through coordinated trading (e.g., whale swaps, wash trading) to trigger protocol actions like liquidations or liquidations.
**Usage:** "The attacker used a series of large swaps to skew the oracle price and trigger forced collateral liquidations."
**Related:** Oracle, price feed, market impact, whale, arbitrage

### Signature Replay
**Meaning:** The reuse of a valid on-chain signature from a prior transaction, allowing an attacker to replay it and execute unintended actions if the protocol lacks nonce or replay protection.
**Usage:** "The replay attack used an old signed message to authorize a token transfer to the attacker's address."
**Related:** Nonce, replay protection, ECDSA, signature, authorization

### Governance Attack
**Meaning:** An exploit targeting on-chain voting or decision-making systems, such as quorum manipulation, vote buying, or proposal flooding, to alter protocol parameters or upgrade logic maliciously.
**Usage:** "The governance attack passed a malicious proposal by bribing enough voters to meet the quorum threshold."
**Related:** Vote, quorum, proposal, DAO, voting power

### Bridge Exploit
**Meaning:** An attack on cross-chain asset transfer protocols that leverages bugs in lock/mint or burn/release mechanisms to drain assets from one chain to another.
**Usage:** "The bridge exploit drained $100M by manipulating the proof verification logic on the destination chain."
**Related:** Lock-mint, two-way peg, proof verification, liquidity, chain

### Static Analysis for Contracts
**Meaning:** Automated tools and techniques that examine Solidity/EVM bytecode without executing it, identifying vulnerabilities like reentrancy, overflow, and unauthorized access patterns before deployment.
**Usage:** "The CI pipeline runs static analysis to catch reentrancy risks before the contract goes live."
**Related:** Vulnerability detection, Solidity, bytecode, scanning, CI/CD

### Access Control Vulnerability
**Meaning:** A flaw where privileged functions lack proper authorization checks, allowing unauthorized users to execute admin actions like minting tokens or withdrawing funds.
**Usage:** "The missing onlyOwner check let anyone call withdrawFunds and drain the treasury."
**Related:** OnlyOwner, authorization, privilege escalation

### Integer Overflow/Underflow
**Meaning:** Arithmetic errors where calculations exceed the maximum value for a data type (overflow) or go below zero (underflow), historically mitigated by Solidity 0.8+ checked arithmetic.
**Usage:** "Pre-0.8 contracts needed SafeMath to prevent silent integer overflow wrapping balances."
**Related:** SafeMath, Solidity 0.8, checked arithmetic

### Front-Running / Sandwich (Security View)
**Meaning:** Exploiting pending transactions visible in the mempool to profit at user expense, treated as a security/economic attack vector in DeFi applications.
**Usage:** "MEV bots front-run large DEX orders by monitoring the public mempool."
**Related:** MEV, mempool, ordering

### Denial of Service (DoS) in Contracts
**Meaning:** Attacks making contracts unusable, e.g., gas griefing via unbounded loops, reverting fallbacks, or blocking withdrawals through malicious token interactions.
**Usage:** "The DoS attack planted an array that made the distribution loop exceed block gas limits."
**Related:** Gas griefing, unbounded loop, fallback

### Flash Loan Attack
**Meaning:** Using uncollateralized flash loans to temporarily manipulate prices or governance in a single transaction, then repaying the loan after extracting profit.
**Usage:** "The flash loan attack inflated the oracle price, drained lending pools, and repaid within one block."
**Related:** Flash loan, oracle manipulation, price manipulation

### Rug Pull (Liquidity Pull)
**Meaning:** A scam where developers withdraw liquidity from a DEX pool, causing token price to crash to zero and trapping holders unable to sell.
**Usage:** "The rug pull drained $5M in minutes when the team removed all ETH from the liquidity pool."
**Related:** Liquidity removal, exit scam, honeypot

### Honeypot Token
**Meaning:** A malicious token contract that allows buying but prevents selling (or imposes impossible conditions), trapping victims' funds while creators extract value.
**Usage:** "The honeypot let users buy the token but reverted every sell attempt."
**Related:** Sell restriction, trap, scam

### Phishing / Address Poisoning
**Meaning:** Deceptive tactics tricking users into signing malicious transactions or sending funds to attacker-controlled addresses mimicking legitimate ones.
**Usage:** "Address poisoning sent look-alike addresses to trick users into copying the wrong one."
**Related:** Wallet drainer, signature phishing

### Wallet Drain / Signature Drain (Permit Phishing)
**Meaning:** Tricks users into signing malicious permits/approvals (e.g., unlimited ERC-20 approvals, NFT approvals) granting attackers control over wallet assets.
**Usage:** "The phishing site tricked users into signing an unlimited permit, draining their wallets."
**Related:** Permit, approval, phishing, unlimited allowance

### Permit (ERC-2612) Abuse
**Meaning:** Exploiting gasless signed approvals (permits) by tricking users into signing malicious permits that authorize token transfers without on-chain transactions.
**Usage:** "Permit phishing stole funds via a single off-chain signature authorizing transfers."
**Related:** ERC-2612, signature, approval

### Approval Phishing
**Meaning:** A social engineering attack presenting a fake transaction that looks benign but actually grants token approvals to an attacker contract.
**Usage:** "Approval phishing sites mimic DEX interfaces to harvest unlimited token allowances."
**Related:** Wallet drainer, permit, spoofing

### MEV / Sandwich (Security Context)
**Meaning:** From a security perspective, MEV extraction harms users through unfair ordering, considered an economic security issue for DeFi protocols.
**Usage:** "Integrating private transaction submission mitigated sandwich MEV for traders."
**Related:** MEV, Flashbots, private mempool

### Delegatecall Storage Collision
**Meaning:** A bug where delegatecall executes implementation code that overwrites the proxy's storage slots due to misaligned layouts, corrupting state or enabling hijack.
**Usage:** "The initializer overwrote the admin slot via delegatecall storage collision."
**Related:** Delegatecall, proxy, storage layout

### Uninitialized Proxy / Implementation
**Meaning:** An upgradeable proxy or implementation left without initialized state, allowing attackers to call initialize and seize ownership/admin rights.
**Usage:** "The uninitialized implementation allowed anyone to become owner and self-destruct it."
**Related:** Initializer, proxy, takeover

### Self-Destruct (Now Limited)
**Meaning:** An opcode destroying a contract and sending funds to a beneficiary, restricted post-Cancun (EIP-6780) to same-transaction creation cases, historically abused to force-feed Ether.
**Usage:** "Force-feeding via self-destruct bypassed receive checks to fund contracts unwillingly."
**Related:** SELFDESTRUCT, EIP-6780, force send

### Force Send (Ether Forced Transfer)
**Meaning:** Sending Ether to a contract without calling its receive/fallback, via self-destruct or miner/validator manipulation, breaking balance assumptions.
**Usage:** "Force sending ETH broke the contract's balance accounting invariants."
**Related:** Self-destruct, miner manipulation

### Reorg Attack / Double-Spend (Security)
**Meaning:** Rewriting recent chain history to reverse payments, exploiting probabilistic finality on PoW chains or shallow confirmations.
**Usage:** "Exchanges demand 12 confirmations to prevent reorg double-spend attacks."
**Related:** Reorg, finality, confirmation

### Dust Attack / Address Poisoning (second sense)
**Meaning:** Sending tiny amounts to many addresses to de-anonymize holders by linking addresses via dust patterns (privacy attack).
**Usage:** "Dust attacks tagged wallets to trace exchange withdrawal clusters."
**Related:** Privacy, UTXO, clustering

### Sybil in Oracles / Validator Sets
**Meaning:** Creating fake oracle nodes or validators to skew data feeds or consensus votes, undermining decentralized oracle networks.
**Usage:** "Sybil resistance via staking prevents fake oracle nodes from skewing price feeds."
**Related:** Oracle network, validator set, staking

### Key Compromise / Private Key Leak
**Meaning:** Exposure of a private key through malware, phishing, or insecure storage, giving attackers full control of associated funds.
**Usage:** "A compromised key drained the hot wallet within minutes of the leak."
**Related:** Private key, theft, hardware wallet

### Supply Chain Attack (Contract Libraries)
**Meaning:** Compromising widely-used libraries, compiler toolchains, or dependencies to inject backdoors into deployed contracts.
**Usage:** "The compromised npm package injected malicious code into the deployment scripts."
**Related:** Dependency, library, trojan

### Compiler Bug / Solidity Bug
**Meaning:** Vulnerabilities arising from Solidity compiler bugs (optimizer, ABI encoder) producing incorrect bytecode despite correct source code.
**Usage:** "The optimizer bug silently miscompiled the vault's withdraw logic."
**Related:** Solidity, optimizer, bytecode

### Selector / Signature Malleability (ECDSA)
**Meaning:** ECDSA signatures can be altered to produce alternative valid signatures for the same message, enabling replay if protocols don't deduplicate.
**Usage:** "Signature malleability let attackers create variant signatures bypassing replay checks."
**Related:** ECDSA, replay, s-value

### Low-S / High-S Malleability
**Meaning:** ECDSA signature malleability where given (r,s) also (r, n-s) valid, requiring low-s normalization to prevent duplicate signature attacks.
**Usage:** "Enforcing low-s signatures prevents malleable transaction variants."
**Related:** ECDSA, malleability, canonical signatures

### Hybrid / Cross-Chain Replay
**Meaning:** Replaying signed messages across chains (e.g., same signature valid on Ethereum and a fork) lacking chain ID/domain separation.
**Usage:** "Missing chain IDs allowed replaying Ethereum signatures on BSC."
**Related:** Chain ID, EIP-712 domain, replay

### Front-End Compromise / DNS Hijack
**Meaning:** Attackers compromising a protocol's web frontend (DNS, hosting, CDN) to redirect users to malicious contracts or phishing pages.
**Usage:** "DNS hijack redirected DEX users to a fake site draining approvals."
**Related:** Phishing, DNS, frontend security

### Governance Snapshot Attack (Flash Governance)
**Meaning:** Temporarily borrowing tokens (flash loan) to vote on governance proposals, bypassing holding-period requirements.
**Usage:** "Flash-loaned governance tokens passed a malicious proposal in one block."
**Related:** Flash loan, governance, snapshot

### Vote Buying / Bribe Markets
**Meaning:** Markets paying voters to direct votes (e.g., Curve bribe markets) potentially distorting governance toward rent extraction.
**Usage:** "Bribe markets paid voters to direct emissions toward specific pools."
**Related:** Governance, bribes, Curve wars

### Timelock Bypass / Upgrade Hijack
**Meaning:** Circumventing timelock delays or seizing upgrade authority to deploy malicious logic without community review period.
**Usage:** "The attacker bypassed the timelock by exploiting the guardian multisig."
**Related:** Timelock, upgrade, admin

### Pause / Circuit Breaker Abuse
**Meaning:** Malicious or compromised pausers freezing contracts indefinitely, or attackers triggering emergency pauses to trap funds.
**Usage:** "A compromised pauser key froze withdrawals for three days."
**Related:** Pausable, emergency, admin key

### Centralization Risk (Admin Key)
**Meaning:** Risk from privileged keys (owner, upgrader, minter) that can alter contracts unilaterally, a security audit focal point.
**Usage:** "Auditors flagged the single EOA owner key as a centralization honeypot."
**Related:** Admin key, multisig, timelock

### Formal Verification (Contracts)
**Meaning:** Mathematical proof techniques verifying contract properties (invariants, absence of reentrancy) across all executions, beyond testing.
**Usage:** "Formal verification proved the vault invariant never allows over-withdrawal."
**Related:** Fuzzing, invariants, proof

### Fuzzing (Contract Fuzzing)
**Meaning:** Automated testing feeding random/adversarial inputs to contracts to discover crashes, invariant violations, and edge-case bugs.
**Usage:** "Fuzzing found the rounding error causing share-price manipulation."
**Related:** Property testing, invariants, Echidna

### Audit Terms: Critical/High/Medium/Low/Info
**Meaning:** Severity classifications in security audits ranking findings from fund-draining critical issues to informational gas/style suggestions.
**Usage:** "The audit flagged two critical findings: unprotected initializer and reentrancy."
**Related:** Audit report, severity, remediation

### Bug Bounty (Smart Contract)
**Meaning:** Programs paying researchers for responsible vulnerability disclosure, with payouts scaling by severity and amounts at risk.
**Usage:** "The $500K bug bounty encouraged white-hat reporting of the bridge flaw."
**Related:** Responsible disclosure, Immunefi

### White-Hat Rescue / Grey-Hat Intervention
**Meaning:** Ethical hackers exploiting vulnerabilities to rescue funds or demonstrate risk, then returning funds minus a bounty.
**Usage:** "The white-hat rescued funds via the same bug before black-hats discovered it."
**Related:** Responsible disclosure, rescue

### Slither / Static Analyzers
**Meaning:** Popular static analysis tools (Slither, Mythril, Aderyn) scanning Solidity for known vulnerability patterns and anti-patterns.
**Usage:** "Slither flagged the unchecked external call and shadowing warnings pre-audit."
**Related:** Static analysis, Mythril, detectors

### Mythril / Symbolic Execution
**Meaning:** Symbolic execution tools exploring contract paths with symbolic inputs to find exploits, bugs, and assertion failures automatically.
**Usage:** "Mythril's symbolic execution discovered the integer overflow path."
**Related:** Symbolic execution, fuzzing, analysis

### Invariant Testing
**Meaning:** Property-based tests asserting system-wide invariants (solvency, conservation) hold under random sequences of actions.
**Usage:** "Invariant tests ensure total shares never exceed total assets."
**Related:** Fuzzing, property tests, Echidna, Foundry