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

### completeness, soundness and zero-knowledge
**Meaning:** The three properties expected of a zero-knowledge proof system: honest proofs of true statements are accepted, false statements are rejected except with negligible probability, and the proof reveals nothing beyond the statement's truth.
**Usage:** "A missing constraint breaks soundness, completeness tests will still pass."
**Related:** zero-knowledge proof (ZKP, ZK proof), prover and verifier (ZK prover, ZK verifier), under-constrained circuit (missing constraint bug)
**Plain:** A good secret-keeping proof convinces when you're right, fails when you're wrong and gives away nothing else.
**Simple:** A lock puzzle: the real key holder can always open it, a faker can't, and watchers never see the key's shape.

### constraint (circuit constraint)
**Meaning:** An equation over circuit values that every valid proof must satisfy. The constraints define what is being proven, their number drives proving cost, and a missing one lets a cheating prover pass.
**Usage:** "You assigned the inverse but never added a constraint for it."
**Related:** R1CS (Rank-1 Constraint System), witness (ZK witness), under-constrained circuit (missing constraint bug), ZK circuit (arithmetic circuit)
**Plain:** It is a rule the hidden numbers must obey. Anything without a rule can be faked.
**Simple:** In a number puzzle, each row must add to a stated total. Drop one rule and wrong answers slip through.

### public input and private input
**Meaning:** Public inputs are values both prover and verifier see, such as a state root, while private inputs are known only to the prover and stay hidden by the proof. A circuit declares which is which.
**Usage:** "Make the recipient a public input, otherwise the proof can be reused for another address."
**Related:** witness (ZK witness), verifier contract (on-chain verifier), ZK circuit (arithmetic circuit), nullifier
**Plain:** Some facts in a proof are shown to everyone, others are used but kept secret.
**Simple:** You prove you know the code to a safe: which safe is public, the digits stay private.

### verifier contract (on-chain verifier)
**Meaning:** A smart contract that checks a zero-knowledge proof against a verification key and public inputs, returning whether it is valid. It is often generated by proving tools, and the calling contract must still check what the inputs mean.
**Usage:** "The verifier contract passes, but nobody checks that the root in the public inputs is ours."
**Related:** proving key and verification key, public input and private input, precompile (precompiled contract), Groth16 and PLONK (SNARK proving systems)
**Plain:** A program on the blockchain that checks a mathematical proof without redoing the whole calculation.
**Simple:** A ticket scanner confirms a code is genuine, but staff still need to check it's for tonight's show.

### proving key and verification key
**Meaning:** Data produced by setting up a proof system for a circuit. The prover uses the larger proving key to create proofs, the verifier uses the small verification key to check them, and changing the circuit requires new ones.
**Usage:** "You changed the circuit but deployed the old verification key."
**Related:** trusted setup (setup ceremony), verifier contract (on-chain verifier), snarkjs, Groth16 and PLONK (SNARK proving systems)
**Plain:** One file helps make proofs and a smaller one helps check them. They must match the same program.
**Simple:** A mold for casting medals and a small gauge for testing them. Redesign the medal and you need both again.

### finite field (prime field)
**Meaning:** A set of numbers, here usually integers modulo a large prime, where addition, multiplication and division by nonzero values always stay inside the set. Circuits compute in it, so values wrap around.
**Usage:** "That comparison overflows the field, range check both values first."
**Related:** BN254 and BLS12-381, constraint (circuit constraint), range proof (Bulletproofs), polynomial commitment
**Plain:** A number system that loops back to zero after a very large limit.
**Simple:** A clock face: five hours after ten is three, because the numbers wrap around.

### elliptic curve pairing (pairing)
**Meaning:** A special map taking a point from each of two elliptic curve groups to a value in a third, where multiplying an input by a number changes the output in a matching way. It lets verifiers check hidden equations, as in Groth16, KZG commitments and BLS signatures.
**Usage:** "Most of the verification gas is the pairing check."
**Related:** BN254 and BLS12-381, Groth16 and PLONK (SNARK proving systems), KZG commitment (Kate-Zaverucha-Goldberg), BLS signature aggregation (Boneh-Lynn-Shacham)
**Plain:** A mathematical tool that lets someone check a relationship between secret numbers without seeing them.
**Simple:** Comparing two sealed bags on a special scale tells you they match in the expected way, without opening them.

