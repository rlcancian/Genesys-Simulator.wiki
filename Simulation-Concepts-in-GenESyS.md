# Simulation Concepts in GenESyS

This page connects **simulation theory** to the **software structures** used in GenESyS.

A common difficulty when studying a simulation platform is that one may understand the code without understanding the underlying simulation concepts, or understand the simulation concepts without seeing how they are implemented in software.

GenESyS becomes much easier to understand when both views are connected.

---

## Why This Page Matters

GenESyS is not just a codebase.  
It is a platform that implements simulation ideas as software abstractions.

This page is meant to answer questions such as:

- Where is the **model** in the software?
- Where is the **simulation** itself?
- What corresponds to an **event**?
- What corresponds to an **entity**?
- How are **queues** and **resources** represented?
- What is the difference between a **simulation event** and a **simulator notification event**?
- How do **components** relate to process-oriented modeling?

---

## Model

### Simulation concept
A **model** is the representation of the system being simulated.

### In GenESyS
The `Model` class is the central object that represents the simulation model and connects:
- components;
- model data;
- future events;
- parser support;
- tracing and notifications;
- execution support.

### Why it matters
The model is one of the main integration points of the platform.  
It is more than a diagram or a collection of blocks.

See also:
- [[Model]]
- [[Core Architecture]]

---

## Simulation

### Simulation concept
A **simulation** is the execution of a model over simulated time.

### In GenESyS
Simulation execution is represented explicitly by `ModelSimulation`.

This object is responsible for:
- starting simulation;
- managing replications;
- advancing simulated time;
- processing events;
- handling stepping, pause, and termination logic.

### Why it matters
GenESyS separates the idea of the **model** from the idea of the **execution of the model**.

See also:
- [[ModelSimulation]]

---

## Replication

### Simulation concept
A **replication** is a single run of the model.

In stochastic simulation, many replications may be needed to characterize behavior statistically.

### In GenESyS
Replication handling is part of the simulation-execution logic managed by `ModelSimulation`.

This includes:
- current replication number;
- total number of replications;
- initialization between replications;
- replication termination logic.

### Why it matters
It reflects the fact that simulation studies often require repeated executions rather than a single run.

See also:
- [[ModelSimulation]]

---

## Event

### Simulation concept
An **event** is an occurrence at a specific simulated time that changes the state of the model.

### In GenESyS
An event is represented explicitly by the `Event` abstraction.

Conceptually, an event needs to identify:
- event time;
- the involved entity;
- the component responsible for handling the event;
- optionally, an input port or related dispatch detail.

### Why it matters
Events are the core unit of state change in discrete-event simulation.

See also:
- [[Events and Future Events]]

---

## Future Events List

### Simulation concept
The **future events list** is the chronologically ordered structure that stores pending simulation events.

### In GenESyS
The model explicitly owns the future events list.

This list is used by `ModelSimulation` to:
- retrieve the next event;
- advance simulated time;
- dispatch model behavior.

### Why it matters
Without it, event-driven simulated-time progression would not be possible.

See also:
- [[Events and Future Events]]

---

## Simulated Time

### Simulation concept
**Simulated time** is the time inside the model, not the wall-clock time of the software execution.

### In GenESyS
Simulated time is maintained by the simulation-execution infrastructure, especially `ModelSimulation`.

It is updated by taking the time of the next event from the future events list.

### Why it matters
This is one of the core characteristics of discrete-event simulation:
time advances by jumping from event to event.

See also:
- [[ModelSimulation]]
- [[Events and Future Events]]

---

## Entity

### Simulation concept
An **entity** is a dynamic object that moves through the model.

Examples:
- customer;
- job;
- part;
- packet;
- request;
- message.

### In GenESyS
Entities are represented explicitly and are created, moved, and removed as part of the model execution.

They carry state and interact with components, queues, resources, and attributes.

### Why it matters
Entities are the main “moving objects” of process-oriented simulation models.

See also:
- [[Model]]
- [[Standard Components]]

---

## Attribute

### Simulation concept
An **attribute** is a piece of data associated with a specific entity.

Attributes are local to the entity, not global to the whole model.

### In GenESyS
Attributes belong to the entity representation and may be used in:
- routing decisions;
- conditions;
- calculations;
- state tracking.

### Why it matters
Attributes make it possible to differentiate entities and create richer behavior.

See also:
- [[Model]]
- [[Parser and Expressions]]

---

## Variable

### Simulation concept
A **variable** is usually a global model-level data item rather than something owned by a single entity.

### In GenESyS
Variables belong to the model-data layer, not to one particular entity.

### Why it matters
This helps distinguish:
- entity-local state;
- model-global state.

That distinction is important for correct modeling and good architecture.

See also:
- [[Standard Components]]
- [[Model]]

---

## Queue

### Simulation concept
A **queue** is an ordered waiting structure.

Entities in a queue remain there until some condition changes and they are allowed to continue.

