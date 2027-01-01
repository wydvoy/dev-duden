# Running nodes and validators

Terms from operating blockchain nodes, clients and validators.

### running a node (self-hosted node)
**Meaning:** Operating your own chain client instead of relying on a provider. It gives independent verification, privacy and no third-party limits, at the cost of hardware, disk growth, upgrades and monitoring.
**Usage:** "We run our own node for the indexer and keep a provider as backup."
**Related:** node (blockchain node), RPC endpoint (RPC URL), state pruning, sync status (eth_syncing)
**Plain:** You operate your own computer that holds and checks the blockchain records.
**Simple:** Growing your own vegetables instead of buying them: more control, more work.

### Geth (go-ethereum)
**Meaning:** A widely used Ethereum execution client written in Go. It processes transactions, keeps state, serves the JSON-RPC API and works together with a consensus client.
**Usage:** "Geth is still syncing, so don't trust the balances it returns yet."
**Related:** client (blockchain client), Hyperledger Besu, JWT secret (engine API secret), devp2p and libp2p
**Plain:** One of the main programs that runs an Ethereum computer. It handles the transactions and stores the records.
**Simple:** The engine of an Ethereum node, which needs a second program, the navigator, to follow the network.

### Nethermind, Besu, Erigon and Reth
**Meaning:** Alternative Ethereum execution clients written in C#, Java, Go and Rust. They follow the same protocol rules as Geth but differ in performance, storage and features, and using several strengthens client diversity.
**Usage:** "Switch a few validators to a minority client, not everyone should run Geth."
**Related:** Geth (go-ethereum), client diversity, Hyperledger Besu, chaindata (node database)
**Plain:** Other programs that do the same job as Geth, made by different teams.
**Simple:** Several car makers building vehicles that all follow the same traffic rules.

### Prysm, Lighthouse, Teku, Nimbus and Lodestar
**Meaning:** Ethereum consensus clients, written in Go, Rust, Java, Nim and TypeScript. They follow the beacon chain, handle proof-of-stake agreement and direct an execution client, and can run validators alongside.
**Usage:** "Pick a consensus client that fewer operators use, it's safer for the network."
**Related:** client diversity, validator client (VC), checkpoint sync, Geth (go-ethereum)
**Plain:** Programs that help an Ethereum computer agree with others on which blocks count.
**Simple:** The part of the crew that decides which route is official, while another part does the driving.

### validator client (VC)
**Meaning:** The process that holds or reaches validator keys and performs duties such as proposing blocks and attesting. It gets chain information from a consensus client and should never run twice with the same keys.
**Usage:** "Stop the old validator client and wait before starting the new one, or we risk slashing."
**Related:** validator key and withdrawal key, doppelganger protection, slashing protection database, remote signer (Web3Signer)
**Plain:** The program that signs a validator's votes and blocks.
**Simple:** The clerk with the official stamp, who must never have a twin stamping at another desk.

### bitcoind and bitcoin-cli
**Meaning:** bitcoind is Bitcoin Core's background node process that validates and relays and offers RPC. bitcoin-cli is the command-line client that sends requests to it.
**Usage:** "Run bitcoin-cli getblockchaininfo to see how far bitcoind has synced."
**Related:** Bitcoin Core, regtest, initial block download (IBD), RPC endpoint (RPC URL)
**Plain:** One program runs the Bitcoin node quietly in the background, the other lets you type commands to it.
**Simple:** A machine running in the basement and the remote control you use to ask it questions.

### initial block download (IBD)
**Meaning:** The first synchronization of a new Bitcoin node, which downloads and verifies the chain from the genesis block. It takes a long time and heavy disk and CPU use, even if old blocks are pruned afterwards.
**Usage:** "IBD is at 60 percent, the node can't serve the wallet yet."
**Related:** bitcoind and bitcoin-cli, state pruning, chain head (chain tip), snap sync (fast sync)
**Plain:** The first big catch-up where a new computer downloads and checks the whole history.
**Simple:** Reading a long book from page one before joining the discussion.

### snap sync (fast sync)
**Meaning:** A sync method that downloads recent state and block data and then verifies it against the chain's headers, instead of replaying every old transaction. Snap sync is Geth's default successor to fast sync.
**Usage:** "Use snap sync for the app node, we don't need to replay history."
**Related:** Geth (go-ethereum), checkpoint sync, state (on-chain state), initial block download (IBD)
**Plain:** A quicker way for a new node to catch up by copying the current records instead of redoing all past work.
**Simple:** Taking a photo of the current scoreboard rather than replaying every match.

### checkpoint sync
**Meaning:** Starting a consensus client from a recent finalized state supplied by a trusted source instead of from genesis. It finishes quickly and avoids long-range attacks, but you should verify the checkpoint from independent sources.
**Usage:** "Checkpoint sync got the beacon node up in minutes."
**Related:** client (blockchain client), snap sync (fast sync), finality, trust assumption
**Plain:** A new node begins from a recent, agreed snapshot instead of the very beginning.
**Simple:** Joining a long game from a saved point that several players confirm.

### sync status (eth_syncing)
**Meaning:** An Ethereum RPC method that returns false when the node considers itself synced, or otherwise an object with progress such as current and highest block. Check it alongside the latest block age.
**Usage:** "The health check calls eth_syncing and also verifies the head isn't stale."
**Related:** chain head (chain tip), Geth (go-ethereum), RPC failover (fallback provider), snap sync (fast sync)
**Plain:** A question to a node: are you caught up yet?
**Simple:** Asking a delivery app if the map is still downloading before you trust its directions.

### chain head (chain tip)
**Meaning:** The newest block a node currently considers part of the best chain. It can still be replaced in a reorg until finalized, so apps choose how far behind the head they trust data.
**Usage:** "Our node's head is lagging behind the explorer, something's wrong with peering."
**Related:** block height, reorg handling (indexer rollback), block tag (latest, safe, finalized, pending), finality
**Plain:** The latest block a computer knows about, which may still change.
**Simple:** The last line in a notebook written in pencil until it is later inked over.

### peer (network peer)
**Meaning:** Another node your node is connected to, exchanging blocks, transactions and requests. Too few or badly chosen peers can slow syncing or leave a node on a stale view.
**Usage:** "We have only two peers, check the firewall and the listening port."
**Related:** peer discovery (discv5), gossip protocol (gossipsub), bootnode (seed node), peer-to-peer network (P2P network)
**Plain:** A fellow computer that yours is directly talking to.
**Simple:** A neighbor you swap news with: the more you have, the less likely you miss something.

