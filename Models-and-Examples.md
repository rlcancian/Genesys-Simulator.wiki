# Models and Examples

The `models/` directory is where GenESyS becomes concrete.

If the kernel and plugin system explain how the platform works, the models directory shows how the platform is actually used.

This page explains how to think about models and examples in the repository.

---

## Why Models Matter

A simulation platform is only fully understandable when you see:
- what kinds of models it can represent;
- how components are combined in practice;
- how examples map to concepts such as entities, resources, queues, delays, and events.

The `models/` directory is therefore not just a collection of artifacts.  
It is also a learning resource.

---

## What You Should Look For in Example Models

When reading example models, try to identify:

### 1. The modeling domain
Is the example about:
- discrete-event simulation?
- logic/FSM?
- cellular automata?
- a dynamic/continuous model?
- a domain-specific extension?

### 2. The main flow
Which components form the process flow?

### 3. The supporting model data
Which queues, resources, variables, schedules, or formulas are involved?

### 4. The expected outputs
What responses or statistics should the model produce?

### 5. The architectural implications
Which parts of the kernel and plugin system are involved in making this model possible?

---

## Good Ways to Use the Example Models

### As a user
Use them as templates to create your own models.

### As a student
Use them to connect theory with practice.

### As a developer
Use them to understand how components behave in actual model structures.

### As a researcher
Use them as starting points for architectural or domain-specific experimentation.

---

## Suggested Reading Strategy for Example Models

A good strategy is to move from simple to complex.

### Start with minimal models
Look for models that demonstrate:
- entity creation;
- delay;
- seize/release;
- queue/resource usage;
- entity disposal.

These are ideal for understanding basic discrete-event behavior.

### Then explore specialized examples
After that, look for examples involving:
- branching and decisions;
- schedules;
- statistics;
- FSM/EFSM;
- cellular automata;
- circuit-related plugins;
- multi-domain or more advanced structures.

---

## What to Extract from Each Example

When studying a model, try to write down:

- what enters the model;
- what moves through the model;
- where time is consumed;
- where waiting happens;
- where resources are used;
- which plugins are central;
- what outputs are meaningful.

This makes examples much more useful than simply opening them and running them.

---

## Recommended Documentation Pattern for Example Pages

If you later document individual example models in the wiki, a good template is:

### Example title
### Purpose
### Modeling domain
### Main components used
### Main model data used
### What to observe
### Expected output or interpretation
### Possible extensions

This makes examples useful to both users and developers.

---

## Relationship with Other Wiki Pages

The examples should always be read together with:

- [[Standard Components]]
- [[Simulation Concepts in GenESyS]]
- [[Plugin System]]

A good example is where:
- the simulation concept becomes visible;
- the plugin becomes understandable;
- the architecture becomes practical.

---

## What to Read Next

Continue with:

- [[Standard Components]]
- [[Simulation Concepts in GenESyS]]
- [[Getting Started]]