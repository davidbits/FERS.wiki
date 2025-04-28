## Description

Configured in XML using `type="continuous"` within a `<transmitter>` or `<monostatic>` element. Internally, FERS simulates this mode by treating it as a single, continuous pulse whose baseband waveform characteristics are defined by the associated `RadarSignal` object. The distinction from pulsed mode primarily lies in the scheduling (one logical pulse) and the rate at which the simulation channel state is sampled during the transmission.

## Assumptions

*   Assumes treating the continuous wave transmission as one single, logical pulse for scheduling and processing purposes is sufficient.
*   Assumes the external complex data loaded into the associated `Signal` object correctly represents the desired continuous wave signal (e.g., a constant complex value for a simple CW).
*   Assumes the `RadarSignal::_length` parameter accurately reflects the desired duration of the CW transmission.
*   Assumes the `params::cwSampleRate` parameter provides an adequate sampling rate to capture the relevant channel dynamics (target motion, rotation causing Doppler/phase changes) during the CW interval.
*   Assumes the `RadarSignal::_carrierfreq` correctly specifies the carrier frequency.
*   Assumes the associated `Timing` source is correctly configured.
*   Assumes the `Signal::render` mechanism can efficiently handle potentially very long effective signal durations if `RadarSignal::_length` is large (potential performance consideration).

## Limitations

*   **Implementation Similarity:** The core distinction from the [[Pulsed Radar Mode]] lies mainly in the scheduling (single pulse emitted at time=0) and the rate at which the channel state is sampled (`params::cwSampleRate`), rather than fundamental waveform processing differences.
*   **Fidelity Dependence on Sampling:** The accuracy of capturing Doppler and phase evolution *during* the CW transmission depends critically on `params::cwSampleRate` (which determines the spacing of `InterpPoint` samples), not directly on the potentially higher `Signal::_rate` used for rendering the baseband waveform itself. Undersampling channel dynamics is possible if `cwSampleRate` is too low relative to the rate of change of geometry.
*   **External Waveform Reliance:** FERS does not generate CW waveforms internally based on parameters. It relies entirely on the externally provided complex data loaded into the `Signal` object for the "CW" shape (which is often just a constant amplitude/phase value).
*   **No Built-in CW Processing:** FERS lacks specific post-rendering processing tailored for CW radar, such as long-term integration for detection or specific CW ambiguity function analysis. Analysis requires external post-processing of the output data (e.g., HDF5).

## Related Components

*   XML Configuration: `type="continuous"` attribute in `<transmitter>` / `<monostatic>`
*   Classes: `Transmitter` (`_pulsed=false`), `RadarSignal`, `Signal`, `Timing`
*   Parameters: `params::cwSampleRate`
*   Key Concepts: `InterpPoint` generation
*   Functions: `xml_parser::parseTransmitter`, `Transmitter::getPulseCount`, `Transmitter::setPulse`, `sim_threading::simulateTarget`, `sim_threading::addDirect`, `Signal::load`, `Signal::render`
*   Wiki Links: [[Pulsed Radar Mode]], [[Timing]], [[Intra-Pulse and CW Sampling (InterpPoint Generation)]]

## Validation Status

*   **Needs Verification:** Yes. While the basic mechanism exists, its fidelity under various conditions, especially concerning the channel sampling rate, needs verification.
*   **Key Areas for Validation:**
    *   Accuracy of Doppler and phase representation as a function of `params::cwSampleRate` and target dynamics.
    *   Performance and memory usage when simulating very long CW durations (`RadarSignal::_length`).
    *   Comparison of simulated output against analytical results for simple CW scenarios (e.g., constant velocity target).
    *   Correct waveform handling by `Signal::render` for potentially long signals.
*   **Priority:** Medium