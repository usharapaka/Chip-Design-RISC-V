# Day 2 – Introduction to ABI and Basic Verification Flow

## Overview

**Course:** RISC-V System Design  
**Main Topic:** Introduction to ABI and Basic Verification Flow

### Topics Covered

- SK1 – Application Binary Interface (ABI)
  1. Introduction to Application Binary Interface
  2. Memory Allocation for Double Words
  3. Load, Add and Store Instructions With Example
  4. Concluding 32 Registers and Their Respective ABI Names

- SK2 – Lab Work Using ABI Function Calls
  1. Study New Algorithm for Sum 1 to N Using Assembly
  2. Review Assembly Function Call
  3. Simulate New C Program With Function Call

- SK3 – Basic Verification Flow Using Icarus Verilog
  1. Lab to Run C Program on RISC-V CPU

---

# SK1 – Application Binary Interface (ABI)

## 1. Introduction to Application Binary Interface

ABI stands for **Application Binary Interface**.

It defines the rules that allow compiled programs and functions to communicate with each other.

ABI specifies:
- How function arguments are passed.
- How return values are provided.
- How registers are used.
- How the stack is managed.
- How functions call other functions.
- How data is arranged in memory.

### Difference Between ISA and ABI

| ISA | ABI |
|---|---|
| Instruction Set Architecture | Application Binary Interface |
| Defines processor instructions | Defines software-function interaction rules |
| Includes instructions such as ADD, SUB and LOAD | Defines argument registers, return registers and stack rules |
| Connects software instructions with processor hardware | Allows compiled software components to interact |

## Figure 1

<img width="1658" height="835" alt="Screenshot 2026-12-15 224048" src="https://github.com/user-attachments/assets/d8e53186-9c61-492a-940d-be969096d345" />

## 2. Memory Allocation for Double Words

A double word in a 64-bit RISC-V system contains 64 bits.

### Data Size Representation

| Data Unit | Size |
|---|---:|
| Bit | 1 bit |
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Double Word | 64 bits |

A 64-bit double word occupies 8 bytes in memory.

RISC-V uses byte-addressable memory, which means every byte has its own memory address.

### Memory Alignment

For a naturally aligned double-word access, the memory address should be divisible by 8.

### Load Instructions

| Instruction | Description |
|---|---|
| LB | Load Byte |
| LH | Load Halfword |
| LW | Load Word |
| LD | Load Double Word |

### Store Instructions

| Instruction | Description |
|---|---|
| SB | Store Byte |
| SH | Store Halfword |
| SW | Store Word |
| SD | Store Double Word |

## Figure 2

<img width="1553" height="820" alt="Screenshot 2026-12-15 224134" src="https://github.com/user-attachments/assets/a0e04a5a-3409-4ca3-8fe9-695e987a56a5" />

## 3. Load, Add and Store Instructions With Example

RISC-V assembly instructions can perform arithmetic operations and transfer data between registers and memory.

### Example: Addition of Two Numbers

```asm
.section .text
.globl main

main:
    li t0, 10
    li t1, 20

    add t2, t0, t1

    ret
```

### Explanation

1. `li t0, 10` loads 10 into register t0.
2. `li t1, 20` loads 20 into register t1.
3. `add t2, t0, t1` adds the values in t0 and t1.
4. The result 30 is stored in t2.
5. `ret` returns from the function.

### Load and Store Example

```asm
ld t0, 0(a0)
ld t1, 8(a0)

add t2, t0, t1

sd t2, 16(a0)
```

### Explanation

- `ld` loads double-word data from memory.
- `add` performs addition.
- `sd` stores the result back into memory.

This example demonstrates memory access and arithmetic operations using RV64 instructions.

## Figure 3

<img width="1432" height="817" alt="Screenshot 2026-12-15 224246" src="https://github.com/user-attachments/assets/1b522f46-cc45-48dd-afb8-ad2c8100b61a" />

## 4. Concluding 32 Registers and Their Respective ABI Names

RISC-V provides 32 integer registers, numbered from x0 to x31.

Each register has an ABI name and a specific purpose.

