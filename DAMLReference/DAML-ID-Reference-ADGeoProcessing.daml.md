```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/25/2018
ArcGIS Pro:    2.2
Visual Studio: 2015, 2017
```


Click this link to view [ADGeoProcessing.daml](../blob/master/DAML/ADGeoProcessing.daml.xml).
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

Name: Georeference
ID: esri_cad_GeorefStartButton

Name: Spatial ETL Tool
ID: esri_datainterop_newETLTool

Name: Workbench
ID: esri_datainterop_startWorkbench
Condition: esri_geoprocessing_DataInterop_installed

Name: Model
ID: esri_geoprocessing_Add_ModelTool

Name: Script
ID: esri_geoprocessing_Add_ScriptTool

Name: Toolset
ID: esri_geoprocessing_Add_Toolset

Name: Add To Favorites
ID: esri_geoprocessing_addToFavorities

Name: Add To Analysis Gallery
ID: esri_geoprocessing_addToGallery

Name: Add To Model
ID: esri_geoprocessing_addToModelBuilder

Name: Add Toolbox
ID: esri_geoprocessing_addToolboxButton

Name: Add To Project
ID: esri_geoprocessing_addToolboxFromFolderButton

Name: Batch
ID: esri_geoprocessing_BatchTool

Name: Define Projection
ID: esri_geoprocessing_cadDefineProjection2dButton

Name: Define Projection
ID: esri_geoprocessing_cadDefineProjectionButton

Name: Check Syntax...
ID: esri_geoprocessing_checkPythonToolboxSyntax

Name: Clear History
ID: esri_geoprocessing_clearToolHistory

Name: Copy Python command
ID: esri_geoprocessing_copy_snippetHistory

Name: Customize...
ID: esri_geoprocessing_CustomizeGalleryButton

Name: Decrypt...
ID: esri_geoprocessing_decryptPyt

Name: Delete
ID: esri_geoprocessing_deleteTool

Name: Delete
ID: esri_geoprocessing_deleteToolbox
Condition: esri_projectItem_DefaultToolboxSelectedCondition

Name: Delete
ID: esri_geoprocessing_deleteToolset

Name: Copy
ID: esri_geoprocessing_editCopy

Name: Edit
ID: esri_geoprocessing_editPythonToolbox

Name: Edit
ID: esri_geoprocessing_editTool

Name: Properties
ID: esri_geoprocessing_editToolboxProperties

Name: Properties
ID: esri_geoprocessing_editToolProperties

Name: Encrypt...
ID: esri_geoprocessing_encryptPyt

Name: Environments
ID: esri_geoprocessing_environmentsButton

Name: Export Features
ID: esri_geoprocessing_exportDataButton

Name: Clear Progress
ID: esri_geoprocessing_HideMainProgressor

Name: Import
ID: esri_geoprocessing_importSymbologyButton
Condition: esri_mapping_singleFeatureLayerSelectedCondition

Name: Add To Project
ID: esri_geoprocessing_ItemUnpackOpenButton

Name: Locate
ID: esri_geoprocessing_locateTool

Name: ModelBuilder
ID: esri_geoprocessing_modelBuilderButton

Name: New Python Toolbox
ID: esri_geoprocessing_newPythonToolboxButton

Name: New Selection Layer
ID: esri_geoprocessing_newSelectionLayerButton

Name: New Toolbox
ID: esri_geoprocessing_newToolboxButton

Name: New Toolbox
ID: esri_geoprocessing_newToolboxButtonNoDlg

Name: Geoprocessing Options
ID: esri_geoprocessing_openGPOptionsButton

Name: Open
ID: esri_geoprocessing_openTool

Name: Open
ID: esri_geoprocessing_openToolHistory

Name: Paste
ID: esri_geoprocessing_pasteTool

Name: Clear
ID: esri_geoprocessing_ProjectItem_Tool_clear

Name: Remove
ID: esri_geoprocessing_ProjectItem_Toolbox_remove
Condition: esri_projectItem_DefaultToolboxSelectedCondition

Name: Python
ID: esri_geoprocessing_pythonButton

