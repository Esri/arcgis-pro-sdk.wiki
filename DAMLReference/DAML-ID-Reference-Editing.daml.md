```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/23/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```


Click this link to view [Editing.daml](../blob/master/DAML/Editing.daml.xml).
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

Name: Absolute X,Y,Z...
ID: esri_editing_AbsoluteXYZContextMenuItem

Name: Add to Favorites
ID: esri_editing_addFavoriteCommand

Name: Add To Feature Class
ID: esri_editing_addToFeatureClass
Condition: esri_editing_PointTemplate_condition

Name: Align Edge
ID: esri_editing_AlignEdgeCommand
Condition: esri_editing_TopologyCondition

Name: Align Features
ID: esri_editing_AlignFeaturesCommand
Condition: esri_editing_EditingMapCondition

Name: Align Parcels
ID: esri_editing_AlignParcels
Condition: esri_editing_EditingMapCondition

Name: All Caps
ID: esri_editing_AllCapsText
Condition: esri_editing_EditingMapCondition

Name: Angle...
ID: esri_editing_AngleCommand

Name: Add Leader
ID: esri_editing_annotationAddLeaderButton

Name: Convert to Multiple Parts
ID: esri_editing_annotationConvertToMultiPartButton

Name: Convert to Single Part
ID: esri_editing_annotationConvertToSinglePartButton

Name: Delete Leader
ID: esri_editing_annotationDeleteLeaderButton

Name: Flip Annotation
ID: esri_editing_annotationFlipAnnotationButton

Name: Flip Annotation
ID: esri_editing_annotationFlipAnnotationToolbarButton

Name: Follow Feature Mode
ID: esri_editing_annotationFollowFeatureModeButton

Name: Follow this Feature
ID: esri_editing_annotationFollowThisFeatureButton

Name: Curved
ID: esri_editing_annotationMakeCurvedButton

Name: Horizontal
ID: esri_editing_annotationMakeHorizontalButton

Name: Straight
ID: esri_editing_annotationMakeStraightButton

Name: Stack
ID: esri_editing_annotationStackButton

Name: Toggle Side
ID: esri_editing_annotationTabToggleSide

Name: Toggle Side
ID: esri_editing_annotationToggleSide

Name: Unstack
ID: esri_editing_annotationUnstackButton

Name: Arc Segment
ID: esri_editing_ArcConstructor
Condition: esri_editing_LineSketch_condition

Name: Add New To Relationship
ID: esri_editing_Attributes_AddNewToRelationshipContextMenuItem

Name: Add Selected To Relationship
ID: esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem

Name: Add To Map
ID: esri_editing_Attributes_AddToMapContextMenuItem

Name: Clear Selection
ID: esri_editing_Attributes_ClearSelectionContextMenuItem

Name: Copy Attributes
ID: esri_editing_Attributes_CopyAttributesContextMenuItem

Name: Delete
ID: esri_editing_Attributes_DeleteSelectionContextMenuItem

Name: Flash
ID: esri_editing_Attributes_FlashSelectionContextMenuItem

Name: Layer Properties
ID: esri_editing_Attributes_LayerPropertiesContextMenuItem

Name: New Template From Feature
ID: esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem

Name: Only Select This
ID: esri_editing_Attributes_OnlySelectThisContextMenuItem

Name: Open New Pinned Pop-up
ID: esri_editing_Attributes_OpenPinnedPopupSelectionContextMenuItem

Name: Open Pop-up
ID: esri_editing_Attributes_OpenPopupSelectionContextMenuItem

Name: Attribute Table
ID: esri_editing_Attributes_OpenTableContextMenuItem

Name: Attribute Table Showing Selection
ID: esri_editing_Attributes_OpenTableWithSelectionContextMenuItem

Name: Pan To
ID: esri_editing_Attributes_PanToSelectionContextMenuItem

Name: Paste Attributes
ID: esri_editing_Attributes_PasteAttributesContextMenuItem

Name: Remove All From Relationship
ID: esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem

Name: Remove From Relationship
ID: esri_editing_Attributes_RemoveFromRelationshipContextMenuItem

Name: Select
ID: esri_editing_Attributes_SelectContextMenuItem

Name: Standalone Table Properties
ID: esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem

Name: Unselect
ID: esri_editing_Attributes_UnselectContextMenuItem

Name: Zoom To
ID: esri_editing_Attributes_ZoomToSelectionContextMenuItem

Name: Transfer Attributes
ID: esri_editing_AttributeTransfer
Condition: esri_editing_EditingMapCondition

Name: Start Deleting Vertices
ID: esri_editing_beginDeleteMode

Name: Start Adding Vertices
ID: esri_editing_beginInsertMode

Name: Bezier Curve Segment
ID: esri_editing_BezierConstructor
Condition: esri_editing_LineSketch_condition

Name: Buffer
ID: esri_editing_BufferFeatures
Condition: esri_editing_EditingMapCondition

Name: Change Parcel Type
ID: esri_editing_changeParcelType
Condition: esri_editing_EditingMapCondition

Name: To Bezier Curve
ID: esri_editing_changesegment_ToBezierCurveCommand

Name: To Circular Arc
ID: esri_editing_changesegment_ToCircularArcCommand

Name: To Line
ID: esri_editing_changesegment_ToLineCommand

Name: Circular Arc...
ID: esri_editing_CircularArcContextMenuItem

Name: Cancel
ID: esri_editing_ClearSketch

Name: Delete Slice
ID: esri_editing_clearSlice

Name: Clip
ID: esri_editing_ClipCommand
Condition: esri_editing_2DMapCondition

Name: Create Points Along Line
ID: esri_editing_ConstructPointsAlongLineCommand
Condition: esri_editing_EditingMapCondition

Name: Construct Polygons
ID: esri_editing_ConstructPolygons
Condition: esri_editing_2DMapCondition

Name: Continue Feature
ID: esri_editing_ContinueFeature
Condition: esri_editing_EditingMapCondition

Name: Copy Lines To
ID: esri_editing_copyLinesToParcelType
Condition: esri_editing_activeParcelRecordCondition

Name: Copy Parallel
ID: esri_editing_CopyParallel
Condition: esri_editing_EditingMapCondition

Name: Create all templates
ID: esri_editing_CreateAllTemplates

Name: New Record
ID: esri_editing_createNewRecord
Condition: esri_editing_parcelToolsVisibleCondition

Name: Create Seeds
ID: esri_editing_createParcelSeeds
Condition: esri_editing_activeParcelRecordCondition

Name: Customize...
ID: esri_editing_CustomizeGalleryButton
Condition: esri_editing_EditingMapCondition

Name: Customize...
ID: esri_editing_CustomizeParcelGalleryButton
Condition: esri_editing_EditingMapCondition

Name: Cycle through
ID: esri_editing_CycleThroughFindText
Condition: esri_editing_EditingMapCondition

Name: Deflection...
ID: esri_editing_DeflectionContextMenuItem

Name: Delete all templates
ID: esri_editing_DeleteAllTemplates

Name: Delete Parcels
ID: esri_editing_deleteParcels
Condition: esri_editing_EditingMapCondition

Name: Delete Vertex
ID: esri_editing_DeleteVertexContextMenuItem

Name: Delete
ID: esri_editing_DelSelFeaturesBtn
Condition: esri_editing_EditingMapCondition

Name: Delete (Shortcut)
ID: esri_editing_DelSelFeaturesShortcut
Condition: esri_editing_EditingMapCondition

Name: Delta X,Y,Z...
ID: esri_editing_DeltaXYZContextMenuItem

Name: Direction...
ID: esri_editing_DirectionContextMenuItem

Name: Direction/Distance...
ID: esri_editing_DirectionDistanceContextMenuItem

Name: Discard
ID: esri_editing_DiscardEditsBtn
Condition: esri_editing_CanDiscardCondition

Name: Distance...
ID: esri_editing_DistanceContextMenuItem

Name: Distance Distance
ID: esri_editing_DistanceDistanceConstructor
Condition: esri_editing_EditingMapCondition

Name: Switch Solution
ID: esri_editing_DistanceDistanceSwitchSolution

Name: Divide
ID: esri_editing_DivideCommand
Condition: esri_editing_EditingMapCondition

Name: Duplicate Parcels
ID: esri_editing_duplicateParcels
Condition: esri_editing_activeParcelRecordCondition

Name: Duplicate Vertical
ID: esri_editing_DuplicateVerticalCommand
Condition: esri_editing_EditingMapCondition

Name: Duplicate Vertical
ID: esri_editing_DuplicateVerticalContextMenuItem
Condition: esri_editing_EditingMapCondition

Name: Add
ID: esri_editing_EditVerticesAdd

Name: Continue Feature
ID: esri_editing_EditVerticesContinue
Condition: esri_editing_EditingMapCondition

Name: Delete
ID: esri_editing_EditVerticesDelete

Name: Vertices
ID: esri_editing_EditVerticesModifyFeature
Condition: esri_editing_EditingMapCondition

Name: Move
ID: esri_editing_EditVerticesMove
Condition: esri_editing_EditingMapCondition

Name: Normal
ID: esri_editing_EditVerticesNormal

