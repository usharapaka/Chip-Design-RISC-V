---

# RV Day 4 - Basic RISC-V CPU Micro-architecture

## Overview

Day 4 focuses on the design and implementation of a basic RISC-V CPU using TL-Verilog and Makerchip IDE.

The main concepts covered are instruction fetch, instruction decoding, register file operations, ALU operations, branch instructions and CPU verification using a testbench.

## Tools Used

- Makerchip IDE
- TL-Verilog (TLV)
- Verilator Simulator
- RISC-V RV32I Instruction Set Architecture

---

## RV-D4SK1 - Introduction to Simple RISC-V Micro-architecture

### RV_D4SK1_L1_Micro-architecture of Single Cycle RISC-V CPU

A single-cycle RISC-V CPU performs the operations required for an instruction within one clock cycle.

The major components of the processor are:

- Program Counter (PC)
- Instruction Memory
- Instruction Decoder
- Register File
- Arithmetic Logic Unit (ALU)
- Branch Control Logic
- Write Back Unit

### Basic CPU Architecture

```text
Program Counter
      |
      v
Instruction Memory
      |
      v
Instruction Decoder
      |
      v
Register File Read
      |
      v
     ALU
      |
      v
Register File Write
```

### CPU Architecture

<!-- Add RISC-V CPU architecture screenshot here -->

### RV_D4SK1_L2_Starting Point Code for RISC-V Labs Part-1

The starting-point code provides the basic structure required to implement a RISC-V processor in Makerchip.

The following TL-Verilog template is used for the labs.

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
\TLV
   |cpu
      @0
         $reset = *reset;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```
#### Output
#### Diagram 
<img width="1917" height="1140" alt="Screenshot 2026-12-27 121033" src="https://github.com/user-attachments/assets/67bf8915-59d3-4925-9d36-55dd6a20343c" />

#### Diagram
<img width="1917" height="1137" alt="Screenshot 2026-12-27 121539" src="https://github.com/user-attachments/assets/028db278-7f08-4a5d-8768-24823899395a" />

### RV_D4SK1_L3_Starting Point Code for RISC-V Labs Part-2

The processor is implemented step by step by adding the required functional units.

The implementation includes:

- Program Counter
- Instruction Fetch
- Instruction Decode
- Register File Read
- ALU
- Register File Write
- Branch Instructions
- Testbench

The original workshop provides M4 macros for instruction memory, register files and CPU visualization.

The M5 implementation used in these labs implements the required logic directly to avoid external M4 library dependencies.

#### Output
#### Diagram
<img width="1917" height="1138" alt="Screenshot 2026-12-27 122600" src="https://github.com/user-attachments/assets/d60e3689-74a2-406e-8882-444e4a3ba7c7" />

#### Waveform
<img width="1917" height="1145" alt="Screenshot 2026-12-27 122950" src="https://github.com/user-attachments/assets/95a4ac94-7896-415c-95b9-b7a1645a78d7" />

#### Viz
<img width="1905" height="1147" alt="Screenshot 2026-12-27 122702" src="https://github.com/user-attachments/assets/2d04294e-b113-4c5f-b2af-fea209d0aa17" />

---

## RV-D4SK2 - Fetch and Decode

### RV_D4SK2_L1_Implementation Plan and Lab for PC

#### Lab: Next PC

The Program Counter stores the address of the instruction.

Since every RV32I instruction occupies 4 bytes, the PC is incremented by 4 for each instruction.

During reset, the PC is initialized to zero.

#### TL-Verilog Code

```verilog
|cpu
   @0
      $reset = *reset;

      $pc[31:0] = >>1$reset ? 32'd0 : >>1$inc_pc;

      $inc_pc[31:0] = $pc + 32'd4;
