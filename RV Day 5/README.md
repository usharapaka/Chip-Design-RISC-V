---

# RV Day 5 - Complete Pipelined RISC-V CPU Micro-architecture

## Overview

Day 5 focuses on the implementation of a pipelined RISC-V CPU using TL-Verilog and Makerchip IDE.

The main concepts covered are CPU pipelining, pipeline hazards, register file bypass, branch prediction recovery, complete instruction decoding, ALU operations, load/store instructions, data memory and jump instructions.

## Tools Used

- Makerchip IDE
- TL-Verilog (TLV)
- Verilator Simulator
- SandPiper Compiler
- RISC-V RV32I Instruction Set Architecture

---

## RV-D5SK1 - Pipelining the CPU

### RV_D5SK1_L1_Introduction To Control Flow Hazard And Read After Write Hazard

Pipelining improves processor performance by allowing multiple instructions to execute simultaneously in different pipeline stages.

However, overlapping instructions can introduce pipeline hazards.

#### Types of Pipeline Hazards

| Hazard | Description |
|---|---|
| Structural Hazard | Multiple instructions require the same hardware resource |
| Data Hazard | An instruction depends on the result of another instruction |
| Control Hazard | A branch or jump changes the instruction execution path |

#### Read After Write (RAW) Hazard

A RAW hazard occurs when an instruction attempts to read a register before the previous instruction has written its result into that register.

Example:

```assembly
ADD x5, x1, x2
ADD x6, x5, x3
```

The second instruction depends on the result of the first instruction.

#### Solutions

- Register file bypass
- Data forwarding
- Pipeline stalls
- Instruction invalidation

#### Output

<img width="1525" height="851" alt="image" src="https://github.com/user-attachments/assets/e185eaf0-602c-4f9c-a78a-bcdfa2581b3a" />

---

### RV_D5SK1_L2_Lab To Create 3-Cycle Valid Signal

#### Lab: 3-Cycle Valid Signal

A validity signal is generated once every three clock cycles to provide sufficient time for instruction execution.

The start signal generates the first valid pulse after reset.

#### TL-Verilog Code

```verilog
|cpu
   @0
      $reset = *reset;

      $start = >>1$reset && !$reset;

      $valid = $reset ? 1'b0 :
               $start ? 1'b1 :
                        >>3$valid;
```

#### Signal Description

| Signal | Description |
|---|---|
| reset | Initializes the CPU |
| start | Generates the first valid pulse |
| valid | Indicates a valid instruction |
| >>3$valid | Repeats validity every three cycles |

#### Expected Waveform

| Cycle | Reset | Start | Valid |
|---|---|---|---|
| 1 | 1 | 0 | 0 |
| 2 | 1 | 0 | 0 |
| 3 | 0 | 1 | 1 |
| 4 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 |
| 6 | 0 | 0 | 1 |
| 7 | 0 | 0 | 0 |
| 8 | 0 | 0 | 0 |
| 9 | 0 | 0 | 1 |

#### Output
#### Diagram 
<img width="1917" height="1141" alt="Screenshot 2026-12-28 210620" src="https://github.com/user-attachments/assets/5843ed37-88bf-4556-ba41-e0ab24b28849" />

#### Waveform
<img width="1917" height="1142" alt="Screenshot 2026-12-28 210643" src="https://github.com/user-attachments/assets/a616be90-1089-4444-814c-610fe7569918" />

---

### RV_D5SK1_L3_Lab To Code 3-Cycle RISC-V To Take Care Of Invalid Cycles

#### Lab: 3-Cycle RISC-V

The RISC-V CPU is modified to execute one valid instruction every three clock cycles.

Invalid instructions must not modify the register file or redirect the Program Counter.

#### Program Counter

```verilog
@0
   $pc[31:0] =
      ($reset || $start) ? 32'd0 :
      !$valid ? >>1$pc :
      >>3$valid_taken_br ? >>3$br_tgt_pc :
                           >>3$inc_pc;

   $inc_pc[31:0] = $pc + 32'd4;
```