### peer discovery (discv5)
**Meaning:** The way a node finds other nodes to connect to. Ethereum's discv5 is a UDP protocol that looks up node records in a distributed hash table, starting from known bootnodes.
**Usage:** "Open the UDP port too, discv5 can't find peers if only TCP gets through."
**Related:** bootnode (seed node), peer (network peer), devp2p and libp2p, distributed hash table
**Plain:** How a new computer finds other computers in the network to talk to.
**Simple:** Moving to a town and asking the first people you meet to introduce you to others.

### bootnode (seed node)
**Meaning:** A well-known node or DNS seed that a new node contacts first to learn about other peers. It only helps with introductions and doesn't decide which chain is valid.
**Usage:** "Pass our own bootnode to the private network nodes, the public ones won't know them."
**Related:** peer discovery (discv5), peer (network peer), devp2p and libp2p, node (blockchain node)
**Plain:** The first contact a new computer calls to find others.
**Simple:** A welcome desk that tells newcomers who else is in the building.

### gossip protocol (gossipsub)
**Meaning:** A way to spread messages by having each node pass them on to some peers, which pass them further. Ethereum's consensus layer uses libp2p's gossipsub with topics for blocks and attestations.
**Usage:** "Attestations arrive late when our gossip mesh is thin."
**Related:** devp2p and libp2p, peer (network peer), broadcast (transaction broadcast), peer-to-peer network (P2P network)
**Plain:** News spreads because each computer tells a few others, until everyone knows.
**Simple:** A rumor at school: tell three friends, they each tell three, and soon everyone has heard.

### devp2p and libp2p
**Meaning:** Networking stacks for blockchain nodes. devp2p is Ethereum's execution layer protocol suite, while libp2p is a modular library used by Ethereum consensus clients and many other chains.
**Usage:** "The execution client talks devp2p and the beacon node talks libp2p, so they need separate ports."
**Related:** gossip protocol (gossipsub), peer discovery (discv5), peer-to-peer network (P2P network), node (blockchain node)
**Plain:** Two sets of rules that let blockchain computers connect and talk to each other.
**Simple:** Two different phone systems in one building, each with its own numbers.

### JWT secret (engine API secret)
**Meaning:** A shared secret file that the consensus and execution clients use to authenticate calls over the Engine API, through JSON Web Tokens. Both must point to the same file, and it shouldn't be exposed.
**Usage:** "The clients can't talk, check they both read the same jwt.hex."
**Related:** Geth (go-ethereum), client (blockchain client), Engine API, JSON Web Token
**Plain:** A shared password that lets the two halves of an Ethereum node trust each other.
**Simple:** Two coworkers agree on a secret word before either takes instructions from the other.

### state pruning
**Meaning:** Removing old state versions a node no longer needs to verify new blocks, to save disk space. A pruned node can't answer queries about balances or storage far in the past.
**Usage:** "We pruned the node, so historical eth_call now needs an archive node."
**Related:** archive node, state bloat (state growth), chaindata (node database), missing trie node error
**Plain:** Throwing away old records to free up space while keeping what is needed today.
**Simple:** Recycling last year's receipts while keeping your current account balance.

### chaindata (node database)
**Meaning:** The directory where a node stores blocks, receipts and state, typically in a key-value database. It grows over time, needs fast SSD storage and can be damaged by an unclean shutdown.
**Usage:** "The disk is filling up, move chaindata to a bigger NVMe drive."
**Related:** LevelDB, RocksDB and MDBX, state pruning, Geth (go-ethereum), running a node (self-hosted node)
**Plain:** The folder that holds a node's copy of the blockchain.
**Simple:** The filing cabinet of the node: it keeps growing, so it needs room and quick drawers.

### LevelDB, RocksDB and MDBX
**Meaning:** Embedded key-value storage engines that blockchain nodes use to keep blocks and state. RocksDB grew out of LevelDB, and MDBX is a memory-mapped store favored by clients such as Erigon and Reth.
**Usage:** "Compaction in the key-value store is eating disk I/O during sync."
**Related:** chaindata (node database), key-value store, state (on-chain state), state pruning
**Plain:** Small database engines built into node software to store data by lookup key.
**Simple:** Three styles of card index inside the node, each filing entries by a label for quick lookup.

### missing trie node error
**Meaning:** An error from an Ethereum node asked about state it no longer has, usually an old block on a pruned node. Use an archive node or a recent block. It can also indicate a damaged database.
**Usage:** "The script queries a block from last month, that's why we get missing trie node."
**Related:** state pruning, archive node, chaindata (node database), block tag (latest, safe, finalized, pending)
**Plain:** The node was asked about old records it has already thrown away.
**Simple:** Asking a shop for a receipt from years ago that it has since shredded.

### RPC endpoint (RPC URL)
**Meaning:** The web or socket address where an app sends JSON-RPC requests to a node, to read data and broadcast transactions. Each chain needs its own, and what it returns is trusted unless verified.
**Usage:** "Put the RPC URL in the environment file, not in the source code."
**Related:** public RPC vs private RPC, RPC API key, node (blockchain node), JSON-RPC
**Plain:** The web address your app uses to talk to the blockchain. RPC means remote procedure call, a way of asking another computer to do something.
**Simple:** The phone number you call to ask the network questions or place an order.

### public RPC vs private RPC
**Meaning:** A public RPC is a free shared endpoint with tight limits and no guarantees. A private one is tied to your key or run by you, giving higher limits and reliability. This differs from an MEV-protected endpoint.
**Usage:** "The public RPC throttled us during the launch, switch to our own endpoint."
**Related:** RPC endpoint (RPC URL), RPC API key, private RPC (MEV-protected RPC), RPC rate limit (429 from provider)
**Plain:** A free shared connection that can be slow, or a dedicated one that is more dependable.
**Simple:** Public Wi-Fi in a café versus your own home connection.

### RPC rate limit (429 from provider)
**Meaning:** The provider rejecting requests because you exceeded your allowed rate or quota, often with HTTP 429 Too Many Requests. Handle it with backoff, batching, caching and smaller log ranges.
**Usage:** "The backfill hits 429s, add exponential backoff and shrink the block range."
**Related:** RPC API key, RPC failover (fallback provider), backfill (historical indexing), exponential backoff
**Plain:** You asked too many questions too quickly, so the service makes you wait.
**Simple:** A counter clerk says "one at a time" when you hand over a hundred forms at once.

