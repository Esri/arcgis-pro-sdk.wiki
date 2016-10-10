
* [General](#general)
* [Availability](#availability)
* [Installation](#installation)
* [Customization](#customization)
* [Framework API](#framework-api)
* [Editing API](#editing-api)
* [Geometry API](#geometry-api)
* [Geoprocessing API](#geoprocessing-api)
   * [Python](#python)
* [Mapping API](#mapping-api)
* [Migration from 10x](#migration-from-10x)
* [Geodatabase API](#geodatabase-api)
* [ArcGIS Pro SDK for .NET templates](#arcgis-pro-sdk-for-net-templates)

### General

#####How do I provide feedback for the ArcGIS Pro SDK?

Provide feedback for ArcGIS Pro SDK using the [ArcGIS Pro SDK GeoNet forum](https://geonet.esri.com/groups/arcgis-pro-sdk).

##### Are there any plans to release a Java SDK for ArcGIS Pro?

No. Java would logically be the next language supported if the ArcGIS Pro SDK is extended beyond Python and .NET; however, there are currently no plans for this.

#####Can any namespace with Internal be used to create add-ins?

Anything with an Internal name component in a namespace (that is, a subpath component that uses the literal string Internal) is unsupported. It should not be used. None of these Internal methods are documented and since they are internal, are subject to change at any release.

#####What is the New ArcGIS Pro SDK for .NET Used For?

The new ArcGIS Pro SDK for .NET. is for extending the ArcGIS Pro desktop application.

### Availability


#####What will be the licensing model for the ArcGIS Pro SDK?

The ArcGIS Pro SDK comes with each level of ArcGIS 10.4 for Desktop (Basic, Standard, and Advanced). Developers at each level will be able to create customizations that correspond to that level. The end users of a customization need to have the appropriate level of ArcGIS for Desktop required for the customization.

#####What versions of Visual Studio will be supported for the first release of the ArcGIS Pro SDK for .NET?

The ArcGIS Pro SDK for .NET will be certified on Visual Studio 2013 and Visual Studio 2015. Please refer to the [Requirements](../wiki#requirements) section for details.

### Installation

##### How to install ArcGIS Pro SDK for .NET?

ArcGIS Pro SDK for .NET templates and utilities are available as Visual Studio extensions (.vsix files) or as a Windows Installer (.msi file) program. You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. Choose either one of the following  installation mechanisms:  
* [Install from within Visual Studio (Recommended method)](ProGuide-Installation-and-Upgrade#install-from-within-visual-studio)
* [Install from My Esri download](ProGuide-Installation-and-Upgrade#install-from-my-esri-download)

##### How to install ArcGIS Pro SDK for .NET from the files downloaded from "MyEsri"?

Customers who access ArcGIS Pro SDK from "My Esri" (http://my.esri.com) will download "VSIX" and "MSI" packages in a self-extracting executable. Install using either the VSIX files or the msi but not both. The content of the ArcGISProSDK.msi is identical to the contents of the proapp-sdk-templates.vsix and proapp-sdk-utilities.vsix files.

Read more about [Installing from My Esri download here](ProGuide-Installation-and-Upgrade#install-from-my-esri-download).

##### How to upgrade to the latest version of ArcGIS Pro SDK for .NET?

ArcGIS Pro SDK for .NET can be upgraded to the latest version using the instructions in these links:

* [Upgrade ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#upgrade-arcgis-pro-sdk-for-net)
	* [Upgrade from within Visual Studio](ProGuide-Installation-and-Upgrade#upgrade-from-within-visual-studio)
	* [Upgrade from My Esri download](ProGuide-Installation-and-Upgrade#upgrade-from-my-esri-download)
		* [Upgrade using VSIX files](ProGuide-Installation-and-Upgrade#upgrade-using-vsix-files)
		* [Upgrade using MSI files](ProGuide-Installation-and-Upgrade#upgrade-using-msi-files)

##### How do I upgrade from ArcGIS Pro 1.1 SDK for .NET (Beta) to the latest version of ArcGIS Pro SDK for .NET (Final)?

It is recommended that you uninstall the Beta version of ArcGIS Pro SDK for .NET from within Visual Studio before installing ArcGIS Pro 1.2 SDK for .NET. See this topic for uninstall instructions: [Uninstalling ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#uninstall-arcgis-pro-sdk-for-net) 

##### I installed both the vsix and the msi. What do I do?

First, uninstall ArcGIS Pro SDK for Microsoft .NET Framework from the Programs and Features dialog accessed from the Control Panel. Then, uninstall the "ArcGIS Pro SDK for .NET" and  "ArcGIS Pro SDK for .NET (Utilities)" packages from within Visual Studio using the Extensions and Updates dialog. 

See this topic for uninstall instructions: [Uninstall ArcGIS Pro SDK for .NET](ProGuide-Installation-and-Upgrade#uninstall-arcgis-pro-sdk-for-net) 

Reinstall either the vsix packages or the msi program.

##### Why do I get a message "This extension is already installed to all applicable products" when I double click the proapp-sdk-templates.vsix?

It is likely that you have already installed ArcGIS Pro SDK (Final) from "MyEsri". Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio. You should see an ArcGIS folder within the set of New Project templates for Visual C# and Visual Basic. 

##### Why is the version of ArcGIS Pro SDK in the Extensions and Updates dialog not updated even though the latest msi version of ArcGIS Pro SDK has been installed?

It is likely that you have installed an older ArcGIS Pro SDK version using the VSIX installation package and then upgraded to the latest ArcGIS Pro SDK using the msi installation program. 

To fix this:
* Uninstall ArcGIS Pro SDK (msi) from the Control panel.
* Uninstall ArcGIS Pro SDK from inside Visual Studio. 
* Reinstall either the vsix packages or the msi program.

##### How do I know if I have used the VSIX or MSI mechanism to install ArcGIS Pro SDK for .NET?

When you use the MSI mechanism to install ArcGIS Pro SDK, you will not be able to modify or uninstall it from within Visual Studio's Extensions and Updates dialog. 

* In Visual Studio click Tools > Extensions and Updates to bring up the Extensions and Updates dialog. 
* Select the ArcGIS Pro SDK for .NET item listed under the "Installed > All" folder option (Default). 
* The Disable and Uninstall button will be grayed and disabled. This indicates that ArcGIS Pro SDK for .NET was installed using the MSI mechanism.
	![msi-mechanism.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/msi-mechanism.png "MSI mechanism") 	
* If the Disable\Uninstall button is not grayed out and is enabled, this indicates that ArcGIS Pro SDK for .NET was installed using the VSIX mechanism.
	![vsix-mechanism.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-mechanism.png "VSIX mechanism") 

#####  Why do I get the message "ArcGIS Pro 1.x SDK for .NET cannot be installed over ArcGIS Pro 1.x.xxxx" in Visual Studio when I attempt to create a new ArcGIS Pro add-in?

Each version of the ArcGIS Pro SDK .NET requires that you have installed the corresponding ArcGIS Pro application or newer. For example, ArcGIS Pro 1.2 SDK for .NET requires ArcGIS Pro **1.2** or better. ArcGIS Pro 1.3 SDK requires ArcGIS Pro **1.3** or better. If you are seeing this error then you have installed the latest ArcGIS Pro 1.x SDK for .NET but have not upgraded to the corresponding minimum version of ArcGIS Pro. So when you attempt to create an ArcGIS Pro add-in in Visual Studio, the missing dependency on ArcGIS Pro 1.x is detected and this message is seen.  

Note: If you have the "Automatically update extensions" option turned **on** in Visual Studio your installation of ArcGIS Pro SDK for .NET will be automatically upgraded by Visual Studio. Therefore you may have inadvertently upgraded your Pro SDK version which is now out-of-sync with the installed version of ArcGIS Pro. For this reason we recommend turning this feature **off**.

 ![auto-update.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")

In Visual Studio enable/disable auto-updates per extension in Tools -> Extensions and Update or at a global level through Tools -> Options.
 
##### How do I revert back to an older version of ArcGIS Pro SDK?

Previous releases of ArcGIS Pro SDK for .NET are archived here: https://github.com/Esri/arcgis-pro-sdk/releases

##### Why do I get the message "One or more of the ArcGIS Pro SDK VSIX extension is already installed on this machine" when I double click ArcGISProSDK.msi?

You already have ArcGIS Pro SDK for .NET installed on the machine using the VSIX method. You do not have to run the msi program to install ArcGIS Pro SDK for .NET.

Install using either the VSIX method or the msi **but not both.** 

| Install method (Pick One)|Use these files|
| :------------- | :------------- |
| VSIX| proapp-sdk-templates.vsix *, proapp-sdk-utilities.vsix * | 
|MSI    |ArcGISProSDK.msi*, ArcGIS ProSDK.cab| 

*Double click these files to install.

#####  Why do I get an "Installation Failed" message when I double click the VSIX Installer?

If you have installed a previous version of the ArcGIS Pro SDK using the msi program and try to upgrade to the newer version using the VSIX mechanism you will encounter this error. 

Exit out of the VSIX installer, and install the newer version of the ArcGIS Pro SDK using the [msi program](ProGuide-Installation-and-Upgrade#msi-installation-option-2).

##### I get compiler errors with the MapTool template. How do I fix it? 

```
Error	2	Argument 1: cannot convert from 'System.Windows.Input.MouseButtonEventArgs' to 'ArcGIS.Desktop.Mapping.MapViewMouseButtonEventArgs'	
Error	1	The best overloaded method match for 'ArcGIS.Desktop.Mapping.MapTool.OnToolMouseDown(ArcGIS.Desktop.Mapping.MapViewMouseButtonEventArgs)' has some invalid arguments	
```

It is likely that you still have ArcGIS Pro 1.1 SDK (Beta) installed. This can happen if you did not uninstall ArcGIS Pro 1.1 SDK (Beta) and then installed a newer version of ArcGIS Pro SDK (Final) **using the msi**.  

To fix this:
* Uninstall ArcGIS Pro SDK (msi) from the Control panel. (if you have installed it).
* Uninstall ArcGIS Pro 1.1 SDK Beta 
* Reinstall either the vsix packages or the msi program.

##### Why can't the ArcGIS Pro SDK for .NET package listed in Extensions and Updates within Visual Studio be uninstalled?

It is likely that you have installed ArcGIS Pro SDK for .NET using the msi program. So to uninstall it, you must [use the Control Panel](ProGuide-Installation-and-Upgrade#uninstall-msi-from-the-control-panel).

![remove-with-control-panel.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/remove-with-control-panel.png "Uninstall MSI using control panel")  

### Customization

#####How can the ArcGIS Pro App be extended?

ArcGIS Pro can be extended in several ways. It can be customized through basic app configuration settings or with  **_Tasks_**; automated using Python and extended with the new .NET API and SDK using the familiar add-in model.

#####What kind of add-ins will be supported in ArcGIS Pro?

All of the ArcGIS Pro UI elements will be supported by the .NET SDK add-ins to include support for custom controls authored by third-party developers. This includes buttons, tools, ribbons, panes and views, dockable panes, menus, galleries, split buttons, split tools, and toolbars. Non visual patterns, such as Drag-and-Drop extensibility, are also supported.

#####Is the new ArcGIS Pro SDK similar to ArcObjects and COM extensions?

There will be many familiar patterns such as buttons (commands), tools, sketch or construction tools, dockpanes, menus, and menu items. There will be new patterns, too, such as galleries, split buttons, split tools, extensions (via add-in modules), and ribbons. However, the new SDK is not ArcObjects; therefore, existing ArcObjects code needs to be redeveloped.

#####Will the ArcGIS Pro .NET SDK support stand-alone applications?

There will be no ArcGIS Engine equivalent for ArcGIS Pro. The .NET SDK is designed to work within the ArcGIS Pro application framework and cannot be run independently. The ArcGIS.Core.dll can be used in stand-alone applications on machines where ArcGIS Pro is also installed. Refer to [ProConcepts CoreHost](../wiki/proconcepts-CoreHost) for more information.

#####Will the ArcGIS Pro SDK support automation?

Yes. Automation is supported via Python and the arcpy.mp module.

#####I am an ArcGIS Runtime developer. What APIs in Pro will be the same? Will I have to learn a new object model?

A lot of work is going into the ArcGIS Pro .NET SDK API to make it as consistent as possible with the Runtime SDK and vice versa. The geometry API will be very similar to Runtime, though it will be a superset. You will find certain programming patterns, such as tasks and asynchrony, very familiar to your WPF device programming and the new Runtime APIs.

#####What will be new for developers and ArcGIS Pro?

The integration of 3D with 2D is new and exciting. ArcGIS Pro is 64 bit, multithreaded, and leverages .NET support for asynchronous programming. ArcGIS Pro will have very tight integration with Portal for ArcGIS and ArcGIS Online content, making cross-platform workflows much easier to implement.

#####Will the ArcGIS Pro .NET SDK support common editing tasks?

Yes. The ArcGIS.Desktop.Editor API provides base classes from which custom edit tools and commands can be derived.

#####Can custom controls in add-ins be referenced in tasks (within ArcGIS Pro Task)?

Yes. Custom controls can be referenced in tasks the same as core controls.

#####Will add-ins be supported in project packages?

This is currently not planned at this time.

#####Can third-party extensions in add-ins use different versions of external assemblies with the same name?

References to external assemblies are resolved by the .NET runtime as described here http://msdn.microsoft.com/en-us/library/yx7xezcf(v=vs.110).aspx. Similar to 10.x add-ins, ArcGIS Pro can use an app configuration file to auto forward assembly references.

#####Do I need to recompile my add-ins after installing a new release of ArcGIS Pro?

Consult http://msdn.microsoft.com/en-us/library/ff602939(v=vs.110).aspx for guidance on assembly version compatibility. ArcGIS Pro always tries to load add-ins compiled and deployed to previous releases of ArcGIS Pro. ArcGIS Pro can use an app configuration file to auto forward add-in assembly references, as mentioned above.

#####Does ArcGIS Pro SDK for .NET follow an existing framework pattern like Prism or MEF?

There are similarities. The underlying framework for ArcGIS Pro resides in ArcGIS.Desktop.Framework. It provides an add-in extensibility mechanism (via esriAddinX packages) as well as extensibility points via ArcGIS.Desktop.Framework.Contracts. There is also general support for events via an EventAggregator (similar to Prism) and threads via QueuedTask.

### Framework API

#####Are there only two threads available to developers? Is it possible to use parallel programming techniques in the ArcGIS Pro SDK for .NET?

There are many threads in use by ArcGIS Pro. However, this is abstracted into either running your code in the foreground (UI) or background. To run in the background use ```QueuedTask.Run```. It takes care of synchronizing your code and changes to the state of ArcGIS Pro with other background threads that are running. Attempting to run tasks in parallel or on system threads (for example, via System.TaskFactory) likely puts ArcGIS Pro in an inconsistent state and crashes it.

#####Are the ArcGIS Pro Icons released with the ArcGIS Pro SDK?

No. We are not releasing the Pro icons.

#####How do I use one of the ArcGIS Pro Icons in my custom Add-in?

So, ideally, if you used one of the Pro icons in your Add-in you would use if for a similar purpose to the stock button or tool in Pro (e.g. using select icons for a custom selection, edit icons for a custom edit tool, etc.). Using Pro icons in your own Add-ins for different purposes than the COTS tools can cause confusion with users. That said, to use one of the Pro icons in your Add-in follow the steps below:

1. If you want to use a Pro icon on a ribbon button, then set the `smallImage` and `largeImage` attributes in the Config.daml equal to the packuri of the Pro icon you want to reference. For example, here we reference the stock select tool icon on a custom button:

 ```xml

<button id="..." caption="..." className="..."
   smallImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/SelectionSelectTool16.png" 
   largeImage="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/SelectionSelectTool32.png">
          <tooltip heading="Tooltip Heading">...<disabledText /></tooltip>
</button> 
 ```

 (You can find all the pack URIs of all the Pro icons in your `bin\Extensions\<Extension>` folders in the extension DAML   files).

2. If you want to use a Pro Icon on a WPF button or other WPF control then set the relevant content property of the button or control in your `<UserControl>.xaml`. Use the pack URI of the Pro icon (or set it on a view model property). For example, here a WPF button on a dockpane user control is referencing the Pro clear select icon.

 ```xml

<Button Width="300" Height="50">
  <StackPanel Orientation="Horizontal">
    <Image Source="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/SelectionClearSelected16.png"/>
    <TextBlock Text="My Custom Button" VerticalAlignment="Center" />
  </StackPanel>
</Button>
 ```

#####Where can I find a reference for pre-defiled DAML values of existing control IDs and application conditions?

[ArcGIS Pro DAML ID Reference](../wiki/ArcGIS%20Pro%20DAML%20ID%20Reference) is a wiki page listing all the DAML values for controls and conditions. 

Additionally, you can access these DAML IDs within Visual Studio in your add-in project by using the [Pro Generate DAML Ids](../wiki#arcgis-pro-sdk-for-net-utilities) utility. 

#####Why does my add-in throw a ArcGIS.Core.CalledOnWrongThreadException exception?

Refer to the [ProGuide: Diagnosing ArcGIS Pro Add-ins](ProGuide-Diagnosing-ArcGIS-Pro-Addins#arcgiscorecalledonwrongthreadexception-exception-occurs) for more information on this.

#####Why does ArcGIS Pro not load my add-in?

Refer to the [ProGuide: Diagnosing ArcGIS Pro Add-ins](ProGuide-Diagnosing-ArcGIS-Pro-Addins#add-in-not-loaded-by-arcgis-pro-after-building-it-in-visual-studio) for more information on this.

#####Why do I get this compiler warning when I build my add-in? 

"\<AddInAssembly.dll> was not found. The value of the defaultAssembly attribute in the config.daml should match the name of the of the assembly for the add-in project."

Refer to the [ProGuide: Diagnosing ArcGIS Pro Add-ins](ProGuide-Diagnosing-ArcGIS-Pro-Addins#assembly-name-mismatch-causes-visual-studio-to-display-a-compile-warning) for more information on this.

#####Why does my add-in's button disappear when I click on it?

Refer to the [ProGuide: Diagnosing ArcGIS Pro Add-ins](ProGuide-Diagnosing-ArcGIS-Pro-Addins#namespace-mismatch-causes-controls-to-not-work-or-disappear) for more information on this.


### Editing API

#####Is support for Geodatabase Topology and Map Topology supported in the Editing API?

No. This is not currently supported but is planned for a future release.

#####Is the use of EditOperations a required pattern?

It is not required, but is recommended as discussed in the following ProConcepts Editing page:  https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Editing#performing-edits
You can also choose to edit features directly via the Core.Data API, however these edits will not be added to the Undo stack. Feature layers sourced on a feature class that is edited directly would also have to be manually refreshed to address any edits.

### Geometry API

#####Will the ArcGIS Pro SDK for .NET provide functions for fine-grained feature geometry analysis?

The Managed API provides a geometry API that is symmetrical with the runtime geometry API. It provides a series of geometry classes and analysis methods via the GeometryEngine. These methods support constructions, proximity, hit test, spatial relationships, intersections, and curves.

#####Why do I get a ArcGIS.Core.ConstructedOnWrongThreadException whenever I call certain methods from the UI thread?

Most of the ArcGIS Pro SDK for .NET API functions that are synchronous have to run on the background thread. The idea is to keep the ArcGIS Pro UI responsive. This includes all of the ArcGIS.Core.Data classes and methods for geodatabase access as well as all of the classes and methods on the ArcGIS.Core.Geometry Geometry Builders. Here is an example of QueuedTask.Run. Anything placed within the lambda passed as the argument to ```Run()``` executes on the background thread:


```C#
await QueuedTask.Run(() => {

//your code here

   var queryFilter = new QueryFilter() { ... };
   featureLayer.Search(queryFilter,...);

});
```
There are many samples provided showing the use of QueuedTask across all the ArcGIS Pro APIs. Refer to the [ArcGIS Pro SDK community samples](https://github.com/Esri/arcgis-pro-sdk-community-samples) repo. 

#####Where Can I find methods like overlay and proximity that were on ITopologicalOperator, IProximityOperator, etc. in ArcObjects?

All analysis methods for proximity, hit test, spatial relationships, intersections, measuring distance along curves, etc. can be found on the static class `ArcGIS.Core.Geometry.GeometryEngine`. This class is very similar to the GeometryEngine class in the runtime geometry API.

##### I get a COMException using OGC Export Methods on the GeometryEngine

Check if the geometry you are exporting contains curves. The OGC GeometryEngine export methods do not support curves:
* GetWKBSize
* ExportToWKB
* ExportToWKT

### Geoprocessing API

#####Are custom geoprocessing function tools written with ArcObjects (.NET, C++, Java) supported in ArcGIS Pro?

No. There is no COM support or ArcObjects for developers in ArcGIS Pro. You can develop custom geoprocessing tools with Python or ModelBuilder.

#####How can I programmatically run geoprocessing tools?

All geoprocessing tools can be run in Python using the arcpy site package. Additionally, the geoprocessing API in the ArcGIS Pro .NET SDK provides the method ExecuteToolAsync. This method allows you to run any system or custom geoprocessing tool by specifying its name and location, parameters, and environments. Refer to [ProConcepts Geoprocessing](../wiki/ProConcepts-Geoprocessing).

### Mapping API

#####Can I add layers to my project based on service URLs or base map URLs?

Yes. Use the static ```Layer.Create``` method with the URL to the service or base map. For more information, consult the [API Reference Guide](https://pro.arcgis.com/en/pro-app/sdk/api-reference) for the ArcGIS Pro .NET SDK or [ProSnippets MapAuthoring](../wiki/ProSnippets-MapAuthoring)

#####Are Custom Layers supported?

No. We do not have plans for custom layers at this time, but we do plan to add support for custom renderers (via dictionary renderers) and plug-in datasources in a future release.  These two combined capture a large percentage of what people implemented custom layers for.

#### Python

#####Will the Python script tools I’ve built to use in ArcMap be supported in ArcGIS Pro?

Yes. Your Python scripts can be used in many cases with few or no changes. The only exception is if your script uses the arcpy.mapping module, which is not available in Pro and has been replaced by arcpy.mp. You can use a new geoprocessing tool, "**_Analyze Tools For Pro_**", to get a log of all required changes as well as a  Python 3 syntax guide.

#####Will Python add-ins be supported in ArcGIS Pro?

No. Add-ins in ArcGIS Pro must be authored using .NET.

#####Can I run Python scripts using the .NET SDK?

Yes, but first your Python script must be built as a script tool in a toolbox. Python script tools can be used and run just like all other geoprocessing tools, including being run from the .NET SDK using the Geoprocessing API ```ExecuteToolAsync``` method. Refer to [ProConcepts Geoprocessing](../wiki/ProConcepts-Geoprocessing) for more information on ```ExecuteToolAsync```.

#####Why does ArcGIS Pro use Python 3?

Python 3 has been in active development for over five years, coexisting with Python 2 as people have slowly ported to the new version. The Python 3.x series is the future. Most major third-party libraries (including all of our core dependencies) have been ported to Python 3. In the Python community, the current consensus is all new development should be done in Python 3.x; 2.x is just for legacy projects. In moving to Python 3, ArcGIS is in a position to use new, modern Python libraries and tools in the version that will be continually supported by the Python community.

### Migration from 10x

#####Is the ArcGIS Pro SDK a replacement for ArcObjects?

No. There will continue to be an ArcObjects SDK for customizing and extending ArcMap, ArcCatalog, and ArcScene. This new SDK is only for the new ArcGIS Pro application.

#####Is the ArcGIS Pro SDK a replacement for ArcEngine?

No. The ArcEngine SDK will continue to be provided as part of the desktop .NET SDK.

#####Will my Arcobjects code work in ArcGIS Pro?

No. ArcObjects will not be exposed in ArcGIS Pro. ArcObjects code must be rewritten to take advantage of the new classes and features in Pro.

#####Will geodatabase class extensions (class and workspace) be supported in Pro?

No. As ArcObjects will not be exposed in ArcGIS Pro, custom behavior through class extensions for feature classes, object classes and workspace extensions will not be supported. The ArcGIS Pro SDK includes a geodatabase API that exposes the necessary datasets and functionality for sophisticated analytical applications accessing a geodatabase.

#####Will plug-in data sources be supported in Pro?

It is planned for a future release.

#####Will custom ArcObjects raster functions be supported in Pro?

No. Another mechanism, independent of ArcObjects, is being determined. However, you can use python to develop your custom functions and then using the existing out of the box python raster function to embed your custom function and use in ArcGIS Pro. Refer to [Python Raster Function](http://desktop.arcgis.com/en/desktop/latest/manage-data/raster-and-images/python-raster-function.htm).

#####Are add-ins created with the ArcGIS Pro SDK for .NET deployed using the same approach as previous releases of desktop products; for example, ArcMap, ArcCatalog, ArcScene, and so on.

Yes. Add-ins follow the same deployment model as was used at 10x, even though the underlying framework is different. An add-in package (".esriAddInX") is deployed to a well-known folder. By default, this is C:\\Users\\\<Username\>\\Documents\\ArcGIS\\AddIns\\ArcGISPro. There is an add-in manager utility for ArcGIS Pro the same as there is for 10x.

#####How can a central entry-point for an Add-in be implemented?
Within the Add-in, set the autoload attribute of the Module in Config.daml to “true”. This forces the Add-in to be loaded at start-up, and not on demand.  Register for the application initialization event and relevant Project events (e.g., Open) as needed.




### Geodatabase API

#####Will the geodatabase API support geometries with m- and z-values?

Yes. This includes support for spatial references with z- and m-resolution and domains.

#####Are DDL operations supported through the geodatabase API for ArcGIS Pro?

No, only DML operations are supported. DDL operations (ie schema creation\modification operations) are supported via the geoprocessing API.

#####How do I create a geodatabase in ArcGIS Pro?

Creation and modification operations of a geodatabase are supported via the geoprocessing API.

#####How do I connect to a file geodatabase in ArcGIS Pro?

There are classes in the ArcGIS Pro geodatabase API to connect to a local file geodatabase and open it. Example below:

```C#
   Geodatabase geodatabase = new      Geodatabase(“C:\\path\\to\\localgdb\\File.gdb”);
   //Also, you can open a FeatureClass named “FC” like this:
   FeatureClass featureClass =   geodatabase.OpenDataset<FeatureClass>(“FC”);

```

### ArcGIS Pro SDK for .NET templates

#####How do you fix the broken references in your ArcGIS Pro add-in solution?

ArcGIS Pro assemblies are not stored in a GAC. They are referenced via file paths in the add-in's .csproj or .vbproj file. This means that if you share ArcGIS Pro add-ins as Visual Studio projects, your assembly references may be broken if you open a project created by another colleague or user. For example, some users may install ArcGIS Pro to the C: drive while others install to the D: drive.

To fix the broken ArcGIS Pro references in an add-in, use the Fix ArcGIS Pro Reference utility included in the proapp-sdk-utilities.vsix. The steps below explain how to use the tool.

1.  Install the ArcGIS Pro SDK Utilities vsix package (proapp-sdk-utilities.vsix).  
2.  Open the add-in project that has broken references.  
3.  Right-click the add-in project in the Visual Studio Solution Explorer and click **_Pro Fix References_**.  
4.  Click Yes on the dialog box that asks you to proceed. Your broken references will now be fixed.  

#####I changed the namespace in my ArcGIS Pro add-in project. Now ArcGIS Pro crashes when I attempt to load the add-in.

The Config.daml file also has references to the namespace used in the ArcGIS Pro add-in solution. It is not sufficient to only change the namespace in your class files. The Config.daml file namespace references also need to be changed, even though there will be no compilation errors if they are different.

#####Why is there a warning about keytips in Visual Studio when an ArcGIS Pro add is compiled? 

When you create an add-in using ArcGIS Pro SDK for .NET, you will see a "The required attribute 'keytip' is missing." warning in Visual Studio. Keytips are a component of 508 compilance.

![missing-keytip-issue.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/missing-keytip-issue.png "Missing keytip warning")

#####Why do controls not work in ArcGIS Pro after the add-in project's namespace and/or assembly is changed?

* You changed one or more of the following:
    * The Assembly name and/or default namespace in your project application properties in Visual Studio
    * The namespace in your add-in module and/or add-in class files.

When ArcGIS Pro loads your add-in, one or more of the controls defined in your add-in do not work. For example, a new button in your add-in is unresponsive when you click it and becomes permanently disabled.

**Fix**  
One or more of the following conditions may need to be fixed:  
* The **defaultAssembly** and **defaultNamespace** attributes on the root ```ArcGIS``` daml element within your Config.daml must be changed to match any changes you made to the corresponding Visual Studio project application properties.

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="MyRenamedAssembly.dll" defaultNamespace="MyRenamedAssembly" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

* If the namespace of an add-in class (in the code file) does not match the ```defaultNamespace``` attribute of the ```<ArcGIS>``` element in the Config.daml, you must fully qualify the ```className``` attribute of its daml element (with "namespace.classname") in Config.daml.

For example: Assume this is the class file of a button. Note the ```namespace```.
```C#

namespace MyRenamedAssembly.Addins {
     class Button1 : Button
    {
        protected override void OnClick() {
```

Assume this is the Config.daml. Note the ```<ArcGIS defaultNamespace```.
```xml

<!-- the defaultNamespace is MyRenamedAssembly -->
<ArcGIS defaultAssembly="MyRenamedAssembly.dll" defaultNamespace="MyRenamedAssembly" xmlns="...

    <!-- the button className attribute is fully qualified -->
   <button .... className="MyRenamedAssembly.Addins.Button1" ... />
```

* Rebuild the add-in project