#### Valid Branch Signal

```verilog
$valid_taken_br = $valid && $taken_br;
```

#### Register File Write Enable

```verilog
$rf_wr_en = $valid && !$reset &&
            $rd_valid &&
            ($instr[11:7] != 5'd0) &&
            ($is_add || $is_addi);
```

#### Expected Result

- One valid instruction executes every three cycles.
- Invalid instructions do not modify registers.
- Invalid branch instructions do not redirect the PC.
- The sum of integers from 1 to 9 is expected to be 45.

#### Output

#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-28 211601" src="https://github.com/user-attachments/assets/ffeffa08-d850-46ab-83d1-671764936c37" />

#### Waveform 
<img width="1915" height="1142" alt="Screenshot 2026-12-28 211619" src="https://github.com/user-attachments/assets/1eefcfb5-d54a-4343-a6dc-4f192e48ad87" />

---

### RV_D5SK1_L4_Lab To Modify 3-Cycle RISC-V To Distribute Logic

The processor logic is distributed across multiple pipeline stages to reduce the amount of combinational logic in a single stage.

#### Pipeline Stages

| Stage | Operation |
|---|---|
| @0 | Program Counter and validity |
| @1 | Instruction fetch and decode |
| @2 | Register file read and branch target calculation |
| @3 | ALU, branch decision and register file write |

#### TL-Verilog Structure

```verilog
|cpu
   @0
      $reset = *reset;
      $inc_pc[31:0] = $pc + 32'd4;

   @1
      $instr[31:0] = $imem_rd_data;

      $opcode[6:0] = $instr[6:0];

   @2
      $src1_value[31:0] = $rf_rd_data1;
      $src2_value[31:0] = $rf_rd_data2;

      $br_tgt_pc[31:0] = $pc + $imm;

   @3
      $result[31:0] =
         $is_addi ? $src1_value + $imm :
         $is_add  ? $src1_value + $src2_value :
                    32'b0;
```

#### Advantages

- Reduced critical path.
- Improved timing performance.
- Better organization of processor logic.
- Foundation for overlapping instruction execution.

  
---

## RV-D5SK2 - Solutions to Pipeline Hazards

### RV_D5SK2_L1_Lab For Register File Bypass To Address Rd-After-Wr Hazard

#### Lab: Register File Bypass

Register file bypass solves the Read After Write hazard by forwarding the previous instruction result directly to the current instruction.

This avoids waiting for the result to become available in the register file.

#### Register File Read

```verilog
@2
   $rf_rd_en1 = $rs1_valid && !$reset;
   $rf_rd_en2 = $rs2_valid && !$reset;

   $rf_rd_index1[4:0] = $instr[19:15];
   $rf_rd_index2[4:0] = $instr[24:20];

   $rf_rd_data1[31:0] =
      $rf_rd_en1 ?
      /xreg[$rf_rd_index1]>>2$value : 32'b0;

   $rf_rd_data2[31:0] =
      $rf_rd_en2 ?
      /xreg[$rf_rd_index2]>>2$value : 32'b0;
```

#### Register File Bypass Conditions

```verilog
$rs1_bypass =
   $rf_rd_en1 &&
   >>1$rf_wr_en &&
   (>>1$rf_wr_index == $rf_rd_index1);

$rs2_bypass =
   $rf_rd_en2 &&
   >>1$rf_wr_en &&
   (>>1$rf_wr_index == $rf_rd_index2);
```

#### Bypass Multiplexer

```verilog
$src1_value[31:0] =
   $rs1_bypass ? >>1$result : $rf_rd_data1;

$src2_value[31:0] =
   $rs2_bypass ? >>1$result : $rf_rd_data2;
```

The multiplexer selects the previous ALU result whenever a register dependency is detected.

#### Output

#### Waveform 
<img width="1916" height="1143" alt="Screenshot 2026-12-28 212340" src="https://github.com/user-attachments/assets/8aa85f12-9f94-4859-8e82-8cd76fa7433b" />

