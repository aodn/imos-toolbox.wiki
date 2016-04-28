

# MATLAB MCR binaries #

Binaries of the Toolbox codebase are available in the GitHub repo. They are created by the developper everytime a new official version is released.

Compilation of the binaries requires use of the Matlab Compiler.

The Java code is compiled with the Sun Java Development Kit, version 1.6.0\_45.

The matlab code is compiled with the Matlab Compiler, version 4.18 (R2012b).

## Building script ##

The different standalone binaries need to be built manually for each supported platform :

  * Windows Seven 32bit with Matlab R2012b 32bit
  * Windows Seven 64bit with Matlab R2012b 64bit
  * Linux Ubuntu 14.04 64bit with Matlab R2012b 64bit

My native operating system is the Ubuntu 14.04. I run the others in VMs with Virtualbox.

The binary is created when executing buildBinaries.bat or buildBinaries.sh which runs a Python buidBinaries.py script:

Finally the newly created binary has to be included in a commit and pushed to GitHub.
