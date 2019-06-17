### Overview

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called olcao.skl and a Perl script called makeinput. Other support scripts such as modStruct, vasp2skl, pdb2skl, and nanoTube.py can be used to create olcao.skl files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called olcao, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

Appendix C of the OLCAO book (Wai-Yim Ching, Paul Rulis, "_Electronic Structure Methods for Complex Materials: The Orthogonalized Linear Combination of Atomic Orbitals_", Oxford, UK: Oxford University Press; 2012. Available from: [http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001](http://dx.doi.org/10.1093/acprof:oso/9780199575800.001.0001)) provides considerable guidance and information about the OLCAO program suite. You are strongly encouraged to reference this text while learning about the OLCAO method. However, it should be mentioned that because the book was published in 2012 there are now some discrepancies between the content in the book and the current state of the package. The current Wiki will serve as the authoritative source for information about the OLCAO method and it will endeavor to identify any and all such discrepancies.

### Primary Fortran Programs

Each of the primary Fortran programs is provided with a small set of input files. The most important file is the `olcao.dat` input file which is described at some length in Appendix C of the OLCAO book. The `olcao.dat` file can be divided into a few key sections. The first section describes the atomic orbital basis set, the second section gives the definition of the nuclear and electronic potential, the third (very short) section gives the exchange correlation mesh parameters, and the fourth section provides a series of so-called "stubs". The first stub provides little bits of miscellaneous information that are relevant to multiple OLCAO Fortran programs. The remaining stubs each hold little bits of information that are relevant only to specific individual programs.

#### Setup (SCF)

This program is responsible for computing quantities that are used repeatedly in the Self-Consistent Field (SCF) cycle. The numerical mesh for computing the exchange-correlation energy and potential is produced in setup. Although OLCAO uses atomic orbitals as a basis function for expansion of the solid-state wave function, there is also a second, very important, auxiliary expression that is used to describe the potential function and the charge density. Setup will also compute integrals between the auxiliary functions (except for the influence of term coefficients that are obtained as part of the SCF cycle). Consequently, with each iteration the computation of certain interaction integrals through the auxiliary functions is extremely quick. Finally, setup will compute the two-center overlap, two-center kinetic energy, three-center nuclear-electron, and three-center electron-electron interaction integrals. (Note that the electron-electron integrals are three-center instead of the expected four-center because those integrals serve as the method by which the charge density is cast into the auxiliary functions and the electron-electron interaction in OLCAO is obtained from _that_ expression.)

**SHARED_INPUT_DATA stub**: This is not a stub that is specifically for the setup program. Any information in the SHARED_INPUT_DATA stub is used for setup and is also used by some other Fortran programs. The shared stub information is as follows:

* BASISFUNCTION_AND_ELECTROSTATIC_CUTOFFS: 
* NUM_STATES_TO_USE: There are three numbers for the minimal, full, and extended basis sets. 
* NUM_ELECTRONS: The number of electrons in the system.
* THERMAL_SMEARING_SIGMA__SIGMA_CUTOFF: When populating electronic states this can be used to turn on thermal smearing. If the sigma (first number) is anything other than zero, then it is interpreted as a thermal smearing energy in electron volts. (Common values include ) When turned on, the range of the smearing function is controlled by the sigma cutoff. The default number (11.5) should provide ~99.999%. is used to tell the program to if thermal smearing is turned on performing 
* FERMI_LEVEL_SEARCH_LIMIT:

#### Main (SCF)

This program is responsible for driving the SCF cycle. In principle it is possible to compute all desirable quantities (density of states, bond-order, effective charge, optical properties, etc.) within main after the SCF cycle finishes. In practice, the desirable quantities are often computed separately as a post-SCF calculation. The idea is that one may want to use a different number or distribution of k-points or a different basis set for the post-SCF portion than for the SCF portion. This is certainly the case when computing the symmetric band structure (i.e., the traditional band structure diagrams between high-symmetry points in the Brillouin zone).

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