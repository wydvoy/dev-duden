# Blockchain Fundamentals

Core terms for how blockchains, transactions and tokens work.

### account model vs UTXO model
**Meaning:** Two ways blockchains track ownership: the account model keeps a balance and nonce per address and updates it in place (Ethereum), while the UTXO model tracks individual unspent outputs that transactions consume and create (Bitcoin).
**Usage:** "The account model makes contract state simple, but the UTXO model makes parallel validation easier."
**Related:** UTXO, account nonce, Ethereum, Bitcoin
**Plain:** Blockchains track money in one of two ways: as a running balance per account, or as separate coins that are spent and replaced.
**Simple:** A bank account balance versus a wallet of banknotes you hand over and get change for.

### block (blockchain block)
**Meaning:** A batch of transactions plus a header holding the previous block's hash, a timestamp and a commitment such as a Merkle root. Linking each header to its parent makes past blocks tamper-evident.
**Usage:** "The transfer landed in the next block, about twelve seconds after we sent it."
**Related:** Blockchain, hash tree (Merkle tree sense), block explorer, transaction
**Plain:** A block is one page of a blockchain's record book. It lists recent transactions and points to the page before it.
**Simple:** Like numbered pages glued in order; tearing out or changing one page breaks the chain of pages after it.

### blockchain (distributed ledger)
**Meaning:** An append-only ledger made of blocks, each linked to the previous one by a cryptographic hash, replicated across many nodes that agree on new blocks through a consensus protocol. Changing history would require redoing that consensus work.
**Usage:** "Do we actually need a blockchain here, or would a signed append-only log do?"
**Related:** block (blockchain block), Proof of Work (PoW), Proof of Stake (PoS), consensus
**Plain:** A blockchain is a shared record book copied across many computers. New pages are added only when they agree, and old pages cannot quietly be changed.
**Simple:** A class diary copied by every student; if one person edits theirs, everyone else's copy shows the change is fake.

### cryptocurrency (crypto, coin)
**Meaning:** A digital asset whose ownership and transfers are recorded on a blockchain and secured by cryptographic signatures rather than a central bank. Native coins such as BTC and ETH also pay network fees.
**Usage:** "Users pay in cryptocurrency, and we convert to fiat at checkout."
**Related:** Bitcoin, Ethereum, token (crypto token), crypto wallet
**Plain:** Cryptocurrency is digital money that is not issued by a bank. A shared public record tracks who owns it, and secret keys prove ownership.
**Simple:** Like casino chips that exist only as entries in a public record everyone can check.

### DAO (decentralized autonomous organization)
**Meaning:** An organization whose rules and treasury live in smart contracts, with decisions made by token-holder votes executed on-chain. Governance proposals can move funds or change protocol parameters.
**Usage:** "Raising the fee needs a DAO vote, so it won't ship before next week."
**Related:** Governance (DeFi Protocol), smart contract, token (crypto token)
**Plain:** A DAO is a group run by shared rules written as computer programs on a blockchain. Members vote with tokens, and passed votes are carried out automatically.
**Simple:** Like a club whose cash box opens only when enough members vote yes, with no treasurer holding the key.

### dApp (decentralized application)
**Meaning:** An application whose core logic and state live in smart contracts on a blockchain, usually with a regular web frontend that talks to a user's wallet to sign transactions.
**Usage:** "The dApp frontend is just static files; everything important is in the contracts."
**Related:** smart contract, crypto wallet, Web3, browser extension wallet
**Plain:** A dApp is an app whose important parts run on a blockchain instead of one company's servers. You use your own digital wallet to sign actions.
**Simple:** Like a shop counter where the till is a public machine nobody owns, and you approve every payment yourself.

### wei and gwei (ether units)
**Meaning:** Denominations of ether: wei is the smallest unit and 1 ETH equals 10^9 gwei or 10^18 wei. Gas prices are usually quoted in gwei, while contracts handle amounts as integer wei.
**Usage:** "Gas is at 15 gwei right now, so the swap costs a couple of dollars."
**Related:** Gas, gas price, Ethereum
**Plain:** Ether, the money of the Ethereum network, splits into tiny units called gwei and wei. Fees are usually quoted in gwei.
**Simple:** Like dollars and cents, except one ether splits into a billion gwei or a billion billion wei.

### mainnet
**Meaning:** The main production network of a blockchain, where transactions are final and tokens have real value, as opposed to testnets or local development chains.
**Usage:** "Everything passed on testnet, so we deploy to mainnet after the audit sign-off."
**Related:** testnet, Layer 1 (L1), smart contract
**Plain:** Mainnet is the real, live version of a blockchain network where money is real. Mistakes there cost actual value.
**Simple:** The real stage on opening night, not the rehearsal.

### testnet (test network)
**Meaning:** A public blockchain network that mirrors mainnet behavior but uses free tokens with no value, so developers can deploy and test contracts safely. Ethereum's main public testnets are Sepolia and Hoodi.
**Usage:** "Grab some Sepolia ETH from a faucet and run the deploy script against the testnet."
**Related:** mainnet, faucet, smart contract
**Plain:** A testnet is a practice copy of a blockchain where the coins are free and worthless. Developers try things there before going live.
**Simple:** Like playing with toy money before running a real shop.

