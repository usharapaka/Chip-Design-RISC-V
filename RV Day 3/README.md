---

# RV Day 3 - Digital Logic with TL-Verilog and Makerchip

## Overview

Day 3 focuses on digital logic design using Transaction-Level Verilog (TL-Verilog) and the Makerchip IDE. It covers combinational logic, sequential logic, pipelining, validity and calculator design.

## Tools Used

- Makerchip IDE
- TL-Verilog (TLV)
- Verilator Simulator
- RISC-V Architecture

---

## RV-D3SK1 - Combinational Logic in TL-Verilog using Makerchip

### RV_D3SK1_L0_Welcome

Introduction to digital logic design and the TL-Verilog programming language.

### RV_D3SK1_L1_Introduction To Logic Gates

Logic gates are the basic building blocks of digital circuits. They perform logical operations on binary input values.

The basic logic gates are:

- NOT Gate
- AND Gate
- OR Gate
- XOR Gate
- NAND Gate
- NOR Gate
- XNOR Gate

### Lab: Combinational Logic

#### TL-Verilog Code

```verilog
$not_out = !$in1;
$and_out = $in1 && $in2;
$or_out = $in1 || $in2;
$xor_out = $in1 ^ $in2;
$nand_out = !($in1 && $in2);
$nor_out = !($in1 || $in2);
$xnor_out = !($in1 ^ $in2);
```

#### Truth Table

| A | B | AND | OR | XOR | NAND | NOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

#### Output
#### Diagram
<img width="1917" height="1137" alt="Screenshot 2026-12-26 193807" src="https://github.com/user-attachments/assets/e48aac3d-5b47-4e0b-9450-ca14b8bfae44" />

#### Waveform
<img width="1917" height="1141" alt="Screenshot 2026-12-26 193821" src="https://github.com/user-attachments/assets/43cdd120-966c-4c2d-b589-c319ef5a8b9b" />

### RV_D3SK1_L2_Basic Mux Implementation And Introduction To Makerchip

Makerchip is an online IDE used to design, simulate and visualize digital circuits using TL-Verilog.

A multiplexer selects one of multiple inputs based on a select signal.

#### Lab: 2:1 Multiplexer

```verilog
$out = $sel ? $in1 : $in2;
```

#### Lab: 8-bit Multiplexer

```verilog
$out[7:0] = $sel ? $in1[7:0] : $in2[7:0];
```

| Select | Output |
|---|---|
| 0 | Input 2 |
| 1 | Input 1 |

#### Output
#### Diagram
<img width="1917" height="1146" alt="Screenshot 2026-12-26 200700" src="https://github.com/user-attachments/assets/4b3a80f7-4f90-494b-b825-502be0ec840c" />

#### Waveform
<img width="1917" height="1142" alt="Screenshot 2026-12-26 200713" src="https://github.com/user-attachments/assets/dbe0bf94-304f-434a-ae88-bc71ea9b8186" />

### RV_D3SK1_L3_Labs For Combinational Logic

#### Lab: Vectors

A vector represents a collection of binary bits. Arithmetic operations can be performed on vectors.

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

Two 4-bit inputs produce a 5-bit addition output, including the carry bit.

#### Output
#### Waveform
<img width="1916" height="1136" alt="Screenshot 2026-12-26 194000" src="https://github.com/user-attachments/assets/743f3d5f-7522-40cf-92a1-f7562b351d02" />

#### Lab: Combinational Calculator

A combinational calculator performs addition, subtraction, multiplication and division using two input values.

```verilog
$val1[31:0] = $rand1[3:0];
$val2[31:0] = $rand2[3:0];

$sum[31:0] = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;
$quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

$out[31:0] = ($op[1:0] == 2'b00) ? $sum :
             ($op[1:0] == 2'b01) ? $diff :
             ($op[1:0] == 2'b10) ? $prod :
                                   $quot;
```

#### Operation Table

| Opcode | Operation |
|---|---|
| 00 | Addition |
| 01 | Subtraction |
| 10 | Multiplication |
| 11 | Division |

#### Output
#### Daigram
<img width="1917" height="1142" alt="Screenshot 2026-12-26 201019" src="https://github.com/user-attachments/assets/b2d66c77-9dec-4c66-b636-873eb1586fbb" />

#### Waveform
<img width="1917" height="1145" alt="Screenshot 2026-12-26 200911" src="https://github.com/user-attachments/assets/e20bd5fa-58d5-4298-b3be-85d348d335e0" />

---

## RV-D3SK2 - Sequential Logic

Sequential logic depends on both the current inputs and previous output values. It uses clock cycles and memory elements to store previous states.

### RV_D3SK2_L1_Introduction To Sequential Logic And Counter Lab

