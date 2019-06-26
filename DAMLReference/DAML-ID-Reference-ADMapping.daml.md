```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/23/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```


Click this link to view [ADMapping.daml](../blob/master/DAML/ADMapping.daml.xml).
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

<h2><a id="controls">controls</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="button">button</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Calculation Rule
ID: esri_attributeRulesView_AddCalculationRuleButton
Condition: esri_mapping_attributeRulesView_editable

Name: Constraint Rule
ID: esri_attributeRulesView_AddConstraintRuleButton
Condition: esri_mapping_attributeRulesView_editable

Name: Validation Rule
ID: esri_attributeRulesView_AddValidationRuleButton
Condition: esri_mapping_attributeRulesView_editable

Name: Contingent Values
ID: esri_attributeRulesView_contingentValuesButton
Condition: esri_mapping_attributeRulesPane

Name: Delete Rule
ID: esri_attributeRulesView_deleteRuleButton
Condition: esri_mapping_attributeRulesView_rulesSelected

Name: Disable Rule
ID: esri_attributeRulesView_disableRuleButton
Condition: esri_mapping_attributeRulesView_enabled

Name: Domains
ID: esri_attributeRulesView_domainsButton
Condition: esri_mapping_attributeRulesPane

Name: Enable Rule
ID: esri_attributeRulesView_enableRuleButton
Condition: esri_mapping_attributeRulesView_disabled

Name: Export Rules
ID: esri_attributeRulesView_exportRuleButton
Condition: esri_mapping_attributeRulesView_canExport

Name: Field Groups
ID: esri_attributeRulesView_fieldGroupsButton
Condition: esri_mapping_attributeRulesPane

Name: Fields
ID: esri_attributeRulesView_fieldsButton
Condition: esri_mapping_attributeRulesPane

Name: Import Rules
ID: esri_attributeRulesView_importRuleButton
Condition: esri_mapping_attributeRulesView_editable

Name: Save
ID: esri_attributeRulesView_saveRulesButton
Condition: esri_mapping_attributeRules_hasEditsCondition

Name: Subtypes
ID: esri_attributeRulesView_subtypesButton
Condition: esri_mapping_attributeRulesPane

Name: Attribute Rules
ID: esri_contingentvaluesview_attributeRulesButton
Condition: esri_mapping_designview_canOpenAttributeRules

Name: Save
ID: esri_contingentValuesView_commitButton
Condition: esri_mapping_contingentValues_hasEditsCondition

Name: Domains
ID: esri_contingentvaluesview_domainsButton
Condition: esri_mapping_contingentValuesPane

Name: Field Groups
ID: esri_contingentvaluesview_fieldGroupsButton
Condition: esri_mapping_contingentValuesPane

Name: Fields
ID: esri_contingentvaluesview_fieldsButton
Condition: esri_mapping_contingentValuesPane

Name: New
ID: esri_contingentValuesView_newContingentValueButton
Condition: esri_mapping_contingentValues_canAddContingentValuesCondition

Name: Retire Value
ID: esri_contingentValuesView_retireContingentValue
Condition: esri_mapping_contingentValues_canRetireValuesCondition

Name: Subtypes
ID: esri_contingentvaluesview_subtypesButton
Condition: esri_mapping_contingentValuesView_canOpenSubtypesCondition

Name: Toggle Code/Description
ID: esri_contingentValuesView_toggleCodeDescription

Name: Toggle Value IDs
ID: esri_contingentValuesView_toggleIDs

Name: Save
ID: esri_domainview_commitButton
Condition: esri_mapping_domainsView_hasEditsCondition

Name: New Domain
ID: esri_domainview_createnewdomainButton
Condition: esri_mapping_domainsView_canEditDomainsCondition

Name: Select All In Layer
ID: esri_editing_selectAllInLayer
Condition: esri_mapping_mapPane

Name: Save
ID: esri_fieldsview_commitButton
Condition: esri_mapping_fieldsView_hasEditsCondition

Name: New Field
ID: esri_fieldsview_createnewfieldButton
Condition: esri_mapping_fieldsView_canAdd

Name: Attribute Rules
ID: esri_fieldview_attributeRulesButton
Condition: esri_mapping_designview_canOpenAttributeRules

Name: Contingent Values
ID: esri_fieldview_contingentvaluesButton
Condition: esri_mapping_fieldsView_canOpenContingentValues

Name: Domains
ID: esri_fieldview_domainsButton
Condition: esri_mapping_fieldsView_canOpenDomains

Name: Field Groups
ID: esri_fieldview_fieldGroupsButton
Condition: esri_mapping_fieldsView_canFieldGroups

Name: Subtypes
ID: esri_fieldview_subtypesButton
Condition: esri_mapping_fieldsView_canOpenSubtypes

Name: Add Archive
ID: esri_mapping_addArchiveTableButton
Condition: esri_mapping_mapMemberSelectedIsArchiveEnabledCondition

Name: Add To Selection
ID: esri_mapping_addCandidateToSelection

Name: Add System Style
ID: esri_mapping_addCoreStyleButton

Name: Add custom...
ID: esri_mapping_addCustomRasterProcessingTemplateButton

Name: Add Style
ID: esri_mapping_addCustomStyleButton

Name: Add Data
ID: esri_mapping_addDataButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Add Data
ID: esri_mapping_addDataToGroupLayerButton
Condition: esri_mapping_singleGroupLayerSelectedCondition

Name: From File
ID: esri_mapping_addFromFileButton
Condition: esri_mapping_openProjectCondition

Name: Add Error Layers
ID: esri_mapping_addGDBErrorTablesButton
Condition: esri_mapping_mapMemberSelectedSupportsGdbValidationCondition

Name: Add To Map
ID: esri_mapping_addSelectedRastersToViewButton

Name: Add to Favorites
ID: esri_mapping_addToFavoritesButton

Name: Adjustable
ID: esri_mapping_adjustableAppendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Movie
ID: esri_mapping_animationExportButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Lock View Size
ID: esri_mapping_animationLockViewSizeButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Overlay Properties
ID: esri_mapping_animationOverlayPropertiesButton

Name: Preview
ID: esri_mapping_animationPreviewButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Remove
ID: esri_mapping_animationRemoveTrack
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Timeline
ID: esri_mapping_animationTimelineButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Annotate Selected Features
ID: esri_mapping_annotateSelectedButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Append
ID: esri_mapping_appendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Attach to Camera
ID: esri_mapping_attachSlicePlaneToCameraButton

Name: Auto-complete
ID: esri_mapping_autoCompleteProfileButton

Name: Summary Statistics
ID: esri_mapping_binningStatsButton
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Bring Forward
ID: esri_mapping_bringForwardButton

Name: Bring To Front
ID: esri_mapping_bringToFrontButton

Name: Import
ID: esri_mapping_browseThumbnailButton
Condition: esri_mapping_mapPane

Name: Change Moment
ID: esri_mapping_changeTimeButton
Condition: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition

Name: Change Version
ID: esri_mapping_changeVersionButton
Condition: esri_mapping_dataSourceSelectedIsValidForChangeVersionCondition

Name: Clear All
ID: esri_mapping_clearInteractiveAnalysisButton
Condition: esri_mapping_ViewingMode3DCondition

Name: Clear Selection
ID: esri_mapping_clearLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Clear Reference Scale
ID: esri_mapping_ClearMapReferenceScale

Name: Clear
ID: esri_mapping_clearSelectionButton
Condition: esri_mapping_mapPane

Name: Clear
ID: esri_mapping_clearSelectionLasPointsButton
Condition: esri_mapping_mapPane

Name: Clear
ID: esri_mapping_clearTableRecordSelection
Condition: esri_mapping_allOidTablesSelectedCondition

Name: Constraints
ID: esri_mapping_constraintsOnButton
Condition: esri_mapping_mapPane

Name: To Basemap
ID: esri_mapping_convertToBasemapButton
Condition: esri_mapping_MapConvertCondition

Name: To Global Scene
ID: esri_mapping_convertToGlobalSceneButton
Condition: esri_mapping_MapConvertCondition

Name: To Local Scene
ID: esri_mapping_convertToLocalSceneButton
Condition: esri_mapping_MapConvertCondition

Name: To Map
ID: esri_mapping_convertToMapButton
Condition: esri_mapping_MapConvertCondition

Name: Copy Coordinates
ID: esri_mapping_copyCoordinates
Condition: esri_mapping_mapPane

Name: DD
ID: esri_mapping_copyDDButton
Condition: esri_mapping_mapPane

Name: DDM
ID: esri_mapping_copyDDMButton
Condition: esri_mapping_mapPane

Name: DMS
ID: esri_mapping_copyDMSButton
Condition: esri_mapping_mapPane

Name: MGRS
ID: esri_mapping_copyMGRSButton
Condition: esri_mapping_mapPane

Name: Copy Records
ID: esri_mapping_copyRecordsButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Copy
ID: esri_mapping_copySelectedElevationSourcesButton
Condition: esri_mapping_ElevationSourceSelectedCondition

Name: Copy
ID: esri_mapping_copySelectedElevationSurfaceButton
Condition: esri_mapping_IsGroundSurfaceSelectedCondition

Name: Copy
ID: esri_mapping_copySelectedLayersButton
Condition: esri_mapping_canCopySelectedLayersCondition

Name: Copy
ID: esri_mapping_copyStyleItemButton

Name: USNG
ID: esri_mapping_copyUSNGButton
Condition: esri_mapping_mapPane

Name: UTM
ID: esri_mapping_copyUTMButton
Condition: esri_mapping_mapPane

Name: New Bookmark...
ID: esri_mapping_createBookmark

Name: New Mosaic
ID: esri_mapping_createMosaicDatasetButton

Name: New Version
ID: esri_mapping_createNewVersionButton
Condition: esri_mapping_itemSelectedIsVersionableAndNoEditsAndNotBranchClientServerCondition

Name: New Filter
ID: esri_mapping_createObject3DRenderingFilter

Name: Make Layer From Selected Features
ID: esri_mapping_createSelectionLayerButton
Condition: esri_mapping_mapPane

Name: Layer From Selection
ID: esri_mapping_createSelectionLayerButton_Ribbon
Condition: esri_mapping_mapPane

Name: Create Surfaces From Sources
ID: esri_mapping_createSurfacesFromSourcesButton

Name: Create Thumbnail
ID: esri_mapping_createThumbnail

Name: Create
ID: esri_mapping_createThumbnailButton
Condition: esri_mapping_mapPane

Name: Custom
ID: esri_mapping_customBandCombinationButton

Name: Delete Cut And Fill
ID: esri_mapping_CutFillDeleteButton

Name: Move Cut And Fill
ID: esri_mapping_CutFillMoveButton

Name: Tilt Cut And Fill
ID: esri_mapping_CutFillRotateButton

Name: Cut
ID: esri_mapping_cutStyleItemButton

Name: Delete All Inactive Filters
ID: esri_mapping_deleteAllObject3DRenderingFilters

Name: Delete
ID: esri_mapping_deleteInteractiveAnalysisButton

Name: Delete
ID: esri_mapping_deleteStyleItemButton

Name: Depth Priority
ID: esri_mapping_depthPriorityButton

Name: Configure Pop-ups
ID: esri_mapping_designPopupsButton
Condition: esri_mapping_singleMapMemberSelectedCondition

Name: Disable Pop-ups
ID: esri_mapping_disablePopupsButton

Name: Edge Snapping
ID: esri_mapping_edgeSnappingButton
Condition: esri_mapping_mapPane

Name: Element Snapping
ID: esri_mapping_elementSnappingButton
Condition: esri_mapping_layoutPane

Name: Add
ID: esri_mapping_enableAnimationButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Binning
ID: esri_mapping_enableBinningButton
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Eye-Dome Lighting
ID: esri_mapping_enableEyeDomeLightingButton
Condition: esri_mapping_EDLEnabledCondition

Name: Enable Lighting
ID: esri_mapping_enableLightingButton

Name: Locked Ranges
ID: esri_mapping_enableLockedRangesButton

Name: Enable Pop-ups
ID: esri_mapping_enablePopupsButton

Name: Active Range
ID: esri_mapping_enableRangeButton
Condition: esri_mapping_rangeEnabledCondition

Name: Time
ID: esri_mapping_enableTimeButton
Condition: esri_mapping_timeEnabledCondition

Name: End Snapping
ID: esri_mapping_endSnappingButton
Condition: esri_mapping_mapPane

Name: Explore
ID: esri_mapping_exploreContext
Condition: esri_mapping_mapPane

Name: Export Bookmarks...
ID: esri_mapping_exportBookmarksToFile
Condition: esri_mapping_activeMapHasBookmarksCondition

Name: Extruded Path and Keyframes
ID: esri_mapping_extrudedPathFeedbackButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Variables
ID: esri_mapping_filterByVariablesButton

Name: Fixed
ID: esri_mapping_fixedAppendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Fixed Zoom In
ID: esri_mapping_fixedZoomInButton

Name: Fixed Zoom Out
ID: esri_mapping_fixedZoomOutButton

Name: Flash placemark
ID: esri_mapping_flashSelectedKMLPlacemarks

Name: Ground to Grid Corrections
ID: esri_mapping_g2gOnButton
Condition: esri_mapping_mapPane

Name: Close Georeference
ID: esri_mapping_georeference_CloseSessionButton

Name: Elevate To Ground
ID: esri_mapping_georeference_ElevateToGroundButton

Name: Import
ID: esri_mapping_georeference_LoadControlPointsButton

Name: Move To Display
ID: esri_mapping_georeference_MoveToDisplayButton

Name: Reset
ID: esri_mapping_georeference_ResetButton

Name: Save As New
ID: esri_mapping_georeference_SaveAsButton

Name: Save
ID: esri_mapping_georeference_SaveButton

Name: Save To Workspace
ID: esri_mapping_georeference_SaveToWorkspaceButton

Name: Georeference
ID: esri_mapping_georeferenceing_StartSessionButton

Name: GIS Server
ID: esri_mapping_GISServerButton
Condition: esri_mapping_openProjectCondition

Name: Global
ID: esri_mapping_globe3DViewButton
Condition: esri_mapping_mapPane

Name: Go To XY
ID: esri_mapping_gotoXYControl
Condition: esri_mapping_pane_core

Name: Grid
ID: esri_mapping_gridOnButton
Condition: esri_mapping_mapPane

Name: Group
ID: esri_mapping_groupSelectedLayersButton
Condition: esri_mapping_CanGroupSelectedLayersCondition

Name: Guide Snapping
ID: esri_mapping_guideSnappingButton
Condition: esri_mapping_layoutPane

Name: Hide Selection
ID: esri_mapping_hideSelectedFeaturesButton

Name: Historical Moments
ID: esri_mapping_historicalViewButton
Condition: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition

Name: Hop
ID: esri_mapping_hopAppendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Ignore Range
ID: esri_mapping_ignoreBookmarkRange

Name: Ignore Time
ID: esri_mapping_ignoreBookmarkTime

