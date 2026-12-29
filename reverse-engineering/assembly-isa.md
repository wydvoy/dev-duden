# Assembly & ISA Basics

Terms for CPU architectures, registers and assembly code basics.

### ARM / AArch64 (ARM64)
**Meaning:** A family of load-store RISC instruction set architectures; AArch64 is the 64-bit state with 31 general-purpose registers X0-X30, fixed 32-bit instructions and a link register for returns. It powers phones, Apple Silicon and most embedded devices.
**Usage:** "The iOS binary is AArch64 only, so you'll be reading BL and LDR, not CALL and MOV."
**Related:** x86 / x86-64, assembly language, CPU registers, calling convention
**Plain:** A family of processor designs used in most phones, many laptops and small devices, each with its own set of basic machine instructions.
**Simple:** Like a language spoken in most phones: programs must be written or translated into it to run there.

### conditional jump (conditional branch, jcc)
**Meaning:** A machine instruction that transfers control only if a condition holds, typically based on flags set by a previous compare, such as jz, jne or jg on x86 and b.eq or cbz on ARM. Patching one is a classic way to change program logic.
**Usage:** "The license check ends in a jne; flip it to je and the trial message disappears."
**Related:** flags register, patching a conditional branch (force branch), cmp instruction, control flow graph
**Plain:** A processor instruction that jumps to another place in the program only if a certain condition is true; otherwise it carries on.
**Simple:** A road sign: "If the bridge is closed, turn left; otherwise continue straight."

### CPU registers (general-purpose registers)
**Meaning:** A small set of very fast storage slots inside the processor, such as RAX-R15 on x86-64 or X0-X30 on AArch64. Calling conventions assign them roles like arguments, return values and stack pointer, which is key to reading disassembly.
**Usage:** "On x64 Windows the first argument is in RCX, so check that register at the breakpoint."
**Related:** calling convention, stack pointer, instruction pointer, register dump
**Plain:** A handful of tiny, super-fast storage spots inside the processor where it holds the values it is working on right now.
**Simple:** Like the few items you hold in your hands while cooking, versus everything stored in the cupboard.

### flags register (EFLAGS / RFLAGS, NZCV)
**Meaning:** A processor register of status bits, such as zero, carry, sign and overflow, set by arithmetic and compare instructions and read by conditional jumps. It is EFLAGS/RFLAGS on x86 and the NZCV flags of PSTATE on ARM.
**Usage:** "The cmp sets the zero flag, so the jz right after it is the actual check."
**Related:** conditional jump, CPU registers, trap flag (TF), two's complement
**Plain:** A set of tiny on/off markers inside the processor that record facts about the last calculation, like whether the result was zero.
**Simple:** Like the warning lights on a dashboard that the next decision checks: low fuel means stop at the station.

### instruction pointer (program counter, RIP / PC)
**Meaning:** The register holding the address of the next instruction to execute, named RIP on x86-64 and PC on ARM. Controlling it is the goal of most memory-corruption exploits, and debuggers show it as the current location.
**Usage:** "The crash dump shows RIP pointing into the heap, so something overwrote a function pointer."
**Related:** CPU registers, stack pointer, return address, control-flow hijacking
**Plain:** A marker inside the processor that holds where in the program the next step is, so it knows what to run next.
**Simple:** Like your finger tracking the current line in a recipe as you cook.

### stack pointer (RSP / SP)
**Meaning:** The register that points to the current top of the call stack, named RSP on x86-64 and SP on ARM. Functions move it to reserve and release space for locals, and on x86 push, pop, call and return also adjust it.
**Usage:** "The function subtracts 0x48 from RSP, so that's the size of its local frame."
**Related:** call stack, stack frame, CPU registers, stack alignment (stack pointer alignment)
**Plain:** A marker inside the processor that points to the top of a pile of temporary working data the program keeps.
**Simple:** Like a bookmark on the top plate of a stack: add a plate, it moves up; take one, it moves down.