Name: Rotate
ID: esri_editing_EditVerticesRotate
Condition: esri_editing_EditingMapCondition

Name: Scale
ID: esri_editing_EditVerticesScale
Condition: esri_editing_EditingMapCondition

Name: Annotation
ID: esri_editing_EditVerticesText
Condition: esri_editing_2DMapCondition

Name: Height...
ID: esri_editing_EllipseHeightContextMenuItem

Name: Width...
ID: esri_editing_EllipseWidthContextMenuItem

Name: Stop Deleting Vertices
ID: esri_editing_endDeleteMode

Name: Stop Adding Vertices
ID: esri_editing_endInsertMode

Name: End Point Arc Segment
ID: esri_editing_EndPointArcConstructor
Condition: esri_editing_LineSketch_condition

Name: Clear
ID: esri_editing_errorInspectorClearSelectionButton

Name: Flash
ID: esri_editing_errorInspectorFlashButton

Name: Map Extent
ID: esri_editing_errorInspectorMapExtentFilter

Name: Clear Exception
ID: esri_editing_errorInspectorMarkAsErrors

Name: Mark As Exception
ID: esri_editing_errorInspectorMarkAsExceptions

Name: Pan To
ID: esri_editing_errorInspectorPanToButton

Name: Pop-up
ID: esri_editing_errorInspectorPopupButton

Name: All
ID: esri_editing_errorInspectorSelectAllButton

Name: Features
ID: esri_editing_errorInspectorSelectErrorFeatures

Name: Select/Unselect
ID: esri_editing_errorInspectorSelectRowButton

Name: Switch
ID: esri_editing_errorInspectorSwitchSelButton

Name: Show Editor Tracking
ID: esri_editing_errorInspectorToggleEditorTracking

Name: Show Shape Length/Area
ID: esri_editing_errorInspectorToggleShapeLengthArea

Name: Show Status
ID: esri_editing_errorInspectorToggleShowStatus
Condition: esri_editing_ReviewerHasRegistryKeyCondition

Name: Rules
ID: esri_editing_errorInspectorTopologyRuleFilter

Name: Rule Description...
ID: esri_editing_errorInspectorTopologyShowRuleButton

Name: Validate Extent
ID: esri_editing_errorInspectorValidateExtent

Name: Zoom To
ID: esri_editing_errorInspectorZoomToButton

Name: Zoom To
ID: esri_editing_errorInspectorZoomToSelectedButton

Name: Explode
ID: esri_editing_ExplodeFeatures
Condition: esri_editing_EditingMapCondition

Name: Extend or Trim
ID: esri_editing_ExtendTrimFeatures
Condition: esri_editing_2DMapCondition

Name: Fillet
ID: esri_editing_Fillet
Condition: esri_editing_2DMapCondition

Name: Set Radius...
ID: esri_editing_FilletRadiusContextMenuItem

Name: Fixed Radius
ID: esri_editing_FilletSetFixedRadiusContextMenuItem

Name: Find Text
ID: esri_editing_FindTextContextMenuItem

Name: Finish
ID: esri_editing_FinishSketch
Condition: esri_editing_EditingMapCondition

Name: Finish Part
ID: esri_editing_FinishSketchPart
Condition: esri_editing_EditingMapCondition

Name: Flash Feature
ID: esri_editing_FlashFeatureButton

Name: Follow Feature Options...
ID: esri_editing_FollowFeatureOptionsButton

Name: Generalize
ID: esri_editing_GeneralizeCommand
Condition: esri_editing_2DMapCondition

Name: Cancel
ID: esri_editing_GridCancel
Condition: esri_editing_EditingMapCondition

Name: Commit
ID: esri_editing_GridCommit
Condition: esri_editing_EditingMapCondition

Name: Set Origin and Rotation
ID: esri_editing_GridSetOriginAndRotationCommand
Condition: esri_editing_EditingMapCondition

Name: Set Origin
ID: esri_editing_GridSetOriginCommand
Condition: esri_editing_EditingMapCondition

Name: Set Rotation
ID: esri_editing_GridSetRotationCommand
Condition: esri_editing_EditingMapCondition

Name: Draw the ground line and the grid line
ID: esri_editing_GroundToGrid_DigitizeGroundAndGrid
Condition: esri_editing_EditingMapCondition

Name: Enter the ground line and draw the grid line
ID: esri_editing_GroundToGrid_EnterGroundDigitizeGrid
Condition: esri_editing_EditingMapCondition

Name: Group by function
ID: esri_editing_groupByFunction

Name: Height...
ID: esri_editing_HeightContextMenuItem

Name: Height...
ID: esri_editing_HeightFacePullContextMenuItem

Name: Hide Vertices
ID: esri_editing_HideVertices

Name: Add Vertex
ID: esri_editing_InsertVertexContextMenuItem

Name: Intersection
ID: esri_editing_IntersectionConstructor
Condition: esri_editing_EditingMapCondition

Name: Large Icons
ID: esri_editing_largeView

Name: Line
ID: esri_editing_LineConstructor
Condition: esri_editing_LineSketch_condition

Name: List
ID: esri_editing_listView

Name: Make this the only editable layer
ID: esri_editing_MakeOnlyEditableLayerCommand
Condition: esri_mapping_singleEditingEligibleLayerSelectedCondition

Name: Set Active Record
ID: esri_editing_manage_records_ActivateRecord

Name: Assign Selection To Record
ID: esri_editing_manage_records_AssignFeaturesToRecord
Condition: esri_editing_parcelPolygonOrLinesSelectedCondition

Name: Delete Records
ID: esri_editing_manage_records_DeleteRecords
Condition: esri_editing_EditingMapCondition

Name: Pan To Records
ID: esri_editing_manage_records_PanToRecords

Name: Attribute Table Showing Selection
ID: esri_editing_manage_records_RecordAttributes

Name: Properties
ID: esri_editing_manage_records_RecordProperties
Condition: esri_editing_EditingMapCondition

Name: Select Features In Records
ID: esri_editing_manage_records_SelectFeaturesInRecords

Name: Select Records
ID: esri_editing_manage_records_SelectRecords

Name: Zoom To Records
ID: esri_editing_manage_records_ZoomToRecords

Name: Merge
ID: esri_editing_MergeFeatures
Condition: esri_editing_EditingMapCondition

Name: Midpoint
ID: esri_editing_MidpointConstructor
Condition: esri_editing_EditingMapCondition

Name: Move...
ID: esri_editing_MoveContextMenuItem

Name: Move To...
ID: esri_editing_MoveToContextMenuItem

Name: Move To
ID: esri_editing_MoveToFeatures
Condition: esri_editing_EditingMapCondition

Name: Properties
ID: esri_editing_MpModelSelectorProperties

Name: Offset
ID: esri_editing_OffsetCommand
Condition: esri_editing_EditingMapCondition

Name: Set Editing Options
ID: esri_editing_openEditingOptionsButton

Name: Set Editor Settings
ID: esri_editing_openEditingSettingsButton

Name: Field Mapping...
ID: esri_editing_openFieldMappingSettingsButton

Name: Pan to Feature
ID: esri_editing_PanToFeatureButton

Name: Parallel
ID: esri_editing_ParallelContextMenuItem

Name: Attribute Table Showing Selection
ID: esri_editing_parcel_HUD_ActiveRecordAttributeTable
Condition: esri_editing_activeParcelRecordCondition

Name: Properties
ID: esri_editing_parcel_HUD_ActiveRecordProperties
Condition: esri_editing_activeParcelRecordCondition

Name: Assign Selection To Record
ID: esri_editing_parcel_HUD_AssignFeaturesToActiveRecord
Condition: esri_editing_activeRecordAndParcelPolygonsOrLinesSelectedCondition

Name: Manage Records
ID: esri_editing_parcel_HUD_ManageRecords
Condition: esri_editing_parcelToolsVisibleCondition

Name: Pan To Record
ID: esri_editing_parcel_HUD_PanToActiveRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Select Record
ID: esri_editing_parcel_HUD_SelectActiveRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Select Features In Active Record
ID: esri_editing_parcel_HUD_SelectFeaturesInActvieRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Zoom To Record
ID: esri_editing_parcel_HUD_ZoomToActiveRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Build Active
ID: esri_editing_parcelBuildActiveRecordButton
Condition: esri_editing_activeParcelRecordCondition

Name: Build Extent
ID: esri_editing_parcelBuildButton
Condition: esri_editing_EditingMapCondition

Name: Show Only Active
ID: esri_editing_parcelShowOnlyActive
Condition: esri_editing_activeParcelRecordCondition

Name: Show Only Active Off
ID: esri_editing_parcelShowOnlyActiveOff
Condition: esri_editing_activeParcelRecordCondition

Name: Show Only Active On
ID: esri_editing_parcelShowOnlyActiveOn
Condition: esri_editing_activeParcelRecordCondition

Name: Perpendicular
ID: esri_editing_PerpendicularContextMenuItem

Name: Planarize
ID: esri_editing_PlanarizeLineFeatures
Condition: esri_editing_EditingMapCondition

Name: Point
ID: esri_editing_PointConstructor
Condition: esri_editing_EditingMapCondition

