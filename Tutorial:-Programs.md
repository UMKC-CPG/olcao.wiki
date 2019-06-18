### Overview

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called olcao.skl and a Perl script called makeinput. Other support scripts such as modStruct, vasp2skl, pdb2skl, and nanoTube.py can be used to create olcao.skl files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called olcao, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

Appendix C of the OLCAO book (Wai-Yim Ching, Paul Rulis, "_Electronic Structure Methods for Complex Materials: The Orthogonalized Linear Combination of Atomic Orbitals_", Oxford, UK: Oxford University Press; 2012. Available from: [http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001](http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001)) provides considerable guidance and information about the OLCAO program suite. You are strongly encouraged to reference this text while learning about the OLCAO method. However, it should be mentioned that because the book was published in 2012 there are now some discrepancies between the content in the book and the current state of the package. The current Wiki will serve as the authoritative source for information about the OLCAO method and it will endeavor to identify any and all such discrepancies.

### Primary Fortran Programs

Each of the primary Fortran programs is provided with a small set of input files. The most important file is the `olcao.dat` input file which is described at some length in Appendix C of the OLCAO book. The `olcao.dat` file can be divided into a few key sections. The first section describes the atomic orbital basis set, the second section gives the definition of the nuclear and electronic potential, the third (very short) section gives the exchange correlation mesh parameters, and the fourth section provides a series of so-called "stubs". The first stub provides little bits of miscellaneous information that are relevant to multiple OLCAO Fortran programs. The remaining stubs each hold little bits of information that are relevant only to specific individual programs.

#### Setup (SCF)

This program is responsible for computing quantities that are used repeatedly in the Self-Consistent Field (SCF) cycle. The numerical mesh for computing the exchange-correlation energy and potential is produced in setup. Although OLCAO uses atomic orbitals as a basis function for expansion of the solid-state wave function, there is also a second, very important, auxiliary expression that is used to describe the potential function and the charge density. Setup will also compute integrals between the auxiliary functions (except for the influence of term coefficients that are obtained as part of the SCF cycle). Consequently, with each iteration the computation of certain interaction integrals through the auxiliary functions is extremely quick. Finally, setup will compute the two-center overlap, two-center kinetic energy, three-center nuclear-electron, and three-center electron-electron interaction integrals. (Note that the electron-electron integrals are three-center instead of the expected four-center because those integrals serve as the method by which the charge density is cast into the auxiliary functions and the electron-electron interaction in OLCAO is obtained from _that_ expression.)

**SHARED_INPUT_DATA stub**: This is not a stub that is specifically for the setup program. Any information in the SHARED_INPUT_DATA stub is used for setup and is also used by some other Fortran programs. The shared stub information is as follows:

* BASISFUNCTION_AND_ELECTROSTATIC_CUTOFFS: These numbers represent the minimum value of an integral before it will be written off as negligible. The first number is for atomic orbital basis function integrals and the second is for auxiliary function integrals.
* NUM_STATES_TO_USE: There are three numbers for the minimal, full, and extended basis sets. The default values are computed as being equal to 2.5 times the number of electrons in the system. This number can be modified with the -statefactor command line parameter which is used to change the 2.5.
* NUM_ELECTRONS: The number of electrons in the system. This is governed by the number of atoms of each type of element.
* THERMAL_SMEARING_SIGMA__SIGMA_CUTOFF: When populating electronic states this can be used to turn on thermal smearing. If the sigma (first number, given in eV) is anything other than zero, then it is interpreted as a thermal smearing energy. (Conversion to Kelvin can be done via multiplication by 11604.505 if you want to know the temperature of the energy (in eV) that you provide as input. Common values include 0.025, 0.005, 0.5, and 1.0 which convert to ~290K, ~580K, ~5800K, and ~11600K) When turned on, the maximum range over which smearing will extend is controlled by the sigma cutoff (given in eV). The default number (11.5) should provide ~99.999%. is used to tell the program to if thermal smearing is turned on performing 
* FERMI_LEVEL_SEARCH_LIMIT: This is used to set boundaries on the search for the Fermi level when using thermal smearing. The given quantity as a default is adequate for all practical purposes.

#### Main (SCF)

