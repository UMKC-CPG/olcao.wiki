## Overview

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called olcao.skl and a Perl script called makeinput. Other support scripts such as modStruct, vasp2skl, pdb2skl, and nanoTube.py can be used to create olcao.skl files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called olcao, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

Appendix C of the OLCAO book (Wai-Yim Ching, Paul Rulis, "_Electronic Structure Methods for Complex Materials: The Orthogonalized Linear Combination of Atomic Orbitals_", Oxford, UK: Oxford University Press; 2012. Available from: [http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001](http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001)) provides considerable guidance and information about the OLCAO program suite. You are strongly encouraged to reference this text while learning about the OLCAO method. However, it should be mentioned that because the book was published in 2012 there are now some discrepancies between the content in the book and the current state of the package. This Wiki will serve as the authoritative source for information about the OLCAO method and it will endeavor to identify any and all such discrepancies.

## Primary Fortran Programs

Each of the primary Fortran programs is provided with a small set of input files. The most important file is the `olcao.dat` input file which is described at some length in Appendix C of the OLCAO book. The `olcao.dat` file can be divided into a few key sections. The first section describes the atomic orbital basis set, the second section gives the definition of the nuclear and electronic potential, the third (very short) section gives the exchange correlation mesh parameters, and the fourth section provides a series of so-called "stubs". The first stub provides little bits of miscellaneous information that are relevant to multiple OLCAO Fortran programs. The remaining stubs each hold little bits of information that are relevant only to specific individual programs.

#### Setup (SCF)

This program is responsible for computing quantities that are used repeatedly in the Self-Consistent Field (SCF) cycle. The numerical mesh for computing the exchange-correlation energy and potential is produced in setup. Although OLCAO uses atomic orbitals as a basis function for expansion of the solid-state wave function, there is also a second, very important, auxiliary expression that is used to describe the potential function and the charge density. Setup will also compute integrals between the auxiliary functions (except for the influence of term coefficients that are obtained as part of the SCF cycle). Consequently, with each iteration the computation of certain interaction integrals through the auxiliary functions is extremely quick. Finally, setup will compute the two-center overlap, two-center kinetic energy, three-center nuclear-electron, and three-center electron-electron interaction integrals. (Note that the electron-electron integrals are three-center instead of the expected four-center because those integrals serve as the method by which the charge density is cast into the auxiliary functions and the electron-electron interaction in OLCAO is obtained from _that_ expression.)

**Command line parameters for setup**:
* Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.

**SHARED_INPUT_DATA stub**: This is not a stub that is specifically for the setup program. Any information in the SHARED_INPUT_DATA stub is used for setup and is also used by some other Fortran programs. The shared stub information is as follows:

* BASISFUNCTION_AND_ELECTROSTATIC_CUTOFFS: These numbers represent the minimum value of an integral before it will be written off as negligible. The first number is for atomic orbital basis function integrals and the second is for auxiliary function integrals.
* NUM_STATES_TO_USE: There are three numbers for the minimal, full, and extended basis sets. The default values are computed as being equal to 2.5 times the number of electrons in the system. This number can be modified with the -statefactor command line parameter which is used to change the 2.5.
* NUM_ELECTRONS: The number of electrons in the system. This is governed by the number of atoms of each type of element.
* THERMAL_SMEARING_SIGMA__SIGMA_CUTOFF: When populating electronic states this can be used to turn on thermal smearing. If the sigma (first number, given in eV) is anything other than zero, then it is interpreted as a thermal smearing energy. (Conversion to Kelvin can be done via multiplication by 11604.505 if you want to know the temperature of the energy (in eV) that you provide as input. Common values include 0.025, 0.005, 0.5, and 1.0 which convert to ~290K, ~580K, ~5800K, and ~11600K) When turned on, the maximum range over which smearing will extend is controlled by the sigma cutoff (given in eV). The default number (11.5) should provide ~99.999%. is used to tell the program to if thermal smearing is turned on performing 
* FERMI_LEVEL_SEARCH_LIMIT: This is used to set boundaries on the search for the Fermi level when using thermal smearing. The given quantity as a default is adequate for all practical purposes.