Name: Multipatch Texture
ID: esri_editing_PushPullTextureCommand
Condition: esri_editing_3DMapCondition

Name: Radius...
ID: esri_editing_RadiusContextMenuItem

Name: All Addresses
ID: esri_editing_rematchAllAddresses
Condition: esri_editing_EditingMapCondition

Name: Default Sort Order
ID: esri_editing_rematchDefaultSortOrder
Condition: esri_editing_EditingMapCondition

Name: Map All Suggestions
ID: esri_editing_rematchMapAllSuggestions
Condition: esri_editing_EditingMapCondition

Name: Custom Query
ID: esri_editing_rematchQueryCustom
Condition: esri_editing_EditingMapCondition

Name: Matched Addresses with Candidates Tied
ID: esri_editing_rematchQueryMatchedTied
Condition: esri_editing_EditingMapCondition

Name: Matched Addresses with Score 80 - 100
ID: esri_editing_rematchQueryScoreAbove80
Condition: esri_editing_EditingMapCondition

Name: Matched Addresses with Score below 80
ID: esri_editing_rematchQueryScoreBelow80
Condition: esri_editing_EditingMapCondition

Name: Unmatched Addresses
ID: esri_editing_rematchQueryUnmatched
Condition: esri_editing_EditingMapCondition

Name: Unmatched Addresses with Candidates Tied
ID: esri_editing_rematchQueryUnmatchedTied
Condition: esri_editing_EditingMapCondition

Name: Remove from Favorites
ID: esri_editing_removeFavoriteCommand

Name: Replace Geometry
ID: esri_editing_ReplaceGeometry
Condition: esri_editing_EditingMapCondition

Name: Replace Multipatch
ID: esri_editing_ReplaceMultiPatchContextCommand
Condition: esri_editing_EditingMapCondition

Name: Replace Sketch...
ID: esri_editing_ReplaceSketchContextMenuItem

Name: Reshape
ID: esri_editing_ReshapeCommand
Condition: esri_editing_EditingMapCondition

Name: Restart showing the constant elevation plane
ID: esri_editing_RestartShowingConstantZPlane

Name: Reverse Direction
ID: esri_editing_ReverseDirectionContextMenuItem

Name: Right Angle
ID: esri_editing_RightAngleCommand
Condition: esri_editing_2DMapCondition

Name: Line at right angle
ID: esri_editing_RightAngleLineConstructor
Condition: esri_editing_LineSketch_condition

Name: Save
ID: esri_editing_SaveEditsBtn
Condition: esri_editing_CanSaveCondition

Name: Scale...
ID: esri_editing_ScaleFactorCommand

Name: Segment Deflection...
ID: esri_editing_SegmentDeflectionContextMenuItem

Name: Select all
ID: esri_editing_SelectAllText
Condition: esri_editing_EditingMapCondition

Name: Select Features
ID: esri_editing_SelectFeaturesInActiveRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Sequential Numbering
ID: esri_editing_SeqNum
Condition: esri_mapping_mapPane

Name: Set Current
ID: esri_editing_SetParcelsAsCurrent
Condition: esri_editing_parcelPolygonOrLinesSelectedCondition

Name: Set Historic
ID: esri_editing_SetParcelsAsHistoric
Condition: esri_editing_activeRecordAndParcelPolygonsOrLinesSelectedCondition

Name: Attributes
ID: esri_editing_ShowAttributes
Condition: esri_mapping_mapPane

Name: Create
ID: esri_editing_ShowCreateFeaturesBtn
Condition: esri_editing_EditingMapCondition

Name: Editing
ID: esri_editing_ShowEditablityTOC
Condition: esri_mapping_mapPane

Name: Modify
ID: esri_editing_ShowEditFeaturesBtn
Condition: esri_editing_EditingMapCondition

Name: All Tools...
ID: esri_editing_ShowEditFeaturesFromGallery
Condition: esri_editing_EditingMapCondition

Name: Error Inspector
ID: esri_editing_ShowErrorInspectorBtn

Name: Error Inspector
ID: esri_editing_ShowGdbErrorsErrorInspectorBtn

Name: Templates
ID: esri_editing_ShowManageTemplatesBtn
Condition: esri_editing_EditingMapCondition

Name: Error Inspector
ID: esri_editing_ShowParcelErrorInspectorBtn

Name: New
ID: esri_editing_ShowParcelRecordNew
Condition: esri_mapping_mapPane

Name: Manage
ID: esri_editing_ShowParcelRecordSearch
Condition: esri_mapping_mapPane

Name: Status
ID: esri_editing_ShowStatusBtn

Name: Error Inspector
ID: esri_editing_ShowTopologyErrorInspectorBtn

Name: Show Vertices
ID: esri_editing_ShowVertices
Condition: esri_editing_showVertices_condition

Name: Circle Tool
ID: esri_editing_SketchCircleLine
Condition: esri_editing_EditingMapCondition

Name: Circle Tool
ID: esri_editing_SketchCirclePolygon
Condition: esri_editing_EditingMapCondition

Name: Three Point Circle Tool
ID: esri_editing_SketchLineThreePointCircle
Condition: esri_editing_EditingMapCondition

Name: Three Point Circle Polygon Tool
ID: esri_editing_SketchPolygonThreePointCircle
Condition: esri_editing_EditingMapCondition

Name: Slice Multipatch
ID: esri_editing_SliceMultipatchCommand
Condition: esri_editing_isSliceVisibleCondition

Name: Small Caps
ID: esri_editing_SmallCapsText
Condition: esri_editing_EditingMapCondition

Name: Small Icons
ID: esri_editing_smallView

Name: Move to Input
ID: esri_editing_SplitByFeature_MoveToInputSelectionContextMenuItem

Name: Move to Target
ID: esri_editing_SplitByFeature_MoveToTargetSelectionContextMenuItem

Name: Split
ID: esri_editing_SplitCommand
Condition: esri_editing_EditingMapCondition

Name: Square and Finish
ID: esri_editing_SquareAndFinishCommand

Name: Start Editing
ID: esri_editing_StartEditingBtn

Name: Start Grabbing Height From View
ID: esri_editing_StartGrabbingCurrentZ

Name: Start Quick Selection mode
ID: esri_editing_StartQuickSelection

Name: Stop Editing
ID: esri_editing_StopEditingBtn

Name: Stop Grabbing Height From View
ID: esri_editing_StopGrabbingCurrentZ

Name: Stop Quick Selection mode
ID: esri_editing_StopQuickSelection

Name: Stop showing the constant elevation plane
ID: esri_editing_StopShowingConstantZPlane

Name: Streaming
ID: esri_editing_StreamConstructor
Condition: esri_editing_streamConstructor_condition

Name: Streaming Options...
ID: esri_editing_StreamingOptions

Name: Stretch Topology
ID: esri_editing_StretchTopology
Condition: esri_editing_EditingMapCondition

Name: Subscript
ID: esri_editing_SubscriptText
Condition: esri_editing_EditingMapCondition

Name: Superscript
ID: esri_editing_SuperscriptText
Condition: esri_editing_EditingMapCondition

Name: Switch
ID: esri_editing_SwitchParcelSelection
Condition: esri_editing_parcelPolygonOrLinesSelectedCondition

Name: Extent
ID: esri_editing_table_extentFilterButton

Name: Aliases
ID: esri_editing_table_fieldsShowAliasButton

Name: Show All
ID: esri_editing_table_fieldsShowAllButton
Condition: esri_editing_tablePane

Name: Fields
ID: esri_editing_table_fieldsViewButton

Name: Load All
ID: esri_editing_table_loadAllButton

Name: Table From Selection
ID: esri_editing_table_openSelectedTablePaneButton

Name: Attribute Table Showing Selection
ID: esri_editing_table_openSelectedTablePaneMenuButton

Name: Open
ID: esri_editing_table_openStandaloneTablePaneButton

Name: Attribute Table
ID: esri_editing_table_openTablePaneButton

Name: Range
ID: esri_editing_table_rangeFilterButton

Name: Refresh
ID: esri_editing_table_refreshTableButton

Name: Add
ID: esri_editing_table_tableAddFieldButton

Name: Clear Sort
ID: esri_editing_table_tableClearSortButton

Name: Copy
ID: esri_editing_table_tableCopySelectedRowsButton

Name: Custom Sort
ID: esri_editing_table_tableCustomSortButton

Name: Time
ID: esri_editing_table_timeFilterButton

Name: Add Join
ID: esri_editing_tableAddJoinButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Add Relate
ID: esri_editing_tableAddRelateButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Calculate Field
ID: esri_editing_tableCalculateFieldButton

Name: Calculate Geometry
ID: esri_editing_tableCalculateGeometryButton

Name: Clear
ID: esri_editing_tableClearSelectionButton

Name: Copy
ID: esri_editing_tableCopyCellButton

Name: Delete
ID: esri_editing_tableDeleteFieldButton

Name: Delete Row
ID: esri_editing_tableDeleteRow

Name: Delete
ID: esri_editing_tableDeleteSelected

Name: Export Features
ID: esri_editing_tableExportFeaturesButton
Condition: esri_editing_tables_spatialCondition

