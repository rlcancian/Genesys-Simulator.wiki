# Core Architecture

This page explains the current architectural core of GenESyS.

GenESyS should be understood not as a single rigid simulator application, but as a **simulation platform architecture** organized around a reusable kernel, parser infrastructure, plugin extensibility, application layers, and automated verification support.

---

## Why Core Architecture Matters

Without an architectural view, a reader sees only files and classes.

With an architectural view, the reader can understand:

- why the repository is split into subsystems;
- why build targets are separated;
- why plugins are central rather than incidental;
- how simulation execution is connected to models, events, parser support, GUI behavior, and observability.

This page provides that integrative view.

---

## 1. Main Architectural Layers

A good current high-level picture is:

1. **Kernel**
2. **Parser**
3. **Plugins**
4. **Applications**
5. **Tests and examples**

These are not arbitrary folders. They represent distinct responsibilities.

---

## 2. Kernel

The kernel is the reusable execution and support foundation of the simulator.

Conceptually, it includes:

- utility support;
- statistics support;
- simulator support/runtime classes;
- model and execution infrastructure;
- event handling;
- observability hooks.

The kernel is where the simulator becomes more than a collection of independent components.

Related pages:

- [[Model]]
- [[ModelSimulation]]
- [[OnEventManager]]
- [[Events and Future Events]]

---

## 3. Parser

The parser layer provides expression and semantic support required by the platform.

This is important because many simulator behaviors depend on more than fixed compiled constants. They depend on configurable expressions, evaluated values, and model-level semantics that must be interpreted consistently.

The parser is therefore not a secondary convenience. It is part of the execution model of the platform.

Related page:

- [[Parser and Expressions]]

---

## 4. Plugins

Plugins are a first-class architectural mechanism in GenESyS.

They are not merely optional add-ons. They are one of the principal means by which the simulator acquires modeling behavior and domain-specific expressiveness.

This is one of the strongest reasons GenESyS should be understood as an extensible platform.

Related pages:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Modeling Domains]]

---

## 5. Applications

Applications are the user-facing or integration-facing layers that sit on top of the core platform.

These include:

- terminal-oriented use;
- GUI-oriented interaction;
- web-oriented application logic where enabled.

This separation is architecturally important because it prevents the simulator core from being conflated with any single front end.

Related pages:

- [[GUI and Interaction]]
- [[Build and Run]]

---

## 6. Tests and Examples

Tests and models are not merely accessories around the codebase.

They provide:

- verification of behavior;
- regression resistance;
- operational examples;
- didactic examples;
- architectural reading material for users and developers.

Related pages:

- [[Models and Examples]]
- [[Tracing and Breakpoints]]
- [[Developer Guide]]

---

## 7. Core Architectural Relationships

The current architecture becomes easier to understand if read through a few central relationships.

### Model-centered relationship

A simulation model is the organizing structure in which components, data definitions, events, and execution semantics come together.

Related page:

- [[Model]]

### Execution-centered relationship

The execution lifecycle is handled through simulation-control logic that governs time, replications, stepping, and termination.

Related page:

- [[ModelSimulation]]

### Event-centered relationship

Event progression is essential to the execution semantics of event-driven and related simulation styles.

Related page:

- [[Events and Future Events]]

### Observability-centered relationship

A simulator architecture is much more maintainable and teachable when execution events can be observed, traced, and reacted to.

Related pages:

- [[OnEventManager]]
- [[Tracing and Breakpoints]]

### Extensibility-centered relationship

A reusable kernel becomes dramatically more powerful when coupled with a structured plugin mechanism.

Related pages:

- [[Plugin System]]
- [[Anatomy of a Plugin]]

---

## 8. Architectural Strength of GenESyS

The architectural strength of GenESyS lies in the fact that it does not lock modeling semantics into a single form.

Instead, it combines:

- reusable execution infrastructure;
- plugin-oriented extensibility;
- parser-based semantic flexibility;
- support for multiple domains;
- multiple front-end styles;
- and observable execution behavior.

That is why the repository supports a broad range of modeling domains.

Related page:

- [[Modeling Domains]]

---

## 9. Architectural Reading Strategy

If you want to understand the platform deeply, do not read it in a random order.

A productive sequence is:

1. [[Repository Overview]]
2. [[Build and Run]]
3. [[Model]]
4. [[ModelSimulation]]
5. [[Events and Future Events]]
6. [[OnEventManager]]
7. [[Parser and Expressions]]
8. [[Plugin System]]
9. [[GUI and Interaction]]

This progression moves from structure to execution to extensibility.

---

## 10. Architecture and Current Build Organization

The current root-level build organization reflects the architecture directly.

The build separates:

- kernel subareas;
- parser;
- plugins;
- optional applications;
- tests.

That is an architectural signal, not just a build-system detail.

It means the repository maintainers are explicitly preserving subsystem boundaries.

For the operational implications, see [[Build and Run]].

---

## 11. Architecture and Modeling Breadth

Because GenESyS is plugin-oriented and not tied to a single simulation style, it can host multiple modeling families.

That includes at least:

- discrete-event simulation;
- queueing/service-system modeling;
- logic/FSM/EFSM modeling;
- cellular automata;
- differential-equation-based modeling;
- stochastic and Markov-related modeling;
- SPICE/circuit/electronic modeling;
- hybrid and multi-domain modeling;
- biological and organic system modeling.

Related page:

- [[Modeling Domains]]

---

## 12. Relationship with Other Core Pages

This page is architectural and integrative.

For class- or concern-specific reading, continue with:

- [[Model]]
- [[ModelSimulation]]
- [[OnEventManager]]
- [[Parser and Expressions]]
- [[Events and Future Events]]

For extensibility and components, continue with:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Standard Components]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Model]]
2. [[ModelSimulation]]
3. [[Events and Future Events]]
4. [[Plugin System]]