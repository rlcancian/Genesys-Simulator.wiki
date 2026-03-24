
```markdown
# Build and Run

This page explains how to think about **building and running GenESyS**.

Because the repository includes `projects/`, `docker/`, Makefile/QMake-related artifacts, and a plugin-based architecture, the exact workflow may vary depending on your environment and goals.

This page focuses on the build logic and the main options rather than prescribing a single rigid workflow.

---

## 1. Build Strategy Overview

There are three main ways to approach build and execution:

### A. Local development build
Use the source tree and the project/build artifacts available in the repository.

### B. IDE/project-based build
Use the files under `projects/` and the associated environment/tooling.

### C. Containerized build/run
Use the material under `docker/` to work in a controlled environment.

Which path is best depends on whether you want:
- quick usage;
- active development;
- reproducibility;
- easier dependency management.

---

## 2. Before Building

Before trying to build, make sure you understand:

- where the main source code is (`source/`);
- where the project/build artifacts are (`projects/`);
- what plugin loading is expected (`autoloadplugins.txt`);
- whether you want local or containerized execution.

If you have not yet done so, read:

- [[Repository Overview]]
- [[Plugin System]]

---

## 3. Local Build

A local build is usually the best choice if you want to:

- inspect and modify the code;
- debug the platform;
- experiment with plugins;
- integrate the build with your own development workflow.

A typical local workflow is:

1. clone the repository;
2. inspect `projects/` for the available project/build entry points;
3. inspect `source/` and plugin-related dependencies;
4. build with the toolchain expected by the corresponding project files.

Because repositories like this may evolve over time, it is usually better to rely on the project files present in `projects/` rather than assuming a single build command blindly.

---

## 4. Project-Based Build

The presence of `projects/` indicates that the repository includes project definitions intended for development workflows.

This is usually the best path if you want:
- IDE integration;
- project-level organization;
- a more structured development experience.

Typical uses of `projects/` include:
- opening the project in the relevant IDE;
- using environment-specific build configuration;
- debugging through the project tooling rather than manually.

See also: [[Repository Projects]]

---

## 5. Docker-Based Build and Run

The `docker/` directory exists to support container-oriented workflows.

This is especially useful when:
- local dependency setup is inconvenient;
- you want more reproducible builds;
- you want to isolate the environment from your host system.

Typical Docker-oriented goals include:
- building the platform in a controlled environment;
- testing reproducible workflows;
- reducing host configuration complexity.

See also: [[Docker Support]]

---

## 6. Build Concerns Specific to GenESyS

When building GenESyS, keep these platform-specific concerns in mind.

### Plugin availability
Because the platform is plugin-oriented, successful compilation alone may not be enough.  
You also need the relevant plugins to be available and discoverable in the expected way.

### Parser-related support
Expression handling is part of the platform.  
If parser-related parts are missing or misconfigured, runtime behavior may fail even if compilation succeeds.

### Project/build consistency
Because the repository separates source, projects, models, documentation, and Docker support, make sure you are using a workflow that aligns with the project files and plugin expectations.

---

## 7. Running the Platform

After building, the next questions are usually:

- where is the executable output;
- how are plugins discovered;
- where are example models stored;
- how is the first model loaded.

The answers may vary depending on the selected build path, but a good generic follow-up sequence is:

1. inspect the generated binaries or execution targets;
2. check plugin availability;
3. inspect `models/` for example models;
4. run a small example;
5. use the wiki pages on examples and components to interpret what you see.

See:
- [[Models and Examples]]
- [[Standard Components]]
- [[FAQ]]

---

## 8. Good First Runtime Checks

After your first successful build, verify the following:

- does the executable or GUI start;
- are expected plugins available;
- can you load an example model;
- does a simple model simulate;
- are events being processed correctly;
- are outputs/statistics visible.

These checks help distinguish build problems from runtime/plugin/configuration problems.

---

## 9. Common Problems

### The code compiles, but a model does not run
Likely causes:
- plugin issue;
- parser/configuration issue;
- model validation failure.

### The executable starts, but expected components are missing
Likely causes:
- plugins not loaded;
- build path mismatch;
- runtime plugin discovery problem.

### Build works in one environment but not another
Likely causes:
- project/toolchain mismatch;
- missing dependencies;
- environment assumptions not reproduced.

For practical diagnosis, see: [[FAQ]]

---

## 10. Recommended Next Pages

After this page, go to:

- [[Repository Projects]]
- [[Docker Support]]
- [[Models and Examples]]
- [[FAQ]]