Name: Export Table
ID: esri_editing_tableExportTableButton

Name: Flash
ID: esri_editing_tableFlashButton
Condition: esri_editing_tables_spatialCurrentRowCondition

Name: Go To
ID: esri_editing_tableGoTo

Name: Hide Field
ID: esri_editing_tableHideFieldButton

Name: Highlight/Unhighlight
ID: esri_editing_tableHighlightRowButton

Name: Manage Attachments
ID: esri_editing_tableOpenAttachmentsButton
Condition: esri_editing_tablePane_AttachmentsCondition

Name: Pan To
ID: esri_editing_tablePanToButton
Condition: esri_editing_tables_spatialCurrentRowCondition

Name: Pan To
ID: esri_editing_tablePanToSelectedButton

Name: Paste
ID: esri_editing_tablePasteCellButton

Name: Pinned Pop-up
ID: esri_editing_tablePinnedPopupButton

Name: Pop-up
ID: esri_editing_tablePopupButton

Name: Remove All Joins
ID: esri_editing_tableRemoveAllJoinsButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Remove All Relates
ID: esri_editing_tableRemoveAllRelatesButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Remove Join
ID: esri_editing_tableRemoveJoinButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Remove Relate
ID: esri_editing_tableRemoveRelateButton
Condition: esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition

Name: Reselect Highlighted
ID: esri_editing_tableReselectHighlightedButton

Name: All
ID: esri_editing_tableSelectAllButton

Name: Select By Attributes
ID: esri_editing_tableselectByAttributeButton
Condition: esri_editing_tableOpenCondition

Name: Select/Unselect
ID: esri_editing_tableSelectRowButton

Name: Sort Ascending
ID: esri_editing_tableSortAscButton

Name: Custom Sort...
ID: esri_editing_tableSortCustomButton

Name: Sort Descending
ID: esri_editing_tableSortDescButton

Name: Statistics
ID: esri_editing_tableStatisticsButton
Condition: esri_editing_tablePane

Name: Summarize
ID: esri_editing_tableSummarizeButton

Name: Switch
ID: esri_editing_tableSwitchSelButton

Name: Zoom To
ID: esri_editing_tableZoomToButton
Condition: esri_editing_tables_spatialCurrentRowCondition

Name: Zoom To
ID: esri_editing_tableZoomToSelectedButton

Name: Tangent Curve Segment
ID: esri_editing_TangentArcConstructor
Condition: esri_editing_LineSketch_condition

Name: Add folder
ID: esri_editing_templateAddFolderToRoot

Name: Add folder
ID: esri_editing_templateAddSubfolder

Name: Delete
ID: esri_editing_templateDelete

Name: Duplicate
ID: esri_editing_templateDuplicate

Name: New Group Template
ID: esri_editing_templateNew

Name: New Group Template
ID: esri_editing_templateNewForLayer

Name: New Group Template
ID: esri_editing_templateNewFromFeature

Name: New Group Template
ID: esri_editing_templateNewGroup

Name: New Group Template
ID: esri_editing_templateNewPreset

Name: Properties
ID: esri_editing_templateProperties

Name: Remove
ID: esri_editing_templateRemoveFolder

Name: Remove
ID: esri_editing_templateRemoveFromFolder

Name: Rename
ID: esri_editing_templateRenameFolder

Name: Revert changes
ID: esri_editing_templateRevertOverrides

Name: Save As
ID: esri_editing_templateSaveAs

Name: Move Slice
ID: esri_editing_toggle_moveHandleVisibility

Name: Rotate Slice
ID: esri_editing_toggle_rotateHandleVisibility

Name: Switch Gallery Size
ID: esri_editing_ToggleEditFeaturesGallerySize
Condition: esri_editing_EditingMapCondition

Name: Start Editing
ID: esri_editing_ToggleEditingBtn

Name: Switch Gallery Size
ID: esri_editing_ToggleParcelGallerySize
Condition: esri_editing_EditingMapCondition

Name: Show Vertices
ID: esri_editing_ToggleShowVertices
Condition: esri_editing_showVertices_condition

Name: Streaming
ID: esri_editing_ToggleStreaming
Condition: esri_editing_streamConstructor_condition

Name: Assign To Active Record
ID: esri_editing_topology_fix_AssignToActiveRecordContextMenuItem
Condition: esri_editing_activeParcelRecordCondition

Name: Associate To Valid Parcel
ID: esri_editing_topology_fix_AssociateToValidParcelContextMenuItem

Name: Build
ID: esri_editing_topology_fix_BuildContextMenuItem

Name: Create Feature
ID: esri_editing_topology_fix_CreateContextMenuItem

Name: Create Record
ID: esri_editing_topology_fix_CreateRecordContextMenuItem

Name: Delete Feature
ID: esri_editing_topology_fix_DeleteContextMenuItem

Name: Explode
ID: esri_editing_topology_fix_ExplodeContextMenuItem

Name: Extend
ID: esri_editing_topology_fix_ExtendContextMenuItem

Name: Clear Exception
ID: esri_editing_topology_fix_MarkAsErrorContextMenuItem

Name: Mark as Exception
ID: esri_editing_topology_fix_MarkAsExceptionContextMenuItem

Name: Merge
ID: esri_editing_topology_fix_MergeContextMenuItem

Name: Merge to Largest
ID: esri_editing_topology_fix_MergeToLargestContextMenuItem

Name: No Fix Available
ID: esri_editing_topology_fix_NoFixContextMenuItem

Name: Planarize
ID: esri_editing_topology_fix_PlanarizeContextMenuItem

Name: Remove Overlap
ID: esri_editing_topology_fix_RemoveOverlapContextMenuItem

Name: Remove Segment
ID: esri_editing_topology_fix_RemoveSegmentContextMenuItem

Name: Simplify
ID: esri_editing_topology_fix_SimplifyContextMenuItem

Name: Snap
ID: esri_editing_topology_fix_SnapContextMenuItem

Name: Split
ID: esri_editing_topology_fix_SplitContextMenuItem

Name: Trim
ID: esri_editing_topology_fix_TrimContextMenuItem

Name: Rule Description...
ID: esri_editing_topology_fixTool_ShowRuleButton

Name: Trace
ID: esri_editing_TraceConstructor
Condition: esri_editing_traceConstructor_condition

Name: Align Features With Traced Path
ID: esri_editing_TraceParcelFeatures
Condition: esri_editing_parcelPolygonsSelectedCondition

Name: Trace Options...
ID: esri_editing_TracingOptions

Name: Trace Selected Features
ID: esri_editing_TracingStartTraceSelected

Name: Trace Selected Features
ID: esri_editing_TracingStopTraceSelected

Name: Toggle Tracing Side
ID: esri_editing_TracingToggleSide

Name: Transform
ID: esri_editing_Transform
Condition: esri_editing_EditingMapCondition

Name: Traverse
ID: esri_editing_TraverseCommand
Condition: esri_editing_EditingMapCondition

Name: Delete
ID: esri_editing_traverseDeleteCourseButton

Name: Flash
ID: esri_editing_traverseFlashButton

Name: Insert After
ID: esri_editing_traverseInsertCourseAfter

Name: Insert Before
ID: esri_editing_traverseInsertCourseBefore

Name: Traverse Options...
ID: esri_editing_TraverseOptions

Name: Pan To
ID: esri_editing_traversePanToButton

Name: Set closing location after this course
ID: esri_editing_traverseSetClosingLocationAfter

Name: Set closing location before this course
ID: esri_editing_traverseSetClosingLocationBefore

Name: Zoom To
ID: esri_editing_traverseZoomToButton

Name: Change Length...
ID: esri_editing_TrimToLengthContextMenuItem

Name: Two-Point Line Options...
ID: esri_editing_TwoPointLineOptions

Name: Underline
ID: esri_editing_UnderlineText
Condition: esri_editing_EditingMapCondition

Name: Update COGO
ID: esri_editing_UpdateCogoAttributes
Condition: esri_editing_EditingMapCondition

Name: Disconnect
ID: esri_editing_UtilityDisconnect
Condition: esri_editing_EditingMapCondition

Name: Validate All
ID: esri_editing_ValidateTopology
Condition: esri_editing_TopologyGDBCondition

Name: Validate Extent
ID: esri_editing_ValidateTopologyExtent
Condition: esri_editing_TopologyGDBCondition

Name: Vertical
ID: esri_editing_VerticalContextMenuItem

Name: Width...
ID: esri_editing_WidthContextMenuItem

Name: Zoom To Active Record
ID: esri_editing_zoomToActiveRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Zoom to Feature
ID: esri_editing_ZoomToFeatureButton

Name: Conflict Manager
ID: esri_editor_ConflictManagerButton
Condition: esri_editing_reconcileHasConflicts

Name: Post
ID: esri_editor_PostVersionButton
Condition: esri_mapping_TOCSelectionValidForPost_condition

Name: Reconcile
ID: esri_editor_reconcileVersionButton
Condition: esri_mapping_TOCSelectionValidForReconcile_condition

Name: Version Changes
ID: esri_editor_VersionChangesButton
Condition: esri_mapping_TOCSelectionValidForReconcile_condition