```

#### Expected Output

| Clock Cycle | PC Value |
|---|---|
| 1 | 0 |
| 2 | 4 |
| 3 | 8 |
| 4 | 12 |
| 5 | 16 |
| 6 | 20 |

#### Output

#### Diagram
<img width="1916" height="1138" alt="Screenshot 2026-12-27 130225" src="https://github.com/user-attachments/assets/8dd5f321-9219-4872-b715-aee58cf012c2" />

#### Waveform
<img width="1916" height="1142" alt="Screenshot 2026-12-27 130247" src="https://github.com/user-attachments/assets/ab36e346-e6ff-4cf9-9839-00d98940de49" />

### RV_D4SK2_L2_Lab For Instruction Fetch Logic

#### Lab: Instruction Fetch

Instruction fetch reads a 32-bit instruction from instruction memory using the Program Counter.

The instruction memory is enabled after reset.

The original workshop uses the instruction memory macro:

```verilog
m4+imem(@1)
```

In the self-contained M5 implementation, instruction memory is implemented directly.

#### TL-Verilog Code

```verilog
@1
   $imem_rd_en = !$reset;

   $imem_rd_addr[2:0] = $pc[4:2];

   $imem_rd_data[31:0] =
      ($imem_rd_addr == 3'd0) ? 32'h00000533 :
      ($imem_rd_addr == 3'd1) ? 32'h00050733 :
      ($imem_rd_addr == 3'd2) ? 32'h00A50613 :
      ($imem_rd_addr == 3'd3) ? 32'h000506B3 :
      ($imem_rd_addr == 3'd4) ? 32'h00E68733 :
      ($imem_rd_addr == 3'd5) ? 32'h00168693 :
      ($imem_rd_addr == 3'd6) ? 32'hFEC6CCE3 :
                               32'h00070533;

   $instr[31:0] = $imem_rd_en ?
                  $imem_rd_data : 32'b0;
```

#### Instruction Memory

| PC Address | Instruction |
|---|---|
| 0 | ADD |
| 4 | ADD |
| 8 | ADDI |
| 12 | ADD |
| 16 | ADD |
| 20 | ADDI |
| 24 | BLT |
| 28 | ADD |

#### Output

#### Diagram 
<img width="1917" height="1145" alt="Screenshot 2026-12-27 155322" src="https://github.com/user-attachments/assets/5e2c7ca6-87ce-4719-868b-f22e1b0de1fc" />

#### Waveform
<img width="1917" height="1142" alt="Screenshot 2026-12-27 155333" src="https://github.com/user-attachments/assets/df29f1c3-e328-4323-ab73-93a7e25987b8" />

#### Viz
<img width="1917" height="1138" alt="Screenshot 2026-12-27 155248" src="https://github.com/user-attachments/assets/d2253e4b-6237-4199-a594-3d6ecac20c47" />

### RV_D4SK2_L3_Lab For RV Instruction Types IRSBJU Decode Logic

RISC-V instructions are classified into six basic instruction formats.

| Type | Description | Example |
|---|---|---|
| R | Register Type | ADD, SUB |
| I | Immediate Type | ADDI, LW |
| S | Store Type | SW |
| B | Branch Type | BEQ, BLT |
| J | Jump Type | JAL |
| U | Upper Immediate Type | LUI, AUIPC |

Instruction types are identified using bits `[6:2]` of the instruction.

#### TL-Verilog Code

```verilog
$is_i_instr = ($instr[6:2] ==? 5'b0000x) ||
              ($instr[6:2] ==? 5'b001x0) ||
              ($instr[6:2] == 5'b11001) ||
              ($instr[6:2] == 5'b11100);

$is_r_instr = ($instr[6:2] == 5'b01011) ||
              ($instr[6:2] ==? 5'b011x0) ||
              ($instr[6:2] == 5'b10100);

$is_s_instr = $instr[6:2] ==? 5'b0100x;

$is_b_instr = $instr[6:2] == 5'b11000;

$is_j_instr = $instr[6:2] == 5'b11011;

$is_u_instr = $instr[6:2] ==? 5'b0x101;
```

#### Output
#### Diagram
<img width="1917" height="1141" alt="Screenshot 2026-12-27 213057" src="https://github.com/user-attachments/assets/20f0379c-615d-44a9-8d92-413bb3fb5869" />

#### Waveform
<img width="1917" height="1140" alt="Screenshot 2026-12-27 213114" src="https://github.com/user-attachments/assets/75b2c8cc-4c35-4d2a-87b8-1080eb5ac91e" />

### RV_D4SK2_L4_Lab For Instruction Immediate Decode Logic For RV-ISBUJ

Immediate decoding extracts the immediate value from an instruction according to its instruction format.

The immediate value is extended or arranged into a 32-bit value.

#### TL-Verilog Code

```verilog
$imm[31:0] =
   $is_i_instr ?
      {{21{$instr[31]}}, $instr[30:20]} :

   $is_s_instr ?
      {{21{$instr[31]}}, $instr[30:25],
        $instr[11:7]} :

   $is_b_instr ?
      {{20{$instr[31]}}, $instr[7],
        $instr[30:25], $instr[11:8], 1'b0} :

   $is_u_instr ?
      {$instr[31:12], 12'b0} :

   $is_j_instr ?
      {{12{$instr[31]}}, $instr[19:12],
        $instr[20], $instr[30:21], 1'b0} :

   32'b0;
```

#### Immediate Types

| Instruction Type | Immediate Size |
|---|---|
| I-Type | 12 bits |
| S-Type | 12 bits |
| B-Type | 13 bits |
| U-Type | 20 bits shifted left by 12 |
| J-Type | 21 bits |
| R-Type | No immediate |

#### Output
#### Diagram
<img width="1917" height="1142" alt="Screenshot 2026-12-27 213924" src="https://github.com/user-attachments/assets/8456a67c-5539-42eb-a7c2-e38d2f0bc21c" />

#### Waveform
<img width="1917" height="1136" alt="Screenshot 2026-12-27 213940" src="https://github.com/user-attachments/assets/8dc1c294-a33f-443c-9be9-b12021d44d55" />

### RV_D4SK2_L5_Lab To Decode Other Fields of Instructions For RV-ISBUJ

The instruction decoder extracts the required fields from a 32-bit RISC-V instruction.

#### Instruction Fields

| Field | Bit Position | Description |
|---|---|---|
| funct7 | [31:25] | Function code |
| rs2 | [24:20] | Source register 2 |
| rs1 | [19:15] | Source register 1 |
| funct3 | [14:12] | Function code |
| rd | [11:7] | Destination register |
| opcode | [6:0] | Operation code |

#### TL-Verilog Code

```verilog
$funct7[6:0] = $instr[31:25];

$rs2[4:0] = $instr[24:20];

$rs1[4:0] = $instr[19:15];

$funct3[2:0] = $instr[14:12];

$rd[4:0] = $instr[11:7];

$opcode[6:0] = $instr[6:0];
```

#### Output
#### Diagram
<img width="1917" height="1143" alt="Screenshot 2026-12-27 214206" src="https://github.com/user-attachments/assets/07db6d88-0522-4d3d-8f3e-3b0862437cc9" />

#### Waveform
<img width="1917" height="1136" alt="Screenshot 2026-12-27 214226" src="https://github.com/user-attachments/assets/86a3139d-4f76-4ead-98df-6af6e2894f32" />

### RV_D4SK2_L6_Lab To Decode Instruction Field Based on Instr Type RV-ISBUJ

Not all instruction fields are valid for every instruction type.

Validity conditions are used to identify meaningful fields.

#### TL-Verilog Code

```verilog
$rs1_valid = $is_r_instr || $is_i_instr ||
             $is_s_instr || $is_b_instr;

$rs2_valid = $is_r_instr || $is_s_instr ||
             $is_b_instr;

$rd_valid = $is_r_instr || $is_i_instr ||
            $is_u_instr || $is_j_instr;

$funct3_valid = $is_r_instr || $is_i_instr ||
                $is_s_instr || $is_b_instr;

$funct7_valid = $is_r_instr;

?$rs1_valid
   $rs1[4:0] = $instr[19:15];

?$rs2_valid
   $rs2[4:0] = $instr[24:20];

?$rd_valid
   $rd[4:0] = $instr[11:7];

?$funct3_valid
   $funct3[2:0] = $instr[14:12];

?$funct7_valid
   $funct7[6:0] = $instr[31:25];

$opcode[6:0] = $instr[6:0];
```

#### Instruction Field Validity

| Field | R | I | S | B | U | J |
|---|---|---|---|---|---|---|
| rs1 | Yes | Yes | Yes | Yes | No | No |
| rs2 | Yes | No | Yes | Yes | No | No |
| rd | Yes | Yes | No | No | Yes | Yes |
| funct3 | Yes | Yes | Yes | Yes | No | No |
| funct7 | Yes | No | No | No | No | No |
| opcode | Yes | Yes | Yes | Yes | Yes | Yes |

#### Output
#### Diagram
<img width="1877" height="1141" alt="Screenshot 2026-12-27 214533" src="https://github.com/user-attachments/assets/ba4c5c11-b3f5-46b6-b369-b4d604001157" />

#### Waveform
<img width="1917" height="1137" alt="Screenshot 2026-12-27 214642" src="https://github.com/user-attachments/assets/92cdf745-7929-463c-8cab-fcea360c7a23" />

### RV_D4SK2_L7_Lab To Decode Individual Instruction

Individual instructions are decoded using opcode, funct3 and the relevant funct7 bits.

The following eight instructions are implemented in this lab:

- BEQ
- BNE
- BLT
- BGE
- BLTU
- BGEU
- ADD
- ADDI

#### TL-Verilog Code

```verilog
$dec_bits[10:0] =
   {$instr[30], $instr[14:12], $opcode};

$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;

$is_add = ($dec_bits == 11'b0_000_0110011) &&
          ($instr[31:25] == 7'b0000000);

$is_addi = $dec_bits ==? 11'bx_000_0010011;
```

#### Instruction Decode Table

| Instruction | funct3 | Opcode |
|---|---|---|
| BEQ | 000 | 1100011 |
| BNE | 001 | 1100011 |
| BLT | 100 | 1100011 |
| BGE | 101 | 1100011 |
| BLTU | 110 | 1100011 |
| BGEU | 111 | 1100011 |
| ADD | 000 | 0110011 |
| ADDI | 000 | 0010011 |

#### Output
#### Diagram 
<img width="1910" height="1140" alt="Screenshot 2026-12-27 214930" src="https://github.com/user-attachments/assets/b89793dd-b63a-4d1b-a07a-2d3447ef1d69" />

#### Waveform
<img width="1911" height="1141" alt="Screenshot 2026-12-27 214950" src="https://github.com/user-attachments/assets/de207afc-8219-4e76-8640-a482f8f81f04" />

---

## RV-D4SK3 - RISC-V Control Logic

### RV_D4SK3_L1_Lab For Register File Read Part-1

The RISC-V register file consists of 32 registers, each having a width of 32 bits.

The register file supports:

- Two read ports
- One write port
- 32-bit register values
- 5-bit register addresses

The original workshop uses the register file macro:

```verilog
m4+rf(@1, @1)
```

#### Register File Read Inputs

```verilog
$rf_rd_en1 = $rs1_valid && !$reset;

$rf_rd_en2 = $rs2_valid && !$reset;

$rf_rd_index1[4:0] = $instr[19:15];

$rf_rd_index2[4:0] = $instr[24:20];
```

#### Register File Read Outputs

```verilog
$rf_rd_data1[31:0] =
   $rf_rd_en1 ?
   /xreg[$rf_rd_index1]>>1$value : 32'b0;

$rf_rd_data2[31:0] =
   $rf_rd_en2 ?
   /xreg[$rf_rd_index2]>>1$value : 32'b0;
```

During the lab reset, registers are initialized to their index values for easy simulation and debugging.

| Register | Initial Value |
|---|---|
| x0 | 0 |
| x1 | 1 |
| x5 | 5 |
| x10 | 10 |
| x31 | 31 |

#### Output
#### Diagram
<img width="1917" height="1185" alt="Screenshot 2026-12-27 215533" src="https://github.com/user-attachments/assets/02ea3bc7-6621-49ec-a9b9-577927c7e7c7" />

#### Waveform
<img width="1917" height="1137" alt="Screenshot 2026-12-27 215604" src="https://github.com/user-attachments/assets/dbb46c44-83a5-4c0b-a060-79ef62520f2f" />

### RV_D4SK3_L2_Lab For Register File Read Part-2

The register file outputs are connected to the source operands of the ALU.

#### TL-Verilog Code

```verilog
$src1_value[31:0] = $rf_rd_data1;

$src2_value[31:0] = $rf_rd_data2;
```

The ALU uses these source values to perform arithmetic and comparison operations.

#### Output
#### Diagram
<img width="1917" height="1141" alt="Screenshot 2026-12-27 220411" src="https://github.com/user-attachments/assets/35fb7581-597c-46c2-83c2-1c470032a83d" />

#### Waveform
<img width="1915" height="1140" alt="Screenshot 2026-12-27 220433" src="https://github.com/user-attachments/assets/873cf798-63a9-4923-bee4-14966fe7dc4d" />

### RV_D4SK3_L3_Lab For ALU Operations For ADD/ADDI

The Arithmetic Logic Unit performs arithmetic and logical operations.

In this lab, ADD and ADDI instructions are implemented.

- ADD performs addition of two source register values.
- ADDI performs addition of a source register value and an immediate value.

#### TL-Verilog Code

```verilog
$result[31:0] =
   $is_addi ? $src1_value + $imm :
   $is_add  ? $src1_value + $src2_value :
              32'bx;
```

#### Operation Table

| Instruction | Operation |
|---|---|
| ADD | Source 1 + Source 2 |
| ADDI | Source 1 + Immediate |

#### Expected Example

| Instruction | Inputs | Result |
|---|---|---|
| ADD | 5 + 3 | 8 |
| ADDI | 5 + 10 | 15 |

#### Output
#### Diagram
<img width="1917" height="1141" alt="Screenshot 2026-12-27 220630" src="https://github.com/user-attachments/assets/5b6eefb6-726c-43af-8af4-be511b19aa7b" />

#### Waveform
<img width="1917" height="1143" alt="Screenshot 2026-12-27 220642" src="https://github.com/user-attachments/assets/e4d1e42d-0810-4d6a-9c20-2a92f472c428" />

### RV_D4SK3_L4_Lab For Register File Write

The result generated by the ALU is written into the destination register.

The register write operation is enabled only for supported instructions with a valid destination register.

Register x0 is always zero in RISC-V, so writing to x0 must be disabled.

#### TL-Verilog Code

```verilog
$rf_wr_en = !$reset && $rd_valid &&
            ($instr[11:7] != 5'd0) &&
            ($is_add || $is_addi);

$rf_wr_index[4:0] = $instr[11:7];

$rf_wr_data[31:0] = $result;
```

#### Register Write Signals

| Signal | Description |
|---|---|
| rf_wr_en | Register write enable |
| rf_wr_index | Destination register address |
| rf_wr_data | Data written into register |

#### Output
#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-27 220834" src="https://github.com/user-attachments/assets/999d4147-cfb0-4f5e-86ba-3802e7de30d7" />

#### Waveform
<img width="1917" height="1145" alt="Screenshot 2026-12-27 220847" src="https://github.com/user-attachments/assets/b6c227b7-8703-4314-adca-567fadf872f9" />

### RV_D4SK3_L5_Concept of Array And Register File Details

Arrays are used to represent multiple registers in a register file.

Each register has a unique index and stores a 32-bit value.

The following hierarchy is placed inside the `cpu` pipeline at the same hierarchical level as the pipeline stage declarations.

#### TL-Verilog Code

```verilog
/xreg[31:0]
   @1
      $wr = |cpu$rf_wr_en &&
            (|cpu$rf_wr_index == #xreg) &&
            (#xreg != 0);

      $value[31:0] =
         (#xreg == 0) ? 32'b0 :
         |cpu$reset ? #xreg :
         $wr ? |cpu$rf_wr_data :
               >>1$value;
```

#### Register File Characteristics

- Number of registers: 32
- Register width: 32 bits
- Total register storage: 1024 bits
- Number of read ports: 2
- Number of write ports: 1
- Register x0 always contains zero

### RV_D4SK3_L6_Lab For Implementing Branch Instructions

Branch instructions are used to change the normal flow of instruction execution.

The branch decision is made by comparing two source register values.

#### Branch Instructions

| Instruction | Condition |
|---|---|
| BEQ | Equal |
| BNE | Not equal |
| BLT | Signed less than |
| BGE | Signed greater than or equal |
| BLTU | Unsigned less than |
| BGEU | Unsigned greater than or equal |

#### TL-Verilog Code

```verilog
$taken_br =
   $is_beq ?
      ($src1_value == $src2_value) :

   $is_bne ?
      ($src1_value != $src2_value) :

   $is_blt ?
      (($src1_value < $src2_value) ^
       ($src1_value[31] != $src2_value[31])) :

   $is_bge ?
      (($src1_value >= $src2_value) ^
       ($src1_value[31] != $src2_value[31])) :

   $is_bltu ?
      ($src1_value < $src2_value) :

   $is_bgeu ?
      ($src1_value >= $src2_value) :

   1'b0;
```

When the branch condition is satisfied, the branch taken signal becomes 1. Otherwise, it becomes 0.

#### Output
#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-27 221120" src="https://github.com/user-attachments/assets/970bf50b-4465-4786-89e1-328195756fe3" />

#### Waveform
<img width="1917" height="1140" alt="Screenshot 2026-12-27 221136" src="https://github.com/user-attachments/assets/fa3c3125-edcc-43bf-8674-3a719041ffd2" />

### RV_D4SK3_L7_Lab For Completing Branch Instruction Implementation

The branch target address is calculated by adding the immediate offset to the current Program Counter.

#### Branch Target Calculation

```verilog
@1
   $br_tgt_pc[31:0] = $pc + $imm;
```

The Program Counter is updated based on the branch decision.

#### Updated Program Counter

```verilog
@0
   $reset = *reset;

   $pc[31:0] = >>1$reset ? 32'd0 :
               >>1$taken_br ? >>1$br_tgt_pc :
                              >>1$inc_pc;

   $inc_pc[31:0] = $pc + 32'd4;
```

#### Program Counter Conditions

| Condition | Next PC |
|---|---|
| Reset | 0 |
| Branch Taken | PC + Immediate |
| Branch Not Taken | PC + 4 |

### RV_D4SK3_L8_Lab To Create Simple Testbench

A testbench is used to verify the functionality of the RISC-V processor.

The processor executes a program to calculate the sum of integers from 1 to 9.

The final result is stored in register x10.

#### Assembly Program

```assembly
ADD  x10, x0, x0
ADD  x14, x10, x0
ADDI x12, x10, 10
ADD  x13, x10, x0

loop:
ADD  x14, x13, x14
ADDI x13, x13, 1
BLT  x13, x12, loop

ADD  x10, x14, x0
```

#### Instruction Memory for Final CPU

```verilog
$imem_rd_data[31:0] =
   ($pc == 32'd0)  ? 32'h00000533 :
   ($pc == 32'd4)  ? 32'h00050733 :
   ($pc == 32'd8)  ? 32'h00A50613 :
   ($pc == 32'd12) ? 32'h000506B3 :
   ($pc == 32'd16) ? 32'h00E68733 :
   ($pc == 32'd20) ? 32'h00168693 :
   ($pc == 32'd24) ? 32'hFEC6CCE3 :
   ($pc == 32'd28) ? 32'h00070533 :
                    32'h00000013;
```

Unused instruction addresses return a NOP instruction instead of repeating the program.

#### Testbench Code

Replace the previous simulation pass condition with the following logic inside stage `@1` of the CPU pipeline.

```verilog
*passed = |cpu/xreg[10]>>5$value ==
          (1+2+3+4+5+6+7+8+9);

*failed = !*passed && (*cyc_cnt > 100);
```

#### Expected Calculation

```text
1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45
```

#### Expected Simulation Result

| Parameter | Expected Value |
|---|---|
| Destination Register | x10 |
| Decimal Result | 45 |
| Hexadecimal Result | 0000002D |
| Simulation Status | PASS |

#### Output 
#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-27 221352" src="https://github.com/user-attachments/assets/2105f240-cc20-407c-913b-201c69258acc" />

#### Waveform
<img width="1917" height="1136" alt="Screenshot 2026-12-27 221401" src="https://github.com/user-attachments/assets/85f8cb91-b179-4160-bd85-fc75d1d9ea4a" />

---

## Learning Outcomes

- Understanding single-cycle RISC-V CPU micro-architecture.
- Implementing a 32-bit Program Counter.
- Understanding instruction memory and instruction fetch.
- Decoding R, I, S, B, J and U instruction formats.
- Extracting immediate values from instructions.
- Decoding individual instruction fields.
- Implementing register file read and write operations.
- Designing ALU operations for ADD and ADDI.
- Understanding register arrays and hierarchy.
- Implementing conditional branch instructions.
- Calculating branch target addresses.
- Verifying CPU functionality using a testbench.

## Conclusion

Day 4 provided practical knowledge of designing a basic RISC-V CPU using TL-Verilog and Makerchip IDE.

The processor design includes instruction fetching, instruction decoding, register file operations, arithmetic operations and branch control.

The final testbench is intended to verify processor functionality by checking whether the sum of integers from 1 to 9 is correctly stored in register x10.

These concepts provide the foundation for implementing a complete pipelined RISC-V processor in Day 5.

## References

- [Makerchip IDE](https://makerchip.com/)
- [VLSI System Design](https://www.vlsisystemdesign.com/)
- [RISC-V MYTH Workshop](https://github.com/stevehoover/RISC-V_MYTH_Workshop)

---
