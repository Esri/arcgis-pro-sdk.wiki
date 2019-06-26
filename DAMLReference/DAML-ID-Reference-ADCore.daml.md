```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/23/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).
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

Name: Add To Favorites
ID: esri_addFavoriteButton
Condition: esri_projectItem_isValidAndOpenProjectCondition

Name: Add To New Projects
ID: esri_addProjectItemToNewProjectsButton
Condition: esri_projectItem_isValidAndOpenProjectCondition

Name: Add To Project
ID: esri_core_addToProject

Name: Copy
ID: esri_core_editCopyButton

Name: Copy Path
ID: esri_core_editCopyPaths

Name: Cut
ID: esri_core_editCutButton

Name: Delete
ID: esri_core_editDeleteButton

Name: Paste
ID: esri_core_editPasteButton

Name: Paste Special
ID: esri_core_editPasteSpecialButton

Name: Exit
ID: esri_core_exitApplicationButton

Name: Folder
ID: esri_core_newFolderButton

Name: New
ID: esri_core_newProjectButton

Name: Open
ID: esri_core_openButton

Name: Open
ID: esri_core_openProjectButton

Name: Create Thumbnail
ID: esri_core_previewCaptureThumbnail
Condition: esri_core_previewCaptureThumbnail_condition

Name: Fixed Zoom In
ID: esri_core_previewFixedZoomInButton

Name: Fixed Zoom Out
ID: esri_core_previewFixedZoomOutButton

Name: Next Extent
ID: esri_core_previewNextExtentButton

Name: Previous Extent
ID: esri_core_previewPrevExtentButton

Name: Zoom Full Extent
ID: esri_core_previewZoomFullButton

Name: Zoom To Selection
ID: esri_core_previewZoomToSelectionButton
Condition: esri_core_previewZoomToSelectionButton

Name: Columns
ID: esri_core_projectDetailsView
Condition: esri_core_resourcesPane

Name: Tiles
ID: esri_core_projectTilesView
Condition: esri_core_resourcesPane

Name: Default Sort
ID: esri_core_projectViewClearSort
Condition: esri_core_resourcesPane

Name: Redo
ID: esri_core_redoButton

Name: Refresh
ID: esri_core_refresh

Name: Remove
ID: esri_core_Remove

Name: Rename
ID: esri_core_rename

Name: Repair
ID: esri_core_repairProjectItem

Name: Save As
ID: esri_core_saveProjectAsButton
Condition: esri_mapping_openProjectCondition

Name: Save
ID: esri_core_saveProjectButton
Condition: esri_mapping_openProjectCondition

Name: Contents
ID: esri_core_showContentsDockPane

Name: Help
ID: esri_core_showHelpButton

Name: Options
ID: esri_core_showOptionsSheetButton

Name: Catalog Pane
ID: esri_core_showProjectDockPane
Condition: esri_mapping_openProjectCondition

Name: Catalog View
ID: esri_core_showProjectView
Condition: esri_mapping_openProjectCondition

Name: Category
ID: esri_core_sortCategory

Name: Clear
ID: esri_core_sortClear

Name: Date
ID: esri_core_sortDate

Name: Key
ID: esri_core_sortKey

Name: Name
ID: esri_core_sortName

Name: Type
ID: esri_core_sortType

Name: Update
ID: esri_core_syncPortalItemButton

Name: Undo
ID: esri_core_undoButton

Name: Unlink
ID: esri_core_unlinkPortalItemButton

Name: Refresh
ID: esri_itemInfoRefreshButton

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Show Basemap
ID: esri_core_previewShowBasemap
Condition: esri_core_previewShowBasemapCondition

Name: More Detail
ID: esri_core_projectViewLayoutBrowseDetail
Condition: esri_core_resourcesPane

Name: Show Details Panel
ID: esri_core_projectViewLayoutCheckBoxOpen
Condition: esri_core_resourcesPane

Name: Search My Organization
ID: esri_core_projectViewOptionsSearchOrg
Condition: esri_core_resourcesPane

Name: Show Pop-ups
ID: esri_core_projectViewShowTooltips

```

<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: test
ID: esri_core_notificationControl

Name: Redo
ID: esri_core_redoHistory

Name: Not Signed In
ID: esri_core_signOnControl

