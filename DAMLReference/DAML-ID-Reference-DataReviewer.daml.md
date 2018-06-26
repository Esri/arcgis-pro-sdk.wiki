```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/25/2018
ArcGIS Pro:    2.2
Visual Studio: 2015, 2017
```


Click this link to view [DataReviewer.daml](../blob/master/DAML/DataReviewer.daml.xml).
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

Name: Update Results
ID: esri_dataReviewer_ActivateUpdateResultsPane

Name: Add Reviewer Batch Jobs
ID: esri_dataReviewer_addBatchJobsButton

Name: Add Reviewer Results
ID: esri_dataReviewer_addReviewerConnectionButton
Condition: esri_datareviewer_reviewerWorkspaceCondition

Name: Active Map Extent
ID: esri_dataReviewer_batchJob_currentMapExtent
Condition: esri_dataReviewer_executeBatchJobCondition

Name: Full Database
ID: esri_dataReviewer_batchJob_fullDatabase
Condition: esri_dataReviewer_executeBatchJobCondition

Name: Remove
ID: esri_dataReviewer_BatchJob_Remove

Name: Add To Project
ID: esri_dataReviewer_batchJobAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Close Manage Quality
ID: esri_dataReviewer_CloseManageQuality

Name: Delete
ID: esri_dataReviewer_DeleteReviewerRules
Condition: esri_dataReviewer_deleteRuleCondition

Name: Browse Features
ID: esri_dataReviewer_evalFeaturesButton

Name: Flash
ID: esri_dataReviewer_EvalFeaturesFlash

Name: Pan To
ID: esri_dataReviewer_EvalFeaturesPanTo

Name: Zoom To
ID: esri_dataReviewer_EvalFeaturesZoomTo

Name: Import...
ID: esri_dataReviewer_ImportRules

Name: Manage Quality
ID: esri_dataReviewer_ManageQuality
Condition: esri_mapping_mapPane

Name: Open
ID: esri_dataReviewer_OpenMetadataSelectedItems

Name: Reviewer Rules
ID: esri_dataReviewer_OpenRulesViewButton
Condition: esri_dataReviewer_RelevantLayersCondition

Name: Pan To Results
ID: esri_dataReviewer_PanToSelectedItems

Name: Add Session...
ID: esri_dataReviewer_ReviewResults_AddSession

Name: New Session...
ID: esri_dataReviewer_ReviewResults_NewSession

Name: Remove Results Connection
ID: esri_dataReviewer_ReviewResults_RemoveConnection

Name: Update Results Connection...
ID: esri_dataReviewer_ReviewResults_UpdateConnection

Name: Delete...
ID: esri_dataReviewer_Session_DeleteSession

Name: Make Default
ID: esri_dataReviewer_Session_MakeDefault

Name: Open
ID: esri_dataReviewer_Session_OpenResults

Name: Remove
ID: esri_dataReviewer_Session_RemoveSession
Condition: esri_dataReviewer_RemoveSessionCondition

Name: Zoom To Results
ID: esri_dataReviewer_ZoomToSelectedItems

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Flag Missing Features
ID: esri_dataReviewer_FlagMissingFeatures
Condition: esri_dataReviewer_FlagMissingFeaturesCondition

Name: Run Reviewer Rules
ID: esri_dataReviewer_RunRules
Condition: esri_dataReviewer_MapOrTableViewCondition

Name: Symbolize
ID: esri_dataReviewer_Symbolize
Condition: esri_dataReviewer_SymbolizationCondition

Name: History
ID: esri_dataReviewer_ValidationResultsHistory

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_dataReviewer_evalfeaturesmapcoord

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: no rules selected
ID: esri_dataReviewer_deleteRuleCondition

Name: cannot execute batch job
ID: esri_dataReviewer_executeBatchJobCondition

ID: esri_dataReviewer_FeatureLayersOrTableSelectedCondition