---

### RV_D5SK2_L2_Lab For Branches To Correct The Branch Target Path

#### Lab: Branches

Branch instructions introduce control hazards because they can change the normal instruction execution sequence.

When a valid branch is taken, the next two instructions in the wrong execution path are invalidated.

The fixed three-cycle validity pattern is replaced with branch-based validity.

#### Updated Program Counter

```verilog
@0
   $pc[31:0] =
      ($reset || >>1$reset) ? 32'd0 :
      >>3$valid_taken_br ? >>3$br_tgt_pc :
                           >>1$inc_pc;

   $inc_pc[31:0] = $pc + 32'd4;
```

#### Branch Hazard Handling

```verilog
@3
   $valid = !$reset &&
            !(>>1$valid_taken_br ||
              >>2$valid_taken_br);

   $valid_taken_br = $valid && $taken_br;
```

#### Branch Target Address

```verilog
@2
   $br_tgt_pc[31:0] = $pc + $imm;
```

#### Expected Instruction Sequence

| Instruction | Validity |
|---|---|
| Taken Branch | Valid |
| Wrong-path Instruction 1 | Invalid |
| Wrong-path Instruction 2 | Invalid |
| Branch Target Instruction | Valid |

#### Output
#### Diagram
<img width="1912" height="1141" alt="Screenshot 2026-12-28 212904" src="https://github.com/user-attachments/assets/f2ebca33-5d8b-4247-9075-e792bd9807a2" />

#### Waveform
<img width="1917" height="1137" alt="Screenshot 2026-12-28 212931" src="https://github.com/user-attachments/assets/a9e7e549-47d5-4558-9001-b90eec0c3fa4" />

---

### RV_D5SK2_L3_Lab To Complete Instruction Decode Except Fence, Ecall, Ebreak

#### Lab: Complete Instruction Decode

The instruction decoder is extended to identify the remaining RV32I instructions.

All load instructions are grouped using a single load signal for the simplified workshop CPU.

#### Decode Bits

```verilog
$dec_bits[10:0] =
   {$instr[30], $instr[14:12], $opcode};
```

#### Upper Immediate Instructions

```verilog
$is_lui   = $opcode == 7'b0110111;
$is_auipc = $opcode == 7'b0010111;
```

#### Jump Instructions

```verilog
$is_jal  = $opcode == 7'b1101111;
$is_jalr = $dec_bits ==? 11'bx_000_1100111;
```

#### Branch Instructions

```verilog
$is_beq  = $dec_bits ==? 11'bx_000_1100011;
$is_bne  = $dec_bits ==? 11'bx_001_1100011;
$is_blt  = $dec_bits ==? 11'bx_100_1100011;
$is_bge  = $dec_bits ==? 11'bx_101_1100011;
$is_bltu = $dec_bits ==? 11'bx_110_1100011;
$is_bgeu = $dec_bits ==? 11'bx_111_1100011;
```

#### Load and Store Instructions

```verilog
$is_load = $opcode == 7'b0000011;

$is_sb = $dec_bits ==? 11'bx_000_0100011;
$is_sh = $dec_bits ==? 11'bx_001_0100011;
$is_sw = $dec_bits ==? 11'bx_010_0100011;
```

#### Immediate Instructions

```verilog
$is_addi  = $dec_bits ==? 11'bx_000_0010011;
$is_slti  = $dec_bits ==? 11'bx_010_0010011;
$is_sltiu = $dec_bits ==? 11'bx_011_0010011;
$is_xori  = $dec_bits ==? 11'bx_100_0010011;
$is_ori   = $dec_bits ==? 11'bx_110_0010011;
$is_andi  = $dec_bits ==? 11'bx_111_0010011;
```

#### Immediate Shift Instructions

```verilog
$is_slli = $dec_bits == 11'b0_001_0010011;
$is_srli = $dec_bits == 11'b0_101_0010011;
$is_srai = $dec_bits == 11'b1_101_0010011;
```