Name: By Attributes
ID: esri_geoprocessing_rasterSelectByAttributeButton
Condition: esri_mapping_mapPane

Name: Remove Items With Errors
ID: esri_geoprocessing_removeErrorsFromToolHistory

Name: Remove
ID: esri_geoprocessing_removeFromFavorities

Name: Remove
ID: esri_geoprocessing_removeFromGallery

Name: Remove
ID: esri_geoprocessing_removeToolHistory

Name: Run
ID: esri_geoprocessing_runToolFromHistory

Name: 10.0 Toolbox...
ID: esri_geoprocessing_saveAsToolbox100

Name: 10.1/10.2 Toolbox...
ID: esri_geoprocessing_saveAsToolbox102

Name: 10.3 Toolbox...
ID: esri_geoprocessing_saveAsToolbox103

Name: 10.4 Toolbox...
ID: esri_geoprocessing_saveAsToolbox104

Name: 10.5 Toolbox...
ID: esri_geoprocessing_saveAsToolbox105

Name: Select By Attributes
ID: esri_geoprocessing_selectByAttributeButton
Condition: esri_mapping_mapPane

Name: Select By Attributes
ID: esri_geoprocessing_selectByAttributeTableButton

Name: Select By Location
ID: esri_geoprocessing_selectByLocationButton
Condition: esri_mapping_mapPane

Name: Send To Python Window
ID: esri_geoprocessing_sendToPythonWindow

Name: View Details
ID: esri_geoprocessing_showResult

Name: History
ID: esri_geoprocessing_showToolHistory

Name: Spatial Join
ID: esri_geoprocessing_spatialJoinsButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: New
ID: esri_geoprocessing_tableAddFieldButton

Name: New Geometry Attributes
ID: esri_geoprocessing_tableAddGeometryAttributesButton

Name: Add Join
ID: esri_geoprocessing_tableAddJoinButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Add Relate
ID: esri_geoprocessing_tableAddRelateButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Calculate Field
ID: esri_geoprocessing_tableCalculateFieldButton

Name: Delete
ID: esri_geoprocessing_tableDeleteFieldButton

Name: Display XY Data
ID: esri_geoprocessing_tableDisplayXYDataButton
Condition: esri_mapping_singleStandaloneTableSelectedCondition

Name: Export Table
ID: esri_geoprocessing_tableExportTableButton

Name: Geocode Table
ID: esri_geoprocessing_tableGeocodeAddresses

Name: Remove All Joins
ID: esri_geoprocessing_tableRemoveAllJoinsButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Remove All Relates
ID: esri_geoprocessing_tableRemoveAllRelatesButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Remove Join
ID: esri_geoprocessing_tableRemoveJoinButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Remove Relate
ID: esri_geoprocessing_tableRemoveRelateButton
Condition: esri_mapping_JoinsAndRelatesEnabledCondition

Name: Summarize
ID: esri_geoprocessing_tableSummarizeButton

Name: Make Default
ID: esri_geoprocessing_Toolbox_MakeDefaultButton
Condition: esri_projectItem_DefaultToolboxSelectedCondition

Name: Tools
ID: esri_geoprocessing_toolsButton

Name: More Tools...
ID: esri_geoprocessing_toolsButtonFromGallery

Name: Close Georeference
ID: esri_georeferencing_CloseSessionButton

Name: Elevate To Ground
ID: esri_georeferencing_ElevateToGroundButton

Name: Import
ID: esri_georeferencing_LoadControlPointsButton

Name: Move To Display
ID: esri_georeferencing_MoveToDisplayButton

Name: Reset
ID: esri_georeferencing_ResetButton

Name: Save As New
ID: esri_georeferencing_SaveAsButton

Name: Save
ID: esri_georeferencing_SaveButton

Name: Save To Worksapce
ID: esri_georeferencing_SaveToWorkspaceButton

Name: Set SRS
ID: esri_georeferencing_SetMapSRSButton