Name: Undo
ID: esri_core_undoHistory

```

<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Add
ID: esri_core_addItemsDynamicMenu

Name: Import
ID: esri_core_importItemsDynamicMenu

Name: New
ID: esri_core_newItemsDynamicMenu

Name: Sort
ID: esri_core_sortColumns

Name: Reset Panes
ID: esri_dockPaneSetDynamicMenu

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name:  
ID: esri_emptyLabel1

```

<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcategory">insertCategory</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_browseDialogFilters

ID: esri_browsePlaces

ID: esri_core_dataTemplates

ID: esri_core_itemCategories

ID: esri_core_multiSelectRecognizer

ID: esri_core_projectContainers

ID: esri_core_projectViewProviders

ID: esri_customItems

ID: esri_customizedCommandsCategory

ID: esri_embeddableControls

ID: esri_itemInfoType

ID: esri_project_historyControls

ID: esri_sharingCategory

ID: esri_tasks_embeddableControls

```

<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Browse Places Online
ID: esri_browsePlaces_Online_Condition

ID: esri_core_ColorManagementEnabledCondition

ID: esri_core_noCustomize

Name: No panes active
ID: esri_core_noPanesCondition

ID: esri_core_previewActiveCondition

ID: esri_core_previewShowBasemapCondition

ID: esri_core_projectItem_resourcesOnlyPane

ID: esri_core_projectItem_resourcesPane

ID: esri_core_search_orgOnlyCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Contents
ID: esri_core_contentsDockPane

Name: Notifications
ID: esri_core_notificationDockPane

Name: Catalog
ID: esri_core_projectDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No galleries declared.</p>
<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Clipboard
ID: esri_core_clipboardGroup

Name: Create
ID: esri_core_create

Name: Windows
ID: esri_core_dockWindows

Name: Favorites
ID: esri_core_favoritesData

Name: Organize
ID: esri_core_organize

Name: Navigate
ID: esri_core_previewNavigateGroup

Name: Preview
ID: esri_core_previewPreviewGroup

Name: Project
ID: esri_core_projectData

Name: Options
ID: esri_core_projectViewOptionsGroup

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: General
ID: esri_core_ApplicationOptionsPropertyPage

Name: Language
ID: esri_core_LanguagePropertyPage

Name: Current Settings
ID: esri_core_ProjectOptionsPropertyPage

Name: Proofing
ID: esri_core_Proofing

Name: Customize the Ribbon
ID: esri_mapping_customizePropertyPage
Condition: esri_core_noCustomize

Name: Quick Access Toolbar
ID: esri_mapping_customizeQATPropertyPage
Condition: esri_core_noCustomize

Name: Share and Download
ID: esri_sharing_SharingPropertyPage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Folder General Item
ID: esri_BrowseDialog_FolderGeneral

Name: Browse Dialog Single Rename Item
ID: esri_BrowseDialog_SingleItem

Name: Display Type
ID: esri_core_projectViewDisplayType

Name: -
ID: esri_favoritesItemDefaultContextMenu

Name: -
ID: esri_projectDefaultContextMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Project Module
ID: esri_core_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="pane">pane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Catalog
ID: esri_core_resourcesPane

Name: Start Page
ID: esri_core_startPage

```

<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Options
ID: esri_core_optionsPropertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="splitbutton">splitButton</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_core_editPasteSplitButton

ID: esri_core_redoSplitButton

ID: esri_core_undoSplitButton

```

<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="subgroup">subgroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_core_editBtns

ID: esri_core_newItems

ID: esri_core_organizeItems1

ID: esri_core_organizeItems2

ID: esri_core_organizeItems3

```

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Catalog View
ID: esri_core_previewTabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Analysis
ID: esri_core_analysisTab
Condition: esri_core_projectItem_resourcesPane

Name: Catalog
ID: esri_core_homeTab
Condition: esri_core_resourcesPane

Name: Insert
ID: esri_core_insertTab
Condition: esri_core_projectItem_resourcesPane

Name: Preview
ID: esri_core_previewTab
Condition: esri_core_previewActiveCondition

Name: View
ID: esri_core_viewTab
Condition: esri_core_projectItem_resourcesPane

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [ADCore.daml](../blob/master/DAML/ADCore.daml.xml).
