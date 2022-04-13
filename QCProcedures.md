

# Automatic quality control procedures #

The following automatic quality control policy and procedures are available in the Toolbox since version 2.5:

## Flag management policy ##

At the moment, the flag management policy is as follow :

-Any data sample in the data set is checked by the QC procedures, procedure by procedure.<br>
-For each procedure, if a checked sample fails a test, then it gains the corresponding fail flag if the latter is higher in the flag scale than its current one. That is to say flags are overwritten when higher.<br>
-For each procedure, all flags are first initialised to "Raw". Then, usually when the test starts they are all initialised to the relevant "fail" flag and only the "pass" test is then performed so that "pass" flags are finally provided to the successfull samples. When relevant the "fail" test is performed instead of intialising everything with "fail" flag first, so that samples which neither fail or pass the test are provided with the "Raw" flag.<br>
-If a procedure testing a data sample uses a formula involving neighbours then the considered neighbours are the nearest ones which don't already have a flag "Bad".<br>
<br>
-QC procedures, parameters used and results are detailed in the global attribute history. They can also be displayed in a table via the 'QC stats' button on the main panel. QC procedure details can be queried when clicking any cell from the table. 
<br>
-QC parameters used are stored in a .pqc file created/updated at the same location as the input file and has the same radical name. This is so that batch re-processing can be performed with dataset specific QC parameters for each QC procedure when necessary. When a QC procedure is ran, it will try to read any existing .pqc dataset QC parameter file before the .txt generic QC parameter file. In addition, before re-running any QC set of tests, the user is asked whether to reset the different .pqc files before running the tests.<br>
<br>
-imosHistoricalManualSetQC QC procedure reads any existing .mqc file so that any manual QC is automatically re-applied.<br>
<br>
-Any QC test which relies on depth information takes into account the associated depth flags. If depth has been flagged not "Good", then nominal depth information is prefered to continue current QC test.<br>
<br>
-imosTimeSeriesSpikeQC procedure uses previously defined flags in the variable state to clip/remove any bad flags already defined in the variable. The heuristic is to remove only bad flags at the *beginning* and towards the *end* of the series, so as to remove any *continuous* leading/trailing bad flags (e.g. from imosInOutofWaterQC).  
<br>
-When exporting a NetCDF file, for each ancillary variable for QC, a variable attribute quality_control_global is automatically populated according to the ARGO reference table 2a conventions (<a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/argo-dm-user-manual.pdf'>p.57 in ARGO USER'S MANUAL - Version 2.4, March 30th 2012</a>).<br>
<br>

<h2>Official IMOS standard set of procedures</h2>

This "official IMOS standard set of procedures" and their suggested parameters will always be under ongoing development/validation so any feedback or comment is welcome.<br>
<br>
IMOS recommends that processed data files sent to AODN data centre should only be QC'd with official IMOS standard sets of procedures. These tests are identified by the prefix "imos". Other unofficial procedures may be available for test purpose only.<br>
<br>
These sets of QC procedures have been mainly designed to check physical variables such as temperature, salinity, velocity and pressure/depth collected either on moorings (time series) or while performing CTD profiles/casts from a boat at a specific station. Some are identified as compulsory while others are optional and should only been used when the data processor has checked that they improve the result of the QC.<br>
<br>
In order to have consistency over processed data files and to make results easier to interpret, we recommend these tests should always been performed following the suggested order.<br>
<br>
<h3>Moored time series</h3>

<ol>
<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-date-test---imosimpossibledateqc---compulsory'>*imosImpossibleDateQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-location-test---imosimpossiblelocationsetqc---compulsory'>*imosImpossibleLocationSetQC)</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#inout-water-test---imosinoutwaterqc---compulsory'>*imosInOutWaterQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#global-range-test---imosglobalrangeqc---compulsory'>*imosGlobalRangeQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#regional-range-test---imosregionalrangeqc---optional'>imosRegionalRangeQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-depth-test---imosimpossibledepthqc---compulsory'>*imosImpossibleDepthQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#rate-of-change-test---imosrateofchangeqc---optional'>imosRateOfChangeQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#stationarity-test---imosstationarityqc---optional'>imosStationarityQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#flag-inheritance-test-on-salinity---imossalinityfromptqc---compulsory'>*imosSalinityFromPTQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-side-lobe-contamination-test---imossidelobevelocitysetqc---compulsory'>*imosSideLobeVelocitySetQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-tilt-test---imostiltvelocitysetqc---compulsory'>*imosTiltVelocitySetQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#horizontal-velocity-test---imoshorizontalvelocitysetqc---compulsory'>*imosHorizontalVelocitySetQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#vertical-velocity-test---imosverticalvelocityqc---compulsory'>*imosVerticalVelocityQC*</a> (compulsory)<be></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-surface-detection-by-depth-test---imossurfacedetectionbydepthsetqc---optional'>imosSurfaceDetectionByDepthSetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-echo-intensity-test---imosechointensitysetqc---optional'>imosEchoIntensitySetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-echo-intensity-test---imosechointensityvelocitysetqc---optional'>imosEchoIntensityVelocitySetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-correlation-magnitude-test---imoscorrmagvelocitysetqc---compulsory'>*imosCorrMagVelocitySetQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-percent-good-test---imospercentgoodvelocitysetqc---optional'>imosPercentGoodVelocitySetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-error-velocity-test---imoserrorvelocitysetqc---optional'>imosErrorVelocitySetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#adcp-tier-2-profile-test---imostier2profilevelocitysetqc---optional'>imosTier2ProfileVelocitySetQC</a> (optional)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#historical-manual-qc-test---imoshistoricalmanualsetqc---compulsory'>*imosHistoricalManualSetQC*</a> (compulsory)<br></li>

<li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#timeseries-spike-quality-control-test---imostimeseriesspikeqc---optional'>imosTimeSeriesSpikeQC</a> (optional)<br></li>

</ol>

<h3>Profiles</h3>

In addition to the IMOS <a href='http://imos.org.au/fileadmin/user_upload/shared/IMOS%20General/documents/Facility_manuals/NRS_sampling_Manual_Data_Processing_Guide_Draftv1_5b_IngletonMorris.pdf'>ANMN standardised profiling CTD data post-processing procedures</a>, IMOS recommends applying the following tests to any CTD profile data which is imported in the toolbox:<br>
<br>
<ol><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-date-test---imosimpossibledateqc---compulsory'>*imosImpossibleDateQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-location-test---imosimpossiblelocationsetqc---compulsory'>*imosImpossibleLocationSetQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#inout-water-test---imosinoutwaterqc---compulsory'>*imosInOutWaterQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#global-range-test---imosglobalrangeqc---compulsory'>*imosGlobalRangeQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#impossible-depth-test---imosimpossibledepthqc---compulsory'>*imosImpossibleDepthQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#regional-range-test---imosregionalrangeqc---optional'>imosRegionalRangeQC</a> (optional)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#vertical-spike-test---imosverticalspikeqc---optional'>imosVerticalSpikeQC</a> (optional)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#density-inversion-test---imosdensityinversionsetqc---optional'>imosDensityInversionSetQC</a> (optional)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#flag-inheritance-test-on-salinity---imossalinityfromptqc---compulsory'>*imosSalinityFromPTQC*</a> (compulsory)<br>
</li><li><a href='https://github.com/aodn/imos-toolbox/wiki/QCProcedures#historical-manual-qc-test---imoshistoricalmanualsetqc---compulsory'>*imosHistoricalManualSetQC*</a> (compulsory)</li></ol>

<h2>IMOS procedures descriptions</h2>

