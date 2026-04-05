# RTL Module Descriptions

*(Note: Full proprietary Verilog source code for these modules is intentionally omitted from the public repository for IP protection.)*

## `lfsr_4bit.v`
Generates the pseudo-random noise sequence.
- **Inputs**: `clk`, `rst_n`, `enable`
- **Outputs**: `pn_seq_out`
- **Logic**: Implements a standard synchronous shift register with XOR feedback matching the characteristic polynomial $x^4 + x + 1$.

## `correlator_xnor.v`
Performs bare-metal bitwise pattern matching.
- **Inputs**: `clk`, `rst_n`, `signal_in`, `pn_ref`
- **Outputs**: `corr_score`
- **Logic**: A parameterized parallel XNOR array fed into a pipelined adder-tree to sum the matched bit count per clock.

## `window_integrator.v`
Accumulates the correlation score temporally.
- **Inputs**: `clk`, `rst_n`, `corr_score_in`
- **Outputs**: `sum_out`, `window_valid`
- **Logic**: Manages arithmetic accumulation over exactly 1000 cycles. A counter keeps track of the window state and appropriately wraps.

## `cfar_detector.v`
Analyzes the accumulated window for actual signal presence.
- **Inputs**: `clk`, `rst_n`, `sum_in`, `threshold_cfg`
- **Outputs**: `detection_flag`
- **Logic**: A fast combinatorial comparator triggering a flop when `sum_in` is strictly greater than the user-configured `threshold_cfg`.

## `neuron_fixed_point.v`
The on-chip ML inference engine.
- **Why a Perceptron?**: A single perceptron allows for ultra-low latency, spatially efficient linear classification before moving to more resource-heavy deep learning meshes.
- **Inputs**: `clk`, `rst_n`, `features[3:0]` (4 inputs, Q-format fixed point)
- **Outputs**: `activation_out`
- **Logic**: Computes $\sum (weights \times features) + bias$. Employs a zero-cost combinatorial ReLU function (essentially clipping any negative signed values to zero).
