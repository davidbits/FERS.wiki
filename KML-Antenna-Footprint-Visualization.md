## Description
This feature, part of the standalone `ferskml` tool, provides a *basic* visualization of antenna footprints within the generated KML file. It currently only supports specific antenna types: it draws a fixed-radius circle for antennas defined with `pattern="isotropic"` in the FERS XML, and attempts to draw lines representing the approximate 3dB beamwidth for antennas defined with `pattern="sinc"`.

## Assumptions
*   Assumes the antenna's `pattern` attribute in the FERS XML is explicitly set to either `"isotropic"` or `"sinc"` for any footprint visualization to occur.
*   Assumes that for `pattern="sinc"`, the necessary child elements (`<alpha>`, `<beta>`, `<gamma>`) exist within the corresponding antenna definition (or potentially globally accessible within the XML) and contain valid parameters.
*   Assumes the internal formula used (`sinc_antenna_gain`) accurately models the sinc pattern sufficiently to calculate an approximate 3dB beamwidth.
*   Assumes a `<startazimuth>` tag exists within the antenna definition for patterned antennas (`sinc`) to orient the beamwidth lines correctly.

## Limitations
*   **Limited Pattern Support:** Only explicitly handles `pattern="isotropic"` and `pattern="sinc"`. No visualization is generated for antennas using file-based patterns (`pattern="xml"`, `pattern="file"`), other mathematical models (`gaussian`, `squarehorn`, `parabolic`), or Python-defined patterns.
*   **Sinc Parameter Dependency:** The visualization for sinc patterns is entirely dependent on the presence and correct interpretation of the `<alpha>`, `<beta>`, and `<gamma>` parameters in the XML. If these are missing or incorrect, the visualization may fail or be inaccurate.
*   **Isotropic Radius Hardcoding:** The circle representing isotropic antennas uses a hardcoded radius (reportedly 20km), which is not configurable and may not be representative.
*   **2D Ground Projection:** The visualization is simplified to a 2D projection onto the ground (a circle or lines). It does not represent the full 3D antenna pattern volume or elevation characteristics.

## Related Components
*   `ferskml` standalone tool executable.
*   KML generation logic within `ferskml` related to antenna processing.
*   FERS XML Scenario file format (specifically `<antenna>` elements with `pattern` attribute and parameters like `<alpha>`, `<beta>`, `<gamma>`, `<startazimuth>`).
*   [[KML Visualizer]] (Parent category page).
*   [[Antenna Models]] (As it reads FERS antenna definitions).

## Validation Status
*   **Needs Verification:** This functionality is part of the standalone `ferskml` tool and is likely *not* covered by the main FERS C++ regression tests. Its current operational status and accuracy need explicit verification.
*   **Key Areas for Validation:**
    *   Confirm KML generation for `pattern="isotropic"` antennas (does the circle appear as expected?).
    *   Confirm KML generation for `pattern="sinc"` antennas with valid parameters (do the lines appear correctly oriented?).
    *   Verify the visual output in a KML viewer (e.g., Google Earth) for both supported cases against the XML definitions.
    *   Test behaviour when required parameters (`alpha`, `beta`, `gamma`, `startazimuth`) for sinc antennas are missing or invalid in the XML.
    *   Confirm that no footprint visualization is generated for unsupported antenna pattern types (file, gaussian, etc.).
*   **Priority:** Low (Compared to core simulation physics and functional outputs, unless KML visualization is identified as a critical diagnostic tool for current development or research needs).