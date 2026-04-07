# OnEventManager

`OnEventManager` should be understood as part of the observability and notification architecture of GenESyS.

It is important because complex simulation platforms benefit greatly from having structured ways to react to significant events in the simulator lifecycle.

---

## Why OnEventManager Matters

A simulator should not only execute. It should also be observable.

Observability matters for:

- debugging;
- GUI synchronization;
- tracing;
- teaching;
- runtime inspection;
- and integration with other subsystems.

`OnEventManager` is one of the clearest architectural signs that GenESyS was designed with observability in mind.

---

## What Kind of Events Matter Here

The events relevant to `OnEventManager` are not simply the same thing as the future-event list of an event-driven simulation.

Instead, this manager should be understood as part of the **software-level notification layer** of the platform.

That means it is concerned with meaningful simulator or model lifecycle transitions such as:

- simulation start or end;
- replication transitions;
- model-related milestones;
- runtime progression notifications;
- or other significant platform-level state changes.

---

## OnEventManager vs Event-Driven Simulation Events

This distinction is important.

### Event-driven simulation events
These belong to the semantic execution of the model itself.

### OnEventManager notifications
These belong to the software architecture that allows the platform to observe and react to meaningful execution or model events.

That distinction makes the architecture cleaner.

Related page:

- [[Events and Future Events]]

---

## Why This Is Architecturally Useful

A notification manager improves the platform because it enables separation between:

- core execution;
- observation of execution;
- UI reaction;
- debugging support;
- and tracing behavior.

Without such a layer, these concerns tend to become entangled in fragile ways.

---

## OnEventManager and GUI Synchronization

A GUI often needs to know when important things have happened in the simulator.

That does not mean the GUI should own execution logic.

Instead, a notification layer allows the GUI to respond while the core remains focused on simulation semantics.

Related page:

- [[GUI and Interaction]]

---

## OnEventManager and Tracing

Tracing becomes much cleaner when there is a structured place through which meaningful events can be observed or announced.

Related page:

- [[Tracing and Breakpoints]]

---

## OnEventManager and ModelSimulation

`ModelSimulation` is responsible for execution progression, while `OnEventManager` is one of the layers that makes that progression visible and reactable.

That relationship is one of the reasons both pages should be read together.

Related page:

- [[ModelSimulation]]

---

## OnEventManager and Architecture

Architecturally, `OnEventManager` is a sign of maturity in the platform design.

It shows that GenESyS is not only concerned with “getting the simulation to run”, but also with:

- making the execution understandable;
- making the runtime observable;
- and making the platform maintainable.

---

## Relationship with Other Pages

This page should be read together with:

- [[ModelSimulation]]
- [[Events and Future Events]]
- [[Tracing and Breakpoints]]
- [[GUI and Interaction]]
- [[Core Architecture]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Tracing and Breakpoints]]
2. [[Events and Future Events]]
3. [[ModelSimulation]]
4. [[GUI and Interaction]]