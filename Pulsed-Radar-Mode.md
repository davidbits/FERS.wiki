# Pulsed Radar Mode

**Status:** Implemented

## Description
Defined via XML `type="pulsed"`. The `Transmitter` schedules pulses based on the configured PRF. The actual baseband waveform shape and details are defined externally and loaded into a `RadarSignal` object (typically from a file).

## Assumptions
*   Assumes constant PRF for scheduling purposes within `Transmitter::setPrf`.
*   Assumes the external complex data provided to `Signal::load` accurately represents the desired baseband pulse shape.
*   Assumes `RadarSignal::_length` corresponds to the pulse duration.
*   Assumes `RadarSignal::_carrierfreq` is the intended center frequency.
*   Assumes the upsampling factor (`params::oversampleRatio`) and the resulting internal `Signal::_rate` are sufficient to represent the pulse's bandwidth without significant aliasing during rendering.
*   Assumes the chosen interpolation filter (`interp::InterpFilter`) used during rendering is appropriate for the signal characteristics.
*   Assumes the associated `Timing` source is correctly configured and provides the necessary clock reference.

## Limitations
*   **PRF Quantization:** The effective PRF might be slightly different from the requested PRF due to quantization based on the internal simulation time step/rate used in `Transmitter::setPrf`.
*   **External Waveform Generation:** FERS does not generate standard pulse shapes (e.g., rectangular, LFM) internally based on parameters. It relies entirely on pre-generated complex data loaded into `Signal`.
*   **Fidelity Dependency:** The fidelity of the simulated pulse depends entirely on the quality, resolution, and sampling rate of the loaded data, and the suitability of the rendering interpolation filter.
*   **Intra-pulse Effects:** Any intra-pulse modulation (e.g., frequency chirp for LFM, phase coding) must be pre-encoded in the complex data loaded from the file.
*   **Power Scaling:** The `RadarSignal::_power` parameter acts as a simple scalar multiplier on the rendered output power.

## Related Components
*   `Transmitter` class
*   `RadarSignal` class
*   `Signal` class
*   `Timing` class
*   [[XML Parsing#Transmitter Loading (<transmitter>)]]  (Link to specific section on another page)
*   [[Pulse Handling]]

## Validation Status
*   Basic run completion tested in regression suite.
*   No specific tests validating pulse timing accuracy against PRF, PRF quantization effects, or waveform fidelity after rendering.
*   **Priority:** Medium