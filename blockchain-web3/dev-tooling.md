# Developer Tooling

Terms for the languages, frameworks and tools used to build and test smart contracts.

### block explorer (blockchain explorer)
**Meaning:** A website or service that indexes a blockchain and lets anyone look up blocks, transactions, addresses, token balances and contract code. Etherscan for Ethereum is a well-known example.
**Usage:** "Paste the tx hash into the block explorer and check whether it reverted."
**Related:** transaction hash, address, block, Blockchain
**Plain:** A block explorer is a search website for a blockchain. You can look up any payment, account or block and see its details.
**Simple:** Like a parcel tracking page, but for every payment ever made on the network.

### contract verification (source code verification)
**Meaning:** Publishing a contract's source code and compiler settings so a block explorer or verifier can recompile it and confirm it matches the deployed bytecode, letting users read the real code and interact through the explorer.
**Usage:** "Add the verify step to the deploy script so the explorer shows our source right after launch."
**Related:** block explorer (blockchain explorer), Bytecode, Solidity, compiler version pinning
**Plain:** Contract verification means publishing a smart contract's readable code and proving it matches the program actually running on the blockchain, so anyone can check what it does.
**Simple:** Like a restaurant showing the recipe and letting inspectors confirm the dish really is made exactly that way.

### ethers.js / viem / web3.js (Ethereum JavaScript libraries)
**Meaning:** JavaScript and TypeScript libraries that wrap JSON-RPC to read chain state, encode contract calls from ABIs, sign and send transactions, and decode events. ethers.js is the long-standing default, viem a newer typed, lightweight option, and the original web3.js was deprecated in 2025.
**Usage:** "Use viem's readContract for the balance; it gives us typed results straight from the ABI."
**Related:** JSON-RPC, ABI Encoding, dApp (decentralized application), RPC node provider (node-as-a-service)
**Plain:** These are code libraries that let a website or app talk to the Ethereum blockchain: check balances, call smart contracts and send transactions.
**Simple:** Like a phrasebook and translator that lets your app speak the blockchain's language without learning its grammar by heart.

### faucet (testnet faucet)
**Meaning:** A website or service that sends small amounts of free test tokens to an address on a test network, so developers can pay gas and try contracts without real money. Faucets usually rate-limit or require a login to stop draining.
**Usage:** "Grab some Sepolia ETH from a faucet before running the deploy script."
**Related:** testnet (test network), Gas, local devnet (Anvil, Hardhat Network), crypto wallet (wallet)
**Plain:** A faucet is a free service that hands out play-money tokens for a blockchain's test version, so developers can try things without spending real money.
**Simple:** Like the free practice chips a casino class gives you: you can play every game, but they're worth nothing outside.

### Foundry (forge, cast, anvil)
**Meaning:** A Rust-based toolkit for Ethereum smart contract development where tests are written in Solidity. forge builds, tests and fuzzes; cast sends RPC calls from the command line; anvil runs a local node; chisel is a Solidity REPL.
**Usage:** "Write the invariant test in Foundry and run forge test with a mainnet fork."
**Related:** Hardhat, Solidity, Fuzzing (Contract Fuzzing), cheatcodes (Foundry vm cheatcodes)
**Plain:** Foundry is a set of fast command-line tools for building and testing Ethereum smart contracts, where the tests are written in the same language as the contracts.
**Simple:** Like a workshop where you test a machine using its own parts and tools, instead of translating everything into another language first.

### Hardhat
**Meaning:** A JavaScript and TypeScript development environment for Ethereum smart contracts that compiles, deploys and tests contracts, runs a local network, and supports plugins and scripts, with Solidity console.log for debugging.
**Usage:** "The deploy scripts live in Hardhat, but we run the heavy fuzz tests in Foundry."
**Related:** Foundry (forge, cast, anvil), Solidity, local devnet (Anvil, Hardhat Network), testnet (test network)
**Plain:** Hardhat is a popular toolkit for writing, testing and launching Ethereum smart contracts using JavaScript, with a built-in practice blockchain on your own computer.
**Simple:** Like a flight simulator for smart contracts: you rehearse every launch at home before going live.

### blockchain indexer (chain indexer)
**Meaning:** A service that follows a blockchain, decodes blocks, transactions and contract events, and writes them into a database so apps can run fast queries like a user's history, which raw node RPC cannot answer efficiently. It must handle chain reorganizations.
**Usage:** "The activity tab is slow because we scan logs over RPC; move it onto the indexer."
**Related:** Subgraph (The Graph), JSON-RPC, Reorg (Reorganization), block explorer (blockchain explorer)
**Plain:** A blockchain indexer reads everything that happens on a blockchain and organises it in a searchable database, so apps can quickly answer questions like what did this wallet do.
**Simple:** Like a library catalogue: instead of reading every book to find a topic, you look it up in the index.

