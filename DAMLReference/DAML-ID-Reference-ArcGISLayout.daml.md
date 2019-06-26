```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/23/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```


Click this link to view [ArcGISLayout.daml](../blob/master/DAML/ArcGISLayout.daml.xml).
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

Name: Activate
ID: esri_layouts_activateMap

Name: Add Guide
ID: esri_layouts_addGuide

Name: Add Guides...
ID: esri_layouts_addGuides

Name: Add to Current Selection
ID: esri_layouts_addToSelectionButton
Condition: esri_layouts_layoutPane

Name: Align Bottom
ID: esri_layouts_alignBottom

Name: Align Center
ID: esri_layouts_alignCenter

Name: Align Left
ID: esri_layouts_alignLeft

Name: Align Middle
ID: esri_layouts_alignMiddle

Name: Align Right
ID: esri_layouts_alignRight

Name: Align Top
ID: esri_layouts_alignTop

Name: Align to Page
ID: esri_layouts_alignToPage

Name: Select From Current Selection
ID: esri_layouts_andSelectionButton
Condition: esri_layouts_layoutPane

Name: More...
ID: esri_layouts_backgroundStyleButton

Name: More...
ID: esri_layouts_borderStyleButton

Name: Open
ID: esri_layouts_chartOpenButton

Name: Clear Selection
ID: esri_layouts_clearSelectionButton
Condition: esri_layouts_selectedElementsCondition

Name: More Colors...
ID: esri_layouts_colorSelectorButton

Name: Convert To Graphics
ID: esri_layouts_ConvertToGraphicsButton

Name: Create New Selection
ID: esri_layouts_createNewSelectionButton
Condition: esri_layouts_layoutPane

Name: Custom page size...
ID: esri_layouts_customNewLayoutButton

Name: Custom page size...
ID: esri_layouts_customPageSizeButton

Name: Select page from printer...
ID: esri_layouts_customPageSizeFromPrinter

Name: Close Activation
ID: esri_layouts_deactivateMap

Name: More...
ID: esri_layouts_defaultElevationGuideBarStyleButton

Name: More...
ID: esri_layouts_defaultLineStyleButton

Name: More...
ID: esri_layouts_defaultMapGridStyleButton

Name: More...
ID: esri_layouts_defaultMeterReferenceStyleButton

Name: More...
ID: esri_layouts_defaultNorthArrowStyleButton

Name: More...
ID: esri_layouts_defaultPointStyleButton

Name: More...
ID: esri_layouts_defaultPolygonStyleButton

Name: More...
ID: esri_layouts_defaultScaleBarStyleButton

Name: More...
ID: esri_layouts_defaultSlopeGuideStyleButton

Name: More...
ID: esri_layouts_defaultTextStyleButton

Name: Map Series
ID: esri_layouts_defineSeries

Name: Distribute Horizontally
ID: esri_layouts_distributeHorizontally

Name: Distribute Vertically
ID: esri_layouts_distributeVertically

ID: esri_layouts_dummyButton
Condition: false

Name: Edit Text
ID: esri_layouts_editTextButton

Name: More...
ID: esri_layouts_elevationGuideBarStyleButton

Name: Export to File...
ID: esri_layouts_exportMapSeries

Name: Group
ID: esri_layouts_groupSelectedElementsButton
Condition: esri_layouts_canGroupElementsCondition

Name: Import
ID: esri_layouts_import
Condition: esri_mapping_openProjectCondition

Name: Import Layout
ID: esri_layouts_importLayout
Condition: esri_mapping_openProjectCondition

Name: Import Map
ID: esri_layouts_importMap
Condition: esri_mapping_openProjectCondition

Name: Import layout file...
ID: esri_layouts_importPAGX

Name: Properties
ID: esri_layouts_layoutPropertiesButton
Condition: esri_layouts_layoutPane

Name: More...
ID: esri_layouts_lineStyleButton

Name: More...
ID: esri_layouts_mapGridStyleButton

Name: Open
ID: esri_layouts_mapOpenButton

Name: Properties
ID: esri_layouts_mapSeriesPropertiesButton
Condition: esri_layouts_layoutPane

Name: Refresh
ID: esri_layouts_mapSeriesRefreshButton

Name: More...
ID: esri_layouts_meterReferenceStyleButton

Name: Navigate
ID: esri_layouts_navigateContext
Condition: esri_layouts_condition

Name: Extent Indicator
ID: esri_layouts_newExtentIndicatorButton

Name: Slope Guide
ID: esri_layouts_newSlopeGuideButton
Condition: esri_layouts_layoutPane

Name: More...
ID: esri_layouts_northArrowStyleButton

Name: Selection
ID: esri_layouts_openSelectionSettings

Name: Import web map or print web map...
ID: esri_layouts_openWebMapFromFileButton
Condition: esri_mapping_openProjectCondition

Name: More Colors...
ID: esri_layouts_outlineColorSelectorButton

Name: Fixed Zoom In
ID: esri_layouts_pageFixedZoomInButton
Condition: esri_layouts_condition

