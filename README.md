# 8-Bit Brent–Kung Parallel Prefix Adder

## Overview

An 8-bit Brent–Kung parallel-prefix adder implemented at the transistor level using 90 nm CMOS technology. The project encompasses digital architecture design, CMOS standard-cell development, physical layout implementation, functional verification, and propagation delay characterization. Note that we did not design for area, given the time commitment required to route the interconnects. That being said, the cell libraries themselves are compact, thus a good next step is to organize the cells in an efficient way.

The design was developed using LTspice and Microwind as part of EE 4152: Introduction to VLSI Design at Texas State University.

## Design Specifications

| Parameter | Specification |
|---|---|
| Architecture | Brent–Kung Parallel Prefix |
| Data Width | 8 bits |
| Technology | 90 nm CMOS |
| Supply Voltage | 1.0 V |
| Transistor Count | 384 |
| Logic Gates | 49 |
| Black Cells | 4 |
| Gray Cells | 7 |
| Layout Area | 2,647.56 µm² |
| Design Tools | LTspice, Microwind |

## Architecture

The adder operates in three stages:

1. Pre-processing: Calculates bitwise generate and propagate signals.
2. Parallel-prefix computation: Computes carry signals using a hierarchical network of black and gray cells.
3. Post-processing: Computes the final sum using XOR operations.

The Brent–Kung architecture reduces carry computation complexity from O(n) to O(log n), while maintaining lower routing complexity than denser parallel-prefix architectures.

## Physical Layout

<img width="493" height="409" alt="image" src="https://github.com/user-attachments/assets/bfd57914-d6a0-4f0d-aa84-d4c7e8b50dd6" />


The physical implementation utilizes reusable CMOS standard cells, shared power rails, and multilayer metal interconnects.

## Functional Verification

The design was evaluated using two identical testbenches
in LTspice and Microwind.

### Testbench 1: General Arithmetic Verification

**69 + 67 = 136**

<table>
  <tr>
    <th width="50%">LTspice — Schematic Simulation</th>
    <th width="50%">Microwind — Layout Simulation</th>
  </tr>
  <tr>
    <td>
      <img width="100%" src="https://github.com/user-attachments/assets/b8086035-948a-465d-acc8-bce024a7605b" />
    </td>
    <td>
      <img width="100%" src="https://github.com/user-attachments/assets/fd9a64f0-d3fa-441f-acb3-b7c558a06bbf" />
    </td>
  </tr>
</table>

Both simulations produce the expected binary output
`10001000`, with S3 and S7 asserted HIGH and COUT LOW.

### Testbench 2: Full-Carry Propagation

**254 + 1 → 255 + 1 → 254 + 1**

<table>
  <tr>
    <th width="50%">Microwind — Layout Simulation</th>
    <th width="50%">LTspice — Schematic Simulation</th>
  </tr>
  <tr>
    <td>
      <img width="100%" src="https://github.com/user-attachments/assets/9039ae64-ffdd-4d93-8e71-3e6ea1075f3f" />
    </td>
    <td>
      <img width="100%" src="https://github.com/user-attachments/assets/50daecdb-40ea-4457-a621-c6e1617c47f3" />
    </td>
  </tr>
</table>

By toggling only A0 while keeping the remaining inputs
constant, all eight sum outputs and carry-out transition,
enabling consistent rising and falling propagation delay
measurements in both simulators.

## Performance Characterization

| Output | LTspice Avg. (ps) | Microwind Avg. (ps) |
|---|---:|---:|
| S0 | 13.64 | 11.00 |
| S1 | 34.90 | 34.00 |
| S2 | 76.40 | 80.50 |
| S3 | 112.17 | 117.00 |
| S4 | 120.63 | 131.00 |
| S5 | 156.50 | 167.00 |
| S6 | 159.37 | 171.50 |
| S7 | 195.11 | 205.50 |
| COUT | 140.57 | 152.00 |

<img width="486" height="276" alt="image" src="https://github.com/user-attachments/assets/1ea85b78-06d0-47b0-9ad2-6504524578d0" />


The maximum measured individual propagation delay was 198.75 ps in LTspice and 227 ps in Microwind under the selected full-carry testbench.

Microwind reported the following power consumption for the two layout tests:

| Test | Power |
|---|---:|
| Testbench 1: 69 + 67 | 98.95 µW |
| Testbench 2: full-carry propagation | 0.128 mW |

Differences between schematic-level and layout-level measurements may arise from physical parasitics, transistor model parameters, and simulation methods.

## Future Improvements

- Compound AOI/OAI prefix cell implementations.
- Logical-effort-based transistor sizing.
- Transmission-gate XOR implementation.
- Interconnect and physical layout optimization.
- Comparative implementation of alternative parallel-prefix architectures.

## Reproducing the Results

### LTspice

The top-level schematic is `Final Layout/Adder_Schematic_All_Delays.asc`. The cell schematics it uses and the transistor model file `BSIM_90nm_L4.txt` are in `Schematic_Cells/`. Copy the top-level schematic into `Schematic_Cells/` so LTspice can find them, then open it. The LTspice symbol files (`.asy`) for the cells are not in this repository, so create a symbol for each cell schematic first.

Run the transient simulation and inspect the SPICE Error Log for automated propagation delay measurements.

### Microwind

Open a `.MSK` layout from `Final Layout/` in Microwind with compatible 90 nm technology rules.

Run analog simulation and select A0 and the corresponding output to measure propagation delay.

## Contributors

This was a class project. There were contributions from Avash Aryal and Alok Parajuli.

## Acknowledgments

Department of Electrical Engineering, Ingram School of Engineering, Texas State University.

Developed as part of EE 4152: Introduction to VLSI Design, Fall 2026, by Dr. K.M Mozammel Hossain
