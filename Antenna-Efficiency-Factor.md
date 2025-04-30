## Description

This feature allows specifying an optional antenna efficiency factor via the `<efficiency>` sub-element within an antenna definition in the XML configuration. This factor is intended to represent overall losses in the antenna system (e.g., ohmic losses, mismatch losses) that reduce the actual gain compared to the theoretical pattern gain. It is stored internally and applied as a simple multiplicative scaling factor to the calculated antenna gain in most models.

## Assumptions

*   Assumes the efficiency factor is a constant scalar value, typically less than or equal to 1.0.
*   Assumes this single factor adequately represents the combined efficiency losses of the antenna.
*   Assumes the factor is applied multiplicatively to the calculated pattern gain.

## Limitations

*   **Scalar Nature:** The efficiency factor is a single, constant value. It cannot model efficiency losses that vary with frequency or the signal's angle of arrival/departure relative to the antenna boresight.
*   **Potential Omission (Gaussian Model):** There is an observation that this efficiency factor might not be correctly applied within the `Gaussian::getGain` method, potentially leading to inconsistent gain calculations when using that specific antenna pattern type compared to others.

## Related Components

*   **XML:** `<efficiency>` element within `<antenna>` definition.
*   **Code:**
    *   `xml_parser.cpp::parseAntenna` (Parses the value from XML).
    *   `antenna_factory.h::Antenna::_loss_factor` (Internal storage member in the base class, confusingly named `_loss_factor` but seems to store efficiency).
    *   `antenna_factory.h::Antenna::setEfficiencyFactor` (Setter method).
    *   Various `getGain()` implementations in derived antenna classes (e.g., `AntennaIsotropic`, `AntennaSinc`, `AntennaXmlFile`, etc., where the factor is applied).
    *   `antenna_models.h::AntennaGaussian::getGain` (Where application needs verification).

## Validation Status

*   **Needs Verification:** Confirmation that the efficiency factor is correctly applied across *all* relevant antenna model types, especially the Gaussian model. Verification that the scaling is applied correctly within the simulation's power calculations (e.g., radar equation).
*   **Key Areas for Validation:**
    *   Test scenarios using different antenna models (Isotropic, File-based, Sinc, Gaussian) with and without the efficiency factor, comparing output power/gain values.
    *   Specifically isolate the `AntennaGaussian::getGain` method in a unit test or targeted simulation to confirm if `_loss_factor` is applied.
    *   Verify that the application scales the power term(s) correctly in the radar equation implementation (`solveRe`).
*   **Priority:** Medium (Fundamental gain calculations are important, and potential inconsistency needs checking).