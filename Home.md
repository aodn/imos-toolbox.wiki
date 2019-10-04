## Context ##

![](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/imos_logo.png)

> _IMOS is an initiative of the Australian Government being conducted as part of the National Collaborative Research Infrastructure Strategy._

The IMOS Matlab Toolbox aims to provide an automated, easy to use interface for converting raw [[instrument data|SupportedInstruments]] into [IMOS](http://www.imos.org.au) compatible Quality Controlled NetCDF files, ready for handover to [AODN](http://imos.org.au/aodn.html). The toolbox is designed by [ANMN](http://imos.org.au/anmn.html) and [AODN](http://imos.org.au/aodn.html) to process data which is manually retrieved from long-term mooring sites.

![https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/IMOS-Toolbox_context.png](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/IMOS-Toolbox_context.png)

Typical usage of the Toolbox would proceed as follows:

  1. **Import** and **pre-process** instrument data set applying calculations or transformations like local to UTC time conversion.
  1. **Automatically quality control** data using automated and semi-automated QC procedures such as the impossible date and location checks, in/out of water flagging, outlier, spikes, and flatlines detections.
  1. **Manually quality control** data via an interactive display.
  1. IMOS compliant set of **NetCDF files are output** and include both original and modified plus QC'd data sets.

## Getting started ##

The best way to start is to [download](https://github.com/aodn/imos-toolbox/releases/latest) the latest **stable** version of the toolbox and to follow the [installation documentation](https://github.com/aodn/imos-toolbox/wiki/ToolboxInstallation).

Please note that, if you are using the toolbox as a **stand-alone library**, Matlab R2018b+ is required (since version 2.6.1). This is not a requirement for the **stand-alone application** (binary packages/executables).

If you wish to use a database to populate meta-data parameters, you will need to create a database file that is compatible with the [IMOS schema](https://github.com/aodn/imos-toolbox/wiki/DeploymentDatabase). A template also exists ([OceanDB2018](http://content.aodn.org.au/?prefix=Binaries/imos-toolbox/)), and you can populate it with some metadata following this [manual](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/OceanDBManual_2017_IMOS.pdf). Support is currently limited to MS-Access databases or a similar CSV file following the [IMOS schema](https://github.com/aodn/imos-toolbox/wiki/DeploymentDatabase).

**Important**: [OceanDB2018](http://content.aodn.org.au/?prefix=Binaries/imos-toolbox/) (MS-Access or CSV) deployment database is available with dummy examples. Toolbox versions below 2.3 **will not work** with this database. If you wish to use this new deployment database, we recommend you use the latest toolbox version.

You may also need some information located in the wiki pages, particularly [[configuring|ToolboxConfiguration]] and [[using|UsingTheToolboxOverview]] the Toolbox.

Finally, you may also be required to know a bit of the [IMOS NetCDF Conventions](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/IMOS_netCDF-usermanual_current/IMOS_NetCDF_Conventions.pdf). The toolbox repository also holds several information regarding IMOS facility, platform codes and instrument details.

If something goes wrong, send [Hugo](mailto:hugo.oliveira@utas.edu.au) or [Laurent](mailto:laurent.besnard@utas.edu.au) an email or [submit an issue](https://github.com/aodn/imos-toolbox/issues).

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
