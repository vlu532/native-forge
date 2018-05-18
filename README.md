# native-forge

**native-forge** is a cross-platform runtime framework designed for building embedded applications. It provides a complete system for managing complex application logic by handling platform-specific operations, state serialization, dynamic module registration, and overall runtime execution.

At its core, native-forge abstracts the intricacies of interfacing with diverse hardware and operating systems, enabling developers to focus on the application state and module functionality.

## ✨ Features

*   **Cross-Platform Runtime:** A unified framework enabling application functionality across different targets.
*   **Platform Abstraction:** Manages platform-specific logic, ensuring compatibility and portability for embedded use cases.
*   **State Management:** Provides robust mechanisms for state serialization and parsing using sophisticated state handling units.
*   **Module Registration:** A dynamic system for registering and executing application modules.
*   **Bridge Engine:** Facilitates interaction and communication between the application and the native platform environment.
*   **Serialization Framework:** Tools for efficiently handling and storing complex application states.
*   **Application Handling:** Tools to define, build, and package embedded applications efficiently.
*   **Comprehensive Tooling:** Integrated build logic, dependency management, and testing support.

## 🏗️ Architecture Overview

`native-forge` leverages Zig to create a performance-oriented framework, composed of modular components designed to handle specific cross-platform responsibilities:

*   **Runtime Core:** Manages the execution environment, threading (via `bun_event_loop`), and bridge functionality.
*   **Platform Interface (`platform.zig`):** Handles direct interaction with the underlying operating system or hardware features.
*   **State and Serialization (`window_state_serialization.zig`, `window_state_parser.zig`):** Allows for precise handling and exchange of application state data.
*   **Module System (`module_registry.zig`):** A dynamic registry for registering and running decoupled application modules.
*   **Application Layers (`embedded_app.zig`, `zero_native_app.zig`):** Provides scaffolding for creating embedded application instances and managing environments for 'Zero Native' compatibility.
*   **Build System (`build_logic.zig`, `package_builder.zig`):** Defines the process for compiling, packaging, and distributing the final native application bundles.

## ⚙️ Getting Started

While a complete setup guide is detailed in related documentation, the core workflow for utilizing `native-forge` involves utilizing the established build infrastructure:

1.  **Compilation:** Use the provided build logic to compile the framework and embedded application code.
2.  **Platform Configuration:** Define and manage the desired cross-platform capabilities via platform abstractions.
3.  **Runtime Execution:** Implement application logic relying on the bridge engine and the module registry to interact with platform and state systems.

### Development Guidelines

Specific best practices regarding the "Zero Native" implementation, error handling, and debugging techniques can be found in the dedicated guide.

**[src/zero_native_guide.md](./src/zero_native_guide.md)**

### Dependency Setup

Dependencies and environment configuration are typically managed externally or defined via associated configuration tools (e.g., handled through `.tf` definitions if present). Ensure that your build environment is configured to handle the requisite toolchains for cross-platform compiled Zig applications.