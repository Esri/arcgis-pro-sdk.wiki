```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          6/23/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```


Click this link to view [ADGeoDatabase.daml](../blob/master/DAML/ADGeoDatabase.daml.xml).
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

Name: Add Global IDs
ID: esri_AddGlobalIDButton
Condition: esri_projectItem_canAddGlobalIDCondition

Name: Attribute Rules
ID: esri_AttributeRulesViewButton
Condition: esri_projectItem_openSubtypesCondition

Name: Scene Layer Package
ID: esri_catalog_CreateSceneLayerPackageButton

Name: Compact
ID: esri_CompactFileGdbButton
Condition: esri_projectItem_isValidCondition

Name: Compress
ID: esri_CompressFileGdbButton
Condition: esri_projectItem_isValidCondition

Name: Compress
ID: esri_CompressFileGdbItemButton
Condition: esri_projectItem_SelectedItemIsNotCompressedCondition

Name: Contingent Values
ID: esri_ContingentValueButton
Condition: esri_projectItem_openSubtypesCondition

Name: Properties
ID: esri_DatabasePropertiesButton
Condition: esri_projectItem_isValidAndOpenProjectCondition

Name: Delete
ID: esri_DeleteItem

Name: Disable Archiving
ID: esri_DisableArchivingButton
Condition: esri_projectItem_SelectedItemIsArchiveEnabledCondition

Name: Disable Attachments
ID: esri_DisableAttachementsButton
Condition: esri_projectItem_SelectedItemAttachmentsCondition

Name: Disable Editor Tracking
ID: esri_DisableEditorTrackingButton
Condition: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition

Name: Domains
ID: esri_DomainsViewButton
Condition: esri_projectItem_openDomainsCondition

Name: Delete
ID: esri_EGDBRemoveButton
Condition: esri_projectItem_DefaultGDBSelectedCondition

Name: Enable Archiving
ID: esri_EnableArchivingButton
Condition: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition

Name: Enable Attachments
ID: esri_EnableAttachmentsButton
Condition: esri_projectItem_SelectedItemAttachmentsCondition

Name: Enable Editor Tracking
ID: esri_EnableEditorTrackingButton
Condition: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition

Name: Add To New Projects
ID: esri_favoriteItemAddToNewProjectsButton
Condition: esri_mapping_openProjectCondition

Name: Add To Project
ID: esri_favoriteItemAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Add To New Projects
ID: esri_favoriteItemRemoveFromNewProjectButton
Condition: esri_mapping_openProjectCondition

Name: Fields
ID: esri_FieldsViewButton
Condition: esri_mapping_openProjectCondition

Name: Properties
ID: esri_FileGDBPropertiesButton
Condition: esri_projectItem_isValidAndOpenProjectCondition

Name: Add Folder Connection
ID: esri_folderConnectionAddButton
Condition: esri_mapping_openProjectCondition

Name: Create Folder Connection
ID: esri_folderConnectionAddExistingButton
Condition: esri_mapping_openProjectCondition

Name: Make Default
ID: esri_folderConnectionMakeDefaultButton
Condition: esri_projectItem_DefaultFolderSelectedCondition

Name: Remove
ID: esri_folderConnectionRemoveButton
Condition: esri_projectItem_DefaultFolderSelectedCondition

Name: Add Parcel Type
ID: esri_GDBAddParcelTypeButton
Condition: esri_license_HasStandardLicenseCondition

Name: Alter Diagram Template
ID: esri_GDBAlterDiagramTemplate

Name: Locator
ID: esri_GDBCreateAddressLocatorButton
Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

Name: Composite Locator
ID: esri_GDBCreateCompositeAddressLocatorButton
Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

Name: View
ID: esri_GDBCreateDatabaseViewButton
Condition: esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition

Name: Feature Class
ID: esri_GDBCreateFeatureClassButton

Name: Feature Dataset
ID: esri_GDBCreateFeatureDatasetButton
Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

Name: Mosaic Dataset
ID: esri_GDBCreateMosaicDatasetButton
Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition

Name: File Geodatabase
ID: esri_GDBCreateNewFileGeodatabaseButton

Name: GeoPackage
ID: esri_GDBCreateNewGeoPackageButton

Name: LAS Dataset
ID: esri_GDBCreateNewLasDatasetButton
Condition: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition

Name: Python Toolbox
ID: esri_GDBCreateNewPythonToolboxButton
Condition: esri_mapping_openProjectCondition

Name: Python Toolbox
ID: esri_GDBCreateNewPythonToolboxButtonInFolder

Name: Toolbox
ID: esri_GDBCreateNewToolboxButton
Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

Name: Toolbox
ID: esri_GDBCreateNewToolboxButtonInFolder
Condition: esri_projectItem_isValidCondition

