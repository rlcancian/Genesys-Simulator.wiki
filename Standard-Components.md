# Standard Components

This page explains how to think about the standard component vocabulary of GenESyS.

The goal is not to catalog every possible plugin exhaustively, but to clarify what “standard components” means in the current platform context.

---

## Why Standard Components Matter

In a plugin-oriented simulator, not every extension plays the same role.

Some plugins correspond to the core modeling vocabulary that many users will encounter early and often. These are what it makes sense to call **standard components**.

Understanding them helps readers move from architecture to practical modeling.

---

## 1. What “Standard” Means Here

A standard component is a building block that:

- appears frequently in common modeling workflows;
- is conceptually central to ordinary simulator usage;
- helps express typical process-flow or model-structure behavior;
- and serves as part of the everyday modeling vocabulary of the platform.

This is a conceptual classification, not necessarily a rigid implementation category.

---

## 2. Typical Examples of Standard Components

The current plugin ecosystem clearly includes standard modeling building blocks associated with concepts such as:

- create
- delay
- dispose
- process
- queue
- resource
- seize
- release
- route
- station
- record
- decide
- assign
- batch
- separate
- hold
- signal
- storage
- variable

These names reflect the kinds of standard blocks that many users will encounter in practical modeling.

---

## 3. Why These Components Matter

These components matter because they provide the most direct route from simulation concepts to concrete models.

They help express ideas such as:

- arrivals;
- waiting;
- service;
- resource competition;
- branching decisions;
- recording of results;
- and movement through modeled structure.

---

## 4. Standard Components and Model Semantics

Standard components are not just visual or textual tokens.

They matter because they influence:

- event progression;
- entity flow;
- model state transitions;
- and the interpretation of a model’s operational logic.

That is why they should be understood together with core execution concepts.

Related pages:

- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]

---

## 5. Standard Components and Plugins

In GenESyS, standard components are still part of the plugin-oriented architecture.

That is an important strength of the platform: common modeling blocks can exist within the same extensibility framework that also supports more specialized domains.

Related pages:

- [[Plugin System]]
- [[Anatomy of a Plugin]]

---

## 6. Standard vs Specialized Components

A useful distinction is:

### Standard components
Frequent, generally useful building blocks for widely used modeling flows.

### Specialized components
Components associated with narrower domains such as circuit modeling, modal logic, dynamic equations, or other more specialized semantic areas.

This distinction helps newcomers focus on the most useful vocabulary first.

---

## 7. How to Study Standard Components

A good learning path is:

1. understand the core simulation concepts;
2. understand the architecture;
3. then read standard components as the practical modeling vocabulary of the system.

For actual usage, combine this page with example models.

Related pages:

- [[Simulation Concepts in GenESyS]]
- [[Models and Examples]]

---

## Relationship with Other Pages

This page should be read together with:

- [[Plugin System]]
- [[Autoloaded Plugins]]
- [[Simulation Concepts in GenESyS]]
- [[Models and Examples]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Models and Examples]]
2. [[Simulation Concepts in GenESyS]]
3. [[Plugin System]]
4. [[Modeling Domains]]