### WebSocket subscription (eth_subscribe)
**Meaning:** A persistent connection on which a node pushes new block headers, matching logs or pending transaction hashes after an eth_subscribe call. Messages can be missed on disconnect, so reconnect and backfill.
**Usage:** "Subscribe to newHeads and refetch any gap after a reconnect."
**Related:** event listener (contract event subscription), backfill (historical indexing), RPC endpoint (RPC URL), eth_getTransactionReceipt
**Plain:** An open line where the node tells your app about new activity as it happens.
**Simple:** Keeping a phone call open so a friend can shout news, instead of calling every minute.

### RPC failover (fallback provider)
**Meaning:** Automatically switching to another endpoint when one errors, times out or falls behind the chain head. Check that the fallback is synced and on the same chain ID.
**Usage:** "The fallback kicked in when the primary node lagged five blocks."
**Related:** RPC endpoint (RPC URL), sync status (eth_syncing), chain head (chain tip), RPC node provider
**Plain:** A backup connection that takes over when the main one fails.
**Simple:** A spare generator that switches on when the power goes out.

### RPC API key
**Meaning:** A key a node provider issues to identify your app, apply limits and bill usage. A key shipped in frontend code is visible to anyone, so restrict it by domain or proxy the requests.
**Usage:** "Rotate that RPC key, it's sitting in the public bundle."
**Related:** RPC endpoint (RPC URL), RPC rate limit (429 from provider), secret management, RPC node provider
**Plain:** A password-like code that tells the provider which app is asking.
**Simple:** A membership card: it says who you are and how much you may use.

### block tag (latest, safe, finalized, pending)
**Meaning:** A word used in place of a block number in Ethereum RPC calls. latest is the newest block, safe is very unlikely to reorg, finalized is settled by consensus and pending includes not yet mined transactions.
**Usage:** "Read balances for payouts at finalized, not latest."
**Related:** finality, chain head (chain tip), reorg handling (indexer rollback), eth_getBalance
**Plain:** A label saying how fresh or how certain the information you ask for should be.
**Simple:** Choosing between a live score, a score confirmed at halftime or the official final result.

### eth_getBalance
**Meaning:** An Ethereum RPC method that returns an address's native coin balance in wei at a chosen block, as a hex string. Token balances come from calling the token contract instead.
**Usage:** "eth_getBalance only gives ETH, call balanceOf for the token."
**Related:** wei, block tag (latest, safe, finalized, pending), RPC endpoint (RPC URL), balanceOf
**Plain:** A request that asks how much of the network's main coin an address has.
**Simple:** Checking the cash in a wallet, not the vouchers stored elsewhere.

### eth_getTransactionReceipt
**Meaning:** An RPC method returning the receipt of a mined transaction, including status, gas used and emitted logs. It returns null while the transaction is pending or unknown.
**Usage:** "Poll for the receipt and check status, a mined transaction can still have reverted."
**Related:** failed transaction (reverted transaction), event log, pending transaction, eth_getTransactionCount
**Plain:** A request for the proof slip of a transaction, showing whether it worked.
**Simple:** Asking for a receipt: it only exists once the purchase has been processed, and it says success or failure.

### eth_getTransactionCount
**Meaning:** An RPC method returning how many transactions an address has sent at a given block, which is the next nonce to use. With the pending tag it also counts those waiting in the mempool.
**Usage:** "Fetch the count with the pending tag before queueing the next transaction."
**Related:** nonce, nonce too low, block tag (latest, safe, finalized, pending), pending transaction
**Plain:** A request that tells you the next serial number for your account's transactions.
**Simple:** Looking at your checkbook to see which check number comes next.

### eth_getStorageAt
**Meaning:** An RPC method that reads the raw 32-byte value in a contract's storage slot at a given address and block. You need the storage layout to interpret it, including private variables and proxy implementation addresses.
**Usage:** "Read the EIP-1967 slot with eth_getStorageAt to find the implementation."
**Related:** storage slot, proxy contract, storage layout, encryption (on public chains)
**Plain:** A request that peeks directly into a blockchain program's memory cell.
**Simple:** Opening a numbered drawer directly, even if the program has no button to show it.

### eth_feeHistory
**Meaning:** An RPC method returning recent base fees, how full blocks were and requested percentiles of priority tips. Wallets and bots use it to estimate EIP-1559 fees.
**Usage:** "Set the tip from the median in eth_feeHistory instead of a hardcoded value."
**Related:** base fee, priority fee, fee market, EIP-1559
**Plain:** A request for recent fee prices, used to guess what to pay now.
**Simple:** Checking the last few days' ticket prices before deciding what to offer.

### validator key and withdrawal key
**Meaning:** An Ethereum validator uses an online signing key for attestations and blocks, while withdrawal credentials, an address or a separate key, control where the staked ETH and rewards go. Losing or leaking each has different consequences.
**Usage:** "Keep the withdrawal side offline, only the signing key belongs on the validator machine."
**Related:** validator client (VC), slashing, remote signer (Web3Signer), solo staking (home staking)
**Plain:** One key does the daily work, and a separate one controls where the money goes.
**Simple:** A shop employee has the till key, but only the owner can empty the safe.

### validator index
**Meaning:** The number the beacon chain assigns to each validator in its registry. Tools, explorers and monitoring use it to identify duties, balances and performance.
**Usage:** "Search the explorer by validator index to see the missed proposals."
**Related:** validator key and withdrawal key, activation queue and exit queue, validator uptime, beacon chain
**Plain:** A validator's own ID number on the network.
**Simple:** Like a runner's bib number: it's how everyone looks up your results.

### solo staking (home staking)
**Meaning:** Running your own validator on your own hardware with your own stake, without a staking company. You earn the rewards directly and carry the responsibility for uptime, upgrades and key safety.
**Usage:** "For solo staking, use a reliable machine and don't run a hot backup with the same keys."
**Related:** validator client (VC), staking rewards, slashing, running a node (self-hosted node)
**Plain:** Locking your own coins and running the computer yourself to help secure the network and earn rewards.
**Simple:** Running your own small guesthouse instead of letting an agency manage it.

### missed attestation
**Meaning:** A validator failing to submit its vote in time, or having it arrive too late. It forfeits the reward and takes a small penalty, which is minor compared with slashing unless many validators are offline together.
**Usage:** "We had a few missed attestations after the restart, nothing serious."
**Related:** attestation inclusion delay, validator uptime, inactivity leak, staking rewards
**Plain:** A validator didn't cast its vote in time, so it loses a little.
**Simple:** Skipping a roll call costs you a small fine, not your job.