### local devnet (Anvil, Hardhat Network)
**Meaning:** A blockchain node running on a developer's machine or in CI, with instant blocks, prefunded accounts and controls for time and state, used to test contracts and dApps quickly and deterministically.
**Usage:** "CI spins up an Anvil devnet, deploys the contracts and runs the end-to-end tests against it."
**Related:** testnet (test network), Foundry (forge, cast, anvil), Hardhat, mainnet fork (fork testing)
**Plain:** A local devnet is a private, practice blockchain running on your own computer, with free test money and instant transactions for trying out code.
**Simple:** Like a toy train set on your table: you can run, stop and reset the trains whenever you want.

### mainnet fork (fork testing)
**Meaning:** Running a local node that lazily copies live chain state from a given block via RPC, so tests can interact with real deployed contracts and balances without spending real funds; changes stay local.
**Usage:** "Run the liquidation test on a mainnet fork at yesterday's block so prices match the incident."
**Related:** local devnet (Anvil, Hardhat Network), Foundry (forge, cast, anvil), RPC node provider (node-as-a-service), integration test (e2e test)
**Plain:** A mainnet fork is a private copy of the real blockchain on your computer. You can test against real data and contracts without touching real money.
**Simple:** Like photocopying the real company accounts to rehearse a tricky change; mistakes only mess up the copy.

### RPC node provider (node-as-a-service)
**Meaning:** A hosted service, such as Infura, Alchemy or QuickNode, that runs blockchain nodes and exposes JSON-RPC and WebSocket endpoints, so apps can read state and broadcast transactions without operating their own nodes. Usually rate-limited by API key.
**Usage:** "We're hitting the provider's rate limit; batch the calls or add a fallback RPC endpoint."
**Related:** JSON-RPC, Light Client, blockchain indexer (chain indexer), API key
**Plain:** An RPC node provider is a company that runs blockchain computers for you and gives your app a web address to connect to, so you don't need your own.
**Simple:** Like using a phone network instead of building your own cell towers to make a call.

### Subgraph (The Graph)
**Meaning:** An indexing definition for The Graph protocol that maps contract events to entities through handler code, producing a GraphQL API over on-chain data. Subgraphs are served by indexers on The Graph's decentralized network or by compatible hosted indexing services.
**Usage:** "Add a handler for the new Withdraw event to the subgraph and redeploy it."
**Related:** blockchain indexer (chain indexer), GraphQL, smart contract, Event / Log
**Plain:** A subgraph describes which blockchain events to collect and how to organise them, so apps can ask simple questions about that data through a ready-made API.
**Simple:** Like telling a clerk which receipts to file and under which labels, so you can later ask for a tidy summary.

### cheatcodes (Foundry vm cheatcodes)
**Meaning:** Special functions exposed in Foundry tests through the vm object that manipulate the test environment: impersonating callers (vm.prank), setting time (vm.warp), changing balances (vm.deal), expecting reverts, and similar actions impossible on a real chain.
**Usage:** "Use vm.prank as the admin and vm.warp past the timelock before calling execute."
**Related:** Foundry (forge, cast, anvil), unit test, mainnet fork (fork testing), Invariant Testing
**Plain:** Cheatcodes are special test-only commands that let developers bend a practice blockchain's rules, like pretending to be another user or jumping forward in time.
**Simple:** Like a board game's practice mode where you can move the clock or swap seats to test a tricky situation.

### Remix IDE (Remix)
**Meaning:** A browser-based integrated development environment for writing, compiling, debugging and deploying Solidity contracts, popular for learning, quick prototypes and interacting with deployed contracts through an injected wallet.
**Usage:** "Paste the snippet into Remix and deploy it to the local VM to see if it reverts."
**Related:** Solidity, browser extension wallet (injected wallet), Hardhat, testnet (test network)
**Plain:** Remix is a website where you can write, test and launch Ethereum smart contracts directly in your browser without installing anything.
**Simple:** Like an online notepad with a built-in practice blockchain, so you can try a recipe without setting up a kitchen.

