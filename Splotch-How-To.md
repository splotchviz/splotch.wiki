This is a short guide on the usage of Splotch, from compilation to running with our test dataset, Snap92.

# Compilation

Splotch uses a simple Makefile to simplify the compilation process, for a base compile you can simply use make to build.

```bash
make clean
make
```

There are a number of advanced options such as MPI also included in the makefile to be turned on or off at your use case's discretion.

 - Usually, if you are on a Linux system, you can use directly SYSTYPE="generic", already there. If you uncomment the line "OMP =-fopenmp", you compile with OpenMP on, and your final executable is already ready to run parallel on a shared memory machine.
 - If instead you want to use MPI, uncomment, at the beginning of the Makefile, the line "OPT += -DUSE_MPI". Then you have to specify all the options needed to find the MPI stuff (usually, if you are on a supercomputer, you just need to provide the MPI alias to the C++ compiler, e.g. mpcc or mpicc).
 - Similarly if you want to use the CUDA or MIC version, uncomment the related options at the beginning of the Makefile

# Setup

## Parameter File

The parameter file is a simple way to configure splotch to your specific needs, more details can be found [here](https://github.com/splotchviz/splotch/wiki/Parameter-File-Description)

## Scene File

* I DON'T KNOW HOW A SCENE FILE WORKS

## Data Setup

The dataset must be located in the directory specified in the parameter file.

# Running

`./Splotch5-yoursystem splotch_tab_100M.par` (serial or OpenMP)

`mpirun -np N ./Splotch5-yoursystem splotch_tab.par` (MPI)