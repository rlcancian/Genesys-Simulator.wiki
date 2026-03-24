# GUI and Interaction

GenESyS should not be confused with its graphical interface.

Like many simulation platforms, it may include graphical interaction layers, but the **GUI is only one layer** over a broader simulation architecture.

This distinction is important for understanding the project correctly.

---

## Why This Page Matters

In many tools, people think the simulator *is* the GUI.

That is not a good mental model for GenESyS.

GenESyS is better understood as:
- a simulation kernel;
- a model representation;
- an event-driven execution engine;
- a plugin architecture;
- parser and model-data support;
- and one or more interaction layers.

The GUI belongs to that last category.

---

## GUI vs Kernel

### The kernel
The kernel is responsible for:
- representing the model;
- managing the future events list;
- running simulations;
- dispatching component behavior;
- supporting parser and plugin infrastructure.

### The GUI
The GUI is responsible for:
- presenting information to the user;
- allowing model interaction;
- visualizing components and execution;
- responding to simulator notifications.

The GUI should *use* the kernel, not define it.

---

## Why This Separation Is Good

Separating GUI and kernel has several advantages:

### 1. Architectural clarity
The simulation engine remains understandable as a software system, not just as a visual tool.

### 2. Easier maintenance
UI changes do not necessarily require kernel redesign.

### 3. Better extensibility
New interfaces or tools can be added without redefining the simulation core.

### 4. Educational value
Students can learn the distinction between:
- model semantics;
- execution mechanics;
- presentation and tooling.

---

## Interaction Modes

A platform like GenESyS may support different modes of interaction, such as:

- graphical interaction;
- project-based development workflows;
- direct code-level extension;
- model loading and execution workflows;
- tool-assisted tracing and inspection.

The presence of `projects/`, `docker/`, and event-observation infrastructure suggests that the platform was not designed around only a single rigid usage mode.

---

## Relationship with `OnEventManager`

The GUI is one of the natural consumers of the simulator’s notification infrastructure.

For example, a graphical layer may want to react when:
- a simulation starts or ends;
- an entity is created;
- an entity moves;
- a breakpoint is reached;
- a process event is executed.

This is why pages such as [[OnEventManager]] and [[Tracing and Breakpoints]] are important even for people interested mainly in interaction.

---

## Relationship with Models

From the user’s perspective, the GUI may be the place where:
- components are placed;
- model data is configured;
- execution is started;
- results are observed.

But the model itself belongs to the kernel-side architecture.  
The GUI only presents and manipulates it.

This distinction matters a lot for developers and maintainers.

---

## Why Developers Should Care

If you work on the GUI, you should still understand:

- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[OnEventManager]]

because GUI behavior often depends on kernel events and model structure.

A GUI that ignores the kernel architecture tends to become fragile.

---

## What to Read Next

Continue with:

- [[OnEventManager]]
- [[Tracing and Breakpoints]]
- [[Repository Projects]]
- [[Developer Guide]]