### validator uptime
**Meaning:** The share of time a validator is online and performing its duties. Rewards depend on it, and attestation effectiveness is a better measure than whether the process is merely running.
**Usage:** "Uptime looks fine but effectiveness dropped, our peers are slow."
**Related:** missed attestation, attestation inclusion delay, staking rewards, monitoring (on-chain monitoring)
**Plain:** How reliably a validator stays connected and does its job.
**Simple:** A shop that is open but slow to serve still loses sales.

### doppelganger protection
**Meaning:** A validator client check at startup that watches the network for a short period to see whether its keys are already active elsewhere, and refuses to sign if so. It lowers but doesn't remove the risk of slashing.
**Usage:** "Leave doppelganger protection on after the migration, a few missed votes are cheaper than slashing."
**Related:** validator client (VC), slashing protection database, slashing, missed attestation
**Plain:** A safety check that makes sure the same validator isn't running twice.
**Simple:** Before signing in, you look whether someone is already using your account.

### slashing protection database
**Meaning:** A local record of the blocks and attestations a validator has signed, which the client checks before signing again to avoid conflicting messages. Export and import it when moving keys between machines.
**Usage:** "Export the slashing protection data before you move the keys to the new server."
**Related:** doppelganger protection, slashing, validator client (VC), remote signer (Web3Signer)
**Plain:** A diary of everything the validator has signed, so it never signs two conflicting things.
**Simple:** A notebook of checks you've written, so you never write two with the same number.

### remote signer (Web3Signer)
**Meaning:** A separate service that holds validator or account keys and signs requests sent by clients, so keys need not live on the node machine. Web3Signer is an open-source example with slashing protection.
**Usage:** "Put Web3Signer on a locked-down host and let the validator client call it."
**Related:** validator client (VC), slashing protection database, hardware security module, validator key and withdrawal key
**Plain:** The keys are kept on a separate, guarded computer that signs when asked.
**Simple:** Documents go to a locked office where a clerk stamps them, and the stamp never leaves.

### fee recipient
**Meaning:** The execution layer address a validator sets to receive priority fees, and often MEV payments, from blocks it proposes. Consensus rewards go to the validator balance and withdrawals separately.
**Usage:** "Set the fee recipient in the validator client, or the tips go to the wrong place."
**Related:** priority fee, MEV, validator client (VC), staking rewards
**Plain:** The account that gets the tips from blocks your validator creates.
**Simple:** The jar you name where tips from your shift should go.

### graffiti (block graffiti)
**Meaning:** A short field of 32 bytes that a block proposer can fill with any text. It doesn't affect validity and is often used to identify an operator or client.
**Usage:** "Set the graffiti so we can spot our proposals in the explorer."
**Related:** validator client (VC), block height, fee recipient, client diversity
**Plain:** A tiny free note a validator can write into a block it creates.
**Simple:** Signing your name in the corner of a page you wrote.

### activation queue and exit queue
**Meaning:** The waiting lines for validators joining or leaving Ethereum's active set. Limits on how fast stake can change keep the network stable, so waits can be long when many move at once.
**Usage:** "Plan for the exit queue, the funds won't be free the day you request exit."
**Related:** validator index, staking rewards, effective balance, solo staking (home staking)
**Plain:** New and departing validators have to wait their turn.
**Simple:** A nightclub that lets only a few people in or out each minute so the room stays calm.

### effective balance
**Meaning:** A stake figure that the Ethereum consensus layer rounds to whole ETH, with limits, and uses to weight votes, proposals, rewards and penalties. It can differ slightly from the actual balance.
**Usage:** "Your balance went up but the effective balance is unchanged, so duties weigh the same."
**Related:** staking rewards, validator index, activation queue and exit queue, slashing
**Plain:** The rounded amount of locked coins that actually counts for a validator.
**Simple:** A loyalty program counting only full stamps, not half-filled ones.

### staking rewards
**Meaning:** Payments validators receive for attesting correctly, proposing blocks and other duties, plus fees and MEV from proposed blocks. Yield falls as more stake joins, and penalties can offset it.
**Usage:** "Report consensus rewards and execution rewards separately, they land in different places."
**Related:** validator uptime, effective balance, fee recipient, missed attestation
**Plain:** The earnings you get for helping run and secure a proof-of-stake network.
**Simple:** Wages for a guard: more for showing up on time, less when many guards share the job.

### attestation inclusion delay
**Meaning:** The number of slots between the slot a validator attests to and the block that includes its vote. Shorter is better, and long delays reduce rewards and often point to slow connectivity or late processing.
**Usage:** "Average inclusion delay jumped, check CPU load and peer count."
**Related:** missed attestation, validator uptime, peer (network peer), staking rewards
**Plain:** How long it takes for a validator's vote to be recorded.
**Simple:** A ballot mailed late counts for less than one that arrives right away.

### mining rig
**Meaning:** A computer assembled for proof-of-work mining, fitted with GPUs or dedicated ASIC chips, with attention to power use and cooling. Ethereum no longer uses mining, but Bitcoin still does.
**Usage:** "Bitcoin needs ASIC rigs now, a GPU machine won't earn enough to pay its power."
**Related:** proof of work, ASIC, hashrate, mining pool
**Plain:** A specialized computer built to mine coins, using a lot of electricity.
**Simple:** A factory machine that does one job over and over, and the power bill decides if it pays off.

### hash price (hashprice)
**Meaning:** The revenue a miner can expect from one unit of hash rate over a period, usually quoted per petahash per day. It moves with the coin price, transaction fees, the block subsidy and network difficulty.
**Usage:** "Hashprice dropped after the halving, so our older machines no longer cover their power bill."
**Related:** hash rate, difficulty adjustment, halving, mining pool
**Plain:** It shows how much money a given amount of mining computer power earns per day. Miners compare it with their electricity costs.
**Simple:** A taxi driver tracks average earnings per hour on the road. If fuel costs more than that, the car stays parked.

### block template
**Meaning:** The candidate block a node or mining pool assembles from its mempool, with the chosen transactions, a coinbase and the header fields, which miners then hash. It is replaced when a new block arrives or better-paying transactions appear.
**Usage:** "The pool pushed a fresh block template, so the rigs dropped the old job and picked up the new one."
**Related:** coinbase transaction (generation transaction), mempool (memory pool), extranonce, Stratum (mining pool protocol, Stratum V2)
**Plain:** It is the draft of the next block that miners are trying to get accepted. It already lists which payments will be included.
**Simple:** A packed parcel that only lacks a valid stamp. Miners keep trying stamps, and if someone else ships first, they repack.

