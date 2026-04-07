# Repository Projects

This page clarifies how the word **project** should be interpreted in the GenESyS repository **today**.

> **Important**
>
> This is **not** the best first page for newcomers.
>
> If you want the current structure or current build flow, prefer:
>
> - [[Repository Overview]]
> - [[Build and Run]]

---

## Why This Page Exists

GenESyS is a long-lived technical repository.

In long-lived repositories, words such as **project** often accumulate multiple meanings over time:

- older IDE-oriented project structures;
- historical build organization;
- conceptual subprojects inside the codebase;
- or the repository as a whole software project.

This page exists to prevent confusion between those meanings.

---

## 1. The Most Important Current Fact

For the current repository, the main build workflow is **not** centered on a `projects/` directory.

The repository is now built primarily from the root-level:

- `CMakeLists.txt`
- `CMakePresets.json`

So if your goal is to build, test, or understand the current codebase operationally, start with [[Build and Run]], not with historical notions of project folders.

---

## 2. Historical Meaning of “Projects”

In earlier documentation or earlier repository states, “projects” may have referred to:

- IDE project files;
- build-support artifacts;
- older environment-specific organization;
- older opening/building workflows.

Those meanings may still matter historically, but they no longer define the current repository workflow.

---

## 3. Modern Interpretation

Today, the most useful interpretation of “repository projects” in GenESyS is architectural rather than directory-centric.

That means reading the repository as a composition of subsystem-level concerns:

- kernel;
- parser;
- plugins;
- application layers;
- tests;
- models and examples.

This interpretation matches the current repository much better than a legacy IDE-project-centered view.

---

## 4. What Should Be Treated as Primary

For the current repository, treat these as primary:

- the root build files;
- the `source/` tree;
- the separation between kernel, parser, plugins, applications, and tests;
- the preset-based build workflow.

For these topics, the primary pages are:

- [[Build and Run]]
- [[Repository Overview]]
- [[Core Architecture]]

---

## 5. What Should Be Treated as Secondary

Treat the following as secondary or historical:

- older instructions that begin in `projects/`;
- older IDE-only build assumptions;
- old wording that presents repository “projects” as the main operational truth.

This material may still be historically informative, but it should not guide current onboarding.

---

## 6. When This Page Is Useful

This page is useful mainly in these situations:

- when older documentation mentions project folders and you need disambiguation;
- when onboarding someone who has seen historical repository layouts;
- when revising wiki text that still uses the word “project” ambiguously.

It is not intended as the main entry point for new users or new developers.

---

## 7. Relationship with Other Pages

For a current structural view, prefer [[Repository Overview]].

For the practical current workflow, prefer [[Build and Run]].

For contributor workflow, prefer [[Developer Guide]].

For the broader architecture, prefer [[Core Architecture]].

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Repository Overview]]
2. [[Build and Run]]
3. [[Developer Guide]]
4. [[Core Architecture]]