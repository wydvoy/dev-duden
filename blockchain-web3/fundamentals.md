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
