## Description

This mode simulates a radar system that transmits distinct pulses at regular intervals. It is configured in the XML simulation file by setting the `type` attribute of a `<transmitter>` or `<monostatic>` element to `"pulsed"`. The `Transmitter` component schedules the transmission times based on the configured Pulse Repetition Frequency (PRF). The actual shape and characteristics of the pulse waveform are not generated internally but are defined by loading external complex-valued data representing the baseband signal into a `RadarSignal` object.

## Assumptions

*   Assumes the Pulse Repetition Frequency (PRF) remains constant throughout the simulation for scheduling purposes.
*   Assumes the complex-valued data loaded externally (via `Signal::load`) accurately represents the desired *baseband* pulse envelope shape.
*   Assumes the `RadarSignal::_length` parameter correctly corresponds to the actual duration of the pulse in seconds.
*   Assumes the `RadarSignal::_carrierfreq` parameter represents the correct carrier frequency of the transmitted pulse in Hertz.
*   Assumes the internal upsampling factor (`params::oversampleRatio`) and the resulting discrete sample rate (`Signal::_rate`) are high enough to represent the pulse's bandwidth without significant distortion during simulation processing.
*   Assumes the interpolation filter (`interp::InterpFilter`) used during signal rendering is suitable for the characteristics of the loaded pulse waveform.
*   Assumes the associated `Timing` source is correctly configured and provides a stable reference.

## Limitations

*   **PRF Quantization:** The actual time between pulses might deviate slightly from the requested PRF. This occurs because pulse transmission times are aligned to the simulator's internal discrete time steps, as handled in `Transmitter::setPrf`.
*   **External Waveform Definition:** FERS cannot generate standard pulse shapes (like rectangular or linear FM) internally based on parameters (e.g., duration, bandwidth). Users *must* provide the complex baseband waveform data externally via a file loaded into the `Signal` object.
*   **Fidelity Dependency:** The accuracy of the simulated pulse heavily depends on the quality (e.g., sample rate, numerical precision) of the externally provided waveform data and the appropriateness of the internal interpolation filter used during signal rendering.
*   **Intra-Pulse Modulation:** Any modulation *within* the pulse (like frequency variations or phase codes) must be already present in the complex data loaded from the external file. FERS applies channel effects (delay, Doppler, phase shift, attenuation based on the radar equation) but does not add intra-pulse modulation itself.
*   **Power Scaling:** The `RadarSignal::_power` parameter acts as a simple multiplicative scaling factor applied to the power of the rendered pulse waveform. It doesn't influence the pulse shape itself.

## Related Components

*   [[XML Transmitter Loading]] (Configuration)
*   `Transmitter` class (Scheduling via `setPulse`, `getPulseCount`)
*   `RadarSignal` class (Holds waveform metadata like power, carrier frequency, duration)
*   `Signal` class (Stores complex data via `load`, performs rendering via `render` and `performConvolution`)
*   `signal::upsample` function (Internal upsampling utility)
*   `interp::InterpFilter` class (Used during rendering)
*   `sim_threading::simulatePair` (Where pulse transmission/reception cycle is initiated)
*   [[Timing and Clock Models]] (Provides clock reference)
*   [[Pulse Handling]] (Overall pulse definition and loading)
*   [[Core Simulation Physics]] (Where propagation effects like delay, Doppler, and attenuation are calculated)

## Validation Status

*   **Needs Verification:** The basic execution of pulsed mode scenarios runs without crashing (verified by existing regression tests), but the functional correctness of the output requires specific validation.
*   **Key Areas for Validation:**
    *   Verify that the simulated pulse timings precisely match the intended PRF, accounting for the effects of PRF quantization.
    *   Assess how accurately the rendered pulse waveform (after upsampling, applying channel effects, and interpolation filtering) represents the superposition of delayed and Doppler-shifted versions of the original input waveform data, especially for different pulse shapes and bandwidths.
    *   Confirm the correct application of `RadarSignal::_carrierfreq` in Doppler calculations and `RadarSignal::_power` scaling consistent with the radar equation.
    *   Test behavior with various quality input waveforms (different sample rates, precision) to understand fidelity limits.
*   **Priority:** Medium