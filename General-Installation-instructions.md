#### Requirements

The full requirements of the OLCAO package are as follow:

###### Compilers:
 
* A C compiler
* A Fortran compiler capable of compiling Fortran 90/95.

###### Perl libraries:

* Inline::C
* Math::MatrixReal

Note that OLCAO requires Perl 5.8.8 or later. For a quick guide to installing Perl libraries, visit [this page](https://github.com/UMKC-CPG/olcao/wiki/Perl-Library-Installation).

###### Other requirements:

* zlib library
* gawk
* lapack and blas libraries

Finally, the package also requires a custom install of HDF5. The typical HDF5 install is not optimized for Fortran, so even if your cluster has such an install, we recommend installing it for yourself following [this guide](https://github.com/UMKC-CPG/olcao/wiki/HDF5-Installation-Guide).

#### OLCAO installation

After all the dependencies above have been installed, we can now install the OLCAO package itself. First, you must grab a copy of OLCAO. The recommended way to do this is through `git`, by cloning the package on github `git clone https://github.com/UMKC-CPG/olcao.git` in your home directory. This will create an `olcao` directory for you. If you wish to to clone to a directory with a different name, you may do `git clone https://github.com/UMKC-CPG/olcao.git <directoryName>`. You may also rename the default `olcao` directory.