## Outline of a Typical OLCAO Calculation
1. Make an "olcao.skl" skeleton file by hand or by using a conversion script.
1. Run the "makeinput" script to produce the full set of OLCAO input files.
1. Run the "uolcao" script with any of a number of options to perform specific calculations.
1. Use post-processing scripts to prepare the output for easy plotting in your favorite tool.

***

## Hello World example: Diamond
### Set up the environment
* Confirm that you followed the [previously given installation instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions) and have set up the environment variables as instructed there.
* Go to the OLCAO directory: `cd $OLCAO_DIR`.
* Make and enter directories for your calculations: `mkdir -p jobs/tutorial/diamond`, `cd jobs/tutorial/diamond`.

### Make an "olcao.skl" skeleton file:
Copy the following (built by hand from information found at the www.crystallography.net Open Crystallography Database(OCD)) into a new olcao.skl file. E.g., use: `cat > olcao.skl` and paste followed by ctrl-d on an empty line to end input. You can also create this file with vim or by making it somewhere else and copying it to this computer.

    title
    'Wyckoff, R. W. G.'
    _publ_section_title
    ;
     Second edition. Interscience Publishers, New York, New York
    ;
    _journal_name_full               'Crystal Structures'
    _journal_page_first              7
    _journal_page_last               83
    _journal_volume                  1
    _journal_year                    1963
    end
    cell
    3.56679 3.56679 3.56679 90.0 90.0 90.0
    fract 1
    C 0.00000 0.00000 0.00000
    space 227_a
    supercell 1 1 1
    full

Most parts are self-explanatory. One tricky part is that the space group name must match a name in the OLCAO space group data base. The database can be found in `$OLCAO_DIR/share/spaceDB`. There, you will find space groups listed two different ways. The actual space group data file has a special ASCII name (with a letter-based differentiation based on the choice of origin, e.g., Pnnn_a vs. Pnnn_b). Each ASCII named space group also has a space group number link pointing to it. I.e., 48_a points to Pnnn_a and 48_b points to Pnnn_b. Space group information was obtained from the [Hypertext Book of Crystallographic Space Group Diagrams and Tables](http://img.chem.ucl.ac.uk/sgp/mainmenu.htm).

Other information about the format of the olcao.skl file can be found in the `StructureControl.pl` Perl library script. Specifically, the readOLCAOSkl subroutine has some extensive documentation about the contents of the `olcao.skl` file.

### Run the `makeinput` script.
After preparing the `olcao.skl` file, you need to run the `makeinput` script to convert the skeleton file into a complete set of OLCAO input files. Almost all scripts in the OLCAO suite include a `-help` option that will print out information about how to use the script. So, `makeinput -help` will explain how to use the `makeinput` script. For our Hello World purposes we will just directly run the script with `makeinput -kp 10 10 10` to request a 10x10x10 Monkhorst-Pack k-point mesh for both the self-consistent field (SCF) and post-SCF parts of the calculation.

Ideally, the script should print a few lines reporting its progress through different stages of the input file-set generation and you should receive no errors. In this case a few new files and an `inputs/` directory with additional files should have been created. Specifically:

* command: The file where scripts record the fact that they were executed and with what parameters.
* slurm: Can be used (with minor tweaking) to submit calculations to compute nodes on your HPC.
* summary: Summarizes key information about the system you just created an input file for.
* inputs/datSkl.map: A mapping between the order of atoms in the skeleton file and the structure.dat file.
* inputs/kp-scf.dat: Contains the k-points that will be used for the SCF calculation.
* inputs/kp-pscf.dat: Contains the k-points that will be used for any post-SCF analysis calculations that you run.
* inputs/memory: A rough estimate of the memory requirements of various calculations.
* inputs/olcao.cart-mi: A new skeleton file that lists all atoms (space group 1) with Cartesian coordinates.
* inputs/olcao.fract-mi: A new skeleton file that lists all atoms (space group 1) with fractional coordinates.
* inputs/scfV.dat: The initial guess for the potential function. (Combination of isolated atom potentials.)
* inputs/structure.dat: The lattice vectors and atomic (and potential) coordinates in atomic units.

### Run the `uolcao` script. (uolcao = unified olcao)
After preparing the full OLCAO input file-set with the `makeinput` script, you are now ready to run some calculations using the `uolcao` script. If you are running on a computer that requires use of a queuing system such as Slurm then you can use the `slurm` file that was probably created as a template for your submission. That `slurm` file will have four `uolcao` script execution commands at the bottom. You can then submit the script with `sbatch slurm` or if your computer does not require use of a queuing system you can just submit each `uolcao` command individually and sequentially. Let's run each in sequence and review the results:

#### Density of States
Run `uolcao -dos`.
After a few seconds the job will finish and the directory contents will have changed substantially. You will see a set of files with a "gs_" prefix, there will be an "intermediate" link, some of the files that were in "inputs/" will have been copied to your project directory, etc. Let's consider all the changes.

* If you `cat command`, you will see a record of the commands given so far.
* If you `cat runtime`, you will see a record of the calculation. Let's break that down line by line:
  ** The first line says "gs_pscf+dos-fb-fb----spin=1----". 
