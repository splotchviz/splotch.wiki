I very short overview on how to install and use SPLOTCH.

INSTALLATION
* download the tar file and untar it;
* enter the splotch directory and edit the Makefile;
* customize the Makefile according to your system. Look at the example systems that are already in the file, and adapt one of them to your environment;
* Usually, if you are on a Linux system, you can use directly SYSTYPE="generic", already there. If you uncomment the line  "OMP =-fopenmp", you compile with OpenMP on, and your final executable is already ready to run parallel on a shared memory machine.
* If instead you want to use MPI, uncomment, at the beginning of the Makefile, the line "OPT += -DUSE_MPI". Then you have to specify all the options needed to find the MPI stuff (usually, if you are on a supercomputer, you just need to provide the MPI alias to the C++ compiler, e.g. mpcc or mpicc).
* Save the Makefile and run the make command.

RUNNING SPLOTCH

* In order to run Splotch on your data, you have to give it a proper parameter file, like that in attachment. Here you find an example for tabular data. Comments are included for understanding the different parameters... A full user guide would be necessary to understand all the available parameters, supported file formats etc... But it is not there yet. If you need help write me or one of the other developers an e-mail.
* Finally, to run:
> ./Splotch5-yoursystem splotch_tab_100M.par (serial or OpenMP)
> mpirun -np N ./Splotch5-yoursystem splotch_tab.par (MPI, N being the number of processors... Instead of mpirun you may have mpiexec, poe, aprun etc, depending on the system)