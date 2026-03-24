# Docker Support

The repository includes a top-level `docker/` directory, which indicates support for container-based workflows.

This page explains why Docker support matters in GenESyS and how to think about it conceptually.

---

## Why Docker Matters Here

Simulation platforms often depend on:
- compiler toolchains;
- build tools;
- project configuration;
- plugin-related runtime expectations;
- environment-specific assumptions.

Docker support helps reduce friction in those areas by offering:
- reproducible environments;
- cleaner onboarding;
- separation from host-machine configuration;
- easier experimentation with controlled setups.

---

## Typical Uses of Docker in GenESyS

The Docker-related material is especially useful for:

### 1. Reproducible builds
Ensuring the platform builds the same way across machines.

### 2. Development setup
Avoiding local environment drift.

### 3. Teaching and onboarding
Helping new users run the software without fully recreating a complex local toolchain.

### 4. Safer experimentation
Trying build or runtime changes without affecting the host environment too much.

---

## Docker Is Not the Only Workflow

It is important to understand that Docker support complements the project; it does not replace all other workflows.

You may still prefer:
- local builds;
- IDE/project-based workflows;
- direct source-level development.

Docker is best seen as one supported path among several.

See also:
- [[Build and Run]]
- [[Repository Projects]]

---

## When Docker Is a Good Choice

Use Docker if:
- local dependency setup is inconvenient;
- you want a reproducible environment;
- you want to isolate the build;
- you want a predictable starting point for development or experimentation.

You may not need Docker if:
- you already have a working local setup;
- you are integrating the project deeply into your own native development workflow.

---

## Things to Keep in Mind

Even with Docker, you still need to understand:

- the repository structure;
- the plugin architecture;
- where models live;
- how project/build artifacts are organized.

Docker can simplify environment management, but it does not replace architectural understanding.

---

## Recommended Companion Pages

If you are using Docker, also read:

- [[Build and Run]]
- [[Repository Overview]]
- [[Plugin System]]
- [[FAQ]]

---

## What to Read Next

Continue with:

- [[Build and Run]]
- [[Repository Projects]]
- [[FAQ]]