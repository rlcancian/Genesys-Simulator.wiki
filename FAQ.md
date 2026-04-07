# FAQ

This page answers common questions about the **current** GenESyS repository and wiki.

---

## Build and Repository

### What is the main build system of the current repository?

The current repository is built primarily through the root-level CMake workflow.

Start from:

- `CMakeLists.txt`
- `CMakePresets.json`

See [[Build and Run]].

### Is the repository still centered on a `projects/` folder?

No. That is no longer the best current interpretation of the repository.

Historical references may still exist, but the modern workflow is root-centered and CMake-based.

See [[Repository Overview]] and [[Repository Projects]].

### What is the safest first build to try?

For most readers, the safest first workflow is the standard debug build:

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

See [[Build and Run]].

### Where should I look to understand the repository layout?

Read [[Repository Overview]].

---

## GUI and Interaction

### Is the GUI the whole simulator?

No.

The GUI is only one application layer over a broader platform architecture that includes the kernel, parser, plugins, tests, and other front ends.

See [[GUI and Interaction]] and [[Core Architecture]].

### Does the GUI use pure CMake?

Not entirely.

The GUI is enabled from the root CMake workflow, but its current build path still depends on `qmake`.

See [[Build and Run]] and [[GUI and Interaction]].

### Do I need the GUI to understand the platform?

No.

The platform can and should be understood at the architectural level without treating the GUI as the whole system.

A better path is:

- [[What is GenESyS?]]
- [[Repository Overview]]
- [[Core Architecture]]

---

## Architecture and Core Concepts

### Where do I learn what GenESyS actually is?

Start with [[What is GenESyS?]].

### Where do I learn the main simulation concepts?

Read:

- [[Simulation Concepts in GenESyS]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]

### Where do I look for execution semantics?

Read:

- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]
- [[Tracing and Breakpoints]]

### Where do I understand the overall architectural structure?

Read:

- [[Repository Overview]]
- [[Core Architecture]]

---

## Plugins and Domains

### Where do I learn about plugins?

Read:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]

### Is GenESyS only for discrete-event simulation?

No.

It is better understood as a multi-domain, multi-paradigm simulation platform.

See [[Modeling Domains]].

### Where do I see practical component vocabulary?

Read [[Standard Components]].

### Where do I understand the broader domain breadth?

Read [[Modeling Domains]] and [[Autoloaded Plugins]].

---

## Examples, Usage, and Debugging

### Where do I find example models?

See [[Models and Examples]].

### Where do I look for tracing, debugging, or execution inspection?

Read:

- [[Tracing and Breakpoints]]
- [[OnEventManager]]
- [[ModelSimulation]]

### Where should I start if I just want to get going?

Start with:

1. [[What is GenESyS?]]
2. [[Getting Started]]
3. [[Build and Run]]
4. [[Repository Overview]]

---

## Development and Maintenance

### Where do I start if I want to modify code?

Start with:

1. [[Developer Guide]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Core Architecture]]

### Which pages matter most for contributors?

The most important pages are:

- [[Developer Guide]]
- [[Build and Run]]
- [[Core Architecture]]
- [[Plugin System]]

### Is `Repository Projects` still a primary page?

No.

It is now mostly a clarification page about historical vs current interpretations of “projects” in the repository.

For current structure, prefer [[Repository Overview]].

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Getting Started]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Developer Guide]]