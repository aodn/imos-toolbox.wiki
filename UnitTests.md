The toolbox provides some unit tests, particularly for the Parsers. Although the coverage is not extensive, it's one of our objectives to have as much coverage as possible in the long-term.

From version 2.6, the Parser tests were modernized and all new functionality is accompanied by unit-tests. Previous instrument files kept at the repository are now outside of the tree and kept in an s3 bucket maintained by AODN.

To obtain the files, you will need to run the get_testfiles.py script. The requirements for this script are a python3 environment with two external packages - ```boto3``` and ```docopt```. They are easily installed with pip:

```
pip install boto3 docopt
```

After that, you may want to run the get_testfiles.py script within the IMOS Matlab Toolbox root folder:

```
get_testfiles.py -v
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