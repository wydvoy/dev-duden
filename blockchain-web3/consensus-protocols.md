### Proof of Work (PoW)
**Meaning:** A consensus mechanism where miners solve computationally expensive cryptographic puzzles to validate blocks and secure the network, with difficulty adjusting to maintain steady block times.
**Usage:** "The Bitcoin network's PoW ensures security at the cost of significant energy consumption."
**Related:** Proof of Stake, difficulty adjustment, block reward, hash rate
**Plain:** Miners compete to solve hard computing puzzles to add the next block. Difficulty adjusts to keep blocks arriving at a steady pace, and the heavy work makes rewriting the chain very costly.
**Simple:** Many miners race to solve a puzzle; the winner adds the block. If blocks come too fast, puzzles get harder, so the pace stays steady.

### Proof of Stake (PoS)
**Meaning:** A consensus mechanism where validators lock up stake (tokens) to attest to blocks, with selection pseudo-randomly weighted by amount staked and other factors, replacing energy-intensive mining.
**Usage:** "Ethereum's transition to PoS reduced its energy consumption by over 99%."
**Related:** Validator, slashing, staking rewards, epoch
**Plain:** Validators lock up tokens to support block creation. More tokens mean higher chances of being chosen, but it's not guaranteed, reducing energy use compared to mining.
**Simple:** Players bet chips to take turns building levels. The more chips you have, the more likely you get to build, but it's still random.

### Finality
**Meaning:** The point after which a block or transaction cannot be reversed or modified, even by a majority of the network, providing certainty for applications.
**Usage:** "Finality ensures that once a payment is confirmed, it cannot be double-spent."
**Related:** Probabilistic finality, deterministic finality, reorg
**Plain:** Finality is the point after which a block is treated as permanent. Reversing it is either ruled out by the protocol or would cost an attacker enormous sums.
**Simple:** A shop marks your payment "final" once the network locks it in. After that, you can't take the payment back and keep the goods.

### Reorg (Reorganization)
**Meaning:** A chain split where the network abandons the currently longest/or best chain in favor of a longer one, potentially invalidating blocks and transactions at the tip.
**Usage:** "A 6-block reorg occurred when a higher-workchain chain replaced the original."
**Related:** Fork, chain split, best chain rule, finality
**Plain:** A reorg happens when a network switches to a different, better chain, usually a longer one. Recent blocks on the old chain are dropped, so transactions in them may need to be confirmed again.
**Simple:** Two miners find blocks at once. A later block extends one branch, so everyone switches to it and drops the other branch's recent blocks.

### 51% Attack
**Meaning:** An attack scenario where a single entity or coalition controls more than half of the network's mining/staking power, enabling them to double-spend and censor transactions.
**Usage:** "A 51% attack on a small PoS chain could allow double-spending of recent blocks."
**Related:** Double spend, censorship, hash power, validator set
**Plain:** A single person or group controls more than half of a blockchain's mining or staking power. This lets them reverse their own recent transactions and block other people's transactions.
**Simple:** One group controls most votes on a club's shared record. Its version always wins, so it can undo its own recent payments and ignore others'.

### BFT-style Consensus (Byzantine Fault Tolerance)
**Meaning:** A class of consensus protocols (e.g., Tendermint, PBFT) that tolerate up to f faulty or malicious nodes out of 3f+1 total, achieving agreement through voting rounds and predetermined leaders.
**Usage:** "The Cosmos SDK uses BFT-style consensus for near-instant finality."
**Related:** Validator set, pre-vote, pre-commit, synchronous network
**Plain:** A group of computers can agree on one result even if fewer than one-third of them are faulty or dishonest. A leader proposes a result, and they vote in rounds until over two-thirds agree.
**Simple:** Seven friends choose a restaurant, and up to two may lie. A place wins only with five votes, so liars alone can't force it.

### Data Availability (DA)
**Meaning:** The property that all transaction data needed to verify and reconstruct a block is available to all participants, a core requirement for rollup security and light-client verification.
**Usage:** "Data availability samples allow light clients to verify DA without downloading entire blocks."
**Related:** DA layer, erasure coding, node, light client
**Plain:** Data availability means the full transaction data behind a block is published so anyone can check it. Rollups and light clients, which verify without storing everything, depend on it.
**Simple:** A phone app can't download a whole library. It checks a few random pages; if all are there, it trusts the rest is likely there.

### Fork
**Meaning:** A divergence in the blockchain resulting from either a protocol change (soft fork/hard fork) or an accidental chain split, producing two separate histories.
**Usage:** "The network underwent a hard fork to upgrade the consensus rules."
**Related:** Soft fork, hard fork, chain split, user activation
**Plain:** A fork is when a blockchain's history diverges into two paths, because of a rule change or an accidental split. Which path people follow depends on the rules their software accepts.
**Simple:** A club changes a game rule. Members who accept it play the new game; those who refuse keep the old one, so two games run.

### Validator
**Meaning:** A participant in a PoS network responsible for proposing, voting on, and certifying blocks, with a substantial stake that can be slashed for misbehavior or downtime.
**Usage:** "The validator earned 4.2% APY by attesting to blocks and receiving rewards."
**Related:** Stake, slashing, epoch, block proposer
**Plain:** A validator in a proof-of-stake network proposes, votes on and confirms new blocks. It locks up tokens as a deposit and can lose part of them for cheating or going offline.
**Simple:** A referee pays a deposit and checks that players follow the rules. If the referee cheats or skips a match, part of the deposit is taken.

### Slashing
**Meaning:** A penalty mechanism in PoS networks where validators lose a portion or all of their staked tokens for malicious behavior, downtime, or double-signing, designed to align incentives for honest participation.
**Usage:** "The validator lost 32 ETH via slashing after signing two conflicting blocks at the same height."
**Related:** Proof of stake, validator, equivocation, penalty
**Plain:** Slashing is a penalty in proof-of-stake systems. Validators who cheat, such as signing two conflicting blocks, or who go offline lose some or all of the tokens they locked up as a deposit.
**Simple:** A player puts down a deposit to join a league. If caught signing for two rival teams at once, the league keeps the deposit.

