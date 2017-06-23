
![Deprecated](http://Esri.github.io/arcgis-pro-sdk/images/common/deprecated.png "Deprecated")**This feature will be deprecated in 2.1. Please use [Configurations](ProConcepts-Configurations) instead**

```
Language:      C# and Visual Basic
Subject:       ArcGISPro.Config.xml
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          5/16/2017
ArcGIS Pro:    2.0 (deprecated with 2.1)
Visual Studio: 2015, 2017
```

At start up, ArcGISPro.exe will read a configuration file named ArcGISPro.Config.xml co-located in the ArcGIS Pro bin folder &#40;this should not be confused with the [Application Configuration File](https://msdn.microsoft.com/en-us/library/aa374182(v=vs.85).aspx) &quot;_ArcGISPro.exe.config_&quot; used by .NET to control assembly binding&#41;.

The following customizations can be configured:

* Application name
* Application theme
* Check for updates 
* Custom splash screen
* Apply DAML UI customizations
* Override registry add-in configuration

### ArcGISPro Config XML Reference

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ArcGIS.Custom
  xmlns="http://schemas.esri.com/ArcGIS/Custom"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  appName="Custom AppName"
  appTheme="default"
  blockCustomizeDialog="True">
   
</ArcGIS.Custom>
```

### ArcGIS.Custom (required)

Root element for the ArcGISPro.Config.xml.

#### ArcGIS.Custom attributes

<table>
<tr><td><b>Attribute</b></td><td><b>Description</b></td></tr>
<tr><td>appName</td><td>Optional. Sets the application name.</td></tr>
<tr><td>appTheme</td><td>Optional. Sets the application theme.*</td></tr>
<tr><td>blockCustomizeDialog</td><td>Optional. Default is false. Set to true to hide the Customize the Ribbon property sheet.</td></tr>
</table>

<br/><b>appName</b><br/>

```xml
<ArcGIS.Custom ...
  appName="Custom AppName"
  ... >
   
</ArcGIS.Custom>

```

Changes the appName to &quot;Custom AppName&quot; (default is &quot;ArcGIS Pro&quot;)

<div><span title="Application Name (No Project)"><img src="http://Esri.github.io/arcgis-pro-sdk/images/Reference/AppName1.png" style="width: 80%; height: 80%"></span>,&nbsp;&nbsp;<span title="Application Name (Open Project)"><img src="http://Esri.github.io/arcgis-pro-sdk/images/Reference/AppName2.png" style="width: 80%; height: 80%"></span></div>
<br/>
<br/><b>appTheme</b><br/>

*Currently ignored. There is only one supported theme in ArcGIS Pro 1.2.

<br/><b>blockCustomizeDialog</b><br/>

Prevents the Customize the Ribbon property sheet from being displayed on the Options property page. Default is "False". Overrides the `HKLM\Software\ESRI\ArcGISPro\Settings\BlockCustomizeDialog` registry key. The Options property page is invoked from the Project settings tab (aka Backstage).

```xml
<ArcGIS.Custom ...
  blockCustomizeDialog="True"
  ... >
   
</ArcGIS.Custom>
```

<br/>
blockCustomizeDialog="False" (Default. Note the Customize the Ribbon option.)

<div><span title="blockCustomizeDialog False"><img src="http://Esri.github.io/arcgis-pro-sdk/images/Reference/Options1.png" style="width: 80%; height: 80%"></span></div>

blockCustomizeDialog="True" (Note that the Customize the Ribbon option is removed.)

<div><span title="blockCustomizeDialog True"><img src="http://Esri.github.io/arcgis-pro-sdk/images/Reference/Options2.png" style="width: 80%; height: 80%"></span></div>

#### ArcGIS.Custom child elements

#### SplashScreen (optional)

Specifies an image within an assembly to be used as the splash screen for ArcGIS Pro.

<br/><b>SplashScreen attributes</b><br/>

<table>
<tr><td><b>Attribute</b></td><td><b>Description</b></td></tr>
<tr><td>assembly</td><td>Required. Full path to the .NET assembly containing the splash screen image.</td></tr>
<tr><td>image</td><td>Required. Pack URI to the splash screen image resource in the assembly.</td></tr>
</table>

```xml

<ArcGIS.Custom ... >
   ...
   <SplashScreen assembly="C:\Data\SDK\CustomSplash\bin\CustomSplash.dll" image="Images/MySplash.png"/>
   ...
</ArcGIS.Custom>

```
<br/>
Uses the image `Images\MySplash.png` in the `CustomSplash.dll` as the ArcGIS Pro splash screen.
<br/><br/>
#### DAML (optional)

Specifies a DAML file that contains UI customizations to be applied to ArcGIS Pro at startup.

<br/><b>DAML attributes</b><br/>

<table>
<tr><td><b>Attribute</b></td><td><b>Description</b></td></tr>
<tr><td>path</td><td>Required. Full path to DAML file containing the UI customizations.</td></tr>
</table>

```xml

<ArcGIS.Custom ... >
   ...
   <DAML path="C:\Data\SDK\CustomDaml\CustomizePro.daml"/>
   ...
</ArcGIS.Custom>

```
<br/>
Uses the DAML in the location `C:\Data\SDK\CustomDaml\CustomizePro.daml` to customize the ArcGIS Pro UI at startup. A network share can also be specified. 
<br/><br/>
#### CheckForUpdatesAtStartup (optional)

Shows or hides the Update Available dialog box at ArcGIS Pro startup. The default is &quot;True&quot;

<div><span title="CheckForUpdatesAtStartup True (default)"><img src="http://Esri.github.io/arcgis-pro-sdk/images/Reference/UpdatesAvailable1.png"></span></div>

<br/><b>CheckForUpdatesAtStartup attributes</b><br/>

There are no attributes.

```xml

<ArcGIS.Custom ... >
   ...
   <CheckForUpdatesAtStartup>False</CheckForUpdatesAtStartup>
   ...
</ArcGIS.Custom>

```
<br/>
Does not show the Update Available dialog box. Overrides the `HKLM\Software\ESRI\ArcGISPro\Settings\CheckForUpdatesAtStartup` registry key.
<br/><br/>
#### AddIns

Specifies an add-in security level and additional admin add-in folder locations.

<b>AddIns attributes</b><br/>

<table>
<tr><td><b>Attribute</b></td><td><b>Description</b></td></tr>
<tr><td>securityLevel</td><td>Optional. An integer value from 0 to 4 specifying the add-in security level. Default is 0.</td></tr>
</table>

The securityLevel can be set as follows:<br/>

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Loads all add-ins regardless of whether or not they have digital signatures.</td></tr>
<tr><td>1</td><td>Only loads and uses add-ins that are digitally signed by a trusted certificate authority.</td></tr>
<tr><td>2</td><td>Only loads and uses add-ins that have been published by Esri.</td></tr>
<tr><td>3</td><td>Only loads add-ins from the administrator folders.</td></tr>
<tr><td>4</td><td>Does not load or execute any add-ins in this application.*</td></tr>
</table>

*Any value of 4 or greater can be specified.

```xml

<ArcGIS.Custom ... >
   ...
  <AddIns securityLevel="2"/>
  ...
</ArcGIS.Custom>

```
<br/>
Sets the add-in security level to 2 (only loads Esri add-ins). `securityLevel` overrides the values of the `HKLM\Software\ESRI\ArcGISPro\Settings\BlockAddIns` and `HKCU\Software\ESRI\ArcGISPro\Settings\BlockAddIns` security levels.
<br/>
#### AddIns child elements

<br/><b>AdditionalWellKnownFolder (optional)</b><br/>

Provides the full path to a local folder or network share that will be treated as an admin add-in folder. Zero or more AdditionalWellKnownFolder child elements may be specified.

<br/><b>AdditionalWellKnownFolder attributes</b><br/>

There are no attributes.

```xml

<ArcGIS.Custom ... >
   ...
  <AddIns securityLevel="0">
      <AdditionalWellKnownFolder>\\AddInShare\Public\Add-Ins</AdditionalWellKnownFolder>
      <AdditionalWellKnownFolder>C:\Data\Common\Add-Ins</AdditionalWellKnownFolder>
   </AddIns>
...
</ArcGIS.Custom>

```

<br/>
Sets the security level to 0 (load all add-ins) and adds the folders `\\AddInShare\Public\Add-Ins` and `C:\Data\Common\Add-Ins` to the list of admin add-in folders.
<br/>