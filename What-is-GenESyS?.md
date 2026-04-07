# What is GenESyS?

GenESyS (**Ge**neric and E**xp**ansible **S**ystem Simulator) is a C++-based simulation platform designed as an extensible software architecture for modeling and simulation.

It should not be understood merely as a fixed end-user simulator with a closed catalog of blocks. Instead, it is better understood as a platform organized around:

- a reusable **simulation kernel**;
- a **parser and expression** layer;
- a **plugin-oriented extensibility model**;
- optional **application layers** such as terminal, GUI, and web front ends;
- and **automated tests**.

---

## Why GenESyS Exists

The design of GenESyS is valuable because many simulation environments become difficult to extend, difficult to study, or tightly coupled to a single interface.

GenESyS takes a different path.

It separates:

- simulation execution concerns;
- model representation concerns;
- extensibility concerns;
- interaction concerns;
- and verification concerns.

This makes it useful not only for users, but also for developers, students, and researchers.

---

## What Makes GenESyS Different

### 1. It is platform-oriented

GenESyS is not just a simulator application. It is a platform that can host different modeling styles and different application layers.

### 2. It is plugin-oriented

Plugins are not incidental in GenESyS. They are one of the main architectural mechanisms by which modeling behavior and domain-specific capabilities are added.

### 3. It supports multiple modeling domains

GenESyS is intended to support a broad set of modeling families, including discrete-event simulation, state-machine-oriented modeling, cellular automata, differential equations, stochastic structures, circuit-oriented modeling, and hybrid combinations.

### 4. It is educational and architectural

The repository is useful not only for running models, but also for understanding how a simulation platform can be engineered.

---

## How to Think About GenESyS

A productive way to think about GenESyS is as the combination of:

- **core execution infrastructure**
- **model semantics**
- **extensible components**
- **user-facing interaction layers**
- **verification and observability**

This viewpoint makes the repository much easier to understand than a purely file-by-file reading strategy.

---

## Who This Platform Is For

GenESyS is relevant to at least four audiences:

### Users
People who want to run or inspect models.

### Developers
People who want to modify the simulator, improve the platform, or add capabilities.

### Students
People who want to understand simulation software architecture and modeling concepts.

### Researchers
People who want a platform suitable for experimentation, multi-domain modeling, and architectural study.

---

## GenESyS as a Multi-Paradigm Simulator

One of the defining strengths of GenESyS is that it is not tied to a single modeling style.

It is better understood as a **multi-paradigm simulation platform**, capable of supporting different modeling families through a shared kernel plus plugin-based extensibility.

To explore this perspective further, read [[Modeling Domains]] and [[Simulation Concepts in GenESyS]].

---

## GenESyS as a Software Project

From a software-engineering perspective, the current repository should be read as a modular project with clear subsystem boundaries:

- kernel
- parser
- plugins
- applications
- tests
- examples

For the current structural view, see [[Repository Overview]].

For the current build workflow, see [[Build and Run]].

---

## What This Page Does Not Try to Do

This page is conceptual. It does not try to provide:

- the full build matrix;
- detailed class-by-class documentation;
- GUI operational details;
- plugin implementation details;
- or example-by-example walkthroughs.

Those are covered by other pages in the wiki.

---

## Relationship with Other Pages

After understanding what GenESyS is in broad terms, the most natural next questions are:

- How do I build it?
- How is the repository organized?
- What is the architecture?
- What are the main modeling concepts?

Those questions are answered by:

- [[Getting Started]]
- [[Build and Run]]
- [[Repository Overview]]
- [[Core Architecture]]
- [[Simulation Concepts in GenESyS]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Getting Started]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Simulation Concepts in GenESyS]]