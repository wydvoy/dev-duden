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

### assembly language (ASM)
**Meaning:** The human-readable form of a processor's machine instructions, which a disassembler produces from a binary. Reversers read it every day, especially where the decompiler guesses wrong, because it shows exactly what the program does.
**Usage:** "The decompiler output looks odd here, check the assembly to see what really happens."
**Related:** machine code (opcode bytes), instruction, instruction set architecture (ISA)
**Plain:** A readable way of writing the very small steps a computer's processor carries out. People use it to understand programs they have no source code for.
**Simple:** Like sheet music for a recording: it lets you read note by note what you would otherwise only hear.

### machine code (opcode bytes)
**Meaning:** The raw bytes in a binary that the processor executes, where the opcode bytes say which operation to perform and the following bytes give operands. Reversers read them to patch instructions, write search signatures and check the disassembler.
**Usage:** "Search for those opcode bytes to find the same function in the new version."
**Related:** assembly language (ASM), instruction encoding, NOP variants (multi-byte NOP)
**Plain:** The numbers that make up a program as the processor actually reads it.
**Simple:** A player piano's roll of punched holes: unreadable at a glance, but exactly what the machine plays.

### instruction
**Meaning:** One operation of the processor, such as copying a value, adding or jumping, shown by a disassembler as a mnemonic with operands. Following them one by one is how a reverser finds out what a function really does.
**Usage:** "The crash is on this instruction, it writes through a null pointer."
**Related:** assembly language (ASM), instruction encoding, instruction set architecture (ISA)
**Plain:** A single tiny step a computer's processor can carry out.
**Simple:** One line in a very detailed recipe, such as "move the flour to the bowl".

### instruction set architecture (ISA)
**Meaning:** The definition of a processor family's instructions, registers and encoding, such as x86-64, ARM64 or MIPS. Before analyzing a raw firmware image, a reverser has to identify it and select it in the disassembler, or the output is meaningless.
**Usage:** "Nothing disassembles properly, are we sure we picked the right instruction set architecture?"
**Related:** assembly language (ASM), instruction, RISC-V, Thumb mode
**Plain:** The language a particular kind of processor understands. A tool has to know which one to read a program correctly.
**Simple:** Reading a French letter with a German dictionary: you get words now and then, but no sense.

### RAX, RCX and friends (x64 register names)
**Meaning:** The names of the 64-bit general-purpose registers: RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP and R8 to R15. Smaller parts have their own names, such as EAX, AX and AL for the lower 32, 16 and 8 bits of RAX.
**Usage:** "It compares AL, not the whole of RAX, so only the lowest byte matters."
**Related:** CPU registers, return value register (RAX on x64, X0 on ARM64), System V AMD64 calling convention
**Plain:** The names of the small storage spots inside common PC processors. Parts of each spot have names of their own.
**Simple:** A ruler where the whole length has one name, and the first half and first quarter have their own names too.

### addressing mode
**Meaning:** The way an instruction specifies where its data is: a fixed value, a register, or memory at an address built from a base, an index, a scale and an offset. The form often reveals arrays, structure fields or global variables.
**Usage:** "That addressing mode with index times eight is an array of pointers."
**Related:** memory operand (dereference in assembly), offset, relative versus absolute address
**Plain:** The different ways a processor instruction can say where to find the value it needs.
**Simple:** "Here's the cake", "it's in the fridge" or "third shelf, second box" are three ways of saying where something is.

### memory operand (dereference in assembly)
**Meaning:** An operand written in square brackets, such as [rax+8], meaning the value stored at that address rather than the number in the register. It is how following a pointer appears in disassembly, with the LEA instruction as the exception that only computes the address.
**Usage:** "The brackets mean it reads the field at offset 8, not the pointer itself."
**Related:** addressing mode, MOV instruction, offset
**Plain:** Square brackets tell the processor to go to that location and use what's stored there.
**Simple:** "Locker 12" is a number. "What's in locker 12" means walking over and opening it.

### MOV instruction
**Meaning:** The most common x86 instruction, which copies a value from a register, constant or memory location into a register or memory. The source stays unchanged, and following these copies shows how data moves through a function.
**Usage:** "Follow the MOV instructions back and you'll see where that pointer came from."
**Related:** memory operand (dereference in assembly), MOVZX and MOVSX, CPU registers
**Plain:** The step where the processor copies a value from one place to another.
**Simple:** Copying a phone number from a note into your contacts. The note still has it afterwards.

