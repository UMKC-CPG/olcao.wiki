## Outline of a Typical OLCAO Calculation
1. Make an "olcao.skl" skeleton file by hand or by using a conversion script.
1. Run the "makeinput" script to produce the full set of OLCAO input files.
1. Run the "olcao" script with any of a number of options to perform specific calculations.
1. Use post-processing scripts to prepare the output for easy plotting in your favorite tool.

***

## Hello World example
### Set up the environment
* Confirm that you followed the [previously given installation instructions](https://github.com/UMKC-CPG/olcao/wiki/General-Installation-(and-update)-Instructions) and have set up the environment variables as instructed there.
* Go to the OLCAO directory: `cd $OLCAO_DIR`.
* Make and enter directories for your calculations: `mkdir -p jobs\tutorial\diamond`, `cd jobs\tutorial\diamond`.

### Make an "olcao.skl" skeleton file:
Copy the following (built by hand from information found at the www.crystallography.net Open Crystallography Database(OCD)) into a new olcao.skl file. E.g., use: `cat > olcao.skl` and paste.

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

Most parts are self-explanatory. Some tricky parts are that the space group name must match a name in the OLCAO space group data base that can be found in `$OLCAO_DIR/share/spaceDB`. There, you will find space groups listed by special ASCII name and number (with letter-based differentiation based on the choice of origin). Space group information was obtained from the [Hypertext Book of Crystallographic Space Group Diagrams and Tables](http://img.chem.ucl.ac.uk/sgp/mainmenu.htm).