### In GenESyS
Queues are explicit model-data objects.  
They are not just implicit side effects.

They may support:
- insertion/removal;
- ordering rules;
- statistics.

### Why it matters
Queues are central to many discrete-event models involving congestion and resource competition.

See also:
- [[Standard Components]]

---

## Resource

### Simulation concept
A **resource** represents limited service or processing capacity.

Examples:
- machine;
- server;
- operator;
- processing unit;
- channel.

### In GenESyS
Resources are explicit model-data objects, with concepts such as:
- capacity;
- seize/release behavior;
- state;
- resource-related statistics.

### Why it matters
Resources are the foundation of many service-system and process-flow models.

See also:
- [[Standard Components]]

---

## Activity

### Simulation concept
An **activity** is a time-consuming part of the model whose completion can usually be scheduled.

### In GenESyS
Activities are often represented by components such as Delay-like behavior.

Their completion typically results in a future event being inserted into the future events list.

### Why it matters
This shows how time-consuming modeled behavior becomes event scheduling in software.

See also:
- [[Standard Components]]
- [[Events and Future Events]]

---

## Waiting

### Simulation concept
**Waiting** occurs when an entity cannot proceed immediately and must remain paused until some condition becomes true.

### In GenESyS
Waiting is often represented through queues and supporting data structures that hold entities until:
- a resource becomes available;
- a signal is received;
- some other modeled condition changes.

### Why it matters
Waiting is one of the main sources of realism in service-system simulation.

See also:
- [[Standard Components]]

---

## Model Component

### Simulation concept
A **model component** is a building block of the model’s process-oriented structure.

Examples:
- Create;
- Delay;
- Seize;
- Release;
- Dispose;
- Decide.

### In GenESyS
Components are explicit abstractions that:
- receive dispatched events;
- perform behavior;
- move entities through the model;
- connect to other components.

### Why it matters
Components are where process-oriented modeling meets the event-driven engine.

See also:
- [[Standard Components]]
- [[Plugin System]]

---

## Process-Oriented Modeling

### Simulation concept
In **process-oriented modeling**, the model is described as a flow of operations performed on entities.

### In GenESyS
The user-facing component flow reflects this process-oriented view.

Internally, however, the platform still uses an event-driven execution model.

### Why it matters
This is one of the most important conceptual bridges in GenESyS:
- the user thinks in terms of process flow;
- the kernel executes in terms of events.

See also:
- [[Standard Components]]
- [[Events and Future Events]]

---

## Event of the Model vs Event of the Simulator

### Simulation concept
Simulation literature usually uses “event” to mean a model-state-changing occurrence.

Software platforms may also use “event” in the broader sense of a notification or callback trigger.

### In GenESyS
There are two important meanings:

#### 1. Model event
A simulation event stored in the future events list and processed by the simulation engine.

#### 2. Simulator event / notification
A software-level occurrence observed through mechanisms such as `OnEventManager`, including:
- simulation start;
- replication start/end;
- entity creation/movement/removal;
- breakpoint reached.

### Why it matters
Confusing these two layers leads to architectural misunderstanding.

See also:
- [[Events and Future Events]]
- [[OnEventManager]]

---

## Parser

### Simulation concept
Simulation models often require expressions, not just fixed numbers.

### In GenESyS
The parser evaluates expressions involving:
- arithmetic;
- logic;
- functions;
- attributes;
- model data;
- plugin-defined functions.

### Why it matters
Expression support is part of the semantics of the model, not just a convenience feature.

See also:
- [[Parser and Expressions]]

---

## Plugin

### Simulation concept
A simulation platform may need extensibility to support new model components or new modeling domains.

### In GenESyS
Plugins are first-class architectural elements that may provide:
- new components;
- new model-data abstractions;
- new parser-recognized functions;
- new domain capabilities.

### Why it matters
This is what makes the platform truly expansible.

See also:
- [[Plugin System]]
- [[Anatomy of a Plugin]]

---

## Statistics and Responses

### Simulation concept
Simulation is useful because it transforms execution into quantitative information.

### In GenESyS
Statistics collectors and response-related structures help track:
- counts;
- durations;
- queue-related data;
- resource usage;
- model outputs used in analysis.

### Why it matters
Running a model is not enough; the platform must also help extract results.

See also:
- [[Model]]
- [[Standard Components]]

---

## Putting It All Together

A useful conceptual picture of GenESyS is:

1. a **Model** defines the system structure;
2. **ModelSimulation** executes replications of that model;
3. the **future events list** drives simulated-time progression;
4. **Events** are dispatched to **model components**;
5. **Entities** move through the component flow;
6. **queues**, **resources**, **variables**, and other model data support the dynamics;
7. the **parser** gives expressive power to model parameters and logic;
8. **plugins** extend the available semantics of the platform;
9. **OnEventManager** supports observability and tooling around the execution.

This is the conceptual backbone of GenESyS.

---

## What to Read Next

Continue with:

- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]
- [[Plugin System]]