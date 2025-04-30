## Description
A placeholder virtual function `getNoiseTemperature()` exists within the base `Antenna` class. However, the base implementation simply returns 0 and contains a "TODO" comment, indicating that the functionality is not currently implemented. No derived antenna models override this to provide a meaningful implementation.

## Assumptions
*   N/A (This feature is not implemented).

## Limitations
*   **Functionality Missing:** The core limitation is that the capability to model antenna noise temperature based on antenna characteristics (e.g., pattern, efficiency, physical temperature) or pointing direction (e.g., sky noise, ground noise) is completely absent from the simulation.
*   **Impact:** FERS cannot simulate the contribution of the antenna itself to the overall system noise temperature. The receiver noise temperature calculation (`Receiver::getNoiseTemperature`) relies on the antenna's contribution, which is currently always zero.

## Related Components
*   `Antenna` base class (specifically `Antenna::getNoiseTemperature()`)
*   All derived antenna classes (as they inherit the unimplemented function)
*   `Receiver` class (as it calls `Antenna::getNoiseTemperature()` as part of its own noise calculation)

## Validation Status
*   **Needs Verification:** This functionality requires implementation before any validation can occur.
*   **Key Areas for Validation (Post-Implementation):**
    *   Verification against theoretical models of antenna noise (e.g., sky temperature models, ohmic loss contributions).
    *   Testing the integration with the `Receiver` noise model.
    *   Validation across different antenna types and pointing scenarios.
*   **Priority:** Low (Unless accurate system noise figure modeling becomes a high priority for specific simulation goals).