Name: Import Bookmarks...
ID: esri_mapping_importBookmarksFromFile

Name: Import
ID: esri_mapping_importFileStyleButton

Name: Add Style
ID: esri_mapping_importFileStylxButton

Name: Add Style
ID: esri_mapping_importPortalStylxButton

Name: Import
ID: esri_mapping_importStyleButton

Name: Import Style
ID: esri_mapping_importStyleRibbonButton

Name: Import Thumbnail
ID: esri_mapping_importThumbnail

Name: Visible Layers
ID: esri_mapping_infoAllLayersButton
Condition: esri_mapping_mapPane

Name: Configure Infographics
ID: esri_mapping_infographicSettingsButton
Condition: esri_mapping_infographic_signedIn_condition

Name: No Pop-ups
ID: esri_mapping_infoNoneButton
Condition: esri_mapping_mapPane

Name: Selectable Layers
ID: esri_mapping_infoSelectableLayersButton
Condition: esri_mapping_mapPane

Name: Selected in Contents
ID: esri_mapping_infoSelectedTOCButton
Condition: esri_mapping_mapPane

Name: Topmost Layer
ID: esri_mapping_infoTopmostLayerButton
Condition: esri_mapping_mapPane

Name: Intersection Snapping
ID: esri_mapping_intersectionSnappingButton
Condition: esri_mapping_mapPane

Name: Keyframes
ID: esri_mapping_keyFeedbackButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Path and Keyframes
ID: esri_mapping_keyPathFeedbackButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Abbreviation Dictionaries...
ID: esri_mapping_labelAbbreviationDictionariesButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Clear Limits
ID: esri_mapping_labelClassClearScalesButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Copy
ID: esri_mapping_labelClassCopyButton
Condition: esri_mapping_singleLabelClassSelectedCondition

Name: Create Label Class...
ID: esri_mapping_labelClassCreateButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Create Label Classes From Symbology...
ID: esri_mapping_labelClassCreateFromSymbologyButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Create...
ID: esri_mapping_labelClassCreateSelectedButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Expression
ID: esri_mapping_labelClassExpressionButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Expression
ID: esri_mapping_labelClassPasteExpressionButton

Name: All Properties
ID: esri_mapping_labelClassPasteLabelClassButton

Name: Placement Properties
ID: esri_mapping_labelClassPasteLabelingPropsButton

Name: SQL Query
ID: esri_mapping_labelClassPasteSQLQueryButton

Name: Text Symbol Properties
ID: esri_mapping_labelClassPasteTextSymbolButton

Name: Visibility Range
ID: esri_mapping_labelClassPasteVisibilityRangeButton

Name: Labeling Properties...
ID: esri_mapping_labelClassPropertiesButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Remove All But This
ID: esri_mapping_labelClassRemoveAllButThisButton
Condition: esri_mapping_singleLabelClassSelectedCondition

Name: Remove Label Class
ID: esri_mapping_labelClassRemoveButton
Condition: esri_mapping_singleLabelClassSelectedCondition

Name: Remove
ID: esri_mapping_labelClassRemoveSelectedButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Rename Label Class...
ID: esri_mapping_labelClassRenameButton
Condition: esri_mapping_singleLabelClassSelectedCondition

Name: SQL Query
ID: esri_mapping_labelClassSQLQueryButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Convert Labels To Annotation...
ID: esri_mapping_labelConvertLabelsToAnnoMenuButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Convert To Annotation
ID: esri_mapping_labelConvertLabelsToAnnoRibbonButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Convert Labels To Annotation...
ID: esri_mapping_labelConvertLayerLabelsToAnnoMenuButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Use Maplex Label Engine
ID: esri_mapping_labelEngineButton
Condition: esri_mapping_mapPane

Name: Draft Quality
ID: esri_mapping_labelEngineQualityButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Label
ID: esri_mapping_labelFeatureLayerEnableButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Key Numbering...
ID: esri_mapping_labelKeyNumberingButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Label
ID: esri_mapping_labelKMLLayerEnableButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Pause
ID: esri_mapping_labelPauseButton

Name: Priorities...
ID: esri_mapping_labelPriorityRankingButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Label
ID: esri_mapping_labelSceneLayerEnableButton
Condition: esri_mapping_labeledSceneLayerSelectedCondition

Name: Summary...
ID: esri_mapping_labelSummaryRankingButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Shrink Font
ID: esri_mapping_labelTextSymbolDecreaseSizeButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Grow Font
ID: esri_mapping_labelTextSymbolIncreaseSizeButton
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Labels to Annotation
ID: esri_mapping_labelToAnnotationButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: View Unplaced
ID: esri_mapping_labelViewUnplacedButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Weights...
ID: esri_mapping_labelWeightRankingButton
Condition: esri_mapping_mapViewingMode2DCondition

Name: Clear Limits
ID: esri_mapping_layerClearScalesButton

Name: Display Filters
ID: esri_mapping_layerDisplayFilters
Condition: esri_mapping_FeatureLayerIn2DMapCondition

Name: Enable flicker for layer
ID: esri_mapping_layerFlickerButton

Name: Linear
ID: esri_mapping_linearAppendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Line of Sight Properties
ID: esri_mapping_lineOfSightPropertiesButton

Name: Clear Feature Cache
ID: esri_mapping_localFeatureCacheClearCache
Condition: esri_mapping_allOidTablesSelectedCondition

Name: Cache Features
ID: esri_mapping_localFeatureCacheFillCache
Condition: esri_mapping_allOidTablesSelectedCondition

Name: What's here?
ID: esri_mapping_locateReverseGeocode
Condition: esri_mapping_locateProvidersReadyToUseWithMap

Name: Lock To Selection
ID: esri_mapping_lockToSelectedRastersButton

Name: Make this the only selectable layer
ID: esri_mapping_makeOnlySelectableLayerButton
Condition: esri_mapping_singleBasicFeatureLayerSelectedCondition

Name: Make this the only snappable layer
ID: esri_mapping_makeOnlySnappableLayerButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Manage
ID: esri_mapping_ManageStyleButton

Name: Map
ID: esri_mapping_map2DViewButton
Condition: esri_mapping_mapPane

Name: Export To File...
ID: esri_mapping_mapContextMenu_ExportMap

Name: Open
ID: esri_mapping_mapContextMenuContainmentViewButton

Name: To Map
ID: esri_mapping_mapContextMenuConvertStereoMapTo2DMapButton

Name: To Local Scene
ID: esri_mapping_mapContextMenuConvertStereoMapTo3DLocalSceneButton

Name: To Global Scene
ID: esri_mapping_mapContextMenuConvertStereoMapTo3DSceneButton

Name: To Map
ID: esri_mapping_mapContextMenuConvertTo2DButton

Name: To Global Scene
ID: esri_mapping_mapContextMenuConvertTo3DButton

Name: To Basemap
ID: esri_mapping_mapContextMenuConvertToBasemapButton

Name: To Local Scene
ID: esri_mapping_mapContextMenuConvertToLocalSceneButton

Name: To Map
ID: esri_mapping_mapContextMenuConvertToMapButton

Name: Open Global View
ID: esri_mapping_mapContextMenuGlobe3DViewButton

Name: Open
ID: esri_mapping_mapContextMenuMap2DViewButton

Name: Open
ID: esri_mapping_mapContextMenuNetworkDiagramViewButton

Name: Delete
ID: esri_mapping_mapContextMenuRemoveButton

Name: Open Local View
ID: esri_mapping_mapContextMenuScene3DViewButton

Name: Open
ID: esri_mapping_mapContextMenuStereoMapViewButton

Name: Properties
ID: esri_mapping_mapPropertiesButton
Condition: esri_mapping_mapSelectedCondition

Name: Midpoint Snapping
ID: esri_mapping_midpointSnappingButton
Condition: esri_mapping_mapPane

Name: Zoom To
ID: esri_mapping_moveCameraToInteractiveAnalysisButton

Name: Move to...
ID: esri_mapping_moveToInteractiveAnalysisButton

Name: Go to camera position
ID: esri_mapping_moveToKMLNode

Name: Navigator
ID: esri_mapping_navigationControl
Condition: esri_mapping_pane_core

Name: Navigation Options
ID: esri_mapping_navigationOptionsButton

Name: New Group Layer
ID: esri_mapping_new2DGroupLayerButton

Name: New Group Layer
ID: esri_mapping_new3DGroupLayerButton

Name: New Basemap
ID: esri_mapping_newBasemapButton
Condition: esri_mapping_openProjectCondition

Name: Color
ID: esri_mapping_newColor

Name: Color Scheme
ID: esri_mapping_newColorScheme

Name: Dimension Style
ID: esri_mapping_newDimensionStyle

Name: Add Elevation Source
ID: esri_mapping_newElevationSourceButton

Name: Add Elevation Surface
ID: esri_mapping_newElevationSurfaceButton

Name: New Group Layer
ID: esri_mapping_newGroupLayerButton
Condition: esri_mapping_CanAddGroupLayerCondition

Name: Line Symbol
ID: esri_mapping_newLineSymbol

Name: New Local Scene
ID: esri_mapping_newLocalSceneButton
Condition: esri_mapping_openProjectCondition

Name: New Map
ID: esri_mapping_newMapButton
Condition: esri_mapping_openProjectCondition

Name: Maplex Label Placement
ID: esri_mapping_newMaplexLabelPlacement

Name: Mesh Symbol
ID: esri_mapping_newMeshSymbol

Name: New Mobile Style
ID: esri_mapping_newMobileStyleButton

Name: Point Symbol
ID: esri_mapping_newPointSymbol

Name: Polygon Symbol
ID: esri_mapping_newPolygonSymbol

Name: New Global Scene
ID: esri_mapping_newSceneButton
Condition: esri_mapping_openProjectCondition

Name: Standard Label Placement
ID: esri_mapping_newStandardLabelPlacement

Name: New Stereo Map
ID: esri_mapping_newStereoMapButton
Condition: esri_mapping_openProjectAndHasIAELicCondition

Name: New Style
ID: esri_mapping_newStyleButton

Name: New
ID: esri_mapping_newStyleItemInCurrentClass

Name: Text Symbol
ID: esri_mapping_newTextSymbol

Name: Next Extent
ID: esri_mapping_nextExtentButton

Name: Remove
ID: esri_mapping_offlineRemoveButton
Condition: esri_mapping_mapHasAtLeastOneSyncableLayerCondition

Name: Sync
ID: esri_mapping_offlineSyncButton
Condition: esri_mapping_mapHasAtLeastOneSyncableLayerCondition

Name: Build Definition Query
ID: esri_mapping_openDefQueryButton
Condition: esri_mapping_queryDefSupportedSingleLayerSelectedCondition

Name: Share and Download Options
ID: esri_mapping_openLocationOptionsButton

Name: Range
ID: esri_mapping_openRangeDefinitionPageButton
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

ID: esri_mapping_openRasterMosaicRulePageButton
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

ID: esri_mapping_openRasterProcessingTemplatesPageButton
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

Name: Selection Options
ID: esri_mapping_openSelectionOptionsButton

Name: Add Web Map
ID: esri_mapping_openWebMapFromFileButton
Condition: esri_mapping_openProjectCondition

Name: Pan To
ID: esri_mapping_panToCandidateLocation

Name: Pan To Selection
ID: esri_mapping_panToLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Pan to node
ID: esri_mapping_panToSelectedKMLFeatures

Name: Pan To Selection
ID: esri_mapping_panToSelectionButton

Name: Paste
ID: esri_mapping_PasteElevationSurfaceButton
Condition: esri_mapping_PasteElevationSurfacesSelectedCondition

Name: Paste
ID: esri_mapping_pasteLayersIntoGroupButton
Condition: esri_mapping_pasteLayersIntoGroupCondition

Name: Paste
ID: esri_mapping_pasteLayersIntoMapButton
Condition: esri_mapping_pasteLayersIntoMapCondition

Name: Paste
ID: esri_mapping_pasteSourcesIntoSurfaceButton
Condition: esri_mapping_PasteElevationSourceSelectedCondition

Name: Paste
ID: esri_mapping_pasteStyleItemButton

Name: Path
ID: esri_mapping_pathFeedbackButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Label Placement Properties
ID: esri_mapping_placementPropertiesButton

Name: Point Snapping
ID: esri_mapping_pointSnappingButton
Condition: esri_mapping_mapPane

Name: Previous Extent
ID: esri_mapping_prevExtentButton

Name: Finish Profile
ID: esri_mapping_ProfileFinishButton

Name: Move Away
ID: esri_mapping_ProfileMoveAwayButton

Name: Move and Rotate Profile
ID: esri_mapping_ProfileMoveRotateButton

Name: Move Towards
ID: esri_mapping_ProfileMoveTowardsButton

Name: Scale Profile
ID: esri_mapping_ProfileScaleButton

Name: Settings
ID: esri_mapping_projectSettingsButton
Condition: esri_mapping_openProjectCondition

Name: Background
ID: esri_mapping_rasterBackground

Name: Clear
ID: esri_mapping_rasterClearLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Stretch Type
ID: esri_mapping_rasterLayerHistogramButton

Name: Symbology
ID: esri_mapping_rasterLayerSymbologyButton
Condition: esri_mapping_allRasterLayersSelectedCondition

Name: Zoom To Source Resolution
ID: esri_mapping_rasterMnuViewOneToOne

Name: All
ID: esri_mapping_rasterSelectAllLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: North Up
ID: esri_mapping_rasterViewNorthUp

Name: Top Up
ID: esri_mapping_rasterViewTopUp

Name: Refresh
ID: esri_mapping_refreshKMLLayerButton

Name: Remove
ID: esri_mapping_removeBandCombinationButton

Name: Remove
ID: esri_mapping_RemoveElevationSourceButton

Name: Remove
ID: esri_mapping_RemoveElevationSurfaceButton
Condition: esri_mapping_IsGroundSurfaceSelectedCondition

Name: Remove Pop-up Source
ID: esri_mapping_removePopupSourceButton

Name: Remove
ID: esri_mapping_removeSelectedLayersButton
Condition: esri_mapping_canRemoveSelectedLayersCondition

Name: Remove
ID: esri_mapping_removeSelectedStandaloneTablesButton

Name: Remove
ID: esri_mapping_removeSelectedStandaloneVideosButton

Name: Deselect overviews
ID: esri_mapping_reselectPrimaryButton

Name: Rotate to...
ID: esri_mapping_rotateToInteractiveAnalysisButton

Name: Save to Style
ID: esri_mapping_saveToStyleButton

Name: Local
ID: esri_mapping_scene3DViewButton
Condition: esri_mapping_mapPane

Name: Planar Navigation
ID: esri_mapping_screenPlanePanButton
Condition: esri_mapping_ViewingMode3DCondition

Name: Select All
ID: esri_mapping_selectAllLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Select All
ID: esri_mapping_selectAllSceneLayerSelectionButton
Condition: esri_mapping_selectionSupportedSceneLayersSelectedCondition

