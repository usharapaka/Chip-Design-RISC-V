# RV Day 2 – Introduction to ABI and Basic Verification Flow

**Learning Area:** RISC-V ISA, Application Binary Interface (ABI), Assembly Programming and Verification  
**Day:** 02  
**Topics:** ABI, Function Calls, Memory Allocation and Icarus Verilog

---

# 1. Introduction to Application Binary Interface (ABI)

## 1.1 Objective

To understand the Application Binary Interface (ABI), its role in software and hardware communication, and how it defines function calling conventions, registers, memory usage and data representation.

## 1.2 What is ABI?

ABI stands for Application Binary Interface.

It defines the rules that allow compiled programs and different software components to interact with each other at the binary level.

ABI specifies:

- Function calling conventions.
- Register usage.
- Memory layout.
- Stack management.
- Data type sizes and alignment.
- How function arguments and return values are passed.

The ABI provides a standard interface between compiled software components and the execution environment.

## 1.3 Difference Between ISA and ABI

| ISA | ABI |
|---|---|
| Instruction Set Architecture | Application Binary Interface |
| Defines processor instructions | Defines binary-level software conventions |
| Specifies registers and instructions | Specifies register usage and function calls |
| Defines hardware-software interface | Defines software component interaction |

## 1.4 Importance of ABI

ABI is important because:

1. It allows functions to communicate correctly.
2. It defines how arguments are passed.
3. It specifies where return values are stored.
4. It defines which registers must be preserved.
5. It helps different compiled software components work together.

## 1.5 RISC-V ABI Calling Convention

The RISC-V ABI defines the usage of processor registers during function calls.

Important register groups:

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Function arguments |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

## 1.6 Function Calling Convention

In RISC-V:

- a0–a7 are used for function arguments.
- a0 and a1 are used for return values.
- ra stores the return address.
- sp points to the stack.
- Saved registers must be restored by the function that uses them.
- Temporary registers do not need to be preserved by the called function.

## 1.7 What I Learned

- Understood the meaning of ABI.
- Learned the difference between ABI and ISA.
- Understood function calling conventions.
- Learned the role of argument and return registers.
- Understood the importance of ABI in software execution.

---

# 2. Memory Allocation for Double Words

## 2.1 Objective

To understand how double-word data is stored and accessed in RISC-V memory.

## 2.2 Introduction

Memory allocation is the process of assigning memory locations to store data.

In RISC-V, memory is byte-addressable. This means each memory address identifies one byte.

A double word in RV64 represents 64 bits or 8 bytes.

## 2.3 Memory Units

| Unit | Size |
|---|---|
| Bit | 1 binary digit |
| Byte | 8 bits |
| Halfword | 2 bytes |
| Word | 4 bytes |
| Double Word | 8 bytes |

## 2.4 Double-Word Memory Allocation

A 64-bit double word occupies 8 consecutive byte addresses.

Example:

Assume a double word is stored starting at address 1000.

| Memory Address | Data |
|---|---|
| 1000 | Byte 0 |
| 1001 | Byte 1 |
| 1002 | Byte 2 |
| 1003 | Byte 3 |
| 1004 | Byte 4 |
| 1005 | Byte 5 |
| 1006 | Byte 6 |
| 1007 | Byte 7 |

Total memory occupied = 8 bytes.

## 2.5 Memory Alignment

Memory alignment means storing data at addresses that satisfy the alignment requirements of the data type or processor access.

For naturally aligned double-word access, the address is divisible by 8.

Examples:

- 1000 – Aligned
- 1008 – Aligned
- 1016 – Aligned
- 1004 – Not naturally aligned

The RISC-V execution environment determines how misaligned accesses are handled.

## 2.6 Load and Store Operations

RISC-V uses load and store instructions to transfer data between memory and registers.

Important RV64 instructions:

| Instruction | Purpose |
|---|---|
| LD | Load Double Word |
| SD | Store Double Word |
| LW | Load Word |
| SW | Store Word |
| LB | Load Byte |
| SB | Store Byte |

## 2.7 Example

```assembly
.section .data

value:
    .dword 100

.section .text
.globl main

main:
    la t0, value
    ld t1, 0(t0)

    ret
```

Explanation:

