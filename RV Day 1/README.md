# Day 1 – Introduction to RISC-V ISA and GNU Compiler Toolchain

**Learning Area:** RISC-V ISA, Computer Architecture and GNU Compiler Toolchain  
**Day:** 01  
**Date:** 15 December 2026

---

# 1. Introduction

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) principles.

It defines the instructions that a processor can execute and provides an interface between software and hardware.

RISC-V was originally developed at the University of California, Berkeley, and is now maintained by RISC-V International.

## 1.1 What is RISC-V?

RISC-V stands for Reduced Instruction Set Computer – Five.

It is an open-standard ISA that allows developers and organizations to design and implement their own processors.

### Applications of RISC-V

- Embedded Systems
- Microcontrollers
- Internet of Things (IoT)
- Processor and SoC Development
- Computer Architecture Research
- High-Performance Computing

## 1.2 Important Features

1. Open-standard architecture.
2. Simple and modular instruction set.
3. Extensible architecture.
4. Supports different processor widths.
5. Suitable for different applications.

## 1.3 RISC-V Base Instruction Sets

| Base ISA | Description |
|---|---|
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| RV32E | Reduced-register 32-bit base integer instruction set |
| RV64E | Reduced-register 64-bit base integer instruction set |

## 1.4 RISC-V Extensions

| Extension | Description |
|---|---|
| M | Multiplication and Division |
| A | Atomic Instructions |
| F | Single-Precision Floating Point |
| D | Double-Precision Floating Point |
| C | Compressed Instructions |
| V | Vector Instructions |

## 1.5 RISC-V Registers

The standard RISC-V integer base architecture provides 32 general-purpose registers, named x0 to x31.

| Register | Name | Purpose |
|---|---|---|
| x0 | Zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8 | s0/fp | Saved register / frame pointer |
| x10–x11 | a0–a1 | Function arguments and return values |

---

# 2. From Applications to Hardware

## 2.1 Objective

To understand how a software application is transformed into machine instructions and executed by processor hardware.

## 2.2 Introduction

Applications are developed using high-level programming languages such as C and C++.

However, processors execute machine instructions represented in binary form.

Therefore, source code passes through multiple stages before hardware can execute it.

## 2.3 Software-to-Hardware Execution Flow

```text
Application / Source Code
          |
          v
      Compiler
          |
          v
    Assembly Code
          |
          v
       Assembler
          |
          v
       Object File
          |
          v
        Linker
          |
          v
    Executable File
          |
          v
       Processor
          |
          v
   Hardware Execution
```

## 2.4 Explanation of Each Stage

### Application

The application contains source code written by a programmer.

Example:

```c
#include <stdio.h>

int main()
{
    int a = 10;
    int b = 20;
    int sum = a + b;

    printf("Sum = %d\n", sum);

    return 0;
}
```

### Compiler

The compiler translates high-level source code into lower-level instructions.

### Assembly Code

Assembly language represents processor instructions using human-readable mnemonics.

Examples:

- ADD – Addition
- SUB – Subtraction
- LW – Load Word
- SW – Store Word
- JAL – Jump and Link

### Assembler

The assembler converts assembly instructions into machine code and generates object files.

### Linker

The linker combines object files and required libraries to create an executable file.

### Processor

The processor fetches, decodes and executes instructions according to its ISA.

## 2.5 Role of RISC-V ISA

The RISC-V ISA acts as an interface between software and hardware.

It defines:

- Processor instructions
- Registers
- Supported operations
- Memory access behavior
- Control-flow operations

## 2.6 Important Tools

| Tool | Purpose |
|---|---|
| GCC | Compilation |
| Assembler | Machine-code generation |
| Linker | Combining object files |
| Objdump | Assembly and machine-code inspection |
| Spike | RISC-V instruction simulation |
| GDB | Debugging |

---

# 3. Detailed Description of Course Content

## 3.1 Objective

To understand the overall structure and major topics covered in the RISC-V learning course.

## 3.2 Course Modules

### Module 1 – Introduction to RISC-V

- RISC-V architecture fundamentals
- Instruction Set Architecture
- RISC and CISC concepts
- RISC-V base instruction sets
- RISC-V extensions
- Software-to-hardware execution flow

### Module 2 – GNU Compiler Toolchain