### PUSH and POP
**Meaning:** Instructions that put a value on the stack and take the top value off again, adjusting the stack pointer. At the start and end of functions they usually save and restore registers, and in 32-bit code they often pass arguments.
**Usage:** "Those three PUSH instructions just save registers, the real code starts after them."
**Related:** call stack growth (stack grows down), callee-saved and caller-saved registers, CALL and RET
**Plain:** Putting a value on top of a temporary pile, and taking the top one back off.
**Simple:** A stack of plates: the last one you put on is the first one you take off.

### CALL and RET
**Meaning:** CALL saves the address of the next instruction on the stack and jumps to a function, and RET takes that address off the stack and continues there. Disassemblers use them to find function boundaries and build the call graph.
**Usage:** "There's no RET at the end, it jumps straight into the next function as a tail call."
**Related:** return address, link register (LR, X30), BL, BLR and RET
**Plain:** One step goes off to do a sub-task and remembers where it was. The other comes back to that spot.
**Simple:** Putting a finger on your page while you look up a footnote, then returning to your finger.

### CMP instruction
**Meaning:** Compares two values by subtracting them without storing the result, only setting the processor's flags. The conditional jump or other instruction that follows reads those flags, so the pair shows which condition the program tests.
**Usage:** "There's a CMP against 0x100 right before the jump, that's the size limit."
**Related:** zero flag (ZF), signed versus unsigned jump (JL and JB), SETcc
**Plain:** The step where the processor compares two values and notes the outcome for its next decision.
**Simple:** Checking your height against the ride's marker, then deciding whether to join the line.

### JMP instruction
**Meaning:** Transfers execution to another address unconditionally, either to a fixed target or through a register or memory value. Indirect forms often mean a switch table, a tail call or a jump into a library.
**Usage:** "That JMP through a table is the compiled switch statement."
**Related:** CALL and RET, CMP instruction, indirect call obfuscation
**Plain:** The step that tells the processor to continue somewhere else in the program.
**Simple:** A book that says "continue on page 80", with no condition and no expectation of coming back.

### ADD, SUB, INC and DEC
**Meaning:** Basic integer arithmetic: add, subtract, increase by one and decrease by one. They appear everywhere for counters, pointer stepping and stack space, and they set flags, although INC and DEC leave the carry flag unchanged.
**Usage:** "The SUB on RSP at the top just reserves room for local variables."
**Related:** carry flag and overflow flag (CF and OF), zero flag (ZF), CMP instruction
**Plain:** The processor's simplest math steps: plus, minus, one more and one less.
**Simple:** The clicker a doorkeeper presses to count one more guest in or one fewer.

### MUL, IMUL and DIV
**Meaning:** Multiplication and division instructions. MUL and DIV work unsigned and use RAX and RDX implicitly, IDIV is the signed division, and IMUL is signed and also has forms that name their own operands. Missing divisions are often replaced by multiplication tricks from the compiler.
**Usage:** "After DIV, the remainder is in RDX, that's the modulo the code uses."
**Related:** CDQ and CQO, CPU registers, carry flag and overflow flag (CF and OF)
**Plain:** The processor steps for times and divided by. Some of them always use the same fixed storage spots.
**Simple:** A vending machine with one fixed slot for the drink and another for the change.

### AND, OR, XOR and NOT
**Meaning:** Instructions that combine or flip individual bits. AND picks out or clears flags, OR sets them, XOR shows up in encryption and in zeroing a register against itself, and NOT inverts every bit.
**Usage:** "XOR EAX, EAX is just the compiler's short way of setting it to zero."
**Related:** bit mask, hexadecimal, zero flag (ZF)
**Plain:** Steps that work on the single ones and zeros inside a number, to test, switch on, flip or clear them.
**Simple:** A row of light switches: you can check some, turn some on, toggle some or flip them all.

### SHL, SHR and SAR
**Meaning:** Shift instructions that move bits left or right. SHL often stands for multiplying by a power of two, SHR for unsigned division and SAR for signed division rounding down, since it keeps the sign bit.
**Usage:** "That SHL by 4 is an index times 16, so each entry is 16 bytes."
**Related:** bit mask, addressing mode, bit field in a header
**Plain:** Steps that slide the ones and zeros of a number sideways, a quick way to multiply or divide by 2, 4, 8 and so on.
**Simple:** Adding a zero to the end of a decimal number multiplies it by ten. Shifting does the same with twos.