### transaction (blockchain transaction, tx)
**Meaning:** A message signed by an account's private key that transfers value or calls a smart contract. It is broadcast to the network, included in a block, and pays a fee to be processed.
**Usage:** "The transaction is stuck pending because the gas price was too low."
**Related:** transaction hash, Gas, account nonce, block (blockchain block)
**Plain:** A blockchain transaction is a signed instruction, such as sending coins or running a program. The network records it in a block once it is accepted.
**Simple:** Like a signed cheque handed to the whole town, which only counts once it is written in the shared ledger.

### transaction hash (tx hash, txid)
**Meaning:** A unique identifier for a blockchain transaction, computed by hashing its signed contents. It is used to look up status, receipts and logs in explorers and node APIs.
**Usage:** "Send me the tx hash and I'll check why it reverted."
**Related:** transaction (blockchain transaction), block explorer, Hash (digest)
**Plain:** A transaction hash is a long code that uniquely names one blockchain payment or action. You use it to look the transaction up.
**Simple:** Like a parcel tracking number you paste in to see where your delivery is.

### Web3
**Meaning:** An umbrella term for applications built on blockchains, where users hold their own keys and assets and interact through wallets and smart contracts rather than accounts on a single company's servers.
**Usage:** "The Web3 login just asks the user to sign a message with their wallet."
**Related:** dApp (decentralized application), crypto wallet, smart contract, DeFi
**Plain:** Web3 describes internet apps built on blockchains, where users keep their own digital assets and identity instead of a company holding them.
**Simple:** Like carrying your own wallet into each shop instead of every shop keeping an account in your name.

### satoshi (sat)
**Meaning:** The smallest unit of bitcoin, equal to one hundred-millionth of a BTC (0.00000001). Amounts and fee rates (sat/vB) are commonly expressed in sats, and software stores amounts as integer satoshis to avoid floating-point errors.
**Usage:** "Store the balance as integer sats, never as a float in BTC."
**Related:** Bitcoin (BTC), Transaction Fee (Block Fee), Ordinals (inscriptions), rounding error (rounding mode, round-to-nearest)
**Plain:** A satoshi, or sat, is the smallest piece of a bitcoin. One bitcoin equals one hundred million satoshis.
**Simple:** Like cents for a dollar, only much smaller: a hundred million sats make one bitcoin.

### CBDC (Central Bank Digital Currency)
**Meaning:** A digital form of a country's fiat currency issued and backed directly by its central bank, either for retail use by the public or for wholesale settlement between banks. It may or may not use blockchain technology.
**Usage:** "The pilot is a wholesale CBDC, so only banks hold it, not retail users."
**Related:** Stablecoin, tokenization, KYC (Know Your Customer)
**Plain:** A CBDC (Central Bank Digital Currency) is digital money issued directly by a country's central bank, as official as its banknotes.
**Simple:** Like a banknote from the national bank, but living in an app instead of your wallet.

### DePIN (Decentralized Physical Infrastructure Networks)
**Meaning:** Networks that use token rewards to get independent participants to deploy and run real-world hardware such as wireless hotspots, storage, compute or sensors, with usage and payments coordinated on a blockchain.
**Usage:** "It's a DePIN project: people host the hotspots and earn tokens for proven coverage."
**Related:** Arweave and Filecoin (decentralized storage networks), Governance Token, Proof of Stake (PoS)
**Plain:** DePIN (Decentralized Physical Infrastructure Networks) pays ordinary people in crypto tokens to run real equipment, like Wi-Fi hotspots or storage drives, building a shared network together.
**Simple:** Like neighbours each putting a Wi-Fi box in their window and getting paid whenever passers-by use it.

### node (blockchain node)
**Meaning:** A computer running a chain's software that keeps blocks and state, checks the rules and relays blocks and transactions to peers. Full nodes verify everything themselves, while light nodes store much less.
**Usage:** "Spin up our own node so we don't rely on a public endpoint."
**Related:** client (blockchain client), full node, light client, peer-to-peer network (P2P network)
**Plain:** One of the many computers that keep a copy of the shared record and check new entries.
**Simple:** A club member who keeps their own copy of the minutes and rejects any entry that breaks the rules.

### client (blockchain client)
**Meaning:** The software a node runs to follow a chain's protocol, such as Geth or Bitcoin Core. Several independent clients for one chain reduce the chance that one bug breaks the whole network. Ethereum nodes pair an execution and a consensus client.
**Usage:** "Upgrade both clients before the fork, or the node falls off the chain."
**Related:** node (blockchain node), Geth (go-ethereum), client diversity, consensus client
**Plain:** The program that makes a computer take part in a blockchain.
**Simple:** Like different web browsers showing the same websites: several programs follow the same rules.

### consensus (blockchain consensus)
**Meaning:** The process by which independent nodes agree on one history of blocks without a central authority. It combines rules for choosing who proposes, how others check and which chain wins, often backed by proof of work or stake.
**Usage:** "A consensus bug would split the network, so the change needs testing across all clients."
**Related:** proof of work, proof of stake, finality, fork choice
**Plain:** How many computers agree on the same list of transactions without anyone being in charge.
**Simple:** A group keeps one shared scorebook, and an agreed procedure decides which next entry everyone writes down.