- `.section .data` defines the data section.
- `.dword 100` reserves and initializes an 8-byte value.
- `la t0, value` loads the address of the variable.
- `ld t1, 0(t0)` loads the double word into register t1.
- `ret` returns from the function.

## 2.8 Important Concepts

- RISC-V memory is byte-addressable.
- A double word contains 64 bits.
- A double word occupies 8 bytes.
- LD loads a double word from memory.
- SD stores a double word into memory.
- Natural alignment for a double word is 8 bytes.

## 2.9 What I Learned

- Understood byte-addressable memory.
- Learned the concept of double-word allocation.
- Understood memory alignment.
- Learned the difference between word and double-word operations.
- Practiced LD and SD instructions.

---

# 3. Load, Add and Store Instructions with Example

## 3.1 Objective

To understand how RISC-V load, arithmetic and store instructions work together to perform operations on memory data.

## 3.2 Introduction

RISC-V follows a Load-Store architecture.

This means arithmetic operations generally operate on values stored in registers.

Data must first be loaded from memory into registers. After performing the required operation, the result can be stored back into memory.

## 3.3 Important Instructions

| Instruction | Description |
|---|---|
| LD | Load Double Word |
| SD | Store Double Word |
| LW | Load Word |
| SW | Store Word |
| ADD | Add two registers |
| ADDI | Add an immediate value |
| SUB | Subtract two registers |

## 3.4 Example: Add Two Numbers

Assume two values are stored in memory:

```text
A = 10
B = 20
```

The objective is to calculate:

```text
C = A + B
```

## 3.5 RISC-V Assembly Program

```assembly
.section .data

A:
    .dword 10

B:
    .dword 20

C:
    .dword 0

.section .text
.globl main

main:
    la t0, A
    ld t1, 0(t0)

    la t0, B
    ld t2, 0(t0)

    add t3, t1, t2

    la t0, C
    sd t3, 0(t0)

    ret
```

## 3.6 Instruction Explanation

| Instruction | Explanation |
|---|---|
| `la t0, A` | Loads the address of A |
| `ld t1, 0(t0)` | Loads A into t1 |
| `la t0, B` | Loads the address of B |
| `ld t2, 0(t0)` | Loads B into t2 |
| `add t3, t1, t2` | Adds both values |
| `la t0, C` | Loads the address of C |
| `sd t3, 0(t0)` | Stores the result in C |

## 3.7 Expected Result

```text
A = 10
B = 20
C = 30
```

## 3.8 Load-Store Execution Flow

```text
       Memory
          |
          v
     Load (LD)
          |
          v
       Registers
          |
          v
     Addition (ADD)
          |
          v
       Registers
          |
          v
     Store (SD)
          |
          v
       Memory
```

## 3.9 What I Learned

- Understood the Load-Store architecture.
- Learned how to load data from memory.
- Practiced addition using the ADD instruction.
- Learned how to store results into memory.
- Understood the relationship between registers and memory.

---

# 4. Concluding 32 Registers and Their Respective ABI Names

## 4.1 Objective

To understand all 32 RISC-V integer registers and their corresponding ABI names and purposes.

## 4.2 Introduction

RISC-V provides 32 general-purpose integer registers in its standard integer base architecture.

They are identified as x0 to x31.

The ABI assigns meaningful names to these registers to define their usage during program execution and function calls.

## 4.3 Complete Register Table

| Register | ABI Name | Purpose | Preserved Across Calls? |
|---|---|---|---|
| x0 | zero | Constant zero | Yes |
| x1 | ra | Return address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | Unallocatable |
| x4 | tp | Thread pointer | Unallocatable |
| x5 | t0 | Temporary | No |
| x6 | t1 | Temporary | No |
| x7 | t2 | Temporary | No |
| x8 | s0/fp | Saved register / frame pointer | Yes |
| x9 | s1 | Saved register | Yes |
| x10 | a0 | Argument / return value | No |
| x11 | a1 | Argument / return value | No |
| x12 | a2 | Argument | No |
| x13 | a3 | Argument | No |
| x14 | a4 | Argument | No |
| x15 | a5 | Argument | No |
| x16 | a6 | Argument | No |
| x17 | a7 | Argument | No |
| x18 | s2 | Saved register | Yes |
| x19 | s3 | Saved register | Yes |
| x20 | s4 | Saved register | Yes |
| x21 | s5 | Saved register | Yes |
| x22 | s6 | Saved register | Yes |
| x23 | s7 | Saved register | Yes |
| x24 | s8 | Saved register | Yes |
| x25 | s9 | Saved register | Yes |
| x26 | s10 | Saved register | Yes |
| x27 | s11 | Saved register | Yes |
| x28 | t3 | Temporary | No |
| x29 | t4 | Temporary | No |
| x30 | t5 | Temporary | No |
| x31 | t6 | Temporary | No |