Name: Fixed Zoom Out
ID: esri_layouts_pageFixedZoomOutButton
Condition: esri_layouts_condition

Name: Navigate to page
ID: esri_layouts_pageNavigate

Name: Next Extent
ID: esri_layouts_pageNextExtentButton
Condition: esri_layouts_condition

Name: Previous Extent
ID: esri_layouts_pagePrevExtentButton
Condition: esri_layouts_condition

Name: Zoom 100%
ID: esri_layouts_pageZoom100PercentButton
Condition: esri_layouts_condition

Name: Zoom to Page
ID: esri_layouts_pageZoomFullButton
Condition: esri_layouts_condition

Name: Page Width
ID: esri_layouts_pageZoomPageWidthButton
Condition: esri_layouts_condition

Name: Zoom To Selected
ID: esri_layouts_pageZoomToSelected
Condition: esri_layouts_selectedElementsCondition

Name: More...
ID: esri_layouts_pointStyleButton

Name: More...
ID: esri_layouts_polygonStyleButton

Name: New Layout
ID: esri_layouts_projectContainer_NewLayout

Name: Export to File...
ID: esri_layouts_projectItem_ExportLayout

Name: Properties
ID: esri_layouts_projectItem_LayoutProperties

Name: Open
ID: esri_layouts_projectItem_OpenLayout

Name: Delete
ID: esri_layouts_projectItem_RemoveLayout

Name: Remove All Guides
ID: esri_layouts_removeAllGuides

Name: Remove
ID: esri_layouts_removeExtentIndicatorButton

Name: Remove From Current Selection
ID: esri_layouts_removeFromSelectionButton
Condition: esri_layouts_layoutPane

Name: Remove
ID: esri_layouts_removeGridButton

Name: Remove Guide
ID: esri_layouts_removeGuide

Name: Remove
ID: esri_layouts_removeLegendItemButton

Name: Remove
ID: esri_layouts_removeTableFrameFieldButton

Name: Create an empty map frame
ID: esri_layouts_reshapeMapFrameSource_Empty
Condition: esri_layouts_layoutPane

Name: Create a new map
ID: esri_layouts_reshapeMapFrameSource_New
Condition: esri_layouts_layoutPane

Name: Use selected map in project window
ID: esri_layouts_reshapeMapFrameSource_Project
Condition: esri_layouts_layoutPane

Name: Show properties after sketching
ID: esri_layouts_reshapeMapFrameSource_Properties
Condition: esri_mapping_mapPane

Name: Save As Default
ID: esri_layouts_saveAsDefaultLegendItem

Name: Save As Default
ID: esri_layouts_saveAsDefaultTableFrameField

Name: Save to Style
ID: esri_layouts_saveAsStyle

Name: More...
ID: esri_layouts_scaleBarStyleButton

Name: Select All
ID: esri_layouts_selectAllButton

Name: Select
ID: esri_layouts_selectContext
Condition: esri_layouts_layoutPaneCondition

Name: Select page from printer...
ID: esri_layouts_selectPageFromPrinter

Name: Set as Default
ID: esri_layouts_setDefaultSymbol
Condition: esri_layouts_singleElementSelectedCondition

Name: More...
ID: esri_layouts_shadowStyleButton

Name: Format Background
ID: esri_layouts_showBackgroundStyleDockPaneButton

Name: Format Border
ID: esri_layouts_showBorderStyleDockPaneButton

Name: Properties
ID: esri_layouts_showElementDockPaneButton

Name: Element
ID: esri_layouts_showElementDockPaneButtonForView
Condition: esri_layouts_condition

Name: Format Elevation Guide Bar
ID: esri_layouts_showElevationGuideBarStyleDockPaneButton

Name: Show/Hide Leader
ID: esri_layouts_showExtentIndicatorLeaderButton

Name: Guides
ID: esri_layouts_showHideGuides

Name: Rulers
ID: esri_layouts_showHideRulers

Name: Show/Hide Leader
ID: esri_layouts_showLeader

Name: Format Symbol
ID: esri_layouts_showLineSymbolDockPaneButton

Name: Format Meter Reference Guide
ID: esri_layouts_showMeterReferenceStyleDockPaneButton

Name: Format North Arrow
ID: esri_layouts_showNorthArrowStyleDockPaneButton

Name: Format Symbol
ID: esri_layouts_showPointSymbolDockPaneButton

Name: Format Symbol
ID: esri_layouts_showPolygonSymbolDockPaneButton

Name: Proofing Options
ID: esri_layouts_showProofingDialogButton

Name: Format Scale Bar
ID: esri_layouts_showScaleBarStyleDockPaneButton

Name: Format Shadow
ID: esri_layouts_showShadowStyleDockPaneButton

Name: Format Slope Guide
ID: esri_layouts_showSlopeGuideStyleDockPaneButton

Name: Check Spelling
ID: esri_layouts_showSpellCheckPane

Name: Format Text Symbol
ID: esri_layouts_showTextSymbolDockPaneButton

Name: Format North Arrow
ID: esri_layouts_showTopoNorthArrowStyleDockPaneButton

Name: More...
ID: esri_layouts_slopeGuideStyleButton

