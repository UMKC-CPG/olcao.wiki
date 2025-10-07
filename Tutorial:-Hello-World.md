## Outline of a Typical OLCAO Calculation
1. Make an "olcao.skl" skeleton file by hand or by using a conversion script.
1. Run the "makeinput" script to produce the full set of OLCAO input files.
1. Run the "uolcao" script with any of a number of options to perform specific calculations.
1. Use post-processing scripts to prepare the output for easy plotting in your favorite tool.

***

## Hello World example: Cubic Boron Nitride
### Set up the environment
* Confirm that you followed the [previously given installation instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions) and have set up the environment variables as instructed there.
* Go to the OLCAO directory: `cd $OLCAO_DIR`.
* Make and enter directories for your calculations: `mkdir -p jobs/tutorial/bn/cubic`, `cd jobs/tutorial/bn/cubic`.

### Make an "olcao.skl" skeleton file:
Copy the following (built by hand from information found at the www.crystallography.net Open Crystallography Database(OCD)) into a new olcao.skl file. E.g., use: `cat > olcao.skl` and paste followed by ctrl-d on an empty line to end input. You can also create this file with vim or by making it somewhere else and copying it to this computer.

    title
    'Wyckoff, R. W. G.'
    _publ_section_title
    Second edition. Interscience Publishers, New York, New York
    Note: ZnS structure, sphalerite structure
    _journal_name_full               'Crystal Structures'
    _journal_page_first              85
    _journal_page_last               237
    _journal_volume                  1
    _journal_year                    1963
    end
    cell
    3.615 3.615 3.615 90.0 90.0 90.0
    fract 2
    B 0.00000000 0.00000000 0.00000000
    N 0.25000000 0.25000000 0.25000000
    space 216
    supercell 1 1 1
    full


