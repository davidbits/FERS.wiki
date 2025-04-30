# FMCW Mode (Potential)

**Status:** Requires External Processing

## Description

FERS lacks a dedicated, built-in Frequency Modulated Continuous Wave (FMCW) mode with integrated processing (like beat frequency analysis). However, it is potentially possible to simulate FMCW scenarios by treating the FMCW chirp waveform as an arbitrary pulse shape loaded externally.

The core simulation engine will apply standard channel effects (delay, Doppler shift based on relative motion, phase changes, path loss) to this loaded waveform as it interacts with targets and propagates back to the receiver.

Crucially, all FMCW-specific processing steps (e.g., mixing the received signal with a replica of the transmitted chirp) must be performed **externally** by the user on the simulation's output data (the complex IQ data from the HDF5 file). FERS itself only simulates the propagation and interaction of the provided waveform.

## Assumptions

*   Assumes the user can accurately generate the complex baseband representation of the desired FMCW chirp waveform externally.
*   Assumes the user loads this chirp data correctly into a `RadarSignal` object via `Signal::load`.
*   Assumes the `RadarSignal::_length` parameter accurately reflects the duration of the FMCW chirp.
*   Assumes the `RadarSignal::_carrierfreq` parameter represents a relevant reference frequency for the chirp (e.g., start frequency, center frequency – interpretation depends on user's external processing).
*   Assumes the simulation's upsampling factor (`params::oversampleRatio`) and the resulting internal sampling rate (`Signal::_rate`) are sufficient to represent the full bandwidth of the FMCW chirp without significant aliasing during the rendering process.
*   Assumes the discrete sampling of the channel state via `InterpPoint` generation (controlled by `params::cwSampleRate` or the pulse repetition interval if scheduled as pulsed) captures any significant target dynamics (changes in range, velocity) adequately *during* the chirp's duration.
*   Assumes the `Signal::render` process correctly applies the calculated delay, phase shifts, and Doppler effects (based on the `InterpPoint` data) to the loaded chirp waveform shape.

## Limitations

*   **Major Limitation: No Built-in FMCW Processing:** FERS completely lacks internal mechanisms to perform essential FMCW processing steps.
*   **Arbitrary Waveform Treatment:** The system treats the loaded chirp like any other arbitrary waveform file. It has no intrinsic understanding of FMCW parameters like sweep rate or bandwidth.
*   **External Post-Processing Required:** To extract meaningful FMCW results (range, Doppler), the user *must* implement the necessary signal processing algorithms externally, operating on the raw IQ data output (e.g., from the HDF5 file).
*   **No FMCW Parameter Storage:** The `RadarSignal` metadata does not have dedicated fields to store or track specific FMCW parameters (e.g., sweep rate, bandwidth), making it harder to manage or automate external processing based on simulation configuration.
*   **Fidelity Dependency:** The overall fidelity and accuracy of the simulated FMCW results heavily depend on the quality of the externally generated chirp waveform and the correctness and appropriateness of the user's external post-processing steps.

## Related Components

*   [[Pulse Handling]] (For loading the external chirp waveform via `Signal::load`)
*   `Signal::render` (Applies channel effects to the waveform)
*   [[Core Simulation Physics]] (`solveRe`, `solveReDirect` calculate delay, Doppler, phase)
*   `params::oversampleRatio`, `params::cwSampleRate` (Influence sampling rates)
*   [[Output Generation Effects]] (Especially HDF5 IQ data export)
*   Scheduling Mechanism (via `[[Pulsed Radar Mode]]` or `[[Continuous Wave Mode]]` XML types)

## Validation Status

*   **Needs Verification:** The core assumption that the standard `Signal::render` process correctly applies time-varying delay, Doppler, and phase shifts across the duration of a loaded wideband chirp waveform needs thorough verification.
*   **Key Areas for Validation:**
    *   Verify the accurate application of time-varying propagation delay to the loaded chirp waveform during rendering.
    *   Verify the accurate application of Doppler shift (as a frequency shift and potential phase modulation across the chirp duration) during rendering.
    *   Assess the impact of `InterpPoint` sampling (`params::cwSampleRate`) on the fidelity of the rendered chirp, especially for fast-moving targets during the chirp duration.
    *   Confirm that the output IQ data (HDF5) accurately represents the rendered chirp signal after interaction, suitable for external FMCW processing.
*   **Priority:** High (If pursuing FMCW simulation capability as a project goal).