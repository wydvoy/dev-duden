### Gas
**Meaning:** The unit measuring computational effort required to execute operations on Ethereum Virtual Machine, preventing infinite loops and allocating network resources proportionally to complexity.
**Usage:** "This transaction requires 45,000 gas, which at current prices costs 0.00009 ETH."
**Related:** Gas limit, gas price, out-of-gas, EVM opcode
**Plain:** Gas is the unit that measures how much computing work an Ethereum operation needs. Users pay for gas, so bigger tasks cost more, and endless loops run out of gas and stop.
**Simple:** A heavier package needs more stamps. Likewise, a bigger blockchain task burns more gas and costs more; if you run out, it stops.

### Opcodes
**Meaning:** Low-level CPU-like instructions that the EVM executes directly (e.g., PUSH, POP, ADD, MUL, SSTORE, SLOAD), forming the basis of bytecode and smart contract logic.
**Usage:** "The SOLIDITY compiler translates high-level code into EVM opcodes for deployment."
**Related:** Bytecode, gas cost, assembly, stack operations
**Plain:** Opcodes are the tiny built-in instructions, like adding numbers or saving data, that Ethereum's virtual machine (EVM) runs one at a time. Smart contract code is compiled into them.
**Simple:** A cashier's till does one tiny step per button: add price, then save total. The EVM runs a contract by doing one opcode at a time.

### Contract Deployment
**Meaning:** Creating a new smart contract on a blockchain and initializing its state. A direct Ethereum creation transaction contains initialization code and omits the destination address.
**Usage:** "Deploying the new token contract required 2.1 million gas and 0.03 ETH."
**Related:** Bytecode, constructor, factory pattern, init code
**Plain:** Deploying a smart contract puts a new program on a blockchain and sets its starting values. On Ethereum, a direct creation request includes the program code and leaves the destination address blank.
**Simple:** You publish a voting contract with zero votes. People can now send votes to its new address.

### ABI Encoding
**Meaning:** The rules for packing function parameters, event data, and calldata into a binary format that contracts can decode, supporting dynamic arrays, structs, and nested types.
**Usage:** "The wallet contract uses ABI encoding to parse the transfer call's to and value fields."
**Related:** Calldata, pack(), encode(), event data
**Plain:** ABI encoding converts function arguments and event data into a binary format that smart contracts can understand, handling complex data types like lists and nested structures.
**Simple:** When you send money from a wallet, the app packs the recipient's address and amount into a code that the blockchain can read and process.

### Delegatecall
**Meaning:** A mechanism where a contract executes another contract's code in its own context, modifying the caller's storage and inheriting the caller's address, msg.value, and balance.
**Usage:** "The proxy uses delegatecall to delegate logic execution to the implementation contract."
**Related:** Proxy pattern, storage layout collision, implementation, library
**Plain:** With delegatecall, a contract borrows another contract's code but runs it using its own data, address, and balance. So the borrowed code changes the caller's storage, not its own.
**Simple:** You borrow a friend's recipe but cook in your own kitchen. The recipe's steps use up and change your pantry, not your friend's.

### Proxies/Upgrades
**Meaning:** A contract architecture where a minimal proxy holds address and forwards delegatecall to an upgradeable implementation, enabling contract logic changes without altering the proxy's state or address.
**Usage:** "The ERC-1967 proxy pattern separates storage from logic for seamless upgrades."
**Related:** Admin, implementation, fallback, storage gap
**Plain:** A smart contract uses a proxy to forward requests to an upgradeable part. This lets the logic change without affecting the proxy's address or stored data.
**Simple:** A vending machine's front panel (proxy) sends customer orders to its back (logic). When the back gets updated, the front stays the same, so customers don't notice.

### Storage Layout
**Meaning:** The organization of state variables in a contract's storage, including slot ordering, packing, and the impact of inheritance and modifiers on slot positions.
**Usage:** "Knowing the storage slot of a variable avoids unnecessary reads in library code."
**Related:** Slot, packing, layout collision, layout probe
**Plain:** A contract's saved variables sit in numbered storage slots, placed in the order they are declared. Small variables can share a slot, so their order affects cost and where data lives.
**Simple:** A shelf has numbered cubbies. Two small toys share one cubby, so fetching both takes one trip. Order them badly and you waste cubbies.

### Reentrancy
**Meaning:** A vulnerability where an external call to an untrusted contract recurs back into the calling contract before its state updates, potentially draining funds if checks-effects-interactions are not followed.
**Usage:** "The DAO hack exploited reentrancy by recursively withdrawing before balance updates."
**Related:** Checks-effects-interactions, reentrancy guard, snapshot, proxy
**Plain:** A contract sends money to another contract, which calls back into the first one before its balance record is updated. It can repeat withdrawals and take more than it should.
**Simple:** A cashier hands you cash before crossing your name off. You rush back and ask again before it's marked, getting paid twice.

### Access Control Patterns
**Meaning:** Contract mechanisms (e.g., onlyOwner, role-based access, modifiers) that restrict who can execute privileged functions, often using RBAC or access control lists on-chain.
**Usage:** "Only the admin can upgrade the proxy via the access-controlled owner function."
**Related:** Ownable, Role, modifier, authorization
**Plain:** Smart contracts use rules to decide who can do important actions. These rules might let only certain people or roles, like an admin, perform tasks like upgrading a contract.
**Simple:** Imagine a treasure chest that only the captain can open. The contract acts like the chest, letting only the admin (captain) change its contents.

### SSTORE
**Meaning:** An EVM opcode that writes a 32-byte word to persistent contract storage, with gas costs varying based on whether the slot was previously zero (expensive) or non-zero (cheaper), and refunds for clearing slots.
**Usage:** "The SSTORE operation dominates gas costs, so we batch writes into a single slot when possible."
**Related:** SLOAD, storage slot, gas cost, refund
**Plain:** SSTORE writes a value into a smart contract's permanent storage. It costs the most when a slot goes from empty to filled, less when changing a filled slot, and clearing a slot earns a gas refund.
**Simple:** You post a score on a permanent board. A blank spot costs more to fill, rewriting costs less, and wiping it refunds some.

### SLOAD
**Meaning:** An EVM opcode that reads a 32-byte word from persistent contract storage, costlier than memory operations but cheaper than SSTORE writes.
**Usage:** "Each SLOAD costs 2100 gas cold and 100 warm, adding up in loop-heavy functions."
**Related:** SSTORE, storage, gas cost
**Plain:** A smart contract reads a 32-byte data block from its storage, which is more expensive than using memory but less costly than writing new data.
**Simple:** The contract checks a box labeled 'user123' to see if it has a secret message inside, paying a small fee each time it looks.

### Calldata
**Meaning:** The read-only input data passed to a contract function call, containing the function selector and ABI-encoded arguments. Reading it directly saves the gas of copying it to memory. Rollups posted their batches as calldata before the much cheaper blobs existed.
**Usage:** "Using calldata for external function parameters saves gas compared to memory copies."
**Related:** ABI encoding, memory, gas optimization
**Plain:** Calldata is the read-only input sent with a call to a smart contract function. It holds a short function ID and the arguments, and reading it directly avoids the gas cost of copying to memory.
**Simple:** You hand a clerk a filled-out form. Reading it at the counter costs less than first copying it onto a notepad.

### Memory (EVM Memory)
**Meaning:** Volatile, linear byte-addressed memory in the EVM that persists only for the duration of a call, used for temporary computation and return data.
**Usage:** "Large arrays are built in memory first, then copied to storage in bulk to minimize SSTORE calls."
**Related:** Stack, storage, calldata, transient storage
**Plain:** The EVM uses a temporary, linear memory space for quick computations during a call. It disappears after the call ends, so data must be saved elsewhere if needed later.
**Simple:** You build a list in a sandbox, then copy it to a safe place before the sandbox resets.

### Stack (EVM Stack)
**Meaning:** The EVM's LIFO (last-in-first-out) operand stack, holding up to 1024 items of 32 bytes each, used for intermediate computation results.
**Usage:** "The compiler generates stack operations to handle arithmetic like ADD and MUL."
**Related:** Memory, opcode, PUSH, POP
**Plain:** The EVM keeps temporary values in a stack, where the last item added is the first one taken out. It holds up to 1024 items.
**Simple:** You stack plates while washing. You can only grab the top one, which is the last one you added.

### Transient Storage (EIP-1153)
**Meaning:** Temporary storage that persists only for the duration of a transaction, enabling cheaper reentrancy guards and intermediate state without permanent SSTORE costs.
**Usage:** "Transient storage provides a gas-efficient reentrancy lock that resets each transaction."
**Related:** TSTORE, TLOAD, reentrancy guard, storage
**Plain:** Transient storage holds data only until the current transaction ends, then erases it. It costs less than permanent storage, so it suits short-lived notes like a reentrancy lock (a flag that blocks repeat entry).
**Simple:** While building a block house, you jot steps on a clipboard. When you finish, the clipboard is wiped, but the house stays.

### TSTORE/TLOAD
**Meaning:** EVM opcodes (EIP-1153) for reading and writing transient storage slots, costing 100 gas like memory operations instead of thousands for persistent storage.
**Usage:** "We migrated the reentrancy guard to TSTORE/TLOAD to cut 2000 gas per call."
**Related:** Transient storage, SSTORE, gas
**Plain:** TSTORE and TLOAD are commands in Ethereum's blockchain system that let smart contracts temporarily store and retrieve data. They use less gas than regular storage commands, making transactions cheaper.
**Simple:** A smart contract uses TSTORE to save a number for a moment, then TLOAD to get it back, like leaving a note on a desk and picking it up later.

