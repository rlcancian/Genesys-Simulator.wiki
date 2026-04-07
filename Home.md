# GenESyS Wiki Home

Welcome to the **GenESyS** wiki.

GenESyS (**Ge**neric and E**xp**ansible **S**ystem Simulator) is a C++-based simulation platform organized as an extensible software architecture for modeling and simulation. It combines a reusable kernel, parser infrastructure, plugin-oriented extensibility, optional applications, and automated tests.

This page is the main navigation hub for the wiki.

> **Important**
>
> Some historical documentation may still reflect older repository layouts and older build workflows.
>
> For the current repository, the primary references are:
>
> - `CMakeLists.txt`
> - `CMakePresets.json`
> - the current `source/` tree

---

## 1. What GenESyS Is

GenESyS is not best understood as a single fixed simulator with a closed set of built-in blocks. It is better understood as a **simulation platform** built around:

- a reusable **simulation kernel**;
- **parser / semantic infrastructure**;
- **plugin libraries** for components and data definitions;
- optional **applications** such as terminal, GUI, and web front ends;
- **automated tests** and preset-based build workflows.

This makes GenESyS useful for at least three kinds of work:

1. **using** simulation models;
2. **extending** the simulator;
3. **studying** the simulator as a software architecture.

For the conceptual introduction, start with [[What is GenESyS?]].

---

## 2. Current Repository Reality

The most important current facts are:

- the main build entry point is the **repository root**;
- the build system is now **CMake-centered**;
- standard workflows are described by **CMake presets**;
- the codebase is organized primarily under `source/`;
- older references to `project` / `projects` as the main build path should be treated as legacy documentation.

For the current structural view, see [[Repository Overview]].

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

For the practical workflow, go directly to [[Build and Run]].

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

For details and caveats, see [[Build and Run]].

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
│   ├── kernel/
│   ├── parser/
│   ├── plugins/
│   └── tests/
└── build/     # generated out-of-source build directories
```

For the detailed current structural explanation, see [[Repository Overview]].

---

## 6. GUI Status

The Qt GUI remains part of the repository, but it should be understood as one application layer over the broader platform.

The current GUI build is integrated into the root CMake workflow, but still depends on `qmake`.

For the GUI perspective, see [[GUI and Interaction]].

For the build perspective, see [[Build and Run]].

---

## 7. Testing

Testing is part of the normal development workflow.

The current repository includes:

- unit tests;
- smoke tests;
- kernel-focused test workflows;
- sanitizer-oriented workflows.

For the execution-oriented testing path, see [[Build and Run]] and [[Tracing and Breakpoints]].

---

## 8. Plugin-Oriented Scope

One of the defining strengths of GenESyS is its plugin-oriented design.

The platform is intended to support multiple modeling families through a shared core and extensibility mechanisms.

For this perspective, read:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Modeling Domains]]

---

## 9. Suggested Wiki Navigation

### Start here

- [[Home]]
- [[What is GenESyS?]]
- [[Getting Started]]

### If you are new to the repository

Read in this order:

1. [[What is GenESyS?]]
2. [[Getting Started]]
3. [[Build and Run]]
4. [[Repository Overview]]
5. [[Core Architecture]]

### If you are mainly a user

Read:

- [[Getting Started]]
- [[Build and Run]]
- [[GUI and Interaction]]
- [[Models and Examples]]
- [[FAQ]]

### If you are mainly a developer

Read:

- [[Developer Guide]]
- [[Build and Run]]
- [[Repository Overview]]
- [[Core Architecture]]
- [[Plugin System]]

### If you want to understand execution semantics

Read:

- [[Simulation Concepts in GenESyS]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]
- [[Tracing and Breakpoints]]

### If you want to understand extensibility

Read:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Modeling Domains]]

### If you want examples and domain breadth

Read:

- [[Models and Examples]]
- [[Modeling Domains]]
- [[Simulation Concepts in GenESyS]]

---

## 10. Documentation Status

The implementation of GenESyS has evolved significantly. As a consequence, some older wiki pages may still contain:

- outdated directory names;
- outdated build instructions;
- references to earlier repository layouts;
- assumptions about classes and modules that no longer match the current source tree.

When in doubt, prefer the current source tree and root build files over older historical text.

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

For most readers, the best next pages after `Home` are:

1. [[What is GenESyS?]]
2. [[Getting Started]]
3. [[Build and Run]]
4. [[Repository Overview]]
5. [[Core Architecture]]