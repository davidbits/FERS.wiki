## 1. Introduction and Goals

**(Learn more about the FERS project and the current MSc research objectives)**

### Welcome to FERS!

FERS (Flexible Extensible Radar Simulator) is a powerful, open-source C++ based simulation tool designed for modeling a wide variety of traditional and modern radar systems. Developed initially by Marc Brooker and Michael Inggs at the Radar Research and Signal Group (RRSG), FERS allows for detailed signal-level simulations and comprehensive performance assessments of radar systems under diverse operational conditions and configurations.

The simulator has recently undergone a significant **modernization effort**, migrating the codebase from C++98/03 to modern C++20/23 standards. This modernization has drastically improved performance, maintainability, and modularity, resulting in:
*   Reduced cyclomatic complexity (from 1-15 to 1-10).
*   A significant decrease in code quality warnings (from 3243 to 6).
*   An improved technical debt rating (from C to A).
*   The introduction of a comprehensive regression testing suite with ~90% line coverage.

These enhancements have laid a solid foundation for future development and expansion.

### Core Features of FERS

*   **Signal-Level Simulation:** Detailed modeling of radar signal returns, including Doppler shift and phase evolution.
*   **System Versatility:** Support for Monostatic and Multistatic radar configurations.
*   **Radar Modes:** Simulation of Continuous Wave (CW) and Pulsed radar systems. (FMCW is a current development priority).
*   **Propagation Effects:** Modeling of multipath propagation effects (currently limited to a single flat surface).
*   **Data Export:** Comprehensive output options including CSV, XML, and HDF5 formats for analysis.
*   **Modern Architecture:** Leverages smart pointers for enhanced memory management and a global thread pool for efficient multithreading.

### MSc Research Objectives: Advancing FERS for Broader Impact

This Master's research project aims to build upon the recent modernization by significantly enhancing the **usability, accessibility, reliability, and extensibility** of FERS. The overarching goal is to transform FERS into a more robust, user-friendly, and versatile tool for both seasoned radar researchers and newcomers to the field, including educational use.

The key objectives for this MSc research include:

1.  **Comprehensive Evaluation and Validation:**
    *   Conduct a thorough review of all existing FERS functionality, including its behavior in edge-case scenarios.
    *   Develop and expand robust unit, integration, and scenario-based test cases to rigorously validate the simulator's outputs against theoretical predictions and, where possible, real-world data (especially for new features like FMCW).
    *   Identify and address known limitations and bugs within the existing codebase (see Development Roadmap for specifics).

2.  **Enhanced Usability and Accessibility:**
    *   **3D World Builder UI:** Develop an intuitive graphical user interface (GUI) for creating and configuring simulation scenarios (platforms, targets, environments). This will likely be achieved using the Godot game engine or a lightweight in-browser custom solution.
    *   **Simulation Replay/Animation:** Implement a feature to visualize simulation results dynamically, allowing users to replay the interaction of targets, transmitters, receivers, and signals step-by-step or with playback controls.
    *   **In-Software Asset Creation:** Provide UI-driven tools for creating basic input signals (e.g., chirps), defining target RCS characteristics, and specifying antenna patterns directly within the FERS package, reducing reliance on external files for simple cases.
    *   **Integrated KML Visualizer:** Integrate the existing standalone KML visualizer into the main FERS package for streamlined scenario visualization.

3.  **Expanded Simulation Capabilities:**
    *   **FMCW Radar Mode:** Implement robust support for Frequency-Modulated Continuous Wave (FMCW) radar simulations, including necessary signal processing for range and Doppler extraction.
    *   **Basic Clutter Models:** Introduce initial models for simulating environmental clutter (e.g., surface or volume clutter) beyond the current method of defining many individual targets.
    *   **Multiple Multipath Surfaces:** Extend the multipath model to allow for more than one reflecting surface, increasing the realism of propagation modeling.

4.  **Improved Extensibility and Maintainability:**
    *   Address critical items from the "EEE4022S Future Work" list, such as optimizing HDF5 output and exploring C++20/23 Modules.
    *   Refactor identified problematic areas in the codebase to improve clarity, efficiency, and robustness (e.g., noise generation, up/downsampling).

By achieving these objectives, this research will produce an enhanced version of FERS that is not only more powerful but also significantly easier to learn, use, and extend, thereby fostering its adoption within the RRSG and the broader radar community.