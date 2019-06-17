### Overview

The OLCAO Program Suite comprises three parts (input generation, program execution, and results analysis) that all use a command line interface. The input generation component is built around the concept of a minimalistic skeleton input file called olcao.skl and a Perl script called makeinput. Other support scripts such as modStruct, vasp2skl, pdb2skl, and nanoTube.py can be used to create olcao.skl files from other data formats or modify them in systematic ways. The program execution component is built around a Perl script called olcao, which will run a prescribed sequence of Fortran 90 executable programs according to the type of calculation requested. The results analysis component comprises many different Perl and Python scripts and programs for collecting, organizing, and displaying the computed data in a wide variety of ways.

### Fortran Programs

#### Setup (SCF)

This program is responsible for computing quantities that are used repeatedly in the Self-Consistent Field (SCF) cycle. The numerical mesh for computing the exchange-correlation energy and potential is produced in setup. Although OLCAO uses atomic orbitals as a basis function for expansion of the solid-state wave function, there is also a second, very important, auxiliary expression that is used to describe the potential function and the charge density. Setup will also compute integrals between the auxiliary functions (except for the influence of term coefficients that are obtained as part of the SCF cycle). Consequently, with each iteration the computation of certain interaction integrals through the auxiliary functions is extremely quick. Finally, setup will compute the two-center overlap, two-center kinetic energy, three-center nuclear-electron, and three-center electron-electron interaction integrals. (Note that the electron-electron integrals are three-center instead of the expected four-center because those integrals serve as the method by which the charge density is cast into the auxiliary functions and the electron-electron interaction in OLCAO is obtained from _that_ expression.)

#### Main (SCF)

This program is responsible for driving the SCF cycle. In principle it is possible to compute all desirable quantities (density of states, bond-order, effective charge, optical properties, etc.) within main after the SCF cycle finishes. In practice, the desirable quantities are often computed separately as a post-SCF calculation. The idea is that one may want to use a different number or distribution of k-points or a different basis set for the post-SCF portion than for the SCF portion. This is certainly the case when computing the symmetric band structure (i.e., the traditional band structure diagrams between high-symmetry points in the Brillouin zone).

#### Intg (Post-SCF)

This program will compute all of the same integrals (overlap, kinetic energy, nuclear-electron, and electron-electron) that are computed in setup. Interestingly, the most time-consuming integral (three-center electron-electron) can be performed with a much more efficient algorithm in this program _because the electronic potential coefficients are already known_. The electronic potential coefficients were either computed already from the SCF cycle or they are being provided through some other means as input to intg (perhaps from a reasonable guess). Further, because there is no need to perform an SCF cycle the data storage requirements are also substantially reduced. (All of the integral matrices except the overlap can be added on top of each other instead of needing to be stored separately as in main.) Combining these traits, it should be observed that a non-SCF OLCAO calculation can be performed very quickly and that the results (while not of very high accuracy) are likely to be a reasonable representation of the electronic structure.

#### Band (Post-SCF)



#### PDOS (Post-SCF)

#### Bond (Post-SCF)

#### Optc (Post-SCF)

#### Wave (Post-SCF)

### Scripts