### decentralization
**Meaning:** Spreading control and operation over many independent parties, such as validators, node operators, developers and token holders. It is a matter of degree and can be weak in one area even when strong in another.
**Usage:** "The contracts are on chain, but a single admin key still makes this far from decentralized."
**Related:** trust assumption, censorship resistance, permissionless, validator
**Plain:** No single company or person is in charge. Many independent participants share the control.
**Simple:** A neighborhood garden run by many members instead of one owner who can lock the gate.

### state (on-chain state)
**Meaning:** The current data of a chain after applying all transactions: balances, nonces, contract code and storage, or the set of unspent outputs. Each block moves it from one version to the next.
**Usage:** "Don't loop over every holder, every extra write grows the state and costs gas."
**Related:** storage slot, state root, state bloat (state growth), execution (transaction execution)
**Plain:** The current picture of who owns what and what the programs remember.
**Simple:** A chessboard shows the position now, while the move list records how it got there.

### immutability (ledger immutability)
**Meaning:** Confirmed history is practically impossible to change, because altering an old block would require redoing later work or breaking finality, and honest nodes would reject it. Contracts may still be upgradeable by design.
**Usage:** "We can't delete that data from the chain, so never put personal information there."
**Related:** finality, parent hash (previous block hash), upgradeable contract, consensus (blockchain consensus)
**Plain:** Once something is firmly recorded, it can't realistically be edited or erased.
**Simple:** Writing in ink in a book that thousands of people copied: you can add a correction, not erase the line.

### trustless (trust-minimized)
**Meaning:** Describes a system where users can verify the rules and results themselves instead of relying on one party's honesty. Some trust always remains, so trust-minimized is the more accurate term.
**Usage:** "The swap is trustless, but the bridge behind that token is not."
**Related:** trust assumption, decentralization, light client, code is law
**Plain:** You don't have to take a company's word for it, because anyone can check how it works.
**Simple:** A vending machine with a glass front and published rules, instead of asking a clerk to be honest.

### trust assumption
**Meaning:** A condition about who or what must behave correctly for a system to stay secure, such as a majority of stake being honest, one challenger being watchful or a multisig not colluding.
**Usage:** "List the trust assumptions of this bridge before we put user funds through it."
**Related:** trustless (trust-minimized), multisig, fraud proof, decentralization
**Plain:** What you are counting on to go right for your money to be safe.
**Simple:** Before lending someone your bike, you ask yourself what has to be true for you to get it back.

### permissionless
**Meaning:** Anyone can run a node, send transactions or deploy contracts without approval from an operator. Open access brings spam and scams, so it relies on fees and staking to limit abuse.
**Usage:** "Listing is permissionless, so the UI has to warn users about unknown tokens."
**Related:** permissioned blockchain, censorship resistance, decentralization, fee market
**Plain:** No sign-up or approval needed: anyone can join and use it.
**Simple:** A public park anyone can walk into, as opposed to a members' club with a doorman.

### censorship resistance
**Meaning:** The property that valid transactions eventually get included even if some block builders or operators refuse them. It depends on many independent proposers and on mechanisms that force inclusion.
**Usage:** "A single sequencer can delay you, so check whether the rollup lets you force a transaction through L1."
**Related:** decentralization, inclusion list, sequencer, mempool
**Plain:** No single party can permanently block your payment from being recorded.
**Simple:** If one post office refuses your letter, many others will still carry it.

### blockchain trilemma (scalability trilemma)
**Meaning:** The idea that it is hard to maximize decentralization, security and scalability at once with simple designs. Approaches such as rollups and data sampling try to raise capacity without giving up the other two.
**Usage:** "That chain is fast partly because node hardware is expensive, it's the trilemma again."
**Related:** decentralization, throughput (transactions per second, TPS), sharding, monolithic vs modular blockchain
**Plain:** It is hard for a blockchain to be fast, safe and widely shared all at the same time.
**Simple:** Like wanting a meal cheap, quick and excellent: improving one often costs you another.

### throughput (transactions per second, TPS)
**Meaning:** How many transactions a chain processes per second, limited by block size or gas, block time and execution speed. Figures depend heavily on transaction type, so compare like with like.
**Usage:** "Their TPS number counts simple transfers, our swaps use far more gas each."
**Related:** block space, gas limit, block time, latency (transaction latency)
**Plain:** How many payments or actions the network can handle each second. TPS means transactions per second.
**Simple:** How many cars pass a toll gate each minute, which depends on how big the vehicles are.

### latency (transaction latency)
**Meaning:** The time from sending a transaction until it is included in a block or final. It depends on block time, fee offered, network spread and the confirmation level the app waits for.
**Usage:** "Show the pending state right away, inclusion is quick but finality takes longer."
**Related:** block time, finality, priority fee, mempool
**Plain:** How long you wait between pressing send and knowing it went through.
**Simple:** Dropping a letter in a mailbox: there's a wait until pickup, and longer until it's confirmed delivered.

