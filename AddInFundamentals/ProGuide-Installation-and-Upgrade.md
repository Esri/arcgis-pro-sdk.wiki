```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          04/04/2024
ArcGIS Pro:    3.3
Visual Studio: 2022
```

This ProGuide explains how to install and uninstall ArcGIS Pro SDK for .NET.

##### In this topic

* [Install ArcGIS Pro SDK for .NET](#install-arcgis-pro-sdk-for-net)
  * [Upgrade to .NET 8.0](#upgrade-to-net-80)
  * [Migrating from 2.x](#migrating-from-2x)
* [Upgrade ArcGIS Pro SDK for .NET](#upgrade-arcgis-pro-sdk-for-net)  
* [Uninstall ArcGIS Pro SDK for .NET](#uninstall-arcgis-pro-sdk-for-net)
* [Distribute ArcGIS Pro SDK for .NET using a private gallery](#distribute-arcgis-pro-sdk-for-net-using-a-private-gallery)

*** 
## Overview
ArcGIS Pro SDK for .NET provides the following 3 Visual Studio extensions (.vsix files):  
* **ArcGIS Pro SDK for .NET:** A collection of project and item templates to create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Utilities):**  A collection of utilities to help create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Migration):**  Migrates ArcGIS Pro SDK 2.x extensions to ArcGIS Pro SDK 3.0 for .Net

You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. 

### Visual Studio 2022

Pro SDK for .NET extensions can be integrated into Visual Studio 2022 **v17.8 or higher** only. ArcGIS Pro 3.3 SDK requires ArcGIS Pro 3.3 and **.NET 8** or [better](https://dotnet.microsoft.com/en-us/download/dotnet/8.0). Refer to the [Requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements) section of the wiki for a detailed list of requirements to work with the SDK.  

## Install ArcGIS Pro SDK for .NET

To install ArcGIS Pro SDK for .NET, complete the following steps:

1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog.
1. Expand the **Online** folder on the left and choose **Visual Studio Marketplace**.  
    ![Online_Option1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Marketplace")  
1. Type **ArcGIS Pro SDK** in the search box in the upper right corner.  Among the search results found, the items you will need are ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) as shown in the following screen shot:  
    ![Search1.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  
1. Choose the ArcGIS Pro SDK for .NET package and click the **Download** button. Optionally, choose ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) and click the Download button for each of these extensions.  This will allow you to download and install all three extensions in one step.
1. ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio windows are closed. 
    ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  
1. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation.  
     ![SDK_Install.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-2.png "ArcGIS Pro SDK Install")    
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio.  
    * Access the **Create New Project** option from the Visual Studio start window.   
    ![CreateNewProject_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject_VS2019.png "Create New Project")  
    Filter all the available Project templates by using custom **ArcGIS Pro SDK** _Project Type_ Filter.  You should see ArcGIS Pro SDK templates. 
    ![ArcGIS_Pro_Addins_VS2019.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_VS2019.png "ArcGIS Pro SDK templates filter") 
Note: After installation, the Manage Extensions dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.

See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.  

### Upgrade to .NET 8.0

At release 3.3, ArcGIS Pro has moved to .NET 8, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. This is **_not_** a breaking change but will require an update of Visual Studio 2022 to version 17.8+ and .NET 6 to .NET 8. Consult the [ProGuide .NET 8 Upgrade](ProGuide-NET-8-Upgrade) for more information.

### Migrating from 2.x

If you have an addin created using version 2.x and the .NET Framework, follow the procedure in the [ProConcepts 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) to convert your project to Pro 3.0+ and .NET 6+ (from .NET Framework) **_first_** and _then_ follow the procedure in the [ProGuide .NET 8 Upgrade](ProGuide-NET-8-Upgrade), as necessary, to re-compile on Pro 3.3+ and .NET 8.

## Upgrade ArcGIS Pro SDK for .NET

**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you will already have the newer version of ArcGIS Pro SDK for .NET on your machine. 

 ![auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you will encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  Enable/disable auto-updates per extension in **Extension -> Manage Extensions**.  Enable/disable auto-updates at a global level through **Tools -> Options**.

**Note:** Auto-update of selected extensions can be turned off. We recommend that you use this feature to turn off the update of ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) extension packages.

 ![turn-off-auto-update.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/turn-off-auto-update.png "Automatically update extensions")

If you do not have the **Automatically update extensions** option checked in Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:
 
1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Expand the **Updates** folder on the left and choose **Visual Studio Marketplace**.
1. When an update for these products are available, ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.
1. Choose ArcGIS Pro SDK for .NET and click the **Update** button.
1. ArcGIS Pro SDK for .NET will be scheduled for update when Visual Studio windows are closed. Click Close to dismiss the dialog and exit Visual Studio.  The VSIX Installer dialog will appear. Click Modify to update ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the update installation.
1. Choose the ArcGIS Pro SDK for .NET (Utilities) package from **Visual Studio Marketplace**. Click the **Update** button. Update the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  
1. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are updated in Visual Studio by checking the version of the packages on the  **Manage Extensions** dialog box in Visual Studio.  
    ![new-version-vsix.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")

## Uninstall ArcGIS Pro SDK for .NET

1. Start Visual Studio. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Expand the **Installed** folder on the left and choose **All**.   
1. Find the ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Migration) and ArcGIS Pro SDK for .NET (Utilities) packages and click the **Uninstall** button.  
 ![vsix-uninstall.png](https://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

## Distribute ArcGIS Pro SDK for .NET using a private gallery

![private-gallery.png](https://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/private-gallery.png "Private gallery")

You can share ArcGIS Pro SDK for .NET by posting the VSIX  packages to a private gallery on the intranet for your organization.  Use the instructions from Visual Studio's [Private Galleries](https://docs.microsoft.com/en-us/visualstudio/extensibility/private-galleries) documentation to set up your own portal from which your users can install ArcGIS Pro SDK for .NET.

You can download ArcGIS Pro SDK for .NET from "My Esri" (http://my.esri.com) or from [Visual Studio Marketplace](https://marketplace.visualstudio.com/).

 