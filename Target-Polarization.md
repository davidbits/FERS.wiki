## Description
This describes the intended capability to model the polarization scattering characteristics of targets, likely using a Polarization Scattering Matrix (`PsMatrix`). Currently, although code remnants (like the `PsMatrix` class definition and related members/methods within the `Target` class) exist within the codebase, this functionality is **commented out and entirely disabled**.

## Assumptions
*   N/A (Functionality is not implemented).

## Limitations
*   **Functionality Disabled:** The entire feature is non-operational. Code sections related to polarization handling in the `Target` class (e.g., `_psm` member, `getPolarization`, `setPolarization` methods) are commented out.
*   **No Polarization Modeling:** Consequently, FERS currently cannot simulate how target scattering affects the polarization state of the radar signal (e.g., depolarization effects, cross-polar returns).

## Related Components
*   `Target` class (`target.h`) - Contains commented-out members and methods previously intended for polarization.
*   `PsMatrix` class (Definition likely exists, e.g., `psmatrix.h`) - Represents the Polarization Scattering Matrix structure (code exists but is currently unused).
*   [[Target Models]] - Category page.

## Validation Status
*   **Needs Verification:** Confirmation that the feature remains disabled and the relevant code sections are still commented out in the current codebase.
*   **Key Areas for Validation:** N/A (Feature is not implemented, therefore no validation applies).
*   **Priority:** N/A (Feature is not implemented).