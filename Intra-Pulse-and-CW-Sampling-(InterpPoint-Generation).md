## Description

This process samples the state of the propagation channel at discrete points in time *during* the effective duration of a transmitted pulse or Continuous Wave (CW) signal. The sampling rate is determined by the global simulation parameter `params::cwSampleRate()`.

For each sample time, the relevant geometric and propagation conditions are calculated (resulting in parameters like path delay, phase shift, Doppler shift, and power scaling factors based on range, antenna gains, and RCS). These instantaneous channel parameters are stored in an `InterpPoint` object.

A sequence of these `InterpPoint` objects is collected within a `Response` object (representing, for example, the return from a specific target or the direct path signal). This sequence captures how the channel characteristics evolve over the signal's duration. Later, during the signal rendering phase (`Signal::render`), this sequence of `InterpPoint`s is used (typically via interpolation) to apply the time-varying channel effects onto the baseband waveform of the pulse/CW signal.

## Assumptions

*   Assumes the configured `params::cwSampleRate()` is high enough to adequately capture any significant changes in the channel state (relative positions, velocities, orientations affecting delay, Doppler, path loss) that occur *during* the time interval corresponding to the pulse or CW signal's length (`signal->wave->getLength()`).
*   Assumes that linear interpolation between these discrete `InterpPoint` samples (performed later during the `Signal::render` process) provides a sufficiently accurate representation of the continuous channel evolution for the simulation's purposes.

## Limitations

*   **Fixed Sampling Rate:** The channel state sampling rate (`params::cwSampleRate()`) is a single global parameter, independent of the actual bandwidth or specific characteristics of the pulse waveform being simulated (which might have its own, potentially much higher, internal sampling rate defined by `Signal::_rate`).
*   **Potential Aliasing/Inefficiency:** This fixed rate might undersample very rapid channel variations (e.g., fast target maneuvers or rotations occurring during a long pulse), potentially leading to aliasing or inaccurate representation of the channel effects (like Doppler evolution). Conversely, it might oversample very slow channel variations, leading to unnecessary computation if the rate is set much higher than needed for the dynamics.
*   **Endpoint Inclusion:** The sampling loop generates points up to and including the exact end time of the interval (`i <= point_count`), which is a specific implementation detail regarding interval boundaries.

## Related Components

*   **Configuration Parameter:** `params::cwSampleRate()` (global setting)
*   **Data Structure:** `serial::InterpPoint` (stores instantaneous channel state)
*   **Container Class:** `serial::Response` (holds sequence of `InterpPoint`s)
*   **Key Functions (Sampling Loops):** `sim_threading::simulateTarget()`, `sim_threading::addDirect()`
*   **Consuming Function:** `signal::Signal::render()` (uses `InterpPoint` data)
*   **Related Capabilities:** [[Bistatic Radar Equation Simulation]], [[Direct Path (Tx-Rx) Simulation]] (calculate values stored in `InterpPoint`)
*   **Code Locations:** `sim_threading.cpp`, `serial/response.h`, `serial/interp_point.h`, `signal/signal.cpp`

## Validation Status

*   **Needs Verification:** The adequacy of using a single, fixed `params::cwSampleRate()` across diverse scenarios (varying target dynamics, pulse lengths, waveform bandwidths) requires verification. The accuracy impact of the subsequent linear interpolation between `InterpPoint`s also needs assessment against ground truth or higher-fidelity models.
*   **Key Areas for Validation:**
    *   Compare rendered output against analytical results for simple scenarios with known time-varying channels (e.g., constant velocity target producing a linearly evolving Doppler shift during a pulse; ensure the rendered frequency shift matches theory).
    *   Test scenarios involving high-frequency channel variations (e.g., rapid target rotation, high relative acceleration) to assess potential undersampling artifacts when `cwSampleRate` is low relative to the rate of change of the channel parameters. Check for aliasing in Doppler or phase.
    *   Investigate the trade-off between `cwSampleRate` and computational cost.
    *   Compare the results using linear interpolation in `Signal::render` against results using higher-order interpolation methods (even if implemented offline) to understand the potential accuracy loss.
*   **Priority:** Medium (This is fundamental to how accurately time-varying channel effects are applied to the signal waveform, impacting Doppler spread and phase evolution fidelity. While potentially adequate for slow scenarios, limitations could be significant for dynamic ones.)