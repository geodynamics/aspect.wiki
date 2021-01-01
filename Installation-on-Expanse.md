Author: timo.heister@gmail.com

Installation on SDSC-Expanse. 

For details see the
[Expanse User Guide](https://portal.xsede.org/sdsc-expanse)

Some notes:
- to connect: ``ssh your-tacc-user-id@login.xsede.org`` followed by ``gsissh expanse.sdsc.xsede.org``
- Do not work/compile on the login node, but submit an interactive job:
    ```
    srun --partition=compute  --pty --account=ucd150 --nodes=1 --ntasks-per-node=1 --cpus-per-task=128 \
    --mem=248G -t 02:00:00 --wait=0 --export=ALL /bin/bash
    ```
  Note: You need to set tasks-per-node and cpus-per-task like this for compilation, otherwise you can only compile on a single core.

Filesystems:
------------

- ``/home/<userid>/`` - NFS, not for parallel runs, 100GB
- ``/scratch/<userid>/job_<jobid>/`` - fast, local to the node, will be wiped
- ``/expanse/lustre/projects/<projectnumber>/<userid>/`` - parallel filesystem, good for parallel IO / large files.


Installation steps:
-------------------

1. Pick installation and temp directory:
```
export SCRATCH=/scratch/<userid>/job_<jobid>/
export DEST=/expanse/lustre/projects/<projectnumber>/<userid>/libs-v2
```

2. Create and use enable.sh script
```
mkdir $DEST && cat > $DEST/enable.sh <<- EOM
  module reset
  module load slurm/expanse cpu gcc openmpi openblas cmake
  export CC=mpicc
  export CXX=mpicxx
  export FC=mpif77
EOM

. $DEST/enable.sh
```

3. Install deal.II
```
git clone https://github.com/tjhei/candi/
cd candi
git checkout setup-expanse
./candi.sh -j 64 -p $DEST --platform=deal.II-toolchain/platforms/supported/centos7.platform
echo ". $DEST/configuration/enable.sh" >> $DEST/enable.sh
```

4. ASPECT

```
cd $HOME
. $DEST/enable.sh
git clone https://github.com/geodynamics/aspect.git
cd aspect
mkdir build
cd build
cmake ..
make release
make -j 50
```

5. Running:
--------

```
mpirun -n 32 ./aspect bla.prm
```

Jobs
----

check the queue, submit a job, cancel a job:
```
squeue -u <username>
sbatch <script>
scancel <id>
```