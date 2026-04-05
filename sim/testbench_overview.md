# Verification and Simulation

## Approach
Simulation is conducted using Xilinx Vivado's native simulator, building a methodology around automated, self-checking Verilog testbenches. No manual waveform inspection is strictly required to pass the test suite, although it is utilized during the debugging phase.

## Simulated Stimulus
The master testbench synthesizes a noisy baseband signal intertwined with the expected LFSR-generated PN sequence. The noise is synthetically modeled and superimposed to verify the robustness of the XNOR correlator and the subsequent integrator.

## Verification Criteria

1. **Correlation Integrity**: The first-stage monitor ensures the internal XNOR tree perfectly mirrors the mathematical expected value for the 4-bit polynomial.
2. **Integration Latency**: A cycle-accurate checker verifies the 1000-sample window correctly asserts the `window_valid` control signal specifically at clock cycle 1001.
3. **Detection Confirmation**: The final assertion logic monitors the output from the `neuron_fixed_point.v` block. Simulation determines a `PASS` state if the final detection signal transitions `HIGH` exactly one cycle after the first successful 1000-sample correlation window crests the CFAR threshold. This verifies the ultimate objective: completely deterministic hardware latency through the ML tier.
