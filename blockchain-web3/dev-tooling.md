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
**Related:** local devnet (Anvil, Hardhat Network), Foundry (forge, cast, anvil), RPC node provider (node-as-a-service), integration test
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

### Truffle and Ganache
**Meaning:** An older Ethereum development framework and its local test chain. Consensys has stopped maintaining both, so new projects usually use Foundry or Hardhat, though you still meet them in old repositories.
**Usage:** "This repo still runs on Truffle and Ganache, let's migrate it to Foundry."
**Related:** Hardhat, Foundry, local chain, migration
**Plain:** Older tools for building and testing Ethereum programs that are no longer kept up to date.
**Simple:** An old toolbox that still opens, but the maker stopped producing spare parts.

### forge test
**Meaning:** The Foundry command that compiles a project and runs its tests written in Solidity, with fuzzing, cheatcodes and optional forking of a live chain. Verbosity flags show traces for failing tests.
**Usage:** "Run forge test with -vvvv to see the full trace of the revert."
**Related:** Foundry, fuzz testing, cheatcodes, gas report (gas snapshot)
**Plain:** A command that automatically checks that Ethereum programs behave as expected.
**Simple:** A button that runs every quality check on a product and shows which one failed.

### deployment script (Foundry script, Hardhat Ignition)
**Meaning:** Repeatable code that deploys contracts and performs setup such as setting roles or linking addresses. Foundry uses Solidity scripts, and Hardhat Ignition uses declarative modules that can resume an interrupted deployment.
**Usage:** "Simulate the script against a fork before you broadcast it to mainnet."
**Related:** Foundry, Hardhat, constructor arguments, contract verification
**Plain:** A written set of steps that publishes blockchain programs the same way every time.
**Simple:** A recipe for opening a new shop: install these, hand out these keys, in this order.

### unit test (contract unit test)
**Meaning:** A test of one contract function or behavior on a local chain, with controlled callers, balances and time. It checks both success cases and that forbidden calls revert with the expected error.
**Usage:** "Add a unit test that proves a non-owner can't call pause."
**Related:** forge test, fuzz testing, revert, integration test (fork integration test)
**Plain:** A small automatic check of one single part of a blockchain program.
**Simple:** Checking one lock works: it opens with the right key and stays shut with any other.

### integration test (fork integration test)
**Meaning:** A test that checks several contracts working together through a whole flow, such as deposit, borrow and repay, instead of one function alone. It often runs on a mainnet fork to include real deployed tokens, pools and oracles.
**Usage:** "Pin the fork block in CI, otherwise the swap test changes with the market."
**Related:** unit test (contract unit test), mainnet fork, forge test, price feed (oracle price feed)
**Plain:** A check that several blockchain programs work together correctly, often using copies of the real ones, without spending real money.
**Simple:** A full rehearsal where all the actors play the whole scene together, after each has practiced their own lines alone.

### gas report (gas snapshot)
**Meaning:** A record of how much gas each function or test uses. Saving snapshots and comparing them in code review catches changes that make contracts more expensive to call.
**Usage:** "The gas snapshot shows the deposit got noticeably pricier after that refactor."
**Related:** gas, forge test, gas optimization, Foundry
**Plain:** A price list of how costly each action in a blockchain program is, so increases get noticed.
**Simple:** Comparing this month's electricity meter reading with last month's to spot what started using more.

### Chisel
**Meaning:** The interactive Solidity shell included in Foundry. You type expressions or statements and see results immediately, which helps to check arithmetic, encoding or type behavior without writing a test file.
**Usage:** "Try the abi.encode call in Chisel before you put it in the contract."
**Related:** Foundry, Solidity, forge test, REPL
**Plain:** A scratchpad where you type small bits of blockchain code and see what they do right away.
**Simple:** A calculator for code: type a line, see the answer at once.

### solhint (Solidity linter)
**Meaning:** A linter for Solidity that flags style problems and some risky patterns, such as missing visibility or use of tx.origin, according to configurable rules. It complements rather than replaces security analysis and audits.
**Usage:** "Add solhint to CI so style nits don't come up in review."
**Related:** linter, static analysis, Slither, audit
**Plain:** A checker that points out untidy or suspicious spots in Ethereum program code.
**Simple:** A spell checker for code: it catches common slips, but not whether the whole story makes sense.

### Tenderly
**Meaning:** A platform for simulating, debugging and monitoring contract transactions. It shows call traces, state changes and revert reasons, and can run virtual test networks based on live chains.
**Usage:** "Paste the failed transaction into Tenderly and follow the trace to the revert."
**Related:** trace, transaction simulation, monitoring (on-chain monitoring), block explorer
**Plain:** An online tool to preview, inspect and watch what blockchain transactions do.
**Simple:** A slow motion replay: you step through what happened and see exactly where it went wrong.

