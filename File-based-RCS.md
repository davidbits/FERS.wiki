## Description

Allows loading angle-dependent Radar Cross Section (RCS) data for a target from a custom external XML file. This is configured within the target definition using the `<rcs>` element with `type="file"` and specifying a `filename` attribute pointing to the external XML data file.

## Assumptions

*   **File Existence & Format:** Assumes the specified XML file exists, is readable, and is well-formed according to the specific structure expected by `loadTargetGainAxis`. This structure requires `<elevation>` and `<azimuth>` root elements, each containing multiple `<rcssample>` child elements with nested `<angle>` and `<rcs>` tags.
*   **Angle Units:** Assumes the `<angle>` values within the XML file are in the degrees.
*   **Angle Calculation:** Assumes the specific angle calculation performed in `FileTarget::getRcs` (e.g., `t_angle = inAngle + outAngle` mentioned in notes, lookup using `azimuth/2`, `elevation/2`) is the physically correct representation for the data format (e.g., perhaps intended for bistatic angle calculations). This needs verification.
*   **RCS Value Units:** Assumes the `<rcs>` values within the XML file represent the Radar Cross Section in square meters (m²).
*   **Az/El Combination Method:** Assumes combining the looked-up azimuth and elevation RCS values via `sqrt(azi_value * elev_value)` is a physically meaningful representation for the target's RCS.
*   **Interpolation:** Assumes the `interp::InterpSet` class performs suitable interpolation (e.g., linear, spline – needs verification) between the discrete sample points defined in the XML file.

## Limitations

*   **Fixed XML Format:** Only supports the specific, custom XML format defined by and parsed within the `loadTargetGainAxis` function. It cannot parse other common RCS data formats (e.g., standard measurement data tables, CAD-based scattering center files).
*   **Separability Assumption:** The method of combining azimuth and elevation RCS contributions (`sqrt(azi_value * elev_value)`) implicitly assumes that the target's 3D RCS pattern is separable into independent azimuth and elevation components. This may not accurately represent complex, non-separable 3D scattering patterns.
*   **Interpolation Dependency:** The accuracy of the RCS lookup for angles between defined sample points depends entirely on the behavior and suitability of the `interp::InterpSet` interpolation method used internally (e.g., linear interpolation might be inaccurate for sparse or rapidly changing RCS data).
*   **Lookup Failure:** The implementation throws a fatal error if an angle lookup fails (e.g., if the calculated lookup angle falls outside the range defined by the samples in the XML file), potentially halting the simulation.
*   **Polarization Disabled:** Cannot model polarization-dependent scattering effects. The underlying code (`PsMatrix`) related to polarization is non-functional.

## Related Components

*   **Configuration:** `<target>` XML element with `<rcs type="file" filename="...">`.
*   **Parsing:** `xml_parser.cpp::parseTarget` (reads type/filename).
*   **Core Class:** `target.h::FileTarget` (inherits `Target`).
*   **Factory Function:** `target.h::createFileTarget`.
*   **Loading Logic:** `target.cpp::FileTarget::FileTarget` (constructor, calls loader), `target.cpp::loadTargetGainAxis` (parses XML samples).
*   **Data Storage:** `target.h::FileTarget::_azi_samples`, `_elev_samples` (using `interp::InterpSet`).
*   **Runtime Logic:** `target.cpp::FileTarget::getRcs` (calculates angles, performs lookup, combines Az/El).
*   **Usage:** `sim_threading.cpp::solveRe` (calls `target->getRcs()`).
*   **Wiki Links:** [[Target Models]], [[XML Parsing]]

## Validation Status

*   **Needs Verification:** The core functionality likely requires specific validation tests.
*   **Key Areas for Validation:**
    *   Verify correctness against known RCS patterns loaded via the specific XML format.
    *   Confirm the angle units (degrees/radians) expected by the XML loader and angle calculations.
    *   Validate the `t_angle = inAngle + outAngle` (or similar) calculation and the `azimuth/2`, `elevation/2` lookup logic against the intended physical interpretation (e.g., bistatic angle).
    *   Assess the accuracy impact of the `sqrt(azi_value * elev_value)` combination method for known non-separable patterns.
    *   Characterize the behavior and accuracy of the `interp::InterpSet` interpolation.
    *   Test edge cases for angle lookups (inside/outside defined range).
*   **Priority:** Medium-High (due to complexity, assumptions, and potential for inaccuracies).