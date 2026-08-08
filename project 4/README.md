# Half Subtractor using Verilog

## 📌 Project Overview

This project implements a **Half Subtractor** using **Verilog HDL**.

A Half Subtractor is a combinational digital circuit that subtracts one binary bit from another. It has two inputs and two outputs.

### Inputs

* `A` – Minuend
* `B` – Subtrahend

### Outputs

* `Difference`
* `Borrow`

## 🔹 Boolean Expressions

The outputs of the Half Subtractor are given by:

**Difference:**

`Difference = A ⊕ B`

**Borrow:**

`Borrow = A'B`

## 🔹 Truth Table

| A | B | Difference | Borrow |
| - | - | ---------- | ------ |
| 0 | 0 | 0          | 0      |
| 0 | 1 | 1          | 1      |
| 1 | 0 | 1          | 0      |
| 1 | 1 | 0          | 0      |

## 🔹 Block Diagram

```text
       ┌──────────────────┐
   A ──►                  ├──► Difference
   B ──►  Half Subtractor │
       │                  ├──► Borrow
       └──────────────────┘
```

## 🔹 Verilog Implementation

The Half Subtractor is implemented using:

* XOR gate for Difference
* NOT and AND gates for Borrow

```verilog
assign Difference = A ^ B;
assign Borrow = (~A) & B;
```

## 🔹 Testbench

A Verilog testbench is provided to verify all four possible input combinations:

1. A = 0, B = 0
2. A = 0, B = 1
3. A = 1, B = 0
4. A = 1, B = 1

## 🔹 Simulation Output

```text
A B | Difference Borrow
----------------------
0 0 |     0        0
0 1 |     1        1
1 0 |     1        0
1 1 |     0        0
```

The simulation results match the expected truth table.

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog / ModelSim / Vivado
* GTKWave (for waveform visualization)
* GitHub

## 📁 Project Structure

```text
half-subtractor/
│
├── README.md
├── half_subtractor.v
├── half_subtractor_tb.v
└── simulation_output.txt
```

## 🎯 Objective

The main objective of this project is to understand:

* Basic binary subtraction
* Combinational logic circuits
* Verilog HDL syntax
* Writing a Verilog testbench
* Functional simulation
* Uploading and documenting an HDL project on GitHub

## ✅ Result

The Half Subtractor was successfully designed and simulated using Verilog HDL. The simulation output matches the Half Subtractor truth table for all possible input combinations.