### Function Selector
**Meaning:** The first 4 bytes of keccak256(function signature), used to identify which function is being called from calldata's starting bytes.
**Usage:** "The fallback dispatcher reads the 4-byte function selector to route calls to implementations."
**Related:** Calldata, ABI, dispatch, keccak256
**Plain:** A function selector is a four-byte ID taken from a hash (a scrambled fingerprint) of a function's name and parameter types. A call's first bytes carry it, so the contract knows which function to run.
**Simple:** A mailroom clerk reads the short code at the top of each letter, then sends the letter to the worker that code names.

### Fallback Function
**Meaning:** A special function invoked when a contract receives Ether without calldata or when no function selector matches, enabling proxy forwarding and payable behavior.
**Usage:** "The proxy's fallback function delegate-calls to the implementation for all unknown selectors."
**Related:** Receive function, proxy, delegatecall, dispatch
**Plain:** A fallback function is the default code a contract runs when a call matches no other function. Proxy contracts use it to pass unknown calls on to another contract.
**Simple:** A front desk gets a request matching no listed service, so its default rule hands it to the back office to handle.

### Receive Function
**Meaning:** A special payable function triggered when a contract receives plain Ether transfers (empty calldata), separate from the fallback function.
**Usage:** "The receive function accepts direct ETH transfers and emits a Deposit event."
**Related:** Fallback function, payable, Ether transfer
**Plain:** A receive function is the special code a contract runs when it gets plain Ether with no data attached. Calls with data that match no function go to the fallback function instead.
**Simple:** You send ETH to a contract's address with no message attached. The contract's receive function runs automatically and accepts the payment.

### Constructor
**Meaning:** A special function executed once at contract deployment to initialize state variables and perform setup, with its code excluded from deployed bytecode.
**Usage:** "The constructor sets the initial owner and mints the pre-mine to the deployer."
**Related:** Deployment, init code, bytecode, immutable variables
**Plain:** A constructor is a function that runs only when a smart contract is first created. It sets up initial values and prepares the contract for use, but its code isn't included in the final contract code.
**Simple:** A shop owner copies prices and the manager's name into the shop's records on opening day. The instruction sheet is used once, then thrown away.

### Immutable Variables
**Meaning:** State variables assigned only in the constructor and embedded directly in bytecode, allowing cheaper reads than storage slots since they're immutable after deployment.
**Usage:** "Making the token address immutable saves an SLOAD on every function that reads it."
**Related:** Storage, constant, bytecode, gas optimization
**Plain:** An immutable variable is set once in the constructor, when the contract is deployed, and can never change afterward. Its value is copied into the contract's code, so reading it costs less than reading storage.
**Simple:** A shop prints its tax rate on every receipt pad on opening day. Clerks read the pad instead of opening the ledger, saving effort.

### Bytecode
**Meaning:** The compiled EVM machine code deployed on-chain, consisting of opcodes that the EVM executes, beginning with deployment code and runtime code.
**Usage:** "The deployed bytecode is only 5KB, well under the 24KB contract size limit."
**Related:** Opcodes, deployment, EIP-170, init code
**Plain:** Bytecode is the compiled machine code the Ethereum Virtual Machine (EVM) runs, made of low-level instructions called opcodes. Compiling a smart contract produces it, and the deployed version is stored on the blockchain.
**Simple:** A cook translates a recipe into numbered button presses for a machine. The machine only understands those presses, so it follows them exactly.

### Init Code (Creation Code)
**Meaning:** The deployment bytecode that runs once during contract creation, constructing runtime code and returning it for storage on-chain.
**Usage:** "Init code executes the constructor logic and returns the runtime bytecode to be stored."
**Related:** Bytecode, constructor, deployment, runtime code
**Plain:** Init code runs once when a smart contract is created. It builds the contract's main code and sends it to be stored on the blockchain.
**Simple:** A setup crew (init code) builds the shop (runtime code) once, then leaves. Only the finished shop stays open for customers.

### Runtime Code (Deployed Bytecode)
**Meaning:** The persistent bytecode stored at a contract address after deployment, executed on subsequent calls to the contract.
**Usage:** "The runtime code size must stay under 24,576 bytes per EIP-170."
**Related:** Bytecode, init code, contract size limit
**Plain:** After a smart contract is deployed, its runtime code stays stored at the contract's address. Every later call to that address runs this code.
**Simple:** A shop posts its instructions at a fixed address. Each time a customer arrives, staff follow those same posted steps.

### CREATE / CREATE2
**Meaning:** EVM opcodes for deploying new contracts; CREATE derives address from sender+nonce, while CREATE2 uses deployer address, salt, and init-code hash for deterministic addresses.
**Usage:** "CREATE2 lets us precompute the contract address before deployment using a salt."
**Related:** Factory pattern, address prediction, salt, counterfactual
**Plain:** CREATE and CREATE2 deploy new contracts. CREATE derives the address from the creator and its nonce (a running counter); CREATE2 uses the creator, a chosen salt, and a hash of the setup code.
**Simple:** A builder combines their name, a chosen word, and the plan's fingerprint. Anyone repeating that math learns the shop's address before it opens.

### Contract Address (Deterministic)
**Meaning:** An address computed deterministically from deployment parameters (CREATE2) or nonce sequence (CREATE), enabling pre-funding and counterfactual deployment patterns.
**Usage:** "The deterministic CREATE2 address received funds before the contract was actually deployed."
**Related:** CREATE2, salt, counterfactual, address prediction
**Plain:** A deterministic contract address follows fixed rules: CREATE uses the creator and its nonce (a running counter); CREATE2 uses the creator, a salt, and a code hash. So it can be known, even funded, before deployment.
**Simple:** A fixed formula gives the address of a shop not yet built. A friend mails a gift there, and it's waiting when the shop opens.

### Factory Pattern
**Meaning:** A contract that deploys other contracts, often using CREATE2 for deterministic addresses and minimal proxies (clones) for gas-efficient replication.
**Usage:** "The factory uses EIP-1167 clones to deploy thousands of wallets cheaply."
**Related:** CREATE2, clone, minimal proxy
**Plain:** A factory is a smart contract whose job is to deploy other contracts. It often uses CREATE2 for predictable addresses and small clone contracts to make each new copy cheap.
**Simple:** A key-cutting machine makes a new key whenever a customer asks. A factory contract likewise creates a new contract each time someone requests one.

### Minimal Proxy (EIP-1167)
**Meaning:** A tiny 45-byte proxy pattern that delegate-calls to a shared implementation, enabling gas-efficient contract cloning without redeploying full bytecode.
**Usage:** "Each user vault is a minimal proxy pointing to the same implementation, saving deployment gas."
**Related:** Proxy, clone, factory, delegatecall
**Plain:** A minimal proxy is a tiny contract, about 45 bytes, that passes each call to one shared contract holding the real code. Many copies stay cheap because that full code is deployed only once.
**Simple:** Fifty shop counters each have a sticky note saying 'ask the head office.' Staff there answer every question, so only one full manual exists.

### Diamond Proxy (EIP-2535)
**Meaning:** A multi-facet proxy standard where one contract delegates different functions to multiple implementation contracts ("facets"), enabling modular upgrades beyond size limits.
**Usage:** "The diamond proxy splits the lending logic across three facets to bypass the 24KB limit."
**Related:** Proxy, facets, loupe, modularity
**Plain:** A diamond proxy is one contract that sends each function call to a helper contract called a facet. Splitting logic this way allows piece-by-piece upgrades and gets past one contract's size limit.
**Simple:** A front desk sends billing questions to the billing office and shipping questions to the shipping office. Replacing one office changes only that service.

### UUPS Proxy (Universal Upgradeable Proxy Standard)
**Meaning:** An upgradeable proxy pattern (ERC-1822) where the upgrade logic lives in the implementation contract rather than the proxy, moving authority to the logic contract.
**Usage:** "The UUPS proxy's implementation validates upgrades before allowing proxy pointer updates."
**Related:** Proxy, upgrade, implementation, ERC-1822
**Plain:** A UUPS proxy keeps its upgrade function in the logic contract, not in the proxy. Upgrading means calling that function through the proxy; it validates the request, then points the proxy to new code.
**Simple:** A shop's counter passes requests to a back office. The steps for swapping in a new back office are written there, not at the counter.

### Transparent Proxy
**Meaning:** An upgradeable proxy pattern where admin calls are distinguished from user calls by msg.sender checks, preventing admin from accidentally triggering implementation logic.
**Usage:** "The transparent proxy prevents the admin address from calling user functions."
**Related:** Proxy, admin, selector clash
**Plain:** A transparent proxy checks who is calling. Admin calls go to its own management functions; everyone else's calls are forwarded to the contract's logic, so the admin can't accidentally trigger user functions.
**Simple:** A receptionist checks each visitor's badge. Managers go to the management room; everyone else is sent to the service desk.

### Selector Clash (Function Selector Collision)
**Meaning:** A vulnerability where a proxy admin function selector collides with an implementation function selector, causing unintended behavior in transparent proxies.
**Usage:** "Selector clash protection ensures admin functions can't be shadowed by implementation functions."
**Related:** Transparent proxy, function selector, collision
**Plain:** Every function is called by a short ID called a selector. A selector clash happens when a proxy's admin function and a logic-contract function share the same ID, so a call may run the wrong one.
**Simple:** Two offices share one room number. A visitor asking for that number is sent to the wrong office.

### Storage Gap (Reserved Slots)
**Meaning:** Unused storage slots reserved in upgradeable contracts to prevent new variables from colliding with future implementations' storage layout during upgrades.
**Usage:** "The contract reserves a 50-slot gap for future state variables without layout shifts."
**Related:** Storage layout, upgrade safety, reserved slots
**Plain:** A storage gap is a block of unused storage slots an upgradeable contract reserves. Later versions can add new variables there instead of shifting existing ones, which would scramble saved values.
**Simple:** A bookshelf leaves a few empty slots after the first section. New books fill those slots, so every later section's books stay in place.