Name: Refresh
ID: esri_editor_versionRefreshMapButton
Condition: esri_editing_TOCSelectionValidForRefreshCondition

Name: Rematch Addresses...
ID: esri_mapping_OpenRematchTableContextMenuItem
Condition: esri_mapping_FeatureLayerRematchAddressesCondition

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Active Record
ID: esri_editing_activeParcelRecord
Condition: esri_editing_activeParcelRecordCondition

Name: Enter Alignment Value
ID: esri_editing_AlignParcelValueEntry
Condition: esri_editing_parcelPolygonOrLinesSelectedCondition

Name: Choose how to add Z
ID: esri_editing_currentZSplitButton
Condition: esri_mapping_mapPane

Name: Enter Elevation Values
ID: esri_editing_ElevationEntryBox
Condition: esri_editing_ConstantZEnabled

ID: esri_editing_ElevationTools

Name: Ground To Grid
ID: esri_editing_GroundToGridToggleButton
Condition: esri_mapping_mapPane

Name: Map surfaces
ID: esri_editing_mapSurfacesComboBox
Condition: esri_editing_SurfacePickerEnabled

Name: Parcel Record Effects
ID: esri_editing_parcelParcelEffectsControl

ID: esri_editing_StartSaveDiscard

Name: Topology Options
ID: esri_editing_TopologySelectionComboBox
Condition: esri_editing_ShowTopologyComboCondition

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Edit Commands
ID: esri_editing_editablityDynamicMenu

Name: Edit Commands
ID: esri_editing_EFW_CommandsDynamicMenu

Name: Split By Feature
ID: esri_editing_SplitByFeature_DynamicMenu

Name: Topology Fix Commands
ID: esri_editing_topology_fixTool_DynamicMenu

Name: Topology Commands
ID: esri_editing_topology_RowDynamicMenu

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Aligned
ID: esri_editing_AlignedDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Align Edge
ID: esri_editing_AlignEdgeTool
Condition: esri_editing_EditingMapCondition

Name: Align Features
ID: esri_editing_AlignFeaturesTool
Condition: esri_editing_EditingMapCondition

Name: Show
ID: esri_editing_AlignParcelShowBuffer
Condition: esri_editing_parcelPolygonOrLinesSelectedCondition

Name: Transfer Attributes
ID: esri_editing_AttributeTransferTool
Condition: esri_editing_EditingMapCondition

Name: Buffer
ID: esri_editing_BufferFeaturesTool
Condition: esri_editing_EditingMapCondition

Name: Clip
ID: esri_editing_ClipTool
Condition: esri_editing_EditingMapCondition

Name: Construct Polygons
ID: esri_editing_ConstructPolygonsTool
Condition: esri_editing_2DMapCondition

Name: Copy Parallel
ID: esri_editing_CopyParallelTool
Condition: esri_editing_EditingMapCondition

Name: Split
ID: esri_editing_CreateAndCutFeatures
Condition: esri_editing_EditingMapCondition

Name: Divide
ID: esri_editing_DivideTool
Condition: esri_editing_EditingMapCondition

Name: Duplicate Vertical
ID: esri_editing_DuplicateVerticalTool
Condition: esri_editing_EditingMapCondition

Name: Get Z From View
ID: esri_editing_ElevationPicker
Condition: esri_editing_ElevationPickerEnabled

Name: Explode
ID: esri_editing_ExplodeFeaturesTool
Condition: esri_editing_EditingMapCondition

Name: Extend or Trim
ID: esri_editing_ExtendTrimTool
Condition: esri_editing_2DMapCondition

Name: Fillet
ID: esri_editing_FilletTool
Condition: esri_editing_2DMapCondition

Name: Free Aligned
ID: esri_editing_FreeAlignedDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Free Linear
ID: esri_editing_FreeLinearDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Right Angle
ID: esri_editing_GeneralizeTool
Condition: esri_editing_2DMapCondition

Name: Get Point Tool
ID: esri_editing_GetPointTool
Condition: esri_editing_EditingMapCondition

Name: Set Origin
ID: esri_editing_GridSetOrigin
Condition: esri_editing_EditingMapCondition

Name: Set Origin and Rotation
ID: esri_editing_GridSetOriginAndRotation
Condition: esri_editing_EditingMapCondition

Name: Set Rotation
ID: esri_editing_GridSetRotation
Condition: esri_editing_EditingMapCondition

ID: esri_editing_GroundToGrid_EnterGroundTool
Condition: esri_editing_EditingMapCondition

Name: Enter the ground line and draw the grid line
ID: esri_editing_GroundToGrid_GridTool
Condition: esri_editing_EditingMapCondition

Name: Draw the ground line and the grid line
ID: esri_editing_GroundToGrid_GroundTool
Condition: esri_editing_EditingMapCondition

Name: Explode
ID: esri_editing_InteractiveExplodeTool
Condition: esri_editing_EditingMapCondition

Name: Linear
ID: esri_editing_LinearDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Modify Edge
ID: esri_editing_ModifyEdgeTool
Condition: esri_editing_EditingMapCondition

Name: Modify
ID: esri_editing_ModifyFeatureImpl
Condition: esri_editing_EditingMapCondition

Name: Modify 3D Geometry
ID: esri_editing_ModifyPushPullTool
Condition: esri_editing_3DMapCondition

Name: Move To
ID: esri_editing_MoveToFeaturesTool
Condition: esri_editing_EditingMapCondition

Name: Offset
ID: esri_editing_OffsetTool
Condition: esri_editing_EditingMapCondition

Name: Planarize
ID: esri_editing_PlanarizeLineFeaturesTool
Condition: esri_editing_EditingMapCondition

Name: Multipatch Texture
ID: esri_editing_PushPullTextureTool

Name: Create 3D Geometry
ID: esri_editing_PushPullTool
Condition: esri_editing_3DMapCondition

Name: Replace Multipatch
ID: esri_editing_ReplaceMultiPatchTool
Condition: esri_editing_EditingMapCondition

Name: Reshape Edge
ID: esri_editing_ReshapeEdgeTool
Condition: esri_editing_EditingMapCondition

Name: Reshape
ID: esri_editing_ReshapeFeature
Condition: esri_editing_EditingMapCondition

Name: Right Angle
ID: esri_editing_RightAngleTool
Condition: esri_editing_2DMapCondition

Name: Rotated Linear
ID: esri_editing_RotatedLinearDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Select Parcels
ID: esri_editing_SelectParcelsTool
Condition: esri_editing_EditingMapCondition

Name: Select Topology
ID: esri_editing_SelectTopologyTool
Condition: esri_editing_EditingMapCondition

Name: Sequential Numbering
ID: esri_editing_SeqNumTool
Condition: esri_mapping_mapPane

Name: AutoComplete Freehand Polygons Tool
ID: esri_editing_SketchAutoCompleteFreehandPolygonTool
Condition: esri_editing_EditingMapCondition

Name: AutoComplete Polygons Tool
ID: esri_editing_SketchAutoCompletePolygonTool
Condition: esri_editing_EditingMapCondition

Name: Circle Tool
ID: esri_editing_SketchCircleLineTool
Condition: esri_editing_EditingMapCondition

Name: Circle Polygon Tool
ID: esri_editing_SketchCirclePolygonTool
Condition: esri_editing_EditingMapCondition

Name: Curved Annotation Tool
ID: esri_editing_SketchCurvedAnnoTool
Condition: esri_editing_EditingMapCondition

Name: Ellipse Tool
ID: esri_editing_SketchEllipseLineTool
Condition: esri_editing_EditingMapCondition

Name: Ellipse Polygon Tool
ID: esri_editing_SketchEllipsePolygonTool
Condition: esri_editing_EditingMapCondition

Name: Follow Feature Annotation Tool
ID: esri_editing_SketchFollowFeatureAnnoTool
Condition: esri_editing_EditingMapCondition

Name: Freehand Line Tool
ID: esri_editing_SketchFreehandLineTool
Condition: esri_editing_EditingMapCondition

Name: Freehand Polygon Tool
ID: esri_editing_SketchFreehandPolygonTool
Condition: esri_editing_EditingMapCondition

Name: Horizontal Annotation Tool
ID: esri_editing_SketchHorizontalAnnoTool
Condition: esri_editing_EditingMapCondition

Name: Three Point Circle Tool
ID: esri_editing_SketchLineThreePointCircleTool
Condition: esri_editing_EditingMapCondition

Name: Line Tool
ID: esri_editing_SketchLineTool
Condition: esri_editing_EditingMapCondition

Name: Cone Tool
ID: esri_editing_SketchMultiPatchConeTool
Condition: esri_editing_EditingMapCondition

Name: Cube Tool
ID: esri_editing_SketchMultiPatchCubeTool
Condition: esri_editing_EditingMapCondition

Name: Cylinder Tool
ID: esri_editing_SketchMultiPatchCylinderTool
Condition: esri_editing_EditingMapCondition

Name: Diamond Tool
ID: esri_editing_SketchMultiPatchDiamondTool
Condition: esri_editing_EditingMapCondition

Name: Hexagon Tool
ID: esri_editing_SketchMultiPatchHexagonTool
Condition: esri_editing_EditingMapCondition

