```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/25/2018
ArcGIS Pro:    2.2
Visual Studio: 2015, 2017
```


Click this link to view [ADWorkflow.daml](../blob/master/DAML/ADWorkflow.daml.xml).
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

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Workflow Manager
ID: esri_workflow_addTaskFileContextMenuButton
Condition: esri_workflow_canAddTaskFileCondition

Name: Current User
ID: esri_workflow_assignToCurrentUser
Condition: esri_workflow_assignJobToSelfCondition

Name: Bring Online
ID: esri_workflow_bringJobOnlineButton

Name: Bring Online
ID: esri_workflow_bringJobsOnlineButton
Condition: esri_workflow_onlineCondition

Name: Fit To Window
ID: esri_workflow_canvas_fitToWindowButton
Condition: esri_workflow_inWorkflowTabCondition

Name: Pan
ID: esri_workflow_canvas_panButton
Condition: esri_workflow_inWorkflowTabCondition

Name: Zoom in
ID: esri_workflow_canvas_zoomInButton
Condition: esri_workflow_inWorkflowTabCondition

Name: Zoom out
ID: esri_workflow_canvas_zoomOutButton
Condition: esri_workflow_inWorkflowTabCondition

Name: Zoom to Current Step
ID: esri_workflow_canvas_zoomToCurStepButton
Condition: esri_workflow_inWorkflowTabCondition

Name: Clear LOI
ID: esri_workflow_clearAOI

Name: Clone Job
ID: esri_workflow_cloneJobButton

Name: Close
ID: esri_workflow_closeJobButton
Condition: esri_workflow_CloseJobEnabledCondition

Name: New Attachment...
ID: esri_workflow_createAttachment

Name: Add to Favorites
ID: esri_workflow_createJobContextMenuFavorite

Name: Remove from Favorites
ID: esri_workflow_createJobContextMenuUnfavorite

Name: Advanced...
ID: esri_workflow_createJobsGP

Name: Close
ID: esri_workflow_defineAOIClose

Name: Save and Close
ID: esri_workflow_defineAOISaveAndClose

Name: Delete Jobs
ID: esri_workflow_deleteJobsButton
Condition: esri_workflow_DeleteJobsEnabledCondition

Name: Delete Map
ID: esri_workflow_deleteMapsButton
Condition: esri_workflow_workflowDeleteMXDUserPrivilegeCondition

Name: Delete Version
ID: esri_workflow_deleteVersionsButton
Condition: esri_workflow_DeleteVersionEnabledCondition

Name: Execute Step
ID: esri_workflow_executionExecute

Name: Mark Step Complete
ID: esri_workflow_executionMarkAsComplete

Name: Export to CSV
ID: esri_workflow_exportCSVButton
Condition: esri_workflow_ExportCSVEnabledCondition

Name: Export Job
ID: esri_workflow_exportJobButton
Condition: esri_workflow_unimplementedCondition

Name: Map
ID: esri_workflow_exportMap
Condition: esri_workflow_ExportMapCondition

Name: Export Query
ID: esri_workflow_exportQueryResultsButton
Condition: esri_workflow_unimplementedCondition

Name: Export Report
ID: esri_workflow_exportReportButton
Condition: esri_workflow_unimplementedCondition

Name: Dependent On
ID: esri_workflow_jobDependentOnRelationshipButton
Condition: esri_workflow_unimplementedCondition

Name: Dependent To
ID: esri_workflow_jobDependentToRelationshipButton
Condition: esri_workflow_unimplementedCondition

Name: Parent Child Relationship
ID: esri_workflow_jobParentChildRelationshipButton
Condition: esri_workflow_unimplementedCondition

Name: Refresh
ID: esri_workflow_jobRefresh

Name: Manage Attachments
ID: esri_workflow_manageAttachments

Name: Job Properties
ID: esri_workflow_openJobPropertiesDockPaneButton
Condition: esri_workflow_workflowPane

Name: Workflow Pane
ID: esri_workflow_openWorkerDockPaneButton
Condition: esri_workflow_workflowConnectionExistsState

Name: Subscribe
ID: esri_workflow_subscribeToNotificationsButton
Condition: esri_workflow_unimplementedCondition

Name: Take Offline
ID: esri_workflow_takeJobOfflineButton

Name: Take Offline
ID: esri_workflow_takeJobsOfflineButton
Condition: esri_workflow_onlineCondition

Name: Add Workflow Connection
ID: esri_workflow_workflowConnectionButton
Condition: esri_workflow_canAddWorkflowConnectionCondition

