```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/23/2019
ArcGIS Pro:    2.3
Visual Studio: 2015, 2017
```


Click this link to view [TaskAssistant.daml](../blob/master/DAML/TaskAssistant.daml.xml).
<ul><li><a href="#controls">controls</a></li>
<ul>
<li><a href="#button">button</a></li>
<li><a href="#combobox">comboBox</a></li>
<li><a href="#checkbox">checkBox</a></li>
<li><a href="#customcontrol">customControl</a></li>
<li><a href="#dynamicmenu">dynamicMenu</a></li>
<li><a href="#editbox">editBox</a></li>
<li><a href="#labelcontrol">labelControl</a></li>
<li><a href="#spinner">spinner</a></li>
<li><a href="#tool">tool</a></li>
</ul>
<li><a href="#categories">categories</a></li>
<li><a href="#conditions">conditions</a></li>
<li><a href="#dockpanes">dockPanes</a></li>
<li><a href="#galleries">galleries</a></li>
<li><a href="#groups">groups</a></li>
<li><a href="#insertsheet">insertSheet</a></li>
<li><a href="#menus">menus</a></li>
<li><a href="#minitoolbars">miniToolbars</a></li>
<li><a href="#modules">modules</a></li>
<li><a href="#palettes">palettes</a></li>
<ul>
<li><a href="#buttonpalette">buttonPalette</a></li>
<li><a href="#toolpalette">toolPalette</a></li>
</ul>
<li><a href="#panes">panes</a></li>
<li><a href="#propertysheets">propertySheets</a></li>
<li><a href="#splitbuttons">splitButtons</a></li>
<li><a href="#subgroups">subgroups</a></li>
<li><a href="#tabgroups">tabGroups</a></li>
<li><a href="#tabs">tabs</a></li>
<li><a href="#toolbars">toolbars</a></li>
</ul>

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Editable
ID: esri_tasks_ContentsEditable

Name: Labelled
ID: esri_tasks_ContentsLabelled

Name: Selectable
ID: esri_tasks_ContentsSelectable

Name: Selected
ID: esri_tasks_ContentsSelected

Name: Snappable
ID: esri_tasks_ContentsSnappable

Name: Visible
ID: esri_tasks_ContentsVisible

Name: Copy
ID: esri_tasks_Copy

Name: Cut
ID: esri_tasks_Cut

Name: Delete
ID: esri_tasks_Delete

Name: Edit In Designer
ID: esri_tasks_Designer
Condition: esri_tasks_IsTaskFileLoadedCondition

Name: Edit In Designer
ID: esri_tasks_EditProjectTaskItem
Condition: esri_tasks_openProjectCondition

Name: Exit Designer
ID: esri_tasks_ExitDesigner
Condition: esri_tasks_openProjectCondition

Name: Import And Open
ID: esri_tasks_ImportOpenTaskFile
Condition: esri_tasks_openProjectCondition

Name: Import And Open Task
ID: esri_tasks_ImportTaskFile
Condition: esri_tasks_openProjectCondition

Name: Move to Next Step
ID: esri_tasks_MoveToNextStep

Name: Create Palette
ID: esri_tasks_NewPalette

Name: Step in Palette
ID: esri_tasks_NewPaletteStep

Name: New Task Item
ID: esri_tasks_NewProjectTaskItem
Condition: esri_tasks_openProjectCondition

Name: Step
ID: esri_tasks_NewStep

Name: Task
ID: esri_tasks_NewTask

Name: Task Group
ID: esri_tasks_NewTaskGroup

Name: Open
ID: esri_tasks_OpenItem

Name: Open
ID: esri_tasks_OpenProjectTaskItem
Condition: esri_tasks_openProjectCondition

Name: Paste
ID: esri_tasks_Paste

Name: Properties
ID: esri_tasks_ProjectTaskFileProperties
Condition: esri_tasks_openProjectCondition

Name: Properties
ID: esri_tasks_ProjectTaskItemProperties
Condition: esri_tasks_ExecuteOnlyCondition

Name: Delete
ID: esri_tasks_RemoveProjectTaskItem
Condition: esri_tasks_ExecuteOnlyCondition

Name: Rename
ID: esri_tasks_Rename

Name: Run Step
ID: esri_tasks_RunStep

Name: Task File
ID: esri_tasks_SaveAsTaskFile
Condition: esri_tasks_IsTaskFileLoadedExecuteOnlyCondition

Name: Save As...
ID: esri_tasks_SendProjectTaskItemToFile
Condition: esri_tasks_ExecuteOnlyCondition

Name: Email
ID: esri_tasks_SendProjectTaskItemToMail
Condition: esri_tasks_ExecuteOnlyCondition

Name: Tasks
ID: esri_tasks_ShowTasks

Name: Skip Step
ID: esri_tasks_SkipStep

Name: Check For Updates
ID: esri_tasks_UpdateProjectTaskItem
Condition: esri_tasks_disabledCondition

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_tasks_paneCleanupList

ID: esri_tasks_recordingCommandSkipList

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Task pane is in Design mode
ID: esri_tasks_DesignerEnabledCondition

Name: Disabled condition
ID: esri_tasks_disabledCondition

Name: Task pane is in Execute mode
ID: esri_tasks_ExecuteOnlyCondition

Name: Are there task items associated with the current project
ID: esri_tasks_HasProjectTasksCondition

Name: Is there a task item currently loaded
ID: esri_tasks_IsTaskFileLoadedCondition

Name: Is there a task item currently loaded (and not in Design mode)
ID: esri_tasks_IsTaskFileLoadedExecuteOnlyCondition

Name: Is there an open project
ID: esri_tasks_openProjectCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Tasks
ID: esri_taskassistant_TaskAssistantDockPane

Name: Task Designer
ID: esri_taskassistant_TaskDesignerDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>
<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No groups declared.</p>
<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: General
ID: esri_tasks_generalTaskFileProperties

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Task
ID: esri_task_insertMenu

Name: Task Options
ID: esri_taskassistant_BurgerMenu

Name: Options
ID: esri_taskassistant_ContextMenu

Name: Task Designer Options
ID: esri_taskassistant_DesignerBurgerMenu

Name: Contents
ID: esri_taskassistant_DesignerContentsContextMenu

Name: Designer Options
ID: esri_taskassistant_DesignerContextMenu

Name: Only make this
ID: esri_tasks_ContentsContextMenu

Name: New
ID: esri_tasks_NewContextMenu

Name: Export To File
ID: esri_tasks_ShareProjectItemContextMenu

Name: Tasks Container
ID: TaskAssistantFileContainerContextMenu

Name: Task File
ID: TaskAssistantFileItemContextMenu

Name: Task Item
ID: TaskAssistantProjectItemContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Tasks
ID: esri_taskassistant_TaskAssistantModule

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Task Item Properties
ID: esri_tasks_propertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabGroups declared.</p>
<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabs declared.</p>
<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [TaskAssistant.daml](../blob/master/DAML/TaskAssistant.daml.xml).