Name: Parcel Fabric
ID: esri_GDBCreateParcelFabricButton
Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition

Name: Raster Dataset
ID: esri_GDBCreateRasterDatasetButton
Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

Name: Relationship Class
ID: esri_GDBCreateRelationshipClassButton
Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition

Name: Table
ID: esri_GDBCreateTableButton

Name: Topology
ID: esri_GDBCreateTopologyButton

Name: Connection Properties
ID: esri_GDBDatabaseConnectionPropertiesButton

Name: Delete Diagram Template
ID: esri_GDBDeleteDiagramTemplate

Name: Load Data
ID: esri_GDBFeatureClassAndTableLoadDataButton

Name: Feature Class(es) To CAD...
ID: esri_GDBFeatureClassesExportToCADButton
Condition: esri_projectItem_isValidCondition

Name: Feature Class(es) To Geodatabase...
ID: esri_GDBFeatureClassesExportToGeodatabaseButton
Condition: esri_projectItem_isValidCondition

Name: Feature Class(es) To Shapefile(s)...
ID: esri_GDBFeatureClassesExportToShapefileButton
Condition: esri_projectItem_isValidCondition

Name: Feature Class(es) To XML Workspace Document...
ID: esri_GDBFeatureClassesExportToXMLWorkspaceDocumentsButton

Name: Feature Class To Feature Class...
ID: esri_GDBFeatureClassExportToFeatureClassButton

Name: Feature Class To Shapefile...
ID: esri_GDBFeatureClassExportToShapefileButton

Name: Geodatabase Connection Properties
ID: esri_GDBGeoDatabaseConnectionPropertiesButton
Condition: esri_projectItem_geoDatabaseConnectionCondition

Name: Geodatabase To XML Workspace Document...
ID: esri_GDBGeodatabaseExportToXMLWorkspaceDocumentsButton
Condition: esri_projectItem_geoDatabaseCondition

Name: Feature Class
ID: esri_GDBImportFeatureClassButton

Name: Feature Class(es)
ID: esri_GDBImportFeatureClassesButton

Name: Table
ID: esri_GDBImportTableButton

Name: Table(s)
ID: esri_GDBImportTablesButton

Name: XML Workspace Document
ID: esri_GDBImportXMLWorkspaceDocumentsButton

Name: Make Default
ID: esri_GDBMakeDefaultButton
Condition: esri_projectItem_geoDatabaseMakeDefaultCondition

Name: Add Diagram Template
ID: esri_GDBNewDiagramTemplate

Name: Paste Special
ID: esri_GDBPasteSpecialToDatabase
Condition: esri_project_canPasteToDatabaseCondition

Name: Paste Special
ID: esri_GDBPasteSpecialToFeatureDataset
Condition: esri_project_canPasteToFeatureDatasetCondition

Name: Paste Special
ID: esri_GDBPasteSpecialToWorkspace
Condition: esri_project_canPasteToDatabaseCondition

Name: Paste
ID: esri_GDBPasteToDatabase

Name: Paste
ID: esri_GDBPasteToFeatureDataset

Name: Paste
ID: esri_GDBPasteToFolder

Name: Paste
ID: esri_GDBPasteToWorkspace

Name: Raster To XML Workspace Document...
ID: esri_GDBRasterDatasetExportToXMLWorkspaceDocumentsButton

Name: Remove
ID: esri_GDBRemoveButton
Condition: esri_projectItem_DefaultGDBIsNotSelectedCondition

Name: Shapefile(s) To CAD...
ID: esri_GDBShapeExportToCADButton
Condition: esri_projectItem_isValidCondition

Name: Shapefile
ID: esri_GDBShapeFileButton

Name: Table To dBASE...
ID: esri_GDBTableExportTodBASEButton

Name: Table To Ellipse Feature Class...
ID: esri_GDBTableExportToEllipseFeatureClassButton

Name: Table To Line Feature Class...
ID: esri_GDBTableExportToLineFeatureClassButton

Name: Table To Point Feature Class...
ID: esri_GDBTableExportToPointFeatureClassButton

Name: Table To Table...
ID: esri_GDBTableExportToTableButton

Name: Table To XML Workspace Document...
ID: esri_GDBTableExportToXMLWorkspaceDocumentsButton
Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB

Name: Table(s) To dBASE...
ID: esri_GDBTablesExportTodBASEButton
Condition: esri_projectItem_isValidCondition

Name: Table(s) To Geodatabase...
ID: esri_GDBTablesExportToGeodatabaseButton
Condition: esri_projectItem_isValidCondition

Name: Table(s) To Geodatabase...
ID: esri_GDBTablesExportToGeodatabaseButton
Condition: esri_projectItem_isValidCondition

