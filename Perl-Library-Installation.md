Perl libraries have typically been the source of the most headache in a typical OLCAO install, typically due to the usage of very old versions of Perl on most clusters or HPC resources. Luckily, we have developed workarounds for most of the common issues.

##### Installation on a personal Linux or OS X machine

Due to the access to the latest versions of perl and having `sudo` rights, installation of Perl libraries in a personal computer is very straight forward. 

* Enter the command `sudo cpan`
* If this is the first time you're running cpan, follow the instructions on screen to configure cpan. Make sure to select [sudo] when the question of "how to install packages" comes up. This simplifies things down the line.
* Once you are done with configurations, you should see the cpan prompt `>cpan` on your screen
* type `install Inline` (the I in Inline is capital). You should be asked a question about if you want to install `Inline::C`. Press enter. If all goes well, you should see something along the lines of `installation: OK` at the end.
* type `install Math::MatrixReal` to install that library.
* Exit cpan by typing `exit`.
* Check for correct installation by issuing the commands `perl -e "use Math::MatrixReal"`. If you do not see any error messages, you have successfully installed that module. 

##### Installation on a cluster or other HPC resources

coming soon.