# Model

The `Model` class is one of the most important abstractions in GenESyS.

A model is not just a diagram or a collection of blocks. In GenESyS, a model is the central object that brings together:

- model components;
- model data;
- the future events list;
- parsing support;
- tracing and event notifications;
- controls and responses;
- simulation execution support.

Because of this, understanding `Model` is essential for understanding the whole platform.

---

## Why `Model` Is Central

A simulation model needs more than structure. It needs:

- data;
- components;
- events;
- validation;
- persistence;
- execution support.

In GenESyS, all of these come together around the `Model` object.

This makes `Model` the main integration point between:
- the simulation kernel;
- the plugin/component layer;
- the parser;
- the simulation engine;
- the tooling and observability infrastructure.

---

## Main Responsibilities of `Model`

### 1. Represent the simulation model
The model contains the components and data definitions that together describe the system being simulated.

### 2. Manage model components
It provides access to the component manager and supports insertion and removal of model elements.

### 3. Manage model data
It provides access to queues, resources, variables, statistics collectors, and other model data structures.

### 4. Hold the future events list
The model stores the list of future events that drives event-based execution.

### 5. Provide entity creation and movement support
The model is involved in creating entities and sending them to components.

### 6. Provide parsing support
Expressions used inside the model are evaluated through parser-related services exposed by the model.

### 7. Provide access to simulation execution
The model owns or exposes the `ModelSimulation` object that runs replications.

### 8. Provide access to tracing and event notifications
The model exposes tracing and event-manager infrastructure used by other parts of the platform.

---

## Conceptual Structure of a Model

A good way to think about `Model` is as the **hub** of the platform.

It connects:
- **structure**: components and model data;
- **behavior**: events and simulation execution;
- **expressiveness**: parser and expressions;
- **tooling**: tracing, event notifications, controls, responses.

---

## Components and Model Data

A model includes at least two major internal universes:

### Model components
These are the process-oriented building blocks that define the flow of the model.

Examples:
- Create
- Delay
- Seize
- Release
- Dispose
- Decide
- Process

### Model data definitions
These are the underlying objects that support the model but are not necessarily flow blocks.

Examples:
- Queue
- Resource
- Variable
- StatisticsCollector
- EntityType
- Schedule
- Formula

This distinction is important because it reflects a deeper separation in the architecture:
- components represent behavior in the process flow;
- model data represents structured supporting information used by components.

---

## Future Events List

One of the most important responsibilities of `Model` is maintaining the **future events list**.

This list:
- stores the events scheduled to happen in the future;
- is ordered chronologically;
- drives the advancement of simulated time;
- is used by `ModelSimulation` to determine the next event to process.

In discrete-event simulation, this is one of the most important runtime structures in the whole system.

---

## Entity Support

The model is also responsible for entity-level operations such as:
- creating entities;
- removing entities;
- sending entities to components.

This matters because entities are not merely passive records. They are the dynamic objects that move through the model and trigger component behavior.

---

## Controls and Responses

The model also maintains concepts related to experimentation and analysis.

### Controls
These are model values that may be changed externally, typically for experimental design.

### Responses
These are outputs of the simulation that can be read and analyzed, such as statistics and performance measures.

This makes the model useful not only for running a single simulation, but also for supporting broader simulation studies.

---

## Persistence and Validation

A model is not just executed. It also needs to be:
- loaded;
- saved;
- checked for consistency;
- cleared;
- displayed or inspected.

GenESyS gives `Model` explicit responsibilities in these areas.

This reinforces the idea that a model is a structured software object, not merely a transient in-memory graph.

---

## Relationship with Other Core Classes

### `Model` and `ModelSimulation`
`ModelSimulation` executes the simulation of a `Model`.

### `Model` and `ModelComponent`
The model contains and manages components.

### `Model` and `Event`
The model owns the future events list used for event-driven execution.

### `Model` and `OnEventManager`
The model exposes event-notification infrastructure.

### `Model` and `Parser_if`
The model provides expression parsing access to components and data definitions.

---

## Why This Design Is Important

By concentrating so many responsibilities in a structured and explicit `Model` object, GenESyS gains:

- architectural clarity;
- easier integration between subsystems;
- explicit access points for simulation execution;
- a strong foundation for plugins and extensions;
- better support for teaching and inspection.

The result is that the model is not just a passive container. It is the central operational abstraction of the platform.

---

## What to Read Next

Continue with:

- [[ModelSimulation]]
- [[Events and Future Events]]
- [[Simulation Concepts in GenESyS]]