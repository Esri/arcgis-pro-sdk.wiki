```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/24/2020
ArcGIS Pro:    2.5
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
<td></td>
<td>Name: Add Global IDs<br/>ID: esri_AddGlobalIDButton<br/>Condition: esri_projectItem_canAddGlobalIDCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Attribute Rules<br/>ID: esri_AttributeRulesViewButton<br/>Condition: esri_projectItem_openSubtypesCondition</td>
</tr>

<tr>
<td><span title="esri_catalog_CreateSceneLayerPackageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SceneLayerPackage32.png"></span></td>
<td>Name: Scene Layer Package<br/>ID: esri_catalog_CreateSceneLayerPackageButton</td>
</tr>

<tr>
<td></td>
<td>Name: Compact<br/>ID: esri_CompactFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Compress<br/>ID: esri_CompressFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Compress<br/>ID: esri_CompressFileGdbItemButton<br/>Condition: esri_projectItem_SelectedItemIsNotCompressedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Contingent Values<br/>ID: esri_ContingentValueButton<br/>Condition: esri_projectItem_openSubtypesCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Create Replica<br/>ID: esri_CreateReplicaButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td>
</tr>

<tr>
<td></td>
<td>Name: SAModels<br/>ID: esri_CreateSAModelButton<br/>Condition: esri_samodels_isValidCondition</td>
</tr>

<tr>
<td><span title="esri_DatabasePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Name: Properties<br/>ID: esri_DatabasePropertiesButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td>
</tr>

<tr>
<td><span title="esri_DeleteItem"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Name: Delete<br/>ID: esri_DeleteItem</td>
</tr>

<tr>
<td></td>
<td>Name: Disable Archiving<br/>ID: esri_DisableArchivingButton<br/>Condition: esri_projectItem_SelectedItemIsArchiveEnabledCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Disable Attachments<br/>ID: esri_DisableAttachementsButton<br/>Condition: esri_projectItem_SelectedItemAttachmentsCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Disable Editor Tracking<br/>ID: esri_DisableEditorTrackingButton<br/>Condition: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</td>
</tr>

<tr>
<td><span title="esri_DomainsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td>
<td>Name: Domains<br/>ID: esri_DomainsViewButton<br/>Condition: esri_projectItem_openDomainsCondition</td>
</tr>

<tr>
<td><span title="esri_EGDBRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Name: Delete<br/>ID: esri_EGDBRemoveButton<br/>Condition: esri_projectItem_DefaultGDBSelectedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Enable Archiving<br/>ID: esri_EnableArchivingButton<br/>Condition: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Enable Attachments<br/>ID: esri_EnableAttachmentsButton<br/>Condition: esri_projectItem_SelectedItemAttachmentsCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Enable Editor Tracking<br/>ID: esri_EnableEditorTrackingButton<br/>Condition: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add To New Projects<br/>ID: esri_favoriteItemAddToNewProjectsButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_favoriteItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add To Project<br/>ID: esri_favoriteItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add To New Projects<br/>ID: esri_favoriteItemRemoveFromNewProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_FieldsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td>
<td>Name: Fields<br/>ID: esri_FieldsViewButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_FileGDBPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Name: Properties<br/>ID: esri_FileGDBPropertiesButton<br/>Condition: esri_projectItem_isValidAndOpenProjectCondition</td>
</tr>

<tr>
<td><span title="esri_folderConnectionAddButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td>
<td>Name: Add Folder Connection<br/>ID: esri_folderConnectionAddButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_folderConnectionAddExistingButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td>
<td>Name: Create Folder Connection<br/>ID: esri_folderConnectionAddExistingButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_folderConnectionMakeDefaultButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_32.png"></span></td>
<td>Name: Make Default<br/>ID: esri_folderConnectionMakeDefaultButton<br/>Condition: esri_projectItem_DefaultFolderSelectedCondition</td>
</tr>

<tr>
<td><span title="esri_folderConnectionRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Name: Remove<br/>ID: esri_folderConnectionRemoveButton<br/>Condition: esri_projectItem_DefaultFolderSelectedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add Notebook<br/>ID: esri_GDBAddExistingPythonNotebookButton</td>
</tr>

<tr>
<td><span title="esri_GDBAddParcelTypeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add Parcel Type<br/>ID: esri_GDBAddParcelTypeButton<br/>Condition: esri_license_HasStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBAlterDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Name: Alter Diagram Template<br/>ID: esri_GDBAlterDiagramTemplate</td>
</tr>

<tr>
<td><span title="esri_GDBCreateAddressLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Name: Locator<br/>ID: esri_GDBCreateAddressLocatorButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateCompositeAddressLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Name: Composite Locator<br/>ID: esri_GDBCreateCompositeAddressLocatorButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateDatabaseViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassEmpty16.png"></span></td>
<td>Name: View<br/>ID: esri_GDBCreateDatabaseViewButton<br/>Condition: esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateFeatureClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassPolygon16.png"></span></td>
<td>Name: Feature Class<br/>ID: esri_GDBCreateFeatureClassButton</td>
</tr>

<tr>
<td><span title="esri_GDBCreateFeatureDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureDataset16.png"></span></td>
<td>Name: Feature Dataset<br/>ID: esri_GDBCreateFeatureDatasetButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateMosaicDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseMosaicDataset16.png"></span></td>
<td>Name: Mosaic Dataset<br/>ID: esri_GDBCreateMosaicDatasetButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewFileGeodatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>Name: File Geodatabase<br/>ID: esri_GDBCreateNewFileGeodatabaseButton</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewGeoPackageButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>Name: GeoPackage<br/>ID: esri_GDBCreateNewGeoPackageButton</td>
</tr>

<tr>
<td></td>
<td>Name: LAS Dataset<br/>ID: esri_GDBCreateNewLasDatasetButton<br/>Condition: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition</td>
</tr>

<tr>
<td></td>
<td>Name: New Notebook<br/>ID: esri_GDBCreateNewPythonNotebookButton</td>
</tr>

<tr>
<td></td>
<td>Name: Notebook<br/>ID: esri_GDBCreateNewPythonNotebookButtonInFolder</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewPythonToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td>
<td>Name: Python Toolbox<br/>ID: esri_GDBCreateNewPythonToolboxButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewPythonToolboxButtonInFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td>
<td>Name: Python Toolbox<br/>ID: esri_GDBCreateNewPythonToolboxButtonInFolder</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewToolboxButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>Name: Toolbox<br/>ID: esri_GDBCreateNewToolboxButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateNewToolboxButtonInFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>Name: Toolbox<br/>ID: esri_GDBCreateNewToolboxButtonInFolder<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateParcelFabricButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Parcel Fabric<br/>ID: esri_GDBCreateParcelFabricButton<br/>Condition: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateRasterDatasetButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRasterGrid16.png"></span></td>
<td>Name: Raster Dataset<br/>ID: esri_GDBCreateRasterDatasetButton<br/>Condition: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateRelationshipClassButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationship16.png"></span></td>
<td>Name: Relationship Class<br/>ID: esri_GDBCreateRelationshipClassButton<br/>Condition: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td>
</tr>

<tr>
<td><span title="esri_GDBCreateTableButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTable16.png"></span></td>
<td>Name: Table<br/>ID: esri_GDBCreateTableButton</td>
</tr>

<tr>
<td><span title="esri_GDBCreateTopologyButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTopology16.png"></span></td>
<td>Name: Topology<br/>ID: esri_GDBCreateTopologyButton</td>
</tr>

<tr>
<td><span title="esri_GDBDatabaseConnectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Name: Connection Properties<br/>ID: esri_GDBDatabaseConnectionPropertiesButton</td>
</tr>

<tr>
<td><span title="esri_GDBDeleteDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Name: Delete Diagram Template<br/>ID: esri_GDBDeleteDiagramTemplate</td>
</tr>

<tr>
<td></td>
<td>Name: Disable Parcel Topology<br/>ID: esri_GDBDisableParcelTopologyButton<br/>Condition: esri_projectItem_SelectedItemIsParcelTopologyEnabledCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Enable Parcel Topology<br/>ID: esri_GDBEnableParcelTopologyButton<br/>Condition: esri_projectItem_SelectedItemIsParcelTopologyDisabledCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Load Data<br/>ID: esri_GDBFeatureClassAndTableLoadDataButton</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class(es) To CAD...<br/>ID: esri_GDBFeatureClassesExportToCADButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class(es) To Geodatabase...<br/>ID: esri_GDBFeatureClassesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class(es) To Shapefile(s)...<br/>ID: esri_GDBFeatureClassesExportToShapefileButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class(es) To XML Workspace Document...<br/>ID: esri_GDBFeatureClassesExportToXMLWorkspaceDocumentsButton</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class To Feature Class...<br/>ID: esri_GDBFeatureClassExportToFeatureClassButton</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class To Shapefile...<br/>ID: esri_GDBFeatureClassExportToShapefileButton</td>
</tr>

<tr>
<td><span title="esri_GDBGeoDatabaseConnectionPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseProperties16.png"></span></td>
<td>Name: Geodatabase Connection Properties<br/>ID: esri_GDBGeoDatabaseConnectionPropertiesButton<br/>Condition: esri_projectItem_geoDatabaseConnectionCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase To XML Workspace Document...<br/>ID: esri_GDBGeodatabaseExportToXMLWorkspaceDocumentsButton<br/>Condition: esri_projectItem_geoDatabaseCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class<br/>ID: esri_GDBImportFeatureClassButton</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Class(es)<br/>ID: esri_GDBImportFeatureClassesButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table<br/>ID: esri_GDBImportTableButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table(s)<br/>ID: esri_GDBImportTablesButton</td>
</tr>

<tr>
<td></td>
<td>Name: XML Workspace Document<br/>ID: esri_GDBImportXMLWorkspaceDocumentsButton</td>
</tr>

<tr>
<td><span title="esri_GDBMakeDefaultButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_32.png"></span></td>
<td>Name: Make Default<br/>ID: esri_GDBMakeDefaultButton<br/>Condition: esri_projectItem_geoDatabaseMakeDefaultCondition</td>
</tr>

<tr>
<td><span title="esri_GDBNewDiagramTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add Diagram Template<br/>ID: esri_GDBNewDiagramTemplate</td>
</tr>

<tr>
<td><span title="esri_GDBPasteSpecialToDatabase"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToDatabase<br/>Condition: esri_project_canPasteToDatabaseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBPasteSpecialToFeatureDataset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToFeatureDataset<br/>Condition: esri_project_canPasteToFeatureDatasetCondition</td>
</tr>

<tr>
<td><span title="esri_GDBPasteSpecialToWorkspace"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste Special<br/>ID: esri_GDBPasteSpecialToWorkspace<br/>Condition: esri_project_canPasteToDatabaseCondition</td>
</tr>

<tr>
<td><span title="esri_GDBPasteToDatabase"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste<br/>ID: esri_GDBPasteToDatabase</td>
</tr>

<tr>
<td><span title="esri_GDBPasteToFeatureDataset"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste<br/>ID: esri_GDBPasteToFeatureDataset</td>
</tr>

<tr>
<td><span title="esri_GDBPasteToFolder"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste<br/>ID: esri_GDBPasteToFolder</td>
</tr>

<tr>
<td><span title="esri_GDBPasteToWorkspace"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Name: Paste<br/>ID: esri_GDBPasteToWorkspace</td>
</tr>

<tr>
<td></td>
<td>Name: Raster To XML Workspace Document...<br/>ID: esri_GDBRasterDatasetExportToXMLWorkspaceDocumentsButton</td>
</tr>

<tr>
<td><span title="esri_GDBRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Name: Remove<br/>ID: esri_GDBRemoveButton<br/>Condition: esri_projectItem_DefaultGDBIsNotSelectedCondition</td>
</tr>

<tr>
<td><span title="esri_GDBRemoveParcelTypeButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Name: Remove Parcel Type<br/>ID: esri_GDBRemoveParcelTypeButton<br/>Condition: esri_license_HasStandardLicenseCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Shapefile(s) To CAD...<br/>ID: esri_GDBShapeExportToCADButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td><span title="esri_GDBShapeFileButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ShapefileEmpty32.png"></span></td>
<td>Name: Shapefile<br/>ID: esri_GDBShapeFileButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To dBASE...<br/>ID: esri_GDBTableExportTodBASEButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To Ellipse Feature Class...<br/>ID: esri_GDBTableExportToEllipseFeatureClassButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To Line Feature Class...<br/>ID: esri_GDBTableExportToLineFeatureClassButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To Point Feature Class...<br/>ID: esri_GDBTableExportToPointFeatureClassButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To Table...<br/>ID: esri_GDBTableExportToTableButton</td>
</tr>

<tr>
<td></td>
<td>Name: Table To XML Workspace Document...<br/>ID: esri_GDBTableExportToXMLWorkspaceDocumentsButton<br/>Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB</td>
</tr>

<tr>
<td></td>
<td>Name: Table(s) To dBASE...<br/>ID: esri_GDBTablesExportTodBASEButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Table(s) To Geodatabase...<br/>ID: esri_GDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Table(s) To Geodatabase...<br/>ID: esri_GDBTablesExportToGeodatabaseButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_addFolderConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td>
<td>Name: Add Folder<br/>ID: esri_geodatabase_addFolderConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_addFolderConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAddFavorites32.png"></span></td>
<td>Name: Add Folder<br/>ID: esri_geodatabase_addFolderConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_addLocatorButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocatorAdd32.png"></span></td>
<td>Name: Add Locator<br/>ID: esri_geodatabase_addLocatorButton<br/>Condition: esri_mapping_locateProvidersReadyToUseNoMap</td>
</tr>

<tr>
<td><span title="esri_geodatabase_databaseConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_databaseConnectionButton_contextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionButton_contextMenu<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_databaseConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>Name: New Database Connection<br/>ID: esri_geodatabase_databaseConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_existingGeoDatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Name: Add Database<br/>ID: esri_geodatabase_existingGeoDatabaseButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_existingGeoDatabaseToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAddFavorites32.png"></span></td>
<td>Name: Add Database<br/>ID: esri_geodatabase_existingGeoDatabaseToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton_contextMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseButton_contextMenu<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_newGeoDatabaseToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>Name: New File Geodatabase<br/>ID: esri_geodatabase_newGeoDatabaseToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_geodatabase_refreshLocatorsButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Name: Refresh Locators<br/>ID: esri_geodatabase_refreshLocatorsButton<br/>Condition: esri_mapping_locateProvidersReadyToUseNoMap</td>
</tr>

<tr>
<td></td>
<td>Name: Add To Project<br/>ID: esri_geoprocessing_addPortalPackageToProject</td>
</tr>

<tr>
<td></td>
<td>Name: Open tool<br/>ID: esri_geoprocessing_openSubTool</td>
</tr>

<tr>
<td><span title="esri_itemInfoAddPackageToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add To Project<br/>ID: esri_itemInfoAddPackageToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_itemInfoAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add To Project<br/>ID: esri_itemInfoAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_layoutItemPAGXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_layoutItemPAGXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: New Notebook<br/>ID: esri_layouts_AddNotebook</td>
</tr>

<tr>
<td><span title="esri_locatorsConnectionRemoveButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Name: Remove<br/>ID: esri_locatorsConnectionRemoveButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapItemMAPXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_mapItemMAPXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapItemMxdImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Name: Import And Open<br/>ID: esri_mapItemMxdImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_AddExistingServerConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>Name: Add Server<br/>ID: esri_mapping_AddExistingServerConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_AddExistingServerConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>Name: Add Server<br/>ID: esri_mapping_AddExistingServerConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add Statistical Data Collection<br/>ID: esri_mapping_AddExistingStatisticalDataCollectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_AddOnlineStyleButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add To Project<br/>ID: esri_mapping_AddOnlineStyleButton</td>
</tr>

<tr>
<td><span title="esri_mapping_AGSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td>
<td>Name: New ArcGIS Server<br/>ID: esri_mapping_AGSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_AGSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td>
<td>Name: New ArcGIS Server<br/>ID: esri_mapping_AGSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_annotationFeatureClassProperties"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationFeatureClassProperties16.png"></span></td>
<td>Name: Annotation Feature Class Properties<br/>ID: esri_mapping_annotationFeatureClassProperties<br/>Condition: esri_project_annotationFeatureClassSelectedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Properties<br/>ID: esri_mapping_compositeLocatorProperties</td>
</tr>

<tr>
<td></td>
<td>Name: Dimension Feature Class Properties<br/>ID: esri_mapping_dimensionFeatureClassProperties<br/>Condition: esri_project_dimensionFeatureClassSelectedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Properties<br/>ID: esri_mapping_LocatorEagleProperties</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Properties<br/>ID: esri_mapping_LocatorProperties</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Properties<br/>ID: esri_mapping_portalLocatorProperties<br/>Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Properties<br/>ID: esri_mapping_serverLocatorProperties<br/>Condition: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td>
</tr>

<tr>
<td><span title="esri_mapping_WCSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td>
<td>Name: New WCS Server<br/>ID: esri_mapping_WCSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WCSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td>
<td>Name: New WCS Server<br/>ID: esri_mapping_WCSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WFSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td>
<td>Name: New WFS Server<br/>ID: esri_mapping_WFSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WFSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td>
<td>Name: New WFS Server<br/>ID: esri_mapping_WFSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WMSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td>
<td>Name: New WMS Server<br/>ID: esri_mapping_WMSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WMSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td>
<td>Name: New WMS Server<br/>ID: esri_mapping_WMSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WMTSConnectionButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td>
<td>Name: New WMTS Server<br/>ID: esri_mapping_WMTSConnectionButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_mapping_WMTSConnectionToFavoritesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td>
<td>Name: New WMTS Server<br/>ID: esri_mapping_WMTSConnectionToFavoritesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Download<br/>ID: esri_notebookDownloadButton</td>
</tr>

<tr>
<td></td>
<td>Name: Open Notebook<br/>ID: esri_notebookOpenButton</td>
</tr>

<tr>
<td><span title="esri_packageItemUnpackOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_packageItemUnpackOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Privileges...<br/>ID: esri_PrivilegesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectAddParcelType"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add Parcel Type<br/>ID: esri_projectAddParcelType<br/>Condition: esri_mapping_openProjectState</td>
</tr>

<tr>
<td><span title="esri_projectItemAddAGSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td>
<td>Name: New ArcGIS Server Connection<br/>ID: esri_projectItemAddAGSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddAGSConnectionToFavorites"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td>
<td>Name: New ArcGIS Server Connection<br/>ID: esri_projectItemAddAGSConnectionToFavorites<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add Cloud Storage Connection<br/>ID: esri_projectItemAddExistingACSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddExistingServerConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td>
<td>Name: Add Server<br/>ID: esri_projectItemAddExistingServerConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddExistingServerConnectionToFavorites"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td>
<td>Name: Add Server<br/>ID: esri_projectItemAddExistingServerConnectionToFavorites<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Add Statistical Data Collection<br/>ID: esri_projectItemAddExistingStatisticalDataCollection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: New Cloud Storage Connection<br/>ID: esri_projectItemAddNewACSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add To Project<br/>ID: esri_projectItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddWCSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew16.png"></span></td>
<td>Name: New WCS Server Connection<br/>ID: esri_projectItemAddWCSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddWFSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew16.png"></span></td>
<td>Name: New WFS Server Connection<br/>ID: esri_projectItemAddWFSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddWMSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew16.png"></span></td>
<td>Name: New WMS Server Connection<br/>ID: esri_projectItemAddWMSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemAddWMTSConnection"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew16.png"></span></td>
<td>Name: New WMTS Server Connection<br/>ID: esri_projectItemAddWMTSConnection<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: New Statistical Data Collection<br/>ID: esri_projectItemCreateStatisticalDataCollectionButton</td>
</tr>

<tr>
<td><span title="esri_projectItemEditMetadata"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td>
<td>Name: Edit Metadata<br/>ID: esri_projectItemEditMetadata</td>
</tr>

<tr>
<td><span title="esri_projectItemPropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Name: Properties<br/>ID: esri_projectItemPropertiesButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemServerConnectionRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Name: Remove<br/>ID: esri_projectItemServerConnectionRemove<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemStatisticalDataCollectionRemove"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Name: Remove<br/>ID: esri_projectItemStatisticalDataCollectionRemove<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_projectItemViewMetadata"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td>
<td>Name: View Metadata<br/>ID: esri_projectItemViewMetadata</td>
</tr>

<tr>
<td></td>
<td>Name: Register As Versioned...<br/>ID: esri_RegisterAsVersionedButton<br/>Condition: esri_projectItem_SelectedItemIsNotVersionedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Register with Geodatabase<br/>ID: esri_RegisterWithGdbButton<br/>Condition: esri_projectItem_isNotRegisteredWithGDBCondition</td>
</tr>

<tr>
<td><span title="esri_removeFavoriteButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove16.png"></span></td>
<td>Name: Remove<br/>ID: esri_removeFavoriteButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Manage Replicas<br/>ID: esri_ReplicasViewButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td>
</tr>

<tr>
<td><span title="esri_reportItemRPTXImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_reportItemRPTXImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_SqlitePropertiesButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Name: Properties<br/>ID: esri_SqlitePropertiesButton<br/>Condition: esri_projectItem_DefaultGDBSelectedCondition</td>
</tr>

<tr>
<td><span title="esri_SubtypesViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView16.png"></span></td>
<td>Name: Subtypes<br/>ID: esri_SubtypesViewButton<br/>Condition: esri_projectItem_openSubtypesCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Synchronize Changes<br/>ID: esri_SynchronizeReplicasButton<br/>Condition: esri_projectItem_openWorkspaceReplicaCondition</td>
</tr>

<tr>
<td><span title="esri_taskItemTaskImportOpenButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_taskItemTaskImportOpenButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Uncompress<br/>ID: esri_UncompressFileGdbButton<br/>Condition: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Uncompress<br/>ID: esri_UncompressFileGdbItemButton<br/>Condition: esri_projectItem_SelectedItemIsCompressedCondition</td>
</tr>

<tr>
<td></td>
<td>Name: Unregister As Versioned<br/>ID: esri_UnregisterAsVersionedButton<br/>Condition: esri_projectItem_SelectedItemIsVersionedCondition</td>
</tr>

<tr>
<td><span title="esri_VersionsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td>
<td>Name: Versions<br/>ID: esri_VersionsViewButton<br/>Condition: esri_projectItem_openVersionsCondition</td>
</tr>

<tr>
<td><span title="esri_webMapItemAddToProjectButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Name: Add And Open<br/>ID: esri_webMapItemAddToProjectButton<br/>Condition: esri_mapping_openProjectCondition</td>
</tr>

<tr>
<td><span title="esri_WorkspaceDomainsViewButton"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Name: Domains<br/>ID: esri_WorkspaceDomainsViewButton<br/>Condition: esri_projectItem_openWorkspaceDomainsCondition</td>
</tr>

</table>

<h3><a id="combobox">comboBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No comboBox declared.</p>
<h3><a id="checkbox">checkBox</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No checkBox declared.</p>
<h3><a id="customcontrol">customControl</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>
<p>No customControl declared.</p>
<h3><a id="dynamicmenu">dynamicMenu</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h3>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Add or Remove New Projects<br/>ID: esri_favoritesGeodatabasePropertyMenu</td>
</tr>

<tr>
<td>Name: Add or Remove New Projects<br/>ID: esri_favoritesItemPersistDynamicMenu</td>
</tr>

<tr>
<td>Name: Delete<br/>ID: esri_projectItemDeleteDynamicMenu</td>
</tr>

<tr>
<td>Name: Locators Menu<br/>ID: esri_projectItemLocatorsMenu</td>
</tr>

<tr>
<td>Name: Attribute Rules View<br/>ID: esri_projectItemOpenDesignViewAttributeRulesMenu</td>
</tr>

<tr>
<td>Name: Contingent Values View<br/>ID: esri_projectItemOpenDesignViewContingentValueMenu</td>
</tr>

<tr>
<td>Name: Domains View<br/>ID: esri_projectItemOpenDesignViewDomainsMenu</td>
</tr>

<tr>
<td>Name: Fields View<br/>ID: esri_projectItemOpenDesignViewFieldsMenu</td>
</tr>

<tr>
<td>Name: Design Views<br/>ID: esri_projectItemOpenDesignViewMenu</td>
</tr>

<tr>
<td>Name: Subtypes View<br/>ID: esri_projectItemOpenDesignViewSubtypesMenu</td>
</tr>

</table>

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

<table class="tg table table-bordered table-striped">

<tr>
<td>ID: esri_Databases</td>
</tr>

<tr>
<td>ID: esri_favoriteItem_isAddedToNewProjectsCondition</td>
</tr>

<tr>
<td>ID: esri_Folders</td>
</tr>

<tr>
<td>ID: esri_geodatabase_dummyConditionWhichIsAlwaysFalse</td>
</tr>

<tr>
<td>Name: License level is standard or higher and the item is not a non-GDB<br/>ID: esri_license_HasStandardLicenseAndNotNonGDBItemCondition</td>
</tr>

<tr>
<td>Name: License level is standard or higher<br/>ID: esri_license_HasStandardLicenseCondition</td>
</tr>

<tr>
<td>ID: esri_project_canCreateAnalyst3DDatasetWithValidLicenseCondition</td>
</tr>

<tr>
<td>ID: esri_project_canPasteFileGDBCondition</td>
</tr>

<tr>
<td>ID: esri_project_canPasteToDatabaseCondition</td>
</tr>

<tr>
<td>ID: esri_project_canPasteToFeatureDatasetCondition</td>
</tr>

<tr>
<td>ID: esri_project_canPasteToFolderCondition</td>
</tr>

<tr>
<td>ID: esri_project_databaseConnectionCondition</td>
</tr>

<tr>
<td>ID: esri_project_featureClassSelectedCondition</td>
</tr>

<tr>
<td>ID: esri_project_mapSelectedCondition</td>
</tr>

<tr>
<td>ID: esri_project_rasterSelectedCondition</td>
</tr>

<tr>
<td>Name: Coming soon<br/>ID: esri_project_setButtonCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_canAddGlobalIDCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_DefaultFolderSelectedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_DefaultGDBIsNotSelectedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_DefaultGDBSelectedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_EnterpriseGeodatabaseCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_gdbMosaicDatasetCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_geoDatabaseCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_geoDatabaseConnectionCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_geoDatabaseMakeDefaultCondition</td>
</tr>

<tr>
<td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td>Name: Project item is a local geodatabase or, if the license level is standard or higher, an enterprise geodatabase<br/>ID: esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_isNotRegisteredWithGDBCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_isValidAndOpenProjectCondition</td>
</tr>

<tr>
<td>Name: Project item is valid<br/>ID: esri_projectItem_isValidCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_managedMosaicDatasetCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_mosaicDatasetHasColorBalancingCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_mosaicDatasetHasLogCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_mosaicDatasetHasSeamLineCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_mosaicDatasetHasStereoModelCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_openDomainsCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_openSubtypesCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_openVersionsCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_openWorkspaceDomainsCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_openWorkspaceReplicaCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsArchiveEnabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsCompressedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsLasDatasetCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsNotCompressedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsNotVersionedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsNotVersionedOrArchivedCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsParcelTopologyDisabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsParcelTopologyEnabledCondition</td>
</tr>

<tr>
<td>ID: esri_projectItem_SelectedItemIsVersionedCondition</td>
</tr>

<tr>
<td>ID: esri_replica_SelectedIsNotCheckoutCondition</td>
</tr>

<tr>
<td>Name: Spatial analyst model is usable<br/>ID: esri_samodels_isValidCondition</td>
</tr>

</table>

<h2><a id="dockpanes">dockPanes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Create Feature Class<br/>ID: esri_geodatabase_createFeatureClassDockPane</td>
</tr>

<tr>
<td>Name: Create Table<br/>ID: esri_geodatabase_createTableDockPane</td>
</tr>

<tr>
<td>Name: Manage Replicas<br/>ID: esri_geodatabase_ManageReplicasDockPane</td>
</tr>

</table>

<h2><a id="galleries">galleries</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td><span title="esri_layerTemplateGallery"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_LPK_File_Schema32.png"></span></td>
<td>Name: Gallery<br/>ID: esri_layerTemplateGallery<br/>Condition: esri_mapping_mapPane</td>
</tr>

</table>

<h2><a id="groups">groups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td></td>
<td>Name: Create<br/>ID: esri_core_Folders_Group</td>
</tr>

<tr>
<td></td>
<td>Name: Project<br/>ID: esri_core_Folders_Project</td>
</tr>

<tr>
<td></td>
<td>Name: Create<br/>ID: esri_database_Create_Group</td>
</tr>

<tr>
<td></td>
<td>Name: Project<br/>ID: esri_database_New</td>
</tr>

<tr>
<td><span title="esri_project_layerTemplate"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_LPK_File_Schema16.png"></span></td>
<td>Name: Layer Templates<br/>ID: esri_project_layerTemplate</td>
</tr>

</table>

<h2><a id="insertsheet">insertSheet</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: General<br/>ID: esri_catalog_agsConnection_general_propertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_databasePropertiesPropertyPage</td>
</tr>

<tr>
<td>Name: Editor Tracking<br/>ID: esri_catalog_featureClassEditorTrackingPropertyPage<br/>Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB</td>
</tr>

<tr>
<td>Name: Editor Tracking<br/>ID: esri_catalog_featureClassEditorTrackingPropertyPage</td>
</tr>

<tr>
<td>Name: Indexes<br/>ID: esri_catalog_featureClassIndexPropertyPage</td>
</tr>

<tr>
<td>Name: Indexes<br/>ID: esri_catalog_featureClassIndexPropertyPage</td>
</tr>

<tr>
<td>Name: Relationships<br/>ID: esri_catalog_featureClassRelationshipsPropertyPage<br/>Condition: esri_projectItem_SelectedTableIsRegisteredWithGDB</td>
</tr>

<tr>
<td>Name: Source<br/>ID: esri_catalog_featureClassSourcePropertyPage</td>
</tr>

<tr>
<td>Name: Source<br/>ID: esri_catalog_featureClassSourcePropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_featureDatasetGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Coordinate System<br/>ID: esri_catalog_lasDatasetCoordinateSystemPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_lasDatasetGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Statistics<br/>ID: esri_catalog_lasDatasetStatisticsPropertyPage</td>
</tr>

<tr>
<td>Name: Surface Constraints<br/>ID: esri_catalog_lasDatasetSurfaceConstraintsPropertyPage<br/>Condition: esri_projectItem_SelectedItemIsLasDatasetCondition</td>
</tr>

<tr>
<td>Name: LAS Files<br/>ID: esri_catalog_lasFilesPropertyPage</td>
</tr>

<tr>
<td>Name: Directions<br/>ID: esri_catalog_networkDatasetDirectionsSettingsPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_networkDatasetGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Source Settings<br/>ID: esri_catalog_networkDatasetSourceSettingsPropertyPage</td>
</tr>

<tr>
<td>Name: Traffic<br/>ID: esri_catalog_networkDatasetTrafficSettingsPropertyPage</td>
</tr>

<tr>
<td>Name: Travel Attributes<br/>ID: esri_catalog_networkDatasetTravelAttributesPropertyPage</td>
</tr>

<tr>
<td>Name: Diagram Properties<br/>ID: esri_catalog_networkDiagramPropertiesPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_ogcConnection_general_propertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_parcelDatasetGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Feature Class<br/>ID: esri_catalog_parcelFeatureClassesPropertyPage</td>
</tr>

<tr>
<td>Name: Parcel Rules<br/>ID: esri_catalog_parcelRulesPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_relationshipClassGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Rules<br/>ID: esri_catalog_relationshipClassRulesPropertyPage</td>
</tr>

<tr>
<td>Name: Advanced<br/>ID: esri_catalog_ReplicaAdvancedPropertyPage<br/>Condition: esri_replica_SelectedIsNotCheckoutCondition</td>
</tr>

<tr>
<td>Name: Description<br/>ID: esri_catalog_ReplicaDescriptionPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_ReplicaGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Replica Log<br/>ID: esri_catalog_ReplicaLogPropertyPage<br/>Condition: esri_replica_SelectedIsNotCheckoutCondition</td>
</tr>

<tr>
<td>Name: Indexes<br/>ID: esri_catalog_tableIndexPropertyPage</td>
</tr>

<tr>
<td>Name: Relationships<br/>ID: esri_catalog_tableRelationshipsPropertyPage</td>
</tr>

<tr>
<td>Name: Source<br/>ID: esri_catalog_tableSourcePropertyPage</td>
</tr>

<tr>
<td>Name: Errors<br/>ID: esri_catalog_topologyErrorsPropertyPage</td>
</tr>

<tr>
<td>Name: Feature Class<br/>ID: esri_catalog_topologyFeatureClassesPropertyPage</td>
</tr>

<tr>
<td>Name: General<br/>ID: esri_catalog_topologyGeneralPropertyPage</td>
</tr>

<tr>
<td>Name: Rules<br/>ID: esri_catalog_topologyRulesPropertyPage</td>
</tr>

<tr>
<td>Name: Network Properties<br/>ID: esri_catalog_utilityNetworkPropertyPage</td>
</tr>

</table>

<h2><a id="menus">menus</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td></td>
<td>Name: ArcGIS Server Connection File<br/>ID: agsServerConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Cloud Storage Folder<br/>ID: arcgisCloudStorageFolderMenu</td>
</tr>

<tr>
<td></td>
<td>Name: BIMFile<br/>ID: bimFileDatasetItemTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: BIMFile<br/>ID: bimFileFeatureClassItemTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: BIMFile<br/>ID: bimFileWorkspaceItemTypeMenu</td>
</tr>

<tr>
<td><span title="BusinessAnalystContainerAddSubMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Name: Add<br/>ID: BusinessAnalystContainerAddSubMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Business Analyst Container<br/>ID: BusinessAnalystContainerMenu</td>
</tr>

<tr>
<td><span title="BusinessAnalystContainerNewSubMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Name: New<br/>ID: BusinessAnalystContainerNewSubMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Cad Dataset<br/>ID: cadDatasetItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Cad<br/>ID: cadfileItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Cloud Storage Connections Container<br/>ID: CloudStorageConnectionContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Cloud Storage Connection File<br/>ID: CloudStorageConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Cloud Storage Connection<br/>ID: CloudStorageConnectionItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Deep learning Package<br/>ID: deepLearningPackageMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: egdbAnnotationItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: egdbDimensionItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Distributed Geodatabase<br/>ID: EGDBDistributedGeodatabaseMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: EGDBGeneralItemFeatureClassTypeExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: egdbGeneralItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Utility Network Dataset<br/>ID: egdbItemFacilityNetworkTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: egdbItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Dataset<br/>ID: egdbItemFeatureDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Network Dataset<br/>ID: egdbItemNetworkDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Relationship<br/>ID: egdbItemRelationshipTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Table<br/>ID: egdbItemTableTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Enterprise Geodatabase Connection<br/>ID: EGDBProjectItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: EGDBProjectItemMenuExportMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: EGDBRasterDatasetExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: egdbTerrainItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Portal Item Collection<br/>ID: esri_browsePlaces_Online_Menu</td>
</tr>

<tr>
<td></td>
<td>Name: Default<br/>ID: esri_core_portalFolderMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Default<br/>ID: esri_core_projectItemTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Item<br/>ID: esri_geodatabase_DeleteContextMenu</td>
</tr>

<tr>
<td><span title="esri_geodatabase_insertMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Name: Connections<br/>ID: esri_geodatabase_insertMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Item<br/>ID: esri_geodatabase_ProjectMultiselectContextMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Portal Tool<br/>ID: esri_geoprocessing_subToolMenu</td>
</tr>

<tr>
<td><span title="esri_insertToFavoritesMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd32.png"></span></td>
<td>Name: Add Item<br/>ID: esri_insertToFavoritesMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Manage<br/>ID: esri_manageParcelFabricItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Excel Sheet<br/>ID: excelItemTableTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Feature Service Item<br/>ID: featureServiceItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: fgdbAnnotationItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: fgdbDimensionItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Distributed Geodatabase<br/>ID: FGDBDistributedGeodatabaseMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Utility Network Dataset<br/>ID: fgdbItemFacilityNetworkTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: fgdbItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Dataset<br/>ID: fgdbItemFeatureDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Network Dataset<br/>ID: fgdbItemNetworkDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Relationship Class<br/>ID: fgdbItemRelationshipClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Table<br/>ID: fgdbItemTableTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Trace Network Dataset<br/>ID: fgdbItemTraceNetworkTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: fgdbTerrainItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: FileGDBAndEGDBFeatureClassExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: FileGDBAndEGDBFeatureDatasetExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: FileGDBAndEGDBItemTableTypeExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: FileGDBFromFolderConnectionOrEGDBExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Folders Container<br/>ID: folderConnectionContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Folder Connection<br/>ID: folderConnectionItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Folder Connection<br/>ID: folderConnectionItemMenu_BrowseDialog_Gallery</td>
</tr>

<tr>
<td></td>
<td>Name: Folder Connection<br/>ID: folderConnectionItemMenu_BrowseDialog_List</td>
</tr>

<tr>
<td><span title="FolderConnectionProjectNewItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td>
<td>Name: New<br/>ID: FolderConnectionProjectNewItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: New<br/>ID: FolderConnectionProjectNewItemMenu2</td>
</tr>

<tr>
<td></td>
<td>Name: Folder General Item<br/>ID: folderGeneralItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Databases Container<br/>ID: GDBContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Import<br/>ID: GDBFeatureDatasetImportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: New<br/>ID: GDBFeatureDatasetNewItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Design<br/>ID: gdbItemDesignDiagramDatasetMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Design<br/>ID: gdbItemDesignViewMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Diagram Dataset<br/>ID: gdbItemDiagramDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Excel<br/>ID: gdbItemExcelTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: File Geodatabase<br/>ID: gdbItemFgdbTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Mosaic Dataset<br/>ID: gdbItemMosaicDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Network Diagram<br/>ID: gdbItemNetworkDiagramTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Network Dataset<br/>ID: gdbItemNetworkGeneralTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: GDB Parcel Fabric<br/>ID: gdbItemParcelDatasetItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: GDB Parcel Fabric<br/>ID: gdbItemParcelFabricItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: GDB Raster<br/>ID: gdbItemRasterItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Enterprise Geodatabase Connection File<br/>ID: gdbItemSdeConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: SQLite Database<br/>ID: gdbItemSqliteTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Table<br/>ID: gdbItemTopologyTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: File Geodatabase Connection<br/>ID: GDBProjectItemMenu</td>
</tr>

<tr>
<td><span title="GDBProjectNewItemMenu"><img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge32.png"></span></td>
<td>Name: New<br/>ID: GDBProjectNewItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Import<br/>ID: GDBWorkspaceImportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: GeneralItemTableTypeExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Google Earth File<br/>ID: googleEarthItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Huff Model  Container<br/>ID: HuffModelContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: HuffModel<br/>ID: HuffModelItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Image Service<br/>ID: imageServiceItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Image Service Item<br/>ID: imageServiceSubItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Generic Item<br/>ID: itemInfoGenericMenu</td>
</tr>

<tr>
<td></td>
<td>Name: LAS Dataset<br/>ID: lasDatasetItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Layer<br/>ID: layerItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Package<br/>ID: layerPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator File Item<br/>ID: locatorItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Package Item<br/>ID: locatorPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Composite Locator Item<br/>ID: LocatorsConnectionCompositeItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locators Container<br/>ID: locatorsConnectionContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Eagle Locator Item<br/>ID: LocatorsConnectionEagleItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Item<br/>ID: LocatorsConnectionItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Portal Locator Item<br/>ID: LocatorsConnectionPortalItemLocatorMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Item<br/>ID: LocatorsConnectionPortalItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Item<br/>ID: LocatorsConnectionServerItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Locator Item<br/>ID: LocatorsConnectionXYItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Manage<br/>ID: manageFGDBItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Manage<br/>ID: manageFGDBMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Manage<br/>ID: ManageGDBItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS for Desktop Documents<br/>ID: mapItemMxdTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Package<br/>ID: mapPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Pro Map File<br/>ID: mapxItemMAPXTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: mgdbItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Dataset<br/>ID: mgdbItemFeatureDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Mobile Geodatabase Relationship Class<br/>ID: mgdbItemRelationshipClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Mobile Geodatabase Connection<br/>ID: MGDBProjectItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Notebook Container<br/>ID: NotebookContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Notebook<br/>ID: notebookItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Notebook<br/>ID: notebookProjectItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Generic<br/>ID: onlineGenericItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Package<br/>ID: onlineGeoprocessingPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Online Item<br/>ID: onlineItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Package<br/>ID: onlineMapPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Pro Map<br/>ID: onlineMapXItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Pro Layout<br/>ID: onlinePageXItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Style<br/>ID: onlineStyleItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Online SubLayer Item<br/>ID: onlineSubLayerItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Task File<br/>ID: onlineTaskItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Pro Layout File<br/>ID: pagxItemPAGXTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Deep Learning Package<br/>ID: portalDLPKPackageItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Pro Report<br/>ID: portalItemRPTXTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Notebook<br/>ID: portalNotebookItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Raster Function Template<br/>ID: portalRFTItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Raster<br/>ID: rasterItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Raster Product<br/>ID: rasterProductItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: ArcGIS Pro Report File<br/>ID: rptxItemRPTXTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Segmentation Profile<br/>ID: SegmentationProfileItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Segmentation Target Group<br/>ID: SegmentationTargetGroupItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Servers Container<br/>ID: ServerConnectionContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Server Connection<br/>ID: ServerConnectionItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Service Content<br/>ID: serviceContentItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Service<br/>ID: serviceItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Shapefile<br/>ID: shapefileItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Export<br/>ID: ShapefileItemMenuExportItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Shapefile Network Dataset<br/>ID: shapefileItemNetworkDatasetTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Feature Class<br/>ID: sqliteItemFeatureClassTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Geodatabase Table<br/>ID: sqliteItemTableTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: SQLite Database Connection<br/>ID: SqliteProjectItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: New<br/>ID: SQLiteProjectNewItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Statistica Data Collections Container<br/>ID: StatisticalDataCollectionContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Statistical Data Collection<br/>ID: StatisticalDataCollectionItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Table<br/>ID: tableItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Project Target Marketing  Container<br/>ID: TargetMarketingContainerMenu</td>
</tr>

<tr>
<td></td>
<td>Name: TIN Dataset<br/>ID: tinItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Video File<br/>ID: videoFileItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: WCS Server Connection File<br/>ID: wcsServerConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: Web Map<br/>ID: webMapProjectItemMenu</td>
</tr>

<tr>
<td></td>
<td>Name: WFS Server Connection File<br/>ID: wfsServerConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: WMS Server Connection File<br/>ID: wmsServerConnectionFileTypeMenu</td>
</tr>

<tr>
<td></td>
<td>Name: WMTS Server Connection File<br/>ID: wmtsServerConnectionFileTypeMenu</td>
</tr>

</table>

<h2><a id="minitoolbars">miniToolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No miniToolbars declared.</p>
<h2><a id="modules">modules</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: DatabaseModule<br/>ID: esri_database_module</td>
</tr>

<tr>
<td>Name: GeoDatabaseModule<br/>ID: esri_geodatabase_module</td>
</tr>

<tr>
<td>Name: PropertyPageModule<br/>ID: esri_propertyPage_module</td>
</tr>

<tr>
<td>Name: CreateTopologyWizardModule<br/>ID: esri_topology_wizard_module</td>
</tr>

</table>

<h2><a id="palettes">palettes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No palettes declared.</p>
<h2><a id="panes">panes</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No panes declared.</p>
<h2><a id="propertysheets">propertySheets</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Properties<br/>ID: esri_catalog_agsConnectionPropertySheet</td>
</tr>

<tr>
<td>Name: Database Properties<br/>ID: esri_catalog_databasePropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_featureClassPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_featureDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_lasDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_networkDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_networkDiagramPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_ogcConnectionPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_parcelDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_relationshipClassPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_ReplicaPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_shapeFilePropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_tablePropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_terrainDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_tinDatasetPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_topologyPropertySheet</td>
</tr>

<tr>
<td>Name: Properties<br/>ID: esri_catalog_utilityNetworkPropertySheet</td>
</tr>

</table>

<h2><a id="splitbuttons">splitButtons</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No splitButtons declared.</p>
<h2><a id="subgroups">subgroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>ID: esri_database_NewSubgroup</td>
</tr>

<tr>
<td>ID: esri_database_subgroup1</td>
</tr>

<tr>
<td>ID: esri_database_subgroup3</td>
</tr>

<tr>
<td>ID: esri_database_subgroup4</td>
</tr>

<tr>
<td>ID: esri_folder_createSubgroup1</td>
</tr>

<tr>
<td>ID: esri_folder_createSubgroup2</td>
</tr>

</table>

<h2><a id="tabgroups">tabGroups</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Manage<br/>ID: esri_Databases_TabGroup</td>
</tr>

<tr>
<td>Name: Manage<br/>ID: esri_Folders_TabGroup</td>
</tr>

</table>

<h2><a id="tabs">tabs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: Folders<br/>ID: esri_Catalog_Folders_Tab<br/>Condition: esri_Folders</td>
</tr>

<tr>
<td>Name: Databases<br/>ID: esri_Catalog_GDB_Tab<br/>Condition: esri_Databases</td>
</tr>

</table>

<h2><a id="toolbars">toolbars</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>
<p>No toolbars declared.</p>
<h2><a id="typeids">typeIDs</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>ID: acs_cloudStorageFolder</td>
</tr>

<tr>
<td>ID: ags_serverFolder</td>
</tr>

<tr>
<td>ID: bimfile_dataset</td>
</tr>

<tr>
<td>ID: bimfile_featureclass_multipatch</td>
</tr>

<tr>
<td>ID: bimfile_featureclass_point</td>
</tr>

<tr>
<td>ID: bimfile_workspace</td>
</tr>

<tr>
<td>ID: cad_dataset</td>
</tr>

<tr>
<td>ID: cad_dataset_dgn</td>
</tr>

<tr>
<td>ID: cad_dataset_dwg</td>
</tr>

<tr>
<td>ID: cad_dataset_dxf</td>
</tr>

<tr>
<td>ID: cad_fc_annotation</td>
</tr>

<tr>
<td>ID: cad_fc_multipatch</td>
</tr>

<tr>
<td>ID: cad_fc_point</td>
</tr>

<tr>
<td>ID: cad_fc_polygon</td>
</tr>

<tr>
<td>ID: cad_fc_polyline</td>
</tr>

<tr>
<td>ID: cim_layer</td>
</tr>

<tr>
<td>ID: cim_layout</td>
</tr>

<tr>
<td>ID: cim_map_basemap</td>
</tr>

<tr>
<td>ID: cim_map_globe</td>
</tr>

<tr>
<td>ID: cim_map_map</td>
</tr>

<tr>
<td>ID: cim_map_scene</td>
</tr>

<tr>
<td>ID: cim_map_stereo</td>
</tr>

<tr>
<td>ID: cim_standalonetable</td>
</tr>

<tr>
<td>ID: cim_wks_egdb</td>
</tr>

<tr>
<td>ID: cloudStorageConnection_acs</td>
</tr>

<tr>
<td>ID: core_style</td>
</tr>

<tr>
<td>ID: database_egdb</td>
</tr>

<tr>
<td>ID: database_excel</td>
</tr>

<tr>
<td>ID: database_fgdb</td>
</tr>

<tr>
<td>ID: database_mgdb</td>
</tr>

<tr>
<td>ID: database_sqlite</td>
</tr>

<tr>
<td>ID: dataset_egdb</td>
</tr>

<tr>
<td>ID: dataset_fgdb</td>
</tr>

<tr>
<td>ID: dataset_mgdb</td>
</tr>

<tr>
<td>ID: egdb_cadastral</td>
</tr>

<tr>
<td>ID: egdb_diagram_dataset</td>
</tr>

<tr>
<td>ID: egdb_facility_network</td>
</tr>

<tr>
<td>ID: egdb_fc_annotation</td>
</tr>

<tr>
<td>ID: egdb_fc_dimension</td>
</tr>

<tr>
<td>ID: egdb_fc_general</td>
</tr>

<tr>
<td>ID: egdb_fc_line</td>
</tr>

<tr>
<td>ID: egdb_fc_multipatch</td>
</tr>

<tr>
<td>ID: egdb_fc_multipoint</td>
</tr>

<tr>
<td>ID: egdb_fc_point</td>
</tr>

<tr>
<td>ID: egdb_fc_polygon</td>
</tr>

<tr>
<td>ID: egdb_gn</td>
</tr>

<tr>
<td>ID: egdb_network</td>
</tr>

<tr>
<td>ID: egdb_network_diagram</td>
</tr>

<tr>
<td>ID: egdb_parcel_dataset</td>
</tr>

<tr>
<td>ID: egdb_relationship</td>
</tr>

<tr>
<td>ID: egdb_table</td>
</tr>

<tr>
<td>ID: egdb_terrain</td>
</tr>

<tr>
<td>ID: egdb_topology</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_Computer</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_Online_FeaturedItems</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_Online_UserContent</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_Online_UserGroups</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_OnlineLivingAtlasPlace</td>
</tr>

<tr>
<td>ID: esri_browsePlaces_OnlineSearch</td>
</tr>

<tr>
<td>ID: excel_table</td>
</tr>

<tr>
<td>ID: fgdb_cadastral</td>
</tr>

<tr>
<td>ID: fgdb_diagram_dataset</td>
</tr>

<tr>
<td>ID: fgdb_facility_network</td>
</tr>

<tr>
<td>ID: fgdb_fc_annotation</td>
</tr>

<tr>
<td>ID: fgdb_fc_dimension</td>
</tr>

<tr>
<td>ID: fgdb_fc_general</td>
</tr>

<tr>
<td>ID: fgdb_fc_line</td>
</tr>

<tr>
<td>ID: fgdb_fc_multipatch</td>
</tr>

<tr>
<td>ID: fgdb_fc_multipoint</td>
</tr>

<tr>
<td>ID: fgdb_fc_point</td>
</tr>

<tr>
<td>ID: fgdb_fc_polygon</td>
</tr>

<tr>
<td>ID: fgdb_gn</td>
</tr>

<tr>
<td>ID: fgdb_network</td>
</tr>

<tr>
<td>ID: fgdb_network_diagram</td>
</tr>

<tr>
<td>ID: fgdb_parcel_dataset</td>
</tr>

<tr>
<td>ID: fgdb_relationship</td>
</tr>

<tr>
<td>ID: fgdb_table</td>
</tr>

<tr>
<td>ID: fgdb_terrain</td>
</tr>

<tr>
<td>ID: fgdb_topology</td>
</tr>

<tr>
<td>ID: file_3ds</td>
</tr>

<tr>
<td>ID: file_aprx</td>
</tr>

<tr>
<td>ID: file_aptx</td>
</tr>

<tr>
<td>ID: file_avi</td>
</tr>

<tr>
<td>ID: file_bat</td>
</tr>

<tr>
<td>ID: file_cal</td>
</tr>

<tr>
<td>ID: file_clr</td>
</tr>

<tr>
<td>ID: file_cmd</td>
</tr>

<tr>
<td>ID: file_com</td>
</tr>

<tr>
<td>ID: file_d2m</td>
</tr>

<tr>
<td>ID: file_d2mx</td>
</tr>

<tr>
<td>ID: file_dae</td>
</tr>

<tr>
<td>ID: file_dic</td>
</tr>

<tr>
<td>ID: file_eat</td>
</tr>

<tr>
<td>ID: file_emf</td>
</tr>

<tr>
<td>ID: file_esriTask</td>
</tr>

<tr>
<td>ID: file_exe</td>
</tr>

<tr>
<td>ID: file_fdp</td>
</tr>

<tr>
<td>ID: file_flt</td>
</tr>

<tr>
<td>ID: file_fmw</td>
</tr>

<tr>
<td>ID: file_general</td>
</tr>

<tr>
<td>ID: file_geojson</td>
</tr>

<tr>
<td>ID: file_glb</td>
</tr>

<tr>
<td>ID: file_gltf</td>
</tr>

<tr>
<td>ID: file_gpx</td>
</tr>

<tr>
<td>ID: file_gsg</td>
</tr>

<tr>
<td>ID: file_h264</td>
</tr>

<tr>
<td>ID: file_html</td>
</tr>

<tr>
<td>ID: file_ipynb</td>
</tr>

<tr>
<td>ID: file_json</td>
</tr>

<tr>
<td>ID: file_kml</td>
</tr>

<tr>
<td>ID: file_kmz</td>
</tr>

<tr>
<td>ID: file_las</td>
</tr>

<tr>
<td>ID: file_lasd</td>
</tr>

<tr>
<td>ID: file_laz</td>
</tr>

<tr>
<td>ID: file_lpk</td>
</tr>

<tr>
<td>ID: file_lpk_schema</td>
</tr>

<tr>
<td>ID: file_lpkx</td>
</tr>

<tr>
<td>ID: file_lpkx_schema</td>
</tr>

<tr>
<td>ID: file_lxp</td>
</tr>

<tr>
<td>ID: file_lyrx</td>
</tr>

<tr>
<td>ID: file_m21</td>
</tr>

<tr>
<td>ID: file_mkv</td>
</tr>

<tr>
<td>ID: file_mov</td>
</tr>

<tr>
<td>ID: file_mp2</td>
</tr>

<tr>
<td>ID: file_mp4</td>
</tr>

<tr>
<td>ID: file_mpeg</td>
</tr>

<tr>
<td>ID: file_mpeg2</td>
</tr>

<tr>
<td>ID: file_mpeg4</td>
</tr>

<tr>
<td>ID: file_mpeg-4</td>
</tr>

<tr>
<td>ID: file_mpg</td>
</tr>

<tr>
<td>ID: file_mpg2</td>
</tr>

<tr>
<td>ID: file_mpg4</td>
</tr>

<tr>
<td>ID: file_mt2s</td>
</tr>

<tr>
<td>ID: file_netcdf</td>
</tr>

<tr>
<td>ID: file_obj</td>
</tr>

<tr>
<td>ID: file_oic</td>
</tr>

<tr>
<td>ID: file_osgb</td>
</tr>

<tr>
<td>ID: file_pdf</td>
</tr>

<tr>
<td>ID: file_ppkx</td>
</tr>

<tr>
<td>ID: file_ps</td>
</tr>

<tr>
<td>ID: file_py</td>
</tr>

<tr>
<td>ID: file_r_stats</td>
</tr>

<tr>
<td>ID: file_rfm</td>
</tr>

<tr>
<td>ID: file_rmp</td>
</tr>

<tr>
<td>ID: file_rpk</td>
</tr>

<tr>
<td>ID: file_rul</td>
</tr>

<tr>
<td>ID: file_skp</td>
</tr>

<tr>
<td>ID: file_spk</td>
</tr>

<tr>
<td>ID: file_style</td>
</tr>

<tr>
<td>ID: file_stylx</td>
</tr>

<tr>
<td>ID: file_svg</td>
</tr>

<tr>
<td>ID: file_swm</td>
</tr>

<tr>
<td>ID: file_tpk</td>
</tr>

<tr>
<td>ID: file_tpkx</td>
</tr>

<tr>
<td>ID: file_ts</td>
</tr>

<tr>
<td>ID: file_vtpk</td>
</tr>

<tr>
<td>ID: file_wld</td>
</tr>

<tr>
<td>ID: file_wld3</td>
</tr>

<tr>
<td>ID: file_wrl</td>
</tr>

<tr>
<td>ID: file_xslt</td>
</tr>

<tr>
<td>ID: file_zip</td>
</tr>

<tr>
<td>ID: folder_general</td>
</tr>

<tr>
<td>ID: geoprocessing_gpk</td>
</tr>

<tr>
<td>ID: geoprocessing_gpkx</td>
</tr>

<tr>
<td>ID: huffModel_huffmodel</td>
</tr>

<tr>
<td>ID: layer_feature</td>
</tr>

<tr>
<td>ID: layer_general</td>
</tr>

<tr>
<td>ID: layer_globe</td>
</tr>

<tr>
<td>ID: layer_nmc</td>
</tr>

<tr>
<td>ID: layer_raster</td>
</tr>

<tr>
<td>ID: layer_service</td>
</tr>

<tr>
<td>ID: layer_tin</td>
</tr>

<tr>
<td>ID: locator_eagle</td>
</tr>

<tr>
<td>ID: locator_egdb</td>
</tr>

<tr>
<td>ID: locator_fgdb</td>
</tr>

<tr>
<td>ID: locator_file</td>
</tr>

<tr>
<td>ID: locator_gcpk</td>
</tr>

<tr>
<td>ID: locator_general</td>
</tr>

<tr>
<td>ID: locator_general_composite</td>
</tr>

<tr>
<td>ID: locator_portal</td>
</tr>

<tr>
<td>ID: locator_portal_item</td>
</tr>

<tr>
<td>ID: locator_server</td>
</tr>

<tr>
<td>ID: locator_xy</td>
</tr>

<tr>
<td>ID: map_3dd</td>
</tr>

<tr>
<td>ID: map_bpk</td>
</tr>

<tr>
<td>ID: map_general</td>
</tr>

<tr>
<td>ID: map_mapx</td>
</tr>

<tr>
<td>ID: map_mmpk</td>
</tr>

<tr>
<td>ID: map_mpk</td>
</tr>

<tr>
<td>ID: map_mpkx</td>
</tr>

<tr>
<td>ID: map_msd</td>
</tr>

<tr>
<td>ID: map_mspk</td>
</tr>

<tr>
<td>ID: map_mxd</td>
</tr>

<tr>
<td>ID: map_pagx</td>
</tr>

<tr>
<td>ID: map_rptx</td>
</tr>

<tr>
<td>ID: map_sxd</td>
</tr>

<tr>
<td>ID: mgdb_fc_annotation</td>
</tr>

<tr>
<td>ID: mgdb_fc_dimension</td>
</tr>

<tr>
<td>ID: mgdb_fc_general</td>
</tr>

<tr>
<td>ID: mgdb_fc_line</td>
</tr>

<tr>
<td>ID: mgdb_fc_multipatch</td>
</tr>

<tr>
<td>ID: mgdb_fc_multipoint</td>
</tr>

<tr>
<td>ID: mgdb_fc_point</td>
</tr>

<tr>
<td>ID: mgdb_fc_polygon</td>
</tr>

<tr>
<td>ID: mgdb_relationship</td>
</tr>

<tr>
<td>ID: mgdb_table</td>
</tr>

<tr>
<td>ID: mosaic_dataset_egdb</td>
</tr>

<tr>
<td>ID: mosaic_dataset_fgdb</td>
</tr>

<tr>
<td>ID: mosaic_dataset_general</td>
</tr>

<tr>
<td>ID: network_general</td>
</tr>

<tr>
<td>ID: portal_aptx</td>
</tr>

<tr>
<td>ID: portal_bpk</td>
</tr>

<tr>
<td>ID: portal_feed</td>
</tr>

<tr>
<td>ID: portal_folder</td>
</tr>

<tr>
<td>ID: portal_gcpk</td>
</tr>

<tr>
<td>ID: portal_gpk</td>
</tr>

<tr>
<td>ID: portal_gpkx</td>
</tr>

<tr>
<td>ID: portal_group</td>
</tr>

<tr>
<td>ID: portal_ipynb</td>
</tr>

<tr>
<td>ID: portal_item</td>
</tr>

<tr>
<td>ID: portal_kml</td>
</tr>

<tr>
<td>ID: portal_kmz</td>
</tr>

<tr>
<td>ID: portal_livingatlas</td>
</tr>

<tr>
<td>ID: portal_lpk</td>
</tr>

<tr>
<td>ID: portal_lpk_schema</td>
</tr>

<tr>
<td>ID: portal_lpkx</td>
</tr>

<tr>
<td>ID: portal_lpkx_schema</td>
</tr>

<tr>
<td>ID: portal_lyr</td>
</tr>

<tr>
<td>ID: portal_lyrx</td>
</tr>

<tr>
<td>ID: portal_mapx</td>
</tr>

<tr>
<td>ID: portal_mmpk</td>
</tr>

<tr>
<td>ID: portal_mpk</td>
</tr>

<tr>
<td>ID: portal_mpkx</td>
</tr>

<tr>
<td>ID: portal_mspk</td>
</tr>

<tr>
<td>ID: portal_netcdf</td>
</tr>

<tr>
<td>ID: portal_oic</td>
</tr>

<tr>
<td>ID: portal_pagx</td>
</tr>

<tr>
<td>ID: portal_ppkx</td>
</tr>

<tr>
<td>ID: portal_rft</td>
</tr>

<tr>
<td>ID: portal_rpk</td>
</tr>

<tr>
<td>ID: portal_rptx</td>
</tr>

<tr>
<td>ID: portal_spk</td>
</tr>

<tr>
<td>ID: portal_stylx</td>
</tr>

<tr>
<td>ID: portal_sub_table</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_anno</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_dimension</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_anno</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_dimension</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_line</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_multipatch</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_point</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_hosted_polygon</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_line</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_multipatch</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_point</td>
</tr>

<tr>
<td>ID: portal_sublayer_feature_polygon</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_map</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_map_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_parceldataset</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_parceldataset_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_utilitynetwork</td>
</tr>

<tr>
<td>ID: portal_sublayer_group_utilitynetwork_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_image</td>
</tr>

<tr>
<td>ID: portal_sublayer_map</td>
</tr>

<tr>
<td>ID: portal_sublayer_map_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_mapimage</td>
</tr>

<tr>
<td>ID: portal_sublayer_parceldataset</td>
</tr>

<tr>
<td>ID: portal_sublayer_parceldataset_hosted</td>
</tr>

<tr>
<td>ID: portal_sublayer_scene</td>
</tr>

<tr>
<td>ID: portal_sublayer_utilitynetwork</td>
</tr>

<tr>
<td>ID: portal_sublayer_utilitynetwork_hosted</td>
</tr>

<tr>
<td>ID: portal_subtool</td>
</tr>

<tr>
<td>ID: portal_task</td>
</tr>

<tr>
<td>ID: portal_tpk</td>
</tr>

<tr>
<td>ID: portal_tpkx</td>
</tr>

<tr>
<td>ID: portal_url_datastore</td>
</tr>

<tr>
<td>ID: portal_url_datastore_dataset</td>
</tr>

<tr>
<td>ID: portal_url_datastore_featureclass</td>
</tr>

<tr>
<td>ID: portal_url_datastore_featureclass_point</td>
</tr>

<tr>
<td>ID: portal_url_datastore_featureclass_polygon</td>
</tr>

<tr>
<td>ID: portal_url_datastore_featureclass_polyline</td>
</tr>

<tr>
<td>ID: portal_url_datastore_table</td>
</tr>

<tr>
<td>ID: portal_url_elevationservice</td>
</tr>

<tr>
<td>ID: portal_url_featurecollection</td>
</tr>

<tr>
<td>ID: portal_url_featureservice</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_hosted</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_hosted_spatiotemporal</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_hosted_spatiotemporal_table</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_hosted_table</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_hosted_view</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_spatiotemporal</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_spatiotemporal_table</td>
</tr>

<tr>
<td>ID: portal_url_featureservice_table</td>
</tr>

<tr>
<td>ID: portal_url_geocodingservice</td>
</tr>

<tr>
<td>ID: portal_url_imageservice</td>
</tr>

<tr>
<td>ID: portal_url_mapimage</td>
</tr>

<tr>
<td>ID: portal_url_mapimage_hosted</td>
</tr>

<tr>
<td>ID: portal_url_mapservice</td>
</tr>

<tr>
<td>ID: portal_url_mapservice_hosted</td>
</tr>

<tr>
<td>ID: portal_url_na_route_layer</td>
</tr>

<tr>
<td>ID: portal_url_naservice</td>
</tr>

<tr>
<td>ID: portal_url_ogcwfs</td>
</tr>

<tr>
<td>ID: portal_url_ogcwms</td>
</tr>

<tr>
<td>ID: portal_url_ogcwmts</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_Building</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_IntegratedMesh</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_Line</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_MultiPatch</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_Point</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_PointCloud</td>
</tr>

<tr>
<td>ID: portal_url_sceneservice_Polygon</td>
</tr>

<tr>
<td>ID: portal_url_spatiotemporal</td>
</tr>

<tr>
<td>ID: portal_url_spatiotemporal_hosted</td>
</tr>

<tr>
<td>ID: portal_url_spatiotemporal_table</td>
</tr>

<tr>
<td>ID: portal_url_spatiotemporal_table_hosted</td>
</tr>

<tr>
<td>ID: portal_url_streamservice</td>
</tr>

<tr>
<td>ID: portal_url_streamservice_hosted</td>
</tr>

<tr>
<td>ID: portal_url_table</td>
</tr>

<tr>
<td>ID: portal_url_table_hosted</td>
</tr>

<tr>
<td>ID: portal_url_vectortileservice</td>
</tr>

<tr>
<td>ID: portal_url_vectortileservice_hosted</td>
</tr>

<tr>
<td>ID: portal_url_webmap</td>
</tr>

<tr>
<td>ID: portal_url_webscene</td>
</tr>

<tr>
<td>ID: portal_url_webstyle</td>
</tr>

<tr>
<td>ID: portal_url_webtoolbox</td>
</tr>

<tr>
<td>ID: portal_vtpk</td>
</tr>

<tr>
<td>ID: prjfile_general</td>
</tr>

<tr>
<td>ID: prjfile_geographic</td>
</tr>

<tr>
<td>ID: prjfile_projected</td>
</tr>

<tr>
<td>ID: prjfile_vertical</td>
</tr>

<tr>
<td>ID: query_expression_file</td>
</tr>

<tr>
<td>ID: raster_5jud</td>
</tr>

<tr>
<td>ID: raster_aaigrid</td>
</tr>

<tr>
<td>ID: raster_adrg_general</td>
</tr>

<tr>
<td>ID: raster_adrg_img</td>
</tr>

<tr>
<td>ID: raster_adrg_ovr</td>
</tr>

<tr>
<td>ID: raster_afr</td>
</tr>

<tr>
<td>ID: raster_aoover</td>
</tr>

<tr>
<td>ID: raster_bag</td>
</tr>

<tr>
<td>ID: raster_band_egdb</td>
</tr>

<tr>
<td>ID: raster_band_fgdb</td>
</tr>

<tr>
<td>ID: raster_band_file</td>
</tr>

<tr>
<td>ID: raster_band_sqlite</td>
</tr>

<tr>
<td>ID: raster_bil</td>
</tr>

<tr>
<td>ID: raster_bip</td>
</tr>

<tr>
<td>ID: raster_blx</td>
</tr>

<tr>
<td>ID: raster_bmp</td>
</tr>

<tr>
<td>ID: raster_bsb</td>
</tr>

<tr>
<td>ID: raster_bsq</td>
</tr>

<tr>
<td>ID: raster_bt</td>
</tr>

<tr>
<td>ID: raster_catalog_egdb</td>
</tr>

<tr>
<td>ID: raster_catalog_fgdb</td>
</tr>

<tr>
<td>ID: raster_ceos</td>
</tr>

<tr>
<td>ID: raster_cgn1</td>
</tr>

<tr>
<td>ID: raster_dataset_acs</td>
</tr>

<tr>
<td>ID: raster_dataset_egdb</td>
</tr>

<tr>
<td>ID: raster_dataset_fgdb</td>
</tr>

<tr>
<td>ID: raster_dimap</td>
</tr>

<tr>
<td>ID: raster_dted</td>
</tr>

<tr>
<td>ID: raster_dted_dt1</td>
</tr>

<tr>
<td>ID: raster_dted_dt2</td>
</tr>

<tr>
<td>ID: raster_e75gis</td>
</tr>

<tr>
<td>ID: raster_e75lan</td>
</tr>

<tr>
<td>ID: raster_ecw</td>
</tr>

<tr>
<td>ID: raster_eir</td>
</tr>

<tr>
<td>ID: raster_envi_bsq</td>
</tr>

<tr>
<td>ID: raster_envi_dat</td>
</tr>

<tr>
<td>ID: raster_envi_general</td>
</tr>

<tr>
<td>ID: raster_envi_img</td>
</tr>

<tr>
<td>ID: raster_envi_raw</td>
</tr>

<tr>
<td>ID: raster_ermapper</td>
</tr>

<tr>
<td>ID: raster_ers</td>
</tr>

<tr>
<td>ID: raster_fast</td>
</tr>

<tr>
<td>ID: raster_file_general</td>
</tr>

<tr>
<td>ID: raster_flt</td>
</tr>

<tr>
<td>ID: raster_genbin_bil</td>
</tr>

<tr>
<td>ID: raster_genbin_bsq</td>
</tr>

<tr>
<td>ID: raster_genbin_general</td>
</tr>

<tr>
<td>ID: raster_genbin_raw</td>
</tr>

<tr>
<td>ID: raster_gff</td>
</tr>

<tr>
<td>ID: raster_gif</td>
</tr>

<tr>
<td>ID: raster_grd</td>
</tr>

<tr>
<td>ID: raster_grib</td>
</tr>

<tr>
<td>ID: raster_grid</td>
</tr>

<tr>
<td>ID: raster_gs7bg</td>
</tr>

<tr>
<td>ID: raster_gs7x</td>
</tr>

<tr>
<td>ID: raster_gsbg</td>
</tr>

<tr>
<td>ID: raster_h5</td>
</tr>

<tr>
<td>ID: raster_hdf4</td>
</tr>

<tr>
<td>ID: raster_hdf5image</td>
</tr>

<tr>
<td>ID: raster_i11</td>
</tr>

<tr>
<td>ID: raster_icit</td>
</tr>

<tr>
<td>ID: raster_icot</td>
</tr>

<tr>
<td>ID: raster_ictb</td>
</tr>

<tr>
<td>ID: raster_ictc</td>
</tr>

<tr>
<td>ID: raster_imagineimage</td>
</tr>

<tr>
<td>ID: raster_img</td>
</tr>

<tr>
<td>ID: raster_iscdef</td>
</tr>

<tr>
<td>ID: raster_isis2</td>
</tr>

<tr>
<td>ID: raster_isis3</td>
</tr>

<tr>
<td>ID: raster_jaxapalsar</td>
</tr>

<tr>
<td>ID: raster_jfif_general</td>
</tr>

<tr>
<td>ID: raster_jfif_jpg</td>
</tr>

<tr>
<td>ID: raster_jfif_psi</td>
</tr>

<tr>
<td>ID: raster_jp2_general</td>
</tr>

<tr>
<td>ID: raster_jp2_j2c</td>
</tr>

<tr>
<td>ID: raster_jp2_j2k</td>
</tr>

<tr>
<td>ID: raster_jp2_jp2</td>
</tr>

<tr>
<td>ID: raster_jp2_jpc</td>
</tr>

<tr>
<td>ID: raster_jp2_jpx</td>
</tr>

<tr>
<td>ID: raster_lbl</td>
</tr>

<tr>
<td>ID: raster_lgg</td>
</tr>

<tr>
<td>ID: raster_mdd</td>
</tr>

<tr>
<td>ID: raster_mif</td>
</tr>

<tr>
<td>ID: raster_mraster</td>
</tr>

<tr>
<td>ID: raster_msid</td>
</tr>

<tr>
<td>ID: raster_ndf</td>
</tr>

<tr>
<td>ID: raster_nitf_general</td>
</tr>

<tr>
<td>ID: raster_nitf_gnj</td>
</tr>

<tr>
<td>ID: raster_nitf_i12</td>
</tr>

<tr>
<td>ID: raster_nitf_i21</td>
</tr>

<tr>
<td>ID: raster_nitf_ja1</td>
</tr>

<tr>
<td>ID: raster_nitf_ja2</td>
</tr>

<tr>
<td>ID: raster_nitf_jn9</td>
</tr>

<tr>
<td>ID: raster_nitf_nsf</td>
</tr>

<tr>
<td>ID: raster_nitf_ntf</td>
</tr>

<tr>
<td>ID: raster_nitf_tl1</td>
</tr>

<tr>
<td>ID: raster_nitf_tl2</td>
</tr>

<tr>
<td>ID: raster_nnsf</td>
</tr>

<tr>
<td>ID: raster_pcidsk</td>
</tr>

<tr>
<td>ID: raster_pcraster</td>
</tr>

<tr>
<td>ID: raster_pds_general</td>
</tr>

<tr>
<td>ID: raster_pds_img</td>
</tr>

<tr>
<td>ID: raster_pds_lbl</td>
</tr>

<tr>
<td>ID: raster_png</td>
</tr>

<tr>
<td>ID: raster_product</td>
</tr>

<tr>
<td>ID: raster_raw</td>
</tr>

<tr>
<td>ID: raster_rpf</td>
</tr>

<tr>
<td>ID: raster_rs2</td>
</tr>

<tr>
<td>ID: raster_rst</td>
</tr>

<tr>
<td>ID: raster_sarceos</td>
</tr>

<tr>
<td>ID: raster_sdts</td>
</tr>

<tr>
<td>ID: raster_srp</td>
</tr>

<tr>
<td>ID: raster_srtmhgt</td>
</tr>

<tr>
<td>ID: raster_stk</td>
</tr>

<tr>
<td>ID: raster_terragen</td>
</tr>

<tr>
<td>ID: raster_tiff</td>
</tr>

<tr>
<td>ID: raster_til</td>
</tr>

<tr>
<td>ID: raster_toc</td>
</tr>

<tr>
<td>ID: raster_ttf</td>
</tr>

<tr>
<td>ID: raster_uadem</td>
</tr>

<tr>
<td>ID: raster_usgsdem</td>
</tr>

<tr>
<td>ID: raster_vrt</td>
</tr>

<tr>
<td>ID: raster_xpm</td>
</tr>

<tr>
<td>ID: segmentationProfile_sgprofile</td>
</tr>

<tr>
<td>ID: serverConnection_ags</td>
</tr>

<tr>
<td>ID: serverConnection_wcs</td>
</tr>

<tr>
<td>ID: serverConnection_wfs</td>
</tr>

<tr>
<td>ID: serverConnection_wms</td>
</tr>

<tr>
<td>ID: serverConnection_wmts</td>
</tr>

<tr>
<td>ID: service_definition_sd</td>
</tr>

<tr>
<td>ID: service_feature</td>
</tr>

<tr>
<td>ID: service_geocoding</td>
</tr>

<tr>
<td>ID: service_geodata</td>
</tr>

<tr>
<td>ID: service_geoprocessing</td>
</tr>

<tr>
<td>ID: service_globe</td>
</tr>

<tr>
<td>ID: service_image</td>
</tr>

<tr>
<td>ID: service_map</td>
</tr>

<tr>
<td>ID: service_na</td>
</tr>

<tr>
<td>ID: service_scene</td>
</tr>

<tr>
<td>ID: service_stream</td>
</tr>

<tr>
<td>ID: service_sub_table</td>
</tr>

<tr>
<td>ID: service_sublayer_feature</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_annotation</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_dimension</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_line</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_multipatch</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_point</td>
</tr>

<tr>
<td>ID: service_sublayer_feature_polygon</td>
</tr>

<tr>
<td>ID: service_sublayer_group_map</td>
</tr>

<tr>
<td>ID: service_sublayer_image</td>
</tr>

<tr>
<td>ID: service_sublayer_map</td>
</tr>

<tr>
<td>ID: service_sublayer_parceldataset</td>
</tr>

<tr>
<td>ID: service_sublayer_scene</td>
</tr>

<tr>
<td>ID: service_sublayer_utilitynetwork</td>
</tr>

<tr>
<td>ID: service_wcs</td>
</tr>

<tr>
<td>ID: service_wcs_coverage</td>
</tr>

<tr>
<td>ID: service_wfs</td>
</tr>

<tr>
<td>ID: service_wfs_groupLayer</td>
</tr>

<tr>
<td>ID: service_wfs_layer</td>
</tr>

<tr>
<td>ID: service_wms</td>
</tr>

<tr>
<td>ID: service_wms_groupLayer</td>
</tr>

<tr>
<td>ID: service_wms_layer</td>
</tr>

<tr>
<td>ID: service_wmts</td>
</tr>

<tr>
<td>ID: service_wmts_layer</td>
</tr>

<tr>
<td>ID: service_workflow</td>
</tr>

<tr>
<td>ID: shapefile_general</td>
</tr>

<tr>
<td>ID: shapefile_line</td>
</tr>

<tr>
<td>ID: shapefile_multipatch</td>
</tr>

<tr>
<td>ID: shapefile_multipoint</td>
</tr>

<tr>
<td>ID: shapefile_network</td>
</tr>

<tr>
<td>ID: shapefile_point</td>
</tr>

<tr>
<td>ID: shapefile_polygon</td>
</tr>

<tr>
<td>ID: sqlite_fc_annotation</td>
</tr>

<tr>
<td>ID: sqlite_fc_dimension</td>
</tr>

<tr>
<td>ID: sqlite_fc_general</td>
</tr>

<tr>
<td>ID: sqlite_fc_line</td>
</tr>

<tr>
<td>ID: sqlite_fc_multipatch</td>
</tr>

<tr>
<td>ID: sqlite_fc_multipoint</td>
</tr>

<tr>
<td>ID: sqlite_fc_point</td>
</tr>

<tr>
<td>ID: sqlite_fc_polygon</td>
</tr>

<tr>
<td>ID: sqlite_raster</td>
</tr>

<tr>
<td>ID: sqlite_table</td>
</tr>

<tr>
<td>ID: statisticalDataCollections_sdcx</td>
</tr>

<tr>
<td>ID: table_dbase</td>
</tr>

<tr>
<td>ID: table_general</td>
</tr>

<tr>
<td>ID: targetGroup_sgtargetgroup</td>
</tr>

<tr>
<td>ID: text_cam</td>
</tr>

<tr>
<td>ID: text_csv</td>
</tr>

<tr>
<td>ID: text_tab</td>
</tr>

<tr>
<td>ID: text_txt</td>
</tr>

<tr>
<td>ID: tin_dataset</td>
</tr>

<tr>
<td>ID: tool</td>
</tr>

<tr>
<td>ID: tool_component</td>
</tr>

<tr>
<td>ID: tool_model</td>
</tr>

<tr>
<td>ID: tool_script</td>
</tr>

<tr>
<td>ID: tool_service</td>
</tr>

<tr>
<td>ID: toolbox</td>
</tr>

<tr>
<td>ID: toolbox_egdb</td>
</tr>

<tr>
<td>ID: toolbox_fgdb</td>
</tr>

<tr>
<td>ID: toolbox_pyt</td>
</tr>

<tr>
<td>ID: toolset</td>
</tr>

<tr>
<td>ID: xml_file</td>
</tr>

</table>

<h2><a id="esri_browsefilters">esri_browseFilters</a><a href="#top" title="Go to the Top">&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoTop.png" width="32"></a></h2>

<table class="tg table table-bordered table-striped">

<tr>
<td>Name: 2D Vector Files (EMF, SVG)<br/>ID: esri_browseDialogFilters_2dVector_files</td>
</tr>

<tr>
<td>Name: 3D Model Files (3DS, DAE, FLT, OBJ, glTF, GLB)<br/>ID: esri_browseDialogFilters_3dModel_files</td>
</tr>

<tr>
<td>Name: 3D Studio File (3DS)<br/>ID: esri_browseDialogFilters_3dsFiles</td>
</tr>

<tr>
<td>Name: Cloud Storage Connections<br/>ID: esri_browseDialogFilters_acsFiles</td>
</tr>

<tr>
<td>Name: ArcGIS Server Connections<br/>ID: esri_browseDialogFilters_agsFiles</td>
</tr>

<tr>
<td>Name: All Types<br/>ID: esri_browseDialogFilters_all</td>
</tr>

<tr>
<td>Name: All supported<br/>ID: esri_browseDialogFilters_All_Supported_CreateSceneLayerPackage</td>
</tr>

<tr>
<td>Name: All Server Connections<br/>ID: esri_browseDialogFilters_allServerConnectionFiles</td>
</tr>

<tr>
<td>Name: Annotation Datasets<br/>ID: esri_browseDialogFilters_annotation</td>
</tr>

<tr>
<td>Name: Any<br/>ID: esri_browseDialogFilters_any_addToMap</td>
</tr>

<tr>
<td>Name: Windows Batch Files (BAT)<br/>ID: esri_browseDialogFilters_bat_file</td>
</tr>

<tr>
<td>Name: Files<br/>ID: esri_browseDialogFilters_browseFiles</td>
</tr>

<tr>
<td>Name: CAD Data (All Types)<br/>ID: esri_browseDialogFilters_cad</td>
</tr>

<tr>
<td>Name: CAD Annotation Feature Classes<br/>ID: esri_browseDialogFilters_cad_annotationFeatureClasses</td>
</tr>

<tr>
<td>Name: CAD DGN Files<br/>ID: esri_browseDialogFilters_cad_dgn</td>
</tr>

<tr>
<td>Name: CAD DWG Files<br/>ID: esri_browseDialogFilters_cad_dwg</td>
</tr>

<tr>
<td>Name: CAD DXF Files<br/>ID: esri_browseDialogFilters_cad_dxf</td>
</tr>

<tr>
<td>Name: CAD Line Feature Classes<br/>ID: esri_browseDialogFilters_cad_lineFeatureClasses</td>
</tr>

<tr>
<td>Name: CAD Multi Patch Feature Classes<br/>ID: esri_browseDialogFilters_cad_multiPatchFeatureClasses</td>
</tr>

<tr>
<td>Name: CAD Point Feature Classes<br/>ID: esri_browseDialogFilters_cad_pointFeatureClasses</td>
</tr>

<tr>
<td>Name: CAD Polygon Feature Classes<br/>ID: esri_browseDialogFilters_cad_polygonFeatureClasses</td>
</tr>

<tr>
<td>Name: Calculate Field Expression (CAL)<br/>ID: esri_browseDialogFilters_cal_file</td>
</tr>

<tr>
<td>Name: UAV/UAS Camera Files (CAM)<br/>ID: esri_browseDialogFilters_cam_file</td>
</tr>

<tr>
<td>Name: Colormap Files (CLR)<br/>ID: esri_browseDialogFilters_clr_file</td>
</tr>

<tr>
<td>Name: Windows Command Script (CMD)<br/>ID: esri_browseDialogFilters_cmd_file</td>
</tr>

<tr>
<td>Name: MS-DOS Command Files (COM)<br/>ID: esri_browseDialogFilters_com_file</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_addToMap</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_addToStereoMap</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_createSceneLayerPackage</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_elevationSource</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_geodatabases_add</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_huffmodel</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_maps_import</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_rasters_imageServices</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_sdcx</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_serverConnections</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_sgprofile</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_sgtargetgroup</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_spatialRefImport</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_tableBasedItemsForFCWizard</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_toolboxes</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_composite_workspaces</td>
</tr>

<tr>
<td>Name: Collada File (DAE)<br/>ID: esri_browseDialogFilters_daeFiles</td>
</tr>

<tr>
<td>Name: Databases<br/>ID: esri_browseDialogFilters_databases</td>
</tr>

<tr>
<td>Name: Databases<br/>ID: esri_browseDialogFilters_databases_add</td>
</tr>

<tr>
<td>Name: Default<br/>ID: esri_browseDialogFilters_default_addToMap</td>
</tr>

<tr>
<td>Name: Default<br/>ID: esri_browseDialogFilters_default_addToStereoMap</td>
</tr>

<tr>
<td>Name: Default<br/>ID: esri_browseDialogFilters_default_import</td>
</tr>

<tr>
<td>Name: Default<br/>ID: esri_browseDialogFilters_default_importSpRef</td>
</tr>

<tr>
<td>Name: Dictionary Files (DIC)<br/>ID: esri_browseDialogFilters_dic_file</td>
</tr>

<tr>
<td>Name: Dimension Datasets<br/>ID: esri_browseDialogFilters_dimensions</td>
</tr>

<tr>
<td>Name: Exploratory Analysis Tools (EAT)<br/>ID: esri_browseDialogFilters_eat_file</td>
</tr>

<tr>
<td>Name: Enhanced MetaFile Files (EMF)<br/>ID: esri_browseDialogFilters_emf_file</td>
</tr>

<tr>
<td>Name: Excel Worksheets (XLS, XLSX)<br/>ID: esri_browseDialogFilters_excel_files</td>
</tr>

<tr>
<td>Name: Executable Files (EXE)<br/>ID: esri_browseDialogFilters_exe_file</td>
</tr>

<tr>
<td>Name: FDP Files (FDP)<br/>ID: esri_browseDialogFilters_fdp_file</td>
</tr>

<tr>
<td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_all</td>
</tr>

<tr>
<td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_all_withAGS</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_featureClasses_allPoint</td>
</tr>

<tr>
<td>Name: Annotation Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_annotation</td>
</tr>

<tr>
<td>Name: Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_all</td>
</tr>

<tr>
<td>Name: Line Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_line</td>
</tr>

<tr>
<td>Name: Point Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_point</td>
</tr>

<tr>
<td>Name: Polygon Feature Classes and Data Store Items (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_DataStoreCatalogServices_polygon</td>
</tr>

<tr>
<td>Name: Dimension Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_dimension</td>
</tr>

<tr>
<td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_all</td>
</tr>

<tr>
<td>Name: Line Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_line</td>
</tr>

<tr>
<td>Name: Multipatch Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_multipatch</td>
</tr>

<tr>
<td>Name: Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_multipoint</td>
</tr>

<tr>
<td>Name: Point Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_point</td>
</tr>

<tr>
<td>Name: Point and Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_pointmultipoint</td>
</tr>

<tr>
<td>Name: Polygon Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_layerProperties_polygon</td>
</tr>

<tr>
<td>Name: Line Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_line</td>
</tr>

<tr>
<td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_localonly</td>
</tr>

<tr>
<td>Name: Multipatch Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_multipatch</td>
</tr>

<tr>
<td>Name: Multipoint Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_multipoint</td>
</tr>

<tr>
<td>Name: Point Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_point</td>
</tr>

<tr>
<td>Name: Polygon Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_polygon</td>
</tr>

<tr>
<td>Name: Feature Classes (All Types)<br/>ID: esri_browseDialogFilters_featureClasses_portalonly</td>
</tr>

<tr>
<td>Name: Feature Datasets (All Types)<br/>ID: esri_browseDialogFilters_featureDatasets_all</td>
</tr>

<tr>
<td>Name: Tables (Hosted)<br/>ID: esri_browseDialogFilters_featureservices_hosted_table</td>
</tr>

<tr>
<td>Name: Feed Files (FEED)<br/>ID: esri_browseDialogFilters_feed_localAndOnline</td>
</tr>

<tr>
<td>Name: Open Flight File (FLT)<br/>ID: esri_browseDialogFilters_fltFiles</td>
</tr>

<tr>
<td>Name: FME Workbench Files (FMW)<br/>ID: esri_browseDialogFilters_fmw_files</td>
</tr>

<tr>
<td>Name: Folders<br/>ID: esri_browseDialogFilters_folders</td>
</tr>

<tr>
<td>Name: Folders<br/>ID: esri_browseDialogFilters_folders_portal</td>
</tr>

<tr>
<td>Name: Folders<br/>ID: esri_browseDialogFilters_folders_withCloudStorage</td>
</tr>

<tr>
<td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_addToMap</td>
</tr>

<tr>
<td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_addToStereoMap</td>
</tr>

<tr>
<td>Name: Geodatabase Items<br/>ID: esri_browseDialogFilters_geodatabaseItems_all</td>
</tr>

<tr>
<td>Name: Parcel Fabrics for ArcMap<br/>ID: esri_browseDialogFilters_geodatabaseItems_cadastralFabric</td>
</tr>

<tr>
<td>Name: Diagram Dataset<br/>ID: esri_browseDialogFilters_geodatabaseItems_diagramDataset</td>
</tr>

<tr>
<td>Name: Utility Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_facilityNetwork</td>
</tr>

<tr>
<td>Name: Geodatabase Feature Classes<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureClasses</td>
</tr>

<tr>
<td>Name: Tables and Geodatabase Feature Classes<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureClasses_and_tables</td>
</tr>

<tr>
<td>Name: Geodatabase Feature Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_featureDataset</td>
</tr>

<tr>
<td>Name: Geometric Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_geometricNetwork</td>
</tr>

<tr>
<td>Name: Geodatabase Mosaic Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_mosaicDataset</td>
</tr>

<tr>
<td>Name: Network Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_networkDataset</td>
</tr>

<tr>
<td>Name: Network Diagrams<br/>ID: esri_browseDialogFilters_geodatabaseItems_networkdiagram</td>
</tr>

<tr>
<td>Name: Parcel Fabrics<br/>ID: esri_browseDialogFilters_geodatabaseItems_parcelDataset</td>
</tr>

<tr>
<td>Name: Geodatabase Raster Catalogs<br/>ID: esri_browseDialogFilters_geodatabaseItems_rasterCatalog</td>
</tr>

<tr>
<td>Name: Geodatabase Raster Datasets<br/>ID: esri_browseDialogFilters_geodatabaseItems_rasterDataset</td>
</tr>

<tr>
<td>Name: Relationships<br/>ID: esri_browseDialogFilters_geodatabaseItems_relationship</td>
</tr>

<tr>
<td>Name: Geodatabase Tables<br/>ID: esri_browseDialogFilters_geodatabaseItems_tables</td>
</tr>

<tr>
<td>Name: Terrains<br/>ID: esri_browseDialogFilters_geodatabaseItems_terrain</td>
</tr>

<tr>
<td>Name: Geodatabase Toolboxes<br/>ID: esri_browseDialogFilters_geodatabaseItems_toolbox</td>
</tr>

<tr>
<td>Name: Topologies<br/>ID: esri_browseDialogFilters_geodatabaseItems_topology</td>
</tr>

<tr>
<td>Name: Trace Networks<br/>ID: esri_browseDialogFilters_geodatabaseItems_traceNetwork</td>
</tr>

<tr>
<td>Name: Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases</td>
</tr>

<tr>
<td>Name: Enterprise Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_egdb</td>
</tr>

<tr>
<td>Name: Database Connection Files<br/>ID: esri_browseDialogFilters_geodatabases_egdb_file</td>
</tr>

<tr>
<td>Name: Database Connection Files<br/>ID: esri_browseDialogFilters_geodatabases_egdb_file_project</td>
</tr>

<tr>
<td>Name: File Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_file</td>
</tr>

<tr>
<td>Name: File Geodatabases<br/>ID: esri_browseDialogFilters_geodatabases_file_add_new</td>
</tr>

<tr>
<td>Name: GeoJSON File (GeoJSON)<br/>ID: esri_browseDialogFilters_geojson_file</td>
</tr>

<tr>
<td>Name: Tables<br/>ID: esri_browseDialogFilters_glft_tables</td>
</tr>

<tr>
<td>Name: All Types<br/>ID: esri_browseDialogFilters_gp_all</td>
</tr>

<tr>
<td>Name: GeoDatasets<br/>ID: esri_browseDialogFilters_gp_geoDatasets</td>
</tr>

<tr>
<td>Name: Script Tool Files (BAT, COM, EXE, PY, R)<br/>ID: esri_browseDialogFilters_gp_scriptTools</td>
</tr>

<tr>
<td>Name: Tables and Attribute Tables (All Types)<br/>ID: esri_browseDialogFilters_gp_tableView</td>
</tr>

<tr>
<td>Name: GPS Exchange Format File (GPX)<br/>ID: esri_browseDialogFilters_gpx_file</td>
</tr>

<tr>
<td>Name: Spatial Analyst Signature File (GSG)<br/>ID: esri_browseDialogFilters_gsg_file</td>
</tr>

<tr>
<td>Name: Tables<br/>ID: esri_browseDialogFilters_gt_tables</td>
</tr>

<tr>
<td>Name: Hypertext Markup Language File (HTML)<br/>ID: esri_browseDialogFilters_html_file</td>
</tr>

<tr>
<td>Name: Huff Model Calibration<br/>ID: esri_browseDialogFilters_huffmodelFiles</td>
</tr>

<tr>
<td>Name: Notebook (IPYNB)<br/>ID: esri_browseDialogFilters_ipynb_file</td>
</tr>

<tr>
<td>Name: Notebook (IPYNB)<br/>ID: esri_browseDialogFilters_ipynb_localAndOnline</td>
</tr>

<tr>
<td>Name: JavaScript Object Notation File (JSON)<br/>ID: esri_browseDialogFilters_json_file</td>
</tr>

<tr>
<td>Name: Keyhole Markup Language Files (KML, KMZ)<br/>ID: esri_browseDialogFilters_kml_files</td>
</tr>

<tr>
<td>Name: Keyhole Markup Language Files (KML)<br/>ID: esri_browseDialogFilters_kml_filesOnly</td>
</tr>

<tr>
<td>Name: Keyhole Markup Language Zipped Files (KMZ)<br/>ID: esri_browseDialogFilters_kmz_files</td>
</tr>

<tr>
<td>Name: LAS Datasets<br/>ID: esri_browseDialogFilters_las</td>
</tr>

<tr>
<td>Name: LAS Files (LAS)<br/>ID: esri_browseDialogFilters_las_file</td>
</tr>

<tr>
<td>Name: Layer Files and Packages (All Types)<br/>ID: esri_browseDialogFilters_layers_allFileTypes</td>
</tr>

<tr>
<td>Name: Layer Packages (LPK)<br/>ID: esri_browseDialogFilters_layers_lpk</td>
</tr>

<tr>
<td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_layers_lpkx</td>
</tr>

<tr>
<td>Name: Layer Files (LYR)<br/>ID: esri_browseDialogFilters_layers_lyr</td>
</tr>

<tr>
<td>Name: Layer Files (LYRX)<br/>ID: esri_browseDialogFilters_layers_lyrx</td>
</tr>

<tr>
<td>Name: Layer Files (LYRX)<br/>ID: esri_browseDialogFilters_layers_lyrx_localAndOnline</td>
</tr>

<tr>
<td>Name: Layout Files (PAGX)<br/>ID: esri_browseDialogFilters_layouts_pagx</td>
</tr>

<tr>
<td>Name: LAZ Files (LAZ)<br/>ID: esri_browseDialogFilters_laz_file</td>
</tr>

<tr>
<td>Name: Layout Files (PAGX)<br/>ID: esri_browseDialogFilters_local_layouts_pagx</td>
</tr>

<tr>
<td>Name: Map Files (MAPX)<br/>ID: esri_browseDialogFilters_local_maps_file</td>
</tr>

<tr>
<td>Name: Report Files (RPTX)<br/>ID: esri_browseDialogFilters_local_reports_rptx</td>
</tr>

<tr>
<td>Name: Locators<br/>ID: esri_browseDialogFilters_locator_online</td>
</tr>

<tr>
<td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_allTypes</td>
</tr>

<tr>
<td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local</td>
</tr>

<tr>
<td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local_and_project</td>
</tr>

<tr>
<td>Name: Locators<br/>ID: esri_browseDialogFilters_locators_local_and_project_noserver</td>
</tr>

<tr>
<td>Name: Label Expression File (LXP)<br/>ID: esri_browseDialogFilters_lxp_file</td>
</tr>

<tr>
<td>Name: Web Maps<br/>ID: esri_browseDialogFilters_map_webmap</td>
</tr>

<tr>
<td>Name: Web Scenes<br/>ID: esri_browseDialogFilters_map_webscene</td>
</tr>

<tr>
<td>Name: Globe Documents (3DD)<br/>ID: esri_browseDialogFilters_maps_3dd</td>
</tr>

<tr>
<td>Name: Maps (All Types)<br/>ID: esri_browseDialogFilters_maps_all</td>
</tr>

<tr>
<td>Name: ArcMap, ArcGlobe, ArcScene Documents (MXD, 3DD, SXD)<br/>ID: esri_browseDialogFilters_maps_arcmap</td>
</tr>

<tr>
<td>Name: Map Files (MAPX)<br/>ID: esri_browseDialogFilters_maps_file</td>
</tr>

<tr>
<td>Name: Map Documents (MXD)<br/>ID: esri_browseDialogFilters_maps_mxd</td>
</tr>

<tr>
<td>Name: Maps<br/>ID: esri_browseDialogFilters_maps_project</td>
</tr>

<tr>
<td>Name: Scene Documents (SXD)<br/>ID: esri_browseDialogFilters_maps_sxd</td>
</tr>

<tr>
<td>Name: NetCDF File (NC)<br/>ID: esri_browseDialogFilters_netcdf</td>
</tr>

<tr>
<td>Name: Wavefront Object File (OBJ)<br/>ID: esri_browseDialogFilters_obj_files</td>
</tr>

<tr>
<td>Name: Oriented Imagery Catalog<br/>ID: esri_browseDialogFilters_oics</td>
</tr>

<tr>
<td>Name: OpenSceneGraph Binary File (OSGB)<br/>ID: esri_browseDialogFilters_osgb_files</td>
</tr>

<tr>
<td>Name: ArcGIS Desktop Packages (All Types)<br/>ID: esri_browseDialogFilters_packages_allTypes</td>
</tr>

<tr>
<td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp</td>
</tr>

<tr>
<td>Name: Geoprocessing Packages (GPK)<br/>ID: esri_browseDialogFilters_packages_gp_gpk</td>
</tr>

<tr>
<td>Name: Geoprocessing Packages (GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_gpkx</td>
</tr>

<tr>
<td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_local</td>
</tr>

<tr>
<td>Name: Geoprocessing Packages (GPK, GPKX)<br/>ID: esri_browseDialogFilters_packages_gp_online</td>
</tr>

<tr>
<td>Name: Map Packages (MPK, MMPK, MPKX, MSPK)<br/>ID: esri_browseDialogFilters_packages_import</td>
</tr>

<tr>
<td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_packages_layer_lpkx_local</td>
</tr>

<tr>
<td>Name: Layer Packages (LPKX)<br/>ID: esri_browseDialogFilters_packages_layer_lpkx_online</td>
</tr>

<tr>
<td>Name: Locator Packages (GCPK)<br/>ID: esri_browseDialogFilters_packages_locator</td>
</tr>

<tr>
<td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk</td>
</tr>

<tr>
<td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk_local</td>
</tr>

<tr>
<td>Name: Mobile Map Packages (MMPK, MSPK)<br/>ID: esri_browseDialogFilters_packages_map_mmpk_online</td>
</tr>

<tr>
<td>Name: Map Packages (MPK)<br/>ID: esri_browseDialogFilters_packages_map_mpk</td>
</tr>

<tr>
<td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx</td>
</tr>

<tr>
<td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx_local</td>
</tr>

<tr>
<td>Name: Map Packages (MPKX)<br/>ID: esri_browseDialogFilters_packages_map_mpkx_online</td>
</tr>

<tr>
<td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project</td>
</tr>

<tr>
<td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project_local</td>
</tr>

<tr>
<td>Name: Project Packages (PPKX)<br/>ID: esri_browseDialogFilters_packages_project_online</td>
</tr>

<tr>
<td>Name: Rule Packages (RPK)<br/>ID: esri_browseDialogFilters_packages_rule</td>
</tr>

<tr>
<td>Name: Tile Packages (TPK, TPKX)<br/>ID: esri_browseDialogFilters_packages_tile</td>
</tr>

<tr>
<td>Name: Vector Tile Packages (VTPK)<br/>ID: esri_browseDialogFilters_packages_vectorTile</td>
</tr>

<tr>
<td>Name: Adobe Portable Document Format Files (PDF)<br/>ID: esri_browseDialogFilters_pdf_files</td>
</tr>

<tr>
<td>Name: Coordinate System Files (PRJ)<br/>ID: esri_browseDialogFilters_prjFile</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_allonline</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_computerAndOnline</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_local</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_localAndOnline</td>
</tr>

<tr>
<td>Name: Project Templates (APTX)<br/>ID: esri_browseDialogFilters_project_templates_online</td>
</tr>

<tr>
<td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects</td>
</tr>

<tr>
<td>Name: Projects (APRX)<br/>ID: esri_browseDialogFilters_projects_aprx</td>
</tr>

<tr>
<td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects_computerAndOnline</td>
</tr>

<tr>
<td>Name: Projects (APRX, PPKX)<br/>ID: esri_browseDialogFilters_projects_localAndOnline</td>
</tr>

<tr>
<td>Name: Projects (PPKX)<br/>ID: esri_browseDialogFilters_projects_online</td>
</tr>

<tr>
<td>Name: Python Script Files (PY)<br/>ID: esri_browseDialogFilters_py_files</td>
</tr>

<tr>
<td>Name: Script Tool Files (BAT, CMD, EXE, PY)<br/>ID: esri_browseDialogFilters_pythonIDE</td>
</tr>

<tr>
<td>Name: Query Expression (EXP)<br/>ID: esri_browseDialogFilters_query_expression_file</td>
</tr>

<tr>
<td>Name: R Script Files (R)<br/>ID: esri_browseDialogFilters_r_file</td>
</tr>

<tr>
<td>Name: Raster Bands<br/>ID: esri_browseDialogFilters_rasterBands</td>
</tr>

<tr>
<td>Name: Rasters (All Local Types)<br/>ID: esri_browseDialogFilters_rasters</td>
</tr>

<tr>
<td>Name: Raster Layers (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPrasterLayer</td>
</tr>

<tr>
<td>Name: Spatial Analysis GeoDatasets (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPSAGeoData</td>
</tr>

<tr>
<td>Name: Spatial Analysis GeoDatasets (All Types)<br/>ID: esri_browseDialogFilters_rasters_GPSAGeoData_Sqlite</td>
</tr>

<tr>
<td>Name: Rasters And Image Services<br/>ID: esri_browseDialogFilters_rasters_imageServices</td>
</tr>

<tr>
<td>Name: Report Files (RPTX)<br/>ID: esri_browseDialogFilters_reports_rptx</td>
</tr>

<tr>
<td>Name: BIM File Workspaces<br/>ID: esri_browseDialogFilters_revit_workspace</td>
</tr>

<tr>
<td>Name: Random Forest Classification (RFM)<br/>ID: esri_browseDialogFilters_rfm_files</td>
</tr>

<tr>
<td>Name: ASCII Remap Files (RMP)<br/>ID: esri_browseDialogFilters_rmp_file</td>
</tr>

<tr>
<td>Name: Topology Rule Sets (RUL)<br/>ID: esri_browseDialogFilters_rul_file</td>
</tr>

<tr>
<td>Name: Scene Service Layer<br/>ID: esri_browseDialogFilters_sceneServiceLayer</td>
</tr>

<tr>
<td>Name: Scene Layer Packages (SLPK)<br/>ID: esri_browseDialogFilters_sceneServiceLayerAndSlpkFiles</td>
</tr>

<tr>
<td>Name: 3DObject I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_3DObject</td>
</tr>

<tr>
<td>Name: IntegratedMesh I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_integratedMesh</td>
</tr>

<tr>
<td>Name: IntegratedMesh I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_line</td>
</tr>

<tr>
<td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_point</td>
</tr>

<tr>
<td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_pointCloud</td>
</tr>

<tr>
<td>Name: Point I3S layerType<br/>ID: esri_browseDialogFilters_sceneServiceLayers_polygon</td>
</tr>

<tr>
<td>Name: Statistical Data Collections<br/>ID: esri_browseDialogFilters_sdcxFiles</td>
</tr>

<tr>
<td>Name: Service Definition Files (SD)<br/>ID: esri_browseDialogFilters_sdFiles</td>
</tr>

<tr>
<td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_addToMap</td>
</tr>

<tr>
<td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_addToStereoMap</td>
</tr>

<tr>
<td>Name: Web Layers and Services<br/>ID: esri_browseDialogFilters_services_all</td>
</tr>

<tr>
<td>Name: Elevation Layers<br/>ID: esri_browseDialogFilters_services_elevation</td>
</tr>

<tr>
<td>Name: Feature Layers and Services<br/>ID: esri_browseDialogFilters_services_feature</td>
</tr>

<tr>
<td>Name: Geocoding Services<br/>ID: esri_browseDialogFilters_services_geocoding</td>
</tr>

<tr>
<td>Name: Geodata Services<br/>ID: esri_browseDialogFilters_services_geodata</td>
</tr>

<tr>
<td>Name: Web Toolboxes<br/>ID: esri_browseDialogFilters_services_geoprocessing</td>
</tr>

<tr>
<td>Name: Globe Layers and Services<br/>ID: esri_browseDialogFilters_services_globe</td>
</tr>

<tr>
<td>ID: esri_browseDialogFilters_services_hosted_features_hosted_tiles_map_image</td>
</tr>

<tr>
<td>Name: Web Feature Layers / Map Image Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_hosted_tiles_map_image_all</td>
</tr>

<tr>
<td>Name: Web Feature Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_new</td>
</tr>

<tr>
<td>Name: Web Feature Layers<br/>ID: esri_browseDialogFilters_services_hosted_features_new_exclude_view</td>
</tr>

<tr>
<td>Name: Web Scene Layers<br/>ID: esri_browseDialogFilters_services_hosted_scenes_new</td>
</tr>

<tr>
<td>Name: Web Tile Layers<br/>ID: esri_browseDialogFilters_services_hosted_tiles_new</td>
</tr>

<tr>
<td>Name: Web Vector Tile Layers<br/>ID: esri_browseDialogFilters_services_hosted_vectortiles_new</td>
</tr>

<tr>
<td>Name: Imagery Layers and Services<br/>ID: esri_browseDialogFilters_services_image</td>
</tr>

<tr>
<td>Name: Map Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_map</td>
</tr>

<tr>
<td>Name: Map Image Layers<br/>ID: esri_browseDialogFilters_services_mapimage</td>
</tr>

<tr>
<td>Name: Map Image Layers<br/>ID: esri_browseDialogFilters_services_mapimage_nosublayer</td>
</tr>

<tr>
<td>Name: Network Services<br/>ID: esri_browseDialogFilters_services_network</td>
</tr>

<tr>
<td>Name: Web Scene Layers<br/>ID: esri_browseDialogFilters_services_scene_sublayer</td>
</tr>

<tr>
<td>Name: Stream Services<br/>ID: esri_browseDialogFilters_services_stream</td>
</tr>

<tr>
<td>Name: Web Tile Layer / Image Service<br/>ID: esri_browseDialogFilters_services_tilingscheme</td>
</tr>

<tr>
<td>Name: Web Tile Layer / Image Service / Elevation Service<br/>ID: esri_browseDialogFilters_services_tilingscheme_elevationservice</td>
</tr>

<tr>
<td>Name: Vector Tile Layer<br/>ID: esri_browseDialogFilters_services_tilingscheme_vectortile</td>
</tr>

<tr>
<td>Name: WCS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wcs</td>
</tr>

<tr>
<td>Name: WFS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wfs</td>
</tr>

<tr>
<td>Name: WMS Dynamic Layers and Services<br/>ID: esri_browseDialogFilters_services_wms</td>
</tr>

<tr>
<td>Name: WMTS Tile Layers and Services<br/>ID: esri_browseDialogFilters_services_wmts</td>
</tr>

<tr>
<td>Name: Segmentation Profile<br/>ID: esri_browseDialogFilters_sgprofileFiles</td>
</tr>

<tr>
<td>Name: Segmentation Target Group<br/>ID: esri_browseDialogFilters_sgtargetgroupFiles</td>
</tr>

<tr>
<td>Name: Shapefiles (SHP)<br/>ID: esri_browseDialogFilters_shapefiles</td>
</tr>

<tr>
<td>Name: SketchUp File (SKP)<br/>ID: esri_browseDialogFilters_skpFiles</td>
</tr>

<tr>
<td>Name: Scene Layer Package (SLPK)<br/>ID: esri_browseDialogFilters_slpkFiles</td>
</tr>

<tr>
<td>Name: Scene Package (SPK)<br/>ID: esri_browseDialogFilters_spkFiles</td>
</tr>

<tr>
<td>Name: Spatial Datasets (All Types)<br/>ID: esri_browseDialogFilters_spRefImportDatasets</td>
</tr>

<tr>
<td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFiles</td>
</tr>

<tr>
<td>Name: Styles (STYLE)<br/>ID: esri_browseDialogFilters_styleFilesLegacy</td>
</tr>

<tr>
<td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFilesNew</td>
</tr>

<tr>
<td>Name: Styles (STYLX)<br/>ID: esri_browseDialogFilters_styleFilesNew_LeftPane</td>
</tr>

<tr>
<td>Name: Web Styles<br/>ID: esri_browseDialogFilters_stylesPortal</td>
</tr>

<tr>
<td>Name: Project Styles<br/>ID: esri_browseDialogFilters_stylesProject</td>
</tr>

<tr>
<td>Name: Surfaces<br/>ID: esri_browseDialogFilters_surfaces</td>
</tr>

<tr>
<td>Name: Elevation Surfaces (All Types)<br/>ID: esri_browseDialogFilters_surfaces_elevation</td>
</tr>

<tr>
<td>Name: Scalable Vector Graphic (SVG)<br/>ID: esri_browseDialogFilters_svgFiles</td>
</tr>

<tr>
<td>Name: Spatial Weights Matrix Files (SWM)<br/>ID: esri_browseDialogFilters_swm_files</td>
</tr>

<tr>
<td>Name: Tables (All Types)<br/>ID: esri_browseDialogFilters_tables_all</td>
</tr>

<tr>
<td>Name: Tables<br/>ID: esri_browseDialogFilters_tables_DataStoreCatalogServices</td>
</tr>

<tr>
<td>Name: dBASE Tables (DBF)<br/>ID: esri_browseDialogFilters_tables_dbase</td>
</tr>

<tr>
<td>Name: Tables for Geocode File<br/>ID: esri_browseDialogFilters_tables_geocode_file</td>
</tr>

<tr>
<td>Name: Task Files (ESRITASKS)<br/>ID: esri_browseDialogFilters_taskFiles</td>
</tr>

<tr>
<td>Name: Text Files (TXT, CSV, TAB)<br/>ID: esri_browseDialogFilters_textFiles</td>
</tr>

<tr>
<td>Name: Text Files (CSV)<br/>ID: esri_browseDialogFilters_textFiles_csv</td>
</tr>

<tr>
<td>Name: Text Files (TAB)<br/>ID: esri_browseDialogFilters_textFiles_tab</td>
</tr>

<tr>
<td>Name: Text Files (TXT)<br/>ID: esri_browseDialogFilters_textFiles_txt</td>
</tr>

<tr>
<td>Name: TIN Datasets<br/>ID: esri_browseDialogFilters_tinDatasets</td>
</tr>

<tr>
<td>Name: Toolboxes (All Types)<br/>ID: esri_browseDialogFilters_toolboxes</td>
</tr>

<tr>
<td>Name: Toolboxes (All Types)<br/>ID: esri_browseDialogFilters_toolboxes_new</td>
</tr>

<tr>
<td>Name: Python Toolboxes (PYT)<br/>ID: esri_browseDialogFilters_toolboxes_pyt</td>
</tr>

<tr>
<td>Name: Toolboxes (TBX)<br/>ID: esri_browseDialogFilters_toolboxes_tbxFile</td>
</tr>

<tr>
<td>Name: Tools<br/>ID: esri_browseDialogFilters_tools</td>
</tr>

<tr>
<td>Name: Video Files (AVI, MOV)<br/>ID: esri_browseDialogFilters_video_files</td>
</tr>

<tr>
<td>Name: Video Files (AVI)<br/>ID: esri_browseDialogFilters_video_files_avi</td>
</tr>

<tr>
<td>Name: Video Files (MOV)<br/>ID: esri_browseDialogFilters_video_files_mov</td>
</tr>

<tr>
<td>Name: Video Files (All Types)<br/>ID: esri_browseDialogFilters_video_fullMotion</td>
</tr>

<tr>
<td>Name: WCS Server Connections<br/>ID: esri_browseDialogFilters_wcsFiles</td>
</tr>

<tr>
<td>Name: WFS Server Connections<br/>ID: esri_browseDialogFilters_wfsFiles</td>
</tr>

<tr>
<td>Name: World File 3D<br/>ID: esri_browseDialogFilters_wld3Files</td>
</tr>

<tr>
<td>Name: World File<br/>ID: esri_browseDialogFilters_wldFiles</td>
</tr>

<tr>
<td>Name: WMS Server Connections<br/>ID: esri_browseDialogFilters_wmsFiles</td>
</tr>

<tr>
<td>Name: WMTS Server Connections<br/>ID: esri_browseDialogFilters_wmtsFiles</td>
</tr>

<tr>
<td>Name: Workspaces (All Types)<br/>ID: esri_browseDialogFilters_workspaces_all</td>
</tr>

<tr>
<td>Name: Virtual Reality Modeling Language File (WRL)<br/>ID: esri_browseDialogFilters_wrlFiles</td>
</tr>

<tr>
<td>Name: XML Files (XML)<br/>ID: esri_browseDialogFilters_xmlFiles</td>
</tr>

<tr>
<td>Name: XSLT Files (XSL, XSLT)<br/>ID: esri_browseDialogFilters_xslt_files</td>
</tr>

<tr>
<td>Name: ZIP Files (ZIP, Z)<br/>ID: esri_browseDialogFilters_zip_files</td>
</tr>

<tr>
<td>Name: ZLAS Files (ZLAS)<br/>ID: esri_browseDialogFilters_zlas_file</td>
</tr>

</table>



Click this link to view [ADGeoDatabase.daml](../blob/master/DAML/ADGeoDatabase.daml.xml).