- C programming
- Cross compilation
- GCC compiler
- Assembly language
- Object files
- Disassembly using Objdump

### Module 3 – Spike Simulator

- Introduction to Spike
- RISC-V instruction simulation
- Program execution
- Debugging
- Register inspection
- Instruction-level analysis

### Module 4 – Integer Number Representation

- Binary number system
- Decimal number system
- 64-bit unsigned numbers
- 64-bit signed numbers
- Two's complement representation
- Signed and unsigned arithmetic

## 3.3 Practical Learning

The practical exercises include:

1. Writing C programs.
2. Compiling programs using RISC-V GCC.
3. Examining generated assembly instructions.
4. Simulating programs using Spike.
5. Debugging instruction execution.
6. Performing signed and unsigned calculations.

---

# 4. Labwork for RISC-V Software Toolchain

## 4.1 C Program to Compute Sum from 1 to N

### Objective

To write a C program that calculates the sum of natural numbers from 1 to N.

### Mathematical Formula

\[
Sum = \frac{N(N+1)}{2}
\]

Example:

If N = 5,

\[
Sum = 1+2+3+4+5 = 15
\]

### C Program

```c
#include <stdio.h>

int main()
{
    int n, sum = 0;

    printf("Enter the value of N: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum of first %d natural numbers = %d\n", n, sum);

    return 0;
}
```

### Program Explanation

- `stdio.h` provides standard input/output functions.
- `main()` is the starting point of the program.
- `n` stores the user input.
- `sum` stores the calculated result.
- The `for` loop adds numbers from 1 to N.
- `printf()` displays the result.

### Expected Output

```text
Enter the value of N: 5
Sum of first 5 natural numbers = 15
```

### Algorithm

1. Start the program.
2. Read N.
3. Initialize sum to zero.
4. Repeat from 1 to N.
5. Add each number to sum.
6. Display the result.
7. Stop.

---

## 4.2 RISC-V GCC Compile and Disassemble

### Objective

To compile a C program using the RISC-V GNU compiler and analyze generated machine instructions using the disassembler.

### Introduction

GNU Compiler Collection (GCC) supports multiple programming languages and processor architectures.

A RISC-V cross compiler generates code for RISC-V processors.

Disassembly converts machine-code instructions into human-readable assembly instructions.

### Check Compiler Installation

```bash
riscv64-unknown-elf-gcc --version
```

### Check Objdump

```bash
riscv64-unknown-elf-objdump --version
```

### Compile the C Program

For an RV64IMAC target using LP64 ABI:

```bash
riscv64-unknown-elf-gcc -O1 -march=rv64imac -mabi=lp64 -o sum.elf sum_1_to_n.c
```

### Generate Assembly Code

```bash
riscv64-unknown-elf-gcc -S -O1 -march=rv64imac -mabi=lp64 sum_1_to_n.c -o sum.s
```

### Generate Object File

```bash
riscv64-unknown-elf-gcc -c -O1 -march=rv64imac -mabi=lp64 sum_1_to_n.c -o sum.o
```

### Disassemble the Object File

```bash
riscv64-unknown-elf-objdump -d sum.o
```

To display source code along with assembly:

```bash
riscv64-unknown-elf-objdump -d -S sum.o
```

### Common RISC-V Instructions

| Instruction | Description |
|---|---|
| ADD | Addition |
| ADDI | Addition with immediate |
| SUB | Subtraction |
| LUI | Load Upper Immediate |
| LW | Load Word |
| SW | Store Word |
| JAL | Jump and Link |
| BEQ | Branch if Equal |

### Expected Observations

- Successful compilation generates an object or executable file.
- Assembly instructions can be inspected.
- Objdump displays machine instructions and their assembly representations.

The exact instructions depend on compiler options and optimization settings.

---

## 4.3 Spike Simulation and Debugging

### Objective

To understand how RISC-V programs are simulated and debugged using the Spike instruction set simulator.

### Introduction

Spike is a RISC-V ISA simulator used to execute RISC-V machine instructions in a simulated processor environment.

It helps developers understand processor execution without requiring physical RISC-V hardware.

### Check Spike Installation

```bash
spike --help
```

### Simulation Process

```text
C Program
    |
    v
RISC-V GCC Compiler
    |
    v
RISC-V Executable
    |
    v
Spike Simulator
    |
    v
Instruction Execution
    |
    v
Debugging and Analysis
```

