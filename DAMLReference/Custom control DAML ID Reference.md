```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/5/2017
ArcGIS Pro:    1.4
Visual Studio: 2013, 2015
```
<br>
<ul>
<li><a href="#core">Core</a></li>
<li><a href="#datareviewer">DataReviewer</a></li>
<li><a href="#editing">Editing</a></li>
<li><a href="#geoprocessing">GeoProcessing</a></li>
<li><a href="#layouts">Layouts</a></li>
<li><a href="#mapping">Mapping</a></li>
</ul>

<br><h4><a id="core">Core</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_core_redoHistory"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_16.png"></span></td>
<td>Redo<br><i>esri_core_redoHistory</i> 
                    <br>Show the history of previous operations that can be redone; on quick access toolbar
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_signOnControl"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td>
<td>Not Signed In<br><i>esri_core_signOnControl</i> 
                    <br>Sign in or out of your organization; on ribbon
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_undoHistory"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_16.png"></span></td>
<td>Undo<br><i>esri_core_undoHistory</i> 
                    <br>Show the history of previous operations that can be undone; on quick access toolbar
                    <i></i></td > 
</tr>
</table>
<h4><a id="datareviewer">DataReviewer</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Run Reviewer Rules<br><i>esri_dataReviewer_RunRules</i> 
                    <br>Run Reviewer Validation Rules for the Active Map
                    <br>Condition: <i>esri_dataReviewer_MapOrTableViewCondition</i></td > 
</tr>
</table>
<h4><a id="editing">Editing</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Choose how to add Z<br><i>esri_editing_currentZSplitButton</i> 
                    <br>Expand CurrentZ to show the choices
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td>Enter Elevation Values<br><i>esri_editing_ElevationEntryBox</i> 
                    <br>Enter an elevation value.
                    <br>Condition: <i>esri_editing_ConstantZEnabled</i></td > 
</tr>
<tr>
<td>Map surfaces<br><i>esri_editing_mapSurfacesComboBox</i> 
                    <br>Available map surfaces.
                    <br>Condition: <i>esri_editing_SurfacePickerEnabled</i></td > 
</tr>
<tr>
<td>Topology Options<br><i>esri_editing_TopologySelectionComboBox</i> 
                    <br>Show Topology Options dialog
                    <br>Condition: <i>esri_editing_ShowTopologyComboCondition</i></td > 
</tr>
</table>
<h4><a id="geoprocessing">GeoProcessing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_geoprocessing_Start"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingTool32.png"></span></td>
<td>Tools<br><i>esri_geoprocessing_Start</i> 
                    <br>Open Geoprocessing pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_feature"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisFeature32.png"></span></td>
<td>Feature Analysis<br><i>esri_geoprocessingAnalysisButton_feature</i> 
                    
                    <br>Condition: <i>esri_geoprocessing_PortalCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_raster"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysisRaster32.png"></span></td>
<td>Raster Analysis<br><i>esri_geoprocessingAnalysisButton_raster</i> 
                    
                    <br>Condition: <i>esri_geoprocessing_PortalCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessingAnalysisButton_readytouse"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PortalAnalysis32.png"></span></td>
<td>Ready To Use Tools<br><i>esri_geoprocessingAnalysisButton_readytouse</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td><i>esri_modelbuilder_labelTextColorGallery</i> 
                    <br>Text color of the layout elements.
                    <i></i></td > 
</tr>
</table>
<h4><a id="layouts">Layouts</a></h4>
<table class="tg table table-bordered table-striped">
<tr>
<td>Fill<br><i>esri_layouts_disabledColorGallery</i> 
                    <br>Fill color of the layout elements (disabled color gallery).
                    <i></i></td > 
</tr>
<tr>
<td>Fill<br><i>esri_layouts_fillColorGallery</i> 
                    <br>Fill color of the layout elements.
                    <i></i></td > 
</tr>
<tr>
<td>Line<br><i>esri_layouts_lineColorGallery</i> 
                    <br>Outline color of the layout elements.
                    <i></i></td > 
</tr>
<tr>
<td>Size & Position<br><i>esri_layouts_sizeAndPositionControl</i> 
                    
                    <br>Condition: <i>esri_layouts_selectedElementsNotPartsCondition</i></td > 
</tr>
<tr>
<td>Color<br><i>esri_layouts_textColorGallery</i> 
                    <br>Text color of the layout elements.
                    <i></i></td > 
</tr>
<tr>
<td>Font<br><i>esri_layouts_textSymbolFontControl</i> 
                    <br>Choose font for an element in the layout.
                    <i></i></td > 
</tr>
</table>
<h4><a id="mapping">Mapping</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Append Options<br><i>esri_mapping_animationAppendControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Keyframe Edit<br><i>esri_mapping_animationKeyframeControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Overlay Options<br><i>esri_mapping_animationOverlayControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Animation Playback<br><i>esri_mapping_animationPlaybackControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Current Range<br><i>esri_mapping_currentRangeControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Current Time<br><i>esri_mapping_currentTimeControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Full Range<br><i>esri_mapping_fullRangeControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Full Time<br><i>esri_mapping_fullTimeControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Font<br><i>esri_mapping_labelClassFontControl</i> 
                    <br>Set the font for the current label class
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassInBeyondComboBox"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td>
<td>In Beyond<br><i>esri_mapping_labelClassInBeyondComboBox</i> 
                    <br>Maximum scale for label class
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Label Class<br><i>esri_mapping_labelClassNameComboBox</i> 
                    <br>Select label class
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassOutBeyondComboBox"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td>
<td>Out Beyond<br><i>esri_mapping_labelClassOutBeyondComboBox</i> 
                    <br>Minimum scale for label class
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Set color for current label class<br><i>esri_mapping_labelTextSymbolColorPicker</i> 
                    <br>Set text symbol color for current label class
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Brightness<br><i>esri_mapping_layerBrightness</i> 
                    
                    <br>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Contrast<br><i>esri_mapping_layerContrast</i> 
                    
                    <br>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Gamma<br><i>esri_mapping_layerGamma</i> 
                    <br>Adjust gamma transformation
                    <br>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerInBeyondComboBox"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMax16.png"></span></td>
<td>In Beyond<br><i>esri_mapping_layerInBeyondComboBox</i> 
                    <br>Maximum scale for layer
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerMasking"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerMasking32.png"></span></td>
<td>Masking<br><i>esri_mapping_layerMasking</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerOutBeyondComboBox"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleMin16.png"></span></td>
<td>Out Beyond<br><i>esri_mapping_layerOutBeyondComboBox</i> 
                    <br>Minimum scale for layer
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Transparency<br><i>esri_mapping_layerTransparency</i> 
                    <br>Set transparency for layer
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Range Playback<br><i>esri_mapping_rangePlaybackSpeedControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Range Step<br><i>esri_mapping_rangeStepControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Compression<br><i>esri_mapping_rasterLayerCompression</i> 
                    
                    <br>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>DRA<br><i>esri_mapping_rasterStretchDRA</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Snapping<br><i>esri_mapping_snappingSplitButton</i> 
                    <br>Expand Snapping to show Snap Modes
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Time Playback<br><i>esri_mapping_TimePlaybackSpeedControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Time Snapping<br><i>esri_mapping_timeSnappingControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Time Step<br><i>esri_mapping_TimeStepControl</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Time Zone<br><i>esri_mapping_timeZoneControl</i> 
                    
                    <i></i></td > 
</tr>
</table>

