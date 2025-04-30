## Description
This capability allows a single multipath surface definition to be added to the simulation setup via the `World` object. This surface definition (encapsulated in a `MultipathSurface` object) provides the geometric plane and reflection properties used later during the [[World Multipath Initialization]] phase to create reflected "dual" simulation entities.

## Assumptions
*   Assumes the provided `MultipathSurface` object correctly encapsulates all necessary parameters required for defining the reflection characteristics (e.g., reflection coefficient/factor) and the surface geometry (e.g., plane equation coefficients).

## Limitations
*   **Single Surface Only:** FERS is strictly limited to handling only **one** multipath surface definition per simulation instance via this mechanism.
*   **Error on Multiple Additions:** Calling the `World::addMultipathSurface()` method more than once during the simulation setup phase will result in a `std::runtime_error` being thrown, halting the setup.
*   **No Multiple Mechanisms:** The system does not support configuring multiple distinct multipath surfaces or combining different multipath reflection mechanisms simultaneously within the same simulation run through this specific `World` configuration step.

## Related Components
*   `World` class
*   `World::addMultipathSurface()` method (public interface for adding the surface)
*   `World::_multipath_surface` (private member `std::unique_ptr<MultipathSurface>`)
*   `MultipathSurface` class (contains the definition of the surface properties)
*   [[World Model]] (Category Page)
*   [[World Multipath Initialization]] (Subsequent step that consumes the added surface)
*   [[Multipath Model]] (Category Page covering multipath concepts)

## Validation Status
*   **Needs Verification:** While the basic mechanism exists, its correct interaction with the rest of the multipath system needs explicit testing.
*   **Key Areas for Validation:**
    *   Verify that `World::addMultipathSurface()` successfully stores the provided `MultipathSurface` definition internally.
    *   Confirm that calling `addMultipathSurface` a second time reliably throws the expected `std::runtime_error`.
    *   Ensure the stored surface information is correctly accessed and utilized by the [[World Multipath Initialization]] process without errors or data corruption.
    *   Check simulation behavior when no multipath surface is added (the simulation should proceed correctly without multipath effects enabled through this mechanism).
*   **Priority:** Medium (Essential for enabling multipath simulations via the defined mechanism, but the "single surface" limitation simplifies the core handling logic).