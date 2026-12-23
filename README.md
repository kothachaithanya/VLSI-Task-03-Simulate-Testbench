\# VLSI Task 03 - Simulate Testbench



\## Internship

Swynex Technologies - VLSI Design Internship



\## Objective

The objective of this task is to simulate a Verilog testbench for a digital controller and compare the expected outputs with the observed outputs.



\## Tools Used

\- Verilog/SystemVerilog

\- EDA Playground

\- Icarus Verilog

\- EPWave

\- Microsoft Excel



\## Project Files

\- design.sv - Digital controller design

\- testbench.sv - Testbench for simulation

\- practice-data.csv - Original practice dataset

\- data-dictionary.csv - Description of input and output fields

\- validation-template.csv - Original validation template

\- validation-results.csv - Completed validation report

\- simulation\_result.png - Simulation output evidence

\- waveform.png - Waveform evidence



\## Methodology

I used the digital controller design from Task 2 and updated the testbench to validate all 16 binary input combinations from the practice dataset.



I also added two synthetic test cases to check the behavior of missing and invalid inputs.



The simulation was performed using Icarus Verilog in EDA Playground, and the waveforms were analyzed using EPWave.



\## Steps to Reproduce

1\. Open EDA Playground.

2\. Select SystemVerilog/Verilog.

3\. Add design.sv to the design editor.

4\. Add testbench.sv to the testbench editor.

5\. Select Icarus Verilog as the simulator.

6\. Enable Open EPWave after run.

7\. Run the simulation.

8\. Compare the expected and observed outputs.

9\. Open EPWave and display the signals.



\## Validation Results



| Test Case | Expected | Observed | Status |

|---|---|---|---|

| Normal inputs (T01-T16) | 16 correct outputs | 16 correct outputs | PASS |

| Synthetic missing input (T17) | x | x | PASS |

| Synthetic constraint violation (T18) | x | x | PASS |



\## Simulation Summary

\- Total tests: 18

\- Passed: 18

\- Failed: 0

\- Pass rate: 100%



\## Simulation Evidence



!\[Simulation Results](simulation\_result.png)



\## Waveform Evidence



!\[Waveform](waveform.png)



\## Assumptions

\- Normal inputs are binary values of 0 or 1.

\- Reset is active high.

\- The output is high only when reset is low and enable, input\_a and input\_b are high.

\- Each test case is given 10 ns for simulation.

\- An unknown value (x) represents a simulated missing input.

\- A high-impedance value (z) represents a synthetic non-binary input.



\## Limitations

\- The testbench reproduces the practice dataset combinations rather than reading the CSV file directly.

\- Missing and invalid inputs are represented using synthetic Verilog values.

\- The simulation verifies functional behavior only, not physical hardware performance or timing constraints.



\## Conclusion

I successfully simulated and validated the digital controller using a Verilog testbench. All 18 test cases passed, and the observed outputs matched the expected outputs. This task helped me understand testbench simulation, functional verification and waveform analysis.