Most parts are self-explanatory. One tricky part is that the space group name must match a name in the OLCAO space group data base. The database can be found in `$OLCAO_DIR/share/spaceDB`. There, you will find space groups listed two different ways. The actual space group data file has a special ASCII name (with a letter-based differentiation based on the choice of origin, e.g., Pnnn_a vs. Pnnn_b). Each ASCII named space group also has a space group number link pointing to it. I.e., 48_a points to Pnnn_a and 48_b points to Pnnn_b. In the case that a space group has only one form, then there will be no trailing letter (as in the case of space group 216). Space group information was obtained from the [Hypertext Book of Crystallographic Space Group Diagrams and Tables](http://img.chem.ucl.ac.uk/sgp/mainmenu.htm).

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
* inputs/olcao.dat: The primary input file for an OLCAO calculation. Details discussed elsewhere in the future.
* inputs/olcao.fract-mi: A new skeleton file that lists all atoms (space group 1) with fractional coordinates.
* inputs/scfV.dat: The initial guess for the potential function. (Combination of isolated atom potentials.)
* inputs/structure.dat: The lattice vectors and atomic (and potential) coordinates in atomic units.

### Run the `uolcao` script. (uolcao = unified olcao)
After preparing the full OLCAO input file-set with the `makeinput` script, you are now ready to run some calculations using the `uolcao` script. If you are running on a computer that requires use of a queuing system such as Slurm then you can use the `slurm` file that was probably created as a template for your submission. That `slurm` file will have four `uolcao` script execution commands at the bottom. You can then submit the script with `sbatch slurm` or if your computer does not require use of a queuing system you can just submit each `uolcao` command individually and sequentially. Let's run each in sequence and review the results:

#### Density of States: Total, Partial, and the Localization Index
Run `uolcao -dos`.
After a few seconds the job will finish and the directory contents will have changed substantially. You will see a set of files with a "gs_" prefix, there will be an "intermediate" link, some of the files that were in "inputs/" will have been copied to your project directory, etc. Let's consider all the changes.

* You should note that some files were copied out of the `inputs/` directory, specifically: scfV.dat, structure.dat, olcao.dat, kp-scf.dat, and kp-pscf.dat. The idea is that "pristine" versions of these files are kept in `inputs/` while versions that you can mess with are now in your project directory.
* If you `cat command`, you will see a record of the commands given so far.
* If you `cat runtime`, you will see a record of the calculation. Let's break that down line by line:
  * The first line says "gs_pscf+dos-fb-fb----spin=1----". Interpreting the code is not hard after a bit of practice, but there are some subtleties. In t his case, it says that we did a ground state calculation, the density of states was calculated from a post-SCF calculation, that a full basis was used for the SCF calculation that was done prior to the post-SCF, and that a full basis was used for the post-SCF calculation. See the discussion about basis sets for more information about the full basis.
  * The next line records the start time and date.
  * The next line records which specific potential file was used as the initial guess for the SCF calculation.
  * The next group of lines records the amount of real/user/system time that the calculation took.
  * Then the end date and time are recorded.
  * The last thing the script does is print that the program sequence completed.
* You will see a `intermediate` link that, if you `ls -l intermediate` you will see points to a mirror director of your current project directory that has been attached to your personal $OLCAO_TEMP scratch space.
* Subtle difference, if you `ls -l intermediate/`, you will see the contents of that linked scratch directory.
  * If you study it and compare that list to the listing from `ls -l` you will note that many of the files are copies, but that the files inside the intermediate directory have a number at the end of their name. The number is the "unit number" that the OLCAO Fortran programs use to access those files.
  * You will also see some files with "hdf5" as the suffix. These are Hierarchical Data Format version 5 files that contain structured, compressed, binary data inside them. These files contain all the matrices and data structures that were needed for the calculation.
* If you `cat gs_iter-fb.dat` you will see some key results from the iterative SCF calculation. Specifically:
  * Each line represents one cycle of the SCF process (V -> Psi -> rho -> V).
  * The Total Energy is in Hartree.
  * The Convergence is basically the maximum difference between coefficients of the potential function from one iteration to the next.
  * The Electron Error is the degree to which a fitting process succeeded. (The charge density in the form of |Psi|^2 = rho is cast (fitted) into the form of a set of atom centered spherical Gaussian functions. This auxiliary form for the charge matches the form of the potential and significantly speeds up the calculation. The fitting process will not exactly reproduce the total charge. This is the error that must be (and is) corrected.
  * The Occupation Energy is the energy Eigen value of the highest occupied state. Normally, when computing properties, a rigid shift of energy Eigen values is performed that will set the highest occupied state to 0 eV.
* If you `cat gs_enrg-fb.dat` you will see the contributions to the total energy during each SCF cycle. It is split into kinetic, electrostatic, and exchange-correlation.
* The `gs_pscf+dos-fb.out` file is the main "reporting" output file of the calculation you ran. It basically repeats the input, reports any implicitly computed data (e.g., volume of the cell from the given lattice parameters, reciprocal lattice, etc.), and then reports progress through the DOS algorithm. If a calculation fails, you may find errors in this file (actually fort.20 inside intermediate).
* The `gs_dos-fb.t.plot` file contains the total density of states that can be immediately plotted.
* The `gs_dos-gb.p.raw` file contains the partial density of states that you cannot plot immediately. It must first be processed by calling the "makePDOS" script. See details about that script later.
* The `gs_dos-fb.loci.plot` file contains the localization index of the states.

If you want to plot the results that can be immediately plotted (without any post-processing) you have a few options.
* The `plotgraph` script: This is older program. Running it will create a new file called `plotscript` and the immediately run the `gnuplot` program with `plotscript` as the input. The gnuplot program loads quickly and makes a fine, but rough visual. Get help to use it with the `plotgraph -help` command.
* The `plotgraph.py` script: This is a new, python based, program. Running it will create a new file with the name `mplscript.py` by default. This is a matplotlib python script that is automatically run by `plotgraph.py`. This program take a bit more time to run, but makes higher quality figures. Get help to use it with the `plotgraph.py -h` command.
* Another plotting program of your choosing.

Some examples of plotting results with a `.plot` suffix are:
* Using the gnuplot-based `plotgraph` script:
  * `plotgraph gs_dos-fb.t.plot` to show the total density of states.
  * `plotgraph -li gs_dos-fb.loci.plot` to show the localization index.
* Using the pyplot-based `plotgraph.py` script:
  * `plotgraph.py -i gs_dos-fb.t.plot` to show the total density of states.
  * `plotgraph.py -i gs_dos-fb.loci.plot -yi 0 -cma 2 -ym 0.1 -cy "'none'"` to show the localization index as a set of discrete points with y=0 being the minimum, the y-axis step size multiple being 0.1, the marker type starting with the second member of the curve_marks.dat list in `$OLCAO_DIR/share`, the y-axis step size multiple being 0.1, and the curve style type being set to "none".

To plot the `gs_dos-fb.p.raw` partial density of states data, it must first be post-processed by the `makePDOS` script. The first thing to understand about the `gs_dos-fb.p.raw` file is its internal plain-text structure. Feel free to open in a text editor and explore the contents. It contains a short header, followed by a long explicit list of the grid points. After that you will find so-called sequences. Each sequence contains a set of header tags followed by labeled data columns. When the olcao program is executed, a setting in the PDOS_INPUT_DATA stub section of the olcao.dat file will define how the PDOS will be initially decomposed. The, when the makePDOS script is run without any command line arguments, the default behavior will be to create a new PDOS.plot file with one column for each TOTAL column from each sequence. Changing that default behavior requires creation of a control file commonly called, `pdos_control`. Read the `makePDOS -help` output for guidance. If you just want to plot the PDOS data for this tutorial example with default settings, then just run `makePDOS` followed by either `plotgraph -y 2..3 PDOS.plot` or `plotgraph.py -i PDOS.plot -cs 2 -cci 2`.