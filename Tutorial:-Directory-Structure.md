### Programs

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called `olcao.skl` and a Perl script called `makeinput`. Other support scripts such as `modStruct`, `vasp2skl`, `pdb2skl`, and `nanoTube.py` can be used to create `olcao.skl` files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called `olcao`, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

### Directories

The OLCAO Program Suite anticipates a particular directory structure for its operation in terms of the git repository (source code and compressed data sets), the installed suite (binaries and uncompressed data sets), and the user space where programs are actually executed (user-selected project home directories and intermediate storage).

##### User Space

When a user wants to run an OLCAO calculation then s/he will create a directory to run the job in that is empty of files except for the `olcao.skl` file. This directory is referred to as the "project home directory" or `$proj_home` inside most Perl scripts.

Given a skeleton file (`olcao.skl`), the full set of OLCAO input files is generated using the `makeinput` command. After this command is executed two new directories will be created within the project home: `inputs` and `.inputTemp`. A number of additional files will also be created in the project home. 

The `.inputTemp` directory is hidden and it is used as a working space to generate the full set of input files. Therefore, it contains files that may be considered intermediate or temporary for the input generation process. Examples include space group information, k-point files, input and output for the basis contraction process, and the coefficients of the initial potential guess. An important point about the program operation is that these intermediate files are only generated once. On subsequent calls to `makeinput` the files are **not** overwritten. As a consequence, this provides the user with the opportunity to "hand tune" these files for some particular purpose.

The `inputs` directory holds the full set of input files plus a couple of additional files that are sometimes useful. Specifically, the input files that it holds are (1) k-point files for the SCF process (`kp-scf.dat`) and the post-SCF process (`kp-pscf.dat`); (2) the full OLCAO input file called `olcao.dat`; (3) the lattice parameters and atomic coordinates in atomic units in `structure.dat`; and (4) the initial potential guess in `scfV.dat`. The additional files it holds are (1) a mapping between atom numbers in the skeleton file and the structure file `datSkl.map` (because the atoms must be sorted by element for OLCAO); and (2) a **new** OLCAO skeleton file called `olcao.mi` which has all atomic coordinates explicitly listed such that it has space group 1_a.

When the `olcao` script is actually run, a new soft-link is created (called `intermediate`) that points to the location that intermediate data will be stored for this specific calculation. It is important to understand exactly where in the file system the intermediate data is located. If you imagine that the current project directory is located, for example, here: `$HOME/jobs/boron/alpha-B12` and that you have defined `$OLCAO_TEMP` to be equal to `/scratch/$USER/olcaotemp` (where `/scratch` is the designated partition for intermediate data on your machine and `$USER` is your username) then the `intermediate` link `$HOME/jobs/boron/alpha-B12/intermediate` will point to `/scratch/$USER/olcaotemp/jobs/boron/alpha-B12`. That is, there is a directory structure built off of the `$OLCAO_TEMP` location that _mirrors_ the location of the project directory.

Visually:

    $HOME/some/job/directory/
    │
    ├── (Project home files)
    ├── inputs
    │   └── (Input Files)
    ├── .inputTemp
    │   └── (Intermediate Input Generation Files)
    └── intermediate -> $OLCAO_DIR/some/job/directory/
        └── (Intermediate Execution Files)


##### Repository and Installed Space

As described in the [installation instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions), the `$OLCAO_DIR` environment variable points to the top level directory of the downloaded git repository and directory in which the suite has been installed. Some of the directory levels below `$OLCAO_DIR` are illustrated here using the linux command `tree -dL 3` and then pruning away a few of the less informative parts:

    $OLCAO_DIR/
    │
    ├── bin
    │   └── perl5
    ├── build
    │   ├── debug
    │   └── release
    ├── share
    │   ├── atomicBDB
    │   ├── atomicPDB
    │   ├── spaceDB
    │   └── sybdDB
    ├── src
    │   ├── applySpaceGroup
    │   ├── atomSCF
    │   ├── contract
    │   ├── data
    │   ├── gaussFit
    │   ├── makeKPoints
    │   ├── olcao
    │   │   ├── auxiliary
    │   │   ├── complex
    │   │   └── real
    │   ├── polycryst
    │   └── scripts
    └── tutorial
        └── test
            └── compare

The `bin` directory contains all of the installed scripts and compiled executables. This directory may be accessed directly via the `$OLCAO_BIN` environment variable. The `bin/perl5` directory contains the small number of Perl modules used by the Perl scripts in `bin`. In the original design of the OLCAO directory structure one might consider making multiple different "top-level" directories and having a complete code-base in each one so that different versions of OLCAO could be maintained and run simultaneously (e.g., a few development versions and one production version). Often now, one just maintains a single top-level directory and uses git to switch between different branches. The main challenge then is that a recompile is needed after swapping between code branches and it is not possible to have multiple jobs running simultaneously from different branches. Perhaps in the future this will be modified so that independent bin directories can also be easily maintained.

