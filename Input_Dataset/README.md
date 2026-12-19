# Input Dataset

## Overview
This folder contains the input datasets and supporting files used for the Digital Controller validation process.

## Dataset Description

### 1. practice-data.csv
Contains the practice input records used to verify the digital controller functionality.

### 2. data-dictionary.csv
Provides descriptions of the dataset fields, their meanings, and expected data formats.

### 3. validation-template.csv
Provides the template used to record and compare expected outputs, observed outputs, and validation status.

## Input Signals
- `reset` – Active-high reset input.
- `enable` – Enables the controller output.
- `input_a` – First logic input.
- `input_b` – Second logic input.
- `expected_output` – Expected controller output.

## Output Logic
The controller implements the following Boolean expression:

`Y = ~reset & enable & input_a & input_b`

## Purpose
These files are used as the original input dataset and supporting reference files for the simulation and validation process.
