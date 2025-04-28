## Description
Models a target that reflects radar energy equally in all directions, regardless of the incident or observation angle. This is configured in the XML simulation file using the `<rcs>` element with `type="isotropic"` and specifying the constant RCS value within a child `<value>` element (expected in square meters).

## Assumptions
*   Assumes the target's Radar Cross Section (RCS) is truly constant and independent of aspect angle (both incoming and outgoing directions).
*   Assumes the numeric value provided in the XML `<value>` tag represents the correct RCS in square meters (m²).

## Limitations
*   **Angle Independence:** This model cannot represent any angle-dependent RCS characteristics, which are common in realistic targets.
*   **Simplicity:** It provides a very simplistic representation suitable primarily for basic simulation scenarios, initial testing, or calibration purposes where a constant, known reflector is needed.

## Related Components
*   **Parsing:** `xml_parser.cpp::parseTarget` (Reads `type` attribute and `<value>` child element)
*   **Class:** `target.h::IsoTarget` (Specific implementation class inheriting from `Target`)
*   **Factory:** `target.h::createIsoTarget` (Helper function potentially used to instantiate the object)
*   **Core Logic:** `target.cpp::IsoTarget::getRcs` (Method implementing the RCS lookup; returns the stored `_rcs` value and ignores angle inputs)
*   **Usage:** `sim_threading.cpp::solveRe` (Calls `target->getRcs()` as part of the radar equation calculation)
*   **Wiki Link:** [[Target Models]]
*   **Wiki Link:** [[XML Parsing]] <!-- Consider linking to a specific Target parsing section if available -->

## Validation Status
*   Basic run completion involving targets implicitly uses this functionality, likely exercised by existing regression tests.
*   No specific tests validating that the `IsoTarget::getRcs` method consistently returns the exact value configured in the XML, irrespective of the angle parameters passed to it.