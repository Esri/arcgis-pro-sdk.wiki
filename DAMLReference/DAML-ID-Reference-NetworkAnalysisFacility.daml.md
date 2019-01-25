```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/23/2019
ArcGIS Pro:    2.3
Visual Studio: 2015, 2017
```


Click this link to view [NetworkAnalysisFacility.daml](../blob/master/DAML/NetworkAnalysisFacility.daml.xml).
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

Name: Hide
ID: esri_networkanalysis_HideContentBtn
Condition: esri_networkanalysis_utility_DisplayContent_Condition

Name: Show
ID: esri_networkanalysis_ShowContentBtn
Condition: esri_networkanalysis_utility_DisplayContent_Condition

Name: Modify
ID: esri_networkanalysis_ShowModifyAssociationsBtn
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Terminal Connections
ID: esri_networkanalysis_ShowModifyConnectionBtn
Condition: esri_networkanalysis_utility_TerminalConnections_Condition

Name: Terminal Paths
ID: esri_networkanalysis_ShowModifyDeviceBtn
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Clear All
ID: esri_networkanalysis_trace_ClearAllBtn
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: Barriers
ID: esri_networkanalysis_trace_ShowSetBarriersBtn
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: Starting Points
ID: esri_networkanalysis_trace_ShowSetStartingPointsBtn
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: Apply To Maps
ID: esri_networkanalysis_utility_ApplySelection_Btn
Condition: esri_networkanalysis_utility_PropagateSelection_Condition

Name: Exit Containment
ID: esri_networkanalysis_utility_Container_EditMode_Btn
Condition: esri_networkanalysis_utility_Container_Activated_Condition

Name: Find
ID: esri_networkanalysis_utility_FindSubnetworks_Btn
Condition: esri_mapping_utilityNetworkCondition

Name: Modify Controller
ID: esri_networkanalysis_utility_ShowModifySourceBtn
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: View
ID: esri_networkanalysis_utility_View_Associations_Mode_Btn
Condition: esri_networkanalysis_utility_ViewAssociations_Condition

Name: View Associations Options
ID: esri_networkanalysis_utility_View_Associations_Settings_Btn

Name: View
ID: esri_networkanalysis_utility_ViewSubnetworks_Btn
Condition: esri_mapping_utilityNetworkCondition

Name: Zoom
ID: esri_networkanalysis_utility_ZoomTo_NetworkElement

Name: Current extent
ID: esri_networkanalysis_validate_current_BuildTools_Btn
Condition: esri_networkanalysis_utility_ValidateTool_Condition

Name: Entire extent
ID: esri_networkanalysis_validate_entire_BuildTools_Btn
Condition: esri_networkanalysis_utility_ValidateTool_Condition

Name: Customize...
ID: esri_utilitynetwork_ShowCustomizeGallery

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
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

Name: Select barriers
ID: esri_networkanalysis_trace_SelectBarriersTool
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: Select starting points
ID: esri_networkanalysis_trace_SelectStartingPointsTool
Condition: esri_networkanalysis_utility_TraceTool_Condition

Name: Select attachments
ID: esri_networkanalysis_utility_associations_SelectAttachmentsTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select junctions
ID: esri_networkanalysis_utility_associations_SelectChildConnectionsTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select Device
ID: esri_networkanalysis_utility_associations_SelectConnectionDeviceFeatureTool

Name: Select Line
ID: esri_networkanalysis_utility_associations_SelectConnectionLineFeatureTool

Name: Select junctions
ID: esri_networkanalysis_utility_associations_SelectConnectionsTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select containers
ID: esri_networkanalysis_utility_associations_SelectContainersTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select content
ID: esri_networkanalysis_utility_associations_SelectContentTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select source feature
ID: esri_networkanalysis_utility_associations_SelectSourceFeatureTool

Name: Select structures
ID: esri_networkanalysis_utility_associations_SelectStructuresTool
Condition: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Select Terminal
ID: esri_networkanalysis_utility_associations_SelectTerminalFeatureTool

