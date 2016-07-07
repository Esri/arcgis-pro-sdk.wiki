```
Language:      C# and Visual Basic
Subject:       ArcGISPro Registry Settings
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          06/16/2016
ArcGIS Pro:    1.3
Visual Studio: 2013, 2015
```

The following registry keys can be set to configure ArcGIS Pro and ArcGIS Pro Add-ins.

Note: Equivalent settings in an [ArcGISPro.Config.xml](ArcGIS-Pro-Config-XML-Reference) file take precedence over their registry key counterparts.

###HKey Local Machine

These are administrator settings. They are located at `HKLM\Software\ESRI\ArcGISPro\Settings`

####Settings <u>_Values_</u>

<b>CheckForUpdatesAtStartup</b><br/>

REG_DWORD. Set to 0x01 (True) to check for Pro Updates at start up and 0x0 (False) to prevent the check. True is the default if no registry key is set.

<br/>
<b>BlockCustomizeDialog</b><br/>

REG_DWORD. Set to 0x01 (True) to disable Customize the Ribbon property sheet and 0x0 (False) to allow the Customize the Ribbon property sheet. False is the default if no registry key is set. The Customize the Ribbon property sheet is accessed via the Project options, Option button.

blockCustomizeDialog = 0x0 (False) (note the Customize the Ribbon option)

<div><span title="blockCustomizeDialog False"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/Reference/Options1.png" style="width: 80%; height: 80%"></span></div>

blockCustomizeDialog = 0x01 (True) (note the Customize the Ribbon option is removed)

<div><span title="blockCustomizeDialog True"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/Reference/Options2.png" style="width: 80%; height: 80%"></span></div>

<br/>
<b>BlockAddIns</b><br/>

REG_DWORD. Use the following table of values:

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Load all add-ins regardless of whether or not they have digital signatures</td></tr>
<tr><td>1</td><td>Only load and use add-ins that are digitally signed by a trusted certificate authority</td></tr>
<tr><td>2</td><td>Only load and use add-ins that have been published by ESRI</td></tr>
<tr><td>3</td><td>Only load add-ins from the administrator folders</td></tr>
<tr><td>4*</td><td>Do not load or execute any add-ins in this application*</td></tr>
</table>

Level 0 is the default if no registry key is set. *A value of 4 or greater can be set.

Note: When set under HKLM, these are administrator settings. A user can only change the security level to something more secure than the administrator setting (via the Add-In Manager or the HKCU BlockAddIns Key). For example, if an administrator specifies that only trusted add-ins can load (level 1), a user can only change the setting to level 2 or greater.

The BlockAddIns security levels are equivalent to the following Add-In Manager Options settings in ArcGIS Pro:

<table>
<tr><td><b>Option</b></td><td><b>Equivalent Security Level</b></td></tr>
<tr><td>Load all Add-Ins without restrictions (Least Secure)</td><td>0</td></tr>
<tr><td>Require Add-Ins to be digitally signed by a trusted publisher</td><td>1</td></tr>
<tr><td>Load only Esri provided Add-Ins (Most Secure)</td><td>2</td></tr>
</table>

<br/>
<b>AdminAddInLock</b><br/>

REG_DWORD. When set to 0x01 (True), a user cannot change the Administrator **BlockAddIns** security level (via the Add-In Manager or the HKCU BlockAddIns Key). False is the default if no registry key is set.

####Settings <u>_Keys_</u>

<b>Add-In Folders</b><br/>

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. The Value data will be empty. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

In this example, two additional Add-in folders have been added: `C:\Data\AddinFolder1` and `C:\Data\AddinFolder2`

<div><span title="Add-in Folders Registry Key"><img src="https://github.com/esri/arcgis-pro-sdk/blob/gh-pages/images/Reference/AddInFoldersRegKey.png"></span></div>

###HKey Current User

These are per user settings. They are located at `HKCU\Software\ESRI\ArcGISPro\Settings`

####Settings <u>_Values_</u>

<b>BlockAddIns</b><br/>

REG_DWORD. BlockAddIns security level can be set by the user under the following conditions:

* There is no Administrator BlockAddIns security level set or the user BlockAddIns security level is greater than the Administrator BlockAddIns security level*
* The value of AdminAddInLock is 0x0 (False) or the value is not present

*If a user sets the BlockAddIns security level to a level less than an Administrator BlockAddIns security level it is ignored.

####Settings <u>_Keys_</u>

<b>Add-In Folders</b><br/>

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. This is in addition to any Administrator folder locations specified in `HKLM\Software\ESRI\ArcGISPro\Settings\Add-In Folders`. This is equivalent to adding additional folders via the Add-In Manager Options in ArcGIS Pro.