### MOVZX and MOVSX
**Meaning:** Instructions that load a smaller value into a larger register, filling the upper bits with zeros (MOVZX) or with copies of the sign bit (MOVSX). Which one the compiler chose tells you whether the original variable was unsigned or signed.
**Usage:** "It uses MOVSX on that byte, so the field is a signed char."
**Related:** MOV instruction, CDQ and CQO, hexadecimal
**Plain:** Steps that copy a small number into a bigger space and fill the empty part so the value stays correct.
**Simple:** Writing 7 in a four-digit box as 0007. Negative numbers are padded differently so they stay negative.

### CDQ and CQO
**Meaning:** Instructions that copy the sign of EAX or RAX into all bits of EDX or RDX, forming a double-width number. You see them right before a signed IDIV, which makes them a good hint that the values are signed.
**Usage:** "CQO followed by IDIV means this is a signed 64-bit division."
**Related:** MOVZX and MOVSX, signed versus unsigned jump (JL and JB), CPU registers
**Plain:** A preparation step before dividing, which stretches a number into a bigger space without losing its plus or minus.
**Simple:** Before filling in a longer form, you repeat the minus sign markings so the debt doesn't turn into a credit.

### LEAVE and ENTER
**Meaning:** LEAVE tears down a stack frame by restoring the stack pointer from the base pointer and popping the old base pointer. ENTER sets a frame up, but compilers rarely use it because separate instructions are faster.
**Usage:** "LEAVE and then RET, that's the end of the function."
**Related:** frame pointer omission (FPO), PUSH and POP, CALL and RET
**Plain:** Steps that open and close a function's temporary workspace.
**Simple:** Laying out a workbench before a job and clearing it in one sweep when you're done.

### BSWAP and MOVBE
**Meaning:** Instructions that reverse the byte order of a value, BSWAP inside a register and MOVBE while loading or storing. They point to code handling big-endian data, such as network headers or certain file formats, or to some cryptography.
**Usage:** "There's a BSWAP right after the read, so the length field is big-endian."
**Related:** little-endian in memory dumps, hexadecimal, file structure (binary layout)
**Plain:** Steps that flip the order of a number's bytes, because different systems write numbers in different directions.
**Simple:** Rewriting a date from year-month-day to day-month-year so the other side reads it correctly.

### SETcc
**Meaning:** A family of instructions, such as SETE or SETL, that write 1 or 0 into a byte depending on the flags. Compilers use them to turn a comparison into a boolean value without a jump.
**Usage:** "SETNE just turns that test into a true or false return value."
**Related:** CMP instruction, zero flag (ZF), signed versus unsigned jump (JL and JB)
**Plain:** A step that records the answer to a comparison as yes (1) or no (0).
**Simple:** Ticking a checkbox after checking whether two signatures match.

### zero flag (ZF)
**Meaning:** A processor status bit that is set when an operation's result is zero, including a comparison of two equal values. Instructions such as JE and JNE act on it, and flipping it in a debugger forces the other branch.
**Usage:** "Toggle the zero flag before the jump to see what the success path does."
**Related:** CMP instruction, carry flag and overflow flag (CF and OF), changing registers while debugging
**Plain:** A tiny yes-or-no marker in the processor that says the last result was zero, often meaning two things matched.
**Simple:** A green light that comes on when two puzzle pieces fit exactly.

### carry flag and overflow flag (CF and OF)
**Meaning:** Two processor status bits. CF signals that an unsigned result did not fit or needed a borrow, and OF that a signed result did not fit. Which jumps test them tells you how the code interprets its numbers.
**Usage:** "The code jumps on carry after the addition, so it's checking for unsigned wraparound."
**Related:** zero flag (ZF), signed versus unsigned jump (JL and JB), CMP instruction
**Plain:** Two markers that warn when a result was too big or too small for its space.
**Simple:** A car's mileage counter rolling from 999999 back to zero: something didn't fit.

### signed versus unsigned jump (JL and JB)
**Meaning:** x86 has separate conditional jumps for signed comparisons, such as JL and JG, and unsigned ones, such as JB and JA. Reading which is used tells you the variable types, and mismatches can reveal bugs with negative sizes.
**Usage:** "It uses JL on a length, so a negative value passes the check."
**Related:** CMP instruction, carry flag and overflow flag (CF and OF), MOVZX and MOVSX
**Plain:** The processor compares numbers differently depending on whether they can be negative, and the chosen step reveals which kind they are.
**Simple:** Is -1 smaller than 5? Yes as a temperature, but not on a counter that can't go below zero.