Name: Enter Containment
ID: esri_networkanalysis_utility_Containment_Btn
Condition: esri_networkanalysis_utility_OpenContainer_Condition

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Geographic map is active and utility network layer is selected
ID: esri_networkanalysis_utility_ConnectivityInfoTool_Condition

Name: Utility network layer has an active container
ID: esri_networkanalysis_utility_Container_Activated_Condition

Name: Geographic map is active and utility network layer is selected
ID: esri_networkanalysis_utility_DisplayContent_Condition

Name: Geographic map is active and utility network layer is selected
ID: esri_networkanalysis_utility_ModifyAssociations_Condition

Name: Utility network layer is active and a selection exists
ID: esri_networkanalysis_utility_OpenContainer_Condition

Name: Utility network layer is active and a selection exists
ID: esri_networkanalysis_utility_PropagateSelection_Condition

Name: Geographic map is active and utility network layer is selected
ID: esri_networkanalysis_utility_TerminalConnections_Condition

Name: Geographic map is active and utility network layer is feature service
ID: esri_networkanalysis_utility_TraceTool_Condition

Name: Geographic map is active and utility network layer is feature service
ID: esri_networkanalysis_utility_ValidateTool_Condition

Name: Utility network layer is active and the map scale is valid.
ID: esri_networkanalysis_utility_ViewAssociations_Condition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Find Subnetworks
ID: esri_networkanalysis_utility_FindSubnetworkPane

Name: Modify Associations
ID: esri_networkanalysis_utility_ModifyAssociationsPane

Name: Modify Terminal Path
ID: esri_networkanalysis_utility_ModifyDeviceTerminalPane

Name: Modify Subnetwork Controller
ID: esri_networkanalysis_utility_ModifySourcePane

Name: Trace Locations
ID: esri_networkanalysis_utility_ModifyStartingPointsAndBarriersPane

Name: Modify Terminal Connections
ID: esri_networkanalysis_utility_ModifyTerminalConnectionPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Propagate Selection Gallery
ID: esri_networkanalysis_utility_ApplySelectionGallery
Condition: esri_networkanalysis_utility_PropagateSelection_Condition

Name: Utility Network Tool Gallery
ID: esri_networkanalysis_utility_ToolsGallery

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Associations
ID: esri_networkanalysis_utility_Associations_Group

Name: Selection
ID: esri_networkanalysis_utility_Selection_Group

Name: Subnetwork
ID: esri_networkanalysis_utility_SourceManagement_Group

Name: Tools
ID: esri_networkanalysis_utility_Tools_Group

Name: Network Topology
ID: esri_networkanalysis_utility_Validate_Group

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Associations
ID: esri_networkanalysis_optionsPropertyPage
Condition: esri_networkanalysis_utility_ViewAssociations_Condition

Name: Network Diagrams
ID: esri_networkDiagrams_optionsPropertyPage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No menus declared.</p>
<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Utility Network
ID: esri_networkanalysis_utility_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Cross Section
ID: esri_networkanalysis_utility_CrossSection_BtnPalette

```

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Display Content
ID: esri_networkanalysis_utility_DisplayFilterBtnPalette

Name: Trace Locations
ID: esri_networkanalysis_utility_SetTracingLocationsBtnPalette

Name: Validate
ID: esri_networkanalysis_utility_ValidateBtnPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Utility Network Options
ID: esri_utilityNetwork_optionsPropertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="splitbutton">splitButton</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Apply the selection to another network map
ID: esri_networkanalysis_utility_ApplySelectionSplitButton

```

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Utility Network
ID: esri_networkanalysis_utility_TabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Data
ID: esri_networkanalysis_utility_Data_Tab
Condition: esri_mapping_utilityNetworkCondition

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [NetworkAnalysisFacility.daml](../blob/master/DAML/NetworkAnalysisFacility.daml.xml).
