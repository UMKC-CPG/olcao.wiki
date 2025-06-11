The full requirements of the OLCAO package are as follows:

##### Compilers and build environment:
 
* A C compiler
* A Fortran compiler capable of compiling Fortran 90/95 (e.g., gfortran or ifort).
* The cmake (version >= 3.1.0) and GNU make programs.
    * The cmake executable may be `cmake` or it may be `cmake3` depending on your machine.

##### Perl and Perl libraries:

* Perl (version 5.8.8 or later)
* Not needed anymore: Inline::C
* Not needed anymore: Math::MatrixReal

##### Python and Python libraries

* Python (version 3)
* sympy
* numpy
* scipy
* pandas
* vedo
* matplotlib
* veusz (optional)
* perl-app-cpanminus (optional)

##### Other requirements:

* Linear algebra libraries (lapack and blas, mkl, atlas, etc.)
* HDF5 (including the Fortran interface and deflate filter)

The installation process can be eased by using conda (or mamba) or by asking your system administrator to do the install for you. The installation process is best understood as a two-step process: (1) Create the environment to make installing and running OLCAO easy; (2) Install and then test OLCAO. The environment can be created in a few different ways depending on how you want to use it: (1) compiled system-wide; (2) $HOME only; (3) compiled for a research group; and (4) group environment but compiled by each user in their own $HOME.
