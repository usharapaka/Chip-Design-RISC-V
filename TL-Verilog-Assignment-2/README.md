
# Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

## Student Details

- Student ID: 104D18
- Numeric Student ID: 10418
- Language: TL-Verilog
- Simulation Tool: Makerchip IDE

## 1. Objective

To design and simulate a student-ID-based pipelined arithmetic circuit using TL-Verilog with appropriate pipeline stages and valid-control signals.

## 2. Derivation of Arithmetic Operands

The five numerical digits of the Student ID are 10418.

| Parameter | Calculation | Value |
|-----------|-------------|-------|
| A | First two digits | 10 |
| B | Middle digit | 4 |
| C | Last two digits | 18 |
| D | 1 + 0 + 4 + 1 + 8 | 14 |

## 3. Assigned Arithmetic Operation

The last digit of the Student ID is 8.

Therefore, the assigned arithmetic operation is:

**Y = (A + B + C) × D**

## 4. Pipeline Depth

The second-last digit of the Student ID is 1.

Therefore, the required pipeline depth is two arithmetic stages.

| Stage | Operation |
|-------|-----------|
| @0 | Input initialization |
| @1 | Addition |
| @2 | Multiplication |

## 5. Valid-Control Condition

The first digit of the Student ID is 1.

Therefore, the circuit accepts input data every clock cycle after reset.

The valid signal propagates through the pipeline stages to indicate whether the output is meaningful.

## 6. Manual Calculation

Y = (A + B + C) × D

Y = (10 + 4 + 18) × 14

Y = 32 × 14

**Expected Output = 448**

Hexadecimal Output = 1C0

## 7. TL-Verilog Source Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
\TLV
   |pipe
      @0
         $reset = *reset;
         $a[15:0] = 16'd10;
         $b[15:0] = 16'd4;
         $c[15:0] = 16'd18;
         $d[15:0] = 16'd14;
         $valid_in = !$reset;

      @1
         $sum[15:0] = $a + $b + $c;
         $valid_s1 = $valid_in;

      @2
         $y[15:0] = $sum * $d;
         $valid_out = $valid_s1 && !*reset;

         *passed = *cyc_cnt > 20 && $valid_out && ($y == 16'd448);
         *failed = $valid_out && ($y != 16'd448);
\SV
   endmodule
```

## 8. Pipeline Diagram

<img width="1917" height="1140" alt="Screenshot 2026-12-22 221803" src="https://github.com/user-attachments/assets/692439f4-7517-4a05-afa9-d7a99ec864db" />


### Diagram Explanation

- Stage @0 initializes the input operands and valid signal.
- Stage @1 performs the addition of A, B and C.
- Stage @2 multiplies the intermediate sum by D.
- Pipeline registers maintain data and valid signal alignment.

## 9. Simulation Waveform

<img width="1917" height="1143" alt="Screenshot 2026-12-22 221920" src="https://github.com/user-attachments/assets/e4526b9b-2d1b-457a-8efd-9e55f92f341f" />

### Waveform Explanation

Initially, the reset signal is asserted and the output is not valid.

After reset is deasserted, valid_in becomes high.

The first arithmetic stage calculates the sum of A, B and C, producing 32, represented as hexadecimal 20.

The second arithmetic stage multiplies the sum by D, producing 448, represented as hexadecimal 1C0.

The valid signal propagates through both pipeline stages. The output becomes meaningful when valid_out is high.

Since the input operands are constant, the arithmetic output remains constant after the pipeline fills.

## 10. Simulation Results

| Signal | Hexadecimal | Decimal |
|--------|-------------|---------|
| A | A | 10 |
| B | 4 | 4 |
| C | 12 | 18 |
| D | E | 14 |
| Sum | 20 | 32 |
| Y | 1C0 | 448 |

- Expected Output: 448
- Actual Output: 448
- Result Verification: Matched

## 11. Cycle-by-Cycle Propagation

The following table shows the pipeline behavior after reset is deasserted.

| Cycle | Valid_in | Valid_s1 | Valid_out | Valid Output |
|-------|----------|----------|-----------|--------------|
| C0 | 1 | 0 | 0 | Invalid |
| C1 | 1 | 1 | 0 | Invalid |
| C2 | 1 | 1 | 1 | 448 |
| C3 | 1 | 1 | 1 | 448 |
| C4 | 1 | 1 | 1 | 448 |

After the initial pipeline latency of two clock cycles, the circuit produces a valid output every clock cycle.

## 12. Justification of Pipeline Partitioning

The arithmetic operation is divided into two stages according to the assessment requirements.

The first stage performs addition, while the second stage performs multiplication.

This partitioning reduces the combinational workload per stage and supports continuous processing.

A 16-bit signal width is used to prevent arithmetic overflow for the assigned operands.

The valid signals are propagated along with the data to maintain synchronization.

## 13. Tools Used

- Makerchip IDE
- TL-Verilog
- GitHub

## 14. Conclusion

The student-ID-based pipelined arithmetic circuit was successfully designed and simulated using TL-Verilog in Makerchip.

The circuit implements two arithmetic pipeline stages and accepts input data every clock cycle after reset.

The manually calculated result and the actual simulation output are both 448.

The displayed waveform verifies the arithmetic operation and valid signal propagation.
