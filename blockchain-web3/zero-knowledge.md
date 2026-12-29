# Zero-Knowledge

Terms for zero-knowledge proofs and the systems built on them.

### zero-knowledge proof (ZKP, ZK proof)
**Meaning:** A cryptographic proof that convinces a verifier a statement is true without revealing anything beyond its truth. Succinct variants such as SNARKs and STARKs power privacy features and ZK rollups.
**Usage:** "The rollup posts a zero-knowledge proof, so L1 verifies the batch without re-executing it."
**Related:** Rollup, Layer 2 (L2), zk-SNARK
**Plain:** A zero-knowledge proof lets you prove something is true without showing the secret behind it.
**Simple:** Proving you know the password to a door by opening it, without ever saying the password aloud.

### prover and verifier (ZK prover, ZK verifier)
**Meaning:** The two roles in a proof system: the prover runs the computation and produces a proof that a statement is true, and the verifier checks that proof, typically much faster than redoing the work. On-chain verifiers are often smart contracts.
**Usage:** "Proving takes minutes on the GPU box, but the on-chain verifier checks it for a few hundred thousand gas."
**Related:** zero-knowledge proof (ZKP, ZK proof), zk-SNARK, ZK-Rollup, ZK circuit (arithmetic circuit)
**Plain:** In a zero-knowledge proof, the prover does the work and creates a proof, and the verifier quickly checks it is correct without redoing all the work.
**Simple:** A student shows the finished Sudoku; the teacher checks the rows in seconds instead of solving it from scratch.

### trusted setup (setup ceremony)
**Meaning:** A one-time generation of public parameters for certain proof systems such as Groth16 or KZG commitments, using secret randomness (toxic waste) that must be destroyed. Multi-party ceremonies stay secure if at least one participant discards their share.
**Usage:** "Groth16 needs a circuit-specific trusted setup, so a PLONK-style system with a universal setup is easier to upgrade."
**Related:** zk-SNARK, Groth16 and PLONK (SNARK proving systems), zk-STARK, zero-knowledge proof (ZKP, ZK proof)
**Plain:** A trusted setup is a one-time ceremony that creates shared settings for some proof systems. The secret ingredients must be destroyed, or someone could fake proofs.
**Simple:** Like many people each adding a secret twist to a lock design; as long as one forgets theirs, nobody can make a master key.

### ZK circuit (arithmetic circuit)
**Meaning:** A program expressed as a system of polynomial constraints over a finite field, the form proof systems can prove. Writing one means encoding every check as constraints; a missing constraint lets a prover create a valid proof for a wrong result.
**Usage:** "The bug was an underconstrained circuit; nothing forced the output bit to be 0 or 1."
**Related:** zero-knowledge proof (ZKP, ZK proof), Circom, prover and verifier (ZK prover, verifier), zk-SNARK
**Plain:** A ZK circuit is a calculation rewritten as a set of math equations that a zero-knowledge proof can check. Forgetting one rule can let someone prove something false.
**Simple:** Like a checklist an inspector follows: any check left off the list is something a cheater can get away with.

### zk-SNARK (Succinct Non-interactive Argument of Knowledge)
**Meaning:** A zero-knowledge proof system producing small proofs that verify quickly and need no back-and-forth between prover and verifier. Many widely deployed ones rely on elliptic-curve pairings and a trusted setup, and they are used in ZK rollups and privacy protocols.
**Usage:** "A SNARK proof is a few hundred bytes, so verifying it on-chain is cheap."
**Related:** zk-STARK, trusted setup (setup ceremony), Groth16 and PLONK (SNARK proving systems), zero-knowledge proof (ZKP, ZK proof)
**Plain:** A zk-SNARK is a type of zero-knowledge proof that is tiny and very fast to check, while revealing nothing beyond the fact that a claim is true.
**Simple:** Like a short receipt that proves you paid, without showing your bank details or the shop's full ledger.

### zk-STARK (Scalable Transparent Argument of Knowledge)
**Meaning:** A proof system built on hash functions and polynomial commitments over error-correcting codes (FRI), needing no trusted setup and believed to resist quantum attacks. Proofs are larger than SNARKs but proving scales well for large computations.
**Usage:** "STARK proofs are bigger, so we wrap them in a SNARK before posting to L1."
**Related:** zk-SNARK, trusted setup (setup ceremony), zkVM (zero-knowledge virtual machine), ZK-Rollup
**Plain:** A zk-STARK is a type of zero-knowledge proof that needs no secret setup ceremony and relies on simple hashing. Its proofs are bigger but handle huge calculations well.
**Simple:** Like a longer but self-checking receipt that anyone can verify without trusting whoever printed the forms.