### Run a RISC-V Program

For a compatible Linux-style executable and Proxy Kernel:

```bash
spike pk sum.elf
```

### Enable Interactive Debugging

```bash
spike -d pk sum.elf
```

### Common Debugging Commands

| Command | Purpose |
|---|---|
| help | Displays debugger commands |
| reg 0 | Displays integer registers |
| rs | Steps one instruction |
| r 0 | Displays register information |
| q | Exits the simulator |

The exact commands can vary depending on the Spike version.

### Instruction Execution Cycle

1. Fetch – Retrieve the instruction.
2. Decode – Identify the operation.
3. Execute – Perform the operation.
4. Memory Access – Access memory if required.
5. Write Back – Store the result in a register.

### Expected Observations

During simulation, observe:

- Program execution.
- Instruction flow.
- Register value changes.
- Program control flow.
- Final program result.

A compatible executable and execution environment are required. Bare-metal programs require an appropriate startup and execution setup.

---

# 5. Integer Number Representation

## 5.1 64-bit Number System for Unsigned Numbers

### Objective

To understand how unsigned integers are represented using a 64-bit binary number system.

### Introduction

A bit is the smallest unit of digital information and can contain either 0 or 1.

Unsigned integers represent only non-negative numbers, including zero.

In a 64-bit unsigned number system, all 64 bits are used to represent the numerical value.

### Range of Unsigned 64-bit Numbers

Total possible combinations:

\[
2^{64}
\]

Minimum value:

\[
0
\]

Maximum value:

\[
2^{64}-1
\]

Range:

```text
0 to 18,446,744,073,709,551,615
```

### Binary Representation

Decimal number: 10

64-bit binary representation:

```text
0000000000000000000000000000000000000000000000000000000000001010
```

### C Programming Example

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    uint64_t num = 100;

    printf("Unsigned number = %" PRIu64 "\n", num);

    return 0;
}
```

### Maximum Unsigned Value

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    uint64_t num = UINT64_MAX;

    printf("Maximum unsigned value = %" PRIu64 "\n", num);

    return 0;
}
```

### Important Characteristics

- Represents non-negative values only.
- Uses all 64 bits for the numerical value.
- Does not reserve a bit for a sign.
- Useful for representing large positive values.

---

## 5.2 64-bit Number System for Signed Numbers

### Objective

To understand how signed integers are represented using a 64-bit binary number system.

### Introduction

Signed integers represent both positive and negative values, including zero.

Modern computer systems commonly use Two's Complement representation for signed integers.

### Two's Complement Representation

Two's complement is a binary representation technique used to represent negative numbers.

In an N-bit signed representation:

- Positive numbers use ordinary binary representation.
- Negative numbers are represented using two's complement.
- The most significant bit indicates the sign.

### Range of Signed 64-bit Numbers

Minimum value:

\[
-2^{63}
\]

Maximum value:

\[
2^{63}-1
\]

Range:

```text
-9,223,372,036,854,775,808
to
 9,223,372,036,854,775,807
```

### Example: Represent -5 Using 8 Bits

Step 1: Convert positive 5 into binary.

```text
00000101
```

Step 2: Invert all bits.

```text
11111010
```

Step 3: Add 1.

```text
11111011
```

Therefore:

```text
-5 = 11111011
```

### C Programming Example

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    int64_t num = -100;

    printf("Signed number = %" PRId64 "\n", num);

    return 0;
}
```

### Important Characteristics

- Supports positive and negative values.
- Uses Two's Complement representation.
- Most significant bit indicates the sign.
- Range is from -2^63 to 2^63 - 1.

---

## 5.3 Lab for Signed and Unsigned Numbers

### Objective

To understand the difference between signed and unsigned integers through C programming examples.

### Difference Between Signed and Unsigned Integers

| Feature | Signed 64-bit | Unsigned 64-bit |
|---|---|---|
| C Data Type | int64_t | uint64_t |
| Size | 64 bits | 64 bits |
| Negative Values | Supported | Not supported |
| Minimum | -2^63 | 0 |
| Maximum | 2^63 - 1 | 2^64 - 1 |
| Representation | Two's Complement | Unsigned Binary |

### C Program

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    int64_t signed_num = -10;
    uint64_t unsigned_num = 10;

    printf("Signed number = %" PRId64 "\n", signed_num);

    printf("Unsigned number = %" PRIu64 "\n", unsigned_num);

    return 0;
}
```