### two's complement
**Meaning:** The standard binary encoding for signed integers, where a negative number is formed by inverting the bits of its absolute value and adding one. The same hardware adds signed and unsigned numbers, so 0xFFFFFFFF reads as -1 when signed.
**Usage:** "That constant 0xFFFFFFF6 is just -10 in two's complement."
**Related:** integer overflow, signed integer, flags register, bitwise operation
**Plain:** The usual way computers store negative whole numbers in binary, so the same circuits can do math on both positive and negative numbers.
**Simple:** A car odometer rolling back from 0000 shows 9999: that's how -1 looks to the computer.

### x86 / x86-64 (AMD64, x64)
**Meaning:** The CISC instruction set family from Intel and AMD; x86-64 is its 64-bit extension with 16 general-purpose registers and variable-length instructions. It dominates desktops and servers and is the most common reverse-engineering target.
**Usage:** "The sample has both x86 and x86-64 builds; start with the 64-bit one."
**Related:** ARM / AArch64, assembly language, CPU registers, calling convention
**Plain:** The family of processor designs used in most Windows and many Linux PCs and servers, with their own set of machine instructions.
**Simple:** Like the most common plug type in an area: most desktop and server software is built to fit it.

### immediate operand (immediate value)
**Meaning:** A constant value encoded directly inside a machine instruction, such as the 5 in `add eax, 5`, rather than read from a register or memory. Instruction sets limit immediate sizes, so large constants may be built from several instructions or loaded from memory.
**Usage:** "The key is a 32-bit immediate in the XOR, so it is visible right in the disassembly."
**Related:** addressing mode, instruction encoding, constant recovery (immediate recovery), opcode
**Plain:** A fixed number written directly into a computer instruction itself, rather than fetched from somewhere else.
**Simple:** Like a recipe step saying 'add 2 eggs' instead of 'add the number of eggs written on the fridge'.

### Intel vs AT&T syntax
**Meaning:** The two common text notations for x86 assembly. Intel syntax lists the destination first with plain register names, while AT&T syntax, used by GNU tools by default, puts the source first and adds % to registers, $ to immediates and size suffixes.
**Usage:** "objdump defaults to AT&T syntax; pass -M intel if you want it to match IDA."
**Related:** x86 / x86-64 (AMD64, x64), disassembler, assembler, immediate operand
**Plain:** Two different ways of writing the same low-level instructions for Intel-style chips. They put things in opposite order and use different symbols.
**Simple:** Like writing dates as day-month or month-day: the same date, but easy to misread if you assume the wrong style.

### LEA (load effective address)
**Meaning:** An x86 instruction that computes an address from base, index, scale and displacement and stores the result in a register without accessing memory. Compilers also use it for fast arithmetic, such as multiplying by 3 or adding two registers plus a constant.
**Usage:** "That LEA is not a pointer, the compiler is just computing x*5 in one instruction."
**Related:** addressing mode, x86 / x86-64 (AMD64, x64), ModR/M and SIB bytes, instruction encoding
**Plain:** An instruction on Intel-style chips that calculates a memory location without actually visiting it. Compilers often reuse it as a quick calculator.
**Simple:** Like working out a house's address from street and number without walking there, then using that sum for other maths too.

### MIPS (MIPS architecture)
**Meaning:** A classic load/store RISC instruction set architecture with fixed 32-bit instructions, widely used in routers, embedded devices and consoles such as the PlayStation and Nintendo 64. Reverse engineers must watch for its branch delay slots and register conventions.
**Usage:** "Remember the branch delay slot, the instruction after the MIPS jump still executes."
**Related:** branch delay slot, RISC-V, instruction set architecture (ISA), m2c (mips_to_c)
**Plain:** A family of simple processor instruction sets used in many routers, gadgets and older game consoles.
**Simple:** Like a small set of standard Lego bricks: simple pieces, but you can build almost anything with enough of them.

