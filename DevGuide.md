This section provides information for toolbox developers in terms of the development process, how to test, and how to perform a toolbox release.

## The development process

On a feature scale basis, the IMOS toolbox is not a *toolbox* per se, but a GUI application and some functionality cannot be easily decoupled with the GUI. Hence, development has to happen on several fronts, including functional scope testing, I/O between components, and GUI behaviour.

Apart from functional scope testing, most of the development debugging is focused on making sure the components are couple correctly - metadata and data are stored and available with the right names/locations - and the GUI can operate with hiccups.

In terms of function testing, the toolbox is currently in a transitional state. The codebase had limited testing capabilities, but testing had increased and extra tools are now available to allow a test-driven development and to easily write tests. 

Currently, most of the tests are or within the `<imos_toolbox_root_folder>/test` or within the help of individual functions. It is highly recommended that you develop code writing tests, particularly writing the tests first. This way, the task at hand is just writing code that passes the test. This is not bullet-proof but ensures minimal testing is available and promote synchronized documentation, particularly if you are using `testDocstring` (see below).

Obviously, most of the GUI features cannot be tested automatically. Moreover, some interactions are hard to debug given the limited capability of some stateless closures. Hence, manual GUI testing is, most of the time, always required. In other terms, side effects in the GUI are quite common, so see below for more tips on GUI debugging and testing.

### Coding rules and Suggested conventions

* We assume newlines is `LF` terminated  (Linux) instead of `CRLF` (windows).
* Indentation is by four spaces, no tabs, without extra leading or ending whitespaces.
* A function file body doesn't need to indent itself below the function declaration.
* A class file needs to indent itself for all functions and methods.
* There is no need to include a license block in the source of every file.

File name conventions:

* We use camelCase with the first letter lowercase for Top-level functions. Examples are: `mainWindow,depthPP,workhorseParse`.
* Toolboxes functions are named in snake_case style. Examples are: `IMOS.get_data,IMOS.resolve.imos_type,TeledyneADCP.find_teledyne_datasets`.
* A function file doesn't need to indent itself below the function declaration.
* A class file needs to indent itself below the function declaration.
* A function/class doesn't need a license block.

TODO: cleanup above.

### Fixing stuff




### Recommendations, Tips and Tricks

* Use Test-Driven Development.
* Use the documentation template below for all functions and all classes.
* Write function/toolboxes tests as docstrings.
* Use functions/toolboxes for stateless jobs.
* Write classes/objects/UI tests as `xunit` tests.
* Use classes for stateful tasks (UI mostly).
* Try to use conventionalcommits. This will make the changelog a much easier task.
* Try to use DRY and DOTW principles - Do not Repeat Yourself / Do One Thing Well.
* Try to use small functions and wrappers to re-use long statements/blocks
* Try to delegate long workflows to smaller functions and avoid long scopes, nested and longer if/loops/while clauses.
* Try to use semantic names, like actions (`compute_xyz`), verifications (`is_valid_field`), filtering (`variable_map`), etc. `Action/Characteristic_Name_type` naming rule is usually enough.
* Be familiar with the Functions and Anonymous functions scope, Toolbox scopes and class initialisation.
* Be familiar with several utility functions in the `Util` directory, particularly `Path,NetCDF,StructUtils,CellUtils,Schema` and the `+IMOS` toolbox.
* Be aware that some functions are not available in Matlab runtime, so you may need to code them by hand for users without some matlab toolboxes.
* Be aware that the matlab Runtime may not contain all functions required for a given functionality. 
* If deep introspection of a `dataset` is required or comparison, check it out `Schema/treeDiff.m` - This will compare type per type, recursively, all dataset entries.
* The majority of the GUI interfaces are modified in the `selectionChange` callback, within `mainWindow.m` file. Most of the main window plots are triggered by different Callbacks in `displayManager`.
* Be familiar with `dispmsg,errormsg,warnmsg` which enrich the debugging features.
* `keyboard,dbstack` command is your best friend (or use the debugger in the matlab editor).
* Flat is better than nested, interfaces are better than free flow.
* Be aware of matlab jit compiler, copy on write and overall mutability. Most of the time, your data is not being copied (release from memory) unless you modify it (get out of a function).


### Test-driven development - classic style

Matlab contains a `xUnit` testing framework. The framework allows one to write tests in several ways, including an object-oriented style when testing classes. However, given Matlab limited functional scope/closure flexibility, one usually is forced to write new file(s) for all testing. If testing classes, verbosity is also increased.

