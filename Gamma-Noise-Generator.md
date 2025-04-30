## Description
Provides a stream of random numbers following a Gamma probability distribution. This is achieved through the `noise::GammaGenerator` class, which implements the common `noise::NoiseGenerator` interface. It is intended for scenarios where Gamma-distributed randomness is required, potentially including the simulation of certain types of signal fluctuations (e.g., related to Chi-Square distributions).

## Assumptions
*   Assumes that the Gamma distribution is the correct statistical model required for the specific simulation context where this generator is used.
*   Assumes the shape parameter `k` provided during instantiation accurately represents the desired Gamma distribution characteristics (e.g., related to degrees of freedom in a Chi-Square context).
*   Assumes the underlying standard pseudo-random number generator (likely `std::mt19937` initialized via `noise::ensureInitialized`) provides sufficient randomness.

## Limitations
*   **Dependency on Standard Library:** Relies entirely on the C++ standard library's `std::gamma_distribution` implementation for generating the random variates. The statistical properties depend on the quality and correctness of this library function.
*   **Fixed Scale Parameter (Beta):** The scale parameter (often denoted as β or θ) of the Gamma distribution is hardcoded to `1.0` within the `GammaGenerator` constructor. This generator cannot be used to directly model Gamma distributions with scale parameters other than 1.0 without external scaling of the output.

## Related Components
*   Class: `noise::GammaGenerator`
*   Interface: `noise::NoiseGenerator`
*   Standard Library: `<random>` (`std::gamma_distribution`, underlying RNG)
*   File: `noise_generators.h`
*   File: `noise_utils.cpp`

## Validation Status
*   **Needs Verification:** The statistical properties of the output stream have not been explicitly verified against theoretical Gamma distributions within the FERS testing framework.
*   **Key Areas for Validation:**
    *   Verify that the output samples follow the expected Gamma distribution for various valid shape parameters (`k`).
    *   Check the mean and variance of the generated samples against the theoretical mean (`k*β` = `k`) and variance (`k*β²` = `k`) of the Gamma(k, 1.0) distribution.
    *   Perform statistical goodness-of-fit tests (e.g., Chi-squared test, Kolmogorov-Smirnov test) to compare the empirical distribution of generated samples against the theoretical Gamma probability density function (PDF).
*   **Priority:** Medium (Potentially High if used for core fluctuation models like Chi-Square/Swerling, requires confirmation of usage).