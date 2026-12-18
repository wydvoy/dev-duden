### Gas
**Meaning:** The unit measuring computational effort required to execute operations on Ethereum Virtual Machine, preventing infinite loops and allocating network resources proportionally to complexity.
**Usage:** "This transaction requires 45,000 gas, which at current prices costs 0.00009 ETH."
**Related:** Gas limit, gas price, out-of-gas, EVM opcode

### Opcodes
**Meaning:** Low-level CPU-like instructions that the EVM executes directly (e.g., PUSH, POP, ADD, MUL, SSTORE, SLOAD), forming the basis of bytecode and smart contract logic.
**Usage:** "The SOLIDITY compiler translates high-level code into EVM opcodes for deployment."
**Related:** Bytecode, gas cost, assembly, stack operations

### Contract Deployment
**Meaning:** Creating a new smart contract on a blockchain and initializing its state. A direct Ethereum creation transaction contains initialization code and omits the destination address.
**Usage:** "Deploying the new token contract required 2.1 million gas and 0.03 ETH."
**Related:** Bytecode, constructor, factory pattern, init code

### ABI Encoding
**Meaning:** The rules for packing function parameters, event data, and calldata into a binary format that contracts can decode, supporting dynamic arrays, structs, and nested types.
**Usage:** "The wallet contract uses ABI encoding to parse the transfer call's to and value fields."
**Related:** Calldata, pack(), encode(), event data

### Delegatecall
**Meaning:** A mechanism where a contract executes another contract's code in its own context, modifying the caller's storage and inheriting the caller's address, msg.value, and balance.
**Usage:** "The proxy uses delegatecall to delegate logic execution to the implementation contract."
**Related:** Proxy pattern, storage layout collision, implementation, library

### Proxies/Upgrades
**Meaning:** A contract architecture where a minimal proxy holds address and forwards delegatecall to an upgradeable implementation, enabling contract logic changes without altering the proxy's state or address.
**Usage:** "The ERC-1967 proxy pattern separates storage from logic for seamless upgrades."
**Related:** Admin, implementation, fallback, storage gap

### Storage Layout
**Meaning:** The organization of state variables in a contract's storage, including slot ordering, packing, and the impact of inheritance and modifiers on slot positions.
**Usage:** "Knowing the storage slot of a variable avoids unnecessary reads in library code."
**Related:** Slot, packing, layout collision, layout probe

### Reentrancy
**Meaning:** A vulnerability where an external call to an untrusted contract recurs back into the calling contract before its state updates, potentially draining funds if checks-effects-interactions are not followed.
**Usage:** "The DAO hack exploited reentrancy by recursively withdrawing before balance updates."
**Related:** Checks-effects-interactions, reentrancy guard, snapshot, proxy

### Access Control Patterns
**Meaning:** Contract mechanisms (e.g., onlyOwner, role-based access, modifiers) that restrict who can execute privileged functions, often using RBAC or access control lists on-chain.
**Usage:** "Only the admin can upgrade the proxy via the access-controlled owner function."
**Related:** Ownable, Role, modifier, authorization

### SSTORE
**Meaning:** An EVM opcode that writes a 32-byte word to persistent contract storage, with gas costs varying based on whether the slot was previously zero (expensive) or non-zero (cheaper), and refunds for clearing slots.
**Usage:** "The SSTORE operation dominates gas costs, so we batch writes into a single slot when possible."
**Related:** SLOAD, storage slot, gas cost, refund

### SLOAD
**Meaning:** An EVM opcode that reads a 32-byte word from persistent contract storage, costlier than memory operations but cheaper than SSTORE writes.
**Usage:** "Each SLOAD costs 2100 gas cold and 100 warm, adding up in loop-heavy functions."
**Related:** SSTORE, storage, gas cost

### Calldata
**Meaning:** The read-only input data passed to a contract function call, containing the function selector and ABI-encoded arguments. Reading it directly saves the gas of copying it to memory. Rollups posted their batches as calldata before the much cheaper blobs existed.
**Usage:** "Using calldata for external function parameters saves gas compared to memory copies."
**Related:** ABI encoding, memory, gas optimization

### Memory (EVM Memory)
**Meaning:** Volatile, linear byte-addressed memory in the EVM that persists only for the duration of a call, used for temporary computation and return data.
**Usage:** "Large arrays are built in memory first, then copied to storage in bulk to minimize SSTORE calls."
**Related:** Stack, storage, calldata, transient storage

