# Borod Research

**Borod Research** is an independent R&D lab and engineering practice founded by [Artem Borodiienko](https://borod.dev), dedicated to mathematical modeling, real-time state estimation, and high-reliability software engineering.

### Mission
Bridging rigorous statistical theory with low-latency systems implementation—exploring how noisy, asynchronous data streams can be modeled, filtered, and inferred reliably under strict computational constraints.

---

### Core Research & Engineering Tracks

* **Sequential Statistics & State Estimation:** Bayesian filtering on manifolds, factor-graph optimization, non-stationary time-series modeling, change-point detection, and distribution-free uncertainty quantification.
* **Deterministic & Low-Latency Systems:** High-performance C++ and Python architectures, binary telemetry stream processing, and reliable real-time execution pipelines.
* **Statistical & Edge Machine Learning:** Lightweight neural architectures, spectral signal processing, and on-device inference designed for real-world latency budgets.

---

### Current Research Agenda & Upcoming Open-Source Releases

The lab's public codebase is currently being structured from internal R&D prototypes and theoretical notes. Over the coming weeks, reference implementations and reproducible benchmarks will be published here across the following workstreams:

| Workstream | Planned Artifact | Target Stack | Stage |
| :--- | :--- | :--- | :--- |
| **01. Theoretical Log** | Mathematical derivations, paper replications, and simulation notebooks ([`research-notes`](https://github.com/Borod-Research/research-notes)) | `LaTeX` `Python` `NumPy/SciPy` | `Active` |
| **02. Sequential Inference** | Zero-allocation e-CUSUM change-point detection (33.8 ns) & adaptive conformal inference ([`seq-change-conformal`](https://github.com/Borod-Research/seq-change-conformal)) | `C++20` `Python` `nanobind` | `Released (v0.2.0)` |
| **03. Geometric Filtering** | Lie group state estimation (SO(3) / SE(3)), Invariant EKF, and robust M-estimators (`manifold-state-est`) | `C++20` `Eigen` | `In Development` |
| **04. Deterministic Streams** | Zero-allocation binary telemetry parsing (MAVLink/UBX) & HMAC verification (`deterministic-telemetry`) | `C++20` `Linux` | `Queued` |
| **05. Edge Signal ML** | Low-latency FFT feature extraction and compact neural audio inference (`edge-spectral-inference`) | `C++` `ONNX` `JS` | `Queued` |

> **Live Interactive Demo:** An interactive browser simulation of a Kalman filter coupled with a two-sided CUSUM detector is available on [borod.dev](https://borod.dev).

---

### Methodology & Openness
Research is grounded in mathematical first principles, analytical rigor, and reproducible benchmarking. While specific applied implementations and collaborative prototypes are developed under NDA, selected theoretical notes, algorithmic benchmarks, and open-source reference implementations are published continuously as part of an ongoing, transparent research log.

---
*Website: [borod.dev](https://borod.dev) · Contact: [artem@borod.dev](mailto:artem@borod.dev)*
