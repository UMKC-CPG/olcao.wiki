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

#### Installing OLCAO

After all the dependencies above have been installed, we can now install the OLCAO package itself. First, you must grab a copy of OLCAO. The recommended way to do this is through `git`, by cloning the package on github `git clone https://github.com/UMKC-CPG/olcao.git` in your home directory. This will create an `olcao` directory for you. If you wish to to clone to a directory with a different name, you may do `git clone https://github.com/UMKC-CPG/olcao.git <directoryName>`. You may also rename the default `olcao` directory.

Once you have a local copy, you may install OLCAO as follows:

* In your home directory ($HOME), create a `scratch` directory. Note that if you are on a cluster which uses separate disks for large file storage, your `scratch` directory must be created there. Also in your $HOME, create a `.Inline` directory. as always, note the capitalization of the "I".
* Go to the olcao directory, (e.g. `$HOME/olcao`). Edit the `.olcao` file using your favorite editor (e.g. `gedit .olcao` or `vim .olcao`). Change the values of the `$BRANCH` and `$SCRATCH` variables to point to the location of your olcao file and the scratch file respectively (i.e. `$BRANCH="$HOME/olcao"` and `$SCRATCH="$HOME/scratch"`). Save, and source the file `source .olcao`. Check that you've done this correctly by checking the result of `echo $OLCAO_DIR`. This should return your branch's location. Note that it may be convenient to source this file automatically by adding it to your .bashrc (e.g. `source <path/to/.olcao>`.