### Etherscan
**Meaning:** The best-known Ethereum block explorer, showing transactions, addresses, tokens and contracts. Developers use it to verify source code, read and write verified contracts and inspect emitted events.
**Usage:** "Verify the contract on Etherscan so users can read the source."
**Related:** block explorer, contract verification, blockchain explorer API, Solscan and Solana Explorer
**Plain:** A website where anyone can look up what happened on Ethereum.
**Simple:** A public search engine for the ledger: type a receipt number and see what was sent where.

### Solscan and Solana Explorer
**Meaning:** Web explorers for Solana that show transactions, accounts, programs and token data. Developers check program logs, compute units used and account contents there, on mainnet or test clusters.
**Usage:** "Open the signature in Solana Explorer and read the program logs."
**Related:** block explorer, Solana account (account data), Solana instruction, Etherscan
**Plain:** Websites for looking up what happened on the Solana network.
**Simple:** Like tracking a parcel: enter the reference and see every step it went through.

### TypeChain (ABI type generation)
**Meaning:** A tool that generates TypeScript types from contract ABIs, so function names, arguments and return values are checked at compile time. Newer libraries such as viem can infer types from an ABI directly.
**Usage:** "Rerun TypeChain after changing the contract, then the compiler shows every broken call."
**Related:** ABI, TypeScript, public client and wallet client (viem), provider and signer (ethers.js)
**Plain:** A tool that tells your app code exactly what a blockchain program expects, so mistakes show up before running it.
**Simple:** A form with labeled fields of the right shape, so you can't write a name where a number goes.

### RainbowKit and ConnectKit
**Meaning:** React libraries with ready-made wallet connection buttons and dialogs for Ethereum apps, built on top of wagmi. They handle wallet choice, chain switching and account display.
**Usage:** "Drop in RainbowKit so we don't design our own wallet picker."
**Related:** wagmi, WalletConnect, React, public client and wallet client (viem)
**Plain:** Ready-made sign-in buttons that let people connect their crypto wallet to a website.
**Simple:** A prebuilt card payment box you add to a shop page instead of designing your own.

### @solana/web3.js and Solana Kit
**Meaning:** JavaScript libraries for talking to Solana, building transactions and signing them. @solana/web3.js is the long-used class-based version, and Solana Kit (@solana/kit) is its newer, modular, tree-shakable successor.
**Usage:** "New code uses Solana Kit, but this adapter still expects web3.js types."
**Related:** Solana instruction, Anchor IDL (interface definition), RPC endpoint (RPC URL), keypair
**Plain:** Code packages that let websites and apps work with the Solana network.
**Simple:** Two editions of the same toolbox: the old one comes as one big case, the new one lets you take only the tools you need.

### web3.py
**Meaning:** A Python library for connecting to Ethereum nodes, reading chain data, calling contracts through their ABI and sending signed transactions. It is common in scripts, bots and data analysis.
**Usage:** "Write the nightly balance report with web3.py and hit our own node."
**Related:** ABI, RPC endpoint (RPC URL), ethers.js, Vyper
**Plain:** A Python add-on that lets programs read from and send things to Ethereum.
**Simple:** An adapter that lets your Python script speak the language of the Ethereum network.

### alloy (Rust Ethereum library)
**Meaning:** A Rust library of Ethereum types, ABI encoding, signers and RPC providers, used by tools such as Foundry and Reth. It is the successor to ethers-rs.
**Usage:** "Use alloy's sol macro to generate the contract bindings."
**Related:** Rust, ABI encoding, Foundry, RPC endpoint (RPC URL)
**Plain:** A ready-made code package for writing Ethereum software in the Rust programming language.
**Simple:** A box of prefabricated parts, so you don't have to shape every Ethereum piece yourself.

### BigInt (token amounts in JavaScript)
**Meaning:** JavaScript's arbitrary-size integer type, used for raw token amounts and wei because they easily exceed the largest integer a regular number holds exactly. You can't mix BigInt and Number in arithmetic without converting.
**Usage:** "Keep the wei as a BigInt, converting to Number silently rounds the balance."
**Related:** parseUnits and formatUnits, wei, decimals, precision loss
**Plain:** A number type that can hold huge whole numbers exactly, which crypto amounts need.
**Simple:** A calculator with a short screen rounds big figures, while this one shows every digit.

### parseUnits and formatUnits
**Meaning:** Helper functions that convert between human-readable amounts and raw integer units using a token's decimals. parseUnits turns "1.5" into base units, and formatUnits turns base units back into a decimal string.
**Usage:** "USDC has six decimals, so don't call parseUnits with 18."
**Related:** decimals, wei, BigInt (token amounts in JavaScript), ethers.js
**Plain:** They translate between what people type, like 1.5 coins, and the tiny whole units the blockchain counts.
**Simple:** Switching between euros and cents: 1.5 euros becomes 150 cents and back.

