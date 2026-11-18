```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

This ProGuide explains how to install and uninstall ArcGIS Pro SDK for .NET for Visual Studio 2026 and Visual Studio Code.

Beginning with ArcGIS Pro 3.8, ArcGIS Pro SDK for .NET supports add-in development in two integrated development environments: Visual Studio 2026 and Visual Studio Code. Below are the installation, upgrade, and uninstall instructions for each development environment. Follow the section for the development environment you use.

##### In this topic

* [Visual Studio 2026](#visual-studio-2026)
    * [Install ArcGIS Pro SDK for .NET](#install-arcgis-pro-sdk-for-net)
    * [Upgrade ArcGIS Pro SDK for .NET](#upgrade-arcgis-pro-sdk-for-net)
    * [Uninstall ArcGIS Pro SDK for .NET](#uninstall-arcgis-pro-sdk-for-net)
    * [Distribute ArcGIS Pro SDK for .NET using a private gallery](#distribute-arcgis-pro-sdk-for-net-using-a-private-gallery)
* [Visual Studio Code](#visual-studio-code)
    * [Install ArcGIS Pro SDK for .NET in Visual Studio Code](#install-arcgis-pro-sdk-for-net-in-visual-studio-code)
    * [Upgrade ArcGIS Pro SDK for .NET in Visual Studio Code](#upgrade-arcgis-pro-sdk-for-net-in-visual-studio-code)
    * [Uninstall ArcGIS Pro SDK for .NET from Visual Studio Code](#uninstall-arcgis-pro-sdk-for-net-from-visual-studio-code)
* [Upgrade to .NET 10.0](#upgrade-to-net-100)
* [Migrating from 2.x](#migrating-from-2x)
*** 

## Visual Studio 2026

### Overview
ArcGIS Pro SDK for .NET provides the following 3 Visual Studio extensions (.vsix files):  
* **ArcGIS Pro SDK for .NET:** A collection of project and item templates to create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Utilities):**  A collection of utilities to help create ArcGIS Pro Add-ins.
* **ArcGIS Pro SDK for .NET (Migration):**  Migrates ArcGIS Pro SDK 2.x extensions to ArcGIS Pro SDK 3.0 for .Net

You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. 

Pro SDK for .NET extensions can be integrated into Visual Studio 2026 **v18.4.1 or higher** only. ArcGIS Pro 3.8 (and higher versions) SDK requires **.NET 10** or [better](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Refer to the [Requirements](Home#requirements) section of the wiki for a detailed list of requirements to work with the SDK.

### Install ArcGIS Pro SDK for .NET

To install ArcGIS Pro SDK for .NET, complete the following steps:

1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog.
1. Confirm that the "Browse Location" is set to **Visual Studio Marketplace**.  
    ![Online_Option1.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Marketplace")  
1. Type **ArcGIS Pro SDK** in the search box.  Among the search results found, the items you will need are ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) as shown in the following screen shot:  
    ![Search1.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  
1. Choose the ArcGIS Pro SDK for .NET package and click the **Install** button. Optionally, choose ArcGIS Pro SDK for .NET (Utilities) and ArcGIS Pro SDK for .NET (Migration) and click the Install button for each of these extensions.  This will allow you to download and install all three extensions in one step.
1. ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio windows are closed. 
    ![SDK_Install.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install_1.png "ArcGIS Pro SDK Install")  
1. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation.  
     ![SDK_Install.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-2.png "ArcGIS Pro SDK Install")    
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio.  
    * Access the **Create New Project** option from the Visual Studio start window.   
    ![CreateNewProject.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/CreateNewProject.png "Create New Project")  
    Filter all the available Project templates by using custom **ArcGIS Pro SDK** _Project Type_ Filter.  You should see ArcGIS Pro SDK templates. 
    ![ArcGIS_Pro_Addins.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins.png "ArcGIS Pro SDK templates filter") 
<br/>
Note: After installation, the Manage Extensions dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.

See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.  

### Upgrade ArcGIS Pro SDK for .NET

**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you will already have the newer version of ArcGIS Pro SDK for .NET on your machine. 

 ![auto-update.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you will encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  Enable/disable auto-updates per extension in **Extension -> Manage Extensions**.  Enable/disable auto-updates at a global level through **Tools -> Options**.

If you do not have the **Automatically update extensions** option checked in Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:
 
1. Start Visual Studio.
1. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Click the **Updates** tab on the top.
1. When an update for these products are available, ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.
1. Choose ArcGIS Pro SDK for .NET and click the **Update** button.
1. ArcGIS Pro SDK for .NET will be scheduled for update when Visual Studio windows are closed. Click Close to dismiss the dialog and exit Visual Studio.  The VSIX Installer dialog will appear. Click Modify to update ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the update installation.
1. Choose the ArcGIS Pro SDK for .NET (Utilities) package from **Visual Studio Marketplace**. Click the **Update** tab. Update the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  
1. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are updated in Visual Studio by checking the version of the packages on the  **Manage Extensions** dialog box in Visual Studio.  
   <!-- ![new-version-vsix.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version") -->

### Uninstall ArcGIS Pro SDK for .NET

1. Start Visual Studio. On the **Extensions** menu, choose **Manage Extensions**.  This will bring up the Manage Extensions dialog. 
1. Click the **Installed** tab at the top.   
1. Find the ArcGIS Pro SDK for .NET, ArcGIS Pro SDK for .NET (Migration) and ArcGIS Pro SDK for .NET (Utilities) packages and click the ellipsis button and select **Uninstall**.  
 ![vsix-uninstall.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

### Distribute ArcGIS Pro SDK for .NET using a private gallery

![private-gallery.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/private-gallery.png "Private gallery")

You can share ArcGIS Pro SDK for .NET by posting the VSIX  packages to a private gallery on the intranet for your organization.  Use the instructions from Visual Studio's [Private Galleries](https://docs.microsoft.com/en-us/visualstudio/extensibility/private-galleries) documentation to set up your own portal from which your users can install ArcGIS Pro SDK for .NET.

You can download ArcGIS Pro SDK for .NET from "My Esri" (https://my.esri.com) or from [Visual Studio Marketplace](https://marketplace.visualstudio.com/).

***

## Visual Studio Code

### Visual Studio Code overview

Beginning with ArcGIS Pro 3.8, ArcGIS Pro SDK for .NET supports Visual Studio Code currently at v1.140 at the time of this writing. ArcGIS Pro SDK 3.8 requires **.NET 10** or [better](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Refer to the [Requirements](Home#requirements) section of the wiki for a detailed list of requirements to work with the SDK.

ArcGIS Pro SDK for .NET provides one Visual Studio Code extension (`.vsix` file):

* **ArcGIS Pro SDK for .NET:** A collection of all ArcGIS Pro SDK project templates, item templates, and the **Pro Fix References** command.

Only this one extension is required for ArcGIS Pro SDK development in Visual Studio Code. You do not need to install separate Utilities extensions. You do not need administrative access or elevated user permissions to install the extension.

### Install ArcGIS Pro SDK for .NET in Visual Studio Code

To install ArcGIS Pro SDK for .NET, complete the following steps:

1. Start Visual Studio Code.
1. Open the **Extensions** view by clicking the Extensions button on the Activity Bar or pressing **Ctrl+Shift+X**.<br/>
   ![Extensions.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/Extensions.png "Visual Studio Code Extensions")  
1. Type **ArcGIS Pro SDK** in the Marketplace search box.
1. Select **ArcGIS Pro SDK for .NET**, confirm that the publisher is Esri, and click **Install**.
1. If prompted, restart Visual Studio Code.
1. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio Code:
    * Open the Command Palette by pressing **Ctrl+Shift+P**.
    * Type **ArcGIS Pro SDK**.
    * Confirm that the ArcGIS Pro SDK commands are listed, including **New Project**, **New Item**, and **Fix References**. <br/>
    ![ProSDKCommands.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKCommands.png "ArcGIS Pro SDK Commands")  

If your organization provides the extension as a downloaded `.vsix` file, open the **Extensions** view, click the **Views and More Actions** ellipsis button, select **Install from VSIX...**, and select the ArcGIS Pro SDK for .NET `.vsix` file.

Note: After installation, the Extensions view can be used to enable, disable, update, or uninstall ArcGIS Pro SDK for .NET.

See [ProGuide: Visual Studio Code](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Visual-Studio-Code) to learn how to create, build, and debug ArcGIS Pro add-ins in Visual Studio Code.

### Upgrade ArcGIS Pro SDK for .NET in Visual Studio Code

**Warning**: Visual Studio Code updates extensions automatically by default. An automatic update can result in an older version of ArcGIS Pro being used with a newer version of ArcGIS Pro SDK for .NET. If this happens, you can encounter errors when you create or build an ArcGIS Pro add-in. To prevent a version mismatch, disable automatic updates for the ArcGIS Pro SDK for .NET extension.

To upgrade ArcGIS Pro SDK for .NET manually, complete the following steps:

1. Start Visual Studio Code.
1. Open the **Extensions** view by pressing **Ctrl+Shift+X**.
1. Select **ArcGIS Pro SDK for .NET** in the Installed extensions list.
1. If an **Update** button is available, click it to install the update.
1. If prompted, restart Visual Studio Code.
1. Verify the updated version on the extension details page.

If your organization provides the extension as a `.vsix` file, obtain the updated ArcGIS Pro SDK for .NET `.vsix` file from your administrator and use **Install from VSIX...** to install it.

### Uninstall ArcGIS Pro SDK for .NET from Visual Studio Code

1. Start Visual Studio Code.
1. Open the **Extensions** view by pressing **Ctrl+Shift+X**.
1. Select **ArcGIS Pro SDK for .NET** in the Installed extensions list.
1. Click the gear button and select **Uninstall**. <br/>
   ![ProSDKUninstall.png](https://ArcGIS.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSCode/ProSDKUninstall.png "Pro SDK Uninstall") 
1. If prompted, restart Visual Studio Code.

## Upgrade to .NET 10.0

Starting at release 3.7, ArcGIS Pro moved to .NET 10.0, Microsoft's latest version of .NET (formerly known as ".NET Core") with Long Term Support, LTS. This is **_not_** a breaking change but will require an update of Visual Studio 2026 to version 18.4.1+ and .NET 8 to .NET 10.0. Consult the [ProGuide: .NET 10 Upgrade](ProGuide-NET-10-Upgrade) for more information.

## Migrating from 2.x

If you have an addin created using version 2.x and the .NET Framework, follow the procedure in the [ProConcepts: 3.0 Migration Guide](ProConcepts-3.0-Migration-Guide) to convert your project to Pro 3.0+ and .NET 6+ (from .NET Framework) **_first_** and _then_ follow the procedure in the [ProGuide: .NET 10.0 Upgrade](ProGuide-NET-10-Upgrade), as necessary, to re-compile on Pro 3.8+ and .NET 10.0.
 