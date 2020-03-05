## Authors 

Iris van Zelst (<i.vanzelst@leeds.ac.uk>)

## Overview 

ARC (Advanced Research Computing) provides computing resources to researches at the University of Leeds, United Kingdom. There are several systems to choose from as the clusters only have a short life span of 4/5 years. Currently, you can use ARC3 and ARC4, with ARC4 being the newest cluster with the largest remaining lifetime, i.e., we can keep using it for the longest. Therefore, the installation procedures described here are specific for ARC4, but presumably installation on ARC3 would work very similarly. 

## Account 

You can request an account by filling in the HPC application form: <https://arc.leeds.ac.uk/apply/getting-an-account/>. You need your university username and password to apply. 

## Installing libraries and aspect from scratch 

Since aspect and particularly the libraries on which aspect depends are too large for your home directory (maximum 10 Gb), you need to install aspect and its libraries on the `/nobackup` folder. From your home folder, go to the `/nobackup` folder by typing:

```
cd /nobackup
```

and create your own folder

```
mkdir <USERNAME>
```

In this folder, you can now do whatever you want. Since I wanted to keep my source code files and actual runs separate, I also made a "home" and "work" folder within this `<USERNAME>` folder. 

Since this `/nobackup` folder has no backup (the clue is in the name) and deletes files after 90 days, it is a bit of a problem to install your source code here. The recommended work around by IT is to manually touch the entire directory whenever you get an e-mail warning about your files expiring. You can do this from your home directory by typing the following:

```
find /nobackup/<USERNAME>/ -exec touch -h {} \;
find /nobackup/<USERNAME>/ -exec touch {} \;
```

However, in my opinion, this is still a risky way of storing your source code files. What if you are on holiday and forget to touch the files in time? Therefore, I recommend setting up a cronjob (ask me for details; bad practice to share publicly since the IT people did not mention this option).

Now, check if you are in the correct folder: 

```
pwd 
/nobackup/<USERNAME>/home
```

We will use candi to install all the necessary libraries. Make a dedicated libraries folder in which we can do the installation

```
mkdir libraries 
```

and go into this folder 

```
cd libraries 
pwd
/nobackup/<USERNAME>/home/libraries
```

Download candi by running 

```
git clone https://github.com/dealii/candi
```

Load the necessary modules: 

```
module add openmpi/3.1.4
module add mkl/2019.0
module add intel/19.0.4
```

To set the correct environment variables for openmpi, type the following: 

```
export CC=mpicc; export CXX=mpicxx; export FC=mpif90; export FF=mpif77
```

We now need to change the configuration of candi to make it aware that we are using mkl. Go into the candi folder and open the configuration file `candi.cfg`. Modify lines 90 and 91 from 

(old)
```
MKL=OFF
# MKL_DIR=
```

to

(new; this is what it should be)
```
MKL=ON
MKL_DIR=${MKLROOT}/lib/intel64
```

Check you are in the correct folder 

```
pwd
/nobackup/<USERNAME>/home/libraries/candi
```

and execute candi by running 

```
./candi.sh -p -j<N> /nobackup/<USERNAME>/home/libraries/
```

You can substitute N by the number of cores you want to use for compiling and installing these libraries. From experience: use more than one, because it takes ages otherwise. 

When the installation of dealii is complete, you can add the newly installed packages to your environment configuration by adding the following line to your `~/.bashrc` file: 

```
source /nobackup/<USERNAME>/home/libraries/configuration/enable.sh
```

At this point, you can test your installation of dealii, if you want, by running the example in `/nobackup/<USERNAME>/home/libraries/deal.II-v9.1.1/examples/step-32` In this folder type `cmake . && make` to compile the code. Then run dealii with `mpirun -n 2 ./step-32`. If you get output, you're good! You could also check some of the vtu files to see if the output is reasonable (i.e., not NaN). You don't have to run it for the entirety of the example (that would take a long time and doesn't add anything). 

Okay, so now we finally get to the point: installing aspect! First, you need to download aspect or your fork of the aspect code (recommended if you want to develop or contribute to the development of the aspect code in any way). Go to your home folder on `/nobackup`. To download the development version of aspect directly, you can type

```
git clone https://github.com/geodynamics/aspect.git 
```

Go into the newly created aspect folder and open the file `CMakeLists.txt`. Change line 123 and 124 from 

(old) 
```
SET(WORLD_BUILDER_SOURCE_DIR "" CACHE PATH "Provide an external World Builder directory to be compiled with ASPECT. \
    If the path is not not provided or the World Builder is not found in the provided location, the version in the contrib folder is is used.")
```

to 

(new; this is what it should be)
```
SET(WORLD_BUILDER_SOURCE_DIR "" CACHE PATH "Provide an external World Builder directory to be compiled with ASPECT. If the path is not not provided or the World Builder is not found in the provided location, the version in the contrib folder is is used.")
```

We have to remove this linebreak, because the version of cmake on ARC doesn't like this type of linebreak. 

Now make a new build directory in which we will build the aspect executable:

```
mkdir build; cd build 
```

To configure aspect, simply type 

```
cmake ..
```

You can now compile aspect into an executable by typing 

```
make -j<N>
```

(where N is again the amount of cores you would like to use for this). Hoorah! You now have compiled aspect! 