Name: Add Folder
ID: esri_geodatabase_addFolderConnectionButton
Condition: esri_mapping_openProjectCondition

Name: Add Folder
ID: esri_geodatabase_addFolderConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Add Locator
ID: esri_geodatabase_addLocatorButton
Condition: esri_mapping_locateProvidersReadyToUseNoMap

Name: New Database Connection
ID: esri_geodatabase_databaseConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New Database Connection
ID: esri_geodatabase_databaseConnectionButton_contextMenu
Condition: esri_mapping_openProjectCondition

Name: New Database Connection
ID: esri_geodatabase_databaseConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Add Database
ID: esri_geodatabase_existingGeoDatabaseButton
Condition: esri_mapping_openProjectCondition

Name: Add Database
ID: esri_geodatabase_existingGeoDatabaseToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: New File Geodatabase
ID: esri_geodatabase_newGeoDatabaseButton
Condition: esri_mapping_openProjectCondition

Name: New File Geodatabase
ID: esri_geodatabase_newGeoDatabaseButton_contextMenu
Condition: esri_mapping_openProjectCondition

Name: New File Geodatabase
ID: esri_geodatabase_newGeoDatabaseToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Refresh Locators
ID: esri_geodatabase_refreshLocatorsButton
Condition: esri_mapping_locateProvidersReadyToUseNoMap

Name: Add To Project
ID: esri_geoprocessing_addPortalPackageToProject

Name: Open tool
ID: esri_geoprocessing_openSubTool

Name: Add To Project
ID: esri_itemInfoAddPackageToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Add To Project
ID: esri_itemInfoAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Add And Open
ID: esri_layoutItemPAGXImportOpenButton
Condition: esri_mapping_openProjectCondition

Name: Remove
ID: esri_locatorsConnectionRemoveButton
Condition: esri_mapping_openProjectCondition

Name: Add And Open
ID: esri_mapItemMAPXImportOpenButton
Condition: esri_mapping_openProjectCondition

Name: Import And Open
ID: esri_mapItemMxdImportOpenButton
Condition: esri_mapping_openProjectCondition

Name: Add Server
ID: esri_mapping_AddExistingServerConnectionButton
Condition: esri_mapping_openProjectCondition

Name: Add Server
ID: esri_mapping_AddExistingServerConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Add Statistical Data Collection
ID: esri_mapping_AddExistingStatisticalDataCollectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Add To Project
ID: esri_mapping_AddOnlineStyleButton

Name: New ArcGIS Server
ID: esri_mapping_AGSConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New ArcGIS Server
ID: esri_mapping_AGSConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Annotation Feature Class Properties
ID: esri_mapping_annotationFeatureClassProperties
Condition: esri_project_annotationFeatureClassSelectedCondition

Name: Locator Properties
ID: esri_mapping_compositeLocatorProperties

Name: Dimension Feature Class Properties
ID: esri_mapping_dimensionFeatureClassProperties
Condition: esri_project_dimensionFeatureClassSelectedCondition

Name: Locator Properties
ID: esri_mapping_LocatorEagleProperties

Name: Locator Properties
ID: esri_mapping_LocatorProperties

Name: Locator Properties
ID: esri_mapping_portalLocatorProperties
Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse

Name: Locator Properties
ID: esri_mapping_serverLocatorProperties
Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse

Name: New WCS Server
ID: esri_mapping_WCSConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New WCS Server
ID: esri_mapping_WCSConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: New WFS Server
ID: esri_mapping_WFSConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New WFS Server
ID: esri_mapping_WFSConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: New WMS Server
ID: esri_mapping_WMSConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New WMS Server
ID: esri_mapping_WMSConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: New WMTS Server
ID: esri_mapping_WMTSConnectionButton
Condition: esri_mapping_openProjectCondition

Name: New WMTS Server
ID: esri_mapping_WMTSConnectionToFavoritesButton
Condition: esri_mapping_openProjectCondition

Name: Add To Project
ID: esri_notebookAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Add And Open
ID: esri_packageItemUnpackOpenButton
Condition: esri_mapping_openProjectCondition

Name: Privileges...
ID: esri_PrivilegesButton
Condition: esri_mapping_openProjectCondition

Name: Add Parcel Type
ID: esri_projectAddParcelType
Condition: esri_mapping_openProjectState

Name: New ArcGIS Server Connection
ID: esri_projectItemAddAGSConnection
Condition: esri_mapping_openProjectCondition

Name: New ArcGIS Server Connection
ID: esri_projectItemAddAGSConnectionToFavorites
Condition: esri_mapping_openProjectCondition

Name: Add Cloud Storage Connection
ID: esri_projectItemAddExistingACSConnection
Condition: esri_mapping_openProjectCondition