#### Main (SCF)

This program is responsible for driving the SCF cycle. In principle it is possible to compute all desirable quantities (density of states, bond-order, effective charge, optical properties, etc.) within main after the SCF cycle finishes. In practice, the desirable quantities are often computed separately as a post-SCF calculation. The idea is that one may want to use a different number or distribution of k-points or a different basis set for the post-SCF portion than for the SCF portion. This is certainly the case when computing the symmetric band structure (i.e., the traditional band structure diagrams between high-symmetry points in the Brillouin zone).

**Command line parameters for main**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* excitedQN: Two integer code used to indicate which (if any) orbitals of the core orbitals in the system should be considered for electron excitation. For the first number (0,1,2,3,4,...) implies (ground state, K, L, M, N, ...) for the n quantum number. (The ground state zero is the default and it implies no excitation.) For the second number (0,1,2,3,...) implies (s, p, d, f, ...) type orbital excitation. NOTE: the input file must be prepared such that one (and only one) atom has its core basis functions included (i.e., not orthogonalized) for this excitation to have any meaning.
* doDOS: (0,1) = (do not,do) compute the density of states within main following the end of the SCF cycle.
* doBond: (0,1) = (do not,do) compute the bond order and effective charge within main following the end of the SCF cycle.

**MAIN_INPUT_DATA stub**: This stub is specifically for the main program. The main stub information is as follows:

* LAST_ITERATION: If the SCF cycle fails to converge within this many iterations, then the SCF process is halted. Note importantly though that the program does not die so as to halt any further computation. I.e., even if it fails to converge the rest of the calculations (e.g., DOS, optical properties, etc.) will still be performed.
* CONVERGENCE_TEST: This is the criterion by which the SCF process is determined to have converged or not converged. If there are no terms in the potential function that change by more than this amount, then the system is said to have converged.
* XC_CODE: Consult the numbers in the $OLCAO_DIR/share/xc_code.dat file. A different exchange correlation functional will be used depending on the number that you select from that file. If the functional is spin polarized, then a spin-polarized calculation will be performed. If the functional is relativistic, then a relativistic calculation will be performed.
* FEEDBACK_LEVEL: The number of previous iterations of the SCF cycle that are used to inform the next step. This can be any integer number but experience has shown that the default value of 2 tends to work best.
* RELAXATION_FACTOR: This may also be understood as a mixing ratio between the current iteration and the next guess. The default behavior is to use a weighting factor of 0.8 on the current set of potential coefficients and a weighting factor of 0.2 on the proposed next guess for the potential coefficients.
* EACH_ITER_FLAGS__TDOS: If one wants to study the SCF process itself by computing additional information upon each iteration, then it is possible to set flags here to do that. Currently, it is only possible to compute the TDOS with each iteration. Setting this value to 1 will request that a TDOS curve be produced with each iteration.
* PLUSUJ_FORM__NUM_ITEMS: In the even that one would like to add an on-site Coulomb term, then this is how it is turned on. The first number is used to indicate whether independent U and J terms will be given to individual atoms, to groups of atoms identified by their type, or to groups of atoms identified by their elemental designation. The second number expresses how many of those groups there will be.
* ID__U__J: If the NUM_ITEMS portion of the previous tag is non-zero, then the next NUM_ITEMS lines after this tag should contain the following triads of numbers: (1) an ID number that is equal to an atom number if the on-site targets are identified by atom or by one of the numbers in the ATOM_TYPE_ID__SEQUENTIAL_NUMBER tag in the `olcao.dat` file (first number for element ID, last number for type ID); (2) the Hubbard U value in eV; (3) the Hund J value in eV.
* NUM_SPLIT_TYPES__DEFAULT_SPLIT: When a spin polarized calculation is performed an initial "kick" is used to separate the up and down charge densities. The default numbers here are 0 for the NUM_SPLIT_TYPES and 0.01 for the DEFAULT_SPLIT. This selection applies a uniform kick to all atoms of each type (only during the first iteration of a spin-polarized calculation). The kick shifts 1% of the charge into a polarized state, meaning that the difference between the up and down charge density is equal to 1% of the total charge density. If the NUM_SPLIT_TYPES is non-zero then the kick magnitude given by DEFAULT_SPLIT is first applied to all types and then the next tag is used to permit special kick magnitudes to select atomic types.
* TYPE_ID__SPIN_SPLIT_FACTOR: The number given for NUM_SPLIT_TYPES in the previous tag indicates the number of lines that should follow this tag. For each line, the type ID that should have a non-default spin kick is given as the first number and then the kick factor is given as the second number on each line. The kick factor should be a number between -1.0 and 1.0.