### direction flag
**Meaning:** A processor status bit that decides whether string instructions such as MOVS and STOS move upward or downward through memory. Common calling conventions require it to be clear, so a STD instruction stands out as something unusual.
**Usage:** "There's an STD before the copy, the direction flag makes it run backwards."
**Related:** zero flag (ZF), MOV instruction, System V AMD64 calling convention
**Plain:** A switch that tells certain copy steps whether to go forwards or backwards through memory.
**Simple:** The reverse lever on a conveyor belt, which is normally left on forward.

### little-endian in memory dumps
**Meaning:** On little-endian processors such as x86, the lowest byte of a number is stored first, so 0x12345678 appears as 78 56 34 12 in a hex dump. Reversers flip the bytes when reading pointers and sizes or searching for values.
**Usage:** "Search for the bytes reversed, the dump shows little-endian."
**Related:** hexadecimal, BSWAP and MOVBE
**Plain:** Many computers store numbers with the smallest part first, so they look backwards when you view raw memory.
**Simple:** Like writing the year 2031 as "31 20": same parts, smallest pair first.

### hexadecimal
**Meaning:** Base 16 notation using 0 to 9 and A to F, usually written with a 0x prefix. Reversers use it for addresses, bytes and flags because two digits match exactly one byte.
**Usage:** "The magic value is 0x5A4D in hexadecimal, that's the MZ at the start."
**Related:** little-endian in memory dumps, bit mask
**Plain:** A way of counting with sixteen digits, 0 to 9 and then A to F. It is a compact way to write what computers store.
**Simple:** Like counting eggs in dozens, but in groups of sixteen, with letters for the extra digits.

### bit mask
**Meaning:** A constant used with AND, OR or XOR to test or change particular bits. In disassembly, masks such as 0x80 or 0xFFF hint at flag fields, packed values or page alignment, and help name structure members.
**Usage:** "It ANDs the field with the mask 0x4, so bit 2 must be some option flag."
**Related:** bit field in a header, hexadecimal
**Plain:** A pattern that picks out certain on-off switches inside a number and ignores the rest.
**Simple:** A stencil laid over a row of boxes so you only see the ones you care about.

### byte, word, dword and qword
**Meaning:** Data sizes as x86 tools and Windows name them: 1, 2, 4 and 8 bytes. The size used in an instruction hints at the variable type, and "word" may mean something else on other processors, where it is often 4 bytes.
**Usage:** "That access reads a dword at offset 4, so define the field as a 32-bit integer."
**Related:** hexadecimal, MOVZX and MOVSX, data type manager
**Plain:** Names for chunks of computer data of 1, 2, 4 and 8 units, where one unit (byte) holds about one letter.
**Simple:** Egg cartons in sizes 1, 2, 4 and 8. The carton you grab shows how much you expect to carry.

### call stack growth (stack grows down)
**Meaning:** On x86, ARM and most other common platforms, new stack data goes to lower addresses, so pushing decreases the stack pointer. This explains negative offsets for local variables and why an overlong write into a local buffer can reach saved values above it.
**Usage:** "Remember the stack grows down, so the return address sits above your buffer."
**Related:** PUSH and POP, return address, CALL and RET
**Plain:** The computer's pile of temporary notes is filled from high memory numbers toward low ones.
**Simple:** Parking in numbered spaces from the highest down: the first car takes space 100, the next 99, then 98.

### return address
**Meaning:** The location where execution continues after a function finishes, saved by the call on the stack or in a link register. Debuggers use the chain of them to show who called whom, which is often the fastest route to interesting code.
**Usage:** "Break on the file write and follow the return address to find the caller."
**Related:** CALL and RET, link register (LR, X30), call stack growth (stack grows down)
**Plain:** The note a program keeps about where to go back to after finishing a sub-task.
**Simple:** A bookmark you leave before jumping to another chapter.

### leaf function
**Meaning:** A function that calls no other functions. Compilers often give it no stack frame, and on ARM it can leave the return address in the link register, so it looks shorter than usual in disassembly.
**Usage:** "It's a leaf function, that's why there's no prologue."
**Related:** frame pointer omission (FPO), link register (LR, X30), CALL and RET
**Plain:** A piece of a program that does its job without asking any other piece for help.
**Simple:** The last person in a chain of phone calls, who answers and calls nobody else.