### RISC-V Register Table

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5 | t0 | Temporary register |
| x6 | t1 | Temporary register |
| x7 | t2 | Temporary register |
| x8 | s0 / fp | Saved register / frame pointer |
| x9 | s1 | Saved register |
| x10 | a0 | Function argument / return value |
| x11 | a1 | Function argument / return value |
| x12 | a2 | Function argument |
| x13 | a3 | Function argument |
| x14 | a4 | Function argument |
| x15 | a5 | Function argument |
| x16 | a6 | Function argument |
| x17 | a7 | Function argument |
| x18 | s2 | Saved register |
| x19 | s3 | Saved register |
| x20 | s4 | Saved register |
| x21 | s5 | Saved register |
| x22 | s6 | Saved register |
| x23 | s7 | Saved register |
| x24 | s8 | Saved register |
| x25 | s9 | Saved register |
| x26 | s10 | Saved register |
| x27 | s11 | Saved register |
| x28 | t3 | Temporary register |
| x29 | t4 | Temporary register |
| x30 | t5 | Temporary register |
| x31 | t6 | Temporary register |

### Register Categories

- `zero`: Constant-zero register.
- `ra`: Return address register.
- `sp`: Stack pointer.
- `gp`: Global pointer.
- `tp`: Thread pointer.
- `t0–t6`: Temporary registers.
- `s0–s11`: Saved registers.
- `a0–a7`: Function argument registers.

### Caller-Saved and Callee-Saved Registers

**Caller-saved registers:**
- a0–a7
- t0–t6
- ra

**Callee-saved registers:**
- s0–s11
- sp

The callee must preserve the values of callee-saved registers that it uses. The stack pointer must also follow the ABI alignment requirements.

---
## Figure 4
<img width="1376" height="818" alt="Screenshot 2026-12-15 224327" src="https://github.com/user-attachments/assets/b0e9e9df-1179-417d-b3db-5e286e704263" />

# SK2 – Lab Work Using ABI Function Calls

## 1. Study New Algorithm for Sum 1 to N Using Assembly

### Objective

To implement an assembly function for calculating the sum of numbers and call that function from a C program.

### File 1: `1to9_custom.c`

```c
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 9;

    result = load(0x0, count + 1);

    printf("Sum of number from 1 to %d is %d\n", count, result);

    return 0;
}
```

### Explanation

- `#include <stdio.h>` includes the standard input/output library.
- `extern int load(int x, int y);` declares the assembly function.
- `count = 9` sets the input number.
- `load(0x0, count + 1)` calls the assembly function with two arguments.
- The returned result is stored in `result`.
- `printf()` displays the final sum.

## Figure 5

<img width="1237" height="795" alt="Screenshot 2026-12-15 224412" src="https://github.com/user-attachments/assets/c96f186a-9885-44df-afd0-dab5bc30d58f" />

## 2. Assembly Program – `load.s`

```asm
.section .text
.global load
.type load, @function

load:
    add a4, a0, zero
    add a2, a0, a1
    add a3, a0, zero

loop:
    add a4, a3, a4
    addi a3, a3, 1
    blt a3, a2, loop

    add a0, a4, zero
    ret
```

### Explanation of the Assembly Instructions

| Instruction | Description |
|---|---|
| ADD | Adds two register values |
| ADDI | Adds an immediate value |
| BLT | Branches if the first register is less than the second |
| RET | Returns from a function |
| ZERO | Constant-zero register |

### Working of the Algorithm

1. The function receives two arguments through a0 and a1.
2. The initial accumulator value is stored in a4.
3. The loop adds the current counter value to the accumulator.
4. The counter is incremented using ADDI.
5. BLT checks the loop condition.
6. The final result is moved into a0.
7. RET returns the result to the calling C program.

For the given input:

- First argument = 0
- Second argument = 10
- The loop calculates 0 + 1 + 2 + ... + 9.
- Final result = 45.

Therefore, the program displays the sum of numbers from 1 to 9 as 45. Adding zero does not change the result.

## 3. Review of Assembly Function Call

The RISC-V ABI uses argument registers to pass values between functions.

In the C program:

```c
result = load(0x0, count + 1);
```

The function receives:

| Register | Value |
|---|---|
| a0 | First argument: 0 |
| a1 | Second argument: 10 |
| a0 | Return value: 45 |

### Function Call Flow