This program is responsible for driving the SCF cycle. In principle it is possible to compute all desirable quantities (density of states, bond-order, effective charge, optical properties, etc.) within main after the SCF cycle finishes. In practice, the desirable quantities are often computed separately as a post-SCF calculation. The idea is that one may want to use a different number or distribution of k-points or a different basis set for the post-SCF portion than for the SCF portion. This is certainly the case when computing the symmetric band structure (i.e., the traditional band structure diagrams between high-symmetry points in the Brillouin zone).

**MAIN_INPUT_DATA stub**: This stub is specifically for the main program. The main stub information is as follows:

* LAST_ITERATION: If the SCF cycle fails to converge within this many iterations, then the SCF process is halted. Note importantly though that the program does not die so as to halt any further computation. I.e., even if it fails to converge the rest of the calculations (e.g., DOS, optical properties, etc.) will still be performed.
* CONVERGENCE_TEST: This is the criterion by which the SCF process is determined to have converged or not converged. If there are no terms in the potential function that change by more than this amount, then the system is said to have converged.
* XC_CODE: Consult the numbers in the $OLCAO_DIR/share/xc_code.dat file. A different exchange correlation functional will be used depending on the number that you select from that file. If the functional is spin polarized, then a spin-polarized calculation will be performed. If the functional is relativistic, then a relativistic calculation will be performed.
* FEEDBACK_LEVEL: The number of previous iterations of the SCF cycle that are used to inform the next step. This can be any integer number but experience has shown that the default value of 2 tends to work best.
* RELAXATION_FACTOR: This may also be understood as a mixing ratio between the current iteration and the next guess. The default behavior is to use a weighting factor of 0.8 on the current set of potential coefficients and a weighting factor of 0.2 on the proposed next guess for the potential coefficients.
* EACH_ITER_FLAGS__TDOS: If one wants to study the SCF process itself by computing additional information upon each iteration, then it is possible to set flags here to do that. Currently, it is only possible to compute the TDOS with each iteration. Setting this value to 1 will request that a TDOS curve be produced with each iteration.
* PLUSUJ_FORM__NUM_ITEMS: In the even that one would like to add an on-site Coulomb term, then this is how it is turned on. The first number is used to indicate whether independent U and J terms will be given to individual atoms, to groups of atoms identified by their type, or to groups of atoms identified by their elemental designation. The second number expresses how many of those groups there will be.
* IS__U__J: If the NUM_ITEMS portion of the previous tag is non-zero, then

#### Intg (Post-SCF)

This program will compute all of the same integrals (overlap, kinetic energy, nuclear-electron, and electron-electron) that are computed in setup. Interestingly, the most time-consuming integral (three-center electron-electron) can be performed with a much more efficient algorithm in this program _because the electronic potential coefficients are already known_. The electronic potential coefficients were either computed already from the SCF cycle or they are being provided through some other means as input to intg (perhaps from a reasonable guess). Then, because there is no need to perform an SCF cycle the data storage requirements are also substantially reduced. (All of the integral matrices except the overlap can be added on top of each other instead of needing to be stored separately as in main.) Further, the integral matrix elements are computed only up until the k-point shift needs to be applied. Combining these traits, it should be observed that a non-SCF OLCAO calculation can be performed very quickly and that the results (while not of _very_ high accuracy) are likely to be a reasonable representation of the electronic structure.

#### Band (Post-SCF)

This program solves the eigenvalue problem (H Psi = Lambda S Psi; where H is the Hamiltonian matrix computed from intg as the sum of the kinetic energy, nuclear-electron, and electron-electron matrices, S is the overlap matrix, Psi is the wave function (eigenvectors), and Lambda is the eigenvalues. The solution is obtained one k-point at a time so that the memory requirements are also fairly minimal. It should be noted that because the intg program produced k-point independent matrix elements the k-point shift must first be applied in band before the eigenvalue problem can be solved. The benefit of this is that practically any number of k-points can be computed and they can be different than any ones that might have been used in an associated SCF (setup + main) calculation.

The band program produces the energy eigenvalues, the wave function state eigenvectors, and also produces matrix elements from the overlap orthogonalization process that can be used for later orthogonalization of momentum matrices or other matrices if needed.

#### PDOS (Post-SCF)

This program is used to compute the total and partial density of states. 

#### Bond (Post-SCF)

#### Optc (Post-SCF)

#### Wave (Post-SCF)

### Scripts