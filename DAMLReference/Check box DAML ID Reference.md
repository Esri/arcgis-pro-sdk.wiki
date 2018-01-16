```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/22/2017
ArcGIS Pro:    2.1
Visual Studio: 2015, 2017
```
<br/>
<ul>
<li><a href="#core">Core</a></li>
<li><a href="#layouts">Layouts</a></li>
<li><a href="#mapping">Mapping</a></li>
<li><a href="#workflow">Workflow</a></li>
</ul>

<br/><h4><a id="core">Core</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Show Basemap<br/><i>esri_core_previewShowBasemap</i><br/>            Toggles visibility of the basemap in preview.<br/>Condition: <i>esri_core_previewShowBasemapCondition</i></td>
</tr>
<tr>
<td>More Detail<br/><i>esri_core_projectViewLayoutBrowseDetail</i><br/>            Show more information when browsing local and network items. An item's thumbnail, tags, and summary are extracted from the item's metadata and will appear in the Catalog pane's pop-up and the browse dialog's Details panel. Browsing will be slower when this option is enabled.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td>Show Details Panel<br/><i>esri_core_projectViewLayoutCheckBoxOpen</i><br/>Show the Details panel in the Catalog view. This lets you preview an item's spatial data, view its metadata, and manage style items within a style.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td>Search My Organization<br/><i>esri_core_projectViewOptionsSearchOrg</i><br/>When searching portal items in the Catalog view, only include items from your organization in the search results.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td>Show Pop-ups<br/><i>esri_core_projectViewShowTooltips</i><br/>            Show information such as an item's location in a pop-up when you mouse over it in the Catalog pane and view.<i></i></td>
</tr>
</table>
<h4><a id="layouts">Layouts</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Show one division before zero<br/><i>esri_layouts_divisionsBeforeZero</i><br/>Show one division to the left of the zero mark.<i></i></td>
</tr>
<tr>
<td>Fixed frame<br/><i>esri_layouts_fixedFrame</i><br/>Fix the scale bar width. Use the Resize Behavior options to adjust the scale bar  divisions and values. If this box is unchecked, the scale bar retains the division value and number of divisions and subdivisions.<i></i></td>
</tr>
<tr>
<td>Use fractional characters<br/><i>esri_layouts_numbersFractionalCharecter</i><br/>Use standard fraction characters to label divisions or subdivisions. This applies when the values are ¼, ½, or ¾.<i></i></td>
</tr>
<tr>
<td>Guides<br/><i>esri_layouts_showHideGuidesCheck</i><br/>            Show or hide the guides.<i></i></td>
</tr>
<tr>
<td>Rulers<br/><i>esri_layouts_showHideRulersCheck</i><br/>            Show or hide the rulers.<i></i></td>
</tr>
</table>
<h4><a id="mapping">Mapping</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Label Features In This Class<br/><i>esri_mapping_labelClassEnableCheckBox</i><br/>            Label the features defined by the current label class.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td>Single Value<br/><i>esri_mapping_rangeSingleValueCheckBox</i><br/>View and interact with the current range using a single-value picker control.The range span will be set to ‘0’, and the range step size will be set to ‘1’. This mode is well-suited for stepping through a discrete integer range, such as the individual floors of a building or an ordered set of classification codes.<i></i></td>
</tr>
</table>
<h4><a id="workflow">Workflow</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Buffer Points/Lines<br/><i>esri_workflow_bufferCheckBox</i><br/>            Buffer points/lines to be saved as polygons<i></i></td>
</tr>
<tr>
<td>Merge Features<br/><i>esri_workflow_mergeCheckBox</i><br/>            Merge features into a single LOI<i></i></td>
</tr>
</table>