```text
C Program
   |
   v
Call load(0, count + 1)
   |
   v
Arguments passed through a0 and a1
   |
   v
Assembly Function: load.s
   |
   v
Loop and Addition
   |
   v
Result stored in a0
   |
   v
Return to C Program
   |
   v
Print the Result
```

## Figure 6
<img width="1917" height="1197" alt="Screenshot 2026-12-14 144605" src="https://github.com/user-attachments/assets/cc013ef8-47ab-46a5-8b09-ddf24ea7a765" />

## 4. Compile the C and Assembly Programs

The screenshots show the following RV64 compilation command:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s
```

### Command Explanation

- `riscv64-unknown-elf-gcc`: RISC-V GCC cross-compiler.
- `-Ofast`: Enables aggressive compiler optimizations.
- `-mabi=lp64`: Uses the LP64 ABI.
- `-march=rv64i`: Targets the RV64I instruction set.
- `-o 1to9_custom.o`: Specifies the output filename.
- `1to9_custom.c`: C source file.
- `load.s`: Assembly source file.

## 5. Run the Program Using Spike

Command:

```bash
spike pk 1to9_custom.o
```

### Observed Output

```text
bbl loader
Sum of number from 1 to 9 is 45
```

### Result

The C program successfully called the assembly function. The assembly function calculated the sum, returned the result through a0, and the C program displayed 45.

## 6. Disassemble the Program

To inspect the generated RISC-V instructions:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o
```

To view the disassembly page by page:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

Press `q` to exit the `less` viewer.

### Purpose of Disassembly

- Understand compiler-generated instructions.
- Inspect function calls.
- Observe register usage.
- Understand how C code is translated into RISC-V instructions.

---

## Figure 7
<img width="1917" height="1198" alt="Screenshot 2026-12-14 144813" src="https://github.com/user-attachments/assets/f88c7329-4565-45d5-89fd-caf3508f76bc" />

# SK3 – Basic Verification Flow Using Icarus Verilog

## 1. Introduction to Basic Verification Flow

Verification is used to check whether a processor design behaves as expected.

In this lab, the PicoRV32 RISC-V processor core is used with a Verilog testbench.

### Tools Used

| Tool | Purpose |
|---|---|
| RISC-V GCC | Compiles C and assembly programs |
| GNU objcopy | Converts executable data into another format |
| Python | Converts generated hexadecimal data |
| Icarus Verilog | Compiles Verilog modules |
| VVP | Runs Verilog simulations |
| GTKWave | Displays waveform files |

## 2. Course Lab Directory

The screenshots show the course repository:

```bash
riscv_workshop_collaterals
```

Navigate to its lab directory:

```bash
cd ~/riscv_workshop_collaterals/labs
```

List the available files:

```bash
ls -ltr
```

### Important Files Observed

| File | Purpose |
|---|---|
| `testbench.v` | Verilog testbench |
| `syscalls.c` | System-call support |
| `start.s` | Startup assembly |
| `start.ld` | Startup linker script |
| `rv32im.sh` | Build and simulation script |
| `riscv.ld` | Linker script |
| `picorv32.v` | PicoRV32 processor RTL |
| `load.s` | Assembly function |
| `hex8tohex32.py` | Hexadecimal conversion script |
| `hello.c` | Example C program |
| `1to9_custom.c` | Custom C program |
| `firmware.elf` | Compiled firmware |
| `firmware.hex` | Hexadecimal firmware |
| `firmware32.hex` | 32-bit hexadecimal memory data |
| `testbench.vvp` | Compiled simulation |

## 3. Understanding the PicoRV32 Processor

PicoRV32 is a small RISC-V processor core written in Verilog.

It can be integrated into hardware designs and simulated using a Verilog testbench.

The lab uses:
- PicoRV32 processor RTL.
- A testbench.
- A clock signal.
- A reset signal.
- Instruction and data memory.
- Firmware generated from the C and assembly programs.

## 4. Understanding the Testbench

The screenshots show portions of the `testbench.v` source code.

### Testbench Code – Visible Portion

```verilog
`timescale 1 ns / 1 ps

