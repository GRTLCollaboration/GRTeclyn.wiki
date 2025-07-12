Unlike in the predecessor code GRChombo, you don't have to separately build AMReX and GRTeclyn. Building an examples in GRTeclyn will compile the relevant parts of AMReX too.

But you should have checked that you have the set up described in [[AMReX and other prerequisites | AMReX and other prerequisites]] before trying to compile an example.

### Building the BinaryBH example

> **Warning** 
> See [this
> page](https://amrex-codes.github.io/amrex/docs_html/BuildingAMReX.html#gcc-on-macos)
> if you want to build on macOS using Homebrew GCC.

If you are on a cluster make sure you have loaded modules which provide you with
the software listed under [prerequisites](#prerequisites) (e.g. you might need a
compiler newer than the default).

Now, navigate to the BinaryBH example directory
```bash
cd ~/GRTeclyn/Examples/BinaryBH
```

The default build options are set in
[Make.defaults](Tools/GNUMake/Make.defaults). They are very
similar to Chombo's, and, like Chombo, can be overriden on the command line.
If want to consistently override these, it is best to create a `Make.local-pre`
file at
```
amrex/Tools/GNUMake/Make.local-pre
```
which sets the build configuration variables as you wish. You might want to
change some of the following: 

* Set `USE_OMP = TRUE` to use OpenMP or `USE_CUDA = TRUE` to use CUDA GPU
  offload support.
* If you don't want to use the GNU compiler `g++` , change `COMP = gnu` to 
  `COMP = intel-llvm` (for the Intel LLVM-based C++ compiler `icpx`) or 
  `COMP = llvm` (for LLVM `clang++`).
* If you don't have an MPI implementation available, set `USE_MPI = FALSE`.

For more detailed build configuration information, consult the [AMReX
documentation](https://amrex-codes.github.io/amrex/docs_html/BuildingAMReX.html)

Now start building AMReX and the BinaryBH example. For example, to build with 4
processes, do
```bash
make -j 4
```
A new `tmp_build_dir` directory will be created to store the compiled object and
auxiliary files. Assuming all is well, you should have an executable in the
current directory of the form `main<config>.ex` e.g. `main3d.gnu.MPI.OMP.ex`.

If you want to clean the current build configuration you can do
```bash
make cleanconfig
```
Note that this is similar to `make clean` for GRChombo examples.

If you want to clean all build configuration, you can do
```bash
make clean
```
Note that this is similar to `make realclean` for GRChombo examples.

To speed up subsequent compilations, you can install
[Ccache](https://ccache.dev/) and then add
```
USE_CCACHE = TRUE
```
to your `Make.local-pre` configuration file.

## Running the code

You can run the example as for GRChombo by passing the parameter file as the
first argument. For example, for launching with MPI, you might do something like

```bash
mpiexec -n 4 ./main3d.gnu.MPI.OMP.ex ./<params_file>.txt
```