The basis of most of these tests is described in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/CTD/Morello_et_al_2011.pdf'>Morello et al. 2011 paper</a>, <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/CTD/Morello_et_al_2014_QC_paper_MIO.pdf'>Morello et al. 2014 paper</a> and <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/CTD/ADCP_report2_26november2014_withpressure_v2.docx'>Mantovanelli report November 2014</a>.<br>
<br>
Variables mentioned below are IMOS parameters code and their definition can be found in <a href='https://github.com/aodn/imos-toolbox/blob/2.5/IMOS/imosParameters.txt'>IMOS\imosParameters.txt</a>.<br>
<br>
<h3>Impossible date test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosImpossibleDateQC.m'>imosImpossibleDateQC</a> - Compulsory</h3>

imosImpossibleDateQC checks that the TIME values are within an acceptable range. Because some instrument files contain the date information in binary format like the datenum Matlab format (decimal days from a specific date and time, where datenum('Jan-01-0000 00:00:00') returns the number 1) it is only possible to set up a generic test that only checks the full date range. Cheking the day, month, hour, minute or second values separately (minimum/maximum valid values for minutes, months, days in February, etc...) is not possible in our case.<br>
<br>
<table><thead><th> <b>Parameter checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TIME                      </td><td>1-Good data            </td><td>4-Bad data</td></tr></tbody></table>

The samples that pass the test are the one verifying <code>TIME &gt;= dateMin</code> and <code>TIME &lt;= dateMax</code>.<br>
<br>
An imosImpossibleDateQC.txt parameter file allows the user to define the dateMin and dateMax values. See default configuration below :<br>
<br>
<pre><code>dateMin = 01/01/2007<br>
dateMax = <br>
<br>
</code></pre>

By default, if dateMax is left empty then dateMax is the current date at the time of test.<br>
<br>
Since this test is critical, a warning message is displayed if some samples fail the test and an error message is raised when all points fail the test.<br>
<br>
<h3>Impossible location test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosImpossibleLocationSetQC.m'>imosImpossibleLocationSetQC</a> - Compulsory</h3>

imosImpossibleLocationSetQC checks the LATITUDE and LONGITUDE values against a nominal position and acceptable range for the relevant mooring site. Useful to detect typos in positions documented in the metadata/deployment database.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>LONGITUDE, LATITUDE        </td><td>1-Good data            </td><td>3-Bad data that are potentially correctable</td></tr></tbody></table>

The site name is retrieved from the deployment database in the field Site of the table DeploymentData and then IMOS sites information and parameters are read from <a href='https://github.com/aodn/imos-toolbox/blob/2.5/IMOS/imosSites.txt'>IMOS\imosSites.txt</a> for the relevant site. See example of default parameter file below :<br>
<br>
<pre><code>% Definitions and descriptions of IMOS moorings/stations sites.<br>
%<br>
% These information are used in impossible location QC test. <br>
% distanceKmPlusMinusThreshold overrules other thresholds.<br>
%<br>
% Format:<br>
%<br>
% name, nominalLongitude, nominalLatitude, longitudePlusMinusThreshold, latitudePlusMinusThreshold, distanceKmPlusMinusThreshold<br>
%<br>
NRSMAI, 	148.2333, 		-42.59667, 		0.025, 	0.025, 	2.5<br>
NRSNSI, 	153.58, 		-27.389, 		0.025, 	0.025, 	2.5<br>
...<br>
<br>
</code></pre>

The impossible location test can be performed according to 2 variations:<br>
<br>
<ul><li>distanceKmPlusMinusThreshold is not Nan (default case):<br>
The LONGITUDE and LATITUDE samples values that pass the test are the one verifying <code>distance between coordinates (LONGITUDE, LATITUDE) and (nominalLongitude, nominalLatitude) &lt;= distanceKmPlusMinusThreshold</code>.</li></ul>

In this case, positions are expected to be in a circle centered on the nominal position and which radius is distanceKmPlusMinusThreshold. LATITUDE and LONGITUDE are checked together as a position and gain the same flag.<br>
<br>
<ul><li>distanceKmPlusMinusThreshold is Nan :<br>
The LONGITUDE samples values that pass the test are the one verifying <code>LONGITUDE &gt;= nominalLongitude - longitudePlusMinusThreshold</code> and <code>LONGITUDE &lt;= nominalLongitude + longitudePlusMinusThreshold</code>.<br>
The LATITUDE samples values that pass the test are the one verifying <code>LATITUDE &gt;= nominalLatitude - latitudePlusMinusThreshold</code> and <code>LATITUDE &lt;= nominalLatitude + latitudePlusMinusThreshold</code>.</li></ul>

In this case, positions are expected to be in a square centered on the nominal position and which width is 2*longitudePlusMinusThreshold and height 2*latitudePlusMinusThreshold. LATITUDE and LONGITUDE are checked separately and gain their own flag.<br>
<br>
Since this test is critical and can easily be corrected, an error message is triggered if some samples fail the test.<br>
<br>
<h3>In/Out water test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosInOutWaterQC.m'>imosInOutWaterQC</a> - Compulsory</h3>

<h4>timeSeries mode:</h4>

imosInOutWaterQC flags any variable sample which TIME values are not between the first and last time when the instrument is actually in position collecting data for time series purpose. Between these two times, data is deliberately left non QC'd.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>Any variable               </td><td>0-No QC performed      </td><td>4-Bad data             </td></tr></tbody></table>

The samples that pass the test are the ones which TIME values are verifying <code>TIME &gt;= in water time</code> and <code>TIME &lt;= out water time</code>.<br>
<br>
<code>in water time</code> can be one of these date information taken from fields of the table DeploymentData in the deployment database, in this order of preference :<br>
<br>
<ol><li>TimeFirstGoodData : Time of first good data.<br>
</li><li>TimeFirstInPos : Time instrument first in position.<br>
</li><li>TimeFirstWet : Time instrument first in water.<br>
</li><li>TimeSwitchOn : Time instrument is switched on.</li></ol>

<code>out water time</code> can be one of these date information taken from fields of the table DeploymentData in the deployment database, in this order of preference :<br>
<br>
<ol><li>TimeLastGoodData : Time of last good data.<br>
</li><li>TimeLastInPos : Time instrument last in position.<br>
</li><li>TimeOnDeck : Time instrument on deck.<br>
</li><li>TimeSwitchOff : Time instrument is switched off.</li></ol>

<h4>profile mode:</h4>

imosInOutWaterQC test raises an error if time values are significantly out against the deployment database station times. In that case, the data processor needs to check and correct one or the other.<br>
<br>
<h3>Global range test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosGlobalRangeQC.m'>imosGlobalRangeQC</a> - Compulsory</h3>

