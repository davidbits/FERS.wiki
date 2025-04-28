## Description
This model represents a target that reflects radar energy equally in all directions, regardless of the incoming or outgoing signal angles. It is configured in the XML using the `<rcs>` element within a `<target>` definition, setting `type="isotropic"` and providing a single child `<value>` element representing the Radar Cross Section in square meters.

## Assumptions
*   Assumes the target's Radar Cross Section (RCS) is truly constant and independent of the aspect angle (both incoming and outgoing signal directions).
*   Assumes the single numeric `<value>` provided in the XML configuration represents the correct RCS value in square meters (m²).

## Limitations
*   **Angle Independence:** Cannot model any variation in RCS based on the target's aspect angle relative to the transmitter or receiver. The same RCS value is returned for all geometries.
*   **Simplicity:** This is a highly simplistic model suitable primarily for basic scenario testing, system calibration checks, or when detailed target characteristics are unknown or irrelevant.

## Related Components
*   [[XML Parsing]]: The `parseTarget` function in `xml_parser.cpp` reads the `type="isotropic"` attribute and the `<value>`.
*   Class: `target::IsoTarget` (in `target.h`) implements the model logic.
*   Factory: `target::createIsoTarget` (in `target.h`) instantiates the model during parsing.
*   Method: `target::IsoTarget::getRcs(inAngle, outAngle)` (in `target.cpp`) contains the core logic, which simply returns the stored `_rcs` value and ignores the angle inputs.
*   Usage: The `solveRe` function (in `sim_threading.cpp`) calls the target's `getRcs` method during the simulation loop to get the target's cross-section for power calculations.
*   [[File-based RCS]]: Provides an alternative, angle-dependent RCS model.

## Validation Status
*   **Needs Verification:** While implicitly used in simulations, explicit verification of the returned value and angle independence is required.
*   **Key Areas for Validation:**
    *   Confirm that the value returned by `IsoTarget::getRcs` exactly matches the numeric value provided in the XML `<value>` tag.
    *   Verify that the returned value is independent of the `inAngle` and `outAngle` parameters passed to `getRcs` across various angle combinations.
    *   Confirm the assumed unit (m²) aligns with how the value is used in the radar equation calculations within `solveRe`.
*   **Priority:** Low (Due to simplicity, but essential for baseline correctness).