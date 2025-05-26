## Development Roadmap

**(Overview of planned features and improvements)**

This roadmap outlines the planned development efforts for FERS, driven by the MSc research objectives and addressing existing limitations. The focus is on enhancing usability, expanding simulation capabilities, and improving the underlying codebase.

### Guiding Principles for Development:

*   **Usability First:** Prioritize features and changes that make FERS easier to configure, run, and understand.
*   **Validation and Reliability:** Ensure all new and existing functionality is rigorously tested and validated.
*   **Modularity and Extensibility:** Design new features in a way that promotes future expansion and customization.
*   **Performance:** Continue to optimize critical code paths for efficient simulation.

### Phase 1: Foundation & Critical Enhancements (MSc Core Focus)

This phase focuses on the primary deliverables for the MSc research, tackling high-impact usability improvements and core feature additions.

*   **Usability & Accessibility:**
    *   **[High Priority] 3D World Builder Interface:**
        *   Develop a GUI for visually creating and editing simulation scenarios (platforms, targets, motion).
        *   Investigate Godot game engine or a custom web-based solution.
        *   Allow export of scenarios to FERS XML format.
    *   **[High Priority] Simulation Replay & Animation:**
        *   Develop a tool to visualize simulation dynamics post-run (target trajectories, platform movements, basic signal interactions).
        *   Include playback controls (play, pause, rewind, step).
    *   **[Medium Priority] In-Software Asset Creation (UI-driven):**
        *   Interface for defining simple signal waveforms (e.g., pulses).
        *   Interface for defining basic target RCS (e.g., isotropic, simple Swerling).
        *   Interface for defining basic antenna patterns (e.g., isotropic, Gaussian).
    *   **[Medium Priority] KML Visualizer Integration:**
        *   Integrate the standalone KML visualizer into the main FERS executable/package.
        *   Improve KML visualizer capabilities (e.g., better path representation, basic antenna 3D pattern hints).

*   **Core Simulation Capabilities:**
    *   **[High Priority] FMCW Radar Mode Implementation:**
        *   Add dedicated support for FMCW radar simulation.
        *   Include necessary internal signal processing (e.g., mixing, beat frequency analysis) to allow FERS to output range/Doppler for FMCW systems, rather than requiring full external post-processing.
        *   Validate FMCW implementation thoroughly.
    *   **[Medium Priority] Basic Clutter Models:**
        *   Implement simple surface or volume clutter models (e.g., constant-gamma).
        *   Allow configuration of clutter parameters (e.g., reflectivity, spatial distribution).
    *   **[Low Priority for initial MSc, carry-over if time] Target Model Polarization:**
        *   Re-integrate or implement target polarization scattering effects.

*   **Validation & Testing:**
    *   **[Ongoing] Expand Regression Test Suite:** Add new tests for all new features and edge cases identified.
    *   **[Ongoing] Theoretical Validation:** Compare FERS outputs against theoretical radar equations and models, especially for FMCW and new clutter models.

### Phase 2: Addressing Technical Debt & Extending Core (MSc & Beyond)

This phase focuses on improving the internal quality and robustness of FERS, addressing known limitations. Some items may overlap with or continue from Phase 1.

*   **Codebase & Performance Improvements:**
    *   **Verify the equations and values in solveRE and solveReDirect**
    *   **Investigate Pink Noise Model:**
        *   Relevant code is in the `ClockModelGenerator` and `FAlphaBranch` classes.
    *   **[High Priority] Noise Model Refinement:**
        *   Address severe limitations in the 1/f^alpha noise model:
            *   Expand supported alpha values beyond the current hardcoded set.
            *   Allow user-configurable filter types/orders for noise shaping, replacing hardcoded filters.
        *   Fix `FAlphaBranch::refill` double application.
    *   **[Medium Priority] Multirate Signal Processing:**
        *   Replace inefficient FIR-based upsampling/downsampling with optimized polyphase filter banks.
    *   **[Medium Priority] HDF5 Output Enhancements:**
        *   Investigate HDF5 output chunking to reduce memory footprint for large simulations (EEE4022S 6.2.4).
        *   Explore on-the-fly file writing and rendering (EEE4022S 6.2.5).
        *   Rework HDF5 rendering for multithreading of entire windows, not just individual responses (requires rework of phase noise calculations) (EEE4022S 6.2.3).
    *   **[Medium Priority] ADC Model Enhancements:**
        *   Incorporate common real-world ADC impairments (DNL, INL, ADC noise, spurs, clock jitter).
    *   **[Low Priority] Multiple Multipath Surfaces:**
        *   Allow definition and simulation of more than one multipath reflecting surface.
        *   Address potential double application of multipath reflection factor.
    *   **[Low Priority] Python Integration:**
        *   Investigate solutions to relax strict Python version limitations if external issues are resolved.
    *   **[Low Priority] Recursion Review:**
        *   Evaluate and potentially refactor recursive implementations (Multipath duals, FAlphaBranch noise, XML includes) for clarity, performance, or to avoid stack overflow with deep recursions.

*   **Build & Maintainability:**
    *   **[Medium Priority] Migration to C++ Modules:**
        *   Gradually migrate the codebase from traditional header files to C++20/23 modules to improve compilation times and reduce dependencies (EEE4022S 6.2.2).
    *   **[Low Priority] CSV Export Optimization:** (EEE4022S 6.2.6)
    *   **[Low Priority] Compilation Time Optimization:** (EEE4022S 6.2.7)

### Phase 3: Advanced Features & Long-Term Vision (Post-MSc / Future Research)

This phase includes more ambitious features that build upon a mature and stable FERS platform.

*   **Advanced Simulation Capabilities:**
    *   More sophisticated clutter models (e.g., K-distribution, Weibull).
    *   Atmospheric propagation effects (attenuation, refraction).
    *   Electronic Warfare (EW) elements (jamming, deception).
    *   Target Swarm / Dense Scenario Management.
*   **Analysis & Workflow:**
    *   **Built-in Analysis Tools:** Basic spectral analysis, detection metrics, plotting capabilities within FERS or a companion tool.
    *   Parameter sweep and optimization tools.
*   **Interoperability:**
    *   Standardized scenario definition formats.
    *   Co-simulation interfaces with other tools.

### Known Issues to Prioritize:

The following issues from the "code analysis" section will be prioritized for investigation and fixing alongside related feature development:
*   `Target model polarization does not exist.` (Covered in Phase 1/2)
*   `FAlphaBranch::refill` double application. (Covered in Phase 2 - Noise Model)
*   Potential double application of multipath reflection factor. (Covered in Phase 2 - Multipath)
*   Multithreading prioritization (Low priority unless it becomes a clear bottleneck).
*   Rendering HDF5 nested parallelism limitations (Addressed by HDF5 rendering rework in Phase 2).
*   Inefficient FIR up/downsampling (Covered in Phase 2 - Multirate)
*   Limited ADC quantization model (Covered in Phase 2 - ADC Model)
*   Python version limitation (Covered in Phase 2 - Python)
*   Recursion usage (Covered in Phase 2 - Recursion Review)
*   Severely limited Noise generation model (alpha values, hardcoded filters) (Covered in Phase 2 - Noise Model)
*   KML Visualizer limitations (Covered in Phase 1 - KML Integration)

This roadmap is a living document and will be updated as the project progresses and new priorities emerge.