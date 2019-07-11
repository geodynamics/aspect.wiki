Note: this page is under construction...

Frontera is the new machine at TACC. Installation is very similar to Stampede2.

For details see the
[Frontera User Guide](https://portal.tacc.utexas.edu/user-guides/frontera)

Some notes:
- currently only $SCRATCH works, not $WORK.
- running binaries with MPI does not work (hang) unless you use ``ibrun``, for example``ibrun -n X ./aspect``
- to connect: ``ssh your-tacc-user-id@frontera.tacc.utexas.edu``
- interactive job to compile: ``idev -m 120``
- intel 19.0.4 compilers cause problems on large (1000+ ranks), so we use 18 for now.

Installation steps:
-------------------
**1. candi**



**2. deal.II**

**3. ASPECT**

Running:
--------