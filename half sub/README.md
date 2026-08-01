# Half Subtractor using Verilog

## 📌 Project Overview

This project implements a **1-bit Half Subtractor** using Verilog HDL.

A Half Subtractor subtracts two binary inputs:
- A (Minuend)
- B (Subtrahend)

It produces:
- Difference (D)
- Borrow (Bout)

---

## Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
| 0 | 0 |     0      |   0    |
| 0 | 1 |     1      |   1    |
| 1 | 0 |     1      |   0    |
| 1 | 1 |     0      |   0    |

---

## Logic Equations

Difference = A ^ B

Borrow = (~A) & B

---

## Project Files

- half_subtractor.v
- half_subtractor_tb.v
- simulation.png

---

## Software Used

- Verilog HDL
- ModelSim / Vivado / Icarus Verilog
- GTKWave

---

## How to Run

1. Compile `half_subtractor.v`
2. Compile `half_subtractor_tb.v`
3. Run the simulation.
4. Observe the console output and waveform.
5. Save the waveform as `simulation.png`.

---

## Expected Output

The simulation checks all four possible input combinations.

---

## Author

Harshitha Gangireddy