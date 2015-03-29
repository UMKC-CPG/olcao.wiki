The OLCAO package requires an installation of HDF5 that is configured in a way that is not typical. therefore, even if your cluster or high performance computing resources has an installation of HDF5, we recommend installing your own version. To do so, follow these steps:

* Make sure that you have zlib installed. This is required for the compression by HDF5. To check if it is installed, see if it exists in your library (e.g. in `/usr/lib` or `/usr/lib64`). An easy way to check this is by running the command `ls /usr/lib | grep "libz"`.
* Download the latest source files in the **tar** format from the [HDF group's website](http://www.hdfgroup.org/HDF5/release/obtainsrc.html).
* Transfer this tar file to the cluster on which you'd like to install, and untar it using the command `tar -xvf <fileName>.tar`. This will create a new directory.
* Go to the newly created directory, and issue the following command: `./configure --enable-fortran --enable-static --disable-shared --disable-hd --prefix=$HOME`.
* The above command prints a lot of information to the screen. Make sure that towards the very end, the parameter "deflate" is turned on. 
* After the above command finishes, you can `make` and `make install` to install HDF5.

If you go to your home directory, you should be able to see many executables starting with **h5** in your bin directory.

Note that if your cluster had a previous install of HDF5 executables, you need to insure that your install is invoked first overtime. To do so, make sure that you add the following line to your .bashrc (or .profile) file in your home directory.

`export PATH=$HOME/bin:$PATH` 