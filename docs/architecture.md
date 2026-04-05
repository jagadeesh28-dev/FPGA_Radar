# Architecture Overview

This document describes the architectural flow of the FPGA-based Radar Signal Processor.

## Control Flow
The system deliberately omits a centralized microprocessor. Instead, a master state machine governs the clocking and synchronous reset operations across the pipelined modules. Pipeline registers isolate each DSP stage, establishing clear timing boundaries that help achieve a high $F_{max}$.

## Data Flow Pipeline
1. **Perception**: The incoming digital signal vector is synchronously mixed with the local **LFSR** output.
2. **Instantaneous Correlation**: The **Correlator** computes the immediate similarity score using purely combinatorial XNOR logic.
3. **Temporal Filtering**: The **Integration Window** accumulates the raw correlation scores over 1000 successive samples, converting raw high-frequency noise into a clearer amplitude peak.
4. **Thresholding**: The **CFAR** block continually evaluates the accumulated integration sum against a pre-calibrated baseline threshold.
5. **Classification**: Detections, along with 3 other derived contextual features (totaling 4 inputs), are fed to the **Neuron** core. The perception evaluates the weighted combination and outputs the final classification strictly at line rate.