Name: Add Server
ID: esri_projectItemAddExistingServerConnection
Condition: esri_mapping_openProjectCondition

Name: Add Server
ID: esri_projectItemAddExistingServerConnectionToFavorites
Condition: esri_mapping_openProjectCondition

Name: Add Statistical Data Collection
ID: esri_projectItemAddExistingStatisticalDataCollection
Condition: esri_mapping_openProjectCondition

Name: New Cloud Storage Connection
ID: esri_projectItemAddNewACSConnection
Condition: esri_mapping_openProjectCondition

Name: Add To Project
ID: esri_projectItemAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: New WCS Server Connection
ID: esri_projectItemAddWCSConnection
Condition: esri_mapping_openProjectCondition

Name: New WFS Server Connection
ID: esri_projectItemAddWFSConnection
Condition: esri_mapping_openProjectCondition

Name: New WMS Server Connection
ID: esri_projectItemAddWMSConnection
Condition: esri_mapping_openProjectCondition

Name: New WMTS Server Connection
ID: esri_projectItemAddWMTSConnection
Condition: esri_mapping_openProjectCondition

Name: New Statistical Data Collection
ID: esri_projectItemCreateStatisticalDataCollectionButton

Name: Edit Metadata
ID: esri_projectItemEditMetadata

Name: Properties
ID: esri_projectItemPropertiesButton
Condition: esri_mapping_openProjectCondition

Name: Remove
ID: esri_projectItemServerConnectionRemove
Condition: esri_mapping_openProjectCondition

Name: Remove
ID: esri_projectItemStatisticalDataCollectionRemove
Condition: esri_mapping_openProjectCondition

Name: View Metadata
ID: esri_projectItemViewMetadata

Name: Register As Versioned...
ID: esri_RegisterAsVersionedButton
Condition: esri_projectItem_SelectedItemIsNotVersionedCondition

Name: Register with Geodatabase
ID: esri_RegisterWithGdbButton
Condition: esri_projectItem_isNotRegisteredWithGDBCondition

Name: Remove
ID: esri_removeFavoriteButton
Condition: esri_mapping_openProjectCondition

Name: Add And Open
ID: esri_reportItemRPTXImportOpenButton
Condition: esri_mapping_openProjectCondition

Name: Properties
ID: esri_SqlitePropertiesButton
Condition: esri_projectItem_DefaultGDBSelectedCondition

Name: Subtypes
ID: esri_SubtypesViewButton
Condition: esri_projectItem_openSubtypesCondition

Name: Add And Open
ID: esri_taskItemTaskImportOpenButton
Condition: esri_mapping_openProjectCondition

Name: Uncompress
ID: esri_UncompressFileGdbButton
Condition: esri_projectItem_isValidCondition

Name: Uncompress
ID: esri_UncompressFileGdbItemButton
Condition: esri_projectItem_SelectedItemIsCompressedCondition

Name: Unregister As Versioned
ID: esri_UnregisterAsVersionedButton
Condition: esri_projectItem_SelectedItemIsVersionedCondition

Name: Versions
ID: esri_VersionsViewButton
Condition: esri_projectItem_openVersionsCondition

Name: Add And Open
ID: esri_webMapItemAddToProjectButton
Condition: esri_mapping_openProjectCondition

Name: Domains
ID: esri_WorkspaceDomainsViewButton
Condition: esri_projectItem_openWorkspaceDomainsCondition

```

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Add or Remove New Projects
ID: esri_favoritesGeodatabasePropertyMenu

Name: Add or Remove New Projects
ID: esri_favoritesItemPersistDynamicMenu

Name: Delete
ID: esri_projectItemDeleteDynamicMenu

Name: Locators Menu
ID: esri_projectItemLocatorsMenu

Name: Attribute Rules View
ID: esri_projectItemOpenDesignViewAttributeRulesMenu

Name: Contingent Values View
ID: esri_projectItemOpenDesignViewContingentValueMenu

Name: Domains View
ID: esri_projectItemOpenDesignViewDomainsMenu

Name: Fields View
ID: esri_projectItemOpenDesignViewFieldsMenu

Name: Design Views
ID: esri_projectItemOpenDesignViewMenu

Name: Subtypes View
ID: esri_projectItemOpenDesignViewSubtypesMenu

```

<h3><a id="editbox">editBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No editBox declared.</p>
<h3><a id="labelcontrol">labelControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No labelControl declared.</p>
<h3><a id="spinner">spinner</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No spinner declared.</p>
<h3><a id="tool">tool</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No tool declared.</p>
<h2><a id="categories">categories</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No categories declared.</p>
<h2><a id="conditions">conditions</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertcondition">insertCondition</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_Databases

ID: esri_favoriteItem_isAddedToNewProjectsCondition

ID: esri_Folders