## 4.4 Register Categories

### Zero Register

- x0 is called zero.
- It always contains zero.
- Writes to x0 are discarded.

### Return Address Register

- x1 is called ra.
- It stores the return address for function calls.

### Stack Pointer

- x2 is called sp.
- It points to the current stack position.
- The stack generally grows toward lower memory addresses.

### Argument Registers

- a0–a7 are used for function arguments.
- a0 and a1 are used for return values.

### Temporary Registers

- t0–t6 are temporary registers.
- They do not need to be preserved across function calls.

### Saved Registers

- s0–s11 are saved registers.
- A function that modifies them must restore their original values before returning.

## 4.5 What I Learned

- Learned all 32 RISC-V integer registers.
- Understood their ABI names.
- Learned argument and return-value registers.
- Understood temporary and saved registers.
- Learned the importance of register preservation.

---

# 5. Lab Work Using ABI Function Calls

## 5.1 Study New Algorithm for Sum 1 to N Using Assembly

### Objective

To understand how to calculate the sum of natural numbers from 1 to N using RISC-V assembly instructions and ABI conventions.

### Mathematical Formula

\[
Sum = \frac{N(N+1)}{2}
\]

### Example

If N = 5:

\[
Sum = 1+2+3+4+5=15
\]

### Algorithm

1. Receive N in argument register a0.
2. Initialize sum to zero.
3. Initialize counter to one.
4. Add the counter to the sum.
5. Increment the counter.
6. Repeat until the counter exceeds N.
7. Return the sum in a0.

### RISC-V Assembly Program

```assembly
.section .text
.globl sum_to_n

sum_to_n:
    li t0, 1
    li t1, 0

loop:
    bgt t0, a0, done

    add t1, t1, t0
    addi t0, t0, 1

    j loop

done:
    mv a0, t1
    ret
```

### Explanation

| Instruction | Purpose |
|---|---|
| `li t0, 1` | Initializes counter |
| `li t1, 0` | Initializes sum |
| `bgt t0, a0, done` | Exits when counter exceeds N |
| `add t1, t1, t0` | Adds counter to sum |
| `addi t0, t0, 1` | Increments counter |
| `j loop` | Repeats the loop |
| `mv a0, t1` | Places result in return register |
| `ret` | Returns to caller |

### Expected Result

For N = 5:

```text
Sum = 15
```

The function receives its argument in a0 and returns the result in a0.

Note: This leaf function uses only caller-saved temporary registers, so it does not need to create a stack frame.

---

## 5.2 Review Assembly Function Call

### Objective

To understand how a RISC-V function is called and how control returns to the calling function.

### Introduction

A function call allows a program to execute a separate block of instructions and return the result to the calling program.

RISC-V uses the `JAL` and `JALR` instructions for function calls and returns.

### Important Instructions

| Instruction | Purpose |
|---|---|
| JAL | Jump and Link |
| JALR | Jump and Link Register |
| CALL | Assembler pseudo-instruction for function calls |
| RET | Return from function |
| MV | Move register value |
| ADDI | Add immediate |

### Function Calling Flow

```text
        Main Function
             |
             v
       Pass Arguments
             |
             v
       Function Call
             |
             v
       Execute Function
             |
             v
       Return Result
             |
             v
        Main Function
```

### Example: Function Call in Assembly

```assembly
.section .text
.globl main

main:
    li a0, 5

    call sum_to_n

    # Returned result is in a0

    ret

sum_to_n:
    li t0, 1
    li t1, 0

loop:
    bgt t0, a0, done
    add t1, t1, t0
    addi t0, t0, 1
    j loop

done:
    mv a0, t1
    ret
```

