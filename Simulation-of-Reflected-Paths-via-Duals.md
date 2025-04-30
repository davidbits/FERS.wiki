## Description

Multipath simulation using the image method is achieved implicitly within the core simulation loop (`sim_threading.cpp::simulatePair`). This loop iterates through all combinations of Transmitter-Target-Receiver pairings present in the `World` model. Because the [[Multipath Image Object Generation]] process creates "dual" Transmitter and Receiver objects with geometrically reflected positions and orientations, these dual objects are included in the iteration.

When a pairing involves a dual object (e.g., Real Transmitter -> Target -> Dual Receiver, or Dual Transmitter -> Target -> Real Receiver), the standard physics calculation function (`sim_threading.cpp::solveRe`) is called using the reflected geometry provided by the dual object's associated Platform (`dual->getPosition()`, `dual->getRotation()`). This effectively calculates the signal parameters (delay, phase, Doppler, power) for a single-bounce specular reflection path via the defined multipath surface, using the fundamental principles of wave propagation and the radar equation applied to the reflected geometry.

## Assumptions

*   Assumes the core physics calculation (`solveRe`) remains valid when provided with the geometrically reflected positions and orientations from dual objects. This depends on the accuracy limitations of the underlying [[Multipath Path Reflection]] model.
*   Assumes that interactions involving one dual object (e.g., Tx -> Target -> DualRx or DualTx -> Target -> Rx) correctly represent the geometry and physics of a single-bounce specular reflection path.

## Limitations

*   **Increased Simulation Time:** Including dual objects significantly increases the total number of Transmitter-Receiver pairs to simulate, leading to longer computation times compared to a simulation without multipath.
*   **Correctness Dependency:** The accuracy of the simulated reflected path is entirely dependent on the accuracy of the geometric placement and orientation of the dual objects, which is determined by the [[Multipath Image Object Generation]] and underlying [[Multipath Path Reflection]] logic and its limitations (e.g., perfect plane, specular reflection only, path interpolation issues).
*   **No Explicit Output Labeling:** The simulation results (e.g., in XML, CSV, or HDF5 outputs) do not explicitly tag or label contributions arising from these reflected paths involving dual objects. They are simply summed with other responses based on timing.

## Related Components

*   **Core Loop:** `sim_threading.cpp::simulatePair`
*   **Physics Calculation:** `sim_threading.cpp::solveRe`
*   **Objects:** `Transmitter`, `Receiver` (and their `_dual` counterparts), `Platform`
*   **Wiki Pages:**
    *   [[Multipath Model]]
    *   [[Multipath Image Object Generation]]
    *   [[Multipath Path Reflection]]
    *   [[Core Simulation Physics]]
    *   [[World Model]]
    *   [[Reflection Factor Application]] (Handles power scaling for duals)
    *   [[Direct Path Handling for Dual Objects]] (Prevents spurious direct paths)

## Validation Status

*   **Needs Verification:** The core logic of implicitly simulating multipath by including dual objects in the standard `solveRe` calculation requires verification.
*   **Key Areas for Validation:**
    *   Confirm that geometry data (position, orientation) from the correct dual objects is passed to and used by `solveRe` for relevant interaction paths (e.g., Tx->Target->DualRx).
    *   Verify that the calculated delay for a single-bounce path matches the expected geometric path length (Tx->Target->ReflectionPoint->Rx).
    *   Verify that the calculated power for a single-bounce path correctly incorporates the antenna gains evaluated along the reflected directions and the reflection factor (handled by [[Reflection Factor Application]]).
    *   Ensure no unintended interaction paths involving duals are computed beyond the intended single-bounce target returns and the explicitly handled direct paths (see [[Direct Path Handling for Dual Objects]]).
*   **Priority:** Medium-High (Core simulation logic for an advanced feature)