Name: Sphere Frame Tool
ID: esri_editing_SketchMultiPatchSphereFrameTool
Condition: esri_editing_EditingMapCondition

Name: Sphere Tool
ID: esri_editing_SketchMultiPatchSphereTool
Condition: esri_editing_EditingMapCondition

Name: Tetrahedron Tool
ID: esri_editing_SketchMultiPatchTetraTool
Condition: esri_editing_EditingMapCondition

Name: MultiPatch Tool
ID: esri_editing_SketchMultiPatchTool
Condition: esri_editing_EditingMapCondition

Name: Multipoint Tool
ID: esri_editing_SketchMultiPointTool
Condition: esri_editing_EditingMapCondition

Name: Point At End of Line Tool
ID: esri_editing_SketchPointAtLineEndPointsTool
Condition: esri_editing_EditingMapCondition

Name: Point Tool
ID: esri_editing_SketchPointTool
Condition: esri_editing_EditingMapCondition

Name: Three Point Circle Polygon Tool
ID: esri_editing_SketchPolygonThreePointCircleTool
Condition: esri_editing_EditingMapCondition

Name: Polygon Tool
ID: esri_editing_SketchPolygonTool
Condition: esri_editing_EditingMapCondition

Name: Radial Line Tool
ID: esri_editing_SketchRadialLineTool
Condition: esri_editing_EditingMapCondition

Name: Rectangle Tool
ID: esri_editing_SketchRectangleLineTool
Condition: esri_editing_EditingMapCondition

Name: Rectangle Polygon Tool
ID: esri_editing_SketchRectanglePolygonTool
Condition: esri_editing_EditingMapCondition

Name: Right Angle Line Tool
ID: esri_editing_SketchRightLineTool
Condition: esri_editing_EditingMapCondition

Name: Right Angle Polygon Tool
ID: esri_editing_SketchRightPolygonTool
Condition: esri_editing_EditingMapCondition

Name: Simple Aligned
ID: esri_editing_SketchSimpleAlignedDimensionTool
Condition: esri_editing_EditingMapCondition

Name: Straight Annotation Tool
ID: esri_editing_SketchStraightAnnoTool
Condition: esri_editing_EditingMapCondition

Name: Trace Line Tool
ID: esri_editing_SketchTraceLineTool
Condition: esri_editing_EditingMapCondition

Name: Trace Polygon Tool
ID: esri_editing_SketchTracePolygonTool
Condition: esri_editing_EditingMapCondition

Name: Two-Point Line Tool
ID: esri_editing_SketchTwoPointLineTool
Condition: esri_editing_EditingMapCondition

Name: Slice Multipatch
ID: esri_editing_SliceMultipatchTool
Condition: esri_editing_isSliceVisibleCondition

Name: Set snapping tolerance
ID: esri_editing_SnappingCircleTool
Condition: esri_editing_2DMapCondition

Name: Split
ID: esri_editing_SplitFeatureTool
Condition: esri_editing_EditingMapCondition

Name: Split Line
ID: esri_editing_SplitLineTool
Condition: esri_editing_EditingMapCondition

Name: Split
ID: esri_editing_SplitTool
Condition: esri_editing_EditingMapCondition

Name: Fix Error
ID: esri_editing_TopologyFixTool
Condition: esri_editing_TopologyGDBCondition

Name: Trace Traverse Tool
ID: esri_editing_TraceTraverseTool
Condition: esri_editing_EditingMapCondition

Name: Transform
ID: esri_editing_TransformTool
Condition: esri_editing_EditingMapCondition

Name: Update COGO
ID: esri_editing_UpdateCogoAttributesTool
Condition: esri_editing_EditingMapCondition

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_editing_CommandList

ID: esri_editing_construction_annotation

ID: esri_editing_construction_dimension

ID: esri_editing_construction_multipatch

ID: esri_editing_construction_multipoint

ID: esri_editing_construction_point

ID: esri_editing_construction_polygon

ID: esri_editing_construction_polyline

ID: esri_editing_construction_tool_group

ID: esri_editing_ErrorInspector_ErrorTypes

ID: esri_editing_ErrorInspector_Tabs

ID: esri_editing_tableSimplifiedUI

ID: esri_editing_TemplateGroup_BuilderMethods

ID: esri_editing_tool_options

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: ElevationPickerEnabledCondition

ID: esri_editing_2DMapCondition

ID: esri_editing_3DMapCondition

ID: esri_editing_activeParcelRecordCondition

ID: esri_editing_activeRecordAndParcelPolygonsOrLinesSelectedCondition

ID: esri_editing_CanDiscardCondition

ID: esri_editing_CanSaveCondition

ID: esri_editing_ConstantZEnabledCondition

ID: esri_editing_DelSelFeaturesShortcutCondition

ID: esri_editing_DuplicateVerticalToolActive_condition

ID: esri_editing_EditingCondition

ID: esri_editing_EditingDoesntRequireStartCondition

ID: esri_editing_EditingMapCondition

ID: esri_editing_EditingPossibleCondition

ID: esri_editing_EditingRequiresStartCondition

ID: esri_editing_FalseCondition

ID: esri_editing_HasEditsCondition

ID: esri_editing_HasParcelFabricCondition

ID: esri_editing_isSliceVisibleCondition

ID: esri_editing_LineSketch_condition

ID: esri_editing_parcelPolygonOrLinesSelectedCondition

ID: esri_editing_parcelPolygonsSelectedCondition

ID: esri_editing_parcelToolsVisibleCondition

ID: esri_editing_PointTemplate_condition

ID: esri_editing_reconcileHasConflicts

ID: esri_editing_ReviewerHasRegistryKeyCondition

ID: esri_editing_SelectTopologyToolActive_condtion

ID: esri_editing_ShowEditFeatures

ID: esri_editing_ShowTopologyComboCondition

ID: esri_editing_showVertices_condition

ID: esri_editing_slice_move_visible_condition

ID: esri_editing_slice_rotate_visible_condition

ID: esri_editing_streamConstructor_condition

ID: esri_editing_streaming_condition

ID: esri_editing_SurfacePickerEnabledCondition

ID: esri_editing_SurfaceZEnabledCondition

Name: The table is open.
ID: esri_editing_tableOpenCondition

Name: The table has attachments
ID: esri_editing_tablePane_AttachmentsCondition

Name: The table has an active field (column.)
ID: esri_editing_tables_activeFieldCondition

Name: The active field in the table can be deleted.
ID: esri_editing_tables_canDeleteFieldCondition

Name: The table can interact with the active map view.
ID: esri_editing_tables_canInteractWithMapViewCondition

Name: The table has a current row.
ID: esri_editing_tables_currentRowCondition

Name: The table has selected rows.
ID: esri_editing_tables_selectedRowsCondition

Name: The table has a spatial source.
ID: esri_editing_tables_spatialCondition

ID: esri_editing_tables_spatialCurrentRowCondition

ID: esri_editing_tables_spatialSelectedRowsCondition

Name: The table has an active numeric field (column.)
ID: esri_editing_tablesTablePane_isNumericFieldCondition

ID: esri_editing_templatePropertiesAnnotationPage_condition

ID: esri_editing_templatePropertiesAssociationsPage_condition

ID: esri_editing_templatePropertiesAttributesPage_condition

ID: esri_editing_templatePropertiesBuildersPage_condition

ID: esri_editing_templatePropertiesDimensionPage_condition

ID: esri_editing_templatePropertiesFeaturesPage_condition

ID: esri_editing_templatePropertiesRelationshipsPage_condition

ID: esri_editing_TOCSelectionValidForRefreshCondition

ID: esri_editing_TopologyCondition

ID: esri_editing_TopologyGDBCondition

ID: esri_editing_TopologyMapCondition

ID: esri_editing_traceConstructor_condition

ID: esri_license_hasStandardLicenseCondition

ID: esri_mapping_FeatureLayerRematchAddressesCondition

ID: esri_mapping_TOCSelectionValidForPost_condition

ID: esri_mapping_TOCSelectionValidForReconcile_condition

ID: esri_mapping_TOCSelectionValidForReconcileAndNotFeatureService_condition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Attributes
ID: esri_editing_AttributesDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Create Features
ID: esri_editing_CreateFeaturesDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Modify Features
ID: esri_editing_EditFeaturesDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Error Inspector
ID: esri_editing_ErrorInspectorDockPane
Condition: esri_mapping_mapPane

Name: Manage Templates
ID: esri_editing_ManageTemplatesDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

Name: Manage Records
ID: esri_editing_RecordsDockPane
Condition: esri_mapping_mapPane

Name: Rematch Addresses
ID: esri_editing_rematchAddressesDockPane
Condition: esri_mapping_FeatureLayerRematchAddressesCondition

Name: Active Tool
ID: esri_mapping_MapToolDockPane
Condition: esri_mapping_mapPaneOrLayoutPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Editor tool gallery
ID: esri_EditFeaturesGallery
Condition: esri_editing_EditingCondition

Name: Parcel tool gallery
ID: esri_ParcelGallery
Condition: esri_editing_EditingCondition

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Corrections
ID: esri_editing_correctionGroup

