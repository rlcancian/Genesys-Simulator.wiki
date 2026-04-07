# Autoloaded Plugins

This page explains how to interpret the autoloaded plugin landscape in the current GenESyS repository.

One of the most revealing files in the repository is:

- `autoloadplugins.txt`

That file gives a practical view of the plugin ecosystem associated with the platform.

---

## 1. Why This Page Matters

A plugin-oriented simulator is often understood most quickly by looking at the set of extensions it is prepared to recognize or load.

In GenESyS, the autoloaded plugin list is useful because it reveals:

- the breadth of modeling capabilities;
- the architectural role of plugins;
- the fact that GenESyS is multi-domain rather than narrowly specialized.

---

## 2. What the List Tells Us

The autoloaded plugin list includes families associated with:

- process-oriented and discrete-event modeling;
- queueing and service-system modeling;
- control and modal-state structures;
- differential equations and numerical support;
- Markov and stochastic structures;
- cellular automata;
- circuit / SPICE / electronic modeling;
- digital logic;
- and other specialized behaviors.

This is a strong signal that GenESyS is intended to host multiple modeling paradigms.

---

## 3. Standard Discrete-Event / Process-Flow Plugins

The list includes many names associated with standard process-oriented modeling flows, such as constructs related to:

- create
- delay
- dispose
- process
- queue
- resource
- seize
- release
- route
- station
- storage
- variable
- record
- decide
- assign
- batch
- separate
- hold
- signal

These are especially relevant to readers who want to understand the standard modeling vocabulary of the simulator.

Related page:

- [[Standard Components]]

---

## 4. State-Oriented and Control-Oriented Plugins

The autoloaded list also contains plugin names associated with:

- EFSM
- FSM
- modal models
- default modal behavior

This indicates that GenESyS is not restricted to only classical process-flow simulation.

Related pages:

- [[Modeling Domains]]
- [[Simulation Concepts in GenESyS]]

---

## 5. Numerical / Differential / Dynamic Plugins

The plugin list includes names associated with:

- differential equations
- LSODE
- formulas
- schedules
- Octave integration

This suggests the platform is designed to accommodate dynamic and numerical modeling beyond purely event-driven structures.

---

## 6. Stochastic / Analytical Plugins

The presence of entries such as Markov-related plugins indicates support for stochastic structural modeling beyond the narrowest interpretation of process-flow simulation.

---

## 7. Cellular Automata

The autoloaded list includes cellular automata support, further confirming the multi-paradigm character of the platform.

---

## 8. Circuit / SPICE / Electronic Plugins

The plugin list includes names associated with:

- SPICE circuit structure;
- SPICE nodes and runners;
- resistors, capacitors, diodes;
- PMOS / NMOS;
- sources and waveform generators;
- digital logic gates.

This is one of the clearest signs that GenESyS extends into circuit and electronic-system-oriented modeling.

---

## 9. Why This Breadth Is Important

The breadth of the autoloaded list matters because it shows that GenESyS is not just a simulator for one narrow use case.

Instead, it is an extensible platform that can host different modeling families over a shared core.

That has implications for:

- teaching;
- research;
- extensibility;
- and architectural study.

---

## 10. How to Use This Page

This page is best used as a **catalog-reading guide**, not as a replacement for plugin-specific or domain-specific documentation.

If you are reading the plugin list, try to classify each name into one of these questions:

- Is this a standard component?
- Is this domain-specific?
- Is this execution-oriented, data-oriented, or support-oriented?
- Which modeling family does it belong to?

---

## 11. Relationship with Other Pages

This page should be read together with:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Standard Components]]
- [[Modeling Domains]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Standard Components]]
2. [[Modeling Domains]]
3. [[Plugin System]]
4. [[Models and Examples]]