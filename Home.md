# GRTeclyn Wiki: Home

Welcome to the **GRTeclyn** wiki! This is your central resource for documentation, examples, and community guidance as you begin working with our next-generation numerical relativity code built on **AMReX**, designed for GPU acceleration and exascale computing.

---

## 🌟 What is GRTeclyn?

- **GRTeclyn** (formerly **GRAMReX**) is a next-generation open-source code for numerical relativity.
- It **ports GRChombo** from Chombo to **AMReX**, enabling **GPU offload**, better performance, and active framework support ([GRTeclyn GitHub](https://github.com/GRTLCollaboration/GRTeclyn)).
- Designed by the GRTL Collaboration to tackle general relativity in strong-gravity regimes on modern HPC architectures.

---

## 🚀 Why & When to Use GRTeclyn

- You’re simulating **binary black hole inspirals**, the **early Universe**, or other **strong-field GR phenomena** and want **GPU speedups**.
- You want a codebase that is **modular, adaptable**, and built for **exascale-class platforms**.
- Your project demands **in-situ analysis** and tight performance integration with visualization pipelines for large-scale runs.

---

## ✔️ Current Status & Key Features

- ✅ **BinaryBH example** has been partially ported and validated.
- ✅ Supports **CCZ4 evolution**, **boundary conditions**, **checkpoint/restart**, **AMR tagging**, and **diagnostic variables**.
- ⚠️ **Limitations**: Full AMR interpolation, puncture tracking, and gravitational-wave extraction are under development.

---

## 📘 Getting Started

1. **Check prerequisites**:
   - C++17 (GCC ≥ 8 or Clang ≥ 6)
   - Python ≥ 2.7
   - GNU Make ≥ 3.81
   - MPI (optional)
   - AMReX

2. **Clone the repositories**:
   ```bash
   git clone https://github.com/AMReX-Codes/amrex.git
   git clone https://github.com/GRTLCollaboration/GRTeclyn.git