I found the framework useful for classes but not for standalone functions or Matlab `toolboxes` (`+` folders). The limitation/inflexibility also force you to write individual files for testing, and the syntax is just too verbose for short and quick tests.

All tests using `xUnit` are located in the `<imos_toolbox_root_folder>/test` folder.

### Test-driven development - docstrings

Another possibility is to use `Util/testUtils/testDocstring.m`. This function enables one to write code snippets in the documentation section of a function and evaluate them. Hence,  one is able to write docstrings with code, and such, docstrings as test cases.

This has the advantage that a bad (good) docstring trigger a fail (pass) test, which promotes good documentation & tests practices. It also reduces the overhead that for every function file, there is a respective test function. You can find examples in some functions in the codebase, particularly with new functionality (e.g. `Util/+IMOS` toolbox functions).

The `testDocstring` function is very simple and assumes the documentation block follows a template like the following:

```matlab
% function [out1] = function_name(arg1,arg2)
%
% Description of Function. 
%
% Inputs:
%
% arg1[type] - Arg1 description
% arg2[type] - Arg2 description
%
% Outputs:
%
% out1[type] - out1 description
%
% Example:
%
% %the Example block is executed by `testDocstring`, so this double comment line acts as a comment for it.
%
% assert(function_name(1,1)==2)
%
%
% author: hugo.oliveira@utas.edu.au
%
nargin(2,2);
out1=arg1+arg2;
```

The `testDocstring` function only support functions. Support for classes is not available and likely not as useful as `xUnit` features, which contains further features for object-oriented style flows (SetUp, SetDown, etc).

## Test-driven development - files

One important part of testing is to ensure instrument files are read and store in memory in the toolbox expected way (a `dataset`). For that, individual instrument files are required. At the moment, these files are *NOT* kept in the repository, given their size and most binary characteristics.

All test files are currently stored in s3, under the `imos-toolbox` bucket.

The testing code that uses hard files assumes the developer/user will first fetch/store these files in the ```<toolbox_root_path>/data/testfiles``` folder.

To obtain all files, use the `get_testfiles.py` Python script. The folder hierarchy follows a `Instrument_Maker/Instrument_Model/InstrumentVersion/filename.extension` style.

This style was created given the typical testing workflow. For example, after a long-time, the Star_Oddi manufacturer updated their processing software and `Mini` model text files were affected. Previous files for testing are stored in `Star_Oddi/mini/v000/` while new files are in `Star_Oddi/mini/v001`. See also `<toolbox_root_path>/test/Parser/testStartoddi.m`

### Getting the test files

To obtain all test files you need to use our `get_testfiles.py` python script:

```
mkdir -p <toolbox_root_dir>/data/testfiles
get_testfiles.py --outdir=<toolbox_root_dir>/data/testfiles
```

The script will download all files from the AWS `imos-toolbox` bucket and you will be ready to run all tests. 

Please note that you don't need any special permissions to download the files and already downloaded files are skipped by the script above.


### Adding/Removing test files

To add new files, you will need AODN Project Officer permissions. This is so because adding files deals directly with the AWS `imos-toolbox` bucket via s3-object PUT requests. Hence, there are two ways to perform this task:

1. Manually via AWS web interface.
2. Using the `send_testfile.sh` script. 

Both methods require AODN Project Officer permissions. To use `send_testfile.sh`, the user needs to install the `aws` python API and a properly configured role configuration and credentials (the `~/.aws/`).

Be aware that some manual or automatic testing may leave some temporary files within the test folders (e.g. the `pqc` session files). Thus, using the `send_testfile.sh` recursively on the `data/testfiles` directory may cause the upload of unnecessary files to the bucket.

This is important since the removal of files from the bucket is done manually.

## The release process

A toolbox release is a multi-step procedure and includes full testing, stand-alone binary creation, a changelog, and a tag/github release.


Assuming a Linux machine is used as main development, the workflow is:

1. Run all tests in Linux.
2. Bump version in imosToolbox.m
3. Build binaries for Linux.
4. Verify GUI functionality and version of the stand-alone binary(in Linux), if applicable.
5. Send repository state to a windows machine.
6. Run all tests in Windows.
7. Build binaries for Windows.
8. Verify GUI functionality and version of the stand-alone binary(in Windows), if applicable.
9. Send the windows binary back to the linux machine, aggregate the imosToolbox.m version bump and both binaries in commits.
10. Git push, wait for merge.
11. After the branch is merged, update the respective version branch to master (e.g. `master->2.6`).
12. Create a changelog.
13. Create a tag/GitHub release with the changelog.


