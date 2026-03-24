# Core Architecture

GenESyS is organized as a **simulation platform**, not just as a fixed end-user simulator. Its architecture separates the concerns of:

- representing a model;
- executing a simulation;
- managing events and event observers;
- parsing expressions;
- storing model data;
- loading and using plugins;
- interacting with user-facing tools and interfaces.

At a high level, the platform can be understood through the following layers:

1. **Kernel / Core infrastructure**  
   The low-level classes that define the platform behavior.

2. **Model representation**  
   The classes that represent a simulation model, its components, and its data.

3. **Simulation execution**  
   The classes that run replications, advance simulated time, and process events.

4. **Observability and tooling hooks**  
   The classes that notify listeners about simulation lifecycle events and internal occurrences.

5. **Parser and expression support**  
   The infrastructure that evaluates expressions used in model parameters and logic.

6. **Plugins and domain extensions**  
   The extensibility layer used to introduce new model components and modeling domains.

---

## Architectural Principles

### 1. Separation between platform and model
GenESyS distinguishes the broader simulation platform from the specific model being simulated.  
A model is not “the simulator itself”; it is an object managed by the simulator.

### 2. Event-driven execution
The platform is strongly centered on **discrete-event simulation** principles, with explicit support for:
- a future events list;
- simulated time;
- event dispatch;
- replication control.

### 3. Extensibility through plugins
A significant part of the modeling behavior is not hardcoded into a single monolithic executable.  
Instead, GenESyS is designed to grow by loading and using plugins.

### 4. Explicit model data structures
Queues, resources, variables, statistics collectors, and other model artifacts are treated as structured objects inside the model.

### 5. Observability by design
The platform includes event notification mechanisms that allow other parts of the software to observe simulation progress, model lifecycle events, and entity-related occurrences.

---

## Core Objects

The most important architectural objects are:

- **Simulator**  
  The broader platform context.

- **Model**  
  The central object that represents a simulation model.

- **ModelSimulation**  
  The object responsible for executing the simulation of a model.

- **Event**  
  The object representing an event in the future events list.

- **ModelComponent**  
  The abstraction used for process-oriented model components.

- **OnEventManager**  
  The event notification subsystem of the simulator.

- **Parser_if**  
  The parser abstraction used to evaluate expressions.

---

## How the Architecture Fits Together

A simplified view is:

1. A **Simulator** owns or manages one or more **Model** instances.
2. A **Model** contains:
   - components;
   - model data;
   - a future events list;
   - parser access;
   - tracing and event-management support;
   - a **ModelSimulation** object.
3. **ModelSimulation** runs replications of the model.
4. During execution, events are taken from the future events list and dispatched to **ModelComponent** instances.
5. Components manipulate entities, queues, resources, and other model data.
6. The **OnEventManager** notifies observers about simulation lifecycle and internal events.
7. Plugins extend the available components, data structures, and sometimes even parser-recognized language constructs.

---

## Why This Architecture Matters

This architecture makes GenESyS useful in at least three ways:

### As a simulator
It can run models and produce results.

### As a teaching platform
It allows students to see how simulation ideas map to real software structures.

### As a research and development platform
It supports experimentation with:
- new components;
- new domains;
- new parser functions;
- new event-handling strategies;
- new architectural ideas.

---

## What to Read Next

To go deeper into the architecture, continue with:

- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]
- [[Parser and Expressions]]
- [[Plugin System]]