Name: Format Slope Guide
ID: esri_layouts_slopeGuideStyleDockPaneButton

Name: Open
ID: esri_layouts_tableOpenButton

Name: More Colors...
ID: esri_layouts_textColorSelectorButton

Name: More...
ID: esri_layouts_textStyleButton

Name: Shrink Font
ID: esri_layouts_textSymbolDecreaseSizeButton

Name: Grow Font
ID: esri_layouts_textSymbolIncreaseSizeButton

Name: More...
ID: esri_layouts_topoNorthArrowStyleButton

Name: Ungroup
ID: esri_layouts_ungroupSelectedElementsButton
Condition: esri_layouts_selectedGroupElementsCondition

Name: Group
ID: esri_reports_addGroupButton

Name: Clear Selection
ID: esri_reports_clearSelectionButton
Condition: esri_layouts_selectedElementsCondition

Name: Custom page size...
ID: esri_reports_customPageSizeButton

Name: Select page from printer...
ID: esri_reports_customPageSizeFromPrinter

Name: Import
ID: esri_reports_importReportFile

Name: Navigate
ID: esri_reports_navigateContext
Condition: esri_layouts_condition

Name: New Report
ID: esri_reports_newLayerReport

Name: Zoom to Page
ID: esri_reports_pageZoomFullButton
Condition: esri_layouts_condition

Name: Import Report
ID: esri_reports_projectContainer_importReportFile

Name: New Report
ID: esri_reports_projectContainer_NewReport

Name: Open
ID: esri_reports_projectItem_OpenReportView

Name: Delete
ID: esri_reports_projectItem_RemoveReport

Name: Properties
ID: esri_reports_projectItem_ReportProperties

Name: Remove group
ID: esri_reports_removeGroupButton

Name: Properties
ID: esri_reports_reportPageSetupPropertiesButton
Condition: esri_reports_reportPane

Name: Properties
ID: esri_reports_reportPropertiesButton
Condition: esri_reports_reportPane

Name: Select All
ID: esri_reports_selectAllButton
Condition: esri_reports_reportSectionActiveCondition

Name: Properties
ID: esri_reports_showElementDockPaneButton

Name: Zoom To Section
ID: esri_reports_zoomToActiveSection
Condition: esri_reports_reportSectionActiveCondition

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Label Position
ID: esri_layouts_labelPosition

Name: Frequency
ID: esri_layouts_marksFrequencyComboBox

Name: Position
ID: esri_layouts_marksPositionComboBox

Name: Type
ID: esri_layouts_northTypeComboBox

Name: Frequency
ID: esri_layouts_numbersFrequencyComboBox

Name: Position
ID: esri_layouts_numbersPositionComboBox

Name: Resize Behavior
ID: esri_layouts_resizeBehaviorComboBox

Name: Element Part
ID: esri_layouts_subElementComboBox

Name: Size
ID: esri_layouts_symbolSizeComboBox

Name: Width
ID: esri_layouts_symbolWidthComboBox

Name: Font Size
ID: esri_layouts_textSymbolFontSizeComboBox

Name: Font Style
ID: esri_layouts_textSymbolStyleComboBox

Name: Units
ID: esri_layouts_unitsComboBox

```

<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Show one division before zero
ID: esri_layouts_divisionsBeforeZero

Name: Fixed frame
ID: esri_layouts_fixedFrame

Name: Use fractional characters
ID: esri_layouts_numbersFractionalCharecter

Name: Guides
ID: esri_layouts_showHideGuidesCheck

Name: Rulers
ID: esri_layouts_showHideRulersCheck

```

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Fill
ID: esri_layouts_disabledColorGallery

Name: High Band
ID: esri_layouts_elevationGuideBarHighColorGallery

Name: Highest Band
ID: esri_layouts_elevationGuideBarHighestColorGallery

Name: Low Band
ID: esri_layouts_elevationGuideBarLowColorGallery

Name: Medium Band
ID: esri_layouts_elevationGuideBarMediumColorGallery

Name: Fill
ID: esri_layouts_fillColorGallery

Name: Line
ID: esri_layouts_lineColorGallery

Name: Color
ID: esri_layouts_meterReferenceColorGallery

Name: Size & Position
ID: esri_layouts_sizeAndPositionControl
Condition: esri_layouts_selectedElementsNotPartsCondition

Name: Color
ID: esri_layouts_textColorGallery

Name: Font
ID: esri_layouts_textSymbolFontControl

Name: Design Color
ID: esri_reports_colorControl

Name: Design Exclusion
ID: esri_reports_exclusionControl

Name: Design General
ID: esri_reports_generalControl

Name: Design Size
ID: esri_reports_sizeControl

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Add Field
ID: esri_layouts_addFieldToTableMenu
Condition: esri_layouts_layoutPane

Name: Use existing map
ID: esri_layouts_reshapeMapFrameSource_Existing
Condition: esri_layouts_layoutPane

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Division Value
ID: esri_layouts_divisionsEditBox

Name: Label
ID: esri_layouts_label

Name: Calculated Angle
ID: esri_layouts_northCalculatedAngleEditBox

