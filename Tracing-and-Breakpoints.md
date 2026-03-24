# Tracing and Breakpoints

GenESyS includes infrastructure for observing simulation execution beyond just final numerical results.

This is important because simulation platforms are often used for:
- debugging;
- teaching;
- architecture exploration;
- behavior inspection;
- validating that the model is behaving as intended.

Tracing and breakpoints help make the runtime behavior of the model visible.

---

## Why Tracing Matters

A simulation can be numerically “finished” and still be wrong.

For example:
- an entity may go to the wrong component;
- an event may be scheduled at the wrong time;
- a queue may grow unexpectedly;
- a resource may never be released;
- a parser expression may evaluate to an unintended value.

Tracing allows you to inspect what actually happened during execution.

---

## What Breakpoints Are Useful For

Breakpoints are useful when you do not want the simulation to run blindly until the end.

Instead, you want to stop or inspect execution when:
- simulated time reaches a certain point;
- a given entity becomes involved;
- a specific component is activated;
- an unexpected runtime condition occurs.

This is especially useful in:
- debugging;
- teaching;
- step-by-step exploration of the simulation engine.

---

## Types of Breakpoints in GenESyS

GenESyS conceptually supports breakpoint-like control based on:

- **time**
- **entity**
- **component**

This is a strong sign that the platform values inspectability and execution control.

---

## Tracing vs Final Statistics

It is important not to confuse tracing with statistics.

### Tracing
Tells you **what happened** during execution.

### Statistics
Tell you **how much happened**, often in aggregate form.

Both are useful, but they serve different purposes.

You often need tracing first in order to trust the final statistics.

---

## Relationship with Simulation Events

Tracing and breakpoints are closely related to the platform’s event-notification infrastructure.

A good conceptual picture is:

- the simulation engine processes model events;
- the platform emits notifications about relevant runtime occurrences;
- tracing and debugging tools listen to those notifications;
- breakpoints may interrupt or pause execution when certain conditions are met.

This makes tracing a layer *around* execution, not a replacement for it.

---

## Typical Uses

### Educational use
Pause execution and inspect:
- current simulated time;
- current event;
- current entity;
- queue contents;
- resource states.

### Debugging use
Inspect whether:
- the right component was dispatched;
- the right event was scheduled;
- the entity moved correctly;
- the parser returned the expected value.

### Tooling use
Use runtime notifications to update:
- a GUI;
- logs;
- timeline views;
- entity-inspection panels.

---

## Good Tracing Questions

When debugging a model, useful questions include:

- What is the current event?
- Why is this event next in the future events list?
- What component is processing it?
- What entity is involved?
- Did this operation schedule new events?
- Did simulated time advance correctly?
- Did a resource change state as expected?
- Did the entity leave the queue at the correct moment?

A good trace should help answer these questions.

---

## Why This Feature Is Architecturally Important

Tracing and breakpoint support are not just convenience features.

They matter because they:
- support understanding of the engine;
- help validate plugin behavior;
- reduce debugging friction;
- make the platform better for research and teaching.

Platforms intended for experimentation benefit enormously from strong observability.

---

## What to Read Next

Continue with:

- [[OnEventManager]]
- [[ModelSimulation]]
- [[Developer Guide]]
- [[FAQ]]