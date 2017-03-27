## About Configurations
An ArcGIS Pro configuration is an advanced customization of the application. Configurations are similar to add-ins but offer more ways to extend the application, helping you design a version of ArcGIS Pro that reflects your organization’s brand and workflows. Some of the key things you can do with configurations include the following:
*	Make a custom splash screen and a custom start page
*	Change the application title and icon
*	Rearrange or remove infrequently-used controls; insert new controls
*	Inject logic during startup to check licensing or alter the user interface depending on user roles
*	Control which add-ins load
*	Filter commands (command notification and the option to disable them ).

A configuration can also expose new functionality like modules, buttons, and dock panes, exactly like an add-in.

```
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/16/2016  
ArcGIS Pro:    1.4  
Visual Studio: 2013, 2015
 ```

**In this topic**

* [Purpose](#purpose)
* [Structure](#structure)
* [Compilation](#compilation)
* [Runtime](#runtime)
* [Installation](#installation)
* [Declaring Configurations in DAML](#declaring-configurations-in-daml)
  * [Configuration Element](#configuration-element)
  * [Configuration Child Elements](#configuration-child-elements)
    * [ConfigurationManager Element](#configurationmanager-element)
    * [Addins Element](#addins-element)
      * [AddIns Child Elements](#addins-child-elements)
* [Configuration Manager Class](#configuration-manager-class)
  * [Configuration Callbacks and Application State](#configuration-callbacks-and-application-state)
      * [Callbacks During Pro Pre-initializing State](#callbacks-during-pro-pre-initializing-state)
        * [OnShowSplashScreen](#onshowsplashscreen)
        * [RuntimeDamlFile](#runtimedamlfile)
      * [Callbacks During Pro Initializing State](#callbacks-during-pro-initializing-state)
        * [OnApplicationInitializing](#onapplicationinitializing)
        * [OnCreateDaml](#oncreatedaml)
        * [ApplicationName](#applicationname)
        * [OnUpdateDatabase](#onupdatedatabase)
        * [Icon](#icon)
        * [OnValidateLicense](#onvalidatelicense)
        * [OnShowStartPage](#onshowstartpage)
      * [Callbacks During Pro Ready State](#callbacks-during-pro-ready-state)
        * [OnApplicationReady](#onapplicationready)
        * [OnShowAboutPage](#onshowaboutpage)
        * [OnCanExecuteCommand](#oncanexecutecommand)
        * [OnExecuteCommand](#onexecutecommand)

## Purpose

Managed Configurations are a higher-level of customization than an Add-in. Whereas the customizations of an Add-in are restricted to ArcGIS Pro UI enhancements primarily, configuration customizations can go much deeper. Configurations can provide organizational branding (with custom splash screen, startup page, about page content, application name, application icon). Configurations can provide Add-in overrides (they can raise the security level and add non-admin specified well-known folders). Configurations can provide more extensive customizations than Add-ins (runtime modifications to the DAML - perhaps based on logged on user role - and modifications to loaded Add-in UI customizations). 

Configurations are the extensibility pattern of choice to use to implement _solutions_ for ArcGIS Pro. Only one configuration (i.e. solution) can be run per session of ArcGIS Pro though multiple configurations can be installed to an individual machine. This is different from add-ins where multiple add-ins can be both installed **_and_** loaded per session.

## Structure

A configuration is based on the add-in model and can be considered a super add-in. Although their file extension (.proConfigX) differs from an add-in (.esriAddInX), their internal structure is identical. Both configurations and add-ins are composed of a number of parts including: 

 * A DAML (Desktop Architecture Markup Language) file that describes the configuration as well as its customizations
 * Compiled code (for the configuration and its associated module)
 * Images
 * Resources
 * Any 3rd party assemblies

To facilitate deployment, these files are bundled into a single zip archive (e.g. Acme.proConfigX).

## Compilation

The ArcGIS Pro SDK Managed Configuration project template generates a fully stubbed out configuration project including the DAML and class files. In addition, when Managed Configuration projects are built, they automatically generate the configuration archive file (eg ProConfiguration1.proConfigX) and install it to the default well-known folder (`C:\Users\Public\Documents\ArcGIS\ArcGISPro\Configurations`). For the most part, a configuration's DAML is authored by the same set of ArcGIS Pro SDK item templates used for Add-ins (for instance to add a button, map tool, dockpane, etc. to the configuration). However, if you do need to edit the DAML by hand, the associated schema file makes edits easy as it provides IntelliSense and on-the-fly validation.

![ManagedConfiguration](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/prj-template.png "Managed Configuration project template")

## Runtime

Configurations are singletons. Although any number of configurations can be installed on a single system, **only one configuration can ever be active**. A configuration is activated by specifying it on the ArcGISPro.exe command line with the /config:{Configuration_name} command-line option. For example:

```
C:\ArcGIS\bin\ArcGISPro.exe /config:Acme
```

will start ArcGISPro with the Acme.proConfigX configuration active. Typically, you create a desktop short-cut per configuration you wish to run. Each shortcut contains the relevant /config:{Configuration_name} argument to make launching the different configurations trivial; this also allows you to easily jump between different configurations and the default application simply by starting Pro with a different desktop shortcut.

## Installation

When a configuration .proConfigX file is double-clicked, the Esri supplied Configuration Installation Utility ("RegisterAddin.exe" which is also used for add-ins) validates the configuration and copies it to the configurations' well-known folder: `C:\Users\Public\Documents\ArcGIS\ArcGISPro\Configurations`. Users are given an opportunity to review the author, description, version, and digital signature information of the configuration before proceeding. If a configuration has the same name as an existing configuration installed to the same folder (default folder or well-known folder), the existing configuration will be overwritten.

![install-configx](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/install-configx.png "Configuration Installation Utility")

## Declaring Configurations in DAML

Configurations have an additional section in their DAML to declare key aspects of the configuration itself. The highlighted section in the DAML excerpt below shows the new section.

```xml
<ArcGIS defaultAssembly="ProConfiguration1.dll"
        defaultNamespace="ProConfiguration1"
        xmlns="http://schemas.esri.com/DADF/Registry"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://schemas.esri.com/DADF/Registry file:///C:/arcgis/bin/ArcGIS.Desktop.Framework.xsd">

  <AddInInfo ...>
    ...
  </AddInInfo>

  <Configuration blockCustomizeDialog="true" blockPerfMeter="true" checkForUpdatesAtStartup="false">
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns securityLevel="1">
      <AdditionalWellKnownFolder>\\NetworkShare\public\add-ins</AdditionalWellKnownFolder>
    </AddIns>
  </Configuration>

```

### Configuration Element

There can only be on Configuration element per DAML. The Configuration element has three optional attributes: _blockCustomizeDialog_, _blockPerfMeter_, and _checkForUpdatesAtStartup_

**blockCustomizeDialog**
Default value: false

When set to true, the blockCustomizeDialog attribute removes the “Customize the Ribbon” option from the ArcGIS Pro options property sheet. This blocks all user level customizations made from the ‘Customize the Ribbon’ page in the ‘Options’ property sheet. 

![customize-ribbon.png](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/customize-ribbon.png "Customize the ribbon options")

**blockPerfMeter**
Default value: false

When set to true, the blockPerfMeter attribute blocks users from being able to start the ArcGIS Monitor.

![ArcMon](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/arcmon.png "ArcGIS Monitor")

**CheckForUpdatesAtStartup**
Default value: true

When set to false, the checkForUpdatesAtStartup attribute prevents ArcGIS Pro from checking for updates when the application starts.

### Configuration Child Elements

#### ConfigurationManager Element
The ConfigurationManger element declares the ConfigurationManager class - the cornerstone of every configuration. This class provides several powerful extensibility points to help create your configuration. The extensibility points are implemented as callbacks which are overridden in your derived ConfigurationManager class.

```xml
  <Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
  </Configuration>
```

ConfigurationManager has a **required** attribute `className`. `className` must refer to the name of the class that implements the `ArcGIS.Desktop.Framework.Contracts.ConfigurationManager` contract. The API reference can be found [here](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10384.html).

#### Addins Element
The Addins element can be used to specify, or override, existing add-in security levels* and add additional admin well-known folders.

*Existing security levels can only be overriden with _higher_ security levels.

The Addins element has an optional `securityLevel` attribute that can be set with an integer value from 0 to 4 specifying the add-in security level. The default value is 0. The security levels can be set as follows:  

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Loads all add-ins regardless of whether or not they have digital signatures.</td></tr>
<tr><td>1</td><td>Only loads and uses add-ins that are digitally signed by a trusted certificate authority.</td></tr>
<tr><td>2</td><td>Only loads and uses add-ins that have been published by Esri.</td></tr>
<tr><td>3</td><td>Only loads add-ins from the administrator folders.</td></tr>
<tr><td>4*</td><td>Does not load or execute any add-ins in this application.*</td></tr>
</table>

*Any value of 4 or greater can be specified.

```xml
 <Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns securityLevel="1">
      <AdditionalWellKnownFolder>\\NetworkShare\public\add-ins</AdditionalWellKnownFolder>
    </AddIns>
  </Configuration>
```

Sets the add-in security level to 1 (only loads signed add-ins). `securityLevel` overrides the values of the `HKLM\Software\ESRI\ArcGISPro\Settings\BlockAddIns` and `HKCU\Software\ESRI\ArcGISPro\Settings\BlockAddIns` security levels **if** the security level on the AddIns `securityLevel` attribute is higher. Otherwise it is ignored.

#### AddIns Child Elements

**AdditionalWellKnownFolder**  
Default value: none

Provides the full path to a local folder or network share that will be treated as an admin add-in folder. Zero or more AdditionalWellKnownFolder child elements may be specified.

```xml

<Configuration>
    <ConfigurationManager className="ConfigurationManager1"/>
    <AddIns securityLevel="0">
      <AdditionalWellKnownFolder>\\AddInShare\Public\Add-Ins</AdditionalWellKnownFolder>
      <AdditionalWellKnownFolder>C:\Data\Common\Add-Ins</AdditionalWellKnownFolder>
   </AddIns>
</Configuration>

```

Sets the security level to 0 (effectively no security level: load all add-ins) and adds the folders `\\AddInShare\Public\Add-Ins` and `C:\Data\Common\Add-Ins` to the list of admin add-in folders.


## Configuration Manager Class

All configurations must implement the `ArcGIS.Desktop.Framework.Contracts.ConfigurationManager` class. This class must be referred to in the `<ConfigurationManager className="..."/>` daml element.

**All** the callbacks in the ConfigurationManager are optional. Override only those ones for which you want to override _that_ aspect of the ArcGIS Pro application.

```c#
// Summary: The ConfigurationManager contract
public class ConfigurationManager {
        //
        // Summary:
        //     The new application name for the configuration.
        protected internal virtual string ApplicationName { get; }
        //
        // Summary:
        //     The new application icon for the configuration.
        protected internal virtual ImageSource Icon { get; }
        //
        // Summary:
        //     Opportunity for the configuration to provide DAML file at run-time.
        //
        // Returns:
        //     The path to a DAML file to process.
        protected internal virtual string RuntimeDamlFile { get; }
        //
        // Summary:
        //     Called when the application is initializing. It is safe to communicate with Portal
        //     at this time. The DAML records have not been processed at this point.
        //
        // Parameters:
        //   cancelEventArgs:
        //     Returning false signals a problem has occurred and the application should shut
        //     down.
        protected internal virtual void OnApplicationInitializing(CancelEventArgs cancelEventArgs);
        //
        // Summary:
        //     Called when the appliation has fully initialized.
        protected internal virtual void OnApplicationReady();
        //
        // Summary:
        //     Gives a configuration the ability to disable commands.
        //
        // Parameters:
        //   cmdID:
        //     The DAML ID of the command about to execute.
        //
        //   moduleID:
        //     The command's parent module DAML ID.
        protected internal virtual bool OnCanExecuteCommand(string cmdID, string moduleID);
        //
        // Summary:
        //     Opportunity for the configuration to provide DAML at run-time.
        //
        // Returns:
        //     The DAML to process in the form on an XML string.
        protected internal virtual string OnCreateDaml();
        //
        // Summary:
        //     Allows a configuration to reject a command's execution.
        //
        // Parameters:
        //   cmdID:
        //     The DAML ID of the executing command.
        //
        //   moduleID:
        //     The command's parent module DAML ID.
        protected internal virtual bool OnExecuteCommand(string cmdID, string moduleID);
        //
        // Summary:
        //     Allows the configuration to inject some custom user interface into the about
        //     page.
        //
        // Returns:
        //     The element to add to the about page.
        protected internal virtual FrameworkElement OnShowAboutPage();
        //
        // Summary:
        //     The custom splash screen for the configuration.
        //
        // Returns:
        //     The custom window to show during startup.
        protected internal virtual Window OnShowSplashScreen();
        //
        // Summary:
        //     The custom start page (landing page) to show once the appliation starts.
        //
        // Returns:
        //     The user control to show.
        protected internal virtual FrameworkElement OnShowStartPage();
        //
        // Summary:
        //     The last chance for the configuration to manipulate the DAML before it is processed.
        //
        // Parameters:
        //   database:
        //     The entire merged DAML database.
        //
        // Remarks:
        //     A configuration may find it necessary to edit the raw database to achieve a desired
        //     look. For example, a configuration may want to delete all the tabs in the system
        //     except for its own.
        //     This is the raw DAML database in XML form, edit with extreme caution.
        protected internal virtual void OnUpdateDatabase(XDocument database);
        //
        // Summary:
        //     Gives the configuration the chance to perform its own license checking. Returning
        //     false signals a licensing problem has occurred and the application should shut
        //     down.
        protected internal virtual bool OnValidateLicense();
    }
```

### Configuration Callbacks and Application State

Configurations are instantiated very early on in the startup sequence of Pro. In fact, the active configuration will be loaded before any other module (Core or otherwise) is loaded in Pro. Particular of the configuration callbacks are executed before the host WPF application has been constructed and the underlying window and background threads of ArcGIS Pro have been started. This means that configurations impose rigid constraints on developers when executing code in callbacks during the Pro startup sequence relevant to the underlying application state. Failure to follow these constraints will crash the Pro application. Correct handling of the callbacks is described in the following sections.

Configuration callbacks fall into three categories relevant to the ArcGIS Pro application state. They are listed in the **exact** order in which they are called. With the exception of `OnShowAboutPage`, `OnCanExecuteCommand`, and `OnExecuteCommand`, ConfigurationManager callbacks are called **only once**. Override only those callbacks relevant to the characteristic of Pro you wish to modify:

 1. Callbacks during Pro Pre-initializing state
    * OnShowSplashScreen
    * RuntimeDamlFile
 1. Callbacks during Pro Initializing state
    *  OnApplicationInitializing
    *  OnCreateDaml
    *  ApplicationName
    *  OnUpdateDatabase
    *  Icon
    *  OnValidateLicense
    *  OnShowStartPage  
      --- the application window becomes visible ---
 1. Callbacks during Pro Ready state (not ordered means it occurs in response to a UI event)
    * OnApplicationReady
    * OnShowAboutPage (not ordered)
    * OnCanExecuteCommand (not ordered)
    * OnExecuteCommand (not ordered)

*The transition between the application states is demarcated by two callbacks: `OnApplicationInitializing` and `OnApplicationReady`. `OnApplicationInitializing` is called at the conclusion of ArcGIS Pro's pre-initialization. It marks the transition to the Initializing state. `OnApplicationReady` is called at the conclusion of the Initializing state and marks the transition of Pro to the Ready state.

#### Callbacks During Pro Pre-initializing State

**Application State**  
During pre-initializating no modules are loaded. The WPF application window has not been constructed. There is no ArcGIS Pro background thread (i.e. calling `QueuedTask.Run` will **fail** and crash the app). You cannot subscribe to any ArcGIS Pro events.

During Pre-initializing, you must not:
 * Call **any** ArcGIS Pro public API method to include `QueuedTask.Run`.
 * Access any ArcGIS Pro resource (style, brush, color, icon, image)
 * Subscribe to any ArcGIS Pro events (this includes in your ConfigurationManager constructor)
 * Make **any** WPF call that depends on a UI thread (eg `Dispatcher.Invoke`). There is no main thread in pre-initialization.
 * Show any custom UI (eg Message Boxes)*

Failure to follow these constraints will crash the application.

*The splash screen is safe to show. Do [[not]] reference ESRI resources in your splash screen.

##### OnShowSplashScreen
Override this function to display a custom splash screen on startup. The splash screen is a borderless window that is shown during Pro pre-initialization. The ArcGIS Pro SDK Configuration template adds a splash screen window to your Configuration that can be customized. If a null Window is returned Pro’s default splash screen is displayed.

![custom-splash](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/custom-splash.png "Custom splash screen")

##### RuntimeDamlFile 
Override this function if you want your configuration’s DAML to come from a different XML file (than the default Config.daml). DAML returned from `RunTimeDamlFile` superseeds any DAML read from the default Config.daml (i.e. it is a replace and not an add or "combine". Note: the Configuration DAML element itself cannot be changed after the fact). This function is called before `OnApplicationInitializing` so if you want to supply different DAML (to the default DAML in Config.daml) based on logic that requires you accessing the ArcGIS Pro API (eg to connect to a portal) use `OnCreateDAML` instead.

#### Callbacks During Pro Initializing State

**Application State**  
The application Pre-initializing state ends and the Initializing state begins with the `OnApplicationInitializing` callback. At the initiation of the Initializing state, the `ArcGIS.Desktop.Core` module has been loaded. At the conclusion of the Initializing state, and immediately preceding the `OnShowStartPage` callback, the WPF application window is created and the ArcGIS Pro main background thread is started. Also, immediately prior to `OnShowStartPage`, the ESRI resources (styles, brushes, colors, images, etc) are loaded for the appropriate theme (Light or Dark theme). Do [[not]] subscribe to any ArcGIS Pro events in ConfigurationManager callbacks during the Initializing state.

 During Initializing, you must not:
 * Call **any** ArcGIS Pro public API method **not in** `ArcGIS.Desktop.Core` to include `QueuedTask.Run`.
 * Do not attempt to access any plugins, panes, dockpanes, or any UI element, or other modules. ArcGIS.Desktop.Framework is still initializing.
 * Subscribe to any ArcGIS Pro events*
 * Access any ArcGIS Pro resource (style, brush, color, icon, image)*
 * Make **any** WPF call that depends on a UI thread (eg `Dispatcher.Invoke`).
 * Show any custom UI*

Failure to follow these constraints will crash the application.

*See [Subscribing to Application Events](#subscribing-to-application-events) for how to subscribe to Pro events in a configuration prior to application Ready.<br/>
*The startup page [[is]] safe to show. You [[can]] reference ESRI resources in your startup page. 

During application Initializating, Configurations should primarily restrict themselves to using the `ArcGISPortalManager` `ArcGISPortal`, and `EsriHttpClient` classes in ArcGIS.Desktop.Core only. Even though it is, technically, safe to access other ArcGIS.Desktop.Core API classes and methods most of these classes will be null (eg `Project.Current`) as there is no current project loaded. It is also safe to reference ArcGIS Pro resources such as styles, brushes, colors, images, etc. in your startup page UI but **not** before.

In general, no custom UI should be shown during Pro startup as it can hang the app. There are some exceptions, for example: you require a login be made to a resource (database, website, etc) and failure to login correctly requires your custom configuration logic to terminate the app (Similarly, the underlying Pro licensing and portal classes can trigger an OAuth popup during startup when authentication is required). You can show your UI during Initializing as long as it does not use Pro resources in the xaml.

##### Subscribing to Application Events

Do [[not]] attempt to subscribe to any ArcGIS Pro events in any of the ConfigurationManager callbacks or constructor prior to application Ready. If you need to subscribe to early events like `ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent` and `ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent` subscribe to them in your configuration module class in its overriden `Initialize` method and set `autoLoad="true"` in the DAML.

```c#
internal class Module1 : Module {

   protected override bool Initialize() {
     
     //Immediately preceeds OnApplicationReady callback
      ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent.Subscribe((a) => {
         Debug.WriteLine("ApplicationReadyEvent");
      });

     //Immediately follows OnApplicationReady callback
      ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent.Subscribe((a) => {
         Debug.WriteLine("ApplicationStartupEvent");
      });
      return true;
   }
```

and in the Config.daml:

```xml
  <modules>
    <insertModule id="..." className="Module1" autoLoad="true" ...>
```

##### OnApplicationInitializing
This function is the first opportunity the ConfigurationManager has to call into a few parts of the application the most important of which is the ArcGIS.Desktop.Core API for Online and Portal communication. This function is also passed a `CancelEventArgs` and if its Cancel property is set to true the application will immediately shutdown. Avoid showing any UI that uses ArcGIS Pro resources in this callback as these resources have not loaded yet (but are loaded by the time the startup page is requested). Use this function to execute code to determine who is logged on and their privileges if you need to execute, for example, custom logic to define a role based user interface.

##### OnCreateDaml
Override this function to provide DAML in the form of an XML string at run-time. For example, if you’ve determined previously in `OnApplicationInitializing` that the current user has the role of Editor versus Manager (eg via a query to portal or online), use this function to supply the appropriate DAML as each role supported by your configuration may have different workflow/UI requirements. DAML provided via OnCreateDaml will superseed any DAML previously read from the Configuration (with the exception of the Configuration DAML element itself - that cannot be changed after the fact).

##### ApplicationName
Override this property to specify the name in the application title bar.

##### OnUpdateDatabase
During startup, all of the DAML files from Pro (bin\Extensions), detected add-ins, and the configuration, are merged into one DAML database (XML). Override this function if you need to modify the final merged database before it is processed to define the Pro UI. As an example, the following code snippet shows an implementation of `OnUpdateDatabase` that deletes all of the tabs from the Pro Ribbon except the ones the configuration has declared in its own DAML.

```c#
protected override void OnUpdateDatabase(XDocument database) {

   var nsp = database.Root.Name.Namespace;
   // select all elements that are tabs
   var tabElements = from seg in database.Root.Descendants(nsp + "tab") select seg;
   // collect all elements that need to be removed
   var elements = new HashSet<XElement>();
   foreach (var tabElement in tabElements)
   {
       // skip root and backstage elements
       if (tabElement.Parent == null
           || tabElement.Parent.Name.LocalName.StartsWith("backstage"))
           continue;
       var id = tabElement.Attribute("id");
       if (id == null || id.Value.StartsWith("MyConfiguration")) continue;//Skip our tabs - "MyConfiguration"
       elements.Add(tabElement);
   }
   // remove the elements
   foreach (var element in elements)
   {
       element.Remove();
   }
}
```

Refer to [ProGuide Configurations Manager](ProGuide-Configurations-Manager) for a more in-depth example.

##### Icon
Override this property to customize the application icon in the application title bar

```cs
protected override ImageSource Icon
{
    get
    {
        return new BitmapImage(
             new Uri(
               @"pack://application:,,,/MyConfiguration;component/Images/favicon.ico"));
    }
}
```

##### OnValidateLicense
This callback gives the configuration a chance to perform its own license checking at start-up. Return false to signal a licensing problem has occurred. Returning false will terminate the application startup and the application will shut down.

##### OnShowStartPage
The custom startup page (landing page) to show once the application starts. If a null FrameworkElement is returned Pro’s default startup page is displayed. Typically, a custom user control is returned. The startup page can safely reference ArcGIS Pro resources in its xaml.

Refer to [ProGuide Configurations Manager](ProGuide-Configurations-Manager) for an example.

Pro continues its initializing as, or "while", the startup page you returned is being shown. ConfigurationManager will receive the `OnApplicationReady` callback immediately after its startup page is requested. By the time the startup page UI is shown and the user can interact with it (to open a project or create a new project), the application **will be in the Ready state**. 

#### Callbacks During Pro Ready State

**Application State**  
When the application is completely initialized and the startup page (whether custom or default) is shown, the application is said to be _ready_. The ready state begins with the `OnApplicationReady` callback. Once the application is ready, it is safe to call **any class or method in the API**. However, just because it is safe to call them does not mean, necessarily, that many properties or classes will not be null. For example, if a project has not been opened yet the `Project.Current` and `MapView.Active` properties will be null even though they can now be safely accessed.

During Ready state there are **no restrictions** (be sure to check for null classes and properties as needed). 

 * ArcGIS.Desktop.Framework is loaded
 * ArcGIS Pro resources are loaded (style, brush, color, icon, images, etc.)
 * The ArcGIS Pro background thread (MCT) has been started. QueuedTask.Run can be safely called
 * Any ArcGIS Pro event can be subscribed to.
 * The startup page is shown
 * The application is awaiting user input.

Note: Your startup page view model can safely access all aspects of the ArcGIS Pro API as it will be invoked after `OnApplicationReady` even though its startup page was shown during Initializing.

##### OnApplicationReady
Called after the application has fully initialized. This is called right after the `ArcGIS.Desktop.Framework.Events.ApplicationReadyEvent` and right before the `ArcGIS.Desktop.Framework.Events.ApplicationStartupEvent` are published. Both events represent, for all intents and purposes, the same thing as `OnApplicationReady`. At this point it is safe to access the entire system. The fact that certain classes and properties may be null, as mentioned, not withstanding.

##### OnShowAboutPage
Return a user control that will inject branding information about your configuration into the application’s About page. Your callback is invoked each time the Pro about page tab is accessed. The ArcGIS Pro SDK Managed Configuration template adds a user control to your Configuration that can be customized to provide your about page information.

![about-page](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_ConfigMgr/about-page.png "About Page")

Refer to [ProGuide Configurations Manager](ProGuide-Configurations-Manager) for an example.

##### OnCanExecuteCommand
`OnCanExecuteCommand` and `OnExecuteCommand` callbacks act as a command filter. Command filters can be implemented in add-ins* and configurations to prevent execution of relevant commands. For example, you can disable a single Editing command or disable all commands declared in the Layout module via a command filter. The `OnCanExecuteCommand` callback is passed the DAML ID of the command and its parent module each time the user "mouses over" an underlying command button on the Ribbon. `OnCanExecuteCommand` should return false to disable the command. A false value will override the underlying enabled state of the command. Returning true is the default return value and does **not** modify the underlying enable/disable state of the command. Therefore if the command was enabled, it remains enabled. If the command was disabled then it remains disabled.

*Add-ins cannot implement the `OnCanExecuteCommand` callback only `OnExecuteCommand`.

##### OnExecuteCommand
This callback is passed the DAML ID of the command and its parent module prior to each OnClick event. Return false to prevent execution of the command (OnClick is not executed). Return true to allow execution to proceed.