### provider and signer (ethers.js)
**Meaning:** In ethers.js, a provider is a read-only connection to the chain for queries and calls. A signer holds or can reach a private key, so it can sign messages and send transactions.
**Usage:** "Use the provider for reads and only ask for a signer when the user clicks send."
**Related:** public client and wallet client (viem), private key, RPC endpoint (RPC URL), wallet
**Plain:** One object can only look things up, the other can also approve actions with your key.
**Simple:** A bank card that only shows the balance versus one that can also pay.

### public client and wallet client (viem)
**Meaning:** In viem, a public client performs read operations such as fetching blocks and calling view functions. A wallet client handles actions needing a signature, through a browser wallet or a local account.
**Usage:** "Simulate with the public client, then send the request with the wallet client."
**Related:** provider and signer (ethers.js), wagmi, transaction simulation, RPC endpoint (RPC URL)
**Plain:** One helper reads information from the blockchain, and another asks a wallet to approve actions.
**Simple:** A front desk that answers questions and a separate cashier who handles anything needing your signature.

### event listener (contract event subscription)
**Meaning:** App code that reacts when a contract emits an event, via a WebSocket subscription or by polling logs. It should handle dropped connections and reorgs, and backfill anything missed.
**Usage:** "The listener disconnected overnight, so fetch the logs from the last processed block."
**Related:** WebSocket subscription (eth_subscribe), reorg handling (indexer rollback), backfill (historical indexing), event log
**Plain:** Code that waits for a blockchain program to announce something and then acts.
**Simple:** A doorbell: when it rings you answer, and if the power was out you check for missed parcels.

### reorg handling (indexer rollback)
**Meaning:** The logic that detects that blocks already indexed were replaced, usually by a mismatched parent hash, removes their data and processes the new blocks. Waiting for confirmations or finality reduces how often it is needed.
**Usage:** "The indexer must delete rows from orphaned blocks, or we'll show a payment that never happened."
**Related:** chain reorganization, parent hash (previous block hash), finality, backfill (historical indexing)
**Plain:** When the blockchain changes its mind about recent blocks, your app undoes what it recorded from them.
**Simple:** A scorekeeper erases points when the referee overturns the last play.

### backfill (historical indexing)
**Meaning:** Loading past blocks and events into your database before following new ones, usually in block ranges to respect provider limits, and recording progress so it can resume.
**Usage:** "Backfill from the deployment block in chunks, then switch to live mode."
**Related:** indexer, event listener (contract event subscription), RPC rate limit (429 from provider), reorg handling (indexer rollback)
**Plain:** Filling in the history you missed before you start watching new activity.
**Simple:** Catching up on old episodes before watching the series live.

### monitoring (on-chain monitoring)
**Meaning:** Watching contracts for unusual events, large transfers, balance drops or admin actions and sending alerts. It lets a team notice exploits or misconfiguration quickly and react, for example by pausing the protocol.
**Usage:** "Page the on-call if the vault's balance falls sharply or anyone changes the owner."
**Related:** event log, pause function, incident response, Tenderly
**Plain:** Keeping watch on a blockchain program and raising an alarm when something odd happens.
**Simple:** A smoke detector: it doesn't stop a fire, but it wakes you in time to act.

### insufficient funds for gas
**Meaning:** An error meaning the sending account can't cover the amount sent plus the maximum possible fee, which is the gas limit times the fee per gas. The account needs more of the chain's native coin.
**Usage:** "The wallet has tokens but no ETH, so it fails with insufficient funds for gas."
**Related:** gas limit, native coin, faucet, max fee per gas
**Plain:** You don't have enough of the network's own coin to pay the processing fee.
**Simple:** You have a gift voucher for the goods but no cash for the delivery charge.

### nonce too low
**Meaning:** An error meaning the transaction uses an account nonce that has already been consumed by a mined transaction. Typical causes are sending with a stale count or several processes sharing one account.
**Usage:** "Two workers use the same key, that's why we keep getting nonce too low."
**Related:** nonce, eth_getTransactionCount, replacement transaction underpriced, pending transaction
**Plain:** Each payment from an account has a serial number, and you reused one that was already used.
**Simple:** Writing a second check with a check number that has already been cashed.

### replacement transaction underpriced
**Meaning:** An error when a new transaction reuses the nonce of a pending one but doesn't raise the fees enough. Nodes require a minimum increase, commonly about ten percent on both fee fields, before replacing it.
**Usage:** "Bump both the max fee and the priority fee, otherwise the speed-up is rejected."
**Related:** nonce, max fee per gas, priority fee, pending transaction
**Plain:** You tried to swap a waiting payment for a new one but didn't offer enough extra fee.
**Simple:** Outbidding your own earlier offer only counts if the raise is big enough.
