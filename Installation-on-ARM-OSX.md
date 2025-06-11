This guide gives detailed instructions on how to install ASPECT and dependencies on the new ARM M1 Mac devices from Apple.

## 1. Set up system and install deal.II

Follow the instructions at https://github.com/dealii/dealii/wiki/Apple-ARM-M1-OSX but you only need the following dependencies from candi:
```
echo 'NATIVE_OPTIMIZATIONS=ON' > local.cfg
echo 'PACKAGES="astyle hdf5 netcdf sundials p4est trilinos dealii"' >> local.cfg
echo 'TRILINOS_MAJOR_VERSION=16' >> local.cfg
./candi.sh -j 8
```
so don't worry about other packages.

## 2. Install ASPECT

First load deal.II into the environment 
```
. ~/dealii-candi/configuration/enable.sh
```
and then install ASPECT normally.
