### Basic Methods

Four basic methods for installing OLCAO have been considered:

  * [Compile and install OLCAO for system wide use](https://github.com/UMKC-CPG/olcao/wiki/System-Wide-Installation) (e.g., in /usr or /opt). The idea in this case is that a user would set up a small number of changes to their local environment and would then run `module load olcao` to be able to run OLCAO jobs with control over default settings.
  * [Compile for a group](https://github.com/UMKC-CPG/olcao/wiki/Group-Installation) (in e.g., /group/my-lab). This scenario may be appropriate when the administrators prefer to not perform a system-wide install, but where the main user (e.g., a course professor or group PI) would like for their students to all be able to run OLCAO with ease.
  * [Compile and install OLCAO for a single user](https://github.com/UMKC-CPG/olcao/wiki/Single-User-Installation) (e.g., in $HOME). The idea here is that the user may choose to use some system provided tools (e.g., a Fortran compiler and python3), but would install all of the other OLCAO specific parts themselves in their own $HOME directory sandbox.
  * [Blend the previous two options.](https://github.com/UMKC-CPG/olcao/wiki/Group-Environment-Single-User-Installation) I.e., compile and install OLCAO for a single user but do so within an environment that is intended for a group to share. This way, a shared environment can be set up by a single PI and then used by multiple group members to individually compile (and develop) OLCAO.

The link for each of the above methods will describe how to set up the environment and compile OLCAO for use in that particular scenario. However, it is worth keeping in mind that each of those scenarios is a special case of a general installation principle. Similarly, [some scenarios have been applied to a few specific machines](https://github.com/UMKC-CPG/olcao/wiki/Machine-Specific-Instructions) that are relevant to the OLCAO developers' [research group](https://info.umkc.edu/cpg/).

Generally, installation requires:
  * Setting up compilers (Fortran, C, and an HDF5 wrapper), Perl, and Python.
  * Cloning OLCAO from github.
  * Setting up the user's environment.
  * Compiling and Installing OLCAO.
  * Testing OLCAO.
  * Updating OLCAO.

What follows are some generic instructions that provide some detail to the above bullet points. However, if you want to follow the specific scenarios or use machine specific instructions, then you should go to them directly. Read the following only to get a big picture idea of the root of each scenario.

### Setting up Compilers:

We will assume that you have access to a Fortran and C compiler. Perhaps you are using a system wide install of gfortran and gcc or you have installed a compiler using conda. Regardless, you need to make sure that you have HDF5 correctly wrapping your desired compiler. Use `h5fc -showconfig` to see the HDF5 configuration. In the output, look to ensure that a "deflate" filter was turned on. Then, identify which compilers (Fortran and C) were used to compile HDF5. It is vital that the compiler that was used to build HDF5 be the same kind that you have on your system. E.g., if HDF5 was built with gfortan, but your system has ifort (or vice-versa), then you will probably have a problem because these two Fortran compilers do not seem to play nice with each other's module files.

If you don't have HDF5 installed, then you will need to do that either by asking your system administrators to do it, or by using conda, or by doing a self install. In any case, you will need to make sure as above that the "deflate" filter is on and that the Fortran interface is included. See [here](https://github.com/UMKC-CPG/olcao/wiki/HDF5-Installation-Guide) to learn how to install HDF5 yourself in your $HOME.

For Perl, the version does not matter too much as long as it isn't really old. The hard part may be setting up the necessary Perl modules. Look in the above scenario links to learn how to install the necessary Perl modules for that scenario.

For Python, use version 3. The Python modules are usually easy to install. Look in the above scenario links to learn how to install the necessary Python modules for that scenario.

### Cloning OLCAO from github:

After all the dependencies above have been installed, we can now install the OLCAO package itself. First, you must grab a copy of OLCAO. The recommended way to do this is through `git`, by cloning the package on github `git clone https://github.com/UMKC-CPG/olcao.git` in your home directory. This will create an `olcao` directory for you. If you wish to clone to a directory with a different name, you may do `git clone https://github.com/UMKC-CPG/olcao.git <directoryName>` where `<directoryName>` is something like `$HOME/my/olcao/install/dir`, (often just `$HOME/olcao`).

### Setting up the user's environment:

Regardless of which scenario is used, it is desirable for each user to set up an "OLCAO friendly" environment. Each set of instructions for the above scenarios describes how to do this for their particular case. In general though, the big picture goal is to:
  * Find the `.olcao` hidden directory in the OLCAO repository. If necessary, copy that directory to your $HOME.
  * Edit the `.olcao/olcaorc` file with your favorite text editor (e.g., vi, vim, or gvim) and fix the environment variables.
    - Name the $OLCAO_BRANCH and $OLCAO_DIR according to how you (or your system administrator) installed OLCAO.
    - Note that the $OLCAO_RC value can be different than the $OLCAO_DIR location.
  * Edit your `.bashrc` or `.bash_profile` (or other shell initialization file) to:
    - Ask it to source the `olcaorc` file you just edited.
    - Include the following aliases:  
      + `alias cmakedebug='cmake ../.. -DCMAKE_BUILD_TYPE=DEBUG'`  
      + `alias cmakerelease='cmake ../.. -DCMAKE_BUILD_TYPE=RELEASE'`  
      + `alias cdrelease='cd $OLCAO_DIR/build/release/'`  
      + `alias cddebug='cd $OLCAO_DIR/build/debug/'`  
      + `alias cdsrc='cd $OLCAO_DIR/src/olcao/'`  
      + `alias cdjobs='cd $OLCAO_DIR/jobs/'`
      + `alias interactive='srun -p interactive --mem=8G --pty /bin/bash'`
      + `alias interactive_login='srun -p interactive --mem=20G --pty /bin/bash --login'`
      + `alias interactive_x11='srun -p interactive --x11=first --mem=20G --pty /bin/bash --login'`
      + `alias la='ls -latr'`
      + `alias shist='sacct --starttime $(date -d yesterday +%D-%R) --format=User,JobID,Jobname,partition,state,time,start,end,elapsed,MaxRss,MaxVMSize,nnodes,ncpus,nodelist'`

### Compiling and Installing OLCAO

The first time you compile OLCAO:
  * You need to make a compilation directory first:
    - `cd $OLCAO_DIR`
    - `mkdir build`
    - `cd build`
    - `mkdir release`
    - `cd release`
  * Then run cmake, compile/install, and unpack OLCAO databases:
    - `cmakerelease`
    - `make install`
    - `unpackOLCAODB`

Later, if you are just editing existing files/scripts:
  * Go to the compile directory.
    - `cdrelease`
  * Compile and install
    - `make install`

Obviously, if you do more than just edit existing scripts and source files, then you will need to re-run cmake and may need to reinstall the OLCAO databases.

This is the basic outline of what you need to do to install the OLCAO package. See the above scenarios and machine specific instructions for more details. Happy computing!

### Testing the Install

* If all of the scripts were installed correctly, then the last step of running `unpackOLCAODB` should spend a bit of time (5-15 seconds or so) and then return with no errors or other output.
* Go to the check directory `cd $OLCAO_DIR/check` and run the `runCheck` script. If all goes well, you should see a report printed to the screen indicating success of various test calculations. Success in this case means that a calculation you are running now produces output that matches with previously computed data.
* If things are not working well at this point you should probably contact your system administrator to save yourself time. Consider providing your administrator with your environment `env`, a copy-paste of any errors that were dumped to the screen, the `runtime` file if present, the `intermediate/fort.20` file if present, and the directory where you are doing this work when you ask for help.

### Updating OLCAO

If you have used git to clone the olcao files directly from this repository, the task of keeping your install up to date is very simple if you are not doing any development yourself. Do the following steps:

  * Change to your OLCAO root directory with `cd $OLCAO_DIR`.
  * Make sure that your remote directory is the UMKC-CPG repository (this github repository) by typing `git remote -v` after you . This should show something like `origin git@github.com/UMKC-CPG/olcao.git`. If it does not, then you will need to change your remote directory using something like `git remote add olcao github.com/UMKC-CPG/olcao.git`.
  * An assumption is that you are updating your local master branch which you can get to with `git checkout master`.
  * If you know for certain that you want to merge the github version into your current branch you can use `git pull`. Proceed to the last step.
  * If you just want to see the changes you can use `git fetch origin`. This should show you all the changes (if any).
  * If you like what you see, then you can then merge the origin/master into your own local master with `git merge master origin/master`.
  * If there are changes and you wish to install them, go to the "build/release" directory with `cdrelease`, and run `make install`. This will run cmake again if needed and then compile and install.

You are now up to date!

### Leftovers Below. Clean-up in progress.

  * Go into the directory that you just cloned the OLCAO repository into and look for the hidden file `.olcao` via `ls -a`. You will also see a `CMakeLists.txt` file here and the `src` directory.
  * Edit the `.olcao` file with your favorite text editor such as vi, vim, gvim, etc. :) and then check the following environment variable definitions:


    * The first definition is for the $OLCAO_BRANCH environment variable. Set this variable to be equal to your current working directory (i.e., the place that you cloned the OLCAO repository into).
    * Make sure that the `$OLCAO_TEMP` variable is pointing to a place where you want your scratch, intermediate, temporary, whatever-you-want-to-call-it data to be stored. On many computers this will be on a special separate partition. This is where largish multi-gigabyte files will be stored.
    * The `$OLCAO_EXE` variable defines how executables should be submitted on your system. For example, you may need to use `srun` or `mpirun` or you can just leave it blank if there are no special run commands needed.
    * Similarly, you will probably need to confirm the value of `$OLCAO_QUEUE` so that when you run `makeinput` later it will produce the correct style of default submission script.
    * Take a moment to look over the other environment variables to see if there are any you with so change. For example, if you use the VASP program you may want to redefine the location of the VASP potential files so that OLCAO file conversion scripts will interface correctly with VASP.
* Once you are done editing the `.olcao` file you should copy it to your $HOME with `cp .olcao $HOME`.
* Finally, you will need to edit your `$HOME/.bash_profile` file or `$HOME/.bashrc` file (or other shell initialization script as per your preference).
    * Add the line `source ~/.olcao` near the beginning.
    * Then, after that you may consider adding the following aliases:  
`alias cmakedebug='cmake ../.. -DCMAKE_BUILD_TYPE=DEBUG'`  
`alias cmakerelease='cmake ../.. -DCMAKE_BUILD_TYPE=RELEASE'`  
`alias cdrelease='cd $OLCAO_DIR/build/release/'`  
`alias cddebug='cd $OLCAO_DIR/build/debug/'`  
`alias cdsrc='cd $OLCAO_DIR/src/olcao/'`  
`alias interactive='srun -p Interactive --mem=10G --pty /bin/bash'`  

    * If you already installed HDF5 or if you are loading it as a module on your system, you can also add `export FC=h5fc` to your `.bash_profile` file.
    * You should probably also check that the `h5fc` you will use is really the one you want with `which h5fc` and then `h5fc -showconfig`. It should say "Fortran: yes" and then show the Fortran Compiler below that. You will need to make sure that you compile OLCAO with the same Fortran compiler that HDF5 was compiled with because, for example, the Intel Fortran compiler and Gnu Fortran compiler produce incompatible module files. You will also want to make sure that the h5fc you are using has deflate turned on as an external filter. It should say "I/O Filters (external): deflate(zlib)".
    * If you had to install a custom version of HDF5 (instead of using one provided by the system), then add `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/lib:$HOME/include:/usr/lib:usr/lib64` to your .bashrc or .bash_profile file. Here, you are adding the location of the dynamic libraries (HDF5, lapack, blas, etc.) to the default library search path. If your system administrators did something odd, then you might have to change the `/usr/lib` part to something else so that it points to the location of those libraries on your system.
* As a final act, you are recommended to log out and then log back in to you machine to verify that the `.olcao` file and `.bash_profile` files were properly parsed and that you did not introduce any syntax or other errors.
    * Do things like `echo $FC`, `echo $OLCAO_DIR`, and `echo $OLCAO_TEMP` to make sure that they are correct.


For a quick guide to installing Perl libraries, visit [this page](https://github.com/UMKC-CPG/olcao/wiki/Perl-Library-Installation). Note that when Inline is installed you will probably want to create a directory "$HOME/.Inline" using the command `mkdir $HOME/.Inline`. This directory will hold all of your compiled Inline C code. If you do not create that directory, then every time you use some script from the OLCAO suite it may create a *local* "_Inline" directory that will make your project directory look untidy. Thus, you would have a _Inline directory every single place where you run any OLCAO script, and they would all contain exactly the same thing.

If your environment does not provide HDF5 with Fortran then you may install it for yourself following [this guide](https://github.com/UMKC-CPG/olcao/wiki/HDF5-Installation-Guide). Note that if you get an error of the type "file system does not support file locking", then you can set the following environment variable to (hopefully) fix the issue: `export HDF5_USE_FILE_LOCKING=FALSE`.

#### Machine Specific Help

Notes for setting up a good environment for installing OLCAO on a few specific machines can be found [here](https://github.com/UMKC-CPG/olcao/wiki/Machine-Specific-Instructions). Please read this first before continuing to see if your machine is included.

#### Installing OLCAO


###
###### Compiling OLCAO

Now that you have a local copy of OLCAO and you have set up an OLCAO friendly environment, you may install OLCAO as follows:

* Go to the top level of the OLCAO directory, that is `cd $OLCAO_DIR`.
* You may need to edit the CMakeLists.txt file. Near the bottom of the file is a section where the Fortran compiler flags and linker flags are defined on the basis of the value of the compiler ID. Make sure that the variables defined here are appropriate. Essentially, you need to make sure that the programs are compiled with some kind of optimization and linked with some linear algebra (LAPACK and BLAS) type libraries. You can determine the ID of the compiler that you are using by running cmake once first (see below) and noting the value of `CMAKE_Fortran_COMPILER_ID` that is printed. If you need to add a new compiler ID or set of flags, go right ahead. You can use the script lines that are already there as a template. Note that the compilation process does not take FCFLAGS and LDFLAGS into account so do not rely on using them to pass compiler or linker options.
* Now, compile. First, make a directory called "build" in $OLCAO_DIR with `mkdir build`. Go into the "build" directory and make debug and release directories with `mkdir debug release`. If you added the aliases you can now say `cdrelease` and then `cmakerelease`. If not, then `cd release` and then `cmake ../.. -DCMAKE_BUILD_TYPE=RELEASE`. (Note that version 3.1.0 or higher of cmake is required to compile OLCAO. As a result, you might need to use something like `cmake3` if your administrator installed multiple versions. Carefully read the output of the cmake command, especially the messages to make sure that the environment you think you have is the one you actually have.
* After the cmake command, you can say `make` and then `make install`. You may want to do `make VERBOSE=1` to see the exact compiler commands that are being issued just to make sure that it is doing what you want and expect.
* If the program does not compile correctly at this point you should probably contact your system administrator to save yourself time. Consider providing your administrator with the output of `make VERBOSE=1` and your CMakeLists.txt file and your environment `env` and the directory where you are doing this work when you ask for help. Common errors include:
    * Not finding the necessary libraries because the CMakeLists.txt file is not giving the correct information.
    * Not compiling with `h5fc` and instead directly using `gfortran` or `ifort` _etc._ by accident.

