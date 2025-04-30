## Description
This model represents a target that reflects radar energy equally in all directions, regardless of the incoming angle of the radar wave or the outgoing angle towards the receiver. It is configured in the XML simulation file within a `<target>` element by setting the `rcs` type attribute to `"isotropic"` and providing a single numerical `<value>` element representing the Radar Cross-Section (RCS) in square meters (m²).

Example XML:
```xml
<target name="SimpleTarget">
    <rcs type="isotropic">
        <value>1.0</value> <!-- RCS value in m^2 -->
    </rcs>
</target>
```

## Assumptions
*   Assumes the target's scattering behavior is truly uniform across all aspect angles (both incoming and outgoing).
*   Assumes the single numerical value provided in the `<value>` tag is the correct RCS value in square meters (m²) for this uniform scattering.

## Limitations
*   **Angle Independence:** This model completely ignores the effect of target shape and aspect angle on the reflected energy. Real-world targets almost always have RCS values that vary significantly with viewing angle.
*   **Simplicity:** It provides a very simplistic representation of a target, suitable primarily for basic simulation scenarios, system calibration checks, or when the exact angular RCS characteristics are unknown or unimportant for the specific simulation goal. It cannot model complex scattering phenomena.

## Related Components
*   **XML Parsing:** `xml_parser.cpp::parseTarget` (Reads the `type="isotropic"` attribute and the `<value>`).
*   **Class Definition:** `target.h::IsoTarget` (Specific class implementation). `target.h::createIsoTarget` (Factory function).
*   **Core Logic:** `target.cpp::IsoTarget::getRcs` (Function that returns the stored constant RCS value, ignoring any angle input).
*   **Usage:** `sim_threading.cpp::solveRe` (Calls `target->getRcs()` during the radar equation calculation).
*   **Related Wiki Pages:** [[Target Models]], [[XML Parsing]]

## Validation Status
*   **Needs Verification:** Basic verification required.
*   **Key Areas for Validation:**
    *   Confirm that the `getRcs` method consistently returns the exact value specified in the XML configuration, regardless of simulated geometry (incoming/outgoing angles).
    *   Verify that the value is correctly used in the radar equation calculation within `solveRe`.
    *   Check configuration parsing correctly reads the value and type.
*   **Priority:** Low (Due to the model's simplicity, validation is straightforward, but it's fundamental).