Name: Create Group
ID: esri_modelbuilder_AddSubGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Add To Display
ID: esri_modelBuilder_addToDisplayOffButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Add To Display
ID: esri_modelBuilder_addToDisplayOnButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Auto Layout
ID: esri_modelbuilder_autoLayoutButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Auto Layout
ID: esri_modelbuilder_AutoLayoutGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Bezier
ID: esri_modelbuilder_bezierLinkTypeButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Calculate Value
ID: esri_modelbuilder_calculateValueButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Cascade
ID: esri_modelbuilder_cascadeLinkTypeButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Collect Values
ID: esri_modelbuilder_collectValuesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Copy
ID: esri_modelbuilder_copyElementButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Copy
ID: esri_modelbuilder_copyElementsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Create Label
ID: esri_modelbuilder_createElementLabelButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Create Label
ID: esri_modelbuilder_createLabelButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Label
ID: esri_modelbuilder_createModelLabelButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Variable
ID: esri_modelbuilder_createModelVariableButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Create Variable...
ID: esri_modelbuilder_createVariableButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Cut
ID: esri_modelbuilder_cutConnectionButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Cut
ID: esri_modelbuilder_cutElementButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Cut
ID: esri_modelbuilder_cutElementsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: UnGroup
ID: esri_modelbuilder_dissolveGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Edit...
ID: esri_modelbuilder_editProcessToolButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Properties
ID: esri_modelBuilder_editToolProperties

Name: Messages...
ID: esri_modelbuilder_elementMessagesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Environments
ID: esri_modelbuilder_environmentsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Save as Model
ID: esri_modelbuilder_exportGroupToModel
Condition: esri_geoprocessing_modelBuilderPane

Name: Export Image
ID: esri_modelbuilder_exportImageButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Export Report
ID: esri_modelbuilder_exportReportButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Export Script
ID: esri_modelbuilder_exportScriptButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Fit To Window
ID: esri_modelbuilder_fitToWindowButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Get Field Value
ID: esri_modelbuilder_getFieldValueButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Group
ID: esri_modelbuilder_groupButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Collapse All Groups
ID: esri_modelbuilder_groupCollapseAll
Condition: esri_geoprocessing_modelBuilderPane

Name: Expand All Groups
ID: esri_modelbuilder_groupExpandAll
Condition: esri_geoprocessing_modelBuilderPane

Name: If Coordinate System Is
ID: esri_modelbuilder_IfCoordinationSystemIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Data Exists
ID: esri_modelbuilder_IfDataExistsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Data Type Is
ID: esri_modelbuilder_IfDataTypeIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Feature Type Is
ID: esri_modelbuilder_IfFeatureTypeIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Field Exists
ID: esri_modelbuilder_IfFieldExistsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Field Value Is
ID: esri_modelbuilder_IfFieldValueIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Row Count Is
ID: esri_modelbuilder_IfRowCountIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Selection Exists
ID: esri_modelbuilder_IfSelectionExistsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Spatial Relationship Is
ID: esri_modelbuilder_IfSpatialRelationshipExistsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: If Value Is
ID: esri_modelbuilder_IfValueIsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: While
ID: esri_modelbuilder_iterateConditionButton
Condition: esri_geoprocessing_modelBuilderPane

Name: For
ID: esri_modelbuilder_iterateCountButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Datasets
ID: esri_modelbuilder_iterateDatasetsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Feature Classes
ID: esri_modelbuilder_iterateFeatureClassesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Feature Selection
ID: esri_modelbuilder_iterateFeatureSelectionButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Field Value
ID: esri_modelbuilder_iterateFieldValuesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Files
ID: esri_modelbuilder_iterateFilesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Multivalue
ID: esri_modelbuilder_iterateMultivalueButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Rasters
ID: esri_modelbuilder_iterateRastersButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Row Selection
ID: esri_modelbuilder_iterateRowSelectionButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Tables
ID: esri_modelbuilder_iterateTablesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Iterate Workspaces
ID: esri_modelbuilder_iterateWorkspacesButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Bold
ID: esri_modelbuilder_labelTextBoldButton

Name: Center
ID: esri_modelbuilder_labelTextCenterJustification

