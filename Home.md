## Context ##

![](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/imos_logo.png)

> _IMOS is an initiative of the Australian Government being conducted as part of the National Collaborative Research Infrastructure Strategy._

The IMOS Matlab Toolbox aims to provide an automated, easy to use interface for converting raw [[instrument data|SupportedInstruments]] into [IMOS](http://www.imos.org.au) compatible Quality Controlled NetCDF files, ready for handover to [AODN](http://imos.org.au/aodn.html). The toolbox is designed by [ANMN](http://imos.org.au/anmn.html) and [AODN](http://imos.org.au/aodn.html) to process data which is manually retrieved from long-term mooring sites.

![https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/IMOS-Toolbox_context.png](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/IMOS-Toolbox_context.png)

Typical usage of the Toolbox would proceed as follows:

  1. **Import** and **pre-process** instrument data set applying calculations or transformations like local to UTC time conversion.
  1. **Automatically quality control** data using automated and semi-automated QC procedures such as impossible date and location checks, in/out of water flagging, outlier, spikes and flatlines detections.
  1. **Manually quality control** data via interactive display.
  1. IMOS compliant set of **NetCDF files are output** and include both original and modified plus QC'd data sets.

## Getting started ##

**Important**: [OceanDB2018](http://content.aodn.org.au/?prefix=Binaries/imos-toolbox/OceanDB2018.mdb.zip) (MS-Access or CSV) deployment database is now available (note that it contains dummy examples), however toolbox versions below 2.3 included **will not work** with this database. If you wish to use this new deployment database, we recommend you use the latest toolbox version.

  * Grab the latest toolbox using Git by checking out the current [2.5 branch](https://github.com/aodn/imos-toolbox/tree/2.5) or downloading the [latest release](https://github.com/aodn/imos-toolbox/releases/latest). See [installation documentation](https://github.com/aodn/imos-toolbox/wiki/ToolboxInstallation).
  * Optionally, download the [deployment database template](http://content.aodn.org.au/?prefix=Binaries/imos-toolbox) (MS-Access or CSV), and populate it with some metadata following this [manual](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/OceanDBManual_2017_IMOS.pdf). The IMOS [NetCDF Conventions](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/IMOS_netCDF-usermanual_current/IMOS_NetCDF_Conventions.pdf) includes a list of IMOS facility and platform codes.
  * Read the wiki pages for [[installing|ToolboxInstallation]], [[configuring|ToolboxConfiguration]] and [[using|UsingTheToolboxOverview]] the toolbox.
  * If something goes wrong, send me an [email](mailto:guillaume.galibert@utas.edu.au), or [submit an issue](https://github.com/aodn/imos-toolbox/issues).

## Going further ##

See the [[overview|ToolboxOverview]] for more details or navigate through the following links.

  * Help
    * [[Installation|ToolboxInstallation]]
    * [[Configuration|ToolboxConfiguration]]
    * [[Use|UsingTheToolboxOverview]]
    * [[Troubleshooting|Troubleshooting]]
    * [[NetCDF templates|NetCDFTemplates]]
  * Specifications
    * [[Deployment database|DeploymentDatabase]]
    * [[Supported instruments|SupportedInstruments]]
    * [[Available pre-processing routines|PPRoutines]]
    * [[Available quality control procedures|QCProcedures]]
  * Other
    * [[Processing levels and QC|ProcessLevelsAndQC]]
