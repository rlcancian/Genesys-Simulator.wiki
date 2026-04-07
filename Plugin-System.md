# Plugin System

This page explains the role of the plugin system in the current GenESyS architecture.

Plugins are not an afterthought in GenESyS. They are one of the central architectural mechanisms through which the simulator becomes extensible and multi-domain.

---

## 1. Why the Plugin System Matters

Without a plugin system, a simulator tends to be limited to whatever capabilities were compiled directly into a fixed core.

GenESyS takes a different approach.

Its architecture separates:

- reusable core execution infrastructure;
- expression and parser support;
- extensible modeling behavior;
- application layers.

The plugin system is what allows the platform to acquire modeling breadth without turning the kernel into a monolithic accumulation of domain-specific logic.

---

## 2. Current Repository Placement

The current plugin source code is organized under:

- `source/plugins`

This is the main source area for plugin-related code in the current repository.

From the build perspective, the root CMake workflow includes the plugin area as one of the main subsystems of the repository.

For the structural context, see [[Repository Overview]].

---

## 3. Current Build View of Plugins

The current build graph treats plugins as a dedicated subsystem.

At a high level, the current plugin build includes at least:

- plugin data-related build pieces;
- plugin component-related build pieces;
- aggregate plugin libraries used by the rest of the platform.

This reflects the fact that plugins are not merely examples. They are part of the platform architecture.

For build details, see [[Build and Run]].

---

## 4. What the Plugin System Enables

The plugin system enables GenESyS to support:

- standard simulation components;
- model-data constructs;
- domain-specific extensions;
- multiple modeling families;
- architectural experimentation.

This is one of the main reasons GenESyS should be understood as a platform rather than a narrowly scoped simulator.

---

## 5. Plugins and the Kernel

Plugins should not be understood as completely independent of the kernel.

Instead, they operate in relation to:

- core simulation semantics;
- model structures;
- events and time progression;
- parser support;
- execution and observability contracts.

That means plugin design is meaningful only when read together with the core architecture.

Related pages:

- [[Core Architecture]]
- [[Model]]
- [[ModelSimulation]]
- [[Parser and Expressions]]

---

## 6. Plugins and Modeling Breadth

One of the clearest signs of the breadth of the plugin system is the set of plugin families associated with the repository, including areas such as:

- discrete-event and process-oriented components;
- queues, resources, and routing;
- FSM / EFSM / modal-model structures;
- cellular automata;
- differential equations;
- stochastic / Markov-related structures;
- SPICE / circuit-related elements;
- digital logic elements;
- hybrid combinations.

Related page:

- [[Modeling Domains]]

---

## 7. Plugins and Standard Components

Not all plugins are equally specialized.

Some of them correspond to the standard, commonly used modeling building blocks of the platform. Others exist to support more specialized domains or experiments.

This distinction matters for readers who want to move from general platform understanding toward concrete modeling practice.

Related pages:

- [[Standard Components]]
- [[Autoloaded Plugins]]
- [[Models and Examples]]

---

## 8. Plugins and Developer Workflow

If you are implementing or changing plugins, you should think about:

- which architectural layer the logic belongs to;
- how the plugin relates to model semantics;
- whether the behavior belongs in the core or in an extension;
- whether the plugin is domain-specific or generally reusable.

For contribution-oriented guidance, see [[Developer Guide]].

For implementation structure, see [[Anatomy of a Plugin]].

---

## 9. Relationship with Other Pages

This page gives the architectural overview of the plugin system.

For more specific reading, continue with:

- [[Anatomy of a Plugin]]
- [[Autoloaded Plugins]]
- [[Standard Components]]
- [[Modeling Domains]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Anatomy of a Plugin]]
2. [[Autoloaded Plugins]]
3. [[Standard Components]]
4. [[Modeling Domains]]