# What is GenESyS?

**GenESyS** is a **Generic and Expansible System Simulator**. It is a platform for **modeling, simulation, experimentation, and extension**, designed to support simulation not only as an end-user activity, but also as a **software architecture and research object**.

In practical terms, GenESyS combines:

- a **simulation kernel**;
- a **model abstraction**;
- an **event-driven execution engine**;
- **model data structures**;
- a **parser for expressions**;
- a **plugin system**;
- and project artifacts for build, examples, and documentation.

---

## Why GenESyS Exists

Many simulators are built mainly as fixed end-user tools. They may be effective for modeling specific kinds of systems, but they are often harder to extend, harder to inspect internally, and less suitable for experimentation with new paradigms or architectural ideas.

GenESyS takes a broader approach.

It was built to allow people to:

- create and run simulation models;
- understand how simulation concepts are implemented in software;
- add new components and modeling capabilities;
- experiment with architectural alternatives;
- use the platform in education, research, and development.

This makes GenESyS useful not only as a simulator, but also as a **simulation laboratory**.

---

## What Makes GenESyS Different

### 1. It is a platform, not only a simulator
GenESyS should be understood as a **simulation platform**.  
It includes a kernel, model management, event management, parsing, plugins, tracing, and project/build infrastructure.

### 2. It is extensible by design
The project uses a plugin-oriented architecture. A large set of plugins is already listed in `autoloadplugins.txt`, including components for:

- discrete-event simulation;
- queues and resources;
- logic/FSM/EFSM;
- differential equations;
- cellular automata;
- Markov chains;
- circuit/SPICE-related modeling;
- utility and data-oriented functionality.

### 3. It supports multiple modeling domains
Even though discrete-event simulation is central, the repository suggests a broader scope that includes other modeling domains and hybrid possibilities.

### 4. It is useful for both use and study
GenESyS can be used to run models, but it can also be studied as a real implementation of concepts such as:

- model;
- replication;
- event;
- future events list;
- entity;
- attribute;
- queue;
- resource;
- parser;
- simulation observers;
- plugins.

---

## The Core Architectural View

At a high level, GenESyS can be understood through a few central ideas.

### The simulator and the model are distinct
The platform is not reduced to “a running model.”  
There is a distinction between the broader simulator environment and the specific model being simulated.

### The model is a central object
The model is one of the most important abstractions in the system. It brings together:

- model components;
- model data;
- future events;
- parsing;
- persistence;
- tracing;
- controls and responses;
- simulation execution support.

### Simulation execution is explicit
Simulation is not hidden in a monolithic loop.  
There is an explicit simulation-execution abstraction responsible for running replications and advancing simulated time.

### Events exist in more than one sense
GenESyS uses events both in the classical **simulation sense** and in the broader **software-observability sense**:
- events in the future events list;
- events used to notify listeners about simulation lifecycle and internal occurrences.

### Plugins are first-class architectural elements
The platform is meant to grow through plugins, not only through direct modification of the kernel.

---

## Typical Uses of GenESyS

GenESyS can be useful in at least four different contexts.

### 1. Teaching simulation
It can be used to teach:
- discrete-event simulation;
- queues and resources;
- event scheduling;
- process-oriented modeling;
- simulation statistics;
- how simulation engines work internally.

### 2. Research in simulation and modeling
It is suitable for:
- experimentation with new modeling abstractions;
- exploration of plugin-based simulation architectures;
- integration of different modeling domains.

### 3. Simulation software development
It can be used as a foundation for:
- new plugins;
- new components;
- new parser extensions;
- new interface layers;
- new model-analysis tools.

### 4. Domain-specific experimentation
Because it is extensible, it can be adapted to support domain-specific efforts in areas such as:
- discrete systems;
- logic-based systems;
- dynamic systems;
- cellular or grid-based models;
- bio-inspired or hybrid modeling.

---

## What You Should Read Next

If you want to **start using** the project:
- [[Getting Started]]

If you want to **understand the repository**:
- [[Repository Overview]]

If you want to **understand the architecture**:
- [[Core Architecture]]

If you want to **understand extensibility**:
- [[Plugin System]]

---

## Short Definition

**GenESyS is a generic, extensible modeling and simulation platform built around a simulation kernel, a model abstraction, an event-driven execution engine, parser support, model data structures, and a plugin architecture.**