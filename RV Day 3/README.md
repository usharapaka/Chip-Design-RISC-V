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

<!-- Add Logic Gates Makerchip screenshot here -->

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

<!-- Add MUX diagram and waveform screenshot here -->

### RV_D3SK1_L3_Labs For Combinational Logic

#### Lab: Vectors

A vector represents a collection of binary bits. Arithmetic operations can be performed on vectors.

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

Two 4-bit inputs produce a 5-bit addition output, including the carry bit.

#### Output

<!-- Add Vectors lab screenshot here -->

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

<!-- Add Combinational Calculator screenshot here -->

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

<!-- Add Counter lab screenshot here -->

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

<!-- Add Sequential Calculator screenshot here -->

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

<!-- Add Error Conditions Pipeline screenshot here -->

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

<!-- Add Counter and Calculator Pipeline screenshot here -->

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

<!-- Add 2-Cycle Calculator screenshot here -->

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

<!-- Add Pythagorean Calculator screenshot here -->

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

<!-- Add Total Distance Calculator screenshot here -->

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

<!-- Add 2-Cycle Calculator with Validity screenshot here -->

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

<!-- Add Single Value Memory Calculator screenshot here -->

---

## RV Day 3 Wrap-up

### RV_D3SK5_L1_Introduction To Hierarchy Concept (Bonus)

Hierarchy allows a complex digital design to be divided into smaller and reusable components.

It improves code readability, modularity and scalability.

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