`undef VERBOSE_MEM
`undef WRITE_VCD
`undef MEM8BIT

module testbench;

    reg clk = 1;
    reg resetn = 0;
    wire trap;

    always #5 clk = ~clk;

    initial begin
        repeat (100) @(posedge clk);
        resetn <= 1;
    end

    wire mem_valid;
    wire mem_instr;
    reg mem_ready;

    wire [31:0] mem_addr;
    wire [31:0] mem_wdata;
    wire [3:0] mem_wstrb;
    reg [31:0] mem_rdata;

    picorv32 #(
        .COMPRESSED_ISA(1)
    ) uut (
        .clk(clk),
        .resetn(resetn),
        .trap(trap),
        .mem_valid(mem_valid),
        .mem_instr(mem_instr),
        .mem_ready(mem_ready),
        .mem_addr(mem_addr),
        .mem_wdata(mem_wdata),
        .mem_wstrb(mem_wstrb),
        .mem_rdata(mem_rdata)
    );

    localparam MEM_SIZE = 4*1024*1024;

`ifdef MEM8BIT
    reg [7:0] memory [0:MEM_SIZE-1];
    initial $readmemh("firmware.hex", memory);
`else
    reg [31:0] memory [0:MEM_SIZE/4-1];
    initial $readmemh("firmware32.hex", memory);
`endif

endmodule
```

### Testbench Explanation

**Clock Generation**

```verilog
always #5 clk = ~clk;
```

This generates a clock signal that changes every 5 ns.

**Reset Control**

```verilog
initial begin
    repeat (100) @(posedge clk);
    resetn <= 1;
end
```

The processor is held in reset initially. The reset signal is released after 100 positive clock edges.

**Processor Instantiation**

```verilog
picorv32 #(
    .COMPRESSED_ISA(1)
) uut (
    .clk(clk),
    .resetn(resetn),
    .trap(trap)
);
```

This instantiates the PicoRV32 processor.

**Memory Signals**

- `mem_addr`: Memory address.
- `mem_wdata`: Data written to memory.
- `mem_rdata`: Data read from memory.
- `mem_valid`: Indicates a valid memory request.
- `mem_ready`: Indicates that memory is ready.
- `mem_wstrb`: Write strobe signals.
- `trap`: Indicates a processor trap condition.

**Firmware Loading**

```verilog
initial $readmemh("firmware32.hex", memory);
```

This loads the hexadecimal firmware data into the memory array.

## 5. RV32IM Build and Simulation Flow

The PicoRV32 lab uses an RV32IM target, which is different from the earlier RV64 Spike experiment.

The screenshots show the following commands as part of the course build process.

### Compile the C Program

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
```

### Compile the Assembly Program

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.s
```

### Compile the System-Call Support File

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o syscalls.o syscalls.c
```

### Link the Firmware

```bash
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wall -Wextra -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
```

### Build the Startup Program

```bash
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -nostdlib -o start.elf start.s -T start.ld -lstdc++
```

### Convert the Firmware

```bash
riscv64-unknown-elf-objcopy -O verilog start.elf start.tmp
```

The build script also generates firmware data and combines the required hexadecimal files.

### Convert 8-Bit Hex Data to 32-Bit Hex Data

```bash
python3 hex8tohex32.py firmware.hex > firmware32.hex
```

This converts the hexadecimal memory representation into the 32-bit format expected by the testbench configuration.

## 6. Run the Complete Course Script

The course provides a shell script called `rv32im.sh` to automate the build and simulation process.

Navigate to the lab directory:

```bash
cd ~/riscv_workshop_collaterals/labs
```

Make the script executable:

```bash
chmod +x rv32im.sh
```

Run the script:

```bash
./rv32im.sh
```

### Overall Verification Flow

```text
C Program + Assembly Program
           |
           v
      RISC-V GCC
           |
           v
     Object Files
           |
           v
      Linker Script
           |
           v
      Firmware ELF
           |
           v
   Firmware Conversion
           |
           v
    firmware.hex
           |
           v
  firmware32.hex
           |
           v
     PicoRV32 RTL
           |
           v
     Testbench.v
           |
           v
     Icarus Verilog
           |
           v
        VVP
           |
           v
   Simulation Output
```

## 7. Observed Simulation Results

### Spike Simulation

The screenshot shows:

```text
bbl loader
Sum of number from 1 to 9 is 45
```

### PicoRV32 Simulation

The screenshots show output for modified input values, including:

