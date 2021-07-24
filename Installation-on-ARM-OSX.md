This guide gives detailed instructions on how to install ASPECT and dependencies on the new ARM M1 Mac devices from Apple.

1. Set up system
================

Open a native terminal and type ``clang`` to trigger the installation of the command line tools.

Then install homebrew as detailed on https://brew.sh/

2. Install compiler and MPI
================

``brew install cmake open-mpi gcc``

3. Install deal.II
================

We currently recommend using gcc instead of clang.
```
export OMPI_FC=gfortran-11;export OMPI_CC=gcc-11;export OMPI_CXX=g++-11
git clone https://github.com/dealii/candi
cd candi
./candi.sh -j 8 --packages="hdf5 p4est trilinos dealii"
```

4. Install ASPECT
================

First load deal.II into the environment 
```
. ~/dealii-candi/configuration/enable.sh
```
and then install ASPECT normally.