### Inheritance Linearization (C3)
**Meaning:** Solidity's method of ordering base contracts via C3 linearization to resolve diamond inheritance, ensuring consistent storage layout and override resolution.
**Usage:** "C3 linearization determines which base contract's function wins in multiple inheritance."
**Related:** Solidity, inheritance, override, storage layout
**Plain:** When a Solidity contract inherits from several parents, C3 linearization puts them into one fixed order. That order decides which parent's version of a function wins and keeps storage layout consistent.
**Simple:** Three relatives each set a bedtime rule. A fixed ranking list says whose rule wins, so the house always follows one.

### Modifier
**Meaning:** A reusable piece of code that wraps function execution, commonly used for access control (onlyOwner), reentrancy guards (nonReentrant), and validation.
**Usage:** "The onlyOwner modifier reverts if msg.sender isn't the contract owner."
**Related:** Access control, function behavior, reusability
**Plain:** A modifier is a code snippet that runs before or after a function. It checks conditions like ownership or prevents certain actions to secure the code.
**Simple:** A lock on a door only lets the owner enter. Before opening, it checks if the person has the key.

### Event / Log
**Meaning:** A record emitted by a contract via the LOG opcode, stored in transaction receipts for off-chain indexing, significantly cheaper than storage writes.
**Usage:** "Transfer events let indexers track token movements without scanning every balance slot."
**Related:** LOG opcode, indexing, receipt, off-chain
**Plain:** A contract creates a record when something happens, like a transfer. This record is stored separately from main data, making it cheaper to track changes later.
**Simple:** When you send a token, the blockchain notes it in a list. This list helps others see who got the token without checking every account.

### Keccak256 (Hash Function)
**Meaning:** The cryptographic hash function (often called SHA3) used throughout Ethereum for addresses, function selectors, storage slots, and Merkle trees.
**Usage:** "The mapping slot is keccak256(key ++ slotNumber) for dynamic storage access."
**Related:** Hash, address derivation, storage slot, selector
**Plain:** Keccak256 is a hash function: it turns any input into a fixed-length code, and the same input always gives the same code. Ethereum uses it for addresses, function selectors, and storage locations.
**Simple:** A scrambling machine turns any sentence into a short code. The same sentence always gives the same code; changing one letter gives a totally different one.

### Mapping (Solidity)
**Meaning:** A key-value store in contract storage where each entry's slot is derived via keccak256(key, slot), providing gas-efficient lookup without iteration.
**Usage:** "The balances mapping uses address as key, with slot values derived per-account."
**Related:** Storage slot, hash, dictionary
**Plain:** A mapping stores values under keys, like an address's balance. Solidity calculates each value's storage slot from the key and the mapping's own slot number, so lookups are direct with no searching.
**Simple:** A locker room assigns each person a shelf by a formula using their name. Asking for a name goes straight to its shelf, no searching.

### Bytes32 Slot Packing
**Meaning:** Storing multiple small values (uint128, bool, address) in a single 32-byte storage slot to reduce SSTORE costs via packing optimization.
**Usage:** "Packing two uint128 values into one slot halves storage costs for paired counters."
**Related:** Storage layout, SSTORE, optimization
**Plain:** Packing stores several small values, such as two 16-byte numbers, together in one 32-byte storage slot. Fewer slots are used, so fewer costly storage writes are needed.
**Simple:** Two small items share one rented locker instead of two lockers. You pay for one locker's rent, so the cost drops.

### Immutable / Constant
**Meaning:** Constant and immutable variables are embedded in bytecode rather than stored, offering free reads but only settable at compile or deployment time respectively.
**Usage:** "The immutable token address avoids SLOADs, unlike a regular storage variable."
**Related:** Bytecode embedding, deployment, gas savings
**Plain:** Constant values are fixed when the code is compiled, and immutable values are fixed once at deployment. Both are copied into the contract's code instead of storage, so reading them costs less.
**Simple:** A shop's name is painted on its sign when built; its tax rate is printed on receipt pads at opening. Neither changes or needs ledger lookups.

### Assembly (Yul)
**Meaning:** Solidity's low-level inline assembly language (Yul) providing direct EVM opcode access for gas optimizations and complex operations not exposed in Solidity.
**Usage:** "Inline assembly optimized the library's math operations, cutting gas by 30%."
**Related:** Yul, opcodes, gas optimization, low-level
**Plain:** Inline assembly lets Solidity developers write low-level EVM instructions directly, using a language called Yul. It can lower gas fees and handle tasks plain Solidity doesn't expose.
**Simple:** A developer rewrites a math step as direct low-level instructions. The contract may then need less gas, the fee paid for running code, each time.

### Checks-Effects-Interactions (CEI)
**Meaning:** A smart-contract ordering pattern: first validate conditions, then update the contract's own state, and only then call external contracts or send ether. Doing state updates before external calls prevents reentrancy attacks.
**Usage:** "Zero the balance before the transfer; that withdraw function breaks checks-effects-interactions."
**Related:** reentrancy, smart contract, Solidity
**Plain:** A safety rule for blockchain programs: check the request, update your own records, and only then pay out or call other programs.
**Simple:** A cashier marks the voucher as used before handing over cash, so it cannot be redeemed twice.

### EVM (Ethereum Virtual Machine)
**Meaning:** The stack-based virtual machine that executes smart-contract bytecode on Ethereum and compatible chains, charging gas per opcode. Every node runs it deterministically to reach the same state.
**Usage:** "It's EVM-compatible, so the same Solidity contract deploys there unchanged."
**Related:** Gas, Solidity, Stack (EVM Stack), smart contract
**Plain:** The EVM is the shared engine that runs programs on Ethereum. Every computer in the network runs the same steps and gets the same result.
**Simple:** Like a recipe every kitchen follows exactly, so every cake comes out identical.

### gas limit
**Meaning:** The maximum amount of gas a transaction may consume, set by the sender; execution that runs out reverts but still pays for gas used. Blocks also have a gas limit capping total work per block.
**Usage:** "The call ran out of gas, so bump the gas limit instead of trusting the estimate."
**Related:** Gas, gas price, Base Fee (EIP-1559)
**Plain:** The gas limit is the most computing work you allow a blockchain transaction to use. If it needs more, it stops and fails.
**Simple:** Like telling a taxi driver to stop at 30 dollars on the meter, even if you are not there yet.

### gas price (fee per gas)
**Meaning:** The amount a sender pays per unit of gas, usually in gwei. Since EIP-1559 it consists of a protocol base fee that is burned plus a priority tip to the block producer, capped by a max fee.
**Usage:** "Gas price spiked during the mint, so we waited an hour."
**Related:** Gas, Base Fee (EIP-1559), Priority Fee (Tip), wei and gwei
**Plain:** Gas price is how much you pay for each unit of computing work on a blockchain. It rises when the network is busy.
**Simple:** Like surge pricing for taxis: the same trip costs more per mile at rush hour.

### msg.sender and msg.value
**Meaning:** Solidity globals for the current call: msg.sender is the address that directly called the function, which may be a contract, and msg.value is the amount of wei sent with it. They are the basis of most access control and payment logic.
**Usage:** "Check msg.sender, not tx.origin, or a malicious contract can act on the user's behalf."
**Related:** Solidity, address (blockchain address), smart contract
**Plain:** In blockchain programs, msg.sender tells the code who called it, and msg.value tells it how much money came with the call.
**Simple:** Like a shop till noting who is at the counter and how much cash they just handed over.

### require, revert and custom errors (Solidity)
**Meaning:** Solidity mechanisms that abort execution and roll back all state changes of the call: require checks a condition, revert aborts explicitly, and custom errors give typed, gas-cheap failure reasons.
**Usage:** "Replace the string messages with custom errors; it saves gas and the frontend can decode them."
**Related:** Solidity, smart contract, Gas
**Plain:** These are ways for a blockchain program to stop and undo everything it did when something is wrong, with a reason for the failure.
**Simple:** Like a cashier cancelling the whole sale and handing everything back when the card is declined.

### smart contract
**Meaning:** A program deployed at an address on a blockchain whose code and state are public and which executes deterministically when transactions call it. Deployed code is normally immutable, so bugs often need proxies or migrations to fix.
**Usage:** "The smart contract holds the escrow and releases it when both sides confirm."
**Related:** Solidity, EVM, dApp, Diamond Proxy (EIP-2535)
**Plain:** A smart contract is a program stored on a blockchain that runs automatically when called. Anyone can read it, and usually nobody can change it afterwards.
**Simple:** Like a vending machine: put in the right coins and it always gives the snack, with no shopkeeper needed.

### Solidity
**Meaning:** The main high-level, statically typed language for writing smart contracts for the EVM, with a C-family syntax. It compiles to EVM bytecode and an ABI describing the contract's interface.
**Usage:** "The contracts are in Solidity, tested with Foundry, and audited before mainnet."
**Related:** EVM, smart contract, Mapping (Solidity)
**Plain:** Solidity is the most common programming language for writing programs that run on Ethereum-style blockchains.
**Simple:** Like the language a recipe is written in before the kitchen machine follows it.

### view and pure functions (Solidity)
**Meaning:** Solidity function modifiers: view functions may read but not modify contract state, and pure functions neither read nor modify it. Called off-chain they cost no gas because no transaction is needed.
**Usage:** "Make getBalance a view function so the frontend can read it without paying gas."
**Related:** Solidity, Gas, smart contract
**Plain:** In blockchain programs, these are functions that only look at data or just calculate. Because they change nothing, reading them is free.
**Simple:** Like checking a price tag versus buying the item: looking costs nothing.

### ecrecover (signature recovery)
**Meaning:** An EVM precompile, exposed in Solidity, that returns the address that produced a given ECDSA signature over a message hash. Used to verify off-chain signatures; it returns the zero address on invalid input, and signatures can be malleable or replayed without nonces.
**Usage:** "Check that ecrecover didn't return address zero, and include a nonce and chain ID in the signed message."
**Related:** ECDSA (Elliptic Curve Digital Signature Algorithm), Selector / Signature Malleability (ECDSA), replay attack, Digital signature
**Plain:** ecrecover works out which wallet signed a message, so a smart contract can check that a person really approved something without them sending a transaction.
**Simple:** Like matching a handwritten signature to the name on file to see who actually signed the note.