Name: Calibration Angle
ID: esri_layouts_northCalibrationAngleEditBox

```

<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Divisions
ID: esri_layouts_numDivisionsSpinner

Name: Subdivisions
ID: esri_layouts_numSubDivisionsSpinner

```

<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Inline Edit
ID: esri_layouts_inlineEditTool
Condition: esri_layouts_layoutPane

Name: Curve
ID: esri_layouts_newBezierCurveTool

Name: Chart Frame
ID: esri_layouts_newChartFrameTool

Name: Circle
ID: esri_layouts_newCircleParagraphTool
Condition: esri_layouts_layoutPaneCondition

Name: Circle
ID: esri_layouts_newCircleTool
Condition: esri_layouts_layoutPaneCondition

Name: Elevation Guide Bar
ID: esri_layouts_newElevationGuideBarTool

Name: Ellipse
ID: esri_layouts_newEllipseParagraphTool
Condition: esri_layouts_layoutPaneCondition

Name: Ellipse
ID: esri_layouts_newEllipseTool
Condition: esri_layouts_layoutPaneCondition

Name: ICM Meter Reference Guide
ID: esri_layouts_newICMMeterReferenceGuideTool

Name: JOG Meter Reference Guide
ID: esri_layouts_newJOGMeterReferenceGuideTool

Name: Lasso
ID: esri_layouts_newLassoTool
Condition: esri_layouts_layoutPaneCondition

Name: Legend
ID: esri_layouts_newLegendTool
Condition: esri_layouts_layoutPane

Name: Line
ID: esri_layouts_newLineTool
Condition: esri_layouts_layoutPaneCondition

Name: Circle
ID: esri_layouts_newMapFrameCircleTool
Condition: esri_layouts_layoutPaneCondition

Name: Ellipse
ID: esri_layouts_newMapFrameEllipseTool
Condition: esri_layouts_layoutPaneCondition

Name: Lasso
ID: esri_layouts_newMapFrameLassoTool
Condition: esri_layouts_layoutPaneCondition

Name: Polygon
ID: esri_layouts_newMapFramePolygonTool
Condition: esri_layouts_layoutPaneCondition

Name: Rectangle
ID: esri_layouts_newMapFrameRectangleTool
Condition: esri_layouts_layoutPaneCondition

Name: North Arrow
ID: esri_layouts_newNorthArrowTool
Condition: esri_layouts_layoutPaneCondition

Name: Freehand
ID: esri_layouts_newOpenLassoTool
Condition: esri_layouts_layoutPaneCondition

Name: Picture
ID: esri_layouts_newPictureTool

Name: Text
ID: esri_layouts_newPointTextTool
Condition: esri_layouts_layoutPaneCondition

Name: Point
ID: esri_layouts_newPointTool
Condition: esri_layouts_layoutPaneCondition

Name: Polygon
ID: esri_layouts_newPolygonParagraphTool
Condition: esri_layouts_layoutPaneCondition

Name: Polygon
ID: esri_layouts_newPolygonTool
Condition: esri_layouts_layoutPaneCondition

Name: Additional Surrounds
ID: esri_layouts_newProductionToolPlaceHolder

Name: Terrain Obstacle Profile
ID: esri_layouts_newProfileFrameTool

Name: Rectangle
ID: esri_layouts_newRectangleParagraphTool
Condition: esri_layouts_layoutPaneCondition

Name: Rectangle
ID: esri_layouts_newRectangleTool
Condition: esri_layouts_layoutPaneCondition

Name: Scale Bar
ID: esri_layouts_newScaleBarTool
Condition: esri_layouts_layoutPaneCondition

Name: Slope Guide
ID: esri_layouts_newSlopeGuideTool

Name: Curved Text
ID: esri_layouts_newSplinedTextTool

Name: Table Frame
ID: esri_layouts_newTableFrameTool

Name: TLM Meter Reference Guide
ID: esri_layouts_newTLMMeterReferenceGuideTool

Name: U.S. National Grid Reference Box
ID: esri_layouts_newUSNGMeterReferenceGuideTool

Name: Navigate
ID: esri_layouts_pageNavigateTool

Name: Pan
ID: esri_layouts_pagePanTool
Condition: esri_layouts_condition

Name: Circle
ID: esri_layouts_reshapeMapFrameCircleTool
Condition: esri_layouts_mapFrameDesignCondition

Name: Ellipse
ID: esri_layouts_reshapeMapFrameEllipseTool
Condition: esri_layouts_mapFrameDesignCondition

Name: Lasso
ID: esri_layouts_reshapeMapFrameLassoTool
Condition: esri_layouts_mapFrameDesignCondition

Name: Polygon
ID: esri_layouts_reshapeMapFramePolygonTool
Condition: esri_layouts_mapFrameDesignCondition

Name: Rectangle
ID: esri_layouts_reshapeMapFrameRectangleTool
Condition: esri_layouts_mapFrameDesignCondition

Name: Circle
ID: esri_layouts_selectByCircleTool
Condition: esri_layouts_layoutPaneCondition