### hash (cryptographic hash, digest)
**Meaning:** A fixed-length value computed from data, where any change produces a very different result and it is infeasible to reverse or find collisions. Chains use hashes to link blocks, identify transactions and commit to state.
**Usage:** "Store only the document's hash on chain and keep the file off chain."
**Related:** SHA-256, Merkle tree, parent hash (previous block hash), Keccak-256
**Plain:** A short digital fingerprint of some data that changes completely if the data changes.
**Simple:** A seal calculated from a letter's contents: alter one comma and the seal no longer matches.

### SHA-256
**Meaning:** A hash function with a 256-bit output. Bitcoin applies it twice for block mining and transaction ids, and miners search for a block header whose hash falls below the difficulty target.
**Usage:** "The txid is the double SHA-256 of the serialized transaction without witness data."
**Related:** hash (cryptographic hash, digest), proof of work, nonce, Merkle tree
**Plain:** A specific fingerprint formula. SHA stands for Secure Hash Algorithm, and Bitcoin uses it heavily.
**Simple:** Miners keep rolling dice on the fingerprint formula until they get a result with enough leading zeros.

### digital signature
**Meaning:** Data produced with a private key that anyone can check with the matching public key or address. On chain it proves the holder approved exactly that message, without revealing the key.
**Usage:** "The relayer can submit it, but the contract verifies the user's signature first."
**Related:** private key, public-key cryptography (asymmetric cryptography), ECDSA, Schnorr signature
**Plain:** A digital proof that the owner of a key approved something, which others can check.
**Simple:** A wax seal only your ring can make, but that anyone can compare with your known design.

### public-key cryptography (asymmetric cryptography)
**Meaning:** Cryptography with a key pair: a private key that stays secret and a public key that can be shared. In blockchains, addresses are derived from public keys or scripts, and private keys sign transactions.
**Usage:** "Losing the private key means the funds are gone, nobody can derive it from the address."
**Related:** digital signature, private key, address, seed phrase
**Plain:** A pair of linked keys, one secret and one public, used to prove ownership.
**Simple:** A mailbox anyone can drop things into, but only your key opens it.

### peer-to-peer network (P2P network)
**Meaning:** A network where computers connect directly to each other and share the work, with no central server. Blockchain nodes use it to spread transactions and blocks and to sync new members.
**Usage:** "The node can't find peers, check that the P2P port is open."
**Related:** gossip protocol (gossipsub), peer discovery (discv5), node (blockchain node), devp2p and libp2p
**Plain:** Computers talking directly to each other instead of going through one central machine.
**Simple:** Neighbors passing news over the fence to each other instead of waiting for one town crier.

### altcoin
**Meaning:** Any cryptocurrency other than Bitcoin, from large platform coins such as ETH to small, speculative tokens. The word is informal and says nothing about quality.
**Usage:** "Our wallet supports Bitcoin first, altcoins come in a later release."
**Related:** market capitalization (market cap), token, meme coin, ICO (initial coin offering)
**Plain:** Short for alternative coin: any digital coin that isn't Bitcoin.
**Simple:** Calling every soft drink other than the most famous one "the others", from big brands to tiny ones.

### market capitalization (market cap)
**Meaning:** A token's price multiplied by its circulating supply, used to compare sizes. It isn't money actually invested, and a thinly traded token can show a large figure that couldn't be sold at that price.
**Usage:** "Don't rank by market cap alone, check liquidity and the fully diluted value too."
**Related:** circulating supply, fully diluted valuation (FDV), liquidity depth (market depth), tokenomics
**Plain:** The price of one coin times how many are in use, a rough measure of size.
**Simple:** If one rare card sells for a high price, multiplying it by all copies doesn't mean they'd all sell for that.

### block height
**Meaning:** A block's position in the chain, counted from the genesis block at height zero. Apps use it to order events, measure confirmations and trigger things, though competing blocks can briefly share a height.
**Usage:** "The upgrade activates at a fixed block height, not at a clock time."
**Related:** genesis block, confirmations, chain head (chain tip), locktime (nLockTime)
**Plain:** The block's number in line, starting from the very first one.
**Simple:** A page number in a ledger: page 500 comes after page 499.

### block size (block weight)
**Meaning:** The limit on how much fits in a block. Bitcoin measures block weight, capped at 4 million weight units, which discounts witness data, while Ethereum limits mostly by gas.
**Usage:** "SegWit inputs weigh less, so more of them fit under the block weight limit."
**Related:** block space, SegWit, gas limit, fee market
**Plain:** The maximum amount of transaction information one batch can hold.
**Simple:** A suitcase with a weight limit, where some items count for less than their size suggests.

### parent hash (previous block hash)
**Meaning:** A field in each block header holding the hash of the block before it. Changing any old block changes its hash and breaks every later link, which makes tampering evident.
**Usage:** "The indexer spots a reorg when the new block's parent hash doesn't match the one we stored."
**Related:** hash (cryptographic hash, digest), block header, immutability (ledger immutability), reorg handling (indexer rollback)
**Plain:** Each block carries a fingerprint of the one before, chaining them together.
**Simple:** Each page begins with a summary code of the previous page, so swapping a page is noticed at once.

