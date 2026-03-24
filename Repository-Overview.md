# Repository Overview

This page explains how the **GenESyS repository** is organized and how to navigate it.

At the top level, the repository currently exposes the following main directories and files:

- `docker/`
- `documentation/`
- `models/`
- `projects/`
- `source/`
- `temp/`
- `autoloadplugins.txt`

Understanding this structure is one of the fastest ways to understand the project itself.

---

## Top-Level Layout

### `source/`
This is the **main source code directory**.

It contains the implementation of the platform itself, including:
- the simulation kernel;
- core classes such as model and simulation abstractions;
- parser-related interfaces and implementation support;
- plugin and component code;
- internal infrastructure needed by the simulator.

If you want to understand how GenESyS works internally, this is the most important directory.

---

### `models/`
This directory is intended for **simulation models**, examples, and model artifacts.

Typical reasons to explore this directory:
- find example models;
- understand how the platform is used in practice;
- inspect model organization outside the kernel code;
- use existing models as a starting point for experimentation.

If you are new to the platform and want concrete examples, this directory is a good place to visit after the first build.

---

### `projects/`
This directory contains **project-related files** used to work with the codebase in development environments and build workflows.

Typical contents may include:
- IDE project files;
- build organization files;
- environment-specific project artifacts.

This directory is especially relevant if you plan to compile, debug, or maintain the platform rather than only use it.

---

### `documentation/`
This directory contains **documentation artifacts** associated with the project.

It may include:
- technical notes;
- design documentation;
- auxiliary written material;
- architecture-oriented information.

This directory should be seen as complementary to the GitHub Wiki:
- the **repository documentation** is versioned with the source tree;
- the **Wiki** is better suited for navigable knowledge and onboarding.

---

### `docker/`
This directory contains **Docker-related material**.

Its purpose is to support:
- containerized build workflows;
- reproducible development environments;
- possibly easier setup for users or contributors.

If you want to work with GenESyS without fully reproducing a local environment manually, this directory is worth inspecting.

---

### `temp/`
This is a **temporary or auxiliary workspace directory**.

It should not normally be the main focus when trying to understand the architecture of the system, but it may contain:
- intermediate artifacts;
- generated files;
- temporary project outputs;
- local support material.

When reading the codebase for architectural understanding, it is usually better to prioritize `source/`, `models/`, `projects/`, and `documentation/`.

---

### `autoloadplugins.txt`
This is a very important file.

It lists the plugins that are intended to be **auto-loaded** by the platform.  
It is one of the clearest indicators that GenESyS is a **plugin-based extensible simulator**.

By reading this file, you can quickly see that the platform already includes plugins related to several areas, including:

- discrete-event simulation components;
- queue and resource support;
- EFSM/FSM logic;
- cellular automata;
- differential equations;
- Markov chains;
- SPICE/circuit-related modeling;
- digital logic gates and related structures;
- utility and data-oriented components.

This file is central for understanding the scope of the platform.

---

## How to Read the Repository

There are several possible reading orders, depending on your goal.

### If your goal is to use GenESyS
Recommended order:
1. `models/`
2. `projects/`
3. `documentation/`
4. `source/` only as needed

### If your goal is to understand the architecture
Recommended order:
1. `source/`
2. `autoloadplugins.txt`
3. `documentation/`
4. `projects/`
5. `models/`

### If your goal is to extend the platform
Recommended order:
1. `source/`
2. `autoloadplugins.txt`
3. `projects/`
4. `models/`
5. `docker/`

---

## Suggested Internal Reading Path in `source/`

Inside `source/`, a productive reading path is:

1. classes related to the **model**;
2. classes related to **simulation execution**;
3. classes related to **events and future events**;
4. classes related to **event observation and tracing**;
5. parser interfaces and related code;
6. plugin and component implementations;
7. domain-specific extensions.

This order is better than starting with a random component plugin, because it helps you understand the platform’s architecture before diving into specialized behavior.

---

## The Repository as a Reflection of the Architecture

The top-level repository organization already reflects some important design ideas:

### Separation between platform and artifacts
The repository distinguishes:
- platform code (`source/`);
- model artifacts (`models/`);
- development/build artifacts (`projects/`);
- documentation (`documentation/`);
- environment support (`docker/`).

This is a strong sign that GenESyS is not structured as a single monolithic executable with everything mixed together.

### Extensibility is explicit
The presence of `autoloadplugins.txt` makes extensibility visible even at repository level.

### Development is part of the project identity
The presence of `projects/`, `docker/`, and multiple build-related technologies suggests that the repository is meant to support ongoing development and experimentation, not only end-user execution.

---

## What to Read Next

After understanding the repository structure, the next best pages are:

- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[Plugin System]]

If you want a more practical path, go to:

- [[Getting Started]]
- [[Models and Examples]]

---

## Short Summary

The GenESyS repository is organized to separate:

- **core platform code** (`source/`);
- **example or real models** (`models/`);
- **development/build project artifacts** (`projects/`);
- **documentation** (`documentation/`);
- **container support** (`docker/`);
- and **plugin auto-loading configuration** (`autoloadplugins.txt`).

This organization is one of the first signs that GenESyS is a **simulation platform** rather than just a single fixed simulator.