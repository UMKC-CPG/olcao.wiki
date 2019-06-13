## Lewis (University of Missouri - Columbia)

Installing OLCAO on Lewis requires that you compile your own version of HDF5 (for the moment, hopefully this will be rectified soon). Once you have done that your will need to edit your `.bash_profile` file so that it contains the following:

    # Source program environment setup scripts.
    source ~/.olcao 
    export PATH=$HOME/bin:$PATH
    export CC=icc
    export CXX=icpc
    export FC=h5fc
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/prulis/lib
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
    module load intel
    module load fftw/fftw-3.3.5-intel
    module load mpich/mpich-3.2-intel
    module load python/python-2.7.14-intel-16.0.2-tk
    module load gnuplot/gnuplot-5.2.2-python-2.7.14-tk-intel-16.0.2-x11
    module load perl/perl-5.26.2-intel-16.0.2
    module load perl/perl5lib-intel-16.0.2
    module load cmake/cmake-3.6.1-intel

Now, after you log out and log back in, you can type the following and you should be good to go:
    cdrelease
    cmakerelease
    make
    make install
    unpackOLCAODB
    
### Joey (University of Missouri - Kansas City)
    
    
### Ubuntu Linux