### settlement
**Meaning:** The point at which a transfer or result is recorded and treated as final. For rollups it means the layer that verifies or can challenge their results, typically Ethereum.
**Usage:** "The trade shows instantly on L2, but settlement on Ethereum happens later."
**Related:** finality, layer 2, rollup, monolithic vs modular blockchain
**Plain:** The moment a payment is truly done and can't be taken back.
**Simple:** A card shows a payment as pending, but only after settlement has the money firmly changed hands.

### atomicity (atomic transaction)
**Meaning:** All steps inside one transaction succeed together or none do, so a failed check reverts every change, although the fee is still charged. It enables things such as flash loans and multi-step swaps.
**Usage:** "Borrow, swap and repay in one atomic transaction, if repayment fails the whole thing reverts."
**Related:** revert, flash loan, failed transaction (reverted transaction), composability (money legos)
**Plain:** A group of steps that happens completely or not at all.
**Simple:** Swapping items hand to hand at the same instant: either both change owners or neither does.

### pending transaction
**Meaning:** A transaction that has been sent to the network but not yet included in a block. It may wait in mempools, be replaced by one with the same nonce and higher fee, or be dropped.
**Usage:** "The first one is still pending, so every later nonce is stuck behind it."
**Related:** mempool, nonce, replacement transaction underpriced, transaction lifecycle
**Plain:** A payment that has been sent but is still waiting to be recorded.
**Simple:** Your order is placed and in the queue, but it hasn't been handled yet.

### failed transaction (reverted transaction)
**Meaning:** A transaction included in a block whose execution stopped with an error, so its state changes were undone. The sender still pays gas for the work done, and the nonce is used up.
**Usage:** "It's a reverted transaction, not a missing one, check the revert reason in the explorer."
**Related:** revert, gas, nonce, atomicity (atomic transaction)
**Plain:** The network tried your action, it didn't work, nothing changed, but you still paid the fee.
**Simple:** A taxi drives to a closed shop: you come back with nothing but still pay the ride.

### network congestion
**Meaning:** More transactions are waiting than blocks can hold, so fees rise and low-fee transactions wait. Popular launches or market swings often trigger it.
**Usage:** "During the mint the base fee climbed so fast that our transactions sat pending."
**Related:** fee market, block space, priority fee, pending transaction
**Plain:** Too many people use the network at once, so it gets slower or more expensive.
**Simple:** Rush hour: more cars than road, so you either wait or pay for the toll lane.

### block space
**Meaning:** The limited capacity in blocks for transaction data and computation. It is the scarce resource users pay fees for, and rollups, apps and traders all compete for it.
**Usage:** "Batching the transfers saves block space, so each user pays less."
**Related:** fee market, block size (block weight), gas limit, network congestion
**Plain:** The limited room in each batch of transactions, which people pay to get into.
**Simple:** Seats on a train: there are only so many, and at busy times they cost more.

### fee market
**Meaning:** The mechanism by which users bid for limited block space. Ethereum burns a base fee that adjusts with demand and adds a priority tip, while Bitcoin orders by fee rate per size.
**Usage:** "Estimate fees from recent blocks, the fee market can change within minutes."
**Related:** base fee, priority fee, block space, mempool
**Plain:** The way transaction prices rise and fall depending on how many people want in.
**Simple:** Surge pricing for rides: when many want a car, the price goes up.

### transaction lifecycle
**Meaning:** The stages a transaction passes: building, signing, broadcasting, waiting in the mempool, inclusion in a block, execution and finally confirmation and finality.
**Usage:** "Map each stage of the lifecycle to a status in the UI, users panic at a blank spinner."
**Related:** pending transaction, mempool, finality, broadcast (transaction broadcast)
**Plain:** The journey of a payment from pressing send to being permanently recorded.
**Simple:** A parcel: packed, labeled, handed over, sorted, delivered and signed for.

### broadcast (transaction broadcast)
**Meaning:** Sending a signed transaction to one or more nodes so it can spread through the network and reach block producers. After broadcasting you can't reliably recall it.
**Usage:** "Sign offline, then broadcast the raw transaction through our node."
**Related:** pending transaction, mempool, private RPC (MEV-protected RPC), transaction lifecycle
**Plain:** Sending your signed payment out to the network so it can be processed.
**Simple:** Pinning a signed notice on the board: others start copying it, and you can't collect all the copies.

### Turing completeness (on-chain)
**Meaning:** The ability of a contract platform to express loops and arbitrary computation. Since a program might never finish, chains such as Ethereum meter execution with gas and stop it when the limit runs out.
**Usage:** "The loop is legal Solidity, but gas makes unbounded iteration a denial of service risk."
**Related:** gas limit, EVM, world computer, Bitcoin Script
**Plain:** The blockchain can run any kind of program, so it needs a meter to stop ones that run too long.
**Simple:** A taxi can go anywhere, but the prepaid meter stops the ride when your money runs out.

### world computer
**Meaning:** A nickname for Ethereum as one shared computer that anyone can run programs on, with every node repeating the same execution. It isn't fast or cheap compared with ordinary servers.
**Usage:** "Treat the world computer as the settlement layer and keep heavy computation off chain."
**Related:** EVM, smart contract, Turing completeness (on-chain), decentralization
**Plain:** A nickname for Ethereum: one computer shared by everyone, run by many machines together.
**Simple:** A public calculator that thousands of people check at once: trustworthy but slow.

