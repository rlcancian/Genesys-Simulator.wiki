# Getting Started

This page is for readers who want a **practical and current onboarding path** into GenESyS.

It is intentionally narrower than [[Home]].  
`Home` is the navigation hub.  
`Getting Started` is the first guided path.

> **Important**
>
> The current repository is organized around a root-level CMake workflow.
>
> If you encounter older references to legacy build layouts or project-folder-centered instructions, prefer the current root build files and current wiki pages.

---

## 1. What You Should Do First

If you are new to GenESyS, do not start by reading isolated source files or arbitrary plugins.

A better first sequence is:

1. understand what GenESyS is conceptually;
2. build the current repository in a standard way;
3. understand the repository structure;
4. understand the core architecture;
5. only then go deeper into plugins, GUI, or internal classes.

That sequence will save time and reduce confusion.

---

## 2. The Minimal Reading Path

For a sound first pass, read these pages in order:

1. [[What is GenESyS?]]
2. [[Build and Run]]
3. [[Repository Overview]]
4. [[Core Architecture]]

This is the smallest sequence that usually gives a correct mental model of the platform.

---

## 3. The Minimal Operational Path

If your first goal is simply to get the repository working in its current form, go directly to [[Build and Run]].

The standard general-purpose debug workflow is:

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

This is the current operational baseline.

---

## 4. Choose the Right Next Branch

After the first four pages, the right next step depends on your goal.

### If you want to run and inspect models
Continue with:

- [[GUI and Interaction]]
- [[Models and Examples]]
- [[FAQ]]

### If you want to understand simulator execution
Continue with:

- [[Simulation Concepts in GenESyS]]
- [[Model]]
- [[ModelSimulation]]
- [[Events and Future Events]]

### If you want to extend the platform
Continue with:

- [[Developer Guide]]
- [[Plugin System]]
- [[Anatomy of a Plugin]]

### If you want the broad domain perspective
Continue with:

- [[Modeling Domains]]
- [[Standard Components]]
- [[Autoloaded Plugins]]

---

## 5. Common Beginner Mistakes

The most common beginner mistakes are:

- starting from random plugin files without architectural context;
- assuming the GUI is the whole system;
- assuming the repository is still centered on older project layouts;
- treating historical documentation as more authoritative than the current root build files and source tree.

This page exists largely to prevent those mistakes.

---

## 6. A Good First-Day Plan

A good first-day onboarding path is:

1. read [[What is GenESyS?]];
2. read [[Build and Run]];
3. build the repository with the standard debug workflow;
4. read [[Repository Overview]];
5. read [[Core Architecture]];
6. then branch according to your interest.

This gives both conceptual and operational footing.

---

## 7. A Good First Technical Goal

A good first technical goal is not “understand everything”.

A better first goal is:

- understand the build;
- understand the repository structure;
- understand the kernel / parser / plugin / application split;
- identify your reading branch.

That is enough to begin productively.

---

## 8. Suggested Next Reading by Reader Type

### New user
- [[Build and Run]]
- [[GUI and Interaction]]
- [[Models and Examples]]

### New developer
- [[Repository Overview]]
- [[Core Architecture]]
- [[Developer Guide]]

### New researcher
- [[Simulation Concepts in GenESyS]]
- [[Modeling Domains]]
- [[Plugin System]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Build and Run]]
2. [[Repository Overview]]
3. [[Core Architecture]]
4. [[GUI and Interaction]]