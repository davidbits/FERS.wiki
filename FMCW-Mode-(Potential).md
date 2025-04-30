## Description

FERS does not have a dedicated, built-in FMCW (Frequency-Modulated Continuous Wave) mode with integrated processing. However, it is *potentially* possible to simulate FMCW scenarios by:
1.  Generating the complex baseband representation of an FMCW chirp waveform (e.g., a linear frequency sweep) externally.
2.  Loading this pre-generated waveform into a `RadarSignal` object, typically via a file (`.csv` or `.h5`), similar to how arbitrary pulsed waveforms are handled.
3.  Configuring the simulation to transmit this waveform (either scheduled like a pulse via `<transmitter type="pulsed">` or potentially as a long signal via `<transmitter type="continuous">`).
4.  Running the FERS simulation, which will apply standard propagation effects (delay, Doppler, phase shifts, attenuation) to this arbitrary waveform based on target interactions.
5.  Exporting the resulting complex IQ data (typically via HDF5).
6.  Performing all FMCW-specific processing (e.g., mixing transmitted and received signals, FFT for beat frequency analysis to extract range/Doppler) externally using the exported IQ data.

Essentially, FERS acts as a channel simulator for the externally defined FMCW waveform, but does not interpret or process it *as* FMCW internally.

## Assumptions

*   Assumes the user can accurately generate and load the complex baseband FMCW chirp data into the `RadarSignal`.
*   Assumes `RadarSignal::_length` is correctly set to match the duration of the FMCW chirp.
*   Assumes `RadarSignal::_carrierfreq` is set appropriately to represent a reference frequency (e.g., the start frequency or center frequency of the sweep).
*   Assumes the upsampling factor (`params::oversampleRatio`) used during signal loading and the resulting `Signal::_rate` are sufficient to represent the *full bandwidth* of the FMCW chirp without aliasing during rendering.
*   Assumes the `InterpPoint` sampling rate (determined by `params::cwSampleRate` or the pulse rate if scheduled as pulsed) is adequate to capture any relevant target dynamics (changes in range, velocity) occurring *during* the chirp duration.
*   Assumes the core rendering process (`Signal::render`) correctly applies the calculated propagation delay, phase shifts, and Doppler effects (derived from `solveRe`) to the shape of the loaded chirp waveform.

## Limitations

*   **No Built-in FMCW Processing:** This is the major limitation. FERS lacks internal mechanisms to perform essential FMCW signal processing steps required to extract range and Doppler information. This includes de-chirping (mixing transmitted/received signals), beat frequency analysis (e.g., FFT), stretch processing, or windowing specific to FMCW.
*   **Treated as an arbitrary waveform:** The FERS core simulation treats the loaded chirp data like any other arbitrary complex waveform. It has no inherent understanding of FMCW parameters like sweep bandwidth or sweep rate.
*   **External Post-Processing Required:** To obtain meaningful FMCW results (range, Doppler), the user *must* implement the necessary processing steps externally on the raw IQ data exported from FERS (e.g., from the HDF5 file).
*   **No FMCW Metadata:** `RadarSignal` and other simulation objects do not store or utilize specific FMCW parameters (e.g., sweep rate, bandwidth). These must be managed externally by the user.
*   **Fidelity Dependency:** The overall fidelity of the simulated FMCW results heavily depends on the accuracy of the externally generated waveform and the correctness and sophistication of the external post-processing pipeline implemented by the user.

## Related Components

*   `RadarSignal` class (stores the external waveform)
*   `Signal` class (internal representation and rendering)
*   [[Pulse Handling]] (waveform loading mechanisms)
*   `Transmitter` / `Receiver` classes (configuration)
*   [[Core Simulation Physics]] (`sim_threading.cpp::solveRe` / `solveReDirect` - applies channel effects)
*   [[Output Generation Effects]] (primary output for external processing)
*   `params::oversampleRatio`, `params::cwSampleRate` (affect sampling/fidelity)
*   XML configuration (`<pulse>`, `<transmitter>`, `<receiver>`)

## Validation Status

*   As this is not a dedicated feature, there are no specific FERS regression tests validating end-to-end FMCW functionality (i.e., simulation + external processing yielding correct range/Doppler).
*   Tests for underlying components (e.g., Doppler calculation accuracy, signal rendering fidelity for arbitrary waveforms) are indirectly relevant but insufficient for FMCW validation.
*   **Validation Needed:** Requires creating test scenarios with known FMCW target responses (range, Doppler) and validating that the combination of FERS IQ output and external FMCW processing yields the expected results. This likely involves comparing against theoretical FMCW equations or other validated models.