### zkEVM (zero-knowledge EVM)
**Meaning:** A system that executes Ethereum Virtual Machine transactions and generates zero-knowledge proofs that the execution was correct, used by ZK rollups and for proving Ethereum blocks. Variants trade off exact Ethereum equivalence against proving speed.
**Usage:** "Because it's a zkEVM, our Solidity contracts deploy unchanged, but a few precompiles cost more."
**Related:** ZK-Rollup, EVM (Ethereum Virtual Machine), zkVM (zero-knowledge virtual machine), prover and verifier (ZK prover, verifier)
**Plain:** A zkEVM runs Ethereum-style programs and also produces a mathematical proof that it ran them correctly, so others can trust the results without rerunning them.
**Simple:** Like a calculator that prints a tamper-proof certificate with every answer, so nobody needs to redo the sums.

### Circom
**Meaning:** A domain-specific language and compiler for writing arithmetic circuits for zero-knowledge proofs, outputting R1CS constraints and a witness generator, typically used with snarkjs and Groth16 or PLONK. Its signal assignment operators make underconstrained bugs easy to introduce.
**Usage:** "In Circom, use <== not <-- unless you add the constraint yourself."
**Related:** ZK circuit (arithmetic circuit), zk-SNARK, Groth16 and PLONK (SNARK proving systems), prover and verifier (ZK prover, verifier)
**Plain:** Circom is a programming language for writing the math rule sets, called circuits, that zero-knowledge proofs use to check a claim.
**Simple:** Like a special form-design tool for building the checklist an inspector will use.

### ZK coprocessor
**Meaning:** An off-chain service that performs heavy computation, often over historical blockchain data, and returns the result with a zero-knowledge proof that a smart contract verifies, extending what contracts can compute without paying for it on-chain.
**Usage:** "Instead of storing every past balance, use a ZK coprocessor to prove the 30-day average."
**Related:** zkVM (zero-knowledge virtual machine), prover and verifier (ZK prover, verifier), Oracle, smart contract
**Plain:** A ZK coprocessor does big calculations away from the blockchain and sends back the answer with a proof, so a smart contract can trust it cheaply.
**Simple:** Like hiring an accountant who returns the totals with a certified stamp, so you don't redo the books yourself.

### Groth16 and PLONK (SNARK proving systems)
**Meaning:** Two widely used zk-SNARK constructions. Groth16 has very small proofs and cheap verification but needs a trusted setup for each circuit; PLONK uses one universal, updatable setup for all circuits with somewhat larger proofs, and many variants build on it.
**Usage:** "We picked Groth16 for the cheapest on-chain verify, but every circuit change means a new ceremony."
**Related:** zk-SNARK, trusted setup (setup ceremony), Circom, ZK circuit (arithmetic circuit)
**Plain:** Groth16 and PLONK are two popular recipes for making small zero-knowledge proofs. Groth16 is the most compact; PLONK is more flexible when the rules change.
**Simple:** Like two lock makers: one makes the smallest key but needs a new mould per lock, the other uses one mould for every lock.

### zkVM (zero-knowledge virtual machine)
**Meaning:** A virtual machine, often implementing a standard instruction set like RISC-V, that proves the correct execution of ordinary programs written in languages such as Rust, so developers get proofs without hand-writing circuits. Examples include RISC Zero and SP1.
**Usage:** "We wrote the verification logic in plain Rust and run it in a zkVM to get a proof."
**Related:** zkEVM (zero-knowledge EVM), ZK circuit (arithmetic circuit), zk-STARK, ZK coprocessor
**Plain:** A zkVM runs normal computer programs and produces a proof that they ran correctly, so programmers don't have to write special math rules by hand.
**Simple:** Like a notary who watches you follow any recipe and then certifies the cake was made exactly that way.

### Noir (ZK language)
**Meaning:** A Rust-like open-source language from Aztec for writing zero-knowledge programs. It hides much of the circuit detail and can work with different proving back ends, but developers must still constrain values correctly.
**Usage:** "Write the age check in Noir and generate a Solidity verifier for the contract."
**Related:** Circom, ZK circuit, zero-knowledge proof, under-constrained circuit
**Plain:** A programming language for proving something is true without showing the private details.
**Simple:** Writing the rules for a guessing game where the referee never sees the answer.

