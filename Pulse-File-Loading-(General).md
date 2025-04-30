## Description

FERS loads the complex baseband representation of a radar pulse waveform from external files specified in the simulation configuration (XML). This loading mechanism relies on the file extension to determine the format and dispatch to the appropriate specific loading function (either for `.csv` or `.h5` files). This process is typically initiated when parsing the pulse definition within the XML scenario file (e.g., within `parsePulse`).

## Assumptions

*   Assumes the filename provided in the XML configuration corresponds to an existing file that FERS has permission to read.
*   Assumes the file extension (`.csv` or `.h5`) accurately reflects the internal format of the file content.
*   Assumes that only files with `.csv` or `.h5` extensions are intended to be loaded as pulse definitions via this mechanism.

## Limitations

*   **Limited Format Support:** Only Comma-Separated Value (`.csv`) and HDF5 (`.h5`) file formats are currently supported for loading pulse waveforms. Other common formats (e.g., plain binary arrays, MATLAB `.mat` files) cannot be loaded directly.
*   **Basic Error Handling:** If the specified file is not found or if the file has an extension other than `.csv` or `.h5`, the loading process fails by throwing a `std::runtime_error`. The error message might be generic and may not provide detailed user guidance.
*   **Platform Path Dependency (Potential):** While the use of `std::filesystem` helps, interpreting file paths (relative vs. absolute) provided in the XML could potentially exhibit platform-dependent behavior if not carefully managed across different operating systems (Windows, Linux, macOS).

## Related Components

*   Code:
    *   `pulse_factory.h` / `pulse_factory.cpp` (Specifically `loadPulseFromFile`, `hasExtension`)
*   Wiki Pages:
    *   [[Pulse XML Definition]] (Specifies the filename)
    *   [[Pulse CSV File Loading]] (Specific loader function)
    *   [[Pulse HDF5 File Loading]] (Specific loader function)
    *   [[XML Parsing]] (Context where loading is typically invoked)
    *   `Signal` class (Where the loaded data is stored)

## Validation Status

*   **Needs Verification:** Robustness of file handling across different valid and invalid scenarios. Clarity of error messages. Cross-platform path interpretation consistency.
*   **Key Areas for Validation:**
    *   Verify that files with `.csv` extension are correctly dispatched to the CSV loader.
    *   Verify that files with `.h5` extension are correctly dispatched to the HDF5 loader.
    *   Verify appropriate `std::runtime_error` is thrown for non-existent file paths.
    *   Verify appropriate `std::runtime_error` (or similar) is thrown for files with unsupported extensions (e.g., `.txt`, `.bin`).
    *   Test loading using various path specifications (relative paths, absolute paths) on the primary target OS (and others if feasible).
*   **Priority:** Medium (Core functionality for defining custom pulses, likely works but robustness and error handling need confirmation).