### ARM/Thumb interworking
**Meaning:** The mechanism on 32-bit ARM for switching between the ARM and Thumb instruction sets, where branch instructions such as BX and BLX use the lowest bit of the target address to select the mode. Disassemblers that guess the mode wrongly produce garbage.
**Usage:** "The function pointer ends in 1, so it is Thumb code; set the mode in the disassembler before analysing."
**Related:** Thumb / Thumb-2 instruction set, ARM architecture (Arm, AArch64, AArch32), disassembler, instruction encoding
**Plain:** Older ARM chips can run two styles of instructions, a full-size one and a compact one. Programs switch between them using a hidden marker in jump addresses.
**Simple:** Like a bilingual speaker switching language mid-conversation; a listener who misses the switch hears nonsense.

### instruction prefix (x86 prefix)
**Meaning:** One or more bytes placed before an x86 opcode that modify the instruction, such as LOCK for atomicity, REP for string repetition, operand-size overrides, REX for 64-bit registers, and VEX or EVEX for vector instructions. Decoders must parse them first.
**Usage:** "That LOCK prefix makes the increment atomic, so this is a reference count."
**Related:** instruction encoding, ModR/M and SIB bytes, x86 / x86-64 (AMD64, x64), opcode
**Plain:** Extra bytes at the start of an Intel-style instruction that change how it behaves, such as making it work on bigger numbers or safely across processor cores.
**Simple:** Like the word 'urgent' stamped on an envelope: same letter, but handled differently.

### ModR/M and SIB bytes
**Meaning:** Bytes in x86 instruction encoding that follow the opcode: ModR/M selects register or memory operands and addressing form, and the optional SIB (scale-index-base) byte describes complex memory addresses like base plus index times scale. Disassemblers decode them to recover operands.
**Usage:** "The ModR/M byte says memory operand, so read the SIB byte for the base and index registers."
**Related:** instruction encoding, addressing mode, instruction prefix, LEA (load effective address)
**Plain:** Small parts of an Intel-style machine instruction that say which registers or memory locations it works on, and how to calculate those memory locations.
**Simple:** Like the address lines on an envelope that say exactly which building, floor and flat the letter goes to.

### segment registers in x64 (FS and GS)
**Meaning:** On x86-64 only FS and GS still have a useful base address, and systems use them for per-thread or per-CPU data. 64-bit Windows reaches the TEB through GS, and Linux user programs use FS for thread-local storage and the stack canary.
**Usage:** "That fs:[28h] read at the start is just the stack canary."
**Related:** TEB, PEB walking, swapgs, security cookie
**Plain:** Two special processor registers that point to the private data of the current thread.
**Simple:** The words "my locker": everyone says the same thing, but each person ends up at a different door.

### XMM and YMM registers (SSE and AVX registers)
**Meaning:** Wide x86 registers of 128 and 256 bits, extended to 512 bits as ZMM. On x64 they hold floating-point values, vectors and fast memory copies, so ordinary float code uses them even without real vector work.
**Usage:** "The float argument is in XMM1, not in RDX."
**Related:** SIMD, CPU registers, x64 calling convention, NEON
**Plain:** Extra-wide storage places in the processor for decimal numbers and for handling many values at once.
**Simple:** A baking tray that takes eight rolls at a time instead of one.

### zeroing idiom (xor eax, eax)
**Meaning:** Clearing a register by XORing it with itself. The encoding is shorter than moving zero, CPUs recognise it as independent of the old value, and on x64 the 32-bit form clears the upper half too. It changes the flags, which a move does not.
**Usage:** "The xor eax, eax before ret just means the function returns zero."
**Related:** flags register, CPU registers, test instruction, compiler fingerprinting
**Plain:** The usual short way in machine code to set a storage place to zero.
**Simple:** Wiping a whiteboard instead of writing a zero on it.

### test instruction (TEST vs CMP)
**Meaning:** TEST does a bitwise AND and CMP a subtraction, and both keep only the flags. The pattern test eax, eax followed by a conditional jump checks for zero, and compilers use it after most calls that return a pointer or status.
**Usage:** "The test eax, eax and jz after the call is the null check."
**Related:** flags register, conditional jump, zeroing idiom, patching a conditional branch
**Plain:** Two machine commands that compare values without changing them. The next step depends on the result.
**Simple:** Weighing a parcel to see whether it is empty, without opening it.