### extranonce
**Meaning:** Extra bytes in the coinbase transaction that a miner changes after running through every value of the header nonce. Changing them changes the Merkle root, which gives a fresh range of block headers to hash.
**Usage:** "Each worker gets its own extranonce range, so no two machines hash the same headers."
**Related:** nonce (PoW nonce), coinbase transaction (generation transaction), Merkle tree, block template
**Plain:** Mining means guessing numbers. When one counter runs out of numbers, a second counter elsewhere in the block opens up a new set of guesses.
**Simple:** A combination lock with too few dials: after trying every code, you add another dial and start over with fresh combinations.

### merge mining (merged mining)
**Meaning:** A technique that lets miners secure a second Proof of Work chain with the same hashing they do for a parent chain using the same algorithm. The second chain accepts the parent block's proof, provided it commits to the second chain's block.
**Usage:** "The small chain is merge mined with Bitcoin, so attacking it takes far more hash rate than its own coin would attract."
**Related:** Proof of Work (PoW), coinbase transaction (generation transaction), hash rate, 51% attack
**Plain:** Miners protect two blockchains with one round of work and can earn rewards from both, without using extra electricity for the second one.
**Simple:** One night guard watches two neighboring shops from the same spot and gets paid by both owners.

### empty block
**Meaning:** A valid block that contains no user transactions, only what the protocol itself requires, such as the coinbase in Bitcoin. Miners often produce one right after a new block, before they have built a full template.
**Usage:** "That pool mined an empty block twenty seconds after the last one, so it collected the subsidy and no fees."
**Related:** block template, block reward, mempool (memory pool), block validation
**Plain:** It is a page added to the blockchain with no payments on it. It still counts and still earns the creator the basic reward.
**Simple:** A bus leaves on schedule with no passengers. The trip counts, but no tickets were sold.

### selfish mining
**Meaning:** A strategy where a miner or pool keeps found blocks secret, builds a private lead and releases it at moments that orphan honest miners' work. It can earn a larger share of rewards than the miner's hash rate would justify.
**Usage:** "Selfish mining would show up as unusual runs of blocks from one pool and a jump in stale blocks."
**Related:** orphan block, reorg (reorganization), mining pool, honest majority assumption
**Plain:** A miner hides new blocks instead of sharing them, so others waste effort on old information. This gives the hider an unfair edge.
**Simple:** A racer finds a shortcut and keeps quiet while rivals keep running the long route, then reveals the lead at the last moment.

### block validation
**Meaning:** The checks a full node runs on a new block before accepting it, including the proof or signatures from its producer, the block's size or gas limits and the validity of every transaction against current state. Invalid blocks are rejected regardless of who made them.
**Usage:** "Block validation takes too long on that box, and the node keeps falling behind the chain tip."
**Related:** full node, fork choice rule, state root, block propagation
**Plain:** Every computer in the network double-checks a new block on its own. If any rule is broken, it ignores the block.
**Simple:** A cashier checks each banknote before accepting it, even when a trusted regular customer hands it over.

### RandomX and Ethash (memory-hard mining algorithms)
**Meaning:** Proof of Work functions designed to narrow the advantage of specialized chips. RandomX, used by Monero, runs random programs that favor general CPUs, while Ethash, formerly Ethereum's, needs a large dataset in memory and suits GPUs.
**Usage:** "RandomX is built for CPUs, so don't expect your GPU rig to do well on it."
**Related:** ASIC (Application-Specific Integrated Circuit), GPU mining, Proof of Work (PoW), hash rate
**Plain:** These are mining puzzles made so that ordinary computer hardware stays competitive against expensive custom machines.
**Simple:** A cooking contest with a new surprise recipe each round favors an all-round cook over a machine that only makes one dish fast.

### compact blocks (BIP 152)
**Meaning:** A Bitcoin relay method where a node sends the block header and short transaction IDs instead of the full block. The receiver rebuilds the block from its mempool and requests only the transactions it is missing.
**Usage:** "With compact blocks most of the block is already in our mempool, so propagation takes a fraction of the bandwidth."
**Related:** block propagation, mempool (memory pool), full node, mempool policy (relay policy)
**Plain:** Instead of sending every payment again, a computer sends a short list of references, since the other side already has most of them.
**Simple:** You text a friend "the usual groceries plus oat milk" rather than writing out the whole list again.

### mempool policy (relay policy)
**Meaning:** The local rules a node applies to decide which unconfirmed transactions it keeps and forwards, such as fee floors, size limits and accepted script types. These are stricter than consensus rules and can differ between nodes.
**Usage:** "It's consensus valid but nonstandard under relay policy, so most nodes won't pass it on."
**Related:** minimum relay fee, mempool eviction, block validation, replace-by-fee (RBF)
**Plain:** Each computer in the network has its own house rules for which waiting payments it will pass along. A payment can be legal and still not get forwarded.
**Simple:** A shop may refuse very large banknotes even though they are real money. Another shop next door may accept them.

### minimum relay fee
**Meaning:** The lowest fee rate at which a node will accept a transaction into its mempool and forward it to peers. Transactions below it usually never reach miners through the public network, even if they are valid.
**Usage:** "Your transaction pays below the minimum relay fee, so the node rejected it at broadcast."
**Related:** mempool policy (relay policy), sats per vbyte (sat/vB, fee rate), mempool eviction
**Plain:** It is the smallest fee a payment needs so that network computers bother passing it on. It protects them from being flooded with free junk.
**Simple:** A courier won't pick up parcels below a minimum charge, so a cheaper one never leaves your doorstep.

### sats per vbyte (sat/vB, fee rate)
**Meaning:** The unit for Bitcoin fee rates: satoshis paid for each virtual byte of transaction data. Miners generally pick transactions with the highest rates first, so the rate, not the total fee, drives how soon a transaction confirms.
**Usage:** "The mempool is busy, bump it to 25 sat/vB or it'll sit there all day."
**Related:** virtual byte (vbyte, weight unit), satoshi (sat), replace-by-fee (RBF), transaction fee (block fee)
**Plain:** It is the price you pay for the space your payment takes up. A higher price per unit of space gets you in sooner.
**Simple:** Shipping priced by volume: when the truck is nearly full, whoever pays the most per liter of space gets loaded first.

### virtual byte (vbyte, weight unit)
**Meaning:** The size unit for Bitcoin transactions since SegWit. Witness bytes count as one weight unit each and other bytes as four, and virtual size is the total weight divided by four, so signature data is effectively discounted.
**Usage:** "Switching to native SegWit inputs cut the transaction's vbytes, and the fee dropped with them."
**Related:** SegWit (Segregated Witness), sats per vbyte (sat/vB, fee rate), block template
**Plain:** It is how Bitcoin measures the space a payment uses. The signature part counts for less than the rest.
**Simple:** An airline counts your coat at a quarter of its weight, so packing things in the coat saves on the baggage fee.

