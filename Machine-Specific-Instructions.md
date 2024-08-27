## Hellbender (University of Missouri - Columbia)

Start by studying the files in the `/cluster/VAST/rulisp-lab/cpg/environment` directory. Use `ls -la` to show the hidden files and directories. You should copy the _directories_ and their contents to your $HOME directory. (Use, for example, `cp -r /cluster/VAST/rulisp-lab/cpg/environment/bin .`. Similarly, study the hidden "dot" files and either directly copy them to your $HOME or edit the original files in your $HOME so that they effectively match the contents of the files given in `/cluster/VAST/rulisp-lab/cpg/environment`.

  * You will not likely need to make any changes to the `.bash_profile` file.
  * You will not likely need to make any changes to the `.bashrc` file.
  * You will not likely need to make any changes to the `.condarc` file.
  * In the `.vimrc` file near line 31 you will probably want to eventually change the list of syntastic Fortran include directories to match your own OLCAO installation directory.

Once you have copied the files, log out and then log back in to make Hellbender read those environment initialization files.

Take note that now:
  * You should have access to the olcao conda environment with `conda activate olcao`. That should provide hdf5, gfortran, and all the other Perl and Python tools and libraries needed for working with OLCAO.
  * Your vim environment should be "nice" now.
  * You should have a bunch of command aliases as defined in `.bashrc`. Please read them and familiarize yourself with them to make your life easier.
  * You should have a bunch of environment variables defined in `.bashrc`. Please read them and familiarize yourself with them to make your life easier.

Now, verify that hdf5 works (use `h5fc -showconfig` and compare to the [HDF5 wiki page](https://github.com/UMKC-CPG/olcao/wiki/HDF5-Installation-Guide)). Then, verify that Perl works by running the command `perl -e 'use Math::MatrixReal;'` or `perl -e 'use Inline::C;'` to verify. If the modules load correctly, then you will get no errors.

Then, install OLCAO following the same instructions as in the [general instructions page](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions), starting with the section on "Cloning OLCAO from github".

## Left Overs Below Here. Clean-up in progress.

Installing OLCAO on Hellbender requires that you compile your own version of HDF5 (for the moment, hopefully this will be rectified soon). Then you will need to edit your `.bash_profile` file so that it contains the following along with whatever else you have in it in a non-conflicting way:

Clone olcao from github into your repository (e.g., `git clone https://github.com/UMKC-CPG/olcao.git`).
Make sure you can access the CPG share: /cluster/VAST/rulisp-lab/cpg
In the CPG Share go to the "environments" directory and find all the hidden ".something" files.
Merge the contents of the hidden with your own home directory files.
Do a "conda init bash" or maybe "mamba init bash" at some point.
If setting up OLCAO yourself on some other machine, import the necessary conda environment.
name: olcao
channels:
  - conda-forge
  - https://conda.software.inl.gov/public
  - defaults
dependencies:
  - python
  - sympy
  - ca-certificates
  - openssl
  - numpy
  - scipy
  - vedo
  - matplotlib
  - veusz
  - certifi
  - atomman
  - gfortran
  - hdf5
  - perl
  - perl-app-cpanminus
prefix: /cluster/VAST/rulisp-lab/cpg/mamba/envs/olcao

Additionally: install perl Math::MatrixReal; Inline::C
Store commands

Need to update the CMakeLists.txt file on Github to show updated compile options.

## Lewis (University of Missouri - Columbia)

Installing OLCAO on Lewis requires that you compile your own version of HDF5 (for the moment, hopefully this will be rectified soon). Then you will need to edit your `.bash_profile` file so that it contains the following along with whatever else you have in it in a non-conflicting way:

    # Source program environment setup scripts.
    source ~/.olcao 
    export PATH=$HOME/bin:$PATH
    export CC=icc
    export CXX=icpc
    export FC=h5fc
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/lib
    export PS1="[\[\e[01;36m\]\u@lewis\[\e[m\]:\[\e[01;37m\]\W\[\e[m\]]\\$ "
    
    # Make a bunch of aliases.
    alias cmakedebug='cmake ../.. -DCMAKE_BUILD_TYPE=DEBUG'
    alias cmakerelease='cmake ../.. -DCMAKE_BUILD_TYPE=RELEASE'
    alias cdrelease='cd $OLCAO_DIR/build/release/'
    alias cddebug='cd $OLCAO_DIR/build/debug/'
    alias cdsrc='cd $OLCAO_DIR/src/olcao/'
    alias interactive='srun -p Interactive --mem=10G --pty /bin/bash'
    
    # Load necessary modules.
    module purge
    module load gcc
    module unload zlib/zlib-1.2.11-gcc-10.1.0
    module load intel
    module load python/python-2.7.14-intel-16.0.2-tk
    module load gnuplot/gnuplot-5.2.2-python-2.7.14-tk-intel-16.0.2-x11
    module load perl/5.32.0-intel
    module load perl5lib/8.15.2019-intel-16.0.2
    module load intel-mkl/intel-mkl-2018.2.199
    module load cmake/3.18.4-intel

An alternative approach you could use would be to create a script called `loadolcao` which would purge your environment of any potential conflict points and then load only the above specifics that are needed to compile and run OLCAO. You can do as you please.

Now, after you clone OLCAO off of github and after you log out and log back in (or run your `loadolcao` script), you can type the following to set up, compile, and install OLCAO:

    cdrelease
    cmakerelease
    make
    make install
    unpackOLCAODB

You should now be good to go on Lewis.

### Joey (University of Missouri - Kansas City)
You will need to edit your `.bashrc` file so that it contains the following along with whatever else you have in it in a non-conflicting way:
    
    # Make a bunch of aliases.
    alias cmakedebug='cmake ../.. -DCMAKE_BUILD_TYPE=DEBUG'
    alias cmakerelease='cmake ../.. -DCMAKE_BUILD_TYPE=RELEASE'
    alias cdrelease='cd $OLCAO_DIR/build/release/'
    alias cddebug='cd $OLCAO_DIR/build/debug/'
    alias cdsrc='cd $OLCAO_DIR/src/olcao/'
    
    # Load necessary modules.
    module purge
    module load cmake
    module load gnu8
    module load openblas/0.3.7
    module load vim8
    module load hdf5

    # Source program environment setup scripts.
    source ~/.olcao 
    export PATH=$HOME/bin:$PATH
    export CC=gcc
    export CXX=g++
    export FC=h5fc
    export PS1="[\[\e[01;36m\]\u@joey\[\e[m\]:\[\e[01;37m\]\W\[\e[m\]]\\$ "

An alternative approach you could use would be to create a script called `loadolcao` which would purge your environment of any potential conflict points and then load only the above specifics that are needed to compile and run OLCAO. You can do as you please.

Now, after you clone OLCAO off of github and after you log out and log back in (or run your `loadolcao` script), you can type the following to set up, compile, and install OLCAO:

    cdrelease
    cmakerelease
    make
    make install
    unpackOLCAODB

You should now be good to go on Joey.
    
### Ubuntu Linux

Coming soon, but most likely it will be very similar to Joey.