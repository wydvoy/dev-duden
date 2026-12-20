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