Name: Shrink Font
ID: esri_modelbuilder_labelTextDecreaseSizeButton

Name: Left
ID: esri_modelbuilder_labelTextILeftJustification

Name: Grow Font
ID: esri_modelbuilder_labelTextIncreaseSizeButton

Name: Italics
ID: esri_modelbuilder_labelTextItalicButton

Name: Right
ID: esri_modelbuilder_labelTextRightJustification

Name: Underline
ID: esri_modelbuilder_labelTextUnderlineButton

Name: Lock
ID: esri_modelbuilder_lockButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Merge Branch
ID: esri_modelbuilder_mergeBranchButton
Condition: esri_geoprocessing_modelBuilderPane

Name: New
ID: esri_modelbuilder_NewModelButton

Name: Next
ID: esri_modelbuilder_nextExtentButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Open...
ID: esri_modelbuilder_openElementButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Pan
ID: esri_modelbuilder_panButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Parameter
ID: esri_modelbuilder_parameterOffButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Parameter
ID: esri_modelbuilder_parameterOnButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Parse Path
ID: esri_modelbuilder_parsePathExtButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Paste
ID: esri_modelbuilder_pasteElementsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Polyline
ID: esri_modelbuilder_polylineLinkTypeButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Previous
ID: esri_modelbuilder_prevExtentButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Rename
ID: esri_modelbuilder_renameElementButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Rename
ID: esri_modelbuilder_renameGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Report
ID: esri_modelbuilder_reportViewButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Run
ID: esri_modelbuilder_runModelButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Run
ID: esri_modelbuilder_runProcessButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Save As
ID: esri_modelbuilder_saveAsButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Save
ID: esri_modelbuilder_saveButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Select All
ID: esri_modelbuilder_selectAllButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Select All
ID: esri_modelbuilder_selectAllGroupButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Select
ID: esri_modelbuilder_selectButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Select Data
ID: esri_modelbuilder_selectDataButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Spline
ID: esri_modelbuilder_splineLinkTypeButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Stop
ID: esri_modelbuilder_stopButton
Condition: esri_geoprocessing_modelBuilderPane

Name: UnGroup
ID: esri_modelbuilder_ungroupButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Unlock
ID: esri_modelbuilder_unlockButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Validate
ID: esri_modelbuilder_validateButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Zoom in
ID: esri_modelbuilder_zoomInButton
Condition: esri_geoprocessing_modelBuilderPane

Name: Zoom out
ID: esri_modelbuilder_zoomOutButton
Condition: esri_geoprocessing_modelBuilderPane

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_modelbuilder_groupGraphPlacement
Condition: esri_geoprocessing_modelBuilderPane

ID: esri_modelbuilder_labelTextFontFamilyComboBox
Condition: esri_geoprocessing_modelBuilderPane

Name: Font Size
ID: esri_modelbuilder_labelTextFontSizeComboBox
Condition: esri_geoprocessing_modelBuilderPane

ID: esri_modelbuilder_subGraphPlacement
Condition: esri_geoprocessing_modelBuilderPane

```

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Enforce Link Flow
ID: esri_modelbuilder_enforceLinkFlow

Name: Flip Orientation
ID: esri_modelbuilder_FlipOrientation
Condition: esri_geoprocessing_modelBuilderPane

Name: Flip Flow Direction
ID: esri_modelbuilder_FlipTextDirection
Condition: esri_geoprocessing_modelBuilderPane

Name: Orthogonal Links
ID: esri_modelbuilder_orthogonalLinks

Name: Reverse Direction
ID: esri_modelbuilder_ReverserDirection
Condition: esri_geoprocessing_modelBuilderPane

Name: Show Grid
ID: esri_modelbuilder_showGridCheckbox

Name: Straighten Long Links
ID: esri_modelbuilder_straightenLongLinks

Name: Use Grid Router
ID: esri_modelbuilder_useGridRouter

```

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Tools
ID: esri_geoprocessing_Start