### Stack (EVM Stack)
**Meaning:** The EVM's LIFO (last-in-first-out) operand stack, holding up to 1024 items of 32 bytes each, used for intermediate computation results.
**Usage:** "The compiler generates stack operations to handle arithmetic like ADD and MUL."
**Related:** Memory, opcode, PUSH, POP

### Transient Storage (EIP-1153)
**Meaning:** Temporary storage that persists only for the duration of a transaction, enabling cheaper reentrancy guards and intermediate state without permanent SSTORE costs.
**Usage:** "Transient storage provides a gas-efficient reentrancy lock that resets each transaction."
**Related:** TSTORE, TLOAD, reentrancy guard, storage

### TSTORE/TLOAD
**Meaning:** EVM opcodes (EIP-1153) for reading and writing transient storage slots, costing 100 gas like memory operations instead of thousands for persistent storage.
**Usage:** "We migrated the reentrancy guard to TSTORE/TLOAD to cut 2000 gas per call."
**Related:** Transient storage, SSTORE, gas

### Function Selector
**Meaning:** The first 4 bytes of keccak256(function signature), used to identify which function is being called from calldata's starting bytes.
**Usage:** "The fallback dispatcher reads the 4-byte function selector to route calls to implementations."
**Related:** Calldata, ABI, dispatch, keccak256

### Fallback Function
**Meaning:** A special function invoked when a contract receives Ether without calldata or when no function selector matches, enabling proxy forwarding and payable behavior.
**Usage:** "The proxy's fallback function delegate-calls to the implementation for all unknown selectors."
**Related:** Receive function, proxy, delegatecall, dispatch

### Receive Function
**Meaning:** A special payable function triggered when a contract receives plain Ether transfers (empty calldata), separate from the fallback function.
**Usage:** "The receive function accepts direct ETH transfers and emits a Deposit event."
**Related:** Fallback function, payable, Ether transfer

### Constructor
**Meaning:** A special function executed once at contract deployment to initialize state variables and perform setup, with its code excluded from deployed bytecode.
**Usage:** "The constructor sets the initial owner and mints the pre-mine to the deployer."
**Related:** Deployment, init code, bytecode, immutable variables

### Immutable Variables
**Meaning:** State variables assigned only in the constructor and embedded directly in bytecode, allowing cheaper reads than storage slots since they're immutable after deployment.
**Usage:** "Making the token address immutable saves an SLOAD on every function that reads it."
**Related:** Storage, constant, bytecode, gas optimization

### Bytecode
**Meaning:** The compiled EVM machine code deployed on-chain, consisting of opcodes that the EVM executes, beginning with deployment code and runtime code.
**Usage:** "The deployed bytecode is only 5KB, well under the 24KB contract size limit."
**Related:** Opcodes, deployment, EIP-170, init code

### Init Code (Creation Code)
**Meaning:** The deployment bytecode that runs once during contract creation, constructing runtime code and returning it for storage on-chain.
**Usage:** "Init code executes the constructor logic and returns the runtime bytecode to be stored."
**Related:** Bytecode, constructor, deployment, runtime code

### Runtime Code (Deployed Bytecode)
**Meaning:** The persistent bytecode stored at a contract address after deployment, executed on subsequent calls to the contract.
**Usage:** "The runtime code size must stay under 24,576 bytes per EIP-170."
**Related:** Bytecode, init code, contract size limit

### CREATE / CREATE2
**Meaning:** EVM opcodes for deploying new contracts; CREATE derives address from sender+nonce, while CREATE2 uses deployer address, salt, and init-code hash for deterministic addresses.
**Usage:** "CREATE2 lets us precompute the contract address before deployment using a salt."
**Related:** Factory pattern, address prediction, salt, counterfactual

### Contract Address (Deterministic)
**Meaning:** An address computed deterministically from deployment parameters (CREATE2) or nonce sequence (CREATE), enabling pre-funding and counterfactual deployment patterns.
**Usage:** "The deterministic CREATE2 address received funds before the contract was actually deployed."
**Related:** CREATE2, salt, counterfactual, address prediction

### Factory Pattern
**Meaning:** A contract that deploys other contracts, often using CREATE2 for deterministic addresses and minimal proxies (clones) for gas-efficient replication.
**Usage:** "The factory uses EIP-1167 clones to deploy thousands of wallets cheaply."
**Related:** CREATE2, clone, minimal proxy

