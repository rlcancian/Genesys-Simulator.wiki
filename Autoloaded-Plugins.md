# Autoloaded Plugins

GenESyS includes an explicit list of plugins intended to be auto-loaded, stored in:

- `autoloadplugins.txt`

This file is one of the clearest sources for understanding the current functional scope of the platform.

It shows that GenESyS is not limited to a small set of discrete-event components.  
Instead, it already includes plugins from several areas.

---

## Why This File Matters

`autoloadplugins.txt` is useful because it helps answer questions such as:

- what is available out of the box;
- which modeling domains are already present in the repository;
- how broad the plugin ecosystem is;
- which components are central enough to be auto-loaded.

For anyone trying to understand GenESyS quickly, this file is worth reading early.

---

## Major Plugin Categories

A useful way to understand the autoloaded plugins is by grouping them conceptually.

---

## 1. Discrete-Event Simulation Components

These are the most immediately recognizable process-oriented simulation components.

Examples include:

- `create.so`
- `dispose.so`
- `delay.so`
- `process.so`
- `seize.so`
- `release.so`
- `queue.so`
- `resource.so`
- `record.so`
- `decide.so`
- `assign.so`
- `batch.so`
- `separate.so`
- `hold.so`
- `signal.so`
- `route.so`
- `station.so`
- `enter.so`
- `leave.so`
- `store.so`
- `unstore.so`
- `start.so`
- `stop.so`

These plugins strongly indicate that discrete-event simulation is a central use case of the platform.

---

## 2. Data and Utility Plugins

These support model-data and utility functions.

Examples include:

- `variable.so`
- `formula.so`
- `file.so`
- `write.so`
- `set.so`
- `label.so`
- `search.so`

These plugins support richer model construction and runtime behavior.

---

## 3. Queueing and Resource-Related Plugins

Some plugins are directly tied to queueing and service-system logic.

Examples include:

- `queue.so`
- `resource.so`
- `schedule.so`
- `storage.so`
- `buffer.so`

These are especially important in discrete-event simulation models involving waiting lines, service capacity, and scheduling.

---

## 4. Logic / FSM / EFSM Plugins

The auto-loaded list also includes plugins related to finite-state and logical modeling.

Examples include:

- `efsm.so`
- `efsmData.so`
- `fsm_state.so`
- `fsm_transition.so`
- `fsm_modalmodel.so`
- `defaultmodalmodel.so`

This indicates that GenESyS supports more than classic DES-style blocks.

---

## 5. Cellular Automata Plugins

The list includes:

- `cellularautomata.so`

This is a strong sign that the platform can support grid/cellular local-interaction models in addition to event-driven process models.

---

## 6. Differential Equations and Numerical/Dynamic Plugins

Examples include:

- `diffequations.so`
- `lsode.so`
- `octave.so`

This suggests support or intended support for continuous/dynamic-system-related capabilities.

---

## 7. Markov and Stochastic-Structure Plugins

The list includes:

- `markovchain.so`

This points to support for stochastic-structure modeling beyond standard event scheduling.

---

## 8. Circuit / SPICE / Electronic Modeling Plugins

A large group of plugins is related to circuit-like or SPICE-like modeling.

Examples include:

- `spicecircuit.so`
- `spicenode.so`
- `spicerunner.so`
- `resistor.so`
- `capacitor.so`
- `diode.so`
- `pmos.so`
- `nmos.so`
- `vsource.so`
- `vpulse.so`
- `vsine.so`

This is particularly important because it shows the platform reaching into domains beyond traditional queue/service-system simulation.

---

## 9. Digital Logic Gate Plugins

Examples include:

- `not.so`
- `nor.so`
- `or.so`
- `and.so`
- `nand.so`
- `xor.so`
- `xnor.so`

These plugins indicate that logic-oriented and digital-system-related abstractions are part of the plugin ecosystem.

---

## What This Tells Us About GenESyS

The set of auto-loaded plugins reveals that GenESyS is:

- not just a fixed discrete-event simulator;
- not limited to queueing and service systems;
- designed to accommodate multiple modeling paradigms;
- a strong candidate for experimentation with hybrid and multi-domain architectures.

This is one of the strongest pieces of evidence that the platform is truly “generic and expansible.”

---

## Suggested Next Steps for Readers

If you want to understand the plugin architecture, continue with:

- [[Plugin System]]
- [[Anatomy of a Plugin]]
- [[Standard Components]]

If you want to understand the broader implications of this variety, continue with:

- [[Modeling Domains]]