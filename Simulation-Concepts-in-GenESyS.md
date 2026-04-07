# Simulation Concepts in GenESyS

This page introduces the main simulation concepts that help make sense of the GenESyS platform.

It is intended as a conceptual bridge between architecture and practical modeling.

---

## Why This Page Matters

A reader can understand the repository structure and still miss the meaning of the simulator if the core simulation concepts are unclear.

This page therefore focuses on the conceptual vocabulary that appears repeatedly across the platform.

---

## 1. Model

A **model** is the structured representation of the system being simulated.

In GenESyS, the model is not just a picture or a static definition. It is a central abstraction that organizes structure, semantics, and execution-related meaning.

Related page:

- [[Model]]

---

## 2. Simulated Time

Simulated time is the time axis of the modeled system, not the wall-clock time of the computer running the simulator.

This distinction is fundamental to understanding all event-driven and many other simulation styles.

Related page:

- [[ModelSimulation]]

---

## 3. Event

An **event** is a meaningful change in model state.

In event-driven simulation, events are one of the main mechanisms by which the simulator progresses.

Related page:

- [[Events and Future Events]]

---

## 4. Future Events

A future-event structure stores state changes that are scheduled to occur later in simulated time.

This idea is central to event-driven progression.

Related page:

- [[Events and Future Events]]

---

## 5. Component

A **component** is a modeling building block that contributes behavior to the model.

In GenESyS, components are deeply tied to the plugin-oriented structure of the platform.

Related pages:

- [[Standard Components]]
- [[Plugin System]]

---

## 6. Model Data

Many models need supporting structures such as queues, resources, variables, and related definitions.

These are not always best understood as transient runtime events. They are part of the semantic structure of the model.

---

## 7. Entity

An **entity** is often the dynamic object that moves through or is transformed by the model.

This concept is especially important in process-oriented and discrete-event modeling styles.

---

## 8. Replication

A **replication** is one run of a simulation experiment under a given model setup.

Replications matter because simulation analysis often depends on repeated runs rather than a single trajectory.

Related page:

- [[ModelSimulation]]

---

## 9. Warm-up

A **warm-up** period exists when early transient behavior should not be treated as representative of the system’s long-run behavior.

This concept is important in many simulation studies.

Related page:

- [[ModelSimulation]]

---

## 10. Termination Condition

A **termination condition** determines when a simulation or replication should stop.

This may depend on time, event exhaustion, logical conditions, or study design.

---

## 11. Trace and Breakpoint

A simulator becomes much more useful when execution can be observed and interrupted meaningfully.

Tracing and breakpoints are part of the observability vocabulary of GenESyS.

Related pages:

- [[Tracing and Breakpoints]]
- [[OnEventManager]]

---

## 12. Expression and Parser Support

Model semantics often depend on formulas, conditions, and evaluated expressions rather than only on hardcoded constants.

That is why parser and expression support are part of the conceptual vocabulary of the platform.

Related page:

- [[Parser and Expressions]]

---

## 13. Plugin

A **plugin** is an extensibility unit that allows GenESyS to support different kinds of components, domains, and modeling structures over a shared platform.

Related pages:

- [[Plugin System]]
- [[Anatomy of a Plugin]]

---

## 14. Multi-Domain Modeling

GenESyS is not confined to one narrow simulation style.

It supports a broader conceptual universe that includes event-driven, state-machine-oriented, stochastic, circuit-related, and other modeling families.

Related page:

- [[Modeling Domains]]

---

## Relationship with Other Pages

This page is most useful when read together with:

- [[What is GenESyS?]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[Plugin System]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Model]]
2. [[ModelSimulation]]
3. [[Events and Future Events]]
4. [[Plugin System]]