Name: Lasso
ID: esri_layouts_selectByLassoTool
Condition: esri_layouts_layoutPaneCondition

Name: Line
ID: esri_layouts_selectByLineTool
Condition: esri_layouts_layoutPaneCondition

Name: Polygon
ID: esri_layouts_selectByPolygonTool
Condition: esri_layouts_layoutPaneCondition

Name: Rectangle
ID: esri_layouts_selectByRectangleTool
Condition: esri_layouts_layoutPaneCondition

Name: Mean
ID: esri_reports_addAvgStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Count
ID: esri_reports_addCountStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Maximum
ID: esri_reports_addMaxStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Median
ID: esri_reports_addMedianStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Minimum
ID: esri_reports_addMinStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Standard Deviation
ID: esri_reports_addStdDevStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Sum
ID: esri_reports_addSumStatisticTool
Condition: esri_reports_canAddFieldStatisticElementCondition

Name: Curve
ID: esri_reports_newBezierCurveTool
Condition: esri_reports_canAddElementCondition

Name: Circle
ID: esri_reports_newCircleTool
Condition: esri_reports_canAddElementCondition

Name: Ellipse
ID: esri_reports_newEllipseTool
Condition: esri_reports_canAddElementCondition

Name: Field
ID: esri_reports_newFieldElementTool
Condition: esri_reports_canAddFieldElementCondition

Name: Lasso
ID: esri_reports_newLassoTool
Condition: esri_reports_canAddElementCondition

Name: Line
ID: esri_reports_newLineTool
Condition: esri_reports_canAddElementCondition

Name: Freehand
ID: esri_reports_newOpenLassoTool
Condition: esri_reports_canAddElementCondition

Name: Picture
ID: esri_reports_newPictureTool
Condition: esri_reports_canAddElementCondition

Name: Point
ID: esri_reports_newPointTool
Condition: esri_reports_canAddElementCondition

Name: Polygon
ID: esri_reports_newPolygonTool
Condition: esri_reports_canAddElementCondition

Name: Rectangle
ID: esri_reports_newRectangleParagraphTool
Condition: esri_reports_canAddElementCondition

Name: Rectangle
ID: esri_reports_newRectangleTool
Condition: esri_reports_canAddElementCondition

