## Description
This model applies no fluctuation scaling to the target's Radar Cross Section (RCS). It is selected in the XML configuration by setting the target's `<model>` element `type` attribute to `"constant"`. This model effectively returns a scaling factor of 1.0 from its `sampleModel()` method and serves as the default behavior if no explicit `<model>` element is provided for a target.

## Assumptions
*   Assumes that the underlying `sampleModel()` method returning `1.0` correctly represents the absence of any fluctuation scaling applied to the target's base RCS.

## Limitations
*   **Simplicity:** This is a trivial model that does not simulate any statistical variation in target RCS over time or aspect angle changes. It serves primarily as a placeholder or an explicit way to disable fluctuation modeling.

## Related Components
*   `target::RcsConst` class (implements the constant fluctuation model in `target.h`)
*   `target::RcsConst::sampleModel()` method (core logic returning 1.0)
*   XML Target Parsing (logic within `xml_parser.cpp::parseTarget` selects this model based on `type="constant"` or lack of a `<model>` tag)
*   [[Target Models]] (Category Page)
*   [[XML Parsing]] (Category Page)

## Validation Status
*   **Needs Verification:** While simple, confirm it is correctly applied both when explicitly set (`type="constant"`) and when defaulted (no `<model>` tag present in the target definition).
*   **Key Areas for Validation:**
    *   Verify that the output power/amplitude matches expectations for a non-fluctuating target when this model is active (i.e., scaling factor is consistently 1.0).
    *   Confirm it acts as the default model if the `<model>` tag is omitted in the XML target definition.
    *   Ensure the `sampleModel()` method consistently returns exactly 1.0 during simulation runs.
*   **Priority:** Low (Due to simplicity, but important to confirm default behavior)