### Explanation

1. Main loads 5 into a0.
2. The call instruction transfers control to sum_to_n.
3. The function calculates the sum.
4. The result is returned in a0.
5. Execution continues after the function call.

### Important ABI Concepts

- Arguments are passed using a0–a7.
- Return values are passed using a0 and a1.
- The return address is stored in ra.
- Saved registers must be restored.
- Stack pointer alignment must follow the ABI requirements.

### What I Learned

- Understood assembly function calls.
- Learned how arguments are passed.
- Understood how function results are returned.
- Learned the purpose of JAL, JALR and RET.
- Understood the role of ra.

---

## 5.3 Simulate New C Program with Function Call

### Objective

To understand how a C program calls a separate function and how the function executes using the RISC-V ABI.

### Introduction

A C program can contain multiple functions.

When one function calls another function, arguments are passed according to the ABI calling convention.

The called function performs its operation and returns the result.

### C Program

```c
#include <stdio.h>

int sum_to_n(int n)
{
    int sum = 0;

    for (int i = 1; i <= n; i++)
    {
        sum += i;
    }

    return sum;
}

int main()
{
    int n = 5;

    int result = sum_to_n(n);

    printf("Sum of first %d natural numbers = %d\n", n, result);

    return 0;
}
```

### Expected Output

```text
Sum of first 5 natural numbers = 15
```

### Compilation for RISC-V

```bash
riscv64-unknown-elf-gcc -O0 -march=rv64imac -mabi=lp64 -o sum_function.elf sum_function.c
```

### Generate Assembly Code

```bash
riscv64-unknown-elf-gcc -O0 -march=rv64imac -mabi=lp64 -S sum_function.c -o sum_function.s
```

### View Disassembly

```bash
riscv64-unknown-elf-objdump -d -S sum_function.elf
```

### Simulation

For a compatible Linux-style executable and Proxy Kernel:

```bash
spike pk sum_function.elf
```

### Observations

During compilation and simulation, observe:

- How the main function calls sum_to_n.
- How the argument is passed.
- How the return address is handled.
- How the result is returned.
- How the program produces the final output.

The actual assembly instructions depend on compiler version and optimization level.

### What I Learned

- Learned how to create and call functions in C.
- Understood ABI-based argument passing.
- Learned how functions return values.
- Explored compiler-generated assembly.
- Understood the relationship between C functions and RISC-V instructions.

---

# 6. Basic Verification Flow Using Icarus Verilog

## 6.1 Lab to Run C Program on RISC-V CPU

### Objective

To understand the basic verification flow of a RISC-V CPU using Verilog simulation and Icarus Verilog.

### Introduction

Icarus Verilog is an open-source Verilog HDL simulator.

It is used to compile and simulate Verilog hardware designs.

In a RISC-V verification environment, a processor can be implemented using Verilog RTL. A testbench is used to verify the processor's behavior.

Icarus Verilog simulates the hardware design; it does not directly execute a normal C program.

The C program must first be compiled into RISC-V machine code, and the CPU verification environment must provide a way to load and execute those instructions.

### What is Verification?

Verification is the process of checking whether a hardware design behaves according to its specifications.

It helps identify design errors before implementing hardware physically.

### Basic Verification Flow

```text
       C Source Program
              |
              v
      RISC-V GCC Compiler
              |
              v
       RISC-V Machine Code
              |
              v
       Instruction Memory
              |
              v
       RISC-V CPU RTL
              |
              v
        Verilog Testbench
              |
              v
       Icarus Verilog
              |
              v
       Simulation Results
              |
              v
       Waveform Analysis
```

### Tools Used

| Tool | Purpose |
|---|---|
| RISC-V GCC | Compiles C programs |
| Verilog | Hardware description language |
| Icarus Verilog | RTL simulation |
| VVP | Executes compiled simulation |
| GTKWave | Displays simulation waveforms |

### Check Icarus Verilog Installation

```bash
iverilog -V
```

### Check VVP Installation

```bash
vvp -V
```

### Check GTKWave Installation

```bash
gtkwave --version
```

### Compile a Verilog Design

For a design file named `riscv_cpu.v` and a testbench named `testbench.v`:

```bash
iverilog -o simulation.out riscv_cpu.v testbench.v
```