ID: esri_geodatabase_dummyConditionWhichIsAlwaysFalse

Name: License level is standard or higher and the item is not a non-GDB
ID: esri_license_HasStandardLicenseAndNotNonGDBItemCondition

Name: License level is standard or higher
ID: esri_license_HasStandardLicenseCondition

ID: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition

ID: esri_project_canPasteFileGDBCondition

ID: esri_project_canPasteToDatabaseCondition

ID: esri_project_canPasteToFeatureDatasetCondition

ID: esri_project_canPasteToFolderCondition

ID: esri_project_databaseConnectionCondition

ID: esri_project_featureClassSelectedCondition

ID: esri_project_mapSelectedCondition

ID: esri_project_rasterSelectedCondition

Name: Coming soon
ID: esri_project_setButtonCondition

ID: esri_projectItem_canAddGlobalIDCondition

ID: esri_projectItem_DefaultFolderSelectedCondition

ID: esri_projectItem_DefaultGDBIsNotSelectedCondition

ID: esri_projectItem_DefaultGDBSelectedCondition

ID: esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition

ID: esri_projectItem_EnterpriseGeodatabaseCondition

ID: esri_projectItem_gdbMosaicDatasetCondition

ID: esri_projectItem_geoDatabaseCondition

ID: esri_projectItem_geoDatabaseConnectionCondition

ID: esri_projectItem_geoDatabaseMakeDefaultCondition

Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase
ID: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition

Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase
ID: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition

ID: esri_projectItem_isNotRegisteredWithGDBCondition

ID: esri_projectItem_isValidAndOpenProjectCondition

Name: Project item is valid
ID: esri_projectItem_isValidCondition

ID: esri_projectItem_managedMosaicDatasetCondition

ID: esri_projectItem_mosaicDatasetHasColorBalancingCondition

ID: esri_projectItem_mosaicDatasetHasLogCondition

ID: esri_projectItem_mosaicDatasetHasSeamLineCondition

ID: esri_projectItem_mosaicDatasetHasStereoModelCondition

ID: esri_projectItem_openDomainsCondition

ID: esri_projectItem_openSubtypesCondition

ID: esri_projectItem_openVersionsCondition

ID: esri_projectItem_openWorkspaceDomainsCondition

ID: esri_projectItem_SelectedItemIsArchiveEnabledCondition

ID: esri_projectItem_SelectedItemIsCompressedCondition

ID: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition

ID: esri_projectItem_SelectedItemIsLasDatasetCondition

ID: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition

ID: esri_projectItem_SelectedItemIsNotCompressedCondition

ID: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition

ID: esri_projectItem_SelectedItemIsNotVersionedCondition

ID: esri_projectItem_SelectedItemIsNotVersionedOrArchivedCondition

ID: esri_projectItem_SelectedItemIsVersionedCondition

```

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="dockpane">dockPane</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Create Feature Class
ID: esri_geodatabase_createFeatureClassDockPane

Name: Create Table
ID: esri_geodatabase_createTableDockPane

```

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="gallery">gallery</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Gallery
ID: esri_layerTemplateGallery
Condition: esri_mapping_mapPane

```

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="group">group</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Create
ID: esri_core_Folders_Group

Name: Project
ID: esri_core_Folders_Project

Name: Create
ID: esri_database_Create_Group

Name: Project
ID: esri_database_New

Name: Layer Templates
ID: esri_project_layerTemplate

```

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="page">page</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: General
ID: esri_catalog_agsConnection_general_propertyPage

Name: General
ID: esri_catalog_databasePropertiesPropertyPage

Name: Indexes
ID: esri_catalog_featureClassIndexPropertyPage

Name: Indexes
ID: esri_catalog_featureClassIndexPropertyPage

Name: Relationships
ID: esri_catalog_featureClassRelationshipsPropertyPage

Name: Source
ID: esri_catalog_featureClassSourcePropertyPage

Name: Source
ID: esri_catalog_featureClassSourcePropertyPage

Name: General
ID: esri_catalog_featureDatasetGeneralPropertyPage

Name: Coordinate System
ID: esri_catalog_lasDatasetCoordinateSystemPropertyPage

Name: General
ID: esri_catalog_lasDatasetGeneralPropertyPage

Name: Statistics
ID: esri_catalog_lasDatasetStatisticsPropertyPage

Name: Surface Constraints
ID: esri_catalog_lasDatasetSurfaceConstraintsPropertyPage
Condition: esri_projectItem_SelectedItemIsLasDatasetCondition

Name: LAS Files
ID: esri_catalog_lasFilesPropertyPage

Name: General
ID: esri_catalog_networkDatasetGeneralPropertyPage

Name: Source Settings
ID: esri_catalog_networkDatasetSourceSettingsPropertyPage

