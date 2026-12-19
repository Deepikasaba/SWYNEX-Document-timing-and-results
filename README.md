# Task 04 – Document Timing and Results

## Project Overview

This repository contains the Task 04 submission for the SWYNEX VLSI Design Internship. The work documents the behavioral simulation, waveform observations, timing assumptions, and validation results of a fictional digital controller practice project.

**Design type:** Combinational logic  
**EDA tool:** Xilinx Vivado 2022.2  
**Simulator:** Vivado XSim  
**Simulation timescale:** `1ns / 1ps`

## Design Description

The digital controller has four 1-bit inputs and one 1-bit output:

| Signal | Description |
|---|---|
| `reset` | Active-high reset input |
| `enable` | Controller enable |
| `input_a` | Data input A |
| `input_b` | Data input B |
| `output_y` | Controller output |

The RTL implements:

```verilog
assign output_y = (~reset) & enable & input_a & input_b;
```

Therefore, `output_y` is logic 1 only when `reset=0`, `enable=1`, `input_a=1`, and `input_b=1`.

## Repository Contents

Keep the following files in the repository:

```text
TASK_04_DOCUMENT_TIMING_RESULTS/
├── digital_controller.v
├── digital_controller_TB.v
├── practice-data.csv
├── data-dictionary.csv
├── validation-template.csv
├── Task04_validation_results.csv
├── Task04_Simulation_Report.pdf
├── README.md
└── evidence/
    ├── 01_simulation_waveform.png
    └── 02_tcl_console_results.png
```

The `evidence/` folder contains the screenshots captured from Vivado. Ensure the two screenshot files are copied into this folder before committing the repository.

## Simulation and Validation

The testbench applies 16 records from the supplied `practice-data.csv` dataset. It waits 10 ns after applying each vector and compares the DUT output with the expected value.

Two additional synthetic simulation cases are included:

- **T17 – Unknown input:** `input_a` is driven to `X`; the expected and observed output are `X`.
- **T18 – High-impedance input:** `input_a` is driven to `Z`; the expected and observed output are `X`.

These are four-state RTL simulation checks. T17 is a synthetic proxy for an unknown/missing signal condition; it does not represent a blank CSV field. T18 is a synthetic invalid-input condition.

### Observed Simulation Summary

| Metric | Result |
|---|---:|
| Total testbench checks | 18 |
| Passed | 18 |
| Failed | 0 |
| Normal dataset records | 16 |
| Additional synthetic cases | 2 |
| Simulation finish time | 180 ns |

**Observed result:** 18 PASS, 0 FAIL.

## Timing Assumptions and Limitations

- The RTL is combinational and has no clock input.
- Clock period and clock frequency are therefore not applicable.
- The testbench uses a 10 ns observation delay after applying each test vector.
- The 10 ns testbench delay is not a measured propagation delay.
- The reported simulation duration is 180 ns.
- No synthesis timing analysis, static timing analysis, place-and-route, power analysis, or physical signoff is included.
- The `X` and `Z` tests demonstrate RTL four-state simulation behavior; they do not establish physical circuit behavior.

## How to Run in Vivado 2022.2

1. Open the Vivado project.
2. Add `digital_controller.v` as a design source if it is not already present.
3. Add `digital_controller_TB.v` as a simulation source.
4. Set `digital_controller` as the design module and `digital_controller_tb` as the simulation top, as appropriate in the project.
5. Select **Run Simulation → Run Behavioral Simulation**.
6. In the waveform window, observe `reset`, `enable`, `input_a`, `input_b`, `output_y`, and `expected_output`. Add `pass_count` and `fail_count` if they are not already displayed.
7. Check the Tcl Console for the individual test results and final summary.
8. Save the waveform and console screenshots in the `evidence/` folder.

## Files to Review

- `Task04_Simulation_Report.pdf` – detailed report with simulation evidence.
- `Task04_validation_results.csv` – expected and observed results for the three validation scenarios.
- `practice-data.csv` – original supplied practice input.
- `data-dictionary.csv` – definitions of the practice-data fields.
- `validation-template.csv` – supplied validation template.

## Input Data and Reproducibility

The practice data is fictional and supplied for this learning assignment. The original input files should be retained unchanged. The validation results and report document the working simulation output and assumptions used.

## Scope

This submission documents RTL behavioral simulation only. It does not represent a real client engagement, production validation, hardware measurement, or physical signoff.
