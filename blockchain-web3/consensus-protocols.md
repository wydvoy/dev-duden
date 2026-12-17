### Proof of Work (PoW)
**Meaning:** A consensus mechanism where miners solve computationally expensive cryptographic puzzles to validate blocks and secure the network, with difficulty adjusting to maintain steady block times.
**Usage:** "The Bitcoin network's PoW ensures security at the cost of significant energy consumption."
**Related:** Proof of Stake, difficulty adjustment, block reward, hash rate

### Proof of Stake (PoS)
**Meaning:** A consensus mechanism where validators lock up stake (tokens) to attest to blocks, with selection pseudo-randomly weighted by amount staked and other factors, replacing energy-intensive mining.
**Usage:** "Ethereum's transition to PoS reduced its energy consumption by over 99%."
**Related:** Validator, slashing, staking rewards, epoch

### Finality
**Meaning:** The point after which a block or transaction cannot be reversed or modified, even by a majority of the network, providing certainty for applications.
**Usage:** "Finality ensures that once a payment is confirmed, it cannot be double-spent."
**Related:** Probabilistic finality, deterministic finality, reorg

### Reorg (Reorganization)
**Meaning:** A chain split where the network abandons the currently longest/or best chain in favor of a longer one, potentially invalidating blocks and transactions at the tip.
**Usage:** "A 6-block reorg occurred when a higher-workchain chain replaced the original."
**Related:** Fork, chain split, best chain rule, finality

### 51% Attack
**Meaning:** An attack scenario where a single entity or coalition controls more than half of the network's mining/staking power, enabling them to double-spend and censor transactions.
**Usage:** "A 51% attack on a small PoS chain could allow double-spending of recent blocks."
**Related:** Double spend, censorship, hash power, validator set

### BFT-style Consensus (Byzantine Fault Tolerance)
**Meaning:** A class of consensus protocols (e.g., Tendermint, PBFT) that tolerate up to f faulty or malicious nodes out of 3f+1 total, achieving agreement through voting rounds and predetermined leaders.
**Usage:** "The Cosmos SDK uses BFT-style consensus for near-instant finality."
**Related:** Validator set, pre-vote, pre-commit, synchronous network

### Data Availability (DA)
**Meaning:** The property that all transaction data needed to verify and reconstruct a block is available to all participants, a core requirement for rollup security and light-client verification.
**Usage:** "Data availability samples allow light clients to verify DA without downloading entire blocks."
**Related:** DA layer, erasure coding, node, light client

### Fork
**Meaning:** A divergence in the blockchain resulting from either a protocol change (soft fork/hard fork) or an accidental chain split, producing two separate histories.
**Usage:** "The network underwent a hard fork to upgrade the consensus rules."
**Related:** Soft fork, hard fork, chain split, user activation

### Validator
**Meaning:** A participant in a PoS network responsible for proposing, voting on, and certifying blocks, with a substantial stake that can be slashed for misbehavior or downtime.
**Usage:** "The validator earned 4.2% APY by attesting to blocks and receiving rewards."
**Related:** Stake, slashing, epoch, block proposer

### Slashing
**Meaning:** A penalty mechanism in PoS networks where validators lose a portion or all of their staked tokens for malicious behavior, downtime, or double-signing, designed to align incentives for honest participation.
**Usage:** "The validator lost 32 ETH via slashing after signing two conflicting blocks at the same height."
**Related:** Proof of stake, validator, equivocation, penalty

