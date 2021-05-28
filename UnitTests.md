The first unit-tests developed for the toolbox were created in late 2.5 versions (more specifically 2.5.32). From version 2.6, the idea to use unit tests continuously for development started. Currently, the coverage is continuously increasing and one of our objectives is to have as much coverage as possible in the long term.

# Frameworks
The unit tests here are written in two different "frameworks" - `xunit` and as docstrings. `XUnit` is a MathWorks framework based on a popular java library. `testDocstring` is *our own take* on the task of writing tests within the documentation body of a function.

The idea is the same, implementation and behaviour is quite different. 

## `Xunit`

`Xunit` is native to matlab. The [framework](https://www.mathworks.com/help/matlab/matlab-unit-test-framework.html) allows one to write tests in several ways, including an object-oriented style when testing classes or simple functions. `Xunit` requires you to write specific functions to evaluate your own code. You can write them as functions or classes. You also need to, in general, use the `testSuite` class for test execution, debugging, and collection of outputs. Moreover, you may need to configure plugins for a more sane test reporting.

All tests using `xUnit` are located in the `<imos_toolbox_root_folder>/test` folder.

## `testDocstring`

Another possibility is to use `Util/testUtils/testDocstring.m`( and `Util/testUtils/checkDocstring.m` to evaluate multiple files). The function enables one to write code snippets in the documentation section of a function and evaluate them. Hence, one is able to write docstrings with code, and such, docstrings as test cases.


This has the advantage that a bad (good) docstring trigger a fail (pass) test, which promotes good documentation & tests practices. It also reduces the overhead that for every function file, there is a respective test function. You can find examples in some functions in the codebase, particularly with new functionality (e.g. `Util/+IMOS` toolbox functions).

Hence, `testDocstring` abstracts the requirement of writing another file for testing. The inspiration behaviour is from [rust](https://doc.rust-lang.org/rustdoc/documentation-tests.html) and [doctest](https://docs.python.org/3/library/doctest.html). Hence, for `testDocstring` to work, you are expected to follow our [guidelines] for function `docstrings` found below.

One limitation of `testDocstring` is that only functions are supported, since the parser is quite simple. Individual functions, utilities and toolboxes benefit quite well from `testDocstring`, and as such, most of the low-level functionality is tested using *tests as docstrings*.
However, `xunit` tests have advantages for complex input and requirements. Hence, it is more suited to parsers and top-level functionality, since they usually require dealing with instrument files or fully loaded `datasets`. In some cases, some tests are multisteps and as such, not suitable for * tests as docstrings*.

There is also a wrapper - `checkDocstrings` - which accepts folders as arguments and will, recursively, call `testDocstring` for all functions within the folder.

### How to write functions that `testDocstring` will evaluate.

To use `testDocstrings` you need to make sure you follow our [documentation template](https://github.com/aodn/imos-toolbox/wiki/DevGuide/_edit#problem-4-suggested-documentation-template). By using this template you promote good documentation & tests practices. You can find examples in some functions in the codebase, particularly with new functionality (e.g. `Util/+IMOS` toolbox functions).
TODO: from here
You may wish to evaluate 

## File Requirements for `xunit` tests.


Some tests - particularly parsers - require instrument files. These files are usually binary or text files. Previously, some instrument files were included in the codebase. This was not scalable, would increase the codebase sizes and slow down git operations, and would force all users to store test files that are not used when using the toolbox. Hence, now all instrument files are kept outside of the codebase, within an AWS bucket. This s3 bucket - `imos-toolbox` - is maintained by AODN toolbox developers. 

The developers are responsible to maintain and keep files in the bucket so they can be fetched and further used for testing.
Developers (and users) that wish to run *all* unit tests will need to obtain these files first, via the python script `get_testfiles.py`. See [how to obtain the test files](https://github.com/aodn/imos-toolbox/wiki/UnitTests/_edit#how-to-obtain-the-test-files) below.

## Available tests

### Xunit tests

These can be run individually with the `runtests` matlab function or the `runAllTests` toolbox function. `runAllTests` is just a wrapper to run **all** xunit tests located in `<imos_toolbox_root_folder>/test`.

There is a secondary class of tests - the `docstring` tests. These tests are within individual function docstrings, located between the `%Example` and %author:` blocks of file that use our [docstring standard](https://github.com/aodn/imos-toolbox/wiki/DevGuide/_edit#problem-4-suggested-documentation-template).

To run individual tests, use the `testDocstring` function. The `checkDocstrings` is the equivalent wrapper to run all docstring tests, although it requires a folder as argument. The function will evaluate the `tests as docstrings` of every individual function in a given folder, recursively (and including matlab toolbox folders). Hence, for a comprehensive test of the toolbox codebase you will need to run:

```matlab
cd <imos_toolbox_root>
checkDocstrings(pwd)
runAllTests()
```

Please note that `checkDocstrings` (and `testDocstrings`) ignores 
For example, parser tests are located in `test/Parser`, while some utility tests are included, explicitly, within the documentation block of a function (e.g. `Util/Units/toCelsius.m`.

There are two top-level functions that enable one to run 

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