Name: Feature Analysis
ID: esri_geoprocessingAnalysisButton_feature
Condition: esri_geoprocessing_PortalCondition

Name: Raster Analysis
ID: esri_geoprocessingAnalysisButton_raster
Condition: esri_geoprocessing_PortalCondition

Name: Ready To Use Tools
ID: esri_geoprocessingAnalysisButton_readytouse

Name: Element
ID: esri_modelbuilder_elementSlider

Name: Grid Size
ID: esri_modelbuilder_gridRouterSettings

ID: esri_modelbuilder_labelTextColorGallery

Name: Level
ID: esri_modelbuilder_levelSlider

Name: Element
ID: esri_modelbuilder_subGraphSlider

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Spatial ETL Tool
ID: esri_geoprocessing_NewETLTool

Name: Python Toolbox
ID: esri_geoprocessing_PythonToolboxEncryptionMenu

Name: Connect
ID: esri_modelbuilder_connectElementsDynamicMenu

Name: From Environment
ID: esri_modelbuilder_makeVariableFromEnvironmentDynamicMenu

Name: From Parameter
ID: esri_modelbuilder_makeVariableFromParameterDynamicMenu

Name: Search Filter
ID: esri_modelbuilder_searchFilterDynamicMenu

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Element
ID: esri_modelbuilder_elementLabel

Name: Group-Graph
ID: esri_modelbuilder_groupGraphPlacementLabel

Name: Level
ID: esri_modelbuilder_levelLabel

Name: Sub-Graph
ID: esri_modelbuilder_subGraphLabel

Name: Sub-Graph
ID: esri_modelbuilder_subGraphPlacementLabel

