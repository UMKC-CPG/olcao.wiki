The OLCAO package requires an installation of HDF5 that is configured to include Fortran interfaces and the deflate filter. You should check what your computer has installed. If your computer uses the modules program then just type "module avail" to see if there is an HDF5 module available. Then try "module list" to see if you have it loaded already. If not, then "module load <HDF5>" where instead of <HDF5> you type the appropriate name of the module that you saw from "module avail". Then run "h5fc -showconfig" to see if it has Fortran interfaces and if the deflate filter is available. If not, you should first ask your system administrator to install it for you. You should also ask that the administrator install it with the particular Fortran compiler that you intend to use to compile OLCAO with. If your system does not have it and you are having trouble getting it, then you can install it yourself as instructed below.

* Make sure that you have zlib installed. This is required for the compression (deflate) HDF5 filter. To check if it is installed, see if it exists in your library (e.g. in `/usr/lib` or `/usr/lib64`). An easy way to check this is by running the command `ls /usr/lib | grep "libz"`.
* Download the latest source files from the [HDF group's website](http://www.hdfgroup.org/HDF5/release/obtainsrc.html).
* Transfer this tar file to the cluster on which you'd like to install, and untar it using the command `tar -xvf <fileName>.tar`. This will create a new directory. If you downloaded the bzip2 then use -xvjf options and if you downloaded the gzip then use -xvzf options.
* Go to the newly created directory, and issue the following command: `./configure --enable-fortran --enable-static --disable-shared --disable-hd --prefix=$HOME`.
* The above command prints a lot of information to the screen. Make sure that towards the very end, the parameter "deflate" is turned on.
* After the above command finishes, you can `make` and `make install` to install HDF5.

If you go to your home directory, you should be able to see many executables starting with **h5** in your bin directory. "ls ~/bin/h5*"

Note that if your cluster had a previous install of HDF5 executables, you need to make sure that *your* install is invoked and not theirs. To do so, make sure that you add the following line to your .bashrc (or .profile) file in your home directory: `export PATH=$HOME/bin:$PATH`.

That should be it. You can test with "which h5fc" and "h5fc -showconfig" to make sure that the settings are correct.