### mempool eviction
**Meaning:** Removal of unconfirmed transactions from a node's mempool, usually the lowest fee-rate ones, once the pool reaches its memory limit. The node then raises its effective fee floor, and evicted transactions can be rebroadcast later.
**Usage:** "Our batch payment got evicted during the fee spike, so we need to rebroadcast it with a higher fee."
**Related:** mempool policy (relay policy), minimum relay fee, CPFP (Child Pays For Parent), stuck transaction (speed up, cancel)
**Plain:** When the waiting room for payments is full, the ones paying the least are thrown out. The money never left the sender's account.
**Simple:** A full parking garage that removes the lowest-paying car to make room. The car isn't destroyed, it just has to try again.

### chain split
**Meaning:** A lasting divergence where parts of a network follow different chains because their software disagrees about which blocks are valid. Each side extends its own history until the rules are reconciled or the split becomes permanent.
**Usage:** "Half the validators rejected that block, so we have a chain split and deposits should be paused."
**Related:** hard fork, client bug (consensus bug), reorg (reorganization), activation height (fork block)
**Plain:** The network breaks into two groups that each keep their own version of the records. A payment on one side may not exist on the other.
**Simple:** Two copies of a shared family tree are updated by relatives who disagree, and soon the versions no longer match.

### client bug (consensus bug)
**Meaning:** A flaw in node software that makes it judge a block or state transition differently from other implementations or versions. If many nodes run the affected client, the chain can split or stall until they upgrade.
**Usage:** "A consensus bug in one client made it reject a valid block, good thing it only has a small share of validators."
**Related:** client diversity, chain split, block validation, chain halt
**Plain:** One of the programs that runs the network reads a rule wrong. Computers using it stop agreeing with the rest.
**Simple:** One referee's rulebook has a misprint, so that referee calls goals the others reject.

### fork id
**Meaning:** A short identifier, defined for Ethereum in EIP-2124, built from the genesis hash and the fork blocks or times a node has applied. Nodes exchange it during the handshake and drop peers whose rules are incompatible.
**Usage:** "The node finds peers and drops them all right away, check the fork id, it's probably running an old release."
**Related:** network upgrade (Ethereum hard fork names), activation height (fork block), chain ID (EIP-155)
**Plain:** It is a small fingerprint of which rule changes a computer follows. Computers with mismatched fingerprints stop talking to each other early.
**Simple:** Before a board game, players check they use the same edition, and anyone with an incompatible one finds another table.

### activation height (fork block)
**Meaning:** The block number, or on some chains the timestamp or epoch, from which a protocol upgrade's new rules are enforced. Every node needs upgraded software before reaching it, or it ends up following different rules.
**Usage:** "The activation height is about two weeks out, all our nodes need the new release before then."
**Related:** hard fork, soft fork, fork id, chain split
**Plain:** It is the agreed moment when new rules switch on for everyone. Computers that weren't updated in time fall out of step.
**Simple:** A country announces that traffic rules change at midnight on a set day. Drivers must know them before that moment.

### user-activated soft fork (UASF)
**Meaning:** A soft fork enforced by node operators who start rejecting blocks that break the new rule from a set point, without waiting for miner approval. It carries a risk of chain split if much of the hash rate ignores it.
**Usage:** "A UASF only works if exchanges and wallets run it too, otherwise miners can just build elsewhere."
**Related:** soft fork, miner signaling (version bits), chain split, full node
**Plain:** The people running the network's computers impose a stricter rule themselves instead of waiting for miners to agree.
**Simple:** Shoppers jointly decide to buy only labeled products, so producers have to add labels if they want to sell.

### miner signaling (version bits)
**Meaning:** A way for miners to set bits in the block version field to show they are ready to enforce a proposed soft fork. The change locks in once enough blocks in a window signal, as described in BIP 9.
**Usage:** "Signaling is still below the threshold this period, so the soft fork doesn't lock in yet."
**Related:** soft fork, user-activated soft fork (UASF), activation height (fork block), block template
**Plain:** Miners put a small mark on their blocks to say they are ready for a new rule. Enough marks and the rule is scheduled.
**Simple:** Guests tick a box on their reply cards, and the host only books the band once enough boxes are ticked.

### supermajority (two-thirds majority)
**Meaning:** The voting threshold in BFT-style chains, usually more than two thirds of validator stake or votes, needed to justify or finalize a block. It ensures two conflicting decisions can only both pass if over a third of voters misbehave.
**Usage:** "Finality stalled because we dropped below a supermajority of stake online."
**Related:** quorum (validator quorum), finality, stake weight, equivocation
**Plain:** A decision needs clearly more than half: at least around two out of every three votes. This makes it hard to get two opposite decisions approved.
**Simple:** A club of nine needs seven yes votes to change its charter, so two rival changes can't both pass unless several members vote twice.

### quorum (validator quorum)
**Meaning:** The minimum voting power that must back a block or vote before the consensus protocol can act on it. In BFT chains it is typically more than two thirds of the total stake, and without it no decision is made.
**Usage:** "Too many nodes are down to reach quorum, so the chain just waits instead of guessing."
**Related:** supermajority (two-thirds majority), validator set, liveness, safety
**Plain:** Enough of the block checkers must agree before a block counts. If too few show up, nothing gets decided.
**Simple:** A committee can't pass anything while most chairs are empty, however strongly the people present agree.

### validator set
**Meaning:** The group of validators currently allowed to propose blocks and vote, each with a voting power. It changes only by protocol rules, typically at set boundaries such as the end of an epoch, as validators join, exit or are removed.
**Usage:** "The new operator gets into the validator set at the next epoch, until then it just syncs."
**Related:** epoch, validator, stake weight, leader election (proposer selection)
**Plain:** It is the official list of computers that have a vote on new blocks right now.
**Simple:** The starting lineup of a team: others may train alongside, but only listed players count until the lineup changes.

### leader election (proposer selection)
**Meaning:** The rule by which a blockchain picks the validator that may produce the next block, often weighted by stake and using verifiable randomness or a fixed rotation. Predictable choices are easier to plan around but also easier to target.
**Usage:** "Our validator has more stake now, so it gets picked as proposer more often."
**Related:** validator set, VRF (Verifiable Random Function), RANDAO, leader schedule
**Plain:** The network needs to decide whose turn it is to write the next block. Bigger deposits usually get more turns.
**Simple:** A raffle for who hosts the next dinner, where people holding more tickets are drawn more often.