### R1CS (Rank-1 Constraint System)
**Meaning:** A way to express a computation as a list of multiplication constraints over a finite field, used by proof systems such as Groth16. The number of constraints largely determines proving time.
**Usage:** "The hash alone adds 25,000 R1CS constraints, so switch to a circuit-friendly one."
**Related:** ZK circuit, Groth16 and PLONK, Poseidon hash, Circom
**Plain:** A calculation is rewritten as many small multiplication checks. More checks take longer to prove.
**Simple:** Turning "the bill is correct" into a checklist with one tiny sum per line.

### witness (ZK witness)
**Meaning:** All the values that satisfy a zero-knowledge circuit, including private inputs and intermediate results. The prover needs it to create the proof, and the proof is meant to keep its private parts hidden.
**Usage:** "Witness generation fails because the private input doesn't match the public hash."
**Related:** ZK circuit, prover and verifier, zero-knowledge proof
**Plain:** The secret values that make a proof work. The person checking the proof never sees them.
**Simple:** Your full working on scrap paper, kept in your pocket while you hand in a certified answer.

### nullifier
**Meaning:** A unique value published when a private note or credential is used, so it cannot be used twice, without revealing which one it was. A circuit must derive it deterministically, or double spending becomes possible.
**Usage:** "Store each nullifier and reject the vote if we've already seen it."
**Related:** zero-knowledge proof, double spend, commitment scheme, privacy coin
**Plain:** A used-up mark that stops something secret from being used twice without showing whose it was.
**Simple:** A cloakroom ticket stub dropped into a box: used once, but with no name on it.

### commitment scheme (cryptographic commitment)
**Meaning:** A method for fixing a value now without revealing it and proving later what it was. It must hide the value and bind the sender to it; hashing a guessable value without randomness fails to hide it.
**Usage:** "Collect a salted commitment for each bid, then open them all after the deadline."
**Related:** KZG commitment, nullifier, salt, front-running
**Plain:** You lock in an answer now and show it later. Nobody can peek early, and you cannot change it.
**Simple:** Sealing your guess in an envelope on the table before the quiz answer is read out.

### Fiat-Shamir transform (Fiat-Shamir heuristic)
**Meaning:** A technique that makes an interactive proof non-interactive by deriving the verifier's random challenges from a hash of the transcript. Leaving any public value out of that hash can allow forged proofs.
**Usage:** "The audit flagged our Fiat-Shamir transcript because it didn't include the public inputs."
**Related:** zk-SNARK, prover and verifier, Keccak256
**Plain:** A hash replaces the questions a checker would ask, so the proof can be sent in one message.
**Simple:** An exam whose questions are generated from your own notes, so no examiner needs to be present.

### Poseidon hash (ZK-friendly hash)
**Meaning:** A hash function designed for finite-field arithmetic, which needs far fewer constraints inside zero-knowledge circuits than SHA-256 or Keccak. Outside circuits it is usually slower, and parameters must match exactly between implementations.
**Usage:** "The roots differ because the contract and the circuit use different Poseidon parameters."
**Related:** R1CS, Keccak256, Merkle tree, ZK circuit
**Plain:** A fingerprint function made to be cheap to prove in private proofs.
**Simple:** Shoes made for ice: superb on the rink, clumsy on the pavement.

### under-constrained circuit (missing constraint bug)
**Meaning:** A zero-knowledge circuit that fails to enforce every required relationship, so a dishonest prover can produce valid proofs of false statements. Normal tests often pass, because honest inputs still give correct results.
**Usage:** "The value is assigned but never constrained, that's an under-constrained circuit."
**Related:** ZK circuit, Circom, witness, formal verification
**Plain:** The rules of a proof have a gap, so someone can prove something untrue.
**Simple:** A form that asks for your age but never says it must match your passport.

### recursive proof and proof aggregation (proof recursion, folding)
**Meaning:** Techniques for combining many proofs into one, for example by proving that other proofs were verified. Folding schemes such as Nova merge the statements first and prove at the end. They lower on-chain verification cost per item.
**Usage:** "Aggregate the 200 batch proofs into one recursive proof before posting it to L1."
**Related:** zk-SNARK, ZK-Rollup, zkVM, recursive scaling
**Plain:** Many proofs are combined into one small proof that covers them all.
**Simple:** A supervisor signing one sheet that says every inspector's report was checked.
