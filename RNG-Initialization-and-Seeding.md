## Description

FERS utilizes a single, global instance of the `std::mt19937` Mersenne Twister pseudo-random number generator (PRNG). This generator is initialized lazily (on its first use within the simulation).

The seed value used for initialization is determined by the simulation parameter `params::randomSeed()`.
*   If this parameter is set to `0` (the default), a potentially non-deterministic seed is obtained from `std::random_device`. This typically aims to produce different random sequences on each run.
*   If this parameter is set to any non-zero integer value, that specific value is used directly as the seed. This allows for reproducible sequences of random numbers across multiple runs, provided the rest of the simulation logic is deterministic.

## Assumptions

*   Assumes `std::mt19937` provides a suitable quality of pseudo-random numbers for the simulation's statistical needs (e.g., noise generation, fluctuation models).
*   Assumes `std::random_device` provides sufficient entropy to generate a high-quality non-deterministic seed when the user specifies a seed of 0. (Note: The quality and non-deterministic nature of `std::random_device` can vary by operating system and hardware implementation).
*   Assumes that managing the RNG state globally is adequate for the simulation's concurrency model. (Potential thread-safety issues depend on how the RNG is used by different threads, though `std::mt19937` generation calls themselves are typically thread-safe after initialization if accessed without internal state modification).

## Limitations

*   **Single Global Instance:** Only one PRNG instance exists for the entire simulation process. This can make it difficult to isolate randomness between different simulation components or achieve perfectly reproducible results in specific parts of a simulation if concurrency leads to a non-deterministic order of calls to the generator.

## Related Components

*   `noise_utils.h` / `noise_utils.cpp`: Contains the global `rng` variable and the initialization logic (`ensureInitialized`, `getSeed`).
*   `params::randomSeed()`: The simulation parameter (likely configured via XML or command line) that provides the seed value.
*   [[WGN Generator]]: Uses the global RNG.
*   [[Gamma Noise Generator]]: Uses the global RNG.
*   [[Chi-Square Fluctuation Model]]: Uses the global RNG via `GammaGenerator`.
*   [[Timing Offset Handling]]: May use the global RNG for random offsets.
*   Any other component requiring pseudo-random number generation.

## Validation Status

*   **Needs Verification:** The practical effect of different seed settings (0 vs. non-zero) on simulation reproducibility requires explicit testing.
*   **Key Areas for Validation:**
    *   **Reproducibility (Fixed Seed):** Confirm that running the simulation multiple times with the same *non-zero* seed value results in identical outputs for all stochastic elements (e.g., noise samples, target fluctuations).
    *   **Variability (Seed 0):** Confirm that running the simulation multiple times with the default seed value of `0` results in *different* outputs for stochastic elements across runs.
    *   **Seed Application:** Ensure the `params::randomSeed()` value is correctly read and applied during initialization.
*   **Priority:** Medium (Essential for controlled experiments and result verification)