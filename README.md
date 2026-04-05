# FPGA-Based Radar Signal Processing with On-Chip ML Inference

> **Disclaimer**: This repository contains architectural documentation and structural overviews of an RTL design intended for AMD/Xilinx Versal FPGAs. Full proprietary Verilog source code for the DSP and ML layers is not publicly exposed.

## Overview

This project implements a fully hardware-accelerated radar signal processing pipeline with integrated on-chip Machine Learning inference. Targeted at AMD/Xilinx Versal FPGAs, the design is written in purely synthesizable Verilog. By bypassing soft-core processors and High-Level Synthesis (HLS), the pipeline guarantees deterministic, low-latency execution strictly within the fabric.

## Problem Statement

Conventional radar signal processing pipelines often rely on off-chip DSPs or embedded processors to handle correlation, filtering, and decision-making. This introduces undesirable latency and memory bottlenecks. This project addresses the need for ultra-low latency detection by migrating the entire processing stack—from spread-spectrum correlation to neural network-based classification—directly into the FPGA logic fabric.

## System Architecture

The pipeline processes continuous streams synchronously, utilizing a rigid pipelined data-path. 

```text
[Signal In] --> [LFSR (4-bit)] --> [XNOR Correlator] --> [Integration Window] --> [CFAR Detector] --> [Single-Neuron ML] --> [Detection Out]
```

## Module Breakdown

- **LFSR (Linear Feedback Shift Register)**: A 4-bit LFSR utilizing the polynomial $x^4 + x + 1$ to generate the pseudo-noise (PN) sequence for spread-spectrum cross-correlation.
- **Correlator**: Performs initial signal correlation using an XNOR-based logic tree for high-speed, parallelized pattern matching.
- **Integration Window**: Assesses the correlation score by accumulating the signal over a 1000-sample moving window.
- **CFAR (Constant False Alarm Rate)**: A detection block enforcing a fixed threshold mechanism to discern signal spikes from the noise floor.
- **Neuron**: The terminal machine learning stage implementing a single-layer perceptron (4 inputs) with a ReLU activation function, executing on fixed-point arithmetic without heavy floating-point logic.

## Hardware Design Philosophy

1. **Pure RTL**: Written entirely in synthesizable Verilog; no proprietary IP blocks or higher-level abstractions are used for the core DSP.
2. **Deterministic Execution**: Zero reliance on RTOS, soft-cores, or external memory blocks (DDR). Every clock cycle is accounted for, ensuring absolute predictability in latency from input sample to output classification.
3. **Resource Efficiency**: Utilization of XNOR gates rather than full DSP slices for initial correlation vastly reduces logic cell utilization and routing congestion.

## Simulation Results

Extensive testbench verification confirms that the pipeline operates correctly under simulated baseband noise conditions. The final detection signal asserts (`HIGH`) exactly one clock cycle after the 1000-sample correlation window hits the critical saturation threshold, validating the deterministic timing constraints.

## My Role

As the hardware systems architect and RTL designer:
- Drafted the pipeline architecture moving from raw baseband to ML classification.
- Designed the fixed-point ML inference logic and ensured data width consistency across stage boundaries.
- Wrote the self-checking testbenches and verifiable simulation strategies in Vivado.

## Limitations

- Currently verified against a simulated testbench input rather than an active high-speed ADC interface.
- ML inference is heavily constrained to a single neuron; complex non-linear classification across multiple layers is not supported in this specific iteration.

## Future Work

- **Deep Neural Architecture**: Expanding the single neuron into a full multi-layer perceptron to evaluate complex target signatures.
- **Real RF Interface**: Hooking the input directly to a JESD204B ADC frontend to process physical radar returns.
