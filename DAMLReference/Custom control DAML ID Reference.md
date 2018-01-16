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
<li><a href="#datareviewer">DataReviewer</a></li>
<li><a href="#editing">Editing</a></li>
<li><a href="#geoprocessing">GeoProcessing</a></li>
<li><a href="#layouts">Layouts</a></li>
<li><a href="#mapping">Mapping</a></li>
</ul>

<br/><h4><a id="core">Core</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_core_notificationControl"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td>
<td>test<br/><i>esri_core_notificationControl</i><br/>            See messages regarding ArcGIS Pro, the project, or items in the project. Notifications are available when there is a blue dot.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_redoHistory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_16.png"></span></td>
<td>Redo<br/><i>esri_core_redoHistory</i><br/>Redo the previous operation.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_signOnControl"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td>
<td>Not Signed In<br/><i>esri_core_signOnControl</i><br/>Sign in or out of ArcGIS Online or your ArcGIS organization.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_undoHistory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_16.png"></span></td>
<td>Undo<br/><i>esri_core_undoHistory</i><br/>Undo the previous operation.<i></i></td>
</tr>
</table>
<h4><a id="datareviewer">DataReviewer</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Flag Missing Features<br/><i>esri_dataReviewer_FlagMissingFeatures</i><br/>Condition: <i>esri_dataReviewer_FlagMissingFeaturesCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Run Reviewer Rules<br/><i>esri_dataReviewer_RunRules</i><br/>Condition: <i>esri_dataReviewer_MapOrTableViewCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Symbolize<br/><i>esri_dataReviewer_Symbolize</i><br/>Condition: <i>esri_dataReviewer_SymbolizationCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ValidationResultsHistory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Geodatabase32.png"></span></td>
<td>History<br/><i>esri_dataReviewer_ValidationResultsHistory</i><br/>            View history or cancel current validation<i></i></td>
</tr>
</table>
<h4><a id="editing">Editing</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Active Record<br/><i>esri_editing_activeParcelRecord</i><br/>Condition: <i>esri_editing_HasParcelFabricCondition</i></td>
</tr>
<tr>
<td>Choose how to add Z<br/><i>esri_editing_currentZSplitButton</i><br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td>Enter Elevation Values<br/><i>esri_editing_ElevationEntryBox</i><br/>Enter a value to be set as the constant Z elevation for newly created features.<br/>Condition: <i>esri_editing_ConstantZEnabled</i></td>
</tr>
<tr>
<td><i>esri_editing_ElevationTools</i><i></i></td>
</tr>
<tr>
<td>Map surfaces<br/><i>esri_editing_mapSurfacesComboBox</i><br/>            Select a surface from the available elevation map surfaces to get Z values from the Map.<br/>Condition: <i>esri_editing_SurfacePickerEnabled</i></td>
</tr>
<tr>
<td>Topology Options<br/><i>esri_editing_TopologySelectionComboBox</i><br/>Enable or disable a topology. Enable map topology to edit topological edges and nodes for all layers in the map using tools in the Modify Feature pane. Enable a geodatabase topology to edit topological edges and nodes for layers that participate in that topology using tools in the Modify Feature pane.<br/>Condition: <i>esri_editing_ShowTopologyComboCondition</i></td>
</tr>
</table>
<h4><a id="geoprocessing">GeoProcessing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_geoprocessing_Start"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td>
<td>Tools<br/><i>esri_geoprocessing_Start</i><i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_feature"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisFeature32.png"></span></td>
<td>Feature Analysis<br/><i>esri_geoprocessingAnalysisButton_feature</i><br/>            Run Feature Analysis tools on your portal. These tools use portal layers as input and create new layers hosted on your portal as output.<br/>Condition: <i>esri_geoprocessing_PortalCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_raster"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisRaster32.png"></span></td>
<td>Raster Analysis<br/><i>esri_geoprocessingAnalysisButton_raster</i><br/>             Run Raster Analysis tools on your portal. These tools use portal layers as input and create new layers hosted on your portal as output.Additionally, use Raster Functions and the Raster Function Editor to build custom imagery and raster functions that you can submit to your portal for distributed processing. <br/>Condition: <i>esri_geoprocessing_PortalCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_readytouse"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysis32.png"></span></td>
<td>Ready To Use Tools<br/><i>esri_geoprocessingAnalysisButton_readytouse</i><br/>            Ready-To-Use Tools use ArcGIS Online hosted data and analysis capabilities.<i></i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_modelbuilder_labelTextColorGallery</i><br/>            Change the text color of the selected layout elements.<i></i></td>
</tr>
</table>
<h4><a id="layouts">Layouts</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Fill<br/><i>esri_layouts_disabledColorGallery</i><br/>Change the fill color of the selected elements.<i></i></td>
</tr>
<tr>
<td>Fill<br/><i>esri_layouts_fillColorGallery</i><br/>Change the fill color of the selected elements.<i></i></td>
</tr>
<tr>
<td>Line<br/><i>esri_layouts_lineColorGallery</i><br/>Change the line or outline color of the selected elements.<i></i></td>
</tr>
<tr>
<td>Color<br/><i>esri_layouts_meterReferenceColorGallery</i><br/>            Change the color of the selected meter reference guides.<i></i></td>
</tr>
<tr>
<td>Size & Position<br/><i>esri_layouts_sizeAndPositionControl</i><br/>Condition: <i>esri_layouts_selectedElementsNotPartsCondition</i></td>
</tr>
<tr>
<td>Color<br/><i>esri_layouts_textColorGallery</i><br/>Change the text color of the selected elements.<i></i></td>
</tr>
<tr>
<td>Font<br/><i>esri_layouts_textSymbolFontControl</i><br/>            Choose a font for the selected elements.<i></i></td>
</tr>
</table>
<h4><a id="mapping">Mapping</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Append Options<br/><i>esri_mapping_animationAppendControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Keyframe Edit<br/><i>esri_mapping_animationKeyframeControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Overlay Options<br/><i>esri_mapping_animationOverlayControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Animation Playback<br/><i>esri_mapping_animationPlaybackControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Current Range<br/><i>esri_mapping_currentRangeControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Current Time<br/><i>esri_mapping_currentTimeControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Full Range<br/><i>esri_mapping_fullRangeControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Full Time<br/><i>esri_mapping_fullTimeControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Font<br/><i>esri_mapping_labelClassFontControl</i><br/>            Choose the font and style names for the current label class.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassInBeyondComboBox"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td>
<td>In Beyond<br/><i>esri_mapping_labelClassInBeyondComboBox</i><br/>            Select the minimum zoom level at which the label class is visible.  Zoom closer to the map than this and the label class will be invisible.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Label Class<br/><i>esri_mapping_labelClassNameComboBox</i><br/>            Select the label class to view and edit its labeling properties.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassOutBeyondComboBox"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td>
<td>Out Beyond<br/><i>esri_mapping_labelClassOutBeyondComboBox</i><br/>            Select the maximum zoom level at which the label class is visible. Zoom further from the map than this and the label class will be invisible.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Set color for current label class<br/><i>esri_mapping_labelTextSymbolColorPicker</i><br/>            Choose the color for the current label class.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Brightness<br/><i>esri_mapping_layerBrightness</i><br/>            Adjust the displayed brightness characteristics of the selected raster layer.<br/>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Contrast<br/><i>esri_mapping_layerContrast</i><br/>            Adjust the displayed contrast characteristics of the selected raster layer.<br/>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_layerExtrusionFieldAndUnit</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Gamma<br/><i>esri_mapping_layerGamma</i><br/>            Adjust the gamma transformation applied to the selected raster layer.<br/>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerInBeyondComboBox"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td>
<td>In Beyond<br/><i>esri_mapping_layerInBeyondComboBox</i><br/>            Select the minimum zoom level at which the layer is visible. Zoom closer to the map than this and the layer will be invisible.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerMasking"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerMasking32.png"></span></td>
<td>Masking<br/><i>esri_mapping_layerMasking</i><br/>            Choose layers to mask the selected layer.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerOutBeyondComboBox"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td>
<td>Out Beyond<br/><i>esri_mapping_layerOutBeyondComboBox</i><br/>            Select the maximum zoom level at which the layer is visible. Zoom further from the map than this and the layer will be invisible.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Transparency<br/><i>esri_mapping_layerTransparency</i><br/>            Set the transparency of the layer.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Range Playback<br/><i>esri_mapping_rangePlaybackSpeedControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Range Step<br/><i>esri_mapping_rangeStepControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Compression<br/><i>esri_mapping_rasterLayerCompression</i><br/>            Adjust the compression of the selected layer.<br/>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>DRA<br/><i>esri_mapping_rasterStretchDRA</i><br/>            Adjust the stretch using only the data contained within the view.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Snapping<br/><i>esri_mapping_snappingSplitButton</i><br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_streamingDataCustomControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Time Playback<br/><i>esri_mapping_TimePlaybackSpeedControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Time Snapping<br/><i>esri_mapping_timeSnappingControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Time Step<br/><i>esri_mapping_TimeStepControl</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Time Zone<br/><i>esri_mapping_timeZoneControl</i><i></i></td>
</tr>
</table>

