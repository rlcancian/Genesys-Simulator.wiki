# FAQ

This page answers common questions about the **current** GenESyS repository and wiki.

---

## What is the main build system of the current repository?

The current repository is built primarily through the root-level CMake workflow.

Start from:

- `CMakeLists.txt`
- `CMakePresets.json`

See [[Build and Run]].

---

## Is the repository still centered on a `projects/` folder?

No. That is no longer the best current interpretation of the repository.

Historical references may still exist, but the modern workflow is root-centered and CMake-based.

See [[Repository Overview]] and [[Repository Projects]].

---

## Is the GUI the whole simulator?

No.

The GUI is only one application layer over a broader platform architecture that includes the kernel, parser, plugins, tests, and other front ends.

See [[GUI and Interaction]] and [[Core Architecture]].

---

## Does the GUI use pure CMake?

Not entirely.

The GUI is enabled from the root CMake workflow, but its current build path still depends on `qmake`.

See [[Build and Run]] and [[GUI and Interaction]].

---

## Where do I start if I am new?

Start with:

1. [[What is GenESyS?]]
2. [[Getting Started]]
3. [[Build and Run]]
4. [[Repository Overview]]

---

## Where do I start if I want to modify code?

Start with:

1. [[Developer Guide]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Core Architecture]]

---

## Where do I learn the main simulation concepts?

Read:

- [[Simulation Concepts in GenESyS]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]

---

## Where do I learn about plugins?

Read:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]

---

## Where do I find example models?

See [[Models and Examples]].

---

## Is GenESyS only for discrete-event simulation?

No.

It is better understood as a multi-domain, multi-paradigm simulation platform.

See [[Modeling Domains]].

---

## Where do I look for tracing, debugging, or execution inspection?

Read:

- [[Tracing and Breakpoints]]
- [[OnEventManager]]
- [[ModelSimulation]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Getting Started]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Developer Guide]]