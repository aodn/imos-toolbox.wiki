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

You may need to configure some environment variables so the script can easily find your MATLAB folders and the matlab compiler. For example, you may need to add the Matlab bin folder (which contains `mcc`) to your path. Check the [toolbox installation instructions](https://github.com/aodn/imos-toolbox/wiki/ToolboxInstallation/_edit#the-matlab-component-runtime) section. Otherwise, the build script also accept some file-path arguments. See `build.py --help`. 

Assuming your path is configured correctly, the binary build is accomplished with a simple call in linux:

```bash
cd imos-toolbox
./build.py --arch=glnxa64
```

In windows 10, this is also very similar and usually need to be executed within a `cmdline.exe` session:

```
cd imos-toolbox
build.py --arch=win64
```

The script is very verbose and will output some git status, the Matlab compiler (```mcc```) call, and other information. Please note that it will also **overwrite** by default the binary at the root folder of the toolbox.