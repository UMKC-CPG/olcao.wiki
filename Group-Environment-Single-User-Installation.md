### Group _environment_ but compiled individually (in $HOME):

In this case, the idea is to have a conda environment set up that contains all of the libraries and tools needed to compile and run the OLCAO package, but the source code for OLCAO is stored in the $HOME directory of each individual user so that they can each modify and compile their own version. An example of this installation method is given explicitly in the [machine specific instructions wiki page](https://github.com/UMKC-CPG/olcao/wiki/Machine-Specific-Instructions) for the University of Missouri Hellbender system.

#### Use conda to create an environment:

This step only needs to be done once by the group leader. Afterward, users will just activate the olcao conda environment to be able to compile and install OLCAO for themselves.

Initialize conda with the command: `conda init bash`.

After initializing, you need to ensure that there is a `$HOME/.condarc` file that looks like the following:

```
envs_dirs:
  - /your/group/shared/directory/olcao/envs
pkgs_dirs:
  - /your/group/shared/directory/olcao/pkgs
auto_activate_base: false
channels:
  - conda-forge
  - defaults
```

Then, create an OLCAO conda environment with the command: `conda env create /your/group/shared/directory/olcao`.

After creating the conda environment, you need to ensure that there is a `.conda/environments.txt` file and that it contains at least the following line: `/your/group/shared/directory/envs/olcao`.

Log out and then log back in to initialize conda. Then, activate the environment with `conda activate olcao`.

Now, use conda to install the necessary python packages below (e.g., `conda install sympy`):
  * sympy
  * numpy
  * scipy
  * pandas
  * vedo
  * gfortran
  * hdf5
  * matplotlib
  * veusz (optional)
  * perl-app-cpanminus (optional for making it easier to install Perl modules in the conda environment).

You may also need to install pyarrow in case pandas isn't the version necessary to avoid deprecation warnings.

Verify that HDF5 is set up as needed. Use `which h5fc` to verify that the h5fc you installed with conda is the one that is actually being used. Then use `h5fc -showconfig` to verify that h5fc is has 'deflate' turned on and that it is using the same Fortran compiler that you have installed with the `conda install gfortran` command.

#### Set up the Perl libraries:

This section makes use of the guidance given [here](https://dev.to/yzhernand/using-cpanm-to-install-perl-modules-in-a-conda-environment-5ae3).

If you have installed the perl-app-cpanminus module in conda, then (after checking that `which cpan` returns the one you installed in conda) run the command `cpan Math::MatrixReal` followed by `cpan Inline::C`.

You can check that the modules are installed correctly by looking for them in the `/your/group/shared/directory/olcao/envs/olcao/lib/perl5/site_perl` directory for `Math` and `Inline` directories that contain `MatrixReal` and `C` respectively. You can also run a command such as `perl -e 'use Math::MatrixReal;'` or `perl -e 'use Inline::C;'` to verify. If the modules load correctly, then you will get no errors.

After installing Inline::C you will want to make a special `.Inline` directory in your $HOME so that the C programs that are compiled are stored there. If you don't do that, then every new directory where you run any program that uses the Inline code (basically any OLCAO script) will get an annoying `_Inline` directory inside it. In other words, if you do this: `cd $HOME; mkdir .Inline`, then you will have one `.Inline` directory that is used by any script you run in your account. Otherwise, you will find `_Inline` directories all over the place.

An interesting note is that you may run into an odd error when attempting to install Perl and the necessary modules. I learned that some file systems will not permit filenames with a colon ":" in them. If this happens to you, then you need to talk to your system administrator to have them fix the issue. The error may appear when the manual pages for Perl and its modules are installed because those files have a ":" in them. The error I saw using mamba was `critical libmamba Can't create 'man/man3/Parse::CPAN::Meta.3'` and the error I saw using conda was `InvalidArchiveError("Error with archive /cluster/VAST/rulisp-lab/cpg/mamba/pkgs/perl-5.32.1-7_hd590300_perl5.conda.  You probably need to delete and re-download or re-create this file.  Message was:\n\nfailed with error: [Errno 22] Invalid argument: '/cluster/VAST/rulisp-lab/cpg/mamba/pkgs/perl-5.32.1-7_hd590300_perl5/man/man3/Parse::CPAN::Meta.3'")`.

#### Compile and install OLCAO

At this point, you can use the instructions given in the [general instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions) page to proceed. Specifically:

  * Cloning OLCAO from github.
  * Setting up the user's environment.
  * Compiling and Installing OLCAO.
  * Testing OLCAO.
  * Updating OLCAO.