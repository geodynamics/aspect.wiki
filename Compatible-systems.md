##  Compatible systems

This is a list of cluster systems on which ASPECT was installed successfully. It is supposed to serve as a guide for new users, as well as a compatibility list for the developers. This is **not** a list of officially supported systems as we can not guarantee for always changing dependencies and packages on cluster environments. If you encounter problems on a system similar to one of the listed systems, read the instructions, and consider contacting the user with more experience on that type of system.

| System | Architecture | Compiler | MPI | BLAS / LAPACK | Trilinos | P4est | deal.II | Instructions | Scaling | Contact |
| ------------- |-------------| -----|----|----|----|-----|----|----|----| ---- |
| [HLRN](www.hlrn.de) | Cray XC40, x86 | gcc 5.1.0 | cray-mpich 7.2.5 | cray-tpsl 1.5.2 | 11.12.1 | 1.1 | 8.2 + 8.3 | - | - | @gassmoeller
| [Lonestar 5](https://portal.tacc.utexas.edu/user-guides/lonestar5) | Cray XC40, x86 | gcc 5.2.0 | cray-mpich 7.3.0 | cray-tpsl 1.5.2 | 11.12.1 | 1.1 | 8.3 | - | - | @gassmoeller
| [Ada](http://sc.tamu.edu/systems/) | x86 | gcc 4.8.4 | Intel MPI 5.0.3 | Intel MKL 11.2.3 | 11.8.1 | 1.1 | 8.3 | - | - | @gassmoeller
| Gmod2 (GFZ) | x86 | gcc 4.4.7 | Intel MPI 4.0 | Intel MKL | 11.4.1 | 0.3.4.2 | 8.1 + 8.2 | - | - | @gassmoeller
| Neumann (experimental) | IBM BlueGene/Q, PowerPC | gcc 4.8.4 + IBMXL | MPICH 1.5 | IBM ESSL 5.1 | 12.2.1 | 1.1 | 8.3 | get support from IBM :smile: | - | @gassmoeller