### callee-saved and caller-saved registers
**Meaning:** Calling convention rules for who preserves a register across a call. Callee-saved registers must be restored by the called function, while caller-saved ones may be overwritten, so values in them can't be trusted after a call.
**Usage:** "RBX is callee-saved, so the pointer is still there after the call."
**Related:** CPU registers, System V AMD64 calling convention, PUSH and POP
**Plain:** An agreement about which storage spots a helper must leave as it found them and which it may freely use.
**Simple:** Borrowing a shared desk: you put the photos back where they were, but the scrap paper is fair game.

### return value register (RAX on x64, X0 on ARM64)
**Meaning:** The register where a function leaves its result: RAX on x64 and X0 on ARM64 for integers and pointers, with separate registers for floating-point values. Checking it right after a call shows what the function reported.
**Usage:** "Step over the check and look at RAX, zero means it failed."
**Related:** RAX, RCX and friends (x64 register names), AAPCS64 (ARM64 calling convention), return value modification
**Plain:** The agreed spot where a piece of a program leaves its answer for whoever asked.
**Simple:** The outbox tray where a colleague always puts the finished form.

### shadow space (home space)
**Meaning:** 32 bytes of stack that a caller must reserve under the Windows x64 calling convention, even if the function takes fewer than four arguments. The called function may store the register arguments or anything else there.
**Usage:** "That SUB RSP, 0x28 is shadow space plus alignment, not local variables."
**Related:** System V AMD64 calling convention, RAX, RCX and friends (x64 register names), call stack growth (stack grows down)
**Plain:** A bit of scratch space that a Windows program must set aside before asking another part to do something.
**Simple:** Clearing a corner of the table for your helper before you hand them the job, whether or not they use it.

### System V AMD64 calling convention
**Meaning:** The x64 rules used by Linux, macOS and BSD. The first six integer or pointer arguments go in RDI, RSI, RDX, RCX, R8 and R9, results return in RAX, and it differs clearly from the Windows convention.
**Usage:** "It's a Linux binary, so under System V the first argument is in RDI, not RCX."
**Related:** shadow space (home space), callee-saved and caller-saved registers, AAPCS64 (ARM64 calling convention)
**Plain:** The agreed rules on Linux and Mac computers with common 64-bit chips for how one part of a program hands values to another.
**Simple:** An office rule: the first form goes in the red tray, the second in the blue one, and so on.

### AAPCS64 (ARM64 calling convention)
**Meaning:** The Arm procedure call standard for 64-bit code. Arguments go in X0 to X7, results come back in X0, X19 to X28 are preserved by the called function, X29 is the frame pointer and X30 holds the return address.
**Usage:** "Per AAPCS64 the third argument is X2, so that's the buffer length."
**Related:** link register (LR, X30), return value register (RAX on x64, X0 on ARM64), System V AMD64 calling convention
**Plain:** The agreed rules on 64-bit ARM chips, common in phones, for how parts of a program pass values to each other.
**Simple:** A relay team that has agreed beforehand which hand passes the baton and which hand receives it.

### frame pointer omission (FPO)
**Meaning:** A compiler optimization that doesn't dedicate a register to the start of the stack frame, so local variables are addressed relative to the stack pointer. Offsets shift as values are pushed, and stack traces need unwind data or debug information.
**Usage:** "The build uses frame pointer omission, so the debugger's stack trace breaks without symbols."
**Related:** LEAVE and ENTER, .eh_frame, leaf function
**Plain:** To save effort, the program stops keeping a fixed marker for its workspace, which makes it harder to follow from outside.
**Simple:** Giving directions from wherever you currently stand instead of from a fixed landmark.

### SIMD instructions
**Meaning:** Single instruction, multiple data: instructions that process several values at once in wide registers, such as SSE, AVX or NEON. In disassembly they appear in fast memory copies, string routines, math and encryption, and are often library code.
**Usage:** "That block full of SIMD instructions is just an inlined memcpy, skip it."
**Related:** AES-NI, floating-point instructions (x87, SSE scalar), instruction set architecture (ISA)
**Plain:** Processor steps that handle a whole batch of numbers in one go.
**Simple:** Stamping eight envelopes with one wide stamp instead of one at a time.

