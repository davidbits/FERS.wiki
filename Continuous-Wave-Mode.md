## Description
Defined in the XML configuration by setting the `type="continuous"` attribute within a `<transmitter>` or `<monostatic>` element. FERS simulates this mode internally by treating the entire continuous wave duration as a single, long logical "pulse". The specific waveform characteristics (amplitude, phase, duration) are defined by the associated `RadarSignal` object, which typically loads this data from an external file.

## Assumptions
*   Assumes treating the CW transmission as one logical pulse is sufficient for the simulation goals.
*   Assumes the external data loaded into the `Signal` object correctly represents the desired continuous wave signal (e.g., often a constant complex value for simple CW).
*   Assumes the `RadarSignal::_length` parameter accurately matches the intended CW duration.
*   Assumes the `params::cwSampleRate` parameter provides adequate temporal resolution to capture significant variations in the channel state (Doppler, phase changes due to target motion) during the CW interval. *Note: This rate determines the sampling for `InterpPoint` generation, not the underlying waveform's sample rate.*
*   Assumes the `RadarSignal::_carrierfreq` correctly represents the carrier frequency of the CW signal.
*   Assumes the associated `Timing` source is correctly configured.
*   Assumes the `Signal::render` method can efficiently handle potentially very long effective signal durations (`_length`) without excessive performance degradation or memory usage (needs verification for extremely long CW simulations).

## Limitations
*   **Scheduling/Sampling Difference:** The primary distinction from the Pulsed mode within FERS lies in the scheduling (effectively one long pulse) and the internal sampling rate used for channel dynamics (`params::cwSampleRate`). The core waveform rendering mechanism (`Signal::render`) is largely the same.
*   **Fidelity Tied to `cwSampleRate`:** The accuracy of representing Doppler and phase evolution *during* the CW transmission depends critically on `params::cwSampleRate`. This rate dictates how often the geometric interactions and channel effects are sampled to generate `InterpPoint` data, which is then used to modulate the rendered waveform. It is independent of the baseband waveform's own sample rate (`Signal::_rate`).
*   **External Waveform Reliance:** FERS relies on the user providing the "CW" waveform shape via external data (e.g., a file loaded into `RadarSignal`). Typically, this would be a file containing a constant complex value, but FERS doesn't enforce this; it will render whatever data is loaded.
*   **No Built-in CW Processing:** FERS does not implement specific post-rendering signal processing techniques commonly used with CW radar (e.g., long-term integration for detection, specific Doppler filtering strategies for CW). Analysis requiring such steps must be performed externally on the simulation output (e.g., HDF5 IQ data).

## Related Components
*   `Transmitter` class (specifically handling of `_pulsed=false`, `getPulseCount`, `setPulse`)
*   `RadarSignal` class (defines waveform duration, carrier, power)
*   `Signal` class (stores and renders waveform data via `load`/`render`)
*   `Timing` class (provides clock reference)
*   `params::cwSampleRate` (simulation parameter controlling channel state sampling)
*   `InterpPoint` (data structure holding sampled channel state)
*   [[XML Parsing]] (specifically parsing `type="continuous"`)
*   [[Pulse Handling]] (for waveform loading via `RadarSignal`)
*   `sim_threading.cpp` (uses `cwSampleRate` during `simulateTarget`/`addDirect`)

## Validation Status
*   Basic run completion likely covered by existing regression tests if CW scenarios are included.
*   No specific tests validating the fidelity of Doppler/phase evolution during long CW intervals against `cwSampleRate`.
*   No tests verifying the impact of `Signal::render` performance with very long CW durations.
*   **Priority:** Low-Medium (Basic functionality likely works, but fidelity aspects need validation).