### ERC-1967 (proxy storage slots)
**Meaning:** A standard defining fixed, pseudo-random storage slots in which proxy contracts store their implementation, admin and beacon addresses, so they never collide with the implementation's variables and explorers and tools can find them.
**Usage:** "Read the ERC-1967 implementation slot to confirm the proxy points at the new version."
**Related:** UUPS Proxy (Universal Upgradeable Proxy Standard), Proxies/Upgrades, Delegatecall, initializer (initialize function)
**Plain:** ERC-1967 sets agreed hidden spots where upgradeable smart contracts store which version of their code they currently use, so the data never gets mixed up.
**Simple:** Like every building keeping its fuse box in the same marked cupboard, so electricians always know where to look.

### gas estimation (eth_estimateGas)
**Meaning:** Predicting how much gas a transaction will consume, usually by calling the node's eth_estimateGas, which simulates execution and searches for the lowest sufficient gas limit. Results can be wrong when state changes before inclusion, so wallets add a margin.
**Usage:** "Estimation passed but the tx ran out of gas; add a 20% buffer for the loop that depends on pool state."
**Related:** gas limit, Gas, transaction simulation (tx simulation, transaction preview), gas price (fee per gas)
**Plain:** Gas estimation predicts how much computing work, and so how much fee, a blockchain transaction will need before you send it.
**Simple:** Like a taxi app quoting the fare before the ride; traffic may change it, so you budget a little extra.

### gas optimization (gas golfing)
**Meaning:** Reducing the gas a smart contract costs to deploy or call, through techniques like packing storage variables, caching storage reads, using calldata, custom errors and unchecked math. Extreme versions are called gas golfing and can hurt readability and safety.
**Usage:** "Pack those three uint64s into one slot; that saves two cold SSTOREs per mint."
**Related:** Gas, Opcodes, Transient Storage (EIP-1153), Solidity
**Plain:** Gas optimization means rewriting smart contract code so it uses less computing work, making it cheaper for users to run on the blockchain.
**Simple:** Like packing a suitcase cleverly so you fit everything in one bag and avoid paying for a second.

### initializer (initialize function)
**Meaning:** A function that sets up state in upgradeable contracts in place of a constructor, because a proxy delegatecalls into the implementation and never runs its constructor. It must be guarded to run only once and implementations should disable it.
**Usage:** "Call _disableInitializers in the implementation's constructor so nobody can initialize it directly."
**Related:** Constructor, Proxies/Upgrades, UUPS Proxy (Universal Upgradeable Proxy Standard), OpenZeppelin Contracts
**Plain:** An initializer is a set-up function for upgradeable smart contracts that sets starting values. It must only ever run once, or an attacker could take control.
**Simple:** Like the first-time setup of a new phone: it should happen once, not every time someone else picks it up.

### OpenZeppelin Contracts
**Meaning:** A widely used open-source library of audited Solidity building blocks, including ERC-20, ERC-721 and ERC-1155 implementations, access control, proxies, SafeERC20 and security utilities, which projects inherit instead of writing from scratch.
**Usage:** "Inherit OpenZeppelin's ERC20 and AccessControl; don't hand-roll the token."
**Related:** ERC-20 (Fungible Token), Ownable (onlyOwner), Proxies/Upgrades, ReentrancyGuard (nonReentrant modifier)
**Plain:** OpenZeppelin Contracts is a free, well-checked collection of ready-made smart contract parts, like standard tokens and permission systems, that developers reuse.
**Simple:** Like buying certified, tested door locks instead of making your own from scratch.

### Ownable (onlyOwner)
**Meaning:** A common Solidity access-control pattern, popularized by OpenZeppelin, where a contract records a single owner address and restricts sensitive functions with an onlyOwner modifier, with functions to transfer or renounce ownership.
**Usage:** "Make the owner a multisig, not a single key, before mainnet; everything is onlyOwner."
**Related:** Access Control Patterns, Multisig (Multi-signature), OpenZeppelin Contracts, msg.sender and msg.value
**Plain:** Ownable is a simple pattern where one account is the owner of a smart contract, and only that account can use its admin functions.
**Simple:** Like a shop where only the person holding the master key can change the prices.

### payable (Solidity payable)
**Meaning:** A Solidity keyword marking a function, constructor or address as able to receive ether. Calls that send ether to non-payable functions revert, and receive or payable fallback functions handle plain ether transfers.
**Usage:** "The deposit reverted because the function wasn't marked payable."
**Related:** Solidity, msg.sender and msg.value, Ethereum (ETH, ether), view and pure functions (Solidity)
**Plain:** In the Solidity language, payable marks the parts of a smart contract that are allowed to accept the Ethereum currency. Others reject payments.
**Simple:** Like a vending machine slot labeled coins accepted; push money into any other slot and it comes straight back.

### pull over push (withdrawal pattern)
**Meaning:** A smart contract design where the contract records amounts owed and lets recipients withdraw them, instead of sending funds to many addresses in one transaction. It isolates failing or malicious recipients and reduces reentrancy and gas-limit risks.
**Usage:** "Don't loop over winners sending ETH; record balances and let them claim."
**Related:** Reentrancy, gas limit, denial of service (DoS), unchecked external call (unchecked return value)
**Plain:** Pull over push means a smart contract records what each person is owed and lets them collect it, rather than sending money to everyone at once.
**Simple:** Like leaving prize envelopes at the front desk for winners to collect, instead of mailing them all and handling every bounce.

### ReentrancyGuard (nonReentrant modifier)
**Meaning:** An OpenZeppelin base contract whose nonReentrant modifier sets a lock flag on entry and clears it on exit, so any call that re-enters a guarded function during execution reverts. It complements, not replaces, the checks-effects-interactions pattern.
**Usage:** "Mark withdraw and claim nonReentrant; both make external calls before the bookkeeping is finished."
**Related:** Reentrancy, Checks-Effects-Interactions (CEI), OpenZeppelin Contracts, read-only reentrancy
**Plain:** ReentrancyGuard is a ready-made safety lock for smart contracts. While a protected function is running, any attempt to call back into it is refused.
**Simple:** Like a single-person changing room with a lock: while someone is inside, nobody else can get in until they come out.

### transaction receipt (receipt)
**Meaning:** The record a node returns for an executed transaction, including success or revert status, gas used, effective gas price, created contract address and emitted event logs. Apps read receipts to confirm outcomes and decode events.
**Usage:** "Don't trust the hash alone; wait for the receipt and check status is 1."
**Related:** Event / Log, Gas, logs bloom (block logs bloom filter), block explorer (blockchain explorer)
**Plain:** A transaction receipt is the record created after a blockchain transaction runs, showing whether it worked, how much it cost and what events happened.
**Simple:** Like the till slip after you pay: it shows whether the payment went through, the amount and what you bought.

### logs bloom (block logs bloom filter)
**Meaning:** A 2048-bit bloom filter in each Ethereum block header and receipt recording which contract addresses and event topics appear in its logs, letting nodes quickly skip blocks that cannot contain a matching event during log queries.
**Usage:** "eth_getLogs uses the logs bloom to skip blocks, but false positives still need a real scan."
**Related:** bloom filter, transaction receipt (receipt), Event / Log, blockchain indexer (chain indexer)
**Plain:** The logs bloom is a compact summary in each Ethereum block that hints which events might be inside, so searches can skip blocks that definitely don't have them.
**Simple:** Like a contents sticker on a moving box: if it doesn't list books, you skip it; if it does, you still open it to check.

### Move language (Sui Move, Aptos Move)
**Meaning:** A smart contract language, originally from Meta's Diem project and used on Sui and Aptos, built around resources: typed assets that cannot be copied or implicitly dropped, only moved, preventing whole classes of token bugs by design.
**Usage:** "In Move the coin is a resource, so you physically can't duplicate it by mistake."
**Related:** smart contract, Rust, Solidity, Solana program (on-chain program)
**Plain:** Move is a programming language for smart contracts where digital assets behave like physical objects: they can be handed over, but never accidentally copied or lost.
**Simple:** Like real banknotes: you can give one away, but you can't photocopy it into two.

### Vyper
**Meaning:** A Pythonic smart contract language for the EVM that deliberately omits features like inheritance, modifiers and inline assembly to favor readability and auditability. It is used in some large DeFi protocols.
**Usage:** "The pool is written in Vyper, so audit it against the specific compiler version it used."
**Related:** Solidity, EVM (Ethereum Virtual Machine), Compiler Bug / Solidity Bug, Bytecode
**Plain:** Vyper is a programming language for Ethereum smart contracts that looks like Python and leaves out complicated features on purpose, making code easier to check.
**Simple:** Like a kitchen with only basic utensils: fewer fancy tools means fewer ways to cut yourself.

### Multicall (Multicall3)
**Meaning:** A contract that bundles several calls into one and returns all results together. Front ends use it to read many values from the same block in one request; for state-changing calls, the target sees the Multicall contract as msg.sender.
**Usage:** "Batch the 40 balance reads through Multicall instead of firing 40 RPC requests."
**Related:** Ethereum JSON-RPC, ABI encoding, msg.sender and msg.value
**Plain:** A helper that asks many questions of the blockchain in one go.
**Simple:** One trip to the shop with a full list instead of forty trips for one item each.