### BN254 and BLS12-381
**Meaning:** Two pairing-friendly elliptic curves. BN254, also called alt_bn128, has long had Ethereum precompiles and cheap proof checks but a lower security margin, while BLS12-381 is stronger and used for Ethereum consensus signatures and blob commitments.
**Usage:** "The circuit targets BN254 so on-chain verification stays cheap."
**Related:** elliptic curve pairing (pairing), finite field (prime field), precompile (precompiled contract), BLS signature aggregation (Boneh-Lynn-Shacham)
**Plain:** Two standard mathematical curves used to build proofs and signatures. One is cheaper, the other safer.
**Simple:** Two lock models: a light one that's quick to use and a heavier one that's harder to pick.

### polynomial commitment
**Meaning:** A short cryptographic promise to a polynomial that later lets the committer prove its value at chosen points without revealing it all. It is a core building block of modern proof systems, with KZG and FRI-based schemes as examples.
**Usage:** "Swapping the polynomial commitment from KZG to FRI drops the trusted setup but grows the proofs."
**Related:** KZG commitment (Kate-Zaverucha-Goldberg), FRI (Fast Reed-Solomon IOP), commitment scheme (cryptographic commitment), Groth16 and PLONK (SNARK proving systems)
**Plain:** You lock in a whole mathematical curve with a tiny fingerprint and can later prove single points on it.
**Simple:** Seal a long table of values, then show any one entry with proof it was there from the start.

### FRI (Fast Reed-Solomon IOP)
**Meaning:** A protocol that checks with few queries that committed data is close to a low-degree polynomial, by repeatedly folding it. It relies on hashes rather than trusted setup and underpins STARKs.
**Usage:** "Raising the FRI query count buys security at the cost of proof size."
**Related:** zk-STARK (Scalable Transparent Argument of Knowledge), polynomial commitment, Merkle proof, recursive proof and proof aggregation (proof recursion, folding)
**Plain:** A way to check that a huge set of numbers follows a smooth pattern by sampling only a few of them.
**Simple:** Folding a long patterned ribbon in half again and again, then spot-checking a few places on the small bundle.

### lookup argument (lookup table)
**Meaning:** A proof technique showing that certain circuit values appear in a precomputed table, instead of expressing the check as many arithmetic constraints. It greatly speeds up range checks and bit operations.
**Usage:** "Replace the bit decomposition with a lookup, the constraint count drops a lot."
**Related:** constraint (circuit constraint), Halo2, range proof (Bulletproofs), ZK circuit (arithmetic circuit)
**Plain:** Rather than calculating something step by step, the proof shows the answer is listed in a ready-made table.
**Simple:** Using a printed times table instead of adding seven over and over.

### Halo2
**Meaning:** A Rust proving library based on PLONK-style arithmetization with custom gates and lookups, developed for Zcash. Variants use either an inner product argument with no trusted setup or KZG with a universal one, so individual circuits don't need their own ceremony.
**Usage:** "Our Halo2 circuit uses the KZG backend so it verifies on Ethereum."
**Related:** Groth16 and PLONK (SNARK proving systems), lookup argument (lookup table), polynomial commitment, trusted setup (setup ceremony)
**Plain:** A toolkit programmers use to build privacy proofs without a fresh secret ceremony for every program.
**Simple:** One set of tools reused for many projects, instead of forging new tools each time.

### snarkjs
**Meaning:** A JavaScript library and command line tool for running trusted setups, creating and verifying SNARK proofs such as Groth16 and PLONK, and exporting a Solidity verifier. It is commonly paired with Circom and runs in browsers.
**Usage:** "Export the verifier with snarkjs after you finalize the zkey."
**Related:** Circom, proving key and verification key, powers of tau, verifier contract (on-chain verifier)
**Plain:** A free toolbox, written for the web's main programming language, that makes and checks privacy proofs.
**Simple:** A kit that builds the proof, checks it and prints the checker to put on the blockchain.

### SP1 and RISC Zero
**Meaning:** Two zkVMs that execute programs compiled to RISC-V, commonly written in Rust, and produce proofs that they ran correctly. Developers write ordinary code instead of hand-built circuits, paying more proving compute.
**Usage:** "Prototype it in SP1 or RISC Zero before anyone writes a custom circuit."
**Related:** zkVM (zero-knowledge virtual machine), ZK coprocessor, ZK proving cost (proof generation time), verifier contract (on-chain verifier)
**Plain:** Tools that let programmers prove a normal program ran correctly, without deep math skills.
**Simple:** A sealed recorder that runs your usual recipe and prints a certificate that every step was followed.

