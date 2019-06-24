Perl libraries have typically been the source of the most headaches in a typical OLCAO install. Fortunately, on many machines the necessary libraries are already installed (Lewis and Joey UM System computers) or they can be installed with fairly little effort. If you are working on an high-performance computing (HPC) system that is administered by someone else then you should probably just ask them to install the necessary perl modules (Math::MatrixReal and Inline::C). If the administrators have already installed the perl you may or may not need to use the `modules` program to load them depending on how your administrator set them up. For example, on the Lewis system, one needs to use the commands `module load perl/perl-5.26.2-intel-16.0.2` and `module load perl/perl5lib-intel-16.0.2` before perl and the necessary modules are accessible. On the other hand, no special commands of any kind are needed on Joey.


If you have to do it yourself, then there are two common cases for the installation of Perl libraries: For installing on a personal computer (such as Ubuntu in virtual box) follow Option **A**. For installation on a cluster (i.e., for yourself in your own home directory) follow option **B** below.

##### A) Installation on a personal Linux or OS X machine:

Due to the access to the latest versions of perl and having `sudo` rights, installation of Perl libraries in a personal computer is very straight forward. 

* Enter the command `sudo cpan`.
* If this is the first time that you are running cpan, follow the on-screen instructions to configure cpan. Make sure to select [sudo] when the question of "how to install packages" comes up. This simplifies things down the line.
* Once you are done with configurations, you should see the cpan prompt `>cpan` on your screen
* type `install Inline` (the I in Inline is capital). You should be asked a question about if you want to install `Inline::C`. Press enter. If all goes well, you should see something along the lines of `installation: OK` at the end.
* type `install Math::MatrixReal` to install that library.
* Exit cpan by typing `exit`.
* Check for correct installation by issuing the commands `perl -e "use Math::MatrixReal"`. If you do not see any error messages, you have (probably) successfully installed that module. Proceed to the end of this document for further instructions

##### B) Installation on a cluster or other HPC resources:

If you have the option, it is strongly suggested that you put in a software request ticket to your system administrator asking them to install the perl libraries for you (and everyone else on the system). The libraries that are needed include: Math::MatrixReal and Inline::C. On the UM Lewis computer, you can just use the command `module load perl/perl5lib` to load all the necessary perl modules. You should put that command into your ~/.bash_profile file so that the perl modules are loaded every time you log in.

First, you have to check that you have Perl version 5.8.8 or later. Type `perl -version` to see which version you have. If you have an older version of Perl, then you can install a local copy in many ways. My recommendation is using [Perlbrew](http://perlbrew.pl). make sure to follow all their instructions, and test it by rerunning the command above after you've finished.

Now you are ready to install the perl libraries needed. Follow these steps:

* Download the Inline and MatrixReal libraries. Either click the direct download links [here](https://cpan.metacpan.org/authors/id/S/SI/SISYPHUS/Inline-0.55_02.tar.gz) and [here]https://cpan.metacpan.org/authors/id/L/LE/LETO/Math-MatrixReal-2.12.tar.gz) or visit their pages [here](https://metacpan.org/pod/release/SISYPHUS/Inline-0.55_02/Inline.pod) and [here](https://metacpan.org/pod/release/LETO/Math-MatrixReal-2.12/lib/Math/MatrixReal.pm) and then click on the **tar.gz** link on the left side of each page. (The link is about in the middle. It is the first one in the tools list). You can look for newer versions of these modules and they should also work (one would hope).
* Transfer the so-called tar balls to the cluster, and untar them using `tar -zxvf fileName` where fileName is the name of the file you're trying to untar.
* For each directory created after the untaring process do the following: go to that directory and create a make file using the following command: `perl Makefile.PL PREFIX=$HOME`. The PREFIX=$HOME will make sure that the module is installed in your home directory. Then issue the commands `make` followed by `make install` to actually do the work.
* We now need to add the newly installed libraries on the perl's library path. Go to the .bashrc (or .profile) file in your home directory and add `export PERL5LIB=$HOME/lib/perl5/:$PERL5LIB` to that file. 
* `source .bashrc (or .profile)` and `perl -e "use Math::MatrixReal"` to test the installation.

##### Final checks regardless of method:

* Make sure that the libraries are in the Perl library path: $PERL5LIB. Sometimes they might install to different locations such as `$HOME/perl5` etc. You have to add the **lib** directory in that installation location to the PERL5LIB path as shown above (i.e., `export PERL5LIB=$HOME/perl5/:$PERL5LIB` if $HOME/perl5 is where they were installed).
* After installing Inline::C you will want to make a special `.Inline` directory in your $HOME so that the C programs that are compiled are stored there. If you don't do that, then every new directory where you run any program that uses the Inline code (basically any OLCAO script) will get an annoying `.Inline` directory inside it. In other words, if you do this: `cd $HOME; mkdir .Inline`, then you will have one `.Inline` directory that is used by any script you run in your account otherwise, you will find `.Inline` directories all over the place.
* Verify that the Perl modules are accessible with the following commands: `perl -e "use Math::MatrixReal"` and `perl -e "use Inline::C"`. For MatrixReal, the command should simply return you to the command line prompt (meaning that Perl successfully loaded the module and exited). For Inline::C, the command should produce an error saying that you cannot use Inline::C directly in this way. (That means it was found.) If you don't have the module accessible, then you will get an error that says something along the lines of: "Can't locate Math/MatrixReal.pm in @INC (@INC contains:" followed by a list of directories (which should include whatever you added in $PERL5LIB.