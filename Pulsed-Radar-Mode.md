## Description
Defined via the XML configuration using `type="pulsed"` within a `<transmitter>` or `<monostatic>` element. In this mode, the `Transmitter` object schedules discrete pulses based on the configured Pulse Repetition Frequency (PRF). The actual baseband waveform shape and details (like duration, carrier frequency reference, and power scaling) are defined externally and loaded into an associated `RadarSignal` object, which wraps a `Signal` object containing the complex samples.

## Assumptions
*   Assumes a constant PRF is used for scheduling pulses within the `Transmitter`.
*   Assumes the external complex data provided to `Signal::load` accurately represents the desired baseband pulse shape.
*   Assumes `RadarSignal::_length` correctly matches the intended pulse duration (derived from the loaded signal data and its sample rate or `params::rate()`).
*   Assumes `RadarSignal::_carrierfreq` correctly represents the center frequency reference for the pulse.
*   Assumes the upsampling factor (`params::oversampleRatio`) and the resulting internal sample rate (`Signal::_rate`) are sufficient to represent the pulse's bandwidth without significant aliasing during rendering.
*   Assumes the chosen interpolation filter (`interp::InterpFilter`), used during signal rendering (`Signal::render`), is appropriate for the signal characteristics and the rate of channel variation captured by `InterpPoint`s.
*   Assumes the associated `Timing` source is correctly configured and provides the necessary clock reference.

## Limitations
*   **PRF Quantization:** The effective PRF might deviate slightly from the requested value due to quantization based on the internal simulation time step/rate used in `Transmitter::setPrf`.
*   **External Waveform Generation:** FERS does not generate standard pulse shapes (e.g., rectangular, LFM, Barker codes) internally based on parameters. It relies entirely on pre-generated complex baseband data loaded into a `Signal` object via `Signal::load`.
*   **Fidelity Dependency:** The accuracy and fidelity of the simulated pulse depend heavily on the quality, resolution, and sampling rate of the externally provided data, as well as the suitability of the rendering interpolation filter (`interp::InterpFilter`).
*   **Intra-pulse Effects:** Any intra-pulse modulation (e.g., frequency chirps for LFM, phase coding) must be pre-encoded within the complex data loaded from the external file. FERS applies channel effects (delay, Doppler, phase shift based on `InterpPoint` samples) but doesn't interpret or modify this intra-pulse structure during rendering.
*   **Power Scaling:** The `RadarSignal::_power` parameter acts as a simple scalar multiplier applied to the power of the rendered output signal.

## Related Components
*   `Transmitter` class (Scheduling via `setPulse`, `getPulseCount`; determines pulse timing)
*   `RadarSignal` class (Holds waveform metadata like power, carrier freq, length)
*   `Signal` class (Stores complex data via `load`, performs rendering via `render`)
*   `Signal::upsample` function (and associated `params::oversampleRatio`, `dsp_filters`)
*   `interp::InterpFilter` class (Used during `Signal::render` for interpolation based on `InterpPoint`s)
*   [[Timing and Clock Models]] (Provides clock reference influencing timing stability)
*   [[XML Transmitter Loading]] (Configuration entry point)
*   [[Pulse Handling]] (Overall management of pulse definitions and loading)
*   [[Intra-Pulse and CW Sampling (InterpPoint Generation)]] (How channel state is sampled)
*   `sim_threading.cpp::simulatePair` (Where pulse scheduling logic is invoked within the simulation loop)

## Validation Status
*   **Needs Verification:** While likely exercised in basic scenarios by existing regression tests (ensuring simulation completion), specific aspects of pulsed mode operation require dedicated validation.
*   **Key Areas for Validation:**
    *   Accuracy of pulse timing relative to the configured PRF, including verification of the effects of PRF quantization (`Transmitter::setPrf`).
    *   Fidelity of the rendered waveform compared to the input `Signal` data after applying channel effects (delay, Doppler, phase) and interpolation (`Signal::render`, `interp::InterpFilter`). Does the interpolation preserve waveform shape reasonably?
    *   Correctness of power scaling via `RadarSignal::_power`.
    *   Behavior with various `params::oversampleRatio` values and the impact of the upsampling filter (`Signal::upsample`).
    *   Interaction with the `Timing` source, especially regarding jitter if phase noise is applied.
*   **Priority:** High (Core radar functionality)