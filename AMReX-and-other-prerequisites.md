# 🧰 Prerequisites

To compile and run **GRTeclyn**, you will need the following software and tools:

---

## 🔧 Required Software

- **[Git](https://git-scm.com/)**  
  Used to obtain GRTeclyn and optionally AMReX.

- **[GNU Make](https://www.gnu.org/software/make/)** (version ≥ 3.81)  
  Standard build system used across the codebase.

- **[Python](https://www.python.org/)** (version ≥ 2.7)  
  Used in build and analysis utilities.

- **Unix-like environment** with:
  - `perl`
  - `sed`
  - Standard shell tools  
  These are available by default on most Linux/macOS systems.

- **C++ compiler with C++17 support**  
  GRTeclyn uses modern C++17 features. Supported compilers include:
  - GCC ≥ 8
  - Clang ≥ 6
  - Intel Classic ≥ 19.1.4  
  ⚠️ This is stricter than GRChombo’s C++14 requirement. Older compilers that worked with GRChombo may not work here — but if you have a newer one available, and could build GRChombo, you can likely build GRTeclyn too.

- **Fortran compiler**  
  Used in optional tests and AMReX internals.  
  Examples: `gfortran`, Intel `ifort`, or `flang`.

- **[MPI](https://www.mpi-forum.org/)** (optional but recommended)  
  Required for running in parallel across nodes or cores.  
  Supported implementations: OpenMPI, MPICH, Intel MPI, etc.  
  When compiling, use the MPI C++ wrapper (e.g. `mpicxx`).

---

## 📚 Math and I/O Libraries

- **[HDF5](https://www.hdfgroup.org/solutions/hdf5/)**  
  For saving simulation output in `.hdf5` format.
  - For serial use: install a serial version.
  - For MPI use: install a parallel HDF5 build compatible with your MPI stack.

- **[BLAS](http://www.netlib.org/blas/)** and **[LAPACK](http://www.netlib.org/lapack/)**  
  Required for initial condition solvers and numerical tools.  
  Or use:

- **[Intel MKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html)**  
  Provides optimized BLAS/LAPACK routines.  
  Be sure to link the **serial** version (e.g. `-mkl=sequential`).

---

## 🛠️ Obtaining the AMReX and GRTeclyn codes

First `cd` into a directory you are happy to clone the code into. For simplicity, we shall assume that is your home directory (so adjust any commands below accordingly if not).

The AMReX source code is hosted on [GitHub](https://github.com/AMReX-Codes/amrex). Clone this with a command such as

```bash
git clone https://github.com/AMReX-Codes/amrex.git
```
It will be cloned to the `amrex` directory.

Next, clone the GRTeclyn repository using a command such as
```bash
git clone https://github.com/GRChombo/GRTeclyn.git
```

**Note**
We have assumed that you have cloned both of these repositories to the same directory so that the `amrex` and `GRTeclyn` directories share the same parent directory. If you want to clone AMReX elsewhere, make sure to set the `AMREX_HOME` environment variable appropriately e.g. 
```bash
export AMREX_HOME=/path/to/amrex
```