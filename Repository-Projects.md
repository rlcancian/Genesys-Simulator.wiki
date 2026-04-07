# Repository Projects

This page explains how to interpret the idea of “projects” in the GenESyS repository **today**, after the migration to a root-centered CMake workflow.

> **Important**
>
> This page should no longer be read as if `projects/` were the primary build entry point for the current repository.
>
> The current repository is built primarily from the root-level:
>
> - `CMakeLists.txt`
> - `CMakePresets.json`

---

## Why This Page Exists

Historically, many long-lived repositories accumulate IDE-oriented and workflow-oriented project structures over time.

GenESyS is such a repository.

That means the word **project** may refer to different things depending on historical context:

- IDE-oriented project artifacts from earlier workflows;
- conceptual project organization for developers;
- or the broader repository organization as a software project.

This page exists to disambiguate those meanings.

---

## 1. The Current Situation

For the current repository, the most important fact is:

**the main build workflow is no longer centered on a `projects/` directory.**

Instead, the repository is now driven from the root by CMake and presets.

So if you want to build, test, or understand the current codebase operationally, you should start from:

- [[Build and Run]]
- [[Repository Overview]]

rather than from any older project directory logic.

---

## 2. Historical Meaning of “Projects”

In older documentation or in older repository states, “projects” may have referred to:

- IDE project files;
- specific build-system support files;
- older organization strategies used to open or build the code;
- experimental or environment-specific organization mechanisms.

Those meanings are not necessarily wrong historically, but they are no longer the best way to interpret the current repository.

---

## 3. Modern Interpretation

Today, the best interpretation of “repository projects” in GenESyS is:

- **the repository as a software project**, organized into coherent subsystems;
- optional front-end applications;
- supporting assets;
- examples;
- and verification infrastructure.

In other words, the useful modern meaning is architectural and workflow-oriented, not merely directory-oriented.

---

## 4. What Should Be Considered Primary Now

When working with the current repository, treat the following as primary:

- the root build files;
- the `source/` tree;
- preset-based build workflows;
- the separation between kernel, parser, plugins, applications, and tests.

This is now more important than older notions of IDE-centric project organization.

---

## 5. What Should Be Considered Legacy or Secondary

Treat the following with caution:

- old references that tell you to start from `projects/`;
- old build instructions that ignore root-level CMake;
- older IDE-only assumptions;
- historical organization notes that no longer match the present source tree.

This does not make the old material useless, but it does make it **secondary** to the current repository reality.

---

## 6. Repository as a Multi-Subsystem Project

The current repository is better understood as a composition of subsystem-level projects:

- **kernel project**
- **parser project**
- **plugin project**
- **application-layer projects**
- **test project**
- **example-model assets**

That is a more accurate and current view than a directory-centered notion of “projects”.

Related pages:

- [[Repository Overview]]
- [[Core Architecture]]
- [[Developer Guide]]

---

## 7. If You Are Opening the Repository in an IDE

If you are using an IDE, the modern recommendation is not “find the old project folder and open that”.

Instead, prefer:

- opening the repository through CMake support in the IDE;
- using the root `CMakeLists.txt`;
- using presets where supported.

This aligns the IDE workflow with the current repository truth.

For operational details, see [[Build and Run]].

---

## 8. If You Are Maintaining Old Documentation

When maintaining older pages or onboarding notes, revise any wording that implies:

- `projects/` is the main build entry point;
- old project files are the authoritative workflow;
- current development should start from a legacy directory organization.

When possible, redirect readers to:

- [[Build and Run]]
- [[Repository Overview]]
- [[Developer Guide]]

---

## 9. Relationship with Other Pages

This page is not the best starting point for newcomers.

It is mainly useful for clarifying the difference between:

- historical repository organization;
- and the current repository workflow.

For a modern structural view, prefer [[Repository Overview]].

For practical build instructions, prefer [[Build and Run]].

For contributor workflow, prefer [[Developer Guide]].

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Repository Overview]]
2. [[Build and Run]]
3. [[Developer Guide]]