# Plugin System

The plugin system is one of the most important architectural features of GenESyS.

It is what makes the platform **expansible**.

Instead of forcing all modeling behavior into a single monolithic kernel, GenESyS allows new functionality to be introduced through plugins. This makes it possible to support multiple modeling styles, new components, and even domain-specific capabilities without redesigning the whole simulator.

---

## Why Plugins Are Central in GenESyS

Plugins are not just optional extras in GenESyS.  
They are part of the project’s identity.

The repository includes an explicit auto-loading list in `autoloadplugins.txt`, which already contains many plugins across different domains, including:

- discrete-event simulation components;
- queue/resource-related functionality;
- FSM/EFSM;
- cellular automata;
- differential equations;
- Markov chains;
- SPICE/circuit-oriented elements;
- logic gates and support structures.

This shows that GenESyS is intended to grow through plugins.

---

## What a Plugin Can Do

A plugin can provide one or more of the following:

- a new model component;
- a new model data definition;
- a new behavior in the process flow;
- a new expression-language function;
- a new modeling abstraction;
- new metadata used by the simulator and interfaces.

This makes plugins a very powerful extension mechanism.

---

## Why This Matters

With plugins, the platform can evolve in several ways:

### 1. New simulation components
Example: Create, Delay, Dispose, Seize, Release.

### 2. New model-data objects
Example: queues, resources, schedules, formulas, variables.

### 3. New modeling domains
Example: cellular automata, logic/FSM, differential equations, circuit modeling.

### 4. New expression semantics
Plugins may extend the parser-supported language.

---

## Static and Dynamic Aspects

The plugin system may be used in more than one mode depending on development/build choices.

Conceptually, the platform supports the idea that:
- plugins may be connected more dynamically;
- some development workflows may compile plugin functionality together with the broader project;
- plugin metadata still matters even when the loading strategy varies.

This is one reason plugin architecture is useful for both development and deployment contexts.

---

## Plugin Metadata

A plugin needs more than just code.

To participate in the platform properly, it typically needs metadata such as:
- plugin type name;
- instance creation support;
- input/output constraints;
- dependencies;
- descriptive information;
- source/sink flags when relevant.

This is important because the simulator and tools need to understand not only how to execute the plugin, but also how to classify and present it.

---

## Dependencies Between Plugins

Some plugins depend on others.

For example, a component may depend on:
- formula support;
- schedule support;
- queue or resource-related infrastructure;
- parser extensions;
- other model-data definitions.

This means the plugin system is not just a flat list of isolated modules.  
It is a dependency-aware extension ecosystem.

---

## Auto-Loaded Plugins

The file `autoloadplugins.txt` gives a direct view of the plugins meant to be auto-loaded.

This makes the extension architecture visible at repository level and helps answer questions like:
- what functionality already exists;
- what domains are already represented;
- how broad the platform scope is.

For a categorized view, see [[Autoloaded Plugins]].

---

## Plugins and the Kernel

Plugins do not replace the kernel.  
Instead, they rely on it.

The kernel provides:
- model representation;
- simulation execution;
- event-driven timing;
- parser access;
- model data support;
- event notifications.

Plugins provide:
- specialized model behavior;
- domain-specific semantics;
- new user-visible building blocks.

This separation is one of the strongest architectural ideas in GenESyS.

---

## Why This Design Is Good

A plugin architecture gives GenESyS several advantages:

- easier extension;
- better separation of concerns;
- cleaner research experimentation;
- support for multiple modeling domains;
- reduced pressure to overcomplicate the kernel.

This is especially valuable in a platform used for education and research.

---

## What to Read Next

Continue with:

- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Anatomy of a Plugin]]
- [[Modeling Domains]]
- [[Developer Guide]]