imosGlobalRangeQC checks that the parameter's values are within a global valid range. The default list of parameters impacted by this test is found in <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosGlobalRangeQC.txt'>AutomaticQC\imosGlobalRangeQC.txt</a>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TEMP, PSAL, PRES, PRES_REL, DEPTH, CPHL, CHLU, CHLF, DOXY, DOX1, DOX2, UCUR, VCUR, WCUR, CDIR, CSPD</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The samples that pass the test are the ones which parameter's values are verifying <code>PARAMETER &gt;= validMin</code> and <code>PARAMETER &lt;= validMax</code>.<br>
<br>
The <a href='https://github.com/aodn/imos-toolbox/blob/2.5/IMOS/imosParameters.txt'>IMOS\imosParameters.txt</a> file contains validMin and validMax values for each IMOS parameters. The validMin and validMax values of the impacted parameters by this test have been set based on suggested values from the following documents : <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/argo-quality-control-manual-V2.7.pdf'>Argo quality control manual - Version 2.7, 3 January 2012</a> and <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/Recommendations_for_RTQC_procedures_V1_2.pdf'>EuroGOOS Recommendations for in-situ data Near Real Time Quality Control - Version 1.2, December 2010</a>.<br>
<br>
See below default list of impacted parameters by this test and their validMin / validMax values from imosParameters.txt file :<br>
<br>
<pre><code>%<br>
% A list of all IMOS compliant parameter names, associated standard names from version 20<br>
% (http://cf-pcmdi.llnl.gov/documents/cf-standard-names/standard-name-table/20/cf-standard-name-table.html/),<br>
% units of measurement, fill values, and valid min/max values. This list has been copied <br>
% verbatim from the IMOS NetCDF User's manual version 1.3, and the IMOS NetCDF <br>
% File Naming Convention version 1.3. Entries are in the following format:<br>
% <br>
%   parameter name, is cf parameter, standard/long name, units of measurement, data code, fillValue, validMin, validMax, NetCDF 3.6.0 type<br>
%<br>
% For parameters which are specified as a percentage, use the word 'percent' <br>
% in this file - this will be automatically converted into a '%' sign. This is <br>
% necessary because Matlab will interpret literal '%' signs as the beginining <br>
% of a comment.<br>
%<br>
<br>
CDIR,     1, direction_of_sea_water_velocity,                               Degrees clockwise from true North, V, 999999.0, 0.0,     360.0,    float<br>
CPHL,     1, mass_concentration_of_chlorophyll_in_sea_water,                mg m-3,                            K, 999999.0, 0.0,     100.0,    float<br>
CHLF,     1, mass_concentration_of_chlorophyll_in_sea_water,                mg m-3,                            K, 999999.0, 0.0,     100.0,    float<br>
CHLU,     1, mass_concentration_of_chlorophyll_in_sea_water,                mg m-3,                            K, 999999.0, 0.0,     100.0,    float<br>
CSPD,     1, sea_water_speed,                                               m s-1,                             V, 999999.0, 0.0,     10.0,     float<br>
DEPTH,    1, depth,                                                         m,                                 Z, 999999.0, -5.0,    12000.0,  float<br>
DOXY,     1, mass_concentration_of_oxygen_in_sea_water,                     kg m-3,                            O, 999999.0, 0.0,     29.0,     float<br>
DOX1,     1, mole_concentration_of_dissolved_molecular_oxygen_in_sea_water, umol l-1,                          O, 999999.0, 0.0,     900000.0, float<br>
DOX2,     1, moles_of_oxygen_per_unit_mass_in_sea_water,                    umol kg-1,                         O, 999999.0, 0.0,     880000.0, float<br>
PRES,     1, sea_water_pressure,                                            dbar,                              Z, 999999.0, -5.0,    12000.0,  float<br>
PRES_REL, 1, sea_water_pressure_due_to_sea_water,                           dbar,                              Z, 999999.0, -15.0,   12000.0,  float<br>
PSAL,     1, sea_water_salinity,                                            psu,                               S, 999999.0, 2.0,     41.0,     float<br>
TEMP,     1, sea_water_temperature,                                         Celsius,                           T, 999999.0, -2.5,    40.0,     float<br>
UCUR,     1, eastward_sea_water_velocity,                                   m s-1,                             V, 999999.0, -10.0,   10.0,     float<br>
VCUR,     1, northward_sea_water_velocity,                                  m s-1,                             V, 999999.0, -10.0,   10.0,     float<br>
WCUR,     1, upward_sea_water_velocity,                                     m s-1,                             V, 999999.0, -5.0,    5.0,      float<br>
</code></pre>

If valid ranges are not documented for a parameter or are of same value for Min and Max then the test is not performed.<br>
<br>
<h3>Regional range test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosRegionalRangeQC.m'>imosRegionalRangeQC</a> - Optional</h3>

imosRegionalRangeQC checks that the variables values are within a regional range which is site specific. This test is available at one's discretion who is fully aware of the regional ranges applied to his datasets. The default list of sites and variables impacted by this test is found below.<br>
<br>
<table><thead><th> <b>Sites and variables checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>See <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosRegionalRangeQC.txt'>AutomaticQC/imosRegionalRangeQC.txt</a></td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The samples that pass the test are the ones which parameters values are verifying <code>PARAMETER &gt;= regionalRangeMin</code> and <code>PARAMETER &lt;= regionalRangeMax</code>.<br>
Regional ranges are specified for each site and parameter in the AutomaticQC/imosRegionalRangeQC.txt parameter file.<br>
<br>
See example of default parameter file below :<br>
<br>
<pre><code>% Definitions and descriptions of IMOS moorings/stations sites regional ranges.<br>
%<br>
% These information are used in the regional range QC test.<br>
% These thresholds values were taken from an histogram distribution<br>
% analysis either from historical water samples or in-situ sensor data<br>
%<br>
% Format:<br>
%<br>
% siteName, IMOSParameter, regionalRangeMin, regionalRangeMax<br>
%<br>
NRSNSI, PSAL, 31.3, 38.7<br>
NRSNSI, TEMP, 9, 33<br>
NRSMAI, PSAL, 27.5, 38.9<br>
NRSMAI, TEMP, 5, 25<br>
...<br>
<br>
</code></pre>

If regional ranges are not documented for a site and parameter, or are of same value for Min and Max then the test is not performed.<br>
<br>
The test is not performed and a warning message is displayed if the current processed site is not documented in the parameter file.<br>
<br>
<h3>Impossible depth test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosImpossibleDepthQC.m'>imosImpossibleDepthQC</a> - Compulsory</h3>

<h4>timeSeries mode:</h4>

<img src='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/impossibleDepthIllustration.png' />

imosImpossibleDepthQC checks that the pressure/depth data are given within an acceptable range. Basically, the test checks that the instrument is close to its nominal depth, allowing enough flexibility to cope with possible mismatch between nominal and actual depth when deployed, and knock down events related to strong current events.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>PRES, PRES_REL, DEPTH      </td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The samples that pass the test are the ones which depth values are verifying <code>DEPTH &gt;= lower bound</code> and <code>DEPTH &lt;= upper bound</code>:<br>
<br>
<ul><li><code>upper bound = instrument nominal depth - allowed maximum mismatch between nominal and actual depth</code>
</li><li><code>lower bound = instrument nominal depth + allowed maximum mismatch between nominal and actual depth + allowed minimum distance between site nominal depth and instrument depth * (1 - cos(allowed maximum knock down angle)</code></li></ul>

Indeed, a greater range should be allowed for instruments close to the surface and which site is deep (during strong current events an instrument on a mooring is more likely to drop than rise from its nominal depth), with :<br>
<br>
<ul><li><code>minimum distance between site nominal depth and instrument depth = site nominal depth - (instrument nominal depth + allowed maximum mismatch between nominal and actual depth)</code></li></ul>

The allowed maximum mismatch between nominal and actual depth and allowed maximum knock down angle values can be modified in the imosImpossibleDepth.txt parameter file. Default values have been set respectively to 15m and 70deg. These values are based on experience should be updated if greater values are experienced.<br>
<br>
Finally, the resulting possible depth range cannot be out of the water or deeper than the relevant site nominal depth + allowed maximum mismatch between nominal and actual depth.<br>
<br>
If the site nominal depth is not documented, then the site depth at deployment is used.<br>
If the instrument nominal depth is not documented, then the instrument nominal height and site nominal depth (or site depth at deployment) are used.<br>
<br>
The test is not performed and a warning is diplayed if there is not enough nominal depth/height information provided.<br>
<br>
<h4>profile mode:</h4>

imosImpossibleDepthQC checks that the depth/pressure values are between 0 and BOT_DEPTH + 20%. If dealing with a dimension an error message is raised (CTD processing and/or site_nominal_depth / site_depth_at_station need to be checked), otherwise the usual flagging is performed.<br>
<br>
<h3>Vertical spike test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosVerticalSpikeQC.m'>imosVerticalSpikeQC</a> - Optional</h3>

imosVerticalSpikeQC is looking for spikes among vertically adjacent triplet of samples. <b>This test is for profile mode only</b> and is available at one's discretion who is fully aware of the algorithm and flags used.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TEMP, PSAL, PRES, PRES_REL, DEPTH, CPHL, CHLU, CHLF, DOXY, DOX1, DOX2</td><td>1-Good data            </td><td>3-Bad data that are potentially correctable</td></tr></tbody></table>

The algorithm used here is the same used by the Australian National Mooring Facility Ocean Gliders (<a href='http://www2.sese.uwa.edu.au/~hollings/anfog/index.php'>ANFOG</a>) and ARGO's spike test.<br>
<br>
The samples that pass the test are the ones with parameter's value Vn verifying the test <code>|Vn - (Vn+1 + Vn-1)/2| - |(Vn+1 - Vn-1)/2| &lt;= threshold</code>.<br>
<br>
The provided failing flag is deliberately set to 3 (Bad data that are potentially correctable). This kind of test cannot be right in any case so we want to use another flag than the 4 (Bad data) to attract the user's attention on specific areas in the profile that need a closer look and investigation before use.<br>
<br>
An imosVerticalSpikeQC.txt parameter file allows the user to define the threshold values to use. See default parameter file below :<br>
<br>
<pre><code>TEMP = 6<br>
PSAL = 0.9<br>
PRES = 3<br>
PRES_REL = 3<br>
DEPTH = 3<br>
CPHL = PABIM<br>
CHLU = PABIM<br>
CHLF = PABIM<br>
DOXY = PABIM<br>
DOX1 = PABIM<br>
DOX2 = PABIM<br>
</code></pre>

PABIM is equivalent to the following formula :<br>
<br>
<pre><code>|median(Vn-2,Vn-1,Vn,Vn+1,Vn+2)| + |standard_deviation(Vn-2,Vn-1,Vn,Vn+1,Vn+2)|<br>
</code></pre>

Threshold values have been set based on suggested values from the following documents : <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/argo-quality-control-manual-V2.7.pdf'>Argo quality control manual - Version 2.7, 3 January 2012</a>, <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/Recommendations_for_RTQC_procedures_V1_2.pdf'>EuroGOOS Recommendations for in-situ data Near Real Time Quality Control - Version 1.2, December 2010</a> and <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/PABIM_white_book_version1.3.pdf'>PABIM White Book on Oceanic Autonomous Platforms for Biogchemical Studies: Instrumentation and Measure - Version 1.3, February 2010</a>.<br>
<br>
<h3>Density inversion test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosDensityInversionSetQC.m'>imosDensityInversionSetQC</a> - Optional</h3>

imosDensityInversionSetQC flags bad any PSAL + TEMP + CNDC + DENS value that shows an inversion in density or an increase/decrease in density that is greater than a threshold set in imosDensityInversionSetQC.txt.<b>This test is for profile mode only</b> and is available at one's discretion who is fully aware of the algorithm and flags used.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TEMP, PSAL, CNDC, DENS</td><td>1-Good data            </td><td>4-Bad data</td></tr></tbody></table>

The algorithm used here is the same used by Argo Quality Control manual v2.7:<br>
<br>
<code>This test compares potential density between valid measurements in a profile, in both
directions, i.e. from top to bottom, and from bottom to top. Values of temperature and
salinity at the same pressure level P i should be used to compute potential density ρ i (or σ i
= ρ i − 1000) kg m −3 , referenced to the mid-point between P i and the next valid pressure
level P i+1 . A threshold of 0.03 kg m −3 should be allowed for small density inversions.
Action: From top to bottom, if the potential density calculated at the greater pressure is
less than that calculated at the lesser pressure by more than 0.03 kg m −3 , both the
temperature and salinity values should be flagged as bad data. From bottom to top, if the
potential density calculated at the lesser pressure is greater than that calculated at the
greater pressure by more than 0.03 kg m −3 , both the temperature and salinity values
should be flagged as bad data. Bad temperature and salinity values should be removed
from the TESAC distributed on the GTS.</code>.<br>
<br>
An imosDensityInversionSetQC.txt parameter file allows the user to define the threshold values to use. See default parameter file below :<br>
<br>
<pre><code>threshold = 0.03</code></pre>
<br>
<h3>Rate of change test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosRateOfChangeQC.m'>imosRateOfChangeQC</a> - Optional</h3>

imosRateOfChangeQC is looking for important changes in values among temporally adjacent triplet (or pair) of samples. This test is mostly useful for time series data and is available at one's discretion who is fully aware of the algorithm and flags used.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TEMP, PSAL, PRES, PRES_REL, DEPTH, CPHL, CHLU, CHLF, DOXY, DOX1, DOX2, UCUR, VCUR, WCUR, CSPD</td><td>1-Good data            </td><td>3-Bad data that are potentially correctable</td></tr></tbody></table>

The samples that pass the test are the ones with parameter's value Vn verifying the test <code>|Vn - Vn-1| + |Vn - Vn+1| &lt;= 2*(threshold)</code>.<br>
<br>
If the previous (or following) sample is missing then the test becomes <code>|Vn - Vn-1| &lt;= 1*(threshold)</code> (respectively <code>|Vn - Vn+1| &lt;= 1*(threshold)</code>).<br>
<br>
It is only considering adjacent samples with flags lower or equal to 3 (Bad data that are potentially correctable). If the test involves consecutive samples with a time period greater than 1h between them then the test is cancelled for this triplet or pair.<br>
<br>
The provided failing flag is deliberately set to 3 (Bad data that are potentially correctable). This kind of test cannot be right in any case so we want to use another flag than the 4 (Bad data) to attract the user's attention on specific areas in the time series that need a closer look and investigation before use.<br>
<br>
An imosRateOfChangeQC.txt parameter file allows the user to define the threshold values to use. See default parameter file below :<br>
<br>
<pre><code>TEMP = 2*stdDev<br>
PSAL = 2*stdDev<br>
PRES = 2*stdDev<br>
PRES_REL = 2*stdDev<br>
DEPTH = 2*stdDev<br>
CPHL = 2*stdDev<br>
CHLU = 2*stdDev<br>
CHLF = 2*stdDev<br>
DOXY = 2*stdDev<br>
DOX1 = 2*stdDev<br>
DOX2 = 2*stdDev<br>
UCUR = 2*stdDev<br>
VCUR = 2*stdDev<br>
WCUR = 2*stdDev<br>
CSPD = 2*stdDev<br>
</code></pre>

Threshold values have been set based on suggested values from the following document : <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/argo-quality-control-manual-V2.7.pdf'>Argo quality control manual - Version 2.7, 3 January 2012</a> and <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/Recommendations_for_RTQC_procedures_V1_2.pdf'>EuroGOOS Recommendations for in-situ data Near Real Time Quality Control - Version 1.2, December 2010</a>.<br>
<br>
By default, the gradient is compared to 2 times the standard deviation observed on the first month of 'Good' data so far (which means taking into account only the data with flags lower or equal to 2 (Probably good) that have been provided by previously performed QC tests).<br>
<br>
<h3>Stationarity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosStationarityQC.m'>imosStationarityQC</a> - Optional</h3>

imosStationarityQC checks that consecutive equal values of a parameter don't exceed a maximum number. This test is available at one's discretion who is fully aware of the algorithm and flags used.<br>
<br>
The algorithm used is based on the stationarity test from <a href='http://www.jodc.go.jp/info/ioc_doc/Manual/mg26.pdf'>IOC</a>. The default list of parameters impacted by this test is found in imosGlobalRangeQC.txt.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>TEMP, PSAL, PRES, PRES_REL, DEPTH, CPHL, CHLU, CHLF, DOX1, DOX2, UCUR, VCUR, WCUR, CDIR, CSPD</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The samples with consecutive equal values that pass the test are the ones verifying the test <code>number of consecutive points &lt;= 24*(60/delta_t)</code> with delta_t the sampling interval in minutes.<br>
<br>
It is only considering adjacent samples with flags lower or equal to 3 (Bad data that are potentially correctable).<br>
<br>
<h3>Flag inheritance test on Salinity - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosSalinityFromPTQC.m'>imosSalinityFromPTQC</a> - Compulsory</h3>

imosSalinityFromPTQC checks that any salinity measurement has its flag equals or greater than any pressure/depth, conductivity and temperature measurements on the same sample. If not, it gives the highest observed flag. When depth exists, pressure flags are not taken into accountso that re-calculated "good" depth from nearby P sensor has priority over a failing pressure.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>PSAL                       </td><td>1-Good data            </td><td>highest flag from temperature, depth and pressure measurements of the same sample</td></tr></tbody></table>

<h3>ADCP side lobe contamination test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosSideLobeVelocitySetQC.m'>imosSideLobeVelocitySetQC</a> - Compulsory</h3>

imosSideLobeVelocitySetQC finds for each timestamp what is the HEIGHT_ABOVE_SENSOR from which any data sample is contaminated by side lobes effect (close to the surface or bottom). Impacted data samples are then flagged accordingly. This test can be applied on any ADCP data providing we know the beam angle of the ADCP transducer. It is based on Nortek's <a href='https://support.nortekgroup.com/hc/en-us/article_attachments/4528530265372/N3015-031_ComprehensiveManual_ADCP_0322-compressed.pdf'>documentation</a>.<br>
<br>
In the case of upward looking ADCPs, the measured depth at the instrument is the distance to surface, while with downward looking ones the distance to surface is global attribute site_nominal_depth or site_depth_at_deployment - measured depth at the instrument.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The samples that pass the test are the ones with HEIGHT_ABOVE_SENSOR values verifying <code>depth of bin &gt; contaminated depth</code> with <code>contaminated depth = instrument depth - (instrument depth * cos(beam angle) - 1/2 * bin size)</code>. The following figure illustrates the case of an ADCP set on the sea bottom :<br>
<br>
<img src='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/images/sideLobeEffect.png' />

Adding 1/2 of the size of a bin to the theoretical contaminated depth enables us to be conservative in order to make sure that the data in the first bin below the contaminated depth hasn't been computed from any contaminated signal.<br>
<br>
<h3>ADCP tilt test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosTiltVelocitySetQC.m'>imosTiltVelocitySetQC</a> - Compulsory</h3>

imosTiltVelocitySetQC is a two-level test which flags velocity data depending on the tilt values. Most ADCPs see their performance degraded with increasing tilt.<br>
<br>
For RDI ADCPs, compass measurements are affected and fail to meet specifications when a first tilt threshold is exceeded. When the second threshold is exceeded coordinates transform and bin-mapping operations are also affected.<br>
<br>
For Nortek ADCPs, velocity data accuracy fails to meet specifications when the first tilt threshold is exceeded. When the second is exceeded then velocity data becomes unreliable.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>two-level flag         </td></tr></tbody></table>

For each sample, the tilt is computed using the following formula : <code>TILT = acos(sqrt(1 - sin(ROLL)^2 - sin(PITCH)^2))</code>

A whole profile is then flagged with the relevant flag any time the tilt is greater than one of the two identified thresholds.<br>
<br>
Default thresholds have been identified based on RDI and Nortek documentation as well as on communications with RDI technicians, and are stored in imosTiltVelocitySetQC.txt for the following instruments :<br>
<br>
<table><thead><th> <b>Make/Model</b> </th><th> <b>First tilt treshold</b> </th><th> <b>Second tilt Threshold</b> </th><th> <b>First flag</b> </th><th> <b>Second flag</b> </th></thead><tbody>
<tr><td>sentinel           </td><td>15                          </td><td>22                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr>
<tr><td>monitor            </td><td>15                          </td><td>22                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr>
<tr><td>longranger         </td><td>15                          </td><td>50                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr>
<tr><td>long ranger        </td><td>15                          </td><td>50                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr>
<tr><td>quartermaster      </td><td>15                          </td><td>50                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr>
<tr><td>nortek             </td><td>20                          </td><td>30                            </td><td>2 Probably_good_data                 </td><td>3 Bad_data_that_are_potentially_correctable                  </td></tr></tbody></table>

<h3>Horizontal velocity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosHorizontalVelocitySetQC.m'>imosHorizontalVelocitySetQC</a> - Compulsory</h3>

imosHorizontalVelocitySetQC checks horizontal velocity values against a maximum threshold.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, CSPD           </td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

Samples that pass the test are the ones verifying <code>|UCUR + i*VCUR| &lt;= hvel</code>.<br>
<br>
With <b><code>hvel</code> default value of 2.0m.s-1</b> stored in imosHorizontalVelocitySetQC.txt.<br>
<br>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>

<h3>Surface Detection By Depth Test - <a href='https://github.com/aodn/imos-toolbox/blob/2.6/AutomaticQC/imosSurfaceDetectionByDepthSetQC.m'>imosSurfaceDetectionByDepthSetQC</a> - Optional</h3>

This test detects the bottom or sea surface based on the deployment metadata and the beam length, by comparing the beam length of the ADCP, the instrument depth, and site depth. The marking is based on simple length comparison against the "visible water column" at a given time for the adcp instrument. Both upward/downward looking instruments are supported. See also `IMOS.adcp.bin_in_water`.


<br><h3>Vertical velocity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosVerticalVelocityQC.m'>imosVerticalVelocityQC</a> - Compulsory</h3></br>

imosVerticalVelocityQC checks vertical velocity values against a maximum threshold.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>WCUR                       </td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

Samples that pass the test are the ones verifying <code>|WCUR| &lt;= vvel</code>.<br>
<br>
With <b><code>vvel</code> default value of 0.2m.s-1</b> stored in imosVerticalVelocityQC.txt.<br>
<br>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>
<br>

<h3>ADCP echo intensity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.6/AutomaticQC/imosEchoIntensitySetQC.m'>imosEchoIntensitySetQC</a> - Optional</h3>

imosEchoIntensitySetQC looks at the difference in echo intensity between adjacent vertical bins. When this difference is greater than a certain threshold, the bin is marked as bad.

The test is more flexible than the original EchoIntensityVelocitySetQC (see below), in the sense that the test can be executed only from a pre-defined bin-number - `bound_by_index` (e.g. mark only from bin number=10), be clipped to depth levels - `bound_by_depth` (mark only above/below =100m), and if we should expand/propagate a bad bin flag to other bins further away from the instrument - `propagate` flag.

This test is available at one's discretion who is fully aware of the algorithm and <b>demands expertise to set relevant thresholds for each dataset</b>.<be>

<h3>ADCP echo intensity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosEchoIntensityVelocitySetQC.m'>imosEchoIntensityVelocitySetQC</a> - Optional</h3>

imosEchoIntensityVelocitySetQC looks at the difference in echo intensity between adjacent vertical bins. When this difference is greater than a certain threshold for at least 3 beams, this means an obstacle (surface or bottom) is detected and from there, any further bin is flagged bad. This test is also available at ones discretion who is fully aware of the algorithm and <b>demands expertise to set relevant thresholds for each dataset</b>.<br>
<br>
This test raises a warning if applied without ABSICn being vertically bin-mapped.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

<ol><li><code>ABSICn(current bin)-ABSICn(previous bin) 	&lt;= ea_thresh</code> (performed on the 4 beams, we look at the difference in amplitude between vertically consecutive pair of bins. At least 3 beams differences must be less than ea_thresh in order to pass the test. When a bin is flagged bad, then all the bins further it are flagged bad as well.).</li></ol>

With <b><code>ea_thresh</code> default value of 30 counts</b> suggested by Janet Sprintall for the RDI Workhorse Quartermaster ADCP 300kHz. <b>However relevant threshold value needs to be set for each dataset!</b> It is stored in imosEchoIntensityVelocitySetQC.txt.<br>
<br>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>
<br>
<h3>ADCP correlation magnitude test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosCorrMagVelocitySetQC.m'>imosCorrMagVelocitySetQC</a> - Compulsory</h3>

imosCorrMagVelocitySetQC test checks that there is sufficient signal to noise ratio to obtain good quality data via the measure of a pulse-to-pulse correlation in a ping. At each bin, if at least 2 beams see their correlation value greater than a threshold value then the sample at that bin passes the test.<br>
<br>
This test raises a warning if applied without CMAGn being vertically bin-mapped.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

<ol><li><code>CMAGn 								&gt;  cmag</code> (performed on the 4 beams, at least 2 must be greater than cmag in order to pass to the test)</li></ol>

With <b><code>cmag</code> default value of 64</b> suggested by <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/Alessandra_Mantovanelli/ADCP_report2_26november2014_withpressure_v2.docx'>Alessandra Mantovanelli's report</a>. <b>However, relevant threshold value might need to be set for each dataset.</b> It is stored in imosCorrMagVelocitySetQC.txt.<br>
<br>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>
<br>
<h3>ADCP percent good test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosPercentGoodVelocitySetQC.m'>imosPercentGoodVelocitySetQC</a> - Optional</h3>

imosPercentGoodVelocitySetQC test checks that the percentage of good 3 beams and 4 beams solutions is greater than a certain threshold. A percentage of bad solution is based on low correlation and fish detection. This test is available at ones discretion who is fully aware of the algorithm and <b>demands expertise to set relevant thresholds for each dataset</b>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

<ol><li><code>PERG1 + PERG4 								&gt; pgood</code> (performed on the 1st and 4th value only: represents the percentage good of 3 and 4 beam solutions in earth coordinates configuration)</li></ol>

With <b><code>pgood</code> default value of 50%</b> suggested Janet Sprintall for the RDI Workhorse Quartermaster ADCP 300kHz. <b>However relevant threshold value needs to be set for each dataset!</b> It is stored in imosPercentGoodVelocitySetQC.txt.<br>
<br>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>. Thanks to Rebecca Cowley (CSIRO Hobart) this procedure has been corrected from a mis-interpretation, putting more faith into the original document from RDI <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/ADCP_Data_QA-QC_App_Note.pdf'>Darryl R Symonds (2006)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>
<br>
<h3>ADCP error velocity test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosErrorVelocitySetQC.m'>imosErrorVelocitySetQC</a> - Optional</h3>

imosErrorVelocitySetQC test checks that the horizontal error velocity (difference between two independent estimates, basically two pair of beams) is smaller than a certain threshold so that the assumption of horizontal flow homogeneity is reasonable. This test is only available in 4 beams solution and shouldn't flag as bad any 3 beam solution. This test is available at ones discretion who is fully aware of the algorithm and <b>demands expertise to set relevant thresholds for each dataset</b>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data or 2-Probably good data if ECUR is NaN</td><td>4-Bad data             </td></tr></tbody></table>

<ol><li>Good data if: <code>ECUR &gt;= ervm - err_vel & ECUR &lt;= ervm + err_vel</code>; </li>
<li>NaNs means 3 beam solution only and should not fail this test but gain a probably good flag instead  </li></ol>

With: 
<li><code>ervm</code> the <code>ECUR</code> mean, this is to account for the fact that the error velocity is very rarely centered around zero. </li>
<li><b><code>err_vel</code> default value of 0.15m.s-1</b> suggested Janet Sprintall for the RDI Workhorse Quartermaster ADCP 300kHz. <b>However relevant threshold value needs to be set for each dataset!</b> It is stored in imosErrorVelocitySetQC.txt.<br>
<br></li>
This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). Its result specified the default parameters values used in the QC procedure.<br>
<br>
<h3>ADCP tier 2 profile test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosTier2ProfileVelocitySetQC.m'>imosTier2ProfileVelocitySetQC</a> - Optional</h3>

imosTier2ProfileVelocitySetQC test checks that more than 50% of the bins in the water column (imosEchoIntensityVelocitySetQC test gives where the surface/bottom starts) in a profile have passed all of the 5 other velocity tests otherwise the entire profile fails. This test is available at ones discretion who is fully aware of the algorithm and <b>demands expertise to set relevant thresholds for each dataset</b>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data            </td><td>4-Bad data             </td></tr></tbody></table>

The bin samples that pass the test are the ones passing the 5 sub-tests and which belong to a profile which has less than 50% of its bins failing the 5 sub-tests :<br>
<br>
<ol><li>imosHorizontalVelocitySetQC<br>
</li><li>imosVerticalVelocityQC<br>
</li><li>imosErrorVelocitySetQC<br>
</li><li>imosPercentGoodVelocitySetQC<br>
</li><li>imosCorrMagVelocitySetQC</li></ol>

This test is part of a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>. Thanks to Rebecca Cowley (CSIRO Hobart) this procedure has been corrected from a mis-interpretation, putting more faith into the original document from RDI <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/ADCP_Data_QA-QC_App_Note.pdf'>Darryl R Symonds (2006)</a>.<br>
<br>
<h3>Historical manual QC test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/imosHistoricalManualSetQC.m'>imosHistoricalManualSetQC</a> - Compulsory</h3>

Anytime a manual QC is performed, a .mqc file is created/updated with a new information about what has been flagged where and with with which flag and comment. The file is at the same location as the input file and has the same radical name.<br>
<br>
imosHistoricalManualSetQC QC procedure reads any existing .mqc file so that any manual QC is automatically re-applied.<br>
<br>
<h2>Other procedures descriptions</h2>

These QC procedures are still under development/validation and should only be used with full knowledge for test purpose. IMOS do not recommend these tests to be performed on data files that will be sent to AODN data centre.<br>
<br>
# climatologyRangeQC<br>
# teledyneSetQC<br>
<br>
<h3>Climatology range test - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/climatologyRangeQC.m'>climatologyRangeQC</a></h3>

climatologyRangeQC checks parameter's values against a climatology. In order to perform this test, you need a climatology file for each of your mooring site. In your toolboxProperties.txt configuration file, make sure the directory where lay those climatology files is documented :<br>
<br>
<pre><code>% default directory for climatology data<br>
importManager.climDir = E:\Documents and Settings\ggalibert\My Documents\IMOS_toolbox\data_files_examples\CLIMATOLOGIES\<br>
</code></pre>

Examples of climatology files and documents detailing the methodology applied to create them can be found <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/climatologyRange'>here</a>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>Any parameter found in the climatology file</td><td>1-Good data            </td><td>3-Bad data that are potentially correctable</td></tr></tbody></table>

The samples that pass the test are the ones which parameters values are verifying <code>PARAMETER &gt;= climatologyRangeMin</code> and <code>PARAMETER &lt;= climatologyRangeMax</code>.<br>
Climatology ranges are specified in a generic way in the AutomaticQC/climatologyRangeQC.txt parameter file.<br>
<br>
See example of default parameter file below :<br>
<br>
<pre><code>rangeMin = min(mean - 6*stdDev, mini-2*stdDev)<br>
rangeMax = max(mean + 6*stdDev, maxi+2*stdDev)<br>
</code></pre>

Parameters <code>mean</code>, <code>stdDev</code>, <code>mini</code> and <code>maxi</code> are respectively the mean, standard deviation, minimum value and maximum value from a temporal bin at a specific depth, found in the relevant climatology file. For each data sample, the relevant parameters are extracted so that they fall within the proper temporal bin and the climatology depth is the nearest from the actual depth of the sample.<br>
<br>
The provided failing flag is deliberately set to 3 (Bad data that are potentially correctable). This kind of test cannot be right in any case so we want to use another flag than the 4 (Bad data) to attract the user's attention on specific areas in the time series that need a closer look and investigation before use.<br>
<br>
If the site information is not documented in the metadata, the data set doesn't contain any depth variable or the according climatology file is not found then test is not performed and a warning is displayed.<br>
<br>
If a sample has its depth value further than the closest depth in the climatology + 2 times the vertical resolution of this climatology then this sample won't be QC'd.<br>
<br>
<h3>Teledyne ADCP tests - <a href='https://github.com/aodn/imos-toolbox/blob/2.5/AutomaticQC/teledyneSetQC.m'>teledyneSetQC</a> - Optional</h3>

imosTeledyneSetQC works for any 4 beam ADCP which provides horizontal and vertical current velocity <b>and</b> quality parameters ECUR(error_sea_water_velocity), ADCP_GOOD(adcp_percentage_good), ABSI(acoustic_backscatter_intensity) and ADCP_CORR(adcp_correlation_magnitude). These parameters are basically provided by all the Workhorse ADCPs manufactured by Teledyne RD Instruments. This test is available at ones discretion who is fully aware of the algorithm used. This powerful test however <b>demands expertise to set relevant thresholds for each dataset</b>.<br>
<br>
<table><thead><th> <b>Parameters checked</b> </th><th> <b>Pass test flag</b> </th><th> <b>Fail test flag</b> </th></thead><tbody>
<tr><td>UCUR, VCUR, WCUR, CSPD, CDIR</td><td>1-Good data or 2-Probably good data if ECUR is NaN</td><td>4-Bad data             </td></tr></tbody></table>

This test can be decomposed in the 6 following sub-tests.<br>
<br>
The bin samples that pass the test are the ones passing the 6 sub-tests and which belong to a profile which has less than 50% of its bins failing the 5 first sub-tests :<br>
<br>
<ol><li><code>|ECUR| 										&lt;=  err_vel</code> (NaNs means 3 beam solution only and should not fail this test but gain a probably good flag instead)<br>
</li><li><code>PERG1 + PERG4 								&gt; pgood</code> (performed on the 1st and 4th value only: represents the percentage good of 3 and 4 beam solutions in earth coordinates configuration)<br>
</li><li><code>CMAGn 								&gt;  cmag</code> (performed on the 4 beams, at least 2 must be greater than cmag in order to pass to the test)<br>
</li><li><code>|WCUR| 										&lt;  vvel</code> (NaNs are not failing this test, they should be flagged anyway by the global range test)<br>
</li><li><code>|UCUR + i*VCUR| 							&lt;  hvel</code> (NaNs are not failing this test, they should be flagged anyway by the global range test)<br>
</li><li><code>ABSIn(current bin)-ABSIn(previous bin) 	&lt;= ea_thresh</code> (performed on the 4 beams, we look at the difference in amplitude between vertically consecutive pair of bins. At least 3 beams differences must be less than ea_thresh in order to pass the test. When a bin is flagged bad, then all the bins above it are flagged bad as well.).</li></ol>

It is based on a procedure implemented by the U.S. National Data Buoy Center, MI, and detailed in <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/adcp_qc.pdf'>Crout et al. (2005)</a>.<br>
<br>
However, thanks to Rebecca Cowley (CSIRO Hobart) this procedure has been corrected from a mis-interpretation, putting more faith into the original document from RDI <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/ADCP_Data_QA-QC_App_Note.pdf'>Darryl R Symonds (2006)</a>.<br>
<br>
This same methodology has been applied for the Quality Control of the mooring data collected during the INSTANT (International Nusantara STratification ANd Transport program) deployments in the outflow straits - Lombok Strait and Timor Passage. In addition, the determination of the parameters used in this methodology has been described by Janet Sprintall (2007) in this <a href='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/INSTANTdataQC_v5.pdf'>document</a> (see Appendix 2). The result is as follow and specifies the default parameters values used in the QC procedure :<br>
<br>
<img src='https://raw.githubusercontent.com/wiki/aodn/imos-toolbox/documents/QC/ADCP/QC_tests_RDI.png' />

The teledyneSetQC.txt parameter file allows the user to change these parameters (speeds are in m/s). By default, chosen parameters are those which have been determined by Janet Sprintall for the RDI Workhorse Quartermaster ADCP 300kHz. See example below :<br>
<br>
<pre><code>err_vel   = 0.15<br>
pgood     = 50<br>
cmag      = 110<br>
vvel      = 0.2<br>
hvel      = 2.0<br>
ea_thresh = 30<br>
<br>
</code></pre>

<b>However relevant thresholds need to be set for each dataset and no default set of thresholds can cover all possible datasets!</b>

This test raises a warning if applied without CMAGn and ABSIn being vertically bin-mapped.

<h3>TimeSeries Spike Quality Control test - <a href='https://github.com/aodn/imos-toolbox/blob/2.6/AutomaticQC/imosTimeSeriesSpikeQC.m'>imosTimeSeriesSpikeQC</a> - Optional</h3>

The IMOS TimeSeries Spike Quality Control Test provides both an automatic and interactive way to detect spikes in Time series.

The implementation of this test spans releases 2.6.6 (non-burst data) and 2.6.7 (burst data/interactivity) through the IMOSTimeSeriesSpikeQC function.

This general function allows one to detect spikes in both burst and non-burst data, with different tests and parameters, on a per variable basis. The selection of which spike test to use in each variable is handled by a UI element. Moreover, a preview option allows the operator to change test parameters and see results immediately.


![spikeqc_preview_window](https://user-images.githubusercontent.com/1202691/87906896-d7ac5a00-caa6-11ea-967f-7c349d4ca28c.png)

The figure above shows a typical preview window of the imosTimeSeriesSpikeQC test for burst-data.


This method is optional. It's also particular in the sense that it can use other QC results, such as from InOutOfWaterQC, to clip the series and ignore invalid data that occurs continuously from the start and towards the end of the series. This clipping is done only with continuous invalid data, while any manual or intermittent bad QC values found in between are used within the QC test.


For Non-burst data, the following methods are available for spike classifications:

- Despiking1 - OTSU Thresholding with a Savitzky-Golay Filter.

This method works by applying the OTSU threshold method on the high-frequency portion of a signal. The high-frequency samples are computed by filtering out the low-frequency response with a Savitzky-Golay filter. Hence, the global OTSU threshold is computed only over a certain noise level, defined by the filter options. The Savitzky-Golay filter is a smoothing filter that uses a local least-squares polynomial approximation. It can be compared to a moving average, but with convolution weights defined by a polynomial. This dual-step method is used in the same way as the OTSU threshold.

The function requires four parameters:

    a. An odd window - an odd integer to define the weight/coefficient distribution of the convolution. If even windows are provided, the nearest lower odd number is used.
    b. Polynomial order - an integer to define the polynomial fit within the window (2-quadratic, 3-cubic, etc.)
    c. Number of Histogram bins - an integer number of histogram bins for the OTSU threshold.
    d. scale factor - a float to scale the OTSU threshold.

The naming convention was also kept. This method assumes that 1. the spike is contained within a (high) frequency band, 2. its amplitude is high and significant at the noise level, and 3. the spike is within the window. The method is useful to detect singleton spikes with high amplitude. However, the method may fail to detect small-amplitude spikes (given a global threshold), and is prone to false-positives, particularly if the signal is not smooth (sharp gradients relative to the window). The method is also not well-defined for non-equally spaced data. Bigger windows may also lead to no detections at the start/beginning of the time series.

The implementation of the filter was kept as originally provided, but with slight modifications and refactoring. These modifications are mostly to allow dynamical values for histogram bins and scale parameters (c,d).  Original code was provided by Ken Ridgway. The figure below exemplifies the case where this classifier creates false-positives in the presence of noise. Some of the false-positives can still be removed by using a large window, but at the expense of a lower number of detections in other places.

![otsu_savgol](https://user-images.githubusercontent.com/1202691/87519746-6135e380-c6c5-11ea-9730-456b9fdb7e24.png)


- Despiking2 - OTSU Threshold method.

The method works by computing a threshold based on the inter variance of histogram bins. The threshold is global and based on the maximum inter-bin variance. The method is useful to split bi-modal data, and in its original form depends only on the number of histogram bins. The typical usage here is to binary split a population based on the threshold. Here, we mark all values above the computed threshold as a spike. The canonical reference for the method is **Otsu1979**, and usage is extensively reported in analytical chemistry and image processing literature.

The implementation here depends on three parameters:

	a. Number of Histogram bins - an integer number of histogram bins.
	b. Scale factor - a float weighting factor for the threshold.
	c. Centralisation - a boolean switch to centralize/average consecutive values above the threshold

The naming convention (despiking2) was kept, with the addition of the algorithm name. The code was refactored from its original version and the centralisation was shifted from leftmost index to rightmost index, since the signal is differentiated (```ceiling```). The original code was provided by Ken Ridgway.

The method is useful for few and large amplitude spikes. In the presence of realistic signals, with trend and noise, the method usually fails for visible and limited amplitude spikes. The figure below shows how a simple global threshold, apart from detecting most spikes, still miss some relatively small amplitude ones.

![otsu](https://user-images.githubusercontent.com/1202691/87519752-62671080-c6c5-11ea-92c6-5f8cdd15e769.png)


- Hampel method.

This is a robust (in the statistical sense) method that uses the concept of a moving median over a window to compute the position and the median absolute deviation (MAD) for scale (variability). It's comparable to the dual-step method above, but using robust statistical moments with a local threshold (within a window). The robustness came from the ability of the estimators to be less sensitive to large variations within the window, and thus be less affected by outliers within the samples. Hence, the method is capable of identifying spikes of different amplitudes. For this reason, it's extensively used to filter spikes and instrument noise. A comparable method, although less robust, is the moving mean identifier. The canonical reference is **Hampel1974**, but a more practical reference is **Liu2004**

The implementation here is just a wrapper from the Matlab signal toolbox function ```hampel```, although with extra parameters:

    a. half window width - an integer defining the one-side window length.
    b. mad factor - a scale for the mean absolute deviation which values above will be marked as a spike.
    c. lower mad limit - a lower hard limit on the computed mad. MAD values below this are ignored.


The full window in the Hampel method is ```fullwindow = 1+2*half_window_width```. The lower mad limit parameter may be useful to ignore very small deviations of the signal, such as when the signal variability is very low or close to the instrument precision range. However, the lower mad limit is an aposteriori limit and may cause some positive detections to be disregard. One may need to tune the lower mad limit to very low values together with the mad factor parameter.


The method is very useful to detect spikes with different amplitudes, even within the same window. Hence, it's widely used for outlier removal, given that it could easily substitute the offending outlier by a median of the respective window. Another advantage over the other methods is the wide range (sensitivity) of its parameters and their representativeness (clear intent). The method can also lead to false positives, particular if spikes are very close together in the window or if the mad factor is too low. 

The figure below shows how the Hampel method may miss some spikes without proper parameter tuning. Increased detection rates may be possible without false-positives (the following figure). 

![hampel](https://user-images.githubusercontent.com/1202691/81620812-16cb8880-9430-11ea-81d6-ecf2288046f8.png)
![hampel2](https://user-images.githubusercontent.com/1202691/81623269-6f058900-9436-11ea-9c3b-4a4f31230d4e.png)


For Burst data, the following methods are available for spike classifications:

- BurstHampel method.

This method is similar to the Hampel method in the non-burst data, although with extra parameters to customise the handling of burst data.

Parameters:

    a. use burst window - a boolean to consider the window over burst numbers or over individual samples.
    b. half window width - an integer defining the one-side window length (bursts or samples).
    c. mad factor - a scale for the mean absolute deviation which values above will be marked as a spike.
    d. lower mad limit - a lower hard limit on the computed mad. MAD values below this are ignored.
    e. repeated only - a boolean to consider spikes only the repeated entries detected.

The implementation here allows three major operations over burst data - 1. individual burst handling, 2. consideration of ensemble of bursts, and 3. ignoring the burst spacing.

For individual burst handling, ```use_burst_window``` needs to be equals to 1 and ```half_window_width``` equals 0. This way, the Hampel method will be applied to every individual burst (sandboxed). This is useful to granularly mark spikes within bursts.

An ensemble of bursts is used if the same configuration above is changed to any positive integer over the ```half_window_width``` parameter,  which will apply the window at burst level (e.g. ```half_window_width==1``` will use all samples within the t-1,t,t+1 bursts). This is useful for example if an entire burst is a spike, or if one seeks to include more bursts on a window (all the samples in the bursts are considered). The last parameter ```repeated_only``` is useful here, and ignored otherwise, since when marshalling the window, one may seek to only include spikes that are found more than one time. This allows the filter to perform slightly better if sharp gradients in MAD are present.

Finally, to ignore the burst spacing, ```use_burst_window``` needs to be equal to 0. The ```half_window_width``` parameter is then considered to be the window in terms of samples (as in the Hampel method for non-burst data). This is useful if the number of burst samplings is high and the burst sampling interval is small (or could be ignored). The mad factor needs to be tuned to account for the burst-to-burst variability, however.

The method works faster if burst spacing is ignored since there is a considerable overhead of applying the same function sandboxed to a number of individual bursts. Unless one needs to be very granular and mark samples within a burst as spikes, tunning the scale parameter to account for the burst-to-burst variability and avoid using burst windows is very practical.

The figures below show the BurstHampel method detecting a singleton spike within a burst and an "entire burst as a spike" case.

![bursthampel_individual_spike](https://user-images.githubusercontent.com/1202691/87527083-f5f10f00-c6ce-11ea-961e-0ec5e4173c4c.png)
![bursthampel_entire_burst_as_spike](https://user-images.githubusercontent.com/1202691/87527359-5bdd9680-c6cf-11ea-9b68-d09e29262724.png)



- RunningStats method.

This method is a generalisation of the Running Statistical method implemented in the BurstQCStats branch. It's a simple function that marshals over every individual burst and computes a threshold with a scale (e.g. mean) and dispersion (e.g. standard_deviation) functions, marking everything above/below as a spike. The method differs slightly from the one in the BurstQCStats branch, however, since the burst detection here is more robust and this method can handle bursts with different lengths (if any). Finally, the implementation here permits the future development of further statistical operations at a granular/burst level, although currently available functions are limited (see below).

The overall parametrisation is:

``` threshold = scale_function(iburst) +- scale*dispersion_function(iburst) ```

The free parameters are:

    a. scale function - a function handle to compute scale.
    b. dispersion function - a function handle to compute dispersion.
    c. dispersion factor - a scale for the dispersion.

The supported functions for scale are ```nanmean,nanmedian```. Dispersion functions available are ```nanstd,mad_median,mad_mean```. The naming ```mad_median/mad_mean``` is explicit to differentiate the **median absolute deviation** from the *mean absolute deviation* computations.

For compatibility with the BurstStatsQC branch, the operator needs to configure the scale function to be ```nanmean```, the dispersion function to be ```nanstd```, and the dispersion factor to be equal to ```2```. This was the typical filter applied to TEMP and PSAL. Note that a more robust behaviour can be reached by using the median/mad_median pair.

The figure below shows the same result as the BurstHampel method for an individual spike within a burst.

![running_stats](https://user-images.githubusercontent.com/1202691/87527108-01dcd100-c6cf-11ea-8259-051764017832.png)

References:

Otsu, N., "A Threshold Selection Method from Gray-Level Histograms." IEEE Transactions on Systems, Man, and Cybernetics. Vol. 9, No. 1, 1979.

Hampel, F. R. "The Influence Curve and Its Role in Robust Estimation." Journal of the American Statistical Association 69, no. 346, 1974.

Liu, H. Shah, S., Jiang,  W. , "On-line outlier detection and data cleaning", Computers & Chemical Engineering, Volume 28, Issue 9, 2004.