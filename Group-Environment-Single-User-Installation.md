### Group _environment_ but compiled individually (in $HOME):

In this case, the idea is to have an environment (blended conda + python venv) that contains all of the libraries and tools needed to compile and run the OLCAO package. The source code for OLCAO is stored in the $HOME directory of each individual user so that they can each modify and compile their own version. An example of this installation method is given explicitly in the [machine specific instructions wiki page](https://github.com/UMKC-CPG/olcao/wiki/Machine-Specific-Instructions) for the University of Missouri Hellbender system. The strategy of a blended conda + python virtual environment (venv) environment is to allow the conda environment to handle most of the non-python packages and for the python venv to handle the python packages. Unfortunately, as with any system, this will undoubtedly have problems. But, hopefully, they will be minimized and containable.

#### Use conda to create an environment:

This step only needs to be done once by the group leader. Afterward, users will just activate the conda environment to be able to compile and install OLCAO for themselves. The strategy here is for the conda environment to contain non-python packages.

Set up conda with the command: `conda init bash`. (This will automatically modify your `.bashrc` login file.)

After running that setup command, you need to ensure that there is a `$HOME/.condarc` file that looks something like the following:

```
envs_dirs:
  - /your/group/shared/directory/conda/envs
pkgs_dirs:
  - /your/group/shared/directory/conda/pkgs
auto_activate_base: false
channels:
  - conda-forge
  - defaults
```

Now, log out and then log back in to initialize conda.

Note: The idea is that the conda environment may be used as a base for multiple different python virtual environments. Hence, you may consider naming the conda environment something somewhat general to reflect the range of possible python virtual environments that may inhabit it.

Then, create an conda environment with the command: `conda create -n cpg`, where `cpg` is replaced with whatever name you have chosen. (In my case, `cpg` stands for Computational Physics Group because this conda environment is used for the development of many different packages, not just OLCAO.) You may also optionally add `python=3.13` or whatever version of python you want to force a specific python version for the conda environment. Without that specification, conda will just install the latest version of python. In any case, the idea is that the conda environment may be used as a base for multiple different python virtual environments. Hence, you may consider naming the conda environment something somewhat general to reflect the range of possible python virtual environments that may inhabit it. I named it after my research group, but you may call it something else.

After creating the conda environment, you need to ensure that there is a `.conda/environments.txt` file and that it contains at least the following line: `/your/group/shared/directory/conda/envs/cpg`. Replacing `cpg` with whatever name you selected for your conda environment.

Then, activate the environment with `conda activate cpg`. (Again, using your substitute for `cpg`.) Your command prompt should now contain `(cpg)` or your substitute (hence it is good to make it short).

Now, use conda to install the necessary non-python packages for OLCAO:
  * gfortran
  * hdf5
  * veusz

Verify that gfortran is set up as needed. Use `which gfortran` to verify that the Fortran compiler you installed with conda is the one that is actually being used.

Verify that HDF5 is set up as needed. Use `which h5fc` to verify that the h5fc you installed with conda is the one that is actually being used. Then use `h5fc -showconfig` to verify that h5fc is has 'deflate' turned on and that it is using the same Fortran compiler that you have installed with the `conda install gfortran` command.

Now, we need to create the python virtual environment. Typically, I would make a directory `/your/group/shared/directory/virtual_envs` and then `cd` to it. Even better, in my `.bashrc`, I make an environment variable `export SHARED_DIR=/your/group/shared/directory` to make life later easier. Then run `python -m venv olcao` to create an OLCAO specific virtual environment. Now, here is a possible problem. The `$PYTHONPATH` environment variable may be set already by the system administrator of your HPC system. I have found that when this is the case pip will not always work correctly within the virtual environment. So, I made a custom alteration to the activation script for the virtual environment. Specifically, I added code to treat the `$PYTHONPATH` environment variable mostly as the `$PYTHONHOME` environment variable is treated. I.e., edit the activation script at `/your/group/shared/directory/virtual_envs/olcao/bin/activate` and add an `if` `fi` block to the `deactivate` function that simply replaces `$PYTHONHOME` with `$PYTHONPATH`. Then, just as the `$PYTHONHOME` variable is unset, add a section after it to unset the `$PYTHONPATH` variable with one difference. Immediately after the `unset $PYTHONPATH` line, add a line that says `export PYTHONPATH=/your/group/shared/directory/virtual_envs/olcao` or `export PYTHONPATH="$SHARED_DIR/virtual_envs/olcao`.

Test the change with the following command sequence executed from `/your/group/shared/directory/virtual_envs`:
  * `echo $PYTHONPATH`
  * `source /your/group/shared/directory/virtual_envs/olcao/bin/activate` or `source $SHARED_ENV_OLCAO` if you define that environment variable in your `.bashrc`.
  * `echo $PYTHONPATH`
  * `deactivate`
  * `echo $PYTHONPATH`

That should show the `$PYTHONPATH` being set and restored.

Now, reactivate the python virtual environment with `source $SHARED_ENV_OLCAO` (or the long version above) and install the necessary python packages below (e.g., `pip install sympy`):
  * sympy
  * numpy
  * scipy
  * pandas
  * vedo
  * matplotlib
  * veusz (optional)

You may also need to install pyarrow in case pandas isn't the version necessary to avoid deprecation warnings.



#### Set up the Perl libraries: (unnecessary for the current OLCAO version, documentation retained for a little while until I'm sure I want to get rid of it)

This section makes use of the guidance given [here](https://dev.to/yzhernand/using-cpanm-to-install-perl-modules-in-a-conda-environment-5ae3).

If you install the perl-app-cpanminus module in conda, then (after checking that `which cpan` returns the one you installed in conda) run the command `cpan Math::MatrixReal` followed by `cpan Inline::C`.

You can check that the modules are installed correctly by looking for them in the `/your/group/shared/directory/conda/envs/cpg/lib/perl5/site_perl` directory for `Math` and `Inline` directories that contain `MatrixReal` and `C` respectively. You can also run a command such as `perl -e 'use Math::MatrixReal;'` or `perl -e 'use Inline::C;'` to verify. If the modules load correctly, then you will get no errors.

After installing Inline::C you will want to make a special `.Inline` directory in your $HOME so that the C programs that are compiled are stored there. If you don't do that, then every new directory where you run any program that uses the Inline code (basically any OLCAO script) will get an annoying `_Inline` directory inside it. In other words, if you do this: `cd $HOME; mkdir .Inline`, then you will have one `.Inline` directory that is used by any script you run in your account. Otherwise, you will find `_Inline` directories all over the place.

An interesting note is that you may run into an odd error when attempting to install Perl and the necessary modules. I learned that some file systems will not permit filenames with a colon ":" in them. If this happens to you, then you need to talk to your system administrator to have them fix the issue. The error may appear when the manual pages for Perl and its modules are installed because those files have a ":" in them. The error I saw using mamba was `critical libmamba Can't create 'man/man3/Parse::CPAN::Meta.3'` and the error I saw using conda was `InvalidArchiveError("Error with archive /cluster/VAST/rulisp-lab/cpg/mamba/pkgs/perl-5.32.1-7_hd590300_perl5.conda.  You probably need to delete and re-download or re-create this file.  Message was:\n\nfailed with error: [Errno 22] Invalid argument: '/cluster/VAST/rulisp-lab/cpg/mamba/pkgs/perl-5.32.1-7_hd590300_perl5/man/man3/Parse::CPAN::Meta.3'")`.

#### Compile and install OLCAO

At this point, you can use the instructions given in the [general instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions) page to proceed. Specifically:

  * Cloning OLCAO from github.
  * Setting up the user's environment.
  * Compiling and Installing OLCAO.
  * Testing OLCAO.
  * Updating OLCAO.