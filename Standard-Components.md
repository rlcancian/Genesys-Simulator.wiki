# Standard Components

This page documents the most important **standard modeling components** in GenESyS, especially those used in process-oriented and discrete-event simulation workflows.

These components are the building blocks most users will encounter first.

They are also useful for developers, because they show how GenESyS turns simulation concepts into component-level software abstractions.

---

## Why Standard Components Matter

Standard components are where many users first experience the platform.

They are also where key simulation ideas become concrete, such as:

- creating entities;
- waiting;
- using resources;
- delaying an entity;
- routing decisions;
- collecting statistics;
- ending an entity’s trajectory.

In that sense, standard components sit at the boundary between:
- the simulation kernel;
- the modeling language offered to the user.

---

## Typical Core Components

Below is a practical overview of the most relevant standard components.

---

## Create

### Role
Introduces entities into the model.

### Conceptual meaning
Represents arrivals, generation of jobs/customers/messages, or any source of dynamic objects entering the system.

### Typical behavior
- creates entities;
- may assign entity type or attributes;
- schedules future arrivals;
- sends newly created entities into the model flow.

### Why it matters
Create is usually the beginning of a simulation trajectory.

---

## Delay

### Role
Keeps an entity in an activity for some amount of simulated time.

### Conceptual meaning
Represents service, processing, transportation, waiting with known completion logic, or any other time-consuming activity.

### Typical behavior
- evaluates a delay expression;
- schedules a future completion event;
- forwards the entity when the delay ends.

### Why it matters
Delay is one of the clearest examples of how activity completion becomes a future event.

---

## Dispose

### Role
Removes an entity from the model.

### Conceptual meaning
Represents departure, completion, exit, destruction, or termination of the entity’s participation in the system.

### Typical behavior
- records completion-related data if needed;
- removes the entity from active simulation flow.

### Why it matters
Dispose closes the entity lifecycle inside the model.

---

## Seize

### Role
Captures capacity from a resource.

### Conceptual meaning
Represents allocation of limited service capacity.

### Typical behavior
- checks resource availability;
- if capacity is available, allocates it;
- otherwise, the entity may have to wait.

### Why it matters
Seize connects flow logic to resource constraints.

---

## Release

### Role
Returns previously allocated resource capacity.

### Conceptual meaning
Represents the end of resource usage.

### Typical behavior
- releases resource units;
- may trigger the continuation of waiting entities.

### Why it matters
Release is crucial for restoring service capacity and enabling queue progression.

---

## Queue

### Role
Represents ordered waiting.

### Conceptual meaning
A passive waiting structure where entities remain until some condition changes.

### Typical behavior
- stores waiting entities;
- supports ordering rules such as FIFO, LIFO, or attribute-based ordering;
- tracks queue-related statistics.

### Why it matters
Queues are central in service systems, congestion, and resource competition.

---

## Resource

### Role
Represents limited service or processing capacity.

### Conceptual meaning
A server, machine, operator, channel, processor, or any limited-capacity object used by entities.

### Typical behavior
- stores capacity and state;
- supports seize/release logic;
- tracks resource-related statistics.

### Why it matters
Resources are one of the classic structural concepts of discrete-event simulation.

---

## Process

### Role
Represents a higher-level process block, often combining multiple ideas.

### Conceptual meaning
A compact process-oriented abstraction that may include resource usage and activity duration.

### Why it matters
Useful for building models faster, especially when a more compact representation is preferred.

---

## Decide

### Role
Represents branching logic.

### Conceptual meaning
Controls routing based on conditions, probabilities, or model state.

### Typical behavior
- evaluates a condition or probabilistic rule;
- sends the entity to one of several possible outputs.

### Why it matters
Decide introduces structural variability into the process flow.

---

## Record

### Role
Captures values or events for analysis.

### Conceptual meaning
A way to explicitly observe and store data or counts relevant to the model.

### Why it matters
Useful when standard built-in statistics are not enough.

---

## Assign

### Role
Assigns values to variables, attributes, or expressions.

### Conceptual meaning
Represents local or global state updates.

### Why it matters
Assign is a key bridge between structural flow and model state manipulation.

---

## Variable

### Role
Represents global model state.

### Conceptual meaning
Unlike entity attributes, variables belong to the model rather than to one specific entity.

### Why it matters
Variables are essential for global control logic and model-wide conditions.

---

## Schedule

### Role
Represents time-dependent configuration or values.

### Conceptual meaning
Supports variation over time, often used with arrivals, capacities, or availability rules.

### Why it matters
Schedules are useful for building more realistic time-varying models.

---

## How to Read Standard Components

Each standard component should be understood at three levels:

### 1. Simulation concept
What idea from simulation theory does it represent?

### 2. Modeling role
How does the user use it in a model?

### 3. Implementation role
How does it interact with events, entities, resources, queues, and parser support inside the platform?

That third level is especially important for developers and for anyone studying the architecture of GenESyS.

---

## What to Read Next

Continue with:

- [[Anatomy of a Plugin]]
- [[Plugin System]]
- [[Models and Examples]]