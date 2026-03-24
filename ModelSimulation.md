# ModelSimulation

`ModelSimulation` is the class responsible for **executing the simulation of a model** in GenESyS.

It is the core of the event-driven execution engine.  
If `Model` represents the system being simulated, `ModelSimulation` represents the act of simulating it.

---

## Why `ModelSimulation` Matters

A simulation platform needs a specific object responsible for:

- starting the simulation;
- running replications;
- advancing simulated time;
- processing events;
- pausing, stepping, and stopping execution;
- checking termination conditions.

In GenESyS, these responsibilities are concentrated in `ModelSimulation`.

This makes it one of the most important classes in the kernel.

---

## Main Responsibilities

### 1. Control the simulation lifecycle
`ModelSimulation` manages actions such as:
- start;
- pause;
- step;
- stop.

### 2. Manage replications
A simulation may consist of one or more replications.  
`ModelSimulation` controls:
- current replication number;
- total number of replications;
- initialization between replications.

### 3. Maintain simulated time
The class stores the current **simulated time**, which is the time in the model, not the wall-clock execution time.

### 4. Execute the event-driven loop
It repeatedly:
- gets the next event from the future events list;
- advances simulated time;
- dispatches the event for processing;
- checks if the replication should end.

### 5. Handle reporting and breakpoints
It supports:
- reporting;
- warm-up handling;
- breakpoints by time, entity, and component;
- event-oriented step-by-step execution.

---

## The Simulation Lifecycle

A simplified view of the lifecycle is:

1. **Check the model**
2. **Initialize the simulation**
3. **Initialize a replication**
4. **Run the main simulation loop**
5. **End the replication**
6. **Repeat if more replications are required**
7. **End the simulation**

This structure is important because it separates:
- global simulation initialization;
- replication-specific initialization;
- event-by-event execution.

---

## Simulated Time

One of the key data members of `ModelSimulation` is the current simulated time.

This value represents:
- the current time in the simulated model;
- the instant associated with the current event;
- the time basis used to interpret model evolution.

It is critical to understand that this is **not** the real execution time of the software.

In discrete-event simulation, simulated time usually advances by **jumping** to the time of the next scheduled event, rather than by small fixed increments.

---

## The Main Simulation Loop

The core idea of `ModelSimulation` is the event-driven loop.

Conceptually, each iteration does the following:

1. obtain the next event from the future events list;
2. remove it from the list;
3. update the current event;
4. advance simulated time to the event time;
5. dispatch the event to the appropriate model component;
6. check whether the replication should continue.

This is one of the clearest places where GenESyS materializes the logic of discrete-event simulation.

---

## Step-by-Step Execution

GenESyS supports more than “run until the end.”

Because `ModelSimulation` exposes stepping and control features, it can also support:
- debugging;
- educational inspection of event progression;
- pause-on-event behavior;
- event-level observation and tracing.

This is especially useful in a platform intended for both teaching and development.

---

## Replications

A replication is a single run of the model.

`ModelSimulation` manages:
- how many replications must be executed;
- which replication is currently running;
- what must be reinitialized between replications;
- when a replication ends.

This is critical in stochastic simulation, where a single run is not enough to characterize model behavior.

---

## Warm-Up and Termination Conditions

The class also supports concepts that matter in serious simulation studies.

### Warm-up
The system may allow an initial transient period to be excluded from statistics collection or interpretation.

### Termination conditions
A replication may end because of:
- a maximum replication length;
- an explicit termination condition;
- an empty future events list;
- other model-specific stopping logic.

---

## Breakpoints and Observability

`ModelSimulation` also exposes breakpoint-related support.

Breakpoints may be defined on:
- simulated time;
- entities;
- components.

This makes the platform more useful for:
- tracing;
- debugging;
- interactive study of simulation behavior.

---

## Relationship with Other Core Classes

### `ModelSimulation` and `Model`
`ModelSimulation` is attached to a specific model and depends on it for:
- the future events list;
- model data;
- components;
- event managers;
- parser-related support.

### `ModelSimulation` and `Event`
It processes events one by one.

### `ModelSimulation` and `OnEventManager`
It generates or triggers notifications about simulation lifecycle and runtime occurrences.

### `ModelSimulation` and `ModelComponent`
After selecting the next event, it dispatches the event to the relevant component.

---

## Why This Design Is Good

This explicit simulation-execution class gives GenESyS several advantages:

- clearer architecture;
- easier debugging and observation;
- cleaner separation between “model” and “simulation execution”;
- better support for replications and reporting;
- easier teaching of event-driven simulation principles.

Instead of hiding execution logic inside scattered parts of the codebase, GenESyS gives it a visible home.

---

## What to Read Next

Continue with:

- [[Events and Future Events]]
- [[OnEventManager]]
- [[Simulation Concepts in GenESyS]]
- [[Tracing and Breakpoints]]