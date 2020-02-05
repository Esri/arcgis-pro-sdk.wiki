```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/24/2020
ArcGIS Pro:    2.5
Visual Studio: 2017, 2019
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
<li><a href="#dockpanes">dockpanes</a></li>
<li><a href="#galleries">galleries</a></li>
<li><a href="#groups">groups</a></li>
<li><a href="#insertsheet">insertsheet</a></li>
<li><a href="#menus">menus</a></li>
<li><a href="#minitoolbars">minitoolbars</a></li>
<li><a href="#modules">modules</a></li>
<li><a href="#palettes">palettes</a></li>
<ul>
<li><a href="#buttonpalette">buttonPalette</a></li>
<li><a href="#toolpalette">toolPalette</a></li>
</ul>
<li><a href="#panes">panes</a></li>
<li><a href="#propertysheets">propertysheets</a></li>
<li><a href="#splitbuttons">splitbuttons</a></li>
<li><a href="#subgroups">subgroups</a></li>
<li><a href="#tabgroups">tabgroups</a></li>
<li><a href="#tabs">tabs</a></li>
<li><a href="#toolbars">toolbars</a></li>
<li><a href="#typeIDs">typeIDs</a></li>
<li><a href="#esri_browsefilters">esri_browsefilters</a></li>
</ul>

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr>
<td><span title="esri_networkanalysis_HideContentBtn"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFilterByLayerChecked32.png"></span></td>
<td>Name: Hide<br/>ID: esri_networkanalysis_HideContentBtn<br/>Condition: esri_networkanalysis_utility_DisplayContent_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_ShowContentBtn"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFilterByLayer32.png"></span></td>
<td>Name: Show<br/>ID: esri_networkanalysis_ShowContentBtn<br/>Condition: esri_networkanalysis_utility_DisplayContent_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Modify<br/>ID: esri_networkanalysis_ShowModifyAssociationsBtn<br/>Condition: esri_networkanalysis_utility_not_trace_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_ShowModifyConnectionBtn"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModifyConnection32.png"></span></td>
<td>Name: Terminal Connections<br/>ID: esri_networkanalysis_ShowModifyConnectionBtn<br/>Condition: esri_networkanalysis_utility_TerminalConnections_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_ShowModifyDeviceBtn"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModifyDevice32.png"></span></td>
<td>Name: Terminal Paths<br/>ID: esri_networkanalysis_ShowModifyDeviceBtn<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Current extent<br/>ID: esri_networkanalysis_tn_validate_current_BuildTools_Btn<br/>Condition: esri_networkanalysis_trace_ValidateTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Entire extent<br/>ID: esri_networkanalysis_tn_validate_entire_BuildTools_Btn<br/>Condition: esri_networkanalysis_trace_ValidateTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Clear All<br/>ID: esri_networkanalysis_trace_ClearAllBtn<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Barriers<br/>ID: esri_networkanalysis_trace_ShowSetBarriersBtn<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Starting Points<br/>ID: esri_networkanalysis_trace_ShowSetStartingPointsBtn<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Current extent<br/>ID: esri_networkanalysis_un_validate_current_BuildTools_Btn<br/>Condition: esri_networkanalysis_utility_ValidateTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Entire extent<br/>ID: esri_networkanalysis_un_validate_entire_BuildTools_Btn<br/>Condition: esri_networkanalysis_utility_ValidateTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Apply To Maps<br/>ID: esri_networkanalysis_utility_ApplySelection_Btn<br/>Condition: esri_networkanalysis_utility_PropagateSelection_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Exit Containment<br/>ID: esri_networkanalysis_utility_Container_EditMode_Btn<br/>Condition: esri_networkanalysis_utility_Container_Activated_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Find<br/>ID: esri_networkanalysis_utility_FindSubnetworks_Btn<br/>Condition: esri_mapping_utilityNetworkCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Modify Controller<br/>ID: esri_networkanalysis_utility_ShowModifySourceBtn<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: View<br/>ID: esri_networkanalysis_utility_View_Associations_Mode_Btn<br/>Condition: esri_networkanalysis_utility_ViewAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_View_Associations_Settings_Btn"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td>
<td>Name: View Associations Options<br/>ID: esri_networkanalysis_utility_View_Associations_Settings_Btn</td>
</tr>

<tr>
<td></td>
<td>Name: View<br/>ID: esri_networkanalysis_utility_ViewSubnetworks_Btn<br/>Condition: esri_mapping_utilityNetworkCondition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_ZoomTo_NetworkElement"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomIn32.png"></span></td>
<td>Name: Zoom<br/>ID: esri_networkanalysis_utility_ZoomTo_NetworkElement</td>
</tr>

<tr>
<td></td>
<td>Name: Customize...<br/>ID: esri_utilitynetwork_ShowCustomizeGallery</td>
</tr>

</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No dynamicMenu declared.</p>
<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr>
<td><span title="esri_networkanalysis_trace_SelectBarriersTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select barriers<br/>ID: esri_networkanalysis_trace_SelectBarriersTool<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_trace_SelectStartingPointsTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select starting points<br/>ID: esri_networkanalysis_trace_SelectStartingPointsTool<br/>Condition: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectAttachmentsTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select attachments<br/>ID: esri_networkanalysis_utility_associations_SelectAttachmentsTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectChildConnectionsTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select junctions<br/>ID: esri_networkanalysis_utility_associations_SelectChildConnectionsTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectConnectionDeviceFeatureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select Device<br/>ID: esri_networkanalysis_utility_associations_SelectConnectionDeviceFeatureTool</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectConnectionLineFeatureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select Line<br/>ID: esri_networkanalysis_utility_associations_SelectConnectionLineFeatureTool</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectConnectionsTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select junctions<br/>ID: esri_networkanalysis_utility_associations_SelectConnectionsTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectContainersTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select containers<br/>ID: esri_networkanalysis_utility_associations_SelectContainersTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectContentTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select content<br/>ID: esri_networkanalysis_utility_associations_SelectContentTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectSourceFeatureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select source feature<br/>ID: esri_networkanalysis_utility_associations_SelectSourceFeatureTool</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectStructuresTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select structures<br/>ID: esri_networkanalysis_utility_associations_SelectStructuresTool<br/>Condition: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_associations_SelectTerminalFeatureTool"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Name: Select Terminal<br/>ID: esri_networkanalysis_utility_associations_SelectTerminalFeatureTool</td>
</tr>

<tr>
<td></td>
<td>Name: Enter Containment<br/>ID: esri_networkanalysis_utility_Containment_Btn<br/>Condition: esri_networkanalysis_utility_OpenContainer_Condition</td>
</tr>

</table>

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Geographic map is active and trace network layer is available<br/>ID: esri_networkanalysis_trace_ValidateTool_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is selected<br/>ID: esri_networkanalysis_utility_ConnectivityInfoTool_Condition</td>
</tr>

<tr>
<td>Name: Utility network layer has an active container<br/>ID: esri_networkanalysis_utility_Container_Activated_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is selected<br/>ID: esri_networkanalysis_utility_DisplayContent_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is selected<br/>ID: esri_networkanalysis_utility_ModifyAssociations_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is selected<br/>ID: esri_networkanalysis_utility_not_trace_ModifyAssociations_Condition</td>
</tr>

<tr>
<td>Name: Utility network layer is active and a selection exists<br/>ID: esri_networkanalysis_utility_OpenContainer_Condition</td>
</tr>

<tr>
<td>Name: Utility network layer is active and a selection exists<br/>ID: esri_networkanalysis_utility_PropagateSelection_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is selected<br/>ID: esri_networkanalysis_utility_TerminalConnections_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is feature service<br/>ID: esri_networkanalysis_utility_TraceTool_Condition</td>
</tr>

<tr>
<td>Name: Geographic map is active and utility network layer is feature service<br/>ID: esri_networkanalysis_utility_ValidateTool_Condition</td>
</tr>

<tr>
<td>Name: Utility network layer is active and the map scale is valid.<br/>ID: esri_networkanalysis_utility_ViewAssociations_Condition</td>
</tr>

</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Find Subnetworks<br/>ID: esri_networkanalysis_utility_FindSubnetworkPane</td>
</tr>

<tr>
<td>Name: Modify Associations<br/>ID: esri_networkanalysis_utility_ModifyAssociationsPane</td>
</tr>

<tr>
<td>Name: Modify Terminal Paths<br/>ID: esri_networkanalysis_utility_ModifyDeviceTerminalPane</td>
</tr>

<tr>
<td>Name: Modify Subnetwork Controller<br/>ID: esri_networkanalysis_utility_ModifySourcePane</td>
</tr>

<tr>
<td>Name: Trace Locations<br/>ID: esri_networkanalysis_utility_ModifyStartingPointsAndBarriersPane</td>
</tr>

<tr>
<td>Name: Modify Terminal Connections<br/>ID: esri_networkanalysis_utility_ModifyTerminalConnectionsPane</td>
</tr>

</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td></td>
<td>Name: Trace Network Tool Gallery<br/>ID: esri_networkanalysis_trace_ToolsGallery</td>
</tr>

<tr>
<td><span title="esri_networkanalysis_utility_ApplySelectionGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodNew32.png"></span></td>
<td>Name: Propagate Selection Gallery<br/>ID: esri_networkanalysis_utility_ApplySelectionGallery<br/>Condition: esri_networkanalysis_utility_PropagateSelection_Condition</td>
</tr>

<tr>
<td></td>
<td>Name: Utility Network Tool Gallery<br/>ID: esri_networkanalysis_utility_ToolsGallery</td>
</tr>

</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Associations<br/>ID: esri_networkanalysis_trace_Associations_Group</td>
</tr>

<tr>
<td>Name: Tools<br/>ID: esri_networkanalysis_trace_Tools_Group</td>
</tr>

<tr>
<td>Name: Network Topology<br/>ID: esri_networkanalysis_trace_Validate_Group</td>
</tr>

<tr>
<td>Name: Associations<br/>ID: esri_networkanalysis_utility_Associations_Group</td>
</tr>

<tr>
<td>Name: Selection<br/>ID: esri_networkanalysis_utility_Selection_Group</td>
</tr>

<tr>
<td>Name: Subnetwork<br/>ID: esri_networkanalysis_utility_SubnetworkManagement_Group</td>
</tr>

<tr>
<td>Name: Tools<br/>ID: esri_networkanalysis_utility_Tools_Group</td>
</tr>

<tr>
<td>Name: Network Topology<br/>ID: esri_networkanalysis_utility_Validate_Group</td>
</tr>

</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Associations<br/>ID: esri_networkanalysis_optionsPropertyPage<br/>Condition: esri_networkanalysis_utility_ViewAssociations_Condition</td>
</tr>

<tr>
<td>Name: Network Diagrams<br/>ID: esri_networkDiagrams_optionsPropertyPage</td>
</tr>

</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No menus declared.</p>
<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: GDB Networks<br/>ID: esri_networkanalysis_utility_module</td>
</tr>

</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Cross Section<br/>ID: esri_networkanalysis_utility_CrossSection_BtnPalette</td>
</tr>

</table>

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Build<br/>ID: esri_networkanalysis_trace_BuildBtnPalette</td>
</tr>

<tr>
<td>Name: Display Content<br/>ID: esri_networkanalysis_utility_DisplayFilterBtnPalette</td>
</tr>

<tr>
<td>Name: Trace Locations<br/>ID: esri_networkanalysis_utility_SetTracingLocationsBtnPalette</td>
</tr>

<tr>
<td>Name: Validate<br/>ID: esri_networkanalysis_utility_ValidateBtnPalette</td>
</tr>

</table>

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Utility Network Options<br/>ID: esri_utilityNetwork_optionsPropertySheet</td>
</tr>

</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Apply the selection to another network map<br/>ID: esri_networkanalysis_utility_ApplySelectionSplitButton</td>
</tr>

</table>

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Trace Network<br/>ID: esri_networkanalysis_trace_TabGroup</td>
</tr>

<tr>
<td>Name: Utility Network<br/>ID: esri_networkanalysis_utility_TabGroup</td>
</tr>

</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Data<br/>ID: esri_networkanalysis_trace_Data_Tab<br/>Condition: esri_mapping_traceNetworkCondition</td>
</tr>

<tr>
<td>Name: Data<br/>ID: esri_networkanalysis_utility_Data_Tab<br/>Condition: esri_mapping_utilityNetworkCondition</td>
</tr>

</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>
<h2><a id="typeids">typeIDs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No typeIDs declared.</p>
<h2><a id="esri_browsefilters">esri_browseFilters</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No esri_browseFilters declared.</p>


Click this link to view [NetworkAnalysisFacility.daml](../blob/master/DAML/NetworkAnalysisFacility.daml.xml).
