# Chip Design – RISC-V

This repository documents my day-wise learning journey in RISC-V Architecture, Computer Architecture, GNU Compiler Toolchain, Assembly Language Programming, and Digital Design Verification.

It contains theoretical concepts, practical lab exercises, programs, simulation experiments, and learning notes covered during the RISC-V training.

## Quick Navigation

| Day | Topic | Documentation |
|---|---|---|
| Day 1 | Introduction to RISC-V ISA and GNU Compiler Toolchain | [Explore Day 1](./RV%20Day%201) |
| Day 2 | Introduction to ABI and Basic Verification Flow | [Explore Day 2](./RV%20Day%202) |
| Day 3 | Digital Logic with TL-Verilog and Makerchip | [Explore Day 3](./RV%20Day%203) |
| Day 4 | Basic RISC-V CPU Micro-architecture | [Explore Day 4](./RV%20Day%204) |
| Day 5 | Complete Pipelined RISC-V CPU Micro-architecture | [Explore Day 5](./RV%20Day%205) |

## Learning Progress

### RV Day 1 – Introduction to RISC-V ISA and GNU Compiler Toolchain

- Introduction to RISC-V ISA
- From Applications to Hardware
- RISC-V GNU Compiler Toolchain
- C Program to Compute Sum from 1 to N
- RISC-V GCC Compilation and Disassembly
- Spike Simulation and Debugging
- 64-bit Signed and Unsigned Number Representation

[Go to Day 1 Documentation →](./RV%20Day%201/)

### RV Day 2 – Introduction to ABI and Basic Verification Flow

- Application Binary Interface (ABI)
- Memory Allocation for Double Words
- Load, Add and Store Instructions
- RISC-V 32 Registers and ABI Names
- Assembly Function Calls
- Sum from 1 to N Using Assembly
- Simulation of C Programs with Function Calls
- Basic Verification Flow Using Icarus Verilog

[Go to Day 2 Documentation →](./RV%20Day%202/)

### RV Day 3 – Digital Logic with TL-Verilog and Makerchip

- Introduction to TL-Verilog and Makerchip IDE
- Combinational Logic and Basic Logic Gates
- Multiplexer and Vector Implementation
- Combinational Calculator
- Sequential Logic and Counter Design
- Sequential Calculator
- Pipelined Logic and Retiming
- Error Conditions in Computation Pipeline
- 2-Cycle Calculator
- Validity and Valid When Conditions
- Pythagorean Calculator and Total Distance
- Calculator with Single-Value Memory
- Hierarchical Design in TL-Verilog

[Go to Day 3 Documentation →](./RV%20Day%203)

### RV Day 4 – Basic RISC-V CPU Micro-architecture

- Single-Cycle RISC-V CPU Micro-architecture
- Program Counter (PC) Implementation
- Instruction Fetch Logic
- RISC-V Instruction Types Decode
- Instruction Immediate Decode
- Instruction Field Decode and Validity
- Individual Instruction Decoding
- Register File Read Operations
- ALU Operations for ADD and ADDI
- Register File Write Operations
- Register File Arrays and Hierarchy
- Branch Instruction Implementation
- Branch Target Address Calculation
- Simple Testbench and CPU Verification

[Go to Day 4 Documentation →](./RV%20Day%204)

### RV Day 5 – Complete Pipelined RISC-V CPU Micro-architecture

- Introduction to Pipeline Hazards
- Control Flow and Read After Write Hazards
- 3-Cycle Valid Signal Implementation
- 3-Cycle RISC-V CPU Design
- Distribution of Logic Across Pipeline Stages
- Register File Bypass and Data Forwarding
- Branch Hazard Handling
- Complete Instruction Decoding
- Complete ALU Implementation
- Load Instruction Redirection
- Delayed Load Data Write-Back
- Data Memory Integration
- Load and Store Instructions
- JAL and JALR Jump Instructions
- Final Pipelined CPU Design and Verification

[Go to Day 5 Documentation →](./RV%20Day%205)

---

---


## Assignment 2 - Student-ID-Based Pipelined Arithmetic Using TL-Verilog

### Overview

Designed and simulated a two-stage pipelined arithmetic circuit using TL-Verilog in Makerchip IDE.

- **Student ID:** 104D18
- **Arithmetic Operation:** Y = (A + B + C) × D
- **Pipeline Depth:** 2 Stages
- **Valid Condition:** Accept input every clock cycle
- **Expected Output:** 448
- **Simulation Output:** 448 (0x1C0)

### Assignment Documentation

[View Complete Assignment 2](./TL-Verilog-Assignment-2/README.md)

---

## Tools and Technologies

- RISC-V GNU Compiler Toolchain
- Spike RISC-V ISA Simulator
- GCC
- C Programming
- RISC-V Assembly Language
- Icarus Verilog
- GTKWave
- Linux / Ubuntu
- Git and GitHub

## Learning Objectives

- Understand RISC-V Instruction Set Architecture.
- Understand how software interacts with hardware.
- Learn registers, memory, and number representation.
- Practice C and RISC-V Assembly programming.
- Learn compilation, disassembly, and simulation.
- Understand ABI and function calling conventions.
- Explore basic hardware verification using Verilog.

## About the Author

**Rapaka Usha**

GitHub: [@usharapaka](https://github.com/usharapaka)

---