### Expected Output

```text
Signed number = -10
Unsigned number = 10
```

### Understanding Unsigned Underflow

Unsigned integer arithmetic wraps around modulo 2^64.

Example:

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main()
{
    uint64_t num = 0;

    num = num - 1;

    printf("Result = %" PRIu64 "\n", num);

    return 0;
}
```

Expected output:

```text
Result = 18446744073709551615
```

### Understanding Signed and Unsigned Comparison

```c
#include <stdio.h>

int main()
{
    int a = -1;
    unsigned int b = 1;

    if (a < b)
    {
        printf("a is smaller\n");
    }
    else
    {
        printf("b is smaller or equal\n");
    }

    return 0;
}
```

Expected output on common systems with 32-bit int:

```text
b is smaller or equal
```

Explanation:

When a negative signed integer is compared with an unsigned integer of the same rank, the signed value is converted to unsigned under the usual arithmetic conversions. This can produce an unexpected comparison result.

### Observations

- Signed integers represent positive and negative values.
- Unsigned integers represent non-negative values.
- Unsigned arithmetic wraps around.
- Signed and unsigned comparisons require care.
- Data types affect program behavior.

---

# 6. Important Commands Summary

| Command | Purpose |
|---|---|
| `riscv64-unknown-elf-gcc --version` | Check compiler version |
| `riscv64-unknown-elf-objdump --version` | Check Objdump |
| `gcc -S program.c` | Generate assembly using host GCC |
| `riscv64-unknown-elf-gcc -S program.c` | Generate RISC-V assembly |
| `riscv64-unknown-elf-gcc -c program.c` | Generate object file |
| `riscv64-unknown-elf-objdump -d program.o` | Disassemble object file |
| `spike --help` | Check Spike options |
| `spike -d pk program.elf` | Run with interactive debugging |

**Note:** Commands using host GCC are not equivalent to RISC-V cross compilation. Use the RISC-V cross compiler for RISC-V target code.

---

# 7. Tools and Technologies Used

| Tool / Technology | Application |
|---|---|
| C Programming | Writing source programs |
| RISC-V ISA | Processor instruction architecture |
| GNU GCC | Compilation |
| GNU Objdump | Disassembly |
| Spike Simulator | Processor instruction simulation |
| Ubuntu Linux | Development environment |
| Git and GitHub | Version control and documentation |

---

# 8. Key Learning Outcomes

After studying Day 1, I learned:

1. Fundamentals of RISC-V architecture.
2. The concept of Instruction Set Architecture.
3. Differences between RV32 and RV64.
4. RISC-V registers and instruction extensions.
5. Software-to-hardware execution flow.
6. Writing C programs using loops and arithmetic operations.
7. Cross compilation using RISC-V GCC.
8. Generating and analyzing assembly instructions.
9. Using Objdump for disassembly.
10. Understanding Spike simulation and debugging.
11. 64-bit unsigned number representation.
12. 64-bit signed number representation.
13. Two's Complement representation.
14. Differences between signed and unsigned arithmetic.

---

# 9. Conclusion

Day 1 provided an introduction to RISC-V Instruction Set Architecture and the GNU Compiler Toolchain.

I explored the relationship between software and hardware, learned the compilation and disassembly process, and studied the fundamentals of Spike simulation and debugging.

I also learned how signed and unsigned integers are represented using a 64-bit number system.

These concepts provide a foundation for further learning in Computer Architecture, RISC-V Assembly Programming, and Processor Design.

---

# 10. Practical Work and Screenshots

The following practical screenshots can be added after completing the corresponding laboratory exercises:

- C program execution output.
- RISC-V GCC compiler installation and version.
- Compilation process.
- Assembly code generation.
- Objdump disassembly output.
- Spike simulation.
- Spike debugging and register inspection.
- Signed and unsigned number program outputs.

---

**Repository:** Chip-Design-RISC-V  
**Documentation:** Day 1 – Introduction to RISC-V ISA and GNU Compiler Toolchain

*This documentation is maintained as part of my RISC-V and Computer Architecture learning journey.*
