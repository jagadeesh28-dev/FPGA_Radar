# DSP Pipeline

## Pseudo-Noise Generation
The pipeline begins with a 4-bit Linear Feedback Shift Register (LFSR) configured with the primitive polynomial $x^4 + x + 1$. This sequence acts as the known signature. When transmitted and returned by targets, this specific PN sequence is used to despread the incoming baseband signal, giving the radar robust resilience against narrowband interference.

## XNOR Correlation logic
To preserve valuable DSP48/DSP58 hardware slices for the ML block, the bitwise correlation is implemented via XNOR gates. In binary logic, an XNOR operation effectively serves as a 1-bit multiplier: matching bit pairs yield '1' and mismatched pairs yield '0'. This wide, parallelized logic tree calculates the instantaneous correlation metric in a single clock cycle.

## Windowing and Integration
Individual correlation spikes are insufficient for reliable detection due to ambient thermal and hardware noise. An integration module accumulates the XNOR results over a moving span of 1000 samples. This sliding window approach maximizes the Signal-to-Noise Ratio (SNR) by integrating the coherent signal peak while averaging out the incoherent noise floor.

## CFAR and Threshold Detection
A fundamental Constant False Alarm Rate (CFAR) block monitors the output from the integration window. For this specific implementation branch, a fixed threshold detection mechanism is employed. Once the accumulated score breaches this fixed register value, the subsystem flags a potential target event for downstream machine learning analysis.