### leader schedule
**Meaning:** On Solana, the list computed in advance for an epoch that states which validator produces blocks in which slots, weighted by stake. Nodes and RPC services use it to forward transactions to current and upcoming leaders.
**Usage:** "Check the leader schedule, our next slots are in a few minutes, so don't restart now."
**Related:** slot, epoch, Proof of History (PoH), leader election (proposer selection)
**Plain:** It is a timetable showing which computer writes blocks at which moment. Everyone can see it ahead of time.
**Simple:** A duty roster on the office wall: you know who takes the phones next and can send your call straight to that person.

### network partition
**Meaning:** A failure where groups of nodes cannot reach each other. Proof of Work chains keep growing on both sides and later discard one branch, while BFT chains stop finalizing in any group that lacks a quorum.
**Usage:** "A routing outage partitioned us from most peers, and the node kept building on a stale branch."
**Related:** reorg (reorganization), quorum (validator quorum), liveness, eclipse attack
**Plain:** Parts of the network lose contact with each other. Each part may carry on alone or freeze until the connection returns.
**Simple:** Two search teams lose radio contact and each makes its own plan. When they reconnect, one plan has to be dropped.

### chain halt
**Meaning:** A state where a network stops producing or finalizing blocks, commonly because of a software bug or too much voting power being offline or in disagreement. It often needs operators to patch and restart their nodes.
**Usage:** "The chain halted at that height, every validator is panicking on the same transaction."
**Related:** liveness, halt and restart (coordinated restart), client bug (consensus bug), quorum (validator quorum)
**Plain:** The blockchain freezes and no new payments go through until the people running it fix the problem.
**Simple:** A stuck escalator: nobody moves up until a technician finds the cause and starts it again.

### halt and restart (coordinated restart)
**Meaning:** A recovery procedure in which validators agree off chain on a block height or state snapshot, install patched software and start again together. The chain resumes once enough voting power is back online.
**Usage:** "The foundation posted restart instructions with the agreed slot, load that snapshot and wait for the others."
**Related:** chain halt, node snapshot (chain snapshot), validator set, client bug (consensus bug)
**Plain:** After a freeze, the operators agree where to pick up and switch their computers back on together.
**Simple:** An interrupted orchestra agrees on a bar number, then everyone starts playing again from there at once.

### synchrony assumption (synchronous, partially synchronous)
**Meaning:** What a consensus protocol takes for granted about message delays. Synchronous designs assume a known upper bound, partially synchronous ones assume the bound holds only after some unknown time, and asynchronous ones assume no bound.
**Usage:** "It's partially synchronous, so during bad network conditions it stalls but shouldn't finalize conflicting blocks."
**Related:** safety, liveness, BFT (Byzantine Fault Tolerance), network partition
**Plain:** It is the protocol's expectation about how quickly messages arrive. Its guarantees depend on whether that expectation holds.
**Simple:** A plan to meet by post works differently if letters always take two days, usually take two days, or may take forever.

### single-slot finality (SSF)
**Meaning:** A design goal in which a block is proposed and finalized within the same slot, so it can no longer be reverted moments after it appears. Ethereum researchers study it as a replacement for finality that takes multiple epochs.
**Usage:** "With single-slot finality, the exchange could credit deposits almost at once."
**Related:** finality, slot, Gasper, BLS signature aggregation (Boneh-Lynn-Shacham)
**Plain:** A new block would become permanent within seconds instead of after many minutes.
**Simple:** A bank transfer that can't be recalled the moment you see it, instead of one that stays reversible for a while.

### honest majority assumption
**Meaning:** The premise that most of the hash power or stake, often more than half or two thirds depending on the protocol, follows the rules. Security guarantees such as finality and resistance to history rewrites hold only while it is true.
**Usage:** "The bridge is only as safe as that chain's honest majority assumption, and the stake there is tiny."
**Related:** 51% attack, supermajority (two-thirds majority), economic finality, Sybil attack
**Plain:** A blockchain stays safe only if most of those with power over it play fair.
**Simple:** A neighborhood watch works while most members are honest. If the cheaters outnumber them, the watch protects nothing.

### Gasper
**Meaning:** Ethereum's Proof of Stake consensus protocol, combining the LMD GHOST fork choice, which picks the chain head, with the Casper FFG finality gadget, which finalizes checkpoints.
**Usage:** "In Gasper the head can still reorg, only finalized checkpoints are locked in."
**Related:** Casper FFG (Friendly Finality Gadget), LMD GHOST fork choice, justified checkpoint, attestation
**Plain:** It is the set of rules Ethereum uses to choose the newest block and later make older blocks permanent.
**Simple:** One rule tells hikers which path is currently favored. A second rule later paves the part everyone has agreed on.

### HotStuff
**Meaning:** A leader-based BFT consensus protocol in which votes go to the leader and are combined into a quorum certificate. Message traffic grows linearly with the number of validators, including when the leader is replaced.
**Usage:** "Their consensus is a HotStuff variant, so adding validators doesn't blow up the message count."
**Related:** PBFT (Practical Byzantine Fault Tolerance), leader election (proposer selection), quorum (validator quorum), BFT (Byzantine Fault Tolerance)
**Plain:** It is a method for many computers to agree, where one coordinator collects the votes so that not everyone has to message everyone.
**Simple:** Instead of all guests phoning each other to fix a date, each replies to one organizer who announces the tally.

### CometBFT
**Meaning:** The consensus engine that succeeded Tendermint Core, used by many Cosmos chains. It handles peer networking and BFT voting and passes ordered transactions to a separate application through ABCI.
**Usage:** "The app hash mismatch shows up in the CometBFT logs, but the bug is in our module."
**Related:** Tendermint, ABCI (Application Blockchain Interface), Cosmos SDK, pre-commit
**Plain:** It is ready-made software that gets the computers of a blockchain to agree on the order of transactions, so builders only write their own app.
**Simple:** A standard engine that car makers drop into different bodies. Each maker designs the car and reuses the engine.

### ABCI (Application Blockchain Interface)
**Meaning:** The interface between CometBFT and the application it replicates. The engine calls the application to check, propose and execute transactions, and the application returns results and state hashes, so it can be written in any language.
**Usage:** "We hooked vote extensions in through the ABCI methods without touching the consensus code."
**Related:** CometBFT, Cosmos SDK, appchain (application-specific chain), state root
**Plain:** ABCI, short for Application Blockchain Interface, is the agreed way the voting part of a blockchain talks to the part that does the bookkeeping.
**Simple:** A waiter's order slip: the front of house and the kitchen only need to agree on the slip, not on how the other works.

