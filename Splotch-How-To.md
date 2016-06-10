A very short overview on how to install and use SPLOTCH.

INSTALLATION
* Enter the splotch directory and edit the Makefile;
* Customize the Makefile according to your system. Look at the example systems that are already in the file, and adapt one of them to your environment;
* Usually, if you are on a Linux system, you can use directly SYSTYPE="generic", already there. If you uncomment the line  "OMP =-fopenmp", you compile with OpenMP on, and your final executable is already ready to run parallel on a shared memory machine.
* If instead you want to use MPI, uncomment, at the beginning of the Makefile, the line "OPT += -DUSE_MPI". Then you have to specify all the options needed to find the MPI stuff (usually, if you are on a supercomputer, you just need to provide the MPI alias to the C++ compiler, e.g. mpcc or mpicc).
* Similarly if you want to use the CUDA or MIC version, uncomment the related options at the beginning of the Makefile
* Save the Makefile and run the make command.

RUNNING SPLOTCH

In order to run Splotch on your data, you have to give it a proper [[parameter file | Parameter File Description]]. To run:

`./Splotch5-yoursystem splotch_tab_100M.par` (serial or OpenMP)

`mpirun -np N ./Splotch5-yoursystem splotch_tab.par` (MPI) 

N being the number of processors... Instead of mpirun you may have mpiexec, poe, aprun etc, depending on the system)

CUDA VERSION

Currently it works assuming 1 GPU per node. In order to run the MPI+CUDA version with more GPUs per node, each MPI task must be binded to a different GPU in the submission script.
