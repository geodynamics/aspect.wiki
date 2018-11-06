## Authors

John Naliboff <jbnaliboff@ucdavis.edu>, Axel Rosén and Björn Heyn.

## Overview
Setting up and running ASPECT on Abel is quite straightforward as a precompiled version of both ASPECT and deal.II v9.0.1 can be loaded as a module. For further information on Abel please refer to the [Abel information page](https://www.uio.no/english/services/it/research/hpc/abel/).

Graphical results of ASPECT scaling tests run on Able are available through the [CIG code scaling page](https://geodynamics.org/cig/dev/xsede-resources/code-scaling/), while the raw results are available on the [ASPECT performance statistics repository](https://github.com/gassmoeller/aspect-performance-statistics).

## Account 

You first need to obtain an an account on Abel, which is available to researchers in Norway through Notur or through the university of Oslo. For more information, see Abel's [Getting Access page](https://www.uio.no/english/services/it/research/hpc/abel/help/access/). 

## Running with precompiled ASPECT (2.1.0-pre)

A precompiled version of ASPECT is available through the ASPECT module, which can be loaded through the command:
`module load aspect/2.0.1`. Notably, this module should also be loaded in the job script used to submit ASPECT runs. See the [Abel Job Scripts page](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/job-scripts.html) for more information.

For the module, ASPECT is compiled in 'Release' mode. If you want to test a new plugin, consider installing your own version of ASPECT in 'Debug' mode in your home directory to test your runs before using the module. Instructions on how to do that are given further down.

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

## Installation with precompiled deal.II (v9.0.1)

If you would like to compile your own version of ASPECT, you can use one of the precompiled versions of deal.II v9.0.1. There are two different installations of deal.II v9.0.1 available on Abel as described below. 

To speed up installation of ASPECT, one can start an [interactive compute node session on Abel](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/interactive-logins.html) and use up to 16 processors when building ASPECT with the 'make' command (e.g., `make -j16`)

### 'Release' version for optimized runtime

One is compiled in the optimized 'Release' mode, which has improved performance with respect to run time, but does not include various flags used for debugging. Due to the lack of descriptive error messages, finding mistakes in the code becomes difficult.

The 'Release' version is available under `/cluster/software/VERSIONS/aspect/2.0.1/dealii/deal.II-v9.0.1/` and is the one used in the precompiled ASPECT module. To use it, either load the ASPECT module shown above and use the following variable when configuring ASPECT:

`-DDEAL_II_DIR=$DEAL_II_DIR`

or set the path to deal.II directly during the configuration:

`-DDEAL_II_DIR=/cluster/software/VERSIONS/aspect/2.0.1/dealii/deal.II-v9.0.1/`

### 'Debug' version for testing new plugins

The other installation is compiled in 'Debug' mode and runs slower, but is able to capture most mistakes one usually makes when writing a program. It performs extensive checks for various types of errors and prints out descriptive error messages. Thus, if you want to test for example a new plugin, the 'Debug' version is to be preferred. Once you know that your code works as expected, you can recompile ASPECT with the optimized version of deal.II to improve its performance.

It is available under `/cluster/software/VERSIONS/aspect/2.0.1/dealii-debugrelese/deal.II-v9.0.1/` (which in fact also contains the optimized version of deal.II). To use it, configure ASPECT with:

`-DDEAL_II_DIR=/cluster/software/VERSIONS/aspect/2.0.1/dealii-debugrelese/deal.II-v9.0.1/`
