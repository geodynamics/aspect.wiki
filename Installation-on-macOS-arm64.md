This guide gives instructions on how to install ASPECT and its dependencies on macOS arm64 devices (M1–M4 Macs).

## Prerequisites

The only prerequisites needed are CMake and MPI, and the easiest way to get them on macOS is via Homebrew.

First, install Homebrew with:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

then you can install CMake and Open MPI with:

```bash
brew install cmake open-mpi
```

For more information see [this](https://github.com/dealii/dealii/wiki/Apple-ARM-M1-OSX) deal.II Wiki page.

## 1. Set up system and install deal.II

Install deal.II and its dependencies with candi:

```
git clone https://github.com/dealii/candi
cd candi
curl -O https://raw.githubusercontent.com/geodynamics/aspect/main/contrib/install/local.cfg
./candi.sh -j 8
```

## 2. Install ASPECT

Load deal.II into the current environment:

```
source ~/dealii-candi/configuration/enable.sh
```

and then follow the ASPECT [documentation](https://aspect-documentation.readthedocs.io/en/latest/user/install/local-installation/obtaining.html) to download, build, and compile ASPECT.