Name: Tools
ID: esri_editing_EditGallery

Name: Elevation
ID: esri_editing_elevationGroup

Name: Features
ID: esri_editing_Features

Name: Manage Edits
ID: esri_editing_Manage
Condition: esri_editing_EditingDoesntRequireStartCondition

Name: Manage Edits
ID: esri_editing_ManageEditSession
Condition: esri_editing_EditingRequiresStartCondition

Name: Alignment
ID: esri_editing_parcelAlignment

Name: Construct
ID: esri_editing_parcelConstructionGroup

Name: Tools
ID: esri_editing_parcelGallery

Name: Manage Edits
ID: esri_editing_parcelManageEditsGroup

Name: Records
ID: esri_editing_parcelRecordGroup

Name: Selection
ID: esri_editing_selectionGroup

Name: Selection
ID: esri_editing_selectionGroup

Name: Snapping
ID: esri_editing_Snapping

Name: Export
ID: esri_editing_tableExportGroup

Name: Field
ID: esri_editing_tableFieldsGroup

Name: Filter
ID: esri_editing_tableFilterGroup

Name: Relationship
ID: esri_editing_tableRelationshipGroup

Name: Row
ID: esri_editing_tableRowGroup

Name: Selection
ID: esri_editing_tableSelectionGroup

Name: Tools
ID: esri_editing_tableToolsGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Annotation
ID: esri_editing_AnnotationPropertyPage

Name: Annotation
ID: esri_editing_annotationTemplatePropertyPage
Condition: esri_editing_templatePropertiesAnnotationPage_condition

Name: Associations
ID: esri_editing_associationsTemplatePropertyPage
Condition: esri_editing_templatePropertiesAssociationsPage_condition

Name: Attributes
ID: esri_editing_attributesTemplatePropertyPage
Condition: esri_editing_templatePropertiesAttributesPage_condition

Name: Builders
ID: esri_editing_buildersTemplatePropertyPage
Condition: esri_editing_templatePropertiesBuildersPage_condition

Name: Dimension
ID: esri_editing_dimensionTemplatePropertyPage
Condition: esri_editing_templatePropertiesDimensionPage_condition

Name: Features
ID: esri_editing_featuresTemplatePropertyPage
Condition: esri_editing_templatePropertiesFeaturesPage_condition

Name: Field Mapping
ID: esri_editing_FieldMappingsPropertyPage

Name: General
ID: esri_editing_generalTemplatePropertyPage

Name: Grid
ID: esri_editing_GridPropertyPage

Name: Relationships
ID: esri_editing_relationshipsTemplatePropertyPage
Condition: esri_editing_templatePropertiesRelationshipsPage_condition

Name: Tools
ID: esri_editing_toolsTemplatePropertyPage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Properties
ID: esri_editing_ActiveTemplate_AttributesContextMenu

Name: Properties
ID: esri_editing_ActiveTemplate_GroupTemplateContextMenu

Name: Properties
ID: esri_editing_ActiveTemplate_MpModelsContextMenu

Name: Curvature
ID: esri_editing_annotationCurvatureMenu

Name: Annotation Edit tool Context Menu
ID: esri_editing_AnnotationEditContextMenu

Name: Associations
ID: esri_editing_Attributes_AssociationContextMenu

Name: Feature
ID: esri_editing_Attributes_FeatureContextMenu

Name: Layer
ID: esri_editing_Attributes_LayerContextMenu

Name: Feature
ID: esri_editing_Attributes_NonFeatureRowContextMenu

Name: Feature
ID: esri_editing_Attributes_RelatedFeatureContextMenu

Name: Feature
ID: esri_editing_Attributes_RelatedNonFeatureRowContextMenu

Name: Relationship
ID: esri_editing_Attributes_RelationshipLayerContextMenu

Name: Relationship
ID: esri_editing_Attributes_RelationshipNotInMapContextMenu

Name: Relationship
ID: esri_editing_Attributes_RelationshipStandaloneTableContextMenu

Name: Selection
ID: esri_editing_Attributes_SimpleSelectionContextMenu

Name: Standalone Table
ID: esri_editing_Attributes_TableContextMenu

Name: Attribute Transfer Menu
ID: esri_editing_attributeTransferContextMenu

Name: Geodatabase Feature Validation Options
ID: esri_editing_burgerMenu_geodatabaseFeatureValidationSource_errorInspector

Name: Topology Options
ID: esri_editing_burgerMenu_topologySource_errorInspector

Name: Properties
ID: esri_editing_CFW_FeatureTemplateContextMenu

Name: Properties
ID: esri_editing_CFW_GroupTemplateContextMenu

Name: Properties
ID: esri_editing_CFW_MpModelSelectorContextMenu

ID: esri_editing_CFW_TemplateFolderContextMenu

ID: esri_editing_CFW_TemplateFolderRootContextMenu

ID: esri_editing_CFW_TemplateWithinFolderContextMenu

Name: Change Segment
ID: esri_editing_ChangeSegmentMenu

Name: Circle Sketch Context Menu
ID: esri_editing_CircleToolContextMenu

Name: Data
ID: esri_editing_data

Name: Data
ID: esri_editing_data_subtypeGroupLayer

Name: Dimension Edit tool Context Menu
ID: esri_editing_DimensionEditContextMenu

Name: Dimension Sketch Context Menu
ID: esri_editing_DimensionSketchContextMenu

Name: Distance-Distance Constructor Context Menu
ID: esri_editing_DistanceDistanceContextMenu

Name: Edit Commands
ID: esri_editing_EFW_CommandsMenu

Name: Rectangle/Ellipse Sketch Context Menu
ID: esri_editing_EllipseToolContextMenu

Name: Properties
ID: esri_editing_errorInspectorRowContextMenu

Name: Properties
ID: esri_editing_errorInspectorRowContextMenu_geodatabaseFeatureValidationSource

Name: Properties
ID: esri_editing_errorInspectorRowContextMenu_topologySource

Name: Editing Options
ID: esri_editing_FavoriteCommandsBurgerMenu

Name: Follow
ID: esri_editing_FollowFeatureMenu

Name: Grid
ID: esri_editing_GridContextMenu

Name: Intersection Constructor Context Menu
ID: esri_editing_IntersectionContextMenu

Name: Sketch Context Menu (Multiaptch)
ID: esri_editing_menu_PushPullTool

Name: Sketch Context Menu (Multipatch face)
ID: esri_editing_menu_PushPullTool_Face

Name: Sketch Context Menu (Sketch)
ID: esri_editing_menu_PushPullTool_Sketch

Name: Properties
ID: esri_editing_MFT_FeatureTemplateContextMenu

Name: Properties
ID: esri_editing_MFT_GroupTemplateContextMenu

Name: Group Layer
ID: esri_editing_MFT_LayerContainerContextMenu

Name: Layer
ID: esri_editing_MFT_LayerContextMenu

Name: Map
ID: esri_editing_MFT_MapContextMenu

Name: Table
ID: esri_editing_MFT_StandaloneTableContextMenu

Name: Midpoint Sketch Context Menu
ID: esri_editing_MidpointSketchContextMenu

Name: Multipatch Sketch Context Menu
ID: esri_editing_MultipatchSketchContextMenu

Name: Multipoint Sketch Context Menu
ID: esri_editing_MultipointSketchContextMenu

Name: Parcel HUD
ID: esri_editing_ParcelHUDActiveRecordContextMenu

Name: Mange Records
ID: esri_editing_ParcelManageRecordsPaneContextMenu

Name: Part
ID: esri_editing_PartMenu

Name: Point Sketch Context Menu
ID: esri_editing_PointSketchContextMenu

Name: Point Sketch Context Menu for AnnotationTemplate
ID: esri_editing_PointSketchContextMenuAnnotation

Name: Point Sketch Context Menu for AnnotationTemplate
ID: esri_editing_PointSketchContextMenuAnnotationOptions

Name: Point Sketch Context Menu for Fillet
ID: esri_editing_PointSketchContextMenuFillet

Name: Rectangle/Ellipse Sketch Context Menu
ID: esri_editing_RectangleToolContextMenu

Name: RematchAddress
ID: esri_editing_rematchAddressContextMenu

Name: Predefined Queries
ID: esri_editing_rematchQueriesMenu

Name: Segment Sketch Context Menu
ID: esri_editing_SegmentSketchContextMenu

Name: Line/Polygon Sketch Context Menu
ID: esri_editing_SketchContextMenu

Name: Line Sketch Context Menu for Annotation Template
ID: esri_editing_SketchContextMenuAnnotation

Name: Selection
ID: esri_editing_SplitbyFeature_SimpleSelectionContextMenu

Name: Data
ID: esri_editing_standalonetable_data_menu

Name: Line/Polygon Streaming Sketch Context Menu
ID: esri_editing_StreamingSketchContextMenu

Name: Editing Options
ID: esri_editing_SystemCommandsBurgerMenu

Name: Properties
ID: esri_editing_tableAllRowContextMenu

Name: Properties
ID: esri_editing_tableCellContextMenu

Name: Properties
ID: esri_editing_tableColumnContextMenu

Name: Joins
ID: esri_editing_tableJoinsMenu

