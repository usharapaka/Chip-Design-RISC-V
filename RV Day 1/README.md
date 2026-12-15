# RISC-V Workshop

# Day 1 - Introduction to RISC-V ISA and GNU Compiler Toolchain

## Overview

Day 1 of the RISC-V workshop focuses on understanding the fundamentals of the RISC-V Instruction Set Architecture (ISA), the GNU compiler toolchain, Spike simulation, assembly-level debugging, and signed and unsigned integer representation.

The practical sessions were performed using Ubuntu in Oracle VirtualBox.

## Tools Used

- Ubuntu Linux
- Oracle VirtualBox
- GCC Compiler
- RISC-V GNU Compiler Toolchain
- Spike RISC-V ISA Simulator
- Proxy Kernel (PK)
- Vim Editor
- RISC-V Objdump

---

# RV-D1SK1 - Introduction to RISC-V Basic Keywords

## RV-D1SK1-L1 - Introduction

RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) design principles.

An Instruction Set Architecture acts as an interface between software and hardware. It defines the instructions that a processor can understand and execute.

### Key Features of RISC-V

- Open-standard instruction set architecture.
- Simple and modular instruction set.
- Supports 32-bit and 64-bit architectures.
- Extensible architecture.
- Suitable for embedded systems and general-purpose processors.

### Basic RISC-V Terminology

| Term | Description |
|---|---|
| ISA | Instruction Set Architecture |
| RISC | Reduced Instruction Set Computer |
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| ABI | Application Binary Interface |
| GCC | GNU Compiler Collection |
| Spike | RISC-V ISA Simulator |

---

## Figure 1

<img width="1522" height="845" alt="Screenshot 2026-12-15 220834" src="https://github.com/user-attachments/assets/a969c607-e20f-45d8-b852-f221234ee164" />

## RV-D1SK1-L2 - From Apps to Hardware

Applications written in high-level programming languages cannot be directly understood by the processor. They must be translated into machine instructions.

### Software to Hardware Flow

```mermaid
graph TD
    A[Application Software] --> B[System Software]
    B --> C[Compiler]
    C --> D[Assembly Instructions]
    D --> E[Assembler]
    E --> F[Machine Code]
    F --> G[Processor Hardware]
```

### Components of the Flow

- **Application Software:** Programs written using high-level languages such as C and C++.
- **System Software:** Provides services and interfaces required by applications.
- **Compiler:** Converts high-level source code into assembly instructions.
- **Assembler:** Converts assembly instructions into machine code.
- **Linker:** Combines object files and required libraries into an executable.
- **ISA:** Defines the interface between software and processor hardware.
- **Hardware:** Executes the machine instructions.

RISC-V provides a standard instruction set that enables communication between software and hardware.

---
## Figure 2
<img width="1506" height="850" alt="Screenshot 2026-12-15 220912" src="https://github.com/user-attachments/assets/2ac84fc6-92b4-4e74-a2b6-11ef2bcdd390" />

## Figure 3
<img width="1462" height="842" alt="Screenshot 2026-12-15 220931" src="https://github.com/user-attachments/assets/3feb7c67-36e3-4eb4-bd3f-584520b36a7d" />

## RV-D1SK1-L3 - Detailed Description of Course Content

The Day 1 workshop covers the following concepts:

- Fundamentals of RISC-V ISA.
- Understanding the software-to-hardware flow.
- Writing and executing C programs.
- Cross-compilation using the RISC-V GNU toolchain.
- Understanding RISC-V assembly instructions.
- Simulation using Spike.
- Debugging and register-level analysis.
- Understanding signed and unsigned integer representation.

---

## Figure 4

<img width="1532" height="842" alt="Screenshot 2026-12-15 221022" src="https://github.com/user-attachments/assets/5d59f7f1-67ee-4849-9196-d06f0523084c" />

# RV-D1SK2 - Labwork for RISC-V Software Toolchain

## RV-D1SK2-L1 - C Program to Compute Sum From 1 to N

