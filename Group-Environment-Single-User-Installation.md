### Group _environment_ but compiled individually (in $HOME):

In this case, the idea is to have a conda environment set up that contains all of the libraries and tools needed to compile and run the OLCAO package, but the source code for OLCAO is stored in the $HOME directory of each individual user so that they can each modify and compile their own version. An example of this installation method is given explicitly in the [machine specific instructions wiki page](https://github.com/UMKC-CPG/olcao/wiki/Machine-Specific-Instructions) for the University of Missouri Hellbender system.

#### Use conda to create an environment:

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

Now, use conda to install the necessary python packages (e.g., `conda install sympy`):
  * sympy
  * numpy
  * scipy
  * pandas
  * vedo
  * matplotlib
  * veusz (optional)
  * perl-app-cpanminus (optional for making it easier to install Perl modules in the conda environment).

You may also need to install pyarrow in case pandas isn't the version necessary to avoid deprecation warnings.