### Minimal Proxy (EIP-1167)
**Meaning:** A tiny 45-byte proxy pattern that delegate-calls to a shared implementation, enabling gas-efficient contract cloning without redeploying full bytecode.
**Usage:** "Each user vault is a minimal proxy pointing to the same implementation, saving deployment gas."
**Related:** Proxy, clone, factory, delegatecall

### Diamond Proxy (EIP-2535)
**Meaning:** A multi-facet proxy standard where one contract delegates different functions to multiple implementation contracts ("facets"), enabling modular upgrades beyond size limits.
**Usage:** "The diamond proxy splits the lending logic across three facets to bypass the 24KB limit."
**Related:** Proxy, facets, loupe, modularity

### UUPS Proxy (Universal Upgradeable Proxy Standard)
**Meaning:** An upgradeable proxy pattern (ERC-1822) where the upgrade logic lives in the implementation contract rather than the proxy, moving authority to the logic contract.
**Usage:** "The UUPS proxy's implementation validates upgrades before allowing proxy pointer updates."
**Related:** Proxy, upgrade, implementation, ERC-1822

### Transparent Proxy
**Meaning:** An upgradeable proxy pattern where admin calls are distinguished from user calls by msg.sender checks, preventing admin from accidentally triggering implementation logic.
**Usage:** "The transparent proxy prevents the admin address from calling user functions."
**Related:** Proxy, admin, selector clash

### Selector Clash (Function Selector Collision)
**Meaning:** A vulnerability where a proxy admin function selector collides with an implementation function selector, causing unintended behavior in transparent proxies.
**Usage:** "Selector clash protection ensures admin functions can't be shadowed by implementation functions."
**Related:** Transparent proxy, function selector, collision

### Storage Gap (Reserved Slots)
**Meaning:** Unused storage slots reserved in upgradeable contracts to prevent new variables from colliding with future implementations' storage layout during upgrades.
**Usage:** "The contract reserves a 50-slot gap for future state variables without layout shifts."
**Related:** Storage layout, upgrade safety, reserved slots

### Inheritance Linearization (C3)
**Meaning:** Solidity's method of ordering base contracts via C3 linearization to resolve diamond inheritance, ensuring consistent storage layout and override resolution.
**Usage:** "C3 linearization determines which base contract's function wins in multiple inheritance."
**Related:** Solidity, inheritance, override, storage layout

### Modifier
**Meaning:** A reusable piece of code that wraps function execution, commonly used for access control (onlyOwner), reentrancy guards (nonReentrant), and validation.
**Usage:** "The onlyOwner modifier reverts if msg.sender isn't the contract owner."
**Related:** Access control, function behavior, reusability

### Event / Log
**Meaning:** A record emitted by a contract via the LOG opcode, stored in transaction receipts for off-chain indexing, significantly cheaper than storage writes.
**Usage:** "Transfer events let indexers track token movements without scanning every balance slot."
**Related:** LOG opcode, indexing, receipt, off-chain

### Keccak256 (Hash Function)
**Meaning:** The cryptographic hash function (often called SHA3) used throughout Ethereum for addresses, function selectors, storage slots, and Merkle trees.
**Usage:** "The mapping slot is keccak256(key ++ slotNumber) for dynamic storage access."
**Related:** Hash, address derivation, storage slot, selector

### Mapping (Solidity)
**Meaning:** A key-value store in contract storage where each entry's slot is derived via keccak256(key, slot), providing gas-efficient lookup without iteration.
**Usage:** "The balances mapping uses address as key, with slot values derived per-account."
**Related:** Storage slot, hash, dictionary

### Bytes32 Slot Packing
**Meaning:** Storing multiple small values (uint128, bool, address) in a single 32-byte storage slot to reduce SSTORE costs via packing optimization.
**Usage:** "Packing two uint128 values into one slot halves storage costs for paired counters."
**Related:** Storage layout, SSTORE, optimization

### Immutable / Constant
**Meaning:** Constant and immutable variables are embedded in bytecode rather than stored, offering free reads but only settable at compile or deployment time respectively.
**Usage:** "The immutable token address avoids SLOADs, unlike a regular storage variable."
**Related:** Bytecode embedding, deployment, gas savings

### Assembly (Yul)
**Meaning:** Solidity's low-level inline assembly language (Yul) providing direct EVM opcode access for gas optimizations and complex operations not exposed in Solidity.
**Usage:** "Inline assembly optimized the library's math operations, cutting gas by 30%."
**Related:** Yul, opcodes, gas optimization, low-level
