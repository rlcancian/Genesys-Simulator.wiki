# Developer Guide

This page is for contributors and maintainers who want to work on the GenESyS codebase safely, systematically, and in alignment with the current repository structure.

> **Important**
>
> This guide assumes the **current** repository organization:
>
> - root-level CMake build;
> - preset-based workflows;
> - modular separation between kernel, parser, plugins, applications, and tests.

---

## Why This Page Matters

GenESyS is not a small single-binary codebase. It is a multi-subsystem simulation platform.

That means development work should be guided by architectural boundaries and verification discipline, not only by ad hoc editing.

A good development workflow in GenESyS should preserve:

- architectural clarity;
- build reproducibility;
- extensibility;
- simulation correctness;
- testability;
- and documentation coherence.

---

## 1. Start from the Current Build Reality

When developing in the current repository, start from the root build files:

- `CMakeLists.txt`
- `CMakePresets.json`

Do not treat older subdirectory-based workflows as authoritative if they conflict with the root-level CMake workflow.

For the exact commands, see [[Build and Run]].

---

## 2. Understand the Subsystem You Are Touching

Before changing code, identify which subsystem you are actually modifying:

- `source/kernel`
- `source/parser`
- `source/plugins`
- `source/applications`
- `source/tests`
- `models`

This matters because a change in one subsystem may affect semantics, observability, extensibility, or test behavior elsewhere.

For structural context, read [[Repository Overview]] and [[Core Architecture]].

---

## 3. Kernel Changes

Kernel changes are among the highest-impact modifications in the repository.

They may affect:

- simulation execution semantics;
- event lifecycle behavior;
- parser integration;
- plugin interactions;
- GUI synchronization;
- observability and debugging flows.

Before modifying kernel code, read:

- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[OnEventManager]]
- [[Events and Future Events]]
- [[Parser and Expressions]]

---

## 4. Plugin Changes

Plugin development must respect the boundary between:

- kernel semantics;
- extensibility contracts;
- component behavior;
- model-data behavior;
- domain-specific modeling concerns.

If you are implementing or modifying plugins, read:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Modeling Domains]]

---

## 5. GUI Changes

GUI changes should not be treated as purely cosmetic.

In GenESyS, the GUI may be related to:

- model introspection;
- property editing;
- state visualization;
- trace and breakpoint workflows;
- synchronization with runtime state.

If you work on the GUI, read:

- [[GUI and Interaction]]
- [[Tracing and Breakpoints]]
- [[Build and Run]]
- [[Core Architecture]]

---

## 6. Use the Smallest Sensible Build Workflow

Do not default to the most expensive rebuild for every change.

Use the preset that best matches your task:

- `debug` for general development;
- `terminal-app` when focused on the terminal application;
- `tests-unit` for focused unit-testing work;
- `tests-kernel-unit` for kernel-focused testing;
- `tests-smoke` for broader execution checks;
- `asan` / `ubsan` for correctness investigation.

This improves feedback quality and reduces iteration cost.

---

## 7. Test Before and After Significant Changes

When you modify:

- simulation lifecycle code;
- event scheduling logic;
- parser behavior;
- plugin loading behavior;
- GUI synchronization logic;
- tracing or breakpoint logic;

you should verify behavior with focused tests and, when appropriate, broader smoke tests.

Testing is not secondary in this repository. It is part of preserving simulator correctness.

Related pages:

- [[Build and Run]]
- [[Tracing and Breakpoints]]
- [[Models and Examples]]

---

## 8. Prefer Architectural Reasoning over Local Patching

Before changing code, ask:

- Is this a kernel concern or a plugin concern?
- Does this affect model semantics?
- Does this affect simulated time or event order?
- Does this affect observability?
- Does this affect GUI-state consistency?
- Does this affect existing examples or domains?

These questions reduce the chance of introducing regressions disguised as “small fixes”.

---

## 9. Keep Documentation in the Same Vocabulary as the Architecture

When documenting or reviewing changes, describe them in terms of:

- execution lifecycle;
- event flow;
- model semantics;
- parser contract;
- plugin contract;
- GUI synchronization;
- observability;
- build/test impact.

This is more useful than describing changes only as local file edits.

---

## 10. Be Careful with Historical Documentation

Because GenESyS has evolved, some historical wiki pages may still preserve older assumptions.

As a maintainer or contributor, avoid repeating stale guidance such as:

- “start from the old project folder”;
- “the GUI build is the main build path”;
- “the repository is best understood by older IDE project layouts”.

Prefer the current source tree and root build files.

---

## 11. Good Reading Order for Developers

A productive reading order for contributors is:

1. [[Repository Overview]]
2. [[Build and Run]]
3. [[Core Architecture]]
4. [[Model]]
5. [[ModelSimulation]]
6. [[Parser and Expressions]]
7. [[Plugin System]]
8. [[Anatomy of a Plugin]]
9. [[GUI and Interaction]]
10. [[Tracing and Breakpoints]]

---

## 12. Recommended Workflow for a New Contributor

A good contributor onboarding flow is:

1. understand what GenESyS is conceptually;
2. understand how to build the current repository;
3. understand the repository structure;
4. understand the architecture;
5. identify the subsystem you will touch;
6. use the smallest sensible build-and-test workflow;
7. verify the result through focused and broader checks as appropriate.

Corresponding pages:

- [[What is GenESyS?]]
- [[Build and Run]]
- [[Repository Overview]]
- [[Core Architecture]]

---

## 13. Final Practical Rule

For most substantial contributions, you should end up touching or revisiting at least four kinds of pages mentally:

- build pages;
- architecture pages;
- execution-semantics pages;
- and extensibility pages.

In practice, the most important cross-check set is:

- [[Build and Run]]
- [[Core Architecture]]
- [[ModelSimulation]]
- [[Plugin System]]

If a change fits badly within that set, you probably need to rethink its architectural placement.

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Build and Run]]
2. [[Core Architecture]]
3. [[ModelSimulation]]
4. [[Plugin System]]