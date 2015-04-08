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

* In your home directory ($HOME), create a `scratch` directory. Note that if you are on a cluster which uses separate disks for large file storage, your `scratch` directory must be created there. Also in your $HOME, create a `.Inline` directory. Note the capitalization of the "I".
* Go to the olcao directory, (e.g. `$HOME/olcao`). Edit the `.olcao` file using your favorite editor (e.g. `gedit .olcao` or `vim .olcao`). Change the values of the `$BRANCH` and `$SCRATCH` variables to point to the location of your olcao file and the scratch file respectively (i.e. `$BRANCH="olcao"` and `$SCRATCH="$HOME/scratch/$BRANCH"`). Save, and source the file `source .olcao`. Check that you've done this correctly by checking the result of `echo $OLCAO_DIR`. This should return your branch's location. Note that it may be convenient to source this file automatically by adding it to your .bashrc (e.g. `source <path/to/.olcao>`.
* Export the desired Fortran compiler flags. This usually depends on the compiler you are using. A good set of flags for the gfortran compiler is exported using `export FCFLAGS="-fimplicit-none -Wall -O3"`. Typically you want the `-O3` optimization, in addition to any other useful flags you may want. Review your compiler's documentation for more help.
* Go to the **distib** folder in the olcao directory, and issue the command `../configure FC=h5fc --prefix=$OLCAO_DIR`.
* After the configuration, make using `make FC=h5fc LDFLAGS=”-L/usr/lib –llapack –lblas”`. There are a few important things to note here. In this particular example, the lapack and blas libraries were located in the `/usr/lib` directory. You must find where they are installed and point to them based on your system. Furthermore, many clusters come with the `ifort` Fortran compiler, which typically comes with the Math Kernel Library (mkl). The mkl library comes with an optimized versions of lapack and blas, so you will want to use it if you have access to it.
* Finally, `make install` and then `unpackOLCAODB`.
* Finally finally, add `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/lib:$HOME/include:/usr/lib` to your .bashrc file. Here, you are adding the location of the dynamic libraries (lapack and blas, or mkl) to the library path. So you have to change the `/usr/lib` part to the location of those libraries on your system.

This should be all the things you need to install the olcao package. Happy computing!

#### Updating OLCAO

If you've used git to clone the olcao files directly from this repository, the task of keeping your install up to date is very simple. Do the following steps:

* Make sure that your remote directory is the UMKC-CPG repository (this repository) by typing `git remote -v` in the olcao directory. This should show something like `origin github.com/UMKC-CPG/olcao.git`. If it does not, then you will need to change your remote directory using something like `git remote add github.com/UMKC-CPG/olcao.git olcao`.
* Pull the newest changes `git fetch origin`. This should show you all the changes (if any).
* If there are changes and you wish to install them, go to the **distrib** directory, and `make FC=h5fc LDFLAGS=”-L/usr/lib –llapack –lblas”` where again the location of the libraries are changed to match your system and needs.
* Follow this by `make install`.

You are now up to date!