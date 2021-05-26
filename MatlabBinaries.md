# MATLAB MCR binaries #

Binaries of the Toolbox codebase are available in the GitHub repo. They are created by the developer every time a new official version is released.

Compilation of the binaries requires the use of the Matlab Compiler. The building process also recompiles by default the Java interface responsible for database communication and queries. In Linux, the Java code is compiled with OpenJDK (11.0.3+). In Windows, the Java code is compiled with Java Development Kit, version 1.6.0\_45.

The update to the have interface is not strictly necessary at every release, unless one is doing a major/breaking release update (e.g. update of the runtime or matlab versions).

Currently, the **stand-alone application** is compiled with Matlab runtime v95, which is compatible with Matlab R2018b.

## Build script ##

The script to build the binaries - `build.py` - supports the following platforms:

  * Windows 64bit 
  * Linux 64bit 

### runtime requirements

  * Matlab R2018b
  * Matlab runtime v95
  * A Java Development Kit, usually already provided by windows/Matlab (OpenJDK in Linux).
  * Git 2.22+
  * Python 3.6+ and extra libraries installed via ```pip``` (`docopt,boto3,botocore,gitPython`).

### creating a binary

The binary is created by executing the `build.py` script within the architecture arguments within the toolbox root folder.

You may need to configure some environment variables so the script can easily find your MATLAB folders. Particularly in Linux, the matlab compiler will expect the `MATLABPATH` and `MATLABRUNTIMEPATH` variables to contain the matlab folder and runtime respectively.

Hence, in Linux:

```bash
export MATLABPATH=/opt/MATLAB/R2018b/
export MATLABRUNTIMEPATH=/opt/MATLAB/MATLAB_Runtime/v95
cd imos-toolbox
./build.py --arch=glnxa64
```

In windows 10, this is usually not necessary. Hence running:

```
cd imos-toolbox
build.py --arch=win64
```

within the `cmdline.exe` program will start the build job. 

Please note that some paths can be configured as arguments to the build script. See `build.py --help`. 

The script is very verbose and will output some git status, the Matlab compiler (```mcc```) call, and other information. It will also **overwrite** the binary at the root folder of the toolbox.