```

<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_layouts_tocViews

ID: esri_reports_tocViews

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_LayoutContainer

ID: esri_layouts_backgroundGroupCondition

ID: esri_layouts_borderGroupCondition

Name: The selected elements can be grouped.
ID: esri_layouts_canGroupElementsCondition

Name: All layout states
ID: esri_layouts_condition

ID: esri_layouts_elevationGuideBarDesignCondition

ID: esri_layouts_layoutPaneCondition

ID: esri_layouts_lineGroupCondition

Name: A map is activated
ID: esri_layouts_mapActivatedCondition

ID: esri_layouts_mapFrameDesignCondition

Name: Show map series contexutual tab.
ID: esri_layouts_mapSeriesDesignCondition

ID: esri_layouts_meterReferenceDesignCondition

ID: esri_layouts_multiMapSurroundDesignCondition

ID: esri_layouts_northArrowDesignCondition

ID: esri_layouts_pointGroupCondition

ID: esri_layouts_polygonGroupCondition

ID: esri_layouts_scaleBarDesignCondition

Name: Elements or element parts are selected in the active layout view.
ID: esri_layouts_selectedElementOrPartsCondition

Name: Elements are selected in the active layout view.
ID: esri_layouts_selectedElementsCondition

Name: Elements are selected in the active layout view and FORMAT selection is set to the whole element not a part.
ID: esri_layouts_selectedElementsNotPartsCondition

Name: Group elements are selected in the active layout view.
ID: esri_layouts_selectedGroupElementsCondition

Name: Map surrounds are selected in the active layout view.
ID: esri_layouts_selectedMapSurroundsCondition

ID: esri_layouts_shadowGroupCondition

Name: An element is selected.
ID: esri_layouts_singleElementSelectedCondition

ID: esri_layouts_slopeGuideDesignCondition

ID: esri_layouts_subElementGroupCondition

ID: esri_ReportContainer

ID: esri_reports_canAddElementCondition

ID: esri_reports_canAddFieldElementCondition

ID: esri_reports_canAddFieldStatisticElementCondition

ID: esri_reports_detailsFormatCondition

ID: esri_reports_groupFooterFormatCondition

ID: esri_reports_groupHeaderFormatCondition

ID: esri_reports_pageFooterFormatCondition

ID: esri_reports_pageHeaderFormatCondition

ID: esri_reports_reportFooterFormatCondition

ID: esri_reports_reportHeaderFormatCondition

ID: esri_reports_reportSectionActiveCondition

ID: esri_reports_reportSourceConnectedCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Element
ID: esri_layouts_elementDockPane
Condition: esri_layouts_layoutPaneCondition

Name: Check Spelling
ID: esri_layouts_spellCheckDockPane
Condition: esri_layouts_layoutPaneCondition

Name: Create New Report
ID: esri_reports_reportsWizardDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Background
ID: esri_layouts_backgroundStyleGalleryInLine

Name: Border
ID: esri_layouts_borderStyleGalleryInLine

Name: Dynamic Text
ID: esri_layouts_dynamicTextGallery

Name: Elevation Guide Bar
ID: esri_layouts_elevationGuideBarStyleGallery

Name: Elevation Guide Bar
ID: esri_layouts_elevationGuideBarStyleGalleryInLine

Name: New Layout
ID: esri_layouts_gallery
Condition: esri_mapping_openProjectCondition

Name: Symbol
ID: esri_layouts_lineStyleGallery

Name: Line
ID: esri_layouts_lineStyleGalleryInLine

Name: Source
ID: esri_layouts_mapFrameSourceGallery

Name: Map Frame
ID: esri_layouts_mapSurroundMapFrameGallery

Name: Meter Reference Guide
ID: esri_layouts_meterReferenceStyleGallery

Name: Meter Reference Guide
ID: esri_layouts_meterReferenceStyleGalleryInLine

Name: Chart Frame
ID: esri_layouts_newChartGallery
Condition: esri_layouts_layoutPane

Name: Extent Indicator
ID: esri_layouts_newExtentIndicatorMapFrameGallery

Name: Map Frame
ID: esri_layouts_newMapFrameGallery

Name: Grid
ID: esri_layouts_newMapGridStyleGallery

Name: Additional Surrounds
ID: esri_layouts_newProductionToolGallery

Name: North Arrow
ID: esri_layouts_northArrowStyleGallery

Name: North Arrow
ID: esri_layouts_northArrowStyleGalleryInLine

Name: Orientation
ID: esri_layouts_pageOrientationGallery

Name: Size
ID: esri_layouts_pageSizeGallery

Name: Symbol
ID: esri_layouts_pointStyleGallery

Name: Point
ID: esri_layouts_pointStyleGalleryInLine

Name: Symbol
ID: esri_layouts_polygonStyleGallery

Name: Polygon Symbol
ID: esri_layouts_polygonStyleGalleryInLine

Name: Scale Bar
ID: esri_layouts_scaleBarStyleGallery

Name: Scale Bar
ID: esri_layouts_scaleBarStyleGalleryInLine

ID: esri_layouts_seriesGallery

Name: Drop Shadow
ID: esri_layouts_shadowStyleGalleryInLine

Name: Slope Guide
ID: esri_layouts_slopeGuideStyleGalleryInLine

Name: Symbol
ID: esri_layouts_textStyleGallery

Name: Text
ID: esri_layouts_textStyleGalleryInLine

Name: North Arrow
ID: esri_layouts_topoNorthArrowStyleGalleryInLine

Name: Dynamic Text
ID: esri_reports_dynamicTextGallery
Condition: esri_reports_reportSectionActiveCondition

Name: Orientation
ID: esri_reports_pageOrientationGallery

Name: Size
ID: esri_reports_pageSizeGallery

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Map
ID: esri_layouts_activatedMapGroup

Name: Arrange
ID: esri_layouts_arrangeGroup
Condition: esri_layouts_selectedElementsNotPartsCondition

Name: Background
ID: esri_layouts_backgroundFormatGroup
Condition: esri_layouts_backgroundGroupCondition

Name: Border
ID: esri_layouts_borderFormatGroup
Condition: esri_layouts_borderGroupCondition

Name: Clipboard
ID: esri_layouts_clipboardGroup

Name: Symbol
ID: esri_layouts_elevationGuideBarFormatGroup
Condition: esri_layouts_elevationGuideBarCondition

Name: Graphics
ID: esri_layouts_insertGraphicGroup

Name: Map Frames
ID: esri_layouts_insertMapFrameGroup

Name: Map Surrounds
ID: esri_layouts_insertMapSurroundGroup

Name: Text
ID: esri_layouts_insertTextGroup

Name: Symbol
ID: esri_layouts_lineFormatGroup
Condition: esri_layouts_lineGroupCondition

Name: Navigate
ID: esri_layouts_mapActivatedPageNavigateGroup

Name: Map
ID: esri_layouts_mapFrameGroup

Name: Map Frame
ID: esri_layouts_mapSurroundMapFrameGroup

Name: Symbol
ID: esri_layouts_meterReferenceFormatGroup
Condition: esri_layouts_meterReferenceCondition

Name: Angle
ID: esri_layouts_northArrowAngleGroup

Name: Symbol
ID: esri_layouts_northArrowFormatGroup
Condition: esri_layouts_northArrowCondition

Name: Page Setup
ID: esri_layouts_pageDesignGroup

Name: Navigate
ID: esri_layouts_pageNavigateGroup

Name: Show
ID: esri_layouts_pageShowGroup

Name: Symbol
ID: esri_layouts_pointFormatGroup
Condition: esri_layouts_pointGroupCondition

Name: Symbol
ID: esri_layouts_polygonFormatGroup
Condition: esri_layouts_polygonGroupCondition

Name: Review
ID: esri_layouts_reviewGroup

Name: Divisions
ID: esri_layouts_scaleBarDivisionsGroup

Name: Symbol
ID: esri_layouts_scaleBarFormatGroup
Condition: esri_layouts_scaleBarCondition

Name: Marks
ID: esri_layouts_scaleBarMarksGroup

Name: Numbers
ID: esri_layouts_scaleBarNumbersGroup

Name: Units
ID: esri_layouts_scaleBarUnitsGroup

Name: Elements
ID: esri_layouts_selectionGroup

Name: Drop Shadow
ID: esri_layouts_shadowFormatGroup
Condition: esri_layouts_shadowGroupCondition

Name: Size & Position
ID: esri_layouts_sizeAndPositionGroup
Condition: esri_layouts_selectedElementsNotPartsCondition

Name: Symbol
ID: esri_layouts_slopeGuideFormatGroup
Condition: esri_layouts_slopeGuideCondition

Name: Current Selection
ID: esri_layouts_subElementGroup
Condition: esri_layouts_subElementGroupCondition

Name: Text Symbol
ID: esri_layouts_textFormatGroup

Name: Symbol
ID: esri_layouts_topoNorthArrowFormatGroup
Condition: esri_layouts_topoNorthArrowCondition

Name: Project
ID: esri_project_layout

Name: Project
ID: esri_project_report

Name: Appearance
ID: esri_reports_colorGroup
Condition: esri_reports_reportPane

Name: Exclusion
ID: esri_reports_exclusionGroup
Condition: esri_reports_reportPane

Name: General
ID: esri_reports_generalGroup
Condition: esri_reports_reportPane

Name: Data
ID: esri_reports_insertDataGroup
Condition: esri_reports_reportPane

Name: Graphics
ID: esri_reports_insertGraphicGroup

Name: Text
ID: esri_reports_insertTextGroup

Name: Page Setup
ID: esri_reports_pageDesignGroup

Name: Navigate
ID: esri_reports_pageNavigateGroup

Name: Elements
ID: esri_reports_selectionGroup

Name: Size
ID: esri_reports_sizeGroup
Condition: esri_reports_reportPane

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Color Management
ID: esri_layouts_colorManagementPage

Name: General
ID: esri_layouts_layoutGeneralPage

Name: Page Setup
ID: esri_layouts_layoutSetupPage

Name: View
ID: esri_layouts_mapFrameViewPage

Name: View
ID: esri_layouts_mapFrameViewPage

Name: Map Series
ID: esri_layouts_mapSeriesPage

Name: Color Management
ID: esri_reports_reportColorManagementPropPage

Name: General
ID: esri_reports_reportGeneralPage

Name: Grouping and Sorting
ID: esri_reports_reportGroupSortPage

Name: Page Setup
ID: esri_reports_reportPageSetupPage

Name: Source
ID: esri_reports_reportSourcePage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Align
ID: esri_layouts_alignMenu
Condition: esri_layouts_selectedElementsNotPartsCondition

Name: Layout Menu
ID: esri_layouts_categoryContextMenu

Name: Chart Frame Menu
ID: esri_layouts_chartContextMenu

Name: Element Menu
ID: esri_layouts_elementBasicSubMenu

Name: Element Menu
ID: esri_layouts_elementContextMenu

Name: Extent Indicator Menu
ID: esri_layouts_extentIndicatorContextMenu

Name: Grid Menu
ID: esri_layouts_gridContextMenu

ID: esri_layouts_groupElementContextMenu

Name: Guide
ID: esri_layouts_guideContextMenu

Name: Layout Menu
ID: esri_layouts_layoutContextMenu

Name: Legend Menu
ID: esri_layouts_legendContextMenu

Name: Legend Item Menu
ID: esri_layouts_legendItemContextMenu

Name: Map Frame Menu
ID: esri_layouts_mapFrameContextMenu

Name: Map Series Menu
ID: esri_layouts_mapSeriesContextMenu

Name: Map Series Page Menu
ID: esri_layouts_mapSeriesPageContextMenu

Name: New Layout
ID: esri_layouts_projectContainer

Name: Layout Menu
ID: esri_layouts_projectItem

Name: Ruler
ID: esri_layouts_rulerContextMenu

Name: Table Frame Menu
ID: esri_layouts_tableFrameContextMenu

Name: Field Menu
ID: esri_layouts_tableFrameFieldContextMenu

Name: Text Menu
ID: esri_layouts_textContextMenu

Name: Layout Filter
ID: esri_mapping_tocLayoutFilterMenu

ID: esri_report_reportElementInlineMenu

Name: Element Menu
ID: esri_reports_elementBasicSubMenu

Name: Element Menu
ID: esri_reports_elementContextMenu

Name: New Layout
ID: esri_reports_projectContainerMenu

Name: Report Menu
ID: esri_reports_projectItemMenu

ID: esri_reports_reportDetailsContextMenu

ID: esri_reports_reportFooterContextMenu

ID: esri_reports_reportGroupFooterContextMenu

ID: esri_reports_reportGroupHeaderContextMenu

ID: esri_reports_reportHeaderContextMenu

ID: esri_reports_reportPageFooterContextMenu

ID: esri_reports_reportPageHeaderContextMenu

Name: Reports Menu
ID: esri_reports_reportsContextMenu

ID: esri_reports_reportSectionContextMenu

ID: esri_reports_textElementContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Layout
ID: esri_layouts

Name: Reports
ID: esri_reports_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="buttonpalette">buttonPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No buttonPalette declared.</p>
<h3><a id="toolpalette">toolPalette</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Create a line element in a layout
ID: esri_layouts_newLineGraphicToolPalette

Name: Create a map frame in a layout
ID: esri_layouts_newMapFrameToolPalette

Name: Create a graphic element in a layout
ID: esri_layouts_newPolygonGraphicToolPalette

Name: Create a text element in a layout
ID: esri_layouts_newTextToolPalette

Name: Reshape
ID: esri_layouts_reshapeMapFrameToolPalette

Name: Select
ID: esri_layouts_selectToolPalette

Name: Create a line element in a report
ID: esri_reports_newLineGraphicToolPalette

Name: Create a graphic element in a report
ID: esri_reports_newPolygonGraphicToolPalette

Name: Statistics
ID: esri_reports_statisticToolPalette

```

