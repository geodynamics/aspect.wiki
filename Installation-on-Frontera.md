Author: timo.heister@gmail.com

Frontera is the new machine at TACC. Installation is very similar to Stampede2.

For details see the
[Frontera User Guide](https://portal.tacc.utexas.edu/user-guides/frontera)

Some notes:
- to connect: ``ssh your-tacc-user-id@frontera.tacc.utexas.edu``
- Do not work/compile on the login node, but submit an interactive job: ``idev -m 120``
- currently only $SCRATCH works, not $WORK (edit: this has now been resolved)
- running binaries with MPI does not work (hang) unless you use ``ibrun``, for example``ibrun -n X ./aspect``
- intel 19.0.5 compilers have difficulties with CXX17, https://github.com/dealii/dealii/issues/8755 so we work around it.

Installation steps:
-------------------

modules:
```
module reset
module load cmake intel/19.0.5 impi/19.0.5

echo "module reset;module load cmake intel/19.0.5 impi/19.0.5" >$SCRATCH/enable.sh
```

**1. candi**

```
cd $SCRATCH
git clone https://github.com/dealii/candi.git
cd candi
echo "MKL=ON" >>candi.cfg
echo "MKL_DIR=$MKLROOT/lib/intel64" >>candi.cfg
./candi.sh -j 50 --packages="once:p4est once:trilinos" -p $SCRATCH/libs
echo ". $SCRATCH/libs/configuration/enable.sh" >>$SCRATCH/enable.sh
```

**2. deal.II**

```
. $SCRATCH/libs/configuration/enable.sh
cd $SCRATCH
git clone https://github.com/dealii/dealii.git
mkdir deal-build
cd deal-build
CC=mpicc CXX=mpicxx cmake \
      -D DEAL_II_WITH_MPI=ON \
      -D DEAL_II_CXX_FLAGS="-march=native" \
      -D DEAL_II_WITH_CXX17=OFF \
      -D DEAL_II_WITH_64BIT_INDICES=ON \
      -D DEAL_II_COMPONENT_EXAMPLES=OFF \
      -D CMAKE_INSTALL_PREFIX=`pwd`/install  \
      ../dealii
make -j 50 install
echo "export DEAL_II_DIR=`pwd`/install" >>$SCRATCH/enable.sh
```

**3. ASPECT**

```
. $SCRATCH/enable.sh
git clone https://github.com/geodynamics/aspect.git
mkdir aspect-build
cd aspect-build
cmake ../aspect
make release
make -j 50
```

Running:
--------

```
ibrun -n 32 ./aspect bla.prm
```

Jobs
----

check the queue, submit a job, cancel a job:
```
squeue -u <username>
sbatch <script>
scancel <id>
```