Name: All
ID: esri_mapping_selectAllTableRecordsButton
Condition: esri_mapping_allOidTablesSelectedCondition

Name: Select Features
ID: esri_mapping_selectContext
Condition: esri_mapping_mapPane

Name: Properties
ID: esri_mapping_selectedAnnotationSubLayerPropertiesButton
Condition: esri_mapping_onlyAnnotationSubLayersSelectedCondition

Name: Properties
ID: esri_mapping_selectedBinningLayerPropertiesButton
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Properties
ID: esri_mapping_selectedElevationSourcePropertiesButton

Name: Attribute Rules
ID: esri_mapping_selectedLayerAttributeRulesViewButton
Condition: esri_mapping_selectionSupportsAttributeRulesView

Name: Contingent Values
ID: esri_mapping_selectedLayerContingentValuesViewButton
Condition: esri_mapping_selectionSupportsContingentValues

Name: Domains
ID: esri_mapping_selectedLayerDomainsViewButton
Condition: esri_mapping_selectionSupportsDesignViewDomains

Name: Field Groups
ID: esri_mapping_selectedLayerFieldsGroupDialogButton
Condition: esri_mapping_selectionSupportsDesignViewDomains

Name: Fields
ID: esri_mapping_selectedLayerFieldsViewButton
Condition: esri_mapping_selectionSupportsDesignView

Name: Properties
ID: esri_mapping_selectedLayerPropertiesButton
Condition: esri_mapping_layerSelectedCondition

Name: Subtypes
ID: esri_mapping_selectedLayerSubtypesViewButton
Condition: esri_mapping_selectionSupportsDesignViewSubtypes

Name: Symbology
ID: esri_mapping_selectedLayerSymbologyButton
Condition: esri_mapping_LayersWithSymbologySelectedCondition

Name: Properties
ID: esri_mapping_selectedTablePropertiesButton
Condition: esri_mapping_standaloneTableSelectedCondition

Name: Properties
ID: esri_mapping_selectedVideoPropertiesButton
Condition: esri_mapping_standaloneVideoSelectedCondition

Name: Select Features
ID: esri_mapping_selectLasPointsContext
Condition: esri_mapping_mapPane

Name: Select Visible Features
ID: esri_mapping_selectVisibleLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Visible
ID: esri_mapping_selectVisibleRastersButton

Name: Send Backward
ID: esri_mapping_sendBackwardButton

Name: Send To Back
ID: esri_mapping_sendToBackButton

Name: Set Reference Scale
ID: esri_mapping_SetMapReferenceScale

Name: Set Pop-up Source
ID: esri_mapping_setPopupSourceButton

Name: Show Descriptions
ID: esri_mapping_showBookmarkDescription

Name: Manage Bookmarks
ID: esri_mapping_showBookmarksWindow

Name: Show Details
ID: esri_mapping_showCandidateDetails

Name: Data Source
ID: esri_mapping_showDataSourceTOC

Name: Drawing Order
ID: esri_mapping_showDrawingOrderTOC

Name: Show Hidden
ID: esri_mapping_showHiddenFeaturesButton

Name: Perspective Imagery
ID: esri_mapping_showImageSpaceItemsTOC

Name: Show Pop-up
ID: esri_mapping_showKMLPopup

Name: Labeling
ID: esri_mapping_showLabelingTOC

Name: Symbology
ID: esri_mapping_showLayerBinsSymbologyDockPane
Condition: esri_mapping_EnableDrawingCondition

Name: Symbology
ID: esri_mapping_showLayerSymbologyDockPane
Condition: esri_mapping_EnableDrawingCondition

Name: Locate
ID: esri_mapping_showLocateDockPane
Condition: esri_mapping_locateProvidersReadyToUseWithMap

Name: Ortho Mapping
ID: esri_mapping_showOrthoMappingTOC

Name: Symbology
ID: esri_mapping_showPointCloudLayerSymbologyDockPane

Name: Project
ID: esri_mapping_showProjectDockPane
Condition: esri_mapping_openProjectCondition

Name: Selection
ID: esri_mapping_showSelectionTOC

Name: Snapping
ID: esri_mapping_showSnappingTOC

Name: Properties
ID: esri_mapping_singleSelectedLayerPropertiesButton
Condition: esri_mapping_singleLayerSelectedCondition

Name: Slice Properties
ID: esri_mapping_sliceBoxPropertiesButton

Name: Slice Properties
ID: esri_mapping_sliceCylinderPropertiesButton

Name: Delete Slice
ID: esri_mapping_SliceDeleteButton

Name: Move Slice
ID: esri_mapping_SliceMoveButton

Name: Move and Rotate Slice
ID: esri_mapping_SliceMoveRotateButton

Name: Accept Slice
ID: esri_mapping_SliceOkButton

Name: Slice Properties
ID: esri_mapping_sliceRectPropertiesButton

Name: Rotate Slice
ID: esri_mapping_SliceRotateButton

Name: Scale Slice
ID: esri_mapping_SliceScaleButton

Name: Slice Properties
ID: esri_mapping_sliceSpherePropertiesButton

Name: Snapping
ID: esri_mapping_snappingOnButton
Condition: esri_mapping_mapPane

Name: Snapping Options
ID: esri_mapping_snappingOptionsButton
Condition: esri_mapping_mapPane

Name: Interactive Analysis
ID: esri_mapping_startInteractiveAnalysisButton
Condition: esri_mapping_ViewingMode3DCondition

Name: Stepped
ID: esri_mapping_steppedAppendTransitionButton
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Discard Observations
ID: esri_mapping_streamingDataDiscardObservationsButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

ID: esri_mapping_streamingDataPropertiesButton
Condition: esri_mapping_streamLayerSelectedCondition

Name: Start Stream
ID: esri_mapping_streamingDataStartStreamButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Stop Stream
ID: esri_mapping_streamingDataStopStreamButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: By Category
ID: esri_mapping_styleSortByCategory

Name: By ID
ID: esri_mapping_styleSortByID

Name: By Name
ID: esri_mapping_styleSortByName

Name: Remove
ID: esri_mapping_StyleUnreferenceButton

Name: Switch Selection
ID: esri_mapping_switchLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Switch
ID: esri_mapping_switchTableRecordSelection
Condition: esri_mapping_allOidTablesSelectedCondition

Name: Symbol Layers
ID: esri_mapping_symbolLayersButton
Condition: esri_mapping_only2DFeatureLayersSelectedCondition

Name: Center And Scale
ID: esri_mapping_syncCenterAndScaleButton

Name: Center
ID: esri_mapping_syncCenterButton

Name: None
ID: esri_mapping_syncNoCenterButton

Name: Sync
ID: esri_mapping_SyncStyleButton

Name: Time
ID: esri_mapping_syncTimeButton

Name: Tangent Snapping
ID: esri_mapping_tangentSnappingButton
Condition: esri_mapping_mapPane

Name: Text Symbol
ID: esri_mapping_textSymbolButton

Name: More ...
ID: esri_mapping_textSymbolMoreButton

Name: Use Service Cache
ID: esri_mapping_toggleImageServiceViewMode

Name: Geocode Table
ID: esri_mapping_toolGeocodeTableButton

Name: Ungroup
ID: esri_mapping_ungroupSelectedLayerButton
Condition: esri_mapping_canUngroupLayerSelectedCondition

Name: Upgrade
ID: esri_mapping_UpgradeStyleButton

Name: Manage Versions
ID: esri_mapping_versionViewButton
Condition: esri_mapping_itemSelectedIsVersionableCondition

Name: Vertex Snapping
ID: esri_mapping_vertexSnappingButton
Condition: esri_mapping_mapPane

Name: View Dome Properties
ID: esri_mapping_viewDomePropertiesButton

Name: Viewshed Properties
ID: esri_mapping_viewshedPropertiesButton

Name: Exclude From Slices
ID: esri_mapping_voxelIsosurface_excludeFromSlicesButton

Name: Modify
ID: esri_mapping_voxelIsosurface_modifyButton

Name: Pin
ID: esri_mapping_voxelIsosurface_pinButton

Name: Remove
ID: esri_mapping_voxelIsosurface_removeButton

Name: Reset Color
ID: esri_mapping_voxelIsosurface_resetColorButton

Name: Remove All Isosurfaces
ID: esri_mapping_voxelIsosurfaces_removeAllGroupIsosurfacesButton

Name: Remove All Isosurfaces
ID: esri_mapping_voxelIsosurfaces_removeAllIsosurfacesButton

Name: Create Isosurface
ID: esri_mapping_voxelLayer_createIsosurfaceButton

Name: Create Section
ID: esri_mapping_voxelLayer_createSectionButton

Name: Use Wizard
ID: esri_mapping_wizardGeocodeTableButton

Name: Zoom Full Extent
ID: esri_mapping_zoomFullButton

Name: Zoom To
ID: esri_mapping_zoomToCandidateLocation

Name: Zoom To Elevation Source
ID: esri_mapping_ZoomToElevationSourceButton

Name: Zoom To Elevation Surface
ID: esri_mapping_ZoomToElevationSurfaceButton

Name: Zoom To Selection
ID: esri_mapping_zoomToLayerSelectionButton
Condition: esri_mapping_selectionSupportedLayersSelectedCondition

Name: Zoom To Make Visible
ID: esri_mapping_zoomToMakeVisibleButton

Name: Zoom to node
ID: esri_mapping_zoomToSelectedKMLFeatures

Name: Zoom To Layer
ID: esri_mapping_zoomToSelectedLayersButton
Condition: esri_mapping_inValidGroupLayerSelectedCondition

Name: Zoom To Selection
ID: esri_mapping_zoomToSelectionButton

Name: Add To Current Map
ID: esri_onlineItemAddToActiveMapButton
Condition: esri_mapping_openProjectCondition

Name: Add To Current Map
ID: esri_projectItemAddToActiveMapButton
Condition: esri_mapping_openProjectState

Name: Add To New Diagram Map
ID: esri_projectItemAddToNewDiagramMapButton
Condition: esri_mapping_openProjectCondition

Name: Local Scene
ID: esri_projectItemAddToNewLocalSceneButton
Condition: esri_mapping_openProjectState

Name: Map
ID: esri_projectItemAddToNewMapButton
Condition: esri_mapping_openProjectState

Name: Global Scene
ID: esri_projectItemAddToNewSceneButton
Condition: esri_mapping_openProjectState

Name: Save
ID: esri_subtypesview_commitButton
Condition: esri_mapping_subtypesView_hasEditsCondition

Name: Attribute Rules
ID: esri_subtypeview_attributeRulesButton
Condition: esri_mapping_designview_canOpenAttributeRules

Name: Contingent Values
ID: esri_subtypeview_contingentValuesButton
Condition: esri_mapping_subtypesPane

Name: Create/Manage
ID: esri_subtypeview_designButton
Condition: esri_subtypes_canManageCondition

Name: Domains
ID: esri_subtypeview_domainsButton
Condition: esri_mapping_subtypesPane

Name: Redo
ID: esri_subtypeview_editRedo
Condition: esri_mapping_subtypesView_redoCondition

Name: Undo
ID: esri_subtypeview_editUndo
Condition: esri_mapping_subtypesView_undoCondition

Name: Field Groups
ID: esri_subtypeview_fieldGroupsButton
Condition: esri_mapping_subtypesPane

Name: Fields
ID: esri_subtypeview_fieldsButton
Condition: esri_mapping_subtypesPane

Name: Change to Selected Version
ID: esri_versionview_ChangeToSelectedVersionButton

Name: Save
ID: esri_versionview_commitButton
Condition: esri_license_hasStandardLicenseAndVersionsHaveEditsCondition

Name: Delete
ID: esri_versionview_deleteVersionButton
Condition: esri_mapping_versionsView_canDeleteCondition

Name: New Version
ID: esri_versionview_newVersionButton
Condition: esri_mapping_versionsView_canAddNewAndReconcileCondition

Name: Reconcile/Post
ID: esri_versionview_reconcileVersionButton
Condition: esri_mapping_versionsView_canReconcileAndPostCondition

Name: Refresh Versions
ID: esri_versionview_refreshVersionButton

Name: Sync
ID: RGDBProjectItemSyncButton

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Expression
ID: esri_mapping_labelClassExpressionComboBox
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Font Size
ID: esri_mapping_labelTextSymbolFontSizeComboBox
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Font Style
ID: esri_mapping_labelTextSymbolFontStyleComboBox
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Layer Definition Query
ID: esri_mapping_layerDefQueryComboBox
Condition: esri_mapping_queryDefSupportedLayersSelectedCondition

Name: Mode 
ID: esri_mapping_nearPlaneClippingMode
Condition: esri_mapping_ViewingMode3DCondition

Name: Alias Source
ID: esri_mapping_rangeAliasLayerSourceComboBox

Name: Active Range
ID: esri_mapping_rangeNamesComboBox

Name: Renderer:
ID: esri_mapping_rasterLayerRenderer

Name: Show: 
ID: esri_mapping_StyleClassCombobox

Name: Owner:
ID: esri_versionview_versionOwnerComboBox

```

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Label Features In This Class
ID: esri_mapping_labelClassEnableCheckBox
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Single Value
ID: esri_mapping_rangeSingleValueCheckBox

Name: Show Previous Observations
ID: esri_mapping_streamLayerShowPreviousObservationsCheckBox
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Show Track Lines
ID: esri_mapping_streamLayerShowTrackLinesCheckBox
Condition: esri_mapping_singleStreamLayerSupportTrackLinesSelectedCondition

```

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Append Options
ID: esri_mapping_animationAppendControl

Name: Keyframe Edit
ID: esri_mapping_animationKeyframeControl

Name: Manage Animations
ID: esri_mapping_animationListControl

Name: Overlay Options
ID: esri_mapping_animationOverlayControl

Name: Animation Playback
ID: esri_mapping_animationPlaybackControl

ID: esri_mapping_binningAppearanceCustomControl
Condition: esri_mapping_singleBinningLayerSelectedCondition

ID: esri_mapping_binningLockLevelCustomControl
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Shows more or less detail in binning layers.
ID: esri_mapping_binningSizeTweaker

ID: esri_mapping_binningThresholdControl
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Current Range
ID: esri_mapping_currentRangeControl

Name: Current Time
ID: esri_mapping_currentTimeControl

Name: Download Map
ID: esri_mapping_downloadMap
Condition: esri_mapping_mapHasAtLeastOneSyncEnabledLayerCondition

Name: Drawing
ID: esri_mapping_elevationSurfaceDrawing

Name: Surface
ID: esri_mapping_elevationSurfaceRibbon

Name: Eye-Dome lighting
ID: esri_mapping_EyeDomeLightingSliderControl
Condition: esri_mapping_EDLEnabledCondition

Name: Full Range
ID: esri_mapping_fullRangeControl

Name: Full Time
ID: esri_mapping_fullTimeControl

Name: Font
ID: esri_mapping_labelClassFontControl
Condition: esri_mapping_labeledLayerSelectedCondition

