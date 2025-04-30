## Description

Loads the main simulation definition from a user-specified XML file, serving as the primary input configuration for a FERS simulation run.

## Assumptions

*   Assumes the provided filename points to an existing file that the application has permission to read.
*   Assumes the file contains well-formed XML content that can be successfully parsed by the underlying `libxml2` library.

## Limitations

*   **Dependency on libxml2:** The core XML parsing functionality relies entirely on the external `libxml2` library. Consequently, error messages generated for malformed XML or file access issues during the initial read often originate directly from `libxml2` and may vary in user-friendliness or detail.
*   **File-Based Input Only:** This mechanism is designed specifically for loading simulation definitions from files located on the filesystem. There is no built-in support within this loading path for accepting XML definitions directly from other sources, such as network streams or in-memory string buffers.

## Related Components

*   `xml_parser.cpp::parseSimulation` (Higher-level function coordinating the overall XML parsing process)
*   `libxml_wrapper.cpp::XmlDocument::loadFile` (Wrapper function directly invoking the `libxml2` file reading functionality)
*   `libxml2` library (External dependency performing the actual file reading and initial XML parsing)
*   [[XML Structure Parsing Utilities]] (Lower-level utilities for navigating the parsed XML)
*   [[XML Modular Scenarios (Include)]] (This feature is processed *after* the initial file load)
*   [[XML Validation (DTD-XSD)]] (Validation is typically performed *after* the initial file load and potential merging of includes)

## Validation Status

*   **Needs Verification:** While core loading of valid files is implicitly tested by any successful simulation run, the robustness of error handling for various failure conditions needs specific verification.
*   **Key Areas for Validation:**
    *   Behavior when the specified XML file does not exist.
    *   Behavior when the specified XML file exists but lacks read permissions.
    *   Behavior when the file exists but contains fundamentally malformed XML (e.g., mismatched tags, invalid characters) *before* FERS-specific structure or DTD/XSD validation occurs.
    *   Ensuring error messages are reasonably informative to the user (within the constraints imposed by `libxml2`).
*   **Priority:** Medium (Core functionality is essential, but robust error handling significantly impacts usability)