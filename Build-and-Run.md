# Build and Run

This page describes the **current** build and execution workflow for GenESyS.

> **Important**
>
> If you have seen older instructions centered on repository subdirectories such as `projects/`, older qmake-first workflows, or older IDE-specific paths, treat those instructions as historical.
>
> The current build entry points are the root-level files:
>
> - `CMakeLists.txt`
> - `CMakePresets.json`

---

## Why This Page Matters

Build instructions are one of the first places where documentation becomes outdated after architectural evolution.

For GenESyS, the most important change is that the repository is now organized around a **root-level CMake workflow**, with presets for common build and test scenarios.

This page should be your primary operational reference for building the current repository.

---

## 1. Current Build Baseline

The repository currently uses:

- **CMake** as the main build system;
- **CMake presets** for standard workflows;
- **Ninja** as the generator used by the presets;
- **C++23** as the language standard.

The main root file is `CMakeLists.txt`, and the preset catalog is `CMakePresets.json`.

---

## 2. Main Build Modes

The preset file currently defines workflows for:

- debug build;
- release build;
- terminal application build;
- unit-test-only build;
- kernel unit-test build and run;
- smoke tests;
- AddressSanitizer;
- UndefinedBehaviorSanitizer.

This means the build is no longer best understood as a single monolithic “compile everything the old way” process. Instead, it is a set of task-oriented configurations.

---

## 3. Standard Debug Build

Use this when you want a normal development build.

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

This is the best general-purpose build for day-to-day development.

---

## 4. Release Build

Use this for optimized builds.

```bash
cmake --preset release
cmake --build --preset release
```

A release build is useful when you want a faster executable or when you want behavior closer to production settings.

---

## 5. Build the Terminal Application

The terminal application has a dedicated preset.

```bash
cmake --preset terminal-app
cmake --build --preset terminal-app
```

This builds the terminal application target and is the preferred route when you are interested specifically in the terminal front end.

Related pages:

- [[Getting Started]]
- [[Repository Overview]]
- [[Simulation Concepts in GenESyS]]

---

## 6. Unit Tests

A focused unit-test-only workflow is provided through dedicated presets.

### General unit-test preset

```bash
cmake --preset tests-unit
cmake --build --preset tests-unit
ctest --preset tests-unit
```

### Kernel unit tests

```bash
cmake --preset tests-kernel-unit
cmake --build --preset tests-kernel-unit-run
ctest --preset tests-kernel-unit
```

The kernel-unit workflow is particularly important for work centered on the simulator core.

Related pages:

- [[Developer Guide]]
- [[Core Architecture]]
- [[ModelSimulation]]
- [[OnEventManager]]

---

## 7. Smoke Tests

Smoke tests have their own preset workflow.

```bash
cmake --preset tests-smoke
cmake --build --preset tests-smoke
ctest --preset tests-smoke
```

Use this when you want a broader execution-level verification rather than only isolated unit tests.

Related pages:

- [[Tracing and Breakpoints]]
- [[GUI and Interaction]]
- [[Models and Examples]]

---

## 8. Sanitizer Builds

The preset catalog also supports sanitizer-based checking.

### AddressSanitizer

```bash
cmake --preset asan
cmake --build --preset asan
ctest --preset asan
```

### UndefinedBehaviorSanitizer

```bash
cmake --preset ubsan
cmake --build --preset ubsan
ctest --preset ubsan
```

These workflows are especially useful when working on low-level runtime changes, memory correctness, and undefined behavior issues.

Related pages:

- [[Developer Guide]]
- [[Tracing and Breakpoints]]
- [[Core Architecture]]

---

## 9. GUI Build

The GUI remains part of the current repository, but its build path must be understood precisely.

### What is true now

- the GUI is enabled from the **root CMake build**;
- the GUI source lives under `source/applications/gui/qt/GenesysQtGUI`;
- the GUI is currently orchestrated by CMake;
- but the actual GUI compilation path still depends on `qmake`.

### Example GUI build

```bash
cmake -S . -B build/gui -G Ninja \
  -DGENESYS_BUILD_GUI_APPLICATION=ON \
  -DGENESYS_BUILD_TESTS=OFF

cmake --build build/gui --target genesys_gui
```

### Requirements

You must have a Qt environment installed, and one of the following must be available in `PATH`:

- `qmake6`
- `qmake-qt5`
- `qmake`

If `qmake` is missing, GUI configuration will fail.

Related page:

- [[GUI and Interaction]]

---

## 10. Out-of-Source Builds

The repository should be built using out-of-source build directories.

That means generated files should go under directories such as:

- `build/debug`
- `build/release`
- `build/tests-kernel-unit`
- `build/tests-smoke`
- `build/asan`
- `build/ubsan`

Do **not** treat source directories as the place for generated build output.

This is one of the practical differences from older project layouts.

---

## 11. GTest Behavior

When tests are enabled, the build tries to find a packaged `GTest`.

If a packaged version is not found, the repository falls back to the bundled `source/gtest` tree.

This is useful because it reduces setup friction and makes the test build more robust across different environments.

---

## 12. Relationship with Other Pages

This page explains **how to build and run the current repository**.

It should be read together with:

- [[Repository Overview]] — to understand where things live;
- [[Developer Guide]] — to understand maintenance workflows;
- [[Core Architecture]] — to understand what the build is actually assembling;
- [[GUI and Interaction]] — to understand the GUI side of the platform.

If you are new to GenESyS, read [[Getting Started]] before going too deep into the build matrix.

---

## 13. Common Documentation Pitfalls

The most common documentation mistakes for this topic are:

- describing `projects/` as the main build entry point;
- ignoring the root `CMakeLists.txt`;
- ignoring `CMakePresets.json`;
- treating the GUI build as if it were the only build path;
- describing a build process that no longer matches the source tree.

This page should be considered authoritative over older scattered references.

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Repository Overview]]
2. [[Developer Guide]]
3. [[GUI and Interaction]]
4. [[Core Architecture]]