#### Register Instructions

```verilog
$is_add = ($dec_bits == 11'b0_000_0110011) &&
          ($instr[31:25] == 7'b0000000);

$is_sub  = $dec_bits == 11'b1_000_0110011;
$is_sll  = $dec_bits == 11'b0_001_0110011;
$is_slt  = $dec_bits == 11'b0_010_0110011;
$is_sltu = $dec_bits == 11'b0_011_0110011;
$is_xor  = $dec_bits == 11'b0_100_0110011;
$is_srl  = $dec_bits == 11'b0_101_0110011;
$is_sra  = $dec_bits == 11'b1_101_0110011;
$is_or   = $dec_bits == 11'b0_110_0110011;
$is_and  = $dec_bits == 11'b0_111_0110011;
```

#### Instruction Categories

| Category | Instructions |
|---|---|
| Arithmetic | ADD, ADDI, SUB |
| Logical | AND, ANDI, OR, ORI, XOR, XORI |
| Comparison | SLT, SLTI, SLTU, SLTIU |
| Shift | SLL, SLLI, SRL, SRLI, SRA, SRAI |
| Branch | BEQ, BNE, BLT, BGE, BLTU, BGEU |
| Jump | JAL, JALR |
| Upper Immediate | LUI, AUIPC |
| Load | Common load decoder |
| Store | SB, SH, SW |

The simplified decoder does not implement illegal instruction detection.

#### Output
#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-28 213327" src="https://github.com/user-attachments/assets/4a75b354-dbb0-40f7-aa98-f674ad727a1d" />

#### Waveform
<img width="1917" height="1142" alt="Screenshot 2026-12-28 213346" src="https://github.com/user-attachments/assets/fc7798f6-9c0d-41ca-8929-44f8effe8775" />

---

### RV_D5SK2_L4_Lab To Code Complete ALU

#### Lab: Complete ALU

The Arithmetic Logic Unit is extended to support arithmetic, logical, shift, comparison and upper immediate operations.

#### Intermediate Comparison Results

```verilog
$sltu_rslt[31:0] =
   {31'b0, ($src1_value < $src2_value)};

$sltiu_rslt[31:0] =
   {31'b0, ($src1_value < $imm)};

$slt_rslt[31:0] =
   ($src1_value[31] == $src2_value[31]) ?
   $sltu_rslt : {31'b0, $src1_value[31]};

$slti_rslt[31:0] =
   ($src1_value[31] == $imm[31]) ?
   $sltiu_rslt : {31'b0, $src1_value[31]};
```

#### Arithmetic Right Shift

```verilog
$sra_rslt[63:0] =
   {{32{$src1_value[31]}}, $src1_value}
   >> $src2_value[4:0];

$srai_rslt[63:0] =
   {{32{$src1_value[31]}}, $src1_value}
   >> $imm[4:0];
```

#### Complete ALU Code

```verilog
$result[31:0] =
   $is_addi  ? $src1_value + $imm :
   $is_andi  ? $src1_value & $imm :
   $is_ori   ? $src1_value | $imm :
   $is_xori  ? $src1_value ^ $imm :

   $is_slli  ? $src1_value << $imm[4:0] :
   $is_srli  ? $src1_value >> $imm[4:0] :
   $is_srai  ? $srai_rslt[31:0] :

   $is_add   ? $src1_value + $src2_value :
   $is_sub   ? $src1_value - $src2_value :
   $is_and   ? $src1_value & $src2_value :
   $is_or    ? $src1_value | $src2_value :
   $is_xor   ? $src1_value ^ $src2_value :

   $is_sll   ? $src1_value << $src2_value[4:0] :
   $is_srl   ? $src1_value >> $src2_value[4:0] :
   $is_sra   ? $sra_rslt[31:0] :

   $is_slt   ? $slt_rslt :
   $is_sltu  ? $sltu_rslt :
   $is_slti  ? $slti_rslt :
   $is_sltiu ? $sltiu_rslt :

   $is_lui   ? {$imm[31:12], 12'b0} :
   $is_auipc ? $pc + $imm :
   $is_jal   ? $pc + 32'd4 :
   $is_jalr  ? $pc + 32'd4 :
               32'b0;
```