```

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Move
ID: esri_georeferencing_MoveButton

Name: Rotate
ID: esri_georeferencing_RotateButton

Name: Scale
ID: esri_georeferencing_ScaleButton

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_gpDefaultBimGalleryTools

ID: esri_gpDefaultCadGalleryTools

ID: esri_gpDefaultGalleryTools

ID: esri_gpDefaultProjectTools

ID: esri_gpGuidToControl

ID: esri_gpToolConsumeCredit

ID: esri_gpToolIconOverlay

ID: gpDataTypeFilters

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Map Pane View is a 2D map
ID: esri_cad_2dMapCondition

Name: Selected map has an active georeferencing edit session.
ID: esri_cad_3dGeoreferenceCondition

Name: Map Pane View is a 3D map
ID: esri_cad_3dMapCondition

ID: esri_geoprocessing_DataInterop_installed

ID: esri_geoprocessing_EditingScriptToolCondition

ID: esri_geoprocessing_mb_usegridrouter

ID: esri_geoprocessing_onlyBimCompositeLayerSelectedCondition

ID: esri_geoprocessing_onlyBimLayerSelectedCondition

ID: esri_geoprocessing_PortalCondition

ID: esri_projectItem_DefaultToolboxSelectedCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Python
ID: esri_geoprocessing_pythonWindow

Name: Geoprocessing
ID: esri_geoprocessing_toolBoxes

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Building Tool Gallery
ID: esri_bimToolsGallery

Name: Cad Tool Gallery
ID: esri_cadToolsGallery

Name: Analysis Gallery
ID: esri_geoprocessingGallery
Condition: esri_mapping_openProjectCondition

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Alignment
ID: esri_cad_2DGeoreferencingGroup
Condition: esri_cad_2dMapCondition

Name: Alignment
ID: esri_cad_3DGeoreferencingGroup
Condition: esri_cad_3dMapCondition

Name: Tools
ID: esri_geoprocessing_analysis2

Name: Geoprocessing
ID: esri_geoprocessing_analysisTools

Name: Tools
ID: esri_geoprocessing_bimToolsGroup

Name: Tools
ID: esri_geoprocessing_cadToolsGroup

Name: Data Interoperability
ID: esri_geoprocessing_datainterop_group

Name: Portal
ID: esri_geoprocessing_portal

Name: Geoprocessing
ID: esri_geoprocessing_projectTools

Name: Close
ID: esri_georeferencing_CloseGroup

Name: Prepare
ID: esri_georeferencing_PrepareGroup

Name: Save
ID: esri_georeferencing_SaveGroup

Name: Clipboard
ID: esri_modelbuilder_editGroup

Name: Export
ID: esri_modelbuilder_exportGroup

Name: Group
ID: esri_modelbuilder_groupGroup

Name: Insert
ID: esri_modelbuilder_insertGroup

Name: Text
ID: esri_modelbuilder_labelTextFormatGroup

Name: Layout
ID: esri_modelbuilder_layoutGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Links
ID: esri_modelbuilder_linkGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Mode
ID: esri_modelbuilder_modeGroup

Name: Model
ID: esri_modelbuilder_newModelGroup

Name: Orientation
ID: esri_modelbuilder_orientationGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Routing
ID: esri_modelbuilder_routingGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: Run
ID: esri_modelbuilder_runGroup

Name: Spacing
ID: esri_modelbuilder_spacingGroup
Condition: esri_geoprocessing_modelBuilderPane

Name: View
ID: esri_modelbuilder_viewGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: General
ID: esri_dataInterop_ETLToolGeneralPage

Name: Validation
ID: esri_geoprocessing_scriptToolValidationPage
Condition: esri_geoprocessing_EditingScriptToolCondition

Name: Toolbox Properties
ID: esri_geoprocessing_toolboxPropertiesPage

Name: General
ID: esri_geoprocessing_ToolGeneralPage

Name: Parameters
ID: esri_geoprocessing_ToolParametersPage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Gallery Items
ID: esri_geoprocessing_BimGalleryItemMenu

Name: Gallery Items
ID: esri_geoprocessing_CadGalleryItemMenu

Name: Tool Item
ID: esri_geoprocessing_CustomToolMenu

Name: Favorites Tool Item
ID: esri_geoprocessing_FavoritesItemMenu

Name: Gallery Item
ID: esri_geoprocessing_GalleryItemMenu

Name: History
ID: esri_geoprocessing_historyContainerMenu

Name: History
ID: esri_geoprocessing_historyItemMenu

Name: Toolbox
ID: esri_geoprocessing_insertMenu

Name: Joins and Relates
ID: esri_geoprocessing_JoinsRelatesMenu

Name: Progress Menu
ID: esri_geoprocessing_mainProgressMenu

Name: Package
ID: esri_geoprocessing_packageMenu

Name: GP Toolbox Project Item
ID: esri_geoprocessing_PythonToolboxMenu

Name: GP Python Toolbox Project Item
ID: esri_geoprocessing_PythonToolboxProjectMenu

Name: Python Toolbox Tool
ID: esri_geoprocessing_PythonToolMenu

Name: Recent Tool Item
ID: esri_geoprocessing_RecentItemMenu

Name: Search Tool Item
ID: esri_geoprocessing_SearchItemMenu

Name: GP Server Toolbox Project Item
ID: esri_geoprocessing_ServerToolboxMenu

Name: SystemTools Item
ID: esri_geoprocessing_SystemScriptToolMenu

Name: SystemTools Item
ID: esri_geoprocessing_SystemToolMenu

Name: Joins
ID: esri_geoprocessing_tableJoinsMenu

Name: Relates
ID: esri_geoprocessing_tableRelatesMenu

Name: New
ID: esri_geoprocessing_Toolbox_AddMenu

Name: Save As
ID: esri_geoprocessing_Toolbox_SaveAsMenu

Name: GP Toolbox Project Item
ID: esri_geoprocessing_ToolboxMenu

Name: GP Toolbox Project Item
ID: esri_geoprocessing_ToolboxProjectItemMenu

Name: GP Dialog Title Menu
ID: esri_geoprocessing_ToolDialogTitleMenu

Name: Tool Item
ID: esri_geoprocessing_ToolMenu

Name: Tool Model Item
ID: esri_geoprocessing_ToolModelMenu

Name: Toolset menu
ID: esri_geoprocessing_ToolsetMenu

Name: Variable
ID: esri_modelbuilder_addToDisplayVariableMenu

Name: Variable
ID: esri_modelbuilder_addToDisplayVariableMenuSelectedItem

Name: Logical
ID: esri_modelbuilder_conditionalPalette

Name: Connect
ID: esri_modelbuilder_connectMenu

Name: Tool
ID: esri_modelbuilder_editToolMenu

Name: Tool
ID: esri_modelbuilder_editToolMenuSelectedItem

Name: Grid Setting
ID: esri_modelbuilder_gridSettingsPallette
Condition: esri_geoprocessing_mb_usegridrouter

Name: Group
ID: esri_modelbuilder_groupContextMenu

Name: Group
ID: esri_modelbuilder_groupContextMenuFolded

Name: Connection
ID: esri_modelbuilder_inputConnectionMenu

Name: Iterators
ID: esri_modelbuilder_iteratorPalette

Name: Model
ID: esri_modelbuilder_modelMenu

Name: Model
ID: esri_modelbuilder_modelMenu2

Name: Connection
ID: esri_modelbuilder_outputConnectionMenu

Name: Variable
ID: esri_modelbuilder_parameterAddToDisplayVariableMenu

Name: Variable
ID: esri_modelbuilder_parameterAddToDisplayVariableMenuSelectedItem

Name: Variable
ID: esri_modelbuilder_parameterVariableMenu

Name: Variable
ID: esri_modelbuilder_parameterVariableMenuSelectedItem

Name: Filter
ID: esri_modelbuilder_searchFilterContextMenu

Name: Create Variable
ID: esri_modelbuilder_toolCreateVariableMenu

Name: Tool
ID: esri_modelbuilder_toolMenu

Name: Tool
ID: esri_modelbuilder_toolMenuSelectedItem

Name: Utilities
ID: esri_modelbuilder_utilitiesPalette

Name: Variable
ID: esri_modelbuilder_variableMenu

Name: Variable
ID: esri_modelbuilder_variableMenuSelectedItem

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Geoprocessing
ID: esri_geoprocessing_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_geoprocessing_selectByPalette

```

