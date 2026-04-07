# GenESyS Wiki Home

Welcome to the **GenESyS** wiki.

GenESyS (**Ge**neric and E**xp**ansible **S**ystem Simulator) is a C++-based simulation platform organized as an extensible software architecture for modeling and simulation. It is designed around a reusable kernel, parser infrastructure, plugin-oriented extension points, optional applications, and automated tests.

This wiki should now be read in the context of the **current repository structure and build system**.

> **Important**
>
> Older wiki content may still mention legacy repository layouts, older build paths, or directories such as `project` / `projects` as the main place to build the system.
>
> That is no longer the recommended interpretation of the repository.
>
> The current build workflow is centered on the repository root, especially:
>
> - `CMakeLists.txt`
> - `CMakePresets.json`

---

## What GenESyS Is

GenESyS is not just a fixed simulator with a closed set of built-in blocks. It is better understood as a **simulation platform** composed of:

- a **simulation kernel**;
- a **parser / semantic infrastructure**;
- **plugin libraries** for components and data definitions;
- optional **applications** such as terminal, GUI, and web front ends;
- and automated **testing infrastructure**.

This architecture makes GenESyS useful for different purposes:

1. **using** simulation models;
2. **extending** the simulator with new capabilities;
3. **studying** the simulator as a software architecture for modeling and simulation.

---

## Current Build System

The repository now uses **CMake** as its primary build system.

### Main build entry points

- `CMakeLists.txt`
- `CMakePresets.json`

### Technical baseline

- **Minimum CMake version:** 3.24
- **C++ standard:** C++23
- **Preset generator:** `Ninja`

### Main root build options

The root build includes options such as:

- `GENESYS_TERMINAL_APPLICATION`
- `GENESYS_BUILD_GUI_APPLICATION`
- `GENESYS_BUILD_WEB_APPLICATION`
- `GENESYS_BUILD_TESTS`
- `GENESYS_BUILD_KERNEL`
- `GENESYS_BUILD_PARSER`
- `GENESYS_BUILD_PLUGINS`
- `GENESYS_BUILD_TOOLS`

---

## Quick Start

### Debug build

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

### Release build

```bash
cmake --preset release
cmake --build --preset release
```

### Terminal application

```bash
cmake --preset terminal-app
cmake --build --preset terminal-app
```

### Kernel unit tests

```bash
cmake --preset tests-kernel-unit
cmake --build --preset tests-kernel-unit-run
```

### Smoke tests

```bash
cmake --preset tests-smoke
cmake --build --preset tests-smoke
ctest --preset tests-smoke
```

### Sanitizers

```bash
cmake --preset asan
cmake --build --preset asan
ctest --preset asan
```

```bash
cmake --preset ubsan
cmake --build --preset ubsan
ctest --preset ubsan
```

---

## Current Repository Structure

The current repository should be interpreted approximately as follows:

```text
Genesys-Simulator/
├── CMakeLists.txt
├── CMakePresets.json
├── autoloadplugins.txt
├── documentation/
├── docker/
├── models/
├── source/
│   ├── applications/
│   │   ├── gui/
│   │   ├── terminal/
│   │   └── web/
│   ├── kernel/
│   │   ├── simulator/
│   │   ├── statistics/
│   │   └── util/
│   ├── parser/
│   ├── plugins/
│   └── tests/
└── build/     # generated out-of-source build directories
```

### Main areas

#### `source/kernel`
Core implementation of the reusable simulation kernel, utility layer, and statistics layer.

#### `source/parser`
Parser and expression/semantic support used by the platform.

#### `source/plugins`
Plugin-related source code, including components and data definitions.

#### `source/applications`
Optional applications layered on top of the platform, including terminal, GUI, and web-related code.

#### `source/tests`
Unit and smoke tests.

#### `models`
Models and examples used with the simulator.

#### `documentation`
Supporting documentation and technical material.

#### `docker`
Container-related assets.

---

## GUI Status

The Qt GUI is still part of the repository, but its build must be understood correctly.

### What is true now

- the GUI is enabled from the **root CMake workflow**;
- the GUI source lives under `source/applications/gui/qt/GenesysQtGUI`;
- CMake orchestrates the GUI build;
- but the current GUI target still delegates compilation to `qmake`.

### Practical consequence

To build the GUI successfully, you need a valid Qt environment and `qmake` available in `PATH`.

Example:

```bash
cmake -S . -B build/gui -G Ninja \
  -DGENESYS_BUILD_GUI_APPLICATION=ON \
  -DGENESYS_BUILD_TESTS=OFF

cmake --build build/gui --target genesys_gui
```

---

## Testing

Testing is part of the normal development workflow.

### Unit tests

Unit tests are under:

- `source/tests/unit`

There is also a dedicated guide for the kernel unit-test workflow:

- `source/tests/unit/KERNEL_UNIT_TESTS.md`

### Smoke tests

Smoke tests are under:

- `source/tests/smoke`

and are controlled by the corresponding build options.

---

## Plugin-Oriented Scope

One of the best high-level indicators of the platform scope is:

- `autoloadplugins.txt`

That file reflects the broad plugin ecosystem associated with GenESyS, including families related to:

- discrete-event and process-oriented simulation;
- queues, resources, and routing;
- state-machine and modal modeling;
- differential equations and numerical support;
- formulas and schedules;
- Markov-chain-related modeling;
- cellular automata;
- SPICE / circuit-oriented modeling elements.

Therefore, GenESyS should be understood as a **multi-paradigm extensible simulation platform**.

---

## Recommended Reading Order

If you are new to the repository, a productive reading order is:

1. `CMakeLists.txt`
2. `CMakePresets.json`
3. `source/kernel/simulator`
4. `source/parser`
5. `source/plugins`
6. `source/applications/terminal`
7. `source/tests/unit`
8. `source/applications/gui/qt/GenesysQtGUI` if you are working on the GUI

This order reflects the current build graph more accurately than older wiki pages that were written for earlier repository layouts.

---

## Documentation Status

The implementation of GenESyS has evolved significantly. As a consequence, some older wiki pages may still contain:

- outdated directory names;
- outdated build instructions;
- references to older project layouts;
- assumptions about classes, modules, or build tools that no longer match the current source tree.

This wiki should progressively be updated to reflect the current repository state.

---

## Summary

At present, GenESyS should be read as:

- a **C++ simulation platform**;
- built primarily through **root-level CMake**;
- with **Ninja-based presets** in `CMakePresets.json`;
- optional **terminal**, **GUI**, and **web** application layers;
- plugin-oriented extensibility;
- and integrated automated testing.

For code-level truth, prefer the repository source tree and root CMake files over older historical wiki text.