### Epoch
**Meaning:** A fixed-length time interval in consensus protocols (e.g., Ethereum's 32-slot epoch) during which validators perform duties, committees rotate, and rewards are calculated.
**Usage:** "Ethereum epochs last approximately 6.4 minutes, during which penalties and rewards are tallied."
**Related:** Slot, checkpoint, finality, validator duty

### Double Spend
**Meaning:** A critical attack where the same cryptocurrency is spent twice by reversing a confirmed transaction after receiving goods or services, undermining the ledger's integrity.
**Usage:** "A double-spend attack lets an attacker pay with coins they later reuse by reorganizing the chain."
**Related:** 51% attack, reorg, finality, confirmation

### Hash Rate
**Meaning:** The total computational power of a proof-of-work network, measured in hashes per second, indicating the security budget and cost to attack the chain.
**Usage:** "Bitcoin's daily hash rate averages 400 exahashes per second, securing the network against attacks."
**Related:** Proof of work, mining, difficulty, hashrate

### Difficulty Adjustment
**Meaning:** A mechanism in PoW chains that retargets mining difficulty every N blocks to maintain a constant block time despite varying total hash rate.
**Usage:** "The difficulty adjustment raised the mining threshold after hash rate surged 40% in a week."
**Related:** Block time, proof of work, hash rate, mining target

### Nothing-at-Stake Problem
**Meaning:** A PoS vulnerability where validators can vote for multiple forks at no cost since signing messages is computationally free, requiring slashing penalties to discourage participation in competing chains.
**Usage:** "Slashing mitigates the nothing-at-stake dilemma by penalizing double-signing."
**Related:** Slashing, proof of stake, equivocation, fork choice

### Liveness
**Meaning:** A consensus property ensuring that the network continues to progress and new transactions are eventually confirmed, even under partial faults or network partitions.
**Usage:** "Liveness guarantees the chain keeps finalizing new blocks without stalling."
**Related:** Safety, finality, consensus, partition

### Safety
**Meaning:** A consensus property preventing conflicting histories from being finalized simultaneously, guaranteeing that all honest nodes agree on finalized state.
**Usage:** "Safety ensures no two competing blocks are both finalized by the network."
**Related:** Liveness, finality, consensus, partition

### Samurai (Sync Committee)
**Meaning:** A committee of validators selected pseudo-randomly in each period to serve as light-client signers, updating header information for clients without running full nodes.
**Usage:** "The sync committee of 512 validators signs block headers every period for light client updates."
**Related:** Validator, period, light client, header

### Casper FFG (Friendly Finality Gadget)
**Meaning:** Ethereum's finality gadget that overlays PoS checkpoints on the block chain, allowing validators to vote on epoch-boundary blocks for economic finality via supermajority.
**Usage:** "Casper FFG finalizes epochs when two-thirds of validators check-in with Casper votes."
**Related:** Finality, checkpoint, epoch, supermajority

### LMD Ghost Fork Choice
**Meaning:** Ethereum's fork choice algorithm combining Latest Message Driven Greedy Heaviest Observed Subtree to select the canonical chain head based on validator attestations.
**Usage:** "LMD Ghost selects the heaviest subtree as the canonical head by tallying latest validator messages."
**Related:** Fork choice, attestation, validator, chain selection

### GENESIS Block
**Meaning:** The first block created on a blockchain, containing initial system parameters and the first transaction, serving as the immutable origin of the chain's history.
**Usage:** "The genesis block's coinbase contains the famous Times headline embedded by Satoshi."
**Related:** Block zero, initial state, genesis time, origin

### Block Time
**Meaning:** The average interval between consecutive blocks being added to the chain, determined by consensus parameters and difficulty or slot duration.
**Usage:** "With a 12-second block time, Ethereum processes transactions rapidly compared to Bitcoin."
**Related:** Slot, epoch, difficulty, latency

### Uncle Block (Ommer)
**Meaning:** A valid block that arrives slightly too late to be included in the main chain and is referenced by a later block, receiving a reduced reward in Ethereum's PoW era.
**Usage:** "The uncle block was included as an ommer, earning the miner 7/8 of the block reward."
**Related:** Block reward, stale block, main chain, reference

### Orphan Block
**Meaning:** A block whose parent block is unknown or not part of the main chain, typically resulting from simultaneous mining or network propagation delays.
**Usage:** "The orphan block was mined at the same height as a competing block and was discarded."
**Related:** Fork, uncle block, stale block, chain split

### Soft Fork
**Meaning:** A backwards-compatible protocol upgrade where old nodes accept blocks under new rules, typically restricting previously valid transactions without splitting the network if the majority upgrades.
**Usage:** "SegWit was activated via a soft fork, allowing old Bitcoin clients to remain compatible."
**Related:** Hard fork, backward compatible, activation threshold, BIP

### Hard Fork
**Meaning:** A non-backwards-compatible protocol change that splits the chain if not all nodes upgrade, creating two separate networks with divergent rules.
**Usage:** "The contentious hard fork split Ethereum into ETH and ETC chains in 2016."
**Related:** Soft fork, chain split, upgrade, backward incompatible

### Baton Change (Chain Reorganization Depth)
**Meaning:** The depth (number of blocks) of a reorganization, indicating how many blocks were orphaned when the network switched to a competing fork.
**Usage:** "The reorg depth reached 12 blocks before the honest chain took over again."
**Related:** Reorg, fork, finality, depth

### Block Propagation
**Meaning:** The process by which a newly produced block spreads across the network via gossip protocols, with speed affecting orphan rates and consensus efficiency.
**Usage:** "Compact block relay accelerated block propagation across the global peer network."
**Related:** Gossip, relay, network, latency

### Proposer
**Meaning:** The validator or miner selected to create the next block in a consensus round, responsible for assembling transactions and broadcasting the proposal.
**Usage:** "The proposer included 200 transactions and collected priority fees from the block."
**Related:** Validator, block production, slot, proposer duty

### Attestation
**Meaning:** A validator's signed statement voting for a specific block or checkpoint, indicating agreement with the chain state in a PoS consensus protocol.
**Usage:** "The attesting validator voted for the head block in its slot during the current epoch."
**Related:** Vote, LMD Ghost, checkpoint, validator

### Justified Checkpoint
**Meaning:** An epoch boundary block that has received sufficient votes to be considered justified, moving toward finalization when subsequent epochs justify further checkpoints.
**Usage:** "The epoch 100 beacon block became justified after 2/3 of validators attested to it."
**Related:** Finalized checkpoint, epoch, supermajority, Casper FFG

### Finalized Checkpoint
**Meaning:** A checkpoint block that is justified and has a justified successor in the following epoch, making it irreversible under PoS safety guarantees.
**Usage:** "Epoch 99 was finalized when epoch 100's checkpoint justified it, making reorg impossible."
**Related:** Justified checkpoint, finality, epoch, supermajority

### Equivocation
**Meaning:** A validator signing two conflicting messages for the same slot or vote, a slashable offense indicating malicious or faulty behavior in consensus.
**Usage:** "The client bug caused validator equivocation, triggering slashing penalties."
**Related:** Slashing, double sign, validator, penalty

### Correlation Penalty
**Meaning:** An escalating penalty for validators that go offline simultaneously (inactivity leak), proportional to the logarithm of the number of inactive validators.
**Usage:** "Correlation penalties increased when 40% of validators went offline during a network outage."
**Related:** Inactivity leak, slashing, validator, penalty

### Inactivity Leak
**Meaning:** A gradual drain of stake from offline validators during periods when finality stalls, designed to restore liveness by reducing the set of inactive validators' voting weight.
**Usage:** "The inactivity leak gradually reduced offline validators' balances until finality resumed."
**Related:** Correlation penalty, liveness, validator balance, finality stall

### Checkpoint (Epoch Boundary)
**Meaning:** The first block of each epoch on Ethereum's beacon chain, used for finality voting and determining the canonical chain checkpoint.
**Usage:** "Validators check in on the epoch-boundary block to justify and finalize the checkpoint."
**Related:** Epoch, finality, Casper FFG, beacon chain

### Sync Committee
**Meaning:** A rotating committee of 512 validators per period (256 epochs) that sign block headers for light clients, enabling lightweight chain verification.
**Usage:** "Light clients verify headers signed by the current sync committee members."
**Related:** Light client, validator, header, period

### Light Client
**Meaning:** A client that verifies blockchain state using succinct proofs (headers, committees) rather than downloading full blocks, enabling resource-constrained devices to participate.
**Usage:** "The mobile light client verifies transactions using sync committee signatures instead of full node data."
**Related:** Full node, header verification, sync committee, proof

### Full Node
**Meaning:** A node that downloads and verifies all blocks and transactions, maintaining the complete blockchain state and participating in consensus propagation.
**Usage:** "Running a full node lets you verify transactions independently without trusting third parties."
**Related:** Light client, archive node, validator, synchronization

### Archive Node
**Meaning:** A full node that stores all historical states, providing access to any block's state at any time for querying and research purposes.
**Usage:** "Archive nodes retain every historical slot's state roots for debugging and compliance audits."
**Related:** Full node, state archive, historical query, pruning

### Pruned Node
**Meaning:** A node that deletes old block data after validation to save disk space, retaining only recent blocks and current state while still able to serve recent queries.
**Usage:** "The pruned node keeps only the last 1000 blocks locally while still serving current chain data."
**Related:** Full node, archive node, state pruning, storage

### DA Sampling (Data Availability Sampling)
**Meaning:** A technique where light clients randomly sample small portions of block data to probabilistically verify availability, ensuring data was published.
**Usage:** "DA sampling lets light clients gain high confidence data is available by checking a few dozen samples."
**Related:** Data availability, KZG commitment, erasure coding, fraud proof

### KZG Commitment (Kate-Zaverucha-Goldberg)
**Meaning:** A cryptographic polynomial commitment scheme used for data availability verification and validity proofs, enabling efficient inclusion and sampling proofs.
**Usage:** "KZG commitments allow the rollup to verify blob data availability on the DA layer."
**Related:** Polynomial commitment, DA sampling, validity proof, blob

### Blob Transaction (EIP-4844)
**Meaning:** A type of transaction carrying large data blobs for rollups, with separate fee market and temporary storage, reducing rollup data costs significantly.
**Usage:** "Blob transactions post rollup batch data at a fraction of regular calldata gas cost."
**Related:** Calldata, data availability, rollup, fee market

### Erasure Coding
**Meaning:** A data encoding technique that adds redundancy so original data can be reconstructed from any subset of shards, improving availability and fault tolerance.
**Usage:** "Erasure coding splits block data into chunks that light clients can sample individually."
**Related:** Data availability, sampling, redundancy, reconstruction

### BFT (Byzantine Fault Tolerance)
**Meaning:** The property of a system to tolerate malicious behavior from up to a minority of participants while maintaining correct operation on safety and liveness.
**Usage:** "Tendermint's BFT consensus tolerates up to 33% Byzantine validators."
**Related:** Safety, liveness, Tendermint, PBFT

### PBFT (Practical Byzantine Fault Tolerance)
**Meaning:** A classical BFT consensus protocol where nodes engage in pre-prepare, prepare, and commit phases to agree on a block, requiring 2/3 honest responses.
**Usage:** "PBFT requires three-phase voting to reach consensus under Byzantine conditions."
**Related:** BFT, pre-prepare, prepare, commit, voting

### Tendermint
**Meaning:** A BFT consensus engine that provides instant finality through two-round voting (pre-vote and pre-commit), used by Cosmos chains and others.
**Usage:** "The chain uses Tendermint for one-block finality with 2/3 validator supermajority."
**Related:** BFT, pre-vote, pre-commit, Cosmos

### Pre-vote
**Meaning:** The first voting round in Tendermint where validators signal intent to accept a proposed block, requiring 2/3 votes to move to pre-commit.
**Usage:** "Pre-votes tally before the network proceeds to the pre-commit phase."
**Related:** Pre-commit, Tendermint, voting round, block proposal

### Pre-commit
**Meaning:** The second voting round in Tendermint where validators lock in a block decision after seeing sufficient pre-votes, finalizing the block upon 2/3 agreement.
**Usage:** "Pre-commits from 2/3 of validators finalized the block in the current height."
**Related:** Pre-vote, Tendermint, finality, block commitment

### Proof of Authority (PoA)
**Meaning:** A consensus mechanism where block producers are identified entities (authorities) with reputations at stake, often used in private or consortium chains.
**Usage:** "The enterprise PoA chain relies on known validator identities instead of token staking."
**Related:** Private chain, consortium, validator identity, permissioned

### Proof of History (PoH)
**Meaning:** A verifiable delay function (VDF) used by Solana to timestamp events, providing a shared clock for ordering without relying solely on network message propagation time.
**Usage:** "PoH creates a cryptographic clock that timestamps each transaction as it enters the validator."
**Related:** Solana, VDF, timestamps, ordering, leader rotation

### Proof of Elapsed Time (PoET)
**Meaning:** A consensus lottery mechanism using trusted execution environments (TEEs) to generate random wait times, ensuring fair leader election with minimal energy use.
**Usage:** "PoET uses Intel SGX enclaves to assign random wait periods for block proposals."
**Related:** TEE, SGX, lottery, leader election

### Delegated Proof of Stake (DPoS)
**Meaning:** A PoS variant where token holders vote for a small set of delegates (block producers) who secure the network, trading decentralization for performance.
**Usage:** "EOS uses DPoS with 21 elected block producers to achieve high throughput."
**Related:** Delegates, block producers, voting, performance trade-off

### Liquid Staking
**Meaning:** A staking mechanism that issues a liquid token representing staked assets, allowing users to earn staking rewards while retaining liquidity for DeFi use.
**Usage:** "Liquid staking tokens like stETH let users stake ETH while using the receipt token in DeFi."
**Related:** Staking, LST, derivative, DeFi, yield

### Restaking
**Meaning:** The practice of reusing staked assets (or their liquid staking derivatives) to secure additional networks or services for extra yield, amplifying both rewards and slashing risk.
**Usage:** "EigenLayer restaking lets stETH secure multiple AVSs simultaneously for compounded rewards."
**Related:** Liquid staking, AVS, slashing risk, shared security

### MEV-Boost
**Meaning:** Middleware that separates block building from block proposing in Ethereum PoS, allowing validators to outsource block construction to maximize MEV revenue.
**Usage:** "Validators using MEV-Boost auction block space to the highest-bidding builder."
**Related:** Builder, relay, proposer, PBS, MEV

### Proposer-Builder Separation (PBS)
**Meaning:** An architectural pattern splitting block proposal from block building, where builders optimize block contents for MEV while proposers simply sign and broadcast.
**Usage:** "PBS reduces centralization risks by separating MEV extraction from validator duties."
**Related:** MEV-Boost, builder, proposer, relay

### Beacon Chain
**Meaning:** Ethereum's PoS consensus layer chain that coordinates validators, finality, and cross-shard communication while the execution layer handles transactions.
**Usage:** "The beacon chain finalizes blocks produced on the execution layer."
**Related:** Execution layer, PoS, finality, validator registry

### Execution Layer
**Meaning:** The chain layer responsible for executing transactions and maintaining state (formerly Eth1), interacting with the consensus layer via the Engine API.
**Usage:** "The execution layer processes EVM transactions while the beacon chain handles consensus."
**Related:** Beacon chain, EVM, state, Engine API

### Slot
**Meaning:** A fixed time interval (12 seconds on Ethereum) during which a validator may propose a block in PoS consensus.
**Usage:** "Each slot, a pseudo-random validator is chosen to propose the next block."
**Related:** Epoch, block time, proposer, duty

### Attestation Committee
**Meaning:** A subset of validators randomly assigned to attest to a specific block/slot, ensuring coverage and security through distributed voting.
**Usage:** "Each slot's attestation committee includes 128 validators verifying the block."
**Related:** Committee, attestation, slot, random selection

### RANDAO
**Meaning:** Ethereum's randomness beacon generating unpredictability for validator selection using contributions from proposers across slots.
**Usage:** "RANDAO's contribution from each block proposer seeds the next validator's selection."
**Related:** Randomness, validator selection, VDF, beacon

### VRF (Verifiable Random Function)
**Meaning:** A cryptographic function producing pseudo-random outputs with proofs, used in various chains for fair leader election and committee selection.
**Usage:** "The VRF output deterministically selects the next block proposer."
**Related:** Randomness, leader election, proof

### VDF (Verifiable Delay Function)
**Meaning:** A mathematical function that takes sequential time to compute but is quick to verify, used for trustless randomness beacons and timestamps.
**Usage:** "The VDF ensures at least 10 minutes pass between randomness generation and revelation."
**Related:** Randomness, delay, RANDAO, proof of history

### Fork Choice Rule
**Meaning:** The algorithm nodes use to select the canonical chain among competing forks, typically based on weight (work, stake, or votes).
**Usage:** "The fork choice rule selects the chain with the greatest accumulated weight."
**Related:** LMD Ghost, head selection, chain weight, canonical chain

### Canonical Chain
**Meaning:** The chain that the network currently accepts as the true history, typically the longest or heaviest chain following the fork choice rule.
**Usage:** "After the reorg resolved, the alternate chain became canonical and the previous was orphaned."
**Related:** Fork choice, reorg, main chain

### Weight (Chain Weight)
**Meaning:** A metric quantifying a chain's cumulative support (PoW work, PoS attestations), used to decide which fork is canonical during splits.
**Usage:** "The fork with greater weight became canonical as nodes switched to it."
**Related:** Fork choice, canonical chain

### Genesis Validator
**Meaning:** A validator present at chain launch when the genesis state is created, often part of the initial deposit contract or genesis allocation.
**Usage:** "Genesis validators were pre-funded in the genesis state for the network launch."
**Related:** Genesis block, initial validators, launch

### Staking Deposit
**Meaning:** The act of locking tokens into the staking contract to activate a validator identity, typically requiring a minimum amount (e.g., 32 ETH on Ethereum).
**Usage:** "The staking deposit of 32 ETH activated the validator keypair on the beacon chain."
**Related:** Validator activation, deposit contract, stake

### Withdrawal Credentials
**Meaning:** The address or contract specified at validator deposit time that will receive rewards and eventual withdrawals from the staking balance.
**Usage:** "Withdrawal credentials point to a hardware wallet address for validator rewards."
**Related:** Validator, staking, withdrawal, credential

### Exit (Validator Exit)
**Meaning:** The voluntary process of a validator deactivating and withdrawing its stake from the PoS network after the required exit queue period.
**Usage:** "The validator queued an exit, waiting in the churn limit before stake withdrawal."
**Related:** Withdrawal, churn, queue, validator lifecycle

### Churn Limit
**Meaning:** A rate limit on how many validators can enter or exit per epoch, throttling network changes to maintain stability.
**Usage:** "The churn limit allows only 4 validator activations per epoch to prevent sudden shifts."
**Related:** Epoch, activation queue, exit queue

### Inactivity Leak (continued)
**Meaning:** A mechanism that drains stake from offline validators when the chain cannot finalize, restoring finality by reducing the weight of absent validators.
**Usage:** "The extended inactivity leak eventually drained enough offline stake to resume finalization."
**Related:** Liveness, finality, validator balance

### Slash
**Meaning:** To penalize a validator's stake for provable misbehavior (double-signing, surround voting) by burning tokens, deterring attacks.
**Usage:** "The validator was slashed for double-signing, losing 1 ETH as penalty."
**Related:** Slashing, penalty, equivocation

### Correlation (Penalty Correlation)
**Meaning:** The correlation between simultaneous validator failures, amplifying penalties when many validators misbehave at once to discourage coordinated attacks.
**Usage:** "Correlation penalties scaled quadratically when many validators went offline together."
**Related:** Slashing, inactivity leak, penalty scaling

### Safety Fault (Accountable Safety)
**Meaning:** A condition where two conflicting blocks are both finalized, implying at least 1/3 of validators violated protocol (provably slashable).
**Usage:** "Accountable safety guarantees that safety violations identify the guilty validators for slashing."
**Related:** Safety, slashing, finality violation

### Weak Subjectivity
**Meaning:** The assumption that nodes joining after a long offline period need a recent trusted checkpoint to determine the canonical chain, as old validator keys may have been compromised.
**Usage:** "Weak subjectivity requires nodes to fetch a recent checkpoint if they've been offline for months."
**Related:** Checkpoint, long-range attack, trust assumption

### Long-Range Attack
**Meaning:** An attack where an adversary with old validator keys (whose stake has been withdrawn) builds an alternate chain from genesis to rewrite history.
**Usage:** "Weak subjectivity checkpoints protect against long-range attacks using stale keys."
**Related:** Weak subjectivity, checkpoint, old keys

### Nothing-at-Stake (reprise)
**Meaning:** The free voting problem in naive PoS where validators sign multiple forks costlessly, mitigated by slashing and fork-choice rules penalizing equivocation.
**Usage:** "Slashing solves nothing-at-stake by making double-voting expensive."
**Related:** Slashing, equivocation, fork choice

### Block Reward
**Meaning:** The newly minted tokens paid to the block producer (miner/validator) as compensation for securing the network, typically decreasing via halving or issuance schedule.
**Usage:** "The block reward of 3.125 BTC incentivizes miners to secure the Bitcoin network."
**Related:** Issuance, halving, subsidy, incentive

### Halving
**Meaning:** A scheduled reduction of block rewards by half (Bitcoin every 210,000 blocks), decreasing new supply issuance over time.
**Usage:** "The 2024 halving reduced Bitcoin's block reward from 6.25 to 3.125 BTC."
**Related:** Block reward, supply schedule, deflationary

### Transaction Fee (Block Fee)
**Meaning:** Optional user-paid fees included to prioritize transaction inclusion, distributed to block producers as additional incentive beyond block rewards.
**Usage:** "Users paid high transaction fees during congestion to get included in the next block."
**Related:** Gas, priority fee, base fee, proposer revenue

### Base Fee (EIP-1559)
**Meaning:** A dynamically adjusted minimum fee per gas unit in Ethereum transactions, burned post-London upgrade rather than paid to validators.
**Usage:** "The base fee adjusts algorithmically based on block gas usage, burning ETH with each transaction."
**Related:** EIP-1559, priority fee, gas, burning

### Priority Fee (Tip)
**Meaning:** The optional additional amount per gas paid directly to the block proposer to incentivize inclusion ahead of other transactions at the same base fee.
**Usage:** "The priority fee of 2 gwei ensures the transaction is selected first in the block."
**Related:** Base fee, gas price, tip, inclusion

### Burn (Token Burn)
**Meaning:** The permanent destruction of tokens by sending them to an unspendable address or removing from circulation, often reducing supply per protocol rules.
**Usage:** "EIP-1559's base fee burn destroys ETH, potentially making the asset deflationary during high usage."
**Related:** Supply reduction, deflationary, EIP-1559

### Inflation
**Meaning:** An increase in token supply over time, typically via block rewards or staking emissions, potentially diluting holders unless offset by burning or demand.
**Usage:** "Annual inflation of 0.5% was offset by base fee burning during peak network usage."
**Related:** Supply, emissions, burn, deflationary

### Deflation
**Meaning:** A decrease in token supply over time through burning mechanisms or capped issuance, potentially increasing scarcity value.
**Usage:** "The token's deflationary burn mechanism reduced supply by 2% annually."
**Related:** Burn, supply reduction, scarcity

### Supply Cap (Max Supply)
**Meaning:** The maximum total number of tokens that will ever exist, often hard-coded in the protocol (e.g., Bitcoin's 21 million cap).
**Usage:** "Bitcoin's 21 million supply cap enforces absolute scarcity."
**Related:** Issuance schedule, halving, scarcity

### Circulating Supply
**Meaning:** The number of tokens currently available in the market, excluding locked, burned, or unissued tokens, used for market cap calculations.
**Usage:** "Circulating supply of 19.6 million BTC reflects mined coins minus lost keys."
**Related:** Total supply, max supply, market cap

### Total Supply
**Meaning:** The total number of tokens created (mined, minted) minus those burned, often reported alongside circulating supply for dilution analysis.
**Usage:** "Total supply includes vesting tokens not yet circulating in the market."
**Related:** Circulating supply, minted, burned

### Miner
**Meaning:** A participant in a PoW network who expends computational resources to find valid block hashes and earn block rewards.
**Usage:** "Miners compete globally to solve the hash puzzle and claim the block reward."
**Related:** Hash rate, mining pool, ASIC

### Mining Pool
**Meaning:** A collective of miners who combine hash power and share rewards proportionally, smoothing income variance and reducing orphan risk.
**Usage:** "The mining pool distributed rewards proportionally to each miner's contributed shares."
**Related:** Miner, shares, payout, hashrate

### ASIC (Application-Specific Integrated Circuit)
**Meaning:** Specialized hardware designed exclusively for cryptocurrency mining (e.g., SHA-256 for Bitcoin), maximizing hash rate per watt but centralizing mining to manufacturers.
**Usage:** "Modern Bitcoin mining is dominated by ASICs far more efficient than GPU rigs."
**Related:** Miner, GPU, efficiency, specialization

### GPU Mining
**Meaning:** Mining using graphics processing units, common for memory-hard algorithms like Ethash, though often less efficient than ASICs for SHA-256 chains.
**Usage:** "GPU mining rigs were popular before Ethereum's Merge shifted them to other chains."
**Related:** ASIC, algorithm, memory-hard

### Nakamoto Consensus
**Meaning:** The consensus protocol described in Satoshi's whitepaper combining PoW and longest-chain rule with probabilistic finality based on accumulated work.
**Usage:** "Nakamoto consensus provides probabilistic security through cumulative proof of work."
**Related:** PoW, longest chain, finality

### Longest Chain Rule (Heaviest Chain Rule)
**Meaning:** The fork choice criterion in Nakamoto consensus selecting the chain with the most cumulative work (or length in simplified descriptions) as canonical.
**Usage:** "Nodes adopt the longest chain, automatically reorganizing away shorter forks."
**Related:** Fork choice, canonical chain, reorg

### Probabilistic Finality
**Meaning:** Finality that becomes increasingly certain with each confirmation but never absolute, as deeper reorgs remain theoretically possible though exponentially unlikely.
**Usage:** "Exchanges wait for 6 confirmations given Bitcoin's probabilistic finality."
**Related:** Finality, confirmations, reorg probability

### Deterministic Finality
**Meaning:** Finality guaranteed by BFT-style consensus where a finalized block can never be reverted, providing absolute certainty after a single confirmation.
**Usage:** "Tendermint chains provide deterministic finality in one block via 2/3 supermajority."
**Related:** BFT, finality, supermajority

### Economic Finality
**Meaning:** Finality backed by economic penalties (slashing) rather than absolute computation, where reverting finalized state would require destroying massive validator stake.
**Usage:** "Ethereum's economic finality makes reorgizing finalized checkpoints prohibitively expensive."
**Related:** Slashing, Casper FFG, checkpoint

### Confirmation (Block Confirmation)
**Meaning:** A block's inclusion in the chain and subsequent blocks built atop it, each additional confirmation increasing confidence against reorgs.
**Usage:** "Six confirmations make a Bitcoin transaction practically irreversible."
**Related:** Probabilistic finality, block depth, security

### Checkpointing (PoA/Consortium)
**Meaning:** Periodically anchoring a sidechain or consortium chain state to a public chain to inherit security and detect tampering.
**Usage:** "The consortium chain checkpoints its state root to Ethereum every hour."
**Related:** Anchoring, sidechain, state root

### State Root
**Meaning:** A cryptographic hash (Merkle root) representing the entire state of accounts and contracts at a given block height. Rollups post the state root of each L2 batch to L1, where fraud or validity proofs are checked against it.
**Usage:** "The state root in the block header commits to all account balances and contract storage."
**Related:** Merkle root, header, commitment

### Merkle Tree
**Meaning:** A binary tree of hashes where leaves are transaction hashes and internal nodes combine pairs, enabling efficient inclusion proofs.
**Usage:** "Merkle proofs let light clients verify a transaction without downloading the entire block."
**Related:** Inclusion proof, hash tree, verification

### Merkle Proof
**Meaning:** A set of hashes allowing verification that a specific transaction or data point is included in a Merkle root without revealing the full dataset.
**Usage:** "The Merkle proof verified the payment was included in the block's transaction root."
**Related:** Merkle tree, inclusion, verification

### Header (Block Header)
**Meaning:** Block metadata containing parent hash, transaction root, state root, timestamp, difficulty/nonce, enabling lightweight chain verification.
**Usage:** "Light clients download only block headers to track the chain tip efficiently."
**Related:** State root, tx root, light client

### Timestamp (Block Time)
**Meaning:** The time recorded in a block header indicating when the block was created, used for difficulty adjustments and ordering.
**Usage:** "The block timestamp shows it was mined at 14:32 UTC."
**Related:** Block time, header, ordering

### Nonce (PoW Nonce)
**Meaning:** A field in PoW blocks that miners vary to find a hash below the difficulty target, acting as the proof-of-work solution.
**Usage:** "Miners iterate the nonce billions of times per second searching for a valid hash."
**Related:** Proof of work, hash target, mining

### Hash Target
**Meaning:** The maximum acceptable hash value for a valid PoW block, adjusted via difficulty to maintain target block time.
**Usage:** "The hash target determines how many leading zeros a valid block hash must have."
**Related:** Difficulty, PoW, nonce

### Sybil Attack
**Meaning:** An attack where one entity creates many fake identities/nodes to gain disproportionate influence, mitigated by stake, work, or identity costs.
**Usage:** "Proof of stake's capital cost prevents Sybil attacks by requiring real economic exposure."
**Related:** Identity, validator, eclipse, stake

### Eclipse Attack
**Meaning:** An attack isolating a victim node by controlling all its peer connections, feeding it a false view of the chain.
**Usage:** "The eclipse attack partitioned the victim node, showing it a minority fork."
**Related:** Sybil, peer connections, isolation
