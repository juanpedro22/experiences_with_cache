# Cache, Locality and Determinism on AM243x (Cortex-R5F)

This repository contains the source code used in a set of **practical cache experiments**
executed on real hardware to analyze **memory locality, performance, and temporal determinism**
in an embedded system.

The experiments were developed as part of the article:

> **“The use of cache in embedded processors: performance analysis and impacts on determinism.”**  
> DeepDive Embedded — 2026

---

## 📌 Platform and Environment

- **Board:** TI LP-AM243 (AM243x LaunchPad™)
- **SoC:** AM243x Sitara™ MCU
- **Core:** Arm® Cortex®-R5F (R5FSS0-0)
- **Execution mode:** NoRTOS
- **IDE:** Code Composer Studio™
- **SDK:** MCU+ SDK for AM243x
- **Base example:** `dpl_demo`
- **Timing source:** CPU Cycle Counter (`CycleCounterP`)

All measurements are collected directly on hardware using the R5F cycle counter.

---

## 🧪 Experiments Overview

### Experiment 1 — Spatial Locality (Row-Major vs Column-Major)

This experiment compares two logically identical matrix traversal patterns:

- **Row-major access:** matches C memory layout (stride-1)
- **Column-major access:** large stride, poor spatial locality

Both versions:
- Perform the **same number of operations**
- Access the **same memory locations**
- Differ **only in access order**

The goal is to show how **locality alone** affects cache efficiency and execution time.

---

### Experiment 2 — Cache Disabled

In this experiment, **instruction and data caches are explicitly disabled** using:

```c
CacheP_disable(CacheP_TYPE_ALL);
```
---

### Experiment 3 — Cache State and Temporal Determinism

This experiment evaluates the impact of **cache state** on execution time.

The same code from **Experiment 1** is executed twice with cache enabled:

- **Baseline run:** cache in a clean state  
- **Polluted run:** cache intentionally polluted before execution  

No code or data is modified between runs.

**Observed behavior:**
- Measurable execution time variations occur
- Differences are caused solely by cache state

This demonstrates that cache introduces **temporal variability**, breaking strict determinism even for identical code paths.