### Permit2
**Meaning:** A shared token approval contract from Uniswap Labs. Users approve Permit2 once per token, then grant apps limited, expiring access through signatures. It brings permit-style approvals to tokens without native support, but users must still inspect what they sign.
**Usage:** "Support Permit2 so users sign a message instead of sending a new approval for every app."
**Related:** ERC-2612, allowance, approval phishing, EIP-712
**Plain:** One approval service that many apps share. You then allow each app by signing, with limits on amount and time.
**Simple:** A concierge who holds your key and lends it only with your signed, dated note.

### precompile (precompiled contract)
**Meaning:** A function built into the EVM client and reachable at a fixed address like a contract, used for heavy operations such as signature recovery, hashing or pairing checks. Chains can differ in which ones they offer.
**Usage:** "Use the P-256 precompile for passkey checks, but confirm the target chain has it."
**Related:** ecrecover, EVM, BLS signature aggregation, opcodes
**Plain:** A built-in shortcut for difficult calculations that would cost too much in a normal contract.
**Simple:** A calculator bolted to the exam desk for the one sum too long to do by hand.

### event topics and indexed parameters
**Meaning:** The searchable part of an EVM log. The first topic is normally the hash of the event signature, and up to three parameters marked indexed fill the others, while the remaining values go into the unsearchable data field.
**Usage:** "Mark the owner address as indexed, otherwise we can't filter events by user."
**Related:** Event / Log, eth_getLogs, logs bloom, Keccak256
**Plain:** Labels on a recorded event that make it easy to find later. Only a few details can be labels.
**Simple:** The tabs on a filing folder: three words on the outside, everything else on the pages inside.

### contract size limit (EIP-170, 24 KB limit)
**Meaning:** The cap of 24,576 bytes on deployed EVM contract code, in force on Ethereum since 2016. Larger contracts must be split, use libraries or proxies, or compile for smaller output. Ethereum's planned Glamsterdam upgrade, expected in 2027, raises the cap to 64 KiB.
**Usage:** "We hit the contract size limit, so move the view helpers into a library."
**Related:** bytecode, Diamond Proxy, Solidity optimizer, contract deployment
**Plain:** A contract may only be so big. If it is too large, developers have to split it up.
**Simple:** A suitcase over the airline's limit: repack it into two bags or leave something out.

### Solidity optimizer (optimizer runs, via-IR)
**Meaning:** The compiler stage that reduces bytecode size and gas. The runs setting expresses how often code is expected to execute, so high values favour cheaper calls and low values favour smaller deployment; via-IR compiles through Yul for broader optimisation but takes longer.
**Usage:** "Lower the optimizer runs for the factory, it's deployed often and barely called."
**Related:** gas optimization, contract size limit, Assembly (Yul), bytecode
**Plain:** A compiler setting that makes a contract either cheaper to use or cheaper to publish.
**Simple:** Packing for one trip or for daily commuting: the best bag is a different one.

### NatSpec (Ethereum Natural Language Specification)
**Meaning:** Solidity's structured comment format, with tags such as @notice, @param and @dev. The compiler can turn it into user and developer documentation, and some tools read special tags for upgrades or verification.
**Usage:** "Add NatSpec to every external function before the audit starts."
**Related:** Solidity, ABI encoding, contract verification
**Plain:** A tidy way to write explanations next to contract code so that tools can turn them into documents.
**Simple:** Care labels sewn into clothes in a layout that every laundry understands.

### namespaced storage (ERC-7201)
**Meaning:** A storage layout convention that places a module's variables in a struct at a slot derived from a unique namespace. It prevents collisions between inherited contracts in upgradeable systems and avoids the need for storage gaps.
**Usage:** "The new library version uses namespaced storage, so our old storage gaps no longer apply."
**Related:** storage layout, storage gap, Proxies/Upgrades, Delegatecall Storage Collision
**Plain:** Each part of a contract gets its own marked area for data, so parts do not overwrite each other.
**Simple:** Housemates labelling their own fridge shelves instead of guessing how much space to leave.

### CREATE3 (deterministic cross-chain deployment)
**Meaning:** A deployment pattern, not an opcode, that combines CREATE2 and CREATE so the final address depends on the factory and salt but not on the contract code. It helps get the same address on several chains even when constructor arguments differ.
**Usage:** "Use CREATE3, the constructor takes a different router on each chain and that would change the CREATE2 address."
**Related:** CREATE / CREATE2, factory pattern, contract address
**Plain:** A trick for giving a program the same address on several blockchains, even if its details differ.
**Simple:** Reserving the same house number in every town before deciding what each house looks like.

### typed transaction (EIP-2718 transaction envelope)
**Meaning:** A transaction format that begins with a type number telling clients how to read the rest. It lets Ethereum add kinds such as dynamic-fee, blob and delegation transactions without breaking older ones.
**Usage:** "The library rejects it because it doesn't know typed transaction type 4."
**Related:** Base Fee (EIP-1559), blob transaction, access list, EIP-7702
**Plain:** Each transaction starts with a number that says which kind it is, so new kinds can be added safely.
**Simple:** The form number in the corner of official paperwork that tells the clerk which rules apply.

### access list (EIP-2930 access list)
**Meaning:** An optional transaction field that declares which addresses and storage slots will be used, paying for them up front at a slightly lower price. It saves gas only when enough listed slots are actually used. The planned Glamsterdam upgrade adds a data charge that outweighs this discount.
**Usage:** "Generate the access list with eth_createAccessList and check that it really lowers the gas."
**Related:** SLOAD, typed transaction, gas optimization
**Plain:** A transaction can announce which data it will need. Sometimes that makes it a little cheaper.
**Simple:** Pre-ordering ingredients at a small discount: worthwhile only if you cook with them.

### keeper (keeper bot, contract automation)
**Meaning:** An off-chain bot or service that triggers contract functions when a time or condition is reached, because contracts cannot start themselves. Contracts should verify the condition again and tolerate late or repeated calls. Hosted services can shut down, so keep a way to trigger the function yourself.
**Usage:** "Let a keeper call harvest daily, but make the function safe for anyone to call."
**Related:** liquidation bot, relayer, idempotency, cron job
**Plain:** A helper that wakes a contract at the right moment, since it cannot act by itself.
**Simple:** A lamplighter: the lamps work fine, but somebody has to come by and light them.

### state variable (contract storage variable)
**Meaning:** A variable declared at contract level whose value persists in storage between transactions. Writing it is among the most expensive operations in Solidity, so contracts keep such writes small.
**Usage:** "You're updating that state variable inside the loop, cache it locally and write it once."
**Related:** storage slot, SSTORE, storage layout, Immutable / Constant
**Plain:** It is a piece of information the program remembers permanently on the blockchain, such as who the owner is.
**Simple:** A number carved on a plaque stays after everyone leaves the room, and changing it costs money each time.

### struct (Solidity struct)
**Meaning:** A custom type that groups related fields, such as a listing's seller, price and deadline. In storage, ordering small fields next to each other lets them share slots and saves gas.
**Usage:** "Reorder the struct so the two uint128 fields pack into one slot."
**Related:** mapping (Solidity), bytes32 slot packing, storage slot, array (Solidity array)
**Plain:** It bundles several facts about one thing under one name, and in contracts the order of those facts affects the cost.
**Simple:** A luggage tag with fields for name, flight and seat keeps everything about one bag together.

### array (Solidity array)
**Meaning:** A list of same-typed values, fixed or dynamic in size. Looping over an array that users can keep growing may eventually exceed the block gas limit and make the function impossible to call.
**Usage:** "Don't loop over every holder in that array, it'll run out of gas once the list grows."
**Related:** mapping (Solidity), out of gas error, denial of service (DoS) in contracts, struct (Solidity struct)
**Plain:** An array is a numbered list. On a blockchain, going through a very long one can cost more than one transaction is allowed to spend.
**Simple:** Calling every name on a list works for a class, but not for a whole stadium in one lesson.

### enum (Solidity enum)
**Meaning:** A user-defined type with a fixed set of named values, stored as a small integer, often used to track the phase of a sale, auction or escrow. Converting an out-of-range number to it reverts.
**Usage:** "Add a Status enum so the escrow can't be released twice."
**Related:** state machine (contract states), struct (Solidity struct), modifier, require, revert and custom errors (Solidity)
**Plain:** It is a short list of allowed choices, such as open, paid or closed, so the program can't be in any other state.
**Simple:** A dial with only three marked positions: off, low and high. There is no setting in between.

### uint256
**Meaning:** An unsigned integer of 256 bits, Solidity's default number type and the EVM's native word size. It cannot be negative or hold fractions, so token amounts are stored as whole numbers of the smallest unit.
**Usage:** "Store it as a uint256 in wei and only format decimals in the frontend."
**Related:** decimals (token decimals), integer overflow/underflow, checked arithmetic (SafeMath), wei and gwei (ether units)
**Plain:** It is a very large whole number that is zero or higher. Contracts use it for balances and amounts.
**Simple:** A shop counts everything in cents, so a price of two and a half is written as 250.

### address and address payable
**Meaning:** Solidity types for a 20-byte account identifier. A value of type address payable additionally offers transfer and send for paying ether, and a plain address must be converted with payable() before using them.
**Usage:** "Cast the recipient with payable() or the compiler won't let you call transfer."
**Related:** address (blockchain address), transfer and send (Solidity), payable (Solidity payable), msg.sender and msg.value
**Plain:** An address is like an account number on the blockchain. One kind of it is marked in the code as able to be paid directly.
**Simple:** Two contact cards look the same, but only one is stamped "payments go here", and the payment desk insists on the stamp.

### bytes and string (Solidity)
**Meaning:** Dynamic data types holding a byte sequence of any length, with string intended for UTF-8 text. String has no built-in length or indexing, and storing long values on chain costs a lot of gas.
**Usage:** "Use bytes32 for that identifier, a string costs more gas and we never show it."
**Related:** calldata, bytes32 slot packing, storage, memory and calldata (data locations), on-chain vs off-chain metadata (NFT metadata storage)
**Plain:** They hold text or raw data of varying size. Saving a lot of it on a blockchain is expensive.
**Simple:** A telegram charged by the letter: "meet at noon" is cheap, a whole novel is not.

