## Description

This capability adds Additive White Gaussian Noise (AWGN) to the rendered complex IQ signal samples within a specific time window during the output generation process (primarily for HDF5 export). The amount of noise added is determined by the `Receiver` object's configured noise temperature, accessed via `recv->getNoiseTemperature()`. The noise power is calculated based on this temperature and an assumed noise bandwidth, which is derived as half the complex sampling rate of the signal *at the point noise is added* (calculated using `params::rate() * params::oversampleRatio() / 2`). The random noise samples themselves are generated using the `noise::WgnGenerator` class.

## Assumptions

*   Assumes the thermal noise inherent in the receiver system is accurately modeled as Additive White Gaussian Noise (AWGN), meaning it follows a Gaussian distribution and has a flat power spectral density across the bandwidth of interest.
*   Assumes the configured `Receiver` noise temperature (`T`) is constant over the calculated noise bandwidth (`B`).
*   Assumes the effective noise bandwidth (`B`) is appropriately represented by half the complex sampling rate of the data window before any final downsampling (`rate/2`).
*   Assumes the standard thermal noise power formula (Noise Power Spectral Density proportional to `kT`, where `k` is Boltzmann's constant) is the correct physical model to use for converting noise temperature to noise power/variance.
*   Assumes the `noise::WgnGenerator` implementation correctly produces statistically appropriate pseudo-random samples following a zero-mean Gaussian distribution with the specified variance.

## Limitations

*   **Scope:** This mechanism models *only* thermal noise (AWGN) originating within the receiver model. It does not account for other potential noise sources like external interference, sky noise (unless implicitly included in the noise temperature), quantization noise (handled separately by the ADC simulation step), or non-Gaussian noise phenomena.
*   **Bandwidth Model:** The noise bandwidth is rigidly calculated based on the sampling rate (`rate/2`) before downsampling. This is a simplification and may not perfectly match the noise equivalent bandwidth of a real receiver's analog filters or subsequent digital filters.
*   **Timing of Addition:** Noise is added to the potentially oversampled signal *before* the final downsampling step (if `params::oversampleRatio() > 1`) during HDF5 export. The interaction between the added noise and the downsampling filter might slightly alter the noise characteristics (e.g., power, spectral shape) in the final output compared to adding noise at the final output sample rate.
*   **Noise Power Calculation:** The conversion from noise temperature to the required noise variance for the `WgnGenerator` relies on the `noise::noiseTemperatureToPower` utility, which implements the standard kTB formula. The accuracy is dependent on the configured value of Boltzmann's constant (`params::boltzmannK()`) and the validity of the bandwidth assumption.

## Related Components

*   `receiver_export.cpp::addNoiseToWindow` (Function performing the noise addition)
*   `receiver_export.cpp::exportReceiverBinary` (Calling context, primarily for HDF5)
*   `noise::WgnGenerator` (Class generating the Gaussian noise samples)
*   `noise::noiseTemperatureToPower` (Utility function for Temperature -> Power conversion)
*   `Receiver` class (Provides `getNoiseTemperature()`)
*   `params::rate()`, `params::oversampleRatio()` (Parameters defining the sampling rate used for bandwidth calculation)
*   `params::boltzmannK()` (Physical constant used in noise power calculation)

## Validation Status

*   **Needs Verification:** The statistical properties (mean, variance, distribution) of the noise added to the output signal require confirmation. The final noise power level in the output should be validated against the input noise temperature configuration.
*   **Key Areas for Validation:**
    *   Verify that the variance (or power spectral density) of the noise in the output HDF5 file matches the expected value calculated from the configured `Receiver` noise temperature, the Boltzmann constant, and the assumed bandwidth (`rate/2`), accounting for potential scaling during export.
    *   Confirm statistically that the added noise samples follow a Gaussian distribution (e.g., using histograms, Q-Q plots, or goodness-of-fit tests on the noise component of the output data).
    *   Check that the noise appears approximately white (flat power spectral density) across the Nyquist bandwidth of the final *output* signal, considering the pre-downsampling addition.
    *   Test behavior with edge cases, such as a configured noise temperature of zero.
*   **Priority:** Medium-High