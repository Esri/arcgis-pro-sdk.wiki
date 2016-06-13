```
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          02/22/2016
ArcGIS Pro:    1.2
Visual Studio: 2013, 2015
```

This ProGuide explains how to install, upgrade and uninstall ArcGIS Pro SDK for .NET.

#####In this topic

* [Install ArcGIS Pro SDK for .NET](#install-arcgis-pro-sdk-for-net)
 * [Install from within Visual Studio (recommended method)](#install-from-within-visual-studio)
 * [Install from My Esri download](#install-from-my-esri-download)
   * [VSIX installation (option 1)](#vsix-installation-option-1)
    * [MSI  installation (option 2)](#msi-installation-option-2)
* [Upgrade ArcGIS Pro SDK for .NET](#upgrade-arcgis-pro-sdk-for-net)
	* [Upgrade from within Visual Studio (recommended method)](#upgrade-from-within-visual-studio)
	* [Upgrade from My Esri download](#upgrade-from-my-esri-download)
		* [Upgrade using VSIX files (option 1)](#upgrade-using-vsix-files-option-1)
		* [Upgrade using MSI files (option 2)](#upgrade-using-msi-files-option-2)
* [Uninstall ArcGIS Pro SDK for .NET](#uninstall-arcgis-pro-sdk-for-net)


***



##Install ArcGIS Pro SDK for .NET

ArcGIS Pro SDK for .NET templates and utilities are available as Visual Studio extensions (.vsix files) or as a Windows Installer (.msi file) program. You do not need administrative access or elevated user permissions to install ArcGIS Pro SDK for .NET. 

Choose either one of the following installation mechanisms:  
* [Install from within Visual Studio](#install-from-within-visual-studio) (recommended method)
* [Install from My Esri download](#install-from-my-esri-download)


### Install from within Visual Studio

To install ArcGIS Pro SDK for .NET from within Visual Studio, complete the following steps:

1. Start Visual Studio.
2. On the **Tools** menu, choose **Extensions and Updates**. 

 ![VS_StartPage1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VS_StartPage1.png "Extension and Updates")

3. Expand the **Online** folder on the left and choose **Visual Studio Gallery**.

 ![Online_Option1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Online_Option1.png "Visual Studio Gallery")  

4. Type **ArcGIS Pro SDK** in the search box in the upper right corner of the **Extensions and Updates** dialog box.  Among the search results found, the items you'll need are ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) as shown in the following screen shot:  

 ![Search1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Search1.png "ArcGIS Pro SDK Search")  

5. Choose the ArcGIS Pro SDK for .NET package and click the **Download** button. 

 ![Download_Templates1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Download_Templates1.png "ArcGIS Pro SDK Download")  

6. The **Download and Install** dialog box for ArcGIS Pro SDK for .NET appears. If you're satisfied with the license agreement, click the **Install** button to complete the installation. 

 ![SDK_Install.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install.png "ArcGIS Pro SDK Install")  

7. Choose the ArcGIS Pro SDK for .NET (Utilities) package and click the **Download** button. Install the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  

8. Once the installations of the ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) packages are complete, you'll see a green check mark next to them in the **Extensions and Updates** dialog box.  </li>

 ![Green_Check1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Green_Check1.png "ArcGIS Pro SDK Green Check") 

9. Restart Visual Studio by clicking **Restart Now** at the lower right corner of the **Extensions and Updates** dialog box. 

 ![VS_Restart1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VS_Restart1.png "ArcGIS Pro SDK VS Restart") 

10. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio. You should see an ArcGIS folder within the set of New Project templates for Visual C# and Visual Basic.
 ![ArcGIS_Pro_Addins_CS1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_CS1.png "ArcGIS Pro SDK templates")  

Note: After installation, the **Extensions and Updates** dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.

See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.   

###Install from My Esri download

You can also download ArcGIS Pro SDK for .NET from My Esri (http://my.esri.com). The content of the ArcGISProSDK.msi file is identical to the content of the proapp-sdk-templates.vsix and proapp-sdk-utilities.vsix files. Install using either the VSIX method or the MSI method but not both. 

| Install method (choose one)|Use these files|
| :------------- | :------------- |
| VSIX| proapp-sdk-templates.vsix *, proapp-sdk-utilities.vsix * | 
|MSI    |ArcGISProSDK.msi*, ArcGIS ProSDK.cab| 

*Double-click these files to install.


####VSIX installation (option 1)

To download the two .vsix files (proapp-sdk-templates.vsix and proapp-sdk-utilities.vsix), complete the following steps:

1. Double-click proapp-sdk-templates.vsix.

2. The **VSIX Installer** dialog box for ArcGIS Pro SDK for .NET appears. If you're satisfied with the license agreement, click the **Install** button to complete the installation.

 ![VSIX-1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-1.png "ArcGIS Pro SDK for .NET install")  

3. Double-click proapp-sdk-utilities.vsix.

4. The **VSIX Installer** dialog box for ArcGIS Pro SDK for .NET (Utilities) appears. If you're satisfied with the license agreement, click the **Install** button to complete the installation. 

5. If Visual Studio was open, close and restart it to refresh its templates.

6. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio. You should see an ArcGIS folder within the set of New Project templates for Visual C# and Visual Basic.

![ArcGIS_Pro_Addins_CS1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_CS1.png "ArcGIS Pro SDK templates")  

Note: After installation, the **Extensions and Updates** dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.

See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro. 

####MSI installation (option 2)

An .msi file has been provided for those who prefer the .msi mechanism or their organization policies require it. To download the .msi file, complete the following steps:

1. Double-click ArcGISProSDK.msi.  
 
2. Follow the instructions displayed on the dialog box to complete the ArcGIS Pro SDK for .NET installation.  

3. If Visual Studio was open, close and restart it to refresh its templates.

4. Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio. You should see an ArcGIS folder within the set of New Project templates for Visual C# and Visual Basic.

 ![ArcGIS_Pro_Addins_CS1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/ArcGIS_Pro_Addins_CS1.png "ArcGIS Pro SDK templates")  

Note: After installation, use the Control Panel to modify or uninstall the ArcGIS Pro SDK for .NET package.

See [ProGuide: Build your first add-in](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to learn how to create add-ins to customize and extend ArcGIS Pro. 

##Upgrade ArcGIS Pro SDK for .NET

Choose either one of the following installation mechanisms:  
* [Upgrade from within Visual Studio (recommended method)](#upgrade-from-within-visual-studio)
* [Upgrade from My Esri download](#upgrade-from-my-esri-download)

###Upgrade from within Visual Studio

If you installed ArcGIS Pro SDK for .NET from within Visual Studio, follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET.

>**Warning**: If you have the **Automatically update extensions** option checked in Visual Studio, you'll already have the newer version of ArcGIS Pro SDK for .NET on your machine. 

> ![auto-update.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/auto-update.png "Automatically update extensions")
 
>**We recommend that you turn this feature off**. With this auto-update extensions feature in Visual Studio, you could get into a state where you're using an older version of ArcGIS Pro with a newer version of ArcGIS Pro SDK (which was upgraded automatically in Visual Studio). If this happens, you'll encounter errors when you attempt to create an ArcGIS Pro add-in using the SDK.  See this [FAQ ](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ#why-do-i-get-the-message-arcgis-pro-1x-sdk-for-net-cannot-be-installed-over-arcgis-pro-1xxxxx-in-visual-studio-when-i-attempt-to-create-a-new-arcgis-pro-add-in) for more information on this issue. In Visual Studio enable/disable auto-updates per extension in Tools -> Extensions and Update or at a global level through Tools -> Options

>**Note:** If you have Visual Studio 2015 Update 2 installed, you will have the ability to turn off the auto update of selected extensions. We recommend that you use this feature to turn off the update of ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) extension packages.

> ![turn-off-auto-update.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/turn-off-auto-update.png "Automatically update extensions")

If you do not have the **Automatically update extensions** option checked in Visual Studio (**_recommended_**), follow these steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:
 
1. Start Visual Studio.
2. On the **Tools** menu, choose **Extensions and Updates**. 

 ![VS_StartPage1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VS_StartPage1.png "Extension and Updates")

3. Expand the **Updates** folder on the left and choose **Visual Studio Gallery**.

 ![upgrade_Option1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/upgrade_Option1.png "Visual Studio Gallery") 
 
4. ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) will be listed as packages to update.

5. Choose ArcGIS Pro SDK for .NET and click the **Update** button.

6. The **Download and Install** dialog box for ArcGIS Pro SDK for .NET appears.  If you're satisfied with the license agreement, click the **Install** button to complete the installation. 

 ![SDK_Install.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/SDK_Install.png "ArcGIS Pro SDK Install")  

7. Choose the ArcGIS Pro SDK for .NET (Utilities) package and click the **Update** button. Install the ArcGIS Pro SDK for .NET (Utilities) package in the same manner.  

8. Once the installations of the ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) packages are complete, you'll see a green check mark next to them in the **Extensions and Updates** dialog box.  

 ![Green_Check1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/Green_Check1.png "ArcGIS Pro SDK Green Check") 

9. Restart Visual Studio by clicking **Restart Now** at the lower right corner of the **Extensions and Updates** dialog box. 

 ![VS_Restart1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VS_Restart1.png "ArcGIS Pro SDK VS Restart") 
 
10. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio by checking the version of the packages on the **Extensions and Updates** dialog box in Visual Studio.  

![new-version-vsix.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")

###Upgrade from My Esri download

You can also download ArcGIS Pro SDK for .NET from My Esri (http://my.esri.com). The content of the ArcGISProSDK.msi file is identical to the content of the proapp-sdk-templates.vsix and proapp-sdk-utilities.vsix files. Upgrade using the same mechanism you used to install the previous version of ArcGIS Pro SDK for .NET. See the FAQ [How do I know if I have used the VSIX or MSI mechanism to install ArcGIS Pro SDK for .NET?](https://github.com/Esri/arcgis-pro-sdk/wiki/FAQ#how-do-i-know-if-i-have-used-the-vsix-or-msi-mechanism-to-install-arcgis-pro-sdk-for-net).

| Upgrade method (choose one)|Use these files|
| :------------- | :------------- |
| VSIX| proapp-sdk-templates.vsix *, proapp-sdk-utilities.vsix * | 
|MSI    |ArcGISProSDK.msi*, ArcGIS ProSDK.cab| 

*Double-click these files to upgrade to the newer version of ArcGIS Pro SDK for .NET.

####Upgrade using VSIX files (option 1)

1. Double-click proapp-sdk-templates.vsix.

2. The **VSIX Installer** dialog box for ArcGIS Pro SDK for .NET appears. If you're satisfied with the license agreement, click the **Install** button to complete the installation.

 ![VSIX-1.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/VSIX-1.png "ArcGIS Pro SDK for .NET install")  

3. Double-click proapp-sdk-utilities.vsix.

4. The **VSIX Installer** dialog box for ArcGIS Pro SDK for .NET (Utilities) appears. If you're satisfied with the license agreement, click the **Install** button to complete the installation. 

5. If Visual Studio was open, close and restart it to refresh its templates.

6. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio by checking the version of the packages on the **Extensions and Updates** dialog box in Visual Studio.  

![new-version-vsix.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-vsix.png "Upgrade VSIX Version")

####Upgrade using MSI files (option 2)

If you installed ArcGIS Pro SDK for .NET using the MSI installation mechanism, complete the following steps to upgrade to the newer version of ArcGIS Pro SDK for .NET:

1. Download ArcGIS Pro SDK for .NET from My Esri (http://my.esri.com).
2. Double-click ArcGISProSDK.msi.  
3. Follow the instructions displayed on the dialog box to complete the upgrade to the newer version of ArcGIS Pro SDK for .NET.  
4. If Visual Studio was open, close and restart it to refresh its templates.
5. Verify that the new ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio by checking the version of the package on the **Extensions and Updates** dialog box in Visual Studio.  

![new-version-msi.png](http://Esri.github.io/arcgis-pro-sdk/images/Installation-Instructions/new-version-msi.png "Upgrade MSI Version")

##Uninstall ArcGIS Pro SDK for .NET

###Uninstall VSIX from within Visual Studio
If you installed ArcGIS Pro SDK for .NET using the .vsix packages from MyEsri or from Visual Studio Gallery, you can uninstall it from within Visual Studio by following these steps:  

1. Start Visual Studio.  
2. On the **Tools** menu, choose **Extensions and Updates**.  
3. Expand the **Installed** folder on the left and choose **All**.   
4. Find the ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) packages and click the **Uninstall** button.  
 ![vsix-uninstall.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/vsix-uninstall.png "Uninstall ArcGIS Pro SDK")  

###Uninstall MSI from the Control Panel
If you installed ArcGIS Pro SDK for .NET using the ArcGISProSDK.msi file from MyEsri, you can uninstall it from the Windows Control Panel by following these steps:  
1. Open the Windows Control Panel.  
2. Access the **Programs and Features** pane from the Control Panel.  
3. Choose the ArcGIS Pro SDK for Microsoft .NET Framework entry and click **Uninstall\Change**. Follow the instructions to uninstall the program.  

 ![msi-control-panel.png](http://Esri.github.io/arcgis-pro-sdk/images/FAQ/msi-control-panel.png "Uninstall ArcGIS Pro SDK")  
 