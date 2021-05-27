TODO: review below
From version 2.6 the toolbox started using unit tests for development. Currently, the coverage is continuously increasing and one of our objectives is to have as much coverage as possible in the long term.

The tests are written in two different frameworks - `xunit` and as docstrings.

Given the higher level requirements, most parsers and top-level functionality are tested using the `xunit` framework and test classes. Individual functions, utilities and toolboxes are tested using *tests as docstrings*. *Tests as docstrings* are an in-house development function where all tests are described in the `Example` block of the docstring and evaluated by the `testDocstring` function.

Some tests, particularly parser ones, require instrument files. These files are usually binary or text files. Previously, some instrument files were included in the codebase. This was not scalable and would increase the codebase size, slowing down git operations if we kept adding more test files to the repository. Now, all instrument files are kept outside of the codebase, within an AWS bucket. This s3 bucket - `imos-toolbox` - is maintained by AODN toolbox developers. 

The developers are responsible to maintain and keep files in the bucket so they can be fetched and further used in the testing phase.
Developers and users that wish to run *all* unit tests will need to obtain these files first, via the python script `get_testfiles.py`. See [how to obtain the test files](https://github.com/aodn/imos-toolbox/wiki/UnitTests/_edit#how-to-obtain-the-test-files) below.


## Available tests

Most of the tests are or within the `<imos_toolbox_root_folder>/test` or within the help of individual functions.  For example, parser tests are located in `test/Parser`, while some utilities tests are included, explicitly, within the documentation block of a function (e.g. `Util/Units/toCelsius.m`.

Obviously, most of the GUI features cannot be tested automatically. Moreover, some interactions are hard to debug given the limited capability of some stateless closures. Hence, manual GUI testing is, most of the time, always required. In other terms, side effects in the GUI are quite common, so see below for more tips on GUI debugging and testing.

It is highly recommended that you develop code writing tests, particularly writing the tests first. This way, the task at hand is just writing code that passes the test. This is not bullet-proof but ensures minimal testing is available and promote synchronized documentation, particularly if you are using `testDocstring` (see below).



## How to obtain the test-files

To obtain the files, you will need to run the get_testfiles.py script. The requirements for this script are a python3 environment with two external packages - ```boto3``` and ```docopt```. They are easily installed with pip:

```bash
pip install boto3 docopt
```

After that, you may want to run the get_testfiles.py script within the IMOS Matlab Toolbox root folder:

```bash
cd <toolbox_root_folder>
./get_testfiles.py 
```

This will download/sync the ```data``` folder within the current s3 bucket holding all the test files. At the moment, we currently hold test files for the following manufacturers/instruments:

1. Sea Bird Scientific
   * SBE
      * 37plus
      * 39plus
      * 9plus
      * 16plus
      * 25plus 
   * ECOTriplet
      * FLSB
   * WQM
      * DAT files
      * RAW files  

3. RBR (dat/txt files)
   * TR-1060 
   * TDR-1060
   * TDR-2050
   * TWR-2050
   * XR420

4. JFE
   * infinitySD

5. Star Oddi
   * mini
   * DST Tilt
   * DST CTD