Name: In Beyond
ID: esri_mapping_labelClassInBeyondComboBox
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Label Class
ID: esri_mapping_labelClassNameComboBox
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Out Beyond
ID: esri_mapping_labelClassOutBeyondComboBox
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Set color for current label class
ID: esri_mapping_labelTextSymbolColorPicker
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Brightness
ID: esri_mapping_layerBrightness
Condition: esri_mapping_allRasterLayersSelectedCondition

Name: Contrast
ID: esri_mapping_layerContrast
Condition: esri_mapping_allRasterLayersSelectedCondition

Name: Layer Extrusion
ID: esri_mapping_layerExtrusionFieldAndUnit

Name: Gamma
ID: esri_mapping_layerGamma
Condition: esri_mapping_rasterLayerStretchTypeApplicableCondition

Name: In Beyond
ID: esri_mapping_layerInBeyondComboBox

Name: Masking
ID: esri_mapping_layerMasking
Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: Out Beyond
ID: esri_mapping_layerOutBeyondComboBox

Name: Transparency
ID: esri_mapping_layerTransparency

Name: Point Display Controls
ID: esri_mapping_PointCloudRibbonThinning_CustomControl
Condition: esri_mapping_singlePointCloudLayerSelectedCondition

ID: esri_mapping_profileViewControl
Condition: esri_mapping_ViewingMode3DCondition

Name: Range Playback
ID: esri_mapping_rangePlaybackSpeedControl

Name: Range Step
ID: esri_mapping_rangeStepControl

Name: Compression
ID: esri_mapping_rasterLayerCompression
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

Name: DRA
ID: esri_mapping_rasterStretchDRA

Name: Snapping
ID: esri_mapping_snappingSplitButton
Condition: esri_mapping_mapPane

ID: esri_mapping_streamingDataCustomControl
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Time Playback
ID: esri_mapping_TimePlaybackSpeedControl

Name: Time Snapping
ID: esri_mapping_timeSnappingControl

Name: Time Step
ID: esri_mapping_TimeStepControl

Name: Time Zone
ID: esri_mapping_timeZoneControl

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Enable Pop-ups
ID: esri_mapping_enablePopupsMenu

Name: Depth Priority
ID: esri_mapping_layerDepthPriorityDynamicMenu

Name: Selectable Layers
ID: esri_mapping_selectableLayersMenu

Name: Change Basemap Layer Type
ID: esri_mapping_setBasemapLayerTypeMenu

Name: Update
ID: esri_mapping_updateBookmarksMenu

Name: Add To Map
ID: esri_projectItemAddToMapDynamicMenu

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Filter Text:
ID: esri_domainview_filterEditBox
Condition: esri_mapping_domainsPane

Name: Filter Domain:
ID: esri_fieldsview_filterDomainEditBox
Condition: esri_mapping_fieldsPane

Name: Filter Name:
ID: esri_fieldsview_filterNameEditBox
Condition: esri_mapping_fieldsPane

Name: Name: 
ID: esri_versionview_versionNameEditBox
Condition: esri_mapping_VersionsPane

```

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name:  
ID: esri_emptyLabel1

Name:  
ID: esri_emptyLabel2

ID: esri_mapping_emptyLabel

ID: esri_mapping_emptyLabel2

Name: Field 
ID: esri_mapping_labelClassFieldLabel
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Class 
ID: esri_mapping_labelClassNameLabel
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Size
ID: esri_mapping_layerSymbolSizeLabel

Name: Alias:
ID: esri_mapping_rangeAliasLayerSourceLabel

Name: Name:
ID: esri_mapping_rangeNameLabel

```

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Set flicker transparency spinner
ID: esri_mapping_layerFlickerSpinner

Name: Angle:
ID: esri_mapping_rasterRotateAngleSpinner

Name: Transparency spinner
ID: esri_mapping_spinner_layerTransparency

Name: Distance 
ID: esri_mapping_spinner_nearPlaneClippingDistance
Condition: esri_mapping_ViewingMode3DCondition