Name: Traffic
ID: esri_catalog_networkDatasetTrafficSettingsPropertyPage

Name: Travel Attributes
ID: esri_catalog_networkDatasetTravelAttributesPropertyPage

Name: Diagram Properties
ID: esri_catalog_networkDiagramPropertiesPropertyPage

Name: General
ID: esri_catalog_ogcConnection_general_propertyPage

Name: General
ID: esri_catalog_parcelDatasetGeneralPropertyPage

Name: Feature Class
ID: esri_catalog_parcelFeatureClassesPropertyPage

Name: Parcel Rules
ID: esri_catalog_parcelRulesPropertyPage

Name: General
ID: esri_catalog_relationshipClassGeneralPropertyPage

Name: Rules
ID: esri_catalog_relationshipClassRulesPropertyPage

Name: Indexes
ID: esri_catalog_tableIndexPropertyPage

Name: Relationships
ID: esri_catalog_tableRelationshipsPropertyPage

Name: Source
ID: esri_catalog_tableSourcePropertyPage

Name: Errors
ID: esri_catalog_topologyErrorsPropertyPage

Name: Feature Class
ID: esri_catalog_topologyFeatureClassesPropertyPage

Name: General
ID: esri_catalog_topologyGeneralPropertyPage

Name: Rules
ID: esri_catalog_topologyRulesPropertyPage

Name: Network Properties
ID: esri_catalog_utilityNetworkPropertyPage

