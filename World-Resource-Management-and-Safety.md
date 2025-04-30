## Description

The `World` class uses modern C++ resource management techniques to ensure proper ownership and lifetime management of the simulation entities (Platforms, Radars, Targets) and shared resources (Signals, Antennas, Timing prototypes) it contains.

This is primarily achieved through the use of `std::unique_ptr` for managing the memory of objects owned directly by the `World` instance (e.g., those added via `add*` methods). To enforce this single-ownership model and prevent accidental resource duplication or lifetime issues that could arise from shallow copies, the `World` class explicitly deletes its copy constructor and copy assignment operator.

## Assumptions

*   Assumes standard C++ Resource Acquisition Is Initialization (RAII) principles are followed throughout the codebase where `World` interacts with resources it manages.
*   Assumes `std::unique_ptr` behaves according to the C++ standard, automatically managing the lifetime of the objects it owns. Specifically, it assumes these objects are correctly destroyed and their memory deallocated when the owning `World` object is destroyed, or when a specific `unique_ptr` member within `World` is reset or reassigned.

## Limitations

*   **Reliance on Correct `std::move` Usage:** The system adding resources to the `World` (typically during XML parsing) relies on the caller correctly using `std::move` when transferring ownership of a `unique_ptr` to an `add*` method (e.g., `World::addPlatform(std::move(platform_ptr))`). Failure to use `std::move` correctly would likely result in compilation errors due to `unique_ptr`'s move-only semantics.
*   **Dangling Raw Pointer Risk:** Methods that provide access to resources managed by the `World`, such as `find*` methods returning raw pointers (`T*`) to shared resources, or getters returning references or pointers to entities, introduce a potential lifetime risk. If external code stores these raw pointers or references and attempts to use them after the `World` object has been destroyed (and consequently the underlying object managed by `unique_ptr` has been deleted), it will result in undefined behavior (use-after-free, dangling pointer/reference). This necessitates careful lifetime management by any code that stores pointers/references obtained from the `World`.

## Related Components

*   `World` class definition (specifically member variables declared as `std::vector<std::unique_ptr<T>>` or similar, and the deleted copy/move operations).
*   `World::add*` methods (e.g., `addPlatform`, `addTransmitter`, `addTarget`, `addSignal`, `addAntenna`, `addTiming`).
*   `World::find*` methods (e.g., `findAntenna`, `findSignal`, `findTiming`).
*   `World` getter methods providing access to entity lists (e.g., `getTransmitters`, `getReceivers`, `getTargets`).
*   C++ Standard Library: `std::unique_ptr`, `std::move`.
*   [[World Model]] (Link to the parent category page).
*   [[World Entity Management]]
*   [[World Shared Resource Management]]

## Validation Status

*   **Needs Verification:** Primarily through careful code review and potentially the use of static analysis tools that can detect lifetime issues. Runtime validation is difficult unless specifically targeting known misuse scenarios.
*   **Key Areas for Validation:**
    *   Review all call sites of `World::add*` methods that take `unique_ptr` to confirm `std::move` is used correctly.
    *   Analyze code sections that retrieve raw pointers or references from the `World` (via `find*` or getters) and store them, ensuring the pointer/reference does not outlive the `World` object or the object it points to.
    *   Confirm through test compilations or code inspection that attempts to copy or move-assign the `World` object result in compile-time errors.
    *   Where feasible (e.g., in debug builds with appropriate tools like sanitizers), verify that resource cleanup (object destruction, memory deallocation) occurs correctly when a `World` instance goes out of scope.
*   **Priority:** Medium (This relies on standard C++ features which are generally reliable, but correct usage patterns are fundamental to overall application stability. Priority is focused on reviewing the *usage* of these features).