### conditional move (CMOV)
**Meaning:** An x86 instruction that copies a value only if a flag condition is true. Compilers use it for small if-else choices to avoid a jump, so in disassembly a decision can appear without any branch in the graph.
**Usage:** "There's no branch here, the clamp is done with two cmov instructions."
**Related:** conditional jump, flags register, control-flow graph, basic block
**Plain:** A choice between two values made in one step, without jumping to other code.
**Simple:** Holding both umbrella and sunglasses and simply using one, instead of walking home to fetch it.

### string instructions (REP MOVSB, REP STOSD, REPNE SCASB)
**Meaning:** x86 instructions that copy, fill, compare or search memory, repeated by a prefix with the count in RCX. In disassembly they usually stand for inlined memcpy, memset or strlen.
**Usage:** "REP STOSQ with zero in RAX, that's just a memset over the struct."
**Related:** instruction prefix, CPU registers, flags register, library identification
**Plain:** Single machine commands that copy or fill whole blocks of memory.
**Simple:** Telling someone to stamp the next 200 envelopes, not giving the order 200 times.

### INT3 and UD2 (0xCC and trap instructions)
**Meaning:** INT3 is the one-byte x86 breakpoint instruction, 0xCC, which debuggers insert and some compilers use as padding between functions. UD2 raises an invalid opcode error on purpose, and compilers place it where code should never arrive.
**Usage:** "Those CC bytes are padding between functions, not breakpoints."
**Related:** software breakpoint, compiler padding, VEH, NOP
**Plain:** Two machine commands that stop a program on purpose, one for debugging and one for impossible situations.
**Simple:** A speed bump and a brick wall: one makes you pause, the other says you went wrong.

### ENDBR64 (CET, Intel IBT)
**Meaning:** An instruction that marks valid targets of indirect jumps and calls for Intel's indirect branch tracking. When that is active, jumping elsewhere raises an error. It does nothing otherwise, and shows up at the start of many functions in current Linux builds.
**Usage:** "Your signature fails on the new build because every function now starts with endbr64."
**Related:** function prologue, JOP, CFG, kernel-mode shadow stacks
**Plain:** A marker at the start of a function that says: jumping here is allowed.
**Simple:** A painted helipad: landing is only permitted on the H.

### bit rotation (ROL, ROR)
**Meaning:** Shifting bits so that those pushed out on one side return on the other. High-level languages often write it as two shifts and an OR, so rotates in disassembly are a strong hint for hashing, checksums or encryption.
**Usage:** "Lots of ror 13 and adds, looks like an API hashing loop."
**Related:** API hashing, crypto identification, CRC, flags register
**Plain:** Moving a row of bits sideways, with those that fall off coming back on the other side.
**Simple:** A sushi belt: a plate that leaves on the right comes round again on the left.

### PowerPC (PPC)
**Meaning:** A RISC processor family with fixed 32-bit instructions, a link register for return addresses and mostly big-endian use. Reversers meet it in the GameCube, Wii, Wii U, PlayStation 3 and Xbox 360, older Macs and network or car electronics.
**Usage:** "It's PowerPC, so the return address is in the link register, not on the stack yet."
**Related:** MIPS, endianness, CPU registers
**Plain:** A processor type used in many older game consoles and in some car and network devices.
**Simple:** A regional dialect many older consoles speak, which modern tools can still translate.

### 6502 and 65816 (MOS 6502, 65C816)
**Meaning:** The 8-bit 6502 family powered the NES, Commodore 64 and Apple II, and the 16-bit 65816 the SNES. For disassembly the 65816 is tricky, because instruction length depends on flags that switch register width.
**Usage:** "Half the SNES bank is garbage because the disassembler assumed 8-bit registers there."
**Related:** ROM hacking, linear sweep disassembly, instruction prefix
**Plain:** Small processors from classic consoles and home computers that hobbyists still study today.
**Simple:** A text where one hidden mark decides whether the next words are read singly or in pairs.