### function visibility (public, external, internal, private)
**Meaning:** Keywords controlling who can use a function: public from anywhere, external from outside the contract, internal from it and its children, private from it alone. State variables can be public, internal or private.
**Usage:** "That helper is public by mistake, make it internal before anyone calls it directly."
**Related:** access control vulnerability, view and pure functions (Solidity), modifier, private variable (Solidity private)
**Plain:** These labels decide who is allowed to press which buttons of a program. A wrong label can let strangers do things they shouldn't.
**Simple:** A shop has a public entrance, a delivery hatch for outsiders, a staff room for the family firm and the owner's drawer.

### private variable (Solidity private)
**Meaning:** A state variable marked private cannot be accessed by other contracts, but its value is not secret. Anyone can read it from the chain's storage, so passwords, keys and hidden answers must never be stored this way.
**Usage:** "Private doesn't mean hidden, anyone can read that slot with getStorageAt."
**Related:** storage slot, commit-reveal scheme, function visibility (public, external, internal, private), on-chain randomness (weak randomness)
**Plain:** "Private" only stops other programs from asking for the value. People can still look it up.
**Simple:** A diary in a glass case: nobody else can write in it or pick it up, but anyone can read the open page.

### interface (Solidity interface)
**Meaning:** A declaration of external function signatures without implementations, used to call another contract in a type-safe way. It carries no code and does not check that the target address really behaves that way.
**Usage:** "Import the IERC20 interface and call balanceOf on whatever address gets passed in."
**Related:** abstract contract, ABI (Application Binary Interface), ERC-165 (interface detection, supportsInterface), external call (contract-to-contract call)
**Plain:** It is a list of what another program claims it can do, so your program knows how to ask. It doesn't guarantee an honest answer.
**Simple:** A restaurant menu tells you what to order, not how it's cooked or whether it will be any good.

### abstract contract
**Meaning:** A contract that cannot be deployed on its own because it is marked abstract, usually with at least one function left unimplemented. Child contracts inherit its shared logic and fill in the gaps.
**Usage:** "Make the base vault abstract and let each strategy implement totalAssets."
**Related:** interface (Solidity interface), inheritance (contract inheritance), override and virtual (Solidity)
**Plain:** It is a half-finished blueprint. Other programs build on it and supply the missing parts.
**Simple:** A form letter with blank lines: the standard text is done, but it can't be sent until someone fills the blanks.

### library (Solidity library)
**Meaning:** A unit of reusable functions with no state variables of its own. Internal functions are compiled into the calling contract, while external ones live in a separately deployed library reached by delegatecall.
**Usage:** "Move the math into a library, we're close to the contract size limit."
**Related:** delegatecall, contract size limit (EIP-170, 24 KB limit), OpenZeppelin Contracts, inheritance (contract inheritance)
**Plain:** It is a shared toolbox of ready functions that several programs can use instead of each writing its own.
**Simple:** Neighbors share one ladder kept in a common shed, and use it on their own houses.

### inheritance (contract inheritance)
**Meaning:** A contract declaring parents with the is keyword and receiving their state variables, functions and modifiers, all compiled into one deployed contract. With several parents, their order affects overrides and storage layout.
**Usage:** "Don't reorder the parents in an upgrade, inheritance order shifts the storage layout."
**Related:** inheritance linearization (C3), override and virtual (Solidity), storage layout, abstract contract
**Plain:** A new program starts with everything an existing one has and then adds or changes things.
**Simple:** You take over a family recipe with all its steps and add your own topping.

### override and virtual (Solidity)
**Meaning:** A function marked virtual may be replaced by a child contract, and the replacing function is marked override. The compiler rejects an override of a non-virtual function, and super calls the parent's version.
**Usage:** "Override the transfer hook and call super first, or the balances never update."
**Related:** inheritance (contract inheritance), abstract contract, inheritance linearization (C3)
**Plain:** One keyword says "this behavior may be changed later", the other says "I am changing it".
**Simple:** A recipe marks the sauce as "swap if you like", and your version notes "using my own sauce here".

### constructor arguments
**Meaning:** Values passed to a contract's constructor when it is deployed, ABI-encoded and appended to the init code. Explorers need them to verify the source, and they change the address computed by CREATE2.
**Usage:** "Verification failed because the constructor arguments don't match what we deployed with."
**Related:** constructor, init code (creation code), CREATE / CREATE2, contract verification (source code verification)
**Plain:** These are the starting settings you give a program once, at the moment you publish it.
**Simple:** When a trophy is ordered, the name is engraved as it is made, and it isn't asked again.

### pragma solidity (compiler version pragma)
**Meaning:** A line at the top of a Solidity file that states which compiler versions may build it, such as an exact version or a caret range. The compiler refuses the file if its own version falls outside.
**Usage:** "The pragma says ^0.8.20, but the CI image only has an older solc."
**Related:** solc (Solidity compiler), compiler version pinning (Solidity), SPDX license identifier
**Plain:** It is a note in the code saying which versions of the translating program are acceptable.
**Simple:** A game box says "ages eight and up", so a younger player is turned away before starting.

### compiler version pinning (Solidity)
**Meaning:** Fixing one exact solc version, plus optimizer and target EVM settings, in the source and build config. The same inputs then give the same bytecode, which makes audits and source verification match the deployment.
**Usage:** "Pin the compiler in foundry.toml so CI and my laptop produce identical bytecode."
**Related:** pragma solidity (compiler version pragma), solc (Solidity compiler), Solidity optimizer (optimizer runs, via-IR), contract verification (source code verification)
**Plain:** Everyone agrees on exactly one version of the translating tool, so the published program matches what was checked.
**Simple:** Baking with the same oven and settings every time, so each cake comes out like the one that was tasted and approved.

### SPDX license identifier
**Meaning:** A comment such as SPDX-License-Identifier: MIT at the top of a Solidity file that states its license in a machine-readable way. The compiler warns when it is missing and records it in the metadata.
**Usage:** "Add the SPDX license identifier, the build is full of warnings without it."
**Related:** pragma solidity (compiler version pragma), solc (Solidity compiler), contract verification (source code verification)
**Plain:** SPDX is a standard set of short license names. This one line tells others what they are allowed to do with the code.
**Simple:** A small label on a photo saying whether you may copy and reuse it.

### solc (Solidity compiler)
**Meaning:** The official compiler that turns Solidity source into EVM bytecode and an ABI, with options for the optimizer and target EVM version. Frameworks such as Foundry and Hardhat download and run it.
**Usage:** "Which solc version is this project on? The error only shows up on the newer one."
**Related:** bytecode, ABI (Application Binary Interface), pragma solidity (compiler version pragma), Solidity optimizer (optimizer runs, via-IR)
**Plain:** It translates the contract code people write into the instructions the blockchain's computer can run.
**Simple:** A translator turns your letter into the only language the recipient reads.

### ABI (Application Binary Interface)
**Meaning:** In Ethereum, the description, usually a JSON file, of a contract's functions, events and errors with their parameter types. Apps and other contracts use it to encode calls and decode results and logs.
**Usage:** "Regenerate the ABI after that change or the frontend will call a function that no longer exists."
**Related:** ABI encoding, function selector, ABI decoding (abi.decode), ethers.js / viem / web3.js (Ethereum JavaScript libraries)
**Plain:** ABI, short for Application Binary Interface, is the instruction sheet telling an app which actions a contract offers and how to phrase them.
**Simple:** A remote control's button map: without it you can't tell which signal turns on what.

### ABI decoding (abi.decode)
**Meaning:** Converting ABI-encoded bytes, such as return data or callback payloads, back into typed values by stating the expected types. Decoding reverts if the data is too short or malformed, but wrong types can yield nonsense values.
**Usage:** "Use abi.decode on the return data to get the bool back, and check the length first."
**Related:** ABI encoding, abi.encodePacked, call, staticcall and low-level calls, missing return value tokens (USDT quirk)
**Plain:** A contract receives raw data and has to split it back into numbers, addresses and so on, knowing what to expect.
**Simple:** A fixed-width form arrives as one long line, and you cut it at the agreed places to read each field.

### abi.encodePacked
**Meaning:** A Solidity function that concatenates values using as few bytes as possible, without the padding of standard ABI encoding. Adjacent dynamic values can produce identical bytes for different inputs, so hashing them invites collisions.
**Usage:** "Don't hash two strings with encodePacked, use abi.encode so the boundary is preserved."
**Related:** ABI encoding, keccak256 (hash function), signature replay, Merkle airdrop (Merkle distributor)
**Plain:** It squeezes values together with no separators. Two different sets of text can then look exactly the same.
**Simple:** Write "ab" and "c" without a space and you get "abc", the same as "a" and "bc".

### block.timestamp and block.number
**Meaning:** Global values giving the current block's timestamp in seconds and its height. Contracts use them for deadlines and schedules, but timestamps can be slightly influenced by producers on some chains, and block intervals differ between chains.
**Usage:** "Use block.timestamp for the vesting, block.number would drift if we deploy on an L2."
**Related:** block timestamp manipulation, block time, vesting, signature expiry (deadline parameter)
**Plain:** A contract has no clock of its own. It reads the time and the page number from the block it is running in.
**Simple:** A letter is dated by the postmark, not by a watch inside the envelope.

### address(this).balance
**Meaning:** The amount of ether, in wei, that the current contract holds. Ether can be forced into a contract, so logic that expects this value to equal tracked deposits exactly can be broken.
**Usage:** "Never require address(this).balance to equal the total deposits, someone can force in one wei."
**Related:** force send (ether forced transfer), msg.sender and msg.value, invariant (protocol invariant), receive function
**Plain:** It is how much money the program itself is holding right now. Others can sometimes add to it uninvited.
**Simple:** A tip jar on a counter: you can count what's inside, but anyone may drop in a coin you didn't record.