#### Intg (Post-SCF)

This program will compute all of the same integrals (overlap, kinetic energy, nuclear-electron, and electron-electron) that are computed in setup. Interestingly, the most time-consuming integral (three-center electron-electron) can be performed with a much more efficient algorithm in this program _because the electronic potential coefficients are already known_. The electronic potential coefficients were either computed already from the SCF cycle or they are being provided through some other means as input to intg (perhaps from a reasonable guess). Then, because there is no need to perform an SCF cycle the data storage requirements are also substantially reduced. (All of the integral matrices except the overlap can be added on top of each other instead of needing to be stored separately as in main.) Further, the integral matrix elements are computed only up until the k-point shift needs to be applied. Combining these traits, it should be observed that a non-SCF OLCAO calculation can be performed very quickly and that the results (while not of _very_ high accuracy) are likely to be a reasonable representation of the electronic structure.

**Command line parameters for intg**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* doMOME: (0,1) = (do not,do) compute the momentum matrix elements within intg at this time. If selected, then all of the usual integrals are computed first and then the momentum matrix elements are computed _in addition_ to those integrals.

**Integrals stub**: There is no stub in the `olcao.dat` file that is specifically for the intg program.

#### Band (Post-SCF)

This program solves the eigenvalue problem (H Psi = Lambda S Psi; where H is the Hamiltonian matrix computed from intg as the sum of the kinetic energy, nuclear-electron, and electron-electron matrices, S is the overlap matrix, Psi is the wave function (eigenvectors), and Lambda is the eigenvalues. The solution is obtained one k-point at a time so that the memory requirements are also fairly minimal. It should be noted that because the intg program produced k-point independent matrix elements the k-point shift must first be applied in band before the eigenvalue problem can be solved. The benefit of this is that practically any number of k-points can be computed and they can be different than any ones that might have been used in an associated SCF (setup + main) calculation.

The band program is typically used for two different purposes:
* In the first case, a normal k-point mesh structure (e.g., Monkhorst-Pack) is provided via a separate input file. Then, this program will be used to compute the state energies (eigenvalues), the wave function statevectors (eigenvectors), and also the matrix elements from the overlap orthogonalization process that can be used for later orthogonalization of momentum matrices or other matrices if needed.
* In the second case, the k-points provided by the separate input file are ignored and a new set of k-points is generated based on instructions given in a stub of the `olcao.dat` file (see below). This new set of k-points is used to compute only the state energies (eigenvalues) so as to assemble a symmetric band structure diagram. (In future work, the eigenvectors may again be computed (optionally) so as to permit decomposition of the symmetric band structure according to 

**Command line parameters for band**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* doSYBD: (0,1) = (do not,do) compute the symmetric band structure within band. If this option is turned off, then a standard band structure is computed on a given k-point mesh. If this option is turned on, then the symmetric band structure is computed according to the SYBD_INPUT_DATA stub discussed below.

**Band stub**: There is no stub in the `olcao.dat` file that is specifically for the band program.

**SYBD_INPUT_DATA stub**: This stub is specifically for the situation where the band program is being used to compute the symmetric band structure.
* The first line after the above tag requires three integer numbers: (1) the number of special high-symmetry k-points that will serve as vertices in a k-point path through the Brillouin zone; (2) the number of k-points that will be used to fill in the space between the vertices (i.e., the number of actual points on the path); and (3) a (0,1) flag that is used to indicate whether the coordinates for the high-symmetry k-points will be expressed in (ABC fractional, XYZ Cartesian) coordinates.
* The next set of lines (equal in number to the number of special high-symmetry k-points) will contain coordinates of the high-symmetry k-points in either ABC fractional or XYZ Cartesian as determined previously. In any case, the coordinates are for points within reciprocal space and are not real space coordinates.

#### DOS (Post-SCF)

This program is used to compute the total and partial density of states.

**Command line parameters for dos**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* excitedQN: Two integer code used to indicate which (if any) orbitals of the core orbitals in the system should be considered for electron excitation. For the first number (0,1,2,3,4,...) implies (ground state, K, L, M, N, ...) for the n quantum number. (The ground state zero is the default and it implies no excitation.) For the second number (0,1,2,3,...) implies (s, p, d, f, ...) type orbital excitation. NOTE: the input file must be prepared such that one (and only one) atom has its core basis functions included (i.e., not orthogonalized) for this excitation to have any meaning.

**DOS_INPUT_DATA stub**: This stub is specifically for the dos program. The dos stub information is described here on a line-by-line basis:
* DOS Energy Delta and Sigma broadening: The first number is a real number with a default value of 0.01 that represents the width of the energy bucket (in eV) that is used to accumulate a DOS histogram. The second number is a real number with default value of 0.1 that represents the full width at half the maximum height (FWHM) (in eV) of the Gaussian function that will be convoluted with the DOS data so as to broaden them.
* The minimum energy and maximum energy for which to produce DOS output data. (Default values are -30.0 and 30.0.)
* Partial DOS (PDOS) output control code: The options are (0,1,2,3) which correspond to (PDOS according to types, the total DOS of each atom, the DOS of each atom broken down according to n and l quantum numbers, and the DOS of each atom broken down according to n, l, and m quantum numbers). The default value is zero.

#### Bond (Post-SCF)

This program is used to compute bond orders (strengths of bonds between atoms) and effective charges on individual atoms.

**Command line parameters for bond**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* excitedQN: Two integer code used to indicate which (if any) orbitals of the core orbitals in the system should be considered for electron excitation. For the first number (0,1,2,3,4,...) implies (ground state, K, L, M, N, ...) for the n quantum number. (The ground state zero is the default and it implies no excitation.) For the second number (0,1,2,3,...) implies (s, p, d, f, ...) type orbital excitation. NOTE: the input file must be prepared such that one (and only one) atom has its core basis functions included (i.e., not orthogonalized) for this excitation to have any meaning.

**BOND_INPUT_DATA stub**: This stub is specifically for the bond program. The bond stub information is described here on a line-by-line basis:
* Maximum bond length: A real number that is used to define a cutoff beyond which bonds will not be looked for. The current default value is 3.5 angstroms.
* BOND Energy Delta and Sigma broadening: These values only have meaning if an excited quantum number was also provided on the command line. In that case an energy-dependent bond order calculation is performed for bonds involving the excited atom. The first number is a real number with a default value of 0.01 that represents the width of the energy bucket (in eV) that is used to accumulate quantities in an energy-dependent bond order. The second number is a real number with default value of 0.1 that represents the full width at half the maximum height (FWHM) (in eV) of the Gaussian function that will be convoluted with the energy-dependent bond order data so as to broaden them.
* The minimum energy and maximum energy for which to produce energy-dependent bond order data. (Default values are -30.0 and 30.0.)
* A (0,1) flag for requesting that the (new,old) style of data output be used. The old style is a bit more human readable, but the new style is more easily read by a computer program. Thus, the new style is integrated with other scripts.
* A (0,1) flag for turning (off,on) a calculation that seeks to find and quantify any possible three-center bonds.
* Maximum number of neighbor atoms: a single integer number that limits the number of bonds that a single atom can be considered to have. The default value is 20.

#### Optc (Post-SCF)

This program is used to compute a wide variety of spectral properties including valence band optical and core-level (XANES/ELNES) as well as other types of properties such as the energy-dependent electrical conductivity (Sigma(E)).

**Command line parameters for optc**:
* basisCode: Single integer code used to indicate the type of basis set to use. 1 = Minimal Basis,  2 = Full Basis,  3 = Extended Basis.
* State set: A single integer code (0,1,2) used to indicate what types of states to consider transitions between from the options of (valence band optical, core-level, and Sigma(E)). Essentially, this option defines what type of calculation this program will perform.
* excitedQN: Two integer code used to indicate which (if any) orbitals of the core orbitals in the system should be considered for electron excitation. For the first number (0,1,2,3,4,...) implies (ground state, K, L, M, N, ...) for the n quantum number. (The ground state zero is the default and it implies no excitation.) For the second number (0,1,2,3,...) implies (s, p, d, f, ...) type orbital excitation. NOTE: the input file must be prepared such that one (and only one) atom has its core basis functions included (i.e., not orthogonalized) for this excitation to have any meaning.
* serialXYZ: A flag (0,1) used to indicate that the x, y, and z axial components of any spectral transitions should be computed (serially,simultaneously) with regard to the computer memory needed and the algorithm used. (I.e., a serial calculation will allocate space to do one axis at a time while a simultaneous calculation will allocate space to do all three axes at the same time.) The simultaneous method is faster but more memory intensive.

There are three sets of stub data for this program corresponding to each of the different types of calculations that the program can perform. There is a stub for the core-level spectral calculations (called the photo-absorption cross section calculations, or PACS calculations for XANES/ELNES), a stub for the valence band optical properties calculation (OPTC, real and imaginary dielectric functions), and a stub for the energy-dependent conductivity (SIGE, Sigma(E)) calculation.

**PACS_INPUT_DATA stub**: This stub is specifically for the PACS calculation within the optc program. As a note, it is important to know that a typical PACS calculation The PACS stub information is described here on a line-by-line basis:
* Excited atom number: A single integer number that identifies the atom number of the atom with its core orbital basis functions included (i.e., not orthogonalized out).
* PACS Energy Delta and Sigma broadening: These values only have meaning if an excited quantum number was also provided on the command line. In that case an PACS calculation is performed within the optc program. The first number is a real number with a default value of 0.01 that represents the width of the energy bucket (in eV) that is used to accumulate quantities in the XANES/ELNES PACS spectrum. The second number is a real number with default value of 0.5 that represents the full width at half the maximum height (FWHM) (in eV) of the Gaussian function that will be convoluted with the XANES/ELNES PACS data so as to broaden them.
* Energy range control: Instead of plotting spectra over an explicitly defined range as is done for the valence band optical spectra (e.g., 0eV to +45eV) the PACS spectra are plotted from just before the energy onset up to some limit. The energy onset is a function of the element and orbital targeted for excitation. Two real numbers are provided here which define that range. The first number is the onset energy slack in eV (defaults to 5eV). This is the number of eV _before_ the onset that the data will include. (Normally this data is mostly filled with zeros, but is makes for a better looking plot.) The second number is the amount of energy beyond the lowest value of the slack energy for which any transitions will be computed (defaults to 50eV).
* Number of potentially excitable core orbitals: A single integer number that defines the number of core orbitals that the target atom could be considered for excitation in this calculation. This number also defines the number of additional "excited orbital" lines that will be sought in the PACS stub.
* Excitable orbital list: 

#### Wave (Post-SCF)

## Scripts