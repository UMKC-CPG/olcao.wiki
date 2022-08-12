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

# Make an "olcao.skl" skeleton file:
Create a directory for Copy the following into a 

