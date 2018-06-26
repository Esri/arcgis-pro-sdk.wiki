The ArcGIS.Desktop.TaskAssistant namespace provides access to the classes and members that offer the ability to access, open, close or export task items.

ArcGIS.Desktop.TaskAssistant.dll


```
Language:      C# and Visual Basic
Subject:       Tasks
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/7/2018
ArcGIS Pro:    2.2
Visual Studio: 2015, 2017
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Task items](#task-items)
 * [.esriTasks files](#esritasks-files)
 * [Task item information](#task-item-information)
 * [Task events](#task-events)



## Task items
A project can contain multiple task items, and each item defines a collection of tasks.  A task is a set of preconfigured steps that represents a workflow or business process. A task can be used to implement a best-practice workflow, improve the efficiency of a workflow, or create a series of interactive tutorial steps.

You retrieve the task items in a project using the `Project.Current.GetItems` method:

```c#
IEnumerable<TaskProjectItem> taskItemss = Project.Current.GetItems<TaskProjectItem>();
```

A `TaskProjectItem` has all the methods and properties inherited from its parent `ArcGIS.Desktop.Core.Item`. It also has two additional properties, `TaskItemGuid` and `IsOpen`. The TaskItemGuid property returns the unique GUID of the task item and is passed as the parameter to the OpenTaskItemAsync, CloseTaskAsync, and ExportTaskAsync methods. `IsOpen` is used to determine the task item currently open in the Tasks pane.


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
  string fileName = await TaskAssistantModule.ExportTaskAsync(taskItem.TaskItemGuid, @"c:\temp");
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show("Task saved to " + fileName);
}
catch (ExportTaskException e)
{
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show("Error saving task " + e.Message);
}
```

## Task item information
Retrieve information from a task item using the `GetTaskItemInfo` method available off the `TaskProjectItem` object. You can obtain the Name, Description and Guid of the task item along with information about the tasks within the task item.  This can be useful if you wish to open a specific task within a task item.

You can obtain the same information from an .esriTasks file using the static `GetTaskItemInfoAsync` method. 

```c#
// find the first task item in the project
var taskItem = Project.Current.GetItems<TaskProjectItem>().FirstOrDefault();
// if there isn't a project task item, return
if (taskItem == null)
  return;

try
{
  // get the information
  TaskItemInfo taskItemInfo = taskItem.GetTaskItemInfo();

  // properties taskItemInfo.Name, taskItemInfo.Description, taskItemInfo.Guid are available

  // find the first task
  TaskInfo taskInfo = taskItemInfo.GetTasks().FirstOrDefault();

  Guid guid = Guid.Empty;
  if (taskInfo != null)
  {
    // if a task exists, open it
    guid = await TaskAssistantModule.OpenTaskItemAsync(taskItemInfo.Guid, taskInfo.Guid);
  }
  else
  {
    // else just open the task item
    guid = await TaskAssistantModule.OpenTaskItemAsync(taskItemInfo.Guid);
  }

  // TODO - retain the guid returned for use with CloseTaskAsync

}
catch (OpenTaskException e)
{
  // exception thrown if task file doesn't exist or has incorrect format
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(e.Message, "Task Item Information");
}
catch (TaskFileVersionException e)
{
  // exception thrown if task file does not support returning task information
  ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(e.Message, "Task Item Information");
}        
```

## Task events
Tasks supports two events; `TaskStartedEvent` and `TaskEndedEvent`.  The TaskStartedEvent is raised when execution of a task commences; the TaskEndedEvent is raised when execution of a task is completed or cancelled.  

```
public void MainMethodCode()
{
  TaskStartedEvent.Subscribe(OnTaskStarted);
  TaskEndedEvent.Subscribe(OnTaskCompletedOrCancelled);
}

private void OnTaskStarted(TaskStartedEventArgs args)
{
   // do something

   // TaskStartedEventArgs contains information regarding the task 
   // item and task that was commenced including the UserID who 
   // executed the task and start time.

}

private void OnTaskCompletedOrCancelled(TaskEndedEventArgs args)
{
   // do something

   // TaskEndedEventArgs contains information regarding the task 
   // item and task that was ended including whether the task was 
   // completed or cancelled, the UserID who executed the task, 
   // start time, end time, duration. 

}
```