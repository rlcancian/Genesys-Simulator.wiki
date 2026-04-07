# GenESyS Wiki Home

Welcome to the **GenESyS** wiki.

GenESyS (**Ge**neric and E**xp**ansible **S**ystem Simulator) is a C++-based simulation platform organized as an extensible software architecture for modeling and simulation. It combines a reusable kernel, parser infrastructure, plugin-oriented extensibility, optional applications, and automated tests.

This page is the main entry point for understanding the current simulator structure.

> **Important**
>
> Some older wiki pages may still reflect earlier repository layouts and older build flows.
>
> The current repository should now be interpreted primarily from:
>
> - `CMakeLists.txt`
> - `CMakePresets.json`
> - the current `source/` tree

---

## 1. What GenESyS Is

GenESyS is not best understood as a fixed simulator with a closed set of built-in blocks. It is better understood as a **simulation platform** built around:

- a reusable **simulation kernel**;
- **parser / semantic infrastructure**;
- **plugin libraries** for components and data definitions;
- optional **applications** such as terminal, GUI, and web front ends;
- **automated tests** and preset-based build workflows.

This makes GenESyS useful for at least three kinds of work:

1. **using** simulation models;
2. **extending** the simulator;
3. **studying** the simulator as a software architecture.

---

## 2. Current Repository Reality

The repository has evolved. The most important current facts are:

- the main build entry point is the **repository root**;
- the build system is now **CMake-centered**;
- standard workflows are described by **CMake presets**;
- the codebase is organized primarily under `source/`;
- older references to `project` / `projects` as the main build path should be treated as legacy documentation.

---

## 3. Current Build System

The current build system is centered on:

- `CMakeLists.txt`
- `CMakePresets.json`

### Technical baseline

- **Minimum CMake:** 3.24
- **C++ standard:** C++23
- **Preset generator:** `Ninja`

### Main build options

The root build currently exposes options such as:

- `GENESYS_TERMINAL_APPLICATION`
- `GENESYS_BUILD_GUI_APPLICATION`
- `GENESYS_BUILD_WEB_APPLICATION`
- `GENESYS_BUILD_TESTS`
- `GENESYS_BUILD_KERNEL`
- `GENESYS_BUILD_PARSER`
- `GENESYS_BUILD_PLUGINS`
- `GENESYS_BUILD_TOOLS`

---

## 4. Quick Start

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

## 5. Current Repository Structure

A useful current map is:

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
Parser and expression / semantic support.

#### `source/plugins`
Plugin-related source code, including components and data definitions.

#### `source/applications`
Terminal, GUI, and web-related application layers.

#### `source/tests`
Unit and smoke tests.

#### `models`
Models and examples used with the simulator.

---

## 6. GUI Status

The Qt GUI remains part of the repository, but its build should be understood correctly.

### Current status

- the GUI is enabled from the **root CMake workflow**;
- the GUI source lives under `source/applications/gui/qt/GenesysQtGUI`;
- CMake orchestrates the GUI build;
- the current GUI target still delegates actual compilation to `qmake`.

### Example

```bash
cmake -S . -B build/gui -G Ninja \
  -DGENESYS_BUILD_GUI_APPLICATION=ON \
  -DGENESYS_BUILD_TESTS=OFF

cmake --build build/gui --target genesys_gui
```

This requires a valid Qt environment and `qmake` available in `PATH`.

---

## 7. Testing

Testing is part of the normal development workflow.

### Unit tests

Unit tests live under:

- `source/tests/unit`

There is also a dedicated repository document for the kernel test workflow:

- `source/tests/unit/KERNEL_UNIT_TESTS.md`

### Smoke tests

Smoke tests live under:

- `source/tests/smoke`

---

## 8. Plugin-Oriented Scope

One of the clearest indicators of the modeling breadth of GenESyS is:

- `autoloadplugins.txt`

That file reflects plugin families associated with:

- discrete-event and process-oriented simulation;
- queues, resources, and routing;
- state-machine and modal modeling;
- differential equations and numerical support;
- formulas and schedules;
- Markov-chain-related modeling;
- cellular automata;
- SPICE / circuit-oriented modeling.

Therefore, GenESyS should be read as a **multi-paradigm extensible simulation platform**.

---

## 9. Suggested Wiki Navigation

The wiki should guide readers progressively from general understanding to implementation details.

### Start here
- **Home** — this page

### Then continue with pages that explain:
- the **current build process**
- the **repository / source tree structure**
- the **core architecture**
- the **plugin architecture**
- the **applications and GUI**
- the **tests**

> **Replace the items below with the exact titles of the existing pages already present in your wiki**
>
> - `[[EXACT EXISTING PAGE TITLE FOR BUILD / COMPILATION]]`
> - `[[EXACT EXISTING PAGE TITLE FOR REPOSITORY STRUCTURE OR SOURCE TREE]]`
> - `[[EXACT EXISTING PAGE TITLE FOR ARCHITECTURE]]`
> - `[[EXACT EXISTING PAGE TITLE FOR PLUGINS]]`
> - `[[EXACT EXISTING PAGE TITLE FOR GUI OR APPLICATIONS]]`
> - `[[EXACT EXISTING PAGE TITLE FOR TESTS]]`

---

## 10. Documentation Status

The implementation of GenESyS has evolved significantly. As a consequence, some older wiki pages may still contain:

- outdated directory names;
- outdated build instructions;
- references to earlier repository layouts;
- assumptions about classes and modules that no longer match the current source tree.

When in doubt, prefer the current source tree and root CMake files over older historical text.

---

## 11. Summary

At present, GenESyS should be understood as:

- a **C++ simulation platform**;
- built primarily through **root-level CMake**;
- using **preset-based workflows**;
- structured around **kernel + parser + plugins + applications + tests**;
- and intended as a **multi-paradigm extensible simulator architecture**.

---

## 12. Suggested Next Reading

After this page, the most natural next reading is:

1. the wiki page that explains the **current build / compilation workflow**;
2. the wiki page that explains the **current repository structure and architecture**;
3. the wiki page that explains the **plugin organization**.

> **Replace the items below with the exact titles of the existing pages already present in your wiki**
>
> - `[[EXACT EXISTING PAGE TITLE FOR BUILD / COMPILATION]]`
> - `[[EXACT EXISTING PAGE TITLE FOR ARCHITECTURE OR STRUCTURE]]`
> - `[[EXACT EXISTING PAGE TITLE FOR PLUGINS]]`