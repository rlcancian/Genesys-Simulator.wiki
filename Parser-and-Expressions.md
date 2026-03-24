# Parser and Expressions

GenESyS includes explicit support for **parsing and evaluating expressions**.

This matters because simulation models often need more than fixed numeric parameters.  
A model may need to evaluate expressions involving:

- constants;
- variables;
- attributes;
- mathematical functions;
- probability distributions;
- references to queues, resources, or other model elements;
- plugin-defined functions.

Because of this, parsing is not a secondary feature. It is part of the modeling infrastructure.

---

## Why Expressions Matter

A realistic simulation model often requires expressions such as:

- interarrival time formulas;
- service-time expressions;
- routing conditions;
- statistical references;
- queue- and resource-related queries;
- control logic.

If the platform could only accept fixed numeric literals, the modeling language would be too limited.

The parser gives the platform expressive power.

---

## The Role of `Parser_if`

GenESyS uses a parser abstraction rather than hardwiring one fixed parsing mechanism everywhere.

The `Parser_if` interface indicates that the platform expects a parser capable of:

- evaluating expressions;
- reporting parsing success or failure;
- providing error messages;
- integrating with a sampler;
- exposing parser-related functionality through a common interface.

This is an architectural sign that parsing is treated as a service of the platform, not as a random utility function.

---

## Parsing and Simulation

Expression parsing is deeply connected to simulation execution.

Examples:
- a Create component may evaluate an interarrival-time expression;
- a Delay component may evaluate a service-time expression;
- a routing condition may depend on an expression involving variables or attributes;
- a plugin may introduce new functions that become part of the expression language.

This means the parser participates directly in the semantics of the model.

---

## Parser and Sampling

The parser is not isolated from stochastic behavior.

Because simulation expressions may involve distributions and random sampling, the parser is linked to a sampling interface.

This is especially important in simulation, where expressions often combine:
- deterministic arithmetic;
- model state;
- random-variable generation.

That combination makes the parser a key part of the execution environment.

---

## Expression Language Extensibility

One of the most interesting aspects of GenESyS is that the expression language is not necessarily fixed forever.

The platform design allows parser-recognized constructs to be extended, especially through plugins.

This means plugins may contribute:
- new functions;
- new symbolic references;
- new semantics associated with domain-specific model elements.

That makes the parser part of the extensibility story of the platform.

---

## Why This Is Important Architecturally

Treating parsing as a platform-level service has several advantages:

### 1. Separation of concerns
Components do not need to implement their own ad hoc expression logic.

### 2. Consistency
Expressions are interpreted in a common framework.

### 3. Extensibility
The language can grow with the platform.

### 4. Better modeling expressiveness
Users can define richer model behavior.

---

## Typical Things the Parser Supports

Depending on the active language configuration and installed plugins, expressions may involve:

- numbers;
- arithmetic operators;
- logical relations;
- mathematical functions;
- trigonometric functions;
- probability-related functions;
- kernel-defined functions;
- plugin-defined functions;
- references to attributes and model data.

---

## Why Developers Should Care

If you are extending the platform, the parser matters because:

- many components depend on expression evaluation;
- new model domains may require new parser-recognized functions;
- parser failures can affect model validation and runtime behavior;
- parser integration is a key part of a plugin-rich architecture.

---

## What to Read Next

Continue with:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Model]]
- [[Simulation Concepts in GenESyS]]