# Events and Future Events

Discrete-event simulation depends on one central idea:  
the model changes state only at **relevant instants**, and those instants are represented by **events**.

In GenESyS, this idea is materialized through:

- the `Event` abstraction;
- the **future events list**;
- simulated-time advancement;
- event dispatch to model components.

This page explains how those pieces fit together.

---

## The Role of Events

An event represents an occurrence that happens at a specific simulated time and triggers a change in model state.

Examples of simulation events include:
- entity arrival;
- activity completion;
- beginning of service;
- end of service;
- transfer of an entity to another component.

In GenESyS, an event is not “the whole behavior.”  
Instead, an event carries enough information to allow the platform to dispatch execution to the right place.

---

## What an Event Needs to Know

Conceptually, an event must include:

- **when** it happens;
- **which entity** is involved;
- **which component** should handle the event;
- optionally, **which input port** of the component is relevant.

That is enough to let the simulation engine:
1. choose the event;
2. advance simulated time;
3. dispatch processing to the correct component.

---

## The Future Events List

The future events list is one of the most important runtime structures in the simulator.

It stores the events that are scheduled to happen in the future.

Its main characteristics are:

- it is ordered chronologically;
- the next event to process is the earliest one;
- events are constantly inserted and removed during execution;
- it drives the advancement of simulated time.

This structure is central to event-driven simulation.

---

## Why the Future Events List Is Important

Without a future events list, the simulator would not know:

- which event happens next;
- to what time the simulation clock should advance;
- how to organize pending activity completions and entity transfers.

This is why the future events list is one of the most fundamental structures in discrete-event simulation engines.

---

## How Simulated Time Advances

In GenESyS, simulated time does not need to move continuously.

Instead, the simulation engine:
1. takes the next event from the future events list;
2. sets simulated time to that event’s time;
3. processes the event.

This means time “jumps” from one relevant instant to the next.

That is one of the defining features of discrete-event simulation.

---

## Event Dispatch

Selecting an event is not enough.  
The simulator also needs to know **how to process it**.

GenESyS handles this by dispatching the event to a model component.  
The component is responsible for implementing the behavior associated with that occurrence.

This creates an elegant separation:

- the **simulation engine** handles time and scheduling;
- the **components** handle model-specific behavior.

---

## Events of the Model vs Events of the Simulator

It is important to distinguish two different meanings of “event” in GenESyS.

### Events of the model
These are the actual simulation events:
- they are stored in the future events list;
- they advance simulated time;
- they change model state.

### Events of the simulator
These are software-level notifications such as:
- simulation started;
- replication started;
- entity created;
- event processed;
- breakpoint reached.

These do not play the same role as model events in the future events list.

This distinction is essential to understanding the architecture.

---

## Conceptual Event Flow

A simplified event flow in GenESyS is:

1. a component schedules a future event;
2. the event is inserted into the future events list;
3. the simulation engine retrieves the earliest event;
4. simulated time advances to the event time;
5. the event is dispatched to the target component;
6. the component may schedule new events.

This loop continues until the replication ends.

---

## Who Creates Future Events?

Future events are usually created by:

- source components that schedule arrivals;
- activity-related components that schedule completions;
- entity movement operations that schedule transfers to another component;
- other behaviors that require something to happen at a future simulated time.

This means the future events list is continuously shaped by the behavior of the model itself.

---

## Why This Matters for Developers

If you are extending GenESyS, understanding events and the future events list is essential because:

- every event-driven behavior depends on it;
- time-dependent components ultimately schedule events;
- debugging simulation logic often requires understanding what was inserted in the future events list and why.

---

## What to Read Next

Continue with:

- [[ModelSimulation]]
- [[Simulation Concepts in GenESyS]]
- [[ModelComponent]]
- [[OnEventManager]]