### AES-NI
**Meaning:** x86 instructions that perform rounds of the AES cipher in hardware, such as AESENC and AESDEC. Spotting them tells a reverser that AES is in use and points to where the key is prepared and passed in.
**Usage:** "I found AES-NI instructions, trace back from there to the key setup."
**Related:** SIMD instructions, SMT solver, instruction
**Plain:** Special processor steps for a very common encryption method (AES). Seeing them shows the program scrambles or unscrambles data that way.
**Simple:** Finding a coffee grinder in a kitchen tells you someone there makes coffee from beans.

### floating-point instructions (x87, SSE scalar)
**Meaning:** Instructions for numbers with fractions. Older 32-bit code uses the x87 register stack, and 64-bit code mostly uses scalar SSE instructions such as MOVSS and ADDSD on XMM registers, which reveals float or double variables.
**Usage:** "MULSS on XMM0 means that field is a float, probably the player's speed."
**Related:** SIMD instructions, hexadecimal, data type manager
**Plain:** The processor's steps for numbers with decimal places. They use their own storage spots, so they are easy to recognize.
**Simple:** A separate measuring cup for liquids: when you see it out, you know something is being measured in fractions.

### ARM64 load and store (LDR, STR, LDP, STP)
**Meaning:** The main ARM64 instructions that access memory: LDR loads a register, STR stores one, and LDP and STP handle a pair at once. Arithmetic works only on registers, and STP of X29 and X30 is a typical function start.
**Usage:** "That STP with X29 and X30 marks the beginning of the function."
**Related:** AAPCS64 (ARM64 calling convention), ADRP and ADD pair, MOV instruction
**Plain:** The steps phone-style processors use to fetch values from memory and put them back.
**Simple:** You can't chop vegetables inside the fridge: take them out, work on the counter, then put them back.

### ADRP and ADD pair
**Meaning:** The usual ARM64 way to form the address of nearby data: ADRP produces the address of a 4 KB page relative to the current instruction, and ADD supplies the offset within that page. Disassemblers combine them into one reference.
**Usage:** "The ADRP and ADD pair points at the error string we're looking for."
**Related:** relative versus absolute address, ARM64 load and store (LDR, STR, LDP, STP), addressing mode
**Plain:** Two small steps that together work out where a piece of data is, first the rough area and then the exact spot.
**Simple:** "Go to the third street from here", then "house number 12".

### BL, BLR and RET
**Meaning:** ARM64 call and return instructions. BL calls a fixed target and BLR a target held in a register, both placing the return address in the link register, and RET jumps back to the address in that register by default.
**Usage:** "The BLR through X8 is a virtual method call, find out what's in X8."
**Related:** link register (LR, X30), CALL and RET, indirect call obfuscation
**Plain:** The steps phone-style processors use to go off to a sub-task and come back.
**Simple:** Writing the way home on your hand before leaving, then reading your hand to get back.

### link register (LR, X30)
**Meaning:** The ARM register that receives the return address on a call, X30 on ARM64. Functions that call others save it on the stack first, and in a debugger its value at function entry shows who the caller was.
**Usage:** "Break at the first instruction and read the link register to see who called it."
**Related:** BL, BLR and RET, return address, AAPCS64 (ARM64 calling convention)
**Plain:** A special spot in ARM processors that remembers where to go back to.
**Simple:** A sticky note on your monitor saying which task to resume after this phone call.

### CBZ and TBZ
**Meaning:** ARM64 compare-and-branch instructions. CBZ jumps if a register is zero and TBZ if one chosen bit is zero, with CBNZ and TBNZ as the opposites. They often mark null checks and flag tests without touching the condition flags.
**Usage:** "The CBZ right after the call is a null check on the result."
**Related:** zero flag (ZF), bit mask, BL, BLR and RET
**Plain:** Steps that check for empty or for one switch being off, and jump elsewhere in one go.
**Simple:** "If the box is empty, go back to the store" as a single instruction.

### Thumb mode
**Meaning:** A compact instruction set state of 32-bit ARM processors, mixing 16-bit and 32-bit instructions, and the only one on Cortex-M chips. If the disassembler decodes the bytes in the wrong state, the output is nonsense.
**Usage:** "The firmware looks like garbage, set the disassembler to Thumb mode."
**Related:** instruction set architecture (ISA), STM32, instruction encoding
**Plain:** A space-saving form of ARM processor instructions. A tool must be told it's being used, or it reads the program wrong.
**Simple:** Reading shorthand as if it were normal writing gives you gibberish.