### Aim

To write a C program that calculates the sum of natural numbers from 1 to N and execute it using the native GCC compiler.

### C Program

File name: `sum1ton.c`

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n = 100;

    for(i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### Compilation and Execution

```bash
gcc sum1ton.c
./a.out
```

### Output for N = 5

```text
sum of numbers from 1 to 5 is 15
```

### Output for N = 100

```text
sum of numbers from 1 to 100 is 5050
```

### Lab Screenshots

#### C Program Execution for N = 5

![Sum from 1 to 5]

<img width="1917" height="1141" alt="Screenshot 2026-12-13 190208" src="https://github.com/user-attachments/assets/4dd5bd12-8fd4-4a88-af6d-539038b7019f" />


#### C Program Execution for N = 100

![Sum from 1 to 100]

<img width="1917" height="1138" alt="Screenshot 2026-12-13 190441" src="https://github.com/user-attachments/assets/e797f207-7014-417f-bd22-c665fcf4562b" />

### Observation

The program successfully calculates the sum of natural numbers using a for loop.

The result can be verified using the mathematical formula:

Sum = N × (N + 1) / 2

For N = 100:

Sum = 100 × 101 / 2 = 5050

---

## RV-D1SK2-L2 - RISC-V GCC Compile and Disassemble

### Aim

To cross-compile the C program for the RISC-V architecture and analyze the generated assembly instructions.

### RISC-V Compilation Using -O1

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

### RISC-V Compilation Using -Ofast

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

### Description of Compiler Options

| Option | Description |
|---|---|
| riscv64-unknown-elf-gcc | RISC-V cross-compiler |
| -O1 | Enables basic compiler optimizations |
| -Ofast | Enables aggressive compiler optimizations |
| -mabi=lp64 | Specifies the 64-bit integer ABI |
| -march=rv64i | Specifies the RV64I base integer architecture |
| -o | Specifies the output file name |

### Checking the Generated File

```bash
ls -ltr sum1ton.o
```

Although the output file uses the `.o` extension, it is a linked executable because the compilation command does not use the `-c` option.

### Compilation Screenshot

![RISC-V Compilation]

<img width="1916" height="1195" alt="Screenshot 2026-12-13 192043" src="https://github.com/user-attachments/assets/4ad9f600-6d9b-431b-ad3c-0ab4c9637680" />

### Disassembling the Executable

The objdump utility is used to convert machine instructions into readable assembly instructions.

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

Search for the main function by typing:

```text
/main
```

### Disassembly of Main Function

![RISC-V Main Disassembly]

<img width="1917" height="1133" alt="Screenshot 2026-12-13 191941" src="https://github.com/user-attachments/assets/535bce01-8ef8-4c73-ad0a-1210fbe9775e" />

### Assembly Instructions Observed

| Address | Instruction | Description |
|---|---|---|
| 100b0 | lui a2,0x1 | Loads upper immediate into a2 |
| 100b4 | lui a0,0x21 | Loads upper immediate into a0 |
| 100b8 | addi sp,sp,-16 | Allocates stack space |
| 100bc | addi a2,a2,954 | Adds immediate value to a2 |
| 100c0 | li a1,100 | Loads the value 100 into a1 |
| 100c4 | addi a0,a0,384 | Calculates the format string address |
| 100c8 | sd ra,8(sp) | Stores the return address on the stack |
| 100cc | jal ra,1040c | Calls the printf function |
| 100d0 | ld ra,8(sp) | Restores the return address |
| 100d4 | li a0,0 | Sets the return value to zero |
| 100d8 | addi sp,sp,16 | Restores the stack pointer |
| 100dc | ret | Returns from the function |

### Additional Disassembly

![Additional Assembly Instructions]

<img width="1917" height="1198" alt="Screenshot 2026-12-13 192107" src="https://github.com/user-attachments/assets/cc149a04-d22d-4bbd-ad69-0bb88d3a33e5" />

### Observation

The compiler generates RISC-V assembly instructions from the C source code.

With aggressive optimization, the compiler evaluates the sum during compilation because N is a constant.

The generated instructions load the result directly instead of executing the original loop.

The value loaded into register a2 is:

```text
0x1000 + 954 = 5050
```

This demonstrates compiler optimization and constant folding.

---

## RV-D1SK2-L3 - Spike Simulation and Debug

### Aim

To execute the RISC-V executable using the Spike simulator and analyze register values through instruction-level debugging.

### Spike Simulator

Spike is a functional RISC-V ISA simulator that allows RISC-V programs to be executed without physical RISC-V hardware.

### Executing the Program

```bash
spike pk sum1ton.o
```

### Output

```text
bbl loader
sum of numbers from 1 to 100 is 5050
```

### Debug Mode

```bash
spike -d pk sum1ton.o
```

### Debug Commands

| Command | Description |
|---|---|
| until pc 0 100b0 | Executes until the specified program counter address |
| reg 0 a2 | Displays the value of register a2 |
| reg 0 a0 | Displays the value of register a0 |
| reg 0 sp | Displays the stack pointer |
| Enter | Executes the next instruction |
| q | Exits the simulator |

### Debugging Register a2

```text
(spike) until pc 0 100b0
(spike) reg 0 a2
0x0000000000000000
```

Execute the next instruction:

```assembly
lui a2,0x1
```

Check the register value again:

```text
(spike) reg 0 a2
0x0000000000001000
```

### Debugging Register a0

Execute the following instruction:

```assembly
lui a0,0x21
```

Register value after execution:

```text
(spike) reg 0 a0
0x0000000000021000
```

### Debugging the Stack Pointer

Before executing the instruction:

```text
(spike) reg 0 sp
0x0000003ffffffb50
```

Instruction:

```assembly
addi sp,sp,-16
```

After executing the instruction:

```text
(spike) reg 0 sp
0x0000003ffffffb40
```

The stack pointer is decremented by 16 bytes to allocate stack space.

### Register Analysis

| Register | Before Execution | After Execution |
|---|---|---|
| a2 | 0x0000000000000000 | 0x0000000000001000 |
| a0 | Not recorded | 0x0000000000021000 |
| sp | 0x0000003ffffffb50 | 0x0000003ffffffb40 |

### Lab Screenshots

#### Spike Simulation and Register Debugging

Spike Simulation

<img width="1075" height="1138" alt="Screenshot 2026-12-13 194051" src="https://github.com/user-attachments/assets/6e6cfb79-7865-4a05-a33e-ba4d99bd11bd" />

#### Stack Pointer and Register Analysis

Spike Debugging

<img width="1075" height="1138" alt="Screenshot 2026-12-13 194051" src="https://github.com/user-attachments/assets/0d9397eb-1d7e-4073-ad75-44d6fda361de" />

### Observation

The Spike simulator successfully executes the RISC-V program and produces the same result as the native GCC compiler.

Instruction-level debugging helps in understanding register operations, stack allocation, and the execution of RISC-V assembly instructions.

---

# RV-D1SK3 - Integer Number Representation

## RV-D1SK3-L1 - 64-bit Number System for Unsigned Numbers

An unsigned integer represents only non-negative numbers.

In a 64-bit unsigned number system, all 64 bits are used to represent the numerical value.

### General Formula

For an N-bit unsigned integer:

Minimum value = 0

Maximum value = 2^N - 1

### Unsigned Number Representation

| Number of Bits | Minimum Value | Maximum Value |
|---|---:|---:|
| 8-bit | 0 | 255 |
| 16-bit | 0 | 65535 |
| 32-bit | 0 | 4294967295 |
| 64-bit | 0 | 18446744073709551615 |

### 64-bit Unsigned Range

Minimum value:

```text
0
```

Maximum value:

```text
2^64 - 1 = 18446744073709551615
```

Hexadecimal representation of the maximum value:

```text
0xFFFFFFFFFFFFFFFF
```

---

## RV-D1SK3-L2 - 64-bit Number System for Signed Numbers

Signed integers can represent both positive and negative numbers.

RISC-V uses two's complement representation for signed integers.

In a 64-bit signed integer, the most significant bit indicates the sign.

- MSB = 0 indicates a non-negative number.
- MSB = 1 indicates a negative number.

### General Formula

For an N-bit signed integer:

Minimum value = -2^(N-1)

Maximum value = 2^(N-1) - 1

### Signed Number Representation

| Number of Bits | Minimum Value | Maximum Value |
|---|---:|---:|
| 8-bit | -128 | 127 |
| 16-bit | -32768 | 32767 |
| 32-bit | -2147483648 | 2147483647 |
| 64-bit | -9223372036854775808 | 9223372036854775807 |

### 64-bit Signed Range

Maximum value:

```text
2^63 - 1 = 9223372036854775807
```

Minimum value:

```text
-2^63 = -9223372036854775808
```

### Hexadecimal Representation

| Value | Hexadecimal Representation |
|---|---|
| Maximum signed value | 0x7FFFFFFFFFFFFFFF |
| Minimum signed value | 0x8000000000000000 |
| Zero | 0x0000000000000000 |
| -1 | 0xFFFFFFFFFFFFFFFF |

---

## RV-D1SK3-L3 - Lab for Signed and Unsigned Numbers

### Experiment 1 - Unsigned 64-bit Integer

### Aim

To determine the maximum value represented by an unsigned long long integer.

### Original C Program

File name: `unsignedHighest.c`

```c
#include <stdio.h>
#include <math.h>

int main()
{
    unsigned long long int max =
        (unsigned long long int)(pow(2,64)-1);

    printf("highest number represented by unsigned long long int is %llu\n", max);

    return 0;
}
```

### Compilation

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
```

### Execution

```bash
spike pk unsignedHighest.o
```

### Observed Output

```text
bbl loader
highest number represented by unsigned long long int is 18446744073709551615
```

### Lab Screenshots

#### Unsigned Integer C Program

Unsigned Integer Program
<img width="1908" height="1196" alt="Screenshot 2026-12-13 203840" src="https://github.com/user-attachments/assets/bb03272c-7966-437c-9c2a-a18a6798bc6b" />

#### Maximum Unsigned Integer Output

Unsigned Integer Output

<img width="1916" height="1195" alt="Screenshot 2026-12-13 205047" src="https://github.com/user-attachments/assets/999c86a6-aa4d-4519-b775-ac9b9d94f0b3" />

### Testing Different Powers of 2

Different exponent values were tested to understand integer representation and conversion behavior.

Unsigned Integer Experiment
<img width="1917" height="1198" alt="Screenshot 2026-12-13 205401" src="https://github.com/user-attachments/assets/3ba09695-64a9-4430-8b38-584ba9ae1131" />

Different Integer Outputs

<img width="963" height="1198" alt="Screenshot 2026-12-13 210450" src="https://github.com/user-attachments/assets/91411a10-26ae-4a18-a06f-e421c688fa4e" />

For a 10-bit unsigned number:

```text
2^10 - 1 = 1023
```

The maximum value represented by a 64-bit unsigned integer is:

```text
18446744073709551615
```

### Limitation of the Original Program

The pow() function returns a floating-point value of type double.

A double cannot precisely represent every 64-bit integer. Therefore, the expression pow(2,64)-1 may be rounded to 2^64, which is outside the range of an unsigned long long integer.

Converting an out-of-range floating-point value into an integer results in undefined behavior in C.

Although the observed output matches the expected maximum value, this method is not reliable.

### Corrected C Program

```c
#include <stdio.h>
#include <limits.h>

int main()
{
    unsigned long long int max = ULLONG_MAX;

    printf("Highest unsigned long long int: %llu\n", max);

    return 0;
}
```

### Expected Output

```text
Highest unsigned long long int: 18446744073709551615
```

---

### Experiment 2 - Signed 64-bit Integer

### Aim

To determine the maximum and minimum values represented by a signed long long integer.

### Original C Program

File name: `signedHighest.c`

```c
#include <stdio.h>
#include <math.h>

int main()
{
    long long int max = (int)(pow(2,63)-1);
    long long int min = (int)(pow(2,63)*-1);

    printf("highest number represented by long long int is %lld\n", max);

    printf("lowest number represented by long long int is %lld\n", min);

    return 0;
}
```

### Compilation

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
```

### Execution

```bash
spike pk signedHighest.o
```

### Observed Output

```text
bbl loader
highest number represented by long long int is 2147483647
lowest number represented by long long int is -2147483648
```

### Lab Screenshots

#### Signed Integer C Program

Signed Integer Program

<img width="960" height="1140" alt="Screenshot 2026-12-13 211236" src="https://github.com/user-attachments/assets/f7bd7248-172f-4ede-b2ab-bfc06dd183ca" />

#### Signed Integer Output

Signed Integer Output

<img width="958" height="1197" alt="Screenshot 2026-12-13 211348" src="https://github.com/user-attachments/assets/a2e41ad4-f58a-4278-b1d7-8bef58626e5f" />


### Error Analysis

The observed output corresponds to the limits of a 32-bit signed integer instead of a 64-bit signed integer.

The original program explicitly converts the floating-point result into an int using the (int) typecast.

Under the LP64 ABI:

- int is 32 bits.
- long is 64 bits.
- long long is 64 bits.
- Pointers are 64 bits.

The conversion to int occurs before assigning the result to the long long variable.

Since the floating-point values exceed the range of int, the conversion has undefined behavior.

The observed 32-bit boundary values are therefore not the correct limits of a signed 64-bit integer.

### Corrected C Program

```c
#include <stdio.h>
#include <limits.h>

int main()
{
    long long int max = LLONG_MAX;
    long long int min = LLONG_MIN;

    printf("Highest signed long long int: %lld\n", max);

    printf("Lowest signed long long int: %lld\n", min);

    return 0;
}
```

### Expected Output After Correction

```text
Highest signed long long int: 9223372036854775807
Lowest signed long long int: -9223372036854775808
```

The corrected program uses the standard integer limit macros defined in limits.h.

---

## Comparison of Signed and Unsigned 64-bit Integers

| Parameter | Signed Integer | Unsigned Integer |
|---|---|---|
| Size | 64 bits | 64 bits |
| Minimum Value | -9223372036854775808 | 0 |
| Maximum Value | 9223372036854775807 | 18446744073709551615 |
| Negative Numbers | Supported | Not supported |
| printf Format | %lld | %llu |
| Maximum Limit Macro | LLONG_MAX | ULLONG_MAX |

---

# Day 1 Learning Outcomes

After completing the Day 1 workshop, I gained an understanding of:

- Fundamentals of the RISC-V Instruction Set Architecture.
- The relationship between application software and processor hardware.
- Compilation and execution of C programs using GCC.
- Cross-compilation using the RISC-V GNU compiler toolchain.
- Compiler optimization techniques.
- Disassembly of RISC-V executables.
- Spike simulation and instruction-level debugging.
- Register operations and stack pointer manipulation.
- Signed and unsigned integer representation.
- Two's complement representation.
- Typecasting and floating-point precision limitations.
- Standard integer limits in C.

---

# Conclusion

Day 1 of the RISC-V workshop provided a foundation in RISC-V architecture and the GNU software toolchain.

The hands-on experiments helped me understand how a high-level C program is compiled into RISC-V machine instructions and executed using the Spike simulator.

Register-level debugging provided practical knowledge of instruction execution and stack operations.

The signed and unsigned integer experiments demonstrated the importance of data types, integer representation, typecasting, and numerical precision in computer architecture.

---
