# Docker Support

This page explains how to interpret Docker-related support in the current GenESyS repository.

> **Important**
>
> Docker support exists in the repository, but it should not be confused with the primary build workflow.
>
> The primary current build workflow is the root-level CMake workflow described in [[Build and Run]].

---

## Why This Page Matters

A long-lived technical repository may include container-related assets for reasons such as:

- reproducibility;
- environment isolation;
- onboarding convenience;
- experimental workflows;
- or deployment support.

GenESyS includes a `docker/` area, which signals that container-oriented support exists in the repository.

---

## 1. Docker Is Not the Main Entry Point

The most important current fact is:

**Docker is not the main required entry point for understanding or building the repository.**

The main build entry points are still:

- `CMakeLists.txt`
- `CMakePresets.json`

So readers should not start from Docker unless they have a reason to use a containerized workflow.

---

## 2. What Docker Support Is Good For

Docker support is useful when you want:

- stronger environment isolation;
- more reproducible setup conditions;
- a cleaner boundary between host system and simulator dependencies;
- or a more controlled experimentation environment.

---

## 3. Docker and the Current Build

Even in a containerized workflow, the current repository should still be built according to the current root-level build structure.

That means Docker should be thought of as an **execution environment choice**, not as a replacement for the current repository architecture.

---

## 4. Docker and Development

For developers, Docker can be helpful if:

- your host environment is unstable or inconsistent;
- you want to isolate toolchain dependencies;
- you want a reproducible setup for repeated testing.

For general contributor onboarding, however, [[Build and Run]] and [[Developer Guide]] should still be treated as the primary documentation.

---

## 5. Docker and Documentation Risk

A common documentation mistake is to present Docker as if it were:

- the only supported route;
- the main conceptual entry point;
- or a substitute for understanding the repository itself.

That would be misleading.

Docker is a support mechanism, not the core identity of the repository.

---

## Relationship with Other Pages

This page should be read together with:

- [[Build and Run]]
- [[Repository Overview]]
- [[Developer Guide]]

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Build and Run]]
2. [[Repository Overview]]
3. [[Developer Guide]]