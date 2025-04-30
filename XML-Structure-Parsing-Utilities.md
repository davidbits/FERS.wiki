## Description

Provides C++ wrapper classes (`XmlElement`, `XmlDocument`) built on top of `libxml2` to navigate the XML Document Object Model (DOM). These wrappers allow accessing element names, retrieving/setting text content, and getting/setting attributes within the parsed XML structure used for FERS configuration files.

## Assumptions

*   Assumes the underlying XML structure being parsed generally conforms to the expected FERS schema or DTD (Document Type Definition).
*   Assumes that methods like `XmlElement::getSafeAttribute` are used only when the attribute is expected to exist based on the schema; otherwise, they are designed to throw an `XmlException`.
*   Assumes that helper functions (like those converting text to numbers in `xml_parser.cpp`) are used with text content that is actually convertible to the target data type (e.g., using `std::stod` on numeric text).
*   Assumes the standard Document Object Model (DOM) representation provided by `libxml2` is sufficient for all necessary parsing tasks within FERS.

## Limitations

*   **Limited Query Capabilities:** The `XmlElement` wrapper primarily supports basic DOM navigation (parent, child lookup by name/index). Complex queries, such as those using XPath beyond simple selection, are not directly exposed through this wrapper API.
*   **Error Handling Reliance:** Detecting missing *optional* elements often requires explicitly checking `XmlElement::isValid()` after attempting retrieval, rather than the wrappers providing more integrated optional-aware access methods.
*   **Exception Propagation:** Type conversion errors during text parsing (e.g., reading non-numeric text as a number via helper functions) typically propagate standard C++ exceptions (`std::invalid_argument`, `std::out_of_range` from `stod`) or the custom `XmlException`, requiring careful `try-catch` handling by the calling code (primarily `xml_parser.cpp`).
*   **Error Message Clarity:** The clarity and detail of error messages for malformed XML or validation failures depend significantly on the underlying `libxml2` library and how its errors are captured and potentially wrapped by `XmlException`.

## Related Components

*   Core Wrappers: `libxml_wrapper.h` (defines `XmlElement`, `XmlDocument`)
*   Key Methods: `XmlElement::getSafeAttribute()`, `XmlElement::getAttribute()`, `XmlElement::getText()`, `XmlElement::setText()`, `XmlElement::childElement()`, `XmlDocument::getRootElement()`
*   Primary Consumer: `xml_parser.cpp` (uses helper functions like `get_child_real_type`, `get_child_bool`, etc., which rely heavily on these wrappers).
*   Underlying Library: `libxml2`
*   [[XML Scenario Loading]]
*   [[XML Validation (DTD-XSD)]]

## Validation Status

*   **Needs Verification:** The robustness and error handling of the wrappers under various edge-case XML inputs (malformed structures, missing optional elements/attributes handled correctly, invalid data types in text causing expected exceptions) should be explicitly verified, although they are implicitly tested by loading valid scenarios.
*   **Key Areas for Validation:**
    *   Correct retrieval of various data types (strings, numbers, booleans) from attributes and text content.
    *   Correct behavior when accessing optional attributes/elements that are missing (using both safe and potentially unsafe methods).
    *   Appropriate exception types and messages thrown for parsing errors (e.g., type conversion failures, required attributes missing when using `getSafeAttribute`).
    *   Navigation correctness (parent, child by name, child by index).
*   **Priority:** Medium (This is core infrastructure and likely exercised by existing scenario tests loading valid files. Direct unit testing focusing on edge cases and error handling would increase confidence.)