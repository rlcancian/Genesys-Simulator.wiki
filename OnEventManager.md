# OnEventManager

`OnEventManager` is the subsystem responsible for **simulation-event notifications** in GenESyS.

It does **not** replace the future events list used by the discrete-event simulation engine.  
Instead, it serves a different purpose: it allows other parts of the platform to observe relevant occurrences in the model and in the simulation lifecycle.

This makes GenESyS easier to:
- inspect;
- trace;
- debug;
- connect to interfaces and tools.

---

## Why `OnEventManager` Exists

In a simulation platform, many things happen that other parts of the software may want to observe:

- a simulation begins;
- a replication starts or ends;
- a simulation event is processed;
- an entity is created, moved, or removed;
- a simulation is paused or resumed;
- a breakpoint is reached.

The simulation engine should not need to know all the possible external reactions to these occurrences.

Instead, it is better to:
1. notify that something happened;
2. let listeners react independently.

This is the role of `OnEventManager`.

---

## Two Types of Events in the Notification System

The event manager distinguishes at least two broad categories of notification objects.

### `ModelEvent`
Represents events related to the model itself, such as model-level lifecycle actions.

### `SimulationEvent`
Represents occurrences related to simulation execution, such as:
- replication start;
- event processing;
- entity movement;
- simulation pause/resume;
- breakpoints.

This is important because not all notifications belong to the same conceptual level.

---

## What the Event Manager Supports

The manager supports registration of handlers for events such as:

- model check success;
- model load;
- model save;
- replication start;
- replication step;
- replication end;
- event processing;
- entity creation;
- entity movement;
- entity removal;
- simulation start;
- simulation pause;
- simulation resume;
- simulation end;
- breakpoints.

This gives the platform a broad observability layer.

---

## Why This Is Architecturally Useful

The event manager helps GenESyS avoid direct coupling between the kernel and other concerns such as:

- GUI updates;
- logging;
- tracing;
- debugging tools;
- runtime observers;
- educational visualization tools.

Instead of hardcoding all reactions in the simulation engine, the platform allows listeners to be attached.

This is a much cleaner design.

---

## Handlers and Observers

`OnEventManager` uses an observer/listener style.

Other parts of the platform can register:
- plain function handlers;
- method-based handlers.

This means both simple callback-based code and object-oriented listener code can observe simulation execution.

---

## Examples of Useful Uses

### GUI integration
The GUI may want to react when:
- a simulation starts;
- an entity is created;
- the current event changes.

### Tracing
A trace subsystem may want to record:
- every processed event;
- entity moves;
- replication boundaries.

### Breakpoint support
A debugging or educational tool may want to pause execution when:
- time reaches a certain value;
- a certain entity is involved;
- a certain component is activated.

---

## Event Notifications vs Simulation Events

It is essential not to confuse:

### Notification events
These are emitted to observers through `OnEventManager`.

### Simulation events
These are stored in the future events list and processed by the simulation engine.

They are related, but they are not the same thing.

A simulation event may trigger one or more notification events, but they belong to different architectural layers.

---

## Why Developers Should Care

If you are extending GenESyS, `OnEventManager` is important because it gives you a structured way to:

- observe runtime behavior;
- connect tools without changing the kernel too much;
- add debugging or tracing features;
- build richer UI feedback.

Understanding it is especially useful when working on:
- GUI code;
- educational tooling;
- debugging support;
- runtime analysis tools.

---

## What to Read Next

Continue with:

- [[ModelSimulation]]
- [[Tracing and Breakpoints]]
- [[GUI and Interaction]]
- [[Simulation Concepts in GenESyS]]