```

<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Create
ID: esri_mapping_createProfileViewTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Cut and Fill
ID: esri_mapping_cutFillTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Swipe
ID: esri_mapping_elevationSurfaceSwipeTool
Condition: esri_mapping_EnableSwipeCondition

Name: Exploratory Analysis
ID: esri_mapping_exploratoryAnalysisInteractionTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Exploratory Analysis
ID: esri_mapping_exploratoryAnalysisTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Explore
ID: esri_mapping_exploreTool
Condition: esri_mapping_mapPane

Name: Flicker
ID: esri_mapping_FlickerTool

Name: Move
ID: esri_mapping_georeference_MoveButton

Name: Rotate
ID: esri_mapping_georeference_RotateButton

Name: Scale
ID: esri_mapping_georeference_ScaleButton

Name: Infographics
ID: esri_mapping_infographicTool
Condition: esri_mapping_infographic_signedIn_condition

Name: Swipe
ID: esri_mapping_layerSwipeTool
Condition: esri_mapping_EnableSwipeCondition

Name: Line of Sight
ID: esri_mapping_lineOfSightTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Measure Area
ID: esri_mapping_measureAreaTool
Condition: esri_mapping_mapPane

Name: Measure Distance
ID: esri_mapping_measureDistanceTool
Condition: esri_mapping_mapPane

Name: Measure Features
ID: esri_mapping_measureFeaturesTool
Condition: esri_mapping_mapPane

Name: Measure Terrain Distance
ID: esri_mapping_measureTerrainDistanceTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Measure Vertical
ID: esri_mapping_measureVerticalTool
Condition: esri_mapping_ViewingMode3DOrStereoCondition

Name: Rotate
ID: esri_mapping_rasterViewRotate
Condition: esri_mapping_featureLayerSelectedCondition

Name: Rectangle Zoom
ID: esri_mapping_rectangleZoom
Condition: esri_mapping_mapPane

Name: Circle
ID: esri_mapping_selectByCircleTool
Condition: esri_mapping_mapPane

Name: Lasso
ID: esri_mapping_selectByLassoTool
Condition: esri_mapping_mapPane

Name: Line
ID: esri_mapping_selectByLineTool
Condition: esri_mapping_mapPane

Name: Polygon
ID: esri_mapping_selectByPolygonTool
Condition: esri_mapping_mapPane

Name: Rectangle
ID: esri_mapping_selectByRectangleTool
Condition: esri_mapping_mapPane

Name: Trace
ID: esri_mapping_selectByTraceTool
Condition: esri_mapping_mapViewingMode2DState

Name: Circle
ID: esri_mapping_selectLasPointsByCircleTool
Condition: esri_analyst3D_las2DFullResolutionCondition

Name: Lasso
ID: esri_mapping_selectLasPointsByLassoTool
Condition: esri_analyst3D_las2DFullResolutionCondition

Name: Line
ID: esri_mapping_selectLasPointsByLineTool
Condition: esri_analyst3D_las2DFullResolutionCondition

Name: Polygon
ID: esri_mapping_selectLasPointsByPolygonTool
Condition: esri_analyst3D_las2DFullResolutionCondition

Name: Rectangle
ID: esri_mapping_selectLasPointsByRectangleTool
Condition: esri_analyst3D_las2DFullResolutionCondition

Name: Slice Box
ID: esri_mapping_sliceBoxTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Slice Cylinder
ID: esri_mapping_sliceCylinderTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Slice Rectangle
ID: esri_mapping_sliceRectTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Slice Sphere
ID: esri_mapping_sliceSphereTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Threat Dome
ID: esri_mapping_threatDomeTool
Condition: esri_mapping_ViewingMode3DCondition

Name: Viewshed
ID: esri_mapping_viewshedTool
Condition: esri_mapping_ViewingMode3DCondition

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_mapping_fieldValueEditTemplate

ID: esri_mapping_layerFactories

ID: esri_mapping_mapViews

ID: esri_mapping_showSimplifiedTOC

ID: esri_mapping_styleFileManager

ID: esri_mapping_toc_mapMemberChildLoaders

ID: esri_mapping_tocViews

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: License is standard and versions view has edits
ID: esri_license_hasStandardLicenseAndVersionsHaveEditsCondition

Name: License is standard
ID: esri_license_hasStandardLicenseCondition

Name: License is standard or datasource is file geodatabase
ID: esri_license_hasStandardLicenseOrDatasourceIsFileGDBCondition

ID: esri_mapping_3DLightingAndShading

Name: MapHasBookmarks
ID: esri_mapping_activeMapHasBookmarksCondition

Name: The active map view has selected features.
ID: esri_mapping_activeMapView_hasFeatureSelectionCondition

Name: All the layers and standalone tables selected have oid
ID: esri_mapping_allOidTablesSelectedCondition

Name: A raster layer is selected
ID: esri_mapping_allRasterLayersSelectedCondition

Name: The active map view has animation enabled.
ID: esri_mapping_animationEnabledCondition

Name: A feature layer is selected
ID: esri_mapping_annotationLayerSelectedCondition

Name: Attribute rules has valid edits
ID: esri_mapping_attributeRules_hasEditsCondition

ID: esri_mapping_attributeRulesView_canExport

ID: esri_mapping_attributeRulesView_disabled

ID: esri_mapping_attributeRulesView_editable

ID: esri_mapping_attributeRulesView_enabled

ID: esri_mapping_attributeRulesView_reviewer

ID: esri_mapping_attributeRulesView_rulesSelected

Name: Enable map-basemap converter
ID: esri_mapping_BasemapConvertCondition

Name: Enable Basemap Gallery
ID: esri_mapping_BasemapGalleryCondition

ID: esri_mapping_buildingSceneLayersSelectedCondition

Name: A map or a single group layer is selected
ID: esri_mapping_CanAddGroupLayerCondition

Name: The selected layers can be copied
ID: esri_mapping_canCopySelectedLayersCondition

Name: The selected layers can be grouped
ID: esri_mapping_CanGroupSelectedLayersCondition

Name: The selected layers can be removed
ID: esri_mapping_canRemoveSelectedLayersCondition

Name: A single group layer, with children, is selected
ID: esri_mapping_canUngroupLayerSelectedCondition

Name: No composite sublayer and feature layer using stream service is selected
ID: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition

Name: No composite sublayer is selected
ID: esri_mapping_compositeSublayerNotSelectedCondition

Name: Can add contingent value
ID: esri_mapping_contingentValues_canAddContingentValuesCondition

Name: Retire contingent value
ID: esri_mapping_contingentValues_canRetireValuesCondition

Name: Contingent values have valid edits
ID: esri_mapping_contingentValues_hasEditsCondition

Name: Data source supports viewing subtypes
ID: esri_mapping_contingentValuesView_canOpenSubtypesCondition

Name: A data layer is selected
ID: esri_mapping_dataLayerSelectedCondition

Name: A data source is versionable and selected
ID: esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition

Name: A data source is versionable and selected
ID: esri_mapping_dataSourceSelectedIsValidForChangeVersionCondition

Name: A data source is versionable and selected
ID: esri_mapping_dataSourceSelectedIsVersionableAndNotFeatureServiceCondition

Name: A data source is versionable and selected
ID: esri_mapping_dataSourceSelectedIsVersionableCondition

Name: Data source supports viewing attribute rules
ID: esri_mapping_designview_canOpenAttributeRules

Name: A network diagram layer is selected
ID: esri_mapping_diagramLayerSelectedCondition

Name: License is standard or datasource is file geodatabase and domains are editable.
ID: esri_mapping_domainsView_canEditDomainsCondition

Name: Domains are selected in the fields view for paste.
ID: esri_mapping_domainsView_copiedCondition

Name: Domains are selected in the fields view for cut.
ID: esri_mapping_domainsView_cutCondition

Name: Domains are selected in the fields view for delete.
ID: esri_mapping_domainsView_deleteCondition

Name: Domains have been modified or deleted in the domains view.
ID: esri_mapping_domainsView_hasEditsCondition

Name: Domains are selected in the domains view for copy.
ID: esri_mapping_domainsView_selectedCondition

Name: An image service layer with table is selected
ID: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

ID: esri_mapping_EDLEnabledCondition

Name: An elevation source is selected
ID: esri_mapping_ElevationSourceSelectedCondition

Name: An elevation surface is selected
ID: esri_mapping_ElevationSurfaceSelectedCondition

ID: esri_mapping_EnableDrawingCondition

ID: esri_mapping_EnableSwipeCondition

ID: esri_mapping_EnableSymbologyCondition

ID: esri_mapping_FaceCullingCondition

ID: esri_mapping_FeatureLayerIn2DMapCondition

Name: A feature layer is selected
ID: esri_mapping_featureLayerSelectedCondition

Name: A feature layer is selected and is versionable
ID: esri_mapping_featureLayerSelectedIsVersionableState

Name: A feature layer is selected and is versioned
ID: esri_mapping_featureLayerSelectedIsVersionedState

Name: Data source supports adding new fields
ID: esri_mapping_fieldsView_canAdd

Name: Data source supports adding field groups
ID: esri_mapping_fieldsView_canFieldGroups

Name: Data source supports viewing contingent values
ID: esri_mapping_fieldsView_canOpenContingentValues

Name: Data source supports viewing domains
ID: esri_mapping_fieldsView_canOpenDomains

Name: Data source supports viewing subtypes
ID: esri_mapping_fieldsView_canOpenSubtypes

Name: Fields are selected in the fields view for paste.
ID: esri_mapping_fieldsView_copiedCondition

Name: Fields are selected in the fields view for cut.
ID: esri_mapping_fieldsView_cutCondition

Name: Fields are selected in the fields view for delete.
ID: esri_mapping_fieldsView_deleteCondition

Name: Fields have been modified or deleted in the fields view.
ID: esri_mapping_fieldsView_hasEditsCondition

Name: Fields are selected in the fields view for Undo.
ID: esri_mapping_fieldsView_redoCondition

Name: Fields are selected in the fields view for copy.
ID: esri_mapping_fieldsView_selectedCondition

Name: Fields are selected in the fields view for Undo.
ID: esri_mapping_fieldsView_undoCondition

ID: esri_mapping_hasStandardLicenseAndItemSelectedIsVersionableCondition

Name: An image service layer or a mosaic layer is selected
ID: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

ID: esri_mapping_imageServiceLayerDownloadEnabledCondition

Name: An image service layer is selected
ID: esri_mapping_imageServiceLayerSelectedCondition

Name: An image service layer with table is selected
ID: esri_mapping_imageServiceLayerWithTableSelectedCondition

Name: The user is signed in to the AGOL portal.
ID: esri_mapping_infographic_signedIn_condition

Name: A valid group layer is selected
ID: esri_mapping_inValidGroupLayerSelectedCondition

Name: Feature Class is selected
ID: esri_mapping_isFeatureClassSelectedCondition

Name: The ground surface is selected
ID: esri_mapping_IsGroundSurfaceSelectedCondition

Name: Non feature service feature layer is selected
ID: esri_mapping_isSelectedFeatureLayerValidForIndexesCondition

Name: Non feature service table is selected
ID: esri_mapping_isSelectedTableValidForIndexesCondition

Name: ShapeField is selected
ID: esri_mapping_isShapeFileSelectedCondition

ID: esri_mapping_itemSelectedIsVersionableAndNoEditsAndNotBranchClientServerCondition

ID: esri_mapping_itemSelectedIsVersionableAndNoEditsCondition

ID: esri_mapping_itemSelectedIsVersionableCondition

Name: Selected Layer is not a Subtype layer and not a StreamLayer.
ID: esri_mapping_JoinsAndRelatesEnabledCondition

ID: esri_mapping_kmlLayersSelectedCondition

ID: esri_mapping_labeledLayer2DCondition

ID: esri_mapping_labeledLayerSelectedCondition

ID: esri_mapping_labeledSceneLayerSelectedCondition

Name: Show the labeling pane
ID: esri_mapping_LabelingPaneVisibleCondition

ID: esri_mapping_layerExtrusionCondition

Name: A layer is selected
ID: esri_mapping_layerSelectedCondition

ID: esri_mapping_LayersWithSymbologySelectedCondition

ID: esri_mapping_layoutPane

Name: A layer legend class is selected
ID: esri_mapping_legendClassSelectedCondition

ID: esri_mapping_LightingCondition

ID: esri_mapping_locateProvidersReadyToUseNoMap

ID: esri_mapping_locateProvidersReadyToUseWithMap

Name: Map Pane View is a 2D map
ID: esri_mapping_MapCondition

Name: Enable 2D-3D map converter
ID: esri_mapping_MapConvertCondition

ID: esri_mapping_mapHasAtLeastOneSyncableLayerCondition

ID: esri_mapping_mapHasAtLeastOneSyncEnabledLayerCondition

Name: A feature layer is selected and is archive enabled
ID: esri_mapping_mapMemberSelectedIsArchiveEnabledCondition

Name: A feature layer is selected and its parent datasource supports GDB validation
ID: esri_mapping_mapMemberSelectedSupportsGdbValidationCondition

Name: The current map is not a BaseMap
ID: esri_mapping_mapNotBaseMapCondition

ID: esri_mapping_mapOrDesignViewPanes

ID: esri_mapping_mapOrEditViewPanes

ID: esri_mapping_mapPaneOrLayoutPane

Name: A project has a map project item
ID: esri_mapping_mapProjectItemCondition

Name: A map is selected
ID: esri_mapping_mapSelectedCondition

Name: 2D Map
ID: esri_mapping_mapViewingMode2DCondition

Name: 3D Globe
ID: esri_mapping_mapViewingMode3DGlobeCondition

Name: 3D Scene
ID: esri_mapping_mapViewingMode3DPerspectiveCondition

ID: esri_mapping_mixedLayersSelectedCondition

Name: A mosaic image sub layer is selected
ID: esri_mapping_mosaicImageSubLayerSelectedCondition

Name: Multiple layers are selected
ID: esri_mapping_multipleLayersSelectedCondition

Name: A network analyst layer is selected
ID: esri_mapping_NALayerOrSublayerSelectedCondition

Name: A network analyst layer is selected
ID: esri_mapping_NALayerSelectedCondition

Name: Selected raster layer uses a netcdf data source
ID: esri_mapping_netcdfRasterDataSourceSelectedCondition

Name: Selected feature layer uses a netcdf data source
ID: esri_mapping_netcdfStandardDataSourceSelectedCondition

ID: esri_mapping_notStereoMapViewPane

ID: esri_mapping_only2DFeatureLayersSelectedCondition

ID: esri_mapping_only3DFeatureLayersSelectedCondition

ID: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition

ID: esri_mapping_onlyAnnotationLayersSelectedCondition

ID: esri_mapping_onlyAnnotationSubLayersSelectedCondition

ID: esri_mapping_onlyBimCompositeLayerSelectedCondition

ID: esri_mapping_onlyBimLayerSelectedCondition

ID: esri_mapping_onlyCadLayerSelectedCondition

ID: esri_mapping_onlyDimensionLayersSelectedCondition

ID: esri_mapping_onlyFeatureLayersSelectedCondition

ID: esri_mapping_onlyFeatureLayersSelectedOn3DViewCondition

ID: esri_mapping_onlyImageServiceLayersSelectedCondition

ID: esri_mapping_onlyIntegratedMeshLayersSelectedCondition

ID: esri_mapping_onlyMosaicImageSubLayersSelectedCondition

ID: esri_mapping_onlyMosaicLayersSelectedCondition

Name: Only point cloud layers are selected
ID: esri_mapping_onlyPointCloudLayersSelectedCondition

ID: esri_mapping_onlyRasterLayersSelectedCondition

ID: esri_mapping_onlyStreamLayersSelectedCondition

Name: All Selected Layers are Subtype layers
ID: esri_mapping_onlySubtypeGroupLayersSelectedCondition

Name: Only standalone tables or feature layers selected.
ID: esri_mapping_onlyTableLayersSelectedCondition

Name: A project is open and Image Analyst license is available.
ID: esri_mapping_openProjectAndHasIAELicCondition

Name: A project is opened
ID: esri_mapping_openProjectCondition

ID: esri_mapping_pane_core

Name: An elevation source has been copied to the clipboard
ID: esri_mapping_PasteElevationSourceSelectedCondition

Name: An elevation surfaces has been copied to the clipboard
ID: esri_mapping_PasteElevationSurfacesSelectedCondition

ID: esri_mapping_pasteLayersIntoGroupCondition

ID: esri_mapping_pasteLayersIntoMapCondition

Name: Enable Basemap Gallery for Preview
ID: esri_mapping_PreviewBasemapGalleryCondition

Name: Selected raster layer uses a query data source
ID: esri_mapping_queryDataSourceSelectedCondition

ID: esri_mapping_queryDefSupportedLayersSelectedCondition

ID: esri_mapping_queryDefSupportedSingleLayerSelectedCondition

Name: The active map view has range enabled.
ID: esri_mapping_rangeEnabledCondition

ID: esri_mapping_RasterHasSensorModelCondition

ID: esri_mapping_rasterLayerBandCombinationApplicableCondition

ID: esri_mapping_rasterLayerStretchTypeApplicableCondition

Name: Show the symbology pane
ID: esri_mapping_RasterSymbologyPaneVisibleCondition

Name: Selected map has an active georeferencing edit session.
ID: esri_mapping_SceneGeoreferenceCondition

ID: esri_mapping_sceneLayerSelectedCondition

Name: Map Pane View is a 3D map
ID: esri_mapping_SceneMapCondition

ID: esri_mapping_selectionSupportedLayersSelectedCondition

ID: esri_mapping_selectionSupportedSceneLayersSelectedCondition

ID: esri_mapping_selectionSupportsAttributeRulesView

ID: esri_mapping_selectionSupportsContingentValues

ID: esri_mapping_selectionSupportsDesignView

ID: esri_mapping_selectionSupportsDesignViewDomains

ID: esri_mapping_selectionSupportsDesignViewSubtypes

Name: The layer elevation property page can be shown.
ID: esri_mapping_showLayerElevationCondition

ID: esri_mapping_singleBasicFeatureLayerSelectedCondition

Name: A single binning layer is selected
ID: esri_mapping_singleBinningLayerSelectedCondition

ID: esri_mapping_singleEditingEligibleLayerSelectedCondition

ID: esri_mapping_singleFeatureLayerSelectedCondition

ID: esri_mapping_singleFeatureLayerVersionedSelectedCondition

ID: esri_mapping_singleFeatureLayerVersionedSelectedCondition

Name: A single group layer is selected
ID: esri_mapping_singleGroupLayerSelectedCondition

ID: esri_mapping_singleLabelClassSelectedCondition

Name: A single layer is selected
ID: esri_mapping_singleLayerSelectedCondition

Name: A single map member is selected
ID: esri_mapping_singleMapMemberSelectedCondition

Name: Exactly one point cloud layer is selected
ID: esri_mapping_singlePointCloudLayerSelectedCondition

Name: A single standalone table is selected
ID: esri_mapping_singleStandaloneTableSelectedCondition

Name: A single standalone table is selected
ID: esri_mapping_singleStandaloneVideoSelectedCondition

ID: esri_mapping_singleStreamLayerSupportTrackLinesSelectedCondition

Name: A standalone table is selected
ID: esri_mapping_standaloneTableSelectedCondition

Name: A standalone video is selected
ID: esri_mapping_standaloneVideoSelectedCondition

ID: esri_mapping_stereoMapViewPane

ID: esri_mapping_streamLayerSelectedCondition

ID: esri_mapping_streamLayerWithNoTrackIdSelectedCondition

ID: esri_mapping_streamLayerWithTrackIdSelectedCondition

Name: Feature layer using a stream service data connection is not selected
ID: esri_mapping_StreamServiceNotSelectedCondition

Name: No subtype layer or subtype value layer is selected
ID: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: A Subtype layer is selected
ID: esri_mapping_subtypeGroupLayerSelectedCondition

Name: Subtypes are selected in the fields view for paste.
ID: esri_mapping_subtypesView_copiedCondition

Name: Subtypes are selected in the fields view for cut.
ID: esri_mapping_subtypesView_cutCondition

Name: Subtypes are selected in the fields view for delete.
ID: esri_mapping_subtypesView_deleteCondition

Name: Subtypes have been modified or deleted in the subtypes view.
ID: esri_mapping_subtypesView_hasEditsCondition

Name: Subtypes are selected in the fields view for Undo.
ID: esri_mapping_subtypesView_redoCondition

Name: Subtypes are selected in the fields view for copy.
ID: esri_mapping_subtypesView_selectedCondition

Name: Subtypes are selected in the fields view for Undo.
ID: esri_mapping_subtypesView_undoCondition

Name: No subtype value layer and feature layer using stream service is selected
ID: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: No subtype value layer is selected
ID: esri_mapping_SubtypeValueLayerNotSelectedCondition

Name: Show the symbology pane
ID: esri_mapping_SymbologyPaneVisibleCondition

Name: The active map view has time enabled.
ID: esri_mapping_timeEnabledCondition

Name: A feature layer or a standalone table is selected
ID: esri_mapping_tocTableCondition

Name: A utility network layer is selected
ID: esri_mapping_utilityNetworkCondition

ID: esri_mapping_vectorTileLayersSelectedCondition

Name: License is standard
ID: esri_mapping_versionsView_canAddNewAndReconcileCondition

Name: Version(s) have been selected in the versions view, and the license level is standard or higher
ID: esri_mapping_versionsView_canDeleteCondition

Name: License is standard
ID: esri_mapping_versionsView_canReconcileAndPostCondition

Name: Versions have been modified or deleted in the versions view
ID: esri_mapping_versionsView_hasEditsCondition

Name: Version(s) have been selected in the versions view
ID: esri_mapping_versionsView_hasSelectionCondition

Name: 3D Scene or Globe
ID: esri_mapping_ViewingMode3DCondition

Name: 3D Scene or Globe or Stereo
ID: esri_mapping_ViewingMode3DOrStereoCondition

Name: A WFS Layer is selected
ID: esri_mapping_WfsLayerSelectedCondition

Name: WMS Service layer is selected
ID: esri_mapping_WMSServiceLayerSelectedCondition

Name: WMS sub layer is selected
ID: esri_mapping_WMSSubLayerSelectedCondition

Name: WMTS Service layer is selected
ID: esri_mapping_WMTSServiceLayerSelectedCondition

ID: esri_MappingContainer

ID: esri_StylesContainer

Name: The subtypes view is not read only and has at leas one integer field.
ID: esri_subtypes_canManageCondition

ID: esri_versionManager_canDeleteVersion

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Export Movie
ID: esri_mapping_animationDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Animation Properties
ID: esri_mapping_animationEditorDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Preview Frame
ID: esri_mapping_animationPreviewDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Animation Timeline
ID: esri_mapping_animationTimelineDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Bookmarks
ID: esri_mapping_bookmarksManagerDockPane
Condition: esri_mapping_mapProjectItemCondition

Name: Isosurface
ID: esri_mapping_buildingSceneLayerIsosurfaceDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Building Filter
ID: esri_mapping_buildingSceneLayerObject3DRenderingFilterDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Create Scene Layer Package
ID: esri_mapping_createSceneLayerPackageDockPane

Name: Feature Class Properties
ID: esri_mapping_featureClassDockPane
Condition: esri_mapping_openProjectCondition

Name: Geocode Table
ID: esri_mapping_geocodeTableDockPane
Condition: esri_mapping_onlyTableLayersSelectedCondition

Name: Pop-up
ID: esri_mapping_infoDockPane

Name: Exploratory Analysis
ID: esri_mapping_interactiveAnalysisDockPane

Name: Label Class
ID: esri_mapping_labelClassDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Locate
ID: esri_mapping_locateDockPane
Condition: esri_mapping_locateProvidersReadyToUseWithMap

Name: Configure Pop-ups
ID: esri_mapping_popupsDockPane
Condition: esri_mapping_mapPane

Name: Symbology
ID: esri_mapping_symbologyDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: History
ID: esri_mapping_temporalViewerDockPane
Condition: esri_mapping_mapPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Bookmarks
ID: esri_fullmotionvideo_bookmarksNavigateGallery
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Add Data
ID: esri_mapping_addDataGallery
Condition: esri_mapping_mapPane

Name: Add Overlay
ID: esri_mapping_animationOverlayGallery

Name: Add Rule
ID: esri_mapping_attributeRules_addRuleGallery
Condition: esri_mapping_attributeRulesView_editable

Name: Ready to Use Rules
ID: esri_mapping_attributeRules_datareviewerRuleGallery
Condition: esri_mapping_attributeRulesView_reviewer

Name: Basemap
ID: esri_mapping_basemapGallery
Condition: esri_mapping_BasemapGalleryCondition

Name: Bookmarks
ID: esri_mapping_bookmarksNavigateGallery
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Update
ID: esri_mapping_bookmarksUpdateGallery
Condition: esri_mapping_mapPane

Name: Import
ID: esri_mapping_importToKeyframeGallery

Name: Exploratory Analysis
ID: esri_mapping_interactiveAnalysisGallery
Condition: esri_mapping_ViewingMode3DCondition

Name: Label Placement Style
ID: esri_mapping_labelPlacementStyleGallery
Condition: esri_mapping_labeledLayer2DCondition

Name: Text Symbol Style
ID: esri_mapping_labelTextSymbolStylesGallery
Condition: esri_mapping_labeledLayerSelectedCondition

Name: Face Culling
ID: esri_mapping_layer3DFaceCullingGallery
Condition: esri_mapping_FaceCullingCondition

Name: Lighting
ID: esri_mapping_layer3DLightingGallery
Condition: esri_mapping_LightingCondition

Name: Symbology
ID: esri_mapping_layerBinsSymbologyGallery
Condition: esri_mapping_EnableSymbologyCondition

Name: Type
ID: esri_mapping_layerExtrusionTypeGallery
Condition: esri_mapping_onlyFeatureLayersSelectedOn3DViewCondition

Name: Building Filter
ID: esri_mapping_layerObject3DRenderingFilterGallery

Name: Symbology
ID: esri_mapping_layerSymbologyGallery
Condition: esri_mapping_EnableSymbologyCondition

Name: Filter
ID: esri_mapping_locatorFilterGallery

Name: Symbology
ID: esri_mapping_pointCloudLayerSymbologyGallery
Condition: esri_mapping_singlePointCloudLayerSelectedCondition

Name: Basemap
ID: esri_mapping_previewBasemapGallery
Condition: esri_mapping_PreviewBasemapGalleryCondition

Name: Band Combination
ID: esri_mapping_rasterBandCombinationGallery
Condition: esri_mapping_rasterLayerBandCombinationApplicableCondition

Name: Symbology
ID: esri_mapping_rasterLayerSymbologyGallery
Condition: esri_mapping_allRasterLayersSelectedCondition

Name: Sort
ID: esri_mapping_rasterMosaicMethodsGallery
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: Resolve Overlap
ID: esri_mapping_rasterMosaicOperatorsGallery
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: Processing Templates
ID: esri_mapping_rasterRenderingRulesGallery
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

Name: Resampling Type
ID: esri_mapping_rasterResamplingTypeGallery
Condition: esri_mapping_allRasterLayersSelectedCondition

Name: Stretch Type
ID: esri_mapping_rasterStretchTypeGallery
Condition: esri_mapping_rasterLayerStretchTypeApplicableCondition

Name: Template
ID: esri_mapping_rasterTemplateGallery
Condition: esri_mapping_mapPane

Name: Drawing Mode
ID: esri_mapping_sceneViewModeGallery
Condition: esri_mapping_ViewingMode3DCondition

Name: Add Preset
ID: esri_mapping_simpleLayerGallery
Condition: esri_mapping_mapPane

Name: Related Data
ID: esri_mapping_tableRelatesGallery

Name: Filter
ID: esri_mapping_tocFilterGallery

Name: Symbology
ID: esri_mapping_wmsSubLayerSymbologyGallery
Condition: esri_mapping_WMSSubLayerSelectedCondition

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Design
ID: esri_contingentvalues_designViewGroup

Name:  Changes 
ID: esri_domainview_changesGroup

Name: Filter
ID: esri_domainview_filterGroup

Name:  Changes 
ID: esri_fieldview_changesGroup

Name: Design
ID: esri_fieldview_designGroup

Name: Filter
ID: esri_fieldview_filterGroup

Name: Effects
ID: esri_mapping__pointCloudLayerEffectsGroup

Name: Active Range
ID: esri_mapping_activeRange

Name: Add Rules
ID: esri_mapping_AddAttributeRulesButtonGroup

Name: Animation
ID: esri_mapping_animation

Name: Create
ID: esri_mapping_animationAppend

Name: Export
ID: esri_mapping_animationExport

Name: Edit
ID: esri_mapping_animationKeyframe

Name: Manage
ID: esri_mapping_animationList

Name: Overlay
ID: esri_mapping_animationOverlay

Name: Playback
ID: esri_mapping_animationPlayback

Name: Display
ID: esri_mapping_animationVisualization

Name: Drawing
ID: esri_mapping_annotationLayerSymbology

Name: Archiving
ID: esri_mapping_archiveGroup

Name: Attribute Rules
ID: esri_mapping_AttributeRulesButtonGroup

Name: Design
ID: esri_mapping_AttributeRulesDesignViewGroup

Name: Appearance
ID: esri_mapping_binningAppearanceGroup

Name: Drawing
ID: esri_mapping_binningDrawingGroup

Name: Drawing
ID: esri_mapping_binningLayerDrawingGroup

Name: Layer
ID: esri_mapping_binningLayerGroup

Name: Size
ID: esri_mapping_binningSizeGroup

Name: Summary
ID: esri_mapping_binningSummaryGroup

Name: Binning Threshold
ID: esri_mapping_binningThresholdGroup

Name: Contingent Values
ID: esri_mapping_ContingentValuesGroup

Name: Current Range
ID: esri_mapping_currentRange

Name: Current Time
ID: esri_mapping_currentTime

Name: Clipboard
ID: esri_mapping_designView_clipboardGroup

Name: Design
ID: esri_mapping_designViewGroup

Name: Design
ID: esri_mapping_designViewGroupOnlyFieldsView

Name: Windows
ID: esri_mapping_dockWindows

Name: Drawing
ID: esri_mapping_elevationDrawingGroup

Name: Effects
ID: esri_mapping_elevationEffectsGroup

Name: Surface
ID: esri_mapping_elevationSurfaceGroup

Name: Table
ID: esri_mapping_featureLayerAttributeGroup

Name: Filter Versions
ID: esri_mapping_filterVersionsGroup

Name: Full Extent
ID: esri_mapping_fullRange

Name: Full Extent
ID: esri_mapping_fullTime

Name: Geocoding
ID: esri_mapping_geocodeToolsGroup

Name: Close
ID: esri_mapping_georeference_CloseGroup

Name: Alignment
ID: esri_mapping_georeference_GeoreferenceGroup
Condition: esri_mapping_SceneMapCondition

Name: Prepare
ID: esri_mapping_georeference_PrepareGroup

Name: Alignment
ID: esri_mapping_georeference_RasterGeoreferenceGroup
Condition: esri_mapping_MapCondition

Name: Save
ID: esri_mapping_georeference_SaveGroup

Name: Tools
ID: esri_mapping_imageServiceLayerToolsGroup

Name: Inquiry
ID: esri_mapping_inquiryGroup

Name: 3D Exploratory Analysis
ID: esri_mapping_interactiveAnalysisGroup
Condition: esri_mapping_ViewingMode3DCondition

Name: Text Symbol
ID: esri_mapping_kmlLayerLabelingTextSymbolGroup

Name: Labeling
ID: esri_mapping_labelingGroup

Name: Label Class
ID: esri_mapping_labelingLabelClassGroup

Name: Layer
ID: esri_mapping_labelingLayerGroup

Name: Map
ID: esri_mapping_labelingMapGroup

Name: Label Placement
ID: esri_mapping_labelingPlacementStyleGroup

Name: Visibility Range
ID: esri_mapping_labelingScalesGroup

Name: Text Symbol
ID: esri_mapping_labelingTextSymbolGroup

Name: Faces
ID: esri_mapping_layer3DGroup

Name: Archiving
ID: esri_mapping_layerArchivingGroup

Name: Exclusion
ID: esri_mapping_layerDataExclusionGroup

Name: Definition Query
ID: esri_mapping_layerDefQueryGroup

Name: Effects
ID: esri_mapping_layerEffectsGroup

Name: Extrusion
ID: esri_mapping_layerExtrusion

Name: Filter
ID: esri_mapping_layerObject3DRenderingFilterGroup

Name: Relationship
ID: esri_mapping_layerRelationshipsGroup

Name: Visibility Range
ID: esri_mapping_layerScaleVisibilityGroup

Name: Selection
ID: esri_mapping_layerSelectionGroup

Name: Drawing
ID: esri_mapping_layerSymbology

Name: Drawing
ID: esri_mapping_layerSymbologyMixedLayers

Name: Drawing
ID: esri_mapping_layerSymbologyWMSSubLayers

Name: Export
ID: esri_mapping_layerToolsGroup

Name: Versioning
ID: esri_mapping_layerVersioningGroup

Name: Lighting and Shading
ID: esri_mapping_lightingAndShading_LAS_PCL
Condition: esri_mapping_3DLightingAndShading

Name: Lighting and Shading
ID: esri_mapping_lightingAndShadingGroup
Condition: esri_mapping_3DLightingAndShading

Name: Layer
ID: esri_mapping_mapGroup

Name: Selection
ID: esri_mapping_mosaicLayerSelectionGroup

Name: Navigate
ID: esri_mapping_navigateGroup

Name: Navigation
ID: esri_mapping_navigation

Name: Offline
ID: esri_mapping_offlineGroup

Name: Organize
ID: esri_mapping_organizeStyles

Name: Drawing
ID: esri_mapping_pointCloudLayerAppearanceDrawingGroup

Name: Point Display
ID: esri_mapping_pointCloudLayerAppearancePointThinningGroup

Name: Profile Viewing
ID: esri_mapping_profileViewGroup
Condition: esri_mapping_ViewingMode3DCondition

Name: Project
ID: esri_mapping_projectFile

Name: View
ID: esri_mapping_range

Name: Playback
ID: esri_mapping_rangePlayback

Name: Step
ID: esri_mapping_rangeStep

Name: Compression
ID: esri_mapping_rasterLayerCompressionGroup

Name: Enhancement
ID: esri_mapping_rasterLayerEnhancementGroup

Name: Image Display Order
ID: esri_mapping_rasterLayerImageDisplayOrderGroup

Name: Multidimensional Filter
ID: esri_mapping_rasterLayerMultidimensionalGroup

Name: Processing
ID: esri_mapping_rasterLayerProcessingTemplatesGroup

Name: Rendering
ID: esri_mapping_rasterLayerRenderingGroup

Name: Rotate
ID: esri_mapping_rasterLayerRotateGroup

Name: Tools
ID: esri_mapping_rasterLayerToolsGroup

Name: Scene
ID: esri_mapping_sceneGroup

Name: Selection
ID: esri_mapping_sceneLayerSelectionGroup

Name: Drawing
ID: esri_mapping_sceneLayerSymbology

Name: Selection
ID: esri_mapping_selectionGroup

Name: Streaming Data
ID: esri_mapping_streamingDataGroup

Name: Previous Observations
ID: esri_mapping_streamLayerPreviousObservations

Name: Drawing
ID: esri_mapping_streamLayerSymbology

Name: Drawing
ID: esri_mapping_subtypeGroupLayerSymbology

Name: Link
ID: esri_mapping_syncViewGroup

Name: Thumbnail
ID: esri_mapping_thumbnailGroup

Name: View
ID: esri_mapping_time

Name: Playback
ID: esri_mapping_timePlayback

Name: Snapping
ID: esri_mapping_timeSnapping

Name: Step
ID: esri_mapping_timeStep

Name: Time Zone
ID: esri_mapping_timeZoneGroup

Name: Version Administration
ID: esri_mapping_VersionAdministrationGroup

Name: Manage Versions
ID: esri_mapping_VersionChangesGroup

Name:  Map View 
ID: esri_mapping_versionMapViewGroup

Name: View Clipping
ID: esri_mapping_viewClippingGroup

Name: View
ID: esri_mapping_viewGroup

Name: Project
ID: esri_project_mapping_home

Name: Styles
ID: esri_project_styles

Name: Create
ID: esri_project_styles_create

Name: Manage
ID: esri_project_styles_manage

Name: Project
ID: esri_project_styles_project

Name:  Changes 
ID: esri_subtypeview_changesGroup

Name: Design
ID: esri_subtypeview_designViewGroup

Name: Subtypes
ID: esri_subtypeview_managementGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Feature Layers
ID: esri_catalog_parcelFeatureLayersPropertyPage

Name: Parcel Rules
ID: esri_catalog_parcelRulesPropertyPage

Name: Annotation Class
ID: esri_mapping_annotationSubLayerAnnotationClassPage

Name: General
ID: esri_mapping_annotationSubLayerGeneralPage

Name: General
ID: esri_mapping_annotationSubLayerGeneralPage

Name: Summary Statistics
ID: esri_mapping_binningSummaryStatisticsPage

Name: Clip Layers
ID: esri_mapping_clipLayersPropertyPage
Condition: esri_mapping_mapNotBaseMapCondition

Name: Color Management
ID: esri_mapping_colorManagementPropertyPage

Name: About the locator
ID: esri_mapping_CompositeLocatorGeneralPropertyPage

Name: Input fields
ID: esri_mapping_CompositeLocatorInputAddressFieldsPropertyPage

Name: Participating locators
ID: esri_mapping_CompositeLocatorInputMappingPropertyPage

Name: Outputs
ID: esri_mapping_CompositeLocatorOutputsPropertyPage

Name: Performance
ID: esri_mapping_CompositeLocatorPerformancePropertyPage

Name: Coordinate Systems
ID: esri_mapping_coordinateSystemPropertyPage

Name: Extent
ID: esri_mapping_customFullExtentMapPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Metadata
ID: esri_mapping_descriptionPropertyPage

Name: Display
ID: esri_mapping_dynamicServiceLayerDisplayPropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: General
ID: esri_mapping_generalElevationSourcePropertyPage

Name: General
ID: esri_mapping_generalElevationSourcePropertyPage

Name: General
ID: esri_mapping_generalGroupLayerPropertyPage

Name: General
ID: esri_mapping_generalGroupLayerPropertyPage

Name: General
ID: esri_mapping_generalGroupLayerPropertyPage

Name: General
ID: esri_mapping_generalGroupLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalLayerPropertyPage

Name: General
ID: esri_mapping_generalMapPropertyPage

Name: General
ID: esri_mapping_generalMultiMapPropertyPage

Name: General
ID: esri_mapping_generalStandaloneTablePropertyPage

Name: General
ID: esri_mapping_generalStandaloneVideoPropertyPage

Name: Standard Heights
ID: esri_mapping_heightListPropertyPage

Name: Illumination
ID: esri_mapping_illuminationPropertyPage

Name: Joins
ID: esri_mapping_joinsPropertyPage
Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: Joins
ID: esri_mapping_joinsPropertyPage

Name: Labels
ID: esri_mapping_labelGeneralMultiMapPropertyPage
Condition: esri_mapping_notStereoMapViewPane

Name: Labels
ID: esri_mapping_labelGeneralPropertyPage
Condition: esri_mapping_notStereoMapViewPane

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerAndStreamServiceNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage

Name: Cache
ID: esri_mapping_layerCachePropertyPage

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Cache
ID: esri_mapping_layerCachePropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Definition Query
ID: esri_mapping_layerDefintionQueryPage
Condition: esri_mapping_SubtypeValueLayerNotSelectedCondition

Name: Definition Query
ID: esri_mapping_layerDefintionQueryPage

Name: Definition Query
ID: esri_mapping_layerDefintionQueryPage

Name: Definition Query
ID: esri_mapping_layerDefintionQueryPage
Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition

Name: Definition Query
ID: esri_mapping_layerDefintionQueryPage

Name: Display
ID: esri_mapping_layerDisplayPropertyPage

Name: Display
ID: esri_mapping_layerDisplayPropertyPage

Name: Display
ID: esri_mapping_layerDisplayPropertyPage

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_compositeSublayerNotSelectedCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Elevation
ID: esri_mapping_layerElevationPropertyPage
Condition: esri_mapping_showLayerElevationCondition

Name: Indexes
ID: esri_mapping_layerIndexesPropertyPage
Condition: esri_mapping_isSelectedFeatureLayerValidForIndexesCondition

Name: Index
ID: esri_mapping_layerIndexesPropertyPage

Name: Display
ID: esri_mapping_layerISDisplayPage
Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition

Name: Display
ID: esri_mapping_layerMosaicDisplayPage

Name: Mosaic
ID: esri_mapping_layerMosaicRulePage
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: Mosaic
ID: esri_mapping_layerMosaicRulePage
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: Diagram Properties
ID: esri_mapping_layerNetworkDiagramPropertiesPage

Name: Network Properties
ID: esri_mapping_layerNetworkPropertiesPage

Name: Processing Templates
ID: esri_mapping_layerProcessingTemplatePage
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

Name: Processing Templates
ID: esri_mapping_layerProcessingTemplatePage
Condition: esri_mapping_imageServiceAndMosaicLayerSelectedCondition

Name: Range
ID: esri_mapping_layerRangePage
Condition: esri_mapping_SubtypeValueLayerNotSelectedCondition

Name: Range
ID: esri_mapping_layerRangePage

Name: Range
ID: esri_mapping_layerRangePage

Name: Range
ID: esri_mapping_layerRangePage
Condition: esri_mapping_netcdfRasterDataSourceSelectedCondition

Name: Range
ID: esri_mapping_layerRangePage
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: Display
ID: esri_mapping_layerRasterDisplayPage

Name: Selection
ID: esri_mapping_layerSelectionPropertyPage

Name: Selection
ID: esri_mapping_layerSelectionPropertyPage

Name: Selection
ID: esri_mapping_layerSelectionPropertyPage
Condition: esri_mapping_imageServiceLayerWithTableSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Source
ID: esri_mapping_layerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Time
ID: esri_mapping_layerTimePage
Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: Time
ID: esri_mapping_layerTimePage

Name: Time
ID: esri_mapping_layerTimePage

Name: Time
ID: esri_mapping_layerTimePage
Condition: esri_mapping_netcdfRasterDataSourceSelectedCondition

Name: Time
ID: esri_mapping_layerTimePage
Condition: esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition

Name: About the locator
ID: esri_mapping_locatorEagleGeneralPropertyPage

Name: Geocoding options
ID: esri_mapping_locatorEagleGeocodingOptionsPropertyPage

Name: Input fields
ID: esri_mapping_locatorEagleInputFieldsPropertyPage

Name: Output fields
ID: esri_mapping_locatorEagleOutputsPropertyPage

Name: Performance
ID: esri_mapping_locatorEaglePerformancePropertyPage

Name: About the locator
ID: esri_mapping_LocatorGeneralPropertyPage

Name: Geocoding options
ID: esri_mapping_locatorGeocodingOptionsPropertyPage

Name: Input fields
ID: esri_mapping_locatorInputAddressFieldsPropertyPage

Name: Outputs
ID: esri_mapping_locatorOutputsPropertyPage

Name: Performance
ID: esri_mapping_locatorPerformancePropertyPage

Name: Place name alias table
ID: esri_mapping_locatorPlaceNameAliasTablePropertyPage

Name: Reference data tables
ID: esri_mapping_locatorReferenceDataTablesPropertyPage

Name: General
ID: esri_mapping_multiGeneralStandaloneTablePropertyPage

Name: General
ID: esri_mapping_multiGeneralStandaloneVideoPropertyPage

Name: General
ID: esri_mapping_multiLayerPropertySheet

Name: Travel Mode
ID: esri_mapping_naLayerTravelModePropertyPage

Name: Travel Modes
ID: esri_mapping_ndsLayerTravelModesPropertyPage

Name: Cache
ID: esri_mapping_pointCloudLayerCachePropertyPage

Name: Elevation
ID: esri_mapping_pointCloudLayerElevationPropertyPage

Name: Point Cloud Layer Filter
ID: esri_mapping_pointCloudLayerFilterPropertyPage

Name: General
ID: esri_mapping_pointCloudLayerGeneralPropertyPage

Name: Source
ID: esri_mapping_pointCloudLayerSourcePropertyPage
Condition: esri_mapping_dataLayerSelectedCondition

Name: Query Parameters
ID: esri_mapping_queryParametersPropertyPage
Condition: esri_mapping_queryDataSourceSelectedCondition

Name: Relates
ID: esri_mapping_relatesPropertyPage
Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: Relates
ID: esri_mapping_relatesPropertyPage
Condition: esri_mapping_subtypeValueLayerAndStreamServiceNotSelectedCondition

Name: Relates
ID: esri_mapping_relatesPropertyPage

Name: Scale Format
ID: esri_mapping_scaleFormatPropertyPage

Name: Standard Scales
ID: esri_mapping_scaleListPropertyPage

Name: Source
ID: esri_mapping_SourcePropertyPage

Name: Selection
ID: esri_mapping_standaloneSelectionPropertyPage

Name: Definition Query
ID: esri_mapping_standaloneTableDefinitionQueryPropertyPage

Name: Display
ID: esri_mapping_standaloneTableDisplayPropertyPage

Name: Indexes
ID: esri_mapping_StandaloneTableIndexesPropertyPage
Condition: esri_mapping_isSelectedTableValidForIndexesCondition

Name: Joins
ID: esri_mapping_standaloneTableJoinsPropertyPage

Name: Relates
ID: esri_mapping_standaloneTableRelatesPropertyPage

Name: Source
ID: esri_mapping_standaloneTableSourcePropertyPage

Name: Source
ID: esri_mapping_standaloneVideoSourcePropertyPage

Name: Stereo
ID: esri_mapping_stereoScopicPropertyPage
Condition: esri_mapping_stereoMapViewPane

Name: Subtype
ID: esri_mapping_subtypeLayersPropertyPage

Name: WMTS
ID: esri_mapping_tiledServiceLayerConfigurationPropertyPage
Condition: esri_mapping_WMTSServiceLayerSelectedCondition

Name: Transformation
ID: esri_mapping_transformationPropertyPage

Name: WFS
ID: esri_mapping_wfsPropertyPage
Condition: esri_mapping_WfsLayerSelectedCondition

Name: Layers
ID: esri_mapping_WMSLayersPropertyPage
Condition: esri_mapping_WMSServiceLayerSelectedCondition

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Open 2D Layers context menu
ID: esri_mapping_2DCategoryContextMenu

Name: Open scene context menu
ID: esri_mapping_3d_mapContextMenu

Name: Open 3D Layers context menu
ID: esri_mapping_3DCategoryContextMenu

Name: Add To New
ID: esri_mapping_addDataMenu

Name: Add
ID: esri_mapping_addStyleMenu

Name: Annotation sublayer properties
ID: esri_mapping_annotationSubLayerContextMenu

Name: Band Combinations
ID: esri_mapping_bandCombinationMenu

Name: View
ID: esri_mapping_basemapContextMenu

Name: Convert
ID: esri_mapping_basemapConvertMenu

Name: Open binning layer context menu
ID: esri_mapping_binningLayerContextMenu

Name: Open layer context menu
ID: esri_mapping_buildingDisciplineSceneLayerContextMenu

Name: Open layer context menu
ID: esri_mapping_buildingSceneLayerContextMenu

Name: View
ID: esri_mapping_containmentMapContextMenu

Name: Convert Coordinates
ID: esri_mapping_ConvertCoordinatesMenu

Name: Data Source
ID: esri_mapping_dataSourceContextMenu

Name: Design
ID: esri_mapping_designViewMenu

Name: Open elevation surface context menu
ID: esri_mapping_ElevationSourceContextMenu

Name: Open elevation surface category context menu
ID: esri_mapping_ElevationSurfaceCategoryContextMenu

Name: Open elevation surface context menu
ID: esri_mapping_ElevationSurfaceContextMenu

Name: Line of Sight
ID: esri_mapping_exploratoryLOSMenu

Name: Slice
ID: esri_mapping_exploratorySliceBoxMenu

Name: Slice
ID: esri_mapping_exploratorySliceCylinderMenu

Name: Slice
ID: esri_mapping_exploratorySliceRectMenu

Name: Slice
ID: esri_mapping_exploratorySliceSphereMenu

Name: View Dome
ID: esri_mapping_exploratoryViewDomeMenu

Name: Viewshed
ID: esri_mapping_exploratoryViewshedMenu

Name: View
ID: esri_mapping_FileStyleContextMenu

Name: View
ID: esri_mapping_FileStylxContextMenu

Name: Geocode Table
ID: esri_mapping_geocodetable_menu

Name: Open group layer context menu
ID: esri_mapping_groupLayerContextMenu

Name: Open image service context menu
ID: esri_mapping_imageServiceLayerContextMenu

Name: Import
ID: esri_mapping_importStyleMenu

Name: Open layer context menu
ID: esri_mapping_integratedMeshContextMenu

Name: Selection
ID: esri_mapping_integratedMeshsceneLayer_selectionSubMenu

ID: esri_mapping_kmlFeatureContextMenu

Name: Open KML layer context menu
ID: esri_mapping_kmlLayerContextMenu

ID: esri_mapping_kmlNonGeographicFeatureContextMenu

Name: Open label class context menu
ID: esri_mapping_labelClassMenu

Name: Paste
ID: esri_mapping_labelClassPasteMenu

Name: More
ID: esri_mapping_labelingOptionsMenu

Name: Labeling
ID: esri_mapping_labelingOptionsSubMenu

Name: Open LAS context menu
ID: esri_mapping_lasDatasetLayerContextMenu

Name: Locate Candidate
ID: esri_mapping_layercandidate_menu

Name: Layer Multiselect Candidate
ID: esri_mapping_layercandidate_multiselection_menu

Name: Open layer context menu
ID: esri_mapping_layerContextMenu

Name: Depth Priority
ID: esri_mapping_layerDepthPrioritySubMenu

Name: Locate Candidate
ID: esri_mapping_locatecandidate_menu

Name: Locate Multiselect Candidate
ID: esri_mapping_locatecandidate_multiselection_menu

Name: Open locator pane filter menu
ID: esri_mapping_locatorFilterMenu

Name: View
ID: esri_mapping_map2DContextMenu

Name: Convert
ID: esri_mapping_map2DConvertMenu

Name: View
ID: esri_mapping_map3DContextMenu

Name: Convert
ID: esri_mapping_map3DConvertMenu

Name: View
ID: esri_mapping_mapContainerContextMenu

Name: Open map context menu
ID: esri_mapping_mapContextMenu

Name: Convert
ID: esri_mapping_mapStereoConvertMenu

Name: Open raster mosaic boundary context menu
ID: esri_mapping_mosaicBoundarySubLayerContextMenu

Name: Open raster mosaic footprint context menu
ID: esri_mapping_mosaicFootprintSubLayerContextMenu

Name: Open raster mosaic image context menu
ID: esri_mapping_mosaicImageSubLayerContextMenu

Name: Open raster mosaic context menu
ID: esri_mapping_mosaicLayerContextMenu

Name: Open raster mosaic seamline context menu
ID: esri_mapping_mosaicSeamlineSubLayerContextMenu

Name: Open network analysis layer context menu
ID: esri_mapping_naLayerContextMenu

Name: Open network dataset layer context menu
ID: esri_mapping_networkDatasetLayerContextMenu

Name: View
ID: esri_mapping_networkDiagramContextMenu

Name: Open diagram layer context menu
ID: esri_mapping_networkDiagramLayerContextMenu

Name: New
ID: esri_mapping_newStyleMenu

Name: Open point cloud layer context menu
ID: esri_mapping_pointCloudLayerContextMenu

Name: Selection
ID: esri_mapping_popupToolContextMenu

Name: View
ID: esri_mapping_PortalStylxContextMenu

Name: Open raster layer context menu
ID: esri_mapping_rasterLayerContextMenu

Name: Selection
ID: esri_mapping_rasterSelectionSubMenu

Name: Selection
ID: esri_mapping_sceneLayer_selectionSubMenu

Name: Open layer context menu
ID: esri_mapping_scenelayerContextMenu

Name: Selection
ID: esri_mapping_selection2DContextMenu

Name: Selection
ID: esri_mapping_selection3DContextMenu

Name: Selection
ID: esri_mapping_selectionSubMenu

Name: Open service layer context menu
ID: esri_mapping_serviceLayerContextMenu

Name: Open standalone table context menu
ID: esri_mapping_standaloneTableContextMenu

Name: Open standalone video context menu
ID: esri_mapping_standaloneVideoContextMenu

Name: Open standalone video context menu
ID: esri_mapping_standaloneVideosCategoryContextMenu

Name: View
ID: esri_mapping_stereoMapContextMenu

Name: View
ID: esri_mapping_styleContainerContextMenu

Name: View
ID: esri_mapping_StyleContentContextMenu

Name: View
ID: esri_mapping_StyleContextMenu

Name: Item
ID: esri_mapping_StyleItemContextMenu

Name: Item
ID: esri_mapping_StyleItemProjectItemContextMenu

Name: Open subtype layer context menu
ID: esri_mapping_subtypeGroupLayerContextMenu

Name: Open subtype value layer context menu
ID: esri_mapping_subtypeValueLayerContextMenu

Name: Link Views
ID: esri_mapping_syncViewExtentMenu

Name: Open Terrain layer context menu
ID: esri_mapping_terrainLayerContextMenu

Name: Open TIN layer context menu
ID: esri_mapping_tinLayerContextMenu

Name: Open Content Pane Context Menu
ID: esri_mapping_tocContextMenu

Name: Open content pane filter menu
ID: esri_mapping_tocFilterMenu

Name: Open utility network layer context menu
ID: esri_mapping_utilityNetworkLayerContextMenu

Name: Open VectorTiles layer context menu
ID: esri_mapping_vectorTilesLayerContextMenu

Name: Open isosurface context menu
ID: esri_mapping_voxelIsosurfaceContextMenu

Name: Open isosurface group context menu
ID: esri_mapping_voxelIsosurfaceGroupContainerContextMenu

Name: Open isosurfaces container context menu
ID: esri_mapping_voxelIsosurfacesContainerContextMenu

Name: Open layer context menu
ID: esri_mapping_voxelLayerContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="minitoolbar">miniToolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_mapping_cutFillPolygonToolbar

ID: esri_mapping_profileCreatingToolbar

ID: esri_mapping_profileViewingToolbar

ID: esri_mapping_sliceBoxToolbar

ID: esri_mapping_sliceCylinderToolbar

ID: esri_mapping_slicePlaneToolbar

ID: esri_mapping_sliceSphereToolbar

```

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Mapping
ID: esri_mapping

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Path
ID: esri_mapping_animationFeedbackPalette

