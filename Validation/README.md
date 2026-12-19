
# Validation Results

## Overview
This folder contains the validation results for the Digital Controller implemented using Verilog HDL.

## Validation Objective
To verify the functional correctness of the digital controller by comparing the expected outputs with the observed simulation outputs.

## Validation Cases

| Test Case | Description | Result |
|---|---|---|
| T01–T16 | Normal input dataset validation | PASS |
| T17 | Unknown input (X) test | PASS |
| T18 | High-impedance input (Z) test | PASS |

## Validation Summary
- Total test cases: 18
- Passed: 18
- Failed: 0
- Simulation duration: 180 ns

## Validation Method
The expected output values were compared with the observed outputs using Verilog testbench checks.

## Files Included
- `Task04_validation_results.csv` – Contains the expected and observed outputs along with validation status.

## Note
The X and Z cases are synthetic simulation tests. They do not represent actual missing physical connections. The validation confirms functional simulation behaviour and does not constitute physical timing signoff.