```

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="menu">menu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: ArcGIS Server Connection File
ID: agsServerConnectionFileTypeMenu

Name: Cloud Storage Folder
ID: arcgisCloudStorageFolderMenu

Name: BIMFile
ID: bimFileDatasetItemTypeMenu

Name: BIMFile
ID: bimFileFeatureClassItemTypeMenu

Name: BIMFile
ID: bimFileWorkspaceItemTypeMenu

Name: Cad Dataset
ID: cadDatasetItemMenu

Name: Cad
ID: cadfileItemMenu

Name: Project Cloud Storage Connections Container
ID: CloudStorageConnectionContainerMenu

Name: Cloud Storage Connection File
ID: CloudStorageConnectionFileTypeMenu

Name: Cloud Storage Connection
ID: CloudStorageConnectionItemMenu

Name: Deep learning Package
ID: deepLearningPackageMenu

Name: Geodatabase Feature Class
ID: egdbAnnotationItemFeatureClassTypeMenu

Name: Geodatabase Feature Class
ID: egdbDimensionItemFeatureClassTypeMenu

Name: Export
ID: EGDBGeneralItemFeatureClassTypeExportItemMenu

Name: Geodatabase Feature Class
ID: egdbGeneralItemFeatureClassTypeMenu

Name: Geodatabase Utility Network Dataset
ID: egdbItemFacilityNetworkTypeMenu

Name: Geodatabase Feature Class
ID: egdbItemFeatureClassTypeMenu

Name: Geodatabase Feature Dataset
ID: egdbItemFeatureDatasetTypeMenu

Name: Geodatabase Network Dataset
ID: egdbItemNetworkDatasetTypeMenu

Name: Geodatabase Relationship
ID: egdbItemRelationshipTypeMenu

Name: Geodatabase Table
ID: egdbItemTableTypeMenu

Name: Enterprise Geodatabase Connection
ID: EGDBProjectItemMenu

Name: Export
ID: EGDBProjectItemMenuExportMenu

Name: Export
ID: EGDBRasterDatasetExportItemMenu

Name: Geodatabase Feature Class
ID: egdbTerrainItemFeatureClassTypeMenu

Name: Portal Item Collection
ID: esri_browsePlaces_Online_Menu

Name: Default
ID: esri_core_portalFolderMenu

Name: Default
ID: esri_core_projectItemTypeMenu

Name: Item
ID: esri_geodatabase_DeleteContextMenu

Name: Connections
ID: esri_geodatabase_insertMenu

Name: Item
ID: esri_geodatabase_ProjectMultiselectContextMenu

Name: Portal Tool
ID: esri_geoprocessing_subToolMenu

Name: Add Item
ID: esri_insertToFavoritesMenu

Name: Excel Sheet
ID: excelItemTableTypeMenu

Name: Feature Service Item
ID: featureServiceItemMenu

Name: Geodatabase Feature Class
ID: fgdbAnnotationItemFeatureClassTypeMenu

Name: Geodatabase Feature Class
ID: fgdbDimensionItemFeatureClassTypeMenu

Name: Geodatabase Utility Network Dataset
ID: fgdbItemFacilityNetworkTypeMenu

Name: Geodatabase Feature Class
ID: fgdbItemFeatureClassTypeMenu

Name: Geodatabase Feature Dataset
ID: fgdbItemFeatureDatasetTypeMenu

Name: Geodatabase Network Dataset
ID: fgdbItemNetworkDatasetTypeMenu

Name: Geodatabase Relationship Class
ID: fgdbItemRelationshipClassTypeMenu

Name: Geodatabase Table
ID: fgdbItemTableTypeMenu

Name: Geodatabase Feature Class
ID: fgdbTerrainItemFeatureClassTypeMenu

Name: Export
ID: FileGDBAndEGDBFeatureClassExportItemMenu

Name: Export
ID: FileGDBAndEGDBFeatureDatasetExportItemMenu

Name: Export
ID: FileGDBAndEGDBItemTableTypeExportItemMenu

Name: Export
ID: FileGDBFromFolderConnectionOrEGDBExportItemMenu

Name: Project Folders Container
ID: folderConnectionContainerMenu

Name: Folder Connection
ID: folderConnectionItemMenu

Name: Folder Connection
ID: folderConnectionItemMenu_BrowseDialog_Gallery

Name: Folder Connection
ID: folderConnectionItemMenu_BrowseDialog_List

Name: New
ID: FolderConnectionProjectNewItemMenu

Name: New
ID: FolderConnectionProjectNewItemMenu2

Name: Folder General Item
ID: folderGeneralItemMenu

Name: Project Databases Container
ID: GDBContainerMenu

Name: Import
ID: GDBFeatureDatasetImportItemMenu

Name: New
ID: GDBFeatureDatasetNewItemMenu

Name: Design
ID: gdbItemDesignDiagramDatasetMenu

Name: Design
ID: gdbItemDesignViewMenu

Name: Geodatabase Diagram Dataset
ID: gdbItemDiagramDatasetTypeMenu

Name: Excel
ID: gdbItemExcelTypeMenu

Name: File Geodatabase
ID: gdbItemFgdbTypeMenu

Name: Mosaic Dataset
ID: gdbItemMosaicDatasetTypeMenu

Name: Geodatabase Network Diagram
ID: gdbItemNetworkDiagramTypeMenu

Name: Geodatabase Network Dataset
ID: gdbItemNetworkGeneralTypeMenu

Name: GDB Parcel Fabric
ID: gdbItemParcelDatasetItemMenu

Name: GDB Parcel Fabric
ID: gdbItemParcelFabricItemMenu

Name: GDB Raster
ID: gdbItemRasterItemMenu

Name: Enterprise Geodatabase Connection File
ID: gdbItemSdeConnectionFileTypeMenu

Name: SQLite Database
ID: gdbItemSqliteTypeMenu

Name: Geodatabase Table
ID: gdbItemTopologyTypeMenu

Name: File Geodatabase Connection
ID: GDBProjectItemMenu

Name: New
ID: GDBProjectNewItemMenu

Name: Import
ID: GDBWorkspaceImportItemMenu

Name: Export
ID: GeneralItemTableTypeExportItemMenu

Name: Google Earth File
ID: googleEarthItemMenu

Name: Image Service
ID: imageServiceItemMenu

Name: Image Service Item
ID: imageServiceSubItemMenu

Name: Generic Item
ID: itemInfoGenericMenu

Name: LAS Dataset
ID: lasDatasetItemMenu

Name: Layer
ID: layerItemMenu

Name: Package
ID: layerPackageItemMenu

Name: Locator File Item
ID: locatorItemMenu

Name: Locator Package Item
ID: locatorPackageItemMenu

Name: Composite Locator Item
ID: LocatorsConnectionCompositeItemMenu

Name: Locators Container
ID: locatorsConnectionContainerMenu

Name: Eagle Locator Item
ID: LocatorsConnectionEagleItemMenu

Name: Locator Item
ID: LocatorsConnectionItemMenu

Name: Portal Locator Item
ID: LocatorsConnectionPortalItemLocatorMenu

Name: Locator Item
ID: LocatorsConnectionPortalItemMenu

Name: Locator Item
ID: LocatorsConnectionServerItemMenu

Name: Locator Item
ID: LocatorsConnectionXYItemMenu

Name: Manage
ID: manageFGDBItemMenu

Name: Manage
ID: manageFGDBMenu

Name: Manage
ID: ManageGDBItemMenu

Name: ArcGIS for Desktop Documents
ID: mapItemMxdTypeMenu

Name: Package
ID: mapPackageItemMenu

Name: ArcGIS Pro Map File
ID: mapxItemMAPXTypeMenu

Name: Geodatabase Feature Class
ID: mgdbItemFeatureClassTypeMenu

Name: Geodatabase Feature Dataset
ID: mgdbItemFeatureDatasetTypeMenu

Name: Mobile Geodatabase Relationship Class
ID: mgdbItemRelationshipClassTypeMenu

Name: Mobile Geodatabase Connection
ID: MGDBProjectItemMenu

Name: Notebook
ID: notebookItemMenu

Name: Generic
ID: onlineGenericItemMenu

Name: Package
ID: onlineGeoprocessingPackageItemMenu

Name: Online Item
ID: onlineItemMenu

Name: Package
ID: onlineMapPackageItemMenu

Name: ArcGIS Pro Map
ID: onlineMapXItemMenu

Name: ArcGIS Pro Layout
ID: onlinePageXItemMenu

Name: Style
ID: onlineStyleItemMenu

Name: Online SubLayer Item
ID: onlineSubLayerItemMenu

Name: ArcGIS Task File
ID: onlineTaskItemMenu

Name: ArcGIS Pro Layout File
ID: pagxItemPAGXTypeMenu

Name: Deep Learning Package
ID: portalDLPKPackageItemMenu

Name: Raster Function Template
ID: portalRFTItemMenu

Name: Raster
ID: rasterItemMenu

Name: Raster Product
ID: rasterProductItemMenu

Name: ArcGIS Pro Report File
ID: rptxItemRPTXTypeMenu

Name: Project Servers Container
ID: ServerConnectionContainerMenu

Name: Server Connection
ID: ServerConnectionItemMenu

Name: Service Content
ID: serviceContentItemMenu

Name: Service
ID: serviceItemMenu

Name: Shapefile
ID: shapefileItemMenu

Name: Export
ID: ShapefileItemMenuExportItemMenu

Name: Shapefile Network Dataset
ID: shapefileItemNetworkDatasetTypeMenu

Name: Geodatabase Feature Class
ID: sqliteItemFeatureClassTypeMenu

Name: Geodatabase Table
ID: sqliteItemTableTypeMenu

Name: SQLite Database Connection
ID: SqliteProjectItemMenu

Name: New
ID: SQLiteProjectNewItemMenu

Name: Project Statistica Data Collections Container
ID: StatisticalDataCollectionContainerMenu

Name: Statistical Data Collection
ID: StatisticalDataCollectionItemMenu

Name: Table
ID: tableItemMenu

Name: TIN Dataset
ID: tinItemMenu

Name: Video File
ID: videoFileItemMenu

Name: WCS Server Connection File
ID: wcsServerConnectionFileTypeMenu

Name: Web Map
ID: webMapProjectItemMenu

Name: WFS Server Connection File
ID: wfsServerConnectionFileTypeMenu

Name: WMS Server Connection File
ID: wmsServerConnectionFileTypeMenu

Name: WMTS Server Connection File
ID: wmtsServerConnectionFileTypeMenu

```

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertmodule">insertModule</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: DatabaseModule
ID: esri_database_module