Name: Update Users and Groups
ID: esri_workflow_workflowConnectionContextMenuAddUserToGroupButton
Condition: esri_workflow_workflowConnectionOnlineAndAdminUserCondition

Name: Add Workflow Connection
ID: esri_workflow_workflowConnectionContextMenuButton
Condition: esri_workflow_canAddWorkflowConnectionCondition

Name: Update Data Workspace Login
ID: esri_workflow_workflowConnectionContextMenuDataWorkspaceLoginButton
Condition: esri_workflow_workflowIndividualDataWorkspaceCondition

Name: Open Workflow Connection
ID: esri_workflow_workflowConnectionContextMenuOpenButton

Name: Remove
ID: esri_workflow_workflowConnectionContextMenuRemoveButton
Condition: esri_worklflow_jobNotExecutingCondition

Name: Add Workflow Server Connection
ID: esri_workflow_workflowConnectionOnlineButton
Condition: esri_workflow_canAddOnlineWorkflowConnectionCondition

Name: Mark Step Complete
ID: esri_workflow_workflowDiagramContextMenuCheckButton

Name: Open Step Help
ID: esri_workflow_workflowDiagramContextMenuOpenStepHelp

Name: Execute Step
ID: esri_workflow_workflowDiagramContextMenuRunButton

Name: Set as Current Step
ID: esri_workflow_workflowDiagramContextMenuSetCurrentButton

Name: Workflow View
ID: esri_workflow_workflowView
Condition: esri_workflow_isNotServerConnection

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Buffer Units
ID: esri_workflow_bufferUnitsComboBox
Condition: esri_workflow_defineAOIBufferState

```

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Buffer Points/Lines
ID: esri_workflow_bufferCheckBox

Name: Merge Features
ID: esri_workflow_mergeCheckBox

```

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Buffer Distance
ID: esri_workflow_bufferDistanceEditBox
Condition: esri_workflow_defineAOIBufferState