#### ALU Operations

| Instruction | Operation |
|---|---|
| ADD | Addition |
| SUB | Subtraction |
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise XOR |
| SLL | Logical left shift |
| SRL | Logical right shift |
| SRA | Arithmetic right shift |
| SLT | Signed comparison |
| SLTU | Unsigned comparison |
| LUI | Load upper immediate |
| AUIPC | Add upper immediate to PC |
| JAL/JALR | Generate return address |

#### Output
#### Diagram
<img width="1917" height="1142" alt="Screenshot 2026-12-28 213818" src="https://github.com/user-attachments/assets/71ab7cfb-3299-4527-a3a0-64c2acf2e012" />

#### Waveform 
<img width="1917" height="1145" alt="Screenshot 2026-12-28 213835" src="https://github.com/user-attachments/assets/d7f98071-79dc-426b-8be9-0912a3b7533b" />

---

## RV-D5SK3 - Load/Store Instructions and Completing RISC-V CPU

### RV_D5SK3_L1_Introduction To Load Store Instructions And Lab To Redirect Loads

#### Lab: Redirect Loads

Load instructions read data from memory and transfer it to a destination register.

Since memory access requires additional pipeline stages, the instructions immediately following a load are invalidated and fetched again.

#### Load Validity Signal

```verilog
$valid_load = $valid && $is_load;
```

#### Updated Validity Logic

```verilog
@3
   $valid = !$reset &&
            !(>>1$valid_taken_br ||
              >>2$valid_taken_br ||
              >>1$valid_load ||
              >>2$valid_load);
```

#### Program Counter with Load Redirection

```verilog
@0
   $pc[31:0] =
      ($reset || >>1$reset) ? 32'd0 :
      >>3$valid_taken_br ? >>3$br_tgt_pc :
      >>3$valid_load ? >>3$inc_pc :
                       >>1$inc_pc;
```

After a valid load instruction, the Program Counter returns to the instruction following the load.

#### Output
#### Diagram
<img width="1917" height="1140" alt="Screenshot 2026-12-28 214247" src="https://github.com/user-attachments/assets/f0faf705-f750-4339-af92-319f3ce7efaa" />

#### Waveform
<img width="1917" height="1136" alt="Screenshot 2026-12-28 214301" src="https://github.com/user-attachments/assets/009f071d-37bb-48fd-907c-48ebd9094b19" />

---

### RV_D5SK3_L2_Lab To Load Data From Memory To Register File

#### Lab: Load Data

The ALU calculates the effective memory address for load and store instructions.

The loaded data becomes available at stage @5 and is written into the destination register using delayed write-back logic.

#### Effective Address Calculation

The following condition is added to the beginning of the existing ALU result expression.

```verilog
$result[31:0] =
   ($is_load || $is_s_instr || $is_addi) ?
                $src1_value + $imm :

   $is_add ? $src1_value + $src2_value :
             32'b0;
```

The remaining ALU operations from the previous lab are retained in the complete program.

#### Delayed Load Write-Back

```verilog
@3
   $load_wb = >>2$valid_load;

   $load_wb_rd[4:0] = >>2$instr[11:7];
```

#### Register File Write Enable

```verilog
$rf_wr_en = !$reset &&
            (($load_wb &&
              ($load_wb_rd != 5'd0)) ||
             ($valid && $rd_valid &&
              $alu_valid && !$is_load &&
              ($instr[11:7] != 5'd0)));
```

#### Register File Write Index MUX

```verilog
$rf_wr_index[4:0] =
   $load_wb ? $load_wb_rd : $instr[11:7];
```

#### Register File Write Data MUX

```verilog
$rf_wr_data[31:0] =
   $load_wb ? >>2$ld_data : $result;
```

