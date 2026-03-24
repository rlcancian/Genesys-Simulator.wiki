# Anatomy of a Plugin

This page explains how a typical GenESyS plugin is structured.

The goal is not to document every plugin in the repository, but to show the **common architectural pattern** that plugin authors and developers should recognize.

A good reference example is a component plugin such as **Create**, because it shows most of the typical pieces:
- metadata;
- instance creation;
- property setup;
- core behavior;
- validation;
- persistence;
- internal attached data.

---

## Why This Page Matters

If you want to:
- understand how built-in components work;
- add a new component;
- extend the platform;
- study the software architecture of GenESyS;

then understanding the anatomy of a plugin is essential.

---

## Typical Responsibilities of a Plugin

A plugin usually needs to provide:

1. **A plugin class**
2. **A way to create new instances**
3. **Plugin metadata**
4. **Its runtime behavior**
5. **Persistence support**
6. **Validation logic**
7. **Optional internal data or statistics**
8. **Dependency declarations**

Not every plugin is identical, but this is a good baseline.

---

## 1. Class Definition

A plugin is usually implemented as a class, often derived from a component-related base class such as a source, sink, or general model component class.

This class is where the plugin’s behavior lives.

Examples of what it may define:
- configuration fields;
- properties;
- runtime methods;
- validation methods;
- persistence methods;
- internal-data setup.

---

## 2. New Instance Support

A plugin usually needs a static factory-like function that allows the platform to create an instance of the plugin.

This is necessary because the plugin system must be able to instantiate the component without hardwiring creation logic into the kernel.

Typical role:
- create a new plugin instance for a specific model;
- optionally assign a name;
- return it as a model-data or component abstraction.

---

## 3. Plugin Metadata

A plugin also needs metadata so the platform can understand what the plugin is.

Metadata typically includes:
- plugin name/type;
- instance creation hooks;
- whether the plugin is a source or sink;
- input/output constraints;
- dependencies;
- help/description text.

This information is usually collected in a `PluginInformation` object or equivalent structure.

Without metadata, the platform would not know how to treat the plugin properly.

---

## 4. Runtime Behavior

The core behavior of the plugin is usually implemented in a dispatch-oriented method, often something like:

- `_onDispatchEvent(...)`

This is where the plugin defines what happens when the relevant event reaches that component.

Examples:
- Create may create and schedule new entities;
- Delay may schedule future completion;
- Seize may try to allocate a resource;
- Release may free capacity and continue waiting flow;
- Dispose may remove an entity.

This is the operational heart of the component.

---

## 5. Property and Parameter Setup

A plugin usually needs configurable properties.

These properties may correspond to:
- time expressions;
- references to model data;
- schedules;
- formulas;
- conditions;
- reporting options.

Property setup is important because it makes the plugin configurable inside the model, rather than a fixed hardcoded behavior.

---

## 6. Validation

A plugin should usually be able to validate itself.

Typical validation concerns include:
- missing references;
- invalid expressions;
- inconsistent configuration;
- unsupported combinations of parameters.

This is important because GenESyS performs model checking before simulation starts.

A plugin that cannot validate itself would weaken the platform’s consistency checking.

---

## 7. Persistence Support

A plugin usually needs to support model saving/loading.

This typically involves methods related to:
- loading fields from persistence records;
- saving fields;
- optionally deciding whether to save default values.

Persistence matters because plugins must survive beyond a single in-memory execution.

---

## 8. Internal and Attached Data

Some plugins create additional internal data automatically.

Examples:
- counters;
- statistics collectors;
- attached data definitions;
- derived internal structures.

This is common when a component needs to collect statistics about its own behavior without forcing the user to create everything manually.

---

## 9. Dependency Declaration

A plugin may depend on other plugins or model-data types.

For example, a Create-like plugin may depend on:
- formula support;
- schedule support;
- entity-type support;
- parser integration.

Declaring dependencies makes the plugin ecosystem more robust and easier to reason about.

---

## Typical Plugin Structure Summary

A useful mental checklist for a plugin is:

- What class implements it?
- How is a new instance created?
- What metadata describes it?
- What happens when it is dispatched?
- What properties does it expose?
- How does it validate itself?
- How does it save/load itself?
- Does it create internal data?
- What dependencies does it have?

If you can answer those questions, you usually understand the plugin.

---

## Why This Architecture Is Good

This plugin structure helps GenESyS remain:

- extensible;
- modular;
- inspectable;
- suitable for teaching;
- suitable for experimentation.

The kernel stays relatively general, while plugin classes encapsulate modeling semantics.

---

## What to Read Next

Continue with:

- [[Plugin System]]
- [[Standard Components]]
- [[Developer Guide]]