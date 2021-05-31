The first unit-tests developed for the toolbox were created in late 2.5 versions (more specifically 2.5.32). From version 2.6, the idea to use unit tests continuously for development started. Currently, the coverage is continuously increasing and one of our objectives is to have as much coverage as possible in the long term.

If you are developing for the toolbox, It is highly recommended that you write tests as you code. This way, the task at hand transforms into writing code that passes the behaviour you are expecting and reducing side-effects. This is not bullet-proof but ensures minimal testing is available.


# Frameworks
The unit tests here are written in two different "frameworks" - `xunit` and as docstrings. `XUnit` is a MathWorks framework based on a popular java library. `testDocstring` is *our own take* on the task of writing tests within the documentation body of a function.

The idea is the same, implementation and behaviour is slightly different. 

## `Xunit`

`Xunit` is a [test framework native to matlab](https://www.mathworks.com/help/matlab/matlab-unit-test-framework.html). It allows one to write tests in several ways, including an object-oriented style when testing classes or simple functions. `Xunit` requires you to write specific functions to evaluate your own code. You can write them as functions or classes. You also need to, in general, use the `testSuite` class for test execution, debugging, and collection of outputs. Moreover, you may need to configure plugins for a more sane test reporting.

All tests using `xUnit` are located in the `<imos_toolbox_root_folder>/test` folder.  Individual tests tests can be run with the `runtests` matlab function, or with the `testSuite` class. We provide a simple wrapper to run all `xunit` tests in one go - `test/runAllTests.m`.


## `testDocstring`

Another possibility is to use `Util/testUtils/testDocstring.m`( and `Util/testUtils/checkDocstring.m` to evaluate multiple files). The function enables one to write code snippets in the documentation section of a function and evaluate them. 

This has the advantage that a good (bad) docstring triggers a pass (fail) test, which promotes good documentation & tests practices. It also reduces the overhead that for every function file, there is a respective test function. You can find examples in some functions in the codebase, particularly with new functionality (e.g. `Util/+IMOS` toolbox functions).

Hence, `testDocstring` abstracts the requirement of writing another file for testing. The inspiration behaviour is from [rust](https://doc.rust-lang.org/rustdoc/documentation-tests.html) and [doctest](https://docs.python.org/3/library/doctest.html). However, for `testDocstring` to work, you are expected to follow our [guidelines] for `docstrings` found below.

One limitation of `testDocstring` is that only functions following our docstring template are supported. This is so because the docstring parser is quite simple. If no example block can be found, the evaluation is skipped and the function returns True.

The usage is also quite flexible:

```matlab
testDocstring <name_of_function>
testDocstring('<name_of_function>')
```

Individual functions, utilities and toolboxes benefit quite well from `testDocstring`, and as such, most of the low-level functionality is tested using *tests as docstrings*. 

However, `xunit` tests have advantages for complex input and requirements. Hence, it is more suited to parsers and top-level functionality, since they usually require dealing with instrument files or fully loaded `datasets`. In some cases, some tests are multisteps and as such, not suitable or practical for *tests as docstrings*. For example, declaring several files or specific behaviour given individual files would create a docstring that is too long.

As for `xUnit`, we also provide a wrapper to run all *tests as docstrings* in the repository. `checkDocstrings` will accept a folder as an argument and recursively call `testDocstring` for all functions within the folder.

For example,

```matlab
checkDocstrings('Util')
```

will evaluate all docstring tests in all functions within the `<imos_toolbox_root>/Util` folder. 

### How to write functions that `testDocstring` will evaluate.

To use `testDocstrings` you need to make sure you follow our [documentation template](https://github.com/aodn/imos-toolbox/wiki/DevGuide/_edit#problem-4-suggested-documentation-template). By using this template you promote good documentation & tests practices. You can find examples in some functions in the codebase (e.g. `inCell`). I recommend that new functionality follows this template (e.g. see `Util/+IMOS` toolbox functions).

## File Requirements for `xunit` tests.

Some tests - particularly parsers - require instrument files. These files are usually binary or text files. Previously, some instrument files were included in the codebase. This was not scalable since it would increase the codebase size, slow down git operations, and would force all users to store test files that are not used when operating the toolbox. 

Now, all instrument files are now kept outside of the codebase within an AWS bucket. This s3 bucket - `imos-toolbox` - is maintained by AODN toolbox developers. 

The developers are responsible to maintain and keep files in the bucket so they can be fetched and further used for testing.
Developers (and users) that wish to run *all* unit tests will need to obtain these files first, via the python script `get_testfiles.py`. See [how to obtain the test files](https://github.com/aodn/imos-toolbox/wiki/UnitTests/_edit#how-to-obtain-the-test-files) below.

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

## GUI tests

Most of the toolbox GUI features cannot be tested automatically and will require some sort of manual interactivity. Features implemented before version 2.6 are only testable manually - no unit tests were written (yet) for them. Thus, manual GUI testing is, most of the time, always required. Some side effects in the GUI are quite common so be aware that different or chained callbacks can be triggered when in you within a GUI window.

I recommend testing GUI behaviour with the stand-alone binary app. The reason why is because the Matlab `runtime` is a reduced set of libraries, including graphical ones, and some behaviour/functions may not be completely available in the stand-alone app. I also strongly recommend battle testing new development against unhandled inputs (argument sanitisers/type checking).

See also https://github.com/aodn/imos-toolbox/wiki/GUIDevelopment if you plan to develop/extend the GUI functionality.