<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Layout
ID: esri_layouts_layoutPane

Name: Report
ID: esri_reports_reportPane

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Map Frame Properties
ID: esri_layouts_MapFrameMultiPropertySheet

Name: Map Frame Properties
ID: esri_layouts_mapFramePropertySheet

Name: Layout Properties
ID: esri_layouts_propertySheet

Name: Report Properties
ID: esri_reports_propertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="splitbutton">splitButton</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Define a map series on the layout
ID: esri_layouts_mapSeriesSplitButton

Name: Add a chart frame to a layout.
ID: esri_layouts_newChartSplitButton

Name: Add a north arrow to a layout.
ID: esri_layouts_newNorthArrowSplitButton

Name: Add an additional map surround to a layout.
ID: esri_layouts_newProductionSplitButton

Name: Add a scale bar to a layout.
ID: esri_layouts_newScaleBarSplitButton

Name: Create a new report.
ID: esri_reports_newReportSplitButton

```

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No subgroups declared.</p>
<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Activated Map Frame
ID: esri_layouts_activatedMapTabGroup

Name: Layout
ID: esri_layouts_layoutTabGroup

Name: Manage
ID: esri_layouts_LayoutTabGroup

Name: Selection
ID: esri_layouts_selectionTabGroup

Name: Manage
ID: esri_reports_ReportTabGroup

Name: Report Section
ID: esri_reports_selectedSectionTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Layout
ID: esri_layouts_ActivateMapTab
Condition: esri_layouts_mapActivatedCondition

Name: Analysis
ID: esri_layouts_analysisTab
Condition: esri_layouts_layoutPane

Name: Format
ID: esri_layouts_FormatTab
Condition: esri_layouts_selectedElementOrPartsCondition

Name: Layout
ID: esri_layouts_homeTab
Condition: esri_layouts_layoutPane

Name: Insert
ID: esri_layouts_insertTab
Condition: esri_layouts_layoutPane

Name: Layout
ID: esri_layouts_LayoutContainer
Condition: esri_LayoutContainer

Name: Design
ID: esri_layouts_multiMapSurroundDesignTab
Condition: esri_layouts_multiMapSurroundDesignCondition

Name: Design
ID: esri_layouts_northArrowDesignTab
Condition: esri_layouts_northArrowDesignCondition

Name: Design
ID: esri_layouts_scaleBarDesignTab
Condition: esri_layouts_scaleBarDesignCondition

Name: View
ID: esri_layouts_viewTab
Condition: esri_layouts_layoutPane

Name: Analysis
ID: esri_reports_analysisTab
Condition: esri_reports_reportPane

Name: Format
ID: esri_reports_detailsFormatTab
Condition: esri_reports_detailsFormatCondition

Name: Format
ID: esri_reports_groupFooterFormatTab
Condition: esri_reports_groupFooterFormatCondition

Name: Format
ID: esri_reports_groupHeaderFormatTab
Condition: esri_reports_groupHeaderFormatCondition

Name: Report
ID: esri_reports_homeTab
Condition: esri_reports_reportPane

Name: Insert
ID: esri_reports_insertTab
Condition: esri_reports_reportPane

Name: Format
ID: esri_reports_pageFooterFormatTab
Condition: esri_reports_pageFooterFormatCondition

Name: Format
ID: esri_reports_pageHeaderFormatTab
Condition: esri_reports_pageHeaderFormatCondition

Name: Report
ID: esri_reports_ReportContainer
Condition: esri_ReportContainer

Name: Format
ID: esri_reports_reportFooterFormatTab
Condition: esri_reports_reportFooterFormatCondition

Name: Format
ID: esri_reports_reportHeaderFormatTab
Condition: esri_reports_reportHeaderFormatCondition

Name: View
ID: esri_reports_viewTab
Condition: esri_reports_reportPane

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="toolbar">toolbar</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_layouts_textSymbolFontToolbar

```



Click this link to view [ArcGISLayout.daml](../blob/master/DAML/ArcGISLayout.daml.xml).
