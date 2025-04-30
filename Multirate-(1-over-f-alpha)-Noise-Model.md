## Description

This model generates colored noise, meaning noise whose power is not distributed evenly across all frequencies. Specifically, it aims to approximate a noise signal whose Power Spectral Density (PSD) follows a 1/f^alpha characteristic (often associated with flicker noise or other physical processes).

The implementation uses a hierarchical filter bank structure (`FAlphaBranch`) composed of Infinite Impulse Response (IIR) filters (`IirFilter`, `DecadeUpsampler`) to shape the output of a basic White Gaussian Noise (WGN) source.

## Assumptions

*   Assumes the specific filter bank structure implemented accurately models the desired 1/f^alpha noise characteristic over the relevant frequency range.
*   Assumes the specific, hardcoded IIR filter coefficients used within the implementation (including elliptic filters in `DecadeUpsampler` and various shaping/integration/highpass filters in `FAlphaBranch`) are mathematically correct for the specific, limited `alpha` components they are designed to support.
*   Assumes that White Gaussian Noise (WGN) is an appropriate base noise source to be filtered into the desired colored noise spectrum.
*   Assumes internal scaling factors applied during the filtering process are correct to achieve the desired output noise power and spectral shape.

## Limitations

*   **Restricted Alpha Support:** This is a major limitation. The implementation, specifically `FAlphaBranch::init`, hard-limits the fractional component of `alpha` (`ffrac`) to only 0.0 or 0.5, and the integer component (`fint`) to be less than or equal to 2. This means only specific `alpha` values like 0 (WGN), 0.5, 1.0, 1.5, and 2.0 can be approximated. Arbitrary `alpha` values cannot be modeled.
*   **Hardcoded / Inflexible Filters:** The model relies entirely on hardcoded, obscured filter coefficients within `FAlphaBranch` and a fixed 11th-order elliptic IIR filter within `DecadeUpsampler`. There is no flexibility for the user to specify different filter types, orders, or coefficients to potentially improve accuracy or model different noise characteristics.
*   **Complexity and Validation Difficulty:** The hierarchical filter bank structure is complex, making it difficult to analytically verify its correctness or predict its exact output spectrum without specific testing and analysis.
*   **Potential IIR Instability:** As with any IIR filter implementation, there is a theoretical potential for stability issues, although standard library implementations are generally robust.

## Related Components

*   Code:
    *   `noise_generators.h/.cpp::MultirateGenerator` (Primary class interface)
    *   `falpha_branch.h/.cpp::FAlphaBranch` (Core hierarchical filtering logic)
    *   `dsp_filters.h/.cpp::IirFilter` (Used for shaping/integration filters)
    *   `dsp_filters.h/.cpp::DecadeUpsampler` (Used for 10x upsampling stage, contains hardcoded elliptic filter)
    *   `noise_utils.cpp::wgnSample` (Provides the base WGN input)
*   Wiki Pages:
    *   [[Clock Model Phase and Frequency Noise]] (This model is the primary consumer of `MultirateGenerator`)
    *   [[WGN Generator]] / [[WGN Sample (Basic)]]

## Validation Status

*   **Needs Verification:** The accuracy and validity of this noise generation model require thorough verification due to its complexity and significant limitations.
*   **Key Areas for Validation:**
    *   Measure the Power Spectral Density (PSD) of the generated noise for the supported `alpha` values (0, 0.5, 1.0, 1.5, 2.0) and compare it against the theoretical 1/f^alpha shape.
    *   Verify the statistical properties of the output noise (e.g., mean, variance) over time.
    *   Confirm practical stability of the IIR filters used.
    *   Assess the performance impact of this complex generation method.
*   **Priority:** High (Due to its use in the core Timing/Clock model and its inherent limitations/complexity)