Name: Convert
ID: esri_mapping_convertMapPalette

Name: Link Views
ID: esri_mapping_syncViewExtentPalette

```

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Measure
ID: esri_mapping_measureToolPalette

Name: New Map
ID: esri_mapping_newMapPalette

Name: New Item
ID: esri_mapping_newStyleItem

Name: Select
ID: esri_mapping_rasterLayerSelectionMenu

Name: Operations
ID: esri_mapping_rasterLayerSelectionOperationMenu

Name: Select
ID: esri_mapping_selectToolPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Attribute Rules
ID: esri_mapping_attributeRulesPane

Name: Contingent Values
ID: esri_mapping_contingentValuesPane

Name: Domains
ID: esri_mapping_domainsPane

Name: Fields
ID: esri_mapping_fieldsPane

Name: Map
ID: esri_mapping_mapPane

Name: Subtypes
ID: esri_mapping_subtypesPane

Name: Versions
ID: esri_mapping_versionsPane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Annotation SubLayer Properties
ID: esri_mapping_annotationSubLayerPropertySheet

Name: Binning Properties
ID: esri_mapping_binningLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_buildingDisciplineSceneLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_buildingSceneLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_dynamicServiceLayerPropertySheet

Name: Elevation Source Properties
ID: esri_mapping_elevationSourcePropertySheet

Name: Feature Layer Properties
ID: esri_mapping_featureLayerPropertySheet

Name: Feature Layer Properties
ID: esri_mapping_featureMosaicSubLayerPropertySheet

Name: Group Layer Properties
ID: esri_mapping_groupLayerPropertySheet

Name: Scale Properties
ID: esri_mapping_heightSettingsPropertySheet

Name: Image Service Layer Properties
ID: esri_mapping_imageMosaicSubLayerPropertySheet

Name: Image Service Layer Properties
ID: esri_mapping_imageServiceLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_integratedMeshSceneServicelayerPropertySheet

Name: Layer Properties
ID: esri_mapping_kmlLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_layerPropertySheet

Name: Locator Properties
ID: esri_mapping_locatorCompositePropertySheet

Name: Locator Properties
ID: esri_mapping_locatorEaglePropertySheet

Name: Locator Properties
ID: esri_mapping_locatorPropertySheet

Name: Map Properties
ID: esri_mapping_mapPropertySheet

Name: Mosaic Layer Properties
ID: esri_mapping_mosaicLayerPropertySheet

Name: Multiple Annotation Sublayer Properties
ID: esri_mapping_multiAnnotationSubLayerPropertySheet

Name: Elevation Source Properties
ID: esri_mapping_multiElevationSourcePropertySheet

Name: Feature Layer Properties
ID: esri_mapping_multiFeatureLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_multiLayerPropertySheet

Name: Multiple Map Properties
ID: esri_mapping_multiMapPropertySheet

Name: Standalone Table Properties
ID: esri_mapping_multiStandaloneTablePropertySheet

Name: Standalone Video Properties
ID: esri_mapping_multiStandvideoVideoPropertySheet

Name: Network Analysis Layer Properties
ID: esri_mapping_naLayerPropertySheet

Name: Network Dataset Layer Properties
ID: esri_mapping_ndsLayerPropertySheet

Name: Network Diagram Layer Properties
ID: esri_mapping_networkDiagramLayerPropertySheet

Name: Parcel Fabric Layer Properties
ID: esri_mapping_parcelLayerPropertySheet

Name: Point Cloud Layer Properties
ID: esri_mapping_pointCloudLayerPropertySheet

Name: Raster Layer Properties
ID: esri_mapping_rasterLayerPropertySheet

Name: Scale Properties
ID: esri_mapping_scaleSettingsPropertySheet

Name: Layer Properties
ID: esri_mapping_sceneServicelayerPropertySheet

Name: Layer Properties
ID: esri_mapping_simpleLayerPropertySheet

Name: Standalone Table Properties
ID: esri_mapping_standaloneTablePropertySheet

Name: Standalone Video Properties
ID: esri_mapping_standaloneVideoPropertySheet

Name: Layer Properties
ID: esri_mapping_subtypeGroupLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_tiledServiceLayerPropertySheet

Name: Utility Network Layer Properties
ID: esri_mapping_utilityNetworkLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_vectorTileLayerPropertySheet

Name: Layer Properties
ID: esri_mapping_voxelLayerPropertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="splitbutton">splitButton</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Open new attribute rule gallery.
ID: esri_attributeRulesView_newCalculationRuleSplitButton

Name: Open add data dialog
ID: esri_mapping_addDataSplitButton

Name: Open append transition palette
ID: esri_mapping_animationAppendTransitionSplitButton

Name: Open current explore tool
ID: esri_mapping_exploreSplitButton

Name: Open current infographics
ID: esri_mapping_infographicSplitButton

Name: Open exploratory analysis palette
ID: esri_mapping_interactiveAnalysisSplitButton

Name: Open current layer symbology
ID: esri_mapping_layerBinsSymbologySplitButton

Name: Open current layer symbology
ID: esri_mapping_layerSymbologySplitButton

Name: Open current WMS sub layer symbology
ID: esri_mapping_layerSymbologyWMSSubLayerSplitButton

Name: Controls the display of point cloud points
ID: esri_mapping_pointCloudLayerSymbologySplitButton

Name: Open profile tool
ID: esri_mapping_profileViewSplitButton

Name: Choose a stretch type for the raster layer
ID: esri_mapping_rasterLayerStretchTypeSplitButton

Name: Open current raster layer symbology
ID: esri_mapping_rasterLayerSymbologySplitButton

```

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="subgroup">subgroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_mapping_designView_editBtns