```

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_workflow_userConfigurationViews

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: The user can assign the job to themself
ID: esri_workflow_assignJobToSelfCondition

Name: A Workflow Connection can be opened
ID: esri_workflow_canAddOnlineWorkflowConnectionCondition

Name: A Task item can be added to the Workflow Repository
ID: esri_workflow_canAddTaskFileCondition

Name: A Workflow Connection can be added
ID: esri_workflow_canAddWorkflowConnectionCondition

ID: esri_workflow_CloseJobEnabledCondition

Name: A Workflow user is buffering points/lines while defining an LOI
ID: esri_workflow_defineAOIBufferCondition

Name: A Workflow user is defining an LOI
ID: esri_workflow_defineAOICondition

Name: A Worflow job can be deleted
ID: esri_workflow_DeleteJobsEnabledCondition

Name: A Worflow job version can be deleted
ID: esri_workflow_DeleteVersionEnabledCondition

ID: esri_workflow_ExportCSVEnabledCondition

Name: Map not open by step
ID: esri_workflow_ExportMapCondition

Name: The user can use workflow diagram navigation tool
ID: esri_workflow_inWorkflowTabCondition

Name: Pro is connected to server
ID: esri_workflow_isNotServerConnection

Name: In a map pane
ID: esri_workflow_mapPaneCondition

Name: Connected to an online workflow repository
ID: esri_workflow_onlineCondition

Name: Connected to an online workflow repository and user can take jobs offline
ID: esri_workflow_takeOfflineCondition

Name: Unimplemented functionality that should always be disabled
ID: esri_workflow_unimplementedCondition

Name: A Workflow user can update job properties
ID: esri_workflow_updateJobPropertiesCondition

Name: User has administrator privileges
ID: esri_workflow_workflowAdministratorUserPrivilegeCondition

Name: A Worflow job can be assigned
ID: esri_workflow_workflowAssignAnyJobUserPrivilegeCondition

Name: A Worflow user can subscribe to notifications
ID: esri_workflow_workflowCanSubscribeToNotificationsUserPrivilegeCondition

Name: A Worflow job can be closed
ID: esri_workflow_workflowCloseJobUserPrivilegeCondition

Name: A Workflow Connection exists
ID: esri_workflow_workflowConnectionExistsState

Name: A Workflow Connection is online and the user is an administrator
ID: esri_workflow_workflowConnectionOnlineAndAdminUserCondition

Name: A Worflow job can be created
ID: esri_workflow_workflowCreateJobUserPrivilegeCondition

Name: A Worflow job map can be deleted
ID: esri_workflow_workflowDeleteMXDUserPrivilegeCondition

Name: A Worflow job can be exported
ID: esri_workflow_workflowExportJobsUserPrivilegeCondition

Name: Configuration has an individual data workspace
ID: esri_workflow_workflowIndividualDataWorkspaceCondition

Name: A Workflow user can update the LOI
ID: esri_workflow_workflowManageAOICondition

Name: A job is executing
ID: esri_worklflow_jobNotExecutingCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Job Attachments
ID: esri_workflow_attachmentsDockPane
Condition: esri_workflow_jobView

Name: Job Properties
ID: esri_workflow_jobPropertiesDockPane
Condition: esri_workflow_workflowPane

Name: Update Users and Groups
ID: esri_workflow_userConfigurationDockPane
Condition: esri_workflow_workflowConnectionOnlineAndAdminUserCondition

Name: Workflow
ID: esri_workflow_workerDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: New Job
ID: esri_workflow_createJobGallery
Condition: esri_workflow_workflowCreateJobUserPrivilegeCondition

Name: Attachments
ID: esri_workflow_jobModifyAttachments

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Actions
ID: esri_workflow_actionsGroup

Name: Selection
ID: esri_workflow_aoiSelectionGroup

Name: Create Jobs
ID: esri_workflow_createJobGroup

Name: Close
ID: esri_workflow_defineAOICloseGroup

Name: Draw LOI
ID: esri_workflow_defineAOIDrawGroup

Name: Define Job Location
ID: esri_workflow_defineJobLocation

Name: Windows
ID: esri_workflow_dockWindows

Name: Export
ID: esri_workflow_exportGroup

Name: Selection
ID: esri_workflow_job_selectionGroup

Name: Assign
ID: esri_workflow_jobAssignGroup

Name: Job
ID: esri_workflow_jobGroup

Name: Manage
ID: esri_workflow_jobManageGroup

Name: Workflow
ID: esri_workflow_jobWorkflowExecutionGroup

Name: View
ID: esri_workflow_jobWorkflowViewGroup

Name: Navigate
ID: esri_workflow_navigateGroup

Name: Offline
ID: esri_workflow_offlineGroup

Name: Selection
ID: esri_workflow_selectionGroup

Name: DB Connection
ID: esri_workflow_workflowDBConnectionGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No insertSheet declared.</p>
<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: CreateJob
ID: esri_workflow_createJobContextMenu

Name: CreateJobFavorite
ID: esri_workflow_createJobFavContextMenu

Name: Export
ID: esri_workflow_exportMenu

Name: WorkflowConnection
ID: esri_workflow_workflowConnectionContextMenu

Name: WorkflowStepAction
ID: esri_workflow_workflowDiagramContextMenu

Name: WorkflowConnections
ID: esri_workflow_workflowFolderContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Workflow Manager
ID: workflow_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No buttonPalette declared.</p>
<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Delete
ID: esri_workflow_deleteJobsPalette

Name: Workflow Manager
ID: esri_workflow_workflowViewPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name:  
ID: esri_workflow_jobView

Name:  
ID: esri_workflow_workflowPane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No propertySheets declared.</p>
<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Workflow
ID: esri_workflow_workflowTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Analysis
ID: esri_workflow_analysisTab
Condition: esri_workflow_workflowPane

Name: Define LOI
ID: esri_workflow_defineAOITab
Condition: esri_workflow_defineAOICondition

Name: Workflow
ID: esri_workflow_homeTab
Condition: esri_workflow_workflowPane

Name: Insert
ID: esri_workflow_insertTab
Condition: esri_workflow_workflowPane

Name: Analysis
ID: esri_workflow_jobAnalysisTab
Condition: esri_workflow_jobView

Name: Job
ID: esri_workflow_jobHomeTab
Condition: esri_workflow_jobView

Name: Insert
ID: esri_workflow_jobInsertTab
Condition: esri_workflow_jobView

Name: View
ID: esri_workflow_jobViewTab
Condition: esri_workflow_jobView

Name: Workflow
ID: esri_workflow_mapPaneTab
Condition: esri_workflow_mapPaneCondition

Name: View
ID: esri_workflow_viewTab
Condition: esri_workflow_workflowPane

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="toolbar">toolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_workflow_bufferToolbar

```



Click this link to view [ADWorkflow.daml](../blob/master/DAML/ADWorkflow.daml.xml).
