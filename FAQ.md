# FAQ

This page collects common questions and troubleshooting directions for GenESyS.

It is intentionally practical.

---

## What is GenESyS?

GenESyS is a **Generic and Expansible System Simulator**.  
It is better understood as a **simulation platform** than as a single-purpose simulator.

See: [[What is GenESyS?]]

---

## Is GenESyS only for discrete-event simulation?

No.

Discrete-event simulation is central, but the repository and plugin list indicate a broader scope including:
- discrete-event components;
- FSM/EFSM;
- cellular automata;
- differential equations;
- Markov chains;
- SPICE/circuit-related modeling;
- logic-related plugins.

See:
- [[Plugin System]]
- [[Autoloaded Plugins]]
- [[Modeling Domains]]

---

## Where should I start?

If you are a new user:
1. [[Home]]
2. [[What is GenESyS?]]
3. [[Getting Started]]
4. [[Models and Examples]]

If you are a developer:
1. [[Repository Overview]]
2. [[Core Architecture]]
3. [[Model]]
4. [[ModelSimulation]]
5. [[Plugin System]]

---

## Why does the repository look bigger than a typical simulator project?

Because GenESyS is not organized as a minimal fixed simulator.

The repository separates:
- source code;
- models;
- documentation;
- project/build artifacts;
- Docker support;
- plugin auto-loading configuration.

See: [[Repository Overview]]

---

## What is the difference between `Model` and `ModelSimulation`?

### `Model`
Represents the simulation model itself:
- components;
- model data;
- future events list;
- parser access;
- tracing and event support.

### `ModelSimulation`
Represents the execution of the simulation:
- start/pause/step/stop;
- replications;
- simulated time;
- event processing loop.

See:
- [[Model]]
- [[ModelSimulation]]

---

## What is the future events list?

It is the chronologically ordered list of simulation events scheduled to happen in the future.

It is one of the most important runtime structures in discrete-event simulation.

See: [[Events and Future Events]]

---

## What is the difference between a simulation event and a simulator event?

A **simulation event** belongs to the model and is part of the event-driven execution mechanism.

A **simulator event** is a notification used by the software itself, for things like:
- replication start;
- entity creation;
- event processing;
- breakpoint notification.

See:
- [[Events and Future Events]]
- [[OnEventManager]]

---

## Why does GenESyS have a parser?

Because models often require expressions, not just fixed numeric values.

Expressions may be used for:
- times;
- conditions;
- formulas;
- data references;
- plugin-defined functions.

See: [[Parser and Expressions]]

---

## Why does GenESyS use plugins?

Plugins are central to the extensibility of the platform.

They allow GenESyS to:
- add new components;
- support new domains;
- extend the modeling language;
- experiment with architecture and semantics.

See: [[Plugin System]]

---

## How do I understand an unfamiliar plugin?

A good strategy is:

1. identify its conceptual role;
2. see if it is a component or a model-data definition;
3. inspect its metadata;
4. inspect its dispatch behavior;
5. inspect validation and persistence support;
6. test it with a small example model.

See: [[Anatomy of a Plugin]]

---

## A model does not simulate. What should I check first?

Start with these questions:

1. Did the model pass validation/checking?
2. Was the simulation started correctly?
3. Is the future events list being populated?
4. Is the next event being selected as expected?
5. Is simulated time advancing?
6. Is the expected component being dispatched?
7. Are parser expressions valid?
8. Are required plugins loaded?

This order usually helps isolate the problem.

---

## A plugin does not seem to work. What should I inspect?

Check:

1. Is the plugin present in the expected build/load context?
2. Is it listed in `autoloadplugins.txt` if relevant?
3. Does it declare the right metadata?
4. Are its dependencies available?
5. Does it validate its own configuration correctly?
6. Is its dispatch logic actually being reached?

See:
- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Developer Guide]]

---

## How can I debug runtime behavior?

Use:
- tracing;
- event notifications;
- step-by-step simulation;
- breakpoints by time, entity, or component;
- small example models.

See:
- [[Tracing and Breakpoints]]
- [[OnEventManager]]
- [[ModelSimulation]]

---

## Where should I look for example models?

Start with the repository’s `models/` directory.

See: [[Models and Examples]]

---

## I want to contribute. Where do I begin?

Start with:
1. [[Developer Guide]]
2. [[Core Architecture]]
3. [[Plugin System]]
4. [[Anatomy of a Plugin]]

Then pick a very small, concrete task.

---

## What if I want to add a whole new modeling domain?

That is a valid use case for GenESyS, but do not start by changing the kernel immediately.

A better path is:
1. understand the existing plugin architecture;
2. identify reusable abstractions;
3. decide which parts belong in plugins and which truly belong in the kernel;
4. prototype with a minimal domain slice.

See:
- [[Plugin System]]
- [[Modeling Domains]]
- [[Developer Guide]]