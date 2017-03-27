```project
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/30/2016
ArcGIS Pro:    1.4
Visual Studio: 2013, 2015
```

This ProGuide explains the command line switches that can be used with ArcGISPro.exe. The command line switches can be used in any order or combination with the exception of project filename. If a project file name is specified, it must be last:

```c#
ArcGISPro.exe [/config:config_name] [/dumpcombineddaml] [/enablediagnostics] [project filename]

/config:config_name   Runs the named Managed Configuration on Pro startup (must be **first** argument)
/dumpcombineddaml     Consolidates the DAML from all extensions and add-ins into one representation of the UI   
/enablediagnostics    Launches ArcGIS Pro in diagnostic mode, which can be used from both managed and native code
project filename      Fullpath to an .aprx file to be opened by default

```

##### In this topic

* [Run the named Managed Configuration](#run-the-named-managed-configuration)
* [Enable dynamic mode event logging](#enable-dynamic-mode-event-logging)
* [View the DAML elements loaded at start-up](#view-the-daml-elements-loaded-at-startup)
* [Open a project at start-up](#open-a-project-at-startup)


***

### Run the named Managed Configuration

ArcGIS Pro supports a special type of Add-in called a 'Managed Configuration'. Managed configurations are installed to well known folders (same as add-ins) or to the default _ArcGIS\ArcGISPro\Configurations_ subfolder in the machine's `CommonDocuments` folder (usually the physical location `C:\Users\Public\Documents\ArcGIS\ArcGISPro\Configurations`). Only one configuration at a time can be loaded by Pro and which configuration to load is specified using the `/config:config_name` command line argument. 

The `/config:` switch must be the **first** argument on the command line or it will be ignored. The name of the configuration archive without the .proConfigX suffix should be specified as the `config_name` argument. `config_name` **is** case sensitive and it cannot contain spaces.

```
ArcGISPro.exe /config:ProConfiguration1
```

loads the configuration `ProConfiguration1.proConfigX` from either a well-known folder or the default configurations location at Pro startup.

### Enable dynamic mode event logging

ArcGIS Pro supports a diagnostic mode that can be used from both managed and native code. The mode is enabled through the following command line switch:

```
ArcGISPro.exe /enablediagnostics

```

The mode provides a single application-wide logging facility (file based) and a way to enable certain kinds of diagnostic facilities (such as the Task Monitor).
Each logged event is a string with a time stamp and a type: warning, error, or information.  The log format and usage is similar to the Windows Event log but is stored within an independent XML file. Event strings can contain carriage returns and will be formatted neatly within the XML log file accordingly (see example below).

Unlike the kind of strings that are commonly passed to ::OutputDebugString or TRACE, events written to the event log should be clear and unambiguous, since they are intended to aid external users and technical support in diagnosing issues. As with exception strings, diagnostic mode event strings are English only. Event authors should avoid writing very large numbers of events into the log, since this can detract from readability.

>WARNING: You should never log strings to the event log that might contain identifying information, passwords, or confidential information.

An empty log file is created each time the application is started. The log file is created within the user’s Documents folder under an ArcGIS\Diagnostics subfolder. The log file itself is called ArcGISProLog.xml. If the log ever exceeds 10 MB, older entries will be aged out of the log.

Example contents of a log:

```xml
<?xml version="1.0"?>
<EventLog ver="1">
  <Event time="Wed Oct 14 10:12:31 2015" type="Info">Application startup.</Event>
  <Event time="Wed Oct 14 10:12:38 2015" type="Error">
      An error was encountered when importing document “junk.mxd”.
      One or more layers were invalid.
  </Event>
</EventLog>
```

In managed code, events are created using the EventLog static class exposed from ArcGIS.Desktop.Framework. Note that calling EventLog::Write() does nothing if diagnostic mode hasn’t been enabled. Events will be flushed to disk at shutdown (even when an exception brings the app down); however, you have the option of writing them immediately if you want them to appear in the log file while the app is still running.

```c#
  public static class EventLog   <- class located in ArcGIS.Desktop.Framework
  {
    public enum EventType
    {
      Error,
      Warning,
      Information
    }

    public static bool IsEnabled
    public static void Write(EventType type, string entry, bool flush = false)
  }

```

Managed usage example:

```c#

EventLog.Write(EventLog.EventType.Warning, String.Format("Add-In {0} has been disabled due to an 
exception thrown during component initialization.", id));

```

### View the DAML elements loaded at startup

ArcGIS Pro consolidates the DAML read from all extensions and add-ins into a single representation of the UI. The consolidated DAML file is written to the user's temp folder and is then launched in Notepad.exe.

```
ArcGISPro.exe /dumpcombineddaml

```

### Open a project at startup

ArcGIS Pro project files (.aprx) can be opened via command line.

```
ArcGISPro.exe "C:\Documents\Project1.aprx"

```

Note: Custom arguments or switches must be placed before the project file name argument.