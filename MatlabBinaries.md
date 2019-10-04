# MATLAB MCR binaries #

Binaries of the Toolbox codebase are available in the GitHub repo. They are created by the developer every time a new official version is released.

Compilation of the binaries requires the use of the Matlab Compiler.

In Linux, the Java code is compiled with the OpenJDK 1.8.0_222 on Linux.
In Windows, the Java code is compiled with Java Development Kit, version 1.6.0\_45.

The **stand-alone application** is compiled with the Matlab Compiler (R2018b) and the Matlab Runtime v96.

## Building script ##

The different standalone binaries need to be built manually for each supported platform :

  * Windows Seven 32bit with Matlab R2018b+ 32bit
  * Windows Seven 64bit with Matlab R2018b+ 64bit
  * Generic Linux 64bit with Matlab R2018b+ 64bit

My native operating system is Ubuntu 14.04. I run the others in VMs with Virtualbox.

The binary is created by executing a python script ``build.py``