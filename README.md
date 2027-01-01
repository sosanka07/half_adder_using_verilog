# Half Adder Design Using Verilog

## Project Overview
This project implements a Half Adder circuit using Verilog HDL.

A Half Adder is a combinational logic circuit that adds two single-bit binary inputs and produces two outputs: Sum and Carry.

The design demonstrates basic arithmetic circuit design and functional verification using a Verilog testbench.

## Design Specifications
- **Design:** 1-Bit Half Adder
- **Language:** Verilog HDL
- **EDA Tool:** Xilinx Vivado
- **Design Type:** Combinational Logic

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

## Project Files
- `half_adder.v` – RTL design.
- `half_adder_tb.v` – Testbench for functional verification.

## Logic Expressions

- **Sum:** `Sum = A ^ B`
- **Carry:** `Carry = A & B`

## Verification
A Verilog testbench is included to apply all possible input combinations and observe both Sum and Carry outputs.

Functional simulation is performed using Xilinx Vivado.

## Learning Outcomes
- Understanding Half Adder operation.
- Understanding binary addition.
- Implementing XOR and AND logic gates.
- RTL coding using Verilog HDL.
- Writing basic Verilog testbenches.
- Functional simulation using Vivado.

## Author
Sosanka Saikia

B.Tech Electronics and Communication Engineering (ECE)
