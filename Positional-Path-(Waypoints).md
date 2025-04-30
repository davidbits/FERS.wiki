## Description

This feature defines the movement trajectory of a simulation platform (e.g., transmitter, receiver, target) over time. It uses a sequence of discrete points in 3D Cartesian space (`Vec3`), each tagged with a specific simulation time. These are typically defined within `<positionwaypoint>` elements in the XML configuration file. The simulator can calculate the platform's position at any given time between these waypoints using one of the supported interpolation methods:

*   **Static:** The platform remains fixed at the position of the last waypoint passed.
*   **Linear:** The platform moves in a straight line at a constant velocity between consecutive waypoints.
*   **Cubic Spline:** The platform follows a smooth curve that passes through the waypoints, providing continuous velocity and acceleration (though the acceleration may not be continuous at the waypoints themselves).

## Assumptions

*   **Valid Waypoint Data:** Assumes each waypoint defined in the configuration provides valid numerical data for time (`t`) and 3D position (`x`, `y`, altitude/`z`).
*   **Coordinate System Consistency:** Assumes all position waypoints for a given path are defined within the same, consistent coordinate system (e.g., all units in meters, relative to the same origin).
*   **Sufficient Waypoints:** Assumes enough waypoints are provided for the chosen interpolation method (e.g., at least 2 for linear, typically 4 or more for meaningful cubic spline interpolation between interior points).
*   **Interpolation Accuracy:** Assumes the selected interpolation method (static, linear, or cubic) accurately represents the intended motion profile between the defined points.
*   **Finalization:** Assumes that the internal `Path::finalize()` method is called after all waypoints have been added and before `Path::getPosition()` is called, particularly to precompute coefficients needed for cubic spline interpolation.
*   **Coordinate Math:** Assumes the underlying arithmetic operators (addition, subtraction, scalar multiplication) defined for the `math::Coord` and `math::Vec3` types behave as expected by the generic interpolation algorithms (element-wise operations).
*   **Monotonic Time:** Assumes that the time values associated with the waypoints increase strictly monotonically (i.e., waypoints are processed or sorted in chronological order).

## Limitations

*   **Limited Interpolation Methods:** Only static, linear, and cubic spline interpolation methods are built-in. More complex or specialized interpolation techniques are not available via this mechanism.
*   **Cubic Spline Overshoot:** The cubic spline interpolation method, while smooth, can potentially produce paths that "overshoot" the waypoints, especially if waypoints represent sharp turns. This might result in physically unrealistic trajectories in some cases.
*   **Indirect Velocity/Acceleration Control:** There is no direct way to specify desired velocities or accelerations along the path. These are implicitly determined by the spacing of the waypoints and the chosen interpolation type.
*   **Realism with Sparse Waypoints:** If waypoints are defined sparsely (far apart in time or space), the realism of the interpolated path, particularly with linear interpolation, may be low for platforms undergoing complex maneuvers.
*   **Faulty Waypoint Handling:** The XML parser is designed to discard waypoints that contain faulty or unparsable data rather than halting the simulation setup with an error. This could lead to unexpected path behavior if configuration errors go unnoticed.
*   **Dependency on Internal Math:** The correctness of the interpolation relies heavily on the specific C++ implementation of the overloaded arithmetic operators for the `math::Coord` data structure.

## Related Components

*   **XML Configuration:** `<motionpath>` element containing `<positionwaypoint>` child elements.
*   **Core Class:** `Path` (defined in `path.h`/`.cpp`) - Stores the list of waypoints (`_coords`), interpolation type (`_type`), and precomputed data (e.g., `_dd` for cubic splines).
*   **Data Structures:**
    *   `math::Coord` (defined in `coord.h`) - Represents a time-tagged position (`Vec3 pos`, `RealType t`).
    *   `math::Vec3` (defined in `coord.h`) - Represents a 3D Cartesian vector.
*   **Key Logic:**
    *   `Path::addCoord()` - Adds a waypoint.
    *   `Path::finalize()` - Prepares the path for interpolation (especially cubic).
    *   `Path::getPosition()` - Calculates the position at a given time `t`.
*   **Interpolation Implementation:** Template functions in `path_utils.h` (e.g., `getPositionStatic`, `getPositionLinear`, `getPositionCubic`, `finalizeCubic`) which rely on the `Interpolatable` concept being satisfied by `math::Coord`.
*   **Parsing Logic:** `xml_parser.cpp` (specifically the `parseMotionPath` function or similar).
*   **Coordinate Operations:** Overloaded operators defined in `coord.h` and potentially `geometry_ops.h`.

## Validation Status

*   **Needs Verification:** The implemented interpolation algorithms require verification against standard mathematical definitions and known test cases. The handling of edge cases (e.g., few waypoints, coincident points) needs specific testing.
*   **Key Areas for Validation:**
    *   Accuracy of position calculation for `static`, `linear`, and `cubic` interpolation modes across various time inputs (`t`).
    *   Correctness of the cubic spline implementation, including behavior at endpoints and potential overshoot characteristics.
    *   Handling of edge cases: fewer than required waypoints for a mode, coincident waypoints, time `t` exactly matching a waypoint time, time `t` outside the defined waypoint range.
    *   Confirmation that the `finalize()` method correctly computes necessary data for cubic splines.
    *   Verification that the parser correctly handles and discards faulty waypoint entries as expected.
    *   Ensuring the reliance on `Coord` operator overloads yields correct results for interpolation math.
*   **Priority:** High (Fundamental component for defining simulation scenarios; incorrect motion invalidates results).