### call, staticcall and low-level calls
**Meaning:** Address methods that send raw calldata to another account and return a success flag plus return data. call may change state and send ether, staticcall forbids state changes, and failures don't revert unless the caller checks.
**Usage:** "That's a low-level call and nobody checks success, so a failed payout passes silently."
**Related:** unchecked external call (unchecked return value), delegatecall, external call (contract-to-contract call), reentrancy
**Plain:** They are the most basic way one program asks another to do something. The caller must check whether it actually worked.
**Simple:** Shouting a request through a door: you have to listen for the answer, or you won't know it was refused.

### transfer and send (Solidity)
**Meaning:** Older methods for sending ether that forward only a 2300 gas stipend. transfer reverts on failure and send returns false. Recipients needing more gas fail, so newer compilers mark both as deprecated and call with a value is preferred, with reentrancy protection.
**Usage:** "Payouts to smart wallets fail with transfer, switch to call and guard against reentrancy."
**Related:** gas stipend (2300 gas), call, staticcall and low-level calls, receive function, ReentrancyGuard (nonReentrant modifier)
**Plain:** These are old ways to pay from a contract. They give the receiver so little room to react that some receivers fail.
**Simple:** A courier who waits only three seconds at the door: fine for a mailbox, useless if someone has to come downstairs.

### gas stipend (2300 gas)
**Meaning:** The small fixed amount of gas a recipient gets when ether is sent with value, as used by transfer and send. It is enough to emit a simple event but not to write new storage.
**Usage:** "The receive function writes a mapping, so it blows past the 2300 gas stipend."
**Related:** transfer and send (Solidity), receive function, gas, reentrancy
**Plain:** When money arrives at a contract, it may get only a tiny budget of computing to respond with.
**Simple:** A coin for a very short phone call: enough to say "got it", not to hold a conversation.

### 63/64 rule (EIP-150)
**Meaning:** A gas rule under which a call can forward at most 63/64 of the caller's remaining gas, so the caller always keeps a little to continue after the subcall. It also limits how deep calls can usefully nest.
**Usage:** "The inner call ran out of gas but the outer one carried on, thanks to the 63/64 rule."
**Related:** gas, out of gas error, try/catch (Solidity), gas estimation (eth_estimateGas)
**Plain:** When one program calls another, it must hold back a small share of its fuel so it can still act afterwards.
**Simple:** Lending a friend your car, you keep just enough fuel in a can to get yourself home.

### gas refund
**Meaning:** A credit against a transaction's gas cost, mainly for setting a storage slot from nonzero to zero. It is applied at the end of the transaction and capped at a fraction of the gas used.
**Usage:** "Clearing the old entries earns a gas refund, but the cap means it won't pay for the whole batch."
**Related:** SSTORE, delete keyword (Solidity delete), storage slot, gas optimization (gas golfing)
**Plain:** Freeing up stored data gives back part of the fee, though never all of it.
**Simple:** Returning empty bottles gets you a little money off your shopping, but not a free basket.

### out of gas error
**Meaning:** A failure where execution needs more gas than the transaction or call provides. All state changes in that frame are rolled back, and the gas already consumed is still paid for.
**Usage:** "Out of gas on the claim function, raise the limit or figure out why the loop got so long."
**Related:** gas limit, gas estimation (eth_estimateGas), execution reverted, 63/64 rule (EIP-150)
**Plain:** The action ran out of its computing budget halfway, so nothing happened, but the fee was still spent.
**Simple:** A taxi runs out of the fare you paid before arriving and takes you back to the start, keeping the money.

### execution reverted
**Meaning:** The general error a node or wallet returns when a contract call hits a revert, such as a failed require. State changes are undone, and the return data may carry a reason or custom error explaining why.
**Usage:** "All I get is execution reverted, simulate it with a trace to see which check failed."
**Related:** revert reason (revert string), require, revert and custom errors (Solidity), transaction simulation (tx simulation, transaction preview), transaction trace (debug_traceTransaction, call trace)
**Plain:** The contract refused the action and undid everything it had started. Usually some condition wasn't met.
**Simple:** A card payment is declined and your basket goes back on the shelf, as if you never checked out.

### revert reason (revert string)
**Meaning:** The data a reverting contract returns to explain the failure, either a string from require or revert, or an encoded custom error. Tools decode it with the ABI, and unnamed reverts show no message.
**Usage:** "The revert reason says insufficient allowance, you skipped the approve step."
**Related:** execution reverted, require, revert and custom errors (Solidity), ABI decoding (abi.decode)
**Plain:** It is the note a contract leaves saying why it turned you down.
**Simple:** A returned form with "signature missing" written on it, so you know what to fix.

### panic code (Solidity Panic)
**Meaning:** A numeric code in the built-in Panic(uint256) error that compiler-generated checks raise for bugs, such as 0x01 for a failed assert, 0x11 for overflow, 0x12 for division by zero and 0x32 for an out-of-bounds index.
**Usage:** "Panic 0x11 in the test means the subtraction underflowed."
**Related:** checked arithmetic (SafeMath), require, revert and custom errors (Solidity), execution reverted
**Plain:** It is a standard error number that points to a programming mistake rather than bad input from a user.
**Simple:** A warning light on a dashboard has its own symbol for each kind of fault.

### unchecked block (unchecked arithmetic)
**Meaning:** A Solidity block where integer arithmetic wraps around instead of reverting on overflow or underflow. It saves gas and is only safe where the code already guarantees the values stay in range.
**Usage:** "The loop counter can go in an unchecked block, but not the balance math."
**Related:** checked arithmetic (SafeMath), integer overflow/underflow, gas optimization (gas golfing), panic code (Solidity Panic)
**Plain:** It switches off the safety check on calculations to save fees. A mistake there produces wildly wrong numbers without warning.
**Simple:** A car's trip meter rolls from 999 back to 000 without beeping, which is fine only if you never drive that far.

### checked arithmetic (SafeMath)
**Meaning:** Arithmetic that reverts when a result overflows or underflows. It has been built into Solidity since 0.8, replacing the SafeMath library that older contracts used for the same protection.
**Usage:** "We're on 0.8, so drop SafeMath, checked arithmetic is the default."
**Related:** unchecked block (unchecked arithmetic), integer overflow/underflow, uint256, panic code (Solidity Panic)
**Plain:** The program stops the action if a sum would go past the largest or smallest number it can hold.
**Simple:** A cash register refuses to ring up a refund bigger than the money in the drawer instead of showing a nonsense total.

### try/catch (Solidity)
**Meaning:** A Solidity statement that handles failure of an external function call or contract creation, so the caller can react instead of reverting. It cannot catch errors from internal code, and some failures while decoding results still revert.
**Usage:** "Wrap the oracle read in try/catch and fall back to the cached price."
**Related:** external call (contract-to-contract call), revert reason (revert string), 63/64 rule (EIP-150), execution reverted
**Plain:** The program attempts something with another program and has a backup plan if that one refuses.
**Simple:** You try the front door, and if it's locked you use the side entrance instead of going home.

### delete keyword (Solidity delete)
**Meaning:** An operator that resets a variable to its default value, such as zero or false. Deleting an array element leaves a gap without shortening the array, and deleting a struct does not clear mappings inside it.
**Usage:** "delete only zeroes the slot in the array, swap with the last element and pop instead."
**Related:** gas refund, array (Solidity array), mapping (Solidity), storage slot
**Plain:** It wipes a stored value back to blank. It does not always remove the place where the value sat.
**Simple:** Erasing a name from a numbered list leaves an empty line, and the numbers below stay where they are.

### storage, memory and calldata (data locations)
**Meaning:** Solidity keywords that say where an array, struct, string or bytes value lives: storage persists on chain, memory lasts for one call and calldata is read-only call input. Assigning between locations usually copies the data, while a local storage variable only points to the original.
**Usage:** "Take the array as calldata, copying it into memory just wastes gas."
**Related:** storage slot, memory expansion cost, calldata, state variable (contract storage variable)
**Plain:** A contract can keep data permanently, hold it briefly while working, or just read what was sent in.
**Simple:** A filing cabinet for keeping, a whiteboard you wipe after the meeting, and the visitor's letter that you may read but not edit.

### stack too deep
**Meaning:** A Solidity compiler error raised when a function needs to reach more stack items than the EVM instructions can access, usually from many local variables or parameters. Grouping values in structs, splitting functions or via-IR compilation helps.
**Usage:** "Stack too deep again, bundle those parameters into a struct."
**Related:** stack (EVM stack), struct (Solidity struct), Solidity optimizer (optimizer runs, via-IR), solc (Solidity compiler)
**Plain:** One function is juggling more temporary values than the blockchain's computer can reach at once.
**Simple:** You can only grab the top plates of a tall pile, so the one you need far below is out of reach.

### memory expansion cost
**Meaning:** The gas charged when a call uses more EVM memory than before. It grows linearly at first and then quadratically, so very large arrays or return data can become disproportionately expensive.
**Usage:** "Copying the whole list into memory makes the expansion cost explode, paginate it."
**Related:** memory (EVM memory), gas, storage, memory and calldata (data locations), out of gas error
**Plain:** The more temporary workspace a contract uses, the more each extra bit costs.
**Simple:** The first few storage boxes are cheap to rent, but each further one costs more than the last.

### storage slot
**Meaning:** One 32-byte entry in a contract's persistent storage, addressed by a 256-bit index. Solidity assigns variables to slots in declaration order, packs small ones together and hashes keys to place mapping and dynamic array data.
**Usage:** "Both flags share a storage slot, so the second write is much cheaper."
**Related:** storage layout, bytes32 slot packing, SLOAD, ERC-1967 (proxy storage slots)
**Plain:** It is one numbered box where a contract permanently keeps a small piece of data.
**Simple:** A wall of numbered lockers, all the same size, where a few small items can share one locker.

