## Description

This feature, controlled by the `sync_on_pulse` boolean flag within a `<timing>` source's XML definition, determines how the internal state of the associated noise generator (`noise::ClockModelGenerator`) evolves relative to the processing windows used during HDF5 output generation (`exportReceiverBinary`).

*   If `sync_on_pulse` is **true**: The `Timing::reset()` method is called at the start of processing each window. This effectively restarts the noise generation sequence for every window, after accounting for any specified `windowSkip` duration.
*   If `sync_on_pulse` is **false**: The noise generator's state evolves continuously across window boundaries. The simulation calculates the time duration between windows and instructs the noise generator to skip forward (`skipSamples`) by that amount, maintaining temporal continuity in the noise sequence.

The primary purpose is to control whether the phase noise applied to subsequent IQ data windows should be statistically independent (true) or correlated based on continuous time evolution (false).

## Assumptions

*   Assumes the `exportReceiverBinary` function and its internal `generatePhaseNoise` helper are the intended consumers of the `sync_on_pulse` flag's state.
*   Assumes the `Timing::reset()` method correctly resets the internal state of the `noise::ClockModelGenerator` as intended for synchronization.
*   Assumes the `Receiver::getWindowSkip()` parameter (providing an initial skip duration) and the calculated inter-window skip duration (`rate / recv->getWindowPrf() - rate * recv->getWindowLength()`) provide meaningful values for the `skipSamples` logic when `sync_on_pulse` is false.
*   Assumes the choice between per-window reset (true) or continuous evolution (false) is appropriate for modeling the desired physical timing characteristics of the system being simulated.

## Limitations

*   **Limited Scope:** This synchronization mechanism specifically affects only the phase noise generated and applied during the HDF5 export process via `generatePhaseNoise` / `addPhaseNoiseToWindow`. It does not appear to influence other simulation aspects like transmitter pulse scheduling (`Transmitter::setPulse`) or the core geometric and propagation calculations (`solveRe`).
*   **Fidelity Dependency:** The realism or fidelity of the resulting phase noise (whether synchronized or continuous) is still entirely dependent on the capabilities and limitations of the underlying `noise::ClockModelGenerator`. This includes known limitations related to restricted alpha component support and reliance on hardcoded filters/branches within the associated `noise::MultirateGenerator`.
*   **Interpretation:** The specific interpretation and validity of choosing synchronized versus continuous noise evolution depend heavily on the physical characteristics of the oscillator or timing system being modeled and the requirements of the simulation study.

## Related Components

*   `Timing` class (`timing.h/.cpp`): Stores the flag, implements `reset()`.
*   `noise::ClockModelGenerator` class: The underlying noise generator whose state is reset or advanced.
*   `exportReceiverBinary.cpp`: Contains `generatePhaseNoise` function which reads the flag and calls `reset()` or `skipSamples()`.
*   `Receiver` class (`receiver.h/.cpp`): Provides window parameters (`getWindowSkip`, `getWindowPrf`, `getWindowLength`) used in skip calculations.
*   `PrototypeTiming` class (`prototype_timing.h/.cpp`): Stores the parsed value from XML.
*   `xml_parser.cpp`: Parses the `<sync_on_pulse>` tag within `<timing>` elements.
*   [[Core Timing and Noise Generation]]
*   [[Phase Noise Simulation]]

## Validation Status

*   **Needs Verification:** While the code paths exist, the functional impact (i.e., ensuring the noise sequences are correctly reset or correlated across windows based on the flag) has not been explicitly validated with dedicated tests.
*   **Key Areas for Validation:**
    *   Verify that `Timing::reset()` correctly resets the internal state of `ClockModelGenerator`.
    *   Verify the `skipSamples` calculation correctly represents the time gap between HDF5 windows.
    *   Verify that `ClockModelGenerator::skipSamples` advances the internal state appropriately without generating samples.
    *   Analyze HDF5 outputs generated with both `sync_on_pulse` true and false to confirm statistically different (independent vs. continuous) phase noise characteristics across window boundaries.
*   **Priority:** Medium (Affects output data fidelity, relies on complex underlying noise models)