#### Updated Register File Bypass

The bypass multiplexer forwards actual register write data instead of only the ALU result.

```verilog
$src1_value[31:0] =
   $rs1_bypass ? >>1$rf_wr_data : $rf_rd_data1;

$src2_value[31:0] =
   $rs2_bypass ? >>1$rf_wr_data : $rf_rd_data2;
```

#### Temporary Load Data

```verilog
@5
   $ld_data[31:0] =
      ($result == 32'd16) ? 32'd123 : 32'd0;
```

Temporary data is used to test load write-back before integrating actual data memory.

#### Expected Output

| Register | Expected Value |
|---|---|
| x17 | 123 |
| x18 | 123 |

#### Output
#### Diagram
<img width="1917" height="1136" alt="Screenshot 2026-12-28 214617" src="https://github.com/user-attachments/assets/41a02bcf-00d9-4bf6-924e-11193882215b" />

#### Waveform
<img width="1917" height="1141" alt="Screenshot 2026-12-28 214637" src="https://github.com/user-attachments/assets/46ef42bd-fc7b-4bea-ae38-f9d371c4ff7a" />

---

### RV_D5SK3_L3_Lab To Instantiate Data Memory To The CPU

Data memory is integrated into the processor to support memory read and write operations.

The self-contained M5 implementation uses a 16-word data memory array.

Each memory location stores a 32-bit value.

#### Data Memory Interface

```verilog
@4
   $dmem_addr[3:0] = $result[5:2];

   $dmem_wr_en = $valid_store && !$reset;

   $dmem_rd_en = $valid_load && !$reset;

   $dmem_wr_data[31:0] = $src2_value;

   $dmem_rd_data[31:0] =
      $dmem_rd_en ?
      /dmem[$dmem_addr]>>1$value : 32'b0;
```

#### Valid Store Signal

```verilog
@3
   $valid_store = $valid && $is_sw;
```

#### Data Memory Array

The data memory hierarchy is placed inside the CPU pipeline.

```verilog
/dmem[15:0]
   @4
      $wr = |cpu$dmem_wr_en &&
            (|cpu$dmem_addr == #dmem);

      $value[31:0] =
         |cpu$reset ? 32'b0 :
         $wr ? |cpu$dmem_wr_data :
               >>1$value;
```

#### Load Data Output

```verilog
@5
   $ld_data[31:0] = $dmem_rd_data;
```

#### Data Memory Specifications

| Parameter | Value |
|---|---|
| Memory Locations | 16 |
| Word Size | 32 bits |
| Total Capacity | 64 bytes |
| Address Width | 4 bits (word index) |
| Memory Access Stage | @4 |
| Load Data Stage | @5 |

This simplified memory supports aligned word accesses within its address range. Separate byte and halfword accesses are not implemented.

---

### RV_D5SK3_L4_Lab To Add Stores And Loads To The Test Program

#### Lab: Load/Store in Program

The RISC-V test program calculates the sum of integers from 1 to 9.

The final result is stored in data memory at byte address 4 and then loaded into register x15.

#### Assembly Instructions

```assembly
SW x10, 4(x0)
LW x15, 4(x0)
```

#### Machine Code

| Instruction | Machine Code |
|---|---|
| SW x10, 4(x0) | 00A02223 |
| LW x15, 4(x0) | 00402783 |