### Avalanche consensus (Snowman)
**Meaning:** A consensus family where each node repeatedly asks small random samples of peers which block they prefer and adopts the majority answer until confidence is high. Snowman is the variant that orders blocks in a linear chain.
**Usage:** "Snowman only polls a small sample each round, so it keeps working fine with lots of validators."
**Related:** validator, finality, probabilistic finality, Sybil attack
**Plain:** Instead of asking everyone, each computer asks a few random others again and again until the whole network settles on one answer.
**Simple:** You ask a handful of passersby which café is better, repeat a few times, and soon the whole street is heading to the same one.

### Raft ordering (permissioned chains)
**Meaning:** Use of the Raft protocol to order transactions in a consortium blockchain, for example in Hyperledger Fabric. A leader replicates the log to followers, which tolerates crashed nodes but not malicious ones.
**Usage:** "Raft ordering is fine while all orderer operators trust each other, it won't catch a lying leader."
**Related:** Hyperledger Fabric (permissioned blockchain), leader election (proposer selection), BFT (Byzantine Fault Tolerance), Proof of Authority (PoA)
**Plain:** In a private network of known partners, one computer sets the order of entries and the others copy it. This handles breakdowns, not cheating.
**Simple:** One club member keeps the minutes and others copy them. Another takes over if that person is sick, but nobody checks for lies.

### Proof of Space (proof of capacity)
**Meaning:** A consensus resource where participants fill disk space with precomputed data and prove they still hold it when challenged. The more space committed, the higher the chance of earning the right to produce a block.
**Usage:** "Plotting takes a lot of writes, but once the Proof of Space plots exist, farming them uses little power."
**Related:** Proof of Work (PoW), Proof of Stake (PoS), Sybil attack, DePIN (Decentralized Physical Infrastructure Networks)
**Plain:** Instead of racing with computer power, participants reserve hard drive space. More reserved space means better odds of a reward.
**Simple:** A lottery where every filled drawer in your cabinet is one more ticket.

### Proof of Burn
**Meaning:** A mechanism where participants send coins to an unspendable address to earn the right to mine or stake. The destroyed coins act as a sunk cost that makes fake identities expensive.
**Usage:** "Proof of Burn swaps the power bill for destroyed coins, you can't get that stake back."
**Related:** burn address (dead address), Proof of Stake (PoS), Sybil attack, burn (token burn)
**Plain:** People permanently destroy some of their coins to gain a chance of writing future blocks and earning rewards.
**Simple:** Paying a non-refundable entry fee: you can't get it back, so you only join if you intend to take part properly.

### trusted execution environment (TEE, SGX)
**Meaning:** An isolated processor area, such as Intel SGX, that runs code shielded from the host and can attest which code it runs. Blockchains use it for private transactions, block building and proofs, trusting the hardware maker and its security.
**Usage:** "The builder runs inside a TEE, and we verify the attestation before sending it any order flow."
**Related:** HSM (hardware security module), private mempool, zero-knowledge proof (ZKP, ZK proof)
**Plain:** A TEE, or trusted execution environment, is a locked room inside a chip where data is processed without the machine's owner looking in.
**Simple:** Ballots counted in a sealed booth with a certificate showing which counting rules are inside. You still have to trust the booth maker.

### validator commission
**Meaning:** The percentage of staking rewards a validator keeps as payment for running the node before the rest goes to its delegators. It applies to rewards, not to the delegated principal, and operators can usually change it within protocol limits.
**Usage:** "That validator raised its commission last week, some delegators are already moving."
**Related:** staking pool (stake delegation), validator, unbonding period, stake weight
**Plain:** It is the cut a node operator takes from the earnings of people who back them with their coins.
**Simple:** A rental agent keeps a slice of each month's rent, while the apartment still belongs to the owner.

### unbonding period
**Meaning:** The waiting time after requesting to unstake during which tokens cannot be moved and usually earn no rewards. On many chains they can still be slashed for earlier misbehavior, which is the reason for the delay.
**Usage:** "Start the unstake now, the unbonding period means the treasury won't see those tokens for weeks."
**Related:** slashing, exit (validator exit), liquid staking, jailing (validator jailing)
**Plain:** When you take back coins you locked up to support the network, you must wait a while before you can use them.
**Simple:** A rental deposit returned only some weeks after you move out, once any damage has had time to show up.

### jailing (validator jailing)
**Meaning:** In Cosmos SDK chains, removal of a validator from the active set after extended downtime or a fault such as double signing. Downtime jailing can be lifted with an unjail transaction after a delay, while double signing bars the key permanently.
**Usage:** "We got jailed for missing too many blocks, fix the node first and then send the unjail."
**Related:** slashing, validator set, equivocation, unbonding period
**Plain:** A block checker that goes offline or misbehaves is benched. It stops earning until it is allowed back, and serious offenses are permanent.
**Simple:** A player sent to the penalty box sits out for a while, but a really serious foul means a lifetime ban.

### stake weight
**Meaning:** A validator's or voter's share of influence, set by how many tokens are staked with them, including delegations. It determines proposal frequency and how much their vote counts toward a quorum.
**Usage:** "Three operators hold a third of the stake weight, so any of them going down together hurts finality."
**Related:** validator set, supermajority (two-thirds majority), leader election (proposer selection), Delegated Proof of Stake (DPoS)
**Plain:** The more coins someone has locked up, the more their vote counts.
**Simple:** Shareholders vote by number of shares, so one big holder can outvote a room full of small ones.

### sentry node (sentry node architecture)
**Meaning:** A setup where a validator connects only to its own public-facing full nodes, which handle all outside peer traffic. The validator's address stays hidden, limiting denial of service attacks against it.
**Usage:** "Put the validator behind sentry nodes, its IP shouldn't be in anyone's peer list."
**Related:** full node, validator, eclipse attack, block propagation
**Plain:** The important computer stays hidden behind others that talk to the public for it. Attackers only reach the front ones.
**Simple:** A celebrity's assistants answer the door and the phone, so strangers never get the home address.

### node snapshot (chain snapshot)
**Meaning:** A copy of a node's database or state at a certain height that a new node loads instead of replaying the whole chain. Restoring it saves days of syncing but means trusting the provider unless the result is verified.
**Usage:** "Grab a recent snapshot and sync from there, replaying from genesis would take all week."
**Related:** full node, archive node, pruned node, weak subjectivity
**Plain:** It is a downloadable head start: a saved copy of the records up to a recent point.
**Simple:** Joining a long board game from a photo of the current board instead of replaying every earlier turn.