```text
Sum of number from 1 to 3 is 6
TRAP
```

Another run shows:

```text
Sum of number from 1 to 2 is 3
TRAP
```

## Figure 8
<img width="1917" height="1141" alt="Screenshot 2026-12-14 145335" src="https://github.com/user-attachments/assets/59981c77-24ee-4f0f-85a7-af7500553146" />

## Figure 9
<img width="1917" height="1138" alt="Screenshot 2026-12-14 145513" src="https://github.com/user-attachments/assets/f1f0f77d-74a0-448e-b45d-3f160bc02d0a" />

## Figure 10
<img width="1917" height="1141" alt="Screenshot 2026-12-14 145614" src="https://github.com/user-attachments/assets/ab234aaf-b875-4cee-9983-5978bf3565f1" />

## Figure 11
<img width="1917" height="1143" alt="Screenshot 2026-12-14 145850" src="https://github.com/user-attachments/assets/cc69c00f-f9ad-4738-a353-aa9c9067222c" />

## Figure 12
<img width="1917" height="1138" alt="Screenshot 2026-12-14 150002" src="https://github.com/user-attachments/assets/3ab2c5e4-d6d0-4b4d-a898-d08c51cc3ad3" />

## Figure 13
<img width="1917" height="1141" alt="Screenshot 2026-12-14 150148" src="https://github.com/user-attachments/assets/fd236fb9-664e-43d3-9690-55f1c762a8e9" />

## Figure 14
<img width="1917" height="1130" alt="Screenshot 2026-12-14 150249" src="https://github.com/user-attachments/assets/11fb697b-a02d-4df1-a660-1218dda73288" />

## Figure 15
<img width="1917" height="1140" alt="Screenshot 2026-12-14 150441" src="https://github.com/user-attachments/assets/e77029af-f5fe-41af-8d50-75e129026cb7" />

## Figure 16
<img width="1917" height="1128" alt="Screenshot 2026-12-14 150503" src="https://github.com/user-attachments/assets/e19b6f22-258f-4fde-beb8-6d72d04d5f58" />

### Observation

The output shows that the firmware reached the printing stage in these runs.

The `TRAP` message indicates that the processor/testbench reached a trap condition. The trap behavior and expected termination should be checked against the original course testbench before treating it as a complete successful verification result.

---

# Commands Summary

| Operation | Command |
|---|---|
| Navigate to lab directory | `cd ~/riscv_workshop_collaterals/labs` |
| List files | `ls -ltr` |
| Compile RV64 program | `riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s` |
| Run using Spike | `spike pk 1to9_custom.o` |
| Disassemble | `riscv64-unknown-elf-objdump -d 1to9_custom.o` |
| Make script executable | `chmod +x rv32im.sh` |
| Run build script | `./rv32im.sh` |
| Compile Verilog | `iverilog -o testbench.vvp testbench.v picorv32.v` |
| Run simulation | `vvp -N testbench.vvp` |
| View waveform | `gtkwave testbench.vcd` |

---

# Learning Outcomes

After completing Day 2, I learned:

1. The meaning and importance of the Application Binary Interface.
2. The difference between ISA and ABI.
3. How double-word memory operations work.
4. How to identify the 32 RISC-V registers and their ABI names.
5. How function arguments and return values are passed using registers.
6. How to write a simple assembly function.
7. How to call an assembly function from a C program.
8. How to compile C and assembly programs using RISC-V GCC.
9. How to run a RISC-V program using Spike.
10. How to inspect generated instructions using objdump.
11. The basic PicoRV32 processor architecture and testbench flow.
12. How firmware is converted into hexadecimal memory data.
13. How Icarus Verilog and VVP are used for processor simulation.

# Conclusion

Day 2 introduced the Application Binary Interface and its role in communication between software functions. I studied RISC-V registers, memory operations, and function-calling conventions.

I implemented a C program that calls an assembly function to calculate the sum of numbers from 1 to 9. I compiled and executed the program using the RISC-V GCC toolchain and Spike simulator. I also explored disassembly using objdump.

Finally, I studied the basic processor verification flow using the PicoRV32 processor, Icarus Verilog, and VVP. This helped me understand how a compiled RISC-V program can be converted into firmware and tested using processor RTL simulation.

---