ID: esri_mapping_mapSubGroup

```

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Annotation Layer
ID: esri_mapping_annotationLayerTabGroup

Name: Building
ID: esri_mapping_bimLayerTabGroup

Name: Binning
ID: esri_mapping_BinningTabGroup

Name: Building Scene Layer
ID: esri_mapping_buildingSceneLayerTabGroup

Name: CAD Layer
ID: esri_mapping_cadLayerTabGroup

Name: Data Source
ID: esri_mapping_DataSourceTabGroup

Name: Dimension Layer
ID: esri_mapping_dimensionLayerTabGroup

Name: Elevation Surface
ID: esri_mapping_elevationSurfaceTabGroup

Name: Feature Layer
ID: esri_mapping_featureLayerTabGroup

Name: Image Service Layer
ID: esri_mapping_imageServiceLayerTabGroup

Name: KML Layer
ID: esri_mapping_kmlLayerTabGroup

Name: Legend Class
ID: esri_mapping_legendClassTabGroup

Name: Manage
ID: esri_mapping_MappingTabGroup

Name: Map
ID: esri_mapping_mapTabGroup

Name: Layer
ID: esri_mapping_mixedLayerTabGroup

Name: Image Layer
ID: esri_mapping_mosaicImageSubLayerTabGroup

Name: Mosaic Layer
ID: esri_mapping_mosaicLayerTabGroup

Name: Point Cloud Layer
ID: esri_mapping_pointCloudLayerTabGroup

Name: Raster Layer
ID: esri_mapping_rasterLayerTabGroup

Name: Scene Layer
ID: esri_mapping_sceneLayerTabGroup

Name: Stream Layer
ID: esri_mapping_streamLayerTabGroup

Name: Manage
ID: esri_mapping_StyleTabGroup

Name: Subtype Group Layer
ID: esri_mapping_subtypeGroupLayerTabGroup

Name: Standalone Table
ID: esri_mapping_tableLayerTabGroup

Name: Table
ID: esri_mapping_TableViewTabGroup

Name: Vector Tile Layer
ID: esri_mapping_vectorTileLayerTabGroup

Name: Layer
ID: esri_mapping_wmsSubLayerTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Analysis
ID: esri_mapping_analysisTab
Condition: esri_mapping_mapOrDesignViewPanes

Name: Animation
ID: esri_mapping_animationTab
Condition: esri_mapping_animationEnabledCondition

Name: Appearance
ID: esri_mapping_annotationLayerAppearanceTab
Condition: esri_mapping_onlyAnnotationLayersSelectedCondition

Name: Data
ID: esri_mapping_annotationLayerDataTab
Condition: esri_mapping_onlyAnnotationLayersSelectedCondition

Name: Manage
ID: esri_mapping_BimCompositeContextualTab
Condition: esri_mapping_onlyBimCompositeLayerSelectedCondition

Name: Manage
ID: esri_mapping_BimContextualTab
Condition: esri_mapping_onlyBimLayerSelectedCondition

Name: Bin
ID: esri_mapping_binContextualTab
Condition: esri_mapping_singleBinningLayerSelectedCondition

Name: Manage
ID: esri_mapping_buildingSceneLayerDataTab
Condition: esri_mapping_buildingSceneLayersSelectedCondition

Name: Data
ID: esri_mapping_dataLayerDataTab
Condition: esri_mapping_onlyTableLayersSelectedCondition

Name: Versioning
ID: esri_mapping_datasourceVersionTab
Condition: esri_mapping_itemSelectedIsVersionableCondition

Name: Appearance
ID: esri_mapping_dimensionLayerAppearanceTab
Condition: esri_mapping_onlyDimensionLayersSelectedCondition

Name: Data
ID: esri_mapping_dimensionLayerDataTab
Condition: esri_mapping_onlyDimensionLayersSelectedCondition

Name: Appearance
ID: esri_mapping_elevationSurfacesAppearanceTab
Condition: esri_mapping_ElevationSurfaceSelectedCondition

Name: Appearance
ID: esri_mapping_featureLayerAppearanceTab
Condition: esri_mapping_onlyFeatureLayersSelectedCondition

Name: Manage
ID: esri_mapping_featureLayerCadTab
Condition: esri_mapping_onlyCadLayerSelectedCondition

Name: Data
ID: esri_mapping_featureLayerDataTab
Condition: esri_mapping_onlyFeatureLayersSelectedCondition

Name: Georeference
ID: esri_mapping_georeference_GeoreferenceTab
Condition: esri_mapping_SceneGeoreferenceCondition

Name: Attribute Rules
ID: esri_mapping_homeAttributeRulesViewTab
Condition: esri_mapping_attributeRulesPane

Name: Contingent Values
ID: esri_mapping_homeContingentValuesViewTab
Condition: esri_mapping_contingentValuesPane

Name: Fields
ID: esri_mapping_homeDesignViewTab
Condition: esri_mapping_fieldsPane

Name: Domains
ID: esri_mapping_homeDomainsViewTab
Condition: esri_mapping_domainsPane

Name: Subtypes
ID: esri_mapping_homeSubtypesViewTab
Condition: esri_mapping_subtypesPane

Name: Map
ID: esri_mapping_homeTab
Condition: esri_mapping_pane_core

Name: Versions
ID: esri_mapping_homeVersionManagerViewTab
Condition: esri_mapping_versionsPane

Name: Appearance
ID: esri_mapping_imageServiceLayerAppearanceTab
Condition: esri_mapping_onlyImageServiceLayersSelectedCondition

Name: Data
ID: esri_mapping_imageServiceLayerDataTab
Condition: esri_mapping_onlyImageServiceLayersSelectedCondition

Name: Insert
ID: esri_mapping_insertTab
Condition: esri_mapping_mapOrDesignViewPanes

Name: Appearance
ID: esri_mapping_integratedMeshLayerAppearanceTab
Condition: esri_mapping_onlyIntegratedMeshLayersSelectedCondition

Name: Appearance
ID: esri_mapping_kmlLayerAppearanceTab
Condition: esri_mapping_kmlLayersSelectedCondition

Name: Labeling
ID: esri_mapping_kmlLayerLabelingTab
Condition: esri_mapping_kmlLayersSelectedCondition

Name: Labeling
ID: esri_mapping_labelingTab
Condition: esri_mapping_onlyFeatureLayersSelectedCondition

Name: Mapping
ID: esri_mapping_MapContainer
Condition: esri_MappingContainer

Name: Appearance
ID: esri_mapping_mixedLayerAppearanceTab
Condition: esri_mapping_mixedLayersSelectedCondition

Name: Appearance
ID: esri_mapping_mosaicImageSubLayerAppearanceTab
Condition: esri_mapping_onlyMosaicImageSubLayersSelectedCondition

Name: Data
ID: esri_mapping_mosaicImageSubLayerDataTab
Condition: esri_mapping_onlyMosaicImageSubLayersSelectedCondition

Name: Appearance
ID: esri_mapping_mosaicLayerAppearanceTab
Condition: esri_mapping_onlyMosaicLayersSelectedCondition

Name: Data
ID: esri_mapping_mosaicLayerDataTab
Condition: esri_mapping_onlyMosaicLayersSelectedCondition

Name: Appearance
ID: esri_mapping_pointCloudLayerAppearanceTab
Condition: esri_mapping_onlyPointCloudLayersSelectedCondition

Name: Range
ID: esri_mapping_rangeTab
Condition: esri_mapping_rangeEnabledCondition

Name: Appearance
ID: esri_mapping_rasterLayerAppearanceTab
Condition: esri_mapping_onlyRasterLayersSelectedCondition

Name: Data
ID: esri_mapping_rasterLayerDataTab
Condition: esri_mapping_onlyRasterLayersSelectedCondition

Name: Appearance
ID: esri_mapping_sceneLayerAppearanceTab
Condition: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition

Name: Data
ID: esri_mapping_sceneLayerDataTab
Condition: esri_mapping_only3DObjectLayersOr3DPointLayersSelectedCondition

Name: Appearance
ID: esri_mapping_streamLayerAppearanceTab
Condition: esri_mapping_streamLayerWithNoTrackIdSelectedCondition

Name: Data
ID: esri_mapping_streamLayerDataTab
Condition: esri_mapping_onlyStreamLayersSelectedCondition

Name: Labeling
ID: esri_mapping_streamLayerLabelingTab
Condition: esri_mapping_onlyStreamLayersSelectedCondition

Name: Appearance
ID: esri_mapping_streamLayerWithTrackIdAppearanceTab
Condition: esri_mapping_streamLayerWithTrackIdSelectedCondition

Name: Styles
ID: esri_mapping_StylesTab
Condition: esri_StylesContainer

Name: Appearance
ID: esri_mapping_subtypeGroupLayerAppearanceTab
Condition: esri_mapping_onlySubtypeGroupLayersSelectedCondition

Name: Data
ID: esri_mapping_subtypeGroupLayerDataTab
Condition: esri_mapping_onlySubtypeGroupLayersSelectedCondition

Name: View
ID: esri_mapping_tableTab
Condition: esri_editing_tableOpenCondition

Name: Time
ID: esri_mapping_timeTab
Condition: esri_mapping_timeEnabledCondition

Name: Appearance
ID: esri_mapping_vectorTileLayerAppearanceTab
Condition: esri_mapping_vectorTileLayersSelectedCondition

Name: View
ID: esri_mapping_viewTab
Condition: esri_mapping_mapOrDesignViewPanes

Name: Appearance
ID: esri_mapping_wmsSubLayerAppearanceTab
Condition: esri_mapping_WMSSubLayerSelectedCondition

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="toolbar">toolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: elevationSurfaceDrawingToolbar

ID: elevationSurfaceRibbonToolbar

ID: esri_mapping_kmlLabelTextSymbolFontToolbar

ID: esri_mapping_labelClassExpressionToolbar

ID: esri_mapping_labelClassNameToolbar

ID: esri_mapping_labelTextSymbolFontToolbar

ID: esri_mapping_layerExtrusionToolbar

ID: esri_mapping_layerFlickerToolbar

ID: esri_mapping_layerTransparencyToolbar

ID: esri_mapping_rangeAliasLayerSourceToolbar

ID: esri_mapping_rangeNameToolbar

```



Click this link to view [ADMapping.daml](../blob/master/DAML/ADMapping.daml.xml).
