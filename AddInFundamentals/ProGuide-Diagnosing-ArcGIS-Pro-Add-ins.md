```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:  Esri, https://www.esri.com  
Date:          11/05/2026  
ArcGIS Pro:    3.8  
IDE:           Visual Studio 2026, Visual Studio Code  
```


In this guide, you'll find solutions to the following issues sometimes encountered when developing with ArcGIS Pro addins:

* [3.3 - 3.6 Add-in does not compile in ArcGIS Pro 3.7](#33---36-add-in-does-not-compile-in-arcgis-pro-37)
* [Compiling in 3.7 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error](#compiling-in-37-gives-me-a-the-specified-runtimeidentifier-win10-x64-is-not-recognized-error)
* [Changing the NuGet package to 3.7 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error](#changing-the-nuget-package-to-37-gives-me-a-nu1202-package-esriarcgisproextensions30-is-not-compatible-error)
* [3.0 - 3.2 Add-in does not compile in ArcGIS Pro 3.3](#30---32-add-in-does-not-compile-in-arcgis-pro-33)
* [Compiling in 3.3 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error](#compiling-in-33-gives-me-a-the-specified-runtimeidentifier-win10-x64-is-not-recognized-error)
* [Changing the NuGet package to 3.3 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error](#changing-the-nuget-package-to-33-gives-me-a-nu1202-package-esriarcgisproextensions30-is-not-compatible-error)
* [2.x Add-in not loaded by ArcGIS Pro 3.0](#2x-addin-not-loaded-by-arcgis-pro-30)
* [2.x Add-in does not compile in ArcGIS Pro 3.0](#2x-addin-does-not-compile-in-arcgis-pro-30)
* [Add-in not loaded by ArcGIS Pro after building it in Visual Studio](#addin-not-loaded-by-arcgis-pro-after-building-it-in-visual-studio)
* [ArcGIS.Core.CalledOnWrongThreadException exception occurs](#arcgiscorecalledonwrongthreadexception-exception-occurs)
* [ArcGIS Pro cannot load your Add-in](#arcgis-pro-cannot-load-your-addin)
* [Image does not load on a Button control](#image-does-not-load-on-a-button-control)
* [Assembly name mismatch causes Visual Studio to display a compile warning](#assembly-name-mismatch-causes-visual-studio-to-display-a-compile-warning)
* [Namespace mismatch causes controls to not work or disappear](#namespace-mismatch-causes-controls-to-not-work-or-disappear)
* [Add-in causes Pro to crash on start-up](#addin-causes-pro-to-crash-on-start-up)
* [Copy-local=No is not working](#copy-localno-is-not-working)
* Utilities to troubleshoot add-ins:
  * [View the DAML elements loaded at startup: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
  * [Enable dynamic mode event logging: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)


## 3.3 - 3.6 Add-in does not compile in ArcGIS Pro 3.7

If you are seeing errors similar to the following:

```xml
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.3.7.0, Culture=neutral, 
   PublicKeyToken=8fc3cc631e44ad86' uses 'System.Runtime, Version=10.0.0.0, Culture=neutral, 
   PublicKeyToken=b03f5f7f11d50a3a' which has a higher version than referenced assembly 'System.Runtime' 
   with identity 'System.Runtime, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'  
   "YourProjectName here" ...
```

Change your target framework to .NET 10. At 3.7, ArcGIS Pro has moved to .NET 10.0. Consult [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information

## Compiling in 3.7 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error 

With .NET 10, you may need to change the value of your .csproj or .vbproj `<RuntimeIdentifier>`. Open your .csproj and ensure the following lines show the correct content. Change as needed:

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->

```

Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information

## Changing the NuGet package to 3.7 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error

When changing the NuGet package reference at 3.7, I get the following error:

```xml
Error	NU1202	Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx is not compatible with net10.0-windows7.0 
(.NETCoreApp,Version=v8.0). Package Esri.ArcGISPro.Extensions30 3.7.0.xxxx supports: net10.0-windows7.0 
(.NETCoreApp,Version=v8.0) AcmeAddin C:\Users\tester\source\AcmeAddin\AcmeAddin.csproj
```

You need to change your target framework to .NET 10. At 3.7, ArcGIS Pro has moved to .NET 10.0. Consult [ProGuide NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information

## 3.0 - 3.2 Add-in does not compile in ArcGIS Pro 3.3

If you are seeing errors similar to the following:

```xml
Error	CS1705
Assembly 'ArcGIS.Desktop.Framework' with identity 'ArcGIS.Desktop.Framework, Version=13.3.0.0, Culture=neutral, 
   PublicKeyToken=8fc3cc631e44ad86' uses 'System.Runtime, Version=8.0.0.0, Culture=neutral, 
   PublicKeyToken=b03f5f7f11d50a3a' which has a higher version than referenced assembly 'System.Runtime' 
   with identity 'System.Runtime, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'  
   "YourProjectName here" ...
```

Change your target framework to .NET 8. At 3.3, ArcGIS Pro has moved to .NET 8.0. Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information

## Compiling in 3.3 Gives me a "The specified RuntimeIdentifier win10-x64 is not recognized" error 

With .NET 8, you may need to change the value of your .csproj or .vbproj `<RuntimeIdentifier>`. Open your .csproj and ensure the following lines show the correct content. Change as needed:

```xml
<TargetFramework>net8.0-windows</TargetFramework>
<!--RuntimeIdentifier>win10-x64</RuntimeIdentifier --><!-- old - note win"10"-x64 -->
<RuntimeIdentifier>win-x64</RuntimeIdentifier><!-- new - "win10-x64" was changed to "win-x64" -->

```

Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information

## Changing the NuGet package to 3.3 gives me a "NU1202 Package Esri.ArcGISPro.Extensions30 is not compatible" error

When changing the NuGet package reference at 3.3, I get the following error:

```xml
Error	NU1202	Package Esri.ArcGISPro.Extensions30 3.3.0.52579 is not compatible with net6.0-windows7.0 
(.NETCoreApp,Version=v6.0). Package Esri.ArcGISPro.Extensions30 3.3.0.52579 supports: net8.0-windows7.0 
(.NETCoreApp,Version=v8.0) AcmeAddin C:\Users\tester\source\AcmeAddin\AcmeAddin.csproj
```

You need to change your target framework to .NET 8. At 3.3, ArcGIS Pro has moved to .NET 8.0. Consult [ProGuide NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information

## 2.x Addin not loaded by ArcGIS Pro 3.0

Addins are not forwards compatible across major releases. You will have to [migrate you add-in to 3.0](ProConcepts-3.0-Migration-Guide)

## 2.x Addin does not compile in ArcGIS Pro 3.0

ArcGIS Pro 3.0 is a **breaking change release**. ArcGIS Pro 3.0 has moved from .NET Framework 4.8 to .NET 6.0. You will have to [migrate you add-in to 3.0](ProConcepts-3.0-Migration-Guide), recompile, and fix any breaking changes.

## Addin not loaded by ArcGIS Pro after building it in Visual Studio

### Issue  
You launch ArcGIS Pro using the Visual Studio debugger or directly. Your addin does not load in ArcGIS Pro and is missing from the ribbon.

There are multiple causes for this issue.

### Cause 1   
* You've deleted the addin file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder.
* Without making any code changes, you build the add-in project in Visual Studio and start ArcGIS Pro or click the Start button in Visual Studio to start the debugger.

### Solution     
From the Visual Studio Build menu, click the Rebuild Solution menu item. This creates the add-in file (*.esriAddinX file) under the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder. When you start ArcGIS Pro, your add-in will now load.

When you Build the addin project, Visual Studio performs an incremental build. This means that if there are no code changes since the last build, the assemblies and addins are not recreated. Since you've deleted the addin file (\*.esriAddinX file) from the C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro folder, ArcGIS Pro cannot load it.  A Rebuild in Visual Studio will remove all the intermediary and compiled files (including C:\Users\\\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\\*.esriAddinX file) and recreate them after compilation.

### Cause 2
The addin you are attempting to load has a higher (newer) `desktopVersion` attribute value in the config.daml file than the ArcGIS Pro version on your machine. For example, you have ArcGIS Pro 2.6 on your machine, but the addin you're loading was created using ArcGIS Pro 2.9 SDK. You can find the version of the addin from the `desktopVersion` attribute value in the config.daml file.

```xml
...
 <AddInInfo id="{979319f4-267c-4bf9-981b-a7e41c0cc9cc}" version="1.0" desktopVersion="2.2.xxxx">
    <Name>ProAppModule1</Name>   
    <Description>ProAppModule2 description</Description>
    <Image>Images\AddinDesktop32.png</Image>
```

### Solution  
Upgrade the ArcGIS Pro version on your machine to match the addin version. The addin could be using API calls that are available only in the newer version of ArcGIS Pro. 

> The following two utilities can be used to troubleshoot issues with ArcGIS Pro addins:

> * [View the DAML elements loaded at startup: dumpcombineddaml](ProGuide-Command-line-switches-for-ArcGISPro.exe#view-the-daml-elements-loaded-at-startup)
> * [Enable dynamic mode event logging: enablediagnostics](ProGuide-Command-line-switches-for-ArcGISPro.exe#enable-dynamic-mode-event-logging)


Note: ArcGIS Pro **3.0** is a breaking change release. All 2.x addins must be [migrated to 3.0](ProConcepts-3.0-Migration-Guide) before they can be run on ArcGIS Pro 3.0.

### Cause 3
The addin you are attempting to load might not be digitally signed.  ArcGIS Pro on your system could be configured to load only digitally signed add-ins.  These settings are defined in ArcGIS Pro using the Add-In Manager. Add-In Manager can be accessed from Pro's backstage.  Using the Add-In Manager you can configure ArcGIS Pro to load only digitally signed addins.  

### Solution  

To check the settings defined in the Add-In Manager, launch ArcGIS Pro. From the start-up page access the backstage by clicking on "About ArcGIS Pro".  Click on the "Add-In Manager" tab.  Click on Options. You can see the different settings that can be used to control the loading of addins.  Check to see if you have either one of the first two radio button options checked on.

![addin-manager.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/addin-manager.png "Add-In Manager")

>Note: You can also perform some [advanced configurations of ArcGIS Pro to control loading of Add-ins using registry keys](ArcGIS-Pro-Registry-Keys#blockaddins).

### Cause 4
* Double check that RegisterAddin.exe was able to successfully register your addin. RegisterAddin.exe registers your addin after each compile/build. It will write the status of the registration (success/failure) to the Visual Studio output window. If you do not see a status message then check the verbosity setting for builds in your Visual Studio "Options". Go to Tools->Options->Projects and Solutions->Build and Run->MSBuild project build output verbosity. Make sure it is set to "Normal" or better.

```
PackageType: Addin
1>  Deploying Addin...
1>  ArcGISFolder Name: C:\ProgramData\EsriProCommon\...
Execute RegisterAddIn.exe "E:\Data\SDK\TestAddin\bin\Debug\net8.0-windows\TestAddin.esriAddinX" /s...
1>
1>Done building project "TestAddin.csproj".
1>
1>Build succeeded.
```

### Solution 

Examine why RegisterAddin.exe registration failed and correct the issue. It may be that the location of your MyDocuments folder is invalid, especially if you are using a custom path or setting - you can consult [Configuration of the My Documents folder](https://support.microsoft.com/en-us/topic/configuration-of-the-my-documents-folder-dfd9a90d-8f80-18d6-e7cc-f1566fc3b10b) for more information on how Windows configures "My Documents".

## ArcGIS.Core.CalledOnWrongThreadException exception occurs

### Issue   
When you're debugging or using an add-in, you receive an ArcGIS.Core.CalledOnWrongThreadException error.

![called-on-wrong-thread-exception.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/called-on-wrong-thread-exception.png "Called on wrong thread exception")

### Cause   
If an API method on a particular object in your add-in is called on the wrong thread, the call generates an ArcGIS.Core.CalledOnWrongThreadException exception. Refer to [Tasks and the task asynchronous pattern](ProConcepts-Framework#tasks-and-the-task-asynchronous-pattern) topic in the [ProConcepts: Framework](ProConcepts-Framework).

### Solution  
The ArcGIS Pro framework provides a custom Task scheduler that should be used when dispatching Tasks that make calls to synchronous methods within ArcGIS Pro SDK. Add-in developers should call QueuedTask.Run.

```cs    
  Task t = QueuedTask.Run(()=>
      {
        // Call synchronous SDK methods here
      });
```

The method in your add-in that is throwing this error is a synchronous method.  Synchronous methods should be called on the worker thread only. Methods of this type are annotated within the API reference, and a code tip will appear when hovering over the method. The code tip will say "This method must be called on the MCT. Use QueuedTask.Run."

![mct.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/MCT.png "MCT")

## ArcGIS Pro cannot load your Addin  

### Issue 
* Your addin has been successfully installed on a client machine
* Your addin worked fine on a previous release
* Your addin is no longer being loaded by Pro, even after you have deleted the assembly cache folder for the addin.

### Cause   
Copy Local on at least one of your ArcGIS Pro assembly references is set to **true**.

### Solution  
Check the properties of all your ArcGIS Pro assembly references in your add-in project. Ensure the Copy Local setting is set to **false**. By default, whenever a .NET assembly reference is added to your project, the default Visual Studio behavior is to set "Copy Local" to true (You cannot change this default behavior in Visual Studio). Whenever you manually add an ArcGIS Pro assembly reference to your add-in project make sure to set Copy Local to **false**. This is detailed in [ProConcepts Advanced Topics, ArcGIS Pro Assembly references in your project](ProConcepts-Advanced-Topics#arcgis-pro-assembly-references-in-your-project)

## Image does not load on a Button control

Consult [ProGuide Content and Image Resources, Image Content](ProGuide-content-and-image-resources#image-content) on options for including image content with an add-in.

## Assembly name mismatch causes Visual Studio to display a compile warning 

### Issue  
When you compile an add-in project, you get a warning in Visual Studio that says "\<AddInAssembly.dll> was not found. The value of the defaultAssembly attribute in the config.daml should match the name of the of the assembly for the add-in project."

![default-assembly.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/default-assembly.png "Missing default assembly")

### Cause   
The config.daml file in an ArcGIS Pro add-in specifies the name of the assembly using the defaultAssembly attribute. If the assembly does not exist in the add-in package (.esriAddInX file), a warning appears in Visual Studio when the add-in is compiled.

### Solution  
 Find the defaultAssembly attribute value listed in your config.daml file. Access your add-in project's Properties page through its context menu. Confirm that the entry in the Assembly Name text box matches the defaultAssembly attribute value from the config.daml file.

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="ChangedAssemblyName.dll" defaultNamespace="ChangedAssemblyName" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

Notice that the `defaultAssembly` and `defaultNamespace` attribute values in the Config.daml do **not** match the corresponding assembly name and default namespace name shown below in the Visual Studio project properties in this example. So either the Config.daml or the Visual Studio values would need to be changed so that they match.

![project-assembly.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/project-assembly.png "Project's default namespace")

## Namespace mismatch causes controls to not work or disappear

### Issue  
When you click a button on the ArcGIS Pro ribbon created by your add-in, the button disappears. 

### Cause   
The button's class (or code behind) is not found by the ArcGIS Pro add-in framework. This is most likely because the namespace declared in the config.daml file and the namespace of the button’s class file do not match.

**Note:** As of Visual Studio 2022, Visual Studio uses the following macro to determine the default namespace name based on the name of the .csproj/.vbproj: `$(MSBuildProjectName.Replace(" ", "_"))`

This macro can cause a mismatch if you change the name of your project file in addition to the `defaultNamespace` in the Config.daml. Also notice that the default namespace macro will remove underscored "_" if they are present in the project name. Using underscores, therefore, in the project name should be avoided.

### Solution  

Find the defaultNamespace attribute value listed in your config.daml file. 

```xml

<?xml version="1.0" encoding="utf-8"?>
<ArcGIS defaultAssembly="ProAppModule1.dll" defaultNamespace="ChangedAssemblyName" xmlns="..." xmlns:xsi="..." xsi:schemaLocation="...">
  <AddInInfo id="...
....

```

Access your addin project's Properties page through its context menu. Make sure that the `defaultNamespace` attribute in the Config.daml matches the Default Namespace in the Visual Studio project properties. Notice that, in this case, the Config.daml `defaultNamespace` is set to `ChangedAssemblyName` whereas the Default Namespace for the project is set to `ProAppModule1`. Therefore, to fix this issue, either the value in the Config.daml or the value in the Visual Studio properties would need to be changed so that they match.

![project-assembly.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide-Diagnosing-ArcGISPro-Addins/project-assembly.png "Project's default namespace")

If your button class (or any ArcGIS Pro Control) is inside a folder in the addin project or inside a nested namespace, enter the fully qualified class name for the button's className attribute in the config.daml file. The following example shows a button class in the "ProAppModule1.Ribbon.ActivateButton" namespace:

```xml

  <button id="ProAppModule1_Ribbon_ActivateButton"
caption="ActivateButton" 
        className="ProAppModule1.Ribbon.ActivateButton"...

```

## Addin causes Pro to crash on start-up

### Issue
An addin that had previously worked on the previous *3.x* release of Pro crashes the application after an upgrade of Pro.

### Cause
Assuming that this is *not* a coding issue (null variable, bad path or name in your code, etc,etc), check your Pro API assembly references in the Visual Studio IDE. The most common cause of unexplained add-in crashes after a Pro upgrade are Pro API assembly references with the `Copy Local` property set to *true*. By default, Visual Studio sets Copy Local = Yes for _**any**_ assembly reference added to a .NET project. There is no way to change this default behavior. Any assembly with Copy Local = true semantics is copied to the Pro add-in (or configuration or plug-in) assembly cache at runtime. If the Pro API assembly copied is the wrong version then when the addin loads it, it (and Pro) will crash.

### Solution

In Visual Studio, check your Pro API assembly properties. Change any Copy Local = Yes settings to Copy Local = No. Recompile and redeploy your add-in (double-click, xcopy, if it was being loaded from a well-known folder)

Note: The Pro SDK project templates ensure that Pro API references automatically added (by the template) when a project (.csproj or .vbproj) is created have Copy Local = false. Copy Local = true only occurs for references you add "by hand" at some point after the project has been created.

## Copy Local=No Is Not Working

### Issue
Setting the Copy Local=No assembly property has no effect. The assembly is still copied locally (and is deployed with the addin)

### Cause
MSBuild actually uses a "<Private>False</Private>" tag to control the copy local behavior. See [MSBuild project items](https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items?view=vs-2022).

### Solution
At the time of writing, 4/25/22, Visual Studio 2022 v17.1.6 or less does not currently add a `<Private>False | True</Private>` tag into the .csproj/.vbprj to control copy local behavior. If you are experiencing issues with the copy local behavior of Visual Studio 2022, try adding a `<Private>` tag to the relevant assembly reference in the .csproj/.vbprj.

```xml
<!-- Before -->
 <Reference Include="SomeCustom3rdparty">
      <HintPath>C:\Data\bin\SomeCustom3rdparty.dll</HintPath>
      <CopyLocal>False</CopyLocal>
 </Reference>

<!-- After -->
<Reference Include="SomeCustom3rdparty">
      <HintPath>C:\Data\bin\SomeCustom3rdparty.dll</HintPath>
      <CopyLocal>False</CopyLocal>
      <Private>False</Private>
 </Reference>

```

