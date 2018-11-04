## Authors

John Naliboff <jbnaliboff@ucdavis.edu>, Axel Rosén and Björn Heyn.

## Overview
Setting up and running ASPECT on Abel is quite straightforward as a precompiled version of both ASPECT and deal.II v9.0.0 can be loaded as a module. For further information on Abel please refer to the [Abel information page](https://www.uio.no/english/services/it/research/hpc/abel/).

Graphical results of ASPECT scaling tests run on Able are available through the [CIG code scaling page](https://geodynamics.org/cig/dev/xsede-resources/code-scaling/), while the raw results are available on the [ASPECT performance statistics repository](https://github.com/gassmoeller/aspect-performance-statistics).

## Account 

You first need to obtain an an account on Abel, which is available to researchers in Norway through Notur or through the university of Oslo. For more information, see Abel's [Getting Access page](https://www.uio.no/english/services/it/research/hpc/abel/help/access/). 

## Running with precompiled ASPECT (2.1.0-pre)

A precompiled version of ASPECT is available through the ASPECT module, which can be loaded through the command:
`module load aspect/2.0.1`. Notably, this module should also be loaded in the job script used to submit ASPECT runs. See the [Abel Job Scripts page](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/job-scripts.html) for more information.

As shown below, loading the ASPECT module also loads supporting modules and sets environment variables pointing to the ASPECT binary and deal.II installation directory.

```
-bash-4.1$ module load aspect/2.0.1
-bash-4.1$ 
-bash-4.1$ module list
Currently Loaded Modulefiles:
  1) gcc/5.2.0            2) openmpi.gnu/1.10.2   3) aspect/2.0.1
-bash-4.1$ 
-bash-4.1$ which aspect
/cluster/software/VERSIONS/aspect/2.0.1/bin/aspect
-bash-4.1$ 
-bash-4.1$ echo $DEAL_II_DIR
/cluster/software/VERSIONS/aspect/2.0.1/dealii/deal.II-v9.0.1
-bash-4.1$ 
```

## Installation with precompiled deal.II (v9.0.0)

If you would like to compile your own version of ASPECT using the precompiled version of deal.II v9.0.0, simply load the ASPECT module as shown above and use the following variable when configuring ASPECT:

`-DDEAL_II_DIR=$DEAL_II_DIR`

To speedup installation of ASPECT, one can start an [interactive compute node session on Abel](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/interactive-logins.html) and use up to 16 processors when building ASPECT with the make command (e.g., `make -j16`)