### Epoch
**Meaning:** A fixed-length time interval in consensus protocols (e.g., Ethereum's 32-slot epoch) during which validators perform duties, committees rotate, and rewards are calculated.
**Usage:** "Ethereum epochs last approximately 6.4 minutes, during which penalties and rewards are tallied."
**Related:** Slot, checkpoint, finality, validator duty
**Plain:** An epoch is a fixed-length stretch of time in a blockchain. During it validators do their assigned duties, and at its end rewards and penalties are counted and groups rotate.
**Simple:** A game has fixed-length rounds. During a round, each referee does assigned work; at the end, points are counted and jobs are reshuffled.

### Double Spend
**Meaning:** A critical attack where the same cryptocurrency is spent twice by reversing a confirmed transaction after receiving goods or services, undermining the ledger's integrity.
**Usage:** "A double-spend attack lets an attacker pay with coins they later reuse by reorganizing the chain."
**Related:** 51% attack, reorg, finality, confirmation
**Plain:** Double spending is when the same digital money is spent twice. It happens if a confirmed payment is reversed after the seller has handed over goods, which breaks trust in the ledger.
**Simple:** A buyer pays a cafe, gets coffee, then a rewritten ledger erases that payment, so the same coin can be spent again.

### Hash Rate
**Meaning:** The total computational power of a proof-of-work network, measured in hashes per second, indicating the security budget and cost to attack the chain.
**Usage:** "Bitcoin's daily hash rate averages 400 exahashes per second, securing the network against attacks."
**Related:** Proof of work, mining, difficulty, hashrate
**Plain:** A blockchain network's hash rate is the total speed of its computers solving math problems. Higher hash rates make it harder and more expensive to attack the network.
**Simple:** Imagine a group of people solving puzzles to protect a treasure. The more puzzles they solve each second, the safer the treasure is from thieves.

### Difficulty Adjustment
**Meaning:** A mechanism in PoW chains that retargets mining difficulty every N blocks to maintain a constant block time despite varying total hash rate.
**Usage:** "The difficulty adjustment raised the mining threshold after hash rate surged 40% in a week."
**Related:** Block time, proof of work, hash rate, mining target
**Plain:** Mining difficulty rises when more miners join and drops when they leave, keeping the time between blocks steady. The change happens automatically after a set number of blocks.
**Simple:** A contest hands out prizes at a steady pace. If more players join and solve faster, puzzles get harder, so prizes keep that pace.

### Nothing-at-Stake Problem
**Meaning:** A PoS vulnerability where validators can vote for multiple forks at no cost since signing messages is computationally free, requiring slashing penalties to discourage participation in competing chains.
**Usage:** "Slashing mitigates the nothing-at-stake dilemma by penalizing double-signing."
**Related:** Slashing, proof of stake, equivocation, fork choice
**Plain:** In proof-of-stake, signing votes costs almost nothing, so validators can back several competing chains at once. That makes it hard to settle on one chain unless double-signing is penalized.
**Simple:** Voting costs a judge nothing, so a judge backs both rival contestants. With every contender supported, no clear winner emerges until backing two is punished.

### Liveness
**Meaning:** A consensus property ensuring that the network continues to progress and new transactions are eventually confirmed, even under partial faults or network partitions.
**Usage:** "Liveness guarantees the chain keeps finalizing new blocks without stalling."
**Related:** Safety, finality, consensus, partition
**Plain:** Liveness means the network keeps adding new blocks to the blockchain, even if some parts are broken or not working. It prevents the system from stopping completely.
**Simple:** You send a message on a chat app. Even if some servers are down, the message still shows up eventually.

### Safety
**Meaning:** A consensus property preventing conflicting histories from being finalized simultaneously, guaranteeing that all honest nodes agree on finalized state.
**Usage:** "Safety ensures no two competing blocks are both finalized by the network."
**Related:** Liveness, finality, consensus, partition
**Plain:** Safety in blockchain means that all honest participants agree on the final state, preventing conflicting versions of history from being confirmed at the same time.
**Simple:** Two clerks try to record different final totals. The rules accept only one, so every honest clerk ends up with the same ledger.

### Samurai (Sync Committee)
**Meaning:** A committee of validators selected pseudo-randomly in each period to serve as light-client signers, updating header information for clients without running full nodes.
**Usage:** "The sync committee of 512 validators signs block headers every period for light client updates."
**Related:** Validator, period, light client, header
**Plain:** A small group of validators (computers that check new blocks) is picked at random for each period. They sign summaries of recent blocks so lightweight apps can follow the chain without storing all of it.
**Simple:** A rotating panel of referees signs each day's scoreboard, so fans at home trust the score without watching every game.

### Casper FFG (Friendly Finality Gadget)
**Meaning:** Ethereum's finality gadget that overlays PoS checkpoints on the block chain, allowing validators to vote on epoch-boundary blocks for economic finality via supermajority.
**Usage:** "Casper FFG finalizes epochs when two-thirds of validators check-in with Casper votes."
**Related:** Finality, checkpoint, epoch, supermajority
**Plain:** Validators vote on certain checkpoint blocks in Ethereum. Once two-thirds of the staked value agrees, that checkpoint becomes final, and undoing it would cost the voters much of their deposit.
**Simple:** A class votes on which page of the story is official. Once two-thirds raise hands, that page is glued in for good.

### LMD Ghost Fork Choice
**Meaning:** Ethereum's fork choice algorithm combining Latest Message Driven Greedy Heaviest Observed Subtree to select the canonical chain head based on validator attestations.
**Usage:** "LMD Ghost selects the heaviest subtree as the canonical head by tallying latest validator messages."
**Related:** Fork choice, attestation, validator, chain selection
**Plain:** Ethereum uses this rule to pick its main chain. It counts only each validator's most recent vote, and at every split it follows the branch with the most total support.
**Simple:** Hikers each name a favorite trail, and only their latest pick counts. At every fork, the group takes the branch with more total picks.

### GENESIS Block
**Meaning:** The first block created on a blockchain, containing initial system parameters and the first transaction, serving as the immutable origin of the chain's history.
**Usage:** "The genesis block's coinbase contains the famous Times headline embedded by Satoshi."
**Related:** Block zero, initial state, genesis time, origin
**Plain:** The genesis block is the first block of a blockchain. It sets the starting data, and every later block links back to it, so everyone shares the same starting point.
**Simple:** A shared notebook's first page is written once. Every later page builds on it, so everyone agrees where the record begins.

### Block Time
**Meaning:** The average interval between consecutive blocks being added to the chain, determined by consensus parameters and difficulty or slot duration.
**Usage:** "With a 12-second block time, Ethereum processes transactions rapidly compared to Bitcoin."
**Related:** Slot, epoch, difficulty, latency
**Plain:** Block time is the average wait between one new block and the next. The network's rules, such as puzzle difficulty or fixed time slots, set it.
**Simple:** Buses leave a stop at set gaps. Each bus carries payments; a shorter gap between buses means payments get on board sooner.

### Uncle Block (Ommer)
**Meaning:** A valid block that arrives slightly too late to be included in the main chain and is referenced by a later block, receiving a reduced reward in Ethereum's PoW era.
**Usage:** "The uncle block was included as an ommer, earning the miner 7/8 of the block reward."
**Related:** Block reward, stale block, main chain, reference
**Plain:** An uncle block is a valid block that arrived just too late to join the main chain. A later block references it, and its miner earns a smaller reward in Ethereum's old mining era.
**Simple:** Two miners find blocks at once. One joins the chain; a later block lists the other, so its miner still gets a small prize.

### Orphan Block
**Meaning:** A block whose parent block is unknown or not part of the main chain, typically resulting from simultaneous mining or network propagation delays.
**Usage:** "The orphan block was mined at the same height as a competing block and was discarded."
**Related:** Fork, uncle block, stale block, chain split
**Plain:** A block is orphaned when its parent block isn't recognized as part of the main chain, often because multiple miners found blocks at the same time.
**Simple:** Two miners find blocks at the same time. Only one gets added to the chain; the other becomes an orphan.

### Soft Fork
**Meaning:** A backwards-compatible protocol upgrade where old nodes accept blocks under new rules, typically restricting previously valid transactions without splitting the network if the majority upgrades.
**Usage:** "SegWit was activated via a soft fork, allowing old Bitcoin clients to remain compatible."
**Related:** Hard fork, backward compatible, activation threshold, BIP
**Plain:** A soft fork tightens a blockchain's rules while older software still accepts the new blocks, though some once-valid transactions become invalid. The network stays whole if most block producers, like miners, upgrade.
**Simple:** A club bans one move that was allowed. Members using the old rules still accept every new game, since none uses the banned move.

### Hard Fork
**Meaning:** A non-backwards-compatible protocol change that splits the chain if not all nodes upgrade, creating two separate networks with divergent rules.
**Usage:** "The contentious hard fork split Ethereum into ETH and ETC chains in 2016."
**Related:** Soft fork, chain split, upgrade, backward incompatible
**Plain:** A hard fork is a rule change that older software cannot follow. If some nodes upgrade and others do not, the network splits into two chains with different rules.
**Simple:** A club adopts new rules that clash with the old rulebook. Members who switch and those who keep the old book play separate games.

### Baton Change (Chain Reorganization Depth)
**Meaning:** The depth (number of blocks) of a reorganization, indicating how many blocks were orphaned when the network switched to a competing fork.
**Usage:** "The reorg depth reached 12 blocks before the honest chain took over again."
**Related:** Reorg, fork, finality, depth
**Plain:** When a network drops its current chain for a competing one, this number counts how many recent blocks were thrown away in the switch.
**Simple:** You stacked five cards, then the dealer says another stack wins. You remove your top three cards, so the depth is three.

### Block Propagation
**Meaning:** The process by which a newly produced block spreads across the network via gossip protocols, with speed affecting orphan rates and consensus efficiency.
**Usage:** "Compact block relay accelerated block propagation across the global peer network."
**Related:** Gossip, relay, network, latency
**Plain:** When a miner or validator creates a block, it sends the block to neighboring nodes, who pass it on until most nodes have it. Faster spreading means fewer competing blocks.
**Simple:** A miner finishes a block and tells neighbors. They tell their neighbors, so most miners soon build on that block, not a rival one.

### Proposer
**Meaning:** The validator or miner selected to create the next block in a consensus round, responsible for assembling transactions and broadcasting the proposal.
**Usage:** "The proposer included 200 transactions and collected priority fees from the block."
**Related:** Validator, block production, slot, proposer duty
**Plain:** A proposer is a validator or miner chosen to create the next block in a blockchain network. They gather transactions and share the new block with others.
**Simple:** In a game where players take turns adding cards to a deck, the proposer is the next player who gets to add their cards and show them to everyone.

### Attestation
**Meaning:** A validator's signed statement voting for a specific block or checkpoint, indicating agreement with the chain state in a PoS consensus protocol.
**Usage:** "The attesting validator voted for the head block in its slot during the current epoch."
**Related:** Vote, LMD Ghost, checkpoint, validator
**Plain:** An attestation is a validator's signed vote for a block or checkpoint. It shows the validator agrees with that version of the chain in a proof-of-stake system.
**Simple:** A club keeps a shared logbook. Each member signs a card naming the newest page they see, and signed cards count as votes.

### Justified Checkpoint
**Meaning:** An epoch boundary block that has received sufficient votes to be considered justified, moving toward finalization when subsequent epochs justify further checkpoints.
**Usage:** "The epoch 100 beacon block became justified after 2/3 of validators attested to it."
**Related:** Finalized checkpoint, epoch, supermajority, Casper FFG
**Plain:** A justified checkpoint is an epoch's first block that has received votes from validators holding at least two-thirds of the total stake. It is not final yet; it becomes final once a later checkpoint is also justified.
**Simple:** A club votes on Monday's notes. Members holding two-thirds of the voting shares sign, so they're approved. They're permanent only after Tuesday's notes also win.

### Finalized Checkpoint
**Meaning:** A checkpoint block that is justified and has a justified successor in the following epoch, making it irreversible under PoS safety guarantees.
**Usage:** "Epoch 99 was finalized when epoch 100's checkpoint justified it, making reorg impossible."
**Related:** Justified checkpoint, finality, epoch, supermajority
**Plain:** A finalized checkpoint is a justified checkpoint followed by a justified checkpoint in the next epoch. Under proof-of-stake safety rules, it is treated as permanent.
**Simple:** A club's Monday notes win two-thirds of signatures. Tuesday's notes, which build on Monday's, also win two-thirds, so Monday's notes become permanent.

### Equivocation
**Meaning:** A validator signing two conflicting messages for the same slot or vote, a slashable offense indicating malicious or faulty behavior in consensus.
**Usage:** "The client bug caused validator equivocation, triggering slashing penalties."
**Related:** Slashing, double sign, validator, penalty
**Plain:** A validator signs two different messages at the same time, breaking the agreement process. This is a serious mistake that can lead to penalties.
**Simple:** A validator tries to approve two different block choices at once, like saying yes to both a red and blue button press, which gets them in trouble.

### Correlation Penalty
**Meaning:** In Ethereum proof of stake, an extra penalty on a slashed validator that grows with the total stake slashed around the same time, about 18 days before and after. An isolated mistake costs little; a mass violation costs far more.
**Usage:** "Running every key on the same setup raises our correlation penalty risk if a bug gets them all slashed together."
**Related:** slashing, validator, Restaking
**Plain:** When a validator (a computer helping confirm records) is punished for breaking rules, the fine grows if many others were punished around the same time.
**Simple:** One student caught copying loses a few points. If half the class is caught copying that month, each loses far more.

### Inactivity Leak
**Meaning:** A gradual drain of stake from offline validators during periods when finality stalls, designed to restore liveness by reducing the set of inactive validators' voting weight.
**Usage:** "The inactivity leak gradually reduced offline validators' balances until finality resumed."
**Related:** Correlation penalty, liveness, validator balance, finality stall
**Plain:** When too many validators are offline for the chain to finalize blocks, the offline ones slowly lose stake. Their voting weight shrinks until active validators can finalize again.
**Simple:** A class vote needs most students' votes. Absent students' votes lose weight each day, until those who showed up are enough to decide.

### Checkpoint (Epoch Boundary)
**Meaning:** The first block of each epoch on Ethereum's beacon chain, used for finality voting and determining the canonical chain checkpoint.
**Usage:** "Validators check in on the epoch-boundary block to justify and finalize the checkpoint."
**Related:** Epoch, finality, Casper FFG, beacon chain
**Plain:** A checkpoint is the first block of each epoch, a set period on Ethereum's beacon chain. Validators vote on checkpoints to agree on the chain and move toward finality.
**Simple:** A class bookmarks the first page of each chapter. Students vote on the bookmarks, so everyone agrees which version of the book to follow.

### Sync Committee
**Meaning:** A rotating committee of 512 validators per period (256 epochs) that sign block headers for light clients, enabling lightweight chain verification.
**Usage:** "Light clients verify headers signed by the current sync committee members."
**Related:** Light client, validator, header, period
**Plain:** A sync committee is a group of 512 validators, replaced every 256 epochs, that signs block headers. Light clients rely on these signatures to check the chain without downloading every block.
**Simple:** A phone can't read a whole ledger. It checks the signatures of 512 chosen signers on each page's summary, and trusts pages they signed.

### Light Client
**Meaning:** A client that verifies blockchain state using succinct proofs (headers, committees) rather than downloading full blocks, enabling resource-constrained devices to participate.
**Usage:** "The mobile light client verifies transactions using sync committee signatures instead of full node data."
**Related:** Full node, header verification, sync committee, proof
**Plain:** A light client checks if blockchain transactions are valid without downloading all the data. It uses quick proofs from other nodes to confirm the state, letting devices with less power join the network.
**Simple:** Your phone checks if a crypto transaction is real by looking at a short code from a group of trusted computers, instead of downloading all the blockchain data.

### Full Node
**Meaning:** A node that downloads and verifies all blocks and transactions, maintaining the complete blockchain state and participating in consensus propagation.
**Usage:** "Running a full node lets you verify transactions independently without trusting third parties."
**Related:** Light client, archive node, validator, synchronization
**Plain:** A full node checks every transaction and block to make sure they follow the rules. It keeps the whole blockchain history and helps agree on the correct version.
**Simple:** You download all the money moves ever made. Then you check each one to see if it's real, and help decide what's the true list.

### Archive Node
**Meaning:** A full node that stores all historical states, providing access to any block's state at any time for querying and research purposes.
**Usage:** "Archive nodes retain every historical slot's state roots for debugging and compliance audits."
**Related:** Full node, state archive, historical query, pruning
**Plain:** An archive node keeps every past version of a blockchain's data. It lets users check any old state, like looking up old records in a library.
**Simple:** Imagine a library that keeps every version of a book. You can check how the book looked years ago, even if it's been updated.

### Pruned Node
**Meaning:** A node that deletes old block data after validation to save disk space, retaining only recent blocks and current state while still able to serve recent queries.
**Usage:** "The pruned node keeps only the last 1000 blocks locally while still serving current chain data."
**Related:** Full node, archive node, state pruning, storage
**Plain:** A pruned node deletes old block data after checking it, keeping only recent blocks and the current state. This saves disk space, and it can still answer questions about recent activity.
**Simple:** After checking each receipt, you shred old ones to free drawer space, keeping this month's. You can still answer questions about recent spending.

### DA Sampling (Data Availability Sampling)
**Meaning:** A technique where light clients randomly sample small portions of block data to probabilistically verify availability, ensuring data was published.
**Usage:** "DA sampling lets light clients gain high confidence data is available by checking a few dozen samples."
**Related:** Data availability, KZG commitment, erasure coding, fraud proof
**Plain:** Light clients download a few randomly chosen small pieces of a block instead of all of it. If every requested piece arrives, they can be fairly confident the whole block's data was published.
**Simple:** You ask a publisher for a few random pages. If every one arrives, you can be fairly sure the whole book was published.

### KZG Commitment (Kate-Zaverucha-Goldberg)
**Meaning:** A cryptographic polynomial commitment scheme used for data availability verification and validity proofs, enabling efficient inclusion and sampling proofs.
**Usage:** "KZG commitments allow the rollup to verify blob data availability on the DA layer."
**Related:** Polynomial commitment, DA sampling, validity proof, blob
**Plain:** A KZG commitment is a short cryptographic value that stands for a whole set of data. With a small proof, anyone can check that a specific piece belongs to that data.
**Simple:** A publisher posts one short seal for a whole book. You get one page plus a small proof, and check the page matches the seal.

### Blob Transaction (EIP-4844)
**Meaning:** A type of transaction carrying large data blobs for rollups, with separate fee market and temporary storage, reducing rollup data costs significantly.
**Usage:** "Blob transactions post rollup batch data at a fraction of regular calldata gas cost."
**Related:** Calldata, data availability, rollup, fee market
**Plain:** A blob transaction carries big data chunks for rollups, using a different fee system and temporary storage to cut costs for processing large amounts of data.
**Simple:** Sending a blob transaction is like mailing a large package separately from regular mail, so it costs much less to include in a batch delivery.

### Erasure Coding
**Meaning:** A data encoding technique that adds redundancy so original data can be reconstructed from any subset of shards, improving availability and fault tolerance.
**Usage:** "Erasure coding splits block data into chunks that light clients can sample individually."
**Related:** Data availability, sampling, redundancy, reconstruction
**Plain:** Erasure coding splits data into pieces and adds extra calculated pieces. Even if some pieces are lost, the original can be rebuilt from enough of the remaining ones.
**Simple:** You split a note across envelopes and add backup envelopes made by a formula. If some get lost, enough of the rest rebuild the note.

### BFT (Byzantine Fault Tolerance)
**Meaning:** The property of a system to tolerate malicious behavior from up to a minority of participants while maintaining correct operation on safety and liveness.
**Usage:** "Tendermint's BFT consensus tolerates up to 33% Byzantine validators."
**Related:** Safety, liveness, Tendermint, PBFT
**Plain:** Byzantine fault tolerance means a system keeps working correctly even when some participants fail or act maliciously. In typical blockchain protocols, this holds only while fewer than one-third of participants are faulty.
**Simple:** A class votes on a plan while some students lie about their votes. The result stays right if liars are fewer than a third.

### PBFT (Practical Byzantine Fault Tolerance)
**Meaning:** A classical BFT consensus protocol where nodes engage in pre-prepare, prepare, and commit phases to agree on a block, requiring 2/3 honest responses.
**Usage:** "PBFT requires three-phase voting to reach consensus under Byzantine conditions."
**Related:** BFT, pre-prepare, commit, voting
**Plain:** PBFT is a way for computers to agree on one result even if some give wrong answers. One computer proposes a block, then the others confirm in two rounds, each needing about two-thirds.
**Simple:** One friend proposes a movie. The group then confirms it twice; each round needs two-thirds matching before the movie is picked.

### Tendermint
**Meaning:** A BFT consensus engine that provides instant finality through two-round voting (pre-vote and pre-commit), used by Cosmos chains and others.
**Usage:** "The chain uses Tendermint for one-block finality with 2/3 validator supermajority."
**Related:** BFT, pre-vote, pre-commit, Cosmos
**Plain:** Tendermint is software that lets a network of validators agree on each new block. They vote in two rounds, and a block is final once a two-thirds majority commits.
**Simple:** A leader suggests a movie. Friends vote once to show interest, then vote again to commit. Once two-thirds commit, the choice is final.

### Pre-vote
**Meaning:** The first voting round in Tendermint where validators signal intent to accept a proposed block, requiring 2/3 votes to move to pre-commit.
**Usage:** "Pre-votes tally before the network proceeds to the pre-commit phase."
**Related:** Pre-commit, Tendermint, voting round, block proposal
**Plain:** In Tendermint, a pre-vote is the first voting round, where each validator signals whether it accepts the proposed block. Once more than two-thirds pre-vote for the same block, validators move on to pre-commit.
**Simple:** A leader suggests a pizza topping. Friends say yes or no aloud. If over two-thirds say yes, a second vote locks it in.

### Pre-commit
**Meaning:** The second voting round in Tendermint where validators lock in a block decision after seeing sufficient pre-votes, finalizing the block upon 2/3 agreement.
**Usage:** "Pre-commits from 2/3 of validators finalized the block in the current height."
**Related:** Pre-vote, Tendermint, finality, block commitment
**Plain:** Pre-commit is the second voting round. A validator that has seen enough pre-votes for a block locks in its choice, and the block is final once two-thirds pre-commit.
**Simple:** After hearing two-thirds say yes to a pizza topping, each friend promises to order it. Once two-thirds promise, the order is final.

### Proof of Authority (PoA)
**Meaning:** A consensus mechanism where block producers are identified entities (authorities) with reputations at stake, often used in private or consortium chains.
**Usage:** "The enterprise PoA chain relies on known validator identities instead of token staking."
**Related:** Private chain, consortium, validator identity, permissioned
**Plain:** In Proof of Authority, only approved organizations with known identities create blocks. Because their reputations are at stake, they have a reason to act honestly, rather than putting up tokens.
**Simple:** Several banks share one record book, and only they may add records. A bank that cheats would be exposed by name and lose its reputation.

### Proof of History (PoH)
**Meaning:** A verifiable delay function (VDF) used by Solana to timestamp events, providing a shared clock for ordering without relying solely on network message propagation time.
**Usage:** "PoH creates a cryptographic clock that timestamps each transaction as it enters the validator."
**Related:** Solana, VDF, timestamps, ordering
**Plain:** Proof of History, used by Solana, is a chain of calculations that must run one step after another. Where an event appears in that chain proves its order, without waiting for network messages.
**Simple:** Each step in a long chain of calculations needs the previous result. An entry stamped at step 500 must come after one at step 200.

### Proof of Elapsed Time (PoET)
**Meaning:** A consensus lottery mechanism using trusted execution environments (TEEs) to generate random wait times, ensuring fair leader election with minimal energy use.
**Usage:** "PoET uses Intel SGX enclaves to assign random wait periods for block proposals."
**Related:** TEE, SGX, lottery, leader election
**Plain:** A system uses secure areas in a computer to give each participant a random waiting time. The one who waits the shortest time gets to add the next block, using little energy.
**Simple:** In a game, each player gets a random timer. The one whose timer ends first gets to take the next turn, and everyone checks the timer was fair.

### Delegated Proof of Stake (DPoS)
**Meaning:** A PoS variant where token holders vote for a small set of delegates (block producers) who secure the network, trading decentralization for performance.
**Usage:** "EOS uses DPoS with 21 elected block producers to achieve high throughput."
**Related:** Delegates, block producers, voting, performance trade-off
**Plain:** Token holders vote for a small group of delegates who create the blocks. Fewer producers make the network faster, but control is less spread out.
**Simple:** Club members vote for a few friends to record every score. Fewer recorders finish faster, but fewer people control the scorebook.

### Liquid Staking
**Meaning:** A staking mechanism that issues a liquid token representing staked assets, allowing users to earn staking rewards while retaining liquidity for DeFi use.
**Usage:** "Liquid staking tokens like stETH let users stake ETH while using the receipt token in DeFi."
**Related:** Staking, LST, DeFi, yield
**Plain:** When you stake cryptocurrency, you get a special token that represents your staked amount. This token can be used in other financial apps while you still earn rewards from staking.
**Simple:** You lock up some ETH to support a network. In return, you get stETH, which you can trade or use in other apps without touching your original ETH.

### Restaking
**Meaning:** The practice of reusing staked assets (or their liquid staking derivatives) to secure additional networks or services for extra yield, amplifying both rewards and slashing risk.
**Usage:** "EigenLayer restaking lets stETH secure multiple AVSs simultaneously for compounded rewards."
**Related:** Liquid staking, AVS, slashing risk, shared security
**Plain:** Restaking means reusing already staked assets to help secure additional networks or services for extra rewards. It also adds risk, because misbehavior on any of them can cost you some of your stake.
**Simple:** You pledge one deposit to guarantee good work at two buildings, earning pay from both. Failing at either can cost part of it.

### MEV-Boost
**Meaning:** Middleware that separates block building from block proposing in Ethereum PoS, allowing validators to outsource block construction to maximize MEV revenue.
**Usage:** "Validators using MEV-Boost auction block space to the highest-bidding builder."
**Related:** Builder, relay, proposer, MEV
**Plain:** MEV-Boost lets an Ethereum validator accept finished blocks from outside builders instead of assembling its own. Builders bid to have theirs chosen, and the validator takes the highest bid.
**Simple:** Bakers prepare cake boxes and bid for the host to serve theirs. The host picks the highest bid, so the host earns without baking.

### Proposer-Builder Separation (PBS)
**Meaning:** An architectural pattern splitting block proposal from block building, where builders optimize block contents for MEV while proposers simply sign and broadcast.
**Usage:** "PBS reduces centralization risks by separating MEV extraction from validator duties."
**Related:** MEV-Boost, builder, proposer, relay
**Plain:** Proposer-Builder Separation splits block creation into two jobs. Builders arrange transactions to earn the most, while proposers only sign and broadcast the chosen block.
**Simple:** One person packs a delivery box to earn the most; another only seals and ships it. The shipper never decides what goes inside.

### Beacon Chain
**Meaning:** Ethereum's PoS consensus layer chain that coordinates validators, finality, and cross-shard communication while the execution layer handles transactions.
**Usage:** "The beacon chain finalizes blocks produced on the execution layer."
**Related:** Execution layer, PoS, finality, validator registry
**Plain:** The Beacon Chain is Ethereum's proof-of-stake consensus chain. It tracks validators and their votes and makes blocks final, while a separate execution layer processes the transactions.
**Simple:** Judges vote on each ledger page. Once enough agree, the page is marked final and very hard to undo, while clerks write the entries.

### Execution Layer
**Meaning:** The chain layer responsible for executing transactions and maintaining state (formerly Eth1), interacting with the consensus layer via the Engine API.
**Usage:** "The execution layer processes EVM transactions while the beacon chain handles consensus."
**Related:** Beacon chain, EVM, state, Engine API
**Plain:** The execution layer runs transactions and keeps the network's record of balances and data. It follows the consensus layer, which decides which blocks are accepted.
**Simple:** A cashier scans each purchase and updates the stock count. A separate manager decides which day's receipts count as official.

### Slot
**Meaning:** A fixed time interval (12 seconds on Ethereum) during which a validator may propose a block in PoS consensus.
**Usage:** "Each slot, a pseudo-random validator is chosen to propose the next block."
**Related:** Epoch, block time, proposer, duty
**Plain:** In proof-of-stake, a slot is a fixed time window, 12 seconds on Ethereum, in which one chosen validator may propose a new block.
**Simple:** A bell rings every 12 seconds. Each ring, one randomly picked player gets a turn to add the next page to the shared book.

### Attestation Committee
**Meaning:** A subset of validators randomly assigned to attest to a specific block/slot, ensuring coverage and security through distributed voting.
**Usage:** "Each slot's attestation committee includes 128 validators verifying the block."
**Related:** Committee, attestation, slot, random selection
**Plain:** A small group of validators is randomly chosen to vote on a particular block in a particular time slot. Random picking spreads the checking across many validators.
**Simple:** A teacher randomly picks a few students to check and vote on each finished puzzle. Random picks spread the checking across the whole class.

### RANDAO
**Meaning:** Ethereum's randomness beacon generating unpredictability for validator selection using contributions from proposers across slots.
**Usage:** "RANDAO's contribution from each block proposer seeds the next validator's selection."
**Related:** Randomness, validator selection, VDF, beacon
**Plain:** RANDAO is Ethereum's way to make unpredictable random numbers for choosing validators. Each block proposer mixes in its own secret contribution, so no one can easily predict the result.
**Simple:** Each player secretly picks a number, and all the numbers get mixed together. No one knows the final mix until everyone has added theirs.

### VRF (Verifiable Random Function)
**Meaning:** A cryptographic function producing pseudo-random outputs with proofs, used in various chains for fair leader election and committee selection.
**Usage:** "The VRF output deterministically selects the next block proposer."
**Related:** Randomness, leader election, proof
**Plain:** A VRF is a cryptographic tool that turns a secret key and an input into a random-looking number plus a proof. Anyone can check the number is correct, so selection is fair.
**Simple:** Each player runs a private number machine with their own key; it prints a number and a proof stamp. Anyone can check the stamp.

### VDF (Verifiable Delay Function)
**Meaning:** A mathematical function that takes sequential time to compute but is quick to verify, used for trustless randomness beacons and timestamps.
**Usage:** "The VDF ensures at least 10 minutes pass between randomness generation and revelation."
**Related:** Randomness, delay, RANDAO, proof of history
**Plain:** A calculation that must be done step by step, so it takes a set minimum time, yet anyone can check the answer quickly. It is used to make fair random numbers and timestamps.
**Simple:** Solving a maze takes many steps, one after another. Checking a marked path from start to finish takes only seconds.

### Fork Choice Rule
**Meaning:** The algorithm nodes use to select the canonical chain among competing forks, typically based on weight (work, stake, or votes).
**Usage:** "The fork choice rule selects the chain with the greatest accumulated weight."
**Related:** LMD Ghost, head selection, chain weight, canonical chain
**Plain:** Nodes choose the main chain by comparing the total weight of competing chains, usually based on work, stake, or votes.
**Simple:** Imagine a race where each team's score adds up. The team with the highest total score wins, even if they were slower at first.

### Canonical Chain
**Meaning:** The chain that the network currently accepts as the true history, typically the longest or heaviest chain following the fork choice rule.
**Usage:** "After the reorg resolved, the alternate chain became canonical and the previous was orphaned."
**Related:** Fork choice, reorg, main chain
**Plain:** The canonical chain is the version of the blockchain's history the network currently accepts as true. Nodes pick it using a rule, usually the longest or heaviest chain.
**Simple:** Two friends write different versions of a shared diary. The group keeps the longer, better-supported one as the real diary and drops the other.

### Weight (Chain Weight)
**Meaning:** A metric quantifying a chain's cumulative support (PoW work, PoS attestations), used to decide which fork is canonical during splits.
**Usage:** "The fork with greater weight became canonical as nodes switched to it."
**Related:** Fork choice, canonical chain
**Plain:** Chain weight measures how much total work or support a chain has behind it. When a chain splits, nodes treat the heavier branch as the main one.
**Simple:** Two roads split from one point. Townspeople sign up behind the one they prefer; the road with more signatures becomes the official route.

### Genesis Validator
**Meaning:** A validator present at chain launch when the genesis state is created, often part of the initial deposit contract or genesis allocation.
**Usage:** "Genesis validators were pre-funded in the genesis state for the network launch."
**Related:** Genesis block, initial validators, launch
**Plain:** A genesis validator is one already registered in a blockchain's starting state, so it is a validator from the moment the chain launches.
**Simple:** A new club opens with a founding-member list already written on page one, so those members can vote from day one.

### Staking Deposit
**Meaning:** The act of locking tokens into the staking contract to activate a validator identity, typically requiring a minimum amount (e.g., 32 ETH on Ethereum).
**Usage:** "The staking deposit of 32 ETH activated the validator keypair on the beacon chain."
**Related:** Validator activation, deposit contract, stake
**Plain:** To become a validator, you lock a minimum amount of tokens in a special program on the chain, called a contract. That activates your validator so it can help secure the network and earn rewards.
**Simple:** You put 32 ETH in a locked deposit box with your key's ID. The network then lets that key take part in running it.

### Withdrawal Credentials
**Meaning:** The address or contract specified at validator deposit time that will receive rewards and eventual withdrawals from the staking balance.
**Usage:** "Withdrawal credentials point to a hardware wallet address for validator rewards."
**Related:** Validator, staking, withdrawal, credential
**Plain:** When joining, a validator sets the address that will receive its rewards and, later, its returned stake.
**Simple:** You write your mailbox address on a sign-up form. Later, every payout and your returned deposit get sent to that mailbox, nowhere else.

### Exit (Validator Exit)
**Meaning:** The voluntary process of a validator deactivating and withdrawing its stake from the PoS network after the required exit queue period.
**Usage:** "The validator queued an exit, waiting in the churn limit before stake withdrawal."
**Related:** Withdrawal, churn, queue, validator lifecycle
**Plain:** A validator can choose to stop validating by joining an exit queue. After waiting its turn, it can withdraw its stake.
**Simple:** A staff member tells the boss they're quitting, waits in a line of other leavers, then collects their saved deposit.

### Churn Limit
**Meaning:** A rate limit on how many validators can enter or exit per epoch, throttling network changes to maintain stability.
**Usage:** "The churn limit allows only 4 validator activations per epoch to prevent sudden shifts."
**Related:** Epoch, activation queue, exit queue
**Plain:** A blockchain network limits how many validators can join or leave in each period. This prevents sudden changes that might disrupt the network's stability.
**Simple:** A club door lets only a few people in or out each round, so the membership never changes too suddenly.

### Inactivity Leak (continued)
**Meaning:** A mechanism that drains stake from offline validators when the chain cannot finalize, restoring finality by reducing the weight of absent validators.
**Usage:** "The extended inactivity leak eventually drained enough offline stake to resume finalization."
**Related:** Liveness, finality, validator balance
**Plain:** When a blockchain cannot finalize blocks because too many validators are offline, the network gradually drains the offline validators' stake. Their weight shrinks until the remaining validators can finalize again.
**Simple:** A club can't approve anything because too many members stopped showing up. Over time, absent members' voting shares shrink until those present can approve again.

### Slash
**Meaning:** To penalize a validator's stake for provable misbehavior (double-signing, surround voting) by burning tokens, deterring attacks.
**Usage:** "The validator was slashed for double-signing, losing 1 ETH as penalty."
**Related:** Slashing, penalty, equivocation
**Plain:** A validator who acts dishonestly in a blockchain network loses some of their tokens as punishment, which helps keep the network secure.
**Simple:** A player who breaks the rules in a game loses some of their points, so others are less likely to cheat too.

### Safety Fault (Accountable Safety)
**Meaning:** A condition where two conflicting blocks are both finalized, implying at least 1/3 of validators violated protocol (provably slashable).
**Usage:** "Accountable safety guarantees that safety violations identify the guilty validators for slashing."
**Related:** Safety, slashing, finality violation
**Plain:** A safety fault is when two conflicting blocks are both finalized, meaning permanently confirmed. This proves at least one-third of validators broke the rules, so they can be identified and penalized.
**Simple:** Two conflicting wall plans each get approval from enough inspectors. Signed papers show those who approved both, so they lose their deposits.

### Weak Subjectivity
**Meaning:** The assumption that nodes joining after a long offline period need a recent trusted checkpoint to determine the canonical chain, as old validator keys may have been compromised.
**Usage:** "Weak subjectivity requires nodes to fetch a recent checkpoint if they've been offline for months."
**Related:** Checkpoint, long-range attack, trust assumption
**Plain:** When a node comes back online after being offline for a long time, it needs a recent trusted checkpoint to know which blockchain is correct, because old keys might be unsafe.
**Simple:** After months away from a club, you can't tell which member list is real, so you ask a trusted friend for the latest one.

### Long-Range Attack
**Meaning:** An attack where an adversary with old validator keys (whose stake has been withdrawn) builds an alternate chain from genesis to rewrite history.
**Usage:** "Weak subjectivity checkpoints protect against long-range attacks using stale keys."
**Related:** Weak subjectivity, checkpoint, old keys
**Plain:** An attacker uses old validator keys, whose stake was already withdrawn, to build a fake chain from the very beginning and rewrite history. Recent trusted checkpoints help new nodes reject it.
**Simple:** A former employee keeps an old badge and forges years of sign-in sheets. A guard holding last week's trusted copy spots the fake.

### Nothing-at-Stake (reprise)
**Meaning:** The free voting problem in naive PoS where validators sign multiple forks costlessly, mitigated by slashing and fork-choice rules penalizing equivocation.
**Usage:** "Slashing solves nothing-at-stake by making double-voting expensive."
**Related:** Slashing, equivocation, fork choice
**Plain:** In a blockchain system using proof-of-stake, validators can support multiple competing versions of the blockchain without cost, but penalties are applied to discourage this behavior.
**Simple:** A validator tries to approve two different blockchains at once, but gets fined for it, so they choose one instead.

### Block Reward
**Meaning:** The newly minted tokens paid to the block producer (miner/validator) as compensation for securing the network, typically decreasing via halving or issuance schedule.
**Usage:** "The block reward of 3.125 BTC incentivizes miners to secure the Bitcoin network."
**Related:** Issuance, halving, subsidy, incentive
**Plain:** A block reward is the newly created tokens paid to the miner or validator who adds a block. It pays them for securing the network and often shrinks over time on a set schedule.
**Simple:** A worker adds a checked page to a shared ledger and is paid with newly made coins. Under many schedules, that pay shrinks over time.

### Halving
**Meaning:** A scheduled reduction of block rewards by half (Bitcoin every 210,000 blocks), decreasing new supply issuance over time.
**Usage:** "The 2024 halving reduced Bitcoin's block reward from 6.25 to 3.125 BTC."
**Related:** Block reward, supply schedule, deflationary
**Plain:** Bitcoin's block reward is cut in half at regular intervals, slowing the rate at which new coins are created.
**Simple:** Every 210,000 blocks, Bitcoin miners get half as much new money as before, like getting paid less for the same work over time.

### Transaction Fee (Block Fee)
**Meaning:** Optional user-paid fees included to prioritize transaction inclusion, distributed to block producers as additional incentive beyond block rewards.
**Usage:** "Users paid high transaction fees during congestion to get included in the next block."
**Related:** Gas, priority fee, base fee, proposer revenue
**Plain:** When many people want to send transactions at once, they pay extra fees to make their transactions happen faster. These fees go to the people who add transactions to the blockchain.
**Simple:** During a sale, you pay more to get your order processed before others. The extra money goes to the store clerk who handles your order.

### Base Fee (EIP-1559)
**Meaning:** A dynamically adjusted minimum fee per gas unit in Ethereum transactions, burned post-London upgrade rather than paid to validators.
**Usage:** "The base fee adjusts algorithmically based on block gas usage, burning ETH with each transaction."
**Related:** EIP-1559, priority fee, gas, burning
**Plain:** Ethereum transactions have a minimum cost that changes based on network demand. This cost is burned, not given to validators.
**Simple:** At a busy ticket booth, the minimum price rises with the line. Everyone pays it, and the booth tears up that money instead of paying staff.

### Priority Fee (Tip)
**Meaning:** The optional additional amount per gas paid directly to the block proposer to incentivize inclusion ahead of other transactions at the same base fee.
**Usage:** "The priority fee of 2 gwei ensures the transaction is selected first in the block."
**Related:** Base fee, gas price, tip, inclusion
**Plain:** A priority fee is an extra amount added to a transaction to encourage a block proposer to include it sooner. It's optional and paid directly to the proposer.
**Simple:** At a busy counter, you add a small extra payment for the clerk so your order is more likely to be handled before others.

### Burn (Token Burn)
**Meaning:** The permanent destruction of tokens by sending them to an unspendable address or removing from circulation, often reducing supply per protocol rules.
**Usage:** "EIP-1559's base fee burn destroys ETH, potentially making the asset deflationary during high usage."
**Related:** Supply reduction, deflationary, EIP-1559
**Plain:** Burning permanently destroys tokens by sending them to an address nobody can spend from, or otherwise removing them. This lowers the total supply according to protocol rules.
**Simple:** You drop a coin into a locked box with no key. It can never be spent again, so fewer coins remain.

### Inflation
**Meaning:** An increase in token supply over time, typically via block rewards or staking emissions, potentially diluting holders unless offset by burning or demand.
**Usage:** "Annual inflation of 0.5% was offset by base fee burning during peak network usage."
**Related:** Supply, emissions, burn, deflationary
**Plain:** More tokens are created over time, which can lower their value if not balanced by burning or increased demand.
**Simple:** A game hands every player extra coins daily. With more coins around chasing the same items, each coin buys less.

### Deflation
**Meaning:** A decrease in token supply over time through burning mechanisms or capped issuance, potentially increasing scarcity value.
**Usage:** "The token's deflationary burn mechanism reduced supply by 2% annually."
**Related:** Burn, supply reduction, scarcity
**Plain:** Deflation is a falling token supply, caused by burning tokens or capping new issuance. With fewer tokens available, each one may become scarcer and more valuable.
**Simple:** A game removes some coins from play every day. As fewer coins remain, each one becomes harder to find and may be worth more.

### Supply Cap (Max Supply)
**Meaning:** The maximum total number of tokens that will ever exist, often hard-coded in the protocol (e.g., Bitcoin's 21 million cap).
**Usage:** "Bitcoin's 21 million supply cap enforces absolute scarcity."
**Related:** Issuance schedule, halving, scarcity
**Plain:** A supply cap is the maximum number of tokens that can ever exist, often built into the protocol's rules. Bitcoin's cap is 21 million, so no more can be created beyond that.
**Simple:** A bakery's license allows only 100 loaves ever. After the hundredth loaf, no more can be baked, however many customers ask.

### Circulating Supply
**Meaning:** The number of tokens currently available in the market, excluding locked, burned, or unissued tokens, used for market cap calculations.
**Usage:** "Circulating supply of 19.6 million BTC reflects mined coins minus lost keys."
**Related:** Total supply, max supply, market cap
**Plain:** Circulating supply counts the tokens currently available to trade, leaving out those locked, burned, or not yet created. Multiplying it by price gives market cap.
**Simple:** A bakery baked many loaves, but some are locked in the back room. Only loaves on the shelf can be bought now, so only those count.

### Total Supply
**Meaning:** The total number of tokens created (mined, minted) minus those burned, often reported alongside circulating supply for dilution analysis.
**Usage:** "Total supply includes vesting tokens not yet circulating in the market."
**Related:** Circulating supply, minted, burned
**Plain:** Total supply is the number of tokens created so far, minus any burned. It includes tokens not yet available for trading, such as those still vesting.
**Simple:** A bakery counts every loaf it has baked and not thrown away, including loaves still in the back room, not just shelf ones.

### Miner
**Meaning:** A participant in a PoW network who expends computational resources to find valid block hashes and earn block rewards.
**Usage:** "Miners compete globally to solve the hash puzzle and claim the block reward."
**Related:** Hash rate, mining pool, ASIC
**Plain:** A miner uses powerful computers to solve complex math problems. When they find the right answer, they get a reward for adding a block to the blockchain.
**Simple:** Imagine a race where each runner solves a puzzle. The first to solve it gets a prize and adds their solution to a shared list.

### Mining Pool
**Meaning:** A collective of miners who combine hash power and share rewards proportionally, smoothing income variance and reducing orphan risk.
**Usage:** "The mining pool distributed rewards proportionally to each miner's contributed shares."
**Related:** Miner, shares, payout, hashrate
**Plain:** Miners join groups to combine their computing power. They share the rewards they earn from finding blocks, making income more steady.
**Simple:** Five friends team up to solve puzzles. When they win a prize, they split it based on how much each helped solve the puzzle.

### ASIC (Application-Specific Integrated Circuit)
**Meaning:** Specialized hardware designed exclusively for cryptocurrency mining (e.g., SHA-256 for Bitcoin), maximizing hash rate per watt but centralizing mining to manufacturers.
**Usage:** "Modern Bitcoin mining is dominated by ASICs far more efficient than GPU rigs."
**Related:** Miner, GPU, efficiency, specialization
**Plain:** An ASIC is a machine built for one mining task only. It does much more mining per unit of electricity than a general computer, but it can concentrate mining among the few companies that build it.
**Simple:** A calculator built for one puzzle type solves it far faster on less electricity than a laptop. Miners buy it, so a few makers supply most.

### GPU Mining
**Meaning:** Mining using graphics processing units, common for memory-hard algorithms like Ethash, though often less efficient than ASICs for SHA-256 chains.
**Usage:** "GPU mining rigs were popular before Ethereum's Merge shifted them to other chains."
**Related:** ASIC, algorithm, memory-hard
**Plain:** A computer uses its graphics card to solve complex math problems, helping verify transactions on a blockchain. This method is common for certain blockchains but less efficient than specialized machines for others.
**Simple:** You use your video game rig to help a blockchain track payments, but it's slower than a special machine for some blockchains.

### Nakamoto Consensus
**Meaning:** The consensus protocol described in Satoshi's whitepaper combining PoW and longest-chain rule with probabilistic finality based on accumulated work.
**Usage:** "Nakamoto consensus provides probabilistic security through cumulative proof of work."
**Related:** PoW, longest chain, finality
**Plain:** Miners compete to solve puzzles, adding blocks to the chain. The longest chain is considered valid, and security increases as more work is done.
**Simple:** Each miner tries to solve a puzzle first. The chain with the most solved puzzles is the real one, and it gets harder to change as more puzzles are solved.

### Longest Chain Rule (Heaviest Chain Rule)
**Meaning:** The fork choice criterion in Nakamoto consensus selecting the chain with the most cumulative work (or length in simplified descriptions) as canonical.
**Usage:** "Nodes adopt the longest chain, automatically reorganizing away shorter forks."
**Related:** Fork choice, canonical chain, reorg
**Plain:** When a blockchain splits into competing branches, nodes follow the branch with the most total computing effort behind it, usually the longest. Nodes drop the other branch, so they converge on one history.
**Simple:** Two scorekeepers write different records. Everyone trusts the record that took more effort to produce, and the other record gets dropped.

### Probabilistic Finality
**Meaning:** Finality that becomes increasingly certain with each confirmation but never absolute, as deeper reorgs remain theoretically possible though exponentially unlikely.
**Usage:** "Exchanges wait for 6 confirmations given Bitcoin's probabilistic finality."
**Related:** Finality, confirmations, reorg probability
**Plain:** A transaction becomes more certain to be permanent with each confirmation, but there's always a tiny chance it could be reversed if the blockchain changes deeply later.
**Simple:** You send money. Each time a new block is added, it's less likely someone can take it back, but it's never completely impossible.

### Deterministic Finality
**Meaning:** Finality guaranteed by BFT-style consensus where a finalized block can never be reverted, providing absolute certainty after a single confirmation.
**Usage:** "Tendermint chains provide deterministic finality in one block via 2/3 supermajority."
**Related:** BFT, finality, supermajority
**Plain:** Once a block is confirmed by enough nodes, it can't be changed. This happens through a voting process where most nodes agree, making the result certain.
**Simple:** A group of friends agree on a score. Once three out of four say it's final, no one can change it later.

### Economic Finality
**Meaning:** Finality backed by economic penalties (slashing) rather than absolute computation, where reverting finalized state would require destroying massive validator stake.
**Usage:** "Ethereum's economic finality makes reorgizing finalized checkpoints prohibitively expensive."
**Related:** Slashing, Casper FFG, checkpoint
**Plain:** Economic finality ensures a blockchain's record can't be changed without huge financial loss to validators. If they try to reverse a decision, they risk losing their stake.
**Simple:** If a group of players agrees on a score in a game, changing it would mean they all lose their coins.

### Confirmation (Block Confirmation)
**Meaning:** A block's inclusion in the chain and subsequent blocks built atop it, each additional confirmation increasing confidence against reorgs.
**Usage:** "Six confirmations make a Bitcoin transaction practically irreversible."
**Related:** Probabilistic finality, block depth, security
**Plain:** Each new block added to the chain after a transaction confirms it more securely. More confirmations mean it's harder for the chain to change that transaction.
**Simple:** You send Bitcoin. Each new block added to the chain after yours makes it harder for someone to change your transaction.

### Checkpointing (PoA/Consortium)
**Meaning:** Periodically anchoring a sidechain or consortium chain state to a public chain to inherit security and detect tampering.
**Usage:** "The consortium chain checkpoints its state root to Ethereum every hour."
**Related:** Anchoring, sidechain, state root
**Plain:** A group-run chain regularly posts a short summary code (hash) of its current state to a public chain. If old records are later altered, the posted code no longer matches, exposing the tampering.
**Simple:** A club's private ledger posts a summary of its records to a public ledger hourly. Later, if someone edits old entries, the summaries don't match.

### State Root
**Meaning:** A cryptographic hash (Merkle root) representing the entire state of accounts and contracts at a given block height. Rollups post the state root of each L2 batch to L1, where fraud or validity proofs are checked against it.
**Usage:** "The state root in the block header commits to all account balances and contract storage."
**Related:** Merkle root, header, commitment
**Plain:** A state root is one short code, a hash, computed from every account balance and contract's stored data at a given block. If any of that data changes, the code changes.
**Simple:** A school writes one code from every student's balance. When one balance changes, the code changes, so a mismatch shows the lists differ.

### Merkle Tree
**Meaning:** A binary tree of hashes where leaves are transaction hashes and internal nodes combine pairs, enabling efficient inclusion proofs.
**Usage:** "Merkle proofs let light clients verify a transaction without downloading the entire block."
**Related:** Inclusion proof, hash tree, verification
**Plain:** A Merkle tree turns each transaction into a short code (hash), then repeatedly joins pairs of codes into new codes until one top code remains. That lets someone prove a transaction is included without the whole block.
**Simple:** Eight receipts each get a code; pairs of codes merge repeatedly into one top code. Change any receipt, and the top code changes.

### Merkle Proof
**Meaning:** A set of hashes allowing verification that a specific transaction or data point is included in a Merkle root without revealing the full dataset.
**Usage:** "The Merkle proof verified the payment was included in the block's transaction root."
**Related:** Merkle tree, inclusion, verification
**Plain:** A Merkle proof is a short list of hashes (short codes) that lets you recompute the Merkle root from one transaction. If your result matches the known root, the transaction is included, without the full list.
**Simple:** You combine one receipt's code with a few supplied codes. If the result equals the sealed box's top code, that receipt is inside.

### Header (Block Header)
**Meaning:** Block metadata containing parent hash, transaction root, state root, timestamp, difficulty/nonce, enabling lightweight chain verification.
**Usage:** "Light clients download only block headers to track the chain tip efficiently."
**Related:** State root, tx root, light client
**Plain:** A block header holds key info about a block, like its parent, transactions, and time. It lets devices check the blockchain without full details.
**Simple:** A phone checks a block's header to know if it's part of the real chain, without downloading all the data.

### Timestamp (Block Time)
**Meaning:** The time recorded in a block header indicating when the block was created, used for difficulty adjustments and ordering.
**Usage:** "The block timestamp shows it was mined at 14:32 UTC."
**Related:** Block time, header, ordering
**Plain:** A block's header records when the block was created. The network uses these times to order blocks and to adjust how hard mining is.
**Simple:** A miner stamps the time on a new block. If blocks arrive too fast by those stamps, the network makes mining harder.

### Nonce (PoW Nonce)
**Meaning:** A field in PoW blocks that miners vary to find a hash below the difficulty target, acting as the proof-of-work solution.
**Usage:** "Miners iterate the nonce billions of times per second searching for a valid hash."
**Related:** Proof of work, hash target, mining
**Plain:** Miners change a number in a block to find a hash that meets the difficulty target, proving they did the work.
**Simple:** A miner changes a number in a block until the hash starts with enough zeros, like finding a special code.

### Hash Target
**Meaning:** The maximum acceptable hash value for a valid PoW block, adjusted via difficulty to maintain target block time.
**Usage:** "The hash target determines how many leading zeros a valid block hash must have."
**Related:** Difficulty, PoW, nonce
**Plain:** The hash target is the highest number a valid block hash may be. The network lowers it when blocks come too fast and raises it when too slow, keeping block times steady.
**Simple:** A contest accepts only numbers below 500. Winners appear too fast, so the limit drops to 300, making winning harder.

### Sybil Attack
**Meaning:** An attack where one entity creates many fake identities/nodes to gain disproportionate influence, mitigated by stake, work, or identity costs.
**Usage:** "Proof of stake's capital cost prevents Sybil attacks by requiring real economic exposure."
**Related:** Identity, validator, eclipse, stake
**Plain:** In a Sybil attack, one person creates many fake identities to gain more influence in a network. Networks reduce it by making each identity cost something, such as money, effort, or verified identity.
**Simple:** One person makes 100 fake accounts to win a vote. If each account costs a fee, 100 votes cost 100 fees, so cheating gets expensive.

### Eclipse Attack
**Meaning:** An attack isolating a victim node by controlling all its peer connections, feeding it a false view of the chain.
**Usage:** "The eclipse attack partitioned the victim node, showing it a minority fork."
**Related:** Sybil, peer connections, isolation
**Plain:** In an eclipse attack, an attacker controls all of a node's connections to other nodes. The node then hears only what the attacker sends, so it can be shown a false version of the chain.
**Simple:** Every neighbor you ask for news works for one liar. Because they're your only source, you believe their false story.

### staking (token staking)
**Meaning:** Locking tokens in a proof-of-stake protocol so they back a validator's honest behavior, earning rewards and risking slashing for misbehavior. The term is also used loosely for depositing tokens into contracts for yield.
**Usage:** "We run our own validator rather than staking through an exchange."
**Related:** Proof of Stake (PoS), Staking Deposit, Liquid Staking, slashing
**Plain:** Staking means locking up your coins to help run and secure a blockchain. You earn rewards, but can lose some if the validator cheats.
**Simple:** Like putting down a deposit to be a referee: fair calls earn you a fee, cheating costs the deposit.

### execution client and consensus client (EL and CL clients)
**Meaning:** The two pieces of software a post-Merge Ethereum node runs together. The execution client (such as Geth, Nethermind, Reth) processes transactions and keeps state; the consensus client (such as Lighthouse, Prysm, Teku) follows proof-of-stake consensus. They talk via the Engine API.
**Usage:** "The node is stuck syncing because the consensus client lost its connection to the execution client."
**Related:** Engine API, The Merge, Validator, client diversity
**Plain:** An Ethereum node runs two programs side by side: one processes transactions and balances, and the other agrees with the network on which blocks are official.
**Simple:** Like a restaurant with a cook who makes the dishes and a manager who decides which orders are confirmed.

### Merkle Patricia Trie (MPT, state trie)
**Meaning:** Ethereum's authenticated key-value data structure combining a radix (Patricia) trie with Merkle hashing. It stores accounts, contract storage, transactions and receipts so a single root hash in the block header commits to all of it and supports inclusion proofs.
**Usage:** "Storage proofs walk the Merkle Patricia Trie from the state root down to the slot."
**Related:** Merkle Tree, Merkle Proof, world state (Ethereum state), Light Client
**Plain:** A Merkle Patricia Trie is the special tree-shaped filing system Ethereum uses for all its data. One short fingerprint at the top proves the whole contents haven't been changed.
**Simple:** Like a tamper seal on a filing cabinet: change any paper inside and the seal number on the front no longer matches.

### network upgrade (Ethereum hard fork names)
**Meaning:** A coordinated, named change to Ethereum's protocol rules, such as Shanghai, Dencun or Pectra, that bundles several EIPs and activates at a set epoch or block. Every node operator must update client software beforehand or fall off the chain.
**Usage:** "The next fork activates next week, so upgrade both clients before the fork epoch."
**Related:** Hard Fork, EIP (Ethereum Improvement Proposal), The Merge, execution client and consensus client (EL and CL clients)
**Plain:** A network upgrade is a planned, named update to Ethereum's rules that switches on at a set time. Everyone running the network must update their software first.
**Simple:** Like a country switching to new traffic rules on a fixed date; drivers who don't learn them get pulled over.

### staking pool (stake delegation)
**Meaning:** An arrangement where holders combine or delegate tokens to a validator operator who runs the node, sharing rewards minus a fee. It lets users stake without the minimum amount or the hardware, while concentrating stake and slashing risk with the operator.
**Usage:** "Most users won't run a validator, so offer staking through a pool with a 10% fee."
**Related:** Validator, Slashing, Liquid Staking, Proof of Stake (PoS)
**Plain:** A staking pool lets many people combine their coins and hand them to an expert who runs the network computer. Everyone shares the rewards, minus a fee.
**Simple:** Like joining a lottery syndicate: everyone chips in, one person handles the tickets, and winnings get split.

### The Merge
**Meaning:** Ethereum's September 2022 transition from proof of work to proof of stake, joining the original execution chain with the Beacon Chain consensus layer. It cut the network's energy use by over 99% and ended mining on Ethereum.
**Usage:** "Since The Merge, block times are a fixed 12 seconds instead of random mining intervals."
**Related:** Proof of Stake (PoS), Proof of Work (PoW), execution client and consensus client (EL and CL clients), network upgrade (Ethereum hard fork names)
**Plain:** The Merge was Ethereum's 2022 switch from energy-hungry mining to staking, where people lock up coins to secure the network. It cut energy use by more than 99%.
**Simple:** Like swapping a plane's jet engines for electric ones mid-flight, without the passengers landing.

### world state (Ethereum state)
**Meaning:** The full set of account data in Ethereum at a given block: every address's balance, nonce, contract code and storage. Each block's state root commits to it, and executing a block's transactions moves it from one state to the next.
**Usage:** "Archive nodes keep every historical world state, so we can query balances at any old block."
**Related:** Merkle Patricia Trie (MPT, state trie), Merkle Proof, EVM (Ethereum Virtual Machine), Light Client
**Plain:** The world state is a complete snapshot of everything on Ethereum at one moment: every account's balance and every smart contract's data.
**Simple:** Like the full balance sheet of every account at a bank at closing time each day.

### client diversity
**Meaning:** Spreading a blockchain's validators and nodes across several independent software implementations so a bug in one client cannot finalize an invalid chain or halt the network. On Ethereum, no client should hold more than one third of stake.
**Usage:** "Over 70% of validators run the same client; one bug could finalize a bad block, so we're switching."
**Related:** execution client and consensus client (EL and CL clients), Validator, Finality, Slashing
**Plain:** Client diversity means making sure a blockchain's computers run several different software programs, so one program's bug can't break the whole network.
**Simple:** Like a city getting water from several reservoirs, so one contaminated source doesn't leave everyone without water.

### Engine API
**Meaning:** The authenticated JSON-RPC interface between an Ethereum consensus client and its execution client, used to pass new blocks for validation, update the fork choice and build new block payloads. Communication is secured with a shared JWT secret.
**Usage:** "The beacon node logs Engine API errors; check the JWT secret matches on both clients."
**Related:** execution client and consensus client (EL and CL clients), JSON-RPC, Fork Choice Rule, JWT (JSON Web Token)
**Plain:** The Engine API is the private channel two halves of an Ethereum node use to talk: one asks the other to check and build blocks.
**Simple:** Like the intercom between a restaurant's front desk and its kitchen, with a password so nobody else can place orders.

### PeerDAS (Peer Data Availability Sampling, EIP-7594)
**Meaning:** An Ethereum feature, activated with the Fusaka upgrade in December 2025, in which nodes store and check only sampled columns of erasure-coded blob data. It allows more rollup data per block without each node downloading everything.
**Usage:** "PeerDAS is what lets the network raise the blob count without crushing home stakers."
**Related:** DA Sampling, blob, erasure coding, KZG commitment
**Plain:** Each computer checks only small random pieces of the data, yet together they can be confident that all of it is there.
**Simple:** Friends each checking a few pages of a book to make sure no chapter is missing.

### blob base fee (blob gas price)
**Meaning:** The separately adjusted price for blob data on Ethereum, which rises when blocks carry more blobs than the target and falls when they carry fewer. It moves independently of the normal base fee and strongly affects rollup costs.
**Usage:** "L2 fees doubled because the blob base fee spiked, not because execution got expensive."
**Related:** blob, base fee, rollup, PeerDAS
**Plain:** The changing price for storing rollup data on Ethereum. More demand makes it go up.
**Simple:** A car park with its own price board, separate from the toll on the road leading to it.

### distributed validator technology (DVT)
**Meaning:** A method of splitting one proof-of-stake validator's duties and key among several machines or operators, with a threshold needed to sign. The validator survives single failures and no participant holds the full key.
**Usage:** "Run the validator with DVT across three regions so one outage doesn't cost us attestations."
**Related:** validator, threshold signature scheme, slashing, staking pool
**Plain:** Several computers jointly act as one validator, so it keeps working if one of them fails.
**Simple:** A bank vault that opens when any three of four managers turn their keys.

### BLS signature aggregation (Boneh-Lynn-Shacham)
**Meaning:** A signature scheme whose signatures can be combined into one short signature that verifies for many signers. Ethereum's proof of stake relies on it, because checking every validator's vote separately would be too expensive.
**Usage:** "We use BLS signature aggregation so 500 votes fit in a single 96-byte signature."
**Related:** attestation, ECDSA, Schnorr, threshold signature scheme
**Plain:** Many signatures are squeezed into one, which can still be checked against everyone who signed.
**Simple:** One stamp showing that all thirty parents agreed to the trip, instead of thirty separate letters to check.

### Verkle tree
**Meaning:** A tree structure that uses vector commitments instead of plain hashes, giving much smaller proofs than a Merkle Patricia trie. Ethereum planned it as a route to stateless clients, but has set it aside in favour of a hash-based binary tree, partly because its elliptic-curve basis is not quantum-resistant.
**Usage:** "The old roadmap relied on a Verkle tree for small witnesses, the current drafts use a binary tree."
**Related:** Merkle tree, Merkle Patricia Trie, stateless client
**Plain:** A way to organise data so that proving one entry is correct takes very little extra information.
**Simple:** Proving your seat number with a ticket stub instead of bringing the whole seating plan.

### stateless client (statelessness)
**Meaning:** A node that validates blocks without storing the full state, using proofs, called witnesses, that accompany each block. It lowers hardware requirements, but someone must still hold the state and supply the proofs.
**Usage:** "A stateless client could verify the chain on a phone because the block brings its own witness."
**Related:** Verkle tree, full node, light client, world state
**Plain:** A computer that checks new blocks without keeping all the data. The needed pieces arrive together with the block.
**Simple:** An open-book exam where each question comes with exactly the page you need.
