Welcome to the com.castsoftware.labs.css.optimize wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content

- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
  * [Use cases](#use-cases)
- [SQL Server  versions compatibility](#sql-server--versions-compatibility)
- [CAST AIP compatibility](#cast-aip-compatibility)
- [Supported DBMS servers](#supported-dbms-servers)
- [Configuration instructions](#configuration-instructions)
- [Operation instructions](#operation-instructions)
  * [Source preparation and analysis configuration instructions](#source-preparation-and-analysis-configuration-instructions)
  * [Analysis Dependency](#analysis-dependency)
- [What results can you expect?](#what-results-can-you-expect)
  * [List of custom objects:](#objects)
  * [List of links between custom objects:](#links)
  * [Sample graphical view in Enlighten:](#graphical)
  * [List of quality rules](#rules)
- [Known issues](#knownIssues)
- [Limitations and potential enhancements](#limit)
- [Versions](#rn)


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

<a name="introduction"></a>

# Introduction

This extensions Optimizes CAST Local and Central schema's after analysis and after snapshot.
Executes cssoptimise.exe from the CAST AIP Folder.
Operation: Vacuum_full

<a name="situation"></a>
If application size is huge and you want to optimise schema's after analysis and snapshot, install the extension on the application.

<a name="use-cases"></a>

## Use cases

This extension optimises the local and centeal schema's after analysis and after snapshot. This helps to reclaim the unused disk space.

https://www.postgresql.org/docs/current/routine-vacuuming.html

Operation: vacuum_full


| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="cast-aip-compatibility"></a>

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

<a name="supported-dbms-servers"></a>

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):



| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration-instructions"></a>

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL SQL ServerPostgreSQL migration after analysis in Application unit.

* Save settings

Edit the appconfig.xml.
Specify the CSS Details in the xml file.

CSSUserID
CSSPassword
CSShost
CSSport
CSSdatabase

<a name="operation-instructions"></a>

# Operation instructions

<a name="source-preparation-and-analysis-configuration-instructions"></a>

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers) and after snapshot.
Check that there are no errors/warnings in the applicationextensions*.log file and AfterSnapshotExtensions-* log file.

 
<a name="analysis-dependency"></a>

None
   
<a name="checks"></a>

Check the following message in the applicationextensions*.log file and AfterSnapshotExtensions-* log file.
 Tool executed successfully-->
 
 
<a name="what-results-can-you-expect"></a>

# What results can you expect?

CAST Local and central schema's are optimised and disk space is reclaimed for the dead rows in the tables.

<a name="objects"></a>


## List of custom objects: 
None

<a name="links"></a>

## List of links between custom objects:
None

<a name="graphical"></a>

None
<a name="rules"></a>

None
<a name="knownIssues"></a>

None

<a name="limit"></a>

# Limitations and potential enhancements

No

<a name="rn"></a>

# Release Notes

## Version 1.0.0 Release Notes
Initial Version created by Labs community