Name: GeoDatabaseModule
ID: esri_geodatabase_module

Name: PropertyPageModule
ID: esri_propertyPage_module

Name: CreateTopologyWizardModule
ID: esri_topology_wizard_module

```

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Properties
ID: esri_catalog_agsConnectionPropertySheet

Name: Database Properties
ID: esri_catalog_databasePropertySheet

Name: Properties
ID: esri_catalog_featureClassPropertySheet

Name: Properties
ID: esri_catalog_featureDatasetPropertySheet

Name: Properties
ID: esri_catalog_lasDatasetPropertySheet

Name: Properties
ID: esri_catalog_networkDatasetPropertySheet

Name: Properties
ID: esri_catalog_networkDiagramPropertySheet

Name: Properties
ID: esri_catalog_ogcConnectionPropertySheet

Name: Properties
ID: esri_catalog_parcelDatasetPropertySheet

Name: Properties
ID: esri_catalog_relationshipClassPropertySheet

Name: Properties
ID: esri_catalog_shapeFilePropertySheet

Name: Properties
ID: esri_catalog_tablePropertySheet

Name: Properties
ID: esri_catalog_topologyPropertySheet

Name: Properties
ID: esri_catalog_utilityNetworkPropertySheet

```

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="subgroup">subgroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

ID: esri_database_NewSubgroup

ID: esri_database_subgroup1

ID: esri_database_subgroup3

ID: esri_database_subgroup4

ID: esri_folder_createSubgroup1

ID: esri_folder_createSubgroup2

```

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tabgroup">tabGroup</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Manage
ID: esri_Databases_TabGroup

Name: Manage
ID: esri_Folders_TabGroup

```

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<h3><a id="tab">tab</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

```xml

Name: Folders
ID: esri_Catalog_Folders_Tab
Condition: esri_Folders

Name: Databases
ID: esri_Catalog_GDB_Tab
Condition: esri_Databases

```

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>


Click this link to view [ADGeoDatabase.daml](../blob/master/DAML/ADGeoDatabase.daml.xml).