#### Lab: Free-Running Counter

A free-running counter increments its value by one for every clock cycle.

```verilog
$reset = *reset;

$cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);
```

#### Expected Output

0, 1, 2, 3, 4, 5, 6, 7, ...

#### Output
#### Diagram
<img width="1916" height="1138" alt="Screenshot 2026-12-26 201641" src="https://github.com/user-attachments/assets/f4cb56c5-05cc-4798-98a4-4045f380e185" />

#### Waveform
<img width="1916" height="1135" alt="Screenshot 2026-12-26 201654" src="https://github.com/user-attachments/assets/1b14ddb6-cd75-4d92-ab5b-e17f7ae267ff" />

### RV_D3SK2_L2_Sequential Calculator Lab

A sequential calculator remembers its previous result and uses it as the first input for the next calculation.

```verilog
$reset = *reset;

$val1[31:0] = >>1$out;
$val2[31:0] = $rand2[3:0];

$sum[31:0] = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;
$quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

$out[31:0] = $reset ? 32'b0 :
             ($op[1:0] == 2'b00) ? $sum :
             ($op[1:0] == 2'b01) ? $diff :
             ($op[1:0] == 2'b10) ? $prod :
                                   $quot;
```

The output is initialized to zero during reset.

#### Output
#### Daigram
<img width="1916" height="1130" alt="Screenshot 2026-12-26 202000" src="https://github.com/user-attachments/assets/46650fa1-8a70-4eac-883b-8489159f2281" />

#### Waveform
<img width="1916" height="1138" alt="Screenshot 2026-12-26 202011" src="https://github.com/user-attachments/assets/508c3fd4-ac9d-4029-aa0e-4ec7f1c9b19b" />

---

## RV-D3SK3 - Pipelined Logic

### RV_D3SK3_L1_Pipelined Logic And Re-Timing

Pipelining divides a large computation into smaller stages. Multiple computations can be processed simultaneously in different pipeline stages.

Retiming involves moving registers within a circuit to improve timing while preserving its intended behavior.

### RV_D3SK3_L2_Pipeline Logic Advantages And Demo In Platform

#### Advantages of Pipelining

- Improves instruction throughput.
- Reduces the critical path of each stage.
- Supports higher operating clock frequencies.
- Allows overlapping execution of computations.
- Simplifies the organization of complex circuits.

In TL-Verilog, pipeline stages are represented using `@0`, `@1`, `@2` and so on.

### RV_D3SK3_L3_Lab On Error Conditions Within Computation Pipeline

This lab combines different error conditions across multiple pipeline stages using OR operations.

```verilog
|comp
   @1
      $err1 = $bad_input || $illegal_op;

   @3
      $err2 = $err1 || $overflow;

   @6
      $err3 = $err2 || $div_by_zero;
```

#### Pipeline Stages

| Stage | Operation |
|---|---|
| @1 | Bad input OR illegal operation |
| @2 | Pipeline register |
| @3 | Previous error OR overflow |
| @4 | Pipeline register |
| @5 | Pipeline register |
| @6 | Previous error OR division by zero |

#### Output
#### Diagram
<img width="1916" height="1140" alt="Screenshot 2026-12-26 203414" src="https://github.com/user-attachments/assets/464cd484-9fda-48b0-abb8-556c401e82fe" />

#### Waveform
<img width="1917" height="1145" alt="Screenshot 2026-12-26 203425" src="https://github.com/user-attachments/assets/a0d8bfde-a8ad-470a-9fe7-7f97d4319bed" />

### RV_D3SK3_L4_Lab On 2-Cycle Calculator

#### Lab: Counter and Calculator in Pipeline

The counter and calculator are placed inside the `calc` pipeline at stage `@1`.

```verilog
|calc
   @1
      $reset = *reset;
      $cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);

      $val1[31:0] = >>1$out;
      $val2[31:0] = $rand2[3:0];

      $sum[31:0] = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      $out[31:0] = $reset ? 32'b0 :
                   ($op[1:0] == 2'b00) ? $sum :
                   ($op[1:0] == 2'b01) ? $diff :
                   ($op[1:0] == 2'b10) ? $prod :
                                         $quot;
```

#### Output
#### Diagram
<img width="1916" height="1143" alt="Screenshot 2026-12-26 204114" src="https://github.com/user-attachments/assets/fdf821ed-f749-4db9-b9fd-09649d631abe" />

#### Waveform
<img width="1917" height="1140" alt="Screenshot 2026-12-26 204130" src="https://github.com/user-attachments/assets/efe9dcbc-d66e-4ad3-8ddc-3a9c9ac1a2d8" />

#### Lab: 2-Cycle Calculator