Name: ...
ID: esri_dataReviewer_FlagMissingFeaturesCondition

ID: esri_dataReviewer_HasSelectedItemsCondition

Name: ...
ID: esri_dataReviewer_ManageQualityCondition

Name: ...
ID: esri_dataReviewer_MapOrTableViewCondition

Name: ...
ID: esri_dataReviewer_RelevantLayersCondition

Name: ...
ID: esri_dataReviewer_RemoveSessionCondition

Name: no review result
ID: esri_datareviewer_reviewerWorkspaceCondition

ID: esri_dataReviewer_SelectedOnlyFeatureItemsCondition

Name: ...
ID: esri_dataReviewer_SymbolizationCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Browse Features
ID: esri_dataReviewer_evaluateFeaturesPane

Name: Update Results
ID: esri_dataReviewer_ResultsPaneAttributeEditor

Name: Reviewer Results
ID: esri_dataReviewer_reviewerResultsDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: New Rule
ID: esri_dataReviewer_newRulesGallery

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Automated Review
ID: esri_dataReviewer_AutomatedReviewGroup

Name: Close
ID: esri_dataReviewer_CloseGroup

Name: Data Reviewer
ID: esri_dataReviewer_DataReviewerGroup

Name: New Rule
ID: esri_dataReviewer_NewRulesGroup

Name: Results
ID: esri_dataReviewer_Results

Name: Clipboard
ID: esri_dataReviewer_RulesClipboardGroup

Name: Selection
ID: esri_dataReviewer_Selection

Name: Semi-Automated Review
ID: esri_dataReviewer_VisualReviewGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No insertSheet declared.</p>
<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Batch Job Menu
ID: esri_dataReviewer_batchJobFolderConnectionMenu

Name: Batch Jobs Menu
ID: esri_dataReviewer_BatchJobsContextMenu

Name: Common Context Menu for All Results Type
ID: esri_dataReviewer_CommonContextMenu

Name: Reviewer Batch Jobs
ID: esri_dataReviewer_DataReviewerBatchJobContainerMenu

Name: Reviewer Results
ID: esri_dataReviewer_DataReviewerResourcesContainerMenu

Name: Evaluate Features Context Menu
ID: esri_dataReviewer_EvaluateFeaturesContextMenu

Name: Execute
ID: esri_dataReviewer_ExecuteBatchJobMenu

Name: Selected Metadata Results Context Menu
ID: esri_dataReviewer_MetadataResultsContextMenu

Name: Reviewer Results Pane Menu
ID: esri_dataReviewer_ResultsPaneBurgerButtonContextMenu

Name: Reviewer Results
ID: esri_dataReviewer_ReviewResultsContextMenu

Name: Selected Results Context Menu
ID: esri_dataReviewer_SelectedResultsContextMenu

Name: Selected Rules Context Menu
ID: esri_dataReviewer_SelectedRulesContextMenu

Name: Reviewer Session
ID: esri_dataReviewer_SessionContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: ArcGIS Data Reviewer
ID: esri_dataReviewer_dataReviewerModule

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Reviewer Rules: 
ID: esri_dataReviewer_reviewerRulesPane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No propertySheets declared.</p>
<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No tabGroups declared.</p>
<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Analysis
ID: esri_dataReviewer_analysisTab
Condition: esri_dataReviewer_reviewerRulesPane

Name: Insert
ID: esri_dataReviewer_insertTab
Condition: esri_dataReviewer_reviewerRulesPane

Name: Manage Quality
ID: esri_dataReviewer_ManageQualityTab
Condition: esri_dataReviewer_ManageQualityCondition

Name: Reviewer Rules
ID: esri_dataReviewer_validationTab
Condition: esri_dataReviewer_reviewerRulesPane

Name: View
ID: esri_dataReviewer_viewTab
Condition: esri_dataReviewer_reviewerRulesPane

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [DataReviewer.daml](../blob/master/DAML/DataReviewer.daml.xml).