### powers of tau
**Meaning:** The circuit-independent first phase of a trusted setup, where participants successively mix secret randomness into a list of curve points. The result can be reused, and it is safe if at least one participant discarded their secret.
**Usage:** "Download a public powers of tau file big enough for our constraint count."
**Related:** trusted setup (setup ceremony), toxic waste, proving key and verification key, snarkjs
**Plain:** A shared preparation ritual where many people add secret randomness. One honest person is enough to keep it safe.
**Simple:** Many people each stir a secret spice into one pot. Nobody can rebuild the mix if just one forgets their spice for good.

### toxic waste
**Meaning:** The secret randomness created during a trusted setup that must be destroyed. Anyone who reconstructs it could forge proofs that verify, which is why ceremonies use many independent contributors.
**Usage:** "If someone kept the toxic waste, they could mint from the shielded pool unnoticed."
**Related:** trusted setup (setup ceremony), powers of tau, completeness, soundness and zero-knowledge
**Plain:** Leftover secret numbers that would let someone fake proofs, so they must be thrown away.
**Simple:** The master mold used to make official seals: unless it is smashed afterwards, someone could stamp fakes.

### range proof (Bulletproofs)
**Meaning:** A proof that a hidden number lies in a given interval, for example that an encrypted amount is not negative. Bulletproofs give short range proofs without a trusted setup.
**Usage:** "Without the range proof, someone could send a negative amount and create money."
**Related:** shielded transaction (shielded pool), commitment scheme (cryptographic commitment), finite field (prime field), zero-knowledge proof (ZKP, ZK proof)
**Plain:** It shows a secret number is within allowed limits without saying what the number is.
**Simple:** A height bar at a ride shows you're tall enough without anyone writing down your exact height.

### zk identity (proof of personhood)
**Meaning:** Using zero-knowledge proofs to show a fact such as being a unique human or above an age limit without revealing who you are. The trust still rests on whoever issued or checked the underlying credential.
**Usage:** "Gate the claim with zk identity so one person can't take a thousand shares."
**Related:** Sybil attack, nullifier, zero-knowledge proof (ZKP, ZK proof), Soulbound Token (SBT / ERC-5192)
**Plain:** Proving something about yourself, such as being an adult, without handing over your name or ID.
**Simple:** A wristband at a festival shows you're over 18 without showing your birth date or name.

### shielded transaction (shielded pool)
**Meaning:** A transfer whose sender, receiver or amount is hidden on chain, with a zero-knowledge proof showing it is valid. Funds sit in a shared pool, and privacy grows with the number of users.
**Usage:** "Moving out of the shielded pool right away with the same amount undoes most of the privacy."
**Related:** nullifier, privacy coin (Monero, Zcash), range proof (Bulletproofs), stealth address
**Plain:** A payment where outsiders can tell it follows the rules but can't see who paid whom.
**Simple:** Notes go into a shared box and come out to others, with an inspector confirming nothing was created.

### fully homomorphic encryption (FHE)
**Meaning:** Encryption that allows arbitrary computation on ciphertexts, giving an encrypted result only key holders can read. Confidential contract designs use it for hidden balances or bids, at high computing cost and with shared decryption keys to manage.
**Usage:** "FHE could hide the bids during the auction, but who holds the decryption shares?"
**Related:** threshold encryption / encrypted mempool, zero-knowledge proof (ZKP, ZK proof), trusted execution environment (TEE, SGX), MPC wallet (multi-party computation)
**Plain:** FHE means doing calculations on locked data without ever unlocking it.
**Simple:** Assembling a model inside a sealed box with built-in gloves: you work on it without ever seeing it.

### GPU proving (proof acceleration)
**Meaning:** Running the heavy parts of proof generation, such as multi-scalar multiplication and number theoretic transforms, on graphics cards. It cuts proving time and cost, though memory limits often force splitting large proofs.
**Usage:** "With GPU proving the batch proof takes minutes instead of most of an hour."
**Related:** ZK proving cost (proof generation time), prover and verifier (ZK prover, ZK verifier), GPU mining, recursive proof and proof aggregation (proof recursion, folding)
**Plain:** A GPU is a graphics chip that does many simple sums at once, which makes creating proofs much faster.
**Simple:** A hundred people each addressing envelopes finish a mailing far sooner than one very fast writer.