The arithmetic operations and output selection are divided into two pipeline stages.

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;

      $val1[31:0] = >>2$out;
      $val2[31:0] = $rand2[3:0];
      $op[1:0] = $rand1[1:0];

      $sum[31:0] = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

   @2
      $out[31:0] = ($reset || !$valid) ? 32'b0 :
                   ($op == 2'b00) ? $sum :
                   ($op == 2'b01) ? $diff :
                   ($op == 2'b10) ? $prod :
                                    $quot;
```

#### Output
#### Diagram
<img width="1917" height="1142" alt="Screenshot 2026-12-26 204326" src="https://github.com/user-attachments/assets/e48a97de-18b8-465e-a27b-b863da031b38" />

#### Waveform
<img width="1912" height="1131" alt="Screenshot 2026-12-26 204343" src="https://github.com/user-attachments/assets/5cd931a5-4dd4-4c20-82eb-ce6a06716fd6" />

---

## RV-D3SK4 - Validity

### RV_D3SK4_L1_Introduction To Validity And Its Advantages

Validity indicates whether a particular data value or transaction is meaningful.

The validity condition is represented using the `?` symbol in TL-Verilog.

#### Advantages

- Identifies meaningful computations.
- Avoids unnecessary circuit activity.
- Can reduce power consumption.
- Supports efficient pipeline control.
- Simplifies the handling of invalid data.

### RV_D3SK4_L2_Lab On Validity And Valid When Condition

#### Lab: Pythagorean Calculator

The Pythagorean calculator computes the distance using the formula:

C = sqrt(A² + B²)

The computation is divided into three pipeline stages.

```verilog
|calc
   ?$valid
      @1
         $aa_sq[31:0] = $aa[3:0] * $aa;
         $bb_sq[31:0] = $bb[3:0] * $bb;

      @2
         $cc_sq[31:0] = $aa_sq + $bb_sq;

      @3
         $cc[31:0] = sqrt($cc_sq);
```

The square-root function is provided through the `sqrt32.v` library in the workshop example.

| Stage | Operation |
|---|---|
| @1 | Calculate A² and B² |
| @2 | Addition of squared values |
| @3 | Calculate square root |

#### Output
#### Diagram
<img width="1916" height="1195" alt="Screenshot 2026-12-26 212043" src="https://github.com/user-attachments/assets/d0c62b80-ae09-4ad9-944d-733b70ed6a0f" />

#### Waveform
<img width="1917" height="1198" alt="Screenshot 2026-12-26 212054" src="https://github.com/user-attachments/assets/e661af94-8a13-4f2a-baa5-6728d0f78831" />

### RV_D3SK4_L3_Lab To Compute Total Distance

This lab calculates the total distance by accumulating valid distance values.

```verilog
|calc
   @1
      $reset = *reset;

   ?$valid
      @1
         $aa_sq[31:0] = $aa[3:0] * $aa;
         $bb_sq[31:0] = $bb[3:0] * $bb;

      @2
         $cc_sq[31:0] = $aa_sq + $bb_sq;

      @3
         $cc[31:0] = sqrt($cc_sq);

   @4
      $tot_dist[63:0] =
         $reset ? '0 :
         $valid ? >>1$tot_dist + $cc :
                  >>1$tot_dist;
```

The total distance is updated only when the validity signal is active. Otherwise, the previous distance is retained.

#### Output
#### Diagram
<img width="1917" height="1141" alt="Screenshot 2026-12-26 212327" src="https://github.com/user-attachments/assets/48d34b42-1bfc-437d-a96c-bc72c808a30d" />

#### Waveform
<img width="1917" height="1143" alt="Screenshot 2026-12-26 212339" src="https://github.com/user-attachments/assets/377aa598-26ea-402d-96ab-57cb676d2523" />

### RV_D3SK4_L4_Lab On 2-Cycle Calculator With Validity

This lab uses a validity condition instead of forcing the calculator output to zero during invalid cycles.

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;
      $valid_or_reset = $valid || $reset;

   ?$valid_or_reset
      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = $rand2[3:0];
         $op[1:0] = $rand1[1:0];

         $sum[31:0] = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      @2
         $out[31:0] = $reset ? 32'b0 :
                      ($op == 2'b00) ? $sum :
                      ($op == 2'b01) ? $diff :
                      ($op == 2'b10) ? $prod :
                                       $quot;
```

#### Output
#### Diagram
<img width="1917" height="1142" alt="Screenshot 2026-12-26 212542" src="https://github.com/user-attachments/assets/a03b14e6-9b78-4f15-ac64-041dd8def49f" />

#### Waveform
<img width="1917" height="1145" alt="Screenshot 2026-12-26 212555" src="https://github.com/user-attachments/assets/753964ba-f717-4f5d-8255-d755ac85a3a6" />

### RV_D3SK4_L5_Calculator Single Value Memory Lab

A calculator with single-value memory supports storing and recalling a previously calculated value.

The operation selector is extended from 2 bits to 3 bits to support memory operations.

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;
      $valid_or_reset = $valid || $reset;

   ?$valid_or_reset
      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = $rand2[3:0];
         $op[2:0] = $rand1[2:0];

         $sum[31:0] = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      @2
         $mem[31:0] = $reset ? 32'b0 :
                      ($op == 3'b101) ? $val1 :
                                       >>2$mem;

         $out[31:0] = $reset ? 32'b0 :
                      ($op == 3'b000) ? $sum :
                      ($op == 3'b001) ? $diff :
                      ($op == 3'b010) ? $prod :
                      ($op == 3'b011) ? $quot :
                      ($op == 3'b100) ? >>2$mem :
                                        $val1;
```

#### Operation Table

| Opcode | Operation |
|---|---|
| 000 | Addition |
| 001 | Subtraction |
| 010 | Multiplication |
| 011 | Division |
| 100 | Recall Memory |
| 101 | Store in Memory |
| 110 | Retain Previous Result |
| 111 | Retain Previous Result |

#### Output
#### Diagram
<img width="1917" height="1142" alt="Screenshot 2026-12-26 212755" src="https://github.com/user-attachments/assets/b5f17c22-a0a8-4333-b0f7-ec6951ea3ad4" />

#### Waveform
<img width="1915" height="1140" alt="Screenshot 2026-12-26 212807" src="https://github.com/user-attachments/assets/69babc24-889a-47b9-ab03-ddde13df4f75" />

---

## RV Day 3 Wrap-up

### RV_D3SK5_L1_Introduction To Hierarchy Concept (Bonus)

Hierarchy allows a complex digital design to be divided into smaller and reusable components.

It improves code readability, modularity and scalability.

#### Lab: Hierarchy

Hierarchy in TL-Verilog allows complex digital circuits to be divided into smaller, reusable components. It improves code readability, modularity and scalability.

In this lab, a hierarchical Pythagorean calculator is designed using Makerchip IDE.

#### Objective

To implement hierarchical design using two coordinate inputs and calculate the distance using the Pythagorean theorem.

**Formula:**

C = √(A² + B²)

#### TL-Verilog Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
   `include "sqrt32.v"
\TLV
   |calc
      /coord[1:0]
         @1
            $sq[9:0] = $value[3:0] ** 2;

      @2
         $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

      @3
         $cc[4:0] = sqrt($cc_sq);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

#### Pipeline Stages

| Stage | Operation |
|---|---|
| /coord[1:0] | Creates two hierarchical coordinate instances |
| @1 | Calculates the square of each input |
| @2 | Adds the squared values |
| @3 | Calculates the square root |

#### Expected Output

| Input A | Input B | Output C |
|---|---|---|
| 3 | 4 | 5 |
| 6 | 8 | 10 |
| 5 | 12 | 13 |
| 8 | 15 | 17 |

#### Advantages of Hierarchy

- Reduces code repetition.
- Improves code readability.
- Supports reusable components.
- Simplifies complex circuit design.
- Supports scalable hardware architecture.

#### Diagram
<img width="1917" height="1092" alt="Screenshot 2027-01-01 192446" src="https://github.com/user-attachments/assets/8b2f3b43-c466-45f8-8a5d-29b935ce877c" />

#### Waveform
<img width="1917" height="1087" alt="Screenshot 2027-01-01 192502" src="https://github.com/user-attachments/assets/8016e2a1-cf33-431a-b2d3-3a94321d505c" />

### RV_D3SK5_L2_Day3_Closer

Day 3 covered the fundamental concepts of digital logic design using TL-Verilog and Makerchip.

## Learning Outcomes

- Understanding basic digital logic gates.
- Designing multiplexers and vector operations.
- Implementing combinational calculators.
- Understanding sequential logic and counters.
- Designing pipelined digital circuits.
- Understanding validity and when conditions.
- Implementing total distance calculation.
- Designing calculators with memory functionality.
- Understanding hierarchy in TL-Verilog.

## Conclusion

Day 3 provided practical knowledge of digital logic design, sequential circuits, pipelining and validity using TL-Verilog. These concepts form the foundation for designing a RISC-V processor.

## References

- [Makerchip IDE](https://makerchip.com/)
- [VLSI System Design](https://www.vlsisystemdesign.com/)
- [RISC-V MYTH Workshop](https://github.com/stevehoover/RISC-V_MYTH_Workshop)

---