Name: Relates
ID: esri_editing_tableRelatesMenu

Name: Properties
ID: esri_editing_tableSelectedRowContextMenu

Name: Select/Deselect
ID: esri_editing_tableSelectionMenu

Name: Sort
ID: esri_editing_tableSortMenu

Name: Template Tool Context Menu
ID: esri_editing_TemplateToolContextMenu

Name: Three Point Circle Sketch Context Menu
ID: esri_editing_ThreePointCircleSketchContextMenu

Name: Fix Tool
ID: esri_editing_topology_FixToolContextMenu

Name: Editing GDB Topology Error Parcel Must Have Non-empty Record ID
ID: esri_editing_topology_PRTNonEmptyPolygonRecordIdContextMenu

Name: Editing GDB Topology Error Parcels Must Have A Record
ID: esri_editing_topology_PRTNonEmptyRecordIdContextMenu

Name: Editing GDB Topology Error Boundary Must be Covered By
ID: esri_editing_topology_RuleAreaAreaBoundaryCoveredByLineContextMenu

Name: Editing GDB Topology Error Must Cover Each Other
ID: esri_editing_topology_RuleAreaAreaCoverEachOtherContextMenu

Name: Editing GDB Topology Error Area Boundary Must Be Covered By Boundary Of
ID: esri_editing_topology_RuleAreaBoundaryCoveredByAreaBoundaryContextMenu

Name: Editing GDB Topology Error Contains One Point
ID: esri_editing_topology_RuleAreaContainOnePointContextMenu

Name: Editing GDB Topology Error Contains Point
ID: esri_editing_topology_RuleAreaContainPointContextMenu

Name: Editing GDB Topology Error Must Be Covered By Feature Class Of
ID: esri_editing_topology_RuleAreaCoveredByAreaClassContextMenu

Name: Editing GDB Topology Error Must Be Covered By
ID: esri_editing_topology_RuleAreaCoveredByAreaContextMenu

Name: Editing GDB Topology Error Must Not Have Gaps
ID: esri_editing_topology_RuleAreaNoGapsContextMenu

Name: Editing GDB Topology Error Must Not Overlap With
ID: esri_editing_topology_RuleAreaNoOverlapAreaContextMenu

Name: Editing GDB Topology Error Must Not Overlap
ID: esri_editing_topology_RuleAreaNoOverlapContextMenu

Name: Editing GDB Topology Error Must Be Larger Than Cluster Tolerance
ID: esri_editing_topology_RuleFeatureLargerThanClusterToleranceContextMenu

Name: Editing GDB Topology Error Must Be Covered By Boundary Of
ID: esri_editing_topology_RuleLineCoveredByAreaBoundaryOfContextMenu

Name: Editing GDB Topology Error Must Be Covered By Feature Class Of
ID: esri_editing_topology_RuleLineCoveredByLineClassContextMenu

Name: Editing GDB Topology Error Endpoint Must Be Covered By
ID: esri_editing_topology_RuleLineEndpointCoveredByPointContextMenu

Name: Editing GDB Topology Error Must Be Inside
ID: esri_editing_topology_RuleLineInsideAreaContextMenu

Name: Editing GDB Topology Error Must Not Have Dangles
ID: esri_editing_topology_RuleLineNoDanglesContextMenu

Name: Editing GDB Topology Error Must Not Intersect
ID: esri_editing_topology_RuleLineNoIntersectionContextMenu

Name: Editing GDB Topology Error Must Not Intersect With
ID: esri_editing_topology_RuleLineNoIntersectLineContextMenu

Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior (Line)
ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouch_LineErrorContextMenu

Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior (Point)
ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouch_PointErrorContextMenu

Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior
ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouchContextMenu

Name: Editing GDB Topology Error Must Not Intersect Or Touch Interior With
ID: esri_editing_topology_RuleLineNoIntersectOrInteriorTouchLineContextMenu

Name: Editing GDB Topology Error Must Be Single Part
ID: esri_editing_topology_RuleLineNoMultipartContextMenu

Name: Editing GDB Topology Error Must Not Overlap
ID: esri_editing_topology_RuleLineNoOverlapContextMenu

Name: Editing GDB Topology Error Must Not Overlap With
ID: esri_editing_topology_RuleLineNoOverlapLineContextMenu

Name: Editing GDB Topology Error Must Not Have Pseudo Nodes
ID: esri_editing_topology_RuleLineNoPseudosContextMenu

Name: Editing GDB Topology Error Must Not Self-Intersect (Point)
ID: esri_editing_topology_RuleLineNoSelfIntersect_PointErrorContextMenu

Name: Editing GDB Topology Error Must Not Self-Intersect
ID: esri_editing_topology_RuleLineNoSelfIntersectContextMenu

Name: Editing GDB Topology Error Must Not Self-Overlap
ID: esri_editing_topology_RuleLineNoSelfOverlapContextMenu

Name: Editing GDB Topology Error Point Must Coincide With
ID: esri_editing_topology_RulePointCoincidePointContextMenu

Name: Editing GDB Topology Error Must Be Covered By Boundary Of
ID: esri_editing_topology_RulePointCoveredByAreaBoundaryContextMenu

Name: Editing GDB Topology Error Point Must Be Covered By Endpoint Of
ID: esri_editing_topology_RulePointCoveredByEndPointContextMenu

Name: Editing GDB Topology Error Point Must Be Covered By Line
ID: esri_editing_topology_RulePointCoveredByLineContextMenu

Name: Editing GDB Topology Error Point Must Be Disjoint
ID: esri_editing_topology_RulePointDisjointContextMenu

Name: Editing GDB Topology Error Must Be Properly Inside
ID: esri_editing_topology_RulePointProperlyInsideAreaContextMenu

Name: Line/Polygon Tracing Sketch Context Menu
ID: esri_editing_TracingSketchContextMenu

Name: Traverse
ID: esri_editing_traverseMenu

Name: Traverse Operations
ID: esri_editing_traverseRowContextMenu

Name: Vertex Sketch Context Menu
ID: esri_editing_VertexSketchContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="minitoolbar">miniToolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_editing_CreatePointsToolbar

ID: esri_editing_DimensionEditToolbar

ID: esri_editing_FollowFeatureTextEditToolbar

ID: esri_editing_GridToolbar

ID: esri_editing_LineCircleToolbar

ID: esri_editing_ManageTemplatesToolbar

ID: esri_editing_ModifyEdgeSketchToolbar

ID: esri_editing_MoveEdgeToolbar

ID: esri_editing_MoveToolbar

ID: esri_editing_MoveUtilityToolbar

ID: esri_editing_MultipointContextToolbar

ID: esri_editing_PolygonCircleToolbar

ID: esri_editing_SegmentSketchContextToolbar

ID: esri_editing_SegmentSketchFinishClearContextToolbar

ID: esri_editing_SketchToolbar

ID: esri_editing_SketchUtilityToolbar

ID: esri_editing_StraightAnnoSketchToolbar

ID: esri_editing_TextEditToolbar

ID: esri_editing_toolbar_OffsetTool

ID: esri_editing_toolbar_PushPullTool

ID: esri_editing_toolbar_SliceMultipatchTool

```

<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Editing
ID: esri_editing_EditingModule

ID: esri_editing_EditingModule_loader

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Arc Constructors
ID: esri_editing_ArcConstructorPalette

Name: Line Palette
ID: esri_editing_LinePalette

Name: Point Palette
ID: esri_editing_PointPalette

Name: Tracing Constructors
ID: esri_editing_TraceConstructorPalette

```

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Sketch
ID: esri_editing_offsetLineToolPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Table
ID: esri_editing_tablePane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Editor Settings
ID: esri_editing_settingsPropertySheet

Name: Feature Template Properties
ID: esri_editing_templatePropertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="splitbutton">splitButton</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Align
ID: esri_editing_alignParcelsSplitButton
Condition: esri_editing_EditingMapCondition

Name: Manage Record
ID: esri_editing_manageRecordSplitButton
Condition: esri_editing_EditingMapCondition

Name: Build
ID: esri_editing_parcelBuildSplitButton
Condition: esri_editing_EditingMapCondition

Name: History
ID: esri_editing_updateParcelHistorySplitButton
Condition: esri_editing_EditingMapCondition

```

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="subgroup">subgroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_editing_table_exportSubGroup

ID: esri_editing_table_fieldsSubGroup1

ID: esri_editing_table_fieldsSubGroup2

ID: esri_editing_table_filterSubGroup

ID: esri_editing_table_relationshipSubGroup

ID: esri_editing_table_rowSubGroup

ID: esri_editing_table_selectSubGroup1

ID: esri_editing_table_selectSubGroup2

ID: esri_editing_table_toolsSubGroup

```

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Parcels
ID: esri_parcelfabric_CoreTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Edit
ID: esri_editing_EditingTab
Condition: esri_editing_EditingCondition

Name: Records
ID: esri_editing_parcelTab
Condition: esri_editing_HasParcelFabricCondition

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="toolbar">toolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_editing_AlignParcelValueToolbar

ID: esri_editing_parcelRecordToolbar

```



Click this link to view [Editing.daml](../blob/master/DAML/Editing.daml.xml).
