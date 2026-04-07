# Tracing and Breakpoints

This page explains the role of tracing, breakpoints, and runtime observability in GenESyS.

A simulator is much easier to understand, debug, teach, and maintain when execution is observable.

---

## Why This Page Matters

Simulation software can be difficult to reason about if execution is treated as an opaque process.

Tracing and breakpoint support make the platform more useful because they help readers and developers inspect:

- lifecycle transitions;
- execution progression;
- event-related behavior;
- model-state changes;
- and significant runtime milestones.

---

## 1. Tracing

Tracing is the structured recording or exposure of relevant simulator behavior.

Tracing helps answer questions such as:

- What happened?
- In what order did it happen?
- At what simulated time did it happen?
- Which model structure or execution path was involved?

This is valuable for both debugging and interpretation.

---

## 2. Breakpoints

Breakpoints are useful because sometimes execution should not only be observed after the fact. It should also be paused or inspected while it is happening.

This is especially useful for:

- teaching;
- debugging;
- runtime inspection;
- and GUI-assisted execution analysis.

---

## 3. Tracing and ModelSimulation

Tracing and breakpoints are strongly connected to `ModelSimulation` because the execution lifecycle is where many important transitions occur.

Related page:

- [[ModelSimulation]]

---

## 4. Tracing and Events

Event-driven progression becomes much easier to inspect when event ordering and simulated-time advancement can be traced or paused around meaningful transitions.

Related page:

- [[Events and Future Events]]

---

## 5. Tracing and OnEventManager

A notification-oriented layer such as `OnEventManager` is naturally related to structured observability.

That relationship is one of the reasons observability is not merely an afterthought in the platform.

Related page:

- [[OnEventManager]]

---

## 6. Tracing and GUI

A GUI can benefit significantly from structured observability because it may need to display, synchronize with, or react to runtime progression.

That is one of the reasons tracing and interaction should often be read together.

Related page:

- [[GUI and Interaction]]

---

## 7. Why Observability Is Architecturally Important

Observability is not only a convenience feature.

It is architecturally important because it supports:

- maintainability;
- correctness investigation;
- student understanding;
- runtime diagnostics;
- and safer evolution of the platform.

---

## 8. How to Use This Page

This page is best read as part of the execution and debugging story of GenESyS.

If you are trying to understand runtime progression deeply, read this page together with:

- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]

If you are trying to understand user-facing runtime inspection, also read:

- [[GUI and Interaction]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[ModelSimulation]]
2. [[OnEventManager]]
3. [[Events and Future Events]]
4. [[GUI and Interaction]]