### cypherpunk
**Meaning:** A movement from the late 1980s and 1990s that promoted cryptography and open code to protect privacy and freedom online. Its ideas and mailing lists fed into digital cash research and Bitcoin.
**Usage:** "The no-admin-key design is very cypherpunk, but support will hate it."
**Related:** censorship resistance, privacy (on-chain privacy), whitepaper (crypto whitepaper), decentralization
**Plain:** People who believed strong secret codes could protect freedom and privacy. Their ideas led toward Bitcoin.
**Simple:** A club that built locks for everyone's private letters and argued that no one should need permission to use them.

### whitepaper (crypto whitepaper)
**Meaning:** A document in which a project explains its problem, design and often its token economics. Bitcoin's is the classic example. It is a plan or marketing piece, not proof that anything works.
**Usage:** "The whitepaper promises sharding, but check what the code actually does."
**Related:** tokenomics, ICO (initial coin offering), BIP (Bitcoin Improvement Proposal), audit
**Plain:** A paper explaining what a crypto project wants to build and how.
**Simple:** A building brochure with drawings: useful, but you still check whether the house exists.

### ICO (initial coin offering)
**Meaning:** A fundraising method in which a project sells newly created tokens to the public, often before the product exists. Many failed or were scams, and in some places such sales count as securities offerings.
**Usage:** "Legal won't allow an ICO-style sale without checking securities rules first."
**Related:** IDO and IEO (initial DEX offering, initial exchange offering), Howey test, whitepaper (crypto whitepaper), MiCA (Markets in Crypto-Assets Regulation)
**Plain:** A company sells new digital coins to raise money. Buyers hope they will be worth something later.
**Simple:** Selling vouchers for a theme park that hasn't been built yet.

### IDO and IEO (initial DEX offering, initial exchange offering)
**Meaning:** Token sales run through a decentralized exchange or launch platform (IDO) or hosted by a centralized exchange (IEO). An IEO adds the exchange's screening, while an IDO is more open and needs more care.
**Usage:** "The IDO contract caps each wallet, so bots can't buy the whole sale in one block."
**Related:** ICO (initial coin offering), DEX, liquidity pool, KYC (know your customer)
**Plain:** Ways of selling a new coin to the public, either on a self-running exchange or through a company's exchange.
**Simple:** Launching a new product either at an open market stall or through a big store that vets it first.

### code is law
**Meaning:** The idea that whatever a contract's code allows is the rule, with no appeal to intentions. Bugs, upgrade keys, courts and community forks all show where this breaks down.
**Usage:** "Code is law isn't a defense for us, so ship the audit and a pause function."
**Related:** immutability (ledger immutability), trustless (trust-minimized), DAO hack, audit
**Plain:** The belief that the program alone decides what happens, even if people didn't mean it that way.
**Simple:** A vending machine that gives two drinks by mistake: the strict view says the machine's behavior is the rule.

### composability (money legos)
**Meaning:** The ability of contracts to call and build on each other within one chain, often in a single transaction, without permission. It speeds up building but also spreads the risk of one broken part.
**Usage:** "Our vault composes a lending market and a DEX, so an exploit in either one hits us."
**Related:** atomicity (atomic transaction), flash loan, smart contract, dependency risk
**Plain:** Blockchain programs can be combined like building blocks into bigger services.
**Simple:** Toy bricks that click together: you build fast, but a weak brick at the bottom topples the tower.

### internet of value
**Meaning:** The vision that money and other assets can be sent over the internet as easily as messages, without many intermediaries. It is a slogan rather than a specific technology.
**Usage:** "The pitch says internet of value, but we still need on-ramps and compliance."
**Related:** stablecoin, cross-chain bridge, settlement, Web2 vs Web3
**Plain:** The idea of sending money online as easily as sending a text.
**Simple:** Like email for money: type an address, press send, and it arrives.

### fiat currency (fiat)
**Meaning:** Money issued by a government and not backed by a physical commodity, such as the euro or US dollar. In crypto it is the counterpart for on-ramps, off-ramps and fiat-backed stablecoins.
**Usage:** "Users buy with fiat through the on-ramp, then hold a stablecoin."
**Related:** on-ramp, off-ramp, stablecoin, KYC (know your customer)
**Plain:** Ordinary government money, like euros or dollars, as opposed to digital coins.
**Simple:** The cash and bank money you use at the supermarket.

### KYC (know your customer)
**Meaning:** Identity checks that exchanges, custodians and on-ramps perform to meet legal duties, usually document and face verification. Builders plug in a provider and must protect the collected personal data.
**Usage:** "The withdrawal is blocked until KYC finishes."
**Related:** AML (anti-money laundering), on-ramp, MiCA (Markets in Crypto-Assets Regulation), fiat currency (fiat)
**Plain:** KYC means know your customer: a service checks who you are before letting you trade or cash out.
**Simple:** Showing your ID to open a bank account.

