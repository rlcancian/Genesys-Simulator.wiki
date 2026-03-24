# Home

Welcome to the **GenESyS Wiki**.

**GenESyS** stands for **Generic and Expansible System Simulator**. It is a **modeling and simulation platform** built to support not only simulation use, but also **research, experimentation, extension, and software development** around simulation engines, model components, parsers, and domain-specific plugins.

This wiki is intended for:

- **users** who want to build and run models;
- **students** learning simulation concepts through a real platform;
- **researchers** exploring new modeling paradigms and architectures;
- **developers** who want to understand or extend the codebase.

---

## What GenESyS Is

GenESyS is not just a single-purpose simulator. It is organized as a platform with:

- a **simulation kernel**;
- a **model abstraction**;
- an **event-driven execution engine**;
- a **plugin system** for extensibility;
- a **parser infrastructure** for expressions;
- **model data** such as queues, resources, variables, and statistics;
- support for different **modeling domains**.

The repository structure already reflects that broader scope, with top-level directories such as:

- `source/`
- `models/`
- `projects/`
- `documentation/`
- `docker/`
- `temp/`

and the plugin autoload list in:

- `autoloadplugins.txt`

---

## Main Ideas Behind the Platform

The core ideas behind GenESyS are:

1. **Genericity**  
   The platform is meant to support more than one modeling style or domain.

2. **Extensibility**  
   New behaviors and model elements can be introduced through plugins.

3. **Architecture-oriented design**  
   Core simulation responsibilities are separated from modeling components, parser logic, event observation, and interfaces.

4. **Research and educational value**  
   GenESyS can be used both as a practical simulator and as a platform for studying how simulation engines are implemented.

---

## What You Will Find in This Wiki

This wiki is organized to help you move from a general understanding of the project to detailed technical knowledge.

### Start here
- [[What is GenESyS?]]
- [[Getting Started]]
- [[Repository Overview]]

### Understand the architecture
- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]
- [[Parser and Expressions]]

### Understand extensibility
- [[Plugin System]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Anatomy of a Plugin]]

### Explore usage and development
- [[Models and Examples]]
- [[Developer Guide]]
- [[Tracing and Breakpoints]]
- [[FAQ]]

---

## Recommended Reading Paths

### If you are a new user
Start with:
1. [[What is GenESyS?]]
2. [[Getting Started]]
3. [[Models and Examples]]

### If you are a developer
Start with:
1. [[Repository Overview]]
2. [[Core Architecture]]
3. [[Model]]
4. [[ModelSimulation]]
5. [[Plugin System]]

### If you are a researcher
Start with:
1. [[What is GenESyS?]]
2. [[Core Architecture]]
3. [[Plugin System]]
4. [[Modeling Domains]]

---

## Quick Summary

GenESyS is a **kernel-centered, plugin-based modeling and simulation platform**.  
If you want to **use** it, this wiki will help you build and run models.  
If you want to **extend** it, this wiki will help you understand how the platform is organized.

Continue with: [[What is GenESyS?]]