The `build\release` and `build\debug` are used for compiling production/release versions of OLCAO and obviously the other is for compiling with debugging turned on.

The `share` directory contains four "databases" which are really just some sub-directories with plain text files that were extracted from tarred gzipped files also in `share`. All the information in `share` was copied from the `src/data` directory when `make install` was called. The `atomicBDB` is the atomic basis set database and `atomicPDB` is the atomic potential database. Inside each of those is a directory for each element and within each of them are files associated with the production and representation of the basis sets and the atom centered potentials respectively. The detailed content and generation of those files are presented in a different tutorial. The other two databases are the space group database and the symmetric band structure database. The space group database, `spaceDB`, contains files that represent the symmetry operations of every space group including the various possible centers. The space groups are represented by number_letter pairs using the space group number and a letter for the different centers as specified [here](http://img.chem.ucl.ac.uk/sgp/mainmenu.htm). Alternatively, the space groups are also listed using ASCII-based Hermann-Mauguin symbols as defined [here](https://web.archive.org/web/20080723040057/www.saint-hilaire.ca/main/space.htm) (and in the documentation of the makeSGDB script). The `sybdDB` directory contains a few short plain text files that list reciprocal-space high-symmetry paths that are used for showing the band structure of crystalline solids. The `share` directory also contains a small number of plain text data files which hold information used by some scripts and programs. For example, `elements.dat` provides information about each element in the periodic table that is relevant for various OLCAO calculations such as the structure of the basis set, the charge in each core and valence orbital, elemental mass, etc. The `angles.dat` and `bonds.dat` files are progressively growing lists of simple coefficients for spring-like models of bonds and angles between elements that is currently used only in a script for generating [LAMMPS](https://lammps.sandia.gov/) simulation input files. Suffice it to say that the contents of the share directory do not typically need to be modified by most typical users.

The `src` directory contains the source code for a variety of programs and scripts which are all (for the most part) directly related to OLCAO calculations.

The `applySpaceGroup` program does pretty much what it sounds like it should. It is a simple auxiliary program that is usually called during the input generation process and it applies the requested symmetry operations to the atoms in an `olcao.skl` skeleton input file. Generally, a user will not call this program directly. Instead, the program will be called from the `StructureControl` Perl module by the `makeinput` script or the `modStruct` script.

The `atomSCF` program is used during the basis set generation process. Basically, this program is responsible for performing a DFT-SCF calculation using a numerical basis and producing a numerical representation of the radial potential function. This program is also not usually called by any user directly. The basis set is typically generated automatically and systematically with the `makeBDB` script.

Although the `gaussFit` program is listed later in the tree, it logically falls between `atomSCF` and `contract`. As indicated by the name, it will take a set of 1-D numerical data and it will fit it with a set of Gaussian functions. It uses two different methods depending on the purpose of the fit. In the first, it performs an iterative non-linear fit such that the Gaussian exponential coefficients (the 'a' in A*exp(-a*r^2)) vary and an Ax=B type problem is solved for the A coefficients for each variation searching for the best fit. In the second the 'a' values are fixed and the Ax=B problem is solved once and for all.

The `contract` program falls into the same category as the `atomSCF` and `gaussFit` program with the difference being that it is called by the `makeinput` script itself. I.e., the basis set is generated from the fitted potential function for each element in a particular calculation whenever `makeinput` is called for the first time in a project directory. The contraction process is very fast.

The `makekpoints` program also does what its name indicates. I.e., it is responsible for generating a k-point mesh of integration sampling points. It is normally only called by the `makeinput` script.

The `olcao` directory contains all of the "actual" OLCAO source code files. The program is written in Fortran 90 and so all the file extensions are either `.f90` or `.F90`. The `.F90` source files require a pass by the preprocessor because they are written to accommodate both real and complex valued calculations. This also explains the `real` and `complex` sub-directories that simply contain files that direct the compilation of the OLCAO suite for the designated purpose. The other sub-directory, `auxiliary`, contains a few other Fortran 90 programs that are used for certain post-processing tasks (`OLCAOkkc.f90` and `OLCAOrhoV.f90`) and for computing numerical integrals that can test the validity of the analytic integral equations used inside the OLCAO suite.

The `polycryst` directory contains a refurbished and extended version of a program called [fillatoms](http://code.google.com/p/fillatoms/) by Sirirat Traiviratana. This program is written in C and the GPL V3 license was kept intact for this portion of the repository. Inside the `polycryst` directory is a tarred gzipped file for a program called `qhull` that is used by `polycryst`. Neither program is integrated with the OLCAO suite in any way other than simply being included in the repository. Neither program is compiled as part of the `cmake` process. Use according to your own interest.

The last directory is `scripts`. In it are all of the Perl scripts (and a few Python ones) that are used to prepare the input, execute the programs, and process the output from the OLCAO program. Other tutorials will provide instruction on how to use the most common scripts. For further edification about these scripts please refer directly to the source code and its internal comments (documentation).

### Files

