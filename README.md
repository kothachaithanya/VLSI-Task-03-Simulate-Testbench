# VLSI Task 03 - Simulate Testbench

## Internship
Swynex Technologies - VLSI Design Internship

## Objective
The objective of this task is to simulate a Verilog testbench for a digital controller and compare the expected outputs with the observed outputs.

## Tools Used
- Verilog/SystemVerilog
- EDA Playground
- Icarus Verilog
- EPWave
- Microsoft Excel

## Project Files
- design.sv - Digital controller design
- testbench.sv - Simulation testbench
- practice-data.csv - Original practice dataset
- data-dictionary.csv - Description of data fields
- validation-template.csv - Original validation template
- validation-results.csv - Completed validation report
- simulation_result.png - Simulation evidence
- waveform.png - Waveform evidence

## Design Logic
The controller produces an output of 1 when reset is 0, enable is 1, and both inputs are 1. Otherwise, for valid binary inputs, the output is 0.

## Methodology
1. Reviewed the provided practice dataset.
2. Used the digital controller developed in Task 02.
3. Updated the Verilog testbench.
4. Simulated all 16 binary input combinations.
5. Added two synthetic test cases.
6. Compared expected and observed outputs.
7. Verified the waveforms using EPWave.
8. Recorded the validation results in Excel.

## Simulation Results

| Test Category | Tests | Result |
|---|---:|---|
| Normal inputs | 16 | PASS |
| Missing input | 1 | PASS |
| Constraint violation | 1 | PASS |
| Total | 18 | PASS |

- Total tests: 18
- Passed: 18
- Failed: 0

## Synthetic Test Cases
- T17: Unknown input (x) representing a missing input.
- T18: High-impedance input (z) representing a binary constraint violation.

Both synthetic cases produced the expected unknown output (x).

## Simulation Evidence

![Simulation Results](simulation_result.png)

## Waveform Evidence

![Waveform](waveform.png)

## How to Run
1. Open EDA Playground.
2. Select Verilog/SystemVerilog.
3. Select Icarus Verilog as the simulator.
4. Paste design.sv into the design editor.
5. Paste testbench.sv into the testbench editor.
6. Enable Open EPWave after run.
7. Click Run and compare the simulation results.

## Assumptions and Limitations
- Normal inputs are restricted to binary values.
- The original practice dataset is preserved.
- The 16 practice cases are reproduced in the testbench rather than imported directly from the CSV file.
- The two additional cases are synthetic.
- Each test case uses a simulation delay of 10 ns.
- Unknown and high-impedance values represent simulation conditions, not actual hardware error detection.
- Validation is limited to functional simulation.

## Conclusion
I successfully simulated the digital controller using a Verilog testbench. All 18 test cases matched their expected outputs. Through this task, I improved my understanding of testbench development, functional verification, waveform analysis and validation documentation.
