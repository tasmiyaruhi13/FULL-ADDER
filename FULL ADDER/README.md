# Full Adder Using Verilog

## Description

This project implements a 1-bit Full Adder using Verilog HDL.

A Full Adder adds three single-bit inputs:

* A
* B
* Carry-in

It produces:

* Sum
* Carry-out

## Inputs

* `A` - First input
* `B` - Second input
* `Cin` - Carry input

## Outputs

* `Sum`
* `Cout` - Carry output

## Logic Equations

```text
Sum  = A XOR B XOR Cin

Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
```

## Truth Table

| A | B | Cin | Sum | Cout |
| - | - | --- | --- | ---- |
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

## Files

```text
full_adder.v
full_adder_tb.v
simulation_output.txt
README.md
```

## Simulation

```bash
iverilog -o full_adder_sim full_adder.v full_adder_tb.v
vvp full_adder_sim
```

## Tools

* Verilog HDL
* Icarus Verilog
* ModelSim / QuestaSim
* Vivado

## Author

Tasmiya Ruhi