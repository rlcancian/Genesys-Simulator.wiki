# Getting Started

This page is the best starting point for readers who are new to GenESyS and want a practical path through the current repository and documentation.

> **Important**
>
> The current repository is organized around a root-level CMake workflow.
>
> If you encounter older references to legacy build layouts or older project-folder-centered instructions, prefer the current root build files and current wiki pages.

---

## 1. What You Should Understand First

If you are new to GenESyS, do not start by reading random source files or isolated plugins.

A better starting sequence is:

1. understand what GenESyS is conceptually;
2. understand how to build the current repository;
3. understand how the repository is organized;
4. understand the core architecture;
5. only then go deeper into specific classes, plugins, or interfaces.

---

## 2. Minimal Reading Path

A good minimal path is:

1. [[What is GenESyS?]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Core Architecture]]

That path gives you the essential context needed to interpret the rest of the wiki correctly.

---

## 3. Minimal Operational Path

If your goal is to get the current repository working as quickly as possible, the main operational entry point is [[Build and Run]].

The most useful first command sequence for a general debug build is:

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

This gives you a practical and current starting point without assuming historical build workflows.

---

## 4. Choose Your Perspective

After the initial overview, the next page depends on what you want.

### If you are a user
Read:

- [[GUI and Interaction]]
- [[Models and Examples]]
- [[FAQ]]

### If you are a developer
Read:

- [[Developer Guide]]
- [[Core Architecture]]
- [[Plugin System]]

### If you are interested in execution semantics
Read:

- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]
- [[OnEventManager]]

### If you are interested in modeling breadth
Read:

- [[Modeling Domains]]
- [[Standard Components]]
- [[Simulation Concepts in GenESyS]]

---

## 5. What to Avoid at the Beginning

At the beginning, avoid these common mistakes:

- starting from random plugin files without understanding the platform;
- assuming the GUI is the whole system;
- assuming the repository is still centered on historical project-folder layouts;
- treating older documentation as more authoritative than the current source tree and root build files.

---

## 6. Good First Questions to Ask

A good beginner should quickly answer the following:

- What is GenESyS architecturally?
- How do I build the current repository?
- Where do kernel, parser, plugins, and applications live?
- What role do plugins play?
- What are the main simulation concepts used by the platform?

The pages listed above are designed to answer those questions.

---

## 7. If You Want a Fast but Sound Path

A compact but effective path is:

1. [[What is GenESyS?]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Core Architecture]]
5. [[Models and Examples]]

This is usually enough to start reading code or running examples with the right mental model.

---

## 8. If You Want a Deeper Technical Path

A deeper path is:

1. [[What is GenESyS?]]
2. [[Repository Overview]]
3. [[Build and Run]]
4. [[Core Architecture]]
5. [[Simulation Concepts in GenESyS]]
6. [[Model]]
7. [[ModelSimulation]]
8. [[Plugin System]]

This sequence is especially good for developers and researchers.

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Build and Run]]
2. [[Repository Overview]]
3. [[Core Architecture]]
4. [[Models and Examples]]