### ARM pointer authentication (PAC)
**Meaning:** An ARM feature that stores a cryptographic signature in unused bits of a pointer and checks it before use. In disassembly, mostly on Apple devices, it appears as extra instructions such as PACIBSP and RETAB, and patched or forged pointers fail the check.
**Usage:** "Don't worry about PACIBSP, that's just pointer authentication signing the return address."
**Related:** BTI (branch target identification), link register (LR, X30), return address
**Plain:** The chip adds a secret seal to important memory addresses and checks it, so tampered ones are caught.
**Simple:** A tamper seal on a medicine bottle: if it's broken or missing, you don't use the bottle.

### BTI (branch target identification)
**Meaning:** An ARM64 protection that only lets indirect jumps and calls land on a BTI marker instruction or an equivalent one. In disassembly it shows up at function starts and switch targets, which also helps find them.
**Usage:** "Every indirect target starts with BTI, so use that to locate missed functions."
**Related:** ARM pointer authentication (PAC), BL, BLR and RET, indirect call obfuscation
**Plain:** The chip only allows certain jumps to land on specially marked spots, which makes some attacks harder.
**Simple:** Helicopters may only land on pads marked with an H.

### RISC-V
**Meaning:** An open instruction set that turns up more and more in firmware of microcontrollers and small devices. Reversers need tools that know which extensions a chip uses, and vendor-specific instructions may not disassemble.
**Usage:** "This Wi-Fi chip is RISC-V, so pick that processor before loading the dump."
**Related:** instruction set architecture (ISA), Xtensa, embedded device
**Plain:** A freely usable design for processors. Anyone analyzing a gadget's software may find it inside.
**Simple:** An open recipe that any bakery may use, though some add their own secret ingredients.

### AVR
**Meaning:** A family of 8-bit microcontrollers, known from classic Arduino boards, with separate memories for program and data. When reversing, you load the flash contents as code and map I/O register addresses to the chip's datasheet.
**Usage:** "It's an AVR, so that store to a low address is driving a port pin."
**Related:** 8051 (MCS-51), Arduino and Raspberry Pi as tools, peripheral register identification
**Plain:** A small, simple kind of computer chip found in hobby boards and many gadgets.
**Simple:** The tiny brain in a blinking hobby project: it does one small job over and over.

### 8051 (MCS-51)
**Meaning:** An old 8-bit microcontroller design whose compatible cores still sit inside many chips, such as USB and radio controllers. Its several separate memory spaces confuse analysis unless the disassembler is configured for the exact variant.
**Usage:** "The USB bridge has an 8051 core, so watch out for which memory space each access uses."
**Related:** AVR, embedded controller (EC), instruction set architecture (ISA)
**Plain:** A very old chip design that is still hidden inside lots of everyday devices.
**Simple:** An old engine design still running in many small machines because it simply does the job.

### Xtensa
**Meaning:** A configurable processor architecture used in many ESP Wi-Fi chips. Reversers need a disassembler with Xtensa support and the chip's memory map, and its windowed registers on some chips change how arguments appear across calls.
**Usage:** "The older ESP32 is Xtensa, so don't load that image as ARM."
**Related:** ESP32 and ESP8266 (esptool), RISC-V, instruction set architecture (ISA)
**Plain:** The type of processor inside many cheap Wi-Fi chips in smart home gadgets.
**Simple:** A smart plug's tiny brain speaks its own dialect, so you need the right dictionary to read it.

### SuperH and 68k in reversing
**Meaning:** Older processor families still met when analyzing engine control units, game consoles, calculators and industrial devices. Mainstream disassemblers support them, but analysts often have to set the base address and define functions and data by hand.
**Usage:** "This control unit runs on SuperH, so we'll map the memory ourselves first."
**Related:** instruction set architecture (ISA), interrupt vector table recovery, embedded device
**Plain:** Older kinds of processors that still live in cars, game machines and other equipment people want to study.
**Simple:** Restoring a classic car: the parts are old, and you need the matching manual.

### branch delay slot
**Meaning:** On MIPS, SuperH and some other processors, the instruction placed after certain jumps still executes before the jump takes effect. Forgetting this leads to wrong readings, such as missing the argument set up right after a call.
**Usage:** "The first argument is loaded in the branch delay slot, just below the call."
**Related:** instruction, JMP instruction, instruction set architecture (ISA)
**Plain:** On some processors, the line right after a "go elsewhere" step is still carried out before leaving.
**Simple:** You say "I'm leaving" and still switch off the light on your way out the door.

