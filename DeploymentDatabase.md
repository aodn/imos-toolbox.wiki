

# Deployment Database #

## Overview ##

The original Deployment Database (DDB) is an MS-Access database that contains information about all deployments, instruments, personnel and sites for a specific location. Other specific-user databases can be used if a [[minimum interface requirements|DeploymentDatabase#interface-requirements]] are met.

In the toolbox, the `DDB/executeDDBQuery` function acts as a wrapper around the DDB and returns query results as vectors of Matlab structs. This means that no conversion between Java-Matlab types is necessary.

## MS-Access Schema ##

The complete MS-Access DDB schema is shown below:

![https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/ddb_schema.png](https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/ddb_schema.png)

## Interface requirements ##

If one is willing to build its own deployment database, there is a minimum list of requirements to respect to prevent the current version of the imos-toolbox from crashing. The table below provides a list of Fields with "Mandatory" status, i.e. they should always be present. 

The following subsection details these requirements:
  * All of these tables and fields must be present
  * Table and field names must be identical (case sensitive)
  * Field types must be identical/compatible
  * A few fields may not be mandatory if they are removed from the default NetCDF template (GA -> global attribute in NetCDF\template\global\_attributes.txt, VA -> variable attribute in NetCDF\template\variable\_attributes.txt)

| **Table Name** | **Field Name** | **Data Type** | **Description** | **Status** | **NetCDF default template** |
|:---------------|:---------------|:--------------|:----------------|:-----------|:----------------------------|
|FieldTrip       |FieldTripID     |Text           |Field Trip ID - use AIMS Log Req Number|<font color='#FF0000'>Mandatory</font>|                             |
|FieldTrip       |FieldDescription|Memo           |Descriptive text for field trip|<font color='#FF0000'>Mandatory</font>|                             |
|FieldTrip       |DateStart       |Date/Time      |Start date for field trip|<font color='#FF0000'>Mandatory</font>|                             |
|FieldTrip       |DateEnd         |Date/Time      |End date for field trip|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |DeploymentId    |Text           |Code-generated unique ID|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |EndFieldTrip    |Text           |Field Trip number|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |Site            |Text           |Use to link to sites data table (which contains lat and long)|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |InstrumentID    |Text           |Use to link to Instruments\_Id in Instruments table (Instrument description)|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |FileName        |Text           |Catalogue number/Sample number/File name - should ideally be a unique identifier|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeSwitchOn    |Date/Time      |Time instrument is switched on|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeFirstWet    |Date/Time      |Time instrument first in water|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeFirstInPos  |Date/Time      |Time instrumentfirst in position|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeLastInPos   |Date/Time      |Time istrument last in position|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeOnDeck      |Date/Time      |Time instrument on deck|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeSwitchOff   |Date/Time      |Time instrument switched off|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeFirstGoodData|Date/Time      |Time of first good data|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeLastGoodData|Date/Time      |Time of last good data|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |TimeZone        |Text           |Time zone eg UTC,CST etc|<font color='#FF0000'>Mandatory</font>|                             |
|DeploymentData  |InstrumentDepth |Number         |Depth of instrument/sample|<font color='#FF0000'>Mandatory</font>|GA.geospatial\_vertical\_min, GA.geospatial\_vertical\_max, VA.sensor\_depth|
|DeploymentData  |Comment         |Memo           |Any additional comment to be attached to record|Optional if removed from template, otherwise <font color='#FF0000'>mandatory</font>|GA.comment                   |
|Instruments     |InstrumentID    |Text           |Unique ID for instrument|<font color='#FF0000'>Mandatory</font>|                             |
|Instruments     |Make            |Text           |Select existing make from list or add new one|<font color='#FF0000'>Mandatory</font>|GA.source                    |
|Instruments     |Model           |Text           |Select existing model from list or add new one|<font color='#FF0000'>Mandatory</font>|GA.source, GA.keywords       |
|InstrumentSensorConfig|InstrumentID    |Text           |Unique ID for instrument|<font color='#FF0000'>Mandatory</font>|                             |
|InstrumentSensorConfig|SensorID        |Text           |Unique ID for sensor|<font color='#FF0000'>Mandatory</font>|                             |
|InstrumentSensorConfig|CurrentConfig   |Yes/No         |Is this the current Instrument/Sensor configuration|<font color='#FF0000'>Mandatory</font>|                             |
|Sensors         |SensorID        |Text           |Unique ID for sensor|<font color='#FF0000'>Mandatory</font>|                             |
|Sensors         |Parameter       |Text           |IMOS parameter codes, comma separated, measured by the sensor|<font color='#FF0000'>Mandatory</font>|                             |
|Sensors         |SerialNumber    |Text           |Enter serial number for sensor|<font color='#FF0000'>Mandatory</font>|VA.sensor\_serial\_number    |
|Sites           |Site            |Text           |Unique Site ID   |<font color='#FF0000'>Mandatory</font>|                             |
|Sites           |SiteName        |Text           |Site Name (Not unique)|<font color='#FF0000'>Mandatory</font>|                             |
|Sites           |Longitude       |Number         |Longitude in decimal degrees of Deployment|Optional if removed from template, otherwise <font color='#FF0000'>mandatory</font>|GA.geospatial\_lon\_min, GA.geospatial\_lon\_max|
|Sites           |Latitude        |Number         |Latitude in decimal degrees of Deployment|Optional if removed from template, otherwise <font color='#FF0000'>mandatory</font>|GA.geospatial\_lat\_min, GA.geospatial\_lat\_max|
|Sites           |Description     |Text           |Enter description of site: eg, Scott Reef Lagoon|<font color='#FF0000'>Mandatory</font>|GA.abstract                  |


## Csv requirements ##

To use CSV files instead of a Microsoft MDB database file, only the above fields are needed. `Table Names` are individual CSV filenames, `Field Name` is the headers/column names, and `Data type` is the expected type of each column. The CSV files need to be consistent among themselves since entries are related as in the image above.