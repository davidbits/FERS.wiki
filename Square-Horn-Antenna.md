## Description

This model implements a theoretical radiation pattern for a square horn antenna. It is configured in the XML simulation file by setting the `pattern` attribute of an `<antenna>` element to `"squarehorn"`. A `<diameter>` parameter (likely representing the side length 'a' of the square aperture) must also be provided within the `<antenna>` element's parameters section.

The gain calculation relies on a mathematical formula involving the sinc function.

## Assumptions

*   Assumes the mathematical formula implemented in `SquareHorn::getGain` correctly represents the theoretical far-field pattern of a uniformly illuminated square aperture horn.
*   Assumes the `<diameter>` parameter specified in the XML corresponds to the side length 'a' used in the theoretical formula.
*   Assumes the wavelength (`lambda`), passed into the `getGain` function, is correct and consistent with the simulation's carrier frequency.
*   Assumes the `antenna_factory::sinc` helper function provides a correct implementation of the sinc function (sin(x)/x).
*   Assumes the scalar angle calculated by `Antenna::getAngle` between the antenna's pointing direction and the target direction is the appropriate input angle for the 1D pattern formula being used.

## Limitations

*   **Simplified Theoretical Model:** Represents an idealized square horn (e.g., uniform aperture illumination) and does not account for real-world effects like manufacturing tolerances, edge diffraction complexities beyond the basic model, feed structure interactions, or impedance mismatch losses.
*   **Scalar Angle Usage:** Utilizes a single scalar angle derived from `Antenna::getAngle`. This might simplify the 3D pattern, potentially assuming symmetry or neglecting details captured by separate azimuth/elevation components used in other models.

## Related Components

*   **XML Parsing:** `xml_parser.cpp::parseAntenna` (Handles loading antenna configuration from XML)
*   **Class Definition:** `antenna_factory.h::SquareHorn` (Defines the specific antenna model class)
*   **Gain Logic:** `antenna_factory.cpp::SquareHorn::getGain` (Contains the core formula implementation)
*   **Helper Function:** `antenna_factory.cpp::sinc` (Provides the sinc calculation)
*   **Angle Calculation:** `Antenna::getAngle` (Inherited method used to get the input angle)
*   [[Antenna Base Class]] (Inherits common interface)
*   [[XML Parsing]] (Related to configuration loading)

## Validation Status

*   **Needs Verification:** The correctness of the implemented formula against standard antenna theory texts needs confirmation. The interpretation and usage of the `<diameter>` parameter should be verified.
*   **Key Areas for Validation:**
    *   Compare the implemented `getGain` formula with textbook equations for a square horn aperture.
    *   Verify that the `<diameter>` XML parameter is correctly interpreted as the side length 'a' in the formula.
    *   Test the gain output for known angles (e.g., boresight, first nulls if predictable) against theoretical values for a given dimension and wavelength.
    *   Assess the impact of using the scalar `Antenna::getAngle` versus a vector-based angle approach, especially for off-axis performance.
*   **Priority:** Low (Unless square horns are a specific focus of intended simulation scenarios)