#### Updated Instruction Memory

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
   ($pc == 32'd32) ? 32'h00A02223 :
   ($pc == 32'd36) ? 32'h00402783 :
                    32'h00000013;
```

#### Working

```text
Register x10
     |
     | SW
     v
Data Memory Address 4
     |
     | LW
     v
Register x15
```

#### Testbench

```verilog
@5
   $x10_value[31:0] = /xreg[10]$value;

   $x15_value[31:0] = /xreg[15]$value;

   $mem_value[31:0] = /dmem[1]$value;

   $test_pass = !$reset &&
                ($x10_value == 32'd45) &&
                ($mem_value == 32'd45) &&
                ($x15_value == 32'd45);

   *passed = $test_pass;

   *failed = !$test_pass && (*cyc_cnt > 150);
```

#### Expected Simulation Result

| Parameter | Expected Value |
|---|---|
| Sum in x10 | 45 |
| Memory Address 4 | 45 |
| Loaded Result in x15 | 45 |
| Hexadecimal Result | 0x0000002D |
| Simulation Status | PASS |

#### Output
#### Diagram
<img width="1917" height="1136" alt="Screenshot 2026-12-28 215005" src="https://github.com/user-attachments/assets/151ee0e4-fcbb-4c16-b272-497bee4c2c89" />

#### Waveform
<img width="1916" height="1142" alt="Screenshot 2026-12-28 215021" src="https://github.com/user-attachments/assets/20ee63cd-b417-4c72-9dde-60b55320eac2" />

---

### RV_D5SK3_L5_Lab To Add Control Logic For Jump Instructions

#### Lab: Jumps

Jump instructions change the normal instruction execution sequence.

RISC-V supports two jump instructions:

- JAL - Jump and Link
- JALR - Jump and Link Register

Both instructions store the return address (PC + 4) in the destination register.

#### Jump Instruction Decode

```verilog
$is_jal = $opcode == 7'b1101111;

$is_jalr = $dec_bits ==? 11'bx_000_1100111;

$is_jump = $is_jal || $is_jalr;
```

#### Jump Validity

```verilog
@3
   $valid_jump = $valid && $is_jump;

   $valid_jal = $valid && $is_jal;

   $valid_jalr = $valid && $is_jalr;
```

#### Jump Target Calculation

```verilog
@2
   $br_tgt_pc[31:0] = $pc + $imm;

@3
   $jalr_tgt_pc[31:0] =
      ($src1_value + $imm) & 32'hFFFFFFFE;
```

The least-significant bit of the JALR target address is cleared according to the RISC-V instruction definition.

#### Updated Instruction Validity

```verilog
@3
   $valid = !$reset &&
            !(>>1$valid_taken_br ||
              >>2$valid_taken_br ||
              >>1$valid_load ||
              >>2$valid_load ||
              >>1$valid_jump ||
              >>2$valid_jump);
```

#### Final Program Counter Logic

```verilog
@0
   $pc[31:0] =
      ($reset || >>1$reset) ? 32'd0 :
      >>3$valid_taken_br ? >>3$br_tgt_pc :
      >>3$valid_load ? >>3$inc_pc :
      >>3$valid_jal ? >>3$br_tgt_pc :
      >>3$valid_jalr ? >>3$jalr_tgt_pc :
                       >>1$inc_pc;

   $inc_pc[31:0] = $pc + 32'd4;
```

#### ALU Jump Result

The following condition is included in the complete ALU result expression.

```verilog
$is_jump ? $pc + 32'd4 :
```

#### Jump Operations

| Instruction | Target Address | Return Address |
|---|---|---|
| JAL | PC + Immediate | PC + 4 |
| JALR | (RS1 + Immediate) & ~1 | PC + 4 |

#### Additional Test Instructions

The test program is extended to verify JAL, JALR and wrong-path instruction invalidation.

```assembly
JAL  x20, 8
ADDI x21, x0, 1
ADDI x22, x0, 64
JALR x23, 1(x22)
ADDI x21, x0, 2
ADDI x21, x0, 3
ADDI x24, x0, 99
```

The ADDI instructions targeting x21 are expected to be skipped because of jump redirection.

#### Expected Final Simulation Result

| Register | Expected Value | Description |
|---|---|---|
| x10 | 45 | Sum of integers |
| x15 | 45 | Loaded data |
| x20 | 44 | JAL return address |
| x21 | 21 | Unchanged register |
| x23 | 56 | JALR return address |
| x24 | 99 | Jump destination test |

#### Output
#### Diagram
<img width="1917" height="1143" alt="Screenshot 2026-12-28 215513" src="https://github.com/user-attachments/assets/7f798acd-a16a-4474-a357-0133d15edcff" />

#### Waveform
<img width="1917" height="1143" alt="Screenshot 2026-12-28 215529" src="https://github.com/user-attachments/assets/da957747-bd2c-461f-a120-4078d56cf76f" />

---

### RV_D5SK3_L6_Wrap Up

Day 5 concludes the design of the pipelined RISC-V CPU.

The processor integrates instruction fetching, instruction decoding, register file operations, ALU operations, branch control, data forwarding, data memory and jump instructions.

## Final CPU Architecture

```text
             +------------------+
             | Program Counter  |
             +--------+---------+
                      |
                      v
             +------------------+
             |Instruction Memory|
             +--------+---------+
                      |
                      v
             +------------------+
             |Instruction Decode|
             +--------+---------+
                      |
                      v
             +------------------+
             |Register File Read|
             +--------+---------+
                      |
                      v
             +------------------+
             |  Bypass / MUX    |<-----+
             +--------+---------+      |
                      |                |
                      v                |
             +------------------+      |
             |       ALU        |      |
             +--------+---------+      |
                      |                |
            +---------+---------+      |
            |                   |      |
            v                   v      |
    +---------------+   +-------------+|
    |  Data Memory  |   | Register    ||
    |  Read / Write |   | File Write  |+
    +-------+-------+   +-------------+
            |                  ^
            +------------------+
                Load Write-Back
```

Branch and jump control logic redirects the Program Counter and invalidates wrong-path instructions.

## Final Pipeline Stages

| Stage | Operation |
|---|---|
| @0 | Program Counter and PC selection |
| @1 | Instruction fetch and decode |
| @2 | Register file read, bypass and branch target |
| @3 | ALU, validity, branch/jump decision and register write |
| @4 | Data memory read and write |
| @5 | Load data availability |

The load data is returned to the register write logic using two-instruction alignment.

## Final CPU Features

- 32-bit RISC-V processor.
- 32 general-purpose registers.
- Instruction fetch and decode.
- Arithmetic and logical operations.
- Signed and unsigned comparisons.
- Logical and arithmetic shift operations.
- Register file bypass and data forwarding.
- Branch hazard handling.
- Load redirection.
- Data memory integration.
- Word load and store operations.
- JAL and JALR jump control.
- Testbench-based verification.

## Implementation Scope

The educational processor implements the main arithmetic,
logical, branch, jump and word-memory operations required
for the workshop.

FENCE, ECALL, EBREAK, exception handling and separate
byte/halfword memory operations are outside the scope
of this implementation.

## Learning Outcomes

- Understanding pipelined RISC-V CPU architecture.
- Identifying and resolving pipeline hazards.
- Implementing a 3-cycle validity signal.
- Distributing logic across pipeline stages.
- Implementing register file bypass.
- Handling control flow hazards.
- Decoding RISC-V instructions.
- Implementing complete ALU result operations.
- Understanding load and store instructions.
- Integrating data memory with the processor.
- Implementing delayed load write-back.
- Implementing JAL and JALR instructions.
- Verifying processor functionality using a testbench.

## Conclusion

Day 5 provided practical knowledge of implementing a
pipelined RISC-V processor using TL-Verilog and Makerchip IDE.

The processor integrates instruction decoding, arithmetic
operations, register file bypass, branch hazard handling,
memory access and jump control logic.

The final test program is designed to verify the sum of
integers from 1 to 9, store the result in data memory,
load it into register x15 and validate jump execution.

The expected final sum is 45 (0x0000002D).

This workshop provided a strong foundation in RISC-V
processor design, digital logic and CPU micro-architecture.

## References

- [Makerchip IDE](https://makerchip.com/)
- [VLSI System Design](https://www.vlsisystemdesign.com/)
- [RISC-V MYTH Workshop](https://github.com/stevehoover/RISC-V_MYTH_Workshop)

---