### AML (anti-money laundering)
**Meaning:** Laws and monitoring meant to stop criminal money from being disguised as legitimate. Crypto services screen addresses and transactions, keep records and report suspicious activity to authorities.
**Usage:** "The AML screening flagged the deposit because the funds came from a sanctioned address."
**Related:** KYC (know your customer), sanctions screening, travel rule, mixer
**Plain:** Rules to catch people who try to make dirty money look clean.
**Simple:** A bank asking where a large pile of cash came from before accepting it.

### MiCA (Markets in Crypto-Assets Regulation)
**Meaning:** The European Union regulation for crypto assets not already covered by financial law. It sets rules for token issuers, stablecoins and crypto service providers, including authorization, disclosure and reserves.
**Usage:** "Before offering the stablecoin in the EU, check what MiCA requires of the issuer."
**Related:** KYC (know your customer), AML (anti-money laundering), stablecoin, Howey test
**Plain:** MiCA is the EU's rulebook for companies that issue or handle digital coins.
**Simple:** Like licensing rules for restaurants: you need permission, clear labels and proof you meet standards before serving customers.

### Howey test
**Meaning:** A test from a US Supreme Court case for whether something is an investment contract and therefore a security: money invested in a common enterprise with an expectation of profit from the efforts of others.
**Usage:** "Legal is running the token sale through the Howey test before we announce anything."
**Related:** ICO (initial coin offering), securities law, governance token, whitepaper (crypto whitepaper)
**Plain:** A US legal check for whether selling a token counts like selling shares.
**Simple:** If you pay money hoping other people's work makes you a profit, it looks like an investment.

### Web2 vs Web3
**Meaning:** A contrast between company-run services with accounts and private databases (Web2) and apps where users sign in with wallets and shared chains hold key data (Web3). Most Web3 apps still use ordinary servers too.
**Usage:** "It's Web3 for ownership but Web2 for hosting, the images sit on our own server."
**Related:** dApp, wallet, decentralized identity (DID), internet of value
**Plain:** In Web2 a company holds your account. In Web3 you hold a key and much of the record is public.
**Simple:** A hotel locker run by staff versus a locker where only you have the key.

### decentralized identity (DID)
**Meaning:** An identifier a person or organization controls with their own keys, without depending on one platform. The W3C DID standard describes how such an identifier resolves to a document with public keys and services.
**Usage:** "Issue the credential to the user's DID so they can present it to other apps."
**Related:** verifiable credential, public-key cryptography (asymmetric cryptography), wallet, self-sovereign identity
**Plain:** An online identity that you control yourself instead of borrowing it from a company.
**Simple:** Owning your own name badge and key, not one the office can take away.

### verifiable credential
**Meaning:** A digitally signed claim, such as a degree or age check, that a holder can present and a verifier can check against the issuer's public key. The W3C standard defines the format, and selective disclosure can hide extra details.
**Usage:** "The site only needs an over-18 credential, not the user's birth date."
**Related:** decentralized identity (DID), digital signature, zero-knowledge proof, issuer
**Plain:** A digital certificate that others can check is genuine.
**Simple:** A stamped ticket proving you paid, which the doorkeeper checks without phoning the box office.

### distributed ledger technology (DLT)
**Meaning:** An umbrella term for records replicated across multiple parties that agree on updates. Blockchains are one kind, and others use different data structures or a permissioned set of participants.
**Usage:** "The bank's document says DLT, so ask whether they mean a permissioned chain or something else."
**Related:** consensus (blockchain consensus), DAG-based ledger (directed acyclic graph), permissioned blockchain, Corda
**Plain:** A shared record kept by several parties who agree on every change. A blockchain is one form of it.
**Simple:** Several offices keep matching copies of one account book and update them together.

### DAG-based ledger (directed acyclic graph)
**Meaning:** A ledger where transactions or blocks reference several earlier ones, forming a graph that never loops back instead of a single chain. This lets many be produced in parallel before they are ordered.
**Usage:** "Consensus is DAG-based, so validators add blocks side by side and order them afterwards."
**Related:** distributed ledger technology (DLT), consensus (blockchain consensus), throughput (transactions per second, TPS), Hedera (HBAR)
**Plain:** Instead of one line of blocks, entries form a web that only points backward in time.
**Simple:** A family tree: each person links to earlier ones, and no one can be their own ancestor.

### monolithic vs modular blockchain
**Meaning:** A monolithic chain handles execution, settlement, data availability and consensus itself. A modular design splits these across layers, for example rollups that execute while another chain orders and stores data.
**Usage:** "Going modular cut our data costs, but now we depend on two networks."
**Related:** rollup, data availability, settlement, Celestia
**Plain:** One chain does every job itself, or different chains each take a part of the work.
**Simple:** A one-person shop versus a team where one cooks, one bills and one keeps the records.

### execution (transaction execution)
**Meaning:** Running the transactions in a block to compute the new state, for example by running contract code in the EVM. Every verifying node or a proof system must be able to check the result.
**Usage:** "Execution is the bottleneck here, the block is full of heavy contract calls."
**Related:** state (on-chain state), EVM, gas, parallel execution (multithreading)
**Plain:** Actually carrying out the instructions in each payment or program call and updating the records.
**Simple:** Doing the sums in the ledger after the list of entries has been agreed.