### cold and warm access (EIP-2929)
**Meaning:** A gas rule where the first read or call touching a storage slot or address in a transaction is charged a higher cold price, and later touches in the same transaction get a much lower warm price.
**Usage:** "The second SLOAD is warm, so caching it saves less than you'd think."
**Related:** SLOAD, access list (EIP-2930 access list), gas optimization (gas golfing), storage slot
**Plain:** Looking something up the first time costs more. Looking it up again right after is cheap.
**Simple:** Fetching a file from the basement takes a while, but once it's on your desk, reading it again is quick.

### receive hook (onERC721Received)
**Meaning:** A function a token standard calls on a recipient contract during a safe transfer. The contract must return a specific value to accept, and because it runs external code, the sender must guard against reentrancy.
**Usage:** "Safe mint calls onERC721Received, so update the counter before that or someone can reenter."
**Related:** ERC-721 (Non-Fungible Token), reentrancy attack, ERC-165 (interface detection, supportsInterface), checks-effects-interactions (CEI)
**Plain:** Before tokens land in a program, the program is asked whether it can handle them. This prevents tokens from getting stuck.
**Simple:** A courier rings and waits for a signature before leaving a parcel, and takes it back if nobody signs.

### external call (contract-to-contract call)
**Meaning:** A call from one contract to another, which hands control to code the caller may not control. That code can fail, consume gas or call back, so state should be updated before it.
**Usage:** "Move the balance update above the external call."
**Related:** checks-effects-interactions (CEI), reentrancy, call, staticcall and low-level calls, try/catch (Solidity)
**Plain:** One contract asks another for something and waits. The other one might behave in unexpected ways while it has the turn.
**Simple:** Handing your phone to a stranger to make a call: lock your banking app first.

### internal transaction
**Meaning:** Block explorer wording for a value transfer or call made by a contract while executing a transaction. It is not a separate signed transaction and has no hash of its own, and is reconstructed from execution traces.
**Usage:** "The payout doesn't show in the token tab, look under internal transactions."
**Related:** transaction trace (debug_traceTransaction, call trace), block explorer (blockchain explorer), external call (contract-to-contract call), event / log
**Plain:** These are money movements that happen inside one action you started, shown separately so you can follow them.
**Simple:** You pay a travel agent once, and behind the scenes the agent pays the hotel and the airline.

### immutable contract (non-upgradeable contract)
**Meaning:** A contract deployed without any mechanism to replace its code. Users get predictable behavior with no upgrade key to trust, but bugs can only be handled by deploying a new contract and moving users over.
**Usage:** "The core is immutable, so a fix means a v2 deployment and a migration."
**Related:** transparent proxy, UUPS proxy (Universal Upgradeable Proxy Standard), renounce ownership, immutable variables
**Plain:** Once published, the program's rules can't be edited by anyone, for better or worse.
**Simple:** A message set in dried concrete: nobody can secretly change it, and nobody can fix a typo either.

### implementation contract (logic contract)
**Meaning:** The deployed contract whose code a proxy runs through delegatecall, using the proxy's storage. Upgrading means pointing the proxy at a new implementation, and the implementation's own initializer should be disabled.
**Usage:** "Verify the implementation contract too, or the explorer only shows the proxy."
**Related:** delegatecall, transparent proxy, storage layout, beacon proxy
**Plain:** It holds the instructions, while a separate front contract keeps the money and data and borrows those instructions.
**Simple:** A scorekeeper holds the scores and swaps in a new rulebook when the rules change.

### beacon proxy
**Meaning:** A proxy pattern where each proxy asks a shared beacon contract for the implementation address on every call. Updating the beacon once upgrades all proxies together, which also makes the beacon's owner very powerful.
**Usage:** "All user vaults are beacon proxies, one upgrade on the beacon patches every one."
**Related:** implementation contract (logic contract), factory pattern, transparent proxy, ProxyAdmin (proxy admin)
**Plain:** Many copies of a program all look at one shared pointer to find their instructions. Change the pointer and all change at once.
**Simple:** Every branch of a chain follows the recipe pinned at head office, so one new sheet changes all their dishes.

### ProxyAdmin (proxy admin)
**Meaning:** The account or small contract with permission to change a proxy's implementation, in OpenZeppelin's transparent proxy a ProxyAdmin contract with its own owner. Whoever controls it controls the protocol's code.
**Usage:** "Who owns the ProxyAdmin? It had better be the multisig behind a timelock."
**Related:** transparent proxy, centralization risk (admin key), timelock (governance delay), implementation contract (logic contract)
**Plain:** It is the holder of the keys that allow the program behind an app to be swapped.
**Simple:** The person who can change the locks of a building has more power than any single tenant.

### Ownable2Step
**Meaning:** An OpenZeppelin access control contract where transferring ownership needs two transactions: the owner nominates an address, and that address accepts. A mistyped or unusable address therefore never becomes owner.
**Usage:** "Use Ownable2Step so a typo in the new owner address doesn't brick the admin functions."
**Related:** Ownable (onlyOwner), renounce ownership, OpenZeppelin Contracts, access control patterns
**Plain:** Handing over control of a contract only counts once the new owner confirms they can receive it.
**Simple:** You offer someone your house keys, and they only count as handed over when that person takes them.

### renounce ownership
**Meaning:** Setting a contract's owner to the zero address so that owner-only functions can never be called again. It removes admin risk but also the ability to fix settings, and other roles or proxy admins may still exist.
**Usage:** "They renounced ownership, but the proxy admin can still upgrade the whole thing."
**Related:** Ownable (onlyOwner), Ownable2Step, immutable contract (non-upgradeable contract), centralization risk (admin key)
**Plain:** The creator permanently gives up special control over the program. It cannot be undone.
**Simple:** Welding the control panel shut: nobody can tamper with the settings, including you.

### salt (CREATE2 salt)
**Meaning:** A 32-byte value chosen by the deployer that, with the factory address and init code hash, determines the address CREATE2 produces. Reusing the same combination fails while a contract already exists there.
**Usage:** "Include the user's address in the salt so nobody can front-run their vault address."
**Related:** CREATE / CREATE2, contract address (deterministic), factory pattern, CREATE3 (deterministic cross-chain deployment)
**Plain:** It is a freely chosen number that helps decide where a new contract will live, so the address can be known in advance.
**Simple:** Picking your own locker code word: the same word in the same building always leads to the same locker.

### state machine (contract states)
**Meaning:** A contract design with explicit phases, such as funding, active and closed, where each function is only allowed in certain phases and transitions follow fixed rules. It prevents actions happening out of order.
**Usage:** "Model the auction as a state machine, so settle can't run while bidding is still open."
**Related:** enum (Solidity enum), modifier, escrow contract, invariant (protocol invariant)
**Plain:** The program moves through set stages and only permits what makes sense at the current one.
**Simple:** A washing machine won't open the door during the spin, only once the cycle is done.

### commit-reveal scheme
**Meaning:** A two-step pattern where participants first submit a hash of their choice and a secret, and later reveal both. Others cannot see or copy the choice early, though someone may still refuse to reveal.
**Usage:** "Bids go through commit-reveal so bots can't just outbid what they see in the mempool."
**Related:** commitment scheme (cryptographic commitment), keccak256 (hash function), front-running, on-chain randomness (weak randomness)
**Plain:** You first lock in your answer in a sealed form, and open it only after everyone has done the same.
**Simple:** Players write their guesses in sealed envelopes and open them together, so nobody can copy.

### escrow contract
**Meaning:** A contract that holds funds or tokens and releases them only when defined conditions are met, such as delivery confirmation, a deadline passing or an arbiter's decision. The code replaces or limits a trusted middleman.
**Usage:** "The escrow contract refunds the buyer automatically if the seller misses the deadline."
**Related:** state machine (contract states), HTLC (hash time-locked contract), pull over push (withdrawal pattern), multisig (multi-signature)
**Plain:** A program keeps the money safe in the middle until both sides have done what they promised.
**Simple:** A friend holds the stakes of a bet and hands them over only when the result is clear.

### invariant (protocol invariant)
**Meaning:** A property of a protocol that should hold after every transaction, such as total shares being backed by enough assets. Teams write invariants down and test or verify them, since a broken one signals a bug or exploit.
**Usage:** "The fuzzer broke the solvency invariant after a deposit, a donation and a withdraw."
**Related:** invariant testing, formal verification (contracts), fuzzing (contract fuzzing), constant product (x*y=k)
**Plain:** It is a rule that must always stay true, no matter what users do.
**Simple:** In a board game bank, the money in the box plus the money with players should always add up to the same total.

### PUSH0 opcode
**Meaning:** An EVM instruction added by EIP-3855 that pushes zero onto the stack more cheaply than earlier methods. Newer compiler targets emit it, and chains that lack it cannot run such bytecode.
**Usage:** "Deployment fails on that chain with invalid opcode, set the EVM version to paris so solc skips PUSH0."
**Related:** opcodes, solc (Solidity compiler), EVM equivalence vs EVM compatibility, network upgrade (Ethereum hard fork names)
**Plain:** It is a newer, cheaper instruction for "put a zero here". Some older blockchains don't understand it.
**Simple:** A new shortcut key saves a keystroke, but an old keyboard doesn't have it.

### Huff
**Meaning:** A low-level language for writing EVM bytecode almost directly, with macros and manual stack handling. It is used for highly gas-optimized contracts and for learning how the EVM works, at the cost of safety checks.
**Usage:** "The router is written in Huff, so budget extra audit time for the stack juggling."
**Related:** assembly (Yul), opcodes, Vyper, gas optimization (gas golfing)
**Plain:** It is a very bare programming language where the writer controls each tiny step the blockchain computer takes.
**Simple:** Driving with a manual gearbox and no assistance: more control, and more ways to stall.
