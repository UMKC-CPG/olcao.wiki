### Group _environment_ but compiled individually (in $HOME):

In this case, the idea is to have a conda environment set up that contains all of the libraries and tools needed to compile and run the OLCAO package, but the source code for OLCAO is stored in the $HOME directory of each individual user so that they can each modify and compile their own version.

#### Use conda to create an environment:

Initialize conda:
`conda init bash`

The `$HOME/.condarc` file should look like:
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

Then, create an OLCAO conda environment with the command: `conda env create /your/group/shared/directory/olcao`

The `.conda/environments.txt` file should contain one line: `/your/group/shared/directory/envs/olcao`

Now, use conda to install the above listed python packages. You may also need to install pyarrow in case pandas does not include the version necessary to avoid deprecation warnings.

An example of this installation method is given explicitly in the machine specific instructions wiki page for the University of Missouri Hellbender system.