Common errors/mistakes here include:

* Not running all tests after some follow-up fixes.
* Not doing the bump version before building binaries.
* Not synching the repository between the platforms
* Missing some manual testing in windows.
* Not synching the versioned branch to the master branch after the feature is merged.

The above mistakes are quite common given the number and manual nature of some procedures (like testing in windows). 

It is not unusual that 1-4 is part of the development process, so these steps are usually repeated as a double check before a release. It is also a good idea to double-check the binaries before sending the commits to the origin since this is quite a common error (wrong versions/binaries).


## Step 1. Run all tests

To run all `xunit` tests, you can execute the `test/runAllTests.m` function. `runAllTests` will run all files under the `test` directory.

TO run all docstring tests, you can execute the `test/checkDocstrings.m` function. `checkDocstrings` will accept a folder to scan and execute all docstring tests.

## Step 2. Bump version

Modify the version number in `<toolbox_root_dir>/imosToolbox.m`. Note that, although we use the same moniker of `semVer` protocol, the numbering rule is not the same.

The first digit of the version is/was always `2`. The second digit is usually only updated when Matlab versions are changed - the number `6` is associated with Matlab R2018b and the v97 runtime. Hence, the second digit marks possible (but not certain) incompatibility changes. The last digit is just a monotonically increasing number to mark updates. 

Hot-fixes are not distinguished from standard releases in the version digits.

## Step 3. Build binaries

See https://github.com/aodn/imos-toolbox/wiki/MatlabBinaries

## Step 4. Verify GUI

To verify GUI behaviour, one has two options:

1. Craft a specific function to trigger a UI element.
2. Manual GUI testing

Indeed, 1 is the prefered method, since it is easy to debug, test and evaluate. However, this doesn't exclude 2, since the communication between other UI elements is not fully tested.

The manual GUI testing can now be done in two ways:

1. Test with individual files 
2. Test with a database file/folder.

Given that a database file or folder is harder to modify than using a simple individual file, 1. is the preferred method. If a feature requires a particular file to be tested, it is a good idea to keep this file within the imos-toolbox test file repository/bucket, so tests are easily reproduced.
Sometimes, however, there is no way to test without a database and the associated metadata. This is particularly true for `PreProcessing` Routines.

## Step 5. Send repository state to a windows machine.

A quick way to synchronize git repository states between machines is to use a `git bundle`. This encapsulates the repository in a single file that could be cloned as a remote repository.

To create an imos toolbox bundle, use:

```bash
cd <imos_toolbox_root>
git bundle create imos-toolbox.bundle --all
```

Then, you just need to send the bundle to the machine and clone it:

```bash
git clone imos-toolbox.bundle 
```

## Steps 6-9. Windows handling and building

There are some particularities to build the toolbox in windows with the same `build.py` script used in Linux.

1. You may use `bash` in windows to manipulate the repo with git.
2. You need to use the `cmd.exe` DOS prompt to compile the binaries with the `build.py` python script.

TODO: continue here.

## Step 10 & 11 - Git push, wait for merge, and sync branch versions.

This is an important step since the way some people obtain the toolbox via git. The current recommendation is that people follow the versioned branch instead of the master branch. Hence, people will be pulling from a versioned branch - say 2.6 - instead of master.

Thus, after sending the merge request of a branch to master, and this merge is concluded, one needs to remember to update the tip of 2.6 to master:

```
git checkout master
git pull
git checkout 2.6
git merge master
```

This is very easy to forget since the review can take some time.

## Step 12. Changelog

The description of changes in the source code is an important step for users since they can know in advance how the new release may affect their usage.

If you are using conventional commits, the easiest way to create a changelog is:

```bash
git log --oneline <last_tag>..<next_tag> | grep -v Merge
```
where `<last_tag>` (`<next_tag>`) are tags (or commit hashes). This will output the list of all commits and their one-line descriptions. You may wish to do an additional call without the `--oneline` (and the grep pipe) to wrap up some commit messages in big features/breaking changes.


## Step 13. Create a tag/GitHub release with the changelog.

This is pretty much dumping your changelog in the release page of GitHub and associating a new version tag with it.

The tag version should match the `imosToolbox.m` version.

Be aware that a tag created in the GitHub web interface is synced directly to master, and such, quite hard to undo. You may use draft view/release options to avoid creating a tag straight away.


## Improvements to the release cycle