<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Select
ID: esri_geoprocessing_bimSelectToolPalette

Name: Link Shape
ID: esri_modelbuilder_linkShapeToolPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Control Point Table
ID: esri_geoprocessing_georeferencing_ControlLinkTablePane

Name: ModelReport
ID: esri_geoprocessing_MBReportPane

Name: ModelBuilder
ID: esri_geoprocessing_modelBuilderPane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_geoprocessing_dataInterop_ToolPropertyEditor

Name: Toolbox Properties
ID: esri_geoprocessing_toolboxProperties

ID: esri_geoprocessing_ToolEditor

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Building
ID: esri_geoprocessing_bimLayerTabGroup

Name: ModelBuilder
ID: esri_geoprocessing_MBTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Georeference
ID: esri_cad_3dgeoreferenceTab
Condition: esri_cad_3dGeoreferenceCondition

Name: Manage
ID: esri_geoprocessing_BimCompositeContextualTab
Condition: esri_geoprocessing_onlyBimCompositeLayerSelectedCondition

Name: Manage
ID: esri_geoprocessing_BimContextualTab
Condition: esri_geoprocessing_onlyBimLayerSelectedCondition

Name: Analysis
ID: esri_geoprocessing_MBAnalysisTab
Condition: esri_geoprocessing_modelBuilderPane

Name: Diagram
ID: esri_geoprocessing_MBDiagramTab1
Condition: esri_geoprocessing_modelBuilderPane

Name: ModelBuilder
ID: esri_geoprocessing_MBHomeTab
Condition: esri_geoprocessing_modelBuilderPane

Name: Insert
ID: esri_geoprocessing_MBInsertTab
Condition: esri_geoprocessing_modelBuilderPane

Name: View
ID: esri_geoprocessing_MBViewTab
Condition: esri_geoprocessing_modelBuilderPane

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="toolbar">toolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://arcgis.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_modelbuilder_labelTextFontToolBar

```



Click this link to view [ADGeoProcessing.daml](../blob/master/DAML/ADGeoProcessing.daml.xml).