### Run the Simulation

```bash
vvp simulation.out
```

### Generate a Waveform

If the testbench includes VCD waveform dumping:

```bash
gtkwave dump.vcd
```

### Important Verification Concepts

#### RTL Design

RTL stands for Register Transfer Level.

It describes how data moves between registers and how hardware operations are performed.

#### Testbench

A testbench is a Verilog module used to provide input signals and verify the output of a hardware design.

#### Simulation

Simulation checks the behavior of the design over time without requiring physical hardware.

#### Waveform Analysis

Waveforms help observe:

- Clock signals.
- Reset signals.
- Instruction execution.
- Register updates.
- Memory operations.
- Output signals.

### Expected Observations

After a successful simulation:

- The Verilog design should compile.
- The testbench should execute.
- Simulation messages should be generated.
- Waveforms can be inspected if VCD dumping is enabled.
- The processor behavior can be compared against expected results.

The exact commands for loading the compiled C program into the RISC-V CPU depend on the RTL core, memory model, testbench and course-provided verification setup.

### What I Learned

- Understood the purpose of Icarus Verilog.
- Learned the difference between software compilation and hardware simulation.
- Understood the role of RTL and testbenches.
- Learned the basic Verilog compilation and simulation flow.
- Explored waveform analysis using GTKWave.
- Understood how a RISC-V CPU can be verified using simulation.

---

# 7. Important Commands Summary

| Command | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc --version` | Check RISC-V compiler |
| `riscv64-unknown-elf-gcc -S program.c` | Generate assembly |
| `riscv64-unknown-elf-gcc -c program.c` | Generate object file |
| `riscv64-unknown-elf-objdump -d program.elf` | Disassemble executable |
| `spike --help` | Check Spike options |
| `iverilog -V` | Check Icarus Verilog |
| `vvp -V` | Check VVP simulator |
| `gtkwave --version` | Check GTKWave |

---

# 8. Tools and Technologies Used

- RISC-V ISA
- Application Binary Interface (ABI)
- C Programming
- RISC-V Assembly Language
- GNU GCC Cross Compiler
- GNU Objdump
- Spike Simulator
- Verilog HDL
- Icarus Verilog
- VVP
- GTKWave
- Ubuntu Linux

---

# 9. Key Learning Outcomes

After studying Day 2, I learned:

1. The meaning and importance of ABI.
2. The difference between ISA and ABI.
3. RISC-V function calling conventions.
4. Memory allocation for double words.
5. Memory alignment concepts.
6. Load, Add and Store instructions.
7. All 32 RISC-V registers and their ABI names.
8. Function calls using RISC-V assembly.
9. Passing arguments and returning values.
10. Writing an assembly algorithm to calculate the sum from 1 to N.
11. Understanding C function calls.
12. Compiling and inspecting function-based RISC-V programs.
13. Introduction to hardware verification.
14. Basic Icarus Verilog compilation and simulation.
15. Understanding RTL, testbenches and waveform analysis.

---

# 10. Conclusion

Day 2 focused on understanding the Application Binary Interface and its role in RISC-V software execution.

I explored memory allocation, double-word operations, load and store instructions, and all 32 general-purpose registers with their corresponding ABI names.

I also studied how function calls work in RISC-V assembly and C programs, including argument passing and return values.

Finally, I learned the fundamentals of hardware verification using Verilog and Icarus Verilog, including the role of RTL designs, testbenches and simulation.

These concepts provide a foundation for understanding RISC-V software execution, assembly programming, processor architecture and hardware verification.

---

# 11. Practical Work and Screenshots

The following screenshots can be added after performing the corresponding experiments:

- ABI register table and notes.
- Double-word memory allocation example.
- Load, Add and Store assembly execution.
- RISC-V register usage.
- Assembly sum from 1 to N.
- Function call and return execution.
- C function compilation and output.
- RISC-V disassembly.
- Icarus Verilog installation.
- Verilog compilation and simulation output.
- GTKWave waveform.

---

**Repository:** Chip-Design-RISC-V  
**Documentation:** Day 2 – Introduction to ABI and Basic Verification Flow

*This documentation is maintained as part of my continuous learning in RISC-V, Computer Architecture, Assembly Programming and Hardware Verification.*