### parallel execution (multithreading)
**Meaning:** Running transactions that don't touch the same data on several CPU cores at once, while keeping the result identical on every node. Chains either require access lists up front or execute optimistically and redo conflicts.
**Usage:** "Give each user their own storage so parallel execution actually helps, one global counter serializes everything."
**Related:** Sealevel, Block-STM, execution (transaction execution), throughput (transactions per second, TPS)
**Plain:** The network does several unrelated transactions at the same time instead of one by one.
**Simple:** Several checkout counters serve different customers, but two people wanting the same last item must take turns.

### state bloat (state growth)
**Meaning:** The ever-growing amount of account and contract data nodes must keep to verify new blocks. It raises disk and memory needs and slows syncing, which can leave fewer people able to run nodes.
**Usage:** "Delete unused mappings where you can, state bloat is everyone's problem."
**Related:** state (on-chain state), state pruning, chaindata (node database), running a node (self-hosted node)
**Plain:** The stored records keep growing, so running a network computer gets more demanding.
**Simple:** A filing cabinet that only fills up and never empties, needing a bigger office each year.

### encryption (on public chains)
**Meaning:** Data written to a public chain is visible to everyone, even if a contract marks it private. To keep something secret, encrypt it before submitting or store only a hash, and remember that ciphertext stays forever.
**Usage:** "Private in Solidity doesn't mean hidden, anyone can read that storage slot."
**Related:** privacy (on-chain privacy), hash (cryptographic hash, digest), storage slot, immutability (ledger immutability)
**Plain:** Anything put on a public blockchain can be read by anyone unless it was scrambled first.
**Simple:** A postcard is readable by all who handle it, so you lock a secret in a box before mailing it.

### privacy (on-chain privacy)
**Meaning:** Balances and history on public chains are visible to anyone, and addresses are pseudonymous rather than anonymous. Linking one address to a person can reveal much of their activity, so designs use fresh addresses or zero-knowledge proofs.
**Usage:** "Don't ask users to post their wallet publicly, it exposes their whole history."
**Related:** pseudonymity, zero-knowledge proof, encryption (on public chains), mixer
**Plain:** Your blockchain activity can be seen by anyone, even though your name isn't attached.
**Simple:** A glass piggy bank with a number on it: anyone can count the coins, and someone may learn it's yours.

### pseudonymity
**Meaning:** Users act under addresses instead of real names, but all activity tied to an address is public and linkable. Exchange records or spending patterns can connect an address to a person.
**Usage:** "The system is pseudonymous, so a single KYC deposit can link the whole cluster."
**Related:** privacy (on-chain privacy), address, KYC (know your customer), chain analysis
**Plain:** You use a code name instead of your real name, but what you do under it can be traced.
**Simple:** A pen name: readers don't know you at first, but your writing style can give you away.

### wrapped bitcoin (WBTC)
**Meaning:** An ERC-20 style token on Ethereum and other chains that represents bitcoin one to one, backed by BTC held by a custodian. Holders rely on that custody and the minting process to stay honest.
**Usage:** "WBTC lets users use bitcoin as collateral, but remember the custodian risk."
**Related:** wrapped token, cross-chain bridge, peg (soft peg, hard peg), loan-to-value (LTV)
**Plain:** A stand-in for bitcoin that works on other networks, backed by real bitcoin held by a company.
**Simple:** A coat check ticket: the ticket moves around while your coat waits in the cloakroom.

### blockchain explorer API
**Meaning:** An HTTP API from a block explorer or data service for reading balances, transaction histories, token transfers and verified contract ABIs. It is handy for queries that a plain node can't answer efficiently.
**Usage:** "Fetch the ABI through the explorer API and cache it, we keep hitting the rate limit."
**Related:** Etherscan, ABI, indexer, RPC rate limit (429 from provider)
**Plain:** A way for programs to ask an explorer website for blockchain information.
**Simple:** Instead of reading every page of a ledger yourself, you ask a librarian who has indexed it.

### Bitcoin Core
**Meaning:** The open-source reference software most Bitcoin nodes run. It validates blocks and transactions, relays them, offers an RPC interface and includes a wallet.
**Usage:** "Check the Bitcoin Core release notes before upgrading, some RPC defaults change."
**Related:** bitcoind and bitcoin-cli, client (blockchain client), node (blockchain node), BIP (Bitcoin Improvement Proposal)
**Plain:** The main program people run to take part in Bitcoin and check its rules.
**Simple:** The official rulebook in software form, which each participant runs to check every move.

### on-chain vs off-chain (on-chain data, off-chain data)
**Meaning:** On-chain data and logic are recorded and verified by the blockchain itself. Off-chain ones live in servers, databases or clients, which is cheaper and private but needs trust or proofs to connect back.
**Usage:** "Keep the profile text off chain and store only its hash on chain."
**Related:** oracle, hash (cryptographic hash, digest), IPFS, trust assumption
**Plain:** On-chain means written into the shared public record. Off-chain means handled somewhere else.
**Simple:** A land registry records who owns a house, but the photos stay in your own album.
