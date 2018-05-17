## Authors

John Naliboff <jbnaliboff@ucdavis.edu>

Portions of the text and formatting below were taken directly from the instructions for [Installation on TACC Stampede](Compiling-and-Running-ASPECT-on-TACC-Stampede) written by Sarah Stamps, Jonathan Perry-Houts and Eric Heien.


## Instructions
Setting up ASPECT on TACC Stampedes is much easier than on previous systems since most of the necessary libraries are already correctly installed and configured. Following all the instructions in this document should allow you to start running ASPECT within 30-60 minutes. For further information on Stampede2 you can also refer to the user guide at https://portal.tacc.utexas.edu/user-guides/stampede2.

Please note that many parts of the documentation have changed from the instructions on the original Stampede. Even if you have set up ASPECT before, please follow all sections of this document to make sure your current setup is installed and configured correctly.

Also note that the instructions below refer strictly to installation on the Stampede2 Skylake nodes (SKX). While one can modify the instructions slightly to build and run ASPECT on the Knights Landing nodes (KNL), at present scaling results have only been completed on the SKX nodes. Graphical results of these scaling tests are available through CIG (https://geodynamics.org/cig/dev/xsede-resources/code-scaling/), while the raw results are available on the ASPECT performance statistics github page (https://github.com/gassmoeller/aspect-performance-statistics).

## Account 

You first need to obtain an XSEDE account at http://portal.xsede.org/. If you need one send an email to: cig-help@geodynamics.org.

## Installation with deal.II candi

