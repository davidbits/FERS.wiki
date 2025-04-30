## Description

Provides a theoretical antenna gain pattern based on a uniformly illuminated circular parabolic aperture. This model is selected in the XML configuration using `pattern="parabolic"` within an `<antenna>` definition, requiring a `<diameter>` parameter specifying the dish diameter.

## Assumptions

*   Assumes the mathematical formula implemented for a uniformly illuminated parabolic aperture accurately represents the desired theoretical pattern.
*   Assumes the provided `<diameter>` parameter in the XML configuration correctly represents the physical diameter of the dish in the simulation's units (likely meters).
*   Assumes the wavelength (`lambda`) passed into the `getGain` function correctly corresponds to the simulation's operating frequency.
*   Assumes the `j1C` helper function and the underlying `std::cyl_bessel_j` (first-order Bessel function of the first kind) from the C++ standard library provide correct and numerically stable results.

## Limitations

*   **Simplified Model (Uniform Illumination):** This model assumes uniform illumination across the aperture, which is an idealization. Real parabolic antennas have non-uniform illumination patterns (e.g., tapered) due to the feed antenna.
*   **Excludes Real-World Effects:** Does not model common real-world antenna effects such as feed blockage (where the feed antenna itself blocks part of the aperture), spillover (energy from the feed missing the dish), or surface inaccuracies.
*   **Scalar Angle Dependency:** The gain calculation relies on a scalar angle derived from the direction vector, potentially simplifying the geometric relationship compared to methods using full vector differences.
*   **Standard Library Reliance:** The accuracy and performance depend directly on the C++ standard library's implementation of the Bessel function (`std::cyl_bessel_j`).

## Related Components

*   **Parsing:** `xml_parser.cpp::parseAntenna` (Handles reading the XML configuration)
*   **Class Definition:** `antenna_factory.h::Parabolic` (The C++ class representing this model)
*   **Core Logic:** `antenna_factory.cpp::Parabolic::getGain` (Contains the gain calculation formula)
*   **Helpers/Dependencies:**
    *   `antenna_factory.cpp::j1C` (Helper potentially related to Bessel function argument scaling)
    *   `core::besselJ1` (Likely a wrapper or utility using `std::cyl_bessel_j`)
    *   `std::cyl_bessel_j` (C++ standard library Bessel function)

## Validation Status

*   **Needs Verification:** The implementation should be verified against known theoretical results for a uniformly illuminated parabolic dish pattern.
*   **Key Areas for Validation:**
    *   Compare calculated gain values against textbook formulas or standard Bessel function plots for various angles and diameter/wavelength ratios.
    *   Verify the correct handling and scaling of the input `diameter` and `wavelength` parameters.
    *   Assess the impact of using a scalar angle calculation versus a full vector approach, especially for off-axis angles.
    *   Confirm the numerical stability and correctness of the `j1C` helper and standard library Bessel function usage.
*   **Priority:** Medium (It's a standard theoretical model, but simplifications and dependencies warrant checking).