
## Authors
Ryan Stoner <rstoner@miami.edu>, Rene Gassmoeller, @gassmoeller

Portions of the text and formatting below were taken directly from the instructions for [Installation on TACC Stampede](Compiling-and-Running-ASPECT-on-TACC-Stampede) written by Sarah Stamps, Jonathan Perry-Houts and Eric Heien and [Installation on TACC Stampede2](Compiling-and-Running-ASPECT-on-TACC-Stampede2) written by John Naliboff, Haoyuan Li, and Juliane Dannberg.

## Overview
Please note that many parts of the documentation have changed from the instructions on the original Stampede and Stampede2. Even if you have set up ASPECT before, please follow all sections of this document to make sure your current setup is installed and configured correctly.

Also note that the instructions below so far refer strictly to installation on the Stampede3 SKX nodes.

## Account 

You first need to obtain an ACCESS account at https://allocations.access-ci.org/. If you need one send an email to: cig-help@geodynamics.org. 

When you have an account created on ACCESS and are assigned resources on Stampede3, a TACC (Texas Advanced Computing Center) account will automatically be created with information sent to the email address associated with your ACCESS account. If you already have a TACC account, additional steps may be needed to link your ACCESS and TACC accounts. Notably, you will also need to setup the TACC two-factor authentication app (TACC Token) on a mobile device if you wish to login into to login into Stampede3 directly via ssh: _ssh tacc_username@stampede3.tacc.utexas.edu_.

## Installation with deal.II

### For deal.II 9.5.2

Many of the packages required by ASPECT (Trilinos, p4est, HDF5, NetCDF) can be activated as modules. However, deal.II is also required. To speed up the installation significantly we will also use a development node, which provides access to 48 cores.

1. After logging into Stampede3, start by going to the "$WORK" directory and making a series of folders:

```
cd $WORK 
mkdir software 
cd software 
```
While the directory structure and folder names above can be modified to include less or more detail, this will require changing the specified PATHS in a number of steps below.

```
idev -p skx-dev -N 1 -n 48 -m 120
```
Respectively, ```N, n and m``` refer to the number of nodes, cores and minutes for the interactive session. Note that your account will be charged based on the length of the session, rather than the requested total number of minutes. If you have access to more than one ACCESS allocation with time on Stampede3, you will need to specify the account number by adding _-A account_number_ to the idev command.

2. Load the required modules and set environment variables.

Add the following lines to the file `.bashrc` in your home directory
```
module load p4est phdf5 trilinos
```
3. Download and configure deal.II in the _work2_ directory

```
git clone --branch dealii-9.5 https://github.com/dealii/dealii.git dealii-9.5.2
cd dealii-9.5.2
```
Run the following to create, configure, and install deal.II (~45 minutes)
```
 mkdir -p installation ; mkdir -p build ; cd build ; \
          cmake \
            -DCMAKE_INSTALL_PREFIX=`pwd`/../installation \
            -DCMAKE_C_COMPILER=mpicc \
            -DCMAKE_CXX_COMPILER=mpicxx \
            -DCMAKE_Fortran_COMPILER=mpif90 \
            -DDEAL_II_WITH_MPI=ON \
            -DDEAL_II_COMPONENT_MESH_CONVERTER=ON \
            -DHDF5_DIR=${TACC_HDF5_DIR} \
            -DTRILINOS_DIR=${TACC_TRILINOS_DIR} \
            -DP4EST_DIR=${TACC_P4EST_DIR} \
            .. ; \
          make -j48 install ; \
          make test
```

If deal.II is installed correctly the tests should pass.

4. Fix include directory MPI version.

The latest intel MPI information isn't correctly included in deal.II. We need to manually edit this information in _config.h_ for ASPECT to compile.

```
cd $WORK/software/dealii-v9.5.2/installation/include/deal.II/base
```
Replace the lines (450-451)
 
```
#  define DEAL_II_MPI_VERSION_MAJOR 
#  define DEAL_II_MPI_VERSION_MINOR 
```
with
```
#  define DEAL_II_MPI_VERSION_MAJOR 3
#  define DEAL_II_MPI_VERSION_MINOR 1
```

5. Download, configure and install ASPECT version (tested with the 2.5 release)

Download:
```
cd $WORK2/software 
git clone https://github.com/geodynamics/aspect.git
cd aspect
```
Switch to the 2.5 release branch:
```
git checkout -b aspect-2.5 origin/aspect-2.5
```

Configure and install ASPECT:
```
mkdir build
cd build
cmake -DDEAL_II_DIR=$WORK/software/dealii-v9.5.2/ ..
make -j48
```
## Submitting jobs via sbatch

Any runs that require more than one node or multi-hour run times will require submitting jobs to a "normal" compute node (i.e., not development) to the Stampede2 job scheduler system (SLURM). This is accomplished by submitting a job script via the `sbatch` command. 

An example job script is posted below, which would be submitted with `sbatch file_name.sh` (e.g., if the file is named `run.sh` then the command is `sbatch run.sh`). Significantly, note the selected partition (i.e., node type) is skx-normal. Given that we compiled on an skx node above via the interactive idev session, ASPECT and all of the dependencies will only be able to run on the skx nodes (skx-normal or skx-dev)!

Note: specifying the partition (node) to submit to as `normal` will submit to a knl compute node, rather than skx regular compute node. The correct partition to select is `skx-normal` (`#SBATCH -p skx-normal`).

```
#!/bin/bash
#SBATCH -J aspmod1
#SBATCH -o log_aspect_model_1
#SBATCH -e %j
#SBATCH -p skx
#SBATCH -t 48:00:00
#SBATCH -N 4
#SBATCH -n 192

# Aspect executable
ASP="$WORK2/software/build/./aspect"

# Run model.  Submit job with "sbatch run.sh"
ibrun $ASP aspect_model_1.prm
```











