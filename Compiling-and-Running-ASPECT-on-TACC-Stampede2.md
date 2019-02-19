## Authors

John Naliboff <jbnaliboff@ucdavis.edu>

Rene Gassmoeller <rene.gassmoeller@mailbox.org>

Portions of the text and formatting below were taken directly from the instructions for [Installation on TACC Stampede](Compiling-and-Running-ASPECT-on-TACC-Stampede) written by Sarah Stamps, Jonathan Perry-Houts and Eric Heien.


## Overview
Setting up ASPECT on TACC Stampede2 is much easier than on previous systems since most of the necessary libraries are already correctly installed and configured. Following all the instructions in this document should allow you to start running ASPECT within 30-60 minutes. For further information on Stampede2 you can also refer to the user guide at https://portal.tacc.utexas.edu/user-guides/stampede2.

Please note that many parts of the documentation have changed from the instructions on the original Stampede. Even if you have set up ASPECT before, please follow all sections of this document to make sure your current setup is installed and configured correctly.

Also note that the instructions below refer strictly to installation on the Stampede2 Skylake nodes (SKX). While one can modify the instructions slightly to build and run ASPECT on the Knights Landing nodes (KNL), at present scaling results have only been completed on the SKX nodes. 

Graphical results of these scaling tests are available through CIG (https://geodynamics.org/cig/dev/xsede-resources/code-scaling/), while the raw results are available on the ASPECT performance statistics github page (https://github.com/gassmoeller/aspect-performance-statistics).

## Account 

You first need to obtain an XSEDE account at http://portal.xsede.org/. If you need one send an email to: cig-help@geodynamics.org.

## Installation with deal.II candi

The most straightforward method to build ASPECT's key dependencies (deal.II, Trilinos, p4est) is via the candi package, which builds and installs these packages on most Linux-based systems.To speed up the installation significantly we will also use a Skylake development node, which provides access to 48 cores.

1. After logging into Stampede2, start by going to the "Work" directory and making a series of folders.

```
cd $WORK 
mkdir software 
cd software 
```
2. Start a session on an interactive Skylake development node

```
idev -p skx-dev -N 1 -n 48 -m 120
```
Respectively, ```N, n and m``` refer to the number of nodes, cores and minutes for the interactive session. Note that your account will be charged based on the length of the session, rather than the requested total number of minutes.

3. Load the required modules and set environment variables.

```
module unload python intel
module load cmake/3.7.1 gcc/7.1.0 impi/17.0.3 mkl/17.0.4 python/2.7.13
export FC="${TACC_IMPI_BIN}"/mpif90
export CC="${TACC_IMPI_BIN}"/mpicc 
export CXX="${TACC_IMPI_BIN}"/mpicxx
```
If you plan on continuously using ASPECT on Stampede2, consider adding the commands above to the `.bashrc` file in your home folder $HOME.

4. Download and configure candi for deal.II version 9.0.0

```
git clone https://github.com/dealii/candi.git
cd candi
```
Next, search for and edit (or add) the specific lines in `candi.cfg` as follows:
```
DEAL_CONFOPTS="-D DEAL_II_FORCE_BUNDLED_THREADS=ON"

PACKAGES="${PACKAGES} once:zlib"

#PACKAGES="${PACKAGES} once:opencascade"
#PACKAGES="${PACKAGES} once:parmetis"

#PACKAGES="${PACKAGES} once:petsc"
#PACKAGES="${PACKAGES} once:slepc"

MKL=ON
MKL_DIR=$MKLROOT/lib/intel64
```
5. Install deal.II 9.0.0 (~ 30 minutes)

```
./candi.sh -j 48 --prefix="$WORK"/software/candi/install/
```

After the installation has finished, put the following line into your `$HOME/.bashrc` file to let ASPECT know where to find the deal.II installation:

```
source $WORK/software/candi-install/configuration/enable.sh
```

Log out and log back in to let the settings take effect (or execute the command in your current shell).

6. Download, configure and install ASPECT version 2.0

Download:
```
cd $WORK/software 
git clone https://github.com/geodynamics/aspect.git
cd aspect
git checkout -b aspect-2.0 origin/aspect-2.0
```
Configure and install:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release .
make -j48
```

