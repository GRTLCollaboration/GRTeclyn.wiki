## Capabilities of GRTeclyn

**GRTeclyn** is a modern C++ code for doing numerical relativity simulations. It solves the Einstein equations of general relativity to evolve the metric components (and eventually matter fields) from chosen initial conditions. It is built on [AMReX](https://amrex-codes.github.io/), a powerful framework for massively parallel block-structured adaptive mesh refinement (AMR), and supports both CPU and GPU architectures for high-performance computing.

GRTeclyn is the next-generation version of GRChombo, with a modular and extensible design focused on clarity, maintainability, and performance portability. It is actively under development, and many of the core numerical relativity features from GRChombo are already implemented or underway.

---

## 🚀 Current key features in the public code

### Formulation of the Einstein Equations

* GRTeclyn uses the [CCZ4](https://inspirehep.net/literature/913488) formulation with constraint damping to evolve the Einstein equations. 
* The implementation supports full 3+1D spacetimes with dynamic metrics and gauge evolution.
* The code is written modularly, with clearly separated evolution and diagnostic systems.

### Gauge Choice

* The moving puncture gauge is currently implemented by default, suitable for evolving black hole spacetimes.
* The gauge system is extensible and designed to support alternative slicing and shift conditions.

### Black Hole Spacetimes

* Binary black hole (BBH) simulations are supported using Bowen–York initial data.
* The **BinaryBH** example is fully functional and includes options for spins and boosts.
* Puncture positions are tracked and recorded throughout the simulation.

### Adaptive Mesh Refinement (AMR)

* AMReX handles dynamic block-structured AMR with tagging criteria based on physical fields or custom diagnostics.
* Time sub-cycling and regridding are fully implemented and compatible with multi-level evolution.

### Finite Differencing Scheme

* The code supports 4th-order finite differencing in space and 4th-order Runge-Kutta in time.
* Support for higher-order stencils is planned in future releases.

### Checkpointing and Restart

* Checkpointing is implemented for long evolutions or recovery after interruption.
* Simulations can be resumed from saved checkpoints with consistent memory and time-step restoration.

### Diagnostics

* Standard diagnostic variables (e.g., Hamiltonian and momentum constraints, trace quantities) are implemented and automatically output.
* A diagnostic system allows for easy addition of new variables to be monitored during the run.
* Output is AMReX-native plotfiles viewable in tools like **yt** or **AMReX-based viewers**.

### Parallel Performance and GPU Support

* Designed for MPI-parallel runs using AMReX's distributed mesh management.
* GPU execution is supported using AMReX’s `GPU_LAUNCH` macros (e.g., CUDA/HIP).
* OpenMP is supported for CPU parallelism on shared-memory systems.

---

## 🛠️ Features under development (coming soon)

These features are implemented in working branches or are actively being ported from GRChombo. They may be available at your own risk or pending testing.

* **Gravitational wave extraction** — Weyl scalar Ψ₄ calculations for waveform analysis.
* **Apparent horizon finder** — for locating black hole horizons in dynamical simulations.
* **Initial condition solver** — to solve the Hamiltonian constraint numerically for scalar or vacuum spacetimes.
* **AMR interpolation tools** — to enable conservative variable interpolation and post-processing.
* **ADM mass and momenta diagnostics** — for computing global quantities.
* **Enhanced boundary conditions** — including Sommerfeld and reflective symmetries.
* **In-situ and surface-based analysis tools** — for extracting values at points, on planes, or spheres.
* **Scalar field matter models** — minimally coupled real scalar fields are in progress.
* **Higher-order spatial stencils** — planned support for 6th-order differencing.

---

## 🔮 Forthcoming features

The following features have been developed internally or in GRChombo and are expected to be ported or reimplemented in GRTeclyn. If you're interested in working on one of these, feel free to [[Contact us | Contact-us]] — we may be able to share existing code for inspiration or adaptation.

* **Fixed background metrics** — support for scalar field evolution on Schwarzschild or Kerr backgrounds using analytic metrics.
* **Massive vector (Proca) fields** — a matter class for evolving massive vector fields.
* **Joint Hamiltonian and Momentum constraint solver** — for scalar field plus GR initial data.
* **Cartoon formalism** — support for dimensional reduction using symmetries (e.g., axisymmetry).

---

## Summary Table

| Feature                                   | Status         |
|------------------------------------------|----------------|
| CCZ4 evolution                           | ✅ Ported       |
| Adaptive Mesh Refinement (AMR)           | ✅ Ported       |
| Checkpointing & Restart                  | ✅ Ported       |
| Moving puncture gauge                    | ✅ Ported       |
| BinaryBH example                         | ✅ Ported       |
| Diagnostic variables                     | ✅ Ported       |
| AMReX GPU offload                        | ✅ Ported       |
| MPI parallelism                          | ✅ Ported       |
| Weyl scalar extraction                   | 🔧 In progress  |
| Apparent horizon finder                  | 🔧 In progress  |
| Scalar field matter model                | 🔧 In progress  |
| Initial condition solver                 | 🔧 In progress  |
| ADM quantities                           | 🔧 In progress  |
| Surface-based diagnostics                | 🔧 In progress  |
| 6th-order finite differencing            | 🔮 Planned      |
| Proca field model                        | 🔮 Planned      |
| Cartoon formalism                        | 🔮 Planned      |

---

## Notes for Users

- GRTeclyn is designed as a research tool, not a black box. Users are encouraged to modify and extend it for their physics cases.
- If you're a student or supervisor considering using GRTeclyn, ensure your team has familiarity with numerical relativity, C++ and HPC environments.
- See the [[Getting started | Getting-started]] guide for how to compile and run your first simulation.
