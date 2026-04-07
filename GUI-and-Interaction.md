# GUI and Interaction

This page explains the role and current status of the GUI and user interaction layers in GenESyS.

GenESyS should not be confused with its GUI. The platform is broader than any single interface.

---

## 1. The Architectural Role of the GUI

The GUI is one possible interaction layer over the simulator platform.

Architecturally, that matters because GenESyS separates:

- core simulation infrastructure;
- parser and semantic support;
- plugin-based modeling behavior;
- and user-facing interaction layers.

This separation is one of the reasons the repository is better understood as a platform rather than just as a single application.

For the broader architectural view, see [[Core Architecture]].

---

## 2. Current GUI Location

The current Qt GUI source is located under:

- `source/applications/gui/qt/GenesysQtGUI`

This is the GUI area of the current source tree and should be treated as such in all modern documentation.

---

## 3. Current GUI Build Status

The current repository is built primarily from the root-level CMake workflow.

However, the GUI build has an important nuance:

- the GUI is enabled from the **root CMake build**;
- but the GUI compilation path is still delegated to `qmake`.

That means the GUI is integrated into the modern build flow, but it is not yet a completely pure native CMake Qt build.

For the exact build commands, see [[Build and Run]].

---

## 4. Practical GUI Build

A typical GUI build path is:

```bash
cmake -S . -B build/gui -G Ninja \
  -DGENESYS_BUILD_GUI_APPLICATION=ON \
  -DGENESYS_BUILD_TESTS=OFF

cmake --build build/gui --target genesys_gui
```

This requires a valid Qt environment and `qmake` available in `PATH`.

If `qmake` is missing, GUI configuration will fail.

---

## 5. Why the GUI Matters

The GUI is important because it provides a way to:

- inspect models;
- interact with simulator structures;
- visualize or manipulate model-related objects;
- support property editing and other model-facing workflows;
- help make the platform accessible to end users and developers.

But the GUI is not the source of simulation truth. The source of truth remains the core platform and current repository code.

---

## 6. GUI and Model Interaction

In a platform like GenESyS, the GUI is meaningful only because it is connected to deeper simulator abstractions such as:

- model structures;
- simulation state;
- observability mechanisms;
- tracing and breakpoint workflows;
- plugin-derived capabilities.

So a GUI change should often be read as more than a purely visual change.

Related pages:

- [[Model]]
- [[ModelSimulation]]
- [[OnEventManager]]
- [[Tracing and Breakpoints]]

---

## 7. GUI and Current Documentation

The most common documentation mistake regarding the GUI is to present it as if:

- it were the whole platform;
- it were the only build route;
- or it were still built solely through older historical project layouts.

That is no longer the best current understanding.

The GUI is important, but it is only one application layer in a broader architecture.

---

## 8. GUI and User Types

The GUI is useful in different ways for different readers.

### For users
It provides a more interactive way to work with the simulator.

### For students
It helps connect abstract modeling concepts to visible structures.

### For developers
It exposes integration points between runtime behavior, model structures, and observability flows.

---

## 9. Relationship with Other Pages

This page should be read together with:

- [[Build and Run]] — for the operational build path;
- [[Core Architecture]] — for architectural placement;
- [[Model]] — for model-centered understanding;
- [[Tracing and Breakpoints]] — for execution observability;
- [[Developer Guide]] — for contribution-oriented workflow.

---

## Suggested Next Reading

After this page, the most natural next reading is:

1. [[Build and Run]]
2. [[Model]]
3. [[Tracing and Breakpoints]]
4. [[Developer Guide]]