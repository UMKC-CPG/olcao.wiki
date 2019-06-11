### Programs

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called `olcao.skl` and a Perl script called `makeinput`. Other support scripts such as `modStruct`, `vasp2skl`, `pdb2skl`, and `nanoTube.py` can be used to create `olcao.skl` files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called `olcao`, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

### Directories

The OLCAO Program Suite anticipates a particular directory structure for its operation. The git repository

### Files