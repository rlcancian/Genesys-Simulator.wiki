# ModelSimulation

`ModelSimulation` is one of the most important execution-oriented concepts in GenESyS.

It is the part of the platform most directly associated with simulation control, simulated time progression, replications, stepping, and runtime lifecycle management.

---

## Why ModelSimulation Matters

A simulation model can describe structure, but something must still control execution.

That is why `ModelSimulation` matters.

It is the place where the platform turns model structure into actual simulation progress.

---

## Main Responsibilities

### 1. Control the simulation lifecycle

`ModelSimulation` is responsible for the operational lifecycle of a simulation run, including start, step-oriented progression, pause/resume-style control, and completion behavior.

### 2. Manage replications

Simulation platforms often need more than one run. Replication management is therefore one of the natural responsibilities of `ModelSimulation`.

### 3. Maintain simulated time

Execution in a simulator is not the same thing as wall-clock time. `ModelSimulation` is one of the main places where simulated time becomes explicit and meaningful.

### 4. Execute the event-driven loop

In an event-driven execution model, there must be logic that repeatedly selects, advances, and processes the next meaningful simulation step. `ModelSimulation` is central to that process.

### 5. Handle reporting and breakpoints

A practical simulator needs observability and controlled execution, not just raw progression. That is why `ModelSimulation` is naturally related to reporting, inspection, and breakpoint-style behavior.

---

## The Simulation Lifecycle

A useful way to think about `ModelSimulation` is as the logic that governs the sequence:

1. prepare the simulation;
2. initialize a replication;
3. execute progression steps;
4. determine termination conditions;
5. finalize the replication;
6. finalize the overall simulation.

This lifecycle viewpoint is usually more important than memorizing method names.

---

## Simulated Time

Simulated time is fundamental because it gives order and meaning to modeled changes.

`ModelSimulation` is central to the maintenance of that time axis.

Without this responsibility, event-driven execution would be much harder to reason about cleanly.

Related page:

- [[Events and Future Events]]

---

## The Main Simulation Loop

At a conceptual level, the main simulation loop is where `ModelSimulation` repeatedly advances the state of the modeled system.

In an event-driven setting, that usually means selecting the next relevant event, advancing simulated time appropriately, and applying the effects of execution.

---

## Step-by-Step Execution

Step-oriented execution is especially important for:

- learning;
- debugging;
- verification;
- and GUI-based inspection.

A well-designed simulator benefits greatly from exposing execution in a controlled, inspectable way.

Related pages:

- [[Tracing and Breakpoints]]
- [[GUI and Interaction]]

---

## Replications

Replications matter because many simulation studies require repeated runs rather than a single trajectory.

That makes replication management a core execution concern, not an optional afterthought.

---

## Warm-Up and Termination Conditions

### Warm-up

Warm-up matters because some systems should not have their early transient behavior interpreted as representative steady-state output.

### Termination conditions

A simulation must also know when to stop, whether through time-based criteria, event exhaustion, user-defined conditions, or other termination logic.

These ideas belong naturally in the `ModelSimulation` responsibility set.

---

## Breakpoints and Observability

A simulator is much easier to understand and maintain when execution can be observed and interrupted meaningfully.

That is why `ModelSimulation` should be read not only as an execution engine, but also as part of the observability story of the platform.

Related pages:

- [[OnEventManager]]
- [[Tracing and Breakpoints]]

---

## Relationship with Other Core Classes

### ModelSimulation and Model

The model provides the structured simulation world; `ModelSimulation` provides the execution of that world.

### ModelSimulation and Event

Event progression is one of the main ways simulated time acquires operational meaning.

### ModelSimulation and OnEventManager

Execution becomes much more inspectable when important transitions can be announced or observed.

### ModelSimulation and ModelComponent

Component behavior becomes dynamically meaningful through the execution lifecycle.

---

## Why This Design Is Good

The separation between model structure and execution control is one of the strengths of the GenESyS architecture.

It gives the platform:

- clearer reasoning boundaries;
- better extensibility;
- stronger observability;
- and a more teachable architecture.

---

## What to Read Next

After this page, the most natural next reading is:

1. [[Events and Future Events]]
2. [[OnEventManager]]
3. [[Tracing and Breakpoints]]
4. [[Model]]