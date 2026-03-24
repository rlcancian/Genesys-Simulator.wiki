# Developer Guide

This page is for contributors and developers who want to understand, extend, or maintain GenESyS.

The goal here is not only to explain “how to compile,” but how to **work productively with the codebase**.

---

## Recommended Mindset

Do not approach GenESyS as a single flat codebase.

Instead, approach it as a platform with at least these layers:

1. simulation kernel;
2. model representation;
3. simulation execution;
4. parser and expression infrastructure;
5. model data and components;
6. plugins and domain extensions;
7. observability and tooling hooks.

Keeping these layers in mind makes the code much easier to navigate.

---

## Recommended Reading Order

A productive order for reading the code is:

1. [[Repository Overview]]
2. [[Core Architecture]]
3. [[Model]]
4. [[ModelSimulation]]
5. [[Events and Future Events]]
6. [[OnEventManager]]
7. [[Parser and Expressions]]
8. [[Plugin System]]
9. [[Standard Components]]
10. [[Anatomy of a Plugin]]

This is better than opening a random plugin first.

---

## What to Understand Early

Before trying to add or modify components, you should understand:

- how a model is represented;
- how simulation execution is driven;
- how the future events list is used;
- how components receive dispatched events;
- how entities move through the flow;
- how plugins are declared and instantiated;
- how parser support affects model behavior.

Without this, changes may compile but still be architecturally poor.

---

## Adding a New Plugin

A good workflow for adding a plugin is:

1. choose the conceptual role of the plugin;
2. determine whether it is a component, model-data definition, or both;
3. define its class and inheritance;
4. provide instance-creation support;
5. provide metadata;
6. implement runtime behavior;
7. implement validation;
8. implement persistence support;
9. declare dependencies;
10. test it with a small example model.

For more detail, see [[Anatomy of a Plugin]].

---

## Extending the Parser

If your extension needs new expression-language constructs, you should think carefully before modifying parser-related behavior.

Questions to ask:
- Is the new syntax really necessary?
- Is the extension domain-specific enough to justify parser changes?
- Can it be expressed as a plugin-defined function instead of altering core language structure?

Whenever possible, prefer extensions that fit the existing architectural pattern rather than ad hoc parser hacks.

---

## Working with Components

When modifying or adding components, always think in three layers:

### 1. Simulation concept
What theoretical idea does the component represent?

### 2. User-facing modeling role
How will users think about it in a model?

### 3. Runtime implementation role
How does it interact with:
- events;
- entities;
- queues;
- resources;
- parser support;
- statistics;
- connections?

Good components are clear at all three levels.

---

## Working with Model Data

Not everything should become a component.

Many structures belong more naturally to the model-data layer, such as:
- queues;
- resources;
- variables;
- schedules;
- formulas;
- statistics collectors.

Before creating a new “component,” ask whether the concept is really part of process flow or is better modeled as supporting model data.

---

## Debugging Strategy

A good debugging strategy in GenESyS is to ask:

1. Was the model checked successfully?
2. Was the event inserted in the future events list?
3. Was the expected event selected next?
4. Was simulated time updated as expected?
5. Was the correct component dispatched?
6. Did entity movement happen correctly?
7. Were observers or trace hooks triggered correctly?

This usually helps narrow down errors quickly.

---

## Tracing and Observability

Do not ignore the event-notification infrastructure.

For development and debugging, `OnEventManager` and tracing-related mechanisms are extremely useful because they let you observe:
- simulation lifecycle;
- entity operations;
- event processing;
- breakpoints.

This is one of the strengths of the platform.

---

## Documentation Expectations

If you add important new capabilities, you should update:
- relevant wiki pages;
- plugin documentation;
- examples if possible;
- build notes if needed.

A platform with strong extensibility quickly becomes hard to use if documentation lags behind the code.

---

## General Advice

### Keep kernel code general
Do not push domain-specific logic into the kernel if it belongs naturally in a plugin.

### Prefer explicit architecture over shortcuts
Short-term hacks make a simulation platform much harder to evolve.

### Use examples to validate architectural decisions
A plugin that looks elegant in isolation but is awkward in real models may need redesign.

### Preserve conceptual clarity
A user should be able to relate a plugin or subsystem back to a simulation concept.

---

## What to Read Next

Continue with:

- [[Anatomy of a Plugin]]
- [[Tracing and Breakpoints]]
- [[FAQ]]