### transaction simulation (tx simulation, transaction preview)
**Meaning:** Executing a transaction against current or forked chain state without broadcasting it, to preview its outcome, revert reason, gas use, balance changes and emitted events. Wallets and tools like Tenderly use it to show users what will happen before signing.
**Usage:** "The wallet simulates the transaction first, so users see the exact token changes before they sign."
**Related:** gas estimation (eth_estimateGas), mainnet fork (fork testing), Approval Phishing
**Plain:** Transaction simulation runs a blockchain transaction in a pretend mode first, showing what would happen, like which tokens move, before anyone commits to it.
**Simple:** Like a store showing your basket total and delivery date before you press Pay.

### Ethereum JSON-RPC (eth_call, eth_sendRawTransaction)
**Meaning:** The standard request interface of Ethereum clients. Methods such as eth_call run a contract read without a transaction, while eth_sendRawTransaction submits a signed one; providers may differ in limits and support for tracing methods.
**Usage:** "Try it with eth_call first, you get the revert reason without paying gas."
**Related:** JSON-RPC, RPC node provider, eth_getLogs, gas estimation
**Plain:** The common set of questions and commands an app can send to an Ethereum computer.
**Simple:** A restaurant menu with numbered dishes: every branch understands an order for number seven.

### eth_getLogs (log query)
**Meaning:** The JSON-RPC method that returns contract events matching a block range, address and topics. Providers cap the range or result size, so indexers split the history into chunks and re-read recent blocks to handle reorganisations.
**Usage:** "eth_getLogs times out over the full history, so page through it in block ranges."
**Related:** event topics and indexed parameters, blockchain indexer, reorg
**Plain:** A command that searches the blockchain's event history. Very large searches must be split up.
**Simple:** Asking an archive for one month of newspapers at a time because the trolley holds no more.

### transaction trace (debug_traceTransaction, call trace)
**Meaning:** A detailed replay of a transaction showing internal calls, opcodes, gas use and state changes that the receipt does not contain. It requires a node with tracing enabled and access to the needed historical state.
**Usage:** "The receipt just says reverted, pull the transaction trace to see which inner call failed."
**Related:** transaction receipt, Ethereum JSON-RPC, archive node, opcodes
**Plain:** A step-by-step replay that shows what happened inside a transaction and where it failed.
**Simple:** Slow-motion replay of a domino run, showing exactly which piece failed to fall.

### Echidna and Medusa (property-based contract fuzzers)
**Meaning:** Smart contract fuzzers that generate sequences of calls to try to break properties the developer has written. Medusa is the newer, Go-based tool with parallel fuzzing, and both can find bugs that need several steps.
**Usage:** "Give Echidna the rule that total shares never exceed deposits and let it run overnight."
**Related:** Fuzzing (Contract Fuzzing), invariant testing, Halmos and Certora Prover, Foundry
**Plain:** Tools that try thousands of random actions to break a rule you have set for your contract.
**Simple:** Letting a hundred toddlers loose on a toy to see whether it really is unbreakable.

### Halmos and Certora Prover (contract verification tools)
**Meaning:** Tools that check stated properties mathematically instead of with sample inputs. Halmos symbolically executes Foundry-style tests, while Certora Prover checks rules written in its own specification language. Results are only as good as the rules and assumptions.
**Usage:** "Fuzzing found nothing, so prove the share accounting with Halmos or the Certora Prover."
**Related:** formal verification, symbolic execution, Echidna and Medusa, invariant testing
**Plain:** Tools that try to prove a contract always obeys a rule, rather than testing a few cases.
**Simple:** Proving with geometry that a table cannot wobble, rather than leaning on it a few times.

### wagmi (React hooks for Ethereum)
**Meaning:** A TypeScript library, built on viem, with React hooks and other framework bindings for connecting wallets, reading contracts and sending transactions. Wallet connection kits such as RainbowKit build on it.
**Usage:** "Use wagmi's hooks for the connection state instead of touching window.ethereum yourself."
**Related:** ethers.js / viem / web3.js, connect wallet, EIP-6963
**Plain:** A set of building blocks that helps website developers add crypto wallets and contract functions.
**Simple:** A pre-wired light switch: you fit it to the wall without dealing with the cables behind it.

### Dune (on-chain SQL analytics)
**Meaning:** A platform that decodes blockchain data into tables that can be queried with SQL and shared as dashboards. It is suited to analysis rather than live application back ends, and results depend on how contracts and wallets are labelled.
**Usage:** "Check weekly active wallets on Dune before we build our own indexer."
**Related:** blockchain analytics, blockchain indexer, TVL
**Plain:** A website for searching blockchain data and turning it into charts.
**Simple:** A public library's reading room for ledgers, with a clerk who draws graphs on request.
