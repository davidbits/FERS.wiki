## Description

This feature provides an optional mechanism to validate the simulation's XML configuration file against predefined structural rules. The validation uses embedded Document Type Definition (DTD) and XML Schema Definition (XSD) schemas (`fers_xml_dtd` and `fers_xml_xsd`). This check is performed after any external XML files included via the `<include>` directive have been merged into the main document, and its execution is controlled by a runtime flag. The goal is to catch structural errors or typos in the XML configuration before the simulation attempts to parse potentially invalid data.

## Assumptions

*   Assumes the embedded schema data (`fers_xml_dtd`, `fers_xml_xsd`) is accurate, complete, and available to the simulator at compile time.
*   Assumes the underlying `libxml2` library's implementation of DTD and XSD validation is correct and sufficient for FERS's needs.
*   Assumes the validation step is intended to occur *after* all `<include>` directives have been processed and merged into a single document structure.
*   Assumes the runtime flag controlling validation is correctly checked to determine if validation should proceed.

## Limitations

*   **Optional Nature:** Validation is not mandatory and can be skipped via the runtime flag. Simulations can run with potentially invalid XML structure if validation is disabled.
*   **External Dependency (libxml2):** The entire validation process relies on the external `libxml2` library. Any bugs or limitations within `libxml2`'s validation logic will directly affect FERS. Error reporting originates from `libxml2` (though potentially wrapped in FERS's `XmlException`).
*   **Schema Dependency:** The quality and usefulness of the validation depend entirely on the accuracy and completeness of the embedded DTD and XSD schemas (`fers_xml_dtd`, `fers_xml_xsd`). If the schemas are incorrect or incomplete, validation may pass invalid files or fail valid ones.
*   **Merged Document Validation Only:** Validation is performed only on the final, fully merged XML document structure. It does not validate included XML fragments independently *before* they are merged, potentially making the source of an error harder to pinpoint if it originates from an included file.

## Related Components

*   **Orchestration Code:** `xml_parser.cpp::validateXml`
*   **Core Validation Code:** `libxml_wrapper.cpp::XmlDocument::validateWithDtd`, `libxml_wrapper.cpp::XmlDocument::validateWithXsd`
*   **External Library:** `libxml2`
*   **Schema Data:** Embedded `fers_xml_dtd`, `fers_xml_xsd`
*   **Related Wiki Pages:** [[XML Modular Scenarios (Include)]], [[XML Scenario Loading]]

## Validation Status

*   **Needs Verification:** While implemented, the *effectiveness* of the validation needs verification. Specifically, confirming that the embedded schemas accurately reflect the required FERS XML structure and that validation correctly identifies common configuration errors.
*   **Key Areas for Validation:**
    *   Test validation with intentionally malformed XML files (violating DTD/XSD rules) to ensure errors are caught and reported clearly via `XmlException`.
    *   Test validation with known valid XML files, particularly complex scenarios involving `<include>`, to ensure they pass correctly.
    *   Perform a review of the embedded `fers_xml_dtd` and `fers_xml_xsd` schemas for accuracy and completeness against the actual implementation requirements.
    *   Verify the behavior with the validation flag enabled versus disabled.
*   **Priority:** Medium (Ensuring robust configuration handling is important, but basic functionality exists).