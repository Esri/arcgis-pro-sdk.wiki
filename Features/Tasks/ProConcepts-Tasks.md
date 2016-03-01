The ArcGIS.Desktop.TaskAssistant namespace provides access to the classes and members that offer the ability to access, open, close or export task items.

ArcGIS.Desktop.TaskAssistant.dll


```
Language:      C# and Visual Basic
Subject:       Tasks
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          02/22/2016
ArcGIS Pro:    1.2
Visual Studio: 2013, 2015
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Task items](#task-items)
 * [.esriTasks files](#esritasks-files)



## Task items
A project can contain multiple task items, and each item defines a collection of tasks.  A task is a set of preconfigured steps that represents a workflow or business process. A task can be used to implement a best-practice workflow, improve the efficiency of a workflow, or create a series of interactive tutorial steps.

You retrieve the task items in a project using the `Project.Current.GetItems` method:

```c#
IEnumerable<TaskProjectItem> tasks = Project.Current.GetItems<TaskProjectItem>();
```

A `TaskProjectItem` has all the methods and properties inherited from its parent `ArcGIS.Desktop.Core.ProjectItem`. It also has two additional properties, `TaskGuid` and `IsOpen`. The TaskGuid property returns the unique GUID of the task item and is passed as the parameter to the OpenTaskItemAsync, CloseTaskAsync, and ExportTaskAsync methods. `IsOpen` is used to determine the task item currently open in the Tasks pane.


## .esriTasks files
A task item is shared by exporting the task item to an .esriTasks file. An .esriTasks file can be imported and opened in a different project. Use the static ExportTaskAsync method to export a task item.

```c#
// Get the first project task item
var taskItem = Project.Current.GetItems<TaskProjectItem>().FirstOrDefault();
// If there isn't a project task item, return
if (taskItem == null)
  return;

try
{
  // Export the task item to the c:\Temp folder
  string fileName = await TaskAssistantModule.ExportTaskAsync(taskItem.TaskGuid, @"c:\temp");
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show("Task saved to " + fileName);
}
catch (ExportTaskException e)
{
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show("Error saving task " + e.Message);
}
```