### SYSCALL, SYSENTER and INT 0x80
**Meaning:** x86 instructions that switch into the operating system kernel to request a service: SYSCALL in 64-bit code, SYSENTER and INT 0x80 in 32-bit code. Direct use that skips the usual libraries can be a sign of hiding from monitoring.
**Usage:** "It runs SYSCALL itself instead of calling the library, so our user-mode hooks see nothing."
**Related:** instruction, hook detection, breakpoint on API call (bp on CreateFileW)
**Plain:** The steps a program uses to ask the operating system to do something for it, such as open a file.
**Simple:** Ringing the service bell to ask staff for something you're not allowed to fetch yourself.

### NOP variants (multi-byte NOP)
**Meaning:** The different encodings of "do nothing" on x86: the single byte 0x90 and longer forms, often starting with 0F 1F. Compilers use the long ones to align code, and a reverser should recognize them as padding, not logic.
**Usage:** "That odd 0F 1F instruction before the loop is just a multi-byte NOP for alignment."
**Related:** instruction encoding, live patching during debugging, machine code (opcode bytes)
**Plain:** Filler steps that tell the processor to do nothing. They come in several lengths and are used to pad space.
**Simple:** Blank spacer tiles in several widths: they only fill the gap so the next piece starts in the right place.

### bytecode versus machine code
**Meaning:** Bytecode is instructions for a virtual machine, as in Java, .NET or Python, and usually keeps names and types. Machine code runs directly on the processor and loses most of that, so bytecode decompiles far closer to the original source.
**Usage:** "Good news, it's bytecode, not machine code, so the decompiler gives nearly readable classes."
**Related:** machine code (opcode bytes), .NET assembly, Java class file (CAFEBABE), DEX file
**Plain:** Some programs are stored in a halfway form that keeps many helpful names. Others are stored as raw processor instructions, which are much harder to read.
**Simple:** A labeled flat-pack kit shows how it was designed. A finished, glued cabinet hides it.

### memory barrier instruction (LOCK prefix)
**Meaning:** On x86, the LOCK prefix makes a read-modify-write instruction atomic and also acts as a memory barrier. In disassembly it marks reference counts, spinlocks and other shared data, which tells you several threads touch that location.
**Usage:** "The LOCK INC here is a reference count, so the field is shared between threads."
**Related:** CMP instruction, instruction, watchdog thread
**Plain:** A marker that makes the processor finish a change in one piece, without another part of the program cutting in.
**Simple:** An "occupied" sign that stays up while one person updates the shared whiteboard.

### instruction encoding
**Meaning:** How an instruction is laid out as bytes: prefixes, opcode, register fields, offsets and constants, with variable length on x86 and fixed length on many other processors. Reversers need it to patch code and to write signatures that ignore changing addresses.
**Usage:** "Wildcard the offset bytes, the instruction encoding stays the same between builds."
**Related:** machine code (opcode bytes), NOP variants (multi-byte NOP), instruction set architecture (ISA)
**Plain:** The exact way each processor step is written down as numbers.
**Simple:** A phone number's layout: country code, area code, then the local part, each in its place.

### relative versus absolute address
**Meaning:** A relative address is a distance from the current instruction or module start, and an absolute address is a fixed location. Relative forms keep working when code is loaded elsewhere, which matters when patching, moving code or writing signatures.
**Usage:** "That call uses a relative address, so copying it elsewhere sends it to the wrong place."
**Related:** addressing mode, file offset versus memory address, PIE (position-independent executable)
**Plain:** One way says "ten steps ahead from here", the other names an exact fixed spot.
**Simple:** "Two doors down" only works from where you stand. A street address works from anywhere.

### Intel SDM (processor manual, Arm ARM)
**Meaning:** The official references for instruction behavior: Intel's Software Developer's Manual for x86 and the Arm Architecture Reference Manual, called the Arm ARM. Reversers check them for unusual instructions, affected flags and exact encodings.
**Usage:** "I don't know that instruction, let me look it up in the Intel SDM."
**Related:** instruction, instruction encoding, instruction set architecture (ISA)
**Plain:** The thick official handbooks from chip designers that explain exactly what each processor step does.
**Simple:** The rule book you open when two players disagree about what a card does.
